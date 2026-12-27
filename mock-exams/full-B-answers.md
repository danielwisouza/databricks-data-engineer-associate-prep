# Simulado FULL B — Gabarito

**01. D** — groupBy por loja e agg com sum calcula uma soma de cada grupo.

Origem: módulo 03, questão 21.

**02. D** — A leitura via Spark/standard connector permite controlar a lógica e as opções de consumo da fonte.

Origem: módulo 02, questão 20.

**03. D** — SELECT no schema permite leitura por herança sem permitir alteração de dados.

Origem: módulo 07, questão 12.

**04. B** — explode_outer fornece linha nula para coleções vazias/nulas, além das linhas por elemento.

Origem: módulo 03, questão 06.

**05. B** — shuffle.partitions afeta a distribuição do shuffle SQL; reavalie execução, tamanho de tarefas e spill.

Origem: módulo 03, questão 29.

**06. B** — Auto Loader foi projetado para descoberta escalável de arquivos e ingestão incremental com estado de progresso.

Origem: módulo 02, questão 06.

**07. B** — A task de dashboard atualiza o dashboard e a dependência assegura dados Gold prontos.

Origem: módulo 04, questão 21.

**08. C** — CDC registra e aplica alterações da origem, inclusive updates e deletes, sem exigir a releitura completa diária.

Origem: módulo 02, questão 22.

**09. B** — Um fato com mais de uma correspondência na dimensão gera várias linhas; valide cardinalidade e chave.

Origem: módulo 03, questão 12.

**10. D** — A dependência no DAG estabelece a ordem real; horários e nomes não expressam pré-requisito.

Origem: módulo 04, questão 01.

**11. A** — PATTERN permite selecionar nomes correspondentes a uma expressão; FILES especifica uma lista explícita.

Origem: módulo 02, questão 16.

**12. A** — USE CONNECTION é o privilégio específico para utilizar uma connection existente; outros direitos sobre destino também podem ser necessários.

Origem: módulo 02, questão 21.

**13. B** — AvailableNow processa os dados disponíveis em micro-lotes e encerra. O checkpoint preservado permite retomar no próximo job.

Origem: módulo 02, questão 02.

**14. C** — O ciclo dos arquivos external não é gerenciado por Unity Catalog.

Origem: módulo 07, questão 04.

**15. B** — A evidência aponta para concentração de dados por task de executor.

Origem: módulo 06, questão 17.

**16. B** — Liquid clustering é estratégia de layout; não combina indiscriminadamente com particionamento ou ZORDER.

Origem: módulo 06, questão 24.

**17. D** — VALIDATE testa o conteúdo sem persistir a carga; as demais alternativas não realizam essa validação.

Origem: módulo 02, questão 15.

**18. B** — Na arquitetura de CDC padrão, o gateway captura snapshots/mudanças e o pipeline de ingestão aplica o staging ao destino.

Origem: módulo 02, questão 23.

**19. B** — No modo rescue, novas colunas não ampliam automaticamente o schema, mas seus dados são preservados na coluna resgatada.

Origem: módulo 02, questão 10.

**20. A** — Row filter restringe as linhas retornadas segundo condição; masking não remove linhas.

Origem: módulo 07, questão 21.

**21. B** — (10×100 + 90×200)/100 = 190. Média simples das duas médias não considera o volume.

Origem: módulo 03, questão 23.

**22. B** — A deduplicação determinística garante uma entrada aplicável por chave da origem.

Origem: módulo 03, questão 19.

**23. A** — Overrides em targets permitem mudar configuração sem duplicar código.

Origem: módulo 05, questão 10.

**24. D** — Testes de lógica e validação declarativa reduzem riscos antes de publicar.

Origem: módulo 05, questão 27.

**25. C** — REVOKE não elimina outras fontes de privilégios.

Origem: módulo 07, questão 13.

**26. C** — Branch de desenvolvimento e PR permitem revisão e integração sem alterar diretamente a branch protegida.

Origem: módulo 05, questão 02.

**27. B** — O estado pode refletir limite de concorrência, antes de executar processamento.

Origem: módulo 06, questão 08.

**28. C** — Bronze preserva os dados próximos ao formato original e permite replay. Silver faz curadoria; Gold atende consumo.

Origem: módulo 03, questão 01.

**29. C** — If/else avalia uma expressão baseada no dado computado, mesmo quando a task teve sucesso.

Origem: módulo 04, questão 06.

**30. C** — DROP ROW remove apenas registros que violam a regra; o comportamento padrão mantém e registra; FAIL interrompe a atualização afetada.

Origem: módulo 03, questão 27.

**31. C** — O gatilho de atualização de tabela reage ao evento de dados, quando elegível.

Origem: módulo 04, questão 15.

**32. B** — Liquid clustering organiza arquivos para ajudar data skipping e adaptar chaves às consultas.

Origem: módulo 06, questão 23.

**33. C** — O armazenamento persistente está separado dos recursos de execução. O encerramento do compute não elimina a tabela.

Origem: módulo 01, questão 02.

**34. C** — Task values e parâmetros são adequados para metadados pequenos, não datasets volumosos.

Origem: módulo 04, questão 23.

**35. D** — O estado de falha das dependências, não um valor de negócio, define o disparo.

Origem: módulo 04, questão 05.

**36. B** — A notação de caminho acessa campos de struct diretamente; não precisa explodir.

Origem: módulo 03, questão 07.

**37. C** — Run Job invoca outro workflow configurado no workspace.

Origem: módulo 04, questão 26.

**38. D** — O transaction log representa o estado versionado da tabela e identifica quais arquivos compõem cada snapshot válido.

Origem: módulo 01, questão 09.

**39. A** — A política DENY prevalece sobre grant do mesmo privilégio, segundo a documentação.

Origem: módulo 07, questão 20.

**40. C** — USE CATALOG é pré-requisito de interação com objetos do catálogo.

Origem: módulo 07, questão 11.

**41. A** — O deployment mode development aplica defaults voltados à iteração; não substitui isolamento e permissões.

Origem: módulo 05, questão 20.

**42. C** — Broadcast distribui a pequena dimensão aos executors e permite o join local.

Origem: módulo 03, questão 13.

**43. A** — A configuração de target permite apontar cada ambiente ao workspace correto.

Origem: módulo 05, questão 19.

**44. D** — A validação deve usar identidades representativas e confirmar tanto os privilégios base quanto os filtros finos.

Origem: módulo 07, questão 30.

**45. A** — O compute plane fornece a infraestrutura de execução; control plane gerencia serviços, ações e coordenação.

Origem: módulo 01, questão 03.

