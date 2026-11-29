---
name: ai-project-kb
description: >-
  在 Git 仓库内按可插拔槽位存放项目知识。每一格单独成立，缺一格不影响其余，格子之间只留路径。
  用于项目知识库、AGENTS.md、ADR、package map、模块 README、业务流程、领域不变量、文档地图，
  以及避免把决策、流程和模块说明耦合进同一份入口文件时。
---

# ai-project-kb

知识按槽存放。每一格单独成立，缺的槽位不要补空文件。格子之间只留路径，不把对方的正文抄进来。

常驻只留一份 200 行以内的目录，列出这个仓库里实际有的槽。同一条规则只写一个地方。

层级说明和全文示例见 [README.md](README.md)。可复制骨架见 [examples/order-pay](examples/order-pay)。示例里的「订单与支付」只用于对照目录。用户仓库不是这个域时，换成该仓库的模块名。

## 先看仓库里已有什么

1. 读根上的 `AGENTS.md` 和 `docs/README.md`（没有则准备新建）。
2. 已有文档能归进下面这些目录的，补门牌和缺的文件。
3. 不要另建一套平行目录，也不要删除用户还在用的旧文档。

## 目录怎么分

| 目录 | 放什么 | 这一轮何时打开 |
| --- | --- | --- |
| 项目入口 | `README.md`、`AGENTS.md`。整体架构写在 `docs/architecture/overview.md`，这两份只留路径 | 根上的文件开场会带上，必须短 |
| 架构现状 | `docs/architecture/` 的全景、依赖、包地图、数据流 | 要看全景、依赖或数据流时 |
| 架构决策 | `docs/adr/` 一篇决策一个编号 | 改到某条旧决定时 |
| 模块 | `package-map.md` 一行一个模块；该模块 README 写入口 | 改这个模块时先看 map，再只进这一份 |
| 业务流程 | `docs/flows/` 一条流程一个文件；`docs/domain/` 放跨模块不变量 | 任务碰到这条流程或这条规则 |
| 变更记录 | `docs/changelog/` | 知识变了才写 |

`docs/architecture/` 放全景、模块依赖、`package-map.md`、数据流。需要时再加 `params.md`，只记名字、单位、谁在用。根上不另放 `ARCHITECTURE.md`。`docs/conventions/` 收几条禁止事项，避免再写进 `AGENTS.md`。变更记在 `docs/changelog/`，不再单开一套 `docs/decisions/`。

决策目录用 `docs/adr`。已有仓库用 `docs/architecture/decisions` 时，沿用现有目录，在 `AGENTS.md` 的地图里写明路径。不要两套并存。

`CLAUDE.md`、`.cursor/rules/`、`CODEMAP.md`、`llms.txt`、`docs/generated/`、`docs/agent-notes/` 是适配和边门，不进上面的目录表。`AGENTS.md` 只留一句：草稿和生成物默认不读。

## 槽位互不依赖

- 删掉 `docs/flows/`，`docs/adr/` 仍然单独可用。
- 没有 domain 文件，架构页和模块 README 照常读。
- 约定和 changelog 可以后补。
- 已有仓库的目录名不同，沿用现有路径，写进地图。不要为了对齐示例再建一套平行目录。
- 模块 README 需要别处时只写路径。仓库里没有那个文件，就不要写「必须打开」。

## 改代码时打开哪些

有这个文件、并且这次用得到，才打开。

1. `AGENTS.md` 已在上下文里就不要再抄一份进回复。
2. 这次改到的模块在 `package-map.md` 里有一行，就看那一行，再打开该模块 README。
3. 模块 README 点了某篇 ADR 或某条流程，且文件存在，才打开那一份。
4. 源码只打开这次要改的文件。

没被点名的模块、全景、分层、domain 里的其他不变量、参数、`CODEMAP.md` 全文、`docs/generated/`、`docs/agent-notes/` 留在磁盘上。参数只在这次要改数字时打开。`CODEMAP.md` 只看相关行。

## 写入时守住的边界

- `AGENTS.md` 只放项目一句话、常用命令、禁区、文档地图。地图到目录名为止。控制在 200 行以内。整体架构只留一行，指向 `docs/architecture/overview.md`。
- 不在仓库根上再维护一份 `ARCHITECTURE.md`。全景、依赖、包地图、数据流都在 `docs/architecture/`。
- 模块地图写在 `package-map.md`。模块 README 写职责、入口、关键类型、不能动的地方，以及该打开的 ADR 与流程。方法体留在源码。不要再维护一份会和模块 README 重复的全库正文。
- 决策一篇一个编号，放在 `docs/adr`。写当时遇到了什么、定下来的选择、多出的代价。状态变了就新开一篇，把旧篇标成被替代。没发生过的决定不要写。
- 两个模块都会读的数收进 `params.md`，只记名字、单位、谁读谁写。密钥放项目根的环境文件。
- 流程写从哪进、到哪出。跨模块不变量写 `docs/domain/`。理由和代价只留在 ADR 里。
- `docs/conventions/` 只收几条禁止事项。
- `docs/agent-notes/` 是草稿。改代码以已接受的 ADR 为准。
- `docs/generated/` 人不要手改，也不要把整份读进对话。
- 没有对外文档站就不要造 `llms.txt`。
- 入口文件各家工具不同。仓库只维护 `AGENTS.md`，适配文件放在示例里，不要把同一套规则抄成三份正文。

## 知识变了才改文档

| 这次改了什么 | 知识库 |
| --- | --- |
| 普通 bug，职责和规则没变 | 不改 |
| 新增一个接口入口 | 核对模块 README 的入口 |
| 新增一级模块 | 补 package-map 和该模块 README |
| 改了挡重、状态或不能破的规则 | 改对应流程或 domain，必要时新开 ADR |
| 换了谁能调谁 | 改 `module-dependencies.md`，并新开 ADR |
| 同一个数在两处各写一套 | 收进 `params.md` |

## 落地顺序

先放已经有、一改就容易丢的那一格。缺的槽位跳过。

1. 根上 `AGENTS.md` 只列实际存在的目录。
2. 这周会改的模块，补 package-map 的一行和该模块 README。
3. ADR 只补确认过、一改就容易被改回去的那一条。
4. 流程只补正在改的那一条。
5. domain、conventions、changelog 有内容再加，不先建空文件。

会在开场就被拼进上下文的文件都写短。长文放在被 README 点名之后才打开的那一层。

工具的加载规则会变。写给用户的加载结论以当前官方文档为准，链接见 [README.md](README.md) 的「官方文档」。
