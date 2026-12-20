<div align="center">

# Кирилл Смольников · Smolnikov Research

**AI-инженер, архитектор автономных систем и основатель [Исследовательского центра Смольникова](https://smolnikovresearch.ru)**

Создаю открытые русскоязычные агентные модели ([Амели](https://huggingface.co/smolnikov/ameli), [Кивок](https://huggingface.co/smolnikov/kivok-0.3b), [Мигом](https://huggingface.co/smolnikov/migom-4b)), платформу ИИ-агентов [CapyAgent](https://capyagent.ru) / [Амели](https://ameliai.ru) и прикладные AI-продукты в продакшене.

[![Smolnikov Research](https://img.shields.io/badge/Smolnikov%20Research-smolnikovresearch.ru-132534?style=for-the-badge)](https://smolnikovresearch.ru)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-smolnikov-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/smolnikov)
[![Амели](https://img.shields.io/badge/Амели-ameliai.ru-254CD3?style=for-the-badge)](https://ameliai.ru)
[![GitHub Org](https://img.shields.io/badge/Org-SmolnikovResearch-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SmolnikovResearch)

</div>

---

### Открытые модели на Hugging Face (`12 000+` скачиваний)

Открытые русскоязычные модели с поддержкой инструментов, зрения, аудио и локального запуска на ноутбуке или сервере:

| Семейство / Модель | Назначение | Ключевые метрики | Ссылка |
|---|---|---|---|
| **Ameli-Qwen4-35B-A3B (`v1.1` / `v1.4-soup`)** | Флагманская MoE-модель (`3B` активных, Vision + Tool Calling, `DFlash2`) | `Agent80 98.75%`, `MATH-500 95.8%`, `MGSM-ru 91.6%` | [Hugging Face](https://huggingface.co/smolnikov/Ameli-Qwen4-35B-A3B-GGUF) |
| **Ameli-Omni-E4B (`v1.0`)** | Компактная мультимодальная модель (`Text + Vision + Audio`, `5.3 GB`) | `Agent80 72/80`, `BFCL 83.3%`, `GSM8K 90.0%` | [Hugging Face](https://huggingface.co/smolnikov/Ameli-Omni-E4B-GGUF) |
| **Ameli `2B / 4B / 9B / 27B / 35B-A3B`** | Полная линейка локальных агентных GGUF-моделей (`Apache-2.0`) | `Ameli-27B`: `Agent80 96.2%`, `HumanEval 95.7%` | [Коллекция Ameli](https://huggingface.co/collections/smolnikov/ameli-russian-multimodal-agentic-models-6b16ce3c5dc8a72960567fc1) |
| **Кивок `0.3B` & Мигом `2B / 4B`** | Сверхбыстрые локальные модели маршрутизации и решений (System One) | `0.03-0.05s`, `Мигом 4B`: `RuDecide 83.4` | [Коллекция](https://huggingface.co/collections/smolnikov/kivok-and-migom-6ab7fd5ef820b8ed50997406) |
| **RuDecide** | Открытый русскоязычный бенчмарк для моделей быстрых решений | `choice / score / yes-no` | [Dataset](https://huggingface.co/datasets/smolnikov/RuDecide) |

---

### Продукты в продакшене

| Продукт | Описание |
|---|---|
| [**Амели**](https://ameliai.ru) | Облачный и локальный ИИ-ассистент с подключением рабочих систем (CRM, 1С, банки, почта, маркетплейсы, мессенджеры) |
| [**Исследовательский центр Смольникова**](https://smolnikovresearch.ru) | Исследования, бенчмарки, открытые модели, публикации и методология построения ИИ-агентов |
| [**CapyAgent**](https://capyagent.ru) | Платформа автономных ИИ-агентов для бизнеса и интеграторов (ядро на Go, локальный и серверный контур) |
| [**TenderIndex**](https://tenderindex.ru) | Поисковый и аналитический индекс открытых закупок (`44-ФЗ`, `223-ФЗ`, коммерческие и банкротные ЭТП - `114 000+` процедур) |
| [**HumanVisit**](https://humanvisit.ru) | Аналитика посещаемости и фильтрация бот-трафика для сайтов |
| [**seotoolse**](https://seotoolse.ru) | 57 инструментов поисковой аналитики и модуль оптимизации под ИИ-поиск |
| [**VibeHosting**](https://hostingvibe.ru) | Платформа мгновенной публикации статических сайтов с ИИ-студией, GitHub/ZIP-деплоем и кастомными доменами |
| [**Smolnikov.pro**](https://smolnikov.pro) | Внедрение ИИ-агентов под ключ и корпоративное обучение |

---

### Избранный открытый код

| Репозиторий | Назначение |
|---|---|
| [**smolnikov-k/ameli**](https://github.com/smolnikov-k/ameli) | Код, рецепты запуска, бенчмарки и документация линейки моделей Ameli |
| [**SmolnikovResearch/skills**](https://github.com/SmolnikovResearch/skills) | 22 открытых навыка для ИИ-агентов (аудит безопасности, дизайн-системы, браузер, медиа, звонки) |
| [**smolnikov-k/kivok**](https://github.com/smolnikov-k/kivok) / [**migom**](https://github.com/smolnikov-k/migom) / [**rudecide**](https://github.com/smolnikov-k/rudecide) | Модели быстрых решений и русскоязычный бенчмарк RuDecide |
| [**smolnikov-k/capy-tg-mcp**](https://github.com/smolnikov-k/capy-tg-mcp) / [**capy-meet-mcp**](https://github.com/smolnikov-k/capy-meet-mcp) | MCP-серверы для Telegram и локальной записи/расшифровки онлайн-встреч |
| [**smolnikov-k/vibeHost**](https://github.com/smolnikov-k/vibeHost) | Ядро платформы публикации статических сайтов VibeHosting |
| [**smolnikov-k/AutoSend-Letters-HH**](https://github.com/smolnikov-k/AutoSend-Letters-HH) | Python-инструмент для автоматизации откликов на hh.ru (`25+` звёзд) |
| [**smolnikov-k/ru-pass**](https://github.com/smolnikov-k/ru-pass) | Профиль и правила раздельной маршрутизации трафика |

---

### Инженерный стек

`Python` · `Go` · `TypeScript` · `Kotlin` · `FastAPI` · `PostgreSQL` · `Meilisearch` · `Docker` · `Linux` · `llama.cpp / Betelgeuse` · `PyTorch` · `MCP`

---

### Контакты

- Сайт центра: [smolnikovresearch.ru](https://smolnikovresearch.ru)
- Профиль моделей: [huggingface.co/smolnikov](https://huggingface.co/smolnikov)
- Личный сайт: [kirill.smolnikov.pro](https://kirill.smolnikov.pro)
- Telegram: [@Masternobi](https://t.me/Masternobi) · Канал: [@kopirajchu](https://t.me/kopirajchu)
- Почта: [hello@smolnikov.pro](mailto:hello@smolnikov.pro)
