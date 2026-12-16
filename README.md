# J.A.R.V.I.S AI Demo

A lightweight, single-file browser demo of a J.A.R.V.I.S-inspired voice assistant interface featuring a real-time 3D WebGL holographic core, audio-reactive particle rings, browser voice recognition, speech synthesis, and a scripted demo mode.

## Features

- **3D WebGL Holographic Core**: Built with Three.js (`r128`), rendering a rotating wireframe icosahedron core, glowing inner sphere, and three counter-rotating particle rings.
- **Audio-Reactive Visuals**: Uses the Web Audio API (`AnalyserNode`) to pulse and scale the 3D core and particle rings dynamically while listening to microphone input or speaking.
- **Voice & Text Interaction**: Supports spoken commands via the Web Speech API (`SpeechRecognition` / `webkitSpeechRecognition`) and spoken replies via `speechSynthesis`, plus a text command input fallback.
- **Scripted Demo Mode**: Includes a one-click **Demo** button that runs an automated voice-and-visual showcase suitable for screen recording or quick previews.
- **Zero Build Step**: Runs directly as a standalone HTML/CSS/JavaScript file with responsive dark HUD styling.

## Built-In Demo Commands

| Prompt | Response Behavior |
| :--- | :--- |
| `"hello"`, `"hi"`, `"hey"` | Greets the user and confirms JARVIS is online |
| `"what time is it"` | Speaks the current local time |
| `"what is the date"` / `"day"` | Speaks the current weekday and full date |
| `"what is your name"` | Introduces J.A.R.V.I.S |
| `"tell me a joke"` | Tells a programming joke |
| Any other phrase | Echoes the input as a placeholder hook for connecting a backend LLM API |

## Project Structure

```text
jarvis-demo/
├── JARVIS AI Demo.html   # Complete self-contained 3D HUD, audio & voice assistant demo
└── LICENSE               # MIT License
```

## Running Locally

1. Clone the repository:
   ```bash
   git clone [https://github.com/krishnaharshith867/jarvis-demo.git](https://github.com/krishnaharshith867/jarvis-demo.git)
   cd jarvis-demo
   ```
2. Open `JARVIS AI Demo.html` in a Chromium-based browser (Chrome or Edge recommended for Web Speech API support), or serve it locally:
   ```bash
   python -m http.server 8080
   ```
   Then visit `http://localhost:8080/JARVIS%20AI%20Demo.html`.

> **Tip**: Microphone access (`getUserMedia` / `SpeechRecognition`) requires `localhost` or `HTTPS`.

## Hosting / Deployment (GitHub Pages or Railway)

- **GitHub Pages**: Rename or copy `JARVIS AI Demo.html` to `index.html` and enable GitHub Pages on the `main` branch for instant HTTPS hosting.
- **Railway**: If serving alongside a backend or as a static site on Railway (Live URL: `[Add your Railway URL here if active]`), serve the file over HTTPS using a lightweight static server (e.g., `npx serve . -l $PORT`) and connect the `respond(text)` function in `JARVIS AI Demo.html` to your deployed backend API endpoint.

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Manchala Krishna Harshith** — B.Tech. Artificial Intelligence & Data Analytics, IIT Madras  
[GitHub](https://github.com/krishnaharshith867) · [LinkedIn](https://linkedin.com/in/krishna-harshith-manchala)
