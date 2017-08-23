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
    -   Suppose the sample is large enough that the sample proportion of minor alleles in each vector of gametes is expected to differ from the true minor allele frequency by an arbitrary negligable amount so that **g**<sub>*m**o*</sub><sup>′</sup>**g**<sub>*m**o*</sub> = **g**<sub>*f**a*</sub><sup>′</sup>**g**<sub>*f**a*</sub> = *n**p*

### Phased genotype

    - This is a four-category multinomial variable
        1. Homozygous major: $\mathbf{g}_{mo} = \mathbf{g}_{fa} = 0$ with probability $q^2$
        2. Maternal-major heterozygote: $\mathbf{g}_{mo} = 0;\;\mathbf{g}_{fa} = 1$ with probability $pq$
        3. Paternal-major heterozygote: $\mathbf{g}_{mo} = 1;\;\mathbf{g}_{fa} = 0$ with probability $pq$
        4. Homozygous minor: $\mathbf{g}_{mo} = 1;\;\mathbf{g}_{fa} = 1$ with probability $p^2$
    - Can represent this using three codings: additive, parent-of-origin, dominance    

### Additive coding

    - This is the count of minor alleles for each individual: $\mathbf{x}_{A} = \mathbf{g}_{fa} + \mathbf{g}_{mo}$ 

### Parent-of-origin coding

    - should be 0 for homozygotes, -1 for maternal-major heterozygotes, and +1 for paternal-major heterozygotes
    - $\mathbf{x}_{\gamma} = \mathbf{g}_{fa} - \mathbf{g}_{mo}$
    - It's orthogonal to the additive coding: $\mathbf{x}^\prime_\gamma\mathbf{x}_{A} = \mathbf{g}^\prime_{fa}\mathbf{g}_{fa} - 2 $

### Dominance coding

Calling `simulate_oneSNP()`
---------------------------

Example
-------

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
