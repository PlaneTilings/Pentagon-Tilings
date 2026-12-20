# Tilings of the Plane by Congruent Pentagons

Companion files for the paper *Tilings of the Plane by Congruent Pentagons*. The family labels follow Table 1. Choose a file below according to what you want to do.

| Download | Contents | How to open |
| --- | --- | --- |
| [Classification data (PDF)](Pentagon_Classification_Data.pdf) | Linked classification tables and the geometric proof for the final subdomain | Open in a PDF reader. |
| [Offline results browser (ZIP)](https://github.com/PlaneTilings/Pentagon-Tilings/raw/refs/heads/main/Pentagon_Classification_Web.zip) | Searchable results, CSV tables and exact parameters for the 25 representatives | Extract all files and open `index.html` in a browser. |
| [Pentagon moduli (HTML)](https://github.com/PlaneTilings/Pentagon-Tilings/raw/refs/heads/main/Pentagons_Moduli.html) | Interactive diagrams of fundamental domains and tori | Download the HTML file and open it locally. |
| [Concave Pentagon AVC Workbench (ZIP)](https://github.com/PlaneTilings/Pentagon-Tilings/releases/download/v1.0.0/Concave_Pentagon_AVC_Workbench.zip) | Python and C++ source code, input data, proof records, verification tools and solver | Extract the entire archive. See the instructions below. |

**For computation, download the workbench from [Releases](https://github.com/PlaneTilings/Pentagon-Tilings/releases).** It contains all required project files. GitHub's automatic source archives contain the repository files only.

## Run the workbench

Open a terminal in the extracted `Concave_Pentagon_AVC_Workbench` directory. Keep the subdirectories and the embedded supply engine archive intact.

| Task | Requirements |
| --- | --- |
| Read the results offline | A modern browser. Open `index.html` directly. |
| Inspect a branch in the local interface | Python 3.10 or later. On Windows, run `Start_Workbench.bat`. On Linux or macOS, run `python3 -B start_auto.py`. Stop the server with Ctrl+C. |
| Run basic checks | Python 3.10 or later, standard library only. |
| Verify all proof records or run the solver | Linux or WSL on Windows, Python, NumPy, SciPy, SymPy, a C++17 compiler with `__int128` support, and SageMath with `pplpy`. |
| Regenerate the angle catalogue | A C++ compiler and the GMP development libraries, including `gmpxx.h`. |

### Basic checks

On Windows, substitute `py -3` for `python3` if needed.

```sh
python3 -B check_balance.py
python3 -B check_avc_rank.py
python3 -B check_catalogue.py
python3 -B -m unittest test_avc_rank
```

### Full computation environment

The computation was tested on Ubuntu 22.04 under WSL with G++ 11.2, GMP 6, Python 3.11, SageMath 10.4, NumPy 1.26.4, SciPy 1.17.1, SymPy 1.14.0 and pplpy 0.8.10.

For example, on Ubuntu with Conda available, install the compiler and GMP, then create an isolated environment with the mathematical libraries.

```sh
sudo apt-get update
sudo apt-get install g++ libgmp-dev
conda create -n pentagon-avc --override-channels -c conda-forge \
  python=3.11 sagelib=10.4 numpy=1.26.4 scipy=1.17.1 sympy=1.14.0 pplpy=0.8.10
conda activate pentagon-avc
g++ --version
sage -python -c "import sage.all as s, ppl, numpy, scipy, sympy; print(s.version())"
```

If necessary, set `CXX` to the C++ compiler and `AVC_SAGE` to the SageMath executable. Run all commands below from the workbench directory with the environment active.

### Verify the published computation

Use a writable copy. Verification updates the status files in the corresponding output directories.

```sh
python3 -B full_sweep.py --out results/full --verify --workers 4
python3 -B -m fusion.check_refinement --folder results/full --workers 4
python3 -B -m fusion.supplementary --workers 4
python3 -B automatic.py stage3 --input results/full/fusion_input.json.xz --out results/stage3 --verify --workers 4
python3 -B automatic.py stage4 --input results/stage3/stage3.json.xz --out results/stage4 --verify --workers 2
```

The catalogue contains 6,481 anglewise vertex combination (AVC) classes. After two filters, 2,377 classes and 541 weak orders of side lengths give **1,285,957 branches**. In the published computation, stage 3 processes 1,071 subdomains. Stage 4 excludes the last one, with retained class R = 164 and weak order O = 25. See page 97 of the PDF.

### Recompute in new directories

The first command regenerates and checks the angle catalogue. The sweep reads the verified retained catalogue. Choose new or empty output directories for each run.

```sh
python3 -B -m catalogue --fresh
python3 -B full_sweep.py --out sweep --workers 4
python3 -B automatic.py stage3 --input sweep/fusion_input.json.xz --out joint --workers 4
python3 -B automatic.py stage4 --input joint/stage3.json.xz --out final --workers 2
```

The default sweep uses the supplementary proof library included in the workbench. Add `--fresh-only` to the sweep command to search without those deductions. Time limits can change the number of branches passed to later stages. A timeout leaves a case open. Inspect `final/summary.json` for `open_groups` and `open_leaves`. Both are zero in the published computation.

## 中文使用说明

只浏览分类结果时，下载上方的网页压缩包，完整解压后打开 `index.html` 即可。交互图可单独下载 HTML 文件，用浏览器打开。

复核证明或重新计算时，请从 [Releases](https://github.com/PlaneTilings/Pentagon-Tilings/releases) 下载完整工作台。查询界面和基础检查需要 Python 3.10 或更高版本。完整计算建议使用 Linux 或 Windows 的 WSL，按上文安装 G++、GMP、SageMath 及数值计算库。所有命令都在解压后的工作台根目录运行。

核对论文数据请按 **Verify the published computation** 执行。在新目录重新求解请按 **Recompute in new directories** 执行。各步计数可能随计算时间上限而变化。论文所附计算的最终未决组数和未决子域数均为 0。
