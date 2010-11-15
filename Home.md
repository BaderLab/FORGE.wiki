# **FORGE**: **F**isher **O**btained **R**egional/**G**ene p-value **E**stimation 


FORGE is tool to perform gene based Genome-Wide Association Studies. It allows to combine information from different genetic variants into a single statistic. We have shown it provides additional power to detect true disease loci and it is useful to perform pathway or network analyses (Pedroso et al . submitted)
If you are interesting in learning how to use FORGE please refer to out Tutorial section, if you know how to use it then go straight to the Downloads page.
Check out our paper for more detail, click here.

## We provide a series of tutorials to guide in each step of the analysis
* [[Tutorial 0|https://github.com/inti/FORGE/wiki/FORGE-Basics]] The basic of FORGE and its motivation
* Tutorial 1 Learn How to make a brand new SNP to Gene annotation file using the Ensembl Database Human Genome Annotation.
* Tutorial 2 Running a FORGE GWAS analysis.
* Tutorial 3 Applying Correction for Multiple Testing to select a set of interesting genes after a whole-genome analysis
* Tutorial 4 Perform a simple Gene-Set Analysis to identify biological processes associated with your phenotype of interest
* Tutorial 5 Perform a Network Analysis to reveal regions of the interaction enriched on association signalsBullet list item

## Check our downloads page for link to the software and additional utility files provided
* To download the FORGE software and and example files from the GIT website click here.
      * If you have GIT installed in your system and which to obtain the most updated version of the code, do:
`$ git clone  git://github.com/inti/FORGE.git master`

      * To update the code, go the the same directory and do
`$ git pull`

* Download the SNP-to-Gene mapping based on the Ensembl human genome annotation:
      * Download the perl script to perform a new SNP-to-Gene mapping and check our tutorials.
      * Ensembl data base version 56
      * Ensembl data base version 59

* Download the gsa.pl script to perform the gene-set enrichment analysis. Read out tutorial on GSA analysis with the  FORGE gene p-values

* Calculate_add_LFDR_values.R for the R script to add Local FDR values to the FORGE output. See the section on our Running FORGE tutorial for instructions  

## If you whish to know more details about the methods check out our papers and the references.