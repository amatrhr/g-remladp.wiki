C Laurin

Supposing we have a diploid model organism in the sense of Chapter 1 of Edwards, *Foundations of Mathematical Genetics* (non-overlapping generations, random union of gametes, no developmental effects and so on), we can use the script <https://github.com/amatrhr/g-remladp/blob/master/simulate_funcs_HEDOSE_0.6.R> to simulate individuals' phased genotypes by first simulating their parents' gametes.

This page describes the process for one locus.

Simulating one locus: ideal *G-REMLadp* model
=============================================

Process
-------

### Gametes

-   The locus has a minor allele with frequency *p*, hence an individual gamete is modeled as a draw from the Bernoulli(*p*) distribution; note *q* = 1 − *p*
-   In simulations, draw *n* maternal gametes as *n* draws from the Bernoulli(*p*) and store them in the vector **g**<sub>*m**o*</sub>, coding minor alleles as 1s and major alleles as 0s
-   Permute the indices of **g**<sub>*m**o*</sub> to generate a vector of paternal gametes, **g**<sub>*f**a*</sub>
    -   This way, the proportion of minor alleles is exactly equal in both maternal and paternal gamete vectors
    -   Suppose the sample is large enough that the sample proportion of minor alleles in each vector of gametes is expected to differ from the true minor allele frequency by an arbitrary negligable amount so that **g**<sub>*m**o*</sub><sup>′</sup>**g**<sub>*m**o*</sub> = **g**<sub>*f**a*</sub><sup>′</sup>**g**<sub>*f**a*</sub> ≐ *n**p* and our abuses of notation by interchanging proportions and probabilities are venal sins

### Phased genotype

-   This is a four-category multinomial variable. For individual *i*, in 1…*n*
    1.  Homozygous major: *g*<sub>*m**o*,  *i*</sub> = *g*<sub>*f**a*,  *i*</sub> = 0 with probability *q*<sup>2</sup>
    2.  Maternal-major heterozygote: *g*<sub>*m**o*,  *i*</sub> = 0;  *g*<sub>*f**a*,  *i*</sub> = 1 with probability *p**q*
    3.  Paternal-major heterozygote: *g*<sub>*m**o*,  *i*</sub> = 1;  *g*<sub>*f**a*,  *i*</sub> = 0 with probability *p**q*
    4.  Homozygous minor: *g*<sub>*m**o*,  *i*</sub> = *g*<sub>*f**a*,  *i*</sub> = 1 with probability *p*<sup>2</sup>
-   Represent this using three codings: additive, parent-of-origin, dominance

### Additive coding: **x**<sub>*A*</sub>

-   This is the count of minor alleles for each individual: **x**<sub>*A*</sub> = **g**<sub>*f**a*</sub> + **g**<sub>*m**o*</sub>
-   An *n*-vector consisting of (roughly) *n**q*<sup>2</sup> 0's, 2*n**p**q* 1's and *n**p*<sup>2</sup> 2's

### Parent-of-origin coding: **x**<sub>*γ*</sub>

-   0 for homozygotes, -1 for maternal-major heterozygotes, and +1 for paternal-major heterozygotes
-   **x**<sub>*γ*</sub> = **g**<sub>*f**a*</sub> − **g**<sub>*m**o*</sub>
-   This is an *n*-vector of *n*(*p*<sup>2</sup>+*q*<sup>2</sup>) 0's, *n**p**q* -1's and *n**p**q* 1's
-   It's orthogonal to the additive coding in linear *n*-space of observations: **x**<sub>*γ*</sub><sup>′</sup>**x**<sub>*A*</sub> = **g**<sub>*f**a*</sub><sup>′</sup>**g**<sub>*f**a*</sub> − **g**<sub>*m**o*</sub><sup>′</sup>**g**<sub>*m**o*</sub> = *n**p* − *n**p* = 0

### Dominance coding **x**<sub>*Δ*</sub>

-   From [Zhu et al 2015](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4375616/)
-   Code homozygous-major individuals as 0; heterozygotes as 2*p*, homozygous-minor individuals as 4*p* − 2
-   **x**<sub>*Δ*</sub> = 2*p***x**<sub>*A*</sub> − 2*I*(**x**<sub>*A*</sub>&gt;1)
    -   Where

`simulate_funcs_HEDOSE.R::simulate_oneSNP()` and `lrt_sim_HEDOSE.R::simulate_struct()`
--------------------------------------------------------------------------------------

These are helper functions within larger functions and aren't run on their own in practice, but it is helpful to \#\#\# Generating genotype codings \#\#\# generating phenotypes

Example
-------

Single-locus GRMs
=================

Orthogonality
-------------

HE Regression
=============

Problem: mothers' and fathers' MAF unequal
==========================================

1.  Rationale and implementation
2.  Example

Problem: Correlated gametes
===========================

1.  Rationale and implementation
2.  Example

Problem: Heterozygotes incorrectly phased
=========================================

1.  Rationale and implementation
2.  Example

Next: Multiple loci
===================

\[\[Multiple locus reference\]\]
