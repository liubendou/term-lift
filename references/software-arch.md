# 软件工程与架构领域参考卡（software-arch）

> 适用场景：代码重构、架构拆解、API/数据契约设计、并发性能优化、故障排查。  
> **语言对齐**：中文协作默认用「中文术语（English Term）」；给代码生成模型贴英文提示词时可直接使用英文锚点词。  
> **明禁空词**：严禁使用`高内聚低耦合`、`优雅`、`最佳实践`、`健壮/鲁棒`、`代码整洁`、`可扩展`等无约束空词，一律落到下方可验证机制。

## 术语映射表

| 控制维度 | 常见白话 | 高杠杆锚点词（中+英） | 套路/易混雷区 |
| --- | --- | --- | --- |
| 解耦可测 | 改一处就炸、没法单测 | 依赖注入（Dependency Injection）、纯函数（Pure Function）、接口隔离（Interface Segregation）、表驱动测试（Table-Driven Tests）、接缝/隔离边界（Seam / Adapter） | 忌空喊“模块化/高内聚低耦合”；先隔离 I/O 副作用再谈抽象，忌过度设计三层接口 |
| 解耦可测 | 逻辑全塞一个大函数 | 单一职责（SRP）、守卫子句（Guard Clause / Early Return）、提取领域服务（Domain Service）、显式状态机（Explicit State Machine） | 忌把 100 行顺序逻辑机械拆成 10 个一次性私有函数，破坏局部可读性 |
| API/数据边界 | 前后端/模块扯皮 | 显式类型契约（Schema Contract / Zod / Pydantic / Protobuf）、向后兼容（Backward Compatibility）、错误码枚举（Typed Error / Discriminated Union）、分页游标（Cursor Pagination） | 忌混淆 `PATCH`（部分更新）与 `PUT`（全量替换）；忌在边界吞掉异常返回空对象 |
| 并发性能 | 一多就卡、怕撞车 | 幂等键（Idempotency Key）、乐观锁（Optimistic Locking）、背压（Backpressure）、有界队列（Bounded Queue）、连接池（Connection Pool）、批量查询/消除 N+1（Batching / Eliminate N+1） | 忌未做基准分析（Profiling）就盲目加锁/加缓存；高竞争场景勿把自旋当优化 |
| 容错一致性 | 网络抖动就挂、数据对不上 | 超时与带抖动指数退避（Timeout + Exponential Backoff with Jitter）、熔断器（Circuit Breaker）、事务性发件箱（Transactional Outbox）、最终一致性（Eventual Consistency） | 忌“无限重试”引发雪崩；跨服务写入勿假设本地 ACID 事务仍生效 |
| 排错调试 | 莫名报错、找不着原因 | 最小复现（Minimal Reproducible Example, MRE）、二分定位（Bisect / `git bisect`）、根因分析（Root Cause Analysis, RCA）、分布式追踪（Trace ID / Correlation ID）、结构化日志（Structured Logging） | 忌只改表象（如盲加 `try/catch` 或 `sleep`）；忌无假设地盲改多处代码 |
| 重构演进 | 老代码不敢动 | 特性测试锁定现状（Characterization Test）、绞杀者模式（Strangler Fig Pattern）、扩展-收缩迁移（Expand-Contract Migration）、功能开关（Feature Flag） | 忌把“改结构”和“改行为”混进同一提交；删旧列前须先双写切读 |
| 安全边界 | 怕被乱传参数搞崩 | 参数化查询（Parameterized Query）、白名单校验（Allowlist Validation）、最小权限（Least Privilege）、速率限制（Rate Limiting） | 忌靠黑名单正则防注入；忌把前端校验当服务端安全边界 |

## 空词禁用替换速查

- `高内聚低耦合` → `纯函数抽离计算 + 依赖注入隔离 I/O`
- `写得优雅一点` → `守卫子句减少嵌套 + 显式错误类型 + 无重复状态`
- `按最佳实践做` → `先补特性测试 + 明确边界 Schema + 单一改动粒度`
- `更健壮` → `入参白名单校验 + 超时退避 + 明确降级返回`

## 精炼示例（Before / After）

- **Before**：“这段订单代码太乱了，帮我重构得高内聚低耦合、优雅好测一点。”
- **术语对照**：
  - 高内聚低耦合 → `纯函数（Pure Function）` + `依赖注入（Dependency Injection）`
  - 优雅 → `守卫子句（Guard Clause）` + `显式状态/错误枚举（Typed Error）`
  - 好测 → `特性测试（Characterization Test）` + `表驱动测试（Table-Driven Tests）`
- **After**：“请先不改变现有外部行为，分步重构这段订单处理逻辑：1) 先补 **特性测试（Characterization Test）** 锁定当前主路径与异常分支；2) 将价格/状态计算抽为无副作用的 **纯函数（Pure Function）**，通过 **依赖注入（Dependency Injection）** 隔离数据库与支付接口 `[可换：若为脚本可改用显式参数传递]`；3) 用 **守卫子句（Guard Clause）** 压平深层嵌套，并以 **显式错误枚举（Typed Error）** 替代字符串报错；4) 最后为计算逻辑补 **表驱动测试（Table-Driven Tests）**，保持每次改动职责单一、不新增无关抽象。”
