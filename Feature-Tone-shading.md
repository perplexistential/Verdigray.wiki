# Tone shading

`2007 (college)` · feature 12 of 28 · [← Frosted (blurred) refraction](Feature-Frosted-refraction) · [All features](Features) · [Silhouette edges →](Feature-Silhouette-edges)

Instead of light-to-dark, tone shading goes from a cool colour in the shade to a warm one in the light, the way technical illustrators do. It is the first step away from realism and toward the engraved look.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/no_tone_shading_1.png"><img src="images/historic/no_tone_shading_1.png" width="400" alt="Before: plain Phong (2007)."></a><br><sub>Before: plain Phong (2007).</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/tone_shading_7.png"><img src="images/historic/tone_shading_7.png" width="400" alt="After: tone shading on the spheres (2007). Scene: tone_shading.ray."></a><br><sub>After: tone shading on the spheres (2007). Scene: tone_shading.ray.</sub></td>
</tr>
</table>

## How it works

This is the cool-to-warm model of Gooch, Gooch, Shirley and Cohen (1998). The surface has a cool colour (blue plus a little of the surface colour) and a warm colour (yellow plus a little of it). Where the surface faces the light, the pixel is warm; where it faces away, cool:

    colour = k_warm × (1 + N·L)/2 + k_cool × (1 − (1 + N·L)/2)
    k_cool = (0, 0, b) + alpha × colour        k_warm = (y, y, 0) + beta × colour

## In the scene file

```
begin_material
  color 0 .9 0
  phong 5
  b 0.7          # how blue the shade is
  y 0.7          # how yellow the light is
  alpha 0.2      # how much of the surface colour goes in the cool end
  beta 0.2       # ... and in the warm end
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>. More in the [Historic gallery](Historic-Textures-and-tone-shading).

---
[← Frosted (blurred) refraction](Feature-Frosted-refraction) · [All features](Features) · [Silhouette edges →](Feature-Silhouette-edges)
