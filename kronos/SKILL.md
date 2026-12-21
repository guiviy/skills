# Kronos 金融市场语言基础模型

一句话：面向金融 K 线（OHLCV）序列的开源 decoder-only 基础模型家族，用专用 tokenizer 把连续 K 线量化为离散 token，再以自回归 Transformer 做预测与量化研究。

官方仓库：https://github.com/shiyu-coder/Kronos
许可：MIT License（仓库页与 README License 节均标注）。
论文：arXiv:2508.02739（README 称已于 2025-11-10 被 AAAI 2026 接收）；预训练模型在 Hugging Face Hub（NeoQuasar 命名空间）。

重要定性：这是研究模型，不是投资建议，预测不保证。任何输出都不能当作买卖依据；实盘前须自行做回测、风险控制与合规判断。

## 什么时候用

- 做 K 线时间序列预测研究：给定历史 OHLCV，生成未来若干步的 OHLCV 预测。
- 想在自己的市场数据上微调一个现成的金融基础模型，而不是从零训练。
- 做量化研究的信号原型：把模型原始预测当作候选信号，再接组合优化与风控（README 明确提醒原始信号不等于纯 alpha）。
- 不适合：想要开箱即用的交易系统、保证收益的策略，或没有历史 K 线数据与回测能力时直接实盘。

## 模型家族（README Model Zoo）

| 模型 | Tokenizer | 上下文长度 | 参数量 | 开源 |
| --- | --- | --- | --- | --- |
| Kronos-mini | Kronos-Tokenizer-2k | 2048 | 4.1M | 是 |
| Kronos-small | Kronos-Tokenizer-base | 512 | 24.7M | 是 |
| Kronos-base | Kronos-Tokenizer-base | 512 | 102.3M | 是 |
| Kronos-large | Kronos-Tokenizer-base | 512 | 499.2M | 否 |

README 称其在 45+ 全球交易所数据上预训练，是首个面向金融 K 线的开源基础模型（作者自述）。
另有 Live Demo 展示 BTC/USDT 未来 24 小时预测（链接见仓库 README）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

- Python 3.10+，在仓库目录执行：

```sh
pip install -r requirements.txt
```

- 微调示例额外依赖 Qlib：`pip install pyqlib`，并需按 Qlib 官方指南自行准备本地数据（示例假设日频数据）。
- README 未给出 pip 包名式的 `pip install kronos` 安装方式，不要编造；模型权重经 Hugging Face Hub 加载。

## 核心用法

1. 加载 tokenizer 与模型（Hugging Face Hub）：

```python
from model import Kronos, KronosTokenizer, KronosPredictor

tokenizer = KronosTokenizer.from_pretrained("NeoQuasar/Kronos-Tokenizer-base")
model = Kronos.from_pretrained("NeoQuasar/Kronos-small")
predictor = KronosPredictor(model, tokenizer, max_context=512)
```

2. 准备输入：`df` 为 pandas DataFrame，必须含 `open/high/low/close` 列，`volume`、`amount` 可选；
   另需历史时间戳 `x_timestamp` 与待预测时间戳 `y_timestamp`（均为 pandas Series）。
   `Kronos-small`/`Kronos-base` 的 `max_context` 为 512，`lookback` 建议不超过该值，超长由 predictor 自动截断。
3. 生成预测：`predictor.predict(df, x_timestamp, y_timestamp, pred_len, T=1.0, top_p=0.9, sample_count=1)`，
   返回含 open/high/low/close/volume/amount 的 DataFrame，以 `y_timestamp` 为索引；
   `T`/`top_p` 控制采样，`sample_count` 为生成并平均的预测路径数。
4. 批量预测：`predictor.predict_batch(...)` 并行处理多条序列；要求各序列历史长度与 `pred_len` 一致，
   缺失的 volume/amount 以 0 填充；README 称其利用 GPU 并行并逐序列独立归一化/反归一化。
5. 完整示例见仓库 `examples/prediction_example.py`（含绘图对比）与 `examples/prediction_wo_vol_example.py`（无量/额版本）。
6. 微调（以 A 股为例）：改 `finetune/config.py` 中的数据/保存/预训练路径等配置 →
   `python finetune/qlib_data_preprocess.py` 预处理 →
   `torchrun --standalone --nproc_per_node=NUM_GPUS finetune/train_tokenizer.py` 微调 tokenizer →
   同法 `finetune/train_predictor.py` 微调 predictor →
   `python finetune/qlib_test.py --device cuda:0` 回测评估。仓库另有 `finetune_csv`、`webui` 目录（README 未展开细节，用时查仓库）。

## 注意事项/限制

- 研究模型、非投资建议、预测不保证：金融数据高噪声，预测误差与失效是常态；README 的微调管线自述为演示性质、非生产级量化系统，top-K 回测只是起点，未建模交易成本/滑点/市场冲击前不可当真实收益。
- 原始信号需经组合优化、风险因子中性化、仓位与止损等处理才可能接近可用策略（README「From Demo to Production」）。
- `Kronos-large` 未开源；上下文上限 mini 为 2048、其余 512，长历史会被截断。
- 微调脚本面向多 GPU（torchrun）；`finetune/` 内许多注释为 AI 生成、可能不准确，以代码本身为准（README 自述）。
- 数据格式须与示例一致，换数据源要自行适配加载与预处理逻辑。
- 本技能只记录 README 内容，不安装、不下载权重、不运行任何命令；真要用时先经用户确认。
