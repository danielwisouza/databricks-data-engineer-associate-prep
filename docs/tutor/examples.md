# Exemplos-âncora — formato para o tutor Associate

Use como referência de estrutura, não como cobertura automaticamente validada. Adapte ao objetivo, edição e versão atuais. Exemplos, assim como o banco existente, são autorais.

## A. Task prática — ingestão incremental
**Objetivo:** 02.02 (FR). **Tempo:** 15–20 min. **Pré-requisitos:** Databricks de laboratório, catálogo/schema gravável e Unity Catalog Volume; validar suporte da conta antes.
**Caso:** carregar dois lotes fictícios de pedidos sem reler arquivos já ingeridos.
1. Crie uma tabela Delta de teste com tipos coerentes com `datasets/orders_batch_01.csv`.
2. Carregue o primeiro CSV em um Volume de laboratório. Rode COPY INTO usando o caminho que existe no seu workspace.
3. Execute novamente sem novos arquivos e compare a contagem. Envie `orders_batch_02.csv`, repita e compare.
4. Registre contagens, histórico e repetição. A segunda remessa possui um pedido com ID repetido: explique por que a deduplicação da chave de negócio é uma etapa distinta.

```sql
-- Exemplo de nomes fictícios. Substituir por catalog, schema e volume próprios.
CREATE TABLE IF NOT EXISTS lab.bronze.orders (
  order_id BIGINT, customer_id STRING, product_id STRING,
  event_time TIMESTAMP, quantity INT, unit_price DECIMAL(12,2)
) USING DELTA;
COPY INTO lab.bronze.orders
FROM '/Volumes/lab/bronze/landing/orders/'
FILEFORMAT = CSV
FORMAT_OPTIONS ('header' = 'true');
SELECT COUNT(*) AS total FROM lab.bronze.orders;
```

**Evidência esperada:** contagem da tabela não muda ao reler os mesmos arquivos sem force. Não afirme que a execução aconteceu até Daniel apresentar o resultado. **Doc:** https://learn.microsoft.com/azure/databricks/ingestion/cloud-object-storage/copy-into/

## B. Questão interativa — sem gabarito
Uma equipe grava novos arquivos JSON em um Volume de laboratório ao longo do dia. Precisa processar somente os arquivos novos, tolerar evolução de schema e retomar o processamento depois de falhas. Qual abordagem examinar primeiro?
- A. Usar leitura batch completa e apagar o histórico a cada execução.
- B. Ler o diretório com Auto Loader, persistindo schema e checkpoint.
- C. Criar uma view dos arquivos e ordenar pelo horário de modificação.
- D. Executar o mesmo COPY INTO com force=true todo dia.

Ao usar este exemplo em treino, não mostre a solução até a tentativa. Gere questão alternativa se Daniel já conhecer o exemplo.

## C. Diagnóstico e correção
**Objetivo:** 03.01. **Resposta:** registrar a alternativa escolhida. **Resultado:** certo/errado após checagem. **Por quê:** explique a decisão, por que a alternativa marcada falha e uma forma de comprovar. **Reteste:** uma questão diferente sobre o mesmo objetivo após 48 horas. Não marque uma lacuna como concluída sem evidência.

## D. Registro de sessão
```markdown
# Sessão YYYY-MM-DD — módulo 02
- Modalidade / idioma:
- Objetivos:
- Atividade e tempo:
- Evidência (path/resultado):
- Aprendizado:
- Pontuação (se houver):
- Weak spots:
- Cobertura atualizada:
- Próxima ação:
```

## E. Limite do ambiente
Se a feature não estiver disponível no workspace de laboratório, informe a limitação documentada. Proponha leitura de código ou roteiro para observar outra edição; registre como teoria/parcial, não como lab executado.
