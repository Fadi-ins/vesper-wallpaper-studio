# Vesper Wallpaper Studio

**Windows x64 · 1.8.7 · Portable · Closed source**

[**Download Vesper for Windows x64**](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/download/v1.8.7/Vesper-1.8.7-Windows-x64.zip) · [Release notes](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/tag/v1.8.7) · [SHA-256 checksums](SHA256SUMS.txt)

Extract the whole ZIP and run **Vesper.exe** as a regular user. Keep **Themes** beside it. A fresh installation includes 13 wallpapers. Older Bloodrush presets open the original built-in wallpaper. Close older versions before opening this build. Your saved library carries over.

## Original 4K images

Open **Discover** and choose a collection. Browse 1,661 originals from Wikimedia Commons, Poly Haven and Agundur. Vesper checks the listed resolution when it downloads the file. Availability depends on the source.

- **Use as wallpaper** applies a still image without adding effects.
- **Save original** keeps the unmodified JPG or PNG and a credit file in Pictures / Vesper.
- **Interactive** opens the 56 styles with motion and sound, including the seven Anime packs. No character files met the free 4K requirements for this release. Arts is unchanged.

![The eight collections and Arts](Previews/1.8.7/Collections.png)

## Performance

Direct3D 11 accelerates the desktop wallpaper, preview and Studio controls. The **GPU** or **CPU** indicator shows the renderer in use. For display issues, select **Use software rendering** from the tray menu. The software renderer uses AVX2 on supported processors.

Choose **Balanced** (15–30 fps), **Saver** (5–15 fps) or **Quality** (30–60 fps) in Studio or the tray. Balanced is the default. Vesper keeps the display at native resolution, reduces the frame rate when idle and pauses covered wallpapers. Saver pauses playback on battery.

## Get started

1. Choose a wallpaper, try clicking the preview, then select **Apply wallpaper**. Click an empty area of the desktop to interact.
2. Look for Vesper near the clock or under the taskbar's up arrow. Click the icon to reopen the studio. Right-click for pause, resume, stop, the last applied wallpaper or exit. Minimize keeps Vesper running. Closing the main window exits.
3. To bring back your wallpaper when you sign in, enable **Start with Windows**. This also enables **Restore on launch**. You can control either option separately. Both start off. **Stop** keeps playback off until you apply a wallpaper again.

### Add more wallpapers

Copy a `.vesper` file into **Themes** beside the player. Vesper checks the folder at startup and watches for changes. Allow up to a minute for the backup scan. It also accepts drag-and-drop and **Import themes**. Exact duplicates are skipped. Removing a packaged theme hides it from automatic discovery. Import it manually to bring it back.

Use **Software update** to check for a new Windows ZIP. The daily check can be switched off. [Earlier releases](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases) remain available.

## Iraq collection

| Defence | Intelligence |
| --- | --- |
| ![Defence](Previews/1.8.7/Iraq-Defence.jpg) | ![Intelligence](Previews/1.8.7/Iraq-Intelligence.jpg) |
| **Interior** | **ICTS** |
| ![Interior](Previews/1.8.7/Iraq-Interior.jpg) | ![ICTS](Previews/1.8.7/Iraq-ICTS.jpg) |

The four included scenes place الله to the right of the emblem and اكبر to the left. Each has a distinct cinematic score by [Kevin MacLeod](https://incompetech.com/), excerpted and looped under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See Notices.txt in the ZIP for track credits. These independent designs have no official affiliation.

## Prism Beat

| Bars | Halo | Wave |
| --- | --- | --- |
| ![Spectrum bars and reflections](Previews/Prism-Bars.png) | ![Radial visualizer](Previews/Prism-Halo.png) | ![Layered wave visualizer](Previews/Prism-Wave.png) |

[Download Prism Beat](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Prism-Beat.vesper). Use the style button or the tray menu to change the layout. Clicking the wallpaper changes the style and palette together. **Theme** uses the included music. Choose **PC audio** and then **Apply wallpaper**, or enable it from the tray, to follow apps playing through the default Windows output. Analysis runs locally in memory, uses no microphone and saves no recordings. Enable it again after restarting Vesper.

## More interactive scenes

| [Sentinel](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Sentinel.vesper) | [Midnight Fjord](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Midnight-Fjord.vesper) |
| --- | --- |
| ![Local monitoring tools in the upper right with illustrative readings](Previews/Sentinel.png) | ![Shooting stars above the fjord](Previews/Midnight-Fjord.jpg) |
| Click to switch between network and CPU or memory history. The preview uses sample readings. The player reads local counters and firewall status. It does not inspect packets or detect intrusions. | Click for shooting stars and lake ripples. |
| **[Matrix Rain](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Matrix-Rain.vesper)** | **[Iraq ICTS](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Iraq-ICTS.vesper)** |
| ![Falling green characters](Previews/Matrix-Rain.jpg) | ![Eagle emblem and a banner in Iraqi colors](Previews/Iraq-ICTS.jpg) |
| Move through falling characters. Click for a ripple and a new color. | Click for sparks and a different ring finish. |

## Earlier themes

| Bloodrush · Built in | [Peep Parade Mini](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Peep-Parade-Mini.vesper) |
| --- | --- |
| ![The animated ASCII eye](Previews/Bloodrush.png) | ![Chicks gathered in the garden](Previews/Peep-Parade-Mini.png) |
| Move the pointer and click the pupil five times to advance through four stages. Includes horror imagery, blood and sudden sounds. | Click a chick to change its costume. Click the grass to scatter crumbs and call the flock over. |
| **[Ember Vale](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Ember-Vale.vesper)** | **[Night Shift](https://github.com/Fadi-ins/vesper-wallpaper-studio/raw/refs/heads/main/Themes/Night-Shift.vesper)** |
| ![A shooting star above a moonlit lake](Previews/Ember-Vale.png) | ![A cat beside a retro monitor](Previews/Night-Shift.png) |
| Watch daylight change with your computer clock. Click clouds for rain and stars for meteors. | Switch between code, clock and build views in a darker workspace. Click the cat for hearts. |

## Display and audio

- Vesper uses the primary display’s current physical pixel dimensions and keeps your Windows pointer. Night Shift retains its pixel-art grid.
- Adjust **Music** and **Effects** independently or add your own sounds. In Bloodrush, **Voice + FX** controls voices and effects together. Bloodrush contains horror imagery and sudden sounds.

## Build status

The portable player is unsigned. The Windows x64 release passed 83 offline tests. A separate live test downloaded a preview and full original from each of the seven populated collections.

The ZIP includes the quick guide, theme guide and third-party notices. [Report a problem](https://github.com/Fadi-ins/vesper-wallpaper-studio/issues)

This repository contains public distribution files. Vesper's application source stays private.
