# Simulado RENEWAL B — Gabarito

**01. B** — A leitura via Spark/standard connector permite controlar a lógica e as opções de consumo da fonte.

Origem: módulo 02, questão 20.

**02. B** — Mensure performance sob mesmas premissas e valide a correção dos dados.

Origem: módulo 06, questão 30.

**03. A** — A agregação de somas parciais permite distribuir a chave quente e recompor a soma.

Origem: módulo 06, questão 12.

**04. B** — Fan-out/fan-in permite paralelismo onde os dados são independentes e bloqueia Gold até os dois pré-requisitos.

Origem: módulo 04, questão 02.

**05. C** — CDC registra e aplica alterações da origem, inclusive updates e deletes, sem exigir a releitura completa diária.

Origem: módulo 02, questão 22.

**06. C** — Auto Loader é a fonte cloudFiles; cloudFiles.format identifica o formato dos arquivos subjacentes.

Origem: módulo 02, questão 07.

**07. C** — USE CONNECTION é o privilégio específico para utilizar uma connection existente; outros direitos sobre destino também podem ser necessários.

Origem: módulo 02, questão 21.

**08. A** — Queueing permite enfileirar runs quando a capacidade está ocupada, respeitando limites aplicáveis.

Origem: módulo 04, questão 25.

**09. B** — Valores do bundle materializam-se na configuração implantada; parâmetros do job são entradas específicas de uma execução.

Origem: módulo 05, questão 13.

**10. C** — from_json interpreta strings JSON conforme um schema, produzindo estruturas tipadas, como structs e arrays.

Origem: módulo 02, questão 28.

**11. B** — Bronze preserva os dados próximos ao formato original e permite replay. Silver faz curadoria; Gold atende consumo.

Origem: módulo 03, questão 01.

**12. A** — COPY INTO carrega arquivos incrementais em uma tabela Delta e ignora os arquivos já processados por padrão.

Origem: módulo 02, questão 01.

**13. B** — AvailableNow processa os dados disponíveis em micro-lotes e encerra. O checkpoint preservado permite retomar no próximo job.

Origem: módulo 02, questão 02.

**14. C** — A junção pela chave composta exige que ambas as colunas tenham correspondência.

Origem: módulo 03, questão 10.

**15. C** — O repositório deve representar a configuração aprovada; redeploy reforça consistência.

Origem: módulo 05, questão 25.

**16. B** — A classificação precisa de uma política aplicável para controlar visibilidade; tag não é máscara por si só.

Origem: módulo 07, questão 28.

**17. D** — split divide uma string usando a expressão delimitadora e produz array; explode exige array ou map.

Origem: módulo 03, questão 05.

**18. C** — Repair permite recuperar partes afetadas em um run, sem repetir tarefas completas desnecessariamente.

Origem: módulo 06, questão 04.

**19. B** — DESCRIBE EXTENDED pode exibir o tipo e a localização; contagem não identifica tipo de armazenamento.

Origem: módulo 07, questão 08.

**20. D** — Streaming tables processam registros novos incrementalmente; alterações de origem pedem padrões como AUTO CDC.

Origem: módulo 03, questão 26.

**21. C** — Broadcast distribui a pequena dimensão aos executors e permite o join local.

Origem: módulo 03, questão 13.

**22. D** — explode_outer fornece linha nula para coleções vazias/nulas, além das linhas por elemento.

Origem: módulo 03, questão 06.

**23. B** — Run now executa sob demanda e pode usar valores definidos para a execução.

Origem: módulo 04, questão 17.

**24. D** — O hash do commit referencia a revisão exata do código.

Origem: módulo 05, questão 04.

**25. B** — A coluna de dados resgatados preserva campos não compatíveis, incluindo valores com tipos inesperados, para tratamento posterior.

Origem: módulo 02, questão 12.

