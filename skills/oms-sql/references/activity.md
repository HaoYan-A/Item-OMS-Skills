# 变更流水表结构参考

> 由 scripts/gen-ai-sql-skill.sh 从 information_schema 生成，勿手改。

字段说明含枚举取值。租户/商户/审计操作人/乐观锁版本列已隐去（tenant_id、merchant_id 系统自动注入，不要写进 SQL）。

## changelog

通用变更记录（活动流）：领域事件投影成「谁·何时·对哪个单据·做了什么」的活动条目，驱动各单据时间线

| 字段 | 类型 | 说明 |
|---|---|---|
| `id` | bigint | 主键（雪花 ID） |
| `aggregate_type` | character varying | 聚合根类型，如 SalesOrder / FulfillmentOrder / OutboundOrder（来自 DomainEvent.aggregateType，各领域按此过滤自己的 changelog） |
| `aggregate_id` | bigint | 聚合根 ID，如销售订单 ID（来自 DomainEvent.aggregateId） |
| `action` | character varying | 动作码（各领域 opaque 串，如 SO 的 eventType：CREATED/CONFIRMED/CONTENT_UPDATED…），读侧走 i18n；历史无 eventType 行为 null |
| `actor_type` | character varying | 操作者类型：SYSTEM / USER / PLUGIN（投影时按 actor 约定归一化） |
| `actor` | character varying | 操作者标识（来自 DomainEvent.triggeredBy，如 plugin:<安装编码> / 用户 id / system；较早写入的插件为 plugin:<插件编码>:<安装编码>），展示名由读侧解析 |
| `summary` | text | 一句话摘要 / 原因（如 SO 的 reason） |
| `detail` | jsonb | 事件领域字段 JSON（header 级 + 事件自带的小 diff，如 fromStatus/toStatus/changedFields），整快照不入此列 |
| `occurred_at` | timestamp without time zone | 变更发生时刻（来自 DomainEvent.occurredAt） |
| `event_id` | character varying | 领域事件唯一 ID（DomainEvent.eventId，UUID），幂等键；唯一约束防重复投影 |
| `create_time` | timestamp without time zone |  |
| `update_time` | timestamp without time zone |  |
| `deleted` | smallint |  |
