# Simulado FULL A

45 questões / 90 minutos. Seleção mista do banco autoral de 210 questões. A e B não se repetem dentro desta modalidade; podem coincidir entre modalidades. Sem garantia de distribuição real. Responda antes de consultar as respostas.

### 01. O Bronze contém um pedido com um array items. Para gerar uma linha Silver por item, preservando o identificador do pedido, qual operação é apropriada?

- **A)** union com a tabela vazia
- **B)** drop('items')
- **C)** groupBy('order_id').count()
- **D)** explode(items) combinado com order_id

### 02. Uma tabela gerenciada elegível possui predictive optimization habilitado. Qual conjunto de operações pode ser automatizado?

- **A)** DROP TABLE, TRUNCATE e DELETE sem critérios.
- **B)** GRANT, REVOKE e CREATE USER.
- **C)** OPTIMIZE, VACUUM e ANALYZE.
- **D)** CREATE WAREHOUSE e ALTER CLUSTER.

### 03. A coluna amount tem valores [10, NULL, 10, 20]. Quais resultados de COUNT(*), COUNT(amount) e COUNT(DISTINCT amount)?

- **A)** 4, 3, 3
- **B)** 4, 3, 2
- **C)** 4, 4, 3
- **D)** 3, 4, 2

### 04. Um job de produção já existe e a equipe quer passar a gerenciá-lo via bundle sem criar duplicata. Qual procedimento?

- **A)** Executar bundle deploy sem associação
- **B)** Mudar o nome do workspace
- **C)** Gerar configuração e fazer deployment bind para o ID existente
- **D)** Duplicar manualmente o job

### 05. Uma aplicação SaaS é suportada por Lakeflow Connect gerenciado. A equipe deseja reduzir código próprio de autenticação e ingestão incremental. Qual escolha é adequada?

- **A)** Notebook que consulta toda a API diariamente com token no código
- **B)** Um stream de arquivos local sem origem definida
- **C)** Managed connector do Lakeflow Connect
- **D)** COPY INTO diretamente a partir do endpoint HTTP sem staging

### 06. Qual comando lista concessões de um objeto, considerando as permissões do usuário executor?

- **A)** SHOW GRANTS ON TABLE study.gold.sales;
- **B)** SHOW FILES ON TABLE study.gold.sales;
- **C)** SHOW PARTITIONS study.gold.sales;
- **D)** SHOW JOBS ON TABLE study.gold.sales;

### 07. Categorias são identificadas por (country, category_code). O código pode repetir em países diferentes. Qual ligação evita cruzar categorias de países distintos?

- **A)** df.join(dim, ['country','category_code'])
- **B)** df.join(dim, 'category_code')
- **C)** df.crossJoin(dim)
- **D)** df.unionByName(dim)

### 08. Pedidos com customer_id nulo devem ir à quarentena. Qual filtro PySpark encontra os inválidos?

- **A)** df.filter(F.col('customer_id') == '')
- **B)** df.filter(F.col('customer_id').isNull())
- **C)** df.filter(F.col('customer_id') > 0)
- **D)** df.filter(F.col('customer_id') == None)

### 09. O campo amount de um JSON contém valores numéricos, mas a inferência padrão do Auto Loader o interpreta como string. Qual configuração orienta o tipo sem exigir que todo schema seja definido?

- **A)** maxBytesPerTrigger com amount DOUBLE
- **B)** checkpointLocation com amount DOUBLE
- **C)** cloudFiles.schemaHints com amount DOUBLE
- **D)** FORMAT_OPTIONS('header'='true')

### 10. O sistema recebe novos registros append-only em uma fonte de streaming. O objeto precisa processar cada novo registro incrementalmente. Qual padrão?

- **A)** Streaming table
- **B)** Materialized view usada apenas como snapshot manual
- **C)** Tabela Silver recriada sempre com overwrite
- **D)** View com refresh manual

### 11. Uma Silver não pode ser publicada se algum order_id estiver ausente. Qual ação de expectation identifica e interrompe a atualização do fluxo afetado?

- **A)** COALESCE(order_id, 'unknown')
- **B)** ON VIOLATION DROP ROW
- **C)** EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL UPDATE
- **D)** EXPECT (order_id IS NOT NULL) sem ação

### 12. O DAG indica três tarefas bem-sucedidas e uma falha por credencial temporária. A causa foi corrigida e a escrita é idempotente. Qual opção evita reprocessamento desnecessário?

- **A)** Repair run das tarefas afetadas e dependentes necessárias.
- **B)** Criar outra workspace e executar tudo.
- **C)** Desabilitar a autenticação do pipeline.
- **D)** Apagar todas as tabelas e começar novamente.

### 13. O driver encerra ao executar toPandas sobre 50 milhões de registros. Qual solução inicial é melhor?

- **A)** Manter processamento distribuído e coletar só resultado agregado ou amostra pequena.
- **B)** Aumentar número de partições sem reduzir dados retornados ao driver.
- **C)** Trocar todos os nomes das colunas.
- **D)** Usar mais uma chamada collect.

### 14. Com max concurrent runs = 1, chega novo disparo enquanto uma run está ativa. Como permitir que ele aguarde capacidade?

- **A)** Aumentar timeout da task
- **B)** Habilitar queueing
- **C)** Alterar Run if
- **D)** Desativar todos os triggers

### 15. Uma tabela relacional precisa ser ingerida via JDBC em PySpark. Qual API indica a leitura correta?

- **A)** spark.read.format('jdbc').option('url', url).option('dbtable', tabela).load()
- **B)** spark.readStream.format('cloudFiles').option('cloudFiles.format','jdbc')
- **C)** spark.sql('COPY INTO ... JDBC')
- **D)** spark.write.format('jdbc').load()

### 16. É necessário substituir amount por uma expressão derivada mantendo as outras colunas. Qual operação PySpark tem esse comportamento?

- **A)** withColumn('amount', F.col('quantity') * F.col('unit_price'))
- **B)** select('quantity', 'unit_price')
- **C)** drop('amount')
- **D)** withColumnRenamed('amount', 'quantity')

### 17. Uma tarefa de auditoria depende de duas tarefas, uma falhou e outra teve sucesso. Deve executar se alguma teve sucesso. Qual Run if?

- **A)** At least one succeeded
- **B)** All succeeded
- **C)** None failed
- **D)** All failed

### 18. Uma empresa quer criar tabela Delta e deixar Unity Catalog escolher e governar a localização e ciclo dos arquivos. Qual tipo usar?

- **A)** External table em diretório fixo.
- **B)** Managed table.
- **C)** Volume externo no lugar de tabela.
- **D)** Temporary view sem persistência.

### 19. Um engenheiro está configurando a leitura incremental de Parquet com Auto Loader. Qual expressão identifica corretamente o formato da fonte?

- **A)** spark.read.format('parquet').option('cloudFiles.enabled','true')
- **B)** spark.readStream.format('parquet').option('fileFormat','cloudFiles')
- **C)** spark.readStream.format('cloudFiles').option('cloudFiles.format','parquet')
- **D)** spark.readStream.format('delta').option('cloudFiles','parquet')

### 20. Precisa processar a mesma lógica para uma lista de 12 regiões, cada região com parâmetro diferente. Qual task?

- **A)** Run if
- **B)** SQL query
- **C)** If/else
- **D)** For each

### 21. O dashboard estima clientes únicos em uma massa muito grande, e o negócio aceita pequeno erro de estimativa. Qual função se encaixa?

- **A)** F.approx_count_distinct('customer_id')
- **B)** F.count('*')
- **C)** F.collect_list('customer_id')
- **D)** F.avg('customer_id')

### 22. Uma colega publicou commits mais recentes na branch remota. Qual operação sincroniza a cópia de trabalho?

- **A)** Bundle run
- **B)** Run now
- **C)** GRANT SELECT
- **D)** Pull

### 23. Uma tabela possui column mask configurada, mas o usuário não possui SELECT. Qual resultado se espera?

- **A)** Consegue consultar por causa do masking.
- **B)** Passa a acessar todas as colunas mascaradas sem SELECT.
- **C)** Recebe automaticamente CREATE TABLE.
- **D)** Continua sem direito de consultar os dados da tabela.

### 24. Uma dimensão de estados contém poucas linhas e a fato contém centenas de milhões. Qual opção pode diminuir shuffle no join, se couber na memória de cada executor?

- **A)** Cross join sem condição.
- **B)** Broadcast automático da tabela fato grande.
- **C)** Coletar a tabela fato no driver.
- **D)** Broadcast join da pequena dimensão.

### 25. Uma API corporativa oferece paginação por cursor, limites de requisição e não possui conector adequado. Qual solução é mais apropriada?

- **A)** Registrar o token em um arquivo público do Git
- **B)** Consultar apenas a primeira página periodicamente
- **C)** COPY INTO diretamente do endpoint sem cliente HTTP
- **D)** Notebook REST com paginação, estado incremental, retries e Lakeflow Jobs

### 26. A equipe tem 200 tabelas contendo campos confidenciais com regras iguais. Qual mecanismo facilita uniformizar a proteção sem configurar máscara de forma independente em cada tabela?

- **A)** Executar VACUUM após cada consulta.
- **B)** Dar SELECT irrestrito e usar políticas escritas apenas em README.
- **C)** ABAC com governed tags e políticas aplicadas no escopo da hierarquia.
- **D)** Renomear colunas manualmente em todas as tabelas.

### 27. O objetivo é testar um job uma única vez, com parâmetro de data de teste, sem programar novas execuções. Qual abordagem?

- **A)** File arrival
- **B)** Continuous
- **C)** Schedule diário
- **D)** Run now com parâmetros

### 28. Um DataFrame tem 5 linhas, todas distintas no conjunto completo de colunas, mas somente 3 order_id únicos. Qual técnica retorna uma linha por order_id sem garantir a versão escolhida?

- **A)** df.repartition(3, 'order_id')
- **B)** df.distinct()
- **C)** df.dropDuplicates(['order_id'])
- **D)** df.sort('order_id')

### 29. Um JSON passa a enviar uma string onde o schema espera um inteiro. A equipe quer preservar o valor inesperado para diagnosticar a origem. Qual recurso atende?

- **A)** Definir maxFilesPerTrigger=1
- **B)** Aplicar VACUUM no Bronze
- **C)** Usar rescuedDataColumn, como _rescued_data
- **D)** Desabilitar o checkpoint

### 30. Um COPY INTO processou cinco arquivos e o job foi executado de novo sem alterar a origem. Com as opções padrão e a tabela preservada, qual resultado é esperado?

- **A)** Nenhum desses cinco arquivos é carregado novamente
- **B)** Todos os cinco arquivos são anexados outra vez
- **C)** A carga falha porque os arquivos já existem
- **D)** A tabela é substituída por um snapshot vazio

### 31. A fonte CSV adicionou uma coluna compatível e a equipe autorizou ampliar a tabela Delta durante COPY INTO. Qual opção indica essa intenção?

- **A)** COPY_OPTIONS ('mergeSchema'='true')
- **B)** COPY_OPTIONS ('force'='true')
- **C)** TRUNCATE TABLE
- **D)** FORMAT_OPTIONS ('header'='true') apenas

### 32. Uma equipe desenvolve simultaneamente notebooks em Databricks e quer versionar alterações no GitHub. Qual recurso nativo usar?

- **A)** Lakeflow Connect
- **B)** Unity Catalog volumes
- **C)** Git folders
- **D)** SQL warehouse

### 33. Uma tabela Delta external elegível deve se tornar managed preservando a identificação, em Runtime suportado. Qual comando nativo avaliar?

- **A)** ALTER TABLE study.raw.events SET FORMAT CSV;
- **B)** RESTORE TABLE study.raw.events TO VERSION AS OF 1;
- **C)** GRANT MANAGE ON CATALOG study TO analysts;
- **D)** ALTER TABLE study.raw.events SET MANAGED;

### 34. Dois DataFrames possuem as colunas id e valor em ordens diferentes, com schema compatível. É necessário concatenar corretamente por nome e manter duplicatas. Qual método usar?

- **A)** union seguido por distinct
- **B)** join pelo id
- **C)** union sem reorganizar colunas
- **D)** unionByName

### 35. Qual evidência Git identifica precisamente o código implantado por uma execução de CI/CD?

- **A)** Hora aproximada do run
- **B)** Número de workers
- **C)** Nome do cluster
- **D)** Commit SHA

### 36. A organização usa classic jobs compute com início frequente e custo de espera elevado. Precisa reduzir a latência de provisionamento reutilizando instâncias ociosas, sem abandonar classic. O que avaliar?

- **A)** Time travel
- **B)** Unity Catalog masking
- **C)** Instance pools, considerando o custo cloud das instâncias ociosas
- **D)** Alterar o nome do workspace

### 37. Durante um commit, uma falha é detectada antes de sua conclusão. Qual propriedade ACID evita que uma mudança incompleta seja exposta como se tivesse sido concluída?

- **A)** Lineage
- **B)** Atomicidade
- **C)** Durabilidade
- **D)** Escalabilidade

### 38. Uma task tem limite de 20 minutos, mas processamento válido agora leva 30 minutos. A run aparece Timed Out. Que configuração revisar?

- **A)** Job parameter region
- **B)** File arrival trigger
- **C)** Task timeout
- **D)** Job display name

### 39. A equipe tem USE CATALOG e USE SCHEMA, mas não consegue ler uma tabela. Qual privilégio mínimo de leitura deve ser concedido?

- **A)** SELECT na tabela, direto ou via herança.
- **B)** MANAGE CATALOG no workspace.
- **C)** EXECUTE em qualquer notebook.
- **D)** CREATE VOLUME no schema.

### 40. A coluna amount_txt contém '17.50' ou 'inválido'. A conversão de strings válidas a DECIMAL deve funcionar e inválidas virar NULL. Qual expressão SQL utilizar?

- **A)** CAST(amount_txt AS DECIMAL(12,2)) com ANSI habilitado
- **B)** COALESCE(amount_txt, 0)
- **C)** TRY_CAST(amount_txt AS DECIMAL(12,2))
- **D)** COUNT(amount_txt)

### 41. Uma task dependente de upstream aparece excluída após um ramo não selecionado de If/else. Qual conclusão mais adequada?

- **A)** O caminho não selecionado pode não executar; confira condição e dependências
- **B)** O job inteiro rodou duas vezes
- **C)** Ela sempre sofreu erro no cluster
- **D)** Toda task excluída deve receber retries

### 42. Um arquivo CSV chega diariamente em horário imprevisível, e o processamento deve iniciar quando o dado estiver disponível. Qual trigger?

- **A)** Manual
- **B)** File arrival
- **C)** Scheduled 00h
- **D)** Continuous para sondar a cada segundo

### 43. Qual a diferença entre o DENY SQL clássico e a modalidade ABAC DENY para objetos UC?

- **A)** Ambos apagam registros da tabela de dados.
- **B)** DENY clássico não é suportado por Unity Catalog; ABAC DENY é política Beta baseada em tags em ambiente compatível.
- **C)** DENY clássico funciona em todo UC e ABAC DENY não existe.
- **D)** São dois nomes para REVOKE SELECT indistintamente.

### 44. Uma transformação Python executa uma vez por madrugada. Serverless Jobs está disponível e a workload atende seus requisitos. Qual escolha tende a evitar administração manual de clusters?

- **A)** Serverless compute para jobs
- **B)** Um notebook local sem agendamento
- **C)** SQL warehouse dedicado a dashboards
- **D)** Classic all-purpose sempre ativo

### 45. Qual arquivo é a raiz de configuração de um bundle Databricks?

- **A)** databricks.yml
- **B)** config.ini
- **C)** README.md
- **D)** requirements.txt

