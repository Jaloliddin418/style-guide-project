# style-guide-project

Стайлгайд документации проекта «Умный попутчик» по методологии Docs as Code.

- Исходники руководства - в папке `docs/` (Markdown).
- Сайт собирается MkDocs Material и публикуется на GitHub Pages.
- Каждый Pull Request проверяется линтером `markdownlint` и сборкой `mkdocs build --strict`.

## Локальная сборка

```bash
pip install -r requirements.txt
mkdocs serve
```

Сайт откроется на `http://127.0.0.1:8000`.

## Проверка линтером

```bash
npm install -g markdownlint-cli2
markdownlint-cli2 "**/*.md"
```
