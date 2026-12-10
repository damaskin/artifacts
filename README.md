# Artifacts

Статические HTML-артефакты, превью и визуальные ревью для шаринга по прямой ссылке.

## Как добавлять новые артефакты

1. Создайте папку `<slug>/` (например, `my-review-2026-12-15/`).
2. Положите внутрь `index.html` (с `<meta name="robots" content="noindex, nofollow">`) и локальные ассеты.
3. Закоммитьте и запушьте в `main`.
4. После сборки GitHub Pages артефакт будет доступен по адресу:
   `https://damaskin.github.io/artifacts/<slug>/`
