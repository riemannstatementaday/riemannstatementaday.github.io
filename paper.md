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

The box is what removes the circularity: the twists could only hide a zero of some $L(s, \psi)$ by having zeros near it themselves, and $d$ was chosen so that they have none there.

## The bound, and the theorem

> **Theorem 4.2 (the one-sided bound).** Let $18480 \mid q_0$, let $d \equiv q_0/2 - 1 \pmod{q_0}$ be prime, and let $\varepsilon > 0$. Then $R(y) \le y^{-1/2 + \varepsilon}$ for all large $y$.

This is `New.eventually_primeRemainder_le_rpow` ([OneSidedBound](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/OneSidedBound.lean)). It is the heart of the proof, and §5 and §6 are about it. The modulus $18480 = 16 \cdot 3 \cdot 5 \cdot 7 \cdot 11$ comes from the construction: it makes $d \equiv 7 \pmod 8$, it makes $2$ and $3$ split in $K$, and it puts the roots of unity of order $5040 = 7!$ into the cyclotomic field used later. ([Rubinstein's outline](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf) notes that the factor $11$ is not needed.)

> **Theorem 4.3 (GRH, half-plane form).** Theorem 2.3 holds.

*Proof.* Let $\chi$ be a character modulo $q$ and $\mathrm{Re}\,\rho > 1/2$, with $\rho \ne 1$ if $\chi$ is principal. If $\rho = 1$, $L(1, \chi) \ne 0$ by Dirichlet's theorem. Otherwise choose $\beta$ with $1/2 < \beta < \mathrm{Re}\,\rho$. Put $q_0 = 18480\,q$ and $d_0 = q_0/2 - 1 = 9240\,q - 1$; then $d_0$ is odd and $q_0 = 2(d_0 + 1)$, so $d_0$ is prime to $q_0$, and $d_0 \equiv 7 \pmod 8$. For every prime $d \equiv d_0 \pmod{q_0}$, Theorem 4.2 with $\varepsilon = \beta - 1/2$ gives $R(x) \le x^{\beta - 1}$ for large $x$. Theorem 4.1, applied to the character modulo $q_0$ induced by $\chi$, gives $L(\rho, \chi') \ne 0$. Inducing multiplies $L(s, \chi)$ by finitely many factors $1 - \chi(p)p^{-s}$, so $L(\rho, \chi) \ne 0$. ∎

This is `New.grh`, and with §2 it gives the Riemann Hypothesis: `riemannHypothesis` in [Main.lean](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Main.lean) is `New.zeta_zeros_on_line New.grh`.

## What this section does not prove

- *The zero-density estimate* for quadratic twists used to choose $d$ (`exists_entireL_quadTwist_ne_zero`, from a Pólya–Vinogradov count in `Lib/Analytic/QuadraticTwist`). It is classical in kind; a written proof is still wanted here.
- *Theorem 4.2.* Everything that is new in the proof lies there.


## §5. The shorter proof, II: size against divisibility

*Draft.*

This section explains why Theorem 4.2 should be true, and how it is reduced to one inequality. It follows the module note of [MainInequality](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/MainInequality.lean), the [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md) and [Rubinstein's outline](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf), Steps 5–10. It describes the shape of the argument; the theorems it combines are stated in §6.

## Chebyshev's principle

Chebyshev bounded $\psi(x) = \sum_{n \le x} \Lambda(n)$ from above by looking at one integer. The central binomial coefficient $\binom{2n}{n}$ is at most $4^n$, and every prime $p$ with $n < p \le 2n$ divides it. So $\sum_{n < p \le 2n} \log p \le n \log 4$. The principle: *a positive integer that is forced to be divisible by many primes, but is not too large, bounds a sum over those primes from above.* Comparing the size of $\binom{2n}{n}$ with its divisibility gives only a constant factor, because the divisibility of factorials by prime powers is rounded at every power of $p$. The new proof finds integers whose forced divisibility is rounded much less often, and it compares size with divisibility to leading order. The error of that comparison is what becomes $R(y)$.

## Where the divisibility comes from

Let $p$ be a prime inert in $K = \mathbb{Q}(\sqrt{-d})$. Elliptic curves with complex multiplication by the integers of $K$ have supersingular reduction at $p$. This forces high-order derivatives of the associated theta functions to be divisible by prescribed powers of $p$. The classical example is $K = \mathbb{Q}(i)$: the Taylor coefficients of the lemniscate sine of order at least $p$ are divisible by $p$ for every prime $p \equiv 3 \pmod 4$. The derivatives are algebraic numbers, so divisibility makes sense, and their Galois conjugates are again theta derivatives of conjugate lattices, so their size can be bounded at every complex embedding. The weight $1 - \chi_d$ of §4 is exactly the gain at odd powers of inert primes.

To compare size with divisibility at leading order, vectors of derivatives are measured in a Gaussian norm in which the monomial $z^j$ has squared length $j!$. Then a derivative of order $j$ is charged $\log j!$ plus a term linear in $j$. The constant in that linear term is the period of the lattice, which the Chowla–Selberg formula expresses through $\frac{L'}{L}(1, \chi_d)$ and Euler's constant; these are exactly the constants that appear in the expected value of the prime sum.

## One Gram determinant instead of one integer

A single algebraic number does not carry enough divisibility. The proof uses many vectors $v_1, \dots, v_n$ at once and the Gram determinant $\det(\langle v_i, v_j \rangle) > 0$. Hadamard's inequality bounds it from above by the product of the squared lengths. The product formula bounds it from below: its size at the complex places is at least its divisibility at the finite places. That is the higher-dimensional form of "a nonzero integer is at least $1$". In Lean these vectors form a *twisted lattice*, with an index (the divisibility gained) and a covolume (the size) ([TwistedLattice](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Lattices/TwistedLattice.lean)).

The vectors are theta lifts. Start with forms on a definite unitary group over the cyclotomic field $E = K(\zeta)$ of large degree, push them by Poincaré series into target forms on an indefinite unitary group, and lift along a chain of $m$ theta lifts to a definite group. Each lift differentiates, so each brings the inert-prime divisibility once more.

## The main inequality

Write $\dim$ for the dimension of the target space, $h$ for the *main amount* (a very large quantity, $m k$ times the cost of one direction of differentiation) and $\mathrm{rem}$ for the *total remainder*, the prime sums at the relevant places less their expected value. Theorems A and B (§6) give a family of $n \le \dim$ target forms with $n \ge \dim/2$, a bound $V$ for the logarithm of the squared covolume of their lifts and a bound $\delta$ for their index. Theorem C gives the lower bound. Up to errors,
$$h \;\le\; \frac{V + 2\delta}{\dim} \;\le\; h - \frac{n}{\dim}\, m\, \mathrm{rem}.$$
The main amount $h$ cancels without ever being evaluated, and what is left is an upper bound for $\mathrm{rem}$. This is `star_inequality`. Its module note lists what cancels against what:

- the gains in the size of the chain, against the normalising factor of the Poincaré series;
- the period constant, against the constant in the expected value of the prime sums;
- the excess size of each of the $m$ lifts, against $\log N$ for an auxiliary prime level $N$ chosen to absorb it;
- the main terms $\log x$, $\log x_1$ of the prime sums, against their expected value.

The errors per dimension are of order $f a \log^4 b$ for the size, $20\log(1 + 2b^2) \cdot f a \log^3 b$ for the index and $3 f a \log^4 b$ for the covolume, where $f$ is the number of infinite places of $E$, $a = xb$, and $b$ is a scale far above $x$.

## Why the exponent is $1/2$

Each of the $m$ lifts adds the inert-prime divisibility once, a gain linear in $m$. The bounds for the accumulated costs of the chain are quadratic in $m$. Dividing by $m$, the remainder at the point $x$ is at most about $m^{-1}$ times the error unit, which is affordable only for $m$ up to about $\sqrt x$. With $m \asymp \sqrt x$ (in Lean $m$ is a power of $2$ in $[\sqrt x, 2\sqrt x]$), the remainder is at most $x^{-1/2 + \varepsilon}$. So the exponent $1/2$ of the Riemann Hypothesis appears as the square root of the number of lifts one can afford.

The remaining prime sums, over classes other than $n \equiv 1$, enter at a much larger cut-off $x_1$, where the classical prime number theorem with error term already bounds them ([PrimeNumberTheorem](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/New/Reduction/Zeros/PrimeNumberTheorem.lean)).

## The scales

$q_0$ and $d$ are fixed, $x \to \infty$, and the other parameters are powers or exponentials of $x$: $m \in [\sqrt x, 2\sqrt x]$ lifts, ranks $r \approx x^5$, a number $T \approx x^{11}$ of places at which the derivatives are taken, a much larger cut-off $x_1 = \lfloor \exp(x^{\varepsilon/6}) \rfloor$ and a scale $b$ with $\log b \approx x^\varepsilon$. The full table is in §3 of the [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md).

**Status.** This section is a summary of the argument's design, written from the module notes and the outline, and checked against them; the individual claims have not yet been read against the proofs in Lean. Readings of `star_inequality` and of the files of `New/Reduction` are the next step.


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


## §7. Sections still to be written

*Outline only.*

The end goal is a complete human-readable proof of the generalized Riemann Hypothesis for Dirichlet $L$-functions. Following the shorter proof, what remains, in order:

1. The zero-density estimate for quadratic twists used in Theorem 4.1, written out.
2. The proof of Theorem 4.1 from Landau's lemma: the transform of the remainder, its poles and residues.
3. The objects of the construction: the CM field $E$, the places $\Phi_a$ and $\Phi_b$, source and target forms, the chain of lifts, and the scales.
4. The main inequality, read against `star_inequality`, with its error terms.
5. Theorem A: the seesaw identity, then size and divisibility of the composite lift.
6. Theorem B: the second moment and the spanning theorem.
7. Theorem C: twists for each prime, the exchange identity, Hecke $L$-values and their denominators.
8. The background results of `Lib`, each matched with a published theorem or proved.

The original route of §3 continues to be read statement by statement on the main page. To help with either, [send a reading](https://riemannstatementaday.github.io/#send).


## §8. Other accounts

*Draft.*

Several groups are writing human-readable accounts of the two proofs. They are independent of this page and of one another, and none of them is complete. In alphabetical order of where they live:

- **[jimjamzola/RH-Alpoge-Reconstruction](https://github.com/jimjamzola/RH-Alpoge-Reconstruction)**: a conventional-language reconstruction of Alpöge's original route (CC BY 4.0).
- **[lsernau/grh-lean](https://github.com/lsernau/grh-lean)**: the shorter Lean proof itself. Its readable edition has a [reading guide](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/GUIDE.md), a glossary of its words and letters, a table of scales, and a note at the head of every file with its relation to the literature. It has passed machine checks only.
- **Michael Rubinstein (Waterloo), [Alpöge/Claude proof of GRH](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)**: an [outline of the shortened proof](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/rh-outline.pdf) in fifteen steps, in the language of classical analytic number theory, which proves the analytic reduction and the deduction from Theorems A, B and C and outlines those three; and a longer [guide to the original proof for ζ](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/zeta-paper.pdf), which reduces it to numbered hypotheses stated in classical terms. Both are works in progress, written with AI tools, as the page says.
- **[rh-lean-roadmap/rh-lean-roadmap](https://github.com/rh-lean-roadmap/rh-lean-roadmap)**: an exposition of the original proof with a source index and shorter reading guides (CC BY 4.0).
- **[shosonoda.github.io/lean-rh-alpoge](https://shosonoda.github.io/lean-rh-alpoge/grh.html)**: an independent build report on the Lean proofs.

If you know of another, [send it as a reading](https://riemannstatementaday.github.io/#send) of the kind *Question or correction*.
