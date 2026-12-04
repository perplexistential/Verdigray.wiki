# Smoke, steam and light shafts

`2026` · feature 34 of 36 · [← Surface relief](Feature-Surface-relief) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)

My [fog](Feature-Fog) was the same everywhere: an even haze that filled the whole scene. Real air isn't like that. Steam curls up off a cup of tea and thins out as it rises. A cloud is thick in the middle, ragged at the edges, and dark underneath where it shades itself. Now I can put a patch of uneven smoke, steam or cloud anywhere in a scene. And because haze is now worth looking at, I added spotlights and lit it with beams: sun through window slats, and a stage light's cone.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/volumes-steam.png"><img src="images/2026/volumes-steam.png" width="390" alt="A white cup of tea on a brown table against a black background. A wispy column of white steam rises from the cup, broken into curls and gaps, and thins out toward the top."></a><br><sub>Steam from a cup of tea, lit by the studio photo and a light from behind, which steam scatters forward toward the camera. 480x480 on 8 threads: 17 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/volumes-cloud.png"><img src="images/2026/volumes-cloud.png" width="390" alt="A white puffy cloud in a blue sky above a dark green horizon. Its top and right edges are bright where the sun hits them, and its lower parts and the folds between its puffs are grey."></a><br><sub>A cloud of four noisy puffs, with the sun high behind it to the right. The bright edges and the grey base come from the cloud shading itself. 388 s: light bounces around inside it many times.</sub></td>
</tr>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/volumes-shafts.png"><img src="images/2026/volumes-shafts.png" width="390" alt="A dark, hazy room. Bright sunlight comes through a window with vertical slats in the left wall. A glowing wedge of light runs from the window down to the floor, where it makes a pattern of bright stripes."></a><br><sub>Sun through a slatted window into a hazy room. The haze glows where the sunlight passes through it. 86 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/volumes-spot.png"><img src="images/2026/volumes-spot.png" width="390" alt="A dark stage with a copper ball on the floor. A spotlight above shines straight down in a clear cone of light through the haze, making a bright round pool on the floor with the ball's shadow in it."></a><br><sub>A spotlight's cone in haze, over a copper ball. 46 s.</sub></td>
</tr>
</table>

## How it works

**Where the smoke is.** I put a volume in a box or a sphere and say how thick it is. To make it uneven, I reuse the noise behind my marble and wood textures: Ken Perlin's noise, layered at finer and finer sizes. A *threshold* turns the thin parts into clear air, so the edges break into wisps instead of fading like a ball of fog. A steam plume also fades with height and gets narrower toward the cup.

**How light gets through it.** A ray going through smoke doesn't know where it will hit a droplet, because the density changes from point to point. I use *delta tracking*, which goes back to Woodcock in 1965. The ray takes random steps as if the smoke were as thick everywhere as at its thickest point. At each step it compares the real thickness there with the thickest and decides whether the hit is real. If not, it keeps going. To find out how much light reaches a point through the smoke, *ratio tracking* takes the same kind of steps and dims the light a little at each one. Both come from pbrt-v4, and from Novák and colleagues' survey [Monte Carlo methods for volumetric light transport simulation](https://wojtek.cs.dartmouth.edu/publications/novak18monte.html) (2018). Every point in the smoke looks for the lights through the rest of the smoke, which is why the cloud has a dark base and bright edges.

**Light shafts.** Beams are just haze plus something that blocks part of the light. The sun panel is the old fog in a room whose only opening is a slatted window. For the stage I gave my lights a cone: a spotlight's angle, and how softly its edge fades.

One thing surprised me. In a dark room full of haze, my renderer decided too early that a pixel was finished, and the noise reduction turned what was left into black scribbles. Taking the full number of samples in every pixel fixed it.

## In the scene file

```
begin_volume
  box -1 0.6 -1  1 4.2 1        # or: sphere X Y Z RADIUS
  density 20                    # how thick it is at its thickest
  albedo .97 .97 .97            # its colour
  g 0.45                        # > 0 sends light forward, so steam glows against a back light
  density_noise 2.4 5 1.3       # noise size, layers, swirl
  density_threshold 0.2         # thin parts become clear air
  height_falloff 2.2            # thinner as it rises
  taper 0.6                     # narrower at the bottom
  offset 0 -1.3 0               # move the noise; animate it with {expressions} in a movie
end_volume

begin_light
  position 0.4 4.2 -0.6
  color 2.6 2.4 2.0
  spot_direction -0.08 -1 0.12
  spot_angle 22                 # half the cone's angle, in degrees
  spot_falloff 4                # the soft edge
end_light
```

Scenes without any of these render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_volumes.py"><code>make_volumes.py</code></a> writes the cup and the four scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/volumes_sheet.sh"><code>volumes_sheet.sh</code></a> renders them. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/volume.cc"><code>src/volume.cc</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/path.cc"><code>src/path.cc</code></a>.

---
[← Surface relief](Feature-Surface-relief) · [All features](Features) · [Dave's eye in the mirrors →](Feature-Daves-eye-in-the-mirrors)
