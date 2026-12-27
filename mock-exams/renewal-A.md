# Simulado RENEWAL A

25 questões / 60 minutos. Seleção mista do banco autoral de 210 questões. A e B não se repetem dentro desta modalidade; podem coincidir entre modalidades. Sem garantia de distribuição real. Responda antes de consultar as respostas.

### 01. É preciso obter a soma de revenue por loja em PySpark com nome total_revenue. Qual expressão?

- **A)** df.groupBy('revenue').count()
- **B)** df.select('store_id').count()
- **C)** df.withColumn('total_revenue', F.col('revenue'))
- **D)** df.groupBy('store_id').agg(F.sum('revenue').alias('total_revenue'))

### 02. Qual ação do VACUUM exige cuidado com a janela de recuperação?

- **A)** Remoção dos arquivos não referenciados que ultrapassaram retenção, afetando versões antigas.
- **B)** Atualização de colunas em toda tabela.
- **C)** Criação de privilégios no catálogo.
- **D)** Criação de novos arquivos JSON por job.

### 03. Loja A tem 10 vendas com média de R$100; loja B tem 90 vendas com média de R$200. Qual é a média global ponderada pelo número de vendas?

- **A)** R$150
- **B)** R$100
- **C)** R$200
- **D)** R$190

### 04. Bronze e Silver concluíram; Gold falhou por dependência corrigida. Como evitar reexecutar Bronze sem necessidade?

- **A)** Duplicar o job completo
- **B)** Remover Gold do DAG
- **C)** Criar outro workspace
- **D)** Repair run com tarefas afetadas

### 05. Dois workloads Auto Loader independentes ingerem arquivos de regiões distintas na mesma tabela. Como configurar os checkpoints?

- **A)** Definir um checkpoint separado por workload
- **B)** Apagar a pasta de estado a cada execução
- **C)** Compartilhar exatamente o mesmo checkpoint para todas as fontes
- **D)** Usar o diretório de arquivos JSON como checkpoint

### 06. Uma regra de proteção deve ser exclusiva para uma tabela específica e depende de função específica. Qual opção é mais direta?

- **A)** Aplicar row filter ou column mask na própria tabela conforme necessidade.
- **B)** Criar uma política de permissão no firewall do notebook.
- **C)** Trocar o tipo Delta por CSV.
- **D)** Usar o histórico de Job run para esconder a coluna.

### 07. Onde guardar a senha de uma fonte externa usada pelo notebook implantado?

- **A)** Em variável hardcoded no notebook
- **B)** Em texto no databricks.yml
- **C)** No histórico de commits criptografada com Base64
- **D)** Em secret manager/secret scope autorizado, referenciado no runtime

### 08. Uma tabela tem 12 lojas e outra 5 grupos. O negócio quer todas as combinações possíveis e não existe chave de associação. Qual operação e número de registros?

- **A)** inner join; 5
- **B)** crossJoin; 60
- **C)** left join; 12
- **D)** union; 17

### 09. A fonte CSV adicionou uma coluna compatível e a equipe autorizou ampliar a tabela Delta durante COPY INTO. Qual opção indica essa intenção?

- **A)** FORMAT_OPTIONS ('header'='true') apenas
- **B)** COPY_OPTIONS ('force'='true')
- **C)** TRUNCATE TABLE
- **D)** COPY_OPTIONS ('mergeSchema'='true')

### 10. Um engenheiro tenta corrigir uma carga reexecutando COPY INTO com force=true sobre um conjunto de arquivos já ingeridos. Qual risco precisa ser avaliado?

- **A)** Alteração automática do formato para JSON
- **B)** Reprocessamento e possível duplicação dos registros
- **C)** Bloqueio permanente do schema
- **D)** Perda automática de todas as colunas

### 11. Dois DataFrames possuem as colunas id e valor em ordens diferentes, com schema compatível. É necessário concatenar corretamente por nome e manter duplicatas. Qual método usar?

- **A)** join pelo id
- **B)** union sem reorganizar colunas
- **C)** union seguido por distinct
- **D)** unionByName

### 12. O compute falha antes da primeira tarefa, com erro de acesso ao init script. Onde investigar?

- **A)** Chave de ordenação de uma tabela Gold.
- **B)** Latência do refresh do BI.
- **C)** Caminho do script, permissões da identidade do compute e logs de inicialização.
- **D)** Valor de countDistinct.

### 13. A ingestão recebe centenas de milhares de arquivos JSON diariamente. É preciso descobrir novos arquivos de maneira eficiente e manter estado. Qual ferramenta deve ser priorizada?

- **A)** COPY INTO force=true a cada minuto
- **B)** Auto Loader
- **C)** INSERT manual linha por linha
- **D)** spark.read de todo o histórico a cada hora

### 14. Uma task usa uma consulta SQL salva em um SQL warehouse. Qual tipo de task representa o objeto?

- **A)** SQL query
- **B)** For each
- **C)** Dashboard
- **D)** Pipeline

### 15. Um engenheiro precisa criar tabelas em study.silver e já tem privilégios de uso dos ancestrais. Qual privilégio é adequado?

- **A)** SELECT na tabela que ainda não existe.
- **B)** READ VOLUME em qualquer volume.
- **C)** CREATE TABLE no schema study.silver.
- **D)** CREATE CATALOG no metastore.

### 16. Um analista usa COPY INTO para anexar pedidos. Dois arquivos diferentes contêm o mesmo order_id. O que o engenheiro deve fazer para evitar duplicidade de negócio?

- **A)** Usar PATTERN para excluir todos os CSVs
- **B)** Deduplicar ou aplicar MERGE por uma chave de negócio definida
- **C)** Habilitar inferSchema para identificar chaves
- **D)** Confiar somente no histórico do COPY INTO

### 17. Como referenciar uma variável do bundle chamada catalog em um YAML?

- **A)** $catalog
- **B)** {{job.parameters.catalog}}
- **C)** {{tasks.catalog.values.catalog}}
- **D)** ${var.catalog}

### 18. Uma tabela de 100 pedidos deve manter todos os pedidos, inclusive aqueles sem loja cadastrada. Qual join com a dimensão store atende o requisito?

- **A)** inner
- **B)** right, com fatos no lado esquerdo
- **C)** cross
- **D)** left, com fatos no lado esquerdo

### 19. Um notebook validar define task value invalid_count. Qual referência correta na condição?

- **A)** dbutils.widgets.invalid_count
- **B)** {{tasks.validar.values.invalid_count}}
- **C)** ${var.invalid_count}
- **D)** {{validar.invalid_count}}

### 20. Qual distinção é correta entre Git push e bundle deploy?

- **A)** Git push publica recurso Databricks e bundle deploy só guarda commit
- **B)** São comandos equivalentes
- **C)** Ambos executam jobs de produção sempre
- **D)** Git push publica revisão no repositório; bundle deploy configura recursos no workspace de destino

### 21. O Auto Loader reinicia depois de uma indisponibilidade. Para retomar a ingestão e evitar reprocessamento desnecessário, qual medida é correta?

- **A)** Preservar o checkpoint da consulta original
- **B)** Criar uma tabela vazia no mesmo nome
- **C)** Mover a pasta de entrada depois de toda falha
- **D)** Forçar a leitura de todos os arquivos com allowOverwrites

### 22. Um stage de agregação possui muitas partições de shuffle muito grandes, gerando spill. Qual parâmetro pode controlar o número de partições SQL e deve ser testado com novas medições?

- **A)** spark.sql.files.ignoreCorruptFiles
- **B)** spark.sql.shuffle.partitions
- **C)** spark.sql.session.timeZone
- **D)** spark.driver.maxResultSize

### 23. Uma configuração aumenta spark.sql.shuffle.partitions de 8 para 200. Como verificar se funcionou?

- **A)** Comparar apenas o nome do worker.
- **B)** Comparar runs equivalentes e métricas de duração, overhead, spill e distribuição, validando resultado.
- **C)** Esperar obrigatoriamente redução de 25%.
- **D)** Considerar sucesso pelo simples fato de ter salvado a configuração.

### 24. O campo amount de um JSON contém valores numéricos, mas a inferência padrão do Auto Loader o interpreta como string. Qual configuração orienta o tipo sem exigir que todo schema seja definido?

- **A)** checkpointLocation com amount DOUBLE
- **B)** maxBytesPerTrigger com amount DOUBLE
- **C)** cloudFiles.schemaHints com amount DOUBLE
- **D)** FORMAT_OPTIONS('header'='true')

### 25. Um COPY INTO processou cinco arquivos e o job foi executado de novo sem alterar a origem. Com as opções padrão e a tabela preservada, qual resultado é esperado?

- **A)** A tabela é substituída por um snapshot vazio
- **B)** A carga falha porque os arquivos já existem
- **C)** Todos os cinco arquivos são anexados outra vez
- **D)** Nenhum desses cinco arquivos é carregado novamente

