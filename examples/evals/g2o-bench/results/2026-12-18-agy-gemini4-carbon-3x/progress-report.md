# G2O-Bench: `agy acp` × `gemini-4-carbon` (`medium`, `3×` planned) Progress Snapshot

- **Snapshot generated:** 2026-12-18T11:52:25Z (latest manifest update: 2026-12-18T11:51:23.976Z)
- **Harness & model:** `harness: "antigravity"` (`agy acp`), `agentModel: "gemini-4-carbon"`, `thoughtLevel: "medium"`, `maxPersonaTurns: 0`, `maxAgentSteps: 20`, `skipJudgeAndClassifier: true`
- **Grading:** Deterministic `statePass` only (`traces/` saves full `assistantAnswer`, `assistantMessages`, and `toolCalls` for offline judging).
- **Lineage:** Trial 1 resumes directly from [#130](https://github.com/hanxu12/inspector/pull/130) (preserving its 11 initial Carbon tasks verbatim in `manifests/` and `traces/`), recording new batches in this dedicated folder so `#130` remains untouched.
- **Timeout schedule:** Initial Batch 1 (`litsearch-arxiv`) and PR #130 initial tasks ran at **`180s`**; subsequent batches across Lanes `a`/`b`/`c` use **`600s`** turn timeout (`turnTimeoutSec` recorded per batch).
- **Latency note (`*`):** Entries marked `*` exclude 2 tasks from Trial 1 `litsearch-huggingface` Batch 2 that spanned a ~4.5h VM hibernation gap (`02:14Z`–`06:46Z`, inflating their wall-clock `latencyMs` to ~16,350s and causing `litsearch-019` to hit wall-clock timeout upon wake).

## Overall Core Progress (3× Planned = 1,458 Tasks)

- **Trial 1:** **115 / 486** done (**66** (57.4%) state passes, **6** timeout error(s), avg active latency **177.9s***)
- **Trial 2:** **0 / 486** done (**0** state passes, **0** timeout error(s), avg active latency **-**)
- **Trial 3:** **0 / 486** done (**0** state passes, **0** timeout error(s), avg active latency **-**)
- **Combined 3×:** **115 / 1,458** done (**66** (57.4%) state passes, **6** timeout error(s))

## Trial 1 Per-Suite Breakdown

| Lane | Suite | Subset | Done / Total | State Passes | Timeouts | Avg Latency | Batch Timeout(s) |
|---|---|---|---:|---:|---:|---:|---|
| `a` | `workbench-jira` | WorkBench Issues (Jira) | 20/50 | 19 (95.0%) | 0 | 143.1s | 600s |
| `a` | `mcpmark-postgres-neon` | MCPMark PostgreSQL (Neon) | 3/31 | 0 (0.0%) | 0 | 121.9s | 600s |
| `a` | `workbench-crm-gsheets` | WorkBench CRM (Google Sheets) | 1/80 | 0 (0.0%) | 1 | 182.0s | 600s |
| `b` | `litsearch-arxiv` | LitSearch (arXiv) | 4/60 | 1 (25.0%) | 1 | 172.2s | 180s, 600s |
| `b` | `litsearch-huggingface` | LitSearch (Hugging Face) | 28/60 | 0 (0.0%) | 4 | 342.6s* | 600s |
| `b` | `workbench-finance-paddle` | WorkBench CRM (Paddle) | 28/80 | 20 (71.4%) | 0 | 109.4s | 600s |
| `c` | `workbench-linear` | WorkBench Issues (Linear WB) | 30/50 | 26 (86.7%) | 0 | 131.4s | 600s |
| `c` | `workbench-comm` | WorkBench Comm (Gmail / Calendar) | 1/75 | 0 (0.0%) | 0 | 92.5s | 600s |
| **All** | **Core total (Trial 1)** | 8 core suites | **115/486** | **66 (57.4%)** | **6** | **177.9s*** | - |

## Trace Files Included

- `traces/g2o-paper-carbon-medium-a-answer-traces.jsonl`: 24 trace line(s)
- `traces/g2o-paper-carbon-medium-b-answer-traces.jsonl`: 28 trace line(s)
- `traces/g2o-paper-carbon-medium-b-paddle-answer-traces.jsonl`: 28 trace line(s)
- `traces/g2o-paper-carbon-medium-c-answer-traces.jsonl`: 31 trace line(s)
