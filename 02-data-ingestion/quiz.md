# 02 — Questões de treino

30 questões originais, uma alternativa correta por questão. Não são perguntas reais da certificação.

### 01. Uma empresa recebe 12 arquivos CSV por noite no ADLS. O layout é estável, a equipe usa SQL e quer carregar somente arquivos novos. Qual abordagem atende com menor complexidade?

- **A)** Consultar todos os CSVs novamente em cada execução
- **B)** Usar COPY INTO em uma tabela Delta
- **C)** Recriar a tabela Delta diariamente
- **D)** Manter um stream contínuo sem checkpoint

### 02. Uma consulta Auto Loader deve executar às 06h, processar todas as novidades e desligar o compute ao concluir. Qual configuração é mais adequada?

- **A)** trigger(availableNow=True) em job agendado
- **B)** Trigger contínuo sem agendamento
- **C)** spark.read completo seguido de overwrite
- **D)** Trigger ProcessingTime com consulta indefinida

### 03. Um COPY INTO processou cinco arquivos e o job foi executado de novo sem alterar a origem. Com as opções padrão e a tabela preservada, qual resultado é esperado?

- **A)** Nenhum desses cinco arquivos é carregado novamente
- **B)** A tabela é substituída por um snapshot vazio
- **C)** Todos os cinco arquivos são anexados outra vez
- **D)** A carga falha porque os arquivos já existem

### 04. Um analista usa COPY INTO para anexar pedidos. Dois arquivos diferentes contêm o mesmo order_id. O que o engenheiro deve fazer para evitar duplicidade de negócio?

- **A)** Habilitar inferSchema para identificar chaves
- **B)** Confiar somente no histórico do COPY INTO
- **C)** Usar PATTERN para excluir todos os CSVs
- **D)** Deduplicar ou aplicar MERGE por uma chave de negócio definida

### 05. A área comercial envia um arquivo local para um exercício. Você quer guardá-lo de forma compartilhada e governada antes de carregar uma tabela. Qual destino é apropriado?

- **A)** Uma variável Python no driver
- **B)** Um volume Unity Catalog
- **C)** Um arquivo no Git contendo credenciais
- **D)** O diretório Downloads do computador do analista

### 06. A ingestão recebe centenas de milhares de arquivos JSON diariamente. É preciso descobrir novos arquivos de maneira eficiente e manter estado. Qual ferramenta deve ser priorizada?

- **A)** COPY INTO force=true a cada minuto
- **B)** spark.read de todo o histórico a cada hora
- **C)** INSERT manual linha por linha
- **D)** Auto Loader

### 07. Um engenheiro está configurando a leitura incremental de Parquet com Auto Loader. Qual expressão identifica corretamente o formato da fonte?

- **A)** spark.readStream.format('parquet').option('fileFormat','cloudFiles')
- **B)** spark.readStream.format('delta').option('cloudFiles','parquet')
- **C)** spark.readStream.format('cloudFiles').option('cloudFiles.format','parquet')
- **D)** spark.read.format('parquet').option('cloudFiles.enabled','true')

### 08. Dois workloads Auto Loader independentes ingerem arquivos de regiões distintas na mesma tabela. Como configurar os checkpoints?

- **A)** Apagar a pasta de estado a cada execução
- **B)** Compartilhar exatamente o mesmo checkpoint para todas as fontes
- **C)** Definir um checkpoint separado por workload
- **D)** Usar o diretório de arquivos JSON como checkpoint

### 09. O Auto Loader reinicia depois de uma indisponibilidade. Para retomar a ingestão e evitar reprocessamento desnecessário, qual medida é correta?

- **A)** Preservar o checkpoint da consulta original
- **B)** Criar uma tabela vazia no mesmo nome
- **C)** Forçar a leitura de todos os arquivos com allowOverwrites
- **D)** Mover a pasta de entrada depois de toda falha

### 10. O time quer aceitar uma coluna ainda não prevista, mas não quer alterar o schema automaticamente. Deve guardar os valores inesperados para análise. Qual modo utilizar?

- **A)** cloudFiles.schemaEvolutionMode='rescue'
- **B)** Converter todos os arquivos em Parquet e eliminar os campos novos
- **C)** cloudFiles.schemaEvolutionMode='none' sem captura
- **D)** cloudFiles.schemaEvolutionMode='failOnNewColumns'

### 11. Com Auto Loader configurado em addNewColumns, um novo atributo aparece no JSON. Qual comportamento normalmente ocorre?

- **A)** Apaga o schema anterior e os dados Bronze
- **B)** Detecta o atributo, atualiza schemaLocation e a consulta precisa reiniciar
- **C)** Ignora todo arquivo futuro permanentemente
- **D)** Converte automaticamente todas as colunas antigas em um único campo

### 12. Um JSON passa a enviar uma string onde o schema espera um inteiro. A equipe quer preservar o valor inesperado para diagnosticar a origem. Qual recurso atende?

- **A)** Aplicar VACUUM no Bronze
- **B)** Desabilitar o checkpoint
- **C)** Definir maxFilesPerTrigger=1
- **D)** Usar rescuedDataColumn, como _rescued_data

### 13. O campo amount de um JSON contém valores numéricos, mas a inferência padrão do Auto Loader o interpreta como string. Qual configuração orienta o tipo sem exigir que todo schema seja definido?

- **A)** maxBytesPerTrigger com amount DOUBLE
- **B)** cloudFiles.schemaHints com amount DOUBLE
- **C)** FORMAT_OPTIONS('header'='true')
- **D)** checkpointLocation com amount DOUBLE

### 14. Uma equipe usa Auto Loader com diretório contendo grande volume de arquivos. A external location suporta managed file events. Qual vantagem é esperada ao habilitá-los adequadamente?

- **A)** Deduplicação automática de order_id em todos os arquivos
- **B)** Conversão de cada arquivo para uma única linha
- **C)** Descoberta incremental mais eficiente do que listar toda a origem repetidamente
- **D)** Garantia de eventos em ordem de chave de negócio

### 15. Um engenheiro precisa verificar se os dados de um conjunto de arquivos são compatíveis antes de efetivamente executar COPY INTO. Qual opção é indicada?

- **A)** VALIDATE no COPY INTO
- **B)** DROP TABLE antes do COPY INTO
- **C)** force=true nas opções da carga
- **D)** OPTIMIZE na tabela de destino

### 16. Um COPY INTO deve carregar apenas arquivos cujo nome siga um padrão de vendas de determinado dia. Qual recurso é adequado?

- **A)** Aumentar spark.sql.shuffle.partitions
- **B)** PATTERN ou FILES
- **C)** checkpointLocation
- **D)** schemaHints

### 17. A fonte CSV adicionou uma coluna compatível e a equipe autorizou ampliar a tabela Delta durante COPY INTO. Qual opção indica essa intenção?

- **A)** FORMAT_OPTIONS ('header'='true') apenas
- **B)** TRUNCATE TABLE
- **C)** COPY_OPTIONS ('mergeSchema'='true')
- **D)** COPY_OPTIONS ('force'='true')

### 18. Um engenheiro tenta corrigir uma carga reexecutando COPY INTO com force=true sobre um conjunto de arquivos já ingeridos. Qual risco precisa ser avaliado?

- **A)** Alteração automática do formato para JSON
- **B)** Bloqueio permanente do schema
- **C)** Perda automática de todas as colunas
- **D)** Reprocessamento e possível duplicação dos registros

### 19. Uma aplicação SaaS é suportada por Lakeflow Connect gerenciado. A equipe deseja reduzir código próprio de autenticação e ingestão incremental. Qual escolha é adequada?

- **A)** Um stream de arquivos local sem origem definida
- **B)** COPY INTO diretamente a partir do endpoint HTTP sem staging
- **C)** Managed connector do Lakeflow Connect
- **D)** Notebook que consulta toda a API diariamente com token no código

### 20. Uma fonte de eventos requer controle específico dos offsets e parsing customizado que o conector gerenciado não oferece. Qual abordagem permite maior controle?

- **A)** Criar um volume e esperar que ele consuma a fonte automaticamente
- **B)** Usar conector standard ou Structured Streaming com a configuração necessária
- **C)** Usar SQL INSERT manual a cada evento
- **D)** Reduzir a frequência de ingestão sem mudar a implementação

### 21. Um administrador configurou uma connection no Unity Catalog para um banco. Um engenheiro precisa usar a connection para criar uma pipeline sem receber a credencial em texto. Qual privilégio da connection deve ser avaliado?

- **A)** READ VOLUME
- **B)** USE CONNECTION
- **C)** MODIFY ON TABLE
- **D)** SELECT ON SCHEMA

### 22. Um SQL Server transacional precisa replicar inserções, alterações e exclusões para uma tabela Delta, sem um full load diário. A origem atende aos pré-requisitos e possui conector CDC gerenciado disponível. Qual método melhor atende?

- **A)** Lakeflow Connect com CDC
- **B)** Filtrar a tabela somente por data de criação
- **C)** Criar tabela externa apontando diretamente ao banco
- **D)** COPY INTO com arquivos CSV sem registro de operações

### 23. O gateway de ingestão de um managed database connector captura mudanças, mas a equipe quer executar a aplicação dessas mudanças em horários definidos. Qual arquitetura descreve essa separação?

- **A)** Notebook REST elimina a necessidade de captura e estado
- **B)** Gateway grava diretamente um dashboard a cada alteração
- **C)** O checkpoint do Auto Loader lê o log SQL sem conector
- **D)** Gateway captura mudanças e staging; pipeline aplica os dados ao destino no cronograma

### 24. Uma API corporativa oferece paginação por cursor, limites de requisição e não possui conector adequado. Qual solução é mais apropriada?

- **A)** Registrar o token em um arquivo público do Git
- **B)** Notebook REST com paginação, estado incremental, retries e Lakeflow Jobs
- **C)** COPY INTO diretamente do endpoint sem cliente HTTP
- **D)** Consultar apenas a primeira página periodicamente

### 25. Uma tabela relacional precisa ser ingerida via JDBC em PySpark. Qual API indica a leitura correta?

- **A)** spark.readStream.format('cloudFiles').option('cloudFiles.format','jdbc')
- **B)** spark.sql('COPY INTO ... JDBC')
- **C)** spark.read.format('jdbc').option('url', url).option('dbtable', tabela).load()
- **D)** spark.write.format('jdbc').load()

### 26. Um notebook lê um banco por JDBC e a equipe deseja acelerar a ingestão distribuindo a leitura. O que precisa ser considerado?

- **A)** Definir partitionColumn, limites e numPartitions apropriados ao banco e ao volume
- **B)** Aumentar numPartitions indefinidamente sem consultar a origem
- **C)** Trocar a tabela destino para view temporária
- **D)** Usar checkpoint de Auto Loader como particionador JDBC

### 27. Uma API disponibiliza registros com updated_at e paginação. Qual estratégia incremental deve ser adotada para evitar avançar o estado antes de uma carga bem-sucedida?

- **A)** Persistir watermark/cursor somente após confirmar o processamento e a persistência
- **B)** Escolher a maior data local, independentemente da origem
- **C)** Resetar o watermark para hoje durante cada retry
- **D)** Atualizar o watermark antes de ler a primeira página

### 28. Uma coluna payload contém texto JSON com objetos aninhados. Um engenheiro precisa acessar os campos tipados. Qual função Spark SQL/PySpark é apropriada?

- **A)** concat(payload, payload)
- **B)** dropDuplicates(['payload'])
- **C)** from_json(payload, schema)
- **D)** sum(payload)

### 29. O Bronze contém um pedido com um array items. Para gerar uma linha Silver por item, preservando o identificador do pedido, qual operação é apropriada?

- **A)** groupBy('order_id').count()
- **B)** union com a tabela vazia
- **C)** drop('items')
- **D)** explode(items) combinado com order_id

### 30. Um projeto deve armazenar PDFs originais e seus metadados para extração posterior. Qual desenho é mais apropriado?

- **A)** Executar MERGE em PDFs sem parser
- **B)** Converter todos os PDFs em números inteiros
- **C)** Criar apenas uma tabela CSV de caminhos no desktop
- **D)** Guardar arquivos em volume governado e registrar metadados/resultado em tabela Delta

