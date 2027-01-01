<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<div align="center">

# Paper Assistant

**Relecture hors ligne de manuscrits en coréen + rédaction optionnelle d’articles de recherche par IA**

[![Python CI](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml)
[![Windows EXE](https://img.shields.io/badge/Windows-EXE-236d9d?logo=windows)](https://github.com/homesweetlove/paper-assistant/releases)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3572A5?logo=python&logoColor=white)](pyproject.toml)
[![MIT License](https://img.shields.io/badge/License-MIT-197B64)](LICENSE)

[**한국어 설명**](README.ko.md) · [**Releases**](https://github.com/homesweetlove/paper-assistant/releases) · [**Change log**](CHANGELOG.md)

</div>

Paper Assistant aide les relecteurs à repérer, dans des articles et rapports académiques en coréen, les passages à revoir. Son mode de relecture d’origine fonctionne **en local**, sans API d’IA, connexion Internet, télémétrie ni envoi de documents vers un serveur. Ses suggestions sont des heuristiques transparentes fondées sur des règles — **ce ne sont pas des verdicts sur l’exactitude ou la qualité de la recherche**.

La fenêtre optionnelle **AI 논문 작성** se connecte à une installation distincte de [Google Research PaperOrchestra](https://github.com/google-research/paper-orchestra). Elle est opt-in et n’envoie les matériaux de recherche fournis aux API externes de modèle/recherche configurées qu’après une confirmation. Les deux modes sont indépendants.

## Points principaux

| | Fonction | Rôle |
| --- | --- | --- |
| 📝 | Inspection du texte | Phrases longues, fins de phrase familières, langage à la première personne, expressions répétitives |
| 📚 | Contrôles académiques optionnels | Définitions d’abréviations, unités de milliseconde incohérentes, figures/tableaux sans renvoi correspondant dans le corps du texte |
| 📈 | Statistiques | Nombres de caractères, de phrases, de paragraphes et de mots, mots répétés et décomptes de chaînes DOI |
| 🔎 | Navigateur de relecture | Surlignage coloré des points signalés, clic pour s’y rendre, liste des points, analyse en direct |
| 🔐 | Protection de l’original | Lit les documents Word sans les modifier ; empêche d’écraser l’entrée ou des fichiers de sortie existants |
| 📑 | Rapport de relecture | Enregistre un rapport HTML ou Markdown distinct, avec des extraits contextuels |
| 🧩 | VBA Word | Commentaires de relecture optionnels déclenchés par l’utilisateur ; conserve les surlignages existants et les commentaires de l’utilisateur |
| 🎻 | Rédaction IA optionnelle | Plan PaperOrchestra, revue de littérature, rédaction de sections, affinage et génération optionnelle de figures |
| 🌐 | Coréen/anglais | Consignes de rédaction propres à chaque langue ; le coréen utilise XeLaTeX et le paquet `kotex` |
| 🗂️ | Projets de recherche | Notes locales, instantanés et résultats générés séparés pour sEMG et RAM Flow |

## Installation et exécution

**Windows :** Récupérez le `PaperAssistant.exe` empaqueté optionnel depuis [GitHub Releases](https://github.com/homesweetlove/paper-assistant/releases) lorsqu’il est disponible. Il est actuellement **non signé** ; vérifiez donc son origine et la somme de contrôle SHA-256. Un avertissement Windows SmartScreen peut s’afficher. Aucune installation d’Excel ou de Word n’est nécessaire pour l’interface Python.

**Python (Windows/Linux/macOS) :**

```bash
python -m pip install -r requirements.txt
python paper_assistant.pyw
```

Python 3.10+ et Tkinter sont requis. Sur certaines distributions Linux, Tkinter est un paquet système distinct. La prise en charge de Word `.docx` utilise `python-docx`.

### Connexion optionnelle à PaperOrchestra (mode IA)

Cette intégration **n’inclut pas** le cadre de recherche de Google, les modèles d’IA ni TeX. Installez PaperOrchestra séparément en suivant [son README](https://github.com/google-research/paper-orchestra#installation), y compris son environnement Python 3.11 et la configuration de l’API Gemini.

1. Ouvrez `AI 논문 작성` dans la barre d’outils de Paper Assistant. Cette fonction s’exécute dans l’application Tkinter Windows existante ; elle ne lance pas l’interface Streamlit amont orientée Linux.
2. Choisissez un projet (`sEMG` ou `RAM Flow`) et la langue du manuscrit (`한국어` ou `English`).
3. Sélectionnez le dossier PaperOrchestra local (la valeur par défaut est `Documents/ResearchPapers/paper-orchestra`). Utilisez le `.venv` de cette installation pour les dépendances d’IA.
4. Saisissez **Research Idea** et **Experimental Log** dans des onglets distincts. Enregistrez en local si vous le souhaitez ; l’application conserve des sauvegardes des notes modifiées. Pour les figures, placez des fichiers PNG/JPEG/PDF vérifiés sous `PaperAssistant/projects/<project>/figures` dans le répertoire de l’espace de travail.
5. Sélectionnez un modèle et un gabarit. Appuyez sur `AI 논문 작성 시작`, examinez la confirmation de transmission externe/coût, et suivez le journal d’exécution. Les sorties sont enregistrées dans des dossiers `PaperAssistant/runs/<project>/` nouvellement créés et horodatés.

**Manuscrits en coréen :** L’intégration ajoute des consignes de rédaction académique en coréen et demande une compilation compatible Unicode via `xelatex`, `bibtex` et `kotex`. Installez d’abord ces outils via MiKTeX ou TeX Live. Les gabarits CVPR/ICLR fournis sont des *exemples*, et non des gabarits conformes au KCI. Les résultats en coréen sont fournis au mieux et nécessitent encore de vérifier les citations, les affirmations numériques, la mise en page et les consignes de la revue visée. Un échec de compilation est signalé comme une erreur ; l’application n’affirme pas qu’un PDF a réussi tant que le fichier n’existe pas.

**Confidentialité :** La relecture hors ligne n’effectue toujours aucune requête d’API. La rédaction par IA effectue des requêtes vers des tiers via votre environnement PaperOrchestra distinct. Les clés d’API doivent se trouver dans le fichier `.env` local de cette copie de travail, jamais dans un manuscrit ni dans un dépôt validé. L’application elle-même ne stocke pas les clés d’API. Voir [Security](SECURITY.md).

**Licence :** Ce projet est sous licence MIT. Le projet PaperOrchestra, installé séparément, est sous licence Apache-2.0 et n’est pas redistribué ici ; conservez ses mentions d’origine et respectez ses conditions.

### Flux de travail de manuscrit en lecture seule

1. Ouvrez un fichier `.docx`, `.txt` ou `.md` — ou collez le texte directement.
2. Examinez les suggestions de phrase/style/répétition et modifiez le seuil de phrase longue si besoin.
3. Activez les **contrôles académiques expérimentaux** uniquement si vous souhaitez des suggestions de notation supplémentaires.
4. Exportez un **rapport HTML ou Markdown distinct**. Le document d’entrée n’est jamais réécrit automatiquement.
5. Si besoin, créez un **nouveau brouillon DOCX texte seul**. Cette fonction **ne** copie **pas** les figures, styles, notes de bas de page ou objets incorporés du document d’origine, et ne peut pas écraser l’original chargé.

L’analyseur `.docx` inclut les paragraphes et les tableaux dans l’ordre de lecture ; certains éléments tels que les notes de bas de page ou les formes incorporées peuvent ne pas être inclus. Conservez toujours le document d’origine.

## VBA Microsoft Word (optionnel)

- `PaperAssist_ko.bas` — commentaires de relecture en coréen ; enregistré avec l’encodage CP949 compatible avec Windows en coréen.
- `PaperAssist.bas` — commentaires de relecture plus simples en anglais.

Ouvrez Word → `Alt + F11` → **File → Import File** et importez **un seul** module. Exécutez manuellement `전체검사` (coréen) ou `CheckAll` (anglais) ; exécutez `표시지우기` ou `ClearMarks` pour supprimer **uniquement les commentaires propres à Paper Assistant**. Les surlignages existants du document et les commentaires d’autres personnes sont conservés. Il n’y a pas de minuteur automatique d’1 seconde ni de macro `AutoExec`. Les paramètres de sécurité des macros Word restent de la responsabilité de l’utilisateur.

## Compilation et qualité

```bash
python -m unittest discover -s tests -v
python -m py_compile paper_assistant.pyw
```

La CI exécute des tests hors ligne sous Windows et Linux. Le flux de publication Windows empaquette l’interface avec PyInstaller et publie un EXE avec SHA-256 sur une étiquette `v*`. Voir les [instructions de publication](docs/RELEASE.md).

## Limites

- La segmentation et les règles de rédaction du coréen sont approximatives. Certaines suggestions seront des faux positifs.
- La détection de chaînes DOI **n’est pas** une vérification de DOI ; il n’y a pas de consultation externe des citations.
- Les contrôles académiques ne peuvent pas évaluer la nouveauté, la validité statistique, l’exactitude factuelle, le plagiat, ni si un article est publiable.
- Les fichiers de rapport peuvent contenir des extraits du manuscrit. Traitez-les comme du matériel de recherche privé.
- Le comportement VBA dispose de contrôles de sécurité au niveau du code source, mais doit être validé dans la version de Microsoft Word installée par l’utilisateur.
- La rédaction par IA nécessite un environnement amont correctement installé, un accès réseau/API et (pour la sortie PDF) TeX. L’accès au modèle peut être payant. Le texte généré par IA ne valide ni les résultats expérimentaux ni l’admissibilité à la publication.

Le code source est publié sous la [MIT License](LICENSE). Voir [Security](SECURITY.md) et [Changelog](CHANGELOG.md).
