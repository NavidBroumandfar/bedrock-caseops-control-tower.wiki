# Bedrock CaseOps Control Tower

**Five citations supported a confident-looking answer. The category was wrong.**

A [sample FDA warning letter](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/data/sample_documents/fda_warning_letter_01.md) describes manufacturing and quality-system issues. The first run put the case in a cybersecurity category. That result led me to inspect the passages the model was allowed to retrieve.

This project prepares a case for a human reviewer. It retrieves passages, proposes findings and checks whether those findings have support. The reviewer can inspect the category, severity, citations and escalation decision together.

## Choose a route through the project

| Question | Where to start |
| --- | --- |
| Why did the answer improve as the confidence score fell? | [Compare two recorded runs](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki/Walkthrough). |
| What can I verify without an AWS account? | [Prepare a local case brief](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki/Architecture) from a sample batch. |
| What reached AWS? | [Live validation log](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/docs/live-validation.md) and [project closeout](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/blob/main/docs/project-closeout.md). |

The local example and the recorded AWS comparison use different inputs. The first verifies how a case reaches the supervisor. The second shows what happened when a live retrieval request changed.

[Repository](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower) · [Walkthrough](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki/Walkthrough) · [Architecture](https://github.com/NavidBroumandfar/bedrock-caseops-control-tower/wiki/Architecture)
