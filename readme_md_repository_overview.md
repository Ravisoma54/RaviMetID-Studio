# RaviMetID Studio: Free LC-MS/MS Metabolite Identification Tool

> **100% Free, Browser-Native LC-HRMS/MS Metabolite Identification, In-Silico Pathway Prediction, 2D SMILES Depiction & Experimental Spectral Alignment Suite**

**Live Web App:** `https://ravisoma54.github.io/RaviMetID-Studio/`  
**Repository:** `https://github.com/Ravisoma54/RaviMetID-Studio`  
**Author:** Ravi Adinarayan Somabattini, M.S. (Pharm.) (`@Ravisoma54`)  
**Affiliation:** Ph.D. Research Scholar, Department of Natural Products, National Institute of Pharmaceutical Education and Research (NIPER) Kolkata, India  
**Version:** 1.0.0 (`2026-11-30`)  
**License:** MIT (100% Free & Open Source — Zero Paywalls, Sign-Ups, or Backend Uploads)

---

## Overview

**RaviMetID Studio** unifies rule-based biotransformation prediction, ACS-style 2D structure visualization, high-resolution mass spectrometry (HRMS) formula solving, and real-time experimental `.mgf` / `.mzML` spectral matching in a single zero-install web workspace.

### Core Capabilities

1. **Instant Compound & SMILES Query (PubChem + GLORY/GLORYx Workflows):**
   * Auto-resolve canonical/isomeric SMILES directly from compound names via PubChem REST API or paste custom SMILES strings to generate Phase I and Phase II metabolite profiles.
   * Direct import of **GLORYx** prediction CSV files (`parent_name`, `parent_smiles`, `metabolite_smiles`, `priority_score`, `phase`, `reaction_name`).
2. **7 Integrated Analytical Modules:**
   * **Metabolite Explorer & MS/MS:** Interactive profiling table with sub-5 ppm mass accuracy badges, expanded 2D chemical structure rendering (`SmilesDrawer`), CID product-ion spectra, and automated `±15 mDa` diagnostic neutral-loss flags (`-176.0321 Da`, `-79.9568 Da`, `-129.0426 Da`, `-18.0106 Da`, etc.).
   * **Pathway Predictor:** Multi-module simulation across CYP450, Phase II conjugation, EC-Based non-CYP reactions, Human Gut Microbial, and Abiotic pathways with one-click promotion into your active dataset.
   * **SMILES Drawer:** Full-viewport 2D chemical structure canvas with scaffold presets and publication-grade `.svg` export.
   * **Elemental Formula & Mass Error Solver:** Exact monoisotopic `[M+H]+` / `[M-H]-` calculation, RDBE, ppm error, and Senior-valence / Nitrogen-rule filtered formula generation.
   * **Cross-Matrix Studio:** Compartmental distribution heatmaps across **Plasma**, **Urine**, **Feces**, and **Liver Tissue**.
   * **Biotransformation Reaction Rules Library:** Searchable knowledgebase of **58 exact-mass biotransformation rules** paired with per-compound collaborative research notes.
   * **Experimental MS/MS Matcher (`.mgf` / `.mzML`):** Client-side parser for real-time MS2 files (including IEEE-754 binary decoding for `.mzML`), precursor alignment within configurable ppm tolerance, and one-click sync back to the Explorer.
3. **Standardized `20261130` Exports:**
   * One-click export of Summary CSV, Summary TSV, Cross-Matrix CSV, Snapshot JSON, and standalone 2D `.svg` diagrams.

---

## Curated Benchmark Reference Datasets Included

* **Bicyclol** (`C19H18O9`, `[M+H]+` *m/z* `391.1024`)
* **Atorvastatin** (`C33H35FN2O5`, `[M+H]+` *m/z* `559.2603`)
* **Diclofenac** (`C14H11Cl2NO2`, `[M+H]+` *m/z* `296.0240`)
* **Midazolam** (`C18H13ClFN3`, `[M+H]+` *m/z* `326.0855`)
* **Quercetin** (`C15H10O7`, `[M+H]+` *m/z* `303.0499`)
* **Acetaminophen** (`C8H9NO2`, `[M+H]+` *m/z* `152.0706`, GLORYx-ranked profile)

---

## Quick Start

1. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari) — no server, Python environment, or build step required.
2. Search a compound name (via **PubChem**) or paste a **SMILES** string at the top bar, or upload your own **GLORYx CSV** or **`.mgf` / `.mzML`** MS/MS file.
3. Export publication-ready tables and SVG figures directly from the header or **Download** tab.

---

## How to Cite

> Somabattini, R. A. (2026). *RaviMetID Studio: Free LC-MS/MS Metabolite Identification Tool* (v1.0.0) [Client-Side Software]. Department of Natural Products, NIPER Kolkata. `https://github.com/Ravisoma54/RaviMetID-Studio` (`2026-11-30`).