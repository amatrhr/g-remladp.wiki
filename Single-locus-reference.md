Supposing we have a diploid model organism in the sense of Chapter 1 of Edwards, _Foundations of Mathematical Genetics_ (non-overlapping generations, random union of gametes, no developmental effects and so on), we can use the script [https://github.com/amatrhr/g-remladp/blob/master/simulate_funcs_HEDOSE_0.6.R](https://github.com/amatrhr/g-remladp/blob/master/simulate_funcs_HEDOSE_0.6.R) to simulate individuals' phased genotypes by first simulating their parents' gametes. 

This page describes the process for one locus. 


# Simulating one locus: ideal *G-REMLadp* model
1. Process
    - Gametes 
    - Additive coding
    - Dominance coding
    - Parent-of-origin coding
2. Calling `simulate_oneSNP()`
3. Example

# Problem: mothers' and fathers' MAF unequal
1. Rationale and implementation
2. Example 

# Problem: Correlated gametes
1. Rationale and implementation
2. Example 

# Problem: Heterozygotes incorrectly phased
1. Rationale and implementation
2. Example 

# Next: Multiple loci
[[Multiple locus reference]]
