# Studio and sky lighting

`2026` · feature 29 of 38 · [← Caustics](Feature-Caustics) · [All features](Features) · [Clearcoat, sheen and soft plastics →](Feature-Clearcoat-sheen-and-soft-plastics)

Until now my scenes were lit by a few lamps I placed by hand, against a plain coloured background. The animation studios light their characters differently: with a photograph of a whole surrounding, a photo studio with its softboxes, or an open sky with the sun. Every direction in that photo is a light. Metal and glass reflect it, so the gold spheres show the studio's windows, the chrome shows clouds, and the objects sit in the light as if they were really there.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/hdr-env.png"><img src="images/2026/hdr-env.png" width="800" alt="Four renders. Top left: metal spheres and a brushed copper disc under the scene's own soft box light. Top right: the same spheres in a photo studio, with softbox highlights in the metal. Bottom left: the same spheres under a blue sky with the sun, casting hard shadows, with clouds reflected in the chrome. Bottom right: a glass of red wine inside the studio."></a><br><sub>Top left: the scene's own soft box light (23.9 s). Top right: the studio map (21.6 s). Bottom left: the sky map with the sun (19.5 s). Bottom right: the caustics glass inside the studio (151 s). All 960 px on 8 threads.</sub></td>
</tr>
</table>

## How it works

The photo is an **HDR environment map**: a panorama of everything around the scene that stores real brightness, so the sun can be tens of thousands of times brighter than the sky beside it. A ray that leaves the scene, from the camera or after a bounce off a mirror, glass or a wall, looks up its colour in the panorama.

That alone would be noisy. The sun or a softbox covers a tiny part of the panorama, and a bounce ray only rarely hits it. So at every point it shades, the path tracer also picks a few directions on purpose, choosing bright parts of the panorama more often (importance sampling, as in the pbrt book's image light). It blends these with the bounce rays (multiple importance sampling), so a small sun and a broad sky both come out clean.

The two maps are from [Poly Haven](https://polyhaven.com), free under **CC0**: *Studio Small 09* by Sergej Majboroda, and *Kloofendal 48d Partly Cloudy (Pure Sky)* by Greg Zaal, with sky edits by Jarod Guest. They're too big to keep in the repository, so `make fetch-hdri` downloads them. The `.hdr` reader is Sean Barrett's stb_image.

Not done: the map doesn't send photons through glass, so its caustics come from path tracing alone and are noisier than a lamp's. The wine glass keeps its two lamps for that.

## In the scene file

```
integrator path
environment ../models/hdri/studio_small_09_2k.hdr   # the panorama (Radiance .hdr)
environment_rotate -100        # turn it about the vertical axis, in degrees
environment_intensity 1        # brighter or dimmer
environment_visible on         # off: the camera sees the background colour instead
```

Without an `environment` line, every old scene renders exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_hdr_env.py"><code>make_hdr_env.py</code></a> writes <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/metals_studio.ray"><code>metals_studio.ray</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/metals_sky.ray"><code>metals_sky.ray</code></a>; the code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/env.cc"><code>src/env.cc</code></a>.

---
[← Caustics](Feature-Caustics) · [All features](Features) · [Clearcoat, sheen and soft plastics →](Feature-Clearcoat-sheen-and-soft-plastics)
