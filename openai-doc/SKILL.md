# OpenAI Doc（DOCX）— Muse 适配版

## 来源与现状
- 原址 https://github.com/openai/skills/tree/main/skills/.curated/doc 已不存在：2026-05-01 提交 228962ad「Remove curated doc skill (#382)」将其删除；openai/skills 仓库整体 deprecated，现行示例迁往 https://github.com/openai/plugins ，其中无同名 doc 技能（有 google-drive/google-docs 等不同物）。
- 本次深读删除前一版（父提交 45d05d75）只读快照。许可证：Apache-2.0。

## 学了什么（原技能要点，自述提炼）
- DOCX 读/建/改，版式保真优先：python-docx 做结构化编辑（标题/样式/表格/列表），每轮有意义修改后渲染回看。
- 视觉检查环：soffice 转 PDF → pdftoppm 转 PNG 逐页看；或 bundled scripts/render_docx.py；工具缺失时退回 python-docx 抽文本并明说版式风险。
- 质量线：字体/间距/边距/层级一致，表格图表可读对齐，只用 ASCII 连字符，引文人话、无占位符；交付前 100% 缩放逐页复查、清临时文件。
- render_docx.py（约 260 行）：校验 soffice/pdftoppm 存在；从 OOXML word/document.xml 的 pgSz（twips）算 DPI，失败则转 PDF 读页尺寸兜底；soffice 无头转换（独立 UserInstallation profile 防锁，DOCX→PDF 失败再 DOCX→ODT→PDF）；pdf2image/Poppler 光栅化为 page-N.png（默认上限 1600x2000）。

## 安全排查
- 密钥/环境变量：无。网络：无外发、无下载。
- 命令执行：subprocess 以参数数组调用 soffice（无 shell 拼接），输入路径来自命令行参数；转换在 TemporaryDirectory 内，输出只写指定 output_dir。注意打开不可信 DOCX 本身有宏/外部链接风险，LibreOffice 无头转换相对安全但仍应只处理可信文件。
- 写文件：output_dir 下 page-*.png（同名覆盖）；XML 解析用标准库 ElementTree 解析 zip 内 document.xml，不可信文件留意 zip 炸弹/XXE（标准库默认不解析外部实体）。
- 依赖：python-docx、pdf2image + 系统 libreoffice/poppler，安装须用户同意。
- 结论：本地工具链，风险低。

## Muse 适配映射
- 映射 Muse documents 技能（/opt/muse/skills/documents/）：artifact.create_file/edit 建改 Word，保留可编辑源，交付前查版式；原技能的「改—渲染—逐页看」环与质量线直接并入。
- 本机已有 python-docx 1.1.0、soffice、pdftoppm；缺 pdf2image 时用 soffice+pdftoppm 两步法等价替代，不必为此装包。

## 沙盒验收（2026-12-13）
- 真生成 /tmp/openai-doc-sample.docx（标题+正文+2x2 表格，36,894 字节），python-docx 回读段落与表格内容完全一致。
- soffice 转 PDF 成功，pdftoppm 产出 page-1.png（12,703 字节），视觉环通。
- render_docx.py py_compile 通过；--help 因缺 pdf2image 导入失败（如实记录），已用等价两步法替代验证。
