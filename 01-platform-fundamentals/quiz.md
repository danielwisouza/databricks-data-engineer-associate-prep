# 01 — Questões de treino

30 questões originais, uma alternativa correta por questão. Não são perguntas reais da certificação.

### 01. Uma empresa tem um data lake em Parquet e um banco analítico separado. Ela quer reduzir cópias, usar SQL e PySpark sobre dados comuns e garantir alterações transacionais. Qual abordagem atende melhor?

- **A)** Persistir o data lake e replicar tudo em CSV no banco
- **B)** Lakehouse com tabelas Delta governadas pelo Unity Catalog
- **C)** Consultar os arquivos sem log e controlar alterações em planilhas
- **D)** Guardar dados exclusivamente no armazenamento local dos notebooks

### 02. Um job termina e seus executores são liberados. O que deve ocorrer com a tabela Delta que ele gravou com sucesso em armazenamento de objetos?

- **A)** Ela só pode ser lida se o mesmo cluster reiniciar
- **B)** Ela continua disponível a outro compute autorizado
- **C)** Ela desaparece porque os arquivos pertenciam à memória dos executores
- **D)** Ela passa a ser um arquivo temporário do workspace

### 03. No Azure Databricks, qual elemento executa efetivamente o processamento distribuído das transformações de um notebook Python?

- **A)** Unity Catalog metastore
- **B)** Compute plane
- **C)** Control plane
- **D)** Catalog Explorer

### 04. Duas equipes possuem workspaces vinculados ao mesmo metastore e precisam consumir uma tabela compartilhada. Qual condição ainda deve ser verificada?

- **A)** Os jobs devem executar no mesmo cluster
- **B)** O notebook precisa ser copiado entre workspaces
- **C)** Os workspaces e principais devem ter os acessos exigidos à tabela
- **D)** As duas equipes devem usar o mesmo arquivo CSV

### 05. No identificador analytics.silver.customers, qual elemento corresponde ao schema do Unity Catalog?

- **A)** O nome da tabela inteira
- **B)** customers
- **C)** analytics
- **D)** silver

### 06. Uma equipe quer guardar arquivos JSON de origem e imagens em um caminho governado, sem convertê-los imediatamente em tabelas. Qual objeto é apropriado?

- **A)** Unity Catalog volume
- **B)** SQL warehouse
- **C)** Delta history
- **D)** Lakeflow Job

### 07. O engenheiro precisa descobrir quais tabelas de entrada contribuíram para um dataset Gold, sem buscar manualmente todos os notebooks. Qual recurso é o mais adequado, quando disponível?

- **A)** Spark cache
- **B)** Job schedule
- **C)** Unity Catalog lineage
- **D)** Instance pool

### 08. Uma equipe cria uma tabela para uso interno e quer que o Unity Catalog cuide tanto dos metadados quanto do ciclo de vida dos arquivos. Qual tipo escolher?

- **A)** External table
- **B)** View
- **C)** Foreign table
- **D)** Managed table

### 09. Uma tabela Delta recebe arquivos Parquet e é consultada durante escritas concorrentes. Qual elemento permite determinar o snapshot válido?

- **A)** O nome do arquivo mais recente
- **B)** O horário do último notebook
- **C)** O log de transações Delta
- **D)** A configuração de autoscaling

### 10. Durante um commit, uma falha é detectada antes de sua conclusão. Qual propriedade ACID evita que uma mudança incompleta seja exposta como se tivesse sido concluída?

- **A)** Durabilidade
- **B)** Escalabilidade
- **C)** Atomicidade
- **D)** Lineage

### 11. Um DataFrame possui uma coluna extra não prevista pelo schema da tabela Delta. A evolução de schema não foi habilitada e a escrita é incompatível. Qual resultado é esperado?

- **A)** A gravação é rejeitada por incompatibilidade
- **B)** A coluna sempre é criada automaticamente
- **C)** Delta converte todos os campos em STRING
- **D)** Unity Catalog remove o catálogo

### 12. Uma nova coluna opcional precisa ser adicionada de forma controlada à tabela, preservando dados existentes. Qual conceito resolve a necessidade?

- **A)** Auto-termination
- **B)** Schema evolution
- **C)** Data skipping
- **D)** Time travel

### 13. Uma análise precisa comparar o total de uma tabela com o estado exatamente da versão 12, sem alterar o estado atual. Qual comando atende?

- **A)** RESTORE TABLE sales TO VERSION AS OF 12
- **B)** DESCRIBE sales
- **C)** SELECT * FROM sales VERSION AS OF 12
- **D)** VACUUM sales

### 14. Um analista quer identificar quem executou uma alteração em Delta, qual operação foi realizada e a versão gerada. Qual comando consulta o histórico de commits?

- **A)** DESCRIBE HISTORY sales
- **B)** OPTIMIZE sales
- **C)** DESCRIBE SCHEMA silver
- **D)** SHOW CATALOGS

### 15. Uma versão antiga da tabela não pode mais ser lida após a limpeza dos arquivos obsoletos usados por ela. Qual operação pode ter produzido esse efeito?

- **A)** VACUUM
- **B)** SELECT VERSION AS OF
- **C)** DESCRIBE HISTORY
- **D)** CREATE VIEW

### 16. Uma gravação incorreta alterou dados e a equipe quer tornar um estado histórico disponível como estado corrente, mantendo a sequência de versões. Qual recurso usar?

- **A)** SHOW CREATE TABLE
- **B)** DROP TABLE
- **C)** RESTORE TABLE
- **D)** SELECT VERSION AS OF

### 17. Uma aplicação precisa ler lotes e também consumir novos registros de uma mesma tabela transacional usando Spark. Qual característica Delta atende?

- **A)** Execução somente em memória
- **B)** Somente acesso por um conector ODBC
- **C)** Integração com APIs batch e Structured Streaming
- **D)** Uso obrigatório de um banco OLTP paralelo

### 18. Um desenvolvedor está iterando PySpark em um notebook sem configuração personalizada, com serverless notebooks disponível no workspace. Qual compute reduz a administração da infraestrutura?

- **A)** Serverless compute para notebooks
- **B)** Unity Catalog metastore
- **C)** Classic jobs compute usado como job recorrente
- **D)** SQL warehouse classic

### 19. Uma transformação Python executa uma vez por madrugada. Serverless Jobs está disponível e a workload atende seus requisitos. Qual escolha tende a evitar administração manual de clusters?

- **A)** SQL warehouse dedicado a dashboards
- **B)** Classic all-purpose sempre ativo
- **C)** Serverless compute para jobs
- **D)** Um notebook local sem agendamento

### 20. Analistas executam consultas SQL e dashboards com picos variáveis de usuários. Serverless está disponível e a equipe quer inicialização rápida e baixa gestão operacional. Qual escolha é mais adequada?

- **A)** Serverless SQL warehouse com escalonamento adequado
- **B)** Instance pool sem SQL warehouse
- **C)** Job compute configurado para nightly batch
- **D)** Classic single-node compute para notebooks

### 21. Um job Python depende de configuração de cluster específica não suportada pelo serverless. O ambiente exige essa configuração. Qual opção é a mais adequada?

- **A)** SQL warehouse para executar toda a lógica Python
- **B)** Alterar somente o catálogo de origem
- **C)** Serverless notebook sem verificar compatibilidade
- **D)** Classic jobs compute com configuração compatível

### 22. Qual afirmação melhor descreve a diferença entre serverless e classic compute do Azure Databricks?

- **A)** Classic não acessa tabelas Delta
- **B)** Serverless usa infraestrutura de compute gerenciada pelo Databricks, classic provisiona recursos na conta cloud do cliente
- **C)** Serverless não tem infraestrutura subjacente
- **D)** Serverless exige que o usuário instale manualmente o Databricks Runtime

### 23. Um compute classic de notebooks tem picos curtos de demanda de processamento. Qual mecanismo ajusta a quantidade de workers dentro de limites configurados?

- **A)** VACUUM
- **B)** Schema evolution
- **C)** Auto-termination
- **D)** Autoscaling

### 24. Um cluster all-purpose fica ligado após o expediente sem usuários. Qual configuração classic é mais diretamente útil para evitar consumo dessa ociosidade?

- **A)** Alterar o formato Delta para Parquet
- **B)** Aumentar o limite mínimo de workers
- **C)** Reexecutar o último notebook periodicamente
- **D)** Auto-termination com intervalo de inatividade adequado

### 25. Uma ETL em DataFrames usa muitos joins e agregações suportados; a equipe quer testar um motor nativo vetorizado sem reescrever a lógica. Qual recurso?

- **A)** Unity Catalog volume
- **B)** Lakeflow Connect
- **C)** Catalog Explorer
- **D)** Photon

### 26. A organização usa classic jobs compute com início frequente e custo de espera elevado. Precisa reduzir a latência de provisionamento reutilizando instâncias ociosas, sem abandonar classic. O que avaliar?

- **A)** Time travel
- **B)** Instance pools, considerando o custo cloud das instâncias ociosas
- **C)** Unity Catalog masking
- **D)** Alterar o nome do workspace

### 27. Uma equipe precisa de notebooks interativos em classic compute compartilhado entre vários usuários, cada qual com sua própria identidade e controles de Unity Catalog. Qual modo, se as funcionalidades necessárias forem suportadas?

- **A)** Standard access mode
- **B)** Um SQL warehouse configurado como job cluster
- **C)** Apenas um workspace sem controle de acesso
- **D)** Dedicated reservado para um único usuário

### 28. A equipe compara o gasto de um cluster classic na nuvem. Qual avaliação é mais completa?

- **A)** Somente memória do driver
- **B)** Apenas preço nominal de um DBU sem duração
- **C)** Consumo Databricks por SKU e tempo de execução, mais infraestrutura cloud e outros custos aplicáveis
- **D)** Somente quantidade de linhas Delta

### 29. Um job serverless completa em oito minutos e um classic em quinze minutos. Para escolher a alternativa mais econômica com desempenho suficiente, qual ação é correta?

- **A)** Medir consumo/custo total das execuções representativas e comparar com a meta de latência
- **B)** Escolher serverless sem medir porque o tempo é menor
- **C)** Comparar somente o número de arquivos lidos
- **D)** Escolher classic porque sempre custa menos

### 30. Um administrador precisa medir consumo Databricks por produto e atribuir custos a equipes que usam tags configuradas. Qual fonte nativa consultar se tiver os privilégios?

- **A)** system.billing.usage e, para estimativa de valores, dados de preço aplicáveis
- **B)** O conteúdo do Git folder
- **C)** DESCRIBE HISTORY de cada tabela de vendas
- **D)** Spark UI executor logs exclusivamente

