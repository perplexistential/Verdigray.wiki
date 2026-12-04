# Stippling

`2026` · feature 24 of 35 · [← Subsurface scattering](Feature-Subsurface-scattering) · [All features](Features) · [Path tracing and filmic tone →](Feature-Path-tracing-and-filmic-tone)

The other classic ink technique. Where an engraving uses lines, a stipple uses dots, bigger and closer together where it is dark.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/stippling.png"><img src="images/2026/stippling.png" width="600" alt="Top: hatched, copper (same scene, same tone). Bottom left: stippled in copper. Bottom right: stippled in plain ink."></a><br><sub>Top: hatched, copper (same scene, same tone). Bottom left: stippled in copper. Bottom right: stippled in plain ink.</sub></td>
</tr>
</table>

## How it works

The dots are balls on a hashed 3D grid fixed to each object's own frame (Worley's cellular lookup), so they stay put on the object and don't swim in movies. The shaded tone, soft shadows included, sets how many dots appear and how big. In deep shadow they merge into solid ink.

## In the scene file

```
begin_material
  color .8 .8 .8
  begin_stipple
    spacing 0.05      # grid cell size, world units
    hb 0.4            # tone offset and gain, as in hatching
    hf 1.3
    jitter 1          # 0 to 1: how far the dots wander off the grid
    seed 1
  end_stipple
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/stipple.ray"><code>stipple.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/stipple_copper.ray"><code>stipple_copper.ray</code></a>. It also takes `ink_color`, `paper_color` and `paper_mix`, as in [Copper colours](Feature-Copper-colours).

---
[← Subsurface scattering](Feature-Subsurface-scattering) · [All features](Features) · [Path tracing and filmic tone →](Feature-Path-tracing-and-filmic-tone)
