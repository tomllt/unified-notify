# 事件与数据合同

> 逻辑模型；没有执行过建表迁移。字段类型、索引及分区应在选定数据库上验证。

## 实体与所有权

| 实体 | 关键字段 | 必须保持的约束 |
| --- | --- | --- |
| Notification | tenant、caller、id、category、templateVersion、expiresAt、controlVersion | 内容与受理身份稳定 |
| Batch | tenant、batchId、fingerprint、snapshotId、expansionState | 顶层幂等固定批次与受众 |
| RequestIdempotency | tenant、caller、operation、key、fingerprintVersion、fingerprint、resourceType、resourceId | 映射唯一，与 Notification 或 Batch 同事务 |
| RecipientSnapshot | tenant、snapshotId、revision、membership | 明确快照或动态语义 |
| ExpansionShard | notificationId、range、cursor、status | 可恢复，重复执行不重复建任务 |
| Delivery | tenant、notificationId、recipientRef、channel、logicalStep | 逻辑投递身份唯一 |
| Attempt | deliveryId、attemptId、providerAccount、submission、leaseVersion、times | 每次外呼可追踪，不覆盖历史 |
| ProviderReceipt | tenant、providerAccount、eventIdentity、attemptId、occurredAt、receivedAt、payloadRef | 可信消息关联；未知或歧义关联隔离 |
| EvidenceProjection | deliveryId、revision、attemptSummaries、deliveryEvidence、engagement | 各 attempt 事实独立；可重建、可修订 |
| Outbox / Inbox | eventId、tenant、stage、payloadRef、published/processed | 阶段义务持久转移 |
| Preference | tenant、subscriberId、category、channels、revision | 条件更新，默认值显式 |
| TemplateVersion | tenant、templateId、version、schema、contentRef、status | 发布后不可原地改内容，可撤销资格 |
| AuditEvent | tenant、actor、action、resource、reason、result、time | 追加、受控访问，不保存秘密 |

所有业务外键、唯一约束和查找必须包含租户隔离依据。逻辑 ID 全局唯一也不能替代授权。

## 内部事件信封

```json
{
  "schemaVersion": "v1",
  "eventId": "event-example",
  "eventType": "notification.accepted",
  "tenantId": "tenant-example",
  "notificationId": "notification-example",
  "occurredAt": "2030-01-01T00:00:00Z",
  "correlationId": "correlation-example",
  "causationId": "business-event-example",
  "aggregateVersion": 1,
  "payloadRef": "owned-payload-reference"
}
```

这是自定义内部信封，不声称符合某个外部事件规范。若引入 CloudEvents，须另行定义映射并做互操作测试，不能只改字段名即宣称兼容。

规则：

- 传输重试不改变 `eventId`；业务新意图使用新身份。
- `aggregateVersion` 只在所属聚合内解释，不能拿它排序其他聚合。
- `occurredAt` 不是全局排序证明；同时记录本地接收时间。
- 不把凭据、完整联系人列表、验证码或无界模板正文放进队列。
- 消费端验证信封类别、版本、租户与目标资源，不信任未校验的 payload 归属。
- 新增可选字段需兼容旧读者；无法理解的安全语义进入隔离，不静默忽略。

## 一致性与事务边界

单条受理事务：幂等映射 + Notification + 初始 outbox。批量受理事务：幂等映射 + Batch + 已固定的受众快照身份/展开依据 + 初始 outbox；不要求在同一事务内创建所有子任务，但后续展开必须可恢复。

展开事务：分片游标 + 新 Delivery + 下一阶段事件，或可证明等价的幂等批处理。受众需有不可变快照或本次展开的冻结水位、稳定排序；Delivery 的稳定逻辑身份有唯一约束。游标不得越过尚未持久化的子任务。

领取事务：检查可执行条件并推进版本/租约，创建 attempt。外部 HTTP 调用不包含在数据库事务内。

回执事务：认证事件去重 + 原始证据引用 + 归并义务。投影可异步更新，不影响持久接收事实。

取消事务：检查控制版本与提交临界状态，记录取消结果；它不能回滚外部供应商的已发生动作。

提交授权事务同时读取并裁决适用策略版本，规则见 [authorize_submission](../security-and-policy.md)。策略更新与提交授权共享串行化边界，外部系统未同步的变更不在该本地保证范围内。

## 初始访问路径与索引候选

- 幂等查找：租户、调用方、操作、键的唯一组合。
- 状态查询：租户与通知 ID；投递分页包含稳定游标。
- 调度：工作类别、可执行时间、状态与分片；防止全表扫描。
- 租约回收：租约截止时间与状态。
- 回执关联：供应商账户与可信 message/event ID，附租户归属复核。
- Outbox relay：未发布状态、下一次尝试时间和稳定事件 ID。

这些是索引候选，不是已经分析过执行计划的 DDL。应测量热点、锁竞争、写放大和分区裁剪。

## 数据保留与恢复

分别声明联系人、模板变量、渲染正文、附件、回执原文、幂等 tombstone、审计、搜索副本、DLQ、备份的用途、保存范围和访问权限。

删除隐私数据不必删除最小幂等身份，但最小身份本身也须评估可关联性和合法保留依据。不能未经评估把个人信息换成摘要就视为匿名。

重放与恢复必须同时恢复授权/删除状态、去重身份和必要模板版本。先应用当前停用/删除约束，再开放自动外发。超出去重或日志保留范围的恢复必须显式隔离并报告缺口。旧快照缺少其后已经发生的外部副作用；相关任务默认 unknown 隔离，不能根据快照中的“待发送”状态直接重发。

## 账本守恒

对固定受理 cohort，每个意图必须有唯一持久身份，并可解释为：

- 尚有处理中义务；
- 已按规则关闭内部义务；
- 显式隔离/人工处置。

`unknown` 是可解释证据状态，不等于丢失，也不等于处理完成。守恒核对不能以队列空了替代。

报表明确 cohort 身份/修订、计数单位及展开进度。Intent、Delivery、Attempt 各有独立分母；工作关闭数不能抵扣证据 unknown 数。投影归并不得覆盖其他 attempt，乱序/重复回放同一证据集合应得到相同结果。
