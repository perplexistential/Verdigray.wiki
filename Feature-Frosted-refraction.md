# Frosted (blurred) refraction

`2007 (college)` · feature 11 of 30 · [← Image textures](Feature-Image-textures) · [All features](Features) · [Tone shading →](Feature-Tone-shading)

Clear glass keeps the view behind it sharp. Frosted glass scatters it. This is the glossy trick of [Glossy reflection](Feature-Glossy-reflection) applied to the rays that go *through* the surface.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2007/refr_clear.png"><img src="images/2007/refr_clear.png" width="400" alt="Clear: the green sphere seen through the red glass is sharp."></a><br><sub>Clear: the green sphere seen through the red glass is sharp.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2007/refr_frosted.png"><img src="images/2007/refr_frosted.png" width="400" alt="Frosted: <code>blur 0.8</code>. Same scene, the green sphere is smeared. Rendered in 2026."></a><br><sub>Frosted: <code>blur 0.8</code>. Same scene, the green sphere is smeared. Rendered in 2026.</sub></td>
</tr>
</table>

## How it works

`blur` does for refraction what `gloss` does for reflection: each refracted ray is jittered inside a small disc around the true direction, and many rays per pixel are averaged. The more `blur`, the frostier. It needs a good `n` (see [Supersampling](Feature-Supersampling)) to keep the result from looking like static.

## In the scene file

```
begin_material
  color .9 0 0
  refract_extinct 1.0 1.5 1.5
  refract_index   1.46
  blur 0.8                 # 0 = clear glass
end_material
```

Source: ass3_original.ray with the `blur` line added (<a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/a4_refract_tex.ray"><code>a4_refract_tex.ray</code></a> uses it too).

---
[← Image textures](Feature-Image-textures) · [All features](Features) · [Tone shading →](Feature-Tone-shading)
