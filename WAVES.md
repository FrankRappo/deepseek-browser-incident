# Итоги волн 2–8 — реверс Yandex Browser PAC

Проект на VM121: `/work/revers_yandexbrowese`  
Исходный claim (старый `FINAL-REPORT.md`): в бинаре встроен PAC с `const countriesP`,
принудительная маршрутизация, подтверждённая телеметрия.

## Вердикты

| Wave | Что проверяли | Вердикт |
|---|---|---|
| 2 | gzip/zlib/deflate/UTF-16 payload после data-URI | **inconclusive** — валидного PAC нет |
| 3 | wide-кодировки UTF-16LE/BE, все input roots | claim **unsupported** |
| 4 | `.pak` / JSON / prefs / locales | embed-PAC **rejected**; `variations_compressed_seed` распакован, PAC-семантики нет |
| 5 | xref `pac_url` / `pac_mandatory` (objdump + ELF scanner) | код чтения/нормализации **подтверждён** |
| 6 | телеметрия `/v1beta:sendTelemetry` | **RETRACTED** — прежний вывод из строк Skia-шейдера |

## Что подтверждено кодом

- Строки в `.rodata`: `pac_mandatory` @ `0x1b50ef6`, `pac_url` @ `0x1d6f770` и `0x2d160ca`
- getter `pac_url` → validate → `pacScript` store (в т.ч. base64 `data:`) → serialize
- Литерал `/v1beta:sendTelemetry` есть, но доказательств отправки данных нет

## Что опровергнуто / отозвано

| Claim | Статус |
|---|---|
| Встроенный PAC `const countriesP` | **rejected / unsupported** |
| PAC в `.pak`/prefs | **rejected** |
| Расширенная телеметрия «Confirmed» | **RETRACTED** |
| `user_id.cc` доказывает уникальный user ID | **RETRACTED** (строки нет в Linux-бинаре) |

## Wave 8 — связка gemma + DeepSeek

- hard-mode consult перед кодом — **pass**
- gemma написала `GEMMA-DEEPSEEK-INTEGRATION.md`
- DeepSeek advice (Avoid Overclaiming / Scope Limitation) учтён
- Caveats: non-PTY launcher требовал PTY recovery; прямой smoke — partial

## Wave 9 (тест, не завершена)

Задача: gemma делает декомпиляцию Yandex Browser + код с доказательствами
(offsets, disassembly, команды, SHA-256, двойной прогон).  
Заблокирована после бана аккаунта DeepSeek.

## Repro-доказательства

Каждый шаг — `reports/step-N.md` с SHA-256 question/answer consult,
offsets, командами r2/objdump/readelf. Скрипты: `extract_pac.py`,
`scan_encodings.py`, `scan_resources_wave4.py`, `verify_resources_wave4.py`.
