# Penumbra showcase

`2026` · feature 26 of 28 · [← Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone) · [All features](Features) · [The Backrooms →](Feature-The-Backrooms)

Look at the long shadows on the cloth. Where an object touches the table, its shadow is sharp. Further out, the same shadow gets softer, until the far end is a faint blur. That is what a real window does, and it is what a sized light gives you.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/penumbra.png"><img src="images/2026/penumbra.png" width="600" alt="A wine still life lit by one large window on the left. Top: the hero render. Bottom strip, left to right: hard (point light), extra small (0.4 x 0.25), small (1 x 0.6), medium (2.5 x 1.5, the hero)."></a><br><sub>Top: the hero render, one large window on the left. Bottom strip, left to right: hard (point light), extra small (0.4 x 0.25), small (1 x 0.6), medium (2.5 x 1.5, the hero).</sub></td>
</tr>
</table>

## How it works

This is the [soft shadows](Feature-Soft-shadows) feature, shown in a scene that makes the penumbra easy to see. A point on the cloth right at the base of the bottle has the bottle blocking the window completely on one side of the edge and not at all on the other, so the edge is sharp. A point far along the shadow sees the bottle cover only part of the window, so it fades. The edge therefore gets wider with distance from where the object touches the table.

The strip shows the same scene with only the size of the key light changed. Hard is a point light: black, sharp edges, even on the wall. Then extra small, small and medium: the wall shadow of the bottle and glass melts away, while the contact shadows stay crisp. The scene is path traced, with the AgX tone curve and the denoiser from [Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone).

## In the scene file

The light's `size` line is the knob; the rest of the scene stays as it is.

```
begin_light
  position -9 1.5 4
  size 2.5 1.5           # the strip renders 0.4 x 0.25, 1 x 0.6 and 2.5 x 1.5, and a point light
  normal .91 -.12 -.40
  shadow_samples 64
  color 3.6 2.9 2.0
end_light
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/penumbra_wine.ray"><code>penumbra_wine.ray</code></a>; the bottle, glass, wine and cork are lathe models in <a href="https://github.com/perplexistential/Verdigray/tree/main/models/wine"><code>models/wine</code></a>.

---
[← Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone) · [All features](Features) · [The Backrooms →](Feature-The-Backrooms)
