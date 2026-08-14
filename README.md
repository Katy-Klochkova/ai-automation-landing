# ai-automation-landing

Лендинг-портфолио специалиста по AI-автоматизации. Чистая статика на HTML + CSS + JavaScript, хостится на GitHub Pages.

## Что внутри

- Hero с фото и краткой подачей услуг
- Блок услуг: Telegram-боты, лендинги, документы, SEO, автоконтент, простые автоматизации
- Портфолио: 3 реализованных кейса
- Форма заявки — данные уходят в Telegram и Google Sheets через Make webhook
- Контакты: Telegram @sergkaty, почта sergeevaev2@gmail.com

## Стек

- HTML5, CSS3, vanilla JavaScript
- Google Fonts: Inter, JetBrains Mono
- Make webhook для приёма заявок
- Telegram Bot API для уведомлений
- Google Sheets API для хранения лидов

## Структура репо

```
ai-automation-landing/
├── index.html              # основной лендинг
├── photo_2026-07-28...jpg  # фото для hero-блока
└── README.md               # этот файл
```

## Форма заявки: как работает

```
Клиент заполняет форму на лендинге
   ↓ (POST JSON через fetch)
Make Custom Webhook
   ↓
Telegram Bot (уведомление владельцу)
   ↓
Google Sheets (строка в таблице KatyLeads)
```

Webhook URL зашит в `index.html`. Для локальной разработки CORS блокирует отправку с `file:///` — используйте локальный сервер:

```bash
python -m http.server 8000
```

Открывайте в браузере: `http://localhost:8000`

## Деплой

Сайт захощен через GitHub Pages. После пуша в `main` сайт автоматически доступен по адресу:

```
https://katy-klochkova.github.io/ai-automation-landing/
```

Шаги для деплоя с нуля:

1. Создать репо `ai-automation-landing` на GitHub (Public)
2. Скопировать `index.html` и фото в корень
3. Закоммитить и запушить в `main`
4. Settings → Pages → Branch: `main`, Folder: `/ (root)` → Save
5. Подождать 1–2 минуты, проверить URL

## Что обновлять

- **Услуги** — секция в `index.html`, блок `.services`
- **Кейсы в портфолио** — секция `.cases`, копируем шаблон и подставляем новый кейс
- **Контакты** — секция `.contacts`
- **Фото** — заменить файл `photo_2026-07-28...jpg` на актуальный, обновить путь в HTML

## Автор

Екатерина Клочкова — специалист по AI-автоматизации.

- 10+ лет в B2B-продажах (вибродиагностика вращающихся агрегатов)
- Выпускница Zerocoder по Claude Code и агентной разработке
- Telegram: @sergkaty
- Почта: sergeevaev2@gmail.com