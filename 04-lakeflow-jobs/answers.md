# 04 — Gabarito comentado

Consulte somente depois de responder.

**01. B** — A dependência no DAG estabelece a ordem real; horários e nomes não expressam pré-requisito.

**02. C** — Fan-out/fan-in permite paralelismo onde os dados são independentes e bloqueia Gold até os dois pré-requisitos.

**03. D** — All succeeded exige sucesso de todas as dependências.

**04. A** — All done espera a conclusão das predecessoras sem exigir sucesso.

**05. B** — O estado de falha das dependências, não um valor de negócio, define o disparo.

**06. C** — If/else avalia uma expressão baseada no dado computado, mesmo quando a task teve sucesso.

**07. D** — Task values são resultados pequenos compartilháveis por referência durante a mesma run.

**08. A** — A sintaxe de valor dinâmico usa tasks.<task_key>.values.<key>.

**09. B** — For each itera sobre o conjunto de entradas sem duplicar configurações de task.

**10. C** — {{input.<campo>}} extrai um campo do objeto correspondente à iteração atual.

**11. D** — Retries repetem a task após falhas transitórias; idempotência reduz duplicação.

**12. A** — O timeout precisa comportar duração esperada, com folga e monitoramento.

**13. B** — Repair run reexecuta as tarefas necessárias e preserva etapas bem-sucedidas quando apropriado.

**14. C** — File arrival é orientado à chegada de arquivos, evitando execuções periódicas sem novos dados.

**15. D** — O gatilho de atualização de tabela reage ao evento de dados, quando elegível.

**16. A** — Um schedule temporal atende ao horário fixo e ao SLA do cenário.

**17. B** — Run now executa sob demanda e pode usar valores definidos para a execução.

**18. C** — Um job pode acionar a pipeline; o pipeline resolve dependências entre seus próprios datasets.

**19. D** — A Pipeline task aponta para um pipeline existente e dispara sua atualização.

**20. A** — A SQL query task executa a consulta salva usando o SQL warehouse especificado.

**21. B** — A task de dashboard atualiza o dashboard e a dependência assegura dados Gold prontos.

**22. C** — Notebook task aceita parâmetros de widgets; o método get lê o valor recebido.

**23. D** — Task values e parâmetros são adequados para metadados pequenos, não datasets volumosos.

**24. A** — O limite de runs concorrentes atua no job como um todo.

**25. B** — Queueing permite enfileirar runs quando a capacidade está ocupada, respeitando limites aplicáveis.

**26. C** — Run Job invoca outro workflow configurado no workspace.

**27. D** — At least one succeeded exige ao menos um sucesso, não sucesso geral.

**28. A** — A identidade de execução precisa de permissões para os recursos acessados, separadas das permissões de gerenciamento do job.

**29. B** — O estado pode ser resultado esperado do controle de fluxo, não falha de infraestrutura.

**30. C** — Retries devem ser seguros; chaves/MERGE ou controles de checkpoint evitam efeitos duplicados.

