# New renders (2026)

The set produced by `make gallery-render` (list: [`gallery-scenes.txt`](https://github.com/ThatsAMorais/Verdigray/blob/main/gallery-scenes.txt)). Every scene was rendered once on 2026-12-01 at its own default settings: the scene file's size and sample count, Embree acceleration, adaptive supersampling, all 8 cores of one desktop CPU. Times are wall-clock for the whole render.

Back to [Home](Home).

## engraved_city, 1280x800, 4.6 s
[![engraved_city](images/new/engraved_city.png)](images/new/engraved_city.png)

About 270 engraved towers (8.6k triangles), glass and chrome spheres, a mirror floor and a sunset. Scene: [`engraved_city.ray`](https://github.com/ThatsAMorais/Verdigray/blob/main/scenes/engraved_city.ray). See it in six colour schemes on [Copper looks](Copper-looks).

## desert_1_1000px, 1000x1000, 2.1 s
[![desert_1_1000px](images/new/desert_1_1000px.png)](images/new/desert_1_1000px.png)

The author's desert at 1000 px: an engraved pyramid and sphere, refraction, a textured floor and a motion-blurred sun. Scene: [`desert_1_1000px.ray`](https://github.com/ThatsAMorais/Verdigray/blob/main/scenes/desert_1_1000px.ray). Its hatching changed with the Leister fix: see [Copperplate engraving (Leister)](Copperplate-engraving-Leister).

## ass4_refract, 500x500, 0.4 s
[![ass4_refract](images/new/ass4_refract.png)](images/new/ass4_refract.png)

Copperplate engraving of refracting glass spheres over an engraved block. Scene: [`ass4_refract.ray`](https://github.com/ThatsAMorais/Verdigray/blob/main/scenes/ass4_refract.ray).

## heavy_field, 300x300, 0.3 s
[![heavy_field](images/new/heavy_field.png)](images/new/heavy_field.png)

A 3200-triangle terrain and 100 cubes, a textured sphere and motion blur. It took 92.7 s before the BVH and Embree work: see [Speed](Speed). Scene: [`heavy_field.ray`](https://github.com/ThatsAMorais/Verdigray/blob/main/scenes/heavy_field.ray).

## pyramid, 500x500, 1.9 s
[![pyramid](images/new/pyramid.png)](images/new/pyramid.png)

Blurred reflections and textures, with 25% of the pixels fully sampled. Scene: [`pyramid.ray`](https://github.com/ThatsAMorais/Verdigray/blob/main/scenes/pyramid.ray).

## triforce, 600x600, 0.4 s
[![triforce](images/new/triforce.png)](images/new/triforce.png)

Polygons and translucency. Scene: [`triforce.ray`](https://github.com/ThatsAMorais/Verdigray/blob/main/scenes/triforce.ray).
