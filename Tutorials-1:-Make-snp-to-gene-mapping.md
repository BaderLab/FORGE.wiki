In order to make a new SNP-to-gene annotation file we provide the snp_2_geneAnnot.pl script, available from the Downloads page. The script requires the Ensembl Perl API (Rios et al., 2010) installed in your system. Please check the Ensembl documentation website for reference on how to install it.
After you have install the Ensembl API the script will simply run by typing

`$ perl snp_2_geneAnnot.pl -o my_snp_2_gene_annotation.txt`

Additionally you can specify to perform the annotation on a specific chromosome and how far from a gene’s start and end a genetic variation must be to be annotated to the gene. These two option are set with the options -chr and -window_size, for example

`$ perl snp_2_geneAnnot.pl -o my_snp_2_gene_annotation_chr22.txt -chr 22 -window_size 20000`

will perform the annotation in chromosome 22 for all genetic variation within 20 kb of the genes’ start and end. If not chromosome or distance is specified all chromosomes, i.e. 1 to 22, X, Y and MT. Pseudo-autosomal regions of sex chromosomes will be annotated twice.

The script make the annotation by connecting to the Ensembl data base and fetching all dbSNP genetic variants within the coordinates of interest. This will produce annotation for SNP in genotyping platforms and HapMap, which are usually of interest for the analysese with FORGE, plus copy number variant probes and anything else that is annotated in dbSNP.
The current version is not particularly fast but as this annotation is not done everyday this is not a major problem.
Next release will include and option to make the annotation for specific subsets of variantions, e.g., insertions, CNVs, SNP, or specific genotyping platforms or SNP sets, e.g., Illumina or Affymetrix Chips and HapMap or 1000 Genomes Project genotyped variants.