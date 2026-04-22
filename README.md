# graphify-pi

Pi extension for [graphify](https://github.com/safishamsi/graphify).

It reproduces the "always-on graph reminder" behavior for pi:
- injects graphify guidance into the system prompt when `graphify-out/` exists
- reminds the agent to read `graphify-out/GRAPH_REPORT.md` before raw search/read operations
- prefers `graphify-out/wiki/index.md` when present
- shows a small status indicator in pi
- includes a `/skill:graphify` skill for build/update/query workflows

## Install

From a local checkout:

```bash
pi install .
```

Or for just the current project:

```bash
pi install -l .
```

Once published, install from npm:

```bash
pi install npm:graphify-pi
```

Or directly from git:

```bash
pi install git:github.com/YOUR_ORG/graphify-pi
```

## What it does

When a graph exists, the extension adds the equivalent of the Claude/OpenCode reminder:

> graphify: Knowledge graph exists. Read `graphify-out/GRAPH_REPORT.md` for god nodes and community structure before searching raw files.

In pi, this is implemented through an extension instead of a Claude/OpenCode hook/plugin.

## Files

- `extensions/graphify.ts` — pi extension
- `skills/graphify/SKILL.md` — pi skill
- `evals/graphify-agent.test.ts` — deterministic extension behavior evals
- `evals/run-live.ts` — model-in-the-loop, rule-based live eval runner
- `evals/run-judge.ts` — LLM-as-judge eval runner for live traces
- `evals/render-report.ts` — compact leaderboard/report generator
- `evals/judge-rubric.md` — scoring rubric for the judge run
- `evals/scenarios/*.json` — live eval scenarios
- `package.json` — pi package manifest

## Evals

This repo now has two eval styles:

1. **Deterministic behavior evals**
   - tests the extension logic directly
   - no model required

```bash
npm run evals
```

2. **LLM-driven evals**
   - **rule-based live evals**: run a real agent session and score the observed tool trace
   - **LLM-as-judge evals**: send the live trace + answer to a judge model using `evals/judge-rubric.md`

```bash
npm run evals:live:dry
npm run evals:live
npm run evals:judge:dry
npm run evals:judge
npm run evals:report
```

Run the full pipeline:

```bash
npm run evals:full
```

Optional model selection:

```bash
PI_EVAL_MODEL=anthropic/claude-sonnet-4-20250514 npm run evals:live
PI_JUDGE_MODEL=anthropic/claude-sonnet-4-20250514 npm run evals:judge
```

The live eval suite checks that when `graphify-out/` exists the agent prefers a graph artifact before raw repo inspection, and on harder scenarios also verifies required follow-up behavior:
- `graphify-out/GRAPH_REPORT.md` before raw file reads/searches
- `graphify-out/wiki/index.md` is preferred when the wiki exists
- `graphify-out/graph.json` is used as a fallback when report/wiki are absent
- targeted raw reads happen after graph orientation when the scenario requires them
- final answers include scenario-specific grounding details

Current scenarios cover:
- report-first orientation
- wiki-first orientation
- graph.json-only fallback
- graph.json-only adversarial search bait
- raw filename bait vs graph report
- refresh-loop triage with targeted code follow-up
- semantic routing triage with wiki + targeted router follow-up
- wiki ownership chain with targeted raw follow-up

Outputs:
- live trace summary: `evals/results/last-live.json`
- judge summary: `evals/results/last-judge.json`
- compact leaderboard/report: `evals/results/last-report.md`

## Publishing

Dry-run the package contents:

```bash
npm run pack:check
```

Publish to npm:

```bash
npm publish
```

The package is configured to publish only:
- `extensions/`
- `skills/`
- `README.md`
- `LICENSE`

So local helper folders like `upstream-graphify/` will not be shipped.
