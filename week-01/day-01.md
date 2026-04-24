# Day 1 — Setup + Python basics

**Date:** _заполни_

## Tasks

- [ ] `git config --global user.name` и `user.email` совпадают с email на GitHub (иначе коммиты не попадут в contribution graph)
- [ ] Включить 2FA на GitHub
- [ ] Сгенерировать SSH-ключ: `ssh-keygen -t ed25519 -C "email"`, добавить публичный в GitHub → Settings → SSH keys
- [ ] Установить Python 3.12+, проверить `python --version`
- [ ] В корне `aqa-path` создать venv: `python -m venv .venv` → `.venv\Scripts\activate` (Windows)
- [ ] Создать репо `aqa-path` на GitHub (public), запушить этот скелет
- [ ] Обновить `LICENSE` — вписать своё имя вместо `<YOUR NAME>`
- [ ] Real Python — [Python First Steps](https://realpython.com/python-first-steps/) — переменные, типы, list/dict/set/tuple, if/for/while, функции
- [ ] Мини-задачки в `exercises/python/day-01/` (5–7 штук, выбери из):
  - FizzBuzz
  - reverse string без slice
  - count vowels
  - sum of digits
  - first N Fibonacci
  - is palindrome
  - word frequency в тексте

## Definition of done

- `git log --oneline` в `aqa-path` показывает хотя бы 1 коммит
- Репо видно на GitHub, первый коммит в contribution graph
- `python --version` ≥ 3.12
- 5+ файлов в `exercises/python/day-01/`, каждая задача решена и запускается

## Log

_заполни в конце дня_

### Что сделал

### Что понял

### Где застрял

### На завтра
Day 2 — pytest first tests.
