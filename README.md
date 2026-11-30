<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:7C3AED,100:2563EB&amp;height=180&amp;section=header&amp;text=ChatGPT%20Telegram%20Bot&amp;fontSize=38&amp;fontColor=ffffff&amp;fontAlignY=38" alt="" width="100%" />

  <h1>ChatGPT Telegram Bot</h1>
  <p>ИИ-ассистент для личных и групповых чатов Telegram.</p>

  <p>
    <img src="https://img.shields.io/badge/Python-7C3AED?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/OpenAI-2563EB?style=for-the-badge&amp;logo=openai&amp;logoColor=white" alt="OpenAI" />
    <img src="https://img.shields.io/badge/MongoDB-7C3AED?style=for-the-badge&amp;logo=mongodb&amp;logoColor=white" alt="MongoDB" />
    <img src="https://img.shields.io/badge/Docker-2563EB?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker" />
  </p>
</div>

## 👀 Обзор

<div align="center">
  <img src="static/header.png" alt="ChatGPT Telegram Bot — превью проекта" width="960" />
</div>

## ✨ Возможности

| Диалоги | Управление |
| --- | --- |
| История беседы и ответы в контексте | `/new` начинает новый диалог, `/retry` повторяет последний запрос |
| Режимы общения и выбор модели | `/mode` открывает режимы, `/settings` — настройки |
| OpenAI и OpenRouter | `/balance` показывает статистику использования |

[Видео о работе в групповых чатах](static/help_group_chat.mp4)

## 🚀 Быстрый старт

```bash
cp config/config.example.yml config/config.yml
cp config/config.example.env config/config.env
```

В `config/config.yml` укажите токен Telegram и ключ выбранного провайдера. Затем запустите Docker Compose из корня проекта.

```bash
docker compose --env-file config/config.env up -d --build
```

Откройте своего бота в Telegram и отправьте `/start`.

## 🗂️ Структура

| Путь | Что внутри |
| --- | --- |
| `bot/` | Обработчики Telegram, вызовы моделей и хранение диалогов |
| `config/` | Список моделей, режимы общения и шаблоны конфигурации |
| `static/` | Баннер и видео |
| [CHANGELOG.md](CHANGELOG.md) | История изменений |
