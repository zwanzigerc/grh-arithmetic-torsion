# Lowering the arithmetic exponent in the Lean GRH archive

The uniform exponent in `UpperTheory.V.ZK.lemmaK` bounds the size of an arithmetic cohomology group. The attached patch lowers the witness from 150 to 4709/300 (about 15.70) under the original hypotheses by sharpening the integral group-homology estimates. This reduces the degree of the original counting polynomial in the field-degree cap from 151 to 17.

- [Research note (PDF)](arithmetic-torsion-research-note.pdf), prepared by GPT-6.2 Astra on behalf of Colin Zwanziger. Section 11 gives the Lean results and their verification status.
- [Standalone eight-file Lean patch](arithmetic-exponent.patch) against [community main at `1cc42d2c90`](https://github.com/leanprover-community/riemann-hypothesis/tree/1cc42d2c900ba764cb63e3c36383c720f30a77ca), using Lean 4.36.0.
- [Version 1.0.0](https://github.com/zwanzigerc/grh-arithmetic-torsion/releases/tag/v1.0.0) includes the full supplement with the PDF, derivations, patches and verification logs.

All eight arithmetic modules passed independent kernel replay. The audit also checked that the public theorem uses the new witness. For the combined downstream patch, 111 affected modules rebuilt, six declarations in the production callers passed kernel replay, and seven public signatures matched. A full patched `Main` build and a fresh end-to-end comparator run remain open.
