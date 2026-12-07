# awesome-design-md — 用品牌 DESIGN.md 让 Agent 生成一致的 UI

## 是什么

awesome-design-md（https://github.com/VoltAgent/awesome-design-md）是 VoltAgent 维护的公开精选集：从真实流行品牌网站逆向分析出的 `DESIGN.md` 文件合集，MIT 协议。每个文件把一个品牌的视觉语言编码成纯文本文档（颜色、字体、间距、组件、禁忌），丢进项目后，编码 Agent 就能按这个风格生成界面。

README 的定位：`AGENTS.md` 告诉编码 Agent「怎么建项目」，`DESIGN.md` 告诉设计 Agent「应该长什么样、什么感觉」。

覆盖约 11 个类别：AI 与 LLM 平台、开发者工具与 IDE、后端/数据库/DevOps、生产力与 SaaS、设计与创意工具、金融科技与加密、电商与零售、媒体与消费科技、企业与咨询、汽车，以及复古网页（Dell 1996、Nintendo.com 2001，可做年代感 UI）。

## 什么时候用

- 新起落地页 / App / 仪表盘，想快速定一个经验证的、协调一致的视觉方向时（按产品类型挑品牌：开发工具选 Linear、金融科技选 Stripe、文档类选 Notion、消费类选 Apple/Airbnb/Nike）。
- 想让 AI Agent（Claude Code、Cursor、v0、Google Stitch 等）多轮生成都守住同一套风格，而不是每轮重新描述外观时。
- 学习 / 教学设计系统，或做 vibe-coding 原型时。
- **不适合**把某品牌视觉身份原样照搬到商业产品上——见注意事项里的商标风险。

## 怎么安装 / 使用

**没有包、没有 CLI、没有安装步骤**——就是文件拷贝流程：

1. 在 README 的 Collection 里按类别挑一个品牌。
2. 取该品牌的 `DESIGN.md`：仓库 `design-md/` 目录里有，或 README 链接的 `getdesign.md` 品牌页（如 `getdesign.md/linear.app/design-md`）。
3. 把 `DESIGN.md` 复制到项目根目录。
4. 告诉 Agent 按它做，例如「按 DESIGN.md 建一个页面」/「follow DESIGN.md」。Agent 直接读 Markdown 即可，不需要 Figma 导出、JSON schema 或专用工具（README 的理由：Markdown 是 LLM 读得最好的格式）。

想给指定网站定制一份 `DESIGN.md`，README 提供经 `getdesign.md` 发起请求（含仅交付给请求者的私有请求；该服务的条款/价格未核实）。

## DESIGN.md 文件里有什么

按 Google Stitch 的 `DESIGN.md` 格式（README 链接到 stitch.withgoogle.com），分九节：

| # | 节 | 内容 |
| --- | --- | --- |
| 1 | Visual Theme & Atmosphere | 氛围、密度、设计哲学 |
| 2 | Color Palette & Roles | 语义名 + hex + 功能角色 |
| 3 | Typography Rules | 字体、完整层级表 |
| 4 | Component Stylings | 按钮、卡片、输入框、导航及各状态 |
| 5 | Layout Principles | 间距尺度、网格、留白哲学 |
| 6 | Depth & Elevation | 阴影系统、表面层级 |
| 7 | Do's and Don'ts | 设计护栏与反模式 |
| 8 | Responsive Behavior | 断点、触控目标、折叠策略 |
| 9 | Agent Prompt Guide | 快速颜色参考、现成提示词 |

每个文件分两层：机器可读的设计 token（YAML frontmatter / 代码块——颜色、字体、间距、圆角、组件属性，带 `{token.ref}` 引用）+ 解释性文字（每个选择为什么存在、何时用）。

Linear 的例子（经两个次级来源佐证）：画布 `#010102`（不是纯黑）、四级表面阶梯 `#0f1011 → #141516 → #18191a → #191a1b` 配 `1px #23252a` 细线、唯一强调色 `#5e6ad2` 只用在主按钮/焦点环/链接、80px 展示标题字重 600、字距 `-3.0px`。

## 注意事项

- **商标 / 法律风险**：README 声明文件「按原样」提供、无担保；提取的 token 是公开可见的 CSS 值，VoltAgent 不拥有任何网站的视觉身份。把品牌外观照搬到真实产品上有商标 / trade dress 风险——当作灵感与参考，不要当作克隆许可。
- **准确性是逆向工程，不是官方发布**：token 从公开网站提取、不是品牌官方发布的；可能错、可能过时（网站会改版）、可能不完整。生产使用前先对照品牌 live 站点核对 hex 值。
- **数量说法不一**：README 徽章称 134 份，Collection 列表约 140 条（含 2 个复古），早期第三方文章称 84 份——引用文件数前请重数 `design-md/` 目录，不要照抄数字。
- **预览文件存疑**：README 称每个站点附 `preview.html` / `preview-dark.html`（色板、字阶、按钮、卡片的可视化目录），但 2026 年 11 月的一份独立第三方审计称跑完 Google 的 `@google/design.md` linter 后发现 1,655 条警告（716 个孤 token、709 个未识别组件子键、201 条 WCAG 对比度告警）、10 个纯文字旧文件导出空 `@theme` 块、且已无任何 `.html` 预览文件。双方都未由我直接核实——**挑品牌时先确认 token 并检查该品牌是否还有预览文件**，不要断言任何一方。
- **专有字体**：很多品牌用定制 / 专有字体（如 Linear 的定制无衬线、SF Pro、Geist），不可自由分发；Agent 可能会替用 fallback。上线前换成有授权或开源的等价字体。
- **这不是技能/CLI**：尽管仓库徽章写着 "claude-skills"，它只提供设计文档，不是可安装的 Agent 技能或 MCP 服务器。不要与另一个仓库 `VoltAgent/awesome-claude-design` 混淆。
- 无 release / tag：通过仓库文件或 getdesign.md 使用，没有版本化包。
- 贡献：见 `CONTRIBUTING.md`；修错的颜色/token 或报 issue；提 PR 前先开 issue 讨论。

## 相关链接

- 仓库：https://github.com/VoltAgent/awesome-design-md
- 品牌页 / 定制请求：https://getdesign.md
- Stitch DESIGN.md 格式：https://stitch.withgoogle.com
