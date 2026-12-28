# Auslander's conjecture in dimension eight

Qian Peng and Peiwei Wu · December 28, 2026  
Correspondence to [Qian Peng](mailto:qianpeng@student.unimelb.edu.au)

[Manuscript](main.pdf) · [LaTeX source](main.tex) · [Exact finite checks](verify.py) · [Checksums](SHA256SUMS.txt)

The manuscript gives a proof of virtual polycyclicity for affine crystallographic groups in dimensions at most eight. The action is on all of real affine space, with no restriction on the semisimple Levi factors of the affine Zariski closure.

## Reading the paper

- Theorem 1.3 reduces a hypothetical counterexample in dimension eight to a central cyclic extension of an affine crystallographic group in dimension seven. Proposition 3.2 treats the possibility that the cyclic generator acts by a shear.
- Table 1 lists the effective tangent modules under the strict symmetric-space inequality. The 22 entries of size eight allow all triangular orders. Sections 4–9 handle the orbit and shear arguments. Section 14 proves the lattice criterion used for the final two entries.
- Theorem 1.2 supplies the dimension-seven result. Section 10 treats the split six with a line. Sections 11–13 give the exterior-volume and degree arguments for the two split sevens.
- Section 15 assembles the implications. The proofs use published structural and rigidity results. References to recent research manuscripts acknowledge related work and methods. No theorem from an unrefereed recent preprint is assumed.

## Reproduction

Run the following commands in this directory. The bibliography is embedded in `main.tex`. Tectonic may fetch TeX packages on the first build. The Python checks require only the standard library and the adjacent LaTeX source.

```sh
python3 -I -B verify.py
tectonic main.tex
```

To check the distributed files before rebuilding, run `shasum -a 256 -c SHA256SUMS.txt`. The manifest covers the six other files, including the hidden Zenodo metadata. A fresh PDF may differ in creation metadata.

## What the checks establish

The program enumerates multisets from the real block data and compares the modules, dimensions and argument references with all 47 printed entries of Table 1. For effective dimensions 4 through 8 it obtains 1, 3, 4, 17 and 22 entries. A separate auxiliary calculation groups some real forms and uses the weaker condition `d >= 8` before the strict test. Its counts of 16 and 29 refer to those compressed lists.

The remaining checks include small Weyl products, rational examples of the two conjugation formulas, the cyclic change of coordinates, scalar cancellation, the split-six singular term, flag signs, exterior powers, height paths and class-three logarithms. Additional matrix examples test alternative block eliminations and show why a single large boost needs separate treatment.

The real-form classification is an input to the enumeration. Finite examples do not establish existence or density of group elements, estimates for arbitrary words, nondivergence, or the homological and degree arguments. These steps require mathematical review of the proofs.

