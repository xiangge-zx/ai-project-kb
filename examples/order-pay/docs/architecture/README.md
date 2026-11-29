# architecture

整体架构写在这一层，不在仓库根上再放一份 ARCHITECTURE.md。

overview.md，系统全景，里面有一张结构图。改某一笔业务时先不打开。
module-dependencies.md，interfaces、application、domain、infrastructure 谁能调谁。跨层才打开。
package-map.md，一行一个一级模块。改某个模块时先看这一页。
data-flow.md，核心数据从哪条流程进去。步骤留在 docs/flows。
params.md，公共参数的名字。两个地方各写了一套数时才需要。

架构决策在 docs/adr，不放在这一层。
