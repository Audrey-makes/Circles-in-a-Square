# December 1, 2026 results update

This release contains **5,029 circle packings**: **4,894** exceed the strongest available external score checked for their circle count by more than **0.000001**, and **135** are counts absent from Packomania's table when checked on December 1. It adds **4,716 counts** to this repository and improves **313 counts** from the November 4 release.

Every packing passes exact rational checks of containment, non-overlap and its recorded radius sum. Each also has at least 3N circle-circle and circle-wall contacts at a strict distance gap below 3e-12. The prepared Packomania submission and this repository contain the same 5,029 packing files.

The generator and research process improved in several ways:

- Expanded the portfolio of starting geometries, including row, boundary and nearby-count constructions, while retaining useful older alternatives.
- Added geometry-guided structural proposals, including insertion/deletion, split/merge and selected contact changes.
- Reinserted verified improvements into bounded neighboring-count searches so useful geometries could propagate to other N.
- Used guarded recovery and precision-finishing routes on promising candidates while preserving lower-scoring but structurally distinct states through their declared search horizon.
- Tracked completed work by geometry and method, then applied exact verification and contact qualification before admission and publication.

I chose the research questions, designed the comparisons and assessed the results. Astra, an OpenAI ChatGPT model, helped implement and run the experiments and analyze their outcomes; related AI-assisted project work also contributed constructions and refinements.

The comparison was made on December 1, 2026 using Packomania's posted table and the other available external results identified in the repository. “New counts” means absent from the checked Packomania table, not a claim that the counts were never studied. Unavailable pending submissions are outside this comparison and may cover some of these counts. These are computational constructions, not proofs of global optimality.
