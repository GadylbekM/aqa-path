# Day 6 — Locust + CI

**Date:** _заполни_

## Tasks

### Locust
- [ ] Создать репо `load-tests-locust`
- [ ] `pip install locust`, прочитать [Quickstart](https://docs.locust.io/en/stable/quickstart.html)
- [ ] Один `locustfile.py` против Restful Booker:
  - 2 задачи: GET `/booking` (list), GET `/booking/{id}` (read)
  - 10 пользователей, spawn rate 1/s
  - 1 минута прогона
  - **Только read-операции** — shared infra
- [ ] Запустить: `locust -f locustfile.py --host https://restful-booker.herokuapp.com -u 10 -r 1 -t 1m --headless`
- [ ] Скриншот результата → `screenshots/` в репо
- [ ] README с командой запуска и summary результатов

### CI для api-tests-sandbox
- [ ] В `api-tests-sandbox` создать `.github/workflows/tests.yml`:
  ```yaml
  name: tests
  on: [push, pull_request]
  jobs:
    test:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-python@v5
          with:
            python-version: '3.12'
        - run: pip install -r requirements.txt
        - run: pytest -v
  ```
  Шаблон: [building-and-testing-python](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-python)
- [ ] Push → дождаться зелёного run
- [ ] Добавить badge в README:
  ```
  ![tests](https://github.com/USER/api-tests-sandbox/actions/workflows/tests.yml/badge.svg)
  ```

## Definition of done

- `load-tests-locust` со скриншотом результата
- Зелёный CI в `api-tests-sandbox`
- Badge в README

## Log

### Что сделал

### Что понял

### Где застрял

### На завтра
Day 7 — полировка.
