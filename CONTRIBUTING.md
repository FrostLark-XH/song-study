# Contributing to Song Study

[中文项目说明](README.md) · [English README](README.en.md)

Thank you for helping improve Song Study. Small, reproducible changes are especially welcome: bug fixes, language support, documentation, validation and accessible presentation layouts.

## Before opening a pull request

1. For substantial changes, open an issue first to discuss the intended behaviour.
2. Fork the repository and create a focused branch.
3. Install dependencies with `python -m pip install -r requirements.txt`.
4. Make the smallest change that addresses the problem, with a regression test when practical.
5. Run relevant checks, report what actually ran, and describe any skipped checks or environment limitations.

```bash
python -m unittest discover -s scripts -p 'test_*.py'
python scripts/test_line_ids.py
python scripts/test_editorial.py
python scripts/test_visual_plan.py
```

For slide changes, generate and inspect an original example, and report the rendering environment and fonts. Do not treat a successful build as proof of linguistic accuracy or visual quality.

## Data and output rules

- Keep `data.json` as the shared source of truth; avoid editing generated outputs independently.
- Preserve existing lyric-line IDs through corrections and reordering.
- Keep source attribution, verification state and actual evidence separate.
- Update the relevant data or design contract when changing a field.
- Use original, public-domain or licensed text and assets in public fixtures. Do not include copyrighted full lyrics, private study materials, credentials, tokens or personal data without appropriate authorization.
- Keep optional integrations optional and avoid regressions in existing languages.

## Reporting an issue

Include the command, Python version, operating system, expected and actual behaviour, relevant error text, and a minimal non-sensitive reproduction. For rendering issues, also specify the rendering application and installed fonts.

Contributions are expected to be compatible with the project's [MIT License](LICENSE); only submit material you have the right to contribute. Dependencies and third-party assets retain their own terms.

---

## 中文简要说明

欢迎提交 Bug 修复、语言支持、排版优化、文档及测试改进。较大的改动建议先发 Issue；提交 PR 时说明修改目的、实际运行的测试和未验证事项。保持数据契约、行 ID 与核验记录的一致性。公开示例仅使用原创、公版或获得授权的内容，不提交密钥或个人资料。
