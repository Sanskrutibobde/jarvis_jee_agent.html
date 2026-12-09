# J.E.E.V.I.S. — JEE Exam Enhanced Voice Intelligence System

An Iron Man HUD-inspired AI study assistant, voice explainer, mock-test engine, and stress-buster web app built for **Class 11 & 12 PCM** students preparing for **MP Board, NCERT, JEE Main, and JEE Advanced (2026)**.

## Features

- **HD Studio Voice Explanations**: Embedded Indian Male Voice (`hi-IN`) audio clips enhanced with a Web Audio API DSP chain (warm bass EQ, vocal clarity boost, and studio compressor) for clear playback across mobile and desktop browsers.
- **Voice & Text Query (`Bol Ke Pucho`)**: Supports Hinglish, English, and Devanagari Hindi queries with mic and audio permission controls.
- **Complete Class 11 & 12 PCM Syllabus**: Covers 70+ chapters and key subtopics across Physics, Chemistry, and Mathematics with strict 1-to-1 topic matching.
- **Interactive 3-Pin Concept Diagrams**: Clickable SVG concept diagrams and futuristic lab visuals for Physics, Chemistry, and Maths.
- **JEE Main Mock Test Engine**: 24-question mock test with `+4 / -1` marking scheme, 15-minute countdown timer, question palette, and detailed score report.
- **Stress Buster & Revision Toolkit**: Tension-O-Meter, 4-7-8 Arc Breathing guide, Pomodoro Focus Lock, and a 10-step MP Board + NCERT + JEE 2026 preparation checklist.

## How to Run / Deploy on GitHub Pages

1. Rename `jarvis_jee_agent.html` to `index.html`.
2. Upload `index.html` and `README.md` to your GitHub repository (`jeevis`).
3. Go to **Settings → Pages**, select **Deploy from a branch** (`main` / `/ (root)`), and click **Save**.
4. Open the generated HTTPS GitHub Pages URL to use voice recognition and HD audio smoothly on mobile and desktop.

## Tech Stack

- Single-file self-contained **HTML5 / CSS3 / Vanilla JavaScript**
- **Web Audio API** (`AudioContext`, `BiquadFilterNode`, `DynamicsCompressorNode`, `GainNode`)
- **Web Speech API** (`SpeechRecognition` / `webkitSpeechRecognition`)
- Inline **SVG** interactive concept diagrams & embedded media assets
