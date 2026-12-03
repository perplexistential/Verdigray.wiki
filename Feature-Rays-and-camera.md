# Rays and the camera

`2007 (college)` · feature 1 of 33 · [← Features](Features) · [All features](Features) · [Spheres and polygons →](Feature-Spheres-and-polygons)

A ray tracer starts here: for every pixel of the picture, shoot a ray out of the eye, through that pixel, into the scene. The nearest thing the ray hits decides the colour. Nothing else yet: no light, no shading, so each sphere is one flat colour.

<table>
<tr>
<td valign="top" align="center" width="100%"><a href="images/2007/part1_flat.png"><img src="images/2007/part1_flat.png" width="500" alt="Five spheres, one ray per pixel. Re-rendered with today's renderer from the 2007 scene file part1.ray (the very first 2007 render of it has since been lost)."></a><br><sub>Five spheres, one ray per pixel. Re-rendered with today's renderer from the 2007 scene file part1.ray (the very first 2007 render of it has since been lost).</sub></td>
</tr>
</table>

## How it works

The camera is a point (the eye) looking at a point (the centre of interest) through a rectangle (the view window). Each pixel is a small square of that rectangle. The ray goes from the eye through the middle of the pixel. For a sphere, finding the hit is a quadratic equation: put the ray into the sphere's equation and keep the smaller positive root. The nearest hit over all objects wins; if nothing is hit, the pixel gets the background colour.

## In the scene file

```
begin_view
  coi    0 0 0      # centre of interest: where the camera looks
  eye    0 0 5      # where the camera is
  up     0 1 0      # which way is up
  vwidth 1          # width of the view window
  aspect 1.0
  xres   400        # picture width in pixels
  focal  1          # distance from the eye to the window
end_view
```

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/part1.ray"><code>part1.ray</code></a>. Output is a plain-text `.ppm`, converted to PNG with ImageMagick.

---
[← Features](Features) · [All features](Features) · [Spheres and polygons →](Feature-Spheres-and-polygons)
