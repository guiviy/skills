# Archify：把想法/系统/问题变成可交互的 HTML 图

一句话：给 AI agent 用的开源技能（Apache-2.0，免费），一句话描述即可生成可探索、可定制、可分享的交互式 HTML——从旅行行程、学习地图到复杂系统架构。

官方仓库：https://github.com/tt-a1i/archify

## 什么时候用

- 画架构/流程图：10 种图类型——Architecture、Workflow、Sequence、Data Flow、Lifecycle、ERD、Class、Tree、Timeline、Waterfall。
- 一页纸答疑（explainer）：结论先行、每问一面板，含表格/步骤/图表/代码与经校验的图，4 种样式、深浅主题，可导出 PNG/WebP/JPG 长图或打印 PDF。
- 读真实仓库出图：源代码背书的架构图（节点可开源码卡，钉在具体 commit）；Architecture Diagnosis 查依赖环、耦合、复杂度热点、层规则违例（支持 JS/TS、Python、Java、Go、Rust、C、C++，产物为单个离线 HTML）。
- 讲解与分享：Story 模式带时间线字幕走查，可导出 1080p 60fps 视频（WebM/MP4）；PR/MR walkthrough 在图上标变更、可附到 GitHub PR / GitLab MR。

## 安装方式（仅记录，需用户确认后才装）

适配 Cursor、Claude Code、Codex CLI、OpenCode 等。给 agent 粘一句话让它装：

```text
Install Archify for me by reading https://raw.githubusercontent.com/tt-a1i/archify/main/llms.txt
```

或无提示安装（`--agent` 可重复指定目标，`--copy` 为拷贝而非软链；默认含 `archify-pr` 伴随技能）：

```bash
npx -y skills@latest add https://archify.si --skill archify --skill archify-pr --agent cursor --global --copy --yes
```

免安装试用：`npx skills use tt-a1i/archify@archify --agent codex`。各表面安装位置：Claude Code `~/.claude/skills/`、Codex `~/.agents/skills/`、opencode `~/.config/opencode/skills/` 等；Claude.ai 上传 `archify.zip`（能力取决于沙盒 Node.js）。当前稳定版 v3.3.5（README 标注）。

## 核心用法

装好后直接对 agent 描述，不需要仓库：

```text
Use Archify to diagram a web request: Browser calls the API,
the API checks Redis, and a cache miss queries PostgreSQL and fills the cache.
```

后续用对话迭代：“Add authentication”、“Highlight the cache-miss path”、“Switch to the light theme”。读仓库出图则让 agent 先分析仓库再画（建议 8–12 个核心组件、一条主路径、外部依赖与信任边界，细节放卡片不堆边）。

底层是类型化 JSON IR + 校验后交付，仓库内零依赖 CLI 可直接用：

```bash
node archify/bin/archify.mjs doctor
node archify/bin/archify.mjs guide "Show an API request with Redis cache miss"
node archify/bin/archify.mjs validate workflow examples/agent-tool-call.workflow.json --quality showcase --json
node archify/bin/archify.mjs deliver workflow examples/agent-tool-call.workflow.json /tmp/workflow.html --quality showcase --open --json
node archify/bin/archify.mjs compare architecture base.json head.json architecture-delta.html --json
```

- `guide` 帮选图类型；`validate/deliver --json` 失败时给稳定规则码、具体对象、实测证据与受支持的修复手段，只按 `diagnostics[]` 的 `supportedFixes` 修（技能内限两轮修正）。
- 交付是原子校验：schema、布局、HTML/SVG、路由、标签净空全过才替换上一个好文件；`preview` 是仅 loopback 的桌面预览，盯一个 JSON、只刷新通过校验的版本。
- 产物是自包含单个 HTML，下载打开即可交互（节点详情、路径探索），查看者无需装 Archify；外链/地图链接需联网。查看快捷键：`?` 图指南、`/` 找节点、`R` 路由、`L` 角色透镜、`F` 演示、`S` 样式、`T` 主题、`E` 导出。
- explainer 默认 `offer` 模式（先聊天答、复杂问题每会话至多建议一次）；在 agent 全局规则文件加 `[archify explainer: on-demand|proactive|always-on]` 可改默认。`archify-pr` 只对实质 diff 在备 PR 时提议，小改动保持沉默，加 `[archify pr: on-demand]` 可关提议。
- 设置在 JSON 的 `meta` 里：`locale`（内置 en/zh-CN/zh-TW/es/ko/ar/ru 等）、`animation`、`visual_preset`。

## 注意事项 / 限制

- 它不是通用绘图编辑器或 Mermaid 主题：自动解析 Mermaid、托管分享、WYSIWYG 编辑明确不在当前范围；Architecture 可选 `layout.mode: "auto"` 自动布局，其他图型按各自渲染规则。
- 交互只复用作者写明的节点与关系，不臆造拓扑、不声称运行时影响；Timeline/Waterfall 示例数据是示意，真实时间须来自日志/trace。
- 更新检查：可能 GET 固定稳定版 manifest 只为提醒，绝不自动下载安装；设 `ARCHIFY_UPDATE_CHECK_DISABLED=1` 可关联网与提醒状态写入，`--no-update-notice`/`ARCHIFY_UPDATE_NOTICE_DISABLED=1` 关页面通知。
- 第三方在线服务与付费计划由各自运营方负责，不代表 Archify；官方渠道为 archify.si 与 GitHub 仓库，项目本身免费开源。
- Architecture Diagnosis 在交付仓库架构图后只会介绍、要用户点头才跑；从已装技能直接运行、无需额外安装。
