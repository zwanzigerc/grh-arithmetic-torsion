# Torsion in number-field K-groups and quantitative bounds in the GRH archive

## A conceptual answer to Matt Greenberg’s question

**[Three characters and a quartic bound (PDF)](greenberg-notes/three-characters-revised.pdf)** · [LaTeX source](greenberg-notes/three-characters-revised.tex) · [All Greenberg notes](greenberg-notes/)

[Greenberg asked](https://rh-polymath.zulipchat.com/#narrow/channel/658376-Human-written-links-of-interest/topic/a.20blog.20post.20by.20Frank.20Calegari/near/644383743) how much of the original Alpöge–Claude argument one needs to obtain a polynomial bound by studying deformations of a reducible Galois representation. The note derives

$$
\log \lvert K_{4m}(\mathbb Z)\rvert \ll m^4 \qquad (m\ge 1).
$$

**How can traces bound a Selmer group when its classes leave every trace unchanged?** Over $\mathbb Q(\sqrt{-3})$, each class appears below the diagonal in a deformation of $\varepsilon_\ell^{2m}\oplus 1\oplus\varepsilon_\ell^{-2m}$. Solving the linearized equations at the split point modulo every power of $\ell$ bounds the length of the strict Selmer group. Maximal minors of the equations compare this bound with the sum of the depths of trace congruences with rigid characteristic-zero representations.

One Frobenius, at the prime above 2, works for every relevant $\ell$. The fourth power comes from multiplying the $O(m^3)$ dimension of a space of definite unitary forms by an $O(m)$ bound on the logarithmic size of each Hecke factor.

This is a paper argument. Section 8 identifies the inputs from the original proof, including pro-modularity, automorphy and rigidity. The [graded intersection audit](greenberg-notes/graded-intersection-audit.pdf) explains why the integral deformation problem admits a shorter proof.

## The November research note

How large can an even K-group of a number ring be, and how does its order vary with the field and the weight? The note grew out of a bound on arithmetic cohomology in the Lean GRH archive. It gives paper arguments for torsion bounds that include the small primes, studies individual cyclic factors in cyclotomic towers, and traces consequences for Selmer groups, counting, and the interval used to locate zeros.

**[Read the research note (PDF)](arithmetic-torsion-research-note.pdf)** · [LaTeX source](arithmetic-torsion-research-note.tex) · [Full supplement (zip)](https://github.com/zwanzigerc/grh-arithmetic-torsion/releases/download/paper-v1/arithmetic-torsion-supplement.zip)

Prepared by GPT-6.2 Astra on behalf of Colin Zwanziger. The supplement contains the derivations, finite certificates, proof-assistant files, and verification logs. The note identifies the inputs to its paper arguments and records which results have been checked in Lean.

Sections 1–5 cover the tame kernel, Hurewicz and transfer, and variation in cyclotomic towers. Section 6 develops the counting and window estimates. Sections 7–10 treat homological stability, cellular detection, the synthetic arguments, and field-specific and uniform exponents. Section 11 gives the Lean results and their verification status.

## For contributors to the Lean GRH archive

The [standalone eight-file patch](arithmetic-exponent.patch) lowers the uniform exponent in `UpperTheory.V.ZK.lemmaK` from 150 to 4709/300 (about 15.70) under the original hypotheses. It sharpens the integral group-homology estimates and reduces the degree of the original counting polynomial in the field-degree cap from 151 to 17. The patch targets [community main at `1cc42d2c90`](https://github.com/leanprover-community/riemann-hypothesis/tree/1cc42d2c900ba764cb63e3c36383c720f30a77ca), using Lean 4.36.0.

All eight arithmetic modules passed independent kernel replay. The audit also checked that the public theorem uses the new witness. For the combined downstream patch, 111 affected modules rebuilt, six declarations in the production callers passed kernel replay, and seven public signatures matched. A full patched `Main` build and a fresh end-to-end comparator run remain open.
