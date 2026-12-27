# 05 — CI/CD: Git folders e Declarative Automation Bundles

**Prova completa:** 10% | **Renovação:** 12%

- [Apresentação PowerPoint](05-cicd-and-bundles.pptx)
- [30 questões de revisão](quiz.md)
- [Gabarito comentado](answers.md)
- [Pasta de laboratórios](notebooks/)

## Objetivos e conteúdo

### CI/CD: finalidade e fluxo de promoção

- Continuous Integration (CI): integrar mudanças pequenas, testar e validar automaticamente cada alteração.
- Continuous Delivery/Deployment (CD): empacotar e promover o mesmo código aprovado entre ambientes.
- Fluxo de referência: branch → commit/push → pull request → checks → merge → deploy → teste de integração.
- Auditoria: associe versão do Git, execução da pipeline, usuário e target; evite editar produção manualmente.

### Databricks Git folders: desenvolvimento colaborativo

- Git folders, anteriormente Databricks Repos, sincronizam notebooks e arquivos com repositórios remotos.
- Crie ou clone pelo URL do GitHub/Azure DevOps; utilize credenciais autorizadas.
- Crie feature branch; altere notebooks e arquivos; revise diff, faça Commit & Push.
- O pull atualiza o branch local com mudanças remotas; faça commit ou proteja mudanças locais antes de trocar de branch.
- Abra PR no provedor Git, revise e execute checks antes de merge na branch protegida.

### Separação de código e configuração

- Mantenha código e definição dos recursos no mesmo repositório para promoção reproduzível.
- Exemplo: src/ para notebooks e Python, tests/ para validações, resources/ para jobs e pipelines YAML.
- databricks.yml é a raiz da configuração do bundle: nome, include, targets, variáveis.
- Ignorar .databricks/, arquivos de autenticação e credenciais no Git; nunca versionar segredos.
- Uma alteração na lógica deve ter teste associado e revisão de código.

### Declarative Automation Bundles (DAB)

- Nome atual de Databricks Asset Bundles: configurações declarativas de jobs, pipelines e código associado.
- Defina recursos como código (Infrastructure as Code no contexto de ativos Databricks).
- O CLI valida configurações, cria ou atualiza recursos remotos e executa workloads implantados.
- Bundle não é sinônimo de notebook nem wheel: coordena definições, configurações e arquivos do projeto.
- Recomendado para promoção de recursos Databricks completos, não apenas sincronização de notebooks.

### Organização de YAML e recursos

- bundle.name identifica logicamente o projeto; use nome estável.
- include: [resources/*.yml] separa definição de recursos em arquivos menores.
- resources.jobs.<chave> define o job com tasks, compute e parâmetros.
- resources.pipelines.<chave> define o pipeline com bibliotecas e configuração.
- Referencie IDs de recursos implantados pelo bundle com ${resources.pipelines.<chave>.id}.

### Targets: dev, test e prod

- targets.<nome> configura workspace, overrides de variáveis, recursos, permissões e modo.
- Variables e substitutions permitem preservar o mesmo código em todos os ambientes.
- Use workspace.host distinto quando cada ambiente tem workspace próprio.
- mode: development adapta o deploy a testes; mode: production aplica padrões de produção.
- Defina explicitamente a target com -t dev, -t test ou -t prod para reduzir erros.

### Variáveis do bundle e parâmetros de execução

- Declare variables.catalog com description e default, se apropriado; use ${var.catalog} na configuração.
- Em targets.prod.variables.catalog defina o catálogo de produção sem copiar código.
- Pode fornecer BUNDLE_VAR_catalog como env var ou --var catalog=valor no CLI; evite segredos no YAML.
- Variáveis do bundle resolvem na implantação; job parameters podem mudar a cada execução.
- Para mudar catálogo configurado na implantação, valide e faça novo deploy; passar parâmetro na run só funciona se modelado como tal.

### Databricks CLI: do template à execução

- databricks bundle init: inicia projeto a partir de template; também pode montar a estrutura manualmente.
- databricks bundle validate -t dev: verifica o esquema e configuração para a target.
- databricks bundle deploy -t dev: publica código e cria/atualiza recursos descritos no workspace.
- databricks bundle run -t dev etl_job: executa o recurso já implantado, identificado pela chave.
- databricks bundle summary -t dev: inspeciona recursos; destroy remove recursos implantados (ação destrutiva).

### Deploy seguro, credenciais e identidade

- Use autenticação unificada OAuth; workflows CI/CD podem empregar service principals e segredos do executor.
- run_as configura a identidade de execução separada da identidade de deploy quando suportado.
- Garanta menor privilégio e concessões de acesso a dados no Unity Catalog para identidade de execução.
- Não confunda credencial de Git com autenticação do CLI nem privilégio de dados.
- Use secret scope/secret manager para credenciais em tempo de execução; não grave senha em Git ou parâmetros expostos.

### Atualização de recursos e rastreabilidade

- Mantenha bundle.name, target e caminho de implantação estáveis; o deploy gerencia recursos associados ao estado.
- Para adoção de job existente, bundle generate auxilia a gerar configuração; deployment bind associa ao ID existente.
- Sem vínculo, um deploy de nova definição pode criar recurso duplicado.
- Edite código/configuração na branch, revalide, execute testes e redeploy para manter fonte de verdade.
- Não use destroy como rotina de atualização: pode apagar recursos e arquivos associados.

### Laboratório: promoção controlada

- Crie um Git folder de um repo de estudos; feature branch e notebook que grava uma tabela parametrizada.
- Adicione databricks.yml e resources/job.yml com job de notebook, variáveis catalog/schema e targets dev/test.
- No CLI autenticado, execute validate, deploy e run -t dev; confira a run e o resultado de teste.
- Faça Commit & Push e abra PR no provedor Git; valide o mesmo código para test com overrides.
- Simule prod sem publicar em ambiente real; documente diferenças, commit SHA e evidências evitando credenciais.

### Checklist para a prova

- Commit não significa deploy: descreva cada etapa da integração e promoção.
- Git folders sincronizam código; DAB descreve e publica recursos remotos associados ao código.
- Diferencie variable de implantação, substitution, parâmetro de notebook e job parameter.
- Leia o YAML e identifique qual target e override controla o catálogo/workspace.
- Conheça validate, deploy, run, summary, generate e bind: escolha o comando que resolve o problema.

## Referências oficiais

- <https://www.databricks.com/sites/default/files/2026-10/Databricks-Certified-Data-Engineer-Associate-Exam-Guide-August-2026.pdf>
- <https://docs.databricks.com/aws/en/repos/git-operations-with-repos>
- <https://docs.databricks.com/aws/en/repos/ci-cd>
- <https://docs.databricks.com/aws/en/dev-tools/bundles/>
- <https://docs.databricks.com/aws/en/dev-tools/bundles/work-tasks>
- <https://docs.databricks.com/aws/en/dev-tools/bundles/variables>
- <https://docs.databricks.com/aws/en/dev-tools/bundles/deployment-modes>
- <https://docs.databricks.com/aws/en/dev-tools/bundles/run-as>
- <https://docs.databricks.com/aws/en/dev-tools/bundles/settings>
- <https://docs.databricks.com/aws/en/dev-tools/bundles/jobs-tutorial>
- <https://docs.databricks.com/aws/en/getting-started/starter-journey/ci-cd-devops>

## Conclua o módulo

- [ ] Expliquei o tema sem consulta.
- [ ] Executei os laboratórios aplicáveis e publiquei minhas evidências.
- [ ] Resolvi as 30 questões e registrei meus erros.
- [ ] Refiz os pontos fracos.
