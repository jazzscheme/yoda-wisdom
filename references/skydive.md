# Skydive & Real-Time Multimodal Agents: Architectural & IDE Implications

## 1. Overview: What is OpenAI's Skydive?
Announced in December 2026, Skydive marks a generational paradigm shift in agentic computer use, moving away from slow, turn-based screenshot loops to a real-time, streaming audio-visual-action loop.

Key capabilities highlighted in the announcement:
- Continuous live video streaming of the desktop instead of discrete screenshot polling.
- Streaming voice audio directly into and out of the model (sub-second full-duplex interaction).
- Real-time OS control operating 10x-26x faster than legacy computer-use implementations.
- Speculative execution: the agent begins the first step of a task while the user is still speaking.
- On-screen visual HUD overlay for pointing, circling, and annotating applications directly on the user's canvas.
- Input arbitration prioritizing human input (mouse movement immediately pauses agent control) with safety gates on high-consequence operations.

---

## 2. Emergent Benchmark: Real-Time Open-World Embodiment (e.g. Elden Ring)
A striking validation of this architecture is real-time autonomous gameplay in complex 3D environments (such as *Elden Ring* for an hour with zero human intervention):
- **Temporal & Spatial Grounding:** Moving beyond flat 2D bounding boxes and OCR to continuous 3D geometry, depth, camera motion, and physics anticipation.
- **Spoken Chain of Thought:** Continuous spoken commentary ("opening door", "checking surroundings", "curious about that light") acts as real-time audio-visual alignment, grounding the model's autoregressive attention before motor dispatch.
- **Virtual Embodiment:** Low-latency motor control (keyboard/mouse) combined with live video perception effectively treats complex digital worlds as a robotics domain without physical hardware constraints.

---

## 3. Gemini Counterpart: Native Multimodality & Unified Token Spaces
- **Native Multimodal Foundation:** Gemini models process audio waveforms, video frames, text, and actions within the same shared transformer trunk rather than a cobbled-together pipeline of separate models (STT -> LLM -> TTS -> Vision).
- **Gemini Multimodal Live API:** Persistent bi-directional WebSocket interface streaming raw audio and video frames in real time with sub-second latency, barge-in (interruption) support, and live function calling.
- **Action Spaces (RT-2, SIMA):** DeepMind's history of encoding continuous physical and digital actions (robot joint coordinates, 3D game mouse/keyboard commands) directly into the unified token vocabulary.

---

## 4. The Dream: Applying the Paradigm to Jedi & JazzScheme
While general desktop agents must guess what lies beneath raw screen pixels, Jedi and the JazzScheme runtime offer a unique architectural advantage: **reflective, homogeneous runtime access**.

### Dual-Rate Asymmetric Collaboration
- **Human Speed (AI Spotter Mode):** When the developer is exploring, designing, or coding, the AI watches via real-time screen/audio streaming, providing spoken pairing commentary and native HUD annotations/highlights over active editor buffers.
- **Machine Speed (Turbo Engine Mode):** When delegating execution (refactoring, compiling, evaluating), the AI drops out of slow human GUI emulation and executes in milliseconds via direct AST tools, catalog indexing, and live debuggee REPL sockets (`debug_evaluate`, `gsc`).

### Architectural Components for Jedi
1. **Screen / Buffer Capture:** Streaming active editor or designer frame buffers via native OS capture (e.g. `ScreenCaptureKit` on macOS) at dynamic frame rates.
2. **Native HUD Overlay Canvas:** In-process transparent JazzScheme canvas rendering non-blocking highlights, focus rings, and visual arrows without fighting the user's mouse cursor.
3. **Live REPL & Debuggee Integration:** Simultaneously listening to user voice and watching the screen while executing live evaluations and inspections in the running Scheme debuggee process.

---

## 5. Economics & Token Optimization
Continuous video and audio streaming carries high compute cost compared to discrete text turns:
- **Unoptimized Continuous Stream:** Streaming uncompressed audio and 2-5 FPS video can generate tens of thousands of tokens per minute, costing multiple dollars per hour of continuous streaming.
- **Editor-Specific Optimizations:**
  - **Perceptual Screen Hashing (Delta Frames):** Code editors are mostly static; send screen frames only when buffers change or during active scrolling.
  - **Region-of-Interest Cropping:** Stream only the focused buffer or active designer widget rather than full 4K monitors.
  - **Client-Side VAD:** Stream audio only during active speech.
  - **Ephemeral Pairing Bursts:** Engage live multimodal mode for 5-15 minute interactive troubleshooting or design sessions rather than 8-hour continuous background taps.
