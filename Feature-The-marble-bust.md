# The marble bust (finale)

`2026` · feature 48 of 48 · [← Cel shading and ink lines](Feature-Cel-shading-and-ink-lines) · [All features](Features) · [Features →](Features)

The same Aphrodite bust, three ways. They use almost every feature in this story: [OBJ meshes](Feature-OBJ-meshes) for the statue, [subsurface scattering](Feature-Subsurface-scattering) for the marble, [soft shadows](Feature-Soft-shadows) from a big light, [Leister's engraving](Feature-Leister-check-and-fixes) and [colours](Feature-Copper-colours), [stippling](Feature-Stippling), and the [speed work](Feature-Speed) that makes 250,000 triangles quick.

<table>
<tr>
<td valign="top" align="center" width="33%"><a href="images/2026/marble_bust_hero.png"><img src="images/2026/marble_bust_hero.png" width="300" alt="Marble: matte, honed, with a subsurface glow."></a><br><sub>Marble: matte, honed, with a subsurface glow.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/2026/marble_bust_engraving.png"><img src="images/2026/marble_bust_engraving.png" width="300" alt="Engraved: pure dark ink on copper."></a><br><sub>Engraved: pure dark ink on copper.</sub></td>
<td valign="top" align="center" width="33%"><a href="images/2026/marble_bust_stipple.png"><img src="images/2026/marble_bust_stipple.png" width="300" alt="Stippled: dots only."></a><br><sub>Stippled: dots only.</sub></td>
</tr>
</table>

## How it works

Same mesh, same lights; only the material changes. The engraving is matte (`specular 0`) so that the tone comes only from diffuse light, subsurface glow and the soft shadow: the glow thins the lines on the lit cheek and drapery, and the penumbra grades their weight. The stipple uses the same tone, to place dots.

## In the scene file

Each is its own scene; the only difference between them is the material block.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/marble_bust_hero.ray"><code>marble_bust_hero.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/marble_bust_engraving.ray"><code>marble_bust_engraving.ray</code></a>, <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/marble_bust_stipple.ray"><code>marble_bust_stipple.ray</code></a>. Model credit: see [OBJ meshes](Feature-OBJ-meshes).

*End of the story, so far. Back to the [Features](Features) index, or on to the [gallery of 2007 originals](Historic-gallery-2007).*

---
[← Cel shading and ink lines](Feature-Cel-shading-and-ink-lines) · [All features](Features) · [Features →](Features)
