# The Eye

An interactive live wallpaper for Windows: one big, realistic eye that follows the
cursor and has moods, in front of faint rows of code.
Everything is drawn in chunky retro pixels with a small, dithered palette. It runs in
[Lively Wallpaper](https://github.com/rocksdanister/lively) and in any browser
with WebGL. No libraries, no internet connection needed.

![The Eye](wallpaper/thumbnail.jpg)

## Install

1. Download `eye-wallpaper.zip`. Do not unpack it.
2. Open Lively Wallpaper and drag the zip onto its window
   (or use **Add Wallpaper** and pick the file).
3. Click **The Eye** in the library to set it as your wallpaper.
4. To change the settings, right-click it in the library and choose **Customise**.

To try it without Lively, open `wallpaper/index.html` in a browser. Settings can be
put in the address there, for example `index.html?mood=2&colorTheme=5`.

## Moods

| Mood | Look | In Automatic, it appears when |
| --- | --- | --- |
| Normal | amber slit-pupil eye on black, with red code | nothing special is happening |
| Happy | Frutiger Aero: blue-green eye, sky, grass, bubbles | you stroke the eye gently, or return after it was sad |
| Sad | drooping blue eye, rain and a tear | the mouse has been still for a minute |
| Angry | narrow, slanted red eye, extra grain, glitches when clicked | you click a lot or shake the mouse |

## Files

- `wallpaper/` holds the wallpaper itself; everything is in `index.html`.
- `eye-wallpaper.zip` is the same folder, packed for Lively.

After editing, rebuild the zip with the files at its root:

    cd wallpaper && rm -f ../eye-wallpaper.zip && zip ../eye-wallpaper.zip *
