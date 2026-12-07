# Formal Math — Anthropic 的 Lean 4 机器验证数学证明集

## 是什么

formal-math（https://github.com/anthropics/formal-math）是 Anthropic 公开的 Lean 4 形式化数学证明仓库：六个重大数学结果的机器验证证明，每个项目自成一体、有自己的 README、固定工具链和构建说明。Apache 2.0 协议。**它不是工具、库或框架，而是一组研究产物（research artifact）**——静态的论文配套证明，不维护、不接受贡献。

六个项目（2026-12-07 核实）：

| 项目 | 形式化内容 |
| --- | --- |
| `zeta23/` | 超过 2/3 的黎曼 zeta 零点既简单又在临界线上（Alpöge–Furman，arXiv:2608.13637）；Lean v4.33.0-rc2 / Mathlib v4.33.0-rc2 |
| `3sum-apsp/` | 次立方 3SUM / APSP 算法（Alman–Vassilevska Williams） |
| `eth/` | 一个确定性图灵机反驳指数时间假设（ETH），论文署名 "Claude" |
| `vp-vnp/` | 哈密顿圈多项式与积和式的 VP ≠ VNP 下界，论文署名 "Claude" |
| `lattices/` | 格问题 / 格密码四篇论文的主要定理，含量子算法 |
| `isp-hilbert-spaces/` | 可分复 Hilbert 空间上不变子空间问题的否定答案 |

值得注意：zeta23 的 README 明确写着该项目全部 Lean 代码由 Claude 写成，人类作者指导并审阅。其余几个项目的论文同样署名 Claude。这些都是极其重大的数学断言（反驳 ETH、证明 VP ≠ VNP 等）；仓库的立场是它们已被 Lean 内核机器验证——**按「内核按所述验证通过」对待，不等于已成为定论数学**，独立的人工审阅仍是未决问题。

## 什么时候用

- 研究或审计这六个结果之一的形式化证明时。
- 学习大型 Lean 4 / Mathlib 形式化项目如何组织时。
- 复用 Palomar 的 `Challenge` / `Solution` / Comparator 布局作为自己形式化项目的模板时。
- 验证某个号称机器验证的证明时。

不适合：当通用数学库用、当 Lean 教程用、当可维护的依赖用——这些是静态配套产物。

## 核心结构：可信面很小

每个项目遵循 Palomar 提交模板：

- 可信的 `Challenge.lean`：只有定理陈述，`sorry` 占位，只 import Mathlib。
- 不可信的 `Solution.lean`：证明，委托给证明库。
- `comparator.json` 与 `formalization.yaml`：提交元数据。
- Lean FRO 的 **Comparator** 工具检查：解法证明的恰好是 Challenge 的陈述、只用三条标准公理（`propext`、`Classical.choice`、`Quot.sound`），并在 Landrun 沙箱内经 Lean 内核（可选独立的 NanoDa 内核）重放证明。验证成功打印 `Your solution is okay!`。

也就是说，要知道「证明了什么」，只需读 `Challenge.lean` / `ChallengeDeps.lean`（仅含 Mathlib 定义），证明库本身不必通读。

## 怎么安装 / 使用

没有包可装——克隆仓库，在项目子目录里构建。要求：`elan`（Lean 工具链管理器，会按 `lean-toolchain` 自动选正确版本）+ Git；跑完整 Comparator 还要 Linux、Go、Rust/Cargo、Python 3 和可用的 Landrun（Landlock）沙箱。`.lake/`（Mathlib 缓存 + 构建产物）要预留几个 GB 磁盘。

```bash
git clone https://github.com/anthropics/formal-math.git
cd formal-math/zeta23          # 或 3sum-apsp、eth、vp-vnp、lattices、isp-hilbert-spaces
lake exe cache get             # 拉预编译的 Mathlib（几个 GB）；失败/离线时下一步会从源码编译 Mathlib（数小时 CPU）
lake build                     # 构建库 + Challenge 与 Solution 模块
lake env lean scripts/PrintAxioms.lean   # 公理审计：每个定理只依赖 [propext, Classical.choice, Quot.sound]
./scripts/verify-comparator.sh # 最强的独立检查（Comparator + lean4export + NanoDa + Landrun）
# 或在项目目录里：bash ../.github/scripts/comparator-check.sh
```

预期结果：无报错；`declaration uses 'sorry'` 警告**只**来自可信的 Challenge 文件（zeta23 里 `Challenge.lean` 有 17 处、`Challenge/XiPrime.lean` 有 6 处），证明库和 Solution 模块里一条都没有。CI（`.github/workflows/lean-projects.yml`）对每个改动的项目跑同样的标准。

## 注意事项

- 不维护、不接受贡献（zeta23 README 原话："Research artifact. Not maintained and not accepting contributions."）。
- 构建很重：数 GB 磁盘；预编译缓存不可用时从源码编译 Mathlib 要数小时 CPU。
- 完整 Comparator 验证仅限 Linux，需要 Landrun/Landlock 沙箱 + Go/Rust/Python 工具链。
- **不要对已构建过 `Challenge` / `Solution` 的树跑 Comparator**——先用干净检出，或删掉 `.lake/build/lib/lean/{Challenge,Solution}*`。
- `lattices/` 未提交 Palomar（无 `formalization.yaml`），CI 只在手动触发时验证它；各项目工具链 pin 文件在 `.github/pins/<项目>.env`，互不相同。
- 可选：`cd docbuild && lake build Zeta23:docs` 生成 doc-gen4 API 文档（很慢，会把 Mathlib 也文档化）。
- 其余五个子目录的 README 除根 README 的表格外未逐一核实；arXiv 链接与各项目的 Palomar 提交状态未独立验证；未实际构建过。

## 相关链接

- 仓库：https://github.com/anthropics/formal-math
- zeta23 项目：https://github.com/anthropics/formal-math/tree/main/zeta23
- zeta23 论文：https://arxiv.org/abs/2608.13637
- Palomar 注册表：https://palomar-registry.org ；提交：https://submit.palomar-registry.org
- Comparator：https://github.com/leanprover/comparator
