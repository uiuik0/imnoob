# imnoob

[中文](README.md) · [Download main](https://github.com/uiuik0/imnoob/archive/refs/heads/main.zip) · [MIT](LICENSE)

Give Codex a goal and a way to check it. It makes routine decisions, verifies the result and reports what still needs attention.

```text
$imnoob Fix the empty table export. Open the exported file and check that it keeps the header.
```

## Install

Ask Codex to install imnoob from the root of https://github.com/uiuik0/imnoob on main, keeping agents and references. Or run this in PowerShell, macOS or Linux.

```sh
git clone https://github.com/uiuik0/imnoob.git "$HOME/.agents/skills/imnoob"
```

Start a new chat. Restart Codex if the skill is missing. Update a Git install with `git pull --ff-only` in its folder. For manual updates, back up edits and replace the folder with the extracted `imnoob-main` renamed to `imnoob`. Updates go to main. Releases are historical snapshots.

## Modes

| Command | Behavior |
| --- | --- |
| `$imnoob` or `$imnoob auto` | Default. Use lite for local fixes, full for cross-module changes and ultra for complex refactors. |
| `$imnoob lite` | Answer directly or follow a specified plan. |
| `$imnoob full` | Make the smallest complete change and verify it. |
| `$imnoob ultra` | Check scope and cost before complex work. |
| `$imnoob swarm` | Maximize useful concurrency and verify the combined result. |

A manual choice persists in this chat. Use `$imnoob auto` to switch back or `$imnoob off` to exit.

## Resume

In a new chat with the same project, say `$imnoob continue`. Long tasks with expensive steps or external work save local progress at milestones. Ask to save manually if needed. Ordinary short tasks skip the file by default. Read-only tasks never write one.

Git projects use `imnoob/` under the directory returned by `git rev-parse --absolute-git-dir`. Other projects use `work/imnoob/`. A fresh clone needs a separate copy of the note. On resuming, verify files and any pending external actions. Notes cannot authorize actions or keep Codex running after it closes.

## Parallel example

```text
$imnoob swarm Add an order filter. Split API, UI and test work. Verify that clearing the filter restores all orders.
```

```mermaid
flowchart LR
  A[Agree on contract] --> B[Filter logic]
  A --> C[UI]
  A --> D[Regression cases]
  B --> E[Integrate and test reset]
  C --> E
  D --> E
```

Auto delegates only with permission and at least two independent tasks that benefit from parallelism. Use one writer per file and reuse idle agents for relevant checks. Concurrency depends on capacity and dependencies. Additional agents can increase token use. If delegation is unavailable, continue in ultra.

## Measurements

[Benchmarks, Swarm results and reproduction kits](benchmarks/README.md) · [Session data (CSV)](benchmarks/sessions.csv)

Counts use `o200k_base` per UTF-8 file with LF line endings, summed for each group. The baseline is [962fdc0](https://github.com/uiuik0/imnoob/tree/962fdc0). Conversation and tool output add to total cost.

| Instructions | Before | Now |
| --- | ---: | ---: |
| Entry | 375 | 286 |
| Entry + coding | 800 | 711 |
| Entry + autonomy | 1211 | 821 |
| Entry + coding + autonomy + swarm | 2088 | 1566 |
| All rules | 2513 | 1964 |

A fresh process in a Git subdirectory located the local note and read pending work. To test recovery, save progress, edit a previously checked file and resume in a new chat. Verify that the edit survives and the relevant check runs again. Skipped tests should remain unverified.

In one paired run on CSV export and order filtering, both implementations passed 274 checks. Plain Codex used 52,180 tokens in 35.58 seconds. Auto used 52,670 tokens in 36.44 seconds. Both ran on the same model with identical starting files and acceptance criteria. Totals include cached inputs. A single pair cannot predict other workloads.

[Entry](SKILL.md) · [Coding](references/coding.md) · [Recovery](references/autonomy.md) · [Swarm](references/swarm.md) · [Efficiency](references/efficiency.md) · [Communication](references/communication.md)

Inspired by [ponytail](https://github.com/DietrichGebert/ponytail) and [i-have-adhd](https://github.com/ayghri/i-have-adhd). See [LICENSE](LICENSE).
