# Path tracing and filmic tone

`2026` · feature 25 of 28 · [← Stippling](Feature-Stippling) · [All features](Features) · [Penumbra showcase →](Feature-Penumbra-showcase)

The original ray tracer fakes the light that bounces around a room. The path tracer follows it: colour bleeds from wall to wall, and the corners fill in. A filmic tone curve then keeps the bright parts from burning out.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/path-tracing.png"><img src="images/2026/path-tracing.png" width="600" alt="Top row: the Cornell box in the Whitted tracer (17 s), path traced with no tone curve (38 s), and path traced with the agx curve (29 s). Bottom: a still life, Whitted (93 s) and path traced with agx (10 s)."></a><br><sub>Top row: the Cornell box, Whitted (17 s), path traced with no tone curve (38 s), path traced with the <code>agx</code> curve (29 s). Bottom: a still life, Whitted (93 s) and path traced (10 s). 480 px wide, 8 threads.</sub></td>
</tr>
</table>

## How it works

Each ray that hits a surface samples the lights directly and then takes one bounce in a random direction, and the two are combined with multiple importance sampling. A path stops by Russian roulette after the third bounce. Surfaces can be lights too: `emission` makes a polygon, mesh or sphere glow and light the room. The default stays the old Whitted tracer, so earlier scenes render exactly as before.

Path tracing is noisy, so it goes with the Open Image Denoise pass (`denoise on`), which cleans it up. The result has a very wide range of brightness, so the tone curve (`tonemap`) squeezes it into a picture: `none` just clamps (the washed-out middle image), `aces` and `agx` roll the highlights off smoothly. `agx` is an AgX-style curve written for this tracer, not bit-exact AgX.

## In the scene file

```
integrator path          # default is whitted
max_bounces 5
tonemap agx              # none | aces | agx
exposure 0.8             # in stops
denoise on

begin_material
  color 1 .96 .85
  emission 4 3.8 3.3     # this surface is a light
end_material
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/cornell_box.ray"><code>cornell_box.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/still_life.ray"><code>still_life.ray</code></a>; code in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/path.cc"><code>src/path.cc</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/tonemap.h"><code>src/tonemap.h</code></a>.

---
[← Stippling](Feature-Stippling) · [All features](Features) · [Penumbra showcase →](Feature-Penumbra-showcase)
