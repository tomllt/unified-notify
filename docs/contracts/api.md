# API 合同草案

> 这是项目自定义合同，不是已部署 API 或已验证 OpenAPI 文件。具体 HTTP 码为本项目拟定选择，不能推断其他平台采用相同规则。

## 公共约束

所有管理和业务 API 都通过认证身份校验租户归属；租户选择字段只用于选择有权访问的租户。时间使用带时区的明确瞬间。重复 JSON 键、非有限数、未知安全敏感字段、过大请求和非法时间在受理前拒绝。

每个端点声明：权限、事务边界、最大字节数、条目数、速率、超时、幂等期限。具体上限必须在实施配置及测试中固定，不照抄其他供应商的数字。

## 接口清单

| 接口草案 | 权限 | 持久结果 |
| --- | --- | --- |
| `POST /v1/notifications` | `notification:send` | 一个通知意图及处理义务 |
| `POST /v1/notification-batches` | `notification:send:batch` | 批任务及可恢复展开范围 |
| `GET /v1/notifications/{id}` | `notification:read` | 多维状态与证据摘要 |
| `POST /v1/notifications/{id}/cancellations` | `notification:cancel` | 取消请求及控制版本 |
| `GET /v1/notification-batches/{id}` | `notification:read` | 固定 cohort、展开进度、逐项结果分页 |
| `PUT /v1/subscribers/{id}/preferences` | `preference:write` | 带条件版本的偏好更新 |
| `POST /v1/provider-callbacks/{endpointId}` | 供应商协议认证 | 认证后的回执及归并义务 |

回执入口不接受普通业务令牌替代供应商认证；管理接口也不接受供应商回执认证替代租户授权。

## 单条受理请求

要求 `Idempotency-Key`。示意 JSON 仅展示字段形状：

```json
{
  "template": {"id": "order-paid", "version": "published-v1"},
  "recipient": {"subscriberId": "subscriber-example"},
  "category": "transactional",
  "channels": ["email"],
  "variables": {"orderReference": "example-order"},
  "scheduleAt": null,
  "expiresAt": "2030-01-01T00:00:00Z",
  "businessEventId": "example-payment-event"
}
```

`businessEventId` 用于业务关联，不自动代替请求幂等键。手机号/邮箱直接地址模式与 subscriber 引用模式互斥，由调用权限决定是否开放。不得让普通发送者任意提高类别或指定未授权发件身份。

受理成功拟返回 `202`，包含：

```json
{
  "notificationId": "notification-example",
  "acceptance": "durable",
  "statusUrl": "/v1/notifications/notification-example",
  "submission": "not_started"
}
```

只有持久事务已提交才能返回 `acceptance=durable`。响应丢失不撤销该事实。重试命中已有意图时返回同一标识并显式标识 replay。

## 幂等与错误选择

| 条件 | 拟定 HTTP 码 | 行为 |
| --- | --- | --- |
| 请求结构非法 | 400 | 不创建意图 |
| 未认证 / 无操作权限 | 401 / 403 | 无侧效应 |
| 同租户资源不可见或不存在 | 404 | 不泄露其他租户对象 |
| 同键不同语义 | 409 | `idempotency_conflict`，不覆盖原记录 |
| 同键仍处理中 | 409 | `idempotency_in_progress`，给出有界重试指引 |
| 模板变量不满足合同 | 422 | 不创建意图 |
| 请求过大 | 413 | 不接受部分隐藏负载 |
| 准入配额不足 | 429 | 不冒充受理成功 |
| 持久存储不可用 | 503 | 不声称已受理；调用方同键核实 |

错误结构至少包含 `code`、`message`、`requestId` 和可重试提示；不泄露凭据、堆栈、联系人或跨租户标识。

## 批量合同

首版采用**受理前整体校验**：结构、权限、批量上限或任一项模板参数非法时，整批不受理。若未来需要逐项准入，必须新增显式模式及逐项幂等合同，不能静默改语义。

接受的批次返回批标识和展开状态，不意味着所有 item 已发送。大受众通过受控受众快照引用提交，不允许无限请求体。每项有稳定的客户端 item 标识，重复标识在受理前拒绝。

批量端点同样强制顶层 `Idempotency-Key`。在同一受理事务把该键映射到固定 Batch、请求摘要及受众快照身份；同键同语义返回同一 Batch，不重新选择动态受众；同键不同语义明确冲突。Item 标识仅在该 Batch 内唯一，不作为跨批次防重承诺。

**整体校验与异步部分失败不是矛盾**：受理后各 item 仍可因当前退订、过期、供应商永久拒绝而分别终止；批查询返回逐项原因和未决计数。

## 取消合同

取消请求独立幂等，返回 `cancellationId`、`controlStatus`、`submission` 和 `mayHaveBeenSubmitted`。

只有与 `SUBMITTING` 转换原子竞争成功，才能返回 `cancelled_before_submit`。其他情况只能确认停止未来 attempt 的控制意图，不能返回“保证未发送”。跨网络调用不存在纯本地 CAS 能消除的取消窗口。

以上判定以 attempt 为最小单位。通知级取消返回逐 Delivery 摘要；只有冻结该通知的后续展开，并证明所有已存在及将生成的 Delivery 均未进入提交临界区，才可汇总为通知级 `cancelled_before_submit`。任一 attempt 已提交或未知时，整条通知必须标明 `mayHaveBeenSubmitted=true`，不能因取消另一个未发送子任务而清零。

## 更新与查询一致性

偏好更新使用期望版本，版本冲突明确拒绝。通知查询返回 `revision`、`asOf`、数据新鲜度及是否来自滞后投影。受理响应中的状态 URL 应支持读取已提交意图，不能仅依赖可能尚未同步的分析副本。

公开回调、偏好和取消 API 的鉴权、错误与审计覆盖见[验收计划](../verification.md)。
