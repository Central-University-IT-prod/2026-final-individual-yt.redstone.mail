# αlphaβet

Корпоративная платформа для A/B тестирования.

![](https://example.com/2026-final-users/backend/yt.redstone.mail/badges/main/pipeline.svg)
![](https://example.com/2026-final-users/backend/yt.redstone.mail/badges/main/coverage.svg)

## Документация

Документация к проекту развёрнута помощью mkdocs и GitLab Pages и доступна
по [этой ссылке](https://example.com/).

В случае проблем с просмотром, исходники документации в формате Markdown находятся
в [/docs/docs](docs/docs).

## Требуемые артефакты проверки:

- Runbook запуска и проверки: "Приступая к проверке / Запуск проекта":
    - [На развёрнутой документации](https://example.com/getting_started/01-start/)
    - .md файл `docs/docs/getting_started/01-start.md`
- Тестовые сценарии и данные:
    - [На развёрнутой документации](https://example.com/getting_started/01-start/)
    - .md файл `docs/docs/getting_started/01-start.md`
- Архитектурный пакет диаграмм:
    - [На развёрнутой документации](https://example.com/diagram/c4/)
    - .md файл `docs/docs/diagram/c4.md`
- Отчёт по тестированию:
    - Файлы с тестами: `sys-tests/tests`, `alphabet-backend/tests`
    - Инструкция по запуску: 
        - [На развёрнутой документации](https://example.com/automation)
        - .md файл `docs/docs/automation.md`
    - Отчёт по покрытию в GitLab CI: [![](https://example.com/2026-final-users/backend/yt.redstone.mail/badges/main/coverage.svg)](https://example.com/2026-final-users/backend/yt.redstone.mail/-/jobs)
- Набор подтверждений наблюдаемости и эксплуатационной готовности:
    - Lint/format:
        - [На развёрнутой документации](https://example.com/automation)
        - .md файл `docs/docs/automation.md`
    - Примеры метрик и структурированных логов
        - [На развёрнутой документации](https://example.com/ops-examples)
        - .md файл `docs/docs/ops-examples.md`
- Матрица соответствия:
    - [На развёрнутой документации](https://example.com/compliance-matrix/)
    - .md файл `docs/docs/compliance-matrix.md`
