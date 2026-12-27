# 04 — Questões de treino

30 questões originais, uma alternativa correta por questão. Não são perguntas reais da certificação.

### 01. A carga Bronze precisa terminar antes de Silver. Qual configuração garante isso?

- **A)** Agendar Silver 1 minuto depois
- **B)** Definir Bronze como dependência de Silver
- **C)** Usar o mesmo notebook em duas tasks independentes
- **D)** Dar nomes Bronze e Silver em ordem alfabética

### 02. Dois notebooks de limpeza leem tabelas distintas; uma agregação depende dos dois resultados. Como representar?

- **A)** A agregação precede os dois notebooks
- **B)** Executar tudo na mesma task sem dependências
- **C)** Duas tasks independentes; Gold depende de ambas
- **D)** Cada notebook depende do outro

### 03. Só é permitido publicar quando todas as validações predecessoras forem bem-sucedidas. Qual Run if?

- **A)** All done
- **B)** At least one succeeded
- **C)** At least one failed
- **D)** All succeeded

### 04. Após encerramento das tarefas de carga e qualidade, a limpeza de recursos deve ocorrer mesmo se alguma falhar. Qual Run if?

- **A)** All done
- **B)** All succeeded
- **C)** All failed
- **D)** At least one succeeded

### 05. Uma task de alerta roda somente quando ao menos uma validação falhar. Qual Run if?

- **A)** None failed
- **B)** At least one failed
- **C)** All succeeded
- **D)** All done

### 06. A validação termina com sucesso mas encontra registros inválidos; a saída define o caminho. Qual recurso?

- **A)** Retry
- **B)** Run if All failed
- **C)** If/else condition comparando task value
- **D)** Max concurrent runs

### 07. Como publicar um resultado pequeno de um notebook para uma condição posterior?

- **A)** Salvar em variável Python global e acessar de outro cluster
- **B)** Reiniciar o cluster
- **C)** Criar novo job para cada resultado
- **D)** dbutils.jobs.taskValues.set com chave e valor

### 08. Um notebook validar define task value invalid_count. Qual referência correta na condição?

- **A)** {{tasks.validar.values.invalid_count}}
- **B)** {{validar.invalid_count}}
- **C)** ${var.invalid_count}
- **D)** dbutils.widgets.invalid_count

### 09. Precisa processar a mesma lógica para uma lista de 12 regiões, cada região com parâmetro diferente. Qual task?

- **A)** SQL query
- **B)** For each
- **C)** Run if
- **D)** If/else

### 10. Em For each, a entrada é [{"table":"orders"},{"table":"items"}]. Qual referência passa o nome da tabela à task interna?

- **A)** {{tasks.table}}
- **B)** {{job.table}}
- **C)** {{input.table}}
- **D)** ${table}

### 11. Uma API ocasionalmente retorna 503. A escrita usa MERGE idempotente. Qual ajuste mais direto para recuperar falhas transitórias?

- **A)** Remover as dependências
- **B)** Trocar a task por dashboard
- **C)** Marcar a falha como sucesso
- **D)** Configurar retries com intervalo

### 12. Uma task tem limite de 20 minutos, mas processamento válido agora leva 30 minutos. A run aparece Timed Out. Que configuração revisar?

- **A)** Task timeout
- **B)** Job parameter region
- **C)** Job display name
- **D)** File arrival trigger

### 13. Bronze e Silver concluíram; Gold falhou por dependência corrigida. Como evitar reexecutar Bronze sem necessidade?

- **A)** Criar outro workspace
- **B)** Repair run com tarefas afetadas
- **C)** Duplicar o job completo
- **D)** Remover Gold do DAG

### 14. Um arquivo CSV chega diariamente em horário imprevisível, e o processamento deve iniciar quando o dado estiver disponível. Qual trigger?

- **A)** Scheduled 00h
- **B)** Manual
- **C)** File arrival
- **D)** Continuous para sondar a cada segundo

### 15. Uma tabela Delta de origem é atualizada em horários irregulares. O job deve reagir a atualizações monitoradas. Qual trigger?

- **A)** File arrival em caminho de logs arbitrário
- **B)** Scheduled cron diário
- **C)** Manual Run now
- **D)** Table update

### 16. Fechamento financeiro deve iniciar às 02h todos os dias e a ingestão já terminou por SLA. Qual trigger mais direto?

- **A)** Scheduled
- **B)** File arrival
- **C)** Table update
- **D)** For each

### 17. O objetivo é testar um job uma única vez, com parâmetro de data de teste, sem programar novas execuções. Qual abordagem?

- **A)** Continuous
- **B)** Run now com parâmetros
- **C)** File arrival
- **D)** Schedule diário

### 18. Qual opção distingue corretamente Lakeflow Jobs de Lakeflow Spark Declarative Pipelines?

- **A)** São apenas nomes diferentes do mesmo recurso
- **B)** Jobs define streaming tables; pipelines agenda dashboards
- **C)** Jobs orquestra tarefas; a pipeline declara datasets e fluxos de transformação
- **D)** Pipeline substitui a necessidade de qualquer governança

### 19. Um job precisa acionar uma pipeline existente que calcula materialized views. Qual task configura diretamente a atualização?

- **A)** SQL query task sempre com SELECT
- **B)** Dashboard task
- **C)** Notebook sem código
- **D)** Pipeline task

### 20. Uma task usa uma consulta SQL salva em um SQL warehouse. Qual tipo de task representa o objeto?

- **A)** SQL query
- **B)** For each
- **C)** Dashboard
- **D)** Pipeline

### 21. O último estágio deve atualizar um dashboard existente depois da Gold. Que tipo e dependência escolher?

- **A)** Notebook sem dependência
- **B)** Dashboard task dependente da Gold
- **C)** For each em todas as tabelas
- **D)** SQL query independente

### 22. Um notebook lê o parâmetro data_ref da execução. Qual método adequado?

- **A)** spark.sql('data_ref')
- **B)** dbutils.jobs.taskValues.get sem task key
- **C)** dbutils.widgets.get('data_ref')
- **D)** DESC HISTORY data_ref

### 23. Um notebook gera 8 GB de resultado consumido por uma task posterior. Como transmitir?

- **A)** Colocar o DataFrame em taskValues integralmente
- **B)** Guardar o DataFrame como parâmetro de job
- **C)** Usar string JSON de 8 GB na condição
- **D)** Persistir em tabela/arquivo e passar referência

### 24. Qual configuração impede duas runs do mesmo job de escreverem simultaneamente no mesmo alvo?

- **A)** Max concurrent runs = 1
- **B)** For each concurrency = 10
- **C)** Task timeout = 1
- **D)** All done

### 25. Com max concurrent runs = 1, chega novo disparo enquanto uma run está ativa. Como permitir que ele aguarde capacidade?

- **A)** Desativar todos os triggers
- **B)** Habilitar queueing
- **C)** Aumentar timeout da task
- **D)** Alterar Run if

### 26. Um job deve acionar outro job existente reutilizado por equipes. Qual task usar?

- **A)** For each com lista vazia
- **B)** Task SQL query que seleciona o nome do job
- **C)** Run Job
- **D)** If/else sem dependentes

### 27. Uma tarefa de auditoria depende de duas tarefas, uma falhou e outra teve sucesso. Deve executar se alguma teve sucesso. Qual Run if?

- **A)** All failed
- **B)** All succeeded
- **C)** None failed
- **D)** At least one succeeded

### 28. O job usa service principal para operar tabelas governadas. O que verificar além de acesso ao job?

- **A)** Permissões do principal no catálogo, schema e tabela/compute
- **B)** Apenas o nome de exibição do job
- **C)** Apenas o número de retries
- **D)** Apenas a ordem visual dos nós

### 29. Uma task dependente de upstream aparece excluída após um ramo não selecionado de If/else. Qual conclusão mais adequada?

- **A)** Ela sempre sofreu erro no cluster
- **B)** O caminho não selecionado pode não executar; confira condição e dependências
- **C)** O job inteiro rodou duas vezes
- **D)** Toda task excluída deve receber retries

### 30. O notebook com INSERT puro falha após gravar parte de dados, e retries causam duplicidade. Qual desenho é mais robusto?

- **A)** Remover o identificador de negócio
- **B)** Habilitar concorrência ilimitada
- **C)** Tornar a escrita idempotente com chave/controle incremental antes de retentar
- **D)** Usar sempre All done para publicar

