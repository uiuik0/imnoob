# imnoob

[English](README.en.md) · [查看完整规则](SKILL.md) · [MIT](LICENSE)

让 Codex 自己处理常规选择，做完验证，再用几句话告诉你结果。

```text
$imnoob 修好这个项目里失败的测试。保留原有功能，跑完测试再告诉我结果。
```

**你可能看到这样的回复**（示例）

> 已修好空表格导出时报错的问题。12 项测试全部通过。
> 导出空表格现在会保留表头。还没在 Excel 里手动打开检查。

## 安装

把下面这句话发给 Codex。

```text
请把 https://github.com/uiuik0/imnoob 仓库根目录的技能安装为 imnoob。安装后检查 SKILL.md 和 agents/openai.yaml。
```

也可以在 Windows PowerShell、macOS 或 Linux 终端运行下面的命令。

```sh
git clone https://github.com/uiuik0/imnoob.git "$HOME/.agents/skills/imnoob"
```

在新对话中输入 `$imnoob`，后面接上任务。如果列表还没更新，重启 Codex。已有同名技能时，在原来的 Git 仓库里运行 `git pull --ff-only`，避免重复安装。

## 怎么用

| 你想做什么 | 可以直接发给 Codex 的话 |
| --- | --- |
| 先看懂项目 | `$imnoob 用三句话说明这个项目做什么，告诉我怎么启动。先别改文件。` |
| 完成一项修改 | `$imnoob 给订单页加上日期筛选，沿用现有组件，验证清空筛选能恢复全部订单。` |
| 接着做长任务 | `$imnoob 先核对已完成的文件和测试，从上次没做完的地方继续。` |
| 退出 | `关闭 imnoob` 或 `恢复普通模式` |

## 它会怎么做

- **少打断**　常规选择由 Codex 决定。缺少关键资料或授权时，先做能做的部分，再问你一个具体问题。
- **少读重复内容**　先定位相关文件，按需查看差异和报错。实际 token 用量取决于任务和工具输出。
- **把结果说清楚**　先给可用结果，再说验证了什么、还有哪些限制。想了解细节时直接说“展开讲”。

技能提供会话内的工作规则。它无法延长平台运行时限、绕过审批或在应用关闭后继续运行。

## 来源

[ponytail](https://github.com/DietrichGebert/ponytail) 提供了用最小改动完整解决问题的思路。[i-have-adhd](https://github.com/ayghri/i-have-adhd) 启发了行动优先和分步表达。两者的版权声明见 [LICENSE](LICENSE)。
