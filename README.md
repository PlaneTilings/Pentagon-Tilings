# Tilings of the Plane by Congruent Pentagons

Companion files for the paper *Tilings of the Plane by Congruent Pentagons*. The family labels follow Table 1. Choose a file below according to what you want to do.

| Download | Contents | How to open |
| --- | --- | --- |
| [Classification data (PDF)](Pentagon_Classification_Data.pdf) | Linked classification tables and the geometric proof for the final subdomain | Open in a PDF reader. |
| [Offline results browser (ZIP)](https://github.com/PlaneTilings/Pentagon-Tilings/raw/refs/heads/main/Pentagon_Classification_Web.zip) | Searchable results, CSV tables and exact parameters for the 25 representatives | Extract all files and open `index.html` in a browser. |
| [Pentagon moduli (HTML)](https://github.com/PlaneTilings/Pentagon-Tilings/raw/refs/heads/main/Pentagons_Moduli.html) | Interactive diagrams of fundamental domains and tori | Download the HTML file and open it locally. |
| [Concave Pentagon AVC Workbench (ZIP)](https://github.com/PlaneTilings/Pentagon-Tilings/releases/download/v1.0.1/Concave_Pentagon_AVC_Workbench.zip) | Python and C++ source code, input data, proof records, verification tools and solver | Extract the entire archive. See the instructions below. |

**For computation, download the workbench from [Releases](https://github.com/PlaneTilings/Pentagon-Tilings/releases).** It contains all required project files. GitHub's automatic source archives contain the repository files only.

## Run the workbench

Open a terminal in the extracted `Concave_Pentagon_AVC_Workbench` directory. Keep the subdirectories and the embedded supply engine archive intact.

| Task | Requirements |
| --- | --- |
| Read the results offline | A modern browser. Open `index.html` directly. |
| Inspect a branch in the local interface | Python 3.10 or later. On Windows, run `Start_Workbench.bat`. On Linux or macOS, run `python3 -B start_auto.py`. Stop the server with Ctrl+C. |
| Run basic checks | Python 3.10 or later, standard library only. |
| Verify all proof records or run the solver | Linux or WSL on Windows, Python, NumPy, SciPy, SymPy, a C++17 compiler with `__int128` support, GMP development libraries and SageMath with `pplpy`. |
| Regenerate the angle catalogue | A C++ compiler and the GMP development libraries, including `gmpxx.h`. |

### Basic checks

On Windows, substitute `py -3` for `python3` if needed.

```sh
python3 -B verify_computation.py --basic
```

This checks the recorded ranks and balances, the family equations in Table 1, four periodic constructions and the final geometric certificate. It also runs the regression tests. See `FAMILY_PROOFS.md` and `R390_O169.md` inside the workbench for the mathematical arguments.

### Full computation environment

The computation was tested on Ubuntu 22.04 under WSL with G++ 11, GMP 6, Python 3.11, SageMath 10.4, NumPy 1.26.4, SciPy 1.17.1, SymPy 1.14.0 and pplpy 0.8.10.

For example, on Ubuntu with Conda available, install the compiler and GMP, then create an isolated environment with the mathematical libraries.

```sh
sudo apt-get update
sudo apt-get install g++ libgmp-dev
conda create -n pentagon-avc --override-channels -c conda-forge \
  python=3.11 sagelib=10.4 numpy=1.26.4 scipy=1.17.1 sympy=1.14.0 pplpy=0.8.10
conda activate pentagon-avc
g++ --version
command -v Singular
sage -python -c "import sage.all as s, ppl, numpy, scipy, sympy; print(s.version())"
```

If necessary, set `CXX` to the C++ compiler and `AVC_SAGE` to the SageMath executable. Run all commands below from the workbench directory with the environment active.

### Verify the published computation

Use a writable copy. Verification updates the status files in the corresponding output directories.

```sh
python3 -B verify_computation.py --workers 4
```

The command regenerates the angle catalogue, checks the sweep and all subdivision and supplementary proofs, and replays stages 3 and 4 with SageMath. Each stage checks its input against the preceding records. Verification stops if a required check fails. See the workbench README for individual commands.

The catalogue contains 6,481 anglewise vertex combination (AVC) classes. After two filters, 2,377 classes and 541 weak orders of side lengths give **1,285,957 branches**. In the published computation, stage 3 processes 1,071 subdomains. Stage 4 excludes the last one, with retained class R = 164 and weak order O = 25. See page 97 of the PDF.

### Recompute in new directories

The first command regenerates and checks the angle catalogue. The sweep reads the verified retained catalogue. Choose new or empty output directories for each run.

```sh
python3 -B -m catalogue --fresh
python3 -B full_sweep.py --out sweep --workers 4
python3 -B automatic.py stage3 --input sweep/fusion_input.json.xz --out joint --workers 4
python3 -B automatic.py stage4 --input joint/stage3.json.xz --out final --workers 2
```

Keep all files within each output directory together. The default sweep verifies the supplementary proof library included in the workbench. A local subdivision outside the library must be verified before the program can forward a smaller domain. Add `--fresh-only` to the sweep command to search without those deductions. Time limits can change the number of branches passed to later stages. A timeout leaves a case open. Inspect `final/summary.json` for `open_groups` and `open_leaves`. Both are zero in the published computation.

For a research packet supplied separately, run `automatic.py` with `--standalone`. The result covers only the supplied domains.
