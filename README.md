## Agent 项目

### [FinOps Agent Harness](https://github.com/chenyeDestroyer/finops-agent-harness) · Kubernetes 云成本异常调查

一次扩容让账单多了 35 美元，当天却查不到批件。我让 Agent 顺着变更记录和归档索引找审批原件，再由程序核对金额、阈值和证据引用，交给人做最终判断。用 MiniMax-M3 跑 **75 张合成工单**时，加入对账后，严格通过从 40 单升到 54 单，错误确认也从 3 次增到 11 次。于是我调整了提交顺序，要求先列证据再下结论，并把数值比较交给程序。**同题复测通过 68/75，错误确认降回 3 次**。[评测方法与失败复盘](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/learning_eval/finops/README.md)

### [Muelsyse Pet](https://github.com/chenyeDestroyer/muelsyse-pet) · 多 Agent 学习桌宠

我想让桌宠接得住这样的追问：“用刚才第二份资料，给我出几道上周做错的题。”主 Agent 负责拆分任务和安排依赖，专业 Agent 分工检索、出题和批改。为了避免重新搜索后顺序变化，系统先从上一轮回复解析“第二份”，再回到当前资料库核对编号。对于没有明确编号的请求，我做了一个离线 **RSI Harness**，根据排错记录调整标题、标签等字段的权重。16 道合成题中，8 道用于搜索策略，另 8 道的首位命中从 **3/8 提高到 5/8**。会让旧题退步的候选即使总分更高，也会被拒绝。[资料定位源码](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/agent_core/material_catalog.py) · [RSI 实验与反例](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/learning_eval/CATALOG_RSI.md)

### [MediaHarness](https://github.com/chenyeDestroyer/MediaHarness) · 多模态创作与任务调度

在这个音视频工作台里，Agent 可以挑选素材、安排镜头和旁白，耗时的生成与训练交给后台执行。为了避免模型等不到回执时重复提交，我在工具层按会话、轮次和调用编号复用写入结果，参数变化时拒绝重放。后台用 SQLite 持久化队列，分别调度 CPU 和 GPU 任务。一次本机故障注入测试中，**100 个模拟任务里 98 个完成、2 个按计划取消**。其中 10 个首次执行失败、1 个执行器崩溃，全部在一次重试后完成。[调度与恢复机制](https://github.com/chenyeDestroyer/MediaHarness/blob/main/JOBS.md) · [复现测试](https://github.com/chenyeDestroyer/MediaHarness/blob/main/bench_scheduler.py)

## Java 后端项目

### [声绘 Sonora Studio](https://github.com/chenyeDestroyer/sonora-studio) · 限量抢购与创作积分交易

用户抢购积分包，再用积分生成插画和配音。我用 Redis Lua 原子校验资格并预扣名额，通过 RocketMQ 事务消息异步建单，MySQL 条件扣减和联合唯一索引分别防止超卖与重复下单。超时关单时，库存恢复和补偿事件在同一事务里提交。单机 JMeter 压测用 **48 个线程模拟 5,000 名独立用户**，下单接口受理吞吐为 **123.89 QPS，P99 为 606 ms**。压测结束时 MySQL 只建了 1,178 单，约 54 秒后完成对账，最终是 5,000 名买家、5,000 笔待支付订单，Redis 和 MySQL 剩余库存均为 0。[订单逻辑](https://github.com/chenyeDestroyer/sonora-studio/blob/main/src/main/java/studio/commerce/OrderLedger.java) · [压测脚本](https://github.com/chenyeDestroyer/sonora-studio/blob/main/acceptance/bench.py)
