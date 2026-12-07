# Heretic — 免训练修改本地大模型的行为

## 是什么

Heretic（https://github.com/p-e-w/heretic）是 Philipp Emanuel Weidmann 的开源工具：**不用训练就能改大模型的行为**。它用数学方法（权重空间 steering / 消融），以对比示例提示词 + 评分器插件驱动，改掉本地可跑模型的特定行为——最出名的是去掉拒答 / 审查。口号："Remove censorship, suppress slop, reduce sycophancy, and more — all in an afternoon, on your gaming PC." GNU AGPL v3.0。

**⚠️ 重要状态：项目已归档。**作者 2026-11-28 发了告别帖（issue #601 "Farewell"）并归档仓库、原样保留，不再维护；未指定继任者，鼓励社区在 Discord / Matrix 自行组织继续。有 Codeberg 镜像。后续修复依赖社区 fork——写技能时要把这条放在显眼处，fork 是否有人接手目前未核实。

## 什么时候用

- 在本地跑开源权重模型，想改它的行为（尤其是拒答行为、啰嗦、谄媚、语气），又不想微调时。
- 想要一个可复现、可分享的改模型配方（Grimoire 清单）时。
- 想用自己的评分器实验自定义行为 steering 时。

不适合：没有本地 GPU 的机器；想改闭源 API 模型（改不了权重）；需要保证能力零漂移的场景——steering/消融不是训练，能力漂移只能被 KL 散度评分器抑制、不能消除。

## 怎么安装 / 使用

要求：Python 3.10+、PyTorch 2.6+（按硬件匹配）。

```bash
pip install -U heretic-llm
heretic Qwen/Qwen3-4B-Instruct-2507
```

把模型 ID 换成想处理的任意模型；**默认行为就是去审查**。耗时参考：RTX 3090 + 默认配置处理 Qwen3-4B-Instruct-2507 约 30–40 分钟。

配置：默认读工作目录下的 `config.toml`，或 `HERETIC_CONFIG_FILE` 环境变量指定的路径。自带配置：`config.default.toml`（去审查）、`config.noslop.toml`（去废话）、`config.nohumor.toml`（去幽默）、`config.nosyco.toml`（去谄媚）、`config.emotions.toml`（改情绪对齐）、`config.terse.toml`（变简短）、`config.classifier.toml`、`config.piqa.toml`。

可选 4-bit 即时量化（bitsandbytes，`quantization = "bnb_4bit"`）：显存降到接近跑量化模型的水平，准确度略有代价。

处理完后会问：是否保存模型、上传到 Hugging Face、聊天测试、跑标准基准。

## 核心用法

- **两种内置修改器**：Arbitrary-Rank Ablation（ARA，默认，为 Heretic 开发）与方向消融 / "abliteration"（经典方法，支持投影消融与范数保持/MPOA）。每次运行只能用一种修改器（尽管配置项叫 `modifiers` 复数）。
- **自定义行为**：实现 `Scorer` 类（`get_score` 方法）写评分器插件，可按 import 路径或 `path/to/plugin.py:MyScorerClass` 加载，不用改包代码；多个评分器可联合优化。默认评分器：拒答率（关键词）+ KL 散度（限制能力漂移）。
- **超参搜索**：Optuna（TPE 优化器）；启动时自动测硬件选最优 batch size。
- **可复现 / "Heretic Grimoire"**：处理过的模型可带约 9 KB 的 `reproduce.json` 清单；`heretic --reproduce path/to/reproduce.json` 几分钟内重建模型，不用重跑数小时计算。`heretic --collect-reproducibles <文件夹>` 从 Hugging Face 下载公开清单的本地备份目录。
- **支持的模型**：README 原话是「大多数 dense 模型，包括很多多模态模型、几种不同 MoE 架构和很多现代混合模型」——没有穷尽清单。

## 注意事项

- **已归档（2026-11-28）**：作者不再维护；后续看社区 fork，Codeberg 镜像与社区频道见 README。学这个技能等于学一个冻结的工具——能用，但别指望上游修 bug。
- **配置不兼容**：为 Heretic 1.x 写的配置与 2.x 不兼容（README 有迁移指南链接）。
- **复现是有条件的**：字节级完全一致要求完全相同的环境（硬件、驱动、操作系统、完整软件栈），否则 hash 可能不同。
- 需要本地 GPU 与足够显存（4-bit 量化可缓解）；处理很慢（3090 上 4B 模型也要几十分钟）。
- README 里「Hugging Face 上有数千个 Heretic 处理过的模型」「MMLU、GSM8K 上优于竞品消融工具」的说法是项目自引的模型卡对比，本次调研未独立验证。
- 去掉模型拒答行为有明显的滥用可能；工具本身是双用途。用户已明确授权学习攻击/漏洞类技能，此技能在范围内——但使用时只针对自己拥有或有书面授权的目标与模型，遵守当地法律。
- Grimoire 的确切 URL 未逐字核实，写进资料前先核对 README。

## 相关链接

- 仓库 / README：https://github.com/p-e-w/heretic
- 归档公告：https://github.com/p-e-w/heretic/issues/601
- 理论来源（README 链接）：Arditi et al. 2024 消融论文（arXiv）、Maxime Labonne 的消融文章、Jim Lai 的投影/范数保持消融文章
