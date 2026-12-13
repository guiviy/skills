# Openverse — 免费 CC 音效与配乐检索

来源：github.com/WordPress/openverse（代码 MIT，官网 openverse.org，API 文档 api.openverse.org/v1/，2026-12-13 核实）。WordPress 项目维护的开放授权媒体搜索引擎：聚合 Freesound、Jamendo、Wikimedia Commons 等来源的 CC/公有领域图片与音频。它是检索入口，不是素材托管方，更不保证每条授权标注无误。本技能只记录用法，未注册账号、未花钱。

## 在视频工作流哪一步用

- **配乐/音效选材步**：AI 片段直出后、混音前。给 10 秒片段找 whoosh、剑鸣、雨声、环境底噪、片头 sting，或给合集找一首可循环 BGM。
- 搜词用英文效果最好（`whoosh`、`sword swing`、`rain window`、`cinematic drone`）；中文搜词命中率低。
- 它只负责「找到并下下来」：裁剪、循环、淡入淡出、压低混音、响度统一交给 ffmpeg-skill；鼓点位置交给 librosa；字幕交给 whisperx。

## 怎么用（API，无需 Key 即可匿名查）

```bash
# 默认档：只取 CC0（免署名、可商用、可改编）音效
curl -s "https://api.openverse.org/v1/audio/?q=whoosh&license=cc0&page_size=10&format=json"

# 放宽档：允许商用+改编（会混入 CC BY / BY-SA，用前逐条看 license 字段）
curl -s "https://api.openverse.org/v1/audio/?q=cinematic+drone&license_type=commercial,modification&page_size=10&format=json"
```

- 常用过滤参数：`q` 搜词、`license`（如 `cc0`、`pdm`、`by`）、`license_type`（`commercial` 排除 NC，`modification` 排除 ND）、`category`（`sound_effect` / `music`）、`length`（`shortest` <30s、`short` 30s–2min、`medium` 2–10min、`long` >10min）、`extension`（mp3/wav/ogg/flac）、`page_size`（匿名上限 20）。
- 每条结果关键字段：`title`、`creator`、`license`、`license_version`、`license_url`、`attribution`（现成署名句）、`duration`（毫秒）、`url`（直链文件）、`foreign_landing_url`（源站页面）、`source`/`provider`。
- 下载 `url` 后先用 ffprobe 量时长与采样率，再决定裁/循环；同时把 `title/creator/license/foreign_landing_url/attribution` 记进项目 `CREDITS.md`，交付时随片保留。

## 授权与商用边界（重点）

代码 MIT ≠ 素材随便用。素材逐条按其 CC 授权走，频道只要有变现/带货/品牌合作意图，一律按商用标准选：

| 授权 | 商用 | 改编（裁剪/循环/混音） | 署名 | 本工作流 |
| --- | --- | --- | --- | --- |
| CC0 / PDM（公有领域） | ✅ | ✅ | 不要求 | **默认只用这档** |
| CC BY | ✅ | ✅ | 必须 | 可用，署名句放简介/片尾并存 CREDITS |
| CC BY-SA | ✅ | ✅ 但衍生须同授权分享 | 必须 | 避开：整片授权被牵连，不值得 |
| CC BY-NC（含 NC 的组合） | ❌ | — | 必须 | 禁用：变现频道踩线 |
| CC BY-ND（含 ND 的组合） | ✅ | ❌ 不得改编 | 必须 | 禁用：裁剪循环混音都是改编 |

- 铁律：查询时就用 `license=cc0` 收口；CC0 搜不到再放宽到 `license_type=commercial,modification`，然后**逐条**剔除 SA，并确认每条 `license` 字段与预期一致，不靠过滤器兜底。
- Openverse 官方条款明说：它聚合第三方元数据、**不核实授权状态**，使用者须自行核实。商用前打开 `foreign_landing_url` 在源站再确认一遍授权与作者，截图或存链接备查。
- 用 CC BY 时把返回的 `attribution` 原句照贴，不要自创署名格式。
- 若将来做成对外产品/服务，API 条款要求显著标注「made using the Openverse API」且不暗示背书；条款还保留对商用/重度使用收费的权利——现在个人选材不受影响，但别把免费当永久承诺。

## 限流与成本

- 免费、匿名可用。2026-12-13 实测音频接口匿名响应头：`x-ratelimit-limit-anon_burst: 100/min`、`anon_sustained: 1000/day`（不同接口数值可能不同，以响应头为准，不要把数字写死）。超限返回 429：停下来等，不要循环重试硬撞。
- 注册应用可提高限额，但本技能不注册；个人选材匿名额度足够。一次搜 10–20 条挑好再下，别逐条试探式请求。

## 混音衔接（与既有铁律配合）

- 生成片段自带响底噪：新加的音效/BGM 与片段原声一起压到 TTS 对白之下（原声床约 0.2 量级），先量 TTS 时长再定 BGM 裁剪/循环点，结尾做淡出防硬切。
- 音效对齐动作帧：先在片段里定动作时间点，再用 ffmpeg `adelay` 把音效推到该点；需要卡鼓点时先过 librosa 拿节拍表。
- 混完用 ffmpeg-skill 的 loudness 工具统一响度并 probe 验证，不要只听一遍就交付。

## 与已有技能的分工

- **openverse**：找素材（本技能）。**librosa**：分析素材的鼓点。**ffmpeg-skill**：裁剪/混音/拼接/响度/导出验证。**whisperx**：字幕时间轴。**concat**：人工时间线精剪。**autoclip**：长视频切短。**remotion/hyperframes**：程序化组装与字卡。**manim**：讲解动画。
- 图片也能搜（`/v1/images/`，参数同理），可给封面/背景找 CC0 图，授权规则与上表相同。

## 坑

- 搜到「免费」不等于可商用：NC 混在结果里是常态，过滤+逐条核对缺一不可。
- Jamendo 的音乐多为 BY-NC-SA 一类，BGM 尤其容易踩 NC；Freesound 的 CC0 音效相对干净，优先。
- 直链文件格式/采样率五花八门，混音前统一转码，别直接拼。
- 同名素材多个版本授权可能不同，以你下载的那一条的 `foreign_landing_url` 为准。
