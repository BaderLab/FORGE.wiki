== **FORGE**

FORGE is tool to perform gene based Genome-Wide Association Studies. It allows to combine information from different genetic variants into a single statistic. We have shown it provides additional power to detect true disease loci and it is useful to perform pathway or network analyses (Pedroso et al . submitted)
If you are interesting in learning how to use FORGE please refer to out Tutorial section, if you know how to use it then go straight to the Downloads page.
Check the references below for more details.

=== The FORGE Web Server 
It allows users to run easily and without hassle a FORGE GWAS analysis. You will need to upload a file with SNPs and p-values, the analysis will run in our server and the results will get to you by e-mail.
Find the web server in here [[https://compbio.brc.iop.kcl.ac.uk:8443/forgeweb]]

=== Contact Us
If you wish to contact us regarding bugs, enquiries on how to use it, perform development on this software or collaborations, please send and e-mail to  Inti Pedroso: intipedroso <at> gmail <dot> com or Gerome Breen: gerome.breen <at> kcl <dot> ac <dot> uk

=== We provide a series of tutorials to guide you in each step of the analyses
* [[Tutorial 0|FORGE-Basics]] The basic of FORGE and its motivation
     ** [[Gene-Wide Association Methods|GeneWideStats]] Methods implemented in FORGE
* [[Tutorial 1|Tutorials-1:-Make-snp-to-gene-mapping]] Learn How to make a brand new SNP to Gene annotation file using the Ensembl Database Human Genome Annotation.
* [[Tutorial 2|Tutorials-2:-Running-FORGE]] Running a FORGE GWAS analysis.
* '[[Tutorial 3|Tutorials-3:-Correction-for-multiple-testing]] Applying Correction for Multiple Testing to select a set of interesting genes after a whole-genome analysis
* '[[Tutorial 4|Tutorials-4:-Gene-Set-Analyses]] Coming Soon!!!. Perform a simple Gene-Set Analysis to identify biological processes associated with your phenotype of interest
* '[[Tutorial 5|Tutorials-5:-Network-analyses]] Coming Soon!!!. Perform a Network Analysis to reveal regions of the interaction enriched on association signalsBullet list item
* Tutorial 6: Coming Soon!!!. Sample Score Method: assessing shared genetic effects between two samples.

=== Check our downloads page for link to the software and additional utility files provided
* To download the FORGE software as [[*.tar.gz|https://github.com/inti/FORGE/tarball/master]] or [[*.zip|https://github.com/inti/FORGE/zipball/master]] file. You can also clone the software repository with GIT. Assuming you have GIT installed in you system you can download the most updated version of the code into a folder called FORGE by doing:
 
 $ git clone -b master git://github.com/inti/FORGE.git

   - To update the code later go the the same directory and do

 $ git pull

* Download the SNP-to-Gene mapping based on the Ensembl human genome annotation:
  - Download the perl script to perform a new SNP-to-Gene mapping and check [[our tutorial|Tutorials-1:-Make-snp-to-gene-mapping]].
  - [[Ensembl data base version 59|https://compbio.brc.iop.kcl.ac.uk:8443/forgeweb/SNPtoGeneAnnotation.tar.gz]] ( aprox 6.8 Gb )

* Download the gsa.pl script to perform the gene-set enrichment analysis. Files are available as [[*.tar.gz|https://github.com/inti/GeneSetAnalysis/tarball/master]] or [[*.zip|https://github.com/inti/GeneSetAnalysis/zipball/master]]. Read [[our tutorial|Tutorials-4:-Gene-Set-Analyses]] on GSA analysis with the FORGE gene p-values and check the [[GSA software wiki page|https://github.com/inti/GeneSetAnalysis/wiki]] for more complete documentation.

* [[Calculate_add_LFDR_values.R|https://github.com/inti/FORGE/blob/master/Calculate_add_LFDR_values.R]] for the R script to add Local FDR values to the FORGE output. The script is distributed as part of the FORGE folder. See the section on our [[Running FORGE|Tutorials-2:-Running-FORGE]] tutorial for instructions.

=== Want to develop with us?
Check our [[development branch|https://github.com/inti/FORGE/tree/dev]], download it and start hacking. We highly encourage you to use GIT for your FORGE development and fully test your code pushing it to the master branch. Please contact us if you which to coordinate your development with us. 

=== If you whish to know more details about the methods check out our papers and the references.

==== * FORGE
* Inti Pedroso, Anbarasu Lourdusamy, Marcella Rietschel, Markus M Nöthen, Sven Cichon, Peter McGuffin, Ammar Al-Chalabi, Michael R. Barnes, Gerome Breen. Common genetic variants and gene-expression changes associated with bipolar disorder are over-represented in brain signalling pathway genes. (submitted)

==== * Articles using FORGE
* Furney, S J, Simmons, A, Breen, G, Pedroso, I, Lunnon, K, Proitsi, P, Hodges, A, Powell, J, Wahlund, L-O, Kloszewska, I, Mecocci, P, Soininen, H, Tsolaki, M, Vellas, B, Spenger, C, Lathrop, M, Shen, L, Kim, S, Saykin, A J, Weiner, M W, Lovestone, S on behalf of the Alzheimer's Disease Neuroimaging Initiative and the AddNeuroMed Consortium. Genome-wide association with MRI atrophy measures as a quantitative trait locus for Alzheimer's disease. Mol Psychiatry. 2010 [[Article|http://dx.doi.org/10.1038/mp.2010.123]]

 
==== * General References of Gene-Set and Network Analyses
* Wang K, Li M, Hakonarson H (2010) Analysing biological pathways in genome-wide association studies. Nat Rev Genet 11: 843-854.
* Pedroso I: Gaining a pathway insight into genetic association data. Edited by Breen G, Barnes MR. Clifton N.J., USA, Humana Press, 2010, pp 373–382
* Pedroso I, Breen G: Gene Set Analysis and Network Analysis for Genome-Wide Association Studies. Edited by Al-Chalabi A, Almasy L. Cold Spring Harbor Laboratory Press, 2009, 
* Kim SY, Volsky DJ. PAGE: parametric analysis of gene set enrichment. BMC Bioinformatics. 2005;6:144. 
* Ideker T, Ozier O, Schwikowski B, Siegel AF: Discovering regulatory and signalling circuits in molecular interaction networks. Bioinformatics 2002, 18 Suppl 1(S233-40).

==== * Data Bases we use with FORGE
* Human Protein Reference Dabatase: [[Website|http://www.hprd.org]]
  ** Keshava et al: Human Protein Reference Database--2009 update. Nucleic Acids Res 2009;37:D767–72
* Ensembl API: [[Website|http://www.ensembl.org/info/docs/api/index.html]]
  ** Rios D, McLaren WM, Chen Y, Birney E, Stabenau A, Flicek P, Cunningham F: A database and API for variation, dense genotyping and resequencing data. BMC Bioinformatics 2010, 11(1):238.
