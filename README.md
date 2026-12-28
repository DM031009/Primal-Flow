# PrimalFlow

> A calm, privacy-first tracker for semen retention practice, built around discipline and self-observation.

One HTML file. No account, no backend, no build step.  
All data stays in your browser’s `localStorage`.

## Philosophy

**Privacy first.** Your data never leaves the browser. No tracking, no accounts, no servers.

**Observe, then act.** PrimalFlow helps you notice patterns and gives you concrete, low-friction actions instead of relying on willpower alone.

**Calm by design.** Earth tones, few elements, soft feedback, and no aggressive gamification.

**Resilience over perfection.** Streak breaks are treated as data, not failure.

## Features

| Feature | What it does |
|---|---|
| **Day streak** | Calendar-day streak with soft protection and a resilience message when it breaks |
| **Adaptive SOS** | Protocols (squats, box breathing, or reflection) that become more salient during high-temptation states |
| **Implementation Intentions** | After an SOS protocol, you define a specific action for the next 30 minutes; the last intention is gently reminded later |
| **Micro-habits (2 min)** | After finishing a task, choose a 2-minute next step and explicitly close it |
| **Temptation level** | 1–5 rating; two consecutive high ratings trigger a calm visual warning and adaptive SOS |
| **Energy & trigger log** | Daily energy (1–10) and one-tap trigger recording |
| **7-day vulnerability report** | Correlates triggers with low-energy days |
| **Predictive prevention notice** | Calm notice when a trigger is associated with lower energy over recent days |
| **Smart Daily Surprise** | Context-aware Stoic quotes or care gestures (empowerment vs resilience based on recent state) |
| **Advanced chart** | Energy, streak, and high-temptation peaks overlaid |
| **Backup & restore** | Full JSON export and import (with versioning and migration) |
| **Pattern snapshot** | Printable summary of streak, report, recent triggers and reasons |

## Getting started

1. Download `index.html`.
2. Open it in a modern browser (Chrome, Firefox, Safari, Edge).

An internet connection is needed the first time to load Tailwind CSS, Chart.js and Google Fonts. After that the core app works offline if the assets are cached.

### Publish with GitHub Pages

1. Upload `index.html` and `README.md` to a repository.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Data and privacy

- All data is stored locally in `localStorage` under a versioned key (`primalflow-v3`).
- A full JSON backup can be exported and re-imported on another browser or device.
- Clearing browser data erases your history unless you have a backup.
- Third-party CDNs (and GitHub Pages if used) can see that your device requested the files.
- Anyone who can use your browser profile can read your entries.

## Disclaimer

PrimalFlow is a personal habit and self-observation tool, not a medical device. Evidence for physical benefits of semen retention is limited. The reports show correlations and coincidences, not proven causes. If urges or compulsive behaviour cause distress, or you have pain or other symptoms, talk to a health professional.

## License

MIT. See the `LICENSE` file.
