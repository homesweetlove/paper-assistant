<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<div align="center">

# Paper Assistant

**Revisión offline de manuscritos en coreano + redacción opcional de artículos de investigación con IA**

[![Python CI](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/homesweetlove/paper-assistant/actions/workflows/ci.yml)
[![Windows EXE](https://img.shields.io/badge/Windows-EXE-236d9d?logo=windows)](https://github.com/homesweetlove/paper-assistant/releases)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3572A5?logo=python&logoColor=white)](pyproject.toml)
[![MIT License](https://img.shields.io/badge/License-MIT-197B64)](LICENSE)

[**한국어 설명**](README.ko.md) · [**Releases**](https://github.com/homesweetlove/paper-assistant/releases) · [**Change log**](CHANGELOG.md)

</div>

Paper Assistant ayuda a los revisores a identificar pasajes que conviene volver a examinar en artículos e informes académicos en coreano. Su modo de revisión original funciona **en local**, sin API de IA, conexión a internet, telemetría ni carga de documentos en un servidor. Sus sugerencias son heurísticas transparentes basadas en reglas: **no son veredictos sobre la corrección ni sobre la calidad de la investigación**.

La ventana opcional **AI 논문 작성** se conecta a una instalación aparte de [Google Research PaperOrchestra](https://github.com/google-research/paper-orchestra). Es optativa y envía los materiales de investigación proporcionados a las API externas de modelo/búsqueda configuradas solo después de una confirmación. Los dos modos son independientes.

## Aspectos destacados

| | Función | Qué hace |
| --- | --- | --- |
| 📝 | Inspección de texto | Oraciones largas, cierres conversacionales, lenguaje en primera persona, expresiones repetitivas |
| 📚 | Comprobaciones académicas opcionales | Definiciones de abreviaturas, unidades de milisegundo inconsistentes, figuras/tablas sin una referencia correspondiente en el cuerpo |
| 📈 | Estadísticas | Recuentos de caracteres, oraciones, párrafos y palabras, palabras repetidas y recuentos de cadenas DOI |
| 🔎 | Navegador de revisión | Resaltado en color de incidencias, clic para saltar, lista de incidencias, análisis en vivo |
| 🔐 | Protección del original | Lee documentos de Word sin modificarlos; bloquea la sobrescritura de la entrada o de archivos de salida existentes |
| 📑 | Informe de revisión | Guarda un informe HTML o Markdown aparte, con fragmentos contextuales |
| 🧩 | VBA de Word | Comentarios de revisión opcionales activados por el usuario; conserva los resaltados existentes y los comentarios del usuario |
| 🎻 | Redacción opcional con IA | Esquema de PaperOrchestra, revisión bibliográfica, redacción de secciones, refinamiento y generación opcional de figuras |
| 🌐 | Coreano/inglés | Instrucciones de redacción específicas del idioma; el coreano usa XeLaTeX y el paquete `kotex` |
| 🗂️ | Proyectos de investigación | Notas locales, instantáneas y resultados generados separados para sEMG y RAM Flow |

## Instalación y ejecución

**Windows:** Obtenga el `PaperAssistant.exe` empaquetado opcional en [GitHub Releases](https://github.com/homesweetlove/paper-assistant/releases) cuando esté disponible. Actualmente **no está firmado**, así que revise su origen y la suma de comprobación SHA-256. Puede aparecer una advertencia de Windows SmartScreen. No se necesita instalar Excel ni Word para la GUI de Python.

**Python (Windows/Linux/macOS):**

```bash
python -m pip install -r requirements.txt
python paper_assistant.pyw
```

Se requieren Python 3.10+ y Tkinter. En algunas distribuciones de Linux, Tkinter es un paquete del sistema aparte. El soporte de Word `.docx` usa `python-docx`.

### Conexión opcional con PaperOrchestra (modo IA)

Esta integración **no incluye** el marco de investigación de Google, los modelos de IA ni TeX. Instale PaperOrchestra por separado siguiendo [su README](https://github.com/google-research/paper-orchestra#installation), incluido su entorno Python 3.11 y la configuración de la API de Gemini.

1. Abra `AI 논문 작성` en la barra de herramientas de Paper Assistant. Esta función opera en la aplicación Tkinter de Windows existente; no inicia el frontend Streamlit orientado a Linux del proyecto original.
2. Elija un proyecto (`sEMG` o `RAM Flow`) y el idioma del manuscrito (`한국어` o `English`).
3. Seleccione la carpeta local de PaperOrchestra (el valor predeterminado es `Documents/ResearchPapers/paper-orchestra`). Use el `.venv` de esa instalación para las dependencias de IA.
4. Introduzca **Research Idea** y **Experimental Log** en pestañas distintas. Guarde en local si lo desea; la aplicación conserva copias de seguridad de las notas modificadas. Para las figuras, coloque archivos PNG/JPEG/PDF verificados en `PaperAssistant/projects/<project>/figures` dentro del directorio del espacio de trabajo.
5. Seleccione un modelo y una plantilla. Pulse `AI 논문 작성 시작`, revise la confirmación de transmisión externa/coste y supervise el registro de ejecución. Los resultados se guardan en carpetas `PaperAssistant/runs/<project>/` nuevas y con marca de tiempo.

**Manuscritos en coreano:** La integración añade instrucciones de redacción académica en coreano y solicita una compilación compatible con Unicode mediante `xelatex`, `bibtex` y `kotex`. Instale primero estas herramientas con MiKTeX o TeX Live. Las plantillas CVPR/ICLR incluidas son *ejemplos*, no plantillas conformes con KCI. Los resultados en coreano se ofrecen en la medida de lo posible y siguen requiriendo verificar citas, afirmaciones numéricas, maquetación y las normas de la revista de destino. Un fallo de compilación se muestra como error; la aplicación no afirma que un PDF se haya generado correctamente a menos que el archivo exista.

**Privacidad:** La revisión offline sigue sin hacer solicitudes a API. La redacción con IA realiza solicitudes a terceros a través de su entorno PaperOrchestra independiente. Las claves de API deben estar en el `.env` local de esa copia de trabajo, nunca en un manuscrito ni en un repositorio confirmado. La aplicación en sí no almacena claves de API. Consulte [Security](SECURITY.md).

**Licencia:** Este proyecto tiene licencia MIT. El proyecto PaperOrchestra, instalado por separado, tiene licencia Apache-2.0 y no se redistribuye aquí; conserve sus avisos originales y cumpla sus términos.

### Flujo de trabajo de manuscrito de solo lectura

1. Abra un archivo `.docx`, `.txt` o `.md`, o pegue el texto directamente.
2. Revise las sugerencias de oración/estilo/repetición y cambie el umbral de oración larga según sea necesario.
3. Active las **comprobaciones académicas experimentales** solo si desea sugerencias adicionales de notación.
4. Exporte un **informe HTML o Markdown aparte**. El documento de entrada nunca se reescribe de forma automática.
5. Si hace falta, cree un **nuevo borrador DOCX solo de texto**. Esto **no** copia las figuras, estilos, notas al pie ni objetos incrustados del documento original, y no puede sobrescribir el original cargado.

El analizador de `.docx` incluye párrafos y tablas en orden de lectura; algunos elementos, como notas al pie o formas incrustadas, pueden no incluirse. Conserve siempre el documento original.

## VBA de Microsoft Word (opcional)

- `PaperAssist_ko.bas` — comentarios de revisión en coreano; guardado con codificación CP949 compatible con Windows en coreano.
- `PaperAssist.bas` — comentarios de revisión más simples en inglés.

Abra Word → `Alt + F11` → **File → Import File** e importe **solo un** módulo. Ejecute manualmente `전체검사` (coreano) o `CheckAll` (inglés); ejecute `표시지우기` o `ClearMarks` para eliminar **solo los comentarios propios de Paper Assistant**. Se conservan los resaltados existentes del documento y los comentarios de otras personas. No hay un temporizador automático de 1 segundo ni una macro `AutoExec`. La configuración de seguridad de macros de Word sigue siendo responsabilidad del usuario.

## Compilación y calidad

```bash
python -m unittest discover -s tests -v
python -m py_compile paper_assistant.pyw
```

CI ejecuta pruebas offline en Windows y Linux. El flujo de publicación de Windows empaqueta la GUI con PyInstaller y publica un EXE con SHA-256 en una etiqueta `v*`. Consulte las [instrucciones de publicación](docs/RELEASE.md).

## Limitaciones

- La segmentación y las reglas de redacción del coreano son aproximadas. Algunas sugerencias serán falsos positivos.
- La detección de cadenas DOI **no** es verificación de DOI; no hay consulta externa de citas.
- Las comprobaciones académicas no pueden evaluar la novedad, la validez estadística, la exactitud factual, el plagio ni si un artículo es publicable.
- Los archivos de informe pueden incluir extractos del manuscrito. Trátelos como material de investigación privado.
- El comportamiento de VBA tiene comprobaciones de seguridad a nivel de código fuente, pero debe validarse en la versión de Microsoft Word instalada por el usuario.
- La redacción con IA requiere un entorno original instalado correctamente, acceso de red/API y (para la salida en PDF) TeX. El acceso al modelo puede tener coste. El texto generado por IA no valida los resultados experimentales ni la elegibilidad para publicación.

El código fuente se publica bajo la [MIT License](LICENSE). Consulte [Security](SECURITY.md) y [Changelog](CHANGELOG.md).
