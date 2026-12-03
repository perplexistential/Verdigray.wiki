# Phong lighting and shading

`2007 (college)` · feature 3 of 32 · [← Spheres and polygons](Feature-Spheres-and-polygons) · [All features](Features) · [Hard shadows →](Feature-Hard-shadows)

The same five spheres as before, now with lights. Each sphere shows a smooth bright-to-dark roll and a small shiny highlight, which is what makes a flat disc look like a ball.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2007/part1_flat.png"><img src="images/2007/part1_flat.png" width="400" alt="Before: flat colour (part1.ray, no lights)."></a><br><sub>Before: flat colour (part1.ray, no lights).</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/part2.png"><img src="images/historic/part2.png" width="400" alt="After: three lights and Phong shading (2007 render of part2.ray)."></a><br><sub>After: three lights and Phong shading (2007 render of part2.ray).</sub></td>
</tr>
</table>

## How it works

Phong's model adds three parts. *Ambient* is a small constant so the shadow side is never pure black. *Diffuse* is how directly the surface faces the light: bright when facing it, dark when turned away. *Specular* is the shiny highlight, strong where the surface mirrors the light straight at the eye. The `phong` number sets how tight that highlight is: larger is smaller and sharper.

    colour = ambient + diffuse × max(0, N·L) + specular × max(0, R·V)^phong

(N is the surface normal, L the direction to the light, R the mirror direction of the light, V the direction to the eye.) There are two kinds of light: a **point light** with a position, and a **directional light** (like the sun) with only a direction. Light colours multiply the surface colour, which is why the red and yellow lights tint the spheres.

## In the scene file

```
begin_light                 # a point light
  position 3 3 1
  color 0.7 0.7 0.0
end_light

begin_light                 # a directional light
  direction 1 1 1
  color 0.7 0.7 0.7
end_light

begin_sphere
  position 0 0 0
  radius 1.1
  begin_material
    color .9 0 0
    ambient .3 .4 .5
    phong 5
  end_material
end_sphere
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/part2.ray"><code>part2.ray</code></a>.

---
[← Spheres and polygons](Feature-Spheres-and-polygons) · [All features](Features) · [Hard shadows →](Feature-Hard-shadows)
