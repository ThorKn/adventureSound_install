# ADVENTURE_Sound Reusable Installation Runbook for Gemini & Antigravity (Ubuntu 26 LTS)

> **Purpose:** Hand this document directly to **Gemini in Antigravity** on a fresh Ubuntu 26 LTS (`26.04 LTS` / `26.10`, `x86_64`) workstation to install, patch, configure, and 3-tier verify the **ADVENTURE_Sound** wave acoustics simulation suite + companion tools (`Gmsh`, `ParaView`, `MeshLab`).
>
> **Origin:** Distilled from a live, battle-tested installation and verification on vanilla Ubuntu 26.10 (`GCC/G++/GFortran 15.3`, `OpenMPI 5.0`, `OpenJDK 21`, `Mesa 26`, `Gmsh 4.15`, `ParaView 6.1`, `MeshLab 2025.07`).
>
> **Scope Exclusions (Intentional):** No `AdvVisual-1.0`, no `AutoGL`, no GTK2 `AdvPOSTtool` GUI (`src/vis`), no swapfile, and no Python/SciPy virtual environment.


## Quick-Start Prompt for Future Sessions

Copy this document onto the fresh Ubuntu 26 LTS machine and start Antigravity with:

> *"Read `adventure_sound_ubuntu26_antigravity_guide.md` and follow its instructions to install and verify ADVENTURE_Sound on this fresh Ubuntu 26 LTS machine. Stay in planning/check mode at the documented breakpoints until I confirm."*

---

## 0. Execution Rules for Gemini / Antigravity

When executing this runbook on a fresh Ubuntu 26 LTS system, follow these rules strictly:

1. **Confirm before changing the system:** Present a brief summary of your plan and check OS/CPU/RAM/disk (`lsb_release -a`, `nproc`, `free -h`, `df -h`) before installing packages.
2. **Respect the Breakpoint after Step 3:** Once the user has downloaded the 10 ADVENTURE `.tar.gz` archives into `~/Downloads`, stage and extract them, audit any version or filename changes against Section 5, and **pause for user confirmation** before starting compilation.
3. **Never install excluded items:** Do **not** install `AdvVisual-1.0`, `AutoGL`, a swapfile, or a Python/SciPy virtualenv (any helper scripts must use system Python 3 standard library only).
4. **Live logging & progress:** Tee all build and verification output to `$BASE/scripts/install.log`, show a simple ASCII progress bar across installation phases, and share concise phase highlights as each phase finishes.
5. **Preserve `.orig` backups & document patches:** Before modifying any upstream source file, save a `.orig` copy (`cp -n file file.orig`) and log every patch in `$BASE/scripts/build_notes.md`.
6. **Verify thoroughly:** Execute all 3 verification tiers (Section 7) and save results to `$BASE/tests/verification_report.md`.
7. **Security cleanup:** At the very end, remind the user to delete `/etc/sudoers.d/99-antigravity-install` if temporary passwordless `sudo` was enabled.

### Portable Directory Convention
Create the workspace directly under `$HOME/adventure-sound` (do **not** place it under `~/.gemini/antigravity/scratch`) and use `$HOME` + `BASE` so this runbook works for any username:
```bash
export BASE="${ADV_WORKSPACE:-$HOME/adventure-sound}"
export PREFIX="$HOME/ADVENTURE"
```
Directory structure inside `$BASE`:
- `archives/` — original downloaded `.tar.gz` archives
- `src/` — extracted source trees (with `.orig` backups)
- `docs/` — installation runbook and workflow guides
- `models/` — user simulation projects
- `scripts/` — `env.sh`, `build_notes.md`, `install.log`, plus stdlib helpers (`gmsh2advmsh.py`, `stl2pch.py`, `calc_cfl.py`)
- `tests/` — 3-tier verification runs and `verification_report.md`

---

## 1. Architecture & Installed Stack

```mermaid
flowchart LR
    A["1. Geometry & Meshing\nMeshLab (STL cleanup)\nGmsh (STL/MSH/VTK)\nAdvCAD / AdvTriPatch / AdvTetMesh"] --> B["2. BCs & Model Assembly\nAdvIO (advcat/advinfo)\nAdvBCtool (msh2pch/msh2pcm)\nAdvBcGUI (BcGUI2)\nAdvSound (makefem_sound/mkbc4snd)"]
    B --> C["3. Domain Decomposition\nAdvMetis (bundled METIS/ParMETIS)\nadventure_metis -difn 1"]
    C --> D["4. Wave Acoustics Solver\nAdvSound v1.2\nadvsound-s / advsound-p\nSteady & Transient (OpenMPI 5)"]
    D --> E["5. Post-Processing & Viz\nhddmmrg (from AdvSolid)\nvp2sp / dat2vtk / nonsteady_*\nParaView & AdvPOSTtool CLI"]
```

---

## 2. Step 1 — Official Source Downloads (User Action)

ADVENTURE is open-source but distributed via free registration (not GitHub). Register on the [University of Tokyo ADVENTURE Project Portal](https://adventure.sys.t.u-tokyo.ac.jp/jp/software/) ([English portal](https://adventure.sys.t.u-tokyo.ac.jp/software/)), accept the academic/peaceful-use terms, and download these **10 archives** into `~/Downloads`:

| # | Archive | Build Target | Role |
| :-: | :--- | :--- | :--- |
| 1 | `AdvIO-1.21.tar.gz` | Full build (`AdvIO-1.2a`) | Mandatory core `.adv` I/O library (`advcat`, `advinfo`, `advsys-config`) |
| 2 | `AdvMetis-1.1.tar.gz` | Full build | Mandatory HDDM partitioner (`adventure_metis`); **bundles `METISLib` & `ParMETISLib`** (no external METIS 4 needed) |
| 3 | `AdvSolid-2.11.tar.gz` | **`tools/hddmmrg` only** | **Mandatory** for `AdvSound` post-processing (`hddmmrg` merges parallel `advhddm_out_*` files) |
| 4 | `AdvSound-1.2.tar.gz` | Full build + 6 extra tools | Parallel steady & transient wave acoustics solvers (`advsound-s`, `advsound-p`, `advsound-h`) + 13 tools + `AHLV100` sample |
| 5 | `AdvCAD-0.12b.tar.gz` | Full build (`advcad`) | Polygon solid modeler (`.gm3d` → `.pch`) |
| 6 | `AdvTriPatch-1.8.tar.gz` | Full build | IGES → triangular surface patch tools (`ADVENTURE_TriPatch`, `maskMelon`, `ckpatch`, `mcpach`, `mrpach`) |
| 7 | `AdvTetMesh-0.91b.tar.gz` | Full build | Tetrahedral meshers (`advtmesh9p`, `advtmesh9m`, `advtmesh9s`, `advtmesh9e`, `go9*`) |
| 8 | `AdvBCtool-2.1.1.tar.gz` | Full build | Boundary condition CLI tools (`msh2pch`, `msh2pcm`, `makepch`, `makepcm`, `makefem3`, `PcmMerge`/`FitPcms.jar`) |
| 9 | `AdvBcGUI-2.1-bin-linux.tar.gz` | Install + patch launcher | Prebuilt Java + JOGL GUI (`BcGUI2`) |
| 10 | `AdvPOSTtool-1.1.tar.gz` | **`src/util` + `src/vis/offline` only** | CLI + offline post tools; skip `src/vis` GTK2/GtkGLExt GUI (replaced by ParaView) |

> **Do NOT download:**
> - Separate PDF manuals (every archive already bundles its own `doc/manual*.pdf` or `doc/manual.txt`).
> - `AutoGL` (not required by any build target above).
> - `AdvVisual-1.0.tar.gz` (2002 GCC 2.96 codebase with 184 `<iostream.h>` hits; replaced by ParaView).

---

## 3. Step 2 — Temporary Unattended `sudo` (Optional, User Action)

To let Antigravity install Ubuntu packages without password prompts, the user can run:
```bash
echo "$USER ALL=(ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers.d/99-antigravity-install >/dev/null \
  && sudo chmod 440 /etc/sudoers.d/99-antigravity-install \
  && sudo visudo -cf /etc/sudoers.d/99-antigravity-install
```
*(Revoke after verification with `sudo rm -f /etc/sudoers.d/99-antigravity-install`.)*

---

## 4. Step 3 — Stage & Extract Archives (**BREAKPOINT**)

```bash
set -eu
export BASE="${ADV_WORKSPACE:-$HOME/adventure-sound}"
mkdir -p "$BASE"/{archives,src,docs,models,scripts,tests}
cp -n ~/Downloads/Adv*.tar.gz "$BASE/archives/"
for f in "$BASE"/archives/Adv*.tar.gz; do
  name=$(basename "$f" .tar.gz)
  mkdir -p "$BASE/src/$name"
  tar -xzf "$f" -C "$BASE/src/$name"
done
ls -la "$BASE/src"
```

> **BREAKPOINT FOR ANTIGRAVITY:** After extracting, verify that all 10 source trees exist and check whether any archive version numbers or internal directory names changed compared to Section 5. If anything changed, update the commands accordingly and confirm with the user before proceeding to Step 4.

---

## 5. Step 4 — Ubuntu 26 LTS System Prerequisites (`apt`)

Check availability and install all system toolchains, MPI, OpenJDK + system JOGL2 (critical to avoid Mesa 26 GLX segfaults in `BcGUI2`), and companion tools:

```bash
export DEBIAN_FRONTEND=noninteractive
sudo apt-get update
sudo apt-get install -y \
  build-essential gfortran cmake autoconf automake libtool pkg-config \
  git curl wget unzip perl \
  openmpi-bin libopenmpi-dev \
  openjdk-21-jdk libjogl2-java libjogl2-jni \
  zlib1g-dev libglib2.0-dev libxml2-dev libblas-dev liblapack-dev \
  libgl1-mesa-dev libglu1-mesa-dev \
  gmsh paraview meshlab xvfb
```

> **Ubuntu 26 LTS Portability Notes:**
> - If `openjdk-21-jdk` is superseded on a newer 26 LTS point release, check `apt-cache search '^openjdk-.*-jdk$'` or use `default-jdk` (verify `java -version` supports `--add-exports`).
> - Keep `libjogl2-java` and `libjogl2-jni`: they replace `AdvBcGUI`'s bundled 2015 JOGL 2.3.2 `.so` files, which segfault in modern Mesa GLX.

---

## 6. Step 5 — Fail-Safe Ordered Compilation & Patching

Define shared variables before building:
```bash
set -eu
export BASE="${ADV_WORKSPACE:-$HOME/adventure-sound}"
export PREFIX="$HOME/ADVENTURE"
mkdir -p "$PREFIX"/{bin,lib,include,doc}

CONFIG_GUESS=$(find /usr/share -name config.guess 2>/dev/null | head -n 1)
CONFIG_SUB=$(find /usr/share -name config.sub 2>/dev/null | head -n 1)

# Required for GCC 14/15+ (C23 default makes 'bool' a keyword and turns implicit-int /
# implicit-function-declaration / incompatible-pointer-types into hard errors)
C_COMPAT="-O2 -std=gnu99 -fcommon -Wno-implicit-int -Wno-implicit-function-declaration -Wno-incompatible-pointer-types -Wno-int-conversion -Wno-return-mismatch"
CXX_COMPAT="-O2 -std=gnu++98 -fpermissive -include cstring -include cstdlib -include cstdio"
```

### 6.1 `ADVENTURE_IO` (`AdvIO-1.2a`)
- **Why these flags:** Autoconf 2.13 requires `CFLAGS`/`CXXFLAGS` *before* `./configure` (passing them after fails with `invalid host type`), stale 2001 `config.guess`/`config.sub` fail on modern `x86_64`, and `config.cache` must be cleared before retries.
```bash
cd "$BASE/src/AdvIO-1.21/AdvIO-1.2a"
rm -f config.cache
cp -f "$CONFIG_GUESS" ./config.guess
cp -f "$CONFIG_SUB" ./config.sub
CFLAGS="$C_COMPAT" CXXFLAGS="-O2" ./configure --prefix="$PREFIX"
make
make install
```

### 6.2 `ADVENTURE_Metis` (`AdvMetis-1.1`)
- **Patch:** OpenMPI 5 removed MPI-1 `MPI_Errhandler_set` (`ADVENTURE_METIS/mpiio.c:65`) → `MPI_Comm_set_errhandler`.
```bash
cd "$BASE/src/AdvMetis-1.1/AdvMetis-1.1"
rm -f config.cache
cp -f "$CONFIG_GUESS" ./config.guess
cp -f "$CONFIG_SUB" ./config.sub
cp -n ADVENTURE_METIS/mpiio.c ADVENTURE_METIS/mpiio.c.orig
sed -i 's/MPI_Errhandler_set/MPI_Comm_set_errhandler/g' ADVENTURE_METIS/mpiio.c
CFLAGS="$C_COMPAT" ./configure --prefix="$PREFIX" --with-advio="$PREFIX"
make
make install
```

### 6.3 `hddmmrg` Only (from `AdvSolid-2.11`)
- **Note:** Only `tools/hddmmrg` is built (5 pure C files depending only on `AdvIO`); required by `AdvSound`'s post-processing scripts and `nonsteady_dat2vtk`.
```bash
cd "$BASE/src/AdvSolid-2.11/AdvSolid-2.11"
rm -f config.cache
CFLAGS="$C_COMPAT" ./configure --prefix="$PREFIX" --with-advio="$PREFIX"
make -C tools/hddmmrg
make -C tools/hddmmrg install
```

### 6.4 `ADVENTURE_Sound` (`AdvSound-1.2`)
- **Known pitfalls handled below:**
  1. Tarball ships stale CentOS 7 `.o`, `.a`, `Makefile`, `config.status`, and ELF binaries → purge completely first.
  2. OpenMPI 5 removed MPI-1 `MPI_Type_struct` in `hddmsrc/comm_mpi.c` (5 call sites) → `MPI_Type_create_struct`.
  3. After `distclean`, legacy `Makefile.in` files still include `.deps/*.Po` → configure with `--disable-dependency-tracking` and create empty `.deps/*.Po` placeholders.
  4. `tools/Makefile.am` omits 6 bundled tools (`getpoint`, `mkmodel`, `steady_adv`, `nonsteady_adv`, `omp_nonsteady_dat2vtk`, `omp_nonsteady_vp2sp`) → compile and install them explicitly.
```bash
cd "$BASE/src/AdvSound-1.2/AdvSound-1.2"
make clean >/dev/null 2>&1 || true
make distclean >/dev/null 2>&1 || true
find . \( -name "*.o" -o -name "*.a" \) -delete
rm -f hddmsrc/advsound-s hddmsrc/advsound-p hddmsrc/advsound-h hddmsrc/.mode
for t in dat2vtk getpoint makefem_sound mkbc4snd mkmodel nonsteady_adv nonsteady_dat2vtk nonsteady_vp2sp omp_nonsteady_dat2vtk omp_nonsteady_vp2sp so2snd steady_adv vp2sp; do
  rm -f "tools/$t/$t"
done

cp -n hddmsrc/comm_mpi.c hddmsrc/comm_mpi.c.orig
sed -i 's/MPI_Type_struct/MPI_Type_create_struct/g' hddmsrc/comm_mpi.c

CFLAGS="$C_COMPAT" ./configure \
  --prefix="$PREFIX" \
  --with-advio="$PREFIX" \
  --with-mpicc=mpicc \
  --disable-dependency-tracking

for mf in $(find . -name Makefile); do
  dir=$(dirname "$mf")
  (grep -oE '\.deps/[^ ]+\.Po' "$mf" 2>/dev/null || true) | sort -u | while read -r po; do
    [ -n "$po" ] || continue
    mkdir -p "$dir/.deps"
    touch "$dir/$po"
  done
done

make
make install

ADVIO_CFLAGS=$("$PREFIX/bin/advsys-config" --cflags)
ADVIO_LIBS=$("$PREFIX/bin/advsys-config" --libs docio)
gcc $C_COMPAT $ADVIO_CFLAGS -o tools/getpoint/getpoint tools/getpoint/main.c tools/getpoint/file.c tools/getpoint/sub.c $ADVIO_LIBS -lm
gcc $C_COMPAT $ADVIO_CFLAGS -o tools/mkmodel/mkmodel tools/mkmodel/main.c tools/mkmodel/file.c $ADVIO_LIBS -lm
gcc $C_COMPAT $ADVIO_CFLAGS -o tools/steady_adv/steady_adv tools/steady_adv/main.c tools/steady_adv/file.c $ADVIO_LIBS -lm
gcc $C_COMPAT $ADVIO_CFLAGS -o tools/nonsteady_adv/nonsteady_adv tools/nonsteady_adv/main.c tools/nonsteady_adv/file.c $ADVIO_LIBS -lm
gcc $C_COMPAT -fopenmp $ADVIO_CFLAGS -o tools/omp_nonsteady_dat2vtk/omp_nonsteady_dat2vtk tools/omp_nonsteady_dat2vtk/main.c $ADVIO_LIBS -lm
gcc $C_COMPAT -fopenmp $ADVIO_CFLAGS -o tools/omp_nonsteady_vp2sp/omp_nonsteady_vp2sp tools/omp_nonsteady_vp2sp/main.c $ADVIO_LIBS -lm
install -m 755 \
  tools/getpoint/getpoint tools/mkmodel/mkmodel tools/steady_adv/steady_adv \
  tools/nonsteady_adv/nonsteady_adv tools/omp_nonsteady_dat2vtk/omp_nonsteady_dat2vtk \
  tools/omp_nonsteady_vp2sp/omp_nonsteady_vp2sp "$PREFIX/bin/"
```

### 6.5 `ADVENTURE_CAD` (`AdvCAD-0.12b`)
```bash
cd "$BASE/src/AdvCAD-0.12b/AdvCAD-0.12b"
(cd WH && make -j"$(nproc)" COMPILER="-std=gnu++98 -fpermissive")
(cd command && make clean >/dev/null 2>&1 || true && \
  make CC=g++ CFLAGS="-I.. -O -std=gnu++98 -fpermissive -DWH_PRE_ONLY -DNDEBUG -DWH_INLINE_ENABLED" && \
  install -m 755 advcad "$PREFIX/bin/")
```

### 6.6 `ADVENTURE_TetMesh` (`AdvTetMesh-0.91b`)
- **Known pitfalls:**
  1. `TetMesh_P/Makefile` defaults to Tru64 `f90 -fast -non_shared` → override with `gfortran -O2 -ffixed-form -std=legacy`.
  2. `TetMesh_M` / `TetMesh_E` call `::divide(...)` for a `friend` function in `whvector.h` → change `::divide` to `divide` in 4 files for standard C++ ADL lookup.
  3. All C++ Makefiles set `LDFLAGS=-static` → override `LDFLAGS=""` and inject `<cstring>`/`<cstdlib>`.
```bash
cd "$BASE/src/AdvTetMesh-0.91b/AdvTetMesh-0.91b"
for f in TetMesh_M/bucketTable.h TetMesh_M/bucket.cpp TetMesh_M/densfield.cpp TetMesh_E/bucketTable.h; do
  cp -n "$f" "$f.orig"
  sed -i 's/::divide/divide/g' "$f"
done
(cd TetMesh_P && make clean && make F90=gfortran FFLAGS="-O2 -ffixed-form -std=legacy" LDFLAGS="" && make PREFIX="$PREFIX" install)
(cd TetMesh_M && make clean && make CXX=g++ CXXFLAGS="-O2 -std=gnu++98 -fpermissive -include cstring -include cstdlib" LDFLAGS="" && make PREFIX="$PREFIX" install)
(cd TetMesh_S && make clean && make CXX=g++ CFLAGS="-O2 -std=gnu++98 -fpermissive -include cstring -include cstdlib" LDFLAGS="" && make PREFIX="$PREFIX" install)
(cd TetMesh_E && make clean && make CXX=g++ CXXFLAGS="-O2 -std=gnu++98 -fpermissive -include cstring -include cstdlib" LDFLAGS="" && make PREFIX="$PREFIX" install)
```

### 6.7 `ADVENTURE_TriPatch` (`AdvTriPatch-1.8`)
- **Known pitfalls:** Pre-standard `<iostream.h>`/`<fstream.h>`/`<iomanip.h>` in 9 files, obsolete `<stream.h>`, and conflicting `extern double abs(double);` in `IGES_V5.3/point.h:15`. Note the installed checker binary is named **`ckpatch`** (not `chpatch`).
```bash
cd "$BASE/src/AdvTriPatch-1.8/AdvTriPatch-1.8"
rm -f config.cache
cp -f "$CONFIG_GUESS" ./config.guess
cp -f "$CONFIG_SUB" ./config.sub
python3 - << 'PYEOF'
import os, re
targets = [
    "IGES_V5.3/agk_include.h",
    "tools/mrpach/main.cpp", "tools/mrpach/cbaseApp.h", "tools/mrpach/common.h", "tools/mrpach/cvector3d.h",
    "tools/mcpach/main.cpp", "tools/mcpach/cbaseApp.h", "tools/mcpach/common.h", "tools/mcpach/cvector3d.h",
]
for p in targets:
    if not os.path.exists(p): continue
    if not os.path.exists(p + ".orig"):
        open(p + ".orig", "wb").write(open(p, "rb").read())
    txt = open(p, "r", errors="replace").read()
    new = re.sub(r"#include\s*<(iostream|fstream|iomanip)\.h>", r"#include <\1>", txt)
    if "using namespace std;" not in new and new != txt:
        new = re.sub(r"(#include\s*<(?:iostream|fstream|iomanip)>)", r"\1\nusing namespace std;", new, count=1)
    if new != txt:
        open(p, "w").write(new)
PYEOF
sed -i 's|#include <stream.h>|/* #include <stream.h> */|' IGES_V5.3/agk_include.h
cp -n IGES_V5.3/point.h IGES_V5.3/point.h.orig
sed -i 's|^extern double abs(double);|/* extern double abs(double); */|' IGES_V5.3/point.h
CFLAGS="$C_COMPAT" CXXFLAGS="$CXX_COMPAT -include climits" ./configure --prefix="$PREFIX"
make
make install
```

### 6.8 `ADVENTURE_BCtool` (`AdvBCtool-2.1.1`)
- **Known pitfalls:**
  1. `agk_mesh_operation.cxx:400` compares pointer `> 0` → change to `!= 0`.
  2. `src/a2adv/Makefile` omits `$(CFLAGS)` → pass `CC="gcc -std=gnu99"`.
  3. `PcmMerge` has CRLF endings, Bash-only `==` under `#!/bin/sh`, and looks for `../lib/FitPcms.jar` while `make install` places `FitPcms.jar` in `bin/`.
```bash
cd "$BASE/src/AdvBCtool-2.1.1/AdvBCtool-2.1.1"
F="src/makepcm/agk/kernel/topology/mesh/agk_mesh_operation.cxx"
cp -n "$F" "$F.orig"
sed -i 's/get_neighbor_element_table() > 0/get_neighbor_element_table() != 0/g' "$F"
make ADVIO_PREFIX="$PREFIX" PREFIX="$PREFIX" CC="gcc -std=gnu99" CFLAGS="$C_COMPAT" CXX="g++" CXXFLAGS="$CXX_COMPAT"
make ADVIO_PREFIX="$PREFIX" PREFIX="$PREFIX" install
ln -sf "$PREFIX/bin/FitPcms.jar" "$PREFIX/lib/FitPcms.jar"
sed -i 's/\r$//' "$PREFIX/bin/PcmMerge"
sed -i 's/\[ \$# == 0 \]/[ $# -eq 0 ]/' "$PREFIX/bin/PcmMerge"
```

### 6.9 `AdvBcGUI` (`AdvBcGUI-2.1` — System JOGL2 + OpenJDK 21 Fix)
- **Known pitfall:** Bundled 2015 JOGL 2.3.2 `.so` crashes inside modern Mesa GLX (`libGLX_mesa.so.0`). Point `BcGUI2` to Ubuntu's `libjogl2-java` + `libjogl2-jni` with OpenJDK 21 `--add-exports`/`--add-opens`.
```bash
cd "$BASE/src/AdvBcGUI-2.1-bin-linux/AdvBcGUI-2.1"
bash ./install.sh
cp -n "$PREFIX/bin/BcGUI2" "$PREFIX/bin/BcGUI2.orig"
cat > "$PREFIX/bin/BcGUI2" << 'EOF'
#!/bin/bash
abs_dirname() {
  local cwd="$(pwd)"
  local path="$1"
  while [ -n "$path" ]; do
    cd "${path%/*}"
    local name="${path##*/}"
    path="$(readlink "$name" || true)"
  done
  pwd -P
  cd "$cwd"
}
if [ "x${1}x" != "xx" ] && [ "x${2}x" = "xx" ]; then
    echo "usage: BcGUI2 pcx_file pcg_file [-icnd icnd_file] [-ocnd ocnd_file]"
    exit 1
fi
script_dir="$(abs_dirname "$0")"
if [ -f /usr/share/java/jogl2.jar ] && [ -f /usr/share/java/gluegen2-rt.jar ]; then
  JOGL_CP="/usr/share/java/gluegen2-rt.jar:/usr/share/java/jogl2.jar"
  JOGL_JNI="-Djava.library.path=/usr/lib/jni"
else
  JOGL_CP="${script_dir}/BcGUI2.lib/jogl2.3.2/gluegen-rt.jar:${script_dir}/BcGUI2.lib/jogl2.3.2/jogl-all.jar"
  JOGL_JNI=""
fi
exec java -Xmx1000M \
  --add-exports java.desktop/sun.awt=ALL-UNNAMED \
  --add-opens java.desktop/sun.awt=ALL-UNNAMED \
  ${JOGL_JNI} \
  -cp "${JOGL_CP}:${script_dir}/BcGUI2.lib/vecmath.jar:${script_dir}/BcGUI2.lib/BcGUI.jar" \
  jp.ac.u_tokyo.t.q.adventure.mpcGui.Main "$@"
EOF
chmod 755 "$PREFIX/bin/BcGUI2"
```

### 6.10 `ADVENTURE_POSTtool` (`AdvPOSTtool-1.1` — CLI + Offline Only)
- **Known pitfall:** Pass `CC="gcc $C_COMPAT"` and `MPICC="mpicc $C_COMPAT"` instead of overriding `CFLAGS` so `$(PKG_CFLAGS)` (`advsys-config --cflags`) is preserved. Skip `src/vis` (obsolete GTK2/GtkGLExt GUI).
```bash
cd "$BASE/src/AdvPOSTtool-1.1/AdvPOSTtool-1.1"
mkdir -p ./bin
make -C src/util ADV_HOME="$PREFIX" CC="gcc $C_COMPAT" MPICC="mpicc $C_COMPAT"
make -C src/util ADV_HOME="$PREFIX" install
make -C src/vis/offline ADV_HOME="$PREFIX" CC="gcc $C_COMPAT"
make -C src/vis/offline ADV_HOME="$PREFIX" install
cp -f ./bin/* "$PREFIX/bin/"
mkdir -p "$PREFIX/doc/AdvPOSTtool"
cp -f ./doc/* ./README ./README.*JP ./copyright ./ChangeLog "$PREFIX/doc/AdvPOSTtool/" 2>/dev/null || true
```

---

## 7. Step 6 — Shell Environment & Recommended Stdlib Helper Scripts

### 7.1 Shell Environment (`$BASE/scripts/env.sh`)
```bash
cat > "$BASE/scripts/env.sh" << 'EOF'
#!/usr/bin/env bash
export ADVSYSD="$HOME/ADVENTURE"
case ":$PATH:" in *":$ADVSYSD/bin:"*) ;; *) export PATH="$ADVSYSD/bin:$PATH" ;; esac
case ":${LD_LIBRARY_PATH:-}:" in *":$ADVSYSD/lib:"*) ;; *) export LD_LIBRARY_PATH="$ADVSYSD/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}" ;; esac
EOF
chmod +x "$BASE/scripts/env.sh"
grep -Fq "$BASE/scripts/env.sh" ~/.bashrc || printf '\n[ -f "%s" ] && source "%s"\n' "$BASE/scripts/env.sh" "$BASE/scripts/env.sh" >> ~/.bashrc
source "$BASE/scripts/env.sh"
```

### 7.2 Useful Python 3 Stdlib Helpers (Optional — Create or Copy Over)
All three helpers use **Python 3 standard library only** (no `pip`, no `venv`):
1. **`scripts/gmsh2advmsh.py`**: Converts Gmsh v2 ASCII 3D linear tetrahedral `.msh` (`gmsh model.stl -3 -format msh2 ...`) into ADVENTURE `.msh` format (`<n_tets>`, 0-based 4-node lines, `<n_nodes>`, `x y z` lines). Needed for Tier 2 Pipeline B.
2. **`scripts/stl2pch.py`** (symlinked as `$PREFIX/bin/stl2pch`): Converts binary or ASCII `.stl` directly to ADVENTURE `.pch` (with vertex welding, degenerate triangle removal, signed-volume orientation check, and `--flip`) so you can feed STL geometries straight into `ckpatch` + `advtmesh9p`/`advtmesh9m`.
3. **`scripts/calc_cfl.py`**: Acoustic mesh sizing & transient CFL calculator (`f_max` → max element size `h`, and `.msh` edge inspection → safe `--dt` for `advsound-p -ns --lc`).

---

## 8. Step 7 — 3-Tier Verification Suite

Run all three tiers and record metrics in `$BASE/tests/verification_report.md`:

### Tier 1 — Modular Component Checks
- **MPI C99 Complex:** Compile & run a 4-rank `MPI_Allreduce` using `double _Complex` and `MPI_C_DOUBLE_COMPLEX`.
- **Companion Tools:** Headless `gmsh` (`.msh` v2, `.stl`, `.vtk`), `meshlab` (`ldd` check), ParaView `pvbatch` VTK read check.
- **`AdvIO`:** Verify `advcat` and `advinfo` *(do NOT compile `DocIO/doctest.c`; it requires legacy CORBA/ORBit `orb/orbit.h`)*.
- **Legacy Modules:** Test `advcad` (`test_1.gm3d`), `ADVENTURE_TriPatch` (`adv_mat_sample01.igs`), `ckpatch`, `PcmMerge -version`, `hddmmrg2csv`, `offline_test01`, `hddmmrg -h`, and headless `xvfb-run -a timeout -k 2 4 BcGUI2` (confirm `INFO: init view3D`). *(Always pass `-k 2` to `timeout` so Xvfb does not hang on SIGTERM.)*

### Tier 2 — End-to-End Integration Pipelines
1. **Pipeline A1 — Official `AHLV100` Steady-State (12-step legacy chain):**
   `advcad` → `advtmesh9p` (×2) → `advtmesh9m` → `msh2pch` / `msh2pcm` → `makefem_sound` → `mkbc4snd` → `advcat` → `mpirun -np 2 adventure_metis -difn 1 AHLV100.adv AHLV100 200` → `mpirun -np 2 advsound-p AHLV100` → `hddmmrg VelocityPotential_adv AHLV100` → `vp2sp AHLV100 VelocityPotential_adv SoundPressure_adv` → `dat2vtk AHLV100 SoundPressure_adv -m1` → ParaView `pvbatch`.
   *(Also verify `advsound-s` single-rank solver on a 1-part decomposition.)*
2. **Pipeline A2 — Official `AHLV100` Transient (Non-Steady):**
   ```bash
   mpirun -np 2 advsound-p -memlimit 0 -ns --lc --out-interval 50 --dt 0.000001 --step 300 AHLV100
   nonsteady_dat2vtk AHLV100 VelocityPotential_adv 300 50 -m1
   nonsteady_vp2sp AHLV100 VelocityPotential_adv SoundPressure_adv 300 50 0.000001 -m1
   ```
   Compare frames `49, 99, 149, 199` against `sample_data/AHLV100_VP_dat/` and `sample_data/AHLV100_SP_dat/`.
   *(Running 2 extra `+50` intervals to step `300` gives `nonsteady_vp2sp`'s 5-point 4th-order central difference stencil full interior support on frames `149` and `199`.)*
3. **Pipeline B — Modern `STL` → Gmsh → `ADVENTURE_Sound` → ParaView:**
   `room.stl` → `gmsh -3 -format msh2` → `gmsh2advmsh.py` → `msh2pch` → inspect `*_8.fgr` face-group centroids → `makefem_sound` / `mkbc4snd` / `advcat` → `mpirun -np 4 adventure_metis -difn 1 room.adv room 4` → `mpirun -np 4 advsound-p room` → `hddmmrg` → `vp2sp` → `dat2vtk` → ParaView `pvbatch`.

### Tier 3 — Analytical Physics & Reference Pass Criteria
| Check | Target Pass Criterion |
| :--- | :--- |
| Steady-state `AHLV100` `VelocityPotential_adv.dat` vs. official `sample_data/` (26,927 nodes) | Bit-for-bit match (`rel_L2_err = 0.000e+00`) |
| Transient `AHLV100` `VP` & `SP` frames `49, 99, 149, 199` vs. official `sample_data/` | Exact match (`rel_L2_err < 1e-12`; typically `<= 1e-50`) |
| Pure anechoic 1D plane wave (`Z = ρc = 445.9 + 0i`, `f = 500 Hz`, `c = 343 m/s`) | `mean|p| ≈ 6.242 Pa` (`< 0.1%` amplitude error, `< 0.5%` complex plane-wave error) |
| Modern `STL` → Gmsh → 4-rank MPI plane wave | `mean|p| ≈ 6.24 Pa` (`< 1%` error, `< 1%` uniformity) |

---

## 9. Operational Gotchas & Final Cleanup

| Gotcha | Fail-Safe Rule |
| :--- | :--- |
| **`vp2sp` / `nonsteady_vp2sp` CLI arguments** | `vp2sp` v1.2 takes **3** args (`Model VP_name SP_name`); `nonsteady_vp2sp` takes **7** args (`Model VP_name SP_name Total_step interval dt -m1|-m2`). |
| **Face-group renumbering after re-meshing** | Re-meshing (`advtmesh9m` or Gmsh) can renumber face groups in `*_8.fgr`. Always check group centroids (or inspect `.pcm`/`.pcg` in `BcGUI2`) before writing `.cnd` / `bc.cnd`. |
| **Subdomain size in `adventure_metis`** | Keep ~100–300+ tetrahedra per subdomain so every subdomain has interior nodes; too many subdomains on a small mesh triggers `ADVLAS_Error: this matrix type is not supported-14! (-1)`. |
| **Transient `--dt` CFL stability** | Always match `--dt` to mesh edge size (`dt = 1e-6 s` is stable for `h ≈ 12 mm`; `dt = 1e-5 s` diverges). |
| **Solver binary selection** | Use **`advsound-p`** for multi-core MPI runs and **`advsound-s`** for single-core runs. |
| **Post-install security cleanup** | Always revoke temporary passwordless `sudo`: `sudo rm -f /etc/sudoers.d/99-antigravity-install`. |
