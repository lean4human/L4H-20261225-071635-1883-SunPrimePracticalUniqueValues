# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Unique representations with one positive practical half

## Original statement

    Call a positive integer $m$ practical if every integer from $1$ through $m$ is a sum of distinct positive divisors of $m$. Let $D$ consist of $1$ and all odd primes. For $n\ge1$, let $a(n)$ count ordered quadruples $(p,q,r,s)$ with $p,q,r\in D$ and $s$ a positive integer such that $2s$ is practical and
    $$n=3\left(\frac{p-1}{2}\right)^4+\frac{(q-1)^2}{2}+\frac{(r-1)^2}{4}+s^2.$$
    
    Is it true that $a(n)=1$ only if $n\in\{1,2,3,14,32,33,35,110,222,689,1009\}$?

## Source or original work

    Zhi-Wei Sun supplied the counts and posed the questions. The positive practical number convention follows gblacher2, and eltociear separated the two conjectures. Smaran Reddy Damugatla reports finite existence checks for both conjectures.

## Definitions and assumptions

    Repetitions are allowed. The positions are distinguished. In particular $s=0$ is excluded, and $1$ is allowed independently at each of the first three positions.
