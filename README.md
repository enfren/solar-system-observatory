# Solar System Observatory

Single-file HTML5 Canvas solar system with true orbital period ratios.
Open `index.html` in any modern browser. No dependencies, no build step.

## Live Demo

[Open in browser](https://enfren.github.io/solar-system-observatory/) 

## Features

- 9 planets (including Pluto) at true Kepler period ratios
- Date picker for planetary alignment snapshots (auto-pauses, resets to base positions)
- Season markers (equinoxes/solstices) with true calendar angles
- Live 24h clock readout (cached, updates 1×/sec)
- Pre-rendered starfield (zero per-frame GPU cost)
- Toggleable overlays: satellite orbit ring, planet names, Pluto highlight, sun orb
- Responsive: phone to 4K monitor, no scrollbar
- Realistic space-accurate colors (no atmospheric tint)

## Design Decisions

| Aspect | Choice | Why |
|--------|--------|-----|
| **Timing** | Pluto = 10 min orbit at 1× speed | Slowest body is the bottleneck; all others scale by true period ratio |
| **Sizes** | `2 × √(radius_km / 1188)` | Compresses true 59× Jupiter:Pluto ratio to 7.7×; preserves ordering |
| **Orbits** | Circular | True eccentricities (0.01–0.21) noted in code for extension via polar equation |
| **Calendar** | Anchored to viewer's local date | Season marker angles computed from actual day counts (not equal 90° steps) |
| **Starfield** | Separate canvas, painted once per resize | Zero per-frame cost; main canvas is transparent |
| **Colors** | Space-accurate (no Rayleigh scattering) | Sun is white, Neptune is deep blue, Mars is rust |

## Usage

Open `index.html`. That's it.

| Control | Action |
|---------|--------|
| Speed slider | 0 = pause, 1 = default (Pluto 10 min), 5 = fast-forward |
| Date picker | Jumps to that date's alignment, auto-pauses, resets planet positions |
| Today button | Resets date picker to current date |
| Toggles | Enable/disable overlays (all off by default) |

### Showing a specific alignment

1. Set speed to 0
2. Pick a date (e.g., 2027-03-20 for vernal equinox)
3. Enable "Season markers" and "Display planet names"
4. Earth's dot sits centered inside the correct season ring

## Tech

Vanilla HTML5 Canvas + JavaScript. No libraries, no frameworks, no build tools.
Single file. Works offline.

## Extending

- **Elliptical orbits:** replace `cos/sin` with `r(θ) = a(1−e²) / (1 + e·cos(θ))`
- **Closer-to-true sizes:** raise the size exponent from 0.5 toward 1.0
- **Faster/slower base:** change `EARTH_FRAMES` (currently ≈ 145.2)
- **Animated satellite:** add a dot orbiting the LEO ring at ~92 min/revolution
- **Color-temperature starfield:** vary star hue by random magnitude
- **3D upgrade:** port to Three.js for true 3D orbits, camera rotation, and lighting 

## License

[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

Commercial use: contact enfren for a commercial license. 
