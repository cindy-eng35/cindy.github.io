# BlueTrace V17 — final rubric audit (2026-11-30)

## Instructor's formal report requirements
- [x] **Introduction**: OS problem, motivation, objectives and research questions.
- [x] **Dataset**: official source links, provenance, schema and eight standardized fields, 187,963 records, 1,310 machines, missingness, observed time and data cleaning rules. Original B notebook images and three numbered data tables included.
- [x] **Methodology**: valid/paired data, record vs machine vs hourly units, CPU/memory metrics, thresholds, transparent processing workflow, scripts and assumptions.
- [x] **Results**: >=5 titled real charts/tables with captions and units: Figures 1–7, supplementary Figure 8, Dataset Tables 1–3, Task 3 mismatch table, and Task 4 300s transition Table 4. All images are directly embedded and the matching external assets are included.
- [x] **Discussion/OS implications**: quantified observations, connections to CPU load monitoring, memory working sets and scheduling/allocation investigation, plus clear limits (no scheduler events / latency / performance evidence).
- [x] **Conclusion**: team-level quantitative conclusions plus 34,165 / 185,982 (18.37%) valid 300-second CPU-category changes; website and report-integration takeaway for Member F.
- [x] **References & reproducibility**: official Alibaba links, repository URL, README, dependency file, A–E original scripts/notebooks where supplied, and dataset instructions.
- [x] 3 research questions, >=3 quantitative comparisons, clear group member contribution statement with names and student IDs.
- [x] F's personal contribution and final takeaway included on the last slide; full-group Conclusion is Slide 16.

## Specified final-slide revisions
- [x] Slide 9 / Figure 3: all **1,310 machine means** with distribution and boxplot, not the repeated 3-machine series (Figure 2).
- [x] Slide 11 / Task 3: mismatch counts low CPU/high memory **614 (0.327%)**, high CPU/low memory **0 (0.000%)**, over 187,962 valid pairs; <30 / >=70 % criteria.
- [x] Slide 12 / Task 4: heatmap Y-index is the position of sorted machine IDs, not rank of CPU usage.
- [x] Slide 13 / Task 4: why <20 / 20-<40 / >=40 tiers, hourly averages vs 300-second observations.
- [x] Slide 14 and website Discussion: explicit OS implications and what cannot be inferred.
- [x] Slide 16 and website Conclusion: 18.37% transition result and limits.
- [x] Slide 17 and website References: GitHub and reproducibility instructions with raw-source qualifications.
- [x] Slide 18: named contributions and F integration takeaway.

## Verified here
- [x] Static audit: 3 Dataset images and 8 Results images exactly equal their saved PNG/JPG source files after base64 decoding.
- [x] Local HTML navigation and references contain no missing local file path.
- [x] 1440px, 390px and 320px layout/headless-browser tests: no horizontal page overflow on all checked pages; Figures 1–7 loaded and mobile hamburger menu tested.
- [x] PPTX 18 slides: rendered; automated overflow test passed. Content matches website main figures/metrics.
- [x] Suggested speaking time: approx. **8min36sec** from speaker notes, including 80sec for Member F; must rehearse to verify actual timing.

## Still must be checked by the group before submission
- [ ] Upload **unzipped V17 folder contents**, not the .zip file itself, to the GitHub repository root; this chat does not publish the live site.
- [ ] Confirm https://cindy-eng35.github.io/ and https://github.com/cindy-eng35/cindy.github.io open for a signed-out visitor and all seven HTML pages and images work after deployment.
- [ ] Independently run complete A raw-data acquisition/preprocessing on an actual machine with the official source; this artifact includes member handoff outputs but the original public archive is separate.
- [ ] Reproduce any environment-dependent Member E original Notebook / Member D Excel construction in the intended software, and check extracted figures against source workbook.
- [ ] Import the PPTX into Google Slides and verify fonts, screenshots, slide 9 charts, and all member names/IDs remained unchanged. Run 8–10-minute rehearsal and prepare technical Q&A.

These checks describe verified artifact content and local tests, **not** proof of live publication or that every third-party runtime has been reproduced.
