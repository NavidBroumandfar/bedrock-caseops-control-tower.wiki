# When fewer citations made a better case

## 1. Read the source first

The [sample letter](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/data/sample_documents/fda_warning_letter_01.md) discusses medical device manufacturing, corrective actions and cleaning validation. Before looking at the model output, write down the issue you would send to a reviewer. Which paragraph would justify a cybersecurity classification?

## 2. Compare the recorded results

These are two runs from the [AWS validation log](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/docs/live-validation.md). You can inspect both without calling a model.

| Output | Original run | With the FDA source filter |
| --- | --- | --- |
| Category | Regulatory / Cybersecurity Vulnerability | Regulatory / Manufacturing Deficiency |
| Severity | Critical | High |
| Retrieved passages | 5 | 4 |
| Citations | 5 | 4 |
| Model confidence | 0.80 | 0.70 |

The second category fits the document better. The lower score is a useful warning against sorting a review queue by model confidence alone. Both runs completed successfully at the infrastructure level.

## 3. Inspect the change

I added source-type metadata to the indexed documents and restricted the search to matching sources. In the [retrieval service](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/app/services/kb_service.py), look for `_build_source_type_filter`. When enabled, it takes the source type from the request. The filtered pipeline run recorded zero citations from the cybersecurity agency CISA.

The filter is optional. If source metadata is missing or incorrect, a narrow query can lose useful passages. The [retrieval tests](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/tests/test_kb_service.py) cover the default behaviour, the enabled filter and a result with no matching passages.

From the project root, with the [local environment](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki/Architecture) prepared, run these tests using the test doubles included in the repository.

```bash
.venv/bin/python -m pytest -q tests/test_kb_service.py -k source_type_filter
```

These tests verify how the request is built and how the service reports an empty result. The scores above come from the separate AWS runs.

## 4. Try a case with almost no information

Read the [one-sentence notice](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/data/sample_documents/sample_notice.txt), then open its [expected result](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/data/evaluation/expected/eval-edge-001.json). The reference expects low severity and no escalation. A statement that the notice concerned a recall would add a fact the source never supplied.

For a broader comparison, I would review multiple letters and mixed-source cases with the filter on and off. I would count unsupported claims, relevant passages lost and unnecessary escalations. One example cannot establish an overall accuracy gain.

[Home](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki) · [Follow a case from intake to review](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki/Architecture)
