# Автоматизированный мониторинг и реагирование на угрозы

Учебный проект на Python (Jupyter Notebook): собирает события из логов
Suricata и VirusTotal, анализирует угрозы, имитирует реагирование и
сохраняет отчёт с графиком.

## Требования

- Python 3.8+
- Jupyter Notebook / JupyterLab
- `pip install requests pandas matplotlib seaborn`

## Переменные окружения (опционально)

| Переменная | Назначение |
|---|---|
| `VT_API_KEY` | Ключ VirusTotal. Без него — мок-режим |
| `TG_BOT_TOKEN` | Токен Telegram-бота |
| `TG_CHAT_ID` | ID чата Telegram |

## Запуск

1. Установить зависимости:

   ```bash
   pip install requests pandas matplotlib seabor
   ```
## Структура проекта

```text
threat-monitor/
├── threat_monitor.ipynd          # основной скрипт: сбор → анализ → реагирование → отчёт
├── README.md                  # описание проекта (этот файл)
├── requirements.txt           # зависимости Python
├── logs/
│   └── eve.json               # синтетические логи Suricata (создаётся скриптом)
└── output/
    ├── report.json            # полный отчёт в JSON
    ├── report.csv             # плоская таблица угроз
    └── threats_chart.png      # график: топ-5 IP + распределение severity

   
