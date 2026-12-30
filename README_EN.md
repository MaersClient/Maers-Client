<p align="center"><a href="README.md">🇷🇺 Русский</a> &nbsp; | &nbsp; <a href="README_EN.md">🇬🇧 English</a></p>

<p align="center"><img src="assets/banners/maers.svg" width="100%" alt="Maers Client · DDNet / DDraceNetwork"></p>

<p align="center">
  <img src="assets/banners/platform.svg" alt="Windows" height="25">
  <img src="assets/banners/language.svg" alt="C++" height="25">
  <img src="assets/banners/status-en.svg" alt="In development" height="25">
</p>

<p align="center"><a href="FEATURES.md#english">Features</a> · <a href="FAQ.md#english">FAQ</a> · <a href="CHANGELOG.md#english">Changelog</a> · <a href="https://t.me/maersclient_bot">Telegram</a> · <a href="https://www.tiktok.com/@maersclient">TikTok</a> · <a href="https://www.youtube.com/watch?v=piLr9T7X-8Y">YouTube</a></p>

# Maers Client for DDNet

**Maers Client** is a third-party **DDNet cheat client** for Windows, written in C++ and under active development. It combines automatic map runs, physics prediction, dummy control, tool-assisted speedruns and visual customization for **DDraceNetwork**.

## Four core bots

| System | What it does |
| :--- | :--- |
| **FentBot** · Route Solver | Searches for a path from start to finish before the run. Follow the search with the camera, inspect the route and play it back. |
| **PilotBot** · Real-Time Autopilot | Starts moving immediately. It times jumps, chooses hook points and evaluates weapon boosts while moving. If the tee drifts off course, it replans the next moves. |
| **SparBot** · Dummy Intelligence | Coordinates up to three dummies. They can follow a player, fight, hold an area and share rescue duties. |
| **FlyBot** · Cooperative Flight | Synchronizes hooks and hammer hits between two tees. Steer manually or let the pair fly toward the start and finish in open areas. |

## Gameplay clips

Select a frame to open a clip or view the full menu screenshot. All five clips are silent. The SparBot video is a selection of gameplay highlights.

| [![FentBot Mid route drawn in cyan on Zigzag](assets/images/fentbot-mid.jpg)](assets/videos/fentbot-mid.mp4) | [![PilotBot inside a diagonal tunnel on Zigzag3](assets/images/pilotbot.jpg)](assets/videos/pilotbot.mp4) |
| :--- | :--- |
| [▶ FentBot Mid · Zigzag](assets/videos/fentbot-mid.mp4) | [▶ PilotBot · Zigzag3](assets/videos/pilotbot.mp4) |
| [![Flying across freeze strips with a dummy](assets/images/flybot.jpg)](assets/videos/flybot.mp4) | [![Three dummies following the player](assets/images/sparbot.jpg)](assets/videos/sparbot.mp4) |
| [▶ FlyBot · crossing freeze strips](assets/videos/flybot.mp4) | [▶ SparBot · three dummies](assets/videos/sparbot.mp4) |
| [![Lilac Crystal wings and a halo](assets/images/visuals.jpg)](assets/videos/visuals.mp4) | [![Maers Client Main tab with the Lilac theme](assets/images/menu.jpg)](assets/images/menu.jpg) |
| [▶ Wings, halos and auras](assets/videos/visuals.mp4) | [Maers menu · Lilac](assets/images/menu.jpg) |

On Zigzag, the cyan line shows the path FentBot found before playback. On Zigzag3, PilotBot decides how to steer as it moves through the tunnel.

![ ](assets/banners/divider.svg)

## More tools

- **Avoid and Auto Unfreeze.** Avoid predicts movement near freeze tiles and adjusts the tee’s path. Auto Unfreeze looks for a laser bounce that can free the tee.
- **Aimbot and Trigger Bot.** AimMrx and MaersAim assist with aiming. Trigger Bot checks range, target movement and obstacles before attacking.
- **TAS and Movement.** Record inputs, inspect a sequence in the TAS Preview HUD and play it back. Movement tools include Fast Stop, Auto Edge and Auto Aled.
- **Visuals.** Pick from 28 effects in seven categories, customize weapon textures and tile outlines, and adjust bloom.
- **Interface.** Move HUD elements, display the current track, assign eight wheel commands and choose from six themes. FPS Boost controls are independent.

[Explore the full feature catalog and controls](FEATURES.md#english)

<details>
<summary><strong>Maers menu · Right Shift</strong></summary>

Press <kbd>Right Shift</kbd> in game. The Main tab brings together flight, movement, aiming and bind wheel settings.

Themes include Lilac, Glacier, Jade, Sakura, Amber and Silver. Tooltips are available in English and Russian.

</details>

## Map times

| System | Map | Time |
| :--- | :--- | ---: |
| PilotBot | Zigzag3 | 12.14 s |
| FentBot Max | Zigzag3 | 10.12 s |
| FentBot Max | Zigzag | 9.78 s |
| FentBot Max | Aip Gores | 1:19 |

<details>
<summary><strong>PilotBot on Zigzag3 · five local runs</strong></summary>

| Run | Time | Freezes before finish |
| ---: | ---: | ---: |
| 1 | 12.24 s | 0 |
| 2 | 12.30 s | 0 |
| 3 | 12.46 s | 0 |
| 4 | 12.18 s | 0 |
| 5 | 12.14 s | 0 |

Freezes after crossing the finish line are excluded.

</details>

These are individual test results and runs. Times depend on the map version, client build and server conditions. Results on other configurations may vary. The clips were recorded separately from these timed runs.

![ ](assets/banners/divider.svg)

## Follow development

**[Telegram · @maersclient_bot](https://t.me/maersclient_bot)** is the official bot for joining the private project channel. The channel covers development news, updates and early previews.

**[TikTok · @maersclient](https://www.tiktok.com/@maersclient)** features map runs, PilotBot and FentBot demonstrations, gameplay clips and edits.

**[▶ Watch Maers Client on YouTube](https://www.youtube.com/watch?v=piLr9T7X-8Y)**

[Frequently asked questions](FAQ.md#english) · [Changelog](CHANGELOG.md#english)

> Maers Client is an independent project with no affiliation to the official DDNet developers. Automation may violate server rules. This repository contains documentation and demonstration media only.
