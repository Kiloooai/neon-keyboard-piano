# Neon Keyboard Piano

An interactive piano with neon-glowing keys, multiple waveforms, ADSR envelope controls, and a real-time frequency visualizer with four display modes. Play with your keyboard or click/touch the keys.

**Live:** https://kiloooai.github.io/neon-keyboard-piano

## Features

- **2.5 octaves** — Keys mapped to keyboard (Z–M, A–L, Q–P, I–P) spanning C3 to C6
- **Waveforms** — Sine, square, sawtooth, triangle
- **ADSR control** — Adjustable attack and release times
- **Visualizer** — Four modes: bars, wave, circle, star
- **Neon glow** — Active keys pulse with cycling colors; visualizer glows
- **No external dependencies** — Pure Web Audio API and Canvas 2D

## Controls

| Control | Effect |
|---------|--------|
| **Waveform** | Oscillator type |
| **Volume** | Output gain (0–1) |
| **Attack** | Fade-in time when key pressed |
| **Release** | Fade-out time when key released |
| **Visualizer** | Bars / Wave / Circle / Star display |

## Keyboard Map

```
Lower row: Z M → C3 B3
Middle row: A L → C4 B4
Upper row: Q P → C5 B5
Top: I O P → C6 (extra)
```

Click keys with mouse/touch as well.

## Technical

- Web Audio `OscillatorNode` + `GainNode` per note
- Polyphonic — multiple simultaneous notes
- Analyser node feeds visualizer (FFT size 256)
- Canvas 2D rendering at 60 FPS

MIT License.
