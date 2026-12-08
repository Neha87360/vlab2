# Breakdown Testing of Transformer Oil Using a Sphere Gap

An interactive **Virtual Labs**–style High Voltage Engineering web experiment (`Electrical Engineering > High Voltage Engineering > Experiments`) built as a single self-contained `index.html` using **A-Frame (v1.7.1)** for both Desktop (mouse + keyboard) and Meta Quest (WebXR) browsers.

## Features
- **Virtual Labs Layout:** Responsive header, orange accent bar (`#F26A0F`), breadcrumb trail, left navigation sidebar (`Aim`, `Theory`, `Pretest`, `Procedure`, `Simulation`, `Posttest`, `References`, `Feedback`), and clean tab switching without page reload.
- **Theory & Circuit Diagram:** Covers liquid dielectric breakdown mechanisms, IEC 60156 / IS 335 test rules (`2 kV/s` ramp rate, `6` breakdowns, `2-minute` rest interval), $E = V / d$ formula, and an inline SVG test circuit diagram.
- **Pretest & Posttest:** 10 MCQs each with instant scoring, answer explanations, and pass/fail evaluation.
- **3D & WebXR Simulation:**
  - Low-poly high-voltage lab bench with Control Console (Power ON/OFF, Variac knob, Auto-Ramp `2 kV/s`, Gap adjuster `1.0–5.0 mm`, Reset), Step-up HV Transformer, Protective Resistor, Transparent Oil Test Cell with movable Sphere Electrodes, Digital kV Meter, and Breakdown Indicator Lamp.
  - Four oil samples: **Fresh**, **Moist**, **Contaminated**, and **Filtered / Dried** oil with realistic statistical scatter.
  - Breakdown spark animation + synthesized Web Audio hum/crack, accelerated 2-minute rest timer, 6-trial Results Table (BDV, $E$ in kV/mm, Mean, Std. Dev., Pass/Fail check), SVG charts, CSV export, hover tooltips on all components, and a first-load guided tour.
  - **Meta Quest WebXR:** Left and right `laser-controls`, trigger interaction, **Enter VR** button with graceful non-VR fallback, and a floating VR info panel.

## Files
- `index.html` — Complete self-contained application (only external dependency: A-Frame `1.7.1` CDN).
- `README.md` — Documentation and GitHub Pages deployment instructions.

## Deploying to GitHub Pages
1. Create a new GitHub repository (e.g., `hv-oil-bdv-vlab`).
2. Upload or push `index.html` and `README.md` to the `main` branch root:
   ```bash
   git init
   git add index.html README.md
   git commit -m "Add Virtual Labs transformer oil breakdown experiment"
   git branch -M main
   git remote add origin https://github.com/<your-username>/hv-oil-bdv-vlab.git
   git push -u origin main
   ```
3. In your GitHub repository, open **Settings &rarr; Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
5. Once published, open the generated `https://<your-username>.github.io/hv-oil-bdv-vlab/` URL on desktop or inside the **Meta Quest Browser** (HTTPS is enabled automatically by GitHub Pages, which WebXR requires).
