# MathWake — Cognitive Smart Alarm Clock

**MathWake** is a web-based cognitive alarm clock engineered to prevent morning oversleeping by requiring the user to solve **3 dynamically generated arithmetic problems** before the alarm can be silenced.

## How It Works
1. **Alarm Scheduling:** Dark-mode interface with real-time system clock synchronization and customizable wake-up time.
2. **Continuous Audio Alert:** At the scheduled time, an urgent visual and audio alarm (`Web Audio API`) triggers and continues ringing throughout the verification process.
3. **Cognitive Verification (3-Step Challenge):** Generates random multi-step arithmetic expressions (`a × b ± c`). Incorrect answers trigger visual shake feedback without skipping the problem—all 3 equations must be solved accurately (`0/3` to `3/3`) to turn off the alarm.

## Tech Stack
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Audio:** Web Audio API
- **Hosting:** GitHub Pages

## Author
**Khamzat** — Information Systems & Resources Student (09.01.03), Aspiring Software Engineer.
