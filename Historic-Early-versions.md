# Early versions (assignments 1-2)

The first renders from the 2007 Advanced Computer Graphics course: flat spheres, then Phong shading, then polygons and a pyramid. Output is the course's `.ppm`, converted to PNG here.

[Historic gallery index](Historic-gallery-2007)

## Larger renders

Click any image for the full-size file.

<table>
<tr>
<td valign="top" width="50%" align="center"><a href="images/historic/part1.png"><img src="images/historic/part1.png" width="400" alt="part1.png"></a><br><sub><b>part1.png</b></sub><br>Assignment 1: five flat-coloured spheres on a grey background. No lights yet, so no shading. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/part1.ray"><code>part1.ray</code></a>.</td>
<td valign="top" width="50%" align="center"><a href="images/historic/part2.png"><img src="images/historic/part2.png" width="400" alt="part2.png"></a><br><sub><b>part2.png</b></sub><br>Assignment 1 part 2: the same spheres with three lights and Phong shading. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/part2.ray"><code>part2.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="50%" align="center"><a href="images/historic/output.png"><img src="images/historic/output.png" width="400" alt="output.png"></a><br><sub><b>output.png</b></sub><br>Part 3: the same spheres with reflectivity on every material, so they reflect each other (also saved as <code>part3.png</code>). Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/part3.ray"><code>part3.ray</code></a>.</td>
<td valign="top" width="50%" align="center"><a href="images/historic/pyramid.png"><img src="images/historic/pyramid.png" width="400" alt="pyramid.png"></a><br><sub><b>pyramid.png</b></sub><br>Polygon test: a pyramid on a slab, flat shading, no reflection. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/pyramid.ray"><code>pyramid.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="50%" align="center"><a href="images/historic/pyramid_black.png"><img src="images/historic/pyramid_black.png" width="400" alt="pyramid_black.png"></a><br><sub><b>pyramid_black.png</b></sub><br>Pyramid with a black ground and reddish background (also saved as <code>pyramid_noStoch_noGloss.png</code> and <code>pyramid_noStoch_noGloss_noAA.png</code>: no stochastic sampling, no gloss, no anti-aliasing). Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/pyramid.ray"><code>pyramid.ray</code></a>.</td>
<td></td>
</tr>
</table>

## Small renders

The 2007 originals are small, so these are shown enlarged (nearest-neighbour, so the pixels stay crisp). Click an image for the original file; where a scene file still exists, a fresh 2026 render sits next to the original.

<table>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/part2_b.png"><img src="images/historic/display/part2_b.png" width="260" alt="part2_b.png"></a><br><sub><b>part2_b.png</b></sub><br>Variant of part 2 with a <code>reflectivity</code> entry on each material. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/part2_alt.ray"><code>part2_alt.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/lab2_pyramid.png"><img src="images/historic/display/lab2_pyramid.png" width="260" alt="lab2_pyramid.png"></a><br><sub><b>lab2_pyramid.png</b></sub><br>The pyramid as rendered in the lab-2 hand-in (before the code was reorganised). Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/pyramid.ray"><code>pyramid.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/sp.png"><img src="images/historic/display/sp.png" width="260" alt="sp.png"></a><br><sub><b>sp.png</b></sub><br>First sphere-field scene. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/sp.ray"><code>sp.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/rerender/sp_2026.png"><img src="images/historic/rerender/sp_2026.png" width="260" alt="sp_2026.png"></a><br><sub><b>sp re-rendered 2026</b></sub><br>Today's renderer on the current <code>sp.ray</code>, 600x600. Next to the 2007 original: the scene file has changed since, so the picture is similar, not identical.</td>
<td></td>
<td></td>
</tr>
</table>

