### SYMBIO
Okay so most modern farm-planning tools just optimize one single crop and tell u to dump a ton of synthetic fertilizer on it. That sucks for the soil, and honestly, it sucks for the farmer's wallet too. A farm is an ecosystem, not a factory line—so I started building SYMBIO to find profitable crop partnerships instead of boring monocultures.

**⚠️ Heads up: This repo is NOT complete yet.** 
Right now, this is an early working prototype (built around Hackspire '26). The core simulation loop and UI work, but a lot of the heavy agronomic data is still constrained/hardcoded while I build out the rest of the pipeline. Expect rough edges.

---

### What is this?

Basically an AI ecosystem simulator and decision engine for farming. Instead of asking *"what crop should I grow?"*, u ask it *"what ecosystem should I grow?"*

Instead of just saying "grow maize," SYMBIO tests biological partnerships—like **Maize + Cowpea**—against conventional monocropping. The catch? It doesn't optimize for raw yield. It optimizes for **NET FARM PROFIT**. Because making ₹100,000 in extra yield is completely pointless if u had to spend ₹120,000 on extra chemicals and water to get it.

It also has a **Counterfactual "What-If" Simulator** so u can stress-test a farm setup against bad luck (like *"what if rainfall drops 30%?"* or *"what if fertilizer prices spike 20%?"*) and watch the optimal crop configuration recalculate on the fly.

---

### What actually works right now (Current State)

* **The Economic Engine:** Calculates `(Host Revenue + Partner Revenue) - (Seed + Fertilizer + Irrigation + Labor + Losses)` to rank which setup actually makes money.
* **The "What-If" Dashboard:** Interactive sliders to tweak water, fertilizer costs, and market prices in real time.
* **Constrained Crop Matrix:** Currently locked to a small set of heavily researched, validated intercropping pairs (like cereal + legume) so the simulation stays grounded in real agronomy.

### What is NOT done yet (WIP)

* **Hyper-local APIs:** Plugging in live regional soil databases and historical weather feeds instead of manual/sample inputs.
* **Expanded Crop Library:** Scaling past the initial 3–5 test pairs without breaking the resource-competition math.
* **Phase 2 & 3:** Eventually want to model Crop ↔ Beneficial Microorganisms, but keeping it strictly Crop ↔ Crop for now so it actually stays buildable.

---

### Software stuff

Split into a fast Python backend for the math and a reactive frontend so the simulation sliders don't lag out.

**Backend:**
* **Python + FastAPI:** Handles the simulation endpoints and keeps response times snappy.
* **NumPy / SciPy / PyTorch:** For the multi-objective optimization and interaction modeling.

**Frontend:**
* **React.js:** Main dashboard and monoculture-vs-ecosystem comparison views.
* **Zustand:** State management (crucial for making the "What-If" sliders update instantaneously without re-rendering the whole page).

---

### IMPORTANT NOTE ABOUT THE MATH

Do NOT expect a standard LLM to calculate crop yields and profit margins on its own—it will straight up hallucinate the numbers. All the actual resource competition (water, nitrogen fixation, canopy shading) and profit math runs through deterministic optimization logic in the Python backend.

---

### How to run it locally

1) Clone the repo and jump into the folder.

2) Spin up the backend:
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
