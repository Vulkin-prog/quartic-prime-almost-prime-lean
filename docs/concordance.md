# Source concordance

Brice Pouly, [Quartic Liouville signs in affine prime–almost-prime families](https://doi.org/10.5281/zenodo.25165479). The statement headings and source locations refer to the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) Zenodo release. This index pairs the printed headings with TeX environments in input order. It includes 11 entries. Labels, when shown, are taken from the statement. A heading may introduce an external input, a conditional statement or a result proved in the paper. The index records their locations without assigning proof status.

Page numbers count PDF pages starting at one. File paths are relative to the root of the source ZIP. [The machine-readable index](statements.json) includes full paths and SHA-256 digests of the inclusive line spans, with LF line endings and no final newline. The `refs` field lists explicit LaTeX cross-references in the statement only. It does not describe the proof dependencies.

## `Quartic_Liouville_signs_in_affine_prime_almost_prime_families.pdf`


### `proof.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Theorem 1.1 | 2 | 121–129 | `th:signs` |
| Theorem 1.2 | 3 | 156–171 | `th:count` |
| Lemma 2.1 | 5 | 228–234 | `lem:period` |
| Corollary 2.2 | 6 | 268–270 | `cor:words` |
| Lemma 3.1 | 6 | 301–303 | `lem:end` |
| Lemma 3.2 | 7 | 336–344 | `lem:bv` |
| Proposition 4.1 | 9 | 401–409 | `prop:sw` |
| Proposition 4.2 | 10 | 459–465 | `Variable switched coefficient` |
| Theorem 7.1 | 17 | 757–781 | `th:profiles` |
| Corollary 8.1 | 20 | 907–909 | `cor:add` |

### `variable.tex`

| Statement | PDF page | TeX lines | Heading or label |
|---|---:|---:|---|
| Proposition 9.1 | 21 | 31–39 | `prop:variable` |

## Reproduce the source check

Run `python3 scripts/check_sources.py` from the project root, or supply a directory containing the original ZIP and PDF files as its argument. It checks every artifact against [the pinned release](source.json), reads the TeX in memory and verifies the span digests. This is a source-integrity check. Correct interpretation of every statement still requires reading the paper.
