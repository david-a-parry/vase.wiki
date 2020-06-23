# Multialleleic Variants

VASE does not require that multiallelic variants be [decomposed](https://genome.sph.umich.edu/wiki/Vt#Decompose) and in some cases doing so would lose information that might be used by some of VASE's filtering methods. Whether you choose to decompose multiallelic variants before running VASE will depend on the type of analysis you are doing.

Generally speaking, if you are doing analysis which looks at sample genotypes and filters within the same VCF (e.g. familial segregation analysis, case-control analysis) my recommendation would be _not to decompose_ variants; instead vase_reporter can be used to separate out the alleles of interest once you have finished your segregation filtering analysis. However, if you are only interested in site-level information, variant decomposition may be useful to separate out e.g. a common SNP at the same site as a rare variant.

Take the example below:

~~~
##fileformat=VCFv4.2
##FILTER=<ID=PASS,Description="All filters passed">
##INFO=<ID=VASE_gnomAD_AF_nfe,Number=A,Type=Float,Description="AF_nfe INFO field parsed by GnomadFilter object from file test/test_data/gnomadTest.vcf.gz. Original description was as follows: Alternate allele frequency in samples of Non-Finnish European ancestry">
#CHROM	POS	ID	REF	ALT	QUAL	FILTER	INFO	FORMAT	...
1	1254772	.	C	G,T	9137.92	PASS	AC=3,1;AF=0.5,0.167;AN=6;VASE_gnomAD_AF_nfe=0.12,3e-6;...
~~~


