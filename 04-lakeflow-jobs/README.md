# 04 — Lakeflow Jobs: orquestração e controle de fluxo

**Prova completa:** 16% | **Renovação:** 12%

- [Apresentação PowerPoint](04-lakeflow-jobs.pptx)
- [30 questões de revisão](quiz.md)
- [Gabarito comentado](answers.md)
- [Pasta de laboratórios](notebooks/)

## Objetivos e conteúdo

### Orquestração: da tarefa isolada ao workflow

- Lakeflow Jobs automatiza e coordena workloads em uma execução (run).
- Job: definição versionável da sequência, parâmetros, gatilhos, compute e controles.
- Task: unidade de trabalho, como notebook, consulta SQL, atualização de pipeline ou dashboard.
- DAG (directed acyclic graph): dependências direcionadas, sem ciclos; ordem definida pelo grafo.

### Escolha o tipo de task adequado

- Notebook: lógica PySpark/SQL, parâmetros e transformação customizada.
- SQL query: execute uma consulta salva usando SQL warehouse configurado.
- Pipeline: atualize um pipeline declarativo existente, respeitando dependências de datasets.
- Dashboard: atualize os dados de um dashboard como etapa de publicação.
- Run Job: invoque outro job existente para compor fluxos reutilizáveis.

### DAG: sequência e paralelismo

- A → B significa B depende de A; não basta ordenar visualmente os nós.
- Bronze → Silver → Gold assegura a ordem entre etapas dependentes.
- Tarefas independentes podem executar em paralelo, respeitando disponibilidade de compute.
- Uma task de validação pode depender de duas Silver independentes (fan-in).
- A execução de um job não implica que toda task terminou com sucesso: examine estados.

### Controle orientado ao resultado das dependências

- All succeeded (padrão): prossegue apenas quando todas as dependências têm sucesso.
- At least one succeeded: prossegue se ao menos uma dependência teve sucesso.
- None failed: permite continuar quando nenhuma dependência falhou e pelo menos uma executou.
- All done: etapa final executa após as dependências terminarem, independentemente de sucesso.
- At least one failed / All failed: acione tratamento de falhas com a condição adequada.

### If/else: ramificação por valor

- Crie um nó If/else condition com operador e dois operandos.
- Avalie parâmetros, valores dinâmicos ou resultados de tarefas; não confunda com Run if.
- Exemplo: {{tasks.validar.values.invalid_count}} > 0.
- Conecte o ramo true a quarantine e o false a publicar; só o ramo correspondente é executado.
- Inspecione a expressão avaliada nos detalhes da run.

### For each: repetir uma operação parametrizada

- For each recebe uma lista JSON, parâmetro ou task value e executa uma task interna por item.
- Use {{input}} para o item atual; para objetos, {{input.table}} acessa o campo.
- Ex.: ["customers","orders","products"] → notebook de ingestão por entidade.
- Configure concorrência conforme capacidade e isolamento do destino; não execute escritas conflitantes.
- Não confunda loop com retries: cada iteração representa entrada distinta.

### Retries, timeout e reparo de execução

- Retries reexecutam uma task após falha transitória; configure tentativas e intervalo adequado.
- Timeout encerra uma task que excede seu limite; um atraso de startup não se resolve sempre com mais retries.
- Garanta idempotência para não duplicar dados em repetição (MERGE/chaves/checkpoints).
- Repair run permite repetir tarefas selecionadas com falha e dependentes necessárias, sem rerodar tudo.
- Use notificações de falha e métricas para detectar recorrência; não esconda falhas com tentativas ilimitadas.

### Parâmetros e comunicação entre tarefas

- Job parameters configuram entradas globais (ex.: data_ref); tasks também aceitam parâmetros próprios.
- Notebook: dbutils.widgets.get("data_ref") lê o parâmetro recebido.
- dbutils.jobs.taskValues.set(key="invalid_count", value=7) publica resultado pequeno para a run.
- {{tasks.validar.values.invalid_count}} referencia esse valor em outra task.
- Para grandes datasets, grave uma tabela/arquivo e passe somente referência ou contagem.

### Schedules e triggers orientados a dados

- Scheduled: horário recorrente; adequado quando o SLA é temporal e os dados já chegaram.
- File arrival: iniciar após chegada de arquivos em uma localização monitorada do armazenamento.
- Table update: iniciar após atualização de tabelas elegíveis monitoradas, evitando polling manual.
- Continuous: job executa continuamente, iniciando outra run quando a anterior termina; uso adequado a processamento contínuo.
- Run now (manual): teste controlado; não é automação baseada em evento.

### Concorrência, filas e segurança das runs

- Max concurrent runs limita quantas runs do mesmo job coexistem.
- Queueing pode guardar execuções quando o limite de concorrência é atingido, em vez de ignorá-las.
- A concorrência entre runs é diferente do paralelismo de tasks de uma run.
- Use Run as com identidade apropriada (por exemplo, service principal em produção).
- Separe permissões de gerenciar job e acessar tabelas; configure compute apropriado a cada task.

### Laboratório: um job Bronze → Silver → Gold

- Crie notebooks de ingestão, limpeza, validação e Gold em área de estudo; use parâmetros data_ref e catalog.
- Configure Bronze → Silver → Validar → If/else → Publicar/Quarentena, mais auditoria com All done.
- Simule três entradas no For each e defina limite de concorrência; provoque uma falha transitória intencional.
- Teste Run now e repair; confira gráfico, outputs e status. Depois configure schedule ou trigger suportado.
- Registre evidências e código no repositório, sem tokens/segredos; documente restrições da edição/compute.

### Checklist para a prova

- Desenhe DAG para cada cenário: fan-out, fan-in, caminhos condicionais e dependências reais.
- Identifique o tipo de task que corresponde ao objeto executado.
- Distingua Run if (estado) de If/else (expressão), For each (lista) e retries (falha).
- Relacione gatilho ao evento: hora fixa, arquivo novo, tabela atualizada ou demanda manual.
- Antes de marcar resposta, explique como evitar duplicação e como comprovar a execução.

## Referências oficiais

- <https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf>
- <https://docs.databricks.com/aws/en/jobs/>
- <https://docs.databricks.com/aws/en/jobs/control-flow>
- <https://docs.databricks.com/aws/en/jobs/configure-task>
- <https://docs.databricks.com/aws/en/jobs/tasks/for-each>
- <https://docs.databricks.com/gcp/en/jobs/tasks/if-else>
- <https://docs.databricks.com/gcp/en/jobs/triggers>
- <https://docs.databricks.com/aws/en/jobs/tasks/run-job>
- <https://docs.databricks.com/aws/en/ldp/concepts/pipelines>

## Conclua o módulo

- [ ] Expliquei o tema sem consulta.
- [ ] Executei os laboratórios aplicáveis e publiquei minhas evidências.
- [ ] Resolvi as 30 questões e registrei meus erros.
- [ ] Refiz os pontos fracos.
