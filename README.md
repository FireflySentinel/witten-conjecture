# Witten’s conjecture relating Donaldson and Seiberg–Witten invariants

Qiyuan Gu · [Hexagon 2612.12505](https://hexagonmath.org/2612.12505) · [Paper (PDF)](paper/donaldson-series.pdf) · [LaTeX source](paper/donaldson-series.tex)

Witten’s formula recovers the Donaldson invariants of a four-manifold from its Seiberg–Witten invariants. The paper proves the formula and Donaldson simple type for every closed, connected, oriented smooth four-manifold $X$ with $b_1(X)=0$ and odd $b^+(X)\geq 3$.

## The Donaldson series

Fix a homology orientation. For every $w\in H^2(X;\mathbb Z)$ and $h\in H_2(X;\mathbb R)$, [Theorem 1.1](paper/donaldson-series.tex#L68) gives

$$
\mathcal D_X^w(h)
=2^{2-c(X)}e^{Q_X(h)/2}
\sum_{\mathfrak s\in\mathrm{Spin}^c(X)}
(-1)^{(w^2+wK_{\mathfrak s})/2}
\mathrm{SW}_X(\mathfrak s)e^{\langle K_{\mathfrak s},h\rangle}.
$$

Here $K_{\mathfrak s}=c_1(\mathfrak s)$, $Q_X$ is the intersection form, and $c(X)=(\chi(X)+\sigma(X))/4-(2\chi(X)+3\sigma(X))$.

## Basic classes and torsion

Distinct $\mathrm{Spin}^c$ structures can give the same exponential in the series. [Theorem 1.2](paper/donaldson-series.tex#L84) determines which exponents survive after their coefficients are added. The paper gives a projective surface on which cancellation removes a nonzero real cohomology class.

## Superconformal simple type and the number of basic classes

The [companion paper](paper/superconformal.pdf) proves the superconformal simple type conjecture of Mariño, Moore and Peradze for closed four-manifolds with $b^+>1$ and arbitrary first Betti number.

[Theorem 1.3](paper/superconformal.tex#L122) shows how torsion affects the count of basic classes. For every even $q\geq 6$, the examples have $H_1(X;\mathbb Z)=\mathbb Z/3$, $\chi_h=q$ and $c_1^2=0$. The proposed lower bound is $q/2$ pairs, yet there are exactly two. Their contributions cancel completely in real cohomology. The bound holds whenever the real Seiberg–Witten series is nonzero.

[LaTeX source](paper/superconformal.tex) · [Zenodo](https://doi.org/10.5281/zenodo.25808951)
