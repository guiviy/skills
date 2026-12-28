# Transitions.dev UI 动效库 + Motion Agent + Agent 技能

一句话：给 coding agent 用的 UI 动效全家桶——AI Motion Agent（扫代码库给动效打分并修）、66 个精制转场/动效的库（51 免费、15 Pro，CSS 与 React 即拷即用）、以及教 coding agent 用这些转场与动效规则的技能包；全部共用同一套 motion tokens（duration、easing、distance、blur、scale），所以全站动起来的手感一致。

官方仓库：https://github.com/Jakubantalik/transitions.dev
官网：https://transitions.dev （Library / Motion Agent / Skills / Builder / Docs 入口都在 README 顶部）
许可：自定义双许可（GitHub 标注 Other / NOASSERTION，2026-12-28 核查 README License 段与仓库 LICENSE 原文一致）：
- 转场与技能（`transitions/`、`skills/` 及站上发布的 CSS/React/TypeScript 片段）：可在不限数量的个人与商业项目里使用、修改、随产品交付给用户；唯一限制是不得把库本身再分发成竞品转场库/动效包。Pro/Business/Lifetime 计划下还可用于出售/赠送的模板、主题、starter kit（须是更大设计的一部分、只含实际用到的转场、保留代码里的 transitions.dev 注释）。
- 工具（`agent/`、`cli/`、`cli-legacy/`、`refine/`、`build/`、`scripts/`，含 transitions-agent 与 transitions-dev 包）：MIT。
- 网站设计、品牌、logo 不在上述许可内（LICENSE「Everything else」段）。
- 付费计划：免费转场与技能任何人（含公司）免计划可用；Pro 转场与付费 Agent 功能分 Pro（个人/自由职业者一人）与 Business（公司/团队，每人一席；公司付款或报销就必须是 Business）。

## 什么时候用

- 给网页/App 界面加精制微动效：卡片缩放、数字翻牌、通知徽章、菜单/弹窗/面板开关、页面切换、图标切换、成功勾选、错误抖动等，不想从零调 easing 与时长。
- 让 coding agent（Claude Code、Cursor、Codex、GitHub Copilot、Gemini CLI）写 UI 时自带动效规范：装它的 skills 后 agent 知道每个转场何时用、tokens 怎么取。
- 已有项目动效手感参差：用 Motion Agent 扫一遍打分（0-100）、把每个问题映射到修复 recipe，以 diff 或 PR 形式改。
- 不适合：视频/影视动效（这是 UI 界面动效）；要把整套库打包转售/做成竞品动效包（许可禁止）；Pro 的 15 个转场与付费 Agent 功能要付费计划，免费档先用 51 个。

## 里面有什么 / 核心功能

四件套（README 顶部表）：

- **Motion Agent**：扫代码库、动效打分 0-100、把发现映射到修复 recipe，以 diff 或 PR 落地；扫描本地确定性运行、无 AI、无账号。默认 Polish 模式保持 diff 小；`--mode revamp`（Business）装真正的库 recipe；任何改动都要用户确认才落。
- **Library**：66 个转场（51 免费、15 Pro），copy-ready 的 CSS 与 React，带 motion tokens 与 reduced-motion 守卫。README 列了前 12 个：Card resize、Number pop-in、Notification badge、Text states swap、Menu dropdown、Modal open/close、Panel reveal、Page side-by-side、Icon swap、Success check、Avatar group hover、Error state shake。每个是自包含片段：tokens 以 CSS 自定义属性挂在 `:root`、规则命名空间在 `t-*` 类下、带 `@media (prefers-reduced-motion: reduce)` 守卫，粘进任何项目套到任何组件。
- **Skills**：四个 agent 技能——`transitions-dev`（51 个免费转场、何时用哪个、motion tokens）、`transitions-polish`（调已有动效：duration/easing/distance/scale/blur 各自管什么）、`transitions-ds`（设计系统组件各状态的动效，从按钮、输入框到对话框、toast、tabs）、`transitions-ui-generation`（让 UI/标题/图片看起来像 AI agent 正在生成，自带一个零依赖 runtime、任意框架可用）。Pro 下 `npx transitions-dev skill` 装一个含全部 66 个转场的技能。
- **Builder / MCP**：Builder 用提示词、截图或库转场 AI 生成可交互 UI 组件；MCP 把 Builder 的 agent 放进你的 coding agent（Pro 与 Business）。

仓库结构：`transitions/`（每个转场一页 + 一份 Markdown recipe）、`skills/`（npx skills add 装的技能本体）、`agent/`（Motion Agent：CLI、GitHub Action、fix service）、`cli/`（transitions-dev CLI 源码，发布为 npm 包 transitions-dev，不含 Pro 源码、Pro recipe 走鉴权 API）、`build/`（从 index.html 生成 skills/transitions-dev/，改转场后跑 `npm run build`）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

```sh
# Motion Agent：扫一遍（本地、无账号）
npx transitions-agent

# 库：装单个免费转场（无需账号）
npx transitions-dev add card-resize

# 技能：装给 coding agent
npx skills add Jakubantalik/transitions.dev
```

以上只记录：`npx` 拉取执行、往项目里写文件、装技能都须用户确认后才做，不自行执行；Pro 相关命令会走浏览器登录/付费计划，未经用户确认不碰。

## 核心用法

Motion Agent（README 照录）：

```sh
npx transitions-agent                     # 扫描：动效分数、发现、修复 recipe
npx transitions-agent fix                 # 以 diff 形式提议修复，确认后应用
npx transitions-agent fix --pr            # 同上，开成 pull request
npx transitions-agent init-ci             # 给每个 GitHub PR 打分
```

库 CLI：

```sh
npx transitions-dev list                  # 看全部可用转场
npx transitions-dev add card-resize       # 装一个免费转场，无需账号
npx transitions-dev add --free            # 一次装全部免费转场
npx transitions-dev add --pro             # 装全部 Pro 转场（经浏览器登录）
```

也可以直接从官网复制片段粘进项目，把 `t-*` 类套到组件上。

技能：`npx skills add Jakubantalik/transitions.dev` 全装；加 `-s <skill>` 只装一个（如只装 transitions-polish 调已有动效）。

本地跑官网（仓库是静态站，README 照录）：

```sh
python3 -m http.server 8765
# 然后开 http://127.0.0.1:8765/
```

## 注意事项 / 限制

- 许可红线：转场可以随产品交付，但不得把库（或其实质部分）重新打包/转售/发布成竞品转场库、动效包或动画套件；模板/主题里用 Pro 转场有附加条件（见上许可段），保留代码里的 transitions.dev 注释。
- 免费/付费边界：51 个免费转场与免费技能免计划、免账号；15 个 Pro 转场、Builder MCP、`--mode revamp` 等是 Pro/Business 付费功能，CLI 本身不含 Pro 源码、走鉴权 API——不要试图绕过付费获取 Pro recipe。
- Motion Agent 的 fix/init-ci 会改代码/开 PR/加 CI：先看 diff 再确认，README 称「Nothing lands without your yes」，但仍须用户点头才跑。
- 片段自带 reduced-motion 守卫，粘贴时不要删；tokens 挂在 `:root`，与项目已有 CSS 变量重名时先核对。
- README 只列前 12 个转场，全部 66 个与每个的用法查官网 Library 页；技能内部规则查仓库 `skills/` 与官网 Docs，不要凭记忆编转场名或参数。
- 与本地已有动效/动画类技能（remotion、cinetic 等）定位不同：这是 UI 界面微动效 + agent 规范，不是视频渲染；选型时先分清做的是界面还是成片。
