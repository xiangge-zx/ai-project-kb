# CODEMAP

工具生成。按模块 README 的提示只看相关行。不要把整份读进对话。

下面只给出 billing 的示例行。完整符号表由工具生成。一行是路径、导出符号、一句话职责、依赖。

src/interfaces/PayController.java | PayController | 校验和转发 | PayService
src/application/PayService.java | create, handleCallback | 发起扣款，处理回调入账 | IdempotencyGuard
src/domain/IdempotencyGuard.java | IdempotencyGuard | 按订单号挡住重复请求 |
