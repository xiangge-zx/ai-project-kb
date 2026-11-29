# 这个仓库

订单与支付。200 行以内。

改代码前先看下面的地图。地图只列这个仓库里实际有的槽。缺的槽位跳过，不要为了凑齐去新建。
格子之间只留路径，不把对方的正文抄进来。
草稿和生成物默认不读。
公共参数的名字以 docs/architecture/params.md 为准。密钥值放项目根目录的环境文件。

# 文档地图

整体架构在 docs/architecture/overview.md，根上不另放 ARCHITECTURE.md。
docs/README.md，往下是 architecture、adr、modules、flows、domain、conventions、changelog。
architecture 放全景、模块依赖、package-map、数据流、公共参数。
adr 一篇决策一个编号。
package-map 一行一个一级模块，再进该模块 README。
flows 放一条流程从哪进、到哪出。
domain 放跨模块才会碰到的不变量。
conventions 放几条禁止事项。
changelog 只在知识变了的时候记。
查符号时按模块 README 的提示看 CODEMAP.md 里相关的行。
