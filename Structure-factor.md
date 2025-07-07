## Structure Factor Calculation

Computes the static structure factor  

$$S(\mathbf{k}) = \frac{1}{N}\Bigl\langle\bigl|\sum_{j=1}^N e^{-i\mathbf{k}\cdot\mathbf{r}_j}\bigr|^2\Bigr\rangle$$  

for each snapshot in a GSD trajectory, outputting per-frame files of $\|\mathbf{k}\|$ vs. S(k).

---

### Installing on the Cluster

```bash
module load gcc/13.3.0
conda install -y -c conda-forge cmake

cd ~/scratch/StructureFactor
mkdir -p build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j4
```

---

### Command-Line Arguments

| Flag         | Description                                                             | Default |
|--------------|-------------------------------------------------------------------------|---------|
| `-i <file>`  | Input GSD trajectory                                                    | (req.)  |
| `-o <pref>`  | Output prefix → files `<pref>_0001.txt`, `<pref>_0002.txt`, …           | (req.)  |
| `-nk <n>`    | Wavevectors per axis → total = \(n^3\)                                   | 100     |
| `-every <n>` | Process every nth frame                                               | 1       |
| `-skip <N>`  | Skip first N frames (positive) or last N frames (negative)              | 0       |
| `-h`         | Show help                                                               | –       |

---

### Links to S(k)

- **Box shape:** must be orthorhombic (cubic). [See how to transform tilted boxes to cubic](https://github.com/stattlab/.github/wiki/Box-wrapping).
- **S(k) Code:** [Download the package](https://uofi.box.com/s/mpyaz345fqg3163ikkxpfl8nuwpcx9sa).

---

### Example Run

```bash
mkdir -p ~/scratch/StructureFactor/build/Sk_results
cd ~/scratch/StructureFactor/build

./sk \
  -i init_30_Wi_0_re_2.gsd \
  -o Sk_results/init_30 \
  -nk 100 \
  -every 1
```

---
