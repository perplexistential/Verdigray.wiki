# Spheres and polygons

`2007 (college)` · feature 2 of 28 · [← Rays and the camera](Feature-Rays-and-camera) · [All features](Features) · [Phong lighting and shading →](Feature-Phong-lighting-and-shading)

Two kinds of shape: round ones and flat-sided ones. Spheres give the glossy balls in nearly every picture. Polygons give the slabs, the cubes and the pyramids.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/historic/pyramid.png"><img src="images/historic/pyramid.png" width="400" alt="2007: a polygon pyramid on a slab, flat colours, no reflection. Scene: pyramid.ray."></a><br><sub>2007: a polygon pyramid on a slab, flat colours, no reflection. Scene: pyramid.ray.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/historic/a4_6.png"><img src="images/historic/a4_6.png" width="400" alt="2007: a six-sided block made of polygons (glass was added later). Scene: block_corners.ray."></a><br><sub>2007: a six-sided block made of polygons (glass was added later). Scene: block_corners.ray.</sub></td>
</tr>
</table>

## How it works

A sphere is a centre and a radius. A polygon object is a list of corner points (vertices) and faces that name which corners make each flat face; a `transform` matrix moves, scales and turns the whole object. A ray finds a face by hitting the face's plane and checking that the hit point is inside the face's outline. Both shapes hand back the hit point and the surface direction (the normal), which every later feature builds on.

## In the scene file

```
begin_sphere
  position 0 0 0
  radius 1.1
  begin_material
    color .9 0 0
  end_material
end_sphere

begin_poly
  vertex  0  1  0     # 0   the tip
  vertex  1 -1  1     # 1   four base corners follow ...
  vertex  1 -1 -1     # 2
  vertex -1 -1 -1     # 3
  vertex -1 -1  1     # 4
  poly 1 4 0          # a face = list of vertex numbers
  poly 2 1 0
  poly 4 3 2 1        # the bottom
  begin_material
    color .6 .5 .8
  end_material
end_poly
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/pyramid.ray"><code>pyramid.ray</code></a>.

---
[← Rays and the camera](Feature-Rays-and-camera) · [All features](Features) · [Phong lighting and shading →](Feature-Phong-lighting-and-shading)
