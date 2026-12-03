# Архитектура: gemma ↔ DeepSeek consult ↔ VM121

## Общая схема

```
Контрольный хост (WSL)
├── /work/deepseek_browser/          # consult CLI, hard-mode, watcher
│   ├── consult.sh                   # вопрос → DeepSeek → ответ
│   ├── deepseek-hard.sh --gemma     # consult перед кодом, потом gemma
│   ├── gemma-hard                   # короткое имя hard-mode
│   ├── vm121-exec.sh                # SSH jump → srv1 → VM121
│   └── backup-session.sh            # live-backup chrome-профиля
│
└── VM121 (192.168.87.33)
    ├── /home/ubuntu/deepseek-browser/
    │   ├── chrome-profile/          # сессия DeepSeek (cookies+localStorage+IDB)
    │   ├── venv/bin/python          # websocket-client
    │   ├── deepseek_cdp.py          # CDP: ввод/отправка/чтение ответа
    │   ├── session_guard.py         # READY / NOT_LOGGED_IN
    │   └── consult.py               # CLI консультации
    │
    ├── Chromium + CDP 127.0.0.1:9223 (display :98)
    ├── x11vnc :5902                 # VNC для ручного логина
    └── /work/revers_yandexbrowese/  # реверс Yandex Browser
```

## Hard-mode контракт

Перед ЛЮБОЙ правкой кода агент обязан:

```bash
/work/deepseek_browser/consult.sh --status          # READY?
/work/deepseek_browser/consult.sh "Plan: <что делаем>. Risks?"
```

Ответ сохраняется в `state/question-*.md` / `answer-*.md` (SHA-256 в отчётах).
Без READY — hard-mode не пускает gemma в код.

## Транспорт

| Канал | Путь |
|---|---|
| SSH к VM121 | jump (217.144.184.51) → srv1 (134.0.107.8:234) → VM121 (192.168.87.33) |
| VNC | local:5902 → srv1:15902 → VM121:5902 (x11vnc) |
| DeepSeek UI | chat.deepseek.com, CDP 9223, координаты через DOM |

## Ключевые файлы CDP

- `deepseek_cdp.py` — мультиселекторы композера/send, `Input.insertText`
  (React требует его, иначе кнопка Send остаётся `ds-button--disabled`)
- `session_guard.py` — детект login page vs composer
- Ввод через CDP `Input.insertText`, не xclip/координаты
