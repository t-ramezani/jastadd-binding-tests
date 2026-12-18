# Shortest Distinguishing Tests for Attribute Bindings in JastAdd Monitors

Research artifact by [Toktam Ramezanifarkhani](https://orcid.org/0000-0003-4123-4340) · Version 1.0.0

[Download ESM_2.zip](https://github.com/t-ramezani/jastadd-binding-tests/raw/refs/tags/v1.0.0/ESM_2.zip) · [Versioned release](https://github.com/t-ramezani/jastadd-binding-tests/releases/tag/v1.0.0) · [SHA-256 checksum](SHA256SUMS.txt)

Which test separates two candidate attribute bindings, and how short can that test be? This archive contains the code, proofs and observations used to study that question in two monitor families and in JastAdd projects. The ZIP is the complete Online Resource 2. Extract it into a fresh directory and open its README for the reproduction guide and the mapping from article sections to files.

## Quick check

With Python 3.11, run these commands from the extracted directory. They use the standard library and the archived results. They require no network access.

```sh
python -B verify_formal.py
python -B projects/verify_tables.py
python -B verification/reclassify.py
```

## Inside the archive

| Evidence | Where to start |
| --- | --- |
| Shortest distinguishing tests and graph guards | `FORMAL.md`, `workflow.py`, `graph.py` |
| Lean proofs for the mathematical models | `verification/README.md` |
| Java template checks and execution comparisons | `verification/bindings/README.md` |
| ExtendJ, JModelica and MetaDL experiments | `projects/README.md` |
| Historical fixes, project searches and follow-up | `history/`, `replication/`, `forward/` |
| Recorded observations and derived tables | `results/` |

The Lean proofs concern the mathematical models. Template matching and finite execution comparisons provide separate evidence about generated Java.

For the complete study, follow the archived README before starting `reproduce.py`. The full run downloads dependencies and runs third-party build scripts. Use an isolated build environment. The recorded setup used JDK 27 and Lean 4.15.0 for the monitor checks.

## Citation and reuse

Ramezanifarkhani, T. (2026). *Research artifact for Shortest Distinguishing Tests for Attribute Bindings in JastAdd Monitors* (Version 1.0.0) [Software and data]. [GitHub](https://github.com/t-ramezani/jastadd-binding-tests/releases/tag/v1.0.0).

The [license](LICENSE.txt) covers original software under MIT and original research data and documentation under CC BY 4.0. Third-party materials retain their respective terms.
