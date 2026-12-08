# Karat DevOps / Cloud Engineer 系统设计 11 题完整备考手册（大纲考点映射 + 中英逐句口语稿 + 极简速查表）

> **使用说明**：
> 1. **时间分配**：30 分钟共 5 道题，平均每题 **6 分钟**（你陈述 **2.5 分钟** + 面试官追问 **3.5 分钟**）。
> 2. **口语策略**：每篇英文均控制在 **180–210 词**，全部采用短句与清晰连接词（First / Second / Finally），避免长难句卡壳。
> 3. **得分秘诀**：**加粗的英文词汇**为 Karat 评分表（Rubric）核心关键词，开口时可重读，也可顺手敲在共享文本框里防听错。

---

## 一、 招聘大纲核心要求全景映射

你的考核大纲包含以下核心关键词，11 道题已实现 **100% 闭环覆盖**：
* **`manages cloud infrastructure` & Security**：Q1（K8s 出站安全）、Q8（零信任密钥与 IAM 身份）
* **`cloud hosting` & High Availability**：Q2（多区域容灾与 DNS）、Q10（弹性扩缩容与优雅下线）
* **`continuous integration, deployment` & `automates software delivery`**：Q6（CI/CD 提速与左移安全）、Q4（计费系统安全发布）
* **`automation infra as code`**：Q7（IaC 状态锁与防漂移）、Q3（不可变基础设施）
* **`monitoring of applications` & Troubleshooting**：Q5（Istio 微服务延迟排障）、Q11（SLO 告警设计与日志管道）
* **`platform-agnostic` & Data Tier**：Q9（云原生数据库零停机迁移与跨区复制）

---

## 二、 11 道高频系统设计题（大纲考点映射 + 题目 + 中英逐句对照稿）

### Question 1: Kubernetes Egress Traffic Policy（K8s 出站流量管控与审计）

* **对应大纲考点**：`manages cloud infrastructure`（云原生网络安全边界、流量治理与合规审计）。
* **核心考察点**：默认拒绝策略（Default-deny）、L7 域名级出口过滤、固定出口 IP 与审计日志告警。

**Problem Statement:**
> Your team runs a Kubernetes cluster that manages both internal services and public-facing APIs. Due to a recent security incident, you’ve been asked to design a system that restricts and audits outbound (egress) traffic from the cluster to external services.
> **What are some ways to enforce and monitor egress traffic policies in Kubernetes?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| To restrict and audit outbound traffic in Kubernetes, I will use a defense-in-depth approach across three layers. | 为了限制和审计 Kubernetes 中的出站流量，我将采用跨三个层面的纵深防御方案。 |
| **First**, at the network layer, I will apply a **default-deny NetworkPolicy** to all namespaces. | **首先**，在网络层，我将为所有命名空间应用**默认拒绝的网络策略（Default-deny NetworkPolicy）**。 |
| This blocks all unauthorized outbound connections by default, and we only whitelist specific internal pods or IP ranges. | 这会默认拦截所有未授权的出站连接，我们只对特定的内部 Pod 或 IP 网段放行白名单。 |
| **Second**, for external APIs that use dynamic IPs, IP-based rules are not enough. | **其次**，对于使用动态 IP 的外部 API，仅靠基于 IP 的规则是不够的。 |
| I will deploy an **Istio Egress Gateway** to route all external traffic through a central exit point. | 我将部署一个 **Istio 出口网关（Egress Gateway）**，让所有外部流量通过统一的中心出口路由。 |
| This allows us to enforce **Layer 7 FQDN filtering**, so pods can only access approved domain names. | 这使我们能够强制执行 **七层域名过滤（L7 FQDN filtering）**，从而让 Pod 只能访问获批的域名。 |
| We can also route this traffic through a **dedicated NAT Gateway** so external partners see a predictable static IP. | 我们还可以将这些流量路由通过**专用的 NAT 网关**，让外部合作方看到可预测的静态 IP。 |
| **Finally**, for auditing and monitoring, I will enable **VPC Flow Logs** and **Envoy Access Logs**. | **最后**，在审计和监控方面，我将启用 **VPC 流日志**和 **Envoy 访问日志**。 |
| We will stream these logs to a central SIEM system and set up **real-time alerts** whenever blocked or unusual egress traffic occurs. | 我们将这些日志实时传输到集中的安全分析系统（SIEM），并在出现被拦截或异常出站流量时触发**实时告警**。 |

---

### Question 2: Multi-Region Failover & DNS（多区域容灾与 DNS 缓存延迟）

* **对应大纲考点**：`cloud hosting` & `platform-agnostic`（跨云高可用架构、全球流量调度与故障自动切换）。
* **核心考察点**：指出 DNS TTL 缓存的局限性、Anycast 全球负载均衡、主动健康检查与熔断机制。

**Problem Statement:**
> We are running a critical customer-facing web application using a platform-agnostic cloud infrastructure. The app is deployed across multiple regions to improve availability and latency. Currently, traffic is routed to the nearest healthy region using a global load balancer. However, during a regional outage, some users are experiencing significant downtime due to DNS caching or delays in failover.
> **What are the potential issues with our current multi-region setup, and how could we improve failover behavior?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| The main issue with DNS-based failover is **DNS caching** across recursive resolvers, ISPs, and client browsers. | 基于 DNS 故障转移的主要问题在于递归解析器、运营商（ISP）和客户端浏览器中的 **DNS 缓存**。 |
| Even if we set a very low **DNS TTL** like 30 seconds, many clients ignore it and keep sending traffic to the dead region. | 即使我们将 **DNS TTL** 设置得很低（比如 30 秒），许多客户端仍会忽略它，继续向故障区域发送流量。 |
| Also, passive health checks take too long to detect partial failures. | 此外，被动健康检查在检测局部故障时耗时过长。 |
| To improve failover speed, I recommend three upgrades. | 为了提升故障转移速度，我建议进行三项升级。 |
| **First**, instead of relying only on DNS, we should put an **Anycast-based Global Load Balancer** or CDN in front of our regions. | **首先**，我们不应该仅依赖 DNS，而应在各个区域前端部署基于 **Anycast（任播）的全球负载均衡器**或 CDN。 |
| Anycast uses **BGP routing** to instantly shift traffic away from an unhealthy region at the network edge, without waiting for DNS updates. | Anycast 利用 **BGP 路由**在网络边缘瞬间将流量从不健康区域切走，无需等待 DNS 更新。 |
| **Second**, we should configure **active health checks** with short intervals from multiple global locations. | **其次**，我们应配置从多个全球节点发起的高频**主动健康检查（Active Health Checks）**。 |
| These checks should test deep application dependencies, not just a simple ping. | 这些检查应当测试深层的应用依赖项，而不仅仅是简单的 Ping 连通性。 |
| **Finally**, we can add client-side retry logic with **circuit breakers** and ensure our backend is stateless so users can seamlessly switch regions. | **最后**，我们可以在客户端加入带**熔断器（Circuit Breakers）**的重试逻辑，并确保后端是无状态的，从而让用户无缝切换区域。 |

---

### Question 3: Immutable Compute Strategy（不可变基础设施与零配置漂移）

* **对应大纲考点**：`automation infra as code` & `automates software delivery`（不可变基建、黄金镜像流水线与秒级安全回滚）。
* **核心考察点**：Golden Image 打包、IaC 声明式替换、蓝绿/滚动实例刷新、通过切换负载均衡目标组实现瞬间回滚。

**Problem Statement:**
> Your team deploys a customer-facing API using virtual machine instances behind a load balancer. Currently, when a new version is released, configuration management tools update the application in place on running instances. This has led to configuration drift, inconsistent environments, and difficult rollbacks.
> **How would you design the system to ensure consistency across environments, minimize deployment risk, and enable fast rollback if the new version fails?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| Updating running servers in place always causes **configuration drift**. To move to an immutable model, we must never modify servers after they are created. | 在运行中的服务器上直接原地更新必然导致**配置漂移**。要转向不可变模式，我们绝不能在服务器创建后再去修改它。 |
| **First**, to ensure consistency across environments, I will build an automated **Golden Image pipeline** using a tool like **Packer**. | **首先**，为了确保跨环境的一致性，我将使用 **Packer** 等工具构建自动化的**黄金镜像流水线（Golden Image pipeline）**。 |
| Every code change builds a new, self-contained VM image with all dependencies baked in, and we promote this exact same image from dev to staging and production. | 每次代码变更都会构建一个包含所有依赖的全新独立虚拟机镜像，我们将这同一个镜像从开发环境依次推广到预发和生产环境。 |
| **Second**, to minimize deployment risk, I will use **declarative IaC** like Terraform along with a **Blue/Green deployment** strategy. | **其次**，为了降低发布风险，我将结合**声明式基础设施即代码（Terraform）**与**蓝绿部署（Blue/Green deployment）**策略。 |
| We spin up a brand-new group of instances using the new image, run automated smoke tests on them, and then gradually shift load balancer traffic from the old Blue group to the new Green group. | 我们使用新镜像拉起一组全新的实例，对其运行自动化冒烟测试，然后将负载均衡器流量从旧的蓝色组逐步切换到新的绿色组。 |
| **Finally**, this design enables **instant rollback**. | **最后**，这种设计能够实现**瞬间回滚（Instant rollback）**。 |
| We keep the old Blue instances running for a short window after release. If error rates spike, we simply switch the load balancer target group back to the old version in seconds, then terminate the broken instances. | 发布后我们会将旧的蓝色实例保留一小段时间。如果错误率飙升，我们只需在几秒钟内将负载均衡目标组切回旧版本，然后销毁有问题的实例即可。 |

---

### Question 4: Safe Deployment Strategy for Billing（高危计费系统安全发布）

* **对应大纲考点**：`continuous integration, deployment`（高风险核心业务发布、影子流量验证、幂等性保障与自动回滚）。
* **核心考察点**：Shadow Traffic（影子流量对比算账）、Idempotency Keys（防重复扣费）、Canary 金丝雀灰度与业务指标自动回滚。

**Problem Statement:**
> We are deploying a new microservice that interacts with an existing billing system. Mistakes in the new service could lead to customer overcharges or lost transactions.
> **What deployment strategy would you use to minimize the risk of failure, and how would you validate that the deployment is safe in production?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| For a critical billing service, preventing duplicate charges or data loss is the top priority. I will combine **Shadow Traffic** with a **Canary deployment**. | 对于核心计费服务，防止重复扣费或数据丢失是最高优先级。我将把**影子流量（Shadow Traffic）**与**金丝雀发布（Canary deployment）**结合起来。 |
| **First**, before affecting real customers, I will use **Shadow Traffic** or a **Dark Launch**. | **首先**，在影响真实客户之前，我将使用**影子流量**或**暗发布（Dark Launch）**。 |
| The API gateway asynchronously mirrors live production requests to the new billing service, but we block it from actually charging cards or writing to the main database. | API 网关将实时生产请求异步镜像一份发给新的计费服务，但我们阻止它实际扣款或写入主数据库。 |
| We compare the calculated bills from the new service against the legacy system to verify 100% accuracy. | 我们将新服务计算出的账单结果与旧系统进行比对，以验证 100% 的准确性。 |
| **Second**, to protect transactions, we must enforce **Idempotency Keys** on all billing requests and wrap database updates in atomic transactions. | **其次**，为了保护交易安全，我们必须在所有计费请求上强制使用**幂等键（Idempotency Keys）**，并将数据库更新封装在原子事务中。 |
| **Finally**, once shadow validation passes, we roll out using a **Canary release**, starting with 1% of internal or low-risk traffic. | **最后**，一旦影子验证通过，我们采用**金丝雀发布**逐步上线，先从 1% 的内部或低风险流量开始。 |
| We monitor both technical metrics and **business metrics**, like payment success rate, and configure **automated rollback** if any anomaly is detected. | 我们同时监控技术指标和**业务指标**（如支付成功率），并配置**自动回滚**，一旦检测到任何异常立即回退。 |

---

### Question 5: Kubernetes + Istio Latency Troubleshooting（微服务网格延迟排障）

* **对应大纲考点**：`monitoring of applications`（分布式可观测性排障、指标/链路/日志关联分析、网格层性能瓶颈定位）。
* **核心考察点**：Golden Signals 缩小范围、Distributed Tracing 拆分应用与 Envoy Sidecar 耗时、排查 Retry Storm 与 CPU Throttling。

**Problem Statement:**
> Users are reporting increased latency for certain API calls. The system is composed of multiple microservices deployed in Kubernetes and connected through an Istio service mesh. You have access to logs, metrics, and distributed traces.
> **How would you troubleshoot the increased latency?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| When troubleshooting latency in Kubernetes and Istio, I follow a top-down approach using **metrics, traces, and logs** in order. | 在排查 Kubernetes 和 Istio 中的延迟问题时，我按照**指标（Metrics）、链路追踪（Traces）和日志（Logs）**的顺序采用自上而下的方法。 |
| **First**, I check high-level **metrics**—specifically the **Golden Signals**—to narrow down the blast radius. | **首先**，我检查顶层**指标**——特别是**四大黄金信号（Golden Signals）**——以缩小影响范围。 |
| I want to see if the slowdown affects all endpoints or just specific services, and whether it started after a recent deployment. | 我需要确认变慢是影响了所有接口还是仅限特定服务，以及是否始于最近的一次发布。 |
| **Second**, I inspect **distributed traces** using tools like Jaeger to break down the request path. | **其次**，我使用 Jaeger 等工具查看**分布式链路追踪**，以拆解请求路径。 |
| In Istio, traces show the exact time spent inside the application container versus the **Envoy sidecar proxy**. This tells me if the bottleneck is in our code, a slow database query, or the service mesh network layer. | 在 Istio 中，链路追踪能精确显示耗时是在应用容器内部，还是在 **Envoy 边车代理**中。这能告诉我瓶颈是在业务代码、慢数据库查询，还是服务网格网络层。 |
| **Finally**, I check **Envoy access logs** and pod metrics for common root causes. | **最后**，我检查 **Envoy 访问日志**和 Pod 指标，排查常见的根本原因。 |
| I look for **retry storms**, **connection pool exhaustion**, **Pod CPU throttling**, or slow **DNS resolution** inside the cluster. Once isolated, I can tune resource limits or circuit breaker settings. | 我会重点排查**重试风暴（Retry storms）**、**连接池耗尽**、**Pod CPU 限流（Throttling）**或集群内缓慢的 **DNS 解析**。一旦定位根因，我就可以调整资源限制或熔断器配置。 |

---

### Question 6: CI/CD Pipeline Optimization & Security（CI/CD 构建提速与左移安全）

* **对应大纲考点**：`automates software delivery processes` & `continuous integration`（构建性能优化、容器镜像瘦身与 DevSecOps 安全卡点）。
* **核心考察点**：Docker 多阶段构建、依赖与层缓存、并行测试、Shift-Left 安全扫描（密钥/SCA/Trivy）与不可变制品库。

**Problem Statement:**
> Your development team’s CI/CD pipeline takes over 45 minutes to build, test, and package a containerized microservice, slowing down feature releases. Additionally, security teams are concerned about vulnerable third-party dependencies and leaked secrets in container images.
> **How would you redesign the CI/CD pipeline to significantly reduce build times while enforcing automated security guardrails?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| To speed up a 45-minute pipeline while adding security checks, I will optimize the build process and enforce **Shift-Left security**. | 为了在增加安全检查的同时加速 45 分钟的流水线，我将优化构建流程并强制推行**左移安全（Shift-Left security）**。 |
| **First**, to cut down build times, I will implement **Docker multi-stage builds** and **layer caching**. | **首先**，为了缩短构建时间，我将实施 **Docker 多阶段构建**和**层缓存（Layer caching）**。 |
| By separating the build environment from a minimal runtime image, we reduce image size and upload times. I will also cache package dependencies and run unit tests and linters in **parallel stages** instead of sequentially. | 通过将构建环境与精简的运行时镜像分离，我们减小了镜像体积和上传时间。我还会缓存软件包依赖，并以**并行阶段（Parallel stages）**而非串行方式运行单元测试和代码检查。 |
| **Second**, to enforce security automatically, I will embed automated security gates directly into the CI workflow. | **其次**，为了自动强制执行安全规范，我将把自动化安全卡点直接嵌入 CI 工作流中。 |
| We will run **secret scanning** on every pull request to catch leaked API keys, **SCA tools** to flag vulnerable third-party libraries, and container image scanning using **Trivy** before pushing to the registry. | 我们将在每次 PR 时运行**密钥扫描**以拦截泄露的 API 密钥，使用 **SCA 工具**标记有漏洞的第三方库，并在推送到仓库前使用 **Trivy** 进行容器镜像扫描。 |
| **Finally**, we will sign approved images and store them in an **immutable artifact registry**, blocking any unsigned or critical-vulnerability images from deploying to production. | **最后**，我们将对通过检查的镜像进行签名，并存入**不可变制品库（Immutable artifact registry）**，阻止任何未签名或存在高危漏洞的镜像部署到生产环境。 |

---

### Question 7: IaC State Management & Drift Detection（IaC 状态并发安全与防漂移）

* **对应大纲考点**：`automation infra as code` & `manages cloud infrastructure`（多团队协作编排、状态锁、最小权限隔离与漂移治理）。
* **核心考察点**：Remote Backend + State Locking、模块化拆分缩小爆炸半径、GitOps PR 审批流、生产只读权限与定时漂移检测。

**Problem Statement:**
> Multiple engineering squads manage shared cloud infrastructure using Infrastructure as Code (IaC) tools. Recently, concurrent changes caused state file corruption, and manual hotfixes made directly in the cloud console by on-call engineers have caused infrastructure drift.
> **How would you structure your IaC workflow to prevent state conflicts, restrict manual changes, and detect/reconcile drift?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| Managing shared IaC across multiple teams requires strict state locking, automated workflows, and access controls. | 跨多个团队管理共享的 IaC 需要严格的状态锁定、自动化工作流以及访问控制。 |
| **First**, to prevent state corruption, I will move state files to a **remote backend** with **state locking** and encryption enabled. | **首先**，为了防止状态文件损坏，我将把状态文件迁移到启用了**状态锁定（State locking）**和加密的**远程后端（Remote backend）**。 |
| I will also split the monolithic state into smaller, **modular state files** by service and environment to reduce the blast radius and lock contention. | 我还会按服务和环境将庞大的单一状态拆分为更小的**模块化状态文件**，以缩小爆炸半径并减少锁竞争。 |
| **Second**, to standardize changes, I will enforce a **GitOps PR workflow**. | **其次**，为了规范变更流程，我将强制推行 **GitOps PR 工作流**。 |
| Engineers open a pull request, CI automatically runs a `plan` and posts the diff, and `apply` only runs automatically after peer approval. | 工程师提交 PR 后，CI 自动运行 `plan` 并贴出变更差异，只有在同行审批通过后才会自动执行 `apply`。 |
| **Finally**, to eliminate manual drift, I will revoke write permissions in the cloud console for humans in production, granting them **read-only IAM roles**. | **最后**，为了消除人工配置漂移，我将撤销人员在生产环境云控制台的写权限，仅授予他们**只读 IAM 角色**。 |
| Only the CI/CD service account can modify resources, and we will run **scheduled drift detection** jobs to alert the team if any manual emergency change occurs. | 只有 CI/CD 服务账号可以修改资源，同时我们还会运行**定时漂移检测任务（Scheduled drift detection）**，一旦发生任何紧急人工修改立即向团队告警。 |

---

### Question 8: Zero-Trust Secrets & Identity Management（云原生零信任密钥与动态轮换）

* **对应大纲考点**：`manages cloud infrastructure` & Security（消除静态凭证、工作负载身份联合与动态密钥轮换）。
* **核心考察点**：消除代码/环境变量中的硬编码密码、OIDC Workload Identity（如 IRSA）、Vault 集中托管与动态短期凭证。

**Problem Statement:**
> Your microservices running in a cloud container platform need to authenticate with managed databases and external payment APIs. Currently, static credentials are stored as plain environment variables or base64-encoded secrets in version control.
> **How would you redesign secret management and service authentication to eliminate static credentials and support automated rotation?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| Storing static credentials in code or plain environment variables is a major security risk. My goal is to **eliminate static credentials** completely. | 将静态凭证存储在代码或明文环境变量中是重大的安全隐患。我的目标是彻底**消除静态凭证（Eliminate static credentials）**。 |
| **First**, for cloud-native services, I will replace static access keys with **OIDC Workload Identity**, such as AWS IRSA. | **首先**，对于云原生服务，我将使用基于 **OIDC 的工作负载身份联合（Workload Identity）**（例如 AWS IRSA）来替代静态访问密钥。 |
| This binds a Kubernetes service account directly to a cloud IAM role, issuing short-lived, auto-renewing tokens without storing any keys on disk. | 这将 Kubernetes 服务账号直接绑定到云 IAM 角色，签发短期且自动续期的令牌，无需在磁盘上存储任何密钥。 |
| **Second**, for external payment APIs and databases, I will introduce a centralized **Secrets Manager** or **HashiCorp Vault**. | **其次**，对于外部支付 API 和数据库，我将引入集中式的**密钥管理器（Secrets Manager）**或 **HashiCorp Vault**。 |
| Applications fetch secrets dynamically at runtime over TLS, or through a sidecar injector, rather than reading them from Git. | 应用程序在运行时通过 TLS 或边车注入器动态获取密钥，而不是从 Git 仓库中读取。 |
| **Finally**, I will enable **dynamic database secrets** and **automated rotation**. | **最后**，我将启用**动态数据库密钥（Dynamic database secrets）**和**自动轮换（Automated rotation）**。 |
| Vault generates temporary, unique database credentials per pod with a short TTL, and automatically rotates API keys every 30 days with full audit logging. | Vault 为每个 Pod 生成带有短 TTL 的临时唯一数据库凭证，并每隔 30 天自动轮换 API 密钥，同时保留完整的审计日志。 |

---

### Question 9: Zero-Downtime Database Migration & Multi-Region Data（数据库零停机迁移与跨区复制）

* **对应大纲考点**：`platform-agnostic` & `manages cloud infrastructure`（有状态数据层高可用、零停机迁移与 RPO/RTO 权衡）。
* **核心考察点**：CDC 增量同步、数据一致性校验（Checksum/Shadow Read）、切流后保留反向复制（Reverse Replication）、同步与异步复制权衡。

**Problem Statement:**
> You need to migrate a critical, high-throughput relational database to a new cloud-managed database cluster with a slightly updated schema, while keeping downtime near zero. Additionally, your application requires cross-region disaster recovery without losing committed transactions.
> **How would you execute the migration safely and design the data replication strategy?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| Migrating a high-throughput database with near-zero downtime requires continuous data synchronization and a safe fallback plan. | 在近乎零停机的情况下迁移高吞吐量数据库，需要持续的数据同步和安全的回退方案。 |
| **First**, I will use **Change Data Capture (CDC)** tools to replicate data from the old database to the new cluster. | **首先**，我将使用**变更数据捕获（CDC）**工具将数据从旧数据库复制到新集群。 |
| We take an initial snapshot and stream ongoing transaction logs in real time, applying any schema transformations along the way. | 我们先获取初始全量快照，然后实时流式传输持续产生的事务日志，并在传输过程中应用数据结构（Schema）转换。 |
| **Second**, before switching traffic, we run **data validation** using row checksums and **shadow reads** to confirm both databases are 100% consistent. | **其次**，在切换流量之前，我们使用行校验和（Checksums）和**影子读（Shadow reads）**运行**数据一致性校验**，确认两个数据库 100% 一致。 |
| During cutover, we briefly pause writes for a few seconds, let CDC drain the final lag, and point the application to the new database. We also keep **reverse replication** active to the old database for instant rollback. | 在切流期间，我们短暂暂停写入几秒钟，让 CDC 追平最后的延迟，然后将应用指向新数据库。我们还会保持向旧数据库的**反向复制（Reverse replication）**，以便随时瞬间回滚。 |
| **Finally**, for cross-region disaster recovery with zero data loss, we must balance the trade-off between **synchronous and asynchronous replication**. | **最后**，为了实现零数据丢失的跨区域容灾，我们必须权衡**同步复制与异步复制**。 |
| To guarantee **RPO equals zero**, we use **synchronous replication** across nearby availability zones, and pair it with cross-region log shipping where latency permits. | 为了保证 **RPO 等于零（零数据丢失）**，我们在邻近的可用区之间使用**同步复制**，并在网络延迟允许的情况下结合跨区域日志传输。 |

---

### Question 10: Auto-Scaling & Traffic Spikes（突发流量弹性扩缩容与优雅下线）

* **对应大纲考点**：`cloud hosting`（云资源弹性调度、应对冷启动延迟与零中断缩容）。
* **核心考察点**：HPA + Karpenter/Cluster Autoscaler、基于自定义业务指标（RPS/队列深度）扩容、定时预热与优雅下线（Graceful Shutdown + PDB）。

**Problem Statement:**
> Your containerized web service experiences sudden, massive traffic spikes during flash sales. Currently, reactive CPU-based auto-scaling is too slow, causing request timeouts while new pods and nodes start up. Furthermore, scaling down sometimes drops active user requests.
> **How would you design the scaling and lifecycle strategy to handle sudden spikes smoothly without dropping traffic?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| Relying only on reactive CPU scaling is often too slow for flash sales because provisioning new nodes and warming up containers takes time. | 仅依赖被动的 CPU 扩容在秒杀活动中往往太慢，因为调配新节点和预热容器都需要时间。 |
| **First**, I will upgrade our scaling triggers to use **custom metrics** instead of just CPU. | **首先**，我将升级扩容触发器，使用**自定义业务指标（Custom metrics）**而不仅仅是 CPU。 |
| Using **KEDA** with **Horizontal Pod Autoscaler (HPA)**, we can scale immediately based on incoming **requests per second (RPS)** or message queue depth, which react much faster than CPU utilization. | 通过结合 **KEDA** 与 **HPA（水平 Pod 自动扩缩器）**，我们可以根据每秒请求数（RPS）或消息队列深度立即扩容，这比 CPU 利用率的反应快得多。 |
| **Second**, to eliminate cold-start delays, I will use **Karpenter** for fast node provisioning and configure **scheduled pre-warming** before known sales events, keeping a warm buffer of spare capacity. | **其次**，为了消除冷启动延迟，我将使用 **Karpenter** 实现极速节点调配，并在已知的促销活动前配置**定时预热（Scheduled pre-warming）**，保留一定的备用容量缓冲池。 |
| **Finally**, to prevent dropped requests during scale-down, I will implement **graceful shutdown** and **Pod Disruption Budgets (PDB)**. | **最后**，为了防止缩容时丢失正在处理的请求，我将实施**优雅下线（Graceful shutdown）**和 **Pod 中断预算（PDB）**。 |
| We add a `preStop` lifecycle hook so pods stop accepting new traffic from the load balancer and finish draining active connections before terminating. | 我们添加 `preStop` 生命周期钩子，使 Pod 在终止前先停止接收来自负载均衡器的新流量，并处理完所有活跃连接。 |

---

### Question 11: Large-Scale Monitoring & Alerting Pipeline（大规模监控告警与日志管道）

* **对应大纲考点**：`monitoring of applications`（可观测性架构设计、消除告警疲劳与高并发日志缓冲管道）。
* **核心考察点**：Four Golden Signals + SLO Burn Rate 告警（防告警疲劳）、解耦日志管道（Fluent Bit -> Kafka 削峰 -> 存储）与冷热分层归档。

**Problem Statement:**
> As your cloud infrastructure scales to hundreds of microservices, on-call engineers are suffering from alert fatigue caused by noisy infrastructure alerts. At the same time, sudden traffic surges overwhelm your logging backend, causing dropped logs during incidents.
> **How would you redesign the observability and alerting architecture to eliminate alert noise and ensure reliable log ingestion?**

| 英文口语稿（约 2.5 分钟） | 中文逐句对照 |
| :--- | :--- |
| To fix alert fatigue and log loss at scale, we need symptom-based alerting and a decoupled ingestion pipeline. | 要解决大规模场景下的告警疲劳和日志丢失，我们需要基于症状的告警机制和解耦的日志采集管道。 |
| **First**, to eliminate alert noise, I will shift from alerting on raw infrastructure metrics to alerting on **SLOs and Error Budgets**. | **首先**，为了消除告警噪音，我将把告警重心从底层基础设施指标转向基于 **SLO（服务等级目标）和错误预算（Error Budgets）**的告警。 |
| Instead of waking engineers up for a temporary CPU spike, we page on-call only when user-facing **Golden Signals**—like latency or error rate—violate our **SLO burn rate**. We also use alert grouping and deduplication to prevent alert storms. | 与其因为短暂的 CPU 飙升半夜叫醒工程师，我们只在面向用户的**黄金信号**（如延迟或错误率）触及 **SLO 消耗速率**时才触发寻呼告警。我们还会使用告警分组和去重来防止告警风暴。 |
| **Second**, to prevent dropped logs during traffic surges, I will build a **decoupled logging pipeline**. | **其次**，为了防止流量激增时丢失日志，我将构建一个**解耦的日志管道（Decoupled logging pipeline）**。 |
| Lightweight agents like **Fluent Bit** forward logs to a durable message buffer like **Kafka** before indexing them into **Elasticsearch or Loki**. Kafka absorbs traffic spikes safely if the storage backend slows down. | 像 **Fluent Bit** 这样的轻量级代理先将日志转发到 **Kafka** 等持久化消息缓冲队列，然后再写入 **Elasticsearch 或 Loki**。如果存储后端变慢，Kafka 可以安全地吸收流量洪峰。 |
| **Finally**, I will implement **log tiering and retention policies**, keeping recent logs in hot storage for fast search and archiving older logs to cheap object storage for compliance. | **最后**，我将实施**日志分层与保留策略（Log tiering and retention）**，将近期日志保存在热存储中以便快速检索，并将旧日志归档到低成本的对象存储中以满足合规要求。 |

---

## 三、 考前 1 分钟速览：极简英文关键词速查表

> **口语卡壳万能串词句式**：
> *"To handle this, I focus on three areas. **First**, [关键词1] to solve... **Second**, [关键词2] to ensure... **Finally**, for monitoring and safety, I add [关键词3]."*

| 题号与核心场景 | 对应大纲考点 | 必说英文得分关键词（直接命中 Rubric） | 中文记忆逻辑 |
| :--- | :--- | :--- | :--- |
| **1. K8s Egress 流量管控** | `manages cloud infra` (Security) | • **Default-deny NetworkPolicy** (L3/L4)<br>• **Istio Egress Gateway** (L7 FQDN filtering)<br>• **Dedicated NAT Gateway** (static outbound IP)<br>• **VPC Flow Logs & Envoy Access Logs** | 先默认全拒，再用网关按域名放行，最后留存流量日志审计。 |
| **2. 多区域容灾与 DNS** | `cloud hosting` / `platform-agnostic` | • **DNS TTL caching** (clients/ISPs ignore short TTL)<br>• **Global Load Balancer with Anycast IP** (BGP routing)<br>• **Active Health Checks** (deep dependencies)<br>• **Circuit breakers** & stateless backend | 指出 DNS 缓存不可控，改用 Anycast 全球负载均衡实现秒级切流。 |
| **3. 不可变基础设施** | `automation infra as code` | • **Golden Image pipeline** (e.g., Packer)<br>• **Declarative IaC** (e.g., Terraform)<br>• **Blue/Green deployment** (smoke tests)<br>• **Instant rollback** (switch load balancer target) | 禁止在线修改机器，每次发版打包新镜像替换旧实例，回滚只切流量。 |
| **4. 计费系统安全发布** | `continuous delivery` | • **Shadow Traffic / Dark Launch** (compare bills)<br>• **Idempotency keys** (prevent duplicate charges)<br>• **Canary release** (1% -> 10% -> 100%)<br>• **Automated rollback** (business & error metrics) | 先用影子流量对比算账结果，再用金丝雀小流量灰度，加幂等防重。 |
| **5. K8s + Istio 延迟排障** | `monitoring of applications` | • **Golden Signals / Metrics** (blast radius)<br>• **Distributed Tracing** (app vs. Envoy sidecar)<br>• **Retry storm & Connection pool exhaustion**<br>• **Pod CPU throttling & DNS resolution** | 先看指标缩范围，再用链路追踪区分代码还是代理耗时，查重试与限流。 |
| **6. CI/CD 提速与安全** | `continuous integration` | • **Multi-stage Docker builds** & **Layer caching**<br>• **Parallel test execution**<br>• **Shift-left security** (Secret scan, SCA, Trivy)<br>• **Immutable artifact registry** (signed images) | 缓存+并行+多阶段构建提速，流水线左移加入密钥和镜像漏洞扫描。 |
| **7. IaC 状态与防漂移** | `automation infra as code` | • **Remote Backend with State Locking**<br>• **Modular state isolation** (blast radius)<br>• **GitOps PR workflow** (auto `plan` & approval `apply`)<br>• **Read-only console IAM** & **Scheduled drift detection** | 远程加锁防并发，拆小状态文件，禁用人工改线上，定时检测漂移。 |
| **8. 零信任密钥与认证** | `manages cloud infra` (Security) | • **Eliminate static credentials**<br>• **OIDC Workload Identity** (e.g., IRSA)<br>• **Centralized Secrets Manager / Vault**<br>• **Dynamic database secrets** & **Automated rotation** | 用工作负载身份联合替代静态密钥，数据库用动态短期凭证并自动轮换。 |
| **9. 数据库零停机迁移** | `platform-agnostic` (Data Tier) | • **Change Data Capture (CDC)** (continuous sync)<br>• **Data validation** (checksums & shadow reads)<br>• **Cutover with reverse replication** (rollback)<br>• **Sync vs. Async replication** (RPO=0 trade-off) | CDC 增量同步 + 数据一致性校验后切流，保留反向同步，权衡同步/异步复制。 |
| **10. 突发流量扩缩容** | `cloud hosting` (Scaling) | • **Custom metrics scaling** (KEDA + HPA, RPS/queue)<br>• **Karpenter** & **Scheduled pre-warming**<br>• **Graceful shutdown** (`preStop` hook, drain connections)<br>• **Pod Disruption Budget (PDB)** | 按业务请求量提前扩缩容，活动前定时预热，下线前排空连接防断流。 |
| **11. 监控告警与日志管道** | `monitoring of applications` | • **SLO & Error Budget alerting** (prevent alert fatigue)<br>• **Alert grouping & deduplication**<br>• **Decoupled logging pipeline** (Fluent Bit -> Kafka -> Loki/ES)<br>• **Log tiering & retention policies** | 按 SLO 消耗速率告警防噪音，日志走 Kafka 削峰防丢失，冷热分层省成本。 |
