# Wispr Flow (Android) — Reverse Engineering & UX Study Workspace

> **Status**: Milestone M0 scaffold created. Deep Android showcase/UX and service-architecture analysis will be populated in Milestone M1.

## Scope & Planned Artifacts

- **System-Wide Dictation Architecture**: Floating overlay bubble (`TYPE_APPLICATION_OVERLAY`) + `AccessibilityService` (`ACTION_SET_TEXT` / `AccessibilityNodeInfo` focus tracking) operating seamlessly alongside any third-party soft keyboard.
- **Optional Voice Keyboard (`InputMethodService`)**: Direct `InputConnection` text commit fallback when overlay/`AccessibilityService` injection is unavailable or when user prefers IME switching.
- **Interaction & Gesture Model**: Tap-to-dictate, press-and-hold, lock/cancel gestures, live waveform/transcription pill, and context-aware formatting/tones.
- **Visual & Brand Inspiration**: Top-layer micro-interaction polish and icon inspiration feeding into the unified app's branding and overlay design.
