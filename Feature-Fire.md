# Fire

`2026` · feature 38 of 49 · [← Lens character](Feature-Lens-character) · [All features](Features) · [The cheetah →](Feature-The-cheetah)

My [smoke and steam](Feature-Smoke-steam-and-light-shafts) only took light in. Now it can give light out, like a flame. The bottom of a fire is hot and glows yellow-white; higher up the gas cools to orange, then red, then stops glowing and drifts away as dark smoke. The flames light the logs, the ground and the smoke above them, and in a movie they lick and flicker.

<p align="center"><a href="images/2026/fire-campfire-loop.gif"><img src="images/2026/fire-campfire-loop.gif" width="480" alt="A looping animation of a campfire at dusk: thin yellow and orange ribbons of flame rise from a teepee of logs over glowing coals in a ring of stones, tearing off in red tips, with smoke drifting up into a deep blue sky and flickering orange light on the ground."></a><br><sub>A campfire at dusk, two seconds, looping. 24 frames, cross-faded from 48 rendered at 320x320, about 29 s each on 8 threads.</sub></p>

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/fire-campfire.png"><img src="images/2026/fire-campfire.png" width="390" alt="A still of the campfire: tall folded ribbons of yellow-orange flame rise from leaning logs, with glowing coals beneath, a ring of lit stones around, smoke above against a blue dusk sky, and orange light on the ground fading into darkness."></a><br><sub>The campfire: ribbons of flame, and firelight on the logs, the stones and the ground. 84 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/fire-candle.png"><img src="images/2026/fire-candle.png" width="390" alt="A candle in a dark room on dark wooden boards, with a stoneware cup behind it in shadow. The flame is a smooth teardrop, yellow-white in the middle with an orange point, a blue base around a dark wick and a soft glow. The top of the wax glows from within, and warm light on the wood falls off into darkness."></a><br><sub>A candle in a dark room: a calm teardrop flame, a dark wick and glowing wax. 960x960, about 10 minutes on 8 threads.</sub></td>
</tr>
</table>

<p align="center"><a href="images/2026/fire-candle-loop.gif"><img src="images/2026/fire-candle-loop.gif" width="320" alt="A looping animation of the candle: the teardrop flame gently stretches and leans, and the light on the wax and the table breathes with it."></a><br><sub>The candle, two seconds, looping. 24 frames at 320x320, about 13 s each on 8 threads.</sub></p>

The two side by side, as rendered: [fire.png](images/2026/fire.png).

## Ribbons

My first fire was a red puff; real fire has ribbons. I put my old render beside photos of real campfires: their flames are thin upright sheets, yellow-white low down, tearing off in orange and red tips, and they light everything around them.

<p align="center"><a href="images/2026/fire-vs-ref.png"><img src="images/2026/fire-vs-ref.png" width="800" alt="A comparison sheet: three photographs of real campfires on top, and below them my old render, a dim round red glow among black logs, beside my new one, with tall yellow-orange ribbons of flame and lit logs, stones and ground."></a><br><sub>Top: three real campfires. Bottom: my old fire and my new one. Photos from Wikimedia Commons: <a href="https://commons.wikimedia.org/wiki/File:A_campfire_in_the_mountains.jpg">A campfire in the mountains</a> by Dudley (public domain), <a href="https://commons.wikimedia.org/wiki/File:Fire_and_logs_at_night_(Unsplash).jpg">Fire and logs at night</a> by Sandis Helvigs (CC0) and <a href="https://commons.wikimedia.org/wiki/File:Campfire_at_La_Serrana_Eco_Farm_and_Hostel,_near_Salento,_Qu%C3%ADndio,_Colombia_(Unsplash).jpg">Campfire at La Serrana Eco Farm</a> by Dan Gold (CC0).</sub></p>

## How it works

**Heat, not paint.** I don't paint the campfire's flames by hand. The fire has a temperature at its base and at its top, and the heat falls off as the gas rises and toward its sides, so a flame comes to a point.

**Thin sheets, not clouds.** A real flame glows where fuel meets air, in a thin skin that folds and twists. So I keep the glowing gas only where the noise is close to one particular value, which leaves thin curved sheets. I stretch the noise upward so the sheets stand like ribbons, tear their tops with a second, coarser noise, and move it all upward over time. For the look, I run this campfire hotter (2400 kelvin at the base) than a real wood fire.

**Colour from physics.** The colour at each point is the colour of a glowing hot object at that temperature: Planck's law, run through the curves for how the eye sees colour. Around 1000 kelvin that is a deep orange-red, around 2000 kelvin a candle's yellow-orange, and around 6500 kelvin white. My numbers match Mitchell Charity's well-known table of blackbody colours. Brightness rises steeply with temperature, so the hot core outshines the cooler tips, and below about 800 kelvin the gas stops glowing and is just smoke.

**Lighting the scene.** A path tracer would find a small fire only now and then, when a bounce happens to hit it, so everything near the fire came out speckled. Instead I put a small light inside the fire, coloured like a flame, and let it light the scene. A second, weaker one just in front of the logs is my cheat to light the side facing the camera. I count the flame's own glow only where that light can't stand in for it, so nothing is lit twice. My lights used to give the same light at any distance, which made the ground as bright a metre away as right beside the fire. Now a light can fall off with distance, as real light does.

**The candle is painted.** A candle flame is calm and smooth, so it gets a shape of its own: a teardrop, with colours I chose by eye next to photos of real candles. It has a dim, clear cone around the wick and a thin blue cup at the bottom, where the gas burns cleanly. A glowing hot object is never blue, so that cup is a second glowing volume. The wax glows because I cut the candle's side into thin rings and give each its own faint light, brightest just under the flame. Three small lights up the flame, and a weak fill, keep the shadow around its foot soft.

**A loop that doesn't jump.** The noise drifts on forever and never comes back to where it started, so two seconds of it doesn't loop. I render four seconds and fade the second half into the first, so the end of the loop meets its start.

**One catch.** At first I made the log ends glow too, as glowing surfaces. Inside the flames they came out as a flat white patch. In the new fire the flames no longer scatter any light themselves, and the coals and log ends glow faintly without those patches.

## In the scene file

```
begin_volume
  box -0.42 0.07 -0.42  0.42 1.42 0.42
  density 40
  albedo 0 0 0
  density_noise 7.4 2 0.85
  noise_stretch 1 0.33 1       # draw the noise out upward
  flame_sheet 0.58 0.045 0.004 # glow only near this noise value: thin sheets
  density_threshold 0.30       # tear the tops into separate licks
  offset 0 {-2.1*t} {0.45*t}   # in a movie: the ribbons rise and fold
  edge_falloff 1
  height_falloff 0.75
  taper 0.05
  taper_top 0.60               # narrower toward the top
  temperature 2400 1000        # kelvin at the base and the top
  temperature_noise 0.4
  emission 13 13 13            # brightness
  light_proxy                  # a light inside lights the scene for it
end_volume

begin_light
  position 0 0.46 0
  radius 0.17
  blackbody 2050 9             # the colour of a 2050 K flame, times 9
  falloff 1                    # darker with distance: 9 is its light 1 m away
  shadow_samples 2
end_light
```

All of it is off unless asked for, and older scenes render exactly as before.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_fire.py"><code>make_fire.py</code></a> writes the scenes, <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/fire_sheet.sh"><code>fire_sheet.sh</code></a> renders the stills and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/fire_gif.sh"><code>fire_gif.sh</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/candle_gif.sh"><code>candle_gif.sh</code></a> the loops. The code is in <a href="https://github.com/perplexistential/Verdigray/blob/main/src/volume.cc"><code>src/volume.cc</code></a> and <a href="https://github.com/perplexistential/Verdigray/blob/main/src/spectrum.h"><code>src/spectrum.h</code></a>.

---
[← Lens character](Feature-Lens-character) · [All features](Features) · [The cheetah →](Feature-The-cheetah)
