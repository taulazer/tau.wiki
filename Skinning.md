Skinning template can be found [here](https://alten.s-ul.eu/K8tW1USs.zip)

## General

### Gameplay objects
`beat.png`

<img width="80" src="https://alten.s-ul.eu/aM3wdBbK.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ❌ | ✔️ | Normal | Centre |

`hard-beat.png`

<img width="272" src="https://alten.s-ul.eu/zodWwh78.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ❌ | ✔️ | Normal | Centre |

### Area
`tau-area-overlay.png`

<img width="272" src="https://alten.s-ul.eu/5zrlIGlI.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ❌ | ✔️ | Normal | Centre |

`tau-area-background.png`

<img width="272" src="https://alten.s-ul.eu/IAAKMxRk.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ❌ | ✔️ | Normal | Centre |

### Handle

`handle-line.png`

<img width="272" src="https://alten.s-ul.eu/oFrcDZZj.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ❌ | ✔️ | Normal | Centre |

`handle.png`

<img width="272" src="https://alten.s-ul.eu/uzoxg4Ix.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ❌ | ✔️ | Normal | Centre |

Notes:
- `handle-line.png` will be visible behind the handle if the interior is transparent.

`paddle.png`

<img width="272" src="https://i.imgur.com/6WQoGnj.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ❌ | ✔️ | Normal | Centre |

Notes:
- Texture will get cropped out to the correct scale, and will keep a constant ratio of 95% no matter if the texture has an interior or not.
- Best angles to texture on are from 25° of range.
- Angle will range from 75, 25 to 10.

### Particles

`kiai.png`

<img width="80" src="https://i.imgur.com/K4SBCqS.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ✔️ | ✔️ | Additive | Centre |

`kiak-big.png`

<img width="80" src="https://i.imgur.com/K4SBCqS.png" />

| Animatable | Beatmap Skinnable | Blend Mode | Origin |
| :-: | :-: | :-: | :-: |
| ✔️ | ✔️ | Additive | Centre |

Notes:
- If animated, this will not be turned into a particle. (setting to change this will be introduced someday).

---

## Settings

### \[General\]
- `AnimateKiai:`
  - Question: Should kiais be animated?
  - Value: *boolean*
  - Default: false

### \[Colours\]
- `Slider`:
  - Question: What colour should sliders be?
  - Value: *RGB*
  - Default: 255,255,255
- `Accent:`
  - Question What colour should the handle / overlay be?
  - Value: *RGB*
  - Default: 255,0,64
