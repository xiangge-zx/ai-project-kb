# 支付回调

用户请求进 PayController。
PayService.create 向渠道发起扣款。
渠道可能把同一条回调打来多次。
PayService.handleCallback 入账前先问 IdempotencyGuard。
第一次入账。重复回调返回成功。
挡重的理由和代价见 docs/adr/0001。退款规则见 domain/payment.md，改回调时不打开。
