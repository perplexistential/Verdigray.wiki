# Refraction (glass)

`2007 (college)` · feature 9 of 39 · [← Motion blur](Feature-Motion-blur) · [All features](Features) · [Image textures →](Feature-Image-textures)

A glass ball bends the light passing through it, so the scene behind appears flipped and squeezed, and the ball is also a faint mirror.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/ass4_7.png"><img src="images/historic/ass4_7.png" width="400" alt="2007: a green glass sphere over the blue slab. Scene: ass4_texture.ray."></a><br><sub>2007: a green glass sphere over the blue slab. Scene: ass4_texture.ray.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/a4_4.png"><img src="images/historic/a4_4.png" width="400" alt="2007: textured glass spheres. Scene: ass4_texture.ray."></a><br><sub>2007: textured glass spheres. Scene: ass4_texture.ray.</sub></td>
</tr>
</table>

## How it works

When a ray enters glass, it bends, following Snell's law:

    n₁ · sin θ₁ = n₂ · sin θ₂

(n is the *refractive index*: about 1.0 for air and 1.5 for glass; θ is the angle from the surface normal.) Inside the glass the ray travels on, bends again as it leaves, and is dimmed along the way. Total internal reflection is handled too: if the ray cannot get out, it bounces inside. At each surface the tracer mixes the reflected and refracted rays by how steeply you look at it (shallow views reflect more): this is Shirley's dielectric algorithm, saved as a note in the repo ([`refraction-algorithm-shirley.txt`](https://github.com/perplexistential/Verdigray/blob/main/docs/notes/refraction-algorithm-shirley.txt)).

## In the scene file

```
begin_material
  color .9 0 0
  ambient .3 .4 .5
  phong 5
  refract_extinct 1.0 1.5 1.5   # how fast each colour fades inside the glass
  refract_index   1.46          # n for the glass
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass3_original.ray"><code>ass3_original.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>. More in the [Historic gallery](Historic-Reflection-and-refraction).

---
[← Motion blur](Feature-Motion-blur) · [All features](Features) · [Image textures →](Feature-Image-textures)
