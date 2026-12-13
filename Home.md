# BillSplit for Android — Wiki

Welcome to the documentation Wiki for **BillSplit**, a native **Kotlin + Jetpack Compose** Android app for snapping restaurant receipts with **CameraX**, running **on-device ML Kit OCR**, assigning items to diners, and exporting clean text or PNG summaries.

Part of Brian Ward's open learning lab at **[sumoward.github.io](https://sumoward.github.io)** — zero API keys, zero ads, and privacy-first on-device processing.

## Quick Navigation

- **[Setup and Build](Setup-and-Build)** — SDK prerequisites, Gradle build/test/lint commands, demo mode, and CI checks
- **[Architecture](Architecture)** — OCR pipeline, integer-cent split calculator, local storage, and Mermaid diagram
- **[Usage and FAQ](Usage-and-FAQ)** — Snap → Assign → Split guide, math rules (tax/tip/service charge), privacy guarantees, and troubleshooting

- **[AI & Agent Lessons Learned](AI-Lessons-Learned)** — Integer-cent financial math, on-device ML Kit OCR testing, and JVM vs. emulator boundaries

## What Was Explored Here

- Combining **CameraX** with bundled **Google ML Kit Text Recognition** entirely on-device (no external LLM/OCR API keys)
- Designing exact integer-cent financial math for proportional taxes, discounts, service charges, tips, and partial assignments
- Rendering shareable PNG settlement summaries via Android `FileProvider` without leaking files or enabling cloud backup