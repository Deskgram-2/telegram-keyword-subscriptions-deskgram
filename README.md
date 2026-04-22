# Подписки на Telegram-каналы и боты по ключам через Deskgram 2

Модуль подписок по ключам и спискам в Deskgram 2 помогает находить каналы и ботов по подготовленному набору запросов, распределять подписки между аккаунтами, запускать связанный маршрут и отслеживать статистику по каналам и ботам. Это полезно, когда discovery и подписки идут как единая воронка, а не как разрозненные ручные действия.

[Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation) · [Сайт](https://deskgram2.com/) · [Telegram-бот](https://t.me/DG2welcomebot) · [Web preview](https://deskgram2.com/web-preview?path=%2Fapp-demo%2F&lang=ru)

## Интерактивный Web Preview

[![Interactive Demo](https://img.shields.io/badge/DEMO-Try_in_Browser-brightgreen?style=for-the-badge&logo=google-chrome)](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fsubscription_search&lang=ru)

Попробовать модуль в браузере: [Открыть веб-превью](https://deskgram2.com/web-preview?path=%2Fapp-demo%2Ffunctions%2Fsubscription_search&lang=ru)

Так можно заранее посмотреть список ключей, статистику подписок, распределение и конфигурацию до реального запуска.

## Скриншоты

![Основной экран](assets/screenshots/keyword-subscriptions__main__ru.png)

![Список ключей](assets/screenshots/keyword-subscriptions__keywords__ru.png)

![Статистика](assets/screenshots/keyword-subscriptions__stats__ru.png)

![Настройки](assets/screenshots/keyword-subscriptions__settings__ru.png)

## Кратко о модуле

| Параметр | Что внутри |
|---|---|
| Основная задача | Подписки на каналы и запуск ботов по списку запросов или ключей |
| Важные блоки | Список ключей, статистика каналов и ботов, производительность, распределение |
| Полезен для | Discovery-маршрутов, расширения сетки площадок и автоматизации подписок |
| Связанные модули | Подписки, Поиск каналов, Поиск похожих каналов, Диспетчер задач |

## Что умеет модуль

- принимать список ключей и запросов для подписочного маршрута;
- распределять подписки между аккаунтами;
- отслеживать отдельно статистику каналов и ботов;
- настраивать производительность, задержки и режимы распределения;
- объединять discovery и подписку в одну операционную линию.

## Быстрый старт

1. Подготовьте список ключей или запросов.
2. Настройте производительность и режим распределения.
3. Назначьте аккаунты для работы.
4. Запустите маршрут и следите за статистикой каналов и ботов.
5. Используйте результат как часть discovery- или growth-цепочки.

## Где этот модуль особенно полезен

- [Массовые подписки](https://github.com/Deskgram-2/telegram-join-groups-deskgram), если подписочный слой уже строится вокруг готовых площадок;
- [Поиск каналов и групп](https://github.com/Deskgram-2/telegram-channel-search-deskgram), если сначала нужно расширить карту площадок, а потом запускать подписки;
- [Поиск похожих каналов](https://github.com/Deskgram-2/telegram-similar-channels-deskgram), если после ключевого маршрута нужно идти глубже в похожие сообщества;
- [Диспетчер задач](https://github.com/Deskgram-2/telegram-task-manager-deskgram), если discovery и подписки должны жить в единой системе задач.

## Что выбрать: подписки по ключам или обычные подписки

| Если задача такая | Лучше использовать |
|---|---|
| Подписки строятся вокруг ключей, запросов и discovery | `Подписки по ключам и спискам` |
| Есть готовый список площадок для массовых подписок | [Массовые подписки](https://github.com/Deskgram-2/telegram-join-groups-deskgram) |
| Нужно соединить поиск и подписку в одной воронке | `Подписки по ключам и спискам` |
| Нужен чисто execution-маршрут по готовому списку | `Массовые подписки` |

## Смежные репозитории

- [Главный хаб Deskgram 2](https://github.com/Deskgram-2/deskgram-2-telegram-automation)
- [Массовые подписки](https://github.com/Deskgram-2/telegram-join-groups-deskgram)
- [Поиск каналов и групп](https://github.com/Deskgram-2/telegram-channel-search-deskgram)
- [Поиск похожих каналов](https://github.com/Deskgram-2/telegram-similar-channels-deskgram)
- [Диспетчер задач](https://github.com/Deskgram-2/telegram-task-manager-deskgram)

## FAQ

### Можно ли сначала посмотреть модуль в браузере?

Да. Веб-превью уже показывает список ключей, статистику и основные настройки подписочного маршрута.

### Это то же самое, что и обычный модуль подписок?

Нет. Здесь фокус на связке discovery + подписка через ключи и запросы, а не просто на массовом execution по готовому списку.
