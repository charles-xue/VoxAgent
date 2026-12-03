# Java 控制面

负责发起通话、签发 LiveKit 房间 Token 和写入话术配置。Issue #2 将实现 `POST /api/calls/start`。

通话模块采用以下 DDD 分层约定。

| 包 | 职责 |
|---|---|
| `interfaces` | 接收 HTTP 请求，转换请求与响应，调用应用用例。 |
| `application` | 编排发起通话、结束通话等用例，定义用例所依赖的外部能力。 |
| `domain` | 定义通话聚合、状态机和状态转换规则。领域模型独立于 Spring、LiveKit SDK 和数据存储。 |
| `infrastructure` | 实现 LiveKit 调用以及 MySQL、Redis 等外部系统的适配。 |

仓库根目录的 `infra/` 管理容器运行环境。本模块的 `infrastructure` 负责应用代码与外部系统的交互。
