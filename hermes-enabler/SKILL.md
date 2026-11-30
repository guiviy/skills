# HermesEnabler — 在普通 Apple Watch 上启用 Hermès 表盘

## 是什么

HermesEnabler（https://github.com/pookjw/HermesEnabler ，作者 pookjw / Jinwoo Kim，MIT，2k+ stars）是一个开源小工具，让**任何 Apple Watch 都能用上爱马仕（Hermès）版专属表盘**——这些表盘本来只随 Apple Watch Hermès 款硬件附带。原理：它修改系统里决定设备权益的 MobileGestalt 条目，让表盘选择器把当前手表认成 Hermès 版，从而放行那些表盘。当前是第 2 代（HermesEnabler 2），仓库还自带一个给编码 Agent 用的技能市场（`.agents/plugins/marketplace.json` 里的 `hermes-enabler` 插件，覆盖构建、签名安装、排障、贡献流程）。

支持范围很窄且随版本变：当前 README 口径为 **watchOS 27.0 至 27.3 beta 1**；watchOS 26 明确不支持（早期版本试过实验支持，用户反馈不可用，已撤下）。不支持的版本就用作者提到的替代工具 Clocky（以仓库说明为准）。

## 什么时候用

- 有普通版 Apple Watch、就想要 Hermès 表盘的样子，又不想为表盘换一台 Hermès 款时。
- 研究 watchOS 设备权益机制（MobileGestalt 如何门控功能）的现成参考实现时。

何时不用：watchOS 版本不在支持窗口内（硬上大概率失败）；手表是日常唯一设备且不能承受折腾风险时——它毕竟在改系统配置，作者自己的口径是「Use at your own risk」。

## 怎么安装

只存技能说明，不用现在装。前提：iPhone 已与目标 Apple Watch 配对，且手表在支持的 watchOS 版本上；iPhone 与手表都要开**开发者模式**（设置 → 隐私与安全性 → 开发者模式，开后重启确认）。

**macOS 路线**

1. 从 Releases 下 IPA。
2. 用 Sideloadly 安装：Mac 上打开 Sideloadly，连线插 iPhone，拖入 IPA，输入 Apple ID 签名安装。
3. iPhone 设置 → 通用 → VPN 与设备管理，信任自己的开发者证书。
4. 在 iPhone 的 Watch App → 我的手表 → App 里把 HermesEnabler2 装到手表上。
5. 在手表上打开 HermesEnabler2，按 App 内步骤操作。

（也可以用 Xcode 打开 `HermesEnabler2.xcodeproj`，选自己的手表为运行目标直接 Run。）

**Windows 路线**

用社区工具 WatchBridge（与苹果和本项目均无隶属关系）：先装 iTunes 或微软商店的 Apple Devices 以获得 Apple Mobile Device Service，再按 WatchBridge 流程准备开发者模式并签名安装 IPA。社区还有 iloader 分支等替代装法（见仓库 Issue #54 的实测记录），但环节多、坑多，非必要优先 Mac 路线。

## 核心用法

- 装好后在手表端 App 里按引导一步步走，它会先备份原始 MobileGestalt 再做修改。
- **卸载前必须先在 HermesEnabler2 里恢复 MobileGestalt 备份**，再删 App——顺序反了可能把系统状态留成改过的样子。
- 版本跟进：watchOS 每次升级都可能让它失效或需要新版本适配，升级系统前先看仓库 README 的支持窗口更新到哪。

## 注意事项

- **免费 Apple ID 的描述文件 7 天过期**：侧载安装的应用一周后需要重新签名安装，这是苹果免费开发签名的通用限制，不是这个工具的毛病。
- 改系统配置类工具的固有风险：操作前确保备份已生成；手表系统大版本升级前先恢复原状更稳妥。
- 只用仓库 Releases 的原版 IPA，不要用别人重签名/改包名流传的版本（社区实测安装器会拒绝被改过的包，且来路不明的包有安全风险）。
- 与用户现行设备的关系：用户主力是安卓手机，本技能属「知道有、被问到能说清」的储备知识，真要装需要一台在支持窗口内的 Apple Watch + iPhone 配合。

## 相关链接

- 仓库：https://github.com/pookjw/HermesEnabler
- 发布页：https://github.com/pookjw/HermesEnabler/releases/latest
