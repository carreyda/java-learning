---
name: analyze-system
description: 分析 Java 微服务项目的系统全局（L0 层）：服务清单、技术栈、注册中心/配置中心/网关/MQ 等基础设施、服务间调用关系、公共模块、鉴权方案、部署方式，并产出带 Mermaid 图和前端对照的文档。当用户想了解整个项目/仓库的全貌、接手一个存量后端项目、问"这个项目有哪些服务/用了什么技术栈/整体架构是什么/服务之间怎么调用"，或要求生成项目概览、架构文档时，务必使用本 skill，即使用户没有明确说"L0"或"系统分析"。只做系统级概览，不深入单个服务的内部实现（那是 analyze-service 的职责）。
---

# analyze-system：L0 系统全局分析

## 目标

让读者（一个有 5 年经验的 **Vue 前端开发者**，正在转 Java 后端）在 30 分钟内建立对整个微服务系统的**地图式认知**：

- 有哪些服务，各自负责什么
- 用了哪些基础设施（注册中心、网关、MQ 等）
- 服务之间怎么通信
- 请求从进来到处理完走哪条路
- 哪些地方和前端世界对应，哪些地方**不对应**

产出是写入仓库的 Markdown 文档，供后续 skill（`analyze-service` / `analyze-db` / `analyze-chain`）作为上下文复用。

## 硬性规则（先读这里）

1. **只读，不改动任何代码和配置。** 本 skill 只允许读文件、搜索、执行只读命令（`git log`、`ls`、`tree` 等）。禁止启动服务、禁止连接数据库、禁止修改文件（除产出文档外）。
2. **每个结论必须标注证据**：
   - `[已确认 @path/to/file:行号]`：在代码/配置中直接看到
   - `[推测，待验证]`：根据命名、依赖、目录结构推断，没有直接证据
   - 找不到就写 `[未发现]`，**不要编造**。
3. **版本号、端口、服务名必须来自文件**（`pom.xml`、`application*.yml`、`bootstrap.yml` 等），不能凭印象写。
4. **只做 L0**：每个服务只写到"职责、技术栈、对外暴露什么、依赖谁"。不要展开 Controller 细节、Service 逻辑、表结构。
5. **遇到用户不懂的技术（如注册中心）要探索出来**：用户明确表示不清楚项目用了哪套注册中心/RPC，需要你通过依赖和配置自己判断，并在文档里用通俗语言解释它是什么。

## 执行步骤

### Step 1：确定范围与基本信息

1. 确认仓库根目录，运行 `git rev-parse --short HEAD` 和 `git log -1 --format=%cd` 记录 commit 和日期（用于文档头）。
2. 判断仓库结构：多 module（Maven 聚合/Gradle 多项目）还是多仓库？看根目录 `pom.xml` 的 `<modules>` 或 `settings.gradle`。
3. 列出所有一级模块，区分：**业务服务**、**网关**、**公共库（common/api/core）**、**其他（脚本、文档、前端等）**。

### Step 2：识别技术栈与版本

读取根 `pom.xml`（或 `build.gradle`）及各服务的 `pom.xml`，记录：

- JDK 版本、Spring Boot 版本、Spring Cloud / Spring Cloud Alibaba 版本
- ORM：MyBatis / MyBatis-Plus / JPA
- 数据库驱动、连接池
- 缓存：Redis 客户端（Lettuce/Jedis/Redisson）
- 消息队列：RabbitMQ / Kafka / RocketMQ
- 其他关键依赖：鉴权（Spring Security / Shiro / JWT 库）、定时任务（XXL-Job / Quartz）、分布式事务（Seata）、限流熔断（Sentinel / Resilience4j）、文档（Swagger/Knife4j）

### Step 3：探索基础设施（重点：用户不确定的部分）

按下表**逐项探测**，探测方法是看依赖 + 配置文件 + 注解，三者交叉验证：

| 基础设施             | 依赖线索（pom）                                            | 配置线索（yml）               | 代码线索（注解/类）                                             |
| -------------------- | ---------------------------------------------------------- | ----------------------------- | --------------------------------------------------------------- |
| Nacos 注册/配置中心  | `spring-cloud-starter-alibaba-nacos-discovery` / `-config` | `spring.cloud.nacos.*`        | `@EnableDiscoveryClient`                                        |
| Eureka 注册中心      | `spring-cloud-starter-netflix-eureka-*`                    | `eureka.client.*`             | `@EnableEurekaClient` / `@EnableEurekaServer`                   |
| Consul / Zookeeper   | `spring-cloud-starter-consul-*` / `-zookeeper-*`           | `spring.cloud.consul.*`       | —                                                               |
| Spring Cloud Config  | `spring-cloud-config-*`                                    | `spring.cloud.config.*`       | —                                                               |
| Spring Cloud Gateway | `spring-cloud-starter-gateway`                             | `spring.cloud.gateway.routes` | `GlobalFilter`                                                  |
| Zuul 网关            | `spring-cloud-starter-netflix-zuul`                        | `zuul.routes.*`               | `@EnableZuulProxy`                                              |
| OpenFeign            | `spring-cloud-starter-openfeign`                           | `feign.*`                     | `@FeignClient`、`@EnableFeignClients`                           |
| Dubbo                | `dubbo-spring-boot-starter`                                | `dubbo.*`                     | `@DubboService`、`@DubboReference`                              |
| Seata                | `seata-spring-boot-starter`                                | `seata.*`                     | `@GlobalTransactional`                                          |
| Sentinel             | `sentinel` 相关                                            | `spring.cloud.sentinel.*`     | `@SentinelResource`                                             |
| MQ                   | `spring-rabbit` / `kafka` / `rocketmq`                     | `spring.rabbitmq.*` 等        | `@RabbitListener`、`@KafkaListener`、`@RocketMQMessageListener` |
| 定时任务             | `xxl-job-core` / `quartz`                                  | `xxl.job.*`                   | `@XxlJob`、`@Scheduled`                                         |

对每一项给出结论：**用了 / 没用 / 不确定**，并附证据。对"用了"的项，用一两句**通俗语言**解释它在系统里干什么。

> 如果发现的技术不在上表，照样记录，并简要说明它是什么。

### Step 4：梳理服务清单

对每个业务服务，记录一张卡片（只到 L0 深度）：

```
### <服务名>
- 职责：一句话（依据：模块名、包名、主要 Controller 名；推断则标 [推测]）
- 端口 / 应用名：spring.application.name、server.port
- 独有依赖：和其他服务不同的关键依赖
- 对外暴露：是否有 Controller（REST）/ @DubboService / MQ 消费
- 依赖的其他服务：@FeignClient / @DubboReference 指向谁
- 使用的数据库 / 缓存：配置里的 datasource、redis（只记名称/库名，不记密码）
```

### Step 5：梳理服务间通信

1. 搜索所有 `@FeignClient`（或 `@DubboReference`），建立"调用方 → 被调用方"表格。
2. 搜索 MQ 的生产者（`RabbitTemplate.send` / `KafkaTemplate.send` / `rocketMQTemplate.send`）和消费者（`@RabbitListener` 等），建立"Topic/Queue → 生产者 → 消费者"表格。
3. 区分**同步调用**（Feign/Dubbo）和**异步通信**（MQ），说明各自用在哪类场景。

### Step 6：梳理公共模块与横切能力

重点查找并记录位置：

- 公共库模块里有什么（统一返回体、枚举、工具类、公共 DTO、公共配置）
- **统一返回体**：类名、字段（如 `code/msg/data`）
- **全局异常处理**：`@RestControllerAdvice` 所在位置
- **鉴权**：在网关做、在服务里做、还是两者都有？Token 形式（JWT / Session）、校验位置（Filter / Interceptor / Spring Security）
- **跨服务传递用户信息**的方式（Header、ThreadLocal、Feign 拦截器）
- **日志、链路追踪**：Sleuth / SkyWalking / MDC

### Step 7：部署与运行方式

查找 `Dockerfile`、`docker-compose.yml`、`Jenkinsfile`、`.gitlab-ci.yml`、`k8s/`、`deploy/`、shell 脚本，记录：构建方式、镜像、部署目标、环境区分（dev/test/prod 配置如何切换）。找不到就写 `[未发现]`。

### Step 8：画图（Mermaid）

写入文档中的 ```mermaid 代码块。至少包含：

1. **服务依赖图**（`flowchart LR`）：服务 → 服务（Feign/Dubbo 实线，MQ 虚线并标注 Topic）
2. **请求入口流程图**（`flowchart TD`）：客户端 → 网关（鉴权/路由）→ 服务 → 数据库/缓存/MQ
3. **基础设施全景图**（`flowchart TB`）：各服务与注册中心、配置中心、MQ、Redis、MySQL 的关系

图中的每条线必须对应前面表格里 `[已确认]` 的证据；推测的连线用虚线并在图下注明。

### Step 9：前端视角对照

读取 `../_shared/analogy/system.md`，**只挑选本项目实际用到的技术**逐条对照。每条必须包含三部分：

- **像什么**：对应的前端概念
- **为什么像**：通俗解释共同点
- **哪里不像**：类比失效的地方（必须写，避免误导）

对照要**通俗、详细**：假设读者没接触过微服务，先用一句大白话解释后端概念，再做类比。

### Step 10：写文档并自检

写入 `docs/ai/L0-system/` 目录（不存在则创建）：

- `overview.md`：主文档（结构见下）
- 如果对照内容很长，可拆出 `frontend-compare.md`，并在主文档里链接

自检清单（写完逐项过一遍）：

- [ ] 每个结论都有 `[已确认]` / `[推测]` / `[未发现]` 标注
- [ ] 版本号、端口都能在文件中找到
- [ ] 没有写任何密码、密钥、Token、内网 IP 等敏感信息
- [ ] Mermaid 语法正确，连线与表格一致
- [ ] 前端对照每条都有"哪里不像"
- [ ] 没有展开到单个服务内部实现
- [ ] 文档末尾列出了"待确认问题"

## 输出文档结构（overview.md）

```markdown
# 系统全局概览（L0）

> 分析日期：YYYY-MM-DD ｜ commit：<hash> ｜ 范围：整个仓库（L0，不含服务内部细节）

## 1. 一页纸总结

（5~8 行大白话：这个系统是干什么的、几个服务、核心技术栈、最值得先关注的点）

## 2. 技术栈与版本

（表格）

## 3. 基础设施探测结果

（表格：组件 / 是否使用 / 证据 / 大白话解释）

## 4. 服务清单

（每个服务一张卡片）

## 5. 服务间通信

### 5.1 同步调用（Feign/Dubbo）

### 5.2 异步消息（MQ）

## 6. 公共模块与横切能力

（统一返回体、异常处理、鉴权、用户信息传递、日志）

## 7. 部署与运行方式

## 8. 架构图

（三张 Mermaid 图）

## 9. 前端视角对照

（只含本项目用到的技术，每条含"像什么 / 为什么像 / 哪里不像"）

## 10. 待确认问题

（推测项、没找到的东西、需要问同事或需要提供账号才能确认的事项）

## 11. 下一步建议

（建议用 analyze-service 先分析哪个服务，为什么）
```

## 完成后向用户汇报

用中文简要说明（技术名词保留英文）：

1. 文档写到了哪里
2. 探测出的关键结论（注册中心/网关/MQ 各是什么）
3. 有多少 `[推测]` 项需要人工确认
4. 建议下一步先分析哪个服务

## 注意事项

- 服务只有 3~4 个，不需要分批；但**不要为了凑完整而编造**不存在的组件。
- 配置可能放在配置中心（Nacos Config）而非本地 yml，此时本地配置里只有连接信息。遇到这种情况，标注"配置在远程配置中心，本地不可见"，不要猜测内容。
- 如果 `bootstrap.yml` 和 `application.yml` 同时存在，两个都要看。
- 遇到多环境 yml（`application-dev.yml` 等），以 `dev` 为准，并注明。
