# AK Commander (AKC)

![AK Commander — ваш компьютер в одном чате с ИИ](https://aksoft.kz/ak-commander/og-ru.png)

**Файлы, папки и терминал вашего компьютера — прямо в AI-чате.**  
**Files, folders and your computer's terminal — right inside your AI chat.**

[Сайт / Website](https://aksoft.kz/ak-commander/) · [Тарифы / Pricing](https://aksoft.kz/ak-commander/pricing/) · [Быстрый старт / Quickstart](https://aksoft.kz/tools/akc/quickstart) · [Подключение / Connect](https://aksoft.kz/ak-commander/connect/) · [Кабинет / Cabinet](https://aksoft.kz/akcu/ui/) · [Обсуждения / Discussions](https://github.com/Tumar-Aksoft/AK-Commander/discussions)

> **В этом репозитории нет исходного кода.** Здесь только описание, документация и релизы с бинарниками.  
> **This repository contains no source code.** Only documentation and binary releases are published here.

---

## Русский

**AK Commander (AKC)** — MCP-плагин, который подключает ваш компьютер или сервер к ChatGPT, Claude, DeepSeek, Gemini и другим MCP-клиентам. Попросите обычными словами навести порядок в папке, найти тяжёлые файлы или запустить тесты — агент сделает это на вашей машине и вернёт результат в чат.

### Что умеет

- **Файлы и папки** — чтение, поиск, переименование, сортировка. Перед удалением агент показывает список.
- **Терминал** — команды, тесты и сборки с правами вашего пользователя. Включается отдельно от доступа к файлам.
- **Несколько устройств** — компьютер, ноутбук или сервер в одном аккаунте.
- **Только с вашего разрешения** — доступ к выбранным папкам, отзыв в кабинете, системные ограничения ОС.
- **Универсальность** — один MCP-адрес для ChatGPT, Claude, DeepSeek, Gemini, Cursor и других клиентов.

### Примеры запросов

**Для жизни и офиса**
- «Приведи в порядок папку „Загрузки“: удали слишком старые и слишком большие файлы, остальное разложи по папкам».
- «Найди самые большие папки на компьютере и покажи, что занимает больше всего места».
- «Собери в „Документах“ все договоры и счета за этот год в одну таблицу: дата, контрагент, сумма».
- «Найди дубликаты фотографий и предложи, что оставить. Ничего не удаляй без моего подтверждения».

**Для разработчика**
- «Запусти тесты и покажи 5 самых медленных. Объясни, почему они тормозят».
- «Собери ошибки из логов за последний час, сгруппируй по типу и предложи причину».
- «Проверь зависимости в `package.json` или `go.mod`: что не используется, что устарело, есть ли риски?»
- «Посмотри `git diff` последних изменений, объясни простыми словами и предложи, что поправить до коммита».

Больше примеров — на [сайте](https://aksoft.kz/ak-commander/#examples).

### Тарифы

| Тариф | Что входит | Цена | Подробности |
|---|---|---|---|
| **Free** | 10 000 вызовов в календарный месяц | **$0** | Без карты. Докупка доступна. |
| **Pro** | 100 000 вызовов в месяц с даты оплаты | **$10 / мес** или **$100 / год** | Годовая экономия $20. Докупка доступна. |
| **Unlimited** | Без лимита вызовов | **$20 / мес** или **$200 / год** | Годовая экономия $40. |
| **Докупка** | +5 000 вызовов | **$5** разово | Не сгорают; один пакет за раз; только на Free и Pro. |

- **Подписка выгоднее докупки:** Pro даёт 100 000 вызовов за $10 — в 20 раз больше, чем пакет за $5.
- Пробного периода нет — есть бесплатный тариф навсегда.
- Оплата через Paddle: данные карты вводятся в Paddle и в AKC не хранятся.
- Смена тарифа — новая покупка: новая подписка начинается сразу, старая отменяется; остаток периода не пересчитывается и не возвращается. Повторная покупка того же тарифа продлевает период.
- Если продление не оплачено, доступно 5 000 grace-вызовов, затем действует Free.
- Подробные условия — на странице [тарифов](https://aksoft.kz/ak-commander/pricing/).

### Подключение за три шага

1. **Создайте аккаунт** — [кабинет AKC](https://aksoft.kz/akcu/ui/). На Free — 10 000 вызовов в месяц, карта не нужна.
2. **Установите AKC на компьютер** — скачайте архив из [Releases](https://github.com/Tumar-Aksoft/AK-Commander/releases) или следуйте [быстрому старту](https://aksoft.kz/tools/akc/quickstart). Запустите `Install-AKC` (Windows: `Install-AKC.exe`) и подтвердите код устройства в кабинете.
3. **Подключите AI-клиент** — укажите MCP-адрес `https://aksoft.kz/akcu/mcp` и выберите устройства и папки. Готовые настройки для ChatGPT, Claude, DeepSeek, Gemini, Cursor и других — на странице [«Подключение»](https://aksoft.kz/ak-commander/connect/).

**ChatGPT:** плагин [AKCu](https://chatgpt.com/plugins/plugins_6afb3e9a9b448191ab88f65c5ce02821) или собственный MCP-коннектор с адресом `https://aksoft.kz/akcu/mcp` и OAuth.

### Безопасность

- Доступ выдаётся только к выбранным папкам; его можно отозвать в кабинете.
- Терминал — отдельное разрешение; команды выполняются с правами вашего пользователя ОС.
- Системные ограничения и разрешения ОС продолжают действовать.
- Поддержка: [tumar@aksoft.kz](mailto:tumar@aksoft.kz) · [Условия](https://aksoft.kz/ak-commander/terms/) · [Конфиденциальность](https://aksoft.kz/ak-commander/privacy/) · [Возвраты](https://aksoft.kz/ak-commander/refunds/).

---

## English

**AK Commander (AKC)** is an MCP plugin that connects your computer or server to ChatGPT, Claude, DeepSeek, Gemini and other MCP clients. Ask in plain language to tidy a folder, find large files or run tests — the agent performs the task on your machine and returns the result to the chat.

### What it does

- **Files and folders** — read, search, rename, sort. Before deleting, the agent shows you the list.
- **Terminal** — commands, tests and builds with your user's permissions. Enabled separately from file access.
- **Multiple devices** — desktop, laptop or a server under one account.
- **Permission-first** — access only to folders you allow, revocable in the cabinet, with OS restrictions still enforced.
- **Universal** — one MCP endpoint for ChatGPT, Claude, DeepSeek, Gemini, Cursor and other clients.

### Example prompts

**Everyday life and office**
- "Tidy up my Downloads folder: delete files that are too old or too large, and sort the rest into folders."
- "Find the biggest folders on my computer and show what takes up the most space."
- "Collect every contract and invoice from Documents for this year into one table: date, counterparty, amount."
- "Find duplicate photos and suggest what to keep. Don't delete anything without my confirmation."

**For developers**
- "Run the tests and show me the 5 slowest ones. Explain why they are slow."
- "Collect errors from the last hour of logs, group them by type, and suggest a cause."
- "Check dependencies in `package.json` or `go.mod`: what is unused, what is outdated, any risks?"
- "Look at the latest `git diff`, explain it in plain words, and suggest fixes before I commit."

More examples are on the [website](https://aksoft.kz/en/ak-commander/#examples).

### Pricing

| Plan | What you get | Price | Details |
|---|---|---|---|
| **Free** | 10,000 calls per calendar month | **$0** | No card required. Top-ups available. |
| **Pro** | 100,000 calls per month from the payment date | **$10 / month** or **$100 / year** | Save $20 a year. Top-ups available. |
| **Unlimited** | Unlimited calls | **$20 / month** or **$200 / year** | Save $40 a year. |
| **Top-up** | +5,000 calls | **$5** one-time | Never expire; one pack at a time; Free and Pro only. |

- **A subscription is a better deal:** Pro gives you 100,000 calls for $10 — 20× more than a $5 pack.
- No trial — the Free plan is free forever.
- Payments are processed by Paddle: card details are entered in Paddle and never stored by AKC.
- Changing plans is a new purchase: the new subscription starts immediately and the old one is cancelled; the remaining period is not prorated or refunded. Buying the same plan again extends it.
- If a renewal fails, 5,000 grace calls are available, then the Free plan applies.
- Full terms are on the [pricing page](https://aksoft.kz/en/ak-commander/pricing/).

### Connect in three steps

1. **Create an account** — [AKC cabinet](https://aksoft.kz/akcu/ui/). Free includes 10,000 calls a month, no card required.
2. **Install AKC** — download an archive from [Releases](https://github.com/Tumar-Aksoft/AK-Commander/releases) or follow the [quickstart](https://aksoft.kz/en/ak-commander/quickstart/). Run `Install-AKC` (Windows: `Install-AKC.exe`) and confirm the device code in the cabinet.
3. **Connect your AI client** — use the MCP URL `https://aksoft.kz/akcu/mcp` and choose devices and folders. Ready-to-copy settings for ChatGPT, Claude, DeepSeek, Gemini, Cursor and others are on the [Connect page](https://aksoft.kz/en/ak-commander/connect/).

**ChatGPT:** the [AKCu plugin](https://chatgpt.com/plugins/plugins_6afb3e9a9b448191ab88f65c5ce02821) or a custom MCP connector with `https://aksoft.kz/akcu/mcp` and OAuth.

### Security

- Access is granted only to selected folders and can be revoked in the cabinet.
- Terminal access is a separate permission; commands run with your OS user's rights.
- System restrictions and OS permissions still apply.
- Support: [tumar@aksoft.kz](mailto:tumar@aksoft.kz) · [Terms](https://aksoft.kz/en/ak-commander/terms/) · [Privacy](https://aksoft.kz/en/ak-commander/privacy/) · [Refunds](https://aksoft.kz/en/ak-commander/refunds/).

---

## Official MCP Registry

[![AK Commander MCP connector](https://glama.ai/mcp/connectors/io.github.Tumar-Aksoft/ak-commander/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.Tumar-Aksoft/ak-commander)

Listed as **`io.github.Tumar-Aksoft/ak-commander`** (v0.5.1, remote Streamable HTTP): [registry listing](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.Tumar-Aksoft/ak-commander).

Glama connector: [AK Commander on Glama](https://glama.ai/mcp/connectors/io.github.Tumar-Aksoft/ak-commander).

## Releases / Релизы

Only compiled binaries and checksums are attached to releases. No source code is published.

- Latest beta: [v0.3.0-beta.20](https://github.com/Tumar-Aksoft/AK-Commander/releases/tag/v0.3.0-beta.20)
- Linux, macOS (Intel / Apple Silicon), Windows x64 builds
- SHA-256 checksums in `SHA256SUMS` and `release.json`

## Community / Сообщество

Use [Discussions](https://github.com/Tumar-Aksoft/AK-Commander/discussions) for questions, ideas and troubleshooting. Please write in Russian or English. Never paste passwords, API keys or private file contents into public threads.

© 2026 AK Commander · AkSoft.kz · [tumar@aksoft.kz](mailto:tumar@aksoft.kz)
