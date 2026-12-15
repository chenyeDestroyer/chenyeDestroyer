## Agent 项目

### [FinOps Agent Harness](https://github.com/chenyeDestroyer/finops-agent-harness)｜Kubernetes 云成本异常调查 Agent

**技术栈**　Python、FastAPI、LangChain、SQLite、Kubernetes、OpenCost、Prometheus

针对 Kubernetes 集群中账单、资源指标、部署变更和审批记录分散在不同系统的问题，开发事件驱动的成本异常调查 Agent，支持异常检测、跨系统取证、人工审批及处置后的费用复查。

- **异常检测与自主取证**　基于 Kubernetes Watch 记录部署变更，按账期对比 OpenCost 分摊费用，合并持续告警并生成工单。ReAct 单 Agent 根据工具返回的变更号、归档日期等线索，调整查询范围并回查审批原件。
- **上下文管理与中断恢复**　分层保存已核实的事实和近期工具回执，按证据编号回读原文。通过 SQLite 检查点和任务租约支持中断接管，提交调查结论时校验引用来源及账单金额。
- **评测与策略优化**　构建覆盖 13 类场景的 75 张合成工单，联合核验分类、关键证据、金额及审批后的交接记录。使用 MiniMax-M3 首测，基线通过 40 单，增加对账后通过 54 单，但错误确认由 3 次增至 11 次。调整证据提交顺序并由程序执行阈值比较后，**同题复测通过 68/75，错误确认降至 3 次**。

[调查流程](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/companion_harness/finops/research_runtime.py) · [工单案例](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/docs/cases.md) · [评测方法与结果](https://github.com/chenyeDestroyer/finops-agent-harness/blob/main/learning_eval/finops/README.md)

### [Muelsyse Pet](https://github.com/chenyeDestroyer/muelsyse-pet)｜多 Agent 学习陪伴桌宠

**技术栈**　Python、LangGraph、Deep Agents、MCP、MySQL、Qt WebEngine、Harbor

面向跨会话学习场景，支持课程资料管理、学习计划制定、练习生成、作答批改和错题复习。通过分层记忆和任务记录保留学习进度，后续对话可继续使用已有资料和作答记录。

- **多 Agent 协作**　主 Agent 拆分学习任务，确定子任务依赖和工具权限。专业 Agent 按职责检索资料、出题和批改，通过任务交接记录传递原文、作答片段及执行结果。
- **上下文与资料定位**　结合当前附件、任务引用、历史对话及目录元数据筛选候选资料。用户按序号追问时，先解析上一轮回复中的编号，再核对当前目录，避免检索顺序变化导致引用错位。
- **评测与离线策略优化**　基于 Harbor 设计 25 道短任务和 25 道长任务的单、多 Agent 配对评测。另开发离线 RSI Harness，根据排序错例调整标题、标签等字段权重。使用 8 道合成开发题搜索策略，在另外 **8 道留出题中，首位命中由 3 道增至 5 道**。候选权重仅写入实验报告。

[任务交接](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/agent_core/task_handoff.py) · [Harbor 评测方案](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/learning_eval/PAIRED_HARBOR.md) · [RSI 实验记录](https://github.com/chenyeDestroyer/muelsyse-pet/blob/main/learning_eval/CATALOG_RSI.md)

### [MediaHarness](https://github.com/chenyeDestroyer/MediaHarness)｜多模态创作与任务调度平台

**技术栈**　Python、FastAPI、Deep Agents、SQLite、FFmpeg、GPT-SoVITS

面向音视频创作场景，支持素材分析、旁白与镜头编排、时间线检查及本地语音模型训练。将交互式编辑与耗时的推理、训练任务分开调度，支持查询进度、取消任务和恢复执行。

- **工具调用与写入防重**　以会话、对话轮次和工具调用编号识别重复请求。相同参数的写入请求复用已有回执，参数冲突时拒绝执行。只读查询遇到临时连接故障时按退避策略重试。
- **任务调度与恢复**　基于 SQLite 持久化任务队列，分别管理 CPU、GPU 执行槽。台本工作流按节点依赖组织逐句生成和音频合成，通过检查点记录已完成步骤。
- **故障注入测试**　在本机调度 100 个模拟任务，覆盖排队取消、运行中取消、首次执行失败和执行器崩溃。**98 个任务完成，2 个按计划取消**。其中 10 个首次执行失败的任务和 1 个执行器崩溃时中断的任务均在一次重试后完成。

[工作流设计](https://github.com/chenyeDestroyer/MediaHarness/blob/main/docs/ARCHITECTURE.md) · [工具调用测试](https://github.com/chenyeDestroyer/MediaHarness/blob/main/test_boundary.py) · [调度基准脚本](https://github.com/chenyeDestroyer/MediaHarness/blob/main/bench_scheduler.py)

## Java 后端项目

### [声绘 Sonora Studio](https://github.com/chenyeDestroyer/sonora-studio)｜多模态创作与积分交易平台

**技术栈**　Java、Spring Boot、MySQL、Redis、Lua、RocketMQ、Caffeine、XXL-JOB、JMeter

面向个人创作者，支持限量积分包抢购、模拟支付及积分消费。用户可选择模板和模型生成海报或中文配音，系统按作品管理积分扣减、任务执行与失败退款。

- **热点查询与缓存一致性**　使用 Caffeine 和 Redis 构建二级缓存，通过更新通知清理各实例的本地缓存，使用 Lua 校验回填版本。单机 JMeter 48 线程查询同一活动时，相较 Redis 单层缓存，**平均响应时间由 44.62 ms 降至 0.94 ms**。
- **并发抢购与订单防重**　Redis Lua 原子校验购买资格并预扣名额，RocketMQ 事务消息驱动异步建单。MySQL 按剩余库存条件扣减，通过用户与活动联合唯一索引防止重复下单。
- **超时关单与库存补偿**　通过延迟消息触发关单，XXL-JOB 定时补扫逾期订单。支付与关单均校验订单状态和截止时间，库存恢复与补偿事件在同一事务内提交，Redis 按原请求号去重。
- **压测与对账**　单机 JMeter 48 线程模拟 5,000 名独立用户抢购，下单接口受理吞吐为 **123.89 QPS，P95 为 508 ms**。压测结束时已建单 1,178 笔，约 54 秒后完成对账，最终生成 5,000 笔待支付订单，对应 5,000 名买家，MySQL 与 Redis 剩余库存均为 0。

[缓存实现](https://github.com/chenyeDestroyer/sonora-studio/blob/main/src/main/java/studio/catalog/Catalog.java) · [订单事务](https://github.com/chenyeDestroyer/sonora-studio/blob/main/src/main/java/studio/commerce/OrderLedger.java) · [压测脚本](https://github.com/chenyeDestroyer/sonora-studio/blob/main/acceptance/bench.py)
