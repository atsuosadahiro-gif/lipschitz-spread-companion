# How many edges preserve the Lipschitz spread of a complete graph?

Atsuo Sadahiro · ORCID 0009-0007-0245-0426 · v1.0.0 · 29 December 2026

How sparse can a graph be while retaining the maximum variance allowed by all pairwise comparisons? The exact minimum approaches half of all pairs as the number of vertices grows.

Generative AI played the primary role in deriving the results, drafting the paper and developing the verification code. The author has reviewed and understood parts of the work. Independent verification is pending.

Copyright © 2026 Atsuo Sadahiro. The manuscript, source, verification code and data are licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).
https://creativecommons.org/licenses/by/4.0/


## Reproduce the finite part

Use a writable copy on 64-bit Linux with Python 3.10 or newer and GNU g++ supporting C++17 and __int128. No Python packages or network access are needed.

1. Run `sha256sum -c SHA256SUMS` in the distribution directory. Extract the source ZIP and enter the extracted directory.
2. Run `sh check.sh > local.txt` and check the exit status. Assertions must be enabled.
3. Run `diff -u expected.txt local.txt`. An empty diff means the summaries match.
4. Inspect large/audit.csv for the computed counts and eigenvalue bounds. The program also creates a local executable and intermediate results in large/.

The small directory contains 232 adjacency-mask certificates for orders 3–128. In graphs.json each hexadecimal row uses bit zero for vertex zero. counts.csv is checked by the program. The large directory contains one cyclic template for each order 129–4095. Each line of cert.txt lists the order followed by its bit string in increasing difference order. The verifier rebuilds the Fourier bounds from these bits. The signed integer tests implement the corrected inequality of Section 6. The proof for larger orders is analytic. The checks do not establish the analytic lemmas or priority.

## Typeset the manuscript

Run pdflatex twice on main.tex with a standard TeX Live installation. The supplied PDF has eleven pages.

## Additional checks

transitions.py reads small/counts.csv and the newly computed large/audit.csv. It recomputes both endpoint degrees from pair gaps and checks rational brackets for the first two-step example. It writes transitions.csv locally. margins.py uses rational inequalities for the tail bounds at 4096 and the spectral cutoff. The verification is internal. No independent referee review is implied.
