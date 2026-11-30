# Claude-BugHunter — 漏洞赏金与外部红队的技能包（仅限授权测试）

## 是什么

Claude-BugHunter（https://github.com/elementalsouls/Claude-BugHunter ，作者 Sachin Sharma / ElementalSoul，代码 MIT、技能内容 CC BY 4.0，26k+ stars）是一个给 Claude Code 用的**漏洞挖掘与外部红队技能包**：**85 个技能 + 16 个斜杠命令**，核心素材是 **681 个已公开披露的 HackerOne 报告模式**，归纳成 **24 个漏洞类别**（其中 608 个模式带逐条引用、可审计），外加企业身份与基础设施攻击矩阵、 engagement 文件夹脚手架，以及可选的 Burp MCP / HackerOne 集成。技能按话题自动触发——你用平常话描述在测什么，对应的技能就加载，不用按名点。

四层结构：

1. **Think（方法论）**：`bb-methodology`（五阶段非线性工作流：侦察 → 排序攻击面 → 挖掘 → 验证 → 报告）、`redteam-mindset` 等 5 个方法论技能，管操作纪律与批判性思考。
2. **Hunt webapps（打 Web 应用）**：58 个 `hunt-*` 技能，按漏洞类别给检测模式、payload、绕过表和漏洞链模板（SSRF、IDOR、OAuth、API 类问题等）。
3. **Hit the perimeter（打外围）**：约 10 个企业平台技能——M365/Entra、Okta、SharePoint、VMware vCenter、SSL-VPN 设备、云 IAM 配置错误、APK 管线等的 2024–2026 CVE 链与拿到凭据后的提权路径。
4. **Ship it（交付）**：`triage-validation`（提交前过 **7 问门**：是否在项目范围内、影响是否成立等）、报告写作（HackerOne / Bugcrowd 格式）、`evidence-hygiene`（证据卫生、PII 脱敏、越界反驳话术）。

另有 5 个侦察技能和一个不依赖 LLM 的 `cbh` 命令行运行器 / engagement 引擎（自动测绘目标攻击面、生成 engagement 文件夹）。

**明确不在范围内的**（作者自己划的线）：内网 AD 攻击、C2 框架、持久化、AMSI 绕过、iOS/内核/二进制 pwn。它只管「外部攻击面」——从互联网可达、在内网据点被拿下之前的部分。

## 什么时候用

- **在有明确授权的前提下**：参加漏洞赏金计划（在项目公布的 scope 内测）、对自有系统做安全测试、经客户书面授权的渗透/红队项目。
- 想让 Agent 按资深猎人的纪律干活而不是漫无目的乱扫时：先侦察排序、再按类别深挖、提交前过验证门、出符合平台规范的报告。
- 在合法练习平台上练手时：作者列明它在 DVWA、OWASP Juice Shop、Hacker101、testphp.vulnweb.com 等靶场上实测过。

**绝对不要用的场合**：对任何没有授权的目标做扫描、探测或利用——没有例外。技能包自己的 Authorization 章节写得很清楚：只测你拥有的、或有书面许可的资产。用户的既定规矩同样适用：学这个技能是为了懂攻防、做授权范围内的安全工作，不是拿去碰别人的系统。

## 怎么安装

只存技能文件，不用现在装。二选一：

**1. Claude Code 插件（推荐，更新跟随插件版本）**

```
/plugin marketplace add elementalsouls/Claude-BugHunter
/plugin install claude-bughunter@elementalsouls
```

85 个技能与 16 个命令以 `claude-bughunter:` 命名空间加载。

**2. 复制安装（多带 engagement 引擎）**

```
git clone https://github.com/elementalsouls/Claude-BugHunter
bash scripts/install.sh          # --all 可装到多个 harness
pipx install git+https://github.com/elementalsouls/Claude-BugHunter   # 装 cbh CLI
```

插件版用户想要 `cbh` 需单独装这一步；复制版自带。

## 核心用法

- **按 engagement 干活**：先用脚手架生成 engagement 文件夹，把**授权范围（scope）写死在里面**——哪些域名/资产可测、哪些明确禁测，先于任何技术动作。
- **顺方法论走**：侦察（资产发现与攻击面测绘）→ 按价值与可能性排序 → 按类别加载 `hunt-*` 技能深挖 → 每个发现先过 triage 的 7 问门再写报告。不要跳过验证门直接报：赏金平台最忌讳无效报告，砸的是账号信誉。
- **企业外围单独一层**：测 M365/Okta/VPN 这类目标时用对应的矩阵技能，注意它们带的是特定 CVE 链，时效性强，用前对照目标版本核对。
- **证据卫生**：截图/请求里先脱敏 PII 与凭据再进报告；`evidence-hygiene` 管这块，也管「被判越界时如何有据反驳」。
- **接 Burp**：需要代理抓包联动时开 Burp MCP 集成，Agent 的请求能进 Burp 的记录里复核。

## 注意事项

- **授权是红线中的红线**：只测自有资产或有书面授权、且在赏金项目 scope 内的目标；scope 外的一切——包括同公司的其他资产——都不碰。无授权的扫描与利用本身即可能违法，与「有没有造成损害」无关。
- **别高估效果**：第三方评测指出，项目自己的评估里这套技能在受测挑战上**没有测出明确增益**，其 engagement 引擎甚至默认关闭技能层——把它当纪律与知识库用（流程、模式库、报告规范是真材实料），别当「装上就能挖到洞」的保证，真正的判断仍靠人。
- 版本注意：85 技能 / 16 命令是 `main` 分支的数；打标签的发布版（v2.1）与 PyPI 包略旧，装哪版心里有数。
- 速率与礼仪：对赏金目标也要守平台的测试规范（限速、不碰真实用户数据、拿到能证明影响的最小证据就停），这些在方法论技能里有，照做。
- 与 security-audit-skill 的分工：那个是**防守向**——审自己的代码库找漏洞并修复验证；BugHunter 是**进攻向**——在授权范围内从外部测运行中的系统。攻防两侧都懂，才是完整的图景。

## 相关链接

- 仓库：https://github.com/elementalsouls/Claude-BugHunter
