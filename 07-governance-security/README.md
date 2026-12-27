# 07 — Governança e segurança

**Prova completa:** 15% | **Renovação:** 8%

- [Apresentação PowerPoint](07-governance-security.pptx)
- [30 questões de revisão](quiz.md)
- [Gabarito comentado](answers.md)
- [Pasta de laboratórios](notebooks/)

## Objetivos e conteúdo

### Unity Catalog e hierarquia

- Unity Catalog centraliza metadados, permissões e governança dos objetos de dados no Databricks.
- Hierarquia: metastore → catalog → schema → table/view/volume/function. Use o nome completo catalog.schema.object.
- Catálogos delimitam domínios e ambientes; schemas agrupam objetos por contexto lógico.
- Separe identidades humanas de service principals e atribua privilégios a grupos sempre que possível.

### Managed tables e external tables

- Managed table: Unity Catalog gerencia metadados, localização e ciclo de vida dos arquivos; use por padrão quando possível.
- External table: os metadados são registrados no Unity Catalog, mas a localização e o ciclo de vida dos arquivos continuam sob gestão externa.
- Ambas podem usar Delta; external tables também suportam vários formatos de arquivo. Managed não significa fora da sua conta cloud.
- Exemplo: CREATE TABLE study.gold.sales (id BIGINT, total DOUBLE) USING DELTA; sem LOCATION, normalmente é managed.

### Localização e ciclo de vida

- External location vincula um caminho de armazenamento cloud a uma storage credential autorizada.
- Exemplo external: CREATE TABLE study.raw.events USING DELTA LOCATION 'abfss://raw@conta.dfs.core.windows.net/events'; requer caminho e privilégios válidos.
- DROP TABLE external remove o registro UC e mantém os arquivos. DROP TABLE managed inicia ciclo gerenciado de remoção após período de recuperação.
- Use DESCRIBE EXTENDED para verificar tipo/location. ALTER TABLE permite modificar metadados ou estruturas suportadas.

### Conversão e rollback

- ALTER TABLE study.raw.sales SET MANAGED converte external Delta elegível em managed com versão/compute e privilégios compatíveis.
- Prefira comando nativo à cópia artesanal quando adequado, verificando dependências e compatibilidade; versões recentes possuem opções adicionais.
- Após conversão, valide tipo, dados, grants e consumidores; workloads de streaming podem exigir reinício. Evite concorrência de manutenção durante migração.
- UNSET MANAGED pode reverter conversão elegível SET MANAGED até 14 dias. Não confunda RESTORE (versões Delta) com mudança de tipo.

### Privilégios mínimos

- Para consultar study.gold.sales, são necessários SELECT na tabela (direto/herdado), USE CATALOG em study e USE SCHEMA em study.gold.
- CREATE TABLE no schema permite criar tabelas; MODIFY permite alterações de dados e operações que também podem exigir SELECT.
- MANAGE administra privilégios do objeto; não equivale automaticamente a leitura de dados. Ownership e grants são conceitos distintos.
- Service principals são identidades não humanas; conceda apenas os acessos requeridos pelo job.

### GRANT, REVOKE e herança

- GRANT USE CATALOG ON CATALOG study TO analysts; GRANT USE SCHEMA ON SCHEMA study.gold TO analysts;
- GRANT SELECT ON TABLE study.gold.sales TO analysts; REVOKE SELECT ON TABLE study.gold.sales FROM analysts;
- SELECT concedido no schema pode ser herdado pelas tabelas atuais e futuras. Revogar o grant direto não remove herança nem associação a grupos.
- Inspecione SHOW GRANTS e a hierarquia no Catalog Explorer antes de concluir que o acesso foi removido.

### DENY: distinguir modelos

- DENY SQL tradicional não é suportado para objetos Unity Catalog; pertence ao modelo legado de controle de acesso do Hive metastore.
- No Unity Catalog atual, ABAC DENY policies (Beta) permitem negar privilégios por política baseada em governed tags em ambientes compatíveis.
- Uma política DENY aplicável tem precedência sobre concessões do mesmo privilégio, inclusive herdadas; REVOKE apenas remove concessões explícitas.
- Não confunda beta com disponibilidade universal: confira Runtime, requisitos, tipo de securable e habilitação antes de aplicar em laboratório.

### Row filter: quem vê quais linhas

- Row filter aplica uma função booleana em cada registro e limita linhas visíveis segundo critérios e contexto de quem consulta.
- Exemplo: CREATE FUNCTION study.gold.region_filter(r STRING) RETURNS BOOLEAN RETURN is_account_group_member('regional_admin') OR r = 'SUL';
- ALTER TABLE study.gold.sales SET ROW FILTER study.gold.region_filter ON (region);
- Em produção, mapeie grupos/regiões reais: quem não está no grupo de administradores verá apenas SUL neste exemplo simples.

### Column mask: quem vê quais valores

- Column mask mantém a coluna no resultado, mas modifica valores para determinados usuários sem alterar os dados físicos.
- Exemplo: CREATE FUNCTION study.gold.mask_email(v STRING) RETURNS STRING RETURN CASE WHEN is_account_group_member('pii_admin') THEN v ELSE '***' END;
- ALTER TABLE study.gold.customers ALTER COLUMN email SET MASK study.gold.mask_email;
- O tipo de retorno e parâmetros precisam ser compatíveis; máscara não concede SELECT. Teste como usuário autorizado e não autorizado.

### ABAC por tags governadas

- ABAC define políticas centralizadas com atributos do objeto, como governed tags sensitivity=pii e região.
- Políticas podem ser definidas em níveis apropriados da hierarquia, e restrições passam a abranger objetos marcados que correspondam à regra.
- Row filters/masks locais são adequados a casos específicos; ABAC facilita regras uniformes em muitas tabelas sem configurar cada uma manualmente.
- Tags não mascaram dados por si; a política e sua função aplicam a regra. Mantenha grants base e valide efetividade.

### Laboratório de governança

- Em catálogo de estudo autorizado, crie schema e tabela Delta managed com dados fictícios; use DESCRIBE EXTENDED para confirmar tipo.
- Conceda uso do catálogo, schema e SELECT a grupo de teste existente; confirme leitura e depois revogue concessão direta verificando grants herdados.
- Crie uma UDF de row filter e outra de masking usando dados fictícios; teste com duas identidades, sem dados pessoais reais.
- Se houver external location autorizada e Runtime compatível, faça conversão experimento e acompanhe o tipo; senão documente os comandos e requisitos sem executá-los.

## Referências oficiais

- <https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/managed-versus-external>
- <https://learn.microsoft.com/en-us/azure/databricks/tables/operations/drop-table>
- <https://learn.microsoft.com/en-us/azure/databricks/tables/external>
- <https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed>
- <https://learn.microsoft.com/en-us/azure/databricks/tables/convert-to-managed-rollback>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/access-control/permissions-concepts>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/manage-privileges/privileges>
- <https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/security-deny>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/deny-policies>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/manually-apply>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/abac/core-concepts>

## Conclua o módulo

- [ ] Expliquei o tema sem consulta.
- [ ] Executei os laboratórios aplicáveis e publiquei minhas evidências.
- [ ] Resolvi as 30 questões e registrei meus erros.
- [ ] Refiz os pontos fracos.
