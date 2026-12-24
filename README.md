# Stahlhölle

![Windows](https://img.shields.io/badge/Windows-x64-0078D6)
![Vulkan](https://img.shields.io/badge/Vulkan-ray%20tracing-AC162C?logo=vulkan&logoColor=white)
[![Support on GitHub Sponsors](https://img.shields.io/github/sponsors/makarov-mm?style=flat&logo=github)](https://github.com/sponsors/makarov-mm)

Stahlhölle is a fast-paced first-person shooter with real-time ray tracing. Fight your way from the flooded Intake to the Citadel across nine levels. Each new campaign reshuffles the layout. Find the key, defeat the portal guards and step through the rift.

**[⬇ Download the latest version](https://github.com/makarov-mm/stahlhoelle-public/releases/latest)**

Browse the source code for the [original C++ game](https://github.com/makarov-mm/stahlhoelle) or the [Rattle port](https://github.com/makarov-mm/stahlhoelle-rattle).

![The turbine and flooded walkway in Intake](screenshots/intake.png)

| Incubation lab | Glacier |
| --- | --- |
| ![Two specimens suspended in illuminated tanks](screenshots/incubation.png) | ![Ice formations around the landing in Glacier](screenshots/glacier.png) |
| **Inferno** | **Citadel** |
| ![The entrance to Inferno beneath a stone arch](screenshots/inferno.png) | ![Citadel gameplay with the map and current objective visible](screenshots/citadel.png) |

## Features

- **Campaign:** nine levels, 335 rooms and 1,020 enemies, with four difficulty settings from Easy to Hell
- **New layouts every time:** each level is a generated four-storey complex with branches, shortcuts and lifts
- **Eight weapon slots:** from an axe and shotguns to a rocket launcher and the Thunderbolt
- **Real-time ray tracing:** Live RT for play, or Path Trace for the best image
- **Works without an RT card:** a compute-based ray tracer takes over on other GPUs
- **Photo mode:** free camera, focus, aperture and zoom
- **Eight languages:** English, Russian, German, French, Italian, Spanish, Ukrainian and Polish
- **Fully offline:** no account needed

## Install and play

1. Open the [latest release](https://github.com/makarov-mm/stahlhoelle-public/releases/latest) and download `Stahlhoelle-Windows-x64.zip`. Ignore the "Source code" archives, which do not contain the game.
2. Extract the whole archive to a folder.
3. Run `Stahlhoelle.exe`.

The game is not code-signed, so Windows SmartScreen may show a warning.

To uninstall, delete the folder. Saves and settings are kept separately in `%LOCALAPPDATA%\Stahlhoelle`.

## System requirements

| | |
| --- | --- |
| System | 64-bit Windows |
| Graphics | GPU with Vulkan 1.1 support and an up-to-date driver |
| Recommended | GPU with hardware ray tracing. High model detail is on by default with 8 GB of video memory or more |

## Controls

| Key | Action |
| --- | --- |
| WASD | Move, climb ladders |
| Shift | Walk quietly |
| Space | Jump |
| Mouse, left button | Aim, attack |
| 1–8, mouse wheel | Select weapon |
| Q | Previous weapon |
| E | Use |
| Tab (hold) | Level map |
| F6 / F9 | Quick save / quick load (campaign) |
| F2 | Switch Live RT / Path Trace |
| F5 | Photo mode |
| F11 or Alt+Enter | Full screen |
| Esc | Menu |

Main actions can be reassigned under **Controls**. XInput controllers are supported.

## Game modes

| Mode | Goal |
| --- | --- |
| Campaign | Fight through all nine levels, keeping your equipment |
| Survival | Hold out against waves and spend credits between them |
| Blackout | Restart three generators in the dark |
| Expedition | Clear floors and choose a perk after each one |
| Daily Challenge | One level with a special rule, the same for everyone that day |
| Boss Rush | Five boss encounters with limited supplies |
| Extraction | Collect samples and get out within twelve minutes |
| Infection | Survive three minutes, or infect the whole crew |
| Deathmatch | Fight up to five bots on any of the nine levels |

## Troubleshooting

- **The game does not start:** update your graphics driver and make sure the whole archive is extracted.
- **Low frame rate:** in **Settings**, use Live RT, lower the render scale to 67% or 50%, and set model detail to Low.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/makarov-mm/stahlhoelle-public/issues). For bugs, please include the game version, your GPU and driver version, and what happened just before the problem.

## Content warning

The game contains violence, blood, dismemberment and horror imagery.

## Credits

Created by Mykhailo Makarov ([GitHub](https://github.com/makarov-mm), [LinkedIn](https://www.linkedin.com/in/makarov-mm/)).

Music, most sound effects and some wall textures come from [LibreQuake](https://github.com/lavenderdotpet/LibreQuake), including contributions from Freedoom and Blasphemer. Music is by MarkieMusic, Immorpher and Futuretime23 / Ivo Malfa. These projects do not endorse this game.

Full licence texts and credits are included in the download, in the `assets` folder. Start with `NOTICES.txt`.
