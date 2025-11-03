## Heads-Up Display: Idea Lightbulb

An above-the-head lightbulb that lights up when someone has a "good idea." It listens to conversation cues and vibes using the GPT API, and triggers a physical bulb via an ESP32.

---

### Why
- **Playful signal**: Celebrate moments of insight with a literal lightbulb.
- **Speculative design**: Explore ambient, AI-mediated interactions in shared spaces.
- **Tech sketch**: Blend embedded hardware + on-device audio + cloud LLM reasoning.

---

### Concept Overview
- **Input**: Real-time audio from a microphone near the conversation.
- **Processing**: Lightweight VAD/keyword spotting on-device (ESP32) to gate audio chunks, then summarized/analyzed by GPT API.
- **Output**: Lightbulb turns on (and maybe sparkles) when GPT infers a "good idea" moment; optional haptic/beep.
- **Character**: Slightly cheeky; occasional false-positives are part of the charm.

---

### Architecture (Draft)
- **ESP32**
  - Microphone (I2S preferred). Optional button for manual trigger.
  - Wi‑Fi to call a small relay server or direct HTTPS to OpenAI-compatible API (buffered audio → embeddings/summarize → classify).
  - LED driver or relay for physical bulb; consider MOSFET/relay + isolated low-voltage control.
- **Cloud/Edge Service** (tiny server or serverless)
  - Receives short audio snippets or features.
  - Uses GPT to:
    - Summarize conversational window
    - Classify: { idea_moment: boolean, confidence: 0..1, rationale }
  - Returns a simple decision (and optional effect style: steady, pulse, sparkle).
- **Safety**
  - If using mains: isolated relay, proper enclosure, fusing.
  - Alternative: LED bulb or USB LED strip for demo.

---

### Development Status
- **Stage**: Concept + scaffolding
- **Tone**: Funny, speculative, but real hardware soon

---

### Hardware (Candidate Bill of Materials)
- ESP32 dev board (e.g., ESP32-WROOM or ESP32-S3)
- I2S microphone (INMP441/ICS-43434 or equivalent)
- LED bulb or LED strip (5V addressable recommended for safety) OR a safe relay + low-voltage lamp
- Power supply (5V with adequate current)
- Breadboard/wires, 3D-printed or craft enclosure for the "overhead" mount

---

### Firmware Plan (ESP32)
1. Audio capture (I2S), VAD gate, rolling buffer (e.g., last 10–20 seconds).
2. Network client: secure upload to edge endpoint; retry/backoff.
3. Local heuristics: simple keyword triggers ("what if", "idea", "we could") as a hint, not sole signal.
4. Light effects engine: steady-on, pulse, sparkle; timeouts and cool-downs.
5. Config over Wi‑Fi captive portal (SSID/password, endpoint URL, API key token proxy).

---

### Cloud/Server Plan
- Minimal endpoint `/analyze`:
  - Input: short audio chunk or pre-computed features + recent transcript (if available)
  - Uses GPT for: summarization → idea-signal classification
  - Output: `{ trigger: boolean, confidence: number, effect: "steady"|"pulse"|"sparkle", ttl_ms }`
- Privacy guardrails:
  - Keep audio windows short and transient; avoid storage by default.
  - Redact PII if using transcripts.
  - Local-only mode (no cloud) as stretch: on-device keyword + cheeky random sparkles.

---

### Setup (Early Sketch)
1. Firmware
   - PlatformIO/Arduino: flash ESP32 with I2S mic + Wi‑Fi credentials.
   - Set `EDGE_ENDPOINT` and local token proxy.
2. Server
   - Tiny Node/Python service exposing `/analyze` using GPT API.
   - Env vars: `OPENAI_API_KEY` (or compatible), `MODEL`, `LOG_LEVEL`.
3. Hardware
   - Start with a 5V LED strip on a desk stand. Move to overhead mount later.

---

### Milestones & Tracking
- [ ] Spike: ESP32 I2S mic read + VAD gate
- [ ] LED effect driver (steady/pulse/sparkle) with a test button
- [ ] Local keyword hints ("what if", "we could") for quick demos
- [ ] Edge endpoint `/analyze` using GPT classification
- [ ] End-to-end: speaking an idea lights the bulb
- [ ] Enclosure/mount prototype for the overhead gag
- [ ] Privacy/ethics note printed next to the device
- [ ] Optional: local-only whimsical mode (random sparkle on laughter)

---

### Classifier Prompt Sketch
Use a small, robust instruction that tolerates noise:

```text
You analyze a short, informal conversation snippet. Decide if someone proposed a novel, actionable idea.
Return JSON: { idea_moment: boolean, confidence: 0..1, rationale: string }
Signals: phrases like "what if", "we could", "here's an idea", PLUS specificity/actionability. Ignore filler and sarcasm when unsure.
Bias: prefer precision over recall; only trigger on clearly novel suggestions.
```

---

### Ethics & Privacy
- Post a clear note when the device is active.
- Default: no persistent audio storage; process transiently.
- Provide an obvious physical mute switch.
- Embrace that false positives are part of the joke; avoid shaming false negatives.

---

### Changelog
- 0.0.1 (2025-11-03) — Initial README, concept, and roadmap added.

---

### License
TBD. For now, personal, playful prototyping.

---

### Credits
Inspired by classic cartoon lightbulb gags and speculative design traditions.


