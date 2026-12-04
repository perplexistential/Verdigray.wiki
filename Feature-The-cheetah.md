# The cheetah

`2026` · feature 38 of 40 · [← Lens character](Feature-Lens-character) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)

I wanted to know if my renderer could make something abstract, elegant and pretty: a cheetah sitting and looking towards the horizon in Africa. Here it is, high on a rock at golden hour, with the sun low over the acacias and the dry grass lit from behind.

<p align="center"><a href="images/2026/cheetah.png"><img src="images/2026/cheetah.png" width="800" alt="A spotted cheetah seen from behind, sitting upright on a rounded rock and looking out over a golden savanna. A crisp low sun sits in the upper right of an amber sky. Flat-topped acacia trees stand as dark shapes in the haze, paler with distance, above hills and fields of dry grass. A warm rim of light runs along the cheetah's back and ears."></a><br><sub>1920 x 1080, path traced, 36 samples a pixel, denoised, with a light vignette and film grain: 261,701 strands of fur and grass, 561 s on 8 threads.</sub></p>

## Four ideas first

Before the big picture I made four small ones, and picked (d), the view from behind.

<p align="center"><a href="images/2026/cheetah-concepts.png"><img src="images/2026/cheetah-concepts.png" width="800" alt="Four small concept pictures of a sitting cheetah at sunset: (a) smooth with short fur, seen from the side; (b) faceted and golden; (c) a silhouette against a huge sun with glowing fur edges; (d) seen from behind, looking over a plain of acacias."></a><br><sub>(a) smooth with short fur, (b) faceted gold, (c) a silhouette against a huge sun, (d) the lookout.</sub></p>

## How it's built

I built it all from code, with no downloaded model or photograph. The cheetah is ellipsoids and tapered capsules melted into one smooth shape (signed distance fields) and turned into a mesh. The spots, tear marks and tail rings are cut into that mesh, and each colour grows its own [fur](Feature-Hair-and-fur). The grass is the same kind of strand, and the sunset sky, sun and clouds are a picture my script paints and then uses as the [light around the scene](Feature-Studio-and-sky-lighting). [Fog](Feature-Fog) makes the haze, and the acacias are grown leaf by leaf, flat dark shapes that get paler the farther away they stand. The finish is a touch of [bloom](Feature-Bloom-and-glare) and [lens character](Feature-Lens-character).

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_cheetah.py"><code>make_cheetah.py</code></a> builds the scene, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/cheetah_hero.sh"><code>cheetah_hero.sh</code></a> renders it.

---
[← Lens character](Feature-Lens-character) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)
