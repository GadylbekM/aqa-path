# OSS Targets

Ранжированный список репозиториев для вклада. Tier = насколько реалистично новичку получить merged PR.

## Tier 1 — максимально реально на 1-й неделе

### first-contributions/first-contributions
- **URL:** https://github.com/firstcontributions/first-contributions
- **Стек:** любой
- **Что делать:** добавить своё имя в `Contributors.md` через PR
- **Зачем:** тренировка flow fork → branch → PR → merge
- **Целевой день:** 3

### pytest-dev — плагины (документация)
- https://github.com/pytest-dev/pytest-html
- https://github.com/pytest-dev/pytest-cov
- https://github.com/pytest-dev/pytest-mock
- https://github.com/allure-framework/allure-python

**Типы PR:**
- опечатки в README / docs
- сломанные ссылки
- недостающие примеры
- уточнение описания опции

**Поиск:** в Issues — фильтр `label:"good first issue"` + `label:"docs"` + `label:"help wanted"`.

## Tier 2 — реально к концу недели при удаче

### SeleniumBase/SeleniumBase
- **URL:** https://github.com/seleniumbase/SeleniumBase
- **Почему:** maintainer очень активный, быстро ревьюит, охотно мержит улучшения примеров и документации.

### microsoft/playwright-python
- **URL:** https://github.com/microsoft/playwright-python
- **Почему:** есть issues с меткой `good first issue`. Бар выше Tier 1, но не заоблачный.

### locustio/locust
- **URL:** https://github.com/locustio/locust
- **Почему:** документация, примеры, мелкие тесты — принимают.

## Tier 3 — цель на 2–4 неделю (НЕ атаковать на неделе 1)

### pytest-dev/pytest
- https://github.com/pytest-dev/pytest — core, высокий бар, много maintainer'ов, каждый PR тщательно ревьюится.

### HypothesisWorks/hypothesis
- https://github.com/HypothesisWorks/hypothesis — тема сложная (property-based testing), требует понимания что такое генераторы и стратегии.

## Тактика поиска issue

1. Старт: [For Good First Issue](https://forgoodfirstissue.github.com/) и [Awesome for Beginners](https://github.com/MunGell/awesome-for-beginners).
2. GitHub search:
   - `language:Python label:"good first issue" is:issue is:open pytest`
   - замени `pytest` на `playwright`, `locust`, `selenium`, `allure`
3. Сортировать «Recently updated» — maintainer активен (последний коммит < 30 дней).
4. Перед PR:
   - прочитать `CONTRIBUTING.md`
   - прокомментировать в issue «I'd like to work on this» — избежать дубликата
   - запустить тесты репозитория локально до изменений

## Shortlist на день 5 (заполняется на дне 4)

| # | Repo | Issue | Тип | Why me |
|---|------|-------|----|--------|
| 1 | _TBD_ | _TBD_ | docs / code / test | _почему эта задача мне по силам_ |
| 2 | _TBD_ | _TBD_ | | |
| 3 | _TBD_ | _TBD_ | | |
