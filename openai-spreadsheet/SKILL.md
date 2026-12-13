# OpenAI Spreadsheet — Muse 适配版（已下架，历史版提炼）

## 来源与现状
- 原址 https://github.com/openai/skills/tree/main/skills/.curated/spreadsheet 已不存在：2026-12-13 克隆核查 curated 目录无此项、公开页 404。git 历史：2026-01-27 加入（#51），2026-04-16 与 slides 一并移除（fdf90d6 "Remove spreadsheets and slides skills" #350）；openai/plugins 现行仓亦无同名技能（只有 google-drive 插件的 google-sheets、public-equity-investing 的建模技能等近亲，非同一技能）。
- 本文件基于移除前一版（e6afb0d，2026-04-14）深读提炼，作方法论存档；许可证 Apache-2.0（目录内 LICENSE.txt）。引用时须注明已下架、非现行官方技能。

## 学了什么（自述提炼）
- 定位：创建/编辑/分析/格式化 .xlsx/.csv/.tsv，公式感知工作流+重算缓存+视觉复核。工具分工：openpyxl 做 xlsx 编辑与格式化、pandas 做分析与 CSV/TSV、openpyxl.chart 做原生图表；中间文件放 tmp/spreadsheets/ 用完删、成品放 output/spreadsheet/、文件名稳定。
- 公式纪律：派生值一律用公式不硬编码；不用动态数组函数（FILTER/XLOOKUP/SORT/SEQUENCE）；复杂逻辑拆辅助格；避易失函数（INDIRECT/OFFSET）；引用参数格不写魔法数（如 `=H6*(1+$B$3)`）；绝对/相对引用分清；防 #REF!/#DIV/0!/#VALUE!/#N/A/#NAME?、循环引用与差一错误；不用 =TABLE 数据表。
- 重算与视觉复核：openpyxl 不求值，交付前尽量用重算工具缓存公式结果；有 LibreOffice+Poppler 时 soffice 转 PDF、pdftoppm 出图逐表看布局/裁切/溢字；无工具时明说需本地复核。
- 格式纪律：改已有表先渲染看原样、保格式不动、新填格对齐既有样式、非用户要求不重设计；新表数字/日期/百分比（默认一位小数）/货币格式到位，表头与输入/派生格视觉区分，填充边框合并克制、列宽行高可读、合计为上方简单求和、留白分节。
- 颜色约定（无样式指导时）：蓝=用户输入、黑=公式派生、绿=链接导入、灰=静态常量、橙=待复核、浅红=错误、紫=控制逻辑、青=可视化/KPI；金融模型另有零显示 `-`、负数红括号、倍数 `5.2x`、表头标单位、输入在批注引源；IB 版式（LBO/DCF/三表）藏网格线、合计上边框、节标题深色合并、数字右对齐标签左对齐。
- 引用纪律：表内以纯文本 URL 引源，金融输入在单元格批注引源，逐行外部数据加来源列。
- 示例脚本（references/examples/openpyxl/，4 个）：create_basic_spreadsheet（双表+SUM+列宽）、create_spreadsheet_with_styling（表头/高亮样式、行内 SUM、INDEX+MATCH 取胜者、合并格、FormulaRule 条件格式）、styling_spreadsheet（合并标题、边框合计）、read_existing_spreadsheet（load_workbook 回读打印；无输入时在系统临时目录自造样例）。均 argparse `--output/--input`，自动建父目录。

## 安全排查
- 密钥：无环境变量、无网络、无外发；示例数据为虚构人名地址。
- 写文件：仅写 `--output` 指定路径（默认当前目录文件名）并自动建父目录——调用时给明确输出路径，避免覆盖既有文件；read 示例无输入时写系统临时目录样例。
- 命令执行/下载：脚本本身不执行外部命令；SKILL.md 建议装依赖（uv/pip install openpyxl pandas、brew/apt 装 libreoffice poppler）——Muse 侧依赖装沙盒 venv、不动系统包，sudo apt 类指令不照跑。
- 数据风险：编辑用户既有表时覆写公式/格式是主要风险，按原技能先渲染、保格式、改后回读核公式；含宏/外部链接的工作簿不执行宏、外部链接值按绿/红标注来源。
- 结论：本地文件技能，安全；闸门在输出路径与既有表保真。

## Muse 适配映射
- 主路线走 Muse documents 技能：新表用 artifact 文件构建（spreadsheet guide），改表保公式/表名/结构，交付前回读核数；本技能作公式纪律、颜色约定、金融/IB 版式与重算复核的补充清单。
- 本机有 openpyxl 与 LibreOffice：需要脚本级精细控制时在沙盒 venv 跑 openpyxl 生成、soffice 无头重算缓存值并渲染复核，再交付 xlsx；CSV/TSV 分析同理。
- 与 univer（嵌入式表格 SDK）、google-sheets 类云表的区别：本技能是本地 xlsx 文件生产，不做在线协作与嵌入。

## 沙盒验收（2026-12-13）
- 沙盒 venv 装 openpyxl 3.1.5；4 个示例脚本全部实跑成功（3 个生成 xlsx、read 示例回读双表数据正确）；py_compile 通过。
- 按技能规范真生成样例表（税率参数格、数量×单价公式、含税公式引用 $B$1、SUM 合计、货币/百分比格式、蓝字输入、表头填充加粗、来源列、柱状图）：回读核公式/格式/列宽/图表均在；styling 示例回读核行内 SUM、INDEX+MATCH、合并格、条件格式规则均在。
- LibreOffice 无头重算后缓存值断言通过：小计合计 145、含税合计 163.85（=145×1.13）。
