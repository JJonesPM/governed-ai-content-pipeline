# EvidenceForge — Governed AI Content Pipeline

*Originally developed as Medlar AI Content Engine.*

An independently developed Python editorial workflow for generating research-backed Medium articles and LinkedIn drafts, with evidence grounding, claim verification, publication gates and human review.

## Validation

**82 of 82 automated tests passed** on November 27, 2026 (US Eastern time), independently executed against the recovered committed implementation (original commit `851fe55`) using Python 3.13 and `python -m pytest -q`. These are offline automated tests, not evidence of live model accuracy or production readiness.

The original source has been recovered and a reviewed publication package prepared. Source upload to this repository is pending; the tests cannot yet be reproduced from this repository alone.

## Architecture

```mermaid
flowchart TD
 A[Research] --> B[Evidence Pack]
 B --> C[Article generation]
 C --> D[Claim extraction]
 D --> E[Independent verification]
 E --> F{Publication gate}
 F -->|Ready| G[Human editorial review]
 F -->|Blocked| H[Hold for revision]
```

## Implementation

- **Python 3.11+, SQLite, Streamlit**, and an OpenAI provider behind an LLM abstraction.
- V1 deterministic workflow with mock provider by default; V1.1 opt-in evidence-first pipeline.
- Persisted evidence packs, ranked sources, claim-to-source passages and verification explanations.
- Verification statuses: `SOURCE_VERIFIED`, `RULE_CHECK_PASS`, `NEEDS_SOURCE`, `CONTRADICTED`, and `AMBIGUOUS`. Rule checks are not equivalent to source verification.
- Gate blocks missing evidence, contradictions, incomplete research, unsupported quantitative claims and other failed thresholds.
- Request, model call, token and estimated cost limits.
- Streamlit review dashboard with audit records and provider telemetry.
- Medium and LinkedIn draft exports; approval does not automatically publish externally.

## Evaluation scope

The recovered suite has 11 test files, covering claim verification, evidence packs, publication gating, repository operations, provider behavior, output generation, topic selection, research services, pipeline components, V1.1 integration and hardening.

Live model calls, live research and external publication were not exercised in the independent validation. No production reliability or factual accuracy guarantee is claimed.

## Companion project

ProspectForge applies similar evidence-grounding and human-clearance principles to prospect research and outreach drafting. See the [portfolio profile](https://github.com/JJonesPM).

## Author

Juanita Jones — AI product leader focused on evidence-grounded generation, AI evaluation, governance and enterprise adoption.
