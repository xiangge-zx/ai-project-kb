# ai-project-kb

把项目知识按槽放进 Git。每一格单独成立，缺一格不影响其余。格子之间只留路径，不把对方的正文抄进来。

本仓库是一份技能，外加一套订单与支付的文档骨架。骨架在 [`examples/order-pay`](examples/order-pay)，没有可编译源码，也没有密钥。示例只填了这个样例真正有的槽，不是一份必须整套安装的目录。

完整示例：https://github.com/xiangge-zx/ai-project-kb

## 安装

把本仓库整个目录拷到技能目录，目录名保持 `ai-project-kb`，使 `SKILL.md` 与 `examples/` 仍在同一层。

| 宿主 | 路径 |
|------|------|
| Cursor 项目技能 | `.cursor/skills/ai-project-kb/` |
| Claude Code 项目技能 | `.claude/skills/ai-project-kb/` |

拷贝后，在目标业务仓库里按 [`SKILL.md`](SKILL.md) 建文档。业务仓库的模块名替换示例里的 `billing`、`auth`。

## 目录怎么分

同一条规则只写一个地方。入口只列实际有的槽。决策写为什么。模块写代码放哪。流程写这一步从哪进、到哪出。变更记录只在知识变了以后留下痕迹。

这几格各自独立。仓库里没有 `flows/` 时，`docs/adr/` 照常单独使用。没有 domain 文件，架构页和模块 README 照常读。已有文档用了别的目录名，沿用现有路径，写进 `AGENTS.md` 的地图即可。不要为了对齐示例再建一套平行目录。

| 目录 | 放什么 | 这一轮何时打开 |
|----|--------|----------------|
| 项目入口 | `README.md`、`AGENTS.md`。整体架构写在 `docs/architecture/overview.md`，这两份只留路径 | 根上的文件开场会带上，所以必须短 |
| 架构现状 | `docs/architecture/` 的全景、依赖、包地图、数据流 | 要看全景、依赖或数据流时 |
| 架构决策 | `docs/adr/` 一篇决策一个编号 | 改到某条旧决定时 |
| 模块 | `package-map.md` 一行一个模块；该模块 README 写入口 | 改这个模块时先看 map，再只进这一份 |
| 业务流程 | `docs/flows/` 一条流程一个文件；`docs/domain/` 放跨模块不变量 | 这次改动碰到这条流程或这条规则 |
| 变更记录 | `docs/changelog/` | 知识变了才写 |

`docs/architecture/` 放全景、模块依赖、`package-map.md`、数据流。需要时再加 `params.md`，只记名字、单位、谁在用。根上不另放 `ARCHITECTURE.md`。`docs/conventions/` 收几条禁止事项。变更记在 `docs/changelog/`，不再单开一套 `docs/decisions/`。

决策放在 `docs/adr`。已有仓库若已经使用 `docs/architecture/decisions`，沿用该目录，并在 `AGENTS.md` 的地图里写明。不要两套并存。

`CLAUDE.md`、`.cursor/rules/`、`CODEMAP.md`、`llms.txt`、`docs/generated/`、`docs/agent-notes/` 是适配和边门，不进上面的目录表。入口文件各家工具不同，仓库只维护 `AGENTS.md`，适配文件放在示例里。

```mermaid
flowchart LR
  arch[architecture]
  adr[adr]
  domain[domain]
  flow[flows]
  pkg[module README]
  arch -.-> pkg
  adr -.-> pkg
  domain -.-> flow
```

虚线只表示路径。少了其中一格，其余文件仍然单独成立。改支付回调时，理由、步骤、退款规则各自在自己的文件里，这次用不到的不要打开。

## 一次改动打开哪些

按示例改支付回调的幂等时，下面这些文件都在，可以按需打开。少了任意一份就跳过，不必为此补文件。

1. `AGENTS.md`（通常已经在这一轮里）
2. [`docs/architecture/package-map.md`](examples/order-pay/docs/architecture/package-map.md)
3. [`docs/modules/billing/README.md`](examples/order-pay/docs/modules/billing/README.md)
4. [`docs/adr/0001-callback-idempotency.md`](examples/order-pay/docs/adr/0001-callback-idempotency.md)
5. [`docs/flows/payment-callback.md`](examples/order-pay/docs/flows/payment-callback.md)
6. `handleCallback` 所在的源码文件

留在磁盘上的有 auth、全景、分层、domain 里的退款规则、params、`CODEMAP.md` 全文、generated、agent-notes。超时和重试只有这次要改数字才打开 `params.md`。

## 知识变了才改文档

| 这次改了什么 | 知识库 |
|--------------|--------|
| 修一个普通 bug，职责和规则没变 | 不改 |
| 新增一个接口入口 | 核对模块 README 的入口 |
| 新增一个一级模块 | 补 package-map 和该模块 README |
| 改了挡重、状态或一条不能破的规则 | 改对应的流程或 domain，必要时新开一篇 ADR |
| 换了谁能调谁 | 改 `module-dependencies.md`，并新开一篇 ADR |
| 同一个数在两个地方各写了一套 | 收进 `params.md`，只留名字、单位、谁在用 |

## 示例目录

示例与 [`examples/order-pay`](examples/order-pay) 中的文件一致。支付模块名为 `billing`。示例没有可编译源码，模块说明放在 `docs/modules/`。真有源码时，模块 README 也可以放在包旁边。

```text
examples/order-pay/
├── AGENTS.md                         # 200 行以内，只做目录
├── README.md                         # 给人看的说明，架构只留路径
├── CLAUDE.md                         # 适配，一行 @AGENTS.md
├── .env.example                      # 只有键名
├── .cursor/rules/                    # 适配，Cursor 短规则
├── llms.txt                          # 有对外文档站才保留
├── CODEMAP.md                        # 边门，工具生成，按行查阅
├── docs/
│   ├── README.md
│   ├── architecture/                 # 全景、依赖、package-map、数据流
│   │   ├── README.md
│   │   ├── overview.md               # 整体架构在这里
│   │   ├── module-dependencies.md
│   │   ├── package-map.md
│   │   ├── data-flow.md
│   │   └── params.md                 # 有两套数字时才需要
│   ├── adr/
│   │   ├── README.md
│   │   └── 0001-callback-idempotency.md
│   ├── modules/
│   │   ├── README.md
│   │   ├── auth/README.md
│   │   └── billing/README.md
│   ├── flows/
│   │   └── payment-callback.md
│   ├── domain/
│   │   └── payment.md
│   ├── conventions/                  # 禁止事项
│   │   └── README.md
│   ├── changelog/
│   │   └── README.md
│   ├── generated/                    # 边门
│   │   └── README.md
│   └── agent-notes/                  # 边门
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

### 入口 [`AGENTS.md`](examples/order-pay/AGENTS.md)

```markdown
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
```

### 架构现状 [`docs/architecture/overview.md`](examples/order-pay/docs/architecture/overview.md)

根上不另放 `ARCHITECTURE.md`。全景、谁能调谁、数据从哪条流程进去，分别在 `overview.md`、`module-dependencies.md`、`data-flow.md`。

### 架构决策 [`docs/adr/0001-callback-idempotency.md`](examples/order-pay/docs/adr/0001-callback-idempotency.md)

```markdown
# 0001 回调先按订单号挡重

状态，已接受。

同一条回调会打来多次，直接入账会重复扣。
入账前用订单号做幂等，重复回调返回成功。
多一次查询。换渠道也留着这个判断。
```

### 模块地图 [`docs/architecture/package-map.md`](examples/order-pay/docs/architecture/package-map.md)

```markdown
# Package Map

一行一个一级模块。改某个模块时，再打开它自己的 README。

| 模块 | 路径 | 职责 | 允许依赖 | 禁止事项 |
| --- | --- | --- | --- | --- |
| billing | docs/modules/billing | 扣款、回调 | domain 内的挡重规则；渠道经 infrastructure | 订单模块不能直接改支付内部数据；同一笔订单不要扣两次 |
| auth | docs/modules/auth | 登录、鉴权 | 公共身份接口 | 改支付回调时不要打开 |
```

### 模块说明 [`docs/modules/billing/README.md`](examples/order-pay/docs/modules/billing/README.md)

```markdown
# billing

负责扣款、回调。同一笔订单不要扣两次。为什么这样挡，写在 docs/adr/0001，这里不重复理由。

入口在 interfaces 里的 PayController，只做校验和转发。
application 里的 PayService.create 发起扣款。
PayService.handleCallback 处理回调入账。
domain 里的 IdempotencyGuard 按订单号挡住重复请求。

理由在 docs/adr/0001-callback-idempotency.md。这次要看为什么挡重，才打开。
步骤在 docs/flows/payment-callback.md。这次要看从哪进、到哪出，才打开。
退款上限在 docs/domain/payment.md。这次不改退款，就不要打开。
超时和重试只有这次要改数字，才打开 docs/architecture/params.md。
上面几份少了任意一份，这一页仍然单独成立。
只有这次任务就是换签，才动渠道签名。
要查符号时，只看 CODEMAP.md 里 billing 相关的行。
```

### 流程 [`docs/flows/payment-callback.md`](examples/order-pay/docs/flows/payment-callback.md)

```markdown
# 支付回调

用户请求进 PayController。
PayService.create 向渠道发起扣款。
渠道可能把同一条回调打来多次。
PayService.handleCallback 入账前先问 IdempotencyGuard。
第一次入账。重复回调返回成功。
挡重的理由和代价见 docs/adr/0001。退款规则见 domain/payment.md，改回调时不打开。
```

### 领域规则 [`docs/domain/payment.md`](examples/order-pay/docs/domain/payment.md)

```markdown
# 支付里跨模块的不变量

退款金额不能超过这一笔原来的支付金额。
已支付的订单不能直接改成取消，要走退款。
回调挡重不写在这里，见 docs/adr/0001。
```

### 变更记录

[`docs/changelog/README.md`](examples/order-pay/docs/changelog/README.md) 只在知识变了时记一条。普通 bug 不记。

### 适配与边门

| 文件 | 作用 |
|------|------|
| [`CLAUDE.md`](examples/order-pay/CLAUDE.md) | 一行 `@AGENTS.md`，避免两份正文 |
| [`.cursor/rules/always.mdc`](examples/order-pay/.cursor/rules/always.mdc) | 每轮两句，不抄 AGENTS 正文 |
| [`CODEMAP.md`](examples/order-pay/CODEMAP.md) | 工具生成的符号索引，按行查阅 |
| [`docs/agent-notes/README.md`](examples/order-pay/docs/agent-notes/README.md) | 代理草稿。改代码以 `docs/adr` 为准 |
| [`docs/generated/README.md`](examples/order-pay/docs/generated/README.md) | 机器产物。人不要手改 |
| [`docs/conventions/README.md`](examples/order-pay/docs/conventions/README.md) | 几条禁止事项 |
| [`llms.txt`](examples/order-pay/llms.txt) | 没有对外文档站就删除 |
| [`.env.example`](examples/order-pay/.env.example) | 只有键名。真实密钥不入库 |

其余门牌文件：

| 文件 | 作用 |
|------|------|
| [`docs/README.md`](examples/order-pay/docs/README.md) | 第二层目录，写明何时打开下一层 |
| [`docs/architecture/README.md`](examples/order-pay/docs/architecture/README.md) | 全景、分层、package-map、参数的门牌 |
| [`docs/architecture/overview.md`](examples/order-pay/docs/architecture/overview.md) | 一张结构图。改单笔业务时不打开 |
| [`docs/architecture/module-dependencies.md`](examples/order-pay/docs/architecture/module-dependencies.md) | 谁能调谁 |
| [`docs/architecture/data-flow.md`](examples/order-pay/docs/architecture/data-flow.md) | 数据从哪条流程进去 |
| [`docs/architecture/params.md`](examples/order-pay/docs/architecture/params.md) | 公共参数的名字 |
| [`docs/modules/README.md`](examples/order-pay/docs/modules/README.md) | 指向 package-map 和各模块 README |
| [`docs/modules/auth/README.md`](examples/order-pay/docs/modules/auth/README.md) | 登录模块。改回调时不打开 |
| [`packages/web/AGENTS.md`](examples/order-pay/packages/web/AGENTS.md) | 子目录只写和根上不同的命令与禁区 |

## 先放哪些

先放已经有、一改就容易丢的那一格。缺的槽位跳过，不建空文件。

1. 根上 `AGENTS.md` 只列实际存在的目录。
2. 这周会改的模块，补 `package-map.md` 的一行和该模块 README。
3. ADR 只补确认过、一改就容易被改回去的那一条。
4. 流程只补正在改的那一条。
5. domain、conventions、changelog 有内容再加。

没发生过的决定不要写进 ADR。写进去之后，代理会把它当成必须遵守的历史。

## 官方文档

| 页面 | 链接 |
|------|------|
| Cursor 规则 | https://cursor.com/docs/rules |
| Claude Code 上下文窗口 | https://code.claude.com/docs/en/context-window |
| Claude Code 项目说明与自动记忆 | https://code.claude.com/docs/en/memory |
| Codex 怎样带上 AGENTS.md | https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide |
| AGENTS.md 约定 | https://agents.md/ |
