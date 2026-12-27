# Simulado RENEWAL A — Gabarito

**01. D** — groupBy por loja e agg com sum calcula uma soma de cada grupo.

Origem: módulo 03, questão 21.

**02. A** — Arquivos removidos deixam de estar disponíveis para consultas antigas dependentes deles.

Origem: módulo 06, questão 28.

**03. D** — (10×100 + 90×200)/100 = 190. Média simples das duas médias não considera o volume.

Origem: módulo 03, questão 23.

**04. D** — Repair run reexecuta as tarefas necessárias e preserva etapas bem-sucedidas quando apropriado.

Origem: módulo 04, questão 13.

**05. A** — Checkpoints representam o estado de uma consulta; o compartilhamento indevido mistura estados e pode produzir resultados incorretos.

Origem: módulo 02, questão 08.

**06. A** — Para regras pontuais, controle direto em tabela pode ser mais simples que política global.

Origem: módulo 07, questão 29.

**07. D** — Credenciais não devem estar em código; secret manager/secret scope restringe acesso e evita versionamento.

Origem: módulo 05, questão 22.

**08. B** — Produto cartesiano: 12 × 5 = 60 pares.

Origem: módulo 03, questão 11.

**09. D** — mergeSchema em COPY_OPTIONS possibilita mesclar esquemas compatíveis com a tabela de destino. force se refere ao reprocessamento de arquivos.

Origem: módulo 02, questão 17.

**10. B** — force ignora o histórico de arquivos processados para a carga selecionada, podendo anexar novamente seus registros.

Origem: módulo 02, questão 18.

**11. D** — unionByName resolve as colunas pelo nome; não remove duplicatas automaticamente.

Origem: módulo 03, questão 14.

**12. C** — O script precisa estar acessível e executável durante o startup.

Origem: módulo 06, questão 20.

**13. B** — Auto Loader foi projetado para descoberta escalável de arquivos e ingestão incremental com estado de progresso.

Origem: módulo 02, questão 06.

**14. A** — A SQL query task executa a consulta salva usando o SQL warehouse especificado.

Origem: módulo 04, questão 20.

**15. C** — CREATE TABLE no schema autoriza a criação de tabelas sem abrir toda a administração.

Origem: módulo 07, questão 16.

**16. B** — A idempotência do COPY INTO identifica arquivos, e não entidades de negócio. A unicidade do order_id exige lógica explícita.

Origem: módulo 02, questão 04.

**17. D** — ${var.<nome>} é a referência para variáveis declaradas no bundle.

Origem: módulo 05, questão 11.

**18. D** — O left join preserva todas as linhas à esquerda; atributos não correspondentes ficam nulos.

Origem: módulo 03, questão 08.

**19. B** — A sintaxe de valor dinâmico usa tasks.<task_key>.values.<key>.

Origem: módulo 04, questão 08.

**20. D** — Git versiona código; deploy aplica a configuração versionada ao ambiente.

Origem: módulo 05, questão 30.

**21. A** — O checkpoint registra progresso e estado da consulta. Reutilizá-lo em um processamento compatível permite retomada.

Origem: módulo 02, questão 09.

**22. B** — shuffle.partitions afeta a distribuição do shuffle SQL; reavalie execução, tamanho de tarefas e spill.

Origem: módulo 03, questão 29.

**23. B** — Mais partições pode aliviar partições grandes, mas também gerar overhead; confirme por medidas.

Origem: módulo 06, questão 18.

**24. C** — schemaHints orienta a inferência do tipo de campos. FORMAT_OPTIONS de cabeçalho se destina a CSV, e checkpoint não define tipo.

Origem: módulo 02, questão 13.

**25. D** — A operação é idempotente por arquivo, de modo que os arquivos previamente processados são ignorados sem force.

Origem: módulo 02, questão 03.

