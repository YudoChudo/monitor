# Автоматизированный мониторинг и реагирование на угрозы

Учебный проект на Python: собирает события из логов Suricata и VirusTotal,
анализирует угрозы, имитирует реагирование и сохраняет отчёт с графиком.

## Требования

- Python 3.8+
- `pip install requests pandas matplotlib seaborn`

## Переменные окружения (опционально)

| Переменная | Назначение |
|---|---|
| `VT_API_KEY` | Ключ VirusTotal. Без него мок режим |
| `TG_BOT_TOKEN` | Токен Telegram-бота |
| `TG_CHAT_ID` | ID чата Telegram |

## Запуск

```bash
python threat_monitor.py