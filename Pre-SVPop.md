# Helpful Snippets
This is a collection of code snippets to help prep your files for SVPop.

### Split DELLY output to separate models
```bash
samples=($(ls *vcf.gz))
models=(DEL DUP INS INV)

# Split by model
for sample in ${samples[@]}; do
	# Remove file extension
	ID=$(echo ${sample} | cut -d'.' -f1)
	echo ${ID}

	for model in ${models[@]}; do
		(zcat ${ID}.vcf.gz | grep '^##' ; zcat ${ID}.vcf.gz | grep 'SVTYPE='${model}) | gzip > ./${model}/${ID}_${model}.vcf.gz
	done
done
```

### Creating your inFile (lists of raw vcfs) files
Assuming your variant files are formatted as &lt;filePrefix>\_&lt;model>.vcf.gz, output a ForSVPop\_&lt;model>.txt file for each model.
```bash
for x in DEL DUP INS INV; do readlink -f *_${x}.vcf.gz > ForSVPop_${x}.txt; done
```