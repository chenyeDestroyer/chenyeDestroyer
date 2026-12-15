## Agent 项目

### [FinOps Agent Harness](https://github.com/chenyeDestroyer/finops-agent-harness)｜Kubernetes 云成本异常调查

**技术栈**　Python · FastAPI · LangChain · Kubernetes · OpenCost · Prometheus · SQLite

针对集群扩容、业务负载和资源费率变化引起的费用异常，关联账单、监控指标、部署变更与审批记录，支持从异常发现、自动取证、人工审批到后续账期复查。

- **Agent 架构与工具调度**　Kubernetes Watch 记录部署变更，规则引擎按等长账期比对 OpenCost 分摊费用并合并告警。ReAct 单 Agent 根据中间证据调整查询范围，单轮最多并发执行 4 个只读请求。在 12 张合成工单、每题重复两轮的 DeepSeek Flash 对照中，固定工作流、单 Agent、多 Agent 分别通过 **16/24、19/24、16/24**。
- **上下文工程与成本优化**　将已核实事实与近期工具回执分层保存，按证据编号回读原件。结合账单预取、跨工具结果复用和基于调查进展的停止策略，在 36 张合成工单的 MiniMax-M3 配对实验中，调度优化组平均 **Token 消耗降低 40.88%**，重复读取原件由 142/351 降至 0/218。
- **Agent Runtime 与故障接管**　通过持久化队列、Checkpoint 和租约实现断点恢复，以执行令牌拒绝过期结果回写。人工审批环节通过工单版本校验和幂等事务防止重复交接。覆盖 5 个故障注入点的 **30 次测试全部通过**，验证数据库重开、并发接管与处置单唯一性。
- **端到端评测**　构建覆盖 13 类场景的 75 张合成工单，联合核验执行轨迹、证据引用、费用分项和审批后的数据库终态。加入对账后，严格通过数由 40 增至 54，错误确认由 3 增至 11。改为先提交证据、再由程序复核数值阈值，**同题回归通过 68/75，错误确认降至 3 次**。

<details>
<summary>查看调度消融与企业知识检索实验</summary>

**调度消融**　同一批 36 张工单，按题号配对。调度优化和完整校验分别与原始流程比较。该批次与上方 75 单评测的验收条件不同。

| 实验组 | 严格通过 | 相对基线的平均 Token 降幅 |
| --- | ---: | ---: |
| 原始流程 | 24/36 | — |
| 调度优化 | 25/36 | 40.88% |
| 调度优化与业务校验 | 31/36 | 31.44% |

**企业版 RAG 实验（本地扩展）**　通过 MCP 接入审批与运维工具，按调查进度加载 Agent Skills，并按租户及账期过滤可用制度。针对工单编号精确匹配和跨文档制度查询，采用 BM25Plus 与 BGE-M3/Qdrant 双路召回，各取 20 条，经 RRF 融合后对前 12 条进行 BGE-Reranker-base 重排。100 条合成查询包含 80 条单证据题、20 条双证据题，四组共执行 400 次检索。

| 检索方式 | 宏平均 Recall@5 | MRR@10 | 双证据 Top-5 找齐 | 本机 P95 |
| --- | ---: | ---: | ---: | ---: |
| BM25Plus | 74.5% | 0.644 | 15/20 | 10 ms |
| BGE-M3 | 94.0% | 0.865 | 14/20 | 156 ms |
| 双路召回 + RRF | 93.5% | 0.818 | 19/20 | 157 ms |
| RRF + Reranker | 94.5% | 0.877 | 19/20 | 1,223 ms |

融合检索比纯向量多找齐 5 道双证据题。追加重排后，前三条内找齐全部证据的题数由 83 增至 90，代价是 P95 延迟增加约 1.07 秒。

</details>

[执行循环](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/companion_harness/finops/research_runtime.py) · [任务接管](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/companion_harness/finops/research_jobs.py) · [评分器](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/learning_eval/finops/suite75_score.py) · [75 单评测与架构对照](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/learning_eval/finops/README.md)

### [Muelsyse Pet](https://github.com/chenyeDestroyer/muelsyse-pet)｜多 Agent 学习陪伴桌宠

**技术栈**　Python · LangGraph · Deep Agents · MCP · Agent Skills · MySQL · Harbor · LangSmith

面向跨会话学习任务，管理教材、学习计划、作答记录与错题。支持从原文检索、练习生成、批改到后续复习的任务衔接。

- **多 Agent 编排与任务交接**　主 Agent 将子任务组织为有向无环图（DAG），执行前检查循环依赖和前置任务状态。按角色授权 MCP 工具，按需加载项目技能。按依赖关系交接原文片段、资源编号及失败记录。基于 Harbor 设计覆盖 25 道短任务和 25 道长任务的配对评测，统一 Token 预算并核验数据库终态。
- **分层记忆与上下文压缩**　以 L1 事实记录为依据，派生 L2 场景记忆和 L3 长期偏好，读取时核验来源版本与作用域。长任务按工具类型压缩回执、合并已结束批次，保留原文回读入口，支持逐轮追踪模型实际收到的上下文。
- **教材 RAG 与重排消融**　结合 BM25、Qwen3-Embedding-8B 和 RRF 构建混合检索。在 30 道合成教材开发题上，加入 Qwen3-Reranker-8B 后，**首条命中由 24/30 提升至 28/30，MRR@5 由 0.894 提升至 0.961**。另用 60 道长教材题检验跨页证据能否同时进入上下文。
- **离线 RSI Harness**　从排序失败轨迹提取目标资料与首位候选的字段差异，迭代搜索排序权重。采用逐题配对回放和回归否决机制，在 8 道合成开发题上由 3/8 提升至 6/8，另 8 道留出题由 3/8 提升至 5/8。实验仅输出策略建议，桌宠默认权重保持不变。

<details>
<summary>查看长教材检索中的重排失分与上下文预算</summary>

固定 5 本合成讲义、60 道题和 200 处证据标注。两组在每道题上共用 12 个候选片段，只有所需证据全部进入模型可见正文才计为命中。

| 分块方式 | 正文预算 | 混合检索 | 追加重排 |
| --- | --- | ---: | ---: |
| 结构分块 | Top-3，720 Token | 40/60 | 20/60 |
| 结构分块 | Top-6，1,440 Token | 59/60 | 32/60 |
| 模型辅助分块 | Top-3，720 Token | 39/60 | 35/60 |
| 模型辅助分块 | Top-6，1,440 Token | 60/60 | 49/60 |

两种分块方式都能在候选池中找齐证据。重排后，题设页往往排在前面，下一页的推导和答案却可能被截掉。为此，检索评测分别统计首条相关性和完整证据覆盖率。

</details>

[任务依赖](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/agent_core/task_dependencies.py) · [教材检索对照](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/learning_eval/docs/RETRIEVAL_TEACHING_EXPERIMENT.md) · [跨页证据评测](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/learning_eval/docs/LONG_MATH_RERANK.md) · [RSI 实验](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/learning_eval/CATALOG_RSI.md)

### [MediaHarness](https://github.com/chenyeDestroyer/MediaHarness)｜多模态创作与任务调度平台

**技术栈**　Python · FastAPI · Deep Agents · LangGraph · SQLite · FFmpeg · GPT-SoVITS

面向配音与视频剪辑，支持素材分析、多角色台本生成、音画时间线编辑和本地语音模型训练。交互式编辑与后台推理分开调度，支持单句返工、取消与断点续作。

- **工具治理与幂等控制**　通过 LangChain Middleware 管理工具白名单、调用预算和人工确认。使用会话、轮次与调用编号组成幂等键，校验工具名和参数的 SHA-256 指纹，在同一图实例内复用写入回执并拒绝冲突请求。
- **异步调度与工作流恢复**　SQLite 队列按 CPU、GPU 资源槽分配任务，结合指数退避、执行器心跳和 Windows Job Object 管理重试及进程树回收。台本 DAG 将逐句生成与最终合成拆分为可恢复节点。本机 **100 个模拟任务中 98 个完成、2 个按计划取消**，10 次首次执行失败和 1 次执行器崩溃均在一次重试后恢复。
- **单、多 Agent 配对评测**　固定 MiniMax-M4 和工具权限，覆盖配音交付、素材返工、时间线编辑等 28 道任务，每组每题执行一次。单 Agent 通过 **27/28**，多 Agent 通过 **28/28**，平均每题 Token 分别为 7,814 和 9,534。多 Agent 仅在 1 道题中发生 2 次委派，两组得分不同的台本格式题未发生委派。

[工具中间件](https://github.com/chenyeDestroyer/MediaHarness/blob/main/tool_boundary.py) · [工作流与检查点](https://github.com/chenyeDestroyer/MediaHarness/blob/main/docs/ARCHITECTURE.md) · [调度基准](https://github.com/chenyeDestroyer/MediaHarness/blob/main/bench_scheduler.py) · [配对评测代码](https://github.com/chenyeDestroyer/MediaHarness/blob/main/eval30.py)

## Java 后端项目

### [声绘 Sonora Studio](https://github.com/chenyeDestroyer/sonora-studio)｜多模态创作与积分交易平台

**技术栈**　Java 17 · Spring Boot · MySQL · Redis · Lua · RocketMQ · Caffeine · XXL-JOB · JMeter

面向个人创作者，支持限量积分包抢购、模拟支付、海报和配音生成。订单服务管理购买资格与库存，作品服务按生成任务处理积分扣减、产物交付及失败退款。

- **多级缓存与一致性**　通过 Caffeine、Redis 二级缓存承接热点查询，Bloom Filter 过滤无效编号，结合跨实例失效通知和 Lua 版本校验防止旧值回填。单机 48 线程查询同一活动，采用 ABBA 顺序交替压测，**吞吐由 1,024 增至 20,284 QPS，平均响应时间由 44.62 ms 降至 0.94 ms**。
- **异步建单与事务一致性**　Redis Lua 原子校验购买资格并预扣名额，RocketMQ 事务消息驱动异步建单，基于 MySQL 请求状态进行事务回查。条件扣减库存与用户、活动联合唯一索引分别约束超卖和重复下单。
- **关单补偿与任务交付**　通过延迟消息与 XXL-JOB 补扫处理逾期订单，关单、库存恢复与补偿事件在同一事务内提交，Redis 按请求号幂等回补。生成任务采用执行租约和尝试编号隔离产物，防止旧任务覆盖重试结果。
- **抢购压测与最终对账**　JMeter 48 线程模拟 5,000 名独立用户抢购，受理吞吐 **123.89 QPS，P95 508 ms，P99 606 ms**。压测结束时已建单 1,178 笔，最后一条请求登记约 54 秒后完成全部建单。最终核对 5,000 笔待支付订单、5,000 名独立买家，Redis 与 MySQL 剩余库存均为 0。

[缓存实现](https://github.com/chenyeDestroyer/sonora-studio/blob/main/src/main/java/studio/catalog/Catalog.java) · [事务消息](https://github.com/chenyeDestroyer/sonora-studio/blob/main/src/main/java/studio/commerce/OrderBroker.java) · [订单事务](https://github.com/chenyeDestroyer/sonora-studio/blob/main/src/main/java/studio/commerce/OrderLedger.java) · [JMeter 压测脚本](https://github.com/chenyeDestroyer/sonora-studio/blob/main/acceptance/bench.py)
