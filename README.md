# What the two-electron quantum walk measures: fit-weighting sensitivity, model misfit, and exact-fiber bounds

Erno Pirinen · 11 December 2026 · v1.0.1 · Preprint, not peer reviewed

[ORCID 0009-0006-7538-4661](https://orcid.org/0009-0006-7538-4661)

The deposited fitting routine for a two-electron quantum walk raises an error before evaluating the model. A minimal repair gives a reproducible lower-cost local least-squares solution on the 88-point grid at an entangled-component weight of 0.2134, compared with the deposited parameter value of 0.18. A Poisson fit accounting for counting statistics and enforcing exchange symmetry gives 0.1280 (0.1223 on the 89-point grid). The corresponding projected-state negativity on the 88-point fits changes from 0.0820 to 0.0405. All 12 driven scans favor a nonzero model weight in the nested counting fit, but this preference is not a calibrated significance.

The refitted maps miss the measured histograms by 0.045–0.058 in total variation, several times counting noise. For the frozen exact 89-point model reference at the deposited parameters, states reproducing the modeled histograms have minimum negativity approximately 0.0632996 and reach at least 0.5140739. These are exact-model bounds, not experimental bounds. The deposited plotting routine reconstructs a different model matrix from the Schmidt-diagonal mixture described in the preprint: their purities are 0.03364 and 0.6184 respectively. The directly computed negativity of the plotted reconstruction is 0.2064, a model value rather than an experimental entanglement certificate. The reported “less than 7%” is neither an experimental upper nor lower bound from the data; model-independent exclusion of separable states remains open.

The published journal Methods were unavailable to the authors of this technical analysis; it examines the public preprint, public journal statements and deposited code and data. No human specialist has verified the analysis, and it has not undergone external peer review. The reported exact-model examples and exclusion radii are not experimental entanglement certificates, and no global fit minimum or maximum over the modeled measurement fiber is claimed.

## Files

- [quantum-walk-comment.pdf](quantum-walk-comment.pdf) — eight-page preprint.
- [paper-source.zip](paper-source.zip) — editable LaTeX source, figures, build recipe and pinned build inputs.
- [two-electron-quantum-walk-companion-v1.0.0.tar.gz](two-electron-quantum-walk-companion-v1.0.0.tar.gz) — numerical source, data, certificates, figures, replay scripts, data attribution and contribution record.
- [SHA256SUMS](SHA256SUMS) — SHA-256 checksums of the three files.

[GitHub release v1.0.1](https://github.com/eprnn/two-electron-quantum-walk-comment/releases/tag/v1.0.1) · [Zenodo v1.0.1 edition](https://doi.org/10.5281/zenodo.25084520) · [Research site](https://ernopirinen.com/research/two-electron-quantum-walk-comment/)

The [v1.0.0 edition](https://doi.org/10.5281/zenodo.25073774) archives the original paper and the reproducibility companion cited in the revised manuscript. All editions share the [concept DOI](https://doi.org/10.5281/zenodo.25073773).

After downloading all four files into the same directory, run `sha256sum -c SHA256SUMS` there. The source archive contains its own README with pinned build instructions; the companion archive contains its own README with replay instructions, data attribution and scope of the reproducibility checks.

## AI Use Disclosure

**Responsible human author.** Erno Pirinen (ORCID 0009-0006-7538-4661) directed the research programme, set the scope and verification standards, and holds responsibility for the manuscript. The AI systems below performed the derivations and checks.

- **GPT-6.2 Sol (OpenAI):** Derived and interval-certified the exact-fiber identifiability, attained endpoint enclosures (0.06329961 and 0.51407392), fixed-population (0.00389) and population-tolerant (0.0022/0.001 and common 0.0015) PPT exclusion radii, unmodified deposited-code traceback, exact same-pool 8 × 8 coarsening, independent 88-grid minimally repaired repeat and β = γ counting refits (f = 0.21342, 0.12804), the explicit measured-population diagonal rival (0.0540/0.0506/0.0615), and compiled and clean-replayed the companion archive [4].
- **Claude Fable 5.2 (Anthropic):** Directed the investigation, audited the deposited code, and oversaw independent reference-negativity, multi-start 89-grid refit profile, and weighting-decomposition replays (its replays were run by directed helper agents on Anthropic Claude Opus 5.5, claude-opus-5-5, as recorded in [4]). Model ID claude-fable-5-2.
- **Gemini 4 Neon (Google):** Independently implemented and verified the 88-grid minimally repaired least-squares and Poisson profiles (≤ 4.2 × 10⁻¹⁷ on four test points), diagnosed the exchange-symmetry (β = γ) and unsymmetrized-model least-squares discrepancies, audited per-scan coupling drift across all 12 driven scans, independently verified the measured-population diagonal rival (≤ 5.2 × 10⁻⁸ discrepancy), ran the stratified 50-draw per-scan bootstrap, produced Fig. 1, and drafted the revised prose.
- **Claude Opus 5.5 (Anthropic):** Conducted an independent non-author verification from a fresh fetch of [3], re-deriving the reference negativity (0.0632996105, inside the certified interval), confirming the unmodified ValueError at line 1247 before any model evaluation, corroborating the least-squares versus counting weighting direction using fixed-nuisance f-profiles (without running the full multi-nuisance refit to 0.128), and independently recomputing the fixed-diagonal sector rank minors and augmented 207 × 207 normalization rank in 60- and 120-digit arbitrary-precision arithmetic (not outward interval arithmetic), matching all printed sector determinant digits and confirming rank 207 (with the distinct normalization-minor determinant magnitude reconciled in [4] as a different full-rank pivot row subset). Model ID claude-opus-5-5.
- **GPT-6.2 Astra (OpenAI):** Contributed scientific review (identifying the upper-bound scope of reported map residuals) and independent companion bounds on the measured maps [4].

Exact OpenAI and Google builds were unavailable. The manuscript’s AI Use Disclosure (pp. 7–8) gives the scope of independent verification. The versioned contribution record is included in the [v1.0.0 reproducibility companion](https://doi.org/10.5281/zenodo.25073774).
