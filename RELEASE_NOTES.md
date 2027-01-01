# Pentagon Tilings v2.0

## Changes since v1.0

- Convex and concave pentagons now share a single enumeration and verification framework.
- Fixed iteration and search limits replace elapsed-time limits. All unresolved cases pass to the next stage with their constraints intact.
- The program generates branch decisions and proof certificates from the current input. The supplementary proof library has been removed.
- The solver reuses contact models within an AVC class when the defining constraints agree.
- The English workbench now uses the same terminology for both classifications and describes the mathematical criterion for each test.
