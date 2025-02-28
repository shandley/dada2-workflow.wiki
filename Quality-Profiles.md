# Quality Profiles

One of the most useful features of the dashboard is the side-by-side quality profiles for forward and reverse reads. These plots show:

* The mean quality score at each position (blue line)
* The range of quality scores observed across samples (gray ribbon)
* Color-coded backgrounds indicating good (green), acceptable (yellow), and poor (red) quality regions

These visualizations are crucial for determining optimal trimming parameters for the DADA2 workflow. By examining where quality scores drop, you can set appropriate `truncLen` values that balance removing low-quality regions while maximizing the overlap between paired reads.

![Quality Profiles Example](https://github.com/username/repo/wiki/images/quality_profiles.png)

## Interpreting Quality Profiles

* **High-quality region**: Where the blue line stays above 30 in the green zone
* **Deterioration point**: Where quality starts to drop consistently
* **Set truncLen**: Typically just before the quality drops below the acceptable threshold
* **Forward vs Reverse**: Reverse reads typically show quality deterioration earlier than forward reads

## Using Profiles to Set Parameters

In the main workflow (`dada2_workflow.Rmd`), the quality profiles help determine optimal values for:

```r
# Set these parameters based on your quality profiles
out <- filterAndTrim(fnFs, filtFs, fnRs, filtRs,
                     truncLen=c(240, 200), # Forward, Reverse cutoffs
                     maxN=0, maxEE=c(2,2), truncQ=2,
                     rm.phix=TRUE, compress=TRUE, multithread=TRUE)
```

For example, if forward read quality drops at position 250 and reverse read quality drops at position 190, you might set `truncLen=c(240, 180)` to ensure high-quality data while maintaining sufficient overlap for merging.