# Glossy (blurred) reflection

`2007 (college)` · feature 6 of 40 · [← Mirror reflection](Feature-Mirror-reflection) · [All features](Features) · [Supersampling (anti-aliasing) →](Feature-Supersampling)

A real polished surface is rarely a perfect mirror. With `gloss` the reflection smears: sharp near the object, softer farther away.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/rerender/assignment_3_2026.png"><img src="images/historic/rerender/assignment_3_2026.png" width="400" alt="assignment 3, 2026 render"></a><br><sub>Assignment 3, today's renderer on the 2007 scene file ass3_original.ray: glossy reflections.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/glossy_AA16.png"><img src="images/historic/glossy_AA16.png" width="400" alt="2007: glossy reflection with 16 samples per pixel. Scene: ass3_original.ray."></a><br><sub>2007: glossy reflection with 16 samples per pixel. Scene: ass3_original.ray.</sub></td>
</tr>
</table>

## How it works

Instead of one mirror ray, the tracer shoots several, each nudged by a small random amount in a disc around the perfect mirror direction. `gloss` sets the size of that disc. Averaging the rays gives a blur. Because the result is noisy with a single ray, glossy surfaces need many samples per pixel: that is why [Supersampling](Feature-Supersampling) comes next.

## In the scene file

```
begin_material
  color .5 .5 1
  phong 5
  reflectivity .7 .7 .7
  gloss .3                  # 0 = perfect mirror; larger = blurrier
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass3_original.ray"><code>ass3_original.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/a2_poly.ray"><code>a2_poly.ray</code></a>. More in the [Historic gallery](Historic-Reflection-and-refraction).

---
[← Mirror reflection](Feature-Mirror-reflection) · [All features](Features) · [Supersampling (anti-aliasing) →](Feature-Supersampling)
