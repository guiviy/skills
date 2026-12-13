# Remotion Skills — 官方 Agent 技能包（与 Remotion 本体分工）

来源：github.com/remotion-dev/skills（2026-12-13 核实）。短链跳转被截断为 `github.com/remotion-dev/s`，按任务名核对为此仓库。

## 是什么

- Remotion 官方维护的 Agent Skills 集合，把"在 Remotion 项目里干活的最佳实践"写成技能文件，给 Claude Code、Codex、Cursor、Kimi Code、OpenCode 等编码 Agent 用。
- 子技能：`/remotion-best-practices`（总包，不确定用哪个就用它）、`remotion-create`（新建项目/合成）、`remotion-markup`、`remotion-studio`、`remotion-render`、`remotion-maps`、`remotion-elements`、`remotion-captions`（字幕）、`remotion-saas`、`remotion-interactivity`、`remotion-docs`、`remotion-license`、`remotion-upgrade`、`remotion-multimedia`。

## 与 Remotion 本体技能的分工（重要）

- 第④组的 Remotion 本体技能讲框架本身：Composition、useCurrentFrame、Sequence、渲染命令、授权边界——"Remotion 是什么、怎么用"。
- 本技能是"给 Agent 装的官方规范包"：装进项目后 Agent 写 Remotion 代码时自动遵循官方最佳实践，减少幻觉 API 与过时写法。两者是说明书与随身教练的关系，不重复建档：查概念去本体技能，动手写代码前装这个包。

## 落到他的视频工作流

- 用 Remotion 做模板化段（片头、数据条、字幕卡、产品参数卡）时，先装技能包再让 Agent 写合成，返工率低；渲染出的段按 1280×720/统一 fps 与 Muse 片段拼接。
- `remotion-captions` 对口播字幕段、`remotion-render` 对批量出段尤其对口。

## 用法要点

```bash
npx remotion skills add          # 已在 Remotion 项目内；只写不装
npx skills add remotion-dev/skills   # 项目外用 skills CLI
gh skill install remotion-dev/skills # 或 GitHub CLI
npx create-video@latest --skills     # 新建项目时直接带上
```

- 技能包本身不渲染视频、不替代 Remotion 依赖；版本随 Remotion 演进，升级框架时同步更新技能（有专门的 remotion-upgrade 子技能）。
- 授权问题查 `remotion-license` 子技能与本体技能：Remotion 本体对个人/小团队免费、公司规模超阈值需付费 license，技能包不改变这一边界。

## 安装前提与成本

- 技能包免费获取；前提是 Node 项目与 Remotion 本体（授权边界见本体技能）。本次未安装、未建项目。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
