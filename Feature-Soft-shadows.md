# Soft shadows (area lights)

`2026` · feature 21 of 33 · [← OBJ meshes](Feature-OBJ-meshes) · [All features](Features) · [Depth of field →](Feature-Depth-of-field)

[Hard shadows](Feature-Hard-shadows) come from a light with no size. Real lights have size, so real shadows fade at the edges (the *penumbra*). With a sized light the shadows soften, and in an engraving the line weight fades with them.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/soft-shadows.png"><img src="images/2026/soft-shadows.png" width="500" alt="Left: hard (before). Right: soft (after). Rows: plain, copperplate, and the glass block."></a><br><sub>Left: hard (before). Right: soft (after). Rows: plain, copperplate, and the glass block.</sub></td>
</tr>
</table>

## How it works

Instead of one shadow ray, the tracer shoots several from each point toward jittered spots on the light (a sphere, or a rectangle). The fraction that get through dims the light by that much. `shadow_samples` sets how many rays per light (16 by default); more is smoother and slower. Without a size, a light is the old point light and renders exactly as before. For a showcase, see the [Penumbra showcase](Feature-Penumbra-showcase).

## In the scene file

```
begin_light
  position -4 7 4
  radius 1.6             # a sphere light; or:  size 3.5 3.5  with  normal 0.49 -0.39 -0.78
  shadow_samples 16
  color 1 1 1
end_light
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/soft_shadows.ray"><code>soft_shadows.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/soft_shadows_copper.ray"><code>soft_shadows_copper.ray</code></a>.

---
[← OBJ meshes](Feature-OBJ-meshes) · [All features](Features) · [Depth of field →](Feature-Depth-of-field)
