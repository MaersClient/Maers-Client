<p align="center"><a href="README.md">🇷🇺 Главная</a> · <a href="#english">🇬🇧 English</a> · <a href="FEATURES.md">Функции</a></p>

# Maers Client — частые вопросы

### Что такое Maers Client?

Maers Client, или «Маерс клиент», — сторонний чит-клиент для DDNet. Он прогнозирует игровую физику, автоматизирует отдельные действия и позволяет менять внешний вид игры. Проект написан на C++ для Windows.

### Для какой игры создан Maers Client?

Для DDraceNetwork, сокращённо DDNet (ДДнет). Maers Client развивается независимо от официальных разработчиков игры.

### Какие функции есть в Maers Client?

Поиск и прохождение маршрутов, управление дамми, полёт в паре, помощь с прицеливанием (Aimbot), Trigger Bot, Avoid, лазерная саморазморозка, TAS, настраиваемый HUD и FPS Boost. В [каталоге](FEATURES.md) есть описание режимов, управления и всех 28 визуальных эффектов.

### Что такое FentBot?

Это система предварительного поиска пути от старта до финиша. FentBot перебирает варианты движения в симуляции, показывает найденный маршрут и может его воспроизвести. Качество поиска задают режимы Low, Mid и Max.

### Чем PilotBot отличается от FentBot?

FentBot сначала ищет маршрут. PilotBot начинает движение сразу и пересчитывает действия по ходу забега. Например, на диагоналях Zigzag3 он выбирает, где зацепиться, чтобы сохранить скорость и не задеть фриз.

### Что умеет SparBot?

Он управляет группой до трёх дамми. Они могут следовать за игроком, сражаться, проходить маршрут, удерживать территорию и двигаться к точке. SparBot распределяет между ними задачи спасения союзников и других дамми.

### Что такое FlyBot?

FlyBot управляет совместным полётом основного персонажа и дамми на открытых участках. Auto HammerFly синхронизирует хук и молоток, оставляя управление направлением игроку.

### Где следить за разработкой Maers Client?

В [официальном Telegram-канале через бота](https://t.me/maersclient_bot) публикуются новости и предварительные показы. Подтверждённые изменения собраны в [CHANGELOG.md](CHANGELOG.md).

### Есть ли официальный Telegram Maers Client?

Да. [@maersclient_bot](https://t.me/maersclient_bot) — официальный Telegram-бот для перехода в частный канал проекта.

### Где посмотреть демонстрации Maers Client?

[Смотреть видео Maers Client на YouTube](https://www.youtube.com/watch?v=piLr9T7X-8Y). В [TikTok @maersclient](https://www.tiktok.com/@maersclient) выходят игровые ролики и прохождения. В самом репозитории есть [маршрут FentBot Mid](assets/videos/fentbot-mid.mp4), [видео PilotBot](assets/videos/pilotbot.mp4), [демонстрация визуальных эффектов](assets/videos/visuals.mp4) и [снимок меню](assets/images/menu.jpg).

### Где скачать клиент или посмотреть исходники?

Репозиторий предназначен для презентации проекта. Исполняемых файлов, исходного кода клиента и ссылок на загрузку здесь нет.

### Можно ли использовать автоматизацию на любом сервере?

Правила зависят от сервера. Автоматизация может быть запрещена и привести к блокировке. Проверь правила конкретного сервера до подключения.

### Повторит ли бот время из таблицы?

В таблице приведены отдельные прохождения. Версия карты, сборка клиента и условия на сервере могут изменить результат.

## English

[English overview](README_EN.md) · [Feature catalog](FEATURES.md#english)

### What is Maers Client?

Maers Client is a third-party DDNet cheat client for Windows written in C++. It combines physics prediction, automation and visual customization.

### Which game is it for?

It is built for DDraceNetwork (DDNet). Maers Client is independent of the official DDNet developers.

### Which features are available?

Route search, live autopilot, dummy coordination, cooperative flight, Aimbot, Trigger Bot, Avoid, laser self-unfreezing, TAS, a custom HUD, FPS Boost and 28 visual effects. See the [complete feature list](FEATURES.md#english).

### What is FentBot?

FentBot simulates routes before a run. It offers Low, Mid and Max search quality, path visualization and playback.

### How does PilotBot differ from FentBot?

PilotBot moves immediately and makes decisions during the run. FentBot searches for a route before playback.

### What can SparBot do?

It coordinates up to three dummies. Dummies can follow a player, fight, race, hold an area or move to a point. They can rescue allies and each other.

### What is FlyBot?

FlyBot guides a pair of tees in open areas. Auto HammerFly synchronizes hooks and hammer strikes while the player steers.

### Where can I follow development?

The private Telegram channel carries updates and early previews. The [changelog](CHANGELOG.md#english) summarizes documented changes.

### Does Maers Client have an official Telegram account?

Yes. [@maersclient_bot](https://t.me/maersclient_bot) is the official bot for joining the private channel.

### Where can I see gameplay?

Watch [Maers Client on YouTube](https://www.youtube.com/watch?v=piLr9T7X-8Y) or see [TikTok @maersclient](https://www.tiktok.com/@maersclient), the [FentBot Mid route](assets/videos/fentbot-mid.mp4), the [PilotBot clip](assets/videos/pilotbot.mp4), the [visual showcase](assets/videos/visuals.mp4) and the [menu screenshot](assets/images/menu.jpg).

### Does the repository include a download or source code?

It contains documentation and demonstration media only. It does not distribute client binaries, source code or download links.

### Can I use automation on any server?

Server rules vary. Automation can violate those rules and lead to a ban. Check the rules of the server you want to join.

### Will my runs match the published times?

The times come from individual runs. The map version, client build and server conditions can change the outcome.
