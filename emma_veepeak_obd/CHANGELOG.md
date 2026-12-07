# Changelog

## 0.1.5 — 2026-12-07

- Add an optional, disabled-by-default manufacturer-specific transmission temperature candidate (`221C44`).
- Label the result unverified; document its 9-speed source and unknown 8-speed compatibility.
- Require 11-bit CAN, validate response address/DID/frame, preserve last values and raw recording, and restore normal headers after complete probes.
- Explain general standard-OBD vehicle coverage and 11-/29-bit addressing.
- Version 0.1.4 was a separate local test build, not a public compatibility confirmation.
- Twelve local simulation tests pass. No new vehicle measurement or ARM64 image build was performed locally for this change; the existing CI workflow performs the ARM64 build on main.
