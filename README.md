# Telegram AI Bot

Telegram-бот для генерации фото и видео через локальный ComfyUI.

## Возможности

- 7 режимов генерации: фото, фото 18+, видео, видео 18+, склейка видео, Pose Transfer, LivePortrait
- Интеграция с ComfyUI (локальный сервер)
- Поддержка LoRA моделей
- Очередь задач, уведомления о статусе

## Стек

- Python 3.11+
- aiogram 3.x
- ComfyUI API
- asyncio

## Запуск

```bash
pip install -r requirements.txt
cp .env.example .env
# заполнить BOT_TOKEN в .env
python main.py
```

## Структура

```
├── main.py           # точка входа
├── handlers/         # хэндлеры команд
├── services/         # ComfyUI интеграция
├── workflows/        # JSON воркфлоу для ComfyUI
└── config.py         # конфиг
```
