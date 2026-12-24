# Livehouse001 — Transient Acoustic Simulation Plan & Workflow (`SP` & `VP`)

This document outlines the complete end-to-end workflow to go from `Livehouse001.stl` to a parallel **transient (non-steady) wave acoustics simulation** of **Velocity Potential (`VP`)** and **Sound Pressure (`SP`)** in **ADVENTURE_Sound v1.2**, including how to assign physical acoustic properties to individual surfaces.

---

## 1. Geometry Inspection of `Livehouse001.stl`

Read-only inspection of [Livehouse001.stl](file:///home/moss/.gemini/antigravity/scratch/adventure-sound/tests/livehouse/Livehouse001.stl) confirms the model is ready for tetrahedral meshing with no repair needed:

| Property | Measured Value |
| :--- | :--- |
| **Format** | Binary STL — 44 triangles, 24 unique vertices |
| **Watertightness** | **Watertight** (0 boundary edges, 0 non-manifold edges, outward normals) |
| **Outer Dimensions** | $1.000\text{ m} \times 0.200\text{ m} \times 0.200\text{ m}$ ($X \in [-0.5, +0.5]$, $Y \in [-0.1, +0.1]$, $Z \in [0.0, 0.2]$) |
| **Enclosed Air Volume** | $0.0393\text{ m}^3$ |
| **Distinct Planar Surfaces** | **12 planar faces** (all 90° edges — cleanly separable via `msh2pch` at 8°) |

### Identified Architectural Surfaces in `Livehouse001.stl`
- **End walls:** Left end ($X = -0.500\text{ m}$, $0.040\text{ m}^2$) and Right end ($X = +0.500\text{ m}$, $0.040\text{ m}^2$)
- **Side walls:** Front/Back walls ($Y = -0.100\text{ m}$ and $Y = +0.100\text{ m}$, $0.196\text{ m}^2$ each)
- **Floor & Ceiling:** Floor ($Z = 0.000\text{ m}$) and Ceiling ($Z = 0.200\text{ m}$, $0.197\text{ m}^2$ each)
- **Interior Baffle 1 (floor-mounted):** $X \in [-0.208, -0.193]\text{ m}$ (15 mm thick), height $Z \in [0.000, 0.124]\text{ m}$ — 3 faces (left, right, top cap)
- **Interior Baffle 2 (ceiling-mounted):** $X \in [+0.048, +0.063]\text{ m}$ (15 mm thick), hanging down to $Z = 0.082\text{ m}$ — 3 faces (left, right, bottom cap)

> **Meshing note:** Because both interior baffles are **15 mm thick**, choose a mesh size $h \le 7.5\text{–}10\text{ mm}$ so the baffles and air gaps are cleanly resolved without degenerate sliver elements.

---

## 2. End-to-End Transient Simulation Pipeline

```mermaid
flowchart LR
    A["1. Mesh Sizing\ncalc_cfl.py --freq f_max"] --> B["2. 3D Tetrahedral Mesh\nGmsh (.stl -> .msh v2)\ngmsh2advmsh.py -> Livehouse001c.msh"]
    B --> C["3. CFL & Face Groups\ncalc_cfl.py --mesh\nmsh2pch / msh2pcm\nInspect IDs (BcGUI2 / script)"]
    C --> D["4. Surface Properties\nLivehouse001.cnd (source)\nLivehouse001bc.cnd (impedances)\nsound.dat / sound_mate.dat"]
    D --> E["5. Model & HDDM\nmakefem_sound + mkbc4snd\nadvcat -> Livehouse001.adv\nadventure_metis -difn 1"]
    E --> F["6. Transient Solve\nadvsound-p -ns --lc\n--dt --step --out-interval"]
    F --> G["7. VP & SP Post-Process\nnonsteady_dat2vtk (VP)\nnonsteady_vp2sp (SP)\nParaView 6.1 Animation"]
```

---

## 3. Step-by-Step Procedure

All commands assume you have sourced the environment (`source /home/moss/.gemini/antigravity/scratch/adventure-sound/scripts/env.sh`) and are working inside a dedicated project folder (e.g., `/home/moss/.gemini/antigravity/scratch/adventure-sound/models/livehouse001/`).

### Step 1 — Choose Target Frequency & Mesh Size
Decide your target maximum frequency $f_{\max}$ (e.g., `500 Hz`, `1000 Hz`, or `2000 Hz`) and run `calc_cfl.py`:
```bash
/home/moss/.gemini/antigravity/scratch/adventure-sound/scripts/calc_cfl.py --freq 1000
```
Pick a target mesh element size $h$ that satisfies **both** $h \le h_{\max}(f_{\max})$ and the geometry feature size ($h \le 0.010\text{ m}$ for the 15 mm baffles; e.g., `0.010 m` gives ~35k–60k tetrahedra, fast on 4–8 MPI ranks).

### Step 2 — Generate 3D Tetrahedral Mesh from `Livehouse001.stl` (Gmsh)
Create `mesh_livehouse.geo`:
```geo
Merge "Livehouse001.stl";
ClassifySurfaces{40 * Pi / 180, 1, 1};
CreateGeometry;
Surface Loop(1) = Surface{:};
Volume(1) = {1};
Mesh.CharacteristicLengthMin = 0.006;
Mesh.CharacteristicLengthMax = 0.010;
Mesh.Optimize = 1;
Mesh.OptimizeNetgen = 1;
```
*(Setting `CharacteristicLengthMin` and `OptimizeNetgen = 1` prevents tiny sliver tetrahedra, keeping your transient CFL time step $\Delta t$ much larger and the simulation much faster!)*

Generate the Gmsh v2 tetrahedral mesh and convert it to ADVENTURE format:
```bash
gmsh -3 -format msh2 mesh_livehouse.geo -o Livehouse001_gmsh.msh
/home/moss/.gemini/antigravity/scratch/adventure-sound/scripts/gmsh2advmsh.py Livehouse001_gmsh.msh Livehouse001c.msh
```

### Step 3 — Measure True CFL Limit (`--dt`) & Extract Surface Face Groups
1. Run `calc_cfl.py` on the actual mesh to check frequency resolution and compute the exact safe `--dt` and `--out-interval`:
   ```bash
   /home/moss/.gemini/antigravity/scratch/adventure-sound/scripts/calc_cfl.py --mesh Livehouse001c.msh --freq 1000
   ```
2. Extract surface face groups (split by an 8° crease angle, cleanly separating all 12 planar surfaces):
   ```bash
   msh2pch Livehouse001c.msh 8
   msh2pcm Livehouse001c.msh
   ```
   This produces `Livehouse001c_8.fgr` (used by `makefem_sound` and `mkbc4snd`) plus `Livehouse001c_V.pcm` and `Livehouse001c_V.pcg` (for visual inspection).

### Step 4 — Identify Face Group IDs (`0..11`)
Because `msh2pch` numbers face groups automatically, always inspect the mapping before assigning surface properties:

- **Option A — Visual 3D inspection (`BcGUI2`):**
  ```bash
  BcGUI2 Livehouse001c_V.pcm Livehouse001c_V.pcg &
  ```
  Click surfaces in the 3D viewport to see their exact `FaceGroup` IDs.
- **Option B — Quick command-line table (centroids & areas):**
  Print each `FaceGroup` ID's triangle count and `(x, y, z)` centroid from `Livehouse001c_8.fgr` + `Livehouse001c.msh` and match directly against Section 1's 12 planar surfaces.

---

## 4. Setting Surface & Acoustic Properties (Reference Guide)

`ADVENTURE_Sound` uses **five small text files** to define air properties, sound sources, and surface absorption/impedances:

### 4.1 Air & Frequency Configuration (`Livehouse001.dat`, `sound.dat`, `sound_mate.dat`)
- **`Livehouse001.dat`** (speed of sound $c$ in m/s):
  ```text
  SpeedOfSound 3.43000e+02
  ```
- **`sound.dat`** (air speed of sound $c$, air density $\rho$, and source frequency $f$ in Hz):
  ```text
  SOUND_UNK
  PV
  PHYSICAL
  SONIC
  1
  343
  MED
  1
  1.2
  FREQ
  1000
  ```
- **`sound_mate.dat`** (transient excitation frequency $f$ in Hz and reference time):
  ```text
  2
  FREQ
  1000.0
  TIME
  0.001
  ```

### 4.2 Surface Acoustic Properties — Three Surface Types

#### A. Rigid / Reflective Surfaces (Default — No Entry Needed)
Any exterior surface **not** listed in `Livehouse001bc.cnd` automatically gets a perfectly rigid boundary condition ($\partial \phi / \partial n = 0$, sound absorption $\alpha = 0$, 100% reflection). Use this for concrete/hard walls, or hard baffle faces.

#### B. Sound-Absorbing / Impedance Surfaces (`Livehouse001bc.cnd` → `mkbc4snd`)
Assign acoustic impedance $Z = Z_{\text{real}} + i\,Z_{\text{imag}}$ (in $\text{Pa}\cdot\text{s/m}$) to any number of face groups:
```text
boundary 3
dispOnFaceGroup <ID_back_wall>  1.2  411.6   0.0
dispOnFaceGroup <ID_baffle1>    1.2 1078.0   0.0
dispOnFaceGroup <ID_ceiling>    1.2 2400.0   0.0
```
- Field 1: `dispOnFaceGroup` (fixed keyword in `mkbc4snd`)
- Field 2: `<faceGroupID>` (0-based integer from `Livehouse001c_8.fgr`)
- Field 3: `<rho>` — air density in $\text{kg/m}^3$ (must match `sound.dat`, e.g. `1.2` or `1.3`)
- Field 4 & 5: `<Z_real> <Z_imag>` — real and imaginary parts of specific acoustic impedance $Z$

**Converting Absorption Coefficient ($\alpha$) to Real Impedance ($Z_{\text{real}}$):**
With characteristic impedance of air $Z_0 = \rho c$ ($411.6\text{ Pa}\cdot\text{s/m}$ at $\rho=1.2, c=343$):
$$Z_{\text{real}} = Z_0 \, \frac{1 + \sqrt{1 - \alpha}}{1 - \sqrt{1 - \alpha}}, \qquad Z_{\text{imag}} = 0$$

| Material Behavior | Absorption $\alpha$ | $Z_{\text{real}} / Z_0$ | $Z_{\text{real}}$ ($\rho=1.2, c=343$) |
| :--- | :---: | :---: | :---: |
| **Anechoic / Open end** (no reflection) | `1.00` | `1.00` | `411.6` |
| **Heavy acoustic absorber / mineral wool** | `0.80` | `2.62` | `1078.0` |
| **Acoustic curtain / foam panel** | `0.50` | `5.83` | `2399.0` |
| **Carpet / light wood paneling** | `0.20` | `17.9` | `7386.0` |
| **Hard wall / concrete** | `0.00` | $\infty$ | *(omit from `*bc.cnd`)* |

#### C. Sound Source (`Livehouse001.cnd` → `makefem_sound`)
Two source types are supported natively by `makefem_sound`:

1. **Surface Source** (vibrating wall or speaker face on a `faceGroupID`):
   ```text
   gravity 0.0 0.0 0.0
   boundary 1
   dispOnFaceGroup <ID_source_face> 0 0 0.000000 0.001528524
   ```
2. **Interior Point Source** (speaker placed at any `(x, y, z)` coordinate inside the room; snaps to nearest mesh node):
   ```text
   gravity 0.0 0.0 0.0
   boundary 1
   node -0.45 0.00 0.10 0.000000 0.001528524
   ```

> **Note on Transient Excitation Waveform (`set_bc.c`):** By default, `AdvSound-1.2` drives the source with a continuous sine wave $\phi(t) = \text{VAL} \cdot \sin(2\pi f t)$ using `FREQ` from `sound_mate.dat` and `Im_phi` as `VAL` (see [set_bc.c](file:///home/moss/.gemini/antigravity/scratch/adventure-sound/src/AdvSound-1.2/AdvSound-1.2/set_bc.c#L17-L21)). If you later want a short impulse/Gaussian burst (e.g., to measure impulse responses or RT60), those 3 macros in `set_bc.c` can be swapped and `advsound-p` rebuilt.

---

## 5. Step 5–8 — Assemble, Partition, Solve & Post-Process (`VP` & `SP`)

### Step 5 — Assemble Unified `.adv` Analysis Model
```bash
makefem_sound Livehouse001c.msh Livehouse001c_8.fgr Livehouse001.cnd Livehouse001.dat Livehouse001msh.adv
mkbc4snd Livehouse001c_8.fgr Livehouse001bc.cnd Livehouse001bc.adv
advcat -o Livehouse001.adv Livehouse001msh.adv Livehouse001bc.adv
advinfo Livehouse001.adv | grep -E "label=|num_items=|format="
```

### Step 6 — Domain Decomposition (`adventure_metis`)
Choose MPI ranks `NP` (e.g., `4` or `6` on your 12-thread CPU) and `SUBS_PER_PART` so each subdomain holds **~150–300 tetrahedra** ($\text{SUBS\_PER\_PART} \approx N_{\text{tets}} / (200 \times \text{NP})$ — too many subdomains on a small mesh triggers `ADVLAS_Error -14`):
```bash
mpirun -np 4 adventure_metis -difn 1 Livehouse001.adv Livehouse001 <SUBS_PER_PART>
```

### Step 7 — Run Transient Wave Acoustics Solver (`advsound-p`)
Determine total physical time $T_{\text{sim}}$ (for sound to traverse the 1.0 m length at 343 m/s takes $\approx 2.9\text{ ms}$; simulating $6\text{–}10\text{ ms}$ captures full diffraction around both baffles and multiple reflections). Compute `TOTAL_STEPS = ceil(T_sim / DT) + 2 * OUT_INTERVAL` (the extra `+2 * OUT_INTERVAL` guarantees `nonsteady_vp2sp`'s full 5-point 4th-order time stencil on every frame of interest):

```bash
mpirun -np 4 advsound-p -memlimit 0 -ns --lc \
  --out-interval <OUT_INTERVAL> \
  --dt <DT> \
  --step <TOTAL_STEPS> \
  Livehouse001
```
*(Monitor the CG residual per time step — it should converge in ~10–20 iterations to `< 1e-6` on every step.)*

### Step 8 — Post-Process `VP` and `SP` into VTK Time Series
```bash
# 1. Velocity Potential (VP) -> Livehouse001_VP_dat/ & Livehouse001_VP_vtk/
nonsteady_dat2vtk Livehouse001 VelocityPotential_adv <TOTAL_STEPS> <OUT_INTERVAL> -m1

# 2. Sound Pressure (SP) -> Livehouse001_SP_dat/ & Livehouse001_SP_vtk/
nonsteady_vp2sp Livehouse001 VelocityPotential_adv SoundPressure_adv <TOTAL_STEPS> <OUT_INTERVAL> <DT> -m1
```
*(For larger frame counts, you can substitute the OpenMP-parallel versions `omp_nonsteady_dat2vtk` and `omp_nonsteady_vp2sp`.)*

### Step 9 — Visualize Wave Propagation in ParaView 6.1
```bash
# Sound Pressure (SP) wave animation
paraview Livehouse001_SP_vtk/SoundPressure_adv_Im_..vtk &

# Velocity Potential (VP) wave animation
paraview Livehouse001_VP_vtk/VelocityPotential_adv_Im_..vtk &
```
In ParaView:
1. Click **Apply** → color by **`point_scalars`**.
2. Add a **Slice** filter with normal **Y** (`Y = 0.0`, mid-plane) to clearly view acoustic waves diffracting over Baffle 1 and under Baffle 2.
3. Lock the color scale to a symmetric range (e.g., `[-6, +6] Pa`) and click **Play (▶)**.

---

## 6. Decisions to Confirm Before Running `Livehouse001`

Before we execute the first transient simulation on `Livehouse001.stl`, please decide:
1. **Target frequency $f_{\max}$:** What excitation frequency do you want for the first run (e.g., `500 Hz`, `1000 Hz`, or `2000 Hz`)?
2. **Sound source placement:** Vibrating left end wall (`X = -0.50 m`) or an interior point source (`node x y z`)?
3. **Surface properties:** Which of the 12 surfaces should be **absorbing** (and with what absorption $\alpha$ or anechoic termination, e.g. anechoic right end wall `X = +0.50 m` + optional absorber on Baffle 1 / Baffle 2 / ceiling) vs. **rigid reflective walls**?
4. **Simulation duration $T_{\text{sim}}$:** How many milliseconds of wave propagation do you want to animate (e.g., `5 ms` = ~1.7 m wave travel distance, showing the wave pass both baffles and reach the right wall)?
