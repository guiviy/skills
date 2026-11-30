# MiniMind — 从零训练一个 64M 小语言模型的全流程教学项目

## 是什么

MiniMind（https://github.com/jingyaogong/minimind ，Apache-2.0，70k+ stars）是一个教学向开源项目：在一张普通个人 GPU 上、约 2 小时、约 3 元成本，从零训练出一个约 **64M 参数**的小语言模型。它的价值不在模型本身有多强，而在于把大模型的**完整训练流水线全部用原生 PyTorch 手写摊开**——不套第三方高层框架，每一行核心算法都看得见。

当前主线模型 `minimind-3`（2026-04-01 发布）：64M 稠密模型，结构对齐 Qwen3 生态（8 层、hidden 768、RMSNorm、SwiGLU、RoPE+YaRN、6400 词表、32K 上下文）；另有 `minimind-3-moe`（198M 总参 / 64M 激活，4 专家）。覆盖的阶段一个不少：Tokenizer 训练、数据清洗、预训练、SFT、LoRA、RLHF（DPO）、RLAIF（PPO / GRPO / CISPO）、Tool Use、Agentic RL、自适应思考、模型蒸馏；还有多模态版 MiniMind-V。权重可转 transformers / llama.cpp / ollama / vLLM 格式，并提供 OpenAI 兼容的推理服务。

## 什么时候用

- 想真正搞懂 LLM 是怎么训出来的（而不是只会调 API）时：跟着它把预训练→SFT→对齐一条线走完，每步一个脚本，对着代码学概念。
- 想做小规模训练实验时：改 Tokenizer、换注意力实现、试不同对齐算法，在 64M 规模上几小时就能验证想法，烧不起大模型的算力账。
- 给别人讲 LLM 原理、需要一个能当场跑起来的最小完整例子时。

不适合：想要一个能干活的生产模型——64M + 教学数据只能做到基础对话，事实性弱、英文明显弱于中文（训练数据以中文为主）。它是教材，不是产品。

## 怎么安装

只存技能文件，不用现在装。没有 pip 包，克隆仓库跑脚本：

```
git clone --depth 1 https://github.com/jingyaogong/minimind
cd minimind && pip install -r requirements.txt
```

只想先看推理效果，下现成权重：

```
modelscope download --model gongjy/minimind-3 --local_dir ./minimind-3
python eval_llm.py --load_from ./minimind-3
```

（Hugging Face 上同为 `jingyaogong/minimind-3`。）

从零训练先下数据集（放进 `./dataset/`）：

```
hf download jingyaogong/minimind_dataset pretrain_t2t_mini.jsonl sft_t2t_mini.jsonl --local-dir ./dataset
```

环境参考：Python 3.10、CUDA 12.x；作者参考机是多卡 3090，但快速复现路径（mini 数据集）单张消费级 GPU 即可，CPU / Apple MPS 也能跑但慢得多。

## 核心用法

所有训练脚本在 `trainer/` 目录下运行（默认路径相对该目录），一个阶段一个脚本：

```
cd trainer
python train_pretrain.py      # 预训练
python train_full_sft.py      # 全量 SFT，产物 out/full_sft_768.pth
python train_lora.py          # LoRA 微调
python train_dpo.py           # RLHF-DPO
python train_ppo.py           # RLAIF-PPO
python train_grpo.py          # RLAIF-GRPO
```

训完对话验证：`python eval_llm.py --weight full_sft`。学习顺序建议就按流水线走：先跑通预训练 + SFT 的快速路径（约 2 小时量级），再逐个打开脚本看实现，最后按兴趣挑 LoRA / DPO / GRPO 深挖。注意官方口径：「2 小时」指单张 3090 上一个 SFT epoch 的量级，预训练另约 1.2 小时，别把整条线都算成 2 小时。

## 注意事项

- 教学模型别当真源：输出会一本正经地编，任何事实性用途都不行。
- 数据集和权重在 Hugging Face 与 ModelScope 双源，国内下 ModelScope 更快。
- 与 vllm 技能的分工：vLLM 是拿现成大模型做高吞吐推理；MiniMind 是理解训练本身。两者一个管「用」，一个管「学」。
- 用户的 RTX 4060 8GB 笔记本跑快速复现路径没问题；真要完整数据全量训，租一张 3090 级别的卡更现实（作者的成本账就是按租卡单价算的）。

## 相关链接

- 仓库：https://github.com/jingyaogong/minimind
- 权重与数据：Hugging Face / ModelScope 搜 `jingyaogong/minimind` 与 `gongjy/minimind-3`
