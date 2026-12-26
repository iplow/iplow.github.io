# BotFlow UA — Единый хаб портфолио (`iplow.github.io`)

Главная точка входа для всех проектов на GitHub Pages: связывает витрину сайтов и витрину Telegram-ботов под одним адресом `https://iplow.github.io/`.

## Структура единой связки

- **`https://iplow.github.io/`** — этот репозиторий (`iplow/iplow.github.io`, развёрнут из корня ветки `main`). Обзор двух направлений и комплекта «Сайт + Telegram-бот».
- **`https://iplow.github.io/web-landing-demo/`** — репозиторий [`web-landing-demo`](https://github.com/iplow/web-landing-demo) (из папки `/docs`). Витрина быстрых сайтов + 3 живых демо (`beauty`, `auto`, `tutor`).
- **`https://iplow.github.io/tg-booking-bot-demo/`** — репозиторий [`tg-booking-bot-demo`](https://github.com/iplow/tg-booking-bot-demo) (из папки `/docs`). Витрина Telegram-бота записи на Google Apps Script.

В шапке и мобильном меню каждого из трёх сайтов установлен единый переключатель: **Головна · Сайти · Telegram-боти**.

## Как опубликовать на GitHub Pages

1. Создайте пустой публичный репозиторий на GitHub с точным именем **`iplow.github.io`** (без README и `.gitignore`).
2. Из этой папки выполните загрузку кода в ветку `main`:
   ```bash
   git add .
   git commit -m "Add unified portfolio hub"
   git remote add origin https://github.com/iplow/iplow.github.io.git
   git push -u origin main
   ```
3. В настройках репозитория `iplow.github.io` откройте **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / **`/ (root)`**
4. Через 1–2 минуты главная страница откроется по адресу `https://iplow.github.io/`, а в подпапках `/web-landing-demo/` и `/tg-booking-bot-demo/` автоматически продолжат работать оба портфолио.

## Где менять контакты

В файле [`index.html`](./index.html) найдите объект `HUB_CONFIG` в теге `<script>` внизу страницы:

```js
const HUB_CONFIG = {
  hubUrl: 'https://iplow.github.io/',
  sitesUrl: 'https://iplow.github.io/web-landing-demo/',
  botsUrl: 'https://iplow.github.io/tg-booking-bot-demo/',
  contactUsername: 'botflow_ua',
  demoBotUsername: 'zapis_demo_ua_bot',
  githubProfileUrl: 'https://github.com/iplow',
};
```
