# Day 4 — Playwright + OSS scouting

**Date:** _заполни_

## Tasks

- [ ] Создать репо `ui-tests-playwright` (public)
- [ ] `pip install playwright pytest-playwright && playwright install`
- [ ] Пройти [Playwright for Python — Getting Started](https://playwright.dev/python/docs/intro) (первые 3 страницы)
- [ ] 5–7 E2E-тестов для [SauceDemo](https://www.saucedemo.com/):
  - login с корректным пользователем
  - login с заблокированным (`locked_out_user`) — assert на error message
  - добавление товара в корзину → проверка badge
  - удаление из корзины → проверка пустой корзины
  - checkout happy path → thank-you page
  - sort products (опционально)
- [ ] Запустить в headed-режиме хотя бы раз, посмотреть глазами
- [ ] `pytest --headed` → все зелёные
- [ ] **Scout OSS** — найти **3 issue** c меткой `good first issue` / `docs` / `help wanted`:
  - в [pytest-html](https://github.com/pytest-dev/pytest-html/issues)
  - в [SeleniumBase](https://github.com/seleniumbase/SeleniumBase/issues)
  - в [playwright-python](https://github.com/microsoft/playwright-python/issues) или [locust](https://github.com/locustio/locust/issues)
- [ ] Записать shortlist в [../resources/oss-targets.md](../resources/oss-targets.md) с комментом «why me» для каждой

## Definition of done

- `ui-tests-playwright` с ≥5 зелёными тестами
- Shortlist из 3 реальных issue (с меткой и активным maintainer < 30 дней)

## Log

### Что сделал

### Что понял

### Где застрял

### На завтра
Day 5 — реальный PR #2.
