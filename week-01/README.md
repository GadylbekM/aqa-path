# Week 1 — Foundations + first OSS PR

Цель недели: заложить фундамент и отправить **1–2 PR в opensource**. Бюджет — 5+ ч/день.

## Неделя в одном взгляде

| День | Тема | Артефакт к вечеру |
|------|------|-------------------|
| 1 | Setup + Python basics | репо на GitHub, `.venv`, 5-7 мини-задач |
| 2 | pytest first tests | `api-tests-sandbox` с 5+ зелёными тестами |
| 3 | requests + первый PR | 10 API-тестов для Restful Booker, PR #1 в `first-contributions` |
| 4 | Playwright + OSS scouting | `ui-tests-playwright` + shortlist из 3 issue |
| 5 | Реальный PR #2 | открытый PR в реальный QA-репо |
| 6 | Locust + CI | `load-tests-locust`, GitHub Actions в `api-tests-sandbox` |
| 7 | Полировка | README во всех репо, profile README, `summary.md` |

## Критерии выполнения

- [ ] 4 публичных репо: `aqa-path` + 3 pet-проекта
- [ ] 7 day-файлов, каждый = отдельный коммит
- [ ] ≥1 открытый PR в сторонний репозиторий
- [ ] GitHub Actions зелёный в `api-tests-sandbox`
- [ ] 20+ pytest-тестов суммарно
- [ ] Коммиты минимум в 5 из 7 дней

## Pet-проекты

- [api-tests-sandbox](../contributions/log.md) — API-тесты на pytest + requests против [Restful Booker](https://restful-booker.herokuapp.com/).
- `ui-tests-playwright` — E2E против [SauceDemo](https://www.saucedemo.com/).
- `load-tests-locust` — read-only нагрузочные сценарии (аккуратно, shared infra).

## OSS-цели

Ранжированный список — см. [resources/oss-targets.md](../resources/oss-targets.md).

## Fallback plan (если отстаёшь)

- Не идёт Python → резать Playwright/Locust, держать только pytest + requests. Один хороший проект > три недоделанных.
- Не найти issue → перейти к чистому doc-PR (опечатки в README `pytest-html`).
- CI не запускается → не жечь день, перенести на неделю 2.
- Мало времени → выкинуть блок Locust (день 6 пополам — только CI).

## Daily logs

- [day-01.md](./day-01.md) — Setup + Python basics
- [day-02.md](./day-02.md) — pytest first tests
- [day-03.md](./day-03.md) — requests + первый PR
- [day-04.md](./day-04.md) — Playwright + OSS scouting
- [day-05.md](./day-05.md) — реальный PR #2
- [day-06.md](./day-06.md) — Locust + CI
- [day-07.md](./day-07.md) — полировка
- [summary.md](./summary.md) — итоги недели
