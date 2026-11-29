---
name: ai-project-kb
description: >-
  在 Git 仓库内建立并维护五层项目知识库，使编程代理每一轮只打开被点名的文档。
  用于项目知识库、AGENTS.md、ARCHITECTURE.md、ADR、架构决策、package map、模块 README、
  业务流程、领域不变量、上下文分层、文档地图，以及把项目说明放进仓库、避免一份超长入口文件时。
---

# ai-project-kb

常驻只留一份 200 行以内的目录。决策、模块、流程和变更记录留在磁盘上，被这一轮任务点名才打开。同一条规则只写一个地方。

层级说明和全文示例见 [README.md](README.md)。可复制骨架见 [examples/order-pay](examples/order-pay)。示例里的「订单与支付」只用于对照目录。用户仓库不是这个域时，换成该仓库的模块名。

## 先看仓库里已有什么

1. 读根上的 `AGENTS.md` 和 `docs/README.md`（没有则准备新建）。
2. 已有文档能归进下面五层的，补门牌和缺的文件。
3. 不要另建一套平行目录，也不要删除用户还在用的旧文档。

## 五层

| 层 | 放什么 | 这一轮何时打开 |
| --- | --- | --- |
| L1 项目级 | `AGENTS.md`、短的 `ARCHITECTURE.md`、给人看的 `README.md` | 工具开场会带上，必须短 |
| L2 架构决策 | `docs/adr/` 一篇决策一个编号 | 改到某条旧决定时 |
| L3 模块级 | `docs/architecture/package-map.md` 一行一个模块；该模块 README 写入口 | 改这个模块时先看 map，再只进这一份 |
| L4 业务流程 | `docs/flows/` 一条流程一个文件；`docs/domain/` 放跨模块不变量 | 任务碰到这条流程或这条规则 |
| L5 变更维护 | `docs/changelog/` | 知识变了才写 |

`docs/architecture/` 留下全景、分层、`package-map.md`、`params.md`。公共参数只记名字、单位、谁在用。`docs/conventions/` 收几条禁止事项，避免再写进 `AGENTS.md`。

决策目录用 `docs/adr`。已有仓库用 `docs/architecture/decisions` 时，沿用现有目录，在 `AGENTS.md` 的地图里写明路径。不要两套并存。

`CLAUDE.md`、`.cursor/rules/`、`CODEMAP.md`、`llms.txt`、`docs/generated/`、`docs/agent-notes/` 是适配和边门，不进五层表。`AGENTS.md` 只留一句：草稿和生成物默认不读。

## 改代码时打开哪些

以支付回调为例，顺序是：

1. `AGENTS.md` 已在上下文里就不要再抄一份进回复。
2. `docs/architecture/package-map.md`
3. 只打开被点名的模块 README
4. 模块 README 点名的那一篇 ADR，和那一条流程
5. 源码只打开这次要改的文件

没被点名的模块、全景、分层、domain 里的其他不变量、参数、`CODEMAP.md` 全文、`docs/generated/`、`docs/agent-notes/` 留在磁盘上。参数只在这次要改数字时打开。`CODEMAP.md` 只看相关行。

## 写入时守住的边界

- `AGENTS.md` 只放项目一句话、常用命令、禁区、文档地图。地图到目录名为止。控制在 200 行以内。
- `ARCHITECTURE.md` 只写整体怎么运转，细节指到 docs。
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
| 换了谁能调谁 | 改 `layering.md`，并新开 ADR |
| 同一个数在两处各写一套 | 收进 `params.md` |

## 落地顺序

1. 根上 `AGENTS.md` 和短的 `ARCHITECTURE.md`。
2. `docs/` 各层 README 先写门牌，门后可以先空着。
3. `package-map.md` 先列这周会改的模块。该模块补自己的 README，写入口和两三个关键块。
4. `params.md` 只收已经在两个地方出现过的数。
5. ADR 只补确认过、一改就容易被改回去的那一条。
6. 流程只补正在改的那一条。

会在开场就被拼进上下文的文件都写短。长文放在被 README 点名之后才打开的那一层。

工具的加载规则会变。写给用户的加载结论以当前官方文档为准，链接见 [README.md](README.md) 的「官方文档」。
