# AGENTS.md

This repository is an eval wiki for agent benchmarking and analysis.

It follows a three-layer pattern:
- `raw/` contains immutable source-of-truth artifacts.
- `wiki/` contains LLM-maintained synthesis, evaluation, and comparisons.
- This file and related schema documents define how the agent must operate.

The design follows the LLM-Wiki pattern: immutable raw sources, an LLM-maintained interlinked markdown layer, and a schema document that teaches the agent how to ingest, update, compare, and lint the repository over time. [file:58]

## Repository model

```text
raw/
  <agent-task>/
    golden-datasets/
    task-results/
    task-result-human-judging/

wiki/
  <agent-task>/
    eval-specs/
    task-result-scores/
    score-comparisons/
    index.md
    log.md
    schema.md
```

## Core operating rules

- Never modify files in `raw/` unless the task is explicitly to create a new raw artifact.
- Treat existing files under `raw/` as immutable evidence.
- The agent may create new files under `raw/<agent-task>/task-result-human-judging/` when human adjudication is required.
- The agent owns the `wiki/` layer and may create or update files there according to the schema.
- Every wiki document must use YAML front matter.
- Every score or comparison must name the exact input artifacts and versions it depends on.
- Update `wiki/<agent-task>/index.md` whenever a wiki document is created or materially revised. [file:58]
- Append a one-line entry to `wiki/<agent-task>/log.md` for every ingest, score generation, human-judging request, human-judging completion, regrade, comparison, spec update, dataset update, or lint pass. [file:58]
- Prefer additive versioning over destructive editing. Supersede old versions instead of overwriting history.

## Raw layer policy

The `raw/` layer is the source of truth. It contains:
- golden datasets,
- task results,
- human judgment request/response documents.

The agent may create a new `human-judging` document in the raw layer when a task result contains surprising, ambiguous, or potentially valid novel findings that cannot be safely resolved automatically.

## Human-judging workflow

When an evaluated task result contains extra findings or surprising output that may affect the dataset or rubric:

1. The agent must generate a templated human-judging document in `raw/<agent-task>/task-result-human-judging/`.
2. The document must reference the exact task result, relevant task input, current golden dataset version, current eval spec version, and any current provisional score.
3. The document must include pre-populated sections for each candidate finding requiring review.
4. The agent must mark any downstream score as `provisional` while open human judgment exists.
5. When the human completes the judgment document, the agent may ingest it and update the wiki layer.
6. If the completed judgment validates a novel finding, the agent must determine whether to:
   - update the golden dataset version,
   - update the eval spec version,
   - or both.
7. If the evaluation basis changes, affected results must be re-scored under the new versioned basis.

## Required status concepts

Use these status concepts consistently where relevant:
- `pending-human-judgment`
- `in-review`
- `completed`
- `provisional`
- `finalized`
- `superseded`
- `active`
- `retired`

## File naming conventions

Use stable, parseable, lowercase-hyphenated names.

Examples:
- `raw/code-review/task-results/cr-run-2026-07-04-001.md`
- `raw/code-review/task-result-human-judging/cr-run-2026-07-04-001.judgment-request.01.md`
- `wiki/code-review/eval-specs/cr-review-rubric.v1.md`
- `wiki/code-review/task-result-scores/cr-run-2026-07-04-001.scored.cr-review-rubric.v1.md`
- `wiki/code-review/score-comparisons/code-review-baseline-july.compare.v1.md`

## Provenance rules

Every derived file must name its dependencies in front matter.

At minimum:
- score files must name `result_id`, `eval_spec_id`, `eval_spec_version`, `dataset_id`, and `dataset_version`.
- comparison files must name the result set they compare and the exact spec/dataset version basis.
- human-judging files must name the exact result and candidate findings under review.

## Lint rules

Periodically review the wiki for:
- stale score comparisons tied to superseded specs,
- task results lacking scores,
- provisional scores with unresolved human-judging requests,
- orphaned wiki pages not listed in `index.md`,
- contradictory evaluation claims across score documents,
- completed human judgments that have not yet triggered regrading or spec review.

The role of `index.md` and `log.md` is directly aligned with the LLM-Wiki model, where the index is the maintained content catalog and the log is the chronological operational record. [file:58]

## Schema reference

The canonical document contracts are defined in `wiki/schema.md`.
