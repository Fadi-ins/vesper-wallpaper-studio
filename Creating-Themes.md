# Creating a Vesper theme

## Add a theme in Vesper 1.4

Place a .vesper file directly in the **Themes** folder beside **Vesper.exe**.
The player scans on launch and checks for additions about every five seconds.
You can also drag a file into the window or choose **Import themes**. Vesper
keeps its own validated copy. The original stays in place. Removing a bundled
theme in Vesper hides it from future scans. Drag it in again to bring it back.

Theme files contain data only. They cannot change sign-in settings or turn on
PC audio. Use original or licensed artwork, a seamless soundtrack, a distinct
click sound and a cursor. Test wide and portrait layouts and both audio toggles.
The three Iraq themes use the existing 1.3.1 layers format.

## Make a wallpaper from a picture

1. Open Vesper 1.3.1 or later and drag a PNG or JPEG into the window.
2. Select the picture and press **Animate**. Choose **Snow**, **Embers** or **Rain**. Each style includes a cursor, a soundtrack and a click effect.
3. Click the preview to try it. Turn Music, Effects or Cursor off if you prefer.
4. Press **Export**, give the file a new name, and save it outside the managed library. The exported theme is added to the library automatically when space is available. The original photo stays in the list.
5. Share that single `.vesper` file. On a second PC, drag it into Vesper 1.3.1 or later and choose **Apply wallpaper**.

Layered wallpapers fill the display by cropping the background around its center. A photo's original bytes are included in the pack. Remove private image metadata before sharing. GIFs can also be imported and exported as animated images.

## Design custom motion

The rest of this guide is optional. Artists who make packs by hand can reuse Vesper's rendering and interaction features without rebuilding the app. These packs contain data only. Vesper does not execute code from a theme. A brand-new rendering capability still requires a player update.

Start with an exported layered file. It is a UTF-8 JSON document with a version number of 1 and a themes array. A layered entry has a name, the kind `layers`, a base64-encoded background in `data` and a `layers` object. Keep the original background data and replace only the value of `layers` with the following example. It adds a floating light and a ring that expands from the last click.

```json
{
  "weather": "embers",
  "density": 100,
  "speed": 0.8,
  "objects": [
    {
      "shape": "light",
      "seconds": 8,
      "parallax": 0.05,
      "beat": 0.25,
      "keys": [[0.28,0.55,0.18,0.45],[0.72,0.36,0.24,0.65],[0.28,0.55,0.18,0.45]]
    },
    {
      "shape": "ring",
      "anchor": "click",
      "seconds": 1.1,
      "keys": [[0,0,0.02,1],[0,0,0.4,0]]
    }
  ]
}
```

Save under a different name, then import it. If you want a different title in your library, edit the entry's name too.

| Setting | Accepted data |
| --- | --- |
| weather | snow, embers, rain or clear |
| density, speed | 0–400 particles and a speed multiplier of 0.05–5 |
| accent | Optional decimal RGB value from 0 to 16777215 |
| objects | Up to 24 objects, drawn in list order |
| shape | light, star, ring or sprite. Each sprite requires a base64 PNG in its png property. Maximum 1024 pixels per side and six million total sprite pixels. |
| anchor | loop uses screen coordinates. pointer uses offsets from the pointer. click uses offsets from the most recent click and plays once. |
| seconds | 0.2–3600 seconds for one pass through the keys |
| keys | 1–128 evenly spaced frames. Each has horizontal position, vertical position, size relative to the shorter screen edge and opacity. Coordinates range from −2 to 3. The screen runs from 0 to 1. Size ranges from 0 to 0.6 and opacity from 0 to 1. Repeat the first key at the end for a seamless loop. |
| parallax, beat | Optional pointer displacement from −1 to 1 and bass response from 0 to 1 |
| color | Optional decimal RGB value for a light, star or ring |
| cursor_png | Optional base64-encoded 64 × 64 transparent PNG with a visible arrow. Place the tip near pixel 3,3. |
| music_pcm, effect_pcm | Optional base64-encoded raw audio, mono signed 16-bit little-endian at 22050 Hz, without a WAV header. Up to 180 seconds of looping music and 8 seconds of click audio. |

Keep each pack within 32 MiB including base64 data, with at most 16 entries. Individual background files are limited to 22 MiB, 8192 pixels per side and 36 million pixels in total. A library holds up to 128 imported entries. Unsupported fields and broken images cause the pack to be rejected before installation.
