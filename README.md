# EvidenceForge — Governed AI Content Pipeline

**Evidence-grounded AI editorial workflows with claim verification and publication review.**

EvidenceForge is an independently developed AI content pipeline designed to prepare daily research-backed articles for Medium. This repository currently serves as a portfolio case study; the original implementation is not included here.

## Product problem

Fluent AI-generated content is not necessarily reliable. A useful editorial system must connect factual claims to evidence, identify unsupported statements and retain editorial oversight.

## Workflow

```mermaid
flowchart TD
 A[Research] --> B[Evidence collection]
 B --> C[Article generation]
 C --> D[Claim verification]
 D --> E{Publication gate}
 E -->|Ready| F[Human editorial review]
 E -->|Needs work| G[Hold for revision]
```

## Product and engineering focus

- Multi-stage AI orchestration separating research, writing and verification.
- Evidence grounding and source traceability.
- Claim-level checks and publication readiness decisions.
- Human oversight before external publication.
- Repeatable daily editorial workflow.

## Evaluation and status

Historical development records describe automated regression testing and claim-verification results. The original source, test suite and generated artifacts have not yet been uploaded to this repository, so those results cannot be independently reproduced from this page. No production reliability or factual-accuracy guarantee is claimed.

## Companion project: ProspectForge

ProspectForge applies similar principles to prospect research and outreach drafting: source-backed facts, code-enforced checks and human clearance before manual sending. Its source repository is pending publication. See the [portfolio profile](https://github.com/JJonesPM) for the joint showcase.

## Author

Juanita Jones — AI product leader focused on evidence-grounded generation, AI evaluation, governance and enterprise adoption.
