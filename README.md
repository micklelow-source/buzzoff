# BuzzOff 🦟🚫

A browser-based anti-mosquito tone generator. It plays and sweeps through
frequencies often associated with deterring mosquitoes, with presets, a
cycle mode, a frequency sweep, and an auto-shutoff timer. Runs entirely on
your device using the Web Audio API — no data leaves the browser.

## Features

- **Power button** — start/stop a continuous tone (Spacebar also toggles).
- **Preset frequencies** — including 1000 Hz, a 600 Hz wing-beat range, and high/ultrasonic tones up to 22 kHz.
- **Cycle mode** — auto-rotate through presets every 3 seconds.
- **Sweep mode** — smoothly glide the pitch up and down (slow / medium / fast) across an adjustable range.
- **Auto-shutoff timer** — 5 min to 8 hr with a live countdown, ideal for overnight.
- **Keep screen awake** — optional Screen Wake Lock keeps the phone from sleeping while the tone plays (iOS 16.4+).
- **Volume control** — starts low on purpose.
- **Installable PWA** — "Add to Home Screen" for a full-screen, offline-capable app.

## Use it

Open the hosted page, or run `index.html` locally in any modern browser.

### On iPhone
1. Open the page in **Safari**.
2. Tap **Share → Add to Home Screen**.
3. Turn the side **silent switch** off and raise the volume, or you'll hear nothing.

> With **Keep screen awake** on (iOS 16.4+), the screen stays lit while the tone
> plays so it keeps running. If you manually lock the phone or the screen turns
> off, iOS suspends web audio — the tone resumes when you reopen the app.

## Disclaimer

Effectiveness is not scientifically guaranteed; treat it as an experiment.
High-frequency tones (15 kHz+) can be loud to children and pets — start quiet.

## License

MIT
