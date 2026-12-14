# Wave Plan — CROSS-EMBODIMENT-ROBOT-POLICY

Part of the **Multimodal Foundations Program** (founder's order, Dec 15, 2026):
build the buildable foundation repositories into working editions, in waves,
honestly labelled at their true scale. Wave 1 (LOCALMIND / PRIVATE-DOCUMENT-QA,
MINICPM-OCR, RAG-ANYTHING) was built first. This repository is **Wave 3 — the
honest ceiling**.

## Wave 3 target — simulation study only

This foundation keeps the concepts of LingBot-VLA 2.0 and NVIDIA Isaac
GR00T N1.7 (credited in the README) — cross-embodiment robot policies are
datacenter works and were ruled **not buildable to parity** by the founder on
Dec 14, 2026. What can honestly be completed here is a **study edition**:

1. **Method study**: a written study of the cross-embodiment idea — one policy,
   many bodies — in plain words: what the upstream systems do, what they
   need, and why they cannot be reproduced in this workshop.
2. **Simulation design**: a small simulated-arm experiment design — a simple
   2-link arm in a pure-Python simulator, one tiny policy (e.g. a hand-tuned
   or tabular controller) asked to reach targets, and the same controller
   re-parameterised for a second "body" (different link lengths) to show the
   cross-embodiment question in miniature.
3. **Small sim, actually run**: if the pure-Python simulator runs in the CPU
   workshop (it should — it needs nothing heavy), record the true results:
   targets reached, steps taken, both bodies. If it does not run, the study
   stands alone and says so.

## Evidence required before any status change

- Either the sim's real output files + numbers, or a plain statement that the
  study edition is documents only.
- README status changes only to what exists, labelled
  **"Simulation study — no real-robot capability"**.

## Honest ceilings — permanent

- **Never** any claim of controlling a real robot, of training a VLA model,
  or of parity with the upstream systems.
- The study teaches the concept; it does not build the giant.

*Plan written Dec 15, 2026. Status remains: foundation — study not yet run.*
