# Cinetic 电影感发布片 / 动效设计（代码驱动）

一句话：给 coding agent 用的动效设计技能（Cinetic v3 / Cinetic Studio）——给它一份发布、功能演示、产品更新或讲解片的 brief，它帮 agent 写脚本、做动画、按音乐剪辑、检查导出，最终交付成片和可改的源码。

官方仓库：https://github.com/Leonxlnx/cinetic
许可：MIT（© 2026 Leonxlnx，README License 段与 GitHub 页面标注一致，2026-12-21 核查）。注意例外：Studio 声音目录链接的录音各有自己的条款，用哪首查哪首的许可并按要求加 credits；仓库的 launch film 与第三方素材与技能包是分开的。

## 什么时候用

- 做产品发布片、功能演示、产品更新片、讲解/科普短片，想要电影感动效且成片可改（交付影片 + 可编辑源码）。
- 已有参考片的某个时刻想借鉴：告诉 agent 研究哪个 moment，它可对比本地文件的时间与运动，同时做原创 artwork（README 称可无参考直接开工）。
- 想要代码驱动、可复现、可逐帧检查的动效流程，而不是一次性生成视频。
- 不适合：真人实拍/生成式视频镜头（这是代码动画+剪辑）；只想要现成模板套字时也偏重——它的卖点是导演式流程（脚本、排字、合成、配乐、节奏复核、导出检查）。

## 里面有什么（README 的 Inside v3）

- 发布导演（Launch direction）+ 定时脚本排练（timed script rehearsal）：先定什么先动、脚本按时间排练。
- 排字与动效（Lettering and motion）：实测基线、轮廓与间距，决定切镜时什么保持不动。
- 八种合成效果（Eight compositing effects）：带可运行示例、遮罩与 timing，解决一个镜头怎么变成下一个。
- 本地听音室（local listening room）：匹配电平、切换音轨、单独检查效果，选配乐。
- 节奏复核（Pace review）、并排播放（side-by-side playback）、导出检查（export checks）：判断哪里该慢下来、导出是否合格。
- 默认横屏 1920×1080、60 fps；其他尺寸或时长在 brief 里写明。
- 仓库含 `skills/`（Studio 技能本体）、`examples/`、`docs/`、`evals/`；插件版同时含 Studio 与 Cinetic 2 Remotion kit——新片用 Cinetic Studio，旧项目可继续用 `cinetic`。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

三选一，不要叠装：

独立技能（终端运行）：
```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```
或把仓库 `skills/cinetic-studio` 复制进 agent 的 skills 目录；v3 download 里有同一文件夹的 ZIP 与 `.skill` 文件。保持文件夹名与内容完整。

Codex 插件（终端运行）：
```sh
codex plugin marketplace add Leonxlnx/cinetic
codex plugin add cinetic@cinetic
```

Claude Code 插件（在 Claude Code 内逐条运行）：
```
/plugin marketplace add Leonxlnx/cinetic
/plugin install cinetic@cinetic
```

本地渲染工具：导演指南可配自己的渲染器；自带本地工具用 Python 3.10+ 与带 libx264、ffprobe 的 FFmpeg。完整依赖在影片项目的 Python 环境里装：
```sh
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
```
以上命令只记录：`npx` 拉取执行、插件 marketplace 添加、pip 装包都须用户确认后才做，不自行执行。

## 核心用法

1. 给 brief：README 示例句式「Use $cinetic-studio to make a 20-second feature film for ... Deliver the movie with music, sound effects, credits and editable source.」——写清时长、主题、要传达的对比点、交付物（音乐/音效/credits/可编辑源码）；无声讲解就写明无声也要讲清。
2. 有参考就指明研究哪个时刻；没有也能开工。尺寸/时长非默认（1920×1080@60）时在 brief 里注明。
3. 改片走源码：README 示例——改一行颜色变量（如 `ink = "Cobalt"` 改 `"Coral"`），先渲单帧查配色，再看整段；用 edit map 排练文案、逐帧查 handoff；无缝动画看四秒 loop 示例。
4. 试效果（可选依赖装好后，在 checkout 里运行，输出写当前目录 `out/`）：
```sh
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```
`tempo.py` 也可先用在粗剪上，看最安静段与最忙段，再决定是否修剪。
5. 贡献/自检：`python evals/studio.py` 测隔离副本（compositor、排字、音频对比、编码、导出复核），`--pack cinetic-studio.zip` 存打包；CI 还查 Remotion kit。

## 注意事项/限制

- 声音目录的录音许可独立于 MIT：逐首核对、按要求加 credits；launch film 与第三方素材不在技能包许可内。
- 本地渲染依赖较重（Python 3.10+、FFmpeg libx264/ffprobe，完整集含 numpy/scipy/skia-python/uharfbuzz/opencv-python-headless）；装前确认环境，别往用户机器乱装。
- README 未给出技能内部全部命令与参数：`fx_preview.py`、`tempo.py`、`evals/studio.py` 之外的用法查仓库 `docs/` 与技能本体（README 链接的 Read the skill / Field guide），不要编造。
- 示例 brief 的效果（如一分钟 showcase）是项目方演示，实际成片质量取决于 brief 与迭代轮次，当参考不当保证。
- 与本地已有 remotion / motion 类技能有重叠：Cinetic 的定位是「导演流程 + 代码动效」整包，选型时先想清要的是流程还是单个渲染库。
