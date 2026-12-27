# 06 — Monitoramento, troubleshooting e otimização

**Prova completa:** 10% | **Renovação:** 12%

- [Apresentação PowerPoint](06-monitoring-optimization.pptx)
- [30 questões de revisão](quiz.md)
- [Gabarito comentado](answers.md)
- [Pasta de laboratórios](notebooks/)

## Objetivos e conteúdo

### Monitorar antes de otimizar

- Estabeleça a linha de base: duração, quantidade de registros, volume lido/escrito, custo e falhas por execução.
- Compare execuções semelhantes (mesmo volume, código, runtime, configuração e dependências); uma execução maior pode ser normal pelo crescimento de dados.
- Use Jobs & Pipelines para observar execução e dependências; desça ao Spark UI para investigar a execução distribuída.
- Faça uma mudança por vez e meça novamente, preservando a qualidade dos resultados.

### Histórico de runs e comportamento

- Na tela Runs, examine início/fim, duração, estado, tarefas, parâmetros e erro quando disponível.
- Compare a mediana de um conjunto de runs bem-sucedidas com a duração atual; não use uma execução isolada como baseline.
- Um aumento de tempo de setup não é igual a aumento de tempo de processamento.
- Registre o ID do run e a tarefa afetada, permitindo reproduzir e analisar o incidente.

### DAG: encontrar o bloqueio

- Na visualização Graph, uma dependência liga tarefas de um job em um grafo acíclico direcionado.
- Uma tarefa que não iniciou pode estar aguardando ou depender de uma tarefa anterior que falhou.
- Estados: Failed indica erro; Timed Out indica limite de duração atingido; Skipped/Excluded podem refletir configuração ou dependências.
- Abra primeiro o erro upstream, os logs e o output da tarefa. Corrija a causa e avalie Repair run.

### Repair, retries e recuperação

- O Repair run reexecuta tarefas que falharam e dependentes conforme a seleção, evitando repetir trabalho concluído desnecessariamente.
- Retries são adequados para erros transitórios, com número máximo e intervalo definidos; falhas de lógica precisam de correção.
- Reexecutar não torna o código idempotente. Use chaves e MERGE, controles de processamento ou estratégia de substituição segura.
- Antes do repair, valide o estado parcial do destino e os efeitos de side effects, notificações e escrita append.

### Análise de Spark UI

- Abra a aba Jobs para localizar o processamento lento, depois Stages e Tasks para identificar onde o tempo foi gasto.
- Compare distribuição de duração das tasks, registros, input/output, shuffle read/write, spill e GC.
- Um stage depende da troca de dados anterior; wide transformations como joins e groupBy frequentemente introduzem shuffle.
- Distinga driver (coordenação) de executors (processamento distribuído) e examine logs e métricas do componente que falhou.

### Data skew e shuffle

- Skew significa distribuição desequilibrada: poucas partições recebem dados muito maiores e prolongam o stage.
- Shuffle move dados entre executores; grandes volumes de leitura/escrita de shuffle podem aumentar rede e disco.
- Detecte skew comparando máximo e mediana de duração/volume; cores ociosos enquanto uma task fica ativa são indício.
- Reduza dados antes do join, considere AQE para joins, broadcast de dimensão pequena e salting quando a chave de agregação domina.

### Spill e pressão de memória

- Memory spill e disk spill indicam que o processamento excedeu a memória de execução disponível e deslocou dados para disco.
- Reduza colunas e linhas cedo; evite joins sobre conjuntos desnecessariamente grandes.
- Partições muito grandes podem exigir mais memória; ajuste quantidade de partições e tamanho de worker com evidência.
- Spill é um sintoma de pressão, não prova de que qualquer OOM ocorrerá. Compare tempo, disco, GC e tamanho do stage.

### Falhas de compute e dependências

- Se compute não inicia, verifique eventos de provisionamento, quotas, disponibilidade de VM, políticas, rede e scripts de inicialização.
- Erros de instalação de bibliotecas: abra detalhes, confira compatibilidade com Runtime/Python, versões e acesso ao repositório.
- OOM no driver é comum ao coletar muitos dados localmente (collect/toPandas); reduza o resultado ou preserve distribuição.
- OOM em executor demanda investigar partições, skew, cache, GC e memória. Aumentar recursos sem diagnóstico pode não resolver.

### Liquid clustering e layout

- Liquid clustering organiza os arquivos segundo chaves escolhidas, aprimorando data skipping em consultas seletivas.
- Para tabelas compatíveis, substitui estratégias tradicionais de particionamento e ZORDER; não combine essas estratégias indiscriminadamente.
- Use CLUSTER BY (colunas) ou CLUSTER BY AUTO quando disponível; escolha chaves frequentes nos filtros e monitore benefício.
- OPTIMIZE reescreve arquivos conforme o layout; clustering não elimina a necessidade de analisar shuffle ou skew em joins.

### Predictive optimization

- Em tabelas gerenciadas elegíveis do Unity Catalog, automatiza manutenção como OPTIMIZE, VACUUM e ANALYZE.
- Pode reduzir esforço operacional e evitar tarefas manuais redundantes; confirme disponibilidade e configuração no ambiente.
- VACUUM remove arquivos antigos não referenciados conforme retenção, limitando time travel; não use retenção agressiva sem avaliar recuperação.
- ANALYZE mantém estatísticas; OPTIMIZE trabalha sobre layout e compactação, não corrige sozinho dados incorretos.

### Laboratório: diagnosticar regressão

- Crie dados sintéticos com uma chave dominante; execute groupBy por cliente e registre volume, duração e métricas do stage.
- Faça um join de dimensão pequena, aplique broadcast quando suportado e compare shuffle; valide que a contagem e soma permanecem iguais.
- Para skew de agregação, teste salting e agregação em duas etapas com soma; confirme igualdade da métrica final.
- Documente o baseline, hipótese, alteração, comparação e próximos passos. Em serverless, use o perfil de consulta quando Spark UI não estiver disponível.

## Referências oficiais

- <https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf>
- <https://docs.databricks.com/aws/en/jobs/monitor>
- <https://docs.databricks.com/aws/en/jobs/repair-job-failures>
- <https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/>
- <https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/long-spark-stage-page>
- <https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/>
- <https://learn.microsoft.com/en-us/azure/databricks/compute/troubleshooting/cluster-error-codes>
- <https://docs.databricks.com/aws/en/tables/clustering>
- <https://docs.databricks.com/aws/en/optimizations/>
- <https://docs.databricks.com/aws/en/tables/operations/optimize>

## Conclua o módulo

- [ ] Expliquei o tema sem consulta.
- [ ] Executei os laboratórios aplicáveis e publiquei minhas evidências.
- [ ] Resolvi as 30 questões e registrei meus erros.
- [ ] Refiz os pontos fracos.
