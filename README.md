# One Padé sequence for two limits

[Read the research draft](catalan.pdf) · [LaTeX source](catalan.tex)

For $F(z)=\sum_{k\ge0}z^k/(2k+1)^2$, let $R_n$ be its Padé approximant of type $(n-1,n)$ at zero evaluated at $-1$, with $R_0=0$.

The draft derives simultaneous convergence to Catalan’s constant $G$ over the reals and to the Kubota–Leopoldt value $\zeta_2(2)$ over the 2-adic numbers. With $T_n$ the Chebyshev polynomial of the first kind, the error estimates are

$$
0 < G-R_n\le G/T_n(3)^2,\qquad
v_2(\zeta_2(2)-R_n)=2v_2(n!)+v_2(n+1)-1.
$$

The proof uses orthogonal polynomials and a congruence modulo four for normalized Cauchy permanents.

## Status

AI-assisted research draft, pending independent review. No claim of priority is made. The irrationality of the 2-adic limit is known. Whether the real Catalan constant is irrational remains unresolved by this argument.

## Build

Run `pdflatex catalan.tex` twice for cross-references.
