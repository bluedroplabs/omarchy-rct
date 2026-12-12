# RollerCoaster Tycoon for Omarchy

Watch the Red Dragon train dive over the midway while guests wander between rides. This [Omarchy](https://omarchy.org/) theme pairs four parks captured in [OpenRCT2](https://openrct2.io/) with dark teal windows, cream text and gold borders.

[![Red Dragon looping above the midway at Grand Valley Amusement Park](docs/red-dragon.gif)](backgrounds/1-red-dragon-live.mp4)

## Install

Run this in an Omarchy terminal to download and apply the theme.

```sh
omarchy theme install https://github.com/bluedroplabs/omarchy-rct.git
```

The download includes all eight wallpapers. You can use them without installing the games or OpenRCT2. Video playback requires an Omarchy setup with video wallpaper support. If you already have a theme in `~/.config/omarchy/themes/rct`, back up any local edits before installing.

- **Super + Ctrl + W** opens the wallpaper picker. Choose a **Live** entry for motion or its matching still for a quieter desktop.
- **Super + Ctrl + T** opens the theme picker. Look for **Rct** to return to this theme.

You can also run `omarchy theme set rct` to switch back or `omarchy theme bg next` to cycle backgrounds.

## Parks

| [Diamond Heights](backgrounds/2-diamond-heights.png) | [Six Flags Belgium](backgrounds/3-six-flags-belgium.png) | [Electric Fields](backgrounds/4-electric-fields.png) |
| :---: | :---: | :---: |
| [![Twin loops over the lake](docs/diamond-heights.webp)](backgrounds/2-diamond-heights.png) | [![Tornado, Loup-Garou and the Ferris wheel](docs/six-flags-belgium.webp)](backgrounds/3-six-flags-belgium.png) | [![The Electric Flyer over the midway](docs/electric-fields.webp)](backgrounds/4-electric-fields.png) |
| [26.8 s loop](backgrounds/2-diamond-heights-live.mp4) | [40.3 s loop](backgrounds/3-six-flags-belgium-live.mp4) | [34.2 s loop](backgrounds/4-electric-fields-live.mp4) |

The [Red Dragon still](backgrounds/1-red-dragon.png) and [29.6 s loop](backgrounds/1-red-dragon-live.mp4) show the park featured above. All four scenes come as a 2880 × 1920 PNG and a silent H.264 MP4 at 40 fps. A fixed camera keeps the scenery steady. Short fades blend guests and rides that move on different schedules.

<details>
<summary>Preview the terminal and window colors</summary>

![Omarchy theme preview with a dark teal terminal, cream text, gold border and the game palette](preview.png)

</details>

## Update

Pull changes from GitHub and reapply the theme.

```sh
git -C ~/.config/omarchy/themes/rct pull --ff-only
omarchy theme set rct
```

## Credits

Diamond Heights comes from *RollerCoaster Tycoon Deluxe* and Six Flags Belgium from *RollerCoaster Tycoon 2*. OpenRCT2's title sequence includes *Grand Valley Amusement Park* by **Ruminator** and *Electric Fields* by **BIGAL**.

This unofficial fan theme includes gameplay captures. The original game files and park saves are excluded.
