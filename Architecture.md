# How a case reaches the supervisor

A case brief tells the next stage which document to examine and what to retrieve. It can be prepared and checked locally before a live model is involved.

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NavidBroumandfar/bedrock-caseops-control-tower/b5b7d4014170dbc5b286d6b53ef68c91acb340fb/docs/visuals/workflow-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NavidBroumandfar/bedrock-caseops-control-tower/b5b7d4014170dbc5b286d6b53ef68c91acb340fb/docs/visuals/workflow.svg" alt="The supervisor retrieves evidence before either agent runs. When no passages return, it skips analysis and validation.">
</picture>

## Prepare a brief offline

Use a fresh checkout of [the repository](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower) with Python 3.12. Leave the S3 bucket settings unset for local storage. The command reads the included fixture and writes under `outputs/`.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m app.cli brief-gold tests/fixtures/databricks_gold/sample_gold_payload.json
```

The [sample batch](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/tests/fixtures/databricks_gold/sample_gold_payload.json) contains one FDA record. Open the three files printed by the command. The generated document identifier will vary.

| File | Check |
| --- | --- |
| [Intake record](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/docs/databricks-gold-handoff.md) | The source type is `FDA`. The original filename is `fda_warning_letter_gold.txt`. |
| [Work item](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/docs/case-work-item-workflow.md) | The same document goes to `regulatory_review` with priority hint `expedite`. |
| [Case brief](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/docs/case-brief-workflow.md) | The expected retrieval query matches the fixture. The next step is `run_supervisor_pipeline`. |

At this point the request is ready for review. Retrieval and model inference have yet to run.

## What changes during a live run?

The [Python supervisor](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/app/workflows/supervisor_workflow.py) coordinates retrieval, analysis and validation. I kept the order explicit so each stage could be tested separately.

1. The [knowledge base service](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/app/services/kb_service.py) returns passages for the request.
2. The [analysis agent](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/app/agents/analysis_agent.py) proposes findings. The [validation agent](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/app/agents/validation_agent.py) checks their support.
3. The workflow applies [runtime checks](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/app/workflows/runtime_safety.py) and records a structured result for review.

## Why the two CaseOps demos run separately

The [Databricks project](https://github.com/NavidBroumandfar/databricks-caseops-lakehouse) exports one incident document at a time. The [Bedrock input schema](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/app/schemas/databricks_gold_models.py) requires a versioned batch with `schema_version`, `producer`, `exported_at` and `records`. Each record also needs a retrieval query and consistent source identifiers. Passing the single incident export directly to this importer failed validation.

The [adapter tests](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/tests/test_databricks_gold_adapter.py) cover duplicate identifiers, empty batches and mismatched lineage. A complete integration test would start with an actual upstream export and verify the corresponding brief here.

[Home](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki) · [Compare the live results](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki/Walkthrough)
