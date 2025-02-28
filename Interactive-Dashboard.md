# Interactive Dashboard

The repository includes an interactive Shiny dashboard to visualize the DADA2 results.

## Dashboard Features

The dashboard contains several tabs:

* **Overview**: Summary statistics and sample metrics
* **Sample Quality**: 
  * Read count distributions
  * Filtering statistics
  * Side-by-side quality profiles for forward and reverse reads
  * Read tracking through the pipeline
* **Alpha Diversity**: Shannon, Simpson, Observed, and Chao1 diversity metrics
* **Beta Diversity**: PCoA, NMDS, t-SNE, and UMAP ordinations
* **Taxonomy**: Interactive bar plots and heatmaps of taxonomic composition
* **ASV Table**: Browse ASV sequences and abundance data

## Launching the Dashboard

```r
# From R, navigate to the repository directory and run:
source("run_dashboard.R")

# This will open the dashboard in your default browser
# If it doesn't open automatically, access it at: http://127.0.0.1:4321
```