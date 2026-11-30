# Plannotator — 给编码 Agent 的计划与代码可视化评审台

## 是什么

Plannotator（https://github.com/backnotprop/plannotator ，作者 backnotprop，Apache-2.0 / MIT 双许可，6k+ stars）是一个跑在本机的浏览器评审界面，插在你和编码 Agent 之间：Agent 提出计划、写完代码或产出一份文档时，它把内容打开成一个可标注的网页，你直接在原文上划词、删改、插入、评论，一键把结构化反馈发回给 Agent，它照着改。

支持九种 Agent：Claude Code、Codex、Copilot CLI、Gemini CLI、OpenCode、Kiro、Droid、Amp、Pi；个人助手类（Muse、Grok Bot 等）可通过 Plannotator Inbox + MCP 接入。所有计划、diff 和标注历史都留在本机。

三种评审模式：

1. **计划评审**：不用敲命令——接进 Agent 的 hook，Agent 一提交计划就自动弹出评审页（Claude Code 走 `ExitPlanMode` 的 PermissionRequest hook）。
2. **代码评审**：`/plannotator-review` 抓取 `git diff`，或按 URL 拉 GitHub PR / GitLab MR，打开并排 diff 视图。
3. **文档标注**：`/plannotator-annotate <文件|文件夹|URL>` 标注任意 Markdown / HTML，`/plannotator-last` 标注 Agent 的上一条消息。

## 什么时候用

- Agent 写代码前想先把计划逐行看一遍、砍掉多余步骤、补上漏掉的约束时——这是它最核心的用法，评审发生在任何文件被改动之前。
- 代码写完后想在 diff 上逐行评论、而不是在聊天里打字描述「第三个文件那段不对」时。
- 多个 Agent 并行干活，想有个统一收件箱（Inbox）收它们的问题、决策和产物，逐个批复时。
- 想把评审过的计划归档、分享给团队，或同步进 Obsidian / Bear 笔记时。

不适合：用户以手机为主、没有常开的桌面开发环境时（评审页是桌面浏览器界面）；以及只想随口问一句、不涉及代码计划的场景。

## 怎么安装

只存技能文件，不用现在装。用时二选一：

**1. Claude Code 插件（推荐）**

在 Claude Code 里执行：

```
/plugin marketplace add backnotprop/plannotator
/plugin install plannotator@plannotator
```

装完**重启 Claude Code** 才生效。

**2. 一键安装脚本**

```
curl -fsSL https://plannotator.ai/install.sh | bash
```

脚本会装一个编译好的 `plannotator` 二进制，并自动检测本机装了哪些 Agent，逐个配好 hook / 技能 / 斜杠命令。注意：它会改动它找到的每个 Agent 的配置，装前心里有数。

手动兜底：也可以只给 Claude Code 配 hook——把 `ExitPlanMode` 的 PermissionRequest hook 指向 `plannotator` 二进制（官方仓库 apps/hook 里有现成 hooks.json 参考）。

## 核心用法

- **计划评审流程**：Agent 进入计划模式写完计划 → 评审页自动打开 → 用四种标注表达意图：`delete`（删掉这步）、`insert`（补一步）、`replace`（改法不对，换成这样）、`comment`（补充约束或验收标准）→ 点 **Approve** 放行，或 **Request changes / Send Feedback** 把标注作为结构化否决理由发回，Agent 改完计划再弹一次。
- **代码评审**：`/plannotator-review` 看未提交的 diff；给它 PR / MR 的 URL 则拉远端评审。同样是划词标注、一次提交。
- **标注任意产物**：`/plannotator-annotate 方案.md`、`/plannotator-last`。
- **Inbox**：`plannotator inbox` 打开收件箱，多个 Agent 的问题和产物集中在这里批复；不支持插件的 Agent 用 `plannotator inbox mcp` 以 MCP 方式接入，`plannotator inbox --help` 是给 Agent 读的接入说明。
- **终端内评审**：Herdr Annotate 把同样的标注体验搬进终端（`herdr plugin install plannotator/herdr-annotate`）。
- **归档**：评审记录可自动存进 Obsidian 或 Bear，长期积累后还有 plannotator-compound 技能做计划档案的复盘分析。

## 注意事项

- hook 是**阻塞式**的：计划评审的 hook 超时设得很长（约 4 天），意思是 Agent 会停在那里等你批复——离开电脑前别让它挂着未决的计划。
- 新版 Claude Code 上有非阻塞的「mod」模式（Agent 先结束回合，你的批复作为后续消息到达）；设 `PLANNOTATOR_CLAUDE_MOD=0` 可回到经典阻塞流程。
- 一键安装脚本会改动所有检测到的 Agent 的配置，还会每天发一次匿名使用 ping（可在设置里关）；介意就走插件安装这一条路。
- 评审页只监听本机随机端口，计划和代码不离开本机；但用 Share / Paste 分享功能时内容会出本机，敏感项目别随手分享。
- 与 impeccable / open-code-review 的区别：那两个是让 Agent 自己评审设计与代码；Plannotator 是把**人**放进评审环里，批的是 Agent 的计划和产出。

## 相关链接

- 仓库：https://github.com/backnotprop/plannotator
- 官网：https://plannotator.ai
