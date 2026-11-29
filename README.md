# ai-project-kb

把项目知识按五层放进 Git 仓库，让编程代理每一轮只打开被点名的文件。

本仓库是一份技能，外加一套订单与支付的文档骨架。骨架在 [`examples/order-pay`](examples/order-pay)，没有可编译源码，也没有密钥。

## 安装

把本仓库整个目录拷到技能目录，目录名保持 `ai-project-kb`，使 `SKILL.md` 与 `examples/` 仍在同一层。

| 宿主 | 路径 |
|------|------|
| Cursor 项目技能 | `.cursor/skills/ai-project-kb/` |
| Claude Code 项目技能 | `.claude/skills/ai-project-kb/` |

拷贝后，在目标业务仓库里按 [`SKILL.md`](SKILL.md) 建文档。业务仓库的模块名替换示例里的 `billing`、`auth`。`globs` 改成该仓库测试和接口的真实目录。

## 五层

同一条规则只写一个地方。入口负责指路。决策写为什么。模块写代码放哪。流程写这一步从哪进、到哪出。变更记录只在知识变了以后留下痕迹。

| 层 | 放什么 | 这一轮何时打开 |
|----|--------|----------------|
| L1 项目级 | 根上的 `AGENTS.md`，一行 `CLAUDE.md`，给人看的 `README.md`，每轮都挂的短规则 | 工具开场就会带上，所以必须短 |
| L2 架构决策 | 一篇决策一个文件，加上全景、分层、公共参数 | 改到某条旧决定、改谁能调谁、对上两套数字 |
| L3 模块级 | 一行一个一级模块，模块自己的 README，按行查的符号索引 | 改这个模块时只进这一份 |
| L4 业务流程 | 一条流程一个文件，跨模块才会碰到的不变量 | 这次改动碰到这条流程或这条规则 |
| L5 变更维护 | 变更记录、代理草稿、机器产物的说明 | 知识变了才写。草稿和生成物默认不读 |

决策放在 `docs/architecture/decisions`，旁边是全景、分层和公共参数。已有仓库若已经使用 `docs/adr`，沿用该目录，并在 `AGENTS.md` 的地图里写明。不要两套并存。

改一个模块时只打开该模块 README，如同改 Spring 接口层时不必带上全部 Bean 说明。

```mermaid
flowchart TD
  agents[L1 AGENTS.md] --> docsIndex[docs/README.md]
  docsIndex --> moduleIndex[modules/README.md]
  moduleIndex --> billing[billing/README.md]
  billing --> adr[L2 0001]
  billing --> callbackFlow[L4 payment-callback]
  billing --> handler[handleCallback]
```

## 入口文件怎样进上下文

常驻文件必须短。长文放在被 README 点名之后才打开的那一层。工具更新后，以「官方文档」里的当前页面为准。

| 工具 | 入口怎么进这一轮 |
|------|------------------|
| 模型本身 | 完成本次生成后，下一次请求看不见这次的内容。还留在窗口里的历史，要由产品重新放进下一轮 |
| Cursor 规则 | 生效的规则放在这一轮上下文开头。`alwaysApply: true` 每轮都挂。`globs` 要等匹配文件已经在上下文里才挂上。规则里的 `@` 只告诉代理去哪看，文件原文不会塞进提示词 |
| Cursor `AGENTS.md` | 支持项目根和子目录。处理某个目录及其下级文件时，嵌套文件和上级合在一起，更具体的优先 |
| Claude Code | 当前目录或上级有 `CLAUDE.md`、`.claude/CLAUDE.md` 或 `CLAUDE.local.md` 时，读这些文件。三种都没有时才直接读 `AGENTS.md`，直接读需要 v2.1.277 或更新版本。`CLAUDE.md` 里的 `@` 会把被导入文件一起装进这一轮，不能用来推迟加载。子目录的 `CLAUDE.md` 在读、写或改到该目录里的文件时再加载，并和已在上下文里的说明拼在一起 |
| Claude 自动记忆 | 自动记忆打开时，装入 `MEMORY.md` 的前 200 行或 25KB，先到为准。那是机器本地索引，不进 Git。五层不要写进自动记忆 |
| Codex | 带上 `~/.codex`，再从仓库根走到当前目录。沿途每份 `AGENTS.md` 各成一条消息，靠后的目录覆盖靠前的 |

`AGENTS.md` 控制在 200 行以内。这个数来自 Claude Code 对 `CLAUDE.md` 的建议。Codex 文档没有给出同一条硬上限。

## 一次改动打开哪些

按示例改支付回调的幂等时，打开这些文件：

1. `AGENTS.md`（通常已经在这一轮里）
2. [`docs/README.md`](examples/order-pay/docs/README.md)
3. [`docs/modules/README.md`](examples/order-pay/docs/modules/README.md)
4. [`docs/modules/billing/README.md`](examples/order-pay/docs/modules/billing/README.md)
5. [`docs/architecture/decisions/0001-callback-idempotency.md`](examples/order-pay/docs/architecture/decisions/0001-callback-idempotency.md)
6. [`docs/flows/payment-callback.md`](examples/order-pay/docs/flows/payment-callback.md)
7. `handleCallback` 所在的源码文件

留在磁盘上的有 auth、全景、分层、domain 里的退款规则、params、`CODEMAP.md` 全文、generated、agent-notes。超时和重试只有这次要改数字才打开 `params.md`。

## 知识变了才改文档

| 这次改了什么 | 知识库 |
|--------------|--------|
| 修一个普通 bug，职责和规则没变 | 不改 |
| 新增一个接口入口 | 核对模块 README 的入口 |
| 新增一个一级模块 | 补 modules 索引和该模块 README |
| 改了挡重、状态或一条不能破的规则 | 改对应的流程或 domain，必要时新开一篇决策 |
| 换了谁能调谁 | 改 `layering.md`，并新开一篇决策 |
| 同一个数在两个地方各写了一套 | 收进 `params.md`，只留名字、单位、谁在用 |

## 示例目录

示例与 [`examples/order-pay`](examples/order-pay) 中的文件一致。支付模块名为 `billing`。

```text
examples/order-pay/
├── AGENTS.md                         # L1，200 行以内，只做目录
├── CLAUDE.md                         # L1，一行，@AGENTS.md
├── README.md                         # 给人看的说明
├── .env.example                      # 只有键名
├── .cursor/rules/
│   ├── always.mdc                    # L1，每轮短规则，不抄 AGENTS 正文
│   ├── tests.mdc                     # globs 指到测试文件
│   └── api.mdc                       # globs 指到 interfaces
├── llms.txt                          # 有对外文档站才保留
├── CODEMAP.md                        # L3，示例只含 billing 相关行
├── docs/
│   ├── README.md
│   ├── architecture/                 # L2
│   │   ├── README.md
│   │   ├── overview.md
│   │   ├── layering.md
│   │   ├── params.md
│   │   └── decisions/
│   │       └── 0001-callback-idempotency.md
│   ├── modules/                      # L3
│   │   ├── README.md
│   │   ├── auth/README.md
│   │   └── billing/README.md
│   ├── flows/                        # L4
│   │   └── payment-callback.md
│   ├── domain/                       # L4
│   │   └── payment.md
│   ├── changelog/                    # L5
│   │   └── README.md
│   ├── generated/                    # L5
│   │   └── README.md
│   └── agent-notes/                  # L5
│       └── README.md
├── src/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── interfaces/
└── packages/
    └── web/AGENTS.md
```

## 示例文件

### L1 [`AGENTS.md`](examples/order-pay/AGENTS.md)

```markdown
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
```

### L1 [`CLAUDE.md`](examples/order-pay/CLAUDE.md)

```markdown
@AGENTS.md
```

### L1 [`.cursor/rules/always.mdc`](examples/order-pay/.cursor/rules/always.mdc)

```markdown
---
alwaysApply: true
---
先读 AGENTS.md 里的文档地图。
只打开这次任务点到的那一层 README。
不要把 AGENTS.md 的正文再抄进这份规则。
```

### L1 [`.cursor/rules/api.mdc`](examples/order-pay/.cursor/rules/api.mdc)

```markdown
---
globs: src/interfaces/**
alwaysApply: false
---
改接口层时先读 docs/modules/README.md，再只打开对应模块的 README。
```

### L1 [`.cursor/rules/tests.mdc`](examples/order-pay/.cursor/rules/tests.mdc)

```markdown
---
globs: "**/*Test.*"
alwaysApply: false
---
改测试时，只打开这次失败的测试和它覆盖的源码。
glob 改成测试文件真实所在的目录。
```

### L2 [`docs/architecture/decisions/0001-callback-idempotency.md`](examples/order-pay/docs/architecture/decisions/0001-callback-idempotency.md)

```markdown
# 0001 回调先按订单号挡重

状态，已接受。

同一条回调会打来多次，直接入账会重复扣。
入账前用订单号做幂等，重复回调返回成功。
多一次查询。换渠道也留着这个判断。
```

### L2 [`docs/architecture/layering.md`](examples/order-pay/docs/architecture/layering.md)

```markdown
# 谁能调谁

interfaces 调用 application。
application 调用 domain。需要渠道、数据库时调用 infrastructure。
domain 不依赖 interfaces、application、infrastructure。
跨层改动才打开这一页。
```

### L2 [`docs/architecture/params.md`](examples/order-pay/docs/architecture/params.md)

```markdown
# 公共参数

只记名字、单位、谁在用。不写密钥值。

order.timeout，订单超时，单位秒，下单和支付都会读。
pay.callback.retry，回调重试次数，支付写入，对账读取。
page.size，列表默认条数，各列表共用。
```

### L3 [`docs/modules/billing/README.md`](examples/order-pay/docs/modules/billing/README.md)

```markdown
# billing

负责扣款、回调。同一笔订单不要扣两次。为什么这样挡，写在决策 0001，这里不重复理由。

入口在 interfaces 里的 PayController，只做校验和转发。
application 里的 PayService.create 发起扣款。
PayService.handleCallback 处理回调入账。
domain 里的 IdempotencyGuard 按订单号挡住重复请求。

改回调时打开 docs/architecture/decisions/0001-callback-idempotency.md。
同时打开 docs/flows/payment-callback.md。
超时和重试只有这次要改数字，才打开 docs/architecture/params.md。
退款上限在 docs/domain/payment.md。这次不改退款，就不要打开。
只有这次任务就是换签，才动渠道签名。
要查符号时，只看 CODEMAP.md 里 billing 相关的行。
```

### L3 [`CODEMAP.md`](examples/order-pay/CODEMAP.md)

工具生成。示例只保留 billing 相关行。一行是路径、导出符号、一句话职责、依赖。

```text
src/interfaces/PayController.java | PayController | 校验和转发 | PayService
src/application/PayService.java | create, handleCallback | 发起扣款，处理回调入账 | IdempotencyGuard
src/domain/IdempotencyGuard.java | IdempotencyGuard | 按订单号挡住重复请求 |
```

### L4 [`docs/flows/payment-callback.md`](examples/order-pay/docs/flows/payment-callback.md)

```markdown
# 支付回调

用户请求进 PayController。
PayService.create 向渠道发起扣款。
渠道可能把同一条回调打来多次。
PayService.handleCallback 入账前先问 IdempotencyGuard。
第一次入账。重复回调返回成功。
挡重的理由和代价见 0001。退款规则见 domain/payment.md，改回调时不打开。
```

### L4 [`docs/domain/payment.md`](examples/order-pay/docs/domain/payment.md)

```markdown
# 支付里跨模块的不变量

退款金额不能超过这一笔原来的支付金额。
已支付的订单不能直接改成取消，要走退款。
回调挡重不写在这里，见 decisions/0001。
```

### L5

[`docs/changelog/README.md`](examples/order-pay/docs/changelog/README.md) 只在知识变了时记一条。普通 bug 不记。

[`docs/agent-notes/README.md`](examples/order-pay/docs/agent-notes/README.md) 放代理草稿。改代码以 `architecture/decisions` 里已接受的决策为准。

[`docs/generated/README.md`](examples/order-pay/docs/generated/README.md) 说明机器产物。人不要手改，也不要把整份文件读进对话。

### 子目录入口 [`packages/web/AGENTS.md`](examples/order-pay/packages/web/AGENTS.md)

```markdown
# web

只写和仓库根上不同的命令、不同的禁区。
模块说明仍去仓库根的 docs/modules。
```

其余门牌文件：

| 文件 | 作用 |
|------|------|
| [`docs/README.md`](examples/order-pay/docs/README.md) | 第二层目录，写明何时打开下一层 |
| [`docs/architecture/README.md`](examples/order-pay/docs/architecture/README.md) | 全景、分层、参数、决策的门牌 |
| [`docs/architecture/overview.md`](examples/order-pay/docs/architecture/overview.md) | 一张结构图。改单笔业务时不打开 |
| [`docs/modules/README.md`](examples/order-pay/docs/modules/README.md) | 一行一个一级模块 |
| [`docs/modules/auth/README.md`](examples/order-pay/docs/modules/auth/README.md) | 登录模块。改回调时不打开 |
| [`llms.txt`](examples/order-pay/llms.txt) | 没有对外文档站就删除 |
| [`.env.example`](examples/order-pay/.env.example) | 只有键名。真实密钥不入库 |

## 先放哪些

1. 根上 `AGENTS.md` 和一行 `CLAUDE.md`。
2. `docs/` 各层 README 先写门牌，门后可以先空着。
3. 这周会改的模块补自己的 README，写上入口和两三个关键块。
4. `params.md` 只收已经在两个地方出现过的数。
5. 决策只补确认过、一改就容易被改回去的那一条。
6. 流程只补正在改的那一条。

没发生过的决定不要写进决策。写进去之后，代理会把它当成必须遵守的历史。

## 官方文档

| 页面 | 链接 |
|------|------|
| Cursor 规则 | https://cursor.com/docs/rules |
| Claude Code 上下文窗口 | https://code.claude.com/docs/en/context-window |
| Claude Code 项目说明与自动记忆 | https://code.claude.com/docs/en/memory |
| Codex 怎样带上 AGENTS.md | https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide |
| AGENTS.md 约定 | https://agents.md/ |
