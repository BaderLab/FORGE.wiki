*[[Home|Home]]  |  [[Previous|Tutorials-5:-Network-analyses]]*

## Aim of Sample Score Analysis

Sample Score analysis is an extension of FORGE which allows to score a sample or individual based on its genotypes over a genomic region.
The analysis is performed for each individual in a data set and applies to FORGE method using as weights the number of risk alleles that each person has on the SNP.

### Introduction to FORGE
First the basics, the weighted version of Fisher's method to combine p-values is 

\[ M_{F}=\; \sum_{i}^{m}{w_{i}\left\{ -2\cdot \ln \left( p_{i} \right) \right\}} \]

where _M~F~_ approximates a chi-square test with 2*_m_ degrees of freedom and _w_ are weights that sum 1. The modify Fisher's method that account for the correlation among the test statistics redefines the degrees of freedom (_v_) as 

\[ \upsilon =\frac{8}{var\left( M_{F} \right)}  \]

with _var(M~F~)_ equal to

\[ var\left( M_{F} \right)=\; 4\sum_{i\; =\; 1}^{m}{w^{2}\; +\; \sum_{i\; =1}^{m}{\sum_{j\; \neq \; i\; =\; 1}^{m}{w_{i}w_{j}\left( 3.25p_{ij}\; +\; 0.75p_{ij}^{2} \right)}}} \] 

On a normal FORGE GWAS analysis the weights (*W*) are set equal to all SNPs and then smooth using the correlation among the SNPs. The usual weights are defined by

\[ w_{i}=\; \frac{\sum_{i}^{m}{w_{i}\; \cdot \; p_{ij}}}{m}  \]

This is the mean of the weights weighted by the correlation between the SNP i and j. In this way highly correlated SNPs will have similar weights, reflecting our prior believe that they carry similar information. 

### Defining individual genetic risk weights

In the sample level analysis rather than deriving a gene p-value we wish to derive a score for each sample that reflect the amount of risk alleles or _genetic risk_ that carries over the gene or region. For this we introduce *G* = the matrix of _m_ x _S_, with dimensions genotypes by samples, over a region in which the genotypes have been coding as 0,1,2 (missing = 0) representing the number of risk alleles at each SNP, *E* = the effect size measure at each SNP, this can be odd-ratios or beta values from a regression and  is used to code the genotype matrix *G* as risk alleles count,  and *P* = a vector of genotype probabilities. Before applying the LD smoothing we multiply to obtain the sample specific weights (*W^*^*):

\[ W^*=\; G\; \cdot \; \mbox{E}\; \cdot \; P\; \cdot \; W \]

One could simply sum the w^*^ for each sample and use this quantity to test difference between cases and controls. However, this score is confounded by the LD among the genetic variants (wish could be corrected with permutations). Instead we use each individuals weights (w^*^) to calculate a FORGE p-value for each sample. The actual p-value is not of interest here but rather the fact that it can be used as an score which is corrected by the correlation among the variants. We used this score in a logistic regression like

\[ phenotype\; =\; \mbox{C}\; +\; covariates \]

where *C* are the sample scores and covariates can be correction for population stratification or other.

### Application of the method

The basic idea of the analysis is to use information from a dataset A to analyse a dataset B. In particular we are scoring the individuals of dataset B based on the number of alleles increasing risk for the phenotype analysed in dataset A and the actual magnitude of this effect. Thus, if for example over a genes there are SNPs which are associated with the phenotype is dataset A they will have low p-values and high odd-ratios, when we score the individuals of dataset B their weights and sample score will represent how many alleles they have that increase risk or have an effect on the phenotype of dataset A. Then we test his score against the phenotype of dataset B, if there is a significant association it means that the same alleles that affect the phenotype of dataset A affect the phenotype of dataset B. 
This is a way to performed genetic analysis on phenotypes which have not been directly assessed on given datasets but about whose risk alleles we can obtained information from another study.


### Examples

TODO