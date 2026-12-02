# Algebra és számelmélet – 3. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Szumma- ($\Sigma$) és produktum- ($\Pi$) jelölés:**
  $$\sum_{i=m}^{n} a_i = a_m + a_{m+1} + \dots + a_n, \qquad \prod_{i=m}^{n} a_i = a_m \cdot a_{m+1} \cdots a_n$$
  (üres összeg $= 0$, üres szorzat $= 1$). Véges összegekre érvényes a linearitás, az indexeltolás és a kettős összegek felcserélhetősége.
- **Nevezetes összegek és a binomiális tétel:**
  $$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}, \qquad \sum_{j=0}^{n} q^j = \frac{q^{n+1} - 1}{q - 1} \;\; (q \neq 1), \qquad (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k.$$
- **Polinom fokszáma ($\deg f$):** Nem nulla $f(x) = a_n x^n + \dots + a_0$ ($a_n \neq 0$) polinomra $\deg f = n$ (a nullapolinom foka $-\infty$). Test (pl. $\mathbb{R}, \mathbb{C}, \mathbb{Q}$) felett $\deg(f + g) \le \max\{\deg f, \deg g\}$ és $\deg(fg) = \deg f + \deg g$.
- **Maradéktétel, Bézout-tétel és Horner-elrendezés:** Bármely $f \in K[x]$ polinomra és $c \in K$ számra $f(x) = (x - c)q(x) + f(c)$. Így $c$ pontosan akkor gyöke $f$-nek ($f(c) = 0$), ha $(x - c) \mid f(x)$. A **Horner-elrendezés** egyszerre adja meg a $q(x)$ hányados együtthatóit és a $f(c)$ maradékot, iteráltan alkalmazva pedig a gyök multiplicitását és a $(x - c)$ szerinti Taylor-kifejtést.
- **Gyök multiplicitása:** A $c$ szám pontosan **$k$-szoros gyöke** $f$-nek ($k \ge 1$), ha $(x - c)^k \mid f(x)$, de $(x - c)^{k+1} \nmid f(x)$, vagyis $f(x) = (x - c)^k f_1(x)$, ahol $f_1(c) \neq 0$.
- **Racionális gyökteszt:** Ha $\frac{p}{q} \in \mathbb{Q}$ ($\operatorname{lnko}(p, q) = 1$) gyöke az $a_n x^n + \dots + a_0 \in \mathbb{Z}[x]$ polinomnak, akkor $p \mid a_0$ és $q \mid a_n$.

---

## 1. feladat

Számítsuk ki a következő összegeket és szorzatokat:

$\displaystyle\sum_{i=3}^{10} (-1)^i$, $\displaystyle\sum_{i=0}^{n} (-1)^i$, $\displaystyle\sum_{j=1}^{5} 2j+1$, $\displaystyle\sum_{j=1}^{n} 2j+1$, $\displaystyle\sum_{\substack{1 < p \le 7 \\ p \text{ prím}}} p^2$, $\displaystyle\sum_{2 < j < k < 6} jk$, $\displaystyle\sum_{i=1}^{n} i$,

$\displaystyle\prod_{i=1}^{n} 2^i$, $\displaystyle\sum_{i=1}^{93}\sum_{j=1}^{21} ij - \sum_{j=1}^{21}\sum_{i=1}^{93} ij$, $\displaystyle\sum_{j=0}^{n} q^j$, $\displaystyle\prod_{j=0}^{n} q^{r^j}$, $\displaystyle(a-b)\sum_{i=0}^{n-1} a^i b^{n-i-1}$,

$\displaystyle\sum_{i=0}^{252} \binom{252}{i}$, $\displaystyle\sum_{i=0}^{87} 2^i \binom{87}{i}$, $\displaystyle\sum_{i=0}^{471} (-1)^i \binom{471}{i}$, $\displaystyle\sum_{i=0}^{100} \binom{100}{2i}$, $\displaystyle\left(\sum_{i=1}^{n} a_i\right) \cdot \left(\sum_{j=1}^{k} b_j\right)$.

**Megoldás.**

*(Megjegyzés: a feladatlapban szereplő $\sum 2j + 1$ jelölést a szokásos módon $\sum (2j + 1)$-ként értelmezzük.)*

1. **$\displaystyle\sum_{i=3}^{10} (-1)^i$:**
   Írjuk ki a tagokat $i = 3$-tól $10$-ig (ez $10 - 3 + 1 = 8$ tag, amelyek két-két szomszédos párban kiejtik egymást):
   $$\sum_{i=3}^{10} (-1)^i = (-1 + 1) + (-1 + 1) + (-1 + 1) + (-1 + 1) = \mathbf{0}.$$

2. **$\displaystyle\sum_{i=0}^{n} (-1)^i$ ($n \in \mathbb{N}$):**
   A tagok felváltva $+1$ és $-1$: $1 - 1 + 1 - 1 + \dots + (-1)^n$.
   - Ha $n$ **páros**, az $i = 0$ és az összes többi páratlan–páros pár ($i = 1, 2$; $3, 4$; stb.) közül az első $+1$ megmarad (összesen páratlan sok, $n + 1$ tag van), az összeg **$1$**.
   - Ha $n$ **páratlan**, páros sok ($n + 1$) tag van, amelyek mind párokban kiejtik egymást, az összeg **$0$**.
   Egyetlen zárt formulával:
   $$\sum_{i=0}^{n} (-1)^i = \frac{1 + (-1)^n}{2} = \begin{cases} 1, & \text{ha } n \text{ páros}, \\ 0, & \text{ha } n \text{ páratlan}. \end{cases}$$

3. **$\displaystyle\sum_{j=1}^{5} (2j + 1)$:**
   Az első öt $3$-tól kezdődő páratlan szám összege:
   $$\sum_{j=1}^{5} (2j + 1) = 3 + 5 + 7 + 9 + 11 = \mathbf{35}.$$

4. **$\displaystyle\sum_{j=1}^{n} (2j + 1)$:**
   Bontsuk szét az összeget a linearitás segítségével, majd használjuk a $\sum_{j=1}^n j = \frac{n(n+1)}{2}$ képletet:
   $$\sum_{j=1}^{n} (2j + 1) = 2\sum_{j=1}^{n} j + \sum_{j=1}^{n} 1 = 2 \cdot \frac{n(n + 1)}{2} + n = n(n + 1) + n = \mathbf{n^2 + 2n}.$$
   *(Ellenőrzés $n = 5$-re: $5^2 + 2 \cdot 5 = 35$, egyezik!)*

5. **$\displaystyle\sum_{\substack{1 < p \le 7 \\ p \text{ prím}}} p^2$:**
   Az $1 < p \le 7$ intervallumban fekvő prímszámok a $2, 3, 5, 7$:
   $$2^2 + 3^2 + 5^2 + 7^2 = 4 + 9 + 25 + 49 = \mathbf{87}.$$

6. **$\displaystyle\sum_{2 < j < k < 6} jk$:**
   A $2 < j < k < 6$ feltételnek eleget tevő $j, k$ egészek csak a $\{3, 4, 5\}$ halmazból kerülhetnek ki, mégpedig $j < k$ sorrendben. Három ilyen $(j, k)$ pár létezik: $(3, 4)$, $(3, 5)$ és $(4, 5)$. Így:
   $$\sum_{2 < j < k < 6} jk = 3 \cdot 4 + 3 \cdot 5 + 4 \cdot 5 = 12 + 15 + 20 = \mathbf{47}.$$

7. **$\displaystyle\sum_{i=1}^{n} i$:**
   Az első $n$ pozitív egész összege (Gauss-féle trükkel kétszer felírva előre és visszafelé, $n$ darab $(n+1)$-et kapunk):
   $$\sum_{i=1}^{n} i = \mathbf{\frac{n(n + 1)}{2}}.$$

8. **$\displaystyle\prod_{i=1}^{n} 2^i$:**
   Azonos alapú hatványok szorzatakor a kitevők összeadódnak:
   $$\prod_{i=1}^{n} 2^i = 2^1 \cdot 2^2 \cdots 2^n = 2^{1 + 2 + \dots + n} = \mathbf{2^{\frac{n(n+1)}{2}}}.$$

9. **$\displaystyle\sum_{i=1}^{93}\sum_{j=1}^{21} ij - \sum_{j=1}^{21}\sum_{i=1}^{93} ij$:**
   Véges kettős összegben az összegzés sorrendje felcserélhető, ezért a két kettős összeg értéke pontosan ugyanaz, különbségük pedig **$\mathbf{0}$**.

10. **$\displaystyle\sum_{j=0}^{n} q^j$ (mértani sorozat részletösszege):**
    - Ha $q = 1$: mind a $n + 1$ darab tag $1$, így az összeg **$\mathbf{n + 1}$**.
    - Ha $q \neq 1$: jelölje $S = 1 + q + \dots + q^n$. Ekkor $qS - S = q^{n+1} - 1$, ahonnan:
      $$\sum_{j=0}^{n} q^j = \mathbf{\frac{q^{n+1} - 1}{q - 1}}.$$

11. **$\displaystyle\prod_{j=0}^{n} q^{r^j}$:**
    A hatványok szorzásakor a kitevők összeadódnak, a kitevőben pedig egy mértani sorozat részletösszege jelenik meg:
    $$\prod_{j=0}^{n} q^{r^j} = q^{\sum_{j=0}^{n} r^j} = \begin{cases} \mathbf{q^{\frac{r^{n+1} - 1}{r - 1}}}, & \text{ha } r \neq 1, \\[4pt] \mathbf{q^{n+1}}, & \text{ha } r = 1. \end{cases}$$

12. **$\displaystyle(a - b)\sum_{i=0}^{n-1} a^i b^{n-i-1}$:**
    Szorozzuk be tagonként $a$-val, illetve $-b$-vel (teleszkopikus összeg):
    $$\begin{aligned}
    (a - b)\sum_{i=0}^{n-1} a^i b^{n-i-1} &= \sum_{i=0}^{n-1} a^{i+1} b^{n-i-1} - \sum_{i=0}^{n-1} a^i b^{n-i} \\
    &= \big(a b^{n-1} + a^2 b^{n-2} + \dots + a^{n-1} b + a^n\big) - \big(b^n + a b^{n-1} + \dots + a^{n-1} b\big) \\
    &= \mathbf{a^n - b^n}.
    \end{aligned}$$

13. **$\displaystyle\sum_{i=0}^{252} \binom{252}{i}$:**
    Alkalmazzuk a binomiális tételt $(a + b)^n = \sum_{i=0}^n \binom{n}{i} a^{n-i} b^i$ az $a = 1$, $b = 1$, $n = 252$ választással:
    $$\sum_{i=0}^{252} \binom{252}{i} = \sum_{i=0}^{252} \binom{252}{i} 1^{252-i} 1^i = (1 + 1)^{252} = \mathbf{2^{252}}.$$

14. **$\displaystyle\sum_{i=0}^{87} 2^i \binom{87}{i}$:**
    A binomiális tételt $a = 1$, $b = 2$, $n = 87$-re alkalmazva:
    $$\sum_{i=0}^{87} \binom{87}{i} 1^{87-i} 2^i = (1 + 2)^{87} = \mathbf{3^{87}}.$$

15. **$\displaystyle\sum_{i=0}^{471} (-1)^i \binom{471}{i}$:**
    A binomiális tételt $a = 1$, $b = -1$, $n = 471$-re alkalmazva:
    $$\sum_{i=0}^{471} \binom{471}{i} 1^{471-i} (-1)^i = (1 - 1)^{471} = 0^{471} = \mathbf{0}.$$

16. **$\displaystyle\sum_{i=0}^{100} \binom{100}{2i}$:**
    Mivel $i > 50$ esetén $2i > 100$, így $\binom{100}{2i} = 0$, a szumma valójában a $100$-adik Pascal-sor **páros indexű** binomiális együtthatóinak összege: $\sum_{i=0}^{50} \binom{100}{2i}$.
    Írjuk fel a $(1 + 1)^{100}$ és az $(1 - 1)^{100}$ kifejtéseket:
    $$\begin{aligned}
    2^{100} = (1 + 1)^{100} &= \binom{100}{0} + \binom{100}{1} + \binom{100}{2} + \binom{100}{3} + \dots + \binom{100}{100}, \\
    0 = (1 - 1)^{100} &= \binom{100}{0} - \binom{100}{1} + \binom{100}{2} - \binom{100}{3} + \dots + \binom{100}{100}.
    \end{aligned}$$
    Adjuk össze a két egyenletet! A páratlan indexű tagok kiejtik egymást, a páros indexűek pedig megduplázódnak:
    $$2^{100} + 0 = 2 \sum_{i=0}^{50} \binom{100}{2i} \implies \sum_{i=0}^{100} \binom{100}{2i} = \frac{2^{100}}{2} = \mathbf{2^{99}}.$$

17. **$\displaystyle\left(\sum_{i=1}^{n} a_i\right) \cdot \left(\sum_{j=1}^{k} b_j\right)$:**
    A szorzás disztributivitása miatt minden $a_i$-t minden $b_j$-vel összeszorzunk:
    $$\left(\sum_{i=1}^{n} a_i\right)\left(\sum_{j=1}^{k} b_j\right) = \mathbf{\sum_{i=1}^{n} \sum_{j=1}^{k} a_i b_j}.$$

::: elmelet
**Elméleti háttér — miért egyenlő a páros és páratlan részhalmazok száma ($2^{n-1}$)?**

A 16. feladatban kapott $\sum_{k \text{ páros}} \binom{n}{k} = 2^{n-1}$ eredmény mögött egy gyönyörű **kombinatorikus bijekció** áll (minden $n \ge 1$-re):
- Egy $n$ elemű $H = \{1, 2, \dots, n\}$ halmaznak $2^n$ részhalmaza van.
- Rögzítsük az $1$-es elemet, és párosítsuk össze a $H$ részhalmazait az $A \mapsto A \triangle \{1\}$ művelettel (vagyis ha $1 \in A$, elvesszük belőle az $1$-et; ha $1 \notin A$, betesszük az $1$-et).
- Ez a leképezés bijekció a páros elemszámú és a páratlan elemszámú részhalmazok között (hiszen a paritás minden párban megfordul)! Tehát az összes $2^n$ részhalmaz pontosan fele ($\frac{2^n}{2} = 2^{n-1}$) páros elemszámú, fele pedig páratlan elemszámú.
:::

---

## 2. feladat

Alakítsuk szorzattá az $a^3 + b^3$ kifejezést. Általánosan, mi lesz $a^n + b^n$ szorzat alakja, ha $n$ páratlan?

**Megoldás.**

### 1. Az $a^3 + b^3$ szorzattá alakítása

Írjuk át az összeget különbségként: $a^3 + b^3 = a^3 - (-b)^3$, és alkalmazzuk a $x^3 - y^3 = (x - y)(x^2 + xy + y^2)$ azonosságot $x = a$, $y = -b$ helyettesítéssel:
$$a^3 + b^3 = \big(a - (-b)\big)\big(a^2 + a(-b) + (-b)^2\big) = \mathbf{(a + b)(a^2 - ab + b^2)}.$$
*Ellenőrzés kibontással:* $(a + b)(a^2 - ab + b^2) = a^3 - a^2 b + a b^2 + a^2 b - a b^2 + b^3 = a^3 + b^3$.

### 2. Általános szorzatalak páratlan $n \ge 1$ esetén

Ha $n$ **páratlan** pozitív egész ($n = 2k + 1$), akkor $(-b)^n = (-1)^n b^n = -b^n$, tehát:
$$a^n + b^n = a^n - (-b)^n.$$
Alkalmazzuk az $x^n - y^n = (x - y)\sum_{j=0}^{n-1} x^{n-1-j} y^j$ azonosságot az $x = a$ és $y = -b$ választással:
$$\begin{aligned}
a^n + b^n &= \big(a - (-b)\big) \sum_{j=0}^{n-1} a^{n-1-j} (-b)^j \\
&= (a + b) \sum_{j=0}^{n-1} (-1)^j a^{n-1-j} b^j \\
&= \mathbf{(a + b)\left(a^{n-1} - a^{n-2}b + a^{n-3}b^2 - \dots - ab^{n-2} + b^{n-1}\right)}.
\end{aligned}$$
*(Mivel $n$ páratlan, $n - 1$ páros, így az utolsó tag előjele $(-1)^{n-1} = +1$, tehát $+b^{n-1}$-gyel zárul a váltakozó előjelű összeg.)*

::: elmelet
**Elméleti háttér — miért csak páratlan $n$-re emelhető ki az $(a + b)$ tényező?**

Tekintsük az $f(a) = a^n + b^n$ kifejezést az $a$ változó polinomjaként (rögzített $b \neq 0$ mellett). A Bézout-tétel szerint $(a + b) = \big(a - (-b)\big)$ pontosan akkor osztja az $a^n + b^n$ polinomot, ha $a = -b$ gyöke $f$-nek:
$$f(-b) = (-b)^n + b^n = \big((-1)^n + 1\big) b^n = 0 \iff (-1)^n = -1 \iff n \text{ páratlan!}$$
- Ha **$n$ páratlan**, akkor $f(-b) = 0$, így $a + b \mid a^n + b^n$.
- Ha **$n$ páros**, akkor $f(-b) = 2b^n \neq 0$, így az $(a + b)$ tényező **nem** emelhető ki (pl. $a^2 + b^2$ nem bontható fel valós együtthatós elsőfokú tényezőkre)!
*(Megjegyzés: ha $n$ összetett páratlan szám, pl. $n = 9$, vagy ha $n$ kettővel osztható, de nem kettőhatvány, pl. $n = 6 = 2 \cdot 3$, akkor $a^6 + b^6 = (a^2)^3 + (b^2)^3 = (a^2 + b^2)(a^4 - a^2 b^2 + b^4)$ szintén bontható magasabb fokú tényezőkkel!)*
:::

---

## 3. feladat

Gyöktelenítsük az alábbi törtek nevezőjét:
$$\frac{\sqrt{5} - \sqrt{2}}{\sqrt{5} + \sqrt{2}}, \quad \frac{2}{\sqrt[3]{3} + 1}, \quad \frac{4}{\sqrt[3]{9} - \sqrt[3]{3} + 1}, \quad \frac{3}{\sqrt[3]{25} + \sqrt[3]{10} + \sqrt[3]{4}}, \quad \frac{1}{\sqrt{2} + \sqrt{3} + \sqrt{5}}.$$

**Megoldás.**

A nevező gyöktelenítéséhez minden tört számlálóját és nevezőjét megszorozzuk egy olyan (nem nulla) kifejezéssel, amely nevezetes szorzat-azonosság révén eltünteti a gyököket a nevezőből.

1. **$\dfrac{\sqrt{5} - \sqrt{2}}{\sqrt{5} + \sqrt{2}}$:**
   Bővítsünk a nevező konjugáltjával, $(\sqrt{5} - \sqrt{2})$-vel, az $(a + b)(a - b) = a^2 - b^2$ azonosságot használva:
   $$\frac{\sqrt{5} - \sqrt{2}}{\sqrt{5} + \sqrt{2}} = \frac{(\sqrt{5} - \sqrt{2})(\sqrt{5} - \sqrt{2})}{(\sqrt{5} + \sqrt{2})(\sqrt{5} - \sqrt{2})} = \frac{5 - 2\sqrt{10} + 2}{5 - 2} = \mathbf{\frac{7 - 2\sqrt{10}}{3}}.$$

2. **$\dfrac{2}{\sqrt[3]{3} + 1}$:**
   Legyen $a = \sqrt[3]{3}$ és $b = 1$. Az $a^3 + b^3 = (a + b)(a^2 - ab + b^2)$ azonosság szerint a $(\sqrt[3]{3} + 1)$ kifejezést a $(\sqrt[3]{3})^2 - \sqrt[3]{3}\cdot 1 + 1^2 = \sqrt[3]{9} - \sqrt[3]{3} + 1$ tényezővel érdemes megszorozni:
   $$\frac{2}{\sqrt[3]{3} + 1} = \frac{2(\sqrt[3]{9} - \sqrt[3]{3} + 1)}{(\sqrt[3]{3} + 1)(\sqrt[3]{9} - \sqrt[3]{3} + 1)} = \frac{2(\sqrt[3]{9} - \sqrt[3]{3} + 1)}{(\sqrt[3]{3})^3 + 1^3} = \frac{2(\sqrt[3]{9} - \sqrt[3]{3} + 1)}{3 + 1} = \mathbf{\frac{\sqrt[3]{9} - \sqrt[3]{3} + 1}{2}}.$$

3. **$\dfrac{4}{\sqrt[3]{9} - \sqrt[3]{3} + 1}$:**
   Itt pont a fordított eset áll fenn: a nevező $a^2 - ab + b^2$ alakú ($a = \sqrt[3]{3}, b = 1$), ezért az $(a + b) = (\sqrt[3]{3} + 1)$ tényezővel bővítünk:
   $$\frac{4}{\sqrt[3]{9} - \sqrt[3]{3} + 1} = \frac{4(\sqrt[3]{3} + 1)}{(\sqrt[3]{3} + 1)(\sqrt[3]{9} - \sqrt[3]{3} + 1)} = \frac{4(\sqrt[3]{3} + 1)}{3 + 1} = \mathbf{\sqrt[3]{3} + 1}.$$

4. **$\dfrac{3}{\sqrt[3]{25} + \sqrt[3]{10} + \sqrt[3]{4}}$:**
   Vegyük észre, hogy $\sqrt[3]{25} = (\sqrt[3]{5})^2$, $\sqrt[3]{10} = \sqrt[3]{5}\cdot\sqrt[3]{2}$ és $\sqrt[3]{4} = (\sqrt[3]{2})^2$! Tehát a nevező $a^2 + ab + b^2$ alakú az $a = \sqrt[3]{5}$, $b = \sqrt[3]{2}$ választással. Bővítsünk $(a - b) = (\sqrt[3]{5} - \sqrt[3]{2})$-vel:
   $$\frac{3}{\sqrt[3]{25} + \sqrt[3]{10} + \sqrt[3]{4}} = \frac{3(\sqrt[3]{5} - \sqrt[3]{2})}{(\sqrt[3]{5} - \sqrt[3]{2})(\sqrt[3]{25} + \sqrt[3]{10} + \sqrt[3]{4})} = \frac{3(\sqrt[3]{5} - \sqrt[3]{2})}{(\sqrt[3]{5})^3 - (\sqrt[3]{2})^3} = \frac{3(\sqrt[3]{5} - \sqrt[3]{2})}{5 - 2} = \mathbf{\sqrt[3]{5} - \sqrt[3]{2}}.$$

5. **$\dfrac{1}{\sqrt{2} + \sqrt{3} + \sqrt{5}}$:**
   Három négyzetgyök esetén két lépésben gyöktelenítünk!
   - *1. lépés:* Csoportosítsuk úgy, hogy $(\sqrt{2} + \sqrt{3}) + \sqrt{5}$, és bővítsünk $(\sqrt{2} + \sqrt{3}) - \sqrt{5}$-tel:
     $$\frac{1}{(\sqrt{2} + \sqrt{3}) + \sqrt{5}} = \frac{\sqrt{2} + \sqrt{3} - \sqrt{5}}{(\sqrt{2} + \sqrt{3})^2 - (\sqrt{5})^2} = \frac{\sqrt{2} + \sqrt{3} - \sqrt{5}}{(2 + 2\sqrt{6} + 3) - 5} = \frac{\sqrt{2} + \sqrt{3} - \sqrt{5}}{2\sqrt{6}}.$$
   - *2. lépés:* Bővítsünk $\sqrt{6}$-tal (mivel $\sqrt{6}\cdot\sqrt{6} = 6$):
     $$\frac{(\sqrt{2} + \sqrt{3} - \sqrt{5})\sqrt{6}}{2 \cdot 6} = \frac{\sqrt{12} + \sqrt{18} - \sqrt{30}}{12} = \mathbf{\frac{2\sqrt{3} + 3\sqrt{2} - \sqrt{30}}{12}}.$$

::: elmelet
**Elméleti háttér — az algebrai testbővítések ($\mathbb{Q}(\alpha)$) inverzelemei.**

A nevező gyöktelenítése mélyebbről nézve pontosan az **inverz kiszámítása egy algebrai számtestben**!
- A $\mathbb{Q}(\sqrt{d}) = \{a + b\sqrt{d}\}$ testben az $a + b\sqrt{d}$ elem inverzét a minimálpolinom gyöktársával (a Galois-konjugáltjával), $a - b\sqrt{d}$-vel való szorzással kapjuk, mert szorzatuk a $a^2 - db^2 \in \mathbb{Q}$ racionális **norma**.
- Hasonlóan, a $\mathbb{Q}(\sqrt[3]{3}) = \{a + b\sqrt[3]{3} + c\sqrt[3]{9}\}$ háromdimenziós testben minden nem nulla elemnek létezik racionális nevezőjű inverze! A $u^3 - v^3 = (u - v)(u^2 + uv + v^2)$ azonosság pontosan az $a + b\sqrt[3]{d}$ (vagy $a^2 \pm ab + b^2$) elemek konjugáltját adja meg.
:::

---

## 4. feladat

Oldjuk meg az $x^3 + 3x^2 + 3x + 1 = 0$, $x^3 - 3x^2 + 3x - 1 = 0$, $x^3 + 3x^2 + 3x + 2 = 0$ egyenleteket.

**Megoldás.**

Mindhárom egyenletben ismerjük fel az $(x \pm 1)^3 = x^3 \pm 3x^2 + 3x \pm 1$ teljes köb képletet!

1. **$x^3 + 3x^2 + 3x + 1 = 0$:**
   A bal oldal pontosan az $(x + 1)^3$ kifejtése:
   $$(x + 1)^3 = 0 \implies x + 1 = 0 \implies \mathbf{x = -1}$$
   (háromszoros gyök mind $\mathbb{R}$-ben, mind $\mathbb{C}$-ben).

2. **$x^3 - 3x^2 + 3x - 1 = 0$:**
   A bal oldal pontosan az $(x - 1)^3$ kifejtése:
   $$(x - 1)^3 = 0 \implies x - 1 = 0 \implies \mathbf{x = 1}$$
   (háromszoros gyök mind $\mathbb{R}$-ben, mind $\mathbb{C}$-ben).

3. **$x^3 + 3x^2 + 3x + 2 = 0$:**
   Válasszuk le az $1$-est a $+2$-ből, hogy teljes köb keletkezzen:
   $$(x^3 + 3x^2 + 3x + 1) + 1 = 0 \iff (x + 1)^3 + 1 = 0 \iff (x + 1)^3 = -1.$$
   - **A valós számok ($\mathbb{R}$) körében:** A valós köbgyökvonás egyértelmű, így $x + 1 = \sqrt[3]{-1} = -1 \implies \mathbf{x = -2}$.
   - **A komplex számok ($\mathbb{C}$) körében (teljes gyökkeresés):**
     Alakítsuk szorzattá az $(x + 1)^3 + 1^3$ köbösszeget az $a^3 + b^3 = (a + b)(a^2 - ab + b^2)$ azonossággal ($a = x + 1$, $b = 1$):
     $$\big((x + 1) + 1\big)\big((x + 1)^2 - (x + 1) + 1\big) = (x + 2)(x^2 + x + 1) = 0.$$
     Az első tényezőből $x_1 = -2$. A második tényezőből ($x^2 + x + 1 = 0$):
     $$D = 1^2 - 4 \cdot 1 \cdot 1 = -3 < 0,$$
     így valós megoldás ebből nincs, a komplex gyökök pedig:
     $$x_{2,3} = \frac{-1 \pm \sqrt{-3}}{2} = \mathbf{\frac{-1 \pm i\sqrt{3}}{2}}.$$
   *(Megjegyzés: ugyanez adódik a $-1 = \cos\pi + i\sin\pi$ komplex harmadik gyökeiből is: $x + 1 \in \{-1,\ \frac{1 + i\sqrt{3}}{2},\ \frac{1 - i\sqrt{3}}{2}\}$!)*

::: elmelet
**Elméleti háttér — az általános harmadfokú egyenlet első lépése (Tschirnhaus-eltolás).**

Egy tetszőleges $x^3 + ax^2 + bx + c = 0$ harmadfokú egyenletből a négyzetes tag mindig eltüntethető az $x = y - \frac{a}{3}$ eltolással (hiszen $\left(y - \frac{a}{3}\right)^3 + a\left(y - \frac{a}{3}\right)^2 = y^3 - ay^2 + \dots + ay^2 + \dots$, tehát az $y^2$ tag kiesik!).
Jelen feladatban $a = \pm 3$, így az eltolás $x = y \mp 1$: az $x^3 + 3x^2 + 3x + 2 = 0$ egyenletből $(y - 1)$ behelyettesítésével nemcsak a négyzetes, hanem az elsőfokú tag is eltűnik, így marad a tiszta $y^3 + 1 = 0$ egyenlet!
:::

---

## 5. feladat

Alakítsuk szorzattá az $x^2 - 7x + 10$ kifejezést. Adjuk meg az $u + v = 7$, $uv = 10$, majd az $u + v = 6$, $uv = 9$ egyenletrendszer **összes** valós megoldását.

**Megoldás.**

### 1. Az $x^2 - 7x + 10$ szorzattá alakítása

Olyan két számot keresünk, amelyek összege $7$, szorzata $10$; ezek a $2$ és az $5$:
$$x^2 - 7x + 10 = x^2 - 2x - 5x + 10 = x(x - 2) - 5(x - 2) = \mathbf{(x - 2)(x - 5)}.$$
*(Megoldóképlettel is: $x_{1,2} = \frac{7 \pm \sqrt{49 - 40}}{2} = \frac{7 \pm 3}{2}$, azaz $5$ és $2$.)*

### 2. Az $u + v = 7$, $uv = 10$ egyenletrendszer megoldása

- **1. módszer (Viète-formulákkal):**
  Tekintsük azt a másodfokú polinomot, amelynek gyökei $u$ és $v$:
  $$(t - u)(t - v) = t^2 - (u + v)t + uv = t^2 - 7t + 10.$$
  Az 1. rész szerint ez pontosan $(t - 2)(t - 5)$, amelynek gyökei a $2$ és az $5$. Mivel $u$ és $v$ szerepe felcserélhető, a lehetséges párok:
  $$\mathbf{(u, v) = (2, 5)} \qquad \text{vagy} \qquad \mathbf{(u, v) = (5, 2)}.$$

- **2. módszer (behelyettesítéssel):**
  $v = 7 - u$-t beírva $u(7 - u) = 10 \iff u^2 - 7u + 10 = 0 \implies u \in \{2, 5\}$, ahonnan $v \in \{5, 2\}$.

### 3. Az $u + v = 6$, $uv = 9$ egyenletrendszer megoldása

A Viète-formulák alapján $u$ és $v$ a
$$t^2 - 6t + 9 = 0$$
egyenlet gyökei. Mivel $t^2 - 6t + 9 = (t - 3)^2$, a polinomnak egyetlen (kétszeres) gyöke van, a $t = 3$.
Így az egyenletrendszernek **egyetlen megoldása** van:
$$\mathbf{(u, v) = (3, 3)}.$$

::: elmelet
**Elméleti háttér és bizonyítás — Viète-formulák és szimmetrikus egyenletrendszerek.**

**Tétel (Viète-formulák másodfokra):** *Két $u, v$ szám pontosan akkor elégíti ki az $u + v = s$, $uv = p$ egyenletrendszert, ha $(t - u)(t - v) = t^2 - st + p$, azaz $u$ és $v$ a $t^2 - st + p = 0$ másodfokú egyenlet két (nem feltétlenül különböző) gyöke.*

*Megjegyzés a megoldhatósági feltételről:* Mivel a $t^2 - st + p = 0$ egyenletnek pontosan akkor van valós megoldása, ha diszkriminánsa $D = s^2 - 4p \ge 0$, ez azonnali bizonyítást ad a **számtani–mértani közép közötti egyenlőtlenségre** ($u, v \ge 0$ esetén):
$$\left(\frac{u + v}{2}\right)^2 \ge uv \iff \frac{u + v}{2} \ge \sqrt{uv},$$
és az egyenlőség ($s^2 = 4p$) pontosan $u = v$-nél áll fenn (mint a 3. részben: $6^2 = 4 \cdot 9 \implies u = v = 3$)!
:::

---

## 6. feladat

Végezzük el az alábbi műveleteket a polinomok körében, és állapítsuk meg az eredmény fokát: $(2x^4 - x^2 + 5) - (2x^4 + 3x^3 - x)$, $(x^3 - 2x + 1)(2x^2 + x)$.

**Megoldás.**

1. **Kivonás: $(2x^4 - x^2 + 5) - (2x^4 + 3x^3 - x)$**
   Bontsuk fel a zárójeleket, majd vonjuk össze az azonos fokú tagokat csökkenő hatványrendben:
   $$\begin{aligned}
   (2x^4 - x^2 + 5) - (2x^4 + 3x^3 - x) &= 2x^4 - x^2 + 5 - 2x^4 - 3x^3 + x \\
   &= (2 - 2)x^4 - 3x^3 - x^2 + x + 5 \\
   &= \mathbf{-3x^3 - x^2 + x + 5}.
   \end{aligned}$$
   A negyedfokú főtagok kiejtették egymást, a legnagyobb megmaradó nem nulla együtthatójú tag a $-3x^3$, így az eredmény **foka: $\mathbf{3}$**.

2. **Szorzás: $(x^3 - 2x + 1)(2x^2 + x)$**
   Alkalmazzuk a disztributivitást tagonként, majd rendezzük a tagokat:
   $$\begin{aligned}
   (x^3 - 2x + 1)(2x^2 + x) &= x^3(2x^2 + x) - 2x(2x^2 + x) + 1(2x^2 + x) \\
   &= (2x^5 + x^4) - (4x^3 + 2x^2) + (2x^2 + x) \\
   &= 2x^5 + x^4 - 4x^3 + (-2 + 2)x^2 + x \\
   &= \mathbf{2x^5 + x^4 - 4x^3 + x}.
   \end{aligned}$$
   A legmagasabb fokú tag a $2x^5$, így az eredmény **foka: $\mathbf{5}$** (ami megegyezik a tényezők fokának összegével: $3 + 2 = 5$).

::: elmelet
**Elméleti háttér — a fokszám viselkedése összeadásnál és szorzásnál.**

Legyen $K$ test (vagy általánosabban integritási tartomány, pl. $\mathbb{R}, \mathbb{Q}, \mathbb{C}, \mathbb{Z}$), és $f, g \in K[x]$:
1. **Összeadás / kivonás:** $\deg(f \pm g) \le \max\{\deg f, \deg g\}$.
   - Ha $\deg f \neq \deg g$, akkor mindig **egyenlőség** áll fenn: $\deg(f \pm g) = \max\{\deg f, \deg g\}$.
   - Ha $\deg f = \deg g = n$, akkor a főegyütthatók kiejthetik egymást ($a_n \pm b_n = 0$), így a fokszám lecsökkenhet (mint az 1. részben: $4$ és $4$ különbsége $3$-adfokú lett).
2. **Szorzás:** $\deg(fg) = \deg f + \deg g$ (megállapodva, hogy a nullapolinom foka $-\infty$, és $-\infty + d = -\infty$). Ez azért teljesül minden esetben, mert ha $a_n \neq 0$ és $b_m \neq 0$, akkor a szorzat $x^{n+m}$-es tagjának együtthatója $a_n b_m$, ami nullosztómentes gyűrűben biztosan nem nulla!
:::

---

## 7. feladat

Mi lesz a 15-ödfokú tag együtthatója az $(x^8 - 3x^5 + 2)(x^{10} + 2x^7 - x^2 + 5)$ polinomban?

**Megoldás.**

A két polinom szorzatának kiszámításához nem kell az összes $3 \cdot 4 = 12$ tagot összeszorozni: elég megkeresni azokat a tagpárokat (egy az első, egy a második zárójelből), amelyekben az $x$ kitevőinek összege **pontosan $15$**!

- Az első tényező tagjainak fokszámai: **$8$, $5$, $0$**.
- A második tényező tagjainak fokszámai: **$10$, $7$, $2$, $0$**.

Vizsgáljuk meg az első tényező minden tagját, hogy a második tényezőben van-e olyan tag, amellyel együtt $15$-öt ad ki:
1. $x^8$-hoz $x^{15 - 8} = x^7$ kell: a második tényezőben szerepel $+2x^7$, szorzatuk:
   $$x^8 \cdot (2x^7) = 2x^{15}.$$
2. $-3x^5$-höz $x^{15 - 5} = x^{10}$ kell: a második tényezőben szerepel $+x^{10}$, szorzatuk:
   $$(-3x^5) \cdot x^{10} = -3x^{15}.$$
3. $+2$-höz ($2x^0$) $x^{15}$ kellene, de a második tényező legfeljebb $10$-edfokú, tehát nincs $x^{15}$ tagja.

Adjuk össze az $x^{15}$-ös tagokat:
$$2x^{15} + (-3x^{15}) = -x^{15}.$$

**A $15$-ödfokú tag együtthatója: $-1$.**

::: elmelet
**Elméleti háttér — a polinomszorzás konvolúciós képlete.**

Ha $f(x) = \sum_{i=0}^n a_i x^i$ és $g(x) = \sum_{j=0}^m b_j x^j$, akkor szorzatuk, $(fg)(x) = \sum_{k=0}^{n+m} c_k x^k$ az $x^k$ hatvány mellett a
$$c_k = \sum_{\substack{i + j = k \\ 0 \le i \le n,\; 0 \le j \le m}} a_i b_j = \sum_{i=0}^k a_i b_{k-i}$$
együtthatót tartalmazza (az $a_i, b_j$ sorozatok ún. **Cauchy-szorzata** vagy diszkrét **konvolúciója**). Jelen feladatban $k = 15$-re: $c_{15} = a_8 b_7 + a_5 b_{10} = 1\cdot 2 + (-3)\cdot 1 = -1$.
:::

---

## 8. feladat

Egy nyolcadfokú és egy $m$-edfokú polinom összege harmadfokú. Mik $m$ lehetséges értékei?

**Megoldás.**

Jelölje a nyolcadfokú polinomot $f$ ($\deg f = 8$), a másikat pedig $g$ ($\deg g = m$). A feltétel szerint $\deg(f + g) = 3$.

Vizsgáljuk meg $m$ lehetséges értékeit a $8$-hoz viszonyítva:
- **Ha $m < 8$:** Ekkor $g$-ben nincs $x^8$-os tag (az együtthatója $0$), így $f + g$ nyolcadfokú tagjának együtthatója megegyezik $f$ főegyütthatójával, ami nem nulla. Tehát $\deg(f + g) = 8 \neq 3$, nem jó!
- **Ha $m > 8$:** Ekkor $f$-ben nincs $x^m$-es tag, így $f + g$ $m$-edfokú főtagja megmarad, és $\deg(f + g) = m > 8 \neq 3$, nem jó!
- **Ha $m = 8$:** Ekkor mindkét polinom nyolcadfokú, így a $8$-adfokú (sőt a $7, 6, 5, 4$-edfokú) tagok együtthatói az összeadásnál kiejthetik egymást ($a_k + b_k = 0$ minden $k = 4, 5, 6, 7, 8$-ra), miközben a $3$-adfokú tagok összege nem nulla ($a_3 + b_3 \neq 0$)!
  *Konkrét példa:* $f(x) = x^8 + x^3$, $g(x) = -x^8$. Mindkettő nyolcadfokú, és $f(x) + g(x) = x^3$ harmadfokú! ✓

**$m$ egyetlen lehetséges értéke: $m = 8$.**

::: elmelet
**Elméleti háttér — az ultrametrikus (nem-arkhimédészi) egyenlőtlenség fokszámokra.**

A fokszámra vonatkozó $\deg(f + g) \le \max\{\deg f, \deg g\}$ összefüggéshez tartozik a híres **egyenlőtlenségi elv**:
$$\text{Ha } \deg f \neq \deg g, \text{ akkor } \deg(f + g) = \max\{\deg f, \deg g\}!$$
*(Hiszen ha pl. $\deg f > \deg g$, akkor az $f$ főegyütthatójához $0$-t adunk hozzá, így nem tűnhet el.)*
Ennek közvetlen következménye (kontrapozíciója): valahányszor $\deg(f + g) < \max\{\deg f, \deg g\}$, a két összeadandó fokszáma **szükségszerűen egyenlő** ($\deg f = \deg g$)! (Ugyanez igaz az $p$-adikus értékelésre és bármely nem-arkhimédészi abszolút értékre is.)
:::

---

## 9. feladat

Két polinom szorzata tizedfokú, az összegük pedig negyedfokú. Mennyi lehet a két polinom fokszáma?

**Megoldás.**

Legyen a két polinom $f, g \in \mathbb{R}[x]$ (vagy $\mathbb{C}[x]$), fokszámaik pedig $\deg f = a$ és $\deg g = b$ ($a, b \in \mathbb{N}$, hiszen szorzatuk tizedfokú, egyikük sem a nullapolinom).

1. **A szorzat fokából:**
   Mivel $\deg(fg) = \deg f + \deg g$, a feltétel szerint:
   $$a + b = 10.$$
2. **Az összeg fokából:**
   A 8. feladat elméleti háttere szerint ha $a \neq b$ volna, akkor az összeg foka kötelezően a nagyobbik fokszámmal egyezne meg:
   $$\deg(f + g) = \max\{a, b\}.$$
   Azonban $a + b = 10$ miatt két különböző $a, b$ szám nagyobbika legalább $6$ ($\max\{a, b\} > \frac{a + b}{2} = 5 \implies \max\{a, b\} \ge 6$), ami nem lehet egyenlő $4$-gyel!
3. **Következtetés:**
   Szükségszerűen $a = b$, így $2a = 10 \implies a = b = 5$!
   *(Ellenőrzés konkrét példával: legyen $f(x) = x^5 + x^4$ és $g(x) = -x^5$. Mindkettő ötödfokú, szorzatuk $f(x)g(x) = -x^{10} - x^9$ tizedfokú, összegük $f(x) + g(x) = x^4$ negyedfokú! ✓)*

**Mindkét polinom pontosan $5$-ödfokú lehet.**

::: elmelet
**Elméleti háttér — miért zárja ki a fokszámtétel a többi lehetőséget?**

A $\deg(fg) = 10$ egyenlet egész megoldásai ($a, b \ge 0$) a $(0, 10), (1, 9), \dots, (5, 5), \dots, (10, 0)$ párok. A $\max\{a, b\}$ minimuma $5$, és egyetlen esetben csökkenhet az összeg foka $\max\{a, b\}$ alá: ha a főtagok kiejtik egymást, ami csak $a = b$-nél lehetséges!
*(Megjegyzés: ha a polinomok egy **nullosztós gyűrű** — pl. $\mathbb{Z}_6$ — felett lennének, akkor pl. $f(x) = 2x^{10} + x^4$ és $g(x) = 3x^{10}$ esetén $a = b = 10$, de $\deg(fg) = 14$ vagy $0$ stb. fordulhatna elő. Integritási tartomány felett viszont a megoldás egyértelműen $(5, 5)$.)*
:::

---

## 10. feladat

Emeljük ki az $x - 2$ gyöktényezőt az $x^3 - 4x^2 + x + 6$ polinomból, majd határozzuk meg az összes gyökét.

**Megoldás.**

Jelölje $f(x) = x^3 - 4x^2 + x + 6$. Alkalmazzuk a **Horner-elrendezést** a $c = 2$ helyen!
A felső sorba írjuk $f(x)$ együtthatóit csökkenő hatványrendben ($1, -4, 1, 6$), az alsó sorban balról jobbra számolunk a $b_k = a_k + 2 \cdot b_{k+1}$ szabállyal:
- Első elem (főegyüttható) lemásolva: $1$.
- Második elem: $-4 + 2 \cdot 1 = -2$.
- Harmadik elem: $1 + 2 \cdot (-2) = -3$.
- Utolsó elem (maradék): $6 + 2 \cdot (-3) = 0$.

|   | $1$ | $-4$ | $1$ | $6$ |
|:---:|:---:|:---:|:---:|:---:|
| $2$ | $1$ | $-2$ | $-3$ | $\mathbf{0}$ |

A maradék $f(2) = 0$, így $x = 2$ valóban gyöke $f$-nek, a hányados polinom együtthatói pedig $1, -2, -3$, vagyis:
$$x^3 - 4x^2 + x + 6 = \mathbf{(x - 2)(x^2 - 2x - 3)}.$$

Most határozzuk meg a $x^2 - 2x - 3$ másodfokú hányados gyökeit (szorzattá bontással vagy megoldóképlettel):
$$x^2 - 2x - 3 = (x - 3)(x + 1) = 0 \implies x_2 = 3, \quad x_3 = -1.$$
Tehát $f(x)$ teljes gyöktényezős alakja:
$$x^3 - 4x^2 + x + 6 = (x - 2)(x - 3)(x + 1).$$

**A polinom összes gyöke: $x_1 = 2$, $x_2 = 3$, $x_3 = -1$.**
*(Ellenőrzés: a gyökök összege $2 + 3 - 1 = 4 = -(-4)/1$, szorzata $2 \cdot 3 \cdot (-1) = -6 = -(6)/1$ — Viète-formulák szerint stimmel!)*

::: elmelet
**Elméleti háttér és bizonyítás — a maradéktétel (Bézout) és a Horner-séma működése.**

**Tétel (Maradéktétel):** *Tetszőleges $f \in K[x]$ polinomot $(x - c)$-vel maradékosan elosztva a maradék pontosan $f(c)$, azaz $f(x) = (x - c)q(x) + f(c)$. Speciálisan: $(x - c) \mid f(x) \iff f(c) = 0$.*

**Bizonyítás:** A polinomok maradékos osztása miatt $f(x) = (x - c)q(x) + r(x)$, ahol $\deg r < \deg(x - c) = 1$, tehát $r(x) = r_0$ konstans. Behelyettesítve $x = c$-t: $f(c) = (c - c)q(c) + r_0 = r_0$. $\blacksquare$

**Miért adja a Horner-séma $q(x)$-et és $f(c)$-t?**
Legyen $f(x) = a_n x^n + \dots + a_0$ és $q(x) = b_{n-1} x^{n-1} + \dots + b_0$. Ha az $f(x) = (x - c)q(x) + r_0$ egyenlőség jobb oldalát kibontjuk és együtthatónként összevetjük $f(x)$-szel:
$$a_n = b_{n-1}, \qquad a_k = b_{k-1} - c b_k \;\; (k = n-1, \dots, 1), \qquad a_0 = r_0 - c b_0.$$
Átrendezve pontosan a Horner-táblázat szabályát kapjuk: $b_{n-1} = a_n$, $b_{k-1} = a_k + c b_k$, és $r_0 = a_0 + c b_0$!
:::

---

## 11. feladat

A Horner-elrendezés segítségével döntsük el, hogy az $f(x) = x^6 - 3x^5 + 2x^3 - x + 5$ polinomnak gyöke-e a 2 szám, és írjuk is fel $f(x)$-et $(x - 2)g(x) + f(2)$ alakban.

**Megoldás.**

**Fontos figyelmeztetés:** Az $f(x) = 1\cdot x^6 - 3x^5 + 0\cdot x^4 + 2x^3 + 0\cdot x^2 - 1\cdot x + 5$ polinomban hiányzik a $x^4$-es és a $x^2$-es tag — ezek helyére a Horner-táblázatban **kötelező beírni a $0$ együtthatót**!

Készítsük el a Horner-táblázatot a $c = 2$ helyen ($b_{\text{új}} = a_{\text{aktuális}} + 2 \cdot b_{\text{előző}}$):
- $x^6$ együtthatója: $1$
- $x^5$: $-3 + 2 \cdot 1 = -1$
- $x^4$: $0 + 2 \cdot (-1) = -2$
- $x^3$: $2 + 2 \cdot (-2) = -2$
- $x^2$: $0 + 2 \cdot (-2) = -4$
- $x^1$: $-1 + 2 \cdot (-4) = -9$
- $x^0$ (maradék): $5 + 2 \cdot (-9) = -13$

|   | $1$ | $-3$ | $0$ | $2$ | $0$ | $-1$ | $5$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $2$ | $1$ | $-1$ | $-2$ | $-2$ | $-4$ | $-9$ | $\mathbf{-13}$ |

Mivel az utolsó cellában kapott érték **$f(2) = -13 \neq 0$**, a $2$ szám **nem gyöke** az $f(x)$ polinomnak.
A többi elem az $5$-ödfokú $g(x)$ hányadospolinom együtthatói, tehát:
$$f(x) = \mathbf{(x - 2)(x^5 - x^4 - 2x^3 - 2x^2 - 4x - 9) - 13}.$$

*Ellenőrzés behelyettesítéssel:*
$f(2) = 2^6 - 3\cdot 2^5 + 2\cdot 2^3 - 2 + 5 = 64 - 96 + 16 - 2 + 5 = -13$. ✓

::: elmelet
**Elméleti háttér — miért nélkülözhetetlenek a nullák a Horner-táblázatban?**

A Horner-séma a fokszámok csökkenő, **hiánytalan** pozíciós reprezentációján dolgozik ($a_6, a_5, a_4, a_3, a_2, a_1, a_0$). Minden lépés egy szorzást hajt végre $c$-vel: ha egy $0$ együtthatójú tag kimaradna, a magasabb fokú együtthatók egy $c$-hatvánnyal kevesebbszer szorzódnának meg, és az egész hányados elcsúszna. A $0$-k kiírásával a művelet pontosan ekvivalens a polinomosztás algoritmusával.
:::

---

## 12. feladat

Hányszoros gyöke az $x^4 + 2x^3 + 2x^2 + 2x + 1$ polinomnak a $-1$? (Iterált Horner.)

**Megoldás.**

Jelölje $f(x) = x^4 + 2x^3 + 2x^2 + 2x + 1$.
Alkalmazzuk a Horner-elrendezést egymás után többször (**iterált Horner**) a $c = -1$ helyen! Mindaddig folytatjuk a hányadosok újraosztását $(x + 1)$-gyel, amíg a maradék nem nulla nem lesz:

1. **1. kör ($f$-et osztjuk $(x+1)$-gyel):**
   - $1$, $\quad 2 + (-1)\cdot 1 = 1$, $\quad 2 + (-1)\cdot 1 = 1$, $\quad 2 + (-1)\cdot 1 = 1$, $\quad 1 + (-1)\cdot 1 = \mathbf{0}$.
   - Maradék $0$: $f(x) = (x + 1)(x^3 + x^2 + x + 1)$.
2. **2. kör (a hányadost, $x^3+x^2+x+1$-et osztjuk $(x+1)$-gyel):**
   - $1$, $\quad 1 + (-1)\cdot 1 = 0$, $\quad 1 + (-1)\cdot 0 = 1$, $\quad 1 + (-1)\cdot 1 = \mathbf{0}$.
   - Maradék $0$: $f(x) = (x + 1)^2(x^2 + 1)$.
3. **3. kör (a második hányadost, $x^2+1$-et osztjuk $(x+1)$-gyel):**
   - $1$, $\quad 0 + (-1)\cdot 1 = -1$, $\quad 1 + (-1)\cdot (-1) = \mathbf{2} \neq 0$.
   - A maradék $2 \neq 0$, tehát $(x + 1)$ már nem emelhető ki még egyszer!

|   | $1$ | $2$ | $2$ | $2$ | $1$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $-1$ | $1$ | $1$ | $1$ | $1$ | $\mathbf{0}$ |
| $-1$ | $1$ | $0$ | $1$ | $\mathbf{0}$ | |
| $-1$ | $1$ | $-1$ | $\mathbf{2}$ | | |

Mivel pontosan két $0$ maradékot kaptunk egymás után (a harmadik már $2 \neq 0$), ezért a **$-1$ pontosan kétszeres ($2$-es multiplicitású) gyöke** a polinomnak!
*(Tényezős alak: $x^4 + 2x^3 + 2x^2 + 2x + 1 = (x + 1)^2(x^2 + 1)$, a másik két gyök $\pm i$.)*

::: elmelet
**Elméleti háttér — a gyök multiplicitásának két ekvivalens jellemzése (Horner és deriváltak).**

Egy $f \in \mathbb{R}[x]$ polinomnak $c$ pontosan akkor $k$-szoros gyöke, ha:
1. **Osztási (iterált Horner) jellemzés:** $f(x) = (x - c)^k g(x)$ és $g(c) \neq 0$. Az iterált Horner első $k$ maradéka $0$, a $(k+1)$-edik pedig éppen $g(c) \neq 0$!
2. **Differenciálási (Taylor-) jellemzés:** $f(c) = f'(c) = \dots = f^{(k-1)}(c) = 0$, de $f^{(k)}(c) \neq 0$. Ellenőrizzük itt:
   - $f(-1) = 1 - 2 + 2 - 2 + 1 = 0$,
   - $f'(x) = 4x^3 + 6x^2 + 4x + 2 \implies f'(-1) = -4 + 6 - 4 + 2 = 0$,
   - $f''(x) = 12x^2 + 12x + 4 \implies f''(-1) = 12 - 12 + 4 = 4 \neq 0$ (és $\frac{f''(-1)}{2!} = \frac{4}{2} = 2$, ami éppen a harmadik Horner-sor maradéka!).
:::

---

## 13. feladat

Iterált Hornerrel írjuk fel az $f(x) = 3x^5 - 2x^4 + 4x^3 - 5x^2 + x - 4$ polinomot $(x - 2)$ polinomjaként, azaz keressük meg azt a $g(x)$ polinomot, melyre $f(x) = g(x - 2)$.

**Megoldás.**

Ha $f(x) = d_5(x - 2)^5 + d_4(x - 2)^4 + d_3(x - 2)^3 + d_2(x - 2)^2 + d_1(x - 2) + d_0$, akkor az $(x - 2)$-vel való sorozatos maradékos osztás (**iterált Horner** $c = 2$-ben) az egymás utáni maradékokban **alulról felfelé (pontosabban jobbról balra a lépcső végén)** pontosan a $d_0, d_1, d_2, d_3, d_4, d_5$ együtthatókat adja meg!

Végezzük el mind a $6$ lépést $c = 2$-vel (a sor elején mindig $3$ van, majd minden elem $= \text{felette lévő} + 2 \cdot \text{balra lévő}$):

|   | $3$ | $-2$ | $4$ | $-5$ | $1$ | $-4$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $2$ | $3$ | $4$ | $12$ | $19$ | $39$ | $\mathbf{74}$ ($= d_0$) |
| $2$ | $3$ | $10$ | $32$ | $83$ | $\mathbf{205}$ ($= d_1$) | |
| $2$ | $3$ | $16$ | $64$ | $\mathbf{211}$ ($= d_2$) | | |
| $2$ | $3$ | $22$ | $\mathbf{108}$ ($= d_3$) | | | |
| $2$ | $3$ | $\mathbf{28}$ ($= d_4$) | | | | |
| $2$ | $\mathbf{3}$ ($= d_5$) | | | | | |

Ellenőrizzük a sorok számolását lépésről lépésre:
1. $4 = -2 + 2\cdot 3$, $12 = 4 + 2\cdot 4$, $19 = -5 + 2\cdot 12$, $39 = 1 + 2\cdot 19$, $74 = -4 + 2\cdot 39$.
2. $10 = 4 + 2\cdot 3$, $32 = 12 + 2\cdot 10$, $83 = 19 + 2\cdot 32$, $205 = 39 + 2\cdot 83$.
3. $16 = 10 + 2\cdot 3$, $64 = 32 + 2\cdot 16$, $211 = 83 + 2\cdot 64$.
4. $22 = 16 + 2\cdot 3$, $108 = 64 + 2\cdot 22$.
5. $28 = 22 + 2\cdot 3$.
6. A főegyüttható marad $3$.

Az $(x - 2)$ szerinti felírás tehát:
$$f(x) = 3(x - 2)^5 + 28(x - 2)^4 + 108(x - 2)^3 + 211(x - 2)^2 + 205(x - 2) + 74,$$
vagyis a keresett $g(y)$ polinom (ha $y = x - 2$):
$$\mathbf{g(y) = 3y^5 + 28y^4 + 108y^3 + 211y^2 + 205y + 74}.$$

*Ellenőrzés:*
- $x = 2$-re ($y = 0$): $f(2) = 3(32) - 2(16) + 4(8) - 5(4) + 2 - 4 = 96 - 32 + 32 - 20 - 2 = 74 = g(0)$. ✓
- $x = 3$-ra ($y = 1$): $f(3) = 3(243) - 2(81) + 4(27) - 5(9) + 3 - 4 = 729 - 162 + 108 - 45 - 1 = 629$, és $g(1) = 3 + 28 + 108 + 211 + 205 + 74 = 629$. ✓

::: elmelet
**Elméleti háttér és bizonyítás — miért adja az iterált Horner a Taylor-polinomot?**

Legyen $f(x) = \sum_{k=0}^n d_k (x - c)^k$. Osszuk el $f(x)$-et maradékosan $(x - c)$-vel:
$$f(x) = (x - c)\Big(d_n(x - c)^{n-1} + \dots + d_2(x - c) + d_1\Big) + d_0.$$
Ebből látszik, hogy az első Horner-lépés maradéka $d_0$, a hányadosa pedig $q_1(x) = \sum_{k=1}^n d_k (x - c)^{k-1}$.
Ha most $q_1(x)$-et osztjuk el $(x - c)$-vel, a maradék $d_1$, a hányados $q_2(x) = \sum_{k=2}^n d_k (x - c)^{k-2}$, és így tovább!
Indukcióval tehát a $k$-adik osztási lépés maradéka ($k = 0, 1, \dots, n$) pontosan $d_k$ — és mivel $\mathbb{R}[x]$-ben az $f(x) = \sum_{k=0}^n \frac{f^{(k)}(c)}{k!}(x - c)^k$ Taylor-formula ugyanilyen alakú, ez minden $k$-ra megadja a $d_k = \frac{f^{(k)}(c)}{k!}$ Taylor-együtthatót (tetszőleges test felett, akár deriválás nélkül is)! $\blacksquare$
:::

---

## 14. feladat

Az $n$-edfokú $f(x)$ polinomba behelyettesítjük a $b$ számot. Hány szorzásra van szükség $f(b)$ kiszámításához, ha egyáltalán nem trükközünk; ha a $b$ hatványait előre kiszámoljuk; ha a Horner-elrendezést használjuk?

**Megoldás.**

Legyen az $n$-edfokú polinom általános alakja:
$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_2 x^2 + a_1 x + a_0.$$
Számoljuk össze az általános esetben (amikor minden $a_k$ nem nulla és tetszőleges) elvégzett szorzások számát!

1. **Ha egyáltalán nem trükközünk (minden tagot külön-külön számolunk ki):**
   - Az $a_0$ taghoz $0$ szorzás kell.
   - Az $a_1 b$ taghoz $1$ szorzás kell ($a_1 \cdot b$).
   - Az $a_2 b^2 = a_2 \cdot b \cdot b$ taghoz $2$ szorzás kell.
   - Általánosan az $a_k b^k = a_k \cdot \underbrace{b \cdot b \cdots b}_{k\text{ db}}$ taghoz $k - 1$ szorzás kell a $b^k$ kiszámításához, és $1$ szorzás az $a_k$-val való szorzáshoz, tehát összesen **$k$ szorzás** ($k = 1, 2, \dots, n$).
   - Összesen:
     $$1 + 2 + 3 + \dots + n = \mathbf{\frac{n(n + 1)}{2}}\text{ szorzás}.$$
   *(Ez a fokszámmal négyzetesen nő: $n = 100$-ra már $5050$ szorzás!)*

2. **Ha a $b$ hatványait előre kiszámoljuk (eltároljuk):**
   - Először kiszámítjuk sorban $b^2 = b \cdot b$, $b^3 = b^2 \cdot b$, $\dots$, $b^n = b^{n-1} \cdot b$: ehhez **$n - 1$ szorzás** szükséges ($n \ge 1$ esetén; $b^1 = b$ adott).
   - Ezután az $a_1 b, a_2 b^2, \dots, a_n b^n$ szorzatok elkészítése további **$n$ szorzás**.
   - Összesen:
     $$(n - 1) + n = \mathbf{2n - 1}\text{ szorzás} \qquad (n \ge 1).$$

3. **Ha a Horner-elrendezést használjuk:**
   A Horner-elrendezés az alábbi beágyazott zárójelezésnek felel meg:
   $$f(b) = \big(\dots((a_n b + a_{n-1})b + a_{n-2})b + \dots + a_1\big)b + a_0.$$
   A táblázatban balról jobbra haladva minden egyes lépésben (az $a_{n-1}$-től $a_0$-ig, összesen $n$ alkalommal) pontosan **1 szorzást** ($b$-vel) és **1 összeadást** végzünk!
   - Összesen: **$\mathbf{n}$ szorzás** (és $n$ összeadás).

::: elmelet
**Elméleti háttér — a Horner-séma optimális műveletigénye.**

Összefoglalva ($n = 1000$-re látványos a különbség):
- Naiv módszer: $\frac{n(n+1)}{2} = \Theta(n^2)$ ($500\,500$ szorzás);
- Előre számolt hatványok: $2n - 1$ ($1\,999$ szorzás, plusz $O(n)$ tárhely);
- Horner-módszer: **$n$ szorzás** ($1\,000$ szorzás, $O(1)$ plusz tárhely)!

**Tétel (Ostrovszkij–Pan-tétel, 1954/1966):** *Általános együtthatós $n$-edfokú polinom kiértékeléséhez minden olyan algoritmusnak, amely csak összeadást, kivonást, szorzást és osztást használ, legalább $n$ szorzásra (vagy osztásra) és $n$ összeadásra/kivonásra van szüksége!* Tehát a Horner-séma a szorzások számát tekintve **bizonyíthatóan optimális**!
:::

---

## 15. feladat

Bizonyítsuk be, hogy nem létezik olyan egész együtthatós $v(x)$ polinom, amelyre igaz, hogy $v(7) = 11$ és $v(11) = 13$.

**Megoldás.**

Tegyük fel indirekt módon, hogy létezik ilyen $v(x) = \sum_{k=0}^n c_k x^k \in \mathbb{Z}[x]$ egész együtthatós polinom ($c_k \in \mathbb{Z}$).

Használjuk az egész együtthatós polinomok alapvető oszthatósági tulajdonságát! Tetszőleges $a, b \in \mathbb{Z}$ ($a \neq b$) egész számokra:
$$v(a) - v(b) = \sum_{k=0}^n c_k a^k - \sum_{k=0}^n c_k b^k = \sum_{k=1}^n c_k (a^k - b^k).$$
A 2. feladatsor 5. feladata szerint minden $k \ge 1$ egészre $a - b \mid a^k - b^k$. Mivel a $c_k$ együtthatók is egészek, az összeg minden tagja osztható $(a - b)$-vel, tehát:
$$a - b \mid v(a) - v(b).$$

Alkalmazzuk ezt az összefüggést az $a = 11$ és $b = 7$ számokra:
$$11 - 7 \mid v(11) - v(7).$$
Helyettesítsük be a megadott értékeket ($v(11) = 13$ és $v(7) = 11$):
$$4 \mid 13 - 11 \iff 4 \mid 2,$$
ami nyilvánvalóan **hamis** ($2$ nem osztható $4$-gyel)!

Ez az ellentmondás igazolja, hogy **nem létezik ilyen egész együtthatós polinom**. $\blacksquare$

*(Megjegyzés: racionális együtthatós polinom viszont létezik, például az elsőfokú $v(x) = \frac{1}{2}x + \frac{15}{2}$ teljesíti a feltételt: $v(7) = 11$, $v(11) = 13$!)*

::: elmelet
**Elméleti háttér — az $a - b \mid v(a) - v(b)$ tétel és kongruencia-alakja.**

**Tétel:** *Bármely $v \in \mathbb{Z}[x]$ egész együtthatós polinomra, minden $a, b \in \mathbb{Z}$-re és minden $m \in \mathbb{N}^+$ modulusra:*
$$a - b \mid v(a) - v(b), \qquad \text{vagyis} \qquad a \equiv b \pmod m \implies v(a) \equiv v(b) \pmod m.$$
Ennek oka, hogy a modulo $m$ maradékképzés **gyűrűhomomorfizmus** ($\mathbb{Z} \to \mathbb{Z}_m$), vagyis kompatibilis az összeadással és a szorzással: ha egy polinomot behelyettesítünk $a$-val, majd $b$-vel, ahol $a \equiv b \pmod m$, az eredmények is ugyanabba a maradékosztályba esnek!
*(Szép alkalmazás: ha egy $\mathbb{Z}[x]$-beli polinomra $v(0)$ és $v(1)$ is páratlan, akkor $v$-nek biztosan nincs egész gyöke! Miért? Mert minden $n$ egész vagy $\equiv 0 \pmod 2$, vagy $\equiv 1 \pmod 2$, így $v(n)$ ugyanazt a maradékot adja mod $2$, mint $v(0)$ vagy $v(1)$ — mindkettő páratlan, tehát $v(n)$ soha nem lehet $0$!)*
:::

---

## 16. feladat

Bizonyítsuk be, hogy egyetlen nem konstans, egész együtthatós $v(x)$ polinom sem adhat minden $x$ egész számra prímszám értéket.

**Megoldás.**

Tegyük fel indirekt módon, hogy létezik olyan nem konstans $v(x) \in \mathbb{Z}[x]$ polinom ($\deg v \ge 1$), amely minden $x \in \mathbb{Z}$ egész számra prímszámot vesz fel értékül.

1. **Válasszunk egy tetszőleges egész helyet**, mondjuk $a = 0$-t (vagy bármely olyan $a \in \mathbb{Z}$-t, amelyre $|v(a)| > 1$ — mivel minden prím abszolút értéke $\ge 2$, bármely $a \in \mathbb{Z}$ jó!).
   Legyen $p = v(a)$ (amely a feltevés szerint prímszám, tehát $p \ge 2$).

2. **Vizsgáljuk a $v$ értékeit az $x = a + kp$ ($k \in \mathbb{Z}$) helyeken:**
   A 15. feladatban igazolt $x - a \mid v(x) - v(a)$ tulajdonság szerint minden $k \in \mathbb{Z}$ egész számra:
   $$(a + kp) - a \mid v(a + kp) - v(a) \implies kp \mid v(a + kp) - p \implies p \mid v(a + kp) - p.$$
   Mivel $p \mid p$, ebből következik, hogy $p$ osztja $v(a + kp)$-t:
   $$p \mid v(a + kp) \qquad (\text{minden } k \in \mathbb{Z}\text{-re}).$$

3. **Ellentmondás a gyökök számával:**
   Mivel a feltevésünk szerint $v(a + kp)$ minden $k \in \mathbb{Z}$-re **prímszám**, és egyetlen olyan pozitív prímszám van, amely osztható a $p$ prímmel — maga a $p$ (ha negatív prímet is megengedünk, akkor $\pm p$):
   $$v(a + kp) = p \qquad (\text{vagy } \pm p) \qquad \text{minden } k \in \mathbb{Z}\text{-re!}$$
   Tehát a $v(x) - p$ polinomnak (vagy két polinom, $v(x) - p$ és $v(x) + p$ valamelyikének) **végtelen sok gyöke** van!
   Ez azonban **lehetetlen**: mivel $v(x)$ nem konstans ($\deg v = d \ge 1$), a $v(x) \mp p$ polinom szintén $d \ge 1$ fokú, nem nulla polinom, így az alaptétel szerint **legfeljebb $d$ darab gyöke lehet**!

Ez az ellentmondás bizonyítja, hogy egyetlen nem konstans egész együtthatós polinom sem vehet fel minden egész helyen prímszám értéket. $\blacksquare$

*(Megjegyzés: ugyanez a bizonyítás akkor is működik, ha a feltételt csak minden $x \in \mathbb{N}$ természetes számra tesszük fel, hiszen ekkor is elég minden $k \in \mathbb{N}^+$-ra az $a + kp \ge 0$ helyeket venni, ha $a \ge 0$.)*

::: elmelet
**Elméleti háttér — Euler nevezetes „prímtermelő” polinomja ($x^2 + x + 41$).**

Bár minden egész helyen prímszámot adó nemkonstans polinom **nem létezik**, léteznek polinomok, amelyek meglepően sok egymást követő helyen adnak prímet! A leghíresebb **Euler polinomja** (1772):
$$v(x) = x^2 + x + 41.$$
Ez a polinom $x = 0, 1, 2, \dots, 39$ esetén (mind a **40** egymást követő természetes számra!) **kizárólag prímszámokat** ad ($41, 43, 47, 53, \dots, 1601$)!
Az $x = 40$ helyen viszont pontosan a fenti bizonyítás mechanizmusa üt be ($a = 0$, $p = v(0) = 41$, és $v(40) = 40^2 + 40 + 41 = 40\cdot 41 + 41 = 41^2$ összetett!), ahogy $x = 41$-re is $41^2 + 41 + 41 = 41 \cdot 43$!
*(Egyébként egy $v(x) = a_d x^d + \dots + a_0$ polinom már $x = a_0$ helyen is biztosan osztható $a_0$-val, ha $a_0 \ge 2$!)*
:::

---

## 17. feladat

(Schur tétele polinomokra) Bizonyítsuk be, hogy ha $v(x)$ egy egész együtthatós, nem konstans polinom, akkor a $v(1), v(2), v(3), \dots$ helyettesítési értékeknek összesen végtelen sok különböző prímosztója van.

**Megoldás.**

*(Megjegyzés: a $0$ minden prímnek többszöröse, tehát ha valamelyik $v(n) = 0$ lenne, már az az egyetlen érték is az összes prímet osztójaként hordozná; értelemszerűen a nem nulla $v(n)$-ek prímosztóiról van szó, és a bizonyításunkban elég nagy $x$-ekre $v(x) \neq 0$ garantált.)*

Írjuk fel a nem konstans $v \in \mathbb{Z}[x]$ polinomot:
$$v(x) = c_d x^d + c_{d-1} x^{d-1} + \dots + c_1 x + c_0 \qquad (d \ge 1,\; c_d \neq 0,\; c_i \in \mathbb{Z}).$$

Bontsuk két esetre a konstans tag ($c_0 = v(0)$) értéke szerint:

### 1. eset: $c_0 \neq 0$
Tegyük fel indirekt módon, hogy a $v(1), v(2), v(3), \dots$ sorozat elemeinek összesen csak **véges sok** különböző prímosztójuk van: jelölje ezeket $p_1, p_2, \dots, p_k$, szorzatukat pedig:
$$P = p_1 p_2 \cdots p_k$$
*(ha egyáltalán nem lenne prímosztó, pl. $P = 1$, de akkor $|v(n)| \le 1$ minden $n$-re, ami ellentmond a nemkonstansságnak).*

Tekintsük $v(x)$-et az $x = |c_0| \cdot P \cdot t$ helyeken, ahol $t \in \mathbb{N}^+$ pozitív egész!
Mivel minden $j \ge 1$ tagban szerepel az $x^j$ hatvány, amelyből kiemelhető $x = |c_0| P t$ (és $c_0 = \pm |c_0|$), emeljük ki $c_0$-t a teljes kifejezésből:
$$v(|c_0| P t) = c_0 + \sum_{j=1}^d c_j (|c_0| P t)^j = c_0 \cdot \big(1 + P t \cdot w(t)\big),$$
ahol $w(t) = \pm \sum_{j=1}^d c_j |c_0|^{j-1} P^{j-1} t^{j-1} \in \mathbb{Z}[t]$ egész együtthatós kifejezés (a $c_0 = \pm |c_0|$ előjel szerint).

Vizsgáljuk meg a $M(t) = 1 + P t \cdot w(t) \in \mathbb{Z}$ egész számot nagy $t$ esetén:
1. **Nagysága:** Mivel $v(x)$ nem konstans ($d \ge 1, c_d \neq 0$), ezért $\lim_{x \to \infty} |v(x)| = \infty$. Így választható olyan elég nagy $t \in \mathbb{N}^+$ pozitív egész, amelyre $|v(|c_0|Pt)| > |c_0|$, vagyis:
   $$|M(t)| = \left|\frac{v(|c_0|Pt)}{c_0}\right| > 1.$$
2. **Prímosztója:** Mivel $|M(t)| > 1$ egész szám, létezik legalább egy $q$ prímszám, amely osztja $M(t)$-t ($q \mid M(t)$), és így $q \mid c_0 M(t) = v(|c_0| P t)$.
3. **Ellentmondás:** Mivel $|c_0| P t \in \mathbb{N}^+$, a $q$ prím osztója a $v(|c_0| P t)$ értéknek, így az indirekt feltevésünk szerint $q \in \{p_1, \dots, p_k\}$, tehát **$q \mid P$**!
   Másrészt viszont $M(t) = 1 + P t \cdot w(t) \equiv 1 \pmod P$, és mivel $q \mid P$, ezért:
   $$M(t) \equiv 1 \pmod q \implies q \nmid M(t),$$
   ami **ellentmond** annak, hogy $q \mid M(t)$!

---

### 2. eset: $c_0 = 0$
Ha $c_0 = 0$, emeljük ki az $x$ lehető legmagasabb hatványát ($m \ge 1$):
$$v(x) = x^m \cdot u(x),$$
ahol $u \in \mathbb{Z}[x]$ egész együtthatós polinom és $u(0) \neq 0$.
- **2a. Ha $u(x)$ konstans** ($u(x) = c \neq 0$, tehát $v(x) = c x^m$): ekkor bármely $p$ prímszámra $v(p) = c \cdot p^m$ osztható $p$-vel! Így a $v(1), v(2), \dots$ értékek között az **összes** prímszám előfordul osztóként (végtelen sok).
- **2b. Ha $u(x)$ nem konstans:** mivel $u(0) \neq 0$, az 1. eset szerint az $u(1), u(2), u(3), \dots$ értékeknek végtelen sok különböző prímosztójuk van. Mivel minden $n \ge 1$-re $u(n) \mid n^m u(n) = v(n)$, az $u(n)$-ek összes prímosztója osztója $v(n)$-nek is (sőt, itt is $p \mid v(p)$!).

Mindkét esetben beláttuk, hogy a helyettesítési értékeknek **végtelen sok különböző prímosztója van**. $\blacksquare$

::: elmelet
**Elméleti háttér — Schur tétele mint Eukleidész tételének polinomiális általánosítása.**

1. **Kapcsolat Eukleidész tételével:** Eukleidész bizonyítása ($N = p_1 \cdots p_k + 1$) valójában pontosan a **Schur-tétel** $v(x) = x + 1$ (vagy $v(x) = Px + 1$) esetének megfelelője!
2. **Hogyan érhető el, hogy az $x = 0$-tól távolabb nézzük a „konstans tagot”?** A fenti bizonyítás egyetlen lényegi lépése az $x = |c_0|Pt$ választás volt, mert $v(x) \equiv v(0) = c_0 \pmod x$, így $v(|c_0|Pt)$ osztható $c_0$-val, és a hányados $\equiv 1 \pmod P$! (Ha egy olyan $x_0$-t választunk, ahol $v(x_0) \neq 0$, a $w(y) = v(y + x_0)$ eltolt polinom konstans tagja $v(x_0) \neq 0$, tehát a $c_0 = 0$ eset is elkerülhető ezzel az eltolással!)
:::

---

## 18. feladat

Ha a 2 (pontosan) háromszoros gyöke $f$-nek és négyszeres gyöke $g$-nek, akkor hányszoros gyöke $f + g$-nek, illetve $f + g + fg$-nek?

**Megoldás.**

Definíció szerint a $2$ szám pontosan akkor $k$-szoros gyöke egy $h$ polinomnak, ha $(x - 2)^k \mid h(x)$, de $(x - 2)^{k+1} \nmid h(x)$ — ami azzal ekvivalens, hogy:
$$h(x) = (x - 2)^k h_1(x), \qquad \text{ahol } h_1(2) \neq 0.$$

A feladat feltételei alapján tehát $f$ és $g$ így írhatók fel:
$$f(x) = (x - 2)^3 f_1(x), \qquad g(x) = (x - 2)^4 g_1(x),$$
ahol $f_1$ és $g_1$ olyan polinomok, amelyekre **$f_1(2) \neq 0$** és **$g_1(2) \neq 0$**.

### 1. A $2$ multiplicitása az $f + g$ összegben
Emeljük ki a kisebbik közös hatványt, az $(x - 2)^3$-t:
$$f(x) + g(x) = (x - 2)^3 f_1(x) + (x - 2)^4 g_1(x) = (x - 2)^3 \Big(f_1(x) + (x - 2) g_1(x)\Big).$$
Jelölje $h_1(x) = f_1(x) + (x - 2)g_1(x)$ a zárójeles tényezőt. Számítsuk ki az értékét $x = 2$-ben:
$$h_1(2) = f_1(2) + (2 - 2) g_1(2) = f_1(2) + 0 = f_1(2) \neq 0.$$
Mivel $h_1(2) \neq 0$, az $(x - 2)$ már nem osztja $h_1(x)$-et, tehát **$f + g$-nek a $2$ pontosan háromszoros ($3$-szoros) gyöke**.

### 2. A $2$ multiplicitása az $f + g + fg$ kifejezésben
Helyettesítsük be $f$-et és $g$-t, és emeljük ki ismét a legkisebb közös $(x - 2)$-hatványt, az $(x - 2)^3$-t:
$$\begin{aligned}
f(x) + g(x) + f(x)g(x) &= (x - 2)^3 f_1(x) + (x - 2)^4 g_1(x) + (x - 2)^7 f_1(x)g_1(x) \\
&= (x - 2)^3 \Big(f_1(x) + (x - 2)g_1(x) + (x - 2)^4 f_1(x)g_1(x)\Big).
\end{aligned}$$
Jelölje $h_2(x) = f_1(x) + (x - 2)g_1(x) + (x - 2)^4 f_1(x)g_1(x)$ a zárójeles polinomot! Az $x = 2$ helyen:
$$h_2(2) = f_1(2) + 0 \cdot g_1(2) + 0 \cdot f_1(2)g_1(2) = f_1(2) \neq 0.$$
Ezért **$f + g + fg$-nek is a $2$ pontosan háromszoros ($3$-szoros) gyöke**.

::: elmelet
**Elméleti háttér — a gyök multiplicitásának tulajdonságai (analógia a $p$-adikus értékeléssel).**

Jelölje $\nu_c(f)$ a $c$ gyök multiplicitását $f$-ben ($\nu_c(f) = 0$, ha $f(c) \neq 0$; $\nu_c(0) = +\infty$). Ekkor bármely $f, g \in K[x]$ polinomokra:
1. **Szorzat:** $\nu_c(fg) = \nu_c(f) + \nu_c(g)$ (így itt $\nu_2(fg) = 3 + 4 = 7$).
2. **Összeg:** $\nu_c(f + g) \ge \min\{\nu_c(f), \nu_c(g)\}$, és ha **$\nu_c(f) \neq \nu_c(g)$**, akkor kötelezően **egyenlőség** teljesül:
   $$\nu_c(f + g) = \min\{\nu_c(f), \nu_c(g)\}!$$
   *(Figyeljük meg a teljes analógiát a 8. feladat fokszámtételével: különböző értékeknél mindig a „domináns” érték marad, itt a kisebbik multiplicitás! Ha viszont $\nu_c(f) = \nu_c(g) = 3$, akkor a kiemelés után $f_1(c) + g_1(c) = 0$ is előfordulhat, tehát a multiplicitás megnőhet — pl. $(x-2)^3 + (-(x-2)^3 + (x-2)^5) = (x-2)^5$!)*
:::

---

## 19. feladat

Igazoljuk, hogy az $x^2 + bx + c$-nek pontosan akkor van kétszeres gyöke, ha $b^2 = 4c$.

**Megoldás.**

*(A bizonyítás az $\mathbb{R}[x]$ vagy $\mathbb{C}[x]$ polinomgyűrűben egyaránt érvényes — és észrevesszük majd, hogy $b^2 = 4c$ esetén valós $b, c$-re a kétszeres gyök automatikusan valós.)*

Bizonyítsuk az ekvivalencia mindkét irányát!

1. **Elégségesség ($\impliedby$): ha $b^2 = 4c$, akkor van kétszeres gyöke.**
   Alakítsuk teljes négyzetté az $f(x) = x^2 + bx + c$ polinomot:
   $$x^2 + bx + c = \left(x + \frac{b}{2}\right)^2 - \frac{b^2}{4} + c = \left(x + \frac{b}{2}\right)^2 - \frac{b^2 - 4c}{4}.$$
   Ha $b^2 = 4c$, akkor $b^2 - 4c = 0$, így:
   $$x^2 + bx + c = \left(x + \frac{b}{2}\right)^2 = \left(x - \left(-\frac{b}{2}\right)\right)^2.$$
   Mivel $\left(x + \frac{b}{2}\right)^2 \mid f(x)$ és a fokszám $2$ miatt magasabb hatvány nem oszthatja, az $r = -\frac{b}{2}$ szám pontosan **kétszeres gyöke** $f$-nek!

2. **Szükségesség ($\implies$): ha van kétszeres gyöke, akkor $b^2 = 4c$.**
   Tegyük fel, hogy az $f(x) = x^2 + bx + c$ polinomnak létezik egy $r$ kétszeres gyöke.
   Ekkor definíció szerint $(x - r)^2 \mid x^2 + bx + c$, tehát létezik olyan $q(x)$ polinom, amelyre:
   $$x^2 + bx + c = (x - r)^2 \cdot q(x).$$
   Mivel mindkét oldal másodfokú ($\deg(x^2 + bx + c) = 2$ és $\deg((x - r)^2) = 2$), a fokszámtétel miatt $\deg q = 0$, vagyis $q(x) = k$ konstans. A főegyütthatók (az $x^2$ együtthatói) összevetésével $1 = 1 \cdot k \implies k = 1$, tehát:
   $$x^2 + bx + c = (x - r)^2 = x^2 - 2rx + r^2.$$
   Két polinom pontosan akkor egyenlő, ha minden együtthatójuk megegyezik:
   $$b = -2r \qquad \text{és} \qquad c = r^2.$$
   Ebből:
   $$b^2 = (-2r)^2 = 4r^2 = 4c.$$

Mindkét irányt igazoltuk: $x^2 + bx + c$-nek pontosan akkor van kétszeres gyöke, ha $b^2 = 4c$. $\blacksquare$

::: elmelet
**Elméleti háttér — diszkrimináns és közös gyök a deriválttal.**

1. **A diszkrimináns szerepe:** Az $ax^2 + bx + c$ ($a \neq 0$) polinom két gyöke $\mathbb{C}$ felett $x_{1,2} = \frac{-b \pm \sqrt{D}}{2a}$, ahol $D = b^2 - 4ac$ a **diszkrimináns**. A két gyök pontosan akkor esik egybe ($x_1 = x_2$, azaz kétszeres gyök), ha $D = 0$, hiszen $D = a^2(x_1 - x_2)^2$.
2. **Általánosítás magasabb fokszámra (deriváltteszt):** Egy $f \in \mathbb{R}[x]$ polinomnak pontosan akkor van $r$ többszörös ($\ge 2$-szeres) gyöke, ha $r$ közös gyöke $f$-nek és $f'$-nek, azaz $\operatorname{lnko}(f, f') \neq 1$. Itt $f(x) = x^2 + bx + c$ és $f'(x) = 2x + b$: az $f'$-nek egyetlen gyöke $r = -\frac{b}{2}$, és $f(-b/2) = \frac{b^2}{4} - \frac{b^2}{2} + c = c - \frac{b^2}{4} = 0 \iff b^2 = 4c$!
:::

---

## 20. feladat

(A racionális gyökteszt) Bizonyítsuk be, hogy ha a $\frac{p}{q}$ (ahol $p$ és $q$ relatív prím egész számok) racionális szám gyöke az $f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$ egész együtthatós polinomnak, akkor $p \mid a_0$ és $q \mid a_n$.

**Megoldás.**

*(Megjegyzés: feltehetjük, hogy $q > 0$, illetve ha $p = 0$, akkor $f(0) = a_0 = 0$, és $0 \mid 0$, továbbá $q = \pm 1 \mid a_n$ is teljesül; a továbbiakban feltételezhetjük, hogy $a_n \neq 0$, és ha $p \neq 0$, a $0$-val való osztás sem merül fel.)*

Mivel $x = \frac{p}{q}$ gyöke az $f(x)$ polinomnak, behelyettesítve $0$-t kapunk:
$$f\left(\frac{p}{q}\right) = a_n \left(\frac{p}{q}\right)^n + a_{n-1} \left(\frac{p}{q}\right)^{n-1} + \dots + a_1 \left(\frac{p}{q}\right) + a_0 = 0.$$

Szorozzuk meg az egyenlet mindkét oldalát $q^n \neq 0$-nal, hogy megszabaduljunk a nevezőktől és minden tag egész szám legyen:
$$a_n p^n + a_{n-1} p^{n-1} q + a_{n-2} p^{n-2} q^2 + \dots + a_1 p q^{n-1} + a_0 q^n = 0.$$

1. **Igazoljuk, hogy $p \mid a_0$:**
   Hagyjuk az utolsó ($a_0 q^n$) tagot az egyik oldalon, és vigyük át a többi tagot a másik oldalra! Vegyük észre, hogy az összes többi tagban szerepel legalább az első hatványon a $p$ tényező, így $p$ kiemelhető belőlük:
   $$a_0 q^n = -p \cdot \big(a_n p^{n-1} + a_{n-1} p^{n-2} q + \dots + a_1 q^{n-1}\big).$$
   Mivel az $a_i, p, q$ számok mind egészek, a zárójeles kifejezés egész szám, tehát:
   $$p \mid a_0 q^n.$$
   Feltevésünk szerint $p$ és $q$ relatív prímek: $\operatorname{lnko}(p, q) = 1$. Ebből következik, hogy $p$ és $q^n$ is relatív prímek ($\operatorname{lnko}(p, q^n) = 1$, hiszen $p$-nek és $q$-nak nincs közös prímosztója, és a hatványozás nem hoz be új prímosztót).
   Az **Euklideszi lemma** általánosítása ($p \mid AB$ és $\operatorname{lnko}(p, B) = 1 \implies p \mid A$) alapján tehát:
   $$\mathbf{p \mid a_0}.$$

2. **Igazoljuk, hogy $q \mid a_n$:**
   Most hagyjuk az első ($a_n p^n$) tagot az egyik oldalon, és vigyük át az összes többi tagot (amelyek mindegyike tartalmaz legalább egy $q$ tényezőt) a másik oldalra:
   $$a_n p^n = -q \cdot \big(a_{n-1} p^{n-1} + a_{n-2} p^{n-2} q + \dots + a_0 q^{n-1}\big).$$
   A jobb oldal $q$ egész többszöröse, tehát:
   $$q \mid a_n p^n.$$
   Mivel $\operatorname{lnko}(q, p) = 1$, azért $\operatorname{lnko}(q, p^n) = 1$ is igaz, így az Euklideszi lemma miatt:
   $$\mathbf{q \mid a_n}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — miért nélkülözhetetlen a $\operatorname{lnko}(p, q) = 1$ feltétel, és mit mond a tétel a normált polinomokról?**

1. **A relatív prímség szerepe:** Ha a tört nem lenne egyszerűsítve (pl. az $x - \frac{1}{2}$ vagy $2x - 1$ polinom gyöke $\frac{1}{2} = \frac{3}{6}$), a $3$ és a $6$ nem osztja a $-1$-et és a $2$-t! Az Euklideszi lemma pontosan az egyszerűsített alak miatt alkalmazható.
2. **Fontos következmény normált polinomokra ($a_n = 1$):**
   Ha egy egész együtthatós polinom főegyütthatója $a_n = 1$ (pl. $x^2 - 2$, $x^3 - 5$, $x^m - N$), akkor $q \mid 1 \implies q = \pm 1$, vagyis **egy normált egész együtthatós polinom minden racionális gyöke szükségképpen egész szám!** (Ez azonnal bizonyítja például, hogy $\sqrt{2}, \sqrt[3]{5}, \sqrt[m]{N}$ — ha nem egész — biztosan irracionális, hiszen gyöke az $x^m - N = 0$ normált egyenletnek!)
:::

---

## 21. feladat

A racionális gyökteszt segítségével soroljuk fel a lehetséges racionális gyököket, majd határozzuk meg az $f(x) = 2x^3 - 3x^2 - 11x + 6$ polinom összes racionális gyökét.

**Megoldás.**

Az $f(x) = 2x^3 - 3x^2 - 11x + 6$ polinom egész együtthatós, konstans tagja $a_0 = 6$, főegyütthatója $a_3 = 2$.

### 1. A lehetséges racionális gyökök felsorolása

A 20. feladatban igazolt racionális gyökteszt szerint ha $x = \frac{p}{q} \in \mathbb{Q}$ ($\operatorname{lnko}(p, q) = 1$, $q > 0$) gyöke $f$-nek, akkor $p \mid 6$ és $q \mid 2$:
- A számláló ($p \mid 6$) lehetséges értékei: $\pm 1, \pm 2, \pm 3, \pm 6$.
- A nevező ($q \mid 2$, $q > 0$) lehetséges értékei: $1, 2$.

Képezzük az összes $\frac{p}{q}$ törtet (elhagyva a már szereplő egyszerűsíthetőket, pl. $\frac{2}{2} = 1$, $\frac{6}{2} = 3$):
- $q = 1$-gyel: $\pm 1,\; \pm 2,\; \pm 3,\; \pm 6$.
- $q = 2$-vel (csak a páratlan $p$-kből jön új tört): $\pm \frac{1}{2},\; \pm \frac{3}{2}$.

**A lehetséges racionális gyökök (összesen $12$ jelölt):**
$$\pm 1,\quad \pm 2,\quad \pm 3,\quad \pm 6,\quad \pm \frac{1}{2},\quad \pm \frac{3}{2}.$$

### 2. A valódi gyökök megkeresése

Teszteljük a jelölteket behelyettesítéssel (kezdjük a legegyszerűbbekkel):
- $f(1) = 2 - 3 - 11 + 6 = -6 \neq 0$,
- $f(-1) = -2 - 3 + 11 + 6 = 12 \neq 0$,
- $f(2) = 16 - 12 - 22 + 6 = -12 \neq 0$,
- $f(-2) = 2(-8) - 3(4) - 11(-2) + 6 = -16 - 12 + 22 + 6 = \mathbf{0}$! ✓

Megtaláltuk az egyik gyököt: **$x_1 = -2$** (ugyanígy $x = 3$-mal is kezdhettük volna: $f(3) = 54 - 27 - 33 + 6 = 0$).

Osszuk el $f(x)$-et $(x + 2)$-vel Horner-elrendezéssel ($c = -2$):

|   | $2$ | $-3$ | $-11$ | $6$ |
|:---:|:---:|:---:|:---:|:---:|
| $-2$ | $2$ | $-7$ | $3$ | $\mathbf{0}$ |

Tehát:
$$f(x) = (x + 2)(2x^2 - 7x + 3).$$

Oldjuk meg a $2x^2 - 7x + 3 = 0$ másodfokú egyenletet:
$$x_{2,3} = \frac{7 \pm \sqrt{(-7)^2 - 4 \cdot 2 \cdot 3}}{2 \cdot 2} = \frac{7 \pm \sqrt{49 - 24}}{4} = \frac{7 \pm 5}{4} \implies x_2 = \frac{12}{4} = \mathbf{3}, \quad x_3 = \frac{2}{4} = \mathbf{\frac{1}{2}}.$$

Így a teljes gyöktényezős alak:
$$f(x) = 2(x + 2)(x - 3)\left(x - \frac{1}{2}\right) = (x + 2)(x - 3)(2x - 1).$$

**Az $f(x)$ polinom összes racionális (és egyben összes komplex) gyöke:**
$$x_1 = -2, \qquad x_2 = \frac{1}{2}, \qquad x_3 = 3.$$

::: elmelet
**Elméleti háttér — gyorsító szűrők a racionális gyöktesztnél.**

Ha sok osztója van $a_0$-nak és $a_n$-nek, több okos szűrővel is gyorsíthatjuk a keresést:
1. **$f(1)$ és $f(-1)$ trükk:** Ha $x = \frac{p}{q}$ ($\operatorname{lnko}(p, q) = 1$) gyöke $f$-nek, akkor $f(x) = (qx - p)h(x)$ (Gauss lemmája miatt egész együtthatós $h(x)$-szel!). Ebből $x = 1$ és $x = -1$ behelyettesítésével:
   $$(q - p) \mid f(1) \qquad \text{és} \qquad (q + p) \mid f(-1)!$$
   Itt $f(1) = -6$ és $f(-1) = 12$. Ellenőrizzük pl. a $6$ jelöltet ($p = 6, q = 1$): $q - p = -5 \nmid -6$, tehát a $6$ azonnal kiesik! A $-6$-ra $q + p = -5 \nmid 12$, az is kiesik!
2. **Hornerrel osztás az első találat után:** Mihelyt egy gyököt találunk, mindig osszuk ki Hornerrel, mert az alacsonyabb fokú hányadosnak már kisebb a konstans tagja (itt $6 \to 3$), így a jelöltlista azonnal felére-negyedére szűkül!
:::
