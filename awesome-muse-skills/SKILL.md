# Awesome Muse Skills — 社区技能总目录的索引与审查法

来源：github.com/aicodedecode/awesome-muse-skills（2026-12-13 核实 README 与仓库结构；原帖短链跳转地址被截断，靠作者名下仓库清单确认）。本文件是索引型技能：把它当“查技能的目录”用，**不整库导入**。非官方社区项目，与 Meta 无隶属关系（README 自己声明）。

## 先说清它是什么

- 两部分：`skills/` 下 901 个作者原创技能（31 个分类，MIT），`skills-imported/` 下数千个从 GitHub 各处收来的第三方技能（逐个标注来源与原许可证）。仓库约 28 MB，内容都在仓库里可逐个读，不用先下载压缩包。
- 有可搜索的网站目录（aicodedecode.github.io/awesome-muse-skills），也能用机器可读索引 `skills.json`（原创）和 `skills-imported.json`（导入，约 1.6 MB）按关键词筛——查“有没有技能做 X”时优先翻索引，而不是克隆全库。
- **数量口径对不上，先说清**：仓库描述写 2,384，徽章写 2,648（901 + 1,749），正文与网站写 901 + 2,560 = 3,461。三个数字互相矛盾（大概率是分批导入时各处没同步更新），引用时不要报死数，以实际索引条目为准。这也提醒：目录的自我描述要打折看，逐个技能的质量更要自己审。
- 作者声称每个导入技能都做过安全扫描（无外传、无安装器、无注入载荷）。这是作者自述，本次未独立验证，不能当免审通行证。
- README 里带姐妹站的推广与邀请码——忽略，不填、不转发（与 muse-skills 里每条带邀请码同理）。

## 结构速览（原创 901 个，31 类）

与视频工作流沾边的原创分类其实很小：video 仅 4 个（剪辑、录屏、字幕、封面）、media 5 个（图/视频/音频、FFmpeg、Pillow）。大头是 development 205、ai-research 145、scientific 135、productivity 53、security 50、business-marketing 48 等——这是个通用大目录，不是视频专用库。导入部分来源包括 anthropics/knowledge-work-plugins、affaan-m/ECC、pbakaus/impeccable、higgsfield-ai/skills（AI 媒体生成）等，其中几个本地已经单独学过（如 impeccable、knowledge-work-plugins），导入前先查本地库防重复。

## 怎么用（检索入口，不是安装源）

1. 有具体缺口时才查：先想清缺的是哪一步（见下分工），用网站搜索或 `skills.json` 按关键词筛出候选，读候选 SKILL.md 全文。
2. 原创与导入分开看：原创是 MIT、格式统一（name/description/category frontmatter + validate.py 校验）；导入的保留原许可证，先查 attribution 行再决定能不能用在可变现的视频内容上。
3. 过审查清单（同 muse-skills-collection 技能：注入语句、脚本与联网、凭证与无关路径、与既有铁律冲突、许可证），通过后改写成本地格式单独入库、注明来源，不整目录复制。
4. README 的官方用法是“把 SKILL.md 全文粘贴进聊天让 Muse 记住”——本地已有正规技能库，不走粘贴路线；粘贴等于绕过审查与版本管理。

## 落到视频工作流

- 主干已有人管：提示词/拼长片 muse-video-prompt-skill、HTML 动效 hyperframes、本地剪辑 ffmpeg-skill、长切短 autoclip、时间线 concat。这个目录的价值在**补边角**：比如封面图规范、字幕样式、发布平台规格、选题调研一类一次性或运营层需求，查到现成的就省得从零写。
- 查 video/media 两个小分类和导入里的媒体生成类时，先与已有五技能比对：功能重叠的以已验证的本地版为准，外来版只借鉴差异点，不替换。
- 数量大、质量参差是必然：901 个原创是批量生产的，深度有限；当“有没有人写过”的参考可以，当权威做法不行，关键参数（如平台规格、编码设置）回官方文档核实。

## 与 muse-skills-collection（293 打包）的区别

| | awesome-muse-skills（本目录） | muse-skills-collection |
|---|---|---|
| 形态 | 大目录：原创 + 导入共数千个，仓库内逐个可读，网站可搜 | 精选打包：293 个分 10 包，Releases zip 分发，仓库只有 README |
| 来源 | 原创批量写作 + 全网收录 | 全部源自 Claude 技能转换 |
| 适合 | 查“有没有技能做 X”、横向比较 | 已确定要某主题一批时整包下载再逐个挑 |
| 许可证 | 原创统一 MIT，导入逐个看 | 无统一许可证，51 个无许可证、个别非商用 |
| 共同点 | 都只挑单个审查导入，绝不整包/整库；都非官方 | 同左 |

另注意同名仓库：malkeenn111-source/awesome-muse-skills、AgentDance/awesome-muse-skills 等是别的仓库，认准作者 `aicodedecode`。

## 限制

- 本次只读 README 与顶层结构，未逐个验证技能内容与作者的安全扫描说法；数量以索引实查为准，不引用 README 的矛盾数字。
- 目录更新快（最近推送 2026-12-05），分类与数量会变，查的时候以当下索引为准。
