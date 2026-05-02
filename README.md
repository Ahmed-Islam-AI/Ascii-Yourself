<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />

# CyberAscii Vision

**Real-time webcam-to-ASCII-art converter with AI-powered scene analysis.**

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-2.0-4285F4?logo=google&logoColor=white)

</div>

---

## What It Does

CyberAscii Vision transforms your webcam feed into live ASCII art rendered on an HTML5 Canvas. You can tune character density, font size, brightness, contrast, and color palette in real time. Pressing the **Scan & Analyze** button captures the current frame and sends it to the Google Gemini API, which returns a cyberpunk-flavored threat assessment, scene description, and keyword tags displayed in a modal overlay.

The app also features synthesized sound effects (Web Audio API) — a startup sweep, ambient hum, scan burst, and analysis chime — with no audio files required.

---

## Prerequisites

- **Node.js** (v18 or later recommended)
- A **Google Gemini API key** — get one at [Google AI Studio](https://aistudio.google.com/app/apikey)

---

## Getting Started

```bash
# 1. Clone the repository
git clone https://github.com/Ahmed-Islam-AI/Ascii-Yourself.git
cd Ascii-Yourself

# 2. Install dependencies
npm install

# 3. Create the environment file
echo "GEMINI_API_KEY=your_key_here" > .env.local

# 4. Start the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. When prompted, allow camera access.

---

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start dev server at `http://localhost:3000` |
| `npm run build` | Build optimized production bundle to `dist/` |
| `npm run preview` | Serve the production build locally |

---

## Controls

| Control | Range | Description |
|---|---|---|
| **FONT SIZE** | 6 – 24 px | Smaller = more detail, more characters |
| **GAIN** | 0.5 – 2.0× | Brightness multiplier applied per pixel |
| **CONTRAST** | 0.5 – 3.0× | Contrast stretch applied before ASCII mapping |
| **MODE** | matrix / bw / retro / color | Color theme for the ASCII output |
| **CHARSET** | simple / complex / binary / blocks | ASCII character density map |

### Buttons

- **Camera icon** — saves the current ASCII frame as a PNG download
- **Eye icon (center)** — captures the frame and sends it to Gemini for AI analysis

---

## Character Sets

| Name | Characters | Best for |
|---|---|---|
| `simple` | ` .:-=+*#%@` | Clean, readable output |
| `complex` | ` .^!*<&%$#@` | High-detail gradients |
| `binary` | ` 01` | Minimal / glitch aesthetic |
| `blocks` | ` ░▒▓█` | Bold block art |

---

## Color Modes

| Mode | Color | Description |
|---|---|---|
| `matrix` | `#00ff41` | Classic Matrix green |
| `bw` | `#ffffff` | White on black |
| `retro` | `#ffb000` | Amber terminal |
| `color` | Per-pixel RGB | Full color sampled from the video feed |

---

## AI Analysis

When you press **Scan & Analyze**, the visible ASCII canvas is captured as a PNG and sent to `gemini-2.0-flash`. The model returns structured JSON:

```json
{
  "description": "ENTITY DETECTED. HUMANOID FORM. STANDING AT TERMINAL.",
  "threatLevel": "LOW",
  "tags": ["HUMAN", "INDOOR", "TERMINAL", "STATIONARY"]
}
```

Threat level `HIGH` or `CRITICAL` renders in red; all others render in green.

---

## Project Structure

```
├── components/
│   ├── AsciiCanvas.tsx     # Camera feed, rendering loop, capture buttons
│   ├── ControlPanel.tsx    # Bottom settings bar
│   └── AnalysisModal.tsx   # AI results overlay
├── services/
│   └── geminiService.ts    # Gemini API integration
├── utils/
│   ├── asciiConverter.ts   # Brightness → ASCII character mapping
│   └── soundEffects.ts     # Web Audio API synthesized sounds
├── types.ts                # AsciiOptions, AnalysisResult, DENSITY_MAPS
├── App.tsx                 # Root state management
└── index.tsx               # React DOM entry point
```

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Commit your changes: `git commit -m "feat: describe your change"`
4. Push and open a Pull Request

---

## License

This project is open source. Check the repository for license details.
