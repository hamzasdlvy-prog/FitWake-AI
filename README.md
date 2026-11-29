# FitWake AI — Smart Computer Vision Alarm Clock

**FitWake AI** is a web-based smart alarm application that cannot be turned off until the user completes **10 push-ups** in front of the device camera. 

## Why I Built This
As a student-athlete balancing college studies, work, and competitive boxing/grappling, waking up consistently on time is critical. Traditional alarms are too easy to snooze. I built FitWake AI to combine morning physical discipline with real-time computer vision.

## How It Works
1. **Pose Estimation:** Uses Google's **MediaPipe Pose** library directly in the browser to detect 33 body landmarks in real time.
2. **Joint Angle Calculation:** Tracks the coordinates of the shoulder (`landmark 11`), elbow (`landmark 13`), and wrist (`landmark 15`), calculating the elbow flexion angle via `Math.atan2`.
3. **Repetition Logic:** Registers a valid push-up cycle when the arm extends (`> 160°`) and bends below parallel (`< 90°`).
4. **Audio Alert:** Generates a continuous alarm signal via the **Web Audio API**, which stops only after 10 verified repetitions are completed.

## Tech Stack
* **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **Computer Vision:** MediaPipe Pose
* **Audio:** Web Audio API
* **Hosting:** GitHub Pages

## Author
**Khamzat** — Information Systems & Resources Student (09.01.03), Aspiring Software Engineer.
