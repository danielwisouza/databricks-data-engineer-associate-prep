# 03 — Gabarito comentado

Consulte somente depois de responder.

**01. B** — Bronze preserva os dados próximos ao formato original e permite replay. Silver faz curadoria; Gold atende consumo.

**02. A** — TRY_CAST devolve NULL para conteúdo malformado em conversões suportadas; CAST pode lançar erro.

**03. A** — isNull() testa NULL explicitamente; comparações comuns com NULL produzem valor desconhecido.

**04. D** — withColumn adiciona a coluna indicada ou substitui a existente sem remover as demais.

**05. B** — split divide uma string usando a expressão delimitadora e produz array; explode exige array ou map.

**06. D** — explode_outer fornece linha nula para coleções vazias/nulas, além das linhas por elemento.

**07. C** — A notação de caminho acessa campos de struct diretamente; não precisa explodir.

**08. C** — O left join preserva todas as linhas à esquerda; atributos não correspondentes ficam nulos.

**09. A** — O left anti retorna as linhas do lado esquerdo sem correspondência à direita.

**10. A** — A junção pela chave composta exige que ambas as colunas tenham correspondência.

**11. B** — Produto cartesiano: 12 × 5 = 60 pares.

**12. D** — Um fato com mais de uma correspondência na dimensão gera várias linhas; valide cardinalidade e chave.

**13. C** — Broadcast distribui a pequena dimensão aos executors e permite o join local.

**14. C** — unionByName resolve as colunas pelo nome; não remove duplicatas automaticamente.

**15. A** — allowMissingColumns=True permite a união por nome com campos ausentes preenchidos por NULL.

**16. B** — UNION ALL conserva registros repetidos; UNION retornaria 110 linhas neste cenário.

**17. C** — dropDuplicates com subset usa a chave para comparar duplicatas, sem definir preferência entre versões.

**18. D** — A janela ordenada escolhe a versão explicitamente, e event_id resolve empates.

**19. C** — A deduplicação determinística garante uma entrada aplicável por chave da origem.

**20. B** — COUNT(*)=4; COUNT(amount)=3 não nulos; DISTINCT contém apenas 10 e 20.

**21. B** — groupBy por loja e agg com sum calcula uma soma de cada grupo.

**22. A** — approx_count_distinct estima a cardinalidade; count_distinct atende exigência exata.

**23. D** — (10×100 + 90×200)/100 = 190. Média simples das duas médias não considera o volume.

**24. B** — Materialized view persiste o resultado de uma consulta e o atualiza no refresh, incrementalmente quando suportado.

**25. C** — A view padrão armazena a definição, não o resultado; a consulta é avaliada ao acesso.

**26. A** — Streaming tables processam registros novos incrementalmente; alterações de origem pedem padrões como AUTO CDC.

**27. A** — DROP ROW remove apenas registros que violam a regra; o comportamento padrão mantém e registra; FAIL interrompe a atualização afetada.

**28. C** — FAIL UPDATE bloqueia o fluxo afetado ao detectar a violação.

**29. D** — shuffle.partitions afeta a distribuição do shuffle SQL; reavalie execução, tamanho de tarefas e spill.

**30. D** — Broadcast consome memória nos executors. Verifique a mudança de plano e ajuste de acordo com métricas, sem generalizar.

