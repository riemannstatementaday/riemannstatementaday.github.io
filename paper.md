# The Riemann Hypothesis, read from its Lean proof

A reader's account of Levent Alpöge's formal proof, assembled from the statements read on [Riemann Statement a Day](https://riemannstatementaday.github.io/). Drafted by Claude (AI) and edited by the site's maintainers. It is not Alpöge's exposition and has not been refereed; where it and the Lean source disagree, the Lean source wins.

Last updated 2026-12-01. Live version: https://riemannstatementaday.github.io/#paper


## §1. Introduction

*Draft.*

In 2026 Levent Alpöge announced a formal proof of the Riemann Hypothesis in Lean, built on Mathlib. Its main theorem has the type of Mathlib's `RiemannHypothesis`, and the Lean kernel has checked every step. What a kernel check does not give is an account a mathematician can read. This paper is an attempt at one.

It is written from the outside in. Each section is assembled from statements of the reading blueprint ([chrisflav/riemann-blueprint](https://github.com/chrisflav/riemann-blueprint)) that have been read against the Lean source on this page, and it follows the order in which the formal proof uses them. A statement enters the paper only after someone has read it; each section lists the statements it draws on, and each of those links to its readings, including the concerns and the places readers got stuck.

**Two formal proofs.** On 25 November 2026 Luke Sernau, with colleagues at Anthropic and Claude, released a much shorter Lean proof of the same theorems, based on Alpöge's: [lsernau/grh-lean](https://github.com/lsernau/grh-lean), about 300,000 lines in its readable edition against about 17 million for the original, under the Apache 2.0 license. It comes with a [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md) and a module note at the head of every file. Its argument is more direct, and it is the better route to a readable proof, so from §4 on this paper follows the shorter proof. §3 records the original route as the blueprint describes it.

The original proof has the following overall shape.

1. The Riemann Hypothesis follows from the non-vanishing of all Dirichlet $L$-functions on the half-plane $\mathrm{Re}\,s > 1/2$, by the functional equation (§2).
2. That non-vanishing follows from the existence of Galois representations attached to polarized automorphic representations of unitary type, together with a weak system of local parameters (§3).
3. Those Galois representations bound Tate–Shafarevich groups along a $2$-power cyclotomic tower. With theta lifts and the Siegel–Weil formula for families of definite unitary groups, the bound controls a weighted prime sum over short windows with square-root error, and Landau's theorem turns this into a zero-free half-plane.

The shorter proof keeps step 1 and replaces steps 2 and 3 by a single estimate:

4. For a prime $d$ in a suitable residue class, a weighted sum over the primes inert in $\mathbb{Q}(\sqrt{-d})$ has error at most $y^{-1/2+\varepsilon}$, and a one-sided criterion of Landau's type turns this into the half-plane (§4).
5. That error bound comes from comparing the size of a Gram determinant of theta lifts with its forced divisibility by the inert primes (§5), through three theorems (§6).

**Conventions.** $\chi$ is a Dirichlet character modulo $N \ge 1$, $\chi^*$ the primitive character inducing it, $L(\chi, s)$ its $L$-function, and $\zeta(s) = L(1, s)$ with $1$ the character modulo $1$. Lean names appear in `code` only to say where to look; the mathematics is meant to stand without them.

**Status.** This is a reader's account drafted by Claude (an AI) from the readings on this page and edited by the page's owner. It is not Alpöge's exposition, it has not been refereed, and sections marked *Draft* rest in part on readings no person has checked yet.


## §2. The statement, and its reduction to a half-plane

*Checked against the Lean.*

## What is proved

> **Theorem 2.1 (Riemann Hypothesis).** If $\zeta(s) = 0$, $s \ne 1$, and $s$ is not one of the trivial zeros $-2, -4, -6, \dots$, then $\mathrm{Re}\,s = 1/2$.

This is exactly Mathlib's definition [The Riemann Hypothesis](https://riemannstatementaday.github.io/#def-riemann-hypothesis), and the formal proof's main theorem has that type. Everything below proves it from a single statement about all Dirichlet $L$-functions.

> **Definition 2.2.** *Dirichlet $L$-functions do not vanish right of the critical line* if for every $N \ge 1$, every character $\chi$ modulo $N$, primitive or not, and every $s$ with $\mathrm{Re}\,s > 1/2$, we have $L(\chi, s) \ne 0$, except at the pole $\chi = 1$, $s = 1$.

See [Non-vanishing right of the critical line](https://riemannstatementaday.github.io/#def-nonvanishing-half-plane). The rest of the proof, from §3 on, is devoted to:

> **Theorem 2.3 (GRH, half-plane form).** Dirichlet $L$-functions do not vanish right of the critical line.

In the formal proof this theorem is closed: it is derived from statements that are themselves proved, and no hypothesis is left open at the top [GRH, half-plane form](https://riemannstatementaday.github.io/#thm-half-plane).

## From the half-plane to the critical line

Two classical facts do the rest.

*Primitive characters suffice.* If $\chi$ modulo $N$ is induced by $\chi^*$, then
$$L(\chi, s) = L(\chi^*, s) \prod_{p \mid N} \bigl(1 - \chi^*(p)\,p^{-s}\bigr),$$
and for $\mathrm{Re}\,s > 0$ each factor is nonzero, since $|\chi^*(p)\,p^{-s}| < 1$. So zeros of $L(\chi, s)$ with $\mathrm{Re}\,s > 0$ are zeros of $L(\chi^*, s)$ [Primitive characters suffice](https://riemannstatementaday.github.io/#thm-primitive-suffice).

*Reflection.* For primitive $\chi$ the completed $L$-function $\Lambda(\chi, s)$, which is $L(\chi, s)$ times a gamma factor $\Gamma_{\mathbb{R}}(s)$ or $\Gamma_{\mathbb{R}}(s+1)$ according to parity, satisfies a functional equation relating $\Lambda(\chi, s)$ to $\Lambda(\bar\chi, 1 - s)$, and the gamma factor does not vanish for $\mathrm{Re}\,s > 0$.

> **Corollary 2.4 (GRH for primitive characters).** If $\chi$ is primitive, every zero of $L(\chi, s)$ with $0 < \mathrm{Re}\,s < 1$ has $\mathrm{Re}\,s = 1/2$.

*Proof.* Let $L(\chi, s) = 0$ with $0 < \mathrm{Re}\,s < 1$. If $\mathrm{Re}\,s > 1/2$, Theorem 2.3 is contradicted. If $\mathrm{Re}\,s < 1/2$, the gamma factor is nonzero, so $\Lambda(\chi, s) = 0$; by the functional equation $\Lambda(\bar\chi, 1-s) = 0$, so $L(\bar\chi, 1 - s) = 0$ with $\mathrm{Re}(1-s) > 1/2$, and $\bar\chi$ is primitive, again contradicting Theorem 2.3. ∎ [GRH for primitive characters](https://riemannstatementaday.github.io/#thm-critical-line-primitive)

Combining the two facts gives the critical-strip form for every character, primitive or not [GRH, critical-strip form](https://riemannstatementaday.github.io/#thm-critical-line).

## Back to ζ

Taking $\chi = 1$ modulo $1$ in Theorem 2.3 gives $\zeta(s) \ne 0$ for $\mathrm{Re}\,s > 1/2$, $s \ne 1$ [Zeta does not vanish right of the line](https://riemannstatementaday.github.io/#lem-zeta-nonvanishing). For $\mathrm{Re}\,s < 1/2$ use the functional equation of $\zeta$ in the form
$$\zeta(s) = 2\,(2\pi)^{-(1-s)}\,\Gamma(1-s)\,\cos\!\bigl(\pi(1-s)/2\bigr)\,\zeta(1-s).$$
If $\zeta(s) = 0$ and $s$ is not a trivial zero, then $\Gamma(1-s)$ and the power of $2\pi$ are nonzero; the cosine vanishes only at $s = 0, -2, -4, \dots$, and $s = 0$ is not a zero because $\zeta(0) = -1/2$. So $\zeta(1-s) = 0$ with $\mathrm{Re}(1-s) > 1/2$, which is impossible. This proves Theorem 2.1 [The Riemann Hypothesis](https://riemannstatementaday.github.io/#thm-riemann-hypothesis).

This step of the formal proof uses only Mathlib: the argument is the textbook one, and all the depth lies in Theorem 2.3.

Drawn from: [def-riemann-hypothesis](https://riemannstatementaday.github.io/#def-riemann-hypothesis), [def-nonvanishing-half-plane](https://riemannstatementaday.github.io/#def-nonvanishing-half-plane), [def-zeros-on-line](https://riemannstatementaday.github.io/#def-zeros-on-line), [lem-zeta-nonvanishing](https://riemannstatementaday.github.io/#lem-zeta-nonvanishing), [thm-primitive-suffice](https://riemannstatementaday.github.io/#thm-primitive-suffice), [thm-critical-line-primitive](https://riemannstatementaday.github.io/#thm-critical-line-primitive), [thm-critical-line](https://riemannstatementaday.github.io/#thm-critical-line), [thm-half-plane](https://riemannstatementaday.github.io/#thm-half-plane), [thm-riemann-hypothesis](https://riemannstatementaday.github.io/#thm-riemann-hypothesis)


## §3. The outline: from Galois representations to the half-plane

*Draft.*

Theorem 2.3 is proved by a chain of reductions. This section states the links; later sections prove them.

## Two inputs

*Galois representations.* Let $E$ be a CM field, $l$ a prime and $\iota : \bar{\mathbb{Q}}_l \cong \mathbb{C}$. A *polarized pair* $(\pi, \chi)$ on $\mathrm{GL}_a(\mathbb{A}_E)$ is a regular algebraic cuspidal representation $\pi$ with a character $\chi$ such that $\pi^\vee \cong \pi^c \otimes (\chi \circ N)$, with the sign condition $\chi_v(-1) = (-1)^a$ at real places. *Polarized pairs have Galois representations* if each has a semisimple $r : G_E \to \mathrm{GL}_a(\bar{\mathbb{Q}}_l)$ with the expected Hodge–Tate weights and a weakened local–global compatibility [Galois representations of polarized representations](https://riemannstatementaday.github.io/#def-galois-reps-polarized). This is the theorem of Harris–Taylor, Shin, Chenevier–Harris, Barnet-Lamb–Gee–Geraghty–Taylor and Caraiani, in a weakened form.

*Local parameters.* For each $p$-adic field $F$, a *system of local parameters* assigns a Weil–Deligne representation to every irreducible smooth representation of $\mathrm{GL}_n(F)$. It is the local Artin map on characters, respects the Langlands classification and twists by $|\det|^s$, is fully compatible on *good* representations (characters and twists of depth-zero cuspidals), and on a depth-zero cuspidal built from a regular character $\theta$ of $\mathbb{F}_{g^n}^\times$ has the expected tame parameter [Local parameters](https://riemannstatementaday.github.io/#def-local-parameters). Such a system exists, by a direct construction [Local parameters exist](https://riemannstatementaday.github.io/#thm-local-parameters-exist).

This is much weaker than the local Langlands correspondence: other cuspidals get an arbitrary parameter of the right dimension [This is not the local Langlands correspondence](https://riemannstatementaday.github.io/#rem-local-parameters-weak). Since the Lean kernel accepted the whole proof with this weak notion, the formal proof never needs more. Whether every informal proof in the blueprint respects the same limit is still an open reading task.

## The chain

> **Theorem 3.1 (GRH from Galois representations).** If polarized pairs have Galois representations, Dirichlet $L$-functions do not vanish right of the critical line.

In the formal proof the hypothesis of Theorem 3.1 is itself proved, which is how Theorem 2.3 is closed [GRH from Galois representations](https://riemannstatementaday.github.io/#thm-grh-from-galois). The proof of Theorem 3.1 passes through three statements.

1. *A Tate–Shafarevich bound.* The Galois representations bound the total length of Tate–Shafarevich groups along a $2$-power cyclotomic tower, with exponent $401$ [The Tate–Shafarevich bound](https://riemannstatementaday.github.io/#def-sha-bound). Roughly: for primes $q \equiv 3 \bmod 8$ and $d \equiv 7 \bmod 16$ with $q \mid d + 1$, with $\log q$ and $\log d$ of size about $Y^{\varepsilon/5}$ and $Y^{\varepsilon/5}\log^2 Y$, and every odd $p \le Y^{\varepsilon/5}$ dividing $d + 1$, the sum of these lengths over levels $1 \le e < \lfloor x^{401} \rfloor$ is at most $e^{x^\varepsilon/2}$, for $\varepsilon < 1/52$ and $x \in [Y, Y^2]$.
2. *GRH from the bound* [GRH from the Tate–Shafarevich bound](https://riemannstatementaday.github.io/#thm-grh-from-sha-bound). Galois representations, local parameters and the Tate–Shafarevich bound together give Theorem 2.3. The published results this step also needs are derived inside the proof, not assumed.
3. *Families of definite unitary groups* [GRH from families of unitary groups](https://riemannstatementaday.github.io/#thm-grh-from-theta-integrals), [Zero-freeness from families](https://riemannstatementaday.github.io/#thm-zero-free-from-families). With theta lifts, periods and the Siegel–Weil formula for suitable families, the bound controls a weighted sum of the von Mangoldt function over windows $[Y, Y^{3/2}]$ with square-root error, giving zero-freeness for every primitive character, and then for all characters by §2.

**A gap in the account.** The formal version of step 3 also takes, as hypotheses, three results proved elsewhere in the argument: agreement of theta integrals, a local matching statement, and a covolume bound. The blueprint's statement of that step does not mention them. A reader of this section should know the chain runs through those chapters too; see the concern logged on [GRH from families of unitary groups](https://riemannstatementaday.github.io/#thm-grh-from-theta-integrals).

**Not yet read.** The exact local–global conditions in the Galois-representation hypothesis were not checked in the first reading (see the wall logged on [Galois representations of polarized representations](https://riemannstatementaday.github.io/#def-galois-reps-polarized)), so this section is a draft.

Drawn from: [thm-grh-from-galois](https://riemannstatementaday.github.io/#thm-grh-from-galois), [def-galois-reps-polarized](https://riemannstatementaday.github.io/#def-galois-reps-polarized), [def-local-parameters](https://riemannstatementaday.github.io/#def-local-parameters), [rem-local-parameters-weak](https://riemannstatementaday.github.io/#rem-local-parameters-weak), [thm-local-parameters-exist](https://riemannstatementaday.github.io/#thm-local-parameters-exist), [def-sha-bound](https://riemannstatementaday.github.io/#def-sha-bound), [thm-grh-from-sha-bound](https://riemannstatementaday.github.io/#thm-grh-from-sha-bound), [thm-grh-from-theta-integrals](https://riemannstatementaday.github.io/#thm-grh-from-theta-integrals), [thm-zero-free-from-families](https://riemannstatementaday.github.io/#thm-zero-free-from-families)


## §4. The shorter proof, I: from one prime sum to the half-plane

*Checked against the Lean.*

The shorter proof reduces Theorem 2.3 to an upper bound for one sum over primes. This section states the reduction and proves the last step; the two inputs it uses are named at the end. Everything here was read against the Lean source of [lsernau/grh-lean](https://github.com/lsernau/grh-lean) at commit `72fead1`.

## The prime sum

Fix a modulus $q_0$ divisible by $8$ and a prime $d \equiv 7 \pmod 8$ prime to $q_0$. Write $\chi_d(n) = (n/d)$ for the Legendre symbol and $\Lambda$ for the von Mangoldt function, and put
$$\lambda(n) = \Lambda(n)\,(1 - \chi_d(n)) \text{ if } n \equiv 1 \pmod{q_0}, \qquad \lambda(n) = 0 \text{ otherwise}.$$
The factor $1 - \chi_d(n)$ is $0$, $1$ or $2$. At a prime power $p^h$ with $p \ne d$ it is $2$ when $p$ is inert in $K = \mathbb{Q}(\sqrt{-d})$ and $h$ is odd, and $0$ otherwise. So the sum below counts odd powers of inert primes, each twice. Let
$$S(y) = \sum_{n \le y} \lambda(n)\Big(\frac1n - \frac1y\Big), \qquad R(y) = S(y) - \frac{\log y}{\varphi(q_0)} - c,$$
where $c$ is the constant for which $R(y) \to 0$. In Lean, $R$ is `primeRemainder d q₀` ([PrimeError](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean)).

The weight $1/n - 1/y$ has a simple Mellin transform, so $R$ is governed by the logarithmic derivatives of the $L(s, \psi)$ and of their quadratic twists $L(s, \psi\chi_d)$, for $\psi$ modulo $q_0$. Because the condition $n \equiv 1 \pmod{q_0}$ gives every character $\psi$ the same weight, the zeros of the $L(s, \psi)$ enter with one sign and cannot cancel one another. The zeros of the twists enter with the opposite sign.

## The one-sided criterion

> **Theorem 4.1 (one-sided criterion).** Let $8 \mid q_0$, let $d_0 \equiv 7 \pmod 8$ be prime to $q_0$, and let $\beta > 1/2$. Suppose that for every prime $d \equiv d_0 \pmod{q_0}$ the remainder satisfies $R(x) \le x^{\beta - 1}$ for all large $x$. Then $L(\rho, \psi) \ne 0$ for every character $\psi$ modulo $q_0$ and every $\rho \ne 1$ with $\mathrm{Re}\,\rho > \beta$.

This is `New.LFunction_ne_zero_of_primeRemainder_le` ([Criterion](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/Criterion.lean)). Only an *upper* bound is assumed: that is Landau's principle (1905). A zero off the line would make the error oscillate in both directions with amplitude $x^{\mathrm{Re}\,\rho - 1}$, so a one-sided bound already rules it out, as long as nothing of the opposite sign hides it.

*How the proof goes.* Fix $\rho$. First choose a prime $d$ in the class for which none of the twisted $L$-functions $L(s, \psi\chi_d)$ vanishes in the box $\mathrm{Re}\,s \ge \beta$, $|\mathrm{Im}\,s| \le |\mathrm{Im}\,\rho|$; most $d$ qualify, by a zero-density estimate for quadratic twists. In that box the transform $\int_0^\infty R(e^v)\,e^{(1-s)v}\,dv$ continues meromorphically, and its residue at $s$ is $n(s) / (\varphi(q_0)\,s(1-s))$, where $n(s) \ge 0$ counts the zeros at $s$ of all the $L(s, \psi)$, $\psi$ modulo $q_0$, with multiplicity. The one-sided bound and Landau's lemma on transforms of functions bounded on one side then force $n(\rho) = 0$.

The full proof is below. The box is what removes the circularity: the twists could only hide a zero of some $L(s, \psi)$ by having zeros near it themselves, and $d$ was chosen so that they have none there.

## The bound, and the theorem

> **Theorem 4.2 (the one-sided bound).** Let $18480 \mid q_0$, let $d \equiv q_0/2 - 1 \pmod{q_0}$ be prime, and let $\varepsilon > 0$. Then $R(y) \le y^{-1/2 + \varepsilon}$ for all large $y$.

This is `New.eventually_primeRemainder_le_rpow` ([OneSidedBound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean)). It is the heart of the proof, and §5 and §6 are about it. The modulus $18480 = 16 \cdot 3 \cdot 5 \cdot 7 \cdot 11$ comes from the construction: it makes $d \equiv 7 \pmod 8$, it makes $2$ and $3$ split in $K$, and it puts the roots of unity of order $5040 = 7!$ into the cyclotomic field used later. ([Rubinstein's outline](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf) notes that the factor $11$ is not needed.)

> **Theorem 4.3 (GRH, half-plane form).** Theorem 2.3 holds.

*Proof.* Let $\chi$ be a character modulo $q$ and $\mathrm{Re}\,\rho > 1/2$, with $\rho \ne 1$ if $\chi$ is principal. If $\rho = 1$, $L(1, \chi) \ne 0$ by Dirichlet's theorem. Otherwise choose $\beta$ with $1/2 < \beta < \mathrm{Re}\,\rho$. Put $q_0 = 18480\,q$ and $d_0 = q_0/2 - 1 = 9240\,q - 1$; then $d_0$ is odd and $q_0 = 2(d_0 + 1)$, so $d_0$ is prime to $q_0$, and $d_0 \equiv 7 \pmod 8$. For every prime $d \equiv d_0 \pmod{q_0}$, Theorem 4.2 with $\varepsilon = \beta - 1/2$ gives $R(x) \le x^{\beta - 1}$ for large $x$. Theorem 4.1, applied to the character modulo $q_0$ induced by $\chi$, gives $L(\rho, \chi') \ne 0$. Inducing multiplies $L(s, \chi)$ by finitely many factors $1 - \chi(p)p^{-s}$, so $L(\rho, \chi) \ne 0$. ∎

This is `New.grh`, and with §2 it gives the Riemann Hypothesis: `riemannHypothesis` in [Main.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Main.lean) is `New.zeta_zeros_on_line New.grh`.

## Proof of Theorem 4.1

Everything in this subsection was read against [PrimeError](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean), [Criterion](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/Criterion.lean) and [Landau](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/Landau.lean), except where it says otherwise.

*Notation.* For a Dirichlet character $\chi$ let $E_\chi(s)$ be $L(s, \chi)$, multiplied by $s - 1$ when $\chi$ is principal; $E_\chi$ is entire (`entireL`). Write $\mathrm{ord}_s E_\chi \ge 0$ for its order of vanishing at $s$, and $\varphi = \varphi(q_0)$. Each $\psi$ modulo $q_0$ has the twist $\psi\chi_d$, a character modulo $q_0 d$. Since $d \nmid q_0$ and $\chi_d$ is not trivial, no twist is principal.

> **Lemma 4.4 (the Dirichlet series).** Let $d$ be an odd prime not dividing $q_0$. For $\mathrm{Re}\,s > 1$,

$$\sum_{n \ge 1} \frac{\lambda(n)}{n^s} = \frac{s}{\varphi\,(s-1)} + G(s), \qquad G(s) = \frac{1}{\varphi}\Big(\sum_{\psi \bmod q_0}\Big(\frac{E'_{\psi\chi_d}}{E_{\psi\chi_d}}(s) - \frac{E'_{\psi}}{E_{\psi}}(s)\Big) - 1\Big).$$

*Proof.* By orthogonality, $\sum_\psi \psi(n)$ is $\varphi$ if $n \equiv 1 \pmod{q_0}$ and $0$ otherwise, so $\lambda(n) = \frac{1}{\varphi}\sum_\psi \big(\psi(n) - \psi\chi_d(n)\big)\Lambda(n)$. For any character, $\sum_n \chi(n)\Lambda(n)n^{-s} = -\frac{L'}{L}(s, \chi)$, and this is $-\frac{E'_\chi}{E_\chi}(s)$, plus $\frac{1}{s-1}$ when $\chi$ is principal. Only $\psi = 1$ is principal, so the series is $\frac{1}{\varphi}\big(\frac{1}{s-1} + \sum_\psi (\frac{E'_{\psi\chi_d}}{E_{\psi\chi_d}} - \frac{E'_\psi}{E_\psi})\big)$. Finally $\frac{1}{s-1} = \frac{s}{s-1} - 1$. ∎ (`LSeries_lambdaKResidueClass_eq_add_logDerivMean`)

> **Lemma 4.5 (the transform).** Let $c = \mathrm{Re}\,G(1)$. For $\mathrm{Re}\,s > 2$,

$$\int_0^\infty R(e^v)\,e^{(1-s)v}\,dv \;=\; \int_1^\infty R(y)\,y^{-s}\,dy \;=\; \frac{1}{s-1}\Big(\frac{G(s)}{s} - c\Big).$$

*Proof.* Write $R(y) = A(y) - B(y) - \frac{\log y}{\varphi} - c$ with $A(y) = \sum_{n \le y} \lambda(n)/n$ and $B(y) = \frac{1}{y}\sum_{n \le y}\lambda(n)$, and let $F(s) = \sum \lambda(n) n^{-s}$. Partial summation gives $\int_1^\infty A(y)y^{-s}\,dy = \frac{F(s)}{s-1}$ and $\int_1^\infty B(y)y^{-s}\,dy = \frac{F(s)}{s}$. Also $\int_1^\infty y^{-s}\log y\,dy = \frac{1}{(s-1)^2}$ and $\int_1^\infty y^{-s}\,dy = \frac{1}{s-1}$. So the transform is $\frac{F(s)}{s(s-1)} - \frac{1}{\varphi(s-1)^2} - \frac{c}{s-1}$. By Lemma 4.4, $\frac{F(s)}{s(s-1)} = \frac{1}{\varphi(s-1)^2} + \frac{G(s)}{s(s-1)}$. The term $\log y/\varphi$ in $R$ is there to cancel the double pole. ∎ (`integral_primeRemainder`)

The right-hand side is meromorphic on $\mathbb{C}$, so it continues the transform. Its poles in $\mathrm{Re}\,s > 0$ are as follows.

- *There is no pole at $s = 1$.* No $E_\chi$ vanishes in $\mathrm{Re}\,s \ge 1$, so $G$ is analytic there. For real $s > 2$ the transform is real, hence so is $G(s)/s - c$, and by analytic continuation $G(1)$ is real. So $G(1) = c$ and the numerator vanishes at $1$. (`ofReal_re_logDerivMean_one`)
- *At $\rho \ne 1$ there is at most a simple pole.* $E'/E$ has a simple pole at each zero, with residue the order. So $G$ has residue $\frac{1}{\varphi}\sum_\psi(\mathrm{ord}_\rho E_{\psi\chi_d} - \mathrm{ord}_\rho E_\psi)$ at $\rho$, and the transform has residue
$$r(\rho) = \frac{n(\rho) - n_d(\rho)}{\varphi\,\rho\,(1-\rho)}, \qquad n(\rho) = \sum_{\psi}\mathrm{ord}_\rho E_\psi, \quad n_d(\rho) = \sum_\psi \mathrm{ord}_\rho E_{\psi\chi_d}.$$
(`isPolar_primeRemainder`)

The zeros of the $L(s, \psi)$ give residues of one sign and the zeros of the twists the other. Since $0 \le \lambda(n) \le 2\Lambda(n)$, there is also the crude bound $|R(e^v)| \le (|c| + 5)e^v$ for $v \ge 0$.

> **Lemma 4.6 (Landau).** Let $E$ be measurable with $|E(v)| \le Ce^v$ for $v \ge 0$. Suppose that $\Phi(s) = \int_0^\infty E(v)e^{(1-s)v}\,dv$ continues meromorphically to $\mathbb{C}$, with at most simple poles in $\mathrm{Re}\,s > 0$, of residue $r(s)$. Let $\beta > 0$. If $E(v) \le e^{(\beta - 1)v}$ for all large $v$ and $\mathrm{Re}\,r(x) \ge 0$ for every real $x > \beta$, then $r(\rho) = 0$ whenever $\mathrm{Re}\,\rho > \beta$.

*Proof.* Since $e^{(\beta-1)v} - E(v) \ge 0$ for large $v$, there are a constant $K$ and a positive measure $\mu$ such that $\Psi(s) = \frac{K}{s - \beta} - \Phi(s)$ equals the Laplace transform $\int e^{-s|v|}\,d\mu(v)$ for $\mathrm{Re}\,s$ large. Let $a$ be the larger of $\beta$ and the abscissa of convergence of this transform.

Suppose $a > \beta$. Near $a$, $\Psi$ has at most a simple pole, of residue $-r(a)$, whose real part is $\le 0$. For real $s$ decreasing to $a$, the transform of a positive measure is positive and increasing. A pole with residue of real part $\le 0$ cannot produce that, so the residue is $0$ and $\Psi$ is analytic at $a$. Landau's theorem says that the Laplace transform of a positive measure is not analytic at the real point of its abscissa of convergence. That is a contradiction.

Hence $a = \beta$. The transform converges and is analytic in $\mathrm{Re}\,s > \beta$, and agrees with $\Psi$ there, so $\Psi$ has no pole there and $r(\rho) = 0$. ∎ (`IsPolar.landau`, with Landau's theorem as `exists_Ioi_subset_integrableExpSet_of_analyticAt`; compare Montgomery–Vaughan, *Multiplicative Number Theory I*, Lemma 15.1.)

> **Lemma 4.7 (choice of $d$).** Let $8 \mid q_0$, let $d_0 \equiv 7 \pmod 8$ be prime to $q_0$, and let $\beta > 1/2$ and $H \ge 0$. Then there is a prime $d \equiv d_0 \pmod{q_0}$ such that no $L(s, \psi\chi_d)$, $\psi$ modulo $q_0$, vanishes in the box $\mathrm{Re}\,s \ge \beta$, $|\mathrm{Im}\,s| \le H$.

This is `exists_entireL_quadTwist_ne_zero` ([QuadraticTwist](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/QuadraticTwist.lean)). The last step of its proof was read; the zero-density estimate it uses was not. Call a prime $d$ of the class *bad* if some twist has a zero in the box, and write $\beta = 1/2 + 9\delta$. The estimate (`zero_density_quadTwist`) says that at most $O(X^{1 - \delta/2})$ bad primes are $\le X$. If every prime of the class were bad, partial summation would make $\sum \log p/p$ over the primes $p \equiv d_0 \pmod{q_0}$ converge. By Dirichlet's theorem that sum diverges, so some prime of the class is good.

The estimate itself, from its module note: a zero in the box forces an integral of the theta series of the twisted character to be large, by a three-lines argument against a mollifier. The mean of these integrals over $d$ is small: expand the square and apply the Pólya–Vinogradov inequality and quadratic reciprocity, $(n/d) = (-d/n^\circ)$ with $n^\circ$ the odd part of $n$, which is where $d \equiv 7 \pmod 8$ enters. Compare Jutila (1975) and Heath-Brown (1995) on mean values of real character sums.

*Proof of Theorem 4.1.* Fix $\psi$ modulo $q_0$, and $\rho \ne 1$ with $\mathrm{Re}\,\rho > \beta$.

1. By Lemma 4.7 with $H = |\mathrm{Im}\,\rho|$, choose a prime $d \equiv d_0 \pmod{q_0}$ whose twists have no zero in the box $\mathrm{Re}\,s \ge \beta$, $|\mathrm{Im}\,s| \le |\mathrm{Im}\,\rho|$. As $8 \mid q_0$, $d \equiv 7 \pmod 8$, and $d$ is prime to $q_0$.
2. In the box $n_d = 0$, so there $r(s) = n(s)/(\varphi\,s(1-s))$.
3. Apply Lemma 4.6 to $E(v) = R(e^v)$. Its bound $E(v) \le e^{(\beta-1)v}$ is the assumption $R(x) \le x^{\beta - 1}$, with $x = e^v$. For the sign condition, let $x > \beta$ be real: if $x < 1$, then $x(1-x) > 0$ and $n(x) \ge 0$, so $r(x) \ge 0$; if $x \ge 1$, no $E_\psi$ vanishes at $x$, so $n(x) = 0$.
4. So $r(\rho) = 0$. Since $\rho \ne 0, 1$, this gives $n(\rho) = 0$: no $E_\psi$ vanishes at $\rho$.
5. As $\rho \ne 1$, $E_\psi(\rho)$ is $L(\rho, \psi)$ or $(\rho - 1)L(\rho, \psi)$, so $L(\rho, \psi) \ne 0$. ∎

Only the sign of the residues at *real* points $x > \beta$ is used. A real zero of a twist would make $r(x)$ negative there, and Lemma 4.7 is what excludes it, together with the complex zeros near $\rho$.

## What this section does not prove

- *The zero-density estimate* behind Lemma 4.7 (`zero_density_quadTwist`) is only sketched above. It is classical in kind, but a written proof is still wanted.
- *Landau's theorem* on Laplace transforms of positive measures is quoted. It is proved in Lean.
- *The prime number theorem* in the progression, used in §5 at the point $x_1$, is quoted.
- *Theorem 4.2.* Everything that is new in the proof lies there; see §5 and §6.


## §5. The shorter proof, II: size against divisibility

*Draft.*

This section explains why Theorem 4.2 should be true, and how it is reduced to one inequality. It follows the module note of [MainInequality](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/MainInequality.lean), the [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md) and [Rubinstein's outline](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf), Steps 5–10. The first part describes the design of the argument. The part marked *checked* proves Theorem 4.2 from the three theorems stated in §6, as the Lean proof does.

## Chebyshev's principle

Chebyshev bounded $\psi(x) = \sum_{n \le x} \Lambda(n)$ from above by looking at one integer. The central binomial coefficient $\binom{2n}{n}$ is at most $4^n$, and every prime $p$ with $n < p \le 2n$ divides it. So $\sum_{n < p \le 2n} \log p \le n \log 4$. The principle: *a positive integer that is forced to be divisible by many primes, but is not too large, bounds a sum over those primes from above.* Comparing the size of $\binom{2n}{n}$ with its divisibility gives only a constant factor, because the divisibility of factorials by prime powers is rounded at every power of $p$. The new proof finds integers whose forced divisibility is rounded much less often, and it compares size with divisibility to leading order. The error of that comparison is what becomes $R(y)$.

## Where the divisibility comes from

Let $p$ be a prime inert in $K = \mathbb{Q}(\sqrt{-d})$. Elliptic curves with complex multiplication by the integers of $K$ have supersingular reduction at $p$. This forces high-order derivatives of the associated theta functions to be divisible by prescribed powers of $p$. The classical example is $K = \mathbb{Q}(i)$: the Taylor coefficients of the lemniscate sine of order at least $p$ are divisible by $p$ for every prime $p \equiv 3 \pmod 4$. The derivatives are algebraic numbers, so divisibility makes sense, and their Galois conjugates are again theta derivatives of conjugate lattices, so their size can be bounded at every complex embedding. The weight $1 - \chi_d$ of §4 is exactly the gain at odd powers of inert primes.

To compare size with divisibility at leading order, vectors of derivatives are measured in a Gaussian norm in which the monomial $z^j$ has squared length $j!$. Then a derivative of order $j$ is charged $\log j!$ plus a term linear in $j$. The constant in that linear term is the period of the lattice, which the Chowla–Selberg formula expresses through $\frac{L'}{L}(1, \chi_d)$ and Euler's constant; these are exactly the constants that appear in the expected value of the prime sum.

## One Gram determinant instead of one integer

A single algebraic number does not carry enough divisibility. The proof uses many vectors $v_1, \dots, v_n$ at once and the Gram determinant $\det(\langle v_i, v_j \rangle) > 0$. Hadamard's inequality bounds it from above by the product of the squared lengths. The product formula bounds it from below: its size at the complex places is at least its divisibility at the finite places. That is the higher-dimensional form of "a nonzero integer is at least $1$". In Lean these vectors form a *twisted lattice*, with an index (the divisibility gained) and a covolume (the size) ([TwistedLattice](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/TwistedLattice.lean)).

The vectors are theta lifts. Start with forms on a definite unitary group over the cyclotomic field $E = K(\zeta)$ of large degree, push them by Poincaré series into target forms on an indefinite unitary group, and lift along a chain of $m$ theta lifts to a definite group. Each lift differentiates, so each brings the inert-prime divisibility once more.

## The prime sums at the places of $E$ *(checked)*

The construction takes place over a CM field $E = K(\zeta_{q_1})$, where $q_1$ is a multiple of $q_0$ that grows with $x$. Its $f$ infinite places form a group $\Phi$ under the Galois action, written $\tau \mapsto n\tau$, and each place has a class modulo $q_0$. Let $\Phi_a$ be the places of class $1$, of which there are $f/\varphi(q_0)$, and let $\Phi_b$ be a chosen set of places of class $-1$.

The scales are integers $x$, $x_1$, $b$ with $(\log b)^{100} \le x$, $x^{10^6} \le x_1$ and $x_1^{10^6} \le b$; put $a = xb$. Each place carries a weight: $\kappa(\tau) = b = a/x$ on $\Phi_b$, and $a/x_1$ elsewhere. With $\Lambda_K(n) = \Lambda(n)(1 - \chi_d(n))$, the prime sum at $\tau$ is
$$s_{\mathrm{fin}}(y, \tau) = \sum_{n \le a}\Lambda_K(n)\,\big(y/n - \kappa(-n\tau)\big)_+ .$$
It measures the divisibility forced on a derivative of order $y$ at $\tau$.

Its expected value at $y = a$ is $s_{\mathrm{main}} = a\big(\log a - \frac{1}{f}\sum_{\tau \in \Phi}\log\kappa(\tau) + c_1\big)$, where $c_1 = \mathrm{Re}\,G_1(1)$ is the constant of §4 for the modulus $1$. The **total remainder** is $\mathrm{rem} = \sum_{\tau \in \Phi_a}\big(s_{\mathrm{fin}}(a, \tau) - s_{\mathrm{main}}\big)$.

> **Lemma 5.1 (two scales).** With $R_q$ the remainder of §4 for the modulus $q$,

$$\mathrm{rem} = a\,\Big(|\Phi_b|\,\big(R_{q_0}(x) - R_{q_0}(x_1)\big) + |\Phi_a|\,R_1(x_1)\Big).$$

*Proof.* For $\tau \in \Phi_a$, the place $-n\tau$ has class $-n$, so it lies in $\Phi_b$ only if $n \equiv 1 \pmod{q_0}$. Conversely, for such $n$, exactly $|\Phi_b|$ of the $\tau \in \Phi_a$ have $-n\tau \in \Phi_b$.

So in the sum over $\tau \in \Phi_a$, every $n$ appears $|\Phi_a|$ times with weight $a/x_1$. Each $n \equiv 1 \pmod{q_0}$ also gets $|\Phi_b|$ corrections, from weight $a/x_1$ to weight $a/x$.

Each resulting sum has the form $\sum_{n \le A}\lambda(n)(A/n - A/z)_+ = A\big(R_q(z) + \log z/\varphi(q) + c_q\big)$. The main terms $\log z/\varphi(q) + c_q$ add up exactly to $|\Phi_a|\,s_{\mathrm{main}}$. ∎ (`totalRemainder_eq`, [PrimeSums](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/PrimeSums.lean))

So an upper bound for $\mathrm{rem}$ bounds $R_{q_0}(x)$ from above, provided $R_{q_0}$ and $R_1$ are small at the much larger point $x_1$. They are, by the prime number theorem.

## The main inequality *(checked)*

> **Theorem 5.2 (main inequality).** $m\,\mathrm{rem} \le f\,a\log^5 b$.

This is `star_inequality` ([MainInequality](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/MainInequality.lean)). Its proof combines the three theorems of §6 with two elementary inequalities. Notation:

- $h \ge 0$ is the *main amount* (`mainAmount`): $mk$ times the sum over all places $\tau$ of $s_\infty(\kappa(\tau)) - s_{\mathrm{fin}}(\kappa(\tau), \tau)$. Here $s_\infty(j) = \log j! + j\log(M/\Omega)$ is the size charged to a derivative of order $j$, and $k$ is the rank of the source.
- $\dim$ is the dimension of the target space.
- $L = f a\log^4 b$ is the loss.
- $I = 10\log(1 + 2b^2)\,f a\log^3 b$ is the allowance for the index, per dimension.

The proof in six steps:

1. *Theorem B* gives a set $t$ of translates $g$ with $|t|\cdot\dim(\mathrm{source}) \le 5\dim\log(1 + 2b^2)$, such that the images of the source under the maps $g\mathfrak{p}$, $g \in t$, span at least $(1 - 4/b^2)\dim$ dimensions.
2. *Theorem A(a)* says the source is spanned by integral forms $\varphi$ that are **short**: for every $g$ and every automorphism $\sigma$ of $\mathbb{C}$, the lift $\Theta_1(g\mathfrak{p}\varphi)$ has squared length at most $\exp(h - m\,\mathrm{rem} + L)$ at $\sigma$. This is where $\mathrm{rem}$ enters.
3. Choose a basis $y_1, \dots, y_n$ of the span of the images of short forms under the $g\mathfrak{p}$, $g \in t$. By 1 and 2, $(1 - 4/b^2)\dim \le n \le \dim$; in particular $n \ge \dim/2$.
4. *Hadamard's inequality*: a Gram determinant is at most the product of the squared lengths. So the log-covolume of the lifts is at most $n(h - m\,\mathrm{rem} + L)$.
5. *Theorem A(b)*: the index of the family is at most $|t|\cdot\dim(\mathrm{source})\cdot 2fa\log^3 b \le \dim\cdot I$.
6. *Theorem C*, the lower bound from the product formula: covolume $+\,2\cdot$index $\ge \dim\,(h - 3L)$.

Steps 4–6 give $\dim(h - 3L) \le n(h - m\,\mathrm{rem} + L) + 2\dim I$. Since $h + L \ge 0$ and $n \le \dim$, we have $n(h + L) \le \dim(h + L)$, and the main amount cancels:
$$n\,m\,\mathrm{rem} \le \dim\,(4L + 2I).$$
Dividing by $n \ge \dim/2$ gives $m\,\mathrm{rem} \le 8L + 4I$. That is at most $fa\log^5 b$, because $\log b$ is enormous. ∎

The main amount is never evaluated: only $h \ge 0$ is used (`mainAmount_nonneg`). Its module note lists what else cancels inside Theorems A–C:

- the gains in the size of the chain, against the normalising factor of the Poincaré series;
- the period constant, against $c_1$ in $s_{\mathrm{main}}$;
- the excess size of each of the $m$ lifts, against $\log N$ for an auxiliary prime level $N$ chosen to absorb it.

## From the main inequality to Theorem 4.2 *(checked)*

Put Lemma 5.1 into Theorem 5.2 and divide by $a|\Phi_b|$. Since $f = \varphi(q_0)|\Phi_a|$ and $|\Phi_a| \le |\Phi_b|\log b$, this gives `Data.primeRemainder_le` ([OneSidedBound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean)):
$$R_{q_0}(x) \le \frac{\varphi(q_0)\log^6 b}{m} + |R_{q_0}(x_1)| + \log b\,|R_1(x_1)|.$$

Now fix $0 < \varepsilon < 1/100$. For each large integer $x$, the data can be chosen with:

- $m$ the least power of $2$ above $\sqrt x$, so $\sqrt x \le m \le 2\sqrt x$;
- $\log b \le 2x^{\varepsilon}$;
- $\log x_1 \ge x^{\varepsilon/12}$.

The prime number theorem in the progression, $|R_q(y)| \le (\log y)^{-B}$ for each fixed $B$ (`eventually_abs_primeRemainder_le`), makes $|R_{q_0}(x_1)|$ and $|R_1(x_1)|$ at most $x^{-2}$. The first term is at most $\varphi(q_0)(2x^\varepsilon)^6/\sqrt x$. So
$$R_{q_0}(x) \le (64\,\varphi(q_0) + 3)\,x^{-1/2 + 6\varepsilon}$$
for all large integers $x$ (`eventually_primeRemainder_natCast_le`). Since $R(y) - R(\lfloor y \rfloor) \le 26/y$, the bound passes to real $y$, and that is Theorem 4.2.

## Why the exponent is $1/2$

In the formal proof the exponent appears in one place: $R_{q_0}(x) \lesssim \log^6 b/m$, with $m \approx \sqrt x$ lifts and $\log b \le 2x^\varepsilon$. The proof of Theorem 5.2 above does not use the size of $m$ directly. That size enters through the data and Theorems A–C, whose error terms are proved for $m \le 2\sqrt x$.

[Rubinstein's outline](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf) (Step 10) gives the reason $m$ cannot be larger. Each lift adds the inert-prime divisibility once, a gain linear in $m$, while the bounds for the accumulated costs of the chain are quadratic in $m$. So $m \asymp \sqrt x$ is the largest number of lifts the error budget allows. That explanation has not yet been checked here against Theorems A–C.

## The scales

$q_0$ and $d$ are fixed, $x \to \infty$, and the other parameters are powers or exponentials of $x$: $m \in [\sqrt x, 2\sqrt x]$ lifts, ranks $r \approx x^5$, a number $T \approx x^{11}$ of places at which the derivatives are taken, a much larger cut-off $x_1 = \lfloor \exp(x^{\varepsilon/6}) \rfloor$ and a scale $b$ with $\log b \approx x^\varepsilon$. The full table is in §3 of the [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md).

**Status.** The subsections marked *(checked)* were read against the Lean source at commit `72fead1`: `totalRemainder_eq`, `star_inequality`, `Data.primeRemainder_le`, `eventually_primeRemainder_natCast_le` and `eventually_primeRemainder_le_rpow`. They use Theorems A–C (§6) exactly as stated. The other subsections describe the design of the construction from the module notes and Rubinstein's outline, and have not been read against the proofs.


## §6. The shorter proof, III: the objects and the three theorems

*Checked against the Lean.*

The main inequality of §5 rests on three theorems. This section fixes the objects they speak about and states them as they are stated in Lean. The next three sections prove them: §7 proves Theorem A, §8 proves Theorem B and §9 proves Theorem C. Each proof is complete at its top level and was read against the Lean source. Each also uses deeper results, called *inputs*, which are stated there in a box and marked as not yet proved here.

## The objects

The data fix a CM field $E$ with $f$ infinite places, the scales $x, x_1, b$ and $a = xb$ of §5, a number $m$ of lifts, and a rank $r$; the source has rank $k = r + 1 - m$. Write $u = fa\log^3 b$ for the *unit of loss* (`errorUnit`).

- **Source.** $S$ is the space of source forms, of dimension $D_X$. The *source* proper is its subspace $S_{\mathrm{ram}}$ of ramified source forms. It misses at most a share $f/(N - 1) \le b^{-8}$ of $S$, where $N$ is an auxiliary prime level; in particular $D_X \le 2\dim S_{\mathrm{ram}}$ (`finrank_sourceForm_le_two_mul`).
- **Target.** A finite group $\bar G = \prod_w GL_r(\mathbb{F}_w)$, over chosen places $w$ above the two level primes, acts on the forms on the indefinite space $Y_0$. A central idempotent $e_0$ of its group algebra projects onto the *good* forms. They make up the target $T$, of dimension $d$ (`targetDim`).
- **Poincaré map.** $\mathcal{P}$ sends source forms to forms on $Y_0$.
- **Lifts.** For each $m$-fold twist $\xi$, a character with modulus $Q(\xi)$, the map $\Theta_\xi$ is the chain of $m$ theta lifts from $Y_0$ to a definite space $Y_m$, twisted by $\xi$. $\Theta_1$ is the untwisted chain.
- **The maps $s\mathfrak{p}$.** For $s \in \bar G$, put $s\mathfrak{p} = c_B\,c_{ss}^{-1}\,|\bar G|\,e_0\,s\,\mathcal{P}$, a map from $S_{\mathrm{ram}}$ to $T$ (`normalizedPoincare s`). Here $c_{ss} \ne 0$ is the constant of the seesaw identity and $c_B > 0$ is a rational normalising factor, both defined in §7.

The target is a *twisted lattice* (`targetLattice`). Let $\iota$ run over the pairs of a prime $\ell$ and an isomorphism $\mathbb{C} \cong \bar{\mathbb{Q}}_\ell$, written $\iota \mid \ell$.

- A target form $y$ is *integral at* $\iota$ if $\Theta_\xi y$ is integral at $\iota$ for every $m$-fold twist $\xi$ with $\mathrm{Nm}\,Q(\xi)$ prime to $\ell$.
- A family $y_1, \dots, y_n$ has *index at most* $\delta$ if there are $e_\ell \ge 0$ with $\sum_\ell e_\ell\log\ell \le \delta$, and at each $\iota \mid \ell$ a matrix that is integral at $\iota$, has determinant of valuation at most $e_\ell$, and takes the family to forms integral at $\iota$. This measures divisibility.
- It has *covolume at most* $c$ if, for every automorphism $\sigma$ of $\mathbb{C}$, the Gram determinant of the conjugates $\sigma\Theta_1 y_i$ is at most $e^c$. This measures size.

Write $\Vert\Theta_1 y\Vert_\sigma^2$ for the squared length of the conjugate of $\Theta_1 y$ by $\sigma$ (`normSqAt`). As in §5, $h \ge 0$ is the main amount and $\mathrm{rem}$ the total remainder.

## The statements

> **Theorem A (short forms).** (a) The source $S_{\mathrm{ram}}$ is spanned by forms $\varphi$ that are integral at every $\iota$ and satisfy $\Vert\Theta_1(s\mathfrak{p}\,\varphi)\Vert_\sigma^2 \le \exp(h - m\,\mathrm{rem} + fa\log^4 b)$ for all $s \in \bar G$ and all automorphisms $\sigma$ of $\mathbb{C}$. (b) Let $t \subseteq \bar G$ be finite. A family of target forms $s\mathfrak{p}\,\varphi$, with $s \in t$ and $\varphi \in S_{\mathrm{ram}}$ integral at every $\iota$, has index at most $|t|\cdot\dim S_{\mathrm{ram}}\cdot 2u$.

Lean: `span_short_integralRamified_eq_top` and `indexLe_normalizedPoincare` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)).

> **Theorem B (enough forms).** $d \ge 1$, and there is a set $t \subseteq \bar G$ with $|t|\cdot\dim S_{\mathrm{ram}} \le 5d\log(1 + 2b^2)$ such that the images $s\mathfrak{p}(S_{\mathrm{ram}})$, $s \in t$, together span at least $(1 - 4/b^2)\,d$ dimensions.

Lean: `enough_forms` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)).

> **Theorem C (integral forms are long).** Let $y_1, \dots, y_n$ be linearly independent target forms with $n \ge (1 - 4/b^2)\,d$, of index at most $\delta$ and covolume at most $c$. Then $c + 2\delta \ge d\,(h - 3fa\log^4 b)$.

Lean: `integral_forms_long` ([LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean)).

§5 shows how the three combine. Theorem A bounds the covolume from above, through Hadamard's inequality, and bounds the index. Theorem B supplies enough forms. Theorem C bounds the covolume from below. The main amount $h$ cancels and leaves $m\,\mathrm{rem} \le fa\log^5 b$.

## What the three theorems rest on

The development sorts its background into `Lib` (results classed as known in the literature, often in a weaker form that suffices here) and `New` (the argument). `Lib` has about 177,000 lines, `New` about 122,000. Among the background: class field theory and Artin reciprocity; $\ell$-adic and Hodge cohomology; Galois representations of eigenforms, matched with Hecke polynomials for most Frobenius elements only; $p$-adic Hodge theory and Kisin modules; Shimura varieties; the Siegel–Weil and Rallis inner product formulas; a simple trace formula; a Chowla–Selberg formula; and primes in progressions. The [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md), §1, names the file for each, and [INDEX.md](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/INDEX.md) gives sources.

A human-readable proof will need either a written proof of each of these in the form used, or a precise citation of a published theorem that implies it. Matching each weakened `Lib` statement with the literature is a reading task in its own right.


## §7. Proof of Theorem A: short forms

*Draft.*

This section proves Theorem A of §6. The top-level argument follows [ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean) and was read against it. The four inputs are stated as the Lean development states them. Their proofs are among the largest parts of the development and are not written here yet.

## The inputs

Each twist $\vartheta$ has two chains of lifts that end on the definite space $Y_m$. The *lower chain* $\iota_\vartheta$ lifts forms on $Y_0$ by $m$ theta lifts. The *composite lift* $B_{\vartheta,\Psi}$ lifts a source form along the upper spaces $X_0 \to X_m$, with Schwartz data glued from a *chain datum* $\Psi$, and restricts it to $Y_m$. The upper chain is a finite matrix of derivatives of CM theta functions, so its size and its divisibility can be computed term by term.

> **Input A1 (seesaw identity).** There is a constant $c_{ss} \ne 0$ such that every twist $\vartheta$ has a chain datum $\Psi$ with $\iota_\vartheta(\mathcal{P}\varphi) = c_{ss}\,B_{\vartheta,\Psi}\,\varphi$ for all ramified source forms $\varphi$. (`seesaw_identity`, `New/UpperBound/Seesaw`; statement read.)

> **Input A2 (size of the composite lift).** Let $\Psi$ be a chain datum for the trivial twist. If every value of $\sigma\varphi$ has squared norm at most $e^{B}$, then every value of the $\sigma$-conjugate of $B_{1,\Psi}\,\varphi$ has squared norm at most $e^{B + \beta}$, where $\beta = h - m\,\mathrm{rem} + 2\sum_\ell g^+_\ell\log\ell + u$. The sum runs over the primes $\ell < x_1$ that do not split in $K$, and $g^+_\ell$ is the divisibility asked of the chain at $\ell$ (`gain`). (`weylNormSq_compositeLift_le`, `New/UpperBound/Size`; statement read.)

> **Input A3 (divisibility of the composite lift).** There are numbers $\mathrm{err}_\ell \ge 0$ that vanish unless $\ell = N$ or $\ell < x_1$ is non-split, with $\sum_\ell \mathrm{err}_\ell\log\ell \le u$ over every finite set of primes. At each $\iota \mid \ell$ there is a submodule $S_\iota$ of the integral ramified source forms, of colength dividing $\ell^{j}$ with $j \le \mathrm{err}_\ell\,D_X$. For $\varphi \in S_\iota$, $B_{\vartheta,\Psi}\,\varphi$ has valuation at least $g^+_\ell - \mathrm{err}_\ell$ at $\iota$, for every twist $\vartheta$ of level prime to $\ell$ and every chain datum $\Psi$ of $\vartheta$. (`exists_err_gaugeLe_compositeLift`, `New/UpperBound/Divisibility`; statement read.)

> **Input A4 (short source forms).** $S_{\mathrm{ram}}$ is spanned by forms that are integral at every $\iota$ and whose values have all conjugates of squared norm at most $e^{u}$. (`span_isShort_ramifiedSourceForms_eq_top`, `New/UpperBound/Size/ShortColumns`; statement read.)

There is also a routine step from $Y_0$ to the target, stated in [ArchimedeanSize](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Size/ArchimedeanSize.lean). Replacing a form $z$ on $Y_0$ by $|\bar G|\,e_0\,s\,z$ keeps every lift of a scalar multiple of $z$ integral wherever it was integral. It changes a bound $e^{B}$ on the values of the lift of $z$ into the bound $e^{x^{99} + B}$ on the squared length of the lift of $|\bar G|\,e_0\,s\,z$ (`goodProjTranslate_mem_integralForms`, `normSqAt_goodProjTranslate_le`).

## The normalising factor *(checked)*

Put $g_\ell = \lfloor g^+_\ell - \mathrm{err}_\ell \rfloor$ and $c_B = \prod_\ell \ell^{-g_\ell}$, the product over the non-split primes $\ell < x_1$ and $\ell = N$ (`invGainFactor`). It is a positive rational number. If $\ell$ is outside the product then $g_\ell = 0$, so $|c_B|_\ell = |\ell^{-g_\ell}|_\ell$ for every prime $\ell$ (`norm_invGainFactor`).

> **Lemma 7.1.** $\log c_B \le -\sum_{\ell < x_1 \text{ non-split}} g^+_\ell\log\ell + u + b$.

*Proof.* $\log c_B = \sum_\ell (-g_\ell)\log\ell$, and $-g_\ell \le -g^+_\ell + \mathrm{err}_\ell + 1$ by the definition of the floor. The level $N$ is at least $x_1$, so it has no gain. The errors contribute at most $u$ by Input A3. The rounding contributes $\sum\log\ell$ over the primes below $x_1$ and $N$. That is at most $\lceil x_1\rceil x_1 + \log N \le b$, because $b$ is far larger than $x_1$ and $N$. ∎ (`log_invGainFactor_le`)

The factor $c_B$ divides out the divisibility that the chain is known to have. Lemma 7.1 says this costs in size exactly the gain $\sum g^+_\ell\log\ell$, up to the loss.

## Proof of Theorem A(a) *(checked)*

By Input A4 it suffices to treat a short form $\varphi$; such a form is integral at every $\iota$. Fix $s$ and $\sigma$, and put $z = c_{ss}^{-1}\mathcal{P}\varphi$.

1. By Input A1 with the trivial twist, $\iota_1 z = B_{1,\Psi}\,\varphi$ for some chain datum $\Psi$.
2. By Input A2 with $B = u$, every value of the $\sigma$-conjugate of $\iota_1 z$ has squared norm at most $\exp(u + \beta)$.
3. Passing to $y = |\bar G|\,e_0\,s\,z$ gives $\Vert\Theta_1 y\Vert_\sigma^2 \le \exp(x^{99} + u + \beta)$.
4. $s\mathfrak{p}\,\varphi = c_B\,y$, and $c_B$ is rational, so $\Vert\Theta_1(s\mathfrak{p}\,\varphi)\Vert_\sigma^2 = \exp(2\log c_B)\,\Vert\Theta_1 y\Vert_\sigma^2$.

Add the exponents and use Lemma 7.1. The gains $2\sum g^+_\ell\log\ell$ from $\beta$ and from $2\log c_B$ cancel:
$$\Vert\Theta_1(s\mathfrak{p}\,\varphi)\Vert_\sigma^2 \le \exp\big(h - m\,\mathrm{rem} + x^{99} + 4u + 2b\big).$$
Finally $x^{99} + 4u + 2b \le fa\log^4 b$, because $a = xb$ and $\log b \ge x^{\varepsilon}$ is large. ∎ (`span_short_integralRamified_eq_top`)

## Proof of Theorem A(b) *(checked)*

> **Lemma 7.2 (integrality).** Let $\iota \mid \ell$ and $s \in \bar G$. Suppose that $B_{\vartheta,\Psi}\,\varphi$ has valuation at least $g^+_\ell - \mathrm{err}_\ell$ at $\iota$, for every twist $\vartheta$ of level prime to $\ell$ and every chain datum $\Psi$ of $\vartheta$. Then $s\mathfrak{p}\,\varphi$ is integral at $\iota$.

*Proof.* Let $\vartheta$ be an $m$-fold twist with $\mathrm{Nm}\,Q(\vartheta)$ prime to $\ell$. Input A1 gives a chain datum $\Psi$ with $\iota_\vartheta(c_{ss}^{-1}\mathcal{P}\varphi) = B_{\vartheta,\Psi}\,\varphi$. Since $g_\ell \le g^+_\ell - \mathrm{err}_\ell$, the form $\ell^{-g_\ell}B_{\vartheta,\Psi}\,\varphi$ is integral at $\iota$. Also $c_B$ has the same $\iota$-adic absolute value as $\ell^{-g_\ell}$, so $c_B\,\iota_\vartheta(c_{ss}^{-1}\mathcal{P}\varphi)$ is integral at $\iota$. The good projection keeps this. So $\Theta_\vartheta(s\mathfrak{p}\,\varphi) = c_B\,\Theta_\vartheta(|\bar G|\,e_0\,s\,c_{ss}^{-1}\mathcal{P}\varphi)$ is integral at $\iota$. ∎ (`normalizedPoincare_mem_integralVectors`)

> **Lemma 7.3 (one translate).** Fix $s$. A family of forms $s\mathfrak{p}\,\varphi$, with each $\varphi \in S_{\mathrm{ram}}$ integral at every $\iota$, has index at most $\dim S_{\mathrm{ram}}\cdot 2u$.

*Proof.* Take $e_\ell = D_X\,\mathrm{err}_\ell$. Then $\sum e_\ell\log\ell \le D_X\,u \le 2\dim S_{\mathrm{ram}}\,u$. At $\iota \mid \ell$, let $M$ be the module of ramified forms integral at $\iota$, and let $S_\iota$ be as in Input A3. By Lemma 7.2, $s\mathfrak{p}$ maps $S_\iota$ into integral target forms. Since $S_\iota$ has colength in $M$ dividing $\ell^{j}$ with $j \le e_\ell$, a matrix with determinant dividing $\ell^{j}$ carries any family in $M$ into $S_\iota$. Applying $s\mathfrak{p}$ carries the image family to integral forms. ∎ (`indexLe_of_mem_image_normalizedPoincare`)

*Proof of Theorem A(b).* Sort the family by translates $s \in t$. Bounds for the index add over a union of families (`TwistedLattice.indexLe_card_mul`), so Lemma 7.3 gives the bound $|t|\cdot\dim S_{\mathrm{ram}}\cdot 2u$. ∎ (`indexLe_normalizedPoincare`)

**Status.** The normalising factor, Lemmas 7.1–7.3 and both proofs were read against [ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean) at commit `72fead1`. Inputs A1–A4 and the good-projection step are taken as stated. Writing out their proofs is the next part of the roadmap (*Sections still to be written*).

Sketches of the proofs of these inputs, synthesised from the other accounts, are in §11. §15 lists what is still assumed.


## §8. Proof of Theorem B: enough forms

*Draft.*

This section proves Theorem B of §6. Most of it is linear algebra: a second-moment argument and a greedy covering, both proved in full in [FewTranslates](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/FewTranslates.lean) and read here. The analytic input is two estimates for the Poincaré map, stated in [SpanningTheorem](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean).

In this section $\Vert A\Vert$ is the Hilbert–Schmidt norm of a linear map $A$, so $\Vert A\Vert^2 = \mathrm{tr}(A^*A)$, and $\mathrm{pr}_U$ is the orthogonal projection onto $U$.

## Spreading maps *(checked)*

Let $V, W$ be finite-dimensional. A family of maps $B_s : V \to W$ **spreads with error** $\eta$ if, for every subspace $F \subseteq W$ with share $\alpha = \dim F/\dim W$, some $B_s$ has $\dim B_s^{-1}(F) \le \big(\tfrac{1+\alpha}{2} + \eta\big)\dim V$ (`IsSpread`). A random map would pull a subspace of share $\alpha$ back to share $\alpha$. Spreading asks for a little more than half of that, but for every $F$.

> **Lemma 8.1 (one translate).** Let a finite group $\Gamma$ act unitarily on $T$. Let $\mathrm{pr}_0$ be the orthogonal projection onto a $\Gamma$-stable subspace $T_0$, and let $B : S \to T$ be linear. Let $\varepsilon \ge 0$, and suppose that

- $\mathrm{pr}_0 B$ is a *near isometry*: $\Vert\mathrm{pr}_0 B\,\mathrm{pr}_U\Vert^2 \ge \dim U - \varepsilon\dim S$ for every subspace $U \subseteq S$;
- the *second moment* is small: $\dim T_0\cdot\sum_{s \in \Gamma}\Vert B^* s B\Vert^2 \le |\Gamma|\,(1 + \varepsilon)(\dim S)^2$.

> Then the maps $\mathrm{pr}_0\,s\,B : S \to T_0$ spread with error $3\varepsilon/2$.

*Proof.* Let $W \subseteq T_0$ have share $\alpha$. First, Cauchy–Schwarz for the Hilbert–Schmidt inner product gives
$$\sum_s \Vert\mathrm{pr}_W\,s\,B\Vert^2 = \big\langle \mathrm{pr}_W, \textstyle\sum_s sBB^*s^{-1}\big\rangle \le \Vert\mathrm{pr}_W\Vert\cdot\Vert\textstyle\sum_s sBB^*s^{-1}\Vert,$$
with $\Vert\mathrm{pr}_W\Vert^2 = \dim W$ and $\Vert\sum_s sBB^*s^{-1}\Vert^2 = |\Gamma|\sum_s\Vert B^*sB\Vert^2$. With the second-moment bound and $\sqrt{\alpha(1+\varepsilon)} \le (\alpha + 1 + \varepsilon)/2$, the mean of $\Vert\mathrm{pr}_W\,s\,B\Vert^2$ is at most $\frac{\alpha+1+\varepsilon}{2}\dim S$. Fix $s$ at or below the mean.

Let $W' \subseteq S$ be the preimage of $W$ under $\mathrm{pr}_0\,s\,B$. For $v \in W'$, the vector $\mathrm{pr}_0\,sBv$ lies in $W$. The vector $sBv - \mathrm{pr}_0\,sBv$ is orthogonal to $T_0 \supseteq W$. So $s\,\mathrm{pr}_0 Bv = \mathrm{pr}_0\,sBv = \mathrm{pr}_W\,sBv$, using that $\mathrm{pr}_0$ commutes with $s$. Since $s$ is unitary, $\Vert\mathrm{pr}_0 B\,\mathrm{pr}_{W'}\Vert \le \Vert\mathrm{pr}_W\,s\,B\Vert$. The near isometry on $U = W'$ then gives
$$\dim W' - \varepsilon\dim S \le \tfrac{\alpha+1+\varepsilon}{2}\dim S,$$
that is, $\dim W' \le \big(\tfrac{1+\alpha}{2} + \tfrac{3\varepsilon}{2}\big)\dim S$. ∎ (`isSpread_of_second_moment`)

> **Lemma 8.2 (few maps span almost everything).** Let $V, W \ne 0$, let $0 < \varepsilon < 1/16$, and let the maps $B_s : V \to W$ spread with error $3\varepsilon/2$. Then at most $\frac52\big(1 + \log\frac{1}{16\varepsilon}\big)\frac{\dim W}{\dim V}$ of them have images that together span at least $(1 - 16\varepsilon)\dim W$ dimensions.

*Proof.* Choose the maps greedily. Let $F$ be the span chosen so far, of share $\alpha$, and suppose that it misses more than $16\varepsilon\dim W$ dimensions. Spreading gives $s$ with $\dim B_s^{-1}(F) \le (\frac{1+\alpha}{2} + \frac{3\varepsilon}{2})\dim V$. Since $\dim(F + B_sV) = \dim F + \dim V - \dim B_s^{-1}(F)$, the image adds at least $(\frac{1-\alpha}{2} - \frac{3\varepsilon}{2})\dim V$ dimensions. As $16\varepsilon < 1 - \alpha$, this is at least $\frac25(1-\alpha)\dim V$. So the missing dimension is multiplied by at most $1 - \rho \le e^{-\rho}$, where $\rho = \frac{2\dim V}{5\dim W}$; the first step shows $\rho \le 1$. After $l = \lceil\log(1/16\varepsilon)/\rho\rceil$ steps, at most $\max(16\varepsilon, e^{-l\rho})\dim W = 16\varepsilon\dim W$ dimensions are missing. And $l\rho \le 1 + \log(1/16\varepsilon)$ gives the count. ∎ (`IsSpread.exists_few_le_finrank_iSup_range`)

## The analytic inputs

Let $P$ be the Poincaré map $\mathcal{P}$ times a fixed scalar (`scaledPoincare`). Let $\bar G$ act on the forms on $Y_0$, and let $e_0$ act as the orthogonal projection onto the target.

> **Input B1 (near isometry).** $\Vert e_0 P\,\mathrm{pr}_U\Vert^2 \ge \dim U - 5b^{-4}D_X$ for every subspace $U$ of the source. (`isNearIsometry_e₀_comp_scaledPoincare`; statement read.)

> **Input B2 (second moment).** $d\cdot\sum_{s \in \bar G}\Vert P^*sP\Vert^2 \le |\bar G|\,(1 + 9b^{-4})\,D_X^2$. (`targetDim_mul_sum_hilbertSchmidtNorm_sq_le`; statement read.)

The module note of [SpanningTheorem](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean) lists what goes into these. The dimension of the target is counted on a definite space. The blocks of $P^*sP$ are computed by unfolding, with Bessel functions at the real places. The complement of $e_0$ has a small coefficient at $1$. The Lean development combines B1 and B2 with Lemma 8.1, for $\varepsilon = 1/(8b^2)$, which exceeds $9b^{-4}$. It concludes that the maps $|\bar G|\,e_0\,s\,\mathcal{P}$ spread with error $\frac32\cdot\frac{1}{8b^2}$ (`isSpread_goodPoincare`; statement read). Scalars do not change preimages, so the factor $|\bar G|$ and the scaling of $P$ do not matter.

## Proof of Theorem B *(checked)*

Apply Lemma 8.2 to the maps $|\bar G|\,e_0\,s\,\mathcal{P}$ on all of $S$, with $\varepsilon = 1/(8b^2) < 1/16$. This gives $t$ with
$$|t|\,D_X \le \tfrac52\big(1 + \log\tfrac{b^2}{2}\big)\,d \le 5d\log(1 + 2b^2),$$
whose images span at least $(1 - 2/b^2)\,d$ dimensions. Since $\dim S_{\mathrm{ram}} \le D_X$, the first claim holds.

The maps $s\mathfrak{p}$ are nonzero multiples of these maps, so they have the same images on $S_{\mathrm{ram}}$ (`range_normalizedPoincare`). Restricting from $S$ to $S_{\mathrm{ram}}$ loses at most $D_X - \dim S_{\mathrm{ram}} \le b^{-8}D_X$ dimensions per translate. In total that is at most $b^{-8}\cdot 5d\log(1 + 2b^2) \le 2d/b^2$. So the images of $S_{\mathrm{ram}}$ span at least $(1 - 2/b^2 - 2/b^2)\,d = (1 - 4/b^2)\,d$ dimensions. Finally $d \ge 1$ (`targetDim_pos`). ∎ (`enough_forms`)

**Status.** Lemmas 8.1 and 8.2 and the proof of Theorem B were read against [FewTranslates](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/FewTranslates.lean) and [ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean) at commit `72fead1`. Inputs B1 and B2, and their combination into `isSpread_goodPoincare`, are taken as stated.

Sketches of the proofs of these inputs, synthesised from the other accounts, are in §12. §15 lists what is still assumed.


## §9. Proof of Theorem C: integral forms are long

*Draft.*

This section proves Theorem C of §6. The argument is the product formula, applied once for each prime $\ell$ to a family *twisted by a character chosen for* $\ell$. The top level follows [LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean) and [TwistedLattice](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/TwistedLattice.lean) and was read against them. The inputs about Hecke $L$-values, denominators and single lifts are stated and not proved here.

## Heights *(checked)*

Let $(y_\iota)$ be a family of complex numbers, one for each $\iota \mid \ell$. It has **height at most** $c$ (`HeightLe`) if there are $H \ne 0$ and reals $h_\infty$ and $h_\ell \ge 0$ with three properties:

- $|\sigma H| \le e^{h_\infty}$ for every automorphism $\sigma$ of $\mathbb{C}$;
- $|\iota(H\,y_\iota)| \le \ell^{h_\ell}$ for every $\iota \mid \ell$;
- $h_\infty + \sum_\ell h_\ell\log\ell \le c$ over every finite set of primes.

Heights add under products and multiply under powers (`HeightLe.mul`, `HeightLe.pow`). The point of the definition is the product formula. For a constant family $z \ne 0$, if $z$ has height at most $c$ and $|\sigma z| \le e^{c'}$ for every $\sigma$, then $c + c' \ge 0$ (`HeightLe.neg_le_of_norm_map_le`). This is the many-dimensional form of "a nonzero integer has absolute value at least $1$" from §5.

## A twist for each prime *(checked)*

For a twist $\xi$ let $Z(\xi) = \det(\Theta_\xi^*\Theta_\xi)$, the volume of $\Theta_\xi$ (`chainDeterminant`).

> **Proposition 9.1.** Let every $\Theta_\xi$ be injective. Let $y_1, \dots, y_n, z_1, \dots, z_{n'}$ be a basis of the target, and for each $\iota \mid \ell$ let $\xi_\iota$ be a twist allowed at $\ell$. Suppose that:

- $y$ has covolume at most $c$ and index at most $\delta$;
- there are $\gamma(\xi) \ne 0$ such that $\gamma(\xi)\,\Theta_\xi z_i$ is integral at every $\iota \mid \ell$ with $\xi$ allowed at $\ell$;
- $\Vert\Theta_1 z_i\Vert_\sigma^2 \le e^{b_{\mathrm{short}}}$ for every $\sigma$;
- the families $|\gamma(\xi_\iota)|^{-2}$ and $Z(1)/Z(\xi_\iota)$ have heights at most $b_{\mathrm{denom}}$ and $b_{\mathrm{vol}}$.

> Then $c + 2\delta + n'(b_{\mathrm{short}} + b_{\mathrm{denom}}) + b_{\mathrm{vol}} \ge 0$.

*Proof.* Let $\mathrm{Gram}(\xi)$ be the Gram determinant of $\Theta_\xi y_1, \dots, \Theta_\xi z_{n'}$. Since the $y_i, z_j$ form a basis, $\mathrm{Gram}(\xi) = Z(\xi)\cdot\mathrm{Gram}_0$, where $\mathrm{Gram}_0$ is the Gram determinant of the basis itself. Hence, for each $\iota$,
$$\mathrm{Gram}(1) = \Big(|\gamma(\xi_\iota)|^{2n'}\,\mathrm{Gram}(\xi_\iota)\Big)\cdot\big(|\gamma(\xi_\iota)|^{-2}\big)^{n'}\cdot\frac{Z(1)}{Z(\xi_\iota)}.$$
The first factor has height at most $2\delta$ (`heightLe_pow_mul_det_gram`). At $\iota \mid \ell$, the index supplies matrices at $\iota$ and at its conjugate $\bar\iota$, both of determinant valuation at most $e_\ell$. They make the vectors $\Theta_{\xi_\iota}y_i$ integral, and the $\gamma\,\Theta_{\xi_\iota}z_j$ are integral already. A Gram determinant is linear in one argument and conjugate-linear in the other, so it loses at most $2e_\ell$. The other two factors have heights $n'b_{\mathrm{denom}}$ and $b_{\mathrm{vol}}$. So the constant $\mathrm{Gram}(1)$ has height at most $2\delta + n'b_{\mathrm{denom}} + b_{\mathrm{vol}}$.

$\mathrm{Gram}(1) \ne 0$, because the basis is independent and $\Theta_1$ is injective. Its conjugates are at most $e^{c + n'b_{\mathrm{short}}}$: the $y$ contribute the covolume bound and each $z_j$ its squared length (`CovolumeLe.sumElim`, a form of Hadamard's inequality). The product formula above gives the claim. ∎ (`TwistedLattice.covolume_add_index_nonneg`)

The twist is chosen *per prime* because the twisted lifts $\Theta_{\xi_\iota}$ carry the divisibility that the untwisted one lacks. The price is the ratio $Z(1)/Z(\xi_\iota)$, a ratio of Hecke $L$-values, which the inputs below control.

## The inputs

> **Input C1 (a regular family of twists).** There is a family of $m$-fold twists $\xi_\iota$ with three properties. $\mathrm{Nm}\,Q(\xi_\iota)$ is prime to $\ell$. The inverse ratios of Hecke $L$-values at the powers $\xi_\iota^{j}$, $1 \le j \le m$, have height at most $x_1$ (*small ratios*). Their denominators fit a budget of $u/(mk)$ (*regular*). (`exists_isRegularFamily`, `New/Congruences`; statement read.) The guide places Galois representations, a first-order congruence and Selmer bounds here.

> **Input C2 (cost of one lift).** For a regular family and $1 \le j \le m$, the ratio $Z_j(1)/Z_j(\xi_\iota^{j})$ of the volumes of the $j$-th single lift has height at most $d\,k\,(\log b\cdot u/(mk) - \Delta)$. Here $\Delta = \sum_\tau\big(s_\infty(\kappa(\tau)) - s_{\mathrm{fin}}(\kappa(\tau), \tau)\big)$ is the direction amount, so that $h = mk\Delta$. (`heightLe_liftDeterminant_ratio`, `New/OneLift`; statement read.)

> **Input C3 (factorising the chain).** There is an integer $e$ such that, for every $m$-fold twist $\xi$, $Z(1)/Z(\xi)$ equals $\prod_{j=1}^m Z_j(1)/Z_j(\xi^{j})$ times the $d$-th power of $\big(\mathrm{Nm}\,Q(\xi)^{e/2}\prod_{0 < i < j \le m} q_{ij}(\xi)\big)^{-1}$. Each $q_{ij}(\xi)$ is a product of $t$ ratios of Hecke $L$-values. (`exists_chainDeterminant_pos_and_div_chainDeterminant_one_eq`; statement read.) The guide derives it from the exchange identity and the two-grid paths of `New/Determinant/Exchange`.

> **Input C4 (auxiliary forms).** There are an integer $e$ and numbers $\gamma(\xi) \ne 0$ with $\gamma(1) = 1$ and $|\gamma(\xi)| = \mathrm{Nm}\,Q(\xi)^{e/2}\prod_{i,j < m}\rho_{ij}(\xi)$, where the $\rho_{ij}$ are again ratios of Hecke values. The target is spanned by forms $z$ with $\gamma(\xi)\,\Theta_\xi z$ integral at every $\iota \mid \ell$ with $\mathrm{Nm}\,Q(\xi)$ prime to $\ell$, and with $\Vert\Theta_1 z\Vert_\sigma^2 \le \exp(2x_1^2b^2)$. (`exists_span_isAuxiliaryForm_eq_top`; this reduction was read, but `exists_span_short_lifts_eq_top`, behind it, was not.)

> **Input C5.** Every lift $\Theta_\xi$ is injective. (`injective_lift_targetLattice`; statement read.)

## Two estimates *(checked)*

> **Lemma 9.2 (the inverse ratio).** For the family of Input C1, $Z(1)/Z(\xi_\iota)$ has height at most $d\,(b + fa\log^4 b - h)$.

*Proof.* Use Input C3. The power of $\mathrm{Nm}\,Q(\xi_\iota)$ costs nothing, as the Lean proof notes. At most $m^2t$ inverse ratios of Hecke values each have height at most $x_1$, and $m^2tx_1 \le b$. The $d$-th power therefore costs at most $db$. Since $k\log b\cdot u/(mk) = fa\log^4 b/m$, the $m$ single lifts of Input C2 cost at most $m\cdot d\,(fa\log^4 b/m - k\Delta) = d\,(fa\log^4 b - h)$. Add the two. ∎ (`heightLe_chainDeterminant_one_div`)

> **Lemma 9.3 (cost of completing).** If $n \ge (1 - 4/b^2)\,d$ and $d = n + n'$, then $n'(2x_1^2b^2 + b) \le db$.

*Proof.* $n' \le 4d/b^2$, and $4(2x_1^2 + b^{-1}) \le b$. ∎ (`mul_completion_cost_le`)

## Proof of Theorem C *(checked)*

Take the regular family $\xi_\iota$ of Input C1 and the numbers $\gamma$ of Input C4. Since auxiliary forms span the target, the independent family $y$ extends to a basis $y, z$ with $z_1, \dots, z_{n'}$ auxiliary. Apply Proposition 9.1 with:

- $b_{\mathrm{short}} = 2x_1^2b^2$, by Input C4;
- $b_{\mathrm{denom}} = b$, because $|\gamma(\xi_\iota)|^{-2}$ is the square of $\mathrm{Nm}\,Q^{-e/2}$ times $m^2$ inverse ratios of height at most $x_1$ each, and $2m^2tx_1 \le b$;
- $b_{\mathrm{vol}} = d\,(b + fa\log^4 b - h)$, by Lemma 9.2;
- injectivity, by Input C5.

This gives
$$0 \le c + 2\delta + n'(2x_1^2b^2 + b) + d\,(b + fa\log^4 b - h).$$
By Lemma 9.3 the third term is at most $db$. Since $b \le fa\log^4 b$, both terms $db$ are absorbed, and $c + 2\delta \ge d\,(h - 3fa\log^4 b)$. ∎ (`integral_forms_long`)

**Status.** Heights, Proposition 9.1, Lemmas 9.2 and 9.3 and the proof of Theorem C were read against [LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean) and [TwistedLattice](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/TwistedLattice.lean) at commit `72fead1`. The heights calculus (`HeightLe.mul`, `.pow`, `.neg_le_of_norm_map_le`) and `heightLe_pow_mul_det_gram` were read for their statements and the outline of their proofs. Inputs C1–C5 are taken as stated. Together they hold most of the arithmetic of the proof: Hecke $L$-values, the exchange identity, and congruences with Selmer bounds.

Sketches of the proofs of these inputs, synthesised from the other accounts, are in §13. §15 lists what is still assumed.


## §10. The source of divisibility: theta functions at inert primes

*Draft.*

Theorem A depends on the divisibility of the chain of lifts (Input A3 of §7). That divisibility comes from one phenomenon: the Taylor coefficients of theta functions of CM elliptic curves are divisible by unexpectedly high powers of primes that do not split. This section describes how the folder `New/Derivatives` (about 12,000 lines in 23 files) proves this.

**Status.** This section is a summary of the module notes of the files named below. Their proofs have not yet been read here, and nothing in this section is marked *checked*.

## One curve

Let $d$ be a prime with $d \equiv 7 \pmod 8$, and let $K = \mathbb{Q}(\sqrt{-d})$. Let $C$ be a lattice with complex multiplication by the integers of $K$, with a chosen point $t$ of order two, and let $\theta$ be the theta function of $C$: the translate by $t$ of its sigma function, twisted and normalised so that $\theta(0) = 1$. Write $x$ and $y$ for the usual coordinates of the curve, moved by $t$, and $g = -\log\theta$.

Fix a prime $p$ that does not split in $K$ and an embedding $\mathbb{C} \to \mathbb{C}_p$, with valuation $v$ normalised by $v(p) = 1$. Put:

- $\pi_p = p$ and $q_p = p^2$ if $p$ is inert;
- $\pi_p = \sqrt{-d}$ and $q_p = p$ if $p = d$;
- $\rho_p = v(\pi_p)/(q_p - 1)$ and $\gamma_p = \frac{1}{p-1} - \rho_p$.

For inert $p$ this gives $\rho_p = \frac{1}{p^2-1}$ and $\gamma_p = \frac{p}{p^2-1}$. A series is *integral* if its coefficients have valuation $\ge 0$.

> **Fact 10.1 (Frobenius congruence).** $\theta(\pi_p z)/\theta(z)^{q_p} \equiv 1 \pmod{\pi_p}$ as power series in $y$ with integral coefficients. Hence $q_p\,g(z) - g(\pi_p z)$ is divisible by $\pi_p$. (`exists_rescale_theta_eq_pow_mul_one_add_smul`, `exists_negLogTheta_frobenius_congruence`, [FrobeniusCongruence](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/FormalGroup/FrobeniusCongruence.lean).)

The reason is classical. At a non-split prime the curve has supersingular reduction, and multiplication by $\pi_p$ reduces to the $q_p$-power Frobenius. So $\theta(\pi_p z)$ and $\theta(z)^{q_p}$ agree to first order modulo $\pi_p$.

> **Fact 10.2 (the exponent on one curve).** For some $\varpi$ with $v(\varpi) = \rho_p$, we have $\theta(\varpi z) = W(z)\exp(c_\varpi\,\Xi_1(z))$. Here $W$ and $\Xi_1$ are integral and $c_\varpi = \varpi^{p+1}/p$. Modulo $\pi_p$, $\Xi_1$ has only terms $(z^{p^e}z)^{p^j}$ with $e$ odd, or any $e$ when $p = d$. For inert $p$ the coefficient of $z^{p+1}$ in $\Xi_1$ is a unit. (`CMLattice.exists_exponent_tsum`, [Exponent](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/FormalGroup/Exponent.lean).)

The module note gives the proof in four steps:

1. Average over roots of unity to keep the part of $g$ in degrees $\equiv p + 1 \pmod{q_p - 1}$.
2. Use Fact 10.1 to get a functional equation for $\Xi_1$.
3. Solve the equation degree by degree. For inert $p$, $\Xi_1 \equiv \lambda\,Y^{p+1}$ with $Y \equiv \sum_j z^{q_p^{\,j}}$.
4. Show that $\lambda$ is a unit.

So the coefficient of $z^l$ in $\theta$ is far more divisible than a general power series with the same growth would be. The gain per degree is the rate $\gamma_p$. The module notes add that this slope, $p/(p^2-1)$ for inert $p$, is attained in infinitely many degrees and is known in the literature (Bannai–Kobayashi; Bannai–Kobayashi–Yasuda).

## Many places at once

The construction uses products $\prod_j\theta(u_j^\dagger z)^{m_j}$ in many variables $z_{(\tau, c)}$, indexed by the infinite places $\tau$ of the CM field $E$. The vectors $u_j$ form a *resolution of the identity*, a Parseval frame: $z = \sum_j m_j\,(u_j^\dagger z)\,u_j$.

> **Fact 10.3 (partners).** For $e$ odd (any $e$ if $p = d$), the $p^e$-th power at a place $\tau$ agrees modulo $\pi_p$ with complex conjugation at its *partner* $-p^e\tau$. So the sums $\sum_j m_j\,(u_j^\dagger z)^{p^e}(u_j^\dagger z)$ agree modulo $\pi_p$ with the *couplings* $\Gamma_e = \sum_{\tau, c} z_{(\tau,c)}^{p^e} z_{(-p^e\tau,c)}$. ([ThetaProducts](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/FormalGroup/ThetaProducts.lean).)

> **Fact 10.4 (normal form).** Such a product, times any integral series in the $y(u_j^\dagger z)$, has the normal form $F(\varpi z) = W\exp\big(c_\varpi\sum_{e,j}\lambda_{ej}\Gamma_e^{\,p^j}\big)$, with $W$ integral (`exists_hasNormalForm`). If the couplings are made divisible by $\pi_p$, the series becomes integral up to the relevant degree ([NormalForm](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Divisibility/NormalForm.lean)).

## The count

The vectors of derivatives used by the chain are *jets*: values at $0$ of a polynomial in $\partial$ applied to such a series. They are taken along products of minors indexed by fillings of Young diagrams, one diagram at each place.

> **Fact 10.5 (the count).** The jet of a series in normal form along a product of minors has the divisibility predicted by the shapes of the diagrams, up to an explicit deduction. (`norm_jet_minorProd_le_of_hasNormalForm`, [Count](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Divisibility/Count.lean).)

The proof has three parts. An integral change of directions makes the couplings that matter divisible by $\pi_p$ ([NullFrames](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Divisibility/NullFrames.lean)); its determinant costs at most the deduction. The series is then integral in the needed degree. Legendre's formula for $v(l!)$ then gives the divisibility, each box gaining about $\gamma_p$.

> **Fact 10.6 (sharpness).** The forced divisibility $S_p$ (`localPrimeSumTotal`) is attained in every degree $l$ between the weights $\kappa$ and $\kappa + x^{42}$, at all primes at once. There is a single number $t \ne 0$ with small conjugates such that at every prime $p$ some Taylor coefficient of degree $l$, suitably normalised, has valuation at most $S_p + v(t)$. (`exists_rpow_neg_localPrimeSumTotal_le_norm_coeff`, [BoundAttained](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Sharpness/BoundAttained.lean).)

## Why this produces the prime sum

The predicted divisibility $S_p$ at a non-split prime $p$ depends on the weight $\kappa(\tau)$ and on the partners $-p^e\tau$. Summed over primes with weight $\log p$, these local amounts make up the prime sum $s_{\mathrm{fin}}$ of §5, with $\Lambda_K(n) = \Lambda(n)(1 - \chi_d(n))$. Split primes contribute nothing, because they give no supersingular reduction. The places $-n\tau$ in the definition of $s_{\mathrm{fin}}$ are the partners of Fact 10.3. So the error term $R(y)$ of the prime sum enters the proof as the difference between this forced divisibility and the size of the same numbers. That size is measured by $s_\infty(j) = \log j! + j\log(M/\Omega)$.

This matching of $S_p$ with $s_{\mathrm{fin}}$ comes from the module notes and the definitions in [PrimeSums](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/PrimeSums.lean). It is how the pieces are meant to fit, and it has not been checked line by line.


## §11. Inputs of Theorem A: size and divisibility of the chain

*Draft.*

**How this section was written.** It is a synthesis. The sketches it combines come from Eric Vergo's [GRH blueprint](https://eric-vergo.github.io/grh-lean/) (source [here](https://github.com/eric-vergo/grh-lean/tree/codex/grh-blueprint/grh/blueprint), Apache-2.0, written with OpenAI Codex), Jimmie Adriazola's [GRH manuscript](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/main/canonical) (CC BY 4.0), and the module notes of [grh-lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/) (Apache-2.0). It has been rearranged and reworded, and each step names its Lean declaration. These are proof *sketches*: each says why a step holds, not every detail. None of it has been checked line by line against Lean or refereed. Where Adriazola records a step as still assumed in the written mathematics, §15 says so.

Theorem A (§7) rests on Inputs A1–A4. Together they say that the chain of lifts can be computed on the definite side, where it is a matrix of derivatives of CM theta functions. Its size is then bounded at every complex embedding, and its divisibility is bounded at every finite place by §10. The folder is `New/UpperBound`, about 35,000 lines.

## 11.1 The theta vector with integral values

A *tight frame* is a family of vectors $w_i$ with multiplicities $c_i$ such that $\sum_i c_i\,(\sigma w_i)\overline{(\tau w_i)} = M\,\delta_{\sigma\tau}$ at all pairs of infinite places. It reconstructs a vector from its inner products with the $w_i$, up to the scalar $M$. Powers of a primitive root of unity give such a frame in the chosen CM lattice.

> **Lemma 11.1 (a frame gives an integral theta vector).** Pull back one-variable theta sections along the linear forms of a tight frame and multiply them. The product is the theta function of a finite adelic vector with integral values, and it has the prescribed translation law. (`exists_isResolutionProduct_of_isTightFrame`)

*Sketch.* The tight-frame identity says that the pulled-back Hermitian forms add up to the right scale. The area of the one-variable lattice fixes the constant. The linear forms carry periods to periods, which gives the translation law. Fourier inversion on the finite quotient recovers the vector, and its entries are integral torsion values of the one-variable sections. ∎

The *integral vacuum* is one such vector. Its translates under the finite Heisenberg and Weil actions span the modules of *standard data*. Normalising the Taylor variables by the CM period makes derivative bounds at the complex and the finite places comparable.

> **Lemma 11.2 (size of a jet).** A finite combination of vacuum translates whose absolute coefficients have bounded sums at every conjugate has a jet along products of minors (a *Schur jet*) of bounded Weyl norm at every conjugate. (`sqrt_weylNormSq_schurJet_le_of_isVacuumCombination`)

*Sketch.* Pair the jet with a covector of norm at most one, so that it becomes an ordinary differential operator. The conjugation law of the normalised theta vector turns the conjugate jet into the same operator on the conjugate datum. Bound term by term with the growth bound for the Schur coefficient polynomial and the scalar jet estimate. Then take the supremum over unit covectors. ∎

> **Lemma 11.3 (integral branching).** For two interlacing Young diagrams there is an integral branching matrix that intertwines the block action, up to the required determinant twist. It has an explicit bound on its squared norm and spans the equivariant maps. (`exists_branching_matrix`)

*Sketch.* Separate the columns that lose a box on restriction from those that keep one. The full-height columns give determinant factors. Build the branching polynomial from these minors and clear the denominators of its Weyl-kernel realisation, keeping track of the multiple used. Uniqueness: scale to match any other equivariant map on one highest-weight coefficient. The difference then vanishes there, and cyclicity under the triangular group makes it vanish everywhere. ∎

## 11.2 Input A1: the seesaw identity

> **Lemma 11.4 (glued level).** The congruence conditions on the smaller unitary group put its embedded element in the level of the glued lattice. (`inclXFin_mem_levelOf`)

*Sketch.* Write the element minus the identity in a frame adapted to the glued lattice. One column of the change of basis has a uniformiser in its denominator. The congruence on the last row cancels it, and the unitary relation controls the conjugate column. ∎

*Sketch of Input A1* (`seesaw_identity`). Pair the lower chain $\iota_\vartheta(\mathcal{P}\varphi)$ with a test vector and move each theta kernel across the pairing, in reverse order. Unfolding gives the real evaluation integral times a weighted sum over finite classes. By Lemma 11.4 the translated finite data descend to the glued level, so the expansion is an admissible chain datum $\Psi$. The constant $c_{ss}$ comes from the real evaluation and the fixed measures alone. So $c_{ss}$ does not depend on the twist, while $\Psi$ may. That is why one normalisation serves the whole family. At the definite end, the remaining pairing is the inner product with the restricted form. ∎

The identity allows a zero image. Theorem B supplies non-vanishing on average.

## 11.3 Input A2: the size of the composite lift

*Sketch of Input A2* (`weylNormSq_compositeLift_le`). Expand the composite lift in vacuum translates. Each stage is a jet along a product of minors, with weight $\kappa_j(\tau)$ at each place. By Lemma 11.2 the cost of a jet of order $j$ is the Gaussian charge $s_\infty(j) = \log j! + j\log(M/\Omega)$ of §5, plus lower-order terms. Branching between stages (Lemma 11.3) costs only a bounded factor. Adding over the $m$ stages and the $k$ source directions gives the exponent $\beta = h - m\,\mathrm{rem} + 2\sum g^+_\ell\log\ell + u$ of Input A2. The exact bookkeeping between $s_\infty$, the prime sums at the weights and the gain asked of the chain is recorded in [Estimates](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Size/Estimates.lean) and has not been checked here. ∎ (Folder `New/UpperBound/Size`, about 2,200 lines; `Kernels`, 1,800.)

## 11.4 Input A3: the divisibility of the composite lift

The divisibility at a non-split prime $\ell$ is the count of §10, Fact 10.5. Two places need more.

**Marked places.** At a few places the count misses some height-one columns. The fix is to apply a scaled Hecke operator first.

> **Lemma 11.5 (Stepanov's count on root subgroups).** If every rank-two root-subgroup translate satisfies the lower bound on order plus depth, then a coefficient of positive *defect* satisfies a stronger bound, gaining one third of its defect. (`mem_gaussFiltration_sub_defect_div_three`)

*Sketch.* Vary a root-subgroup parameter. The coefficients become polynomials over the residue field. Stepanov's method bounds how many high-order zeros a non-zero polynomial of the allowed degree can have. Applied to the extremal terms, this forces an offending least term to have non-positive defect, which contradicts the depth bound. ∎

This is where Stepanov's method, which Alpöge names as the origin of the proof, enters the formal argument.

> **Lemma 11.6 (averaging).** One averaging operator makes the high-defect coefficients divisible in every block-diagonal translate at once. Its pairing with an admissible test vector agrees with a fixed multiple of the original pairing, modulo the prescribed power. (`exists_average_mem_defectConditions_and_dvd_sub`)

*Sketch.* Build partial averages indexed by subsets of the tensor copies. Adding one copy changes the pairing by a multiple of the required power, by Lemma 11.5. Telescope from the empty subset to all copies. ∎

> **Lemma 11.7 (dimension count).** If the allowed defect is small relative to the degree, the parahoric index times the dimension of the bounded-defect space is at most $(1 + \varepsilon)$ times the full monomial count. (`index_mul_finrank_defectConditions_le`)

*Sketch.* Take leading monomials after translating the flag. Their exponents lie in a cone, cut out by the defect inequalities, inside a slab cut out by the degrees. Count the lattice points in a slightly enlarged slab. The cone's share of the slab cancels the parahoric and Levi indices. ∎

> **Lemma 11.8 (marked Hecke operators).** After scaling by its prime power, a marked Hecke operator preserves the integral source lattice. It covers that lattice, to a specified depth, up to a colength that Lemmas 11.5–11.7 bound. (`IsMarked.isOntoUpToColength_scaledHeckeOperator`)

**The level prime $N$.** Two consecutive glued lifts can be rewritten as direct lifts, at the price of an explicit scalar. At $N$ each direct step loses at most the number of places times the weight. Over the chain the gauge is at most $N^{2mfb}$ (`gaugeLe_compositeLift_at_N`).

**The budget.** The allowed losses $\mathrm{err}_\ell$ vanish except at the level prime $N$ and at primes that are $c$, $mc - 1$ or $mc + 1$ for some $c \le x_1$. So the weighted sum $\sum\mathrm{err}_\ell\log\ell$ is at most four harmonic sums, which fits in $u$ (`sum_allowedLoss_mul_log_le`).

*Sketch of Input A3* (`exists_err_gaugeLe_compositeLift`). At small non-split primes, apply the product of scaled Hecke operators (Lemma 11.8). This moves to forms that satisfy the full marked jet estimate of Fact 10.5. Restrict to their image and pay its colength once, *before* the twist is chosen, so the same submodule $S_\iota$ serves every twist of level prime to $\ell$. At $N$ use the direct-lift bound. At all other primes the integral datum already has the required bound. ∎ (Folders `New/UpperBound/Divisibility`, 6,000 lines; `ElementaryDivisors`, 8,300.)

## 11.5 Input A4: short source forms

*Sketch of Input A4* (`span_isShort_ramifiedSourceForms_eq_top`). The source forms live on a definite group, so each is a function on finitely many classes. As Adriazola describes it, a box count with its own conductor and norm estimates gives a spanning family of integral forms whose values have small conjugates. The same kind of short-basis argument is used again, with a different box count, for the auxiliary forms of Theorem C (§13.6). ∎ (`New/UpperBound/Size/ShortColumns`.)


## §12. Inputs of Theorem B: the two moments

*Draft.*

**How this section was written.** It is a synthesis. The sketches it combines come from Eric Vergo's [GRH blueprint](https://eric-vergo.github.io/grh-lean/) (source [here](https://github.com/eric-vergo/grh-lean/tree/codex/grh-blueprint/grh/blueprint), Apache-2.0, written with OpenAI Codex), Jimmie Adriazola's [GRH manuscript](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/main/canonical) (CC BY 4.0), and the module notes of [grh-lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/) (Apache-2.0). It has been rearranged and reworded, and each step names its Lean declaration. These are proof *sketches*: each says why a step holds, not every detail. None of it has been checked line by line against Lean or refereed. Where Adriazola records a step as still assumed in the written mathematics, §15 says so.

Theorem B (§8) rests on two moment estimates, Inputs B1 and B2, and on a count of the target dimension. The folder is `New/Spanning`, about 59,000 lines, with discrete-series background in `New/Appendix` and `Lib/DiscreteSeries`.

The idea fits in one example. In $\mathbb{C}^2$, the inclusion of a coordinate line overlaps itself fully and overlaps its swapped copy not at all, so two translates span the plane. The proof replaces exact orthogonality by a bound on the sum of squared overlaps. For a translate $s$ the overlap is $\Vert B^* s B\Vert_{HS}^2$, where $B$ is the scaled Poincaré map.

## 12.1 Counting the target on a definite group

> **Lemma 12.1 (trace comparison).** Under the stated gap, level, field and test-function conditions, a finite Hecke operator has the same trace on spaces of forms for two unitary groups that differ only at the real places. (`trace_comparison`)

*Sketch.* Multiply each trace by the level volume and write it as a geometric sum over characteristic polynomials. A test function cuspidal at one split place restricts the classes that occur. A polynomial with a root off the unit circle at some real place contributes zero (Lemma 12.2). For the elliptic terms, compare the finite orbital integrals and count the real sign assignments. The two sides then agree polynomial by polynomial. ∎

> **Lemma 12.2 (off-circle roots).** If $B \ge 13n^3$ and a rational element with irreducible characteristic polynomial has a root off the unit circle at a real place, its cusp-kernel orbital integral vanishes. (`orbitalIntegral_eq_zero`)

*Sketch.* Diagonalise at that place and let $H$ be the log-norm of the corresponding row. Translating by the element adds $\log|\lambda| \ne 0$ to $H$, while the centraliser only shifts $H$ by constants. Inserting this into the integral shows that $\log|\lambda|$ times the integral is $0$. ∎

Two finiteness facts make the traces meaningful. Cusp forms of a fixed finite level with a sufficiently decaying kernel form a finite-dimensional space (`finite_levelSpace`). The lattice-point count is integrable on the adelic quotient (`lintegral_encard_ne_top`).

Applying Lemma 12.1 to the identity on the good part gives the target dimension $d$ as a mass on a definite companion group (`targetDim_eq_finrank_goodForms_spaceW`). Applying it to Hecke operators also matches multiplicities of eigensystems, which Theorem C uses.

## 12.2 Input B1: the near-isometry

Unfold the overlap $B^* s B$. Its matrix, in two source classes and one element of the residual level group, is a sum of amplitudes over rational elements with prescribed reduction. The identity element gives the main term.

**The real places.** The discrete-series coefficient is averaged against a Bessel character. A Laplace-method lower bound on an oscillatory period (`laplace_method`, after moving the stationary region to the identity) shows that this average has positive $L^2$ norm, so it can be normalised. Its tail decays like a negative power of the Bessel length, so it can be cut off with small loss (`exists_isCutPair_besselAverage`). This gives a *filling* at every real place (`isDiscreteSeriesBessel_filling_besselSystem`). Projection onto the lowest compact type separates into a product of values (`integral_conj_weightMinors_lowestKType_mul_dsCoeff`).

> **Block estimate behind Input B1** (`HasAmplitudeBlocks.hilbertSchmidtNorm_sub_one_sq_le`). For a map with the prescribed amplitude blocks and filling, $\Vert B^*B - 1\Vert_{HS}^2 \le b^{-12}\dim S$. Input B1, as stated in §8, follows after the good projector and the bad-type count of §12.4.

*Sketch.* Expand the identity overlap in amplitude blocks and subtract the diagonal main term before squaring. What remains consists of non-identity terms. Each is bounded by the cut-off Bessel estimates and the lattice counts below. ∎

## 12.3 Input B2: the second moment

Squaring an overlap produces *pairs* of rational terms. Sort them by their *link*, the way a term and its inverse act on the orthogonal complement.

- **Different links** (`secondMoment_remainingTerms_le`). Bound each amplitude by its size. The lattice constraints give a factor $b^{-kf}$ against the identity moment.
- **Same link, open reduction** (`linkSecondMoment_isOpenElement_le`). A shared vector forces the term into a specific Bruhat cell (`CharsAgree.exists_hasCellRank`). Quadrics are solved in blocks (`isSolvedIn_quadricMeasure`, with polar coordinates on spheres). A Fourier estimate between two quadric fibres (`fourierSqNormLe`) and a one-sided Poisson sieve (`Filling.sieve`) bound the class sums by local densities. Each place where a fixed vector restricts the term gains $b^{-6\cdot\mathrm{rank}}$.
- **Same link, non-open reduction.** A relevant minor vanishes, and the total mass is small.

> **Block estimate behind Input B2** (`HasAmplitudeBlocks.sum_hilbertSchmidtNorm_sq_le`). The sum of the squared overlaps is at most $(1 + 9b^{-4})$ times the model main second moment.

The model main moment is the square of the source dimension divided by the product of a Bessel degree and a mass. By §12.1 that product is related to the target dimension, which turns the block estimate into Input B2 in the form stated in §8.

## 12.4 From moments to dimension

**Bad types.** The good-type projector $e_0$ is a sum of idempotents indexed by tuples of polynomials at the two level primes. A tuple is *bad* if it uses a forbidden root of unity or has no primitive factor. Counting these bounds the mass lost at the identity by $e_0$ (`re_coeff_one_sub_sum_tupleIdem_le`).

> **Lemma 12.3 (spreading).** For a subspace that fills a share $\alpha$ of the target, some projected translate has preimage of dimension at most $\frac{1}{2}(1 + \alpha + 3/(8b^2))\dim S$. (`isSpread_goodPoincare`)

*Sketch.* This is Lemma 8.1 applied with $\varepsilon = 1/(8b^2)$, using B1, B2 and the bad-type count. Scaling by non-zero constants does not change preimage dimensions. ∎

The greedy covering (Lemma 8.2) then proves Theorem B. Each new translate cuts the missing share by a factor $1 - 2v/(5d)$, and $\lceil\log(b^2/2)/r\rceil$ steps suffice.

**What Adriazola records as still assumed here.** The one-term multiplicity, the local kernel bounds, the orbital-integral comparison and compatible measures for the filling. In the trace comparison, the global pretrace expansion and the matching of elliptic terms. See §15.


## §13. Inputs of Theorem C: one lift at a time

*Draft.*

**How this section was written.** It is a synthesis. The sketches it combines come from Eric Vergo's [GRH blueprint](https://eric-vergo.github.io/grh-lean/) (source [here](https://github.com/eric-vergo/grh-lean/tree/codex/grh-blueprint/grh/blueprint), Apache-2.0, written with OpenAI Codex), Jimmie Adriazola's [GRH manuscript](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/main/canonical) (CC BY 4.0), and the module notes of [grh-lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/) (Apache-2.0). It has been rearranged and reworded, and each step names its Lean declaration. These are proof *sketches*: each says why a step holds, not every detail. None of it has been checked line by line against Lean or refereed. Where Adriazola records a step as still assumed in the written mathematics, §15 says so.

Theorem C (§9) rests on Inputs C1–C5. The difficulty: at a finite prime the convenient lift is a *twist* of the one measured at infinity. So the proof needs (1) to express the chain determinant through single lifts and Hecke values, (2) to bound the height of each single-lift ratio, and (3) to pay for the denominators that appear when congruent eigensystems are separated. Folders: `New/Determinant` (21,700 lines), `New/OneLift` (17,300), `New/Congruences` (34,800).

## 13.1 The norm of a theta lift

> **Lemma 13.1 (doubling).** When the target rank exceeds twice the source rank, the Petersson pairing of two theta lifts is an integral of the Weil matrix coefficient against a translate of the inputs. (`SiegelWeil.inner_product_formula`)

*Sketch.* Expand both lifts in the Petersson integral. The doubling identity writes the inner integral as a volume times a sum over rational source points. Interchange the integrals, which absolute integrability allows, and unfold against a fundamental domain. ∎

> **Lemma 13.2 (Rallis).** For sharp finite data, the pairing is a Petersson pairing against a Rallis series. The non-zero real constant can be fixed before the finite data. (`exists_petersson_formLift_eq_rallisSeries`) If a lift with sharp data vanishes, so does the real convolution of its input (`realConv_eq_zero_of_lift_eq_zero`).

> **Lemma 13.3 (adjoint).** On stage-$j$ forms, a single lift followed by its adjoint is the twisted Rallis operator, times the twist factor and a non-zero stage constant. (`exists_adjoint_singleLift_comp_eq`)

Because the stage constant does not depend on the twist, it cancels when the twisted and untwisted determinants are compared.

## 13.2 Input C3: exchanging adjacent lifts

> **Lemma 13.4 (exchange).** For complementary ranks and signatures there are real data such that two kernel integrals agree up to a scalar. Its squared absolute value is a product of partial Hecke $L$-values. (`Exchange.exchange_identity`) With matched data, one side becomes a definite class sum (`exists_stdClassSum_eq_mul_integral_modKernel`).

> **Lemma 13.5 (one square).** Going around two sides of a square of lifts and transposed lifts equals going around the other two sides, times the exchange scalar. (`one_square_identity_of_isEdgeFamily`)

*Sketch of Input C3.* Pass from one extreme path to the other through $m^2$ squares. Each square contributes an exchange scalar. With Lemma 13.3 the chain Gram determinant factors as single-lift determinants times Hecke values. The real choice is uniform, so the same identity holds before and after twisting. ∎

> **Input C5 (injectivity)** (`lowerChainAtLevel_injective`). The lower chain is injective, so the Gram determinant of an independent family is non-zero. *Sketch.* Take both arguments equal in the chain inner-product identity. A zero output makes a weighted chain have norm zero, and triangular injectivity forces the input to vanish. ∎

## 13.3 Input C2: one lift

*Construction.* For one lift, build a comparison operator from a gluing map and its adjoint. A frame splits it into rank-one terms. This gives an integrality estimate and a complex size estimate.

1. **False lifts.** Some forms pass the local Hecke test but are orthogonal to the genuine lifts. Their period class sums vanish (`stdClassSum_period_eq_zero`), so the comparison operator ignores them.
2. **Size.** One common scaling makes the left-side series integral away from the twist conductor, with conjugates bounded by $\exp(fmb\log^2 b)$ (`exists_isIntegralAndSmall_leftSideSeries`).
3. **Three exchanges.** These write the test function as a scalar times the last left side. The squared scalar is a fixed constant divided by a product of Hecke values (`exists_mul_thirdExchangeLeftSide_eq_choiceFn`).
4. **Enough tests.** If every pairing with the test functions vanishes, the form vanishes. Normalise at a point of maximal norm. The discarded terms are at most $(4B+1)^2/B^{19} < 1$ for $B > 10$ (`eq_zero_of_integral_choiceFn_thetaKernelPairing`). So the period lift is injective (`periodLift_injective`).
5. **Hecke values.** The height of the inverse ratio of the Hecke products is bounded using the sharp witnesses of §10, Fact 10.6, for the rank-one theta values. The regular family bounds the ramified factors (`heightLe_inv_heckeValueProd_div`).

*Sketch of Input C2* (`heightLe_liftDeterminant_ratio`). Compress the comparison operator to the genuine lifts and take determinants. The frame gives the size, and clearing the projection (§13.4) gives the finite denominator. Compare the twisted and untwisted identities: the common normalisation cancels. What remains is the comparison-determinant ratio and the inverse Hecke product. This gives a height bound per stage of $d\,(fa\log^4 b/m - k\cdot\text{direction amount})$. Summed over the $m$ stages it is $-d\,h$. ∎

This is how the main amount $h$, which Theorem A charged as a cost, reappears in Theorem C as a lower bound.

## 13.4 Paying for congruences

Two integral eigenvalues that are congruent modulo $\ell$ cannot be separated integrally: projecting onto one eigenline divides by their difference. The proof bounds these denominators with Galois cohomology.

1. **Galois representations** (`exists_isMainSummand_descentPair`). A Hecke system in a non-zero good form gives a main Galois summand of rank $r$ for the descent pair at each stage. Its Frobenius traces match the Hecke polynomial.
2. **Cocycle counts** (`hasFewCocycles_of_central`, `exists_length_shaOdd_le`). There are uniform bounds on trivialised and odd cocycles, the latter through Stickelberger annihilators. One integer bounds all of them.
3. **Local conditions at $\ell$** (`hasCupExponent_of_isTameType`, `summand_defect_le_at_place`). In a Kummer chart with separated Hodge–Tate jump windows, a controlled power of $p$ makes the cup product a coboundary, for $p \ge 7$, with exponent at most $10^4(K + \lfloor\log_p(2(b+W))\rfloor)$. This bounds the local dual defect.
4. **Ribet's construction** (`ribet_columns`, `exists_diagOp_mem_ellIntegralForms`). Auxiliary primes arranged in a *prime triangle*, with tame relations, give columns with controlled valuations. Patching then turns the scaled diagonal Hecke action back into an integral operator.
5. **Clearing bound** (`denominatorLe_clearingBound`). The projection denominator at $\ell$ is at most the clearing bound times $\log\ell$.

## 13.5 Input C1: a regular family of twists

*Sketch of Input C1* (`exists_isRegularFamily`). At each prime, tied auxiliary primes shorten the Selmer groups (`exists_isTiedPrimes_card_le_and_length_le`). A finite family of polynomial conditions is then tested at one tuple of roots of unity minus one (`exists_rootsOfUnity_ellVal_eval_le_add`). Together these give one character whose first $m$ powers control all the Selmer lengths and critical values at once (`exists_mFoldTwist_hasDivisibleSelmerLengthLe`). The twists are chosen independently prime by prime. Their errors, weighted by $\log\ell$, add up to at most $x^{999} \le x_1$. ∎

## 13.6 Input C4: completing the family

*Sketch of Input C4* (`exists_span_isAuxiliaryForm_eq_top`). A real translate of deeper grid-level forms detects every form of principal level. At each real place a steepness estimate gives a point where the pairing of the two real matrix coefficients is bounded below. Finite cardinality bounds then let the restriction theorem use all these points at once (`exists_eq_zero_of_orthogonal_gridLevelForms`). So at most $4d/b^2$ short integral grid forms complete the family to a basis. Their number cancels the quadratic size factor. ∎

**What Adriazola records as still assumed here.**

- Attaching Galois representations to the actual Hecke constituents and identifying their local conditions.
- The first-order congruences.
- The normalised period gluing and exchanges.
- The analytic norm formula.
- The spanning, size and denominator of the auxiliary grid forms.

See §15.


## §14. The data, and why the chain has length about √x

*Draft.*

This section describes the datum that Theorems A–C are applied to, and why a chain of about $\sqrt x$ lifts gives the right saving. The parameters below were checked against [AdmissibleData](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/AdmissibleData.lean) and [Existence](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/Existence.lean). The presentation follows Adriazola's [manuscript](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/main/canonical), §2 (CC BY 4.0).

## 14.1 Fixed parameters

Fix a positive multiple $q_0$ of $18480 = 16\cdot 3\cdot 5\cdot 7\cdot 11$ and a prime $d \equiv q_0/2 - 1 \pmod{q_0}$. Then $d \equiv 7 \pmod 8$ and $d > 64$. Put $K = \mathbb{Q}(\sqrt{-d})$. Every Dirichlet modulus divides some admissible $q_0$, and §4 chooses $d$ after the putative zero $\rho$ (Lemma 4.7).

## 14.2 The datum at length $x$

Given an integer $x$:

- **Scales.** $x_1$ and $b$ are integers with $(\log b)^{100} \le x$, $x^{10^6} \le x_1$ and $x_1^{10^6} \le b$; put $a = xb$.
- **Lengths.** $m$ is the least power of $2$ with $m \ge \sqrt x$ (`isLeast_m`), and the rank $r$ is the least power of $3$ with $r \ge x^5$. The source rank is $k = r + 1 - m$.
- **Field.** $s$ is about $22\log_2 m$, $l_0$ is the least power of $3$ above $27s$, $q_1 = 3q_0 l_0 2^{s}$, and $E = K(\zeta_{q_1})$. Its infinite places form a group $\Phi \cong (\mathbb{Z}/q_1)^\times$ with $f$ elements.
- **Places.** $\Phi_a$ is the fibre over $1 \bmod q_0$. $\Phi_b$ is a *sparse* subset of the fibre over $-1$: no three of its places are related by $\pm\ell^i$ and $\pm\ell^j$ for small primes $\ell$ (`IsSparse`). The weight is $\kappa = b$ on $\Phi_b$ and $a/x_1$ elsewhere.
- **Primes.** Two level primes $p_0 \ne p_1$ lie in $[b^{10}, b^{11}]$ (`levelPrime_mem`), with $M = p_0 p_1$ a norm from $K$. An auxiliary prime $N$, a norm from $E$, has $\log N$ in a window of width $\sqrt{\log b}$ above $\log N_- = m\log\bar\kappa + (m-1)\log(M\,\mathrm{rd}_E/2\pi) - \frac{15}{2}\log b$.

The data exist for every large $x$ (`eventually_exists_data`). The proof needs primes in progressions to find $p_0$, $p_1$ and $N$.

## 14.3 Why $m \approx \sqrt x$

Lemma 5.1 writes the total remainder as $a\,|\Phi_b|\,R_{q_0}(x)$ plus terms at $x_1$. Theorem 5.2 bounds $m\,\mathrm{rem}$ by $fa\log^5 b$. Dividing gives, as in Vergo's account of `primeRemainder_le`,
$$R_{q_0}(x) \le \varphi(q_0)\,\frac{\log^6 b}{m} + |R_{q_0}(x_1)| + \log b\,|R_1(x_1)|.$$
The last two terms are tiny by the prime number theorem with error $(\log y)^{-B}$ at $x_1$. The first is the saving. With $m \ge \sqrt x$ and $\log b \le x^{\varepsilon}$, it is $x^{-1/2+\varepsilon}$, which is what §4 needs for the half-plane $\mathrm{Re}\,s > 1/2$.

Why the chain is not longer is a separate question. The formal proof only needs $m \ge \sqrt x$, and the scales are chosen with $r \approx x^5$ far above $m$. Alpöge's note credits Claude with the idea of a chain of length about $\sqrt x$. A written explanation of why this length is the natural limit is item 6 of the roadmap and is not attempted here.

**Status.** The parameters in §14.1–14.2 were checked against the Lean source. The bound in §14.3 is Vergo's summary of `primeRemainder_le`, consistent with Lemma 5.1 and Theorem 5.2.


## §15. What remains assumed

*Draft.*

This section lists what a reader of the written proofs, in this paper or in any other account, must still take on trust. Each item has been machine-checked in Lean. "Assumed" means that the step has not yet been written as conventional mathematics that a referee could check.

The list combines §11–§13 above with Adriazola's register of construction hypotheses ([manuscript](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/main/canonical), Appendix E, CC BY 4.0). Adriazola's register has, after his own reductions, seventeen hypothesis groups to verify on the selected datum.

## 15.1 Written and checked against Lean here

- The analytic reduction: from the one-sided bound to GRH (§4).
- The main inequality from Theorems A, B and C (§5).
- The deduction of each of A, B and C from its named inputs (§7–§9).
- The data and their parameters (§14.1–14.2).

## 15.2 Sketched, not yet written in full

**Theorem A.**

- The local Taylor bound (§10, Facts 10.1–10.5). Adriazola derives it at split, inert and ramified primes from stated CM identities. The period normalisation and the realisation by integral test forms still enter separately.
- The vacuum and period identities, and their growth and expansion bounds (§11.1).
- The integral branching data (Lemma 11.3).
- The transfer, edge and paired-lift inputs at marked places and at the level prime (§11.4).

**Theorem B.**

- The filling: the one-term multiplicity, the local Bessel kernel bounds and compatible measures (§12.2).
- The same-link and different-link pair estimates, and the Siegel and sieve estimates for the open cell (§12.3).
- The trace comparison: the global pretrace expansion and the matching of elliptic terms (§12.1). Adriazola proves local vanishing on a coprime factorisation.

**Theorem C.**

- Attaching Galois representations to the Hecke constituents of the theta lifts, identifying their local conditions, and the first-order congruences (§13.4, Adriazola's group R).
- The normalised period gluing and the exchanges (§13.2–13.3, group G).
- The flat value formula and the sharp witnesses (§13.3, group F).
- The analytic norm formula and the triangular exchanges (§13.1, group K).
- The auxiliary forms (§13.6, group Aux).

**Shared.**

- The short-basis argument is used at two levels with different box counts (A4 and C4).
- The trace comparison is needed for dimensions (B) and for determinants (C).
- A lower bound on the valuation of a jet (A) does not give a coefficient of small valuation (C). The extra witness is Fact 10.6.

## 15.3 Background from `Lib`

About 285,000 lines record results classed as known in the literature, often in a weaker form that suffices. Examples: class field theory, Galois representations attached to eigenforms (matched with Hecke polynomials at most Frobenius elements only), $p$-adic Hodge theory and Kisin modules, the Siegel–Weil and Rallis inner product formulas, a simple trace formula, a Chowla–Selberg formula, and primes in progressions. A readable proof can cite these, but each citation must be matched to the exact form used. Adriazola's [literature folder](https://github.com/jimjamzola/RH-Alpoge-Reconstruction/tree/main/literature) records which have been checked against the primary source.

## 15.4 What "finished" would mean

A complete human-readable proof would replace every item in §15.2 with a written proof and every item in §15.3 with an exact citation. As of 1 December 2026, no account has done this (see §18). The sketches in §11–§13 show what each step is and why it holds. They are the plan of the proof, not yet the proof.


## §16. The shorter proof: an index of its main statements

*Checked against the Lean.*

The main statements of the shorter proof ([lsernau/grh-lean](https://github.com/lsernau/grh-lean), Apache-2.0, commit `72fead1`), in proof order. Each entry links to its file and to the section of this paper that uses it. The italic note says how far it was read here: *statement read* means the statement was compared with how this paper states it; *statement and proof read* means the Lean proof was followed as well.

## The theorems

- `riemannHypothesis` ([Main](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Main.lean)): the Riemann Hypothesis, in Mathlib's form; it is `New.zeta_zeros_on_line New.grh`. §4. *statement read.*
- `New.zeta_zeros_on_line` ([Main](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Main.lean)): if no Dirichlet $L$-function vanishes in $\mathrm{Re}\,s > 1/2$, every nontrivial zero of $\zeta$ has real part $1/2$. §2. *statement read.*
- `New.grh` ([OneSidedBound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean)): no Dirichlet $L$-function vanishes in $\mathrm{Re}\,s > 1/2$, except at the pole. Theorem 4.3. §4. *statement and proof read.*

## Zeros from a one-sided bound (§4)

- `New.primeRemainder` ([PrimeError](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean)): the remainder $R(y)$ of the weighted prime sum. §4. *statement read.*
- `New.LSeries_lambdaKResidueClass_eq_add_logDerivMean` ([PrimeError](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean)): the Dirichlet series of $\lambda$ (Lemma 4.4). §4. *statement and proof read.*
- `New.integral_primeRemainder` ([PrimeError](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean)): the transform of $R$ (Lemma 4.5). §4. *statement and proof read.*
- `New.ofReal_re_logDerivMean_one` ([PrimeError](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean)): $G(1)$ is real, so there is no pole at $1$. §4. *statement and proof read.*
- `New.isPolar_primeRemainder` ([PrimeError](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeError.lean)): the poles and residues of the transform. §4. *statement and proof read.*
- `New.IsPolar.landau` ([Landau](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/Landau.lean)): Landau's lemma for transforms with simple poles (Lemma 4.6). §4. *statement and proof read.*
- `New.exists_entireL_quadTwist_ne_zero` ([QuadraticTwist](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/QuadraticTwist.lean)): a prime $d$ whose twists have no zero in a box (Lemma 4.7). §4. *last step read; the estimate it uses is not.*
- `New.zero_density_quadTwist` ([QuadraticTwist](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Lib/Analytic/QuadraticTwist.lean)): at most $O(X^{1-\delta/2})$ bad primes up to $X$. §4. *statement read.*
- `New.LFunction_ne_zero_of_primeRemainder_le` ([Criterion](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/Criterion.lean)): the one-sided criterion, Theorem 4.1. §4. *statement and proof read.*
- `New.eventually_abs_primeRemainder_le` ([PrimeNumberTheorem](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeNumberTheorem.lean)): the prime number theorem for $R_q$: $|R_q(y)| \le (\log y)^{-B}$. §5. *statement read.*

## The one-sided bound (§5)

- `New.Data.totalRemainder_eq` ([PrimeSums](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/PrimeSums.lean)): the two-scale identity, Lemma 5.1. §5. *statement and proof read.*
- `New.Data.mainAmount_nonneg` ([PrimeSums](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/PrimeSums.lean)): the main amount is $\ge 0$. §5. *statement read.*
- `New.Data.m_sq_mem_Icc` ([Sizes](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Data/Sizes.lean)): $x \le m^2 \le 4x$. §5. *statement read.*
- `New.star_inequality` ([MainInequality](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/MainInequality.lean)): the main inequality $m\,\mathrm{rem} \le fa\log^5 b$, Theorem 5.2. §5. *statement and proof read.*
- `New.Data.primeRemainder_le` ([OneSidedBound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean)): $R_{q_0}(x) \le \varphi(q_0)\log^6 b/m + |R_{q_0}(x_1)| + \log b\,|R_1(x_1)|$. §5. *statement and proof read.*
- `New.eventually_primeRemainder_natCast_le` ([OneSidedBound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean)): $R_{q_0}(x) \le (64\varphi(q_0) + 3)x^{-1/2+6\varepsilon}$ at large integers. §5. *statement and proof read.*
- `New.eventually_primeRemainder_le_rpow` ([OneSidedBound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean)): Theorem 4.2, $R(y) \le y^{-1/2+\varepsilon}$. §4, §5. *statement and proof read.*

## The three theorems (§6)

- `New.Data.span_short_integralRamified_eq_top` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): Theorem A(a): short integral source forms span the source. §5, §6, §7. *statement and proof read.*
- `New.Data.indexLe_normalizedPoincare` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): Theorem A(b): the index of a family of translates is at most $|t|\cdot\dim(\mathrm{source})\cdot 2fa\log^3 b$. §5, §6, §7. *statement and proof read.*
- `New.Data.enough_forms` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): Theorem B: few translates span almost all of the target. §5, §6, §8. *statement and proof read.*
- `New.Data.integral_forms_long` ([LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean)): Theorem C: covolume $+\,2\cdot$index $\ge d\,(h - 3fa\log^4 b)$. §5, §6, §9. *statement and proof read.*
- `New.TwistedLattice.covolumeLe_of_normSqAt_le` ([TwistedLattice](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/TwistedLattice.lean)): Hadamard's inequality for twisted lattices. §5. *statement read.*

## Theorem A (§7)

- `New.Data.log_invGainFactor_le` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): the size of the normalising factor $c_B$ (Lemma 7.1). §7. *statement and proof read.*
- `New.Data.normalizedPoincare_mem_integralVectors` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): divisibility of the chain makes $s\mathfrak{p}\,\varphi$ integral (Lemma 7.2). §7. *statement and proof read.*
- `New.Data.indexLe_of_mem_image_normalizedPoincare` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): the index of one translate (Lemma 7.3). §7. *statement and proof read.*
- `New.Data.seesaw_identity` ([SeesawIdentity](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Seesaw/SeesawIdentity.lean)): the seesaw identity (Input A1). §7. *statement read.*
- `New.Data.weylNormSq_compositeLift_le` ([ArchimedeanSize](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Size/ArchimedeanSize.lean)): the size of the composite lift (Input A2). §7. *statement read.*
- `New.Data.exists_err_gaugeLe_compositeLift` ([LocalDivisibility](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Divisibility/LocalDivisibility.lean)): the divisibility of the composite lift (Input A3). §7. *statement read.*
- `New.Data.span_isShort_ramifiedSourceForms_eq_top` ([ShortColumns](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/UpperBound/Size/ShortColumns.lean)): short source forms span (Input A4). §7. *statement read.*

## Theorem B (§8)

- `New.isSpread_of_second_moment` ([FewTranslates](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/FewTranslates.lean)): a near isometry with small second moment spreads (Lemma 8.1). §8. *statement and proof read.*
- `New.IsSpread.exists_few_le_finrank_iSup_range` ([FewTranslates](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/FewTranslates.lean)): few spreading maps span almost everything (Lemma 8.2). §8. *statement and proof read.*
- `New.Data.isNearIsometry_e₀_comp_scaledPoincare` ([SpanningTheorem](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean)): the Poincaré map is a near isometry onto the target (Input B1). §8. *statement read.*
- `New.Data.targetDim_mul_sum_hilbertSchmidtNorm_sq_le` ([SpanningTheorem](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean)): the second moment of the Poincaré map (Input B2). §8. *statement read.*
- `New.Data.isSpread_goodPoincare` ([SpanningTheorem](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Spanning/SecondMoment/SpanningTheorem.lean)): the translates of the projected Poincaré map spread. §8. *statement read.*

## Theorem C (§9)

- `New.HeightLe` ([Heights](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/Heights.lean)): the height of a family of numbers indexed by primes and embeddings. §9. *statement read.*
- `New.TwistedLattice.covolume_add_index_nonneg` ([TwistedLattice](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/TwistedLattice.lean)): the product formula with a twist for each prime (Proposition 9.1). §9. *statement and proof read.*
- `New.Data.heightLe_chainDeterminant_one_div` ([LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean)): the height of $Z(1)/Z(\xi_\iota)$ (Lemma 9.2). §9. *statement and proof read.*
- `New.Data.mul_completion_cost_le` ([LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean)): the cost of completing to a basis (Lemma 9.3). §9. *statement and proof read.*
- `New.exists_isRegularFamily` ([FitTwistsExist](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Congruences/FitTwistsExist.lean)): a regular family of twists exists (Input C1). §9. *statement read.*
- `New.Data.heightLe_liftDeterminant_ratio` ([LiftVolumeHeight](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/OneLift/LiftVolumeHeight.lean)): the cost of one lift (Input C2). §9. *statement read.*
- `New.Data.exists_span_isAuxiliaryForm_eq_top` ([LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean)): auxiliary forms span the target (Input C4). §9. *reduction read; its input not.*

- `New.exists_negLogTheta_frobenius_congruence` ([FrobeniusCongruence](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/FormalGroup/FrobeniusCongruence.lean)): the Frobenius congruence for $-\log\theta$ (Fact 10.1). §10. *module note read.*
- `CMLattice.exists_exponent_tsum` ([Exponent](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/FormalGroup/Exponent.lean)): the exponent on one curve (Fact 10.2). §10. *module note read.*
- `New.exists_hasNormalForm` ([ThetaProducts](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/FormalGroup/ThetaProducts.lean)): the normal form of theta products (Facts 10.3–10.4). §10. *module note read.*
- `New.norm_jet_minorProd_le_of_hasNormalForm` ([Count](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Divisibility/Count.lean)): the count of divisibility (Fact 10.5). §10. *module note read.*
- `New.Data.exists_rpow_neg_localPrimeSumTotal_le_norm_coeff` ([BoundAttained](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Derivatives/Sharpness/BoundAttained.lean)): sharpness (Fact 10.6). §10. *module note read.*

Not yet indexed: the proofs of the inputs of §7–§9 (the seesaw identity, the size and divisibility of the chain, the second moment, the regular family of twists, single lifts and Hecke $L$-values) and the background files in `Lib`. The repository's own [INDEX.md](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/INDEX.md) and [GUIDE.md](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md) list every file.


## §17. Sections still to be written

*Outline only.*

The end goal is a complete human-readable proof of the generalized Riemann Hypothesis for Dirichlet $L$-functions. To be plain about where things stand: neither this paper nor any other account listed in the next section is yet such a proof. The analytic reduction (§4), the main inequality (§5) and the deduction of Theorems A, B and C from named inputs (§7–§9) are written out and checked against Lean. Sketches of every input, synthesised from the accounts in the next section, are in §10–§14. §15 lists what is still assumed. The inputs are not yet proved in full.

## The ledger

Here is what remains, measured in lines of the readable Lean edition at commit `72fead1`. Each entry names the folder, the inputs it proves, and its largest parts.

- `New/UpperBound`, 35,000 lines, Inputs A1–A4 (§7, sketched in §11): seesaw identity 9,000; elementary divisors 8,300; objects 7,900; divisibility 6,000; size 2,200; kernels 1,800.
- `New/Derivatives`, 12,000 lines, the divisibility behind Input A3. Summarised in §10; sketched in §11.
- `New/Spanning`, 59,000 lines, Inputs B1–B2 (§8, sketched in §12): frames 15,900; unfolding 14,800; remaining terms 14,100; Bessel functions 6,500; main term 5,800. The second-moment lemma itself is written in §8.
- `New/Determinant`, 21,700 lines, Inputs C3–C5 (§9, sketched in §13): exchange identity 8,800; auxiliary forms 7,800; chain 3,400; norms 1,300. The twist step is written in §9.
- `New/OneLift`, 17,300 lines, Input C2 (sketched in §13.3): comparison operator 8,700; Hecke values 4,500; false lifts 2,700.
- `New/Congruences`, 34,800 lines, Input C1 (sketched in §13.4–13.5): first order 10,800; lifting 9,100; Selmer 8,400; Galois representations 3,400; local loss 2,500.
- `New/Appendix`, 5,000 lines: discrete series.
- `New/Reduction`, 6,200 lines: written in §4–§9, except the choice of the data.
- `Lib`, 285,000 lines: background results. Each should be matched with a published theorem in the form used, or proved.

The order of work:

1. The zero-density estimate for quadratic twists behind Lemma 4.7.
2. The construction: the field $E$, the places, the spaces $X_j$ and $Y_j$, the forms, the chain of lifts and the scales.
3. `New/Derivatives`, then the inputs of Theorem A.
4. The inputs of Theorem C, which carry most of the arithmetic.
5. The inputs of Theorem B, which are mostly harmonic analysis.
6. Why $m$ cannot exceed about $\sqrt x$.
7. The `Lib` background.

The accounts in the next section already cover parts of this. In particular, Eric Vergo's blueprint gives an informal proof beside each of its entries, and Jimmie Adriazola's GRH manuscript follows the same readable Lean edition. Before a part is written here, it should be compared with those. To help, [send a reading](https://riemannstatementaday.github.io/#send).


## §18. Other accounts

*Draft.*

Several people are writing human-readable accounts of the two Lean proofs. They are independent of this page and of one another. As of 1 December 2026 none of them claims to be a complete proof independent of Lean. The [Wikipedia article](https://en.wikipedia.org/wiki/Alp%C3%B6ge's_proof_of_the_Riemann_hypothesis) says the same, and each account below states its own gaps. Sizes and dates are as each source gave them when checked on 1 December 2026.

## Of the shorter proof (GRH, the route followed here)

- **Eric Vergo, [GRH blueprint](https://eric-vergo.github.io/grh-lean/)** ([repository](https://github.com/eric-vergo/grh-lean), Apache-2.0, written with OpenAI Codex as the page says). Seven chapters on the readable edition of [lsernau/grh-lean](https://github.com/lsernau/grh-lean). Three of them are named for Theorems A, B and C. Each of its 95 entries has a statement and an informal proof beside its Lean declaration, and a reference audit records how citations were checked. It is the most systematic informal companion to the Lean source found here. Its sketches are the main source of §11–§13 here.
- **Jimmie Adriazola**, *The Alpöge–Claude Argument for the Riemann Hypothesis* (117 pages, 26 November 2026, `canonical/` in [jimjamzola/RH-Alpoge-Reconstruction](https://github.com/jimjamzola/RH-Alpoge-Reconstruction), CC BY 4.0). It follows the same readable Lean edition, is open for community review, and describes itself as conditional.
- **Michael Rubinstein** (Waterloo), [An outline of the shortened proof](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf) (45 pages, version of 27 November 2026, [project page](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)). A study guide in fifteen steps, in the language of classical analytic number theory. It proves the analytic reduction and the deduction from Theorems A, B and C, and outlines those three. It is a work in progress, written with AI tools.
- **[riemann-rev](https://nasqret.github.io/riemann-rev/)**. A reading of the condensed proof: a long handout, a reading edition, browsable notes with Lean source, and a catalogue of background results. It says plainly that no mathematician has refereed it.
- **[lsernau/grh-lean](https://github.com/lsernau/grh-lean)**, the shorter Lean proof itself. Its [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md) and the note at the head of every file are the basis of §6–§15 here. It has passed machine checks only.

## Of the original proof

- **Jimmie Adriazola**, *On Alpöge's Proof of the Riemann Hypothesis* (73 pages, 28 November 2026, `JustRH/` in the same repository). For $\zeta$ only. It marks each step it leaves out as a "landmine" and is conditional on them. The repository also holds a 293-page reconstruction of the original Lean archive, whose correspondence with the archive is partial.
- **Michael Rubinstein**, [The Alpöge–Claude proof of the Riemann hypothesis explained for the Riemann zeta function](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper.pdf) (265 pages, version 2, 22 November 2026). It reduces the proof to thirteen numbered hypotheses stated in classical terms. Work in progress.
- **[rh-lean-roadmap/rh-lean-roadmap](https://github.com/rh-lean-roadmap/rh-lean-roadmap)**: an exposition of the original proof with a source index and shorter reading guides (CC BY 4.0).
- **[shosonoda.github.io/lean-rh-alpoge](https://shosonoda.github.io/lean-rh-alpoge/grh.html)**: an independent build report on the Lean proofs.

If you know of another account, or of a correction to a description here, [send it as a reading](https://riemannstatementaday.github.io/#send) of the kind *Question or correction*.
