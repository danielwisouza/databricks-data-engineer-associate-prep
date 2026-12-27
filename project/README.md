# Capstone: Retail Sales Lakehouse

Build a mini data product using synthetic sales data. No employer data. This is an implementation roadmap, not a claim that the work is complete.

```mermaid
flowchart LR
 A[New CSV / JSON files] --> B[Bronze Delta]
 B --> C[Silver validated orders]
 C --> D[Gold daily sales]
 E[Customers / products] --> C
 F[Lakeflow Jobs] --> B
 F --> C
 F --> D
 G[Git + Declarative Automation Bundles] --> F
 H[Unity Catalog] --- B
 H --- C
 H --- D
```

## Acceptance criteria

1. Generate synthetic order batches with event IDs, timestamps, products, customers, amounts and one duplicate plus an invalid order.
2. Use a Unity Catalog catalog/schema/volume (if your workspace supports it) and create Bronze Delta. Ingest new files incrementally, recording source metadata and using separate checkpoint storage for Auto Loader. A repeated run must not double-load old files.
3. Silver standardizes timestamp/type/amount; selects latest event per order ID; quarantines or rejects bad records explicitly. Join dimensions with correct granularity and document orphan keys.
4. Gold aggregates revenue per day/product using SQL or PySpark. Reconcile sums and counts against Silver and document rejected rows.
5. Orchestrate with a DAG: ingest → clean → aggregate → audit. Parameterize date/batch, choose suitable schedule or data-driven trigger, test failures and retries.
6. Store notebooks and job definitions in Git; create a Declarative Automation Bundle with isolated targets. Validate dev deployment before promoting, only if the workspace allows it.
7. Record baseline runtime, compare Spark UI metrics after a change, and explain the trade-off. Test governance with test principals where authorized; otherwise document design and limitations.
8. Write a short architecture decision record, run results and test evidence. Keep credentials out of source control.

Suggested deliverables: `notebooks/01_ingest.py`, `02_silver.py`, `03_gold.sql`, `04_quality.py`, `resources/job.yml`, `databricks.yml`, `tests/README.md`. Add these as you implement them rather than publishing empty notebooks as completed projects.

For Databricks Free Edition, verify resource quotas and features; where managed connectors, advanced governance or deployment targets are unavailable, use a demo or documented design, not a fabricated result.
