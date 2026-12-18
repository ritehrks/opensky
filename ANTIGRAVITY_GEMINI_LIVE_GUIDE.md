# Antigravity Implementation Guide: Gemini Live TPM Optimization for Opensky

This repository is a personal fork of `saadkamal/opensky` configured to run smoothly on the **Google AI Studio Gemini 4 Live Free Tier (65,000 TPM)** without hitting rate limits during multi-minute desktop sessions.

> **Instructions for Antigravity Agent:** Read `AGENTS.md` and inspect each target file listed below before making edits. Follow the existing code style (CommonJS, zero unnecessary dependencies, `node --test` unit tests). Do **not** break OpenRouter, OpenAI, or local Ollama/Whisper paths.

---

## 1. Goal & Why These Changes Matter

On Google AI Studio's free tier, **Gemini 4 Live** has a **65,000 Tokens Per Minute (TPM)** cap (with no strict 20 RPD cap). Streaming continuous 1 FPS screenshots + audio + growing conversation history quickly pushes a session over 65k TPM.

We solve this purely via **native Gemini Live API controls + smart client-side frame gating** (zero extra LLM summarization calls):

1. **Server-side `contextWindowCompression` (`slidingWindow`):** Automatically trims older context on Google's side before token count spikes.
2. **Low `mediaResolution` (`MEDIA_RESOLUTION_LOW`):** Cuts per-frame image token cost by **4x** (64 tokens/frame instead of 256 tokens/frame), with an easy override to `MEDIA_RESOLUTION_MEDIUM` if tiny UI text needs higher clarity.
3. **`turnCoverage` + Client-Side Frame Gating:** Avoids burning tokens on idle silence and unchanged screens.

---

## 2. Local Setup & Installation (Windows / Dev Environment)

### Prerequisites
- **Node.js 20+ (LTS)** and `npm`
- **Git** (or GitHub CLI `gh`)
- A **Google AI Studio API Key** (`AIza...`) from Google AI Studio (`aistudio.google.com/apikey`)

### Clone & Install
```bash
gh repo clone ritehrks/opensky
cd opensky
npm install
```
*(Or clone via Git using your fork's HTTPS/SSH remote URL from GitHub.)*

### Run & Verify
```bash
# Run full unit test suite (Node built-in test runner)
npm test

# Run only Gemini tests while iterating
node --test test/gemini.test.js

# Launch the Electron desktop app in dev mode
npm start
```

### Optional: Synthetic Live Handshake Check (Verifies Real API Schema)
Set your key in PowerShell or bash and run the repo's built-in Gemini check script:
```powershell
# PowerShell (Windows)
$env:GEMINI_API_KEY="YOUR_AI_STUDIO_KEY"
node scripts/check-gemini.js
```
*(Inspect `scripts/check-gemini.js` first to confirm the exact env var name it expects.)*

### Optional: Build Local Windows Binary
```bash
npm run pack   # Unpacked dev build
npm run dist   # Full installer via electron-builder
```

---

## 3. Codebase Map (Files to Inspect First)

Before editing anything, read these files completely:
- `app/gemini-wire.js` — Builds the Gemini Live WebSocket `setup` payload for Google AI Studio (and the separate `session.update` payload for OpenRouter).
- `app/gemini.js` — `class Gemini` WebSocket client; manages connection lifecycle, audio streaming, JPEG screen frame sending (`this.send(...)`, `this.lastSent`), tool calls, and session resumption.
- `app/share.js` — Screen capture loop and frame sizing/encoding.
- `app/ai.js` & `app/providers.js` — Default Gemini models (`gemini-4-live`) and provider metadata.
- `app/settings.js` — Persistent user preferences (check how options are stored/validated before adding any new preference).
- `test/gemini.test.js` — Existing unit tests for Gemini Live wire protocol and client behavior.
- `scripts/check-gemini.js` — Opt-in synthetic integration check against the live WebSocket endpoint.

---

## 4. Implementation Tasks (Execute in Order)

### Task 1: Enable `contextWindowCompression` (`slidingWindow`) in `app/gemini-wire.js`
1. Inspect the Google AI Studio `setup` builder inside `app/gemini-wire.js` (the branch that sends `{ setup: { model: "models/" + model, generationConfig: ..., systemInstruction: ... } }`).
2. Add top-level `contextWindowCompression` inside `setup` (Google AI Studio branch **only** — do **not** add to the OpenRouter `session.update` branch):
   ```js
   contextWindowCompression: {
     triggerTokens: String(triggerTokens), // default: "16000"
     slidingWindow: {
       targetTokens: String(targetTokens), // default: "8000" (must be < triggerTokens)
     },
   },
   ```
3. Make defaults tunable via environment variables (and/or preferences if cleanly wired):
   - `OPENSKY_GEMINI_TRIGGER_TOKENS` (default `16000`)
   - `OPENSKY_GEMINI_TARGET_TOKENS` (default `8000`)
   - Validate that `targetTokens < triggerTokens` and both are positive integers; fall back to defaults if invalid.
4. Preserve all existing fields (`model`, `systemInstruction`, `tools`, `inputAudioTranscription`, `outputAudioTranscription`, `sessionResumption` / `handle`, etc.).

---

### Task 2: Configure Low `mediaResolution` in `generationConfig` (`app/gemini-wire.js`)
1. Inside the Google AI Studio `setup.generationConfig` object:
   ```js
   generationConfig: {
     responseModalities: ["AUDIO"],
     mediaResolution: mediaResolution, // default: "MEDIA_RESOLUTION_LOW"
   },
   ```
2. Support overriding via env var `OPENSKY_GEMINI_MEDIA_RESOLUTION`:
   - Allowed values: `"MEDIA_RESOLUTION_LOW"` (default, ~64 tokens/frame), `"MEDIA_RESOLUTION_MEDIUM"` (~256 tokens/frame), `"MEDIA_RESOLUTION_HIGH"`.
   - Ignore invalid values and fall back to `"MEDIA_RESOLUTION_LOW"`.
3. Keep `MEDIA_RESOLUTION_LOW` as default for free-tier TPM safety, while making it a 1-line switch to `MEDIA_RESOLUTION_MEDIUM` if fine text reading on dense screens needs a boost.

---

### Task 3: `turnCoverage` + Smart Client-Side Frame Gating (`app/gemini-wire.js`, `app/gemini.js`, `app/share.js`)

> **CRITICAL API COMPATIBILITY NOTE:**
> On Gemini 3.1+ and **Gemini 4 Live**, the server default is `TURN_INCLUDES_AUDIO_ACTIVITY_AND_ALL_VIDEO`, and some Live API versions reject `TURN_INCLUDES_ONLY_ACTIVITY` with a WebSocket `1007` (Invalid Argument) error.

Implement this safely in two layers:

#### Layer A — Opt-in / Verified `realtimeInputConfig.turnCoverage` (`app/gemini-wire.js`)
- Support `OPENSKY_GEMINI_TURN_COVERAGE` in `setup.realtimeInputConfig`:
  ```js
  realtimeInputConfig: {
    turnCoverage: turnCoverage, // e.g., "TURN_INCLUDES_ONLY_ACTIVITY" or "TURN_INCLUDES_AUDIO_ACTIVITY_AND_ALL_VIDEO"
  }
  ```
- During live verification (`scripts/check-gemini.js`), test whether `gemini-4-live` accepts `TURN_INCLUDES_ONLY_ACTIVITY`.
  - If accepted with `setupComplete`: set `TURN_INCLUDES_ONLY_ACTIVITY` as default.
  - If rejected (`1007` / setup error): do **not** send `TURN_INCLUDES_ONLY_ACTIVITY` by default; omit `turnCoverage` (or default to `TURN_INCLUDES_AUDIO_ACTIVITY_AND_ALL_VIDEO`) and rely on **Layer B** below.

#### Layer B — Client-Side Frame Gating & Throttling (`app/gemini.js` & `app/share.js`)
Even when `turnCoverage` includes all video, we can drastically reduce TPM by not streaming redundant frames during silence:
1. Inspect how `app/share.js` and `app/gemini.js` currently decide when to send JPEG frames (check `lastSent`, diffing, and speech/mic state).
2. Add **free-tier friendly frame gating** (enabled by default for Google Gemini Live, configurable via `OPENSKY_GEMINI_IDLE_FRAME_MS`):
   - **Skip identical/unchanged frames:** If the new JPEG buffer (or a fast hash/byte comparison) matches the last sent frame, do not resend it.
   - **Throttle idle frames:** When no voice activity / tool call is active, increase minimum interval between screen frames (e.g., `3000ms`–`5000ms` idle vs `1000ms` during active speech or immediately after a tool/action completes).
   - **Always send a fresh frame** immediately when speech starts and right after executing a desktop action so the model sees updated UI state with minimal latency.

---

### Task 4: Token Usage Logging & Graceful 429 / Quota Handling (`app/gemini.js`)
1. Inspect incoming WebSocket message handling in `app/gemini.js`.
2. If server messages include `usageMetadata` (e.g., `totalTokenCount`), log it when debug/verbose mode is enabled so we can verify real TPM consumption during a 5-minute session.
3. Check how WebSocket close codes / quota errors (`429`, `RESOURCE_EXHAUSTED`, or `1008`/`1011`) are surfaced to the UI. Make sure the user gets a clear, friendly message (e.g., *"Gemini free-tier per-minute limit reached — pause ~30s or start a fresh session"*) instead of a cryptic disconnect.

---

### Task 5: Tests & Verification
1. **Update/add unit tests in `test/gemini.test.js`:**
   - Assert Google AI Studio `setup` payload includes:
     - `contextWindowCompression.triggerTokens` and `contextWindowCompression.slidingWindow.targetTokens`
     - `generationConfig.mediaResolution` (`MEDIA_RESOLUTION_LOW` by default, respects env override)
     - `realtimeInputConfig.turnCoverage` when configured
   - Assert invalid `targetTokens >= triggerTokens` safely falls back to valid defaults.
   - Assert OpenRouter `session.update` payload is **not** polluted with Google-specific fields.
   - Assert duplicate/idle frames are gated/throttled as designed, while action-result frames pass through immediately.
2. **Run all tests:**
   ```bash
   npm test
   ```
   Every test in the repo must pass with zero regressions.
3. **Run live verification (when API key is provided):**
   - Run `scripts/check-gemini.js` against `gemini-4-live` and verify `setupComplete` succeeds cleanly without WebSocket `1007` errors.
4. **Update a short status summary** at the bottom of this file (or in commit messages) noting whether `TURN_INCLUDES_ONLY_ACTIVITY` was accepted by `gemini-4-live` or if Layer B frame gating is the active primary defense.

---

## 5. Ready-to-Use Prompt for Antigravity

Once you clone this repo and open it in Antigravity, paste this prompt:

> Read `AGENTS.md` and `ANTIGRAVITY_GEMINI_LIVE_GUIDE.md` completely. Inspect `app/gemini-wire.js`, `app/gemini.js`, `app/share.js`, `test/gemini.test.js`, and `scripts/check-gemini.js`. Implement Tasks 1 through 5 from `ANTIGRAVITY_GEMINI_LIVE_GUIDE.md` cleanly on a new branch `feat/gemini-live-tpm-optimization`, run `npm test` to verify all unit tests pass, and summarize the exact changes and how to test them on Windows with my Google AI Studio API key.
