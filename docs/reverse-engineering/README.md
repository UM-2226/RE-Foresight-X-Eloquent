# Reverse Engineering Documentation

This directory houses clean-room reverse-engineering specifications, UI/UX studies, architecture notes, and behavioral parity checklists for the unified Android implementation in `UM-2226/RE-Foresight-X-Eloquent`.

## Target Reference Systems

1. **[Google Foresight](./google-foresight/README.md)** — Primary local AI workspace, hardware-aware model recommendation & benchmarking, knowledge/file-backed context, and interactive chat/prompt workflows.
2. **[Google Eloquent](./google-eloquent/README.md)** — Co-primary on-device voice dictation, transcription, rewriting/refinement tones, personal dictionary, and low-latency audio capture workflows.
3. **[Wispr Flow (Android)](./wispr-flow-android/README.md)** — System-wide Android dictation UX reference (floating overlay bubble + `AccessibilityService` text injection alongside any soft keyboard + optional dedicated Voice IME).

## Unified Architecture Placeholder

The Android application consolidates **Foresight** and **Eloquent** into a single unified multi-module Android app sharing:

- **Shared Local AI Engine (`LiteRT-LM` + `LiteRT` / `EmbeddingGemma`)**: Single on-device inference runtime powering Gemma E2B / E4B text generation, audio/speech transcription (e.g., Parakeet TDT / local ASR), and local vector embeddings without redundant model loads.
- **Runtime Device Capability & Benchmark Recommender**: Dynamic hardware inspection (available RAM, SoC/GPU/NPU delegates, storage, and quick micro-benchmarking) at runtime on modern Android devices to recommend optimal quantizations and model tiers (e.g., E2B vs. E4B) without hardcoding device-specific assumptions.
- **UI & Design System Layer**: Faithful Material 3 adaptation of the macOS Foresight and Eloquent interfaces alongside a Wispr Flow-inspired system-wide Android dictation overlay.

## Binary-Exclusion & Public-Repo Privacy Policy

- **No Proprietary Binaries in Git**: Upstream `.dmg`, `.app`, extracted Apple Mach-O/Flutter binaries, `.car` asset archives, `.apk` artifacts, `.litertlm`/`.tflite` model weights, and signing keystores are strictly excluded via `.gitignore` and stored only in local staging outside the repository.
- **No Personal Device Metadata**: Because this repository is public, documentation, specs, commit messages, and source files must remain strictly device-agnostic and must never include personal device specifications or hardware identifiers.
- **Clean-Room Documentation**: Subfolders contain architecture analyses, feature matrices, UI token specs, and design decisions derived for Android parity.
