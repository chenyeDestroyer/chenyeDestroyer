# 你好，我是 chenyeDestroyer

我在做能查资料、调用工具、交付结果的 Agent。最近最让我纠结的一次实验，发生在一张云账单上。

**每单成本涨了 14.991667%，算不算达到 15%？** 模型把数字算对了，结论却给反了。更麻烦的是，加入对账后，通过的工单从 40 张增加到 54 张，错误确认也从 3 次增加到 11 次。我保留了这组结果。在后续的同题回归里，我把阈值比较交给了程序。

[看这次实验的评分和复盘](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/learning_eval/finops/README.md) · [读评分器](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/learning_eval/finops/suite75_score.py)

## 我在三个项目里反复碰到的问题

| 项目 | 我想弄清楚什么 | 可以从这里看起 |
| --- | --- | --- |
| [FinOps Agent Harness](https://github.com/chenyeDestroyer/finops-agent-harness) | 当天搜不到扩容批件，Agent 会顺着归档索引往前查吗？ | [75 张合成工单](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/docs/cases.md) · [调查循环](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/companion_harness/finops/research_runtime.py) |
| [Muelsyse Pet](https://github.com/chenyeDestroyer/muelsyse-pet) | 我说“读第二份”，桌宠应该沿用上次的列表，还是重新搜索？ | [资料定位](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/agent_core/material_catalog.py) · [离线 RSI 实验](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/learning_eval/CATALOG_RSI.md) |
| [MediaHarness](https://github.com/chenyeDestroyer/MediaHarness) | 生成任务提交后断了连接，再试一次会不会跑两遍？ | [工具调用边界](https://github.com/chenyeDestroyer/MediaHarness/blob/main/tool_boundary.py) · [取消与恢复测试](https://github.com/chenyeDestroyer/MediaHarness/blob/main/test_jobs.py) |

## 想在本机试一下

下载 [Muelsyse Pet](https://github.com/chenyeDestroyer/muelsyse-pet)，在仓库根目录用 Python 3.11 跑下面一行。只用标准库，无需密钥。

```bash
python -m learning_eval catalog-rsi
```

我建议先看最后一条标着 `reject` 的记录。给标题加权后，两道题排对了，但「图论」那道题又错了。报告里保留了每份资料命中了哪些字段，可以自己改题再试。

## 还有一些作品

[声绘 Sonora Studio](https://github.com/chenyeDestroyer/sonora-studio) 是我用 Java 写的创作交易系统，重点是抢购、订单超时和生成失败后的退点。更早的 [浏览器阅读器](https://github.com/chenyeDestroyer/chengyeDestroyer.github.io) 可以直接打开 HTML 试试手写批注。
