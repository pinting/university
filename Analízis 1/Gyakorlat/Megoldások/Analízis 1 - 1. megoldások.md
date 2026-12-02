# Analízis 1 – 1. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Osztályozás:** 2 db. zh (várható időpontok: 1. ZH. évfolyam vagy csoportzh (a tanteremhelyzet függvényében): november 3-a kedd, 14:00–16:00 (vagy 3-a kedd 16:15–18:00), 2. ZH. csoportzh: december 9-e szerda, 10:15–12:00), $6 \le$ röpzh $\le 10$, a legrosszabb kettő eredményét eldobom, gyakorlati jegy = 40% 1.zh + 40% 2.zh + 20% rzh ± (órai munka).
>
> **Javítási/pótlási lehetőség:** a pótzhn (várható időpont: december 17-e csütörtök, 14:00–16:00).
>
> A gyakorlatokon való részvétel kötelező. Ha valaki a gyakorlatok 1/4-énél (azaz 6 alkalomnál) többről hiányzik, akkor a gyakorlatvezető csak rendkívüli, igazolt esetben, többletfeladatok teljesítésének előírása után adhat gyakorlati jegyet. Ha valaki a gyakorlatoknak több mint a harmadánál (azaz 8 alkalomnál) többről hiányzik, akkor a gyakorlat érvénytelen.

Alapfogalmak és tételek a feladatsorhoz:
- **A valós számok rendezési axiómái:** A $<$ reláció $\mathbb{R}$-en (1) **trichotóm** ($x < y$, $x = y$, $y < x$ közül pontosan egy teljesül), (2) **tranzitív** ($x < y \wedge y < z \implies x < z$), (3) **összeadással kompatibilis** ($x < y \implies x + z < y + z$), és (4) **pozitív számmal való szorzással kompatibilis** ($x < y \wedge 0 < z \implies xz < yz$).
- **Abszolút érték:** $|x| = x$, ha $x \ge 0$, és $|x| = -x$, ha $x < 0$. Ebből következik a **háromszög-egyenlőtlenség** ($|x + y| \le |x| + |y|$) és a **fordított háromszög-egyenlőtlenség** ($\big||x| - |y|\big| \le |x - y|$).
- **Teljes indukció:** Ha egy $P(n)$ állítás igaz $n = N_0$-ra, és minden $n \ge N_0$-ra $P(n) \implies P(n+1)$, akkor $P(n)$ minden $n \ge N_0$ egészre igaz. (A kurzuson $\mathbb{N} = \{1, 2, 3, \dots\}$.)
- **Korlátosság, szélsőértékek, szuprémum és infimum:** Egy nemüres $H \subseteq \mathbb{R}$ halmaz **felülről korlátos**, ha $\exists K \in \mathbb{R}\ \forall x \in H : x \le K$. A legkisebb felső korlát a **szuprémum** ($\sup H$), a legnagyobb alsó korlát az **infimum** ($\inf H$). A **maximum** ($\max H$) és **minimum** ($\min H$) akkor létezik, ha $\sup H \in H$, illetve $\inf H \in H$.
- **Teljességi (szuprémum-) axióma és arkhimédészi tulajdonság:** Minden nemüres, felülről korlátos $H \subseteq \mathbb{R}$ halmaznak létezik valós szuprémuma. Következménye az **arkhimédészi tulajdonság**: $\forall x \in \mathbb{R}\ \exists n \in \mathbb{N} : n > x$ (ekvivalensen $\forall \varepsilon > 0\ \exists n \in \mathbb{N} : \frac{1}{n} < \varepsilon$).

---

## 1. feladat

Az egyenlőtlenségre vonatkozó definíciókat használva mutassuk meg, hogy

a) $0 = |x|$ acsa $x = 0$;

b) $|a \cdot b| = |a| \cdot |b|$;

c) $|x - a| < \varepsilon$ acsa $a - \varepsilon < x < a + \varepsilon$.

**Megoldás.**

Az abszolút érték definíciója minden $x \in \mathbb{R}$-re:
$$|x| = \begin{cases} x, & \text{ha } x \ge 0, \\ -x, & \text{ha } x < 0. \end{cases}$$
Először figyeljük meg, hogy $|x| \ge 0$ minden $x \in \mathbb{R}$-re: ha $x \ge 0$, akkor $|x| = x \ge 0$; ha pedig $x < 0$, akkor az egyenlőtlenséghez $(-x)$-et adva $0 < -x = |x|$ adódik.

### (a) $|x| = 0 \iff x = 0$

Egy „acsa” (akkor és csak akkor) állítást két irányban bizonyítunk:

- **($\impliedby$) Ha $x = 0$, akkor $|x| = 0$:**
  Mivel $x = 0 \ge 0$, az abszolút érték definíciójának első ága alapján $|0| = 0$.
- **($\implies$) Ha $|x| = 0$, akkor $x = 0$:**
  A trichotómia szerint $x$ vagy $x \ge 0$, vagy $x < 0$.
  - Ha $x \ge 0$, akkor a definíció szerint $|x| = x$, tehát $x = |x| = 0$.
  - Ha $x < 0$ volna, akkor $0 < -x$ (mindkét oldalhoz $(-x)$-et adva), így $|x| = -x > 0$ lenne, ami ellentmond a $|x| = 0$ feltevésnek (a trichotómia miatt egy szám nem lehet egyszerre $0$ és $> 0$).
  Így kizárólag $x = 0$ lehetséges. $\blacksquare$

---

### (b) $|a \cdot b| = |a| \cdot |b|$

Bontsuk szét az esetszétválasztást $a$ és $b$ előjele szerint (a négy eset lefedi az összes valós $(a, b)$ párt):

1. **1. eset ($a \ge 0$ és $b \ge 0$):**
   Ekkor $|a| = a$ és $|b| = b$. Mivel két nemnegatív szám szorzata nemnegatív ($ab \ge 0$; ha $a = 0$ vagy $b = 0$, akkor $ab = 0$, ha $a > 0$ és $b > 0$, a szorzási axióma szerint $ab > 0$), a definíció szerint:
   $$|a \cdot b| = a \cdot b = |a| \cdot |b|.$$
2. **2. eset ($a \ge 0$ és $b < 0$):**
   Ekkor $|a| = a$ és $|b| = -b > 0$. A szorzási axiómából $b < 0 \implies -b > 0 \implies a(-b) \ge 0$, azaz $-ab \ge 0$, tehát $ab \le 0$.
   - Ha $a = 0$, akkor $ab = 0$, így $|ab| = 0 = 0 \cdot (-b) = |a| \cdot |b|$.
   - Ha $a > 0$, akkor $ab < 0$, így $|ab| = -(ab) = a(-b) = |a| \cdot |b|$.
   *(Mindkét alesetben ugyanaz a képlet érvényes: $|ab| = -ab = a(-b) = |a| \cdot |b|$.)*
3. **3. eset ($a < 0$ és $b \ge 0$):**
   A szorzás kommutativitása ($ab = ba$) miatt pontosan a 2. esetre vezetődik vissza:
   $$|a \cdot b| = |b \cdot a| = |b| \cdot |a| = |a| \cdot |b|.$$
4. **4. eset ($a < 0$ és $b < 0$):**
   Ekkor $|a| = -a > 0$ és $|b| = -b > 0$. Mivel két pozitív szám szorzata pozitív, $(-a)(-b) = ab > 0$. Ezért az abszolút érték definíciója alapján:
   $$|a \cdot b| = ab = (-a)(-b) = |a| \cdot |b|. \quad \blacksquare$$

---

### (c) $|x - a| < \varepsilon \iff a - \varepsilon < x < a + \varepsilon$

Először az $a = 0$ speciális esetet igazoljuk: **$|y| < \varepsilon \iff -\varepsilon < y < \varepsilon$** minden $y, \varepsilon \in \mathbb{R}$-re.

- **Ha $\varepsilon \le 0$:** Mivel $|y| \ge 0$, a $|y| < \varepsilon$ egyenlőtlenség soha nem teljesül (hamis). Ugyanígy a $-\varepsilon < y < \varepsilon$ láncból a tranzitivitás miatt $-\varepsilon < \varepsilon$, azaz $0 < 2\varepsilon \implies 0 < \varepsilon$ következne, tehát a jobb oldal is mindig hamis. Két hamis állítás ekvivalens.
- **Ha $\varepsilon > 0$:**
  - *($\implies$) Tegyük fel, hogy $|y| < \varepsilon$:*
    - Ha $y \ge 0$, akkor $y = |y| < \varepsilon$, másrészt $-\varepsilon < 0 \le y$, így tranzitivitással $-\varepsilon < y < \varepsilon$.
    - Ha $y < 0$, akkor $-y = |y| < \varepsilon$, amihez $(y - \varepsilon)$-t adva $-\varepsilon < y$; másrészt $y < 0 < \varepsilon$, így $-\varepsilon < y < \varepsilon$.
  - *($\impliedby$) Tegyük fel, hogy $-\varepsilon < y < \varepsilon$:*
    - Ha $y \ge 0$, akkor $|y| = y < \varepsilon$.
    - Ha $y < 0$, akkor a $-\varepsilon < y$ egyenlőtlenség mindkét oldalához $(\varepsilon - y)$-t adva $-y < \varepsilon$, azaz $|y| = -y < \varepsilon$.

Most helyettesítsük be $y = x - a$-t! Ekkor:
$$|x - a| < \varepsilon \iff -\varepsilon < x - a < \varepsilon.$$
Az összeadással való kompatibilitás axiómája szerint mindhárom oldalhoz hozzáadhatjuk (illetve az oda-vissza lépéshez kivonhatjuk) az $a$ számot:
$$-\varepsilon + a < (x - a) + a < \varepsilon + a \iff a - \varepsilon < x < a + \varepsilon. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítások — rendezési axiómák, abszolút érték és a háromszög-egyenlőtlenség.**

**1. Hogyan következnek a „szokásos” szabályok a rendezési axiómákból?**
- *Előjelváltás:* Ha $x < y$, adjunk mindkét oldalhoz $(-x - y)$-t: $x + (-x - y) < y + (-x - y) \implies -y < -x$. Speciálisan $x < 0 \iff -x > 0$.
- *Négyzet nemnegativitása:* Ha $x \ge 0$, akkor $x^2 \ge 0$; ha $x < 0$, akkor $-x > 0$, így $x^2 = (-x)(-x) > 0$. Következmény: $1 = 1^2 > 0$ (mert $1 \neq 0$).

**2. A háromszög-egyenlőtlenség és a fordított háromszög-egyenlőtlenség bizonyítása:**
- A (c) rész nem szigorú változata ($|u| \le c \iff -c \le u \le c$, ahol $c \ge 0$) azonnal adja $c = |u|$-ra:
  $$-|x| \le x \le |x| \qquad \text{és} \qquad -|y| \le y \le |y|.$$
- Adjuk össze a két kettős egyenlőtlenséget:
  $$-(|x| + |y|) \le x + y \le |x| + |y| \implies |x + y| \le |x| + |y|. \quad \blacksquare$$
- Írjuk fel $x = (x - y) + y$-ra: $|x| \le |x - y| + |y| \implies |x| - |y| \le |x - y|$. Szerepcserével $|y| - |x| \le |y - x| = |x - y|$, tehát:
  $$\big||x| - |y|\big| \le |x - y|. \quad \blacksquare$$

**3. Környezetek a számegyenesen:**
Geometriailag $|x - a|$ az $x$ és $a$ pontok távolsága. Így a (c) rész azt mondja ki, hogy az $a$ középpontú, $\varepsilon > 0$ sugarú nyílt környezet éppen az $(a - \varepsilon, a + \varepsilon)$ nyílt intervallum:
$$B(a, \varepsilon) = \{x \in \mathbb{R} : |x - a| < \varepsilon\} = (a - \varepsilon, a + \varepsilon).$$
Ez a határérték-fogalom alapnyelve az egész félév során.
:::

---

## 2. feladat

Legyen $a, b$ racionális, $c, d$ irracionális. Mit mondhatunk $a + b$, $a + c$, $c + d$, $ab$, $ac$ és $cd$-ről?

**Megoldás.**

A racionális számok $\mathbb{Q}$ halmaza **test**, vagyis zárt az összeadásra, kivonásra, szorzásra és (nullától különböző számmal való) osztásra. Az irracionális számok halmaza $\mathbb{R} \setminus \mathbb{Q}$.

1. **$a + b$ és $a \cdot b$:**
   Mindkettő **mindig racionális**.
   *Indoklás:* Ha $a = \frac{p_1}{q_1}$ és $b = \frac{p_2}{q_2}$ ($p_i, q_i \in \mathbb{Z}$, $q_i \neq 0$), akkor
   $$a + b = \frac{p_1 q_2 + p_2 q_1}{q_1 q_2} \in \mathbb{Q}, \qquad ab = \frac{p_1 p_2}{q_1 q_2} \in \mathbb{Q},$$
   hiszen egész számok összege és szorzata egész, és $q_1 q_2 \neq 0$.

2. **$a + c$:**
   **Mindig irracionális.**
   *Indoklás (indirekt):* Tegyük fel, hogy $a + c = r \in \mathbb{Q}$. Ekkor $c = r - a = r + (-a)$. Mivel $r \in \mathbb{Q}$ és $-a \in \mathbb{Q}$, összegük is racionális, vagyis $c \in \mathbb{Q}$ lenne, ami ellentmond annak, hogy $c$ irracionális. Tehát $a + c \notin \mathbb{Q}$.

3. **$a \cdot c$:**
   **Attól függ, hogy $a = 0$-e:**
   - Ha $a = 0$, akkor $a \cdot c = 0 \cdot c = 0 \in \mathbb{Q}$ (**racionális**).
   - Ha $a \neq 0$, akkor $a \cdot c$ **mindig irracionális**.
     *Indoklás (indirekt):* Ha $ac = r \in \mathbb{Q}$ volna, akkor az $a \neq 0$ racionális számmal elosztva $c = \frac{r}{a} = r \cdot a^{-1} \in \mathbb{Q}$ adódna, ami ellentmondás.

4. **$c + d$:**
   **Lehet racionális és irracionális is.**
   - *Racionális példa:* $c = \sqrt{2}$ és $d = -\sqrt{2}$ (mindkettő irracionális, hiszen $-\sqrt{2} = (-1)\cdot \sqrt{2}$ az előző pont miatt irracionális), összegük $c + d = \sqrt{2} + (-\sqrt{2}) = 0 \in \mathbb{Q}$. (Általánosabban bármely $q \in \mathbb{Q}$-ra $d = q - \sqrt{2}$ is jó, ekkor $c + d = q$.)
   - *Irracionális példa:* $c = \sqrt{2}$ és $d = \sqrt{2}$, ekkor $c + d = 2\sqrt{2} \notin \mathbb{Q}$ (a 3. pont szerint, mivel $2 \in \mathbb{Q} \setminus \{0\}$).

5. **$c \cdot d$:**
   **Szintén lehet racionális és irracionális is.**
   - *Racionális példa:* $c = \sqrt{2}$ és $d = \sqrt{2}$, ekkor $cd = \sqrt{2}\cdot\sqrt{2} = 2 \in \mathbb{Q}$. (Vagy $d = \frac{q}{\sqrt{2}}$ tetszőleges $q \in \mathbb{Q} \setminus \{0\}$-ra.)
   - *Irracionális példa:* $c = \sqrt{2}$ és $d = \sqrt{3}$, ekkor $cd = \sqrt{6} \notin \mathbb{Q}$.

   *A $\sqrt{6} \notin \mathbb{Q}$ állítás bizonyítása:* Tegyük fel indirekt, hogy $\sqrt{6} = \frac{p}{q}$, ahol $p, q \in \mathbb{N}$ és $\lnko(p, q) = 1$ (egyszerűsített tört). Négyzetre emelve:
   $$p^2 = 6q^2 = 2 \cdot (3q^2).$$
   Mivel a jobb oldal páros, $p^2$ páros, így $p$ is páros (páratlan szám négyzete páratlan), azaz $p = 2p'$ valamely $p' \in \mathbb{N}$-re. Behelyettesítve:
   $$4(p')^2 = 6q^2 \implies 2(p')^2 = 3q^2.$$
   Ebből $2 \mid 3q^2$. Mivel $2$ prímszám és $2 \nmid 3$, ezért $2 \mid q^2$, amiből $2 \mid q$. Tehát $2 \mid p$ és $2 \mid q$, ami ellentmond annak, hogy $\lnko(p, q) = 1$. Így $\sqrt{6} \notin \mathbb{Q}$. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az $\mathbb{R} \setminus \mathbb{Q}$ szerkezete és az általános négyzetgyök-irracionalitás.**

**1. Miért nem alkotnak testet az irracionális számok?**
Egy testben a $0$ és az $1$ eleme kell legyen a halmaznak, továbbá az összeadásnak és a szorzásnak zártnak kell lennie. Az irracionális számok között nincs benne a $0$, ráadásul két irracionális összege is lehet racionális (pl. $\sqrt{2} + (-\sqrt{2}) = 0$) és szorzata is lehet racionális (pl. $\sqrt{2}\cdot\sqrt{2} = 2$). Ezzel szemben a $\{a + b\sqrt{2} : a, b \in \mathbb{Q}\}$ halmaz már test (ezt $\mathbb{Q}(\sqrt{2})$ jelöli).

**2. Tétel (Pozitív egész négyzetgyökének irracionalitása):** *Ha $m \in \mathbb{N}$ nem négyzetszám, akkor $\sqrt{m} \notin \mathbb{Q}$.*
*Bizonyítás (a számelmélet alaptételével):* Tegyük fel indirekt, hogy $\sqrt{m} = \frac{p}{q}$, ahol $p, q \in \mathbb{N}$ és $\lnko(p, q) = 1$. Ekkor $p^2 = m q^2$. Ha $q > 1$, akkor $q$-nak létezik egy $r$ prímosztója. Ekkor $r \mid q^2 \implies r \mid p^2 \implies r \mid p$, ami ellentmond $\lnko(p, q) = 1$-nek! Tehát $q = 1$, vagyis $m = p^2$ négyzetszám volna — ellentmondás. $\blacksquare$
*(Ez egyszerre igazolja $\sqrt{2}, \sqrt{3}, \sqrt{6} \notin \mathbb{Q}$-t.)*

**3. Egy racionális és egy irracionális kapcsolata:**
Általánosan igaz, hogy ha $f : \mathbb{Q} \to \mathbb{Q}$ egy megfordítható művelet (mint $x \mapsto a + x$, vagy $a \neq 0$-ra $x \mapsto ax$), akkor nem vihet irracionálist racionálisba, mert az inverze visszavinné a racionálisból a kiinduló pontba.
:::

---

## 3. feladat

Mutassuk meg, hogy $2^n > n^2$, ha $n \ge N_0$. Adjuk meg a lehető legkisebb $N_0$-t!

**Megoldás.**

**A lehető legkisebb küszöb $N_0 = 5$** (tehát minden $n \ge 5$ egészre $2^n > n^2$, míg $n = 4$-re az egyenlőtlenség már nem teljesül).

### 1. A kis értékek vizsgálata (miért éppen $N_0 = 5$?)

Számoljuk ki az első néhány természetes számra $2^n$ és $n^2$ értékét:

| $n$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $2^n$ | $2$ | $4$ | $8$ | $16$ | $32$ | $64$ |
| $n^2$ | $1$ | $4$ | $9$ | $16$ | $25$ | $36$ |
| $2^n > n^2$? | igaz | hamis ($=$) | hamis ($<$) | hamis ($=$) | igaz | igaz |

*(Vigyázat: bár $n = 1$-re teljesül $2^1 > 1^2$, a feladat olyan $N_0$ küszöböt kér, amelytől kezdve **minden** $n \ge N_0$-ra fennáll az egyenlőtlenség! Mivel $n = 4$-re $2^4 = 16 = 4^2$, tehát $2^4 \ngtr 4^2$, a küszöb biztosan nem lehet $4$ vagy kisebb: $N_0 \ge 5$.)*

### 2. Teljes indukció minden $n \ge 5$-re

- **Kezdőlépés ($n = 5$):**
  $2^5 = 32 > 25 = 5^2$, igaz.
- **Indukciós feltevés:**
  Tegyük fel, hogy valamely $n \ge 5$ egészre teljesül a $2^n > n^2$ egyenlőtlenség.
- **Indukciós lépés ($n \to n + 1$):**
  Először igazoljunk egy segédegyenlőtlenséget: állítjuk, hogy minden $n \ge 3$-ra (így $n \ge 5$-re is) fennáll $n^2 \ge 2n + 1$. Valóban:
  $$n^2 - 2n - 1 = (n^2 - 2n + 1) - 2 = (n - 1)^2 - 2.$$
  Mivel $n \ge 5 \implies n - 1 \ge 4 \implies (n - 1)^2 \ge 16 > 2$, ezért $n^2 - 2n - 1 > 0$, vagyis $n^2 > 2n + 1$.
  Most használjuk fel az indukciós feltevést ($2^n > n^2$):
  $$2^{n+1} = 2 \cdot 2^n > 2 \cdot n^2 = n^2 + n^2 > n^2 + (2n + 1) = (n + 1)^2.$$
  Így az állítás $n + 1$-re is teljesül.

A teljes indukció elve szerint $2^n > n^2$ igaz minden $n \ge 5$-re, és mivel $n = 4$-re hamis, a lehető legkisebb küszöb **$N_0 = 5$**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a teljes indukció elve és az exponenciális vs. hatványnövekedés.**

**1. Miért működik a teljes indukció?**
A természetes számok halmaza $\mathbb{N} = \{1, 2, 3, \dots\}$ **jólrendezett**: minden nemüres részhalmazának van legkisebb eleme. Ha egy $P(n)$ állítás igaz $N_0$-ra, és $P(n) \implies P(n+1)$ minden $n \ge N_0$-ra, akkor a $\{n \ge N_0 : P(n) \text{ hamis}\}$ „ellenpélda-halmaznak” üresnek kell lennie: ha nem volna üres, volna legkisebb $m$ eleme; $m > N_0$ (mert $P(N_0)$ igaz), így $m - 1 \ge N_0$-ra $P(m - 1)$ igaz lenne, ahonnan $P(m)$ is igaz volna — ellentmondás!

**2. Miért csúszhat el az indukció a segédegyenlőtlenség miatt?**
A $2n^2 > (n + 1)^2$ egyenlőtlenség valójában már $n \ge 3$-ra igaz! Mégsem indítható az indukció $n = 3$-ról vagy $n = 4$-ről, mert maga az indukciós feltevés ($2^n > n^2$) ott hamis. Az indukció kezdőpontja mindig az a hely, ahol **mind az állítás, mind a lépésben használt segédegyenlőtlenség** egyszerre igaz.

**3. Mélyebb háttér (a növekedési skála):**
Az $2^n > n^2$ annak az általános tételnek az esete, hogy minden $a > 1$ és $k \in \mathbb{N}$ esetén $\lim_{n \to \infty} \frac{n^k}{a^n} = 0$, azaz az exponenciális függvény minden hatványfüggvénynél gyorsabban nő. (Ennek közvetlen bizonyítása a binomiális tétellel: $2^n = (1 + 1)^n \ge \binom{n}{3} = \frac{n(n-1)(n-2)}{6}$, ami $n$-ben harmadfokú, így $n \ge 10$-től eleve nagyobb $n^2$-nél!)
:::

---

## 4. feladat

Bizonyítsuk be az úgynevezett *binomiális tételt*, azaz hogy
$$(a + b)^n = \binom{n}{0} a^n + \binom{n}{1} a^{n-1} b + \dots + \binom{n}{n} b^n.$$

**Megoldás.**

A tételt tetszőleges $a, b \in \mathbb{R}$ valós számokra és $n \in \mathbb{N}$ természetes számokra igazoljuk teljes indukcióval. Szumma-jelöléssel a bizonyítandó állítás:
$$(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k.$$

### Előkészület: a Pascal-azonosság igazolása

Szükségünk lesz arra, hogy minden $n \ge 1$ és $1 \le k \le n$ egészre
$$\binom{n}{k} + \binom{n}{k-1} = \binom{n+1}{k}.$$
*Bizonyítás az $\binom{n}{k} = \frac{n!}{k!\,(n-k)!}$ definícióból:* Hozzuk a két törtet a közös $k!\,(n + 1 - k)!$ nevezőre (felhasználva, hogy $k! = k \cdot (k-1)!$ és $(n + 1 - k)! = (n + 1 - k) \cdot (n - k)!$):
$$\begin{aligned}
\binom{n}{k} + \binom{n}{k-1} &= \frac{n!}{k!\,(n-k)!} + \frac{n!}{(k-1)!\,(n - k + 1)!} \\
&= \frac{n!\,(n - k + 1)}{k!\,(n - k + 1)!} + \frac{n!\,k}{k!\,(n - k + 1)!} \\
&= \frac{n!\,\big((n - k + 1) + k\big)}{k!\,(n + 1 - k)!} = \frac{n!\,(n + 1)}{k!\,(n + 1 - k)!} = \frac{(n + 1)!}{k!\,(n + 1 - k)!} = \binom{n+1}{k}.
\end{aligned}$$

### Teljes indukció $n$ szerint

- **Kezdőlépés ($n = 1$):**
  A bal oldal $(a + b)^1 = a + b$.
  A jobb oldal $\binom{1}{0} a^1 b^0 + \binom{1}{1} a^0 b^1 = 1 \cdot a + 1 \cdot b = a + b$ (a $0^0 = 1$ konvencióval, pontosabban az $a^n$ és $b^n$ szélső tagoknál a másik hatvány nincs jelen). Az állítás $n = 1$-re igaz.
  *(Megjegyzés: $n = 0$-ra is igaz, ha $a + b \neq 0$: $(a+b)^0 = 1 = \binom{0}{0}$.)*

- **Indukciós feltevés:**
  Tegyük fel, hogy egy rögzített $n \ge 1$-re igaz az állítás:
  $$(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k.$$

- **Indukciós lépés ($n \to n + 1$):**
  Szorozzuk meg mindkét oldalt $(a + b)$-vel, és alkalmazzuk a disztributivitást:
  $$\begin{aligned}
  (a + b)^{n+1} &= (a + b)(a + b)^n = (a + b)\sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k \\
  &= \sum_{k=0}^{n} \binom{n}{k} a^{n+1-k} b^k + \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^{k+1}.
  \end{aligned}$$
  Válasszuk le az első összeg $k = 0$ tagját ($\binom{n}{0}a^{n+1} = a^{n+1}$) és a második összeg $k = n$ tagját ($\binom{n}{n}b^{n+1} = b^{n+1}$), a második összegben pedig vezessük be a $j = k + 1$ új indexet ($k = j - 1$; ekkor $k = 0 \dots n-1$ helyett $j = 1 \dots n$ fut):
  $$(a + b)^{n+1} = a^{n+1} + \sum_{k=1}^{n} \binom{n}{k} a^{n+1-k} b^k + \sum_{j=1}^{n} \binom{n}{j-1} a^{n+1-j} b^j + b^{n+1}.$$
  A két középső összeg indexei és hatványai most pontosan egyeznek, így összevonhatók, majd a Pascal-azonossággal átírhatók:
  $$\begin{aligned}
  (a + b)^{n+1} &= a^{n+1} + \sum_{k=1}^{n} \left[\binom{n}{k} + \binom{n}{k-1}\right] a^{n+1-k} b^k + b^{n+1} \\
  &= \binom{n+1}{0} a^{n+1} + \sum_{k=1}^{n} \binom{n+1}{k} a^{n+1-k} b^k + \binom{n+1}{n+1} b^{n+1} \\
  &= \sum_{k=0}^{n+1} \binom{n+1}{k} a^{n+1-k} b^k,
  \end{aligned}$$
  mivel $\binom{n+1}{0} = \binom{n+1}{n+1} = 1$. Ezzel a tételt igazoltuk. $\blacksquare$

::: elmelet
**Elméleti háttér — kombinatorikus értelmezés és a binomiális tétel alkalmazásai az analízisben.**

**1. Kombinatorikus bizonyítás:**
Ha az $(a + b)^n = \underbrace{(a + b)(a + b)\cdots(a + b)}_{n \text{ db tényező}}$ szorzatban elvégezzük a zárójelfelbontást összevonás nélkül, $2^n$ darab $n$-tényezős szorzatot kapunk: minden zárójelből vagy $a$-t, vagy $b$-t választunk. Egy tag pontosan akkor lesz $a^{n-k} b^k$, ha a $n$ zárójel közül pontosan $k$ darabból választottuk a $b$-t (a többi $n - k$ zárójelből az $a$-t). Ilyen kiválasztás pontosan $\binom{n}{k}$ van, így az összevonás után $a^{n-k}b^k$ együtthatója $\binom{n}{k}$.

**2. Miért fontos az analízisben?**
- **Bernoulli-egyenlőtlenség ($h \ge 0$):** A binomiális sorfejtés első két tagját megtartva azonnal $(1 + h)^n \ge 1 + nh$, míg a $k = 2$ vagy $k$-adik taggal $(1 + h)^n > \binom{n}{k}h^k$ adódik — ez adja az $\sqrt[n]{n} \to 1$ és az exponenciális–polinom arány $\frac{n^k}{a^n} \to 0$ bizonyításait.
- **Az $(1 + \frac{1}{n})^n$ sorozat korlátossága:** $(1 + \frac{1}{n})^n = \sum_{k=0}^n \binom{n}{k} \frac{1}{n^k} < 1 + 1 + \sum_{k=2}^n \frac{1}{k!} < 3$.
- **Polinomok deriválása:** A $(x + h)^n - x^n = nhx^{n-1} + h^2(\dots)$ kifejtésből az $h \to 0$ határérték azonnal adja az $(x^n)' = nx^{n-1}$ szabályt.
:::

---

## 5. feladat

Döntsük el az alábbi halmazokról, hogy alulról korlátosak-e, felülről korlátosak-e, korlátosak-e, és hogy van-e legkisebb illetve legnagyobb elemük?

a) prímszámok halmaza, b) pozitív számok halmaza, c) $[-5, -2)$, d) $\{\frac{1}{n} : n \in \mathbb{N}\}$, e) $\{x \in \mathbb{R} : x \le 73\}$, f) $\{x \in \mathbb{Q} : x \le 73\}$, g) $\{x \in \mathbb{R} : x \le \sqrt{2}\}$, h) $\{x \in \mathbb{Q} : x \le \sqrt{2}\}$.

**Megoldás.**

*(Emlékeztető: Egy $H$ halmaz korlátos, ha egyszerre alulról és felülről is korlátos; legkisebb eleme [minimuma] akkor van, ha van olyan $m \in H$, amelyre $\forall x \in H : m \le x$; legnagyobb eleme [maximuma] hasonlóan.)*

### Összefoglaló táblázat

| Halmaz | Alulról korlátos? | Felülről korlátos? | Korlátos? | Minimum | Maximum |
|:---|:---:|:---:|:---:|:---:|:---:|
| **a)** $\mathbb{P}$ (prímek) | igen | nem | nem | $2$ | nincs |
| **b)** $(0, +\infty)$ | igen | nem | nem | nincs | nincs |
| **c)** $[-5, -2)$ | igen | igen | igen | $-5$ | nincs |
| **d)** $\{\frac{1}{n} : n \in \mathbb{N}\}$ | igen | igen | igen | nincs | $1$ |
| **e)** $\{x \in \mathbb{R} : x \le 73\}$ | nem | igen | nem | nincs | $73$ |
| **f)** $\{x \in \mathbb{Q} : x \le 73\}$ | nem | igen | nem | nincs | $73$ |
| **g)** $\{x \in \mathbb{R} : x \le \sqrt{2}\}$ | nem | igen | nem | nincs | $\sqrt{2}$ |
| **h)** $\{x \in \mathbb{Q} : x \le \sqrt{2}\}$ | nem | igen | nem | nincs | **nincs** |

### Részletes indoklás

- **a) Prímszámok halmaza ($\mathbb{P} = \{2, 3, 5, 7, 11, \dots\}$):**
  - *Alulról korlátos*, hiszen minden prím $\ge 2$, sőt $2 \in \mathbb{P}$, ezért **minimuma $2$**.
  - *Felülről nem korlátos* (és így *nem korlátos*, *maximuma sincs*), mert végtelen sok prímszám létezik (Eukleidész tétele: ha $p_1, \dots, p_k$ véges sok prím, akkor $p_1 \cdots p_k + 1$ egyiküknek sem többszöröse, így bármely prímosztója új, mindegyiknél nagyobb prím; tehát semmilyen $K$ nem lehet felső korlát).

- **b) Pozitív számok halmaza ($(0, +\infty)$):**
  - *Alulról korlátos* (pl. $0$ alsó korlát). **Minimuma nincs**: ha $x > 0$ a halmaz eleme, akkor $0 < \frac{x}{2} < x$, így $\frac{x}{2}$ is eleme a halmaznak és kisebb $x$-nél.
  - *Felülről nem korlátos* (az arkhimédészi tulajdonság szerint $\forall K \in \mathbb{R}\ \exists n \in \mathbb{N} : n > K$, és ha $K \le 0$, akkor $1 > K$), így *nem korlátos* és **maximuma sincs**.

- **c) $H = [-5, -2)$:**
  - *Korlátos*, mert minden $x \in H$-ra $-5 \le x < -2$ (alsó korlát $-5$, felső korlát $-2$).
  - **Minimuma $-5$**, mert $-5 \in H$ és alsó korlát.
  - **Maximuma nincs**: ha $x \in [-5, -2)$, akkor $x < \frac{x + (-2)}{2} < -2$, tehát $\frac{x - 2}{2}$ is eleme a halmaznak és szigorúan nagyobb $x$-nél. *(Szuprémuma $-2 \notin H$.)*

- **d) $H = \left\{\frac{1}{n} : n \in \mathbb{N}\right\} = \left\{1, \frac{1}{2}, \frac{1}{3}, \dots\right\}$:**
  - *Korlátos*, mert minden $n \ge 1$-re $0 < \frac{1}{n} \le 1$ ($0$ alsó, $1$ felső korlát).
  - **Maximuma $1$** ($n = 1$-re felvett érték).
  - **Minimuma nincs**, mert minden $\frac{1}{n}$ elemnél kisebb az $\frac{1}{n+1} \in H$ elem. *(Infimuma $0$: az arkhimédészi tulajdonság miatt $\forall \varepsilon > 0$-hoz van $n > \frac{1}{\varepsilon} \implies \frac{1}{n} < \varepsilon$, ezért pozitív alsó korlát nem létezik.)*

- **e) $\{x \in \mathbb{R} : x \le 73\} = (-\infty, 73]$:**
  - *Felülről korlátos* ($73$ felső korlát), és mivel $73$ eleme a halmaznak, **maximuma $73$**.
  - *Alulról nem korlátos* (tetszőleges $K$-nál van kisebb valós szám, pl. $\min\{K, 73\} - 1$), így *nem korlátos* és **minimuma nincs**.

- **f) $\{x \in \mathbb{Q} : x \le 73\}$:**
  - *Felülről korlátos*, **maximuma $73$**, mert $73 = \frac{73}{1} \in \mathbb{Q}$, így benne van a halmazban.
  - *Alulról nem korlátos* (a negatív egészek $-1, -2, -3, \dots$ mind racionálisak és $\le 73$, az arkhimédészi tulajdonság miatt tetszőleges $K$ alá mennek), tehát *nem korlátos* és **minimuma nincs**.

- **g) $\{x \in \mathbb{R} : x \le \sqrt{2}\} = (-\infty, \sqrt{2}]$:**
  - *Felülről korlátos* ($\sqrt{2}$ felső korlát), és mivel $\sqrt{2} \in \mathbb{R}$, ezért **maximuma $\sqrt{2}$**.
  - *Alulról nem korlátos*, *nem korlátos*, **minimuma nincs**.

- **h) $H = \{x \in \mathbb{Q} : x \le \sqrt{2}\}$:**
  - *Felülről korlátos* (pl. $\sqrt{2}$ vagy $2$ felső korlátja), *alulról nem korlátos* (minden negatív egész benne van), így *nem korlátos* és **minimuma nincs**.
  - **Maximuma sincs!** Ugyanis $\sqrt{2} \notin \mathbb{Q}$ (irracionális), így a halmaz minden $q$ elemére szigorúan $q < \sqrt{2}$ teljesül. A racionális számok $\mathbb{R}$-beli sűrűsége miatt bármely $q < \sqrt{2}$ racionális szám és $\sqrt{2}$ közé esik egy $q' \in \mathbb{Q}$ szám ($q < q' < \sqrt{2}$), így $q' \in H$ és $q' > q$ — tehát egyetlen elem sem lehet legnagyobb. *(Megjegyzés: $\sup H = \sqrt{2}$, de ez már $\mathbb{R}$-ben létezik, nem $\mathbb{Q}$-ban!)*

::: elmelet
**Elméleti háttér és bizonyítás — az arkhimédészi tulajdonság, $\mathbb{Q}$ sűrűsége és a teljességi axióma.**

**1. Tétel (Arkhimédészi tulajdonság levezetése a teljességi axiómából):**
*Minden $x \in \mathbb{R}$-hez létezik olyan $n \in \mathbb{N}$, amelyre $n > x$.*
*Bizonyítás (indirekt):* Tegyük fel, hogy $\mathbb{N}$ felülről korlátos (van $x \in \mathbb{R}$, amelyre $\forall n \in \mathbb{N} : n \le x$). Mivel $\mathbb{N} \neq \emptyset$, a teljességi axióma szerint létezik $s = \sup \mathbb{N} \in \mathbb{R}$. Ekkor $s - 1 < s$ már nem lehet felső korlátja $\mathbb{N}$-nek, tehát létezik olyan $n \in \mathbb{N}$, amelyre $n > s - 1$. Ám akkor $n + 1 \in \mathbb{N}$ és $n + 1 > s$, ami ellentmond annak, hogy $s$ felső korlátja $\mathbb{N}$-nek! $\blacksquare$

**2. Tétel ($\mathbb{Q}$ sűrűsége $\mathbb{R}$-ben):**
*Bármely $a < b$ valós számokhoz létezik $q \in \mathbb{Q}$, amelyre $a < q < b$.*
*Bizonyítás:* Mivel $b - a > 0$, az arkhimédészi tulajdonság miatt létezik $n \in \mathbb{N}$, amelyre $n > \frac{1}{b - a}$, vagyis $\frac{1}{n} < b - a$. Tekintsük a $k \in \mathbb{Z}$ egészekhez tartozó $\frac{k}{n}$ törteket: mivel az egészek felülről és alulról sem korlátosak, létezik a legkisebb olyan $m \in \mathbb{Z}$ egész, amelyre $\frac{m}{n} > a$. Ekkor $m - 1$-re már $\frac{m-1}{n} \le a$, így
$$a < \frac{m}{n} = \frac{m - 1}{n} + \frac{1}{n} \le a + \frac{1}{n} < a + (b - a) = b.$$
Tehát $q = \frac{m}{n} \in \mathbb{Q}$ kielégíti az $a < q < b$ feltételt. $\blacksquare$

**3. Miért különleges az (h) rész?**
A $\{q \in \mathbb{Q} : q \le \sqrt{2}\}$ halmaz pontosan azt mutatja meg, hogy a racionális számok $\mathbb{Q}$ teste **nem teljes**: bár $\mathbb{Q}$-ban felülről korlátos (pl. $2$ felső korlát), $\mathbb{Q}$-n belül nincs sem maximuma, sem legkisebb felső korlátja (mert a valós szuprémuma $\sqrt{2} \notin \mathbb{Q}$).
:::

---

## 6. feladat

Legyen $H$ egy valós számokból álló halmaz. A $H$ halmaz milyen tulajdonságait fejezik ki az alábbi állítások?

a) $(\forall x \in \mathbb{R})(\exists y \in H)(x < y)$;

b) $(\forall x \in H)(\exists y \in \mathbb{R})(x < y)$;

c) $(\forall x \in H)(\exists y \in H)(x < y)$.

**Megoldás.**

Vizsgáljuk meg a kvantorok pontos jelentését és tagadását mindhárom esetben!

### (a) $(\forall x \in \mathbb{R})(\exists y \in H)(x < y)$

- *Olvasata:* „Minden $x$ valós számhoz létezik olyan $y \in H$ elem, amely szigorúan nagyobb $x$-nél.”
- *Jelentése:* **$H$ felülről nem korlátos** (és szükségszerűen nem üres, hiszen $x = 0$-hoz is van $y \in H$).
- *Ellenőrzés tagadással:* A „$H$ felülről korlátos” állítás pontosan így szól:
  $$(\exists K \in \mathbb{R})(\forall y \in H)(y \le K).$$
  Ennek negációja (a kvantorok megfordulnak, a $y \le K$ reláció $y > K$-ra fordul):
  $$(\forall K \in \mathbb{R})(\exists y \in H)(y > K),$$
  ami az $x := K$ átnevezéssel pontosan az (a) állítás!

### (b) $(\forall x \in H)(\exists y \in \mathbb{R})(x < y)$

- *Olvasata:* „$H$ minden $x$ eleméhez létezik olyan $y$ valós szám, amely szigorúan nagyobb $x$-nél.”
- *Jelentése:* Ez **minden** $H \subseteq \mathbb{R}$ halmazra teljesül (ha $H = \emptyset$, üresen teljesül; ha $H \neq \emptyset$, akkor bármely $x \in H$-hoz választható $y = x + 1 \in \mathbb{R}$, és $x < x + 1$), tehát **semmit nem mond $H$-ról** (tautológia a $H \subseteq \mathbb{R}$ halmazokra).

### (c) $(\forall x \in H)(\exists y \in H)(x < y)$

- *Olvasata:* „$H$ minden $x$ eleméhez létezik egy másik, szintén $H$-beli $y$ elem, amely szigorúan nagyobb $x$-nél.”
- *Jelentése:* **$H$-nak nincs legnagyobb eleme (maximuma).**
  - *Példa:* $H = (0, 1)$ korlátos, de teljesíti a (c) tulajdonságot (minden $x \in (0, 1)$-hez $\frac{x+1}{2} \in (0, 1)$ és nagyobb nála). Tehát a (c) tulajdonság **gyengébb** az (a)-nál: minden felülről nem korlátos halmaznak nincs maximuma, de egy korlátos halmaznak is hiányozhat a maximuma!
  - *Megjegyzés a végességre:* Ha $H \neq \emptyset$ és teljesíti (c)-t, akkor $H$ szükségszerűen végtelen (hiszen egy nemüres véges valós halmaznak mindig van maximuma). Az üres halmaz ($H = \emptyset$) üresen teljesíti (c)-t (és valóban nincs maximuma).

::: elmelet
**Elméleti háttér — kvantoros állítások, tagadás és az üres halmaz.**

**1. A kvantorok tagadási szabálya:**
$$\neg\big(\forall x \in A : P(x)\big) \iff \exists x \in A : \neg P(x), \qquad \neg\big(\exists x \in A : P(x)\big) \iff \forall x \in A : \neg P(x).$$
Ügyeljünk arra, hogy a halmazbeli korlátozás ($\in A$) **nem tagadódik** (nem lesz $\notin A$ belőle), csak a belső állítás fordul át!
- „$H$-nak van maximuma”: $\exists m \in H\ \forall x \in H : x \le m$. Tagadása: $\forall m \in H\ \exists x \in H : x > m$ — az $m \leftrightarrow x$ és $x \leftrightarrow y$ betűcserével ez pontosan a (c) állítás!

**2. A kvantorok halmazának szerepe:**
Az (a), (b) és (c) képlet közötti egyetlen különbség az, hogy $x$ és $y$ az $\mathbb{R}$-ből vagy a $H$-ból fut-e. A (b)-ben $y \in \mathbb{R}$, és mivel $\mathbb{R}$-nek nincs maximuma, mindig található nagyobb valós szám — nem a $H$ tulajdonsága, hanem az $\mathbb{R}$ tulajdonsága miatt igaz.

**3. Miért fontos az analízisben?**
Ugyanez a többkvantoros szerkezet jelenik meg a határérték ($\forall \varepsilon > 0\ \exists N\ \forall n \ge N : |a_n - A| < \varepsilon$) és a folytonosság definíciójában; azok tagadása során pontosan ezeket a szabályokat alkalmazzuk (lásd 37. feladat).
:::

---

## 7. feladat

Legyen $A = (0, 1)$, $B = [-\sqrt{2}, \sqrt{2}]$,
$$C^+ = \left\{\frac{1}{2^n} + \frac{1}{2^m} : n \in \mathbb{N},\ m \in \mathbb{N}\right\}, \quad C^- = \left\{\frac{1}{2^n} - \frac{1}{2^m} : n \in \mathbb{N},\ m \in \mathbb{N}\right\},$$
$$D = \left\{\frac{1}{n} + m : n \in \mathbb{N},\ m \in \mathbb{N}\right\}, \quad E = \left\{\frac{1}{n} : n \in \mathbb{N}\right\}, \quad F = \left\{-\frac{1}{n} : n \in \mathbb{N}\right\}.$$
Határozzuk meg – amennyiben léteznek – a fenti halmazok szuprémumát, infimumát, maximumát, minimumát.

**Megoldás.**

A feladatban (a kurzus konvenciója szerint) $\mathbb{N} = \{1, 2, 3, \dots\}$.

### Összefoglaló táblázat

| Halmaz | $\inf$ | $\min$ | $\sup$ | $\max$ |
|:---|:---:|:---:|:---:|:---:|
| $A = (0, 1)$ | $0$ | nincs | $1$ | nincs |
| $B = [-\sqrt{2}, \sqrt{2}]$ | $-\sqrt{2}$ | $-\sqrt{2}$ | $\sqrt{2}$ | $\sqrt{2}$ |
| $C^+ = \{2^{-n} + 2^{-m}\}$ | $0$ | nincs | $1$ | $1$ |
| $C^- = \{2^{-n} - 2^{-m}\}$ | $-\frac{1}{2}$ | nincs | $\frac{1}{2}$ | nincs |
| $D = \{\frac{1}{n} + m\}$ | $1$ | nincs | $+\infty$ (nincs valós $\sup$) | nincs |
| $E = \{\frac{1}{n}\}$ | $0$ | nincs | $1$ | $1$ |
| $F = \{-\frac{1}{n}\}$ | $-1$ | $-1$ | $0$ | nincs |

### Részletes levezetés

1. **$A = (0, 1)$:**
   - *Alsó és felső korlátok:* minden $x \in A$-ra $0 < x < 1$, tehát $0$ alsó korlát és $1$ felső korlát.
   - *$\sup A = 1$, maximum nincs:* Bármely $s' < 1$ esetén ha $s' \le 0$, akkor $\frac{1}{2} \in A$ nagyobb $s'$-nél; ha $0 < s' < 1$, akkor $\frac{s' + 1}{2} \in (0, 1) = A$ nagyobb $s'$-nél. Tehát $1$ a legkisebb felső korlát ($\sup A = 1$), de $1 \notin A$, így maximum nincs.
   - *$\inf A = 0$, minimum nincs:* Szimmetrikusan bármely $t' > 0$-ra ha $t' < 1$, akkor $\frac{t'}{2} \in A$ kisebb $t'$-nél; $0 \notin A$, így minimum nincs.

2. **$B = [-\sqrt{2}, \sqrt{2}]$:**
   - Minden $x \in B$-re $-\sqrt{2} \le x \le \sqrt{2}$, és mindkét végpont eleme $B$-nek, ezért:
     $$\min B = \inf B = -\sqrt{2}, \qquad \max B = \sup B = \sqrt{2}.$$

3. **$C^+ = \left\{\frac{1}{2^n} + \frac{1}{2^m} : n, m \in \mathbb{N}\right\}$:**
   - *Szuprémum és maximum:* Mivel $n, m \ge 1$, ezért $2^n \ge 2$ és $2^m \ge 2$, így $\frac{1}{2^n} \le \frac{1}{2}$ és $\frac{1}{2^m} \le \frac{1}{2}$. Összeadva minden elemre:
     $$\frac{1}{2^n} + \frac{1}{2^m} \le \frac{1}{2} + \frac{1}{2} = 1.$$
     Az $n = 1, m = 1$ választással ez az érték fel is vétetik ($\frac{1}{2} + \frac{1}{2} = 1 \in C^+$), tehát **$\max C^+ = \sup C^+ = 1$**.
   - *Infimum és minimum:* Minden tag pozitív, így $0$ alsó korlátja $C^+$-nak ($\frac{1}{2^n} + \frac{1}{2^m} > 0$). Legyen $\varepsilon > 0$ tetszőleges! Mivel $2^n > n$ minden $n \in \mathbb{N}$-re, az arkhimédészi tulajdonság szerint van olyan $n \in \mathbb{N}$, amelyre $n > \frac{2}{\varepsilon}$, és ekkor:
     $$0 < \frac{1}{2^n} + \frac{1}{2^n} = \frac{2}{2^n} < \frac{2}{n} < \varepsilon.$$
     Így egyetlen pozitív szám sem lehet alsó korlát, tehát **$\inf C^+ = 0$**. Mivel $0 \notin C^+$ (két pozitív szám összege mindig pozitív), **minimum nincs**.

4. **$C^- = \left\{\frac{1}{2^n} - \frac{1}{2^m} : n, m \in \mathbb{N}\right\}$:**
   - *Szuprémum és maximum:* Mivel $\frac{1}{2^n} \le \frac{1}{2}$ és $\frac{1}{2^m} > 0$, minden elemre:
     $$\frac{1}{2^n} - \frac{1}{2^m} < \frac{1}{2^n} \le \frac{1}{2}.$$
     Tehát $\frac{1}{2}$ szigorú felső korlátja $C^-$-nak (így $\frac{1}{2} \notin C^-$, tehát **maximum nincs**). Mutassuk meg, hogy $\sup C^- = \frac{1}{2}$: adott $\varepsilon > 0$-hoz válasszunk az arkhimédészi tulajdonsággal olyan $m \in \mathbb{N}$-et, amelyre $m > \frac{1}{\varepsilon}$ (ekkor $\frac{1}{2^m} < \frac{1}{m} < \varepsilon$). Ekkor $n = 1$-gyel a $C^-$-beli $\frac{1}{2} - \frac{1}{2^m}$ elemre:
     $$\frac{1}{2} - \frac{1}{2^m} > \frac{1}{2} - \varepsilon.$$
     Tehát semmilyen $\frac{1}{2}$-nél kisebb szám nem felső korlát, vagyis **$\sup C^- = \frac{1}{2}$**.
   - *Infimum és minimum:* Vegyük észre a szimmetriát: $x = \frac{1}{2^n} - \frac{1}{2^m} \in C^- \iff -x = \frac{1}{2^m} - \frac{1}{2^n} \in C^-$, azaz $C^- = -C^-$. Ezért **$\inf C^- = -\sup C^- = -\frac{1}{2}$**, és mivel $-\frac{1}{2} \notin C^-$ (hiszen $\frac{1}{2^n} - \frac{1}{2^m} > -\frac{1}{2}$), **minimum nincs**.

5. **$D = \left\{\frac{1}{n} + m : n, m \in \mathbb{N}\right\}$:**
   - *Infimum és minimum:* Minden $n, m \ge 1$-re $\frac{1}{n} > 0$ és $m \ge 1$, tehát $\frac{1}{n} + m > 1$. Az $1$ tehát alsó korlát, de $1 \notin D$, így **minimum nincs**. Adott $\varepsilon > 0$-hoz az arkhimédészi tulajdonság szerint van $n \in \mathbb{N}$ úgy, hogy $\frac{1}{n} < \varepsilon$; ekkor $m = 1$-gyel az $1 + \frac{1}{n} \in D$ elemre $1 + \frac{1}{n} < 1 + \varepsilon$. Tehát $1$-nél nagyobb alsó korlát nincs: **$\inf D = 1$**.
   - *Szuprémum és maximum:* Bármely $K \in \mathbb{R}$-hez van olyan $m \in \mathbb{N}$, amelyre $m > K$, és akkor $1 + m \in D$ nagyobb $K$-nál. Tehát $D$ felülről nem korlátos: valós szuprémuma és **maximuma nincs** (a bővített számegyenesen $\sup D = +\infty$).

6. **$E = \left\{\frac{1}{n} : n \in \mathbb{N}\right\}$:**
   - Az 5. d) feladat alapján $0 < \frac{1}{n} \le 1$, így **$\max E = \sup E = 1$**, **$\inf E = 0$**, és **minimum nincs**.

7. **$F = \left\{-\frac{1}{n} : n \in \mathbb{N}\right\} = -E$:**
   - Minden elemre $-1 \le -\frac{1}{n} < 0$. Az $n = 1$-re kapott $-1$ eleme $F$-nek, így **$\min F = \inf F = -1$**. A $0$ szigorú felső korlát ($0 \notin F$), és adott $\varepsilon > 0$-hoz van $n > \frac{1}{\varepsilon} \implies -\frac{1}{n} > -\varepsilon$, tehát **$\sup F = 0$**, és **maximum nincs**.

::: elmelet
**Elméleti háttér és bizonyítás — a szuprémum/infimum $\varepsilon$-os jellemzése és a tükrözési szabály.**

**1. Tétel (A szuprémum és infimum $\varepsilon$-os kritériuma):**
*Legyen $\emptyset \neq H \subseteq \mathbb{R}$. Ekkor $s = \sup H$ pontosan akkor, ha:*
1. $\forall x \in H : x \le s$ *($s$ felső korlát), és*
2. $\forall \varepsilon > 0\ \exists x \in H : x > s - \varepsilon$ *(semmilyen $s$-nél kisebb szám nem felső korlát).*

*Hasonlóan $t = \inf H$ pontosan akkor, ha $\forall x \in H : x \ge t$ és $\forall \varepsilon > 0\ \exists x \in H : x < t + \varepsilon$.*
*Bizonyítás:* Ha $s$ felső korlát, akkor pontosan akkor a legkisebb, ha minden $s' < s$ számra van $x \in H$, amelyre $x > s'$. Az $\varepsilon = s - s' > 0$ jelöléssel ez pontosan a (2) feltétel. $\blacksquare$

**2. Tétel (Tükrözés: $\inf(-H) = -\sup H$):**
*Ha $\emptyset \neq H \subseteq \mathbb{R}$ felülről korlátos, akkor $-H = \{-x : x \in H\}$ alulról korlátos, és $\inf(-H) = -\sup H$.*
*Bizonyítás:* Legyen $s = \sup H$. Ekkor $\forall x \in H : x \le s \iff -x \ge -s$, tehát $-s$ alsó korlátja $-H$-nak. Ha $t' > -s$, akkor $-t' < s$, így van $x \in H$, hogy $x > -t' \iff -x < t'$, vagyis $t'$ nem alsó korlátja $-H$-nak. Ezért $\inf(-H) = -s$. $\blacksquare$
*(Ezért adta $F = -E$ és $C^- = -C^-$ azonnal a másik oldali határt!)*

**3. Kapcsolat az összeghalmazokkal (17. feladat előképe):**
Ha $E' = \{2^{-n} : n \in \mathbb{N}\}$, akkor $\sup E' = \frac{1}{2}$ és $\inf E' = 0$. Mivel $C^+ = E' + E'$ és $C^- = E' + (-E')$, a $\sup(A + B) = \sup A + \sup B$ szabály szerint rögtön $\sup C^+ = \frac{1}{2} + \frac{1}{2} = 1$, $\sup C^- = \frac{1}{2} + 0 = \frac{1}{2}$ és $\inf C^- = 0 - \frac{1}{2} = -\frac{1}{2}$.
:::

---

## 8. feladat

Legyen $A \cap B \neq \emptyset$. Mit tudunk mondani $\sup A$, $\sup B$ és $\sup(A \cup B)$, $\sup(A \cap B)$, illetve $\sup(A \setminus B)$ kapcsolatáról?

**Megoldás.**

Mivel $A \cap B \neq \emptyset$, ezért $A \neq \emptyset$, $B \neq \emptyset$ és $A \cup B \neq \emptyset$, így $\sup A$, $\sup B$, $\sup(A \cup B)$ és $\sup(A \cap B)$ mindig értelmezett (véges valós számok, vagy felülről nem korlátos esetben $+\infty$).

### 1. Az unió szuprémuma: $\sup(A \cup B) = \max\{\sup A, \sup B\}$

- *Korlátos eset (mind $A$, mind $B$ felülről korlátos):*
  Jelölje $s = \max\{\sup A, \sup B\}$.
  1. **$s$ felső korlátja $A \cup B$-nek:** Bármely $x \in A \cup B$ esetén vagy $x \in A$, ekkor $x \le \sup A \le s$; vagy $x \in B$, ekkor $x \le \sup B \le s$. Tehát minden $x \in A \cup B$-re $x \le s$.
  2. **$s$ a legkisebb felső korlát:** Legyen $\varepsilon > 0$. Szimmetria miatt feltehetjük, hogy $s = \sup A$ (a másik eset ugyanígy megy). Ekkor a szuprémum $\varepsilon$-os tulajdonsága miatt létezik $a \in A$, amelyre $a > \sup A - \varepsilon = s - \varepsilon$. Mivel $A \subseteq A \cup B$, azért $a \in A \cup B$ is teljesül! Tehát $s - \varepsilon$ nem felső korlátja $A \cup B$-nek.
  Így $\sup(A \cup B) = s = \max\{\sup A, \sup B\}$.
- *Nem korlátos eset:* Ha $A$ vagy $B$ felülről nem korlátos, akkor $A \cup B \supseteq A, B$ sem felülről korlátos, így mindkét oldal $+\infty$ (a bővített számegyenes konvenciójával $\max\{\sup A, \sup B\} = +\infty$).

### 2. A metszet szuprémuma: $\sup(A \cap B) \le \min\{\sup A, \sup B\}$

- *Bizonyítás:* Mivel $A \cap B \subseteq A$, ha $A$ felülről korlátos, akkor $\sup A$ felső korlátja $A \cap B$-nek is, ezért a *legkisebb* felső korlátra $\sup(A \cap B) \le \sup A$ (ha pedig $\sup A = +\infty$, ez triviálisan igaz). Ugyanígy $A \cap B \subseteq B \implies \sup(A \cap B) \le \sup B$. Így szükségképpen
  $$\sup(A \cap B) \le \min\{\sup A, \sup B\}.$$
- *Egyenlőség nem mindig áll:* Lehet egyenlőség is (pl. $A = B = \{1\} \implies 1 = 1$), de szigorúan kisebb is lehet:
  - $A = \{0, 2\}$, $B = \{0, 3\}$ esetén $A \cap B = \{0\}$, így $\sup(A \cap B) = 0 < 2 = \min\{\sup A, \sup B\}$.
  - Sőt még az is lehet, hogy $A$ és $B$ sem korlátos ($\sup A = \sup B = +\infty$), mégis $A \cap B$ korlátos: pl. $A = \{0\} \cup [1, +\infty)$ és $B = \{0\} \cup (-\infty, -1]$ esetén $\sup(A \cap B) = 0 < +\infty$.

### 3. A különbség szuprémuma: $\sup(A \setminus B)$

- Először is előfordulhat, hogy **$A \setminus B = \emptyset$** (pontosan akkor, ha $A \subseteq B$, pl. $A = \{1\}$, $B = \{1, 2\}$): ekkor $\sup(A \setminus B)$ **nem értelmezett** (üres halmaznak nincs szuprémuma, vagy konvenció szerint $-\infty$).
- Ha **$A \setminus B \neq \emptyset$**, akkor $A \setminus B \subseteq A$ miatt:
  $$\sup(A \setminus B) \le \sup A.$$
  Itt is előfordulhat egyenlőség és szigorú egyenlőtlenség is:
  - $A = \{1, 3\}$, $B = \{1\} \implies A \setminus B = \{3\}$, így $\sup(A \setminus B) = 3 = \sup A$.
  - $A = \{1, 2\}$, $B = \{2\} \implies A \setminus B = \{1\}$, így $\sup(A \setminus B) = 1 < 2 = \sup A$.
  - $\sup B$-hez képest tetszőleges lehet a viszony: az első példában $\sup(A \setminus B) = 3 > 1 = \sup B$, a másodikban $\sup(A \setminus B) = 1 < 2 = \sup B$, és ha $A = \{1, 2\}$, $B = \{1\}$, akkor $\sup(A \setminus B) = 2 > 1 = \sup B$.
- *További pontos kapcsolat:* Ha $A \setminus B \neq \emptyset$, akkor $A = (A \setminus B) \cup (A \cap B)$ felbontásra az 1. pontot alkalmazva:
  $$\sup A = \max\{\sup(A \setminus B),\ \sup(A \cap B)\}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — a szuprémum monotonitása, miért nincs szükség $A \cap B \neq \emptyset$-re az uniónál, és végtelen unió.**

**1. Tétel (A szuprémum monotonitása):**
*Ha $\emptyset \neq X \subseteq Y \subseteq \mathbb{R}$, akkor $\sup X \le \sup Y$ és $\inf X \ge \inf Y$ (a bővített számegyenesen is).*
*Bizonyítás:* Ha $Y$ felülről nem korlátos, $\sup Y = +\infty \ge \sup X$. Ha $Y$ felülről korlátos, akkor $\forall x \in X : x \in Y \implies x \le \sup Y$, tehát $\sup Y$ felső korlátja $X$-nek. Mivel $\sup X$ az $X$ *legkisebb* felső korlátja, $\sup X \le \sup Y$. Az infimumra analóg módon (vagy a $-\sup(-X)$ szabállyal) adódik. $\blacksquare$

**2. Miért szerepelt az $A \cap B \neq \emptyset$ feltétel a feladatban?**
Azért, hogy $\sup(A \cap B)$ biztosan értelmezett legyen (hiszen üres halmaznak nincs valós szuprémuma). Az unióra vonatkozó $\sup(A \cup B) = \max\{\sup A, \sup B\}$ azonosság már akkor is érvényes, ha csak $A \neq \emptyset$ és $B \neq \emptyset$.

**3. Kapcsolat az infimumokkal és a limesz szuperiorral:**
- Az infimumokra az egyenlőtlenségek iránya megfordul: $\inf(A \cup B) = \min\{\inf A, \inf B\}$ és $\inf(A \cap B) \ge \max\{\inf A, \inf B\}$.
- Az $\sup(A \cup B) = \max\{\sup A, \sup B\}$ azonosság indukcióval bármely véges számú halmaz uniójára igaz. Végtelen sok halmaz uniójára pedig $\sup\left(\bigcup_{i \in I} A_i\right) = \sup_{i \in I} (\sup A_i)$ (ahol $\max$ helyett $\sup$ áll, mert a szuprémumok sorozatának nem feltétlenül van maximuma, sőt $+\infty$ is lehet).
:::

---

## 9*. feladat

A négyzetrácspontokon egy bolha ugrál. Az origóból indul, és egyforma hosszú és egyforma irányú ugrásokat hajt végre. Minden ugrás után mi rácsaphatunk egy rácspontra. Van-e olyan stratégia, amivel biztosan le tudjuk csapni?

**Megoldás.**

**Igen, létezik ilyen nyerő stratégia.**

### A probléma matematikai modellje

A bolha az origóból, $(0, 0)$-ból indul, és minden ugrása egyforma hosszú és egyforma irányú, ráadásul rácspontokról rácspontokra ugrik. Ez azt jelenti, hogy létezik egy rögzített, de számunkra **ismeretlen** $\mathbf{v} = (a, b) \in \mathbb{Z}^2$ ugrásvektor úgy, hogy a bolha pontosan az $n$-edik ugrás után az
$$P_n = n \cdot \mathbf{v} = (na, nb)$$
rácspontban tartózkodik ($n = 1, 2, 3, \dots$).

A mi dolgunk az, hogy előre megadjunk egy $C_1, C_2, C_3, \dots \in \mathbb{Z}^2$ ütéssorozatot (az $n$-edik ugrás után a $C_n$ rácspontra csapunk) úgy, hogy *bármely* $\mathbf{v} \in \mathbb{Z}^2$ esetén létezzen olyan $n \in \mathbb{N}$ lépésszám, amelyre $C_n = n \cdot \mathbf{v}$.

### A nyerő stratégia konstruálása

1. **A lehetséges ugrásvektorok felsorolása:**
   A $\mathbb{Z}^2 = \{(a, b) : a, b \in \mathbb{Z}\}$ halmaz **megszámlálhatóan végtelen**, ezért elemeit fel tudjuk sorolni egy végtelen sorozatban:
   $$\mathbf{v}_1, \mathbf{v}_2, \mathbf{v}_3, \dots$$
   úgy, hogy a $\mathbb{Z}^2$ halmaz minden egyes rácspontja szerepeljen ebben a listában.
   *Konkrét felsorolás (növekvő „négyzetes héjak”, azaz $\max(|a|, |b|) = r$ szerint):*
   - $r = 0$: $(0, 0)$ ($1$ pont),
   - $r = 1$: $(-1, -1), (0, -1), (1, -1), (1, 0), (1, 1), (0, 1), (-1, 1), (-1, 0)$ ($8$ pont),
   - általában az $r$-edik négyzetes kereten $8r$ rácspont van ($r \ge 1$), ezeket rögzített sorrendben (pl. az óramutató járásával ellentétesen) egymás után írjuk.
   Minden $(a, b) \in \mathbb{Z}^2$ ráesik a $r = \max(|a|, |b|)$ héjra, előtte csak véges sok ($1 + \sum_{k=1}^{r-1} 8k = (2r-1)^2$) pont áll, tehát véges sok lépés után biztosan sorra kerül!

2. **Az ütéssorozat megadása:**
   Az $n$-edik ugrás után ($n = 1, 2, 3, \dots$) csapjunk le a
   $$C_n = n \cdot \mathbf{v}_n$$
   pontra! (Azaz az $n$-edik lépésben azt feltételezzük, hogy a bolha ugrásvektora $\mathbf{v}_n$, és ott csapunk le, ahol e hipotézis szerint az $n$-edik ugrás után lennie kell.)

3. **Bizonyítás, hogy biztosan eltaláljuk a bolhát:**
   Mivel a bolha valódi $\mathbf{v} \in \mathbb{Z}^2$ ugrásvektora benne van a listánkban, létezik olyan $K \in \mathbb{N}$ sorszám, amelyre $\mathbf{v} = \mathbf{v}_K$.
   Ekkor a $K$-adik ugrás után a bolha helye:
   $$P_K = K \cdot \mathbf{v} = K \cdot \mathbf{v}_K = C_K,$$
   vagyis a $K$-adik csapásunk **pontosan** eltalálja a bolhát! $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — megszámlálható halmazok és a „hipotézis-tesztelő” stratégia.**

**1. Tétel (Megszámlálható halmazok Descartes-szorzata):**
*Ha $A$ és $B$ megszámlálható halmazok, akkor $A \times B$ is megszámlálható.*
*Bizonyítás $\mathbb{N} \times \mathbb{N}$-re:* A Cantor-féle átlós felsorolás szerint $(i, j) \mapsto \frac{(i + j - 2)(i + j - 1)}{2} + i$ bijekció $\mathbb{N} \times \mathbb{N}$ és $\mathbb{N}$ között. Mivel $\mathbb{Z}$ megszámlálható ($0, 1, -1, 2, -2, \dots$ bijekció $\mathbb{N} \to \mathbb{Z}$), két megszámlálható halmaz szorzata, $\mathbb{Z} \times \mathbb{Z} = \mathbb{Z}^2$ is megszámlálható! $\blacksquare$

**2. Mi változna, ha általánosítanánk a feladatot?**
- *Mi van, ha a bolha nem az origóból, hanem egy ismeretlen $P_0 \in \mathbb{Z}^2$ rácspontból indul?* A helye $P_n = P_0 + n\mathbf{v}$, így a hipotézis egy $(P_0, \mathbf{v}) \in \mathbb{Z}^2 \times \mathbb{Z}^2 = \mathbb{Z}^4$ négyes. Mivel $\mathbb{Z}^4$ szintén megszámlálható, ugyanezzel a módszerrel lecsapható!
- *Mi van, ha a bolha nem csak rácspontokra, hanem tetszőleges valós $\mathbf{v} \in \mathbb{R}^2$ vektorral ugrálhatna (vagy az ugrásonként választhatna két irány közül)?* Ekkor a lehetséges pályák halmaza **nem megszámlálható** ($\mathfrak{c}$ számosságú, illetve $2^{\aleph_0}$ számosságú). Ilyenkor egy megszámlálhatóan sok csapásból álló $C_1, C_2, \dots$ stratégia **soha nem tudja** garantálni a találatot (hiszen a $\{C_n / n : n \in \mathbb{N}\}$ halmaz megszámlálható, így marad olyan $\mathbf{v} \in \mathbb{R}^2$, amely nincs benne!). Ez élesen megmutatja a megszámlálható ($\aleph_0$) és a kontinuum ($\mathfrak{c}$) számosság közötti szakadékot.
:::

---

## 10*. feladat

A derékszögű koordinátarendszerben bizonyos rácspontokat megmérgeztek úgy, hogy minden $n$-re az $x + y \le n$ tartományban legfeljebb $n$ mérgezett pont van. Egy bolha az origóból indulva ugrál, mindig vagy a $(0, 1)$, vagy az $(1, 0)$ vektorral ugrik. Bizonyítsuk be, hogy létezik olyan végtelen útvonal, ami elkerüli a mérgezett pontokat.

**Megoldás.**

*(Megjegyzés: Mivel a bolha az origóból indul és mindig jobbra $(1, 0)$ vagy felfelé $(0, 1)$ ugrik, csak a nemnegatív koordinátájú $\mathbb{N}_0^2 = \{(x, y) \in \mathbb{Z}^2 : x \ge 0,\ y \ge 0\}$ rácspontokra juthat el; a feladat feltétele a pozitív síknegyedre, az $x, y \ge 0,\ x + y \le n$ tartományra vonatkozik.)*

### 1. Előkészületek: átlók és elérhető biztonságos pontok

Minden $n \ge 0$ egészre jelölje $D_n$ az $n$-edik átló rácspontjait:
$$D_n = \{(x, y) \in \mathbb{Z}^2 : x \ge 0,\ y \ge 0,\ x + y = n\}.$$
A $D_n$ halmaznak pontosan $n + 1$ eleme van: $(0, n), (1, n - 1), \dots, (n, 0)$. A bolha minden ugrással növeli az $x + y$ összeget $1$-gyel, tehát $n$ ugrás után pontosan a $D_n$ átlón van.

Jelölje $p_n$ a $D_n$ átlón található mérgezett pontok számát. A feladat feltétele szerint minden $n \ge 0$-ra:
$$p_0 + p_1 + \dots + p_n \le n.$$
Speciálisan $n = 0$-ra $p_0 \le 0 \implies p_0 = 0$, tehát az origó $(0, 0)$ biztosan **nem mérgezett**.

Jelölje $R_n \subseteq D_n$ azon *biztonságos* (nem mérgezett) pontok halmazát, amelyekbe a bolha eljuthat az origóból megengedett ugrásokkal, mérgezett pont érintése nélkül.

### 2. Az elérhető pontok számának alsó becslése (indukció)

**Állítás:** Minden $n \ge 0$-ra
$$|R_n| \ge (n + 1) - (p_0 + p_1 + \dots + p_n) \ge 1.$$

*Bizonyítás $n$ szerinti teljes indukcióval:*
- **Kezdőlépés ($n = 0$):** $R_0 = \{(0, 0)\}$, így $|R_0| = 1 = (0 + 1) - p_0$. Igaz.
- **Indukciós lépés ($n \to n + 1$):** Tegyük fel, hogy az állítás igaz $n$-re, így különösen $r = |R_n| \ge 1$. Soroljuk fel $R_n$ pontjait $x$-koordinátáik szerint szigorúan növekvő sorrendben:
  $$(x_1, n - x_1),\ (x_2, n - x_2),\ \dots,\ (x_r, n - x_r), \qquad \text{ahol } x_1 < x_2 < \dots < x_r.$$
  Minden $R_n$-beli $(x_i, y_i)$ pontból a bolha egy lépéssel eljuthat a $(x_i, y_i + 1) \in D_{n+1}$ (felfelé ugrás, $x$-koordináta $x_i$) és az $(x_i + 1, y_i) \in D_{n+1}$ (jobbra ugrás, $x$-koordináta $x_i + 1$) pontokba.
  Nézzük meg, legalább hány különböző $D_{n+1}$-beli pont érhető így el! Az $x$-koordináták között biztosan szerepel az
  $$x_1 < x_2 < \dots < x_r < x_r + 1$$
  sorozat — ez $r + 1$ darab **páronként különböző** $x$-koordináta (mert $x_r + 1 > x_r$), így legalább $r + 1$ különböző pont érhető el $D_{n+1}$-en!
  Ezek közül legfeljebb $p_{n+1}$ lehet mérgezett, tehát a biztonságosan elérhető pontok száma:
  $$|R_{n+1}| \ge (r + 1) - p_{n+1} \ge \big((n + 1) - (p_0 + \dots + p_n)\big) + 1 - p_{n+1} = (n + 2) - (p_0 + \dots + p_{n+1}).$$
  Mivel a feladat feltétele szerint $p_0 + \dots + p_{n+1} \le n + 1$, azért $|R_{n+1}| \ge (n + 2) - (n + 1) = 1$. Az indukció befejeződött.

### 3. Áttérés véges utakból végtelen útra (König-lemma)

Az előző pont megmutatta, hogy **minden** $n \ge 0$-ra $R_n \neq \emptyset$, vagyis minden véges $n$-edik átlóig létezik legalább egy biztonságos út. Ebből még nem következik közvetlenül egyetlen végtelen út létezése (hiszen a különböző $n$-ekhez tartozó utak különbözők lehetnek).

Nevezzünk egy elérhető $P \in R_k$ pontot **jónak**, ha $P$-ből indulva tetszőlegesen magas $N \ge k$ átlóig el lehet jutni biztonságos úton.
1. **Az origó $(0, 0)$ jó:** mert minden $N \ge 0$-ra $R_N \neq \emptyset$, és minden $R_N$-beli pontba az origóból vezet biztonságos út.
2. **Minden jó pontnak van jó gyereke:** Legyen $P \in R_k$ jó pont. $P$-ből legfeljebb két szomszédos biztonságos pontba lehet ugrani a $D_{k+1}$ átlón (legyenek ezek $Q_1$ és esetleg $Q_2$). Ha egyikük sem volna jó, akkor létezne olyan $N_1$ és $N_2$, hogy $Q_1$-ből nem lehet eljutni $D_{N_1}$-re, $Q_2$-ből pedig nem lehet eljutni $D_{N_2}$-re. Akkor viszont $P$-ből sem lehetne eljutni $D_{\max\{N_1, N_2\}}$-re (mivel minden $P$-ből induló út $Q_1$-en vagy $Q_2$-n halad át), ami ellentmond annak, hogy $P$ jó! (Ha $P$-ből egyetlen biztonságos pont sem nyílna $D_{k+1}$-ben, $P$-ből még a $(k+1)$-edik átlóra sem lehetne eljutni.)

Ezzel eljárást kaptunk: induljunk a jó $P_0 = (0, 0)$ pontból, és minden $k$-adik lépésben ugorjunk a jó $P_k$-ból az egyik jó $P_{k+1} \in R_{k+1}$ szomszédjába! Az így kapott $P_0, P_1, P_2, \dots$ végtelen útvonal minden pontja biztonságos. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a König-féle végtelenségi lemma és a kompaktság analízisbeli analógiája.**

**1. Tétel (König-lemma végesen elágazó végtelen fákra):**
*Ha egy gyökeres fa végtelen sok csúcsot tartalmaz, és minden csúcsának csak véges sok közvetlen leszármazottja (gyereke) van, akkor a fában létezik a gyökérből kiinduló végtelen út.*
*Bizonyítás:* A gyökérből végtelen sok csúcs érhető el a fában. Mivel a gyökérnek véges sok gyereke van, és véges sok véges halmaz uniója véges volna, legalább az egyik gyerek részfájának is végtelen sok csúcsa kell legyen. Lépjünk erre a gyerekre, és ismételjük meg a választást rekurzívan! Így egy végtelen ágat kapunk. $\blacksquare$

**2. Miért nem triviális az átmenet a 2. pontból a 3. pontba?**
Ha egy fa **végtelenül elágazhatna**, a „minden mélységbe le lehet jutni” állításból még **nem** következne végtelen út! Példa: egy gyökérből induljon az $n$-edik gyerekhez egy $n$ hosszúságú egyenes út ($n = 1, 2, 3, \dots$). Ekkor bármilyen $N$ szintre le lehet jutni, még sincs végtelen út! A kulcs az, hogy a bolha lépéseinél minden pontból legfeljebb $2$ elágazás van (**véges elágazás**).

**3. Kapcsolat az analízissel (Bolzano–Weierstrass-tétel):**
A König-lemma valójában ugyanannak a **kompaktsági elvnek** a diszkrét párja, mint a Bolzano–Weierstrass-tétel bizonyítása az intervallumfelezéssel: a $[a, b]$ intervallumban végtelen sok tag van, két félre vágjuk, legalább az egyikben végtelen sok tag van — oda lépünk tovább, és így végtelen ágat (konvergens részsorozatot) kapunk.
:::

---

## Röpzhra

Háromszög-egyenlőtlenség, felső/alsó korlát, korlátos halmaz, min, max, teljességi tulajdonság/axióma, Arkhimédész-féle tulajdonság/axióma.
