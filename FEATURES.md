<p align="center"><a href="README.md">🇷🇺 Главная</a> · <a href="#english">🇬🇧 English</a> · <a href="FAQ.md">FAQ</a></p>

# Возможности Maers Client

Во время игры меню открывается клавишей <kbd>Right Shift</kbd>. Дамми в этом руководстве — дополнительный персонаж, подключённый из того же клиента. Фриз — участок карты, на котором персонаж временно теряет управление.

## FentBot · поиск маршрута

FentBot моделирует физику DDNet до начала заезда. Он перебирает варианты движения от старта до финиша, сравнивает траектории и подбирает моменты для прыжков и зацепов с учётом инерции. Один из сценариев применения — сложные карты Gores с узкими проходами.

| Качество | Когда выбрать |
| --- | --- |
| Low | Для первого поиска с небольшим объёмом расчётов. |
| Mid | Когда нужно посмотреть найденный путь, не дожидаясь полной оптимизации Max. |
| Max | Когда можно выделить больше времени на поиск быстрого прохождения. |

В интерфейсе виден прогресс поиска. В Max камера может следовать за расчётом. Поиск можно остановить, а найденный маршрут — рассмотреть на карте и воспроизвести с автоматическим управлением прицелом.

## PilotBot · управление в реальном времени

PilotBot начинает движение с первой команды. На узких диагоналях он планирует до **112 тиков** движения вперёд и сверяет ожидаемую позицию с фактической. Если траектория меняется, автопилот заново выбирает направление, прыжок и точку зацепа. Прицел следует за выбранным действием.

<details>
<summary><strong>Оружие, разгон и разморозка</strong></summary>

| Режим | Действие |
| --- | --- |
| Grenade Boost | Использует взрыв для разгона. Перед выстрелом оценивает путь после отдачи и возможность выйти из поворота. |
| Shotgun Boost | Рассчитывает ускорение от рикошета дробовика. |
| Auto Weapon Selection | Выбирает доступное оружие с учётом включённых режимов. |
| Laser Unfreeze | В экстренной ситуации ищет отражение, которое позволит разморозить персонажа. |

На Zigzag3 в серии из пяти локальных заездов PilotBot использовал гранатомёт и дробовик до входа в тоннель. Лазер не понадобился. Эти заезды не показывают, сколько времени можно выиграть выстрелом внутри тоннеля.

</details>

## SparBot · управление дамми

SparBot управляет одновременно **до трёх дамми**. При выборе движения он прогнозирует положение других игроков и согласует действия группы, чтобы дамми меньше мешали друг другу.

| Режим | Задача |
| --- | --- |
| Fight | Вести бой с выбранной целью. |
| Follow | Следовать за указанным игроком. |
| Race | Двигаться по маршруту карты. |
| Home | Удерживать территорию в заданном радиусе и возвращаться к домашней точке. |
| Go To Position | Переместиться в выбранную точку. |

Цель можно выбрать из списка игроков или поручить выбор боту. Система **Team** исключает союзников из целей для атаки. Если кто-то попал во фриз, SparBot распределяет задачи спасения. Дамми могут помогать союзникам и друг другу. Интерфейс показывает состояние бота, а таймер задаёт задержку автоматического возрождения.

## FlyBot · полёт в паре

**Auto HammerFly** согласует хук и удары молотком между основным персонажем и дамми. Пара может набирать горизонтальную скорость, удерживать высоту, пересекать одиночную полосу фриза и стабилизироваться после разморозки.

| Управление | Действие |
| --- | --- |
| <kbd>W</kbd> / <kbd>S</kbd> | Подъём / спуск |
| <kbd>A</kbd> / <kbd>D</kbd> | Полёт влево / вправо |
| Отпустить <kbd>W</kbd> и <kbd>S</kbd> | Удержание высоты |
| <kbd>Space</kbd> | Остановка |

В автоматическом режиме **FlyBot** направляет пару к старту и финишу на подходящих открытых участках.

![Меню Maers Client с настройками полёта и движения](assets/images/menu.jpg)

## Движение и автоматизация

<details>
<summary><strong>Avoid · прогнозирование фриза</strong></summary>

- **Avoid Freeze** прогнозирует движение персонажа и корректирует направление около опасных тайлов. **Avoid Jump** добавляет автоматические прыжки.
- **Avoid Extra** включает Smart Hook и Hook Assist. Глубина прогноза регулируется.
- **Blatant** объединяет Player Prediction, Hook Prediction, Direction Correction, Horizontal Avoid и Freeze Reset. Можно задать минимальную и максимальную глубину симуляции, угол обзора и дистанцию до союзников. В расчёте учитывается скорость персонажа.
- **Auto Unfreeze** прогнозирует положение персонажа и рассчитывает возврат лазерного луча после отражения. Настраиваются угол поиска (FOV), количество направлений и глубина прогноза.

</details>

<details>
<summary><strong>Aimbot · AimMrx, MaersAim и Trigger Bot</strong></summary>

**AimMrx** сохраняет свободное управление собственным прицелом и отдельно корректирует направление хука. Система прогнозирует движение цели и рассчитывает перехват. Можно менять плавность, угол обзора и дальность, а также выбрать целью своего дамми.

**MaersAim** поддерживает автоматический выбор цели и выбор игрока по ID. В настройках доступны Predict Aim, радиус поиска и угол обзора.

**Trigger Bot** запускает атаку, когда цель соответствует заданным условиям. Он проверяет дистанцию, угол обзора, фильтры целей и препятствия, а также учитывает движение цели.

</details>

<details>
<summary><strong>TAS · запись, предпросмотр и воспроизведение</strong></summary>

Ordinary TAS записывает игровые команды. Detached TAS позволяет начать отдельную запись с текущей позиции персонажа. Последовательность можно сохранить в файл, загрузить и воспроизвести. Скорость отдельной записи и скорость предпросмотра регулируются независимо. Для просмотра есть отдельное окно TAS Preview HUD.

</details>

<details>
<summary><strong>Movement · остановка, помощь напарнику и вращение</strong></summary>

**Fast Stop** помогает затормозить после отпускания клавиши движения. **Auto Edge** останавливает персонажа у края платформы. **Auto Aled** помогает ударить молотком замороженного напарника через одиночную полосу фриза. **Rotating** вращает прицел с выбранной скоростью, а **Rotating Unlock** позволяет управлять направлением при вращении.

</details>

## Визуальные эффекты

[![Анимированные крылья и нимб Maers Client](assets/images/visuals.jpg)](assets/videos/visuals.mp4)

Семь категорий по четыре варианта дают **28 эффектов**. Для эффектов можно менять цвет, размер и прозрачность, а для отдельных анимаций — длительность. За свечение отвечает GPU-постобработка Bloom с настройками интенсивности и радиуса.

| Категория | Варианты |
| :--- | :--- |
| Wings | Dragon · Butterfly · Angel · Crystal |
| Halo | Radiance · Orbits · Crown · Eclipse |
| Aura | Glow · Orbit · Flame · Runes |
| Hook Chain | Lightning · Helix · Laser · Links |
| Double Jump | Ring · Sparks · Ripples · Petals |
| Pet | Cat · Rabbit · Bat · Robot |
| Trail | Ribbon · Comet · Spectrum · Neon |

Доступны пользовательские текстуры оружия и линия прогнозируемой траектории. Для контуров **Solid, Freeze, Kill, Teleport и Unfreeze** можно выбрать отдельные цвета, толщину и прозрачность.

## Интерфейс и производительность

- **Custom HUD.** Перемещаемые элементы показывают здоровье, броню, время прохождения, скорость, счёт, рекорды, часы, режим наблюдения и активные функции.
- **Now Playing HUD.** Виджет показывает название трека, исполнителя и обложку альбома.
- **Оформление.** Темы Lilac, Glacier, Jade, Sakura, Amber и Silver, пользовательские шрифты, знак Maers и Creator Badge. У анимированного фона Liquid Graphite регулируются скорость и яркость.
- **Управление.** Bind Wheel вмещает восемь команд. Есть горячие клавиши, консоль, сохранение настроек и общий переключатель Master Switch. Подсказки доступны на русском и английском.
- **FPS Boost.** Количество частиц, детализация карты и декоративные элементы фона регулируются отдельно.

[К результатам тестов](README.md#время-прохождения-карт) · [Частые вопросы](FAQ.md) · [История изменений](CHANGELOG.md)

![ ](assets/banners/divider.svg)

## English

[Overview](README_EN.md) · [FAQ](FAQ.md#english) · [Changelog](CHANGELOG.md#english)

Open the Maers menu with <kbd>Right Shift</kbd> during a game. A dummy is an additional tee connected through the same client. Freeze tiles temporarily take away control of the tee.

### FentBot · Route Solver

FentBot simulates DDNet physics before a run. It compares paths from start to finish and optimizes hooks, jumps and momentum on maps including Gores courses. **Low** is for a quick first search, **Mid** balances search time and route quality, and **Max** spends more time optimizing the route. You can monitor progress, follow a Max search with the camera, stop the search, inspect the path and play it back with automatic aiming.

### PilotBot · Real-Time Autopilot

PilotBot moves on the first input. In narrow diagonal passages, it plans up to **112 ticks** ahead. It compares the expected and actual positions, then revises steering, aim, jumps and hook timing when the tee drifts off course.

**Grenade Boost** uses explosive force to accelerate. **Shotgun Boost** uses ricochets. PilotBot checks the path after a shot before committing to it. **Auto Weapon Selection** chooses an available weapon for an enabled boost. **Laser Unfreeze** looks for a self-hit when recovery is possible.

In the five local Zigzag3 runs, the grenade and shotgun boosts happened before the tunnel. PilotBot did not need the laser. Those runs do not establish whether firing inside the tunnel saves time.

### SparBot · Dummy Intelligence

SparBot coordinates up to three dummies, predicts nearby movement and tries to keep the dummies from blocking each other. **Fight** engages a target, **Follow** tracks a player, **Race** follows a route, **Home** holds a configurable area and returns to it, and **Go To Position** sends a dummy to a point.

Choose a player from a list or let the bot pick. Team excludes allies from attacks. SparBot assigns rescues so dummies can help allies and each other. A status display and an adjustable respawn timer are available.

### FlyBot · Cooperative Flight

Auto HammerFly synchronizes hooks and hammer strikes between the main tee and a dummy. They can build horizontal speed, cross a single freeze strip and stabilize after unfreezing. Press **W/S** to climb or descend and **A/D** to steer. Release W and S to hover. **Space** stops the flight. FlyBot can guide the pair toward the start and finish in suitable open areas.

### Movement and automation

- **Avoid Freeze** predicts hazards and adjusts direction. Avoid Jump adds automatic jumps. **Avoid Extra** includes Smart Hook, Hook Assist and adjustable prediction depth.
- **Blatant** combines Player Prediction, Hook Prediction, Direction Correction, Horizontal Avoid and Freeze Reset. Controls include minimum and maximum simulation depth, field of view (FOV) and distance to allies. It accounts for the tee’s speed.
- **Auto Unfreeze** predicts where the tee will be when a laser bounces back. Adjust the search direction count, FOV and lookahead.
- **AimMrx** adjusts the hook while leaving the player’s own cursor free. It supports target prediction, interception, smoothing, range, FOV and targeting your own dummy. **MaersAim** offers automatic or ID-based target selection, Predict Aim, search radius and FOV.
- **Trigger Bot** checks target filters, obstacles, movement, distance and FOV before attacking.
- **TAS** supports Ordinary TAS and Detached TAS. Start a separate recording at the current position, save and load inputs, and replay a route. Detached recording and preview have separate speed controls. TAS Preview HUD provides a dedicated preview window.
- **Movement** includes Fast Stop for braking, Auto Edge for platform edges and Auto Aled for helping a frozen partner across one freeze strip. Rotating offers adjustable spin speed and Rotating Unlock lets you control aim while spinning.

### Visuals and interface

Choose from **28 effects** across seven categories. Effects support color, size and opacity controls, with duration settings for selected animations. GPU bloom has adjustable strength and radius.

| Category | Styles |
| :--- | :--- |
| Wings | Dragon · Butterfly · Angel · Crystal |
| Halo | Radiance · Orbits · Crown · Eclipse |
| Aura | Glow · Orbit · Flame · Runes |
| Hook Chain | Lightning · Helix · Laser · Links |
| Double Jump | Ring · Sparks · Ripples · Petals |
| Pet | Cat · Rabbit · Bat · Robot |
| Trail | Ribbon · Comet · Spectrum · Neon |

- **Map visuals.** Custom weapon textures, predicted movement paths and outlines for Solid, Freeze, Kill, Teleport and Unfreeze tiles. Adjust colors, thickness and opacity.
- **Custom HUD.** Move health, armor, timer, movement, score, records, clock, spectator and active feature indicators. Now Playing HUD displays the track, artist and album artwork.
- **Appearance.** Choose Lilac, Glacier, Jade, Sakura, Amber or Silver. Set custom fonts, adjust the speed and brightness of Liquid Graphite, and display the Maers mark and Creator Badge.
- **Controls.** An eight-command Bind Wheel, hotkeys, console commands, saved preferences, a Master Switch and tooltips in English and Russian.
- **FPS Boost.** Adjust particles, map detail and background decorations independently.

[Back to Maers Client](README_EN.md)
