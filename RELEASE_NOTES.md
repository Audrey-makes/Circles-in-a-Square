# December 31, 2026 — new generator and 14,753 packings

**Submitted to Packomania on December 30, 2026; acceptance pending.**

This release contains **14,753 packings: 9,753 exceed the strongest externally sourced comparison score checked by more than 0.000001, and 5,000 have no comparison score in the sources checked**. Compared with the checked Packomania table and my December 1 submission, the same files represent 5,000 improvements and 9,753 additional counts. [Detailed breakdown](RESULTS.md).

My research collection now covers every count from **N1 to N15000**, with 9,802 material leads among the 10,000 benchmarked counts. This release includes 9,753 of those leads; 49 retained leads were not resubmitted. The README illustrates the improvement at **N1251**, where the radius sum increased by **0.013100762** between the December 1 and December 30 submissions.

I built a different generator using **Claude Opus 5.6**, drawing on the earlier Astra-assisted work and its experimental lessons:

- **Better boundary construction:** Build and refine arrangements near the square's sides, where an efficient interior pattern can fit poorly.
- **More systematic reuse:** Combine useful regions from earlier packings and adapt them across counts, creating new starting structures when further refinement stalls.

Construction is followed by local refinement and independent verification. The collection combines multiple research runs and earlier results; it is not the output of one fresh run.

All exported files passed exact containment, non-overlap and radius-sum checks, plus the 3N-contact check at a strict gap below 3e-12. These checks establish feasibility, not optimality. Comparisons use saved December 27 external evidence, supplied score tables reviewed December 30, and Packomania's table checked December 30. Unavailable pending results and later publications are excluded.

Download all **four coordinate ZIPs** for the complete set; each opens independently. The text-and-tables ZIP includes scores and the verification script. Earlier datasets remain linked in the [README](README.md#published-datasets).

Thanks to Packomania and the contributors credited in the [acknowledgments](README.md#acknowledgments). This update added Jean-René Denoual's coordinate archives and compusophy's N200 packing to the research data bank. Soma Tomiki's published results and code informed the work, and the new generator uses code derived from his solver. Published scores from Ajet & Rajan Alimi also informed comparisons. Imported data retain their original attribution.

The historical December 1 submission ZIP is also attached: 5,029 packing files, identical to the preserved December 1 dataset. It is separate from the four new coordinate parts; do not merge it into the latest verification directory. The November 4 ZIP remains in its original release.
