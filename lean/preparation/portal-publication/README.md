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

## Source attribution

Authors: Paul Erdős

Location: Astérisque 61 (1979), printed p. 80, final sentence of the last paragraph. Restated in Erdős and Graham (1980), printed p. 91, as the second question in the totient paragraph.

David Turturean’s September 2026 manuscript gives a negative answer in Corollary 1.2 because equality occurs on a set of positive lower density. The accompanying Lean development uses ten literature assumptions.

Previous manuscript commit: `0411cf77a1a619ccc16ad9e8e5d7e41e01afd891`

## 中文题名

埃尔德什第 456 题：最小同余素数与欧拉函数整除最小输入之比的几乎处处发散

## 中文题面

是否存在自然密度为一的正整数集合 $A$，使得 $n$ 沿着 $A$ 趋于无穷时，$p_n/m_n\to+\infty$？

> I am sure that $p^{(n)}/u_n\to\infty$ holds for almost all $n$.

## 中文假设

设 $n$ 为正整数，$\varphi$ 为欧拉函数。记 $m_n=\min\{m\ge 1 : n\mid\varphi(m)\}$。记 $p_n$ 为模 $n$ 同余于 $1$ 的最小素数。若 $\lim_{N\to\infty}\#\{1\le n\le N : n\in A\}/N=1$，则称正整数集合 $A$ 的自然密度为一。比值在 $\mathbb R$ 中计算。等价地，对任意实数 $B$，存在 $N_0$，使所有满足 $n\in A$ 且 $n\ge N_0$ 的 $n$ 都满足 $p_n/m_n>B$。原文的 $p^{(n)}$ 即此处的 $p_n$，$u_n$ 即此处的 $m_n$。Dirichlet 定理保证 $p_n$ 存在，而 $n\mid\varphi(p_n)$ 保证 $m_n$ 存在。

## 中文来源说明

Paul Erdős，《Some unconventional problems in number theory》，Astérisque 第 61 卷（1979），第 73–82 页。印刷第 80 页末句。Erdős 与 Graham 在 1980 年专著印刷第 91 页将它写成问题。

## Mathematical value

Specifies the asymptotic size of the multiplicative gap between the two minima outside a set of natural density zero.

## 中文价值说明

刻画剔除自然密度零的指标后，这两个最小值的乘法差距能否趋于无穷。
