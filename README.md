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
请把 https://github.com/uiuik0/imnoob 仓库根目录的技能安装为 imnoob。保留 references 和 agents 两个目录，检查 SKILL.md 中的参考文件。
```

也可以在 Windows PowerShell、macOS 或 Linux 终端运行下面的命令。

```sh
git clone https://github.com/uiuik0/imnoob.git "$HOME/.agents/skills/imnoob"
```

在新对话中输入 `$imnoob`，后面接上任务。如果列表还没更新，重启 Codex。已有同名技能时，在原来的 Git 仓库里运行 `git pull --ff-only`，避免重复安装。

手动升级时，先备份自定义改动，再下载 [main 分支压缩包](https://github.com/uiuik0/imnoob/archive/refs/heads/main.zip)，解压后将 `imnoob-main` 改名为 `imnoob` 并放回原位置。确认 `SKILL.md` 和 `references` 在同一层。

## 选择开发方式

直接写 `$imnoob` 默认用 `full`。切换后在当前会话沿用，输入 `$imnoob off` 退出。

| 指令 | 适用情况 |
| --- | --- |
| `$imnoob lite` | 已经选好方案。照做，有更简单的选择时简短提醒。 |
| `$imnoob full` | 只想说明目标。自动选最小完整方案，检查影响并验证。 |
| `$imnoob ultra` | 担心做得过于复杂。先指出能省掉的部分和代价，再落实要求。 |
| `$imnoob swarm` | 最高档。保留 ultra 的范围检查，用尽可能多的可用子代理同时处理独立任务。 |

## 让多个子代理一起做

```text
$imnoob swarm 实现订单筛选。并行处理接口、页面和测试，最后一起验证。
```

主代理先约定接口，再分配互不冲突的工作。假设当前最多同时运行四个代理，主代理占一个名额，还有三个子代理名额。某一项完成后，空闲代理接着做已就绪的任务。主代理负责整合、验收和汇报。

实际并发取决于平台上限和可独立推进的工作量。并行可能消耗更多 token。没有子代理工具时按 `ultra` 继续。输入 `$imnoob full` 退出并行模式。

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

## 长任务怎么换会话

同一对话直接说“继续”。要换对话时，先保存一次进度。

1. 旧对话发送 `$imnoob 保存进度，给我交接文件的路径。`
2. 在能访问同一工作区的新对话里发送 `$imnoob 从 work/imnoob-progress.md 继续，先核对现场。` 如果上一步返回其他路径，用实际路径替换。

交接文件记录目标、验证证据、待办和下一步检查。普通任务默认不写文件，交接记录无法代替操作授权。新对话会先核实文件和外部操作状态，避免重复发布。

## 规则放在哪里

[核心规则](SKILL.md)按任务引用[并行协作](references/swarm.md)、[开发](references/coding.md)、[持续执行](references/autonomy.md)、[节省用量](references/efficiency.md)和[表达](references/communication.md)。例如，连续三轮排错没有进展时，Codex 会先检查原先的假设。发布操作超时时，会先核实是否已发布，避免重复提交。

## 来源

[ponytail](https://github.com/DietrichGebert/ponytail) 提供了用最小改动完整解决问题的思路。[i-have-adhd](https://github.com/ayghri/i-have-adhd) 启发了行动优先和分步表达。两者的版权声明见 [LICENSE](LICENSE)。
