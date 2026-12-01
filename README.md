# Fluidized Beds — Interactive Web App

An educational web app about gas–solid fluidized beds, built for a junior-level
fluid mechanics course (Chemical Engineering, University of Cincinnati). It
explains the Ergun equation, the minimum fluidization velocity, flow regimes,
the Geldart classification, bed expansion, and fluid catalytic cracking — with
live interactive diagrams.

## What is in this folder

| File / folder | What it is |
|---|---|
| `index.html` | The whole site: 7 tabs (Overview, Fixed Bed & Ergun, Fluidization & u_mf, Regimes & Geldart, FCC Application, Video & Transcript, About This AI Project). The Expansion & Entrainment tab was folded into Regimes & Geldart in version 2. |
| `styles.css` | Dark, clean/academic styling in University of Cincinnati colours (red `#E00122` on near-black). |
| `app.js` | All UI logic and interactive widgets (graphs, sliders, animations, calculators). |
| `assembly/physics.ts` | The physics engine, written in AssemblyScript. |
| `build/release.wasm` | The compiled WebAssembly module. Every number on the site (Ergun pressure drop, u_mf, terminal velocity, Geldart group, bed expansion) is computed by this module in the browser. |
| `build/release.wat` | Human-readable text form of the compiled module (for inspection). |
| `test-wasm.mjs` | Node test that checks the compiled WASM against known check values. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |

## Physics check values

For sand (dp = 500 μm, ρs = 2600 kg/m³) in air at 20 °C (ρ = 1.2 kg/m³,
μ = 1.81×10⁻⁵ Pa·s), ε = 0.4, H = 0.5 m, the module gives:

- Ergun ΔP/L at u = 0.1 m/s: **6503 Pa/m** (expected ≈ 6469)
- Bed-weight ΔP_mf: **7648 Pa**
- u_mf (Ergun quadratic): **0.219 m/s** (expected ≈ 0.22)
- u_mf (Wen–Yu): **0.195 m/s** (expected ≈ 0.20)
- Terminal velocity: **3.79 m/s** (expected ≈ 3.9)

Run the check yourself with `node test-wasm.mjs`.

## Rebuilding the WebAssembly module

Requirements: Node.js (v18 or newer) and npm. The `assemblyscript` package is
already installed in `node_modules/`.

```bash
cd site
npm install            # only needed once / after cloning
npx asc assembly/physics.ts --target release \
  --outFile build/release.wasm --textFile build/release.wat --optimize
node test-wasm.mjs     # verify the physics
```

## Running it locally

```bash
cd site
python3 -m http.server 8000
```

Then open http://localhost:8000 in a browser. (Opening `index.html` directly
from the file system will not load the `.wasm` file — it must be served over
HTTP. The site falls back to an identical plain-JS physics implementation if
the WASM module cannot be loaded, but the WebAssembly module is the real
implementation.)

## Publishing to GitHub Pages

The repository is **Brock-ChemE**.

1. Copy the contents of this folder (`index.html`, `styles.css`, `app.js`,
   `assembly/`, `build/`, `README.md`, `.nojekyll`, `test-wasm.mjs`) into the
   **root of the `main` branch** of the `Brock-ChemE` repository.
2. On GitHub, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, select **Deploy from a branch**.
4. Under **Branch**, select **`main`** and **`/ (root)`**, then save.
5. After a minute or two, the site is live at:

   **https://&lt;your-GitHub-username&gt;.github.io/Brock-ChemE/**

   (replace `&lt;your-GitHub-username&gt;` with the GitHub username that owns
   the `Brock-ChemE` repository.)

## Placeholders still to fill in

- **Video & Transcript tab**: done in version 2 — the final presentation video
  is embedded and the verbatim YouTube auto-generated transcript is included.
- **About tab**: done in version 2 — the prompts/iteration log, the "What I
  learned" text (the group's own words from the final presentation), the
  second-AI-model comparison table, and the glossary are all written.
- **Per-member contributions**: still to be supplied by the group (names,
  roles, and what each member contributed) — see the About tab.
