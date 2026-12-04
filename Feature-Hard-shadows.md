# Hard shadows

`2007 (college)` · feature 4 of 36 · [← Phong lighting and shading](Feature-Phong-lighting-and-shading) · [All features](Features) · [Mirror reflection →](Feature-Mirror-reflection)

Objects now throw shadows. The shadow edges are sharp, because the light is a single point.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2007/hard_shadows.png"><img src="images/2007/hard_shadows.png" width="500" alt="A box and three spheres, one point light. Rendered in 2026 from soft_shadows.ray with the light's radius line removed."></a><br><sub>A box and three spheres, one point light. Rendered in 2026 from soft_shadows.ray with the light's radius line removed.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/a2_without_background_reflectance.png"><img src="images/historic/a2_without_background_reflectance.png" width="400" alt="2007 (assignment 2): the dark patches on the blue slab are the spheres' shadows."></a><br><sub>2007 (assignment 2): the dark patches on the blue slab are the spheres' shadows.</sub></td>
</tr>
</table>

## How it works

When a ray hits a surface, the tracer sends a second ray from that point toward each light, a *shadow ray*. If it hits anything before reaching the light, the point is in shadow and that light adds nothing there (the ambient part stays, so shadows are dark but not black). If the way is clear, the light counts as normal.

There is one shadow ray per light, so a shadow is either fully on or fully off. In 2026 this was extended to lights with a size: see [Soft shadows](Feature-Soft-shadows).

## In the scene file

Nothing extra: any `begin_light` with a `position` or `direction` casts hard shadows.

```
begin_light
  position -4 7 4
  color 1 1 1
end_light
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/soft_shadows.ray"><code>soft_shadows.ray</code></a> (delete its `radius` line for the hard-shadow version).

---
[← Phong lighting and shading](Feature-Phong-lighting-and-shading) · [All features](Features) · [Mirror reflection →](Feature-Mirror-reflection)
