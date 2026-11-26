# 校招服务的跨方验收与费用结算的交换资料

校招采购接收供应商账单、业务验收和合作资金范围，并向外部付款方传送付款或冲减。

合同金额以分为单位，date 指实际服务日，合同期间按服务日所属月份。各费用只有一位指定承担方，学校为空的条目适用于所有学校。单项超出剩余额度时须待财务处置，按不同承担方与月份分别检查。相同原费用支付后的补退用含正负号的金额，原支付期间不随冲减办理日期漂移。
付款 target 为账单行或调整对接号。queued 表示付款方已收但还未入账，posted 为已入账，rejected 为最终未入账。original_request 应指向原付款请求号。

已开通的来源流为 `vendors`、`acceptance`。除 target 外，各操作的报文字段如下。

- `submit-payment` 的提交字段为 `line`、`payer`、`vendor`、`amount`、`period`。
- `submit-adjustment` 的提交字段为 `original_request`、`payer`、`vendor`、`amount`、`period`。

## 本地联调端

地址默认是 `http://127.0.0.1:8091`。交换格式为 UTF-8 JSON。来源编号的作用域由上面的业务约定定义。各来源的 `sequence` 只表示该来源的送达次序，从 1 开始，和业务时刻无关。

- `GET /feeds/{stream}?after=0&limit=20` 返回当前可见的 `items`、`cursor` 和是否还有可见页的 `has_more`。`after` 为上次已收到的序号，`limit` 可取 1 至 100。每一条有 `kind` 和 `data`。按同一位置重读可以看到原报文。
- `POST /operations/{action}/{request_id}` 提交该操作。JSON 中带 `target` 及该操作约定的字段。请求号在同一操作内唯一，重送相同随附值不会执行第二次，改变报文则返回 409。请求号和来源名采用 URL 单段，避免斜杠。
- `GET /operations/{action}/{request_id}` 查询回执，正面回执有 `action`、`request_id`、`target` 和 `status`。提交返回 503 时，外方可能已受理。查询暂时返回 404 只有“查不到证明”的含义，业务最终拒绝以相应明确回执为据。
- `POST /lab/advance` 接受包含正整数 `steps` 的对象。它只推进联调端送达阶段，不修改任何业务日期。阶段从 0 开始。清空联调应另用一个数据库文件，保留该文件重启可继续查询既有回执。

`materials/partner.json` 内的 `feeds` 记录可供演练的来源报文，`visible_at` 是联调的最早送达阶段。`actions` 记录提交字段与外方回执。各操作可以为特定 `target` 单独设定延迟等传输条件。目录内资料均为合成内容。
