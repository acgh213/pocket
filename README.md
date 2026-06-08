# simple-daw

A beat-making-first DAW with Korg 3DS energy. Tactile, fun, immediate — enough structure to produce.

## Status: 🟡 Designing

## The idea

Existing DAWs are either too complex (Ableton/FL/Logic) or too simple (browser toys). Reaper is close but still feels like a recording studio. Simple-daw feels like *playing* — like the Korg apps on 3DS — but with enough depth that you can actually produce finished music.

**The north star:** if it doesn't feel like Korg 3DS, it's not right.

## Core interaction: the step sequencer

```
         1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16
  kick   [x][ ][ ][ ][x][ ][ ][ ][x][ ][ ][ ][x][ ][ ][ ]
  snare  [ ][ ][ ][ ][x][ ][ ][ ][ ][ ][ ][ ][x][ ][ ][ ]
  hihat  [x][ ][x][ ][x][ ][x][ ][x][ ][x][ ][x][ ][x][ ]
  clap   [ ][ ][ ][ ][ ][ ][ ][ ][x][ ][ ][ ][ ][ ][ ][ ]
```

- Rows = sounds (kick, snare, hi-hat, synth, sample)
- Columns = beats (16 steps per bar, configurable)
- Tap a cell to toggle on/off
- Hit play → pattern loops in real-time
- Adjust volume/pan per row
- BPM control

**Why this works:** it's visual, tactile, and immediate. You see the whole pattern. You tap to build. You hear it instantly. No menus, no routing, no "where did I put that plugin."

## Architecture — CHOSEN

- **Frontend:** Svelte (SvelteKit for the app shell)
- **Audio:** Web Audio API — sample loading, playback, effects, precise timing
- **Sequencer grid:** Svelte components (not canvas — DOM is fine for a grid, and touch events are cleaner)
- **Persistence:** IndexedDB for patterns, projects, samples. Export to WAV/MP3.
- **Stack:** SvelteKit app, static or SSR, runs in browser. No backend needed for v1.

## The workflow (phased)

### Phase 1: The sequencer (core loop)
- Step sequencer grid (16 steps × N rows)
- Built-in drum kit (kick, snare, hi-hat, clap, toms, cymbals)
- BPM control
- Play/stop
- Pattern save/load (IndexedDB)
- Touch-friendly (big tap targets, haptic feedback if available)

### Phase 2: Sound design
- Sample import (drag-drop audio files)
- Per-row controls: volume, pan, pitch, mute/solo
- Simple effects per row: filter (LP/HP), reverb send, delay send
- Swing control (humanize the groove)

### Phase 3: Arrangement
- Chain patterns into a song (pattern sequencer)
- Song view: timeline of patterns
- Export to WAV
- Maybe: simple synth (oscillator-based) for bass/leads

### Phase 4: Polish
- Visual feedback (waveform display, playhead animation)
- Theme/color customization
- Share patterns via URL or file
- MIDI export
- Maybe: collaboration (share a link, someone else can add to your beat)

## UI concept

**Mobile-first, portrait mode:**
```
┌─────────────────────┐
│  ♪ simple-daw       │
│  BPM: 120  ▶  ■     │
├─────────────────────┤
│  Pattern: Intro      │
│  ┌─┬─┬─┬─┬─┬─┬─┬─┐  │
│  │K│ │ │ │K│ │ │ │  │  ← tap to toggle
│  │ │ │ │ │S│ │ │ │  │
│  │x│ │x│ │x│ │x│ │  │
│  │ │ │ │ │ │ │ │ │  │
│  └─┴─┴─┴─┴─┴─┴─┴─┘  │
│                       │
│  [+ Add Sound]        │
├─────────────────────┤
│  Patterns:            │
│  [Intro] [Verse] [+] │
└─────────────────────┘
```

- Big, touchable grid cells
- Play/stop is the biggest button
- Pattern selector at the bottom
- Add sound button to add rows
- Clean, dark, colorful accents

## Technical notes

### Web Audio timing
- Use `AudioContext.currentTime` for precise scheduling
- Schedule notes ahead of time (lookahead scheduling pattern)
- Don't rely on `setInterval` for timing — use the audio clock
- Reference: [A Tale of Two Clocks](https://www.html5rocks.com/en/tutorials/audio/scheduling/)

### Sample management
- Ship with a small built-in drum kit (CC0/free samples)
- User can import their own samples (drag-drop or file picker)
- Store in IndexedDB as ArrayBuffer
- Decode with `AudioContext.decodeAudioData()`

### Performance
- DOM grid is fine for 16×8 (128 cells). Canvas if you go bigger.
- Web Audio handles polyphony well — not a concern for drum patterns
- Svelte's reactivity means only changed cells re-render

### Mobile considerations
- `touch-action: manipulation` on grid cells (no zoom delay)
- Prevent scroll while tapping the grid
- Use `navigator.vibrate()` for haptic feedback on toggle
- PWA manifest for "add to home screen"

## Why this is separate from everything else

This is a creative tool, not a dashboard. It doesn't feed into life-dashboard. It doesn't talk to atproto. It stands alone — like Chisel stands alone for writing. The shared thread is the philosophy: mobile-first, tactile, respects the user.

## Next steps

- [x] Design the interaction model (step sequencer)
- [x] Choose stack (Svelte + Web Audio API)
- [ ] Scaffold the SvelteKit project
- [ ] Build the step sequencer grid (Phase 1)
- [ ] Web Audio engine: sample playback + precise timing
- [ ] Built-in drum kit (find CC0 samples)
- [ ] Pattern save/load (IndexedDB)
- [ ] Play/stop, BPM control
- [ ] Test on phone
- [ ] Phase 2: sound design, effects
- [ ] Phase 3: arrangement, export

## The pitch

*"A beat-making app that feels like playing. Tap the grid, hear the beat, make something. No menus, no routing, no 'where did I put that plugin.' Just rhythm."*
