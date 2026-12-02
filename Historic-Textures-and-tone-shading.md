# Texture-mapped spheres and tone shading

Spheres sample a `.ppm` texture (`texture "sphere_tex.ppm"` in the material block); the world-map texture is in [`scenes/`](https://github.com/perplexistential/Verdigray/tree/main/scenes). The `ass4_tex_wrong*` images are the debugging steps before the mapping was right. Tone shading blends warm and cool colours by the surface normal.

[Historic gallery index](Historic-gallery-2007)

## Larger renders

Click any image for the full-size file.

<table>
<tr>
<td valign="top" width="50%" align="center"><a href="images/historic/texture_sphere_tex.png"><img src="images/historic/texture_sphere_tex.png" width="400" alt="texture_sphere_tex.png"></a><br><sub><b>texture_sphere_tex.png</b></sub><br>The texture used by most texture scenes (<code>sphere_tex.ppm</code>, a world map, 800x587). Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/sphere_tex.ppm"><code>scenes/sphere_tex.ppm</code></a>.</td>
<td></td>
</tr>
</table>

## Small renders

The 2007 originals are small, so these are shown enlarged (nearest-neighbour, so the pixels stay crisp). Click an image for the original file.

<table>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/texture_tex1.png"><img src="images/historic/display/texture_tex1.png" width="260" alt="texture_tex1.png"></a><br><sub><b>texture_tex1.png</b></sub><br><code>tex1.ppm</code>, a second texture file (a 400x400 render). Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tex1.ppm"><code>scenes/tex1.ppm</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/texture_tex2.png"><img src="images/historic/display/texture_tex2.png" width="260" alt="texture_tex2.png"></a><br><sub><b>texture_tex2.png</b></sub><br><code>tex2.ppm</code>, a third test texture (200x200). Not referenced by any current scene.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_tex_wrong1.png"><img src="images/historic/display/ass4_tex_wrong1.png" width="260" alt="ass4_tex_wrong1.png"></a><br><sub><b>ass4_tex_wrong1.png</b></sub><br>Texture mapping, wrong: the map radiates from the pole as a starburst. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_tex_wrong2.png"><img src="images/historic/display/ass4_tex_wrong2.png" width="260" alt="ass4_tex_wrong2.png"></a><br><sub><b>ass4_tex_wrong2.png</b></sub><br>Texture mapping, still wrong: seams and streaks. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_2_unnormalizedNormal.png"><img src="images/historic/display/ass4_2_unnormalizedNormal.png" width="260" alt="ass4_2_unnormalizedNormal.png"></a><br><sub><b>ass4_2_unnormalizedNormal.png</b></sub><br>Result of forgetting to normalise the sphere normal before the lookup. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_1.png"><img src="images/historic/display/ass4_1.png" width="260" alt="ass4_1.png"></a><br><sub><b>ass4_1.png</b></sub><br>Texture map on a refractive sphere; textured ground. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_1_b.png"><img src="images/historic/display/ass4_1_b.png" width="260" alt="ass4_1_b.png"></a><br><sub><b>ass4_1_b.png</b></sub><br>A simpler version: texture on the near sphere (also saved as <code>ass4_1 (3).png</code>). Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_2.png"><img src="images/historic/display/ass4_2.png" width="260" alt="ass4_2.png"></a><br><sub><b>ass4_2.png</b></sub><br>Textured sphere, lighter floor. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_3.png"><img src="images/historic/display/ass4_3.png" width="260" alt="ass4_3.png"></a><br><sub><b>ass4_3.png</b></sub><br>Textured sphere, dark glass, reflective floor. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_4.png"><img src="images/historic/display/ass4_4.png" width="260" alt="ass4_4.png"></a><br><sub><b>ass4_4.png</b></sub><br>Textured translucent slab. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_5.png"><img src="images/historic/display/ass4_5.png" width="260" alt="ass4_5.png"></a><br><sub><b>ass4_5.png</b></sub><br>Textured slab with a sphere on top. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_6.png"><img src="images/historic/display/ass4_6.png" width="260" alt="ass4_6.png"></a><br><sub><b>ass4_6.png</b></sub><br>Textured slab, far view. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_7.png"><img src="images/historic/display/ass4_7.png" width="260" alt="ass4_7.png"></a><br><sub><b>ass4_7.png</b></sub><br>Green glass sphere over the blue slab. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/ass4_texture.ray"><code>ass4_texture.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/ass4_8.png"><img src="images/historic/display/ass4_8.png" width="260" alt="ass4_8.png"></a><br><sub><b>ass4_8.png</b></sub><br>The desert scene with a textured pyramid. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/desert.ray"><code>desert.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/no_tone_shading_1.png"><img src="images/historic/display/no_tone_shading_1.png" width="260" alt="no_tone_shading_1.png"></a><br><sub><b>no_tone_shading_1.png</b></sub><br>Before tone shading: plain Phong with a textured small sphere. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/tone_shading_2.png"><img src="images/historic/display/tone_shading_2.png" width="260" alt="tone_shading_2.png"></a><br><sub><b>tone_shading_2.png</b></sub><br>Tone shading, first attempt. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/tone_shading_3.png"><img src="images/historic/display/tone_shading_3.png" width="260" alt="tone_shading_3.png"></a><br><sub><b>tone_shading_3.png</b></sub><br>Tone shading, glass sphere becoming translucent. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/tone_shading_4.png"><img src="images/historic/display/tone_shading_4.png" width="260" alt="tone_shading_4.png"></a><br><sub><b>tone_shading_4.png</b></sub><br>Tone shading, parameters changed. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>.</td>
</tr>
<tr>
<td valign="top" width="33%" align="center"><a href="images/historic/tone_shading_5.png"><img src="images/historic/display/tone_shading_5.png" width="260" alt="tone_shading_5.png"></a><br><sub><b>tone_shading_5.png</b></sub><br>Tone shading, dark variant. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/tone_shading_6.png"><img src="images/historic/display/tone_shading_6.png" width="260" alt="tone_shading_6.png"></a><br><sub><b>tone_shading_6.png</b></sub><br>Tone shading, lighter variant. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>.</td>
<td valign="top" width="33%" align="center"><a href="images/historic/tone_shading_7.png"><img src="images/historic/display/tone_shading_7.png" width="260" alt="tone_shading_7.png"></a><br><sub><b>tone_shading_7.png</b></sub><br>Tone shading, final. Scene: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/tone_shading.ray"><code>tone_shading.ray</code></a>.</td>
</tr>
</table>

