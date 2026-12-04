# Hair and fur

`2026` · feature 35 of 38 · [← Smoke, steam and light shafts](Feature-Smoke-steam-and-light-shafts) · [All features](Features) · [Iridescence →](Feature-Iridescence)

<p align="center"><a href="images/2026/hair-fur-creature.png"><img src="images/2026/hair-fur-creature.png" width="600" alt="A small fox-like animal made of furry cubes, sitting on a tan paper backdrop. It has a russet orange back, a cream muzzle, chest, paws and tail tip, dark tufts on its square ears, a black nose and two round glossy black eyes. Its bushy tail curls out to one side and it casts a soft shadow."></a><br><sub>I built this little fox from 15 cubes and covered every one in fur, 106,700 strands in all, because fur doesn't have to grow on a ball.</sub></p>

Hair was the last item on my list, and the hardest thing to fake. Everything else in my renderer is a smooth surface: a sphere, a polygon, a mesh. A head of hair is a hundred thousand fibres, each thinner than a pixel. And a fibre doesn't reflect light like a surface does. Light bounces off the outside, goes straight through, or goes in, bounces off the far wall and comes back out. That last path picks up the hair's colour on the way. This is why blonde hair has a white shine *and* a golden one just below it. Now I can grow hair and fur on a sphere, a patch or a mesh, and shade every strand like a real fibre.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/hair-furball.png"><img src="images/2026/hair-furball.png" width="390" alt="A round ball of ginger and cream fur on a grey floor against a black background. Thousands of short curly strands stick out in little tufts. The edges are light and wispy, and the middle is darker where the fur shades itself."></a><br><sub>A fur ball: 40,000 short, curly strands grown on a sphere and pulled together into tufts. Lit only by the studio photo. 480x480 on 8 threads: 73 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/hair-swatches.png"><img src="images/2026/hair-swatches.png" width="390" alt="Three swatches of long straight hair, blonde, brown and black, side by side against a black background. Each curves forward over the top and falls straight down. Where they bend there is a band of shine: pale gold on the blonde, orange on the brown, white on the black."></a><br><sub>Blonde, brown and black: the same 6,000 strands each. Only the amount of melanin changes. The shine at the bend is golden on the blonde and orange on the brown. 52 s.</sub></td>
</tr>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/hair-rug.png"><img src="images/2026/hair-rug.png" width="390" alt="A red shag rug on a pale grey floor, seen from above at an angle. Its surface is a dense mass of short red fibres leaning every which way, with lighter tips catching the light."></a><br><sub>A shag rug: 60,000 short fibres on a rectangle, given a red colour directly instead of melanin. 185 s.</sub></td>
<td valign="top"></td>
</tr>
</table>

## How it works

**The strands.** I don't model hair by hand. I tell the renderer where to grow it and what it should look like: how many strands, how long, how thick at the root and the tip, how curly, how much the tips gather into clumps, and how much gravity bends them. Each strand is a smooth curve through a few points. Intel's Embree library, which already finds what my rays hit, has a shape made for exactly this: a round tube that follows a curve and gets thinner toward the tip. It handles tens of thousands of strands without trouble.

One thing surprised me. When a ray left a strand, Embree found the far wall of the same strand right away, so the hair shadowed itself from the inside. The fix was to make each ray skip the bit of strand it just left. The shading already takes care of light passing through the fibre.

**The shading.** A hair fibre is a tiny glass tube with pigment inside, and the surface is covered in overlapping scales like roof tiles. Light comes back from it along three main paths:

- **R:** it bounces off the outside. This is the white shine.
- **TT:** it goes in one side and out the other. This is why light hair glows when it's lit from behind.
- **TRT:** it goes in, bounces off the inside of the far wall and comes back out. It passes through the pigment twice, so it comes out coloured. The scales tilt it, so it sits a little below the white shine.

The model I use is from Chiang, Bitterli, Tappan and Burley, [A Practical and Controllable Hair and Fur Model for Production Path Tracing](https://doi.org/10.1111/cgf.12830) (2016), which builds on Marschner and colleagues' [Light Scattering from Human Hair Fibers](https://doi.org/10.1145/882262.882345) (2003). Its colour comes from two pigments, the ones real hair has: eumelanin (brown to black) and pheomelanin (red). Black hair has a lot of eumelanin, blonde has a little, and red hair adds pheomelanin.

I didn't derive the maths again. I ported the code from [pbrt-v4](https://github.com/mmp/pbrt-v4)'s `HairBxDF` by Matt Pharr, Wenzel Jakob and Greg Humphreys (Apache License 2.0), with a credit in the source.

Hair only works in path tracing. The 2007 renderer has no hair model, so it draws the strands as plain shiny tubes.

## In the scene file

```
begin_hair
  on_previous                   # grow on the sphere, poly or mesh just above;
                                #  or: on_sphere X Y Z R, or on_rect CORNER EDGE1 EDGE2
  count 40000                   # strands
  length 0.42
  length_jitter 0.35            # some longer, some shorter
  root_width 0.014              # thickness at the root and the tip
  tip_width 0.002
  spread 0.35                   # how far from straight out each strand starts
  curl 0.035                    # a corkscrew this wide
  curl_turns 1.5
  clump 0.35                    # pull the tips together into tufts
  gravity 0.15                  # bend down
  begin_material
    eumelanin 0.2               # brown-black pigment: blonde 0.3, brown 1.3, black 8
    pheomelanin 0.45            # red pigment
    hair_roughness 0.35         # how soft the shine is
  end_material
end_hair
```

`hair_color R G B` sets a colour directly instead of the pigments. Scenes without hair render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_hair.py"><code>make_hair.py</code></a> writes the three scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/hair_sheet.sh"><code>hair_sheet.sh</code></a> renders them. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/hair.cc"><code>src/hair.cc</code></a> (the strands) and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/hair_bsdf.h"><code>src/hair_bsdf.h</code></a> (the shading).

---
[← Smoke, steam and light shafts](Feature-Smoke-steam-and-light-shafts) · [All features](Features) · [Iridescence →](Feature-Iridescence)
