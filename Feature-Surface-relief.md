# Surface relief

`2026` · feature 33 of 41 · [← Dispersion](Feature-Dispersion) · [All features](Features) · [Smoke, steam and light shafts →](Feature-Smoke-steam-and-light-shafts)

Real surfaces are rough: brick has deep mortar lines, bark has ridges and cracks, and hammered copper is covered in little dents. Until now my surfaces were perfectly smooth, with a picture painted on them at most. Now they can have bumps and grooves that catch a low, raking light, in three ways: a normal map that fools the lighting, a bump from a procedural pattern, and real displacement that moves the geometry.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2026/surface-relief-brick.png"><img src="images/2026/surface-relief-brick.png" width="800" alt="Three identical brick wall panels side by side, lit from the far left by a low light. The left one is flat, just a photo of bricks. The middle one has slightly lit left brick edges and shaded mortar. The right one has deep mortar grooves in shadow and bricks that stand out with lit edges, and its outline is bumpy."></a><br><sub>The same 2 x 2 m brick wall three times, with a low light from the left. Left: the colour image only. Middle: plus a normal map. Right: displaced, so the bricks really stick out (0.1 m, 131,072 triangles), plus the normal map. 560x560 each on 8 threads: 18 s, 26 s and 29 s; building the displaced wall takes 0.3 s.</sub></td>
</tr>
</table>

<table>
<tr>
<td valign="top" align="center" width="66%"><a href="images/2026/surface-relief-copper.png"><img src="images/2026/surface-relief-copper.png" width="520" alt="Two copper balls on a grey floor. The left one is polished and smooth, with clean reflections of the studio lamps. The right one is covered in irregular dents that break its reflections into many small bright patches."></a><br><sub>Copper, polished and hammered. The dents are a noise pattern used only as a bump. 28 s and 30 s.</sub></td>
<td valign="top" align="center" width="34%"><a href="images/2026/surface-relief-bark.png"><img src="images/2026/surface-relief-bark.png" width="260" alt="A standing log covered in grey-brown bark with green moss patches, lit from the left. Deep vertical cracks and ridges catch the light, and the edge of the log is rough."></a><br><sub>Bark on a log: colour, normal map and displacement. 15 s.</sub></td>
</tr>
</table>

## How it works

**Image textures and normal maps.** A 3D model can carry texture coordinates that pin an image onto its surface. I read PNG and JPEG images with Sean Barrett's stb_image and wrap them around the model. A colour image sets the colour. A *normal map* is an image whose red and green say which way the surface should tilt at each point. It doesn't change the shape, only the direction the lighting sees, so a flat wall lights up like rough brick. To know which way "right" and "up" in the image point on a curved model, I work out a tangent at every corner from the texture coordinates. The idea is MikkTSpace, Morten Mikkelsen's standard (2008), in a simpler form.

**Bump on any material.** My procedural textures (marble, wood, noise) could already tilt the surface with `bump`. Now that also works with path tracing on every material: plain, the [soft plastics and clearcoat](Feature-Clearcoat-sheen-and-soft-plastics), and the metals from [studio and sky lighting](Feature-Studio-and-sky-lighting), which is how the copper ball gets hammered. A tilted surface can light itself from directions that are really behind the wall, which makes black spots and hard edges where light meets shadow. I fixed that with Chiang, Li and Burley's "Taming the Shadow Terminator" (SIGGRAPH 2019), the same fix Blender's Cycles uses.

**Displacement.** A normal map is only a trick: the outline stays straight and nothing casts a real shadow. Displacement does the real thing. When the model loads, I cut every triangle into four, again and again, and then move each corner in or out by a height image. The middle brick wall and the right one use the same normal map, but only the displaced one has mortar lines that fall into shadow.

The brick and bark images are **Red Brick 03** and **Bark Brown 02** by Rob Tuytel from [Poly Haven](https://polyhaven.com), free under CC0. They're not in the repository: `make fetch-textures` downloads them.

## In the scene file

```
begin_mesh
  file "../models/relief/panel.obj"   # needs texture coordinates
  displace ../models/textures/red_brick_03_disp_1k.png 0.1   # height image, metres
  subdivide 8                         # split each triangle into 4, 8 times
  begin_material
    ambient .1 .1 .1
    phong 5
    texture_map ../models/textures/red_brick_03_diff_1k.png
    normal_map ../models/textures/red_brick_03_nor_gl_1k.png strength 1
    uv_scale 1 1                      # how often the images repeat
  end_material
end_mesh
```

And for hammered copper, a bump inside a metal:

```
begin_material
  metal copper
  roughness 0.12
  begin_texture noise
    scale 9
    octaves 2
    bump 0.35
  end_texture
end_material
```

Scenes without any of these render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_surface_relief.py"><code>make_surface_relief.py</code></a> writes the models and the six scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/surface_relief_sheet.sh"><code>surface_relief_sheet.sh</code></a> renders them. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/image_texture.h"><code>src/image_texture.h</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/mesh.cc"><code>src/mesh.cc</code></a>.

---
[← Dispersion](Feature-Dispersion) · [All features](Features) · [Smoke, steam and light shafts →](Feature-Smoke-steam-and-light-shafts)
