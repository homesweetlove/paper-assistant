<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Paper Assistant

**韩文学术稿件离线审阅 + 可选的 AI 研究论文写作**

[![Python CI](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml)
[![Windows EXE](https://img.shields.io/badge/Windows-EXE-236d9d?logo=windows)](https://github.com/homesweetlove/paper-assistant/releases)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3572A5?logo=python&logoColor=white)](pyproject.toml)
[![MIT License](https://img.shields.io/badge/License-MIT-197B64)](LICENSE)

[**한국어 설명**](README.ko.md) · [**Releases**](https://github.com/homesweetlove/paper-assistant/releases) · [**Change log**](CHANGELOG.md)

</div>

Paper Assistant 帮助审阅者找出韩文学术论文和报告中值得再看的段落。其原有审阅模式在 **本地** 运行，不使用 AI API、互联网连接、遥测或服务器端文档上传。它给出的建议是透明的、基于规则的启发式结果，**并非对正确性或研究质量的判定**。

可选的 **AI 논문 작성** 窗口会连接到单独安装的 [Google Research PaperOrchestra](https://github.com/google-research/paper-orchestra)。该功能需主动启用，并且仅在确认之后，才会把提供的研究材料发送到已配置的外部模型/检索 API。两种模式相互独立。

## 主要功能

| | 功能 | 作用 |
| --- | --- | --- |
| 📝 | 文本检查 | 长句、口语化结尾、第一人称用语、重复表达 |
| 📚 | 可选学术检查 | 缩写定义、毫秒单位不一致、正文中缺少对应引用的图/表 |
| 📈 | 统计 | 字符数、句子数、段落数、词数、重复词以及 DOI 字符串计数 |
| 🔎 | 审阅导航 | 按问题着色高亮、点击跳转、问题列表、实时分析 |
| 🔐 | 原文保护 | 读取 Word 文档但不修改；阻止覆盖输入文件或已有输出文件 |
| 📑 | 审阅报告 | 保存单独的 HTML 或 Markdown 报告，并附带上下文摘录 |
| 🧩 | Word VBA | 由用户触发的可选审阅批注；保留已有高亮和用户批注 |
| 🎻 | 可选 AI 写作 | PaperOrchestra 提纲、文献综述、分节写作、润色，以及可选的插图生成 |
| 🌐 | 韩语/英语 | 按语言提供写作说明；韩语使用 XeLaTeX 和 `kotex` 宏包 |
| 🗂️ | 研究项目 | 分别保存 sEMG 与 RAM Flow 的本地笔记、快照和生成结果 |

## 安装与运行

**Windows:** 如有提供，可从 [GitHub Releases](https://github.com/homesweetlove/paper-assistant/releases) 获取可选的打包版 `PaperAssistant.exe`。该文件目前 **未签名**，请核对其来源和 SHA-256 校验和。Windows SmartScreen 可能会显示警告。使用 Python GUI 不需要安装 Excel 或 Word。

**Python (Windows/Linux/macOS):**

```bash
python -m pip install -r requirements.txt
python paper_assistant.pyw
```

需要 Python 3.10+ 和 Tkinter。在部分 Linux 发行版中，Tkinter 是单独的系统软件包。Word `.docx` 支持使用 `python-docx`。

### 可选的 PaperOrchestra 连接（AI 模式）

此集成 **不捆绑** Google 的研究框架、AI 模型或 TeX。请按照 [其 README](https://github.com/google-research/paper-orchestra#installation) 单独安装 PaperOrchestra，包括其 Python 3.11 环境和 Gemini API 配置。

1. 在 Paper Assistant 工具栏中打开 `AI 논문 작성`。此功能在现有的 Windows Tkinter 应用中运行；它不会启动上游面向 Linux 的 Streamlit 前端。
2. 选择项目（`sEMG` 或 `RAM Flow`）和稿件语言（`한국어` 或 `English`）。
3. 选择本地 PaperOrchestra 文件夹（默认值为 `Documents/ResearchPapers/paper-orchestra`）。AI 依赖项请使用该安装中的 `.venv`。
4. 在不同标签页中分别填写 **Research Idea** 和 **Experimental Log**。如需要可在本地保存；应用会保留已更改笔记的备份。若使用插图，请将已核实的 PNG/JPEG/PDF 文件放到工作区目录中的 `PaperAssistant/projects/<project>/figures`。
5. 选择模型和模板。按下 `AI 논문 작성 시작`，查看外部传输/费用确认，并监视执行日志。输出会保存到新创建、带时间戳的 `PaperAssistant/runs/<project>/` 文件夹中。

**韩文稿件:** 该集成会加入韩文学术写作说明，并通过 `xelatex`、`bibtex` 和 `kotex` 请求支持 Unicode 的编译。请先通过 MiKTeX 或 TeX Live 安装这些工具。附带的 CVPR/ICLR 模板是 *示例*，不是符合 KCI 要求的模板。韩文结果属于尽力而为，仍需核对引用、数值主张、版式以及目标期刊规定。编译失败会显示为错误；除非 PDF 确实存在，否则应用不会声称 PDF 已成功生成。

**隐私:** 离线审阅仍然不会发出 API 请求。AI 写作会通过你单独安装的 PaperOrchestra 环境向第三方发出请求。API 密钥应放在该检出目录的本地 `.env` 中，不要写入稿件或已提交的仓库。应用本身不存储 API 密钥。参见 [Security](SECURITY.md)。

**许可:** 本项目采用 MIT 许可。单独安装的 PaperOrchestra 项目采用 Apache-2.0 许可，此处不再分发；请保留其原始声明并遵守其条款。

### 只读稿件工作流

1. 打开 `.docx`、`.txt` 或 `.md` 文件，或直接粘贴文本。
2. 查看句子/文体/重复方面的建议，并按需调整长句阈值。
3. 仅在需要额外的书写规范建议时，打开 **实验性学术检查**。
4. 导出 **单独的 HTML 或 Markdown 报告**。输入文档绝不会被自动写回。
5. 如有需要，可创建 **新的纯文本 DOCX 草稿**。此功能 **不会** 复制原文的图、样式、脚注或嵌入对象，也不能覆盖已加载的原文。

`.docx` 分析器会按阅读顺序包含段落和表格；脚注或嵌入形状等部分元素可能不会被包含。请始终保留原始文档。

## Microsoft Word VBA（可选）

- `PaperAssist_ko.bas` — 韩文审阅批注；以兼容韩文 Windows 的 CP949 编码保存。
- `PaperAssist.bas` — 较简单的英文审阅批注。

打开 Word → `Alt + F11` → **File → Import File**，并且 **只导入一个** 模块。手动运行 `전체검사`（韩文）或 `CheckAll`（英文）；运行 `표시지우기` 或 `ClearMarks` 时，**只会删除 Paper Assistant 自己的批注**。文档中已有的高亮和其他人的批注会保留。没有自动的 1 秒计时器，也没有 `AutoExec` 宏。Word 宏安全设置仍由用户自行负责。

## 构建与质量

```bash
python -m unittest discover -s tests -v
python -m py_compile paper_assistant.pyw
```

CI 会在 Windows 和 Linux 上运行离线测试。Windows 发布工作流使用 PyInstaller 打包 GUI，并在 `v*` 标签上发布带 SHA-256 的 EXE。参见 [发布说明](docs/RELEASE.md)。

## 限制

- 韩文分句和写作规则是近似的。部分建议会是误报。
- DOI 字符串检测 **不是** DOI 核验；没有外部引文检索。
- 学术检查无法评估新颖性、统计有效性、事实准确性、抄袭，或论文是否可发表。
- 报告文件可能包含稿件摘录。请按私有研究材料处理。
- VBA 行为有源码级安全检查，但仍须在用户已安装的 Microsoft Word 版本中验证。
- AI 写作需要正确安装的上游环境、网络/API 访问，以及（若要输出 PDF）TeX。模型访问可能产生费用。AI 生成的文本并不能验证实验结果或发表资格。

源码以 [MIT License](LICENSE) 发布。参见 [Security](SECURITY.md) 和 [Changelog](CHANGELOG.md)。
