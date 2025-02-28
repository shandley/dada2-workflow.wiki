# Troubleshooting

Common issues and solutions:

1. **Missing packages**: Run the installation commands in the Installation section
2. **No data in dashboard**: Ensure your workflow completed successfully and created files in the `results/` directory
3. **Quality profile errors**: Create a `data/` directory with your FASTQ files
4. **Memory issues**: For large datasets, increase R's memory allocation or process fewer samples at a time

## Common Error Messages

* **"Error in file(...) : cannot open the connection"**: Check that file paths are correct and files exist
* **"Error in taxonomy assignment"**: Verify Silva database files are accessible
* **"No forward/reverse read files found"**: Check naming conventions of your FASTQ files

## Dashboard Troubleshooting

If the dashboard fails to load:

1. Check that all required packages are installed
2. Verify that `results/phyloseq_object.rds` exists
3. Try running the dashboard in a new R session
4. Look for error messages in the R console

## Memory Management for Large Datasets

For large datasets (>100 samples or >1000 ASVs):

1. Increase R memory limit (if possible):
   ```r
   # For Windows
   memory.limit(size=64000)  # 64GB
   
   # For other systems, launch R with more memory
   # R --max-mem-size=64G
   ```

2. Process samples in batches and combine results afterwards
3. Use a server or cloud instance with more RAM