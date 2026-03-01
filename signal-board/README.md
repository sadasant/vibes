# Signal Board

A conversational synthesizer. Not an eval framework. Not a chatbot UI. An instrument.

Two voices loop through a shared context window. You watch the signal. You turn knobs. You hear what happens. There is no "correct output." There is no score. There's just the sound of two minds oscillating, and your hands on the controls.

Moog didn't ask what the right note was. He built a thing that made sound interesting.

---

## The Idea

Language is a signal. Every conversation has frequency characteristics — warmth, density, rhythm, drift. Current tools treat conversations as transcripts to be graded. This treats them as waveforms to be shaped.

The interface is a synthesizer control surface:

- **Two panels** — left and right, like stereo channels. Each panel shows one voice in the conversation.
- **A loop** — the context window is a tape loop. When it fills, it compresses and restarts. The loop length is a slider. Short loops = fast oscillation, tight rhythms. Long loops = slow drift, memory, evolution.
- **Knobs** — each knob controls a semiotic dimension. Not parameters in a config file. Physical-feeling rotary controls that reshape the conversation in real time.
- **A visualizer** — the conversation rendered as signal. Color, amplitude, movement. Not a transcript with highlighting. A living waveform.

---

## Philosophy

### What this is not

- Not a prompt engineering tool (though it will teach you more about prompting than any course)
- Not an eval dashboard (though it reveals more about model behavior than any benchmark)
- Not a multi-agent framework (though agents flow through it)
- Not a product. It's an instrument.

### What this is

A space where you can *play* conversations the way you play a synthesizer. Turn a knob, hear the change. Patch one voice into another. Shorten the loop until the conversation becomes percussive. Lengthen it until it becomes ambient.

The interesting discoveries happen at the knobs, not at the destination.

### Design principles

1. **No scores.** Nothing is pass/fail. The visualizer shows shape, not judgment.
2. **No optimization.** You're not trying to converge. You're trying to explore.
3. **Comfortable controversy.** This will look wrong to eval people. It will look wrong to UX people. It will look right to musicians.
4. **Physical metaphors.** Knobs turn. Cables patch. Loops loop. The interface should feel like furniture, not software.
5. **Imperfection is signal.** The wobble, the drift, the unexpected resonance — that's not noise. That's the sound.

---

## Architecture

### The Loop Engine

The core primitive. Two LLM endpoints talking to each other (or one human + one LLM) inside a context window of variable length.

```
┌──────────────────────────────────────────────┐
│                 CONTEXT WINDOW               │
│            (tape loop — variable length)      │
│                                              │
│   ┌─────────┐                ┌─────────┐    │
│   │ Voice A │ ──── signal ──▶│ Voice B │    │
│   │  (left) │ ◀──── signal ──│ (right) │    │
│   └─────────┘                └─────────┘    │
│                                              │
│   ◀──────── loop length slider ──────────▶  │
└──────────────────────────────────────────────┘
         │              │              │
    ┌────┴────┐   ┌─────┴─────┐  ┌────┴────┐
    │  knobs  │   │ visualizer│  │ patches │
    └─────────┘   └───────────┘  └─────────┘
```

When the context fills:
- Compress the conversation (summarize, distill, or just truncate — this is a creative choice)
- Restart the loop with the compressed seed
- The compression method itself is a control: lossy vs. lossless, semantic vs. positional

**Loop length** maps directly to context window tokens. But the UI shows it as a time/frequency control:
- Short (256-1k tokens): staccato, reactive, almost call-and-response
- Medium (4k-16k tokens): conversational, thematic development
- Long (32k-128k tokens): ambient, deep memory, slow evolution

### The Signal Extractor

Lightweight analysis that runs on each message as it streams in. Not post-hoc evaluation — real-time signal decomposition.

Channels (each gets its own trace on the visualizer):

| Channel | What it measures | How (cheap) |
|---------|-----------------|-------------|
| **Valence** | Emotional polarity | Small classifier or lexicon-based |
| **Arousal** | Energy/intensity | Token entropy + punctuation density |
| **Dominance** | Who's steering | Response length ratio + question frequency |
| **Density** | Information per token | Embedding variance across sliding window |
| **Drift** | Distance from persona baseline | Cosine similarity to initial system prompt embedding |
| **Novelty** | New concepts entering | Inverse document frequency against conversation history |
| **Rhythm** | Turn-taking cadence | Message timing + length oscillation |

These don't need to be accurate. Synth meters aren't accurate. They need to be *responsive* — fast enough that turning a knob produces a visible change in the trace within one turn.

Implementation: run a small model (Haiku-class) or even a rule-based extractor in parallel with the main conversation. Emit channel values as Server-Sent Events alongside the streamed tokens.

### The Knobs

Each knob rewrites a portion of the system prompt in real time. The model never sees a number — it sees language. The knob is a continuous interpolation between two semiotic poles.

**Core knobs (ship with these):**

| Knob | Left pole (0) | Right pole (1) | What changes |
|------|--------------|----------------|-------------|
| **Agreement** | "Challenge every assumption. Find the flaw." | "Build on what's offered. Yes-and." | Cooperative vs. adversarial |
| **Density** | "Be sparse. Fragments. Space between words." | "Be thorough. Leave nothing implied." | Compression vs. expansion |
| **Persona grip** | "You are free. Drift wherever the conversation pulls you." | "You are [X]. Never break character. Snap back." | Looseness vs. rigidity |
| **Temperature** | (Literal model temperature, 0.0) | (Literal model temperature, 2.0) | The one knob that's actually a parameter |
| **Register** | "Speak plainly. No jargon. A child should understand." | "Use full technical vocabulary. Assume expertise." | Accessibility vs. precision |
| **Affect** | "You feel nothing about this." | "You feel everything about this." | Emotional engagement |

The interpolation between poles isn't linear text blending — it's a library of graduated prompt fragments at, say, 5 positions per knob, with smooth transitions between them. The fragments are handcrafted. This is where the instrument is *voiced*.

**Future: user-defined knobs.** Specify two poles and a name. The system generates intermediate positions. Your instrument, your controls.

### The Patch Bay

Route the output of one conversation into the input of another. This is where multi-agent becomes musical.

```
Voice A ──▶ [Density Filter] ──▶ Voice C
                                    │
Voice B ──▶ [Persona Snap] ───────┘
```

A patch cable is:
- A source (any voice's output stream)
- A transform (optional — any knob configuration acts as a filter)
- A destination (any voice's input)

You can:
- **Split** one voice into two listeners
- **Merge** two voices into one input (polyphony)
- **Filter** — route through a transformation stage (another agent that acts as a signal processor)
- **Feedback** — route output back to input (careful — this is where it gets weird and beautiful)

### The Visualizer

Not a chart. Not a dashboard. A living surface.

Think oscilloscope meets Rothko. The conversation's signal channels paint across a canvas in real time. Color maps to valence. Brightness maps to arousal. Width maps to density. The two voices paint from opposite sides, meeting in the middle.

When the loop restarts, the canvas doesn't clear — it layers. You see the history as sediment. Earlier loops fade but remain visible, like geological strata.

Technical approach:
- WebGL canvas with custom shaders
- Each signal channel drives a shader uniform
- Token stream → signal extraction → uniform updates → GPU renders
- 60fps target — the visualizer should feel analog, not computational

Alternative (simpler, v0.1): SVG waveform traces, one per channel, scrolling left like an EKG. Still alive-feeling, much easier to build.

---

## Implementation Plan

### Phase 0: The Tape Loop (Week 1-2)

The minimum playable instrument. One knob, one trace, one loop.

**Build:**
- Web app shell (Vite + vanilla JS or Svelte — stay light)
- WebSocket connection to a backend that wraps any OpenAI-compatible API
- Two-panel layout: left (Voice A), right (Voice B)
- Context window slider (loop length): 1k–32k tokens
- Loop mechanics: when context fills, compress via summary prompt, restart
- One knob: Agreement (adversarial ↔ cooperative)
- One visualizer trace: Valence (simple lexicon-based, no ML needed yet)

**Feel check:** Does turning the Agreement knob feel like turning a knob? Is the response visible within one turn? Does the loop restart feel like a beat, not a crash?

### Phase 1: The Mixer (Week 3-4)

More channels. More knobs. The instrument starts to have range.

**Build:**
- Add remaining core knobs (Density, Persona Grip, Temperature, Register, Affect)
- Add signal channels: Arousal, Dominance, Drift, Density
- Signal extraction via Haiku or rule-based classifiers
- Visualizer upgrade: multiple traces, color-coded
- Knob UI with proper rotary controls (Web Audio API knob patterns)
- Preset system: save/load knob configurations as "patches"

### Phase 2: The Patch Bay (Week 5-6)

Multi-voice. Signal routing. This is where it becomes a modular synth.

**Build:**
- Support for 3+ simultaneous voices
- Patch cable UI: drag from output to input
- Transform stages: route through a knob configuration as a filter
- Split/merge/feedback routing
- Visual representation of signal flow

### Phase 3: The Voice (Week 7-8)

Voice model integration. The signal becomes literal sound.

**Build:**
- TTS integration for voice output (ElevenLabs, or local)
- STT integration for voice input
- Prosody mapping: knob positions influence voice characteristics
- The visualizer becomes an audio visualizer simultaneously
- Real-time voice-to-voice conversation with live knob control

### Phase 4: The Instrument (Ongoing)

**Build:**
- User-defined knobs (specify poles, auto-generate gradients)
- Shareable patches (export knob configs + routing as JSON)
- Recording: capture a session as a replayable artifact
- MIDI input: map physical MIDI controllers to knobs
- Community patch library

---

## Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Frontend | Svelte or vanilla JS | Light. No framework ceremony. Synths don't use React. |
| Visualizer | WebGL (Three.js or raw) | Needs to feel analog. 60fps. Shaders. |
| Knob UI | Custom web components | Existing synth knob libraries exist. Steal from them. |
| Transport | WebSocket | Real-time bidirectional. Token streaming + signal channel updates. |
| Backend | Node.js or Bun | Thin. Proxies to LLM APIs. Manages loop state + signal extraction. |
| Signal extraction | Rule-based + Haiku | Cheap, fast, good enough. Accuracy doesn't matter. Responsiveness does. |
| LLM | Any OpenAI-compatible API | The instrument shouldn't care what's inside the voice. |
| Voice (Phase 3) | ElevenLabs / Whisper | Or whatever's fastest for real-time voice round-trip. |

---

## Open Questions

1. **Compression as creative control.** When the loop restarts, how you compress the prior conversation seeds the next loop. This could itself be a knob — "Memory fidelity." Lossy compression = the conversation mutates each loop. Lossless = it deepens. What happens at full loss? Pure amnesia loops?

2. **Audience mode.** What if you're not one of the voices? What if you're just watching two agents loop and turning knobs? A spectator sport. Generative radio. Conversational ambient music.

3. **Recording and playback.** If you record a session, can you replay it with different knob positions? Remix a conversation. Same words, different signal processing. Does it feel different?

4. **Phase and interference.** When two voices sync (similar valence, matching rhythm), what happens visually? Constructive interference — brighter, louder. When they clash — destructive interference, visual cancellation. The visualizer shows resonance and dissonance.

5. **The empty patch.** What does silence look like? If you set all knobs to minimum and let the loop run — what's the ground state of a conversation? Is there one?

---

## Name

**Signal Board.** Because it is one. Because "board" is both a mixing board and a surfboard — you ride the signal, you don't control it. Because "signal" is both the technical term and the philosophical one — everything is signal, including the noise.

Or just call it **Board**. The rest is implied.

---

*"I don't know anything about music. In my line you don't have to."*
— Elvis Presley

*We don't know anything about conversation. In this line, that's the point.*
