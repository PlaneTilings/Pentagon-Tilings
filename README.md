# Tilings of the Plane by Congruent Pentagons

This repository accompanies *Tilings of the Plane by Congruent Pentagons*. The family labels follow Table 1 of the paper.

| Download | What it contains | How to use it |
| --- | --- | --- |
| [Classification data (PDF)](Pentagon_Classification_Data.pdf) | 97 pages of linked classification tables and the geometric proof for the final subdomain | Open in a PDF reader. Follow the identifiers in the tables to move between entries. |
| [Offline results browser (ZIP)](https://github.com/PlaneTilings/Pentagon-Tilings/raw/refs/heads/main/Pentagon_Classification_Web.zip) | Searchable results, downloadable tables and exact parameters for 25 representative pentagons | Extract the entire ZIP and open `index.html` in a browser. |
| [Pentagon moduli (HTML)](https://github.com/PlaneTilings/Pentagon-Tilings/raw/refs/heads/main/Pentagons_Moduli.html) | Interactive tilings, fundamental domains, period ratios and tori for all 25 families | Download the single HTML file and open it locally. No installation is required. |
| [Concave Pentagon AVC Workbench (ZIP)](https://github.com/PlaneTilings/Pentagon-Tilings/releases/download/v1.0.0/Concave_Pentagon_AVC_Workbench.zip) | Python and C++ source, input data, proof records, verification tools and the solver | Extract the entire ZIP and follow [Run the workbench](#run-the-workbench). |

**For computation, download the named workbench ZIP from [Releases](https://github.com/PlaneTilings/Pentagon-Tilings/releases).** GitHub's automatic source archives contain the repository files only.

[Explore the figures](#explore-the-figures) · [Trace a branch](#trace-a-branch) · [Verify](#verify-the-published-computation) · [Recompute](#recompute-in-new-directories) · [File and directory guide](#file-and-directory-guide)

## Explore the figures

Open `Pentagons_Moduli.html`. The two panels show the new families from Figure 6. Select **All 25 families** to change either panel. Choose a preset or move a slider to vary the shape. **Fix domain** holds the marked fundamental domain fixed. **Table 7** opens the period formulas and **Derivations** explains the calculations. Drag the torus to rotate it. **Reset** restores the starting parameters for the selected families.

The 36 examples in Figure 2 illustrate the tilings. Table A.1 gives one representative unique to each family. These two selections can differ.

## Run the workbench

Run commands from the extracted `Concave_Pentagon_AVC_Workbench/` directory. Keep its subdirectories intact. The program reads and verifies `supply/pack2_engine.zip` directly. Leave that archive in place without repacking it.

| Task | Requirements and first step |
| --- | --- |
| Browse the published results | Open `index.html` in a modern browser. No Python installation is required. |
| Inspect branches or identify a pentagon | Use Python 3.10 or later. On Windows, run `Start_Workbench.bat`. On Linux or macOS, run `python3 -B start_auto.py`. |
| Run the basic checks | Python 3.10 or later with the standard library. See [Basic checks](#basic-checks). |
| Regenerate the angle catalogue | Python, a C++ compiler and GMP development libraries including `gmpxx.h`. |
| Verify all proof records or run the full solver | Use Linux or WSL on Windows with the [full computation environment](#full-computation-environment). |

The local interface opens in a browser. To choose the port, run `python3 -B start_auto.py --no-browser --port 8891` and open the address printed in the terminal. Stop the server with Ctrl+C in that terminal. Closing the browser tab alone leaves the server running.

### Trace a branch

The catalogue has 6,481 anglewise vertex combination (AVC) classes. After the two adjacent-angle tests, 2,377 retained classes paired with 541 weak orders of the side lengths give 1,285,957 initial branches.

| Identifier | Meaning | Range |
| --- | --- | --- |
| A | Class in the full catalogue | 1 to 6,481 |
| R | Retained class, called `group` in the results | 1 to 2,377 |
| O | Weak order of the five side lengths, called `rank` in the branch and leaf files | 0 to 540 |
| D | Parameter subdomain in Table 4 of the data PDF | 1 to 1,071 |

For example, follow **R = 164, O = 25** from the sweep to the final proof.

1. Start the local interface. Under **Full sweep**, choose **Inspect a branch** and enter group `164` and weak order `25`. This is class A = 383 with `l1 = l2 < l5 < l4 < l3`.
2. To inspect the same branch offline, open `g0164.csv` inside `results/full/branch_index.zip` and find the row with `rank = 25`. The status `O` means that the branch needs further tests.
3. Find group 164 and rank 25 in `results/stage3/leaves.csv`. The row is `OPEN`. In `results/stage4/leaves.csv`, the corresponding row is `EXCLUDED`.
4. Read page 97 of the data PDF for the geometric argument. The machine-readable certificate is in `results/stage4/proofs/g0164.json.gz`. Run `python3 -B check_final_geometry.py` to check the final certificate separately.

In the branch index, `E` means excluded, `K` means covered and `O` means open. A covered branch can be empty. Every tileable member of a covered branch belongs to a listed family. See `R390_O169.md` for an example.

### Basic checks

For the basic and individual Python checks on Windows, substitute `py -3` for `python3` if needed.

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

In the published run, 338 branches reach stage 3. Of their 1,071 subdomains, stage 3 excludes 1,047 and covers 23. Stage 4 excludes the last one. In `results/stage4/summary.json`, both `open_groups` and `open_leaves` are zero.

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

## File and directory guide

### Repository and release

The repository root contains this `README.md`, `Pentagon_Classification_Data.pdf`, `Pentagon_Classification_Web.zip` and `Pentagons_Moduli.html`. The full `Concave_Pentagon_AVC_Workbench.zip` is a separate release asset. The download table at the top explains each file.

### Offline results browser

The eight files below are present in both the offline ZIP and the workbench. Keep their relative paths so that the links in `index.html` work. Paths in the following sections are relative to the extracted folder.

| Path | Purpose |
| --- | --- |
| `index.html` | Start here to search and browse the results offline. |
| `Pentagon_Classification_Data.pdf` | Data appendix with links between classes, orders and subdomains. |
| `Pentagon_Classification_Tables.zip` | Seven CSV files for spreadsheet or programmatic analysis. |
| `Table_A1_Exact_Parameters.csv` | Exact inputs and rounded measurements for the 25 representatives in Table A.1. |
| `results/full/by_class.csv` | Counts by retained class and screening test. |
| `results/full/branch_index.zip` | One CSV per retained class, from `g0001.csv` to `g2377.csv`, each with 541 weak orders. |
| `results/stage3/leaves.csv` | Outcomes for the 1,071 parameter subdomains tested in stage 3. |
| `results/stage4/leaves.csv` | Outcome of the final geometric test. |

<details>
<summary>Inside Pentagon_Classification_Tables.zip</summary>

All seven files are under `tables/`. The numbered CSV tables follow the data PDF. The family labels follow the paper.

| File | Rows | Contents |
| --- | ---: | --- |
| `table-1-all-avc.csv` | 6,481 | Complete AVC catalogue and adjacent-angle test results. |
| `table-2-retained-avc.csv` | 2,377 | Retained classes with their full IDs and branch counts. |
| `order-key.csv` | 541 | Weak order IDs, length comparisons and the rank of each side. |
| `table-3-remaining-branches.csv` | 338 | Branches passed to stage 3 and their subdomain ranges. |
| `table-4-parameter-subdomains.csv` | 1,071 | Parameter restrictions, source paths and test outcomes. |
| `final-subdomain.csv` | 1 | Data for R = 164, O = 25, with stage 3 parent D = 202. |
| `Table_A1_Exact_Parameters.csv` | 25 | Angle branches, exact parameters, side ratios and rounded measurements. |

</details>

### Workbench

The workbench includes the offline browser and the following directories. Expand a section for the individual files. Repeated proof files are grouped by their naming pattern.

| Directory | Where to look |
| --- | --- |
| `catalogue/` | Angle enumeration, retained classes and the paper's family labels. |
| `data/` | Bundled mathematical input packets for stages 3 and 4. |
| `fresh_ui/` | Local browser interface and its user guide. |
| `supply/` | Supply constraints, family data, the embedded engine and supplementary proofs. |
| `fusion/` | Branch screening, subdivision, geometric tests and transfer between stages. |
| `autotrial/` | Automated search for exact contact proofs and their verification. |
| `trial/` | Mathematical routines for contact trees, edge pairing and variable angles. |
| `results/` | Published tables, proof certificates, summaries and verification records. |

<details>
<summary>Workbench root — documentation, launchers, checks and tests</summary>

The root also contains `index.html`, the data PDF, the tables ZIP and the Table A.1 CSV listed above.

| File | Purpose |
| --- | --- |
| `README.md` | Workbench instructions, screening counts, rank examples and individual verification commands. |
| `FAMILY_PROOFS.md` | Table 1 equations and the boundary and area arguments for periodic constructions. |
| `R390_O169.md` | Direct proof that no pentagon closes on this branch. |
| `Start_Workbench.bat`, `Start_Workbench.command` | Launch the local interface on Windows and macOS, respectively. |
| `start_auto.py` | Start the local server with Python. |
| `shape.py` | Test family membership from rational vertex coordinates. |
| `build_viewer.py` | Rebuild the offline results browser from the catalogue and tables. |
| `full_sweep.py` | Screen all retained classes against all weak orders. |
| `automatic.py` | Run or verify stages 3 and 4. |
| `verify_computation.py` | Run the basic checks or the full verification sequence. |
| `check_catalogue.py` | Check catalogue identifiers, geometric constructions and supporting proofs. |
| `check_families.py` | Check the direct and conditional equations of the families in Table 1. |
| `check_balance.py` | Verify corner-balance weights and ranks after contact screening. |
| `check_avc_rank.py` | Check stage 3 zero-frequency and rank exclusions. |
| `check_final_geometry.py` | Verify the final geometric certificate using exact arithmetic. |
| `test_avc_rank.py` | Test the rank criterion and the handling of allowed and prescribed classes. |
| `test_refinement_handoff.py` | Test which subdomains can pass from subdivision to stage 3. |
| `test_stage_links.py` | Test the links between input packets, proof records and result tables. |
| `test_verification.py` | Test proof checks and their response to invalid inputs. |

</details>

<details>
<summary>catalogue/, data/ and fresh_ui/ — input data and interface</summary>

```text
catalogue/
  __init__.py                   Read and check the two catalogue stages.
  __main__.py                   Run the catalogue command.
  all.txt.xz                    Compressed angle catalogue.
  cover.py                      Apply the two adjacent-angle tests.
  concave_branch_equations.csv  Family equations for the concave branches.
  paper_types.json              Map internal identifiers to Table 1.
  paper_types.py                Look up and display those labels.
  native/
    allgood.cpp                 Enumerate angle classes.
    ass.hpp                     Affine subspaces and their equations.
    cp.hpp                      Convex polytope operations.
    inter.hpp                   Interval operations.
    known.hpp                   Compare classes under changes of labels.
    u.hpp                       Shared types and rational arithmetic.
data/
  fusion_input.json.xz          Copy of the input to stage 3.
  stage3.json.xz                Copy of the input to stage 4.
fresh_ui/
  README.md                     Guide to branch searches and calculations.
  server.py                     Local HTTP server and calculation jobs.
  index.html                    Page served by the local server.
  app.js                        Interface controls and result displays.
  style.css                     Interface layout and styling.
```

For a linked verification, use the packets under `results/` beside the corresponding summaries and completion records. Start the calculation interface with `start_auto.py`. The root `index.html` is the offline viewer.

</details>

<details>
<summary>results/ — published outputs and proof records</summary>

In file patterns, `NNNN` is the four-digit retained class ID, padded with leading zeros. For example, `g0164` denotes R = 164. Only classes with records for a given test have files in that test's directory. The suffixes `.gz` and `.xz` indicate gzip and XZ compression.

```text
results/
  full/
    by_class.csv                  Counts for each retained class.
    branch_index.zip              Branches split into per-class CSVs.
    branches.csv.gz               Combined branch table.
    fusion_input.json.xz          Subdomains passed to stage 3.
    summary.json                  Totals by outcome and screening method.
    status.json                   Sweep progress and completion.
    verify_status.json            Sweep verification record.
    verify_refinement.json        Subdivision verification results.
    verify_supplementary.json     Supplementary proof checks.
    evidence/
      gNNNN.<digest>.json.gz      788 supporting records for subdivisions.
    refinement/
      gNNNN.json.gz               788 local subdivision records.
    supply/
      gNNNN.json.gz               1,016 supply records.
  stage3/
    groups.csv                    Outcomes by retained class.
    leaves.csv                    Outcomes by subdomain.
    avc_rank.csv                  Rank witnesses and missing vectors.
    attribution.json.xz           Attribution of stage 3 decisions.
    stage3.json.xz                Remaining domains passed to stage 4.
    summary.json                  Counts and packet digest.
    verify_status.json            Stage 3 verification record.
    proofs/
      gNNNN.json.gz               Proof records for 134 classes.
  stage4/
    groups.csv                    Final outcome by retained class.
    leaves.csv                    Final outcome by subdomain.
    status.json                   Calculation progress and completion.
    summary.json                  Final open counts and outcomes.
    verify_status.json            Stage 4 verification record.
    proofs/
      g0164.json.gz               Final certificate for R = 164, O = 25.
```

</details>

<details>
<summary>supply/ — support tests, embedded engine and supplementary proofs</summary>

```text
supply/
  __init__.py                 Family and supply calculations.
  catalog.json                Machine-readable catalogue of known branches.
  known.py                    Match angle and length constraints to families.
  host_solve.py               Search for feasible host-side configurations.
  host_check.py               Check host and half-vertex consistency.
  pack2_engine.zip            Embedded calculation engine.
  supplementary/
    index.json                Index of supplementary proofs.
    gNNNN.json.gz             Supplementary records for 280 classes.
```

The workbench checks the digest of `pack2_engine.zip`. Its 276 files form one internal dependency. The top-level modules handle angle cells, side relations, closure, supply tests, certificates and result storage. The nested directories serve the following roles.

| Directory inside the engine | Purpose |
| --- | --- |
| `pentagon_app/` | Batch input, exact geometry and known-family checks. |
| `pentagon_strong/` | Screening, contact constraints, refinement and verification. Its `proofs/` directory holds family and contact certificates. |
| `pentagon_web/` | Engine interface, atlas and supporting proof files under `assets/`. |
| `proofs/geometry/` | Closure, balance, crossing and projection arguments and certificates. |
| `tools/` | Catalogue construction, runtime checks and verification of external results. |

</details>

<details>
<summary>fusion/ — screening, geometry and verification modules</summary>

```text
fusion/
  inputs.py                  Read the input and enumerate the 541 orders.
  baseline.py                Build initial stage 3 domains from the catalogue.
  transport.py               Encode and read mathematical input packets.
  avc_rank.py                Test the rank of a prescribed AVC class.
  rank_screen.cpp            Screen vertex support for all weak orders.
  rank_screen_verify.cpp     Independently check the rank screen.
  rank_balance.cpp           Compute balance and rank tests.
  fast_balance.py            Check dual certificates for balance tests.
  early_geometry.py          Apply early exact geometric tests.
  filtered_engine.py         Apply supply tests after rank screening.
  exact_supply.py            Solve supply constraints by column generation.
  check_refinement.py        Verify subdivisions and their source domains.
  supplementary.py           Check supplementary proof records.
  selection.py               Select and combine tests for surviving domains.
  fixed_stage.py             Process fixed-angle domains in stage 3.
  variable_dispatch.py       Dispatch variable-angle calculations.
  polish.py                  Apply further geometry and host tests.
  finalize.py                Complete the stage 3 screening passes.
  fourth.py                  Search for proofs on the stage 4 input.
  identities.py              Apply closure identities for equal edges.
  host.py                    Combine host, local contact and supply tests.
  final_host.py              Test host complements for a fixed vertex catalogue.
  host_atoms.py              Encode endpoints of maximal overlaps.
  host_lp.py                 Build the host linear program.
  host_metric.py             Test metric constraints by elimination.
  host_verify.py             Verify the enumeration of offset cells.
  metric.py                  Check endpoint distances and frequencies.
  metric_independent.py      Independently verify support and overlap lengths.
  geometry.py                Test prototile and metric constraints.
  geometry_arcs.py           Check consistency at the two ends of a shared edge.
  geometry_audit.py          Reconstruct geometric and host implications.
  geometry_check.py          Replay fixed-angle certificates.
  geometry_contacts.py       Check pair incompatibilities and corner balance.
  geometry_flow.py           Test host endpoints on length partitions.
  geometry_pair_cells.py     Locate parameter cuts for crossings.
  geometry_real.py           Test a prototile at fixed rational angles.
  cone/
    __init__.py              Geometry tests for one-parameter angle families.
    atlas.py                 Assemble candidate placements and gaps.
    contact_chart.py         Represent local contacts symbolically.
    independent.py           Replay isolated-angle certificates.
    isolated.py              Project the length cone along an angle line.
    rays.py                  Test positive-dimensional length cones.
    root_fans.py             Test forced crossings at reflex vertices.
    root_sign.py             Determine signs at algebraic roots.
```

</details>

<details>
<summary>autotrial/ and trial/ — exact contact and angle calculations</summary>

```text
autotrial/
  __init__.py                Exact proof search and verification.
  domain.py                  Normalize a mathematical input domain.
  engine.py                  Run the contact proof search in SageMath.
  roots.py                   Select necessary reflex-vertex configurations.
  check_roots.py             Check integer counts and reconstruct the fans.
  arc_support.py             Prune inconsistent endpoint pairs.
  check_arcs.py              Independently check pair removals.
  closed_stars.py            Complete local arrangements of angular sectors.
  closed_check.py            Verify the allocation of sectors to gaps.
  coverage.py                Combine checked partitions of a length interval.
  cyclotomic_fan.py          Compute with exact cyclotomic coefficients.
  parametric.py              Extend obstructions over angle cells.
  algebraic_current.py       Restrict a projection to isolated closure roots.
  algebraic_pose.py          Test local configurations at algebraic roots.
  algebraic_verify.py        Independently check algebraic certificates.
trial/
  __init__.py                Mathematical routines used by the proof search.
  kernel/
    paired_edges.py          Apply closure tests for paired edges.
    contact/
      atlas_points.py        Locate known families on a length line.
      cyclic.py              Check cyclic arrangements and opposite endpoints.
      interval_trial.py      Extend contact trees over parameter intervals.
      replay.py              Independently replay contact trees.
      trial.py               Search local extensions at fixed angles.
    variable/
      angle_projection.py    Partition the angle range by polynomial signs.
      verify.py              Replay intervals and isolated angle cells.
```

</details>
