# Package Map

一行一个一级模块。改某个模块时，再打开它自己的 README。

| 模块 | 路径 | 职责 | 允许依赖 | 禁止事项 |
| --- | --- | --- | --- | --- |
| billing | docs/modules/billing | 扣款、回调 | domain 内的挡重规则；渠道经 infrastructure | 订单模块不能直接改支付内部数据；同一笔订单不要扣两次 |
| auth | docs/modules/auth | 登录、鉴权 | 公共身份接口 | 改支付回调时不要打开 |

详细入口和关键类型写在各模块 README。真有源码时，模块 README 也可以放在包旁边。
