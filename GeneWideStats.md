# Gene-Wide Association methods
Our data consists of m genetic markers (e.g. within a gene or biological pathway) and their p-values obtained from a one sided test of significance. We wish to calculate a single statistics for the group of genetic markers. 
## Sidak’s correction on minimum p-value
The simplest strategy is to correct the minimum p-value within the region with an estimate of the number of effective tests using Sidak’s correction (Sidak, 1971) ,  where praw is the minimum p-value and k is the number of effective tests (Gao et al., 2008).
## Fisher’s method to combine correlated p-values
In order to obtain a combined test (T) taking the correlation among the genetic markers into account, we use the method originally derived by Brown (1975) with the modifications proposed by Kost and McDermott (2002) and Makambi (2003), leading to the chi-square test  , with υ degrees of freedom, where   is the weighted version of the Fisher’s method, pi is the p-value of ith marker and wi are weights greater than zero that sum to one. The degrees of freedom are   with  , where ρij is the correlation between the Pi and Pj.  
## Fixed-effect z-score statistic
We can also calculate  (Huedo-Medina et al., 2006), where zi are the p-values transformed to z-scores using the standard normal distribution inverse cumulative distribution function c.d.f. and Vfix is the variance of the test. Using the approximation of the multivariate-normal distribution .
## Random-effect z-score statistic
A random-effects estimate is given by  , with variance   and weights equal to  which are adjusted with the heterogeneity measure  .In calculating τ2 one would normally use Cochran's heterogeneity statistics , which is an approximately distributed chi-square variable with m-1 degrees of freedom (Huedo-Medina et al., 2006). To account for the correlation among the genetic markers τ2 is calculated using Q’, which is Q re-scaled into a chi-square variable with m-1 degrees of freedom. This is achieved by calculating Q’s tail probability using the method described in 2.1 and then Q’ is the probability’s chi-square value from a chi-square distribution with m-1 degrees of freedom. 

## REFERENCES
Brown, M.B. (1975) A method for combining non-independent, one-sided tests of significance. Biometrics. 31, 987-992.
Gao, X. et al. (2008) A multiple testing correction method for genetic association studies using correlated single nucleotide polymorphisms. Genet. Epidemiol. 32, 361-369.
Huedo-Medina, T.B. et al. (2006) Assessing heterogeneity in meta-analysis: Q statistic or I2 index? Psychol Methods. 11, 193-206.
Kost, J.T. and McDermott, M.P. (2002) Combining dependent p-values. Stat. Probab. Lett. 60, 183-190.
Makambi, K. (2003) Weighted inverse chi-square method for correlated significance tests. J. Appl. Stat. 30, 225-234.
Sidak. Z. (1971) On probabilities of rectangles in multivariate Student distributions: their dependence on correlations. Ann. Math. Statist. 42, 169-175.
