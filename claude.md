# CLAUDE.md — Nova Project Guide

## # Project
**Nova** is a voice-first desktop agent for visually impaired and accessibility-focused users. Lets users control laptops via natural language commands (spoken or typed). 

**Stack:**
- Backend: Python 3.10+
- LLM: Gemini 2.5 Flash-Lite API (free tier)
- Speech: `speech_recognition` (STT), `pyttsx3` (TTS)
- Automation: `subprocess`, `pyautogui`, `webbrowser`, `Selenium`
- Config: `.env` for secrets, `config.py` for app registry

**No database, no frontend framework — keep lightweight.**

---

## # Conventions
- **Python code:** snake_case, type hints where feasible, docstring every function
- **Action schema:** Always `{"action": "...", "target": "...", "args": {...}}` — immutable structure
- **Accessibility first:** Every feature must work voice-only. No visual-only features.
- **Safety:** Confirm before email/file-delete/purchase/system-critical actions
- **Config changes:** Never hardcode; always use `config.py` or `.env`
- **API keys:** `.env` only, never in code or commit

---

## # Testing
- **Intent parser:** `python intent_parser.py` → type sample commands → check JSON output clean
- **Text mode:** `python main.py` → test 5+ commands end-to-end (open app, search, play music)
- **Voice mode:** `python main.py --voice` → speak 3+ commands, confirm STT+TTS work
- **Safety:** Try risky actions (delete, email) → confirm all ask for approval first
- **New feature:** Every action added to executor must have ≥1 manual test case

No automated test suite for week-1 MVP (manual integration testing OK).

---

## # Git workflow
- **Branch per feature:** `feature/intent-parser`, `feature/voice-io`, `feature/gmail-send`
- **Commit messages:** 
  - `"feat: add Gmail send action"`
  - `"fix: Spotify deep-link URI encoding"`
  - `"docs: update README with accessibility angle"`
- **Main branch:** Only complete, tested features. Never WIP.
- **Never commit:** `.env`, `__pycache__/`, `.pyc`, venv folder (`.gitignore` already set)

---

## # Boundaries
**DO NOT:**
- Auto-confirm Amazon purchases (always show cart, wait for human yes/no)
- Attempt Instagram automation (ToS violation, account ban risk — skip entirely)
- Store passwords in `.env` or code (use OAuth, session tokens only)
- Test with real Spotify Premium without explicit user consent
- Change OS-level settings without user confirmation (volume, system sleep, etc.)

**ALWAYS:**
- Confirm before: email send, file delete, checkout, system commands
- Test voice output works before deployment (TTS critical for accessibility)
- Gracefully handle API failures (Gemini down, no mic, no internet)
- Provide clear verbal feedback (not just silent success)

---

## Why this matters
Nova targets **blind and visually impaired users** — a real, underserved market. Every design decision (voice-first, confirm-before-risky, clear audio feedback) must reflect that. Without this clarity, project becomes another generic "control your laptop" tool. With it, you have a differentiated, purposeful product that solves a real problem.

Accessibility isn't a feature — it's the core thesis. Keep that front-and-center in all decisions.