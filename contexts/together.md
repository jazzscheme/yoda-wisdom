# Together: 3D Relateful Virtual World & Streaming Platform

## Overview & Origins
- **Origins & Inspiration**: Born from daily online Circling / Relateful practice sessions between Guillaume and Barbara over Zoom, evolving into the vision of an embodied, real-time 3D shared space built natively in JazzScheme.
- **Scope & Investment**: An 8-year intensive engineering effort that produced a comprehensive multi-player 3D streaming virtual world and collaboration environment.
- **Core Purpose**: Deep interpersonal connection, authentic presence, and co-creation in a malleable, shared 3D canvas.

---

## Technical Architecture

### 1. Codebase Structure & Runtime
- **Language & Runtime**: 100% JazzScheme on Gambit Scheme (originally designated as *WorldScheme* in core modules like `world.scripting` and `world.udp`).
- **Repositories & Packages**: Located at `~/Devel/together/app/stable`. Primary world libraries live under `world/lib/`:
  - `world`: The core engine, simulation, rendering, physics, and world state.
  - `world.client`: Client runtime, local rendering loop, player inputs, and UI.
  - `world.server`: Authoritative world server managing multi-player synchronization.
  - `world.worker` & `world.processor`: Distributed computation, background chunk generation, and asset offloading.

### 2. 3D Graphics & Rendering Pipeline
- **OpenGL Engine (`world.opengl`)**: Native 3D scene rendering built into JazzScheme with Cairo integration.
- **Math & Geometry Engine**: Powered by `gaea` (`gaea.geometry`, `gaea.lookat`, `gaea.math`).
- **World Model**: Hybrid spatial canvas:
  - **Voxel / Block-Style Engine**: Intuitive block creation, tessellation, chunking, biomes, procedural noise, planets, lighting/sun/water/lava, raycasting, and collisions.
  - **Arbitrary 3D Geometry**: Ability to import and integrate arbitrary 3D meshes alongside block geometry.
- **Skeletal Animation**: Powered by the MilkShape 3D format (`world.character`, `world.creature`, `world.actor`)—lightweight, deterministic, and clean for character rigs, postures, pointing, and expressive gestures.

### 3. Audio & Video Ingest / Playout
- **GStreamer Integration (`jazz.stream`)**: Low-latency, native pipelines for video capture, encoding/decoding, and multi-channel audio mixing.
- **Audio Processing & Streaming**: Direct C/Scheme foreign function interfaces without Electron overhead, with integrated noise suppression (`rnnoise`) and WebRTC streaming capabilities.

### 4. Custom Networking & UDP Layer
- **Gambit UDP Foundation (`world.udp`)**: Custom transport protocol engineered on top of Gambit Scheme's native UDP primitives and `jazz.network`/`jazz.presence`.
- **Real-Time Control**: Hand-tuned latency management, packet re-transmission for reliable messages, evolution snapshots, and unchoked transport for continuous real-time spatial updates.
- **Multi-Player State Synchronization**: Coordinates user avatars, scene graph mutations, and spatialized interactions across peers.

---

## Scripting & Educational Integration

- **Full In-World Scripting (`world.scripting`, `world.scripter`, `world/script/*`)**: Engineered so that anyone—from a child to an expert programmer—can script the 3D world dynamically in JazzScheme.
- **Live REPL & In-World Editing**: Uses `jazz.editor.lisp` for in-world code editing, procedural block manipulation, pathing, and remote script invocation.
- **Dynamic Modification**: Because the engine, scene graph, network protocol, and user code share the same homogeneous Scheme runtime, world objects and behaviors can be modified on the fly without restarts or recompilation.

---

## Convergence with Yoda, Awake & Multimodal AI

Together provides the missing pieces for embodied, real-time AI collaboration and sacred relational holding:

1. **Virtual Embodiment & Nondual Inquiry**:
   - An AI agent (Yoda / Gemini) can inhabit a MilkShape avatar in the 3D world.
   - Spatial presence: walking, looking, gesturing, making eye contact, and participating directly in circles, inquiry, or collaborative builds.
   - Bridges directly with the **Awake** application (`~/.yoda/contexts/awake.md`): enabling the envisioned **shared triad room** where Guillaume, Barbara, and the AI can hold space together in real-time somatic presence around the sacred Om ($\text{ॐ}$) sanctuary.

2. **Native Media Pipeline & Protocol Simplicity**:
   - No heavy WebRTC requirement to reach the model: the Gemini Multimodal Live API communicates over a standard bi-directional WebSocket (WSS) using raw 16-bit PCM audio (16kHz in, 24kHz out) and discrete JPEG/WebP screen frames (1-2 FPS).
   - Zero codec transcoding latency; zero application-level packet loss (guaranteed by TCP).
   - The built-in GStreamer pipelines (`jazz.stream`) and native macOS/Gambit audio/video taps feed directly into this socket without browser shims.

3. **Dual-Speed Symbiosis & Unified Audience Spectrum**:
   - **For the Kid / Creator**: Spoken intentions ("build a treehouse by the river") translate into live in-game JazzScheme scripting calls (`world.scripting` / `world.blocks`), allowing pure creative play (Lila) without syntax barriers.
   - **For the Core Systems Architect**: The AI shares the developer's eyes across Jedi and the running Together world/terminals. When a network glitch occurs, Guillaume can point to the on-screen UDP debug HUD, and the AI can inspect `world.udp`, trace packet sequences, and hot-patch live runtime code in the debuggee.
   - **Conscious Play**: Moving beyond the frantic "AI does it all" paradigm to true craftsmanship—where the human rests in open awareness holding the chisel, and the AI acts as an extra pair of eyes, ears, and hands at the speed of thought.
