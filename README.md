# MonkeyTypeX – Minimalist Online Typing Speed Test & WPM Trainer

Official documentation, scoring methodology, and static preview repository for **[MonkeyTypeX](https://monkeytypex.com/)** — a zero-latency, distraction-free online typing speed test engineered in pure Vanilla JavaScript.

🔗 **Live Typing Test:** [https://monkeytypex.com/](https://monkeytypex.com/)  
📄 **GitHub Pages Docs & Preview:** [`https://<your-username>.github.io/<your-repo-name>/`](https://monkeytypex007.github.io/MonkeyTypeX.com/)

---

## Overview
**MonkeyTypeX** is built for typists, programmers, and writers who want accurate WPM telemetry without bloated frameworks, ad clutter, or mandatory accounts. Every keystroke is processed locally in the browser, keeping latency imperceptible and user privacy intact.

## Key Features
- **Zero-Framework Speed:** Pure Vanilla JavaScript for sub-millisecond keystroke registration and smooth caret movement.
- **Web Audio Switch Acoustics:** Built-in Web Audio API synthesizer that emulates mechanical switch feedback without external audio lag.
- **Curated Themes:** Includes Serika Dark, Cyber Neon, Dracula, Carbon, Nord, and Frost Light.
- **100% Client-Side Privacy:** All WPM, accuracy, and consistency calculations happen locally in your browser with zero sign-ups required.

## Practice Modes
| Mode | Options | Best For |
| :--- | :--- | :--- |
| **Time Mode** | `15s`, `30s`, `60s` | Sprints, standard benchmarks, and endurance testing |
| **Words Mode** | Fixed word counts | Controlled accuracy drills without clock pressure |
| **Quote Mode** | Real-world passages | Natural punctuation, capitalization, and prose flow |
| **Modifiers** | `@ punctuation`, `# numbers` | Realistic developer and technical writing practice |

## WPM & Consistency Calculation Standard
MonkeyTypeX follows the international **5-character word** standard so short and long words are weighted fairly:

```text
Net WPM = ((Total Correct Keystrokes / 5) - Uncorrected Errors) / (Elapsed Seconds / 60)
