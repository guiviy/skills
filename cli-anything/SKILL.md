# CLI-Anything — 让任何桌面软件变成 Agent 可操作

## 是什么

CLI-Anything（https://github.com/HKUDS/CLI-Anything，CLI-Hub：https://clianything.cc/）是香港大学团队的开源项目（Apache 2.0，68k+ stars，另有 arXiv 技术报告）：给桌面软件自动生成「Agent 原生 CLI + SKILL.md」，让编码 Agent 能像调命令行一样直接操作原本只能靠鼠标点的软件。

核心思路：现在的软件是给人用的，未来的用户是 Agent。项目用 7 阶段全自动流水线给每个软件做一个 harness（CLI 封装 + 技能文档 + 测试），覆盖安装、会话管理、预览 / 实时预览 / 轨迹循环和 SKILL.md 生成；社区已贡献了几十个软件的 harness，注册表持续更新。

## 什么时候用

- 想让 Agent 直接操作某个桌面软件，而不是只能口头指导你点鼠标时——例如：
  - **ComfyUI**：让 Agent 跑工作流、出图（已有 comfyui harness；与本地 comfyui 技能互补）。
  - **Kdenlive / Shotcut**：让 Agent 剪视频时间线、套工程（已有 kdenlive、shotcut harness）。
  - **OBS Studio**：让 Agent 控制录制 / 直播场景（已有 obs-studio harness）。
  - **Blender / FreeCAD / GIMP / Krita / Audacity / MuseScore**：建模、修图、音频、乐谱（均有 harness）。
  - **LibreOffice / Calibre / Zotero / Joplin / Obsidian**：文档、电子书、文献、笔记（均有 harness）。
  - **MiniMax**：聊天 / TTS 工作流（已有 minimax harness）。
- 想把多个软件或 API 统一成一个 CLI 入口时。
- 想给某个还没被覆盖的软件提需求（wishlist）或自己贡献一个 harness 时。

不适合：只需要查资料、写文档的纯文本任务（不需要调软件）；软件本身已有官方 MCP / CLI 且够用时，优先用官方的。

## 怎么安装

只存技能文件，不用现在装。用时分两步：

**1. 装 CLI-Hub（浏览、安装、管理所有社区 CLI）**

- `pip install cli-anything-hub`，然后 `cli-hub install <名字>`，例如 `cli-hub install comfyui`、`cli-hub install kdenlive`、`cli-hub install obs-studio`。
- 注册表见 `registry.json` / `public_registry.json`，也可在 https://clianything.cc/ 网页上浏览。

**2. 给编码 Agent 装对应的技能**

- 统一入口：`npx skills add HKUDS/CLI-Anything --skill <技能名> -g -y`，所有 SKILL.md 都在仓库顶层 `skills/` 目录下。
- 也支持 Claude Code、Pi、OpenCode、Goose、Qoder、OpenClaw、Cursor、Codex、Hermes、Reasonix、GitHub Copilot CLI 等宿主（见 README 的 Quick Start，按宿主选命令）。
- 装完后直接对 Agent 说自然语言需求，例如「用 Blender 建一个轨道中继无人机并预览」「用 Kdenlive 按这个时间线剪一段」。

**自己生成新 CLI（进阶）**：仓库提供 7 阶段流水线和 HARNESS.md 标准 playbook（关键经验教训都在里面），按 playbook 给目标软件生成 harness、写测试、产出 SKILL.md；通过评审合入后进公共注册表。

## 核心用法

- **先查注册表再动手**：去 CLI-Hub 或 `registry.json` 确认目标软件已有 harness，避免重复造轮子；已有的包括 3MF、Audacity、Blender、浏览器、Calibre、ComfyUI、Draw.io、FreeCAD、GIMP、Godot、Inkscape、Kdenlive、Krita、LibreOffice、MuseScore、n8n、Obsidian、OBS Studio、QGIS、Shotcut、Zotero、Zoom 等。
- **预览循环**：harness 支持 preview（先看效果）、live preview（实时看）、trajectory（按轨迹迭代）三档，先用便宜的预览确认方向，再跑完整生成。
- **按需装技能**：不要全量装几十个技能，只装当前任务要用的那一两个（comfyui、kdenlive、obs-studio……），用完可卸。
- **测试背书**：每个合入的 harness 都有单元测试和真机 E2E 证据（例如 Obsidian CLI 48 个单元测试 + 7 个 E2E），优先选测试通过的；README 的 Test Results 列了通过情况。
- **安全注意**：harness 直接操作系统上的软件和文件，跑之前确认命令只动目标工程目录；涉及写盘、联网的操作先小范围试。

## 注意事项

- 生成式 CLI 依赖目标软件装在本机：例如 Blender harness 要本机装 Blender，Kdenlive harness 要本机装 Kdenlive；先装软件，再装 harness。
- 部分 harness 仍在完善中（README 标了 Limitations 和 Roadmap），新合入的先看它的测试和 E2E 证据再信任。
- 这是研究型开源项目（HKU），不是商业产品；遇到问题去仓库提 issue 或看 Discussions，别指望一对一支持。
- 与 agent-browser 技能的区别：agent-browser 是让 Agent 操作「浏览器里的网页」，CLI-Anything 是让 Agent 操作「本机桌面软件」；两者互补。
- 与 chrome-devtools-mcp 的区别：后者专精 Chrome 调试，CLI-Anything 覆盖面是几十个桌面软件。

## 相关链接

- 仓库：https://github.com/HKUDS/CLI-Anything
- CLI-Hub：https://clianything.cc/
- 技术报告：见仓库 README 的 Tech Report 徽章（arXiv）
