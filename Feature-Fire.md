# Fire

`2026` · feature 38 of 41 · [← Lens character](Feature-Lens-character) · [All features](Features) · [The cheetah →](Feature-The-cheetah)

My [smoke and steam](Feature-Smoke-steam-and-light-shafts) only took light in. Now it can give light out, like a flame. The bottom of a fire is hot and glows yellow-white; higher up the gas cools to orange, then red, then stops glowing and drifts away as dark smoke. The flames light the logs, the ground and the smoke above them, and in a movie they lick and flicker.

<p align="center"><a href="images/2026/fire-campfire-loop.gif"><img src="images/2026/fire-campfire-loop.gif" width="480" alt="A looping animation of a small campfire at dusk: orange flames lick up from a teepee of dark logs in a ring of stones, a grey column of smoke rises into a purple sky, and the ground around the fire flickers with orange light."></a><br><sub>A campfire at dusk, two seconds, looping. 48 frames at 480x480, about 15 s each on 8 threads.</sub></p>

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/fire-campfire.png"><img src="images/2026/fire-campfire.png" width="390" alt="A still of the campfire: five thick dark logs leaning together in a ring of stones, red-orange flames between them, a column of smoke above, and the ground lit orange near the fire, fading into darkness further out."></a><br><sub>The campfire: the light falls off with distance across the ground, and the logs cast shadows. 16 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/fire-candle.png"><img src="images/2026/fire-candle.png" width="390" alt="A candle on a dark wooden table beside a cream cup. The flame is a teardrop, yellow-white in the middle and orange at its tip, with a little blue at its base and a soft glow around it. The wax, the cup and the table are lit warmly; the candle throws a dark circle of shadow around its own foot."></a><br><sub>A candle on a dark table: a teardrop flame with a blue base and a soft glow. 18 s.</sub></td>
</tr>
</table>

The two side by side, as rendered: [fire.png](images/2026/fire.png).

## How it works

**Heat, not paint.** I don't colour the flames by hand. Each fire has a temperature at its base and at its top, and the heat falls off as the gas rises and toward its sides, so a flame comes to a point. The same noise that shapes the smoke pushes tongues of heat up into the cooler air. Moving the noise over time is what makes the flames lick and rise.

**Colour from physics.** The colour at each point is the colour of a glowing hot object at that temperature: Planck's law, run through the curves for how the eye sees colour. Around 1000 kelvin that is a deep orange-red, around 2000 kelvin a candle's yellow-orange, and around 6500 kelvin white. My numbers match Mitchell Charity's well-known table of blackbody colours. Brightness rises steeply with temperature, so the hot core outshines the cooler tips, and below about 800 kelvin the gas stops glowing and is just smoke.

**Lighting the scene.** A path tracer would find a small fire only now and then, when a bounce happens to hit it, so everything near the fire came out speckled. Instead I put a small light inside the fire, the same colour as the flame, and let it light the scene. I count the flame's own glow only where that light can't stand in for it, so nothing is lit twice. My lights used to give the same light at any distance, which made the ground as bright a metre away as right beside the fire. Now a light can fall off with distance, as real light does.

**Not everything is a blackbody.** A real candle flame is blue at the bottom, where the gas burns cleanly. A glowing hot object is never blue, so that blue is a second, tiny glowing volume of its own.

**A loop that doesn't jump.** The noise drifts on forever and never comes back to where it started, so two seconds of it doesn't loop. I render four seconds and fade the second half into the first, so the end of the loop meets its start.

**One catch.** At first I made the log ends glow too, as glowing surfaces. Inside the flames they came out as a flat white patch, so now they are plain orange, lit up by the fire beside them.

## In the scene file

```
begin_volume
  box -0.34 0.0 -0.34  0.34 1.0 0.34
  density 10
  density_noise 4.5 4 1.1
  offset 0 {-1.9*t} 0          # in a movie: the flames rise
  edge_falloff 1
  temperature 1950 500         # kelvin at the base and the top
  temperature_noise 0.3        # how far the noise pushes the flames up
  emission 14 14 14            # brightness
  light_proxy                  # a light inside lights the scene for it
end_volume

begin_light
  position 0 0.38 0
  radius 0.16
  blackbody 1800 8             # the colour of an 1800 K flame, times 8
  falloff 1                    # darker with distance: 8 is its light 1 m away
end_light
```

All of it is off unless asked for, and older scenes render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_fire.py"><code>make_fire.py</code></a> writes the scenes, <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/fire_sheet.sh"><code>fire_sheet.sh</code></a> renders the stills and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/fire_gif.sh"><code>fire_gif.sh</code></a> the loop. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/volume.cc"><code>src/volume.cc</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/spectrum.h"><code>src/spectrum.h</code></a>.

---
[← Lens character](Feature-Lens-character) · [All features](Features) · [The cheetah →](Feature-The-cheetah)
