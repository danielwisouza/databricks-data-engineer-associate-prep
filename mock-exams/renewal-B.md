# Simulado RENEWAL B

25 questões / 60 minutos. Seleção mista do banco autoral de 210 questões. A e B não se repetem dentro desta modalidade; podem coincidir entre modalidades. Sem garantia de distribuição real. Responda antes de consultar as respostas.

### 01. Uma fonte de eventos requer controle específico dos offsets e parsing customizado que o conector gerenciado não oferece. Qual abordagem permite maior controle?

- **A)** Reduzir a frequência de ingestão sem mudar a implementação
- **B)** Usar conector standard ou Structured Streaming com a configuração necessária
- **C)** Criar um volume e esperar que ele consuma a fonte automaticamente
- **D)** Usar SQL INSERT manual a cada evento

### 02. Após corrigir um gargalo, qual evidência demonstra melhoria técnica e funcional?

- **A)** Um screenshot da configuração nova sem execução.
- **B)** Comparação em carga equivalente de duração, shuffle/spill e custo, com contagem e agregados esperados iguais.
- **C)** Uma única execução que processa menos dados.
- **D)** O número de commits criados pelo engenheiro.

### 03. O volume está concentrado em uma chave em uma agregação SUM. Qual estratégia pode distribuir trabalho preservando o resultado?

- **A)** Adicionar sal à chave, somar por chave e sal, depois somar as parciais por chave.
- **B)** Aplicar LIMIT 100 antes de agregar.
- **C)** Eliminar todos os registros dessa chave.
- **D)** Aumentar apenas a memória do driver.

### 04. Dois notebooks de limpeza leem tabelas distintas; uma agregação depende dos dois resultados. Como representar?

- **A)** Executar tudo na mesma task sem dependências
- **B)** Duas tasks independentes; Gold depende de ambas
- **C)** Cada notebook depende do outro
- **D)** A agregação precede os dois notebooks

### 05. Um SQL Server transacional precisa replicar inserções, alterações e exclusões para uma tabela Delta, sem um full load diário. A origem atende aos pré-requisitos e possui conector CDC gerenciado disponível. Qual método melhor atende?

- **A)** COPY INTO com arquivos CSV sem registro de operações
- **B)** Criar tabela externa apontando diretamente ao banco
- **C)** Lakeflow Connect com CDC
- **D)** Filtrar a tabela somente por data de criação

### 06. Um engenheiro está configurando a leitura incremental de Parquet com Auto Loader. Qual expressão identifica corretamente o formato da fonte?

- **A)** spark.read.format('parquet').option('cloudFiles.enabled','true')
- **B)** spark.readStream.format('delta').option('cloudFiles','parquet')
- **C)** spark.readStream.format('cloudFiles').option('cloudFiles.format','parquet')
- **D)** spark.readStream.format('parquet').option('fileFormat','cloudFiles')

### 07. Um administrador configurou uma connection no Unity Catalog para um banco. Um engenheiro precisa usar a connection para criar uma pipeline sem receber a credencial em texto. Qual privilégio da connection deve ser avaliado?

- **A)** SELECT ON SCHEMA
- **B)** MODIFY ON TABLE
- **C)** USE CONNECTION
- **D)** READ VOLUME

### 08. Com max concurrent runs = 1, chega novo disparo enquanto uma run está ativa. Como permitir que ele aguarde capacidade?

- **A)** Habilitar queueing
- **B)** Alterar Run if
- **C)** Aumentar timeout da task
- **D)** Desativar todos os triggers

### 09. Um job implantado usa var.catalog resolvida para dev. O usuário tenta passar nova var.catalog a cada bundle run. O que deve entender?

- **A)** Bundle run altera automaticamente o código no Git
- **B)** Variável de bundle é de implantação; parâmetro de execução precisa ser configurado no job
- **C)** Var do bundle é recalculada como parâmetro de toda run
- **D)** O job sempre grava no catalog prod

### 10. Uma coluna payload contém texto JSON com objetos aninhados. Um engenheiro precisa acessar os campos tipados. Qual função Spark SQL/PySpark é apropriada?

- **A)** concat(payload, payload)
- **B)** sum(payload)
- **C)** from_json(payload, schema)
- **D)** dropDuplicates(['payload'])

### 11. Uma ingestão recebe o JSON original de contratos. A equipe precisa preservar evidências para reprocessar sempre que a regra de classificação mudar. Onde armazenar esse dado próximo à origem?

- **A)** Gold, agregando contratos por loja
- **B)** Bronze, com conteúdo e metadados de ingestão
- **C)** Silver, mantendo somente a última versão
- **D)** View temporária, sem persistência

### 12. Uma empresa recebe 12 arquivos CSV por noite no ADLS. O layout é estável, a equipe usa SQL e quer carregar somente arquivos novos. Qual abordagem atende com menor complexidade?

- **A)** Usar COPY INTO em uma tabela Delta
- **B)** Recriar a tabela Delta diariamente
- **C)** Consultar todos os CSVs novamente em cada execução
- **D)** Manter um stream contínuo sem checkpoint

### 13. Uma consulta Auto Loader deve executar às 06h, processar todas as novidades e desligar o compute ao concluir. Qual configuração é mais adequada?

- **A)** Trigger ProcessingTime com consulta indefinida
- **B)** trigger(availableNow=True) em job agendado
- **C)** Trigger contínuo sem agendamento
- **D)** spark.read completo seguido de overwrite

### 14. Categorias são identificadas por (country, category_code). O código pode repetir em países diferentes. Qual ligação evita cruzar categorias de países distintos?

- **A)** df.unionByName(dim)
- **B)** df.join(dim, 'category_code')
- **C)** df.join(dim, ['country','category_code'])
- **D)** df.crossJoin(dim)

### 15. Uma alteração no recurso gerenciado foi feita manualmente em produção. Para manter fonte de verdade e consistência, qual caminho preferível?

- **A)** Fazer apenas o mesmo ajuste manual em dev
- **B)** Apagar a branch main
- **C)** Trazer configuração necessária ao código, revisar, validar e redeploy via bundle
- **D)** Ignorar porque Git sincroniza toda alteração da UI automaticamente

### 16. Uma coluna recebe governed tag sensitivity=pii, mas nenhuma política de filtro ou máscara se refere a essa tag. O que acontece?

- **A)** Todos os usuários recebem SELECT nessa coluna.
- **B)** A tag classifica o objeto; sozinha não altera os valores das consultas.
- **C)** A coluna é criptografada e nunca mais acessada pelo administrador.
- **D)** A coluna é automaticamente eliminada.

### 17. Uma coluna tags é uma string 'x,y,z'. Que operação cria um array de três elementos antes de expandir em linhas?

- **A)** F.explode(F.col('tags'))
- **B)** F.trim(F.col('tags'))
- **C)** F.count('tags')
- **D)** F.split(F.col('tags'), ',')

### 18. O DAG indica três tarefas bem-sucedidas e uma falha por credencial temporária. A causa foi corrigida e a escrita é idempotente. Qual opção evita reprocessamento desnecessário?

- **A)** Desabilitar a autenticação do pipeline.
- **B)** Criar outra workspace e executar tudo.
- **C)** Repair run das tarefas afetadas e dependentes necessárias.
- **D)** Apagar todas as tabelas e começar novamente.

### 19. O engenheiro deseja confirmar se a tabela convertida ficou managed. Qual comando obtém metadados adequados?

- **A)** SHOW FUNCTIONS;
- **B)** DESCRIBE EXTENDED study.raw.events;
- **C)** SELECT COUNT(*) FROM study.raw.events;
- **D)** SHOW WAREHOUSES;

### 20. O sistema recebe novos registros append-only em uma fonte de streaming. O objeto precisa processar cada novo registro incrementalmente. Qual padrão?

- **A)** Materialized view usada apenas como snapshot manual
- **B)** View com refresh manual
- **C)** Tabela Silver recriada sempre com overwrite
- **D)** Streaming table

### 21. Uma tabela de bilhões de vendas é unida a uma dimensão de 50 KB que cabe confortavelmente na memória dos executors. Qual opção pode evitar shuffle da tabela grande?

- **A)** fact.crossJoin(dim)
- **B)** fact.collect() e merge em Python
- **C)** fact.join(F.broadcast(dim), 'product_id')
- **D)** fact.union(dim)

### 22. O array items pode conter dois itens, estar vazio ou ser nulo. A análise precisa manter também uma linha para pedidos sem itens. Qual função usar?

- **A)** array_distinct
- **B)** collect_list
- **C)** explode
- **D)** explode_outer

### 23. O objetivo é testar um job uma única vez, com parâmetro de data de teste, sem programar novas execuções. Qual abordagem?

- **A)** Schedule diário
- **B)** Run now com parâmetros
- **C)** Continuous
- **D)** File arrival

### 24. Qual evidência Git identifica precisamente o código implantado por uma execução de CI/CD?

- **A)** Número de workers
- **B)** Hora aproximada do run
- **C)** Nome do cluster
- **D)** Commit SHA

### 25. Um JSON passa a enviar uma string onde o schema espera um inteiro. A equipe quer preservar o valor inesperado para diagnosticar a origem. Qual recurso atende?

- **A)** Desabilitar o checkpoint
- **B)** Usar rescuedDataColumn, como _rescued_data
- **C)** Definir maxFilesPerTrigger=1
- **D)** Aplicar VACUUM no Bronze

