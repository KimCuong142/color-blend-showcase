<div align="center">

<img src="media/feature-graphic.png" alt="Color Blend: Mix & Match banner" width="100%" />

<img src="media/icon.png" alt="Color Blend icon" width="128" />

# Color Blend: Mix & Match

**A cozy, kid-friendly color-mixing puzzle game for Android, built with Unity 6.**
Drop paints, stir them with a palette knife, and match the target color as closely as you can.

[![Unity](https://img.shields.io/badge/Unity-6000.6-black?logo=unity)](#tech-stack)
[![C#](https://img.shields.io/badge/C%23-.NET-512BD4?logo=csharp)](#tech-stack)
[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](#try-it)
[![Status](https://img.shields.io/badge/Status-Closed%20testing-orange)](#try-it)
[![Source](https://img.shields.io/badge/Source-Private-lightgrey)](#source-code)

[**Website**](https://color-blend-web.vercel.app) ·
[**Google Play**](#try-it) ·
[**Gameplay video**](#demo) ·
[**Privacy policy**](https://color-blend-web.vercel.app/privacy)

</div>

---

## Demo

### Planet Wheel (home)
Swipe between floating kingdom islands, then tap **PLAY**.

<img src="media/screenshot-home.png" alt="Planet Wheel home screen" width="100%" />

### Mixing board
Three bright drops, one curved swipe of the palette knife: the paint smears and blends in real time
with a thick, glossy 3D look.

<img src="media/screenshot-board.png" alt="Mixing board with yellow, magenta and teal paint smeared by the knife" width="100%" />

### Shop
Cosmetic trays, tools and jar skins bought with coins earned in play.

<img src="media/screenshot-shop.png" alt="Shop with mixing trays" width="100%" />

<!-- GIF slots: add media/gameplay.gif and media/versus.gif, then uncomment.
<p align="center">
  <img src="media/gameplay.gif" alt="Gameplay: adding paint and stirring" width="400" />
  &nbsp;&nbsp;
  <img src="media/versus.gif" alt="Two-player match on the same Wi-Fi" width="400" />
</p>
-->

> 🎬 Full gameplay video: **[YouTube link — add here](#)**

---

## Try it

| Channel | Link | Notes |
|---|---|---|
| Google Play (closed testing) | **[Join link — add here](#)** | Android 8.0+ (API 26). Testers must be on the invite list. |
| Google Play (public) | **[Store link — add here](#)** | Coming after closed testing. |
| Website | [color-blend-web.vercel.app](https://color-blend-web.vercel.app) | Screenshots, description and privacy policy. |
| APK / build download | **[Release link — add here](#)** | Optional: attach a build to a GitHub Release. |

---

## About the game

Color Blend is a calm puzzle game about real paint mixing. Each level shows a target color.
The player adds drops from up to nine paint jars, stirs them on a board with a palette knife,
and taps **Done** to see how close the mix is. A close match earns up to three stars.

The game targets young players, so the text is short and playful, the controls are one-finger,
and there are no timers in the normal mode.

### Features

- 🎨 **Paint-like mixing** — yellow + blue makes green, just like real paint, not like screen light.
- 🔪 **Live stirring** — the palette knife smears and blends paint on a simulated board in real time.
- ⭐ **Fair scoring** — every target is built from a secret recipe, so a 100% match is always possible.
- 💡 **Hints** — a helper suggests the next best drop (one free hint a day, more with coins).
- 🗺️ **13 themed level packs** — Sunset, Forest, Cosmic, Café, Fruit, Bakery, Gem, Neon, Pastel and more.
- 🪐 **Planet Wheel home screen** — swipe between floating kingdom islands with an animated mascot.
- 🆚 **Two-player match** — race a friend on the same Wi-Fi, or play against a practice bot.
- 🌸 **Color Book & color seasons** — every finished color is saved and tagged Spring / Summer / Autumn / Winter.
- 🪙 **Coins & cosmetic shop** — trays, tools and jar skins. Cosmetics never change the mixing, so matches stay fair.
- 🔊 **Sound & music** — per-star win sounds, UI sounds and looping menu, play and win music.
- 🌐 **Vietnamese and English**, left-hand mode, landscape layout.

---

## Technical highlights

### 1. Subtractive (paint-like) color mixing
Screen colors mix additively, which turns yellow + blue into grey. To feel like real paint,
each paint is converted to **absorbance** (−ln of reflectance). Absorbances are averaged by the
amount of each paint and converted back, then blended with a small linear part so mixes do not
get too dark. The result behaves like a simplified Kubelka–Munk model at a tiny cost per frame.

### 2. Perceptual scoring in CIELAB
The score compares the target and the mix in **CIELAB** using **ΔE**, which follows how humans see
color difference. Scoring uses the exact HEX values the player sees, and only an identical HEX gives
100%. Stars are given at 70%, 85% and 95%.

### 3. Procedural targets that are always solvable
Targets are generated from a short secret recipe (4–5 drops, with at most one "toss half").
Any target that 3 or fewer paints could hit is thrown away, so every level needs real mixing.
Targets are spread across 4 brightness bands and 8 hue groups, and themed packs pick colors near
their reference palette. The same recipe powers the hint system and the automated tests.

### 4. Mass-conserving board simulation
The board is a **224 × 180 grid** where every cell stores how much of each paint it holds.
The knife picks up, carries and drops paint along the stroke, and evens out paint under the blade.
Paint is never created or lost, so the overall color of the board always equals the recipe.

### 5. GPU paint rendering
The CPU writes color × thickness into half-float textures. A custom **paint surface shader** lights
it as thick, glossy paint at full screen resolution, so the board stays sharp on any phone and
costs only a few milliseconds per frame.

### 6. Deterministic two-player sync
In a match, players never send pictures. Each side sends only its **board actions** in a small
binary protocol (length-prefixed messages over TCP on the local network). Positions are rounded
to 1/64 of a cell on both sides, so the opponent replays the exact same steps and sees the other
board live. The network layer sits behind an interface, so it can later be swapped for an online relay.

### 7. Data-driven content
Kingdoms, islands and mascots are defined in JSON and loaded at runtime. New art can be dropped in
without touching game logic. The mascot is layered (body, arms, faces) and switches expressions
such as blink, excited and surprised.

### 8. Testing and automation
- **40 EditMode unit tests** cover color math, mixing, scoring, target generation, level packs,
  rewards and the match protocol.
- A **scripted auto-play mode** runs on desktop and device builds: it plays a target with the secret
  recipe (expects 100%), opens every screen and saves screenshots for visual checks.
- Editor build tools produce signed Android App Bundles for Google Play in one step.

---

## Architecture

```mermaid
flowchart LR
    subgraph Core["ColorBlend.Core (pure C#, no Unity)"]
        CM[ColorMath<br/>sRGB · CIELAB · ΔE]
        MX[Mixer<br/>subtractive mix]
        SC[Scorer]
        TG[TargetGenerator<br/>secret recipes]
        BS[BoardSim<br/>paint grid]
        AD[Advisor<br/>hints]
        MP[MatchProtocol<br/>binary messages]
        LP[LevelPacks · Seasons · Rewards · Shop]
    end
    subgraph Game["ColorBlend.Game (Unity)"]
        APP[GameApp<br/>screens & flow]
        PR[PaintRenderer + shader]
        ML[MatchLink<br/>TCP on local Wi-Fi]
        AU[Sfx · Music]
        SV[SaveStore]
        KD[Kingdoms · Mascot<br/>JSON content]
    end
    subgraph Tests["Tests"]
        UT[EditMode tests]
        AT[Auto-play on builds]
    end
    APP --> MX & SC & TG & BS & AD & LP
    APP --> PR & ML & AU & SV & KD
    ML --> MP
    UT --> Core
    AT --> APP
```

The game logic lives in a **pure C# assembly** with no Unity dependency, so it is fast to unit test
and fully deterministic. The Unity layer handles input, rendering, audio, saving and networking.

| Assembly | Role |
|---|---|
| `ColorBlend.Core` | Color science, mixing, scoring, level generation, board simulation, match protocol |
| `ColorBlend.Game` | UI and screens, paint rendering, audio, save data, networking, auto-play |
| `ColorBlend.Editor` | Build pipeline and asset import tools |
| `ColorBlend.Tests.EditMode` | Unit tests for the core logic |

---

## Tech stack

| Area | Tools |
|---|---|
| Engine | Unity 6 (6000.6), uGUI |
| Language | C# |
| Rendering | Custom HLSL paint-surface shader, half-float textures |
| Networking | `System.Net.Sockets` TCP, custom binary protocol |
| Testing | Unity Test Framework (NUnit), scripted auto-play on builds |
| Audio | Generated sound effects and music, processed with ffmpeg |
| Release | Google Play Console (closed testing), signed AAB |
| Website | Static site on Vercel |

---

## My role

<!-- Edit this section to match what you did. -->

- Game design, color-mixing rules and level design.
- Gameplay programming, UI, rendering, networking and tooling.
- Testing on device, Play Store release and store listing.
- Development was AI-assisted: I directed the design, reviewed and tested every feature,
  and used AI coding and generation tools for parts of the code, sounds and art.

---

## Source code

> 🔒 **The source code and original assets of this game are private.**
> This repository is a public showcase only. It contains no game code or game assets.
> I am happy to walk through the code or give a live demo during an interview —
> contact me through the links on my CV or GitHub profile.

---

## Roadmap

- [ ] Public release on Google Play
- [ ] Online matches through a relay service
- [ ] More kingdoms, mascots and level packs
- [ ] iOS build

---

<div align="center">

© 2026 Kim Cuong. All rights reserved.
"Color Blend: Mix & Match" and its art, sounds and code are not licensed for reuse.

</div>
