# Eval Wiki

Eval Wiki is a pattern for managing agent evaluations as a persistent, versioned markdown knowledge base.

Instead of treating each eval run as a one-off script or dashboard event, Eval Wiki stores the raw artifacts, the evaluation specs, the score outputs, and the comparison pages in a repository that an LLM agent can maintain over time. This approach is adapted from the LLM-Wiki pattern: immutable raw sources, an LLM-maintained wiki layer, and a schema document that tells the agent how to ingest, update, compare, and health-check the system. [file:58]

## Why this exists

Most AI eval workflows are good at running experiments but weak at preserving structured evaluation knowledge. The LLM-Wiki pattern is useful here because it replaces repeated rediscovery with a maintained intermediate knowledge layer that accumulates synthesis, contradictions, and updates over time. [file:58]

In an eval setting, that means:
- raw datasets and task results stay immutable,
- evaluation logic becomes explicit and versioned,
- score outputs become durable markdown documents,
- and surprising agent behavior can feed back into improved datasets and eval specs.

## Core idea

This repository has three layers:

- `raw/` — immutable source-of-truth artifacts such as golden datasets, captured task results, and human judgment records.
- `wiki/` — LLM-maintained markdown pages such as eval specs, task-result scores, comparisons, index files, and logs.
- `AGENTS.md` and `wiki/schema.md` — the operating contract that tells the agent how to maintain the repository.

This mirrors the LLM-Wiki architecture, where the raw layer is never edited casually, the wiki layer is the maintained synthesis, and the schema is the key configuration document that disciplines the LLM's behavior. [file:58]

## Repository layout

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

A separate directory is created for each agent task, such as `code-review`, `support-triage`, or `browser-research`.

## Main concepts

### Agent task

An agent task is the unit of evaluation design. Examples include code review, bug triage, document extraction, or web research.

Each task gets its own raw artifacts and its own wiki pages so that evaluation logic stays local to the task instead of becoming one giant mixed benchmark.

### Golden dataset

A golden dataset is the versioned source-of-truth task set for a specific agent task. It defines the cases, labels, or expected outcomes that a score can be computed against.

### Task result

A task result is a captured run artifact for one experiment instance. It should include enough front-matter metadata to identify the experimental inputs, such as prompt version, model, model settings, tool policy, environment, and token usage.

### Eval spec

An eval spec is the versioned document that defines how a task result is evaluated. It includes scoring dimensions, judging modes, aggregation rules, gating rules, and regrading policy.

### Human-judging request

When a result includes surprising or ambiguous findings that cannot be safely resolved automatically, the agent creates a templated `human-judging` document in the raw layer. The human fills it in, and the agent later ingests it as evidence for regrading or spec revision.

### Score and comparison pages

Task-result score pages capture the evaluated interpretation of a task result under a specific eval-spec and dataset version. Score-comparison pages compare multiple scored runs on a common basis.

## How to use this repository

### 1. Copy the core documents

Start by copying these documents into a new repository:
- `AGENTS.md`
- `wiki/schema.md`
- this `README.md`

These files define the operating model and document contracts for the system.

### 2. Choose a new agent task

Create a name for the task using lowercase hyphenated form, for example:
- `code-review`
- `customer-support`
- `research-assistant`

Then create the directory skeleton:

```text
raw/<agent-task>/golden-datasets/
raw/<agent-task>/task-results/
raw/<agent-task>/task-result-human-judging/
wiki/<agent-task>/eval-specs/
wiki/<agent-task>/task-result-scores/
wiki/<agent-task>/score-comparisons/
wiki/<agent-task>/index.md
wiki/<agent-task>/log.md
```

### 3. Create the first golden dataset

Add at least one versioned golden dataset file under `raw/<agent-task>/golden-datasets/`. This is the initial source of truth for evaluation.

Keep it narrow at first. A small but high-quality dataset is better than a large but vague one.

### 4. Create the first eval spec

Write the first version of an eval spec under `wiki/<agent-task>/eval-specs/`.

At minimum, define:
- what output is being evaluated,
- the scoring dimensions,
- whether each dimension is judged by LLM, human, or both,
- any gating rules,
- and what triggers regrading.

### 5. Capture task results

For each run you want to compare, create a `task-result` document under `raw/<agent-task>/task-results/`.

The front matter should capture all important experimental variables so that later comparisons are interpretable. In practice, this often includes:
- agent name and version,
- prompt identifiers and hashes,
- model name and version,
- model settings,
- tools enabled,
- environment,
- token counts,
- cost,
- timing,
- and task input identifiers.

### 6. Score the results

Create `task-result-score` pages under `wiki/<agent-task>/task-result-scores/` using the chosen eval spec and golden dataset version.

If any unresolved human judgment is required, mark the score as provisional rather than finalized.

### 7. Handle surprising outputs

If the agent produces unexpected findings or otherwise exceeds the assumptions built into the current evaluation basis, create a `human-judging` request document under `raw/<agent-task>/task-result-human-judging/`.

The agent should pre-populate:
- the result being reviewed,
- the candidate findings,
- the excerpts requiring review,
- the referenced locations,
- and the questions the human must answer.

This follows the LLM-Wiki principle that the system should externalize knowledge work into persistent markdown artifacts rather than keeping it implicit in chat. [file:58]

### 8. Revise the evaluation basis when needed

If human review validates a novel finding, the current golden dataset or eval spec may be incomplete.

In that case:
- bump the golden dataset version if labels changed,
- bump the eval spec version if the scoring logic changed,
- and re-score affected results under the new basis.

### 9. Maintain the wiki

Keep `index.md` and `log.md` current for each task.

This is directly inspired by the LLM-Wiki pattern, where the index acts as the navigational catalog and the log provides a parseable history of ingests, updates, and maintenance operations. [file:58]

## Setting up a new agent task

This is the minimum setup sequence for a brand-new task:

1. Pick a task name, such as `invoice-extraction`.
2. Create the raw and wiki subdirectories for that task.
3. Create `wiki/<agent-task>/index.md` and `wiki/<agent-task>/log.md`.
4. Add an initial golden dataset file under `raw/<agent-task>/golden-datasets/`.
5. Add an initial eval spec under `wiki/<agent-task>/eval-specs/`.
6. Add one or more `task-result` documents under `raw/<agent-task>/task-results/`.
7. Score those runs into `wiki/<agent-task>/task-result-scores/`.
8. Create a comparison page if you have multiple runs to compare.
9. If any surprising outputs arise, create human-judging request documents and keep affected scores provisional until resolved.

A good rule is to start with one task, one dataset, one eval spec, and a few task results before expanding.

## Recommended workflow with an LLM agent

A practical usage loop looks like this:

1. Add or update raw artifacts.
2. Ask the agent to ingest them according to `AGENTS.md` and `wiki/schema.md`.
3. Review the generated wiki pages.
4. Resolve any human-judging requests.
5. Ask the agent to regrade if the evaluation basis changed.
6. Periodically ask the agent to lint the repository for stale comparisons, unresolved provisional scores, orphaned pages, and schema drift.

This pattern is especially useful because, as the LLM-Wiki note argues, the expensive part of knowledge work is ongoing maintenance, and LLMs are unusually well suited to low-boredom bookkeeping across many interlinked markdown files. [file:58]

## Suggested conventions

- Use Git for version control.
- Keep all file names stable, lowercase, and parseable.
- Use YAML front matter consistently.
- Prefer additive versioning over destructive edits.
- Do not compare runs across different dataset or eval-spec versions unless the comparison explicitly discusses the version change.
- Keep the raw layer small, explicit, and auditable.
- Keep the wiki layer readable enough that a human can inspect it directly in Obsidian or any markdown editor.

## Who this is for

This pattern is useful for:
- solo builders evaluating agent iterations,
- teams maintaining internal benchmark suites,
- researchers comparing prompts, models, and tool settings,
- and anyone who wants evals to become a maintained knowledge system rather than a pile of ad hoc experiment outputs.

## Next files to add

The next useful additions are starter templates for:
- `task-result`
- `human-judging`
- `eval-spec`
- `task-result-score`
- `score-comparison`

Those templates will make it easier to instantiate a new task quickly and consistently.
