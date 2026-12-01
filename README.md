# Circles in a Square

**Audrey Hillenbrand**  
University of Chicago Laboratory Schools High School

I study how to arrange circles of different sizes inside a square so that they do not overlap and the sum of their radii is as large as possible. This December 1, 2026 update contains **5,029 packings**: **4,894** exceed the strongest available external score checked for their circle count by more than **0.000001**, and **135** are counts absent from Packomania's table when checked that day. It adds 4,716 counts to the repository and improves the previously released files for 313 counts. This update was published on GitHub on December 1, 2026 and prepared for submission to Packomania.

The November 4 submission contained 335 packings: 287 improvements over Packomania's November 1 table and 48 counts absent from that table. Those historical results remain preserved in the original dated release. Counts newly included here are new to this repository, not claims that those counts have never been studied.

## Published datasets

| Version | Packings | Results at publication | Data |
|---|---:|---|---|
| **December 1, 2026 — current update** | **5,029** | 4,894 material leads over the strongest available external scores checked, plus 135 counts absent from the checked Packomania table | [Scores](data/RESULTS.csv) · [Coordinates](packings/) · [Research update](RELEASE_NOTES.md) |
| **November 4, 2026 — original release** | **335** | 287 improvements over Packomania's November 1 table, plus 48 counts absent from that table | [Original release and downloads](https://github.com/Audrey-makes/Circles-in-a-Square/releases/tag/v1.0.0-2026-11-04) · [Original coordinates](https://github.com/Audrey-makes/Circles-in-a-Square/tree/v1.0.0-2026-11-04/packings) |

The November files remain available unchanged. The December update improves 313 of those counts and adds 4,716 counts; the other 22 November counts remain in the original release. These datasets overlap, so their totals should not be added together.

## The problem

For a fixed number of circles, $N$, the objective is to maximize

$$
S_N = \sum_{i=1}^{N} r_i,
$$

where $r_i$ is the radius of circle $i$. Every circle must fit inside the unit square, and no two circles may overlap.

This differs from maximizing the area covered by the circles. A useful change can make some circles smaller while enlarging others by a greater total amount. Because the circles constrain one another, an improvement in one part of the square may require adjustments elsewhere. Many arrangements resist further improvement even when a better arrangement exists.

![Current packing examples for N234, N314 and N1024](assets/packing_examples.svg)

## My research

I worked on this from September to November 2026, about six hours a week, alongside school.

I use a repeated cycle of **research → hypothesis → test → analysis → revision**. I study the problem, identify questions, design comparisons, assess the results, and use what I learn to guide the next experiments.

I direct the research, choose the tests, and assess the evidence. I use Astra, an OpenAI ChatGPT model, to help implement and run project code and analyze the outcomes. Related AI-assisted project work, including work with Claude, also contributed constructions and refinements. The project uses and adapts published solvers, credited below; not every published arrangement was independently discovered by the native generator.

One important lesson is that improving a starting arrangement does not necessarily improve the best known result. I distinguish gains over an experiment's starting point from gains over my retained results and the published benchmark.

## One experiment: choosing where to add circles

I noticed that adding two circles could look especially attractive when both required shrinking the same neighbor: that neighbor loses only the larger of the two required cuts, rather than their sum. This immediate advantage did not reliably predict which arrangement would finish best. I tested a Zero-Shared menu that excluded these pairs, holding the donor packing, candidate-site pool, eight-start allowance, recovery and finishing procedures fixed against the original menus. At N=314, the completed comparison improved the radius sum by 0.000287309 over the strongest control, but the same top-eight policy lost at three of the other five counts. I therefore retained this idea as an additional route alongside the original routes, preserving their results rather than imposing the restriction on every start.

## How the generator works

The generator is a program that creates candidate arrangements and searches for improvements. It took shape through the experiments I selected and evaluated; Astra helped implement the project code, alongside the published tools credited below. It has five main parts:

1. **Construct starting arrangements.** Create rows, triangular patterns and boundary arrangements with different orientations and offsets. This provides several starting points, including for circle counts without an existing packing.
2. **Adapt nearby packings.** Use an arrangement with slightly fewer or more circles as a starting point. Add or remove circles, or split a circle or merge a pair. Selected older arrangements remain useful even after their own scores have been surpassed.
3. **Optimize the whole packing.** Adjust circle centers and radii together. Some circles may shrink while others grow by a greater total amount. Exploratory routes can temporarily lose score while the best saved packing remains available.
4. **Explore contacts and finish.** Change selected touching relationships to allow new movements, then refine promising arrangements. Continue productive searches while keeping unsuccessful alternatives from replacing a better result.
5. **Keep improvements and feed them back.** Check candidate packings, retain the best scores, and use useful new geometries as starting points for other counts. Records of completed experiments help avoid repeating identical work.

Different circle counts benefit from different arrangements and search routes. The generator combines these parts to explore several possibilities and retain the strongest result found.

## Results

The **4,894 material leads** were checked on **December 1, 2026** against Packomania's posted table (last updated November 17), Jason Liang's published result tables, Lindell S. Cumes's published ancillary results, and Willy Nilsson's 92 publicly available pending candidates. Each material lead is compared with the strongest reference available for that count. The other **135 packings** are for counts absent from the Packomania table fetched that day. The exact references and source coverage are recorded in `data/RESULTS.csv` and `data/EXTERNAL_REFERENCES.csv`.

| Category | Number of circle counts |
|---|---:|
| Material leads over the strongest available external reference | 4,894 |
| New counts absent from the checked Packomania table | 135 |
| New to this repository | 4,716 |
| Improved versions of previously released counts | 313 |
| Total packings in this update | 5,029 |

All 5,029 packing files pass exact checks of containment, non-overlap and their recorded sums. They also satisfy the 3N-contact condition in Packomania's current submission hints: at least 3N total circle-circle and circle-wall contacts, counted at a strict distance gap below 3e-12. The contact threshold never permits overlap. Thirty-four material-lead packings and the new-count packing at N5482 received additional precision finishing to meet this condition; their earlier geometries remain preserved in the research records.

The 0.000001 threshold is my reporting cutoff, not a stated Packomania acceptance rule. “New counts” means absent from the Packomania table checked on December 1; it is not a claim that those counts were never studied or a priority claim. These are computational constructions, not proofs of global optimality. “Strongest available external” does not cover pending submissions whose scores or coordinates were unavailable: Denoual's 4,905 pending N5001–10000 candidates, Alimi's 129 pending candidates, and Heap's pending results. Some unseen pending submissions may cover the 135 counts. No claim is made to have beaten them.

The largest leads over the strongest checked references are:

| N | Radius sum | Strongest available external sum | Lead |
|---:|---:|---:|---:|
| 2298 | 25.645813465790 | 25.607803013338 | 0.038010452452 |
| 5480 | 39.663630686647 | 39.625989294102 | 0.037641392545 |
| 3958 | 33.690262930932 | 33.652778239297 | 0.037484691635 |
| 5275 | 38.911137250705 | 38.874174781028 | 0.036962469677 |
| 3960 | 33.699738002140 | 33.662788986344 | 0.036949015796 |

The GitHub update and accompanying Packomania submission contain the same 5,029 packing files, byte for byte. The current update replaces the working data tables as one consistent snapshot; the original release remains unchanged.

## Verify it yourself

Run `python3 verify_pck.py --all` from the repository folder; it uses Python 3.9 or later and no extra packages, and prints PASS or FAIL for each file.
The checker reads stored decimals as exact rational numbers, checks containment and non-overlap, and compares exact radius sums with `data/RESULTS.csv`.
Contact proximity is reported separately at a strict gap below 3e-12. These checks do not prove global optimality or establish website acceptance.

## Acknowledgments

Packomania, maintained by Eckard Specht, provided benchmark tables and published coordinates credited to its contributing record holders, including Jean-René Denoual. Jason Liang's published packings and solvers provided additional starting points and optimization tools. Results published by Lindell S. Cumes and Willy Nilsson were also studied as external comparisons and possible starting geometries. The adaptive-jam branch uses a project implementation derived from Arnold Castro's adaptive-box method. These contributions are distinct from my experiment design and assessment.

The data include project-generated arrangements, refinements of prior sources, and constructions returned by related AI-assisted project research. `data/PROVENANCE.csv` records contribution classes, geometry hashes and process-record hashes; it is not a complete public reconstruction of every donor chain. Source credit is retained in the research records. A listed website record holder identifies the comparison entry, not necessarily the starting geometry for our result.

## Release and submission status

Repository created and initial results committed: November 4, 2026. The first 335 packings were submitted on November 4; some now appear in Packomania's table. This successor package was prepared December 1, 2026. The GitHub update was published December 1, 2026. Confirmation of the new submission’s sending date and acceptance is not yet recorded.

## Data license

My contributions to the packing data and score tables are available under Creative Commons Attribution 4.0 (CC BY 4.0). Please credit Audrey Hillenbrand, Circles in a Square, and identify changes. Third-party rights and source credits remain applicable; see LICENSE.
