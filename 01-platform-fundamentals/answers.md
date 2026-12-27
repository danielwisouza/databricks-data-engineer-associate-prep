# 01 — Gabarito comentado

Consulte somente depois de responder.

**01. B** — Lakehouse permite servir múltiplas cargas sobre dados comuns; Delta oferece transações e Unity Catalog oferece governança.

**02. B** — O armazenamento persistente está separado dos recursos de execução. O encerramento do compute não elimina a tabela.

**03. B** — O compute plane fornece a infraestrutura de execução; control plane gerencia serviços, ações e coordenação.

**04. C** — Vincular workspaces a um metastore possibilita governança compartilhada, mas não substitui privilégios e eventuais restrições de workspace.

**05. D** — Na estrutura catalog.schema.object, silver é o segundo nível; analytics é o catálogo e customers é o objeto.

**06. A** — Volumes representam armazenamento de arquivos governado no Unity Catalog, inclusive para dados ainda não tabulares.

**07. C** — Linhagem registra dependências observadas entre ativos e pode ser explorada para análise de impacto a jusante ou a montante.

**08. D** — A managed table delega ao Unity Catalog o gerenciamento dos metadados e do ciclo de vida do armazenamento dos dados.

**09. C** — O transaction log representa o estado versionado da tabela e identifica quais arquivos compõem cada snapshot válido.

**10. C** — Atomicidade trata a transação como uma unidade: o commit deve ser inteiro ou não se tornar uma alteração visível.

**11. A** — Schema enforcement protege a estrutura contra gravações incompatíveis. Evolução precisa ser configurada ou feita explicitamente.

**12. B** — Schema evolution permite mudanças compatíveis ou explicitamente definidas, como adicionar campos, sem precisar descartar toda a tabela.

**13. C** — A consulta VERSION AS OF lê um snapshot histórico, desde que o log e os arquivos necessários permaneçam disponíveis.

**14. A** — DESCRIBE HISTORY retorna versões e informações sobre operações, incluindo identidade e métricas quando registradas.

**15. A** — VACUUM remove data files não referenciados após a retenção; time travel deixa de funcionar se os arquivos exigidos pela versão forem removidos.

**16. C** — RESTORE efetua um novo commit baseado no estado histórico. Time travel sozinho somente consulta e não altera a versão corrente.

**17. C** — Delta integra-se ao Spark e pode ser acessado por cargas batch e streaming conforme as operações e configurações escolhidas.

**18. A** — Serverless notebooks suporta execução interativa compatível sem dimensionar ou provisionar clusters manualmente.

**19. C** — Job serverless é indicado para cargas automatizadas compatíveis, provisionando e escalando a infraestrutura de execução.

**20. A** — Um SQL warehouse serverless atende workloads SQL interativas e pode ajustar capacidade conforme concorrência; um job cluster não é a escolha de BI.

**21. D** — Classic jobs compute fornece controle de configuração para cargas automatizadas que não podem usar serverless.

**22. B** — A principal diferença é quem gerencia e onde são provisionados os recursos de execução; ambos podem trabalhar sobre dados governados.

**23. D** — Autoscaling aumenta ou reduz capacidade segundo a demanda. Auto-termination atua sobre a ociosidade, não sobre o número de workers.

**24. D** — Encerrar automaticamente compute inativo reduz tempo ligado sem necessidade. Não é a mesma função de autoscaling.

**25. D** — Photon acelera operações suportadas de Spark SQL e DataFrames. Operações não suportadas podem usar o motor Spark.

**26. B** — Pools podem manter instâncias prontas para reaproveitamento e reduzir espera, mas é preciso avaliar cobranças cloud pela infraestrutura ociosa.

**27. A** — Standard access mode atende muitos cenários multiusuário com isolamento e governança; Dedicated é destinado a um usuário ou grupo e pode atender funcionalidades específicas.

**28. C** — A análise deve considerar a quantidade de uso, preço e componentes de infraestrutura, armazenamento ou rede que se apliquem à arquitetura.

**29. A** — Menor duração não assegura menor custo: SKUs, modos de performance e consumo devem ser comparados para a mesma carga e meta.

**30. A** — A tabela de uso faturável fornece registros de consumo e atributos como recursos/SKUs/tags. Preços adequados permitem aproximar ou calcular valores, considerando os demais custos.

