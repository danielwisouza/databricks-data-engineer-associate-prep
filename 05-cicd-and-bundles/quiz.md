# 05 — Questões de treino

30 questões originais, uma alternativa correta por questão. Não são perguntas reais da certificação.

### 01. Uma equipe desenvolve simultaneamente notebooks em Databricks e quer versionar alterações no GitHub. Qual recurso nativo usar?

- **A)** Unity Catalog volumes
- **B)** Lakeflow Connect
- **C)** Git folders
- **D)** SQL warehouse

### 02. Um desenvolvedor precisa alterar um notebook sem editar a branch main protegida. Qual fluxo?

- **A)** Fazer push direto na main com force
- **B)** Editar cópia manual sem versionamento
- **C)** Criar branch, editar, commit/push e abrir PR
- **D)** Executar bundle destroy na main

### 03. Uma colega publicou commits mais recentes na branch remota. Qual operação sincroniza a cópia de trabalho?

- **A)** Pull
- **B)** Run now
- **C)** Bundle run
- **D)** GRANT SELECT

### 04. Qual evidência Git identifica precisamente o código implantado por uma execução de CI/CD?

- **A)** Nome do cluster
- **B)** Hora aproximada do run
- **C)** Número de workers
- **D)** Commit SHA

### 05. A equipe quer implantar jobs, pipelines e notebooks como um conjunto versionado em dev/test/prod. Qual abordagem?

- **A)** Exportar arquivos manualmente de cada workspace
- **B)** Declarative Automation Bundles
- **C)** Criar SQL warehouse por usuário
- **D)** Somente Git pull no workspace

### 06. Qual arquivo é a raiz de configuração de um bundle Databricks?

- **A)** requirements.txt
- **B)** README.md
- **C)** databricks.yml
- **D)** config.ini

### 07. Como decompor um bundle em vários arquivos YAML mantendo configuração raiz única?

- **A)** Colocar arquivos separados no Git sem referenciá-los
- **B)** Usar CREATE TABLE por arquivo
- **C)** Renomear todos para databricks.yml na mesma pasta
- **D)** Usar include no databricks.yml, por exemplo resources/*.yml

### 08. Qual mapa define o job e as tasks implantadas pelo bundle?

- **A)** resources.jobs
- **B)** targets.defaultschema
- **C)** workspace.users
- **D)** artifacts.notebooks

### 09. Um job empacotado deve disparar um pipeline definido no mesmo bundle. Como obter o ID após implantação?

- **A)** Hardcode do ID de desenvolvimento em todas as targets
- **B)** ${resources.pipelines.ingest.id}
- **C)** {{input.pipeline_id}} sempre
- **D)** ${job.run_id}

### 10. É preciso que o mesmo código grave em catalog_dev ou catalog_prod dependendo da implantação. Qual solução?

- **A)** Duplicar o notebook por ambiente
- **B)** Usar valores fixos e corrigir depois na UI
- **C)** Variável de bundle com overrides por target
- **D)** Gravar tudo em main.default

### 11. Como referenciar uma variável do bundle chamada catalog em um YAML?

- **A)** {{tasks.catalog.values.catalog}}
- **B)** $catalog
- **C)** {{job.parameters.catalog}}
- **D)** ${var.catalog}

### 12. Como fornecer o valor de uma variável bundle catalog sem modificar YAML, por variável de ambiente?

- **A)** BUNDLE_VAR_catalog
- **B)** SPARK_CATALOG
- **C)** CATALOG_VAR_BUNDLE
- **D)** DATABRICKS_JOB_ID

### 13. Um job implantado usa var.catalog resolvida para dev. O usuário tenta passar nova var.catalog a cada bundle run. O que deve entender?

- **A)** Var do bundle é recalculada como parâmetro de toda run
- **B)** Variável de bundle é de implantação; parâmetro de execução precisa ser configurado no job
- **C)** O job sempre grava no catalog prod
- **D)** Bundle run altera automaticamente o código no Git

### 14. É necessário validar schema/configuração em test sem criar recursos. Qual comando?

- **A)** databricks bundle run -t test etl
- **B)** databricks bundle deploy -t test
- **C)** databricks bundle validate -t test
- **D)** databricks bundle destroy -t test

### 15. Após validate em dev, qual comando publica o conjunto de recursos no workspace?

- **A)** databricks bundle run -t dev etl
- **B)** git push origin main
- **C)** databricks bundle summary -t dev
- **D)** databricks bundle deploy -t dev

### 16. O job com chave lógica sales_etl já está implantado em dev. Como executá-lo via CLI?

- **A)** databricks bundle run -t dev sales_etl
- **B)** databricks bundle init sales_etl
- **C)** databricks bundle validate -t dev sales_etl
- **D)** git pull sales_etl

### 17. Qual comando recupera detalhes resumidos dos recursos implantados na target?

- **A)** databricks bundle destroy -t dev
- **B)** databricks bundle summary -t dev
- **C)** databricks bundle init -t dev
- **D)** databricks bundle run -t dev --help

### 18. Para criar um projeto de estudo a partir de template do CLI, qual comando usar?

- **A)** databricks bundle validate
- **B)** databricks bundle summary
- **C)** databricks bundle init
- **D)** databricks jobs delete

### 19. Um projeto tem workspaces separados para dev e prod. Onde declarar o host por ambiente?

- **A)** Na seção de notebook widgets
- **B)** No README
- **C)** No nome da task
- **D)** targets.<ambiente>.workspace.host

### 20. O time quer defaults voltados à iteração em ambiente isolado de desenvolvimento. Qual campo?

- **A)** mode: development na target
- **B)** run_as: development sem identidade
- **C)** mode: testing em toda task
- **D)** schedule: production

### 21. A equipe precisa executar workflows de produção com uma identidade de serviço estável, separada de quem implanta. Qual mecanismo?

- **A)** Credencial pessoal no notebook
- **B)** run_as com service principal na target
- **C)** Git branch com nome service principal
- **D)** Aumentar concorrência

### 22. Onde guardar a senha de uma fonte externa usada pelo notebook implantado?

- **A)** Em texto no databricks.yml
- **B)** Em variável hardcoded no notebook
- **C)** Em secret manager/secret scope autorizado, referenciado no runtime
- **D)** No histórico de commits criptografada com Base64

### 23. A pipeline CI/CD precisa autenticar o Databricks CLI sem senha humana compartilhada. Qual opção recomendada, onde suportada?

- **A)** Reutilizar a senha do usuário no YAML
- **B)** Colar credencial Git em dbutils
- **C)** Deixar token visível no log
- **D)** OAuth machine-to-machine/service principal com segredo protegido

### 24. Um job de produção já existe e a equipe quer passar a gerenciá-lo via bundle sem criar duplicata. Qual procedimento?

- **A)** Gerar configuração e fazer deployment bind para o ID existente
- **B)** Executar bundle deploy sem associação
- **C)** Duplicar manualmente o job
- **D)** Mudar o nome do workspace

### 25. Uma alteração no recurso gerenciado foi feita manualmente em produção. Para manter fonte de verdade e consistência, qual caminho preferível?

- **A)** Fazer apenas o mesmo ajuste manual em dev
- **B)** Trazer configuração necessária ao código, revisar, validar e redeploy via bundle
- **C)** Apagar a branch main
- **D)** Ignorar porque Git sincroniza toda alteração da UI automaticamente

### 26. Qual ação pode remover recursos gerenciados e não deve ser usada como atualização de rotina?

- **A)** bundle validate
- **B)** bundle summary
- **C)** bundle destroy
- **D)** git diff

### 27. O PR contém mudança no notebook e no recurso YAML. Qual estágio de CI permite detectar schema incorreto e regressão?

- **A)** Executar somente merge sem revisão
- **B)** Implantar primeiro em prod
- **C)** Rodar somente git status
- **D)** Testes automatizados e bundle validate antes da promoção

### 28. Um pipeline promove exatamente a mesma lógica para test e prod. Qual abordagem melhora reprodutibilidade?

- **A)** Manter commit/aplicação únicos e alterar apenas configurações de target
- **B)** Copiar notebook manualmente e modificar o código
- **C)** Exportar um arquivo novo a cada ambiente
- **D)** Usar a branch pessoal como produção

### 29. A identidade do job tem permissão de execução, mas falha ao gravar em catalog_prod. Qual aspecto revisar?

- **A)** Apenas a target default
- **B)** Privilégios de dados da identidade run_as no Unity Catalog
- **C)** Apenas o commit SHA
- **D)** Apenas o nome do bundle

### 30. Qual distinção é correta entre Git push e bundle deploy?

- **A)** São comandos equivalentes
- **B)** Git push publica recurso Databricks e bundle deploy só guarda commit
- **C)** Git push publica revisão no repositório; bundle deploy configura recursos no workspace de destino
- **D)** Ambos executam jobs de produção sempre

