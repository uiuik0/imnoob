# imnoob

[English](README.en.md) · [下载当前代码](https://github.com/uiuik0/imnoob/archive/refs/heads/main.zip) · [MIT](LICENSE)

给 Codex 一个目标和验收条件。它会自己安排步骤，检查实际结果，再告诉你还缺什么。

```text
$imnoob 修好空表格导出报错的问题。导出的文件应保留表头，请打开文件检查。
```

## 一句话安装

把下面这句发给 Codex。

```text
请从 https://github.com/uiuik0/imnoob 的 main 分支安装 imnoob，保留 agents 和 references，检查 SKILL.md 的引用。
```

也可在 PowerShell、macOS 或 Linux 终端运行下面的命令。

```sh
git clone https://github.com/uiuik0/imnoob.git "$HOME/.agents/skills/imnoob"
```

新对话输入 `$imnoob` 即可。找不到时重启 Codex。已有 Git 安装就在原目录执行 `git pull --ff-only`。手动安装请备份自定义改动，将顶部压缩包解压后的 `imnoob-main` 改名为 `imnoob`，放回原目录。更新直接进入 main，Releases 保留历史快照。

## 选一个模式

| 指令 | 适合的任务 |
| --- | --- |
| `$imnoob` 或 `$imnoob auto` | 小修复直接走 lite。跨模块改动升到 full，复杂重构用 ultra。 |
| `$imnoob lite` | 简单问答、小改动或已有指定做法。 |
| `$imnoob full` | 普通开发，选择能完整解决问题的最小改动。 |
| `$imnoob ultra` | 复杂重构，先评估哪些成本可以省掉。 |
| `$imnoob swarm` | 明确要求尽量并行处理独立任务，统一验收。 |

手动模式在当前会话沿用。用 `$imnoob auto` 恢复自动选择，`$imnoob off` 退出。

## 换对话后继续

在同一项目的新对话输入 `$imnoob 继续`。耗时的多阶段任务会在关键节点记录已验证结果、待办和下一步检查。也可以说“保存进度”。普通短任务默认不写文件，只读任务不会写入。

Git 项目在 `git rev-parse --absolute-git-dir` 返回目录下的 `imnoob/` 保存记录，普通目录用 `work/imnoob/`。记录只在本机，换电脑或重新克隆时需单独携带。记录冲突时先核对现场。记录不授予操作权限。关闭应用后任务不会继续运行。

## 分工示例

```text
$imnoob swarm 增加订单筛选。接口、页面和测试分开做，最后验证清空筛选能恢复全部订单。
```

```mermaid
flowchart LR
  A[约定接口和验收条件] --> B[筛选逻辑]
  A --> C[页面交互]
  A --> D[回归用例]
  B --> E[整合并验证清空筛选]
  C --> E
  D --> E
```

自动模式只在授权允许、至少两项独立工作就绪且并行值得时分工。同一文件只有一个写入者。空闲代理优先复用，必要时独立复查。实际并发取决于任务依赖和平台容量，额外代理可能增加 token 消耗。无法委派时按 ultra 继续。

## 规则用量与验证

[实验数据、Swarm 并发记录和复测代码](benchmarks/README.md) · [下载会话数据 CSV](benchmarks/sessions.csv)

下面用 `o200k_base` 对 UTF-8 文件按 LF 换行逐份计数后相加。前一列来自 [962fdc0](https://github.com/uiuik0/imnoob/tree/962fdc0)。任务总消耗还包括对话和工具输出。

| 读取的规则 | 调整前 | 本次 |
| --- | ---: | ---: |
| 入口 | 375 | 286 |
| 入口和开发 | 800 | 711 |
| 入口和执行 | 1211 | 821 |
| 入口、开发、执行和并行 | 2088 | 1566 |
| 全部规则 | 2513 | 1964 |

从 Git 子目录启动独立进程，能定位本地记录并读回未完成项。要复查续做，在临时项目保存进度，修改一项已验文件，再从新会话继续。应重验变更并保留后续修改。若测试被跳过，应标为待验。

一次小任务对照中，两组都修复了 CSV 导出和订单筛选问题，均通过 274 项检查。普通组用了 52,180 tokens 和 35.58 秒，auto 组用了 52,670 tokens 和 36.44 秒。两组使用同一模型、相同起始文件和验收条件。总量包含缓存输入，每组只跑了一次，不能预测其他任务的消耗。

[核心](SKILL.md) · [开发](references/coding.md) · [执行与验收](references/autonomy.md) · [协作](references/swarm.md) · [用量](references/efficiency.md) · [表达](references/communication.md)

感谢 [ponytail](https://github.com/DietrichGebert/ponytail) 和 [i-have-adhd](https://github.com/ayghri/i-have-adhd) 提供的设计思路。版权声明见 [LICENSE](LICENSE)。
