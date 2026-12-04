# Motion blur

`2007 (college)` · feature 8 of 36 · [← Supersampling (anti-aliasing)](Feature-Supersampling) · [All features](Features) · [Refraction (glass) →](Feature-Refraction)

Give an object a movement and it streaks across the picture, like a fast subject on a slow shutter.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/ass3_temp.png"><img src="images/historic/ass3_temp.png" width="400" alt="2007: the spheres and slab move during the exposure. Scene: ass3_temporal.ray."></a><br><sub>2007: the spheres and slab move during the exposure. Scene: ass3_temporal.ray.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/timexforms_16spp.png"><img src="images/historic/timexforms_16spp.png" width="400" alt="2007: time transforms at 16 samples per pixel. Scene: ass3_temporal.ray."></a><br><sub>2007: time transforms at 16 samples per pixel. Scene: ass3_temporal.ray.</sub></td>
</tr>
</table>

## How it works

Every ray carries a random time between 0 (shutter opens) and 1 (shutter closes). An object with a `time_xform` is slid, scaled or turned part-way to its second position according to that time, then tested. Averaging many rays at different times gives the smear. Like glossy reflection it needs many samples per pixel: see [Supersampling](Feature-Supersampling).

## In the scene file

```
begin_sphere
  position 1.5 -1.5 1
  radius .4
  begin_material ... end_material
  time_xform 1.3 0 0 0     # a 4x4 matrix: where the object has got to at time 1
             0 1.3 0 0.2
             0 0 1.3 0
             0 0 0 1
end_sphere
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass3_temporal.ray"><code>ass3_temporal.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass3_original.ray"><code>ass3_original.ray</code></a>.

---
[← Supersampling (anti-aliasing)](Feature-Supersampling) · [All features](Features) · [Refraction (glass) →](Feature-Refraction)
