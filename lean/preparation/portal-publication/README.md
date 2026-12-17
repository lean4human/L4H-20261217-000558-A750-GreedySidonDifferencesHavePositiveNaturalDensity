# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 340, Part III — Positive density of greedy Sidon differences

## Original statement

    Let $D=\{a_j-a_i:1\le i<j\}$ be the set of positive differences of terms of the greedy Sidon sequence. Does $D$ have positive natural density? That is, is there a real $\delta>0$ such that
    
    $$\lim_{N\to\infty}\frac{\bigl|D\cap\{1,\ldots,N\}\bigr|}{N}=\delta\,?$$

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and New Problems and Results in Combinatorial Number Theory (1980), printed pp. 52–53.

## Definitions and assumptions

    Start with $a_1=1$. For each $n\ge 1$, let $a_{n+1}$ be the least integer greater than $a_n$ for which the prefix remains Sidon. A set is Sidon when $u+v=w+z$ for elements of the set forces the unordered pairs with multiplicity to agree. In particular, sums such as $u+u$ are included. Write $A=\{a_n:n\ge 1\}$.
