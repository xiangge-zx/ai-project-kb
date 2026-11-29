# 系统全景

改某一笔业务时先不打开这一页。

```mermaid
flowchart LR
  interfaces --> application
  application --> domain
  application --> infrastructure
  infrastructure --> domain
```

interfaces 做入口。application 编排用例。domain 放规则。infrastructure 放渠道和数据库。谁能调谁以 module-dependencies.md 为准。
根目录不再放 ARCHITECTURE.md。要看整体，打开这一页。README.md 和 AGENTS.md 只留路径。
