<p align="center"><a href="https://zebicode.github.io/sprite-sheet-workshop/"><strong>▶ Launch Sprite Sheet Workshop</strong></a></p>

<div align="center">

# Sprite Sheet Workshop

**Turn a crowded sprite sheet into a folder of game-ready PNGs.**

[**↓ Download the workshop**](https://github.com/zebicode/sprite-sheet-workshop/archive/refs/heads/main.zip)　·　[Quick start](#quick-start)　·　[Engine exports](#engine-exports)　·　[Zebicode](https://zebicode.com)

![Animated illustration of six pixel creatures being isolated from a sheet and centered in transparent frames](slice.gif)

`OFFLINE`　 `ZERO DEPENDENCIES`　 `UNITY`　 `GODOT 4`

</div>

## Quick start

1. Download the ZIP, extract it and open **index.html** in a modern browser.
2. Try **Load sample** or drop your own image onto the sheet. Your files stay in the browser.
3. Pick **Auto** for separate shapes or **Grid** for regular frames. Check the outlines before exporting.
4. Press **Play** to check the sequence. Choose a filename prefix and click **Download ZIP**. Click a preview to save one frame.

## Choose your cut

| Your sheet | Best starting point |
| --- | --- |
| Individual icons on transparency | **Auto** finds connected pixels and centers each object on a shared canvas. |
| A solid color behind the artwork | **Auto** samples the border. Adjust the key color and tolerance if necessary. Matching colors inside the artwork are also removed. |
| A walk cycle with a fixed pivot | **Grid** keeps the original position in each cell. Set columns, rows, margin and gap in pixels. |
| Detached accessories or touching characters | **Grid** keeps each character together. Auto treats detached pieces as separate objects. |

## Engine exports

| Format | Inside the ZIP | How to use it |
| --- | --- | --- |
| PNG sequence | Numbered RGBA frames | Use individual images in any editor. |
| Unity | PNGs and an optional C# Editor script | Extract into Assets. Select the PNGs and use **Assets → Zebicode → Import selected PNGs as sprites**. Install the script once. |
| Godot 4 | PNGs and a looping SpriteFrames resource | Keep the files together in the project. Assign **frames.tres** to an AnimatedSprite2D. The preview FPS sets the playback rate. |

The engine integrations are experimental. PNG export is the simplest way to inspect the artwork first.

## Limits

Auto supports up to 16 megapixels. Grid supports up to 32 megapixels, 8,192 pixels per side and 32 × 32 cells. The preview shows the first 36 sprites. The ZIP includes the full selection.

## Contributing

Open **index.html** directly to develop. Everything lives in that file, including the sample sprites and ZIP writer. For a slicing issue, include the image dimensions, mode, expected frame count and a sample you can share.

---

Built by [zebicode](https://github.com/zebicode) · [Report a bug](https://github.com/zebicode/sprite-sheet-workshop/issues)
