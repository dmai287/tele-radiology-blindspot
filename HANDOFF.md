# Handoff: ICOIN 2027 camera-ready (4 Dec 2026)

## State
- `main.pdf` is the final camera-ready: 6 pages, US Letter, official IEEE conference template (IEEEtran V1.8b,
  conference mode), no page numbers, copyright line, links or bookmarks; fonts are Type 1 and TrueType only.
- `main`, `origin/main` and branch `camera-ready-real-case-fig4` are at `9bde2c4` (real-case Fig. 4, re-laid-out and
  muted architecture figure). Not yet committed (4 Dec): the font fix (Type 42 in `generate_fig1_redrawn.py` and
  `generate_fig2.py`) and Fig. 1(a) rebuilt from the real Fig. 4 pair (`generate_fig6_case.py` now also writes
  `figures/fig1_real_ref.png` and `fig1_real_recon.png`; numbers and caption corrected, item 9 of
  `CAMERA_READY_CHANGES.md`), with the regenerated figure files, `main.tex`, `main.pdf`, `README.md`, `LESSON.md`
  and `HANDOFF.md`.
- Untracked and deliberately not committed (public repo): the three review-report `.docx` files and
  `build_strict_review_docx.py`, `build_v2_review_docx.py`, `create_review_docx.py`.

## Still to do (deadline 4 Dec 2026)
1. IEEE PDF eXpress, conference ID **72679X**: upload `main.pdf` (or the LaTeX zip) and get the certified PDF.
2. IEEE copyright form (eCF) from the paper's page in EDAS.
3. Registration of at least one author at the full rate.
4. Upload the PDF eXpress-certified PDF as the final manuscript in EDAS.
Details and links: `CAMERA_READY_CHANGES.md`, section 5.

## Open issues outside this repo
- Paper 2 (`Causal Safety Audit - Paper 2/manuscript/csa_paper2_v2.tex`) still uses the synthetic fig3 to fig6
  (fig5 shows VarNet, MoDL and PromptMR numbers with no data behind them). They need the same treatment as here.
- The unused synthetic figures (`fig3_svd_residual_roc`, `fig4_cho_decision_landscape`,
  `fig5_safety_heatmaps_dashboard`, `fig6_qualitative_case_study`) and the old synthetic crops
  (`ref_stroke_crop.png`, `recon_erased_crop.png`) are still in `figures/`; nothing references them.
- Fig. 1 (b) and (c) are analytical illustrations (the singular-value curves in (c) are idealised exponentials),
  as their caption says; they are not measurements.

## Rebuild
`README.md`, sections 6 and 7: figure scripts, then `latexmk -pdf main.tex`.
