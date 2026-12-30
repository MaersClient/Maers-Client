<p align="center"><a href="README.md">🇷🇺 Главная</a> · <a href="#english">🇬🇧 English</a> · <a href="FEATURES.md">Функции</a></p>

# Maers Client — история изменений

Здесь собраны подтверждённые изменения клиента. Даты и номера релизов не присвоены.

## PilotBot · старт и движение на Zigzag3

- Убран предварительный расчёт всей карты перед первым движением. Теперь PilotBot начинает движение сразу и уточняет маршрут во время заезда.
- В узких диагональных проходах бот сравнивает варианты управления и старается пересечь обе границы тайла одновременно.
- Перед разгоном бот проверяет продолжение пути после выстрела. Обновлён выбор момента для экстренной разморозки лазером.
- Исправлена обработка финиша на серверах протокола 0.6. Это позволяет учитывать подтверждение сервера отдельно от прогноза клиента.

[Результаты пяти локальных заездов](README.md#время-прохождения-карт)

## PilotBot · управление оружием

Добавлены разгон гранатомётом, использование рикошетов дробовика, автоматический выбор доступного оружия и экстренная саморазморозка лазером.

## English

[English overview](README_EN.md) · [Features](FEATURES.md#english)

This log records confirmed changes without assigning release dates or version numbers.

### PilotBot · starting and steering on Zigzag3

- Removed the full-map calculation before the first move. PilotBot now starts immediately and updates the route during the run.
- Added steering comparisons to align tile crossings in narrow diagonal tunnels.
- Revised checks for a viable path after weapon boosts and the timing of emergency laser recovery.
- Fixed handling of finish messages on 0.6 servers so that the server result is distinct from client prediction.

[Five local runs](README_EN.md#map-times)

### PilotBot · weapon control

Added grenade boosts, shotgun ricochet boosts, automatic weapon selection and emergency laser self-unfreezing.
