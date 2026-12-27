<div align="center">

# Paper Assistant

**Review Korean academic manuscripts offline, then optionally draft with a separately installed PaperOrchestra setup.**

[![Python CI](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3572A5?logo=python&logoColor=white)](pyproject.toml)
[![Offline-first](https://img.shields.io/badge/Offline--first-local%20review-0B6E4F)](#features)
[![Academic Writing](https://img.shields.io/badge/Academic%20Writing-Korean%20%2B%20English-1F4E79)](#features)
[![MIT License](https://img.shields.io/badge/License-MIT-197B64)](LICENSE)
[![Windows EXE](https://img.shields.io/badge/Windows-EXE-236d9d?logo=windows)](https://github.com/homesweetlove/paper-assistant/releases)

[한국어 설명](README.ko.md) · [Quickstart](#quickstart) · [Releases](https://github.com/homesweetlove/paper-assistant/releases) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)

</div>

Paper Assistant is a desktop Tkinter app for Korean papers and reports. Offline review flags passages worth revisiting with transparent, rule-based heuristics. Those marks are review candidates, not verdicts about correctness or research quality.

The optional **AI 논문 작성** window talks to a separately installed [Google Research PaperOrchestra](https://github.com/google-research/paper-orchestra). It sends research notes to configured model and search APIs only after an explicit confirmation. Offline review and AI drafting stay independent.

## Workflow

```mermaid
flowchart TD
    ingest["Ingest manuscript: .docx, .txt, .md, or pasted text"]
    review["Offline rule and structure review"]
    exportReview["Export HTML or Markdown report, or a new text-only DOCX"]
    notes["Research idea and experimental log"]
    ai["Optional AI drafting assist after confirmation"]
    exportAI["Export a new timestamped run folder"]

    ingest --> review --> exportReview
    notes --> ai --> exportAI
```

Offline review never uploads the manuscript. AI drafting uses the idea and log tabs, not an automatic rewrite of the loaded document.

## Features

| Area | What it does |
| --- | --- |
| Text inspection | Long sentences, questions and exclamations, conversational endings, sentence-opening conjunctions, first-person language, intensifiers |
| Repetition | Adjacent duplicate words, repeated sentence endings, frequently used terms |
| Optional academic checks | Missing first definitions for repeated abbreviations, mixed millisecond units, figure or table captions without a matching body reference |
| Statistics | Character, word, sentence, and paragraph counts, average sentence length, top word frequencies, DOI string counts |
| Review navigator | Color-coded highlights, click-to-jump from the issue list, live analysis while typing |
| Original protection | Reads Word files without modifying them; refuses to overwrite the loaded original or an existing output file |
| Review report | Separate HTML or Markdown report with contextual snippets |
| Word VBA | Optional, user-triggered comments; existing highlights and other comments stay in place |
| Optional AI writing | PaperOrchestra outline, literature review, section writing, refinement, and optional figure generation |
| Korean / English | Language-specific writing instructions; Korean mode uses XeLaTeX and `kotex` |
| Research projects | Separate local notes, backups, and generated results for sEMG and RAM Flow |

## Quickstart

**Requirements:** Python 3.10+, Tkinter, and `python-docx` for `.docx` files. On some Linux distributions Tkinter is a separate system package (`python3-tk` on Debian/Ubuntu). The Python GUI does not need Microsoft Word or Excel.

```bash
git clone https://github.com/homesweetlove/paper-assistant.git
cd paper-assistant
python3 -m pip install -r requirements.txt
python3 paper_assistant.pyw
```

On Windows, use `python` in place of `python3` if that is the launcher on `PATH`:

```powershell
python -m pip install -r requirements.txt
python paper_assistant.pyw
```

**Windows package:** When a tagged release exists, `PaperAssistant.exe` is published on [GitHub Releases](https://github.com/homesweetlove/paper-assistant/releases). The build is currently **unsigned**. Check the release origin and SHA-256 checksum. Windows SmartScreen may warn.

### Offline review

1. Open a `.docx`, `.txt`, or `.md` file, or paste text.
2. Adjust the long-sentence threshold and inspect sentence, style, and repetition marks.
3. Turn on **학술 표기 검사(실험적)** only when you want the extra notation checks.
4. Save a **separate HTML or Markdown report**. The loaded file is never written back automatically.
5. If needed, create a **new text-only DOCX draft**. Figures, styles, footnotes, and embedded objects from the original are not copied, and the loaded original cannot be overwritten.

`.docx` analysis reads paragraphs and tables in document order. Footnotes, shapes, and similar objects may be omitted. Keep the original file.

### Optional PaperOrchestra drafting

This repository **does not bundle** PaperOrchestra, AI models, or TeX. Install PaperOrchestra from [its README](https://github.com/google-research/paper-orchestra#installation). Upstream documents a Python 3.11 environment and API keys in that checkout's `.env`.

1. Click **AI 논문 작성**. This opens Paper Assistant's Tkinter window. It does not start PaperOrchestra's Streamlit frontend.
2. Choose a project (`sEMG` or `RAM Flow`) and a language (`한국어` or `English`).
3. Point **엔진 폴더** at the local PaperOrchestra checkout. The default is `Documents/ResearchPapers/paper-orchestra`. The app prefers that checkout's `.venv` interpreter when it exists.
4. Fill **연구 아이디어** and **실험 기록**. **프로젝트 저장 (로컬)** keeps notes under the workspace and writes a backup when saved text changes. Put verified PNG/JPEG/PDF figures in `projects/<project>/figures` inside the workspace. The default workspace is `Documents/ResearchPapers/PaperAssistant`.
5. Choose a model and template (`cvpr2025` or `iclr2025`). Click **AI 논문 작성 시작**, confirm external transmission and cost, then watch the log. **작업 중단** stops a running job. Results go to a new timestamped folder under `runs/<project>/`.

The run is refused while the experimental log is still the built-in placeholder text.

**Korean manuscripts:** Korean mode adds academic-writing instructions and compiles with `xelatex`, `bibtex`, and `kotex`. Install those tools with MiKTeX or TeX Live first. The CVPR/ICLR templates are examples, not KCI journal templates. Check citations, numbers, layout, and the target venue. A PDF is treated as success only when `final_paper.pdf` exists.

**Privacy:** Offline review makes no API requests. AI writing uses the separate PaperOrchestra environment. Keep API keys in that checkout's `.env`, never in a manuscript or this repository. Paper Assistant itself does not store API keys. See [Security](SECURITY.md).

**Licensing:** Paper Assistant is MIT-licensed. PaperOrchestra is Apache-2.0, is installed separately, and is not redistributed here.

## Microsoft Word VBA (optional)

- [`PaperAssist_ko.bas`](PaperAssist_ko.bas) — Korean review comments, saved as CP949 for Korean Windows Word.
- [`PaperAssist.bas`](PaperAssist.bas) — English review comments.

In Word: `Alt + F11` → **File → Import File**, and import **only one** module. Run `전체검사` or `CheckAll` yourself. Run `표시지우기` or `ClearMarks` to remove **only** comments whose text starts with `[PaperAssistant]`. Existing highlights and other comments stay. There is no `AutoExec` macro and no repeating timer. Macro security settings remain the user's responsibility. The `.bas` files are not packed into the Windows EXE.

## Project structure

```text
paper-assistant/
├── paper_assistant.pyw              # Desktop GUI entry point
├── paper_assistant/
│   ├── analysis.py                  # Offline heuristic checks and statistics
│   ├── documents.py                 # Read-only load and safe DOCX export
│   ├── reports.py                   # HTML and Markdown review reports
│   ├── orchestra.py                 # Optional PaperOrchestra run staging
│   ├── orchestra_ui.py              # AI drafting window
│   └── orchestra_bootstrap.py       # Korean XeLaTeX launcher for an external checkout
├── PaperAssist.bas                  # English Word VBA module
├── PaperAssist_ko.bas               # Korean Word VBA module (CP949)
├── tests/                           # Offline unit tests
├── docs/RELEASE.md                  # Windows packaging notes
├── requirements.txt
├── pyproject.toml
├── README.md
├── README.ko.md
├── CHANGELOG.md
├── SECURITY.md
└── LICENSE
```

## Tests and packaging

```bash
python3 -m unittest discover -s tests -v
python3 -m py_compile paper_assistant.pyw
```

CI runs the offline tests on Windows and Linux with Python 3.10 and 3.12. The Windows workflow builds `PaperAssistant.exe` with PyInstaller and, on a `v*` tag, publishes the EXE and a SHA-256 file. See [release instructions](docs/RELEASE.md).

## Limitations

- Korean sentence splitting and writing checks are approximate. False positives happen.
- DOI string counts are not DOI verification. There is no external citation lookup.
- The checks do not judge novelty, statistical validity, factual accuracy, plagiarism, or publishability.
- Report files may include manuscript excerpts. Treat them as private research material.
- VBA behavior has source-level safety checks and still needs validation in the installed Word version.
- AI writing needs a working upstream install, network/API access, and TeX for PDF output. Model use may cost money. Generated text does not validate experiments or publication eligibility.

Released under the [MIT License](LICENSE). See [Security](SECURITY.md) and [Changelog](CHANGELOG.md).
