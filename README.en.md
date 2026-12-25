# imnoob

[中文](README.md) · [Skill instructions](SKILL.md) · [MIT](LICENSE)

A Codex skill for people who want fewer interruptions and plain answers. Give it a goal and a way to check the result.

```text
$imnoob Fix the failing tests without changing the expected behavior. Run the suite and tell me what still needs checking.
```

**Example reply**

> Exporting an empty table now keeps the header row. All 12 tests passed. I haven't opened the file in Excel.

## Install

Ask Codex to install the skill from the root of https://github.com/uiuik0/imnoob as `imnoob`. Or run this in PowerShell, macOS or Linux.

```sh
git clone https://github.com/uiuik0/imnoob.git "$HOME/.agents/skills/imnoob"
```

Start a new chat and type `$imnoob` followed by your task. Restart Codex if the skill is missing. To update a Git installation, run `git pull --ff-only` inside the cloned folder.

For a manual update, back up local edits and download the [main branch ZIP](https://github.com/uiuik0/imnoob/archive/refs/heads/main.zip). Extract it, rename `imnoob-main` to `imnoob` and replace the old skill folder. Keep `references` and `agents` next to `SKILL.md`.

## Pick a coding mode

The default is `full`. A mode stays active in the current conversation until you switch or say `$imnoob off`.

| Command | When to use it |
| --- | --- |
| `$imnoob lite` | You have a plan. Follow it and point out a simpler option if one exists. |
| `$imnoob full` | You have a goal. Make the smallest complete change and verify it. |
| `$imnoob ultra` | You want a scope check. Flag unnecessary complexity before implementing the requirements. |
| `$imnoob swarm` | The highest mode adds concurrent subagents to the scope check in ultra. |

## Run tasks in parallel

```text
$imnoob swarm Add an order filter. Split the API, UI and test work, then verify them together.
```

The lead agent agrees on the interface and assigns independent work to as many available subagents as possible. With four total slots, the lead can work alongside up to three subagents. As each finishes, the lead assigns the next ready task, integrates the results and verifies the combined changes.

Concurrency depends on the host and the work available. Parallel work can use more tokens. When subagent tools are unavailable, the lead continues in `ultra`. Switch to `$imnoob full` to leave swarm mode.

## Try it

- `$imnoob Explain how to run this project in three steps. Leave the files untouched.`
- `$imnoob Add a date filter to orders. Reuse the existing controls and check that clearing the filter restores all orders.`
- `$imnoob Check the current files and test results, then resume the unfinished work.`

Say “turn off imnoob” to return to normal replies. Ask for a walkthrough whenever you want more detail.

## How it works

Codex makes routine decisions within the scope you approved. It reads relevant excerpts, reuses existing code, checks the result and reports any gaps. When blocked, it finishes independent work before asking for the one decision it needs.

Token savings depend on the task. The skill respects approval settings and session limits. It cannot keep Codex running after the app closes.

## Resume in a new chat

1. In the original chat, ask `$imnoob Save progress and give me the path.`
2. In a new chat with access to the same workspace, ask `$imnoob Continue from work/imnoob-progress.md. Check the current state first.` Use the actual path if it differs.

The optional local note records goals, evidence, pending work and the next check. It cannot grant permission. Before retrying an external action, verify its outcome. In the same chat, simply say “continue”.

## How instructions load

The [entry point](SKILL.md) links to [parallel work](references/swarm.md), [coding](references/coding.md), [long tasks](references/autonomy.md), [context use](references/efficiency.md) and [communication](references/communication.md) as needed. After three unsuccessful attempts, Codex tests the underlying assumption. If a publish request times out, it checks the remote result before retrying.

## Credits

[ponytail](https://github.com/DietrichGebert/ponytail) inspired the focus on small, complete changes. [i-have-adhd](https://github.com/ayghri/i-have-adhd) inspired the action-first replies. See [LICENSE](LICENSE) for attribution.
