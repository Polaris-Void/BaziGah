<div align="center">

<img src="PREVIEW.png" alt="BaziGah — the math arcade hub in English, with game cards, categories and search" width="100%">

English | [فارسی](README.FA.md)

**A pocket arcade of 27 math games in a single HTML file — English & Persian, night & day, 100% offline.**

BaziGah (بازی‌گاه — “house of play”) packs twenty-seven bite-size math adventures into one ~493 KiB `index.html`: algebra duels and balance islands, angle detectives and geometry flights, prime sieves, a fractal observatory, a paint studio and more. There is no build step, no dependency, no account and no tracking — the fonts, sounds, artwork and every game travel inside the file, so it runs forever from a double-click: on a desktop, on a phone, from a USB stick, in airplane mode.

**v5 · 27 games · ≈493 KiB**

[![offline 100%](https://img.shields.io/badge/offline-100%25-0b7d72)](#privacy--permissions)
[![one HTML file](https://img.shields.io/badge/file-one%20HTML-2dd4bf)](#run-it)
[![no telemetry](https://img.shields.io/badge/telemetry-none-0b7d72)](#privacy--permissions)
[![zero dependencies](https://img.shields.io/badge/dependencies-0-2ea44f)](#how-it-works)
[![Persian and English](https://img.shields.io/badge/i18n-fa%20%C2%B7%20en-d4a72c)](#features)

</div>

---

*Bazi* is play, *gah* is a place — بازی‌گاه is the place where play lives. Its emblem is the north star in a hexagon: the fixed point of the arcade, with every game orbiting it in the same ink-outlined, frosted-glass style, in English and Persian, night and day.

## Why an arcade in a single file?

A game collection usually drags an ecosystem behind it: a store, an account, a framework, a server for scores — and the day any of those dies, the games die with it. BaziGah takes the opposite bet: one file, checked into git, that *is* the arcade.

| | A typical web game site | BaziGah |
| :--- | :--- | :--- |
| Internet | needed on every visit | never — everything is inside the file |
| Installation | account, store, or a build pipeline | double-click one file |
| Games | whatever the server still hosts | all 27, forever, in the file |
| Persian | absent, or a machine-translated afterthought | native RTL, Persian names, digits and search |
| Records | on somebody else's server | only on your device |
| Privacy | analytics by default | network requests are blocked by the file's own CSP |
| Lifespan | dies with its server | runs as long as browsers do |

Put `index.html` on a flash drive, e-mail it to yourself, bury it in an archive for a decade — open it, and the arcade lights up.

## What makes it different

- **Twenty-seven real games, not twenty-seven quizzes.** A four-in-a-row algebra duel, a snakes-and-ladders race earned by balancing equations, 24 angle mysteries across 6 chapters, a geometry flight with six crystal stations, ten explorable fractals, a symmetry paint studio whose art you can download as PNG — alongside sharp little drills for integers, primes and times tables. Labs you can drag, tilt and slide sit next to races against the clock.
- **Persian and English are first-class, not translations.** The arcade boots in English and night; one tap (or `L`) flips the whole interface — direction (LTR ⇄ RTL), numerals, game names, hints and ARIA labels — and every game re-renders in the other language mid-play. Search works in both scripts regardless of interface language, with Persian normalization (Arabic ي/ك, ZWNJ, diacritics) before matching.
- **A hub that respects your time.** Search, five category filters plus favorites, five sort orders (default, name, most played, recently played, favorites first), difficulty dots on every card, and your best score and play count right on the card. Star the games you love; the stats strip keeps count of games played, favorites and wins.
- **Sound and motion, synthesized in the file.** Clicks, chimes and win fanfares are generated with WebAudio — no audio files — with a volume control and a mute key. Confetti celebrates a win; aurora and floating math glyphs drift behind the glass. Both can be switched off, and `prefers-reduced-motion` is honoured.
- **Records that stay home.** Best scores, plays, wins, favorites and settings live in one `localStorage` key on your device. Nothing is uploaded, because nothing *can* be: a strict Content-Security-Policy blocks every network request by design.
- **Deep links to any game.** Language, theme and the open game live in the URL hash — `#lang=fa&theme=dark&game=sieve` opens the Sieve of Eratosthenes, in Persian, at night. Share exactly the game you mean.

## Features

- **27 games in 5 categories** — Arithmetic (4), Geometry (8), Integers & Algebra (8), Logic & Strategy (2) and Interactive Labs (5); 15 gentle, 11 medium and 1 deep (the Fractal Observatory)
- **Bilingual hub** — instant search in English and Persian, category chips, favorites, five sort orders, difficulty dots, best-score badges
- **English ⇄ فارسی** — complete RTL/LTR mirroring, Persian digits, Vazirmatn typography embedded in the file
- **Night & day themes** — exactly two, night by default, remembered; the device's preference is never consulted
- **Per-game shell** — how-to-play dialog, pause veil, restart and fullscreen for every game
- **Procedural sound** — WebAudio clicks and chimes with volume control; `M` mutes
- **Motion you control** — aurora, doodles, confetti and transitions, with an off switch and reduced-motion support
- **Local records** — best score, plays and wins per game, favorites, and a settings sheet to clear or reset them
- **Keyboard complete** — `/` search · `T` theme · `L` language · `M` sound · `F` fullscreen · `?` help · `Esc` back
- **One identity, everywhere** — the north-star emblem in the splash, header, dialogs, pause screen, footer and the browser-tab favicon (SVG, PNG and Apple touch icon, all inline)
- **Responsive & accessible** — phone to desktop, real buttons and labels, live regions, focus states, touch-friendly targets

## The 27 games

### Arithmetic

| Game | What you do | Difficulty |
| :--- | :--- | :--- |
| **Magic Eleven** | Master the ×11 trick, then race the clock | ●○○ |
| **Multiplication Hero** | Sixty seconds of times-table glory | ●○○ |
| **Factor Tree** | Break composite numbers into prime factors, branch by branch | ●●○ |
| **Prime or Composite?** | Judge each number fast — prime, or composite with hidden factors? | ●○○ |

### Geometry

| Game | What you do | Difficulty |
| :--- | :--- | :--- |
| **Detective Angles** | Solve 24 angle mysteries across 6 chapters and restart the city clock | ●●○ |
| **Geometry Flight Academy** | Fly through 6 stations and collect a crystal at each one | ●●○ |
| **Quad Quest Workshop** | Build quadrilaterals with sliders and watch the workshop name them live | ●●○ |
| **Symmetry Lab** | Fold shapes along mirror lines and spin them around their centre | ●●○ |
| **Perimeter & Area Land** | Measure rectangles, triangles, trapezoids and circles — or build your own | ●○○ |
| **Quadrilateral Family Tree** | See how squares, rectangles, rhombuses and kites are all related | ●●○ |
| **Transversal Lab** | Tilt the transversal and watch all eight angles change together | ●●○ |
| **Triangle Angle Lab** | Drag the corners and watch the angles always add to 180° | ●●○ |

### Integers & Algebra

| Game | What you do | Difficulty |
| :--- | :--- | :--- |
| **Balance Island** | Balance equations, then race the snakes | ●●○ |
| **Expression Factory** | Predict what the expression machine outputs | ●○○ |
| **Integer Adventure** | Cross the autumn map of signed numbers | ●○○ |
| **Sweet Algebra Garden** | Fruit values, expressions, and fractions | ●○○ |
| **Elevator Floors** | Ride the elevator through positive and negative floors | ●○○ |
| **Integer Addition Sprint** | Sixty seconds, endless integer sums, one hot streak | ●○○ |
| **Integer Inequalities** | Compare integers and find which numbers satisfy an inequality | ●○○ |
| **Integer Subtraction** | Twelve subtractions — remember, subtracting means adding the opposite | ●○○ |

### Logic & Strategy

| Game | What you do | Difficulty |
| :--- | :--- | :--- |
| **Algebra Duel** | Claim four in a row by solving algebra | ●●○ |
| **Hidden Word: Surah Clues** | Name five surahs to reveal a hidden word | ●○○ |

### Interactive Labs

| Game | What you do | Difficulty |
| :--- | :--- | :--- |
| **Fractal Observatory** | Ten fractals to explore, zoom, and guess | ●●● |
| **Number Line Lab** | Add integers by jumping along the number line | ●○○ |
| **Primes Below n** | Slide n and watch the prime list grow, then take the counting challenge | ●○○ |
| **Sieve of Eratosthenes** | Cross out multiples step by step and watch the primes survive | ●●○ |
| **Geometry Paint Studio** | Draw with shapes, mirror symmetry and a grid — then save your art | ●○○ |

## Run it

Three ways, in order of simplicity:

1. **Just open it.** Download `index.html` and double-click — that's the whole arcade.
2. **Serve it locally.**
   ```bash
   git clone https://github.com/Polaris-Void/BaziGah.git
   cd BaziGah
   python3 -m http.server 8000
   # → http://localhost:8000
   ```
3. **GitHub Pages.** Settings → Pages → deploy from the `main` branch root; the repo needs nothing else — no workflow, no config.

<details>
<summary>No install — the ten-second path</summary>

Take `index.html` straight from this repository (the *Code* button → *Download ZIP*, the `BaziGah.html` asset from the **v5** release, or save the raw file), double-click it, and you are playing. No internet connection is needed after the file is on your machine — the games, fonts and sounds travel inside it. It also runs from `file://`, off a USB stick, or on a phone.
</details>

## Usage

<table>
<tr><th align="center">English — LTR</th><th align="center">فارسی — RTL</th></tr>
<tr>
<td align="center"><img src="PREVIEW.png" alt="BaziGah hub in English" width="100%"></td>
<td align="center"><img src="PREVIEW.FA.png" alt="خانهٔ بازی‌گاه به فارسی" width="100%"></td>
</tr>
</table>

**In the hub**

| Input | Action |
| :--- | :--- |
| Click / tap a card | Start that game |
| Star on a card | Add or remove a favorite |
| Category chips | Filter by Arithmetic, Geometry, Integers & Algebra, Logic & Strategy, Labs — or Favorites |
| Sort menu | Default order, name, most played, recently played, favorites first |
| Search box | Find games by name or description, in English or Persian |

**In a game**

| Input | Action |
| :--- | :--- |
| ⓘ button | How to play this game |
| Pause / resume | Freeze the game behind the pause veil |
| Restart | Start the game over |
| Fullscreen | Give the game the whole screen |
| ← Hub (or `Esc`) | Back to the arcade |

**Keyboard**

| Key | Action |
| :--- | :--- |
| `/` | Focus search |
| `T` | Night / day theme |
| `L` | English / فارسی |
| `M` | Sound on / off |
| `F` | Fullscreen |
| `?` or `H` | Help & shortcuts |
| `Esc` | Back to hub / close dialog |

**Deep links** — share exactly what you see: `index.html#lang=en&theme=dark&game=algebra-duel` opens Algebra Duel in English at night; `index.html#lang=fa&theme=light&game=sieve` opens the Sieve in Persian by day. The hash updates as you play, without adding history entries.

## How it works

1. **Splash, then hub** — a brief branded splash waits for the embedded Vazirmatn to settle (900 ms cap), reports its loading steps, and hands over to the hub. A deep-linked game opens directly instead.
2. **One registry, 27 games** — every game registers itself with an id, category, difficulty, icon, bilingual title, description and how-to-play text. The hub grid, search index, filters and stats are all derived from that registry, so the arcade can never disagree with itself about what it contains.
3. **A shared game shell** — each game mounts into the same chrome and receives one API: bilingual text and number formatting (Persian digits, decimal separator and minus sign included), Persian/Arabic digit parsing for answers, sound, confetti, toasts, pause-aware timers, and cleanup that removes every timer and listener when you leave. A game that fails to start degrades to a friendly message, not a blank page.
4. **Quiz engine** — the drill games share one engine: multiple-choice or typed answers, instant feedback with explanations, progress, score, and a win threshold that records the result and fires the confetti.
5. **Procedural audio** — clicks, flips, good/bad stingers and a win arpeggio are synthesized with WebAudio oscillators; there is not a single audio file in the arcade.
6. **Search that forgives** — names and descriptions in both languages are normalized before matching (Arabic ي/ك, ة, ؤ, diacritics and ZWNJ removed), so a query typed with any keyboard finds its game.
7. **State in one key** — language, theme, sound, volume, motion, favorites and per-game records (plays, wins, best, last played) persist in a single `localStorage` entry; the URL hash mirrors language, theme and the open game for sharing.
8. **Design system** — ink outlines with hard-offset shadows, frosted glass, drifting aurora and floating math glyphs, one typeface (Vazirmatn) for both scripts, and a north-star emblem that appears in the splash, header, dialogs, pause veil, footer and favicon.

## Project structure

```
BaziGah/
├── index.html       ← the whole arcade (~493 KiB — 27 games, fonts and sounds embedded, runs offline)
├── README.md        ← this file (English)
├── README.FA.md     ← its Persian twin
├── PREVIEW.png      ← hero image — English hub
├── PREVIEW.FA.png   ← hero image — Persian hub
└── prompt.md        ← the publishing brief used to create this repository
```

Inside, the single file is organised in labelled sections:

```
index.html
├── <head> meta + CSP + inline favicons (SVG · PNG 16/32 · Apple 180)
├── embedded Vazirmatn + design system (tokens, aurora, glass, ink shadows, reduced-motion)
├── markup — splash · topbar · hub (hero · stats · filters · grid) · game shell · dialogs
└── <script>
    ├── core — state & storage · audio synth · confetti · toast/modal · registry
    ├── chrome / i18n — hub rendering, search, filters, sorting, stats
    ├── game lifecycle — shared API, quiz engine, pause/restart/fullscreen
    ├── dialogs & events — help, about, settings, keyboard map, hash deep links
    └── games — three packs, 27 registered games
```

## Privacy & permissions

BaziGah makes **no network requests** — and cannot: a strict Content-Security-Policy (`default-src 'none'`, `connect-src 'none'`, `frame-src 'none'`, `object-src 'none'`, `base-uri 'none'`, `form-action 'none'`) is baked into the document. There is not one external URL in the file. No cookies, no accounts, no analytics, no service worker.

One key lives in `localStorage`, on your device, clearable at any time:

| Key | What lives there |
| :--- | :--- |
| `bazigah_state_v1` | language, theme, sound & volume, motion, favorites, and per-game records (plays, wins, best score, last played) |

The only file BaziGah ever produces is your own artwork, when you press save in the Geometry Paint Studio (`bazigah-art.png`, downloaded locally).

*(The badges at the top of this README are images served by shields.io when you read it on GitHub; the arcade itself loads nothing.)*

## Requirements

- Any modern browser with JavaScript — desktop or mobile. No internet, no keyboard required; every game is playable by touch.
- Nothing else. If the file opens, the arcade works.

## FAQ

**Does it really work with no internet?**
Yes — the CSP blocks every outbound request by design, and the arcade still works, because the games, fonts, sounds and code are all in the one file. Try it in airplane mode.

**Why does it open in English at night?**
Those are the fixed defaults — the arcade never guesses from your device. Switch once with `L` / `T` (or the buttons) and your choice is remembered; a `#lang=fa` deep link also wins over the stored choice.

**Where are my records and favorites stored?**
In one `localStorage` key on your device — best scores, plays, wins and starred games. Clear them any time from Settings; they never leave the machine.

**Can I search in Persian while the interface is English (or the reverse)?**
Yes. Search is bilingual regardless of interface language, and Persian text is normalized first, so Arabic-keyboard spellings still match.

**Is it for kids or for grown-ups?**
Both, honestly: gentle drills for learners, and labs — fractals, transversals, quadrilateral families — that reward curiosity at any age. Difficulty dots on each card tell you what you are walking into.

**Can I use it in my classroom or my own project?**
That is what the single file is for: put it on the classroom USB stick, embed it, fork it. One file, no ceremony.

**Why one HTML file?**
Because an arcade you cannot open is not an arcade. One file, no build, no server — mail it, fork it, host it anywhere, open it in 2040.

## Acknowledgements

- **[Vazirmatn](https://github.com/rastikerdar/vazirmatn)** by Saber Rastikerdar — the single voice of BaziGah, Persian and Latin alike.
- **Eratosthenes**, whose sieve still sorts the primes; and every teacher who ever turned a worksheet into a game.
