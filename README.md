# BlueTrace V17 — aligned site and presentation edition

## Instructor alignment
Follows **seven required PDF report areas**, organized into **ten instructor-example navigation topics** across seven responsive HTML pages:
1 Overview; 2 Research questions; 3 Dataset; 4 Methodology; 5 Results & figures; 6 Discussion; 7 What we learned; 8 Conclusion; 9 Reproduce; 10 References.

## Key fixes after V12 review
- Removed collapsed `<details>` so **all seven numbered figures display directly**, without any clicks.
- Removed stale text claiming CPU/Memory handoffs were missing.
- Added **Table 4** showing actual 300-second same-machine utilization-category transitions, with reproducible script and CSV. This addresses Topic 2 Task 4 transitions explicitly.
- Reordered What we learned before Conclusion; Reproduce before References.
- Added direct repo URL, documented reproduction caveats for team C/E source paths.
- All images are original PNG files or source-derived images; embedded in HTML for mobile reliability.

## Dataset and units
- Alibaba Cluster Trace 2017; 187,963 records, 1,310 machines, 11.92 hours.
- One CPU missing; all records retained. Valid CPU-memory pairs: 187,962.
- Task 4 thresholds: Low <20%, Mid 20–<40%, High ≥40%. This differs from Task 3 mismatch cutoffs.
- 185,982 same-machine 300-second adjacent valid pairs; 34,165 (18.37%) changed categories, 151,817 stable.
- E's figure 7 uses hourly-mean values; Table 4 uses individual consecutive observations. Do not confuse their units.

## Deployment
Upload the **contents of this folder** to the existing GitHub repository root, including all root HTML pages, `assets/`, `analysis/`, `data/`, `requirements.txt`, `.nojekyll`. Do not upload the ZIP by itself.

## Quick reproduction
```bash
python -m pip install -r requirements.txt
python analysis/member_e/compute_transitions.py --input data/cleaned_server_usage.csv --output analysis/member_e/transition_counts_300s.csv
python analysis/member_d/scripts/analyze_memory.py --input data/cleaned_server_usage.csv --output analysis/member_d/analysis_data.json
```
Member C now directly reads the shared CSV from repository root. For Member E original notebook, inspect the documented source path; the 300-second transition helper runs from root. A requires official raw files to reconstruct preprocessing.

## Final human review still needed
Verify the official dataset source/version, check analysis outputs on teammate systems, verify the recorded A–F names and student IDs, confirm accessible live URLs after deployment, and rehearse the 8–10 minute group talk. Do not claim every script was rerun unless the group actually reruns it.

## Group 8 — Project team and individual contributions

| Role | Member | Contribution |
|---|---|---|
| A | 沈育廷 (1120416) | Data Preprocessing; Source retrieval, data cleaning, standardized CSV preparation, validation and reproducible preprocessing scripts. |
| B | 黃筠喬 (1131223) | Dataset Exploration (Task 1); Schema and field definitions, dataset profiling, missing-value and data-quality reports, and representative records. |
| C | 趙婕宇 (1120302) | CPU Analysis (Task 2); CPU utilization distribution, time-series patterns, machine-level comparisons and technical interpretation. |
| D | 張芸淇 (1120304) | Memory Analysis (Task 3); Memory utilization distribution, CPU–memory correlation, scatter plots and analytical interpretation. |
| E | 施昀圻 (1140456) | Resource Imbalance (Task 4); CPU utilization categories, resource-imbalance heatmaps and scheduling or allocation implications. |
| F | 唐翊熏 (1131629) | Website & Report Integration; Responsive website development, figure and report integration, GitHub Pages preparation, presentation consolidation and supplementary 300-second category-transition analysis. |

The contribution table appears on `references.html#contributions`; the landing page lists the six members. Member F consolidated the site, report, figures and supplemental 300-second resource-transition table.


## V16 audit corrections (2026-11-29)
- Rebuilt data-URI image embeds from the corresponding unchanged PNG/JPG assets: 3 Dataset screenshots + 8 Results charts. V15 accidentally corrupted some embeds while adding student IDs.
- Member C's script now reads `data/cleaned_server_usage.csv` from the project root; Member E's notebook reads the same CSV when run from the project root.
- Run `python -B analysis/member_c/scripts/cpu_analysis.py` from the repository root; generated charts are under `analysis/member_c/outputs/member_C`.
- Member E original chart files and member handoff PNG assets remain unchanged. Online deployment, fully reproducing all notebooks, and group rehearsal still require checking.


## V17 report consistency update (2026-11-30)
- Website Figure 3 now uses all 1,310 per-machine CPU means: histogram **and** boxplot, with source in `analysis/member_c/outputs/member_C/cpu_machine_summary.csv` and integration notes under `analysis/member_f/README.md`. It no longer repeats Figure 2's three selected machines. Source-generated Figure 1 and Figure 2 are preserved.
- Task 3 Results includes 614 (0.327%) low-CPU/high-memory and 0 (0.000%) high-CPU/low-memory pairs (n=187,962; mismatch thresholds <30% and ≥70%).
- Task 4 heatmap caption explicitly distinguishes sorted row position from machine ID/ranking. Task 4 category chart documents hourly machine averages and <20%, 20–<40%, ≥40% group cutoffs; separate Table 4 uses exactly 300s observation pairs.
- Added OS implications evidence / OS connection / non-claim table in Discussion; 18.37% transition result remains explicitly included in Conclusion.
- Added an explicit Group F website and reproducibility takeaway at Conclusion. Updated C reproduction instructions.
- All 8 Results images and 3 Dataset evidence screenshots embed the exact underlying PNG/JPG bytes. Original C and E supplied PNGs remain unchanged (Figure 3 is a *new integration plot*, with prior integration plot archived).
- This website package can be uploaded to GitHub Pages; publication on the live URL remains a manual separate step.


### Website navigation (2026-12-04)

Results has one direct GitHub link for data/code, and all report pages include a discreet scroll-to-top button after scrolling. The analysis, figures, and site layout are unchanged.
