# Deep-Live-Cam 实时换脸 / 视频 deepfake

一句话：开源实时换脸工具——只用一张源脸图片，即可在摄像头画面里实时换脸，也可一键处理图片/视频（README 标题 Deep-Live-Cam 2.2）。

官方仓库：https://github.com/hacksider/Deep-Live-Cam
许可：AGPL-3.0（GitHub 仓库页标注 GNU Affero General Public License v3.0，仓库含 LICENSE，2026-12-28 核查）。注意模型许可另算：README Credits 提醒 insightface 模型仅限非商业研究用途——用前逐项核对模型条款。

**使用边界（先读）**：仅限使用本人自己的脸，或已获当事人明确同意者的脸；遵守当地法律与发布平台规则；不得冒充他人、不得用于欺诈或误导。README Disclaimer 要点：该软件定位为 AI 生成媒体行业的生产工具（如给自定义角色做动画、内容创作、服装设计模特）；内置检查阻止处理不当媒体（裸露、血腥、战争素材等敏感内容）；用真人脸须取得其同意、在线分享时明确标注为 deepfake；使用者对自己的使用行为负责，项目方不为终端用户行为担责；如法律要求，项目可能关停或给输出加水印。

## 什么时候用

- 实时摄像头换脸：选一张源脸图、选摄像头、点 Live，配合 OBS 等屏幕采集工具推流（README 的三步 TLDR：Select a face → Select which camera to use → Press live）。
- 图片/视频离线换脸：选源脸与目标图片/视频，点 Start 输出。
- 多人脸场景：Face Mapping 给多个主体同时用不同的脸；Many Faces 处理画面中每一张脸。
- 细节调整：Mouth Mask 保留原嘴部以保证口型准确；Forehead adjustment 调发际线/额头保留程度（Simple view 的 Preview/Live 里 Face Masking → Forehead，0% 不变、100% 在眉毛处淡入，设置会保存并同样作用于图片/视频导出）。
- 不适合：任何未经同意使用他人肖像、冒充他人身份、绕过人脸验证或平台规则的用途（见上使用边界）；README 亦明说手动安装需要技术基础、不适合新手，可考虑其预构建版。

## 里面有什么 / 核心功能（README Features & Uses）

- 实时换脸（摄像头）与一键图片/视频 deepfake，全部实时处理；只需一张源脸图。
- Forehead adjustment、Mouth Mask、Face Mapping（多人不同脸）等精细控制（见上）。
- README 列的使用场景示例：电影实时换脸、直播表演、meme 制作等——均须落在上文使用边界内。
- 预构建版：README 推广「Pre-built Deep-Live-Cam 2.9 Ultimate」（Windows / Mac Silicon / CPU / NVIDIA / AMD，免手动安装；Ultimate 含 30+ 独占功能、性能优化与优先支持），并声明唯一官方网站是 deeplivecam.net，提醒谨防从别处下载。是否付费、价格多少 README 未写——涉及付费/下载须用户确认，不要自行购买或下载。
- 模型文件：手动安装需下载 gfpgan-1024.onnx 与 inswapper_128_fp16.onnx 放进 models 文件夹（README 给 Hugging Face 链接，另有「Download all models」的 Hugging Face 链接）；无 GPU 直接 `python run.py` 时首次运行会自动下载模型（约 300MB）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

手动安装（README 明说需要技术技能、不适合新手；CPU 版更可能跑通但更慢）：

平台准备：Python（3.14 推荐，3.11–3.14 支持）、pip、git、ffmpeg（README 给的装法是 PowerShell 里 `iex (irm ffmpeg.tc.ht)`——远程脚本执行，**勿自行照跑**）、Windows 还需 Visual Studio 2022 Runtimes。

```sh
git clone --depth 1 https://github.com/hacksider/Deep-Live-Cam.git
cd Deep-Live-Cam
# 把 gfpgan-1024.onnx 与 inswapper_128_fp16.onnx 下载放进 models/ 文件夹
```

装依赖（README 强烈建议用 venv）：
```sh
# Windows
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

# Linux
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# macOS (Apple Silicon M1–M5)
brew install python@3.14
brew install python-tk@3.14
python3.14 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

GPU 加速（README GPU Acceleration 段，按硬件选 execution provider）：
- NVIDIA（Ampere 及更新，RTX 30/40/50 系）：在同一 venv 里 `python -m pip install -r requirements-cuda.txt`（CUDA 13.2 Python 包，需支持 CUDA 13.2 的驱动），Windows 用 run-cuda.bat 启动，或 `python run.py --execution-provider cuda`。更老的 Turing 卡用 CUDA 12.8 包（onnxruntime-gpu==1.26.0 + PyTorch cu128 索引）。
- Apple Silicon：无需额外安装，requirements.txt 的官方 onnxruntime 自带 CoreML provider，`python3.14 run.py --execution-provider coreml`。
- Windows DirectML：换 onnxruntime-directml==1.21.0 后 `python run.py --execution-provider dml`。
- Intel OpenVINO：换 onnxruntime-openvino（版本须与 openvino 一一对应，README 给对照表）后 `python run.py --execution-provider openvino`。

以上全部只记录：克隆、装包、下载模型、跑远程脚本都须用户确认后才做，不自行执行。版本钉法（onnxruntime 各 provider 的具体版本号等）以当前 README 为准，装前复核。

## 核心用法（README Usage）

1. 图片/视频模式：运行 `python run.py` → 选源脸图与目标图片/视频 → 点 Start → 输出保存在以目标视频命名的目录里。
2. 摄像头模式：运行 `python run.py` → 选源脸图 → 点 Live → 等预览出现（10–30 秒）→ 用 OBS 等屏幕采集工具推流 → 换脸就重新选源图。
3. 命令行（README 标注 Command Line Arguments 为 Unmaintained，仅作参考）：带 `-s/--source` 参数即进入 CLI 模式；常用项 `-t/--target` 目标、`-o/--output` 输出、`--frame-processor`（face_swapper、face_enhancer 等）、`--keep-fps`、`--keep-audio`、`--many-faces`、`--map-faces`、`--mouth-mask`、`--video-encoder {libx264,libx265,libvpx-vp9}`、`--video-quality [0-51]`、`--execution-provider`、`--max-memory` 等。参数未维护、可能与现版本不符，用前以 `python run.py -h` 实测为准，不要编造。

## 注意事项 / 限制

- 使用边界见顶部：仅限本人或已获明确同意者，遵守当地法律与平台规则，不得冒充他人；分享输出时按 README 要求明确标注 deepfake。内置检查会拦截不当媒体处理，不要绕过。
- 许可双层：代码 AGPL-3.0（分发/网络提供服务有开源义务）；insightface 模型仅限非商业研究（README Credits 明示）——商用前必须逐项核对模型与依赖许可。
- 下载渠道：README 声明唯一官网 deeplivecam.net，预构建 Ultimate 版的付费与条款 README 未写明；只从官方仓库/官网获取，谨防第三方打包版，付费前须用户确认。
- 硬件与版本：实时效果吃 GPU；CPU 能跑但慢。Python 3.11 为最低（onnxruntime 已弃 3.10）、3.14 推荐；各 execution provider 的包版本须严格对应（尤其 OpenVINO 与 onnxruntime-openvino 一一配对），装错易冲突。
- README 版本号口径不一（标题 2.2、推广预构建 2.9 Ultimate）：以仓库 Releases 与当前 README 为准；CLI 参数段标注未维护，不要当现行接口保证。
