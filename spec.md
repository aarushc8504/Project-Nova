# Nova — Voice & Text Controlled Desktop Agent
## Technical Specification Sheet
**Version:** 1.0 (Draft) | **Date:** July 2026 | **Status:** Pre-development

---

## 1. Project Summary

| Field | Detail |
|---|---|
| **Name** | Nova |
| **Type** | Agentic desktop automation system |
| **Core capability** | Converts natural language (voice or text) into executed OS/app-level actions |
| **Key differentiator** | Tiered execution strategy — generalizes beyond a fixed app list via vision-based fallback, rather than requiring every capability to be hand-coded |
| **Target platforms** | Desktop (Windows primary; macOS/Linux as stretch goals) |
| **Development approach** | Solo build, AI-assisted (Claude Code), staged rollout by tier |
| **License model** | Not yet decided |

---

## 2. Objectives

- Let a user control a laptop through natural spoken or typed commands
- Support both known, high-frequency apps (Spotify, Chrome, YouTube) and arbitrary/unknown apps via fallback
- Operate on free-tier APIs wherever possible, with a no-API-key offline mode as insurance
- Keep a human in the loop for irreversible or high-risk actions
- Build incrementally: Tier 1 → Tier 2 → Tier 3, each validated before the next is layered on

---

## 3. System Architecture

**Pipeline:** Input capture → Language understanding → Action routing → Tiered execution → User feedback

Each stage is decoupled — components (STT engine, LLM provider, execution tier) can be swapped or upgraded independently without redesigning the pipeline.

```
Voice/Text Input → STT (if voice) → Intent Parser (LLM) → Action Schema (JSON)
      → Agent Orchestrator (routing + safety checks)
            → Tier 1: Known App Registry
            → Tier 2: Web/URL Resolver
            → Tier 3: Vision Fallback
      → Executors (subprocess / Selenium / pyautogui)
      → Feedback Layer (text / TTS) → back to user
```

---

## 4. Functional Requirements

### 4.1 Input Layer
- [ ] Accept typed text input via chat interface or global hotkey
- [ ] Accept voice input via microphone
- [ ] Wake-word or hotkey-triggered listening mode (not always-on)
- [ ] Auto-stop recording on silence detection
- [ ] Configurable max recording duration

### 4.2 Speech-to-Text (STT)
- [ ] Primary engine: Whisper (offline) or Google Speech Recognition (cloud)
- [ ] Local fallback: faster-whisper for zero-cost/zero-cloud-dependency operation
- [ ] Configurable model size (tiny/base/small/medium) — speed vs. accuracy tradeoff

### 4.3 Intent Parser (LLM)
- [ ] Primary provider: Gemini 2.5 Flash-Lite (free tier)
- [ ] Multi-provider fallback capability (OpenAI/Anthropic/Ollama swappable via config)
- [ ] Fully local/offline mode via Ollama (zero API keys, zero quota risk)
- [ ] Fixed structured JSON action schema: `{"action": str, "target": str, "args": {...}}`
- [ ] Schema versioning to allow new action types without breaking existing ones

### 4.4 Agent Orchestrator
- [ ] Validates parsed JSON before dispatch
- [ ] Tier escalation logic (1 → 2 → 3)
- [ ] Mandatory confirmation before irreversible actions (purchases, deletions, sent messages)
- [ ] Confidence-gated confirmation: vision-fallback actions below a set confidence threshold show the user a marked screenshot and require approval before executing
- [ ] Max-retry cap per task (prevents infinite fallback loops)
- [ ] Per-task timeout (kills hung automation attempts)

### 4.5 Tier 1 — Known App Registry
- [ ] Config-driven map: app/site → execution method
- [ ] Easily extensible (add apps without touching core logic)
- [ ] Executors: `subprocess`, `os.startfile`, `webbrowser`

### 4.6 Tier 2 — Web/URL Resolver
- [ ] Browser automation via Selenium or Playwright
- [ ] In-page navigation and search for sites outside the registry
- [ ] Browser session reuse across commands where possible

### 4.7 Tier 3 — Vision Fallback
- [ ] Screenshot capture → LLM identifies click/type target → execution via `pyautogui`
- [ ] Screenshot downscaling/cropping before sending to LLM (reduce token cost, improve focus)
- [ ] Post-action verification: re-screenshot to confirm the action succeeded; retry if not (bounded by max-retry cap)
- [ ] **Macro learning:** successful vision-fallback sequences are saved as reusable macros keyed to intent + app/site; future matching intents attempt the saved macro before invoking vision again
- [ ] Macro invalidation and re-learning if a saved macro fails (e.g., UI changed)

### 4.8 Feedback Layer
- [ ] Text and/or TTS confirmation of task completion
- [ ] TTS providers: pyttsx3 or edge-tts (free); paid provider swappable later
- [ ] Clarification prompts when intent parsing is ambiguous — ask before acting

### 4.9 Logging, Memory & Replay
- [ ] Action log per execution: input intent, parsed JSON, tier used, outcome, timestamp
- [ ] `replay last N actions` command
- [ ] `undo last action` command
- [ ] Typed persistent memory: facts, preferences, macros, session summaries
- [ ] Session auto-summarization on shutdown

### 4.10 Security & Safety
- [ ] Whitelist for any shell-level command execution
- [ ] Blocklist for dangerous OS calls (sudo, shutdown, disk operations, etc.)
- [ ] Refuse to read/expose secret files (`.env`, credentials, API keys)
- [ ] Localhost-only binding if a local dashboard/server is added
- [ ] Input length cap on text commands

### 4.11 Configuration
- [ ] Single `.env`-style file for all keys/toggles
- [ ] One-flag offline mode (local LLM + local STT + free TTS)
- [ ] Rate-limit-aware backoff per provider (queue/delay rather than hard-fail)

### 4.12 Cross-Platform (stretch goal)
- [ ] OS auto-detection (Windows/macOS/Linux)
- [ ] Abstracted platform API layer for screenshot, clipboard, notifications, volume/brightness, app launching

---

## 5. Non-Functional Requirements

| Category | Requirement |
|---|---|
| **Cost** | Must run on free-tier APIs by default; offline mode as zero-cost fallback |
| **Latency** | Tier 1 actions: near-instant. Tier 2: a few seconds. Tier 3: acceptable up to ~5–10s given verification retries |
| **Reliability** | Tier 3 failures must degrade gracefully (ask user) rather than silently fail or loop |
| **Extensibility** | New apps/capabilities addable via config/registry, not core code changes |
| **Privacy** | No sensitive data (credentials, personal files) exposed to LLM calls or logs |
| **Portability** | Core logic OS-agnostic; only the executor layer is platform-specific |

---

## 6. Technology Stack

| Layer | Technology |
|---|---|
| Language Understanding | Gemini 2.5 Flash-Lite (free tier); Ollama (offline fallback) |
| Speech-to-Text | Whisper (offline) / Google Speech Recognition / faster-whisper |
| Text-to-Speech | pyttsx3 (offline) / edge-tts |
| App Launch / OS Control | Python `subprocess`, `os.startfile`, `webbrowser` |
| Browser Automation | Selenium / Playwright |
| Screen Automation (fallback) | `pyautogui` + screenshot analysis via LLM |
| Trigger / Hotkey | `keyboard` library, or wake-word via `pvporcupine` |
| Music Control | Spotify Web API (OAuth) or `spotify:` URI deep links |
| Memory/Storage | Local JSON/SQLite for logs, macros, session memory |

---

## 7. Data Schemas

**Action Schema (v1):**
```json
{
  "action": "play_music",
  "target": "spotify",
  "args": { "song": "Shape of You" },
  "confidence": 0.94
}
```

**Macro Schema:**
```json
{
  "macro_id": "amazon_search_v1",
  "intent_pattern": "search {item} on amazon",
  "app": "chrome",
  "steps": [
    { "type": "click", "coords": [x, y], "label": "search bar" },
    { "type": "type", "text": "{item}" },
    { "type": "click", "coords": [x, y], "label": "search button" }
  ],
  "success_count": 12,
  "last_verified": "2026-07-20"
}
```

**Action Log Entry:**
```json
{
  "timestamp": "...",
  "intent_text": "...",
  "parsed_action": {...},
  "tier_used": 1,
  "outcome": "success",
  "duration_ms": 340
}
```

---

## 8. End-to-End Example Workflow

1. User: "play Shape of You on Spotify" (voice)
2. STT converts audio → text
3. Intent Parser returns structured JSON: `action=play_music, target=spotify, song="Shape of You"`
4. Orchestrator checks Tier 1 registry — Spotify is known
5. Executor calls Spotify Web API or opens `spotify:` deep link
6. Feedback layer confirms: "Now playing Shape of You on Spotify"
7. Action logged

---

## 9. Development Phases

| Phase | Scope |
|---|---|
| **Phase 1 (Week 1)** | Intent parser + JSON schema + orchestrator skeleton; Tier 1 registry + executors; basic voice/text input |
| **Phase 2** | STT/TTS full integration; feedback layer; logging |
| **Phase 3** | Tier 2 browser automation |
| **Phase 4** | Tier 3 vision fallback + verification loop |
| **Phase 5** | Macro learning; confidence-gated confirmation; replay/undo |
| **Phase 6** | Security hardening pass; offline/free mode; cross-platform support |

---

## 10. Known Risks & Constraints

- Gemini free-tier rate limits (~15 RPM, ~1,000–1,500 RPD for Flash-Lite) may throttle heavy vision-fallback use — mitigated by offline mode and macro learning reducing repeat vision calls
- Vision fallback accuracy on small/dense UI targets is inherently limited by Flash-Lite's grounding ability — mitigated by confidence gating and verification retries
- Multi-round-trip vision tasks consume quota faster than Tier 1/2 — monitor and cap retries
- OS-level permissions (mic, accessibility/automation access) require one-time manual setup per machine — cannot be automated away

---

## 11. Out of Scope (v1)

- Multi-user support / shared accounts
- Mobile platform support
- Cloud-hosted deployment (local-only for now)
- Third-party plugin/extension system
