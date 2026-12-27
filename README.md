# Databricks Data Engineer Associate — Study & Recertification

> Um guia pessoal, independente e prático, para estudar a certificação Databricks Certified Data Engineer Associate. Use este repositório como diário de aprendizagem e portfólio de engenharia de dados.

**Exam guide:** atualizado em 06/08/2026; revisado em 27/12/2026. Confira novamente duas semanas antes da prova.

## 1. Sobre a prova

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

O voucher deve ser expressamente válido para a modalidade escolhida. Confirme o nome exato da prova, data limite e condições antes de agendar. A Databricks não publica o corte oficial de aprovação; as metas de desempenho abaixo são pessoais, não garantia.

- [Certificação Associate](https://www.databricks.com/learn/certification/data-engineer-associate)
- [Guia completo — agosto/2026](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf)
- [Renewal Exam](https://www.databricks.com/learn/certification/data-engineering-associate-renewal)
- [Guia de renovação — agosto/2026](https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Renewal-Exam-Guide-August-2026.pdf)
- [Databricks Academy](https://www.databricks.com/learn/training)
- [Databricks Free Edition](https://www.databricks.com/learn/free-edition)
- [Documentação técnica Azure Databricks](https://learn.microsoft.com/azure/databricks/)

## 2. Roadmap por domínio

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

## 3. Como usar o repositório

1. Faça um diagnóstico sem consultar o gabarito. Identifique o motivo dos erros.
2. Estude o material do módulo, primeiro explicando o conceito em voz alta; depois consulte os links oficiais.
3. Execute os desafios no Databricks Free Edition ou em um workspace de laboratório. Alguns recursos dependem de edição, cloud, região, permissões ou runtime; documente limitações em vez de supor suporte.
4. Resolva as 30 questões do módulo, registre pontuação e refaça apenas erros depois de 48 horas.
5. Faça commits pequenos com seus próprios notebooks, notas e testes; não publique dados de empregadores, secrets, tokens, URLs privadas, dumps de prova nem material de curso restrito.
6. Na última semana, faça simulados cronometrados e revisão espaçada. Refaça os pontos fracos sem decorar alternativas.

## 4. Organização (croqui)

```text
databricks-data-engineer-associate-prep/
├── README.md
├── docs/
│   ├── study-plan.md       # Datas, sessões e metas
│   ├── progress.md         # Acompanhamento por módulo
│   ├── error-log.md        # Erros, evidências e retomada
│   └── note-template.md    # Registro de estudo
├── 01-platform-fundamentals/
├── 02-data-ingestion/
├── 03-transformation-modeling/
├── 04-lakeflow-jobs/
├── 05-cicd-and-bundles/
├── 06-monitoring-optimization/
├── 07-governance-security/
│   # Cada módulo: README, PPTX, PDF, quiz, answers, notebooks/labs
├── project/               # Projeto de vendas fictícias
│   ├── README.md
│   ├── notebooks/
│   ├── tests/
│   └── resources/
├── datasets/
├── mock-exams/
└── .gitignore
```

Os sete módulos incluem o PowerPoint editável (.pptx) e o PDF correspondente (.pdf), com a mesma teoria, exercícios e gabarito comentado.

## 5. Rotina e progresso

- [Cronograma sugerido de quatro semanas](docs/study-plan.md)
- [Controle do progresso](docs/progress.md)
- [Registro de erros](docs/error-log.md)
- [Projeto prático](project/README.md)
- [Simulados cronometrados](mock-exams/README.md)

**Meta pessoal:** 85% ou mais em dois simulados mistos inéditos entre si, justificar as alternativas e concluir os laboratórios principais. Se não atingir, revise os domínios com mais peso e ajuste a data da prova.

## 6. GitHub

Crie um repositório inicialmente privado ou público somente após revisar conteúdo e direitos de publicação. Abra estas pastas no VS Code e faça os primeiros commits. Mantenha títulos de pastas em inglês; escreva notas em português ou inglês conforme sua prática.

```bash
git init
git add .
git commit -m "docs: initialize associate certification study roadmap"
git branch -M main
git remote add origin <URL-DO-SEU-REPOSITORIO>
git push -u origin main
```

Sugestões de commits: `study: complete autoloader lab`, `quiz: review transformation mistakes`, `feat: implement silver deduplication`.

## 7. Aviso

Material independente, não afiliado à Databricks. Questões de treino originais, alinhadas aos objetivos oficiais, não são questões reais nem garantia de aprovação. Marcas pertencem aos respectivos titulares. O portfólio deve demonstrar o que você efetivamente executou; não declare que um lab foi testado antes de testá-lo.
