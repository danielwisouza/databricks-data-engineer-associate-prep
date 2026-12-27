# Como usar o tutor híbrido

## Instalação em repo existente

Extraia o ZIP de atualização em uma pasta temporária. Copie o conteúdo para a raiz de `databricks-data-engineer-associate-prep`, mantendo também as pastas ocultas `.agents` e `.claude`. Não substitua os sete módulos, os slides, quizzes, datasets ou arquivos existentes do seu cronograma. Se já existir AGENTS.md ou CLAUDE.md seu, integre as instruções em vez de apagar.

Confira `git status`, revise e faça commit quando quiser:
```bash
git add AGENTS.md CLAUDE.md .agents/skills/databricks-associate-tutor .claude/skills/databricks-associate-tutor docs/tutor
git commit -m "Add cross-platform Associate study tutor"
git push
```

## Codex local (IDE / CLI)
Abra a raiz do repo no VS Code ou no Codex. Use a skill `$databricks-associate-tutor` ou selecione-a em /skills. Se não aparecer, reinicie a sessão e confirme a pasta. Exemplo: "Inicie uma sessão de estudo do módulo 02. Uma questão por vez." O AGENTS.md contém as regras do projeto; o agente consulta arquivos conforme necessário. [Docs oficiais de skills](https://learn.chatgpt.com/docs/build-skills) e [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

## Codex Cloud
Conecte o repositório GitHub ao ambiente Codex Cloud pela interface, escolha o branch atualizado e inicie uma tarefa com o mesmo prompt. Se a skill não for selecionada automaticamente, peça explicitamente que leia AGENTS.md, docs/tutor/workflow.md e o módulo escolhido. Revise as alterações antes de aplicar/mesclar; a cópia cloud não sincroniza automaticamente edições locais não enviadas.

## Claude Code
Abra o mesmo repo. Use `/databricks-associate-tutor` ou peça uma sessão no módulo atual. CLAUDE.md referencia AGENTS.md; ambas as skills usam o mesmo fluxo. [Docs de skills do Claude Code](https://code.claude.com/docs/en/skills).

## ChatGPT (web/desktop/mobile)
Crie um Projeto pessoal da certificação. Use `Tutor_Associate_ChatGPT.md` como instruções/arquivo do projeto, e adicione o PDF consolidado ou o PDF do módulo, o guia oficial atual (baixado a partir do link) e o diário atualizado. A cada simulado, envie apenas o quiz sem gabarito; envie o gabarito separado depois de responder ou autorize a leitura no momento da correção. Se houver integração GitHub com acesso ao repo, peça leitura dos arquivos em vez de duplicar. Se não houver escrita no Git, copie as atualizações que o tutor retornar. Não há necessidade de chave API para esse fluxo via ChatGPT/Codex. Chamadas diretas pela OpenAI API são uma integração separada, podem gerar custos e não foram configuradas.

## Databricks Free Edition / lab
Use sua própria conta de laboratório. O tutor dá o notebook/SQL, você executa e fornece a evidência. Se um recurso não estiver disponível na edição, estude o comportamento via docs sem fingir que foi executado. Conexão automática via Databricks CLI depende de autenticação/autorização e é opcional. Não use ambiente de trabalho.

## Exemplos de comandos em linguagem natural
- "Retome de onde parei. Hoje tenho 30 minutos."
- "Módulo 02, explique COPY INTO vs Auto Loader; depois lab com dados do kit."
- "Simulado parcial de transformação em inglês, uma questão por vez, sem gabarito."
- "Corrija minhas respostas, identifique os objetivos que preciso refazer e registre a sessão."
- "Revise meu notebook Silver; rode apenas testes locais. Não faça deploy."
