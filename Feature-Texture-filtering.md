# Texture filtering

`2026` · feature 46 of 49 · [← Dave's eye in the mirrors](Feature-Daves-eye-in-the-mirrors) · [All features](Features) · [Cel shading and ink lines →](Feature-Cel-shading-and-ink-lines)

When a textured floor or wall runs off into the distance, each pixel covers more and more of the picture painted on it: dozens of bricks, a whole patch of bark. Until now my ray tracer looked the texture up at a single point per sample and hoped. In a still that just looks a bit gritty. In a movie it's worse: as the camera moves, the point lands on a different speck every frame, and the far end of the floor shimmers and crawls. Now every lookup knows how much of the texture its pixel covers and averages over that patch, on the CPU and on the GPU.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/texture-filter-dolly.mp4"><img src="images/2026/texture-filter-dolly.gif" width="800" alt="Two copies of the same short movie side by side: the camera slides low along a red brick wall over a bark floor that runs to the horizon. On the left, the far floor and the far bricks fizz with bright and dark specks that change every frame. On the right, the same areas are calm and smooth, and the bricks near the camera are just as sharp as on the left."></a><br><sub>The test shot: the camera dollies along a brick wall over a bark floor, both seen at a grazing angle, 48 frames. Left: <code>--texture-filter off</code>, the renderer as it was. Right: filtered, the new default. Whitted shading with 2 x 2 samples a pixel, as most of my movies use. Near the horizon, the change from one frame to the next that isn't the camera's motion drops by half (12.5 to 6.4 grey levels on average). Click for the full 1280 x 360 mp4.</sub></td>
</tr>
</table>

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/texture-filter-zoom.png"><img src="images/2026/texture-filter-zoom.png" width="800" alt="A close-up of one movie frame where the wall meets the floor near the horizon, before and after. On the left, the floor is a field of grey and white speckles and the far bricks are noisy. On the right, the floor shows soft streaks of bark colour and the far bricks blend smoothly."></a><br><sub>One frame near the horizon, three times bigger. Left: point samples. Right: filtered.</sub></td>
</tr>
</table>

## How it works

**How big is a pixel down there?** Every camera ray now brings along two neighbours, shifted a fraction of a pixel to the right and down. Where the main ray hits a surface, I find where the neighbours would hit the same flat patch. That gives the little parallelogram of surface the pixel covers. Far away or at a grazing angle it's long and thin, close up it's tiny. On a triangle with texture coordinates, I turn the parallelogram into an ellipse on the image. These are *ray differentials* (Homan Igehy, "Tracing Ray Differentials", SIGGRAPH 1999), done the way Matt Pharr, Wenzel Jakob and Greg Humphreys do them in *Physically Based Rendering* (4th edition, pbrt-v4). Before writing anything I also read how Mitsuba 3 and OpenImageIO filter, and pbrt-v4's was the one to follow.

**Mirrors and glass carry it on.** When a ray bounces off a perfect mirror or goes through clear glass, its neighbours bounce too, using the curve of the surface, so a brick wall seen in a chrome ball is filtered as well. After a rough, diffuse bounce the light is blurry anyway, and lookups go back to single points, as before.

**Images: a mipmap and an elliptical filter.** For each image I keep a stack of smaller copies, each half the size of the one before, down to one pixel. A lookup picks the copy whose pixels match the ellipse's narrow side and adds up the pixels inside the ellipse, weighted by a Gaussian. That's *EWA* (elliptically weighted averaging, Paul Heckbert, 1989), as pbrt-v4 does it, with the ellipse at most 8 times longer than it is wide. This is anisotropic filtering, the same idea as the "16x anisotropic" setting in games: a floor at a grazing angle stays sharp across and smooth along, instead of going blurry both ways. Colour maps and normal maps both use it.

**Marble, wood and checks.** My solid textures (marble, wood, noise, the checker) are made of layers of finer and finer detail. When a layer's detail is smaller than the pixel, I fade it out and use its average instead, which is the trick from pbrt's earlier editions. A checker gets the exact average of the squares under the pixel. Bump from those patterns is softened by the same amount.

**On the GPU too.** `mray --gpu` does all of this in the same way. The two match within about one grey level on every textured scene I tested.

**And off again.** `texture_filter off` in a scene, or `--texture-filter off` on the command line, puts the old point samples back, and the image is the same file as before, byte for byte. I checked that on twelve scenes, with both kinds of sampling. Scenes without image or solid textures don't change at all, filter or not. The old 2007 `texture` command (PPM pictures on spheres) is still point sampled.

**What it costs.** In the chrome-and-glass test below at 1920 x 1080, where nearly every pixel is a texture lookup, the CPU takes 0.9 s instead of 0.5 s, and the GPU traces in 37 ms instead of 29 ms. The movie above took the same time either way on the GPU, 24 s for 48 frames.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/texture-filter-spheres.png"><img src="images/2026/texture-filter-spheres.png" width="800" alt="The brick wall and bark floor again, now with a chrome ball and a small glass ball on the floor and two balls in the distance, one checkered black and white and one of white marble. The left and right images look almost the same; on the right the far floor and wall are smoother."></a><br><sub>Mirror, glass and solid textures. Left: off. Right: filtered. The bricks in the chrome ball, the wall seen through the glass, and the distant checker and marble are all filtered.</sub></td>
</tr>
</table>

## In the scene file

Nothing to add: it's on by default. To turn it off for a scene:

```
texture_filter off
```

or for one render, `mray --texture-filter off`, and for a whole movie, `./movie.py scenes/texture_filter_dolly.ray --texture-filter off`.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/texture_filter_dolly.ray"><code>texture_filter_dolly.ray</code></a> (the movie) and <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/texture_filter_spheres.ray"><code>texture_filter_spheres.ray</code></a>. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/texfilter.h"><code>src/texfilter.h</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/src/image_texture.cc"><code>src/image_texture.cc</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/procedural_texture.cc"><code>src/procedural_texture.cc</code></a>, and for the GPU <a href="https://github.com/perplexistential/Verdigray/blob/main/src/gpu/shared/texture.h"><code>src/gpu/shared/texture.h</code></a>.

---
[← Dave's eye in the mirrors](Feature-Daves-eye-in-the-mirrors) · [All features](Features) · [Cel shading and ink lines →](Feature-Cel-shading-and-ink-lines)
