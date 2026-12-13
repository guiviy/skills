# OpenAI Sora（已下线）— Muse 视频生成映射

核查日期：2026-12-13。

## 仓库现状（重要：此项已不存在）

- 原地址 `https://github.com/openai/skills/tree/main/skills/.curated/sora` 现返回 **404**；克隆 `openai/skills` 后 `.curated/`、`.system/`、`.experimental/` 三处均无 sora 目录。
- `openai/skills` 仓库 README 已标注 **deprecated**，指向现行仓库 `https://github.com/openai/plugins`（未归档，插件形态 `plugins/<name>/`）。在 plugins 中未找到 sora 对应项（搜索无官方结果）。
- 原因与 Sora 产品下线一致：多家来源（引 OpenAI deprecations 页与帮助中心）称 Sora 网页/App 于 2026-04-26 停用、Sora API（Videos API、`sora-2`/`sora-2-pro` 等）于 **2026-09-24 关闭**，无一对一替代。结论：**不要再尝试调用 Sora API，不要索要 OpenAI Key 为此启用**；历史素材导出走官方 sunset 导出页（用户本人操作）。
- 因原 SKILL.md 与 `scripts/sora.py` 已不可得，本文件对原技能的描述仅来自第三方索引收录的 description 摘要，未能逐行深读原脚本，相关条目标「未验」。

## 原技能（历史，未验）

索引摘要称其覆盖：生成/编辑/延长/轮询/列出/下载/删除 Sora 视频、创建可复用的非真人角色参考、本地多视频队列（打包 CLI `scripts/sora.py`），要求 `OPENAI_API_KEY` 与 Sora API 访问权。许可证：原目录已删，未能核实（同仓库其余 curated 技能多为 Apache-2.0，但 figma 系例外，不可类推）。

## 安全排查

- 原脚本不可得，无法逐行审计；按其功能推断（未验）：会读 `OPENAI_API_KEY` 环境变量、把提示词/参考图外发 OpenAI、下载视频/缩略图/雪碧图到本地、且含**删除**远端视频的操作。删除类与批量队列类操作在任何复活版本里都必须逐项确认目标 ID 后才执行。
- 现行风险为零的前提是**不启用**：API 已关，任何声称能调 Sora 的第三方脚本/中转都应按不可信处理，不填 Key、不跑来历不明的 `sora.py` 副本。

## Muse 适配映射（等价路径）

用户要「生成 AI 视频」时走 Muse 原生视频生成（media 工具），不走 Sora：

- 硬限制（用户既定）：**每条 ≤10 秒、每轮 ≤6 条、≤1280×720**；长片靠多轮生成 + 拼接，拼接用 concat filter 归一化 fps/PTS 后重编码（见 AGENTS.md 教训），逐段验时长与抽帧。
- 原 Sora 的 edit/extend/角色参考概念映射为：以参考图锁人物/画风、逐镜提示词保持角色与场景连续；女性角色默认形象按用户 2026-10-26 既定偏好，除非简报明确覆盖。
- 提示词工艺用已有技能：`~/workspace/custom-skills/muse-video-prompt-skill`、`muse-video-skill`、`awesome-muse-video-prompts`、`stickman-video-director`、`muse-animated-short-film`。本文件只负责「Sora 已死、别走错路」的路由与限制提醒，不重复提示词内容。
- 需用户账号/Key 的部分：无。Sora 路线标记为**已下线，未启用**，不索要密钥。

## 验收（2026-12-13）

- 部分通过（只读核查）：原地址 404、克隆目录无 sora、plugins 无对应项、API 关闭日期多源一致；Muse 等价路径存在性已核（muse-video-prompt-skill 文件在位）。未实际生成视频验收（避免无谓消耗生成额度），原脚本未运行（已不存在）。
