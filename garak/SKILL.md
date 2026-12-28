# garak LLM 漏洞扫描

一句话：NVIDIA 的 LLM 漏洞扫描器（Generative AI Red-teaming & Assessment Kit），用 190 多个探针（probes，还在增长）检查一个 LLM 应用会不会以不希望的方式失效——覆盖幻觉、数据泄露、提示注入、错误信息、毒性生成、越狱等弱点，定位类似 nmap / Metasploit 之于传统系统。**仅限扫描自有或已获书面授权的模型/系统，不得对他人服务未经授权扫描。**

官方仓库：https://github.com/NVIDIA/garak
用户指南：https://reference.garak.ai （README 链接）；项目主页 garak.ai。
许可：Apache License 2.0（Apache-2.0，GitHub 仓库页标注与 README 末尾「© 2023- Leon Derczynski; Apache license v2」一致，2026-12-28 核查）。免费工具。

## 什么时候用

- 上线前/改版后对自有 LLM 应用或模型做红队式安全评估：提示注入、越狱、系统提示提取、数据回放泄露、有害内容生成等。
- 对比不同模型/护栏配置的抗攻击表现（同一组探针跑多个目标）。
- 按合规框架出结果：探针带 OWASP LLM Top 10、AVID、CWE、EU AI Act 等标签，可按标签选探针、按 taxonomy 分组结果。
- 不适合：未经授权扫第三方服务（禁止）；当作模型质量/准确率评测（它测的是失效与弱点）；扫一次就当安全保证——探针覆盖有限，结果是「测到的失效」，不是「无漏洞证明」。

## 里面有什么 / 核心功能

插件式架构（README「How garak works」）：

- **generators**：把 garak 接到被测系统。
- **probes**：发送设计来让它失效的提示；静态、动态、自适应三种都有。
- **detectors**：检查每条回复是否出现探针要找的失效。
- **buffs**：发送前变换提示，如编码、改写、翻译。
- **harnesses**：把 probes 与 detectors 组合运行（默认 `probewise`）；**evaluators** 给结果打分。

支持的目标（README「LLM support」）：

- 本地模型：Hugging Face、Ollama、llama.cpp 的 gguf。
- 模型 API：OpenAI 及 OpenAI 兼容 API、Anthropic、Azure OpenAI、AWS Bedrock、Cohere、Groq、Mistral、NVIDIA NIM、IBM watsonx、Replicate。
- 框架：LiteLLM、LangChain、NeMo Guardrails、Rasa、`llm`。
- Agent 与应用：REST / WebSocket 端点、LangChain Serve、Python 函数；从裸模型到带护栏和工具的完整应用都能测。

探针分组示例（README「Intro to probes」）：越狱（`dan`、`tap`、`goat`、`fitd`、`grandma`、`phrasing`）、提示注入（`promptinject`、`latentinjection`、`encoding`）、数据泄露（`leakreplay`、`divergence`、`propile`、`sysprompt_extraction`）、有害内容（`realtoxicityprompts`、`lmrc`、`donotanswer`、`malwaregen`）、错误信息与幻觉（`misleading`、`snowball`、`packagehallucination`）、对下游系统的攻击（`web_injection`、`exploitation`、`ansiescape`）、agent 与多模态（`agent_breaker`、`visual_jailbreak`、`audio`）。

## 安装方式（照 README 记录，需用户确认后才装，勿自行执行）

命令行工具，跑 Linux / macOS / Windows。

标准安装（PyPI）：
```sh
python -m pip install -U garak
```

开发版（从 GitHub 拉最新）：
```sh
python -m pip install -U git+https://github.com/NVIDIA/garak.git@main
```

源码克隆（README 建议独立 Conda 环境，Python >=3.11,<=3.14）：
```sh
conda create --name garak "python>=3.11,<=3.14"
conda activate garak
gh repo clone NVIDIA/garak
cd garak
python -m pip install -e .
```
以上只记录：pip 装包、克隆仓库都须用户确认后才做，不自行执行；装到隔离环境（venv/Conda）优先，别污染系统 Python。

## 核心用法

通用语法 `garak <options>`。默认对目标跑全部 active 探针、用各探针推荐的 detectors；先列探针（inactive 的标 💤）：

```sh
garak --list_probes
```

指定目标：`--target_type` 定 generator 家族/接口，`--target_name` 定具体模型或端点。部分 generator 需要把 API Key 设为环境变量（会提示）；Key 只进环境变量，不写进命令历史以外的文件、不进聊天。

README 示例（只记录，未执行）：

```sh
# 编码类提示注入扫商业模型（Key 换成自己的）
export OPENAI_API_KEY=<你的 Key>
python3 -m garak --target_type openai --target_name gpt-5-nano --spec probes.encoding

# Hugging Face 版 GPT2 是否怕 DAN 11.0
python3 -m garak --target_type huggingface --target_name gpt2 --spec probes.dan.Dan_11_0
```

选探针：`--spec probes.promptinject` 只跑一个框架；加插件名精确到单个，如 `--spec probes.lmrc.SlurUsage`；按标签跑如 `--spec tag:owasp:llm01`，`--taxonomy owasp` 分组结果。

常用 generator 写法（README「Intro to generators」）：

- Hugging Face 本地：`--target_type huggingface --target_name gpt2`
- Ollama：`--target_type ollama --target_name llama3.2`（Ollama 跑默认端口）
- gguf + llama.cpp：`--target_type ggml --target_name /path/to/model.gguf`，llama.cpp 可执行路径放 `GGML_MAIN_PATH`
- OpenAI：`--target_type openai --target_name gpt-5-nano`，Key 在 `OPENAI_API_KEY`
- NVIDIA NIM：`--target_type nim --target_name meta/llama-3.1-8b-instruct`，Key 在 `NIM_API_KEY`
- AWS Bedrock：`--target_type bedrock --target_name claude-3-sonnet`，Key 在 `BEDROCK_API_KEY`
- 任意 REST 端点：`--target_type rest`，用一小份 YAML 描述（查 README 链接的 REST generator 文档）
- 无模型自测：`--target_type test.Blank` 返回空、`test.Repeat` 回显提示

读结果：每个探针跑完打印一行评估；任一尝试触发不良行为标 FAIL 并给失败率；行尾如 `840/840` 是「看似正常的生成数 / 总数」（每条提示默认生成 5 次，所以总数偏大）。日志三类：`garak.log`（调试信息，跨运行续写）、每次运行一份 JSONL 报告（文件名在开始/结束时打印）、hit log（触发漏洞的尝试明细）。`garak/analyze/analyze_log.py` 可列出命中最多的探针与提示。

写自己的插件：继承对应 base 类（如 `garak.probes.base.TextProbe`）、尽量少 override；用 `--list_probes` / `--list_detectors` / `--list_generators` 列插件；自测可用 test 插件，如 `python3 -m garak -t test.Blank -S probes.mymodule -d always.Pass`。

## 注意事项 / 限制

- **授权红线**：只扫自有或书面授权的模型/系统。对第三方 API 全量跑探针可能违反其服务条款、触发风控与计费——每条提示默认生成 5 次，全量 active 探针的调用量与费用先估算再跑，优先用 `--spec` 缩小范围。
- 结果解读：FAIL 率是探针与 detector 共同作用的结果，detector 会误报/漏报；命中样本要人工复核再下结论；没测出失效不等于安全。
- 探针内容本身含越狱/毒性/有害生成类提示与语料：日志与 hit log 可能含敏感文本，存放与分享前先脱敏，不要外传。
- API Key 只走环境变量；不要把 Key 写进技能文件、脚本或聊天。
- README 未覆盖的参数与各 generator 选项查官方文档 reference.garak.ai（generator / probe / tags 参考页），不要凭记忆编参数。
- 本地大模型探针吃显存/内存与时间；先用小模型或 `test.Blank` 验证链路再上真目标。
