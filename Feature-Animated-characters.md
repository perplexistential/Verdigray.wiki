# Animated characters

`2026` · feature 48 of 49 · [← Cel shading and ink lines](Feature-Cel-shading-and-ink-lines) · [All features](Features) · [The marble bust (finale) →](Feature-The-marble-bust)

My movies could only animate numbers: a camera orbiting, a propeller spinning, a light moving. Nothing could bend. A character walking is a mesh that changes shape every frame, pushed around by a skeleton in Blender, so I taught the exporter to write an animation and the renderer to play it. The figure below is a test I built for this: a figure made of tubes with a 12-bone skeleton, walking past a wall, three pillars and a crate, in the [cel shading and ink lines](Feature-Cel-shading-and-ink-lines). Everything in it is made by a script, and I give it away (CC0).

<p align="center"><a href="images/2026/walker.mp4"><img src="images/2026/walker.gif" width="480" alt="A cel-shaded figure in a blue shirt and grey trousers walks left to right past a pale wall, three pillars and an orange crate, with ink outlines and a hard shadow on the green ground; the camera follows him."></a><br><sub>48 frames at 24 fps, 640 x 360, rendered on the GPU in one process. Click for the mp4.</sub></p>

<p align="center"><a href="images/2026/walker-contact.jpg"><img src="images/2026/walker-contact.jpg" width="900" alt="Nine frames of the walk: the legs and arms swing, the shadow changes shape, and the pillars and crate slide past as the camera follows."></a><br><sub>Every sixth frame. The legs, arms and shirt bend at the knees, elbows, hips and shoulders. The set never changes.</sub></p>

## How it works

**Export.** With `--animation`, the exporter steps through every frame in Blender and compares what it gets. A mesh that's the same on every frame, like the wall or the crate, is written once, as before. A mesh that changes, like the figure's body bent by its skeleton, gets one file per frame, and the scene reads it with a frame number in its name. Frames where it holds still share a file. Every other number that changes, such as the camera's position and aim, a light, or a material's colour, becomes a [movie track](Feature-Movies) with a key on every frame. That's the idea behind Alembic and USD caches: write the shape once and only what moves after it. I used plain OBJ files, one per frame, because Verdigray already reads OBJ and a few hundred small files are cheap.

**Render.** The scene marks the bending meshes `deforming`. When I render a whole movie in one process (`mray --sequence`, which `movie.py --gpu` uses), the still meshes are read from disk once for the whole movie. On the GPU, each bending mesh gets its own acceleration structure, and only those are rebuilt between frames. The still set keeps its structure and its data on the card, so the GPU only gets sent the parts of the scene that changed. NVIDIA's advice for OptiX is the same: rebuild only the structures that change.

The CPU and the GPU draw the same frames:

<p align="center"><a href="images/2026/walker-gpu-sheet.jpg"><img src="images/2026/walker-gpu-sheet.jpg" width="820" alt="Three frames of the walk, CPU on the left, GPU in the middle, and their difference times four on the right, which is black."></a><br><sub>CPU | GPU | difference x4, frames 0, 24 and 47. Mean ratio 1.000, bias 0.1 of 255.</sub></p>

## How fast

On an RTX 4070 desktop:

| | per frame |
|---|---|
| the walk, one process for the whole movie | 0.35 s (about 60 ms of it on the GPU) |
| the walk, a new process for every frame | 0.70 s (most of it starting CUDA and OptiX) |
| the walk on the CPU (an 8-thread laptop) | 3.0 s |
| the walk in front of a 2-million-triangle backdrop, one process | 1.45 s, sending 0.9 of 176 MB per frame |
| the same, as one process before this change (everything rebuilt and sent every frame) | 1.9 s |
| the same, a new process for every frame | 2.2 s |

The rest of the time with the big backdrop is the computer re-reading each frame's scene and laying its 2 million triangles out for the GPU. That's the next thing to keep between frames.

Old movies don't change. I rendered frames of eight existing movies, on the CPU and the GPU and with motion blur, before and after this change, and every pixel matched. A scene that uses `deforming` gives the bending meshes acceleration structures of their own, so a few pixels where two surfaces touch can come out differently than they would without the word.

## In Blender and the scene file

```sh
blender -b walk.blend --python tools/blender/export_verdigray.py -- out/walk --animation
./movie.py out/walk/scene.ray --cwd out/walk --gpu
```

```
begin_mesh
  file meshes/figure_{frame:04d}.obj     # figure_0000.obj, figure_0001.obj, ...
  deforming                              # changes shape from frame to frame
  begin_material
    ...
  end_material
end_mesh
```

A string property named `verdigray` on a Blender material is copied into its material word for word, which is how the figure gets `tone_bands` and its ink lines. Motion blur on a bending mesh isn't there yet: it would need the mesh's shape at two moments inside each frame. Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/blender/make_walker.py"><code>make_walker.py</code></a> (the test figure and set) and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/blender/export_verdigray.py"><code>export_verdigray.py</code></a>. The details are in the [README](https://github.com/perplexistential/Verdigray#animation).

---
[← Cel shading and ink lines](Feature-Cel-shading-and-ink-lines) · [All features](Features) · [The marble bust (finale) →](Feature-The-marble-bust)
