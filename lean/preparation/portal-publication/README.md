# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Benjamini–Kozma–Tzalik Conjecture 6 on a polynomial prefactor for the tile count

## Original statement

    For every integer $d\ge 1$, do there exist real numbers $C_d$ and $K_d>0$ and an integer $N_d\ge 1$ such that the following inequality holds for every integer $n\ge N_d$?
    
    $$t_{n,d}\le K_d\,n^{C_d}\,3^{n^d/3}$$

## Source or original work

    Itai Benjamini, Gady Kozma, and Elad Tzalik, The number of tiles of ℤᵈ, arXiv:2303.07956v2 [math.CO] (July 2026). Section 3, p. 5, Conjecture 6, first sentence. The definitions of the box and tile count appear in Section 1, p. 1.

## Definitions and assumptions

    For integers $n,d\ge 1$, write $[n]=\{1,\ldots,n\}$ and let $t_{n,d}$ count the subsets $S\subseteq[n]^d$ that tile $\mathbb{Z}^d$ by translation. Such a tiling consists of a set $T\subseteq\mathbb{Z}^d$ for which every $x\in\mathbb{Z}^d$ has a unique representation $x=s+z$ with $s\in S$ and $z\in T$. The constants $C_d$, $K_d$ and $N_d$ may depend on $d$.
