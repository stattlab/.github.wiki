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

## Script

```python
#!/usr/bin/env python3
"""
Analyze crystallinity on a single quench.gsd file, sampling every 3 frames,
produce a summary with step, crystallinity percentage, and temperature,
and save per-particle data under frame.log['particles/...'] as q4, q6, crystalline, cluster_ids.

Usage:
    python run_crystallinity.py <input_quench.gsd> <output_crystal.gsd> <summary.txt>
"""
import sys
import os
import numpy as np
import freud
import gsd.hoomd
from collections import defaultdict
from tqdm import tqdm

np.seterr(divide='ignore', invalid='ignore')

class CrystalAnalyzer:
    def connected_components(self, lists):
        neighbors = defaultdict(set)
        seen = set()
        for each in lists:
            for item in each:
                neighbors[item].update(each)
        def component(node, neighbors=neighbors, seen=seen, see=seen.add):
            nodes = {node}
            while nodes:
                n = nodes.pop()
                see(n)
                nodes |= neighbors[n] - seen
                yield n
        for node in neighbors:
            if node not in seen:
                yield sorted(component(node))

    def analyze_crystallinity(self, traj, out, summary):
        q_cutoff = 0.25
        radius_dense = 2.0
        density_threshold = 2.0
        cluster_cutoff = 1.0
        angle_cutoff = 0.174533  # ~10°

        total_frames = len(traj)
        for idx in tqdm(range(0, total_frames, 3), desc="Analyzing frames"):
            frame = traj[idx]
            step = frame.configuration.step
            try:
                # Unwrap & wrap positions
                box = freud.box.Box(*frame.configuration.box)
                box_cubic = freud.Box(Lx=frame.configuration.box[0],
                                      Ly=frame.configuration.box[1],
                                      Lz=frame.configuration.box[2])
                pos, images = frame.particles.position, frame.particles.image
                unwrapped = box.unwrap(pos, images)
                wrapped = box_cubic.wrap(unwrapped)
                positions = np.asarray(wrapped)
                system = (box_cubic, positions)

                # Bond connectivity -> vectors -> angles
                bonds = frame.bonds.group
                polymers = list(self.connected_components(bonds))
                pairs = []
                for p in polymers:
                    if len(p) > 1:
                        pairs.append([p[0], p[1]])
                    for i in range(1, len(p)-1):
                        pairs.append([p[i-1], p[i+1]])
                    if len(p) > 1:
                        pairs.append([p[-2], p[-1]])
                pairs = np.array(pairs)
                vecs = box_cubic.wrap(positions[pairs[:,0]] - positions[pairs[:,1]])
                norms = vecs / np.linalg.norm(vecs, axis=1, keepdims=True)
                norms *= np.sign(norms[:,2])[:,None]
                theta = np.arccos(norms[:,2])
                phi = np.sign(norms[:,1]) * np.arccos(
                    norms[:,0]/np.hypot(norms[:,0], norms[:,1])
                )
                phi = np.nan_to_num(phi)

                # Voronoi neighbor list
                voro = freud.locality.Voronoi()
                neigh = voro.compute(system=system).nlist
                neigh.filter(neigh.weights > 0.1)

                # Steinhardt Q4 & Q6
                q6 = freud.order.Steinhardt(l=6, wl=False, average=True, weighted=True)
                q6.compute(system=system, neighbors=neigh)
                q4 = freud.order.Steinhardt(l=4, wl=False, average=True, weighted=True)
                q4.compute(system=system, neighbors=neigh)
                q4_vals = np.array(q4.particle_order, dtype=np.float32)
                q6_vals = np.array(q6.particle_order, dtype=np.float32)

                # Initial crystalline mask: -2 and 1
                N = frame.particles.N
                crystalline = np.full(N, -2, dtype=np.int32)
                mask = (q4_vals > q_cutoff) & (q6_vals > q_cutoff)
                crystalline[mask] = 1

                # Density-based core selection
                neigh.filter(
                    (crystalline[neigh.query_point_indices] > 0) &
                    (crystalline[neigh.point_indices] > 0)
                )
                core = np.unique(neigh[:].flatten()) if neigh else np.array([])
                labels = np.full(N, -2, dtype=np.int32)
                if core.size:
                    aabb = freud.locality.AABBQuery(box_cubic, positions[core])
                    neigh2 = aabb.query(positions[core],
                                        dict(r_max=radius_dense, exclude_ii=True))
                    counts = neigh2.toNeighborList().neighbor_counts
                    density = counts / (4/3*np.pi*radius_dense**3)
                    core_mask = density > density_threshold
                    cl = freud.cluster.Cluster()
                    query = freud.AABBQuery(box_cubic, positions[core][core_mask])
                    cl.compute(query, neighbors={"r_max": cluster_cutoff})
                    labels[core[core_mask]] = cl.cluster_idx

                # Cluster growth by orientation
                voro2 = freud.locality.Voronoi()
                neigh2 = voro2.compute(system=system).nlist
                for _ in range(5):
                    added = 0
                    theta_means = {cid: theta[labels==cid].mean() for cid in np.unique(labels[labels>=0])}
                    phi_means   = {cid: phi[labels==cid].mean()   for cid in np.unique(labels[labels>=0])}
                    for i,j in neigh2:
                        if crystalline[j]>0 and crystalline[i]>0 and labels[j]>=0 and labels[i]<0:
                            cid = labels[j]
                            if (abs(theta[i]-theta_means[cid])<angle_cutoff and
                                abs(phi[i]-phi_means[cid])<angle_cutoff):
                                labels[i] = cid
                                added +=1
                    if added==0:
                        break

                # Append modified frame with log entries
                frame.log['particles/q4']         = q4_vals
                frame.log['particles/q6']         = q6_vals
                frame.log['particles/crystalline']= crystalline
                frame.log['particles/cluster_ids']= labels
                out.append(frame)
                out.flush()

                # Record % crystallinity
                pct = np.sum(crystalline==1)/N*100
                summary.append((step, pct))

            except Exception as e:
                print(f"Error on frame idx {idx}, step {step}: {e}")
                continue


def parse_temperature(log_path):
    temp_map = {}
    if os.path.isfile(log_path):
        with open(log_path) as lf:
            cols = []
            for line in lf:
                if line.startswith('#'):
                    cols = [k.lower() for k in line.lstrip('#').split()]
                    continue
                parts = line.split()
                if not parts or not cols:
                    continue
                try:
                    s = int(float(parts[cols.index('step')]))
                    t = float(parts[cols.index('temperature')])
                    temp_map[s] = t
                except Exception:
                    continue
    return temp_map

if __name__=='__main__':
    if len(sys.argv)!=4:
        print("Usage: python run_crystallinity.py <input_quench.gsd> <output_crystal.gsd> <summary.txt>")
        sys.exit(1)

    input_gsd, output_gsd, summary_txt = sys.argv[1], sys.argv[2], sys.argv[3]
    log_path = os.path.join(os.path.dirname(input_gsd), 'log.txt')
    temp_map = parse_temperature(log_path)

    traj = gsd.hoomd.open(input_gsd, 'r')
    out  = gsd.hoomd.open(output_gsd, 'w')
    summary=[]
    analyzer=CrystalAnalyzer()
    analyzer.analyze_crystallinity(traj,out,summary)

    out.close()
    try:
        traj.close()
    except:
        pass

    with open(summary_txt,'w') as f:
        f.write("# step\tcrystallinity_percent\ttemperature\n")
        for step,pct in summary:
            temp=temp_map.get(step,np.nan)
            f.write(f"{step}\t{pct:.2f}\t{temp:.2f}\n")

```