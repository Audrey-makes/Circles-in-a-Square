# Circles in a Square

**Audrey Hillenbrand**  
University of Chicago Laboratory Schools High School

I study how to arrange circles of different sizes inside a square so that they do not overlap and the sum of their radii is as large as possible. [Packomania](https://www.packomania.com/csqv/csqv.html) maintains a table of the best known results for this problem.

My research collection covers **every circle count from N=1 to N=15,000**. In the December 30, 2026 comparison, **for 9,802 counts, my best packing exceeds the strongest externally sourced comparison score checked by more than 0.000001**—**98.02% of the 10,000 counts with an external benchmark**. For another **5,000 counts, no comparison score was found in the sources checked**; these are reported separately.

![Research collection: 9,802 material leads over externally sourced comparison scores, 198 counts without a material lead, and 5,000 unbenchmarked counts](assets/coverage_15000.png)

**Latest submission:** 14,753 packings, sent to Packomania on **December 30, 2026; acceptance pending**. The collection includes earlier results and external starting arrangements; this update publishes selected improvements and unbenchmarked results. [Downloads](#published-datasets) · [Detailed results](RESULTS.md).

## A visible improvement: 1,251 circles

The same circle count can support a better arrangement. My December 1 packing for **N=1,251** had a radius sum of **18.885372760**. The December 30 result reaches **18.898473521**, a gain of **0.013100762** in the same unit square.

The recorded construction combines useful boundary arrangements and then refines their fit. The changes near the sides are visible below. Colors represent circle radius, using the same scale in both panels.

![N1251: earlier submitted result (December 1) and new submitted result (December 30), colored by radius on a common scale](assets/N1251_before_after.png)

Both packings pass exact containment and non-overlap checks and the contact check described below. This comparison shows the improvement between submissions; it does not isolate the contribution of a single method. [Exact scores](data/N1251_EXAMPLE.csv).

## My research

I worked on this from September through December 2026, about six hours a week, alongside school.

I direct the research, choose the tests, and assess the evidence through a cycle of **research → hypothesis → test → analysis → revision**. My earlier work used Astra to help implement and run project code and analyze the outcomes. In December, I used **Claude Opus 5.6** to build a different generator, drawing on the project's earlier packings and experimental lessons.

The project also uses and adapts published solvers and external packing data, credited below. I distinguish gains over a starting arrangement from gains over my retained results and the strongest external benchmark checked. A promising starting score does not always lead to the best finished packing, so selected older and lower-scoring arrangements remain useful for further tests.

## How the new generator works

Earlier experiments showed that the starting structure can limit what further optimization achieves. The new generator puts more emphasis on constructing useful structures:

- **Better boundary construction:** Dense rows often fit efficiently inside the square but fit less well where they meet its sides. The generator builds and refines boundary arrangements together, aiming to reduce those losses and allow a larger total radius.
- **More systematic reuse:** A useful region in one packing can help another, even when their circle counts differ. The generator combines promising regions from earlier packings and adapts them across counts, providing new starting structures when further refinement stops producing gains.

These construction methods are followed by local refinement and independent checks of the resulting coordinates. The released collection combines multiple research runs, earlier results and supporting methods; it was not produced by one fresh run of the generator.

## An earlier experiment: choosing where to add circles

My earlier generator combined construction, donor insertion and deletion, split/merge edits, recovery and finishing. Its [full description remains in the December 1 snapshot](https://github.com/Audrey-makes/Circles-in-a-Square/blob/a22cbc4899bcd156b22d88b7274868be3963a08a/README.md#how-the-generator-works).

In one experiment, I noticed that adding two circles could look attractive when both required shrinking the same neighbor: that neighbor loses only the larger of the two cuts, rather than their sum. I tested a Zero-Shared menu that excluded these pairs, holding the donor, candidate sites, eight-start allowance, recovery and finishing fixed. At N=314 it improved the radius sum by 0.000287309 over the strongest control, but it lost at three of the other five counts. I kept it as an optional route. The experiment showed why an appealing local change needs a completed comparison before becoming a default.

## The problem

For a fixed number of circles, $N$, maximize

$$
S_N = \sum_{i=1}^{N} r_i,
$$

where $r_i$ is circle $i$'s radius. Every circle must fit inside the unit square, and no two circles may overlap. The objective is the **sum of radii**, not the covered area: shrinking some circles can be worthwhile if others grow by a greater total amount.

## Published datasets

| Dataset | Packings | Results at publication | Data |
|---|---:|---|---|
| December 31, 2026 — new generator | 14,753 | 9,753 leads over checked externally sourced comparison scores; 5,000 unbenchmarked counts | [Scores](data/RESULTS.csv) · [Verification](VERIFICATION_SUMMARY.json) · [Four coordinate ZIPs](https://github.com/Audrey-makes/Circles-in-a-Square/releases/tag/v2.0.0-2026-12-31) |
| December 1, 2026 | 5,029 | 4,894 material external leads; 135 counts absent from the checked Packomania table | [Preserved page](https://github.com/Audrey-makes/Circles-in-a-Square/tree/a22cbc4899bcd156b22d88b7274868be3963a08a) · [Scores](https://github.com/Audrey-makes/Circles-in-a-Square/blob/a22cbc4899bcd156b22d88b7274868be3963a08a/data/RESULTS.csv) · [Coordinates](https://github.com/Audrey-makes/Circles-in-a-Square/tree/a22cbc4899bcd156b22d88b7274868be3963a08a/packings) · [Submission ZIP](https://github.com/Audrey-makes/Circles-in-a-Square/releases/download/v2.0.0-2026-12-31/Audrey_Hillenbrand_csqv_2026-12-01.zip) |
| November 4, 2026 | 335 | 287 improvements over the November 1 table; 48 counts absent from it | [Original release](https://github.com/Audrey-makes/Circles-in-a-Square/releases/tag/v1.0.0-2026-11-04) |

Earlier datasets remain available at these fixed references. They overlap, so their totals should not be added together. The earlier submissions were sent November 4 and December 1. The latest submission was sent December 30, separate from the December 31 release date shown above.

## Understanding the results

The latest submission contains **5,000 improvements over the checked Packomania table and my December 1 submission, plus 9,753 additional counts**. “Additional” means absent from both those sources, not that the counts were never studied. The December 1 submission is a comparison baseline, regardless of whether it has been posted.

External comparisons answer a different question. Of the 14,753 submitted packings, **9,753 beat the strongest externally sourced comparison score checked** and **5,000 have no comparison score in the sources checked**. The collection's total of 9,802 leading counts includes 49 retained leads that were not resubmitted. A material lead exceeds the reference by more than 0.000001; that cutoff is my reporting convention.

Here, “unbenchmarked” means no comparison score was found in the sources checked. This range is N10001–15000. Of these, 4,998 are first-time submissions; N10001 and N10002 replace files from the December 1 submission.

Comparisons use the strongest of the saved December 27 external evidence, supplied score tables reviewed December 30, and Packomania's table checked December 30. Unavailable pending results and later publications are outside this comparison. [Full breakdown and largest leads](RESULTS.md) · [Exact scores and benchmarks](data/RESULTS.csv).

## Verify it yourself

In a fresh directory, extract this release's `GITHUB_TEXT_AND_TABLES_2026-12-31_v11.zip`. Create `packings/` and extract all four coordinate ZIPs into it. Then run:

```sh
python3 verify_pck.py --all
```

The checker uses the Python standard library. It reads stored decimals exactly, checks containment and non-overlap, and compares exact radius sums with `data/RESULTS.csv`. It separately reports contacts: each submitted packing has at least **3N circle-circle and circle-wall contacts**, counted at a strict gap below **3e-12**. The contact tolerance never permits overlap.

All 14,753 exported files passed these checks. They establish feasible arrangements, not global optimality or Packomania acceptance.

**Match each dataset before checking it:** the current `data/RESULTS.csv` describes the December 30 submission. Its coordinates are in the four release ZIPs. The repository’s [historical `packings/` folder](packings/README.md) contains the December 1 dataset and must be paired with its [preserved score table](https://github.com/Audrey-makes/Circles-in-a-Square/blob/a22cbc4899bcd156b22d88b7274868be3963a08a/data/RESULTS.csv).

## Acknowledgments

Packomania, maintained by Eckard Specht, provided benchmark tables and coordinates credited to its contributing record holders. Jason Liang's published packings and solvers, Lindell S. Cumes's results, and Willy Nilsson's published results and reconstruction material also informed the project's comparisons and starting geometries.

For this update, I added [Jean-René Denoual's public coordinate archives](https://github.com/Prev56/packomania-results), including the additional 408-packing batch, and [compusophy's N200 packing](https://github.com/compusophy/computehub/blob/main/docs/packings/csqv200.pck) to the research data bank. Imported packings retain their original attribution.

[Soma Tomiki's published results and code](https://github.com/s0ma0000/csqv-gemini-audit) informed the new work, and the new generator uses code derived from his solver. Published scores from Ajet & Rajan Alimi were also used as external comparisons where available; score-only references are distinguished from downloaded coordinates.

The earlier adaptive-jam branch used a project implementation derived from Arnold Castro's adaptive-box method. I thank these contributors for sharing their work. Their contributions remain distinct from my research direction, experiment choices and assessment.

## Data license

My contributions to the packing data and score tables are available under Creative Commons Attribution 4.0 (CC BY 4.0). Please credit Audrey Hillenbrand, Circles in a Square, and identify changes. Third-party rights and source credits remain applicable; see [LICENSE](LICENSE).
