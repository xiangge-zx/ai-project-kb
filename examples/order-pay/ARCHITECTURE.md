# 整体架构

订单与支付。入口在 interfaces，用例在 application，规则在 domain，渠道和库在 infrastructure。

谁能调谁见 docs/architecture/layering.md。
模块职责见 docs/architecture/package-map.md。
系统全景图见 docs/architecture/overview.md。

改某一笔业务时，先看 AGENTS.md 的文档地图，只打开被点名的那一层。
