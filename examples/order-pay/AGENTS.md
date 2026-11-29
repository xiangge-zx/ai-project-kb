# 这个仓库

订单与支付。200 行以内。

改代码前先看下面的地图，只打开这次碰到的那一层 README。
草稿和生成物默认不读。
公共参数的名字以 docs/architecture/params.md 为准。密钥值放项目根目录的环境文件。

# 文档地图

ARCHITECTURE.md，整体架构一页。
docs/README.md，往下是 architecture、adr、modules、flows、domain、conventions、changelog。
architecture 放全景、分层、package-map、公共参数。
adr 一篇决策一个编号。
package-map 一行一个一级模块，再进该模块 README。
flows 放一条流程从哪进、到哪出。
domain 放跨模块才会碰到的不变量。
conventions 放几条禁止事项。
changelog 只在知识变了的时候记。
查符号时按模块 README 的提示看 CODEMAP.md 里相关的行。
