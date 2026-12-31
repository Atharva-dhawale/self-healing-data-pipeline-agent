# Self-Healing Data Pipeline Agent

![Animated cream-and-gold pipeline workflow showing the project stages](https://raw.githubusercontent.com/Atharva-dhawale/self-healing-data-pipeline-agent/main/assets/pipeline-motion.gif)
<p align="center"><strong>An evidence-grounded diagnostic agent for detecting data pipeline failures, ranking likely causes, and proposing repairs for human review.</strong></p>
<p align="center"><a href="#project-at-a-glance">Overview</a> · <a href="#how-the-system-is-designed-to-work">Workflow</a> · <a href="#failure-catalogue">Failure catalogue</a> · <a href="#evaluation-plan">Evaluation</a> · <a href="#project-documents">Documentation</a></p>

> **Project status: Planning.** This repository currently contains the project plan and design documents. The pipeline, diagnostic agent, automated checks, and GitHub remediation integration are proposed work and are not presented as implemented features.

## Project at a glance

![Cream-and-gold illustrated project banner for the Self-Healing Data Pipeline Agent](https://raw.githubusercontent.com/Atharva-dhawale/self-healing-data-pipeline-agent/main/assets/hero.svg)

| Field | Project details |
|---|---|
| **Project** | Self-Healing Data Pipeline Agent |
| **Project ID** | MP-01.3 |
| **Type** | Individual academic project |
| **Owner** | Atharva Dhawale |
| **Focus** | Agentic AI · Data Engineering · MLOps |
| **Current stage** | Planning and system design |

Data pipelines can break when their inputs change or arrive in unexpected shapes. Engineers then have to locate the failure, inspect logs and data, identify the cause, patch the pipeline, and verify the result.

This project proposes a controlled assistant for that investigation. It will collect structured evidence, produce ranked diagnoses, and prepare a repair proposal that can be tested in a sandbox and reviewed through GitHub.

## Project goals

- Build a reproducible ETL pipeline around a public dataset.
- Validate incoming data and detect five defined classes of failure.
- Capture useful evidence for each failure instead of relying on a free-form guess.
- Rank likely causes and explain the evidence behind each diagnosis.
- Suggest corrective code changes and evaluate them in a sandbox.
- Measure diagnosis quality, false alarms, and repair outcomes.

## How the system is designed to work

**Public dataset → Extract, transform, load → DuckDB → Pandera validation → Failure detector → Structured evidence → Diagnostic agent → Ranked causes and proposed fix → Sandbox test → GitHub pull request → Human review**

The diagnostic agent is intended to work from evidence such as schema differences, data profiles, validation results, and execution context. The design keeps diagnosis, proposal, sandbox testing, and approval as separate steps.

## Failure catalogue

![Illustrated catalogue of schema drift, null spikes, type changes, late data, and duplicate loads](https://raw.githubusercontent.com/Atharva-dhawale/self-healing-data-pipeline-agent/main/assets/failure-modes.svg)

| Failure class | Example signal | Planned evidence |
|---|---|---|
| Schema drift | Column added, removed, renamed, or reshaped | Expected and observed schemas |
| Null spike | Missing values exceed an expected threshold | Null counts and rates by field |
| Type change | Values no longer match the expected type | Observed types and validation errors |
| Late-arriving data | Expected records or partitions are delayed | Event times, load times, and freshness checks |
| Duplicate load | Records appear more than once | Duplicate counts and relevant keys |

These are the initial failure categories in the project plan. Detection thresholds and dataset-specific rules will need to be defined during implementation.

## Safety and review

- Proposed changes require human review.
- Candidate fixes are intended to be tested in an isolated sandbox.
- The agent will not modify production pipelines or merge its own pull requests.
- Diagnoses should include the evidence used to support them.

## Evaluation plan

| Metric | What it measures |
|---|---|
| Top-1 diagnosis accuracy | Whether the highest-ranked cause is correct |
| Top-3 diagnosis accuracy | Whether the correct cause appears among the first three |
| Failure detection rate | How often injected failures are detected |
| False-positive rate | How often healthy runs are flagged |
| Sandbox repair success rate | How often a proposed repair passes the sandbox checks |
| Diagnosis time | Time from detected failure to a ranked explanation |

A fault-injection catalogue and repeatable baseline will be needed to report these metrics meaningfully.

## Proposed technology

| Technology | Planned role |
|---|---|
| Python | ETL, validation, fault detection, and agent integration |
| Apache Airflow | Workflow orchestration |
| DuckDB | Lightweight analytical storage and queries |
| Pandera | Data-quality and schema validation |
| LLM API | Evidence-based diagnosis and repair suggestions |
| Git and GitHub API | Version control and human-reviewed proposals |
| Docker Compose | Reproducible development and test environment |

The stack is a plan and may change as implementation constraints become clearer.

## Development roadmap

1. **Build the baseline ETL** — select a public dataset and make the pipeline reproducible.
2. **Add validation and fault injection** — encode the initial failure catalogue and generate repeatable cases.
3. **Capture structured evidence** — record validation results, data profiles, and relevant run context.
4. **Implement diagnosis** — rank likely causes and evaluate them against known injected failures.
5. **Propose and sandbox fixes** — generate candidate changes and measure repair success.
6. **Add GitHub review flow** — publish proposals for a person to inspect and approve.
7. **Evaluate and document** — report accuracy, false positives, repair outcomes, and limitations.

## Project documents

- [System architecture](docs/architecture.md)
- [Problem statement and motivation](docs/problem-statement.md)
- [Objectives and expected outcomes](docs/objectives.md)
- [Technology stack](docs/technology-stack.md)
- [Project ownership and development](docs/project-ownership.md)

## Getting started

This repository is currently a planning scaffold and does not yet contain an executable pipeline or setup instructions. Implementation steps and run commands will be added when the baseline pipeline is available.

## Project owner

**Atharva Dhawale** · Individual academic project

---

The intended outcome is a reproducible system that helps data engineers investigate pipeline failures while keeping people responsible for approving changes.

