# VASE (Variant Annotation, Segregation and Exclusion)

## What is VASE?

VASE stands for Variant Annotation, Segregation and Exclusion. It provides a program to filter and annotate variant data (in [VCF/BCF](https://en.wikipedia.org/wiki/Variant_Call_Format) format) according to user-specified criteria. Example use cases include:

* Annotating/filtering variants on frequency data from public databases (e.g. [gnomAD](https://gnomad.broadinstitute.org/), [dbSNP](ncbi.nlm.nih.gov/snp/))
* Selecting variants based on [VEP](http://www.ensembl.org/info/docs/tools/vep/index.html) consequence annotations
* Filtering variants based on presence in cases vs control samples
* Filtering variants based on familial segregation/inheritance patterns
* Filtering variants/genotypes based on depth data and quality metrics

For installation instructions see the [README](https://github.com/gantzgraf/vase)