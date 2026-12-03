# Render the gallery in one command

`2026` · feature 18 of 33 · [← Copper colours](Feature-Copper-colours) · [All features](Features) · [Movies →](Feature-Movies)

`make gallery-render` renders every scene on a list, prints the time of each, and builds a thumbnail contact sheet, so you can see in a minute whether a change broke anything.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/thumbs/new.png"><img src="images/thumbs/new.png" width="480" alt="The six showcase scenes, at their default settings (see New renders (2026) for each)."></a><br><sub>The six showcase scenes, at their default settings (see New renders (2026) for each).</sub></td>
</tr>
</table>

## How it works

`gallery-scenes.txt` is a list of scene files, one per line; edit it to change the showcase. For each scene the script renders to PNG (from the scene's own folder so textures are found), times it, and reports any that fail to parse or run over `SCENE_TIMEOUT` (default 600 s). Results land in `renders/<date>/` (not in git), with an `index.html` contact sheet.

## Usage

```
make gallery-render
```

Prints one line per scene and the index path. The pictures from the 2026-12-01 run, with their times: [New renders (2026)](New-renders-2026).

Source: [`gallery-render.sh`](https://github.com/perplexistential/Verdigray/blob/main/gallery-render.sh), [`gallery-scenes.txt`](https://github.com/perplexistential/Verdigray/blob/main/gallery-scenes.txt).

---
[← Copper colours](Feature-Copper-colours) · [All features](Features) · [Movies →](Feature-Movies)
