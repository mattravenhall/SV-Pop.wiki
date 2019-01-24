When first using SV-Pop on a machine, it is advisable to run the Test Set to ensure proper installation.

The Test Set is located within Analysis/TestSet/ and should contain:
* `input.txt` containing paths to the example vcf input files, found in Analysis/TestSet/ExampleVCFs
* `pheno.txt` sub-population metadata for each sample
* `annotation.txt` .tsv annotation file
* `excluded.csv` 'regions to exclude'
* `runTest.sh` Bash script for running setting off the test run (run this as `bash runTest.sh` to perform a test run)

## Expected Output
* `TestRun_DEL_chrALL_variants_annotated_v1-0-1.csv` containing 19 variants
* `TestRun_DEL_chrALL_windows_annotated_v1-0-1.csv` containing 22 windows
* `SVPop_Logs/` containing log files for each chromosome and indicating variants removed for excessive homozygous and heterozygous reference calls, poor quality, or overlapping an excluded region.