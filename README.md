# Vesper Wallpaper Studio

Turn your Windows desktop into an interactive scene. An ASCII eye follows your pointer, clouds bring rain, and four tiny chicks run over when you click the grass. Vesper runs on its own and includes music, sound effects and optional themed cursors.

**Windows x64 · Version 1.2 · Portable · Closed source**

[**Download Vesper 1.2 for Windows (.exe)**](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/download/v1.2.0/Vesper-1.2.exe)  ·  [**Download the app and all themes (.zip)**](https://github.com/Fadi-ins/vesper-wallpaper-studio/releases/download/v1.2.0/Vesper-1.2-Portable-Windows-x64.zip)  ·  [Checksums](SHA256SUMS.txt)

The executable includes Bloodrush. Choose the ZIP for all four scenes. This repository distributes the compiled application and theme files. The application source is private.

![Vesper library with an Ember Vale sunset in the preview](Previews/Studio.png)

## Start in three steps

1. Extract the ZIP and launch **Vesper-1.2.exe** as a regular Windows user. The application is unsigned.
2. Drag the three files from **Themes** onto the Vesper window, or select **Import themes**. Click in the preview to try the interactions.
3. Select **Apply wallpaper**. Vesper minimizes to the taskbar. Keep it running, then reopen it and choose **Stop** to restore your desktop.

## Explore the themes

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

The screenshots come from Vesper's renderer with scripted interactions. The Windows build was cross-compiled and tested at the player level. Explorer integration, desktop playback and system cursor changes still need verification on Windows.
