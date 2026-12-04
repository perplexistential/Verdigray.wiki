# Image textures

`2007 (college)` · feature 10 of 36 · [← Refraction (glass)](Feature-Refraction) · [All features](Features) · [Frosted (blurred) refraction →](Feature-Frosted-refraction)

A material can take its colour from a photo or any picture, so a plain ball becomes a globe.

<table>
<tr>
<td valign="top" align="center" width="33%"><a href="images/historic/texture_sphere_tex.png"><img src="images/historic/texture_sphere_tex.png" width="300" alt="The texture: a world map (sphere_tex.ppm, 800 x 587)."></a><br><sub>The texture: a world map (sphere_tex.ppm, 800 x 587).</sub></td>
<td valign="top" align="center" width="33%"><a href="images/historic/ass4_1.png"><img src="images/historic/ass4_1.png" width="300" alt="2007: the map on a dark glass sphere, with a textured floor. Scene: ass4_texture.ray."></a><br><sub>2007: the map on a dark glass sphere, with a textured floor. Scene: ass4_texture.ray.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/historic/ass4_tex_wrong1.png"><img src="images/historic/ass4_tex_wrong1.png" width="300" alt="Along the way: the map comes out as a starburst when the sphere's coordinates are wrong."></a><br><sub>Along the way: the map comes out as a starburst when the sphere's coordinates are wrong.</sub></td>
</tr>
</table>

## How it works

For a hit point on the sphere, the tracer works out two coordinates, (u, v), between 0 and 1, much like longitude and latitude, and takes the colour from that spot in the picture. The textures are plain-text `.ppm` images.

## In the scene file

```
begin_material
  color 1 1 1
  texture "sphere_tex.ppm"
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>. More in the [Historic gallery](Historic-Textures-and-tone-shading).

---
[← Refraction (glass)](Feature-Refraction) · [All features](Features) · [Frosted (blurred) refraction →](Feature-Frosted-refraction)
