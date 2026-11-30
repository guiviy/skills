# Univer — 可嵌入的开源 Office SDK（表格 / 文档 / 幻灯片）

## 是什么

Univer（https://github.com/dream-num/univer ，DreamNum 出品，Apache-2.0 核心，21k+ stars）是一个**用来把 Office 能力嵌进你自己产品里**的开源 SDK：电子表格、文档、幻灯片（另有 Bases 多维表、Boards、PDF），不是一个现成的在线办公软件。它是 Luckysheet（同团队的老牌网页表格库，已归档）的官方继任者，按现代架构重写：插件化架构、Canvas 渲染（大表格不卡）、自研公式引擎、同一套 **Facade API** 在浏览器和 Node.js 两端通用。

两种用法形态：

- **浏览器端**：在你的 Web 应用里嵌一个 Excel 级的表格/文档/幻灯片编辑器。
- **无头 Node.js 端**：在服务器上无界面地创建、读取、改写工作簿，跑公式计算——官方定位是「给 AI Agent 和自动化流水线用的 Office 基础设施」（自称 The Office Harness for AI Agents）。

功能分层：开源核心（Apache-2.0）覆盖公式、数字格式、筛选、排序、数据验证、条件格式、批注等；**协作、文件导入导出、图表、数据透视表在付费的 Univer Pro 层**。另有基于该 SDK 的 Univer Workspace（可自托管的工作区产品）与官方 CLI（`univer-cli`，面向 `.univer` 文件的终端创作/检查，带版本匹配的技能指引）。

## 什么时候用

- 自研产品里需要内嵌一个能编辑的真表格/文档，而不是贴个只读预览或跳去外部办公软件时。
- 后端要批量生成/处理报表：无头模式在 Node.js 里建工作簿、填数据、算公式、产出结果，给自动化和 Agent 工作流当「Office 手」。
- 以前用 Luckysheet 的项目要迁移——官方路径就是 Univer。

何时不用：只是想在线协作文档给人用（那是 AFFiNE / Univer Workspace 这类成品的事，SDK 是给开发者的）；以及强依赖 Excel 文件导入导出/多人协作又不想付费时——这两块在 Pro 层，先算清成本。

## 怎么接入

只存技能说明，不用现在装。要求 Node.js 20.19 / 22.12+（Vite 的门槛；纯无头只需 18.17+）、npm 7+。

**浏览器端 · Preset 模式（最快上手）**

```
npm create vite@latest univer-sheets -- --template vanilla-ts
cd univer-sheets
npm install @univerjs/presets @univerjs/preset-sheets-core
```

在页面里给一个有高度的容器，`main.ts` 里用 `UniverSheetsCorePreset` 起实例，再通过 Facade API 操作：

```
const univerAPI = FUniver.newAPI(univer)
univerAPI.createWorkbook({})
```

**浏览器端 · Plugin 模式（完全控制）**

逐个装需要的包（`@univerjs/core`、`@univerjs/sheets`、`@univerjs/engine-formula`、`@univerjs/docs`、`@univerjs/ui` 等），自己 `registerPlugin` 拼装、合并语言包、注册 Facade——包体更小、集成更深，代价是代码量大。

**Node.js 无头模式**

```
npm install @univerjs/core @univerjs/engine-formula @univerjs/sheets @univerjs/sheets-formula @univerjs/rpc-node
```

用 `createUniverOnNode` 建实例、注册 Sheets 与公式插件，公式计算可放进子进程 worker（`UniverRPCNodeMainPlugin`）；Facade API 与浏览器端同写法：建工作簿、拿活动表、批量写单元格。

**CLI 路线**

```
npm install -g univer-cli
univer doctor
univer skills get core     # 取与本机 CLI 版本匹配的操作指引
```

## 核心用法

- **一切皆插件**：功能 = 插件组合。先想清要哪些能力（只要表格？要不要公式 UI、数字格式、文档？），Preset 是官方配好的常用组合，Plugin 模式是自选。
- **只认 Facade API**：业务代码一律走 `FUniver.newAPI(...)` 拿到的门面对象操作工作簿/区域/公式，别直接摸内部服务——门面层是跨端一致且版本稳定的那层。
- **样式与语言包要跟插件配套引入**：Plugin 模式下漏引某个插件的 CSS 或 locale 是最常见的「装上了但显示不对」原因。
- **无头端注意注册顺序与浏览器专属插件排除**：Node 端有专门的插件注册表（官方 univer-sdk-skills 仓库里有 Node 后端技能与插件清单），UI 类插件不要注册进无头实例。

## 注意事项

- **开源边界要算清**：核心 Apache-2.0 免费，但导入导出 xlsx、协作、图表、透视表属 Pro（商业授权）；做产品选型时先按 Pro 的价格测算，别上线前才发现关键功能要付费。
- 版本演进快（1.0 于 2026-09 发布），插件包众多且需版本对齐：整套 `@univerjs/*` 锁同一版本，别混装。
- Canvas 渲染意味着无障碍与文本选择等行为与原生 DOM 表格不同，面向公众的产品要单独评估。
- 与 artifact / 文档类技能的分工：Muse 自带文档工具是「生成一份文件交付」；Univer 是「把可编辑的 Office 界面嵌进你自己的应用」，是产品开发选型，不是日常办公工具。

## 相关链接

- 仓库：https://github.com/dream-num/univer
- 文档：https://docs.univer.ai
- 官方 Agent 技能：https://github.com/dream-num/univer-sdk-skills
