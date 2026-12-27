# 02 — Data Ingestion and Loading

**Prova completa:** 21% | **Renovação:** 32%

- [Apresentação PowerPoint](02-data-ingestion.pptx)
- [30 questões de revisão](quiz.md)
- [Gabarito comentado](answers.md)
- [Pasta de laboratórios](notebooks/)

## Objetivos e conteúdo

### Ingestão: do sistema de origem ao Bronze

- Objetivo: capturar dados confiáveis em tabelas Delta governadas pelo Unity Catalog antes de aplicar regras de negócio.
- Batch processa um conjunto delimitado; streaming processa dados continuamente ou por micro-lotes; incremental evita reler tudo.
- Escolha orientada por latência requerida, volume, frequência de chegada, formato e suporte do conector.
- Exemplo: vendas CSV diárias em ADLS → COPY INTO ou Auto Loader → tabela Bronze.

### Batch, streaming e incremental

- Batch: spark.read ou SQL processa o recorte disponível naquele instante. Ideal para snapshots e cargas periódicas.
- Incremental: lê apenas novidades desde o último estado; pode ser executado em lote agendado ou em streaming.
- Streaming: spark.readStream acompanha uma fonte e usa checkpoint para retomar progresso; micro-batches não exigem leitura registro a registro.
- Trigger AvailableNow processa os dados disponíveis e encerra a consulta, preservando o checkpoint para o próximo disparo.

### Escolhendo fontes e caminhos governados

- Use volumes do Unity Catalog para arquivos não tabulares, como /Volumes/lab/bronze/landing/orders/; external locations governam caminhos de object storage.
- Arquivos locais podem ser enviados pela interface Add data a volumes ou carregados em tabelas; não use caminhos locais do seu notebook como se fossem storage compartilhado.
- Para uma tabela Delta, use nomes de três níveis: catalog.schema.table. Confirme USE CATALOG, USE SCHEMA e direitos de leitura/escrita necessários.
- Guarde checkpoints e dados de staging em caminhos dedicados com permissões adequadas, separados dos arquivos de entrada.

### COPY INTO: carga incremental por SQL

- COPY INTO lab.bronze.orders FROM '/Volumes/lab/bronze/landing/orders/' FILEFORMAT = CSV FORMAT_OPTIONS ('header' = 'true');
- Crie a tabela Delta previamente, com schema explícito; a origem contém os arquivos compatíveis.
- A operação ignora arquivos já carregados por padrão: repetir o mesmo comando é seguro para a identidade do arquivo.
- Use FILES ou PATTERN quando precisar selecionar subconjuntos de arquivos; não confunda idempotência de arquivo com unicidade da chave de negócio.

### COPY INTO: schema, validação e limites

- FORMAT_OPTIONS controla parsing, como header, delimiter e inferSchema; COPY_OPTIONS controla aspectos da carga, como mergeSchema e force.
- COPY_OPTIONS ('mergeSchema' = 'true') permite evolução do schema de destino compatível; avalie mudanças antes de habilitar.
- VALIDATE permite testar os dados sem gravar na tabela. force=true força novo processamento de arquivos previamente carregados e exige cuidado.
- Para diretórios muito grandes, chegada frequente ou schema dinâmico, considere Auto Loader para descoberta eficiente e processamento escalável.

### Auto Loader: ingestão incremental de arquivos

- Fonte Spark Structured Streaming cloudFiles: spark.readStream.format('cloudFiles').option('cloudFiles.format','json').load(input_path).
- Especifique cloudFiles.schemaLocation para inferência/persistência de schema; configure checkpointLocation no writeStream.
- Use .trigger(availableNow=True).toTable('lab.bronze.events') para processamento incremental finito e repetível.
- O checkpoint controla quais arquivos foram processados. Preserve o mesmo checkpoint entre execuções da mesma consulta.

### Auto Loader: descoberta e recuperação

- Directory listing lista arquivos no caminho de origem; file events usam eventos de storage para descoberta mais eficiente em cenários de escala.
- Managed file events requer configuração compatível da external location e ambiente; não implica que todo evento seja processado instantaneamente.
- Configure um checkpoint distinto para cada carga independente; não compartilhe estado entre fontes ou consultas diferentes.
- Em caso de falha, investigue parsing, permissões, schema e checkpoint. Reiniciar com o mesmo estado evita uma carga completa acidental.

### Auto Loader: schema enforcement e evolution

- Schema enforcement verifica a compatibilidade da entrada com o schema esperado; schema evolution permite mudanças controladas, como colunas novas.
- cloudFiles.schemaHints orienta tipos na inferência; JSON e CSV normalmente inferem strings por padrão, a menos que inferColumnTypes seja habilitado.
- addNewColumns atualiza o schema ao detectar nova coluna, interrompe o stream e exige reinício; rescue preserva colunas desconhecidas em _rescued_data.
- _rescued_data contém dados não compatíveis (por exemplo, nomes ou tipos inesperados) para auditoria e correção; não é deduplicação.

### Lakeflow Connect: standard e managed

- Standard connectors permitem configurar a leitura via SQL, Spark e pipelines, como Auto Loader e conectores de streaming, com controle de transformação e estado.
- Managed connectors oferecem integração configurável com fontes empresariais suportadas; automação de autenticação específica, evolução, retries e ingestão incremental conforme o conector.
- Uma connection no Unity Catalog armazena dados de autenticação; USE CONNECTION permite usá-la sem expor a credencial diretamente.
- Valide disponibilidade por cloud, região, origem e versão antes de escolher o conector.

### CDC e fontes empresariais

- CDC (Change Data Capture) lê mudanças na origem: inserts, updates e deletes; não é equivalente a filtrar um CSV pelo nome do arquivo.
- Managed database connectors podem usar gateway de ingestão que captura snapshots e mudanças numa área de staging; o pipeline aplica essas mudanças a tabelas Delta.
- A origem precisa dos pré-requisitos de CDC, conectividade, credenciais e configuração apropriados. Alguns conectores oferecem leitura por consulta ou snapshot.
- Exemplo: SQL Server transacional com atualizações e exclusões → managed connector CDC suportado → tabela de destino incremental.

### Notebooks para JDBC, ODBC e REST

- JDBC: spark.read.format('jdbc').option('url',...).option('dbtable',...).load(); use credenciais seguras e configure paralelismo com atenção à origem.
- REST: cliente HTTP lê páginas e mantém o cursor/watermark; trate limites de taxa, falhas temporárias, timeout e repetição de chamadas.
- ODBC é outra opção de conectividade via driver/cliente quando apropriada; nem todo driver pode rodar em todo tipo de compute.
- Agende notebooks com Lakeflow Jobs; persista dados e estado incremental de forma consistente, sem tokens comprometidos no Git.

### JSON, objetos aninhados e dados não tabulares

- JSON pode conter structs e arrays. Preserve o payload original no Bronze quando necessário para rastrear mudanças e investigar erros.
- from_json interpreta uma coluna JSON usando schema especificado; explode expande elementos de arrays para linhas quando isso for necessário na transformação.
- Arquivos binários ou documentos podem ser mantidos em volumes governados e representados em tabelas por metadados e conteúdo extraído, conforme o caso.
- Escolha armazenamento e parser adequados ao formato; não suponha que uma tabela Delta automaticamente entenda todo tipo de documento.

### Matriz de decisão: caminho mais simples

- Carga de arquivos periódica, estável e moderada, equipe SQL: COPY INTO.
- Chegada frequente, milhões de arquivos ou schema em evolução: Auto Loader; execute AvailableNow se a latência de batch for suficiente.
- Fonte SaaS ou banco com managed connector compatível e necessidade de incremental/CDC: Lakeflow Connect gerenciado.
- API sem conector compatível, regras de paginação próprias ou necessidades específicas: notebook / custom connector com governança e Lakeflow Jobs.

### Laboratório: Bronze incremental reproduzível

- No seu catálogo de estudo, crie schema bronze e volume landing. Crie tabela Delta de pedidos e coloque dois CSVs com colunas order_id, amount e event_ts.
- Execute COPY INTO duas vezes; confirme que a contagem da segunda execução permanece igual. Adicione um terceiro arquivo e confira o aumento esperado.
- Em outro diretório, use arquivos JSON e Auto Loader com schemaLocation/checkpointLocation exclusivos, trigger AvailableNow e tabela separada.
- Adicione uma coluna inesperada; teste rescue, consulte _rescued_data e documente o resultado. Registre SQL/PySpark, counts, capturas e suas decisões no README.

## Referências oficiais

- <https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf>
- <https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into>
- <https://docs.databricks.com/aws/en/sql/language-manual/delta-copy-into>
- <https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/schema>
- <https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/production>
- <https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/auto-loader/faq/>
- <https://docs.databricks.com/aws/en/ingestion/overview>
- <https://docs.databricks.com/aws/en/connect/managed-ingestion>
- <https://docs.databricks.com/aws/en/getting-started/starter-journey/access-your-data/managed-connectors/>
- <https://docs.databricks.com/aws/en/structured-streaming/triggers>
- <https://docs.databricks.com/aws/en/connect/jdbc-connection>
- <https://docs.databricks.com/aws/en/pyspark/reference/classes/dataframereader/jdbc>
- <https://docs.databricks.com/aws/en/pyspark/reference/functions/from_json>
- <https://docs.databricks.com/aws/en/volumes/privileges>
- <https://docs.databricks.com/aws/en/ingestion/cloud-object-storage/copy-into/unity-catalog>

## Conclua o módulo

- [ ] Expliquei o tema sem consulta.
- [ ] Executei os laboratórios aplicáveis e publiquei minhas evidências.
- [ ] Resolvi as 30 questões e registrei meus erros.
- [ ] Refiz os pontos fracos.
