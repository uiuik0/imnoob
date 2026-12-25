# imnoob 实验数据 · Benchmarks

在同样的两项 Python 修复任务中，auto 相对同轮普通组的总 token 开销从 **+44.2%** 降至 **+0.9%**。复测中 auto 多用 490 tokens，耗时多 0.863 秒。每轮每组各一个会话，无法据此推断其他任务的节省比例。

| 轮次和代码 | 普通组 tokens | auto tokens | 普通组耗时 | auto 耗时 | 两组各自通过 |
| --- | ---: | ---: | ---: | ---: | ---: |
| [首轮](https://github.com/uiuik0/imnoob/commit/962fdc027066be87ba65ccdd85d99d2eeeccc216) | 52,352 | 75,508 | 33.641 s | 42.226 s | 274/274 |
| [优化后](https://github.com/uiuik0/imnoob/commit/efb20a4af4e01cbb79d4ed38752b34400478a6ed) | 52,180 | 52,670 | 35.577 s | 36.440 s | 274/274 |

[会话数据 CSV](sessions.csv) 汇总了 4 个对照会话和 1 个独立验收会话。缓存输入包含在输入中，总量等于输入加输出。耗时含工具等待，未计入主代理的编排时间。

| 实验 | 结果 | 逐次测量 | 代码和样例 |
| --- | --- | --- | --- |
| 首轮与 Swarm | [报告](baseline/README.md) | [JSON](baseline/metrics.json) | [下载 ZIP](https://raw.githubusercontent.com/uiuik0/imnoob/main/benchmarks/baseline/reproduce.zip) |
| 优化后复测 | [报告](retest/README.md) | [JSON](retest/metrics.json) | [下载 ZIP](https://raw.githubusercontent.com/uiuik0/imnoob/main/benchmarks/retest/reproduce.zip) |

**并发观察**　首轮由三名子代理分别承担两组实现和独立验收脚本。三者执行时间重叠 15.931 秒，从最先启动到最后完成为 52.620 秒。三者合计 163,153 tokens，其中已经包含首轮的两个对照会话。单次并发观察没有串行基准，无法推算加速倍数。

**如何复查**　下载任一 ZIP，解压后运行 `python -B reproduce.py`，使用 Python 3.10 或以上版本的标准库。A 为普通组，B 为 auto，C 是保留缺陷的原始代码。脚本检查 C 组按预期失败，再执行 7 项单测、267 个独立用例及 10 万行数据计时。程序计时预热 1 轮，交替顺序跑 8 轮，取中位数。复查脚本不会调用模型，模型用量和耗时为当时的会话记录。

**English** · Each round paired one plain Codex session with one imnoob auto session on the same CSV export and order filter fixes. Both implementations passed 274 checks in both rounds. Auto used 44.2% more total tokens in the first pair and 0.9% more in the second. Counts include cached inputs. The first round also ran an independent test writer in parallel. The three worker sessions overlapped for 15.931 seconds. No serial control was measured. These are single observations.

Download either ZIP above and run `python -B reproduce.py` with Python 3.10 or newer to check correctness and remeasure program speed. The recorded model usage and elapsed time are available in [sessions.csv](sessions.csv). Rerunning the code does not rerun the model sessions.
