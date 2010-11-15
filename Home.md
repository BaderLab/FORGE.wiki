# **FORGE**: **F**isher **O**btained **R**egional/**G**ene p-value **E**stimation 


FORGE is tool to perform gene based Genome-Wide Association Studies. It allows to combine information from different genetic variants into a single statistic. We have shown it provides additional power to detect true disease loci and it is useful to perform pathway or network analyses (Pedroso et al . submitted)
If you are interesting in learning how to use FORGE please refer to out Tutorial section, if you know how to use it then go straight to the Downloads page.
Check out our paper for more detail, click here.

###The FORGE Web Server 
It allows user to run easily and without hassle a FORGE GWAS analysis. You will need to upload a file with SNPs and p-values, the analysis will run in our server and the results will get to you by e-mail.
Find the web server in here [[https://compbio.brc.iop.kcl.ac.uk:8443/forgeweb]]

### We provide a series of tutorials to guide in each step of the analysis
* [[Tutorial 0|FORGE-Basics]] The basic of FORGE and its motivation
* [[Tutorial 1|Tutorials-1:-Make-snp-to-gene-mapping]] Learn How to make a brand new SNP to Gene annotation file using the Ensembl Database Human Genome Annotation.
* [[Tutorial 2|Tutorials-2:-Running-FORGE]] Running a FORGE GWAS analysis.
* [[Tutorial 3|Tutorials-3:-Correction-for-multiple-testing]] Applying Correction for Multiple Testing to select a set of interesting genes after a whole-genome analysis
* [[Tutorial 4|Tutorials-4:-Gene-Set-Analyses]] Perform a simple Gene-Set Analysis to identify biological processes associated with your phenotype of interest
* [[Tutorial 5|Tutorials-5:-Network-analyses]] Perform a Network Analysis to reveal regions of the interaction enriched on association signalsBullet list item

### Check our downloads page for link to the software and additional utility files provided
* To download the FORGE software and and example files from the GIT website click here.
   - If you have GIT installed in your system and which to obtain the most updated version of the code, do:
 
`    $ git clone  git://github.com/inti/FORGE.git master`

   - To update the code, go the the same directory and do

`     $ git pull`

* Download the SNP-to-Gene mapping based on the Ensembl human genome annotation:
  - Download the perl script to perform a new SNP-to-Gene mapping and check our tutorials.
  - Ensembl data base version 56
  - Ensembl data base version 59

* Download the gsa.pl script to perform the gene-set enrichment analysis. Read out tutorial on GSA analysis with the  FORGE gene p-values

* Calculate_add_LFDR_values.R for the R script to add Local FDR values to the FORGE output. See the section on our Running FORGE tutorial for instructions  

### If you whish to know more details about the methods check out our papers and the references.

####* FORGE
* Inti Pedroso, Michael R. Barnes, Anbarasu Lourdusamy, Ammar Al-Chalabi, Gerome Breen. FORGE: a multivariate genetic association method that allows fast and accurate calculation of gene-wide p-values from Genome-Wide Association Studies. (submitted)

####* Gene-Set and Network Analyses
* Pedroso I: Gaining a pathway insight into genetic association data. Edited by Breen G, Barnes MR. Clifton N.J., USA, Humana Press, 2010, pp 373–382
* Pedroso I, Breen G: Gene Set Analysis and Network Analysis for Genome-Wide Association Studies. Edited by Al-Chalabi A, Almasy L. Cold Spring Harbor Laboratory Press, 2009, 
* Kim SY, Volsky DJ. PAGE: parametric analysis of gene set enrichment. BMC Bioinformatics. 2005;6:144. 
    Ideker T, Ozier O, Schwikowski B, Siegel AF: Discovering regulatory and signalling circuits in molecular interaction networks. Bioinformatics 2002, 18 Suppl 1(S233-40).

####* Data Bases
* Human Protein Reference Dabatase: [[Website|http://www.hprd.org]]
  * Keshava et al: Human Protein Reference Database--2009 update. Nucleic Acids Res 2009;37:D767–72
* Ensembl API: [[Website|http://www.ensembl.org/info/docs/api/index.html]]
  * Rios D, McLaren WM, Chen Y, Birney E, Stabenau A, Flicek P, Cunningham F: A database and API for variation, dense genotyping and resequencing data. BMC Bioinformatics 2010, 11(1):238.

####* Multiple Testing Correction
* Efron B: Large-scale simultaneous hypothesis testing: the choice of a null hypothesis. J Am Stat Assoc 2004, 99(465):96-105.
* Efron B: Correlation and large-scale simultaneous significance testing. J Am Stat Assoc 2007, 102(477):93-103.

