# FitWake AI — Computer Vision Smart Alarm

**FitWake AI** is a mobile-first web alarm clock engineered to eliminate morning oversleeping by requiring physical exercise verified in real time via human pose estimation.

## Key Features & User Flow
1. **iOS-Inspired Alarm Setup:** Dark-mode interface with real-time clock synchronization and custom wake-up scheduling.
2. **Urgent Wake-Up Alert:** At the scheduled time, an audio and visual alarm triggers (`Web Audio API`) with a single dismiss button.
3. **Full-Screen Camera Verification:** Tapping *"Dismiss"* launches a mirrored, full-screen front-camera view powered by **MediaPipe Pose**. The alarm continues ringing while a live top HUD tracks a countdown from `10` down to `0` (`0/10` to `10/10`).
4. **Biomechanical Rep Detection:** Tracks 2D coordinates of the shoulder (`11`), elbow (`13`), and wrist (`15`), calculating joint flexion angles via `Math.atan2` (`> 160°` extension to `< 90°` flexion) to verify each push-up before silencing the alarm.

## Tech Stack
- **Frontend:** HTML5, CSS3 (Glassmorphism HUD), Vanilla JavaScript (ES6+)
- **Computer Vision:** Google MediaPipe Pose
- **Media & Audio:** WebRTC (`getUserMedia`), Web Audio API
- **Hosting:** GitHub Pages

## Live Demo
[Launch FitWake AI](https://github.io)

## Author
**Khamzat** — Information Systems & Resources Student (09.01.03), Aspiring Software Engineer.
