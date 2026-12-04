# Motion blur

`2007 (college)` · feature 8 of 46 · [← Supersampling (anti-aliasing)](Feature-Supersampling) · [All features](Features) · [Refraction (glass) →](Feature-Refraction)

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

## 2026: motion blur in path tracing

My 2007 `time_xform` still worked when I added [path tracing](Feature-Path-tracing-and-filmic-tone), but my [movies](Feature-Movies) never used it: every frame was a perfectly sharp snapshot. Now a movie has a shutter. I say what part of each frame it stays open, and whatever moves in that time smears, along with its shadows and reflections.

<p align="center"><a href="images/2026/motion-blur.png"><img src="images/2026/motion-blur.png" width="800" alt="Six labelled renders in three rows. Top: a three-bladed propeller with red, yellow and blue tips in front of a striped wall, sharp on the left; on the right the blades are see-through curved smears while the hub, post and wall stay sharp. Middle: a veined eyeball facing a framed mirror under a green pyramid, at a normal shutter on the left, and with the eye and its reflection visibly blurred up and down at a much longer shutter on the right. Bottom: close-ups of the top of the eyeball with the shutter closed and half open, which look almost the same, the second with a slightly softer edge."></a></p>

**The propeller** turns five times a second. At 24 frames a second with the shutter open for half of each frame, a blade sweeps 37.5 degrees while it is open. The hub, the post and the wall don't move, so they stay sharp. 480x480, up to 144 samples a pixel, on 8 threads: 15 s sharp, 22 s blurred.

**Dave's eye** is the honest case. In [that movie](Feature-Daves-eye-in-the-mirrors) the eye bobs so gently that in half a frame it moves less than a pixel, so at a normal shutter it looks almost sharp (12 s without blur, 19 s with it). To show that the blur is there, I also left the shutter open for 12 whole frames, which no real movie would do (20 s).

### What changed

**Turning things.** In 2007 a moving object went in a straight line from where it started to where it ended. That is fine for a slide, but the tip of a blade travels in a curve. Now an object can have several positions across the shutter, and it goes in short straight steps between them. My movie script takes four steps by default, enough for the propeller's arcs to look round.

**Finding moving things fast.** I use Intel's [Embree](Feature-Speed) to find what each ray hits, and I now hand it each moving object's position at every step, so it can look for it where it is at that ray's moment.

**Spreading out the moments.** In path mode, the times of a pixel's samples now come from the same evenly spread (Sobol) points I use for other things, so even the first four samples, which decide whether a pixel needs more, cover the whole time the shutter is open.

What doesn't blur yet: the camera (so the orbit around Dave's eye stays sharp), lights, imported meshes, smoke and changing materials.

### In a movie scene

```
begin_animation
  duration 5
  fps 24
  shutter 0.5        # open for half of each frame; 0, the default, is off
  shutter_steps 4    # straight steps while it is open
  ...
end_animation
```

Or from the command line: `./movie.py scenes/movie_propeller.ray --still 0 --shutter 0.5`. With the shutter off, my movies render exactly as before. In a plain scene file, `motion_sphere x y z r` or `motion_transform` (16 numbers, like `transform`) gives an object its next position, and I can repeat either one for more steps.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/movie_propeller.ray"><code>movie_propeller.ray</code></a>, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/motion_blur_sheet.sh"><code>motion_blur_sheet.sh</code></a> renders the picture above. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/movie.py"><code>movie.py</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/src/accel_embree.cc"><code>src/accel_embree.cc</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/surface.cc"><code>src/surface.cc</code></a>.

---
[← Supersampling (anti-aliasing)](Feature-Supersampling) · [All features](Features) · [Refraction (glass) →](Feature-Refraction)
