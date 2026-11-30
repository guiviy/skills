# Stitch Skills — 让编码 Agent 驱动 Google Stitch 做 UI 设计

## 是什么

Stitch Skills（https://github.com/google-labs-code/stitch-skills ，Google Labs 官方，Apache-2.0，12k+ stars）是一套按 Agent Skills 开放标准写的技能库，教编码 Agent 操作 **Google Stitch**（谷歌的 AI UI 生成工具：给一句话或一张图，生成界面设计稿和 HTML）。技能本身不生成设计，它们指挥 Agent 调用 **Stitch MCP 服务器**完成生成、改稿、套设计系统、把设计稿转成代码等动作。

共 16 个技能，分三个插件：

- **stitch-design**（设计）：`generate-design`（文/图生界面）、`code-to-design`（把现有 App 搬进 Stitch）、`manage-design-system`（设计系统管理）、`extract-design-md`、`extract-static-html`、`upload-to-stitch`。
- **stitch-build**（落地）：`react-components`（设计稿转 React 组件）、`react-native`、`react-vite-dashboard`、`remotion`（生成产品走查视频）、`shadcn-ui`。
- **stitch-utilities**（工具）：`design-md` / `site-md`（写 DESIGN.md / SITE.md 规格）、`enhance-prompt`（润色设计提示词）、`stitch-loop`（循环生成多页站点）、`taste-design`（品味向设计生成）。

兼容 Codex、Antigravity、Gemini CLI、Claude Code、Cursor；OpenCode 需手动安装。

## 什么时候用

- 想让 Agent 直接产出成套的 UI 界面稿、并接着转成 React / React Native 代码时（设计→代码一条龙）。
- 已有 App 想反向导入 Stitch 里改版、换设计系统时（`code-to-design` + `manage-design-system`）。
- 做多页站点原型，想用 `stitch-loop` 一页页滚出来时。
- 少数技能不依赖 Stitch 也能单独用：`shadcn-ui`、`extract-design-md`、`extract-static-html`、`taste-design`。

不适合：完全不用 Stitch 的项目——16 个技能里 11 个要调 Stitch MCP 或 API，没 Stitch 账号和 API key 就是空转。

## 怎么安装

只存技能文件，不用现在装。前置条件：先在 Agent 环境里配好 **Stitch MCP 服务器**（需要 Google 账号与 Stitch API key），技能才有东西可调。

**1. 插件整装（推荐）**

Codex：

```
codex plugin marketplace add google-labs-code/stitch-skills --ref main \
  --sparse .agents/plugins \
  --sparse plugins/stitch-design \
  --sparse plugins/stitch-build \
  --sparse plugins/stitch-utilities
```

然后在插件市场里按需装 `stitch-design` / `stitch-build` / `stitch-utilities`。

Claude Code 与 Cursor：

```
npx plugins add google-labs-code/stitch-skills --scope project --target claude-code
npx plugins add google-labs-code/stitch-skills --scope workspace --target cursor
```

**2. 按技能单装**

```
npx skills add google-labs-code/stitch-skills
```

技能之间有依赖关系（例如生成类技能依赖 design-md 规格），单装时要把依赖一并带上。

**3. OpenCode 手动装**

把需要的技能文件夹拷进 `.opencode/skills/`（它也识别 `.claude/skills/` 与 `.agents/skills/`），再在 `opencode.json` 里手动加 Stitch MCP 的远程条目。

## 核心用法

- **生成界面**：让 Agent 用 `generate-design` 按描述生成屏幕；先用 `enhance-prompt` 把模糊需求润成合格的设计提示词，质量差很多。
- **定规格再生成**：先写 `DESIGN.md`（设计系统规格）和 `SITE.md`（站点结构），再批量生成，多页之间风格才统一。
- **设计转代码**：`react-components` 把 Stitch 屏幕转成 React 组件（带校验脚本）；移动端用 `react-native`；要演示视频用 `remotion`。
- **改现有 App**：`code-to-design` 把现有代码导入 Stitch → 在 Stitch 里改稿 → 再转回代码。
- **多页循环**：`stitch-loop` 按 SITE.md 一页一页生成整站。

## 注意事项

- 这是 Google Labs 实验项目，技能和 Stitch 本身都在快速变化，接口和技能名可能随版本调整；装前看一眼仓库 README 的最新版。
- Stitch 生成走谷歌云端，需要联网和 Google 账号；生成额度、API key 的申请方式以 Stitch 官方为准。
- 与 hallmark / impeccable 的分工：那两个是 Muse 自己直接写页面代码并评审；Stitch 路线是先在 Stitch 里出设计稿、再转代码，适合想先看设计稿再落地的场合。

## 相关链接

- 仓库：https://github.com/google-labs-code/stitch-skills
- Stitch：https://stitch.withgoogle.com
