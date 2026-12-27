# 02 — Gabarito comentado

Consulte somente depois de responder.

**01. B** — COPY INTO carrega arquivos incrementais em uma tabela Delta e ignora os arquivos já processados por padrão.

**02. A** — AvailableNow processa os dados disponíveis em micro-lotes e encerra. O checkpoint preservado permite retomar no próximo job.

**03. A** — A operação é idempotente por arquivo, de modo que os arquivos previamente processados são ignorados sem force.

**04. D** — A idempotência do COPY INTO identifica arquivos, e não entidades de negócio. A unicidade do order_id exige lógica explícita.

**05. B** — Volumes oferecem armazenamento governado para arquivos e acessível ao compute autorizado; caminhos locais não são compartilhados automaticamente.

**06. D** — Auto Loader foi projetado para descoberta escalável de arquivos e ingestão incremental com estado de progresso.

**07. C** — Auto Loader é a fonte cloudFiles; cloudFiles.format identifica o formato dos arquivos subjacentes.

**08. C** — Checkpoints representam o estado de uma consulta; o compartilhamento indevido mistura estados e pode produzir resultados incorretos.

**09. A** — O checkpoint registra progresso e estado da consulta. Reutilizá-lo em um processamento compatível permite retomada.

**10. A** — No modo rescue, novas colunas não ampliam automaticamente o schema, mas seus dados são preservados na coluna resgatada.

**11. B** — Nesse modo o schema inferido é atualizado antes da interrupção; um reinício com a configuração adequada permite incorporar as colunas.

**12. D** — A coluna de dados resgatados preserva campos não compatíveis, incluindo valores com tipos inesperados, para tratamento posterior.

**13. B** — schemaHints orienta a inferência do tipo de campos. FORMAT_OPTIONS de cabeçalho se destina a CSV, e checkpoint não define tipo.

**14. C** — Eventos de arquivo ajudam a descobrir novas chegadas de forma escalável; não garantem ordem de entidades nem deduplicação de negócio.

**15. A** — VALIDATE testa o conteúdo sem persistir a carga; as demais alternativas não realizam essa validação.

**16. B** — PATTERN permite selecionar nomes correspondentes a uma expressão; FILES especifica uma lista explícita.

**17. C** — mergeSchema em COPY_OPTIONS possibilita mesclar esquemas compatíveis com a tabela de destino. force se refere ao reprocessamento de arquivos.

**18. D** — force ignora o histórico de arquivos processados para a carga selecionada, podendo anexar novamente seus registros.

**19. C** — O conector gerenciado fornece integração configurável e automatiza aspectos específicos da fonte, inclusive ingestão incremental quando suportada.

**20. B** — A leitura via Spark/standard connector permite controlar a lógica e as opções de consumo da fonte.

**21. B** — USE CONNECTION é o privilégio específico para utilizar uma connection existente; outros direitos sobre destino também podem ser necessários.

**22. A** — CDC registra e aplica alterações da origem, inclusive updates e deletes, sem exigir a releitura completa diária.

**23. D** — Na arquitetura de CDC padrão, o gateway captura snapshots/mudanças e o pipeline de ingestão aplica o staging ao destino.

**24. B** — O processamento customizado pode controlar paginação, posição de leitura, autenticação e falhas, além de agendamento.

**25. C** — DataFrameReader com format('jdbc'), URL e tabela/consulta é a API de leitura JDBC. Deve-se fornecer autenticação conforme a origem.

**26. A** — O paralelismo JDBC pode acelerar, mas pode abrir muitas conexões e sobrecarregar o banco. Escolha os limites e partições de forma consciente.

**27. A** — O estado deve refletir progresso efetivamente persistido, com estratégia de idempotência para retries e eventuais registros atrasados.

**28. C** — from_json interpreta strings JSON conforme um schema, produzindo estruturas tipadas, como structs e arrays.

**29. D** — explode transforma os elementos do array em linhas e permite manter colunas do registro pai. Se arrays vazios/NULL precisarem ser retidos, avalie explode_outer.

**30. D** — Volumes atendem aos arquivos não tabulares; uma tabela Delta pode guardar metadados, identificadores e conteúdo extraído para governança e consumo.

