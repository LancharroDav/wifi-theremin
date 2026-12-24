# Wi-Fi Theremin

- Read [PRD.md](PRD.md) for the project goals and hardware constraints. Finding out what the MacBook can sense is the primary goal. A repeatable negative result is useful even if the instrument never works.
- Treat [PHASE-0.md](PHASE-0.md) as prior work. Its proposed APIs and experiments are starting points. Explore other approaches within the project constraints.
- Use stable Rust for the local sensing API and tools. Isolate `unsafe` calls to macOS APIs and document the safety assumptions at each boundary.
- Keep radio measurements separate from inferred hand positions and audio output. Preserve missing samples and timing gaps so recordings can be replayed faithfully.
- Name each signal accurately. Received signal strength (RSSI) is not channel state information (CSI), and polling frequency alone cannot establish how often the radio updates.
- When reporting results, distinguish physical N1 measurements from simulations, replays and virtual Mac checks. State what remains untested.
- Keep raw diagnostics, packet captures and network identifiers out of version control. Update [README.md](README.md) when the available commands or verified capabilities change.
