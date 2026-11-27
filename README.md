# EcoMind — Carbon Footprint Awareness

**An interactive project for estimating a personal carbon footprint and exploring everyday habits.**

EcoMind combines a transport, home-energy, diet and shopping calculator with visual comparisons, habit tracking and optional Gemini-generated suggestions. The repository contains a React/Express implementation and a separate Flask implementation.

## Engineering highlights

- Multi-step inputs and category-based footprint estimates.
- Visual feedback, score comparisons and local habit tracking.
- Server-side Gemini integration for optional personalised suggestions.
- Calculation tests in [`src/calculations.test.ts`](src/calculations.test.ts).

**Stack:** React · TypeScript · Vite · Express · Tailwind CSS · Gemini SDK
**Alternative backend/UI:** Python · Flask · HTML/CSS/JavaScript

## Run the React / Express version

```bash
git clone https://github.com/KeyToCoding/EcoMind-Carbon-Footprint-Awareness.git
cd EcoMind-Carbon-Footprint-Awareness
npm install
npm run dev
```

Open **http://localhost:3000**. To enable AI insights, create a local `.env` containing your own `GEMINI_API_KEY`. The model identifier is configured in `server.ts`; availability depends on your API account and may require an update.

```bash
npm test
npm run lint
npm run build
npm start
```

These commands run calculation tests, TypeScript checks, the build and the built server respectively.

## Run the Flask version

From the repository root, in a separate Python environment:

```bash
python -m pip install -r requirements.txt
python app.py
```

Open **http://localhost:8080**. Optional AI insights use `GEMINI_API_KEY`; set your own `FLASK_SECRET_KEY` for session configuration. The Flask implementation serves `templates/index.html` and assets in `static/`.

## Interpretation and limitations

Footprints are estimates based on factors in the source, not certified emissions measurements. The animated atmospheric CO₂ counter is a simulation, not a live monitoring feed. Comparison thresholds and suggested actions are educational project assumptions. Browser-local habit data is not a synced user account.

## Code guide

| File | Purpose |
| --- | --- |
| `src/App.tsx` | React interface |
| `server.ts` | Express endpoints and AI integration |
| `app.py` | Flask routes and calculation implementation |
| `src/calculations.test.ts` | Calculation checks |

## Author

[Kartikey Vishwakarma](https://github.com/KeyToCoding) · [LinkedIn](https://www.linkedin.com/in/kartikey28/)
