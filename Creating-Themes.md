# Creating a Vesper theme

## Live scenery in 1.9.0

A Live wallpaper is a version 1 layers pack. Keep the original photograph in
`data` and any lettering in a sprite. This example shows a complete `layers`
value for a photo with open sky at the star's position. Keep the audio and
other objects from your own pack when adapting it.

```json
{
  "weather": "clear",
  "density": 120,
  "place": {"lat": 33.32845, "lon": 44.40035},
  "grade": {
    "dawn":  {"color": 16763086, "strength": 0.53, "brightness": 0.87},
    "day":   {"color": 16777215, "strength": 0.0,  "brightness": 1.0},
    "dusk":  {"color": 16749660, "strength": 0.74, "brightness": 0.895},
    "night": {"color": 3635955,  "strength": 0.83, "brightness": 0.54}
  },
  "objects": [
    {
      "shape": "star",
      "seconds": 11,
      "color": 15661055,
      "keys": [[0.45,0.10,0.008,0.35],[0.45,0.10,0.008,0.72],[0.45,0.10,0.008,0.35]],
      "when": {"phase": ["night"], "weather": ["clear"]}
    }
  ]
}
```

- Use public scene coordinates only. Latitude runs from −90 to 90, longitude
  from −180 to 180. East and north are positive. Vesper calculates the sun
  using UTC. Night falls below −6°, day starts above +6°, and the intervening
  band is dawn while rising or dusk while setting.
- Optional `grade` needs `place` and all four phases. Use decimal RGB from 0
  to 16777215, strength from 0 to 1 and brightness from 0 to 2. Strength 0
  with brightness 1 preserves the photograph. The filter changes smoothly
  through the horizon. Objects and lettering keep their original colors.
- Any object may have a `when` filter. Missing filters match everything.
  Provide one to four choices per list. Choices within a list are alternatives.
  Both lists must match when supplied together. Phase filters require a
  place. Weather choices are clear, rain, snow and dust. Embers remains a
  static visual style for older themes.
- Define only static weather in the pack. Users opt into online weather
  in Studio. The data format has no switch, URL or executable field for it.
  The app uses snow first, then rain or showers, then dust at or above
  200 µg/m³, then clear. A request failure restores the pack setting.
  A visible scene shares its 30-minute result with other views of the same
  point. Paused and covered views do not poll.
- A clear scene with zero density and a click sprite keeps its loops aligned
  with the cropped photograph even while weather changes. A live override
  supplies its own precipitation density when the static density is zero.
  Check the full motion path and glow radius in portrait and ultrawide views.
- In Studio, cycle the phase and weather buttons. The step buttons move
  15 minutes on today's UTC clock. Apply and restore keep a fixed phase or
  UTC time and the weather selection. Choose Now for real solar time and
  Auto for live or static weather. These choices stay out of exported packs.
  To distribute a new pack, use a new filename and catalog slug with
  `minimum` set to `1.9.0`. Earlier versions reject the new fields.

## 4K originals in 1.8.7

Open a collection in Discover. Save original downloads the source image
and its credit file to Pictures / Vesper. Use as wallpaper displays it as
a still, keeping its original colors and pixels. Vesper scales the display
to the monitor. Choose Interactive to open the style tools below.
Retain the credit file and check the linked license before sharing.

## Open 4K collections in 1.8.6

Use Discover and choose a style. Check the original credit, preview
the movement and sound, then choose Create interactive theme. Every
image has enough pixels for a 3840 × 2160 crop. The render may include
colour grading, illustrations, lighting or a textured organizer layout.
Organizer labels are visual guides. Arrange Windows icons manually.

Keep the credits and original license with exported scenes. A CC BY-SA
adaptation must keep its share-alike terms. Images and recordings have
separate credits. The gallery grants no rights to app code or trademarks.

## Personal sounds in 1.8.5

Open **Sounds** or press **Ctrl+M** to try a local background loop or
click on a selected theme. Vesper remembers each choice locally. Use
**My sounds** to restore either original. These settings are private
and excluded from exported files. For distributable recordings, supply
licensed audio in the pack fields documented below.

## Clicks in 1.8.4

Use a brief real sound for a drawing or natural scene. For digital art,
futuristic graphics and monochrome designs, use a matching digital cue.
Type “neon”, “digital art” or “monochrome” in AI Creator to select one.
Vesper mixes these cues in 32-bit float and recognizes the companion
16-bit PCM copies in portable v1 packs. Unrecognized PCM plays at a
limited level for up to one second. Bloodrush uses its own original mixer.

## Render from a photograph in 1.8

Open **Discover → 4K libraries**, choose a title and try **Play preview**.
Use **Create interactive theme** to retrieve and check the original.
For your own photograph, choose **AI Creator → Render 4K from photo**
after picking the image. A hint such as “forest” or “coast” is optional.
Both routes run the same photo analysis on the PC. The finished background
is 3840 × 2160. For smaller photos use **Create locally** at the original
size or **Send to Gemini + 4K** for an upscaled background.

The photo renderer uses recorded music and effects from Freesound under CC0.
**Credits** reads the attribution from a JPEG comment inside the portable
theme. Retain the attribution and original license when sharing. For a
CC BY-SA photograph, publish the adapted theme under the same license.
See **Notices.txt** for the terms and the complete recording list.

## Build a wallpaper from open-access art in Vesper 1.7

Choose **Discover → Arts → All artworks**, then select an artwork. **Play preview**
uses the smaller image to run the animation, music and click effects.
Choose **Create interactive theme** to fetch the 4K image and build the
portable theme on your PC. Use **Export** to save the full version. The
pack includes the artwork, motion, recorded ambience and interaction
audio. Keep the title and NGA object number so the source is easy to find.
Credit the artist and the National Gallery of Art, Washington, when sharing.
See [Open access at the National Gallery](https://www.nga.gov/artworks/free-images-and-open-access).

## Add a theme in Vesper

Place a .vesper file directly in the **Themes** folder beside **Vesper.exe**.
The player scans on launch and watches for additions with a one-minute backup scan.
You can also drag a file into the window or choose **Import themes**. Vesper
keeps its own validated copy. The original stays in place. Removing a bundled
theme in Vesper hides it from future scans. Drag it in again to bring it back.

Theme files contain data only. They cannot change sign-in settings or turn on
PC audio. Use original or licensed artwork, a looping recording and a
subtle, licensed click sound. Retain the original credits and license.
Set `"cursor": false` and omit `cursor_png`. Vesper ignores legacy cursor
art. Test wide and portrait layouts and both audio toggles.
The three Iraq themes use the existing 1.3.1 layers format.

## Discover and create

Use **Discover → Arts → Nature themes** to find the GitHub landscape packs.
In 1.7.1 a Layers design with `weather` set to `clear`, `density` set to
zero and a click-anchored sprite takes full control of click animation.
Loop positions follow the background crop. Pointer and click positions
follow the screen. Earlier players may add their built-in spark effect.

Choose **Set up Gemini key → Open Google AI Studio** to find the key page.
Paste your key once in AI Creator. **Remember key** is checked by default.
Sending saves it in Windows Credential Manager for this account. Clear the
box before sending to use a temporary key. **Manage Gemini key** lets you
replace or remove the saved key. **Use a different key once** keeps it intact.

**Discover** previews the official catalog before installing a theme. Select a category and then a card for the download size and minimum player version. The screenshot previews load with the signed catalog. Only **Download theme** installs a new theme. Use **Daily theme check** for installed themes and **Check themes** for a manual refresh.

**AI Creator** uses the first frame of a Windows-decodable image. Pick
**Create locally** to use the original dimensions, palette and a few
keywords such as rain, snow, slow, ring, night and beat.

**Send to Gemini + 4K** uses your [Google AI Studio key](https://aistudio.google.com/apikey).
Leave the description blank for automatic planning. Vesper sends a JPEG
preview up to 768 pixels on its longest edge, built-in instructions and any
optional direction. Check [Google pricing and data use](https://ai.google.dev/gemini-api/docs/pricing)
before sharing a photo. Avoid sensitive material.

Vesper checks the scene, accent, focal point, speed, intensity and weather
returned by Gemini. It crops the original to 16:9 locally, resizes to
3840 × 2160 and adds scene-specific motion, click effects and audio.
Smaller crops get gentle sharpening and a **4K Upscaled** label. Missing
detail cannot be recovered. Playback follows the display's native size.
Review the image and choose **Export** to share the theme. The file contains
the rendered photograph, motion and sound. The key and prompt stay out of it.

## Make a wallpaper from a picture

1. Open Vesper 1.3.1 or later and drag a PNG or JPEG into the window.
2. Select the picture and press **Animate**. Choose **Snow**, **Embers** or **Rain**. Each style includes a recorded background and a click effect.
3. Click the preview to try it. Turn Music or Effects off if you prefer.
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
| weather | snow, embers, rain, clear or dust (dust needs 1.9.0) |
| density, speed | 0–400 particles and a speed multiplier of 0.05–5 |
| accent | Optional decimal RGB value from 0 to 16777215 |
| objects | Up to 24 objects, drawn in list order |
| shape | light, star, ring or sprite. Each sprite requires a base64 PNG in its png property. Maximum 1024 pixels per side and six million total sprite pixels. |
| anchor | loop uses screen coordinates except for the photo-aligned layout described above. pointer uses offsets from the pointer. click uses offsets from the most recent click and plays once. |
| seconds | 0.2–3600 seconds for one pass through the keys |
| keys | 1–128 evenly spaced frames. Each has horizontal position, vertical position, size relative to the shorter screen edge and opacity. Coordinates range from −2 to 3. The screen runs from 0 to 1. Size ranges from 0 to 0.6 and opacity from 0 to 1. Repeat the first key at the end for a seamless loop. |
| parallax, beat | Optional pointer displacement from −1 to 1 and bass response from 0 to 1 |
| color | Optional decimal RGB value for a light, star or ring |
| music_pcm, effect_pcm | Optional base64-encoded raw audio, mono signed 16-bit little-endian at 22050 Hz, without a WAV header. Up to 180 seconds of looping music and one second of click audio for new themes. Older packs can contain up to eight seconds. Playback fades and stops within one second. |

Keep each pack within 32 MiB including base64 data, with at most 16 entries. Individual background files are limited to 22 MiB, 8192 pixels per side and 36 million pixels in total. A library holds up to 512 imported entries. Unsupported fields and broken images cause the pack to be rejected before installation.
