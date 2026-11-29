# 核心数据流

这一页只标数据从哪条流程进去。步骤本身不写在这里。

支付回调的数据从 PayController 进，到渠道再回到入账。步骤见 docs/flows/payment-callback.md。
挡重的理由见 docs/adr/0001-callback-idempotency.md。
仓库里没有对应流程文件时，这一页可以不建。
