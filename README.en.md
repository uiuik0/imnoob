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

## Try it

- `$imnoob Explain how to run this project in three steps. Leave the files untouched.`
- `$imnoob Add a date filter to orders. Reuse the existing controls and check that clearing the filter restores all orders.`
- `$imnoob Check the current files and test results, then resume the unfinished work.`

Say “turn off imnoob” to return to normal replies. Ask for a walkthrough whenever you want more detail.

## How it works

Codex makes routine decisions within the scope you approved. It reads relevant excerpts, reuses existing code, checks the result and reports any gaps. When blocked, it finishes independent work before asking for the one decision it needs.

Token savings depend on the task. The skill respects approval settings and session limits. It cannot keep Codex running after the app closes.

## Credits

[ponytail](https://github.com/DietrichGebert/ponytail) inspired the focus on small, complete changes. [i-have-adhd](https://github.com/ayghri/i-have-adhd) inspired the action-first replies. See [LICENSE](LICENSE) for attribution.
