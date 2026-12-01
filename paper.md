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


## §6. The shorter proof, III: the three theorems

*Outline only.*

The main inequality of §5 rests on three theorems of the Lean development. This section states them in words and says what each rests on. Proofs are still to be written; each will become its own section as it is read.

> **Theorem A (short forms).** A suitable multiple of the projected Poincaré series has short lifts and small index: there is a spanning family of integral source forms whose target images, and all their translates by a finite group, have $m$-step lifts of logarithmic squared length at most $h - m\,\mathrm{rem}$, up to the error.

In Lean: `D.span_short_integralRamified_eq_top` and `D.indexLe_normalizedPoincare`, in [ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean). It rests on the *seesaw identity*: lifts along the chain that starts on the indefinite group, defined by automorphic integrals, are a fixed nonzero constant times lifts along chains of definite hermitian lattices, which are finite matrices of CM theta derivatives (`D.seesaw_identity`, in `New/UpperBound/Seesaw`). Their size and divisibility can then be computed term by term (`New/UpperBound/Divisibility`, `New/UpperBound/Size`).

> **Theorem B (enough forms).** A controlled number of translates of these forms span almost all of the target space.

In Lean: `D.enough_forms`. It rests on a second-moment computation: the Poincaré series is nearly an isometry whose translates spread evenly (`New/Spanning`). The ingredients are an unfolding, Bessel functions at the real places, Kloosterman-type sums and a sieve over all places.

> **Theorem C (integral forms are long).** For the same family, the covolume plus twice the index is at least about $h$ times the dimension.

In Lean: `D.integral_forms_long`, in [LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean). The proof reads the product formula at each prime $\ell$ in a family twisted by a character chosen for $\ell$ (`TwistedLattice.covolume_add_index_nonneg`). That turns the lower bound into ratios of Hecke $L$-values, whose heights are bounded through an exchange identity for theta integrals. The denominators that appear are controlled with Galois representations and Selmer groups (`New/Congruences`).

## What the three theorems rest on

The development sorts its background into `Lib` (results classed as known in the literature, often in a weaker form that suffices here) and `New` (the argument). `Lib` has about 177,000 lines, `New` about 122,000. Among the background: class field theory and Artin reciprocity; $\ell$-adic and Hodge cohomology; Galois representations of eigenforms, matched with Hecke polynomials for most Frobenius elements only; $p$-adic Hodge theory and Kisin modules; Shimura varieties; the Siegel–Weil and Rallis inner product formulas; a simple trace formula; a Chowla–Selberg formula; and primes in progressions. The [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md), §1, names the file for each, and [INDEX.md](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/INDEX.md) gives sources.

A human-readable proof will need either a written proof of each of these in the form used, or a precise citation of a published theorem that implies it. Matching each weakened `Lib` statement with the literature is a reading task in its own right.


## §7. The shorter proof: an index of its main statements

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

- `New.Data.span_short_integralRamified_eq_top` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): Theorem A(a): short integral source forms span the source. §5, §6. *statement read.*
- `New.Data.indexLe_normalizedPoincare` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): Theorem A(b): the index of a family of translates is at most $|t|\cdot\dim(\mathrm{source})\cdot 2fa\log^3 b$. §5, §6. *statement read.*
- `New.Data.enough_forms` ([ShortAndEnough](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/ShortAndEnough.lean)): Theorem B: few translates span almost all of the target. §5, §6. *statement read.*
- `New.Data.integral_forms_long` ([LongForms](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Determinant/Twist/LongForms.lean)): Theorem C: covolume $+\,2\cdot$index $\ge \dim\,(h - 3fa\log^4 b)$. §5, §6. *statement read.*
- `New.TwistedLattice.covolumeLe_of_normSqAt_le` ([TwistedLattice](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/TwistedLattice.lean)): Hadamard's inequality for twisted lattices. §5. *statement read.*


Not yet indexed: the internals of Theorems A–C (the seesaw identity, the second moment, the twists and Hecke $L$-values) and the background files in `Lib`. The repository's own [INDEX.md](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/INDEX.md) and [GUIDE.md](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md) list every file.


## §8. Sections still to be written

*Outline only.*

The end goal is a complete human-readable proof of the generalized Riemann Hypothesis for Dirichlet $L$-functions. Following the shorter proof, what remains, in order:

1. The zero-density estimate for quadratic twists behind Lemma 4.7, written out (now only sketched).
2. The objects of the construction: the CM field $E$, the places $\Phi_a$ and $\Phi_b$, source and target forms, the chain of lifts, and the scales.
3. Theorem A: the seesaw identity, then size and divisibility of the composite lift.
4. Theorem B: the second moment and the spanning theorem.
5. Theorem C: twists for each prime, the exchange identity, Hecke $L$-values and their denominators.
6. Why $m$ cannot exceed about $\sqrt x$: the error terms of Theorems A–C as functions of $m$.
7. The background results of `Lib`, each matched with a published theorem or proved.

Done so far: the proof of Theorem 4.1 from Landau's lemma (§4) and the main inequality with its consequences (§5). The original route of §3 continues to be read statement by statement on the main page. To help with either, [send a reading](https://riemannstatementaday.github.io/#send).


## §9. Other accounts

*Draft.*

Several groups are writing human-readable accounts of the two proofs. They are independent of this page and of one another, and none of them is complete. In alphabetical order of where they live:

- **[jimjamzola/RH-Alpoge-Reconstruction](https://github.com/jimjamzola/RH-Alpoge-Reconstruction)**: a conventional-language reconstruction of Alpöge's original route (CC BY 4.0).
- **[lsernau/grh-lean](https://github.com/lsernau/grh-lean)**: the shorter Lean proof itself. Its readable edition has a [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md), a glossary of its words and letters, a table of scales, and a note at the head of every file with its relation to the literature. It has passed machine checks only.
- **Michael Rubinstein (Waterloo), [Alpöge/Claude proof of GRH](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)**: an [outline of the shortened proof](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf) in fifteen steps, in the language of classical analytic number theory, which proves the analytic reduction and the deduction from Theorems A, B and C and outlines those three; and a longer [guide to the original proof for ζ](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper.pdf), which reduces it to numbered hypotheses stated in classical terms. Both are works in progress, written with AI tools, as the page says.
- **[rh-lean-roadmap/rh-lean-roadmap](https://github.com/rh-lean-roadmap/rh-lean-roadmap)**: an exposition of the original proof with a source index and shorter reading guides (CC BY 4.0).
- **[shosonoda.github.io/lean-rh-alpoge](https://shosonoda.github.io/lean-rh-alpoge/grh.html)**: an independent build report on the Lean proofs.

If you know of another, [send it as a reading](https://riemannstatementaday.github.io/#send) of the kind *Question or correction*.
