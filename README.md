# The Eye

An interactive live wallpaper for Windows: one giant half-organic, half-machine
horror eye that follows the cursor, wired into a wall of firing neurons.
It runs in [Lively Wallpaper](https://github.com/rocksdanister/lively) and in any
browser with WebGL. No libraries, no internet connection needed.

![The Eye](wallpaper/thumbnail.jpg)

## Install

1. Download `eye-wallpaper.zip`. Do not unpack it.
2. Open Lively Wallpaper and drag the zip onto its window
   (or use **Add Wallpaper** and pick the file).
3. Click **The Eye** in the library to set it as your wallpaper.
4. To change the settings, right-click it in the library and choose **Customise**.

To try it without Lively, open `wallpaper/index.html` in a browser.

## Files

- `wallpaper/` holds the wallpaper itself; everything is in `index.html`.
- `eye-wallpaper.zip` is the same folder, packed for Lively.

After editing, rebuild the zip with the files at its root:

    cd wallpaper && rm -f ../eye-wallpaper.zip && zip ../eye-wallpaper.zip *
