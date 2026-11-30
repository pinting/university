# Algebra és számelmélet – 10. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Csoport:** egy $\langle G, \cdot \rangle$ struktúra, ahol a művelet asszociatív, van kétoldali egységelem ($e \in G$), és minden elemnek létezik kétoldali inverze. Ha a művelet kommutatív is, **Abel-csoportról** (vagy kommutatív csoportról) beszélünk.
- **Gyűrű:** egy $\langle R, +, \cdot \rangle$ struktúra, amelyre $\langle R, + \rangle$ Abel-csoport (nulleleme $0$, inverze $-a$), a szorzás asszociatív, és érvényes a kétoldali disztributivitás: $a(b + c) = ab + ac$ és $(a + b)c = ac + bc$. Ha a szorzás kommutatív, a gyűrű **kommutatív**; ha van szorzási egységelem ($1$), a gyűrű **egységelemes**.
- **Test:** olyan egységelemes, kommutatív gyűrű ($1 \ne 0$), amelyben minden nem nulla elemnek van multiplikatív inverze (azaz $R \setminus \{0\}$ a szorzásra Abel-csoportot alkot).
- **Nullosztó:** egy $R$ gyűrű $a \ne 0$ eleme bal oldali nullosztó, ha van olyan $b \ne 0$, hogy $ab = 0$. (Kommutatív gyűrűben a bal és jobb oldali nullosztó egybeesik.) Egy gyűrű **nullosztómentes**, ha két nem nulla elem szorzata sosem nulla.
- **Integritási tartomány:** kommutatív, egységelemes, nullosztómentes gyűrű ($1 \ne 0$). Minden test integritási tartomány.
- **Polinomgyűrű fokszámtétele:** Ha $R$ integritási tartomány, akkor nem nulla $f, g \in R[x]$ polinomokra $\deg(fg) = \deg(f) + \deg(g)$, és $R[x]$ is integritási tartomány.
- **Gyöktényező kiemelhetősége (Bézout tétele):** Ha $R$ kommutatív, egységelemes gyűrű és $c \in R$ az $f \in R[x]$ gyöke, akkor $x - c \mid f(x)$ az $R[x]$ gyűrűben. Integritási tartományban egy $n$-edfokú ($n \ge 0$) nem nulla polinomnak legfeljebb $n$ gyöke lehet.
- **Schönemann–Eisenstein-féle irreducibilitási kritérium:** Legyen $f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \in \mathbb{Z}[x]$ ($n \ge 1$). Ha létezik olyan $p$ prímszám, amelyre:
  1. $p \nmid a_n$,
  2. $p \mid a_i$ minden $0 \le i \le n - 1$ esetén,
  3. $p^2 \nmid a_0$,
  akkor $f(x)$ irreducibilis a racionális számok $\mathbb{Q}$ teste felett (és ha primitív, akkor $\mathbb{Z}[x]$-ben is).

---

## 1. feladat (házi feladat)

Döntsük el, hogy az alábbi halmazok a megadott művelet(ek)re nézve csoportot, gyűrűt vagy testet alkotnak-e. Ha csoport, kommutatív-e?

(1) $(\mathbb{Z}, -)$ (az egész számok halmaza a kivonásra),

(2) $(\mathbb{R} \setminus \{0\}, \cdot)$ (a nemnulla valós számok a szorzásra),

(3) A $2 \times 2$-es valós mátrixok az összeadásra és a mátrixszorzásra nézve,

(4) A $K = \{a + b\sqrt{2} \mid a, b \in \mathbb{Q}\}$ halmaz a szokásos valós összeadásra és szorzásra nézve.

**Megoldás.**

**(1) $(\mathbb{Z}, -)$**

- **Csoportot alkot-e?** **Nem alkot csoportot.**
  - *Asszociativitás vizsgálata:* A kivonás nem asszociatív. Tetszőleges $a, b, c \in \mathbb{Z}$ esetén
    $$(a - b) - c = a - b - c, \qquad a - (b - c) = a - b + c.$$
    Konkrét ellenpélda: $(1 - 2) - 3 = -1 - 3 = -4$, míg $1 - (2 - 3) = 1 - (-1) = 2 \ne -4$.
  - *Egységelem vizsgálata:* Ha létezne olyan $e \in \mathbb{Z}$, hogy minden $a \in \mathbb{Z}$-re $a - e = a$, abból $e = 0$ következne. Azonban bal oldali egységelemnek is kellene lennie: $0 - a = -a \ne a$ (ha $a \ne 0$). Tehát kétoldali egységelem sem létezik.
- Mivel csak egy művelet adott, és az nem asszociatív, sem csoportot, sem gyűrűt, sem testet **nem alkot**.

**(2) $(\mathbb{R} \setminus \{0\}, \cdot)$**

- **Csoportot alkot-e?** **Igen, kommutatív (Abel-) csoportot alkot.**
  - *Zártság:* Két nem nulla valós szám szorzata nem nulla valós szám: ha $a, b \ne 0$, akkor $ab \ne 0$.
  - *Asszociativitás:* A valós számok szokásos szorzása asszociatív: $(ab)c = a(bc)$.
  - *Egységelem:* Az $1 \in \mathbb{R} \setminus \{0\}$ semleges elem, hiszen $1 \cdot a = a \cdot 1 = a$ minden $a$-ra.
  - *Inverz elem:* Minden $a \in \mathbb{R} \setminus \{0\}$ esetén az $a^{-1} = \frac{1}{a} \in \mathbb{R} \setminus \{0\}$ kétoldali multiplikatív inverz: $a \cdot \frac{1}{a} = \frac{1}{a} \cdot a = 1$.
  - *Kommutativitás:* A valós szorzás kommutatív: $ab = ba$.
- *Gyűrű vagy test-e?* Definíció szerint a gyűrű és a test két műveletet (összeadást és szorzást) feltételez; itt csupán a szorzás volt megadva, így a struktúra az $\mathbb{R}$ valós test multiplikatív csoportja ($\mathbb{R}^\times$).

**(3) A $2 \times 2$-es valós mátrixok ($\mathbb{R}^{2 \times 2}, +, \cdot$)**

- **Gyűrűt alkot** (pontosabban: **egységelemes, nem kommutatív gyűrűt**).
  - *$(\mathbb{R}^{2 \times 2}, +)$ Abel-csoport:*
    - Zárt az összeadásra.
    - Az összeadás asszociatív és kommutatív.
    - A nullelem a $0 = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$ zérusmátrix.
    - Minden $A$ mátrix additív inverze a $-A$ mátrix.
  - *A mátrixszorzás tulajdonságai:*
    - Zárt a szorzásra.
    - Asszociatív: $(AB)C = A(BC)$.
    - Mindkét oldalról disztributív az összeadásra nézve: $A(B + C) = AB + AC$ és $(A + B)C = AC + BC$.
    - Van multiplikatív egységelem: az $I_2 = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ egységmátrix.
  - *Nem kommutatív:* Általában $AB \ne BA$. Például:
    $$A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \quad B = \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix} \implies AB = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}, \quad BA = \begin{pmatrix} 0 & 0 \\ 0 & 1 \end{pmatrix}.$$
  - *Nem test:* Nem kommutatív, továbbá nem minden nem nulla elemnek van inverze (például a $\det A = 0$ determinánsú nemnulla mátrixok nem invertálhatók, és nullosztók is léteznek, mint a fenti $A^2 = 0$).

**(4) $K = \{a + b\sqrt{2} \mid a, b \in \mathbb{Q}\}$ a szokásos valós összeadásra és szorzásra nézve**

- **Testet alkot** (ez a racionális számok testének $\mathbb{Q}(\sqrt{2})$ másodfokú algebrai testbővítése).
  - *Részgyűrű-tulajdonságok:* Mivel $K \subset \mathbb{R}$, a műveletek asszociativitása, kommutativitása és disztributivitása automatikusan öröklődik $\mathbb{R}$-ből.
  - *Zártság összeadásra és kivonásra:*
    $$(a + b\sqrt{2}) \pm (c + d\sqrt{2}) = (a \pm c) + (b \pm d)\sqrt{2} \in K,$$
    mivel $a \pm c \in \mathbb{Q}$ és $b \pm d \in \mathbb{Q}$.
    A nullelem $0 = 0 + 0\sqrt{2} \in K$.
  - *Zártság szorzásra:*
    $$(a + b\sqrt{2})(c + d\sqrt{2}) = (ac + 2bd) + (ad + bc)\sqrt{2} \in K,$$
    mivel $ac + 2bd \in \mathbb{Q}$ és $ad + bc \in \mathbb{Q}$.
    Az egységelem $1 = 1 + 0\sqrt{2} \in K$.
  - *Multiplikatív inverz létezése:*
    Legyen $x = a + b\sqrt{2} \in K \setminus \{0\}$.
    Mivel $\sqrt{2}$ irracionális, $a + b\sqrt{2} = 0 \iff a = b = 0$.
    Ezért $a^2 - 2b^2 \ne 0$ (hiszen ha $a^2 - 2b^2 = 0$ lenne, akkor $b \ne 0$ esetén $\sqrt{2} = |a/b| \in \mathbb{Q}$ lenne, ami ellentmondás; $b = 0$ esetén pedig $a = 0$ adódna).
    Gyöktelenítve a nevezőt:
    $$\frac{1}{a + b\sqrt{2}} = \frac{a - b\sqrt{2}}{(a + b\sqrt{2})(a - b\sqrt{2})} = \frac{a}{a^2 - 2b^2} - \frac{b}{a^2 - 2b^2}\sqrt{2}.$$
    Itt $\frac{a}{a^2 - 2b^2} \in \mathbb{Q}$ és $-\frac{b}{a^2 - 2b^2} \in \mathbb{Q}$, tehát $x^{-1} \in K$.
  - Minden nem nulla elem invertálható, a szorzás kommutatív és $1 \ne 0$, így $K$ **test**. (Mivel test, egyben integritási tartomány, kommutatív egységelemes gyűrű, az összeadásra nézve Abel-csoport, és a nemnulla elemei a szorzásra nézve Abel-csoportot alkotnak.)

::: elmelet
**Elméleti háttér és bizonyítás — az algebrai struktúrák hierarchiája és a másodfokú $\mathbb{Q}(\sqrt{d})$ testbővítések.**

**1. Az egy- és kétműveletes struktúrák egymásra épülése:**
- **Egy művelettel $\langle G, * \rangle$:**
  - *Félcsoport:* a művelet asszociatív ($(a*b)*c = a*(b*c)$).
  - *Monoid (egységelemes félcsoport):* van kétoldali egységelem ($e * a = a * e = a$).
  - *Csoport:* monoid, amelyben minden elemnek van kétoldali inverze ($a * a^{-1} = a^{-1} * a = e$).
  - *Abel-csoport (kommutatív csoport):* olyan csoport, amelyben a művelet kommutatív ($a * b = b * a$).
- **Két művelettel $\langle R, +, \cdot \rangle$:**
  $$\text{Gyűrű} \supset \text{Kommutatív egységelemes gyűrű} \supset \text{Integritási tartomány} \supset \text{Test}.$$

**2. Tétel (Résztest-kritérium és másodfokú számtestek):** *Legyen $d \in \mathbb{Z}$ olyan egész szám, amely nem négyzetszám (tehát $\sqrt{d} \notin \mathbb{Q}$). Ekkor a*
$$\mathbb{Q}(\sqrt{d}) = \{a + b\sqrt{d} \mid a, b \in \mathbb{Q}\}$$
*halmaz a komplex számok szokásos összeadásával és szorzásával **testet** alkot.*

**Bizonyítás:**
1. *Az előállítás egyértelműsége és a norma:* Ha $a + b\sqrt{d} = c + e\sqrt{d}$ ($a,b,c,e \in \mathbb{Q}$), akkor $(a - c) + (b - e)\sqrt{d} = 0$. Ha $b - e \neq 0$ lenne, akkor $\sqrt{d} = -\frac{a-c}{b-e} \in \mathbb{Q}$ racionális lenne, ami ellentmond annak, hogy $d$ nem négyzetszám! Tehát $b = e$ és $a = c$.
   Ugyanígy egy $x = a + b\sqrt{d}$ elemre a **normája**, $N(x) = (a + b\sqrt{d})(a - b\sqrt{d}) = a^2 - d b^2 \in \mathbb{Q}$ pontosan akkor $0$, ha $a = b = 0$ (különben $b \neq 0 \implies d = (a/b)^2$ racionális négyzet lenne).
2. *Zártság és inverz:* Mivel $\mathbb{Q}(\sqrt{d}) \subseteq \mathbb{C}$, az asszociativitás, kommutativitás és disztributivitás öröklődik $\mathbb{C}$-ből. Az összeg, különbség és szorzat képlete:
   $$(a + b\sqrt{d}) \pm (c + e\sqrt{d}) = (a \pm c) + (b \pm e)\sqrt{d}, \qquad (a + b\sqrt{d})(c + e\sqrt{d}) = (ac + dbe) + (ae + bc)\sqrt{d}$$
   racionális együtthatós marad, $0 = 0 + 0\sqrt{d}$ és $1 = 1 + 0\sqrt{d}$ benne van a halmazban, minden $x = a + b\sqrt{d} \neq 0$ elemre pedig $N(x) = a^2 - db^2 \neq 0$ miatt az
   $$x^{-1} = \frac{a - b\sqrt{d}}{a^2 - db^2} = \frac{a}{a^2 - db^2} + \frac{-b}{a^2 - db^2}\sqrt{d}$$
   inverz is eleme $\mathbb{Q}(\sqrt{d})$-nek. $\blacksquare$
:::

---

## 2. feladat

Keressük meg a $\mathbb{Z}_{12}$ és a $\mathbb{Z}_{15}$ gyűrűkben az összes nullosztót és az összes invertálható elemet. Létezik-e olyan másodfokú polinom $\mathbb{Z}_{15}[x]$-ben, amelynek 2-nél több gyöke van?

**Megoldás.**

Egy tetszőleges $\mathbb{Z}_m$ maradékosztály-gyűrűben egy $a \in \mathbb{Z}_m$ elemre:
- **Invertálható**, ha létezik $x \in \mathbb{Z}_m$, hogy $ax \equiv 1 \pmod m$. Ez pontosan akkor teljesül, ha $\operatorname{lnko}(a, m) = 1$. Az invertálható elemek száma $\varphi(m)$.
- **Nullosztó** (nem nulla nullosztó): olyan $a \ne 0$ elem, amelyhez létezik $b \ne 0$, hogy $ab \equiv 0 \pmod m$. Ez pontosan akkor teljesül, ha $\operatorname{lnko}(a, m) > 1$ és $a \ne 0$.

**(a) A $\mathbb{Z}_{12}$ gyűrű vizsgálata ($\mathbb{Z}_{12} = \{0, 1, 2, \dots, 11\}$)**

- **Invertálható elemek:** azok az elemek, amelyek relatív prímek 12-höz ($\varphi(12) = 12 \cdot (1 - 1/2)(1 - 1/3) = 4$ darab):
  $$\{1, 5, 7, 11\}.$$
  *Inverzek:*
  - $1 \cdot 1 = 1 \implies 1^{-1} = 1$
  - $5 \cdot 5 = 25 \equiv 1 \pmod{12} \implies 5^{-1} = 5$
  - $7 \cdot 7 = 49 \equiv 1 \pmod{12} \implies 7^{-1} = 7$
  - $11 \cdot 11 = (-1)^2 = 1 \pmod{12} \implies 11^{-1} = 11$.
  (A $\mathbb{Z}_{12}^\times$ egységcsoport izomorf a $\mathbb{Z}_2 \times \mathbb{Z}_2$ Klein-féle négyescsoporttal.)
- **Nullosztók:** a 12-höz nem relatív prím nemnulla elemek:
  $$\{2, 3, 4, 6, 8, 9, 10\}.$$
  *Konkrét párok:*
  - $2 \cdot 6 = 12 \equiv 0$
  - $3 \cdot 4 = 12 \equiv 0$
  - $4 \cdot 3 = 12 \equiv 0$
  - $6 \cdot 2 = 12 \equiv 0$
  - $8 \cdot 3 = 24 \equiv 0$
  - $9 \cdot 4 = 36 \equiv 0$
  - $10 \cdot 6 = 60 \equiv 0$.
- A $0$ elem $0 \cdot b = 0$ minden $b$-re, de a standard definíció szerint a nullosztók nem nulla elemek.

**(b) A $\mathbb{Z}_{15}$ gyűrű vizsgálata ($\mathbb{Z}_{15} = \{0, 1, 2, \dots, 14\}$)**

- **Invertálható elemek:** a 15-höz relatív prím elemek ($\varphi(15) = (3 - 1)(5 - 1) = 8$ darab):
  $$\{1, 2, 4, 7, 8, 11, 13, 14\}.$$
  *Inverzek:*
  - $1^{-1} = 1$
  - $2 \cdot 8 = 16 \equiv 1 \implies 2^{-1} = 8, \ 8^{-1} = 2$
  - $4 \cdot 4 = 16 \equiv 1 \implies 4^{-1} = 4$
  - $7 \cdot 13 = 91 = 6 \cdot 15 + 1 \equiv 1 \implies 7^{-1} = 13, \ 13^{-1} = 7$
  - $11 \cdot 11 = 121 = 8 \cdot 15 + 1 \equiv 1 \implies 11^{-1} = 11$
  - $14 \cdot 14 = (-1)^2 \equiv 1 \implies 14^{-1} = 14$.
- **Nullosztók:** a 15-höz nem relatív prím nemnulla elemek:
  $$\{3, 5, 6, 9, 10, 12\}.$$
  *Konkrét párok:*
  - A 3 többszörösei az 5-tel szorozva adnak nullát: $3 \cdot 5 = 15 \equiv 0$, $6 \cdot 5 = 30 \equiv 0$, $9 \cdot 5 = 45 \equiv 0$, $12 \cdot 5 = 60 \equiv 0$.
  - Az 5 többszörösei a 3-mal szorozva adnak nullát: $5 \cdot 3 = 15 \equiv 0$, $10 \cdot 3 = 30 \equiv 0$.

**(c) Létezik-e olyan másodfokú polinom $\mathbb{Z}_{15}[x]$-ben, amelynek 2-nél több gyöke van?**

**Igen, létezik.**

*Példa:* Tekintsük az
$$f(x) = x^2 - 1$$
polinomot $\mathbb{Z}_{15}[x]$-ben.
Egy $c \in \mathbb{Z}_{15}$ pontosan akkor gyöke $f$-nek, ha $c^2 \equiv 1 \pmod{15}$.
A kínai maradéktétel szerint a $c^2 \equiv 1 \pmod{15}$ kongruencia ekvivalens a következő rendszerrel:
$$\begin{cases} c^2 \equiv 1 \pmod 3, \\ c^2 \equiv 1 \pmod 5. \end{cases}$$
Mivel $\mathbb{Z}_3$ és $\mathbb{Z}_5$ testek, a megoldások:
- Modulo 3: $c \equiv \pm 1 \pmod 3$, azaz $c \in \{1, 2\}$.
- Modulo 5: $c \equiv \pm 1 \pmod 5$, azaz $c \in \{1, 4\}$.

A kínai maradéktétel $2 \times 2 = 4$ darab különböző megoldást ad $\mathbb{Z}_{15}$-ben:
1. $c \equiv 1 \pmod 3$ és $c \equiv 1 \pmod 5 \implies c = 1$. ($1^2 - 1 = 0$)
2. $c \equiv -1 \pmod 3$ és $c \equiv -1 \pmod 5 \implies c = 14$. ($14^2 - 1 = 195 = 15 \cdot 13 \equiv 0$)
3. $c \equiv 1 \pmod 3$ és $c \equiv -1 \pmod 5 \implies c = 4$. ($4^2 - 1 = 15 \equiv 0$)
4. $c \equiv -1 \pmod 3$ és $c \equiv 1 \pmod 5 \implies c = 11$. ($11^2 - 1 = 120 = 15 \cdot 8 \equiv 0$)

Az $f(x) = x^2 - 1$ másodfokú polinomnak tehát **4 különböző gyöke van $\mathbb{Z}_{15}$-ben: $\{1, 4, 11, 14\}$**. Ez szigorúan nagyobb, mint 2.

(Egy másik egyszerű példa: $g(x) = x(x - 1) = x^2 - x$, amelynek gyökei $c \in \{0, 1, 6, 10\}$, szintén 4 darab gyök.)

::: elmelet
**Elméleti háttér és bizonyítás — egységek, nullosztók $\mathbb{Z}_m$-ben és a polinomok gyökeinek száma.**

**1. Tétel (Egységek és nullosztók kizárják egymást):** *Bármely $R$ kommutatív, egységelemes gyűrűben egy invertálható elem (egység) soha nem lehet nullosztó.*
*Bizonyítás:* Tegyük fel, hogy $u \in R^\times$ invertálható (létezik $u^{-1} \in R$, amelyre $u^{-1} u = 1$), és valamely $b \in R$-re $u b = 0$. Szorozzuk meg az egyenlőséget balról $u^{-1}$-gyel:
$$b = 1 \cdot b = (u^{-1} u) b = u^{-1} (u b) = u^{-1} \cdot 0 = 0.$$
Tehát nem létezik olyan $b \neq 0$, amelyre $ub = 0$, vagyis $u$ nem nullosztó. $\blacksquare$

**2. Tétel (A $\mathbb{Z}_m$ gyűrű nem nulla elemeinek osztályozása):** *A $\mathbb{Z}_m$ maradékosztály-gyűrű bármely nem nulla $\overline{a} \in \mathbb{Z}_m \setminus \{\overline{0}\}$ elemére pontosan az alábbi két eset egyike teljesül:*
1. **$\operatorname{lnko}(a, m) = 1$:** ekkor $\overline{a}$ **invertálható elem (egység)** $\mathbb{Z}_m$-ben;
2. **$\operatorname{lnko}(a, m) = d > 1$:** ekkor $\overline{a}$ **nullosztó** $\mathbb{Z}_m$-ben.
*Következmény:* $\mathbb{Z}_m$ pontosan akkor test (és pontosan akkor integritási tartomány), ha $m$ prímszám!

*Bizonyítás:*
1. Ha $\operatorname{lnko}(a, m) = 1$, akkor a Bézout-lemma szerint léteznek $u, v \in \mathbb{Z}$ egészek, amelyekre $au + mv = 1$, azaz $au \equiv 1 \pmod m$, tehát $\overline{a} \cdot \overline{u} = \overline{1}$ ($\overline{a}$ invertálható).
2. Ha $\operatorname{lnko}(a, m) = d > 1$, akkor legyen $b = \frac{m}{d}$. Mivel $1 < d < m$ (hiszen $\overline{a} \neq \overline{0} \implies m \nmid a$), ezért $1 < b < m$, tehát $\overline{b} \neq \overline{0}$ a $\mathbb{Z}_m$ gyűrűben! Ugyanakkor:
   $$a \cdot b = a \cdot \frac{m}{d} = \frac{a}{d} \cdot m \equiv 0 \pmod m \implies \overline{a} \cdot \overline{b} = \overline{0},$$
   tehát $\overline{a}$ valóban nullosztó (és az 1. Tétel szerint nem lehet invertálható). $\blacksquare$

**3. Tétel (Polinomok gyökeinek száma integritási tartomány felett):** *Ha $R$ integritási tartomány (nullosztómentes), akkor egy $n$-edfokú ($n \ge 0$) nem nulla $f \in R[x]$ polinomnak legfeljebb $n$ különböző gyöke lehet $R$-ben.*
*Bizonyítás ($n$ szerinti teljes indukcióval):* $n = 0$-ra $f(x) = a_0 \neq 0$ konstans, $0$ gyöke van. Ha $\deg f = n \ge 1$ és $f$-nek nincs gyöke, akkor $0 \le n$. Ha van egy $c \in R$ gyöke ($f(c) = 0$), akkor a Bézout-tétel szerint $f(x) = (x - c) g(x)$, ahol $\deg g = n - 1$. Ha $c' \neq c$ egy másik gyöke $f$-nek, akkor:
$$0 = f(c') = (c' - c) g(c').$$
Mivel $R$ **nullosztómentes** és $c' - c \neq 0$, ebből szükségszerűen $g(c') = 0$ következik! Az indukciós feltevés szerint a $(n-1)$-edfokú $g$-nek legfeljebb $n - 1$ gyöke van, így $f$-nek legfeljebb $1 + (n - 1) = n$ gyöke lehet. $\blacksquare$
*(Nullosztós gyűrűben, mint $\mathbb{Z}_{15}$, a $(c' - c) g(c') = 0$ szorzat úgy is lehet $0$, hogy egyik tényező sem $0$: pl. $c' = 4$-re $(4 - 1)(4 + 1) = 3 \cdot 5 = 15 \equiv 0 \pmod{15}$!)*
:::

---

## 3. feladat

Adjunk meg olyan elsőfokú $f, g \in \mathbb{Z}_{10}[x]$ polinomokat, amelyek szorzata legfeljebb elsőfokú! Milyen esetben fordulhat elő általánosan egy $R$ gyűrű felett, hogy $\deg(fg) < \deg(f) + \deg(g)$?

**Megoldás.**

**(a) Konkrét példa $\mathbb{Z}_{10}[x]$-ben:**

Legyen:
$$f(x) = 2x + 1, \qquad g(x) = 5x + 1.$$
Mindkét polinom elsőfokú ($\deg f = 1$ és $\deg g = 1$), mivel a főegyütthatóik $2 \ne 0$ és $5 \ne 0$ a $\mathbb{Z}_{10}$ gyűrűben.
Szorzatuk:
$$f(x)g(x) = (2x + 1)(5x + 1) = 10x^2 + 2x + 5x + 1 \equiv 7x + 1 \pmod{10}.$$
A szorzatpolinom $7x + 1$, amelynek foka **1**, tehát legfeljebb elsőfokú:
$$\deg(fg) = 1 < 1 + 1 = \deg(f) + \deg(g).$$

(Egy másik példa: $f(x) = 2x$ és $g(x) = 5x$, ekkor $f(x)g(x) = 10x^2 \equiv 0$, a nullapolinom foka definíció szerint $-\infty \le 1$.)

**(b) Általános feltétel egy tetszőleges $R$ gyűrű felett:**

Legyenek $f, g \in R[x]$ nem nulla polinomok, amelyek foka $\deg f = n \ge 0$ és $\deg g = m \ge 0$. Írjuk fel őket az együtthatóikkal:
$$f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_0, \qquad (a_n \ne 0),$$
$$g(x) = b_m x^m + b_{m-1} x^{m-1} + \dots + b_0, \qquad (b_m \ne 0).$$
A polinomok szorzásának definíciója szerint az $fg$ szorzat legmagasabb fokú lehetséges tagja:
$$fg(x) = (a_n b_m) x^{n+m} + \sum_{k=0}^{n+m-1} c_k x^k.$$
A szorzat foka pontosan akkor lesz szigorúan kisebb, mint $n + m = \deg(f) + \deg(g)$, ha az $x^{n+m}$ tag eltűnik, azaz:
$$a_n b_m = 0.$$
Mivel feltevésünk szerint $a_n \ne 0$ és $b_m \ne 0$, ez a feltétel azt jelenti, hogy:
- Az $R$ gyűrű **nem nullosztómentes**, és
- a két polinom főegyütthatói, $a_n$ és $b_m$, olyan **nullosztók** $R$-ben, amelyek szorzata nulla ($a_n b_m = 0$).

Összefoglalva: $\deg(fg) < \deg(f) + \deg(g)$ **pontosan akkor fordulhat elő, ha a két polinom főegyütthatójának szorzata a gyűrű nulleleme: $a_n b_m = 0$**. Nullosztómentes gyűrűben (integritási tartományban, testben) ez soha nem fordulhat elő, ott mindig $\deg(fg) = \deg(f) + \deg(g)$.

::: elmelet
**Elméleti háttér és bizonyítás — a fokszámtétel és egy meglepő jelenség: nemkonstans invertálható polinomok nullosztós gyűrűk felett.**

**1. Tétel (Általános fokszámtétel kommutatív gyűrű felett):** *Tetszőleges $R$ kommutatív gyűrű és $f, g \in R[x]$ polinomok esetén:*
1. $\deg(f + g) \le \max(\deg f, \deg g)$ (és ha $\deg f \neq \deg g$, akkor egyenlőség áll fenn);
2. $\deg(f g) \le \deg f + \deg g$, és **egyenlőség pontosan akkor áll fenn**, ha $f$ és $g$ főegyütthatójának szorzata nem nulla ($a_n b_m \neq 0$). Speciálisan, ha legalább az egyik polinom főegyütthatója nem nullosztó (például egység, vagy a polinom normált: $a_n = 1$), akkor bármely nem nulla $g \in R[x]$ polinomra $\deg(fg) = \deg f + \deg g$!

**Bizonyítás:**
Ha $\deg f = n$ és $\deg g = m$, akkor $f(x) = \sum_{i=0}^n a_i x^i$ ($a_n \neq 0$) és $g(x) = \sum_{j=0}^m b_j x^j$ ($b_m \neq 0$). A szorzatpolinom definíciója szerint minden $k > n + m$ indexre az $i + j = k$ feltétel miatt vagy $i > n$ (ekkor $a_i = 0$), vagy $j > m$ (ekkor $b_j = 0$), így $c_k = \sum_{i+j=k} a_i b_j = 0$. Tehát $\deg(fg) \le n + m$. A $k = n + m$ fokú tag együtthatója egyetlen szorzatból áll: $c_{n+m} = a_n b_m$. Ezért $\deg(fg) = n + m \iff c_{n+m} \neq 0 \iff a_n b_m \neq 0$. $\blacksquare$

**2. Érdekesség — elsőfokú polinomnak lehet inverze $\mathbb{Z}_{10}[x]$-ben!**
Integritási tartomány felett egy elsőfokú polinomot bármilyen nem nulla polinommal megszorozva a fokszám legalább $1$ marad, így sosem kaphatjuk a $0$-adfokú $1$ konstans polinomot.
A $\mathbb{Z}_{10}[x]$ gyűrűben viszont vegyük az $f(x) = 5x + 1$ elsőfokú polinomot, és szorozzuk meg önmagával:
$$(5x + 1)(5x + 1) = 25x^2 + 10x + 1 \equiv 0x^2 + 0x + 1 = 1 \pmod{10}!$$
Tehát $\mathbb{Z}_{10}[x]$-ben az $5x + 1$ elsőfokú polinom **invertálható elem (egység)**, és az inverze önmaga! (Általános tétel: $R[x]$-ben az $a_0 + a_1 x + \dots + a_n x^n$ polinom pontosan akkor egység, ha $a_0 \in R^\times$ egység, az $a_1, \dots, a_n$ együtthatók pedig nilpotensek, azaz valamely hatványuk $0$; itt $5 \in \mathbb{Z}_{10}$ nem is nilpotens, csak $2 \cdot 5 = 0$ miatt $(5x+1)(5x-1) = 25x^2 - 1 \equiv 5x^2 - 1$, viszont $\mathbb{Z}_4[x]$-ben $(2x+1)^2 = 4x^2 + 4x + 1 \equiv 1 \pmod 4$, mert $2^2 \equiv 0 \pmod 4$ nilpotens!)
:::

---

## 4. feladat

Legyen $R$ egy kommutatív, egységelemes gyűrű. Igazoljuk, hogy az $R[x]$ polinomgyűrű pontosan akkor nullosztómentes, ha maga az $R$ gyűrű is nullosztómentes.

**Bizonyítás.**

A feladat egy ekvivalenciát fogalmaz meg, így mindkét irányt bizonyítanunk kell.

**1. Szükségesség ($\implies$):**
Tegyük fel, hogy az $R[x]$ polinomgyűrű nullosztómentes.
Az $R$ gyűrű azonosítható az $R[x]$ gyűrű nulladfokú (konstans) polinomjaiból és a nullapolinomból álló részgyűrűjével:
$$R \cong \{ c \in R[x] \mid c \text{ konstans polinom} \}.$$
Tegyük fel, hogy $a, b \in R$ elemekre $ab = 0$.
Tekintsük $a$-t és $b$-t mint konstans polinomokat: $f(x) = a \in R[x]$ és $g(x) = b \in R[x]$.
Ekkor a szorzatpolinom $(fg)(x) = ab = 0$, ami az $R[x]$ nullapolinomja.
Mivel $R[x]$ a feltétel szerint nullosztómentes, két polinom szorzata csak úgy lehet a nullapolinom, ha legalább az egyik tényező a nullapolinom:
$$f = 0 \quad \text{vagy} \quad g = 0 \implies a = 0 \quad \text{vagy} \quad b = 0.$$
Tehát az $R$ gyűrűben sincsenek nullosztók: $R$ nullosztómentes.

**2. Elégségesség ($\impliedby$):**
Tegyük fel, hogy az $R$ gyűrű nullosztómentes.
Legyenek $f, g \in R[x]$ nem nulla polinomok. Meg kell mutatnunk, hogy a szorzatuk sem lehet a nullapolinom ($fg \ne 0$).
Mivel $f \ne 0$ és $g \ne 0$, mindkettőnek létezik foka: legyen $\deg f = n \ge 0$ és $\deg g = m \ge 0$.
A polinomokat írjuk fel az együtthatóikkal:
$$f(x) = \sum_{i=0}^n a_i x^i, \quad a_n \ne 0, \qquad g(x) = \sum_{j=0}^m b_j x^j, \quad b_m \ne 0.$$
A két polinom szorzata:
$$fg(x) = \sum_{k=0}^{n+m} c_k x^k, \quad \text{ahol} \quad c_k = \sum_{i+j=k} a_i b_j.$$
A legmagasabb fokú tag, azaz $x^{n+m}$ együtthatója:
$$c_{n+m} = a_n b_m.$$
Mivel $R$ nullosztómentes, és $a_n \ne 0, b_m \ne 0$, ezért
$$a_n b_m \ne 0.$$
Ez azt jelenti, hogy az $fg$ polinomnak legalább egy együtthatója (nevezetesen $c_{n+m}$) nem nulla, így $fg \ne 0$, sőt $\deg(fg) = n + m$.
Tehát $R[x]$-ben nem létezik két nem nulla polinom, amelynek szorzata nulla, vagyis $R[x]$ nullosztómentes. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az $R[x]$ polinomgyűrű egységei integritási tartomány felett és többszörös polinomgyűrűk.**

**1. Tétel (Integritási tartomány feletti polinomgyűrű egységei):** *Ha $R$ integritási tartomány (kommutatív, egységelemes, nullosztómentes gyűrű), akkor az $R[x]$ polinomgyűrű is integritási tartomány, és az $R[x]$ gyűrű invertálható elemei (egységei) pontosan az $R$ alapgyűrű invertálható elemei (mint nulladfokú konstans polinomok):*
$$\big(R[x]\big)^\times = R^\times.$$
*Speciálisan, ha $K$ test, akkor $(K[x])^\times = K^\times = K \setminus \{0\}$ (a nem nulla konstans polinomok).*

**Bizonyítás:**
- *$\supseteq$ tartalmazás:* Ha $u \in R^\times$ invertálható $R$-ben ($u u^{-1} = 1$), akkor $u$ és $u^{-1}$ mint konstans polinomok $R[x]$-ben is egymás inverzei, tehát $R^\times \subseteq (R[x])^\times$.
- *$\subseteq$ tartalmazás:* Tegyük fel, hogy $f(x) \in (R[x])^\times$ invertálható polinom, azaz létezik olyan $g(x) \in R[x]$, amelyre:
  $$f(x) g(x) = 1.$$
  Mivel $1 \neq 0$, sem $f$, sem $g$ nem lehet a nullapolinom ($\deg f \ge 0$ és $\deg g \ge 0$). Mivel $R$ integritási tartomány, a 4. feladat bizonyítása szerint érvényes a fokszámtétel:
  $$\deg f + \deg g = \deg(f g) = \deg(1) = 0.$$
  Két nemnegatív egész szám ($\deg f \ge 0,\ \deg g \ge 0$) összege csak úgy lehet $0$, ha mindkettő $0$:
  $$\deg f = 0 \qquad \text{és} \qquad \deg g = 0.$$
  Tehát $f(x) = a_0 \in R$ és $g(x) = b_0 \in R$ konstans polinomok, amelyekre $a_0 b_0 = 1$, vagyis $f = a_0 \in R^\times$. $\blacksquare$

**2. Következmény többváltozós polinomgyűrűkre:**
A 4. feladat tételét indukcióval alkalmazva: ha $R$ integritási tartomány, akkor $R[x_1]$ is az, így $(R[x_1])[x_2] = R[x_1, x_2]$ is az, és általában az $n$-változós $R[x_1, x_2, \dots, x_n]$ polinomgyűrű is integritási tartomány!
:::

---

## 5. feladat

Bontsuk fel a $10(x^2 - 3)(x^2 + 4)$ polinomot $\mathbb{C}, \mathbb{R}, \mathbb{Q}$ és $\mathbb{Z}$ felett felbonthatatlanok (irreducibilisek) szorzatára.

**Megoldás.**

Jelöljük a vizsgált polinomot $P(x)$-szel:
$$P(x) = 10(x^2 - 3)(x^2 + 4).$$

**(a) $\mathbb{C}$ felett:**
$\mathbb{C}$ algebrailag zárt test, így $\mathbb{C}[x]$-ben a felbonthatatlan elemek pontosan az elsőfokú polinomok. A nemnulla konstansok a testben invertálhatók (egységek).
- Az $x^2 - 3 = 0$ egyenlet gyökei: $x = \pm \sqrt{3}$. Tehát $x^2 - 3 = (x - \sqrt{3})(x + \sqrt{3})$.
- Az $x^2 + 4 = 0$ egyenlet gyökei: $x = \pm 2i$. Tehát $x^2 + 4 = (x - 2i)(x + 2i)$.
A felbontás $\mathbb{C}$ felett:
$$P(x) = 10(x - \sqrt{3})(x + \sqrt{3})(x - 2i)(x + 2i).$$
(Minden tényező elsőfokú, így irreducibilis.)

**(b) $\mathbb{R}$ felett:**
$\mathbb{R}[x]$-ben a felbonthatatlan elemek:
1. az összes elsőfokú polinom,
2. a negatív diszkriminánsú ($D < 0$) másodfokú polinomok.
- $x^2 - 3 = (x - \sqrt{3})(x + \sqrt{3})$, mindkét tényező valós elsőfokú polinom ($\pm\sqrt{3} \in \mathbb{R}$).
- $x^2 + 4$ valós együtthatós másodfokú polinom, diszkriminánsa $D = 0^2 - 4 \cdot 1 \cdot 4 = -16 < 0$, nincsenek valós gyökei, így $\mathbb{R}$ felett irreducibilis.
- A $10 \in \mathbb{R}^\times$ invertálható konstans (egység).
A felbontás $\mathbb{R}$ felett:
$$P(x) = 10(x - \sqrt{3})(x + \sqrt{3})(x^2 + 4).$$

**(c) $\mathbb{Q}$ felett:**
$\mathbb{Q}$ felett a felbonthatatlan tényezők kereséséhez:
- Az $x^2 - 3$ másodfokú polinom gyökei $\pm\sqrt{3} \notin \mathbb{Q}$. Mivel másodfokú és nincs racionális gyöke (6. feladat), $x^2 - 3$ irreducibilis $\mathbb{Q}$ felett.
- Az $x^2 + 4$ másodfokú polinom gyökei $\pm 2i \notin \mathbb{Q}$. Nincs racionális gyöke, így $x^2 + 4$ is irreducibilis $\mathbb{Q}$ felett.
- A $10 \in \mathbb{Q}^\times$ invertálható skalár (egység).
A felbontás $\mathbb{Q}$ felett:
$$P(x) = 10(x^2 - 3)(x^2 + 4).$$

**(d) $\mathbb{Z}$ felett:**
A $\mathbb{Z}$ gyűrű **nem test**, az egységei csupán az $\{1, -1\}$ számok. Ezért $\mathbb{Z}[x]$-ben az egész együtthatós konstansokat is fel kell bontani $\mathbb{Z}$-beli irreducibilis elemek (prímszámok) szorzatára:
$$10 = 2 \cdot 5.$$
A polinomtényezőkre:
- $x^2 - 3$ és $x^2 + 4$ főegyütthatója 1, együtthatóik relatív prímek (primitív polinomok).
- Mivel primitívek és $\mathbb{Q}$ felett irreducibilisek, a Gauss-lemma következményeként irreducibilisek a $\mathbb{Z}[x]$ gyűrűben is.
A felbontás $\mathbb{Z}$ felett (felbonthatatlan egész számok és primitív irreducibilis polinomok szorzata):
$$P(x) = 2 \cdot 5 \cdot (x^2 - 3)(x^2 + 4).$$
(A felbontás tényezői a $2, 5 \in \mathbb{Z}[x]$ nulladfokú, valamint az $x^2 - 3, x^2 + 4 \in \mathbb{Z}[x]$ másodfokú irreducibilis elemek; egységszerestől, azaz előjeltől eltekintve egyértelműen.)

::: elmelet
**Elméleti háttér és bizonyítás — irreducibilis polinomok $\mathbb{C}[x]$-ben, $\mathbb{R}[x]$-ben, $\mathbb{Q}[x]$-ben és $\mathbb{Z}[x]$-ben.**

**1. Definíció (Irreducibilis / felbonthatatlan elem):** Egy $R$ integritási tartományban egy nem nulla és nem egység $p \in R \setminus (\{0\} \cup R^\times)$ elemet **irreducibilisnek (felbonthatatlannak)** nevezünk, ha bármely $p = a b$ ($a, b \in R$) felbontásban $a \in R^\times$ vagy $b \in R^\times$ (azaz nem írható fel két nem-egység szorzataként).
- Test ($K = \mathbb{C}, \mathbb{R}, \mathbb{Q}$) feletti $K[x]$ polinomgyűrűben az egységek pontosan a nem nulla konstansok ($K^\times$), így egy $f \in K[x]$ polinom pontosan akkor irreducibilis, ha $\deg f \ge 1$, és nem bontható fel két nála alacsonyabb, de legalább elsőfokú $K[x]$-beli polinom szorzatára. (A $10$ konstans tehát $\mathbb{C}[x], \mathbb{R}[x], \mathbb{Q}[x]$-ben **egység**, nem irreducibilis tényező!)
- $\mathbb{Z}[x]$-ben viszont az egységek csak $\{1, -1\}$, így a konstans $10 = 2 \cdot 5$ számot is fel kell bontani a $\mathbb{Z}$-beli irreducibilis elemekre ($2$ és $5$ prímszámokra)!

**2. Tétel (Irreducibilis polinomok $\mathbb{C}[x]$-ben és $\mathbb{R}[x]$-ben):**
1. *$\mathbb{C}[x]$-ben az irreducibilis polinomok pontosan az **elsőfokú** polinomok.*
   *Bizonyítás:* Az **algebra alaptétele** (Gauss) szerint minden $\deg f \ge 1$ komplex együtthatós polinomnak van komplex $z_1 \in \mathbb{C}$ gyöke, így a Bézout-tétel szerint $(x - z_1) \mid f(x)$. Ha $\deg f \ge 2$, akkor $f(x) = (x - z_1) g(x)$ két legalább elsőfokú polinom szorzata, tehát reducibilis.
2. *$\mathbb{R}[x]$-ben az irreducibilis polinomok pontosan az **elsőfokú** polinomok, valamint a **negatív diszkriminánsú ($b^2 - 4ac < 0$) másodfokú** polinomok.*
   *Bizonyítás:* Legyen $f(x) \in \mathbb{R}[x]$ egy $\deg f \ge 2$ valós együtthatós polinom. Az algebra alaptétele szerint $f$-nek van egy $z \in \mathbb{C}$ komplex gyöke: $f(z) = 0$.
   - Ha $z \in \mathbb{R}$ valós, akkor $(x - z) \in \mathbb{R}[x]$ valós elsőfokú osztója $f$-nek.
   - Ha $z = u + vi \in \mathbb{C} \setminus \mathbb{R}$ ($v \neq 0$) nem valós, akkor mivel $f$ együtthatói valósak ($\overline{a_k} = a_k$), a konjugált is gyöke $f$-nek:
     $$f(\overline{z}) = \sum a_k (\overline{z})^k = \overline{\sum a_k z^k} = \overline{f(z)} = \overline{0} = 0.$$
     Mivel $z \neq \overline{z}$, a $\mathbb{C}[x]$-beli felbontásban $(x - z)$ és $(x - \overline{z})$ is osztója $f$-nek, így a szorzatuk is osztója $f(x)$-nek:
     $$q(x) = (x - z)(x - \overline{z}) = x^2 - (z + \overline{z})x + z\overline{z} = x^2 - 2u x + (u^2 + v^2) \in \mathbb{R}[x]!$$
     Ez a $q(x)$ egy **valós együtthatós**, negatív diszkriminánsú ($D = 4u^2 - 4(u^2 + v^2) = -4v^2 < 0$) másodfokú polinom, amely osztja $f(x)$-et $\mathbb{R}[x]$-ben! Ezért egy $\mathbb{R}[x]$-beli polinom sem lehet irreducibilis, ha a foka $\ge 3$. $\blacksquare$
:::

---

## 6. feladat

Legyen $K$ egy test, és $f \in K[x]$ egy másod- vagy harmadfokú polinom. Bizonyítsuk be, hogy $f$ pontosan akkor irreducibilis $K$ felett, ha nincs gyöke a $K$ testben. Mutassunk példát arra, hogy negyedfokú polinomokra ez az állítás már nem feltétlenül igaz.

**Bizonyítás.**

Legyen $\deg f \in \{2, 3\}$. Az állítás két irányát külön látjuk be:

**1. Ha $f$-nek van gyöke $K$-ban, akkor felbontható (nem irreducibilis):**
Tegyük fel, hogy létezik olyan $c \in K$, amelyre $f(c) = 0$.
A gyöktényező kiemelhetőségének tétele (Bézout tétele) szerint létezik olyan $g \in K[x]$ polinom, hogy
$$f(x) = (x - c)g(x).$$
Mivel $K$ test, a fokszámtétel szerint:
$$\deg f = \deg(x - c) + \deg g = 1 + \deg g \implies \deg g = \deg f - 1.$$
Mivel $\deg f \in \{2, 3\}$, a $g$ polinom foka $\deg g \in \{1, 2\}$.
Mivel mindkét tényező ($x - c$ és $g$) foka legalább 1, egyikük sem invertálható $K[x]$-ben (a test feletti polinomgyűrű egységei pontosan a nem nulla konstansok, $K^\times$).
Ezért $f$ felbomlik két alacsonyabb fokú, nem egység polinom szorzatára, tehát **$f$ felbontható (nem irreducibilis)** $K$ felett.
Kontrapozícióval: ha $f$ irreducibilis $K$ felett, akkor nincs gyöke $K$-ban.

**2. Ha $f$ felbontható, akkor van gyöke $K$-ban:**
Tegyük fel, hogy $f$ nem irreducibilis $K$ felett. Ekkor léteznek olyan $g, h \in K[x]$ nem konstans polinomok, hogy
$$f(x) = g(x)h(x), \quad \text{ahol} \quad \deg g \ge 1, \ \deg h \ge 1.$$
A fokszámok összege:
$$\deg g + \deg h = \deg f \in \{2, 3\}.$$
- Ha $\deg f = 2$, akkor $\deg g + \deg h = 2 \implies \deg g = 1$ és $\deg h = 1$.
- Ha $\deg f = 3$, akkor $\deg g + \deg h = 3 \implies$ a felbontásban az egyik tényező foka 1, a másiké 2.
Mindkét esetben a tényezők között **biztosan szerepel legalább egy elsőfokú polinom**.
Legyen ez mondjuk $g(x) = ax + b$, ahol $a, b \in K$ és $a \ne 0$.
Mivel $K$ test, az $a \ne 0$ elemnek létezik $a^{-1} \in K$ inverze. Ekkor a
$$c = -a^{-1}b \in K$$
elem a $g$ polinom gyöke: $g(c) = a(-a^{-1}b) + b = -b + b = 0$.
Ekkor $f(c) = g(c)h(c) = 0 \cdot h(c) = 0$, tehát $c \in K$ az $f$ polinomnak is gyöke.
Kontrapozícióval: ha $f$-nek nincs gyöke $K$-ban, akkor $f$ irreducibilis. $\blacksquare$

**(b) Negyedfokú ellenpélda:**

Tekintsük a következő negyedfokú polinomot a valós számok $\mathbb{R}$ teste felett:
$$f(x) = (x^2 + 1)^2 = x^4 + 2x^2 + 1 \in \mathbb{R}[x].$$
- **Nincs valós gyöke:** Minden $x \in \mathbb{R}$ esetén $x^2 \ge 0$, így $x^2 + 1 \ge 1$, tehát $f(x) = (x^2 + 1)^2 \ge 1 > 0$. Nincs olyan $c \in \mathbb{R}$, amelyre $f(c) = 0$.
- **Mégsem irreducibilis:** Maga a konstrukció mutatja, hogy $f(x) = (x^2 + 1)(x^2 + 1)$ két másodfokú valós polinom szorzata, ahol egyik tényező sem egység $\mathbb{R}[x]$-ben. Tehát $f$ felbontható $\mathbb{R}$ felett.

Ugyanez a példa $\mathbb{Q}$ felett is működik, vagy vehetjük $\mathbb{Q}$ felett az
$$f(x) = (x^2 - 2)(x^2 - 3) = x^4 - 5x^2 + 6 \in \mathbb{Q}[x]$$
polinomot, amelynek gyökei $\pm\sqrt{2}, \pm\sqrt{3} \notin \mathbb{Q}$, tehát nincs racionális gyöke, mégis két másodfokú racionális polinom szorzata.

::: elmelet
**Elméleti háttér és bizonyítás — a Bézout-tétel (gyöktényező kiemelése) és a racionális gyökök tétele.**

**1. Tétel (Bézout-tétel):** *Legyen $R$ kommutatív, egységelemes gyűrű, $f(x) \in R[x]$ és $c \in R$. Ekkor $f(x)$-et az $(x - c)$ normált elsőfokú polinommal maradékosan elosztva a maradék éppen az $f(c)$ helyettesítési érték. Következésképpen:*
$$(x - c) \mid f(x) \text{ az } R[x] \text{ gyűrűben} \quad \Longleftrightarrow \quad f(c) = 0.$$

**Bizonyítás:**
Mivel az $x - c$ osztó főegyütthatója $1 \in R^\times$ (egység!), a maradékos osztás bármely kommutatív, egységelemes gyűrű felett elvégezhető: létezik $q(x) \in R[x]$ és egy $\deg r < \deg(x - c) = 1$ fokú, tehát **konstans** $r \in R$ maradék, amelyre:
$$f(x) = (x - c) q(x) + r.$$
Helyettesítsük be ebbe a polinomazonosságba az $x = c$ elemet (a behelyettesítési homomorfizmus szorzás- és összeadástartó):
$$f(c) = (c - c) q(c) + r = 0 \cdot q(c) + r = r.$$
Tehát $f(x) = (x - c) q(x) + f(c)$, amiből $(x - c) \mid f(x) \iff r = 0 \iff f(c) = 0$. $\blacksquare$
*(Alternatív bizonyítás maradékos osztás nélkül: $f(x) - f(c) = \sum_{k=1}^n a_k (x^k - c^k) = (x - c) \sum_{k=1}^n a_k (x^{k-1} + x^{k-2}c + \dots + c^{k-1})$, így $f(x) - f(c)$ mindig osztható $(x - c)$-vel!)*

**2. Tétel (Racionális gyökök tétele — hogyan ellenőrizzük, hogy egy másod- vagy harmadfokú polinomnak van-e gyöke $\mathbb{Q}$-ban?):**
*Ha az $f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \in \mathbb{Z}[x]$ egész együtthatós polinomnak gyöke az $x = \frac{u}{v} \in \mathbb{Q}$ racionális szám, ahol $u, v \in \mathbb{Z}$, $v \neq 0$ és $\operatorname{lnko}(u, v) = 1$, akkor:*
$$u \mid a_0 \qquad (\text{a számláló osztja a konstans tagot}) \qquad \text{és} \qquad v \mid a_n \qquad (\text{a nevező osztja a főegyütthatót}).$$
*Bizonyítás:* Behelyettesítve $x = \frac{u}{v}$-t és beszorozva $v^n$-nel:
$$a_n u^n + a_{n-1} u^{n-1} v + \dots + a_1 u v^{n-1} + a_0 v^n = 0.$$
- Átrendezve: $a_0 v^n = -u(a_n u^{n-1} + \dots + a_1 v^{n-1})$, tehát $u \mid a_0 v^n$. Mivel $\operatorname{lnko}(u, v) = 1 \implies \operatorname{lnko}(u, v^n) = 1$, ebből $u \mid a_0$.
- Hasonlóan: $a_n u^n = -v(a_{n-1} u^{n-1} + \dots + a_0 v^{n-1})$, tehát $v \mid a_n u^n$, és $\operatorname{lnko}(v, u^n) = 1$ miatt $v \mid a_n$. $\blacksquare$
:::

---

## 7. feladat

Hány olyan $f$ legfeljebb harmadfokú polinom van $\mathbb{Z}_3[x]$-ben, amely minden $c \in \mathbb{Z}_3$ esetén $f(c) = c$?

**Megoldás.**

A $\mathbb{Z}_3 = \{0, 1, 2\}$ három elemű test felett keresünk olyan $f(x) \in \mathbb{Z}_3[x]$ polinomokat, amelyekre $\deg f \le 3$, és
$$f(0) = 0, \qquad f(1) = 1, \qquad f(2) = 2.$$
Tekintsük a
$$g(x) = f(x) - x$$
polinomot. Mivel $\deg f \le 3$, a $g(x)$ fokszáma is legfeljebb 3 ($\deg g \le 3$).
A feltétel pontosan azt jelenti, hogy a $\mathbb{Z}_3$ test minden eleme gyöke a $g(x)$ polinomnak:
$$g(0) = f(0) - 0 = 0, \qquad g(1) = f(1) - 1 = 0, \qquad g(2) = f(2) - 2 = 0.$$
Mivel $\mathbb{Z}_3$ test, a gyöktényezők kiemelésének tétele szerint $g(x)$ osztható a különböző gyökökhöz tartozó gyöktényezők szorzatával:
$$(x - 0)(x - 1)(x - 2) \mid g(x).$$
Végezzük el a beszorzást $\mathbb{Z}_3$-ban (ahol $-2 \equiv 1$):
$$(x - 0)(x - 1)(x - 2) = x(x - 1)(x + 1) = x(x^2 - 1) = x^3 - x.$$
(Ez összhangban van a kis Fermat-tétellel is: minden $c \in \mathbb{Z}_3$-ra $c^3 \equiv c \pmod 3$, azaz $c^3 - c = 0$.)

Tehát az $(x^3 - x)$ harmadfokú polinom osztója a legfeljebb harmadfokú $g(x)$ polinomnak.
Ezért $g(x)$ csak az $(x^3 - x)$ konstansszorosa lehet:
$$g(x) = k \cdot (x^3 - x), \qquad \text{ahol } k \in \mathbb{Z}_3.$$
Ebből $f(x)$ kifejezhető:
$$f(x) = x + g(x) = x + k(x^3 - x) = k x^3 + (1 - k)x.$$
Mivel a $\mathbb{Z}_3$ testnek pontosan 3 eleme van, a $k \in \{0, 1, 2\}$ paraméternek 3 lehetséges értéke van, és mind a háromhoz különböző, legfeljebb harmadfokú polinom tartozik:

1. $k = 0$:
   $$f_1(x) = x$$
2. $k = 1$:
   $$f_2(x) = x^3$$
3. $k = 2$:
   $$f_3(x) = 2x^3 + (1 - 2)x = 2x^3 - x \equiv 2x^3 + 2x \pmod 3.$$

*Ellenőrzés behelyettesítéssel:*
- $f_1(c) = c$ nyilvánvalóan teljesül minden $c$-re.
- $f_2(0) = 0$, $f_2(1) = 1^3 = 1$, $f_2(2) = 2^3 = 8 \equiv 2 \pmod 3$.
- $f_3(0) = 0$, $f_3(1) = 2(1) + 2(1) = 4 \equiv 1 \pmod 3$, $f_3(2) = 2(8) + 2(2) = 16 + 4 = 20 \equiv 2 \pmod 3$.

Tehát **pontosan 3** ilyen polinom létezik.

::: elmelet
**Elméleti háttér és bizonyítás — formális polinomok és polinomfüggvények véges, illetve végtelen testek felett.**

Egy $K$ test feletti $f(x) = \sum_{i=0}^n a_i x^i \in K[x]$ **formális polinom** együtthatóinak $(a_0, a_1, \dots, a_n)$ sorozatával van definiálva: két formális polinom akkor és csak akkor egyenlő, ha minden azonos fokú együtthatójuk megegyezik. Ezzel szemben az $f$ által indukált $\tilde{f} \colon K \to K$, $c \mapsto f(c)$ leképezést **polinomfüggvénynek** nevezzük.

**1. Tétel (Végtelen test / integritási tartomány felett):** *Ha $K$ **végtelen** test (pl. $\mathbb{Q}, \mathbb{R}, \mathbb{C}$), akkor két polinom pontosan akkor indukálja ugyanazt a függvényt ($\forall c \in K : f(c) = g(c)$), ha formális polinomként is azonosak ($f = g$).*
*Bizonyítás:* Ha $f(c) = g(c)$ minden $c \in K$-ra, akkor a $h(x) = f(x) - g(x)$ polinomnak a végtelen $K$ test minden eleme gyöke. Egy $n \ge 0$ fokú nem nulla polinomnak azonban egy testben legfeljebb $n$ (véges sok!) gyöke lehet, így $h(x)$ csakis a nullapolinom lehet, tehát $f = g$. $\blacksquare$

**2. Tétel (Véges $\mathbb{Z}_p$ test felett):** *Legyen $p$ prímszám. Ekkor a $\mathbb{Z}_p$ test felett:*
1. *Két polinom, $f, g \in \mathbb{Z}_p[x]$ pontosan akkor indukálja ugyanazt a $\mathbb{Z}_p \to \mathbb{Z}_p$ függvényt ($\forall c \in \mathbb{Z}_p : f(c) = g(c)$), ha:*
   $$(x^p - x) \mid \big(f(x) - g(x)\big) \qquad \text{a } \mathbb{Z}_p[x] \text{ gyűrűben}.$$
2. *Minden $\phi \colon \mathbb{Z}_p \to \mathbb{Z}_p$ függvény (összesen $p^p$ darab) előáll **pontosan egy** legfeljebb $(p - 1)$-edfokú polinomfüggvényként!*

*Bizonyítás:*
1. A kis Fermat-tétel szerint a $\mathbb{Z}_p = \{0, 1, \dots, p-1\}$ test mind a $p$ darab eleme gyöke az $x^p - x$ polinomnak, így a Bézout-tétel többszöri alkalmazásával:
   $$x^p - x = x(x - 1)(x - 2)\cdots(x - (p - 1)) \quad \text{a } \mathbb{Z}_p[x] \text{ gyűrűben}.$$
   Egy $h(x) = f(x) - g(x)$ polinomnak pontosan akkor gyöke minden $c \in \mathbb{Z}_p$, ha mind a $p$ darab páronként relatív prím $(x - c)$ elsőfokú tényező osztja $h(x)$-et, ami pontosan akkor teljesül, ha a szorzatuk, $x^p - x$ osztja $h(x)$-et.
2. Bármely $f(x) \in \mathbb{Z}_p[x]$ polinomot elosztva maradékosan a $p$-edfokú $(x^p - x)$ polinommal: $f(x) = (x^p - x)q(x) + r(x)$, ahol $\deg r \le p - 1$, és minden $c \in \mathbb{Z}_p$-re $f(c) = 0 \cdot q(c) + r(c) = r(c)$. Mivel a legfeljebb $(p-1)$-edfokú polinomok száma $p^p$ (mind a $p$ együttható $p$-féle lehet), és különböző $\le (p-1)$-edfokú polinomok különbsége nem lehet osztható a $p$-edfokú $(x^p - x)$-szel, ez a $p^p$ darab polinom bijektív módon megadja az összes $\mathbb{Z}_p \to \mathbb{Z}_p$ függvényt! $\blacksquare$
:::

---

## 8. feladat

Legyen $R$ gyűrű, $r, s \in R$, és $m, n$ egész számok. Igazoljuk az alábbiakat:

(1) $(-n)r$ az $nr$ ellentettje,

(2) $mr + nr = (m + n)r$,

(3) $n(mr) = (nm)r$,

(4) $n(r + s) = nr + ns$,

(5) $n(rs) = (nr)s = r(ns)$.

**Bizonyítás.**

*Definíció:* Egy gyűrű elemének egész számmal való szorzását az $\langle R, + \rangle$ additív csoportban értelmezzük:
- $0 \cdot r = 0_R$ (ahol $0_R$ az $R$ nulleleme),
- ha $n > 0$, akkor $nr = \underbrace{r + r + \dots + r}_{n \text{ db}}$,
- ha $n < 0$, akkor $nr = -((-n)r) = \underbrace{(-r) + (-r) + \dots + (-r)}_{|n| \text{ db}}$.

**(1) $(-n)r$ az $nr$ ellentettje, azaz $(-n)r = -(nr)$:**

- Ha $n = 0$: $(-0)r = 0r = 0_R$, és $-(0r) = -0_R = 0_R$.
- Ha $n > 0$: a definíció szerint $(-n)r = -(nr)$.
- Ha $n < 0$: legyen $n = -k$, ahol $k > 0$. Ekkor $-n = k > 0$.
  A definíció szerint $nr = (-k)r = -(kr)$, így az ellentettjének ellentettje:
  $$-(nr) = -(-(kr)) = kr = (-n)r.$$
Tehát minden $n \in \mathbb{Z}$ esetén $(-n)r = -(nr)$.

**(2) $mr + nr = (m + n)r$:**

Az $\langle R, + \rangle$ Abel-csoport, az összeadás kommutatív és asszociatív.
- Ha $m, n \ge 0$: $m$ darab $r$ és $n$ darab $r$ összege az asszociativitás miatt $(m + n)$ darab $r$ összege, ami $(m + n)r$.
- Ha $m, n \le 0$: legyen $m = -k, n = -\ell$ ($k, \ell \ge 0$). Ekkor
  $$mr + nr = -(kr) + (-(\ell r)) = -((k + \ell)r) = (-(k + \ell))r = (m + n)r.$$
- Ha különböző előjelűek, tegyük fel, hogy $m \ge 0$ és $n = -k \le 0$.
  - Ha $m \ge k$: az $m$ darab $r$-ből levonva $k$ darab $r$-et, a kommutativitás és az $r + (-r) = 0_R$ miatt $m - k$ darab $r$ marad:
    $$mr + nr = mr - kr = (m - k)r = (m + n)r.$$
  - Ha $m < k$: hasonlóan $-(k - m)r = (m - k)r = (m + n)r$.
Az azonosság tehát minden $m, n \in \mathbb{Z}$ esetén érvényes.

**(3) $n(mr) = (nm)r$:**

- Ha $n \ge 0$, bizonyítsunk $n$ szerinti teljes indukcióval:
  - Bázis: $n = 0$: $0(mr) = 0_R = (0 \cdot m)r$.
  - Indukciós lépés: tegyük fel, hogy $n(mr) = (nm)r$. Ekkor a (2) azonosság felhasználásával:
    $$(n + 1)(mr) = n(mr) + mr = (nm)r + 1(mr) = (nm + m)r = ((n + 1)m)r.$$
- Ha $n < 0$, legyen $n = -k$ ($k > 0$). Az (1) pont és az előző eset alapján:
  $$n(mr) = (-k)(mr) = -(k(mr)) = -((km)r) = (-(km))r = ((-k)m)r = (nm)r.$$
Így az állítás minden $n \in \mathbb{Z}$-re igaz.

**(4) $n(r + s) = nr + ns$:**

- Ha $n = 0$: $0(r + s) = 0_R = 0r + 0s$.
- Ha $n > 0$, indukció $n$-re:
  - $n = 1$: $1(r + s) = r + s = 1r + 1s$.
  - Lépés: $(n + 1)(r + s) = n(r + s) + (r + s) = (nr + ns) + (r + s)$.
    Mivel $\langle R, + \rangle$ Abel-csoport, a tagok átrendezhetők:
    $$(nr + r) + (ns + s) = (n + 1)r + (n + 1)s.$$
- Ha $n < 0$, legyen $n = -k$ ($k > 0$). Felhasználva az (1) pontot és az Abel-csoportbeli $-(a + b) = -a - b$ azonosságot:
  $$n(r + s) = -(k(r + s)) = -(kr + ks) = -(kr) + (-(ks)) = nr + ns.$$

**(5) $n(rs) = (nr)s = r(ns)$:**

- Ha $n = 0$: $0(rs) = 0_R$. Másrészt $(0r)s = 0_R \cdot s = 0_R$ és $r(0s) = r \cdot 0_R = 0_R$ (a gyűrűben a nullával való szorzás mindig nullát ad).
- Ha $n > 0$, indukció $n$-re:
  - $n = 1$: $1(rs) = rs = (1r)s = r(1s)$.
  - Lépés: tegyük fel, hogy $n(rs) = (nr)s = r(ns)$. Ekkor:
    $$(n + 1)(rs) = n(rs) + rs = (nr)s + rs = (nr + r)s = ((n + 1)r)s,$$
    ahol felhasználtuk a gyűrűbeli jobboldali disztributivitást.
    Hasonlóan a baloldali disztributivitással:
    $$(n + 1)(rs) = n(rs) + rs = r(ns) + rs = r(ns + s) = r((n + 1)s).$$
- Ha $n < 0$, legyen $n = -k$ ($k > 0$). Bármely gyűrűben $(-a)b = -(ab) = a(-b)$. Így:
  $$n(rs) = -(k(rs)) = -((kr)s) = (-(kr))s = (nr)s,$$
  és
  $$n(rs) = -(k(rs)) = -(r(ks)) = r(-(ks)) = r(ns).$$
Ezzel mind az öt azonosságot igazoltuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — elemi azonosságok gyűrűkben ($0 \cdot r = 0$, előjelszabályok) és a gyűrű karakterisztikája.**

A 8. feladat megoldásában felhasználtuk a gyűrűaxiómák két alapvető következményét ($0_R \cdot r = 0_R$ és $(-a)b = -(ab) = a(-b)$). Íme a szigorú bizonyításuk pusztán a gyűrűaxiómákból:

**1. Tétel (Nullával való szorzás és az előjelszabályok bármely $R$ gyűrűben):** *Minden $a, b \in R$ esetén:*
1. $0_R \cdot a = a \cdot 0_R = 0_R$;
2. $(-a)b = a(-b) = -(ab)$;
3. $(-a)(-b) = ab$.

**Bizonyítás:**
1. A nullelem definíciója szerint $0_R + 0_R = 0_R$. Szorozzuk meg jobbról $a$-val, és használjuk a disztributivitást:
   $$0_R \cdot a = (0_R + 0_R) \cdot a = 0_R \cdot a + 0_R \cdot a.$$
   Adjuk hozzá mindkét oldalhoz a $(0_R \cdot a)$ elem additív inverzét, $-(0_R \cdot a)$-t:
   $$0_R = 0_R \cdot a + 0_R = 0_R \cdot a.$$
   (Az $a \cdot 0_R = 0_R$ bal oldali disztributivitással pontosan ugyanígy adódik.)
2. Annak igazolásához, hogy $(-a)b$ az $ab$ elem additív inverze (ellentettje), azaz $(-a)b = -(ab)$, elég megmutatni, hogy összegük $0_R$:
   $$ab + (-a)b = \big(a + (-a)\big)b = 0_R \cdot b = 0_R.$$
   Az additív inverz egyértelműsége miatt $(-a)b = -(ab)$. Ugyanígy $ab + a(-b) = a(b + (-b)) = a \cdot 0_R = 0_R \implies a(-b) = -(ab)$.
3. A 2. pontot kétszer alkalmazva: $(-a)(-b) = -\big(a(-b)\big) = -\big(-(ab)\big) = ab$. $\blacksquare$

**2. A 8. feladat algebrai jelentése és a gyűrű karakterisztikája:**
A 8. feladat öt azonossága azt fejezi ki, hogy bármely $R$ gyűrű természetes módon **$\mathbb{Z}$-modulus** (az egész számokkal való skalárszorzás teljesíti a vektortérszerű axiómákat). Ha $R$ egységelemes ($1_R \in R$), akkor minden $r \in R$ és $n \in \mathbb{Z}$ esetén $n r = (n \cdot 1_R) \cdot r$, és a $\phi \colon \mathbb{Z} \to R$, $n \mapsto n \cdot 1_R$ leképezés gyűrűhomomorfizmus. A legkisebb olyan $m \ge 1$ pozitív egész számot, amelyre $m \cdot 1_R = 0_R$, a gyűrű **karakterisztikájának** ($\operatorname{char} R$) nevezzük (ha nincs ilyen pozitív egész, akkor $\operatorname{char} R = 0$). Integritási tartomány (és így minden test) karakterisztikája mindig $0$ vagy egy $p$ prímszám!
:::

---

## 9. feladat

Legyen $\mathcal{A}$ a számelméleti függvények halmaza, azaz az $f \colon \mathbb{N}^+ \to \mathbb{C}$ függvényeké. Definiáljuk ezen a halmazon az összeadást tagonként, a szorzást pedig a Dirichlet-konvolúcióval:
$$(f * g)(n) = \sum_{d \mid n} f(d)g\left(\frac{n}{d}\right).$$
Bizonyítsuk be, hogy az $(\mathcal{A}, +, *)$ egy kommutatív, egységelemes gyűrű. Mi lesz a szorzásra vonatkozó egységelem?

**Bizonyítás.**

**(a) $(\mathcal{A}, +)$ Abel-csoport:**
- *Zártság:* Tetszőleges $f, g \in \mathcal{A}$ esetén $(f + g)(n) = f(n) + g(n) \in \mathbb{C}$ minden $n \in \mathbb{N}^+$-ra, így $f + g \in \mathcal{A}$.
- *Asszociativitás és kommutativitás:* Közvetlenül a komplex számok összeadásának asszociativitásából és kommutativitásából adódik tagonként:
  $$((f + g) + h)(n) = (f(n) + g(n)) + h(n) = f(n) + (g(n) + h(n)) = (f + (g + h))(n),$$
  $$(f + g)(n) = f(n) + g(n) = g(n) + f(n) = (g + f)(n).$$
- *Nullelem:* Az azonosan nulla függvény: $\mathbf{0}(n) = 0$ minden $n \in \mathbb{N}^+$ esetén. Ekkor $(f + \mathbf{0})(n) = f(n) + 0 = f(n)$.
- *Additív inverz:* A $(-f)(n) = -f(n)$ függvény, amelyre $(f + (-f))(n) = f(n) - f(n) = 0 = \mathbf{0}(n)$.

**(b) A szorzás ($*$) kommutatív:**
Amikor $d$ végigfut $n$ összes pozitív osztóján, a $d' = \frac{n}{d}$ hányados szintén $n$ összes pozitív osztóján fut végig (fordított sorrendben). Így:
$$(f * g)(n) = \sum_{d \mid n} f(d)g\left(\frac{n}{d}\right) = \sum_{d' \mid n} f\left(\frac{n}{d'}\right)g(d') = \sum_{d' \mid n} g(d')f\left(\frac{n}{d'}\right) = (g * f)(n).$$
Tehát $f * g = g * f$.

**(c) A szorzás ($*$) asszociatív:**
Írjuk fel a konvolúciót az $ab = n$ alakú rendezett számpárokra vett összegként:
$$((f * g) * h)(n) = \sum_{ab = n} (f * g)(a) h(b) = \sum_{ab = n} \left( \sum_{cd = a} f(c)g(d) \right) h(b) = \sum_{cdb = n} f(c)g(d)h(b).$$
Hasonlóan:
$$(f * (g * h))(n) = \sum_{cd = n} f(c)(g * h)(d) = \sum_{cd = n} f(c)\left( \sum_{ab = d} g(a)h(b) \right) = \sum_{cab = n} f(c)g(a)h(b).$$
A két összeg teljesen megegyezik: mindkettő az $n$ szám összes olyan $(a, b, c)$ pozitív egészekből álló rendezett számhármasára összegzi az $f(a)g(b)h(c)$ szorzatot, amelyre $abc = n$.
Tehát $((f * g) * h) = (f * (g * h))$.

**(d) Disztributivitás:**
Mivel $*$ kommutatív, elegendő a bal oldali disztributivitást igazolni:
$$(f * (g + h))(n) = \sum_{d \mid n} f(d)(g + h)\left(\frac{n}{d}\right) = \sum_{d \mid n} f(d)\left( g\left(\frac{n}{d}\right) + h\left(\frac{n}{d}\right) \right)$$
$$= \sum_{d \mid n} f(d)g\left(\frac{n}{d}\right) + \sum_{d \mid n} f(d)h\left(\frac{n}{d}\right) = (f * g)(n) + (f * h)(n).$$
Tehát $f * (g + h) = f * g + f * h$.

**(e) A szorzásra vonatkozó egységelem:**
Olyan $\varepsilon \in \mathcal{A}$ függvényt keresünk, amelyre minden $f \in \mathcal{A}$ és minden $n \in \mathbb{N}^+$ esetén $(f * \varepsilon)(n) = f(n)$.
Definiáljuk az $\varepsilon$ függvényt a következőképpen:
$$\varepsilon(n) = \begin{cases} 1, & \text{ha } n = 1, \\ 0, & \text{ha } n > 1. \end{cases}$$
Számítsuk ki a konvolúciót tetszőleges $f$-re:
$$(f * \varepsilon)(n) = \sum_{d \mid n} f(d)\varepsilon\left(\frac{n}{d}\right).$$
A szummában az $\varepsilon\left(\frac{n}{d}\right)$ tényező pontosan akkor nem nulla (értéke 1), ha $\frac{n}{d} = 1$, azaz $d = n$. Minden más $d < n$ osztóra $\frac{n}{d} > 1$, így $\varepsilon\left(\frac{n}{d}\right) = 0$.
Ezért az összeg egyetlen tagra redukálódik:
$$(f * \varepsilon)(n) = f(n)\varepsilon(1) = f(n) \cdot 1 = f(n).$$
Mivel a szorzás kommutatív, $(\varepsilon * f)(n) = f(n)$ is automatikusan teljesül.
Tehát $\varepsilon$ a szorzás kétoldali egységeleme.

Mindezek alapján $(\mathcal{A}, +, *)$ **kommutatív, egységelemes gyűrű** (amelyet a szakirodalomban Dirichlet-gyűrűnek is neveznek), és szorzási egységeleme az $\varepsilon(n) = \begin{cases} 1, & n = 1 \\ 0, & n > 1 \end{cases}$ függvény. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a Dirichlet-gyűrű $(\mathcal{A}, +, *)$ mélyebb szerkezete: invertálható elemek és nullosztómentesség.**

**1. Tétel (A Dirichlet-gyűrű egységcsoportja):** *Egy $f \in \mathcal{A}$ számelméleti függvénynek **pontosan akkor** létezik Dirichlet-konvolúciós inverze (azaz olyan $g = f^{-1} \in \mathcal{A}$, amelyre $f * g = \varepsilon$), ha:*
$$f(1) \neq 0.$$

**Bizonyítás:**
- *Szükségesség ($\implies$):* Ha $f * g = \varepsilon$, akkor az $n = 1$ helyen $(f * g)(1) = f(1)g(1) = \varepsilon(1) = 1$, tehát $f(1) \neq 0$ és $g(1) = \frac{1}{f(1)}$.
- *Elégségesség ($\impliedby$):* Tegyük fel, hogy $f(1) \neq 0$. Az $n$ szerinti erős teljes indukcióval (rekurzívan) definiáljuk és egyértelműen meghatározzuk $g(n)$ értékeit:
  - $n = 1$-re: legyen $g(1) = \frac{1}{f(1)}$. Ekkor $(f * g)(1) = f(1)g(1) = 1 = \varepsilon(1)$.
  - $n > 1$-re: tegyük fel, hogy minden $1 \le d < n$ értékre (így különösen $n$ minden $d < n$ valódi osztójára) már meghatároztuk $g(d)$-t. Az $(f * g)(n) = \varepsilon(n) = 0$ egyenletben válasszuk külön a $d = n$ tagot:
    $$0 = \sum_{d \mid n} f\left(\frac{n}{d}\right) g(d) = f(1) g(n) + \sum_{\substack{d \mid n \\ d < n}} f\left(\frac{n}{d}\right) g(d).$$
    Mivel $f(1) \neq 0$, ebből $g(n)$ egyértelműen kifejezhető a már ismert $g(d)$ ($d < n$) értékekből:
    $$g(n) = -\frac{1}{f(1)} \sum_{\substack{d \mid n \\ d < n}} f\left(\frac{n}{d}\right) g(d). \quad \blacksquare$$
*(Következmény: Minden multiplikatív függvényre $f(1) = 1 \neq 0$, így a multiplikatív függvények mind invertálhatók, és a Dirichlet-konvolúcióra nézve **Abel-csoportot** alkotnak! Például a konstans $\mathbf{1}(n) = 1$ függvény Dirichlet-inverze a Möbius-féle $\mu$ függvény: $\mathbf{1} * \mu = \varepsilon$.)*

**2. Tétel (A Dirichlet-gyűrű integritási tartomány!):** *Az $(\mathcal{A}, +, *)$ gyűrű **nullosztómentes**.*
*Bizonyítás:* Legyenek $f, g \in \mathcal{A}$ nem azonosan nulla függvények ($f \neq \mathbf{0},\ g \neq \mathbf{0}$). Mivel a pozitív egészek $\mathbb{N}^+$ halmaza jólrendezett, létezik egy legkisebb $n_0 \ge 1$ index, amelyre $f(n_0) \neq 0$ (tehát minden $1 \le a < n_0$-ra $f(a) = 0$), és egy legkisebb $m_0 \ge 1$ index, amelyre $g(m_0) \neq 0$ (minden $1 \le b < m_0$-ra $g(b) = 0$).
Számítsuk ki az $(f * g)$ konvolúciót az $N = n_0 m_0$ helyen:
$$(f * g)(n_0 m_0) = \sum_{a b = n_0 m_0} f(a) g(b).$$
Ha egy $a b = n_0 m_0$ szorzatban $a < n_0$, akkor $f(a) = 0$; ha pedig $a > n_0$, akkor $b = \frac{n_0 m_0}{a} < m_0$, így $g(b) = 0$! Ezért a szummában az egyetlen nem nulla tag az $a = n_0, b = m_0$ választáshoz tartozik:
$$(f * g)(n_0 m_0) = f(n_0) g(m_0) \neq 0 \qquad (\text{mivel } \mathbb{C} \text{ nullosztómentes}).$$
Tehát $f * g \neq \mathbf{0}$, vagyis $(\mathcal{A}, +, *)$ valóban integritási tartomány! $\blacksquare$
:::

---

## 10. feladat

Bontsuk fel irreducibilis tényezők szorzatára az $x^4 - 1$ polinomot a $\mathbb{Z}_2[x]$, a $\mathbb{Z}_3[x]$ és a $\mathbb{Z}_5[x]$ polinomgyűrűkben.

**Megoldás.**

Tetszőleges kommutatív gyűrű felett érvényes az algebrai azonosság:
$$x^4 - 1 = (x^2 - 1)(x^2 + 1) = (x - 1)(x + 1)(x^2 + 1).$$

**(a) $\mathbb{Z}_2[x]$ felett:**
A 2 karakterisztikájú testben $-1 \equiv 1$, így $x - 1 = x + 1$.
Továbbá a „frissdiák-álom” azonosság szerint $(a + b)^2 = a^2 + b^2$, így:
$$x^2 + 1 = (x + 1)^2.$$
Ebből:
$$x^4 - 1 = x^4 + 1 = (x^2 + 1)^2 = ((x + 1)^2)^2 = (x + 1)^4.$$
Mivel $x + 1$ elsőfokú, irreducibilis $\mathbb{Z}_2[x]$-ben.
A felbontás:
$$x^4 - 1 = (x + 1)^4.$$

**(b) $\mathbb{Z}_3[x]$ felett:**
$\mathbb{Z}_3$-ban $x - 1 = x + 2$, így:
$$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1) = (x + 2)(x + 1)(x^2 + 1).$$
Vizsgáljuk az $x^2 + 1$ másodfokú polinomot:
- Helyettesítsük be $\mathbb{Z}_3 = \{0, 1, 2\}$ elemeit:
  $$0^2 + 1 = 1 \ne 0, \qquad 1^2 + 1 = 2 \ne 0, \qquad 2^2 + 1 = 5 \equiv 2 \ne 0.$$
- Mivel $x^2 + 1$ másodfokú és nincs gyöke a $\mathbb{Z}_3$ testben, a 6. feladat értelmében **irreducibilis** $\mathbb{Z}_3$ felett.
Az $x - 1$ és $x + 1$ tényezők elsőfokúak, tehát irreducibilisek.
A felbontás:
$$x^4 - 1 = (x - 1)(x + 1)(x^2 + 1) \qquad (\text{vagy } (x + 2)(x + 1)(x^2 + 1)).$$

**(c) $\mathbb{Z}_5[x]$ felett:**
$\mathbb{Z}_5$-ben $1 \equiv -4$, így $x^2 + 1 = x^2 - 4 = (x - 2)(x + 2)$.
(Valóban: $2^2 + 1 = 5 \equiv 0$ és $3^2 + 1 = 10 \equiv 0$, ahol $3 \equiv -2 \pmod 5$.)
Így a polinom gyöktényezőkre bomlik:
$$x^4 - 1 = (x - 1)(x + 1)(x - 2)(x + 2).$$
$\mathbb{Z}_5$ elemeivel felírva (mivel $+1 \equiv -4$, $+2 \equiv -3$):
$$x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4) = (x + 4)(x + 3)(x + 2)(x + 1).$$
Mivel mind a négy tényező elsőfokú, irreducibilisek $\mathbb{Z}_5[x]$-ben.
(Megjegyzés: a kis Fermat-tétel szerint minden $c \in \mathbb{Z}_5 \setminus \{0\}$ elemre $c^4 \equiv 1 \pmod 5$, így a $\mathbb{Z}_5^\times$ mind a 4 eleme gyöke $x^4 - 1$-nek.)

::: elmelet
**Elméleti háttér és bizonyítás — az $x^{p-1} - 1$ polinom felbontása $\mathbb{Z}_p[x]$-ben és a Wilson-tétel algebrai bizonyítása.**

**1. Tétel:** *Bármely $p$ prímszám esetén a $\mathbb{Z}_p[x]$ polinomgyűrűben az $x^{p-1} - 1$ polinom teljes egészében elsőfokú gyöktényezőkre bomlik:*
$$x^{p-1} - 1 = (x - 1)(x - 2)\cdots(x - (p - 1)) \qquad \text{a } \mathbb{Z}_p[x] \text{ gyűrűben}.$$

**Bizonyítás:**
Mivel $p$ prím, $\mathbb{Z}_p$ test. A kis Fermat-tétel szerint a $\mathbb{Z}_p^\times = \{1, 2, \dots, p - 1\}$ multiplikatív csoport mind a $p - 1$ darab eleme gyöke a $(p - 1)$-edfokú, normált $f(x) = x^{p-1} - 1 \in \mathbb{Z}_p[x]$ polinomnak ($c^{p-1} = 1 \implies c^{p-1} - 1 = 0$ a $\mathbb{Z}_p$ testben).
A Bézout-tétel egymás utáni $(p - 1)$-szeri alkalmazásával (mivel $\mathbb{Z}_p$ test, tehát integritási tartomány) az $1, 2, \dots, p - 1$ páronként különböző gyökökhöz tartozó $(x - 1)(x - 2)\cdots(x - (p - 1))$ szorzat osztja az $x^{p-1} - 1$ polinomot. Mivel mindkét polinom $(p - 1)$-edfokú és mindkettő főegyütthatója $1$, a két polinom megegyezik! $\blacksquare$
*(A 10. feladat (c) részében $p = 5$-re pontosan ezt az $x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4)$ felbontást kaptuk!)*

**2. Következmény (A Wilson-tétel elegáns polinomos bizonyítása):**
Helyettesítsünk $x = 0$-t a fenti $\mathbb{Z}_p[x]$-beli polinomazonosságba ($p > 2$ páratlan prím esetén $p - 1$ páros, így $(-1)^{p-1} = +1$):
$$0^{p-1} - 1 = (-1)(-2)\cdots(-(p - 1)) \implies -1 = (-1)^{p-1} (p - 1)! = (p - 1)! \quad \text{a } \mathbb{Z}_p \text{ testben},$$
vagyis **$(p - 1)! \equiv -1 \pmod p$**! ($p = 2$-re is igaz, mert $1! = 1 \equiv -1 \pmod 2$.) $\blacksquare$
:::

---

## 11. feladat

Bontsuk gyöktényezős alakra az $x^{27} - 1$ polinomot a $\mathbb{Z}_3$ test felett.

**Megoldás.**

A $\mathbb{Z}_3$ test 3 karakterisztikájú ($p = 3$).
Karakterisztika $p$ esetén tetszőleges kommutatív gyűrűben a binomiális tételből következik a Frobenius-azonosság:
$$(a - b)^p = a^p - b^p.$$
Ezt $p = 3$-ra alkalmazva:
$$(x - 1)^3 = x^3 - 1^3 = x^3 - 1.$$
Alkalmazzuk ezt egymás után háromszor (vagyis $p^k = 3^3 = 27$-re):
$$(x - 1)^9 = ((x - 1)^3)^3 = (x^3 - 1)^3 = (x^3)^3 - 1 = x^9 - 1,$$
$$(x - 1)^{27} = ((x - 1)^9)^3 = (x^9 - 1)^3 = (x^9)^3 - 1 = x^{27} - 1.$$
Mivel $x - 1$ elsőfokú, a gyöktényezős alak:
$$x^{27} - 1 = (x - 1)^{27} \qquad (\text{vagy } (x + 2)^{27}).$$
A polinomnak egyetlen gyöke van a $\mathbb{Z}_3$ testben, az $x = 1$, mégpedig 27-szeres multiplicitással.

::: elmelet
**Elméleti háttér és bizonyítás — a Frobenius-endomorfizmus („frissdiák-álom” azonosság) $p$ karakterisztikájú gyűrűkben.**

**1. Lemma (Binomiális együtthatók oszthatósága $p$-vel):** *Ha $p$ prímszám, akkor minden $1 \le k \le p - 1$ egészre:*
$$p \;\Big|\; \binom{p}{k}.$$
*Bizonyítás:* A binomiális együttható definíciója szerint $k!(p - k)! \binom{p}{k} = p! = p \cdot (p - 1)!$. Tehát a $p$ prímszám osztja a bal oldali $k!(p - k)! \binom{p}{k}$ szorzatot. Mivel azonban $1 \le k \le p - 1$ és $1 \le p - k \le p - 1$, a $k!$ és $(p - k)!$ faktoriálisok összes tényezője szigorúan kisebb a $p$ prímszámnál, így $\operatorname{lnko}(p, k!(p - k)!) = 1$. Az euklideszi lemma szerint ezért $p$-nek osztania kell a másik tényezőt: $p \mid \binom{p}{k}$. $\blacksquare$

**2. Tétel (Frobenius-endomorfizmus):** *Legyen $p$ prímszám, és $R$ egy tetszőleges $p$ karakterisztikájú kommutatív gyűrű (azaz minden $r \in R$-re $p \cdot r = 0$; például $R = \mathbb{Z}_p$ vagy $R = \mathbb{Z}_p[x]$). Ekkor bármely $a, b \in R$ és $m \ge 1$ egész esetén:*
$$(a + b)^p = a^p + b^p, \qquad (a - b)^p = a^p - b^p, \qquad \text{és általában} \qquad (a \pm b)^{p^m} = a^{p^m} \pm b^{p^m}.$$
*(Vagyis az $F \colon R \to R$, $a \mapsto a^p$ Frobenius-leképezés gyűrűhomomorfizmus!)*

**Bizonyítás:**
Mivel $R$ kommutatív gyűrű, érvényes a binomiális tétel:
$$(a + b)^p = a^p + \binom{p}{1} a^{p-1} b + \binom{p}{2} a^{p-2} b^2 + \dots + \binom{p}{p-1} a b^{p-1} + b^p.$$
Az 1. Lemma szerint minden $1 \le k \le p - 1$ közbülső indexre $\binom{p}{k} = p \cdot c_k$ ($c_k \in \mathbb{Z}$) osztható $p$-vel. Mivel $R$ karakterisztikája $p$, a gyűrű minden elemének $p$-szerese $0_R$, így az összes közbülső tag kiesik:
$$(a + b)^p = a^p + 0 + \dots + 0 + b^p = a^p + b^p.$$
A kivonásra: $(a - b)^p = a^p + (-b)^p = a^p - b^p$ (mert $p > 2$ páratlan prímre $(-1)^p = -1$, $p = 2$-re pedig $-1 \equiv +1 \pmod 2$). Végül $m$ szerinti teljes indukcióval: $(a \pm b)^{p^{m+1}} = \big((a \pm b)^{p^m}\big)^p = (a^{p^m} \pm b^{p^m})^p = (a^{p^m})^p \pm (b^{p^m})^p = a^{p^{m+1}} \pm b^{p^{m+1}}$. $\blacksquare$
:::

---

## 12. feladat

A Schönemann–Eisenstein-kritérium az alábbi polinomok közül melyekre alkalmazható közvetlenül: $x^7 + 6x^2 + 15$, $x^7 + 6x^2 + 18$, $x^7 + 10x^2 + 8$, illetve $x^7 + n$?

**Megoldás.**

Idézzük fel a kritériumot: az $f(x) = a_k x^k + \dots + a_1 x + a_0 \in \mathbb{Z}[x]$ polinomra a kritérium akkor alkalmazható egy $p$ prím segítségével, ha:
1. $p \nmid a_k$,
2. $p \mid a_i$ minden $0 \le i \le k - 1$ esetén,
3. $p^2 \nmid a_0$.

A „közvetlenül alkalmazható” kifejezés azt jelenti, hogy a polinomra magára (helyettesítés vagy változóeltolás nélkül) teljesülnek a fenti feltételek valamely $p$ prímre.

**(1) $f_1(x) = x^7 + 6x^2 + 15$**

- Főegyüttható: $a_7 = 1$.
- A többi együttható: $a_6 = a_5 = a_4 = a_3 = a_1 = 0$, továbbá $a_2 = 6$ és $a_0 = 15$.
- A nulla együtthatókat bármely prím osztja. Olyan $p$ prímet keresünk, amely osztja $6$-ot és $15$-öt is:
  $$\operatorname{lnko}(6, 15) = 3 \implies p = 3.$$
- Ellenőrizzük $p = 3$-ra:
  1. $3 \nmid a_7 = 1$,
  2. $3 \mid a_i$ minden $0 \le i \le 6$ esetén ($3 \mid 6$ és $3 \mid 15$, a többi 0),
  3. $p^2 = 9 \nmid a_0 = 15$ (mivel $15 / 9 \notin \mathbb{Z}$).
- Mindhárom feltétel teljesül, tehát a Schönemann–Eisenstein-kritérium **közvetlenül alkalmazható** ($p = 3$-mal).

**(2) $f_2(x) = x^7 + 6x^2 + 18$**

- Főegyüttható: $a_7 = 1$. A nemnulla együtthatók: $a_2 = 6, a_0 = 18$.
- A közös prímosztók $p = 2$ és $p = 3$.
  - *Próbáljuk $p = 3$-ra:* $3 \mid 6$ és $3 \mid 18$, azonban $p^2 = 9 \mid 18$ ($18 = 2 \cdot 9$), így a 3. feltétel nem teljesül $p = 3$-ra.
  - *Próbáljuk $p = 2$-re:*
    1. $2 \nmid a_7 = 1$,
    2. $2 \mid a_i$ minden $0 \le i \le 6$-ra (mivel $2 \mid 6$, $2 \mid 18$, és a többi együttható 0),
    3. $p^2 = 4 \nmid a_0 = 18$ (mivel $18 = 4 \cdot 4 + 2$, nem osztható 4-gyel).
- A feltételek $p = 2$-re teljesülnek! Tehát a kritérium erre a polinomra is **közvetlenül alkalmazható** ($p = 2$-vel).

**(3) $f_3(x) = x^7 + 10x^2 + 8$**

- Főegyüttható: $a_7 = 1$. Nemnulla együtthatók: $a_2 = 10, a_0 = 8$.
- A közös prímosztók: $\operatorname{lnko}(10, 8) = 2$, tehát egyedül a $p = 2$ jöhet szóba.
- Ellenőrzés $p = 2$-re:
  - $p^2 = 4 \mid a_0 = 8$. A 3. feltétel sérül ($p^2 \mid a_0$).
- Más szóba jöhető prímszám nincs, így a Schönemann–Eisenstein-kritérium erre a polinomra **közvetlenül nem alkalmazható**.

**(4) $f_4(x) = x^7 + n$ ($n \in \mathbb{Z}$)**

- Főegyüttható: $a_7 = 1$. A nem konstans alacsonyabb fokú tagok együtthatói mind nullák ($a_1 = \dots = a_6 = 0$), amelyeket minden prím oszt. A konstans tag $a_0 = n$.
- Egy $p$ prímre a feltételek:
  1. $p \nmid 1$ (mindig igaz),
  2. $p \mid a_i$ minden $i \le 6$-ra $\iff p \mid n$,
  3. $p^2 \nmid n$.
- Tehát a kritérium **pontosan akkor alkalmazható közvetlenül, ha létezik olyan $p$ prímszám, amelyre $p \mid n$, de $p^2 \nmid n$** (azaz $n$-nek van legalább egy olyan prímosztója, amely pontosan az első hatványon szerepel $n$ kanonikus alakjában).
  - Alkalmazható például, ha $n$ négyzetmentes és $|n| > 1$ (pl. $n = 2, 3, 5, 6, 10, \dots$), vagy ha van egyszeres prímtényezője (pl. $n = 12 = 2^2 \cdot 3$-ra $p = 3$-mal).
  - Nem alkalmazható közvetlenül, ha $n = 0, \pm 1$, vagy ha minden prímosztója legalább a második hatványon szerepel (az úgynevezett négyzet-teljes vagy „powerful” számokra: $n = 4, 8, 9, 16, 27, 32, 36, \dots$).

::: elmelet
**Elméleti háttér és bizonyítás — a Gauss-lemma és a Schönemann–Eisenstein-féle irreducibilitási kritérium bizonyítása.**

Egy nem nulla $f(x) = a_n x^n + \dots + a_0 \in \mathbb{Z}[x]$ polinomot **primitívnek** nevezünk, ha együtthatóinak legnagyobb közös osztója $1$: $\operatorname{lnko}(a_0, a_1, \dots, a_n) = 1$.

**1. Tétel (Gauss-lemma):** *Két primitív egész együtthatós polinom szorzata is primitív. Következésképpen, ha egy $f \in \mathbb{Z}[x]$ polinom felbontható két alacsonyabb fokú racionális együtthatós polinom szorzatára $\mathbb{Q}[x]$-ben, akkor felbontható két alacsonyabb fokú **egész együtthatós** polinom szorzatára $\mathbb{Z}[x]$-ben is!*

**Bizonyítás (modulo $p$ redukcióval):**
Tegyük fel indirekt, hogy $g, h \in \mathbb{Z}[x]$ primitív polinomok, de az $f = g h$ szorzatuk nem primitív, azaz van olyan $p$ prímszám, amely $f$ minden együtthatóját osztja! Tekintsük a $\mathbb{Z}[x] \to \mathbb{Z}_p[x]$, $P(x) \mapsto \overline{P}(x)$ modulo $p$ redukciós gyűrűhomomorfizmust:
$$\overline{g}(x) \cdot \overline{h}(x) = \overline{f}(x) = \overline{0} \qquad \text{a } \mathbb{Z}_p[x] \text{ gyűrűben}.$$
Mivel $g$ és $h$ primitívek, $p$ nem oszthatja összes együtthatójukat, így $\overline{g} \neq \overline{0}$ és $\overline{h} \neq \overline{0}$. Mivel azonban $p$ prím, $\mathbb{Z}_p$ test, így a 4. feladat szerint $\mathbb{Z}_p[x]$ **nullosztómentes**! Két nem nulla polinom szorzata tehát nem lehet $\overline{0}$ — ellentmondás!
Ha pedig $f \in \mathbb{Z}[x]$ felbomlik $\mathbb{Q}[x]$-ben, $f = G H$ ($G, H \in \mathbb{Q}[x]$), akkor a közös nevezőket és az együtthatók legnagyobb közös osztóját kiemelve $f = \frac{c}{d} g_0 h_0$, ahol $g_0, h_0 \in \mathbb{Z}[x]$ primitívek. A Gauss-lemma szerint $g_0 h_0$ is primitív, így $\frac{c}{d} = \pm \operatorname{lnko}(f \text{ együtthatói}) \in \mathbb{Z}$, tehát $f$ már $\mathbb{Z}[x]$-ben is felbomlik! $\blacksquare$

**2. Tétel (Schönemann–Eisenstein-kritérium és teljes bizonyítása):**
*Legyen $f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \in \mathbb{Z}[x]$ ($n \ge 1$). Ha létezik olyan $p$ prímszám, amelyre:*
$$(1)\ \ p \nmid a_n, \qquad (2)\ \ p \mid a_i \text{ minden } 0 \le i \le n - 1 \text{ esetén}, \qquad (3)\ \ p^2 \nmid a_0,$$
*akkor $f(x)$ irreducibilis a $\mathbb{Q}$ racionális számtest felett!*

**Bizonyítás:**
Tegyük fel indirekt, hogy $f(x)$ reducibilis $\mathbb{Q}[x]$-ben! A Gauss-lemma szerint ekkor $f(x)$ már $\mathbb{Z}[x]$-ben is felbomlik két alacsonyabb fokú, egész együtthatós polinom szorzatára:
$$f(x) = g(x) h(x), \qquad \text{ahol} \qquad g(x) = \sum_{i=0}^r b_i x^i,\quad h(x) = \sum_{j=0}^s c_j x^j \in \mathbb{Z}[x], \qquad 1 \le r, s < n,\ r + s = n.$$
1. Redukáljuk az $f(x) = g(x)h(x)$ egyenlőséget modulo $p$ a $\mathbb{Z}_p[x]$ polinomgyűrűben! A (2) feltétel szerint $a_0 \equiv a_1 \equiv \dots \equiv a_{n-1} \equiv 0 \pmod p$, így:
   $$\overline{a_n} x^n = \overline{f}(x) = \overline{g}(x) \cdot \overline{h}(x) \qquad \text{a } \mathbb{Z}_p[x] \text{ gyűrűben},$$
   ahol az (1) feltétel szerint $\overline{a_n} \neq \overline{0}$.
2. Mivel $\mathbb{Z}_p$ test, a $\mathbb{Z}_p[x]$ polinomgyűrűben egyértelmű az irreducibilis tényezőkre való felbontás (Alaptétel), és az $\overline{a_n} x^n$ polinom egyetlen irreducibilis osztója az $x$. Ezért $\overline{g}(x)$ és $\overline{h}(x)$ is csak $x$ hatványa lehet (konstans szorzó erejéig):
   $$\overline{g}(x) = \overline{b_r} x^r \qquad \text{és} \qquad \overline{h}(x) = \overline{c_s} x^s \qquad (\text{mivel } \deg \overline{g} \le r,\ \deg \overline{h} \le s \text{ és } \deg \overline{g} + \deg \overline{h} = n = r + s).$$
3. Mivel $r \ge 1$ és $s \ge 1$, a fenti két egyenlőségből következik, hogy $\overline{g}$ és $\overline{h}$ konstans tagja is nulla modulo $p$:
   $$\overline{b_0} = \overline{0} \implies p \mid b_0 \qquad \text{és} \qquad \overline{c_0} = \overline{0} \implies p \mid c_0.$$
4. Ekkor azonban az $f(x) = g(x)h(x)$ konstans tagjára, $a_0 = b_0 c_0$-ra mindkét tényező osztható $p$-vel, így:
   $$p^2 \mid b_0 c_0 = a_0,$$
   ami **ellentmond** a (3) feltételnek ($p^2 \nmid a_0$)! Tehát $f(x)$ valóban irreducibilis $\mathbb{Q}$ felett. $\blacksquare$
:::

---

## 13. feladat

Bizonyítsuk be az $f(x) = x^3 - 3x + 1$ polinomról, hogy irreducibilis $\mathbb{Q}$ felett, egy megfelelő eltolás segítségével.

**Megoldás.**

Az $f(x) = x^3 - 3x + 1$ polinom együtthatói: $a_3 = 1, a_2 = 0, a_1 = -3, a_0 = 1$.
Mivel a konstans tag $a_0 = 1$, nincs olyan prím, amely osztaná az összes alacsonyabb fokú tagot, így közvetlenül nem alkalmazható az Eisenstein-kritérium.

Alkalmazzunk egy $x = y + c$ változóeltolást ($c \in \mathbb{Z}$). Ha a $g(y) = f(y + c)$ polinom irreducibilis $\mathbb{Q}$ felett, akkor maga az $f(x) = g(x - c)$ polinom is irreducibilis $\mathbb{Q}$ felett (ugyanis az $x \mapsto y + c$ leképezés a $\mathbb{Q}[x]$ polinomgyűrű automorfizmusa, amely megőrzi a felbonthatóságot/felbonthatatlanságot).

**1. megoldás: $x = y - 1$ eltolás ($c = -1$)**

Helyettesítsünk $x = y - 1$-et az $f(x)$ polinomba:
$$\begin{aligned}
g(y) = f(y - 1) &= (y - 1)^3 - 3(y - 1) + 1 \\
&= (y^3 - 3y^2 + 3y - 1) - 3y + 3 + 1 \\
&= y^3 - 3y^2 + 3.
\end{aligned}$$
A kapott $g(y) = y^3 - 3y^2 + 3$ polinom együtthatói:
- Főegyüttható: $b_3 = 1$,
- További együtthatók: $b_2 = -3$, $b_1 = 0$, $b_0 = 3$.

Alkalmazzuk a Schönemann–Eisenstein-kritériumot a $p = 3$ prímszámmal:
1. $p = 3 \nmid b_3 = 1$,
2. $3 \mid b_2 = -3$, $3 \mid b_1 = 0$, és $3 \mid b_0 = 3$,
3. $p^2 = 9 \nmid b_0 = 3$ (mivel $3$ nem osztható $9$-cel).

Mindhárom feltétel teljesül, ezért $g(y)$ irreducibilis $\mathbb{Q}$ felett.
Következésképpen az eredeti $f(x) = x^3 - 3x + 1$ polinom is **irreducibilis $\mathbb{Q}$ felett**.

*(Megjegyzés: az $x = y + 2$ eltolás is működik: $f(y + 2) = (y + 2)^3 - 3(y + 2) + 1 = y^3 + 6y^2 + 9y + 3$, amelyre szintén $p = 3$-mal alkalmazható az Eisenstein-kritérium.)*

::: elmelet
**Elméleti háttér és bizonyítás — miért őrzi meg a változóeltolás az irreducibilitást, és hogyan látható be az irreducibilitás a racionális gyökteszttel?**

**1. Tétel (Lineáris változóhelyettesítés):** *Legyen $K$ test, és $a, c \in K$ ($a \neq 0$). Ekkor egy $f(x) \in K[x]$ polinom pontosan akkor irreducibilis $K$ felett, ha a $g(y) = f(a y + c) \in K[y]$ polinom irreducibilis $K$ felett.*
*Bizonyítás:* Ha $f(x) = u(x) v(x)$ felbomlik két legalább elsőfokú polinom szorzatára, akkor $x = ay + c$ behelyettesítésével $g(y) = f(ay + c) = u(ay + c) v(ay + c)$ is felbomlik két ugyanolyan fokú polinom szorzatára (mivel $a \neq 0$, a fokszámok nem változnak). Megfordítva, ha $g(y) = U(y) V(y)$ felbomlik, akkor $y = a^{-1}(x - c)$ visszahelyettesítésével $f(x) = g(a^{-1}(x - c)) = U(a^{-1}(x - c)) V(a^{-1}(x - c))$ is felbomlik! $\blacksquare$

**2. Alternatív bizonyítás az $f(x) = x^3 - 3x + 1$ irreducibilitására (eltolás nélkül, a 6. feladat és a racionális gyöktétel segítségével):**
Mivel $\deg f = 3$, a 6. feladat szerint $f(x)$ pontosan akkor irreducibilis $\mathbb{Q}$ felett, ha nincs racionális gyöke! A racionális gyökök tétele szerint egy $u/v \in \mathbb{Q}$ ($\operatorname{lnko}(u,v)=1$) racionális gyökre $u \mid a_0 = 1$ és $v \mid a_3 = 1$, így az egyetlen lehetséges racionális gyökök $+1$ és $-1$. Behelyettesítve:
$$f(1) = 1 - 3 + 1 = -1 \neq 0, \qquad f(-1) = -1 + 3 + 1 = 3 \neq 0.$$
Mivel nincs racionális gyöke és harmadfokú, azonnal következik, hogy irreducibilis $\mathbb{Q}$ felett! *(További harmadik módszer: modulo $2$ redukálva $\overline{f}(x) = x^3 + x + 1 \in \mathbb{Z}_2[x]$, amelynek sem $0$, sem $1$ nem gyöke $\mathbb{Z}_2$-ben, így irreducibilis $\mathbb{Z}_2$ felett, tehát $\mathbb{Q}$ felett is!)*
:::

---

## 14. feladat

Igazoljuk, hogy az $f(x) = x^4 + x^3 + x^2 + x + 1$ irreducibilis $\mathbb{Q}$ felett.

**Bizonyítás.**

A megadott polinom az 5. körosztási polinom:
$$f(x) = \Phi_5(x) = \frac{x^5 - 1}{x - 1}.$$
Végezzük el az $x = y + 1$ helyettesítést:
$$g(y) = f(y + 1) = \frac{(y + 1)^5 - 1}{(y + 1) - 1} = \frac{(y + 1)^5 - 1}{y}.$$
Fejtsük ki a számlálót a binomiális tétel segítségével:
$$(y + 1)^5 = y^5 + \binom{5}{1}y^4 + \binom{5}{2}y^3 + \binom{5}{3}y^2 + \binom{5}{4}y + 1 = y^5 + 5y^4 + 10y^3 + 10y^2 + 5y + 1.$$
Ebből 1-et kivonva, majd $y$-nal elosztva kapjuk:
$$g(y) = y^4 + 5y^3 + 10y^2 + 10y + 5.$$
A $g(y)$ polinom együtthatói:
- $a_4 = 1$,
- $a_3 = 5$,
- $a_2 = 10$,
- $a_1 = 10$,
- $a_0 = 5$.

Alkalmazzuk a Schönemann–Eisenstein-kritériumot a $p = 5$ prímszámmal:
1. $p = 5 \nmid a_4 = 1$,
2. $5 \mid a_3 = 5$, $5 \mid a_2 = 10$, $5 \mid a_1 = 10$, $5 \mid a_0 = 5$,
3. $p^2 = 25 \nmid a_0 = 5$ (hiszen $5$ nem osztható $25$-tel).

A kritérium feltételei maradéktalanul teljesülnek, így $g(y)$ irreducibilis $\mathbb{Q}$ felett.
Mivel az $x \mapsto y + 1$ eltolás a $\mathbb{Q}[x]$ polinomgyűrű izomorfizmusa, az eredeti $f(x) = x^4 + x^3 + x^2 + x + 1$ polinom is **irreducibilis $\mathbb{Q}$ felett**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a $p$-edik körosztási polinom irreducibilitása bármely $p$ prímszámra (Gauss tétele).**

**Tétel:** *Bármely $p$ prímszám esetén a $p$-edik körosztási polinom:*
$$\Phi_p(x) = \frac{x^p - 1}{x - 1} = x^{p-1} + x^{p-2} + \dots + x + 1$$
*irreducibilis a racionális számok $\mathbb{Q}$ teste felett.*

**Bizonyítás:**
Alkalmazzuk az $x = y + 1$ változóeltolást a $\Phi_p(x) = \frac{x^p - 1}{x - 1}$ kifejezésben, és fejtsük ki $(y + 1)^p$-t a binomiális tétellel:
$$\begin{aligned}
g(y) = \Phi_p(y + 1) &= \frac{(y + 1)^p - 1}{(y + 1) - 1} = \frac{\left(y^p + \binom{p}{1} y^{p-1} + \binom{p}{2} y^{p-2} + \dots + \binom{p}{p-1} y + 1\right) - 1}{y} \\
&= y^{p-1} + \binom{p}{1} y^{p-2} + \binom{p}{2} y^{p-3} + \dots + \binom{p}{p-2} y + \binom{p}{p-1}.
\end{aligned}$$
Ellenőrizzük a Schönemann–Eisenstein-kritérium három feltételét a $g(y)$ polinomra magával a $p$ prímszámmal:
1. A főegyüttható $a_{p-1} = 1$, amely nem osztható $p$-vel ($p \nmid 1$).
2. Az alacsonyabb fokú tagok együtthatói az $a_{p-1-k} = \binom{p}{k}$ ($1 \le k \le p - 1$) binomiális együtthatók. A 11. feladat elméleti hátterében bizonyítottuk, hogy prím $p$ esetén $p \mid \binom{p}{k}$ minden $1 \le k \le p - 1$-re!
3. A konstans tag $a_0 = \binom{p}{p-1} = p$, amely nem osztható $p^2$-tel ($p^2 \nmid p$).

Így a Schönemann–Eisenstein-kritérium szerint $g(y) = \Phi_p(y + 1)$, és vele együtt $\Phi_p(x)$ is irreducibilis $\mathbb{Q}$ felett! $\blacksquare$
*(Vigyázat: ha $n$ összetett szám, akkor az $x^{n-1} + x^{n-2} + \dots + x + 1 = \frac{x^n - 1}{x - 1}$ polinom **sohasem** irreducibilis! Például $n = 4$-re $x^3 + x^2 + x + 1 = (x + 1)(x^2 + 1)$.)*
:::

---

## 15. feladat

Igaz-e az $5x^2 \mid 4x^3$ oszthatóság rendre a $\mathbb{C}, \mathbb{R}, \mathbb{Q}, \mathbb{Z}$ feletti polinomok körében?

**Megoldás.**

Egy tetszőleges $R$ kommutatív gyűrű feletti $R[x]$ polinomgyűrűben $g(x) \mid f(x)$ pontosan akkor teljesül, ha létezik olyan $h(x) \in R[x]$ polinom, amelyre
$$f(x) = g(x) \cdot h(x).$$
Esetünkben $f(x) = 4x^3$ és $g(x) = 5x^2$.
Ha létezik megfelelő $h(x)$, akkor a fokszámok alapján $\deg h = \deg f - \deg g = 3 - 2 = 1$, tehát $h(x) = c_1 x + c_0$.
Ekkor:
$$5x^2(c_1 x + c_0) = 5c_1 x^3 + 5c_0 x^2 = 4x^3.$$
Az együtthatókat összehasonlítva:
$$5c_1 = 4 \implies c_1 = \frac{4}{5}, \qquad 5c_0 = 0 \implies c_0 = 0.$$
Így az egyetlen lehetséges hányados:
$$h(x) = \frac{4}{5}x.$$

Vizsgáljuk meg az egyes számköröket:

- **$\mathbb{C}$ felett:** $\frac{4}{5} \in \mathbb{C}$, így $h(x) = \frac{4}{5}x \in \mathbb{C}[x]$. Az oszthatóság **IGAZ**.
- **$\mathbb{R}$ felett:** $\frac{4}{5} \in \mathbb{R}$, így $h(x) = \frac{4}{5}x \in \mathbb{R}[x]$. Az oszthatóság **IGAZ**.
- **$\mathbb{Q}$ felett:** $\frac{4}{5} \in \mathbb{Q}$, így $h(x) = \frac{4}{5}x \in \mathbb{Q}[x]$. Az oszthatóság **IGAZ**.
- **$\mathbb{Z}$ felett:** A $\mathbb{Z}[x]$ gyűrűben a polinomok együtthatóinak egész számoknak kell lenniük. Mivel $\frac{4}{5} \notin \mathbb{Z}$, a $h(x) = \frac{4}{5}x$ nem eleme a $\mathbb{Z}[x]$ gyűrűnek, és más polinom sem elégítheti ki az egyenlőséget. Tehát $\mathbb{Z}[x]$-ben $5x^2 \nmid 4x^3$. Az oszthatóság **NEM IGAZ**.

Összefoglalva:

| Gyűrű | $\mathbb{C}[x]$ | $\mathbb{R}[x]$ | $\mathbb{Q}[x]$ | $\mathbb{Z}[x]$ |
|:---:|:---:|:---:|:---:|:---:|
| $5x^2 \mid 4x^3$ | **Igaz** | **Igaz** | **Igaz** | **Nem igaz** |

::: elmelet
**Elméleti háttér és bizonyítás — polinomok oszthatósága az alapgyűrű függvényében.**

**Tétel:** *Legyen $R$ integritási tartomány, és legyenek $a, b \in R \setminus \{0\}$, valamint $k, m \in \mathbb{N}$. Ekkor az $a x^k$ és $b x^m$ egytagú polinomokra (monomokra):*
$$a x^k \mid b x^m \text{ az } R[x] \text{ gyűrűben} \quad \Longleftrightarrow \quad k \le m \quad \text{és} \quad a \mid b \text{ az } R \text{ gyűrűben}.$$

**Bizonyítás:**
- **($\implies$):** Ha létezik olyan $h(x) \in R[x]$ polinom, amelyre $(a x^k) h(x) = b x^m$, akkor a fokszámtétel szerint $k + \deg h = m \implies \deg h = m - k \ge 0$, tehát $k \le m$. Másrészt $(a x^k) h(x)$ minden együtthatója osztható $a$-val $R$-ben, így a jobb oldal $b$ együtthatójának is oszthatónak kell lennie $a$-val: $a \mid b$. (Pontosabban $h(x) = c x^{m-k}$ egytagú kell legyen, ahol $a c = b$.)
- **($\impliedby$):** Ha $k \le m$ és létezik $c \in R$, amelyre $a c = b$, akkor a $h(x) = c x^{m-k} \in R[x]$ polinomra $(a x^k)(c x^{m-k}) = (ac) x^m = b x^m$, tehát $a x^k \mid b x^m$. $\blacksquare$

*Következmény:* Ha az alapgyűrű **test** ($K = \mathbb{Q}, \mathbb{R}, \mathbb{C}, \mathbb{Z}_p$), akkor bármely $a \neq 0$ elem invertálható, így $a \mid b$ **mindig** teljesül ($c = a^{-1} b \in K$), tehát test felett $a x^k \mid b x^m \iff k \le m$. Ezzel szemben $\mathbb{Z}$-ben $5 \nmid 4$, ezért $\mathbb{Z}[x]$-ben $5x^2 \nmid 4x^3$.
:::

---

## 16. feladat

Osszuk el maradékosan az $x^4 - 3x^3 + x - 2$ polinomot a $2x^2 - x + 1$ polinommal a valós számok teste felett.

**Megoldás.**

Olyan $q(x), r(x) \in \mathbb{R}[x]$ polinomokat keresünk, amelyekre
$$x^4 - 3x^3 + x - 2 = (2x^2 - x + 1) q(x) + r(x), \qquad \deg r < \deg(2x^2 - x + 1) = 2.$$

Végezzük el a polinomosztást lépésről lépésre:

$$\begin{array}{l}
\phantom{-} (x^4 - 3x^3 + 0x^2 + x - 2) : (2x^2 - x + 1) = \frac{1}{2}x^2 - \frac{5}{4}x - \frac{7}{8} \\
\underline{-(x^4 - \frac{1}{2}x^3 + \frac{1}{2}x^2)} \\
\phantom{-(x^4} -\frac{5}{2}x^3 - \frac{1}{2}x^2 + x - 2 \\
\phantom{-(x^4} \underline{-(-\frac{5}{2}x^3 + \frac{5}{4}x^2 - \frac{5}{4}x)} \\
\phantom{-(x^4-\frac{5}{2}x^3} -\frac{7}{4}x^2 + \frac{9}{4}x - 2 \\
\phantom{-(x^4-\frac{5}{2}x^3} \underline{-(-\frac{7}{4}x^2 + \frac{7}{8}x - \frac{7}{8})} \\
\phantom{-(x^4-\frac{5}{2}x^3-\frac{7}{4}x^2} \frac{11}{8}x - \frac{9}{8}
\end{array}$$

*A lépések részletesen:*
1. $\frac{x^4}{2x^2} = \frac{1}{2}x^2$.
   Visszaszorozva: $\frac{1}{2}x^2(2x^2 - x + 1) = x^4 - \frac{1}{2}x^3 + \frac{1}{2}x^2$.
   Kivonva: $(-3 - (-\frac{1}{2}))x^3 + (0 - \frac{1}{2})x^2 + x - 2 = -\frac{5}{2}x^3 - \frac{1}{2}x^2 + x - 2$.
2. $\frac{-\frac{5}{2}x^3}{2x^2} = -\frac{5}{4}x$.
   Visszaszorozva: $-\frac{5}{4}x(2x^2 - x + 1) = -\frac{5}{2}x^3 + \frac{5}{4}x^2 - \frac{5}{4}x$.
   Kivonva: $(-\frac{1}{2} - \frac{5}{4})x^2 + (1 - (-\frac{5}{4}))x - 2 = -\frac{7}{4}x^2 + \frac{9}{4}x - 2$.
3. $\frac{-\frac{7}{4}x^2}{2x^2} = -\frac{7}{8}$.
   Visszaszorozva: $-\frac{7}{8}(2x^2 - x + 1) = -\frac{7}{4}x^2 + \frac{7}{8}x - \frac{7}{8}$.
   Kivonva: $(\frac{9}{4} - \frac{7}{8})x + (-2 - (-\frac{7}{8})) = \frac{11}{8}x - \frac{9}{8}$.

Mivel $\deg\left(\frac{11}{8}x - \frac{9}{8}\right) = 1 < 2$, az eljárás véget ért.

**Eredmény:**
- **Hányados:** $q(x) = \frac{1}{2}x^2 - \frac{5}{4}x - \frac{7}{8}$
- **Maradék:** $r(x) = \frac{11}{8}x - \frac{9}{8}$

*Ellenőrzés visszaszorzással:*
$$(2x^2 - x + 1)\left(\frac{1}{2}x^2 - \frac{5}{4}x - \frac{7}{8}\right) + \left(\frac{11}{8}x - \frac{9}{8}\right)$$
$$= \left(x^4 - \frac{5}{2}x^3 - \frac{7}{4}x^2 - \frac{1}{2}x^3 + \frac{5}{4}x^2 + \frac{7}{8}x + \frac{1}{2}x^2 - \frac{5}{4}x - \frac{7}{8}\right) + \frac{11}{8}x - \frac{9}{8}$$
$$= x^4 - 3x^3 + 0x^2 + \left(\frac{7}{8} - \frac{10}{8} + \frac{11}{8}\right)x + \left(-\frac{7}{8} - \frac{9}{8}\right) = x^4 - 3x^3 + x - 2. \quad \checkmark$$

::: elmelet
**Elméleti háttér és bizonyítás — a polinomok maradékos osztásának tétele (létezés és egyértelműség).**

**Tétel (Maradékos osztás polinomgyűrűben):** *Legyen $R$ kommutatív, egységelemes gyűrű, és legyenek $f, g \in R[x]$ olyan polinomok, ahol $g \neq 0$, és **$g$ főegyütthatója invertálható elem (egység) $R$-ben** ($b_m \in R^\times$; test felett ez minden $g \neq 0$ polinomra automatikusan teljesül). Ekkor **létezik és egyértelmű** az olyan $q, r \in R[x]$ polinompár, amelyre:*
$$f(x) = g(x) q(x) + r(x) \qquad \text{és} \qquad \deg r < \deg g \quad (\text{beleértve az } r = 0,\ \deg 0 = -\infty \text{ esetet is}).$$

**Bizonyítás:**
Legyen $g(x) = b_m x^m + b_{m-1} x^{m-1} + \dots + b_0$, ahol $m = \deg g \ge 0$ és $b_m \in R^\times$.
1. **Létezés ($\deg f = n$ szerinti teljes indukcióval):**
   - *1. eset ($\deg f < m$):* Ekkor $q(x) = 0$ és $r(x) = f(x)$ választással $f = g \cdot 0 + f$ és $\deg r = \deg f < m = \deg g$ azonnal teljesül.
   - *2. eset ($n = \deg f \ge m$):* Tegyük fel indukcióval, hogy minden $n$-nél kisebb fokú polinomra létezik a felbontás. Legyen $f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_0$ ($a_n \neq 0$).
     Képezzük a maradékos osztás első lépésének megfelelően az alábbi $f_1(x)$ polinomot (kiküszöbölve az $a_n x^n$ főtagot!):
     $$f_1(x) = f(x) - a_n b_m^{-1} x^{n-m} g(x).$$
     Mivel $a_n b_m^{-1} x^{n-m} \cdot b_m x^m = a_n x^n$, a kivonáskor az $n$-edfokú főtag kiesik, így $\deg f_1 \le n - 1 < n$!
     Az indukciós feltevés szerint $f_1(x)$-re már léteznek olyan $q_1, r \in R[x]$ polinomok, hogy $f_1(x) = g(x) q_1(x) + r(x)$ és $\deg r < \deg g$. Ekkor:
     $$f(x) = a_n b_m^{-1} x^{n-m} g(x) + f_1(x) = g(x) \underbrace{\big(a_n b_m^{-1} x^{n-m} + q_1(x)\big)}_{q(x)} + r(x),$$
     ami megadja a kívánt előállítást.
2. **Egyértelműség:**
   Tegyük fel, hogy két ilyen előállítás is létezik:
   $$f(x) = g(x) q_1(x) + r_1(x) = g(x) q_2(x) + r_2(x), \qquad \text{ahol} \quad \deg r_1 < \deg g \text{ és } \deg r_2 < \deg g.$$
   Rendezzük át az egyenlőséget:
   $$g(x) \big(q_1(x) - q_2(x)\big) = r_2(x) - r_1(x).$$
   Tegyük fel indirekt, hogy $q_1(x) - q_2(x) \neq 0$ (azaz $\deg(q_1 - q_2) \ge 0$). Mivel $g$ főegyütthatója $b_m \in R^\times$ egység (tehát nem nullosztó!), a 3. feladat elméleti hátterében bizonyított fokszámtétel szerint a bal oldal foka:
   $$\deg\big(g(q_1 - q_2)\big) = \deg g + \deg(q_1 - q_2) \ge \deg g.$$
   Ezzel szemben a jobb oldal foka:
   $$\deg(r_2 - r_1) \le \max(\deg r_1, \deg r_2) < \deg g.$$
   Ez ellentmondás ($\deg g \le \text{fok} < \deg g$)! Tehát $q_1(x) - q_2(x) = 0 \implies q_1 = q_2$, amiből $r_2 - r_1 = g \cdot 0 = 0 \implies r_1 = r_2$. $\blacksquare$
:::

---

## 17. feladat

Legyen $f(x) = 3x^4 + 2x^2 + x + 4$ és $g(x) = 2x^2 + 1$. Végezzük el az $f(x)$ polinom maradékos osztását a $g(x)$ polinommal a $\mathbb{Z}_5[x]$ polinomgyűrűben.

**Megoldás.**

A $\mathbb{Z}_5$ testben számolunk, ahol $2^{-1} = 3$ (mivel $2 \cdot 3 = 6 \equiv 1 \pmod 5$).
Olyan $q(x), r(x) \in \mathbb{Z}_5[x]$ polinomokat keresünk, amelyekre
$$f(x) = g(x)q(x) + r(x), \qquad \deg r < \deg g = 2.$$

**1. lépés:**
A legmagasabb fokú tagok hányadosa:
$$\frac{3x^4}{2x^2} = (3 \cdot 2^{-1})x^2 = (3 \cdot 3)x^2 = 9x^2 \equiv 4x^2 \pmod 5.$$
Szorozzuk vissza az osztót $4x^2$-tel:
$$4x^2 \cdot (2x^2 + 1) = 8x^4 + 4x^2 \equiv 3x^4 + 4x^2 \pmod 5.$$
Vonjuk ki $f(x)$-ből:
$$(3x^4 + 2x^2 + x + 4) - (3x^4 + 4x^2) = (2 - 4)x^2 + x + 4 = -2x^2 + x + 4 \equiv 3x^2 + x + 4 \pmod 5.$$

**2. lépés:**
A legmagasabb fokú tagok hányadosa:
$$\frac{3x^2}{2x^2} = 3 \cdot 2^{-1} = 3 \cdot 3 = 9 \equiv 4 \pmod 5.$$
Szorozzuk vissza az osztót $4$-gyel:
$$4 \cdot (2x^2 + 1) = 8x^2 + 4 \equiv 3x^2 + 4 \pmod 5.$$
Vonjuk ki az előző maradékból:
$$(3x^2 + x + 4) - (3x^2 + 4) = x.$$

Mivel $\deg(x) = 1 < \deg g = 2$, a maradékos osztás véget ért.

**Eredmény:**
- **Hányados:** $q(x) = 4x^2 + 4$
- **Maradék:** $r(x) = x$

*Ellenőrzés $\mathbb{Z}_5[x]$-ben:*
$$g(x)q(x) + r(x) = (2x^2 + 1)(4x^2 + 4) + x = 8x^4 + 8x^2 + 4x^2 + 4 + x$$
$$= 8x^4 + 12x^2 + x + 4 \equiv 3x^4 + 2x^2 + x + 4 \pmod 5 = f(x). \quad \checkmark$$

::: elmelet
**Elméleti háttér — polinomosztás véges $\mathbb{Z}_p$ testek felett.**

A 16. feladat elméleti hátterében bizonyított maradékos osztási tétel bármely $K$ test felett — így a $\mathbb{Z}_p$ ($p$ prím) véges testek felett is — érvényes. A gyakorlati kivitelezésnél két fontos szabályra kell figyelni $\mathbb{Z}_p[x]$-ben:
1. **A főegyütthatók elosztása = szorzás a multiplikatív inverzzel:**
   Amikor az aktuális maradék $a_k x^k$ főtagját elosztjuk az osztó $b_m x^m$ főtagjával, az új hányadostag együtthatója $a_k \cdot b_m^{-1} \pmod p$ (ahol $b_m^{-1}$ az egyetlen olyan maradékosztály, amelyre $b_m \cdot b_m^{-1} \equiv 1 \pmod p$; kis prímekre fejben vagy a $b_m^{p-2} \bmod p$ kis Fermat-tétellel, nagyobb prímekre a bővített euklideszi algoritmussal számoljuk). Itt $\mathbb{Z}_5$-ben $2^{-1} = 3$, mert $2 \cdot 3 = 6 \equiv 1 \pmod 5$.
2. **Negatív együtthatók átírása pozitív maradékokra:**
   A kivonások során kapott negatív együtthatókat mindig redukálhatjuk a $\{0, 1, \dots, p-1\}$ reprezentánsokra (pl. $-2 \equiv 3 \pmod 5$).
:::

---

## 18. feladat

Mi a maradék, ha az $x^6 + x^3 + 1$ polinomot osztjuk $x^2 - x + 1$-gyel? Az eredményt indokoljuk meg formális polinomosztás nélkül is.

**Megoldás.**

**A keresett maradék: $r(x) = 1$.**

*Indoklás formális polinomosztás nélkül:*

**1. módszer (Algebrai azonossággal):**
Ismert a köbök összegére vonatkozó azonosság:
$$(x + 1)(x^2 - x + 1) = x^3 + 1.$$
Ebből következik, hogy
$$x^3 + 1 \equiv 0 \pmod{x^2 - x + 1} \implies x^3 \equiv -1 \pmod{x^2 - x + 1}.$$
Az $x^6 + x^3 + 1$ polinomban az $x^6 = (x^3)^2$, így az $x^3 \equiv -1$ helyettesítést elvégezve:
$$x^6 + x^3 + 1 = (x^3)^2 + x^3 + 1 \equiv (-1)^2 + (-1) + 1 = 1 - 1 + 1 = 1 \pmod{x^2 - x + 1}.$$
Mivel az $1$ konstans polinom foka $0$, ami szigorúan kisebb, mint az osztó foka ($\deg(x^2 - x + 1) = 2$), a maradékos osztás egyértelműsége miatt a maradék pontosan **$1$**.

A közvetlen szorzattá alakítás is azonnal kiadja az összefüggést:
$$x^6 + x^3 + 1 - 1 = x^6 + x^3 = x^3(x^3 + 1) = x^3(x + 1)(x^2 - x + 1).$$
Átrendezve:
$$x^6 + x^3 + 1 = (x^2 - x + 1) \cdot x^3(x + 1) + 1 = (x^2 - x + 1)(x^4 + x^3) + 1.$$
Ez a maradékos osztás alakja, ahol a hányados $q(x) = x^4 + x^3$, a maradék pedig $r(x) = 1$.

**2. módszer (Gyökök behelyettesítésével):**
Az osztó másodfokú, így a maradék legfeljebb elsőfokú: $r(x) = ax + b$.
Az osztó $x^2 - x + 1 = 0$ egyenletének gyökei a primitív 6. egységgyökök: $\omega_{1,2} = \frac{1 \pm i\sqrt{3}}{2} = e^{\pm i\pi/3}$.
Ezekre $\omega^3 = -1$ és $\omega^6 = 1$.
Behelyettesítve $\omega$-t a polinomosztás $f(x) = (x^2 - x + 1)q(x) + r(x)$ egyenlőségébe:
$$f(\omega) = \omega^6 + \omega^3 + 1 = 1 + (-1) + 1 = 1.$$
Másrészt $f(\omega) = 0 \cdot q(\omega) + r(\omega) = a\omega + b$.
Tehát $a\omega + b = 1$ kell teljesüljön mindkét gyökre. Mivel $\omega \notin \mathbb{R}$, ez csak $a = 0, b = 1$ esetén állhat fenn, amiből $r(x) = 1$.

::: elmelet
**Elméleti háttér és bizonyítás — polinomkongruenciák modulo $g(x)$.**

**Definíció és Tétel:** *Legyen $K$ test, és $g(x) \in K[x]$ egy rögzített nem nulla polinom ($\deg g = m \ge 1$). Azt mondjuk, hogy az $A(x), B(x) \in K[x]$ polinomok **kongruensek modulo $g(x)$**, jelben $A(x) \equiv B(x) \pmod{g(x)}$, ha $g(x) \mid \big(A(x) - B(x)\big)$. Ekkor:*
1. A modulo $g(x)$ kongruencia ekvivalenciareláció $K[x]$-en, amely kompatibilis az összeadással, a kivonással, a szorzással és a hatványozással (azaz ha $A \equiv B \pmod g$, akkor bármely $P$ polinomba behelyettesítve $P(A) \equiv P(B) \pmod g$).
2. Minden $f(x) \in K[x]$ polinomhoz **pontosan egy** olyan $r(x) \in K[x]$ polinom létezik, amelyre:
   $$f(x) \equiv r(x) \pmod{g(x)} \qquad \text{és} \qquad \deg r < \deg g,$$
   és ez az $r(x)$ nem más, mint az $f(x)$-nek a $g(x)$-szel való maradékos osztásakor kapott maradéka!

**Bizonyítás a 2. pontra:**
Ha $f(x) \equiv r(x) \pmod{g(x)}$ és $\deg r < \deg g$, akkor a kongruencia definíciója szerint $g(x) \mid (f(x) - r(x))$, vagyis létezik olyan $q(x) \in K[x]$ polinom, amelyre $f(x) - r(x) = g(x) q(x)$, azaz:
$$f(x) = g(x) q(x) + r(x), \qquad \deg r < \deg g.$$
A 16. feladat elméleti hátterében bizonyított maradékos osztási tétel szerint a $(q, r)$ pár egyértelmű, tehát bármilyen (kongruenciákkal, nevezetes szorzatokkal vagy hatványredukcióval) talált $\deg r < \deg g$ fokú $r(x) \equiv f(x) \pmod{g(x)}$ polinom garantáltan megegyezik a maradékos osztás maradékával! $\blacksquare$
:::

---

## 19. feladat

Határozzuk meg az $x^{100} + 2x^{51} - 3x^2 + 4$ polinom maradékát, ha elosztjuk $x^2 + 1$-gyel, illetve $x^2 - 1$-gyel.

**Megoldás.**

Jelöljük a polinomot $f(x) = x^{100} + 2x^{51} - 3x^2 + 4$-gyel.
Mivel mindkét osztó másodfokú, a maradék mindkét esetben legfeljebb elsőfokú:
$$r(x) = ax + b.$$

**(a) Osztás $x^2 + 1$-gyel:**

Modulo $x^2 + 1$ számolva $x^2 \equiv -1$.
Ekkor a magasabb hatványok:
- $x^{100} = (x^2)^{50} \equiv (-1)^{50} = 1$,
- $x^{51} = (x^2)^{25} \cdot x \equiv (-1)^{25} \cdot x = -x$,
- $x^2 \equiv -1$.

Helyettesítsük be ezeket $f(x)$-be:
$$\begin{aligned}
f(x) &\equiv x^{100} + 2x^{51} - 3x^2 + 4 \\
&\equiv 1 + 2(-x) - 3(-1) + 4 \\
&= 1 - 2x + 3 + 4 \\
&= -2x + 8 \pmod{x^2 + 1}.
\end{aligned}$$
Mivel $\deg(-2x + 8) = 1 < \deg(x^2 + 1) = 2$, a maradék:
$$r_1(x) = -2x + 8.$$

*(Ellenőrzés az $x^2 + 1 = 0$ gyökeivel, $x = \pm i$: $f(i) = i^{100} + 2i^{51} - 3i^2 + 4 = 1 + 2(-i) - 3(-1) + 4 = 8 - 2i$. A maradékra $r_1(i) = ai + b = -2i + 8$, tökéletes egyezés.)*

**(b) Osztás $x^2 - 1$-gyel:**

Modulo $x^2 - 1$ számolva $x^2 \equiv 1$.
Ekkor a hatványok:
- $x^{100} = (x^2)^{50} \equiv 1^{50} = 1$,
- $x^{51} = (x^2)^{25} \cdot x \equiv 1^{25} \cdot x = x$,
- $x^2 \equiv 1$.

Helyettesítsük be ezeket $f(x)$-be:
$$\begin{aligned}
f(x) &\equiv x^{100} + 2x^{51} - 3x^2 + 4 \\
&\equiv 1 + 2(x) - 3(1) + 4 \\
&= 1 + 2x - 3 + 4 \\
&= 2x + 2 \pmod{x^2 - 1}.
\end{aligned}$$
Mivel $\deg(2x + 2) = 1 < \deg(x^2 - 1) = 2$, a maradék:
$$r_2(x) = 2x + 2.$$

*(Ellenőrzés az $x = \pm 1$ gyökökkel: $f(1) = 1 + 2 - 3 + 4 = 4$, $r_2(1) = 2(1) + 2 = 4$; továbbá $f(-1) = 1 - 2 - 3 + 4 = 0$, $r_2(-1) = 2(-1) + 2 = 0$. Tökéletes egyezés.)*

::: elmelet
**Elméleti háttér és bizonyítás — kétpontos interpolációs képlet másodfokú osztóval való maradékos osztáshoz.**

**Tétel:** *Legyen $K$ test (pl. $\mathbb{C}$ vagy $\mathbb{R}$), $f(x) \in K[x]$, és tegyük fel, hogy a másodfokú $g(x) = (x - \alpha)(x - \beta)$ osztónak két különböző gyöke van: $\alpha \neq \beta$ ($\alpha, \beta \in \mathbb{C}$). Ekkor az $f(x)$ polinomnak a $g(x)$-szel való maradékos osztásakor kapott $r(x) = ax + b$ ($\deg r \le 1$) maradékot egyértelműen meghatározza a két gyökben felvett helyettesítési érték:*
$$r(\alpha) = f(\alpha) \qquad \text{és} \qquad r(\beta) = f(\beta),$$
*ahonnan a maradék explicit képlete:*
$$r(x) = \frac{f(\alpha) - f(\beta)}{\alpha - \beta} x + \frac{\alpha f(\beta) - \beta f(\alpha)}{\alpha - \beta}.$$

**Bizonyítás:**
Írjuk fel a maradékos osztást:
$$f(x) = (x - \alpha)(x - \beta) q(x) + (a x + b).$$
Behelyettesítve az $x = \alpha$, illetve $x = \beta$ gyököket, az első tag mindkét esetben $0$-vá válik:
$$\begin{cases} a \alpha + b = f(\alpha) \\ a \beta + b = f(\beta) \end{cases}$$
A két egyenletet kivonva egymásból: $a(\alpha - \beta) = f(\alpha) - f(\beta)$. Mivel $\alpha \neq \beta$, leoszthatunk $(\alpha - \beta)$-val:
$$a = \frac{f(\alpha) - f(\beta)}{\alpha - \beta}, \qquad b = f(\alpha) - a\alpha = \frac{\alpha f(\beta) - \beta f(\alpha)}{\alpha - \beta}. \quad \blacksquare$$
*(Például a (b) részben $g(x) = x^2 - 1 = (x - 1)(x + 1)$, $\alpha = 1, \beta = -1$: $f(1) = 4$ és $f(-1) = 0$, így $a = \frac{4 - 0}{1 - (-1)} = 2$ és $b = \frac{1\cdot 0 - (-1)\cdot 4}{2} = 2$, azaz $r_2(x) = 2x + 2$!)*
:::

---

## 20. feladat

Tudjuk, hogy egy $f(x) \in \mathbb{R}[x]$ polinomot az $x^2 - 2x + 2$ polinommal osztva a maradék $2x - 3$. Határozzuk meg az $f(1 + i)$ helyettesítési értéket.

**Megoldás.**

A maradékos osztás tétele szerint létezik olyan $q(x) \in \mathbb{R}[x]$ hányadospolinom, amelyre
$$f(x) = (x^2 - 2x + 2) q(x) + (2x - 3).$$
Helyettesítsünk $x = 1 + i$-t a fenti egyenlőségbe.
Számítsuk ki először az osztó értékét az $x = 1 + i$ helyen:
$$\begin{aligned}
(1 + i)^2 - 2(1 + i) + 2 &= (1 + 2i + i^2) - 2 - 2i + 2 \\
&= (1 + 2i - 1) - 2i \\
&= 2i - 2i = 0.
\end{aligned}$$
(Ez geometriailag is nyilvánvaló: az $x = 1 + i$ számra $x - 1 = i \implies (x - 1)^2 = -1 \implies x^2 - 2x + 1 = -1 \implies x^2 - 2x + 2 = 0$, tehát $1 + i$ gyöke az $x^2 - 2x + 2$ polinomnak.)

Mivel az osztó értéke $0$, az első tag kiesik:
$$(x^2 - 2x + 2) q(x) \Big|_{x = 1 + i} = 0 \cdot q(1 + i) = 0.$$
Így az $f(1 + i)$ értéke megegyezik a maradékpolinom helyettesítési értékével:
$$f(1 + i) = 2(1 + i) - 3 = 2 + 2i - 3 = -1 + 2i.$$

A keresett érték tehát:
$$f(1 + i) = -1 + 2i.$$

::: elmelet
**Elméleti háttér és bizonyítás — komplex helyettesítési érték kiszámítása maradékos osztással (és a feladat megfordítása).**

**1. Miért hasznos a maradékos osztás komplex számok behelyettesítéséhez?**
Ha egy magas fokú valós együtthatós $f(x) \in \mathbb{R}[x]$ polinom értékét keressük egy $z_0 = u + v i \in \mathbb{C} \setminus \mathbb{R}$ ($v \neq 0$) komplex helyen, a $z_0^k$ hatványok közvetlen kiszámítása nagyon hosszadalmas lehet. Ehelyett képezzük azt a **valós együtthatós** másodfokú normált polinomot (a $z_0$ minimálpolinomját $\mathbb{R}$ felett), amelynek gyöke $z_0$ és $\overline{z_0}$:
$$g(x) = (x - z_0)(x - \overline{z_0}) = (x - u)^2 + v^2 = x^2 - 2ux + (u^2 + v^2) \in \mathbb{R}[x].$$
Elosztva $f(x)$-et $g(x)$-szel (csupán valós számokkal számolva!): $f(x) = g(x) q(x) + r(x)$, és mivel $g(z_0) = 0$, azonnal kapjuk, hogy **$f(z_0) = r(z_0)$**!

**2. A feladat megfordítása (Tétel és bizonyítás):** *Ha $f(x) \in \mathbb{R}[x]$ valós együtthatós polinom, és ismerjük egyetlen nem valós $z_0 = u + vi$ ($v \neq 0$) komplex helyen felvett $f(z_0) = A + Bi$ értékét, abból egyértelműen meghatározható az $f(x)$-nek a $g(x) = (x - u)^2 + v^2$ polinommal való osztási $r(x) = ax + b \in \mathbb{R}[x]$ maradéka:*
*Bizonyítás:* Mivel $f$ és $g$ valós együtthatósak, a maradékos osztás $q(x)$ hányadosa és $r(x) = ax + b$ maradéka is valós együtthatós ($a, b \in \mathbb{R}$). Behelyettesítve $x = u + vi$-t:
$$A + Bi = f(u + vi) = r(u + vi) = a(u + vi) + b = (au + b) + (av)i.$$
A valós és képzetes részek egyenlőségéből ($v \neq 0$ miatt):
$$a = \frac{B}{v} \qquad \text{és} \qquad b = A - au = A - \frac{Bu}{v}. \quad \blacksquare$$
:::

---

## 21. feladat

Az euklideszi algoritmussal határozzuk meg az $f(x) = x^4 - 4x^3 + 5x^2 - 4x + 4$ és a $g(x) = x^3 - 3x^2 + 4x - 2$ polinomok kitüntetett közös osztóját a racionális számok teste felett.

**Megoldás.**

A racionális számok $\mathbb{Q}$ teste feletti polinomgyűrűben a kitüntetett közös osztó az a normált (főegyütthatója 1) közös osztó, amelynek minden más közös osztó többszöröse (azaz az euklideszi algoritmus utolsó nem nulla maradékának normált alakja).

Végezzük el az euklideszi algoritmust:

**1. lépés: Osszuk el $f(x)$-et $g(x)$-szel:**
$$\begin{array}{l}
\phantom{-} (x^4 - 4x^3 + 5x^2 - 4x + 4) : (x^3 - 3x^2 + 4x - 2) = x - 1 \\
\underline{-(x^4 - 3x^3 + 4x^2 - 2x)} \\
\phantom{-(x^4} -x^3 + x^2 - 2x + 4 \\
\phantom{-(x^4} \underline{-(-x^3 + 3x^2 - 4x + 2)} \\
\phantom{-(x^4-x^3} -2x^2 + 2x + 2
\end{array}$$
Az első hányados $q_1(x) = x - 1$, az első maradék:
$$r_1(x) = -2x^2 + 2x + 2.$$

**2. lépés: Osszuk el $g(x)$-et az $r_1(x)$ maradékkal:**
$$g(x) = x^3 - 3x^2 + 4x - 2, \qquad r_1(x) = -2x^2 + 2x + 2.$$
A számolást végezhetjük közvetlenül $r_1(x)$-szel:
- $\frac{x^3}{-2x^2} = -\frac{1}{2}x$.
  Visszaszorozva: $-\frac{1}{2}x(-2x^2 + 2x + 2) = x^3 - x^2 - x$.
  Kivonva: $(x^3 - 3x^2 + 4x - 2) - (x^3 - x^2 - x) = -2x^2 + 5x - 2$.
- $\frac{-2x^2}{-2x^2} = 1$.
  Visszaszorozva: $1 \cdot (-2x^2 + 2x + 2) = -2x^2 + 2x + 2$.
  Kivonva: $(-2x^2 + 5x - 2) - (-2x^2 + 2x + 2) = 3x - 4$.

A második hányados $q_2(x) = -\frac{1}{2}x + 1$, a második maradék:
$$r_2(x) = 3x - 4.$$

**3. lépés: Osszuk el $r_1(x)$-et az $r_2(x)$ maradékkal:**
$$r_1(x) = -2x^2 + 2x + 2, \qquad r_2(x) = 3x - 4.$$
- $\frac{-2x^2}{3x} = -\frac{2}{3}x$.
  Visszaszorozva: $-\frac{2}{3}x(3x - 4) = -2x^2 + \frac{8}{3}x$.
  Kivonva: $(-2x^2 + 2x + 2) - (-2x^2 + \frac{8}{3}x) = \left(2 - \frac{8}{3}\right)x + 2 = -\frac{2}{3}x + 2$.
- $\frac{-\frac{2}{3}x}{3x} = -\frac{2}{9}$.
  Visszaszorozva: $-\frac{2}{9}(3x - 4) = -\frac{2}{3}x + \frac{8}{9}$.
  Kivonva: $\left(-\frac{2}{3}x + 2\right) - \left(-\frac{2}{3}x + \frac{8}{9}\right) = 2 - \frac{8}{9} = \frac{10}{9}$.

A harmadik hányados $q_3(x) = -\frac{2}{3}x - \frac{2}{9}$, a harmadik maradék:
$$r_3 = \frac{10}{9} \ne 0.$$

**4. lépés: Következő osztás:**
Mivel $r_3 = \frac{10}{9}$ egy nem nulla konstans, a következő lépésben a $(3x - 4)$ polinomot $\frac{10}{9}$-cel osztva a maradék $0$ lesz:
$$3x - 4 = \left(\frac{27}{10}x - \frac{18}{5}\right) \cdot \frac{10}{9} + 0.$$

Az utolsó nem nulla maradék a $\frac{10}{9}$ konstans.
Mivel a racionális számok teste felett minden nem nulla konstans invertálható (egység), az asszociáltság erejéig az 1-gyel egyenértékű. A kitüntetett (normált) legnagyobb közös osztó:
$$\operatorname{lnko}(f, g) = 1.$$
A két polinom tehát **relatív prím** $\mathbb{Q}[x]$-ben.

*Ellenőrzés faktorizációval:*
- $f(x) = x^4 - 4x^3 + 5x^2 - 4x + 4 = (x - 2)^2 (x^2 + 1)$, melynek komplex gyökei $2$ (kétszeres) és $\pm i$.
- $g(x) = x^3 - 3x^2 + 4x - 2 = (x - 1)(x^2 - 2x + 2)$, melynek komplex gyökei $1$ és $1 \pm i$.
A két polinomnak nincs közös gyöke a komplex számok testében, így $\mathbb{Q}[x]$-ben sincs közös osztójuk az egységeken (konstansokon) kívül. Tehát $\operatorname{lnko}(f, g) = 1$.

::: elmelet
**Elméleti háttér és bizonyítás — az euklideszi algoritmus helyessége és a Bézout-azonosság $K[x]$-ben.**

**Definíció:** Legyen $K$ test, és $f, g \in K[x]$ (nem mindkettő $0$). Egy $d(x) \in K[x]$ polinomot az $f$ és $g$ **legnagyobb közös osztójának** nevezünk, ha:
1. $d(x) \mid f(x)$ és $d(x) \mid g(x)$ (közös osztó);
2. bármely $c(x) \in K[x]$ közös osztóra ($c \mid f$ és $c \mid g$) teljesül, hogy $c(x) \mid d(x)$.
A legnagyobb közös osztó konstans szorzó ($K^\times$) erejéig egyértelmű; az egyetlen **normált** (1 főegyütthatójú) legnagyobb közös osztót **kitüntetett közös osztónak** nevezzük, és $\operatorname{lnko}(f, g)$-vel jelöljük.

**Tétel (Az euklideszi algoritmus és a Bézout-azonosság $K[x]$-ben):**
*Az $r_0 = f$, $r_1 = g$, és $r_{i-1} = q_{i+1} r_i + r_{i+1}$ ($\deg r_{i+1} < \deg r_i$) maradékos osztási sorozat véges sok lépésben véget ér ($r_{N+1} = 0$), és az utolsó nem nulla $r_N$ maradék főegyütthatójával leosztott (normált) alakja megadja $\operatorname{lnko}(f, g)$-t. Továbbá léteznek olyan $u(x), v(x) \in K[x]$ polinomok, amelyekre:*
$$u(x) f(x) + v(x) g(x) = \operatorname{lnko}(f, g).$$

**Bizonyítás:**
1. *Véges lépésszám:* Mivel a maradékok fokszámai szigorúan monoton csökkenő nemnegatív egészek ($\deg g = \deg r_1 > \deg r_2 > \deg r_3 > \dots \ge 0$), legfeljebb $\deg g + 1$ lépés után szükségszerűen eljutunk az $r_{N+1} = 0$ nullapolinomhoz.
2. *A közös osztók halmazának invarianciája:* Bármely $r_{i-1} = q_{i+1} r_i + r_{i+1}$ lépésben:
   - ha $c \mid r_{i-1}$ és $c \mid r_i$, akkor $c \mid (r_{i-1} - q_{i+1} r_i) = r_{i+1}$;
   - ha $c \mid r_i$ és $c \mid r_{i+1}$, akkor $c \mid (q_{i+1} r_i + r_{i+1}) = r_{i-1}$.
   Tehát az $(r_{i-1}, r_i)$ pár közös osztóinak halmaza minden lépésben megegyezik az $(r_i, r_{i+1})$ pár közös osztóinak halmazával!
   Indukcióval: $(f, g) = (r_0, r_1)$ közös osztói pontosan ugyanazok, mint az utolsó $(r_N, r_{N+1}) = (r_N, 0)$ pár közös osztói. Mivel a $0$ polinomnak minden polinom osztója, az $(r_N, 0)$ pár közös osztói pontosan $r_N$ osztói, így $r_N$ (és annak normált alakja) valóban a legnagyobb közös osztó!
3. *Bézout-azonosság:* Az $r_2 = r_0 - q_2 r_1$ egyenletből kiindulva, majd $r_{i+1} = r_{i-1} - q_{i+1} r_i$ alapján indukcióval minden $r_i$ maradék (így $r_N$ is) felírható $u_i(x) f(x) + v_i(x) g(x)$ alakban. $\blacksquare$
:::

---

## 22. feladat

Mi lesz az $x^{12} - 1$ és az $x^{18} - 1$ polinomok legnagyobb közös osztója? Igazoljuk az eredményt, és fogalmazzunk meg egy általános sejtést az $x^n - 1$ és $x^m - 1$ polinomok közös osztójára.

**Megoldás.**

**(a) Az $x^{12} - 1$ és $x^{18} - 1$ legnagyobb közös osztója:**

**Az eredmény: $\operatorname{lnko}(x^{12} - 1, x^{18} - 1) = x^6 - 1$.**

*Igazolás euklideszi algoritmussal:*
Végezzük el a maradékos osztást a két polinom között:
$$x^{18} - 1 = x^6(x^{12} - 1) + (x^6 - 1).$$
Itt az osztó $x^{12} - 1$, a hányados $x^6$, a maradék pedig $x^6 - 1$.
Mivel $\deg(x^6 - 1) = 6 < 12 = \deg(x^{12} - 1)$, ez valóban a maradékos osztás alakja.

A következő lépésben az $x^{12} - 1$ polinomot osztjuk a kapott $x^6 - 1$ maradékkal:
Mivel $12 = 6 \cdot 2$, a két négyzet különbségének azonossága szerint:
$$x^{12} - 1 = (x^6)^2 - 1 = (x^6 - 1)(x^6 + 1) + 0.$$
A maradék $0$.
Az euklideszi algoritmus utolsó nem nulla maradéka $x^6 - 1$, amely normált, így ez a kitüntetett legnagyobb közös osztó:
$$\operatorname{lnko}(x^{12} - 1, x^{18} - 1) = x^6 - 1.$$

*(Igazolás komplex egységgyökökkel: Az $x^{12} - 1$ gyökei a 12. komplex egységgyökök, az $x^{18} - 1$ gyökei a 18. egységgyökök. Egy $\zeta$ egységgyök pontosan akkor közös gyök, ha rendje osztja 12-t és 18-at is, azaz rendje osztja $\operatorname{lnko}(12, 18) = 6$-ot. Tehát a közös gyökök éppen a 6. egységgyökök, és mivel minden gyök egyszeres, a kitüntetett közös osztó $\prod_{\zeta^6 = 1}(x - \zeta) = x^6 - 1$.)*

**(b) Általános sejtés és bizonyítás:**

> **Tétel (Sejtés).** Tetszőleges $n, m \in \mathbb{N}^+$ pozitív egészek esetén:
> $$\operatorname{lnko}(x^n - 1, x^m - 1) = x^{\operatorname{lnko}(n, m)} - 1.$$

*Bizonyítás:*
A bizonyítás kulcsa, hogy megmutatjuk: a polinomokon végzett euklideszi algoritmus lépésről lépésre párhuzamosan fut a kitevőkön végzett közönséges euklideszi algoritmussal.

Tegyük fel, hogy $m \ge n$. Osszuk el $m$-et maradékosan $n$-nel az egész számok körében:
$$m = qn + r, \qquad \text{ahol } 0 \le r < n.$$
Írjuk fel az $x^m - 1$ polinomot:
$$\begin{aligned}
x^m - 1 &= x^{qn + r} - 1 \\
&= x^r(x^{qn} - 1) + (x^r - 1).
\end{aligned}$$
Mivel $x^n - 1 \mid (x^n)^q - 1 = x^{qn} - 1$ (az $y^q - 1 = (y - 1)(y^{q-1} + \dots + 1)$ azonosság alapján $y = x^n$-nel), létezik olyan $Q(x)$ polinom, hogy $x^{qn} - 1 = Q(x)(x^n - 1)$.
Ezért:
$$x^m - 1 = x^r Q(x) \cdot (x^n - 1) + (x^r - 1).$$
Itt:
- Ha $r > 0$, akkor $\deg(x^r - 1) = r < n = \deg(x^n - 1)$, így az $x^m - 1$ polinomnak az $x^n - 1$-gyel való osztási maradéka pontosan **$x^r - 1$**.
- Ha $r = 0$, akkor $x^r - 1 = x^0 - 1 = 0$, tehát a maradék $0$.

Ez azt jelenti, hogy ha a kitevők euklideszi algoritmusa a következő lépésekből áll:
$$\begin{aligned}
m &= q_1 n + r_1, \\
n &= q_2 r_1 + r_2, \\
r_1 &= q_3 r_2 + r_3, \\
&\ \ \vdots \\
r_{k-1} &= q_{k+1} r_k + 0, \qquad \text{ahol } r_k = \operatorname{lnko}(n, m),
\end{aligned}$$
akkor a megfelelő polinomok euklideszi algoritmusa pontosan a következő:
$$\begin{aligned}
x^m - 1 &= Q_1(x)(x^n - 1) + (x^{r_1} - 1), \\
x^n - 1 &= Q_2(x)(x^{r_1} - 1) + (x^{r_2} - 1), \\
&\ \ \vdots \\
x^{r_{k-1}} - 1 &= Q_{k+1}(x)(x^{r_k} - 1) + 0.
\end{aligned}$$
Az utolsó nem nulla maradék a polinomok körében tehát:
$$x^{r_k} - 1 = x^{\operatorname{lnko}(n, m)} - 1.$$
Mivel ez a polinom normált (főegyütthatója 1), ez adja a kitüntetett legnagyobb közös osztót. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — körosztási polinomok és a számelméleti $\operatorname{lnko}(a^n - 1, a^m - 1) = a^{\operatorname{lnko}(n, m)} - 1$ tétel.**

**1. Struktúraelméleti bizonyítás körosztási polinomokkal:**
A komplex számok $\mathbb{C}$ teste felett az $x^n - 1$ polinom gyökei az $n$-edik egységgyökök ($e^{2\pi i k / n}$, $k = 0, 1, \dots, n-1$), amelyek mind egyszeres gyökök. Csoportosítva az egységgyököket a pontos multiplikatív $d$ rendjük szerint ($d \mid n$), kapjuk a kanonikus felbontást $\mathbb{Q}[x]$-ben (és $\mathbb{Z}[x]$-ben) irreducibilis **$d$-edik körosztási polinomok** ($\Phi_d(x)$) szorzatára:
$$x^n - 1 = \prod_{d \mid n} \Phi_d(x), \qquad x^m - 1 = \prod_{d \mid m} \Phi_d(x).$$
Mivel a $\Phi_d(x)$ körosztási polinomok páronként különböző normált irreducibilis polinomok $\mathbb{Q}[x]$-ben, a két szorzat legnagyobb közös osztója pontosan a közös irreducibilis tényezők szorzata, vagyis azoké a $d$-ké, amelyekre $d \mid n$ és $d \mid m$ (azaz $d \mid \operatorname{lnko}(n, m)$):
$$\operatorname{lnko}(x^n - 1, x^m - 1) = \prod_{\substack{d \mid n \\ d \mid m}} \Phi_d(x) = \prod_{d \mid \operatorname{lnko}(n, m)} \Phi_d(x) = x^{\operatorname{lnko}(n, m)} - 1. \quad \blacksquare$$

**2. Számelméleti következmény egész számokra:**
A 22. feladatban felírt $x^m - 1 = x^r Q(x)(x^n - 1) + (x^r - 1)$ polinomazonosságban a $Q(x) = x^{n(q-1)} + x^{n(q-2)} + \dots + 1 \in \mathbb{Z}[x]$ hányadospolinom minden együtthatója **egész szám**!
Ha tehát $x$ helyére bármely $a \ge 2$ egész számot helyettesítünk, az euklideszi algoritmus lépései az egész számok körében is érvényben maradnak ($\operatorname{lnko}(a^m - 1, a^n - 1) = \operatorname{lnko}(a^n - 1, a^r - 1)$, mivel $\operatorname{lnko}(a^n - 1, a^r) = 1$). Így azonnal adódik a híres számelméleti tétel:
$$\operatorname{lnko}(a^n - 1, a^m - 1) = a^{\operatorname{lnko}(n, m)} - 1 \qquad (\text{minden } a \ge 2,\ n, m \ge 1 \text{ egészre}).$$
:::
