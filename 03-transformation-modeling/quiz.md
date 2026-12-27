# 03 — Questões de treino

30 questões originais, uma alternativa correta por questão. Não são perguntas reais da certificação.

### 01. Uma ingestão recebe o JSON original de contratos. A equipe precisa preservar evidências para reprocessar sempre que a regra de classificação mudar. Onde armazenar esse dado próximo à origem?

- **A)** View temporária, sem persistência
- **B)** Bronze, com conteúdo e metadados de ingestão
- **C)** Silver, mantendo somente a última versão
- **D)** Gold, agregando contratos por loja

### 02. A coluna amount_txt contém '17.50' ou 'inválido'. A conversão de strings válidas a DECIMAL deve funcionar e inválidas virar NULL. Qual expressão SQL utilizar?

- **A)** TRY_CAST(amount_txt AS DECIMAL(12,2))
- **B)** COALESCE(amount_txt, 0)
- **C)** CAST(amount_txt AS DECIMAL(12,2)) com ANSI habilitado
- **D)** COUNT(amount_txt)

### 03. Pedidos com customer_id nulo devem ir à quarentena. Qual filtro PySpark encontra os inválidos?

- **A)** df.filter(F.col('customer_id').isNull())
- **B)** df.filter(F.col('customer_id') == None)
- **C)** df.filter(F.col('customer_id') == '')
- **D)** df.filter(F.col('customer_id') > 0)

### 04. É necessário substituir amount por uma expressão derivada mantendo as outras colunas. Qual operação PySpark tem esse comportamento?

- **A)** withColumnRenamed('amount', 'quantity')
- **B)** drop('amount')
- **C)** select('quantity', 'unit_price')
- **D)** withColumn('amount', F.col('quantity') * F.col('unit_price'))

### 05. Uma coluna tags é uma string 'x,y,z'. Que operação cria um array de três elementos antes de expandir em linhas?

- **A)** F.count('tags')
- **B)** F.split(F.col('tags'), ',')
- **C)** F.trim(F.col('tags'))
- **D)** F.explode(F.col('tags'))

### 06. O array items pode conter dois itens, estar vazio ou ser nulo. A análise precisa manter também uma linha para pedidos sem itens. Qual função usar?

- **A)** explode
- **B)** array_distinct
- **C)** collect_list
- **D)** explode_outer

### 07. Um DataFrame contém order_id e struct customer com campo city. Qual expressão seleciona city sem multiplicar linhas?

- **A)** F.collect_list('customer')
- **B)** F.split(F.col('customer'), '.')
- **C)** F.col('customer.city')
- **D)** F.explode('customer')

### 08. Uma tabela de 100 pedidos deve manter todos os pedidos, inclusive aqueles sem loja cadastrada. Qual join com a dimensão store atende o requisito?

- **A)** cross
- **B)** inner
- **C)** left, com fatos no lado esquerdo
- **D)** right, com fatos no lado esquerdo

### 09. Quais pedidos não têm registro correspondente na dimensão de clientes? Qual join retorna apenas os pedidos órfãos?

- **A)** left_anti
- **B)** inner
- **C)** left_semi
- **D)** cross

### 10. Categorias são identificadas por (country, category_code). O código pode repetir em países diferentes. Qual ligação evita cruzar categorias de países distintos?

- **A)** df.join(dim, ['country','category_code'])
- **B)** df.unionByName(dim)
- **C)** df.join(dim, 'category_code')
- **D)** df.crossJoin(dim)

### 11. Uma tabela tem 12 lojas e outra 5 grupos. O negócio quer todas as combinações possíveis e não existe chave de associação. Qual operação e número de registros?

- **A)** union; 17
- **B)** crossJoin; 60
- **C)** inner join; 5
- **D)** left join; 12

### 12. Em um left join entre 100 pedidos e lojas, saíram 112 registros. Cada loja deveria ter apenas uma versão ativa. O que investigar primeiro?

- **A)** Se o número de partições está acima de 100
- **B)** Se o join deveria ser cross
- **C)** Se o Spark ordenou as colunas
- **D)** Se existem múltiplas linhas correspondentes por chave na dimensão

### 13. Uma tabela de bilhões de vendas é unida a uma dimensão de 50 KB que cabe confortavelmente na memória dos executors. Qual opção pode evitar shuffle da tabela grande?

- **A)** fact.collect() e merge em Python
- **B)** fact.crossJoin(dim)
- **C)** fact.join(F.broadcast(dim), 'product_id')
- **D)** fact.union(dim)

### 14. Dois DataFrames possuem as colunas id e valor em ordens diferentes, com schema compatível. É necessário concatenar corretamente por nome e manter duplicatas. Qual método usar?

- **A)** union sem reorganizar colunas
- **B)** join pelo id
- **C)** unionByName
- **D)** union seguido por distinct

### 15. A carga de janeiro possui colunas order_id e amount; a de fevereiro adiciona channel. Como empilhar preservando a nova coluna e preencher janeiro com NULL?

- **A)** jan.unionByName(fev, allowMissingColumns=True)
- **B)** jan.union(fev)
- **C)** jan.join(fev, 'order_id', 'inner')
- **D)** jan.intersect(fev)

### 16. Em SQL, dois históricos trazem 70 e 50 linhas, sendo 10 linhas idênticas entre eles; não há duplicatas internas. Qual operador retorna as 120 linhas?

- **A)** EXCEPT
- **B)** UNION ALL
- **C)** UNION
- **D)** INTERSECT

### 17. Um DataFrame tem 5 linhas, todas distintas no conjunto completo de colunas, mas somente 3 order_id únicos. Qual técnica retorna uma linha por order_id sem garantir a versão escolhida?

- **A)** df.distinct()
- **B)** df.repartition(3, 'order_id')
- **C)** df.dropDuplicates(['order_id'])
- **D)** df.sort('order_id')

### 18. Há múltiplas versões por customer_id com updated_at e event_id, este último único. A Silver deve manter a mais recente com desempate pelo maior event_id. Qual estratégia é determinística?

- **A)** dropDuplicates(['customer_id'])
- **B)** distinct() no DataFrame inteiro
- **C)** groupBy('customer_id').count()
- **D)** row_number por customer_id, ordenado por updated_at DESC e event_id DESC; manter rn=1

### 19. Um MERGE atualiza uma tabela Silver usando order_id. A origem de uma carga contém versões conflitantes do mesmo pedido. Qual preparação evita ambiguidade na atualização?

- **A)** Reparticionar a tabela em uma única partição
- **B)** Executar VACUUM antes de todo MERGE
- **C)** Selecionar previamente uma única versão de origem por chave conforme a regra de precedência
- **D)** Converter o MERGE em cross join

### 20. A coluna amount tem valores [10, NULL, 10, 20]. Quais resultados de COUNT(*), COUNT(amount) e COUNT(DISTINCT amount)?

- **A)** 4, 3, 3
- **B)** 4, 3, 2
- **C)** 3, 4, 2
- **D)** 4, 4, 3

### 21. É preciso obter a soma de revenue por loja em PySpark com nome total_revenue. Qual expressão?

- **A)** df.withColumn('total_revenue', F.col('revenue'))
- **B)** df.groupBy('store_id').agg(F.sum('revenue').alias('total_revenue'))
- **C)** df.groupBy('revenue').count()
- **D)** df.select('store_id').count()

### 22. O dashboard estima clientes únicos em uma massa muito grande, e o negócio aceita pequeno erro de estimativa. Qual função se encaixa?

- **A)** F.approx_count_distinct('customer_id')
- **B)** F.avg('customer_id')
- **C)** F.collect_list('customer_id')
- **D)** F.count('*')

### 23. Loja A tem 10 vendas com média de R$100; loja B tem 90 vendas com média de R$200. Qual é a média global ponderada pelo número de vendas?

- **A)** R$200
- **B)** R$150
- **C)** R$100
- **D)** R$190

### 24. Analistas precisam de consultas mais rápidas sobre receita diária; a rotina pode atualizar resultados periodicamente e a consulta deve refletir alterações dos dados de origem após refresh. Qual objeto é mais apropriado?

- **A)** Tabela streaming somente append de totais sem tratar alterações
- **B)** Materialized view
- **C)** View temporária sem materialização
- **D)** Arquivo CSV manual

### 25. Uma equipe quer expor uma transformação SQL leve, refletindo o dado subjacente no momento de cada consulta, sem armazenar o resultado separadamente. Qual objeto?

- **A)** Tabela Delta criada por CTAS
- **B)** Streaming table
- **C)** View padrão
- **D)** Materialized view

### 26. O sistema recebe novos registros append-only em uma fonte de streaming. O objeto precisa processar cada novo registro incrementalmente. Qual padrão?

- **A)** Streaming table
- **B)** View com refresh manual
- **C)** Materialized view usada apenas como snapshot manual
- **D)** Tabela Silver recriada sempre com overwrite

### 27. Em Lakeflow Spark Declarative Pipelines, registros com amount negativo devem ser descartados, mas os válidos precisam seguir para o dataset. Qual expectativa SQL usar?

- **A)** EXPECT (amount >= 0) ON VIOLATION DROP ROW
- **B)** Nenhuma expectation; apenas logar a duração
- **C)** EXPECT (amount >= 0) ON VIOLATION FAIL UPDATE
- **D)** EXPECT (amount >= 0) sem ação

### 28. Uma Silver não pode ser publicada se algum order_id estiver ausente. Qual ação de expectation identifica e interrompe a atualização do fluxo afetado?

- **A)** EXPECT (order_id IS NOT NULL) sem ação
- **B)** ON VIOLATION DROP ROW
- **C)** EXPECT (order_id IS NOT NULL) ON VIOLATION FAIL UPDATE
- **D)** COALESCE(order_id, 'unknown')

### 29. Um stage de agregação possui muitas partições de shuffle muito grandes, gerando spill. Qual parâmetro pode controlar o número de partições SQL e deve ser testado com novas medições?

- **A)** spark.driver.maxResultSize
- **B)** spark.sql.files.ignoreCorruptFiles
- **C)** spark.sql.session.timeZone
- **D)** spark.sql.shuffle.partitions

### 30. Ao aumentar spark.sql.autoBroadcastJoinThreshold, um join passou a distribuir uma dimensão maior e algumas tarefas falham por pressão de memória. Qual abordagem é adequada?

- **A)** Mover o resultado completo ao driver com collect()
- **B)** Trocar todo join por crossJoin
- **C)** Aumentar indefinidamente o threshold
- **D)** Comparar planos e métricas; reduzir threshold ou evitar o broadcast inadequado e medir novamente

