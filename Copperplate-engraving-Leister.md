# Copperplate engraving (Leister)

Back to [Home](Home).

## What it is

Copperplate engraving draws tone with lines: heavy and close in shadow, thin and open in the light. Wolfgang Leister's paper "Computer Generated Copper Plates" (Computer Graphics Forum 13(1), 1994, pp. 69-77) shows how to get that from a ray tracer. For each pixel, the ray's hit point is run through one or two families of parallel planes (laminae). Each plane gives a sawtooth wave, the sawtooths are combined, and a brightness term shifts them: where the result is above 0.5 you see paper, otherwise ink. The tone is carried by line thickness, not grey.

In the code, hatching is `begin_hatch` / `begin_lamina` in a material (parameters in the [README](https://github.com/perplexistential/Verdigray/blob/main/README.md#copperplate-parameters)). The 2007 course project built it; the final paper is [in the repo](https://github.com/perplexistential/Verdigray/blob/main/docs/final-paper-ray_traced_copperplate_engravings.pdf). The old results are in the [Historic gallery](Historic-Copperplate-engravings).

The "paper" is just the colour of the gaps between the lines. In 2026 it (and the ink) became a parameter: see [Copper looks](Copper-looks).

## The check: does our engraving match Leister?

On 2026-12-01 the code was checked line by line against the paper's equations (the full note: [`docs/notes/leister-check.md`](https://github.com/perplexistential/Verdigray/blob/main/docs/notes/leister-check.md)). Two limits: the repo's copy of the paper omits its appendix of parameter values, and its Figure 2 images are substitutes, so the recommended values come from the formulas and Figure 2.

**Verdict: mostly right.** The structure is Leister's: a ray-traced hit point, planar laminae giving a sawtooth, a weighted sum plus the brightness term, then a black/white threshold. There were four deviations from the formulas:

1. The depth-ring term r (Eq.2) was always on, tied to lamina 0's parameters. It mixed concentric depth rings into every hatch. This was the one that changed the renders.
2. The sawtooth for negative plane distances was wrong (discontinuous).
3. The union of two laminae (Eq.4) was wrong, which broke the cross-hatch trick (a negative `c`).
4. The brightness term and r·d0 were added once per lamina instead of once.

**Why it looked "a little wild": mostly the scene parameters, not the code.** Line spacing was far too coarse (4-5 lines across a sphere where Leister's Fig. 2 has 15-20), plane normals pointed at the camera and made concentric ovals, and most of every object was 70-95% ink. The recipe that fixed it: one lamina per object, line spacing about a fifteenth of the object's diameter, plane normals perpendicular to the view, `hb`/`hf` set from the object's measured brightness.

### Check: current parameters, code term off, Leister parameters

Left to right: the scene as it was; the same with the code's ring term neutralised (shows what the code deviation does); and the recommended Leister parameters (shows what the parameters do).

[![Leister check, side by side](images/leister/leister-check-side-by-side.png)](images/leister/leister-check-side-by-side.png)

## The fix, before and after

The code deviations were fixed in commit `5e596e3`: the ring term is now off unless `ring a0 c0 d0` is given (`legacy_rings` restores the old look), the sawtooth is continuous for negative values, the union follows Eq.4, and the tone term is added once. The parser now warns on unknown words in a hatch block (a `#begin_lamina` typo had silently disabled laminae).

Before and after, top to bottom: `ass4_refract_leister` and `desert_1_leister` are unchanged (one lamina, f ≥ 0). `desert_1_1000px` loses its wide ring bands and doubled tone: the pyramid and sphere go from heavy black banding to an even, lighter two-lamina texture. The last row is the cross-hatch, which did not work before.

[![Leister fix, before and after](images/leister/leister-fix-side-by-side.png)](images/leister/leister-fix-side-by-side.png)

## Cross-hatch sphere

Leister's Fig. 2(4): two laminae joined by the union of Eq.4, the second with `c = -1`, so paper shows only where both sawtooths are light. Scene: [`leister_crosshatch.ray`](https://github.com/perplexistential/Verdigray/blob/main/scenes/leister_crosshatch.ray). The key light is at upper left: heavy crossing in shadow, open paper at the highlight.

[![cross-hatch sphere](images/leister/crosshatch-after.png)](images/leister/crosshatch-after.png)

In colour, on the [copper looks](Copper-looks):

<table><tr>
<td align="center"><a href="images/copper/leister_crosshatch_sepia.png"><img src="images/copper/leister_crosshatch_sepia.png" width="260" alt="cross-hatch, sepia"></a></td>
<td align="center"><a href="images/copper/leister_crosshatch_plate.png"><img src="images/copper/leister_crosshatch_plate.png" width="260" alt="cross-hatch, copper plate"></a></td>
<td align="center"><a href="images/copper/leister_crosshatch_verdigris.png"><img src="images/copper/leister_crosshatch_verdigris.png" width="260" alt="cross-hatch, verdigris"></a></td>
</tr></table>
