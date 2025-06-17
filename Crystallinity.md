# Crystallinity Analysis Script Overview

## Purpose

This script analyzes the crystallinity of polymer melts from molecular dynamics gsd files. It quantifies local crystalline order using bond-orientational metrics and outputs both per-particle and per-frame crystallinity data for downstream analysis and visualization.

## Methodological Summary

- **Input:**  
  - A `abc.gsd` trajectory file (periodically sampled).
  - Optionally, a simulation log containing temperature data.

- **Analysis Workflow:**
  1. **Voronoi Neighbor List Construction**  
     The script computes Voronoi tessellations for each frame to robustly identify local neighbors for every particle, accommodating irregular and dense packings typical in polymeric and colloidal systems.
  2. **Bond-Orientational Order Parameters (Steinhardt Q4, Q6):**  
     For each particle, Steinhardt order parameters \(q_4\) and \(q_6\) are calculated using the neighbor list. These parameters serve as quantitative fingerprints of local crystalline order (e.g., distinguishing liquid-like from crystalline environments).
  3. **Crystallinity Assignment:**  
     Particles are labeled as crystalline or amorphous based on threshold values of \(q_4\) and \(q_6\). Initial labels may be refined using local density or clustering analysis to isolate crystalline “cores”.
  4. **Cluster Identification:**  
     Crystalline particles are grouped into clusters based on spatial proximity and orientation similarity. This includes density-based core selection and optional cluster growth by local orientational alignment.
  5. **Per-Frame and Per-Particle Logging:**  
     For each analyzed frame, the script records:
     - Steinhardt \(q_4\) and \(q_6\) values for all particles
     - Crystallinity assignments (\(-2\) for non-crystalline, \(1\) for crystalline)
     - Cluster IDs for crystalline domains
     - Overall percent crystallinity for the frame
     - Step number and temperature (if available)

## Output

- **Annotated Trajectory:**  
  - An output GSD file, where each frame is annotated with per-particle `q4`, `q6`, `crystalline`, and `cluster_id` arrays.
- **Summary File:**  
  - A plain-text summary listing, for each analyzed frame, the simulation step, percent crystallinity, and temperature.

