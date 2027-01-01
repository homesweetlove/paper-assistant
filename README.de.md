<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Paper Assistant

**Offline-Prüfung koreanischer Manuskripte + optionales KI-Schreiben von Forschungsarbeiten**

[![Python CI](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml)
[![Windows EXE](https://img.shields.io/badge/Windows-EXE-236d9d?logo=windows)](https://github.com/homesweetlove/paper-assistant/releases)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3572A5?logo=python&logoColor=white)](pyproject.toml)
[![MIT License](https://img.shields.io/badge/License-MIT-197B64)](LICENSE)

[**한국어 설명**](README.ko.md) · [**Releases**](https://github.com/homesweetlove/paper-assistant/releases) · [**Change log**](CHANGELOG.md)

</div>

Paper Assistant hilft Prüfenden, Passagen in koreanischen wissenschaftlichen Arbeiten und Berichten zu finden, die erneut angesehen werden sollten. Der ursprüngliche Prüfmodus arbeitet **lokal**, ohne KI-API, Internetverbindung, Telemetrie oder serverseitigen Dokument-Upload. Die Vorschläge sind transparente, regelbasierte Heuristiken — **keine Urteile über Korrektheit oder Forschungsqualität**.

Das optionale Fenster **AI 논문 작성** verbindet sich mit einem separat installierten [Google Research PaperOrchestra](https://github.com/google-research/paper-orchestra). Es ist Opt-in und sendet bereitgestellte Forschungsmaterialien erst nach einer Bestätigung an konfigurierte externe Modell-/Such-APIs. Die beiden Modi sind unabhängig.

## Überblick

| | Funktion | Was sie leistet |
| --- | --- | --- |
| 📝 | Textprüfung | Lange Sätze, umgangssprachliche Satzenden, Ich-Form, wiederholte Ausdrücke |
| 📚 | Optionale akademische Prüfungen | Abkürzungsdefinitionen, uneinheitliche Millisekunden-Einheiten, Abbildungen/Tabellen ohne passende Referenz im Fließtext |
| 📈 | Statistiken | Zeichen-, Satz-, Absatz- und Wortzahlen, wiederholte Wörter und DOI-Zeichenfolgenzählungen |
| 🔎 | Prüfnavigation | Farbige Hervorhebung von Hinweisen, Klick zum Springen, Hinweisliste, Live-Analyse |
| 🔐 | Schutz des Originals | Liest Word-Dokumente, ohne sie zu ändern; verhindert das Überschreiben der Eingabe oder vorhandener Ausgabedateien |
| 📑 | Prüfbericht | Speichert einen separaten HTML- oder Markdown-Bericht mit Kontextausschnitten |
| 🧩 | Word-VBA | Optionale, vom Benutzer ausgelöste Prüfkommentare; vorhandene Hervorhebungen und Benutzerkommentare bleiben erhalten |
| 🎻 | Optionales KI-Schreiben | PaperOrchestra-Gliederung, Literaturüberblick, Abschnittsentwurf, Überarbeitung und optionale Abbildungserzeugung |
| 🌐 | Koreanisch/Englisch | Sprachspezifische Schreibanweisungen; Koreanisch verwendet XeLaTeX und das Paket `kotex` |
| 🗂️ | Forschungsprojekte | Getrennte lokale Notizen, Snapshots und erzeugte Ergebnisse für sEMG und RAM Flow |

## Installation und Start

**Windows:** Holen Sie die optionale paketierte Datei `PaperAssistant.exe` von [GitHub Releases](https://github.com/homesweetlove/paper-assistant/releases), sobald sie verfügbar ist. Sie ist derzeit **unsigniert**; prüfen Sie daher Herkunft und SHA-256-Prüfsumme. Unter Windows kann eine SmartScreen-Warnung erscheinen. Für die Python-GUI ist keine Excel- oder Word-Installation nötig.

**Python (Windows/Linux/macOS):**

```bash
python -m pip install -r requirements.txt
python paper_assistant.pyw
```

Python 3.10+ und Tkinter sind erforderlich. Auf einigen Linux-Distributionen ist Tkinter ein separates Systempaket. Die Unterstützung für Word-`.docx` nutzt `python-docx`.

### Optionale PaperOrchestra-Anbindung (KI-Modus)

Diese Integration **bündelt nicht** Googles Forschungsframework, KI-Modelle oder TeX. Installieren Sie PaperOrchestra separat gemäß [dessen README](https://github.com/google-research/paper-orchestra#installation), einschließlich der Python-3.11-Umgebung und der Gemini-API-Konfiguration.

1. Öffnen Sie `AI 논문 작성` in der Symbolleiste von Paper Assistant. Diese Funktion läuft in der bestehenden Windows-Tkinter-App; sie startet nicht das vorgelagerte, auf Linux ausgerichtete Streamlit-Frontend.
2. Wählen Sie ein Projekt (`sEMG` oder `RAM Flow`) und die Manuskriptsprache (`한국어` oder `English`).
3. Wählen Sie den lokalen PaperOrchestra-Ordner (Standard ist `Documents/ResearchPapers/paper-orchestra`). Verwenden Sie das `.venv` dieser Installation für KI-Abhängigkeiten.
4. Tragen Sie **Research Idea** und **Experimental Log** in getrennten Registerkarten ein. Speichern Sie bei Bedarf lokal; die App behält Sicherungen geänderter Notizen. Legen Sie für Abbildungen geprüfte PNG/JPEG/PDF-Dateien unter `PaperAssistant/projects/<project>/figures` im Arbeitsbereichsverzeichnis ab.
5. Wählen Sie ein Modell und eine Vorlage. Drücken Sie `AI 논문 작성 시작`, prüfen Sie die Bestätigung zu externer Übertragung/Kosten und beobachten Sie das Ausführungsprotokoll. Ausgaben werden in neu erstellten, mit Zeitstempel versehenen Ordnern `PaperAssistant/runs/<project>/` gespeichert.

**Koreanische Manuskripte:** Die Integration ergänzt koreanische akademische Schreibanweisungen und fordert eine Unicode-fähige Kompilierung über `xelatex`, `bibtex` und `kotex` an. Installieren Sie diese Werkzeuge zuerst über MiKTeX oder TeX Live. Die enthaltenen CVPR/ICLR-Vorlagen sind *Beispiele*, keine KCI-konformen Vorlagen. Koreanische Ergebnisse erfolgen nach bestem Bemühen und erfordern weiterhin die Prüfung von Zitaten, numerischen Aussagen, Layout und den Vorgaben der Zielzeitschrift. Eine fehlgeschlagene Kompilierung wird als Fehler angezeigt; die App behauptet nicht, dass ein PDF erfolgreich erzeugt wurde, sofern die Datei nicht existiert.

**Datenschutz:** Die Offline-Prüfung stellt weiterhin keine API-Anfragen. Das KI-Schreiben stellt Drittanfragen über Ihre separate PaperOrchestra-Umgebung. API-Schlüssel gehören in die lokale `.env` dieses Checkouts, niemals in ein Manuskript oder ein committetes Repository. Die App selbst speichert keine API-Schlüssel. Siehe [Security](SECURITY.md).

**Lizenz:** Dieses Projekt steht unter der MIT-Lizenz. Das separat installierte PaperOrchestra-Projekt steht unter der Apache-2.0-Lizenz und wird hier nicht weitergegeben; behalten Sie dessen Originalhinweise bei und halten Sie dessen Bedingungen ein.

### Schreibgeschützter Manuskriptablauf

1. Öffnen Sie eine `.docx`-, `.txt`- oder `.md`-Datei — oder fügen Sie Text direkt ein.
2. Prüfen Sie Satz-/Stil-/Wiederholungsvorschläge und ändern Sie bei Bedarf den Schwellenwert für lange Sätze.
3. Schalten Sie **experimentelle akademische Prüfungen** nur ein, wenn Sie zusätzliche Notationsvorschläge möchten.
4. Exportieren Sie einen **separaten HTML- oder Markdown-Bericht**. Das Eingabedokument wird niemals automatisch zurückgeschrieben.
5. Erstellen Sie bei Bedarf einen **neuen, nur Text enthaltenden DOCX-Entwurf**. Dabei werden Abbildungen, Formatvorlagen, Fußnoten oder eingebettete Objekte des Originaldokuments **nicht** kopiert, und das geladene Original kann nicht überschrieben werden.

Der `.docx`-Analysator berücksichtigt Absätze und Tabellen in Lesereihenfolge; einige Elemente wie Fußnoten oder eingebettete Formen werden möglicherweise nicht einbezogen. Bewahren Sie das Originaldokument stets auf.

## Microsoft Word VBA (optional)

- `PaperAssist_ko.bas` — koreanische Prüfkommentare; gespeichert in der mit koreanischem Windows kompatiblen CP949-Kodierung.
- `PaperAssist.bas` — einfachere englischsprachige Prüfkommentare.

Öffnen Sie Word → `Alt + F11` → **File → Import File** und importieren Sie **nur ein** Modul. Führen Sie `전체검사` (Koreanisch) oder `CheckAll` (Englisch) manuell aus; führen Sie `표시지우기` oder `ClearMarks` aus, um **nur die eigenen Kommentare von Paper Assistant** zu entfernen. Vorhandene Dokumenthervorhebungen und Kommentare anderer Personen bleiben erhalten. Es gibt keinen automatischen 1-Sekunden-Timer und kein `AutoExec`-Makro. Die Makrosicherheitseinstellungen von Word bleiben in der Verantwortung der Benutzerin oder des Benutzers.

## Build und Qualität

```bash
python -m unittest discover -s tests -v
python -m py_compile paper_assistant.pyw
```

CI führt Offline-Tests unter Windows und Linux aus. Der Windows-Release-Workflow paketiert die GUI mit PyInstaller und veröffentlicht bei einem `v*`-Tag eine EXE mit SHA-256. Siehe [Release-Anleitung](docs/RELEASE.md).

## Einschränkungen

- Koreanische Segmentierung und Schreibregeln sind näherungsweise. Einige Vorschläge sind falsch positiv.
- Die Erkennung von DOI-Zeichenfolgen ist **keine** DOI-Prüfung; es gibt keine externe Zitatabfrage.
- Akademische Prüfungen können Neuheit, statistische Gültigkeit, sachliche Richtigkeit, Plagiat oder die Publikationsfähigkeit einer Arbeit nicht bewerten.
- Berichtsdateien können Manuskriptausschnitte enthalten. Behandeln Sie sie als privates Forschungsmaterial.
- Das VBA-Verhalten hat Sicherheitsprüfungen auf Quellcodeebene, muss aber in der vom Benutzer installierten Microsoft-Word-Version validiert werden.
- KI-Schreiben erfordert eine korrekt installierte vorgelagerte Umgebung, Netzwerk-/API-Zugang und (für PDF-Ausgabe) TeX. Der Modellzugang kann Kosten verursachen. KI-generierter Text validiert weder experimentelle Ergebnisse noch die Publikationseignung.

Der Quellcode wird unter der [MIT License](LICENSE) veröffentlicht. Siehe [Security](SECURITY.md) und [Changelog](CHANGELOG.md).
