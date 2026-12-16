# Vesper Wallpaper Studio

Interactive wallpapers for Windows, with original music, sound effects and optional themed cursors. Turn a photo into a moving scene, share it as one file or import a collection in a single drop.

**Windows x64 · 1.3.1 · Portable · Closed source**

| Download | What you get |
| --- | --- |
| [**Windows player**](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/download/v1.3.1/Vesper-1.3.1.exe) | The standalone app, the theme creator and the built-in Bloodrush wallpaper |
| [**All themes**](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/download/v1.3.1/Vesper-All-Themes.vesper) | Nine wallpapers plus two Bloodrush presets, in one drag-and-drop file |
| [**Just the five new themes**](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/download/v1.3.1/Vesper-Five.vesper) | Matrix Rain, Iraq ICTS, Midnight Fjord, Prism Beat and Sentinel |

## Get started

1. Close any older Vesper window. Run **Vesper-1.3.1.exe** as a regular Windows user. The portable build is unsigned.
2. Drag **one** of the two theme downloads onto Vesper, or select **Import themes**. The complete collection already includes the new five.
3. Pick a wallpaper, click its preview and choose **Apply wallpaper**. Vesper minimizes to the taskbar. Keep it running, then reopen it and choose **Stop** to restore your desktop.

**Upgrading from 1.2?** Your existing library carries over. The new five use scene types introduced in 1.3, so 1.2 rejects both combined packs. The new **Animate** button and layered exports require 1.3.1. [Previous release](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/tag/v1.2.0) · [Checksums](SHA256SUMS.txt)

## Create your own wallpaper

Drop a PNG or JPEG, click **Animate**, choose **Snow**, **Embers** or **Rain**, then **Export**. The saved file can be dropped into another copy of Vesper. Theme authors can also add sprites, motion paths, click responses, audio and cursors using the [layered theme guide](Creating-Themes.md).

## Five new scenes

| [Matrix Rain](Themes/Matrix-Rain.vesper) | [Iraq ICTS](Themes/Iraq-ICTS.vesper) |
| --- | --- |
| ![Falling green characters](Previews/Matrix-Rain.jpg) | ![Eagle emblem and a banner in Iraqi colors](Previews/Iraq-ICTS.jpg) |
| Move through the falling characters. Click for a ripple and a new color. | Click for sparks and a different ring finish. An independent tribute with no official affiliation. |
| **[Midnight Fjord](Themes/Midnight-Fjord.vesper)** | **[Prism Beat](Themes/Prism-Beat.vesper)** |
| ![Shooting stars above the fjord](Previews/Midnight-Fjord.jpg) | ![Vertical spectrum bars](Previews/Prism-Beat.jpg) |
| Click the sky for meteors and ripples in the lake. | Choose **PC audio** for the default speaker mix or **Theme** for the included music. Click to change colors. |
| **[Sentinel](Themes/Sentinel.vesper)** | **The Vesper library** |
| ![Sentinel displaying local resource use](Previews/Sentinel.jpg) | ![Previewing Prism Beat](Previews/Studio-13.jpg) |
| Switch between network and CPU / RAM history. See TCP statistics, uptime and active Windows Firewall profile settings. | The full collection includes both sizes of Peep Parade and the Torment and Inferno presets for Bloodrush. |

Prism Beat analyzes audio locally when you opt in. It does not use a microphone or save recordings. Sentinel reads local counters. It does not inspect packets or detect intrusions. Its preview uses Linux sample data, so the Windows Firewall reading is unavailable there.

## Earlier themes

| Bloodrush · Built in | [Peep Parade Mini](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Peep-Parade-Mini.vesper) |
| --- | --- |
| ![The animated ASCII eye](Previews/Bloodrush.png) | ![Chicks gathered in the garden](Previews/Peep-Parade-Mini.png) |
| Move the pointer and click the pupil five times to advance through four stages. Includes horror imagery, blood and sudden sounds. | Click a chick to change its costume. Click the grass to scatter crumbs and call the flock over. |
| **[Ember Vale](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Ember-Vale.vesper)** | **[Night Shift](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Night-Shift.vesper)** |
| ![A shooting star above a moonlit lake](Previews/Ember-Vale.png) | ![A cat beside a retro monitor](Previews/Night-Shift.png) |
| Watch daylight change with your computer clock. Click clouds for rain and stars for meteors. | Click the monitor to cycle through the editor, clock and simulated build. Click the cat for hearts. |

## Desktop controls

- Vesper uses the primary display's active resolution. It preserves the pixel-art style of each scene.
- Adjust **Music** and **Effects** separately. In Bloodrush, **Voice + FX** controls voices and sound effects together.
- **Cursor** temporarily changes the standard Windows arrow across apps. Switch it off before applying a theme to keep your current arrow. Stop or close Vesper normally to restore it.
- Import PNG, JPEG and GIF files, or use **Export** to share a theme as a `.vesper` file.

See the [quick guide](Start-Here.txt) for troubleshooting, the [third-party notices](Notices.txt) for bundled components and [Issues](https://github.com/Fadi-ins/vesper-wallpaper-studio/issues) to report problems. Include your Windows version, display scaling and the steps that led to the problem.

The previews use Vesper's renderer with scripted inputs. The Windows application was cross-compiled. Automated tests cover rendering, sound, controls and theme imports. Explorer integration, Windows audio capture, system metrics and cursor changes still need verification on Windows. This repository contains public theme files, documentation and previews. The application source stays private.
