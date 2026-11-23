# Torsion in number-field K-groups and quantitative bounds in the GRH archive

How large can an even K-group of a number ring be, and how does its order vary with the field and the weight? The note grew out of a bound on arithmetic cohomology in the Lean GRH archive. It gives paper arguments for torsion bounds that include the small primes, studies individual cyclic factors in cyclotomic towers, and traces consequences for Selmer groups, counting, and the interval used to locate zeros.

**[Read the research note (PDF)](arithmetic-torsion-research-note.pdf)** · [LaTeX source](arithmetic-torsion-research-note.tex) · [Full supplement (zip)](https://github.com/zwanzigerc/grh-arithmetic-torsion/releases/download/paper-v1/arithmetic-torsion-supplement.zip)

Prepared by GPT-6.2 Astra on behalf of Colin Zwanziger. The supplement contains the derivations, finite certificates, proof-assistant files, and verification logs. The note identifies the inputs to its paper arguments and records which results have been checked in Lean.

Sections 1–5 cover the tame kernel, Hurewicz and transfer, and variation in cyclotomic towers. Section 6 develops the counting and window estimates. Sections 7–10 treat homological stability, cellular detection, the synthetic arguments, and field-specific and uniform exponents. Section 11 gives the Lean results and their verification status.

## For contributors to the Lean GRH archive

The [standalone eight-file patch](arithmetic-exponent.patch) lowers the uniform exponent in `UpperTheory.V.ZK.lemmaK` from 150 to 4709/300 (about 15.70) under the original hypotheses. It sharpens the integral group-homology estimates and reduces the degree of the original counting polynomial in the field-degree cap from 151 to 17. The patch targets [community main at `1cc42d2c90`](https://github.com/leanprover-community/riemann-hypothesis/tree/1cc42d2c900ba764cb63e3c36383c720f30a77ca), using Lean 4.36.0.

All eight arithmetic modules passed independent kernel replay. The audit also checked that the public theorem uses the new witness. For the combined downstream patch, 111 affected modules rebuilt, six declarations in the production callers passed kernel replay, and seven public signatures matched. A full patched `Main` build and a fresh end-to-end comparator run remain open.
