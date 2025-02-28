# Customization

## Workflow Parameters

The main parameters to adjust in `dada2_workflow.Rmd`:

* **truncLen**: Where to truncate reads (typically where quality scores begin to drop)
* **maxEE**: Maximum expected errors allowed in a read
* **truncQ**: Quality score threshold for truncating reads
* **taxonomic thresholds**: Confidence thresholds for taxonomic assignments

## Dashboard Customization

The dashboard can be customized by editing `dashboard.R`:

* Additional visualization types
* Custom color schemes
* Sample grouping options
* Display preferences

## Adding Your Own Metadata

To include sample metadata for more meaningful visualizations:

1. Create a tab-delimited metadata file with samples as rows
2. The first column should match your sample names exactly
3. Additional columns can contain categorical or numerical variables
4. Update the metadata loading section in `dada2_workflow.Rmd`:

```r
# Replace with your metadata file
samples.df <- read.table("path/to/metadata.txt", header=TRUE, row.names=1, sep="\t")
```

## Custom Reference Databases

While Silva is used by default, you can switch to other reference databases:

* **GTDB**: For improved bacterial and archaeal taxonomy
* **RDP**: Ribosomal Database Project
* **UNITE**: For fungal ITS sequences

To use an alternative database, edit the taxonomy assignment section of the workflow.