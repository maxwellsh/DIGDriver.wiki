# Overview

Mutation maps for 37 cancer types are available for interactive exploration on the [Reservoir Genome Browser](https://resgen.io/), which is powered by the [HiGlass platform](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-018-1486-1).

# Use:

Navigate to the [home page of our genome browser](https://resgen.io/maxsh/Cancer_Mutation_Maps/views). On the left-hand side you will see thumbnails labeled by cancer name. Select a cancer of interest by clicking on the associated thumbnail.

Clicking on a thumbnail will load the interactive mutation rate map for that cancer type. The tracks of the browser from top to bottom are:
1. [Epilogos](https://epilogos.altius.org/) - a summary of the epigenetic content of the locus from Roadmap epigenomics.
2. Predicted mutation rates (blue) and observed mutation rates from the PCAWG dataset (red).
3. Known genes.
4. Known transcripts.

## Navigation:

Scrolling dynamically zooms in and out of a locus. The resolution is automatically optimized for the zoom level, similar to how Google maps automatically changes resolution as a user zooms. The current resolution is displayed in blue on the Mutation Rate track.

Clicking and dragging will move the view left or right.

## Search

There is a search bar at the tope of the page. The search bar supports:
* Location queries (e.g., chr1:115,243,977-115,262,621).
* Gene queries (e.g., TP53).