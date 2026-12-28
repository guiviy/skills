# GNM 参数化人体模型（Google）

一句话：Google 开源的 GNM（Generative aNthropometric Model，读作 genome）生态——参数化 3D 统计人体模型加感知栈，当前含 GNM Shape（GNM Head 高保真头部模型 + GNM Body 全身预览）和 GNM Head Prediction（单目图片/视频拟合出 3D 头部网格）。

官方仓库：https://github.com/google/GNM
许可：Apache License 2.0（README License 段与 GitHub 页面标注一致，2026-12-28 核查）；README 明言该许可适用于非商业与商业应用。

## 什么时候用

- 需要可控参数的 3D 人体/人头几何：数字人、虚拟角色、头像驱动、表情与姿态控制等计算机视觉/图形学/生成式 AI 场景（3DMM 路线）。
- 从普通 RGB 照片或单目视频拟合出带表情的 3D 头部网格（GNM Head Prediction）。
- 想要多框架后端：GNM Shape 支持 NumPy、JAX、PyTorch、TensorFlow。
- 不适合：只想要现成渲染成片或一键换脸——这是模型与拟合库，需要自己写代码接渲染/驱动管线；GNM Body 目前是 Preview（2026-12-21 发布），成熟度按预览看待。

## 里面有什么/核心功能

- **GNM Shape**：参数化 3D 统计人体形状模型。GNM Head 覆盖头部与面部几何，可控皮肤、眼球、牙齿、舌头，含语义参数采样；GNM Body（Preview）是全身+头+手的统一几何，骨骼与软组织身份解耦，含面部表情与关节姿态。
- **GNM Head Prediction**：推理与优化套件，把无约束 RGB 图像和单目视频转换成带表情的 3D GNM Head 网格；渲染用 Mitsuba（GNMMeshVisualizer、GNMStudioVisualizer、OpenXRAvatarVisualizer 及 GMR/Fitter 示例）。
- 仓库结构：`gnm/prediction/`（预测套件）、`gnm/shape/`（形状模型库）、`docs/`（项目网站）、`pyproject.toml`（根包与可选依赖配置）。
- GNM Head 有官方技术报告（arXiv，README Citation 段给了 BibTeX，eprint 2607.23687）；项目主页在 google.github.io（README 顶部链接）。
- News 节奏（README 记载）：2026-07-28 GNM Head 技术报告、2026-12-17 GNM Prediction 首发、2026-12-21 GNM Body 预览。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

环境：Python 3.12+（在 3.12、3.13 上测过），先建干净虚拟环境（README 示例用 mamba，也可用 conda/venv/uv）：
```sh
mamba create -n gnm python=3.12
mamba activate gnm
```

运行时前置（GNM Prediction 的 Mitsuba 渲染需要）：
- LLVM：Mitsuba 默认跑 Dr.Jit 的 `llvm_ad_rgb` CPU 后端，需要 LLVM（NVIDIA CUDA GPU 上可传 `device=RenderDevice.GPU` 免除）。Linux 一般系统 LLVM 自动拾取，极简/无头容器装打包 LLVM >= 15（如 `sudo apt-get install libllvm18`）；macOS 用 Homebrew 装 llvm 并设 `DRJIT_LIBLLVM_PATH` 指向 `libLLVM.dylib`；Windows 的 PyPI drjit/mitsuba 轮子不带 `LLVM-C.dll`，用 mamba/conda 装 conda-forge 的 `libllvm-c19`（注意不是 `libllvm19`），或用官方 Windows LLVM 安装器（`winget install -e --id LLVM.LLVM`）并设 `DRJIT_LIBLLVM_PATH`。
- ffmpeg：视频示例用 `mediapy`，要求 `ffmpeg` 在 PATH 上（macOS `brew install ffmpeg`，Ubuntu/Debian `sudo apt-get install ffmpeg`，Windows `mamba install -n gnm -c conda-forge ffmpeg`）。
- 可选：用 `GNMRemoteSource.KAGGLE` 加载检查点需 `pip install kagglehub`。

装全生态：
```sh
git clone https://github.com/google/gnm.git
cd gnm
pip install -e ".[all]"
```
只装单个组件看各自 README 页的说明。以上命令只记录：clone、pip 装包、系统包安装都须用户确认后才做，不自行执行。

## 核心用法

1. 选组件：做参数化几何生成/采样用 GNM Shape（Head 或 Body Preview），从照片/视频拟合头部用 GNM Head Prediction；全装用 `pip install -e ".[all]"`，单装查对应包的 README。
2. 选后端：Shape 支持 NumPy/JAX/PyTorch/TensorFlow，按现有管线选；Prediction 渲染默认 CPU（LLVM），有 NVIDIA CUDA GPU 时可切 GPU 设备。
3. 具体 API、参数语义、示例脚本在各包 README 与项目主页（README 链接的 GNM Body guide、GNM Prediction 页）；根 README 未给出代码级用法，不要编造函数名与参数，先查文档再写。
4. 学术使用按 README Citation 段引用对应包（GNM Head 的 BibTeX 已在 README 给出）。

## 注意事项/限制

- GNM Body 是 Preview，接口与质量可能变；生产使用前先评估，Head 是当前正式件。
- Prediction 渲染依赖 LLVM/ffmpeg，Windows 上 LLVM-C.dll 要手动配，装前先确认平台路径。
- 检查点若走 Kaggle 源需额外装 kagglehub 并可能涉及 Kaggle 账号/下载条款，用前确认。
- 根 README 未写模型权重/数据本身的额外条款与各包完整 API：以各包 README、LICENSE 与项目主页为准，不要凭记忆补。
- 仓库较新（GitHub 页面显示 2026-03-23 创建），生态还在快速扩包，引用版本时注明核查日期。
