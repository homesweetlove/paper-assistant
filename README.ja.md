<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Paper Assistant

**韓国語原稿のオフラインレビュー + 任意の AI 研究論文執筆**

[![Python CI](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml)
[![Windows EXE](https://img.shields.io/badge/Windows-EXE-236d9d?logo=windows)](https://github.com/homesweetlove/paper-assistant/releases)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3572A5?logo=python&logoColor=white)](pyproject.toml)
[![MIT License](https://img.shields.io/badge/License-MIT-197B64)](LICENSE)

[**한국어 설명**](README.ko.md) · [**Releases**](https://github.com/homesweetlove/paper-assistant/releases) · [**Change log**](CHANGELOG.md)

</div>

Paper Assistant は、韓国語の学術論文や報告書で再確認すべき箇所を見つけるためのツールです。本来のレビューモードは **ローカル** で動作し、AI API、インターネット接続、テレメトリ、サーバー側への文書アップロードを使いません。提案内容は透明なルールベースのヒューリスティックであり、**正しさや研究の質についての判定ではありません**。

任意の **AI 논문 작성** ウィンドウは、別途インストールした [Google Research PaperOrchestra](https://github.com/google-research/paper-orchestra) に接続します。オプトイン機能であり、確認のあとでのみ、入力した研究資料を設定済みの外部モデル/検索 API に送信します。2 つのモードは独立しています。

## 主な機能

| | 機能 | 内容 |
| --- | --- | --- |
| 📝 | 文章検査 | 長い文、会話調の語尾、一人称表現、反復表現 |
| 📚 | 任意の学術チェック | 略語の定義、ミリ秒単位の不一致、本文参照のない図/表 |
| 📈 | 統計 | 文字数、文数、段落数、単語数、反復語、DOI 文字列の件数 |
| 🔎 | レビューナビゲーター | 指摘の色分け強調、クリックでジャンプ、指摘一覧、ライブ解析 |
| 🔐 | 原本保護 | Word 文書を変更せずに読み取り、入力ファイルや既存の出力ファイルの上書きを防止 |
| 📑 | レビュー報告書 | 文脈付き抜粋を含む、別ファイルの HTML または Markdown 報告書を保存 |
| 🧩 | Word VBA | ユーザーが実行する任意のレビューコメント。既存のハイライトとユーザーコメントを保持 |
| 🎻 | 任意の AI 執筆 | PaperOrchestra によるアウトライン、文献レビュー、節の執筆、推敲、任意の図生成 |
| 🌐 | 韓国語/英語 | 言語ごとの執筆指示。韓国語では XeLaTeX と `kotex` パッケージを使用 |
| 🗂️ | 研究プロジェクト | sEMG と RAM Flow のローカルメモ、スナップショット、生成結果を分離して保存 |

## インストールと実行

**Windows:** 利用可能な場合は、[GitHub Releases](https://github.com/homesweetlove/paper-assistant/releases) から任意のパッケージ版 `PaperAssistant.exe` を入手できます。現在は **未署名** のため、入手元と SHA-256 チェックサムを確認してください。Windows SmartScreen の警告が表示されることがあります。Python GUI の利用に Excel や Word のインストールは不要です。

**Python (Windows/Linux/macOS):**

```bash
python -m pip install -r requirements.txt
python paper_assistant.pyw
```

Python 3.10+ と Tkinter が必要です。一部の Linux ディストリビューションでは、Tkinter は別のシステムパッケージです。Word `.docx` のサポートには `python-docx` を使います。

### 任意の PaperOrchestra 接続 (AI モード)

この連携は、Google の研究フレームワーク、AI モデル、TeX を **同梱しません**。Python 3.11 環境と Gemini API の設定を含め、[PaperOrchestra の README](https://github.com/google-research/paper-orchestra#installation) に従って別途インストールしてください。

1. Paper Assistant のツールバーで `AI 논문 작성` を開きます。この機能は既存の Windows Tkinter アプリで動作し、上流の Linux 向け Streamlit フロントエンドは起動しません。
2. プロジェクト (`sEMG` または `RAM Flow`) と原稿言語 (`한국어` または `English`) を選びます。
3. ローカルの PaperOrchestra フォルダーを選択します (既定値は `Documents/ResearchPapers/paper-orchestra`)。AI の依存関係には、そのインストールの `.venv` を使います。
4. **Research Idea** と **Experimental Log** を別々のタブに入力します。必要ならローカルに保存できます。アプリは変更されたメモのバックアップを保持します。図を使う場合は、検証済みの PNG/JPEG/PDF ファイルをワークスペースディレクトリの `PaperAssistant/projects/<project>/figures` に置きます。
5. モデルとテンプレートを選びます。`AI 논문 작성 시작` を押し、外部送信/費用の確認を確認し、実行ログを監視します。出力は、新しく作成されるタイムスタンプ付きの `PaperAssistant/runs/<project>/` フォルダーに保存されます。

**韓国語原稿:** この連携は韓国語の学術執筆指示を追加し、`xelatex`、`bibtex`、`kotex` による Unicode 対応のコンパイルを要求します。先に MiKTeX または TeX Live でこれらのツールをインストールしてください。同梱の CVPR/ICLR テンプレートは *例* であり、KCI 準拠のテンプレートではありません。韓国語の結果はベストエフォートであり、引用、数値の主張、レイアウト、対象ジャーナルの規定の確認がなお必要です。コンパイル失敗はエラーとして表示されます。PDF が存在しない限り、アプリは PDF の成功を主張しません。

**プライバシー:** オフラインレビューは引き続き API リクエストを行いません。AI 執筆は、別途用意した PaperOrchestra 環境を通じて第三者リクエストを行います。API キーはそのチェックアウトのローカル `.env` に置き、原稿やコミット済みリポジトリには置かないでください。アプリ自体は API キーを保存しません。[Security](SECURITY.md) を参照してください。

**ライセンス:** このプロジェクトは MIT ライセンスです。別途インストールする PaperOrchestra プロジェクトは Apache-2.0 ライセンスであり、ここでは再配布しません。元の表示を保持し、その条件に従ってください。

### 読み取り専用の原稿ワークフロー

1. `.docx`、`.txt`、`.md` ファイルを開くか、テキストを直接貼り付けます。
2. 文/文体/反復の提案を確認し、必要に応じて長文のしきい値を変更します。
3. 追加の表記提案が必要な場合にのみ、**実験的な学術チェック** をオンにします。
4. **別ファイルの HTML または Markdown 報告書** をエクスポートします。入力文書が自動で書き戻されることはありません。
5. 必要なら、**新しいテキストのみの DOCX 草稿** を作成します。この機能は元文書の図、スタイル、脚注、埋め込みオブジェクトを **コピーせず**、読み込んだ原本を上書きできません。

`.docx` 解析器は段落と表を読み順で含めます。脚注や埋め込み図形など、一部の要素は含まれないことがあります。必ず原本を保持してください。

## Microsoft Word VBA (任意)

- `PaperAssist_ko.bas` — 韓国語のレビューコメント。韓国語 Windows 互換の CP949 エンコーディングで保存されています。
- `PaperAssist.bas` — より単純な英語のレビューコメント。

Word を開く → `Alt + F11` → **File → Import File** で、モジュールを **1 つだけ** インポートします。`전체검사` (韓国語) または `CheckAll` (英語) を手動で実行します。`표시지우기` または `ClearMarks` を実行すると、**Paper Assistant 自身のコメントだけ** が削除されます。既存の文書ハイライトと他の人のコメントは保持されます。自動の 1 秒タイマーや `AutoExec` マクロはありません。Word のマクロセキュリティ設定はユーザーの責任です。

## ビルドと品質

```bash
python -m unittest discover -s tests -v
python -m py_compile paper_assistant.pyw
```

CI は Windows と Linux でオフラインテストを実行します。Windows リリースワークフローは PyInstaller で GUI をパッケージし、`v*` タグで SHA-256 付きの EXE を公開します。[リリース手順](docs/RELEASE.md) を参照してください。

## 制限事項

- 韓国語の分割と執筆ルールは近似です。一部の提案は偽陽性になります。
- DOI 文字列の検出は DOI の検証では **ありません**。外部の引用検索はありません。
- 学術チェックは、新規性、統計的妥当性、事実の正確さ、盗用、論文が掲載可能かどうかを評価できません。
- 報告書ファイルには原稿の抜粋が含まれることがあります。非公開の研究資料として扱ってください。
- VBA の動作にはソースレベルの安全チェックがありますが、ユーザーがインストールした Microsoft Word のバージョンで検証する必要があります。
- AI 執筆には、正しくインストールされた上流環境、ネットワーク/API アクセス、および (PDF 出力には) TeX が必要です。モデル利用には費用がかかることがあります。AI が生成した文章は、実験結果や掲載適格性を検証しません。

ソースは [MIT License](LICENSE) で公開されています。[Security](SECURITY.md) と [Changelog](CHANGELOG.md) を参照してください。
