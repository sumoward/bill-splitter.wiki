# AI & Agent Lessons Learned (BillSplit for Android)

This page records what we learned about working with AI and autonomous coding agents while building **BillSplit** (`sumoward/bill-splitter`).

## How AI & Agents Interacted with Kotlin, Compose & On-Device OCR

- **Integer-cent arithmetic prevents subtle floating-point bugs:** Representing money strictly in integer cents with explicit remainder distribution made proportional tax, service-charge, discount, and tip splits deterministic and easy for agents to prove with JVM unit tests.
- **Decoupling receipt parsing from CameraX/ML Kit speeds up iteration:** Feeding plain recognized-text fixtures into the receipt line-item parser let agents iterate on messy restaurant receipt formats (discounts, quantities, VAT lines, currency symbols) in milliseconds without booting an Android emulator.
- **Privacy-by-default constraints simplify architecture:** Choosing bundled on-device Google ML Kit OCR with no cloud API keys and no cloud backup eliminated an entire class of auth, key-management, and privacy failure modes.

## Verification Boundaries

- **JVM unit tests + Gradle lint vs. real camera/OCR accuracy:** Split math, receipt parsing, and Compose compilation verify cleanly in headless Gradle CI, while real CameraX focus, lighting, and PNG export sharing via `FileProvider` need device or emulator checks.

## Practical Takeaways

- **Never use floating-point math for money:** Require integer-cent types and invariant tests (sum of diner shares == receipt total) from the first commit.
- **Capture real OCR text samples as test fixtures:** Agents excel at refining receipt parsers when given concrete noisy OCR transcripts.
- **Provide an in-app demo mode:** A built-in sample receipt lets anyone test Snap → Assign → Split without a physical camera.
