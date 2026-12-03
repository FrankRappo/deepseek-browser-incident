# SAFE OPERATING MODE (после снятия бана DeepSeek)

Действует с момента снятия блокировки (~2026-12-13) и не отменяется
молча. Любое отступление — только с явного подтверждения владельца.

## Жёсткие запреты

1. Никаких CDP-записей в Cookies / localStorage / IndexedDB.
2. Никаких `pkill` / рестартов Chromium ради бэкапа или отладки.
3. Никаких restore сессии из tar «чтобы поднять login».
4. Никаких проб auth-API со старыми Bearer/cookie.
5. Никаких session_guard / consult пачками (machine-трафик).
6. Никаких хуков `Storage.setItem` / `addScriptToEvaluateOnNewDocument`
   для подмены auth-состояния.

## Разрешено

1. Ручной логин владельца через VNC / браузер.
2. Live-backup профиля: tar работающего Chrome + CDP-дамп `userToken`
   в JSON. Только после успешного `READY`.
3. Один consult на задачу + один follow-up на крупную правку.
4. Текстовый Q&A через `consult.sh` (не auth-манипуляции).
5. При `NOT_LOGGED_IN` — остановиться и написать владельцу.

## Порядок запуска после бана

1. Владелец: VNC → вход в DeepSeek.
2. Агент: `backup-session.sh` (live, без pkill) — один раз.
3. Агент: `consult.sh --status` → READY.
4. Hard-mode задача (gemma-декомпиляция): один consult, дальше код.
5. Никакой автоматизации auth-слоя.

## Критерий «не банить снова»

- Все auth-изменения делает только человек через UI.
- Все backup — read-only snapshot.
- Все consult — редкие, осмысленные, как у живого пользователя.
- Сбой сессии = пауза, а не эскалация автоматики.

Уроки инцидента: см. [INCIDENT.md](INCIDENT.md), [LESSONS.md](LESSONS.md).
