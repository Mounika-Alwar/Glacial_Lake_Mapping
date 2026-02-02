# 🏔️ Glacial Lake AI Agent: Autonomous Mapping & Reasoning

An AI-driven system for glacial lake mapping using Sentinel-2 imagery, DEM, and multi-year time series. This project leverages **Neuro-symbolic AI** to combine deep learning perception with physical and spectral reasoning for high-precision climate monitoring.

---

## 🚀 The Master Roadmap

### Phase 1: The "Expert" Foundation (Detection & Fine-tuning)
**Focus:** Building a high-accuracy "Teacher" model for lake identification.

- **Step 0: Data Collection & Baseline**
  - **Goal:** Establish a performance baseline and understand satellite imagery characteristics.
  - **Action:** Train a simple CNN (U-Net) on the **CPEC 10-m Sentinel-2** or **STR-GL-2021** (Sichuan-Tibet Railway) datasets.
  - **Refinement:** Implement **Mixed-Resolution Training**. Leverage 30m Landsat historical data (Prithvi’s native resolution) alongside 10m Sentinel-2 to capture long-term lake persistence.

- **Step 1: Fine-tuning Foundation Models**
  - **Tech:** Use **TerraTorch**, the official NASA/IBM framework for **Prithvi-EO-2.0**.
  - **Strategy:** Learn **Temporal Fine-tuning**. Feed the model sequences of 3–4 timestamps to distinguish permanent water bodies from transient artifacts like terrain shadows.

- **Step 2: Model Distillation**
  - **Goal:** Create a lightweight "Student" model for fast, CPU-based web deployment.
  - **Action:** Distill knowledge from **Prithvi-600M** (Teacher) into **Prithvi-tiny** (Student).

- **Step 3: VLMs & Visual Reasoning**
  - **Focus:** Study **GLACIA (Dec 2025)**, **CLIP**, and **EarthDial**.
  - **Refinement:** Focus on **Positional Reasoning**—teaching the model to identify lakes based on their proximity to glaciers or mountain ridges.

- **Step 4: Phase 1 Completion**
  - Finalize fine-tuned **Prithvi-EO-2.0**.
  - **Validation:** Verify that IoU performance significantly exceeds the baseline CNN.

---

### Phase 2: Boundary Precision (Geometric Refinement)
**Focus:** Converting coarse "blobs" into scientifically accurate polygons.

- **Step 5: Mastering SAM (Segment Anything Model)**
  - **Tech:** Use the **`samgeo`** library for geospatial-specific segmentation.
  - **Refinement:** Utilize **SAM-2** or **Mobile-SAM** to ensure the pipeline remains snappy and operational on standard hardware.

- **Step 6: Phase 2 Completion (The Refinement Loop)**
  - **The Bridge:** Master **Mask-to-Prompt** techniques. Convert Prithvi's coarse output into point grids or bounding boxes to "wake up" SAM for high-resolution boundary snapping.

---

### Phase 3 & 4: The "Agent" (Logic & Orchestration)
**Focus:** Adding the "Brain" and "Self-Criticism" using LangGraph.

- **Step 7: LangGraph & Agentic Automation**
  - **Refinement:** Build a **Directed Acyclic Graph (DAG)**. Include a **"Reviewer Node"** to analyze results. If data is suspicious (e.g., a lake detected on a 40° slope), the agent triggers a re-analysis.

- **Step 8: Phase 3 Completion (Reasoning Modules)**
  - **Logic:** Code these as independent Python tools for the Agent:
    - **SpectralAnalyzer:** Validates NDWI/MNDWI thresholds.
    - **TerrainFilter:** Performs DEM-based slope analysis (rejects if Slope > 20°).
    - **TemporalValidator:** Cross-references persistence across 2023–2026 imagery.

- **Step 9: Phase 4 Completion (LLM Orchestrator)**
  - **Action:** Build the final "Manager" using **Gemini 2.5 Pro**.
  - **Output:** Synthesize tool outputs into a human-readable report with automated **Self-Criticism**.

---

### Phase 5 & 6: Deployment & Global Impact
**Focus:** Making the tool accessible and reproducible for the scientific community.

- **Step 10: Phase 5 Completion (Streamlit Web-Map)**
  - **Design:** Use **`streamlit-leafmap`**.
  - **Automation:** Allow users to draw a Region of Interest (ROI) on a map, automatically triggering the full LangGraph pipeline via a natural language prompt.

- **Step 11: Phase 6 Completion (Hugging Face & Reproducibility)**
  - **Action:** Publish model weights and the app on **Hugging Face Spaces**.
  - **Documentation:** Include a "Run in Colab" button and a technical pre-print section to demonstrate academic depth.

---

## 📋 Summary Checklist

- [ ] **Phase 1:** Fine-tune **Prithvi-EO-2.0** via **TerraTorch**.
- [ ] **Phase 2:** Bridge Prithvi masks to **SAM-2** via **samgeo**.
- [ ] **Phase 3:** Wrap reasoning logic (Slope/NDWI) into **LangChain Tools**.
- [ ] **Phase 4:** Orchestrate **Self-Correction** with **LangGraph**.
- [ ] **Phase 5:** Deploy **CPU-optimized** (Distilled) model on **Hugging Face**.

---

## 🛠️ Tech Stack

- **Foundational Models:** Prithvi-EO-2.0, SAM-2, Gemini 2.5 Pro
- **Frameworks:** TerraTorch, LangGraph, PyTorch Lightning
- **Geospatial Tools:** `samgeo`, `leafmap`, Google Earth Engine (GEE)
- **Deployment:** Streamlit, Hugging Face Spaces

---

## 📖 Citation & References
*Mention the CPEC/STR-GL datasets and key papers like Prithvi-EO and GLACIA.*
