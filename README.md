# deepseek-browser-incident

Документация проекта **gemma + DeepSeek consult** (декомпиляция Yandex Browser)
и разбор инцидента: блокировка аккаунта DeepSeek на 10 дней.

## Что строилось

1. **Фреймворк браузерной консультации DeepSeek** (по образцу `/work/chatgpt_integration`)
   — Chromium + CDP, без зашитых координат, consult перед кодом.
2. **Hard-mode для gemma/codex** — код только после consult DeepSeek.
3. **Очередь волн mimo-агента** — реверс PAC Yandex Browser (волны 2–8).
4. **Тестовая волна 9** — gemma должна сделать декомпиляцию + код с доказательствами.

## Структура

| Файл | Содержание |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Как устроена связка gemma ↔ DeepSeek ↔ VM121 |
| [WAVES.md](WAVES.md) | Итоги волн 2–8 (реверс PAC) |
| [INCIDENT.md](INCIDENT.md) | **Разбор блокировки аккаунта DeepSeek** |
| [LESSONS.md](LESSONS.md) | Что нельзя делать с browser-сессиями |
| [SAFE-OPERATING.md](SAFE-OPERATING.md) | **Режим работы после бана** |
| [ERROR-ANALYSIS.md](ERROR-ANALYSIS.md) | **Разбор ошибок + варианты решений** |

## Короткий итог PAC-реверса

- Встроенный PAC (`const countriesP`) — **не подтверждён** во всех проверенных кодировках
- Телеметрия из старого отчёта — **RETRACTED** (Skia false positives)
- Код чтения/нормализации `pac_url` / `pac_mandatory` — **подтверждён**

## Статус

Аккаунт DeepSeek заблокирован до ~2026-12-13. Автоматизация остановлена.
