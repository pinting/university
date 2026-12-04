# Algebra és számelmélet – 2. ZH konzultáció

### Algebra és számelmélet · Második ZH előtti konzultáció (2026)

Az alábbi feladatlap a második zárthelyi előtti konzultáció anyagát dolgozza fel (kínai maradéktétel, Euler–Fermat-tétel és $\varphi$-függvény, prímhatvány modulusú kongruenciák, permutációk és determinánsok, számelméleti függvények és Möbius-inverzió, valamint a prímszámok eloszlása).

## 1. feladat

Mondjuk ki és bizonyítsuk be a **kínai maradéktételt** az
$$\begin{aligned}
x &\equiv a_1 \pmod{m_1} \\
&\;\;\vdots \\
x &\equiv a_n \pmod{m_n}
\end{aligned}$$
szimultán kongruenciarendszerre, ahol a modulusok páronként relatív prímek ($(m_i, m_j) = 1$, ha $i \neq j$), és $M = m_1 m_2 \cdots m_n$:

a) Konstruáljuk meg a megoldást az $M_i = \frac{M}{m_i}$ segédmodulusok és az $M_i M_i^* \equiv 1 \pmod{m_i}$ inverzek segítségével, majd igazoljuk, hogy a kapott $x$ valóban kielégíti mindegyik kongruenciát!

b) Bizonyítsuk be a megoldás egyértelműségét modulo $M$!

## 2. feladat

*(6. feladatsor 19. feladat.)* Egy kalózhajón a legénység aranypénzeket zsákmányolt. Ha $11$ egyenlő részre osztják a kincset, akkor $6$ érme marad ki. Ha $13$ egyenlő részre osztják, akkor $4$ érme marad, ha pedig $17$-re, akkor $12$. Legalább hány aranypénzt zsákmányoltak? Oldjuk meg az
$$\begin{aligned}
x &\equiv 6 \pmod{11} \\
x &\equiv 4 \pmod{13} \\
x &\equiv 12 \pmod{17}
\end{aligned}$$
kongruenciarendszert a kínai maradéktétel segítségével!

## 3. feladat

a) Hogyan határozható meg az $ax \equiv 1 \pmod m$ lineáris kongruencia megoldása az Euler–Fermat-tétel segítségével, ha $(a, m) = 1$?

b) Vezessük le a logikai szita elvével az Euler-féle $\varphi$-függvény zárt képletét az $n$ prímtényezős felbontásából kiindulva:
$$\varphi(n) = n \prod_{\substack{p \mid n \\ p \text{ prím}}} \left(1 - \frac{1}{p}\right).$$

## 4. feladat

a) *(6. feladatsor 20. feladat.)* Oldjuk meg az
$$x^3 + x + 57 \equiv 0 \pmod{27}$$
prímhatvány modulusú kongruenciát a modulus hatványain ($\bmod\ 3 \to \bmod\ 9 \to \bmod\ 27$) felfelé haladva!

b) Legfeljebb hány megoldása lehet egy $f(x) \equiv 0 \pmod p$ polinomkongruenciának prím modulus esetén, ha $\deg f = k$ (és $f \not\equiv 0 \pmod p$)? Teljesül-e ugyanez a korlát prímhatvány modulus esetén is?

## 5. feladat

Legyen $[n] = \{1, \dots, n\}$, és jelölje $S_n$ az $[n]$ halmaz permutációinak csoportját a kompozíció műveletével.

a) Definiáljuk egy $\pi \in S_n$ permutáció inverziószámát ($I(\pi)$), előjelét ($\operatorname{sgn}(\pi) = (-1)^{I(\pi)}$), valamint az $(a_1 \dots a_k)$ ciklust! Fogalmazzuk meg a diszjunkt ciklusfelbontásról szóló tételt és a kompozíció előjelére vonatkozó $\operatorname{sgn}(\pi\tau) = \operatorname{sgn}(\pi)\operatorname{sgn}(\tau)$ tulajdonságot!

b) *(7. feladatsor 8. feladat alapján.)* Adjuk meg a
$$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 3 & 1 & 4 & 2 & 8 & 5 & 7 & 6 \end{pmatrix}$$
permutáció inverziószámát, előjelét és diszjunkt ciklusfelbontását!

c) *(7. feladatsor 10. feladat.)* Írjuk fel diszjunkt ciklusok szorzataként a
$$(135)(24)(531)(14)$$
permutációt a $(\pi \circ \tau)(m) = \pi(\tau(m))$ (jobbról balra történő) kompozícióval!

## 6. feladat

Legyen $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ egy négyzetes mátrix.

a) Írjuk fel $\det A$ definícióját az $S_n$ permutációi segítségével („bástyaelhelyezések”), és magyarázzuk meg röviden a felépítését!

b) Mutassuk meg a definíció alapján, hogy ha az $A$ mátrixban felcserélünk két sort (vagy két oszlopot), akkor a determináns értéke $(-1)$-szeresére változik!

## 7. feladat

Legyen $g(n) = \sum_{d \mid n} f(d) = (f * \mathbf{1})(n)$ az $f$ számelméleti függvény összegzési függvénye, ahol $\mathbf{1}(n) = 1$ a konstans $1$ függvény, és $*$ a Dirichlet-konvolúciót jelöli.

a) Bizonyítsuk be a **Möbius-féle megfordítási formulát**:
$$g(n) = \sum_{d \mid n} f(d) \quad (\forall n \ge 1) \qquad \Longleftrightarrow \qquad f(n) = \sum_{d \mid n} \mu(d)\, g\left(\frac{n}{d}\right) \quad (\forall n \ge 1)$$
a Dirichlet-konvolúció és az $\varepsilon(n) = \left\lfloor \frac{1}{n} \right\rfloor = \sum_{d \mid n} \mu(d)$ egységelem segítségével!

b) Alkalmazzuk a Möbius-inverziót az osztók számára ($d(n) = \sum_{d \mid n} 1$), az osztók összegére ($\sigma(n) = \sum_{d \mid n} d$) és általánosabban az osztók $\alpha$-adik hatványösszegére ($\sigma_\alpha(n) = \sum_{d \mid n} d^\alpha$), azaz igazoljuk, hogy minden $n \ge 1$-re:
$$\sum_{t \mid n} \mu(t)\, d\left(\frac{n}{t}\right) = 1, \qquad \sum_{d \mid n} \mu(d)\, \sigma\left(\frac{n}{d}\right) = n, \qquad \sum_{d \mid n} \mu(d)\, \sigma_\alpha\left(\frac{n}{d}\right) = n^\alpha.$$

c) Bizonyítsuk be, hogy $\sum_{d \mid n} \varphi(d) = n$ a multiplikativitás és a prímhatványokon vett teleszkopikus összeg segítségével, majd írjuk fel ebből a Möbius-inverzióval a $\varphi(n)$ összegképletét!

## 8. feladat

Foglaljuk össze a prímszámok eloszlásával kapcsolatos főbb fogalmakat, tételeket és sejtéseket:

a) Mit állít a **prímszámtétel** a $\pi(x) = \sum_{p \le x} 1$, az $\frac{x}{\log x}$, az $\int_2^x \frac{dt}{\log t}$ és a $\psi(x) = \sum_{n \le x} \Lambda(n)$ függvényekről?

b) Hogyan definiáljuk a **Riemann-féle zéta-függvényt** ($\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s}$, $s > 1$) és komplex kiterjesztését? Mik a $\zeta(z) = 0$ egyenlet triviális gyökei, mit mond ki a **Riemann-sejtés** a nem triviális gyökökről, és milyen kapcsolatban áll a sejtés a prímszámtétel $R(x)$ hibatagjával, illetve a $\sum_{n \le x} \mu(n)$ összeggel?

c) Mit állít **Dirichlet tétele** az $a + d, a + 2d, a + 3d, \dots$ ($(a, d) = 1$) számtani sorozat prímjeiről, és mit mond ki **Linnik tétele** (valamint az általánosított Riemann-sejtés) a sorozat legkisebb $\Pi(a, d)$ prímjéről?
