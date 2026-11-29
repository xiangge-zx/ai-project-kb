# 谁能调谁

interfaces 调用 application。
application 调用 domain。需要渠道、数据库时调用 infrastructure。
domain 不依赖 interfaces、application、infrastructure。
跨层改动才打开这一页。
