# Historic gallery (2007)

Renders from the 2007 Advanced Computer Graphics course project, plus the experiments that led there. Click a topic. The `.ray` file named in each caption is the scene it came from where that could be told; the scene files were edited between renders, so a current scene may not reproduce an old image exactly.

Back to the [Home](Home). The project: [Verdigray on GitHub](https://github.com/perplexistential/Verdigray).

## [Early versions (assignments 1-2)](Historic-Early-versions)

<a href="Historic-Early-versions"><img src="images/historic/part1.png" height="160" alt="Early versions (assignments 1-2)"></a>

The first renders from the 2007 Advanced Computer Graphics course: flat spheres, then Phong shading, then polygons and a pyramid. (8 images)

## [Reflection, gloss and refraction](Historic-Reflection-and-refraction)

<a href="Historic-Reflection-and-refraction"><img src="images/historic/assignment_2.png" height="160" alt="Reflection, gloss and refraction"></a>

Mirror reflection, glossy reflection, then refraction through dielectric spheres (assignments 2-4). (25 images)

## [Stochastic super-sampling, glossy blur and motion blur](Historic-Supersampling-and-motion-blur)

<a href="Historic-Supersampling-and-motion-blur"><img src="images/historic/ass3_2.png" height="160" alt="Stochastic super-sampling, glossy blur and motion blur"></a>

Each pixel is split into `n x n` jittered samples (`n` is the `n` value of the view block in the `.ray` file). (19 images)

## [Texture-mapped spheres and tone shading](Historic-Textures-and-tone-shading)

<a href="Historic-Textures-and-tone-shading"><img src="images/historic/texture_sphere_tex.png" height="160" alt="Texture-mapped spheres and tone shading"></a>

Spheres sample a `.ppm` texture (`texture "sphere_tex.ppm"` in the material block); the world-map texture is in [`scenes/`](https://github.com/perplexistential/Verdigray/tree/main/scenes). (22 images)

## [Silhouette edges](Historic-Silhouette-edges)

<a href="Historic-Silhouette-edges"><img src="images/historic/edges_1.png" height="160" alt="Silhouette edges"></a>

Edge lines on spheres and polygons (`edge_color` in the material block): the first step towards the engraving look. (14 images)

## [Ray-traced copperplate engravings](Historic-Copperplate-engravings)

<a href="Historic-Copperplate-engravings"><img src="images/historic/cp_test.png" height="160" alt="Ray-traced copperplate engravings"></a>

The final project: hatching lines from stacked 'lamina' planes, line thickness driven by the ray-traced colour (`hf`, `hb`), see the [paper](https://github.com/perplexistential/Verdigray/blob/main/docs/final-paper-ray_traced_copperplate_engravings.pdf) and the [slides](https://github.com/perplexistential/Verdigray/blob/main/docs/presentation/NPR_final_pres.ppt), after Leister's [Computer Generated Copper Plates](https://github.com/perplexistential/Verdigray/blob/main/docs/references/Leister_Computer_Generated_Copper_Plates.pdf). (31 images)

## [The desert scene](Historic-Desert-scene)

<a href="Historic-Desert-scene"><img src="images/historic/desI.png" height="160" alt="The desert scene"></a>

The scene the author kept coming back to: a pyramid, a sunset, glass spheres and a reflective floor. (17 images)

## [Leftover render outputs](Historic-Leftover-render-outputs)

<a href="Historic-Leftover-render-outputs"><img src="images/historic/lastrender_v1.png" height="160" alt="Leftover render outputs"></a>

`outfile.ppm` files that were left behind in the repo and in the old archives: whatever the last render was when the author saved. (11 images)
