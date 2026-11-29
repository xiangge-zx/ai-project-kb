# docs

下面每个目录都是独立槽位。没有的不要建。有的只写自己的事，需要别处时只留路径。

architecture，系统全景、模块依赖、package-map、数据流、公共参数。整体架构在这里，根上不另放 ARCHITECTURE.md。改边界或对参数时打开 docs/architecture/README.md。
adr，一篇决策一个编号。改到某条旧决定时只打开那一篇。
modules，一级模块的详细说明。改某个模块时先看 package-map，再只打开对应 README。
flows，一条流程一个文件。改到这条流程时只打开那一份。
domain，跨模块的不变量。流程文件点了名才打开。
conventions，几条禁止事项。
changelog，知识变了才记。普通 bug 不记。
generated，机器生成。人不要手改。任务明确要核对生成物时才打开 docs/generated/README.md。
agent-notes，代理草稿。改代码时以 docs/adr 为准。
