# Day 3 — requests + первый PR

**Date:** _заполни_

## Tasks

- [ ] `pip install requests`, прочитать [requests quickstart](https://requests.readthedocs.io/en/latest/user/quickstart/)
- [ ] Изучить Restful Booker: [API docs](https://restful-booker.herokuapp.com/apidoc/index.html)
  - POST `/auth` — токен
  - POST `/booking` — создать
  - GET `/booking/{id}` — прочитать
  - PUT `/booking/{id}` — обновить
  - DELETE `/booking/{id}` — удалить
- [ ] В `api-tests-sandbox/tests/test_restful_booker.py` — **10 тестов**:
  - авторизация (2): валидный + невалидный креды
  - создание (2): happy path + невалидные даты
  - чтение (2): существующий + 404
  - обновление (2): PUT full + 403 без токена
  - удаление (2): success + повторный delete 404/405
- [ ] Fixture для `base_url` и `auth_token` в `conftest.py` (scope="session")
- [ ] Все 10 тестов зелёные
- [ ] **PR #1** — `firstcontributions/first-contributions`:
  - Fork → clone → create branch `add-your-name` → добавить строку в `Contributors.md` → push → PR
  - Записать в [../contributions/log.md](../contributions/log.md)

## Definition of done

- 10 зелёных тестов Restful Booker
- PR #1 открыт (или уже merged — в этот репо мержат быстро)
- Ссылка на PR в `contributions/log.md`

## Log

### Что сделал

### Что понял

### Где застрял

### На завтра
Day 4 — Playwright + OSS scouting.
