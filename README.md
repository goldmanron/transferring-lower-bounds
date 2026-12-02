# Transferring algebraic circuit lower bounds to the average case and the Boolean cube

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24699162.svg)](https://doi.org/10.5281/zenodo.24699162)

**Ron Goldman**, December 2026

- Paper: [paper.pdf](paper.pdf) (10 pages)
- LaTeX source: [paper.tex](paper.tex) (compiles with `pdflatex paper.tex`, run twice)

## Abstract

A lower bound for arithmetic circuits that compute a polynomial f does not bound circuits that only agree with f on a set of points. We show that it does in two settings: agreement on a fraction of the points of a large enough extension field, and agreement on the Boolean cube when f is set-multilinear on d rows and the output degree of the circuit is close to d.

For the first, given a prime p, a rate α and a degree cap d, a short procedure finds the least k₀ such that over every 𝔽_{p^k}, k ≥ k₀, a circuit of degree at most d that agrees with f on an α fraction of the points computes f. With the bound claimed in a 2026 preprint, this gives average-case bounds for the Hamiltonian cycle polynomial and the permanent.

For the cube, three steps are proved with no hypothesis. Agreement on the points with at most one 1 per row fixes the set-multilinear part of the multilinearized output. An excess degree e costs a factor nᵉ. Extracting the set-multilinear part costs a factor 3ᵈ.

We apply this to the state-sum lower bounds claimed in a second 2026 preprint. Neither preprint has been refereed. If they hold, grids, binary trees and trees keep their bounds for circuits, ABPs and formulas that agree with them on the cube at output degree d plus a lower-order excess. Over 𝔽₂ this gives a language in ⊕P that needs size n^Ω((log n)^{1/12}) for circuits of its least possible output degree.

We also prove a limit: at output degree d+|E| every state sum has a circuit of linear size that agrees with it on these points.

## Status

Preprint, not peer reviewed. The size bounds for the Hamiltonian cycle polynomial and the permanent, the cube bounds for state sums and the ⊕P application are conditional on lower bounds claimed in two unrefereed 2026 preprints; the paper states which results are conditional. The ⊕P result is not a Boolean circuit lower bound. AI assistance is disclosed in the Acknowledgments.

## Versions

- Current: short version (10 pages), 2 December 2026. It adds the extension-field section to the 8-page file published as Zenodo v3.
- The first version (19 pages) is at the tag [v1.0](https://github.com/goldmanron/transferring-lower-bounds/tree/v1.0).

## Citation

Ron Goldman. *Transferring algebraic circuit lower bounds to the average case and the Boolean cube*. Preprint, 2026. Zenodo, doi:[10.5281/zenodo.24699162](https://doi.org/10.5281/zenodo.24699162).

This DOI always points to the latest version; see also [CITATION.cff](CITATION.cff).
