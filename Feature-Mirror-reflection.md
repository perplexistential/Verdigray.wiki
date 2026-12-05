# Mirror reflection

`2007 (college)` · feature 5 of 47 · [← Hard shadows](Feature-Hard-shadows) · [All features](Features) · [Glossy (blurred) reflection →](Feature-Glossy-reflection)

Give a material a `reflectivity` and it becomes a mirror, showing the rest of the scene bent around its curved surface. Look at the small blue spheres: each holds a little picture of the big ones.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/part2.png"><img src="images/historic/part2.png" width="400" alt="Before: Phong only, nothing reflects."></a><br><sub>Before: Phong only, nothing reflects.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/output.png"><img src="images/historic/output.png" width="400" alt="After: reflectivity on every material, so the spheres reflect each other (assignment 1, part 3)."></a><br><sub>After: reflectivity on every material, so the spheres reflect each other (assignment 1, part 3).</sub></td>
</tr>
</table>

## How it works

When a ray hits a mirror surface, the tracer bounces it: the new direction is the old one flipped about the surface normal, r = d − 2(d·N)N. It then follows that ray to see what it hits, works out that colour (which may itself reflect), and mixes the result into the pixel, scaled by the `reflectivity` colour. A ray that bounces off into empty space returns the background colour, which makes the difference between these two renders.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/a2_with_background_reflectance.png"><img src="images/historic/a2_with_background_reflectance.png" width="300" alt="Missed reflection rays return the background colour."></a><br><sub>Missed reflection rays return the background colour.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/a2_without_background_reflectance.png"><img src="images/historic/a2_without_background_reflectance.png" width="300" alt="The same scene when they return nothing."></a><br><sub>The same scene when they return nothing.</sub></td>
</tr>
</table>

## In the scene file

```
begin_material
  color .5 .5 1
  ambient .3 .4 .5
  phong 5
  reflectivity .7 .7 .7     # how much of each colour channel is mirrored
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/part3.ray"><code>part3.ray</code></a>.

---
[← Hard shadows](Feature-Hard-shadows) · [All features](Features) · [Glossy (blurred) reflection →](Feature-Glossy-reflection)
