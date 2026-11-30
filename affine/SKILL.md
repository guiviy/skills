# AFFiNE — 开源本地优先知识工作区（文档 + 白板 + 数据库）

## 是什么

AFFiNE（https://github.com/toeverything/AFFiNE ，TOEVERYTHING 出品，70k+ stars）是一个开源知识工作区，主打把三样东西融在同一块画布上：**文档、白板、数据库**。它的核心理念是「同一份内容，两种面孔」——每个页面既可以是结构化的块编辑文档（Page 模式），一键切成无限白板（Edgeless 模式），同一批内容块（富文本、便签、图形、思维导图、嵌入网页、多视图数据库）在两种视图里共用。定位是 Notion + Miro 的开源替代。

关键特性：

- **本地优先**：数据默认存本机（CRDT 文档，底层是自研的 OctoBase / y-octo），离线可用；云同步与实时协作是可选叠加层。
- **全平台**：Web、Windows、macOS、Linux 桌面端，iOS / Android 移动端；编辑器框架 BlockSuite 独立开源（MIT）。
- **数据库块**：表格、看板等多视图，直接嵌在页面里做项目跟踪。
- **可选 AI**：AFFiNE AI 是附加的 copilot，横跨文档与白板两种模式。
- **可自托管**：官方 Docker 镜像跑 Community Edition。

许可证要分清：客户端与大部分代码 MIT；**后端服务器代码是 AFFiNE Enterprise Edition 许可**——个人/开发用途可免费用，自托管 Community Edition 是 MPL-2.0，企业版功能与团队生产部署需要订阅。

## 什么时候用

- 想要一个数据在自己手里、能离线、还能自托管的 Notion 替代，同时又经常要画白板/脑图，不想在两个工具之间搬内容时。
- 做项目知识库：文档、看板、资料画布放一个工作区里互相链接。
- 团队协作但不想把数据放第三方云：自托管一台，全员连自己的服务器。

何时不用它：只想要极简纯文本笔记（它偏重）；或者需要 1.0 级别的稳定性承诺——它仍是 0.x（约 v0.27），功能在快速演进。已有顺手的 Obsidian 工作流的人，可以先拿它做白板/协作那一块，不必整体迁移。

## 怎么接入

只存技能说明，不用现在装。四条路按需求选：

**1. 直接用官方云（最省事）**

打开 https://app.affine.pro 注册即用，有免费档（本地工作区不限量、基础云功能）；Pro / Team 是付费档。

**2. 桌面 App**

GitHub Releases 下对应平台安装包；macOS 可 `brew install --cask affine`。本地工作区不需要账号，账号只用于云同步和加入服务器。

**3. 自托管（Docker）**

```
wget -O docker-compose.yml https://github.com/toeverything/affine/releases/latest/download/docker-compose.yml
docker compose up -d
```

（镜像为 `ghcr.io/toeverything/affine-graphql:stable`；具体环境变量与升级方式以官方 self-host 文档为准：docs.affine.pro/self-host-affine。）

**4. 开发者嵌入**

编辑器框架 BlockSuite 可单独集成进自己的产品（MIT），这是 AFFiNE 区别于普通笔记软件的一点：它既是成品，也是可复用的编辑器底座。

## 核心用法

- **一个页面两副面孔**：先在 Page 模式把内容写成结构化文档，需要发散时切 Edgeless 把同一批块拖成画布；数据库块在两种视图里都是同一个数据源。
- **组织方式**：Workspace（隔离的空间）→ Page（文档或白板）→ 子页面嵌套；页面间用链接与反向链接织网。
- **数据库做轻项目管理**：表格录数据、看板看状态，省掉再开一个任务工具。
- **同步策略**：纯本地工作区零账号；要多端同步再开云同步或连自托管服务器，CRDT 保证多端改动不冲突。

## 注意事项

- **仍是 pre-1.0**：版本迭代快，偶有破坏性变化；重要知识库无论用哪种形态都要有自己的备份/导出习惯。
- **许可证分层**：自托管给团队做生产用之前，先看清 EE 许可对团队席位的条款，别默认全免费。
- **遥测**：App 默认开使用数据与错误上报，介意在设置里关掉。
- 与 obsidian-skills 的分工：Obsidian 是纯本地 Markdown 文件库（文件在你手里、插件生态大）；AFFiNE 强在文档与白板融合、实时协作和自托管服务化。两者是不同取向，不必二选一互斥。

## 相关链接

- 仓库：https://github.com/toeverything/AFFiNE
- 官网：https://affine.pro
- 文档：https://docs.affine.pro（自托管指南在 /self-host-affine）
