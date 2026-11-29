# billing

负责扣款、回调。同一笔订单不要扣两次。为什么这样挡，写在决策 0001，这里不重复理由。

入口在 interfaces 里的 PayController，只做校验和转发。
application 里的 PayService.create 发起扣款。
PayService.handleCallback 处理回调入账。
domain 里的 IdempotencyGuard 按订单号挡住重复请求。

改回调时打开 docs/architecture/decisions/0001-callback-idempotency.md。
同时打开 docs/flows/payment-callback.md。
超时和重试只有这次要改数字，才打开 docs/architecture/params.md。
退款上限在 docs/domain/payment.md。这次不改退款，就不要打开。
只有这次任务就是换签，才动渠道签名。
要查符号时，只看 CODEMAP.md 里 billing 相关的行。
