# Cel shading and ink lines

`2026` · feature 47 of 48 · [← Texture filtering](Feature-Texture-filtering) · [All features](Features) · [The marble bust (finale) →](Feature-The-marble-bust)

Back in 2007 I gave the ray tracer [tone shading](Feature-Tone-shading) and [silhouette edges](Feature-Silhouette-edges) for my illustration looks. This year I wanted the full cartoon look, the way an animator draws: flat colours, a hard shadow shape, bold outlines. So I built on those 2007 pieces instead of starting over. The tone shading can now snap into a few flat bands, and the edges became ink lines with a width in pixels that work on any shape, including meshes. That matters because the 2007 edges never worked on meshes, and most characters are meshes.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/cel-spheres-2007.png"><img src="images/2026/cel-spheres-2007.png" width="400" alt="Before: my 2007 tone shading and edges (tone_shading.ray)."></a><br><sub>Before: my 2007 tone shading and edges. Scene: tone_shading.ray.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/cel-spheres.png"><img src="images/2026/cel-spheres.png" width="400" alt="After: the same spheres with tone_bands 3 and edge_pixels 2 (cel_shading.ray)."></a><br><sub>After: the same spheres and colours, three flat bands and 2-pixel ink lines. Scene: cel_shading.ray.</sub></td>
</tr>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/cel-bust-2007.png"><img src="images/2026/cel-bust-2007.png" width="400" alt="The marble bust in my 2007 tone shading: no outline (a mesh has no 2007 edges)."></a><br><sub>The marble bust in the 2007 tone shading. It's a mesh, so the 2007 edges skip it.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/cel-bust.png"><img src="images/2026/cel-bust.png" width="400" alt="The marble bust cel shaded: three flat bands and ink lines on the outline and the folds."></a><br><sub>Cel shaded: three flat bands, cast shadows in the dark band, ink around her and along the folds of the drapery. Scene: cel_bust.ray.</sub></td>
</tr>
</table>

## How it works

**Bands.** The 2007 tone shading blends from a cool colour to a warm one as a surface turns toward the light. With `tone_bands`, that blend gets snapped into a few flat steps, the way a toon ramp with constant steps works (Blender's Shader to RGB into a Color Ramp set to Constant, for example). A light that's blocked counts as fully dark, so cast shadows land in the darkest band. In 2007 a blocked light dropped out entirely and left only the ambient. The highlight becomes a hard spot, and an optional rim adds a flat edge glow. I can name the lit and shadow colours outright (`tone_lit`, `tone_shadow`), which is how the white marble gets its blue-grey shade.

**Ink lines.** These follow Choudhury and Parker, ["Ray Tracing NPR-Style Feature Lines"](https://www.sci.utah.edu/~roni/website/research/projects/NPR-lines) (NPAR 2009). When a camera ray hits an inked material, I also shoot a ring of 8 rays a few pixels around it, from the same spot on the lens and at the same moment. If any of them misses, lands behind the hit's tangent plane, lands on something unlined that covers it, crosses into another inked object, or (with `edge_crease`) finds the surface folded past an angle, that sample is ink. The width is the ring's radius, so lines stay the same thickness on screen near or far, and the samples in a pixel smooth the line out. Lines go on the near side of a silhouette. Where two inked objects meet, only one of them draws, so the line doesn't double up.

It works in the Whitted and path integrators, and the GPU does exactly what the CPU does. Without the new words, every old scene renders byte for byte the same.

<table>
<tr>
<td valign="top" align="center"><a href="images/2026/cel-gpu-sheet.jpg"><img src="images/2026/cel-gpu-sheet.jpg" width="820" alt="CPU (mray) vs GPU (mray --gpu) on the cel scenes, with the difference x4."></a><br><sub>CPU | GPU | difference x4, same seed and samples.</sub></td>
</tr>
</table>

## In the scene file

```
begin_material
  color .93 .92 .89
  ambient 0 0 0              # the bands carry the shading
  phong 40
  tone_bands 3               # 2..8 flat bands of my 2007 tone (turns tone shading on)
  tone_lit .96 .94 .90       # optional: the lit band's colour
  tone_shadow .55 .58 .68    # optional: the shadow band's colour
  tone_thresholds .4 .75     # optional: where the bands change (default: even steps)
  tone_rim .25 .9 .9 1       # optional: a flat rim where the surface turns away
  edge_color .08 .06 .05     # the ink, as in 2007
  edge_pixels 2              # ink lines 2 pixels wide, on any shape
  edge_crease 70             # optional: also where the surface folds by more than 70 degrees
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/cel_shading.ray"><code>cel_shading.ray</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/cel_bust.ray"><code>cel_bust.ray</code></a>. A banded material wants `ambient 0`, so the bands carry all the shading. All the words are in the [README](https://github.com/perplexistential/Verdigray#cel-shading-and-ink-lines).

---
[← Texture filtering](Feature-Texture-filtering) · [All features](Features) · [The marble bust (finale) →](Feature-The-marble-bust)
