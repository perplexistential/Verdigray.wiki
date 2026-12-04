# Subsurface scattering

`2026` · feature 23 of 37 · [← Depth of field](Feature-Depth-of-field) · [All features](Features) · [Stippling →](Feature-Stippling)

Marble is not opaque like paint: light goes in, scatters, and comes out some distance away, so thin parts glow and the shadow edges soften. That is the difference between plastic and stone.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/subsurface.png"><img src="images/2026/subsurface.png" width="600" alt="Left: plain diffuse (0.6 s). Middle: subsurface, marble (35.5 s). Right: subsurface, jade (55.1 s)."></a><br><sub>Left: plain diffuse (0.6 s). Middle: subsurface, marble (35.5 s). Right: subsurface, jade (55.1 s). Same scene; the thin slab, lit from behind, glows.</sub></td>
</tr>
</table>

## How it works

A Christensen-Burley scattering profile, with probe rays as in pbrt. For each shading point, rays are shot into the surface nearby, and the light arriving there is added in, weighted by distance. Red travels farther than blue, which gives the warm glow. Thin parts, lit from behind, light up. It is slower: more samples per point, `subsurface_samples`.

## In the scene file

```
begin_material
  color .9 .88 .85
  phong 60
  subsurface 1 .7 .5  0.2  0.9   # R G B scale of the radius,  radius,  strength (0..1)
  subsurface_samples 128         # more = smoother, slower
end_material
```

Jade is the same block with a green `color` and a wider, greener radius: `color .45 .8 .55` and `subsurface .5 1 .7  0.3  0.9`.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/subsurface.ray"><code>subsurface.ray</code></a> (the jade panel changes only the two material lines above, in all three objects).

---
[← Depth of field](Feature-Depth-of-field) · [All features](Features) · [Stippling →](Feature-Stippling)
