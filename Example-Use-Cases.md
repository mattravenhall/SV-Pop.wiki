## Default Run 
Combine and filter variants from multiple populations, whilst also removing reference gaps.

`SVPop -F=sampleFiles.txt -R=annotation.gtf -M=DEL --filterGaps=True --gapsFile=gaps.txt --subPops=pops.txt`

## Variant Annotation
Annotate a variant file for one or more samples by providing the sample, an annotation file, and the variant type (DEL, DUP, INS, INV) as indicated below:

`SVPop -F=sampleX.vcf -R=annotation.gtf -M=DEL`

## Get Summary Stats
Produce summary statistics for a variant file.

`SVPop --variantFile='FilePrefix' --subPops=pops.txt`

## Find feature-relevant variants
Isolate variants that overlap a specific feature.

`SVPop --variantFile=file.csv --feature=<gene_name>`