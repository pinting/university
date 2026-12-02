# Analízis 1 – 2. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Osztályozás:** 2 db. zh (várható időpontok: 1. ZH. évfolyam vagy csoportzh (a tanteremhelyzet függvényében): november 3-a kedd, 14:00–16:00 (vagy 3-a kedd 16:15–18:00), 2. ZH. csoportzh: december 9-e szerda, 10:15–12:00), $6 \le$ röpzh $\le 10$, a legrosszabb kettő eredményét eldobom, gyakorlati jegy = 40% 1.zh + 40% 2.zh + 20% rzh ± (órai munka).
>
> **Javítási/pótlási lehetőség:** a pótzhn (várható időpont: december 17-e csütörtök, 14:00–16:00).
>
> A gyakorlatokon való részvétel kötelező. Ha valaki a gyakorlatok 1/4-énél (azaz 6 alkalomnál) többről hiányzik, akkor a gyakorlatvezető csak rendkívüli, igazolt esetben, többletfeladatok teljesítésének előírása után adhat gyakorlati jegyet. Ha valaki a gyakorlatoknak több mint a harmadánál (azaz 8 alkalomnál) többről hiányzik, akkor a gyakorlat érvénytelen.

Alapfogalmak és tételek a feladatsorhoz:
- **Cantor-féle közösrész-tulajdonság (axióma):** Ha $I_1 \supseteq I_2 \supseteq \dots$ egymásba skatulyázott, **nemüres**, **zárt**, **korlátos** intervallumok sorozata $\mathbb{R}$-ben, akkor $\bigcap_{n=1}^\infty I_n \neq \emptyset$. (Ha az intervallumok hossza $0$-hoz tart, a közös pont egyértelmű.)
- **Nevezetes közepek ($a_1, \dots, a_n > 0$):**
  - *Harmonikus közép:* $H = \dfrac{n}{\frac{1}{a_1} + \dots + \frac{1}{a_n}}$, *Mértani közép:* $G = \sqrt[n]{a_1 \cdots a_n}$, *Számtani közép:* $A = \dfrac{a_1 + \dots + a_n}{n}$, *Négyzetes közép:* $Q = \sqrt{\dfrac{a_1^2 + \dots + a_n^2}{n}}$.
  - **Közepek közötti egyenlőtlenség:** $H \le G \le A \le Q$, egyenlőséggel pontosan akkor, ha $a_1 = a_2 = \dots = a_n$.
- **Bernoulli-egyenlőtlenség:** Ha $x \ge -1$ és $n \in \mathbb{N}$, akkor $(1 + x)^n \ge 1 + nx$ (egyenlőség $n = 1$-re vagy $x = 0$-ra). Racionális kitevőre $0 < r < 1$ esetén $(1 + x)^r \le 1 + rx$, míg $r > 1$ esetén $(1 + x)^r \ge 1 + rx$.
- **Összeghalmaz szuprémuma:** Nemüres $A, B \subseteq \mathbb{R}$ halmazokra $A + B = \{a + b : a \in A,\ b \in B\}$, és $\sup(A + B) = \sup A + \sup B$.

---

## 11. feladat

A Cantor-tulajdonságban megköveteltük, hogy az egymásba skatulyázott intervallumsorozat korlátos, zárt és nemüres intervallumokból álljon. Ellenőrizzük, hogy a Cantor-tulajdonság állítása nem marad igaz, ha bármelyik feltételt elhagyjuk.

**Megoldás.**

A Cantor-tulajdonság pontosan azt mondja ki, hogy ha $I_1 \supseteq I_2 \supseteq I_3 \supseteq \dots$ olyan intervallumsorozat, amelyben minden $I_n$ korlátos, zárt és nemüres, akkor $\bigcap_{n=1}^\infty I_n \neq \emptyset$. Egy tétel feltételeinek függetlenségét úgy igazoljuk, hogy minden egyes feltétel elhagyásához mutatunk olyan intervallumsorozatot, amely a **többi** feltételt maradéktalanul teljesíti, mégis $\bigcap_{n=1}^\infty I_n = \emptyset$.

1. **A korlátosság elhagyása:**
   Legyen $I_n = [n, +\infty)$ minden $n \in \mathbb{N}$-re.
   - *A többi feltétel teljesül:* Minden $I_n$ nemüres ($n \in I_n$), zárt intervallum, és $I_{n+1} = [n+1, +\infty) \subset [n, +\infty) = I_n$, tehát egymásba skatulyázottak. (Csak nem korlátosak!)
   - *A metszet üres:* Legyen $x \in \mathbb{R}$ tetszőleges. Az arkhimédészi tulajdonság miatt létezik olyan $n \in \mathbb{N}$, amelyre $n > x$. Ekkor $x \notin [n, +\infty) = I_n$, tehát $x \notin \bigcap_{k=1}^\infty I_k$. Így $\bigcap_{n=1}^\infty I_n = \emptyset$.

2. **A zártság elhagyása:**
   Legyen $I_n = \left(0, \frac{1}{n}\right]$ (vagy $I_n = \left(0, \frac{1}{n}\right)$) minden $n \in \mathbb{N}$-re.
   - *A többi feltétel teljesül:* Minden $I_n$ korlátos ($0 < x \le 1$), nemüres ($\frac{1}{n} \in I_n$), és mivel $\frac{1}{n+1} < \frac{1}{n}$, azért $I_{n+1} \subset I_n$. (Csak a bal $0$ végpontnál nyitottak, tehát nem zártak!)
   - *A metszet üres:* Legyen $x \in \mathbb{R}$ tetszőleges.
     - Ha $x \le 0$, akkor már $x \notin (0, 1] = I_1$.
     - Ha $x > 0$, akkor az arkhimédészi tulajdonság miatt van olyan $n \in \mathbb{N}$, amelyre $n > \frac{1}{x} \iff \frac{1}{n} < x$, ezért $x \notin \left(0, \frac{1}{n}\right] = I_n$.
     Így egyetlen valós szám sem eleme az összes intervallumnak: $\bigcap_{n=1}^\infty I_n = \emptyset$.

3. **A nemüresség elhagyása:**
   Legyen például $I_1 = [0, 1]$, és $I_n = \emptyset$ minden $n \ge 2$-re (vagy formálisan minden $n \ge 1$-re $I_n = \emptyset$, pl. $(1, 0)$).
   - *A többi feltétel teljesül:* Az üres halmaz (mint elfajult intervallum) korlátos, zárt, és $I_{n+1} \subseteq I_n$ teljesül.
   - *A metszet üres:* $\bigcap_{n=1}^\infty I_n \subseteq I_2 = \emptyset \implies \bigcap_{n=1}^\infty I_n = \emptyset$.

*(Megjegyzés: természetesen az **egymásba skatulyázottság** feltétele is nélkülözhetetlen: az $I_n = [n, n]$ vagy $I_n = [n, n + 1]$ intervallumok korlátosak, zártak és nemüresek, de már $I_1 \cap I_2 = \emptyset$.)* $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a Cantor-tulajdonság levezetése a teljességi axiómából.**

**Tétel (Cantor-féle közösrész-tétel):** *Ha $I_n = [a_n, b_n]$ ($n \in \mathbb{N}$) nemüres ($a_n \le b_n$), korlátos, zárt, egymásba skatulyázott intervallumok ($I_1 \supseteq I_2 \supseteq \dots$), akkor $\bigcap_{n=1}^\infty [a_n, b_n] \neq \emptyset$.*

**Bizonyítás a teljességi axiómából:**
1. Az $I_{n+1} \subseteq I_n$ feltétel pontosan azt jelenti, hogy
   $$a_1 \le a_2 \le \dots \le a_n \le b_n \le \dots \le b_2 \le b_1.$$
2. Állítás: *Minden $n, m \in \mathbb{N}$-re $a_n \le b_m$.* Valóban: ha $n \le m$, akkor a bal végpontok monotonitása miatt $a_n \le a_m \le b_m$; ha $n > m$, akkor a jobb végpontok monotonitása miatt $a_n \le b_n \le b_m$.
3. Tekintsük a bal végpontok $A = \{a_n : n \in \mathbb{N}\}$ halmazát. Ez nemüres, és az előző pont szerint minden $b_m$ felső korlátja $A$-nak ($b_1$ is). A teljességi axióma alapján létezik $\xi = \sup A \in \mathbb{R}$.
4. Mivel $\xi$ felső korlátja $A$-nak, minden $n$-re $a_n \le \xi$. Mivel pedig minden $b_n$ felső korlátja $A$-nak, $\xi$ mint a *legkisebb* felső korlát teljesíti a $\xi \le b_n$ egyenlőtlenséget is!
5. Összevetve: minden $n \in \mathbb{N}$-re $a_n \le \xi \le b_n$, tehát $\xi \in \bigcap_{n=1}^\infty [a_n, b_n]$. $\blacksquare$

*További megjegyzés:* Ha ráadásul $\lim_{n \to \infty}(b_n - a_n) = 0$, akkor az intervallumok metszete **egyetlen pont** (ha $\xi, \eta \in \bigcap_n [a_n, b_n]$, akkor $|\xi - \eta| \le b_n - a_n \to 0 \implies \xi = \eta$). A $\mathbb{Q}$-ban a Cantor-tulajdonság nem igaz (a $\sqrt{2}$ tizedes közelítéseinek zárt racionális intervallumai nem tartalmaznak közös racionális számot).
:::

---

## 12. feladat

Bizonyítsuk be, hogy $\lg 6$ irracionális!

**Megoldás.**

A $\lg 6 = \log_{10} 6$ jelölés a $10$-es alapú logaritmust jelenti, azaz azt a számot, amelyre $10^{\lg 6} = 6$. Mivel $6 > 1 = 10^0$ és a $t \mapsto 10^t$ exponenciális függvény szigorúan növekvő, ezért $\lg 6 > 0$.

Bizonyítsunk **indirekt** módon! Tegyük fel, hogy $\lg 6$ racionális: mivel pozitív, felírható két pozitív egész szám hányadosaként:
$$\lg 6 = \frac{p}{q}, \qquad \text{ahol } p, q \in \mathbb{N} = \{1, 2, 3, \dots\}.$$
A logaritmus definíciója szerint ez ekvivalens a
$$10^{p/q} = 6$$
egyenlőséggel. Emeljük mindkét oldalt a pozitív $q$-adik hatványra (pozitív számokra ez ekvivalens átalakítás):
$$\left(10^{p/q}\right)^q = 6^q \iff 10^p = 6^q.$$
Bontsuk fel a két alapot prímszámok szorzatára ($10 = 2 \cdot 5$ és $6 = 2 \cdot 3$):
$$(2 \cdot 5)^p = (2 \cdot 3)^q \iff 2^p \cdot 5^p = 2^q \cdot 3^q.$$
Vizsgáljuk meg a két oldalon megjelenő prímtényezőket!
- Mivel $q \ge 1$, a jobb oldalon a $3$-as prímtényező kitevője $q \ge 1$, tehát **a jobb oldal osztható $3$-mal** (és $5$-tel nem osztható).
- A bal oldalon viszont csak $2$-es és $5$-ös prímtényezők szorzata áll (a $3$-as prím kitevője $0$); a számelmélet alaptétele (a prímtényezős felbontás egyértelműsége) szerint $2^p \cdot 5^p$ **nem osztható $3$-mal**!

Ellentmondásra jutottunk, tehát a feltevésünk hamis volt: **$\lg 6$ irracionális**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — logaritmusok irracionalitása és a számelmélet alaptétele.**

**1. Általános tétel:**
*Legyen $a, b \in \mathbb{N}$, $a \ge 2$, $b \ge 2$. Mikor racionális $\log_a b$?*
Ha $\log_a b = \frac{p}{q}$ ($p, q \in \mathbb{N}$), akkor $a^p = b^q$. A számelmélet alaptétele szerint $a$ és $b$ prímtényezős felbontásában pontosan **ugyanazoknak a prímeknek** kell szerepelniük, és kitevőik arányának mindegyik prímre ugyanannak ($\frac{q}{p}$) kell lennie!
*Következmény:* Ha van olyan prím, amely az egyiket osztja, a másikat nem (mint itt $3 \mid 6$, de $3 \nmid 10$, vagy $5 \mid 10$, de $5 \nmid 6$), akkor $\log_a b$ biztosan **irracionális** (sőt ekkor $\log_a b = \frac{\ln b}{\ln a}$ a Gelfond–Schneider-tétel szerint transzcendens is).

**2. Miért elég csak a prímtényezős felbontás egyértelműségét használni?**
Könnyű külön is ellenőrizni: $2^p \cdot 5^p$ egyetlen prímszámmal osztható, a $2$-vel és az $5$-tel (Eukleidész lemmája szerint ha $3 \mid 2^p 5^p$, akkor $3 \mid 2$ vagy $3 \mid 5$ teljesülne, ami hamis). Ugyanígy az $5$-ös prímre is kijön az ellentmondás: $5 \mid 10^p = 6^q \implies 5 \mid 2$ vagy $5 \mid 3$, lehetetlen!
:::

---

## 13. feladat

30 gyerek egy $5 \times 6$-os téglalap alakú rács pontjaiban áll. Minden sorból kiválasztjuk a legmagasabbat, majd ezek közül a legalacsonyabbat. Legyen ez a gyerek $A$. Ezután minden oszlopból kiválasztjuk a legalacsonyabbat, majd ezek közül a legmagasabbat. Legyen ez a gyerek $B$. Hogyan viszonyul egymáshoz $A$ és $B$ magassága?

**Megoldás.**

**$B$ magassága nem nagyobb $A$ magasságánál** (azaz $B$ alacsonyabb vagy egyforma magas $A$-val: $m(B) \le m(A)$). Mindkét eset (az egyenlőség és a szigorú egyenlőtlenség is) előfordulhat.

### 1. Az $m(B) \le m(A)$ egyenlőtlenség bizonyítása

Jelölje $m(X)$ az $X$ gyerek magasságát (és jelölje $m_{ij}$ az $i$-edik sor $j$-edik oszlopában álló gyerek magasságát, ahol $1 \le i \le 5$, $1 \le j \le 6$).
- $A$ az egyik sor legmagasabbja (majd ezek közül a legalacsonyabb). Tegyük fel, hogy $A$ az **$i_0$-adik sorban** áll. Ekkor $A$ a legmagasabb az $i_0$-adik sor összes gyereke között:
  $$m_{i_0 j} \le m(A) \qquad (\forall j \in \{1, \dots, 6\}).$$
- $B$ az egyik oszlop legalacsonyabbja (majd ezek közül a legmagasabb). Tegyük fel, hogy $B$ a **$j_0$-adik oszlopban** áll. Ekkor $B$ a legalacsonyabb a $j_0$-adik oszlop összes gyereke között:
  $$m(B) \le m_{i j_0} \qquad (\forall i \in \{1, \dots, 5\}).$$

Tekintsük most azt a **$C$ gyereket**, aki pontosan az $i_0$-adik sor és a $j_0$-adik oszlop metszéspontjában áll (magassága $m(C) = m_{i_0 j_0}$)!
- Mivel $C$ ugyanabban a sorban ($i_0$) áll, mint $A$, és $A$ sorában a legmagasabb: $m(C) \le m(A)$.
- Mivel $C$ ugyanabban az oszlopban ($j_0$) áll, mint $B$, és $B$ oszlopában a legalacsonyabb: $m(B) \le m(C)$.

A rendezés tranzitivitása miatt a két egyenlőtlenség összekapcsolható:
$$m(B) \le m(C) \le m(A) \implies m(B) \le m(A). \quad \blacksquare$$

*(Megjegyzés: ha egy sorban vagy oszlopban több egyforma magasságú szélső gyerek is van, $A$ és $B$ magassága akkor is egyértelmű: $m(A) = \min_{1 \le i \le 5} \max_{1 \le j \le 6} m_{ij}$ és $m(B) = \max_{1 \le j \le 6} \min_{1 \le i \le 5} m_{ij}$, és a fenti lánc bármely $A, B$ választásra működik!)*

### 2. Előfordulhat-e egyenlőség és szigorú egyenlőtlenség is?

- **Egyenlőség ($m(B) = m(A)$):** Ha például minden gyerek egyforma magas (pl. $150\text{ cm}$), akkor $m(A) = m(B) = 150\text{ cm}$. Akkor is lehet egyenlőség, ha minden magasság különböző: pl. ha az $(i, j)$ gyerek magassága $6(i - 1) + j$ ($1, 2, \dots, 30$), akkor minden sor maximuma $6i$ (ezek minimuma az 1. sorban $6$), míg minden oszlop minimuma $j$ (ezek maximuma a 6. oszlopban szintén $6$, ugyanaz a $(1, 6)$ gyerek!).
- **Szigorú egyenlőtlenség ($m(B) < m(A)$):** Válasszunk sakktábla-mintázatot: az $(i, j)$ helyen álló gyerek legyen $2\text{ m}$, ha $i + j$ páros, és $1\text{ m}$, ha $i + j$ páratlan (ha különböző magasságokat akarunk, legyen $m_{ij} = 2 + 0{,}01(6i + j)$ páros $i + j$-re és $1 + 0{,}01(6i + j)$ páratlan $i + j$-re).
  - Minden sorban van legalább egy $2$ körüli magasságú gyerek, így a sorok maximumai mind $\ge 2$, tehát $m(A) \ge 2$.
  - Minden oszlopban van legalább egy $1$ körüli magasságú gyerek, így az oszlopok minimumai mind $< 1{,}5$, tehát $m(B) < 1{,}5 < 2 \le m(A)$.

::: elmelet
**Elméleti háttér és bizonyítás — a minimax-egyenlőtlenség ($\sup\inf \le \inf\sup$).**

**Tétel (Általános minimax-egyenlőtlenség):**
*Legyen $I, J \neq \emptyset$ két tetszőleges halmaz, és $f : I \times J \to \mathbb{R}$ egy korlátos függvény. Ekkor mindig teljesül:*
$$\sup_{j \in J} \inf_{i \in I} f(i, j) \;\le\; \inf_{i \in I} \sup_{j \in J} f(i, j).$$

**Bizonyítás:**
1. Rögzítsünk tetszőleges $i_0 \in I$ és $j_0 \in J$ elemeket. Az infimum és szuprémum definíciójából azonnal:
   $$\inf_{i \in I} f(i, j_0) \le f(i_0, j_0) \le \sup_{j \in J} f(i_0, j).$$
2. Tartsa meg $i_0$-t rögzítve, és vegyük a bal oldal szuprémumát $j_0 \in J$ szerint: mivel a jobb oldal független $j_0$-tól, az felső korlátja a bal oldalnak minden $j_0$-ra, tehát a legkisebb felső korlát is $\le \sup_{j \in J} f(i_0, j)$:
   $$\sup_{j_0 \in J} \inf_{i \in I} f(i, j_0) \le \sup_{j \in J} f(i_0, j).$$
3. Most a bal oldal független $i_0$-tól, tehát alsó korlátja a jobb oldalnak minden $i_0 \in I$-re; a legnagyobb alsó korlát is nagyobb vagy egyenlő nála:
   $$\sup_{j \in J} \inf_{i \in I} f(i, j) \le \inf_{i \in I} \sup_{j \in J} f(i, j). \quad \blacksquare$$

*Hol találkozunk vele?*
- **Sorozatok limesz szuperiorja és inferiorja:** $\liminf_{n \to \infty} a_n = \sup_N \inf_{n \ge N} a_n \le \inf_N \sup_{n \ge N} a_n = \limsup_{n \to \infty} a_n$.
- **Játékelmélet:** Zéróösszegű kétszemélyes játékokban a garantált minimum ($\max\min$) soha nem haladja meg a másik játékos által legfeljebb engedett maximumot ($\min\max$); egyenlőség pontosan **nyeregpont** fennállásakor van (mint az $1, \dots, 30$ példában a $(1, 6)$ elem).
:::

---

## 14. feladat

Ha létezik, akkor $\sup H$ egyértelmű.

**Megoldás.**

A szuprémum definíciója szerint a $H \subseteq \mathbb{R}$ halmaz **szuprémuma** a $H$ halmaz felső korlátai közül a legkisebb: vagyis $s$ akkor és csak akkor szuprémuma $H$-nak, ha
1. $s$ felső korlátja $H$-nak ($\forall x \in H : x \le s$), és
2. minden felső korlátnál kisebb vagy egyenlő (ha $K$ felső korlátja $H$-nak, akkor $s \le K$).

### 1. bizonyítás (közvetlenül az antiszimmetriából)

Tegyük fel, hogy $s_1$ és $s_2$ is szuprémuma a $H$ halmaznak.
- Mivel $s_1$ szuprémuma $H$-nak (tehát a legkisebb felső korlát), $s_2$ pedig felső korlátja $H$-nak, a 2. tulajdonság szerint:
  $$s_1 \le s_2.$$
- Szimmetrikusan, mivel $s_2$ is szuprémuma $H$-nak, $s_1$ pedig felső korlátja $H$-nak:
  $$s_2 \le s_1.$$

Mivel az $\mathbb{R}$-beli $\le$ reláció **antiszimmetrikus** ($s_1 \le s_2$ és $s_2 \le s_1 \implies s_1 = s_2$), szükségképpen **$s_1 = s_2$**.

### 2. bizonyítás (indirekt, a trichotómiából)

Tegyük fel indirekt, hogy létezik két különböző szuprémum: $s_1 \neq s_2$. A trichotómia axiómája szerint az egyenlőtlenség két irányú lehet; feltehető (szerepcserével), hogy $s_1 < s_2$. Ekkor azonban $s_1$ olyan felső korlátja $H$-nak, amely szigorúan kisebb $s_2$-nél — ami ellentmond annak, hogy $s_2$ a *legkisebb* felső korlát! Tehát $s_1 = s_2$. $\blacksquare$

::: elmelet
**Elméleti háttér — az egyértelműségi bizonyítások szerepe és párhuzamai az analízisben.**

**1. Miért kell külön igazolni az egyértelműséget?**
A „$\sup H$” jelölés egy konkrét számra utal; matematikailag csak akkor szabad ilyen függvényszerű jelölést bevezetni, ha garantált, hogy *legfeljebb egy* ilyen szám létezik (különben nem tudnánk, melyikről beszélünk). A teljességi axióma garantálja a **létezést**, ez a tétel pedig az **egyértelműséget** — a kettő együtt teszi jóldefiniálttá a $\sup H$ szimbólumot minden nemüres, felülről korlátos halmazra.

**2. Ugyanez az érv működik $\min$, $\max$ és $\inf$ esetén:**
Ha $F(H)$ a $H$ felső korlátainak halmaza, akkor $\sup H = \min F(H)$. Tetszőleges $A \subseteq \mathbb{R}$ halmaz minimuma egyértelmű, mert ha $m_1, m_2 \in A$ is minimum, akkor $m_1 \le m_2$ és $m_2 \le m_1 \implies m_1 = m_2$.

**3. Párhuzam a határérték egyértelműségével:**
Egy $(a_n)$ sorozat határértéke ($a = \lim a_n$) is egyértelmű, de ott nem rendezési érvelés, hanem a háromszög-egyenlőtlenség adja: ha $a \neq b$ mindkettő határérték volna, akkor $\varepsilon = \frac{|a - b|}{2} > 0$-ra elég nagy $n$-re $|a - b| \le |a - a_n| + |a_n - b| < \varepsilon + \varepsilon = |a - b|$, ellentmondás!
:::

---

## 15. feladat

Bizonyítsuk be, hogy $x^2 + \frac{1}{x^2} \ge 2$, ha $x \neq 0$.

**Megoldás.**

Mivel $x \neq 0$, mindkét tag értelmezve van és pozitív ($x^2 > 0$). Az egyenlőtlenséget kétféleképpen is azonnal igazolhatjuk:

### 1. módszer: Teljes négyzetté alakítás (elemi algebra)

Vonjuk ki a jobb oldalt a bal oldalból, és alakítsuk teljes négyzetté:
$$x^2 + \frac{1}{x^2} - 2 = x^2 - 2 \cdot x \cdot \frac{1}{x} + \left(\frac{1}{x}\right)^2 = \left(x - \frac{1}{x}\right)^2.$$
Mivel bármely valós szám négyzete nemnegatív, ezért:
$$\left(x - \frac{1}{x}\right)^2 \ge 0 \implies x^2 + \frac{1}{x^2} \ge 2.$$
Egyenlőség pontosan akkor áll fenn, ha $x - \frac{1}{x} = 0 \iff x^2 = 1 \iff x = 1$ vagy $x = -1$.

### 2. módszer: A számtani–mértani közép egyenlőtlensége

Alkalmazzuk az $A \ge G$ egyenlőtlenséget az $u = x^2 > 0$ és $v = \frac{1}{x^2} > 0$ pozitív számokra:
$$\frac{x^2 + \frac{1}{x^2}}{2} \ge \sqrt{x^2 \cdot \frac{1}{x^2}} = \sqrt{1} = 1.$$
Mindkét oldalt megszorozva $2$-vel:
$$x^2 + \frac{1}{x^2} \ge 2.$$
Egyenlőség pontosan akkor áll fenn, ha $x^2 = \frac{1}{x^2} \iff x^4 = 1 \iff x = \pm 1$. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — két szám számtani–mértani egyenlőtlensége és a $t + \frac{1}{t}$ függvény.**

**1. Tétel (Két nemnegatív szám közepeinek láncolata):**
*Tetszőleges $u, v > 0$ számokra:*
$$\frac{2}{\frac{1}{u} + \frac{1}{v}} \le \sqrt{uv} \le \frac{u + v}{2} \le \sqrt{\frac{u^2 + v^2}{2}},$$
*és minden egyenlőtlenségben pontosan akkor áll fenn egyenlőség, ha $u = v$.*
*Bizonyítások:*
- $G \le A$: $\frac{u + v}{2} - \sqrt{uv} = \frac{(\sqrt{u} - \sqrt{v})^2}{2} \ge 0$.
- $H \le G$: Alkalmazzuk a $G \le A$-t $\frac{1}{u}, \frac{1}{v}$-re: $\sqrt{\frac{1}{uv}} \le \frac{\frac{1}{u} + \frac{1}{v}}{2}$, és vegyük a pozitív számok reciprokát!
- $A \le Q$: $Q^2 - A^2 = \frac{u^2 + v^2}{2} - \left(\frac{u + v}{2}\right)^2 = \frac{2u^2 + 2v^2 - (u^2 + 2uv + v^2)}{4} = \frac{(u - v)^2}{4} \ge 0$. $\blacksquare$

**2. A pozitív $t + \frac{1}{t}$ tulajdonsága:**
Ugyanez a trükk adja, hogy minden $t > 0$-ra $t + \frac{1}{t} \ge 2$, míg minden $t < 0$-ra (a $-t > 0$-ra alkalmazva) $t + \frac{1}{t} \le -2$. Ennek szép következménye, hogy a $f(x) = x + \frac{1}{x}$ függvény értékkészlete $(-\infty, -2] \cup [2, +\infty)$ — a $(-2, 2)$ intervallumba egyetlen értéke sem esik!
:::

---

## 16. feladat

Bizonyítsuk be, hogy a) $n! \le n^n$, b) $n! \le \left(\frac{n+1}{2}\right)^n$.

**Megoldás.**

A faktoriális definíciója szerint $n! = 1 \cdot 2 \cdot 3 \cdots n$ ($n \in \mathbb{N}$).

### (a) $n! \le n^n$

Az $n! = \prod_{k=1}^n k$ szorzatban pontosan $n$ darab tényező szerepel, és mindegyik $k \in \{1, 2, \dots, n\}$ tényező teljesíti a $1 \le k \le n$ egyenlőtlenséget. Mivel pozitív számokat becsülünk felülről, a szorzat is becsülhető a nagyobb tényezők szorzatával:
$$n! = 1 \cdot 2 \cdot 3 \cdots n \le \underbrace{n \cdot n \cdot n \cdots n}_{n \text{ db}} = n^n.$$
Egyenlőség pontosan $n = 1$ esetén áll ($1! = 1 = 1^1$); minden $n \ge 2$-re szigorúan $n! < n^n$ (mert már az első tényező $1 < n$).

### (b) $n! \le \left(\frac{n+1}{2}\right)^n$

**1. bizonyítás (számtani–mértani közép egyenlőtlensége):**
Alkalmazzuk az $n$-változós számtani–mértani közép egyenlőtlenséget az $1, 2, \dots, n$ pozitív egészekre!
- A mértani közepük: $G = \sqrt[n]{1 \cdot 2 \cdots n} = \sqrt[n]{n!}$.
- A számtani közepük (felhasználva az $1 + 2 + \dots + n = \frac{n(n+1)}{2}$ összegképletet):
  $$A = \frac{1 + 2 + \dots + n}{n} = \frac{\frac{n(n+1)}{2}}{n} = \frac{n + 1}{2}.$$
Mivel $G \le A$:
$$\sqrt[n]{n!} \le \frac{n + 1}{2}.$$
Mindkét oldal pozitív, ezért $n$-edik hatványra emelve (a $t \mapsto t^n$ szigorú monotonitása miatt):
$$n! \le \left(\frac{n + 1}{2}\right)^n.$$
Egyenlőség pontosan akkor áll, ha az összes tag egyenlő ($1 = 2 = \dots = n$), vagyis csak $n = 1$-re; $n \ge 2$-re szigorú egyenlőtlenség áll fenn.

**2. bizonyítás (párosítással, a többváltozós $A \ge G$ nélkül is!):**
Írjuk fel $(n!)^2$-et úgy, hogy az egyik szorzatot előre, a másikat visszafelé rendezzük, majd páronként szorozzuk össze az egymás alatt álló tényezőket:
$$(n!)^2 = (1 \cdot 2 \cdots n) \cdot \big(n \cdot (n-1) \cdots 1\big) = \prod_{k=1}^{n} k(n + 1 - k).$$
Minden $k$-adik párban a két tényező összege állandó: $k + (n + 1 - k) = n + 1$. A **kétváltozós** számtani–mértani egyenlőtlenségből (vagy teljes négyzetté alakítással: $uv = \left(\frac{u+v}{2}\right)^2 - \left(\frac{u-v}{2}\right)^2 \le \left(\frac{u+v}{2}\right)^2$):
$$k(n + 1 - k) \le \left(\frac{k + (n + 1 - k)}{2}\right)^2 = \left(\frac{n + 1}{2}\right)^2.$$
Összeszorozva mind az $n$ darab pozitív egyenlőtlenséget:
$$(n!)^2 \le \prod_{k=1}^n \left(\frac{n + 1}{2}\right)^2 = \left(\frac{n + 1}{2}\right)^{2n},$$
ahonnan négyzetgyököt vonva $n! \le \left(\frac{n + 1}{2}\right)^n$. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az $n$-tagú számtani–mértani egyenlőtlenség és a faktoriális becslései.**

**1. Tétel (Számtani–mértani közép egyenlőtlensége $n$ tagra):**
*Ha $a_1, a_2, \dots, a_n > 0$, akkor $\sqrt[n]{a_1 a_2 \cdots a_n} \le \frac{a_1 + a_2 + \dots + a_n}{n}$, és egyenlőség pontosan akkor áll fenn, ha $a_1 = a_2 = \dots = a_n$.*
*Bizonyítás (teljes indukció Cauchy „előre-hátra” trükkjével):*
1. Először belátjuk minden $n = 2^k$ kettőhatványra: $k = 1$-re ($n = 2$) láttuk a 15. feladatban. Ha $2^k$-ra igaz, akkor $2^{k+1}$ tagnál osszuk két $2^k$-as csoportra:
   $$\sqrt[2^{k+1}]{a_1\cdots a_{2^{k+1}}} = \sqrt{\sqrt[2^k]{a_1\cdots a_{2^k}} \cdot \sqrt[2^k]{a_{2^k+1}\cdots a_{2^{k+1}}}} \le \sqrt{A_1 \cdot A_2} \le \frac{A_1 + A_2}{2} = \frac{a_1 + \dots + a_{2^{k+1}}}{2^{k+1}}.$$
2. Tetszőleges $n$-re válasszunk $2^k > n$-et, és töltsük ki a hiányzó $2^k - n$ helyet a számtani közép $A = \frac{a_1 + \dots + a_n}{n}$ másolataival! Ezen $2^k$ szám számtani közepe továbbra is $A$, így a kettőhatvány-eset szerint:
   $$a_1 \cdots a_n \cdot A^{2^k - n} \le A^{2^k} \implies a_1 \cdots a_n \le A^n \implies \sqrt[n]{a_1 \cdots a_n} \le A. \quad \blacksquare$$

**2. Mennyire élesek az $n!$ felső becslései?**
Míg az $n! \le n^n$ becslés kb. $e^n$-szeresével túlbecsüli $n!$-t (mivel a Stirling-formula szerint $n! \sim \sqrt{2\pi n}\left(\frac{n}{e}\right)^n$), a (b) rész $\left(\frac{n+1}{2}\right)^n$ becslése már lényegesen jobb: $\approx \left(\frac{e}{2}\right)^n \approx 1{,}36^n$ faktorral marad felette. (Sőt a $21.$ feladatban alsó becslésként $n! \ge (n/2)^{n/2}$, a $32^*.$ feladatban pedig $n! > (n/4)^n$ szerepel!)
:::

---

## 17. feladat

Mutassuk meg, hogy ha $A, B \subset \mathbb{R}$, $A \neq \emptyset$, $B \neq \emptyset$, akkor $\sup (A + B) = \sup A + \sup B$.

**Megoldás.**

A két halmaz Minkowski-összege: $A + B = \{a + b : a \in A,\ b \in B\}$. Mivel $A \neq \emptyset$ és $B \neq \emptyset$, ezért $A + B \neq \emptyset$. Vizsgáljuk meg külön a korlátos és a nem korlátos esetet!

### 1. eset: $A$ és $B$ is felülről korlátos

A teljességi axióma szerint létezik $s = \sup A \in \mathbb{R}$ és $t = \sup B \in \mathbb{R}$. Igazoljuk a szuprémum $\varepsilon$-os jellemzésének két feltételét $s + t$-re:

1. **$s + t$ felső korlátja $A + B$-nek:**
   Legyen $x \in A + B$ tetszőleges, tehát $x = a + b$ valamely $a \in A$, $b \in B$ elemekkel. Mivel $s$ felső korlátja $A$-nak ($a \le s$) és $t$ felső korlátja $B$-nek ($b \le t$), a két egyenlőtlenséget összeadva:
   $$x = a + b \le s + t.$$
   Így $A + B$ felülről korlátos, és $s + t$ felső korlátja (ebből $\sup(A + B) \le s + t$).

2. **Semmilyen $(s + t)$-nél kisebb szám nem felső korlátja $A + B$-nek:**
   Legyen $\varepsilon > 0$ tetszőleges! Ekkor $\frac{\varepsilon}{2} > 0$, így:
   - Mivel $s = \sup A$, az $s - \frac{\varepsilon}{2}$ szám nem felső korlátja $A$-nak: létezik $a \in A$, amelyre $a > s - \frac{\varepsilon}{2}$.
   - Mivel $t = \sup B$, a $t - \frac{\varepsilon}{2}$ szám nem felső korlátja $B$-nek: létezik $b \in B$, amelyre $b > t - \frac{\varepsilon}{2}$.
   Adjuk össze a két egyenlőtlenséget:
   $$a + b > \left(s - \frac{\varepsilon}{2}\right) + \left(t - \frac{\varepsilon}{2}\right) = (s + t) - \varepsilon.$$
   Mivel $a + b \in A + B$, az $(s + t) - \varepsilon$ szám nem felső korlátja $A + B$-nek!

Mindkét feltétel teljesül, tehát $\sup(A + B) = s + t = \sup A + \sup B$.

### 2. eset: Legalább az egyik halmaz felülről nem korlátos

Szimmetria miatt tegyük fel, hogy $A$ felülről nem korlátos (azaz $\sup A = +\infty$). Válasszunk ki egy rögzített $b_0 \in B$ elemet ($B \neq \emptyset$ miatt létezik). Bármely $K \in \mathbb{R}$ számhoz — mivel $A$ felülről nem korlátos — létezik olyan $a \in A$, amelyre $a > K - b_0$. Ekkor azonban $a + b_0 \in A + B$ és $a + b_0 > K$.
Tehát $A + B$ sem felülről korlátos, vagyis a bővített számegyenesen ($\sup A + \sup B = +\infty + \sup B = +\infty$, hiszen $\sup B > -\infty$) az egyenlőség ekkor is teljesül. $\blacksquare$

::: elmelet
**Elméleti háttér — az „$\frac{\varepsilon}{2}$-trükk” és más halmazműveletek szuprémuma.**

**1. Az $\frac{\varepsilon}{2}$-trükk mint általános minta:**
Amikor két közelítés összegének a hibáját $\varepsilon$ alatt akarjuk tartani, a megengedett $\varepsilon$ hibát előre szétosztjuk $\frac{\varepsilon}{2} + \frac{\varepsilon}{2}$ módon a két összetevő között. Pontosan ugyanezzel az ötlettel bizonyítjuk később, hogy ha $a_n \to a$ és $b_n \to b$, akkor $a_n + b_n \to a + b$:
$$|(a_n + b_n) - (a + b)| \le |a_n - a| + |b_n - b| < \frac{\varepsilon}{2} + \frac{\varepsilon}{2} = \varepsilon.$$

**2. Miért teljesül még az infimumokra és különbségekre?**
- $\inf(A + B) = -\sup(-(A + B)) = -\sup((-A) + (-B)) = -(\sup(-A) + \sup(-B)) = \inf A + \inf B$.
- *Különbség:* $A - B = A + (-B)$, így $\sup(A - B) = \sup A + \sup(-B) = \sup A - \inf B$! (Vigyázat: **nem** $\sup A - \sup B$! Például ha $A = \{0\}$ és $B = \{1, 2\}$, akkor $A - B = \{-1, -2\}$, $\sup(A - B) = -1 = 0 - 1 = \sup A - \inf B$, míg $\sup A - \sup B = -2$ hibás volna!)
- *Szorzat:* $\sup(A \cdot B) = \sup A \cdot \sup B$ csak akkor igaz általánosan, ha $A, B \subseteq [0, +\infty)$ nemnegatív eleműek (különben két nagy negatív szám szorzata nagy pozitív számot adhat: pl. $A = B = \{-3, 1\} \implies \sup(A \cdot B) = 9 \neq 1 \cdot 1$).
:::

---

## 18. feladat

a) Bizonyítsuk be, hogy $(1 + x)^r \le 1 + rx$, ha $r \in \mathbb{Q}$, $0 < r < 1$ és $x \ge -1$.

b) Bizonyítsuk be, hogy $(1 + x)^r \ge 1 + rx$, ha $r \in \mathbb{Q}$, $r > 1$ és $x \ge -1$.

**Megoldás.**

Mivel $x \ge -1$, azért $1 + x \ge 0$, tehát a pozitív racionális kitevős $(1 + x)^r$ hatvány mindig jóldefiniált és nemnegatív.

### (a) $0 < r < 1$ esetén $(1 + x)^r \le 1 + rx$

Írjuk fel a racionális $r$ számot $r = \frac{p}{q}$ alakban, ahol $p, q \in \mathbb{N}$ és $0 < p < q$ (hiszen $0 < r < 1$).
Tekintsünk $q$ darab nemnegatív valós számot:
- $p$ darab $(1 + x)$ számot, és
- $q - p$ darab $1$-est!

Alkalmazzuk erre a $q$ számra a **számtani–mértani közép egyenlőtlenségét**:
- Ha $x > -1$, minden szám szigorúan pozitív; ha $x = -1$, akkor $1 + x = 0$, és az egyenlőtlenség nemnegatív számokra is érvényes (bal oldala $0$, jobb oldala $1 - r > 0$).
- A mértani közép:
  $$\sqrt[q]{(1 + x)^p \cdot 1^{q - p}} = \left((1 + x)^p\right)^{1/q} = (1 + x)^{p/q} = (1 + x)^r.$$
- A számtani közép:
  $$\frac{p(1 + x) + (q - p) \cdot 1}{q} = \frac{p + px + q - p}{q} = \frac{q + px}{q} = 1 + \frac{p}{q} x = 1 + rx.$$
Így a $G \le A$ egyenlőtlenség pontosan a kívánt
$$(1 + x)^r \le 1 + rx$$
egyenlőtlenséget adja. Egyenlőség pontosan akkor áll fenn, ha a $q$ szám mind egyenlő, azaz $1 + x = 1 \iff x = 0$.

### (b) $r > 1$ esetén $(1 + x)^r \ge 1 + rx$

Különböztessünk meg két esetet az $1 + rx$ jobb oldal előjele szerint:

- **1. eset: $1 + rx < 0$.**
  Ekkor a bal oldal nemnegatív ($(1 + x)^r \ge 0$), míg a jobb oldal negatív ($1 + rx < 0$), így a $(1 + x)^r > 1 + rx$ szigorú egyenlőtlenség automatikusan teljesül.

- **2. eset: $1 + rx \ge 0$.**
  Vezessük be az $y = rx$ jelölést! Mivel $1 + rx \ge 0$, azért $y \ge -1$.
  Továbbá, mivel $r \in \mathbb{Q}$ és $r > 1$, a reciproka $r' = \frac{1}{r} \in \mathbb{Q}$ teljesíti a $0 < \frac{1}{r} < 1$ feltételt.
  Alkalmazzuk tehát az **(a) rész** eredményét az $r' = \frac{1}{r} \in (0, 1)$ kitevőre és az $y = rx \ge -1$ számra:
  $$(1 + rx)^{1/r} = (1 + y)^{1/r} \le 1 + \frac{1}{r} y = 1 + \frac{1}{r}(rx) = 1 + x.$$
  Mivel az egyenlőtlenség mindkét oldala nemnegatív ($1 + rx \ge 0$ és $1 + x \ge 0$), és a $t \mapsto t^r$ hatványfüggvény $[0, +\infty)$-en szigorúan monoton növekvő, mindkét oldalt $r$-edik hatványra emelhetjük az egyenlőtlenség irányának megtartásával:
  $$\left((1 + rx)^{1/r}\right)^r \le (1 + x)^r \iff 1 + rx \le (1 + x)^r.$$
  Egyenlőség pontosan akkor áll fenn, ha $y = 0 \iff x = 0$. $\blacksquare$

::: elmelet
**Elméleti háttér — az általános Bernoulli-egyenlőtlenség és geometriai jelentése.**

**1. Teljes áttekintés az $r$ kitevőről ($x \ge -1$ mellett):**
- Ha $r \in [0, 1]$: $(1 + x)^r \le 1 + rx$ (konkáv görbe: az érintő alatt fut).
- Ha $r \ge 1$ vagy $r \le 0$ ($x > -1$): $(1 + x)^r \ge 1 + rx$ (konvex görbe: az érintő felett fut). *(Az $r = -s < 0$ esetben ha $1 - sx \le 0$, triviális; ha $1 - sx > 0$, akkor $0 < s < 1$-re $(1 + x)^s \le 1 + sx \implies (1 + x)^{-s} \ge \frac{1}{1 + sx} \ge 1 - sx$ az $1 \ge 1 - s^2 x^2$ miatt, míg $s \ge 1$-re $1 - x > 0$ és $(1 + x)^{-1} \ge 1 - x$ alapján $(1 + x)^{-s} \ge (1 - x)^s \ge 1 - sx$.)*

**2. Miért éppen az $y = 1 + rx$ egyenes szerepel a jobb oldalon?**
Az $f(x) = (1 + x)^r$ függvény $x_0 = 0$-beli érintőegyenese éppen az $y = f(0) + f'(0) x = 1 + rx$ egyenes! A differenciálszámításban látni fogjuk, hogy $f''(x) = r(r - 1)(1 + x)^{r - 2}$:
- Ha $0 < r < 1$, akkor $r(r - 1) < 0 \implies f'' < 0 \implies f$ konkáv, grafikonja minden érintője *alatt* van.
- Ha $r > 1$ (vagy $r < 0$), akkor $r(r - 1) > 0 \implies f'' > 0 \implies f$ konvex, grafikonja minden érintője *felett* van.
Ezzel a szemszöggel a Bernoulli-egyenlőtlenség irányát soha nem lehet eltéveszteni!
:::

---

## 19. feladat

Mutassuk meg, hogy az arkhimédészi és a Cantor-tulajdonságokból / axiómákból levezethető a teljességi tulajdonság / axióma.

**Megoldás.**

Tegyük fel, hogy egy rendezett testben (a gyakorlat kontextusában $\mathbb{R}$-ben, ha a teljességi axióma helyett a másik kettőt fogadjuk el axiómaként) teljesül az **arkhimédészi** és a **Cantor-tulajdonság**. Legyen $H \neq \emptyset$ egy felülről korlátos halmaz; bizonyítandó, hogy létezik $\sup H$ (legkisebb felső korlát).

### 1. Intervallumfelező eljárás

- Kezdő intervallum $[a_0, b_0]$:
  - Mivel $H \neq \emptyset$, válasszunk egy $h \in H$ elemet, és legyen $a_0 = h - 1$. Mivel $a_0 < h \in H$, az $a_0$ **nem felső korlátja** $H$-nak.
  - Mivel $H$ felülről korlátos, létezik egy $b_0$ felső korlátja. (Mivel $a_0 < h \le b_0$, az $[a_0, b_0]$ intervallum nemüres.)
- Rekurzív felezés ($n \ge 0$): Ha $[a_n, b_n]$ már adott, vegyük a felezőpontját: $c_n = \frac{a_n + b_n}{2}$.
  - Ha $c_n$ felső korlátja $H$-nak, akkor legyen $[a_{n+1}, b_{n+1}] = [a_n, c_n]$.
  - Ha $c_n$ nem felső korlátja $H$-nak, akkor legyen $[a_{n+1}, b_{n+1}] = [c_n, b_n]$.

Teljes indukcióval minden $n \ge 0$-ra teljesülnek a következő **invariánsok**:
1. $a_n$ **nem felső korlátja** $H$-nak;
2. $b_n$ **felső korlátja** $H$-nak;
3. $[a_{n+1}, b_{n+1}] \subseteq [a_n, b_n]$ (egymásba skatulyázottak) és az intervallum hossza minden lépésben feleződik:
   $$b_n - a_n = \frac{b_0 - a_0}{2^n}.$$

### 2. A Cantor- és az arkhimédészi tulajdonság alkalmazása

Az $[a_n, b_n]$ intervallumok nemüresek (mert $a_n < b_n$: egy nem felső korlát szigorúan kisebb minden felső korlátnál), zártak, korlátosak és egymásba skatulyázottak. Így a **Cantor-tulajdonság** szerint létezik legalább egy közös pont:
$$\xi \in \bigcap_{n=0}^\infty [a_n, b_n], \qquad \text{azaz } a_n \le \xi \le b_n \quad (\forall n \ge 0).$$

Mielőtt igazolnánk, hogy $\xi = \sup H$, jegyezzük meg: minden $n \in \mathbb{N}$-re $2^n > n$ (indukcióval: $2^1 = 2 > 1$, és $2^{n+1} = 2\cdot 2^n > 2n \ge n + 1$). Ezért az **arkhimédészi tulajdonság** szerint bármely $\delta > 0$-hoz létezik olyan $n \in \mathbb{N}$, amelyre $n > \frac{b_0 - a_0}{\delta}$, és ekkor:
$$b_n - a_n = \frac{b_0 - a_0}{2^n} < \frac{b_0 - a_0}{n} < \delta.$$

### 3. Annak igazolása, hogy $\xi = \sup H$

1. **$\xi$ felső korlátja $H$-nak (indirekt):**
   Tegyük fel, hogy létezik $h \in H$ úgy, hogy $h > \xi$. Legyen $\delta = h - \xi > 0$. Válasszunk az előzőek szerint olyan $n$-et, amelyre $b_n - a_n < \delta$. Mivel $\xi \ge a_n$, azért:
   $$b_n = a_n + (b_n - a_n) \le \xi + (b_n - a_n) < \xi + \delta = h.$$
   Ám ez azt jelenti, hogy $b_n < h \in H$, vagyis $b_n$ **nem** felső korlátja $H$-nak — ellentmondás a 2. invariánssal! Tehát $\forall h \in H : h \le \xi$.

2. **$\xi$ a legkisebb felső korlát (indirekt):**
   Tegyük fel, hogy létezik egy $\eta < \xi$ felső korlátja $H$-nak. Legyen $\delta = \xi - \eta > 0$, és válasszunk $n$-et úgy, hogy $b_n - a_n < \delta$. Mivel $\xi \le b_n$, azért:
   $$a_n = b_n - (b_n - a_n) \ge \xi - (b_n - a_n) > \xi - \delta = \eta.$$
   Mivel $\eta$ felső korlátja $H$-nak és $a_n > \eta$, az $a_n$ is felső korlátja lenne $H$-nak — ellentmondás az 1. invariánssal!

Mindkét tulajdonság teljesül, tehát $\xi = \sup H$. $\blacksquare$

::: elmelet
**Elméleti háttér — a valós számok teljességének ekvivalens axiómái.**

**1. Ekvivalens megfogalmazások:**
Egy rendezett testben a következő axiómarendszerek egymással logikailag ekvivalensek (bármelyiket elfogadva levezethető a többi):
1. **Teljességi (szuprémum-) axióma:** Minden nemüres, felülről korlátos halmaznak van szuprémuma.
2. **Arkhimédészi tulajdonság + Cantor-féle közösrész-tétel:** (A 11. és 19. feladat együtt igazolja az (1) $\iff$ (2) ekvivalenciát!)
3. **Monoton sorozatok tétele:** Minden felülről korlátos, monoton növekvő sorozat konvergens *(az arkhimédészi tulajdonság nélkül nem igaz? De, a monoton konvergencia önmagában implikálja az arkhimédészi tulajdonságot is! Ha $\mathbb{N}$ korlátos volna, a $a_n = n$ monoton növekvő korlátos sorozat konvergálna valami $L$-hez, de $a_{n+1} - a_n = 1 \not\to 0$!)*.
4. **Arkhimédészi tulajdonság + Cauchy-kritérium:** Minden Cauchy-sorozat konvergens.
5. **Bolzano–Weierstrass-tétel:** Minden korlátos sorozatnak van konvergens részsorozata.

**2. Miért kell az arkhimédészi tulajdonság a Cantor-axióma mellé?**
Léteznek olyan nem-arkhimédészi rendezett testek (pl. a racionális törtfüggvények $\mathbb{R}(x)$ teste alkalmas rendezéssel, vagy a hipervalós számok teste), amelyekben teljesülhet a Cantor-tulajdonság vagy annak egy gyenge változata nélkül az arkhimédésziség: ha $x$ „végtelenül nagy”, az $1/2^n$ még mindig nem tud kisebb lenni, mint $1/x$! Az arkhimédészi tulajdonság pontosan azt zárja ki, hogy létezzenek „végtelenül kicsi” pozitív vagy „végtelenül nagy” elemek, és ezzel biztosítja, hogy a felezett intervallumok hossza minden pozitív távolságnál kisebbre zsugorodjon.
:::

---

## 20. feladat

Adott felszínű téglatestek közül melyiknek a legnagyobb a térfogata?

**Megoldás.**

**Adott felszínű téglatestek közül a kockának a legnagyobb a térfogata.**

### Részletes levezetés

Legyenek a téglatest élei $a, b, c > 0$. Ekkor a rögzített felszín $F > 0$ és a maximalizálandó térfogat $V > 0$:
$$F = 2(ab + bc + ca), \qquad V = abc.$$
Vegyük észre, hogy az $ab$, $bc$, $ca$ lap-területek mind pozitívak, összegük állandó:
$$ab + bc + ca = \frac{F}{2},$$
szorzatuk pedig pontosan a térfogat négyzete:
$$(ab)(bc)(ca) = a^2 b^2 c^2 = (abc)^2 = V^2.$$

Alkalmazzuk a háromváltozós **számtani–mértani közép egyenlőtlenségét** az $ab$, $bc$ és $ca$ pozitív számokra:
$$\sqrt[3]{(ab)(bc)(ca)} \le \frac{ab + bc + ca}{3}.$$
Helyettesítsük be a $V^2$ és $\frac{F}{2}$ kifejezéseket:
$$\sqrt[3]{V^2} = V^{2/3} \le \frac{F/2}{3} = \frac{F}{6}.$$
Mivel mindkét oldal pozitív és a $t \mapsto t^{3/2}$ függvény szigorúan monoton nő a $(0, +\infty)$ félegyenesen, emeljük mindkét oldalt $\frac{3}{2}$-edik hatványra (ekvivalensen: emeljük köbre $V^2 \le \left(\frac{F}{6}\right)^3$, majd vonjunk négyzetgyököt):
$$V \le \left(\frac{F}{6}\right)^{3/2} = \frac{F\sqrt{F}}{6\sqrt{6}}.$$

**Mikor áll fenn egyenlőség?**
A számtani–mértani közép egyenlőtlenségében pontosan akkor van egyenlőség, ha a vizsgált pozitív tagok mind egyenlők:
$$ab = bc = ca.$$
- Az $ab = bc$ egyenletből $b > 0$-val egyszerűsítve $a = c$.
- A $bc = ca$ egyenletből $c > 0$-val egyszerűsítve $b = a$.
Tehát $a = b = c$, azaz a téglatest **kocka**! Az élhossza $6a^2 = F \implies a = \sqrt{\frac{F}{6}}$, amely valóban létező pozitív élhossz, így a $\left(\frac{F}{6}\right)^{3/2}$ felső korlát elérhető maximum. $\blacksquare$

::: elmelet
**Elméleti háttér — feltételes szélsőérték-feladatok és a duális izoperimetrikus elv.**

**1. Miért működik itt a számtani–mértani közép a deriválás nélkül is?**
Differenciálszámítással (kétváltozós szélsőérték vagy Lagrange-multiplikátorok) csak stacionárius pontokat keresnénk, és külön globális vizsgálatra lenne szükség a határviselkedéshez ($a \to 0$ vagy $a \to \infty$). A számtani–mértani egyenlőtlenség ezzel szemben azonnal **globális** felső korlátot ad *minden* $a, b, c > 0$-ra, és egy csapásra megadja az egyenlőség feltételét is!

**2. A „duális” kérdés (egyenlő térfogat mellett minimális felszín):**
Ugyanaz a $\sqrt[3]{V^2} \le \frac{F}{6}$ egyenlőtlenség visszafelé olvasva azonnal megválaszolja a fordított kérdést is:
$$F \ge 6 V^{2/3},$$
vagyis *adott térfogatú téglatestek közül a kockának a legkisebb a felszíne!*

**3. Általános szimmetria-elv:**
Optimalizálási feladatokban, ha a célfüggvény és a mellékfeltétel is szimmetrikus a változókra (és megfelelő konvexitási tulajdonsággal bír), az extremális konfiguráció szimmetrikus ($a = b = c$). Vigyázat: a konvexitás hiányában a szimmetrikus pont nem mindig minimum/maximum (pl. ha $a + b + c = 1$ mellett $a^2 + b^2 + c^2$ maximumát keressük, az nem $a=b=c$-nél van, hanem a peremen)!
:::

---

## 21. feladat

Mutassuk meg, hogy $100^n < n!$, ha $n$ elegendően nagy.

**Megoldás.**

**Explicit küszöb:** Minden $n > 20\,000$ természetes számra teljesül, hogy $100^n < n!$.

### 1. A faktoriális alsó becslése

Írjuk fel $n! = 1 \cdot 2 \cdots n$ szorzatát, és hagyjuk el a kisebb (az $\frac{n}{2}$-nél kisebb) tényezőket (mivel minden elhagyott tényező $\ge 1$, a szorzat nem csökken, ha azokat $1$-gyel helyettesítjük). Becsüljük meg pontosan a megtartott „nagy” tényezőket paritás szerint:

- **Ha $n = 2m$ páros:** Az utolsó $m = \frac{n}{2}$ tényező az $m + 1, m + 2, \dots, 2m$ (sőt már az $m$-től is mind $\ge m = \frac{n}{2}$). A felső $m$ tényező mindegyike $> \frac{n}{2}$:
  $$n! = (1 \cdots m) \cdot \underbrace{(m+1)(m+2)\cdots(2m)}_{m \text{ db tényező, mind } > \frac{n}{2}} \ge 1 \cdot \left(\frac{n}{2}\right)^m = \left(\frac{n}{2}\right)^{n/2}.$$
- **Ha $n = 2m + 1$ páratlan ($n \ge 3$):** Az utolsó $m + 1$ tényező az $m + 1, m + 2, \dots, 2m + 1$. Mindegyikük $\ge m + 1 > m + \frac{1}{2} = \frac{n}{2}$, számuk pedig $m + 1 > \frac{n}{2} > 1$ (így a kitevő $m + 1$-ről $\frac{n}{2}$-re csökkentése valóban csökkenti az $1$-nél nagyobb alapú hatványt):
  $$n! \ge (m + 1)^{m+1} > \left(\frac{n}{2}\right)^{m+1} \ge \left(\frac{n}{2}\right)^{n/2} \qquad (n \ge 2).$$

Tehát **minden $n \ge 2$** esetén fennáll az alapvető alsó becslés:
$$n! \ge \left(\frac{n}{2}\right)^{n/2}.$$

### 2. A küszöb megtalálása

Azt szeretnénk, hogy $\left(\frac{n}{2}\right)^{n/2} > 100^n = \left(100^2\right)^{n/2} = 10\,000^{n/2}$ teljesüljön.
Mivel mindkét oldal pozitív és a hatványkitevő $\frac{n}{2} > 0$, ehhez pontosan az kell, hogy az alapok között álljon fenn az egyenlőtlenség:
$$\frac{n}{2} > 10\,000 \iff n > 20\,000.$$

Így minden $n > 20\,000$ természetes számra:
$$n! \ge \left(\frac{n}{2}\right)^{n/2} > \left(10\,000\right)^{n/2} = \left(100^2\right)^{n/2} = 100^n. \quad \blacksquare$$

*(Alternatív módszer a hányadossal: legyen $c_n = \frac{100^n}{n!}$. Ekkor $\frac{c_{n+1}}{c_n} = \frac{100}{n+1}$. Ha $n \ge 199$, akkor $\frac{c_{n+1}}{c_n} \le \frac{1}{2}$, tehát $n = 199 + k$ esetén $c_{199+k} \le \frac{c_{199}}{2^k} \to 0$, így elegendően nagy $n$-re $c_n < 1 \iff 100^n < n!$. A tényleges legkisebb küszöb egyébként sokkal kisebb $20\,000$-nél: a Stirling-formula szerint kb. $n/e \approx 100 \implies n \approx 270$ körül fordul át; pontosan $n = 269$-től $n! > 100^n$.)*

::: elmelet
**Elméleti háttér — az analízis növekedési hierarchiája.**

**1. Tétel ($a^n \ll n! \ll n^n$):**
*Bármely rögzített $a > 0$ esetén:*
$$\lim_{n \to \infty} \frac{a^n}{n!} = 0 \qquad \text{és} \qquad \lim_{n \to \infty} \frac{n!}{n^n} = 0.$$
*Bizonyítás:* A fenti trükköt általánosítva: bármely $n \ge 2$ esetén $n! \ge \left(\frac{n}{2}\right)^{n/2}$, így ha $\frac{n}{2} \ge 4a^2$ (vagyis $n \ge 8a^2$), akkor
$$0 < \frac{a^n}{n!} \le \left(\frac{a^2}{n/2}\right)^{n/2} \le \left(\frac{1}{4}\right)^{n/2} = \frac{1}{2^n} \to 0.$$
A második határértékhez: $0 < \frac{n!}{n^n} = \frac{1}{n} \cdot \frac{2}{n} \cdots \frac{n}{n} \le \frac{1}{n} \cdot 1^{n-1} = \frac{1}{n} \to 0$. $\blacksquare$

**2. A teljes növekedési skála:**
$$\log n \ll n^\varepsilon \ll n^k \ll a^n \ll n! \ll n^n \qquad (\varepsilon > 0,\ k \in \mathbb{N},\ a > 1),$$
ahol $f(n) \ll g(n)$ azt jelenti, hogy $\lim_{n \to \infty} \frac{f(n)}{g(n)} = 0$. Ezt a sorrendet gyakran használjuk majd nevezetes sorozat- és függvényhatárértékek meghatározásakor (pl. a d'Alembert-féle hányadoskritériumnál).
:::

---

## 22. feladat

Keressünk olyan $N_0$ számot, hogy $\forall n > N_0$ esetén teljesüljön, hogy

a) $\left(1 + \frac{1}{n}\right)^n \ge 2$, b) $\sqrt[n]{2} < 1{,}01$.

**Megoldás.**

Mindkét részben a **Bernoulli-egyenlőtlenség** segítségével adunk egyszerű lineáris becslést, amelyből közvetlenül leolvasható egy megfelelő $N_0$ küszöbindex.

### (a) $\left(1 + \frac{1}{n}\right)^n \ge 2$

Alkalmazzuk a Bernoulli-egyenlőtlenséget — $(1 + x)^n \ge 1 + nx$ ($x \ge -1$, $n \in \mathbb{N}$) — az $x = \frac{1}{n} > 0$ választással:
$$\left(1 + \frac{1}{n}\right)^n \ge 1 + n \cdot \frac{1}{n} = 1 + 1 = 2.$$
Ez **minden** $n \in \mathbb{N}$ ($n \ge 1$) esetén teljesül ($n = 1$-re egyenlőség, $n \ge 2$-re szigorú egyenlőtlenség)!
Tehát bármely $N_0 \ge 0$ (például **$N_0 = 0$**, vagy $N_0 = 1$) megfelel a feladat követelményének.

### (b) $\sqrt[n]{2} < 1{,}01$

Mivel mindkét oldal pozitív és a $t \mapsto t^n$ függvény szigorúan monoton növekvő $(0, +\infty)$-en, az egyenlőtlenség ekvivalens az $n$-edik hatványával:
$$\sqrt[n]{2} < 1{,}01 \iff 2 < (1{,}01)^n = \left(1 + \frac{1}{100}\right)^n.$$
Alkalmazzuk a Bernoulli-egyenlőtlenséget az $x = \frac{1}{100} > 0$ választással:
$$\left(1 + \frac{1}{100}\right)^n \ge 1 + n \cdot \frac{1}{100} = 1 + \frac{n}{100}.$$
Ahhoz, hogy $2 < (1{,}01)^n$ biztosan teljesüljön, elegendő, ha az alsó becslés szigorúan nagyobb $2$-nél:
$$1 + \frac{n}{100} > 2 \iff \frac{n}{100} > 1 \iff n > 100.$$
Tehát minden $n > 100$ esetén $(1{,}01)^n \ge 1 + \frac{n}{100} > 2$, vagyis $\sqrt[n]{2} < 1{,}01$. Így **$N_0 = 100$** jó választás.

*(Megjegyzés a legélesebb küszöbértékről: a pontos átbillenési pont $1{,}01^n > 2 \iff n > \frac{\ln 2}{\ln 1{,}01} \approx 69{,}66$, tehát már $n \ge 70$-től teljesül ($N_0 = 69$). A feladat azonban csak egy megfelelő $N_0$-t kért, amelyhez a Bernoulli-egyenlőtlenség elemi, zsebszámológép nélküli utat ad.)* $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az $\sqrt[n]{a} \to 1$ nevezetes határérték bizonyítása.**

**Tétel:** *Bármely $a > 0$ valós számra $\lim_{n \to \infty} \sqrt[n]{a} = 1$.*

**Bizonyítás a Bernoulli-egyenlőtlenséggel (és explicit küszöbbel):**
1. *Ha $a = 1$:* $\sqrt[n]{1} = 1 \to 1$, triviális.
2. *Ha $a > 1$:* Ekkor $\sqrt[n]{a} > 1$, írjuk fel $\sqrt[n]{a} = 1 + h_n$ alakban ($h_n > 0$). Emeljük $n$-edik hatványra és alkalmazzuk a Bernoulli-egyenlőtlenséget:
   $$a = (1 + h_n)^n \ge 1 + n h_n \implies 0 < h_n \le \frac{a - 1}{n}.$$
   Tehát bármely $\varepsilon > 0$-hoz $|\sqrt[n]{a} - 1| = h_n \le \frac{a - 1}{n} < \varepsilon$, ha $n > \frac{a - 1}{\varepsilon}$. (A 22. b) feladatban $a = 2, \varepsilon = 0{,}01$, így $n > \frac{2 - 1}{0{,}01} = 100$ adódik — pontosan ugyanaz a küszöb!)
3. *Ha $0 < a < 1$:* Ekkor $\frac{1}{a} > 1$, így a 2. eset szerint $\sqrt[n]{\frac{1}{a}} \to 1$, és a reciprok határértéktétele miatt $\sqrt[n]{a} = \frac{1}{\sqrt[n]{1/a}} \to \frac{1}{1} = 1$. $\blacksquare$

*Kapcsolat a $31.$ feladattal:* Az $\left(1 + \frac{1}{n}\right)^n$ sorozat alsó korlátja $2$ (a 22. a) feladatból), és mivel monoton növekvő és $< 3$, konvergál az $e$ számhoz.
:::

---

## Röpzhra

Cantor-féle tulajdonság/axióma, számtani/mértani/harmonikus közepek definíciója és a köztük fennálló egyenlőtlenségek, Bernoulli-egyenlőtlenség.
