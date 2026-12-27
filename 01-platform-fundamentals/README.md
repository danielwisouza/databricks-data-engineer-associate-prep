# 01 — Plataforma Databricks

**Prova completa:** 6% | **Renovação:** Base de apoio

- [Apresentação PowerPoint](01-platform-fundamentals.pptx)
- [30 questões de revisão](quiz.md)
- [Gabarito comentado](answers.md)
- [Pasta de laboratórios](notebooks/)

## Objetivos e conteúdo

### Arquitetura Lakehouse e seus componentes

- Lakehouse combina a flexibilidade do data lake com confiabilidade e desempenho analítico de um data warehouse.
- Dados persistidos no armazenamento de objetos da nuvem (ADLS, S3 ou GCS), com compute desacoplado para processá-los.
- Delta Lake adiciona suporte transacional; Unity Catalog organiza os ativos e aplica governança centralizada.
- Engenharia, SQL/BI e ML podem consultar produtos de dados comuns sem replicar tudo para sistemas separados.
- Exemplo: vendas são ingeridas em Delta, tratadas em PySpark e consumidas por consultas SQL no BI.

### Account, workspace e metastore

- Account é o nível de administração da organização: workspaces, identidades e recursos de governança.
- Workspace é o ambiente colaborativo de notebooks, Git folders, jobs, consultas SQL e dashboards.
- Metastore do Unity Catalog centraliza metadados e políticas de acesso; workspaces vinculados podem acessar ativos comuns quando autorizados.
- Namespace de três níveis: catalog.schema.object — exemplo: training.silver.orders.
- Separar ambientes por workspaces e catálogos é uma decisão de arquitetura, não uma consequência automática do nome da tabela.

### Control plane e compute plane

- Control plane reúne serviços gerenciados de coordenação, interfaces e APIs; não é o motor que executa os DataFrames.
- Compute plane é a infraestrutura que executa consultas, notebooks e pipelines.
- Classic compute: infraestrutura na conta/assinatura cloud do cliente, com configuração conforme suas políticas.
- Serverless compute: infraestrutura gerenciada pelo Databricks; reduz tarefas de provisionamento e escala.
- Em ambos, o local de execução e o armazenamento persistente são desacoplados; terminar o compute não apaga tabelas persistidas.

### Delta Lake: confiabilidade transacional

- Delta mantém arquivos Parquet e um log de transações (_delta_log) que descreve as versões válidas da tabela.
- ACID: atomicidade, consistência, isolamento e durabilidade; leitores usam snapshots consistentes.
- Operações UPDATE, DELETE e MERGE permitem alterações de registros com commits versionados.
- Schema enforcement valida compatibilidade das gravações; evolução controlada permite mudanças autorizadas de estrutura.
- Batch e Structured Streaming podem trabalhar com as mesmas tabelas Delta, conforme o modo da operação.

### Histórico, time travel e recuperação

- DESCRIBE HISTORY tabela: mostra operações, versões, horários e métricas disponíveis de cada alteração.
- SELECT * FROM tabela VERSION AS OF 2: consulta histórica sem modificar a versão atual.
- RESTORE TABLE tabela TO VERSION AS OF 2: produz uma nova versão baseada no estado anterior.
- VACUUM remove arquivos não referenciados após a retenção configurada; versões que dependam desses arquivos podem ficar inacessíveis.
- Time travel não é backup de longo prazo: retenção do log e dos arquivos precisa atender ao objetivo de recuperação.

### Unity Catalog: segurança e descoberta

- Governança unificada de tabelas, views, volumes, funções, modelos e outros ativos.
- Catalog Explorer permite localizar ativos, visualizar metadados, privilégios e linhagem quando disponível.
- Managed table: a plataforma gerencia metadados e ciclo de vida dos arquivos; external table referencia armazenamento com ciclo de vida externo.
- Volumes são adequados para arquivos não tabulares e de apoio, por exemplo CSV bruto, imagens ou configurações.
- Uma tabela registrada não é pública: o principal também precisa dos privilégios exigidos para seu acesso.

### Escolha do compute para notebooks e jobs

- Notebook interativo: serverless quando compatível; classic all-purpose quando há requisitos específicos não suportados.
- Job batch automatizado: serverless jobs compute quando disponível ou classic jobs compute para configuração personalizada.
- Lakeflow Spark Declarative Pipelines: compute de pipelines serverless ou classic, conforme compatibilidade e controle necessários.
- Classic jobs compute tem ciclo de vida associado à execução; evite deixar compute interativo ocioso somente para agendar ETL.
- Verifique requisitos de bibliotecas, Runtime, conectividade privada, acesso e limites antes de decidir.

### SQL warehouses: concorrência e análise

- SQL warehouses são recursos dedicados a consultas SQL, dashboards e BI, desacoplados do armazenamento.
- Serverless SQL warehouse: infraestrutura gerenciada, início rápido e escalonamento conforme demanda quando disponível.
- Pro SQL warehouse atende cenários em que serverless não está disponível ou não satisfaz requisitos específicos de rede.
- Warehouse classic é opção básica quando as demais não atendem ao ambiente; compare recursos suportados.
- Dimensionar tamanho para desempenho de consultas e escala de clusters para concorrência; medir latência antes/depois.

### Performance e controle de custos

- Autoscaling adapta capacidade à demanda; auto-termination/auto-stop reduz consumo em ociosidade nos recursos que oferecem esses controles.
- Photon é motor vetorizado nativo que acelera operações SQL e DataFrame suportadas sem reescrever a maior parte dos códigos.
- DBUs medem consumo Databricks; classic também envolve custos dos recursos cloud subjacentes, além de armazenamento e rede quando aplicável.
- Serverless simplifica infraestrutura, mas não garante menor custo em todo cenário. Compare custo e tempo para a mesma carga.
- system.billing.usage, quando autorizado, permite analisar consumo por SKU, recurso e tags; use políticas e orçamentos para acompanhamento.

### Laboratório 01 — tabela Delta e histórico

- No Databricks Free Edition, crie um notebook SQL e use um catálogo/schema em que você tenha CREATE TABLE e MODIFY.
- CREATE TABLE IF NOT EXISTS demo_platform_orders (id INT, amount DECIMAL(10,2)) USING DELTA; INSERT INTO demo_platform_orders VALUES (1, 100.00);
- Execute DESCRIBE HISTORY demo_platform_orders; anote a versão do INSERT. Depois: UPDATE demo_platform_orders SET amount = 120.00 WHERE id = 1;
- Consulte a versão anotada com SELECT * FROM demo_platform_orders VERSION AS OF <versão>; compare o amount antigo com o atual.
- Registre no seu repositório os resultados, um diagrama account/workspace/metastore e a escolha de compute para notebook, job e BI.

### Checklist de revisão — antes das questões

- Explique o papel de armazenamento, processamento, Delta Lake e Unity Catalog em menos de dois minutos.
- Diferencie account, workspace, metastore, catalog, schema e tabela sem confundir governança e execução.
- Justifique compute interativo, job compute, serverless e SQL warehouse a partir de restrições reais.
- Leia o histórico de uma tabela e diferencie consulta histórica, restauração e remoção de arquivos obsoletos.
- Não memorize preços fixos: entenda como uso, duração, SKU e infraestrutura podem influenciar o custo.

## Referências oficiais

- <https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf>
- <https://docs.databricks.com/aws/en/lakehouse>
- <https://learn.microsoft.com/en-us/azure/databricks/getting-started/overview>
- <https://learn.microsoft.com/en-us/azure/databricks/delta/delta-batch>
- <https://learn.microsoft.com/en-us/azure/databricks/delta/tutorial>
- <https://docs.databricks.com/aws/en/tables/history>
- <https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog>
- <https://learn.microsoft.com/azure/databricks/compute/choose-compute>
- <https://docs.databricks.com/aws/en/compute/sql-warehouse/warehouse-types>
- <https://learn.microsoft.com/azure/databricks/compute/photon>
- <https://learn.microsoft.com/en-us/azure/Databricks/admin/usage/system-tables>
- <https://learn.microsoft.com/azure/databricks/compute/>

## Conclua o módulo

- [ ] Expliquei o tema sem consulta.
- [ ] Executei os laboratórios aplicáveis e publiquei minhas evidências.
- [ ] Resolvi as 30 questões e registrei meus erros.
- [ ] Refiz os pontos fracos.
