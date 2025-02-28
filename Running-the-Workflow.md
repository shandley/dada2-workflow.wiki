# Running the Workflow

The DADA2 workflow processes raw sequencing data through several key steps:

1. **Quality Filtering and Trimming**: Removes low-quality reads and trims sequences at positions where quality deteriorates
2. **Error Rate Learning**: Learns error rates from the data to better distinguish between sequencing errors and true biological variation
3. **Dereplication**: Combines identical reads to reduce computation time
4. **Sample Inference**: Applies the DADA2 algorithm to infer ASVs in each sample
5. **Merger of Paired-End Reads**: Aligns and merges paired reads to create full-length sequences
6. **Chimera Removal**: Identifies and removes artifactual sequences formed during PCR
7. **Taxonomic Assignment**: Classifies ASVs using the Silva reference database
8. **Output Generation**: Creates tables and visualizations for the results

## Steps to Run the Workflow

1. Place your FASTQ files in the `data/` directory
2. Open `dada2_workflow.Rmd` in RStudio
3. Update the path to your sequence files
4. Adjust trimming parameters based on your sequencing quality
5. Execute the workflow by running all code chunks

The workflow automatically creates a `results/` directory with processed outputs:

* `seqtab_nochim.csv`: ASV count table
* `taxonomy.csv`: Taxonomic assignments for each ASV
* `phyloseq_object.rds`: R object for downstream analysis
* `ASVs.fasta`: FASTA file containing ASV sequences
* `read_tracking.rds`: Read counts at each pipeline step