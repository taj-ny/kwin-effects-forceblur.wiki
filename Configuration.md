This page contains additional information about some configuration options.

# Blur

### Apply window opacity to the blur
Since Plasma 6, blur opacity is now affected by the window's opacity. At around 80% opacity, text behind the blurred window starts becoming visible.

Disabled:
![image](https://github.com/taj-ny/kwin-effects-forceblur/assets/79316397/8466c1b9-0101-4797-b723-889c14cbf0b1)

Enabled:
![image](https://github.com/taj-ny/kwin-effects-forceblur/assets/79316397/c9b58857-6145-493f-bd2b-ddf19985dbea)

# Fake blur
Fake blur works by drawing an already blurred image behind the window, resulting in lower GPU usage, as KWin doesn't have to blur anything and it also doesn't have to paint everything behind the window.

Current restrictions:
- The image must be the same resolution as the screen
- Settings from the *Blur* category are ignored, thus the image must be blurred manually in an image editor, such as GIMP
- No option to enable fake blur only for some windows

# Force blur

### Blur window decorations as well
Whether to blur window decorations, including borders. This option should be enabled only if your window decoration doesn't support blur.

### Blur menus
Doesn't work properly on Wayland.

### Paint windows as non-opaque
Plasma 6 broke transparent color schemes. KWin won't paint anything behind opaque windows (even if you use a transparent color scheme, certain windows are still considered opaque), resulting in a black background or artifacts.

This option marks force blurred windows as translucent.

[Bug report](https://bugs.kde.org/show_bug.cgi?id=480608)

# Rounded corners
Rounded corners are currently just a pixel mask, so it doesn't look perfect. Adding an outline to windows helps hide this.

![image](https://github.com/taj-ny/kwin-effects-forceblur/assets/79316397/efb2932b-ff19-494e-856a-92e45026beac)



