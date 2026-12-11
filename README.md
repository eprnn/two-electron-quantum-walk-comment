# What the two-electron quantum walk measures: fit-weighting sensitivity, model misfit, and exact-fiber bounds

Erno Pirinen · 11 December 2026 · v1.0.0 · Preprint, not peer reviewed  
[ORCID 0009-0006-7538-4661](https://orcid.org/0009-0006-7538-4661)

The deposited fitting routine for a two-electron quantum walk raises an error before evaluating the model. A minimal repair gives a reproducible lower-cost local least-squares solution on the 88-point grid at an entangled-component weight of 0.2134, compared with the deposited parameter value of 0.18. A Poisson fit accounting for counting statistics and enforcing exchange symmetry gives 0.1280 (0.1223 on the 89-point grid). The corresponding projected-state negativity on the 88-point fits changes from 0.0820 to 0.0405. All 12 driven scans favor a nonzero model weight in the nested counting fit, but this preference is not a calibrated significance.

The refitted maps miss the measured histograms by 0.045–0.058 in total variation, several times counting noise. For the frozen exact 89-point model reference at the deposited parameters, states reproducing the modeled histograms have minimum negativity approximately 0.0632996 and reach at least 0.5140739. These are exact-model bounds, not experimental bounds. The deposited plotting routine reconstructs a different model matrix from the Schmidt-diagonal mixture described in the preprint: their purities are 0.03364 and 0.6184 respectively. The directly computed negativity of the plotted reconstruction is 0.2064, a model value rather than an experimental entanglement certificate. The reported “less than 7%” is neither an experimental upper nor lower bound from the data; model-independent exclusion of separable states remains open.

The published journal Methods were unavailable to the authors of this technical analysis; it examines the public preprint, public journal statements and deposited code and data. No human specialist has verified the analysis, and it has not undergone external peer review. The reported exact-model examples and exclusion radii are not experimental entanglement certificates, and no global fit minimum or maximum over the modeled measurement fiber is claimed.

## Files

- [quantum-walk-comment.pdf](quantum-walk-comment.pdf) — five-page preprint.
- [paper-source.zip](paper-source.zip) — editable LaTeX source, figures, build recipe and pinned build inputs.
- [two-electron-quantum-walk-companion-v1.0.0.tar.gz](two-electron-quantum-walk-companion-v1.0.0.tar.gz) — numerical source, data, certificates, figures, replay scripts, data attribution and contribution record.
- [SHA256SUMS](SHA256SUMS) — SHA-256 checksums of the three files.

Venues: [GitHub release v1.0.0](https://github.com/eprnn/two-electron-quantum-walk-comment/releases/tag/v1.0.0) · [Zenodo edition DOI](https://doi.org/10.5281/zenodo.25073774).

After downloading all four files into the same directory, run `sha256sum -c SHA256SUMS` there. The source archive contains its own README with pinned build instructions; the companion archive contains its own README with replay instructions, data attribution and scope of the reproducibility checks.

## Authorship, AI contributions and verification

Erno Pirinen directed the research and set the verification standards. Models from OpenAI, Anthropic and Google performed derivations, numerical tests, reviews and drafting. See the manuscript’s Authorship, AI contributions and verification section and the companion’s CONTRIBUTIONS.md for precise roles and independent-verification scope.
