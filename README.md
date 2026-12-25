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
| `$imnoob` 或 `$imnoob auto` | 默认按任务选档。并行需要授权、可用工具和足够的独立工作。 |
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

同一文件只有一个写入者。空闲代理优先复用，必要时独立复查。实际并发取决于任务依赖和平台容量，额外代理可能增加 token 消耗。无法委派时按 ultra 继续。

## 规则用量与验证

下面用 `o200k_base` 对 UTF-8 文件按 LF 换行逐份计数后相加。前一列来自 [dbf4b74](https://github.com/uiuik0/imnoob/tree/dbf4b74)。任务总消耗还包括对话和工具输出。

| 读取的规则 | 调整前 | 本次 |
| --- | ---: | ---: |
| 入口 | 383 | 375 |
| 入口和开发 | 808 | 800 |
| 入口和执行 | 1016 | 1211 |
| 入口、开发、执行和并行 | 2017 | 2088 |
| 全部规则 | 2442 | 2513 |

从 Git 子目录启动独立进程，能定位本地记录并读回未完成项。要复查续做，在临时项目保存进度，修改一项已验文件，再从新会话继续。应重验变更并保留后续修改。若测试被跳过，应标为待验。

对比普通 Codex 时，用相同模型、权限、起始提交和验收输入在两个独立工作区运行上面的导出任务。分别记录总 token、耗时、人工干预次数和导出结果。这里没有完整会话的对照数据。

[核心](SKILL.md) · [开发](references/coding.md) · [执行与验收](references/autonomy.md) · [协作](references/swarm.md) · [用量](references/efficiency.md) · [表达](references/communication.md)

感谢 [ponytail](https://github.com/DietrichGebert/ponytail) 和 [i-have-adhd](https://github.com/ayghri/i-have-adhd) 提供的设计思路。版权声明见 [LICENSE](LICENSE)。
