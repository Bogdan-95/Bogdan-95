# Богдан Реньго

**Junior Python Backend & AI Developer** · FastAPI · PostgreSQL 16 · SQLAlchemy 2.0 · asyncio · Docker · Local RAG

Разрабатываю асинхронные backend-сервисы на Python, REST API, конкурентные очереди задач и локальные AI/RAG-сервисы. Открыт к позициям Junior Python Backend, AI Engineer Junior и стажировкам, удаленно или гибрид в Москве.

[Портфолио и резюме PDF](https://bogdan-95.github.io/my_business_card/) · [Telegram @bodya_95](https://t.me/bodya_95) · [LinkedIn](https://www.linkedin.com/in/bogdan-rengo-908213435/) · [Email](mailto:b95rengo@gmail.com)

---

## Ключевые проекты

### 1. Offline Local RAG Proxy · Локальный AI-сервис поиска по документам
- OpenAI-совместимый RAG-прокси на стандартной библиотеке Python 3.12 и Ollama для конфиденциальных документов 150+ страниц полностью без интернета.
- Собственный XML-парсер сложных таблиц `.docx`, гибридный поиск `bge-m3` + `BM25` и дисковое кэширование индекса.
- **Результат:** ответ за 1.5–4.5 с, холодный старт индекса за 0.1 с, `qwen3:8b` и `bge-m3` помещаются в 8 ГБ VRAM. Локальный проект, готов показать код и демо на созвоне.

### 2. [Content Factory Console](https://github.com/Bogdan-95/content-factory-console) · Асинхронный backend и очередь генерации медиа
`FastAPI` · `Pydantic v2` · `PostgreSQL 16` · `SQLAlchemy 2.0` · `Alembic` · `Docker Compose` · `GitHub Actions`
- Конкурентно-безопасная очередь задач прямо в PostgreSQL 16 через `SELECT ... FOR UPDATE SKIP LOCKED`.
- Асинхронный воркер на `httpx` и `Tenacity` с таймаутами, повторами и контролем зависших задач через `lease` и `heartbeat`.
- **Результат:** параллельная работа воркеров без гонок и дублей, подтверждено 52 автотестами на реальной PostgreSQL 16 в CI.

### 3. [Quote Showcase](https://github.com/Bogdan-95/quote-showcase) · Потоковый FastAPI-каталог в жестких лимитах памяти
`FastAPI` · `asyncio.Lock` · `LRU + TTL` · `Docker`
- Потоковый импорт JSON-каталогов до 110 МБ в лимите 256 МБ RAM и 0.5 CPU без полной загрузки файла в память.
- Хранение сырых JSON-байтов, ограниченный LRU-кэш 512 КБ с TTL 15 секунд и защита от thundering herd через single-flight.
- **Результат:** стабильный импорт до 110 МБ и экономия около 50 МБ RAM на каждых 100 тысячах записей.

### 4. [Daily Horoscope Bot](https://github.com/Bogdan-95/horoscope-bot) · Облачный Telegram-бот рассылок
`aiogram 3` · `asyncio` · `SQLite` · `Docker` · `Beget Cloud`
- Ежедневная рассылка по часовым поясам, каскадные `timeout` и `fallback` для внешних API, автоматическая ротация бэкапов SQLite.
- **Результат:** около 3 месяцев круглосуточной работы на облачном сервере без ручного перезапуска и потери базы.

### 5. [Internet Speed Measurer](https://github.com/Bogdan-95/internet-speed-measurer) · CLI-утилита замера скорости сети
`Python` · `argparse` · `unittest.mock` · `Ruff`
- Потоковое чтение блоками по 64 КБ, серия из 10 запросов, обработка 7 типов сетевых ошибок.
- **Результат:** 28 изолированных unit-тестов без реальной сети на чистой стандартной библиотеке Python.

---

## Технический стек

- **Backend и API:** Python 3.11–3.12, FastAPI, Pydantic v2, asyncio, REST API, aiogram 3, httpx, Tenacity
- **Базы данных:** PostgreSQL 16, SQLAlchemy 2.0, Alembic, SQLite, Peewee
- **AI и поиск:** Ollama, локальные RAG-пайплайны, bge-m3, BM25, OpenAI-совместимые API, ComfyUI API
- **Тесты и DevOps:** pytest, unittest.mock, Ruff, Docker, Docker Compose, GitHub Actions CI, Linux, Bash, Git

## Контакты

- **Сайт-визитка и резюме PDF:** https://bogdan-95.github.io/my_business_card/
- **Telegram:** https://t.me/bodya_95
- **LinkedIn:** https://www.linkedin.com/in/bogdan-rengo-908213435/
- **Email:** b95rengo@gmail.com
