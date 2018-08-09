# Helpful Snippets
This is a collection of code snippets to help prep your files for SVPop.

### Creating your inFile (lists of raw vcfs) files
Assuming your variant files are formatted as &lt;filePrefix>\_&lt;model>.vcf.gz, output a ForSVPop\_&lt;model>.txt file for each model.
```bash
for x in DEL DUP INS INV; do readlink -f *_${x}.vcf.gz > ForSVPop_${x}.txt; done
```