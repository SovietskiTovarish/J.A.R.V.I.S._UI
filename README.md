# J.A.R.V.I.S Interface

A self-contained, single-file HTML UI mockup styled after Tony Stark's HUD — dark background, cyan glow, rotating rings, pulsing arc-reactor core, and animated readouts. No backend, no dependencies beyond Google Fonts — just open it in a browser.

## File

- `jarvis_ui.html` — the full interface (HTML + CSS + JS in one file)

## How to run it

1. Download `jarvis_ui.html`.
2. Double-click it, or open it in any modern browser (Chrome, Firefox, Edge, Safari).
3. That's it — no server, no build step, no installs required.

## What's in it

- **Top bar** — brand header, system status readouts, and a live clock.
- **Left panel** — animated system diagnostics (core temp, power output, neural load, network) with progress bars, a live waveform canvas, and a scrolling activity log that adds new entries every few seconds.
- **Center core** — the arc-reactor centerpiece: concentric rotating rings, a radar-style conic sweep, a pulsing glow core, and a voice-command input bar underneath.
- **Right panel** — vitals tiles (heart rate, O2, temp, status) and a list of "active modules" (repulsors, flight stabilizers, targeting, comms, HUD rendering) with status dots.
- **Bottom bar** — coordinates readout and a scrolling marquee ticker of system status messages.

## Notes

- Everything is **simulated** — the diagnostics, vitals, waveform, and log entries are generated with random/animated values, not connected to any real data source or hardware.
- Built purely as a **visual UI mockup** — a starting point if you want to wire real data into any of the panels (e.g. replace the vitals with a real health API, or the diagnostics with actual system stats).
- Responsive down to smaller screens, though it's designed to shine on a wide desktop display.

## Customizing

All styling lives in CSS custom properties at the top of the `<style>` block (`--cyan`, `--amber`, `--red`, `--text`, etc.) — change those to reskin the whole interface without touching layout code.
