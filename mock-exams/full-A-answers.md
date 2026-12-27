# Simulado FULL A — Gabarito

**01. D** — explode transforma os elementos do array em linhas e permite manter colunas do registro pai. Se arrays vazios/NULL precisarem ser retidos, avalie explode_outer.

Origem: módulo 02, questão 29.

**02. C** — Predictive optimization realiza manutenção automatizada de tabelas gerenciadas.

Origem: módulo 06, questão 26.

**03. B** — COUNT(*)=4; COUNT(amount)=3 não nulos; DISTINCT contém apenas 10 e 20.

Origem: módulo 03, questão 20.

**04. C** — O binding associa a definição lógica do bundle ao recurso existente; sem vínculo, um deploy pode criar outro job.

Origem: módulo 05, questão 24.

**05. C** — O conector gerenciado fornece integração configurável e automatiza aspectos específicos da fonte, inclusive ingestão incremental quando suportada.

Origem: módulo 02, questão 19.

**06. A** — SHOW GRANTS inspeciona privilégios no objeto; a visibilidade depende da autorização.

Origem: módulo 07, questão 15.

**07. A** — A junção pela chave composta exige que ambas as colunas tenham correspondência.

Origem: módulo 03, questão 10.

**08. B** — isNull() testa NULL explicitamente; comparações comuns com NULL produzem valor desconhecido.

Origem: módulo 03, questão 03.

**09. C** — schemaHints orienta a inferência do tipo de campos. FORMAT_OPTIONS de cabeçalho se destina a CSV, e checkpoint não define tipo.

Origem: módulo 02, questão 13.

**10. A** — Streaming tables processam registros novos incrementalmente; alterações de origem pedem padrões como AUTO CDC.

Origem: módulo 03, questão 26.

**11. C** — FAIL UPDATE bloqueia o fluxo afetado ao detectar a violação.

Origem: módulo 03, questão 28.

**12. A** — Repair permite recuperar partes afetadas em um run, sem repetir tarefas completas desnecessariamente.

Origem: módulo 06, questão 04.

**13. A** — toPandas transfere os dados ao processo local; reduzir o resultado evita sobrecarregar o driver.

Origem: módulo 06, questão 16.

**14. B** — Queueing permite enfileirar runs quando a capacidade está ocupada, respeitando limites aplicáveis.

Origem: módulo 04, questão 25.

**15. A** — DataFrameReader com format('jdbc'), URL e tabela/consulta é a API de leitura JDBC. Deve-se fornecer autenticação conforme a origem.

Origem: módulo 02, questão 25.

**16. A** — withColumn adiciona a coluna indicada ou substitui a existente sem remover as demais.

Origem: módulo 03, questão 04.

**17. A** — At least one succeeded exige ao menos um sucesso, não sucesso geral.

Origem: módulo 04, questão 27.

**18. B** — Managed é apropriada quando Unity Catalog administra localização e ciclo de arquivos.

Origem: módulo 07, questão 02.

**19. C** — Auto Loader é a fonte cloudFiles; cloudFiles.format identifica o formato dos arquivos subjacentes.

Origem: módulo 02, questão 07.

**20. D** — For each itera sobre o conjunto de entradas sem duplicar configurações de task.

Origem: módulo 04, questão 09.

**21. A** — approx_count_distinct estima a cardinalidade; count_distinct atende exigência exata.

Origem: módulo 03, questão 22.

**22. D** — Pull traz as mudanças do remoto para a branch local.

Origem: módulo 05, questão 03.

**23. D** — Filtros e máscaras restringem acessos concedidos; não concedem o privilégio de leitura.

Origem: módulo 07, questão 26.

**24. D** — Broadcast replica a pequena dimensão e evita redistribuir toda a fato pela chave.

Origem: módulo 06, questão 13.

**25. D** — O processamento customizado pode controlar paginação, posição de leitura, autenticação e falhas, além de agendamento.

Origem: módulo 02, questão 24.

**26. C** — ABAC estabelece regras centralizadas que se aplicam a objetos compatíveis marcados.

Origem: módulo 07, questão 27.

**27. D** — Run now executa sob demanda e pode usar valores definidos para a execução.

Origem: módulo 04, questão 17.

**28. C** — dropDuplicates com subset usa a chave para comparar duplicatas, sem definir preferência entre versões.

Origem: módulo 03, questão 17.

**29. C** — A coluna de dados resgatados preserva campos não compatíveis, incluindo valores com tipos inesperados, para tratamento posterior.

Origem: módulo 02, questão 12.

**30. A** — A operação é idempotente por arquivo, de modo que os arquivos previamente processados são ignorados sem force.

Origem: módulo 02, questão 03.

**31. A** — mergeSchema em COPY_OPTIONS possibilita mesclar esquemas compatíveis com a tabela de destino. force se refere ao reprocessamento de arquivos.

Origem: módulo 02, questão 17.

**32. C** — Git folders integram arquivos e notebooks do workspace ao repositório Git remoto.

Origem: módulo 05, questão 01.

**33. D** — SET MANAGED converte o tipo da tabela; outros comandos não efetuam essa mudança.

Origem: módulo 07, questão 06.

**34. D** — unionByName resolve as colunas pelo nome; não remove duplicatas automaticamente.

Origem: módulo 03, questão 14.

**35. D** — O hash do commit referencia a revisão exata do código.

Origem: módulo 05, questão 04.

**36. C** — Pools podem manter instâncias prontas para reaproveitamento e reduzir espera, mas é preciso avaliar cobranças cloud pela infraestrutura ociosa.

Origem: módulo 01, questão 26.

**37. B** — Atomicidade trata a transação como uma unidade: o commit deve ser inteiro ou não se tornar uma alteração visível.

Origem: módulo 01, questão 10.

**38. C** — O timeout precisa comportar duração esperada, com folga e monitoramento.

Origem: módulo 04, questão 12.

**39. A** — Privilégios de uso são necessários, mas não autorizam leitura por si só.

Origem: módulo 07, questão 10.

**40. C** — TRY_CAST devolve NULL para conteúdo malformado em conversões suportadas; CAST pode lançar erro.

Origem: módulo 03, questão 02.

**41. A** — O estado pode ser resultado esperado do controle de fluxo, não falha de infraestrutura.

Origem: módulo 04, questão 29.

**42. B** — File arrival é orientado à chegada de arquivos, evitando execuções periódicas sem novos dados.

Origem: módulo 04, questão 14.

**43. B** — O guia cita deny; a documentação delimita o modelo legado e o mecanismo ABAC Beta.

Origem: módulo 07, questão 19.

**44. A** — Job serverless é indicado para cargas automatizadas compatíveis, provisionando e escalando a infraestrutura de execução.

Origem: módulo 01, questão 19.

**45. A** — databricks.yml é a configuração raiz reconhecida pelo Databricks CLI.

Origem: módulo 05, questão 06.

