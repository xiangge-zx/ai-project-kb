# 这个仓库

订单与支付。200 行以内。

改代码前先看下面的地图，只打开这次碰到的那一层 README。
不要改 docs/generated 里的文件。
不要把 docs/agent-notes 里的草稿当成已经定过的事。
公共参数的名字以 docs/architecture/params.md 为准。密钥值放项目根目录的环境文件。

# 文档地图

docs/README.md
往下是 architecture、modules、flows、domain、changelog、generated、agent-notes。
architecture 放全景、分层、公共参数、旧决策。
modules 一行一个一级模块。
flows 放一条流程从哪进、到哪出。
domain 放跨模块才会碰到的不变量。
changelog 只在知识变了的时候记。
查符号时按模块 README 的提示看 CODEMAP.md 里相关的行。
有对外文档站时才使用 llms.txt。
