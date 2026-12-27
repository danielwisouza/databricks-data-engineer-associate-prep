# 03 — Data Transformation and Modeling

**Prova completa:** 22% | **Renovação:** 24%

- [Apresentação PowerPoint](03-transformation-modeling.pptx)
- [30 questões de revisão](quiz.md)
- [Gabarito comentado](answers.md)
- [Pasta de laboratórios](notebooks/)

## Objetivos e conteúdo

### Objetivos de aprendizagem

- Transformar dados brutos da Bronze em tabelas Silver confiáveis usando PySpark ou SQL, preservando rastreabilidade.
- Combinar DataFrames com joins, unions e manipulação de estruturas aninhadas.
- Aplicar deduplicação, agregações e regras de qualidade; distinguir tabelas, views, materialized views e streaming tables.
- Identificar configurações Spark relevantes, relacioná-las ao gargalo e medir novamente.

### Medallion Architecture: Bronze → Silver → Gold

- Bronze: persistência de dados próximos ao formato da origem; preserve conteúdo e metadados de ingestão para reprocessar.
- Silver: dados tipados, limpos, deduplicados e enriquecidos; mantenha o detalhe necessário para novas análises.
- Gold: objetos orientados ao consumo, como dimensões, fatos, indicadores ou resultados pré-agregados.
- Exemplo de vendas: bronze.orders_raw → silver.orders_clean → gold.sales_daily. Não descarte evidência de origem ao limpar.

### Limpeza de dados e padronização

- Inspecione schema (printSchema) e tipos antes de transformar; selecione apenas colunas necessárias para a etapa.
- SQL: TRY_CAST(amount AS DECIMAL(12,2)) AS amount evita erro para strings malformadas em conversões suportadas; o resultado inválido vira NULL.
- Use trim/upper para normalizar códigos; trate nulos segundo o significado do campo, sem assumir que todos representam zero.
- Preserve registros rejeitados em quarentena com motivo; aplique filtros apenas após documentar a regra.
- Grave Silver com .write.format('delta').mode('append').saveAsTable('sales.silver.orders') somente se a estratégia de append for adequada.

### Operações de colunas e linhas

- select escolhe expressões; withColumn adiciona ou substitui uma coluna; withColumnRenamed renomeia; drop remove.
- where ou filter restringe linhas com condições booleanas; em PySpark use & e | com condições entre parênteses.
- split transforma texto delimitado em array; explode gera uma linha por elemento; explode_outer mantém uma linha nula para arrays vazios/nulos.
- Use F.col('customer.address.city') para acessar um campo de struct; compare a granularidade antes e depois do explode.
- Exemplo: df.select('order_id', F.explode_outer('items').alias('item')).

### Joins e cardinalidade

- inner: somente chaves correspondentes; left: preserva todas as linhas do lado esquerdo e preenche o lado direito sem correspondência com NULL.
- Full outer mantém linhas dos dois lados; left anti identifica registros sem correspondência (útil para validar integridade).
- df.join(dim, ['store_id','product_id'], 'left') exige correspondência nas duas chaves; a granularidade precisa estar clara.
- crossJoin produz produto cartesiano: 10 lojas × 4 categorias = 40 pares.
- Verifique unicidade da dimensão e contagem antes/depois: correspondências múltiplas podem multiplicar fatos.

### Broadcast join e escolhas de execução

- Quando a dimensão é pequena e cabe na memória, F.broadcast(dim) pode distribuí-la aos executors e evitar shuffle da tabela grande no join.
- Exemplo: fact.join(F.broadcast(dim), 'product_id', 'left'). Evite broadcast de tabelas grandes, pois pode causar problemas de memória.
- O limite automático é influenciado por spark.sql.autoBroadcastJoinThreshold e estatísticas; planos podem ser adaptados pelo AQE.
- Compare df.explain('formatted') e as métricas no Spark UI; não presuma que toda dica de join é benéfica.

### Union por posição e por nome

- SQL UNION remove duplicatas; UNION ALL preserva todos os registros. Em PySpark, union preserva duplicatas (equivale a UNION ALL).
- DataFrame.union resolve colunas por posição, mesmo se nomes forem diferentes: valide tipos e ordem.
- unionByName resolve colunas pelo nome. allowMissingColumns=True preenche ausências com NULL; os tipos compatíveis continuam importantes.
- Exemplo: sales_jan.unionByName(sales_feb, allowMissingColumns=True).
- Union concatena linhas; join combina informações de tabelas relacionadas.

### Deduplicação e atualização determinística

- distinct remove linhas idênticas; dropDuplicates(['order_id']) verifica duplicidade apenas pela chave, sem garantir qual versão será mantida.
- Para escolher a versão mais recente por chave, use Window.partitionBy('order_id').orderBy(F.desc('updated_at'), F.desc('event_id')).
- Adicione F.row_number().over(w), filtre rn = 1 e remova a coluna auxiliar; inclua critério único de desempate.
- Em ingestão incremental, use MERGE com chave de negócio e regra de atualização; elimine múltiplas linhas de origem conflitantes antes.
- Em streaming, watermark e deduplicação delimitam o estado quando usados adequadamente; não descarte eventos válidos sem regra de atraso.

### Agregações e métricas

- DataFrame.groupBy('store_id').agg(F.sum('amount').alias('revenue'), F.count('*').alias('orders')).
- COUNT(*) contabiliza linhas; COUNT(col) ignora NULL; COUNT(DISTINCT col) contabiliza valores únicos não nulos.
- approx_count_distinct estima cardinalidade com custo potencialmente menor, útil quando aproximação é aceitável; para auditoria exata, use count_distinct.
- AVG/mean ignora NULL; é importante definir como nulos representam informação ausente.
- Não faça média de médias sem ponderar quando grupos possuem tamanhos diferentes; preserve numerador e denominador.

### Objetos Gold e consumo analítico

- Tabela Delta: dados fisicamente persistidos, atualizados por um comando ou pipeline; adequada a fatos/dimensões com estratégia própria de atualização.
- View padrão: definição lógica que calcula a consulta quando acessada; útil para abstração sem persistir resultados.
- Materialized view: resultado persistido e atualizado através de refresh; pode usar atualização incremental quando suportada e recalcular integralmente quando necessário.
- Streaming table: processa novos registros incrementalmente; use padrão adequado à origem, como AUTO CDC para mudanças de registros.
- Exemplo: CREATE MATERIALIZED VIEW sales.gold.revenue_daily AS SELECT sale_date, SUM(amount) AS revenue FROM sales.silver.orders GROUP BY sale_date.

### Qualidade: expectativas, validação e quarentena

- Regras de negócio: chave não nula, valor ≥ 0, domínio de status válido; defina se violação aceita, excluída ou bloqueante.
- Em Lakeflow Spark Declarative Pipelines, EXPECT registra violações e mantém registros; ON VIOLATION DROP ROW exclui inválidos; FAIL UPDATE interrompe a atualização do fluxo afetado.
- Exemplo SQL de constraint no dataset: CONSTRAINT valid_amount EXPECT (amount >= 0) ON VIOLATION DROP ROW.
- Registre rejeições separadamente se precisar recuperá-las; faça validações agregadas para unicidade, reconciliação e volume.
- Acompanhe métricas de expectativas e contagens; uma regra de linha não comprova por si só uma chave única global.

### Parâmetros Spark e custo da transformação

- spark.sql.shuffle.partitions controla partições de shuffle para joins e agregações; mais partições reduzem tamanho por tarefa, mas geram overhead.
- spark.default.parallelism referencia paralelismo padrão para operações RDD quando não há número explícito; não equivale ao ajuste de shuffle SQL.
- spark.executor.memory ajusta memória dos executors; spark.driver.memory a do driver no compute compatível. Evite collect() gigante.
- spark.sql.autoBroadcastJoinThreshold limita tamanho elegível ao broadcast automático; aumentá-lo indiscriminadamente pode causar falhas.
- AQE pode coalescer partições e adaptar planos; disponibilidade de ajuste depende do tipo de compute. Registre duração, spill e distribuição das tarefas antes/depois.

### Laboratório 1 — Bronze para Silver

- Crie dados fictícios de pedidos com order_id, updated_at, event_id, store_id, amount_txt e arrays de items; inclua nulos, duplicatas e valor inválido.
- Converta amount_txt com TRY_CAST para DECIMAL, normalize código de loja e separe inválidos (chave nula/valor inválido).
- Use row_number em Window para escolher a versão mais recente por pedido; adicione desempate determinístico.
- Enriqueça com uma pequena dimensão de lojas usando left join; identifique chaves sem correspondência com left anti.
- Compare contagens Bronze, rejeitados, duplicatas e Silver; valide que a chave do pedido é única antes de persistir.

### Laboratório 2 — Silver para Gold e diagnóstico

- Expanda o array de items e confira granularidade por order_id/item_id; não some o total integral do pedido após o explode.
- Crie uma tabela ou materialized view de receita diária por loja, conforme a necessidade de atualização e compute disponível.
- Teste COUNT(*) e COUNT(status) com nulos; compare contagem exata de clientes e aproximação, explicando quando cada opção serve.
- Observe explain('formatted'); compare join normal com broadcast de dimensão pequena usando os mesmos dados.
- Execute novamente a carga de teste: verifique se a regra de escrita evita duplicatas e documente resultados no repositório.

## Referências oficiais

- <https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf>
- <https://docs.databricks.com/aws/en/lakehouse/medallion>
- <https://docs.databricks.com/aws/en/pyspark/reference/classes/dataframe>
- <https://docs.databricks.com/aws/en/pyspark/reference/classes/dataframe/union>
- <https://docs.databricks.com/gcp/en/pyspark/reference/classes/dataframe/unionByName>
- <https://docs.databricks.com/gcp/en/pyspark/reference/classes/dataframe/join>
- <https://docs.databricks.com/aws/en/pyspark/reference/classes/dataframe/dropDuplicates>
- <https://docs.databricks.com/aws/en/pyspark/reference/functions/approx_count_distinct>
- <https://docs.databricks.com/aws/en/sql/language-manual/functions/try_cast>
- <https://docs.databricks.com/aws/en/sql/language-manual/functions/count>
- <https://docs.databricks.com/aws/en/ldp/expectations>
- <https://docs.databricks.com/aws/en/ldp/expectation-patterns>
- <https://docs.databricks.com/aws/en/data-engineering/tables-views>
- <https://docs.databricks.com/aws/en/ldp/concepts/materialized-views>
- <https://docs.databricks.com/aws/en/ldp/concepts/streaming-tables>
- <https://docs.databricks.com/aws/en/optimizations/spark-ui-guide/spark-memory-issues>
- <https://docs.databricks.com/aws/en/pyspark/reference/functions>
- <https://spark.apache.org/docs/latest/configuration.html>
- <https://spark.apache.org/docs/latest/sql-performance-tuning.html>

## Conclua o módulo

- [ ] Expliquei o tema sem consulta.
- [ ] Executei os laboratórios aplicáveis e publiquei minhas evidências.
- [ ] Resolvi as 30 questões e registrei meus erros.
- [ ] Refiz os pontos fracos.
