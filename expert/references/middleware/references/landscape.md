# 中间件与基础设施组件地图

本文件是候选清单，不是推荐。按层列出职责、常见组件和引入信号；具体比较与决策树见 `selection-playbooks.md`。名称用于定位候选，选型前仍需核对项目版本、官方能力和当前价格。

## 分层总览

| 层 | 主要职责 | 常见候选 |
|---|---|---|
| 边缘 | 就近缓存、TLS/证书、WAF、静态托管、边缘函数 | CDN、WAF、静态托管、Edge Functions、图片/视频 CDN |
| 入口与流量 | HTTP 服务、反向代理、负载均衡、API 治理 | Nginx、Caddy、Apache、HAProxy、Envoy、Traefik、API 网关、云 LB |
| 前端与 BFF | 页面托管、请求编排、浏览器状态、实时交互 | SPA/SSR 托管、BFF、Next.js middleware、WebSocket/SSE、浏览器存储、特性开关 |
| 缓存 | 降低重复读取和数据库压力、共享状态 | 进程内缓存、Redis/Valkey、Memcached、Varnish、Nginx 缓存、CDN |
| 数据存储 | 持久化、查询、关系、搜索、分析 | PostgreSQL、MySQL/MariaDB、SQLite、MongoDB、Cassandra/ScyllaDB、Neo4j、Elasticsearch/OpenSearch、ClickHouse、对象存储、向量库 |
| 异步与任务 | 解耦、削峰、事件流、后台任务、工作流 | Kafka、RabbitMQ、RocketMQ、NATS、Pulsar、云队列、Celery、BullMQ、Temporal、Airflow |
| 身份与安全 | 登录、SSO、令牌、密钥、证书、WAF | Keycloak、Ory、Auth0/Okta、Vault、cloud KMS、cert-manager、ModSecurity/Coraza |
| 配置与协调 | 服务发现、动态配置、选主、协调 | etcd、Consul、ZooKeeper、Nacos、Apollo；Kubernetes 内置资源 |
| 可观测性 | 指标、日志、链路、错误、告警 | Prometheus、Grafana、VictoriaMetrics、Loki、ELK/OpenSearch、Jaeger、Tempo、OpenTelemetry、Sentry |
| 运行与交付 | 打包、部署、扩缩容、构建、基础设施管理 | Docker、Kubernetes、Nomad、Serverless/PaaS、GitHub Actions、GitLab CI、Argo CD、Flux、Terraform、Ansible、Harbor |

## 边缘与入口

### CDN、WAF 与静态托管

- **职责**：把静态内容或可缓存响应放到离用户更近的节点，终止部分 TLS，缓存/压缩/图片变换，过滤恶意流量。
- **候选**：Cloudflare、Akamai、AWS CloudFront、阿里云 CDN/OSS、自建 Nginx + Varnish（通常只在特定网络环境）。
- **引入信号**：用户分布跨地域、静态资源/媒体流量大、需要边缘缓存、DDoS/爬虫防护、需要降低源站带宽。
- **注意**：缓存键、`Cache-Control`/`Vary`、失效策略、私有内容隔离、回源保护和供应商配额/出网费。

### 反向代理与 Web 服务器

- Nginx：成熟的反向代理、静态文件、TLS 终止、压缩、限流、重写；事件驱动多 worker；生态和资料最多。
- Caddy：配置简单，自动 HTTPS 证书，适合单机/小中型服务和快速上线；复杂模块生态不如 Nginx。
- Apache HTTP Server：模块丰富、目录级配置和传统生态强；高并发模型通常不如事件驱动的 Nginx 轻量。
- OpenResty：Nginx + Lua，可在边缘做缓存、鉴权、灰度等逻辑；复杂逻辑会增加测试和故障排查成本。
- 引入信号：需要 TLS 终止、反代、静态资源、路径路由、同源入口或限流；多实例后端需要统一入口时。

### 负载均衡、API 网关与服务网格

- HAProxy：专注 L4/L7 负载均衡，性能强；常与 Nginx/Envoy 分工，负责 TCP/HTTP 分发。
- Envoy：云原生 L7 代理，动态配置、可观测性、mTLS 和流量治理能力强，常作为 Service Mesh 数据面。
- Traefik：面向容器/Kubernetes 的自动服务发现和路由，适合动态环境；复杂传统配置和团队熟悉度需评估。
- API 网关：Kong、Apache APISIX、Tyk、云 API Gateway；提供认证、限流、API key、插件、路由和生命周期管理。
- Service Mesh：Istio、Linkerd；为大量服务提供 mTLS、流量切分、重试/超时、可观测性，代价是控制面复杂度和资源开销。
- 引入信号：API 网关需要统一认证/配额/插件治理；Service Mesh 需要多服务间安全通信和流量治理；不要仅为“看起来微服务”而引入。

### BFF 与边缘函数

- BFF（Backend for Frontend）是应用层模式：为特定前端聚合、裁剪和编排 API；可以是独立服务，也可以是同一应用中的路由层。
- Edge Functions/Serverless：在 CDN 边缘或托管平台运行短时逻辑，适合鉴权重定向、A/B、响应头、轻量聚合；不适合长连接、重计算、强一致事务和依赖本地状态的逻辑。
- 判断：秘密、权限判定、数据库访问和长流程放服务端；边缘层只做低延迟、无状态、可快速失败的逻辑。

## 前端、浏览器与实时侧

### 页面与资源交付

- SPA：静态托管 + CDN 即可；需要 API 时直接调用后端或加 BFF。
- SSR/SSG：由框架服务/静态构建产物配合 CDN；注意缓存键、个性化内容和回源压力。
- 图片/视频：对象存储 + CDN + 图片变换/视频转码；避免把大媒体塞进数据库或应用服务器本地盘。

### 前端 middleware

- 框架型 middleware/proxy（如 Next.js middleware/proxy）适合轻量路由、鉴权重定向、CSP/响应头、实验分流。
- 不要把核心业务、长耗时数据库调用、密钥校验放在 middleware；权限最终在服务端/API 边界强制执行。
- 选择“边缘执行还是 Node/服务端执行”时比较运行环境限制、冷启动、依赖兼容和调试能力。

### 浏览器存储

| 需求 | 候选 | 边界 |
|---|---|---|
| 登录会话/凭据 | `HttpOnly`、`Secure`、`SameSite` Cookie | 防 XSS 读取；仍需 CSRF 防护；不要把令牌长期放 localStorage |
| 小型 UI 偏好 | localStorage / sessionStorage | 同步、字符串、小容量；XSS 可读，不能存敏感数据 |
| 较大结构化/离线数据 | IndexedDB | 异步、事务、容量较大；注意版本迁移和清理 |
| 静态资源离线缓存 | Cache Storage / Service Worker | 缓存更新和失效逻辑复杂，避免把用户卡在旧版本 |
| 跨标签同步 | BroadcastChannel / storage 事件 | 仅浏览器内协作，不是服务端状态同步 |

### 实时交互

- 轮询：实现最简单，适合低频状态；成本是延迟和无效请求。
- SSE：服务端单向推送、基于 HTTP、自动重连；适合通知、进度、行情等。
- WebSocket：双向长连接；适合聊天、协同、实时游戏；需要连接管理、鉴权续期、水平扩展和背压设计。
- 选择前明确方向（单向/双向）、频率、消息可靠性、连接规模、代理/负载均衡对长连接的支持。

### 其他前端组件

- 客户端数据缓存：TanStack Query、SWR、RTK Query 属于应用层库，需与服务端 Redis/CDN 缓存放一起设计。
- 客户端搜索：数据集小且静态时可用 MiniSearch/FlexSearch/Fuse.js；数据大、权限复杂或需要服务端过滤时用服务端搜索。
- 特性开关/实验：Unleash、LaunchDarkly、OpenFeature；避免把关键安全开关只放在客户端判断。
- 错误与性能监控：Sentry 等错误追踪、浏览器 RUM/Core Web Vitals 上报；与后端指标/日志使用同一请求关联标识。

## 缓存

- **进程内缓存**：Caffeine、Guava Cache、`lru-cache`、自建 Map；最快但只在单实例有效，重启丢失，难跨实例失效。适合小、热、可重建的数据。
- **Redis**：字符串/哈希/列表/集合/有序集合、TTL、原子命令、持久化可选、主从/哨兵/集群；适合会话、热点数据、计数器、排行榜、限流、轻量队列。
- **Valkey / KeyDB / Dragonfly**：Redis 协议兼容或近似兼容的替代品，分别面向开源治理、多线程吞吐等不同目标；使用前核对协议兼容、客户端和托管支持。
- **Memcached**：简单多线程内存 KV 缓存，适合纯缓存场景；不支持 Redis 的复杂结构和持久化。
- **HTTP/边缘缓存**：Nginx `proxy_cache`、Varnish、CDN；适合可缓存的公共响应，注意缓存键、私有数据、`Vary` 和失效。
- **引入信号**：重复读取造成数据库压力、p95 延迟高、跨实例共享会话/计数器。先量化命中率、TTL 和失效路径；如果只是单机小数据，进程内缓存或 CDN 可能已够。

## 数据存储

### 关系型数据库

- PostgreSQL：丰富类型（JSONB、数组、范围）、约束、事务、CTE、全文检索、扩展（PostGIS、pgvector）；默认优先考虑。
- MySQL/MariaDB：成熟生态、运维和托管选择多；注意引擎、字符集、时区和特有语法差异。
- SQLite：嵌入式、单机/边缘/测试和低运维场景；不适合多实例并发写或网络文件系统共享写。
- 引入信号：需要强事务、关系、约束、复杂查询或报表式事务；默认从关系型开始，除非访问模式证明不合适。

### NoSQL 与专用存储

- 文档库：MongoDB 等，适合嵌套文档、灵活字段和按文档访问；有跨文档事务、强关系或复杂 join 时慎用。
- 宽列：Cassandra、ScyllaDB、HBase；适合超大规模写入、已知查询模式和地域分布；运维和建模成本高。
- 图数据库：Neo4j、JanusGraph；适合多层关系遍历、路径和推荐；普通关系深度查询先用关系型。
- 时序库：InfluxDB、TimescaleDB、TDengine；适合指标、遥测、IoT 时间序列；注意基数、保留期和降采样。
- 搜索：Elasticsearch、OpenSearch、Meilisearch、Typesense、Solr；全文检索、分词、过滤和相关性排序。不是权威数据源，需设计同步、重建和一致性。
- OLAP/数仓：ClickHouse、Apache Doris、StarRocks、BigQuery、Snowflake；大宽表扫描、聚合报表和实时分析；不要把它放进在线事务主链路。
- 向量库：pgvector、Milvus、Qdrant、Weaviate、Chroma；语义检索/RAG；小规模先考虑 Postgres 扩展，大规模或高并发再评估专用服务。
- 对象存储：MinIO、Ceph、AWS S3、阿里云 OSS；图片/视频/附件/备份/数据湖；用不可变对象、生命周期和权限策略，不适合频繁小事务更新。
- 引入信号：只有明确的访问模式、规模、延迟或查询类型无法由关系型数据库和现有索引满足时，才引入专用存储。

## 异步、消息与任务

- **消息队列/事件流**：Kafka（分区、回放、事件流）、RabbitMQ（路由和任务分发）、RocketMQ、NATS（轻量消息）、Pulsar、云队列（SQS/SNS/PubSub）。
- **任务队列**：Celery、BullMQ、Sidekiq、RQ；负责把后台任务交给 worker 执行，通常依赖 Redis/RabbitMQ 等 broker。
- **工作流**：Temporal（持久化长流程/重试/状态机）、Airflow（数据管道/调度）、Prefect/Dagster（数据编排）；适合长时、可恢复、多步骤流程。
- **定时任务**：cron、systemd timer、Kubernetes CronJob；简单周期任务优先，不要为“每天跑一次脚本”引入 Kafka/工作流平台。
- **引入信号**：请求链路需要解耦、削峰、异步重试、扇出、事件驱动或长时任务。先明确投递语义（至少一次/至多一次）、顺序、保留期、重复处理、死信和幂等；不要用消息队列代替数据库。

## 身份、安全与密钥

- 身份认证/SSO：Keycloak（自建、协议全）、Ory、Casdoor、Auth0/Okta（托管）、云 IAM/Cognito；选择时看协议（OIDC/SAML）、多租户、MFA、审计、成本和迁移。
- 会话与令牌：服务端 session/cookie 易撤销；无状态 JWT 需设计过期、刷新、撤销和密钥轮换。敏感令牌优先 HttpOnly Cookie，而不是 localStorage。
- 密钥管理：HashiCorp Vault、云 KMS/Secrets Manager；证书：cert-manager、Let's Encrypt/ACME；WAF：Cloudflare WAF、ModSecurity/Coraza 等。
- 原则：不要自研密码学和认证协议；区分认证（你是谁）、授权（能做什么）、审计（做过什么）；WAF 不能替代应用层输入校验和权限控制。

## 配置、协调与服务发现

- etcd：强一致 KV，常用于 Kubernetes 和分布式协调；Consul：服务发现、健康检查、KV 和多数据中心；ZooKeeper：成熟协调服务，常被 Kafka 等系统使用。
- Nacos、Apollo：配置中心和部分服务发现能力，常见于 Java/微服务生态。
- **引入信号**：多实例动态配置、服务发现、选主或分布式协调；单应用用配置文件加环境变量通常足够。Kubernetes 项目先评估内置 Service/ConfigMap/Secret，避免重复控制面。

## 可观测性

- 指标：Prometheus、VictoriaMetrics、Grafana、云监控/Datadog；适合计数器、直方图、SLO、告警。
- 日志：Loki、ELK/OpenSearch、Fluent Bit/Fluentd、云日志；注意采集成本、保留期、敏感数据脱敏和高基数字段。
- 链路：Jaeger、Tempo、Zipkin、OpenTelemetry Collector；只有跨多个服务且需要定位调用链时才体现价值。
- 错误：Sentry 等错误追踪；前端和后端都应捕获并关联发布版本/请求。
- 引入信号：需要回答“发生了什么、何时开始、影响哪些请求、哪一跳慢”。先有基本错误追踪 + 结构化日志 + 核心指标，再扩展全链路追踪；避免只收集不使用。

## 运行、交付与基础设施

- 容器与编排：Docker/Docker Compose 适合单机和小组；Kubernetes 适合多服务、自动扩缩容、调度、发布策略和多团队治理；Nomad 是更轻量的替代选择。
- Serverless/PaaS：适合事件驱动、波动流量和快速交付；评估冷启动、执行时长、并发限制、私有网络、状态和供应商锁定。
- CI/CD：GitHub Actions、GitLab CI、Jenkins 负责构建/测试/发布；Argo CD、Flux 负责 GitOps 持续部署；Harbor 等保存镜像。
- 基础设施即代码：Terraform、Ansible 等；先有可重复环境，再谈多集群/多地域。
- **引入信号**：部署频率、实例数量、服务数量和团队协作复杂度达到手工部署难以稳定管理的程度。不要用 Kubernetes 解决“代码没有模块边界”或“团队没有部署流程”的问题。

## 常见组件关系速记

- CDN 在用户旁边，Nginx 通常在源站入口，API 网关更偏 API 治理，Service Mesh 在服务之间；它们可以组合，但不是同一层。
- Redis 是内存数据组件，消息队列是异步传输/缓冲组件；Redis Streams/PubSub 可做轻量场景，但不自动提供 Kafka/RabbitMQ 的持久化、消费组和运维语义。
- Elasticsearch 是搜索索引，ClickHouse 是分析引擎，PostgreSQL/MySQL 是在线事务主库；三者可以同步，但权威数据源只能有一个默认归属。
- 对象存储保存二进制，数据库保存元数据和索引；对象存储前面常加 CDN 和权限控制。
- 可观测性不是单一产品：指标、日志、链路、错误追踪各自回答不同问题，按排障需求组合。
