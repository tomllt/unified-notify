# 研究来源与适用范围

研究基准日：2026-12-20。以下链接固定到读取时的提交，不等同于对线上服务、当前发布版本或本项目实现的验证。

来源以 GitHub API 读取的官方仓库源文件为主。浏览器接入不可用，搜索服务出现限流；未将搜索摘要冒充全文。不同维护组织具有独立性，但托管域名都为 GitHub，不能宣称多个独立网站域名交叉验证。

## 核心来源

| ID | 固定版本来源 | 支持的限定结论 |
| --- | --- | --- |
| S1 | [AWS transactional-outbox-pattern / README](https://github.com/aws-samples/transactional-outbox-pattern/blob/6c2a614c13e0e2a155294ef3756c947461530ec1/README.md) | 双写问题、重复消息和幂等责任；仅官方样例 |
| S2 | [RabbitMQ / reliability](https://github.com/rabbitmq/rabbitmq-website/blob/48a238e7d8636ad5bd2de12719a6eb23208a0d2f/docs/reliability.md) | 确认丢失、重发、消费者责任 |
| S3 | [Kafka / Message Delivery Semantics](https://github.com/apache/kafka/blob/253f8ebe7157174ec898f6b79346a38d80347c5f/docs/design/design.md#L179-L245) | Kafka 内部事务与外部系统协作边界 |
| S4 | [OWASP / Multi-Tenant Security](https://github.com/OWASP/CheatSheetSeries/blob/e87325e273ef8f1b602b3ad3faddb14d33b8c392/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.md) | 已验证租户上下文、异步授权、共享资源隔离 |
| S5 | [OWASP / Webhook Security](https://github.com/OWASP/CheatSheetSeries/blob/e87325e273ef8f1b602b3ad3faddb14d33b8c392/cheatsheets/Webhook_Security_Cheat_Sheet.md) | 认证、重复处理、原始字节、持久接收、出网控制；指导性资料 |
| S6 | [AWS / SQL outbox implementation](https://github.com/aws-samples/transactional-outbox-pattern/blob/6c2a614c13e0e2a155294ef3756c947461530ec1/outbox-implementation/README.md#L73-L81) | 同事务写入与异步发布，不代表本项目已部署 |
| S7 | [RabbitMQ / Priority Support](https://github.com/rabbitmq/rabbitmq-website/blob/48a238e7d8636ad5bd2de12719a6eb23208a0d2f/docs/priority.md) | 队列类型/版本影响饥饿，预取影响实际优先次序 |
| S8 | [RabbitMQ / Consumer Capacity](https://github.com/rabbitmq/rabbitmq-website/blob/48a238e7d8636ad5bd2de12719a6eb23208a0d2f/docs/consumers.md#L338-L358) | 容量指标是提示，不能单独证明业务吞吐 |
| S9 | [Kafka / Datacenters](https://github.com/apache/kafka/blob/253f8ebe7157174ec898f6b79346a38d80347c5f/docs/operations/datacenters.md) | 跨中心镜像落后与高延迟部署取舍 |
| S10 | [Novu / LICENSE-ENTERPRISE](https://github.com/novuhq/novu/blob/1181baecdfcb1e40c4b654a961b1550bb7fe5554/LICENSE-ENTERPRISE) | 许可按目录和内容分类，不能概括为全仓 MIT |
| S11 | [Novu / EE-PACKAGES-LICENSE](https://github.com/novuhq/novu/blob/1181baecdfcb1e40c4b654a961b1550bb7fe5554/EE-PACKAGES-LICENSE) | 企业包许可限制；不是法律意见 |
| S12 | [Notifo / LICENSE](https://github.com/notifo-io/notifo/blob/54da324ff6f4c51ca959751bdc6572e20c10a6e4/LICENSE) | 根许可证为 MIT，不证明所有依赖或性能 |
| S13 | [Firebase Admin Node / messaging response types](https://github.com/firebase/firebase-admin-node/blob/e8a497025b04315bb6eabebe5b524a7f8716f932/src/messaging/messaging-api.ts#L738-L784) | success 指成功交给 FCM，不是设备显示/已读 |
| S14 | [SendGrid 历史 event 文档](https://github.com/sendgrid/docs/blob/c3eb3fef6132c26b9ee0f94de031e6b0fac7b1c5/content/docs/for-developers/tracking-events/event.md#L755-L766) | 接收后异步退信的历史反例；存档资料，不代表当前合同 |
| S15 | [AWS / CDC implementation](https://github.com/aws-samples/transactional-outbox-pattern/blob/6c2a614c13e0e2a155294ef3756c947461530ec1/cdc-implementation/README.md#L42-L46) | 样例日志保留、重复/乱序及跳过错误的边界 |
| S16 | [Knock / Preferences](https://github.com/knocklabs/docs/blob/c7c91615a75b4a83648fc4f6dfac4ce0c80fa66c/content/concepts/preferences.mdx) | 执行工作流时检查退出偏好的产品先例 |
| S17 | [Knock / Template version control](https://github.com/knocklabs/docs/blob/c7c91615a75b4a83648fc4f6dfac4ce0c80fa66c/content/template-editor/overview.mdx#L55-L59) | 模板版本、提交发布与变更审计的产品先例 |
| S18 | [k6 / Open and closed models](https://github.com/grafana/k6-docs/blob/3e30f2cb9d6808539d2ab165dc1a30622b513cb8/docs/sources/k6/v2.4.x/using-k6/scenarios/concepts/open-vs-closed.md) | 闭合模型可能降低实际到达率；仅指定版本文档 |
| S19 | [k6 / Dropped iterations](https://github.com/grafana/k6-docs/blob/3e30f2cb9d6808539d2ab165dc1a30622b513cb8/docs/sources/k6/v2.4.x/using-k6/scenarios/concepts/dropped-iterations.md) | 计划负载与实际发送负载不同，必须记录生成器丢弃 |

## 结论与证据的区别

- “使用意图、Delivery、Attempt、Receipt 分层”是本项目设计选择，不是某份文档强制的标准。
- “不把内部事务推广为外部恰好一次”有 S2/S3 支持，但具体供应商是否支持安全重试仍需单独确认。
- “当前许可需按路径核验”由 S10/S11 支持；未对 Novu 全部目录、企业授权或其他依赖作法律结论。
- S14 只用于说明简单不可逆成功状态不足，不认证当前 SendGrid 适配器行为。
- 所有性能数值都是用户目标或明确假设，未由来源推导成本项目测量。

## 原始概要经研究后的修正

| 原始表达 | 修正 |
| --- | --- |
| 组件串起来即为完整链路 | 补上原子受理、义务转移、租约、回执、取消、恢复合同 |
| 三个优先级主题解决高并发 | 还需要租户公平、容量预算、字节/数量准入和供应商上限 |
| 送达是单一成功状态 | 分提交、证据范围、用户交互及控制状态 |
| 写多读少使用主从即可 | 还需处理写放大、强一致状态查询、归档和分析隔离 |
| 采用消息代理即可可靠 | 仍存在发布/ACK 丢失和外部副作用不确定性 |
| 现有开源平台可直接作为底座 | 必须逐能力、路径许可、恢复语义和基准验证 |

## 未决项

选定短信/APNs/邮件供应商的当前合同、账号限额与回执保证；真实用户负载；严格延迟边界；数据驻留与合法保留；具体数据库和框架版本；地域故障下 RPO/RTO。

这些是实施前置条件，不用搜索摘要或样例配置填空。

## 研究方法与复核

研究按可靠性、调度、投递、策略、安全、运维、生态与反证分轴；从候选发现进入固定提交源码取证，再针对确认丢失、迟到退信、优先级饥饿、撤销竞态与许可分区做反向审查。

公开项目保留结论与来源，不发布会话日志、机器路径、访问凭据、来源全文或私人项目内容。可复核者应按固定链接阅读上下文，再评估本项目决策是否适合自己的部署。
