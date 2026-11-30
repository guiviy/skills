# App Store Compliance — 上架前先把拒审原因查出来

## 是什么

app-store-compliance（https://github.com/mjmirza/app-store-compliance ，作者 mjmirza）是一套「提交前合规审计」工具包，目标是把苹果 App Store 和 Google Play 最常见的拒审原因，在你点提交之前就查出来。它有三层：

1. **Playbook（手册）**：按商店和主题拆开的 Markdown 文档——苹果拒审地图、Google Play 拒审地图、双店提交前清单、申诉手册，以及按 App 类型（订阅、社交、儿童、健康、游戏、AI、VPN 等）分流的拒审图谱。
2. **机器可读数据**：**125 个已记录的拒审模式**（含检测方法和修复办法，`data/rejection-patterns.json`）、隐私清单与 Data safety 检查、**117 个监管截止日期**（欧盟 AI Act、DSA、COPPA、年龄法等）。
3. **自动化**：一个 guard 扫描脚本（扫你的 iOS / Android 工程，给出 BLOCKED / CLEAR 结论）、元数据审计脚本（查商店 listing 的标题、关键词、描述、URL 等），以及一个供 AI 编码 Agent 使用的技能（在 Agent 里以审计流程运行，某些工具里是 `/app-store-audit`）。

网站版可在线读：mjmirza.github.io/app-store-compliance。它明确声明**不保证过审**——扫描能查的是代码和元数据层面的已知风险，审核员的人工判断它替代不了。

## 什么时候用

- 任何 iOS / Android App 准备提交 App Store 或 Google Play 之前，先跑一遍 guard + 清单，把「账号删除入口缺失、隐私声明与实际行为不符、演示账号不可用」这类最常见的可预防拒审挡在提交前。
- 已经被拒了：先对拒审模式库和申诉手册定位原因、照 fix 修，再决定是改后重提还是申诉。
- App 带订阅、UGC、儿童、健康、AI 等敏感类型时，按类型图谱逐项自查。
- 元数据（商店页文案）定稿前跑元数据审计：字符限制、竞品/他平台提及、价格与排名宣称、隐私政策与订阅条款链接缺失等都是高频雷。

不适合：已经上架运营中的合规监控（它是一次性提交前门禁，不是持续监控服务）；也不替代真正的法务审查。

## 怎么安装

只存技能文件，不用现在装。核心用法什么都不用装，git + bash 即可：

```
git clone https://github.com/mjmirza/app-store-compliance ~/repositories/app-store-compliance
bash ~/repositories/app-store-compliance/agent-os/hooks/app-store-compliance-guard.sh "/path/to/your/app"
```

路径指向放 Xcode 工程或 Android 工程的目录。想让编码 Agent 每次提交前自动跑：按仓库 README 的 Install 一节把 guard 装进你用的工具（Claude Code、Codex、Cursor 等均支持）的 hooks / 技能目录，约 1 分钟。

## 核心用法

- **看结论行**：扫描输出最后一行是裁决——`BLOCKED.`（有 critical 风险，逐条按每条下面的 `fix.` 修完再扫）、`CLEAR.`（代码层无 critical 风险，但还要做清单里的账号与 listing 检查）、`Rule pack STALE.`（规则包超过 60 天，先 `git pull` 更新再扫）、`NOT CHECKED.`（没找到 iOS/Android 工程或写不了扫描文件，路径给错了）。
- **元数据审计**（大量拒审其实出在 listing 文案，不在代码）：

```
bash scripts/pull-metadata.sh apple                 # 用 asc CLI 拉线上 listing 到 ./metadata
python3 scripts/metadata-audit.py ./metadata         # 审计苹果侧文案
python3 scripts/metadata-audit.py ./metadata --propose   # 给修改建议，不动源文件
python3 scripts/metadata-audit.py ./metadata/android --platform google   # Google Play 侧
python3 scripts/release-audit.py /path/to/app --metadata ./metadata      # 全量门禁：退出码 0 通过 / 2 阻断 / 3 不完整
```

- **被拒之后**：把拒审原文拿去对 `docs/MISTAKE-PATTERNS.md`（根因 + 申诉手册 + 真实案例）和拒审模式库，先分清是「改代码」「改元数据」还是「申诉」。
- **引用可核**：仓库自带 `scripts/verify-citations.py` 校验约 300 条指向苹果/谷歌官方来源的链接，规则过期或链接失效能自己发现。

## 注意事项

- `CLEAR.` 不是过审承诺：演示账号是否真能登录、后端是否在线、隐私声明是否与运行时行为（包括所有第三方 SDK）一致，这几件最高频的拒审原因里有一半要靠人按清单核。
- 规则时效：苹果与谷歌的政策会变，规则包超 60 天 guard 会自己报 STALE；引用具体条款编号前以官方 App Store Review Guidelines 与 Play 政策中心原文为准。
- 仓库内引用的拒审率等统计数字是其作者的汇编，未经独立核实，引用时注明出处、别当官方数据。
- 与用户现行工作的关系：影盒等自研 App 若将来要上架，这套就是提交前的标准自查流程；当前只存技能，不动工。

## 相关链接

- 仓库：https://github.com/mjmirza/app-store-compliance
- 在线版：https://mjmirza.github.io/app-store-compliance
