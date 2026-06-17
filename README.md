# STASIS

[![Open Stasis app](https://img.shields.io/badge/Open%20App-Stasis-00f0ff?style=for-the-badge)](https://jynthark-topes-83.github.io/stasis)

> **"Bring your nervous system offline."**

A sci-fi themed nervous system recalibration app for people dealing with burnout, anxiety, and chronic stress. Named after cryo-stasis — the act of suspending all systems to a still, calm state. Framed as a space station protocol system rather than a wellness app.

**Single HTML file. No build tools. No local dependencies. Requires an internet connection to load Three.js from CDN. Works offline after first load (service worker cached).**

---

## What it is

STASIS guides you through scientifically-backed breathing protocols while an ambient generative soundscape and animated visual help pull your nervous system into a parasympathetic (rest) state. Everything is framed as a system running a protocol — not a meditation app.

---

## How to use

Open `stasis.html` in any modern browser. That's it.

1. Pick a **Protocol** (breathing pattern)
2. Pick a **Form** and **Skin** (or hit **⟳ Random** for a randomised form + skin + sound)
3. Pick a **Sound** preset
4. Hit **Initiate Stasis**
5. Follow the orb — expand with it on inhale, contract with it on exhale
6. Session auto-stops when Neural Coherence reaches 100%

---

## Protocols

| Name | Real technique | Pattern | Best for |
|---|---|---|---|
| **Cortisol Flush Protocol** | Box breathing | 4 in · 4 hold · 4 out · 4 hold | General stress, focus reset |
| **Sleep Induction Sequence** | 4-7-8 breathing | 4 in · 7 hold · 8 out | Falling asleep, high anxiety |
| **Emergency Neural Reset** | Physiological sigh | 2 in · 1 in+ · 8 out | Acute stress, panic, fastest effect |
| **Environmental Anchor Scan** | 5-4-3-2-1 grounding | 5 in · 2 hold · 5 out | Rumination, dissociation |

---

## Visual Forms

All forms are rendered in real time via **Three.js + WebGL** with a post-processing bloom pass (`UnrealBloomPass`). The scene is a full-screen canvas sitting behind the UI. All forms respond to the breathing session — expanding on inhale, contracting on exhale.

| Form | Description |
|---|---|
| **Orb** | GPU vertex-displacement shader sphere — 16 000+ vertices displaced per frame. Near-black core with a tight skin-coloured fresnel rim; plasma tendrils spark only at the edge so the shape never bleaches to white. 3 orbiting point lights amplified by bloom. |
| **Saturn** | Gas giant with directional diffuse lighting (sunlit/dark sides), procedural GLSL atmosphere bands, tilted ring with multi-frequency band shader, slowly oscillating ring tilt. Brightness capped so colour stays vivid on all skins. |
| **Galaxy** | 8 000-star logarithmic spiral rendered as GPU points — tilted, slowly rotating, with a pulsing bloom core. |
| **Crystal** | Glass icosahedron (`MeshPhysicalMaterial` transmission/refraction) with glowing bloom edges and a pulsing inner core that radiates light through the faces. |
| **Pulse** | Radar HUD — sweep fan, tick ring, mandala spokes, 7 staggered expanding pulse rings, crosshair. |

---

## Skins

4 colour themes, switchable at any time:

| Skin | Palette |
|---|---|
| **Cryo** | Cyan / deep space blue (default) |
| **Ember** | Amber / burnt orange |
| **Void** | Purple / deep violet |
| **Bio** | Bioluminescent green |

---

## Sound Presets

All audio is generated in real time via Web Audio API — no audio files, no external requests.

| Preset | What it is | Notes |
|---|---|---|
| **Void** | Sub-bass drone stack (80 + 160 Hz) + Solfeggio shimmer tones (174 + 285 Hz) + solar-wind noise | Felt more than heard — needs good speakers or subwoofer |
| **Bowls** | 7 Solfeggio-tuned partials (174–852 Hz) struck at random intervals with physically-accurate harmonic decay | Closest to real singing bowls, works on any speaker |
| **Theta** | Binaural beat: 200 Hz left / 207 Hz right = 7 Hz theta beat + pink noise anchor | **Requires headphones** — the beat is perceived between ears |
| **Rain** | Dual stereo pink-noise layers filtered to ~1–3 kHz with slow LFO + 58 Hz thunder rumble + random drip tones | Natural masking sound, works on any speaker |
| **Drift** | Generative A-minor pentatonic ambient — voice-led note selection, chorus detune, ping-pong delay, lush reverb | Most musical sounding, good on laptop speakers |

Toggle sound on/off without stopping the session using the **◈ On** button. Switch presets mid-session and audio crossfades automatically.

---

## UI controls

All forms animate autonomously — they breathe, rotate, and pulse on their own with no pointer interaction.

The **⟳ Random** button floats fixed at the bottom-right corner of the screen, above the corner bracket, and randomises form + skin + sound in one tap.

The header control bar is divided into three labelled sections (**Form · Skin · Sound**) separated by thin vertical dividers, keeping the layout clean and scannable.

The header and protocol cards use a frosted-glass dark backdrop so text remains readable against any bright form.

---

## The science

**Why breathing works:** Slow, controlled breathing (especially with extended exhale) directly stimulates the vagus nerve, activating the parasympathetic nervous system and dropping cortisol. The **physiological sigh** (double inhale + long exhale) is the fastest known voluntary method to reduce acute stress.

**Why the visual works:** Following an expanding/contracting object synchronises your breathing pace without conscious effort. The pacing is embedded in the animation, not just text instructions.

**Why the sound works:** Low-frequency drones and natural noise reduce the brain's threat-detection response by filling the auditory field with non-threatening, arrhythmic stimulation. Binaural beats (Theta preset) can entrain brainwave activity toward theta/delta states associated with deep relaxation when used with headphones.

---

## Tech

- Single `stasis.html` — HTML + CSS + JS, no build step
- **Three.js 0.165** via CDN importmap — WebGL renderer, `MeshPhysicalMaterial`, custom GLSL shaders
- **`UnrealBloomPass`** post-processing — real HDR GPU bloom on all forms
- **Web Audio API** — all sound generated algorithmically, no audio files
- **Service worker** (`sw.js`) — caches the app after first load for offline use
- No bundler, no framework, no local node_modules

---

## Future ideas

- Session history / streak tracker
- Custom protocol builder
- Body scan / progressive muscle relaxation mode
- Haptic feedback (mobile)
- Export session data
