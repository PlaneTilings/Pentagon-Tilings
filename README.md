# Pentagon Tilings v2.0

This software accompanies *Tilings of the Plane by Congruent Pentagons* [1]. It classifies simple pentagons that tile the Euclidean plane by congruent copies. All side lengths are positive, no angle equals π, and reflections are allowed. The classification assumes no periodicity of the tiling.

Up to similarity and dihedral relabelling, every such tile belongs to one of **25 families**. Six families have only convex members, nine have both convex and concave members, and ten have only concave members.

| Pentagon | AVC classes | Retained classes | Initial branches | Excluded | Covered | Open |
|---|---:|---:|---:|---:|---:|---:|
| Convex | 371 | 281 | 152,021 | 149,991 | 2,030 | 0 |
| Concave | 6,481 | 2,377 | 1,285,957 | 1,203,393 | 82,564 | 0 |

Each initial branch pairs a retained anglewise vertex combination (AVC) class with one weak order of the side lengths. An excluded branch admits no tiling. A branch is covered if every tileable member belongs to a listed family. A covered branch may be empty.

## Downloads

- [Clean Workbench](https://github.com/PlaneTilings/Pentagon-Tilings/releases/download/v2.0.0/Pentagon_Tilings_v2.0_Clean_Workbench.zip) contains the source code, mathematical inputs, dependency lists and verification tools.
- [Complete Workbench](https://github.com/PlaneTilings/Pentagon-Tilings/releases/download/v2.0.0/Pentagon_Tilings_v2.0_Complete_Workbench.zip) also includes the proof certificates, classification tables, PDF appendices and offline results browser. Open `index.html` to browse the results.

Both distributions include `Pentagons_Moduli.html` for exploring the shape parameters and periodic tilings of all 25 families.

## Mathematical method

### 1. AVC Enumeration

The angle equations of the vertex types of positive frequency determine the AVC class of a tiling by compatibility closure. The program adapts Rao’s enumeration method [2] to list the possible classes up to cyclic relabelling and reversal [1, Section 2].

### 2. Weak Orders and Local Balance

The adjacent-angle conditions identify classes covered by the first family. For each remaining class, the program examines all 541 weak orders of the five side lengths. It tests far-end compatibility, corner balance, family membership, closure and simplicity. It then checks the contact and tile-state balances. A drop in the rank of the surviving angle equations rules out the prescribed AVC class [1, Sections 2.5–4.2].

### 3. Joint Supply–Demand and Geometry Screening

Each tile supplies one corner of each label and two endpoints per side. To test a list of side-length equalities, the program excludes every contact that requires one of them. If the remaining contacts cannot satisfy the balance constraints, every tiling on the branch must satisfy at least one equality on the list. On each resulting parameter domain, closure and simplicity may rule out further contacts. The program then rechecks the balances [1, Sections 3 and 4.2].

### 4. Exact Verification of Remaining Parameter Domains

The program checks the remaining domains, including admissible boundary cases, by exact arithmetic. Exclusion requires a proof of impossibility. Coverage requires a proof of family membership for every tileable shape in the domain. The periodic constructions are verified separately [1, Sections 4.4, 5 and 7].

## Installation and reproduction

Extract the entire archive and leave `supply/pack2_engine.zip` in place. The calculation requires Linux x86-64 and the package builds specified in `cc.explicit` and `solver.explicit`. With micromamba installed, run the following commands in Bash from the extracted directory.

```sh
eval "$(micromamba shell hook --shell bash)"
export PT_ENV="$HOME/.local/pentagon-tilings-2"
micromamba create -y -p "$PT_ENV/cc" --file cc.explicit
micromamba create -y -p "$PT_ENV/solver" --file solver.explicit
micromamba activate "$PT_ENV/solver"
export CXX="$PT_ENV/cc/bin/x86_64-conda-linux-gnu-g++"
export RAO_GMP_PREFIX="$PT_ENV/cc"
export PATH="$PT_ENV/cc/bin:$PATH"
export LD_LIBRARY_PATH="$PT_ENV/cc/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

### Fresh calculation and independent verification

Use a new or empty output directory.

```sh
python -B pentagons.py --case all --out new-run --workers 4
python -B verify_computation.py --case all --out new-run --workers 4
```

Use `--case convex` or `--case concave` for a single classification. To resume an interrupted calculation, add `--resume` to the first command and retain the same output directory. PDF export requires pdfLaTeX.

To open the interactive workbench with the new results, run

```sh
PENTAGON_OUTPUT="$PWD/new-run" python -B start_auto.py
```

### Verification of the Complete Workbench

```sh
python -B verify_computation.py --basic
python -B verify_computation.py --workers 4
```

The basic checks require Python 3.10 or later and the standard library. Full verification uses the calculation environment above to reconstruct the local models and check the algebraic and geometric certificates. Exit code 2 indicates unresolved domains.

## References

1. Yixi Liao, Zhicheng Lin, Yixin Sun and Erxiao Wang. *Tilings of the Plane by Congruent Pentagons*.
2. Michaël Rao. [*Exhaustive search of convex pentagons which tile the plane*](https://arxiv.org/abs/1708.00274). arXiv:1708.00274 (2017).
