# Кирилл Смольников

Я основал [Исследовательский центр Смольникова](https://smolnikovresearch.ru/). Разрабатываю ИИ-ассистента [Амели](https://ameliai.ru/ru/) и обучаю модели для работы на русском и татарском языках.

[Модели на Hugging Face](https://huggingface.co/smolnikov) · [Код центра](https://github.com/SmolnikovResearch) · [Личный сайт](https://smolnikov.pro/) · [Telegram](https://t.me/Masternobi)

## Локальные модели Ameli

Для первого запуска на ноутбуке рекомендую [Ameli 4B](https://huggingface.co/smolnikov/Ameli-4B-GGUF). Файл `Q4_K_M` весит 2,88 ГБ. [Скрипт подбора настроек](https://github.com/smolnikov-k/ameli/blob/main/scripts/ameli_device_profile.py) проверит характеристики компьютера и предложит параметры запуска.

- [Ameli Omni](https://huggingface.co/smolnikov/Ameli-Omni-E4B-GGUF) принимает текст, изображения и аудио. Для работы на татарском есть [Tatar Omni](https://huggingface.co/smolnikov/Ameli-Tatar-Omni-E4B-GGUF).
- [Ameli Trajectory](https://huggingface.co/smolnikov/Ameli-Trajectory-4B-GGUF) проверяет действия агента и подкрепляет выводы цитатами из журнала вызовов.
- В [репозитории Ameli](https://github.com/smolnikov-k/ameli) собраны команды запуска, сравнение моделей и [результаты тестов](https://github.com/smolnikov-k/ameli/tree/main/benchmarks).

## Как агент выбирает действие

«Не могу войти в аккаунт». Стоит ли запустить восстановление доступа, проверить оплату или сначала уточнить, что случилось?

[Кивок](https://github.com/smolnikov-k/kivok) и [Мигом](https://github.com/smolnikov-k/migom) оценивают вероятность каждого варианта из заданного списка. Для проверки таких решений я опубликовал [набор задач RuDecide](https://huggingface.co/datasets/smolnikov/RuDecide) и [код для подсчёта результатов](https://github.com/smolnikov-k/rudecide).

## Инструменты для агентов

- [Telegram MCP](https://github.com/smolnikov-k/capy-tg-mcp) ищет сообщения в чатах и готовит сводку непрочитанного. По умолчанию доступно только чтение.
- [Meet MCP](https://github.com/smolnikov-k/capy-meet-mcp) записывает встречи и локально расшифровывает речь с таймкодами.
- [Smolnikov Research Skills](https://github.com/SmolnikovResearch/skills) - навыки для работы с браузером, видео и звуком.

<details>
<summary>Другие проекты</summary>

- [TenderIndex](https://tenderindex.ru/) помогает искать закупки и разбирать документацию.
- [VibeHosting](https://hostingvibe.ru/) публикует статические сайты из архива или репозитория GitHub.
- [HumanVisit](https://humanvisit.ru/) выявляет ботов в рекламном трафике. [SEO Tools](https://seotoolse.ru/) помогает проверять сайты и позиции в поиске.
- [AutoSend-Letters-HH](https://github.com/smolnikov-k/AutoSend-Letters-HH) автоматизирует отклики на вакансии. В [ru-pass](https://github.com/smolnikov-k/ru-pass) собраны правила раздельной маршрутизации трафика.

</details>

[Написать мне](mailto:hello@smolnikov.pro) · [Канал в Telegram](https://t.me/kopirajchu)
