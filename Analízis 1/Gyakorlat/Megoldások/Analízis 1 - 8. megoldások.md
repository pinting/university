# Analízis 1 – 8. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Évfolyamzh:** november 3-a kedd, 10:00–12:00, helyszín: Északi Tömb 0.83 Eötvös terem (keddi előadás helyszíne).

Alapfogalmak és tételek a feladatsorhoz:
- **Periodikus függvény:** Egy $p \neq 0$ szám az $f : \mathbb{R} \to \mathbb{R}$ függvény **periódusa**, ha $\forall x \in \mathbb{R} : f(x + p) = f(x)$.
- **Konvex és konkáv függvény:** Egy $f : I \to \mathbb{R}$ függvény **konvex** az $I$ intervallumon, ha $\forall x, y \in I,\ \forall \lambda \in [0, 1] : f(\lambda x + (1 - \lambda)y) \le \lambda f(x) + (1 - \lambda)f(y)$ (szigorúan konvex, ha $x \neq y$ és $\lambda \in (0, 1)$ esetén $<$ áll). **Konkáv**, ha $-f$ konvex.
- **Különbségi hányados (húrmeredekség):** $f$ pontosan akkor (szigorúan) konvex $I$-n, ha minden rögzített $a \in I$-re az $m_a(x) = \dfrac{f(x) - f(a)}{x - a}$ függvény (szigorúan) monoton növekvő $I \setminus \{a\}$-n.
- **Torlódási pont:** $a \in \mathbb{R}$ a $H \subseteq \mathbb{R}$ halmaz **torlódási pontja**, ha $a$ minden pontozott környezete tartalmaz $H$-beli pontot (ekvivalensen: van $a$-hoz tartó $H \setminus \{a\}$-beli sorozat).
- **Függvény határértéke (Cauchy-definíció):** Legyen $a$ a $D(f)$ értelmezési tartomány torlódási pontja. $\lim_{x \to a} f(x) = b \in \mathbb{R}$, ha
  $$\forall \varepsilon > 0\ \exists \delta > 0\ \forall x \in D(f) : \big(0 < |x - a| < \delta \implies |f(x) - b| < \varepsilon\big).$$

---

## 76. feladat

Van-e olyan nem konstans függvény, ami minden racionális szám szerint periodikus? Hát minden irracionális szám szerint?

**Megoldás.**

### 1. Minden racionális szám szerint periodikus nem konstans függvény: **VAN**

Tekintsük a híres **Dirichlet-függvényt**:
$$D(x) = \begin{cases} 1, & \text{ha } x \in \mathbb{Q}, \\ 0, & \text{ha } x \notin \mathbb{Q}. \end{cases}$$
- **Nem konstans:** Például $D(0) = 1$, míg $D(\sqrt{2}) = 0$.
- **Minden $q \in \mathbb{Q} \setminus \{0\}$ periódusa:** Ha $x \in \mathbb{Q}$, akkor $x + q \in \mathbb{Q}$ (mert $\mathbb{Q}$ zárt az összeadásra), tehát $D(x + q) = 1 = D(x)$. Ha $x \notin \mathbb{Q}$, akkor $x + q \notin \mathbb{Q}$ (különben $x = (x + q) - q \in \mathbb{Q}$ volna), tehát $D(x + q) = 0 = D(x)$.
Így minden $q \in \mathbb{Q}$-ra és minden $x \in \mathbb{R}$-re $D(x + q) = D(x)$.

### 2. Minden irracionális szám szerint periodikus nem konstans függvény: **NINCS**

Bizonyítsuk be, hogy ha egy $f : \mathbb{R} \to \mathbb{R}$ függvénynek minden irracionális szám periódusa, akkor $f$ szükségszerűen **konstans**, azaz $f(y) = f(x)$ minden $x, y \in \mathbb{R}$-re!

Legyenek $x, y \in \mathbb{R}$ tetszőlegesek, és tekintsük a különbségüket: $d = y - x$.
- **1. eset: $d$ irracionális ($d \notin \mathbb{Q}$).**
  Ekkor $d$ maga is periódusa $f$-nek, tehát:
  $$f(y) = f(x + d) = f(x).$$
- **2. eset: $d$ racionális ($d \in \mathbb{Q}$).**
  Írjuk fel $d$-t két irracionális szám összegeként! Vegyük például $p_1 = \sqrt{2}$ és $p_2 = d - \sqrt{2}$ számokat:
  - $p_1 = \sqrt{2} \notin \mathbb{Q}$ (irracionális),
  - $p_2 = d - \sqrt{2} \notin \mathbb{Q}$ (mert $d \in \mathbb{Q}$ és $\sqrt{2} \notin \mathbb{Q}$, így különbségük irracionális).
  Mivel $p_1$ és $p_2$ is periódusa $f$-nek, kétszer alkalmazva a periodicitást:
  $$f(y) = f(x + d) = f\big((x + \sqrt{2}) + (d - \sqrt{2})\big) = f(x + \sqrt{2}) = f(x).$$

Mindkét esetben $f(y) = f(x)$ (például $x = 0$-ra $f(y) = f(0)$ minden $y \in \mathbb{R}$-re), tehát $f$ konstans. $\blacksquare$

::: elmelet
**Elméleti háttér — a periódusok csoportja és a két ellentétes eset.**

**1. A periódusok halmaza additív részcsoport:**
Ha $P_f = \{p \in \mathbb{R} : \forall x\ f(x + p) = f(x)\}$, akkor $0 \in P_f$, továbbá ha $p, r \in P_f$, akkor $p + r \in P_f$ és $-p \in P_f$ (mert $f(x - p) = f((x - p) + p) = f(x)$).
- Ha $P_f \supseteq \mathbb{Q}$, akkor $P_f = \mathbb{Q}$ megengedett, mert $\mathbb{Q}$ valódi additív részcsoportja $\mathbb{R}$-nek (ezért létezik nem konstans $\mathbb{Q}$-periodikus függvény, mint $D(x)$!).
- Ha viszont $P_f \supseteq \mathbb{R} \setminus \mathbb{Q}$, akkor $P_f$ olyan részcsoport, amely tartalmazza $\mathbb{R} \setminus \mathbb{Q}$-t — és mivel minden racionális szám előáll két irracionális összegeként ($q = \sqrt{2} + (q - \sqrt{2})$), az irracionálisok *generálják* az egész $\mathbb{R}$-t ($P_f = \mathbb{R}$), így csak a konstans függvények maradnak!

**2. Folytonos függvényekre még erősebb állítás igaz:**
Ha $f$ **folytonos** és két olyan periódusa van, amelyek aránya irracionális (pl. $1$ és $\sqrt{2}$), akkor a $\{k + l\sqrt{2} : k, l \in \mathbb{Z}\}$ részcsoport sűrű $\mathbb{R}$-ben, így a folytonosság miatt $f$ konstans! Ezért pl. $\sin x + \sin(\sqrt{2}x)$ nem periodikus.
:::

---

## 77. feladat

Létezik-e $f : \mathbb{R} \to \mathbb{R}$ függvény, melynek minden pontban szigorú lokális maximuma van?

**Megoldás.**

**Nem létezik ilyen függvény.** Sőt ennél sokkal több igaz: bármely $f : \mathbb{R} \to \mathbb{R}$ függvény **szigorú lokális maximumhelyeinek halmaza legfeljebb megszámlálható** — miközben $\mathbb{R}$ nem megszámlálható!

### Részletes bizonyítás (injekció $\mathbb{Q}^2$-be)

Jelölje $M$ az $f$ függvény összes szigorú lokális maximumhelyének halmazát:
$$M = \big\{x \in \mathbb{R} : \exists \delta_x > 0\ \forall y \in (x - \delta_x, x + \delta_x) \setminus \{x\},\ f(y) < f(x)\big\}.$$
*(Vigyázat a szóhasználatra: a szigorú lokális maximumhely azt jelenti, hogy van olyan nyílt környezet, amelyben $f(y) < f(x)$ minden $y \neq x$-re.)*

1. **Racionális végpontú tanú-intervallum kiválasztása:**
   Minden $x \in M$ ponthoz tartozik egy $\delta_x > 0$ sugár úgy, hogy a $(x - \delta_x, x + \delta_x)$ intervallumban az $x$ egyedi szigorú maximum.
   Mivel $\mathbb{Q}$ sűrű $\mathbb{R}$-ben, a $(x - \delta_x, x)$ bal oldali nyílt intervallumba esik egy $p_x \in \mathbb{Q}$ racionális szám, a $(x, x + \delta_x)$ jobb oldali nyílt intervallumba pedig egy $q_x \in \mathbb{Q}$ racionális szám:
   $$x - \delta_x < p_x < x < q_x < x + \delta_x.$$
   Ekkor $x \in (p_x, q_x) \subseteq (x - \delta_x, x + \delta_x)$, tehát minden $y \in (p_x, q_x) \setminus \{x\}$-re $f(y) < f(x)$.

2. **Az $x \mapsto (p_x, q_x) \in \mathbb{Q}^2$ leképezés injektivitása:**
   Tegyük fel, hogy két pont, $x_1, x_2 \in M$ esetén ugyanazt a racionális párt kaptuk: $(p_{x_1}, q_{x_1}) = (p_{x_2}, q_{x_2}) = (p, q)$. Ha $x_1 \neq x_2$ volna, akkor:
   - mivel $x_2 \in (p, q)$ és $x_2 \neq x_1$, az $x_1$-hez tartozó maximum-feltétel szerint $f(x_2) < f(x_1)$;
   - mivel $x_1 \in (p, q)$ és $x_1 \neq x_2$, az $x_2$-höz tartozó maximum-feltétel szerint $f(x_1) < f(x_2)$.
   A két szigorú egyenlőtlenség ($f(x_2) < f(x_1) < f(x_2)$) ellentmond egymásnak! Tehát $x_1 = x_2$, vagyis az $x \mapsto (p_x, q_x)$ hozzárendelés **injektív** $M$-ből $\mathbb{Q} \times \mathbb{Q}$-ba.

3. **Számosság-összehasonlítás:**
   Mivel $\mathbb{Q}$ megszámlálható, $\mathbb{Q} \times \mathbb{Q} = \mathbb{Q}^2$ is megszámlálható. Az injekció létezése miatt $M$ legfeljebb megszámlálható. Mivel azonban $\mathbb{R}$ nem megszámlálható, $M \neq \mathbb{R}$, vagyis nem lehet $\mathbb{R}$ minden pontja szigorú lokális maximumhely! $\blacksquare$

::: elmelet
**Elméleti háttér — szigorú vs. nem szigorú lokális szélsőértékek.**

**1. Miért kell a „szigorú” jelző a tételben?**
Ha megengedjük a *nem szigorú* lokális maximumot ($f(y) \le f(x)$), akkor például a konstans $f(x) = 5$ függvénynek **minden** pontja lokális maximumhelye (és minimumhelye is)! A konstans szakaszokon több pont ugyanahhoz a környezethez tartozhat ellentmondás nélkül.

**2. Lehet-e a $M$ halmaz *sűrű* $\mathbb{R}$-ben?**
Igen! A 87. feladatbeli **Riemann-függvénynek** minden egyes racionális pontja szigorú lokális maximumhely — tehát a szigorú lokális maximumhelyek halmaza lehet sűrű $\mathbb{R}$-ben (de megszámlálható marad!).

**3. Ugyanez az érv szigorú lokális minimumra is:**
A $-f$ függvényt nézve tetszőleges $f : \mathbb{R} \to \mathbb{R}$ szigorú lokális szélsőértékhelyeinek (minimum + maximum együtt) halmaza is legfeljebb megszámlálható.
:::

---

## 78. feladat

Bizonyítsuk be, hogy $x^k$ szigorúan konvex $[0, \infty)$-ben, minden $k > 1$ egész számra.

**Megoldás.**

Használjuk a konvexitás különbségi hányadossal (húrmeredekséggel) történő jellemzését: egy $f : I \to \mathbb{R}$ függvény pontosan akkor **szigorúan konvex** az $I$ intervallumon, ha minden rögzített $a \in I$ ponthoz tartozó
$$m_a(x) = \frac{f(x) - f(a)}{x - a} \qquad (x \in I \setminus \{a\})$$
különbségi hányados függvény **szigorúan monoton növekvő** az $I \setminus \{a\}$ halmazon.

Legyen $f(x) = x^k$ ($k \ge 2$ egész), $I = [0, +\infty)$, és rögzítsünk egy tetszőleges $a \in [0, +\infty)$ pontot.
Használjuk az
$$x^k - a^k = (x - a)\left(x^{k-1} + x^{k-2}a + x^{k-3}a^2 + \dots + x a^{k-2} + a^{k-1}\right)$$
polinom-azonosságot! Mivel $x \neq a$, eloszthatunk $(x - a)$-val:
$$m_a(x) = \frac{x^k - a^k}{x - a} = \sum_{j=0}^{k-1} a^{k-1-j} x^j = x^{k-1} + a x^{k-2} + a^2 x^{k-3} + \dots + a^{k-2} x + a^{k-1}.$$

Vizsgáljuk meg $m_a(x)$ monotonitását $[0, +\infty) \setminus \{a\}$-n ($x_1 < x_2$ esetén, ahol $x_1, x_2 \ge 0$ és $x_1, x_2 \neq a$):
- Mivel $a \ge 0$, az összeg minden együtthatója $a^{k-1-j} \ge 0$ nemnegatív.
- Minden $j \ge 1$-re az $x \mapsto x^j$ hatványfüggvény szigorúan monoton nő $[0, +\infty)$-en ($0 \le x_1 < x_2 \implies x_1^j < x_2^j$), míg $j = 0$-ra a konstans $a^{k-1}$ tag változatlan marad.
- Különösen a főtag, $x^{k-1}$ (mivel $k \ge 2 \implies k - 1 \ge 1$) **szigorúan** nő: $x_1^{k-1} < x_2^{k-1}$, míg a többi tag nem csökken ($a^{k-1-j} x_1^j \le a^{k-1-j} x_2^j$).

Összeadva a tagokat:
$$m_a(x_1) < m_a(x_2).$$
Tehát minden $a \in [0, +\infty)$-re $m_a(x)$ szigorúan monoton növekvő $[0, +\infty) \setminus \{a\}$-n, vagyis $x^k$ szigorúan konvex $[0, +\infty)$-ben. $\blacksquare$

::: elmelet
**Elméleti háttér — miért éppen a $[0, +\infty)$ félegyenesen, és a $m_a(x)$ jellemzés bizonyítása.**

**1. Mi történik negatív $x$-ekre?**
- Ha $k \ge 2$ **páros**, akkor $x^k$ az egész $\mathbb{R}$-en szigorúan konvex (a kétváltozós jellemzésben $(x^k)'' = k(k-1)x^{k-2} \ge 0$, csak $0$-ban nulla).
- Ha $k \ge 3$ **páratlan** (pl. $x^3$), akkor $(-\infty, 0]$-on szigorúan **konkáv**, és csak $[0, +\infty)$-en szigorúan konvex! (A $0$ inflexiós pont!) Ezért szólt a feladat a közös $[0, +\infty)$ tartományra minden $k \ge 2$-re.

**2. Miért ekvivalens a konvexitás $m_a(x)$ monotonitásával?**
Legyen $x_1 < x_2 < x_3$ három pont $I$-ben. Ekkor $x_2 = \lambda x_1 + (1 - \lambda) x_3$, ahol $\lambda = \frac{x_3 - x_2}{x_3 - x_1} \in (0, 1)$ és $1 - \lambda = \frac{x_2 - x_1}{x_3 - x_1}$. A konvexitás definíciója:
$$f(x_2) \le \frac{x_3 - x_2}{x_3 - x_1} f(x_1) + \frac{x_2 - x_1}{x_3 - x_1} f(x_3)$$
mindkét oldalából $f(x_1)$-et (illetve $f(x_3)$-at) kivonva pontosan a **három húr egyenlőtlenségét** adja:
$$\frac{f(x_2) - f(x_1)}{x_2 - x_1} \le \frac{f(x_3) - f(x_1)}{x_3 - x_1} \le \frac{f(x_3) - f(x_2)}{x_3 - x_2}.$$
Ez szóról szóra az $m_{x_1}(x_2) \le m_{x_1}(x_3)$ és $m_{x_3}(x_1) \le m_{x_3}(x_2)$ monotonitásokkal ekvivalens!
:::

---

## 79. feladat

Az előadáson bizonyítással szerepelt a Jensen-egyenlőtlenség két tagra. A több tagra vonatkozó változatot csak kimondtuk:

*$f$ acsa konvex $I$-n, ha $\forall x_1, \dots, x_n \in I$ és $\forall p_1, \dots, p_n > 0$, $p_1 + \dots + p_n = 1$ esetén*
$$f(p_1 x_1 + \dots + p_n x_n) \le p_1 f(x_1) + \dots + p_n f(x_n).$$
Bizonyítsuk be!

**Megoldás.**

### 1. ($\impliedby$) Ha a többtagú egyenlőtlenség teljesül, akkor $f$ konvex

Alkalmazzuk a feltételt $n = 2$-re:
- Ha $\lambda \in (0, 1)$, akkor $p_1 = \lambda > 0$, $p_2 = 1 - \lambda > 0$ és $p_1 + p_2 = 1$, tehát $f(\lambda x_1 + (1 - \lambda)x_2) \le \lambda f(x_1) + (1 - \lambda) f(x_2)$.
- A végpontokban ($\lambda = 0$ és $\lambda = 1$) az egyenlőtlenség két oldala megegyezik ($f(x_2) \le f(x_2)$ és $f(x_1) \le f(x_1)$), így $f$ konvex $I$-n.

### 2. ($\implies$) Ha $f$ konvex $I$-n, akkor teljesül a többtagú Jensen-egyenlőtlenség

Bizonyítsuk az állítást **$n \in \mathbb{N}$-re teljes indukcióval**!
- **Alapeset ($n = 1$ és $n = 2$):**
  - $n = 1$-re $p_1 = 1$, így $f(x_1) \le f(x_1)$ triviális.
  - $n = 2$-re $p_1 + p_2 = 1 \implies p_2 = 1 - p_1$, ami pontosan a konvexitás definíciója.
- **Indukciós feltevés:** Tegyük fel, hogy az állítás igaz valamely $n \ge 2$ egészre (minden $I$-beli $n$ pontra és minden pozitív, $1$ összegű $n$ súlyra).
- **Indukciós lépés ($n \to n + 1$):**
  Legyenek $x_1, \dots, x_{n+1} \in I$ és $p_1, \dots, p_{n+1} > 0$, amelyekre $p_1 + \dots + p_{n+1} = 1$.
  Válasszuk le az első $n$ tagot, és jelölje súlyuk összegét
  $$s = p_1 + p_2 + \dots + p_n = 1 - p_{n+1}.$$
  Mivel $p_i > 0$, azért $0 < s < 1$ (így $s \neq 0$). Definiáljuk az első $n$ pont súlyozott átlagát:
  $$y = \frac{p_1 x_1 + p_2 x_2 + \dots + p_n x_n}{s} = \sum_{i=1}^n \frac{p_i}{s} x_i.$$
  *Ellenőrizzük, hogy $y \in I$!* Legyen $m = \min\{x_1, \dots, x_n\}$ és $M = \max\{x_1, \dots, x_n\}$. Mivel $m, M \in I$, $\frac{p_i}{s} > 0$ és $\sum_{i=1}^n \frac{p_i}{s} = 1$:
  $$m = \sum_{i=1}^n \frac{p_i}{s} m \le y \le \sum_{i=1}^n \frac{p_i}{s} M = M.$$
  Mivel $I$ **intervallum** és $m, M \in I$, azért a közéjük eső $y$ is biztosan eleme $I$-nek ($y \in [m, M] \subseteq I$)!

  Most írjuk át az $(n+1)$-tagú konvex kombinációt $y$ és $x_{n+1}$ kéttagú konvex kombinációjaként:
  $$\sum_{i=1}^{n+1} p_i x_i = s \cdot y + p_{n+1} x_{n+1}, \qquad \text{ahol } s + p_{n+1} = 1,\ s, p_{n+1} > 0.$$
  Alkalmazzuk először a konvexitás definícióját ($n = 2$) erre a két pontra ($y, x_{n+1} \in I$), majd alkalmazzuk az indukciós feltevést az $f(y)$ kifejezésre a $q_i = \frac{p_i}{s} > 0$ ($\sum_{i=1}^n q_i = 1$) súlyokkal:
  $$\begin{aligned}
  f\left(\sum_{i=1}^{n+1} p_i x_i\right) &= f(s y + p_{n+1} x_{n+1}) \\
  &\le s f(y) + p_{n+1} f(x_{n+1}) \\
  &= s\, f\left(\sum_{i=1}^n \frac{p_i}{s} x_i\right) + p_{n+1} f(x_{n+1}) \\
  &\le s \sum_{i=1}^n \frac{p_i}{s} f(x_i) + p_{n+1} f(x_{n+1}) = \sum_{i=1}^{n+1} p_i f(x_i).
  \end{aligned}$$
  Ezzel az indukciós lépést igazoltuk, így a tétel minden $n \in \mathbb{N}$-re fennáll. $\blacksquare$

::: elmelet
**Elméleti háttér — a Jensen-egyenlőtlenség két nagy következménye: AM–GM és a hatványközepek.**

**1. Miért kellett megbizonyosodni róla, hogy $y \in I$?**
Ha $I$ nem volna intervallum (hanem pl. $I = \{0, 2\}$), a súlyozott átlag $y = 1 \notin I$ nem lenne az értelmezési tartományban, így $f(y)$ értelmetlen volna! Az intervallum definíciója szerint éppen az a halmaz, amely tartalmazza bármely két pontja közötti szakaszt (konvex halmaz $\mathbb{R}$-ben).

**2. A számtani–mértani egyenlőtlenség mint speciális eset:**
Az $f(x) = -\ln x$ függvény $(0, +\infty)$-en konvex (hiszen $f''(x) = \frac{1}{x^2} > 0$). Ha $a_1, \dots, a_n > 0$ és $p_i = \frac{1}{n}$, a Jensen-egyenlőtlenség azonnal adja:
$$-\ln\left(\frac{a_1 + \dots + a_n}{n}\right) \le \frac{-\ln a_1 - \dots - \ln a_n}{n} = -\ln\sqrt[n]{a_1 \cdots a_n} \iff \sqrt[n]{a_1 \cdots a_n} \le \frac{a_1 + \dots + a_n}{n}.$$
:::

---

## 80. feladat

Bizonyítsuk be, hogy ha $a_1, \dots, a_n \ge 0$ és $k > 1$ egész, akkor
$$\frac{a_1 + \dots + a_n}{n} \le \sqrt[k]{\frac{a_1^k + \dots + a_n^k}{n}}.$$

**Megoldás.**

A **78. feladatban** beláttuk, hogy minden $k > 1$ ($k \ge 2$) egészre az $f(x) = x^k$ függvény szigorúan konvex a $[0, +\infty)$ intervallumon.
Mivel $a_1, \dots, a_n \in [0, +\infty)$, alkalmazzuk az $f(x) = x^k$ konvex függvényre a **79. feladatbeli Jensen-egyenlőtlenséget** az egyenlő $p_1 = p_2 = \dots = p_n = \frac{1}{n} > 0$ ($\sum_{i=1}^n \frac{1}{n} = 1$) súlyokkal:
$$f\left(\frac{a_1 + \dots + a_n}{n}\right) \le \frac{1}{n} f(a_1) + \dots + \frac{1}{n} f(a_n),$$
azaz:
$$\left(\frac{a_1 + a_2 + \dots + a_n}{n}\right)^k \le \frac{a_1^k + a_2^k + \dots + a_n^k}{n}.$$
Mivel mindkét oldal nemnegatív ($a_i \ge 0$) és a $t \mapsto \sqrt[k]{t}$ függvény a $[0, +\infty)$ intervallumon szigorúan monoton növekszik, mindkét oldalból $k$-adik gyököt vonhatunk az egyenlőtlenség irányának megtartásával:
$$\frac{a_1 + a_2 + \dots + a_n}{n} \le \sqrt[k]{\frac{a_1^k + a_2^k + \dots + a_n^k}{n}}.$$
*(Egyenlőség esete: mivel $x^k$ szigorúan konvex $[0, +\infty)$-en, egyenlőség pontosan akkor áll fenn, ha $a_1 = a_2 = \dots = a_n$.)* $\blacksquare$

::: elmelet
**Elméleti háttér — a hatványközép-egyenlőtlenség és a $k = 2$ (számtani–négyzetes közép) eset.**

A feladat a számtani közép ($M_1$) és a $k$-adik hatványközép ($M_k = \left(\frac{1}{n}\sum a_i^k\right)^{1/k}$) közötti $M_1 \le M_k$ egyenlőtlenséget igazolja.
- Speciálisan $k = 2$-re: $\frac{a_1 + \dots + a_n}{n} \le \sqrt{\frac{a_1^2 + \dots + a_n^2}{n}}$ (számtani–négyzetes közép egyenlőtlensége), átrendezve:
  $$\left(\sum_{i=1}^n a_i\right)^2 \le n \sum_{i=1}^n a_i^2,$$
  ami a Cauchy–Schwarz-egyenlőtlenség az $(a_1, \dots, a_n)$ és az $(1, \dots, 1)$ vektorokra!
- Általánosan minden $r < s$ valós hatványközépre $M_r \le M_s$ teljesül ($M_{-\infty} = \min \le M_{-1} = H \le M_0 = G \le M_1 = A \le M_2 = Q \le M_\infty = \max$).
:::

---

## 81. feladat

Bizonyítsuk be, hogy ha $f$ konvex, de nem szigorúan konvex az $I$ intervallumban, akkor $I$-nek van olyan részintervalluma, amelyben $f$ lineáris.

**Megoldás.**

*(Megjegyzés: itt a „lineáris” szó az elemzésben megszokott értelemben az affin $L(x) = mx + c$ függvényt jelenti.)*

### 1. Egy húr belső pontjának illeszkedése

Mivel $f$ konvex, de **nem szigorúan** konvex $I$-n, léteznek olyan $a, b \in I$ ($a < b$) pontok és $\lambda \in (0, 1)$ súly, amelyekre a konvexitás $\le$ egyenlőtlenségében egyenlőség áll fenn:
$$f(c) = \lambda f(a) + (1 - \lambda) f(b), \qquad \text{ahol } c = \lambda a + (1 - \lambda) b \in (a, b).$$

Tekintsük az $(a, f(a))$ és $(b, f(b))$ pontokon átmenő egyenest (elsőfokú függvényt):
$$L(x) = f(a) + \frac{f(b) - f(a)}{b - a}(x - a).$$
Könnyű ellenőrizni, hogy $L(a) = f(a)$, $L(b) = f(b)$, és bármely $\mu \in \mathbb{R}$, $u, v \in \mathbb{R}$-re $L(\mu u + (1 - \mu)v) = \mu L(u) + (1 - \mu)L(v)$. Speciálisan:
$$L(c) = \lambda L(a) + (1 - \lambda) L(b) = \lambda f(a) + (1 - \lambda) f(b) = f(c).$$

Továbbá a konvexitás miatt minden $x \in [a, b]$ pontra ($x = \alpha a + (1 - \alpha)b$, $\alpha \in [0, 1]$):
$$f(x) \le \alpha f(a) + (1 - \alpha) f(b) = \alpha L(a) + (1 - \alpha) L(b) = L(x),$$
vagyis az $[a, b]$ részintervallumon végig **$f(x) \le L(x)$**.

### 2. Bizonyítás, hogy $f(x) = L(x)$ az egész $[a, b]$ intervallumon

Tegyük fel **indirekt**, hogy létezik olyan $x \in (a, b)$, amelyre $f(x) < L(x)$ (nyilván $x \neq c$, mert $f(c) = L(c)$). Két eset lehetséges:

- **1. eset: $x \in (a, c)$.**
  Ekkor $c$ szigorúan az $x$ és $b$ pontok között helyezkedik el ($x < c < b$), tehát létezik $\mu = \frac{b - c}{b - x} \in (0, 1)$, amelyre $c = \mu x + (1 - \mu)b$ (valóban: $\mu x + (1-\mu)b = \frac{(b-c)x + (c-x)b}{b-x} = \frac{c(b-x)}{b-x} = c$).
  Alkalmazzuk a konvexitást az $x, b \in I$ pontokra:
  $$f(c) = f(\mu x + (1 - \mu)b) \le \mu f(x) + (1 - \mu)f(b).$$
  Mivel azonban $\mu > 0$, $f(x) < L(x)$ és $f(b) = L(b)$, ez szigorúan kisebb, mint:
  $$\mu f(x) + (1 - \mu)f(b) < \mu L(x) + (1 - \mu)L(b) = L(\mu x + (1 - \mu)b) = L(c) = f(c).$$
  Ellentmondás ($f(c) < f(c)$)!

- **2. eset: $x \in (c, b)$.**
  Ekkor $c$ az $a$ és $x$ között van ($a < c < x$), tehát $c = \nu a + (1 - \nu)x$ ahol $\nu = \frac{x - c}{x - a} \in (0, 1)$ és $1 - \nu > 0$. Ugyanígy:
  $$f(c) \le \nu f(a) + (1 - \nu)f(x) < \nu L(a) + (1 - \nu)L(x) = L(c) = f(c),$$
  ismét ellentmondás!

Tehát egyetlen $x \in [a, b]$-re sem lehet $f(x) < L(x)$, és mivel $f(x) \le L(x)$ mindenütt teljesül $[a, b]$-n, szükségképpen $f(x) = L(x)$ az egész $[a, b]$ ($a < b$) nem elfajuló részintervallumon! $\blacksquare$

::: elmelet
**Elméleti háttér — az inflexiómentes „lapos” szakaszok és a differenciálható eset.**

**1. Geometriai jelentés:**
Ha egy konvex görbe húrja egyetlen belső pontban *hozzáér* a görbéhez, akkor a konvexitás „szorító” hatása miatt a görbe a két végpont közötti **teljes szakaszon** rásimul az egyenesre — nem „emelkedhet ki” fölé (mert konvex), és nem „horpadhat alá” sehol (mert akkor egy kisebb húr lenyomná a közbülső érintési pontot is).

**2. Vigyázat egy gyakori tévhittel (differenciálható függvényeknél):**
Az $f(x) = x^4$ függvény második deriváltja $f''(0) = 0$, mégis $x^4$ **szigorúan konvex** az egész $\mathbb{R}$-en! A feladat tétele pontosan rámutat, miért: a konvexitás csak akkor nem szigorú, ha $f$ egy egész *intervallumon* lineáris (tehát $f''$ egy egész intervallumon azonosan $0$), az elszigetelt $f''(x_0) = 0$ pontok nem rontják el a szigorú konvexitást!
:::

---

## 82. feladat

Bizonyítsuk be, hogy

a) $\sqrt{x}$ szigorúan konkáv $[0, \infty)$-ben;

b) $\sqrt[k]{x}$ szigorúan konkáv $[0, \infty)$-ben minden $k > 1$ egészre.

**Megoldás.**

Egy $f$ függvény akkor és csak akkor **szigorúan konkáv** a $[0, +\infty)$ intervallumon, ha $-f$ szigorúan konvex — ekvivalensen: ha minden rögzített $a \in [0, +\infty)$ pontra az
$$m_a(x) = \frac{f(x) - f(a)}{x - a} \qquad \big(x \in [0, +\infty) \setminus \{a\}\big)$$
különbségi hányados függvény **szigorúan monoton csökkenő**.

### (a) $f(x) = \sqrt{x}$ szigorúan konkáv $[0, +\infty)$-ben

Rögzítsünk egy tetszőleges $a \ge 0$ értéket, és legyen $x \in [0, +\infty) \setminus \{a\}$. Alakítsuk át $m_a(x)$-et az $x - a = (\sqrt{x} - \sqrt{a})(\sqrt{x} + \sqrt{a})$ azonossággal:
$$m_a(x) = \frac{\sqrt{x} - \sqrt{a}}{x - a} = \frac{\sqrt{x} - \sqrt{a}}{(\sqrt{x} - \sqrt{a})(\sqrt{x} + \sqrt{a})} = \frac{1}{\sqrt{x} + \sqrt{a}}.$$
*(Mivel $x \neq a$, a nevező $\sqrt{x} + \sqrt{a} > 0$ még akkor is, ha $x = 0$ vagy $a = 0$, mert a másik tag biztosan pozitív!)*
Mivel $\sqrt{x}$ szigorúan monoton nő $[0, +\infty)$-en, a pozitív $\sqrt{x} + \sqrt{a}$ nevező is szigorúan nő, így a reciproka, $m_a(x) = \frac{1}{\sqrt{x} + \sqrt{a}}$, **szigorúan monoton csökken** $[0, +\infty) \setminus \{a\}$-n. Tehát $\sqrt{x}$ szigorúan konkáv $[0, +\infty)$-ben.

### (b) $f(x) = \sqrt[k]{x}$ szigorúan konkáv $[0, +\infty)$-ben ($k > 1$ egész)

Rögzítsünk $a \ge 0$-t, legyen $x \in [0, +\infty) \setminus \{a\}$, és vezessük be az $u = \sqrt[k]{x} \ge 0$ és $v = \sqrt[k]{a} \ge 0$ jelöléseket ($u \neq v$). Ekkor $x = u^k$ és $a = v^k$, így az $u^k - v^k = (u - v)(u^{k-1} + u^{k-2}v + \dots + v^{k-1})$ azonossággal:
$$m_a(x) = \frac{\sqrt[k]{x} - \sqrt[k]{a}}{x - a} = \frac{u - v}{u^k - v^k} = \frac{1}{u^{k-1} + u^{k-2}v + \dots + u v^{k-2} + v^{k-1}}.$$

Vizsgáljuk meg a nevezőt:
- Ha $a = 0$ ($v = 0$): akkor $x > 0$, $u > 0$, és $m_0(x) = \frac{1}{u^{k-1}}$, ami ($k - 1 \ge 1$ miatt) $u$-ban — és így $x$-ben is — szigorúan monoton csökken $(0, +\infty)$-en.
- Ha $a > 0$ ($v > 0$): akkor minden $x \ge 0$-ra ($u \ge 0$) a nevező minden tagja nemnegatív, az utolsó $v^{k-1} > 0$ tag konstans pozitív, az $u^{k-1}$ és többi tag pedig szigorúan nő (az első tag $k - 1 \ge 1$ miatt szigorúan!), tehát a nevező pozitív és $u$-ban — így $x$-ben is — szigorúan monoton növekszik $[0, +\infty) \setminus \{a\}$-n.

Mindkét esetben $m_a(x)$ szigorúan monoton csökken $[0, +\infty) \setminus \{a\}$-n, tehát $\sqrt[k]{x}$ szigorúan konkáv $[0, +\infty)$-ben minden $k > 1$ egészre. $\blacksquare$

::: elmelet
**Elméleti háttér — az inverz függvény konvexitása és a szubadditivitás.**

**1. Miért volt „várható” ez a 78. feladatból?**
A 78. feladatban láttuk, hogy $g(u) = u^k$ szigorúan nő és szigorúan konvex $[0, +\infty)$-en. Általános tétel, hogy **szigorúan növekvő és szigorúan konvex függvény inverze szigorúan növekvő és szigorúan konkáv**!
Valóban, a $\sqrt[k]{x}$ grafikonja az $u^k$ grafikonjának tükörképe az $y = x$ egyenesre, és egy „felfelé görbülő” függvény $y = x$-re tükrözve „lefelé görbülő” lesz (mert $m_a^{\text{inv}}(x) = \frac{1}{m_{f(a)}^g(f(x))}$!).

**2. Hasznos egyenlőtlenség-következmény (szubadditivitás):**
Minden $[0, +\infty)$-en konkáv, $f(0) \ge 0$ függvény **szubadditív**: $f(x + y) \le f(x) + f(y)$ ($x, y \ge 0$). Speciálisan:
$$\sqrt{x + y} \le \sqrt{x} + \sqrt{y}, \qquad \sqrt[k]{x + y} \le \sqrt[k]{x} + \sqrt[k]{y}.$$
*(Bizonyítás: $f(x) = f\left(\frac{x}{x+y}(x+y) + \frac{y}{x+y}\cdot 0\right) \ge \frac{x}{x+y}f(x+y) + \frac{y}{x+y}f(0)$, és hasonlóan $f(y)$-ra, összeadva készen vagyunk!)*
:::

---

## 83. feladat

Adott $\varepsilon > 0$-hoz alkalmas $\delta_\varepsilon$-t keresve határozzuk meg a következő határértékeket:

a) $\lim\limits_{x \to 2} 3x^2 + 6$, b) $\lim\limits_{x \to 1/2} \dfrac{1}{x}$, c) $\lim\limits_{x \to 2} \sqrt{x}$,

d) $\lim\limits_{x \to 0} \dfrac{x^2 - 1}{2x^2 - x - 1}$, e) $\lim\limits_{x \to 0} x\left\{\dfrac{1}{x}\right\}$, f) $\lim\limits_{x \to 0} x\left[\dfrac{1}{x}\right]$.

**Megoldás.**

Minden esetben az $b$ határérték meghatározása után az $|f(x) - b|$ távolságot átalakítjuk vagy felülről megbecsüljük egy $C \cdot |x - a|$ kifejezéssel (ehhez szükség esetén előre egy $r$-sugarú környezetre szorítkozunk: $|x - a| < r$), és így $\delta_\varepsilon = \min\left\{r, \frac{\varepsilon}{C}\right\}$ alakban adjuk meg a küszöböt.

### (a) $\lim_{x \to 2} (3x^2 + 6) = \mathbf{18}$
- *Eltérés faktorizálása:*
  $$|f(x) - 18| = |(3x^2 + 6) - 18| = |3x^2 - 12| = 3|x^2 - 4| = 3|x - 2|\,|x + 2|.$$
- *Lokalizálás:* Kikötjük, hogy $|x - 2| < 1$. Ekkor $1 < x < 3$, így $3 < x + 2 < 5$, tehát $|x + 2| < 5$.
- *Becslés:* Ha $|x - 2| < 1$, akkor $|f(x) - 18| < 3 \cdot 5 \cdot |x - 2| = 15|x - 2|$.
- *Válasz:* Legyen **$\delta_\varepsilon = \min\left\{1,\ \frac{\varepsilon}{15}\right\}$**. Ekkor $0 < |x - 2| < \delta_\varepsilon \implies |f(x) - 18| < 15 \cdot \frac{\varepsilon}{15} = \varepsilon$.

### (b) $\lim_{x \to 1/2} \frac{1}{x} = \mathbf{2}$
- *Eltérés átalakítása:* ($x \neq 0$ esetén)
  $$\left|\frac{1}{x} - 2\right| = \left|\frac{1 - 2x}{x}\right| = \frac{2\left|x - \frac{1}{2}\right|}{|x|}.$$
- *Lokalizálás (nevező alulról becslése):* Kikötjük, hogy $\left|x - \frac{1}{2}\right| < \frac{1}{4}$. Ekkor $\frac{1}{4} < x < \frac{3}{4}$ (tehát $x \neq 0$, vagyis $x \in D(f)$, és $|x| > \frac{1}{4}$).
- *Becslés:* Ha $\left|x - \frac{1}{2}\right| < \frac{1}{4}$, akkor $\frac{1}{|x|} < 4$, így $\left|\frac{1}{x} - 2\right| < 2 \cdot 4 \left|x - \frac{1}{2}\right| = 8\left|x - \frac{1}{2}\right|$.
- *Válasz:* Legyen **$\delta_\varepsilon = \min\left\{\frac{1}{4},\ \frac{\varepsilon}{8}\right\}$**.

### (c) $\lim_{x \to 2} \sqrt{x} = \mathbf{\sqrt{2}}$
- *Értelmezési tartomány:* $D(f) = [0, +\infty)$. Ha kikötjük, hogy $|x - 2| < 2$, akkor $0 < x < 4$, így $x \in D(f)$.
- *Gyöktelenítés:*
  $$\left|\sqrt{x} - \sqrt{2}\right| = \frac{|x - 2|}{\sqrt{x} + \sqrt{2}}.$$
  Mivel $x \ge 0$-ra $\sqrt{x} + \sqrt{2} \ge \sqrt{2}$ (és $x > 0$-ra szigorúan $> \sqrt{2}$), ezért:
  $$\left|\sqrt{x} - \sqrt{2}\right| \le \frac{|x - 2|}{\sqrt{2}}.$$
- *Válasz:* Legyen **$\delta_\varepsilon = \min\left\{2,\ \sqrt{2}\,\varepsilon\right\}$** (ekkor $0 < |x - 2| < \delta_\varepsilon \implies |\sqrt{x} - \sqrt{2}| < \frac{\sqrt{2}\,\varepsilon}{\sqrt{2}} = \varepsilon$).

### (d) $\lim_{x \to 0} \frac{x^2 - 1}{2x^2 - x - 1} = \mathbf{1}$
- *Értelmezési tartomány és egyszerűsítés:* A nevező gyökei $2x^2 - x - 1 = (2x + 1)(x - 1) = 0 \implies x \in \{-\frac{1}{2}, 1\}$, tehát $D(f) = \mathbb{R} \setminus \{-\frac{1}{2}, 1\}$. Minden $x \in D(f)$-re:
  $$f(x) = \frac{(x - 1)(x + 1)}{(2x + 1)(x - 1)} = \frac{x + 1}{2x + 1}.$$
  *(A $0$ környezetében tehát $f(x) \to \frac{0+1}{0+1} = 1$.)*
- *Eltérés és lokalizálás:*
  $$|f(x) - 1| = \left|\frac{x + 1}{2x + 1} - 1\right| = \left|\frac{-x}{2x + 1}\right| = \frac{|x|}{|2x + 1|}.$$
  Kikötjük, hogy $|x| < \frac{1}{4}$ (így $x \in (-\frac{1}{4}, \frac{1}{4}) \subset D(f)$, és $2x + 1 > 2(-\frac{1}{4}) + 1 = \frac{1}{2} > 0$). Ekkor $|2x + 1| > \frac{1}{2} \implies \frac{|x|}{|2x + 1|} < 2|x|$.
- *Válasz:* Legyen **$\delta_\varepsilon = \min\left\{\frac{1}{4},\ \frac{\varepsilon}{2}\right\}$**.

### (e) $\lim_{x \to 0} x\left\{\frac{1}{x}\right\} = \mathbf{0}$
- *Becslés:* Minden $x \neq 0$ valós számra (pozitívra és negatívra egyaránt!) a törtrész tulajdonsága miatt $0 \le \left\{\frac{1}{x}\right\} < 1$. Így:
  $$\left|x\left\{\frac{1}{x}\right\} - 0\right| = |x| \cdot \left\{\frac{1}{x}\right\} \le |x| \cdot 1 = |x|$$
  (sőt $< |x|$, mert $x \neq 0$ és $\{1/x\} < 1$).
- *Válasz:* Legyen **$\delta_\varepsilon = \varepsilon$** (ekkor $0 < |x| < \varepsilon \implies |f(x) - 0| < \varepsilon$).

### (f) $\lim_{x \to 0} x\left[\frac{1}{x}\right] = \mathbf{1}$
- *Átalakítás a törtrészre:* Mivel definíció szerint $\frac{1}{x} = \left[\frac{1}{x}\right] + \left\{\frac{1}{x}\right\}$ minden $x \neq 0$-ra, szorozzunk be $x$-szel:
  $$1 = x\left[\frac{1}{x}\right] + x\left\{\frac{1}{x}\right\} \implies x\left[\frac{1}{x}\right] - 1 = -x\left\{\frac{1}{x}\right\}.$$
  Mivel $0 \le \left\{\frac{1}{x}\right\} < 1$, azért minden $x \neq 0$-ra:
  $$\left|x\left[\frac{1}{x}\right] - 1\right| = |x| \cdot \left\{\frac{1}{x}\right\} < |x|.$$
- *Válasz:* Legyen **$\delta_\varepsilon = \varepsilon$**. $\blacksquare$

::: elmelet
**Elméleti háttér — az $\varepsilon$–$\delta$ bizonyítás buktatói.**

1. **A $\delta$ csak $\varepsilon$-tól (és a határponttól) függhet, $x$-től SOHA!** Ha az eltérésben szerepel még egy $x$-es tényező (mint $3|x+2|$ az (a)-ban, vagy $\frac{1}{|x|}$ a (b)-ben), akkor előbb egy $r$ sugarú környezetre lokalizálunk ($|x - a| < r$), azon konstanssal becsüljük a maradékot, majd a két feltételt a $\delta = \min\{r, \dots\}$ minimumával egyesítjük!
2. **Az értelmezési tartomány tiszteletben tartása:** A definíció csak $x \in D(f)$-re szól, de érdemes $r$-et úgy választani (pl. (b)-ben $r = \frac{1}{4}$, (d)-ben $r = \frac{1}{4}$), hogy a $B(a, r)$ környezetben a nevezők garantáltan távol maradjanak a $0$-tól.
3. **A (f) feladatban miért nem bomlik el a negatív $x$ oldalon?** Mert $\left\{\frac{1}{x}\right\} \in [0, 1)$ **minden** $x \neq 0$-ra igaz (negatív számok törtrésze is pozitív, pl. $\{-2{,}3\} = 0{,}7$)!
:::

---

## 84. feladat

Mutassuk meg, hogy $\lim\limits_{x \to a} f(x) = b$ acsa, ha $\lim\limits_{x \to a-0} f(x) = \lim\limits_{x \to a+0} f(x) = b$.

**Megoldás.**

*(Megjegyzés: az állítás akkor értelmes, ha $a$ mind balról ($D(f) \cap (-\infty, a)$), mind jobbról ($D(f) \cap (a, +\infty)$) torlódási pontja az értelmezési tartománynak — például ha $f$ értelmezve van $a$ egy pontozott környezetében.)*

- **($\implies$) Ha $\lim_{x \to a} f(x) = b$, akkor mindkét egyoldali határérték $b$:**
  Legyen $\varepsilon > 0$ tetszőleges. A kétoldali határérték definíciója szerint létezik $\delta > 0$ úgy, hogy minden $x \in D(f)$-re, amelyre $0 < |x - a| < \delta$, teljesül $|f(x) - b| < \varepsilon$.
  - Ha $x \in D(f)$ és $a - \delta < x < a$, akkor $0 < |x - a| < \delta$, így $|f(x) - b| < \varepsilon$: tehát $\lim_{x \to a - 0} f(x) = b$.
  - Ha $x \in D(f)$ és $a < x < a + \delta$, akkor szintén $0 < |x - a| < \delta$, így $|f(x) - b| < \varepsilon$: tehát $\lim_{x \to a + 0} f(x) = b$.

- **($\impliedby$) Ha $\lim_{x \to a - 0} f(x) = b$ és $\lim_{x \to a + 0} f(x) = b$, akkor $\lim_{x \to a} f(x) = b$:**
  Legyen $\varepsilon > 0$ tetszőleges!
  - A bal oldali határérték definíciója ad egy $\delta_1 > 0$-t, amelyre $x \in D(f),\ a - \delta_1 < x < a \implies |f(x) - b| < \varepsilon$.
  - A jobb oldali határérték definíciója ad egy $\delta_2 > 0$-t, amelyre $x \in D(f),\ a < x < a + \delta_2 \implies |f(x) - b| < \varepsilon$.
  Válasszuk a két sugár kisebbikét: $\delta = \min\{\delta_1, \delta_2\} > 0$.
  Ekkor ha $x \in D(f)$ és $0 < |x - a| < \delta$:
  - ha $x < a$, akkor $a - \delta_1 \le a - \delta < x < a$, tehát $|f(x) - b| < \varepsilon$;
  - ha $x > a$, akkor $a < x < a + \delta \le a + \delta_2$, tehát $|f(x) - b| < \varepsilon$.
  Mindkét esetben $|f(x) - b| < \varepsilon$, tehát $\lim_{x \to a} f(x) = b$. $\blacksquare$

::: elmelet
**Elméleti háttér — az egyoldali határértékek szerepe és mikor NEM működik a kétoldali teszt?**

1. **Szakadások és nemlétezés kimutatása:** Ha $f(a - 0)$ és $f(a + 0)$ létezik, de $f(a - 0) \neq f(a + 0)$ (pl. $\operatorname{sgn} x$ a $0$-ban: $-1 \neq 1$), akkor a fenti tétel kontrapozíciója szerint $\lim_{x \to a} f(x)$ **nem létezik** (ugrás).
2. **Végtelen egyoldali határértékek:** Ugyanez érvényes $\pm\infty$-re is: ha $f(a - 0) = f(a + 0) = +\infty$ (pl. $\frac{1}{x^2}$ a $0$-ban), akkor $\lim_{x \to a} f(x) = +\infty$; ha különböző előjelűek (pl. $\frac{1}{x}$ a $0$-ban: $-\infty$ és $+\infty$), a kétoldali határérték nem létezik.
3. **Mi van, ha $a$ csak egy oldalról torlódási pont?** Például $f(x) = \sqrt{x}$ az $a = 0$ pontban ($D(f) = [0, +\infty)$)! Ilyenkor $a$-nak nincs bal oldali pontozott környezete $D(f)$-ben, tehát a kétoldali $\lim_{x \to 0} \sqrt{x}$ definíciója automatikusan csak az $x \in D(f) \cap \dot{B}(0, \delta) = (0, \delta)$ pontokra vonatkozik, vagyis egybeesik a jobb oldali határértékkel: $\lim_{x \to 0} \sqrt{x} = \lim_{x \to 0^+} \sqrt{x} = 0$.
:::

---

## 85. feladat

Adjuk meg a $B(0, 1)$, $\dot{B}(0, 1)$, $\mathbb{N}$, $\mathbb{Q}$ és az $\{1/n : n \in \mathbb{N}\}$ halmazok torlódási pontjait!

**Megoldás.**

Egy $a \in \mathbb{R}$ szám pontosan akkor **torlódási pontja** a $H \subseteq \mathbb{R}$ halmaznak, ha $a$ minden $\dot{B}(a, r) = (a - r, a + r) \setminus \{a\}$ ($r > 0$) pontozott környezete tartalmaz legalább egy $H$-beli pontot (ekvivalensen: létezik $H \setminus \{a\}$-beli, $a$-hoz tartó sorozat).

1. **$B(0, 1) = (-1, 1)$:** Torlódási pontjainak halmaza **$[-1, 1]$**.
   - Ha $a \in (-1, 1)$, akkor $a + \frac{1 - |a|}{2n} \in (-1, 1) \setminus \{a\}$ és $\to a$.
   - Ha $a = 1$, akkor $1 - \frac{1}{n} \in (-1, 1) \setminus \{1\}$ ($n \ge 1$) és $\to 1$; szimmetrikusan $a = -1$-re $-1 + \frac{1}{n} \to -1$.
   - Ha $a > 1$ (vagy $a < -1$), akkor $r = a - 1 > 0$-ra $B(a, r) \cap (-1, 1) = \emptyset$, így nem torlódási pont.

2. **$\dot{B}(0, 1) = (-1, 0) \cup (0, 1)$:** Torlódási pontjainak halmaza szintén **$[-1, 1]$**.
   - Egyetlen pont ($0$) elhagyása nem változtatja meg a torlódási pontokat (mert minden pontozott környezetben végtelen sok pont van a közelben: a $0$-ra $\frac{1}{n} \in \dot{B}(0, 1)$ ($n \ge 2$) és $\frac{1}{n} \to 0$, tehát a $0$ továbbra is torlódási pont, bár nincs benne a halmazban!).

3. **$\mathbb{N} = \{1, 2, 3, \dots\}$:** Torlódási pontjainak halmaza **$\emptyset$** (nincs valós torlódási pontja).
   - Legyen $a \in \mathbb{R}$ tetszőleges! Az $r = \frac{1}{2}$ sugarú $(a - \frac{1}{2}, a + \frac{1}{2})$ intervallum hossza $1$, így abban legfeljebb **egy** egész szám lehet. Ha az egész szám nem $a$, az elkerülhető egy még kisebb $r' = |a - k| > 0$ sugárral; ha maga $a \in \mathbb{N}$, akkor $\dot{B}(a, \frac{1}{2}) \cap \mathbb{N} = \emptyset$. Tehát $\mathbb{N}$ minden pontja izolált. *(A bővített számegyenesen $+\infty$ torlódási pontja $\mathbb{N}$-nek.)*

4. **$\mathbb{Q}$:** Torlódási pontjainak halmaza a teljes **$\mathbb{R}$**.
   - Bármely $a \in \mathbb{R}$ valós számra és bármely $r > 0$-ra a $(a - r, a)$ (és $(a, a + r)$) nemüres nyílt intervallum $\mathbb{Q}$ sűrűsége miatt tartalmaz racionális számot, amely $\neq a$, így $\dot{B}(a, r) \cap \mathbb{Q} \neq \emptyset$.

5. **$H = \left\{\frac{1}{n} : n \in \mathbb{N}\right\}$:** Torlódási pontjainak halmaza **$\{0\}$**.
   - $0$ torlódási pont, mert $\forall r > 0$-hoz van $n \in \mathbb{N}$, hogy $0 < \frac{1}{n} < r$, azaz $\frac{1}{n} \in \dot{B}(0, r) \cap H$.
   - Más $a \neq 0$ nem torlódási pont:
     - Ha $a < 0$, akkor $r = |a|$ választással $\dot{B}(a, |a|) \subset (-\infty, 0)$, ami diszjunkt $H$-tól.
     - Ha $a > 0$, akkor az $(a/2, 2a)$ intervallumban csak **véges sok** $\frac{1}{n}$ alakú szám van ($n \in (\frac{1}{2a}, \frac{2}{a})$), tehát ezek közül (a $a$-tól különbözők) pozitív legkisebb távolsága $d > 0$ megad egy $\dot{B}(a, d)$ környezetet, amely nem metszi $H$-t! (Tehát $H$ minden eleme izolált pont, és a $0$ az egyetlen torlódási pont.) $\blacksquare$

::: elmelet
**Elméleti háttér — torlódási pontok, lezárt és a definíció ekvivalens alakjai.**

**1. Három ekvivalens definíció arra, hogy $a \in H'$ ($a$ torlódási pontja $H$-nak):**
1. Minden $\dot{B}(a, r)$ pontozott környezetben van legalább egy $H$-beli pont.
2. Minden $B(a, r)$ környezetben **végtelen sok** $H$-beli pont van. *(Mert ha csak véges sok volna, választhatnánk $r'$-t kisebbre a legközelebbi $a$-tól különböző elem távolságánál, és $\dot{B}(a, r')$ üres volna!)*
3. Létezik olyan $x_n \in H \setminus \{a\}$ sorozat, amelyre $x_n \to a$.

**2. Miért fontos a torlódási pont a függvényhatárérték definíciójában?**
A $\lim_{x \to a} f(x) = b$ csak akkor értelmes (és a határérték csak akkor egyértelmű!), ha $a$ a $D(f)$ **torlódási pontja**. Ha $a$ nem lenne torlódási pont (pl. $f : \mathbb{N} \to \mathbb{R}$ esetén $a = 5$), akkor létezne $\delta = \frac{1}{2} > 0$, amelyre egyetlen $x \in D(f)$ sem elégíti ki a $0 < |x - 5| < \frac{1}{2}$ feltételt — így a „$\forall x \in D(f) : 0 < |x - 5| < \delta \implies |f(x) - b| < \varepsilon$” implikáció **minden** $b \in \mathbb{R}$-re üresen igaz volna!
:::

---

## 86. feladat

Mutassuk meg, hogy ha $\lim\limits_{x \to a} f(x) = b < c = \lim\limits_{x \to a} g(x)$, akkor létezik az $a$-nak olyan $\dot{U}$ pontozott környezete, hogy minden $x \in \dot{U}$-ra $f(x) < g(x)$.

**Megoldás.**

*(Az állításban feltesszük, hogy $f$ és $g$ értelmezve vannak az $a$ pont egy közös pontozott környezetében — vagy az értelmezési tartományuk közös részén a $0 < |x - a| < \delta$ pontokra értjük.)*

Válasszunk egy választóvonalat $b$ és $c$ között: a felezőpontjukat, $\frac{b + c}{2}$-t! Legyen ennek távolsága a két határértéktől:
$$\varepsilon = \frac{c - b}{2}.$$
Mivel $b < c$, azért $\varepsilon > 0$, és $b + \varepsilon = c - \varepsilon = \frac{b + c}{2}$.

1. Mivel $\lim_{x \to a} f(x) = b$, az $\varepsilon > 0$-hoz létezik $\delta_1 > 0$ úgy, hogy
   $$0 < |x - a| < \delta_1 \implies |f(x) - b| < \varepsilon \implies f(x) < b + \varepsilon = \frac{b + c}{2}.$$
2. Mivel $\lim_{x \to a} g(x) = c$, ugyanahhoz az $\varepsilon > 0$-hoz létezik $\delta_2 > 0$ úgy, hogy
   $$0 < |x - a| < \delta_2 \implies |g(x) - c| < \varepsilon \implies g(x) > c - \varepsilon = \frac{b + c}{2}.$$

Most vegyük a két sugár kisebbikét: $\delta = \min\{\delta_1, \delta_2\} > 0$, és legyen $\dot{U} = \dot{B}(a, \delta) = (a - \delta, a + \delta) \setminus \{a\}$ az $a$ pontozott környezete!
Ekkor bármely $x \in \dot{U}$ pontra egyszerre teljesül $0 < |x - a| < \delta_1$ és $0 < |x - a| < \delta_2$, tehát:
$$f(x) < \frac{b + c}{2} < g(x) \implies f(x) < g(x). \quad \blacksquare$$

::: elmelet
**Elméleti háttér — az előjeltartási tétel és az egyenlőtlenségek átöröklődése határátmenetben.**

**1. Előjeltartási tétel ($g \equiv 0$ vagy $f \equiv 0$ eset):**
Ha $\lim_{x \to a} g(x) = c > 0$, akkor van $a$-nak olyan pontozott környezete, amelyben $g(x) > \frac{c}{2} > 0$. (Ez nélkülözhetetlen a hányadosszabály igazolásához, hiszen biztosítja, hogy $c \neq 0$ esetén a nevező a határpont közelében sehol se legyen $0$!)

**2. A tétel megfordítása — vigyázat a szigorú egyenlőtlenséggel!**
- *Igaz:* Ha $\dot{U}$-ban $f(x) \le g(x)$ (sőt $f(x) < g(x)$) és mindkét határérték létezik, akkor $\lim_{x \to a} f(x) \le \lim_{x \to a} g(x)$. (*Bizonyítás indirekt:* ha $\lim f > \lim g$ volna, a 86. feladat szerint egy kisebb pontozott környezetben $f > g$ lenne — ellentmondás!)
- *Hamis:* Szigorú egyenlőtlenség **nem** marad meg határátmenetben! Például $0 < x^2$ minden $x \neq 0$-ra, mégis $\lim_{x \to 0} 0 = 0 = \lim_{x \to 0} x^2$.
:::

---

## 87. feladat

Legyen $R(x)$ a Riemann-függvény, azaz $R(0) = 1$, $R(p/q) = 1/q$, ha $x = p/q$, $(p, q) = 1$, $q > 0$, végül $R(x) = 0$, ha $x \notin \mathbb{Q}$. Periodikus-e $R$? Hol vannak a globális és lokális maximum- és minimumhelyei? $\lim\limits_{x \to 0} R(x) = ?$, $\lim\limits_{x \to \sqrt{2}} R(x) = ?$ és $\lim\limits_{x \to 0} \operatorname{sgn}^2(R(x)) = ?$

**Megoldás.**

*(Megjegyzés: minden egész $m \in \mathbb{Z}$ egyszerűsített alakja $\frac{m}{1}$ ($q = 1$), így $R(m) = 1$, összhangban az $R(0) = 1$ definícióval.)*

### 1. Periodicitás: **Igen, periodikus, legkisebb pozitív periódusa $T = 1$.**
- *$1$ periódus:*
  - Ha $x \notin \mathbb{Q}$, akkor $x + 1 \notin \mathbb{Q}$, így $R(x + 1) = 0 = R(x)$.
  - Ha $x = \frac{p}{q} \in \mathbb{Q}$ ($\gcd(p, q) = 1, q > 0$), akkor $x + 1 = \frac{p + q}{q}$. Mivel $\gcd(p + q, q) = \gcd(p, q) = 1$, a tört továbbra is egyszerűsített és nevezője $q$, tehát $R(x + 1) = \frac{1}{q} = R(x)$.
- *Nincs $1$-nél kisebb pozitív periódus:* Ha $0 < p < 1$, akkor vagy $p \notin \mathbb{Q}$ (ekkor $R(0 + p) = 0 \neq 1 = R(0)$), vagy $p = \frac{a}{b} \in \mathbb{Q}$ ($b \ge 2$, $\gcd(a,b)=1$, ekkor $R(0 + p) = \frac{1}{b} < 1 = R(0)$). Így semmilyen $0 < p < 1$ nem lehet periódus; a legkisebb pozitív periódus $1$ (a periódusok halmaza $\mathbb{Z} \setminus \{0\}$).

### 2. Globális (abszolút) és lokális szélsőértékek

- **Globális maximum:** értéke **$1$**, minden egész számban ($x \in \mathbb{Z}$, mert $R(x) \le 1$ mindenütt, és $q = 1 \iff x \in \mathbb{Z}$).
- **Globális minimum:** értéke **$0$**, minden irracionális pontban ($x \in \mathbb{R} \setminus \mathbb{Q}$, mert $R(x) \ge 0$ mindenütt).
- **Lokális maximumhelyek:** **Pontosan a racionális számok** ($\mathbb{Q}$), sőt mindegyik **szigorú** lokális maximumhely!
  - *Racionális pont $x_0 = \frac{p}{q}$:* A $(x_0 - 1, x_0 + 1)$ korlátos intervallumban csak véges sok olyan racionális szám van, amelynek egyszerűsített nevezője $\le q$ (minden $1 \le d \le q$ nevezőhöz véges sok számláló tartozik a $(d(x_0 - 1), d(x_0 + 1))$ intervallumban). Jelölje $\delta > 0$ ezek $x_0$-tól mért (pozitív) távolságainak minimumát (illetve $\delta = 1$, ha nincs másik ilyen tört a $(x_0 - 1, x_0 + 1)$-ben). Ekkor minden $x \in \dot{B}(x_0, \delta)$-ra $x$ vagy irracionális ($R(x) = 0 < \frac{1}{q}$), vagy nevezője $> q$ ($R(x) < \frac{1}{q}$)! Tehát $x_0$ szigorú lokális maximumhely.
  - *Irracionális pont $x_0$:* Nem lokális maximumhely, mert minden környezetében van racionális pont ($R > 0 = R(x_0)$).
- **Lokális minimumhelyek:** **Pontosan az irracionális számok** ($\mathbb{R} \setminus \mathbb{Q}$), nem szigorúan.
  - Minden irracionális pontban globális minimum van ($0$), tehát lokális minimumhely is (de nem szigorú, mert minden környezetében van más irracionális pont, ahol szintén $0$).
  - Racionális pont $x_0$ nem lokális minimumhely, mert minden környezetében van irracionális pont ($0 < \frac{1}{q} = R(x_0)$).

### 3. Határértékek: $\lim_{x \to 0} R(x) = 0$, $\lim_{x \to \sqrt{2}} R(x) = 0$, és $\lim_{x \to 0} \operatorname{sgn}^2(R(x))$ nem létezik

Állítjuk, hogy **minden $a \in \mathbb{R}$ valós számra $\lim_{x \to a} R(x) = 0$**!
- *Bizonyítás:* Legyen $a \in \mathbb{R}$ és $\varepsilon > 0$ tetszőleges. Az $(a - 1, a + 1)$ intervallumban csak **véges sok** olyan racionális szám található, amelynek egyszerűsített nevezője $q \le \frac{1}{\varepsilon}$ (mivel $q \in \{1, 2, \dots, \lfloor 1/\varepsilon \rfloor\}$ véges sok érték, és mindegyikhez csak véges sok $p \in (q(a-1), q(a+1))$ egész tartozik).
  Válasszuk $\delta > 0$-t kisebbre (vagy egyenlőre) $1$-nél és ezen véges sok, $a$-tól különböző racionális pont távolságának minimumánál:
  $$\delta = \min\Big(\{1\} \cup \big\{|r - a| : r \in (a - 1, a + 1) \setminus \{a\},\ r = \tfrac{p}{q},\ q \le \tfrac{1}{\varepsilon}\big\}\Big) > 0.$$
  Ekkor ha $0 < |x - a| < \delta$, akkor vagy $x \notin \mathbb{Q}$ (ekkor $R(x) = 0 < \varepsilon$), vagy $x = \frac{p}{q} \in \mathbb{Q}$ és biztosan $q > \frac{1}{\varepsilon}$ (ekkor $R(x) = \frac{1}{q} < \varepsilon$). Tehát $|R(x) - 0| < \varepsilon$.
  Így speciálisan:
  $$\lim_{x \to 0} R(x) = \mathbf{0}, \qquad \lim_{x \to \sqrt{2}} R(x) = \mathbf{0}.$$

Végül vizsgáljuk az $\operatorname{sgn}^2(R(x))$ összetett függvényt!
- Ha $x \in \mathbb{Q}$, akkor $R(x) > 0 \implies \operatorname{sgn}(R(x)) = 1 \implies \operatorname{sgn}^2(R(x)) = 1$.
- Ha $x \notin \mathbb{Q}$, akkor $R(x) = 0 \implies \operatorname{sgn}(R(x)) = 0 \implies \operatorname{sgn}^2(R(x)) = 0$.
Tehát $\operatorname{sgn}^2(R(x)) = D(x)$ pontosan a **Dirichlet-függvény**! Mivel $0$ minden pontozott környezetében van racionális ($D = 1$) és irracionális ($D = 0$) szám is (például $x_n = \frac{1}{n} \to 0$-ra $D(x_n) = 1$, míg $y_n = \frac{\sqrt{2}}{n} \to 0$-ra $D(y_n) = 0$), ezért
$$\lim_{x \to 0} \operatorname{sgn}^2(R(x)) \quad \textbf{nem létezik}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — miért nem teljesült a kompozíció határérték-tétele $\operatorname{sgn}^2(R(x))$-re?**

**1. Kompozíció határértéke (figyelmeztetés!):**
Tegyük fel, hogy $\lim_{x \to a} g(x) = c$ és $\lim_{y \to c} f(y) = d$. Mikor igaz, hogy $\lim_{x \to a} f(g(x)) = d$?
- *Elég*, ha $f$ **folytonos** $c$-ben (és akkor $d = f(c)$), VAGY ha $g(x) \neq c$ az $a$ egy pontozott környezetében!
- Itt $g(x) = R(x) \to 0$, és $f(y) = \operatorname{sgn}^2(y)$-re $\lim_{y \to 0} \operatorname{sgn}^2(y) = 1$ (mert $y \neq 0$-ra $\operatorname{sgn}^2(y) = 1$!), **de** $f(0) = 0 \neq 1$ (tehát $f$ nem folytonos $0$-ban), ÉS $R(x)$ minden pontozott környezetben felveszi a $c = 0$ értéket (az irracionális pontokon)! Ez a leghíresebb ellenpélda arra, hogy $\lim f(g(x))$ létezéséhez nem elég a két külső/belső határérték létezése!

**2. Folytonosság:**
Mivel $\lim_{x \to a} R(x) = 0$ minden $a \in \mathbb{R}$-re, $R$ pontosan az **irracionális pontokban folytonos** ($R(a) = 0$), és minden racionális pontban megszüntethető szakadása van ($R(a) = 1/q \neq 0$).
:::

---

## Röpzhra

**Definíciók:** konvexitás, gyenge konvexitás.

**Tételek:** konvexitás karakterizálása $m_a(x)$-szel, Jensen-egyenlőtlenség (két változat), számtani és négyzetes közép közötti egyenlőtlenség.
