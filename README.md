# Transferring algebraic circuit lower bounds to the Boolean cube

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24699162.svg)](https://doi.org/10.5281/zenodo.24699162)

**Ron Goldman**, December 2026

- Paper: [paper.pdf](paper.pdf) (8 pages)
- LaTeX source: [paper.tex](paper.tex) (compiles with `pdflatex paper.tex`, run twice)

## Abstract

A lower bound for arithmetic circuits that compute a polynomial f does not bound circuits that only agree with f on the Boolean cube. We show that it does when f is set-multilinear on d rows and the output degree of the circuit is close to d.

Three steps are proved with no hypothesis. Agreement on the points with at most one 1 per row fixes the set-multilinear part of the multilinearized output. An excess degree e costs a factor nᵉ. Extracting the set-multilinear part costs a factor 3ᵈ.

We apply this to the state-sum lower bounds claimed in a 2026 preprint that has not been refereed. If they hold, grids, binary trees and trees keep their bounds for circuits, ABPs and formulas that agree with them on the cube at output degree d plus a lower-order excess. Over 𝔽₂ this gives a language in ⊕P that needs size n^Ω((log n)^{1/12}) for circuits of its least possible output degree.

We also prove a limit: at output degree d+|E| every state sum has a circuit of linear size that agrees with it on these points.

## Status

Preprint, not peer reviewed. The cube bounds for state sums and the ⊕P application are conditional on lower bounds claimed in an unrefereed 2026 preprint; the paper states which results are conditional. The ⊕P result is not a Boolean circuit lower bound. AI assistance is disclosed in the Acknowledgments.

## Versions

- Current: short version (8 pages), Zenodo v3, 2 December 2026.
- The first version (19 pages, *Transferring algebraic circuit lower bounds to the average case and the Boolean cube*) is at the tag [v1.0](https://github.com/goldmanron/transferring-lower-bounds/tree/v1.0).

## Citation

Ron Goldman. *Transferring algebraic circuit lower bounds to the Boolean cube*. Preprint, 2026. Zenodo, doi:[10.5281/zenodo.24699162](https://doi.org/10.5281/zenodo.24699162).

This DOI always points to the latest version; see also [CITATION.cff](CITATION.cff).
