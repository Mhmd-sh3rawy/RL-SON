# Live NOC GUI Demo Guide

This guide walks through a 3-minute live demonstration of **RL-SON** using either the [GitHub Pages Live Demo](https://mahmoudalaa12.github.io/RL-SON/) or the local FastAPI server (`uvicorn gui.backend.app:app --host 127.0.0.1 --port 7860`).

## Step-by-Step Demo Flow

1. **Select an Unseen Test Layout**
   - In the top bar, select **Seed 201 (Test Unseen)** so the evaluation runs on a held-out urban layout.
   - Start at Step **1 Healthy** in the story bar to show normal baseline coverage.

2. **Inject a Cell Outage (Step 2 Outage)**
   - Click any sector lobe on the 5G Urban RF map (for example, `S0·C2`) to inject a cell failure.
   - Observe **QoS Outage %** jump immediately as users inside the failed sector lose service.

3. **Verify Fault Detection Under Noise (Step 3 Detect)**
   - Under **Detector v3 & RF Env**, switch the mask mode from `Oracle` to `Detector v3` with `1.5 dB` noise.
   - Point out the **True vs. RF Pred** matrix confirming exact control-mask isolation.

4. **Run Closed-Loop Self-Healing (Step 4 Self-Heal)**
   - Run **PPO v3** (instant 6-eval rollout) or **Hybrid PPO+SA** for deeper refinement.
   - Toggle **Side-by-Side Diff** to show rescued users (green stars) and scroll down to the **9-Cell Antenna Tilt & Transmit Power Deck** to inspect the exact tilt and power adjustments made by healthy neighbor cells while the failed cell remains locked.

5. **Compare Against Manual & Benchmarks**
   - Briefly show **Manual Sandbox** to illustrate the difficulty of tuning 9 cells manually.
   - Finish on the **Benchmarks** tab to review head-to-head results across frozen test layouts `201–203`.
