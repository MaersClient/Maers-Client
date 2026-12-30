<p align="center"><a href="README.md">🇷🇺 Русский</a> &nbsp; | &nbsp; <a href="README_EN.md">🇬🇧 English</a></p>

<p align="center"><img src="assets/banners/maers.svg" width="100%" alt="Maers Client · DDNet / DDraceNetwork"></p>

<p align="center">
  <img src="assets/banners/platform.svg" alt="Windows" height="25">
  <img src="assets/banners/language.svg" alt="C++" height="25">
  <img src="assets/banners/status-ru.svg" alt="В разработке" height="25">
</p>

<p align="center"><a href="FEATURES.md">Все функции</a> · <a href="FAQ.md">FAQ</a> · <a href="CHANGELOG.md">Обновления</a> · <a href="https://t.me/maersclient_bot">Telegram</a> · <a href="https://www.tiktok.com/@maersclient">TikTok</a> · <a href="https://www.youtube.com/watch?v=piLr9T7X-8Y">YouTube</a></p>

# Maers Client для DDNet

**Maers Client** (Маерс клиент) — сторонний чит-клиент для **DDNet (DDraceNetwork)** на Windows. Проект написан на C++ и активно развивается. Он объединяет автоматическое прохождение карт, прогнозирование игровой физики, управление дополнительными персонажами (дамми), запись TAS и настройку внешнего вида игры.

## Четыре основных бота

| Система | Как работает |
| :--- | :--- |
| **FentBot** · Route Solver | Сначала ищет путь от старта до финиша. Можно следить за поиском, рассмотреть траекторию и запустить её воспроизведение. |
| **PilotBot** · Real-Time Autopilot | Трогается сразу. На ходу выбирает момент прыжка, точку зацепа и способ разгона. Если персонаж отклоняется от траектории, пересчитывает следующие действия. |
| **SparBot** · Dummy Intelligence | Координирует до трёх дамми. Они могут следовать за игроком, вести бой, удерживать территорию и распределять между собой спасение союзников. |
| **FlyBot** · Cooperative Flight | Синхронизирует хук и удары молотком у двух персонажей. Направление можно задавать вручную или доверить боту полёт к старту и финишу на открытых участках. |

## Видео из клиента

Нажми на кадр, чтобы открыть видео или развернуть снимок меню. Все пять роликов без звука. SparBot показан в нарезке из нескольких эпизодов.

| [![Бирюзовая линия маршрута FentBot Mid на Zigzag](assets/images/fentbot-mid.jpg)](assets/videos/fentbot-mid.mp4) | [![PilotBot в диагональном тоннеле на Zigzag3](assets/images/pilotbot.jpg)](assets/videos/pilotbot.mp4) |
| :--- | :--- |
| [▶ FentBot Mid · Zigzag](assets/videos/fentbot-mid.mp4) | [▶ PilotBot · Zigzag3](assets/videos/pilotbot.mp4) |
| [![Парный полёт с дамми через полосы фриза](assets/images/flybot.jpg)](assets/videos/flybot.mp4) | [![Три дамми следуют за игроком](assets/images/sparbot.jpg)](assets/videos/sparbot.mp4) |
| [▶ FlyBot · полёт через фриз](assets/videos/flybot.mp4) | [▶ SparBot · три дамми](assets/videos/sparbot.mp4) |
| [![Сиреневые крылья Crystal и нимб](assets/images/visuals.jpg)](assets/videos/visuals.mp4) | [![Главное меню Maers Client в теме Lilac](assets/images/menu.jpg)](assets/images/menu.jpg) |
| [▶ Крылья, нимбы и ауры](assets/videos/visuals.mp4) | [Меню Maers · Lilac](assets/images/menu.jpg) |

На Zigzag бирюзовая линия показывает маршрут, который FentBot нашёл до старта. На Zigzag3 PilotBot выбирает движение прямо в тоннеле.

![ ](assets/banners/divider.svg)

## Что ещё умеет клиент

- **Avoid и Auto Unfreeze.** Прогнозируют движение у фриза. Avoid корректирует ход, а Auto Unfreeze ищет рикошет лазера для саморазморозки.
- **Aimbot и Trigger Bot.** AimMrx и MaersAim помогают с наведением. Trigger Bot проверяет дистанцию, движение цели и препятствия перед атакой.
- **TAS и Movement.** Можно записать последовательность действий, посмотреть её в TAS Preview HUD и воспроизвести. Для обычного движения есть Fast Stop, Auto Edge и Auto Aled.
- **Оформление.** 28 вариантов эффектов в семи категориях, свои текстуры оружия, контуры тайлов и регулируемое свечение Bloom.
- **Интерфейс.** Перемещаемые элементы HUD, виджет Now Playing, колесо на восемь команд, шесть тем и отдельные настройки FPS Boost.

[Открыть подробный каталог функций и управление](FEATURES.md)

<details>
<summary><strong>Меню Maers · Right Shift</strong></summary>

Во время игры нажми <kbd>Right Shift</kbd>. На снимке открыта главная вкладка с настройками полёта, движения, наведения и колеса команд.

Доступны темы Lilac, Glacier, Jade, Sakura, Amber и Silver. Язык подсказок можно переключать между русским и английским.

</details>

## Время прохождения карт

| Система | Карта | Время |
| :--- | :--- | ---: |
| PilotBot | Zigzag3 | 12,14 с |
| FentBot Max | Zigzag3 | 10,12 с |
| FentBot Max | Zigzag | 9,78 с |
| FentBot Max | Aip Gores | 1:19 |

<details>
<summary><strong>PilotBot на Zigzag3 · пять локальных заездов</strong></summary>

| Попытка | Время | Фризы до финиша |
| ---: | ---: | ---: |
| 1 | 12,24 с | 0 |
| 2 | 12,30 с | 0 |
| 3 | 12,46 с | 0 |
| 4 | 12,18 с | 0 |
| 5 | 12,14 с | 0 |

Фриз после пересечения финишной линии в эту таблицу не входит.

</details>

Это результаты отдельных тестов и прохождений. Версия карты, сборка клиента и условия на сервере влияют на время. Повторение результата на другой конфигурации не гарантировано. Видеофрагменты записаны отдельно от замеров.

![ ](assets/banners/divider.svg)

## Где следить за разработкой

**[Telegram · @maersclient_bot](https://t.me/maersclient_bot)** — официальный бот для перехода в закрытый канал. В канале выходят новости разработки, обновления и первые показы новых функций.

**[TikTok · @maersclient](https://www.tiktok.com/@maersclient)** — прохождения карт, демонстрации PilotBot и FentBot, игровые ролики и монтажи.

**[▶ Смотреть видео Maers Client на YouTube](https://www.youtube.com/watch?v=piLr9T7X-8Y)**

[Частые вопросы](FAQ.md) · [История изменений](CHANGELOG.md)

> Maers Client — независимый проект, не связанный с официальными разработчиками DDNet. Автоматизация может нарушать правила игровых серверов. В этом репозитории опубликованы только документация и демонстрационные материалы.
