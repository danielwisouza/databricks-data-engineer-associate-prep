# 07 — Gabarito comentado

Consulte somente depois de responder.

**01. D** — O namespace de três níveis distingue catálogos, schemas e objetos.

**02. A** — Managed é apropriada quando Unity Catalog administra localização e ciclo de arquivos.

**03. C** — External registra metadados enquanto mantém arquivos no local existente.

**04. C** — O ciclo dos arquivos external não é gerenciado por Unity Catalog.

**05. C** — Managed tem ciclo de vida gerenciado, com retenção e purga conforme configuração.

**06. B** — SET MANAGED converte o tipo da tabela; outros comandos não efetuam essa mudança.

**07. A** — UNSET MANAGED é rollback documentado para conversão elegível dentro de 14 dias.

**08. C** — DESCRIBE EXTENDED pode exibir o tipo e a localização; contagem não identifica tipo de armazenamento.

**09. D** — External location governa acesso ao caminho com storage credential.

**10. B** — Privilégios de uso são necessários, mas não autorizam leitura por si só.

**11. A** — USE CATALOG é pré-requisito de interação com objetos do catálogo.

**12. C** — SELECT no schema permite leitura por herança sem permitir alteração de dados.

**13. D** — REVOKE não elimina outras fontes de privilégios.

**14. A** — É necessário revisar a origem da concessão e outras vias de acesso.

**15. C** — SHOW GRANTS inspeciona privilégios no objeto; a visibilidade depende da autorização.

**16. C** — CREATE TABLE no schema autoriza a criação de tabelas sem abrir toda a administração.

**17. A** — Service principals permitem identidade não humana controlada sem compartilhar credenciais de pessoas.

**18. D** — Permissões de administração e leitura são distintas; o acesso a dados exige privilégios de dados e uso.

**19. B** — O guia cita deny; a documentação delimita o modelo legado e o mecanismo ABAC Beta.

**20. B** — A política DENY prevalece sobre grant do mesmo privilégio, segundo a documentação.

**21. A** — Row filter restringe as linhas retornadas segundo condição; masking não remove linhas.

**22. B** — Máscara modifica o valor visível para certas identidades preservando a coluna e demais dados.

**23. D** — A função indica se a linha é permitida através de um valor booleano.

**24. B** — A função verifica a associação do usuário executor ao grupo de conta.

**25. B** — A compatibilidade de tipos reduz conversões inesperadas e atende à regra de retorno da máscara.

**26. D** — Filtros e máscaras restringem acessos concedidos; não concedem o privilégio de leitura.

**27. A** — ABAC estabelece regras centralizadas que se aplicam a objetos compatíveis marcados.

**28. C** — A classificação precisa de uma política aplicável para controlar visibilidade; tag não é máscara por si só.

**29. D** — Para regras pontuais, controle direto em tabela pode ser mais simples que política global.

**30. D** — A validação deve usar identidades representativas e confirmar tanto os privilégios base quanto os filtros finos.

