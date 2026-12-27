# 06 — Gabarito comentado

Consulte somente depois de responder.

**01. C** — A duração absoluta cresceu com os dados; compare base semelhante e métricas antes de alterar recursos.

**02. A** — O bloqueio upstream explica as tarefas dependentes; diagnostique a primeira falha.

**03. B** — A tarefa foi encerrada por limite; revise a duração permitida e monitore.

**04. A** — Repair permite recuperar partes afetadas em um run, sem repetir tarefas completas desnecessariamente.

**05. D** — Repair não desfaz escritas parciais nem garante idempotência.

**06. B** — O aumento está no setup, não no processamento.

**07. B** — O histórico mostra padrões e permite identificar mudanças associadas a erros.

**08. B** — O estado pode refletir limite de concorrência, antes de executar processamento.

**09. A** — Shuffle representa movimentação de dados causada pela redistribuição.

**10. D** — Agregações globais por chave precisam reunir registros correspondentes; operações locais tendem a ser narrow.

**11. D** — O desequilíbrio entre tasks sugere skew, com a partição dominante determinando o tempo total.

**12. C** — A agregação de somas parciais permite distribuir a chave quente e recompor a soma.

**13. A** — Broadcast replica a pequena dimensão e evita redistribuir toda a fato pela chave.

**14. C** — Spill ocorre por pressão de memória de execução em operações como sort; reduza o volume ou ajuste partições/recursos.

**15. B** — Reduzir largura dos dados antes do shuffle diminui memória e movimentação.

**16. C** — toPandas transfere os dados ao processo local; reduzir o resultado evita sobrecarregar o driver.

**17. B** — A evidência aponta para concentração de dados por task de executor.

**18. D** — Mais partições pode aliviar partições grandes, mas também gerar overhead; confirme por medidas.

**19. D** — É um erro de provisionamento, não do código de transformação.

**20. C** — O script precisa estar acessível e executável durante o startup.

**21. C** — A incompatibilidade de pacote deve ser resolvida no ambiente de dependências.

**22. A** — A falha ocorre quando o compute não consegue obter o pacote.

**23. B** — Liquid clustering organiza arquivos para ajudar data skipping e adaptar chaves às consultas.

**24. D** — Liquid clustering é estratégia de layout; não combina indiscriminadamente com particionamento ou ZORDER.

**25. A** — A manutenção física depende das operações e da versão; alterar chave não garante reescrita instantânea.

**26. B** — Predictive optimization realiza manutenção automatizada de tabelas gerenciadas.

**27. A** — A automação de manutenção pode substituir scheduling redundante; confirme antes de remover.

**28. D** — Arquivos removidos deixam de estar disponíveis para consultas antigas dependentes deles.

**29. A** — Layout e estatísticas adequados favorecem leitura de menos arquivos em filtros seletivos.

**30. C** — Mensure performance sob mesmas premissas e valide a correção dos dados.

