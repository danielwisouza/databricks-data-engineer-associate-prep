# 07 — Questões de treino

30 questões originais, uma alternativa correta por questão. Não são perguntas reais da certificação.

### 01. Qual identificação evita ambiguidade em duas tabelas sales de catálogos e schemas diferentes?

- **A)** schema sem nome de tabela
- **B)** Nome do cluster
- **C)** sales apenas
- **D)** catalog.schema.sales

### 02. Uma empresa quer criar tabela Delta e deixar Unity Catalog escolher e governar a localização e ciclo dos arquivos. Qual tipo usar?

- **A)** Managed table.
- **B)** Temporary view sem persistência.
- **C)** Volume externo no lugar de tabela.
- **D)** External table em diretório fixo.

### 03. Arquivos Delta históricos já estão em caminho ADLS controlado pela equipe de storage; pretende-se registrá-los sem mover os dados. Que tipo criar?

- **A)** SQL warehouse por arquivo.
- **B)** Managed table vazia em localização padrão.
- **C)** External table apontando para o caminho autorizado.
- **D)** Temporary view que copia todos os arquivos.

### 04. Uma external table do Unity Catalog foi removida com DROP TABLE. O que ocorre com os arquivos subjacentes?

- **A)** Passam a ficar no driver.
- **B)** São copiados automaticamente para managed storage.
- **C)** Continuam no armazenamento externo; o registro UC é removido.
- **D)** São eliminados imediatamente por obrigação.

### 05. O time precisa entender as consequências de DROP TABLE para managed table UC. Qual é a descrição correta?

- **A)** DROP TABLE apenas revoga SELECT sem remover metadados.
- **B)** Os arquivos são mantidos indefinidamente como em toda external table.
- **C)** A remoção gerenciada dos dados ocorre conforme períodos de recuperação e purga.
- **D)** A tabela é transformada em external antes de excluir metadados.

### 06. Uma tabela Delta external elegível deve se tornar managed preservando a identificação, em Runtime suportado. Qual comando nativo avaliar?

- **A)** RESTORE TABLE study.raw.events TO VERSION AS OF 1;
- **B)** ALTER TABLE study.raw.events SET MANAGED;
- **C)** GRANT MANAGE ON CATALOG study TO analysts;
- **D)** ALTER TABLE study.raw.events SET FORMAT CSV;

### 07. Há cinco dias uma external Delta elegível foi convertida por SET MANAGED. No compute suportado, precisa-se reverter o tipo. Qual ação é apropriada?

- **A)** ALTER TABLE study.raw.events UNSET MANAGED;
- **B)** ALTER TABLE study.raw.events SET LOCATION '/tmp/events';
- **C)** RESTORE TABLE study.raw.events TO VERSION AS OF 2;
- **D)** REFRESH TABLE study.raw.events;

### 08. O engenheiro deseja confirmar se a tabela convertida ficou managed. Qual comando obtém metadados adequados?

- **A)** SHOW WAREHOUSES;
- **B)** SELECT COUNT(*) FROM study.raw.events;
- **C)** DESCRIBE EXTENDED study.raw.events;
- **D)** SHOW FUNCTIONS;

### 09. Qual o propósito de external location no Unity Catalog?

- **A)** Declarar a lista de tarefas de um job.
- **B)** Definir quais colunas entram em um groupBy.
- **C)** Criar executores Spark separados para cada usuário.
- **D)** Vincular caminho de armazenamento cloud a credencial governada.

### 10. A equipe tem USE CATALOG e USE SCHEMA, mas não consegue ler uma tabela. Qual privilégio mínimo de leitura deve ser concedido?

- **A)** MANAGE CATALOG no workspace.
- **B)** SELECT na tabela, direto ou via herança.
- **C)** EXECUTE em qualquer notebook.
- **D)** CREATE VOLUME no schema.

### 11. Um grupo possui SELECT direto em study.gold.sales e USE SCHEMA em study.gold, mas falta acesso ao catálogo pai. O que conceder?

- **A)** USE CATALOG ON CATALOG study.
- **B)** MODIFY na tabela.
- **C)** CREATE CATALOG no metastore.
- **D)** CREATE TABLE em study.gold.

### 12. Analistas necessitam ler todas as tabelas atuais e futuras do schema reporting, sem escrever. Já possuem privilégios de uso apropriados. Qual concessão resolve?

- **A)** GRANT MODIFY ON SCHEMA study.reporting TO analysts;
- **B)** GRANT MANAGE ON SCHEMA study.reporting TO analysts;
- **C)** GRANT SELECT ON SCHEMA study.reporting TO analysts;
- **D)** GRANT CREATE TABLE ON SCHEMA study.reporting TO analysts;

### 13. Um engenheiro recebe acesso de SELECT através de grupo e também grant direto. Administrador revoga apenas o grant direto da conta. O que espera?

- **A)** O catálogo pai é revogado automaticamente de todos os usuários.
- **B)** A tabela é removida ao executar REVOKE.
- **C)** Acesso termina sempre, independente de outros grants.
- **D)** Acesso pode permanecer pelo grupo; revise grants efetivos e pertencimento.

### 14. Um usuário herdou SELECT por um grant de schema. Não há grant direto na tabela. Por que REVOKE SELECT ON TABLE desse usuário não remove a leitura herdada?

- **A)** Porque REVOKE não desfaz privilégio concedido em nível pai ou por grupo.
- **B)** Porque Unity Catalog não tem herança de privilégios.
- **C)** Porque só a exclusão física da tabela altera acesso.
- **D)** Porque SELECT não pode ser revogado em nenhum objeto.

### 15. Qual comando lista concessões de um objeto, considerando as permissões do usuário executor?

- **A)** SHOW PARTITIONS study.gold.sales;
- **B)** SHOW JOBS ON TABLE study.gold.sales;
- **C)** SHOW GRANTS ON TABLE study.gold.sales;
- **D)** SHOW FILES ON TABLE study.gold.sales;

### 16. Um engenheiro precisa criar tabelas em study.silver e já tem privilégios de uso dos ancestrais. Qual privilégio é adequado?

- **A)** CREATE CATALOG no metastore.
- **B)** READ VOLUME em qualquer volume.
- **C)** CREATE TABLE no schema study.silver.
- **D)** SELECT na tabela que ainda não existe.

### 17. Qual prática é recomendada para execução não humana de jobs produtivos?

- **A)** Service principal com privilégios mínimos e configuração de execução apropriada.
- **B)** Conta pessoal de administrador compartilhada.
- **C)** Concessão irrestrita de ALL PRIVILEGES a todos os usuários.
- **D)** Senha armazenada no notebook.

### 18. Um principal possui MANAGE em uma tabela, mas não tem SELECT nem acesso via grupo. Pode-se presumir que já consiga ler todos os registros?

- **A)** Sim; MANAGE implica sempre SELECT.
- **B)** Não; porque MANAGE impede qualquer gestão.
- **C)** Sim; todos os usuários do workspace leem qualquer tabela.
- **D)** Não; MANAGE permite gerir privilégios, não concede automaticamente leitura.

### 19. Qual a diferença entre o DENY SQL clássico e a modalidade ABAC DENY para objetos UC?

- **A)** DENY clássico funciona em todo UC e ABAC DENY não existe.
- **B)** DENY clássico não é suportado por Unity Catalog; ABAC DENY é política Beta baseada em tags em ambiente compatível.
- **C)** São dois nomes para REVOKE SELECT indistintamente.
- **D)** Ambos apagam registros da tabela de dados.

### 20. Em ambiente compatível com a política ABAC DENY Beta, um usuário tem SELECT herdado e uma política DENY aplicável ao mesmo privilégio. Qual deve prevalecer?

- **A)** O privilégio do usuário mais novo.
- **B)** A política DENY aplicável.
- **C)** O grant herdado de schema sempre.
- **D)** A operação executada mais recentemente.

### 21. Uma empresa quer que gerentes da região SUL vejam somente registros dessa região na mesma tabela. Qual controle de tabela atende?

- **A)** Row filter baseado em região e identidade/grupo.
- **B)** OPTIMIZE CLUSTER BY região.
- **C)** Column mask que substitui a região mas deixa todos os registros.
- **D)** GRANT CREATE TABLE para gerentes.

### 22. O time quer permitir leitura de todos os clientes, mas esconder e-mail para usuários fora de pii_admin. Qual solução é apropriada?

- **A)** DROP COLUMN email a cada consulta.
- **B)** Column mask com UDF que verifica o grupo do usuário.
- **C)** Desabilitar SELECT para a tabela inteira, inclusive administradores.
- **D)** Row filter que elimina todos os clientes.

### 23. Para aplicar row filter, qual tipo de retorno da função é apropriado?

- **A)** TIMESTAMP.
- **B)** ARRAY<STRING> obrigatoriamente.
- **C)** STRUCT com todos os campos.
- **D)** BOOLEAN.

### 24. Para distinguir membros de um grupo de conta dentro de uma função de masking, qual função pode ser usada?

- **A)** count_distinct('pii_admin')
- **B)** is_account_group_member('pii_admin')
- **C)** spark_partition_id()
- **D)** current_catalog()

### 25. Uma mask UDF recebe e retorna STRING. Em qual coluna o uso simples corresponde aos tipos adequados?

- **A)** ARRAY<INT> sem adaptação de tipos.
- **B)** email STRING.
- **C)** valor INT sem adaptação de tipos.
- **D)** data TIMESTAMP sem adaptação de tipos.

### 26. Uma tabela possui column mask configurada, mas o usuário não possui SELECT. Qual resultado se espera?

- **A)** Consegue consultar por causa do masking.
- **B)** Recebe automaticamente CREATE TABLE.
- **C)** Passa a acessar todas as colunas mascaradas sem SELECT.
- **D)** Continua sem direito de consultar os dados da tabela.

### 27. A equipe tem 200 tabelas contendo campos confidenciais com regras iguais. Qual mecanismo facilita uniformizar a proteção sem configurar máscara de forma independente em cada tabela?

- **A)** ABAC com governed tags e políticas aplicadas no escopo da hierarquia.
- **B)** Renomear colunas manualmente em todas as tabelas.
- **C)** Executar VACUUM após cada consulta.
- **D)** Dar SELECT irrestrito e usar políticas escritas apenas em README.

### 28. Uma coluna recebe governed tag sensitivity=pii, mas nenhuma política de filtro ou máscara se refere a essa tag. O que acontece?

- **A)** A coluna é automaticamente eliminada.
- **B)** A coluna é criptografada e nunca mais acessada pelo administrador.
- **C)** A tag classifica o objeto; sozinha não altera os valores das consultas.
- **D)** Todos os usuários recebem SELECT nessa coluna.

### 29. Uma regra de proteção deve ser exclusiva para uma tabela específica e depende de função específica. Qual opção é mais direta?

- **A)** Criar uma política de permissão no firewall do notebook.
- **B)** Trocar o tipo Delta por CSV.
- **C)** Usar o histórico de Job run para esconder a coluna.
- **D)** Aplicar row filter ou column mask na própria tabela conforme necessidade.

### 30. Após configurar row filter e column mask, qual teste valida melhor a autorização?

- **A)** Verificar só a contagem total de tabelas no schema.
- **B)** Testar apenas com a conta do proprietário.
- **C)** Desativar a política e verificar a tabela original.
- **D)** Consultar dados fictícios como principal autorizado e não autorizado, confirmando linhas e valores, além de garantir grants mínimos.

