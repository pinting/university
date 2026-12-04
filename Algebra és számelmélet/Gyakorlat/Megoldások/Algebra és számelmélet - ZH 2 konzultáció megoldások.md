# Algebra és számelmélet – 2. ZH konzultáció – megoldások

### Algebra és számelmélet · Második ZH előtti konzultáció (2026)

Alapfogalmak és tételek a konzultációhoz:

- **Kínai maradéktétel (CRT):** Páronként relatív prím $m_1, \dots, m_n$ modulusok esetén az $x \equiv a_i \pmod{m_i}$ ($1 \le i \le n$) szimultán kongruenciarendszernek létezik megoldása, és az egyértelmű modulo $M = m_1 \cdots m_n$.
- **Euler–Fermat-tétel és $\varphi(n)$:** Ha $\operatorname{lnko}(a, m) = 1$, akkor $a^{\varphi(m)} \equiv 1 \pmod m$, így $a^{-1} \equiv a^{\varphi(m)-1} \pmod m$. Az Euler-féle $\varphi$-függvény szitaképlete $\varphi(n) = n \prod_{p \mid n}(1 - 1/p)$.
- **Prímhatvány modulusok:** Az $f(x) \equiv 0 \pmod{p^k}$ kongruencia megoldásait $\bmod\ p \to \bmod\ p^2 \to \dots \to \bmod\ p^k$ lépésekben emeljük fel. Prím modulusra ($p$) egy $k$-adfokú nem azonosan nulla polinomnak legfeljebb $k$ gyöke lehet; prímhatvány modulusra ez a korlát már nem érvényes.
- **Permutációk és determinánsok:** Minden $\pi \in S_n$ egyértelműen felírható diszjunkt ciklusok szorzataként, előjele $\operatorname{sgn}(\pi) = (-1)^{I(\pi)}$ multiplikatív. A determináns $\det A = \sum_{\pi \in S_n} \operatorname{sgn}(\pi) a_{1\pi(1)} \cdots a_{n\pi(n)}$, sor- vagy oszlopcsere előjelet vált.
- **Számelméleti függvények:** A Dirichlet-konvolúcióban $\varepsilon(n) = \lfloor 1/n \rfloor$ az egységelem, $\mathbf{1} * \mu = \varepsilon$, innen $g = f * \mathbf{1} \iff f = \mu * g$ (Möbius-inverzió).
- **Prímszámok eloszlása:** Prímszámtétel ($\pi(x) \sim \frac{x}{\log x} \sim \operatorname{Li}(x)$, $\psi(x) \sim x$), Riemann-féle $\zeta$-függvény és Riemann-sejtés, Dirichlet és Linnik tétele számtani sorozatok prímjeiről.

---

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

**Megoldás.**

> **Tétel (Kínai maradéktétel).** Ha $m_1, \dots, m_n \in \mathbb{N}^+$ páronként relatív prímek — azaz $(m_i, m_j) = 1$ minden $i \neq j$ esetén —, és $a_1, \dots, a_n \in \mathbb{Z}$ tetszőleges egészek, akkor az $x \equiv a_i \pmod{m_i}$ ($1 \le i \le n$) kongruenciarendszernek **létezik** közös egész megoldása, és ez a megoldás **egyértelmű modulo $M = m_1 m_2 \cdots m_n$** ($\exists!\, x \pmod M$).

### a) Létezés (konstruktív bizonyítás)

1. Definiáljuk minden $1 \le i \le n$ indexre a komplementer szorzatot:
   $$M_i = \frac{M}{m_i} = \prod_{j \neq i} m_j.$$
2. Mivel $m_i$ minden $j \neq i$-re relatív prím $m_j$-hez, relatív prím ezek szorzatához is, vagyis:
   $$(m_i, M_i) = 1.$$
   Ezért az $M_i y \equiv 1 \pmod{m_i}$ lineáris kongruenciának (hiszen $(M_i, m_i) = 1 \mid 1$) létezik megoldása: jelölje ezt az $M_i$ modulo $m_i$ vett inverzét $M_i^*$, tehát:
   $$\exists\, M_i^* \in \mathbb{Z} : \qquad M_i M_i^* \equiv 1 \pmod{m_i}.$$
3. Állítsuk össze a megoldást az alábbi lineáris kombinációval:
   $$x = a_1 M_1 M_1^* + a_2 M_2 M_2^* + \dots + a_n M_n M_n^* = \sum_{j=1}^n a_j M_j M_j^* \pmod M.$$
4. **Ellenőrzés:** Rögzítsünk egy tetszőleges $1 \le i \le n$ indexet, és vizsgáljuk $x$ maradékát modulo $m_i$:
   - Minden $j \neq i$ indexre $m_i$ tényezője $M_j$-nek, azaz $m_i \mid M_j$, így $M_j \equiv 0 \pmod{m_i}$. Emiatt az összegben az összes $j \neq i$ tag eltűnik modulo $m_i$!
   - Egyedül az $i$-edik tag marad meg:
     $$x \equiv a_i M_i M_i^* \equiv a_i \cdot 1 = a_i \pmod{m_i}.$$
   Tehát a konstruált $x$ valóban kielégíti a rendszer mindegyik kongruenciáját.

### b) Egyértelműség modulo $M$

Tegyük fel indirekt módon, hogy létezik két olyan megoldás ($x$ és $y$), amelyek modulo $M$ **különböznek**:
$$x \not\equiv y \pmod M \quad \Longleftrightarrow \quad x - y \not\equiv 0 \pmod M,$$
miközben mindkettő kielégíti a rendszert minden $1 \le i \le n$-re:
$$\left.\begin{aligned} x &\equiv a_i \pmod{m_i} \\ y &\equiv a_i \pmod{m_i} \end{aligned}\right\} \implies x - y \equiv 0 \pmod{m_i} \qquad (\forall\, 1 \le i \le n).$$
Ez azt jelenti, hogy minden $1 \le i \le n$-re $m_i \mid (x - y)$. Mivel azonban $m_1, \dots, m_n$ páronként relatív prímek, szorzatuk is osztja a különbséget:
$$M = m_1 m_2 \cdots m_n \mid (x - y) \implies x - y \equiv 0 \pmod M,$$
ami **ellentmond** az $x - y \not\equiv 0 \pmod M$ feltevésnek. Tehát a megoldás egyértelmű modulo $M$. $\blacksquare$

::: elmelet
**Elméleti háttér — az $ax \equiv b \pmod m$ lineáris kongruencia szerepe.** A konstrukcióban minden $M_i^*$ inverz megtalálása egy $M_i y \equiv 1 \pmod{m_i}$ típusú lineáris kongruencia megoldását jelenti. Emlékeztetőül: az $ax \equiv b \pmod m$ kongruencia pontosan akkor oldható meg, ha $d = (a, m) \mid b$, és ilyenkor pontosan $d$ darab inkongruens megoldása van modulo $m$ (amelyek egyetlen megoldást alkotnak modulo $\frac{m}{d}$). Mivel itt $(M_i, m_i) = 1$, az inverz mindig létezik és egyértelmű modulo $m_i$.
:::

---

## 2. feladat

*(6. feladatsor 19. feladat.)* Egy kalózhajón a legénység aranypénzeket zsákmányolt. Ha $11$ egyenlő részre osztják a kincset, akkor $6$ érme marad ki. Ha $13$ egyenlő részre osztják, akkor $4$ érme marad, ha pedig $17$-re, akkor $12$. Legalább hány aranypénzt zsákmányoltak? Oldjuk meg az
$$\begin{aligned}
x &\equiv 6 \pmod{11} \\
x &\equiv 4 \pmod{13} \\
x &\equiv 12 \pmod{17}
\end{aligned}$$
kongruenciarendszert a kínai maradéktétel segítségével!

**Megoldás.**

A három modulus $m_1 = 11$, $m_2 = 13$ és $m_3 = 17$ különböző prímszámok, így páronként relatív prímek. Alkalmazható a kínai maradéktétel:

1. **A közös modulus és a segédmodulusok ($M_i = M/m_i$):**
   $$M = 11 \cdot 13 \cdot 17 = 143 \cdot 17 = 2431.$$
   $$\begin{aligned}
   M_1 &= 13 \cdot 17 = 221, \\
   M_2 &= 11 \cdot 17 = 187, \\
   M_3 &= 11 \cdot 13 = 143.
   \end{aligned}$$

2. **Az $M_i^*$ inverzek meghatározása ($M_i M_i^* \equiv 1 \pmod{m_i}$):**
   - **I.** $221 M_1^* \equiv 1 \pmod{11}$. Mivel $20 \cdot 11 = 220$, azért $221 \equiv 1 \pmod{11}$, tehát:
     $$M_1^* \equiv 1 \pmod{11}.$$
   - **II.** $187 M_2^* \equiv 1 \pmod{13}$. Mivel $187 = 14 \cdot 13 + 5 \equiv 5 \pmod{13}$, a megoldandó kongruencia $5 M_2^* \equiv 1 \pmod{13}$. Vegyük észre, hogy $5 \cdot 5 = 25 \equiv -1 \pmod{13}$, vagyis az ellentettje ad $1$-et:
     $$M_2^* \equiv -5 \equiv 8 \pmod{13}$$
     *(ellenőrzés: $5 \cdot 8 = 40 = 3 \cdot 13 + 1 \equiv 1 \pmod{13}$ ✓)*.
   - **III.** $143 M_3^* \equiv 1 \pmod{17}$. Mivel $143 = 170 - 27 \equiv -27 \equiv 7 \pmod{17}$ (hiszen $143 = 8 \cdot 17 + 7$), a kongruencia $7 M_3^* \equiv 1 \pmod{17}$, ahonnan $7 \cdot 5 = 35 = 2 \cdot 17 + 1$ miatt:
     $$M_3^* \equiv 5 \pmod{17}.$$

3. **A megoldás összeállítása:**
   $$x \equiv \underbrace{6}_{a_1} \cdot \underbrace{221}_{M_1} \cdot \underbrace{1}_{M_1^*} + \underbrace{4}_{a_2} \cdot \underbrace{187}_{M_2} \cdot \underbrace{8}_{M_2^*} + \underbrace{12}_{a_3} \cdot \underbrace{143}_{M_3} \cdot \underbrace{5}_{M_3^*} \pmod{2431}.$$
   Számoljuk ki az összeget:
   $$x \equiv 1326 + 5984 + 8580 = 15890 \pmod{2431}.$$
   Redukáljuk $15890$-et modulo $2431$ ($6 \cdot 2431 = 14586$, és $15890 - 14586 = 1304$):
   $$x \equiv \mathbf{1304} \pmod{2431}.$$

*Ellenőrzés:* $1304 = 118 \cdot 11 + 6$, $\;1304 = 100 \cdot 13 + 4$, $\;1304 = 76 \cdot 17 + 12$. ✓

**Legalább $1304$ aranypénzt zsákmányoltak.**

::: elmelet
**Elméleti háttér — gyors trükkök az inverzkereséshez és a redukcióhoz.** Ha $5 M_2^* \equiv 1 \pmod{13}$ esetén észrevesszük, hogy $5^2 = 25 \equiv -1 \pmod{13}$, akkor $-5$ azonnal inverz ($5 \cdot (-5) \equiv 1 \pmod{13}$). Hasonlóan $143 \equiv 143 - 170 = -27 \equiv -27 + 34 = 7 \pmod{17}$ gyorsan csökkenti a nagy együtthatókat. Az általános esetben, ha az $M_i^*$ inverz fejben nehezen látszik, az euklideszi algoritmus vagy (kisebb $\varphi(m_i)$ esetén) az Euler–Fermat-tétel adja meg.
:::

---

## 3. feladat

a) Hogyan határozható meg az $ax \equiv 1 \pmod m$ lineáris kongruencia megoldása az Euler–Fermat-tétel segítségével, ha $(a, m) = 1$?

b) Vezessük le a logikai szita elvével az Euler-féle $\varphi$-függvény zárt képletét az $n$ prímtényezős felbontásából kiindulva:
$$\varphi(n) = n \prod_{\substack{p \mid n \\ p \text{ prím}}} \left(1 - \frac{1}{p}\right).$$

**Megoldás.**

### a) Inverz az Euler–Fermat-tétellel
Mivel $(a, m) = 1$, az Euler–Fermat-tétel szerint:
$$a^{\varphi(m)} \equiv 1 \pmod m.$$
Mivel $\varphi(m) \ge 1$ minden $m \ge 1$-re, a bal oldalt szétírhatjuk $a \cdot a^{\varphi(m) - 1} \equiv 1 \pmod m$ alakba, tehát az $ax \equiv 1 \pmod m$ kongruencia egy megoldása közvetlenül:
$$x \equiv a^{\varphi(m) - 1} \pmod m.$$

### b) Az Euler-féle $\varphi(n)$ formula bizonyítása a logikai szitával
A $\varphi(n)$ definíció szerint az $\{1, 2, \dots, n\}$ halmaz azon elemeinek száma, amelyek relatív prímek $n$-hez — vagyis amelyek **egyik** $n$-et osztó prímszámmal sem oszthatók.

Legyen $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n$ kanonikus prímtényezős felbontása ($p_1, \dots, p_k$ páronként különböző prímek, $\alpha_i \ge 1$). Jelölje $A_i$ az $\{1, \dots, n\}$ halmaz $p_i$-vel osztható elemeinek halmazát ($1 \le i \le k$).
- Egy $1 \le j \le n$ szám pontosan akkor **nem** relatív prím $n$-hez, ha legalább egy $A_i$-be beletartozik.
- Bármely $1 \le i_1 < i_2 < \dots < i_r \le k$ indexekre a $p_{i_1}, \dots, p_{i_r}$ prímek mindegyikével pontosan a szorzatukkal, $p_{i_1}\cdots p_{i_r}$-rel osztható számok oszthatók; mivel $p_{i_1}\cdots p_{i_r} \mid n$, ezek száma $\{1, \dots, n\}$-ben pontosan $\frac{n}{p_{i_1}\cdots p_{i_r}}$!

Alkalmazva a logikai szita formuláját:
$$\begin{aligned}
\varphi(n) &= n - \sum_{1 \le i \le k} \frac{n}{p_i} + \sum_{1 \le i < j \le k} \frac{n}{p_i p_j} - \dots + (-1)^k \frac{n}{p_1 p_2 \cdots p_k} \\
&= n \left(1 - \frac{1}{p_1}\right)\left(1 - \frac{1}{p_2}\right)\cdots\left(1 - \frac{1}{p_k}\right) \\
&= \mathbf{n \prod_{\substack{p \mid n \\ p \text{ prím}}} \left(1 - \frac{1}{p}\right)}. \qquad \blacksquare
\end{aligned}$$

::: elmelet
**Elméleti háttér — az Euler-féle szorzatképlet két arca.** A fenti szitás bizonyítás közvetlenül a $\{1, \dots, n\}$ halmazból szűri ki a prímosztók többszöröseit, és ehhez szükség van az $n$ prímtényezős felbontására. Ugyanez a képlet megkapható a $\varphi$ multiplikativitásából (a kínai maradéktétellel) és a $\varphi(p^\alpha) = p^\alpha - p^{\alpha-1} = p^\alpha(1 - 1/p)$ prímhatvány-értékből is.
:::

---

## 4. feladat

a) *(6. feladatsor 20. feladat.)* Oldjuk meg az
$$x^3 + x + 57 \equiv 0 \pmod{27}$$
prímhatvány modulusú kongruenciát a modulus hatványain ($\bmod\ 3 \to \bmod\ 9 \to \bmod\ 27$) felfelé haladva!

b) Legfeljebb hány megoldása lehet egy $f(x) \equiv 0 \pmod p$ polinomkongruenciának prím modulus esetén, ha $\deg f = k$ (és $f \not\equiv 0 \pmod p$)? Teljesül-e ugyanez a korlát prímhatvány modulus esetén is?

**Megoldás.**

### a) Az $x^3 + x + 57 \equiv 0 \pmod{27}$ kongruencia megoldása
Először egyszerűsítsük a konstanst modulo $27$: mivel $57 = 2 \cdot 27 + 3 \equiv 3 \pmod{27}$, a feladat ekvivalens az
$$x^3 + x + 3 \equiv 0 \pmod{27}$$
kongruenciával ($27 = 3^3$).

1. **1. lépés: megoldás modulo $3$.**
   Ha $x^3 + x + 3 \equiv 0 \pmod{27}$, akkor modulo $3$ is teljesül:
   $$x^3 + x + 3 \equiv 0 \pmod 3 \iff x^3 + x \equiv 0 \pmod 3.$$
   Próbáljuk ki a $0, 1, 2$ maradékosztályokat modulo $3$:
   - $x \equiv 0$: $0^3 + 0 = 0 \equiv 0 \pmod 3$ ✓
   - $x \equiv 1$: $1^3 + 1 = 2 \not\equiv 0 \pmod 3$ ✗
   - $x \equiv 2$: $2^3 + 2 = 10 \equiv 1 \not\equiv 0 \pmod 3$ ✗
   Így modulo $3$ az egyetlen megoldás $x \equiv 0 \pmod 3$, azaz:
   $$x = 3k, \qquad k \in \mathbb{Z}.$$

2. **2. lépés: felemelés modulo $3^2 = 9$-re.**
   Helyettesítsük $x = 3k$-t az $x^3 + x + 3 \equiv 0 \pmod 9$ kongruenciába:
   $$(3k)^3 + 3k + 3 \equiv 0 \pmod 9 \iff 27k^3 + 3k + 3 \equiv 0 \pmod 9.$$
   Mivel $27k^3 \equiv 0 \pmod 9$, ez egyszerűsödik:
   $$3k + 3 \equiv 0 \pmod 9 \iff 3k \equiv -3 \pmod 9.$$
   Itt $(3, 9) = 3 \mid -3$, így modulo $9$-ben $3$ megoldás van, amelyek egyetlen megoldási osztályt adnak modulo $\frac{9}{(9, 3)} = 3$:
   $$k \equiv -1 \pmod 3 \implies k = 3m - 1, \qquad m \in \mathbb{Z}.$$
   Visszaírva $x$-be:
   $$x = 3(3m - 1) = 9m - 3 \qquad (\text{azaz } x \equiv 6 \pmod 9).$$

3. **3. lépés: felemelés modulo $3^3 = 27$-re.**
   Helyettesítsük $x = 9m - 3$-at az $x^3 + x + 3 \equiv 0 \pmod{27}$ kongruenciába:
   $$(9m - 3)^3 + (9m - 3) + 3 \equiv 0 \pmod{27}.$$
   Fejtsük ki a köböt:
   $$9^3 m^3 - 3(9m)^2 \cdot 3 + 3(9m) \cdot 3^2 - 3^3 + 9m \equiv 0 \pmod{27}.$$
   Vegyük észre, hogy:
   - $9^3 = 3^6 \equiv 0 \pmod{27}$,
   - $3(9m)^2 \cdot 3 = 9^3 m^2 \equiv 0 \pmod{27}$,
   - $3(9m) \cdot 3^2 = 27 \cdot 9m \equiv 0 \pmod{27}$,
   - $-3^3 = -27 \equiv 0 \pmod{27}$.
   Tehát az összes tag eltűnik a $9m$ kivételével:
   $$9m \equiv 0 \pmod{27}.$$
   Osszuk el a kongruenciát és a modulust $(9, 27) = 9$-cel:
   $$m \equiv 0 \pmod{\frac{27}{(9, 27)} = 3} \implies m = 3\ell, \qquad \ell \in \mathbb{Z}.$$
   Ezt visszahelyettesítve:
   $$x = 9(3\ell) - 3 = 27\ell - 3, \qquad \text{vagyis} \qquad \mathbf{x \equiv -3 \equiv 24 \pmod{27}}.$$

*Ellenőrzés:* $(-3)^3 + (-3) + 57 = -27 - 3 + 57 = 27 \equiv 0 \pmod{27}$. ✓

### b) A gyökök száma prím és prímhatvány modulus esetén
- **Prím modulus ($p$ prím):** Lagrange tétele szerint ha $f \in \mathbb{Z}[x]$ fokszáma $\deg f = k$ (és $f$ nem azonosan nulla modulo $p$, azaz legalább egy együtthatója nem osztható $p$-vel), akkor az $f(x) \equiv 0 \pmod p$ kongruenciának **legfeljebb $k$ darab** inkongruens megoldása lehet modulo $p$.
- **Prímhatvány modulus ($p^\alpha$, $\alpha \ge 2$):** A fenti korlát **már nem igaz** általánosan! Például:
  - Az $x^2 \equiv 0 \pmod{p^2}$ másodfokú kongruenciának $p$ darab megoldása van ($0, p, 2p, \dots, (p-1)p$), ami tetszőlegesen nagy $p$-re meghaladja a $2$-t.
  - Az $x^2 - 1 \equiv 0 \pmod 8$ másodfokú kongruenciának $4$ megoldása van ($x \equiv 1, 3, 5, 7 \pmod 8$).
  Ennek oka, hogy $\mathbb{Z}_{p^\alpha}$ ($\alpha \ge 2$) **nem test**, vannak benne nullosztók (ha $p \mid a$ és $p \mid b$, akkor $p^2 \mid ab$, még ha $p^2 \nmid a, b$ is).

::: elmelet
**Elméleti háttér — Lagrange tétele és a Hensel-felemelés.** Prím modulus esetén $\mathbb{Z}_p$ test, így érvényes benne a polinomgyűrű maradékos osztása és a gyöktényező-kiemelés: ha $x_0$ gyöke $f$-nek $\mathbb{Z}_p$-ben, akkor $f(x) \equiv (x - x_0)g(x) \pmod p$ valamely $(k-1)$-edfokú $g$-vel, amiből indukcióval jön a legfeljebb $k$ gyök korlátja. Prímhatvány ($p^\alpha$) esetén ez azért sérül, mert $\mathbb{Z}_{p^\alpha}$-ban léteznek nullosztók (a $p$ többszörösei). A felemelési lépésekben kapott $c \cdot k \equiv b \pmod p$ típusú lineáris kongruenciák mindig eldöntik, hogy egy adott modulo $p^r$ gyök egyetlen ágon folytatódik-e (ha a derivált $f'(x_r) \not\equiv 0 \pmod p$, mint jelen feladatban, ahol $f'(x) = 3x^2 + 1 \equiv 1 \not\equiv 0 \pmod 3$), vagy $p$-felé ágazik el, esetleg elhal.
:::

---

## 5. feladat

Legyen $[n] = \{1, \dots, n\}$, és jelölje $S_n$ az $[n]$ halmaz permutációinak csoportját a kompozíció műveletével.

a) Definiáljuk egy $\pi \in S_n$ permutáció inverziószámát ($I(\pi)$), előjelét ($\operatorname{sgn}(\pi) = (-1)^{I(\pi)}$), valamint az $(a_1 \dots a_k)$ ciklust! Fogalmazzuk meg a diszjunkt ciklusfelbontásról szóló tételt és a kompozíció előjelére vonatkozó $\operatorname{sgn}(\pi\tau) = \operatorname{sgn}(\pi)\operatorname{sgn}(\tau)$ tulajdonságot!

b) *(7. feladatsor 8. feladat alapján.)* Adjuk meg a
$$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 3 & 1 & 4 & 2 & 8 & 5 & 7 & 6 \end{pmatrix}$$
permutáció inverziószámát, előjelét és diszjunkt ciklusfelbontását!

c) *(7. feladatsor 10. feladat.)* Írjuk fel diszjunkt ciklusok szorzataként a
$$(135)(24)(531)(14)$$
permutációt a $(\pi \circ \tau)(m) = \pi(\tau(m))$ (jobbról balra történő) kompozícióval!

**Megoldás.**

### a) Alapfogalmak és tételek permutációkról
- **Permutációcsoport ($S_n$):** Egy $\pi \colon [n] \to [n]$ bijekció az $[n] = \{1, \dots, n\}$ halmaz egy permutációja (összesen $n!$ ilyen sorrend létezik). Az összes $\pi$ a $\circ$ kompozícióval (ahol $(\pi \circ \tau)(m) = \pi(\tau(m))$, azaz előbb $\tau$, aztán $\pi$ hat) alkotja az $S_n$ szimmetrikus (permutációs) csoportot.
- **Inverzió, inverziószám és előjel:** Az $1 \le i < j \le n$ indexpár **inverziót** alkot $\pi$-ben, ha $\pi(i) > \pi(j)$. Az inverziók számát $I(\pi)$ jelöli (ezt kapjuk, ha sorban végigmegyünk a képeken és minden elemnél megszámoljuk, hány nála kisebb áll utána). A permutáció **előjele**:
  $$\operatorname{sgn}(\pi) = (-1)^{I(\pi)}.$$
  Ha $I(\pi)$ páros ($\operatorname{sgn}(\pi) = +1$), $\pi$ **páros** permutáció; ha $I(\pi)$ páratlan ($\operatorname{sgn}(\pi) = -1$), $\pi$ **páratlan** permutáció. Fontos tulajdonság, hogy az előjel multiplikatív (homomorfizmus):
  $$\operatorname{sgn}(\pi \tau) = \operatorname{sgn}(\pi)\operatorname{sgn}(\tau).$$
- **Ciklus:** A $(a_1\, a_2\, \dots\, a_k)$ $k$-ciklus ($a_1, \dots, a_k \in [n]$ páronként különbözők) az a permutáció, amelyre:
  $$\pi(a_1) = a_2, \quad \pi(a_2) = a_3, \quad \dots, \quad \pi(a_{k-1}) = a_k, \quad \pi(a_k) = a_1,$$
  és minden más elemet fixen hagy.
- **Tétel (Diszjunkt ciklusfelbontás):** *Minden $\pi \in S_n$ permutáció egyértelműen (a ciklusok sorrendjétől és a cikluson belüli ciklikus eltolástól eltekintve) felírható páronként diszjunkt ciklusok kompozíciójaként (szorzataként).*

### b) A $\pi$ permutáció vizsgálata
Adott:
$$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 3 & 1 & 4 & 2 & 8 & 5 & 7 & 6 \end{pmatrix}.$$

1. **Inverziószám ($I(\pi)$):** Az alsó sorban sorban végighaladva számoljuk meg a tőlük jobbra álló kisebb elemeket:
   - $3$-tól jobbra kisebb: $1, 2$ ($2$ db)
   - $1$-től jobbra kisebb: nincs ($0$ db)
   - $4$-től jobbra kisebb: $2$ ($1$ db)
   - $2$-től jobbra kisebb: nincs ($0$ db)
   - $8$-tól jobbra kisebb: $5, 7, 6$ ($3$ db)
   - $5$-től jobbra kisebb: nincs ($0$ db)
   - $7$-től jobbra kisebb: $6$ ($1$ db)
   - $6$-tól jobbra kisebb: nincs ($0$ db)
   Összesen $I(\pi) = 2 + 0 + 1 + 0 + 3 + 0 + 1 + 0 = \mathbf{7}$.
2. **Előjel:** $\operatorname{sgn}(\pi) = (-1)^7 = \mathbf{-1}$ (páratlan permutáció).
3. **Diszjunkt ciklusfelbontás:** Kövessük az egyes elemek útját:
   - $1 \to 3 \to 4 \to 2 \to 1$ $\implies (1\,3\,4\,2)$
   - $5 \to 8 \to 6 \to 5$ $\implies (5\,8\,6)$
   - $7 \to 7$ $\implies (7)$ (fixpont, elhagyható)
   Tehát:
   $$\pi = (1\,3\,4\,2)(5\,8\,6)(7) = \mathbf{(1\,3\,4\,2)(5\,8\,6)}.$$
   *(Ellenőrzés ciklusok előjeléből: egy $4$-ciklus előjele $(-1)^3 = -1$, egy $3$-ciklusé $(-1)^2 = +1$, szorzatuk $-1$, összhangban $I(\pi) = 7$-tel. ✓)*

### c) A $(135)(24)(531)(14)$ szorzat felbontása
A $(\pi \circ \tau)(m) = \pi(\tau(m))$ konvenció szerint **hátulról előre** (jobbról balra) haladva követjük az elemeket:
- $1 \xrightarrow{(14)} 4 \xrightarrow{(531)} 4 \xrightarrow{(24)} 2 \xrightarrow{(135)} 2 \implies 1 \mapsto 2$
- $2 \xrightarrow{(14)} 2 \xrightarrow{(531)} 2 \xrightarrow{(24)} 4 \xrightarrow{(135)} 4 \implies 2 \mapsto 4$
- $4 \xrightarrow{(14)} 1 \xrightarrow{(531)} 5 \xrightarrow{(24)} 5 \xrightarrow{(135)} 1 \implies 4 \mapsto 1$
- $3 \xrightarrow{(14)} 3 \xrightarrow{(531)} 1 \xrightarrow{(24)} 1 \xrightarrow{(135)} 3 \implies 3 \mapsto 3$ (fixpont)
- $5 \xrightarrow{(14)} 5 \xrightarrow{(531)} 3 \xrightarrow{(24)} 3 \xrightarrow{(135)} 5 \implies 5 \mapsto 5$ (fixpont)

A kapott diszjunkt ciklusfelbontás (a $(3)(5)$ $1$-ciklusokat nem kötelező kiírni):
$$(135)(24)(531)(14) = (1\,2\,4)(3)(5) = \mathbf{(1\,2\,4)},$$
előjele pedig $(-1)^{3-1} = +1$ (páros permutáció).
*(Megjegyzés: ha valaki balról jobbra értékelné ki a szorzatot, akkor a $1 \to 4 \to 2 \to 1$, $3 \to 3$, $5 \to 5$ nyílképek miatt a fordított $(1\,4\,2)$ ciklust kapná — a $7.$ feladatsor megoldásai között mindkét olvasat szerepel.)*

::: elmelet
**Elméleti háttér — inverz ciklusok kiütése.** A $(135)(24)(531)(14)$ szorzatban vegyük észre, hogy $(531) = (135)^{-1}$, és a $(24)$ ciklus diszjunkt $(135)$-től, ezért felcserélhető vele! Így közvetlen algebrai egyszerűsítéssel is azonnal adódik:
$$(135)(24)(531)(14) = (24)\underbrace{(135)(135)^{-1}}_{\mathrm{id}}(14) = (24)(14) = (1\,2\,4).$$
:::

---

## 6. feladat

Legyen $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ egy négyzetes mátrix.

a) Írjuk fel $\det A$ definícióját az $S_n$ permutációi segítségével („bástyaelhelyezések”), és magyarázzuk meg röviden a felépítését!

b) Mutassuk meg a definíció alapján, hogy ha az $A$ mátrixban felcserélünk két sort (vagy két oszlopot), akkor a determináns értéke $(-1)$-szeresére változik!

**Megoldás.**

### a) A determináns definíciója permutációkkal
Az
$$A = \begin{bmatrix} a_{11} & a_{12} & \dots & a_{1n} \\ a_{21} & a_{22} & \dots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{n1} & a_{n2} & \dots & a_{nn} \end{bmatrix} \in \mathbb{R}^{n \times n}$$
mátrix determinánsa:
$$\det A = \sum_{\pi \in S_n} \operatorname{sgn}(\pi)\, a_{1\pi(1)} a_{2\pi(2)} \cdots a_{n\pi(n)}.$$
Minden $\pi \in S_n$ bijekcióhoz tartozó szorzattag az $n \times n$-es táblázat minden sorából ($1, 2, \dots, n$) és — mivel $\pi$ bijekció — minden oszlopából ($\pi(1), \pi(2), \dots, \pi(n)$) pontosan egy-egy elemet választ ki. Emiatt ezeket szemléletesen $n$ egymást nem ütő bástya elhelyezéseinek („bástyaelhelyezéseknek”) is nevezhetjük az $n \times n$-es sakktáblán; minden ilyen elhelyezés szorzatát a hozzá tartozó $\pi$ permutáció $\operatorname{sgn}(\pi) \in \{+1, -1\}$ előjelével súlyozva adjuk össze.

### b) Két sor (vagy oszlop) cseréjének hatása
Tegyük fel, hogy az $A$ mátrix $i$-edik és $j$-edik sorát ($i \neq j$) felcseréljük, így kapjuk az $A'$ mátrixot. Ekkor $A'$ elemei $a'_{k\ell} = a_{\tau(k),\ell}$, ahol $\tau = (i\,j) \in S_n$ a két indexet felcserélő transzpozíció ($\operatorname{sgn}(\tau) = -1$).

Nézzük meg egy adott $\pi \in S_n$ tagját $\det A'$-ben:
$$\operatorname{sgn}(\pi)\, a'_{1\pi(1)} \cdots a'_{i\pi(i)} \cdots a'_{j\pi(j)} \cdots a'_{n\pi(n)} = \operatorname{sgn}(\pi)\, a_{1\pi(1)} \cdots a_{i\pi(j)} \cdots a_{j\pi(i)} \cdots a_{n\pi(n)}.$$
Vezessük be a $\tilde{\pi} = \pi \circ \tau$ permutációt (amely az $i$ és $j$ helyeken felcseréli a $\pi$ értékeit: $\tilde{\pi}(i) = \pi(j)$, $\tilde{\pi}(j) = \pi(i)$, máshol $\tilde{\pi}(k) = \pi(k)$). Ekkor:
1. A szorzattag pontosan $a_{1\tilde{\pi}(1)} \cdots a_{n\tilde{\pi}(n)}$.
2. Az előjelre a $\operatorname{sgn}$ multiplikativitása és $\operatorname{sgn}(\tau) = -1$ miatt:
   $$\operatorname{sgn}(\pi) = \operatorname{sgn}(\tilde{\pi} \circ \tau^{-1}) = \operatorname{sgn}(\tilde{\pi}) \cdot \operatorname{sgn}(\tau) = -\operatorname{sgn}(\tilde{\pi}).$$
3. Mivel $\pi \mapsto \tilde{\pi} = \pi \circ \tau$ bijekció $S_n$-en önmagára, $\tilde{\pi}$ is végigfut az egész $S_n$ csoporton:
   $$\det A' = \sum_{\pi \in S_n} \big(-\operatorname{sgn}(\tilde{\pi})\big) a_{1\tilde{\pi}(1)} \cdots a_{n\tilde{\pi}(n)} = -\sum_{\tilde{\pi} \in S_n} \operatorname{sgn}(\tilde{\pi}) a_{1\tilde{\pi}(1)} \cdots a_{n\tilde{\pi}(n)} = -\det A.$$
Tehát két sor felcserélése mindig $(-1)$-szeresére változtatja a determinánst. *(Ugyanez az argumentum $\tilde{\pi} = \tau \circ \pi$-vel azonnal működik két oszlop felcserélésére is, sőt mivel $\operatorname{sgn}(\pi^{-1}) = \operatorname{sgn}(\pi)$, a sorok és oszlopok szerepe szimmetrikus: $\det(A^T) = \det A$.)* $\blacksquare$

::: elmelet
**Elméleti háttér — miért következik ebből, hogy két egyforma sor esetén $\det A = 0$?** Ha $A$-nak két sora megegyezik, és ezt a két egyforma sort felcseréljük, a mátrix változatlan marad ($A' = A$), míg a fenti tétel szerint $\det A' = -\det A$. Így $\det A = -\det A \implies 2\det A = 0 \implies \det A = 0$ (minden $0$-tól különböző karakterisztikájú, például $\mathbb{R}$ vagy $\mathbb{C}$ test felett).
:::

---

## 7. feladat

Legyen $g(n) = \sum_{d \mid n} f(d) = (f * \mathbf{1})(n)$ az $f$ számelméleti függvény összegzési függvénye, ahol $\mathbf{1}(n) = 1$ a konstans $1$ függvény, és $*$ a Dirichlet-konvolúciót jelöli.

a) Bizonyítsuk be a **Möbius-féle megfordítási formulát**:
$$g(n) = \sum_{d \mid n} f(d) \quad (\forall n \ge 1) \qquad \Longleftrightarrow \qquad f(n) = \sum_{d \mid n} \mu(d)\, g\left(\frac{n}{d}\right) \quad (\forall n \ge 1)$$
a Dirichlet-konvolúció és az $\varepsilon(n) = \left\lfloor \frac{1}{n} \right\rfloor = \sum_{d \mid n} \mu(d)$ egységelem segítségével!

b) Alkalmazzuk a Möbius-inverziót az osztók számára ($d(n) = \sum_{d \mid n} 1$), az osztók összegére ($\sigma(n) = \sum_{d \mid n} d$) és általánosabban az osztók $\alpha$-adik hatványösszegére ($\sigma_\alpha(n) = \sum_{d \mid n} d^\alpha$), azaz igazoljuk, hogy minden $n \ge 1$-re:
$$\sum_{t \mid n} \mu(t)\, d\left(\frac{n}{t}\right) = 1, \qquad \sum_{d \mid n} \mu(d)\, \sigma\left(\frac{n}{d}\right) = n, \qquad \sum_{d \mid n} \mu(d)\, \sigma_\alpha\left(\frac{n}{d}\right) = n^\alpha.$$

c) Bizonyítsuk be, hogy $\sum_{d \mid n} \varphi(d) = n$ a multiplikativitás és a prímhatványokon vett teleszkopikus összeg segítségével, majd írjuk fel ebből a Möbius-inverzióval a $\varphi(n)$ összegképletét!

**Megoldás.**

### a) A Möbius-féle megfordítási formula bizonyítása
A Dirichlet-konvolúció jelölésével $(u * v)(n) = \sum_{d \mid n} u(d) v\left(\frac{n}{d}\right)$. Ezzel:
- $g(n) = \sum_{d \mid n} f(d)\cdot 1 = (f * \mathbf{1})(n)$, vagyis $g = f * \mathbf{1}$.
- $\sum_{d \mid n} \mu(d) g\left(\frac{n}{d}\right) = (\mu * g)(n)$.

Először ellenőrizzük, hogy az $\varepsilon(n) = \left\lfloor \frac{1}{n} \right\rfloor = \begin{cases} 1, & \text{ha } n = 1, \\ 0, & \text{ha } n > 1 \end{cases}$ függvény valóban egységelem a konvolúcióra nézve:
$$(f * \varepsilon)(n) = \sum_{d \mid n} f(d)\, \varepsilon\left(\frac{n}{d}\right) = \sum_{d \mid n} f(d)\, \left\lfloor \frac{d}{n} \right\rfloor = f(n),$$
mert $d \mid n$ esetén $\frac{d}{n} \le 1$, így $\left\lfloor \frac{d}{n} \right\rfloor = 1$ csak $d = n$-re, minden más $d < n$ osztóra pedig $0$.

Továbbá tudjuk, hogy $\sum_{d \mid n} \mu(d) = \varepsilon(n)$, azaz a Dirichlet-konvolúció nyelvén:
$$\mathbf{1} * \mu = \mu * \mathbf{1} = \varepsilon.$$

Most már a bizonyítás (felhasználva a Dirichlet-konvolúció kommutativitását és asszociativitását):
- **($\implies$):** Ha $g = f * \mathbf{1}$, akkor konvolváljunk mindkét oldalt $\mu$-vel:
  $$\mu * g = g * \mu = (f * \mathbf{1}) * \mu = f * (\mathbf{1} * \mu) = f * \varepsilon = f.$$
- **($\impliedby$):** Ha $f = \mu * g$, akkor konvolváljunk $\mathbf{1}$-gyel:
  $$f * \mathbf{1} = (\mu * g) * \mathbf{1} = g * (\mu * \mathbf{1}) = g * \varepsilon = g.$$

Tehát $g = f * \mathbf{1} \iff f = \mu * g$. $\blacksquare$

### b) Alkalmazás a $d$, $\sigma$ és $\sigma_\alpha$ függvényekre
Fontos alapelv: **mindig az összegzési függvény $g$-ben szereplő belső függvény az $f$!**

1. **Az osztók száma ($d(n)$):**
   $$d(n) = \sum_{d \mid n} 1 \implies f(n) = 1 \quad (\forall n \ge 1).$$
   A Möbius-inverzió azonnal megadja:
   $$\sum_{t \mid n} \mu(t)\, d\left(\frac{n}{t}\right) = f(n) = \mathbf{1}.$$

2. **Az osztók összege ($\sigma(n)$):**
   $$\sigma(n) = \sum_{d \mid n} d \implies f(n) = n \quad (\forall n \ge 1).$$
   A Möbius-inverzióval:
   $$\sum_{d \mid n} \mu(d)\, \sigma\left(\frac{n}{d}\right) = f(n) = \mathbf{n}.$$

3. **Az osztók $\alpha$-adik hatványösszege ($\sigma_\alpha(n)$):**
   $$\sigma_\alpha(n) = \sum_{d \mid n} d^\alpha \implies f(n) = n^\alpha \quad (\forall n \ge 1).$$
   A Möbius-inverzióval:
   $$\sum_{d \mid n} \mu(d)\, \sigma_\alpha\left(\frac{n}{d}\right) = f(n) = \mathbf{n^\alpha}.$$

### c) A $\sum_{d \mid n} \varphi(d) = n$ bizonyítása és $\varphi(n)$ visszanyerése
Legyen $g(n) = \sum_{d \mid n} \varphi(d) = (\varphi * \mathbf{1})(n)$.

1. **Multiplikativitás:** Mivel $\varphi$ multiplikatív (és a konstans $\mathbf{1}$ függvény is multiplikatív), két multiplikatív függvény Dirichlet-konvolúciójaként $g(n) = \sum_{d \mid n} \varphi(d)$ is **multiplikatív**.
   Ezért ha $n = p_1^{a_1} \cdots p_k^{a_k}$ a kanonikus felbontás, akkor:
   $$g\left(p_1^{a_1} \cdots p_k^{a_k}\right) = g\left(p_1^{a_1}\right) \cdots g\left(p_k^{a_k}\right).$$
   Egy multiplikatív függvényt elég prímhatványhelyeken kiszámolni!

2. **Érték prímhatványokon ($n = p^\alpha$):**
   A $p^\alpha$ osztói pontosan az $1, p, p^2, \dots, p^\alpha$ számok, és tudjuk, hogy $\varphi(p^k) = p^k - p^{k-1}$ minden $k \ge 1$-re. Így teleszkopikus összeget kapunk:
   $$\begin{aligned}
   g(p^\alpha) &= \sum_{d \mid p^\alpha} \varphi(d) = \varphi(1) + \varphi(p) + \varphi(p^2) + \dots + \varphi(p^\alpha) \\
   &= 1 + (p - 1) + (p^2 - p) + \dots + (p^\alpha - p^{\alpha-1}) = p^\alpha.
   \end{aligned}$$
   Mivel $g(n)$ és az $I(n) = n$ identitásfüggvény is multiplikatív, és minden $p^\alpha$ prímhatványon megegyeznek, minden $n \ge 1$-re:
   $$\sum_{d \mid n} \varphi(d) = n.$$

3. **Visszaállítás Möbius-inverzióval:**
   Mivel $\varphi$ összegzési függvénye $g(n) = n$, az a) rész szerinti Möbius-inverzió közvetlenül megadja:
   $$\varphi(n) = \sum_{d \mid n} \mu(d)\cdot \frac{n}{d} = n \sum_{d \mid n} \frac{\mu(d)}{d}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — miért érdemes a multiplikativitást használni?** A $g(p^\alpha) = p^\alpha$ teleszkopikus összeg néhány soros, teljesen elemi számolás. Ha emellé odatesszük a „multiplikatív függvények Dirichlet-konvolúciója is multiplikatív” tételt, akkor az egész $\sum_{d \mid n} \varphi(d) = n$ azonosság szinte munka nélkül, általános $n$-re adódik.
:::

---

## 8. feladat

Foglaljuk össze a prímszámok eloszlásával kapcsolatos főbb fogalmakat, tételeket és sejtéseket:

a) Mit állít a **prímszámtétel** a $\pi(x) = \sum_{p \le x} 1$, az $\frac{x}{\log x}$, az $\int_2^x \frac{dt}{\log t}$ és a $\psi(x) = \sum_{n \le x} \Lambda(n)$ függvényekről?

b) Hogyan definiáljuk a **Riemann-féle zéta-függvényt** ($\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s}$, $s > 1$) és komplex kiterjesztését? Mik a $\zeta(z) = 0$ egyenlet triviális gyökei, mit mond ki a **Riemann-sejtés** a nem triviális gyökökről, és milyen kapcsolatban áll a sejtés a prímszámtétel $R(x)$ hibatagjával, illetve a $\sum_{n \le x} \mu(n)$ összeggel?

c) Mit állít **Dirichlet tétele** az $a + d, a + 2d, a + 3d, \dots$ ($(a, d) = 1$) számtani sorozat prímjeiről, és mit mond ki **Linnik tétele** (valamint az általánosított Riemann-sejtés) a sorozat legkisebb $\Pi(a, d)$ prímjéről?

**Megoldás.**

### a) A prímszámtétel és ekvivalens alakjai
Jelölje $\pi(x) = \sum_{\substack{p \le x \\ p \text{ prím}}} 1$ az $x$-nél nem nagyobb prímszámok számát, és $\psi(x) = \sum_{n \le x} \Lambda(n)$ a Csebisev-féle pszífunkciót (ahol $\Lambda$ a von Mangoldt-függvény).
- **Prímszámtétel (Hadamard, de la Vallée Poussin, 1896):**
  $$\pi(x) \sim \frac{x}{\log x}, \qquad \text{azaz} \qquad \lim_{x \to \infty} \frac{\pi(x)}{x / \log x} = 1.$$
  Még pontosabb közelítést ad az integrállogaritmus:
  $$\pi(x) = \int_2^x \frac{dt}{\log t} + R(x), \qquad \text{ahol} \qquad \int_2^x \frac{dt}{\log t} \sim \frac{x}{\log x},$$
  és $R(x)$ a prímszámtétel **hibatagja**.
- **Ekvivalens megfogalmazások $\psi$-vel és $\mu$-vel:** A prímszámtétel pontosan ekvivalens azzal, hogy $\psi(x) \sim x$ (Csebisev eredménye már azt is adja, hogy $|\psi(x)| \le cx$ alkalmas $c > 0$-ra és elég nagy $x$-re, a prímszámtétel pedig pontosan $\lim_{x\to\infty}\frac{\psi(x)}{x} = 1$-et állít), továbbá ekvivalens azzal is, hogy $\sum_{n \le x} \mu(n) = o(x)$, vagyis:
  $$\forall\, c > 0 \text{ esetén } \left|\sum_{n \le x} \mu(n)\right| \le cx, \qquad \text{ha } x \text{ elég nagy.}$$

### b) A Riemann-féle zéta-függvény és a Riemann-sejtés
- **Definíció és kiterjesztés:** Valós $s > 1$ (általánosabban komplex $\operatorname{Re} z > 1$) esetén a Riemann-féle zéta-függvényt a
  $$\zeta(s) = \sum_{n=1}^\infty \frac{1}{n^s}$$
  konvergens sorral definiáljuk. Ez analitikusan kiterjeszthető a teljes $\mathbb{C}$ komplex számsíkra (a $z = 1$ egyszerű pólust leszámítva), úgy, hogy $\zeta\big|_{\mathbb{R}_{>1}}$ (ill. $\operatorname{Re} z > 1$) megegyezik az eredeti sorösszeggel.
- **A $\zeta(z) = 0$ egyenlet gyökei:**
  - **Triviális gyökök:** A negatív páros egészek, vagyis $z = -2, -4, -6, \dots$.
  - **Nem triviális gyökök:** Minden más gyök a $0 < \operatorname{Re} z < 1$ ún. **kritikus sávban** helyezkedik el.
- **A Riemann-sejtés:** Azt állítja, hogy $\zeta(z)$ minden nem triviális gyöke pontosan a kritikus sáv közepén futó $\operatorname{Re} z = \frac{1}{2}$ **kritikus egyenesen** fekszik („mindegyik középen”).
- **Kapcsolat a hibataggal és a Möbius-összeggel:**
  - A Riemann-sejtés a prímszámtétel $R(x)$ hibatagjáról mond éles becslést: Helge von Koch tétele szerint pontosan akkor teljesül, ha létezik olyan $c > 0$ konstans, hogy
    $$|R(x)| = \left|\pi(x) - \int_2^x \frac{dt}{\log t}\right| \le c\sqrt{x}\log x \qquad (x \ge 2),$$
    azaz a hibatag lényegében $\sqrt{x}$ nagyságrendű (szemléletesen $R(x) \lesssim \sqrt{x}$, pontosabban $O(\sqrt{x}\log x)$).
  - A Möbius-függvény összegével (a Mertens-függvénnyel) való ekvivalencia: a Riemann-sejtés pontosan akkor teljesül, ha **minden $\varepsilon > 0$-ra** igaz, hogy $\left|\sum_{n \le x} \mu(n)\right| \le c_\varepsilon\, x^{\frac{1}{2} + \varepsilon}$ elég nagy $x$-ekre! *(Figyelem: az $x^1$-es $\left|\sum_{n \le x}\mu(n)\right| \le cx$ minden $c > 0$-ra feltétel a gyengébb prímszámtétellel ekvivalens — a konzultációs vázlatban ez a kettő egymás mellett szerepelt —, míg a Riemann-sejtéshez az $x^{\frac{1}{2} + \varepsilon}$-os korlát szükséges.)*

### c) Prímek számtani sorozatokban: Dirichlet és Linnik tétele
Tekintsük az $a + d,\; a + 2d,\; a + 3d,\; \dots$ számtani sorozatot (az $a \pmod d$ maradékosztály elemeit), ahol $(a, d) = 1$:
- **Dirichlet tétele (1837):** Ha $(a, d) = 1$, akkor az $a + kd$ ($k \in \mathbb{N}$) számtani sorozat **végtelen sok** prímszámot tartalmaz.
- **Linnik tétele (1944):** Jelölje $\Pi(a, d)$ a legkisebb olyan prímszámot, amelyre $p \equiv a \pmod d$ (és $(a, d) = 1$). Ekkor létezik olyan abszolút $c > 0$ konstans, hogy minden elég nagy $d$-re (és minden $(a, d) = 1$-re):
  $$\Pi(a, d) < d^c.$$
  *(Mai legjobb ismert feltétel nélküli érték: $c \le 5$, Xylouris, 2011.)*
- **Az általánosított Riemann-sejtéssel (GRH):** Ha feltesszük az általánosított Riemann-sejtést (a Dirichlet $L$-függvényekre), akkor a $\Pi(a, d) < d^c$ becslés **minden $c > 2$** értékre teljesül elég nagy $d$-re (a konzultáción említett $c \ge 2$ határ pontosabban $\Pi(a, d) = O(d^2 \log^2 d)$, illetve Heath-Brown és Bach eredményei szerint $\Pi(a, d) \le \varphi(d)^2 \log^2 d$ formában igaz).

::: elmelet
**Elméleti háttér — miért a $0 < \operatorname{Re} z < 1$ sáv és a $\operatorname{Re} z = \frac{1}{2}$ egyenes a kritikus?** A zéta-függvény $\zeta(z) = \prod_p (1 - p^{-z})^{-1}$ Euler-szorzatából adódik, hogy $\operatorname{Re} z > 1$-re nincs gyöke ($\zeta(z) \neq 0$). A Riemann-féle függvényegyenlet szimmetriája a $\operatorname{Re} z = \frac{1}{2}$ egyenesre tükrözi a gyököket (a $\operatorname{Re} z < 0$ tartománybeli pólusok és szinusz/gamma-tényezők adják a $-2, -4, -6, \dots$ triviális gyököket), ezért minden nem triviális gyök a $[0, 1]$ sávba esik. Hadamard és de la Vallée Poussin a $\operatorname{Re} z = 1$ egyenesen való gyökmentességgel bizonyította a prímszámtételt; a $\operatorname{Re} z = \frac{1}{2}$-ig való gyökmentesség pedig pontosan a $\sqrt{x}$-es hibatagot adná.
:::
