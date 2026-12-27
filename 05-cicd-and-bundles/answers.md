# 05 — Gabarito comentado

Consulte somente depois de responder.

**01. C** — Git folders integram arquivos e notebooks do workspace ao repositório Git remoto.

**02. C** — Branch de desenvolvimento e PR permitem revisão e integração sem alterar diretamente a branch protegida.

**03. A** — Pull traz as mudanças do remoto para a branch local.

**04. D** — O hash do commit referencia a revisão exata do código.

**05. B** — Bundles definem código e recursos em configuração declarativa para promoção reproduzível.

**06. C** — databricks.yml é a configuração raiz reconhecida pelo Databricks CLI.

**07. D** — A chave include permite incluir definições de recursos ou outros elementos de configuração.

**08. A** — resources.jobs contém definições de jobs, referenciadas por chave lógica.

**09. B** — A substitution do recurso é resolvida para o ID associado ao deploy na target.

**10. C** — Overrides em targets permitem mudar configuração sem duplicar código.

**11. D** — ${var.<nome>} é a referência para variáveis declaradas no bundle.

**12. A** — O prefixo BUNDLE_VAR_ é reconhecido pelo CLI para custom variables.

**13. B** — Valores do bundle materializam-se na configuração implantada; parâmetros do job são entradas específicas de uma execução.

**14. C** — validate verifica a configuração e o contexto de implantação; não publica os recursos.

**15. D** — deploy envia arquivos e configura recursos no workspace associado à target.

**16. A** — bundle run inicia o recurso já implantado pela chave definida na configuração.

**17. B** — bundle summary apresenta metadados e recursos associados à implantação.

**18. C** — bundle init cria os arquivos iniciais do projeto com base em um template.

**19. D** — A configuração de target permite apontar cada ambiente ao workspace correto.

**20. A** — O deployment mode development aplica defaults voltados à iteração; não substitui isolamento e permissões.

**21. B** — run_as configura a identidade de execução de workflows suportados, separando deploy e execução.

**22. C** — Credenciais não devem estar em código; secret manager/secret scope restringe acesso e evita versionamento.

**23. D** — Identidade de máquina e credenciais protegidas viabilizam autenticação automatizada com rastreabilidade.

**24. A** — O binding associa a definição lógica do bundle ao recurso existente; sem vínculo, um deploy pode criar outro job.

**25. B** — O repositório deve representar a configuração aprovada; redeploy reforça consistência.

**26. C** — destroy é destrutivo: remove os recursos/artefatos associados ao bundle, conforme confirmação e configuração.

**27. D** — Testes de lógica e validação declarativa reduzem riscos antes de publicar.

**28. A** — Mesmo código/commit, com variáveis e overrides próprios, torna promoção reprodutível.

**29. B** — As permissões de execução do workflow não concedem automaticamente privilégios de catálogo/schema/tabela.

**30. C** — Git versiona código; deploy aplica a configuração versionada ao ambiente.

