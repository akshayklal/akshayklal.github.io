Title: ShapeGrid Applications
Date: 2026-12-14
Category: Blog
Tags: ShapeGrid, Data Visualization, Scatterplots, Python, Open Source, Progressive Visualization
Author: Akshay Lal
Summary: <p>Following my ShapeGrid research presented at EuroVis 2026, I released ShapeGrid as an open-source Python package. The software includes interactive demonstrations of three applications: measuring scatterplot similarity, highlighting differences between scatterplots, and monitoring visual changes as large datasets are progressively loaded.</p><p><img src="/images/shapegrid-applications/differencing-synthetic.png" alt="ShapeGrid differencing of a hollow circle and a hollow ellipse"></p><p><em>Scatterplot differencing using ShapeGrid. Red cells identify regions occupied in only one of the two scatterplots.</em></p>

Following my [ShapeGrid research presented at EuroVis 2026]({filename}shapegrid-eurovis-2026.md),
I released ShapeGrid as an open-source Python package. The software includes
interactive demonstrations of three applications: measuring scatterplot
similarity, highlighting differences between scatterplots, and monitoring
visual changes as large datasets are progressively loaded.

## Scatterplot Similarity

ShapeGrid represents a scatterplot using a regular grid that distinguishes
occupied cells, inner space and outer space. Occupied cells are further
classified into density levels. Comparing corresponding grid cells produces
three complementary similarity scores.

![ShapeGrid similarity scoring demonstration]({static}/images/shapegrid-applications/scoring-demo.png)

*ShapeGrid comparison of a hollow circle and an arc.
S<sub>global</sub> = 56.90% reflects overall structural similarity,
S<sub>local</sub> = 27.23% captures fine-grained structural differences,
and S<sub>density</sub> = 18.24% reflects similarities in the density
distribution of points in two scatterplots.*

The scores provide different perspectives on visual similarity. For example,
the hollow circle and arc share some structure, but differ substantially in
their shape and distribution of points. These scores can also be used to rank
scatterplots and retrieve visually similar plots from a collection.

## Scatterplot Differencing

While a numerical similarity score tells us how similar two scatterplots
are, it does not directly show where they differ. I extended the visualization
of ShapeGrid to highlight these regions. Cells containing points in only one
scatterplot are shown in red, while the remaining cells preserve the colors
of the reference ShapeGrid.

![ShapeGrid differencing of synthetic scatterplots]({static}/images/shapegrid-applications/differencing-synthetic.png)

*Comparison of a hollow circle and a hollow ellipse. Red cells highlight
regions of structural difference, particularly along the upper and lower
parts of the circle. S<sub>global</sub> = 66.45%, S<sub>local</sub> = 39.21%,
and S<sub>density</sub> = 18.46%.*

### Biomedical Example: Acute Myeloid Leukemia

I also explored scatterplot differencing using the FlowCAP-II AML dataset,
which contains flow cytometry measurements from individuals with and without
acute myeloid leukemia (AML). The scatterplots below show measurements of
CD45 and CD34, two protein markers used to characterize blood cells.

![ShapeGrid differencing of healthy and AML blood cell distributions]({static}/images/shapegrid-applications/differencing-aml.png)

*Comparison of a non-AML sample (healthy-0030) and an AML sample (aml-0174).
The differencing visualization highlights regions where the cell distributions
have different occupancy patterns. S<sub>global</sub> = 75.11%,
S<sub>local</sub> = 51.10%, and S<sub>density</sub> = 29.09%.*

In addition to comparing individual samples, I applied ShapeGrid to all
359 subjects in the dataset (316 non-AML and 43 AML), resulting in 64,261
unique pairwise comparisons. The mean similarity scores were:

| Comparison group | Pairs | Global | Local | Density |
| --- | ---: | ---: | ---: | ---: |
| Non-AML–Non-AML | 49,770 | 79.06% | 59.42% | 41.03% |
| Non-AML–AML | 13,588 | 72.63% | 52.15% | 29.04% |
| AML–AML | 903 | 70.30% | 51.47% | 26.66% |

The comparisons used common axis limits of 0–1023, a marker size of
3 points squared and a 72 × 72 grid. Local and density scores were averaged
across both comparison directions.

The non-AML samples were more similar to one another on average than the
AML samples were to one another, suggesting greater variability in the cell
distributions of the AML group. This is an exploratory analysis of the
selected measurements, not a validated diagnostic method. The repository
includes individual comparison examples, but not the full dataset or the
large-scale analysis script.

## Progressive Visualization of Large Datasets

One of the original motivations for developing ShapeGrid was to determine
whether a scatterplot created from a subset of a large dataset looks similar
to one created using more data. During progressive visualization, data is
incorporated incrementally so that users can begin exploring a plot before
the entire dataset has been processed.

I developed a demonstration that compares successive versions of a
scatterplot using ShapeGrid. Along with the global similarity score, the
application tracks the visual change rate, calculated by dividing
100 − S<sub>global</sub> by the number of additional rows loaded, expressed
in millions. As the scatterplot stabilizes, successive similarity scores
should approach 100% and the visual change rate should approach zero.

![Progressive visualization of 2024 NYC yellow taxi trips]({static}/images/shapegrid-applications/progressive-demo.png)

*Progressive visualization of 41,169,720 NYC yellow taxi trips from 2024,
loaded in randomized order. The scatterplots show trip distance and fare
amount. The bottom charts track visual change per million additional rows
and similarity between consecutive visualization steps. The final step
has a global similarity score of 99.96%.*

The example illustrates how the visual structure becomes increasingly
stable as more data is loaded. A sustained period of high similarity and
low visual change could help determine when further processing provides
little visible benefit. However, similarity between consecutive steps does
not guarantee that later data will not introduce new structures, particularly
when records arrive in chronological or otherwise non-random order.

The progressive visualization demonstration also supports approximately
30 million stars from the Gaia astronomical catalog, chronological NYC taxi
records and approximately 4.8 million earthquake records from USGS.

## Open-Source Availability

ShapeGrid is available under the MIT License on
[GitHub](https://github.com/akshayklal/shapegrid) and as a Python package on
[PyPI](https://pypi.org/project/shapegrid/). The
[project README](https://github.com/akshayklal/shapegrid/blob/main/README.md)
provides installation instructions, details on the datasets and instructions
for running the demonstrations.

The underlying similarity metric and its perceptual evaluation are described
in the EuroVis 2026 paper,
[ShapeGrid: A Color-Encoded Grid for Quantifying Scatter Plot Similarity](https://doi.org/10.2312/evpd.20261019).
