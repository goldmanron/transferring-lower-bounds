# Transferring algebraic circuit lower bounds to the average case and the Boolean cube

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24699162.svg)](https://doi.org/10.5281/zenodo.24699162)

**Ron Goldman**, December 2026

- Paper: [paper.pdf](paper.pdf) (9 pages)
- LaTeX source: [paper.tex](paper.tex) (compiles with `pdflatex paper.tex`, run twice)

## Abstract

A lower bound for circuits that compute a polynomial f does not bound circuits that only agree with f on a set of points. We show that it does over large enough extension fields at a degree cap, with a procedure for the least extension degree, and on the Boolean cube for set-multilinear f at output degree close to its degree, by three unconditional steps. With bounds claimed in two unrefereed 2026 preprints, this gives average-case bounds for the Hamiltonian cycle polynomial and the permanent, cube bounds for state sums, and a language in ⊕P that needs size n^Ω((log n)^{1/12}) at its least output degree over 𝔽₂.

The author proposes (Conjecture 3.8, Open problem 3.9) that sampling through a projection from a VNP family with a concrete bound carries that bound to a VNP-complete polynomial for circuits of every degree, over every field, and proposes this transfer, with the balanced-cut tensors of OpenAI's Hamiltonian-cycle preprint, as a route to a randomized polynomial-time algorithm for GapMCSP for arithmetic circuits over every field, given an evaluation oracle.

*This is a draft, posted to record this proposal; a revised version will follow.*

## Status

Draft preprint, not peer reviewed. The size bounds for the Hamiltonian cycle polynomial and the permanent, the cube bounds for state sums and the ⊕P application are conditional on lower bounds claimed in two unrefereed 2026 preprints; the paper states which results are conditional. The ⊕P result is not a Boolean circuit lower bound. Conjecture 3.8 and Open problem 3.9 are the author's proposal and are not proved. AI assistance is disclosed in the Acknowledgments.

## Versions

- Current: draft (9 pages), 2 December 2026. It adds Conjecture 3.8 and Open problem 3.9, and treats circuits only, with formulas as a special case.
- The first version (19 pages) is at the tag [v1.0](https://github.com/goldmanron/transferring-lower-bounds/tree/v1.0).

## Citation

Ron Goldman. *Transferring algebraic circuit lower bounds to the average case and the Boolean cube*. Preprint, 2026. Zenodo, doi:[10.5281/zenodo.24699162](https://doi.org/10.5281/zenodo.24699162).

This DOI always points to the latest version; see also [CITATION.cff](CITATION.cff).
