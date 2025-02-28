# Installation

To use this workflow, you'll need R (version 4.0.0 or higher) and several R packages.

## Required Packages

```r
# Install CRAN packages
install.packages(c("shiny", "shinydashboard", "plotly", "DT", 
                   "tidyverse", "vegan", "ggplot2", "viridis"))

# Install Bioconductor packages
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(c("dada2", "phyloseq", "Biostrings", "ShortRead"))
```

## Package Descriptions

* **dada2**: Core package for denoising and processing amplicon data
* **phyloseq**: Handling and analysis of microbiome census data
* **Biostrings**: Efficient representation of biological sequences
* **ShortRead**: Manipulation of FASTQ files and short read sequences
* **tidyverse**: Collection of packages for data manipulation and visualization
* **shiny**: Web application framework for the interactive dashboard
* **shinydashboard**: Dashboard interface for Shiny apps
* **plotly**: Interactive web-based data visualization
* **vegan**: Community ecology package for diversity analysis
* **viridis**: Colorblind-friendly color palettes for visualizations