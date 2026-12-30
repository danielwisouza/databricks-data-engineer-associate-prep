# Databricks Data Engineer Associate

**[Daniel Willians](https://danielwisouza.com) · 7 módulos · 4 semanas · [Trilha Professional](https://github.com/danielwisouza/databricks-data-engineer-professional-prep)**

Aprenda a transformar arquivos de vendas em uma tabela de indicadores. A cada etapa, você vai conferir se os dados chegaram completos, se as transformações preservaram os totais e quem pode consultar o resultado. Conhecimentos básicos de SQL ajudam a começar.

[Comece pelo módulo 01](01-platform-fundamentals/README.md) · [Projeto prático](project/README.md) · [Simulados](mock-exams/README.md)

## Primeira aula da série no YouTube (planejada)

**Onde ficam os dados quando o compute é desligado?**

1. Desenhe o caminho de um arquivo de vendas até uma tabela Delta persistente e, depois, até um relatório.
2. Marque onde os arquivos ficam armazenados, qual recurso executa a consulta e onde são controladas as permissões de acesso.
3. Explique como outro analista autorizado poderia consultar a mesma tabela usando outro compute.

**Confira seu desenho** — Os arquivos da tabela persistem no armazenamento em nuvem. O compute executa a consulta. Em um ambiente com Unity Catalog, o catálogo organiza os objetos e permite administrar o acesso. Desligar o compute não apaga a tabela persistente.

A série em português começa por esta trilha. Enquanto o vídeo está em preparação, use o [material da aula](01-platform-fundamentals/README.md) e tente responder ao [quiz](01-platform-fundamentals/quiz.md) antes de abrir o gabarito.

## Plano de estudo sugerido

| Semana | Módulos | O que demonstrar |
|---|---|---|
| 1 | 01 e 02 | Desenhar a arquitetura e testar o que acontece ao ingerir o mesmo arquivo duas vezes. |
| 2 | 03 | Criar as camadas Bronze, Silver e Gold e reconciliar o total de vendas. |
| 3 | 04 a 06 | Orquestrar as tarefas, configurar o ambiente de desenvolvimento e diagnosticar uma falha. |
| 4 | 07 e revisão | Testar permissões, concluir o projeto e revisar os erros dos simulados. |

Use um ambiente de laboratório com dados fictícios. Registre no [diário de erros](docs/error-log.md) a hipótese, o teste e o resultado observado. Guarde suas anotações em uma cópia própria e mantenha credenciais e dados de clientes fora do Git.

## Módulos e pesos de referência

| Domínio | Full | Renewal | Entrega prática |
|---|---:|---:|---|
| [01 Platform fundamentals](01-platform-fundamentals/) | 6% | Base de apoio | Mapa de arquitetura e decisão de compute |
| [02 Data ingestion](02-data-ingestion/) | 21% | 32% | COPY INTO, Auto Loader, estratégias e validação de carga |
| [03 Transformation and modeling](03-transformation-modeling/) | 22% | 24% | Bronze → Silver → Gold, PySpark/SQL e qualidade |
| [04 Lakeflow Jobs](04-lakeflow-jobs/) | 16% | 12% | DAG, dependências, retries, condição e disparo |
| [05 CI/CD and bundles](05-cicd-and-bundles/) | 10% | 12% | Git, databricks.yml, targets dev/test/prod |
| [06 Monitoring and optimization](06-monitoring-optimization/) | 10% | 12% | Baseline, Spark UI e diagnóstico |
| [07 Governance and security](07-governance-security/) | 15% | 8% | UC, permissões, máscaras, filtros e ABAC |

Os pesos correspondem a modalidades diferentes. A prova de renovação não tem domínio independente de fundamentos. O material cobre a prova completa, com foco ajustável à renovação. Não confunda o exame Professional com Associate.

## Preparação para a certificação

Confira a versão vigente do guia oficial antes de agendar a prova. Os dados abaixo refletem o material de referência do repositório.

| Característica | Exame completo | Renewal Exam |
|---|---:|---:|
| Questões pontuadas | 45 | 25 |
| Questões adicionais não pontuadas | Até 10 | Nenhuma informada no quadro do guia |
| Duração | 90 min | 60 min |
| Formato | Múltipla escolha, supervisionada | Múltipla escolha, online supervisionada |
| Idiomas | Inglês, português BR, japonês, coreano | Mesmos idiomas |
| Valor de referência | US$ 200 + tributos aplicáveis | US$ 200 + tributos aplicáveis |
| Elegibilidade | Sem pré-requisito | Credencial DEA existente, expirada ou faltando até dois meses para expirar |
| Validade após aprovação | 2 anos | 2 anos |

O voucher deve ser expressamente válido para a modalidade escolhida. Confirme o nome exato da prova, data limite e condições antes de agendar. A Databricks não publica o corte oficial de aprovação; use os simulados para identificar lacunas.

- [Certificação Associate](https://www.databricks.com/learn/certification/data-engineer-associate)
- [Guia completo — agosto/2026](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf)
- [Renewal Exam](https://www.databricks.com/learn/certification/data-engineering-associate-renewal)
- [Guia de renovação — agosto/2026](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Renewal-Exam-Guide-August-2026.pdf)
- [Databricks Academy](https://www.databricks.com/learn/training)
- [Databricks Free Edition](https://www.databricks.com/learn/free-edition)
- [Documentação técnica Azure Databricks](https://learn.microsoft.com/azure/databricks/)

## Material complementar

O [cronograma original do autor](docs/study-plan.md) inclui datas pessoais e sugestões de sessões. Para começar em qualquer data, siga as semanas acima.

Material educacional independente, sem afiliação à Databricks. As questões são autorais. O desempenho nos exercícios não garante aprovação.
