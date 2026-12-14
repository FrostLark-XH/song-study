# Song Study

[简体中文](README.md) · [Contributing](CONTRIBUTING.md) · [MIT License](LICENSE)

**Turn songs into language-learning materials through a reproducible, source-aware workflow.**

Song Study is an independent project maintained by [FrostLark-XH](https://github.com/FrostLark-XH). It brings together an AI-assisted research workflow and Python document generators for learners, educators and developers who want to study a language through music.

## What it does

- Creates Markdown study notes, Word handouts and editable PowerPoint presentations from one structured `data.json` file.
- Stores song-version information, source references, pronunciation, translations, vocabulary, grammar and verification records.
- Preserves stable lyric-line identifiers so corrections and layout changes can be tracked across outputs.
- Supports Japanese and English learning-data workflows, with additional German, French, Russian and Spanish processing in the current implementation. The advanced v3/v4 slide design workflow is Japanese-focused; other language/rendering combinations are not claimed to be fully tested.
- Provides validation and regression tests for data integrity, multilingual processing, editorial layout and scene design.

## How it works

```text
Song research and version identification (AI-assisted / human review)
    -> structured data.json with sources and verification status
    -> Python document generators
    -> Markdown / DOCX / optional PPTX
    -> validation and visual review
```

The research workflow is described in [SKILL.md](SKILL.md). The generators consume structured data; they do not independently retrieve lyrics, establish copyright permissions, or prove that a translation is correct. An AI-enabled environment is needed for the assisted research workflow, but you can run the document generators directly with existing input data.

## Quick start

Requirements: Python 3.10 or later; Python 3.11 or later for the optional Feishu integration. Use a virtual environment when possible.

```bash
git clone https://github.com/FrostLark-XH/song-study.git
cd song-study
python -m venv .venv
# macOS/Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python build_pptx.py examples/scene-return/data.json scene-example.pptx
```

To generate all three formats for your own structured song data and validate the results:

```bash
python build_all.py "path/to/song/data.json"
python scripts/validate.py "path/to/song/data.json" "path/to/song"
```

The complete generation command writes files to the song folder. The agent workflow defaults to Markdown and DOCX unless a slide deck is explicitly requested; the command above deliberately generates all formats.

For slide previews, install PowerPoint on Windows or LibreOffice separately. Japanese slides benefit from Noto Serif CJK JP and Noto Sans CJK JP/SC. Fonts are not embedded by default; rendering can vary by system.

## Runnable examples

These fixtures are identified in the repository as original illustrative songs, without recordings. They demonstrate the input contract, not verified teaching content for commercial music.

| Example | Purpose |
| --- | --- |
| [quiet-window](examples/quiet-window/data.json) | A quiet, minimal song example |
| [city-call](examples/city-call/data.json) | A contrasting, energetic example |
| [scene-return](examples/scene-return/data.json) | The v4 scene-based slide workflow |

## Development and verification

```bash
python -m unittest discover -s scripts -p 'test_*.py'
python scripts/test_line_ids.py
python scripts/test_editorial.py
python scripts/test_visual_plan.py
```

See the [data contract](references/data-contract.md), [source verification guide](references/sources-and-verification.md), [slide design reference](PPTX-DESIGN.md) and [scene contract](references/scene-contract.md). Passing structural checks is distinct from confirming source accuracy, language quality and visual quality. No independent test run is claimed by this README.

## Project direction

Priorities for future contributions include clearer multilingual support boundaries, reproducible sample outputs, automated build and regression checks, and documentation that makes the tool easier for other learners and educators to adopt.

Bug reports, documentation improvements and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and content rights

The project's original software and documentation are provided under the [MIT License](LICENSE). Third-party dependencies, fonts, lyrics, translations, recordings and user-provided content remain subject to their respective rights and terms. Access to a source does not grant redistribution rights. Use original, public-domain or appropriately licensed material for public examples and contributions.
