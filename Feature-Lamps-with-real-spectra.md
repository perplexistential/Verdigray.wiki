# Lamps with real spectra

`2026` · feature 42 of 46 · [← Fluorescence](Feature-Fluorescence) · [All features](Features) · [Metamerism →](Feature-Metamerism)

A lamp gives off a mix of wavelengths, and that mix decides what colour things are. My lights used to be an RGB colour. Now a light can have the spectrum of a real lamp: daylight, a candle, a tungsten bulb, a sodium street light or an old fluorescent tube. Here are the same four balls under four of them, set to the same brightness.

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/spectral-lamp-daylight.png"><img src="images/2026/spectral-lamp-daylight.png" width="400" alt="Four matte balls on a pale board against a grey wall: a large dark blue one, a red one, a small yellow one and a green one. The light is neutral."></a><br><sub>Daylight. 17 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/spectral-lamp-candle.png"><img src="images/2026/spectral-lamp-candle.png" width="400" alt="The same four balls under warm orange light. The blue ball is almost black, and the red, yellow and green ones look like warm shades of orange and olive."></a><br><sub>A candle (1850 K). 18 s.</sub></td>
</tr>
</table>

<table>
<tr>
<td valign="top" align="center" width="50%"><a href="images/2026/spectral-lamp-sodium.png"><img src="images/2026/spectral-lamp-sodium.png" width="400" alt="The same four balls under a strong orange-yellow light. The blue ball is black, and the other three are plain shades of orange and brown."></a><br><sub>A low-pressure sodium lamp. 17 s.</sub></td>
<td valign="top" align="center" width="50%"><a href="images/2026/spectral-lamp-fluorescent.png"><img src="images/2026/spectral-lamp-fluorescent.png" width="400" alt="The same four balls under a slightly green-grey light. The colours are all there but a little flat and greenish."></a><br><sub>An old fluorescent tube. 19 s.</sub></td>
</tr>
</table>

640 px wide, 144 samples per pixel on 8 threads.

Under sodium, the blue ball goes black and every other colour becomes one orange. That is why cars under sodium street lights are hard to tell apart by colour.

To be honest about the brightness: every lamp has the same power as white, so I set `color` to even them out. Without that, sodium looks much brighter than daylight and a candle much dimmer. The pictures above are matched.

## How it works

Each lamp is a table of power at each wavelength. The path's wavelength looks up the lamp's power, and the surface's reflectance curve (see [Fluorescence](Feature-Fluorescence) for how a plain RGB colour becomes one) says how much comes back. Sodium is two narrow lines at 589.0 and 589.6 nm, so only surfaces that reflect that yellow show any colour at all. The fluorescent tube is two broad phosphor bands plus the mercury lines, like an old halophosphate tube.

## In the scene file

```
begin_light
  spectrum sodium         # or: daylight, blackbody 3200, candle, incandescent, fluorescent, blacklight
  color .38 .38 .38       # to match white's brightness
  ...
end_light
```

The names are `daylight` (6504 K), `blackbody K` (any temperature), `candle` (1850 K), `incandescent` (2856 K), `sodium`, `fluorescent` and `blacklight`. The `color` values that give equal brightness are: daylight 1, candle 3.3, incandescent 1.37, sodium 0.38, fluorescent 0.51.

Source: <a href="https://github.com/perplexistential/Verdigray/blob/main/scenes/make_spectral.py"><code>make_spectral.py</code></a> writes the scenes, and <a href="https://github.com/perplexistential/Verdigray/blob/main/tools/spectral_sheet.sh"><code>spectral_sheet.sh</code></a> renders them. The code is <a href="https://github.com/perplexistential/Verdigray/blob/main/src/spectral.h"><code>src/spectral.h</code></a>.

---
[← Fluorescence](Feature-Fluorescence) · [All features](Features) · [Metamerism →](Feature-Metamerism)
