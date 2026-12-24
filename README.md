# Wi-Fi Theremin

Can a MacBook’s built-in Wi-Fi tell how high your hand is above the keyboard, even when you hold it still?

This personal Rust project explores that question on a 2026 M5 Pro MacBook Pro with an Apple N1 radio, macOS 27.3.1 and an ordinary home router. The setup uses no camera, microphone or extra receiver and requires no router changes.

## The instrument

Lower a flat palm toward the keyboard and a **432 Hz sine wave** should grow louder. At 20 cm or farther, the instrument should be silent. At 5 cm or closer, it should reach the volume limit you set. The pitch stays fixed.

The hard part is sustaining a note. A signal that responds only to movement could detect your hand approaching, then fade when you stop. Discovering where that distinction matters is useful even if continuous volume control proves impractical.

## Where things stand

**The repository contains research and requirements only.** There’s no application to build or run yet.

A temporary Rust probe reached Apple’s CoreWLAN framework on a virtual Mac without a Wi-Fi interface. CoreWLAN exposes aggregate signal strength, noise and transmit rate. We haven’t verified a way to read channel state information (CSI), which describes how individual Wi-Fi frequencies arrive at the receiver. Hand sensing on the physical N1 remains untested.

The first planned deliverable is a local Rust API and terminal tool that can show which measurements are available, record labeled sessions and replay them for analysis. The choice of sensing method remains open.

## Project documents

- [Product requirements](PRD.md) describe the sensing goals and what would make the instrument playable.
- [Phase 0 findings](PHASE-0.md) cover the N1, macOS interfaces, Rust bindings and proposed hardware tests.
- [Agent guidance](AGENTS.md) explains how to work in this repository.

[MIT License](LICENSE)
