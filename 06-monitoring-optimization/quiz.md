# 06 — Questões de treino

30 questões originais, uma alternativa correta por questão. Não são perguntas reais da certificação.

### 01. O job diário levava cerca de 15 min para 4 milhões de registros. Hoje processou 10 milhões em 28 min, com a mesma versão. Qual análise deve preceder uma mudança de compute?

- **A)** Apagar o histórico de execuções e repetir.
- **B)** Trocar imediatamente para a maior máquina disponível.
- **C)** Comparar histórico e duração normalizada por volume, examinando tarefas e infraestrutura.
- **D)** Reduzir todos os workers para um único nó.

### 02. A execução falha na tarefa Bronze e as tarefas Silver e Gold nem começaram. Qual deve ser o foco inicial?

- **A)** Abrir a tarefa Bronze no DAG e inspecionar logs, erro e dependências.
- **B)** Aumentar os retries de Gold.
- **C)** Executar Gold manualmente sem Bronze.
- **D)** Recriar o metastore.

### 03. Uma tarefa encerra com Timed Out após 20 minutos; a análise mostra que a carga válida agora demora 27 min. O que revisar?

- **A)** A retenção do Delta.
- **B)** O timeout configurado da tarefa, considerando margem e monitoramento.
- **C)** O nome do job.
- **D)** O número de consultas do warehouse.

### 04. O DAG indica três tarefas bem-sucedidas e uma falha por credencial temporária. A causa foi corrigida e a escrita é idempotente. Qual opção evita reprocessamento desnecessário?

- **A)** Repair run das tarefas afetadas e dependentes necessárias.
- **B)** Apagar todas as tabelas e começar novamente.
- **C)** Desabilitar a autenticação do pipeline.
- **D)** Criar outra workspace e executar tudo.

### 05. Após falhar, uma tarefa append gravou parte dos registros. O engenheiro quer Repair run. Qual cuidado é essencial?

- **A)** Aumentar timeout da tarefa Gold.
- **B)** Alterar o fuso do job.
- **C)** Desativar logs para reduzir custo.
- **D)** Identificar registros já gravados e garantir estratégia idempotente antes da repetição.

### 06. Um run tinha setup de 2 min e processamento de 12 min; hoje o setup levou 15 min e o processamento 12 min. Qual área investigar primeiro?

- **A)** Funções de masking.
- **B)** Provisionamento de compute, eventos e filas.
- **C)** ZORDER da tabela Silver.
- **D)** Sintaxe do groupBy.

### 07. O indicador de falhas semanais passou de 2% a 15%. Qual procedimento é mais informativo?

- **A)** Reduzir todas as partições sem análise.
- **B)** Cruzar runs falhos, códigos de erro, mudanças de código/configuração e tarefas recorrentes.
- **C)** Ignorar porque alguns runs tiveram sucesso.
- **D)** Olhar somente o custo total mensal.

### 08. Um job não iniciou por exceder o limite de runs simultâneos e foi marcado Skipped. O que descreve a causa?

- **A)** Falha obrigatória de leitura de Delta.
- **B)** Limite de concorrência, não necessariamente erro de transformação.
- **C)** Falta de privilégio CREATE TABLE.
- **D)** Falha por spill em um executor.

### 09. O Spark UI mostra stage de join com shuffle read muito alto. O que essa métrica representa?

- **A)** Dados redistribuídos e lidos por tasks após a troca de partições.
- **B)** Somente o número de linhas na tabela inicial.
- **C)** Tempo gasto exclusivamente no driver.
- **D)** Quantidade de permissões no catálogo.

### 10. Qual operação tende a produzir uma troca ampla de dados entre partições?

- **A)** select de uma coluna existente.
- **B)** withColumn com soma de duas colunas da mesma linha.
- **C)** filter por condição local.
- **D)** groupBy em chave que não coincide com o particionamento atual.

### 11. A maioria das tasks de um stage termina em 8 segundos, mas uma demora 9 minutos e lê 40 vezes mais shuffle. Qual hipótese priorizar?

- **A)** Falta de execução do VACUUM.
- **B)** Não existe gargalo porque as outras tasks terminaram.
- **C)** Timeout de download de biblioteca, necessariamente.
- **D)** Data skew, isto é, partição desproporcional.

### 12. O volume está concentrado em uma chave em uma agregação SUM. Qual estratégia pode distribuir trabalho preservando o resultado?

- **A)** Aumentar apenas a memória do driver.
- **B)** Eliminar todos os registros dessa chave.
- **C)** Adicionar sal à chave, somar por chave e sal, depois somar as parciais por chave.
- **D)** Aplicar LIMIT 100 antes de agregar.

### 13. Uma dimensão de estados contém poucas linhas e a fato contém centenas de milhões. Qual opção pode diminuir shuffle no join, se couber na memória de cada executor?

- **A)** Broadcast join da pequena dimensão.
- **B)** Cross join sem condição.
- **C)** Coletar a tabela fato no driver.
- **D)** Broadcast automático da tabela fato grande.

### 14. O stage de sort apresenta disk spill alto e pouco espaço de execução em memória. Qual ação baseada nas métricas é adequada?

- **A)** Remover filtros de seleção.
- **B)** Aumentar o número de arquivos CSV de entrada sem limite.
- **C)** Reduzir dados a processar, avaliar tamanho das partições e memória por executor.
- **D)** Transferir a propriedade da tabela.

### 15. Um engenheiro seleciona 120 colunas antes de unir DataFrames, mas precisa só de 4 para o resultado. Qual prática deve avaliar?

- **A)** Executar VACUUM na tabela de permissões.
- **B)** Projetar as colunas necessárias antes do join.
- **C)** Usar collect para unir no Python local.
- **D)** Duplicar colunas para permitir paralelismo.

### 16. O driver encerra ao executar toPandas sobre 50 milhões de registros. Qual solução inicial é melhor?

- **A)** Trocar todos os nomes das colunas.
- **B)** Usar mais uma chamada collect.
- **C)** Manter processamento distribuído e coletar só resultado agregado ou amostra pequena.
- **D)** Aumentar número de partições sem reduzir dados retornados ao driver.

### 17. Um executor apresenta OOM durante join; uma chave responde por quase todos os registros. Qual diagnóstico é mais promissor?

- **A)** Desabilitar o Unity Catalog.
- **B)** Investigar skew e tamanho de partição, depois testar redistribuição e configuração.
- **C)** Aumentar unicamente memória do driver.
- **D)** Aplicar GRANT SELECT ao usuário.

### 18. Uma configuração aumenta spark.sql.shuffle.partitions de 8 para 200. Como verificar se funcionou?

- **A)** Esperar obrigatoriamente redução de 25%.
- **B)** Comparar apenas o nome do worker.
- **C)** Considerar sucesso pelo simples fato de ter salvado a configuração.
- **D)** Comparar runs equivalentes e métricas de duração, overhead, spill e distribuição, validando resultado.

### 19. Compute falha ao iniciar e os eventos mostram insuficiência de quota de vCPU na região. O que fazer?

- **A)** Limpar o estado de checkpoint do pipeline.
- **B)** Alterar a expressão SQL de um join.
- **C)** Aplicar clustering à tabela alvo.
- **D)** Solicitar ajuste de quota ou selecionar configuração/região permitida e viável.

### 20. O compute falha antes da primeira tarefa, com erro de acesso ao init script. Onde investigar?

- **A)** Chave de ordenação de uma tabela Gold.
- **B)** Valor de countDistinct.
- **C)** Caminho do script, permissões da identidade do compute e logs de inicialização.
- **D)** Latência do refresh do BI.

### 21. Uma biblioteca Python falha de instalação por versão incompatível com o Runtime. Qual correção é apropriada?

- **A)** Desabilitar controles de segurança do cluster.
- **B)** Modificar a política de coluna mascarada.
- **C)** Selecionar versão compatível, verificar dependências e recriar/validar ambiente.
- **D)** Remover a tabela Delta resultante.

### 22. A task falha ao instalar pacote de um repositório privado inacessível. Qual verificação priorizar?

- **A)** Conectividade, endereço do repositório, autenticação e permissões.
- **B)** Descompactar todos os arquivos Parquet.
- **C)** Desabilitar AQE.
- **D)** Diminuir o intervalo de VACUUM.

### 23. Uma tabela Delta grande recebe consultas seletivas por cliente e data, e sua distribuição muda. Que recurso de layout é indicado avaliar?

- **A)** Retry ilimitado de notebooks.
- **B)** Liquid clustering segundo padrões de consulta e compatibilidade.
- **C)** Reparticionar todas as tabelas por um código de cor.
- **D)** Cache de todo dado no driver.

### 24. Qual afirmação sobre liquid clustering em uma tabela Delta compatível está correta?

- **A)** Substitui grants no Unity Catalog.
- **B)** Garante que todo join será local sem shuffle.
- **C)** Deve sempre ser aplicada simultaneamente a ZORDER e particionamento na mesma tabela.
- **D)** É uma estratégia alternativa a particionamento tradicional e ZORDER.

### 25. Uma equipe altera uma chave de clustering. Qual expectativa é adequada para o layout?

- **A)** Operações de manutenção suportadas reorganizam arquivos conforme a configuração; confirme comportamento do Runtime.
- **B)** Todos os arquivos são sempre reorganizados instantaneamente ao alterar metadados.
- **C)** A tabela vira CSV externa.
- **D)** O histórico inteiro é eliminado obrigatoriamente.

### 26. Uma tabela gerenciada elegível possui predictive optimization habilitado. Qual conjunto de operações pode ser automatizado?

- **A)** DROP TABLE, TRUNCATE e DELETE sem critérios.
- **B)** OPTIMIZE, VACUUM e ANALYZE.
- **C)** GRANT, REVOKE e CREATE USER.
- **D)** CREATE WAREHOUSE e ALTER CLUSTER.

### 27. O time mantém tarefa diária OPTIMIZE manual em uma tabela gerenciada com predictive optimization habilitado. Qual decisão é sensata?

- **A)** Verificar histórico de manutenção e eliminar tarefa redundante se a otimização automática atender aos requisitos.
- **B)** Desativar Delta Lake.
- **C)** Executar OPTIMIZE antes de toda leitura.
- **D)** Adicionar a mesma tarefa a cada cinco minutos.

### 28. Qual ação do VACUUM exige cuidado com a janela de recuperação?

- **A)** Criação de privilégios no catálogo.
- **B)** Atualização de colunas em toda tabela.
- **C)** Criação de novos arquivos JSON por job.
- **D)** Remoção dos arquivos não referenciados que ultrapassaram retenção, afetando versões antigas.

### 29. Um pipeline está cada vez mais lento. As queries leem praticamente todos os arquivos apesar de filtrar por uma coluna seletiva. O que deve ser avaliado?

- **A)** Estatísticas e layout dos arquivos, clustering e data skipping.
- **B)** Retries de cada notebook sem investigar leitura.
- **C)** Somente o nome do catálogo.
- **D)** Aumento da retenção de logs sem revisar consulta.

### 30. Após corrigir um gargalo, qual evidência demonstra melhoria técnica e funcional?

- **A)** Uma única execução que processa menos dados.
- **B)** Um screenshot da configuração nova sem execução.
- **C)** Comparação em carga equivalente de duração, shuffle/spill e custo, com contagem e agregados esperados iguais.
- **D)** O número de commits criados pelo engenheiro.

