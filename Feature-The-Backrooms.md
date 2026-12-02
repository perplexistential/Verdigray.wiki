# The Backrooms

`2026` · feature 26 of 27 · [← Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone) · [All features](Features) · [The marble bust (finale) →](Feature-The-marble-bust)

A hallway lit only by its ceiling panels: yellow wallpaper, damp carpet, doorless openings, and a turn at the end. It is the path tracer's showpiece, since the whole look is light bouncing off yellow walls.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/backrooms.png"><img src="images/2026/backrooms.png" width="600" alt="The Backrooms hallway: path tracing, 36 samples per pixel, OIDN denoise, AgX; 960x640 in 100 s on 8 threads."></a><br><sub>The Backrooms hallway, from <code>scenes/backrooms.ray</code>: path tracing, 36 samples per pixel, denoised, AgX; 960x640 in 100 s on 8 threads.</sub></td>
</tr>
</table>

## How it works

Nothing else lights the hall. The fluorescent panels in the ceiling are `emission` polygons (some are dimmer than others), and the light bounces off the yellow walls onto the ceiling tiles and the carpet, which is why the whole place is tinted yellow. The stains on the wallpaper and the blotches on the carpet are procedural turbulence textures, so there are no image files. The camera is at eye height, 1.55 m. Units are metres.

## In the scene file

```
integrator path
max_bounces 5
clamp_indirect 12        # limits fireflies from rare bright paths
tonemap agx
exposure 0.8
denoise on

# a ceiling panel
begin_material
  color 1 .96 .8
  emission 14 13.3 10.92
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/backrooms.ray"><code>backrooms.ray</code></a>. More on how the light is computed in [Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone).

---
[← Path tracing and filmic tone](Feature-Path-tracing-and-filmic-tone) · [All features](Features) · [The marble bust (finale) →](Feature-The-marble-bust)
