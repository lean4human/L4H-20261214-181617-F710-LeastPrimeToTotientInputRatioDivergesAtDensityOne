# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 456 on almost-everywhere divergence of the ratio of the least prime to the totient divisibility minimum

## Original statement

    Is there a set $A$ of positive integers of natural density one such that $p_n/m_n\to+\infty$ as $n\to\infty$ through $A$?
    
    > I am sure that $p^{(n)}/u_n\to\infty$ holds for almost all $n$.

## Source or original work

    Paul Erdős, Some unconventional problems in number theory, Astérisque 61 (1979), pp. 73–82. Printed p. 80, final sentence. Erdős and Graham restate it as a question in their 1980 monograph on printed p. 91.

## Definitions and assumptions

    Let $n$ be a positive integer and let $\varphi$ be Euler’s totient function. Write $m_n=\min\{m\ge 1 : n\mid\varphi(m)\}$. Let $p_n$ be the least prime congruent to $1$ modulo $n$. A set $A$ of positive integers has natural density one if $\lim_{N\to\infty}\#\{1\le n\le N : n\in A\}/N=1$. The ratio is taken in $\mathbb R$. Equivalently, for each real $B$ there is $N_0$ such that $p_n/m_n>B$ for every $n\in A$ with $n\ge N_0$. In the original quotation, $p^{(n)}$ denotes $p_n$ and $u_n$ denotes $m_n$. Dirichlet’s theorem guarantees the existence of $p_n$, and $n\mid\varphi(p_n)$ guarantees the existence of $m_n$.
