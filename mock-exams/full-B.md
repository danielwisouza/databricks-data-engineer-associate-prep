# Simulado FULL B

45 questões / 90 minutos. Seleção mista do banco autoral de 210 questões. A e B não se repetem dentro desta modalidade; podem coincidir entre modalidades. Sem garantia de distribuição real. Responda antes de consultar as respostas.

### 01. É preciso obter a soma de revenue por loja em PySpark com nome total_revenue. Qual expressão?

- **A)** df.select('store_id').count()
- **B)** df.groupBy('revenue').count()
- **C)** df.withColumn('total_revenue', F.col('revenue'))
- **D)** df.groupBy('store_id').agg(F.sum('revenue').alias('total_revenue'))

### 02. Uma fonte de eventos requer controle específico dos offsets e parsing customizado que o conector gerenciado não oferece. Qual abordagem permite maior controle?

- **A)** Reduzir a frequência de ingestão sem mudar a implementação
- **B)** Usar SQL INSERT manual a cada evento
- **C)** Criar um volume e esperar que ele consuma a fonte automaticamente
- **D)** Usar conector standard ou Structured Streaming com a configuração necessária

### 03. Analistas necessitam ler todas as tabelas atuais e futuras do schema reporting, sem escrever. Já possuem privilégios de uso apropriados. Qual concessão resolve?

- **A)** GRANT MANAGE ON SCHEMA study.reporting TO analysts;
- **B)** GRANT CREATE TABLE ON SCHEMA study.reporting TO analysts;
- **C)** GRANT MODIFY ON SCHEMA study.reporting TO analysts;
- **D)** GRANT SELECT ON SCHEMA study.reporting TO analysts;

### 04. O array items pode conter dois itens, estar vazio ou ser nulo. A análise precisa manter também uma linha para pedidos sem itens. Qual função usar?

- **A)** explode
- **B)** explode_outer
- **C)** array_distinct
- **D)** collect_list

### 05. Um stage de agregação possui muitas partições de shuffle muito grandes, gerando spill. Qual parâmetro pode controlar o número de partições SQL e deve ser testado com novas medições?

- **A)** spark.driver.maxResultSize
- **B)** spark.sql.shuffle.partitions
- **C)** spark.sql.session.timeZone
- **D)** spark.sql.files.ignoreCorruptFiles

### 06. A ingestão recebe centenas de milhares de arquivos JSON diariamente. É preciso descobrir novos arquivos de maneira eficiente e manter estado. Qual ferramenta deve ser priorizada?

- **A)** spark.read de todo o histórico a cada hora
- **B)** Auto Loader
- **C)** COPY INTO force=true a cada minuto
- **D)** INSERT manual linha por linha

### 07. O último estágio deve atualizar um dashboard existente depois da Gold. Que tipo e dependência escolher?

- **A)** For each em todas as tabelas
- **B)** Dashboard task dependente da Gold
- **C)** SQL query independente
- **D)** Notebook sem dependência

### 08. Um SQL Server transacional precisa replicar inserções, alterações e exclusões para uma tabela Delta, sem um full load diário. A origem atende aos pré-requisitos e possui conector CDC gerenciado disponível. Qual método melhor atende?

- **A)** Criar tabela externa apontando diretamente ao banco
- **B)** Filtrar a tabela somente por data de criação
- **C)** Lakeflow Connect com CDC
- **D)** COPY INTO com arquivos CSV sem registro de operações

### 09. Em um left join entre 100 pedidos e lojas, saíram 112 registros. Cada loja deveria ter apenas uma versão ativa. O que investigar primeiro?

- **A)** Se o join deveria ser cross
- **B)** Se existem múltiplas linhas correspondentes por chave na dimensão
- **C)** Se o Spark ordenou as colunas
- **D)** Se o número de partições está acima de 100

### 10. A carga Bronze precisa terminar antes de Silver. Qual configuração garante isso?

- **A)** Dar nomes Bronze e Silver em ordem alfabética
- **B)** Agendar Silver 1 minuto depois
- **C)** Usar o mesmo notebook em duas tasks independentes
- **D)** Definir Bronze como dependência de Silver

### 11. Um COPY INTO deve carregar apenas arquivos cujo nome siga um padrão de vendas de determinado dia. Qual recurso é adequado?

- **A)** PATTERN ou FILES
- **B)** Aumentar spark.sql.shuffle.partitions
- **C)** checkpointLocation
- **D)** schemaHints

### 12. Um administrador configurou uma connection no Unity Catalog para um banco. Um engenheiro precisa usar a connection para criar uma pipeline sem receber a credencial em texto. Qual privilégio da connection deve ser avaliado?

- **A)** USE CONNECTION
- **B)** READ VOLUME
- **C)** MODIFY ON TABLE
- **D)** SELECT ON SCHEMA

### 13. Uma consulta Auto Loader deve executar às 06h, processar todas as novidades e desligar o compute ao concluir. Qual configuração é mais adequada?

- **A)** Trigger ProcessingTime com consulta indefinida
- **B)** trigger(availableNow=True) em job agendado
- **C)** Trigger contínuo sem agendamento
- **D)** spark.read completo seguido de overwrite

### 14. Uma external table do Unity Catalog foi removida com DROP TABLE. O que ocorre com os arquivos subjacentes?

- **A)** São copiados automaticamente para managed storage.
- **B)** Passam a ficar no driver.
- **C)** Continuam no armazenamento externo; o registro UC é removido.
- **D)** São eliminados imediatamente por obrigação.

### 15. Um executor apresenta OOM durante join; uma chave responde por quase todos os registros. Qual diagnóstico é mais promissor?

- **A)** Aumentar unicamente memória do driver.
- **B)** Investigar skew e tamanho de partição, depois testar redistribuição e configuração.
- **C)** Desabilitar o Unity Catalog.
- **D)** Aplicar GRANT SELECT ao usuário.

### 16. Qual afirmação sobre liquid clustering em uma tabela Delta compatível está correta?

- **A)** Substitui grants no Unity Catalog.
- **B)** É uma estratégia alternativa a particionamento tradicional e ZORDER.
- **C)** Garante que todo join será local sem shuffle.
- **D)** Deve sempre ser aplicada simultaneamente a ZORDER e particionamento na mesma tabela.

### 17. Um engenheiro precisa verificar se os dados de um conjunto de arquivos são compatíveis antes de efetivamente executar COPY INTO. Qual opção é indicada?

- **A)** force=true nas opções da carga
- **B)** OPTIMIZE na tabela de destino
- **C)** DROP TABLE antes do COPY INTO
- **D)** VALIDATE no COPY INTO

### 18. O gateway de ingestão de um managed database connector captura mudanças, mas a equipe quer executar a aplicação dessas mudanças em horários definidos. Qual arquitetura descreve essa separação?

- **A)** O checkpoint do Auto Loader lê o log SQL sem conector
- **B)** Gateway captura mudanças e staging; pipeline aplica os dados ao destino no cronograma
- **C)** Notebook REST elimina a necessidade de captura e estado
- **D)** Gateway grava diretamente um dashboard a cada alteração

### 19. O time quer aceitar uma coluna ainda não prevista, mas não quer alterar o schema automaticamente. Deve guardar os valores inesperados para análise. Qual modo utilizar?

- **A)** Converter todos os arquivos em Parquet e eliminar os campos novos
- **B)** cloudFiles.schemaEvolutionMode='rescue'
- **C)** cloudFiles.schemaEvolutionMode='none' sem captura
- **D)** cloudFiles.schemaEvolutionMode='failOnNewColumns'

### 20. Uma empresa quer que gerentes da região SUL vejam somente registros dessa região na mesma tabela. Qual controle de tabela atende?

- **A)** Row filter baseado em região e identidade/grupo.
- **B)** GRANT CREATE TABLE para gerentes.
- **C)** OPTIMIZE CLUSTER BY região.
- **D)** Column mask que substitui a região mas deixa todos os registros.

### 21. Loja A tem 10 vendas com média de R$100; loja B tem 90 vendas com média de R$200. Qual é a média global ponderada pelo número de vendas?

- **A)** R$100
- **B)** R$190
- **C)** R$150
- **D)** R$200

### 22. Um MERGE atualiza uma tabela Silver usando order_id. A origem de uma carga contém versões conflitantes do mesmo pedido. Qual preparação evita ambiguidade na atualização?

- **A)** Converter o MERGE em cross join
- **B)** Selecionar previamente uma única versão de origem por chave conforme a regra de precedência
- **C)** Executar VACUUM antes de todo MERGE
- **D)** Reparticionar a tabela em uma única partição

### 23. É preciso que o mesmo código grave em catalog_dev ou catalog_prod dependendo da implantação. Qual solução?

- **A)** Variável de bundle com overrides por target
- **B)** Usar valores fixos e corrigir depois na UI
- **C)** Gravar tudo em main.default
- **D)** Duplicar o notebook por ambiente

### 24. O PR contém mudança no notebook e no recurso YAML. Qual estágio de CI permite detectar schema incorreto e regressão?

- **A)** Executar somente merge sem revisão
- **B)** Rodar somente git status
- **C)** Implantar primeiro em prod
- **D)** Testes automatizados e bundle validate antes da promoção

### 25. Um engenheiro recebe acesso de SELECT através de grupo e também grant direto. Administrador revoga apenas o grant direto da conta. O que espera?

- **A)** O catálogo pai é revogado automaticamente de todos os usuários.
- **B)** A tabela é removida ao executar REVOKE.
- **C)** Acesso pode permanecer pelo grupo; revise grants efetivos e pertencimento.
- **D)** Acesso termina sempre, independente de outros grants.

### 26. Um desenvolvedor precisa alterar um notebook sem editar a branch main protegida. Qual fluxo?

- **A)** Fazer push direto na main com force
- **B)** Executar bundle destroy na main
- **C)** Criar branch, editar, commit/push e abrir PR
- **D)** Editar cópia manual sem versionamento

### 27. Um job não iniciou por exceder o limite de runs simultâneos e foi marcado Skipped. O que descreve a causa?

- **A)** Falta de privilégio CREATE TABLE.
- **B)** Limite de concorrência, não necessariamente erro de transformação.
- **C)** Falha por spill em um executor.
- **D)** Falha obrigatória de leitura de Delta.

### 28. Uma ingestão recebe o JSON original de contratos. A equipe precisa preservar evidências para reprocessar sempre que a regra de classificação mudar. Onde armazenar esse dado próximo à origem?

- **A)** Gold, agregando contratos por loja
- **B)** View temporária, sem persistência
- **C)** Bronze, com conteúdo e metadados de ingestão
- **D)** Silver, mantendo somente a última versão

### 29. A validação termina com sucesso mas encontra registros inválidos; a saída define o caminho. Qual recurso?

- **A)** Max concurrent runs
- **B)** Run if All failed
- **C)** If/else condition comparando task value
- **D)** Retry

### 30. Em Lakeflow Spark Declarative Pipelines, registros com amount negativo devem ser descartados, mas os válidos precisam seguir para o dataset. Qual expectativa SQL usar?

- **A)** EXPECT (amount >= 0) sem ação
- **B)** EXPECT (amount >= 0) ON VIOLATION FAIL UPDATE
- **C)** EXPECT (amount >= 0) ON VIOLATION DROP ROW
- **D)** Nenhuma expectation; apenas logar a duração

### 31. Uma tabela Delta de origem é atualizada em horários irregulares. O job deve reagir a atualizações monitoradas. Qual trigger?

- **A)** Manual Run now
- **B)** File arrival em caminho de logs arbitrário
- **C)** Table update
- **D)** Scheduled cron diário

### 32. Uma tabela Delta grande recebe consultas seletivas por cliente e data, e sua distribuição muda. Que recurso de layout é indicado avaliar?

- **A)** Cache de todo dado no driver.
- **B)** Liquid clustering segundo padrões de consulta e compatibilidade.
- **C)** Retry ilimitado de notebooks.
- **D)** Reparticionar todas as tabelas por um código de cor.

### 33. Um job termina e seus executores são liberados. O que deve ocorrer com a tabela Delta que ele gravou com sucesso em armazenamento de objetos?

- **A)** Ela desaparece porque os arquivos pertenciam à memória dos executores
- **B)** Ela passa a ser um arquivo temporário do workspace
- **C)** Ela continua disponível a outro compute autorizado
- **D)** Ela só pode ser lida se o mesmo cluster reiniciar

### 34. Um notebook gera 8 GB de resultado consumido por uma task posterior. Como transmitir?

- **A)** Usar string JSON de 8 GB na condição
- **B)** Guardar o DataFrame como parâmetro de job
- **C)** Persistir em tabela/arquivo e passar referência
- **D)** Colocar o DataFrame em taskValues integralmente

### 35. Uma task de alerta roda somente quando ao menos uma validação falhar. Qual Run if?

- **A)** None failed
- **B)** All done
- **C)** All succeeded
- **D)** At least one failed

### 36. Um DataFrame contém order_id e struct customer com campo city. Qual expressão seleciona city sem multiplicar linhas?

- **A)** F.explode('customer')
- **B)** F.col('customer.city')
- **C)** F.split(F.col('customer'), '.')
- **D)** F.collect_list('customer')

### 37. Um job deve acionar outro job existente reutilizado por equipes. Qual task usar?

- **A)** Task SQL query que seleciona o nome do job
- **B)** For each com lista vazia
- **C)** Run Job
- **D)** If/else sem dependentes

### 38. Uma tabela Delta recebe arquivos Parquet e é consultada durante escritas concorrentes. Qual elemento permite determinar o snapshot válido?

- **A)** O horário do último notebook
- **B)** A configuração de autoscaling
- **C)** O nome do arquivo mais recente
- **D)** O log de transações Delta

### 39. Em ambiente compatível com a política ABAC DENY Beta, um usuário tem SELECT herdado e uma política DENY aplicável ao mesmo privilégio. Qual deve prevalecer?

- **A)** A política DENY aplicável.
- **B)** O privilégio do usuário mais novo.
- **C)** A operação executada mais recentemente.
- **D)** O grant herdado de schema sempre.

### 40. Um grupo possui SELECT direto em study.gold.sales e USE SCHEMA em study.gold, mas falta acesso ao catálogo pai. O que conceder?

- **A)** CREATE CATALOG no metastore.
- **B)** MODIFY na tabela.
- **C)** USE CATALOG ON CATALOG study.
- **D)** CREATE TABLE em study.gold.

### 41. O time quer defaults voltados à iteração em ambiente isolado de desenvolvimento. Qual campo?

- **A)** mode: development na target
- **B)** mode: testing em toda task
- **C)** run_as: development sem identidade
- **D)** schedule: production

### 42. Uma tabela de bilhões de vendas é unida a uma dimensão de 50 KB que cabe confortavelmente na memória dos executors. Qual opção pode evitar shuffle da tabela grande?

- **A)** fact.crossJoin(dim)
- **B)** fact.collect() e merge em Python
- **C)** fact.join(F.broadcast(dim), 'product_id')
- **D)** fact.union(dim)

### 43. Um projeto tem workspaces separados para dev e prod. Onde declarar o host por ambiente?

- **A)** targets.<ambiente>.workspace.host
- **B)** No README
- **C)** No nome da task
- **D)** Na seção de notebook widgets

### 44. Após configurar row filter e column mask, qual teste valida melhor a autorização?

- **A)** Testar apenas com a conta do proprietário.
- **B)** Verificar só a contagem total de tabelas no schema.
- **C)** Desativar a política e verificar a tabela original.
- **D)** Consultar dados fictícios como principal autorizado e não autorizado, confirmando linhas e valores, além de garantir grants mínimos.

### 45. No Azure Databricks, qual elemento executa efetivamente o processamento distribuído das transformações de um notebook Python?

- **A)** Compute plane
- **B)** Unity Catalog metastore
- **C)** Control plane
- **D)** Catalog Explorer

