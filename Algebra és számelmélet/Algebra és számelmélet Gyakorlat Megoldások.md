<!-- Generated file, do not edit! Source: Algebra és számelmélet/Gyakorlat/Megoldások/, regenerate with: make concat -->

# Algebra és számelmélet – 1. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Lineáris egyenletrendszer és elemi sorműveletek:** Egy $m$ ismeretlenes, $n$ egyenletből álló rendszer mátrixalakban $A\mathbf{x} = \mathbf{b}$, ahol $A \in \mathbb{R}^{n \times m}$ az együtthatómátrix, $[A \mid \mathbf{b}]$ pedig a **kibővített mátrix**. Az **elemi sorműveletek** (1. két sor felcserélése, 2. egy sor megszorzása $c \neq 0$ számmal, 3. egy sorhoz egy másik sor skalárszorosának hozzáadása) mind megfordíthatók, így **nem változtatják meg a megoldáshalmazt**.
- **Gauss-elimináció (lépcsős alak) és a megoldások száma:** Sorműveletekkel a kibővített mátrixot lépcsős alakra hozzuk. Ha megjelenik egy $(0, \dots, 0 \mid c)$ ($c \neq 0$) ellentmondó sor, a rendszernek **nincs megoldása**. Különben a vezérelemekhez (főlépcső-elemekhez) tartozó ismeretlenek a **kötött ismeretlenek**, a többi a **szabad paraméter** ($m - r$ darab, ahol $r = \operatorname{rang}(A)$). Ha van szabad paraméter, végtelen sok megoldás van; ha nincs, pontosan egy. **Homogén rendszer** ($A\mathbf{x} = \mathbf{0}$) mindig megoldható, mert $\mathbf{x} = \mathbf{0}$ triviális megoldás.
- **Mátrixműveletek:** Az $A + B$ összeg csak azonos ($n \times m$) méretű mátrixokra értelmezett (elemenként). Az $AB$ szorzat akkor értelmezett, ha $A \in \mathbb{R}^{n \times m}$ és $B \in \mathbb{R}^{m \times k}$ (azaz $A$ oszlopszáma megegyezik $B$ sorszámával); ekkor $AB \in \mathbb{R}^{n \times k}$, és $(AB)_{ij} = \sum_{r=1}^m a_{ir}b_{rj}$. A mátrixszorzás asszociatív és disztributív, de **nem kommutatív**.
- **Transzponálás:** $A^T$ sorai $A$ oszlopai, azaz $(A^T)_{ij} = a_{ji}$. Szorzatra: $(AB)^T = B^T A^T$.
- **Inverz mátrix:** Egy $A \in \mathbb{R}^{n \times n}$ négyzetes mátrix **invertálható**, ha létezik olyan $A^{-1} \in \mathbb{R}^{n \times n}$, amelyre $AA^{-1} = A^{-1}A = I_n$ (ahol $I_n$ az $n \times n$-es egységmátrix). Számítása Gauss–Jordan-eliminációval az $[A \mid I_n] \to [I_n \mid A^{-1}]$ átalakítással, vagy a ferde kifejtési tételből kapott $A^{-1} = \frac{1}{\det A}\operatorname{adj}(A)$ képlettel történik.

---

## 1. feladat

Oldjuk meg az alábbi lineáris egyenletrendszereket.

(1)
$$\begin{aligned} -x + 3y + 3z &= 2 \\ 3x + y + z &= 4 \\ 2x - 2y + 3z &= 10 \end{aligned}$$

(2)
$$\begin{aligned} 2x + 3y + z &= 11 \\ x - y - 2z &= -7 \\ 3x + 2y - z &= 2 \end{aligned}$$

(3)
$$\begin{aligned} x - y + z + t &= 2 \\ -3x + 0y + 0z + 3t &= 0 \\ -2x - y + z + 4t &= 2 \\ 4x - y + z - 2t &= 2 \end{aligned}$$

**Megoldás.**

Mindhárom rendszert szisztematikusan, a kibővített mátrixon végrehajtott Gauss-eliminációval oldjuk meg.

### (1) Első egyenletrendszer

Írjuk fel a kibővített mátrixot:
$$\left(\begin{array}{ccc|c} -1 & 3 & 3 & 2 \\ 3 & 1 & 1 & 4 \\ 2 & -2 & 3 & 10 \end{array}\right).$$

1. **Az első oszlop eliminálása:** Szorozzuk meg az 1. sort $(-1)$-gyel ($S_1 \leftarrow -S_1$), hogy a vezérelem $+1$ legyen, majd nullázzuk ki alatta az elemeket az $S_2 \leftarrow S_2 - 3S_1$ és $S_3 \leftarrow S_3 - 2S_1$ műveletekkel:
   $$\left(\begin{array}{ccc|c} 1 & -3 & -3 & -2 \\ 3 & 1 & 1 & 4 \\ 2 & -2 & 3 & 10 \end{array}\right) \xrightarrow{\substack{S_2 \leftarrow S_2 - 3S_1 \\ S_3 \leftarrow S_3 - 2S_1}} \left(\begin{array}{ccc|c} 1 & -3 & -3 & -2 \\ 0 & 10 & 10 & 10 \\ 0 & 4 & 9 & 14 \end{array}\right).$$
2. **A második oszlop eliminálása:** Osszuk el a 2. sort $10$-zel ($S_2 \leftarrow \frac{1}{10}S_2$), majd vonjuk ki ennek $4$-szeresét a 3. sorból ($S_3 \leftarrow S_3 - 4S_2$):
   $$\xrightarrow{S_2 \leftarrow \frac{1}{10}S_2} \left(\begin{array}{ccc|c} 1 & -3 & -3 & -2 \\ 0 & 1 & 1 & 1 \\ 0 & 4 & 9 & 14 \end{array}\right) \xrightarrow{S_3 \leftarrow S_3 - 4S_2} \left(\begin{array}{ccc|c} 1 & -3 & -3 & -2 \\ 0 & 1 & 1 & 1 \\ 0 & 0 & 5 & 10 \end{array}\right).$$
3. **Visszahelyettesítés:** A lépcsős alakból alulról felfelé olvasva:
   - A 3. sorból: $5z = 10 \implies z = 2$.
   - A 2. sorból: $y + z = 1 \implies y = 1 - 2 = -1$.
   - Az 1. sorból: $x - 3y - 3z = -2 \implies x = -2 + 3(-1) + 3(2) = -2 - 3 + 6 = 1$.

*Ellenőrzés az eredeti egyenletekben:*
$-1 + 3(-1) + 3(2) = 2$, $3(1) + (-1) + 2 = 4$, $2(1) - 2(-1) + 3(2) = 2 + 2 + 6 = 10$. Mindhárom teljesül!

**Egyetlen megoldás:** **$(x, y, z) = (1, -1, 2)$.**

---

### (2) Második egyenletrendszer

Írjuk fel a kibővített mátrixot, és cseréljük fel az 1. és a 2. sort ($S_1 \leftrightarrow S_2$), hogy az $1$-es kerüljön a bal felső sarokba:
$$\left(\begin{array}{ccc|c} 2 & 3 & 1 & 11 \\ 1 & -1 & -2 & -7 \\ 3 & 2 & -1 & 2 \end{array}\right) \xrightarrow{S_1 \leftrightarrow S_2} \left(\begin{array}{ccc|c} 1 & -1 & -2 & -7 \\ 2 & 3 & 1 & 11 \\ 3 & 2 & -1 & 2 \end{array}\right).$$
Nullázzuk ki az első oszlopot az $S_2 \leftarrow S_2 - 2S_1$ és $S_3 \leftarrow S_3 - 3S_1$ műveletekkel:
$$\xrightarrow{\substack{S_2 \leftarrow S_2 - 2S_1 \\ S_3 \leftarrow S_3 - 3S_1}} \left(\begin{array}{ccc|c} 1 & -1 & -2 & -7 \\ 0 & 5 & 5 & 25 \\ 0 & 5 & 5 & 23 \end{array}\right) \xrightarrow{S_3 \leftarrow S_3 - S_2} \left(\begin{array}{ccc|c} 1 & -1 & -2 & -7 \\ 0 & 5 & 5 & 25 \\ 0 & 0 & 0 & -2 \end{array}\right).$$
Az utolsó sor a $0x + 0y + 0z = -2$, vagyis $0 = -2$ egyenletet jelenti, ami lehetetlen (ellentmondás).

**A rendszernek nincs megoldása** (a megoldáshalmaz üres: $\emptyset$).

---

### (3) Harmadik egyenletrendszer

A kibővített mátrix:
$$\left(\begin{array}{cccc|c} 1 & -1 & 1 & 1 & 2 \\ -3 & 0 & 0 & 3 & 0 \\ -2 & -1 & 1 & 4 & 2 \\ 4 & -1 & 1 & -2 & 2 \end{array}\right).$$
1. **Az első oszlop eliminálása:** Alkalmazzuk az $S_2 \leftarrow S_2 + 3S_1$, $S_3 \leftarrow S_3 + 2S_1$ és $S_4 \leftarrow S_4 - 4S_1$ műveleteket:
   $$\longrightarrow \left(\begin{array}{cccc|c} 1 & -1 & 1 & 1 & 2 \\ 0 & -3 & 3 & 6 & 6 \\ 0 & -3 & 3 & 6 & 6 \\ 0 & 3 & -3 & -6 & -6 \end{array}\right).$$
2. **A további sorok eliminálása:** Vegyük észre, hogy a 2., 3. és 4. sor mind a $(0, 1, -1, -2 \mid -2)$ sor többszöröse ($-3$-szorosa, $-3$-szorosa, illetve $+3$-szorosa)!
   Elvégezve az $S_3 \leftarrow S_3 - S_2$, $S_4 \leftarrow S_4 + S_2$, majd az $S_2 \leftarrow -\frac{1}{3}S_2$ műveleteket:
   $$\longrightarrow \left(\begin{array}{cccc|c} 1 & -1 & 1 & 1 & 2 \\ 0 & 1 & -1 & -2 & -2 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right).$$
3. **Redukált lépcsős alak ($S_1 \leftarrow S_1 + S_2$):**
   $$\longrightarrow \left(\begin{array}{cccc|c} 1 & 0 & 0 & -1 & 0 \\ 0 & 1 & -1 & -2 & -2 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right).$$
   A vezérelemek az $x$ (1. oszlop) és $y$ (2. oszlop) helyén állnak, míg $z$ és $t$ oszlopában nincs vezérelem, így $z, t \in \mathbb{R}$ **szabad paraméterek**.
   - Az 1. egyenletből: $x - t = 0 \implies x = t$.
   - A 2. egyenletből: $y - z - 2t = -2 \implies y = z + 2t - 2$.

**Végtelen sok megoldás** (két szabad paraméterrel):
$$(x, y, z, t) = (t,\ z + 2t - 2,\ z,\ t), \qquad z, t \in \mathbb{R}.$$
*(Ezzel teljesen ekvivalens felírás, ha $x$ és $y$ a szabad paraméterek: ekkor $t = x$ és $z = 2 - 2x + y$, azaz $(x, y, 2 - 2x + y, x)$, $x, y \in \mathbb{R}$. Ellenőrzés: $x - y + (2 - 2x + y) + x = 2$, $-3x + 3x = 0$, $-2x - y + (2 - 2x + y) + 4x = 2$, $4x - y + (2 - 2x + y) - 2x = 2$.)*

::: elmelet
**Elméleti háttér és bizonyítás — miért őrzik meg az elemi sorműveletek a megoldáshalmazt?**

**Tétel:** *Ha az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszer kibővített mátrixán véges sok elemi sorműveletet hajtunk végre, az így kapott $A'\mathbf{x} = \mathbf{b}'$ rendszer megoldáshalmaza pontosan megegyezik az eredeti rendszer megoldáshalmazával.*

**Bizonyítás:**
1. *Az egyetlen lépés iránya:* Bármely elemi sorművelet esetén ha egy $\mathbf{x}_0$ vektor kielégíti az eredeti egyenleteket ($S_1, \dots, S_n$), akkor kielégíti az átalakított egyenleteket is:
   - sorcserénél az egyenletek csak más sorrendben szerepelnek;
   - az $S_i \leftarrow c S_i$ ($c \neq 0$) műveletnél ha $S_i(\mathbf{x}_0) = b_i$, akkor $c S_i(\mathbf{x}_0) = c b_i$;
   - az $S_i \leftarrow S_i + \lambda S_j$ ($i \neq j$) műveletnél ha $S_i(\mathbf{x}_0) = b_i$ és $S_j(\mathbf{x}_0) = b_j$, akkor $(S_i + \lambda S_j)(\mathbf{x}_0) = b_i + \lambda b_j$.
   Tehát az eredeti megoldáshalmaz részhalmaza az új megoldáshalmaznak ($\mathcal{M} \subseteq \mathcal{M}'$).
2. *A megfordíthatóság:* Minden elemi sorművelet megfordítható egy másik elemi sorművelettel:
   - $S_i \leftrightarrow S_j$ inverze önmaga ($S_i \leftrightarrow S_j$);
   - $S_i \leftarrow c S_i$ ($c \neq 0$) inverze $S_i \leftarrow \frac{1}{c} S_i$;
   - $S_i \leftarrow S_i + \lambda S_j$ inverze $S_i \leftarrow S_i - \lambda S_j$.
   Ezért az új egyenletekből visszafelé ugyanilyen indoklással $\mathcal{M}' \subseteq \mathcal{M}$, tehát $\mathcal{M} = \mathcal{M}'$. $\blacksquare$
:::

---

## 2. feladat

Az alábbi táblázat celláiba írjunk be egy-egy megfelelő $m$ ismeretlenes, $n$ egyenletből álló (minél egyszerűbb) $\mathbb{R}$ feletti lineáris egyenletrendszert, melynek $t$ (valós) megoldása van ($t = \infty$ is lehetséges), illetve N betűt, ha a megfelelő eset nem fordulhat elő.

| Általános | $t = 0$ | $t = 1$ | $t = \infty$ |
|:---------:|:-------:|:-------:|:------------:|
| $m < n$   |         |         |              |
| $m = n$   |         |         |              |
| $m > n$   |         |         |              |

| Homogén | $t = 0$ | $t = 1$ | $t = \infty$ |
|:-------:|:-------:|:-------:|:------------:|
| $m < n$ |         |         |              |
| $m = n$ |         |         |              |
| $m > n$ |         |         |              |

**Megoldás.**

Valós együtthatós lineáris egyenletrendszer megoldásainak száma ($t$) mindig $0$, $1$ vagy $\infty$. A kitöltött táblázatokban minden megvalósítható cellába a lehető legegyszerűbb példát írjuk ($m = 1, n = 2$ az $m < n$ esetre; $m = n = 1$ az $m = n$ esetre; $m = 2, n = 1$ az $m > n$ esetre):

| Általános | $t = 0$ | $t = 1$ | $t = \infty$ |
|:---:|:---:|:---:|:---:|
| $m < n$ ($m=1, n=2$) | $x = 0,\; x = 1$ | $x = 1,\; 2x = 2$ | $0x = 0,\; 0x = 0$ |
| $m = n$ ($m=1, n=1$) | $0x = 1$ | $x = 1$ | $0x = 0$ |
| $m > n$ ($m=2, n=1$) | $0x + 0y = 1$ | **N** | $x + y = 0$ |

| Homogén | $t = 0$ | $t = 1$ | $t = \infty$ |
|:---:|:---:|:---:|:---:|
| $m < n$ ($m=1, n=2$) | **N** | $x = 0,\; 2x = 0$ | $0x = 0,\; 0x = 0$ |
| $m = n$ ($m=1, n=1$) | **N** | $x = 0$ | $0x = 0$ |
| $m > n$ ($m=2, n=1$) | **N** | **N** | $x + y = 0$ |

**A lehetetlen („N”) esetek pontos indoklása:**

1. **Homogén rendszerek esetén $t = 0$ soha nem fordulhat elő** (mindhárom $m < n$, $m = n$, $m > n$ sorban **N**):
   Egy homogén lineáris egyenletrendszer minden egyenletének jobb oldala $0$ ($A\mathbf{x} = \mathbf{0}$). Ha minden ismeretlen helyére $0$-t helyettesítünk ($\mathbf{x} = \mathbf{0}$), minden egyenlet $0 = 0$ azonossággá válik. Tehát a triviális $\mathbf{0}$ vektor **mindig megoldás**, vagyis $t \ge 1$.
2. **Kevesebb egyenlet, mint ismeretlen ($m > n$) esetén $t = 1$ soha nem fordulhat elő** (sem az általános, sem a homogén táblázatban):
   Az $A \in \mathbb{R}^{n \times m}$ együtthatómátrixnak $n$ sora van. Gauss-elimináció után a lépcsős alakban minden sorban legfeljebb egy vezérelem lehet, tehát a vezérelemek száma $r \le n$. Mivel $n < m$, az ismeretlenek száma szigorúan nagyobb a vezérelemek számánál ($r \le n < m$), ezért **legalább $m - r \ge m - n \ge 1$ darab szabad paraméter** létezik!
   - Ha a rendszer ellentmondásos (van $0 = c$, $c \neq 0$ sor), akkor $t = 0$.
   - Ha a rendszer megoldható, akkor a szabad paraméter tetszőleges valós értéket felvehet, így **végtelen sok megoldás** keletkezik ($t = \infty$). Egyetlen megoldás ($t = 1$) tehát lehetetlen!

*(Megjegyzés: ha ragaszkodunk ahhoz, hogy az $m = 2, n = 1$-es példában ténylegesen szerepeljen $x$ és $y$ is nemnulla együtthatóval, az $m > n, t = \infty$ cellába az $x + y = 0$ jó; $m < n, t = \infty$-be például $x - x = 0,\; 2x - 2x = 0$ vagy ha csak két ismeretlennel és három egyenlettel akarunk nemnulla együtthatókat: $x + y = 0,\; 2x + 2y = 0,\; 3x + 3y = 0$.)*

::: elmelet
**Elméleti háttér és bizonyítás — miért csak $0$, $1$ vagy $\infty$ lehet a valós megoldások száma?**

**Tétel:** *Bármely $\mathbb{R}$ feletti $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszernek vagy $0$, vagy $1$, vagy végtelen sok megoldása van.*

**Bizonyítás:**
Tegyük fel, hogy a rendszernek legalább két különböző megoldása van: $\mathbf{x}_1 \neq \mathbf{x}_2$, azaz $A\mathbf{x}_1 = \mathbf{b}$ és $A\mathbf{x}_2 = \mathbf{b}$.
Tekintsük a különbségvektort: $\mathbf{v} = \mathbf{x}_1 - \mathbf{x}_2 \neq \mathbf{0}$. A mátrixszorzás linearitása miatt:
$$A\mathbf{v} = A(\mathbf{x}_1 - \mathbf{x}_2) = A\mathbf{x}_1 - A\mathbf{x}_2 = \mathbf{b} - \mathbf{b} = \mathbf{0}.$$
Most képezzük bármely $t \in \mathbb{R}$ valós számra az $\mathbf{x}(t) = \mathbf{x}_1 + t\mathbf{v}$ vektort! Behelyettesítve:
$$A\mathbf{x}(t) = A(\mathbf{x}_1 + t\mathbf{v}) = A\mathbf{x}_1 + t(A\mathbf{v}) = \mathbf{b} + t\cdot \mathbf{0} = \mathbf{b}.$$
Tehát minden $t \in \mathbb{R}$-re az $\mathbf{x}_1 + t(\mathbf{x}_1 - \mathbf{x}_2)$ vektor is megoldás! Mivel $\mathbf{v} \neq \mathbf{0}$, különböző $t_1 \neq t_2$ értékekhez különböző vektorok tartoznak ($\mathbf{x}_1 + t_1\mathbf{v} = \mathbf{x}_1 + t_2\mathbf{v} \implies (t_1 - t_2)\mathbf{v} = \mathbf{0} \implies t_1 = t_2$), így valóban **végtelen sok** (számosságra $|\mathbb{R}|$) különböző megoldást kaptunk. $\blacksquare$
*(Geometriai jelentése: a megoldáshalmaz egy affin altér — ha nem üres és nem egyetlen pont, akkor tartalmaz egy teljes egyenest.)*
:::

---

## 3. feladat

Adott 1849 szám úgy, hogy közülük bármelyik 1848 összege 1849. Melyek ezek a számok?

**Megoldás.**

Jelölje a keresett $1849$ darab számot $a_1, a_2, \dots, a_{1849}$, és vezessük be az **összes** szám összegét:
$$S = a_1 + a_2 + \dots + a_{1849} = \sum_{j=1}^{1849} a_j.$$

1. **A szimmetria kihasználása:**
   A feladat feltétele szerint bármely $i \in \{1, 2, \dots, 1849\}$ indexre az $a_i$-n kívüli többi $1848$ szám összege $1849$. Ez az $S$ teljes összeg segítségével így írható fel:
   $$S - a_i = 1849 \qquad (\text{minden } i = 1, 2, \dots, 1849\text{-re}).$$
   Ebből kifejezve $a_i$-t:
   $$a_i = S - 1849.$$
   Mivel a jobb oldalon álló $S - 1849$ érték **független az $i$ indextől**, a megadott számok **mind egyenlők** egymással!

2. **A közös érték kiszámítása:**
   Legyen ez a közös érték $a = a_1 = a_2 = \dots = a_{1849}$. Ekkor bármelyik $1848$ darab szám összege $1848 \cdot a$, amely a feltétel szerint $1849$:
   $$1848 \cdot a = 1849 \implies a = \frac{1849}{1848}.$$
   *(Ugyanerre jutunk az $S = 1849 a$ egyenletből is: $a = 1849a - 1849 \implies 1848a = 1849 \implies a = \frac{1849}{1848}$.)*

*Ellenőrzés:* Ha mind az $1849$ szám $\frac{1849}{1848}$, akkor közülük bármelyik $1848$ összege $1848 \cdot \frac{1849}{1848} = 1849$.

**A számok mind egyenlők: $a_1 = a_2 = \dots = a_{1849} = \dfrac{1849}{1848}$.**

::: elmelet
**Elméleti háttér és bizonyítás — szimmetrikus egyenletrendszerek és a $J - I$ mátrix.**

Tekintsük az általános $n$-változós feladatot ($n \ge 2$): minden $i$-re $\sum_{j \neq i} a_j = C$.
1. *Összeadásos megoldás:* Ha összeadjuk mind az $n$ egyenletet, a bal oldalon minden $a_j$ pontosan $(n - 1)$-szer szerepel (egyszer marad ki), így $(n - 1)\sum_{j=1}^n a_j = nC \implies S = \frac{nC}{n-1}$, majd $a_i = S - C = \frac{nC}{n-1} - C = \frac{C}{n-1}$.
2. *Lineáris algebrai nézőpont:* A rendszer mátrixa $A = J_n - I_n$, ahol $J_n$ az $n \times n$-es csupa $1$-es mátrix. (Ez a 7. feladatsor 2. (c) részében szereplő $a = 0, b = 1$ típusú szimmetrikus mátrix!) Ennek determinánsa:
   $$\det(J_n - I_n) = \big(0 + (n - 1)\cdot 1\big)(0 - 1)^{n-1} = (-1)^{n-1}(n - 1) \neq 0 \qquad (n \ge 2).$$
   Mivel a determináns nem nulla, a rendszer invertálható, és valóban egyértelmű megoldása van: $(J_n - I_n)^{-1} = \frac{1}{n-1}J_n - I_n$.
:::

---

## 4. feladat

Mely valós $c$-re hány valós megoldása van az alábbi egyenletrendszernek? A $c = 2$ esetben adjuk meg $z$ értékét annál a megoldásnál, melynél az $xy$ szorzat maximális.
$$\begin{aligned} x + 2z &= 1 \\ y - cz &= 1 \\ x + cy - 2z &= 3 \end{aligned}$$

**Megoldás.**

### 1. A megoldások számának meghatározása $c \in \mathbb{R}$ függvényében

**1. út (behelyettesítéses kiküszöbölés):**
Az első egyenletből $x = 1 - 2z$, a másodikból pedig $y = 1 + cz$ fejezhető ki. Helyettesítsük be mindkettőt a harmadik egyenletbe:
$$(1 - 2z) + c(1 + cz) - 2z = 3.$$
Bontsuk fel a zárójeleket és rendezzük $z$-re:
$$1 - 2z + c + c^2 z - 2z = 3 \iff (c^2 - 4)z = 2 - c \iff (c - 2)(c + 2)z = -(c - 2).$$

*(Ugyanezt adja a kibővített mátrixon végzett Gauss-elimináció is:*
$$\left(\begin{array}{ccc|c} 1 & 0 & 2 & 1 \\ 0 & 1 & -c & 1 \\ 1 & c & -2 & 3 \end{array}\right) \xrightarrow{S_3 \leftarrow S_3 - S_1} \left(\begin{array}{ccc|c} 1 & 0 & 2 & 1 \\ 0 & 1 & -c & 1 \\ 0 & c & -4 & 2 \end{array}\right) \xrightarrow{S_3 \leftarrow S_3 - c S_2} \left(\begin{array}{ccc|c} 1 & 0 & 2 & 1 \\ 0 & 1 & -c & 1 \\ 0 & 0 & c^2 - 4 & 2 - c \end{array}\right).*)$$

Vizsgáljuk meg a $(c^2 - 4)z = 2 - c$ egyenletet a $c^2 - 4 = (c - 2)(c + 2)$ főegyüttható zérushelyei szerint:

- **1. eset: $c \neq 2$ és $c \neq -2$ ($c \in \mathbb{R} \setminus \{-2, 2\}$).**
  Ekkor $c^2 - 4 \neq 0$, így leoszthatunk vele (és egyszerűsíthetünk $c - 2$-vel):
  $$z = \frac{2 - c}{c^2 - 4} = \frac{-(c - 2)}{(c - 2)(c + 2)} = -\frac{1}{c + 2}.$$
  Ebből $x = 1 - 2z = 1 + \frac{2}{c+2} = \frac{c+4}{c+2}$ és $y = 1 + cz = 1 - \frac{c}{c+2} = \frac{2}{c+2}$ egyértelműen adódik.
  Tehát $c \neq \pm 2$ esetén **pontosan egy valós megoldás** van.

- **2. eset: $c = 2$.**
  A harmadik egyenlet $0 \cdot z = 0$ alakra jut, ami minden $z \in \mathbb{R}$ értékre teljesül, így $z$ szabad paraméter! A megoldások:
  $$(x, y, z) = (1 - 2z,\ 1 + 2z,\ z), \qquad z \in \mathbb{R}.$$
  Tehát $c = 2$ esetén **végtelen sok valós megoldás** van.

- **3. eset: $c = -2$.**
  A harmadik egyenlet $0 \cdot z = 2 - (-2) = 4$, azaz $0 = 4$ ellentmondás!
  Tehát $c = -2$ esetén **nincs valós megoldás** ($0$ megoldás).

---

### 2. Az $xy$ szorzat maximalizálása a $c = 2$ esetben

A $c = 2$ esetben minden megoldásra $x = 1 - 2z$ és $y = 1 + 2z$ ($z \in \mathbb{R}$). Írjuk fel az $xy$ szorzatot $z$ függvényeként:
$$f(z) = xy = (1 - 2z)(1 + 2z) = 1 - 4z^2.$$
Mivel minden valós $z$-re $4z^2 \ge 0$, ezért $1 - 4z^2 \le 1$, és az egyenlőség pontosan akkor áll fenn, ha $4z^2 = 0$, vagyis **$z = 0$**.
Ekkor a maximális szorzat $xy = 1$ (a megoldás pedig $(x, y, z) = (1, 1, 0)$).

**A keresett érték: $z = 0$.**

::: elmelet
**Elméleti háttér és bizonyítás — paraméteres lineáris egyenletrendszerek diszkussziója.**

Egy $n \times n$-es paraméteres $A(c)\mathbf{x} = \mathbf{b}(c)$ egyenletrendszer elemzésekor először a „kritikus” paraméterértékeket keressük meg, ahol az együtthatómátrix determinánsa eltűnik ($\det A(c) = 0$):
- Itt $\det A(c) = \begin{vmatrix} 1 & 0 & 2 \\ 0 & 1 & -c \\ 1 & c & -2 \end{vmatrix} = c^2 - 4$.
- Ha $\det A(c) \neq 0$ ($c \neq \pm 2$), a Cramer-szabály garantálja, hogy **pontosan egy** megoldás van.
- A $\det A(c) = 0$ értékeket ($c = 2$ és $c = -2$) **külön-külön behelyettesítve** kell megvizsgálni: az egyiknél a jobb oldal is összeegyeztethető a lineáris összefüggéssel (rang $= 2 = \operatorname{rang}[A\mid\mathbf{b}] \implies$ végtelen sok megoldás), a másiknál nem ($\operatorname{rang}(A) = 2 < 3 = \operatorname{rang}[A\mid\mathbf{b}] \implies$ nincs megoldás, Rouché–Capelli-tétel).
:::

---

## 5. feladat

Ha egy $\mathbb{Q}$ feletti homogén lineáris egyenletrendszernek van nemtriviális komplex megoldása, akkor hány racionális megoldása van? Ha egy $\mathbb{R}$ feletti lineáris egyenletrendszernek van komplex nem valós megoldása, akkor hány valós megoldása van?

**Megoldás.**

### 1. Racionális ($\mathbb{Q}$ feletti) homogén rendszer, nemtriviális komplex megoldással

**Válasz: végtelen sok (megszámlálhatóan végtelen) racionális megoldása van.**

*Részletes indoklás:*
1. Legyen $A \in \mathbb{Q}^{n \times m}$ a racionális együtthatómátrix. A Gauss-elimináció kizárólag a **négy alapműveletet** (összeadás, kivonás, szorzás, nemnullával osztás) alkalmazza. Mivel a racionális számok $\mathbb{Q}$ halmaza test (zárt mind a négy alapműveletre), a $\mathbb{Q}$ elemekből álló $A$ mátrixon végzett Gauss-elimináció során keletkező minden köztes együttható és a kapott redukált lépcsős alak ($R$) összes eleme is **racionális szám** marad!
2. Következésképpen a $R$ lépcsős alak (és így a vezérelemek száma, azaz $r = \operatorname{rang}(A)$) **pontosan ugyanaz**, akár $\mathbb{Q}$ felett, akár a bővebb $\mathbb{C}$ test felett tekintjük a rendszert.
3. Mivel az $A\mathbf{z} = \mathbf{0}$ rendszernek van $\mathbf{z} \neq \mathbf{0}$ komplex megoldása, a komplex test felett a lépcsős alakban nem lehet minden ismeretlen kötött (különben csak a $\mathbf{z} = \mathbf{0}$ triviális megoldás létezne), tehát $r < m$, azaz létezik legalább egy szabad paraméter.
4. Ha a szabad paramétereknek bármilyen racionális értéket adunk (például az egyik szabad paramétert $t \in \mathbb{Q}$-nak, a többit $0$-nak választjuk), a visszahelyettesítés is csak racionális műveleteket használ, így egy nemtriviális $\mathbf{v} \in \mathbb{Q}^m \setminus \{\mathbf{0}\}$ racionális megoldást kapunk. Ekkor a $\lambda \mathbf{v}$ vektor minden $\lambda \in \mathbb{Q}$ számra különböző racionális megoldás — tehát **végtelen sok** racionális megoldás létezik.

---

### 2. Valós ($\mathbb{R}$ feletti) rendszer, komplex nem valós megoldással

**Válasz: végtelen sok (kontinuumnyi) valós megoldása van.**

*Részletes indoklás:*
Legyen $A \in \mathbb{R}^{n \times m}$ valós együtthatómátrix, $\mathbf{b} \in \mathbb{R}^n$ valós jobb oldal, és tegyük fel, hogy az $A\mathbf{z} = \mathbf{b}$ egyenletnek létezik egy $\mathbf{z} \in \mathbb{C}^m \setminus \mathbb{R}^m$ nem valós komplex megoldása.
1. Bontsuk fel a $\mathbf{z}$ vektort koordinátánként valós és képzetes részre:
   $$\mathbf{z} = \mathbf{u} + i\mathbf{v}, \qquad \text{ahol } \mathbf{u}, \mathbf{v} \in \mathbb{R}^m.$$
   Mivel $\mathbf{z}$ nem valós vektor (van legalább egy nem nulla képzetes részű koordinátája), biztosan **$\mathbf{v} \neq \mathbf{0}$**.
2. Helyettesítsük be $\mathbf{z} = \mathbf{u} + i\mathbf{v}$-t az egyenletbe! Mivel $A$ elemei valósak:
   $$A(\mathbf{u} + i\mathbf{v}) = A\mathbf{u} + i(A\mathbf{v}) = \mathbf{b} + i\mathbf{0}.$$
   Mivel $A\mathbf{u}, A\mathbf{v} \in \mathbb{R}^n$ és $\mathbf{b} \in \mathbb{R}^n$ valós vektorok, két komplex vektor pontosan akkor egyenlő, ha valós és képzetes részeik külön-külön megegyeznek:
   $$A\mathbf{u} = \mathbf{b} \qquad \text{és} \qquad A\mathbf{v} = \mathbf{0}.$$
3. Tehát $\mathbf{u}$ egy valós megoldása az eredeti rendszernek (ami már önmagában mutatja, hogy a rendszer megoldható!), $\mathbf{v} \neq \mathbf{0}$ pedig egy nemtriviális valós megoldása a hozzá tartozó homogén rendszernek!
4. Így bármely $t \in \mathbb{R}$ valós számra az $\mathbf{x}(t) = \mathbf{u} + t\mathbf{v} \in \mathbb{R}^m$ vektor kielégíti az egyenletet:
   $$A(\mathbf{u} + t\mathbf{v}) = A\mathbf{u} + t(A\mathbf{v}) = \mathbf{b} + t\cdot\mathbf{0} = \mathbf{b}.$$
   Mivel $\mathbf{v} \neq \mathbf{0}$, a különböző $t$ értékekhez különböző valós megoldások tartoznak, így **végtelen sok** valós megoldás van.

::: elmelet
**Elméleti háttér és bizonyítás — résztest feletti lineáris rendszerek és komplex konjugálás.**

**1. Tétel (A rang és a megoldhatóság test-invarianciája):** *Legyen $K \subseteq L$ két test (pl. $\mathbb{Q} \subseteq \mathbb{R} \subseteq \mathbb{C}$), $A \in K^{n \times m}$ és $\mathbf{b} \in K^n$. Ekkor:*
1. *Az $A$ mátrix rangja ugyanaz $K$ felett, mint $L$ felett.*
2. *Az $A\mathbf{x} = \mathbf{b}$ rendszernek pontosan akkor van $K$-beli megoldása, ha van $L$-beli megoldása.*
3. *Ha $L$-ben egynél több megoldás van, akkor már $K$-ban is van szabad paraméter (így végtelen sok $K$-beli megoldás létezik, ha $K$ végtelen).*
*Bizonyítás:* A Gauss-elimináció csak a $K$ test négy műveletét használja, így a lépcsős alak elemei végig $K$-ban maradnak; az ellentmondó sorok létezése és a szabad paraméterek száma ($m - \operatorname{rang}(A)$) tehát független attól, hogy $K$ vagy $L$ felett dolgozunk. $\blacksquare$

**2. Alternatív indoklás a 2. kérdésre komplex konjugálással:**
Ha $A\mathbf{z} = \mathbf{b}$ ($A, \mathbf{b}$ valós), akkor az egyenlet komplex konjugáltját véve $\overline{A\mathbf{z}} = \overline{\mathbf{b}} \implies A\overline{\mathbf{z}} = \mathbf{b}$. Mivel $\mathbf{z} \notin \mathbb{R}^m$, azért $\overline{\mathbf{z}} \neq \mathbf{z}$. Így a rendszernek legalább két különböző megoldása ($\mathbf{z}$ és $\overline{\mathbf{z}}$) van $\mathbb{C}$-ben, tehát a lépcsős alakban van szabad paraméter, így $\mathbb{R}$-ben is végtelen sok megoldása létezik!
:::

---

## 6. feladat

Az $AB$, $BA$, $BC$, $CB - C$ műveletek közül végezzük el az elvégezhetőket, ha
$$A = \begin{pmatrix} 2 & -1 & 1 \\ 0 & 2 & -2 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & 3 \\ 2 & 1 \end{pmatrix}, \quad C^T = \begin{pmatrix} 1 & 2 & -1 \\ 3 & 0 & 1 \end{pmatrix}.$$

**Megoldás.**

Először állapítsuk meg a mátrixok méretét (sorszám $\times$ oszlopszám), és írjuk fel a $C$ mátrixot a $C^T$ transzponálásával:
- $A$ mérete: **$2 \times 3$** ($2$ sor, $3$ oszlop).
- $B$ mérete: **$2 \times 2$** ($2$ sor, $2$ oszlop).
- $C^T$ mérete $2 \times 3$, így $C = (C^T)^T$ sorai a $C^T$ oszlopai, mérete **$3 \times 2$**:
  $$C = \begin{pmatrix} 1 & 3 \\ 2 & 0 \\ -1 & 1 \end{pmatrix}.$$

Emlékeztető: az $XY$ mátrixszorzat pontosan akkor végezhető el, ha $X$ oszlopszáma megegyezik $Y$ sorszámával; két mátrix összeadása/kivonása pedig csak pontosan azonos méret esetén lehetséges.

1. **$AB$:** $(2 \times \mathbf{3}) \cdot (\mathbf{2} \times 2)$ — mivel $3 \neq 2$, **nem végezhető el**.

2. **$BA$:** $(2 \times \mathbf{2}) \cdot (\mathbf{2} \times 3)$ — a belső méretek megegyeznek ($2 = 2$), az eredmény $2 \times 3$-as:
   $$BA = \begin{pmatrix} 1 & 3 \\ 2 & 1 \end{pmatrix}\begin{pmatrix} 2 & -1 & 1 \\ 0 & 2 & -2 \end{pmatrix} = \begin{pmatrix} 1\cdot 2 + 3\cdot 0 & 1\cdot(-1) + 3\cdot 2 & 1\cdot 1 + 3\cdot(-2) \\ 2\cdot 2 + 1\cdot 0 & 2\cdot(-1) + 1\cdot 2 & 2\cdot 1 + 1\cdot(-2) \end{pmatrix} = \begin{pmatrix} 2 & 5 & -5 \\ 4 & 0 & 0 \end{pmatrix}.$$

3. **$BC$:** $(2 \times \mathbf{2}) \cdot (\mathbf{3} \times 2)$ — mivel $2 \neq 3$, **nem végezhető el**.

4. **$CB - C$:**
   Először a $CB$ szorzat: $(3 \times \mathbf{2}) \cdot (\mathbf{2} \times 2)$ — elvégezhető, eredménye $3 \times 2$-es:
   $$CB = \begin{pmatrix} 1 & 3 \\ 2 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 3 \\ 2 & 1 \end{pmatrix} = \begin{pmatrix} 1\cdot 1 + 3\cdot 2 & 1\cdot 3 + 3\cdot 1 \\ 2\cdot 1 + 0\cdot 2 & 2\cdot 3 + 0\cdot 1 \\ (-1)\cdot 1 + 1\cdot 2 & (-1)\cdot 3 + 1\cdot 1 \end{pmatrix} = \begin{pmatrix} 7 & 6 \\ 2 & 6 \\ 1 & -2 \end{pmatrix}.$$
   Mivel $CB$ és $C$ egyaránt $3 \times 2$-es mátrix, a kivonás elemenként elvégezhető:
   $$CB - C = \begin{pmatrix} 7 & 6 \\ 2 & 6 \\ 1 & -2 \end{pmatrix} - \begin{pmatrix} 1 & 3 \\ 2 & 0 \\ -1 & 1 \end{pmatrix} = \begin{pmatrix} 7 - 1 & 6 - 3 \\ 2 - 2 & 6 - 0 \\ 1 - (-1) & -2 - 1 \end{pmatrix} = \begin{pmatrix} 6 & 3 \\ 0 & 6 \\ 2 & -3 \end{pmatrix}.$$

::: elmelet
**Elméleti háttér — miért éppen így definiáljuk a mátrixszorzást?**

Egy $B \in \mathbb{R}^{m \times k}$ mátrix egy $\mathbb{R}^k \to \mathbb{R}^m$ lineáris leképezést ír le ($\mathbf{x} \mapsto B\mathbf{x}$), egy $A \in \mathbb{R}^{n \times m}$ mátrix pedig egy $\mathbb{R}^m \to \mathbb{R}^n$ lineáris leképezést ($\mathbf{y} \mapsto A\mathbf{y}$).
Ha egymás után alkalmazzuk a kettőt (előbb $B$-t, majd $A$-t, azaz az $A \circ B$ kompozíciót vesszük), akkor:
- A kompozíció pontosan akkor értelmes, ha $B$ értékkészletének dimenziója ($m$ = $B$ sorainak száma) megegyezik $A$ értelmezési tartományának dimenziójával ($m$ = $A$ oszlopainak száma)!
- Az $i$-edik koordinátában: $(A(B\mathbf{x}))_i = \sum_{r=1}^m a_{ir} (B\mathbf{x})_r = \sum_{r=1}^m a_{ir} \left(\sum_{j=1}^k b_{rj} x_j\right) = \sum_{j=1}^k \left(\sum_{r=1}^m a_{ir} b_{rj}\right) x_j$.
Tehát a kompozíció mátrixának $(i, j)$-edik eleme szükségszerűen $(AB)_{ij} = \sum_{r=1}^m a_{ir} b_{rj}$! A mátrixszorzás szabálya tehát a **lineáris leképezések kompozíciójából** származik.
:::

---

## 7. feladat

Végezzük el az alábbi mátrixműveleteket, ha lehetséges: $A + A$, $A + B$, $AB$, $AC$, $AC^T$, $DD^T$, $D^TD$, $AC + 2C$, $AD - 3D$, $D^2$, $BC$, $CB$. Itt
$$A = \begin{pmatrix} 2 & 1 & 0 \\ 1 & 2 & -1 \\ 0 & 1 & 2 \end{pmatrix}, \quad B = \begin{pmatrix} 2 & -1 & 3 \end{pmatrix}, \quad C = \begin{pmatrix} -2 \\ 1 \\ 2 \end{pmatrix}, \quad D = \begin{pmatrix} 1 & -1 \\ 2 & 0 \\ -1 & 2 \end{pmatrix}.$$

**Megoldás.**

Először jegyezzük fel a mátrixok méreteit:
- $A$: $3 \times 3$,
- $B$: $1 \times 3$ (sorvektor),
- $C$: $3 \times 1$ (oszlopvektor), így $C^T$: $1 \times 3$,
- $D$: $3 \times 2$, így $D^T = \begin{pmatrix} 1 & 2 & -1 \\ -1 & 0 & 2 \end{pmatrix}$: $2 \times 3$.

Végezzük el sorban a kért műveleteket:

1. **$A + A = 2A$** ($3 \times 3 + 3 \times 3 = 3 \times 3$):
   $$A + A = \begin{pmatrix} 4 & 2 & 0 \\ 2 & 4 & -2 \\ 0 & 2 & 4 \end{pmatrix}.$$

2. **$A + B$:** $A$ ($3 \times 3$) és $B$ ($1 \times 3$) mérete különbözik $\implies$ **nem végezhető el**.

3. **$AB$:** $(3 \times \mathbf{3}) \cdot (\mathbf{1} \times 3)$, itt $3 \neq 1$ $\implies$ **nem végezhető el**.

4. **$AC$:** $(3 \times 3) \cdot (3 \times 1) = 3 \times 1$:
   $$AC = \begin{pmatrix} 2 & 1 & 0 \\ 1 & 2 & -1 \\ 0 & 1 & 2 \end{pmatrix}\begin{pmatrix} -2 \\ 1 \\ 2 \end{pmatrix} = \begin{pmatrix} 2(-2) + 1\cdot 1 + 0\cdot 2 \\ 1(-2) + 2\cdot 1 + (-1)\cdot 2 \\ 0(-2) + 1\cdot 1 + 2\cdot 2 \end{pmatrix} = \begin{pmatrix} -3 \\ -2 \\ 5 \end{pmatrix}.$$

5. **$AC^T$:** $(3 \times \mathbf{3}) \cdot (\mathbf{1} \times 3)$, itt $3 \neq 1$ $\implies$ **nem végezhető el**.

6. **$DD^T$:** $(3 \times 2) \cdot (2 \times 3) = 3 \times 3$:
   $$DD^T = \begin{pmatrix} 1 & -1 \\ 2 & 0 \\ -1 & 2 \end{pmatrix}\begin{pmatrix} 1 & 2 & -1 \\ -1 & 0 & 2 \end{pmatrix} = \begin{pmatrix} 1+1 & 2+0 & -1-2 \\ 2+0 & 4+0 & -2+0 \\ -1-2 & -2+0 & 1+4 \end{pmatrix} = \begin{pmatrix} 2 & 2 & -3 \\ 2 & 4 & -2 \\ -3 & -2 & 5 \end{pmatrix}.$$

7. **$D^TD$:** $(2 \times 3) \cdot (3 \times 2) = 2 \times 2$:
   $$D^TD = \begin{pmatrix} 1 & 2 & -1 \\ -1 & 0 & 2 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 2 & 0 \\ -1 & 2 \end{pmatrix} = \begin{pmatrix} 1+4+1 & -1+0-2 \\ -1+0-2 & 1+0+4 \end{pmatrix} = \begin{pmatrix} 6 & -3 \\ -3 & 5 \end{pmatrix}.$$

8. **$AC + 2C$:** Mindkét tag $3 \times 1$-es; a fent kiszámított $AC$-t felhasználva:
   $$AC + 2C = \begin{pmatrix} -3 \\ -2 \\ 5 \end{pmatrix} + 2\begin{pmatrix} -2 \\ 1 \\ 2 \end{pmatrix} = \begin{pmatrix} -3 - 4 \\ -2 + 2 \\ 5 + 4 \end{pmatrix} = \begin{pmatrix} -7 \\ 0 \\ 9 \end{pmatrix}.$$

9. **$AD - 3D$:** Először $AD$ ($(3 \times 3)(3 \times 2) = 3 \times 2$):
   $$AD = \begin{pmatrix} 2 & 1 & 0 \\ 1 & 2 & -1 \\ 0 & 1 & 2 \end{pmatrix}\begin{pmatrix} 1 & -1 \\ 2 & 0 \\ -1 & 2 \end{pmatrix} = \begin{pmatrix} 2+2+0 & -2+0+0 \\ 1+4+1 & -1+0-2 \\ 0+2-2 & 0+0+4 \end{pmatrix} = \begin{pmatrix} 4 & -2 \\ 6 & -3 \\ 0 & 4 \end{pmatrix}.$$
   Majd kivonjuk $3D$-t:
   $$AD - 3D = \begin{pmatrix} 4 & -2 \\ 6 & -3 \\ 0 & 4 \end{pmatrix} - \begin{pmatrix} 3 & -3 \\ 6 & 0 \\ -3 & 6 \end{pmatrix} = \begin{pmatrix} 1 & 1 \\ 0 & -3 \\ 3 & -2 \end{pmatrix}.$$

10. **$D^2 = D \cdot D$:** $(3 \times \mathbf{2}) \cdot (\mathbf{3} \times 2)$, itt $2 \neq 3$ (csak négyzetes mátrix emelhető négyzetre!) $\implies$ **nem végezhető el**.

11. **$BC$:** $(1 \times 3) \cdot (3 \times 1) = 1 \times 1$ (belső szorzat):
    $$BC = \begin{pmatrix} 2 & -1 & 3 \end{pmatrix}\begin{pmatrix} -2 \\ 1 \\ 2 \end{pmatrix} = \big(2\cdot(-2) + (-1)\cdot 1 + 3\cdot 2\big) = \big(-4 - 1 + 6\big) = (1).$$

12. **$CB$:** $(3 \times 1) \cdot (1 \times 3) = 3 \times 3$ (külső/diadikus szorzat):
    $$CB = \begin{pmatrix} -2 \\ 1 \\ 2 \end{pmatrix}\begin{pmatrix} 2 & -1 & 3 \end{pmatrix} = \begin{pmatrix} -4 & 2 & -6 \\ 2 & -1 & 3 \\ 4 & -2 & 6 \end{pmatrix}.$$

::: elmelet
**Elméleti háttér és bizonyítás — a $DD^T$, $D^TD$ szimmetriája és a diadikus szorzat.**

1. **Tétel (Gram-mátrixok szimmetriája):** *Tetszőleges $D \in \mathbb{R}^{n \times m}$ mátrixra mind a $DD^T \in \mathbb{R}^{n \times n}$, mind a $D^TD \in \mathbb{R}^{m \times m}$ szorzat értelmezett és **szimmetrikus** (sőt pozitív szemidefinit).*
   *Bizonyítás:* A méretek $(n \times m)(m \times n)$ és $(m \times n)(n \times m)$, így a szorzatok mindig léteznek. Az $(AB)^T = B^T A^T$ és $(D^T)^T = D$ azonosságokból:
   $$(DD^T)^T = (D^T)^T D^T = DD^T, \qquad (D^TD)^T = D^T (D^T)^T = D^TD. \quad \blacksquare$$
   *(Megjegyzés: $(D^TD)_{ij}$ a $D$ mátrix $i$-edik és $j$-edik oszlopának skaláris szorzata, míg $(DD^T)_{ij}$ a sorok skaláris szorzata.)*

2. **Belső vs. külső szorzat:** Ha $\mathbf{u} \in \mathbb{R}^{n \times 1}$ oszlopvektor és $\mathbf{v}^T \in \mathbb{R}^{1 \times n}$ sorvektor, akkor $\mathbf{v}^T\mathbf{u}$ egy $1 \times 1$-es szám (skaláris szorzat), míg az $\mathbf{u}\mathbf{v}^T$ mátrix minden sora $\mathbf{v}^T$ többszöröse (és minden oszlopa $\mathbf{u}$ többszöröse), így ha $\mathbf{u}, \mathbf{v} \neq \mathbf{0}$, akkor $\operatorname{rang}(\mathbf{u}\mathbf{v}^T) = 1$.
:::

---

## 8. feladat

Bizonyítsuk be, hogy két felső háromszögmátrix szorzata is felső háromszögmátrix.

**Megoldás.**

Legyen $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ és $B = (b_{ij}) \in \mathbb{R}^{n \times n}$ két $n \times n$-es felső háromszögmátrix.
Definíció szerint egy mátrix pontosan akkor **felső háromszögmátrix**, ha a főátló alatt minden eleme nulla, vagyis:
$$i > j \implies a_{ij} = 0 \quad \text{és} \quad b_{ij} = 0.$$

Azt kell megmutatnunk, hogy az $AB$ szorzatmátrixban is teljesül: minden $1 \le j < i \le n$ indexpárra $(AB)_{ij} = 0$.

Tekintsük az $(AB)_{ij}$ elemet egy tetszőleges $i > j$ indexpár esetén. A mátrixszorzás definíciója szerint:
$$(AB)_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj}.$$

Bontsuk fel a szummázási indexet, $k \in \{1, 2, \dots, n\}$-t két részre az $i$-hez viszonyítva:
1. **Ha $k < i$** (vagyis $i > k$): mivel $A$ felső háromszögmátrix, $a_{ik} = 0$, így $a_{ik} b_{kj} = 0 \cdot b_{kj} = 0$.
2. **Ha $k \ge i$**: mivel feltevésünk szerint $i > j$, tranzitivitással következik, hogy $k \ge i > j$, vagyis $k > j$! Mivel $B$ is felső háromszögmátrix, ezért $b_{kj} = 0$, így ebben az esetben is $a_{ik} b_{kj} = a_{ik} \cdot 0 = 0$.

Tehát a $\sum_{k=1}^n a_{ik} b_{kj}$ összeg **minden egyes tagja $0$**, amiből azonnal adódik:
$$(AB)_{ij} = \sum_{k=1}^n 0 = 0 \qquad (\text{minden } i > j\text{-re}).$$
Vagyis $AB$ valóban felső háromszögmátrix! $\blacksquare$

*(Kiegészítő megfigyelés a főátlóról: ha $i = j$, akkor $k < i$-re $a_{ik} = 0$, $k > i$-re pedig $b_{ki} = 0$, így az összegben kizárólag a $k = i$ tag marad meg: $(AB)_{ii} = a_{ii} b_{ii}$! Tehát a szorzat főátlójában a főátlóbeli elemek szorzatai állnak.)*

::: elmelet
**Elméleti háttér és bizonyítás — a felső háromszögmátrixok algebrája.**

**Tétel:** *Az $n \times n$-es felső háromszögmátrixok $T_n(\mathbb{R})$ halmaza zárt az összeadásra, skalárral szorzásra, mátrixszorzásra (részgyűrű/részinvertálható algebra), továbbá egy $A \in T_n(\mathbb{R})$ felső háromszögmátrix pontosan akkor invertálható, ha minden főátlóbeli eleme nem nulla ($a_{11}a_{22}\cdots a_{nn} \neq 0$), és ekkor az $A^{-1}$ inverz is felső háromszögmátrix!*

**Bizonyítás vázlata:**
- A determinánsra $\det A = a_{11}a_{22}\cdots a_{nn}$, tehát $A$ pontosan akkor invertálható, ha $\forall i: a_{ii} \neq 0$.
- Ha $A \in T_n(\mathbb{R})$ invertálható, akkor az $[A \mid I_n]$ mátrixon csak alulról felfelé végzett visszahelyettesítő sorműveletekkel ($S_i \leftarrow S_i - \lambda S_k$, ahol $i < k$, és soronkénti osztással $S_i \leftarrow \frac{1}{a_{ii}}S_i$) elérjük az $[I_n \mid A^{-1}]$ alakot. Ezen műveletek során a jobb oldalon csak egy sorba adjuk hozzá egy alatta lévő sor többszörösét, így a főátló alatt végig megmaradnak a nullák — tehát $A^{-1}$ is felső háromszögmátrix, főátlójában az $\frac{1}{a_{ii}}$ elemekkel! $\blacksquare$
:::

---

## 9. feladat

Bizonyítsuk be, hogy a mátrixszorzás asszociatív, azaz ha $A \in \mathbb{R}^{n \times m}$, $B \in \mathbb{R}^{m \times k}$ és $C \in \mathbb{R}^{k \times \ell}$, akkor $(AB)C = A(BC)$.

**Megoldás.**

Két mátrix pontosan akkor egyenlő, ha azonos méretűek, és minden $(i, j)$ pozíción megegyeznek az elemeik.

1. **A méretek ellenőrzése:**
   - Bal oldal: $A$ ($n \times m$) és $B$ ($m \times k$) szorozható, így $AB \in \mathbb{R}^{n \times k}$. Ez tovább szorozható $C$-vel ($k \times \ell$), tehát $(AB)C \in \mathbb{R}^{n \times \ell}$.
   - Jobb oldal: $B$ ($m \times k$) és $C$ ($k \times \ell$) szorozható, így $BC \in \mathbb{R}^{m \times \ell}$. Ezzel $A$ ($n \times m$) balról szorozható, tehát $A(BC) \in \mathbb{R}^{n \times \ell}$.
   Mindkét oldal $n \times \ell$-es mátrix.

2. **Az $(i, j)$-edik elemek összehasonlítása ($1 \le i \le n$, $1 \le j \le \ell$):**
   Számítsuk ki külön-külön a bal és a jobb oldal $(i, j)$-edik elemét a mátrixszorzás definíciója alapján!
   - A bal oldalon:
     $$\big((AB)C\big)_{ij} = \sum_{s=1}^{k} (AB)_{is}\, c_{sj} = \sum_{s=1}^{k} \left( \sum_{r=1}^{m} a_{ir} b_{rs} \right) c_{sj}.$$
     A valós számok szorzásának az összeadásra vonatkozó disztributivitása miatt $c_{sj}$ bevihető a belső összegbe:
     $$\big((AB)C\big)_{ij} = \sum_{s=1}^{k} \sum_{r=1}^{m} (a_{ir} b_{rs}) c_{sj} = \sum_{s=1}^{k} \sum_{r=1}^{m} a_{ir} b_{rs} c_{sj}.$$
   - A jobb oldalon:
     $$\big(A(BC)\big)_{ij} = \sum_{r=1}^{m} a_{ir}\, (BC)_{rj} = \sum_{r=1}^{m} a_{ir} \left( \sum_{s=1}^{k} b_{rs} c_{sj} \right) = \sum_{r=1}^{m} \sum_{s=1}^{k} a_{ir} b_{rs} c_{sj}.$$

3. **A kettős összegek egyenlősége:**
   Mindkét kifejezés pontosan ugyanannak a $m \cdot k$ darab $a_{ir} b_{rs} c_{sj}$ tagnak az összege az összes $(r, s) \in \{1, \dots, m\} \times \{1, \dots, k\}$ párra nézve, csupán az összegzés sorrendje különbözik ($s$ szerint kívül és $r$ szerint belül, illetve fordítva). Mivel a valós számok összeadása kommutatív és asszociatív (és szorzása asszociatív), a két véges összeg értéke megegyezik:
   $$\big((AB)C\big)_{ij} = \big(A(BC)\big)_{ij} \qquad (\forall\, 1 \le i \le n,\; 1 \le j \le \ell).$$
   Tehát $(AB)C = A(BC)$. $\blacksquare$

::: elmelet
**Elméleti háttér — az asszociativitás két arca (algebrai és leképezés-elméleti).**

1. **Milyen struktúrák felett érvényes ez a bizonyítás?**
   A fenti levezetésben kizárólag a skalárok összeadásának kommutativitását és asszociativitását, valamint a szorzás asszociativitását és kétoldali disztributivitását használtuk fel — tehát a mátrixszorzás **tetszőleges (akár nem kommutatív!) gyűrű** feletti mátrixokra is asszociatív!
2. **Fogalmi magyarázat (miért „nyilvánvaló” asszociatívnak lennie?):**
   Ha a mátrixokat lineáris leképezéseknek tekintjük ($C \colon \mathbb{R}^\ell \to \mathbb{R}^k$, $B \colon \mathbb{R}^k \to \mathbb{R}^m$, $A \colon \mathbb{R}^m \to \mathbb{R}^n$), akkor a mátrixszorzás a leképezések **kompozíciójának** felel meg. Tetszőleges halmazok közötti függvények kompozíciója pedig automatikusan asszociatív:
   $$\big((f \circ g) \circ h\big)(x) = (f \circ g)\big(h(x)\big) = f\big(g(h(x))\big) = f\big((g \circ h)(x)\big) = \big(f \circ (g \circ h)\big)(x).$$
   Mivel a mátrixszorzást pontosan úgy definiáltuk, hogy a szorzatmátrix a kompozíció mátrixa legyen, az asszociativitás ennek közvetlen következménye!
:::

---

## 10. feladat

Ha
$$\begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix} N = \begin{pmatrix} 2 & -3 & 4 \\ 0 & 0 & 0 \end{pmatrix},$$
akkor mi az $N$ mátrix második sorának első eleme?

**Megoldás.**

Először állapítsuk meg $N$ méretét: a bal oldali mátrix $2 \times 2$-es, a szorzat pedig $2 \times 3$-as, ezért $N$ szükségképpen **$2 \times 3$-as** mátrix.

**1. módszer (elemenkénti felírással):**
Legyen $N = \begin{pmatrix} n_{11} & n_{12} & n_{13} \\ n_{21} & n_{22} & n_{23} \end{pmatrix}$. Végezzük el a bal oldali szorzást:
$$\begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} n_{11} & n_{12} & n_{13} \\ n_{21} & n_{22} & n_{23} \end{pmatrix} = \begin{pmatrix} 0\cdot n_{11} + (-1)\cdot n_{21} & 0\cdot n_{12} + (-1)\cdot n_{22} & 0\cdot n_{13} + (-1)\cdot n_{23} \\ 0\cdot n_{11} + 0\cdot n_{21} & 0\cdot n_{12} + 0\cdot n_{22} & 0\cdot n_{13} + 0\cdot n_{23} \end{pmatrix} = \begin{pmatrix} -n_{21} & -n_{22} & -n_{23} \\ 0 & 0 & 0 \end{pmatrix}.$$
Összevetve a jobb oldallal:
$$\begin{pmatrix} -n_{21} & -n_{22} & -n_{23} \\ 0 & 0 & 0 \end{pmatrix} = \begin{pmatrix} 2 & -3 & 4 \\ 0 & 0 & 0 \end{pmatrix}.$$
Az $(1, 1)$ pozícióból $-n_{21} = 2 \implies n_{21} = \mathbf{-2}$. (Sőt, az egész második sor egyértelmű: $(-2, 3, -4)$, míg az első sor tetszőleges.)

**2. módszer (sorvektorokkal):**
Jelölje $\mathbf{n}_1$ és $\mathbf{n}_2$ az $N$ két sorvektorát. A balról szorzó $\begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix}$ mátrix az 1. sorába a 2. sor $(-1)$-szeresét teszi, a 2. sorába pedig $0$-t:
$$\begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix}\begin{pmatrix} \mathbf{n}_1 \\ \mathbf{n}_2 \end{pmatrix} = \begin{pmatrix} -\mathbf{n}_2 \\ \mathbf{0} \end{pmatrix} = \begin{pmatrix} 2 & -3 & 4 \\ 0 & 0 & 0 \end{pmatrix} \implies \mathbf{n}_2 = (-2, 3, -4).$$

**Az $N$ mátrix második sorának első eleme: $-2$.**

::: elmelet
**Elméleti háttér — mátrixszorzás sor- és oszlopnézőpontból.**

Az $AN$ szorzat többféleképpen is értelmezhető:
1. **Sor-nézőpont (balról szorzás):** Az $AN$ szorzat $i$-edik sora az $N$ sorainak olyan lineáris kombinációja, amelyben a súlyok $A$ $i$-edik sorának elemei:
   $$(AN)_{i\cdot} = \sum_{k=1}^m a_{ik}\, N_{k\cdot}.$$
   Ezért a balról szorzás **sorműveleteket** végez $N$-en! (Itt $A$ első sora $(0, -1)$, tehát az eredmény első sora $-\mathbf{n}_2$.)
2. **Oszlop-nézőpont (jobbról szorzás):** Az $AN$ szorzat $j$-edik oszlopa az $A$ oszlopainak lineáris kombinációja, amelyben a súlyok $N$ $j$-edik oszlopának elemei:
   $$(AN)_{\cdot j} = \sum_{k=1}^m n_{kj}\, A_{\cdot k}.$$
   Ezért a jobbról szorzás **oszlopműveleteket** végez $A$-n.
:::

---

## 11. feladat

Adjuk meg azokat az $A \in \mathbb{R}^{2 \times 2}$ mátrixokat, melyekre
$$\begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix} A = A^T \begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix}.$$

**Megoldás.**

Jelölje $M = \begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix}$, az ismeretlen mátrixot pedig írjuk fel általános alakban:
$$A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}, \qquad \text{ahonnan} \qquad A^T = \begin{pmatrix} a & c \\ b & d \end{pmatrix} \qquad (a, b, c, d \in \mathbb{R}).$$

1. **Számítsuk ki az egyenlet mindkét oldalát:**
   - Bal oldal ($MA$):
     $$MA = \begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix}\begin{pmatrix} a & b \\ c & d \end{pmatrix} = \begin{pmatrix} 2a - c & 2b - d \\ -4a + 2c & -4b + 2d \end{pmatrix}.$$
   - Jobb oldal ($A^T M$):
     $$A^T M = \begin{pmatrix} a & c \\ b & d \end{pmatrix}\begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix} = \begin{pmatrix} 2a - 4c & -a + 2c \\ 2b - 4d & -b + 2d \end{pmatrix}.$$

2. **Az elemenkénti egyenlőségből kapott lineáris egyenletrendszer:**
   Vessük össze a négy pozíció elemeit:
   - $(1, 1)$ pozíció: $2a - c = 2a - 4c \implies 3c = 0 \implies \mathbf{c = 0}$.
   - $(2, 2)$ pozíció: $-4b + 2d = -b + 2d \implies -3b = 0 \implies \mathbf{b = 0}$.
   - $(1, 2)$ pozíció (behelyettesítve $b = 0$ és $c = 0$-t): $0 - d = -a + 0 \implies \mathbf{d = a}$.
   - $(2, 1)$ pozíció (ellenőrzés $b = 0, c = 0, d = a$ esetén): $-4a + 0 = 0 - 4a$, ami azonosság ($-4a = -4a$).

3. **Ellenőrzés:**
   Ha $A = a I_2 = \begin{pmatrix} a & 0 \\ 0 & a \end{pmatrix}$, akkor $A^T = aI_2$, így $M(aI_2) = aM = (aI_2)M$ valóban minden $a \in \mathbb{R}$-re teljesül.

**A megoldás az összes $2 \times 2$-es skalármátrix:**
$$A = \begin{pmatrix} a & 0 \\ 0 & a \end{pmatrix} = a I_2, \qquad a \in \mathbb{R}.$$

::: elmelet
**Elméleti háttér — mátrixegyenletek és a lineáris egyenletrendszerek alterei.**

1. Egy $MA = A^T M$ alakú mátrixegyenlet valójában egy **homogén lineáris egyenletrendszer** az $A$ mátrix $4$ darab $(a, b, c, d)$ elemére nézve: ha $A_1, A_2$ megoldás és $\lambda \in \mathbb{R}$, akkor $\lambda A_1$ és $A_1 + A_2$ is megoldás, így a megoldáshalmaz egy **altér** $\mathbb{R}^{2 \times 2}$-ben (itt $1$-dimenziós altér, az $I_2$ által generált egyenes).
2. Érdekesség: ha az egyenlet $MA = AM$ lett volna (azaz a $M$-mel **kommutáló** mátrixok, a centralizátor), akkor a megoldástér $2$-dimenziós lett volna ($\operatorname{span}\{I_2, M\}$). Itt viszont a jobb oldalon $A^T$ áll! Ennek ellenére a $b = c = 0$, $a = d$ kényszer miatt csak a szimmetrikus skalármátrixok maradnak. *(Vigyázat: ha $M$ egy szimmetrikus mátrix lenne, pl. $M = I$, akkor az $I A = A^T I$ egyenletből $A = A^T$, tehát az összes szimmetrikus mátrix $3$-dimenziós altere adódna!)*
:::

---

## 12. feladat

Számítsuk ki az $5 \times 5$-ös $N = ((n_{ij}))$ mátrix első öt hatványát, ahol $n_{ij} = 1$, ha $j - i = 1$, és $0$ egyébként. Tegyük fel, hogy egy $n \times n$-es $M = ((m_{ij}))$ mátrix főátlójában és ez alatt csupa nulla van (azaz $m_{ij} = 0$, ha $i \ge j$). Bizonyítsuk be, hogy $M^n = 0$.

**Megoldás.**

### 1. Az $5 \times 5$-ös $N$ shift-mátrix első öt hatványa

Az $n_{ij} = 1$ ($j = i + 1$) feltétel azt jelenti, hogy az egyesek pontosan a főátló feletti első mellékátlón állnak:
$$N = \begin{pmatrix} 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 & 0 \end{pmatrix}.$$

Ha $N$ sorait nézzük, az $i$-edik sor az $\mathbf{e}_{i+1}^T$ egységsorvektor ($i=1,2,3,4$), az $5$-ödik sor pedig csupa nulla. Mivel balról szorzáskor az $N A$ mátrix $i$-edik sora $A$ $(i+1)$-edik sora ($i \le 4$), az $5$-ödik sora pedig $0$, ezért minden szorzás $N$-nel **eggyel felfelé tolja a sorokat** (alulról egy csupa nulla sor lép be)! Így:
$$N^2 = \begin{pmatrix} 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{pmatrix}, \qquad N^3 = \begin{pmatrix} 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{pmatrix},$$
$$N^4 = \begin{pmatrix} 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{pmatrix}, \qquad N^5 = \begin{pmatrix} 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 0 \end{pmatrix} = 0.$$
*(Általánosan: $(N^k)_{ij} = 1$, ha $j - i = k$, és $0$ egyébként.)*

---

### 2. Az általános állítás bizonyítása ($M^n = 0$)

Legyen $M = (m_{ij}) \in \mathbb{R}^{n \times n}$ olyan szigorúan felső háromszögmátrix, amelyre $m_{ij} = 0$, ha $i \ge j$ (ekvivalensen: $j - i \le 0 < 1$).

**Állítás:** Minden $k \ge 1$ egész számra az $M^k$ hatvány $(i, j)$-edik eleme nulla, valahányszor $j - i < k$, azaz:
$$j - i < k \implies (M^k)_{ij} = 0.$$

**Bizonyítás ($k$ szerinti teljes indukcióval):**
- **Alapeset ($k = 1$):** $j - i < 1$ egész számokra pontosan azt jelenti, hogy $j - i \le 0 \iff i \ge j$. A feladat feltétele szerint ekkor $(M^1)_{ij} = m_{ij} = 0$, tehát $k = 1$-re igaz.
- **Indukciós lépés ($k \to k + 1$):** Tegyük fel, hogy $M^k$-ra igaz az állítás (azaz $(M^k)_{is} = 0$, ha $s - i < k$). Vizsgáljuk meg $(M^{k+1})_{ij}$-t olyan $(i, j)$ indexpárra, amelyre $j - i < k + 1$:
  $$(M^{k+1})_{ij} = (M^k \cdot M)_{ij} = \sum_{s=1}^n (M^k)_{is}\, m_{sj}.$$
  Mikor lehet nem nulla a szumma egy $s$-edik tagja, $(M^k)_{is} m_{sj}$?
  - Ahhoz, hogy $(M^k)_{is} \neq 0$ legyen, az indukciós feltevés miatt szükséges, hogy $s - i \ge k$.
  - Ahhoz, hogy $m_{sj} \neq 0$ legyen, a kiindulási feltétel miatt szükséges, hogy $j - s \ge 1$.
  Ha mindkét tényező nem nulla lenne, akkor a két egyenlőtlenség összeadásával:
  $$j - i = (j - s) + (s - i) \ge 1 + k = k + 1,$$
  ami **ellentmond** a $j - i < k + 1$ feltevésnek!
  Tehát $j - i < k + 1$ esetén az összeg minden tagjában legalább az egyik tényező $0$, így $(M^{k+1})_{ij} = 0$.

- **Befejezés ($k = n$):** Mivel a mátrix indexei $1 \le i, j \le n$, bármely $(i, j)$ pozícióra a különbség legfeljebb $j - i \le n - 1 < n$. Az indukcióval igazolt állítást $k = n$-re alkalmazva tehát minden $(i, j)$-re $(M^n)_{ij} = 0$, vagyis **$M^n = 0$**. $\blacksquare$

::: elmelet
**Elméleti háttér — nilpotens mátrixok és a $b_1 \to b_2 \to \dots \to b_n$ lineáris leképezés.**

1. **Nilpotencia:** Egy $M$ mátrixot **nilpotensnek** nevezünk, ha létezik olyan $k \ge 1$ pozitív egész, amelyre $M^k = 0$. A feladat pontosan azt bizonyítja, hogy minden **szigorúan felső háromszögmátrix** nilpotens (és ugyanez igaz minden szigorúan alsó háromszögmátrixra is).
2. **Lineáris leképezésként (alternatív, nagyon szemléletes bizonyítás):**
   Jelölje $\mathbf{e}_1, \dots, \mathbf{e}_n$ az $\mathbb{R}^n$ standard bázisát, és tekintsük az $x \mapsto Mx$ leképezést!
   Mivel $M$ $j$-edik oszlopában csak az $1, 2, \dots, j-1$-edik helyeken állhat nem nulla szám:
   - $M\mathbf{e}_1 = \mathbf{0}$,
   - $M\mathbf{e}_2 \in \operatorname{span}(\mathbf{e}_1)$,
   - $M\mathbf{e}_3 \in \operatorname{span}(\mathbf{e}_1, \mathbf{e}_2)$, és általában $M\mathbf{e}_j \in \operatorname{span}(\mathbf{e}_1, \dots, \mathbf{e}_{j-1})$.
   Így $M$ minden altér láncot ($\{\mathbf{0}\} = V_0 \subset V_1 \subset \dots \subset V_n = \mathbb{R}^n$, ahol $V_j = \operatorname{span}(\mathbf{e}_1, \dots, \mathbf{e}_j)$) egy lépéssel lejjebb visz: $M(V_j) \subseteq V_{j-1}$. Ezért $M^n(\mathbb{R}^n) = M^n(V_n) \subseteq V_0 = \{\mathbf{0}\}$, vagyis $M^n = 0$! $\blacksquare$
:::

---

## 13. feladat

Invertáljuk Gauss-elimináció segítségével az alábbi mátrixokat. Ellenőrizzük szorzással a kapott eredményeket. Írjuk fel a harmadik és a negyedik mátrix inverzét a ferde kifejtési tételből kapott képlet segítségével is.
$$\begin{pmatrix} 3 & 5 \\ 1 & 2 \end{pmatrix}, \quad \begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}, \quad \begin{pmatrix} a & b \\ c & d \end{pmatrix}, \quad \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 1 & -1 & 2 \\ 0 & 1 & -3 \\ 0 & 0 & 1 \end{pmatrix}$$

**Megoldás.**

A Gauss–Jordan-elimináció során az $[A \mid I]$ kibővített mátrixot elemi sorműveletekkel $[I \mid A^{-1}]$ alakra hozzuk.

### 1. $A_1 = \begin{pmatrix} 3 & 5 \\ 1 & 2 \end{pmatrix}$

- **Gauss-elimináció:**
  $$\left(\begin{array}{cc|cc} 3 & 5 & 1 & 0 \\ 1 & 2 & 0 & 1 \end{array}\right) \xrightarrow{S_1 \leftrightarrow S_2} \left(\begin{array}{cc|cc} 1 & 2 & 0 & 1 \\ 3 & 5 & 1 & 0 \end{array}\right) \xrightarrow{S_2 \leftarrow S_2 - 3S_1} \left(\begin{array}{cc|cc} 1 & 2 & 0 & 1 \\ 0 & -1 & 1 & -3 \end{array}\right)$$
  $$\xrightarrow{S_2 \leftarrow -S_2} \left(\begin{array}{cc|cc} 1 & 2 & 0 & 1 \\ 0 & 1 & -1 & 3 \end{array}\right) \xrightarrow{S_1 \leftarrow S_1 - 2S_2} \left(\begin{array}{cc|cc} 1 & 0 & 2 & -5 \\ 0 & 1 & -1 & 3 \end{array}\right).$$
  Tehát:
  $$A_1^{-1} = \begin{pmatrix} 2 & -5 \\ -1 & 3 \end{pmatrix}.$$
- **Ellenőrzés:**
  $$\begin{pmatrix} 3 & 5 \\ 1 & 2 \end{pmatrix}\begin{pmatrix} 2 & -5 \\ -1 & 3 \end{pmatrix} = \begin{pmatrix} 6 - 5 & -15 + 15 \\ 2 - 2 & -5 + 6 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}. \quad \checkmark$$

---

### 2. $A_2 = \begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}$

- **Gauss-elimináció:**
  $$\left(\begin{array}{cc|cc} 0 & -1 & 1 & 0 \\ -1 & 0 & 0 & 1 \end{array}\right) \xrightarrow{S_1 \leftrightarrow S_2} \left(\begin{array}{cc|cc} -1 & 0 & 0 & 1 \\ 0 & -1 & 1 & 0 \end{array}\right) \xrightarrow{\substack{S_1 \leftarrow -S_1 \\ S_2 \leftarrow -S_2}} \left(\begin{array}{cc|cc} 1 & 0 & 0 & -1 \\ 0 & 1 & -1 & 0 \end{array}\right).$$
  Az inverz tehát **önmaga** (involutorikus mátrix):
  $$A_2^{-1} = \begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}.$$
- **Ellenőrzés:**
  $$\begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}\begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}. \quad \checkmark$$

---

### 3. $A_3 = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$

- **Gauss-elimináció:**
  Jelölje $\Delta = ad - bc$. A mátrix pontosan akkor invertálható, ha $\Delta \neq 0$.
  - *Ha $a \neq 0$:*
    $$\left(\begin{array}{cc|cc} a & b & 1 & 0 \\ c & d & 0 & 1 \end{array}\right) \xrightarrow{S_2 \leftarrow S_2 - \frac{c}{a}S_1} \left(\begin{array}{cc|cc} a & b & 1 & 0 \\ 0 & \frac{ad - bc}{a} & -\frac{c}{a} & 1 \end{array}\right) \xrightarrow{S_2 \leftarrow \frac{a}{\Delta} S_2} \left(\begin{array}{cc|cc} a & b & 1 & 0 \\ 0 & 1 & -\frac{c}{\Delta} & \frac{a}{\Delta} \end{array}\right)$$
    $$\xrightarrow{S_1 \leftarrow S_1 - b S_2} \left(\begin{array}{cc|cc} a & 0 & 1 + \frac{bc}{\Delta} & -\frac{ab}{\Delta} \\ 0 & 1 & -\frac{c}{\Delta} & \frac{a}{\Delta} \end{array}\right) = \left(\begin{array}{cc|cc} a & 0 & \frac{ad}{\Delta} & -\frac{ab}{\Delta} \\ 0 & 1 & -\frac{c}{\Delta} & \frac{a}{\Delta} \end{array}\right) \xrightarrow{S_1 \leftarrow \frac{1}{a}S_1} \left(\begin{array}{cc|cc} 1 & 0 & \frac{d}{\Delta} & -\frac{b}{\Delta} \\ 0 & 1 & -\frac{c}{\Delta} & \frac{a}{\Delta} \end{array}\right).$$
  - *Ha $a = 0$:* ekkor $\Delta = -bc \neq 0$ miatt $b \neq 0$ és $c \neq 0$. Sorcsere után:
    $$\left(\begin{array}{cc|cc} 0 & b & 1 & 0 \\ c & d & 0 & 1 \end{array}\right) \xrightarrow{S_1 \leftrightarrow S_2} \left(\begin{array}{cc|cc} c & d & 0 & 1 \\ 0 & b & 1 & 0 \end{array}\right) \xrightarrow{\substack{S_2 \leftarrow \frac{1}{b}S_2 \\ S_1 \leftarrow \frac{1}{c}(S_1 - d S_2)}} \left(\begin{array}{cc|cc} 1 & 0 & -\frac{d}{bc} & \frac{1}{c} \\ 0 & 1 & \frac{1}{b} & 0 \end{array}\right) = \left(\begin{array}{cc|cc} 1 & 0 & \frac{d}{\Delta} & -\frac{b}{\Delta} \\ 0 & 1 & -\frac{c}{\Delta} & 0 \end{array}\right),$$
    ami ugyanazt a képletet adja ($a = 0$-ra).
  Tehát ha $ad - bc \neq 0$:
  $$A_3^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}.$$

- **A ferde kifejtési tétel képletével ($A^{-1} = \frac{1}{\det A}\operatorname{adj} A$):**
  Itt $\det A_3 = ad - bc$. Az $A^*_{ij} = (-1)^{i+j} M_{ij}$ előjeles aldeterminánsok:
  $$A^*_{11} = +d, \qquad A^*_{12} = -c, \qquad A^*_{21} = -b, \qquad A^*_{22} = +a.$$
  Az adjungált mátrix az előjeles aldeterminánsok mátrixának **transzponáltja** ($\operatorname{adj}(A_3)_{ij} = A^*_{ji}$):
  $$A_3^{-1} = \frac{1}{\det A_3}\begin{pmatrix} A^*_{11} & A^*_{21} \\ A^*_{12} & A^*_{22} \end{pmatrix} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}.$$

- **Ellenőrzés:**
  $$\begin{pmatrix} a & b \\ c & d \end{pmatrix} \cdot \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix} = \frac{1}{ad - bc}\begin{pmatrix} ad - bc & -ab + ab \\ cd - cd & -bc + ad \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}. \quad \checkmark$$

---

### 4. $M = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix}$

- **Gauss-elimináció:**
  $$\left(\begin{array}{ccc|ccc} 1 & -1 & 1 & 1 & 0 & 0 \\ 0 & 2 & -1 & 0 & 1 & 0 \\ 2 & 1 & 0 & 0 & 0 & 1 \end{array}\right) \xrightarrow{S_3 \leftarrow S_3 - 2S_1} \left(\begin{array}{ccc|ccc} 1 & -1 & 1 & 1 & 0 & 0 \\ 0 & 2 & -1 & 0 & 1 & 0 \\ 0 & 3 & -2 & -2 & 0 & 1 \end{array}\right)$$
  $$\xrightarrow{S_2 \leftarrow \frac{1}{2} S_2} \left(\begin{array}{ccc|ccc} 1 & -1 & 1 & 1 & 0 & 0 \\ 0 & 1 & -\frac{1}{2} & 0 & \frac{1}{2} & 0 \\ 0 & 3 & -2 & -2 & 0 & 1 \end{array}\right) \xrightarrow{S_3 \leftarrow S_3 - 3S_2} \left(\begin{array}{ccc|ccc} 1 & -1 & 1 & 1 & 0 & 0 \\ 0 & 1 & -\frac{1}{2} & 0 & \frac{1}{2} & 0 \\ 0 & 0 & -\frac{1}{2} & -2 & -\frac{3}{2} & 1 \end{array}\right)$$
  $$\xrightarrow{S_3 \leftarrow -2 S_3} \left(\begin{array}{ccc|ccc} 1 & -1 & 1 & 1 & 0 & 0 \\ 0 & 1 & -\frac{1}{2} & 0 & \frac{1}{2} & 0 \\ 0 & 0 & 1 & 4 & 3 & -2 \end{array}\right) \xrightarrow{\substack{S_2 \leftarrow S_2 + \frac{1}{2}S_3 \\ S_1 \leftarrow S_1 - S_3}} \left(\begin{array}{ccc|ccc} 1 & -1 & 0 & -3 & -3 & 2 \\ 0 & 1 & 0 & 2 & 2 & -1 \\ 0 & 0 & 1 & 4 & 3 & -2 \end{array}\right)$$
  $$\xrightarrow{S_1 \leftarrow S_1 + S_2} \left(\begin{array}{ccc|ccc} 1 & 0 & 0 & -1 & -1 & 1 \\ 0 & 1 & 0 & 2 & 2 & -1 \\ 0 & 0 & 1 & 4 & 3 & -2 \end{array}\right).$$
  Tehát:
  $$M^{-1} = \begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix}.$$

- **A ferde kifejtési tétel képletével:**
  Először a determináns (1. sor szerint kifejtve):
  $$\det M = 1\cdot\begin{vmatrix} 2 & -1 \\ 1 & 0 \end{vmatrix} - (-1)\cdot\begin{vmatrix} 0 & -1 \\ 2 & 0 \end{vmatrix} + 1\cdot\begin{vmatrix} 0 & 2 \\ 2 & 1 \end{vmatrix} = 1\cdot 1 + 1\cdot 2 + 1\cdot(-4) = -1.$$
  Az $M^*_{ij} = (-1)^{i+j} M_{ij}$ előjeles aldeterminánsok:
  - $M^*_{11} = +\begin{vmatrix} 2 & -1 \\ 1 & 0 \end{vmatrix} = 1$, $\quad M^*_{12} = -\begin{vmatrix} 0 & -1 \\ 2 & 0 \end{vmatrix} = -2$, $\quad M^*_{13} = +\begin{vmatrix} 0 & 2 \\ 2 & 1 \end{vmatrix} = -4$,
  - $M^*_{21} = -\begin{vmatrix} -1 & 1 \\ 1 & 0 \end{vmatrix} = 1$, $\quad M^*_{22} = +\begin{vmatrix} 1 & 1 \\ 2 & 0 \end{vmatrix} = -2$, $\quad M^*_{23} = -\begin{vmatrix} 1 & -1 \\ 2 & 1 \end{vmatrix} = -3$,
  - $M^*_{31} = +\begin{vmatrix} -1 & 1 \\ 2 & -1 \end{vmatrix} = -1$, $\quad M^*_{32} = -\begin{vmatrix} 1 & 1 \\ 0 & -1 \end{vmatrix} = 1$, $\quad M^*_{33} = +\begin{vmatrix} 1 & -1 \\ 0 & 2 \end{vmatrix} = 2$.
  Transzponálva és osztva $\det M = -1$-gyel:
  $$M^{-1} = \frac{1}{-1}\begin{pmatrix} 1 & 1 & -1 \\ -2 & -2 & 1 \\ -4 & -3 & 2 \end{pmatrix} = \begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix}.$$

- **Ellenőrzés:**
  $$\begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix}\begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix} = \begin{pmatrix} -1-2+4 & -1-2+3 & 1+1-2 \\ 0+4-4 & 0+4-3 & 0-2+2 \\ -2+2+0 & -2+2+0 & 2-1+0 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}. \quad \checkmark$$

---

### 5. $U = \begin{pmatrix} 1 & -1 & 2 \\ 0 & 1 & -3 \\ 0 & 0 & 1 \end{pmatrix}$

- **Gauss-elimináció:** Mivel $U$ már felső háromszög alakú és főátlójában $1$-esek állnak, azonnal alulról felfelé nullázunk:
  $$\left(\begin{array}{ccc|ccc} 1 & -1 & 2 & 1 & 0 & 0 \\ 0 & 1 & -3 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right) \xrightarrow{\substack{S_2 \leftarrow S_2 + 3S_3 \\ S_1 \leftarrow S_1 - 2S_3}} \left(\begin{array}{ccc|ccc} 1 & -1 & 0 & 1 & 0 & -2 \\ 0 & 1 & 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right) \xrightarrow{S_1 \leftarrow S_1 + S_2} \left(\begin{array}{ccc|ccc} 1 & 0 & 0 & 1 & 1 & 1 \\ 0 & 1 & 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right).$$
  Tehát:
  $$U^{-1} = \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix}.$$
- **Ellenőrzés:**
  $$\begin{pmatrix} 1 & -1 & 2 \\ 0 & 1 & -3 \\ 0 & 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 1-1 & 1-3+2 \\ 0 & 1 & 3-3 \\ 0 & 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}. \quad \checkmark$$

::: elmelet
**Elméleti háttér és bizonyítás — miért működik a Gauss–Jordan-invertálás és a ferde kifejtési képlet?**

1. **Gauss–Jordan-módszer ($[A \mid I] \to [I \mid A^{-1}]$):**
   Minden elemi sorművelet megfelel egy invertálható elemi mátrixszal való **balról** szorzásnak. Ha a sorműveletek sorozata (amelyek szorzata egy $E$ invertálható mátrix) az $A$ blokkot $I$-be viszi át, akkor egyrészt $EA = I \implies E = A^{-1}$, másrészt a jobb oldali $I$ blokkból $EI = E = A^{-1}$ lesz!
   *(Szemléletesen: az $A\mathbf{x} = \mathbf{y}$ egyenletet oldjuk meg egyszerre az $\mathbf{y} = \mathbf{e}_1, \mathbf{e}_2, \dots, \mathbf{e}_n$ jobb oldali egységvektorokra — a megoldások éppen $A^{-1}$ oszlopai.)*
2. **Az adjungált-képlet ($\frac{1}{\det A}\operatorname{adj} A$) bizonyítása:**
   A Laplace-féle kifejtési és ferde kifejtési tétel együtt kimondja, hogy bármely $i, k \in \{1, \dots, n\}$-re:
   $$\sum_{j=1}^n a_{ij} A^*_{kj} = \delta_{ik} \det A = \begin{cases} \det A, & \text{ha } i = k, \\ 0, & \text{ha } i \neq k. \end{cases}$$
   Mivel $(\operatorname{adj} A)_{jk} = A^*_{kj}$, a bal oldal pontosan az $A \cdot (\operatorname{adj} A)$ mátrixszorzat $(i, k)$-edik eleme! Így $A \cdot (\operatorname{adj} A) = (\det A) I_n$. Ha $\det A \neq 0$, leosztva $\det A$-val kapjuk, hogy $A \cdot \left(\frac{1}{\det A}\operatorname{adj} A\right) = I_n$ (és oszlop szerinti kifejtéssel ugyanígy bal oldali inverz is). $\blacksquare$
:::

---

## 14. feladat

Bizonyítsuk be, hogy invertálható mátrixok szorzata is invertálható. Adjunk ellenpéldát a következő állításra: invertálható mátrixok összege is invertálható.

**Megoldás.**

### 1. Invertálható mátrixok szorzata invertálható

Legyenek $A, B \in \mathbb{R}^{n \times n}$ invertálható mátrixok. Ekkor definíció szerint léteznek az $A^{-1}$ és $B^{-1}$ inverz mátrixok úgy, hogy:
$$A A^{-1} = A^{-1} A = I_n \qquad \text{és} \qquad B B^{-1} = B^{-1} B = I_n.$$

Mutassuk meg, hogy az $AB$ szorzatmátrix inverze a **fordított sorrendben** vett $B^{-1} A^{-1}$ mátrix! A mátrixszorzás asszociativitását használva ellenőrizzük mindkét oldalról:
- **Jobbról szorozva:**
  $$(AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = A I_n A^{-1} = A A^{-1} = I_n.$$
- **Balról szorozva:**
  $$(B^{-1}A^{-1})(AB) = B^{-1}(A^{-1}A)B = B^{-1} I_n B = B^{-1} B = I_n.$$

Tehát $AB$ invertálható, és **$(AB)^{-1} = B^{-1} A^{-1}$**. $\blacksquare$

### 2. Ellenpélda az összegre

Az állítás, miszerint invertálható mátrixok összege is invertálható, **hamis**.
- **Legegyzerűbb ellenpélda:** Legyen $A = I_n$ és $B = -I_n$ ($n \ge 1$, pl. $n = 2$: $A = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$, $B = \begin{pmatrix} -1 & 0 \\ 0 & -1 \end{pmatrix}$).
  Mindkettő invertálható (saját maguk inverzei: $I_n^2 = I_n$ és $(-I_n)^2 = I_n$), de összegük a nullmátrix:
  $$A + B = I_n + (-I_n) = 0,$$
  amely nem invertálható (hiszen $0 \cdot X = 0 \neq I_n$ minden $X$-re).
- **Nem nulla összegű ellenpélda ($2 \times 2$):**
  $$A = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad B = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix} \implies A + B = \begin{pmatrix} 0 & 0 \\ 0 & 2 \end{pmatrix}.$$
  Mind $A$ ($\det A = 1$), mind $B$ ($\det B = -1$) invertálható, összegük azonban nem invertálható ($\det(A + B) = 0$).

::: elmelet
**Elméleti háttér és bizonyítás — az inverz egyértelműsége és az általános lineáris csoport ($GL_n$).**

1. **Tétel (Az inverz egyértelműsége):** *Ha egy $A$ mátrixnak létezik $X$ és $Y$ inverze is, akkor $X = Y$.*
   *Bizonyítás:* $X = X I = X(AY) = (XA)Y = IY = Y$. $\blacksquare$
2. **„Zokni–cipő szabály” ($(AB)^{-1} = B^{-1}A^{-1}$):**
   Ha reggel előbb felvesszük a zoknit ($B$), majd a cipőt ($A$), akkor este a műveletsort fordított sorrendben kell visszacsinálni: előbb a cipőt vesszük le ($A^{-1}$), majd a zoknit ($B^{-1}$). Ugyanez igaz bármely csoportban két elem szorzatának inverzére (és tetszőleges hosszú szorzatra: $(A_1 A_2 \cdots A_k)^{-1} = A_k^{-1} \cdots A_2^{-1} A_1^{-1}$).
3. **A $GL_n(\mathbb{R})$ csoport:** Az invertálható $n \times n$-es valós mátrixok halmaza a mátrixszorzásra nézve **csoportot** alkot (zárt a szorzásra, asszociatív, van $I_n$ egységelem, minden elemnek van inverze). Az összeadás viszont kilép ebből a halmazból (nem lineáris tulajdonság az invertálhatóság).
:::

---

## 15. feladat

Bizonyítsuk be, hogy $(AB)^T = B^T A^T$, és ha $A \in \mathbb{R}^{n \times n}$ invertálható, akkor $A^T$ is invertálható, továbbá $(A^T)^{-1} = (A^{-1})^T$.

**Megoldás.**

### 1. Az $(AB)^T = B^T A^T$ azonosság bizonyítása

Legyen $A \in \mathbb{R}^{n \times m}$ és $B \in \mathbb{R}^{m \times k}$ úgy, hogy az $AB$ szorzat értelmezett legyen.
- **Méretek ellenőrzése:**
  - $AB$ mérete $n \times k$, ezért $(AB)^T$ mérete **$k \times n$**.
  - $B^T$ mérete $k \times m$, $A^T$ mérete $m \times n$, ezért $B^T A^T$ értelmezett és mérete szintén **$k \times n$**.
- **Elemenkénti egyenlőség:**
  Legyen $1 \le i \le k$ és $1 \le j \le n$ tetszőleges indexpár. A transzponálás definíciója szerint $(X^T)_{ij} = X_{ji}$:
  $$\big((AB)^T\big)_{ij} = (AB)_{ji} = \sum_{r=1}^{m} a_{jr} b_{ri}.$$
  Másrészt, mivel $(B^T)_{ir} = b_{ri}$ és $(A^T)_{rj} = a_{jr}$:
  $$\big(B^T A^T\big)_{ij} = \sum_{r=1}^{m} (B^T)_{ir} (A^T)_{rj} = \sum_{r=1}^{m} b_{ri} a_{jr} = \sum_{r=1}^{m} a_{jr} b_{ri}.$$
  Minden $(i, j)$ helyen pontosan ugyanaz az összeg áll, tehát **$(AB)^T = B^T A^T$**. $\blacksquare$

### 2. Az $(A^T)^{-1} = (A^{-1})^T$ azonosság bizonyítása

Tegyük fel, hogy $A \in \mathbb{R}^{n \times n}$ invertálható, tehát $A A^{-1} = A^{-1} A = I_n$.
Vegyük mindkét egyenlőség transzponáltját, használva az imént igazolt $(XY)^T = Y^T X^T$ szabályt és azt, hogy $I_n^T = I_n$:
- $(A^{-1} A)^T = I_n^T \implies A^T (A^{-1})^T = I_n$,
- $(A A^{-1})^T = I_n^T \implies (A^{-1})^T A^T = I_n$.

Ez pontosan azt jelenti, hogy az $(A^{-1})^T$ mátrix kétoldali inverze az $A^T$ mátrixnak! Tehát $A^T$ valóban invertálható, és **$(A^T)^{-1} = (A^{-1})^T$**. $\blacksquare$

::: elmelet
**Elméleti háttér — az involutív anti-automorfizmus és következményei.**

A $T \colon \mathbb{R}^{n \times n} \to \mathbb{R}^{n \times n}$ transzponálás a következő alaptulajdonságokkal rendelkezik:
1. Lineáris: $(A + B)^T = A^T + B^T$ és $(cA)^T = c A^T$;
2. Involutív: $(A^T)^T = A$;
3. Megfordítja a szorzás sorrendjét (**anti-homomorfizmus**): $(AB)^T = B^T A^T$.

**Fontos következmény a lineáris algebra későbbi részéhez:**
A transzponált determinánsa megegyezik az eredetiével ($\det A^T = \det A$), és $A$ invertálhatósága ekvivalens $A^T$ invertálhatóságával. Ez a mélyebb oka annak, hogy egy négyzetes mátrix sorai pontosan akkor lineárisan függetlenek, ha az oszlopai függetlenek (és általánosabban: a sorrang egyenlő az oszlopranggal)!
:::

---

## 16. feladat

Egy mátrix első két sorát megcseréljük. Hogyan változik meg az inverze?

**Megoldás.**

**Válasz: az inverz mátrix első két oszlopa cserélődik fel.**

**Részletes levezetés:**
Legyen $A \in \mathbb{R}^{n \times n}$ ($n \ge 2$) egy invertálható mátrix, és jelölje $A'$ azt a mátrixot, amelyet $A$-ból az első két sorának felcserélésével kapunk.

1. **A sorcsere felírása mátrixszorzással:**
   Tekintsük az $I_n$ egységmátrixból az első két sor felcserélésével kapott $P$ **elemi permutációmátrixot**:
   $$P = \begin{pmatrix} 0 & 1 & 0 & \dots & 0 \\ 1 & 0 & 0 & \dots & 0 \\ 0 & 0 & 1 & \dots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \dots & 1 \end{pmatrix}.$$
   Ha egy mátrixot **balról** megszorzunk $P$-vel, akkor az első két sora felcserélődik, a többi sora változatlan marad:
   $$A' = PA.$$
   Másrészt kétszer felcserélve az első két sort visszakapjuk az eredeti mátrixot, vagyis $P^2 = I_n$. Ebből következik, hogy $P$ invertálható, és inverze önmaga: **$P^{-1} = P$**.

2. **Az inverz kiszámítása:**
   A 14. feladatban igazolt $(XY)^{-1} = Y^{-1} X^{-1}$ szorzatinverz-szabály alapján mivel $P$ és $A$ is invertálható, $A' = PA$ is invertálható, és:
   $$(A')^{-1} = (PA)^{-1} = A^{-1} P^{-1} = A^{-1} P.$$

3. **Mit tesz a jobbról $P$-vel szorzás?**
   Ha egy $B = A^{-1}$ mátrixot **jobbról** megszorzunk $P$-vel, akkor a $j$-edik oszlopba $B$ oszlopainak a $P$ $j$-edik oszlopa szerinti kombinációja kerül:
   - az 1. oszlopba $B$ 2. oszlopa,
   - a 2. oszlopba $B$ 1. oszlopa,
   - a $j \ge 3$. oszlopba $B$ $j$-edik oszlopa.
   Vagyis a $(A')^{-1} = A^{-1} P$ mátrix pontosan úgy keletkezik az $A^{-1}$ mátrixból, hogy **felcseréljük az első két oszlopát**!

*Ellenőrzés közvetlen szorzással (konkrét $2 \times 2$-es példán is):*
Ha $A = \begin{pmatrix} s_1 \\ s_2 \end{pmatrix}$ és $A^{-1} = \begin{pmatrix} o_1 & o_2 \end{pmatrix}$, akkor $A' = \begin{pmatrix} s_2 \\ s_1 \end{pmatrix}$ és $B' = \begin{pmatrix} o_2 & o_1 \end{pmatrix}$. Szorzatuk:
$$A' B' = \begin{pmatrix} s_2 \cdot o_2 & s_2 \cdot o_1 \\ s_1 \cdot o_2 & s_1 \cdot o_1 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I_2,$$
mert $s_i \cdot o_j = \delta_{ij}$!

::: elmelet
**Elméleti háttér — az elemi sor- és oszlopműveletek hatása az inverzre.**

Általánosan igaz a következő „duális” összefüggés: bármely invertálható $E$ elemi mátrixra:
$$(EA)^{-1} = A^{-1} E^{-1}.$$
Mivel a balról való szorzás **sorműveletet**, a jobbról való szorzás pedig **oszlopműveletet** jelent, egy $A$-n végrehajtott elemi **sor**művelet az $A^{-1}$ inverzben az inverz műveletnek megfelelő **oszlop**műveletet idéz elő:
- **1. és 2. sor cseréje** ($P^{-1} = P$) $\longrightarrow$ az inverzben az **1. és 2. oszlop cseréje**.
- **Az $i$-edik sor $c \neq 0$-val való szorzása** $\longrightarrow$ az inverzben az **$i$-edik oszlop $\frac{1}{c}$-vel való szorzása**.
- **Az $i$-edik sorhoz a $j$-edik sor $\lambda$-szorosának hozzáadása** ($E_{ij}(\lambda)^{-1} = E_{ij}(-\lambda)$) $\longrightarrow$ az inverzben a **$j$-edik oszlophoz az $i$-edik oszlop $(-\lambda)$-szorosának hozzáadása** (vigyázat: a szerepek $i$ és $j$ között is felcserélődnek!).
:::

---

## 17. feladat

Döntsük el, melyek igazak az alábbi következtetések közül.

(a) Ha az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszernek létezik egynél több megoldása, akkor az $A\mathbf{x} = \mathbf{0}$ homogén lineáris egyenletrendszernek létezik nem triviális megoldása.

(b) Ha az $A\mathbf{x} = \mathbf{0}$ homogén lineáris egyenletrendszernek létezik nem triviális megoldása, akkor az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszernek létezik egynél több megoldása.

(c) Ha $A \in \mathbb{R}^{5 \times 5}$, $\mathbf{b} \in \mathbb{R}^5$, és az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek egyértelmű a megoldása, akkor bármely $\mathbf{c} \in \mathbb{R}^5$-re létezik megoldása az $A\mathbf{x} = \mathbf{c}$ egyenletrendszernek is.

(d) Ha $A \in \mathbb{R}^{6 \times 5}$, $\mathbf{b} \in \mathbb{R}^6$, és az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek egyértelmű a megoldása, akkor bármely $\mathbf{c} \in \mathbb{R}^6$-ra létezik megoldása az $A\mathbf{x} = \mathbf{c}$ egyenletrendszernek is.

**Megoldás.**

### (a) **IGAZ**
Ha az $A\mathbf{x} = \mathbf{b}$ rendszernek van két különböző megoldása, $\mathbf{x}_1 \neq \mathbf{x}_2$, akkor $A\mathbf{x}_1 = \mathbf{b}$ és $A\mathbf{x}_2 = \mathbf{b}$. Kivonva a kettőt egymásból, és használva a mátrixszorzás linearitását:
$$A(\mathbf{x}_1 - \mathbf{x}_2) = A\mathbf{x}_1 - A\mathbf{x}_2 = \mathbf{b} - \mathbf{b} = \mathbf{0}.$$
Mivel $\mathbf{x}_1 \neq \mathbf{x}_2$, azért $\mathbf{v} = \mathbf{x}_1 - \mathbf{x}_2 \neq \mathbf{0}$, tehát $\mathbf{v}$ valóban nemtriviális megoldása az $A\mathbf{x} = \mathbf{0}$ homogén rendszernek. $\blacksquare$

---

### (b) **HAMIS**
A csapda az, hogy $A\mathbf{x} = \mathbf{b}$ esetleg **egyáltalán nem megoldható** (ellentmondásos)!
- *Konkrét ellenpélda:* Legyen
  $$A = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}, \qquad \mathbf{b} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}.$$
  - Az $A\mathbf{x} = \mathbf{0}$ homogén rendszer ($x + y = 0$, $x + y = 0$) rendelkezik nemtriviális megoldással, például $(1, -1)^T$-vel.
  - Ezzel szemben az $A\mathbf{x} = \mathbf{b}$ rendszer ($x + y = 1$ és $x + y = 2$) ellentmondásos, így **$0$ megoldása van** (nem pedig egynél több!).
*(Megjegyzés: ha hozzátesszük azt a plusz feltételt, hogy $A\mathbf{x} = \mathbf{b}$ legalább egy $\mathbf{x}_0$ megoldással rendelkezik, akkor már igaz, mert $\mathbf{x}_0 + \mathbf{v}$ egy második megoldás.)*

---

### (c) **IGAZ**
Az egyértelműség két dolgot jelent: az $A\mathbf{x} = \mathbf{b}$ rendszernek *létezik* megoldása, és az *egyetlen*.
1. Az (a) rész gondolatmenete miatt az $A\mathbf{x} = \mathbf{0}$ homogén rendszernek nem lehet nemtriviális megoldása (ha lenne $\mathbf{v} \neq \mathbf{0}$ megoldása, akkor az $\mathbf{x}_0$ megoldáshoz $\mathbf{x}_0 + \mathbf{v} \neq \mathbf{x}_0$ egy második megoldás lenne).
2. Mivel $A\mathbf{x} = \mathbf{0}$-nak csak a $\mathbf{0}$ megoldása van, a Gauss-elimináció után az $5 \times 5$-ös $A$ mátrix lépcsős alakjában nem maradhat szabad ismeretlen, tehát minden oszlopban (és így mind az $5$ sorban!) van vezérelem ($\operatorname{rang}(A) = 5$).
3. A redukált lépcsős alak tehát $I_5$ (az $A$ mátrix **invertálható**, $\det A \neq 0$). Ezért **bármely** $\mathbf{c} \in \mathbb{R}^5$ jobb oldalra létezik (sőt, egyértelmű) megoldás: $\mathbf{x} = A^{-1}\mathbf{c}$. $\blacksquare$

---

### (d) **HAMIS**
Itt a rendszernek $6$ egyenlete van, de csak $5$ ismeretlene! Az $5$ darab oszlopvektor legfeljebb $5$-dimenziós alteret tud kifeszíteni $\mathbb{R}^6$-ban, tehát nem töltheti ki az egész $\mathbb{R}^6$-ot (biztosan létezik olyan $\mathbf{c} \in \mathbb{R}^6$, amely nincs benne $A$ oszlopainak generált alterében).
- *Konkrét ellenpélda:* Legyen $A = \begin{pmatrix} I_5 \\ \mathbf{0}^T \end{pmatrix} \in \mathbb{R}^{6 \times 5}$ (az első $5$ sor az egységmátrix, a $6$. sor csupa nulla), és legyen $\mathbf{b} = \mathbf{0} \in \mathbb{R}^6$.
  - Az $A\mathbf{x} = \mathbf{0}$ rendszer ($x_1 = 0, \dots, x_5 = 0, 0 = 0$) egyértelműen megoldható: az egyetlen megoldás $\mathbf{x} = (0, 0, 0, 0, 0)^T$.
  - Ha viszont $\mathbf{c} = (0, 0, 0, 0, 0, 1)^T$, akkor az $A\mathbf{x} = \mathbf{c}$ rendszer utolsó egyenlete $0 = 1$, így **nincs megoldása**.

::: elmelet
**Elméleti háttér és bizonyítás — az $A\mathbf{x} = \mathbf{b}$ megoldáshalmazának szerkezete és a négyzetes/nem négyzetes eset különbsége.**

1. **Tétel (Az inhomogén rendszer megoldáshalmazának szerkezete):** *Ha $\mathbf{x}_0$ az $A\mathbf{x} = \mathbf{b}$ rendszer egy rögzített (partikuláris) megoldása, akkor a rendszer teljes megoldáshalmaza:*
   $$\mathcal{M} = \mathbf{x}_0 + \operatorname{Ker}(A) = \{ \mathbf{x}_0 + \mathbf{v} \mid A\mathbf{v} = \mathbf{0} \},$$
   *ahol $\operatorname{Ker}(A) = \{\mathbf{v} \in \mathbb{R}^m \mid A\mathbf{v} = \mathbf{0}\}$ a homogén rendszer megoldástere (a **magtér**).*
   *Bizonyítás:* Ha $A\mathbf{x} = \mathbf{b}$, akkor $A(\mathbf{x} - \mathbf{x}_0) = \mathbf{b} - \mathbf{b} = \mathbf{0}$, tehát $\mathbf{v} = \mathbf{x} - \mathbf{x}_0 \in \operatorname{Ker}(A)$, azaz $\mathbf{x} = \mathbf{x}_0 + \mathbf{v}$. Megfordítva, bármely $\mathbf{v} \in \operatorname{Ker}(A)$-ra $A(\mathbf{x}_0 + \mathbf{v}) = A\mathbf{x}_0 + A\mathbf{v} = \mathbf{b} + \mathbf{0} = \mathbf{b}$. $\blacksquare$

2. **Miért más az (c) ($5 \times 5$) és a (d) ($6 \times 5$) eset?**
   - Egy $A \in \mathbb{R}^{n \times m}$ mátrixnál az „egyértelmű megoldhatóság egy adott $\mathbf{b}$-re” ekvivalens azzal, hogy a homogén rendszernek csak $\mathbf{0}$ a megoldása ($\operatorname{Ker} A = \{\mathbf{0}\}$, vagyis $\operatorname{rang}(A) = m$, azaz a lineáris leképezés **injektív**).
   - A „minden $\mathbf{c} \in \mathbb{R}^n$-re van megoldás” pedig azzal ekvivalens, hogy $\operatorname{Im}(A) = \mathbb{R}^n$ ($\operatorname{rang}(A) = n$, azaz a leképezés **szürjektív**).
   - **Négyzetes mátrix ($n = m$) esetén** a két feltétel ekvivalens ($\operatorname{rang}(A) = n \iff A$ invertálható).
   - **Álló mátrix ($n > m$, itt $6 > 5$) esetén** $\operatorname{rang}(A) \le m < n$, tehát a leképezés lehet injektív ($\operatorname{rang}(A) = 5$), de **soha nem lehet szürjektív**!
:::

# Algebra és számelmélet – 2. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Teljes indukció elve:** Ha egy $P(n)$ állítás teljesül az alapesetre ($n = n_0$, tipikusan $n_0 = 1$), és minden $n \ge n_0$-ra a $P(n)$ indukciós feltevésből következik $P(n + 1)$ (indukciós lépés), akkor $P(n)$ minden $n \ge n_0$ egész számra igaz.
- **Oszthatóság ($\mathbb{Z}$-ben és $\mathbb{R}[x]$-ben):** $a \mid b$ pontosan akkor áll fenn, ha létezik olyan $q$ elem az adott struktúrában, amelyre $b = a \cdot q$. Alaptulajdonságok: reflexív ($a \mid a$), tranzitív ($a \mid b$ és $b \mid c \implies a \mid c$), és lineáris kombinációra zárt ($d \mid a$ és $d \mid b \implies d \mid xa + yb$).
- **Prímszám és összetett szám:** Egy $p > 1$ egész szám **prímszám**, ha csak $1$ és $p$ a pozitív osztói (különben **összetett**). Az **Euklideszi lemma** szerint ha $p$ prím és $p \mid ab$, akkor $p \mid a$ vagy $p \mid b$. A **számelmélet alaptétele** szerint minden $n > 1$ egész egyértelműen felírható prímszámok szorzataként (a sorrendtől eltekintve).
- **Nevezetes hatványkülönbség- és összeg-azonosságok:**
  $$a^n - b^n = (a - b)\sum_{j=0}^{n-1} a^{n-1-j} b^j \qquad (\forall n \ge 1),$$
  $$a^n + b^n = (a + b)\sum_{j=0}^{n-1} (-1)^j a^{n-1-j} b^j \qquad (\text{ha } n \ge 1 \text{ páratlan}).$$
- **Kongruencia és oszthatósági szabályok:** $a \equiv b \pmod m \iff m \mid a - b$. Tízes számrendszerben: $8$-cal az utolsó $3$ jegy, $5$-tel az utolsó jegy, $3$-mal és $9$-cel a jegyösszeg ($10 \equiv 1$), $11$-gyel a váltakozó előjelű jegyösszeg ($10 \equiv -1 \pmod{11}$) dönt.

---

## 1. feladat

Mutassuk meg, hogy $1^2 + 2^2 + \dots + n^2 = \dfrac{n(n+1)(2n+1)}{6}$.

**Megoldás.**

**1. bizonyítás (teljes indukcióval $n \ge 1$-re):**
Jelölje $P(n)$ a bizonyítandó egyenlőséget.

1. **Alapeset ($n = 1$):**
   A bal oldal $1^2 = 1$, a jobb oldal $\dfrac{1 \cdot (1+1) \cdot (2\cdot 1 + 1)}{6} = \dfrac{1 \cdot 2 \cdot 3}{6} = 1$. Az állítás $n = 1$-re igaz.
2. **Indukciós feltevés:**
   Tegyük fel, hogy valamely rögzített $n \ge 1$ egész számra teljesül:
   $$1^2 + 2^2 + \dots + n^2 = \frac{n(n+1)(2n+1)}{6}.$$
3. **Indukciós lépés ($n \to n + 1$):**
   Adjunk hozzá mindkét oldalhoz $(n + 1)^2$-et, és használjuk az indukciós feltevést:
   $$\begin{aligned}
   \big(1^2 + 2^2 + \dots + n^2\big) + (n + 1)^2 &= \frac{n(n+1)(2n+1)}{6} + (n + 1)^2 \\
   &= \frac{(n + 1)\big[n(2n + 1) + 6(n + 1)\big]}{6} \\
   &= \frac{(n + 1)(2n^2 + 7n + 6)}{6}.
   \end{aligned}$$
   Bontsuk szorzattá a $2n^2 + 7n + 6$ másodfokú kifejezést (vagy ellenőrizzük, hogy $n = -2$ gyöke):
   $$2n^2 + 7n + 6 = 2n^2 + 4n + 3n + 6 = 2n(n + 2) + 3(n + 2) = (n + 2)(2n + 3).$$
   Beírva:
   $$1^2 + 2^2 + \dots + (n + 1)^2 = \frac{(n + 1)(n + 2)(2n + 3)}{6} = \frac{(n + 1)\big((n + 1) + 1\big)\big(2(n + 1) + 1\big)}{6},$$
   ami pontosan $P(n + 1)$.

A teljes indukció elve alapján a képlet minden $n \ge 1$ pozitív egészre igaz. $\blacksquare$

**2. bizonyítás (közvetlen levezetés teleszkopikus összeggel — honnan származik a képlet?):**
Írjuk fel a $(k + 1)^3 - k^3 = 3k^2 + 3k + 1$ azonosságot $k = 1, 2, \dots, n$-re, és adjuk össze a $n$ darab egyenlőséget! A bal oldalon a tagok teleszkopikusan kiejtik egymást:
$$(n + 1)^3 - 1^3 = \sum_{k=1}^n \big((k + 1)^3 - k^3\big) = 3\sum_{k=1}^n k^2 + 3\sum_{k=1}^n k + \sum_{k=1}^n 1.$$
Mivel $\sum_{k=1}^n k = \frac{n(n+1)}{2}$ és $\sum_{k=1}^n 1 = n$, fejezzük ki $\sum_{k=1}^n k^2$-et:
$$3\sum_{k=1}^n k^2 = (n + 1)^3 - 1 - \frac{3n(n+1)}{2} - n = \frac{2(n^3 + 3n^2 + 3n) - 3n(n+1) - 2n}{2} = \frac{2n^3 + 3n^2 + n}{2} = \frac{n(n+1)(2n+1)}{2}.$$
Mindkét oldalt $3$-mal elosztva azonnal megkapjuk a képletet. $\blacksquare$

::: elmelet
**Elméleti háttér — teljes indukció és a hatványösszegek (Faulhaber-képletek).**

1. **Indukciós technika:** Összegképletek indukciós bizonyításánál **soha ne bontsuk fel** az összes zárójelet a közös nevezőre hozás előtt! Mindig emeljük ki a közös $(n + 1)$-es tényezőt (vagy $(n+1)^2$-et), mert ekkor csak egy alacsonyabb fokú maradékpolinomot kell szorzattá bontani.
2. **Általánosítás (teleszkopikus módszer):** A $(k + 1)^{m+1} - k^{m+1}$ különbségek összeadásával az $\sum_{k=1}^n k^m$ hatványösszeg rekurzívan kifejezhető a kisebb kitevőjű hatványösszegekből — így születnek a **Faulhaber-féle** képletek (például $m = 1$-re $\frac{n(n+1)}{2}$, $m = 2$-re $\frac{n(n+1)(2n+1)}{6}$, $m = 3$-ra $\left(\frac{n(n+1)}{2}\right)^2$). Mindegyik egy $(m + 1)$-edfokú polinomja $n$-nek!
:::

---

## 2. feladat

Bizonyítsuk be, hogy $1^3 + 2^3 + \dots + n^3 = (1 + 2 + \dots + n)^2$.

**Megoldás.**

Először írjuk át a jobb oldalt a számtani sorozat (Gauss-féle összeg) ismert zárt alakjával:
$$1 + 2 + \dots + n = \frac{n(n + 1)}{2}.$$
A bizonyítandó állítás tehát azzal ekvivalens, hogy minden $n \ge 1$ pozitív egészre:
$$1^3 + 2^3 + \dots + n^3 = \left(\frac{n(n + 1)}{2}\right)^2 = \frac{n^2 (n + 1)^2}{4}.$$

**Bizonyítás teljes indukcióval:**
1. **Alapeset ($n = 1$):**
   Bal oldal: $1^3 = 1$. Jobb oldal: $\dfrac{1^2 \cdot (1 + 1)^2}{4} = \dfrac{4}{4} = 1$. Teljesül.
2. **Indukciós feltevés:**
   Tegyük fel, hogy valamely $n \ge 1$-re igaz:
   $$1^3 + 2^3 + \dots + n^3 = \frac{n^2 (n + 1)^2}{4}.$$
3. **Indukciós lépés ($n \to n + 1$):**
   Adjuk hozzá a $(n + 1)^3$ tagot, és emeljük ki a közös $(n + 1)^2$ tényezőt:
   $$\begin{aligned}
   \big(1^3 + 2^3 + \dots + n^3\big) + (n + 1)^3 &= \frac{n^2 (n + 1)^2}{4} + (n + 1)^3 \\
   &= \frac{(n + 1)^2 \big[n^2 + 4(n + 1)\big]}{4} \\
   &= \frac{(n + 1)^2 (n^2 + 4n + 4)}{4} \\
   &= \frac{(n + 1)^2 (n + 2)^2}{4} = \left(\frac{(n + 1)(n + 2)}{2}\right)^2.
   \end{aligned}$$
   Mivel $\frac{(n + 1)(n + 2)}{2} = 1 + 2 + \dots + (n + 1)$, ez pontosan az állítás $(n + 1)$-re. $\blacksquare$

::: elmelet
**Elméleti háttér — Nikomakhosz tétele és a kombinatorikus jelentés.**

A fenti azonosság az ókori görög matematika óta ismert **Nikomakhosz-tétel** ($\sum_{k=1}^n k^3 = \left(\sum_{k=1}^n k\right)^2$).
- **Kombinatorikus/geometriai értelmezés:** Tekintsünk egy $(1 + 2 + \dots + n) \times (1 + 2 + \dots + n)$ oldalú négyzetet, és osszuk fel $n$ darab L-alakú („gnómon”) sávra úgy, hogy a $k$-adik sáv szélessége $k$ legyen! A $k$-adik sáv pontosan egy $k \times k$-as saroknégyzetből és két $(1 + 2 + \dots + k-1) \times k$-as téglalapból áll (vagy figyeljük meg, hogy a sáv területe $k^2 + 2k \cdot \frac{(k-1)k}{2} = k^3$!). Így a teljes négyzet területe egyrészt $(1 + \dots + n)^2$, másrészt az $n$ darab sáv területének összege: $1^3 + 2^3 + \dots + n^3$.
:::

---

## 3. feladat

Igazoljuk, hogy minden $n \in \mathbb{N}^+$ esetén $27 \mid 10^n + 18n - 1$.

**Megoldás.**

Jelölje $a_n = 10^n + 18n - 1$ ($n \ge 1$). Három különböző módon is belátjuk, hogy $27 \mid a_n$.

**1. bizonyítás (teljes indukcióval):**
- **Alapeset ($n = 1$):**
  $a_1 = 10^1 + 18 \cdot 1 - 1 = 27$, ami osztható $27$-tel ($27 \mid 27$).
- **Indukciós lépés ($n \to n + 1$):**
  Tegyük fel, hogy $27 \mid a_n$. Fejezzük ki $a_{n+1}$-et $a_n$ segítségével! Mivel $10^{n+1} = 10 \cdot 10^n$, célszerű az $a_{n+1} - 10 a_n$ különbséget venni, hogy a $10^{n+1}$ exponenciális tag kiessen:
  $$\begin{aligned}
  a_{n+1} - 10a_n &= \big(10^{n+1} + 18(n + 1) - 1\big) - 10\big(10^n + 18n - 1\big) \\
  &= 10^{n+1} + 18n + 17 - 10^{n+1} - 180n + 10 \\
  &= 27 - 162n = 27(1 - 6n).
  \end{aligned}$$
  Átrendezve:
  $$a_{n+1} = 10 a_n + 27(1 - 6n).$$
  Az indukciós feltevés miatt $27 \mid a_n$, a második tag pedig nyilvánvalóan $27$ többszöröse, így $27 \mid a_{n+1}$. $\blacksquare$

*(Megjegyzés: ugyanígy működik az $a_{n+1} - a_n$ különbség is: $a_{n+1} - a_n = 9 \cdot 10^n + 18 = 9(10^n + 2)$. Mivel $10 \equiv 1 \pmod 3$, ezért $10^n + 2 \equiv 1 + 2 = 3 \equiv 0 \pmod 3$, tehát $3 \mid 10^n + 2 \implies 27 \mid 9(10^n + 2)$!)*

**2. bizonyítás (a binomiális tétellel — indukció nélkül!):**
Írjuk fel $10^n$-t $(1 + 9)^n$-ként a binomiális tétellel:
$$10^n = (1 + 9)^n = 1 + \binom{n}{1} 9 + \sum_{k=2}^n \binom{n}{k} 9^k = 1 + 9n + 81 \sum_{k=2}^n \binom{n}{k} 9^{k-2}.$$
Mivel $81 = 3 \cdot 27$, az utolsó összeg osztható $27$-tel: $10^n \equiv 1 + 9n \pmod{27}$.
Így:
$$10^n + 18n - 1 \equiv (1 + 9n) + 18n - 1 = 27n \equiv 0 \pmod{27}. \quad \blacksquare$$

**3. bizonyítás (a 9-es maradékszabállyal):**
$10^n - 1 = \underbrace{99\dots 9}_{n\text{ db}} = 9 \cdot \underbrace{11\dots 1}_{n\text{ db}}$. Jelölje $R_n = \underbrace{11\dots 1}_{n\text{ db}}$. Ekkor $a_n = 9(R_n + 2n)$. Mivel egy szám 3-mal osztva ugyanazt a maradékot adja, mint a számjegyeinek összege, $R_n \equiv \underbrace{1 + \dots + 1}_{n\text{ db}} = n \pmod 3$, így $R_n + 2n \equiv 3n \equiv 0 \pmod 3$, vagyis $27 = 9 \cdot 3 \mid 9(R_n + 2n) = a_n$. $\blacksquare$

::: elmelet
**Elméleti háttér — oszthatósági indukció és az $a_{n+1} - c \cdot a_n$ trükk.**

Ha $a_n = c^n + P(n)$ alakú kifejezésről kell igazolni, hogy $d \mid a_n$, a legtisztább indukciós módszer az $a_{n+1} - c \cdot a_n$ kifejezés kiszámítása, hiszen ebben a $c^{n+1}$ exponenciális tag teljesen kiesik, és csak egy polinom marad:
$$a_{n+1} = c \cdot a_n + \big(P(n+1) - c P(n)\big).$$
Ha a kapott polinom minden $n$-re osztható $d$-vel (és $d \mid a_1$), az állítás azonnal következik! A binomiális tétel alkalmazása ($10^n = (1 + 9)^n \pmod{9^2}$) szintén klasszikus és nagyon gyors eszköz $p^k$-os oszthatóságoknál, ha az alap $\equiv 1 \pmod p$.
:::

---

## 4. feladat

Igazoljuk, hogy minden pozitív egész $n$ esetén $2^n \mid (n+1)(n+2) \cdots (2n)$.

**Megoldás.**

Jelölje $P_n = (n + 1)(n + 2) \cdots (2n)$. Két szép bizonyítást adunk.

**1. bizonyítás (közvetlen, a $(2n)!$ páros és páratlan tényezőinek szétválasztásával):**
Bővítsük a szorzatot $n!$-sal, azaz írjuk fel törtként:
$$P_n = (n + 1)(n + 2) \cdots (2n) = \frac{1 \cdot 2 \cdots n \cdot (n+1) \cdots (2n)}{1 \cdot 2 \cdots n} = \frac{(2n)!}{n!}.$$
Most bontsuk szét a $(2n)!$ szorzatot a **páros** és a **páratlan** tényezők szorzatára:
$$(2n)! = \underbrace{(2 \cdot 4 \cdot 6 \cdots 2n)}_{n\text{ db páros tényező}} \cdot \underbrace{\big(1 \cdot 3 \cdot 5 \cdots (2n - 1)\big)}_{n\text{ db páratlan tényező}}.$$
Minden egyes páros tényezőből emeljünk ki egy $2$-est ($2k = 2 \cdot k$): mivel $n$ darab páros tényező van, összesen $2^n$ emelhető ki, a maradék pedig éppen $1 \cdot 2 \cdots n = n!$:
$$2 \cdot 4 \cdot 6 \cdots 2n = (2\cdot 1)(2\cdot 2)(2\cdot 3)\cdots(2\cdot n) = 2^n \cdot n!.$$
Helyettesítsük vissza ezt a $P_n = \frac{(2n)!}{n!}$ képletbe, és egyszerűsítsünk $n!$-sal:
$$P_n = \frac{2^n \cdot n! \cdot \big(1 \cdot 3 \cdot 5 \cdots (2n - 1)\big)}{n!} = 2^n \cdot \big(1 \cdot 3 \cdot 5 \cdots (2n - 1)\big).$$
Mivel $1 \cdot 3 \cdot 5 \cdots (2n - 1)$ egész szám, **$2^n \mid P_n$**! (Sőt, mivel ez a második tényező csupa páratlan szám szorzata, tehát páratlan, a $2$ prím kitevője $P_n$-ben **pontosan** $n$.) $\blacksquare$

**2. bizonyítás (teljes indukcióval $n \ge 1$-re):**
- **Alapeset ($n = 1$):** $P_1 = 2$, és $2^1 \mid 2$ igaz.
- **Indukciós lépés ($n \to n + 1$):** Tegyük fel, hogy $2^n \mid P_n$, azaz $P_n = 2^n \cdot k$ valamely $k \in \mathbb{Z}$-re. Vizsgáljuk meg $P_{n+1}$ és $P_n$ viszonyát:
  $$P_{n+1} = (n + 2)(n + 3)\cdots (2n)(2n + 1)(2n + 2) = \frac{P_n}{n + 1} \cdot (2n + 1) \cdot 2(n + 1) = 2(2n + 1) P_n.$$
  Behelyettesítve $P_n = 2^n \cdot k$-t:
  $$P_{n+1} = 2(2n + 1) \cdot 2^n k = 2^{n+1} \cdot (2n + 1)k,$$
  ami osztható $2^{n+1}$-nel. $\blacksquare$

::: elmelet
**Elméleti háttér — a $p$-adikus értékelés ($v_p$) és a Legendre-formula előképe.**

Az 1. bizonyítás valójában kiszámolja a $2$-es prímszám pontos kitevőjét ($v_2$) a $\frac{(2n)!}{n!}$ hányadosban: $v_2\big((2n)!\big) - v_2(n!) = n$.
Ugyanez a $v_2\left(\binom{2n}{n}\right)$ középső binomiális együtthatóban is felbukkan:
$$\binom{2n}{n} = \frac{(2n)!}{(n!)^2} = 2^n \cdot \frac{1 \cdot 3 \cdots (2n - 1)}{n!}.$$
Ebből látszik, hogy $\binom{2n}{n}$ $2$-es kitevője $n - v_2(n!)$ (amely a $n$ kettes számrendszerbeli $1$-eseinek száma, Kummer tétele szerint!).
:::

---

## 5. feladat

Legyenek $a$ és $b$ tetszőleges, egymástól különböző egész számok. Bizonyítsuk be, hogy minden $n \ge 1$ egész számra $a - b \mid a^n - b^n$.

**Megoldás.**

*(Megjegyzés: az $a \neq b$ feltétel biztosítja, hogy $a - b \neq 0$, így elkerüljük a $0$-val való osztás definíciós kérdését.)*

**1. bizonyítás (a nevezetes algebrai azonossággal):**
Tetszőleges $n \ge 1$ esetén igaz az alábbi azonosság:
$$a^n - b^n = (a - b)\left(a^{n-1} + a^{n-2}b + a^{n-3}b^2 + \dots + ab^{n-2} + b^{n-1}\right) = (a - b) \sum_{j=0}^{n-1} a^{n-1-j} b^j.$$
*Ellenőrzés a jobb oldal kibontásával (teleszkopikus összeg):*
$$\begin{aligned}
(a - b) \sum_{j=0}^{n-1} a^{n-1-j} b^j &= a \sum_{j=0}^{n-1} a^{n-1-j} b^j - b \sum_{j=0}^{n-1} a^{n-1-j} b^j \\
&= \sum_{j=0}^{n-1} a^{n-j} b^j - \sum_{j=0}^{n-1} a^{n-1-j} b^{j+1} \\
&= \left(a^n + \sum_{j=1}^{n-1} a^{n-j} b^j\right) - \left(\sum_{k=1}^{n-1} a^{n-k} b^k + b^n\right) = a^n - b^n,
\end{aligned}$$
ahol a második összegben a $k = j + 1$ indexeltolást végeztük el, így a két belső összeg tagról tagra kiejtette egymást.
Mivel $a, b \in \mathbb{Z}$, a második zárójelben álló $\sum_{j=0}^{n-1} a^{n-1-j} b^j$ kifejezés egész számok szorzatainak összege, tehát **egész szám**. Így $a^n - b^n$ az $(a - b)$ egész számszorosa, vagyis **$a - b \mid a^n - b^n$**. $\blacksquare$

**2. bizonyítás (teljes indukcióval $n \ge 1$-re):**
- *Alapeset ($n = 1$):* $a - b \mid a - b$ nyilvánvaló.
- *Indukciós lépés ($n \to n + 1$):* Tegyük fel, hogy $a - b \mid a^n - b^n$. Adjuk hozzá és vonjuk le az $a b^n$ (vagy $a^n b$) tagot:
  $$a^{n+1} - b^{n+1} = a^{n+1} - a b^n + a b^n - b^{n+1} = a(a^n - b^n) + b^n(a - b).$$
  A jobb oldal első tagja az indukciós feltevés miatt osztható $(a - b)$-vel, a második tag pedig nyilvánvalóan tartalmazza $(a - b)$-t, tehát $a - b \mid a^{n+1} - b^{n+1}$. $\blacksquare$

**3. bizonyítás (kongruenciával):**
Mivel $(a - b) \mid (a - b)$, fennáll $a \equiv b \pmod{a - b}$. Mivel a kongruencia tetszőleges pozitív egész hatványra emelhető, $a^n \equiv b^n \pmod{a - b}$, ami definíció szerint pontosan azt jelenti, hogy $a - b \mid a^n - b^n$. $\blacksquare$

::: elmelet
**Elméleti háttér — az $a^n - b^n$ azonosság szerepe az algebrában és számelméletben.**

1. **Polinomként:** A fenti azonosság $\mathbb{Z}[a, b]$-ben (tetszőleges kommutatív gyűrűben) teljesül, sőt $x = a$, $y = b$ esetén $x - y \mid x^n - y^n$. Ha egyváltozós polinomként $b$ helyére $c$-t írunk, az $(x - c) \mid (x^n - c^n)$ oszthatóság pontosan a **Bézout-tétel** (gyöktényező kiemelhetősége) alapja, hiszen egy $v(x) = \sum c_k x^k$ polinomra:
   $$v(x) - v(c) = \sum c_k (x^k - c^k),$$
   amelyben minden tag osztható $(x - c)$-vel!
2. **Számelméletben:** Speciálisan $a - b \mid v(a) - v(b)$ minden egész együtthatós $v \in \mathbb{Z}[x]$ polinomra (ld. a 3. feladatsor 15. feladatát), és $b = 1$-re $a - 1 \mid a^n - 1$.
:::

---

## 6. feladat

Ha $2^n - 1$ prímszám, akkor $n$ prímszám.

**Megoldás.**

*(Az állítás nyilvánvalóan $n \ge 1$ pozitív egészekre vonatkozik.)*
Használjunk **indirekt bizonyítást** (kontrapozíciót: ha $n$ nem prímszám, akkor $2^n - 1$ sem prímszám)!

1. **1. eset: $n = 1$.**
   Ekkor $2^1 - 1 = 1$, amely definíció szerint **nem prímszám**.
2. **2. eset: $n$ összetett szám.**
   Ekkor $n$ felírható $n = r \cdot s$ szorzatként, ahol $r, s \in \mathbb{Z}$ és $1 < r < n$, $1 < s < n$ (tehát $r \ge 2$ és $s \ge 2$).
   Írjuk át a $2^n - 1$ számot a hatványozás azonosságával, majd alkalmazzuk az 5. feladatban bizonyított $a - b \mid a^s - b^s$ tételt az $a = 2^r$, $b = 1$ választással:
   $$2^n - 1 = 2^{rs} - 1 = (2^r)^s - 1^s = (2^r - 1)\left((2^r)^{s-1} + (2^r)^{s-2} + \dots + 2^r + 1\right).$$
   Ellenőrizzük, hogy ez valódi (nemtriviális) szorzatfelbontás-e:
   - Mivel $r \ge 2$, az első tényező $2^r - 1 \ge 2^2 - 1 = 3 > 1$.
   - Mivel $r < n$, azért $2^r - 1 < 2^n - 1$.
   (Ugyanígy a második tényező is szigorúan nagyobb $1$-nél, hiszen $s \ge 2 \implies 2^r + \dots + 1 \ge 2^2 + 1 = 5 > 1$.)
   Tehát $2^n - 1$ osztható a nála kisebb, $1$-nél nagyobb $2^r - 1$ egész számmal, vagyis **$2^n - 1$ összetett szám**.

Összefoglalva: ha $n$ nem prím, akkor $2^n - 1$ sem prím. Így ha $2^n - 1$ prímszám, akkor $n$ szükségszerűen prímszám! $\blacksquare$

*(Fontos megjegyzés: az állítás **megfordítása nem igaz**! Például $n = 11$ prímszám, mégis $2^{11} - 1 = 2047 = 23 \cdot 89$ összetett!)*

::: elmelet
**Elméleti háttér — Mersenne-prímek és tökéletes számok.**

1. Az $M_n = 2^n - 1$ alakú számokat **Mersenne-számoknak**, a köztük lévő prímeket **Mersenne-prímeknek** nevezzük (pl. $M_2 = 3$, $M_3 = 7$, $M_5 = 31$, $M_7 = 127$, $M_{13} = 8191$). Mivel a fenti tétel szerint csak prímszám kitevő esetén lehet prím $M_n$, elég csak az $M_p = 2^p - 1$ számokat vizsgálni.
2. **Kapcsolat a tökéletes számokkal (Eukleidész–Euler-tétel):** Egy pozitív egész szám *tökéletes*, ha valódi pozitív osztóinak összege egyenlő önmagával (azaz $\sigma(N) = 2N$). Az Eukleidész–Euler-tétel szerint egy **páros** $N$ szám pontosan akkor tökéletes, ha $N = 2^{p-1}(2^p - 1)$ alakú, ahol $2^p - 1$ Mersenne-prím! (Pl. $6 = 2^1 \cdot 3$, $28 = 2^2 \cdot 7$, $496 = 2^4 \cdot 31$.)
3. Máig nyitott kérdés, hogy végtelen sok Mersenne-prím létezik-e. (A valaha ismert legnagyobb konkrét prímszámok szinte mind Mersenne-prímek, mert létezik egy gyors, $O(p^3)$ idejű teszt rájuk, a Lucas–Lehmer-teszt.)
:::

---

## 7. feladat

Ha $2^n + 1$ prímszám, akkor $n$ kettőhatvány.

**Megoldás.**

*(Az állítás $n \ge 1$ pozitív egészekre vonatkozik: $n = 1 = 2^0$ esetén $2^1 + 1 = 3$ prím. Megjegyezzük, hogy $n = 0$-ra $2^0 + 1 = 2$ szintén prím, bár $0$ nem kettőhatvány.)*

Bizonyítsunk ismét **kontrapozícióval**: tegyük fel, hogy $n \ge 1$ **nem** kettőhatvány, és mutassuk meg, hogy ekkor $2^n + 1$ összetett!

1. Ha $n \ge 1$ nem $2$-hatvány, akkor a számelmélet alaptétele szerint $n$ prímtényezős felbontásában szerepel legalább egy **páratlan prímosztó** (vagyis $n = 2^a \cdot m$, ahol $a \ge 0$ és $m \ge 3$ **páratlan** egész szám).
2. Írjuk fel $n$-t $n = m \cdot k$ alakban, ahol $k = 2^a \ge 1$ és $m \ge 3$ páratlan! Ekkor:
   $$2^n + 1 = 2^{mk} + 1 = (2^k)^m + 1^m.$$
3. Mivel $m$ **páratlan**, ezért $(-1)^m = -1$, így az 5. feladat $x^m - y^m$ azonosságába $x = 2^k$ és $y = -1$-et helyettesítve:
   $$(2^k)^m + 1 = (2^k)^m - (-1)^m = (2^k + 1)\left((2^k)^{m-1} - (2^k)^{m-2} + \dots - 2^k + 1\right).$$
4. Ellenőrizzük, hogy $2^k + 1$ valódi osztó-e:
   - Mivel $k \ge 1$, azért $2^k + 1 \ge 2^1 + 1 = 3 > 1$.
   - Mivel $m \ge 3$, azért $k < mk = n$, így $2^k + 1 < 2^n + 1$.

Tehát $2^n + 1$ rendelkezik egy valódi pozitív osztóval, vagyis **összetett szám**!
Következésképpen, ha $2^n + 1$ prímszám ($n \ge 1$), akkor $n$-nek nem lehet $1$-nél nagyobb páratlan osztója, azaz $n$ csak kettőhatvány ($n = 2^a$) lehet. $\blacksquare$

::: elmelet
**Elméleti háttér — Fermat-számok, Euler ellenpéldája és a szabályos sokszögek szerkeszthetősége.**

1. Az $F_k = 2^{2^k} + 1$ ($k \ge 0$) számokat **Fermat-számoknak** nevezzük. Fermat sejtése az volt, hogy minden $F_k$ prím, hiszen:
   $$F_0 = 3,\quad F_1 = 5,\quad F_2 = 17,\quad F_3 = 257,\quad F_4 = 65537$$
   mind prímszámok! Azonban közel száz évvel később **Euler** megmutatta, hogy már az $F_5$ sem prím:
   $$F_5 = 2^{32} + 1 = 4\,294\,967\,297 = 641 \cdot 6\,700\,417.$$
   Azóta rengeteg $F_k$-ról derült ki, hogy összetett, és ma is az a sejtés, hogy $F_0, \dots, F_4$-en kívül nincs több Fermat-prím.
2. **Kapcsolat a geometriával (Gauss–Wantzel-tétel):** Egy szabályos $N$-szög pontosan akkor szerkeszthető meg körzővel és vonalzóval, ha $N = 2^r p_1 p_2 \cdots p_s$ alakú, ahol $p_1, \dots, p_s$ páronként különböző **Fermat-prímek**!
:::

---

## 8. feladat

Legyenek $f, g, h \in \mathbb{R}[x]$ tetszőleges valós együtthatós polinomok. Bizonyítsuk az oszthatóság azonosságait:

(1) Minden $f$-re $f \mid f$ (*reflexivitás*).

(2) Ha $f \mid g$ és $g \mid h$, akkor $f \mid h$ (*tranzitivitás*).

(3) Ha $f \mid g$ és $f \mid h$, akkor $f \mid g + h$.

(4) Ha $f \mid g$, akkor $f \mid kg$, sőt $kf \mid kg$ minden $k$ valós polinomra. Megfordítva, ha $k \neq 0$ (azaz $k$ nem a nullpolinom), akkor $kf \mid kg$-ből $f \mid g$ következik.

**Megoldás.**

Emlékezzünk az oszthatóság definíciójára az $\mathbb{R}[x]$ polinomgyűrűben: két $u, v \in \mathbb{R}[x]$ polinomra $u \mid v$ pontosan akkor teljesül, ha létezik olyan $q \in \mathbb{R}[x]$ polinom, amelyre $v = u \cdot q$.

**(1) Reflexivitás ($f \mid f$):**
Az $\mathbb{R}[x]$ gyűrű egységeleme a $1$ konstans polinom ($1 \in \mathbb{R}[x]$). Mivel $f = f \cdot 1$, a definíció szerint (választva $q = 1$-et) teljesül, hogy $f \mid f$. *(Ez a nullpolinomra is igaz: $0 = 0 \cdot 1$, tehát $0 \mid 0$.)*

**(2) Tranzitivitás ($f \mid g$ és $g \mid h \implies f \mid h$):**
A feltételek miatt léteznek olyan $u, v \in \mathbb{R}[x]$ polinomok, amelyekre:
$$g = f \cdot u \qquad \text{és} \qquad h = g \cdot v.$$
Helyettesítsük be $g$-t a második egyenletbe, és használjuk a polinomszorzás asszociativitását:
$$h = (f \cdot u) \cdot v = f \cdot (u \cdot v).$$
Mivel $\mathbb{R}[x]$ zárt a szorzásra, $q = uv \in \mathbb{R}[x]$, így $f \mid h$.

**(3) Összegre való zártság ($f \mid g$ és $f \mid h \implies f \mid g + h$):**
A feltételek miatt léteznek olyan $u, v \in \mathbb{R}[x]$ polinomok, amelyekre:
$$g = f \cdot u \qquad \text{és} \qquad h = f \cdot v.$$
Adjuk össze a két egyenletet, és használjuk a disztributivitást:
$$g + h = fu + fv = f(u + v).$$
Mivel $u + v \in \mathbb{R}[x]$, ezért $f \mid g + h$.

**(4) Szorzás és egyszerűsítés:**
- **Első irány ($f \mid g \implies f \mid kg$ és $kf \mid kg$):**
  Mivel $f \mid g$, létezik $u \in \mathbb{R}[x]$, hogy $g = fu$. Szorozzuk meg mindkét oldalt a tetszőleges $k \in \mathbb{R}[x]$ polinommal, és használjuk az $\mathbb{R}[x]$ szorzásának asszociativitását és kommutativitását:
  $$kg = k(fu) = f(ku) \implies f \mid kg,$$
  $$kg = k(fu) = (kf)u \implies kf \mid kg.$$
- **Megfordítás ($k \neq 0$ és $kf \mid kg \implies f \mid g$):**
  Mivel $kf \mid kg$, létezik $u \in \mathbb{R}[x]$, hogy $kg = (kf)u = k(fu)$.
  Rendezzük egy oldalra és emeljük ki $k$-t:
  $$k(g - fu) = 0.$$
  Mivel az $\mathbb{R}[x]$ polinomgyűrű **nullosztómentes** (két nem nulla polinom szorzatának foka $\deg(AB) = \deg A + \deg B \ge 0$, tehát nem lehet a nullpolinom!), és feltételünk szerint $k \neq 0$ (nem a nullpolinom), a másik tényező szükségszerűen a nullpolinom:
  $$g - fu = 0 \implies g = fu.$$
  Tehát $f \mid g$. $\blacksquare$

::: elmelet
**Elméleti háttér — az oszthatóság előrendezési relációja és a nullosztómentesség szerepe.**

1. Az (1)–(3) tulajdonságok bármely kommutatív, egységelemes gyűrűben igazak, a (4) megfordításához azonban **szükség van a nullosztómentességre** (azaz arra, hogy a gyűrű **integritási tartomány** legyen)!
   *Ellenpélda nullosztós gyűrűben:* A $\mathbb{Z}_6$ gyűrűben $k = 2 \neq 0$, $f = 1$, $g = 4$ esetén $kf = 2$ és $kg = 8 \equiv 2 \pmod 6$, tehát $kf \mid kg$ teljesül ($2 = 2 \cdot 1$), mégis $\mathbb{Z}_6$ felett semmi nem akadályozná, ha pl. $k=2, f=3, g=1$: itt $2\cdot 3 \equiv 0$, $2\cdot 1 = 2$, az nem jó, de pl. $k=2, f=0, g=3$: $kf = 0 \mid 2\cdot 3 = 0 = kg$, holott $0 \nmid 3$! (A nem-nulla elemre példa: $\mathbb{Z}_6$-ban $2\cdot 2 = 4 \mid 2\cdot 5 = 4$, mégsem igaz, hogy $2 \mid 5$ lenne $\mathbb{Z}_6$-ban, mert $2\cdot x$ mindig páros, $5$ páratlan!)
2. Az $\mathbb{R}[x]$ gyűrűben (mivel $\mathbb{R}$ test, tehát nullosztómentes) két nem nulla polinom fokszámára $\deg(AB) = \deg A + \deg B$, így $AB = 0 \implies A = 0$ vagy $B = 0$.
:::

---

## 9. feladat

Igazoljuk, hogy végtelen sok $4k - 1$, illetve $6k - 1$ alakú prímszám van.

**Megoldás.**

Mindkét állítást **indirekt módon**, Eukleidész bizonyításának módosított változatával igazoljuk.

### 1. Végtelen sok $4k - 1$ (azaz $4k + 3$) alakú prímszám van

Tegyük fel indirekt módon, hogy csak **véges sok** $4k - 1$ alakú prímszám létezik; soroljuk fel mindet:
$$p_1 = 3,\; p_2 = 7,\; p_3 = 11,\; \dots,\; p_r.$$
*(Legalább egy van köztük, pl. a $3 = 4 \cdot 1 - 1$, tehát $r \ge 1$.)*

Képezzük a következő $N$ egész számot:
$$N = 4 \cdot p_1 p_2 \cdots p_r - 1.$$

Vizsgáljuk meg az $N$ szám tulajdonságait:
1. **Nagysága:** Mivel $r \ge 1$ és $p_1 = 3$, ezért $N \ge 4 \cdot 3 - 1 = 11 > 1$, így $N$-nek a számelmélet alaptétele szerint van prímfelbontása.
2. **Maradéka modulo $4$:** $N = 4(p_1 \cdots p_r - 1) + 3$, vagyis $N \equiv 3 \equiv -1 \pmod 4$. Speciálisan $N$ **páratlan**, tehát $2 \nmid N$.
3. **Prímtényezői modulo $4$:** Mivel $2 \nmid N$, az $N$ minden $q$ prímosztója páratlan, így $q \equiv 1 \pmod 4$ vagy $q \equiv 3 \pmod 4$.
   Állítjuk, hogy $N$-nek **van** legalább egy $q \equiv 3 \pmod 4$ (azaz $4k - 1$ alakú) prímosztója!
   Valóban: ha $N = q_1 q_2 \cdots q_s$ prímfelbontásában minden tényező $q_j \equiv 1 \pmod 4$ volna, akkor szorzatukra is:
   $$N = q_1 q_2 \cdots q_s \equiv 1 \cdot 1 \cdots 1 = 1 \pmod 4$$
   teljesülne, ami ellentmond annak, hogy $N \equiv 3 \pmod 4$!
4. **Ellentmondás:** Legyen $q$ az $N$ egy $4k - 1$ alakú prímosztója. Mivel feltételeztük, hogy $p_1, \dots, p_r$ az *összes* ilyen prím, szükségszerűen $q = p_i$ valamely $i \in \{1, \dots, r\}$-re.
   Ekkor azonban $p_i \mid N$ és $p_i \mid 4p_1 \cdots p_r$ is igaz, ezért a különbségüket is osztja:
   $$p_i \mid 4p_1 \cdots p_r - N = 1,$$
   ami lehetetlen, hiszen $p_i \ge 3$.

Ez az ellentmondás bizonyítja, hogy **végtelen sok $4k - 1$ alakú prímszám van**. $\blacksquare$

---

### 2. Végtelen sok $6k - 1$ (azaz $6k + 5$) alakú prímszám van

Tegyük fel indirekt módon, hogy csak **véges sok** $6k - 1$ alakú prímszám létezik: $p_1 = 5, p_2 = 11, \dots, p_r$ ($r \ge 1$).
Képezzük a következő számot:
$$N = 6 \cdot p_1 p_2 \cdots p_r - 1.$$

1. **Nagysága és maradéka modulo $6$:** $N \ge 6 \cdot 5 - 1 = 29 > 1$, és $N \equiv -1 \equiv 5 \pmod 6$.
2. **Prímtényezői modulo $6$:** Mivel $N = 6(p_1 \cdots p_r) - 1$, nyilván $(N, 6) = 1$, tehát sem a $2$, sem a $3$ nem osztja $N$-et. Minden $2$-től és $3$-tól különböző prímszám $6$-tal osztva csak $1$ vagy $5$ ($-1$) maradékot adhat (mert a $0, 2, 4$ párosak, a $3$ pedig $3$-mal osztható).
   Ha $N$ minden prímosztója $6k + 1$ alakú lenne ($q_j \equiv 1 \pmod 6$), akkor a szorzatuk is $N \equiv 1 \pmod 6$ lenne, ami ellentmond az $N \equiv 5 \pmod 6$ ténynek!
3. **Ellentmondás:** Tehát $N$-nek van legalább egy $q \equiv 5 \equiv -1 \pmod 6$ (azaz $6k - 1$ alakú) prímosztója. A feltevés szerint $q = p_i$ valamely $i$-re, amiből $p_i \mid 6p_1 \cdots p_r - N = 1$, lehetetlen.

Tehát **végtelen sok $6k - 1$ alakú prímszám is van**. $\blacksquare$

::: elmelet
**Elméleti háttér — miért működik az Eukleidész-trükk $4k - 1$-re, és miért NEM működik közvetlenül $4k + 1$-re?**

1. **A zárt részcsoport szerepe:** A szorzásra zárt $\equiv 1 \pmod m$ maradékosztály az oka annak, hogy egy $\not\equiv 1 \pmod m$ (és $m$-hez relatív prím) számnak kötelezően van legalább egy $\not\equiv 1 \pmod m$ prímosztója! Mivel mod $4$-ben és mod $6$-ban csak két redukált maradékosztály van ($\pm 1$), ez a „nem $1$” osztály éppen a $-1$ maradékosztály!
2. **Mi a helyzet a $4k + 1$ prímekkel?** Ha itt $4p_1\cdots p_r + 1$-et vennénk, ez $\equiv 1 \pmod 4$, de két $4k - 1$ alakú prím szorzata is $\equiv (-1)(-1) = +1 \pmod 4$! Így az Eukleidész-trükk közvetlenül nem zárja ki, hogy a szorzat két $4k - 1$-es prím szorzata legyen. ($4k + 1$-re $(2p_1\cdots p_r)^2 + 1$ kell, ahol az $x^2 \equiv -1 \pmod q$ feltétel kizárja a $4k - 1$ prímosztókat, ld. a 6. feladatsor 9. feladatát!)
3. **Dirichlet tétele:** Általánosan (1837), ha $\operatorname{lnko}(a, m) = 1$, akkor az $mk + a$ számtani sorozatban mindig **végtelen sok** prímszám található.
:::

---

## 10. feladat

Határozzuk meg az $x$ és $y$ számjegyeket úgy, hogy teljesüljön az alábbi oszthatóság (adjuk meg az összes lehetséges megoldást):

(1) $72 \mid \overline{4x57y}$

(2) $45 \mid \overline{51x2y}$

(3) $99 \mid \overline{8x34y2}$.

**Megoldás.**

Mindhárom feladatban az osztót két **relatív prím** tényezőre bontjuk ($m = m_1 m_2$, ahol $(m_1, m_2) = 1$), mert ekkor $m \mid N \iff m_1 \mid N$ és $m_2 \mid N$. Az $x, y \in \{0, 1, \dots, 9\}$ számjegyek.

### (1) $72 \mid \overline{4x57y}$

Bontsuk fel: $72 = 8 \cdot 9$, és $(8, 9) = 1$.

1. **Oszthatóság $8$-cal:** Mivel $1000$ osztható $8$-cal ($1000 = 8 \cdot 125$), egy szám pontosan akkor osztható $8$-cal, ha az utolsó három jegyéből álló szám ($\overline{57y}$) osztható $8$-cal:
   $$\overline{57y} = 570 + y = 8 \cdot 71 + 2 + y \equiv 2 + y \pmod 8.$$
   Mivel $0 \le y \le 9$, a $8 \mid 2 + y$ feltételből egyetlen számjegy adódik: **$y = 6$** (ellenőrzés: $576 = 8 \cdot 72$).
2. **Oszthatóság $9$-cel:** A számjegyek összege osztható kell legyen $9$-cel:
   $$4 + x + 5 + 7 + 6 = 22 + x \equiv 4 + x \equiv 0 \pmod 9.$$
   Mivel $0 \le x \le 9$, innen egyetlen érték lehetséges: **$x = 5$** ($22 + 5 = 27$).

*Ellenőrzés:* $45576 = 72 \cdot 633$.
**Egyetlen megoldás:** **$x = 5,\; y = 6$** (a szám **$45576$**).

---

### (2) $45 \mid \overline{51x2y}$

Bontsuk fel: $45 = 5 \cdot 9$, és $(5, 9) = 1$.

1. **Oszthatóság $5$-tel:** Az utolsó jegy $0$ vagy $5$ lehet, tehát **$y \in \{0, 5\}$**.
2. **Oszthatóság $9$-cel:** A számjegyek összege $5 + 1 + x + 2 + y = 8 + x + y$ osztható kell legyen $9$-cel. Vizsgáljuk meg a két esetet:
   - **Ha $y = 0$:** $8 + x \equiv 0 \pmod 9$. Mivel $0 \le x \le 9$, az egyetlen megoldás **$x = 1$** ($8 + 1 = 9$). A szám: $51120$ ($= 45 \cdot 1136$).
   - **Ha $y = 5$:** $8 + x + 5 = 13 + x \equiv 0 \pmod 9$. Mivel $0 \le x \le 9$, az egyetlen megoldás **$x = 5$** ($13 + 5 = 18$). A szám: $51525$ ($= 45 \cdot 1145$).

**Két megoldás van:** **$(x, y) = (1, 0)$** ($51120$) és **$(x, y) = (5, 5)$** ($51525$).

---

### (3) $99 \mid \overline{8x34y2}$

Bontsuk fel: $99 = 9 \cdot 11$, és $(9, 11) = 1$.

1. **Oszthatóság $9$-cel:** A jegyek összege:
   $$8 + x + 3 + 4 + y + 2 = 17 + x + y.$$
   Mivel $0 \le x + y \le 18$, ezért $17 \le 17 + x + y \le 35$. Ebben az intervallumban a $9$ többszörösei a $18$ és a $27$, így:
   $$x + y \in \{1, 10\}.$$
2. **Oszthatóság $11$-gyel:** Jobbról balra haladva a váltakozó előjelű jegyösszeg ($10^k \equiv (-1)^k \pmod{11}$):
   $$2 - y + 4 - 3 + x - 8 = x - y - 5.$$
   Mivel $-9 \le x - y \le 9$, ezért $-14 \le x - y - 5 \le 4$. Ebben az intervallumban a $11$ többszörösei a $-11$ és a $0$, tehát:
   $$x - y - 5 \in \{-11, 0\} \iff x - y \in \{-6, 5\}.$$
3. **A két feltétel egyeztetése (paritási szűrővel!):**
   Vegyük észre, hogy $(x + y) + (x - y) = 2x$ mindig **páros**, ezért $x + y$ és $x - y$ **azonos paritású** kell legyen!
   - Ha $x + y = 1$ (páratlan): csak a páratlan $x - y = 5$ jöhet szóba. Összeadva: $2x = 6 \implies x = 3$, de akkor $y = 1 - 3 = -2 < 0$, nem számjegy!
   - Ha $x + y = 10$ (páros): csak a páros $x - y = -6$ jöhet szóba. Összeadva: $2x = 4 \implies x = 2$, és $y = 10 - 2 = 8$. Mindkettő érvényes számjegy ($0 \le 2, 8 \le 9$)!

*(Gyors ellenőrzés a 99-es kétjegyű-blokkos szabállyal, mivel $100 \equiv 1 \pmod{99}$: $\overline{8x} + \overline{34} + \overline{y2} = 82 + 34 + 82 = 198 = 2 \cdot 99$. És $823482 = 99 \cdot 8318$.)*

**Egyetlen megoldás:** **$x = 2,\; y = 8$** (a szám **$823482$**).

::: elmelet
**Elméleti háttér — az oszthatósági szabályok származtatása kongruenciával.**

Minden tízes számrendszerbeli oszthatósági szabály a $N = \sum_{k=0}^r d_k 10^k$ alak modulo $m$ vizsgálatából adódik:
1. **$2^a$ és $5^a$:** $10^a = 2^a 5^a \equiv 0 \pmod{2^a}$, így az $a$-adik hatvány feletti helyiértékek eltűnnek modulo $2^a$ (vagy $5^a$) — elég az utolsó $a$ jegyet nézni.
2. **$3$ és $9$:** $10 \equiv 1 \pmod 9 \implies 10^k \equiv 1 \pmod 9$, így $N \equiv \sum d_k \pmod 9$ (és mod $3$).
3. **$11$:** $10 \equiv -1 \pmod{11} \implies 10^k \equiv (-1)^k \pmod{11}$, így $N \equiv d_0 - d_1 + d_2 - d_3 + \dots \pmod{11}$.
4. **Miért kell $(m_1, m_2) = 1$?** Ha $m_1 \mid N$ és $m_2 \mid N$, akkor $\operatorname{lkkt}(m_1, m_2) \mid N$. Csak relatív prím tényezőknél igaz, hogy $\operatorname{lkkt}(m_1, m_2) = m_1 m_2$! (Például $6 \mid N$ és $4 \mid N$-ből csak $12 \mid N$ következik, nem $24 \mid N$!)
:::

---

## 11. feladat

Egy hatjegyű szám alakja $\overline{abcabc}$ (ahol $a \neq 0$). Mutassuk meg, hogy ez a szám mindig osztható 7-tel, 11-gyel és 13-mal is, függetlenül a számjegyek konkrét értékétől.

**Megoldás.**

Írjuk fel az $\overline{abcabc}$ hatjegyű számot helyiértékes alakban úgy, hogy különválasztjuk az első három és az utolsó három számjegyet alkotó $\overline{abc} = 100a + 10b + c$ háromjegyű számot:
$$\begin{aligned}
\overline{abcabc} &= 100\,000a + 10\,000b + 1\,000c + 100a + 10b + c \\
&= 1000(100a + 10b + c) + (100a + 10b + c) \\
&= 1000 \cdot \overline{abc} + 1 \cdot \overline{abc} \\
&= 1001 \cdot \overline{abc}.
\end{aligned}$$
Most bontsuk prímtényezőkre az $1001$ számot:
$$1001 = 7 \cdot 143 = 7 \cdot 11 \cdot 13.$$
Behelyettesítve:
$$\overline{abcabc} = 7 \cdot 11 \cdot 13 \cdot \overline{abc}.$$
Mivel $\overline{abc}$ egész szám, az $\overline{abcabc}$ szám mindig többszöröse $7$-nek, $11$-nek és $13$-nak is (sőt, az $1001$-nek is!), függetlenül az $a, b, c$ számjegyek értékétől. $\blacksquare$

::: elmelet
**Elméleti háttér — az $1001$ bűvös felbontása és a hármas blokkok oszthatósági szabálya.**

1. Mivel $1000 = 1001 - 1 \equiv -1 \pmod{7, 11, 13}$, minden $1000^k$ hatványra $1000^k \equiv (-1)^k \pmod{1001}$ teljesül!
2. **Általános oszthatósági szabály $7$-re, $11$-re és $13$-ra egyszerre:** Egy tetszőleges többjegyű számot hátulról hármas blokkokra vágva ($N = B_0 + 1000 B_1 + 1000^2 B_2 + \dots$),
   $$N \equiv B_0 - B_1 + B_2 - B_3 + \dots \pmod{1001}.$$
   Tehát egy szám pontosan akkor osztható $7$-tel (ill. $11$-gyel vagy $13$-mal), ha a hármas blokkjainak váltakozó előjelű összege osztható $7$-tel (ill. $11$-gyel vagy $13$-mal)! Az $\overline{abcabc}$ számban $B_0 = B_1 = \overline{abc}$, így a különbség $B_0 - B_1 = 0$, ami mindhárom számmal osztható.
:::

---

## 12. feladat

Egy sokszög átlóinak száma prímszám. Hány oldalú a sokszög?

**Megoldás.**

Egy $n$ oldalú (konvex, ill. egyszerű) sokszög $n$ darab csúcsa közül bármelyik kettőt összekötve összesen $\binom{n}{2} = \frac{n(n-1)}{2}$ szakaszt kapunk; ebből $n$ darab a sokszög oldala, a többi átló. Így az átlók száma:
$$d(n) = \frac{n(n - 1)}{2} - n = \frac{n(n - 3)}{2} \qquad (n \ge 3).$$
*(Ellenőrzés kis értékekre: $n = 3$-ra $0$ átló — nem prím; tehát $n \ge 4$.)*

A feladat feltétele szerint ez egy $p$ prímszám:
$$\frac{n(n - 3)}{2} = p \iff n(n - 3) = 2p.$$

Vizsgáljuk meg $n$ paritása szerint a két esetet (mivel az egyik tényező páros, vagy $n$, vagy $n - 3$ páratlan és a másik páros):

1. **1. eset: $n$ páros** ($n = 2k$, ahol $k \ge 2$, mert $n \ge 4$).
   Osszuk el az egyenletet $2$-vel:
   $$\frac{n}{2} \cdot (n - 3) = p.$$
   Itt két pozitív egész szám szorzata egyenlő a $p$ prímszámmal ($\frac{n}{2} = k \ge 2$ és $n - 3 \ge 1$). Mivel a $p$ prímszámnak csak az $1$ és a $p$ a pozitív osztója, az egyik tényező szükségszerűen $1$!
   Mivel $\frac{n}{2} \ge 2 > 1$, csak a második tényező lehet $1$:
   $$n - 3 = 1 \implies \mathbf{n = 4}.$$
   *Ellenőrzés:* A négyszög átlóinak száma $\frac{4 \cdot 1}{2} = 2$, ami prímszám! ✓

2. **2. eset: $n$ páratlan** ($n \ge 5$, mert $n \ge 4$).
   Ekkor $n - 3$ páros, így $\frac{n - 3}{2} \ge 1$ egész szám, és az egyenlet:
   $$n \cdot \frac{n - 3}{2} = p.$$
   Ismét két pozitív egész szorzata a $p$ prím. Mivel $n \ge 5 > 1$, csak a másik tényező lehet $1$:
   $$\frac{n - 3}{2} = 1 \implies n - 3 = 2 \implies \mathbf{n = 5}.$$
   *Ellenőrzés:* Az ötszög átlóinak száma $\frac{5 \cdot 2}{2} = 5$, ami prímszám! ✓

**A sokszög csak négyszög ($n = 4$) vagy ötszög ($n = 5$) lehet.**

::: elmelet
**Elméleti háttér — miért olyan ritka, hogy egy négyzetes polinom prímszámot adjon?**

Ha egy $Q(n)$ egész vagy fél-egész együtthatós polinom felírható két nemkonstans polinomiális tényező szorzataként (mint itt $\frac{n(n-3)}{2}$), akkor a prímszám definíciója miatt egyetlen értékben lehet prím: pontosan ott, ahol a kisebbik tényező $\pm 1$-et vesz fel (és a nagyobbik prím)!
Ezért az olyan diofantoszi egyenletek, mint a $P(n) = p$, azonnal megoldhatók, ha $P(n)$ felbontható szorzattá! (Ezt látjuk a 13. és 14. feladatban is!)
:::

---

## 13. feladat

Határozzuk meg azokat a pozitív egész $n$ számokat, amelyekre az $n^4 + n^2 + 1$ kifejezés prímszám.

**Megoldás.**

Első ránézésre $n^4 + n^2 + 1$ nem tűnik felbonthatónak, de **teljes négyzetté kiegészítéssel** (a Sophie Germain-azonosság módszerével) két négyzet különbségére hozható! Adjunk hozzá és vonjunk ki $n^2$-et:
$$\begin{aligned}
n^4 + n^2 + 1 &= (n^4 + 2n^2 + 1) - n^2 \\
&= (n^2 + 1)^2 - n^2 \\
&= \big((n^2 + 1) - n\big)\big((n^2 + 1) + n\big) \\
&= (n^2 - n + 1)(n^2 + n + 1).
\end{aligned}$$

Vizsgáljuk meg a két tényezőt $n \in \mathbb{N}^+$ ($n \ge 1$) esetén:
- Mindkét tényező pozitív egész: $n^2 - n + 1 = n(n - 1) + 1 \ge 1$, és $n^2 + n + 1 \ge 1 + 1 + 1 = 3$.
- Továbbá $n \ge 1$ miatt $n^2 - n + 1 < n^2 + n + 1$.

Ahhoz, hogy két pozitív egész szorzata prímszám legyen, a kisebbik tényezőnek szükségképpen $1$-nek kell lennie:
$$n^2 - n + 1 = 1 \iff n^2 - n = 0 \iff n(n - 1) = 0.$$
Mivel $n \ge 1$ pozitív egész, csak az **$n = 1$** jöhet szóba!
- *Ellenőrzés ($n = 1$):* $1^4 + 1^2 + 1 = 3$, amely valóban prímszám! ✓
- Ha $n \ge 2$, akkor $n^2 - n + 1 \ge 3$ és $n^2 + n + 1 \ge 7$, tehát a szorzat két $1$-nél nagyobb szám szorzata, vagyis összetett.

**Egyetlen ilyen pozitív egész van: $n = 1$.**

::: elmelet
**Elméleti háttér — szorzattá bontás „középső tag igazításával” és a Sophie Germain-azonosság.**

1. **A trükk mechanizmusa:** A $x^4 + ax^2 + b^2$ alakú páros kitevős kifejezéseknél kiegészítjük $(x^2 + b)^2 = x^4 + 2bx^2 + b^2$-re:
   $$x^4 + ax^2 + b^2 = (x^2 + b)^2 - (2b - a)x^2.$$
   Ha $2b - a$ négyzetszám (itt $b = 1, a = 1 \implies 2b - a = 1 = 1^2$), azonnal két négyzet különbsége adódik!
2. **Híres rokona — a Sophie Germain-azonosság:** Az $a^4 + 4b^4$ kifejezés hasonlóan bontódik fel $(a^2 + 2b^2)^2 - (2ab)^2 = (a^2 - 2ab + 2b^2)(a^2 + 2ab + 2b^2)$ alakra (ezért $n^4 + 4$ csak $n = 1$-re prím!).
3. **Polinomként $\mathbb{C}$ fölött:** Az $x^4 + x^2 + 1 = \frac{x^6 - 1}{x^2 - 1} = \Phi_3(x)\Phi_6(x)$ a harmadik és hatodik körosztási polinom szorzata ($\Phi_3(x) = x^2 + x + 1$, $\Phi_6(x) = x^2 - x + 1$)!
:::

---

## 14. feladat

Melyek azok a $p$ prímszámok, amelyek felírhatók $p = n^3 - 1$ alakban, ahol $n$ egy természetes szám?

**Megoldás.**

Az $n^3 - 1$ kifejezés az 5. feladat azonossága szerint szorzattá bontható:
$$n^3 - 1 = (n - 1)(n^2 + n + 1).$$

Vizsgáljuk meg $n \in \mathbb{N}$ értékeit ($n = 0, 1, 2, \dots$):
- Ha $n = 0$: $0^3 - 1 = -1$ (nem prímszám).
- Ha $n = 1$: $1^3 - 1 = 0$ (nem prímszám).
- Ha $n \ge 2$: mindkét tényező pozitív egész, és:
  $$n - 1 \ge 1, \qquad n^2 + n + 1 \ge 2^2 + 2 + 1 = 7 > 1.$$
  Mivel két pozitív egész szorzata csak úgy lehet $p$ prímszám, ha a kisebbik tényező $1$, ezért szükségképpen:
  $$n - 1 = 1 \implies n = 2.$$
  Ekkor $p = 2^3 - 1 = 7$, amely valóban prímszám! ✓

*(Ha $n \ge 3$, akkor $n - 1 \ge 2$ és $n^2 + n + 1 \ge 13$, így $n^3 - 1$ összetett.)*

**Egyetlen ilyen prímszám létezik: $p = 7$** (amely $n = 2$-re adódik).

::: elmelet
**Elméleti háttér — az $n^k - 1$ alakú prímek.**

Általánosan, ha $p = n^k - 1$ prímszám ($k \ge 2$, $n \in \mathbb{N}$), akkor $n - 1 \mid n^k - 1$ miatt vagy $n - 1 = 1$ (azaz $n = 2$, és akkor Mersenne-prímet kapunk: $p = 2^k - 1$), vagy $n - 1 = p$, de $n \ge 2$ esetén $n^k - 1 > n - 1$ minden $k \ge 2$-re! Tehát $k \ge 2$-re az $n^k - 1$ alakú prímek **kizárólag** a $2^k - 1$ Mersenne-prímek lehetnek!
:::

---

## 15. feladat

Adjuk meg az összes olyan $n$ természetes számot, amelyre az $n^2 + 5n + 13$ kifejezés egy egész szám négyzete.

**Megoldás.**

Jelölje $E(n) = n^2 + 5n + 13$, ahol $n \in \mathbb{N}$ ($n \ge 0$). Két klasszikus módszert is mutatunk: a szomszédos négyzetszámok közé szorítást és a szorzattá bontást!

**1. módszer (szomszédos négyzetszámok közé szorítással):**
Vegyük észre, hogy $(n + 2)^2 = n^2 + 4n + 4$ és $(n + 3)^2 = n^2 + 6n + 9$ nagyon közel állnak $E(n) = n^2 + 5n + 13$-hoz! Hasonlítsuk össze $E(n)$-t $(n + 2)^2$-tel, $(n + 3)^2$-tel és $(n + 4)^2$-tel:
$$\begin{aligned}
E(n) - (n + 2)^2 &= (n^2 + 5n + 13) - (n^2 + 4n + 4) = n + 9, \\
(n + 3)^2 - E(n) &= (n^2 + 6n + 9) - (n^2 + 5n + 13) = n - 4, \\
(n + 4)^2 - E(n) &= (n^2 + 8n + 16) - (n^2 + 5n + 13) = 3n + 3.
\end{aligned}$$
Mivel $n \ge 0$:
- Mindig $n + 9 > 0$ és $3n + 3 > 0$, tehát minden $n \ge 0$-ra $(n + 2)^2 < E(n) < (n + 4)^2$.
- Ebből rögtön következik, hogy ha $E(n)$ négyzetszám, akkor az $n + 2$ és $n + 4$ közötti egyetlen egész négyzetével, vagyis **csak $(n + 3)^2$-nel lehet egyenlő**!
  *(Vagy esetszétválasztással: ha $n > 4$, akkor $(n+2)^2 < E(n) < (n+3)^2$, két szomszédos négyzetszám közé esik; ha $0 \le n < 4$, akkor $(n+3)^2 < E(n) < (n+4)^2$, szintén két szomszédos négyzetszám közé esik!)*
- Az egyetlen lehetséges eset tehát $E(n) = (n + 3)^2 \iff n - 4 = 0 \iff \mathbf{n = 4}$.
- *Ellenőrzés:* $n = 4$-re $E(4) = 4^2 + 5 \cdot 4 + 13 = 16 + 20 + 13 = 49 = 7^2$. ✓

**2. módszer (teljes négyzetté kiegészítéssel és szorzattá bontással):**
Legyen $n^2 + 5n + 13 = k^2$ ($k \ge 0$ egész). Szorozzuk meg az egyenletet $4$-gyel, hogy elkerüljük a törteket, és alakítsuk teljes négyzetté:
$$4n^2 + 20n + 52 = 4k^2 \iff (2n + 5)^2 + 27 = (2k)^2 \iff (2k - 2n - 5)(2k + 2n + 5) = 27.$$
Mivel $n \ge 0$ és $k \ge 0$, a második tényező biztosan pozitív: $2k + 2n + 5 \ge 5$, és nagyobb az elsőnél ($2k - 2n - 5 < 2k + 2n + 5$). A $27$ pozitív szorzatfelbontásai ($A \cdot B = 27$, $A < B$):
1. $2k - 2n - 5 = 1$, $2k + 2n + 5 = 27$: kivonva $4n + 10 = 26 \implies n = 4$ ($k = 7$). ✓
2. $2k - 2n - 5 = 3$, $2k + 2n + 5 = 9$: kivonva $4n + 10 = 6 \implies n = -1 \notin \mathbb{N}$.
*(Megjegyzés: ha negatív $n$-eket is megengednénk az egész számok körében, $n = -1$-re $9 = 3^2$, $n = -4$-re $9 = 3^2$, $n = -9$-re $49 = 7^2$ adódna.)*

**Egyetlen természetes szám megoldás van: $n = 4$.**

::: elmelet
**Elméleti háttér — négyzetszámok közötti távolság és kvadratikus diofantoszi egyenletek.**

Két szomszédos négyzetszám, $m^2$ és $(m + 1)^2$ különbsége $2m + 1$, ami $m \to \infty$-nel a végtelenbe tart. Emiatt egy $n^2 + bn + c$ főegyütthatós másodfokú kifejezés $n$ nagy értékeire **szükségszerűen** két szomszédos négyzetszám közé szorul, hacsak nem azonosan teljes négyzet ($D = b^2 - 4c = 0$)!
- A **szorításos módszer** $n$ nagy értékeit egyetlen csapással kizárja.
- A **$4$-gyel szorzás és $(2k)^2 - (2n+b)^2 = 4c - b^2$ szorzatfelbontás** pedig azért működik mindig $a = 1$-re, mert a két tényező különbsége vagy összege kiküszöböli $k$-t, és a konstans véges sok osztópárra bontása **minden** $n \in \mathbb{Z}$ megoldást megtalál!
:::

---

## 16. feladat

Bizonyítsuk be, hogy $30 \mid n^5 - n$ minden $n$ egész számra.

**Megoldás.**

Bontsuk $30$-at páronként relatív prím tényezőkre:
$$30 = 2 \cdot 3 \cdot 5.$$
Mivel $2, 3, 5$ páronként relatív prímek, elég külön-külön belátnunk, hogy $2 \mid n^5 - n$, $3 \mid n^5 - n$ és $5 \mid n^5 - n$.

Alakítsuk szorzattá az $n^5 - n$ kifejezést:
$$n^5 - n = n(n^4 - 1) = n(n^2 - 1)(n^2 + 1) = (n - 1)n(n + 1)(n^2 + 1).$$

1. **Oszthatóság $2$-vel:**
   A szorzat tartalmazza az $n(n - 1)$ tényezőt, amely két egymást követő egész szám szorzata; ezek közül egyik biztosan páros, így $2 \mid n^5 - n$.
2. **Oszthatóság $3$-mal:**
   A szorzat tartalmazza az $(n - 1)n(n + 1)$ három egymást követő egész szám szorzatát; három szomszédos egész között pontosan egy osztható $3$-mal, így $3 \mid n^5 - n$.
3. **Oszthatóság $5$-tel:**
   *1. út (maradékosztályokkal):* Vizsgáljuk meg $n$ lehetséges maradékait $5$-tel osztva ($n \equiv 0, \pm 1, \pm 2 \pmod 5$):
   - Ha $n \equiv 0 \pmod 5$, akkor $5 \mid n$.
   - Ha $n \equiv 1 \pmod 5$, akkor $5 \mid n - 1$.
   - Ha $n \equiv -1 \pmod 5$, akkor $5 \mid n + 1$.
   - Ha $n \equiv \pm 2 \pmod 5$, akkor $n^2 + 1 \equiv (\pm 2)^2 + 1 = 5 \equiv 0 \pmod 5$, tehát $5 \mid n^2 + 1$.
   Minden lehetséges maradék esetén a négy tényező valamelyike osztható $5$-tel, így $5 \mid n^5 - n$.
   *(2. út — kis Fermat-tétel: mivel $5$ prím, minden $n \in \mathbb{Z}$-re $n^5 \equiv n \pmod 5$.)*

Mivel a $2$, a $3$ és az $5$ is osztja $n^5 - n$-et, és $(2, 3) = (2, 5) = (3, 5) = 1$, a szorzatuk is osztja: **$30 \mid n^5 - n$**. $\blacksquare$

::: elmelet
**Elméleti háttér — az $n^p - n$ oszthatósága és a kis Fermat-tétel.**

1. Mivel $n^5 - n = n(n - 1)(n + 1)(n^2 + 1)$, ha $5 \nmid n^2 + 1$ (vagyis maradékosztályok nélkül nézzük): $5$ egymást követő szám közül valamelyik osztható $5$-tel; ha az nem $n-1, n, n+1$, akkor $n \equiv \pm 2 \pmod 5$, de ekkor $(n-2)(n+2) = n^2 - 4 \equiv n^2 + 1 \pmod 5$ osztható $5$-tel! (Vagyis $n^5 - n \equiv (n-2)(n-1)n(n+1)(n+2) \pmod 5$, öt szomszédos egész szorzata!)
2. **Általánosítás (kis Fermat-tétel):** Minden $p$ prímszámra és minden $n \in \mathbb{Z}$-re $p \mid n^p - n$. Speciálisan ha egy számra csak páronként különböző $p_i$ prímek szorzata, $M = \prod p_i$ az osztó, akkor $M \mid n^k - n$ pontosan akkor teljesül minden $n$-re, ha $(p_i - 1) \mid (k - 1)$ minden $i$-re (itt $k = 5$: $1 \mid 4$, $2 \mid 4$, $4 \mid 4$, ezért osztja a $2 \cdot 3 \cdot 5 = 30$ minden $n$-re az $n^5 - n$-et!).
:::

---

## 17. feladat

Igazoljuk, hogy ha $17 \mid 2a + 3b$, akkor $17 \mid 9a + 5b$ is teljesül.

**Megoldás.**

Célunk, hogy a $9a + 5b$ kifejezést előállítsuk $(2a + 3b)$ egy egész többszörösének és egy $17$-tel osztható tagnak az összegeként (vagy különbségeként)!

**Hogyan találjuk meg a megfelelő $c$ szorzót?**
Olyan $c \in \mathbb{Z}$ számot keresünk, amelyre $c(2a + 3b) \equiv 9a + 5b \pmod{17}$ minden $a, b$-re, azaz:
$$2c \equiv 9 \pmod{17} \qquad \text{és} \qquad 3c \equiv 5 \pmod{17}.$$
- Az első kongruenciából: $9 \equiv 9 + 17 = 26 \pmod{17}$, így $2c \equiv 26 \pmod{17} \implies c \equiv 13 \pmod{17}$ (mivel $(2, 17) = 1$, oszthatunk $2$-vel).
- Ellenőrizzük a második kongruenciát $c = 13$-ra: $3 \cdot 13 = 39 = 2 \cdot 17 + 5 \equiv 5 \pmod{17}$! Teljesül! (Vagy $c = -4$-et is választhatunk, mert $13 \equiv -4 \pmod{17}$.)

**A konkrét azonosság:**
Számoljuk ki $13(2a + 3b)$ és $9a + 5b$ különbségét:
$$13(2a + 3b) - (9a + 5b) = (26a + 39b) - (9a + 5b) = 17a + 34b = 17(a + 2b).$$
Átrendezve:
$$9a + 5b = 13(2a + 3b) - 17(a + 2b).$$
*(Alternatív felírás $c = -4$-gyel: $9a + 5b = -4(2a + 3b) + 17(a + b)$!)*

Ha tehát $17 \mid 2a + 3b$, akkor a jobb oldal mindkét tagja osztható $17$-tel, így a különbségük is osztható $17$-tel: **$17 \mid 9a + 5b$**. $\blacksquare$

*(Megjegyzés: az implikáció megfordítása is igaz! Mivel $(13, 17) = 1$, pontosan akkor osztható $17$-tel a $9a + 5b$, ha $2a + 3b$ az. Például $2(9a + 5b) + 7(2a + 3b)$ helyett $-9(9a+5b) = -81a - 45b \equiv 4a + 6b = 2(2a+3b) \pmod{17}$, vagy egyszerűen $4(9a + 5b) = 36a + 20b = (2a + 3b) + 17(2a + b)$, és $(4, 17) = 1$!)*

::: elmelet
**Elméleti háttér — lineáris kifejezések ekvivalens oszthatósága modulo $p$.**

Legyen $p$ prím (itt $p = 17$). Két $A a + B b$ és $C a + D b$ lineáris kifejezés pontosan akkor adja ugyanazt az oszthatósági feltételt modulo $p$ minden $(a, b)$-re (azaz $p \mid Aa + Bb \iff p \mid Ca + Db$), ha a két vektor $(\overline{A}, \overline{B})$ és $(\overline{C}, \overline{D})$ a $\mathbb{Z}_p^2$ kétdimenziós térben arányos egymással (és egyik sem a nullvektor), vagyis ha az együtthatók determinánsa osztható $p$-vel:
$$\begin{vmatrix} A & B \\ C & D \end{vmatrix} = AD - BC \equiv 0 \pmod p.$$
Ellenőrizzük itt:
$$2 \cdot 5 - 3 \cdot 9 = 10 - 27 = -17 \equiv 0 \pmod{17}!$$
Pontosabban látszik is a bizonyítás egyből ebből a determinánsból:
$$2(9a + 5b) - 9(2a + 3b) = -17b \implies 2(9a + 5b) = 9(2a + 3b) - 17b!$$
Mivel $17 \mid 2(9a + 5b)$ és $\operatorname{lnko}(2, 17) = 1$, az Euklideszi lemma miatt azonnal következik $17 \mid 9a + 5b$! Ez a determináns-trükk minden hasonló feladatot másodpercek alatt megold.
:::

---

## 18. feladat

Bizonyítsuk be, hogy ha $37 \mid \overline{abc}$, akkor $37 \mid \overline{bca}$.

**Megoldás.**

Írjuk fel mindkét háromjegyű számot helyiértékes alakban:
$$\overline{abc} = 100a + 10b + c, \qquad \overline{bca} = 100b + 10c + a.$$

Szorozzuk meg $\overline{abc}$-t $10$-zel, hogy a $b$ és $c$ jegyek pontosan a $\overline{bca}$-beli helyiértékükre kerüljenek:
$$10 \cdot \overline{abc} = 1000a + 100b + 10c.$$
Vegyük észre, hogy $1000a = 999a + a$, így:
$$10 \cdot \overline{abc} = 999a + (100b + 10c + a) = 999a + \overline{bca}.$$
Számoljuk ki $999$ és $37$ kapcsolatát:
$$999 = 9 \cdot 111 = 9 \cdot (3 \cdot 37) = 27 \cdot 37.$$
Fejezzük ki tehát $\overline{bca}$-t:
$$\overline{bca} = 10 \cdot \overline{abc} - 27 \cdot 37 \cdot a.$$
Ha $37 \mid \overline{abc}$, akkor a jobb oldal mindkét tagja osztható $37$-tel, következésképpen a különbségük is osztható $37$-tel, azaz **$37 \mid \overline{bca}$**. $\blacksquare$

*(Ugyanezt az eltolást még egyszer megismételve $37 \mid \overline{cab}$ is következik, tehát a számjegyek bármely ciklikus permutációja megőrzi a $37$-tel való oszthatóságot — például $37 \mid 148 \implies 37 \mid 481$ és $37 \mid 814$, sőt $37 \mid 037 \implies 37 \mid 370 \implies 37 \mid 703 = 37 \cdot 19$.)*

::: elmelet
**Elméleti háttér — miért működik ez a 37-tel (és 27-tel) 3 jegyű számokra?**

1. A $3$-jegyű számok ciklikus eltolása matematikailag a $10$-zel való szorzás modulo $999$:
   $$\overline{bca} \equiv 10 \cdot \overline{abc} \pmod{999}.$$
   Ezért **minden** olyan $m$ osztóra, amely osztja $999 = 3^3 \cdot 37$-et (vagyis $m \in \{3, 9, 27, 37, 111, 333, 999\}$), teljesül, hogy $m \mid \overline{abc} \implies m \mid \overline{bca}$! (Sőt, mivel $(10, 999) = 1$, pontosan ekvivalens: $m \mid \overline{abc} \iff m \mid \overline{bca}$.)
2. Általában: $k$-jegyű számok ciklikus eltolása pontosan azoknál az $m$ osztóknál őrzi meg az $m$-mel való oszthatóságot, amelyek osztják $10^k - 1$-et (vagy ha csak az egyirányú implikáció kell, a $10$ relatív prímsége nélkül is elég $m \mid 10^k - 1$).
:::

---

## 19. feladat

Mely $p$ pozitív egész számokra lehet $p$, $p + 2$ és $p + 4$ egyszerre prím?

**Megoldás.**

Vizsgáljuk meg a $p$, $p + 2$ és $p + 4$ számok **$3$-as osztási maradékait**!
Mivel $2 \equiv 2 \pmod 3$ és $4 \equiv 1 \pmod 3$, a három szám maradéka modulo $3$:
- ha $p \equiv 0 \pmod 3$, akkor a maradékok: $0, 2, 1$;
- ha $p \equiv 1 \pmod 3$, akkor a maradékok: $1, 0, 2$;
- ha $p \equiv 2 \pmod 3$, akkor a maradékok: $2, 1, 0$.

Tehát bármely $p$ egész számra a $p, p + 2, p + 4$ számok teljes maradékrendszert alkotnak modulo $3$, azaz **pontosan az egyikük osztható $3$-mal**!

Ha egy prímszám osztható $3$-mal, akkor az a prímszám szükségképpen csak maga a **$3$** lehet (mert a $3$-nál nagyobb többszörösei összetettek). Így három lehetőség van:
1. **$p = 3$:** Ekkor a három szám $3, 5, 7$, amelyek **mind prímszámok**! ✓
2. **$p + 2 = 3$:** Ekkor $p = 1$, ami **nem prímszám**. ✗
3. **$p + 4 = 3$:** Ekkor $p = -1$, ami nem pozitív egész (és nem prím). ✗

**Egyetlen ilyen szám van: $p = 3$** (a prímhármas: $3, 5, 7$).

::: elmelet
**Elméleti háttér — teljes maradékrendszerek és prímszám-konstellációk.**

1. Általános elv: ha $a_1, a_2, \dots, a_m$ egy teljes maradékrendszert alkot modulo $p$ ($p$ prím), akkor közülük pontosan egy osztható $p$-vel. Ha tehát mind prímszámok, akkor annak az egynek egyenlőnek kell lennie $p$-vel.
2. **Ikerprímek és prímhármasok:**
   - $(p, p+2)$ ikerprímeknél nincs akadály mod $3$ (mindkettő lehet $\equiv \pm 1 \pmod 3$, pl. $p = 6k - 1 \implies p+2 = 6k+1$); máig híres nyitott sejtés, hogy végtelen sok ikerprím van-e.
   - $(p, p+2, p+4)$-ből azért csak egy van, mert a $0, 2, 4$ eltolások mod $3$ lefedik az összes maradékosztályt. Ezzel szemben $(p, p+2, p+6)$ vagy $(p, p+4, p+6)$ már *nem* fedi le a $0$ maradékosztályt (ha $p \equiv 1$ ill. $p \equiv 1$), így ezekből a valódi prímhármasokból a sejtés szerint végtelen sok van (pl. $5, 7, 11$; $11, 13, 17$; $17, 19, 23$).
:::

---

## 20. feladat

Halhatatlan kapitánynak három halhatatlan unokája van, akiknek az életkora három különböző prímszám, és ezek négyzetösszege is prímszám. Hány éves a kapitány legkisebb unokája?

**Megoldás.**

Jelölje a három unoka életkorát $p < q < r$ (három különböző prímszám). A feltétel szerint:
$$S = p^2 + q^2 + r^2 \quad \text{szintén prímszám.}$$

Vizsgáljuk meg $S$ oszthatóságát $2$-vel és $3$-mal!

1. **Egyik unoka sem $2$ éves (a paritás vizsgálata):**
   Tegyük fel indirekt módon, hogy a legkisebb prím $p = 2$. Mivel $p < q < r$ különböző prímek, azért $q \ge 3$ és $r \ge 5$, tehát $q$ és $r$ is **páratlan**. Ekkor négyzeteik is páratlanok ($q^2$ és $r^2$ páratlan), így:
   $$S = 2^2 + q^2 + r^2 = 4 + \text{páratlan} + \text{páratlan} = \text{páros},$$
   és nyilván $S \ge 2^2 + 3^2 + 5^2 = 38 > 2$. Egy $2$-nél nagyobb páros szám viszont **összetett**, nem lehet prím!
   Tehát mindhárom prím **páratlan**: $3 \le p < q < r$.

2. **Az egyik unoka kötelezően $3$ éves (a $3$-as maradék vizsgálata):**
   Tegyük fel indirekt módon, hogy egyik prím sem $3$ (azaz $p, q, r > 3$). Ekkor egyikük sem osztható $3$-mal, tehát mindegyik $p, q, r \equiv \pm 1 \pmod 3$.
   Négyzetre emelve minden ilyen prím négyzete $1$-et ad maradékul $3$-mal osztva:
   $$p^2 \equiv 1 \pmod 3, \qquad q^2 \equiv 1 \pmod 3, \qquad r^2 \equiv 1 \pmod 3.$$
   Összeadva őket:
   $$S = p^2 + q^2 + r^2 \equiv 1 + 1 + 1 = 3 \equiv 0 \pmod 3.$$
   Mivel pedig $S \ge 5^2 + 7^2 + 11^2 = 195 > 3$, az $S$ szám osztható $3$-mal és nagyobb $3$-nál, tehát **összetett** — ellentmondás!

Következésképpen a három különböző prím egyikének szükségszerűen a **$3$**-nak kell lennie. Mivel $3$ a legkisebb páratlan prímszám, és $2$ nem szerepelhet közöttük, a legkisebb unoka életkora kötelezően **$p = 3$**.

*(Létrehozhatóság ellenőrzése: például $3, 5, 7$ esetén $3^2 + 5^2 + 7^2 = 9 + 25 + 49 = 83$, ami valóban prímszám!)*

**A kapitány legkisebb unokája $3$ éves.**

::: elmelet
**Elméleti háttér — a kicsi prímszámok kizárása vagy kikényszerítése maradékokkal.**

Prímszámokra vonatkozó egyenleteknél az alábbi két szűrő szinte mindig az első lépés:
1. **Modulo $2$ (paritás):** A $2$ az egyetlen páros prím. Ha a tagok összege páros (és $> 2$), valamelyik páratlannak gondolt prímnek mégis $2$-nek kell lennie (vagy kizárható, hogy pontosan egy $2$-es legyen köztük).
2. **Modulo $3$ (négyzetszámok maradékai):** Egy $3$-mal nem osztható szám négyzete mindig $\equiv 1 \pmod 3$. Így ha $k$ darab $3$-mal nem osztható prímet négyzetre emelünk és összeadunk, az összeg $\equiv k \pmod 3$. Ha $3 \mid k$ (mint itt $k = 3$-nál!), az összeg $3$-mal osztható lesz — tehát $S > 3$ csak úgy lehet prím, ha **legalább egy** (és mivel $1 + 1 + 0 \equiv 2 \not\equiv 0$, akár pontosan egy vagy kettő!) tag osztható $3$-mal!
:::

---

## 21. feladat

Oldjuk meg a prímszámok körében a $p^2 - 6q^2 = 1$ egyenletet.

**Megoldás.**

Keressük az összes $(p, q)$ párt, ahol $p$ és $q$ prímszámok, és $p^2 - 6q^2 = 1$.

1. **Rendezzük át és bontsuk szorzattá a bal oldalt:**
   $$p^2 - 1 = 6q^2 \iff (p - 1)(p + 1) = 6q^2.$$

2. **A $p$ prím paritása:**
   A $p^2 = 6q^2 + 1$ egyenletből látszik, hogy $p^2$ páratlan, ezért **$p$ páratlan** ($p \ge 3$).
   Mivel $p$ páratlan, a $p - 1$ és a $p + 1$ **két egymást követő páros egész szám** ($p - 1 = 2k$, $p + 1 = 2k + 2 = 2(k+1)$).

3. **Oszthatóság $8$-cal:**
   Két egymást követő páros szám közül az egyik osztható $4$-gyel, a másik $2$-vel (hiszen $k$ és $k + 1$ közül az egyik páros!), ezért szorzatuk osztható $8$-cal:
   $$8 \mid (p - 1)(p + 1) = 6q^2.$$
   Írjuk fel: $6q^2 = 8m$ valamely $m \in \mathbb{Z}$-re. Mindkét oldalt $2$-vel egyszerűsítve:
   $$3q^2 = 4m \implies 4 \mid 3q^2.$$
   Mivel $\operatorname{lnko}(4, 3) = 1$, az Euklideszi lemma szerint $4 \mid q^2 \implies 2 \mid q$.

4. **A megoldás meghatározása:**
   Mivel $q$ prímszám és páros ($2 \mid q$), kizárólag **$q = 2$** lehet!
   Helyettesítsük vissza $q = 2$-t az eredeti egyenletbe:
   $$p^2 = 6 \cdot 2^2 + 1 = 24 + 1 = 25 \implies p = 5$$
   (mivel $p > 0$ prímszám), és az $5$ valóban prímszám! ✓

*Ellenőrzés:* $5^2 - 6 \cdot 2^2 = 25 - 24 = 1$.

**Egyetlen megoldás létezik a prímszámok körében: $p = 5$, $q = 2$.**

::: elmelet
**Elméleti háttér — Pell-egyenlet vs. prímszám-feltétel.**

1. Az $x^2 - 6y^2 = 1$ egy ún. **Pell-egyenlet**, amelynek az összes *egész* számok körében **végtelen sok** pozitív megoldása létezik (az alapsorozat $(5, 2)$, $(49, 20)$, $(485, 198)$, $\dots$, az $(5 + 2\sqrt{6})^k$ hatványokból generálva!).
2. A prímszám-feltétel azért szűkíti le egyetlen megoldásra a végtelen családot, mert $(p-1)(p+1) = 6q^2$-ben a $p$ páratlansága azonnal $8$-cal való oszthatóságot ad a bal oldalon, és $6 = 2 \cdot 3$-ban csak egy $2$-es van, így a többi $2$-esnek $q^2$-ből kell jönnie — amiből $q = 2$! (Sőt, ha $p \ge 5$, akkor $3 \mid p^2 - 1$ is automatikus, mert $3 \nmid p$, így itt $q$-tól függetlenül $24 \mid p^2 - 1$, vagyis $24 \mid 6q^2 \implies 4 \mid q^2 \implies 2 \mid q$!)
:::

---

## 22. feladat

Adjunk meg végtelen sok olyan $n$-et, amelyre $17 \mid 3^n + 5^n$.

**Megoldás.**

Számoljunk modulo $17$! Mivel $17$ prímszám, a kongruenciák minden lépése gyors és tiszta.

### 1. Megoldás megtalálása és perióduskeresés

Számoljuk ki a $3$ és az $5$ első néhány hatványát modulo $17$:
- $n = 1$: $3^1 + 5^1 = 8 \not\equiv 0 \pmod{17}$.
- $n = 2$: $3^2 + 5^2 = 9 + 25 = 34 = 2 \cdot 17 \equiv 0 \pmod{17}$! ✓ Tehát $n = 2$ jó!

Nézzük meg, mekkora hatványon viselkedik „szépen” a $3$ és az $5$ modulo $17$:
- **Gyors (kis Fermat-tételes) út:** Mivel $(3, 17) = 1$ és $(5, 17) = 1$, a kis Fermat-tétel szerint:
  $$3^{16} \equiv 1 \pmod{17} \qquad \text{és} \qquad 5^{16} \equiv 1 \pmod{17}.$$
  Ezért minden $n = 16k + 2$ ($k \in \mathbb{N}$) számra:
  $$3^{16k+2} + 5^{16k+2} = (3^{16})^k \cdot 3^2 + (5^{16})^k \cdot 5^2 \equiv 1^k \cdot 9 + 1^k \cdot 25 = 34 \equiv 0 \pmod{17}.$$
  Már ez a sorozat ($n = 2, 18, 34, 50, \dots$) is **végtelen sok** megfelelő $n$-et ad!

- **Még pontosabb út (az összes megfelelő $n$ meghatározása):**
  Számoljuk ki a $4$. hatványokat modulo $17$:
  $$3^4 = 81 = 4 \cdot 17 + 13 \equiv 13 \pmod{17},$$
  $$5^4 = (5^2)^2 = 25^2 \equiv 8^2 = 64 = 3 \cdot 17 + 13 \equiv 13 \pmod{17}.$$
  Mivel $3^4 \equiv 5^4 \equiv 13 \pmod{17}$, bármely **$n = 4k + 2$ ($k \in \mathbb{N}$)** esetén:
  $$3^{4k+2} + 5^{4k+2} = (3^4)^k \cdot 3^2 + (5^4)^k \cdot 5^2 \equiv 13^k \cdot 9 + 13^k \cdot 25 = 13^k \cdot 34 \equiv 0 \pmod{17}.$$
  *(Ellenőrizzük, hogy más $n$-ek nem jók: a maradékok $n = 0, 1, 2, 3$-ra $1+1=2$, $3+5=8$, $9+25=34\equiv 0$, $27+125=152\equiv 16\equiv -1 \pmod{17}$, és a továbbiakban minden érték szorozva lesz $13^k \not\equiv 0$-val! Így $17 \mid 3^n + 5^n$ **pontosan akkor** teljesül, ha $n \equiv 2 \pmod 4$.)*

**Végtelen sok megfelelő kitevő:** például minden **$n = 4k + 2$ ($k = 0, 1, 2, \dots$)** (speciálisan minden $n = 16k + 2$ is megfelelő).

::: elmelet
**Elméleti háttér — az $a^n + b^n \equiv 0 \pmod p$ kongruencia és a hatványok rendje.**

1. Ha $p$ prímszám és $p \nmid a, b$, akkor a $b$ elemnek létezik multiplikatív inverze modulo $p$, ezért:
   $$a^n + b^n \equiv 0 \pmod p \iff a^n \equiv -b^n \pmod p \iff (a \cdot b^{-1})^n \equiv -1 \pmod p.$$
2. Legyen $u \equiv a b^{-1} \pmod p$, és jelölje $d = o_p(u)$ az $u$ elem **rendjét** modulo $p$ (a legkisebb pozitív kitevő, amelyre $u^d \equiv 1 \pmod p$).
   - Ha $d$ páratlan, akkor $u^n \equiv -1$ nem lehetséges, mert különben $u^{2n} \equiv 1 \implies d \mid 2n \implies d \mid n \implies u^n \equiv 1 \not\equiv -1$ ($p > 2$).
   - Ha $d = 2r$ páros, akkor $u^r \equiv -1 \pmod p$ (mivel $u^r$ négyzetgyöke $1$-nek mod $p$, és $u^r \not\equiv 1$), így $u^n \equiv -1 \pmod p \iff n \equiv r \pmod{2r}$!
   - Jelen feladatban $3 \cdot 5^{-1} \equiv 3 \cdot 7 = 21 \equiv 4 \pmod{17}$. Mivel $4^2 = 16 \equiv -1 \pmod{17}$, a $4$ rendje $d = 4 = 2 \cdot 2$, így pontosan az $n \equiv 2 \pmod 4$ kitevők adnak megoldást!
:::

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

# Algebra és számelmélet – 4. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Kongruencia és maradékosztályok:** Rögzített $m \ge 1$ modulusra $a \equiv b \pmod m \iff m \mid (a - b)$. A kongruencia kompatibilis az összeadással, kivonással, szorzással és természetes kitevőjű hatványozással.
- **Legnagyobb közös osztó és legkisebb közös többszörös:** Az $a, b \in \mathbb{Z}$ számok legnagyobb közös osztóját $(a, b)$ (vagy $\operatorname{lnko}(a, b)$), legkisebb közös többszörösét $[a, b]$ (vagy $\operatorname{lkkt}(a, b)$) jelöli. Ha $(a, b) = 1$, a két szám **relatív prím**. Alapösszefüggés pozitív egészekre: $(a, b) \cdot [a, b] = ab$.
- **Euklideszi algoritmus és Bézout-azonosság:** Mivel $(a, b) = (b, a - qb)$ minden $q \in \mathbb{Z}$-re, a sorozatos maradékos osztás utolsó nem nulla maradéka adja $(a, b)$-t. Az egyenlőségeket visszafelé helyettesítve léteznek $u, v \in \mathbb{Z}$ egészek úgy, hogy:
  $$ua + vb = (a, b).$$
- **Euklideszi lemma:** Ha $c \mid ab$ és $(c, a) = 1$, akkor $c \mid b$. Speciálisan ha $p$ prím és $p \mid ab$, akkor $p \mid a$ vagy $p \mid b$.
- **Számelmélet alaptétele és kanonikus alak:** Minden $n > 1$ pozitív egész egyértelműen felírható $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ alakban. A $p$ prímszám kitevőjét az $n$ felbontásában $v_p(n)$ jelöli.

---

## 1. feladat

Milyen maradékot adhat egy négyzetszám 3-mal, 4-gyel, 5-tel, 8-cal, illetve 9-cel osztva?

**Megoldás.**

Ha $n \equiv r \pmod m$, akkor a kongruencia szorzással való kompatibilitása miatt $n^2 \equiv r^2 \pmod m$. Ezért elegendő minden $m$ modulusra végignézni a lehetséges maradékosztályok ($0, 1, \dots, m - 1$) négyzeteit! Ráadásul mivel $(-r)^2 = r^2$, az $r$ és $m - r$ maradékok négyzete mindig megegyezik, így elég $0$-tól $\lfloor m/2 \rfloor$-ig számolni.

1. **Modulo $3$:**
   - $0^2 = 0 \equiv 0$,
   - $(\pm 1)^2 = 1 \equiv 1$ (vagyis $1^2 \equiv 1$ és $2^2 = 4 \equiv 1$).
   **Lehetséges maradékok mod $3$:** **$\mathbf{0, 1}$**.

2. **Modulo $4$:**
   - $0^2 = 0 \equiv 0$,
   - $(\pm 1)^2 = 1 \equiv 1$ ($1^2 \equiv 1, 3^2 = 9 \equiv 1$),
   - $2^2 = 4 \equiv 0$.
   **Lehetséges maradékok mod $4$:** **$\mathbf{0, 1}$**.
   *(Szavakkal: páros szám négyzete osztható $4$-gyel, páratlan szám négyzete $4$-gyel osztva $1$-et ad maradékul!)*

3. **Modulo $5$:**
   - $0^2 = 0 \equiv 0$,
   - $(\pm 1)^2 = 1 \equiv 1$ ($1^2 \equiv 1, 4^2 = 16 \equiv 1$),
   - $(\pm 2)^2 = 4 \equiv 4$ ($2^2 \equiv 4, 3^2 = 9 \equiv 4$).
   **Lehetséges maradékok mod $5$:** **$\mathbf{0, 1, 4}$**.

4. **Modulo $8$:**
   - Páros számok ($0, 2, 4, 6 \equiv -2$): $0^2 = 0 \equiv 0$, $(\pm 2)^2 = 4 \equiv 4$, $4^2 = 16 \equiv 0$.
   - Páratlan számok ($1, 3, 5 \equiv -3, 7 \equiv -1$): $(\pm 1)^2 = 1 \equiv 1$, $(\pm 3)^2 = 9 \equiv 1$.
   **Lehetséges maradékok mod $8$:** **$\mathbf{0, 1, 4}$**.
   *(Nagyon fontos tulajdonság: **minden páratlan szám négyzete $\equiv 1 \pmod 8$**!)*

5. **Modulo $9$:**
   - $0^2 = 0 \equiv 0$,
   - $(\pm 1)^2 = 1 \equiv 1$ ($1^2, 8^2 \equiv 1$),
   - $(\pm 2)^2 = 4 \equiv 4$ ($2^2, 7^2 \equiv 4$),
   - $(\pm 3)^2 = 9 \equiv 0$ ($3^2, 6^2 \equiv 0$),
   - $(\pm 4)^2 = 16 \equiv 7$ ($4^2, 5^2 \equiv 7$).
   **Lehetséges maradékok mod $9$:** **$\mathbf{0, 1, 4, 7}$**.

**Összefoglaló táblázat:**

| modulus ($m$) | $0^2, 1^2, \dots, (m-1)^2 \bmod m$ | lehetséges maradékok |
|:---:|:---|:---:|
| $3$ | $0, 1, 1$ | **$0, 1$** |
| $4$ | $0, 1, 0, 1$ | **$0, 1$** |
| $5$ | $0, 1, 4, 4, 1$ | **$0, 1, 4$** |
| $8$ | $0, 1, 4, 1, 0, 1, 4, 1$ | **$0, 1, 4$** |
| $9$ | $0, 1, 4, 0, 7, 7, 0, 4, 1$ | **$0, 1, 4, 7$** |

::: elmelet
**Elméleti háttér — kvadratikus maradékok és az $n^2$ páratlan számra $\equiv 1 \pmod 8$.**

1. **Miért ad minden páratlan négyzetszám $1$-et mod $8$?**
   Ha $n = 2k + 1$ páratlan, akkor $n^2 = (2k + 1)^2 = 4k^2 + 4k + 1 = 4k(k + 1) + 1$. Mivel $k$ és $k + 1$ két egymást követő egész szám, szorzatuk páros ($2 \mid k(k+1)$), így $8 \mid 4k(k + 1)$, tehát $n^2 \equiv 1 \pmod 8$!
2. **Alkalmazás diofantoszi egyenletekhez:** A fenti táblázat a leghatékonyabb eszköz annak igazolására, hogy bizonyos egyenleteknek **nincs** egész megoldásuk. Például:
   - $x^2 + y^2 = 4z + 3$ lehetetlen, mert két négyzet összege mod $4$ csak $0, 1, 2$ lehet ($3$ nem!).
   - $x^2 + y^2 + z^2 = 8k + 7$ lehetetlen, mert három négyzet összege mod $8$ nem lehet $7$ (hiszen $\{0, 1, 4\}$ hármas összegeiből $0, 1, 2, 3, 4, 5, 6$ kapható, $7$ nem!).
   - $x^2 - 5y^2 = 2$ vagy $3$ lehetetlen mod $5$, mert $x^2 \not\equiv 2, 3 \pmod 5$.
:::

---

## 2. feladat

Határozzuk meg a $3^{2026}$ utolsó számjegyét.

**Megoldás.**

Egy pozitív egész szám tízes számrendszerbeli utolsó számjegye megegyezik a $10$-zel való osztási maradékával! Számoljunk tehát modulo $10$.

1. **A $3$ hatványainak periódusa modulo $10$:**
   Számoljuk ki a $3$ kis hatványainak utolsó jegyét:
   $$3^1 = 3 \equiv 3 \pmod{10},$$
   $$3^2 = 9 \equiv 9 \pmod{10},$$
   $$3^3 = 27 \equiv 7 \pmod{10},$$
   $$3^4 = 81 \equiv 1 \pmod{10}.$$
   Mivel $3^4 \equiv 1 \pmod{10}$, ettől kezdve a hatványok utolsó számjegye $4$-es periódussal ismétlődik: $3, 9, 7, 1, 3, 9, 7, 1, \dots$

2. **A $2026$ kitevő redukálása modulo $4$:**
   Osszuk el $2026$-ot maradékosan $4$-gyel ($4 \mid 2000$, és $26 = 4 \cdot 6 + 2$):
   $$2026 = 4 \cdot 506 + 2.$$
   Helyettesítsük be ezt a hatványba, és használjuk a $3^4 \equiv 1 \pmod{10}$ kongruenciát:
   $$3^{2026} = 3^{4 \cdot 506 + 2} = (3^4)^{506} \cdot 3^2 \equiv 1^{506} \cdot 9 = 9 \pmod{10}.$$

**A $3^{2026}$ utolsó számjegye a $9$.**

::: elmelet
**Elméleti háttér — az utolsó számjegy és az Euler–Fermat-tétel.**

Ha $(a, 10) = 1$ (azaz $a$ utolsó jegye $1, 3, 7$ vagy $9$), akkor az Euler–Fermat-tétel szerint:
$$a^{\varphi(10)} = a^4 \equiv 1 \pmod{10},$$
hiszen $\varphi(10) = \varphi(2)\varphi(5) = 1 \cdot 4 = 4$. Tehát **minden** $10$-hez relatív prím szám $4$-edik hatványa $1$-re végződik ($1^4 = 1$, $3^4 = 81$, $7^4 = 2401$, $9^4 = 6561$), így az $a^n \bmod 10$ számolásnál a kitevő helyettesíthető az $n \bmod 4$ maradékkal (ha $n \ge 1$).
:::

---

## 3. feladat

Milyen számjegyre végződik a $4^{100} + 5^{100}$ összeg?

**Megoldás.**

Határozzuk meg külön-külön a két tag utolsó számjegyét (modulo $10$ maradékát), majd adjuk össze őket!

1. **A $4^{100}$ utolsó számjegye:**
   Vizsgáljuk a $4$ hatványait modulo $10$:
   $$4^1 = 4 \equiv 4 \pmod{10}, \qquad 4^2 = 16 \equiv 6 \pmod{10}, \qquad 4^3 = 64 \equiv 4 \pmod{10}, \dots$$
   Mivel $6 \cdot 6 = 36 \equiv 6 \pmod{10}$, a $6$ minden pozitív egész hatványa $6$-ra végződik! Írjuk át $4^{100}$-at:
   $$4^{100} = (4^2)^{50} = 16^{50} \equiv 6^{50} \equiv 6 \pmod{10}.$$
   *(Általánosan: $4^{\text{páratlan}} \equiv 4$, $4^{\text{páros}} \equiv 6 \pmod{10}$.)*

2. **Az $5^{100}$ utolsó számjegye:**
   Mivel $5 \cdot 5 = 25 \equiv 5 \pmod{10}$, indukcióval az $5$ minden pozitív egész hatványa $5$-re végződik:
   $$5^{100} \equiv 5 \pmod{10}.$$

3. **Az összeg utolsó számjegye:**
   A kongruenciák összeadhatók:
   $$4^{100} + 5^{100} \equiv 6 + 5 = 11 \equiv 1 \pmod{10}.$$

**A $4^{100} + 5^{100}$ összeg $1$-re végződik.**

::: elmelet
**Elméleti háttér — az Euler–Fermat-tétel csapdája, ha $(a, m) \neq 1$!**

Vigyázat: itt $\operatorname{lnko}(4, 10) = 2 \neq 1$ és $\operatorname{lnko}(5, 10) = 5 \neq 1$, tehát **nem igaz**, hogy $4^4 \equiv 1$ vagy $5^4 \equiv 1 \pmod{10}$! Az Euler–Fermat-tétel csak relatív prím alapokra érvényes.
Ha mégis szisztematikusan akarjuk kezelni a $10$-zel nem relatív prím alapokat, a **kínai maradéktétel** alapján bontsuk szét mod $2$-re és mod $5$-re:
- Mod $2$: $4^{100} + 5^{100} \equiv 0 + 1 = 1 \pmod 2$ (páratlan).
- Mod $5$: $4 \equiv -1 \pmod 5 \implies 4^{100} \equiv (-1)^{100} = 1 \pmod 5$, és $5^{100} \equiv 0 \pmod 5$, így az összeg $\equiv 1 \pmod 5$.
A mod $2$ és mod $5$ egyaránt $1$ maradékot adó egyetlen mod $10$ osztály az **$1$**!
:::

---

## 4. feladat

Lehet-e $1! + 2! + 3! + \dots + 2026!$ egy egész szám négyzete?

**Megoldás.**

**Nem lehet.**

**Részletes indoklás:**
Jelölje $S = 1! + 2! + 3! + \dots + 2026!$. Vizsgáljuk meg $S$ utolsó számjegyét (vagyis $S$ maradékát modulo $10$)!

1. **A nagy faktoriálisok eltűnnek modulo $10$:**
   Minden $k \ge 5$ egészre a $k! = 1 \cdot 2 \cdot 3 \cdot 4 \cdot 5 \cdots k$ szorzat tartalmazza a $2$ és az $5$ tényezőket is, így $2 \cdot 5 = 10 \mid k!$, vagyis:
   $$k! \equiv 0 \pmod{10} \qquad (\text{minden } k \ge 5\text{-re}).$$
2. **Az első négy tag összege adja a maradékot:**
   $$1! + 2! + 3! + 4! = 1 + 2 + 6 + 24 = 33.$$
   Tehát:
   $$S = (1! + 2! + 3! + 4!) + \sum_{k=5}^{2026} k! \equiv 33 + 0 \equiv 3 \pmod{10}.$$
   Eszerint az $S$ szám tízes számrendszerbeli utolsó számjegye **$3$**.
3. **Összehasonlítás a négyzetszámok lehetséges utolsó jegyeivel:**
   Egy egész szám négyzetének utolsó számjegye csak a $0^2, 1^2, \dots, 9^2$ értékek utolsó jegye lehet:
   $$0^2 = 0,\; 1^2 = 1,\; 2^2 = 4,\; 3^2 = 9,\; 4^2 = 16,\; 5^2 = 25,\; 6^2 = 36,\; 7^2 = 49,\; 8^2 = 64,\; 9^2 = 81.$$
   Egy négyzetszám tehát csak **$0, 1, 4, 5, 6$ vagy $9$** jegyre végződhet — **$3$-ra soha**!
   *(Ugyanerre jutunk modulo $5$ is: $S \equiv 3 \pmod 5$, miközben az 1. feladat szerint négyzetszám mod $5$ csak $0, 1, 4$ lehet.)*

Következésképpen $S$ nem lehet egy egész szám négyzete. *(Sőt, ugyanezzel az érveléssel $1! + 2! + \dots + n!$ egyetlen $n \ge 4$-re sem négyzetszám! Az egyedüli megoldások az első három eset között vannak: $1! = 1 = 1^2$, $1! + 2! = 3$ nem, $1! + 2! + 3! = 9 = 3^2$.)*

::: elmelet
**Elméleti háttér — miért pont mod $5$ vagy mod $10$ működik, és miért nem működik mod $3$ vagy mod $4$?**

Faktoriálisos összegeknél az $m$ modulus akkor jó szűrő, ha kis $k$-tól kezdve $m \mid k!$:
- **Mod $3$:** $k \ge 3$-ra $3 \mid k!$, marad $1! + 2! = 3 \equiv 0 \pmod 3$. Sajnos a $0$ lehetséges négyzetmaradék mod $3$, így nem zár ki semmit.
- **Mod $4$:** $k \ge 4$-re $4 \mid k!$, marad $1! + 2! + 3! = 9 \equiv 1 \pmod 4$. Az $1$ szintén lehetséges négyzetmaradék mod $4$!
- **Mod $5$ (és mod $10$):** $k \ge 5$-re $5 \mid k!$, marad $1! + 2! + 3! + 4! = 33 \equiv 3 \pmod 5$, és mivel $3$ **kvadratikus nemmaradék** modulo $5$, ez azonnal kizárja a négyzetszámot!
:::

---

## 5. feladat

Igazoljuk, hogy három egymást követő egész szám négyzetösszege 3-mal osztva mindig 2-t ad maradékul.

**Megoldás.**

**1. bizonyítás (szimmetrikus jelöléssel):**
Jelölje a három egymást követő egész közül a középsőt $n \in \mathbb{Z}$; ekkor a három szám $n - 1$, $n$ és $n + 1$.
Számítsuk ki négyzetösszegüket:
$$\begin{aligned}
(n - 1)^2 + n^2 + (n + 1)^2 &= (n^2 - 2n + 1) + n^2 + (n^2 + 2n + 1) \\
&= 3n^2 + 2.
\end{aligned}$$
Mivel $n \in \mathbb{Z}$, a $3n^2$ tag osztható $3$-mal, tehát:
$$3n^2 + 2 \equiv 2 \pmod 3.$$
Így a három szám négyzetösszege $3$-mal osztva valóban mindig $2$-t ad maradékul! $\blacksquare$

**2. bizonyítás (a $3$-as maradékosztályokkal):**
Bármely három egymást követő egész szám $3$-mal osztva három különböző maradékot ad, vagyis valamilyen sorrendben kongruensek a $0, 1, 2$ számokkal modulo $3$. Ezért négyzetösszegük kongruens:
$$0^2 + 1^2 + 2^2 = 0 + 1 + 4 = 5 \equiv 2 \pmod 3. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — miért érdemes szimmetrikusan felvenni egymást követő számokat?**

Ha három egymást követő számot $n, n + 1, n + 2$ alakban írunk fel, akkor $n^2 + (n+1)^2 + (n+2)^2 = 3n^2 + 6n + 5 = 3(n^2 + 2n + 1) + 2$, ami hosszabb számolással szintén $2 \pmod 3$-at ad. Az $n - 1, n, n + 1$ **szimmetrikus** választás azonban azonnal kiejti a lineáris $-2n$ és $+2n$ tagokat, és ugyanezt a fogást érdemes használni páratlan számú egymást követő egész összegénél, szorzatánál vagy hatványösszegénél (pl. $5$ szomszédos szám: $n-2, n-1, n, n+1, n+2$).
:::

---

## 6. feladat

Számítsuk ki az euklideszi algoritmus segítségével a $(420, 154)$ értéket, majd fejezzük ki az eredményt a két szám egész együtthatós lineáris kombinációjaként.

**Megoldás.**

### 1. A $(420, 154)$ kiszámítása az euklideszi algoritmussal

Hajtsunk végre sorozatos maradékos osztást addig, amíg a maradék $0$ nem lesz:
$$\begin{aligned}
420 &= 2 \cdot 154 + 112 \qquad &(420 - 308 = 112) \\
154 &= 1 \cdot 112 + 42 \qquad &(154 - 112 = 42) \\
112 &= 2 \cdot 42 + 28 \qquad &(112 - 84 = 28) \\
42 &= 1 \cdot 28 + \mathbf{14} \qquad &(42 - 28 = 14) \\
28 &= 2 \cdot 14 + 0.
\end{aligned}$$
Az utolsó nem nulla maradék a $14$, ezért:
$$\mathbf{(420, 154) = 14}.$$

### 2. A $14$ kifejezése $420$ és $154$ lineáris kombinációjaként (visszahelyettesítés)

Fejezzük ki a maradékokat a fenti egyenlőségekből alulról felfelé haladva, és helyettesítsük be őket az utolsó nem nulla maradék egyenletébe:
- Az előző lépések átrendezve:
  1. $14 = 42 - 1 \cdot 28$,
  2. $28 = 112 - 2 \cdot 42$,
  3. $42 = 154 - 1 \cdot 112$,
  4. $112 = 420 - 2 \cdot 154$.
- Haladjunk alulról felfelé:
  $$\begin{aligned}
  14 &= 42 - 28 \\
  &= 42 - (112 - 2 \cdot 42) = 3 \cdot 42 - 1 \cdot 112 \\
  &= 3 \cdot (154 - 1 \cdot 112) - 1 \cdot 112 = 3 \cdot 154 - 4 \cdot 112 \\
  &= 3 \cdot 154 - 4 \cdot (420 - 2 \cdot 154) \\
  &= \mathbf{(-4) \cdot 420 + 11 \cdot 154}.
  \end{aligned}$$

*Ellenőrzés:* $(-4) \cdot 420 + 11 \cdot 154 = -1680 + 1694 = 14$. ✓

*(Megjegyzés: ez a lineáris kombináció nem egyértelmű! Mivel $\frac{420}{14} = 30$ és $\frac{154}{14} = 11$, az összes megoldás: $u = -4 + 11t$, $v = 11 - 30t$, $t \in \mathbb{Z}$, pl. $t = 1$-re $7 \cdot 420 - 19 \cdot 154 = 2940 - 2926 = 14$.)*

::: elmelet
**Elméleti háttér és bizonyítás — az euklideszi algoritmus és a Bézout-tétel.**

**1. Tétel (Az euklideszi algoritmus helyessége):** *Ha $a = q b + r$, akkor $(a, b) = (b, r)$.*
*Bizonyítás:* Ha $d \mid a$ és $d \mid b$, akkor $d \mid a - qb = r$, tehát $d$ közös osztója $b$-nek és $r$-nek is. Megfordítva, ha $d \mid b$ és $d \mid r$, akkor $d \mid qb + r = a$, tehát $d$ közös osztója $a$-nak és $b$-nek is. Mivel a $\{a, b\}$ és $\{b, r\}$ számpárok közös osztóinak halmaza pontosan ugyanaz, a legnagyobb elemük is megegyezik! A maradékok szigorúan csökkenő nemnegatív egészek ($b > r_1 > r_2 > \dots \ge 0$), így az algoritmus véges lépésben eléri a $0$-t, és az utolsó nem nulla maradék $r_k$-ra $(r_k, 0) = r_k = (a, b)$. $\blacksquare$

**2. Tétel (Bézout-azonosság):** *Minden $a, b \in \mathbb{Z}$-re léteznek $u, v \in \mathbb{Z}$ egészek, amelyekre $ua + vb = (a, b)$.*
A kibővített euklideszi algoritmus visszafelé helyettesítése konstruktív bizonyítást ad erre a tételre (és alapja a lineáris kongruenciák, valamint az RSA-titkosítás inverzképzésének is).
:::

---

## 7. feladat

Bizonyítsuk be, hogy minden $n \in \mathbb{N}$ esetén $(2n + 1, 9n + 4) = 1$.

**Megoldás.**

Két módon is igazoljuk (mindkettő ugyanazt az alapelvet használja: az ismeretlen $n$ kiküszöbölését).

**1. bizonyítás (lineáris kombinációval):**
Jelölje $d = (2n + 1, 9n + 4)$ a két szám legnagyobb közös osztóját ($d \ge 1$).
Mivel $d \mid 2n + 1$ és $d \mid 9n + 4$, ezért $d$ osztja a két szám bármely egész együtthatós lineáris kombinációját is. Válasszuk a szorzókat úgy ($9$-et és $2$-t), hogy a $18n$ tag kiessen:
$$2(9n + 4) - 9(2n + 1) = (18n + 8) - (18n + 9) = -1.$$
Így $d \mid -1$, amiből (mivel $d \ge 1$ pozitív egész) kizárólag **$d = 1$** következik! $\blacksquare$

**2. bizonyítás (euklideszi algoritmussal):**
Alkalmazzuk a $(a, b) = (a, b - qa)$ lépést, amely csökkenti a szorzókat $n$ előtt:
$$(2n + 1,\; 9n + 4) = \big(2n + 1,\; (9n + 4) - 4(2n + 1)\big) = (2n + 1,\; n).$$
Majd vonjuk ki $n$ kétszeresét az első számból:
$$(2n + 1,\; n) = \big((2n + 1) - 2n,\; n\big) = (1,\; n) = \mathbf{1}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — az $(an + b, cn + d)$ kifejezések legnagyobb közös osztója.**

Általánosan, ha $an + b$ és $cn + d$ két lineáris kifejezés egész együtthatókkal, akkor a $c(an + b) - a(cn + d) = bc - ad$ lineáris kombináció **független $n$-től**!
- Így $d = (an + b, cn + d)$ minden $n$-re osztója a $\Delta = ad - bc$ determinánsnak!
- Ha $\Delta = \pm 1$ (mint itt: $2 \cdot 4 - 1 \cdot 9 = -1$), akkor $(an + b, cn + d) = 1$ **minden** $n \in \mathbb{Z}$-re!
- Ha $|\Delta| > 1$, akkor az lnko $\Delta$ valamelyik osztója lehet (attól függően, milyen maradékot ad $n$ modulo $|\Delta|$).
:::

---

## 8. feladat

Határozzuk meg a $(3n + 5, 2n + 3)$ és a $(n^2 + n, 2n + 1)$ értékét, ha $n$ tetszőleges pozitív egész szám.

**Megoldás.**

### 1. A $(3n + 5, 2n + 3)$ meghatározása

- **Lineáris kombinációval:**
  Szorozzuk meg az elsőt $2$-vel, a másodikat $3$-mal, hogy a $6n$ tag kiessen:
  $$3(2n + 3) - 2(3n + 5) = (6n + 9) - (6n + 10) = -1.$$
  Minden közös osztó osztja $-1$-et, így:
  $$\mathbf{(3n + 5, 2n + 3) = 1}.$$
- **Euklideszi lépésekkel (ellenőrzés):**
  $$(3n + 5, 2n + 3) = (n + 2, 2n + 3) = (n + 2, n + 1) = (1, n + 1) = 1.$$

---

### 2. A $(n^2 + n, 2n + 1)$ meghatározása

Bontsuk szorzattá az első számot: $n^2 + n = n(n + 1)$.

- **1. módszer (relatív prímség a tényezőkhöz):**
  Vizsgáljuk meg $2n + 1$ legnagyobb közös osztóját külön-külön $n$-nel és $(n + 1)$-gyel:
  1. $(n, 2n + 1) = (n, (2n + 1) - 2n) = (n, 1) = 1$,
  2. $(n + 1, 2n + 1) = (n + 1, (2n + 1) - 2(n + 1)) = (n + 1, -1) = 1$.
  Mivel $2n + 1$ relatív prím mind $n$-hez, mind $(n + 1)$-hez, ezért relatív prím a szorzatukhoz, $n(n + 1) = n^2 + n$-hez is! (Ha ugyanis lenne egy közös $p$ prímosztójuk, akkor $p \mid n(n+1) \implies p \mid n$ vagy $p \mid n + 1$, ami ellentmond annak, hogy $(n, 2n+1) = 1$ és $(n+1, 2n+1) = 1$.)
  Tehát:
  $$\mathbf{(n^2 + n, 2n + 1) = 1}.$$

- **2. módszer (közvetlen polinomiális/egész lineáris kombinációval):**
  Vegyük észre, hogy $(2n + 1)^2 = 4n^2 + 4n + 1 = 4(n^2 + n) + 1$, tehát:
  $$(2n + 1)(2n + 1) - 4(n^2 + n) = 1!$$
  Ez egyetlen sorban megadja, hogy $(n^2 + n, 2n + 1) \mid 1$, vagyis **$(n^2 + n, 2n + 1) = 1$**!

::: elmelet
**Elméleti háttér — az $(ab, c) = 1 \iff (a, c) = 1 \text{ és } (b, c) = 1$ tétel.**

**Tétel:** *Bármely $a, b, c \in \mathbb{Z}$ számokra $(ab, c) = 1$ pontosan akkor teljesül, ha $(a, c) = 1$ és $(b, c) = 1$.*
**Bizonyítás:**
- $(\implies)$ Ha $(ab, c) = 1$, akkor $a$ és $c$ minden közös osztója osztja $ab$-t és $c$-t is, így csak $\pm 1$ lehet: $(a, c) = 1$ (és ugyanígy $(b, c) = 1$).
- $(\impliedby)$ Ha $(a, c) = 1$ és $(b, c) = 1$, akkor a Bézout-tétel szerint léteznek $u_1, v_1, u_2, v_2 \in \mathbb{Z}$ úgy, hogy $u_1 a + v_1 c = 1$ és $u_2 b + v_2 c = 1$. Szorozzuk össze a két egyenletet:
  $$(u_1 u_2)(ab) + (u_1 a v_2 + v_1 u_2 b + v_1 v_2 c) c = 1.$$
  Tehát $1$ kifejezhető $ab$ és $c$ egész lineáris kombinációjaként, amiből $(ab, c) = 1$! $\blacksquare$
*(És a második módszer polinomiális háttere: $(n^2+n)$ és $(2n+1)$ polinomokként is relatív prímek $\mathbb{Q}[x]$-ben, méghozzá az eredményük $1$ maradékot ad $4$-es szorzóval $\mathbb{Z}[x]$-ben is!)*
:::

---

## 9. feladat

Határozzuk meg a $p(x) = x^4 - 2x^3 + 2x - 1$ és a $q(x) = x^3 - x^2 - x + 1$ polinomok kitüntetett közös osztóját az $\mathbb{R}[x]$ polinomgyűrűben.

**Megoldás.**

A „kitüntetett közös osztó” (kitüntetett legnagyobb közös osztó) azt az $1$ főegyütthatójú (**normált**) legnagyobb közös osztó polinomot jelenti, amely egyértelműen meghatározott $\mathbb{R}[x]$-ben. Két úton is meghatározzuk.

**1. módszer (polinomok euklideszi algoritmusával — mindig működik!):**
Osszuk el maradékosan $p(x)$-et $q(x)$-szel!
- A főtagok hányadosa: $\frac{x^4}{x^3} = x$.
  $$p(x) - x \cdot q(x) = (x^4 - 2x^3 + 2x - 1) - (x^4 - x^3 - x^2 + x) = -x^3 + x^2 + x - 1.$$
- A maradék $-x^3 + x^2 + x - 1$ főtagja $-x^3$, osztva $q(x)$ főtagjával ($x^3$): $-1$.
  $$(-x^3 + x^2 + x - 1) - (-1)(x^3 - x^2 - x + 1) = 0!$$
Tehát a maradék azonnal $0$:
$$p(x) = (x - 1) \cdot q(x) + 0.$$
Mivel $q(x)$ osztója $p(x)$-nek, és $q(x) = x^3 - x^2 - x + 1$ már **normált** ($x^3$ együtthatója $1$), a kitüntetett legnagyobb közös osztó maga $q(x)$:
$$(p, q) = \mathbf{x^3 - x^2 - x + 1}.$$

**2. módszer (gyöktényezős felbontással):**
Bontsuk szorzattá mindkét polinomot csoportosítással:
- $q(x) = (x^3 - x^2) - (x - 1) = x^2(x - 1) - (x - 1) = (x - 1)(x^2 - 1) = (x - 1)^2(x + 1)$.
- $p(x) = (x^4 - 1) - 2x(x^2 - 1) = (x^2 - 1)(x^2 + 1) - 2x(x^2 - 1) = (x^2 - 1)(x^2 - 2x + 1) = (x - 1)(x + 1)(x - 1)^2 = (x - 1)^3(x + 1)$.
Mindkét polinom szorzatában szereplő közös gyöktényezők a kisebbik multiplicitással: $(x - 1)^2 (x + 1) = x^3 - x^2 - x + 1$.

**A kitüntetett legnagyobb közös osztó:** **$(p, q) = x^3 - x^2 - x + 1 = (x - 1)^2(x + 1)$**.

::: elmelet
**Elméleti háttér — euklideszi gyűrűk és a „kitüntetett” (normált) lnko.**

1. Egy $K$ test feletti $K[x]$ polinomgyűrűben bármely $p, q \in K[x]$ ($q \neq 0$) polinomra létezik maradékos osztás ($p = kq + r$, ahol $\deg r < \deg q$). Emiatt $K[x]$-ben is működik az euklideszi algoritmus és teljesül a Bézout-tétel: $(p, q) = u(x)p(x) + v(x)q(x)$.
2. **Miért kell a „kitüntetett” jelző?** Az egész számok körében a $-d$ és $+d$ közül a pozitív $d$-t választjuk „kitüntetett” legnagyobb közös osztónak. Polinomoknál bármely $c \neq 0$ valós számmal megszorozva egy közös osztót újabb azonos fokú közös osztót kapunk (az egységek halmaza $\mathbb{R}^\times = \mathbb{R} \setminus \{0\}$). Az egyértelműség érdekében a **normált** (vagyis $1$ főegyütthatójú) közös osztót nevezzük **kitüntetett** legnagyobb közös osztónak.
:::

---

## 10. feladat

Tegyük fel, hogy az $a$ és $b$ egész számok relatív prímek, azaz $(a, b) = 1$. Határozzuk meg az $(a + b, a - b)$ legnagyobb közös osztó lehetséges értékeit.

**Megoldás.**

Jelölje $d = (a + b, a - b)$ a keresett legnagyobb közös osztót ($d \ge 1$).

1. **Felső korlát $d$-re (mely számok osztója lehet?):**
   Mivel $d \mid a + b$ és $d \mid a - b$, ezért $d$ osztja mind az összegüket, mind a különbségüket:
   $$d \mid (a + b) + (a - b) = 2a,$$
   $$d \mid (a + b) - (a - b) = 2b.$$
   Mivel $d$ közös osztója $2a$-nak és $2b$-nek, osztója a legnagyobb közös osztójuknak is:
   $$d \mid (2a, 2b).$$
   Használva a $(ca, cb) = |c| \cdot (a, b)$ tulajdonságot és az $(a, b) = 1$ feltételt:
   $$d \mid 2(a, b) = 2 \cdot 1 = 2.$$
   Mivel $d \ge 1$ pozitív osztója a $2$-nek, $d$ lehetséges értékei kizárólag **$1$ vagy $2$** lehetnek ($d \in \{1, 2\}$).

2. **Valóban előfordul-e mindkét érték? (Példák és pontos jellemzés):**
   - **$d = 1$ előfordul:** Legyen például $a = 2$, $b = 1$. Ekkor $(2, 1) = 1$, és $(2 + 1, 2 - 1) = (3, 1) = 1$. ✓
   - **$d = 2$ előfordul:** Legyen például $a = 3$, $b = 1$. Ekkor $(3, 1) = 1$, és $(3 + 1, 3 - 1) = (4, 2) = 2$. ✓
   *(Pontosabban: mivel $(a, b) = 1$, $a$ és $b$ nem lehet egyszerre páros. Ha az egyik páros, a másik páratlan, akkor $a + b$ és $a - b$ páratlanok, így $d = 1$; ha mindkettő páratlan, akkor $a + b$ és $a - b$ párosak, így $d = 2$.)*

**Az $(a + b, a - b)$ lehetséges értékei: $1$ és $2$.**

::: elmelet
**Elméleti háttér — az $(a + b, a - b)$ általánosítása tetszőleges $(a, b)$-re és lineáris transzformációkra.**

1. Ha nem tesszük fel, hogy $(a, b) = 1$, pontosan ugyanez a levezetés megmutatja, hogy $(a + b, a - b)$ mindig vagy $(a, b)$, vagy $2(a, b)$!
2. Általánosan, ha $u = p a + q b$ és $v = r a + s b$ (egész $p, q, r, s$ együtthatókkal), akkor $\Delta = ps - qr$ determinánssal kifejezhető:
   $$\Delta a = s u - q v, \qquad \Delta b = -r u + p v.$$
   Így $(u, v) \mid (\Delta a, \Delta b) = |\Delta| (a, b)$! Itt $u = a + b, v = a - b$ esetén a mátrix $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$ determinánsa $\Delta = -2$, pontosan ezért lehet a közös osztó legfeljebb $2$-szerese $(a, b)$-nek!
:::

---

## 11. feladat

Keressük meg az összes olyan $x, y$ természetes számokból álló párt, amelyekre a legkisebb közös többszörös és a legnagyobb közös osztó értéke: $[x, y] = 168$ és $(x, y) = 14$.

**Megoldás.**

*(Mivel $[x, y] = 168 > 0$, sem $x$, sem $y$ nem lehet $0$, tehát $x, y \in \mathbb{N}^+$.)*

1. **Átírás relatív prím változókra:**
   Mivel $(x, y) = 14$, az $x$ és $y$ számok kiemelhető közös osztója pontosan $14$, vagyis felírhatók:
   $$x = 14a, \qquad y = 14b, \qquad \text{ahol } a, b \in \mathbb{N}^+ \text{ és } \mathbf{(a, b) = 1}.$$
   *(Az $(a, b) = 1$ feltétel nélkülözhetetlen: ha $a$-nak és $b$-nek lenne $1$-nél nagyobb közös osztója, akkor $(x, y)$ nagyobb lenne $14$-nél!)*

2. **A legkisebb közös többszörös feltétele:**
   Használjuk a $[14a, 14b] = 14 [a, b]$ és a relatív prím számokra érvényes $[a, b] = ab$ összefüggést (vagy az $(x, y)[x, y] = xy$ tételt):
   $$[x, y] = 14ab = 168 \implies ab = \frac{168}{14} = 12.$$

3. **A $12$ szorzatfelbontásai relatív prím tényezőkre:**
   Soroljuk fel $12$ összes pozitív osztópárját ($ab = 12$), és tartsuk meg csak azokat, amelyekre $(a, b) = 1$:
   - $a = 1, b = 12$: $(1, 12) = 1$ ✓ $\implies x = 14 \cdot 1 = 14,\; y = 14 \cdot 12 = 168$.
   - $a = 2, b = 6$: $(2, 6) = 2 \neq 1$ ✗ *(ez $(x, y) = 28$-at és $[x, y] = 84$-et adna!)*.
   - $a = 3, b = 4$: $(3, 4) = 1$ ✓ $\implies x = 14 \cdot 3 = 42,\; y = 14 \cdot 4 = 56$.
   - $a = 4, b = 3$: $(4, 3) = 1$ ✓ $\implies x = 56,\; y = 42$.
   - $a = 6, b = 2$: $(6, 2) = 2 \neq 1$ ✗.
   - $a = 12, b = 1$: $(12, 1) = 1$ ✓ $\implies x = 168,\; y = 14$.

*Ellenőrzés $(42, 56)$-ra:* $42 = 2 \cdot 3 \cdot 7$, $56 = 2^3 \cdot 7$, így $(42, 56) = 2 \cdot 7 = 14$ és $[42, 56] = 2^3 \cdot 3 \cdot 7 = 168$. ✓

**A keresett $(x, y)$ párok:**
$$(x, y) \in \big\{(14, 168),\; (168, 14),\; (42, 56),\; (56, 42)\big\}.$$

::: elmelet
**Elméleti háttér és bizonyítás — az $(x, y) \cdot [x, y] = xy$ tétel és a megoldáspárok száma.**

1. **Tétel:** *Minden $x, y \in \mathbb{N}^+$ számra $(x, y) \cdot [x, y] = xy$.*
   *Bizonyítás a kanonikus prímfelbontásból:* Legyen $x = \prod_i p_i^{\alpha_i}$ és $y = \prod_i p_i^{\beta_i}$ ($\alpha_i, \beta_i \ge 0$). Ekkor minden $p_i$ prímre:
   $$v_{p_i}\big((x, y)\big) = \min(\alpha_i, \beta_i), \qquad v_{p_i}\big([x, y]\big) = \max(\alpha_i, \beta_i).$$
   Mivel két szám minimumának és maximumának összege megegyezik a két szám összegével ($\min(\alpha_i, \beta_i) + \max(\alpha_i, \beta_i) = \alpha_i + \beta_i$), minden $p_i$-re ugyanaz a kitevő szerepel $(x, y)[x, y]$-ban és $xy$-ban! $\blacksquare$
2. **Hány megoldása van az $(x, y) = d$, $[x, y] = m$ rendszernek?**
   Ha $d \nmid m$, akkor $0$ megoldás. Ha $d \mid m$, és $k = \omega(m/d)$ a $\frac{m}{d}$ hányados különböző prímosztóinak száma, akkor pontosan $2^k$ darab rendezett $(x, y)$ megoldás van (minden prímhatványt egyben kell $a$-ba vagy $b$-be tenni)! Itt $\frac{168}{14} = 12 = 2^2 \cdot 3$, $k = 2$, tehát $2^2 = 4$ megoldás létezik!
:::

---

## 12. feladat

Mely pozitív egész $n$ számok esetén teljesül, hogy $n + 3 \mid n^2 + 7$?

**Megoldás.**

A feladat trükkje, hogy a változós $n^2 + 7$ kifejezést maradékosan elosztjuk az $n + 3$ polinommal, így az $n$-től függő oszthatóság egy **konstans** oszthatóságára redukálódik!

Osszuk el $n^2 + 7$-et $(n + 3)$-mal (vagy használjunk szorzat-kiegészítést):
$$n^2 + 7 = (n^2 - 9) + 16 = (n - 3)(n + 3) + 16.$$
*(Ellenőrzés: $(n + 3)(n - 3) + 16 = n^2 - 9 + 16 = n^2 + 7$.)*

Mivel az $(n - 3)(n + 3)$ tag mindig osztható $(n + 3)$-mal, az összeg pontosan akkor osztható $(n + 3)$-mal, ha a maradék is osztható $(n + 3)$-mal:
$$n + 3 \mid n^2 + 7 \iff n + 3 \mid 16.$$

Mivel $n \in \mathbb{N}^+$ ($n \ge 1$) pozitív egész, az $n + 3$ osztóra teljesül:
$$n + 3 \ge 1 + 3 = 4.$$
Soroljuk fel a $16$ összes olyan pozitív osztóját, amely legalább $4$ (a $16$ összes pozitív osztója: $1, 2, 4, 8, 16$):
- $n + 3 = 4 \implies \mathbf{n = 1}$,
- $n + 3 = 8 \implies \mathbf{n = 5}$,
- $n + 3 = 16 \implies \mathbf{n = 13}$.

*Ellenőrzés:*
- $n = 1$: $n + 3 = 4$, $n^2 + 7 = 8$, és $4 \mid 8$. ✓
- $n = 5$: $n + 3 = 8$, $n^2 + 7 = 32$, és $8 \mid 32$. ✓
- $n = 13$: $n + 3 = 16$, $n^2 + 7 = 176 = 16 \cdot 11$, és $16 \mid 176$. ✓

**A keresett pozitív egész számok:** **$n \in \{1, 5, 13\}$**.

::: elmelet
**Elméleti háttér — az $n + c \mid P(n)$ feladatok univerzális módszere (maradéktétel).**

Bármely $P(n) \in \mathbb{Z}[n]$ egész együtthatós polinomot elosztva $(n - a)$-val (itt $a = -3$), a Bézout-féle maradéktétel szerint:
$$P(n) = (n - a)Q(n) + P(a),$$
ahol $Q(n) \in \mathbb{Z}[n]$ egész együtthatós hányadospolinom, $P(a) \in \mathbb{Z}$ pedig egész konstans!
Ezért **minden** $n \neq a$ egészre:
$$n - a \mid P(n) \iff n - a \mid P(a)!$$
Így ha $P(a) \neq 0$, a feladat mindig véges sok lépésben megoldható a $P(a)$ konstans osztóinak megkeresésével! (Itt $a = -3$, $P(-3) = (-3)^2 + 7 = 16$.)
*(Ha $P(a) = 0$ volna, akkor $(n - a)$ azonosan osztja $P(n)$-et, tehát minden $n \neq a$ megoldás lenne.)*
:::

---

## 13. feladat

Melyik igaz az alábbi állítások közül:

(1) Ha $d \mid 7x + 2y$ és $d \mid 3x + y$, akkor $d \mid x$ és $d \mid y$.

(2) Ha $d \mid 4x + 3y$ és $d \mid 2x + y$, akkor $d \mid x$ és $d \mid y$.

**Megoldás.**

*(Megjegyzés: $d, x, y \in \mathbb{Z}$ egész számok.)*

### (1) **IGAZ**
Fejezzük ki $x$-et és $y$-t a $7x + 2y$ és $3x + y$ kifejezések **egész együtthatós** lineáris kombinációjaként (kiküszöböléssel):
- **Az $y$ kiküszöbölése ($x$ kifejezése):**
  $$(7x + 2y) - 2(3x + y) = 7x + 2y - 6x - 2y = x.$$
  Mivel $d \mid 7x + 2y$ és $d \mid 3x + y$, ezért $d$ osztja a lineáris kombinációjukat, vagyis **$d \mid x$**.
- **Az $x$ kiküszöbölése ($y$ kifejezése):**
  $$7(3x + y) - 3(7x + 2y) = 21x + 7y - 21x - 6y = y.$$
  Ugyanezért **$d \mid y$** is teljesül! $\blacksquare$

*(Még rövidebben: ha már tudjuk, hogy $d \mid x$, akkor $d \mid (3x + y) - 3x = y$ is azonnal adódik!)*

---

### (2) **HAMIS**
Számítsuk ki az együtthatók által alkotott $2 \times 2$-es mátrix determinánsát:
$$\begin{vmatrix} 4 & 3 \\ 2 & 1 \end{vmatrix} = 4 \cdot 1 - 3 \cdot 2 = -2.$$
Mivel $|\det| = 2 \neq 1$, a $d = 2$ osztó „átcsúszhat” az állításon! Keressünk ellenpéldát $d = 2$-vel:
- **Ellenpélda:** Legyen **$d = 2$, $x = 1$, $y = 0$**.
  Ekkor:
  - $4x + 3y = 4 \cdot 1 + 3 \cdot 0 = 4$, amely osztható $2$-vel ($2 \mid 4$),
  - $2x + y = 2 \cdot 1 + 0 = 2$, amely szintén osztható $2$-vel ($2 \mid 2$),
  - ugyanakkor $2 \nmid x = 1$!
  *(Vagy ha nem nulla $y$-t szeretnénk: $d = 2$, $x = 1$, $y = 2$-re $4x + 3y = 10$ és $2x + y = 4$ is páros, mégsem osztható $x = 1$ kettővel.)*

::: elmelet
**Elméleti háttér — unimoduláris mátrixok ($SL_2(\mathbb{Z})$ / $GL_2(\mathbb{Z})$) és az egész invertálhatóság.**

Tekintsük az $\begin{pmatrix} u \\ v \end{pmatrix} = \begin{pmatrix} a & b \\ c & e \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = M \begin{pmatrix} x \\ y \end{pmatrix}$ leképezést egész számokon!
- Ha $d \mid x$ és $d \mid y$, akkor nyilván $d \mid u$ és $d \mid v$ (mert $u, v$ egész lineáris kombinációi $x$-nek és $y$-nak).
- **Mikor igaz a fordítottja minden $d, x, y$-ra?** Pontosan akkor, ha $x$ és $y$ is kifejezhető $u$-ból és $v$-ből **egész** együtthatókkal, vagyis az $M^{-1}$ inverz mátrix **egész elemű**!
- A 8. feladatsor 10. feladatából ismert tétel szerint egy egész elemű $M$ mátrix inverze pontosan akkor egész elemű, ha **$\det M = \pm 1$** (ilyenkor $M$ **unimoduláris**):
  - Az (1) esetben $\det\begin{pmatrix} 7 & 2 \\ 3 & 1 \end{pmatrix} = 7 - 6 = 1$, így $M^{-1} = \begin{pmatrix} 1 & -2 \\ -3 & 7 \end{pmatrix}$ egész!
  - A (2) esetben $\det\begin{pmatrix} 4 & 3 \\ 2 & 1 \end{pmatrix} = -2$, így $M^{-1} = \begin{pmatrix} -1/2 & 3/2 \\ 1 & -2 \end{pmatrix}$ tört elemű, és minden $d \mid \det M$ ($d = 2$) esetén adódik ellenpélda (egyszerűen válasszuk $x, y$-t úgy, hogy $(x, y)^T$ nem egész, hanem a fele valamely egész vektornak, ill. $M^{-1}\begin{pmatrix} 2 \\ 0 \end{pmatrix}$... pontosabban $(u, v)^T = (4, 2)^T \implies (x, y)^T = (1, 0)^T$!).
:::

---

## 14. feladat

Legyen $F_n$ az $n$-edik Fibonacci-szám ($F_1 = 1$, $F_2 = 1$, $F_{n+1} = F_n + F_{n-1}$). Igazoljuk, hogy tetszőleges $n \ge 1$ egész számra $(F_n, F_{n+1}) = 1$.

**Megoldás.**

Két elegáns bizonyítást adunk: az egyik az euklideszi algoritmus és a teljes indukció kombinációja, a másik egy közvetlen algebrai azonosság.

**1. bizonyítás (euklideszi lépéssel és teljes indukcióval $n \ge 1$-re):**
- **Alapeset ($n = 1$):** $(F_1, F_2) = (1, 1) = 1$, igaz.
- **Indukciós lépés ($n \to n + 1$):** Tegyük fel, hogy valamely $n \ge 1$-re már igaz, hogy $(F_n, F_{n+1}) = 1$.
  Vizsgáljuk a $(F_{n+1}, F_{n+2})$ legnagyobb közös osztót! A Fibonacci-rekurzió szerint $F_{n+2} = F_{n+1} + F_n$, így az $(a, b) = (a, b - a)$ euklideszi lépést alkalmazva:
  $$(F_{n+1},\; F_{n+2}) = (F_{n+1},\; F_{n+2} - F_{n+1}) = (F_{n+1},\; F_n) = (F_n,\; F_{n+1}).$$
  Az indukciós feltevés szerint ez pontosan $1$!
  *(Vagy rövidebben, ellentmondással: ha lenne egy $d > 1$ közös osztója $F_n$-nek és $F_{n+1}$-nek, akkor a rekurzióból visszafelé lépkedve $d \mid F_{n+1} - F_n = F_{n-1}$, majd $d \mid F_{n-2}$, $\dots$, végül $d \mid F_1 = 1$, ami lehetetlen!)*

A teljes indukció elve alapján minden $n \ge 1$-re $(F_n, F_{n+1}) = 1$. $\blacksquare$

**2. bizonyítás (Cassini-azonossággal):**
Tekintsük a $Q = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ Fibonacci-mátrixot! Indukcióval könnyen ellenőrizhető, hogy minden $n \ge 1$-re:
$$Q^n = \begin{pmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{pmatrix} \qquad (F_0 = 0).$$
Vegyük mindkét oldal determinánsát! Mivel $\det Q = 1 \cdot 0 - 1 \cdot 1 = -1$ és $\det(Q^n) = (\det Q)^n$:
$$F_{n+1} F_{n-1} - F_n^2 = (-1)^n.$$
Mivel $1$ vagy $-1$ kifejezhető $F_n$ és $F_{n+1}$ egész együtthatós lineáris kombinációjaként ($F_{n-1} \cdot F_{n+1} - F_n \cdot F_n = \pm 1$), bármely közös osztójuk osztja $1$-et, így $(F_n, F_{n+1}) = 1$. $\blacksquare$

::: elmelet
**Elméleti háttér — az euklideszi algoritmus legrosszabb esete (Lamé tétele).**

Figyeljük meg, mi történik, ha két egymást követő Fibonacci-számon, $F_{n+1}$-en és $F_n$-en futtatjuk az euklideszi algoritmust ($n \ge 3$):
$$F_{n+1} = 1 \cdot F_n + F_{n-1}, \qquad F_n = 1 \cdot F_{n-1} + F_{n-2}, \qquad \dots, \qquad F_3 = 1 \cdot F_2 + F_1.$$
Minden egyes hányados a lehető legkisebb, azaz **$1$**, így a maradékok a lehető leglassabban csökkennek!
**Lamé tétele (1844):** Ha $(a, b)$ ($a > b > 0$) kiszámításához az euklideszi algoritmus $k$ osztási lépést igényel, akkor szükségképpen $a \ge F_{k+2}$ és $b \ge F_{k+1}$! Ez azt jelenti, hogy a lépések száma legfeljebb a kisebbik szám tízes számrendszerbeli számjegyszámának $5$-szöröse ($O(\log b)$), és a Fibonacci-számok adják az algoritmus **legrosszabb (leglassabb) bemeneteit**.
:::

---

## 15. feladat

Bizonyítsuk be, hogy ha $p \ge 5$ prímszám, akkor a $p^2 - 1$ kifejezés osztható 24-gyel.

**Megoldás.**

Bontsuk fel a $24$-et két relatív prím tényezőre:
$$24 = 8 \cdot 3, \qquad (8, 3) = 1.$$
Elég külön-külön belátnunk, hogy $8 \mid p^2 - 1$ és $3 \mid p^2 - 1$.

Bontsuk szorzattá a kifejezést: $p^2 - 1 = (p - 1)(p + 1)$.

1. **Oszthatóság $8$-cal:**
   Mivel $p \ge 5$ prímszám, biztosan **páratlan** ($p \neq 2$).
   Ezért a $p - 1$ és a $p + 1$ **két egymást követő páros egész szám**. Két szomszédos páros szám közül pontosan az egyik csak $2$-vel osztható, a másik viszont **$4$-gyel is osztható**! (Hiszen $p$ mod $4$ vagy $1$, ekkor $4 \mid p - 1$ és $2 \mid p + 1$; vagy $3$, ekkor $2 \mid p - 1$ és $4 \mid p + 1$.)
   Ezért szorzatuk osztható $2 \cdot 4 = 8$-cal:
   $$8 \mid (p - 1)(p + 1) = p^2 - 1.$$

2. **Oszthatóság $3$-mal:**
   Tekintsük a $p - 1,\; p,\; p + 1$ három egymást követő egész számot. Három szomszédos egész közül pontosan egy osztható $3$-mal.
   Mivel $p \ge 5$ prímszám, $p$ **nem** osztható $3$-mal ($3 \nmid p$). Ezért vagy $p - 1$, vagy $p + 1$ osztható $3$-mal, következésképpen szorzatuk is:
   $$3 \mid (p - 1)(p + 1) = p^2 - 1.$$

Mivel $8 \mid p^2 - 1$, $3 \mid p^2 - 1$ és $(8, 3) = 1$, a szorzatuk is osztja: **$24 \mid p^2 - 1$**. $\blacksquare$

*(Alternatív bizonyítás modulo $6$: minden $p \ge 5$ prím relatív prím $6$-hoz, így $6$-tal osztva csak $1$ vagy $5 \equiv -1$ maradékot adhat: $p = 6k \pm 1$. Ekkor $p^2 - 1 = (6k \pm 1)^2 - 1 = 36k^2 \pm 12k = 12k(3k \pm 1)$. Mivel $k$ és $3k \pm 1$ ellentétes paritásúak, egyikük páros, tehát $2 \mid k(3k \pm 1)$, amiből $24 \mid 12k(3k \pm 1) = p^2 - 1$!)*

::: elmelet
**Elméleti háttér — az $\mathbb{Z}_{24}^\times$ egységcsoport különleges tulajdonsága.**

Miért teljesül $p^2 \equiv 1 \pmod{24}$ *minden* $(p, 24) = 1$ számra (nemcsak prímekre!)?
Nézzük meg a $24$-hez relatív prím maradékosztályokat ($\varphi(24) = \varphi(8)\varphi(3) = 4 \cdot 2 = 8$ darab):
$$\mathbb{Z}_{24}^\times = \{\pm 1,\; \pm 5,\; \pm 7,\; \pm 11\}.$$
Számoljuk ki minden elem négyzetét modulo $24$:
$$(\pm 1)^2 = 1,\quad (\pm 5)^2 = 25 \equiv 1,\quad (\pm 7)^2 = 49 \equiv 1,\quad (\pm 11)^2 = 121 \equiv 1 \pmod{24}!$$
Vagyis a $\mathbb{Z}_{24}^\times$ csoportban **minden egyes elem rendje legfeljebb $2$** ($\mathbb{Z}_{24}^\times \cong \mathbb{Z}_2 \times \mathbb{Z}_2 \times \mathbb{Z}_2$)! És a $24$ a **legnagyobb** olyan modulus, amelyre minden redukált maradékosztály négyzete $1$!
:::

---

## 16. feladat

Igazoljuk, hogy egy pozitív egész szám pozitív osztóinak száma pontosan akkor páratlan, ha a szám egy egész szám négyzete.

**Megoldás.**

Két teljesen különböző, egyaránt nagyon fontos bizonyítási módot mutatunk be!

**1. bizonyítás (osztópárosítással — elemi, prímtényezős felbontás nélkül):**
Legyen $n \in \mathbb{N}^+$. Jelölje $D(n) = \{d \in \mathbb{N}^+ : d \mid n\}$ az $n$ pozitív osztóinak halmazát.
Rendeljük hozzá minden $d \in D(n)$ osztóhoz az $\frac{n}{d}$ osztót ($f(d) = \frac{n}{d}$).
- Ez a leképezés **önmaga inverze** (involúció), mert $f(f(d)) = \frac{n}{n/d} = d$.
- Mikor képez egy $d$ osztó párt *önmagával* (azaz mikor fixpontja $f$-nek)?
  $$d = \frac{n}{d} \iff d^2 = n.$$
  Nyilvánvalóan legfeljebb egyetlen pozitív $d$ lehet ilyen (a $\sqrt{n}$)!
- A többi ($d \neq \frac{n}{d}$) osztó mind **kételemű párokba** $\{d, \frac{n}{d}\}$ rendeződik, így ezek száma biztosan **páros**.

Következésképpen $|D(n)|$:
- **páratlan**, ha létezik fixpont ($d^2 = n$), vagyis ha $n$ **négyzetszám** ($|D(n)| = 2k + 1$),
- **páros**, ha nincs fixpont, vagyis ha $n$ **nem négyzetszám** ($|D(n)| = 2k$). $\blacksquare$

**2. bizonyítás (a $d(n)$ osztószám-függvény képletével):**
Ha $n = 1$, akkor $1 = 1^2$ négyzetszám és $d(1) = 1$ páratlan. Ha $n > 1$, írjuk fel a kanonikus prímfelbontását:
$$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k} \qquad (\alpha_i \ge 1).$$
Egy pozitív $d$ pontosan akkor osztja $n$-et, ha $d = p_1^{\beta_1} \cdots p_k^{\beta_k}$, ahol minden $i$-re $0 \le \beta_i \le \alpha_i$. Mivel minden $\beta_i$ kitevőre $(\alpha_i + 1)$ lehetőség van egymástól függetlenül, az osztók száma:
$$d(n) = (\alpha_1 + 1)(\alpha_2 + 1) \cdots (\alpha_k + 1).$$
Egy egész számokból álló szorzat pontosan akkor páratlan, ha **minden egyes tényezője páratlan**:
$$d(n) \text{ páratlan} \iff \forall i:\; \alpha_i + 1 \text{ páratlan} \iff \forall i:\; \alpha_i \text{ páros}.$$
Márpedig egy $n = \prod_{i=1}^k p_i^{\alpha_i}$ szám pontosan akkor négyzetszám ($n = m^2$), ha minden prímkitevője páros ($\alpha_i = 2\gamma_i$, ekkor $m = \prod_{i=1}^k p_i^{\gamma_i}$)! $\blacksquare$

::: elmelet
**Elméleti háttér — az $100$ zárt szekrény klasszikus feladata és az involúció elve.**

1. **A szekrényes feladat:** Egy folyosón $1$-től $N$-ig számozott $N$ darab zárt szekrény áll. Az 1. tanuló minden szekrényt kinyit, a 2. minden 2.-on fordít egyet, a 3. minden 3.-on, és így tovább $N$-ig. Mely szekrények maradnak nyitva a végén? A $k$-adik szekrényhez pontosan annyiszor nyúlnak hozzá, ahány pozitív osztója van $k$-nak ($d(k)$)! Mivel kezdetben zárva voltak, pontosan azok maradnak nyitva, amelyeknél $d(k)$ páratlan — vagyis pontosan a **négyzetszámok** ($1, 4, 9, 16, \dots$)!
2. **Az involúció elve:** A számelmélet egyik legszebb bizonyítási sémája (pl. Wilson-tétel: $(p-1)! \equiv -1 \pmod p$ párosítással $x \leftrightarrow x^{-1}$, vagy Zagier 1-mondatos bizonyítása Fermat kétnégyzet-tételére!).
:::

---

## 17. feladat

Igazoljuk a Legendre-formulát, vagyis hogy a $p$ prímszám kitevője az $n!$ prímtényezős felbontásában
$$v_p(n!) = \sum_{k=1}^{\infty} \left\lfloor \frac{n}{p^k} \right\rfloor.$$
Ezt felhasználva lássuk be a $v_p(n!) < \frac{n}{p-1}$ egyenlőtlenséget.

**Megoldás.**

*(Megjegyzés: az $n \in \mathbb{N}^+$ eset érdekes; $n = 0$-ra $0! = 1$, $v_p(1) = 0$, itt a szigorú egyenlőtlenség helyett $0 = 0$ állna, így a $v_p(n!) < \frac{n}{p-1}$ becslést $n \ge 1$ pozitív egészekre igazoljuk.)*

### 1. A Legendre-formula bizonyítása

Az $n! = 1 \cdot 2 \cdots n$ szorzatban a $p$ prímszám kitevője az egyes tényezőkben szereplő $p$-kitevők összege (hiszen $v_p(ab) = v_p(a) + v_p(b)$):
$$v_p(n!) = \sum_{m=1}^{n} v_p(m).$$

Tekintsük bármely $m \in \{1, 2, \dots, n\}$ számra a $v_p(m)$ értéket! Ha $v_p(m) = r$, akkor a $p^1, p^2, \dots, p^r$ prímhatványok mind osztják $m$-et, míg $p^{r+1}, p^{r+2}, \dots$ már nem osztják. Tehát $v_p(m)$ pontosan megegyezik azon $k \ge 1$ pozitív egészek számával, amelyekre $p^k \mid m$:
$$v_p(m) = \sum_{\substack{k \ge 1 \\ p^k \mid m}} 1.$$

Cseréljük fel az összegzés sorrendjét (**kettős leszámlálás**): ahelyett, hogy először $m$-et rögzítenénk és $k$-t számolnánk, rögzítsük először $k \ge 1$-et, és számoljuk össze, hány $m \in \{1, 2, \dots, n\}$ szám osztható $p^k$-nal!
$$v_p(n!) = \sum_{m=1}^{n} \sum_{\substack{k \ge 1 \\ p^k \mid m}} 1 = \sum_{k=1}^{\infty} \sum_{\substack{1 \le m \le n \\ p^k \mid m}} 1 = \sum_{k=1}^{\infty} \#\big\{1 \le m \le n : p^k \mid m\big\}.$$

Az $1, 2, \dots, n$ számok között a $p^k$ pozitív többszörösei a $1 \cdot p^k,\; 2 \cdot p^k,\; \dots,\; q \cdot p^k$ számok, ahol $q$ a legnagyobb olyan egész, hogy $q p^k \le n \iff q \le \frac{n}{p^k}$, vagyis pontosan **$q = \left\lfloor \frac{n}{p^k} \right\rfloor$** darab ilyen $m$ létezik!
*(Ha $p^k > n$, akkor $\left\lfloor \frac{n}{p^k} \right\rfloor = 0$, tehát az összeg valójában véges, csak $k \le \lfloor \log_p n \rfloor$-ig tartalmaz nem nulla tagokat.)*

Ezzel igazoltuk a Legendre-formulát:
$$v_p(n!) = \sum_{k=1}^{\infty} \left\lfloor \frac{n}{p^k} \right\rfloor. \qquad \blacksquare$$

---

### 2. A $v_p(n!) < \frac{n}{p - 1}$ egyenlőtlenség bizonyítása

Legyen $n \ge 1$. Jelölje $K \ge 0$ a legnagyobb egész számot, amelyre $p^K \le n$ (tehát minden $k > K$-ra $\left\lfloor \frac{n}{p^k} \right\rfloor = 0$).
Mivel minden valós számra $\lfloor x \rfloor \le x$, és a végtelen mértani sor minden további ($k > K$) tagja szigorúan pozitív ($\frac{n}{p^k} > 0$), egy szigorú becslést kapunk:
$$v_p(n!) = \sum_{k=1}^{K} \left\lfloor \frac{n}{p^k} \right\rfloor \le \sum_{k=1}^{K} \frac{n}{p^k} < \sum_{k=1}^{\infty} \frac{n}{p^k}.$$

Számoljuk ki a jobb oldalon álló konvergens (mivel $0 < \frac{1}{p} \le \frac{1}{2} < 1$) végtelen mértani sor összegét (első tag $a_1 = \frac{n}{p}$, hányados $q = \frac{1}{p}$):
$$\sum_{k=1}^{\infty} \frac{n}{p^k} = \frac{\frac{n}{p}}{1 - \frac{1}{p}} = \frac{\frac{n}{p}}{\frac{p - 1}{p}} = \frac{n}{p - 1}.$$
Összevetve a két lépést:
$$v_p(n!) < \frac{n}{p - 1}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — Legendre másik (számjegyes) képlete: $v_p(n!) = \frac{n - s_p(n)}{p - 1}$!**

A fenti egyenlőtlenség még élesebben is megfogalmazható! Írjuk fel az $n$ számot $p$-es számrendszerben: $n = \sum_{j=0}^K d_j p^j$ ($0 \le d_j \le p - 1$), és jelölje $s_p(n) = \sum_{j=0}^K d_j$ az $n$ számjegyeinek összegét a $p$-es számrendszerben!
Ekkor $\left\lfloor \frac{n}{p^k} \right\rfloor = \sum_{j=k}^K d_j p^{j-k}$, így kiszámolva az összeget:
$$v_p(n!) = \sum_{k=1}^K \sum_{j=k}^K d_j p^{j-k} = \sum_{j=1}^K d_j \sum_{k=1}^j p^{j-k} = \sum_{j=0}^K d_j \frac{p^j - 1}{p - 1} = \frac{\sum d_j p^j - \sum d_j}{p - 1} = \frac{n - s_p(n)}{p - 1}!$$
Mivel $n \ge 1 \implies s_p(n) \ge 1$, ebből azonnal adódik az élesebb $v_p(n!) \le \frac{n - 1}{p - 1} < \frac{n}{p - 1}$ egyenlőtlenség is! (Speciálisan $p = 2$-re $v_2(n!) = n - s_2(n)$, tehát $v_2(n!) = n - 1$ pontosan akkor, ha $n$ kettőhatvány!)
:::

---

## 18. feladat

Lássuk be, hogy minden $x \ge 1$ valós számra fennáll a
$$\sum_{n \le x} \frac{1}{n} < \prod_{p \le x} \left(1 - \frac{1}{p}\right)^{-1}$$
egyenlőtlenség, ahol a szorzat az $x$-nél nem nagyobb prímszámokon fut végig.

**Megoldás.**

*(Pontosítás a kis $x$ értékekre: ha $1 \le x < 2$, akkor nincs $x$-nél nem nagyobb prím, így a jobb oldalon egy üres szorzat áll, amelynek értéke megállapodás szerint $1$, míg a bal oldalon $\sum_{n \le x} \frac{1}{n} = \frac{1}{1} = 1$, tehát $1 \le x < 2$-re **egyenlőség** áll fenn ($1 = 1$). A szigorú egyenlőtlenség minden **$x \ge 2$** valós számra igaz; az alábbiakban belátjuk $\le$-t minden $x \ge 1$-re, és $<$-t minden $x \ge 2$-re.)*

1. **A szorzat tényezőinek sorba fejtése:**
   Legyenek $p_1 < p_2 < \dots < p_r$ az $x$-nél nem nagyobb prímszámok ($x \ge 2$-re $r \ge 1$).
   Minden $p_i$ prímre $0 < \frac{1}{p_i} < 1$, ezért a $\left(1 - \frac{1}{p_i}\right)^{-1} = \frac{1}{1 - 1/p_i}$ tényező egy abszolút konvergens végtelen mértani sor összegeként írható fel:
   $$\left(1 - \frac{1}{p_i}\right)^{-1} = \sum_{k_i = 0}^{\infty} \frac{1}{p_i^{k_i}} = 1 + \frac{1}{p_i} + \frac{1}{p_i^2} + \frac{1}{p_i^3} + \dots$$

2. **A véges sok sor összeszorzása és a számelmélet alaptétele:**
   Mivel csak **véges sok** ($r$ darab) pozitív tagú, abszolút konvergens sort szorzunk össze, a zárójelek tagonkénti felbontásával (Cauchy-szorzat / disztributivitás) az összegek felcserélhetők:
   $$\prod_{i=1}^{r} \left(1 - \frac{1}{p_i}\right)^{-1} = \prod_{i=1}^{r} \left(\sum_{k_i = 0}^{\infty} \frac{1}{p_i^{k_i}}\right) = \sum_{k_1=0}^{\infty} \sum_{k_2=0}^{\infty} \dots \sum_{k_r=0}^{\infty} \frac{1}{p_1^{k_1} p_2^{k_2} \cdots p_r^{k_r}}.$$
   Jelölje $S_x$ azon pozitív egész számok halmazát, amelyek minden prímtényezője $\le x$ (vagyis pontosan a $p_1^{k_1} \cdots p_r^{k_r}$ alakú számok, $k_i \ge 0$; az $1$ az összes $k_i = 0$-hoz tartozik).
   A **számelmélet alaptétele** (az egyértelmű prímtényezős felbontás) miatt minden $m \in S_x$ szám **pontosan egyféle** $(k_1, \dots, k_r)$ kitevő-tuple-höz tartozik! Így a jobb oldal nem más, mint:
   $$\prod_{p \le x} \left(1 - \frac{1}{p}\right)^{-1} = \sum_{m \in S_x} \frac{1}{m}.$$

3. **Az egyenlőtlenség levezetése ($x \ge 2$ esetén szigorú):**
   Bármely $1 \le n \le x$ pozitív egész szám minden prímosztója legfeljebb akkora, mint maga a szám, tehát $\le n \le x$! Következésképpen minden $n \le x$ pozitív egész eleme az $S_x$ halmaznak:
   $$\{1, 2, \dots, \lfloor x \rfloor\} \subseteq S_x.$$
   Mivel az összeg minden tagja pozitív ($\frac{1}{m} > 0$), a részhalmazon vett összeg nem lehet nagyobb a teljes összegnél:
   $$\sum_{n \le x} \frac{1}{n} \le \sum_{m \in S_x} \frac{1}{m} = \prod_{p \le x} \left(1 - \frac{1}{p}\right)^{-1}.$$
   Ha $x \ge 2$, akkor az $S_x$ halmaz tartalmazza például a $2^k$ számokat minden $k \ge 1$-re, amelyek közül végtelen sok (pl. az összes elég nagy $2^k > x$) nem tartozik $\{1, \dots, \lfloor x \rfloor\}$-hez! Ezek pozitív $\frac{1}{2^k} > 0$ tagokkal növelik a jobb oldalt, így az egyenlőtlenség **szigorú**:
   $$\sum_{n \le x} \frac{1}{n} < \prod_{p \le x} \left(1 - \frac{1}{p}\right)^{-1} \qquad (\forall\, x \ge 2). \quad \blacksquare$$

::: elmelet
**Elméleti háttér — az Euler-féle szorzatformula és a prímszámok végtelensége (sőt, $\sum \frac{1}{p} = \infty$).**

Ez a feladat **Euler (1737) híres bizonyításának** kulcslépése arra, hogy a prímszámok reciprokösszege divergens (ami sokkal erősebb Eukleidész tételénél, és bizonyítja, hogy a prímek „sűrűbbek”, mint a négyzetszámok, hiszen $\sum \frac{1}{n^2} < \infty$):
1. Mivel a harmonikus sor divergens ($\lim_{x\to\infty} \sum_{n \le x} \frac{1}{n} = \infty$), a fenti egyenlőtlenségből következik, hogy $\lim_{x\to\infty} \prod_{p \le x} (1 - 1/p)^{-1} = \infty$ (tehát máris látszik, hogy végtelen sok prím van!).
2. Vegyük a logaritmusát ($-\ln(1 - t) = t + \frac{t^2}{2} + \frac{t^3}{3} + \dots < t + t^2$, ha $0 < t \le \frac{1}{2}$):
   $$\ln\left(\sum_{n \le x} \frac{1}{n}\right) < \sum_{p \le x} -\ln\left(1 - \frac{1}{p}\right) < \sum_{p \le x} \frac{1}{p} + \sum_{p \le x} \frac{1}{p^2}.$$
   Mivel $\sum_p \frac{1}{p^2} < \sum_{n=2}^\infty \frac{1}{n^2} < 1$ korlátos, de a bal oldal $\to \infty$, ebből azonnal adódik:
   $$\sum_{p} \frac{1}{p} = \infty!$$
3. Az egyenlet $\sum_{n=1}^\infty n^{-s} = \prod_p (1 - p^{-s})^{-1}$ ($\operatorname{Re} s > 1$) alakja a Riemann-féle $\zeta(s)$ függvény **Euler-szorzata**.
:::

# Algebra és számelmélet – 5. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Komplex számok és algebrai alak:** A $\mathbb{C}$ komplex számok halmazának elemei $z = a + bi$ alakban írhatók ($a = \operatorname{Re} z$ a valós rész, $b = \operatorname{Im} z$ a képzetes rész, $i^2 = -1$). Műveletek: $(a + bi) \pm (c + di) = (a \pm c) + (b \pm d)i$ és $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$.
- **Konjugált és abszolút érték:** A $z = a + bi$ **komplex konjugáltja** $\overline{z} = a - bi$, **abszolút értéke (modulusa)** $|z| = \sqrt{a^2 + b^2}$. Alapazonosságok:
  $$z + \overline{z} = 2\operatorname{Re} z, \quad z - \overline{z} = 2i\operatorname{Im} z, \quad z\overline{z} = |z|^2, \quad \frac{1}{z} = \frac{\overline{z}}{|z|^2} \;\; (z \neq 0),$$
  $$\overline{z \pm w} = \overline{z} \pm \overline{w}, \quad \overline{zw} = \overline{z}\,\overline{w}, \quad |zw| = |z||w|, \quad |\overline{z}| = |z|.$$
- **Trigonometrikus alak:** Minden $z \neq 0$ komplex szám egyértelműen (a $\varphi$ szög $2\pi$ többszöröséig) felírható $z = r(\cos\varphi + i\sin\varphi)$ alakban, ahol $r = |z| > 0$, $\cos\varphi = \frac{\operatorname{Re} z}{r}$ és $\sin\varphi = \frac{\operatorname{Im} z}{r}$ ($\varphi = \arg z$ az argumentum).
- **Szorzás, osztás, Moivre-formula és $n$-edik gyökök:** Ha $z_k = r_k(\cos\varphi_k + i\sin\varphi_k)$, akkor:
  $$z_1 z_2 = r_1 r_2 \big(\cos(\varphi_1 + \varphi_2) + i\sin(\varphi_1 + \varphi_2)\big), \qquad \frac{z_1}{z_2} = \frac{r_1}{r_2}\big(\cos(\varphi_1 - \varphi_2) + i\sin(\varphi_1 - \varphi_2)\big),$$
  $$z^n = r^n(\cos n\varphi + i\sin n\varphi) \quad (n \in \mathbb{Z}), \qquad \sqrt[n]{z} = \left\{\sqrt[n]{r}\left(\cos\frac{\varphi + 2k\pi}{n} + i\sin\frac{\varphi + 2k\pi}{n}\right) \;\middle|\; k = 0, \dots, n-1\right\}.$$

---

## 1. feladat

Bizonyítsuk be, hogy a komplex számok szorzása asszociatív és disztributív, vagyis $\forall x, y, z \in \mathbb{C}$-re $(xy)z = x(yz)$, $x(y + z) = xy + xz$, $(x + y)z = xz + yz$.

**Megoldás.**

Írjuk fel a három tetszőleges komplex számot algebrai alakban:
$$x = a + bi, \qquad y = c + di, \qquad z = e + fi \qquad (a, b, c, d, e, f \in \mathbb{R}).$$
Használjuk a komplex szorzás definícióját: $(u_1 + u_2 i)(v_1 + v_2 i) = (u_1 v_1 - u_2 v_2) + (u_1 v_2 + u_2 v_1)i$.

### 1. Az asszociativitás bizonyítása ($(xy)z = x(yz)$)

- **Számítsuk ki a bal oldalt, $(xy)z$-t:**
  Először $xy = (ac - bd) + (ad + bc)i$. Ezt szorozzuk jobbról $z = e + fi$-vel:
  $$\begin{aligned}
  (xy)z &= \big[(ac - bd) + (ad + bc)i\big](e + fi) \\
  &= \big[(ac - bd)e - (ad + bc)f\big] + \big[(ac - bd)f + (ad + bc)e\big]i \\
  &= (ace - bde - adf - bcf) + (acf - bdf + ade + bce)i.
  \end{aligned}$$
- **Számítsuk ki a jobb oldalt, $x(yz)$-t:**
  Először $yz = (ce - df) + (cf + de)i$. Ezt szorozzuk balról $x = a + bi$-vel:
  $$\begin{aligned}
  x(yz) &= (a + bi)\big[(ce - df) + (cf + de)i\big] \\
  &= \big[a(ce - df) - b(cf + de)\big] + \big[a(cf + de) + b(ce - df)\big]i \\
  &= (ace - adf - bcf - bde) + (acf + ade + bce - bdf)i.
  \end{aligned}$$
Mivel a valós számok összeadása kommutatív és asszociatív, a bal és a jobb oldal valós részei is ($ace - bde - adf - bcf$) és képzetes részei is ($acf - bdf + ade + bce$) tagról tagra megegyeznek! Tehát **$(xy)z = x(yz)$**.

### 2. A disztributivitás bizonyítása ($x(y + z) = xy + xz$ és $(x + y)z = xz + yz$)

- **Bal oldali disztributivitás ($x(y + z) = xy + xz$):**
  Mivel $y + z = (c + e) + (d + f)i$:
  $$\begin{aligned}
  x(y + z) &= (a + bi)\big((c + e) + (d + f)i\big) \\
  &= \big[a(c + e) - b(d + f)\big] + \big[a(d + f) + b(c + e)\big]i \\
  &= \big[(ac - bd) + (ae - bf)\big] + \big[(ad + bc) + (af + be)\big]i \\
  &= \big[(ac - bd) + (ad + bc)i\big] + \big[(ae - bf) + (af + be)i\big] \\
  &= xy + xz.
  \end{aligned}$$
- **Jobb oldali disztributivitás ($(x + y)z = xz + yz$):**
  Vegyük észre, hogy a komplex szorzás kommutatív ($uv = (u_1 v_1 - u_2 v_2) + (u_1 v_2 + u_2 v_1)i = vu$ minden $u, v \in \mathbb{C}$-re). Ezért a bal oldali disztributivitást használva:
  $$(x + y)z = z(x + y) = zx + zy = xz + yz. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — $\mathbb{C}$ konstrukciói (rendezett párok, mátrixok, faktorgyűrű).**

Miért teljesülnek ilyen „magától értetődően” a testaxiómák $\mathbb{C}$-ben? Három ekvivalens felépítés is létezik:
1. **Rendezett számpárokként ($\mathbb{R}^2$):** Hamilton definíciója $(a, b) \cdot (c, d) = (ac - bd, ad + bc)$, ahol minden azonosság komponensenkénti ellenőrzéssel adódik (mint fent).
2. **Valós $2 \times 2$-es mátrixokként:** Az $a + bi \longleftrightarrow \begin{pmatrix} a & -b \\ b & a \end{pmatrix}$ leképezés bijekció, amely megőrzi az összeadást és a szorzást! Mivel a mátrixszorzás eleve asszociatív és disztributív, $\mathbb{C}$ azonnal örökli ezeket (és a mátrix determinánsa $a^2 + b^2 = |z|^2$!).
3. **Faktorgyűrűként ($\mathbb{R}[t]/(t^2 + 1)$):** A $\mathbb{C}$ gyűrű izomorf a valós polinomgyűrű $t^2 + 1$ irreducibilis polinommal vett faktorgyűrűjével ($i \leftrightarrow \overline{t}$), amelyről az általános algebrai tételek alapján tudjuk, hogy test.
:::

---

## 2. feladat

Végezzük el az alábbi műveleteket: $(2 - 3i)(1 + 4i)$, $-2/i$, $(2 + 5i)/(1 - 2i)$, $|\overline{(3 - 2i)}/(3 - 2i)|$, $|(5 - 2026i)^{50}/(5 + 2026i)^{50}|$, $(1 - i)^2$, $(1 - i)^{1024}$, $(1 - i\sqrt{3})^3$.

**Megoldás.**

1. **$(2 - 3i)(1 + 4i)$:**
   Alkalmazzuk a zárójelfelbontást és az $i^2 = -1$ azonosságot:
   $$(2 - 3i)(1 + 4i) = 2\cdot 1 + 2\cdot 4i - 3i\cdot 1 - 12i^2 = 2 + 8i - 3i + 12 = \mathbf{14 + 5i}.$$

2. **$-\dfrac{2}{i}$:**
   Bővítsük a törtet a nevező konjugáltjával ($-i$-vel), vagy használjuk a $\frac{1}{i} = -i$ azonosságot (hiszen $i \cdot (-i) = -i^2 = 1$):
   $$-\frac{2}{i} = -\frac{2 \cdot (-i)}{i \cdot (-i)} = \frac{2i}{1} = \mathbf{2i}.$$

3. **$\dfrac{2 + 5i}{1 - 2i}$:**
   Bővítsük a törtet a nevező konjugáltjával, $(1 + 2i)$-vel, hogy a nevezőben a valós $|1 - 2i|^2 = 1^2 + 2^2 = 5$ szám álljon:
   $$\frac{2 + 5i}{1 - 2i} = \frac{(2 + 5i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \frac{2 + 4i + 5i + 10i^2}{1^2 + 2^2} = \frac{(2 - 10) + 9i}{5} = \mathbf{-\frac{8}{5} + \frac{9}{5}i}.$$

4. **$\left|\dfrac{\overline{3 - 2i}}{3 - 2i}\right|$:**
   Használjuk az abszolút érték hányadosra vonatkozó szabályát ($\left|\frac{w}{z}\right| = \frac{|w|}{|z|}$) és azt, hogy $|\overline{z}| = |z|$:
   $$\left|\frac{\overline{3 - 2i}}{3 - 2i}\right| = \frac{|\overline{3 - 2i}|}{|3 - 2i|} = \frac{|3 + 2i|}{|3 - 2i|} = \frac{\sqrt{3^2 + 2^2}}{\sqrt{3^2 + (-2)^2}} = \frac{\sqrt{13}}{\sqrt{13}} = \mathbf{1}.$$

5. **$\left|\dfrac{(5 - 2026i)^{50}}{(5 + 2026i)^{50}}\right|$:**
   Ugyanezzel az elvvel (és $|z^n| = |z|^n$-nel), észrevéve, hogy $5 - 2026i = \overline{5 + 2026i}$:
   $$\left|\frac{(5 - 2026i)^{50}}{(5 + 2026i)^{50}}\right| = \frac{|5 - 2026i|^{50}}{|5 + 2026i|^{50}} = \left(\frac{\sqrt{5^2 + 2026^2}}{\sqrt{5^2 + 2026^2}}\right)^{50} = 1^{50} = \mathbf{1}.$$

6. **$(1 - i)^2$:**
   $$(1 - i)^2 = 1^2 - 2\cdot 1\cdot i + i^2 = 1 - 2i - 1 = \mathbf{-2i}.$$

7. **$(1 - i)^{1024}$:**
   Használjuk fel az előző eredményt! Mivel $1024 = 2 \cdot 512$ és $512 = 4 \cdot 128$ (tehát $4 \mid 512$, így $i^{512} = (i^4)^{128} = 1$):
   $$(1 - i)^{1024} = \big((1 - i)^2\big)^{512} = (-2i)^{512} = (-2)^{512} \cdot i^{512} = 2^{512} \cdot 1 = \mathbf{2^{512}}.$$
   *(Trigonometrikus alakkal is: $1 - i = \sqrt{2}(\cos(-45^\circ) + i\sin(-45^\circ))$, $1024$. hatványa $(\sqrt{2})^{1024}(\cos(-46080^\circ) + i\sin(-46080^\circ)) = 2^{512}(1 + 0i) = 2^{512}$.)*

8. **$(1 - i\sqrt{3})^3$:**
   - *1. út (algebrai kifejtés az $(a - b)^3 = a^3 - 3a^2b + 3ab^2 - b^3$ képlettel):*
     $$(1 - i\sqrt{3})^3 = 1^3 - 3\cdot 1^2 \cdot (i\sqrt{3}) + 3\cdot 1 \cdot (i\sqrt{3})^2 - (i\sqrt{3})^3 = 1 - 3\sqrt{3}\,i + 3(-3) - (-3\sqrt{3}\,i) = 1 - 9 = \mathbf{-8}.$$
   - *2. út (trigonometrikusan):* $1 - i\sqrt{3} = 2\big(\cos(-60^\circ) + i\sin(-60^\circ)\big)$, így a köbe $2^3\big(\cos(-180^\circ) + i\sin(-180^\circ)\big) = 8(-1 + 0i) = \mathbf{-8}$.

::: elmelet
**Elméleti háttér — az abszolút érték multiplikativitása és a nevező valósítása.**

1. Minden $z, w \in \mathbb{C}$-re $|zw| = |z||w|$ (és $w \neq 0$-ra $|z/w| = |z|/|w|$). Bizonyítása a $|u|^2 = u\overline{u}$ azonosságból azonnal adódik:
   $$|zw|^2 = (zw)\overline{(zw)} = (z\overline{z})(w\overline{w}) = |z|^2 |w|^2.$$
   Ebből következik, hogy bármely $z \neq 0$ komplex számra $\left|\frac{\overline{z}}{z}\right| = \frac{|\overline{z}|}{|z|} = 1$ (hiszen a konjugált az $x$-tengelyre vett tükörkép, így origótól mért távolsága változatlan).
2. A $(1 - i)^2 = -2i$ és $(1 + i)^2 = 2i$ szorzatok gyakori trükkök nagy hatványok gyors kiszámítására trigonometrikus alak nélkül is!
:::

---

## 3. feladat

Igazoljuk, hogy $z \in \mathbb{C}$ abszolút értéke akkor és csak akkor 1, ha reciproka megegyezik a konjugáltjával.

**Megoldás.**

Ahhoz, hogy $z$ reciprokáról ($\frac{1}{z}$) beszélhessünk, szükséges, hogy $z \neq 0$ legyen (márpedig ha $|z| = 1$, akkor $z \neq 0$ automatikusan teljesül, és ha $\frac{1}{z}$ létezik, akkor szintén $z \neq 0$).

Használjuk a konjugált és az abszolút érték alapvető összefüggését: ha $z = a + bi$ ($a, b \in \mathbb{R}$), akkor
$$z \cdot \overline{z} = (a + bi)(a - bi) = a^2 - (bi)^2 = a^2 + b^2 = |z|^2.$$

Írjuk fel az ekvivalens átalakítások láncát ($z \neq 0$ mellett):
$$\frac{1}{z} = \overline{z} \quad \Longleftrightarrow \quad 1 = z \cdot \overline{z} \quad \Longleftrightarrow \quad |z|^2 = 1 \quad \Longleftrightarrow \quad |z| = 1,$$
ahol az utolsó lépésben felhasználtuk, hogy az abszolút érték definíció szerint nemnegatív valós szám ($|z| \ge 0$), ezért $|z|^2 = 1 \iff |z| = 1$.

Mindkét irány igazolt: $|z| = 1 \iff \frac{1}{z} = \overline{z}$. $\blacksquare$

::: elmelet
**Elméleti háttér — az egységkör ($S^1$) csoportstruktúrája és geometriai értelmezése.**

1. A $|z| = 1$ egyenletű komplex számok a komplex számsík **egységkörét** alkotják ($S^1 = \{e^{i\varphi} \mid \varphi \in \mathbb{R}\}$).
2. Az egységkör a komplex szorzásra nézve **kommutatív csoportot** alkot ($U(1)$):
   - ha $|z| = |w| = 1$, akkor $|zw| = |z||w| = 1$;
   - egységeleme az $1$;
   - minden $z = \cos\varphi + i\sin\varphi \in S^1$ elem inverze a $\overline{z} = \cos(-\varphi) + i\sin(-\varphi)$ konjugáltja (ami geometriailag a $-\varphi$ szögű visszafordítás)!
:::

---

## 4. feladat

Határozzuk meg a következő összeg algebrai alakját: $i^{123} + i^{124} + i^{125} + i^{126}$.

**Megoldás.**

Mivel $i^4 = (i^2)^2 = (-1)^2 = 1$, az $i$ hatványai $4$-es periódussal ismétlődnek: $i^0 = 1$, $i^1 = i$, $i^2 = -1$, $i^3 = -i$.

**1. módszer (külön-külön kiszámítva a kitevők $4$-es maradékával):**
- $123 = 4 \cdot 30 + 3 \implies i^{123} = (i^4)^{30} \cdot i^3 = 1 \cdot (-i) = -i$.
- $124 = 4 \cdot 31 + 0 \implies i^{124} = (i^4)^{31} = 1$.
- $125 = 4 \cdot 31 + 1 \implies i^{125} = (i^4)^{31} \cdot i = i$.
- $126 = 4 \cdot 31 + 2 \implies i^{126} = (i^4)^{31} \cdot i^2 = -1$.

Összeadva:
$$i^{123} + i^{124} + i^{125} + i^{126} = -i + 1 + i - 1 = \mathbf{0} \qquad (= 0 + 0i).$$

**2. módszer (a közös tényező kiemelésével — sokkal gyorsabb!):**
Emeljük ki a legkisebb kitevőjű hatványt, az $i^{123}$-t:
$$i^{123} + i^{124} + i^{125} + i^{126} = i^{123}(1 + i + i^2 + i^3) = i^{123}(1 + i - 1 - i) = i^{123} \cdot 0 = \mathbf{0}.$$

::: elmelet
**Elméleti háttér — az $i$ négy egymást követő hatványának összege.**

Minden $n \in \mathbb{Z}$ egész számra négy egymást követő $i$-hatvány összege $0$:
$$i^n + i^{n+1} + i^{n+2} + i^{n+3} = i^n(1 + i + i^2 + i^3) = i^n \cdot 0 = 0.$$
Geometriailag a négy tag a komplex számsíkon egy origó középpontú négyzet négy csúcsa (a $4$-edik egységgyökök elforgatottjai), amelyek vektoriális összege (súlypontja) az origó, vagyis $0$!
:::

---

## 5. feladat

Oldjuk meg a komplex számok halmazán az alábbi egyenletet: $3z + 2\overline{z} = 10 - 4i$.

**Megoldás.**

**1. módszer (valós és képzetes részre bontással):**
Írjuk fel az ismeretlen komplex számot algebrai alakban: $z = a + bi$, ahol $a, b \in \mathbb{R}$. Ekkor konjugáltja $\overline{z} = a - bi$. Helyettesítsük be az egyenletbe:
$$3(a + bi) + 2(a - bi) = 10 - 4i.$$
Rendezzük a bal oldalt valós és képzetes részre:
$$(3a + 2a) + (3b - 2b)i = 10 - 4i \iff 5a + bi = 10 - 4i.$$
Két komplex szám pontosan akkor egyenlő, ha valós részük és képzetes részük is megegyezik:
- valós rész: $5a = 10 \implies \mathbf{a = 2}$,
- képzetes rész: $\mathbf{b = -4}$.

Tehát a megoldás: **$z = 2 - 4i$**.

**2. módszer (a konjugált egyenlet segítségével — algebrai úton):**
Vegyük az eredeti egyenlet mindkét oldalának komplex konjugáltját (felhasználva $\overline{\overline{z}} = z$-t):
$$\overline{3z + 2\overline{z}} = \overline{10 - 4i} \implies 3\overline{z} + 2z = 10 + 4i.$$
Így egy kétismeretlenes lineáris rendszert kapunk $z$-re és $\overline{z}$-re:
$$\begin{cases} 3z + 2\overline{z} = 10 - 4i \\ 2z + 3\overline{z} = 10 + 4i \end{cases}$$
Vonjuk ki a második egyenlet $2$-szeresét az első $3$-szorosából, hogy $\overline{z}$ kiessen:
$$3(3z + 2\overline{z}) - 2(2z + 3\overline{z}) = 3(10 - 4i) - 2(10 + 4i) \iff 5z = 10 - 20i \iff \mathbf{z = 2 - 4i}.$$

*Ellenőrzés:* $3(2 - 4i) + 2(2 + 4i) = (6 - 12i) + (4 + 8i) = 10 - 4i$. ✓

::: elmelet
**Elméleti háttér — a $z$ és $\overline{z}$ függetlensége mint $\mathbb{R}$-lineáris bázis.**

A $\mathbb{C}$ test kétdimenziós valós vektortér ($\mathbb{R}^2$), amelyben a $z \mapsto \operatorname{Re} z$ és $z \mapsto \operatorname{Im} z$ leképezések $\mathbb{R}$-lineárisak (de **nem** $\mathbb{C}$-lineárisak!). Ezért egy $Az + B\overline{z} = C$ alakú egyenlet az $a = \operatorname{Re} z$, $b = \operatorname{Im} z$ valós változókra egy kétismeretlenes valós lineáris rendszer.
Egyenértékűen: a $\{z, \overline{z}\}$ és az eredeti-konjugált egyenletpár mátrixa $\begin{pmatrix} A & B \\ \overline{B} & \overline{A} \end{pmatrix}$, amelynek determinánsa $|A|^2 - |B|^2$: tehát az $Az + B\overline{z} = C$ egyenlet pontosan akkor egyértelműen megoldható minden $C$-re, ha $|A| \neq |B|$ (itt $3 \neq 2$)!
:::

---

## 6. feladat

Oldjuk meg $\mathbb{C}$-ben: $x = (4 - 3i)\overline{x}$; $x = 2i\operatorname{Im}(x)$; $\operatorname{Im}(x) = x - \overline{x}$.

**Megoldás.**

### 1. $x = (4 - 3i)\overline{x}$

- **1. út (abszolút értékkel — egy sorban!):**
  Vegyük az egyenlet mindkét oldalának abszolút értékét, használva a $|zw| = |z||w|$ és $|\overline{x}| = |x|$ szabályokat:
  $$|x| = |4 - 3i| \cdot |\overline{x}| = \sqrt{4^2 + (-3)^2} \cdot |x| = \sqrt{16 + 9} \cdot |x| = 5|x|.$$
  Átrendezve: $4|x| = 0 \implies |x| = 0$, ami kizárólag az **$x = 0$** számra teljesül!
- **2. út (algebrai alakkal):**
  Ha $x = a + bi$ ($a, b \in \mathbb{R}$), akkor $a + bi = (4 - 3i)(a - bi) = (4a - 3b) + (-3a - 4b)i$, ahonnan $3a - 3b = 0 \implies a = b$, és a képzetes részből $b = -3a - 4b = -7b \implies 8b = 0 \implies a = b = 0$.
- *Ellenőrzés:* $x = 0$-ra $0 = (4 - 3i)\cdot 0 = 0$. ✓
**Egyetlen megoldás:** **$x = 0$**.

---

### 2. $x = 2i\operatorname{Im}(x)$

Írjuk $x$-et $a + bi$ alakban ($a, b \in \mathbb{R}$, ekkor $\operatorname{Im}(x) = b$):
$$a + bi = 2i \cdot b = 0 + 2bi.$$
A valós és képzetes részeket összevetve:
$$a = 0 \qquad \text{és} \qquad b = 2b \implies b = 0.$$
Tehát $x = 0 + 0i = \mathbf{0}$.
*(Megjegyzés: ha abszolút értékkel is megnézzük, $|x| = 2|\operatorname{Im}(x)|$, amiből $a^2 + b^2 = 4b^2 \implies a^2 = 3b^2$, de önmagában $2i\operatorname{Im}(x)$ tisztán képzetes, így $a = 0 \implies b = 0$.)*

**Egyetlen megoldás:** **$x = 0$**.

---

### 3. $\operatorname{Im}(x) = x - \overline{x}$

Legyen $x = a + bi$ ($a, b \in \mathbb{R}$). Ekkor $\operatorname{Im}(x) = b$, míg $x - \overline{x} = (a + bi) - (a - bi) = 2bi$.
Helyettesítsük be az egyenletbe:
$$b = 2bi \iff b(1 - 2i) = 0 \qquad (\text{vagy valós/képzetes részekre bontva: } b = 0 \text{ és } 0 = 2b).$$
Mivel $1 - 2i \neq 0$, szükségszerűen $b = 0$, míg $a \in \mathbb{R}$-re **semmilyen megkötés nincs**!
Tehát pontosan a $b = 0$ képzetes részű komplex számok, vagyis az összes **valós szám** megoldás!
- *Ellenőrzés:* bármely $x \in \mathbb{R}$ esetén $\operatorname{Im}(x) = 0$ és $x - \overline{x} = x - x = 0$. ✓

**A megoldáshalmaz:** **$x \in \mathbb{R}$** (minden valós szám).

::: elmelet
**Elméleti háttér — vigyázat a valós és komplex egyenletek összekeverésével!**

A 3. egyenlet ($b = 2bi$) klasszikus „becsapós” tanulsága: egy valós ($b$) és egy tisztán képzetes ($2bi$) szám **kizárólag akkor lehet egyenlő, ha mindkettő nulla** ($b = 0$)! Az $x - \overline{x}$ kifejezés értéke minden $x \in \mathbb{C}$-re tisztán képzetes (hiszen $x - \overline{x} = 2i\operatorname{Im}(x)$), míg $\operatorname{Im}(x)$ definíció szerint **valós** szám (a képzetes rész *nem* tartalmazza az $i$-t!). Tehát a valós és tisztán képzetes számok halmazának metszete pontosan $\{0\}$.
:::

---

## 7. feladat

Tegyük föl, hogy $(x + iy)^k = 12 - 5i$ (itt $x, y \in \mathbb{R}$). Mennyi lesz ekkor $(x^2 + y^2)^k$?

**Megoldás.**

*(Megjegyzés: $k \in \mathbb{Z}$ tetszőleges egész kitevő, bár nyilván $k \neq 0$, hiszen $12 - 5i \neq 1$.)*

Vegyük észre, hogy $x^2 + y^2$ éppen az $x + iy$ komplex szám abszolút értékének a **négyzete**:
$$|x + iy|^2 = x^2 + y^2.$$
Így a keresett kifejezés:
$$(x^2 + y^2)^k = \big(|x + iy|^2\big)^k = |x + iy|^{2k} = \left(|x + iy|^k\right)^2.$$
Mivel az abszolút érték **multiplikatív** ($|z^k| = |z|^k$ minden $k \in \mathbb{Z}$-re, ha $z \neq 0$):
$$|x + iy|^k = \left|(x + iy)^k\right|.$$
Helyettesítsük be a feladat feltételét, $(x + iy)^k = 12 - 5i$:
$$(x^2 + y^2)^k = \left|(x + iy)^k\right|^2 = |12 - 5i|^2 = 12^2 + (-5)^2 = 144 + 25 = \mathbf{169}.$$

*(Észrevehetjük, hogy $(5, 12, 13)$ egy pitagoraszi számhármas, így $|12 - 5i| = 13$, és $13^2 = 169$ — anélkül, hogy magát $k$-t, $x$-et vagy $y$-t ismernünk kellene!)*

::: elmelet
**Elméleti háttér — miért hasznos az abszolút érték és a norma a hatványozásnál?**

Az $N(z) = |z|^2 = z\overline{z} = x^2 + y^2$ mennyiséget a komplex szám **normájának** is nevezzük. Mivel $N(z_1 z_2) = N(z_1) N(z_2)$, a hatványozásra nézve $N(z^k) = N(z)^k$!
- Ezért **soha nem kell** egy $z^k = w$ egyenletből $k$-adik gyököt vonnunk, ha csak $z$ abszolút értéke vagy $x^2 + y^2$ hatványa a kérdés!
- Ugyanezt a trükköt használjuk a számelméletben (Gauss-egészek normája, ld. a 9. feladatot), illetve komplex egyenletek megoldhatóságánál (ld. 6. feladat 1. része).
:::

---

## 8. feladat

Oldjuk meg a következő egyenletrendszert a komplex számok halmazán, ahol $z$ és $w$ is komplex számok:
$$\begin{aligned} (1 + i)z - w &= -1 + 5i \\ 2z + (1 - i)w &= 6 + 2i \end{aligned}$$

**Megoldás.**

A komplex számok $\mathbb{C}$ halmaza test, ezért a lineáris egyenletrendszerek megoldására pontosan ugyanúgy működik a behelyettesítés, a Gauss-elimináció vagy a Cramer-szabály, mint $\mathbb{R}$ felett!

**1. módszer (behelyettesítéssel / eliminációval):**
1. Fejezzük ki $w$-t az első egyenletből:
   $$w = (1 + i)z + 1 - 5i.$$
2. Helyettesítsük be ezt a második egyenletbe:
   $$2z + (1 - i)\big((1 + i)z + 1 - 5i\big) = 6 + 2i.$$
3. Számoljuk ki a két szorzatot:
   - $(1 - i)(1 + i) = 1^2 - i^2 = 1 + 1 = 2$,
   - $(1 - i)(1 - 5i) = 1 - 5i - i + 5i^2 = (1 - 5) - 6i = -4 - 6i$.
   Beírva:
   $$2z + 2z + (-4 - 6i) = 6 + 2i \iff 4z = 10 + 8i \iff \mathbf{z = \frac{5}{2} + 2i}.$$
4. Helyettesítsük vissza $z$-t a $w$ kifejezésébe:
   $$w = (1 + i)\left(\frac{5}{2} + 2i\right) + 1 - 5i = \left(\frac{5}{2} + 2i + \frac{5}{2}i - 2\right) + 1 - 5i = \left(\frac{1}{2} + \frac{9}{2}i\right) + 1 - 5i = \mathbf{\frac{3}{2} - \frac{1}{2}i}.$$

**2. módszer (Cramer-szabállyal — ellenőrzésképp):**
Az együtthatómátrix determinánsa:
$$\Delta = \begin{vmatrix} 1 + i & -1 \\ 2 & 1 - i \end{vmatrix} = (1 + i)(1 - i) - (-1)\cdot 2 = 2 + 2 = 4 \neq 0.$$
$$\Delta_z = \begin{vmatrix} -1 + 5i & -1 \\ 6 + 2i & 1 - i \end{vmatrix} = (-1 + 5i)(1 - i) + (6 + 2i) = (-1 + i + 5i + 5) + 6 + 2i = 10 + 8i,$$
$$\Delta_w = \begin{vmatrix} 1 + i & -1 + 5i \\ 2 & 6 + 2i \end{vmatrix} = (1 + i)(6 + 2i) - 2(-1 + 5i) = (4 + 8i) + (2 - 10i) = 6 - 2i.$$
Innen $z = \frac{\Delta_z}{\Delta} = \frac{10 + 8i}{4} = \frac{5}{2} + 2i$ és $w = \frac{\Delta_w}{\Delta} = \frac{6 - 2i}{4} = \frac{3}{2} - \frac{1}{2}i$.

*Ellenőrzés az eredeti rendszerben:*
- $(1+i)(\frac{5}{2}+2i) - (\frac{3}{2}-\frac{1}{2}i) = (\frac{1}{2} + \frac{9}{2}i) - (\frac{3}{2} - \frac{1}{2}i) = -1 + 5i$. ✓
- $2(\frac{5}{2}+2i) + (1-i)(\frac{3}{2}-\frac{1}{2}i) = (5+4i) + (\frac{3}{2} - \frac{1}{2}i - \frac{3}{2}i - \frac{1}{2}) = (5+4i) + (1 - 2i) = 6 + 2i$. ✓

**A megoldás:** **$z = \dfrac{5}{2} + 2i$, $\;w = \dfrac{3}{2} - \dfrac{1}{2}i$**.

::: elmelet
**Elméleti háttér — lineáris algebra tetszőleges test felett.**

A lineáris egyenletrendszerek elmélete (Gauss-elimináció, determináns, Cramer-szabály, invertálhatóság) **nem függ** attól, hogy az együtthatók valós számok-e: bármely $K$ test (így $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$ vagy akár $\mathbb{Z}_p$) felett pontosan ugyanúgy érvényes.
Itt egy $2 \times 2$-es komplex rendszer valójában egy $4 \times 4$-es valós rendszernek felel meg ($\operatorname{Re} z, \operatorname{Im} z, \operatorname{Re} w, \operatorname{Im} w$ ismeretlenekkel) — komplex számokkal dolgozva azonban a dimenzió feleződik, és a számolás sokkal tömörebb!
:::

---

## 9. feladat

Mutassuk meg, hogy ha az $m$ és $n$ egész számok előállnak két négyzetszám összegeként, akkor $mn$ is előáll így.

**Megoldás.**

Tegyük fel, hogy az $m$ és $n$ egész számok felírhatók két egész szám négyzetének összegeként:
$$m = a^2 + b^2, \qquad n = c^2 + d^2 \qquad (a, b, c, d \in \mathbb{Z}).$$

Használjuk a komplex számok abszolút értékének multiplikativitását! Tekintsük a $z = a + bi$ és $w = c + di$ komplex számokat (úgynevezett **Gauss-egészeket**, mivel valós és képzetes részük is egész szám).
Ezek abszolút értékének négyzete pontosan $m$ és $n$:
$$|z|^2 = |a + bi|^2 = a^2 + b^2 = m, \qquad |w|^2 = |c + di|^2 = c^2 + d^2 = n.$$

Szorozzuk össze a két komplex számot:
$$z \cdot w = (a + bi)(c + di) = (ac - bd) + (ad + bc)i.$$
Mivel $a, b, c, d \in \mathbb{Z}$, a szorzat valós része ($X = ac - bd$) és képzetes része ($Y = ad + bc$) is **egész szám**!
Most használjuk a $|zw| = |z||w|$ azonosság négyzetét:
$$mn = |z|^2 \cdot |w|^2 = |z \cdot w|^2 = \big|(ac - bd) + (ad + bc)i\big|^2 = (ac - bd)^2 + (ad + bc)^2.$$
Így $mn$-t két egész szám négyzetének összegeként állítottuk elő! $\blacksquare$

*(Megjegyzés: ha $w$ helyett a $\overline{w} = c - di$ konjugáltat szorozzuk $z$-vel, akkor egy **második** előállítást is kapunk: $mn = |z\overline{w}|^2 = (ac + bd)^2 + (ad - bc)^2$! Például $5 = 1^2 + 2^2$ és $13 = 2^2 + 3^2$ esetén $65 = (2 - 6)^2 + (3 + 4)^2 = 4^2 + 7^2$ és $(2 + 6)^2 + (3 - 4)^2 = 8^2 + 1^2$!)*

::: elmelet
**Elméleti háttér — a Brahmagupta–Fibonacci-azonosság és Fermat kétnégyzet-tétele.**

1. **Brahmagupta–Fibonacci-azonosság (7. század):**
   $$(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2 = (ac + bd)^2 + (ad - bc)^2.$$
   Ez tisztán algebrai azonosság (kibontva a vegyes tagok $\pm 2abcd$ kiejtik egymást), de a komplex számok $|zw|^2 = |z|^2 |w|^2$ tulajdonsága rögtön megmagyarázza, *miért* létezik és *honnan* jönnek a $(ac \mp bd)$ és $(ad \pm bc)$ formulák!
2. **Kapcsolat Fermat kétnégyzet-tételével:** Mivel a két négyzetösszeg alakú számok halmaza **zárt a szorzásra**, egy pozitív egész szám akkor írható fel $x^2 + y^2$-ként, ha a prímosztói felírhatók (vagy a $4k + 3$ típusú prímosztói páros kitevőn szerepelnek, hiszen $p = 4k + 1$ mindig két négyzet összege).
:::

---

## 10. feladat

Oldjuk meg az alábbi egyenleteket: $x^2 + 9 = 0$, $x^2 = -8$, $x^2 - 4x + 13 = 0$, $x^2 - 4ix - 5 = 0$. Írjuk is föl a megfelelő polinomokat gyöktényezős alakban $\mathbb{C}$ fölött.

**Megoldás.**

1. **$x^2 + 9 = 0$:**
   $$x^2 = -9 = 9i^2 \implies x = \pm \sqrt{-9} = \mathbf{\pm 3i}.$$
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 + 9 = \mathbf{(x - 3i)(x + 3i)}.$$

2. **$x^2 = -8$ (azaz $x^2 + 8 = 0$):**
   $$x^2 = -8 = 8i^2 \implies x = \pm \sqrt{8}\,i = \mathbf{\pm 2\sqrt{2}\,i}.$$
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 + 8 = \mathbf{(x - 2\sqrt{2}\,i)(x + 2\sqrt{2}\,i)}.$$

3. **$x^2 - 4x + 13 = 0$:**
   Teljes négyzetté alakítva (vagy megoldóképlettel):
   $$x^2 - 4x + 13 = (x - 2)^2 + 9 = 0 \iff (x - 2)^2 = -9 \iff x - 2 = \pm 3i \implies \mathbf{x_{1,2} = 2 \pm 3i}.$$
   *(Megoldóképlettel: $D = (-4)^2 - 4\cdot 1\cdot 13 = 16 - 52 = -36 = (6i)^2$, $x_{1,2} = \frac{4 \pm 6i}{2} = 2 \pm 3i$.)*
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 - 4x + 13 = \mathbf{\big(x - (2 + 3i)\big)\big(x - (2 - 3i)\big) = (x - 2 - 3i)(x - 2 + 3i)}.$$

4. **$x^2 - 4ix - 5 = 0$:**
   *1. út (teljes négyzetté alakítással):* Mivel $(x - 2i)^2 = x^2 - 4ix + (2i)^2 = x^2 - 4ix - 4$, írjuk át az egyenletet:
   $$(x - 2i)^2 - 1 = 0 \iff (x - 2i)^2 = 1 \iff x - 2i = \pm 1 \implies x_1 = \mathbf{1 + 2i},\quad x_2 = \mathbf{-1 + 2i}.$$
   *2. út (megoldóképlettel):*
   $$D = (-4i)^2 - 4 \cdot 1 \cdot (-5) = -16 + 20 = 4 \implies x_{1,2} = \frac{4i \pm \sqrt{4}}{2} = \frac{4i \pm 2}{2} = \pm 1 + 2i.$$
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 - 4ix - 5 = \mathbf{\big(x - (1 + 2i)\big)\big(x - (-1 + 2i)\big) = (x - 1 - 2i)(x + 1 - 2i)}.$$

::: elmelet
**Elméleti háttér — valós vs. komplex együtthatós másodfokú egyenletek.**

1. **Valós együtthatós polinomok** (mint az első három): ha egy $x_1 = u + vi$ nem valós szám gyök, akkor konjugáltja, $\overline{x_1} = u - vi$ **szintén gyök** ($\overline{f(x_1)} = f(\overline{x_1}) = 0$). Így $\mathbb{C}$ felett konjugált gyökpárokba rendeződnek.
2. **Komplex együtthatós polinomok** (mint a 4., $x^2 - 4ix - 5$): itt a konjugáltak már **nem** kellenek, hogy gyökök legyenek! Az $1 + 2i$ és $-1 + 2i$ gyökök *nem* egymás konjugáltjai (hanem a $2i$-re nézve szimmetrikusak, mivel $x_1 + x_2 = 4i$)!
3. A megoldóképlet ($x = \frac{-b \pm \sqrt{D}}{2a}$) mindkét esetben maradéktalanul működik, mert teljes négyzetté alakítással vezettük le, amely bármely testben érvényes, ahol $2 \neq 0$ és létezik $D$ négyzetgyöke (és $\mathbb{C}$-ben minden számnak van négyzetgyöke!).
:::

---

## 11. feladat

Határozzuk meg azokat a $c + di$ számokat, melyek négyzete $5 + 12i$. Oldjuk meg az $x^2 + (2i - 3)x + (5 - i) = 0$ egyenletet.

**Megoldás.**

### 1. Az $5 + 12i$ komplex négyzetgyökeinek meghatározása

Keressük azokat a $z = c + di$ ($c, d \in \mathbb{R}$) számokat, amelyekre $(c + di)^2 = 5 + 12i$.
Fejtsük ki a bal oldalt:
$$(c^2 - d^2) + 2cd\,i = 5 + 12i.$$
Vessük össze a valós részeket, a képzetes részeket, **és vegyük mindkét oldal abszolút értékét** (ez adja meg a legegyszerűbben a harmadik egyenletet!):
1. $c^2 - d^2 = 5$,
2. $2cd = 12 \implies cd = 6$,
3. $|z|^2 = c^2 + d^2 = |5 + 12i| = \sqrt{5^2 + 12^2} = \sqrt{25 + 144} = \sqrt{169} = 13$.

Adjuk össze és vonjuk ki az (1) és (3) egyenleteket:
- Összeadva: $2c^2 = 5 + 13 = 18 \implies c^2 = 9 \implies c = \pm 3$.
- Kivonva: $2d^2 = 13 - 5 = 8 \implies d^2 = 4 \implies d = \pm 2$.

A $4$ előjel-kombináció közül a (2) feltétel ($cd = 6 > 0$) választja ki a helyeseket: $c$-nek és $d$-nek **azonos előjelűnek** kell lennie!
- $c = 3, d = 2 \implies 3 + 2i$,
- $c = -3, d = -2 \implies -3 - 2i$.

*Ellenőrzés:* $(3 + 2i)^2 = 9 + 12i - 4 = 5 + 12i$. ✓

**A keresett $c + di$ számok:** **$\pm(3 + 2i)$**, azaz **$3 + 2i$** és **$-3 - 2i$**.

---

### 2. Az $x^2 + (2i - 3)x + (5 - i) = 0$ egyenlet megoldása

Alkalmazzuk a másodfokú megoldóképletet ($a = 1$, $b = 2i - 3$, $c = 5 - i$):
1. **A diszkrimináns kiszámítása:**
   $$D = b^2 - 4ac = (2i - 3)^2 - 4\cdot 1\cdot (5 - i) = (4i^2 - 12i + 9) - 20 + 4i = (5 - 12i) - 20 + 4i = -15 - 8i.$$
2. **A $D = -15 - 8i$ négyzetgyökeinek meghatározása:**
   Legyen $(u + vi)^2 = -15 - 8i$ ($u, v \in \mathbb{R}$). Ugyanazzal a módszerrel:
   - $u^2 - v^2 = -15$,
   - $2uv = -8 \implies uv = -4 < 0$ ($u$ és $v$ **ellentétes** előjelű!),
   - $u^2 + v^2 = |-15 - 8i| = \sqrt{(-15)^2 + (-8)^2} = \sqrt{225 + 64} = \sqrt{289} = 17$.
   Összeadva és kivonva az 1. és 3. egyenletet:
   $$2u^2 = 2 \implies u = \pm 1, \qquad 2v^2 = 32 \implies v = \pm 4.$$
   Mivel $uv = -4 < 0$, az ellentétes előjelű párok: **$u + vi = \pm(1 - 4i)$**.
   *(Ellenőrzés: $(1 - 4i)^2 = 1 - 8i - 16 = -15 - 8i$. ✓)*
3. **A gyökök kiszámítása:**
   $$x_{1,2} = \frac{-b \pm \sqrt{D}}{2a} = \frac{(3 - 2i) \pm (1 - 4i)}{2}:$$
   - $x_1 = \dfrac{(3 - 2i) + (1 - 4i)}{2} = \dfrac{4 - 6i}{2} = \mathbf{2 - 3i}$,
   - $x_2 = \dfrac{(3 - 2i) - (1 - 4i)}{2} = \dfrac{2 + 2i}{2} = \mathbf{1 + i}$.

*Ellenőrzés Viète-formulákkal:*
- Összegük: $x_1 + x_2 = (2 - 3i) + (1 + i) = 3 - 2i = -(2i - 3) = -\frac{b}{a}$. ✓
- Szorzatuk: $x_1 x_2 = (2 - 3i)(1 + i) = 2 + 2i - 3i - 3i^2 = 5 - i = \frac{c}{a}$. ✓

**Az egyenlet megoldásai:** **$x_1 = 2 - 3i$** és **$x_2 = 1 + i$**.

::: elmelet
**Elméleti háttér — a komplex négyzetgyök algebrai képlete és az abszolút értékes trükk.**

Miért jobb az $u^2 + v^2 = \sqrt{A^2 + B^2}$ egyenletet behozni az $u^2 - v^2 = A$, $2uv = B$ rendszerhez ahelyett, hogy behelyettesítenénk $v = \frac{B}{2u}$-t?
- Ha behelyettesítenénk, egy $4u^4 - 4Au^2 - B^2 = 0$ másodfokú egyenletet kellene megoldani $u^2$-re (ami épp $u^2 = \frac{A + \sqrt{A^2+B^2}}{2}$-t adná).
- Az abszolút érték $|(u+vi)^2| = |u+vi|^2 \implies u^2 + v^2 = |A+Bi|$ egyenlet ezt **egy lépésben** lineáris rendszerré alakítja $u^2$-re és $v^2$-re, így azonnal leolvasható:
  $$\sqrt{A + Bi} = \pm\left(\sqrt{\frac{|A + Bi| + A}{2}} + \operatorname{sgn}(B)\, i \sqrt{\frac{|A + Bi| - A}{2}}\right) \qquad (B \neq 0)!$$
:::

---

## 12. feladat

Hozzuk trigonometrikus alakra a következő komplex számokat: $\sqrt{3} + i$, $-2 + 2i$, $-1 - \sqrt{3}i$, $-5i$, $-1 + i$, $\sqrt{3} - 3i$, $-\sin(20^\circ) + i\cos(20^\circ)$, $-\cos\beta + i\sin\beta$, $1 + \cos\alpha + i\sin\alpha$ és $\dfrac{1 - i\operatorname{tg}\beta}{1 + i\operatorname{tg}\beta}$.

**Megoldás.**

Emlékeztető: a $z = a + bi \neq 0$ komplex szám trigonometrikus alakja $z = r(\cos\varphi + i\sin\varphi)$, ahol **$r = |z| = \sqrt{a^2 + b^2} > 0$**, a $\varphi$ szöget pedig a $\cos\varphi = \frac{a}{r}$ és $\sin\varphi = \frac{b}{r}$ egyenletek együtt határozzák meg (figyelembe véve, melyik síknegyedben van $(a, b)$!).

1. **$z_1 = \sqrt{3} + i$:**
   $r = \sqrt{3 + 1} = 2$. $\cos\varphi = \frac{\sqrt{3}}{2}$, $\sin\varphi = \frac{1}{2}$ (I. síknegyed) $\implies \varphi = 30^\circ = \frac{\pi}{6}$:
   $$z_1 = \mathbf{2(\cos 30^\circ + i\sin 30^\circ)} = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right).$$

2. **$z_2 = -2 + 2i$:**
   $r = \sqrt{(-2)^2 + 2^2} = \sqrt{8} = 2\sqrt{2}$. $\cos\varphi = -\frac{\sqrt{2}}{2}$, $\sin\varphi = \frac{\sqrt{2}}{2}$ (II. síknegyed) $\implies \varphi = 135^\circ = \frac{3\pi}{4}$:
   $$z_2 = \mathbf{2\sqrt{2}(\cos 135^\circ + i\sin 135^\circ)} = 2\sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right).$$

3. **$z_3 = -1 - \sqrt{3}i$:**
   $r = \sqrt{(-1)^2 + (-\sqrt{3})^2} = \sqrt{4} = 2$. $\cos\varphi = -\frac{1}{2}$, $\sin\varphi = -\frac{\sqrt{3}}{2}$ (III. síknegyed) $\implies \varphi = 240^\circ = \frac{4\pi}{3}$:
   $$z_3 = \mathbf{2(\cos 240^\circ + i\sin 240^\circ)} = 2\left(\cos\frac{4\pi}{3} + i\sin\frac{4\pi}{3}\right).$$

4. **$z_4 = -5i$:**
   $r = 5$. A negatív képzetes tengelyen fekszik ($\cos\varphi = 0$, $\sin\varphi = -1$), így $\varphi = 270^\circ = \frac{3\pi}{2}$:
   $$z_4 = \mathbf{5(\cos 270^\circ + i\sin 270^\circ)} = 5\left(\cos\frac{3\pi}{2} + i\sin\frac{3\pi}{2}\right).$$

5. **$z_5 = -1 + i$:**
   $r = \sqrt{1 + 1} = \sqrt{2}$. $\cos\varphi = -\frac{\sqrt{2}}{2}$, $\sin\varphi = \frac{\sqrt{2}}{2}$ (II. síknegyed) $\implies \varphi = 135^\circ = \frac{3\pi}{4}$:
   $$z_5 = \mathbf{\sqrt{2}(\cos 135^\circ + i\sin 135^\circ)} = \sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right).$$

6. **$z_6 = \sqrt{3} - 3i$:**
   $r = \sqrt{(\sqrt{3})^2 + (-3)^2} = \sqrt{3 + 9} = \sqrt{12} = 2\sqrt{3}$.
   $\cos\varphi = \frac{\sqrt{3}}{2\sqrt{3}} = \frac{1}{2}$, $\sin\varphi = -\frac{3}{2\sqrt{3}} = -\frac{\sqrt{3}}{2}$ (IV. síknegyed) $\implies \varphi = 300^\circ = \frac{5\pi}{3}$ (vagy $-60^\circ$):
   $$z_6 = \mathbf{2\sqrt{3}(\cos 300^\circ + i\sin 300^\circ)} = 2\sqrt{3}\left(\cos\frac{5\pi}{3} + i\sin\frac{5\pi}{3}\right).$$

7. **$z_7 = -\sin 20^\circ + i\cos 20^\circ$:**
   Használjuk a $90^\circ$-kal való eltolás azonosságait: $\cos(90^\circ + \vartheta) = -\sin\vartheta$ és $\sin(90^\circ + \vartheta) = \cos\vartheta$! Így $\vartheta = 20^\circ$-ra $90^\circ + 20^\circ = 110^\circ$:
   $$z_7 = \mathbf{\cos 110^\circ + i\sin 110^\circ} \qquad (r = 1,\; \varphi = 110^\circ).$$

8. **$z_8 = -\cos\beta + i\sin\beta$:**
   Használjuk a $\cos(180^\circ - \beta) = -\cos\beta$ és $\sin(180^\circ - \beta) = \sin\beta$ azonosságokat (amelyek minden $\beta \in \mathbb{R}$-re igazak!):
   $$z_8 = \mathbf{\cos(180^\circ - \beta) + i\sin(180^\circ - \beta)} = \cos(\pi - \beta) + i\sin(\pi - \beta) \qquad (r = 1).$$

9. **$z_9 = 1 + \cos\alpha + i\sin\alpha$:**
   Alkalmazzuk a félszög-azonosságokat: $1 + \cos\alpha = 2\cos^2\frac{\alpha}{2}$ és $\sin\alpha = 2\sin\frac{\alpha}{2}\cos\frac{\alpha}{2}$. Emeljük ki a $2\cos\frac{\alpha}{2}$ tényezőt:
   $$z_9 = 2\cos^2\frac{\alpha}{2} + 2i\sin\frac{\alpha}{2}\cos\frac{\alpha}{2} = 2\cos\frac{\alpha}{2}\left(\cos\frac{\alpha}{2} + i\sin\frac{\alpha}{2}\right).$$
   **Vigyázat!** A trigonometrikus alakban a sugár nemnegatív ($r \ge 0$), ezért szét kell választani $\cos\frac{\alpha}{2}$ előjele szerint:
   - Ha $\cos\frac{\alpha}{2} > 0$: már trigonometrikus alak, $\mathbf{2\cos\frac{\alpha}{2}\left(\cos\frac{\alpha}{2} + i\sin\frac{\alpha}{2}\right)}$.
   - Ha $\cos\frac{\alpha}{2} < 0$: tegyük pozitívvá a sugarat egy $-1 = \cos 180^\circ + i\sin 180^\circ$ szorzóval ($180^\circ$-os eltolással):
     $$z_9 = \mathbf{-2\cos\frac{\alpha}{2}\left(\cos\left(\frac{\alpha}{2} + 180^\circ\right) + i\sin\left(\frac{\alpha}{2} + 180^\circ\right)\right)}.$$
   - Ha $\cos\frac{\alpha}{2} = 0$ (azaz $\alpha = (2k+1)180^\circ$): $z_9 = \mathbf{0}$ (a nullának nincs egyértelmű argumentuma, $r = 0$).

10. **$z_{10} = \dfrac{1 - i\operatorname{tg}\beta}{1 + i\operatorname{tg}\beta}$** (értelmezve, ha $\cos\beta \neq 0$, vagyis $\beta \neq \frac{\pi}{2} + k\pi$):
    Írjuk át $\operatorname{tg}\beta = \frac{\sin\beta}{\cos\beta}$ alakba, majd bővítsük a törtet $\cos\beta$-val:
    $$z_{10} = \frac{\cos\beta - i\sin\beta}{\cos\beta + i\sin\beta} = \frac{\cos(-\beta) + i\sin(-\beta)}{\cos\beta + i\sin\beta}.$$
    Két $1$ abszolút értékű szám hányadosának abszolút értéke $1$, szöge pedig a szögek különbsége ($-\beta - \beta = -2\beta$):
    $$z_{10} = \mathbf{\cos(-2\beta) + i\sin(-2\beta)}$$
    *(vagy $-2\beta \bmod 360^\circ$ szerint; ellenőrzés algebrailag: $(\cos\beta - i\sin\beta)^2 = \cos^2\beta - \sin^2\beta - 2i\sin\beta\cos\beta = \cos(2\beta) - i\sin(2\beta) = \cos(-2\beta) + i\sin(-2\beta)$!)*.

::: elmelet
**Elméleti háttér — a trigonometrikus alak csapdái ($\varphi$ szög és $r > 0$ előjel).**

1. **Miért NEM elég az $\operatorname{arctg}\frac{b}{a}$ képlet a szöghez?** Mert a tangens $\pi$ ($180^\circ$) periódusú, így $(a, b)$ és $(-a, -b)$ tangense ugyanaz, holott argumentumuk $180^\circ$-kal eltér! Mindig ellenőrizzük mind a $\cos\varphi = \frac{a}{r}$, mind a $\sin\varphi = \frac{b}{r}$ előjelét (vagy rajzoljuk le fejben, melyik síknegyedbe esik a pont).
2. **A „$+1$ eltüntetése” ($1 + \cos\alpha + i\sin\alpha$):** Geometria szemlélettel: az origóból húzzunk $1$ és $e^{i\alpha}$ vektorokat; ezek összege a két $1$ oldalú rombusz átlója, amely pontosan a szögfelező $\frac{\alpha}{2}$ irányába mutat, hossza pedig $\left|2\cos\frac{\alpha}{2}\right|$!
:::

---

## 13. feladat

Legyen $u = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ és $v = 3\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$. Számítsuk ki az $u \cdot v$ és az $\frac{u}{v}$ kifejezések értékét! A végeredményt trigonometrikus alakban adjuk meg.

**Megoldás.**

A trigonometrikus alakú komplex számok szorzási és osztási szabálya szerint:
- **Szorzáskor** az abszolút értékek összeszorzódnak ($r_1 r_2$), a szögek pedig **összeadódnak** ($\varphi_1 + \varphi_2$).
- **Osztáskor** az abszolút értékek elosztódnak ($\frac{r_1}{r_2}$), a szögek pedig **kivonódnak** ($\varphi_1 - \varphi_2$).

1. **Az $u \cdot v$ szorzat:**
   - Abszolút érték: $r = 2 \cdot 3 = 6$.
   - Szög: $\frac{\pi}{6} + \frac{\pi}{4} = \frac{2\pi + 3\pi}{12} = \frac{5\pi}{12}$.
   Tehát:
   $$u \cdot v = \mathbf{6\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)}.$$

2. **Az $\frac{u}{v}$ hányados:**
   - Abszolút érték: $r = \frac{2}{3}$.
   - Szög: $\frac{\pi}{6} - \frac{\pi}{4} = \frac{2\pi - 3\pi}{12} = -\frac{\pi}{12}$. (Ha a $[0, 2\pi)$ alaptartományban akarjuk megadni: $-\frac{\pi}{12} + 2\pi = \frac{23\pi}{12}$.)
   Tehát:
   $$\frac{u}{v} = \mathbf{\frac{2}{3}\left(\cos\left(-\frac{\pi}{12}\right) + i\sin\left(-\frac{\pi}{12}\right)\right)} = \mathbf{\frac{2}{3}\left(\cos\frac{23\pi}{12} + i\sin\frac{23\pi}{12}\right)}.$$

::: elmelet
**Elméleti háttér és bizonyítás — miért adódnak össze a szögek szorzáskor?**

Szorozzuk össze algebrailag a $z_1 = r_1(\cos\varphi_1 + i\sin\varphi_1)$ és $z_2 = r_2(\cos\varphi_2 + i\sin\varphi_2)$ számokat:
$$\begin{aligned}
z_1 z_2 &= r_1 r_2 \big[(\cos\varphi_1 \cos\varphi_2 - \sin\varphi_1 \sin\varphi_2) + i(\sin\varphi_1 \cos\varphi_2 + \cos\varphi_1 \sin\varphi_2)\big] \\
&= r_1 r_2 \big(\cos(\varphi_1 + \varphi_2) + i\sin(\varphi_1 + \varphi_2)\big),
\end{aligned}$$
a szinusz és koszinusz addíciós tételei miatt! Az osztáshoz elég észrevenni, hogy $z_2^{-1} = \frac{1}{r_2}(\cos(-\varphi_2) + i\sin(-\varphi_2))$ (hiszen szorzatuk $1 \cdot (\cos 0 + i\sin 0) = 1$), majd szorozni $z_1$-gyel. $\blacksquare$
:::

---

## 14. feladat

Mennyi $-\cos(50^\circ) - i\sin(50^\circ)$ szöge? Ha $z$ szöge $75^\circ$, akkor mennyi $2026/\overline{z}^4$ szöge? Ha $w$ abszolút értéke 1, szöge pedig $45^\circ$, akkor mennyi $w^3/\overline{w}$?

**Megoldás.**

*(Az argumentumokat a $[0^\circ, 360^\circ)$ intervallumban adjuk meg, megjegyezve az azzal kongruens negatív szöget is.)*

1. **A $-\cos 50^\circ - i\sin 50^\circ$ szöge:**
   A $-1 = \cos 180^\circ + i\sin 180^\circ$ tényezővel való szorzás (vagy a $\cos(\varphi + 180^\circ) = -\cos\varphi$, $\sin(\varphi + 180^\circ) = -\sin\varphi$ azonosság) miatt a szög $180^\circ$-kal nő (az origóra való tükrözés):
   $$-\cos 50^\circ - i\sin 50^\circ = \cos(50^\circ + 180^\circ) + i\sin(50^\circ + 180^\circ) = \cos 230^\circ + i\sin 230^\circ.$$
   **A szög: $230^\circ$** (vagy $-130^\circ$).

2. **A $2026 / \overline{z}^4$ szöge, ha $\arg z = 75^\circ$:**
   Használjuk az argumentum műveleti szabályait ($360^\circ$ többszöröséig):
   - $\arg(\overline{z}) = -\arg z = -75^\circ$ (a konjugált a valós tengelyre vett tükörkép).
   - $\arg(\overline{z}^4) = 4 \cdot \arg(\overline{z}) = 4 \cdot (-75^\circ) = -300^\circ$.
   - A $2026$ pozitív valós szám, így $\arg(2026) = 0^\circ$.
   - Osztáskor a szögek kivonódnak:
     $$\arg\left(\frac{2026}{\overline{z}^4}\right) = \arg(2026) - \arg(\overline{z}^4) = 0^\circ - (-300^\circ) = \mathbf{300^\circ} \qquad (\text{vagy } -60^\circ).$$

3. **A $w^3 / \overline{w}$ értéke, ha $|w| = 1$ és $\arg w = 45^\circ$:**
   Mivel $|w| = 1$, a 3. feladat szerint $\overline{w} = \frac{1}{w}$, vagyis $\frac{1}{\overline{w}} = w$!
   Ezért a tört egyszerűsíthető egyetlen hatvánnyá:
   $$\frac{w^3}{\overline{w}} = w^3 \cdot w = w^4.$$
   A Moivre-formula szerint ($|w| = 1$, $\arg w = 45^\circ$):
   $$w^4 = 1^4\big(\cos(4 \cdot 45^\circ) + i\sin(4 \cdot 45^\circ)\big) = \cos 180^\circ + i\sin 180^\circ = \mathbf{-1}.$$
   *(Ellenőrzés algebrailag: $w = \frac{1+i}{\sqrt{2}}$, $w^2 = i$, $w^4 = i^2 = -1$. ✓)*

::: elmelet
**Elméleti háttér — az argumentum „logaritmus-szerű” szabályai.**

A nem nulla komplex számoknál az argumentum (modulo $2\pi$, illetve $360^\circ$) pontosan úgy viselkedik, mint a logaritmus:
$$\arg(zw) \equiv \arg z + \arg w, \qquad \arg\left(\frac{z}{w}\right) \equiv \arg z - \arg w, \qquad \arg(z^n) \equiv n\arg z, \qquad \arg(\overline{z}) \equiv -\arg z.$$
Az Euler-formula ($z = r e^{i\varphi}$) révén ez teljesen érthető, hiszen a szorzás az $e^{i\varphi}$ kitevőinek összeadását jelenti! (Vigyázat: ha egy **negatív** valós számmal, pl. $-2026$-tal osztunk vagy szorzunk, annak argumentuma $180^\circ$, nem $0^\circ$!)
:::

---

## 15. feladat

Mondjuk ki, és bizonyítsuk be a Moivre-formulát természetes kitevőkre. A formula, valamint a binomiális tétel felhasználásával fejezzük ki a $\cos(3x)$ és a $\sin(3x)$ függvényeket kizárólag $\cos x$ és $\sin x$ hatványainak segítségével.

**Megoldás.**

### 1. A Moivre-formula kimondása és bizonyítása

**Tétel (Moivre-formula):** *Minden $x \in \mathbb{R}$ valós számra és minden $n \in \mathbb{N}$ természetes számra fennáll:*
$$(\cos x + i\sin x)^n = \cos(nx) + i\sin(nx).$$
*(Általánosabban $z = r(\cos x + i\sin x)$-re: $z^n = r^n(\cos(nx) + i\sin(nx))$.)*

**Bizonyítás ($n \in \mathbb{N}$ szerinti teljes indukcióval):**
- **Alapeset ($n = 0$ és $n = 1$):**
  - $n = 0$-ra: bal oldal $(\cos x + i\sin x)^0 = 1$, jobb oldal $\cos 0 + i\sin 0 = 1 + 0i = 1$. Igaz.
  - $n = 1$-re: $(\cos x + i\sin x)^1 = \cos x + i\sin x$. Igaz.
- **Indukciós lépés ($n \to n + 1$):**
  Tegyük fel, hogy egy rögzített $n \ge 0$-ra $(\cos x + i\sin x)^n = \cos(nx) + i\sin(nx)$.
  Szorozzuk meg mindkét oldalt $(\cos x + i\sin x)$-szel, majd alkalmazzuk a trigonometrikus addíciós tételeket:
  $$\begin{aligned}
  (\cos x + i\sin x)^{n+1} &= (\cos x + i\sin x)^n (\cos x + i\sin x) \\
  &= \big(\cos(nx) + i\sin(nx)\big)(\cos x + i\sin x) \\
  &= \big(\cos(nx)\cos x - \sin(nx)\sin x\big) + i\big(\sin(nx)\cos x + \cos(nx)\sin x\big) \\
  &= \cos\big((n + 1)x\big) + i\sin\big((n + 1)x\big).
  \end{aligned}$$
  Ez pontosan az állítás $(n + 1)$-re. A teljes indukció elve alapján a formula minden $n \in \mathbb{N}$-re igaz. $\blacksquare$

---

### 2. A $\cos(3x)$ és $\sin(3x)$ kifejezése a binomiális tétellel

Alkalmazzuk a Moivre-formulát $n = 3$-ra:
$$\cos(3x) + i\sin(3x) = (\cos x + i\sin x)^3.$$
Jelölje röviden $c = \cos x$ és $s = \sin x$, és fejtsük ki a jobb oldalt az $(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3$ binomiális tétellel:
$$\begin{aligned}
(\cos x + i\sin x)^3 &= c^3 + 3c^2 (is) + 3c (is)^2 + (is)^3 \\
&= c^3 + 3c^2 s\,i - 3cs^2 - s^3\,i \\
&= (c^3 - 3cs^2) + i(3c^2 s - s^3).
\end{aligned}$$
Mivel $\cos(3x), \sin(3x), c, s$ mind **valós** számok, két komplex szám egyenlőségéből a valós és képzetes részek külön-külön egyenlők:
$$\mathbf{\cos(3x) = \cos^3 x - 3\cos x \sin^2 x}, \qquad \mathbf{\sin(3x) = 3\cos^2 x \sin x - \sin^3 x}.$$

*(Ha egyetlen függvénnyel szeretnénk felírni a $\sin^2 x + \cos^2 x = 1$ felhasználásával:*
- $\cos(3x) = \cos^3 x - 3\cos x(1 - \cos^2 x) = 4\cos^3 x - 3\cos x$,
- $\sin(3x) = 3(1 - \sin^2 x)\sin x - \sin^3 x = 3\sin x - 4\sin^3 x$.)

::: elmelet
**Elméleti háttér — a Moivre-formula negatív kitevőkre és a Csebisev-polinomok.**

1. **Kiterjesztés negatív egészekre:** Ha $m = -n < 0$, akkor $(\cos x + i\sin x)^{-n} = \frac{1}{\cos(nx) + i\sin(nx)} = \cos(nx) - i\sin(nx) = \cos(-nx) + i\sin(-nx)$, tehát a Moivre-formula **minden $n \in \mathbb{Z}$ egész kitevőre** érvényes!
2. **Csebisev-polinomok ($T_n$):** A fenti eljárással tetszőleges $n \ge 1$-re kifejezhető $\cos(nx)$ kizárólag $\cos x$ hatványaival (mert a valós részben csak $\sin^{2k} x = (1 - \cos^2 x)^k$ páros hatványok szerepelnek!): például $T_2(c) = 2c^2 - 1$, $T_3(c) = 4c^3 - 3c$, $T_4(c) = 8c^4 - 8c^2 + 1$. Ezek az ún. elsőfajú Csebisev-polinomok, amelyek a közelítéselméletben kiemelt szerepet játszanak.
:::

---

## 16. feladat

Mennyi az értéke a $(\sin(\pi/12) + i\cos(\pi/12))^{12}$ és a $(1 + \cos(\pi/5) + i\sin(\pi/5))^5$ kifejezéseknek?

**Megoldás.**

Mindkét hatványozás előtt az alapot szabályos $r(\cos\varphi + i\sin\varphi)$ trigonometrikus alakra hozzuk, majd alkalmazzuk a Moivre-formulát!

### 1. $\left(\sin\frac{\pi}{12} + i\cos\frac{\pi}{12}\right)^{12}$

**Figyelem!** A zárójel belseje még **nem** szabályos trigonometrikus alak, mert a valós részben $\sin$ áll, a képzetesben pedig $\cos$!
Használjuk a pótszög-azonosságokat ($\sin\alpha = \cos(\frac{\pi}{2} - \alpha)$ és $\cos\alpha = \sin(\frac{\pi}{2} - \alpha)$):
$$\frac{\pi}{2} - \frac{\pi}{12} = \frac{6\pi - \pi}{12} = \frac{5\pi}{12}.$$
Tehát:
$$\sin\frac{\pi}{12} + i\cos\frac{\pi}{12} = \cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}.$$
Most már alkalmazható a Moivre-formula ($n = 12$-re):
$$\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)^{12} = \cos\left(12 \cdot \frac{5\pi}{12}\right) + i\sin\left(12 \cdot \frac{5\pi}{12}\right) = \cos(5\pi) + i\sin(5\pi) = -1 + 0i = \mathbf{-1}.$$

---

### 2. $\left(1 + \cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)^5$

1. **Az alap trigonometrikus alakra hozása:**
   A 12. feladat 9. részében levezetett félszög-átalakítással ($\alpha = \frac{\pi}{5}$, így $\frac{\alpha}{2} = \frac{\pi}{10}$, és $\cos\frac{\pi}{10} > 0$, mert $0 < \frac{\pi}{10} = 18^\circ < 90^\circ$):
   $$1 + \cos\frac{\pi}{5} + i\sin\frac{\pi}{5} = 2\cos^2\frac{\pi}{10} + 2i\sin\frac{\pi}{10}\cos\frac{\pi}{10} = 2\cos\frac{\pi}{10}\left(\cos\frac{\pi}{10} + i\sin\frac{\pi}{10}\right).$$
2. **Hatványozás a Moivre-formulával:**
   $$\begin{aligned}
   \left(1 + \cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)^5 &= \left(2\cos\frac{\pi}{10}\right)^5 \left(\cos\frac{\pi}{10} + i\sin\frac{\pi}{10}\right)^5 \\
   &= 32\cos^5\frac{\pi}{10} \left(\cos\frac{5\pi}{10} + i\sin\frac{5\pi}{10}\right) \\
   &= 32\cos^5\frac{\pi}{10} \left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right) \\
   &= \mathbf{32\cos^5\frac{\pi}{10} \cdot i}.
   \end{aligned}$$
3. **Pontos gyökös érték meghatározása (ráadás):**
   A szabályos ötszög (és tízszög) szögfüggvényeiből $\cos\frac{\pi}{5} = \cos 36^\circ = \frac{1 + \sqrt{5}}{4}$ (mert $x = 36^\circ$ esetén $\sin 2x = \sin 3x \implies 2\sin x\cos x = (4\cos^2 x - 1)\sin x \implies 4\cos^2 x - 2\cos x - 1 = 0$).
   Innen a félszög-képlettel:
   $$\cos^2\frac{\pi}{10} = \frac{1 + \cos\frac{\pi}{5}}{2} = \frac{1 + \frac{1 + \sqrt{5}}{4}}{2} = \frac{5 + \sqrt{5}}{8}.$$
   Tehát:
   $$32\cos^5\frac{\pi}{10}\, i = 32 \left(\frac{5 + \sqrt{5}}{8}\right)^2 \sqrt{\frac{5 + \sqrt{5}}{8}}\; i = \frac{32}{64}(30 + 10\sqrt{5})\sqrt{\frac{5 + \sqrt{5}}{8}}\; i = \mathbf{(15 + 5\sqrt{5})\sqrt{\frac{5 + \sqrt{5}}{8}}\; i} \approx 24{,}90\, i.$$

::: elmelet
**Elméleti háttér — az „ál-trigonometrikus” alak felismerése.**

Gyakori ZH-feladat a $(\sin\varphi + i\cos\varphi)^n$ vagy $(\cos\varphi - i\sin\varphi)^n$ alak: ha közvetlenül alkalmaznánk a Moivre-képletet $(\sin n\varphi + i\cos n\varphi)$-ként, az **teljesen hibás** lenne!
- $\cos\varphi - i\sin\varphi = \cos(-\varphi) + i\sin(-\varphi)$ (konjugált),
- $\sin\varphi + i\cos\varphi = \cos(\frac{\pi}{2} - \varphi) + i\sin(\frac{\pi}{2} - \varphi) = i(\cos\varphi - i\sin\varphi)$!
*(Ellenőrzés az 1. részre az utóbbival: $(\sin\alpha + i\cos\alpha)^{12} = i^{12}(\cos\alpha - i\sin\alpha)^{12} = 1 \cdot (\cos(-12\alpha) + i\sin(-12\alpha)) = \cos(-\pi) + i\sin(-\pi) = -1$!)*
:::

---

## 17. feladat

A Moivre-képlet felhasználásával számítsuk ki az $(1 - i)^{12}$ kifejezés értékét! A számolást trigonometrikus alakban végezzük el, de a végeredményt algebrai alakban adjuk meg.

**Megoldás.**

1. **Az $1 - i$ alap trigonometrikus alakra hozása:**
   - Abszolút értéke: $r = |1 - i| = \sqrt{1^2 + (-1)^2} = \sqrt{2}$.
   - Szöge: $\cos\varphi = \frac{1}{\sqrt{2}}$, $\sin\varphi = -\frac{1}{\sqrt{2}}$ (IV. síknegyed) $\implies \varphi = -\frac{\pi}{4}$ (vagy $\frac{7\pi}{4}$).
   Így:
   $$1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right).$$

2. **Hatványozás a Moivre-formulával:**
   $$\begin{aligned}
   (1 - i)^{12} &= (\sqrt{2})^{12} \left(\cos\left(12 \cdot \left(-\frac{\pi}{4}\right)\right) + i\sin\left(12 \cdot \left(-\frac{\pi}{4}\right)\right)\right) \\
   &= 2^{12/2} \big(\cos(-3\pi) + i\sin(-3\pi)\big) \\
   &= 2^6 (\cos\pi - i\sin\pi).
   \end{aligned}$$

3. **Visszaírás algebrai alakra:**
   Mivel $2^6 = 64$, $\cos(-3\pi) = \cos\pi = -1$ és $\sin(-3\pi) = 0$:
   $$(1 - i)^{12} = 64 \cdot (-1 + 0i) = \mathbf{-64}.$$

*Ellenőrzés algebrai úton:* $(1 - i)^2 = -2i$, így $(1 - i)^{12} = (-2i)^6 = (-2)^6 i^6 = 64 \cdot (-1) = -64$. ✓

::: elmelet
**Elméleti háttér — mikor ad valós vagy tisztán képzetes eredményt $(a + bi)^n$?**

A Moivre-formula azonnal megmutatja: $z^n = r^n(\cos(n\varphi) + i\sin(n\varphi))$ pontosan akkor:
- **valós**, ha $\sin(n\varphi) = 0 \iff n\varphi = k\pi$ ($k \in \mathbb{Z}$); itt $12 \cdot (-\frac{\pi}{4}) = -3\pi$ páratlan többszöröse $\pi$-nek, ezért negatív valós szám lett!
- **tisztán képzetes**, ha $\cos(n\varphi) = 0 \iff n\varphi = \frac{\pi}{2} + k\pi$ (pl. $(1 - i)^6 = -8i$ vagy $(1 - i)^2 = -2i$).
:::

---

## 18. feladat

Oldjuk meg az $x^4 = 5$ és az $x^3 = -27$ egyenleteket a komplex számok között. Adjuk meg az $x^6 = -1 + i\sqrt{3}$ és az $x^n = i$ egyenletek összes megoldását is.

**Megoldás.**

A $z = r(\cos\varphi + i\sin\varphi)$ ($r > 0$) komplex szám $n$-edik gyökei ($n \ge 1$) az alábbi képlettel adódnak:
$$x_k = \sqrt[n]{r}\left(\cos\frac{\varphi + 2k\pi}{n} + i\sin\frac{\varphi + 2k\pi}{n}\right), \qquad k = 0, 1, \dots, n - 1.$$

### 1. $x^4 = 5$
A jobb oldal $5 = 5(\cos 0 + i\sin 0)$ ($r = 5$, $\varphi = 0$). A negyedik gyökök ($n = 4$):
$$x_k = \sqrt[4]{5}\left(\cos\frac{2k\pi}{4} + i\sin\frac{2k\pi}{4}\right) = \sqrt[4]{5}\left(\cos\frac{k\pi}{2} + i\sin\frac{k\pi}{2}\right), \qquad k = 0, 1, 2, 3.$$
Kiszámítva mind a négy értéket:
- $k = 0$: $\sqrt[4]{5}(\cos 0 + i\sin 0) = \sqrt[4]{5}$,
- $k = 1$: $\sqrt[4]{5}(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}) = \sqrt[4]{5}\,i$,
- $k = 2$: $\sqrt[4]{5}(\cos\pi + i\sin\pi) = -\sqrt[4]{5}$,
- $k = 3$: $\sqrt[4]{5}(\cos\frac{3\pi}{2} + i\sin\frac{3\pi}{2}) = -\sqrt[4]{5}\,i$.

**Megoldáshalmaz:** $\mathbf{\big\{\sqrt[4]{5},\; \sqrt[4]{5}\,i,\; -\sqrt[4]{5},\; -\sqrt[4]{5}\,i\big\}}$.
*(Alternatíva algebrai szorzatbontással: $x^4 - 5 = (x^2 - \sqrt{5})(x^2 + \sqrt{5}) = 0 \implies x = \pm\sqrt[4]{5}$ vagy $\pm i\sqrt[4]{5}$.)*

---

### 2. $x^3 = -27$
A jobb oldal $-27 = 27(\cos 180^\circ + i\sin 180^\circ)$ ($r = 27$, $\varphi = 180^\circ$). Mivel $\sqrt[3]{27} = 3$:
$$x_k = 3\left(\cos\frac{180^\circ + k\cdot 360^\circ}{3} + i\sin\frac{180^\circ + k\cdot 360^\circ}{3}\right) = 3\big(\cos(60^\circ + k\cdot 120^\circ) + i\sin(60^\circ + k\cdot 120^\circ)\big)$$
($k = 0, 1, 2$):
- $k = 0$ ($60^\circ$): $x_0 = 3(\cos 60^\circ + i\sin 60^\circ) = 3\left(\frac{1}{2} + i\frac{\sqrt{3}}{2}\right) = \mathbf{\frac{3}{2} + \frac{3\sqrt{3}}{2}i}$,
- $k = 1$ ($180^\circ$): $x_1 = 3(\cos 180^\circ + i\sin 180^\circ) = \mathbf{-3}$,
- $k = 2$ ($300^\circ$): $x_2 = 3(\cos 300^\circ + i\sin 300^\circ) = 3\left(\frac{1}{2} - i\frac{\sqrt{3}}{2}\right) = \mathbf{\frac{3}{2} - \frac{3\sqrt{3}}{2}i}$.

---

### 3. $x^6 = -1 + i\sqrt{3}$
Hozzuk a jobb oldalt trigonometrikus alakra:
$$r = \sqrt{(-1)^2 + (\sqrt{3})^2} = 2, \qquad \cos\varphi = -\frac{1}{2},\; \sin\varphi = \frac{\sqrt{3}}{2} \implies \varphi = 120^\circ = \frac{2\pi}{3}.$$
Így $-1 + i\sqrt{3} = 2(\cos 120^\circ + i\sin 120^\circ)$. A $6$-odik gyökök ($k = 0, 1, 2, 3, 4, 5$):
$$x_k = \mathbf{\sqrt[6]{2}\big(\cos(20^\circ + k \cdot 60^\circ) + i\sin(20^\circ + k \cdot 60^\circ)\big)} = \sqrt[6]{2}\left(\cos\frac{(3k + 1)\pi}{9} + i\sin\frac{(3k + 1)\pi}{9}\right).$$
*(Fokban a hat gyök szögei rendre: $20^\circ,\; 80^\circ,\; 140^\circ,\; 200^\circ,\; 260^\circ,\; 320^\circ$.)*

---

### 4. $x^n = i$ ($n \ge 1$)
Hozzuk $i$-t trigonometrikus alakra: $i = 1 \cdot \left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right)$ ($r = 1$, $\varphi = \frac{\pi}{2}$).
Az $n$-edik gyökök ($k = 0, 1, \dots, n - 1$):
$$x_k = \sqrt[n]{1}\left(\cos\frac{\frac{\pi}{2} + 2k\pi}{n} + i\sin\frac{\frac{\pi}{2} + 2k\pi}{n}\right) = \mathbf{\cos\frac{(4k + 1)\pi}{2n} + i\sin\frac{(4k + 1)\pi}{2n}} \qquad (k = 0, 1, \dots, n - 1).$$

::: elmelet
**Elméleti háttér és bizonyítás — miért pontosan $n$ gyöke van a $x^n = z$ egyenletnek?**

1. **Közvetlen bizonyítás:** Ha $w = \rho(\cos\psi + i\sin\psi)$ megoldása a $w^n = r(\cos\varphi + i\sin\varphi)$ ($r > 0$) egyenletnek, akkor a Moivre-formula szerint:
   $$\rho^n(\cos(n\psi) + i\sin(n\psi)) = r(\cos\varphi + i\sin\varphi).$$
   Mivel $\rho, r > 0$, az abszolút értékek egyenlőségéből $\rho^n = r \implies \rho = \sqrt[n]{r}$ egyértelmű! A szögek pedig pontosan akkor adják ugyanazt a $\cos$ és $\sin$ értéket, ha $2\pi$ egész számú többszörösében térnek el:
   $$n\psi = \varphi + 2k\pi \iff \psi = \frac{\varphi + 2k\pi}{n} \qquad (k \in \mathbb{Z}).$$
   Két különböző $k_1, k_2 \in \mathbb{Z}$ pontosan akkor adja ugyanazt a pontot a körön, ha $\frac{2(k_1 - k_2)\pi}{n}$ a $2\pi$ egész többszöröse, azaz ha $n \mid (k_1 - k_2)$, vagyis $k_1 \equiv k_2 \pmod n$! Így a $k = 0, 1, \dots, n - 1$ értékek **pontosan $n$ darab** különböző gyököt adnak. $\blacksquare$
2. **Geometriai kép:** A gyökök egy origó középpontú, $\sqrt[n]{r}$ sugarú körbe írt **szabályos $n$-szög** csúcsai; egy gyök ismeretében a többit a $\frac{2\pi}{n}$ ($\frac{360^\circ}{n}$) szöggel való sorozatos elforgatással kapjuk meg!
:::

---

## 19. feladat

Határozzuk meg a $z = -8 + 8\sqrt{3}i$ komplex szám összes harmadik gyökét! A gyököket trigonometrikus alakban adjuk meg.

**Megoldás.**

1. **Hozzuk $z = -8 + 8\sqrt{3}i$-t trigonometrikus alakra:**
   - Abszolút értéke:
     $$r = |z| = \sqrt{(-8)^2 + (8\sqrt{3})^2} = \sqrt{64 + 64 \cdot 3} = \sqrt{64 \cdot 4} = 8 \cdot 2 = 16.$$
   - Argumentuma ($\varphi$):
     $$\cos\varphi = \frac{-8}{16} = -\frac{1}{2}, \qquad \sin\varphi = \frac{8\sqrt{3}}{16} = \frac{\sqrt{3}}{2}.$$
     Mivel $\cos\varphi < 0$ és $\sin\varphi > 0$, a pont a II. síknegyedben van, így $\varphi = 120^\circ = \frac{2\pi}{3}$.
   Tehát:
   $$z = 16(\cos 120^\circ + i\sin 120^\circ) = 16\left(\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}\right).$$

2. **A harmadik gyökök meghatározása ($n = 3$):**
   - A gyökök közös abszolút értéke: $\sqrt[3]{16} = \sqrt[3]{8 \cdot 2} = 2\sqrt[3]{2}$.
   - A szögek: $\varphi_k = \frac{120^\circ + k \cdot 360^\circ}{3} = 40^\circ + k \cdot 120^\circ$ ($k = 0, 1, 2$), radiánban $\frac{2\pi}{9} + k \frac{2\pi}{3}$.

   Így a három gyök trigonometrikus alakban:
   - $w_0 = \mathbf{2\sqrt[3]{2}(\cos 40^\circ + i\sin 40^\circ)} = 2\sqrt[3]{2}\left(\cos\frac{2\pi}{9} + i\sin\frac{2\pi}{9}\right)$,
   - $w_1 = \mathbf{2\sqrt[3]{2}(\cos 160^\circ + i\sin 160^\circ)} = 2\sqrt[3]{2}\left(\cos\frac{8\pi}{9} + i\sin\frac{8\pi}{9}\right)$,
   - $w_2 = \mathbf{2\sqrt[3]{2}(\cos 280^\circ + i\sin 280^\circ)} = 2\sqrt[3]{2}\left(\cos\frac{14\pi}{9} + i\sin\frac{14\pi}{9}\right)$.

::: elmelet
**Elméleti háttér — az $x^3 = z$ egyenlet és a casus irreducibilis.**

Érdekesség: ha egy valós együtthatós harmadfokú egyenletet (Cardano-képlettel) oldunk meg és mindhárom gyöke valós, akkor a képletben pontosan egy ilyen nem valós komplex szám harmadik gyöke jelenik meg (mint a $\sqrt[3]{-8 + 8\sqrt{3}i}$), amelynek szöge ($40^\circ$, azaz $\frac{2\pi}{9}$) nem fejezhető ki racionális négyzetgyökökkel — ez a híres *casus irreducibilis*, amely először kényszerítette ki a komplex számok használatát a valós algebrai problémákban!
:::

---

## 20. feladat

Legyen $k$ egy pozitív egész szám, és $\varepsilon = \cos(\frac{2\pi i}{k}) + \sin(\frac{2\pi i}{k})$. Mutassuk meg, hogy egy tetszőleges $n$ egész szám esetén az $S = \sum_{j=0}^{k-1} \varepsilon^{jn}$ összeg értéke $k$, ha $k \mid n$, és $0$, ha $k \nmid n$.

**Megoldás.**

*(Megjegyzés: a feladat szövegében nyomdahiba szerepel: a helyes definíció a szokásos primitív $k$-adik egységgyök, azaz $\varepsilon = \cos\frac{2\pi}{k} + i\sin\frac{2\pi}{k}$, ahol az $i$ képzetes egység a $\sin$ előtt áll, nem a szögben.)*

Először számoljuk ki $\varepsilon^n$-t a Moivre-formula segítségével:
$$\varepsilon^n = \cos\frac{2\pi n}{k} + i\sin\frac{2\pi n}{k}.$$
Mikor egyenlő $\varepsilon^n$ az $1$-gyel? A szög pontosan akkor egész számú többszöröse $2\pi$-nek, ha $\frac{n}{k} \in \mathbb{Z}$, vagyis:
$$\varepsilon^n = 1 \iff k \mid n.$$
*(Továbbá minden $n \in \mathbb{Z}$-re $(\varepsilon^n)^k = \varepsilon^{nk} = \cos(2\pi n) + i\sin(2\pi n) = 1$.)*

Írjuk át az összeget a $q = \varepsilon^n$ jelöléssel:
$$S = \sum_{j=0}^{k-1} \varepsilon^{jn} = \sum_{j=0}^{k-1} (\varepsilon^n)^j = \sum_{j=0}^{k-1} q^j = 1 + q + q^2 + \dots + q^{k-1}.$$

Vizsgáljuk meg a két esetet:
1. **Ha $k \mid n$:**
   Ekkor $q = \varepsilon^n = 1$, így az összeg minden egyes tagja $1^j = 1$:
   $$S = \underbrace{1 + 1 + \dots + 1}_{k\text{ db}} = \mathbf{k}.$$

2. **Ha $k \nmid n$:**
   Ekkor $q = \varepsilon^n \neq 1$, viszont $q^k = 1$. Mivel $q \neq 1$, a mértani sorozat részletösszegének képlete ($q - 1 \neq 0$!) alkalmazható:
   $$S = \sum_{j=0}^{k-1} q^j = \frac{q^k - 1}{q - 1} = \frac{1 - 1}{q - 1} = \mathbf{0}. \qquad \blacksquare$$

*(Alternatíva a 2. esethez eltolással: mivel $qS = q + q^2 + \dots + q^k = S - 1 + q^k = S$, ezért $(q - 1)S = 0$, és mivel $q \neq 1$, csak $S = 0$ lehet!)*

::: elmelet
**Elméleti háttér — az egységgyökök ortogonalitása és a gyökszűrő (multiszekció).**

Ez az egyszerű összegképlet a kombinatorika, a számelmélet és a jelfeldolgozás egyik legfontosabb alapköve:
1. **Karakter-ortogonalitás ($\mathbb{Z}_k$-n):** Ha $k \mid (a - b)$, akkor $\sum_{j=0}^{k-1} \varepsilon^{j(a-b)} = k$, különben $0$ — ez a **diszkrét Fourier-transzformáció (DFT)** invertálási alapja!
2. **Gyökszűrő (egy polinom vagy sorozat minden $k$-adik együtthatójának kiemelése):**
   Ha $P(x) = \sum_{n=0}^N c_n x^n$ polinom, akkor:
   $$\frac{1}{k}\sum_{j=0}^{k-1} P(\varepsilon^j x) = \sum_{n=0}^N c_n x^n \left(\frac{1}{k}\sum_{j=0}^{k-1} \varepsilon^{jn}\right) = \sum_{k \mid n} c_n x^n!$$
   Például $P(x) = (1 + x)^n$-re alkalmazva $x = 1$-ben pontosan megkapjuk a $\sum_{k \mid m} \binom{n}{m}$ összeget (a 3. feladatsor 1. feladatának 16. példája pontosan ennek a $k = 2$, $\varepsilon = -1$ esete volt!).
:::

---

## 21. feladat

A komplex számok trigonometrikus alakja és a binomiális tétel felhasználásával hozzuk zárt alakra (vagyis szumma nélküli kifejezésre) az alábbi két összeget:
$$S_n = \sum_{k=0}^{n} \binom{n}{k} \cos(kx), \quad \text{illetve} \quad T_n = \sum_{k=0}^{n} \binom{n}{k} \sin(kx).$$

**Megoldás.**

1. **A két valós összeg egyesítése egyetlen komplex összegbe:**
   Képezzük a $S_n + i T_n$ komplex összeget! Mivel a binomiális együtthatók valósak:
   $$S_n + i T_n = \sum_{k=0}^n \binom{n}{k} \cos(kx) + i \sum_{k=0}^n \binom{n}{k} \sin(kx) = \sum_{k=0}^n \binom{n}{k} \big(\cos(kx) + i\sin(kx)\big).$$
   Legyen $w = \cos x + i\sin x$. A Moivre-formula szerint minden $k \ge 0$-ra $w^k = \cos(kx) + i\sin(kx)$. Helyettesítsük be és alkalmazzuk a binomiális tételt:
   $$S_n + i T_n = \sum_{k=0}^n \binom{n}{k} w^k \cdot 1^{n-k} = (1 + w)^n.$$

2. **Az $1 + w$ alap átírása félszög-képletekkel:**
   Használjuk az $1 + \cos x = 2\cos^2\frac{x}{2}$ és $\sin x = 2\sin\frac{x}{2}\cos\frac{x}{2}$ azonosságokat:
   $$1 + w = (1 + \cos x) + i\sin x = 2\cos^2\frac{x}{2} + 2i\sin\frac{x}{2}\cos\frac{x}{2} = 2\cos\frac{x}{2}\left(\cos\frac{x}{2} + i\sin\frac{x}{2}\right).$$

3. **Hatványozás a Moivre-formulával:**
   Emeljük $n$-edik hatványra! Figyeljük meg, hogy a kiemelt $2\cos\frac{x}{2}$ valós szám (akkor is igaz rá a $(r z)^n = r^n z^n$ azonosság, ha $\cos\frac{x}{2} < 0$, és $n = 0$-ra vagy $\cos\frac{x}{2} = 0$-ra is, ha $n \ge 1$!):
   $$S_n + i T_n = (1 + w)^n = \left(2\cos\frac{x}{2}\right)^n \left(\cos\frac{x}{2} + i\sin\frac{x}{2}\right)^n = 2^n \cos^n\frac{x}{2} \left(\cos\frac{nx}{2} + i\sin\frac{nx}{2}\right).$$

4. **A valós és képzetes részek szétválasztása:**
   Mivel $S_n, T_n, 2^n \cos^n\frac{x}{2}, \cos\frac{nx}{2}, \sin\frac{nx}{2}$ mind valós számok, a valós és képzetes részek összevetésével azonnal megkapjuk mindkét zárt alakot:
   $$\mathbf{S_n = 2^n \cos^n\frac{x}{2}\, \cos\frac{nx}{2}}, \qquad \mathbf{T_n = 2^n \cos^n\frac{x}{2}\, \sin\frac{nx}{2}}.$$

*Ellenőrzés speciális esetekre:*
- $x = 0$-ra: $S_n = \sum \binom{n}{k} = 2^n \cdot 1^n \cdot 1 = 2^n$, $T_n = 0$. ✓
- $x = \pi$-re: $S_n = \sum (-1)^k \binom{n}{k} = 0$ ($n \ge 1$), képletünk: $2^n \cos^n\frac{\pi}{2} \cdots = 0$. ✓
- $n = 1$-re: $S_1 = 1 + \cos x = 2\cos^2\frac{x}{2}$, $T_1 = \sin x = 2\cos\frac{x}{2}\sin\frac{x}{2}$. ✓

::: elmelet
**Elméleti háttér — az „emeljük fel a valós összeget $\mathbb{C}$-be” technika.**

A $\sum c_k \cos(kx)$ és $\sum c_k \sin(kx)$ típusú trigonometrikus összegek valós számolással (addíciós tételekkel) gyakran rendkívül bonyolultak. Ha azonban $\cos(kx) + i\sin(kx) = e^{ikx} = w^k$-ként a komplex síkba emeljük őket, **mértani sorozatokká, binomiális összegekké vagy hatványsorokká** válnak!
- Például ugyanezzel a módszerrel egy lépésben kijön a $\sum_{k=0}^n \cos(kx)$ és $\sum_{k=0}^n \sin(kx)$ (Dirichlet-mag) zárt alakja is: $\sum_{k=0}^n w^k = \frac{w^{n+1} - 1}{w - 1}$!
:::

---

## 22. feladat

Rajzoljuk le a komplex síkon a következő halmazokat: $\{z : \operatorname{Im}(z - 2 + i) \ge 1\}$, $\{z : \operatorname{Re}(z - 2i) \le \operatorname{Im}(z + 1)\}$, $\{z : |z + 2 - 3i| < 2\}$, $\{z : |z - 1 - i| = |z + 3 + i|\}$, $\{z : z - \overline{z} = 4i\}$, $\{z : z\overline{z} - 2\operatorname{Re}(z) = 0\}$, $\{z : 1/z = 2\overline{z}\}$, $\{z \in \mathbb{C} : \operatorname{Im}((z - i)/(z + i)) = 0\}$.

**Megoldás.**

Írjuk minden $z \in \mathbb{C}$ pontot a derékszögű $(x, y)$ koordinátákkal: $z = x + yi$ ($x, y \in \mathbb{R}$, tehát $x = \operatorname{Re} z$ a vízszintes tengely, $y = \operatorname{Im} z$ a függőleges tengely).

1. **$\{z : \operatorname{Im}(z - 2 + i) \ge 1\}$:**
   $z - 2 + i = (x - 2) + (y + 1)i$, így $\operatorname{Im}(z - 2 + i) = y + 1$.
   A feltétel: $y + 1 \ge 1 \iff \mathbf{y \ge 0}$.
   - **Geometriai alakzat (rajz leírása):** A **zárt felső félsík** — vagyis a valós ($x$) tengely (folytonos vonallal, mert megengedett az egyenlőség) és a felette lévő teljes tartomány.

2. **$\{z : \operatorname{Re}(z - 2i) \le \operatorname{Im}(z + 1)\}$:**
   $z - 2i = x + (y - 2)i \implies \operatorname{Re}(z - 2i) = x$, és $z + 1 = (x + 1) + yi \implies \operatorname{Im}(z + 1) = y$.
   A feltétel: $x \le y \iff \mathbf{y \ge x}$.
   - **Geometriai alakzat:** Az **$y = x$ egyenes** (a $45^\circ$-os első-harmadik negyedes szögfelező, folytonos határvonallal) és a **felette (tőle balra felfelé) elhelyezkedő zárt félsík**.

3. **$\{z : |z + 2 - 3i| < 2\}$:**
   Írjuk át távolság alakba: $|z - (-2 + 3i)| < 2$. Mivel $|z - z_0|$ a $z$ és $z_0$ pontok euklideszi távolsága a komplex síkon, a feltétel pontosan azokból a pontokból áll, amelyek távolsága a $(-2, 3)$ ponttól szigorúan kisebb $2$-nél:
   $$(x + 2)^2 + (y - 3)^2 < 4.$$
   - **Geometriai alakzat:** **Nyílt körlap**, középpontja a $-2 + 3i$, azaz **$(-2, 3)$** pont, sugara **$R = 2$** (a határkörvonalat **szaggatott vonallal** rajzoljuk, mert a $< 2$ miatt a körvonal pontjai nem tartoznak bele).

4. **$\{z : |z - 1 - i| = |z + 3 + i|\}$:**
   Írjuk át két ponttól mért távolság egyenlőségének alakjára:
   $$|z - (1 + i)| = |z - (-3 - i)|.$$
   Azon pontok mértani helye a síkon, amelyek egyenlő távolságra vannak az $A(1, 1)$ és a $B(-3, -1)$ pontoktól, pontosan az **$AB$ szakasz felezőmerőlegese**!
   Számoljuk ki az egyenletét koordinátákkal is:
   $$(x - 1)^2 + (y - 1)^2 = (x + 3)^2 + (y + 1)^2$$
   $$x^2 - 2x + 1 + y^2 - 2y + 1 = x^2 + 6x + 9 + y^2 + 2y + 1 \iff 8x + 4y + 8 = 0 \iff \mathbf{y = -2x - 2}.$$
   - **Geometriai alakzat:** Az **$y = -2x - 2$ egyenes**, amely átmegy az $AB$ szakasz $F(-1, 0)$ felezőpontján és a $(0, -2)$ ponton, meredeksége $-2$ (merőleges az $AB$ szakaszra, amelynek meredeksége $\frac{1 - (-1)}{1 - (-3)} = \frac{1}{2}$).

5. **$\{z : z - \overline{z} = 4i\}$:**
   Mivel $z - \overline{z} = (x + yi) - (x - yi) = 2yi$, az egyenlet:
   $$2yi = 4i \iff \mathbf{y = 2}$$
   ($x \in \mathbb{R}$ tetszőleges).
   - **Geometriai alakzat:** A valós tengellyel párhuzamos **vízszintes egyenes** az $y = 2$ magasságban (átmegy a $(0, 2)$, azaz $2i$ ponton).

6. **$\{z : z\overline{z} - 2\operatorname{Re}(z) = 0\}$:**
   Helyettesítsük be $z\overline{z} = x^2 + y^2$ és $\operatorname{Re}(z) = x$-et:
   $$x^2 + y^2 - 2x = 0.$$
   Alakítsuk teljes négyzetté $x$-re:
   $$(x^2 - 2x + 1) + y^2 = 1 \iff \mathbf{(x - 1)^2 + y^2 = 1}.$$
   - **Geometriai alakzat:** **Körvonal** (csak a határ!), középpontja a **$1 + 0i = (1, 0)$** pont, sugara **$R = 1$** (átmegy az origón, $(2, 0)$-n, $(1, 1)$-en és $(1, -1)$-en).

7. **$\{z : 1/z = 2\overline{z}\}$:**
   Először figyeljünk az értelmezési tartományra: a nevező miatt $z \neq 0$! Szorozzuk meg az egyenletet $z$-vel:
   $$1 = 2 z \overline{z} = 2 |z|^2 \iff |z|^2 = \frac{1}{2} \iff \mathbf{|z| = \frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2}}.$$
   *(Mivel $|z| > 0$, a $z \neq 0$ feltétel automatikusan teljesül.)*
   - **Geometriai alakzat:** **Origó középpontú körvonal**, sugara **$R = \frac{1}{\sqrt{2}} \approx 0{,}707$** (egyenlete $x^2 + y^2 = \frac{1}{2}$).

8. **$\{z \in \mathbb{C} : \operatorname{Im}((z - i)/(z + i)) = 0\}$:**
   Itt a nevező miatt kikötjük, hogy $z \neq -i$ (azaz $(x, y) \neq (0, -1)$).
   Bővítsük a törtet a nevező konjugáltjával, $\overline{z + i} = \overline{z} - i$-vel:
   $$\frac{z - i}{z + i} = \frac{(z - i)(\overline{z} - i)}{|z + i|^2} = \frac{z\overline{z} - i(z + \overline{z}) + i^2}{|z + i|^2} = \frac{(x^2 + y^2 - 1) - 2x\,i}{x^2 + (y + 1)^2}.$$
   Ennek a komplex számnak a képzetes része:
   $$\operatorname{Im}\left(\frac{z - i}{z + i}\right) = \frac{-2x}{x^2 + (y + 1)^2}.$$
   Egy tört akkor nulla, ha a számlálója $0$ (és a nevező nem $0$): $-2x = 0 \iff \mathbf{x = 0}$ (és $z \neq -i$).
   - **Geometriai alakzat:** A teljes **képzetes (függőleges) tengely, kivéve a $-i = (0, -1)$ pontot** (a $-i$ helyén kis üres karikát rajzolunk!).
   *(Geometriai ellenőrzés: $\operatorname{Im} w = 0$ azt jelenti, hogy $w = \frac{z - i}{z + i} \in \mathbb{R}$, vagyis a $z$-től $i$-be és $-i$-be mutató vektorok iránya megegyezik vagy ellentétes — ez pontosan akkor történik meg, ha $z$ rajta van az $i$ és $-i$ pontokon átmenő egyenesen, azaz a képzetes tengelyen, és $z \neq -i$!)*

::: elmelet
**Elméleti háttér — a komplex síkbeli mértani helyek szótára.**

| Komplex feltétel | Geometriai jelentés |
|:---|:---|
| $|z - z_0| = R$ ($< R$, $\le R$) | $z_0$ középpontú, $R$ sugarú kör (nyílt / zárt körlap) |
| $|z - z_1| = |z - z_2|$ | A $z_1$ és $z_2$ pontokat összekötő szakasz felezőmerőlegese |
| $z\overline{z} + \overline{a}z + a\overline{z} + c = 0$ ($c \in \mathbb{R}$) | Kör (ha $|a|^2 > c$): $|z + a|^2 = |a|^2 - c$ |
| $\operatorname{Im}\left(\frac{z - a}{z - b}\right) = 0$ ($a \neq b$) | Az $a$-n és $b$-n átmenő egyenes, $b$ kivételével |
| $\operatorname{Re}\left(\frac{z - a}{z - b}\right) = 0$ ($a \neq b$) | Az $ab$ átmérőjű Thalesz-kör, $b$ kivételével |
:::

---

## 23. feladat

A sík mely geometriai transzformációinak felelnek meg a komplex számok halmazának alábbi leképezései: $z \mapsto -2z + 1 - i$, $z \mapsto (1 - i\sqrt{3})z$, $z \mapsto 1/\overline{z}$.

**Megoldás.**

### 1. $f_1(z) = -2z + 1 - i$

Keressük meg a leképezés **fixpontját** ($z_0 = f_1(z_0)$):
$$z_0 = -2z_0 + 1 - i \iff 3z_0 = 1 - i \iff z_0 = \frac{1 - i}{3} = \frac{1}{3} - \frac{1}{3}i.$$
Vonjuk ki a $z_0 = -2z_0 + 1 - i$ egyenletet az $f_1(z) = -2z + 1 - i$ formulából:
$$f_1(z) - z_0 = -2(z - z_0).$$
Mivel a szorzó $-2 = 2(\cos 180^\circ + i\sin 180^\circ)$:
- **Egyetlen transzformációként:** **Középpontos hasonlóság** a **$z_0 = \frac{1 - i}{3}$** (azaz $\left(\frac{1}{3}, -\frac{1}{3}\right)$) középpontra, **$\lambda = -2$ aránnyal** (ami $z_0$ körüli $180^\circ$-os forgatás — középpontos tükrözés — és $2$-szeres nagyítás).
- **Kompozícióként (ha az origóból indulunk):** Origó körüli $180^\circ$-os forgatás ($z \mapsto -z$), majd $2$-szeres nagyítás az origóból ($z \mapsto 2z$), végül eltolás az $1 - i = (1, -1)$ vektorral.

---

### 2. $f_2(z) = (1 - i\sqrt{3})z$

Írjuk fel az $a = 1 - i\sqrt{3}$ szorzót trigonometrikus alakban!
- Abszolút értéke: $|a| = \sqrt{1^2 + (-\sqrt{3})^2} = \sqrt{1 + 3} = 2$.
- Argumentuma: $\cos\varphi = \frac{1}{2}$, $\sin\varphi = -\frac{\sqrt{3}}{2}$ (IV. síknegyed) $\implies \varphi = -60^\circ$ (vagy $300^\circ$).

Mivel a komplex szorzásnál a sugarak szorzódnak és a szögek összeadódnak:
- minden $z$ pont távolsága az origótól **$2$-szeresére** nő,
- minden $z$ helyvektora az origó körül **$-60^\circ$-kal** (azaz az óramutató járásával megegyezően $60^\circ$-kal, vagy pozitív irányban $300^\circ$-kal) elfordul.

Tehát a leképezés: **origó középpontú forgatva nyújtás**, **$-60^\circ$-os forgatási szöggel** és **$2$-szeres nagyítási aránnyal**.

---

### 3. $f_3(z) = \dfrac{1}{\overline{z}}$ ($z \neq 0$)

Bővítsük a törtet $z$-vel:
$$f_3(z) = \frac{1}{\overline{z}} = \frac{z}{z \overline{z}} = \frac{z}{|z|^2} = \frac{1}{|z|} \cdot \frac{z}{|z|}.$$
Elemezzük a képvektor irányát és hosszát ($z = r(\cos\varphi + i\sin\varphi)$ esetén):
- **Iránya:** A $\frac{1}{|z|^2}$ szorzó pozitív valós szám, így $f_3(z)$ pontosan **ugyanazon az origóból induló félegyenesen** fekszik, mint $z$ ($\arg f_3(z) = -\arg\overline{z} = \arg z$)!
- **Távolsága az origótól:** $|f_3(z)| = \frac{1}{|z|}$, tehát az origótól mért távolságok szorzata $1$: $|z| \cdot |f_3(z)| = 1$.

Tehát a leképezés a **geometriai inverzió az egységkörre** (az origó középpontú, $1$ sugarú körre vonatkozó körinverzió)!
*(Megjegyzés: ha egy ábra szimmetriáját vizsgáljuk, $z \mapsto 1/z$ az egységkörre való inverzió **és** a valós tengelyre való tükrözés kompozíciója lenne; itt a konjugált még egy valós tengelyre tükrözést hozzátesz, így a kettő kiejti egymást, és a tiszta körinverziót kapjuk!)*

::: elmelet
**Elméleti háttér — az affin hasonlóságok és a Möbius-transzformációk alapjai.**

1. **Irányítástartó hasonlóságok:** A sík *minden* irányítástartó hasonlósági transzformációja pontosan $z \mapsto az + b$ ($a, b \in \mathbb{C}$, $a \neq 0$) alakú!
   - Ha $a = 1$: eltolás a $b$ vektorral.
   - Ha $a \neq 1$: mindig van egyetlen fixpontja ($z_0 = \frac{b}{1 - a}$), amely körül $|a|$ arányú nyújtás és $\arg a$ szögű forgatás történik.
2. **Irányításváltó hasonlóságok:** Minden irányításváltó hasonlóság $z \mapsto a\overline{z} + b$ ($a \neq 0$) alakú (tükrözés + forgatva nyújtás / csúszva tükrözés).
3. **Möbius-transzformációk és inverzió:** A $z \mapsto \frac{az + b}{cz + d}$ ($ad - bc \neq 0$) törtracionális leképezések (és a $\overline{z}$-s körinverziók) kör- és egyenestartók (az egyeneseket végtelen sugarú köröknek tekintve), valamint szögtartók!
:::

---

## 24. feladat

Igazoljuk, hogy egy paralelogramma oldalai hosszának négyzetösszege ugyanaz, mint az átlói hosszának négyzetösszege, és fogalmazzuk meg a megfelelő komplex azonosságot.

**Megoldás.**

### 1. Geometriai felállítás a komplex síkon

Toljuk el a paralelogrammát úgy, hogy egyik csúcsa az origóba ($0$) essen (az eltolás nem változtatja az oldalak és átlók hosszát). Jelölje a $0$-ból induló két szomszédos oldalát alkotó vektorokhoz tartozó komplex számokat $u \in \mathbb{C}$ és $v \in \mathbb{C}$.
Ekkor a paralelogramma négy csúcsa a komplex síkon:
$$0, \qquad u, \qquad v, \qquad u + v.$$
- A négy oldal hossza: $|u|$, $|v|$, $|u|$, $|v|$, így az **oldalak hosszának négyzetösszege**:
  $$|u|^2 + |v|^2 + |u|^2 + |v|^2 = 2|u|^2 + 2|v|^2.$$
- A két átló a $0$-t az $(u + v)$-vel, illetve a $v$-t az $u$-val összekötő szakasz; ezek hossza $|u + v|$, illetve $|u - v|$. Így az **átlók hosszának négyzetösszege**:
  $$|u + v|^2 + |u - v|^2.$$

### 2. A komplex azonosság megfogalmazása és bizonyítása

**A megfelelő komplex azonosság (paralelogramma-szabály):** *Tetszőleges $u, v \in \mathbb{C}$ komplex számokra:*
$$|u + v|^2 + |u - v|^2 = 2\big(|u|^2 + |v|^2\big).$$

**Bizonyítás:**
Használjuk a $|w|^2 = w \overline{w}$ alapazonosságot és a konjugálás additivitását ($\overline{u \pm v} = \overline{u} \pm \overline{v}$):
$$\begin{aligned}
|u + v|^2 &= (u + v)\overline{(u + v)} = (u + v)(\overline{u} + \overline{v}) = u\overline{u} + u\overline{v} + v\overline{u} + v\overline{v} = |u|^2 + |v|^2 + (u\overline{v} + \overline{u}v), \\
|u - v|^2 &= (u - v)\overline{(u - v)} = (u - v)(\overline{u} - \overline{v}) = u\overline{u} - u\overline{v} - v\overline{u} + v\overline{v} = |u|^2 + |v|^2 - (u\overline{v} + \overline{u}v).
\end{aligned}$$
Adjuk össze a két egyenletet! A vegyes $(u\overline{v} + \overline{u}v)$ (azaz $2\operatorname{Re}(u\overline{v})$) tagok ellentétes előjelűek, így **kiejtik egymást**:
$$|u + v|^2 + |u - v|^2 = \big(|u|^2 + |v|^2\big) + \big(|u|^2 + |v|^2\big) = 2|u|^2 + 2|v|^2. \qquad \blacksquare$$

*(Geometriai értelmezés a koszinusztétellel: az egyik átló négyzetére $|u+v|^2 = |u|^2 + |v|^2 + 2|u||v|\cos\gamma$, a másikra $|u-v|^2 = |u|^2 + |v|^2 - 2|u||v|\cos\gamma$ teljesül — pontosan ezt láttuk komplex alakban, ahol $\operatorname{Re}(u\overline{v}) = |u||v|\cos\gamma$!)*

::: elmelet
**Elméleti háttér — a paralelogramma-azonosság mint a skaláris szorzat kritériuma (Jordan–Neumann-tétel).**

1. A paralelogramma-szabály nemcsak a komplex számokra, hanem **minden belső szorzatos (skaláris szorzatos) vektortérre** (Hilbert-térre) igaz, hiszen $\|u \pm v\|^2 = \|u\|^2 + \|v\|^2 \pm 2\langle u, v \rangle$.
2. **Neumann János és Pascual Jordan híres tétele (1935):** Ha egy normált vektortérben a norma teljesíti a $\|u + v\|^2 + \|u - v\|^2 = 2(\|u\|^2 + \|v\|^2)$ paralelogramma-azonosságot, akkor a norma **biztosan származtatható egy skaláris szorzatból** (a polarizációs azonosság segítségével: $\langle u, v \rangle = \frac{1}{4}(\|u+v\|^2 - \|u-v\|^2)$)!
3. A komplex síkon ennek egy másik szép alkalmazása a háromszög súlyvonalának hossza ($m_c = \frac{1}{2}|u + v|$): $m_c^2 = \frac{2a^2 + 2b^2 - c^2}{4}$ azonnal következik a fenti képletből!
:::

# Algebra és számelmélet – 6. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Kongruencia és műveletek:** $a \equiv b \pmod m \iff m \mid (a - b)$. A kongruencia ekvivalenciareláció, és kompatibilis az összeadással, kivonással, szorzással és hatványozással.
- **Teljes és redukált maradékrendszer:** Egy $m$-elemű $\{r_1, \dots, r_m\}$ halmaz **teljes maradékrendszer** modulo $m$, ha elemei páronként inkongruensek modulo $m$. Egy $\varphi(m)$-elemű halmaz **redukált maradékrendszer** modulo $m$, ha minden eleme relatív prím $m$-hez, és elemei páronként inkongruensek modulo $m$.
- **Kis Fermat-tétel és Euler–Fermat-tétel:** Ha $\operatorname{lnko}(a, m) = 1$, akkor $a^{\varphi(m)} \equiv 1 \pmod m$. Prím $m = p$ és $p \nmid a$ esetén $a^{p-1} \equiv 1 \pmod p$, illetve minden $a \in \mathbb{Z}$-re $a^p \equiv a \pmod p$.
- **Lineáris kongruenciák és diofantoszi egyenletek:** Az $ax \equiv b \pmod m$ kongruencia (illetve az $ax + my = b$ egyenlet) pontosan akkor oldható meg, ha $d = (a, m) \mid b$; ekkor modulo $m$ pontosan $d$ darab inkongruens megoldás létezik (egy modulo $\frac{m}{d}$ osztály).
- **Kínai maradéktétel (CRT):** Ha az $m_1, \dots, m_k$ modulusok páronként relatív prímek, akkor az $x \equiv c_i \pmod{m_i}$ ($i = 1, \dots, k$) szimultán kongruenciarendszernek létezik megoldása, és az egyértelmű modulo $M = m_1 m_2 \cdots m_k$.
- **Primitív pitagoraszi számhármasok:** Az $a^2 + b^2 = c^2$ egyenlet $(a, b, c) = 1$ pozitív egész megoldásai (amelyekben $b$ páros) pontosan $a = u^2 - v^2$, $b = 2uv$, $c = u^2 + v^2$ alakúak, ahol $u > v > 0$, $(u, v) = 1$ és $u \not\equiv v \pmod 2$.

---

## 1. feladat

Igazoljuk a kongruencia alábbi elemi tulajdonságait:

(1) $a \equiv b \pmod m$, akkor $b \equiv a \pmod m$

(2) $a \equiv b \pmod m$ és $b \equiv c \pmod m$, akkor $a \equiv c \pmod m$

(3) $a \equiv a' \pmod m$ és $b \equiv b' \pmod m$, akkor $a + a' \equiv b + b' \pmod m$, $ab \equiv a'b' \pmod m$

(4) $x, y \in \mathbb{Z}$, $a \equiv a' \pmod m$ és $b \equiv b' \pmod m$, akkor $xa + yb \equiv xa' + yb' \pmod m$.

**Megoldás.**

Induljunk ki a kongruencia definíciójából: $u \equiv v \pmod m \iff m \mid (u - v)$, vagyis létezik olyan $k \in \mathbb{Z}$ egész szám, hogy $u - v = km$.

**(1) Szimmetria:**
Ha $a \equiv b \pmod m$, akkor $m \mid a - b$, azaz $a - b = km$ valamely $k \in \mathbb{Z}$-re. Szorozzuk meg mindkét oldalt $(-1)$-gyel:
$$b - a = -(a - b) = (-k)m.$$
Mivel $-k \in \mathbb{Z}$, azért $m \mid b - a$, vagyis **$b \equiv a \pmod m$**.

**(2) Tranzitivitás:**
Ha $a \equiv b \pmod m$ és $b \equiv c \pmod m$, akkor léteznek $k_1, k_2 \in \mathbb{Z}$ úgy, hogy $a - b = k_1 m$ és $b - c = k_2 m$. Adjuk össze a két egyenlőséget (a $b$ kiesik!):
$$a - c = (a - b) + (b - c) = k_1 m + k_2 m = (k_1 + k_2)m.$$
Mivel $k_1 + k_2 \in \mathbb{Z}$, ezért $m \mid a - c$, vagyis **$a \equiv c \pmod m$**.

**(3) Összeadás és szorzás kongruenciával:**
*(Megjegyzés: a feladatlapban szereplő $a + a' \equiv b + b' \pmod m$ sajtóhiba; a helyes állítás **$a + b \equiv a' + b' \pmod m$**! Az elírt alak ellenpéldája: $a = a' = 0$, $b = b' = 1$, $m = 3$ esetén $0 \equiv 0$, $1 \equiv 1$, mégis $0 + 0 = 0 \not\equiv 2 = 1 + 1 \pmod 3$.)*

A feltételek szerint $a - a' = k_1 m$ és $b - b' = k_2 m$ ($k_1, k_2 \in \mathbb{Z}$).
- **Összeg ($a + b \equiv a' + b' \pmod m$):**
  $$(a + b) - (a' + b') = (a - a') + (b - b') = k_1 m + k_2 m = (k_1 + k_2)m.$$
  Mivel $k_1 + k_2 \in \mathbb{Z}$, $m \mid (a + b) - (a' + b')$, vagyis $a + b \equiv a' + b' \pmod m$.
- **Szorzat ($ab \equiv a'b' \pmod m$):**
  Alkalmazzuk a „hozzáadunk és kivonunk egy vegyes tagot” ($a b'$) trükköt:
  $$ab - a'b' = ab - ab' + ab' - a'b' = a(b - b') + b'(a - a') = a(k_2 m) + b'(k_1 m) = (a k_2 + b' k_1)m.$$
  Mivel $a k_2 + b' k_1 \in \mathbb{Z}$, $m \mid ab - a'b'$, tehát **$ab \equiv a'b' \pmod m$**.

**(4) Lineáris kombináció kongruenciával:**
Számítsuk ki $(xa + yb) - (xa' + yb')$ különbségét, és csoportosítsuk $x$ és $y$ szerint:
$$(xa + yb) - (xa' + yb') = x(a - a') + y(b - b') = x(k_1 m) + y(k_2 m) = (x k_1 + y k_2)m.$$
Mivel $x, y, k_1, k_2 \in \mathbb{Z}$, ezért $x k_1 + y k_2 \in \mathbb{Z}$, tehát $m \mid (xa + yb) - (xa' + yb')$, azaz **$xa + yb \equiv xa' + yb' \pmod m$**. $\blacksquare$

::: elmelet
**Elméleti háttér — a maradékosztályok $\mathbb{Z}_m$ gyűrűjének jóldefiniáltsága.**

1. Mivel a modulo $m$ kongruencia reflexív ($a \equiv a$), szimmetrikus (1) és tranzitív (2), ez egy **ekvivalenciareláció** $\mathbb{Z}$-n, amely az egész számokat $m$ darab páronként diszjunkt **maradékosztályra** ($\overline{0}, \overline{1}, \dots, \overline{m-1}$) bontja.
2. A (3) tulajdonság pontosan azt bizonyítja, hogy az osztályokon értelmezett $\overline{a} + \overline{b} := \overline{a + b}$ összeadás és $\overline{a} \cdot \overline{b} := \overline{ab}$ szorzás **jóldefiniált** (nem függ attól, hogy melyik $a, b$ reprezentánst választjuk a maradékosztályból!). Így születik meg a $\mathbb{Z}_m$ maradékosztály-gyűrű.
:::

---

## 2. feladat

Adjunk meg egy-egy teljes maradékrendszert mod 7, amely (1) csupa páratlan számból, (2) csupa negatív számból áll, illetve (3) csupa prímszámból áll.

**Megoldás.**

Egy $7$ elemű $\{r_0, r_1, \dots, r_6\}$ számhalmaz pontosan akkor **teljes maradékrendszer modulo $7$**, ha elemei $7$-tel osztva a $0, 1, 2, 3, 4, 5, 6$ maradékok mindegyikét pontosan egyszer veszik fel (azaz páronként inkongruensek mod $7$). Mivel minden osztályból szabadon választhatunk bármilyen $r + 7k$ alakú reprezentánst, könnyen teljesíthetjük a kikötéseket:

1. **Csupa páratlan számokból álló teljes maradékrendszer mod $7$:**
   Vegyük az első $7$ pozitív páratlan számot:
   $$\{1,\; 3,\; 5,\; 7,\; 9,\; 11,\; 13\}.$$
   *Ellenőrzés (maradékok mod $7$):*
   $1 \equiv 1$, $\;3 \equiv 3$, $\;5 \equiv 5$, $\;7 \equiv 0$, $\;9 \equiv 2$, $\;11 \equiv 4$, $\;13 \equiv 6 \pmod 7$.
   Mind a hét maradék ($0, 1, 2, 3, 4, 5, 6$) pontosan egyszer fordul elő, és minden elem páratlan! ✓

2. **Csupa negatív számokból álló teljes maradékrendszer mod $7$:**
   Vegyük az első $7$ negatív egész számot:
   $$\{-1,\; -2,\; -3,\; -4,\; -5,\; -6,\; -7\}.$$
   *Ellenőrzés (maradékok mod $7$):*
   $-1 \equiv 6$, $\;-2 \equiv 5$, $\;-3 \equiv 4$, $\;-4 \equiv 3$, $\;-5 \equiv 2$, $\;-6 \equiv 1$, $\;-7 \equiv 0 \pmod 7$.
   Mind a hét maradék egyszer szerepel, és mind negatív! ✓

3. **Csupa prímszámból álló teljes maradékrendszer mod $7$:**
   Keressünk minden $r \in \{0, 1, 2, 3, 4, 5, 6\}$ maradékosztályba egy-egy prímszámot ($7k + r$ alakban):
   - $r = 0$: **$7$** (az egyetlen $7$-tel osztható prím!)
   - $r = 1$: $7 + 1 = 8$ nem, $14 + 1 = 15$ nem, $21 + 1 = 22$ nem, $28 + 1 =$ **$29$** (prím!)
   - $r = 2$: **$2$** (prím!)
   - $r = 3$: **$3$** (prím!)
   - $r = 4$: $4$ nem, $7 + 4 =$ **$11$** (prím!)
   - $r = 5$: **$5$** (prím!)
   - $r = 6$: $6$ nem, $7 + 6 =$ **$13$** (prím!)
   Tehát egy megfelelő halmaz:
   $$\{7,\; 29,\; 2,\; 3,\; 11,\; 5,\; 13\}.$$
   Mind a hét szám prímszám, maradékaik mod $7$ rendre $0, 1, 2, 3, 4, 5, 6$. ✓

::: elmelet
**Elméleti háttér — mikor létezik adott tulajdonságú teljes maradékrendszer?**

1. **Számtani sorozatok mint teljes maradékrendszerek:** Ha $a, a + d, a + 2d, \dots, a + (m-1)d$ egy $m$ tagú számtani sorozat, az pontosan akkor alkot teljes maradékrendszert modulo $m$, ha **$\operatorname{lnko}(d, m) = 1$**! Ezért adott az (1) feladatban a $d = 2$ különbségű $1, 3, \dots, 13$ sorozat automatikusan teljes maradékrendszert mod $7$ (hiszen $(2, 7) = 1$)! (Páros $m$-re viszont nem létezhet csupa páratlan teljes maradékrendszer, mert akkor egyik elem sem osztható $2$-vel, így $0 \pmod m$ hiányozna!)
2. **Prímszámok (Dirichlet tétele):** Mivel a $\equiv 0 \pmod m$ osztályba csak akkor eshet prím, ha maga $m$ prím (egyébként $mk$ nem prím $k \ge 1$-re), csupa pozitív prímszámból álló teljes maradékrendszer modulo $m$ **pontosan akkor létezik, ha $m$ prímszám** (Dirichlet tétele pedig garantálja, hogy az összes többi osztályban végtelen sok prím található).
:::

---

## 3. feladat

Redukált maradékrendszert alkot-e a $\{7, 19, 31, 43, 55, 67, 79, 91\}$ halmaz mod 30?

**Megoldás.**

**Nem alkot redukált maradékrendszert modulo $30$.**

*Indoklás (a redukált maradékrendszer mindkét feltétele megvizsgálva):*
Egy $H$ halmaz pontosan akkor alkot redukált maradékrendszert modulo $m = 30$, ha:
1. elemszáma pontosan $\varphi(30) = \varphi(2 \cdot 3 \cdot 5) = 1 \cdot 2 \cdot 4 = 8$ (ez teljesül, $|H| = 8$);
2. **minden eleme relatív prím $30$-hoz**;
3. **elemei páronként inkongruensek modulo $30$**.

A megadott halmaz a 2. és a 3. feltételt is megsérti (már egyetlen hiba is elég a cáfolathoz!):
- **A relatív prímség sérül ($55$):**
  $55 = 5 \cdot 11$, és $30 = 2 \cdot 3 \cdot 5$, így $\operatorname{lnko}(55, 30) = 5 \neq 1$! (Tehát $55$ nem eleme a redukált maradékosztályoknak.)
- **Az inkongruencia is sérül (a maradékok ismétlődnek mod $30$):**
  Számítsuk ki a halmaz elemeinek maradékát modulo $30$:
  $$7 \equiv 7, \quad 19 \equiv 19, \quad 31 \equiv 1, \quad 43 \equiv 13, \quad 55 \equiv 25, \quad 67 \equiv \mathbf{7}, \quad 79 \equiv \mathbf{19}, \quad 91 \equiv \mathbf{1} \pmod{30}.$$
  Látható, hogy $7 \equiv 67 \pmod{30}$, $19 \equiv 79 \pmod{30}$ és $31 \equiv 91 \pmod{30}$, tehát $8$ különböző maradék helyett csak $5$ különböző maradék jelenik meg!
  *(Ennek oka, hogy a halmaz egy $d = 12$ különbségű számtani sorozat, és $\operatorname{lnko}(12, 30) = 6$, így a maradékok $\frac{30}{6} = 5$-ös periódussal ismétlődnek!)*

::: elmelet
**Elméleti háttér — az Euler-féle $\varphi$-függvény és a redukált maradékrendszer próbája.**

Ha egy $m = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ modulusra redukált maradékrendszert vizsgálunk:
- Elemeinek száma $\varphi(m) = m \prod_{i=1}^k \left(1 - \frac{1}{p_i}\right)$ (itt $\varphi(30) = 30 \cdot \frac{1}{2} \cdot \frac{2}{3} \cdot \frac{4}{5} = 8$).
- Egy elem pontosan akkor relatív prím $m$-hez, ha egyik $p_i$ prímosztóval sem osztható ($30$-nál $2$-vel, $3$-mal és $5$-tel).
- Észrevehetjük, hogy $91 = 7 \cdot 13$ relatív prím $30$-hoz, de mivel $91 = 3 \cdot 30 + 1 \equiv 31 \pmod{30}$, már $31$-gyel azonos maradékosztályban van!
:::

---

## 4. feladat

Határozzuk meg a $7^{2026}$ szám utolsó két számjegyét.

**Megoldás.**

Egy szám tízes számrendszerbeli **utolsó két számjegyét** a **$100$-zal való osztási maradéka** adja meg! Számoljunk tehát modulo $100$.

1. **A $7$ kis hatványai modulo $100$:**
   $$7^1 = 7, \qquad 7^2 = 49, \qquad 7^3 = 343 \equiv 43 \pmod{100}, \qquad 7^4 = 49^2 = (50 - 1)^2 = 2500 - 100 + 1 = 2401 \equiv \mathbf{1} \pmod{100}.$$
   Mivel $7^4 \equiv 1 \pmod{100}$, a $7$ modulo $100$ vett rendje $o_{100}(7) = 4$, tehát a hatványok utolsó két jegye $4$-es periódussal ismétlődik ($07, 49, 43, 01, 07, \dots$).

2. **A $2026$ kitevő redukálása modulo $4$:**
   Osszuk el $2026$-ot $4$-gyel maradékosan:
   $$2026 = 4 \cdot 506 + 2.$$
   Helyettesítsük be:
   $$7^{2026} = 7^{4 \cdot 506 + 2} = \left(7^4\right)^{506} \cdot 7^2 \equiv 1^{506} \cdot 49 = 49 \pmod{100}.$$

**A $7^{2026}$ szám utolsó két számjegye: $49$.**

::: elmelet
**Elméleti háttér — utolsó két jegy, Euler–Fermat és Carmichael-függvény.**

1. Ha $\operatorname{lnko}(a, 100) = 1$, akkor az Euler–Fermat-tétel garantálja, hogy $a^{\varphi(100)} = a^{40} \equiv 1 \pmod{100}$ (mivel $\varphi(100) = \varphi(4)\varphi(25) = 2 \cdot 20 = 40$).
2. Sőt, mivel $\mathbb{Z}_{100}^\times \cong \mathbb{Z}_2 \times \mathbb{Z}_{20}$, minden relatív prím $a$-ra már $a^{20} \equiv 1 \pmod{100}$ is igaz (a Carmichael-függvény $\lambda(100) = \operatorname{lkkt}(\varphi(4), \varphi(25)) = \operatorname{lkkt}(2, 20) = 20$)! A konkrét $a = 7$-nek ennél is kisebb, $4$-es a rendje, mert $7^2 = 49 \equiv -1 \pmod{25}$ és $7^2 \equiv 1 \pmod 4$, így $7^4 \equiv 1$ mind mod $4$, mind mod $25$!
:::

---

## 5. feladat (házi feladat)

Igazoljuk, hogy ha $m$ prím, akkor a kongruenciákból négyzetgyököt vonhatunk: ha $a^2 \equiv b^2 \pmod m$, akkor $a \equiv b$ vagy $a \equiv -b \pmod m$. Igaz-e ez minden összetett $m$ modulusra?

**Megoldás.**

### 1. Az állítás igazolása prímszám $m$ esetén

Legyen $m = p$ prímszám, és tegyük fel, hogy $a^2 \equiv b^2 \pmod p$.
A kongruencia definíciója szerint ez pontosan azt jelenti, hogy:
$$p \mid a^2 - b^2.$$
Bontsuk szorzattá a különbséget a $(a - b)(a + b)$ azonossággal:
$$p \mid (a - b)(a + b).$$
Mivel $p$ **prímszám**, az Euklideszi lemma szerint ha $p$ oszt egy szorzatot, akkor osztania kell legalább az egyik tényezőt:
$$p \mid a - b \qquad \text{vagy} \qquad p \mid a + b.$$
Ez kongruencia alakban pontosan azt jelenti, hogy:
$$a \equiv b \pmod p \qquad \text{vagy} \qquad a \equiv -b \pmod p. \qquad \blacksquare$$

---

### 2. Igaz-e összetett $m$ modulusra?

**Nem igaz minden összetett modulusra!**

- **Egyszerű ellenpéldák:**
  - **$m = 4$:** $0^2 = 0 \equiv 4 = 2^2 \pmod 4$, mégis $0 \not\equiv 2 \pmod 4$ és $0 \not\equiv -2 \pmod 4$!
  - **$m = 8$:** $1^2 \equiv 3^2 = 9 \pmod 8$, mégis $1 \not\equiv \pm 3 \pmod 8$.
  - **$m = 15$:** $1^2 \equiv 4^2 = 16 \pmod{15}$, mégis $1 \not\equiv \pm 4 \pmod{15}$.

- **Teljes jellemzés: mely $m > 1$ modulusokra igaz mégis a tulajdonság?**
  Érdekes módon **vannak** olyan összetett számok, amelyekre az állítás igaz — például $m = 6$ ($2 \cdot 3$)! Vizsgáljuk meg szisztematikusan az összes esetet:
  1. *Ha $m$ osztható valamely prím négyzetével ($p^2 \mid m$):*
     Legyen $a = 0$ és $b = \frac{m}{p}$. Ekkor $b^2 = \frac{m^2}{p^2} = m \cdot \frac{m}{p^2}$ osztható $m$-mel (mivel $p^2 \mid m$), tehát $a^2 \equiv b^2 \pmod m$, de $m \nmid \pm b$, mert $0 < b < m$. Tehát **nem igaz**.
  2. *Ha $m$ négyzetmentes, és legalább két különböző **páratlan** prímosztója van ($m = p \cdot q \cdot r$, ahol $p, q$ különböző páratlan prímek, $(q, m/q) = 1$):*
     A kínai maradéktétel szerint létezik olyan $b \in \mathbb{Z}$, amelyre:
     $$b \equiv 1 \pmod{\frac{m}{q}} \qquad \text{és} \qquad b \equiv -1 \pmod q.$$
     Ekkor $b^2 \equiv 1 \pmod{m/q}$ és $b^2 \equiv 1 \pmod q$ is teljesül, így $b^2 \equiv 1^2 \pmod m$. Azonban $b \not\equiv 1 \pmod m$ (mert mod $q$ $-1 \not\equiv 1$, hiszen $q > 2$), és $b \not\equiv -1 \pmod m$ (mert mod $p$ $1 \not\equiv -1$, hiszen $p > 2$)! Tehát $a = 1$ és $b$ ellenpélda: **nem igaz**.
  3. *Ha $m = 2p$, ahol $p$ páratlan prím (pl. $m = 6, 10, 14, \dots$):*
     Ha $a^2 \equiv b^2 \pmod{2p}$, akkor mod $2$ és mod $p$ is teljesül:
     - mod $p$: mivel $p$ prím, $a \equiv b \pmod p$ vagy $a \equiv -b \pmod p$;
     - mod $2$: $a^2 \equiv b^2 \pmod 2 \implies a$ és $b$ azonos paritású, tehát $a \equiv b \pmod 2$ **és egyben** $a \equiv -b \pmod 2$ is igaz (mivel mod $2$ minden szám megegyezik az ellentettjével)!
     Ezért ha $a \equiv b \pmod p$, akkor $a \equiv b \pmod{2p}$; ha pedig $a \equiv -b \pmod p$, akkor $a \equiv -b \pmod{2p}$. Tehát **$m = 2p$-re IGAZ**!

  *Összefoglalva:* A tulajdonság pontosan az $m \in \{1, 2\} \cup \{p,\; 2p \mid p \text{ prím}\}$ modulusokra teljesül (és minden más összetett $m$-re hamis).

::: elmelet
**Elméleti háttér — az $x^2 \equiv 1 \pmod m$ gyökeinek száma.**

Minden $\mathbb{Z}_p$ ($p$ prím) gyűrű **test** (nincsenek nullosztói), ezért egy másodfokú $x^2 - b^2 \equiv 0 \pmod p$ polinomnak legfeljebb $2$ gyöke lehet, ezek pontosan $\pm b \pmod p$.
Összetett $m = \prod p_i^{\alpha_i}$ esetén a kínai maradéktétel miatt a gyökök száma a prímhatványokon vett gyökszámok **szorzata**! Így például $15 = 3 \cdot 5$-re az $x^2 \equiv 1 \pmod{15}$ kongruenciának $2 \cdot 2 = 4$ gyöke van ($\{1, 4, 11, 14\}$), $105 = 3 \cdot 5 \cdot 7$-re pedig már $8$ gyöke van — ez az RSA- és a Rabin-titkosítási rendszer alapja!
:::

---

## 6. feladat

Számítsuk ki az alábbi hatványok maradékait a megadott modulusokra nézve: $12^{1003} \pmod{17}$ és $5^{123} \pmod{18}$.

**Megoldás.**

### 1. $12^{1003} \pmod{17}$ kiszámítása

1. **A kitevő redukálása a kis Fermat-tétellel:**
   Mivel $17$ prímszám és $17 \nmid 12$, a kis Fermat-tétel szerint:
   $$12^{16} \equiv 1 \pmod{17}.$$
   Osszuk el az $1003$ kitevőt $16$-tal maradékosan ($16 \cdot 60 = 960$, $1003 - 960 = 43 = 16 \cdot 2 + 11$):
   $$1003 = 16 \cdot 62 + 11.$$
   Így:
   $$12^{1003} = \left(12^{16}\right)^{62} \cdot 12^{11} \equiv 1^{62} \cdot 12^{11} = 12^{11} \pmod{17}.$$

2. **A $12^{11} \pmod{17}$ kiszámítása ismételt négyzetre emeléssel:**
   Célszerű a kisebb abszolút értékű negatív reprezentánssal számolni: $12 \equiv -5 \pmod{17}$.
   Számoljuk ki $(-5)$ kettőhatvány-kitevőit modulo $17$:
   - $(-5)^1 = -5$,
   - $(-5)^2 = 25 = 17 + 8 \equiv 8 \pmod{17}$,
   - $(-5)^4 \equiv 8^2 = 64 = 4 \cdot 17 - 4 \equiv -4 \pmod{17}$,
   - $(-5)^8 \equiv (-4)^2 = 16 \equiv -1 \pmod{17}$.
   Mivel $11 = 8 + 2 + 1$, írjuk fel $12^{11}$-t e három hatvány szorzataként:
   $$12^{11} \equiv (-5)^{11} = (-5)^8 \cdot (-5)^2 \cdot (-5)^1 \equiv (-1) \cdot 8 \cdot (-5) = 40 = 2 \cdot 17 + 6 \equiv \mathbf{6} \pmod{17}.$$

   *(Gyors ellenőrzés inverzzel: mivel $(-5)^8 \equiv -1 \pmod{17}$ és $11 = 16 - 5$, $12^{11} \equiv (-5)^{-5} = \big((-5)^5\big)^{-1} \equiv \big((-4)\cdot (-5)\big)^{-1} = 20^{-1} \equiv 3^{-1} \equiv 6 \pmod{17}$, mert $3 \cdot 6 = 18 \equiv 1$! ✓)*

**Az első maradék:** **$12^{1003} \equiv 6 \pmod{17}$**.

---

### 2. $5^{123} \pmod{18}$ kiszámítása

1. **Az Euler–Fermat-tétel alkalmazása:**
   Ellenőrizzük a feltételt: $\operatorname{lnko}(5, 18) = 1$, tehát alkalmazható az Euler–Fermat-tétel!
   Számoljuk ki $\varphi(18)$-at ($18 = 2 \cdot 3^2$):
   $$\varphi(18) = 18 \left(1 - \frac{1}{2}\right)\left(1 - \frac{1}{3}\right) = 18 \cdot \frac{1}{2} \cdot \frac{2}{3} = 6.$$
   Így $5^6 \equiv 1 \pmod{18}$.
   *(Ellenőrzés kézzel is: $5^2 = 25 \equiv 7$, $5^3 \equiv 35 \equiv -1 \pmod{18}$, tehát $5^6 = (5^3)^2 \equiv (-1)^2 = 1 \pmod{18}$!)*

2. **A $123$ kitevő redukálása modulo $6$:**
   $$123 = 6 \cdot 20 + 3.$$
   Tehát:
   $$5^{123} = (5^6)^{20} \cdot 5^3 \equiv 1^{20} \cdot 5^3 = 125 = 6 \cdot 18 + 17 \equiv \mathbf{17} \pmod{18}.$$
   *(Vagy még rövidebben: $5^3 = 125 = 7 \cdot 18 - 1 \equiv -1 \pmod{18}$, tehát $5^{123} = (5^3)^{41} \equiv (-1)^{41} = -1 \equiv 17 \pmod{18}$!)*

**A második maradék:** **$5^{123} \equiv 17 \pmod{18}$**.

::: elmelet
**Elméleti háttér — gyors hatványozás (bináris hatványozás) és kitevőredukció.**

Nagy $a^N \bmod m$ hatványok számolásának kétlépéses univerzális módszere:
1. **Kitevőredukció:** Ha $\operatorname{lnko}(a, m) = 1$, akkor $a^{\varphi(m)} \equiv 1 \pmod m$, így $N$ helyettesíthető $N \bmod \varphi(m)$-mel (azaz legfeljebb $\varphi(m) - 1$-re csökkentjük a kitevőt).
2. **Bináris hatványozás (ismételt négyzetre emelés):** A maradék kitevőt felírjuk $2$-es számrendszerben ($11 = 8 + 2 + 1$), kiszámoljuk az $a^{2^j} \bmod m$ értékeket sorozatos négyzetre emeléssel és modulo $m$ maradékképzéssel, majd összeszorozzuk a megfelelőket. Ez csak $O(\log N)$ szorzást igényel!
:::

---

## 7. feladat

Bizonyítsuk be, hogy az $n^7 - n$ kifejezés minden $n$ egész szám esetén osztható 42-vel.

**Megoldás.**

Bontsuk $42$-t páronként relatív prím prímtényezőkre:
$$42 = 2 \cdot 3 \cdot 7.$$
Mivel $2, 3, 7$ páronként relatív prímek, elég igazolnunk, hogy minden $n \in \mathbb{Z}$-re $2 \mid n^7 - n$, $3 \mid n^7 - n$ és $7 \mid n^7 - n$.

**1. bizonyítás (szorzattá bontással és a kis Fermat-tétellel):**
- **Oszthatóság $7$-tel:**
  Mivel $7$ prímszám, a **kis Fermat-tétel** ($n^p \equiv n \pmod p$ alakja) **minden** $n \in \mathbb{Z}$ egész számra teljesül (akkor is, ha $7 \mid n$, hiszen akkor $0 \equiv 0$, és akkor is, ha $7 \nmid n$, mert akkor $n^6 \equiv 1 \implies n^7 \equiv n$):
  $$n^7 \equiv n \pmod 7 \iff 7 \mid n^7 - n.$$
- **Oszthatóság $2$-vel és $3$-mal:**
  Alakítsuk szorzattá az $n^7 - n$ kifejezést:
  $$n^7 - n = n(n^6 - 1) = n(n^3 - 1)(n^3 + 1) = n(n - 1)(n^2 + n + 1)(n + 1)(n^2 - n + 1).$$
  Rendezzük át az első tényezőket:
  $$n^7 - n = (n - 1)n(n + 1)(n^2 + n + 1)(n^2 - n + 1).$$
  Itt szerepel a három egymást követő egész szám, $(n - 1)n(n + 1)$ szorzata!
  - Két szomszédos egész közül az egyik páros, így $2 \mid (n - 1)n(n + 1) \mid n^7 - n$.
  - Három szomszédos egész közül az egyik osztható $3$-mal, így $3 \mid (n - 1)n(n + 1) \mid n^7 - n$.

Mivel $2, 3, 7$ mind osztják $n^7 - n$-t és páronként relatív prímek, szorzatuk is osztja: **$42 \mid n^7 - n$**. $\blacksquare$

**2. bizonyítás (kizárólag a kis Fermat-tétellel mindhárom prímre!):**
Ha $p \in \{2, 3, 7\}$, akkor vizsgáljuk $n^7 - n = n(n^6 - 1)$-et:
- Ha $p \mid n$, akkor $p \mid n(n^6 - 1)$ azonnal igaz.
- Ha $p \nmid n$, akkor a kis Fermat-tétel szerint $n^{p-1} \equiv 1 \pmod p$:
  - $p = 2$: $p - 1 = 1 \mid 6 \implies n^6 = (n^1)^6 \equiv 1 \pmod 2$.
  - $p = 3$: $p - 1 = 2 \mid 6 \implies n^6 = (n^2)^3 \equiv 1 \pmod 3$.
  - $p = 7$: $p - 1 = 6 \mid 6 \implies n^6 \equiv 1 \pmod 7$.
Mindhárom prímre $p \mid n^7 - n$, tehát $42 \mid n^7 - n$. $\blacksquare$

::: elmelet
**Elméleti háttér — az $n^k - n$ kifejezés állandó osztói.**

Mely $p$ prímszámok osztják az $n^k - n$ kifejezést *minden* $n \in \mathbb{Z}$-re (rögzített $k \ge 2$ mellett)?
- Ha $k = 7$ (mint itt), a $k - 1 = 6$ számnak a pozitív osztói: $1, 2, 3, 6$.
- A hozzájuk tartozó $d + 1$ számok: $1 + 1 = 2$ (prím), $2 + 1 = 3$ (prím), $3 + 1 = 4$ (nem prím!), $6 + 1 = 7$ (prím).
- Így **pontosan** a $2, 3$ és $7$ prímekre teljesül $(p - 1) \mid 6$, ezért a legnagyobb olyan szám, amely minden $n$-re osztja $n^7 - n$-et, pontosan $2 \cdot 3 \cdot 7 = 42$! (Hasonlóan: $n^5 - n$-nél $k - 1 = 4$ osztói $1, 2, 4 \implies p \in \{2, 3, 5\}$, szorzatuk $30$ — lásd a 2. feladatsor 16. feladatát! $n^{13} - n$-nél $k - 1 = 12$ osztói $1, 2, 3, 4, 6, 12 \implies p \in \{2, 3, 5, 7, 13\}$, szorzatuk $2730$!)
:::

---

## 8. feladat

Legyen $m$ páros, és $a_1, a_2, \dots, a_m$ illetve $b_1, b_2, \dots, b_m$ egy-egy teljes maradékrendszer mod $m$. Igazoljuk, hogy $a_1 + b_1, a_2 + b_2, \dots, a_m + b_m$ nem teljes maradékrendszer mod $m$.

**Megoldás.**

Használjunk **indirekt bizonyítást** és egy klasszikus **invariánst**: a teljes maradékrendszer elemeinek összegét modulo $m$!

1. **Számítsuk ki egy tetszőleges teljes maradékrendszer elemeinek összegét modulo $m$:**
   Mivel $a_1, a_2, \dots, a_m$ teljes maradékrendszer modulo $m$, a $\{a_1, \dots, a_m\}$ elemek modulo $m$ valamilyen sorrendben pontosan a $\{0, 1, 2, \dots, m - 1\}$ maradékokkal kongruensek. Ugyanez igaz a $b_1, \dots, b_m$ rendszerre is.
   Ezért a kongruenciák összeadhatósága miatt:
   $$\sum_{i=1}^m a_i \equiv 0 + 1 + 2 + \dots + (m - 1) = \frac{m(m - 1)}{2} \pmod m,$$
   és ugyanúgy:
   $$\sum_{i=1}^m b_i \equiv \frac{m(m - 1)}{2} \pmod m.$$

2. **Mennyi ez az összeg páros $m$ esetén?**
   Mivel $m$ **páros**, írjuk $m = 2k$ alakban ($k = \frac{m}{2} \in \mathbb{Z}^+$). Ekkor:
   $$\frac{m(m - 1)}{2} = k(2k - 1) = 2k^2 - k = k \cdot (2k) - k = k m - \frac{m}{2} \equiv -\frac{m}{2} \equiv \frac{m}{2} \pmod m.$$
   *(Például $m = 4$-re $0 + 1 + 2 + 3 = 6 \equiv 2 = \frac{4}{2} \pmod 4$; $m = 6$-ra $0 + 1 + 2 + 3 + 4 + 5 = 15 \equiv 3 = \frac{6}{2} \pmod 6$.)*
   Fontos: mivel $0 < \frac{m}{2} < m$, azért **$\frac{m}{2} \not\equiv 0 \pmod m$**!

3. **Ellentmondás felállítása:**
   Tegyük fel indirekt módon, hogy az $s_i = a_i + b_i$ ($i = 1, \dots, m$) összegek teljes maradékrendszert alkotnak modulo $m$.
   Ekkor az ő összegüknek is kongruensnek kell lennie $\frac{m}{2}$-vel modulo $m$:
   $$\sum_{i=1}^m (a_i + b_i) \equiv \frac{m}{2} \pmod m.$$
   Másrészt viszont az összeg szétbontható:
   $$\sum_{i=1}^m (a_i + b_i) = \sum_{i=1}^m a_i + \sum_{i=1}^m b_i \equiv \frac{m}{2} + \frac{m}{2} = m \equiv 0 \pmod m.$$
   A két eredményből az következne, hogy $\frac{m}{2} \equiv 0 \pmod m$, azaz $m \mid \frac{m}{2}$, ami lehetetlen!

Ez az ellentmondás igazolja, hogy $a_1 + b_1, \dots, a_m + b_m$ **nem** lehet teljes maradékrendszer modulo $m$. $\blacksquare$

::: elmelet
**Elméleti háttér — miért kellett, hogy $m$ PÁROS legyen? (És mi történik páratlan $m$-re?)**

1. **Páratlan $m = 2k + 1$ esetén az állítás HAMIS!**
   Páratlan $m$-re $\frac{m - 1}{2} = k$ egész szám, ezért a maradékok összege $\frac{m(m - 1)}{2} = k \cdot m \equiv \mathbf{0} \pmod m$! Így az összeg $0 + 0 \equiv 0 \pmod m$ már nem ad ellentmondást!
   És valóban: ha páratlan $m$-re vesszük a $(0, 1, \dots, m - 1)$ és $(0, 1, \dots, m - 1)$ rendszereket, összegük $(0, 2, 4, \dots, 2m - 2)$, amely modulo $m$ **teljes maradékrendszer** (mivel $\operatorname{lnko}(2, m) = 1$)!
2. **Páros $m$-re egy mélyebb általánosítás (Hall házassági tétele / párosítási probléma):** Bármely két páros rendű teljes maradékrendszer páronkénti összegében legalább két elem azonos maradékot ad — sőt, ezt felhasználták bizonyos latin négyzetek (ortogonális latin négyzetek, pl. Euler $6 \times 6$-os tisztjei!) létezésének vizsgálatánál is!
:::

---

## 9. feladat

Legyen $p$ egy $4k + 3$ alakú prímszám. Igazoljuk, hogy az $x^2 \equiv -1 \pmod p$ kongruenciának nincs megoldása az egész számok körében. (*Segítség.* Kis Fermat-tétel)

**Megoldás.**

Tegyük fel indirekt módon, hogy létezik olyan $x \in \mathbb{Z}$ egész szám, amely megoldása a kongruenciának:
$$x^2 \equiv -1 \pmod p.$$

1. **Ellenőrizzük, hogy $p \nmid x$:**
   Ha $p \mid x$ volna, akkor $x \equiv 0 \pmod p \implies x^2 \equiv 0 \pmod p$, amiből $0 \equiv -1 \pmod p$, vagyis $p \mid 1$ következne, ami lehetetlen ($p \ge 3$).
   Tehát **$p \nmid x$**.

2. **Alkalmazzuk a kis Fermat-tételt:**
   Mivel $p$ prím és $p \nmid x$, a kis Fermat-tétel szerint:
   $$x^{p - 1} \equiv 1 \pmod p.$$

3. **Használjuk fel a $p = 4k + 3$ alakot:**
   Ekkor $p - 1 = (4k + 3) - 1 = 4k + 2 = 2(2k + 1)$. Írjuk fel $x^{p - 1}$-et $(x^2)$-en keresztül:
   $$x^{p - 1} = x^{2(2k + 1)} = \left(x^2\right)^{2k + 1}.$$
   Helyettesítsük be az $x^2 \equiv -1 \pmod p$ feltételt! Mivel a $2k + 1$ kitevő **páratlan**, $(-1)^{2k + 1} = -1$:
   $$x^{p - 1} \equiv (-1)^{2k + 1} = -1 \pmod p.$$

4. **Ellentmondás:**
   A 2. és 3. lépésből együtt az adódik, hogy:
   $$1 \equiv -1 \pmod p \iff p \mid 1 - (-1) = 2.$$
   Mivel $p = 4k + 3 \ge 3$ (hiszen a legkisebb ilyen prím $k = 0$-ra a $3$), a $p \mid 2$ állítás lehetetlen!

Ez az ellentmondás bizonyítja, hogy $p = 4k + 3$ alakú prímszámra az $x^2 \equiv -1 \pmod p$ kongruenciának **nincs megoldása**. $\blacksquare$

::: elmelet
**Elméleti háttér — az első kiegészítő tétel: mikor kvadratikus maradék a $-1$?**

1. **Teljes jellemzés ($p$ páratlan prím esetén):**
   $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}} = \begin{cases} +1 & (\text{van megoldása } x^2 \equiv -1 \pmod p\text{-nek}), \text{ ha } p \equiv 1 \pmod 4, \\ -1 & (\text{nincs megoldása}), \text{ ha } p \equiv 3 \pmod 4. \end{cases}$$
   *Miért van mindig megoldás $p = 4k + 1$-re?* A Wilson-tétel szerint $(p - 1)! \equiv -1 \pmod p$. Párosítva a tényezőket $j$ és $p - j \equiv -j \pmod p$ ($j = 1, \dots, 2k$):
   $$-1 \equiv (p - 1)! = \prod_{j=1}^{2k} j(p - j) \equiv \prod_{j=1}^{2k} (-j^2) = (-1)^{2k} \big((2k)!\big)^2 = \big((2k)!\big)^2 \pmod p,$$
   tehát $x = (2k)!$ konkrét megoldás!
2. **Alkalmazás (Fermat kétnégyzet-tétele és a $4k + 1$ prímek végtelensége):**
   - Ebből következik, hogy egy $4k + 3$ típusú prím **soha nem oszthat** $x^2 + y^2$ alakú összeget anélkül, hogy külön-külön $p \mid x$-et és $p \mid y$-t is osztaná! (Így $p = 4k+3$ nem írható fel $x^2+y^2$-ként.)
   - Továbbá az $N = (2 p_1 \cdots p_r)^2 + 1$ szám minden prímosztója $4k + 1$ alakú, amivel igazolható, hogy végtelen sok $4k + 1$ prím létezik!
:::

---

## 10. feladat

Oldjuk meg az alábbi kongruenciákat: $5x \equiv 8 \pmod{23}$, $17^{41}x \equiv 3 \pmod{100}$, $15x \equiv 7 \pmod{55}$.

**Megoldás.**

Az $ax \equiv b \pmod m$ lineáris kongruencia pontosan akkor oldható meg, ha $d = \operatorname{lnko}(a, m) \mid b$. Ha $d = 1$, akkor $a$-nak létezik multiplikatív inverze modulo $m$, és a megoldás $x \equiv a^{-1}b \pmod m$ egyetlen maradékosztály modulo $m$.

### 1. $5x \equiv 8 \pmod{23}$

- *Megoldhatóság:* $\operatorname{lnko}(5, 23) = 1 \mid 8$, így pontosan egy maradékosztály a megoldás mod $23$.
- *Megoldás $23$ többszöröseinek hozzáadásával (gyors út):*
  Keressünk olyan $8 + 23k$ számot, amely osztható $5$-tel ($8 \equiv 3 \pmod 5$, $23 \equiv 3 \pmod 5 \implies 3 + 3k \equiv 0 \pmod 5 \implies k = 4$):
  $$5x \equiv 8 + 4 \cdot 23 = 8 + 92 = 100 \pmod{23}.$$
  Mivel $\operatorname{lnko}(5, 23) = 1$, egyszerűsíthetünk $5$-tel:
  $$x \equiv \frac{100}{5} = \mathbf{20} \pmod{23}.$$
- *(Ugyanez az $5^{-1}$ inverzzel, kibővített euklideszi algoritmussal: $23 = 4\cdot 5 + 3$, $5 = 1\cdot 3 + 2$, $3 = 1\cdot 2 + 1 \implies 1 = 2(23 - 4\cdot 5) - 5 = 2\cdot 23 - 9\cdot 5$, így $5^{-1} \equiv -9 \equiv 14 \pmod{23}$, ahonnan $x \equiv 8 \cdot 14 = 112 = 4\cdot 23 + 20 \equiv 20 \pmod{23}$.)*
- *Ellenőrzés:* $5 \cdot 20 = 100 = 4 \cdot 23 + 8 \equiv 8 \pmod{23}$. ✓

**Megoldás:** **$x \equiv 20 \pmod{23}$** (vagyis $x = 20 + 23t$, $t \in \mathbb{Z}$).

---

### 2. $17^{41}x \equiv 3 \pmod{100}$

1. **Az együttható ($17^{41}$) redukálása modulo $100$:**
   Mivel $\operatorname{lnko}(17, 100) = 1$, az Euler–Fermat-tétel szerint $17^{\varphi(100)} \equiv 1 \pmod{100}$, ahol $\varphi(100) = 40$.
   Így $17^{41} = 17^{40} \cdot 17 \equiv 1 \cdot 17 = 17 \pmod{100}$.
   A kongruencia tehát egyszerűsödik:
   $$17x \equiv 3 \pmod{100}.$$
2. **A $17$ inverzének meghatározása modulo $100$ (kibővített euklideszi algoritmussal):**
   $$\begin{aligned}
   100 &= 5 \cdot 17 + 15 \\
   17 &= 1 \cdot 15 + 2 \\
   15 &= 7 \cdot 2 + 1.
   \end{aligned}$$
   Visszafelé helyettesítve:
   $$1 = 15 - 7 \cdot 2 = 15 - 7(17 - 15) = 8 \cdot 15 - 7 \cdot 17 = 8(100 - 5\cdot 17) - 7\cdot 17 = 8\cdot 100 - 47\cdot 17.$$
   Tehát $17 \cdot (-47) \equiv 1 \pmod{100}$, vagyis $17^{-1} \equiv -47 \equiv \mathbf{53} \pmod{100}$.
3. **Szorzás az inverzzel:**
   $$x \equiv 53 \cdot 3 = 159 \equiv \mathbf{59} \pmod{100}.$$
   *(Ellenőrzés: $17 \cdot 59 = 1003 = 10 \cdot 100 + 3 \equiv 3 \pmod{100}$. ✓)*

**Megoldás:** **$x \equiv 59 \pmod{100}$** (vagyis $x = 59 + 100t$, $t \in \mathbb{Z}$).

---

### 3. $15x \equiv 7 \pmod{55}$

Számoljuk ki az együttható és a modulus legnagyobb közös osztóját:
$$\operatorname{lnko}(15, 55) = 5.$$
Ha létezne olyan $x \in \mathbb{Z}$, amelyre $15x \equiv 7 \pmod{55}$, akkor definíció szerint $55 \mid 15x - 7$, vagyis $15x - 7 = 55y \iff 15x - 55y = 7$ teljesülne valamely $y \in \mathbb{Z}$-re.
A bal oldal azonban minden egész $x, y$-ra osztható $5$-tel ($5 \mid 5(3x - 11y)$), míg a jobb oldal, a $7$ nem osztható $5$-tel ($5 \nmid 7$)!

**A kongruenciának nincs megoldása.**

::: elmelet
**Elméleti háttér — az $ax \equiv b \pmod m$ lineáris kongruencia teljes megoldási elmélete.**

**Tétel:** *Legyen $d = \operatorname{lnko}(a, m)$. Az $ax \equiv b \pmod m$ kongruenciának:*
1. *ha $d \nmid b$, akkor **$0$ megoldása** van;*
2. *ha $d \mid b$, akkor **pontosan $d$ darab inkongruens megoldása** van modulo $m$! Ha mindhárom számot elosztjuk $d$-vel, az eredeti kongruencia ekvivalens az*
   $$\frac{a}{d}x \equiv \frac{b}{d} \pmod{\frac{m}{d}}$$
   *kongruenciával, amelyben már $\operatorname{lnko}\left(\frac{a}{d}, \frac{m}{d}\right) = 1$, így annak egyetlen $x_0 \pmod{\frac{m}{d}}$ megoldásából a modulo $m$ megoldások pontosan az $x_0, x_0 + \frac{m}{d}, \dots, x_0 + (d - 1)\frac{m}{d}$ osztályok!*
:::

---

## 11. feladat

Egy egyetemi rendezvényre 300 forintos és 500 forintos szendvicseket rendeltek, összesen pontosan 7300 forint értékben. Hány darabot vehettek az egyes szendvicsekből, ha mindkét fajtából rendeltek legalább egyet?

**Megoldás.**

Jelölje $x \in \mathbb{Z}^+$ a $300$ forintos, $y \in \mathbb{Z}^+$ pedig az $500$ forintos szendvicsek darabszámát ($x \ge 1,\; y \ge 1$).
A teljes költség egyenlete:
$$300x + 500y = 7300.$$
Osszuk el mindkét oldalt $100$-zal:
$$3x + 5y = 73.$$

**1. módszer (kongruenciával):**
Tekintsük az egyenletet modulo $3$ (a kisebbik együttható szerint, vagy mod $5$-tel még kevesebb maradékot nézve — nézzük mindkettőt!):
- *Modulo $3$:* $3x \equiv 0$, $5 \equiv 2$, $73 = 24 \cdot 3 + 1 \equiv 1 \pmod 3$, tehát:
  $$2y \equiv 1 \equiv 4 \pmod 3 \implies y \equiv 2 \pmod 3.$$
- *Korlát $y$-ra ($x \ge 1$ miatt):*
  $$5y = 73 - 3x \le 73 - 3 \cdot 1 = 70 \implies y \le 14.$$
- Mivel $y \ge 1$, $y \le 14$ és $y \equiv 2 \pmod 3$, $y$ lehetséges értékei: **$2, 5, 8, 11, 14$**.
- Számítsuk ki minden ilyen $y$-hoz a $x = \frac{73 - 5y}{3}$ értékét:

| $y$ ($500$ Ft-os) | $73 - 5y$ | $x = \frac{73 - 5y}{3}$ ($300$ Ft-os) | Ellenőrzés ($300x + 500y$) |
|:---:|:---:|:---:|:---:|
| $2$ | $63$ | **$21$** | $6300 + 1000 = 7300$ ✓ |
| $5$ | $48$ | **$16$** | $4800 + 2500 = 7300$ ✓ |
| $8$ | $33$ | **$11$** | $3300 + 4000 = 7300$ ✓ |
| $11$ | $18$ | **$6$** | $1800 + 5500 = 7300$ ✓ |
| $14$ | $3$ | **$1$** | $300 + 7000 = 7300$ ✓ |

**2. módszer (általános diofantoszi megoldással):**
Egy partikuláris megoldás (pl. próbával): $x_0 = 1, y_0 = 14$ ($3 \cdot 1 + 5 \cdot 14 = 73$). Mivel $\operatorname{lnko}(3, 5) = 1$, az összes egész megoldás:
$$x = 1 + 5t, \qquad y = 14 - 3t \qquad (t \in \mathbb{Z}).$$
Az $x \ge 1$ és $y \ge 1$ feltételekből:
$$1 + 5t \ge 1 \implies t \ge 0, \qquad 14 - 3t \ge 1 \implies 3t \le 13 \implies t \le 4.$$
Tehát $t \in \{0, 1, 2, 3, 4\}$, ami pontosan az $(1, 14), (6, 11), (11, 8), (16, 5), (21, 2)$ párokat adja!

**Összesen $5$ lehetőség van:**
- $21$ db $300$ Ft-os és $2$ db $500$ Ft-os,
- $16$ db $300$ Ft-os és $5$ db $500$ Ft-os,
- $11$ db $300$ Ft-os és $8$ db $500$ Ft-os,
- $6$ db $300$ Ft-os és $11$ db $500$ Ft-os,
- $1$ db $300$ Ft-os és $14$ db $500$ Ft-os szendvics.

::: elmelet
**Elméleti háttér — az érmeprobléma (Frobenius-szám) és pozitív megoldások száma.**

Ha $a, b \in \mathbb{N}^+$ és $(a, b) = 1$, akkor az $ax + by = c$ egyenletnek nagy $c$ esetén (pontosabban minden $c > ab$-re!) biztosan van pozitív egész megoldása, és minden $ab$-vel való növelés pontosan $1$-gyel növeli a megoldások számát. A legnagyobb olyan $c$ egész, amelyre $ax + by = c$-nek **nincs nemnegatív** ($x, y \ge 0$) megoldása, az ún. **Frobenius-szám**: $g(a, b) = ab - a - b$ (Sylvester tétele)! Itt $a = 3, b = 5$-re $3 \cdot 5 - 3 - 5 = 7$ (tehát $700$ Ft felett *minden* százas összeg kifizethető nemnegatív számú $300$-as és $500$-as szendviccsel!).
:::

---

## 12. feladat

Oldjuk meg az egész számok halmazán a következő lineáris diofantoszi egyenleteket:

(1) $14x + 35y = 91$

(2) $15x + 21y = 38$.

**Megoldás.**

Egy $ax + by = c$ lineáris diofantoszi egyenlet pontosan akkor oldható meg az egész számok körében, ha $d = \operatorname{lnko}(a, b) \mid c$.

### (1) $14x + 35y = 91$

1. **Megoldhatóság ellenőrzése és egyszerűsítés:**
   Számoljuk ki az együtthatók legnagyobb közös osztóját: $\operatorname{lnko}(14, 35) = 7$.
   Mivel $91 = 7 \cdot 13$, azért $7 \mid 91$, tehát **van egész megoldás**!
   Osszuk el az egyenlet mindkét oldalát $7$-tel, így relatív prím együtthatókhoz jutunk:
   $$2x + 5y = 13.$$
2. **Partikuláris megoldás keresése:**
   Bézout szerint $2 \cdot (-2) + 5 \cdot 1 = 1$, szorozva $13$-mal: $(-26, 13)$, vagy egyszerű próbálgatással $y = 1$-re $2x = 13 - 5 = 8 \implies x_0 = 4, y_0 = 1$.
3. **Az összes egész megoldás felírása:**
   Tegyük fel, hogy $(x, y) \in \mathbb{Z}^2$ tetszőleges megoldása a $2x + 5y = 13$ egyenletnek. Vonjuk ki belőle a $2x_0 + 5y_0 = 13$ ($x_0 = 4, y_0 = 1$) egyenletet:
   $$2(x - 4) + 5(y - 1) = 0 \iff 2(x - 4) = 5(1 - y).$$
   Mivel $\operatorname{lnko}(2, 5) = 1$, az Euklideszi lemma szerint $5 \mid (x - 4)$, vagyis létezik $t \in \mathbb{Z}$ úgy, hogy $x - 4 = 5t \implies x = 4 + 5t$.
   Visszahelyettesítve: $2(5t) = 5(1 - y) \implies 1 - y = 2t \implies y = 1 - 2t$.
   *Ellenőrzés:* $14(4 + 5t) + 35(1 - 2t) = 56 + 70t + 35 - 70t = 91$ minden $t \in \mathbb{Z}$-re! ✓

**A megoldáshalmaz:**
$$x = 4 + 5t, \qquad y = 1 - 2t \qquad (t \in \mathbb{Z}).$$

---

### (2) $15x + 21y = 38$

Számoljuk ki az együtthatók legnagyobb közös osztóját:
$$\operatorname{lnko}(15, 21) = 3.$$
Bármely $x, y \in \mathbb{Z}$ egész számokra a bal oldal osztható $3$-mal: $15x + 21y = 3(5x + 7y)$.
A jobb oldal, a $38 = 3 \cdot 12 + 2$ viszont **nem osztható $3$-mal** ($3 \nmid 38$).

**Az egyenletnek nincs egész megoldása** (megoldáshalmaz: $\emptyset$).

::: elmelet
**Elméleti háttér és bizonyítás — a lineáris diofantoszi egyenlet szerkezete.**

**Tétel:** *Ha $d = (a, b) \mid c$ és $(x_0, y_0)$ az $ax + by = c$ egyenlet egy rögzített egész megoldása, akkor az egyenlet összes egész megoldása:*
$$x = x_0 + \frac{b}{d} t, \qquad y = y_0 - \frac{a}{d} t \qquad (t \in \mathbb{Z}).$$
**Miért a lineáris algebra analógja ez?** Pontosan ugyanaz az elv, mint az 1. feladatsorban az $A\mathbf{x} = \mathbf{b}$ rendszernél: az általános megoldás egy **partikuláris megoldás** $(x_0, y_0)$ plusz a **homogén egyenlet** ($a'u + b'v = 0$, $(a', b') = 1$) összes egész megoldása, $\left(b't, -a't\right)$!
:::

---

## 13. feladat

Igazoljuk, hogy ha $N$ nem $m$-edik hatvány, akkor $\sqrt[m]{N}$ irracionális.

**Megoldás.**

Legyen $N$ természetes (vagy egész) szám, $m \ge 2$ egész, és tegyük fel, hogy $N$ nem $m$-edik hatványa egyetlen egész számnak sem (tehát $\sqrt[m]{N} \notin \mathbb{Z}$; ha $N = 0$, akkor $0 = 0^m$ $m$-edik hatvány; páros $m$-re nyilván $N > 0$, páratlan $m$-re negatív $N$ esetén $\sqrt[m]{-|N|} = -\sqrt[m]{|N|}$, így feltehető, hogy $N > 0$).

Tegyük fel indirekt módon, hogy $\sqrt[m]{N}$ **racionális** szám!

**1. bizonyítás (az Euklideszi lemmával):**
Ha $\sqrt[m]{N} \in \mathbb{Q}$, akkor felírható egyszerűsített tört alakban:
$$\sqrt[m]{N} = \frac{p}{q}, \qquad \text{ahol } p, q \in \mathbb{Z}^+ \text{ és } \operatorname{lnko}(p, q) = 1.$$
Emeljük az egyenlet mindkét oldalát az $m$-edik hatványra, majd szorozzunk át $q^m$-nel:
$$N = \frac{p^m}{q^m} \implies N \cdot q^m = p^m.$$
Vizsgáljuk meg $q$ értékét!
- Ha $q > 1$ volna, akkor $q$-nak lenne legalább egy $r$ prímtényezője ($r \mid q$).
- Ekkor $r \mid q^m \implies r \mid N q^m = p^m$.
- Mivel $r$ prím és $r \mid p^m$, az Euklideszi lemma miatt **$r \mid p$** is teljesül!
- Így $r$ közös prímosztója lenne $p$-nek és $q$-nak, ami **ellentmond** az $\operatorname{lnko}(p, q) = 1$ feltevésnek!
Következésképpen $q$ nem lehet $1$-nél nagyobb, vagyis **$q = 1$**!
Ekkor viszont $N = \frac{p^m}{1^m} = p^m$, vagyis $N$ az egész $p$ szám $m$-edik hatványa — ami **ellentmond** a feladat feltevésének! $\blacksquare$

*(Megjegyzés: ugyanez egy mondattal a 3. feladatsor 20. feladatából, a racionális gyöktesztből is következik! Hiszen $\sqrt[m]{N}$ gyöke az $x^m - N = 0$ normált egész együtthatós polinomnak ($a_m = 1$), ezért minden racionális gyöke csak egész szám lehet!)*

**2. bizonyítás (a számelmélet alaptételével):**
Az $N q^m = p^m$ egyenlőségben nézzük meg bármely $r$ prímszám kitevőjét ($v_r$):
$$v_r(N) + m \cdot v_r(q) = m \cdot v_r(p) \implies v_r(N) = m \big(v_r(p) - v_r(q)\big).$$
Tehát az $N$ kanonikus prímfelbontásában **minden egyes prím kitevője osztható $m$-mel** ($v_r(N) = m \cdot \gamma_r$), amiből $N = \left(\prod r^{\gamma_r}\right)^m$ — vagyis $N$ teljes $m$-edik hatvány, ellentmondás! $\blacksquare$

::: elmelet
**Elméleti háttér — az „egész lezártság” (normált polinomok racionális gyökei).**

A fenti két bizonyítás ugyanazt a mély algebrai tulajdonságot mutatja: az egész számok $\mathbb{Z}$ gyűrűje **egészre zárt** a $\mathbb{Q}$ hányadostestében — vagyis ha egy racionális szám gyöke egy *normált* (főegyüttható $= 1$) egész együtthatós polinomnak (mint $x^m - N$), akkor az a szám **szükségszerűen egész szám**!
Ezért egy gyök ($N^{1/m}$) vagy egész szám, vagy rögtön irracionális — soha nem lehet nem-egész racionális tört!
:::

---

## 14. feladat

Határozzuk meg az összes olyan primitív pitagoraszi számhármast, amelyben az egyik szám 15.

**Megoldás.**

Egy $(a, b, c) \in (\mathbb{Z}^+)^3$ számhármas **primitív pitagoraszi számhármas**, ha $a^2 + b^2 = c^2$ és $\operatorname{lnko}(a, b, c) = 1$. A pitagoraszi számhármasok alaptétele szerint (a $b$ páros befogó választásával) minden ilyen hármas egyértelműen felírható:
$$a = u^2 - v^2, \qquad b = 2uv, \qquad c = u^2 + v^2,$$
ahol $u > v > 0$ egész számok, **$\operatorname{lnko}(u, v) = 1$**, és **$u$ és $v$ ellentétes paritásúak** (az egyik páros, a másik páratlan).

Vizsgáljuk meg, melyik pozícióban ($a, b$ vagy $c$) állhat a $15$:

1. **Lehet-e $b = 15$ (a páros befogó)?**
   **Nem**, mert $b = 2uv$ mindig páros, a $15$ viszont páratlan!

2. **Lehet-e $c = 15$ (az átfogó)?**
   Vizsgáljuk az $u^2 + v^2 = 15$ egyenletet!
   - *Modulo $4$ indoklás:* $15 \equiv 3 \pmod 4$. Mivel egy négyzetszám $4$-gyel osztva csak $0$-t vagy $1$-et adhat maradékul, két négyzet összege mod $4$ csak $0, 1$ vagy $2$ lehet — **$3$ soha**!
   - *(Vagy próbával: $u > v \ge 1$ és $u^2 < 15 \implies u \in \{2, 3\}$, és $15 - 4 = 11$, $15 - 9 = 6$, egyik sem négyzetszám.)*
   Tehát **$c = 15$ lehetetlen**.

3. **Lehet-e $a = 15$ (a páratlan befogó)?**
   Oldjuk meg az $u^2 - v^2 = 15$ egyenletet szorzattá bontással:
   $$(u - v)(u + v) = 15.$$
   Mivel $u > v > 0$, mindkét tényező pozitív egész, és $0 < u - v < u + v$. A $15$ két ilyen pozitív szorzatfelbontása van:
   - **1. eset:** $u - v = 1$ és $u + v = 15$.
     Összeadva: $2u = 16 \implies u = 8$, innen $v = 7$.
     *Feltételek ellenőrzése:* $(8, 7) = 1$ ✓, és $8$ páros, $7$ páratlan (ellentétes paritás) ✓.
     A kapott számhármas:
     $$a = 8^2 - 7^2 = 15, \qquad b = 2 \cdot 8 \cdot 7 = 112, \qquad c = 8^2 + 7^2 = 113.$$
     *Ellenőrzés:* $15^2 + 112^2 = 225 + 12544 = 12769 = 113^2$, és $(15, 112, 113) = 1$. ✓

   - **2. eset:** $u - v = 3$ és $u + v = 5$.
     Összeadva: $2u = 8 \implies u = 4$, innen $v = 1$.
     *Feltételek ellenőrzése:* $(4, 1) = 1$ ✓, és $4$ páros, $1$ páratlan ✓.
     A kapott számhármas:
     $$a = 4^2 - 1^2 = 15, \qquad b = 2 \cdot 4 \cdot 1 = 8, \qquad c = 4^2 + 1^2 = 17.$$
     *Ellenőrzés:* $15^2 + 8^2 = 225 + 64 = 289 = 17^2$, és $(8, 15, 17) = 1$. ✓

**A keresett primitív pitagoraszi számhármasok:** **$(8, 15, 17)$** és **$(15, 112, 113)$**.
*(Megjegyzés: a $(9, 12, 15)$, $(15, 20, 25)$ és $(15, 36, 39)$ hármasokban is szerepel a $15$, de ezek nem primitívek, mert közös osztójuk van: $3$, $5$, illetve $3$.)*

::: elmelet
**Elméleti háttér — miért $u^2 - v^2,\; 2uv,\; u^2 + v^2$ a primitív pitagoraszi számhármasok paraméterezése?**

1. Egy primitív hármasban $a$ és $b$ nem lehet egyszerre páros (különben $2 \mid c$ is), és nem lehet egyszerre páratlan sem (különben $c^2 = a^2 + b^2 \equiv 1 + 1 = 2 \pmod 4$, ami lehetetlen!). Így az egyik páratlan ($a$), a másik páros ($b$).
2. Az $b^2 = c^2 - a^2 = (c - a)(c + a)$ egyenletet $4$-gyel osztva: $\left(\frac{b}{2}\right)^2 = \frac{c - a}{2} \cdot \frac{c + a}{2}$. Mivel $(a, c) = 1$ és mindkettő páratlan, a jobb oldal két tényezője **relatív prím**! Ha két relatív prím szám szorzata négyzetszám, akkor mindkettő önmagában is négyzetszám: $\frac{c + a}{2} = u^2$ és $\frac{c - a}{2} = v^2$, ahonnan pontosan $c = u^2 + v^2$, $a = u^2 - v^2$, $b = 2uv$ adódik!
3. Érdekesség a 2. esetből: ha $n \ge 3$ páratlan, az $u - v = 1$, $u + v = n$ választás mindig megadja az $(n,\; \frac{n^2-1}{2},\; \frac{n^2+1}{2})$ primitív hármast!
:::

---

## 15. feladat

Keressük meg az összes olyan derékszögű háromszöget, amelynek oldalhosszai egész számok, és a területének mérőszáma pontosan megegyezik a kerületének mérőszámával.

**Megoldás.**

Jelölje a derékszögű háromszög két befogóját $a$ és $b$, átfogóját pedig $c$ ($a, b, c \in \mathbb{Z}^+$). A szimmetria miatt feltehetjük, hogy $a \le b$.

A feladat feltétele ($T = K$) és a Pitagorasz-tétel alapján két egyenletünk van:
$$T = \frac{ab}{2} = a + b + c = K, \qquad \text{és} \qquad a^2 + b^2 = c^2.$$

### 1. A $c$ kiküszöbölése és az egyenlet szorzattá alakítása

Az első egyenletből szorozzunk be $2$-vel, és fejezzük ki $2c$-t:
$$ab = 2a + 2b + 2c \iff ab - 2(a + b) = 2c.$$
Emeljük négyzetre mindkét oldalt, és használjuk a $c^2 = a^2 + b^2$ Pitagorasz-tételt:
$$\big(ab - 2(a + b)\big)^2 = 4c^2 = 4(a^2 + b^2).$$
Fejtsük ki a bal oldalt:
$$a^2 b^2 - 4ab(a + b) + 4(a + b)^2 = 4a^2 + 4b^2,$$
$$a^2 b^2 - 4ab(a + b) + 4a^2 + 8ab + 4b^2 = 4a^2 + 4b^2.$$
Vonjuk ki mindkét oldalból $4a^2 + 4b^2$-et:
$$a^2 b^2 - 4ab(a + b) + 8ab = 0.$$
Mivel $a, b > 0$, biztosan $ab \neq 0$, így **oszthatunk $ab$-vel**:
$$ab - 4a - 4b + 8 = 0.$$
*(Geometriai gyorsút ugyanehez: a beírt kör sugara $r = \frac{T}{s} = \frac{2T}{K} = 2$, derékszögű háromszögben pedig $r = \frac{a + b - c}{2}$, amiből $c = a + b - 4$; ezt $a^2 + b^2 = (a + b - 4)^2$-be írva $2ab - 8a - 8b + 16 = 0 \implies ab - 4a - 4b + 8 = 0$!)*

Bontsuk szorzattá a bilineáris egyenletet ($ab - 4a - 4b + 16 = (a - 4)(b - 4)$):
$$(a - 4)(b - 4) = 16 - 8 = 8.$$

### 2. Az osztópárok vizsgálata

Mivel $a, b \ge 1$ egész számok és $a \le b$, ezért $a - 4$ és $b - 4$ olyan egész számok, amelyek szorzata $8$, továbbá:
$$-3 \le a - 4 \le b - 4.$$
- Ha mindkét tényező negatív volna, akkor $a - 4 \le -4$ vagy $b - 4 \le -4$? Nem: két negatív egész szorzata $8$ csak a $(-4)(-2)$ vagy $(-8)(-1)$ lehet, ezekben pedig a kisebbik tényező $-4$ vagy $-8$, ami ellentmond az $a - 4 \ge -3$ korlátnak! (Tehát nincs negatív osztópár.)
- A $8$ pozitív osztópárjai ($A \le B$, $AB = 8$):
  1. **$a - 4 = 1,\; b - 4 = 8 \implies a = 5,\; b = 12$:**
     Ekkor $c = \sqrt{5^2 + 12^2} = \sqrt{169} = 13$.
     *Ellenőrzés:* $T = \frac{5 \cdot 12}{2} = 30$, $K = 5 + 12 + 13 = 30$. ✓
  2. **$a - 4 = 2,\; b - 4 = 4 \implies a = 6,\; b = 8$:**
     Ekkor $c = \sqrt{6^2 + 8^2} = \sqrt{100} = 10$.
     *Ellenőrzés:* $T = \frac{6 \cdot 8}{2} = 24$, $K = 6 + 8 + 10 = 24$. ✓

**Pontosan két ilyen derékszögű háromszög létezik:** a **$(5, 12, 13)$** és a **$(6, 8, 10)$** oldalhosszúságú háromszögek.

::: elmelet
**Elméleti háttér — az $ab - ma - nb + c = 0$ diofantoszi egyenletek és a beírt kör.**

1. **A bilineáris trükk:** Az $ab - ma - nb + c = 0$ egyenlet mindig átírható $(a - n)(b - m) = mn - c$ alakra, amivel az egész megoldások megkeresése véges sok osztópár felsorolására redukálódik (Simon's Favorite Factoring Trick).
2. **Minden derékszögű háromszög beírt körének sugara egész:** Ha $a, b, c \in \mathbb{Z}^+$ pitagoraszi számhármas, akkor $(a + b - c)$ mindig páros (mert $a^2 + b^2 = c^2 \implies a + b - c \equiv a^2 + b^2 - c^2 = 0 \pmod 2$), tehát a beírt kör sugara, $r = \frac{a + b - c}{2}$ **mindig pozitív egész szám**! Ezzel a $T = K$ feltétel ekvivalens azzal, hogy $r = 2$ (az általános $T = k \cdot K \iff r = 2k$ feladatban ugyanígy $(a - 4k)(b - 4k) = 8k^2$ adódik!).
:::

---

## 16. feladat

Igazoljuk, hogy a Nagy Fermat-tétel bizonyításához elegendő belátni, hogy az $x^n + y^n = z^n$ egyenletnek nincs pozitív egész megoldása $n = 4$, valamint $n = p$ esetekben.

**Megoldás.**

*(Megjegyzés: a Nagy Fermat-tétel az $n \ge 3$ egész kitevőkre szól, a $p$ pedig tetszőleges **páratlan prímszámot** jelöl, hiszen $p = 2$-re a pitagoraszi számhármasok — pl. $3^2 + 4^2 = 5^2$ — végtelen sok pozitív egész megoldást adnak!)*

Tegyük fel, hogy már bebizonyítottuk:
- (A) az $X^4 + Y^4 = Z^4$ egyenletnek nincs pozitív egész megoldása, és
- (B) minden $p \ge 3$ páratlan prímszámra az $X^p + Y^p = Z^p$ egyenletnek sincs pozitív egész megoldása.

Mutassuk meg, hogy ebből következik a Nagy Fermat-tétel **minden** $n \ge 3$ egész számra!
Legyen $n \ge 3$ egy tetszőleges egész szám. Vizsgáljuk meg $n$ prímtényezős felbontását! Két eset lehetséges:

1. **1. eset: $n$-nek van legalább egy páratlan prímosztója.**
   Jelölje $p \ge 3$ az $n$ egy páratlan prímosztóját. Ekkor $n = p \cdot k$ valamely $k \in \mathbb{Z}^+$ pozitív egészre.
   Tegyük fel indirekt módon, hogy az $x^n + y^n = z^n$ egyenletnek létezik $(x, y, z) \in (\mathbb{Z}^+)^3$ pozitív egész megoldása. Ekkor a hatványozás $(a^{km}) = (a^k)^m$ szabályával írjuk át az egyenletet:
   $$(x^k)^p + (y^k)^p = (z^k)^p.$$
   Legyen $X = x^k$, $Y = y^k$, $Z = z^k$. Mivel $x, y, z \ge 1$ és $k \ge 1$, az $X, Y, Z$ számok szintén pozitív egészek, és kielégítik az $X^p + Y^p = Z^p$ egyenletet — ami **ellentmond** a (B) feltevésnek!

2. **2. eset: $n$-nek nincs páratlan prímosztója.**
   Mivel $n \ge 3 > 1$, a számelmélet alaptétele szerint $n$ egyetlen prímosztója a $2$ lehet, vagyis $n = 2^m$ kettőhatvány. Mivel $n \ge 3$, azért $m \ge 2$, tehát $4 \mid n$, azaz $n = 4 \cdot k$ valamely $k \in \mathbb{Z}^+$ pozitív egészre!
   Ha létezne $(x, y, z) \in (\mathbb{Z}^+)^3$ megoldás $x^n + y^n = z^n$-re, akkor:
   $$(x^k)^4 + (y^k)^4 = (z^k)^4,$$
   vagyis $(X, Y, Z) = (x^k, y^k, z^k) \in (\mathbb{Z}^+)^3$ pozitív egész megoldása lenne az $X^4 + Y^4 = Z^4$ egyenletnek — ami **ellentmond** az (A) feltevésnek!

Mivel minden $n \ge 3$ egész számra az 1. és a 2. eset valamelyike biztosan fennáll, egyik esetben sem létezhet pozitív egész megoldás. Tehát valóban elég az $n = 4$ és a $p \ge 3$ prím eseteket igazolni. $\blacksquare$

::: elmelet
**Elméleti háttér — a Fermat-tétel redukciójának története.**

1. **Miért kellett külön az $n = 4$ eset, miért nem elég csak $n = p$ (beleértve a $p = 2$-t)?**
   Mert $p = 2$-re $x^2 + y^2 = z^2$ **megoldható** ($3^2 + 4^2 = 5^2$), így az $n = 4 = 2 \cdot 2$ és általában a $2^m$ kitevők nem redukálhatók $n = 2$-re — ezért a „legkisebb rossz” páros kitevő a $4$!
2. **Történelmi megjegyzés:**
   - Az $n = 4$ esetet maga **Pierre de Fermat** bizonyította be az ún. **végtelen leszállás** módszerével (sőt, azt is igazolta, hogy $x^4 + y^4 = z^2$-nek sincs pozitív egész megoldása!).
   - Az $n = 3$-at Euler, az $n = 5$-öt Dirichlet és Legendre, az $n = 7$-et Lamé igazolta. A teljes tételt (az összes páratlan prímre) végül **Andrew Wiles** bizonyította be 1994–1995-ben az elliptikus görbék és moduláris formák elméletének segítségével!
:::

---

## 17. feladat

Oldjuk meg a következő szimultán kongruenciarendszert a kínai maradéktétel segítségével:
$$\begin{aligned}
x &\equiv 1 \pmod 4 \\
x &\equiv 2 \pmod 5 \\
x &\equiv 3 \pmod 7
\end{aligned}$$

**Megoldás.**

1. **A feltételek ellenőrzése:**
   A modulusok $m_1 = 4$, $m_2 = 5$, $m_3 = 7$ páronként relatív prímek: $(4, 5) = (4, 7) = (5, 7) = 1$. A kínai maradéktétel szerint tehát van megoldás, és az egyértelmű modulo:
   $$M = m_1 m_2 m_3 = 4 \cdot 5 \cdot 7 = 140.$$

2. **A segédmodulusok ($M_i = M / m_i$) és inverzeik ($M_i y_i \equiv 1 \pmod{m_i}$) kiszámítása:**
   - $M_1 = \frac{140}{4} = 35$:
     $$35 y_1 \equiv 1 \pmod 4 \iff 3 y_1 \equiv 1 \pmod 4 \iff -y_1 \equiv 1 \pmod 4 \implies \mathbf{y_1 = 3}$$
     *(ellenőrzés: $35 \cdot 3 = 105 = 26 \cdot 4 + 1 \equiv 1 \pmod 4$ ✓)*.
   - $M_2 = \frac{140}{5} = 28$:
     $$28 y_2 \equiv 1 \pmod 5 \iff 3 y_2 \equiv 1 \equiv 6 \pmod 5 \implies \mathbf{y_2 = 2}$$
     *(ellenőrzés: $28 \cdot 2 = 56 = 11 \cdot 5 + 1 \equiv 1 \pmod 5$ ✓)*.
   - $M_3 = \frac{140}{7} = 20$:
     $$20 y_3 \equiv 1 \pmod 7 \iff 6 y_3 \equiv 1 \pmod 7 \iff -y_3 \equiv 1 \pmod 7 \implies \mathbf{y_3 = 6}$$
     *(ellenőrzés: $20 \cdot 6 = 120 = 17 \cdot 7 + 1 \equiv 1 \pmod 7$ ✓)*.

3. **A megoldás összeállítása a CRT-formulával ($x_0 = \sum_{i=1}^3 c_i M_i y_i$):**
   Itt $c_1 = 1$, $c_2 = 2$, $c_3 = 3$:
   $$x_0 = 1 \cdot 35 \cdot 3 + 2 \cdot 28 \cdot 2 + 3 \cdot 20 \cdot 6 = 105 + 112 + 360 = 577.$$
   Redukáljuk $577$-et modulo $M = 140$:
   $$577 = 4 \cdot 140 + 17 \implies x \equiv \mathbf{17} \pmod{140}.$$

*Ellenőrzés:* $17 = 4\cdot 4 + 1 \equiv 1 \pmod 4$, $\;17 = 3\cdot 5 + 2 \equiv 2 \pmod 5$, $\;17 = 2\cdot 7 + 3 \equiv 3 \pmod 7$. ✓

**A rendszer megoldása:** **$x \equiv 17 \pmod{140}$** (azaz $x = 17 + 140t$, $t \in \mathbb{Z}$).

::: elmelet
**Elméleti háttér és bizonyítás — a kínai maradéktétel (CRT) konstrukciója.**

**Tétel:** *Ha $m_1, \dots, m_k \in \mathbb{N}^+$ páronként relatív prímek és $M = \prod_{i=1}^k m_i$, akkor az $x \equiv c_i \pmod{m_i}$ ($1 \le i \le k$) rendszer megoldása egyértelmű modulo $M$, és:*
$$x \equiv \sum_{i=1}^k c_i M_i y_i \pmod M, \qquad \text{ahol } M_i = \frac{M}{m_i} \text{ és } M_i y_i \equiv 1 \pmod{m_i}.$$
**Bizonyítás:**
1. *Létezés:* Mivel $m_i$ relatív prím minden más $m_j$-hez ($j \neq i$), relatív prím a szorzatukhoz, $M_i$-hez is, így létezik $y_i$ inverz mod $m_i$. Legyen $e_i = M_i y_i$. Ekkor egyrészt $e_i \equiv 1 \pmod{m_i}$, másrészt minden $j \neq i$-re $m_j \mid M_i \implies e_i \equiv 0 \pmod{m_j}$! Tehát $x_0 = \sum_{i=1}^k c_i e_i$ modulo $m_r$-ben $x_0 \equiv c_r \cdot 1 + \sum_{i \neq r} c_i \cdot 0 = c_r \pmod{m_r}$.
2. *Egyértelműség:* Ha $x$ és $x'$ is megoldás, akkor minden $i$-re $m_i \mid (x - x')$. Mivel az $m_i$-k páronként relatív prímek, szorzatuk is osztja: $M \mid (x - x')$, azaz $x \equiv x' \pmod M$. $\blacksquare$
:::

---

## 18. feladat

Keresd meg azt a legkisebb pozitív egész számot, amely 3-mal osztva 2-t, 5-tel osztva 3-at, 7-tel osztva pedig 2-t ad maradékul.

**Megoldás.**

Írjuk fel a feltételeket szimultán kongruenciarendszerként:
$$\begin{aligned}
x &\equiv 2 \pmod 3 \\
x &\equiv 3 \pmod 5 \\
x &\equiv 2 \pmod 7
\end{aligned}$$
A $3, 5, 7$ modulusok különböző prímek, így páronként relatív prímek; szorzatuk $M = 3 \cdot 5 \cdot 7 = 105$.

**1. módszer (a közös maradék összevonásával + behelyettesítéssel — a leggyorsabb!):**
Vegyük észre, hogy az első és a harmadik kongruencia jobb oldala **ugyanaz a $2$**!
Mivel $3 \mid (x - 2)$, $7 \mid (x - 2)$ és $(3, 7) = 1$, a két feltétel pontosan ekvivalens azzal, hogy $21 \mid (x - 2)$, azaz:
$$x \equiv 2 \pmod{21}.$$
Írjuk fel $x$-et ennek megfelelően: $x = 21k + 2$ ($k \in \mathbb{Z}$), és helyettesítsük be a maradék kongruenciába, $x \equiv 3 \pmod 5$-be:
$$21k + 2 \equiv 3 \pmod 5.$$
Mivel $21 \equiv 1 \pmod 5$:
$$k + 2 \equiv 3 \pmod 5 \implies k \equiv 1 \pmod 5.$$
Tehát $k = 5t + 1$ ($t \in \mathbb{Z}$), amiből:
$$x = 21(5t + 1) + 2 = 105t + 23 \iff x \equiv 23 \pmod{105}.$$

**2. módszer (standard CRT-formulával):**
- $M_1 = 35 \equiv 2 \pmod 3 \implies 2y_1 \equiv 1 \pmod 3 \implies y_1 = 2$.
- $M_2 = 21 \equiv 1 \pmod 5 \implies y_2 = 1$.
- $M_3 = 15 \equiv 1 \pmod 7 \implies y_3 = 1$.
$$x_0 = 2 \cdot 35 \cdot 2 + 3 \cdot 21 \cdot 1 + 2 \cdot 15 \cdot 1 = 140 + 63 + 30 = 233 = 2 \cdot 105 + 23 \equiv 23 \pmod{105}.$$

Mivel $23 \pmod{105}$ legkisebb pozitív reprezentánsa maga a **$23$** ($t = 0$), a keresett szám $23$.

*Ellenőrzés:* $23 = 7 \cdot 3 + 2$, $\;23 = 4 \cdot 5 + 3$, $\;23 = 3 \cdot 7 + 2$. ✓

**A legkisebb pozitív egész szám: $23$.**

::: elmelet
**Elméleti háttér — azonos maradékok és általános szimultán kongruenciák.**

1. **Azonos maradék összevonása:** Ha $x \equiv c \pmod{m_1}$ és $x \equiv c \pmod{m_2}$, akkor $(m_1, m_2) = 1$ nélkül is igaz, hogy ez pontosan ekvivalens az $x \equiv c \pmod{\operatorname{lkkt}(m_1, m_2)}$ egyetlen kongruenciával!
2. **Szun-ce történelmi feladata:** Ez pontosan az ókori kínai matematikus, Szun-ce (Kr. u. 3–5. század) híres *Szuan-csing* kézikönyvéből származó legelső, klasszikus feladata („vannak ismeretlen számú tárgyak; hármasával számolva 2 marad, ötösével 3 marad, hetesével 2 marad…”), amelyről a kínai maradéktétel a nevét kapta!
:::

---

## 19. feladat

Egy kalózhajón a legénység aranypénzeket zsákmányolt. Ha 11 egyenlő részre osztják a kincset, akkor 6 érme marad ki. Ha 13 egyenlő részre osztják, akkor 4 érme marad, ha pedig 17-re, akkor 12. Legalább hány aranypénzt zsákmányoltak?

**Megoldás.**

Jelölje $N \in \mathbb{Z}^+$ a zsákmányolt aranypénzek számát. A szöveg alapján az alábbi kongruenciarendszer áll fel:
$$\begin{aligned}
N &\equiv 6 \pmod{11} \\
N &\equiv 4 \pmod{13} \\
N &\equiv 12 \pmod{17}
\end{aligned}$$

1. **A közös modulus kiszámítása:**
   Mivel $11, 13, 17$ különböző prímszámok, páronként relatív prímek, szorzatuk:
   $$M = 11 \cdot 13 \cdot 17 = 143 \cdot 17 = 2431.$$

2. **Az $M_i = M/m_i$ értékek és inverzeik meghatározása:**
   - **$M_1 = 13 \cdot 17 = 221$:**
     Mivel $221 = 20 \cdot 11 + 1 \equiv 1 \pmod{11}$, az inverz azonnal:
     $$1 \cdot y_1 \equiv 1 \pmod{11} \implies \mathbf{y_1 = 1}.$$
   - **$M_2 = 11 \cdot 17 = 187$:**
     Mivel $187 = 14 \cdot 13 + 5 \equiv 5 \pmod{13}$, keressük az $5 y_2 \equiv 1 \pmod{13}$ megoldását ($5 \cdot 8 = 40 = 3 \cdot 13 + 1$):
     $$\mathbf{y_2 = 8}.$$
   - **$M_3 = 11 \cdot 13 = 143$:**
     Mivel $143 = 8 \cdot 17 + 7 \equiv 7 \pmod{17}$, keressük a $7 y_3 \equiv 1 \pmod{17}$ megoldását ($7 \cdot 5 = 35 = 2 \cdot 17 + 1$):
     $$\mathbf{y_3 = 5}.$$

3. **A megoldás összeállítása:**
   $$N_0 = 6 \cdot 221 \cdot 1 + 4 \cdot 187 \cdot 8 + 12 \cdot 143 \cdot 5 = 1326 + 5984 + 8580 = 15890.$$
   Osszuk el $15890$-et maradékosan $2431$-gyel ($6 \cdot 2431 = 14586$, és $15890 - 14586 = 1304$):
   $$N \equiv 1304 \pmod{2431}.$$
   *(Alternatív behelyettesítéses út ellenőrzésként: vegyük észre, hogy $N \equiv 6 \equiv -5 \pmod{11}$ és $N \equiv 12 \equiv -5 \pmod{17}$! Így a közös maradék miatt $N \equiv -5 \pmod{187}$, azaz $N = 187k - 5$! Ezt a másodikba helyettesítve: $5k - 5 \equiv 4 \pmod{13} \iff 5k \equiv 9 \equiv 35 \pmod{13} \implies k \equiv 7 \pmod{13}$! Tehát $N = 187 \cdot 7 - 5 = 1309 - 5 = 1304$!)*

*Ellenőrzés:*
- $1304 = 118 \cdot 11 + 6 \equiv 6 \pmod{11}$, ✓
- $1304 = 100 \cdot 13 + 4 \equiv 4 \pmod{13}$, ✓
- $1304 = 76 \cdot 17 + 12 \equiv 12 \pmod{17}$. ✓

Mivel $1 \le 1304 < 2431$, a legkisebb pozitív megoldás $1304$.

**Legalább $1304$ aranypénzt zsákmányoltak.**

::: elmelet
**Elméleti háttér — a negatív közös maradék észrevétele CRT-feladatoknál.**

Sok szöveges CRT-feladatban a maradékok látszólag különböznek ($6 \pmod{11}$ és $12 \pmod{17}$), ám ha **negatív maradékokra** váltunk ($6 - 11 = -5$ és $12 - 17 = -5$), kiderül, hogy a hiányzó érmék száma ($5$) megegyezik! Ilyenkor az $N + 5$ szám osztható $11$-gyel és $17$-tel is (tehát $187$-tel), amivel a három egyenletből álló rendszer **egyetlen lépésben** kétegyenletessé egyszerűsödik és fejben is ellenőrizhetővé válik.
:::

---

## 20. feladat

Oldjuk meg az $x^3 + x + 57 \equiv 0 \pmod{27}$ kongruenciát.

**Megoldás.**

A modulus prímhatvány: $27 = 3^3$. Az ilyen magasabb fokú prímhatvány-kongruenciákat lépésről lépésre, a prím növekvő hatványaira emelve ($\bmod\ 3 \to \bmod\ 9 \to \bmod\ 27$) oldjuk meg (**Hensel-felemelés**). Jelölje $f(x) = x^3 + x + 57$.

### 1. lépés: Megoldás modulo $3$
Ha $27 \mid f(x)$, akkor szükségszerűen $3 \mid f(x)$, tehát először az $f(x) \equiv 0 \pmod 3$ kongruenciát oldjuk meg.
Mivel $57 = 3 \cdot 19 \equiv 0 \pmod 3$, a kongruencia:
$$x^3 + x \equiv 0 \pmod 3.$$
Teszteljük a három maradékosztályt ($0, 1, 2$):
- $x = 0$: $0^3 + 0 = 0 \equiv 0 \pmod 3$ ✓
- $x = 1$: $1^3 + 1 = 2 \not\equiv 0 \pmod 3$ ✗
- $x = 2$: $2^3 + 2 = 10 \equiv 1 \not\equiv 0 \pmod 3$ ✗
*(Vagy kis Fermat-tétellel: $x^3 \equiv x \pmod 3 \implies 2x \equiv 0 \pmod 3 \implies x \equiv 0 \pmod 3$.)*

Tehát modulo $3$ egyetlen megoldás van: **$x \equiv 0 \pmod 3$**.

---

### 2. lépés: Felemelés modulo $3^2 = 9$-re
Mivel $x \equiv 0 \pmod 3$, a megoldás $x = 3t$ alakú ($t \in \mathbb{Z}$, és elég $t \in \{0, 1, 2\}$-t vizsgálni). Helyettesítsük be $x = 3t$-t az $f(x) \equiv 0 \pmod 9$ kongruenciába:
$$f(3t) = (3t)^3 + 3t + 57 = 27t^3 + 3t + 57.$$
Mivel $27t^3 \equiv 0 \pmod 9$ és $57 = 6 \cdot 9 + 3 \equiv 3 \pmod 9$:
$$3t + 3 \equiv 0 \pmod 9.$$
Osszuk el a kongruenciát **és a modulust is** $3$-mal ($\operatorname{lnko}(3, 9) = 3$):
$$t + 1 \equiv 0 \pmod 3 \implies t \equiv 2 \pmod 3.$$
Visszaírva $x = 3t$-be ($t = 2 + 3u$):
$$x = 3(2 + 3u) = 6 + 9u \implies \mathbf{x \equiv 6 \pmod 9}.$$
*(Ellenőrzés: $f(6) = 216 + 6 + 57 = 279 = 31 \cdot 9 \equiv 0 \pmod 9$. ✓)*

---

### 3. lépés: Felemelés modulo $3^3 = 27$-re
Mivel $x \equiv 6 \pmod 9$, írjuk fel $x = 6 + 9u$ alakban ($u \in \mathbb{Z}$), és helyettesítsük be az $f(x) \equiv 0 \pmod{27}$ kongruenciába:
$$f(6 + 9u) = (6 + 9u)^3 + (6 + 9u) + 57.$$
Fejtsük ki $(6 + 9u)^3$-at a binomiális tétellel modulo $27$:
$$(6 + 9u)^3 = 6^3 + 3 \cdot 6^2 \cdot (9u) + 3 \cdot 6 \cdot (9u)^2 + (9u)^3.$$
Figyeljük meg, hogy az utolsó három tag mind osztható $27$-tel (mert $3 \cdot 9 = 27$, illetve $9^2 = 81 = 3 \cdot 27$), és $6^3 = 216 = 8 \cdot 27 \equiv 0 \pmod{27}$!
Ezért $(6 + 9u)^3 \equiv 0 \pmod{27}$!
Így a teljes egyenlet modulo $27$:
$$0 + (6 + 9u) + 57 \equiv 0 \pmod{27} \iff 9u + 63 \equiv 0 \pmod{27}.$$
Mivel $63 = 2 \cdot 27 + 9 \equiv 9 \pmod{27}$:
$$9u + 9 \equiv 0 \pmod{27}.$$
Osszuk el a kongruenciát és a modulust is $9$-cel:
$$u + 1 \equiv 0 \pmod 3 \implies u \equiv 2 \pmod 3.$$
Visszaírva $x = 6 + 9u$-ba ($u = 2 + 3v$):
$$x = 6 + 9(2 + 3v) = 24 + 27v \implies \mathbf{x \equiv 24 \pmod{27}}.$$

*Ellenőrzés:* Mivel $24 \equiv -3 \pmod{27}$, számoljuk ki $f(-3)$-at:
$$f(-3) = (-3)^3 + (-3) + 57 = -27 - 3 + 57 = 27 \equiv 0 \pmod{27}. \quad \checkmark$$

**A kongruencia egyetlen megoldása modulo $27$:** **$x \equiv 24 \pmod{27}$** (vagyis $x \equiv -3 \pmod{27}$).

::: elmelet
**Elméleti háttér és bizonyítás — a Hensel-lemma (Newton-módszer a számelméletben).**

**Tétel (Hensel-lemma):** *Legyen $f \in \mathbb{Z}[x]$ egész együtthatós polinom, $p$ prím, $k \ge 1$, és tegyük fel, hogy $f(x_k) \equiv 0 \pmod{p^k}$.*
*Ha $x = x_k + t \cdot p^k$ alakban keresünk megoldást modulo $p^{k+1}$, akkor a Taylor-kifejtés szerint a $(t p^k)^2$ és magasabb hatványú tagok mind oszthatók $p^{2k}$-nal, és mivel $k \ge 1 \implies 2k \ge k + 1$, ezek **eltűnnek modulo $p^{k+1}$**! Így:*
$$f(x_k + t p^k) \equiv f(x_k) + t p^k f'(x_k) \pmod{p^{k+1}}.$$
Mivel $p^k \mid f(x_k)$, oszthatunk $p^k$-nal:
$$t \cdot f'(x_k) \equiv -\frac{f(x_k)}{p^k} \pmod p.$$
1. **Ha $f'(x_k) \not\equiv 0 \pmod p$** (mint itt: $f'(x) = 3x^2 + 1$, tehát $f'(x_k) \equiv 1 \not\equiv 0 \pmod 3$!), akkor $f'(x_k)$ invertálható modulo $p$, így $t \bmod p$ **egyértelműen** meghatározott: $x_k$ pontosan egy módon emelhető fel modulo $p^{k+1}$-re, majd $p^{k+2}$-re, és így tovább!
2. **Ha $f'(x_k) \equiv 0 \pmod p$:** ekkor ha $p^{k+1} \mid f(x_k)$, akkor mind a $p$ darab $t \in \{0, \dots, p-1\}$ megoldás (elágazás), ha pedig $p^{k+1} \nmid f(x_k)$, akkor $0$ megoldás (az ág elhal).
:::

# Algebra és számelmélet – 7. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Permutáció és inverzió:** Az $\{1, 2, \dots, n\}$ halmaz önmagára vett bijekcióit **permutációknak** nevezzük, halmazukat (a szimmetrikus csoportot) $S_n$ jelöli ($|S_n| = n!$). Egy $\sigma \in S_n$ permutációban az $(i, j)$ indexpár **inverziót** alkot, ha $1 \le i < j \le n$, de $\sigma(i) > \sigma(j)$. Az inverziók számát $I(\sigma)$ jelöli.
- **Permutáció előjele (paritása):** $\operatorname{sgn}(\sigma) = (-1)^{I(\sigma)}$. Ha $I(\sigma)$ páros, a permutáció **páros** ($\operatorname{sgn}(\sigma) = +1$), ha páratlan, akkor **páratlan** ($\operatorname{sgn}(\sigma) = -1$).
- **Ciklusfelbontás és transzpozíciók:** Minden permutáció (a sorrendtől eltekintve) egyértelműen felírható diszjunkt ciklusok szorzataként. Egy $k$ hosszúságú $(x_1 x_2 \dots x_k)$ ciklus $k - 1$ darab transzpozíció (elemcsere) szorzata, így előjele $(-1)^{k-1}$.
- **A determináns Leibniz-féle (permutációs) definíciója:** Egy $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ négyzetes mátrix determinánsa:
  $$\det A = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)}.$$
- **Kifejtési tétel (Laplace):** Jelölje $M_{ij}$ az $A$ mátrix $i$-edik sorának és $j$-edik oszlopának elhagyásával kapott $(n-1) \times (n-1)$-es **aldeterminánst**, $A^*_{ij} = (-1)^{i+j} M_{ij}$ pedig az **előjeles aldeterminánst**. Ekkor bármely rögzített $i$-edik sor, illetve $j$-edik oszlop szerint:
  $$\det A = \sum_{j=1}^n (-1)^{i+j} a_{ij} M_{ij} = \sum_{i=1}^n (-1)^{i+j} a_{ij} M_{ij}.$$

---

## 1. feladat

Számítsuk ki az alábbi determinánsokat a felső háromszög alakra hozás módszerével, azaz Gauss-eliminációval, az első sor, illetve az utolsó oszlop szerinti kifejtéssel, végül a $3 \times 3$-asokat a Sarrus-szabállyal is.
$$\begin{vmatrix} -1 & 4 \\ 2 & 3 \end{vmatrix} \quad \begin{vmatrix} 0 & 2 & -1 \\ 4 & 1 & 3 \\ 2 & -3 & 2 \end{vmatrix} \quad \begin{vmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix} \quad \begin{vmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{vmatrix} \quad \begin{vmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{vmatrix}$$

**Megoldás.**

### (a) $\begin{vmatrix} -1 & 4 \\ 2 & 3 \end{vmatrix} = -11$

1. **Gauss-eliminációval (felső háromszög alakra hozással):**
   Célunk a főátló alatti $a_{21} = 2$ elem kinullázása. Ehhez a második sorhoz hozzáadjuk az első sor $2$-szeresét ($S_2 \leftarrow S_2 + 2S_1$). Mivel egy sorhoz egy másik sor többszörösét hozzáadva a determináns értéke nem változik:
   $$\begin{vmatrix} -1 & 4 \\ 2 & 3 \end{vmatrix} = \begin{vmatrix} -1 & 4 \\ 2 + 2\cdot(-1) & 3 + 2\cdot 4 \end{vmatrix} = \begin{vmatrix} -1 & 4 \\ 0 & 11 \end{vmatrix}.$$
   Felső háromszögmátrixot kaptunk, amelynek determinánsa a főátlóbeli elemek szorzata:
   $$\det A = (-1) \cdot 11 = \mathbf{-11}.$$

2. **Az első sor szerinti kifejtéssel:**
   Az első sor elemei $a_{11} = -1$ és $a_{12} = 4$. A hozzátartozó $1 \times 1$-es aldeterminánsok $M_{11} = |3| = 3$ és $M_{12} = |2| = 2$, a sakktáblaszerű előjelek pedig $(-1)^{1+1} = +1$ és $(-1)^{1+2} = -1$:
   $$\det A = (-1)^{1+1} \cdot (-1) \cdot 3 + (-1)^{1+2} \cdot 4 \cdot 2 = (-1) \cdot 3 - 4 \cdot 2 = -3 - 8 = \mathbf{-11}.$$

3. **Az utolsó (második) oszlop szerinti kifejtéssel:**
   A második oszlop elemei $a_{12} = 4$ (előjele $(-1)^{1+2} = -1$, aldeterminánsa $M_{12} = 2$) és $a_{22} = 3$ (előjele $(-1)^{2+2} = +1$, aldeterminánsa $M_{22} = -1$):
   $$\det A = (-1)^{1+2} \cdot 4 \cdot 2 + (-1)^{2+2} \cdot 3 \cdot (-1) = -8 - 3 = \mathbf{-11}.$$

---

### (b) $\begin{vmatrix} 0 & 2 & -1 \\ 4 & 1 & 3 \\ 2 & -3 & 2 \end{vmatrix} = 10$

1. **Gauss-eliminációval:**
   - Mivel a bal felső sarokban $a_{11} = 0$ áll, először felcseréljük az 1. és a 2. sort ($S_1 \leftrightarrow S_2$). **Vigázat:** két sor felcserélése a determináns előjelét megváltoztatja!
     $$\begin{vmatrix} 0 & 2 & -1 \\ 4 & 1 & 3 \\ 2 & -3 & 2 \end{vmatrix} = -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 2 & -3 & 2 \end{vmatrix}.$$
   - Kinullázzuk az első oszlop harmadik elemét az $S_3 \leftarrow S_3 - \frac{1}{2} S_1$ művelettel (a determináns nem változik):
     $$= -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 2 - \frac{1}{2}\cdot 4 & -3 - \frac{1}{2}\cdot 1 & 2 - \frac{1}{2}\cdot 3 \end{vmatrix} = -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 0 & -\frac{7}{2} & \frac{1}{2} \end{vmatrix}.$$
   - Végül kinullázzuk a második oszlop harmadik elemét az $S_3 \leftarrow S_3 + \frac{7}{4} S_2$ művelettel (mivel $-\frac{7}{2} + \frac{7}{4} \cdot 2 = 0$):
     $$= -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 0 & 0 & \frac{1}{2} + \frac{7}{4}\cdot(-1) \end{vmatrix} = -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 0 & 0 & -\frac{5}{4} \end{vmatrix}.$$
   - A kapott felső háromszögmátrix determinánsa a főátló szorzata (az elején kapott mínusz előjellel):
     $$\det A = - \left( 4 \cdot 2 \cdot \left(-\frac{5}{4}\right) \right) = -(-10) = \mathbf{10}.$$

2. **Az első sor szerinti kifejtéssel:**
   Az első sor elemei $0, 2, -1$, a sakktábla-előjelek $+, -, +$:
   $$\begin{aligned}
   \det A &= +0 \cdot \begin{vmatrix} 1 & 3 \\ -3 & 2 \end{vmatrix} - 2 \cdot \begin{vmatrix} 4 & 3 \\ 2 & 2 \end{vmatrix} + (-1) \cdot \begin{vmatrix} 4 & 1 \\ 2 & -3 \end{vmatrix} \\
   &= 0 - 2 \cdot (4 \cdot 2 - 3 \cdot 2) - 1 \cdot (4 \cdot (-3) - 1 \cdot 2) \\
   &= -2 \cdot 2 - (-14) = -4 + 14 = \mathbf{10}.
   \end{aligned}$$

3. **Az utolsó (harmadik) oszlop szerinti kifejtéssel:**
   A harmadik oszlop elemei $-1, 3, 2$, az előjelek $(-1)^{1+3} = +$, $(-1)^{2+3} = -$, $(-1)^{3+3} = +$:
   $$\begin{aligned}
   \det A &= +(-1) \cdot \begin{vmatrix} 4 & 1 \\ 2 & -3 \end{vmatrix} - 3 \cdot \begin{vmatrix} 0 & 2 \\ 2 & -3 \end{vmatrix} + 2 \cdot \begin{vmatrix} 0 & 2 \\ 4 & 1 \end{vmatrix} \\
   &= (-1) \cdot (-12 - 2) - 3 \cdot (0 - 4) + 2 \cdot (0 - 8) \\
   &= 14 + 12 - 16 = \mathbf{10}.
   \end{aligned}$$

4. **A Sarrus-szabállyal:**
   A főátlóval párhuzamos három hármas szorzat összege mínusz a mellékátlóval párhuzamos három hármas szorzat összege:
   $$\begin{aligned}
   \det A &= \big(0 \cdot 1 \cdot 2 + 2 \cdot 3 \cdot 2 + (-1) \cdot 4 \cdot (-3)\big) - \big((-1) \cdot 1 \cdot 2 + 0 \cdot 3 \cdot (-3) + 2 \cdot 4 \cdot 2\big) \\
   &= (0 + 12 + 12) - (-2 + 0 + 16) = 24 - 14 = \mathbf{10}.
   \end{aligned}$$

---

### (c) Az általános $3 \times 3$-as determináns: $\begin{vmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix}$

1. **A Sarrus-szabállyal:**
   Közvetlenül felírhatjuk a három pozitív (főátló irányú) és három negatív (mellékátló irányú) szorzatot:
   $$\det A = x_1 y_2 z_3 + y_1 z_2 x_3 + z_1 x_2 y_3 - z_1 y_2 x_3 - x_1 z_2 y_3 - y_1 x_2 z_3.$$

2. **Az első sor szerinti kifejtéssel:**
   $$\begin{aligned}
   \det A &= x_1 \begin{vmatrix} y_2 & z_2 \\ y_3 & z_3 \end{vmatrix} - y_1 \begin{vmatrix} x_2 & z_2 \\ x_3 & z_3 \end{vmatrix} + z_1 \begin{vmatrix} x_2 & y_2 \\ x_3 & y_3 \end{vmatrix} \\
   &= x_1(y_2 z_3 - z_2 y_3) - y_1(x_2 z_3 - z_2 x_3) + z_1(x_2 y_3 - y_2 x_3) \\
   &= x_1 y_2 z_3 - x_1 z_2 y_3 - y_1 x_2 z_3 + y_1 z_2 x_3 + z_1 x_2 y_3 - z_1 y_2 x_3.
   \end{aligned}$$

3. **Az utolsó oszlop szerinti kifejtéssel:**
   $$\begin{aligned}
   \det A &= z_1 \begin{vmatrix} x_2 & y_2 \\ x_3 & y_3 \end{vmatrix} - z_2 \begin{vmatrix} x_1 & y_1 \\ x_3 & y_3 \end{vmatrix} + z_3 \begin{vmatrix} x_1 & y_1 \\ x_2 & y_2 \end{vmatrix} \\
   &= z_1(x_2 y_3 - y_2 x_3) - z_2(x_1 y_3 - y_1 x_3) + z_3(x_1 y_2 - y_1 x_2),
   \end{aligned}$$
   ami zárójelfelbontás után pontosan ugyanazt a hat tagot adja.

4. **Gauss-eliminációval:**
   Tegyük fel, hogy $x_1 \neq 0$ (ha $x_1 = 0$, de az első oszlopban van nem nulla elem, egy sorcserével a bal felső sarokba vihetjük; ha pedig az egész első oszlop csupa nulla, a determináns $0$, amit a képlet is megad).
   Hajtsuk végre az $S_2 \leftarrow S_2 - \frac{x_2}{x_1}S_1$ és $S_3 \leftarrow S_3 - \frac{x_3}{x_1}S_1$ sorműveleteket:
   $$\det A = \begin{vmatrix} x_1 & y_1 & z_1 \\ 0 & y_2 - \frac{x_2}{x_1}y_1 & z_2 - \frac{x_2}{x_1}z_1 \\ 0 & y_3 - \frac{x_3}{x_1}y_1 & z_3 - \frac{x_3}{x_1}z_1 \end{vmatrix} = \begin{vmatrix} x_1 & y_1 & z_1 \\ 0 & \frac{x_1 y_2 - x_2 y_1}{x_1} & \frac{x_1 z_2 - x_2 z_1}{x_1} \\ 0 & \frac{x_1 y_3 - x_3 y_1}{x_1} & \frac{x_1 z_3 - x_3 z_1}{x_1} \end{vmatrix}.$$
   Ha tovább eliminálunk (vagy a jobb alsó $2 \times 2$-es blokk determinánsát vesszük $x_1$-gyel szorozva):
   $$\begin{aligned}
   \det A &= x_1 \cdot \frac{(x_1 y_2 - x_2 y_1)(x_1 z_3 - x_3 z_1) - (x_1 z_2 - x_2 z_1)(x_1 y_3 - x_3 y_1)}{x_1^2} \\
   &= \frac{x_1^2 y_2 z_3 - x_1 x_3 y_2 z_1 - x_1 x_2 y_1 z_3 + x_2 x_3 y_1 z_1 - x_1^2 z_2 y_3 + x_1 x_3 z_2 y_1 + x_1 x_2 z_1 y_3 - x_2 x_3 z_1 y_1}{x_1} \\
   &= x_1 y_2 z_3 - x_3 y_2 z_1 - x_2 y_1 z_3 - x_1 z_2 y_3 + x_3 z_2 y_1 + x_2 z_1 y_3,
   \end{aligned}$$
   ami ismét ugyanaz a hattagú kifejezés.

---

### (d) $\begin{vmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{vmatrix} = 24$

1. **Gauss-eliminációval:**
   *1. út (csakis sorcserékkel — a mátrix már „mellékátlós” háromszög alakú!):*
   Cseréljük fel az 1. és a 4. sort ($S_1 \leftrightarrow S_4$), valamint a 2. és a 3. sort ($S_2 \leftrightarrow S_3$). Ez összesen **2 sorcsere**, így az előjel $(-1)^2 = +1$, a mátrix pedig azonnal alsó háromszög alakúvá válik:
   $$\begin{vmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{vmatrix} = (-1)^2 \begin{vmatrix} 1 & 0 & 0 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 3 & 4 \end{vmatrix} = 1 \cdot 2 \cdot 3 \cdot 4 = \mathbf{24}.$$
   *2. út (szokásos felső háromszög alakra hozás):*
   Vonjuk ki egymás után $S_1 \leftarrow S_1 - S_2$, majd $S_2 \leftarrow S_2 - S_3$, végül $S_3 \leftarrow S_3 - S_4$. Ekkor a sorok: $(0, 0, 0, 4)$, $(0, 0, 3, 0)$, $(0, 2, 0, 0)$, $(1, 0, 0, 0)$. Két sorcserével ($S_1 \leftrightarrow S_4$ és $S_2 \leftrightarrow S_3$) a $\operatorname{diag}(1, 2, 3, 4)$ diagonális mátrixot kapjuk, determinánsa $1 \cdot 2 \cdot 3 \cdot 4 = \mathbf{24}$.

2. **Az első sor szerinti kifejtéssel:**
   $$\det A = 1 \cdot M_{11} - 2 \cdot M_{12} + 3 \cdot M_{13} - 4 \cdot M_{14}.$$
   Vegyük észre, hogy $M_{11}$, $M_{12}$ és $M_{13}$ mindegyikében az utolsó oszlop $(0, 0, 0)^T$ csupa nulla! Így $M_{11} = M_{12} = M_{13} = 0$, és csak az utolsó tag marad:
   $$\det A = -4 \cdot M_{14} = -4 \cdot \begin{vmatrix} 1 & 2 & 3 \\ 1 & 2 & 0 \\ 1 & 0 & 0 \end{vmatrix}.$$
   A $3 \times 3$-as determinánst az utolsó sora (vagy Sarrus-szabály) szerint kifejtve: $1 \cdot (-1)^{3+1} \begin{vmatrix} 2 & 3 \\ 2 & 0 \end{vmatrix} = 1 \cdot (0 - 6) = -6$.
   Így $\det A = -4 \cdot (-6) = \mathbf{24}$.

3. **Az utolsó oszlop szerinti kifejtéssel:**
   A 4. oszlopban egyetlen nem nulla elem van: $a_{14} = 4$, amelynek előjele $(-1)^{1+4} = -1$. Így azonnal egyetlen $3 \times 3$-as determinánsra jutunk:
   $$\det A = (-1)^{1+4} \cdot 4 \cdot \begin{vmatrix} 1 & 2 & 3 \\ 1 & 2 & 0 \\ 1 & 0 & 0 \end{vmatrix} = -4 \cdot (-6) = \mathbf{24}.$$
   *(Tanulság: mindig a legtöbb nullát tartalmazó sor vagy oszlop szerint érdemes kifejteni!)*

---

### (e) $\begin{vmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{vmatrix} = -1$

1. **Gauss-eliminációval (sorcserékkel):**
   Minden sorban és oszlopban pontosan egy darab $1$-es áll (ez egy permutációmátrix). Sorcserékkel hozzuk az $I_4$ egységmátrix alakjára:
   - 1. csere ($S_1 \leftrightarrow S_3$): az $(1, 0, 0, 0)$ sor felkerül az 1. sorba; a 3. sor $(0, 1, 0, 0)$ lesz.
   - 2. csere ($S_2 \leftrightarrow S_3$): a $(0, 1, 0, 0)$ sor bekerül a 2. sorba; a 3. sor $(0, 0, 0, 1)$ lesz.
   - 3. csere ($S_3 \leftrightarrow S_4$): a $(0, 0, 1, 0)$ sor bekerül a 3. sorba; a 4. sor $(0, 0, 0, 1)$ lesz.
   Három sorcserével az $I_4$ egységmátrixot kaptuk, tehát:
   $$\det A = (-1)^3 \det I_4 = -1 \cdot 1 = \mathbf{-1}.$$

2. **Az első sor szerinti kifejtéssel:**
   Az első sorban csak $a_{12} = 1 \neq 0$, előjele $(-1)^{1+2} = -1$:
   $$\det A = -1 \cdot \begin{vmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{vmatrix}.$$
   A kapott $3 \times 3$-as determináns értéke Sarrus-szabállyal $(0 + 0 + 1 \cdot 1 \cdot 1) - (0 + 0 + 0) = 1$, így $\det A = -1 \cdot 1 = \mathbf{-1}$.

3. **Az utolsó oszlop szerinti kifejtéssel:**
   A 4. oszlopban csak $a_{24} = 1 \neq 0$, előjele $(-1)^{2+4} = +1$:
   $$\det A = +1 \cdot \begin{vmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{vmatrix}.$$
   A $3 \times 3$-as determinánsban Sarrus-szabállyal az egyetlen nem nulla szorzat a mellékátlós irányú $a_{12}a_{21}a_{33} = 1 \cdot 1 \cdot 1 = 1$, amely negatív előjelet kap, így $\det A = +1 \cdot (-1) = \mathbf{-1}$.

::: elmelet
**Elméleti háttér és bizonyítások — a determináns kiszámításának módszerei.**

**1. Tétel (Háromszögmátrix determinánsa):** *Egy felső (vagy alsó) háromszögmátrix determinánsa a főátlóbeli elemeinek szorzata:*
$$\det A = a_{11} a_{22} \cdots a_{nn}.$$
*Bizonyítás a Leibniz-definícióból:* A definíció szerint $\det A = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n a_{i\sigma(i)}$. Felső háromszögmátrixban $a_{ij} = 0$ minden $i > j$ esetén. Tehát egy $\sigma \in S_n$ permutációhoz tartozó szorzat csak akkor lehet nem nulla, ha minden $i \in \{1, \dots, n\}$-re $i \le \sigma(i)$. Mivel azonban $\sum_{i=1}^n \sigma(i) = \sum_{i=1}^n i$, az $i \le \sigma(i)$ egyenlőtlenségek mindegyikében egyenlőségnek kell állnia ($\sigma(i) = i$ minden $i$-re).(Vagy hátulról: $\sigma(n) \ge n \implies \sigma(n) = n$, majd $\sigma(n-1) \ge n-1 \implies \sigma(n-1) = n-1$, és így tovább.) Tehát a szummában az egyetlen esetlegesen nem nulla tag az $\sigma = \mathrm{id}$ identikus permutációhoz tartozik, amelyre $I(\mathrm{id}) = 0$, $\operatorname{sgn}(\mathrm{id}) = +1$, így $\det A = a_{11}a_{22}\cdots a_{nn}$. $\blacksquare$

**2. Miért működik a Sarrus-szabály $3 \times 3$-as mátrixra, és miért NEM működik $4 \times 4$-esre?**
$n = 3$ esetén a szimmetrikus csoport elemszáma $3! = 6$. A három páros permutáció ($123$, $231$, $312$) pontosan a főátlóval párhuzamos hármas szorzatokat, a három páratlan permutáció ($321$, $213$, $132$) pedig a mellékátlóval párhuzamos hármas szorzatokat adja.
$n = 4$ esetén viszont a determinánsban $4! = 24$ tag van, míg a Sarrus-féle átlós szabály csak $4 + 4 = 8$ szorzatot adna (16 tag kimaradna!). Ezért $n \ge 4$ esetén csak a Gauss-elimináció vagy a Laplace-féle kifejtési tétel használható.

**3. A Laplace-féle kifejtési tétel bizonyítási alapötlete:**
A Leibniz-összegben minden $a_{1\sigma(1)} \cdots a_{n\sigma(n)}$ szorzat pontosan egy elemet tartalmaz az $i$-edik sorból: az $a_{i\sigma(i)}$ elemet. Csoportosítsuk az $n!$ tagot aszerint, hogy $\sigma(i)$ értéke mennyi ($\sigma(i) = j$, ahol $j = 1, \dots, n$):
$$\det A = \sum_{j=1}^n a_{ij} \left( \sum_{\substack{\sigma \in S_n \\ \sigma(i) = j}} \operatorname{sgn}(\sigma) \prod_{k \ne i} a_{k\sigma(k)} \right).$$
Ha az $i$-edik sort $(i - 1)$ szomszédos sorcserével felvisszük az 1. sorba, a $j$-edik oszlopot pedig $(j - 1)$ szomszédos oszlopcserével az 1. oszlopba, a permutációk előjele $(-1)^{(i-1)+(j-1)} = (-1)^{i+j}$-szeresére változik, a maradék $(n-1)$ elem pedig végigfut az $M_{ij}$ részmátrix összes permutációján. Így a zárójeles összeg éppen $(-1)^{i+j} M_{ij} = A^*_{ij}$. $\blacksquare$
:::

---

## 2. feladat

Számítsuk ki az alábbi determinánsokat.
$$\begin{vmatrix} 1 & 1 & \dots & 1 \\ 1 & 2 & \dots & 2 \\ \vdots & \vdots & \ddots & \vdots \\ 1 & 2 & \dots & n \end{vmatrix} \quad \begin{vmatrix} 1 & 1 & \dots & 1 \\ y_1 & y_2 & \dots & y_n \\ \vdots & \vdots & \ddots & \vdots \\ y_1^{n-1} & y_2^{n-1} & \dots & y_n^{n-1} \end{vmatrix} \quad \begin{vmatrix} a & b & \dots & b \\ b & a & \dots & b \\ \vdots & \vdots & \ddots & \vdots \\ b & b & \dots & a \end{vmatrix} \quad \begin{vmatrix} 3 & 1 & 0 & \dots & 0 \\ 1 & 3 & 1 & \ddots & \vdots \\ 0 & 1 & 3 & \ddots & 0 \\ \vdots & \ddots & \ddots & \ddots & 1 \\ 0 & \dots & 0 & 1 & 3 \end{vmatrix}$$

**Megoldás.**

### (a) A $\min(i, j)$ elemekből álló determináns: $\det A = 1$

A mátrix $i$-edik sorának $j$-edik eleme $a_{ij} = \min(i, j)$, vagyis a $k$-adik sor így néz ki:
$$S_k = (1,\ 2,\ 3,\ \dots,\ k-1,\ k,\ k,\ \dots,\ k).$$
Észrevehetjük, hogy a $(k-1)$-edik és a $k$-adik sor az első $(k-1)$ pozíción teljesen megegyezik ($1, 2, \dots, k-1$), a $k$-adik pozíciótól jobbra pedig a $(k-1)$-edik sorban csupa $(k-1)$, a $k$-adik sorban csupa $k$ áll!
Ezért **alulról felfelé** haladva vonjuk ki minden sorból a közvetlenül felette álló sort:
$$S_n \leftarrow S_n - S_{n-1}, \quad S_{n-1} \leftarrow S_{n-1} - S_{n-2}, \quad \dots, \quad S_2 \leftarrow S_2 - S_1.$$
*(Azért alulról felfelé haladunk, hogy amikor a $k$-adik sorból kivonjuk a $(k-1)$-ediket, a $(k-1)$-edik sor még az eredeti állapotában legyen!)*
A kivonás után a $k$-adik sor ($k \ge 2$):
$$S_k - S_{k-1} = (\underbrace{0, 0, \dots, 0}_{k-1 \text{ db}},\ \underbrace{1, 1, \dots, 1}_{n-k+1 \text{ db}}).$$
A determináns tehát felső háromszög alakúvá válik, csupa $1$-essel a főátlóban:
$$\begin{vmatrix} 1 & 1 & 1 & \dots & 1 \\ 1 & 2 & 2 & \dots & 2 \\ 1 & 2 & 3 & \dots & 3 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & 2 & 3 & \dots & n \end{vmatrix} = \begin{vmatrix} 1 & 1 & 1 & \dots & 1 \\ 0 & 1 & 1 & \dots & 1 \\ 0 & 0 & 1 & \dots & 1 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \dots & 1 \end{vmatrix} = 1 \cdot 1 \cdots 1 = \mathbf{1}.$$

---

### (b) A Vandermonde-determináns: $V(y_1, \dots, y_n) = \prod_{1 \le i < j \le n} (y_j - y_i)$

**Állítás:**
$$V(y_1, y_2, \dots, y_n) = \begin{vmatrix} 1 & 1 & \dots & 1 \\ y_1 & y_2 & \dots & y_n \\ y_1^2 & y_2^2 & \dots & y_n^2 \\ \vdots & \vdots & \ddots & \vdots \\ y_1^{n-1} & y_2^{n-1} & \dots & y_n^{n-1} \end{vmatrix} = \prod_{1 \le i < j \le n} (y_j - y_i).$$

**1. bizonyítás ($n$ szerinti teljes indukcióval és sorműveletekkel):**
- *Alapeset ($n = 1, 2$):* $n = 1$-re $|1| = 1$ (az üres szorzat értéke $1$). $n = 2$-re $\begin{vmatrix} 1 & 1 \\ y_1 & y_2 \end{vmatrix} = y_2 - y_1$, ami megegyezik a képlettel.
- *Indukciós lépés ($n - 1 \to n$):* Tegyük fel, hogy $(n-1) \times (n-1)$-es Vandermonde-determinánsra igaz a képlet.
  Az $n \times n$-es determinánsban **alulról felfelé** haladva vonjuk ki minden sorból az előző sor $y_1$-szeresét:
  $$S_k \leftarrow S_k - y_1 S_{k-1} \qquad (k = n, n-1, \dots, 2).$$
  Ezek a sorműveletek nem változtatják meg a determináns értékét. Nézzük meg, mi kerül a $k$-adik sor ($k \ge 2$) $j$-edik oszlopába:
  $$y_j^{k-1} - y_1 y_j^{k-2} = y_j^{k-2}(y_j - y_1).$$
  Speciálisan az 1. oszlopban ($j = 1$) minden $k \ge 2$-re $y_1^{k-2}(y_1 - y_1) = 0$ keletkezik:
  $$V(y_1, \dots, y_n) = \begin{vmatrix} 1 & 1 & 1 & \dots & 1 \\ 0 & y_2 - y_1 & y_3 - y_1 & \dots & y_n - y_1 \\ 0 & y_2(y_2 - y_1) & y_3(y_3 - y_1) & \dots & y_n(y_n - y_1) \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & y_2^{n-2}(y_2 - y_1) & y_3^{n-2}(y_3 - y_1) & \dots & y_n^{n-2}(y_n - y_1) \end{vmatrix}.$$
  Fejtsük ki a determinánst az első oszlop szerint (csak a bal felső $1$-es ad nem nulla tagot), majd a kapott $(n-1) \times (n-1)$-es determináns mindegyik oszlopából emeljük ki a közös $(y_j - y_1)$ szorzótényezőt ($j = 2, 3, \dots, n$):
  $$V(y_1, \dots, y_n) = (y_2 - y_1)(y_3 - y_1)\cdots(y_n - y_1) \begin{vmatrix} 1 & 1 & \dots & 1 \\ y_2 & y_3 & \dots & y_n \\ \vdots & \vdots & \ddots & \vdots \\ y_2^{n-2} & y_3^{n-2} & \dots & y_n^{n-2} \end{vmatrix} = \left(\prod_{j=2}^n (y_j - y_1)\right) \cdot V(y_2, \dots, y_n).$$
  Az indukciós feltevés szerint $V(y_2, \dots, y_n) = \prod_{2 \le i < j \le n} (y_j - y_i)$, így a két szorzat egyesítésével:
  $$V(y_1, \dots, y_n) = \prod_{1 \le i < j \le n} (y_j - y_i). \quad \blacksquare$$

**2. bizonyítás (polinomok gyöktényezős felbontásával):**
Tekintsük $V(y_1, \dots, y_n)$-et mint az $y_n$ változó $P(y_n)$ polinomját (az utolsó oszlop szerint kifejtve látszik, hogy legfeljebb $(n-1)$-edfokú polinom $y_n$-ben, amelynek $y_n^{n-1}$ melletti főegyütthatója az $M_{nn} = V(y_1, \dots, y_{n-1})$ aldetermináns).
Ha $y_n$ helyére bármelyik $y_i$-t ($1 \le i \le n-1$) behelyettesítjük, akkor a determináns $i$-edik és $n$-edik oszlopa megegyezik, így a determináns $0$ lesz! Tehát $y_1, y_2, \dots, y_{n-1}$ mind gyökei a legfeljebb $(n-1)$-edfokú $P(y_n)$ polinomnak, amiből a gyöktényezős kiemelés miatt:
$$V(y_1, \dots, y_n) = V(y_1, \dots, y_{n-1}) \cdot \prod_{i=1}^{n-1} (y_n - y_i),$$
ahonnan indukcióval azonnal adódik a tétel.

---

### (c) A konstans főátlójú és konstans mellékelemű szimmetrikus determináns

**Eredmény:** $\det A = \big(a + (n - 1)b\big)(a - b)^{n-1}$.

**Részletes levezetés:**
1. *Sorösszegek kiemelése:* Vegyük észre, hogy a mátrix minden sorában (és minden oszlopában) pontosan egy darab $a$ és $(n - 1)$ darab $b$ szerepel, tehát minden sor elemeinek összege ugyanaz: $a + (n - 1)b$.
   Adjuk hozzá az 1. oszlophoz az összes többi oszlopot ($O_1 \leftarrow O_1 + O_2 + \dots + O_n$):
   $$\begin{vmatrix} a & b & \dots & b \\ b & a & \dots & b \\ \vdots & \vdots & \ddots & \vdots \\ b & b & \dots & a \end{vmatrix} = \begin{vmatrix} a + (n-1)b & b & \dots & b \\ a + (n-1)b & a & \dots & b \\ \vdots & \vdots & \ddots & \vdots \\ a + (n-1)b & b & \dots & a \end{vmatrix}.$$
2. *Kiemelés az első oszlopból:* Emeljük ki az 1. oszlopból a közös $a + (n - 1)b$ tényezőt:
   $$= \big(a + (n - 1)b\big) \begin{vmatrix} 1 & b & b & \dots & b \\ 1 & a & b & \dots & b \\ 1 & b & a & \dots & b \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & b & b & \dots & a \end{vmatrix}.$$
3. *Felső háromszög alakra hozás:* Vonjuk ki az 1. sort az összes többi sorból ($S_k \leftarrow S_k - S_1$ minden $k = 2, 3, \dots, n$-re). Ekkor minden $k \ge 2$ sorban a főátlón kívüli $b - b = 0$ elemek kinullázódnak, és csak a főátlóban marad $a - b$:
   $$= \big(a + (n - 1)b\big) \begin{vmatrix} 1 & b & b & \dots & b \\ 0 & a - b & 0 & \dots & 0 \\ 0 & 0 & a - b & \dots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \dots & a - b \end{vmatrix} = \mathbf{\big(a + (n - 1)b\big)(a - b)^{n-1}}.$$

---

### (d) A tridiagonális determináns: $D_n = F_{2n+2}$

Jelölje $D_n$ az $n \times n$-es determinánst.
1. **Kezdőértékek kiszámítása:**
   - $n = 1$: $D_1 = |3| = 3$.
   - $n = 2$: $D_2 = \begin{vmatrix} 3 & 1 \\ 1 & 3 \end{vmatrix} = 3 \cdot 3 - 1 \cdot 1 = 8$.
   - $n = 3$: $D_3 = \begin{vmatrix} 3 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 3 \end{vmatrix} = 3 \cdot 8 - 1 \cdot 3 = 21$.

2. **Rekurzió felállítása ($n \ge 3$):**
   Fejtsük ki $D_n$-et az **első sor** szerint! Az első sorban csak az első két elem nem nulla ($a_{11} = 3$ és $a_{12} = 1$):
   $$D_n = 3 \cdot M_{11} - 1 \cdot M_{12}.$$
   - Az $M_{11}$ aldetermináns (az 1. sor és 1. oszlop elhagyásával) pontosan ugyanilyen szerkezetű $(n-1) \times (n-1)$-es tridiagonális determináns: $M_{11} = D_{n-1}$.
   - Az $M_{12}$ aldeterminánsban (az 1. sor és 2. oszlop elhagyásával) az új első oszlop legfelső eleme $1$, alatta pedig csupa $0$ áll:
     $$M_{12} = \begin{vmatrix} 1 & 1 & 0 & \dots & 0 \\ 0 & 3 & 1 & \dots & 0 \\ 0 & 1 & 3 & \dots & 0 \\ \vdots & \vdots & \vdots & \ddots & 1 \\ 0 & 0 & 0 & 1 & 3 \end{vmatrix}_{(n-1)\times(n-1)}.$$
     Ezt az első oszlopa szerint kifejtve egyetlen tag marad: $M_{12} = 1 \cdot D_{n-2}$.
   Így a keresett másodrendű lineáris rekurzió:
   $$D_n = 3D_{n-1} - D_{n-2} \qquad (n \ge 3), \qquad D_1 = 3,\ D_2 = 8.$$
   *(Ha formálisan definiáljuk $D_0 = 1$-et, a rekurzió már $n = 2$-re is teljesül: $D_2 = 3D_1 - D_0 = 9 - 1 = 8$.)*

3. **Kapcsolat a Fibonacci-számokkal ($F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, F_7 = 13, F_8 = 21, \dots$):**
   Látjuk, hogy $D_1 = 3 = F_4$, $D_2 = 8 = F_6$, $D_3 = 21 = F_8$.
   **Állítás:** $D_n = F_{2n+2}$ minden $n \ge 1$-re.
   *Bizonyítás:* A Fibonacci-sorozat páros indexű tagjaira:
   $$F_{2n+2} = F_{2n+1} + F_{2n} = (F_{2n} + F_{2n-1}) + F_{2n} = 2F_{2n} + F_{2n-1}.$$
   Mivel azonban $F_{2n-1} = F_{2n} - F_{2n-2}$, ezt behelyettesítve:
   $$F_{2n+2} = 2F_{2n} + (F_{2n} - F_{2n-2}) = 3F_{2n} - F_{2n-2}.$$
   Tehát az $F_{2n+2}$ sorozat pontosan ugyanazt a $x_n = 3x_{n-1} - x_{n-2}$ rekurziót és ugyanazokat a kezdőértékeket ($F_4 = 3 = D_1$, $F_6 = 8 = D_2$) elégíti ki, mint $D_n$, így indukcióval minden $n \ge 1$-re **$D_n = F_{2n+2}$**.

4. **Zárt alak (a karakterisztikus egyenlettel):**
   A $D_n - 3D_{n-1} + D_{n-2} = 0$ rekurzió karakterisztikus egyenlete:
   $$\lambda^2 - 3\lambda + 1 = 0 \implies \lambda_{1,2} = \frac{3 \pm \sqrt{9 - 4}}{2} = \frac{3 \pm \sqrt{5}}{2}.$$
   Az általános megoldás $D_n = c_1 \lambda_1^n + c_2 \lambda_2^n$. A $D_0 = 1$ és $D_1 = 3$ feltételekből:
   $$\begin{cases} c_1 + c_2 = 1 \\ c_1 \lambda_1 + c_2 \lambda_2 = 3 \end{cases} \implies c_1 = \frac{\lambda_1}{\sqrt{5}}, \quad c_2 = -\frac{\lambda_2}{\sqrt{5}}.$$
   Így a zárt alak:
   $$D_n = \frac{1}{\sqrt{5}}\left[\left(\frac{3 + \sqrt{5}}{2}\right)^{n+1} - \left(\frac{3 - \sqrt{5}}{2}\right)^{n+1}\right].$$
   *(Mivel az aranymetszés $\varphi = \frac{1+\sqrt{5}}{2}$ négyzetére $\varphi^2 = \frac{6+2\sqrt{5}}{4} = \frac{3+\sqrt{5}}{2} = \lambda_1$ és $\psi^2 = \left(\frac{1-\sqrt{5}}{2}\right)^2 = \frac{3-\sqrt{5}}{2} = \lambda_2$, ez a Binet-képlet szerint valóban $\frac{\varphi^{2n+2} - \psi^{2n+2}}{\sqrt{5}} = F_{2n+2}$.)*

::: elmelet
**Elméleti háttér és bizonyítások — Vandermonde-determináns és másodrendű lineáris rekurziók.**

**1. A Vandermonde-determináns fő alkalmazása: a polinom-interpoláció egyértelműsége.**
*Tétel:* Ha $y_1, y_2, \dots, y_n \in \mathbb{R}$ páronként különböző pontok, akkor bármely $w_1, \dots, w_n \in \mathbb{R}$ értéksorozathoz **pontosan egy** olyan legfeljebb $(n-1)$-edfokú $P(x) = a_0 + a_1 x + \dots + a_{n-1} x^{n-1}$ polinom létezik, amelyre $P(y_j) = w_j$ ($j = 1, \dots, n$).
*Bizonyítás:* A $P(y_j) = w_j$ feltételek az $(a_0, a_1, \dots, a_{n-1})$ együtthatókra nézve egy $n$ egyenletből álló, $n$ ismeretlenes lineáris egyenletrendszert adnak, amelynek együtthatómátrixa éppen a Vandermonde-mátrix transzponáltja! Mivel a pontok páronként különbözők ($y_j \neq y_i$ minden $i \neq j$-re), a Vandermonde-determináns nem nulla:
$$\det V = \prod_{1 \le i < j \le n} (y_j - y_i) \neq 0.$$
Így az együtthatómátrix invertálható, tehát az egyenletrendszernek (a Cramer-szabály szerint) pontosan egy megoldása van. $\blacksquare$

**2. Állandó együtthatós másodrendű homogén lineáris rekurziók megoldása.**
*Tétel:* Ha a $D_n = a D_{n-1} + b D_{n-2}$ rekurzió $\lambda^2 - a\lambda - b = 0$ karakterisztikus egyenletének két különböző gyöke $\lambda_1 \neq \lambda_2$, akkor a rekurzió összes megoldása
$$D_n = c_1 \lambda_1^n + c_2 \lambda_2^n$$
alakú, ahol $c_1, c_2$ a $D_0, D_1$ kezdőértékek által egyértelműen meghatározott konstansok.
*Bizonyítás:*
1. *Megoldás:* Mivel $\lambda_i^2 = a\lambda_i + b$, azért $\lambda_i^n = a\lambda_i^{n-1} + b\lambda_i^{n-2}$, és a linearitás miatt bármely $c_1 \lambda_1^n + c_2 \lambda_2^n$ kombináció is kielégíti a rekurziót.
2. *Minden megoldást megkapunk:* A rekurzió bármely megoldását egyértelműen meghatározza a $(D_0, D_1)$ kezdőpár. A $\begin{cases} c_1 + c_2 = D_0 \\ c_1 \lambda_1 + c_2 \lambda_2 = D_1 \end{cases}$ lineáris egyenletrendszer determinánsa a $2 \times 2$-es Vandermonde-determináns: $\begin{vmatrix} 1 & 1 \\ \lambda_1 & \lambda_2 \end{vmatrix} = \lambda_2 - \lambda_1 \neq 0$. Ezért bármely $(D_0, D_1)$ kezdőpárhoz egyértelműen létezik $(c_1, c_2)$, így a fenti képlet az összes megoldást megadja. $\blacksquare$
:::

---

## 3. feladat

Ha egy $B \in \mathbb{R}^{4 \times 4}$ mátrixra $\det B = 3$, akkor mennyi $\det(B + B + B)$?

**Megoldás.**

A mátrixok összeadásának definíciója szerint $B + B + B = 3B$, ami azt jelenti, hogy a $B$ mátrix **minden egyes elemét** (és így **mind a 4 sorát**) megszorozzuk $3$-mal.
A determináns soronkénti homogenitása miatt egyetlen sor $3$-szorosára változtatása a determinánst $3$-szorosára növeli. Mivel egy $4 \times 4$-es mátrixnak $4$ sora van, mind a $4$ sorból külön-külön kiemelhetünk egy-egy $3$-as szorzótényezőt:
$$\det(B + B + B) = \det(3B) = 3^4 \cdot \det B = 81 \cdot 3 = \mathbf{243}.$$

*(Gyakori hiba: $\det(3B)$ **nem** $3 \det B = 9$, mert a determináns nem lineáris az egész mátrixban, hanem soronként külön-külön lineáris, azaz multilineáris!)*

::: elmelet
**Elméleti háttér és bizonyítás — a determináns multilinearitása és a $\det(cA) = c^n \det A$ azonosság.**

**Tétel:** *Tetszőleges $A \in \mathbb{R}^{n \times n}$ mátrixra és $c \in \mathbb{R}$ skalárra:*
$$\det(cA) = c^n \det A.$$

**1. bizonyítás (a Leibniz-féle definícióból):**
A $cA$ mátrix $(i, j)$-edik eleme $c \cdot a_{ij}$. Írjuk be ezt a Leibniz-képletbe:
$$\det(cA) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, (c a_{1\sigma(1)})(c a_{2\sigma(2)})\cdots(c a_{n\sigma(n)}).$$
Minden egyes tagban $n$ darab tényező szorzata áll, és mindegyik tényezőből kiemelhető egy $c$, vagyis tagonként $c^n$ emelhető ki:
$$\det(cA) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, c^n\, a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)} = c^n \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, a_{1\sigma(1)} \cdots a_{n\sigma(n)} = c^n \det A. \quad \blacksquare$$

**2. bizonyítás (a soronkénti linearitásból):**
Jelölje $s_1, s_2, \dots, s_n$ az $A$ mátrix sorvektorait. A determináns mint a sorvektorok $D(s_1, \dots, s_n)$ függvénye minden argumentumában külön-külön homogén ($D(\dots, c s_i, \dots) = c D(\dots, s_i, \dots)$). Így lépésenként kiemelve $c$-t az 1., 2., …, $n$-edik sorból:
$$\det(cA) = D(cs_1, cs_2, \dots, cs_n) = c D(s_1, cs_2, \dots, cs_n) = c^2 D(s_1, s_2, cs_3, \dots, cs_n) = \dots = c^n D(s_1, \dots, s_n) = c^n \det A. \quad \blacksquare$$
:::

---

## 4. feladat (házi feladat)

Számítsuk ki az alábbi $3 \times 3$-as determináns értékét, ha tudjuk, hogy az elemei a bal felső sarokból jobbrafelé olvasva egy számtani sorozatot alkotnak:
$$\begin{vmatrix} a & a + d & a + 2d \\ a + 3d & a + 4d & a + 5d \\ a + 6d & a + 7d & a + 8d \end{vmatrix}.$$

**Megoldás.**

**A determináns értéke $0$** (tetszőleges $a, d \in \mathbb{R}$ esetén).

*1. módszer (az első sor kivonásával — arányos sorok):*
Vonjuk ki az 1. sort a 2. és a 3. sorból is ($S_2 \leftarrow S_2 - S_1$ és $S_3 \leftarrow S_3 - S_1$). Ezek az elemi sorműveletek nem változtatják a determináns értékét:
$$\begin{vmatrix} a & a + d & a + 2d \\ a + 3d & a + 4d & a + 5d \\ a + 6d & a + 7d & a + 8d \end{vmatrix} = \begin{vmatrix} a & a + d & a + 2d \\ 3d & 3d & 3d \\ 6d & 6d & 6d \end{vmatrix}.$$
Látható, hogy az új 3. sor pontosan a 2. sor kétszerese: $S'_3 = 2 S'_2$. Ha tehát a 3. sorból kivonjuk a 2. sor kétszeresét ($S'_3 \leftarrow S'_3 - 2S'_2$), egy csupa nulla sort kapunk:
$$= \begin{vmatrix} a & a + d & a + 2d \\ 3d & 3d & 3d \\ 0 & 0 & 0 \end{vmatrix} = \mathbf{0}.$$

*2. módszer (szomszédos sorok különbségével):*
A számtani sorozat miatt $S_2 - S_1 = (3d, 3d, 3d)$ és $S_3 - S_2 = (3d, 3d, 3d)$, vagyis $S_3 - S_2 = S_2 - S_1$, átrendezve:
$$S_1 - 2S_2 + S_3 = (0, 0, 0).$$
A három sorvektor lineárisan összefüggő, így a determináns $0$.

::: elmelet
**Elméleti háttér és bizonyítás — miért $0$ a determináns, ha a sorok lineárisan összefüggők?**

**Tétel:** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix sorvektorai (vagy oszlopvektorai) lineárisan összefüggők, akkor $\det A = 0$.*

**Bizonyítás:**
1. *Először lássuk be, hogy ha egy mátrixban van csupa nulla sor, akkor $\det A = 0$:*
   A Leibniz-definícióban ($\sum_{\sigma} \operatorname{sgn}(\sigma) a_{1\sigma(1)}\cdots a_{n\sigma(n)}$) minden egyes szorzat tartalmaz egy elemet a csupa nulla sorból, így minden szorzat $0$, tehát az összeg is $0$.
2. *Másodszor, ha a mátrix két sora megegyezik ($S_p = S_q$, $p \neq q$), akkor $\det A = 0$:*
   Cseréljük fel a $p$-edik és a $q$-adik sort! Egyrészt a két sor egyenlősége miatt ugyanazt az $A$ mátrixot kapjuk vissza, másrészt egy sorcsere $(-1)$-szeresére változtatja a determinánst:
   $$\det A = -\det A \implies 2\det A = 0 \implies \det A = 0.$$
3. *Általános eset (lineárisan összefüggő sorok):*
   Ha az $S_1, \dots, S_n$ sorok lineárisan összefüggők, akkor valamelyik sor (mondjuk $S_k$) kifejezhető a többi sor lineáris kombinációjaként:
   $$S_k = \sum_{i \neq k} c_i S_i.$$
   A determináns $k$-adik sorában való linearitása miatt:
   $$\det A = D\left(S_1, \dots, \sum_{i \neq k} c_i S_i, \dots, S_n\right) = \sum_{i \neq k} c_i\, D(S_1, \dots, \underbrace{S_i}_{k\text{-adik hely}}, \dots, S_n).$$
   A jobb oldali összeg minden egyes determinánsában az $i$-edik és a $k$-adik sor megegyezik (mindkettő $S_i$), ezért a 2. pont szerint mindegyik determináns $0$, így $\det A = \sum_{i \neq k} c_i \cdot 0 = 0$. $\blacksquare$
:::

---

## 5. feladat

Egy $2026 \times 2026$-os determináns minden oszlopa számtani sorozat. Mennyi az értéke?

**Megoldás.**

**A determináns értéke $0$.** (Sőt, ez bármely $n \ge 3$ méretű ilyen determinánsra igaz!)

**Részletes indoklás:**
Jelölje a $j$-edik oszlopban álló számtani sorozat első elemét $c_j$, differenciáját (különbségét) pedig $d_j$ ($j = 1, 2, \dots, 2026$). Ekkor a mátrix $i$-edik sorának $j$-edik eleme:
$$a_{ij} = c_j + (i - 1)d_j \qquad (1 \le i, j \le 2026).$$
Vektoriálisan felírva, ha $\mathbf{c} = (c_1, c_2, \dots, c_{2026})$ és $\mathbf{d} = (d_1, d_2, \dots, d_{2026})$, akkor a mátrix $i$-edik sora:
$$S_i = \mathbf{c} + (i - 1)\mathbf{d}.$$
Speciálisan az első három sorra (mivel $2026 \ge 3$, van legalább három sor):
$$S_1 = \mathbf{c}, \qquad S_2 = \mathbf{c} + \mathbf{d}, \qquad S_3 = \mathbf{c} + 2\mathbf{d}.$$
Vegyük a szomszédos sorok különbségét:
$$S_2 - S_1 = \mathbf{d} \quad \text{és} \quad S_3 - S_2 = \mathbf{d}.$$
A két különbség egyenlő, tehát:
$$S_3 - S_2 = S_2 - S_1 \iff S_1 - 2S_2 + S_3 = \mathbf{0}.$$
Ha tehát a 3. soron elvégezzük az $S_3 \leftarrow S_3 - 2S_2 + S_1$ elemi sorműveletet (a 3. sorhoz hozzáadjuk az 1. sort és a 2. sor $(-2)$-szeresét, ami nem változtatja a determinánst), a 3. sor csupa nullává válik. Csupa nulla sort tartalmazó determináns értéke pedig **$0$**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — altérdimenzió, rang és differenciasorozatok.**

A fenti $S_i = \mathbf{c} + (i - 1)\mathbf{d}$ képlet megmutatja, hogy a mátrix **mind a $2026$ sora** a két vektorból álló $\{\mathbf{c}, \mathbf{d}\}$ rendszer lineáris kombinációja, vagyis a mátrix sortere legfeljebb $2$-dimenziós ($\operatorname{rang}(A) \le 2$).
- Ha egy $n \times n$-es mátrix rangja legfeljebb $r$, akkor minden $n > r$ esetén a sorai szükségszerűen lineárisan összefüggők (hiszen egy legfeljebb $r$-dimenziós altérben bármely $r$-nél több vektor összefüggő), így $\det A = 0$.
- **Általánosítás polinomokra:** Ha egy $n \times n$-es mátrix minden oszlopában egy legfeljebb $k$-adfokú polinom értékei állnak ($a_{ij} = P_j(i)$, ahol $\deg P_j \le k$; a számtani sorozat a $k = 1$ elsőfokú eset), akkor minden sor az $1, i, i^2, \dots, i^k$ hatványokhoz tartozó $k + 1$ darab rögzített sorvektor lineáris kombinációja. Így $\operatorname{rang}(A) \le k + 1$, tehát minden **$n \ge k + 2$ esetén a determináns $0$** (és a $(k+1)$-edik differencia $\sum_{m=0}^{k+1} (-1)^m \binom{k+1}{m} S_{m+1} = \mathbf{0}$).
:::

---

## 6. feladat

Egy egész elemű determinánsban minden sorösszeg osztható 13-mal. Igazoljuk, hogy a determináns értéke is osztható 13-mal.

**Megoldás.**

Legyen $A = (a_{ij}) \in \mathbb{Z}^{n \times n}$ egész elemű mátrix, és jelölje $O_1, O_2, \dots, O_n$ az oszlopvektorait.
A feltétel szerint minden $i \in \{1, 2, \dots, n\}$ sorra a sorösszeg osztható $13$-mal, azaz létezik olyan $k_i \in \mathbb{Z}$ egész szám, hogy:
$$\sum_{j=1}^n a_{ij} = 13 k_i.$$

**1. bizonyítás (oszlopművelettel és kiemeléssel):**
Adjuk hozzá az utolsó ($n$-edik) oszlophoz az összes többi oszlopot:
$$O_n \leftarrow O_1 + O_2 + \dots + O_{n-1} + O_n.$$
Mivel egy oszlophoz más oszlopok többszöröseit hozzáadva a determináns értéke nem változik, az így kapott mátrix determinánsa továbbra is $\det A$. Az új utolsó oszlop $i$-edik eleme éppen az $i$-edik sorösszeg, azaz $13 k_i$:
$$\det A = \begin{vmatrix} a_{11} & \dots & a_{1,n-1} & 13k_1 \\ a_{21} & \dots & a_{2,n-1} & 13k_2 \\ \vdots & \ddots & \vdots & \vdots \\ a_{n1} & \dots & a_{n,n-1} & 13k_n \end{vmatrix}.$$
A determináns oszloponkénti homogenitása miatt az utolsó oszlopból kiemelhetjük a $13$-as szorzótényezőt:
$$\det A = 13 \cdot \begin{vmatrix} a_{11} & \dots & a_{1,n-1} & k_1 \\ a_{21} & \dots & a_{2,n-1} & k_2 \\ \vdots & \ddots & \vdots & \vdots \\ a_{n1} & \dots & a_{n,n-1} & k_n \end{vmatrix} = 13 \cdot \det A'.$$
Mivel az $A'$ mátrix minden egyes eleme egész szám ($a_{ij} \in \mathbb{Z}$ és $k_i \in \mathbb{Z}$), a Leibniz-definíció szerint $\det A'$ egész számok szorzatainak összege és különbsége, tehát **$\det A' \in \mathbb{Z}$ egész szám**.
Ebből azonnal következik, hogy $13 \mid \det A$. $\blacksquare$

**2. bizonyítás (modulo 13, a $\mathbb{Z}_{13}$ test felett):**
Tekintsük a mátrixot modulo $13$, azaz a $\mathbb{Z}_{13}$ prímszám-elemszámú test felett! A feltétel szerint minden sorösszeg $0 \pmod{13}$, ami pontosan azt jelenti, hogy az oszlopok összege a nullvektor $\mathbb{Z}_{13}^n$-ben:
$$1 \cdot O_1 + 1 \cdot O_2 + \dots + 1 \cdot O_n \equiv \mathbf{0} \pmod{13}.$$
Az oszlopvektorok tehát lineárisan összefüggők a $\mathbb{Z}_{13}$ test felett, ezért a $\mathbb{Z}_{13}$-beli determináns nulla: $\det A \equiv 0 \pmod{13}$, azaz $13 \mid \det A$. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — miért egész az egész elemű mátrix determinánsa, és miért működnek az oszlopműveletek?**

**1. Tétel ($\det A^T = \det A$):** *Bármely $n \times n$-es mátrix transzponáltjának determinánsa megegyezik az eredeti mátrix determinánsával.*
*Bizonyítás:* Legyen $B = A^T$, ekkor $b_{ij} = a_{ji}$. A Leibniz-képlet szerint:
$$\det(A^T) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n b_{i\sigma(i)} = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n a_{\sigma(i), i}.$$
A szorzatban rendezzük át a tényezőket az első index ($j = \sigma(i)$) szerint! Mivel $\sigma$ bijekció, $i = \sigma^{-1}(j)$, így $\prod_{i=1}^n a_{\sigma(i), i} = \prod_{j=1}^n a_{j, \sigma^{-1}(j)}$. Továbbá $\sigma$ és $\sigma^{-1}$ inverziószáma (és így előjele) megegyezik ($\operatorname{sgn}(\sigma) = \operatorname{sgn}(\sigma^{-1})$), és amikor $\sigma$ végigfut $S_n$-en, $\sigma^{-1}$ is pontosan egyszer fut végig $S_n$-en. Így:
$$\det(A^T) = \sum_{\sigma^{-1} \in S_n} \operatorname{sgn}(\sigma^{-1}) \prod_{j=1}^n a_{j, \sigma^{-1}(j)} = \det A. \quad \blacksquare$$
*Következmény:* Minden sorműveleti szabály érvényes oszlopműveletekre is!

**2. Vigyázat a kiemelésnél egész oszthatósági feladatokban:**
Ha egy egész elemű determinánsban oszthatóságot akarunk igazolni (pl. $13 \mid \det A$), **nem szabad** olyan sorműveletet végezni, amelynél tört számmal ($\frac{1}{2}$, $\frac{1}{3}$ stb.) osztunk, mert akkor a kapott $A'$ mátrix már nem lenne egész elemű, és $13 \cdot \det A'$-ből nem következne a $13$-mal való oszthatóság! A fenti megoldásban csak egész együtthatós oszlopösszeadást végeztünk, így $A'$ minden eleme garantáltan egész maradt.
:::

---

## 7. feladat

Egy 3x3-as determináns egyjegyű számokból áll. Minden oszlopban a három számjegyből felülről lefelé összeolvasott háromjegyű szám osztható 11-gyel. Igazoljuk, hogy a determináns is osztható 11-gyel.

**Megoldás.**

Jelölje a determináns három sorát $S_1 = (a_1, a_2, a_3)$, $S_2 = (b_1, b_2, b_3)$ és $S_3 = (c_1, c_2, c_3)$, ahol $a_j, b_j, c_j \in \{0, 1, \dots, 9\}$ számjegyek.
A $j$-edik oszlop számjegyeiből felülről lefelé összeolvasott háromjegyű szám helyiértékes felírása:
$$N_j = \overline{a_j b_j c_j} = 100 a_j + 10 b_j + c_j \qquad (j = 1, 2, 3).$$
A feladat feltétele szerint $11 \mid N_j$ minden $j \in \{1, 2, 3\}$-ra, tehát $N_j = 11 k_j$ valamely $k_j \in \mathbb{Z}$ egész számmal.

**1. megoldás (a tízes számrendszerbeli helyiértékekkel):**
Adjuk hozzá a 3. sorhoz az 1. sor $100$-szorosát és a 2. sor $10$-szeresét:
$$S_3 \leftarrow S_3 + 100 S_1 + 10 S_2.$$
Mivel a 3. sorhoz a többi sor többszöröseit adtuk hozzá, a determináns értéke nem változik! Az új 3. sor elemei pedig éppen az $N_1, N_2, N_3$ háromjegyű számok lesznek:
$$\det A = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{vmatrix} = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ 100a_1 + 10b_1 + c_1 & 100a_2 + 10b_2 + c_2 & 100a_3 + 10b_3 + c_3 \end{vmatrix} = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ 11k_1 & 11k_2 & 11k_3 \end{vmatrix}.$$
Emeljük ki a 3. sorból a $11$-es közös tényezőt:
$$\det A = 11 \cdot \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ k_1 & k_2 & k_3 \end{vmatrix}.$$
Mivel $a_j, b_j, k_j$ mind egész számok, a jobb oldali determináns egész szám, tehát **$11 \mid \det A$**. $\blacksquare$

**2. megoldás (a 11-gyel való oszthatósági szabállyal):**
Mivel $10 \equiv -1 \pmod{11}$ és $100 = 10^2 \equiv (-1)^2 = 1 \pmod{11}$, a háromjegyű számra:
$$N_j = 100a_j + 10b_j + c_j \equiv a_j - b_j + c_j \pmod{11}.$$
A $11 \mid N_j$ feltétel tehát ekvivalens azzal, hogy a váltakozó előjelű számjegyösszeg osztható $11$-gyel: $11 \mid (a_j - b_j + c_j)$.
Ezért elég az $S_3 \leftarrow S_3 + S_1 - S_2$ sorműveletet elvégezni: az új harmadik sor $(a_1 - b_1 + c_1,\ a_2 - b_2 + c_2,\ a_3 - b_3 + c_3)$ minden eleme osztható $11$-gyel, amiből a $11$ kiemelhető. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — sorok lineáris kombinációjának hozzáadása és általánosítás.**

**Tétel:** *Ha egy $A$ mátrix $k$-adik sorához hozzáadjuk a többi sor tetszőleges $\sum_{i \neq k} c_i S_i$ lineáris kombinációját, a determináns értéke nem változik.*
*Bizonyítás:* A determináns $k$-adik sorában való linearitása miatt:
$$D\left(S_1, \dots, S_k + \sum_{i \neq k} c_i S_i, \dots, S_n\right) = D(S_1, \dots, S_k, \dots, S_n) + \sum_{i \neq k} c_i D(S_1, \dots, \underbrace{S_i}_{k\text{-adik hely}}, \dots, S_n).$$
A szummában szereplő minden determinánsban az $i$-edik és a $k$-adik sor megegyezik ($S_i$), így értékük $0$. Tehát csak az eredeti $D(S_1, \dots, S_k, \dots, S_n) = \det A$ tag marad. $\blacksquare$

*Általánosítás:* Ugyanez a bizonyítás működik bármely $n \times n$-es determinánsra és tetszőleges $B$ alapú számrendszerre: ha az oszlopok számjegyeiből összeolvasott $n$-jegyű számok mind oszthatók egy $d$ egész számmal, akkor az $S_n \leftarrow \sum_{i=1}^n B^{n-i} S_i$ sorművelet után az utolsó sor minden eleme osztható lesz $d$-vel, így $d \mid \det A$.
:::

---

## 8. feladat

Hány inverzió van az alábbi permutációkban, illetve a 'hátulról előre' permutációban?
$$\begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 3 & 1 & 4 & 2 & 8 & 5 & 7 & 6 \end{pmatrix} \quad \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 8 & 2 & 4 & 6 & 1 & 3 & 5 & 7 \end{pmatrix} \quad \begin{pmatrix} a & b & c & d & e \\ b & e & a & c & d \end{pmatrix}$$

**Megoldás.**

Egy $\sigma$ permutációban az $(i, j)$ helypár inverziót alkot, ha $i < j$, de $\sigma(i) > \sigma(j)$. A szisztematikus számoláshoz az alsó sorban balról jobbra haladva minden elemhez megszámoljuk, **hány nála kisebb elem áll tőle jobbra** (ez az ún. inverzióvektor), majd ezeket összeadjuk.

1. **Első permutáció: $\sigma_1 = (3, 1, 4, 2, 8, 5, 7, 6)$**
   - A $3$-tól jobbra nála kisebbek: $1, 2$ $\longrightarrow$ **$2$ db** (a $(3,1)$ és $(3,2)$ párok)
   - Az $1$-től jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   - A $4$-től jobbra nála kisebb: $2$ $\longrightarrow$ **$1$ db** (a $(4,2)$ pár)
   - A $2$-től jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   - A $8$-tól jobbra nála kisebbek: $5, 7, 6$ $\longrightarrow$ **$3$ db** (a $(8,5), (8,7), (8,6)$ párok)
   - Az $5$-től jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   - A $7$-től jobbra nála kisebb: $6$ $\longrightarrow$ **$1$ db** (a $(7,6)$ pár)
   - A $6$-tól jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   **Összesen:** $I(\sigma_1) = 2 + 0 + 1 + 0 + 3 + 0 + 1 + 0 = \mathbf{7}$ **inverzió** (tehát $\sigma_1$ **páratlan** permutáció, $\operatorname{sgn}(\sigma_1) = (-1)^7 = -1$).

2. **Második permutáció: $\sigma_2 = (8, 2, 4, 6, 1, 3, 5, 7)$**
   - A $8$-tól jobbra nála kisebbek: $2, 4, 6, 1, 3, 5, 7$ $\longrightarrow$ **$7$ db**
   - A $2$-től jobbra nála kisebb: $1$ $\longrightarrow$ **$1$ db**
   - A $4$-től jobbra nála kisebbek: $1, 3$ $\longrightarrow$ **$2$ db**
   - A $6$-tól jobbra nála kisebbek: $1, 3, 5$ $\longrightarrow$ **$3$ db**
   - Az $1, 3, 5, 7$ elemek növekvő sorrendben zárják a sort, utánuk már nincs náluk kisebb $\longrightarrow$ **$0 + 0 + 0 + 0 = 0$ db**
   **Összesen:** $I(\sigma_2) = 7 + 1 + 2 + 3 + 0 + 0 + 0 + 0 = \mathbf{13}$ **inverzió** (tehát $\sigma_2$ **páratlan** permutáció, $\operatorname{sgn}(\sigma_2) = (-1)^{13} = -1$).

3. **Harmadik permutáció: $\sigma_3 = \begin{pmatrix} a & b & c & d & e \\ b & e & a & c & d \end{pmatrix}$**
   A természetes ábécésorrend ($a < b < c < d < e$, vagy számokkal $1 < 2 < 3 < 4 < 5$) szerint az alsó sor $(b, e, a, c, d)$, azaz $(2, 5, 1, 3, 4)$:
   - A $b$-től jobbra nála kisebb: $a$ $\longrightarrow$ **$1$ db** (a $(b,a)$ pár)
   - Az $e$-től jobbra nála kisebbek: $a, c, d$ $\longrightarrow$ **$3$ db** (az $(e,a), (e,c), (e,d)$ párok)
   - Az $a, c, d$ elemek ábécésorrendben állnak, utánuk nincs náluk kisebb $\longrightarrow$ **$0 + 0 + 0 = 0$ db**
   **Összesen:** $I(\sigma_3) = 1 + 3 + 0 + 0 + 0 = \mathbf{4}$ **inverzió** (tehát $\sigma_3$ **páros** permutáció, $\operatorname{sgn}(\sigma_3) = (-1)^4 = +1$).

4. **A „hátulról előre” permutáció: $\rho_n = \begin{pmatrix} 1 & 2 & \dots & n-1 & n \\ n & n-1 & \dots & 2 & 1 \end{pmatrix}$**
   Ebben a permutációban az elemek szigorúan csökkenő sorrendben állnak: bármely $1 \le i < j \le n$ indexpárra $\rho_n(i) = n + 1 - i > n + 1 - j = \rho_n(j)$, vagyis **minden egyes számpár inverzióban áll**!
   - Elemről elemre számolva: az $n$ után $n-1$ kisebb elem áll, az $n-1$ után $n-2$, …, a $2$ után $1$, az $1$ után $0$.
   - Összegük:
     $$I(\rho_n) = (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2} = \mathbf{\binom{n}{2}}.$$
   Speciálisan $n = 8$ elemre $\binom{8}{2} = \mathbf{28}$ inverzió (páros), $n = 5$ elemre pedig $\binom{5}{2} = \mathbf{10}$ inverzió (páros).

::: elmelet
**Elméleti háttér és bizonyítás — az inverzióvektor és az inverz permutáció inverziószáma.**

**1. Tétel (Inverzióvektor és bijekció):**
Jelölje $b_i$ azt, hogy a $\sigma$ permutációban a $\sigma(i)$ elemtől jobbra hány nála kisebb elem áll ($0 \le b_i \le n - i$). Ekkor $I(\sigma) = \sum_{i=1}^n b_i$, és a $\sigma \mapsto (b_1, b_2, \dots, b_n)$ hozzárendelés **bijekció** az $S_n$ permutációk és a $\{0, \dots, n-1\} \times \{0, \dots, n-2\} \times \dots \times \{0\}$ halmaz ($n!$ elemű szorzathalmaz) között.
*Következmény:* Az inverziók száma $0$ (csak az identikus permutációra: $b_i = 0$) és $\sum_{i=1}^n (n-i) = \binom{n}{2}$ (csak a hátulról előre permutációra: $b_i = n - i$) között vehet fel értékeket.

**2. Tétel ($I(\sigma^{-1}) = I(\sigma)$):** *Egy permutációnak és az inverzének pontosan ugyanannyi inverziója van, így előjelük is megegyezik.*
*Bizonyítás:* Egy $(i, j)$ indexpár ($1 \le i, j \le n$) pontosan akkor alkot inverziót $\sigma$-ban, ha az $(i - j)$ és $(\sigma(i) - \sigma(j))$ különbségek ellentétes előjelűek, azaz $\frac{\sigma(i) - \sigma(j)}{i - j} < 0$. Vezessük be az $u = \sigma(i)$, $v = \sigma(j)$ jelölést; ekkor $i = \sigma^{-1}(u)$ és $j = \sigma^{-1}(v)$. Az $(i, j)$ pár tehát pontosan akkor inverzió $\sigma$-ban, ha az $(u, v)$ értékpár inverzió $\sigma^{-1}$-ben! Mivel $\sigma$ bijekció az elemek párjain, az inverzióban álló párok száma megegyezik: $I(\sigma^{-1}) = I(\sigma)$. $\blacksquare$
:::

---

## 9. feladat

Hány inverzió lehet maximum egy 6 elemű halmaz egy páros permutációjában?

**Megoldás.**

**A maximum $14$ inverzió.**

**Részletes indoklás:**
1. Egy $n = 6$ elemű halmaz bármely $\sigma \in S_6$ permutációjában összesen $\binom{6}{2} = \frac{6 \cdot 5}{2} = 15$ darab elem-pár van. Ezért az inverziók száma legfeljebb $15$ lehet:
   $$I(\sigma) \le 15.$$
2. A $15$ viszont **páratlan szám**, így egy $15$ inverziójú permutáció (ilyen egyetlenegy van, a $\rho_6 = (6, 5, 4, 3, 2, 1)$ „hátulról előre” permutáció) **páratlan permutáció**, nem pedig páros!
3. Mivel páros permutációban az inverziók száma definíció szerint páros egész szám, a $15$-nél nem nagyobb legnagyobb páros szám a **$14$**.
4. Meg kell még mutatnunk, hogy létezik is pontosan $14$ inverziójú permutáció $S_6$-ban! Vegyük a $15$ inverziójú $(6, 5, 4, 3, 2, 1)$ permutációt, és cseréljünk fel benne két szomszédos elemet, például az utolsó kettőt:
   $$\sigma = (6, 5, 4, 3, 1, 2).$$
   Ebben a permutációban az $(1, 2)$ pár kivételével minden más pár fordított sorrendben áll, így az inverziók száma pontosan $15 - 1 = \mathbf{14}$ (ami páros, így $\sigma$ páros permutáció). *(Megjegyzés: összesen 5 ilyen permutáció van $S_6$-ban, aszerint, hogy a $\rho_6$-ban melyik szomszédos $(k+1, k)$ párt cseréljük fel.)*

::: elmelet
**Elméleti háttér és bizonyítás — hogyan változtatja egy elemcsere (transzpozíció) az inverziók számát?**

**1. Lemma (Szomszédos elemek cseréje):** *Ha egy $\sigma$ permutációban felcseréljük a szomszédos $k$-adik és $(k+1)$-edik pozíción álló elemeket, akkor az inverziók száma pontosan $1$-gyel nő vagy $1$-gyel csökken.*
*Bizonyítás:* Jelölje az új permutációt $\sigma'$. A csere csak a $\{k, k+1\}$ pozíciópár egymáshoz viszonyított sorrendjét fordítja meg; minden más $\{i, j\}$ pozíciópárban (akár egyik, akár mindkét index kívül esik $\{k, k+1\}$-en) a két elem egymáshoz viszonyított bal-jobb sorrendje változatlan marad!
- Ha $\sigma(k) < \sigma(k+1)$ volt, akkor $\{k, k+1\}$ nem volt inverzió $\sigma$-ban, de inverzió lesz $\sigma'$-ben $\implies I(\sigma') = I(\sigma) + 1$.
- Ha $\sigma(k) > \sigma(k+1)$ volt, akkor $\{k, k+1\}$ inverzió volt $\sigma$-ban, de megszűnik $\sigma'$-ben $\implies I(\sigma') = I(\sigma) - 1$. $\blacksquare$

**2. Tétel (Tetszőleges transzpozíció hatása a paritásra):** *Ha egy permutációban bármely két (nem feltétlenül szomszédos) elemet felcserélünk, az inverziók száma páratlan számmal változik, tehát a permutáció előjele az ellentettjére változik:*
$$\operatorname{sgn}(\tau \circ \sigma) = -\operatorname{sgn}(\sigma).$$
*Bizonyítás:* Tegyük fel, hogy a $p$-edik és a $q$-adik helyen álló elemet cseréljük fel ($p < q$, távolságuk $d = q - p \ge 1$). Ezt a cserét elérhetjük szomszédos cserék sorozatával:
1. A $p$-edik elemet $d$ darab szomszédos jobbra-cserével elmozgatjuk a $q$-adik helyre (eközben az eredeti $q$-adik elem a $(q-1)$-edik helyre csúszik balra).
2. Az eredeti $q$-adik elemet $(d - 1)$ darab szomszédos balra-cserével elmozgatjuk a $p$-edik helyre.
Összesen $d + (d - 1) = 2d - 1$ darab szomszédos cserét hajtottunk végre. Mivel az 1. Lemma szerint minden szomszédos csere $\pm 1$-gyel (tehát megváltozott paritással) módosítja az inverziószámot, páratlan sok ($2d - 1$) szomszédos csere után az inverziószám paritása biztosan megfordul! $\blacksquare$
:::

---

## 10. feladat

Adjuk meg a 9. feladatban szereplő és az alábbi permutációk diszjunkt ciklusfelbontását és előjelét:
$$(135)(24)(531)(14), \qquad (1357246)(357)(1357246)^{-1}, \qquad [(12)(13)(14)]^{2026}.$$

**Megoldás.**

*(Megjegyzés: A feladatlap szövege a „9. feladatban szereplő” permutációkra hivatkozik, de a 9. feladatban nem szerepeltek konkrét permutációk — a feladatsor készítője nyilván a **8. feladatban** megadott három permutációra gondolt, és kiegészítésként a 9. feladatbeli $(6, 5, 4, 3, 1, 2)$ permutációt is megadjuk.)*

Egy $k$ hosszúságú ciklus előjele $(-1)^{k-1}$ (tehát a **páros hosszúságú ciklus páratlan**, a **páratlan hosszúságú ciklus páros**!), egy permutáció előjele pedig a ciklusai előjelének szorzata.

### I. A 8. (és 9.) feladat permutációinak diszjunkt ciklusfelbontása és előjele

1. **$\sigma_1 = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 3 & 1 & 4 & 2 & 8 & 5 & 7 & 6 \end{pmatrix}$:**
   Követjük az elemek útját, amíg vissza nem érünk a kiinduló elemhez:
   - $1 \mapsto 3 \mapsto 4 \mapsto 2 \mapsto 1$ $\longrightarrow$ $(1\,3\,4\,2)$ ($4$-ciklus)
   - A legkisebb még nem szereplő elem az $5$: $5 \mapsto 8 \mapsto 6 \mapsto 5$ $\longrightarrow$ $(5\,8\,6)$ ($3$-ciklus)
   - A $7$ fixpont ($7 \mapsto 7$), az $1$-ciklusokat nem írjuk ki.
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,3\,4\,2)(5\,8\,6)}$.
   - **Előjel:** $\operatorname{sgn}(\sigma_1) = (-1)^{4-1} \cdot (-1)^{3-1} = (-1)^3 \cdot (-1)^2 = (-1) \cdot 1 = \mathbf{-1}$ (**páratlan**, összhangban a 8. feladatban számolt $7$ inverzióval).

2. **$\sigma_2 = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 8 & 2 & 4 & 6 & 1 & 3 & 5 & 7 \end{pmatrix}$:**
   - $1 \mapsto 8 \mapsto 7 \mapsto 5 \mapsto 1$ $\longrightarrow$ $(1\,8\,7\,5)$ ($4$-ciklus)
   - $2 \mapsto 2$ (fixpont)
   - $3 \mapsto 4 \mapsto 6 \mapsto 3$ $\longrightarrow$ $(3\,4\,6)$ ($3$-ciklus)
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,8\,7\,5)(3\,4\,6)}$.
   - **Előjel:** $\operatorname{sgn}(\sigma_2) = (-1)^{4-1} \cdot (-1)^{3-1} = (-1) \cdot 1 = \mathbf{-1}$ (**páratlan**, összhangban a $13$ inverzióval).

3. **$\sigma_3 = \begin{pmatrix} a & b & c & d & e \\ b & e & a & c & d \end{pmatrix}$:**
   - $a \mapsto b \mapsto e \mapsto d \mapsto c \mapsto a$ $\longrightarrow$ egyetlen $5$ hosszú ciklus.
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(a\,b\,e\,d\,c)}$.
   - **Előjel:** $\operatorname{sgn}(\sigma_3) = (-1)^{5-1} = (-1)^4 = \mathbf{+1}$ (**páros**, összhangban a $4$ inverzióval).

4. *(A 9. feladatbeli $(6, 5, 4, 3, 1, 2)$ permutáció: $1 \mapsto 6 \mapsto 2 \mapsto 5 \mapsto 1$ és $3 \mapsto 4 \mapsto 3$, ciklusfelbontása $\mathbf{(1\,6\,2\,5)(3\,4)}$, előjele $(-1)^{4-1}(-1)^{2-1} = (-1)(-1) = \mathbf{+1}$, páros.)*

---

### II. A megadott ciklusszorzatok felbontása és előjele

A függvénykompozíció szokásos konvenciója szerint **jobbról balra** komponálunk (vagyis $(\alpha\beta)(x) = \alpha(\beta(x))$, a jobb szélső ciklus hat először). *(Zárójelben mindenhol megadjuk a balról jobbra való olvasat eredményét is.)*

1. **$\pi_1 = (135)(24)(531)(14)$:**
   *(Okos észrevétel: $(531) = (135)^{-1}$, és mivel $(24)$ diszjunkt $(135)$-től, felcserélhető vele! Így $(135)(24)(531)(14) = (24)\underbrace{(135)(135)^{-1}}_{\mathrm{id}}(14) = (24)(14) = (124)$!)*
   Ellenőrizzük elemenként is jobbról balra követve:
   - $1 \xrightarrow{(14)} 4 \xrightarrow{(531)} 4 \xrightarrow{(24)} 2 \xrightarrow{(135)} 2$, tehát $1 \mapsto 2$.
   - $2 \xrightarrow{(14)} 2 \xrightarrow{(531)} 2 \xrightarrow{(24)} 4 \xrightarrow{(135)} 4$, tehát $2 \mapsto 4$.
   - $4 \xrightarrow{(14)} 1 \xrightarrow{(531)} 5 \xrightarrow{(24)} 5 \xrightarrow{(135)} 1$, tehát $4 \mapsto 1$.
   - $3 \xrightarrow{(14)} 3 \xrightarrow{(531)} 1 \xrightarrow{(24)} 1 \xrightarrow{(135)} 3$, tehát $3 \mapsto 3$ (fix).
   - $5 \xrightarrow{(14)} 5 \xrightarrow{(531)} 3 \xrightarrow{(24)} 3 \xrightarrow{(135)} 5$, tehát $5 \mapsto 5$ (fix).
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,2\,4)}$ *(balról jobbra komponálva: $(1\,4\,2)$)*.
   - **Előjel:** $3$-ciklus, így $\operatorname{sgn}(\pi_1) = (-1)^{3-1} = \mathbf{+1}$ (**páros**). *(A tényezők előjeléből is: $(+1)\cdot(-1)\cdot(+1)\cdot(-1) = +1$.)*

2. **$\pi_2 = (1357246)(357)(1357246)^{-1}$:**
   Ez a $(357)$ ciklus **konjugáltja** a $\tau = (1357246)$ permutációval. A 12. feladatban bizonyított tétel szerint $\tau (a_1 a_2 a_3) \tau^{-1} = (\tau(a_1)\ \tau(a_2)\ \tau(a_3))$.
   Olvassuk le $\tau = (1357246)$-ból a $3, 5, 7$ elemek képét:
   $$\tau(3) = 5, \qquad \tau(5) = 7, \qquad \tau(7) = 2.$$
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(5\,7\,2)} = \mathbf{(2\,5\,7)}$ *(balról jobbra komponálva $\tau^{-1}$ szerint: $(1\,3\,5)$)*.
   - **Előjel:** $3$-ciklus, így $\operatorname{sgn}(\pi_2) = (-1)^{3-1} = \mathbf{+1}$ (**páros**).

3. **$\pi_3 = [(12)(13)(14)]^{2026}$:**
   Először határozzuk meg a zárójelen belüli $\sigma = (12)(13)(14)$ permutáció diszjunkt ciklusfelbontását (jobbról balra):
   - $1 \xrightarrow{(14)} 4 \xrightarrow{(13)} 4 \xrightarrow{(12)} 4$, tehát $1 \mapsto 4$.
   - $4 \xrightarrow{(14)} 1 \xrightarrow{(13)} 3 \xrightarrow{(12)} 3$, tehát $4 \mapsto 3$.
   - $3 \xrightarrow{(14)} 3 \xrightarrow{(13)} 1 \xrightarrow{(12)} 2$, tehát $3 \mapsto 2$.
   - $2 \xrightarrow{(14)} 2 \xrightarrow{(13)} 2 \xrightarrow{(12)} 1$, tehát $2 \mapsto 1$.
   Így $\sigma = (1\,4\,3\,2)$, ami egy $4$ hosszúságú ciklus!
   Egy $4$-ciklus rendje $4$, vagyis $\sigma^4 = \mathrm{id}$. Osszuk el a $2026$ kitevőt $4$-gyel maradékosan:
   $$2026 = 4 \cdot 506 + 2 \implies \sigma^{2026} = (\sigma^4)^{506} \cdot \sigma^2 = \sigma^2 = (1\,4\,3\,2)^2.$$
   Egy ciklus négyzete minden elemet a ciklusban kettővel arrébb álló elembe visz ($1 \mapsto 3 \mapsto 1$ és $4 \mapsto 2 \mapsto 4$):
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,3)(2\,4)}$ *(balról jobbra komponálva $\sigma = (1\,2\,3\,4)$, amelynek négyzete szintén $(1\,3)(2\,4)$)*.
   - **Előjel:** két diszjunkt transzpozíció szorzata, így $\operatorname{sgn}(\pi_3) = (-1) \cdot (-1) = \mathbf{+1}$ (**páros**). *(Másrészt bármely permutáció páros kitevőjű hatványának előjele $(\operatorname{sgn}\sigma)^{2026} = (\pm 1)^{2026} = +1$.)*

::: elmelet
**Elméleti háttér és bizonyítás — a diszjunkt ciklusfelbontás létezése, egyértelműsége és a permutáció rendje.**

**1. Tétel (Diszjunkt ciklusfelbontás):** *Minden $\sigma \in S_n$ permutáció felírható páronként diszjunkt (közös elemet nem tartalmazó) ciklusok szorzataként, és ez a felbontás a tényezők sorrendjétől (és a cikluson belüli ciklikus eltolástól) eltekintve egyértelmű.*
*Bizonyítás:* Definiáljunk relációt az $X = \{1, 2, \dots, n\}$ halmazon: $x \sim y \iff$ létezik olyan $k \in \mathbb{Z}$, hogy $y = \sigma^k(x)$.
- Ez ekvivalenciareláció: reflexív ($k = 0$: $\sigma^0(x) = x$), szimmetrikus ($\sigma^k(x) = y \implies x = \sigma^{-k}(y)$) és tranzitív ($\sigma^k(x) = y,\ \sigma^m(y) = z \implies \sigma^{k+m}(x) = z$).
- Az ekvivalenciaosztályokat a $\sigma$ **pályáinak** (orbitjainak) nevezzük, amelyek partíciót alkotnak $X$-en.
- Ha egy $x$ elem pályája $m$ elemű, akkor $x, \sigma(x), \sigma^2(x), \dots, \sigma^{m-1}(x)$ páronként különbözők, és $\sigma^m(x) = x$. Tehát $\sigma$ ezen a pályán pontosan az $(x\ \sigma(x)\ \dots\ \sigma^{m-1}(x))$ $m$-ciklus szerint hat.
- Mivel a különböző pályák diszjunktak, a hozzájuk tartozó ciklusok is diszjunktak, felcserélhetők (kommutálnak), és szorzatuk minden elemen ugyanúgy hat, mint $\sigma$. Az egyértelműség abból következik, hogy bármely diszjunkt ciklusfelbontásban az egyes ciklusok tartói szükségszerűen a $\sigma$ pályái. $\blacksquare$

**2. Tétel (Permutáció rendje és hatványozása):** *Ha $\sigma = c_1 c_2 \cdots c_r$ diszjunkt ciklusok szorzata, amelyek hossza $k_1, k_2, \dots, k_r$, akkor:*
1. $\sigma^m = c_1^m c_2^m \cdots c_r^m$ minden $m \in \mathbb{Z}$-re (mert a diszjunkt ciklusok kommutálnak);
2. $\sigma$ rendje (a legkisebb $m \ge 1$, amelyre $\sigma^m = \mathrm{id}$) a ciklushosszak legkisebb közös többszöröse: $o(\sigma) = \operatorname{lkkt}(k_1, k_2, \dots, k_r)$.
:::

---

## 11. feladat

Igazoljuk, hogy $(x_1 \dots x_k) = (x_1 x_2)(x_2 x_3) \dots (x_{k-2} x_{k-1})(x_{k-1} x_k)$.

**Megoldás.**

A kompozíciót a szokásos függvénykompozíciós konvenció szerint **jobbról balra** értelmezzük (először a jobb szélső $(x_{k-1} x_k)$ transzpozíció hat).
Jelölje $\tau_j = (x_j x_{j+1})$ a $j$-edik transzpozíciót ($j = 1, 2, \dots, k-1$). Azt kell belátnunk, hogy a
$$\Pi = \tau_1 \circ \tau_2 \circ \dots \circ \tau_{k-1} = (x_1 x_2)(x_2 x_3)\dots(x_{k-1} x_k)$$
szorzat minden elemen pontosan úgy hat, mint a $\sigma = (x_1 x_2 \dots x_k)$ ciklus.

**1. bizonyítás (az elemek útjának közvetlen nyomon követésével):**
Vizsgáljuk meg, hová képezi a jobb oldali $\Pi$ szorzat a halmaz elemeit:
- **1. eset: $y \notin \{x_1, x_2, \dots, x_k\}$.**
  Mivel $y$ egyik $\tau_j = (x_j x_{j+1})$ transzpozícióban sem szerepel, mindegyik $\tau_j$ fixen hagyja $y$-t, így $\Pi(y) = y = \sigma(y)$.
- **2. eset: $y = x_i$, ahol $1 \le i \le k - 1$.**
  Haladjunk végig a $\tau_{k-1}, \tau_{k-2}, \dots, \tau_1$ transzpozíciókon jobbról balra:
  1. Az elsőként ható $\tau_{k-1}, \tau_{k-2}, \dots, \tau_{i+1}$ transzpozíciók csak az $\{x_{i+1}, x_{i+2}, \dots, x_k\}$ halmaz elemeit cserélgetik, így $x_i$-t érintetlenül (fixen) hagyják.
  2. A soron következő $\tau_i = (x_i x_{i+1})$ transzpozíció az $x_i$ elemet **$x_{i+1}$-be viszi**.
  3. A még hátralévő $\tau_{i-1}, \tau_{i-2}, \dots, \tau_1$ transzpozíciók csak az $\{x_1, x_2, \dots, x_i\}$ halmaz elemeit mozgatják, amelyek között $x_{i+1}$ már nem szerepel! Így ezek $x_{i+1}$-et már fixen hagyják.
  Végeredményben tehát $\Pi(x_i) = x_{i+1} = \sigma(x_i)$ minden $1 \le i \le k - 1$-re.
- **3. eset: $y = x_k$.**
  Az elsőként ható $\tau_{k-1} = (x_{k-1} x_k)$ az $x_k$-t $x_{k-1}$-be viszi. Ezután $\tau_{k-2} = (x_{k-2} x_{k-1})$ ezt továbbviszi $x_{k-2}$-be, majd $\tau_{k-3}$ továbbviszi $x_{k-3}$-ba, és így tovább, egészen $\tau_1 = (x_1 x_2)$-ig, amely az $x_2$-t $x_1$-be viszi:
  $$x_k \xrightarrow{\tau_{k-1}} x_{k-1} \xrightarrow{\tau_{k-2}} x_{k-2} \xrightarrow{\tau_{k-3}} \dots \xrightarrow{\tau_2} x_2 \xrightarrow{\tau_1} x_1.$$
  Tehát $\Pi(x_k) = x_1 = \sigma(x_k)$.

Mivel $\Pi$ és $\sigma$ a halmaz minden elemén ugyanazt az értéket veszi fel, a két permutáció megegyezik. $\blacksquare$

**2. bizonyítás ($k$ szerinti teljes indukcióval):**
- *Alapeset ($k = 2$):* $(x_1 x_2) = (x_1 x_2)$, triviálisan igaz.
- *Indukciós lépés ($k - 1 \to k$):* Tegyük fel, hogy $(x_1 \dots x_{k-1}) = (x_1 x_2)\dots(x_{k-2} x_{k-1})$. Ekkor a jobb oldal:
  $$\big((x_1 x_2)\dots(x_{k-2} x_{k-1})\big)(x_{k-1} x_k) = (x_1 \dots x_{k-1})(x_{k-1} x_k).$$
  Ennek a két ciklusnak a szorzatában:
  - ha $1 \le i \le k - 2$, akkor $x_i \xrightarrow{(x_{k-1} x_k)} x_i \xrightarrow{(x_1 \dots x_{k-1})} x_{i+1}$;
  - $x_{k-1} \xrightarrow{(x_{k-1} x_k)} x_k \xrightarrow{(x_1 \dots x_{k-1})} x_k$ (mert $x_k$ nincs benne az első $(k-1)$-ciklusban);
  - $x_k \xrightarrow{(x_{k-1} x_k)} x_{k-1} \xrightarrow{(x_1 \dots x_{k-1})} x_1$.
  Tehát $(x_1 \dots x_{k-1})(x_{k-1} x_k) = (x_1 \dots x_{k-1} x_k)$, amivel az indukciós lépést igazoltuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a paritástétel (transzpozíciókra bontás és az előjel jóldefiniáltsága).**

**Tétel (Paritástétel):**
1. *Minden $\sigma \in S_n$ permutáció felírható transzpozíciók szorzataként.*
2. *Bár a transzpozíciókra való felbontás nem egyértelmű, egy adott $\sigma$ permutáció bármely két transzpozíciós felbontásában a transzpozíciók számának **paritása mindig ugyanaz** (páros permutációra páros, páratlanra páratlan), és megegyezik az $I(\sigma)$ inverziószám paritásával:*
   $$\sigma = \tau_1 \tau_2 \cdots \tau_m \implies \operatorname{sgn}(\sigma) = (-1)^{I(\sigma)} = (-1)^m.$$

**Bizonyítás:**
1. *Létezés:* A 10. feladat elméleti háttere szerint minden $\sigma$ permutáció felbomlik diszjunkt ciklusok szorzatára: $\sigma = c_1 c_2 \cdots c_r$. A most bizonyított 11. feladat szerint pedig minden $k_i$ hosszú $c_i$ ciklus felbomlik $k_i - 1$ darab transzpozíció szorzatára. Így $\sigma$ felbomlik $\sum_{i=1}^r (k_i - 1)$ darab transzpozíció szorzatára. (Egy másik nevezetes felbontás egyetlen ciklusra: $(x_1 x_2 \dots x_k) = (x_1 x_k)(x_1 x_{k-1})\dots(x_1 x_2)$.)
2. *A paritás invarianciája:* Tegyük fel, hogy $\sigma = \tau_1 \tau_2 \cdots \tau_m$, ahol minden $\tau_j$ egy-egy transzpozíció. Induljunk ki az $\mathrm{id}$ identikus permutációból, amelynek inverziószáma $I(\mathrm{id}) = 0$ (páros), tehát $\operatorname{sgn}(\mathrm{id}) = (-1)^0 = +1$.
   A 9. feladat elméleti hátterében bizonyítottuk, hogy bármely $\pi$ permutációt egy $\tau$ transzpozícióval megszorozva az inverziók száma páratlan számmal változik, azaz $\operatorname{sgn}(\tau \pi) = -\operatorname{sgn}(\pi)$.
   Ezt $m$-szer egymás után alkalmazva:
   $$\operatorname{sgn}(\sigma) = \operatorname{sgn}(\tau_1 \tau_2 \cdots \tau_m \cdot \mathrm{id}) = (-1)^m \operatorname{sgn}(\mathrm{id}) = (-1)^m.$$
   Mivel a bal oldalon álló $\operatorname{sgn}(\sigma) = (-1)^{I(\sigma)}$ érték kizárólag magától a $\sigma$ permutációtól függ (a felbontástól nem!), az $m$ szám paritása minden lehetséges transzpozíciós felbontásban ugyanaz kell legyen: $m \equiv I(\sigma) \pmod 2$. $\blacksquare$

**Fontos következmény (az előjel multiplikativitása):** Ha $\alpha$ felbomlik $m_1$, $\beta$ pedig $m_2$ transzpozícióra, akkor $\alpha \circ \beta$ felbomlik $m_1 + m_2$ transzpozícióra, így:
$$\operatorname{sgn}(\alpha \circ \beta) = (-1)^{m_1 + m_2} = (-1)^{m_1}(-1)^{m_2} = \operatorname{sgn}(\alpha)\operatorname{sgn}(\beta),$$
vagyis a $\operatorname{sgn} \colon S_n \to \{+1, -1\}$ leképezés csoporthomomorfizmus!
:::

---

## 12. feladat

Mutassuk meg, hogy $f \circ (x_1 \dots x_k) \circ f^{-1} = (f(x_1) \dots f(x_k))$ (itt $f \in S_n$ és $(x_1 \dots x_k)$ egy tetszőleges ciklus $S_n$-ben).

**Megoldás.**

Jelölje $\sigma = (x_1 x_2 \dots x_k)$ a vizsgált $k$-ciklust, ahol az indexeket ciklikusan (modulo $k$) értelmezzük, azaz $x_{k+1} = x_1$.
Először vegyük észre, hogy mivel $f \in S_n$ bijekció (injektív), a páronként különböző $x_1, x_2, \dots, x_k$ elemek $f$ szerinti képei, $f(x_1), f(x_2), \dots, f(x_k)$ szintén páronként különböző elemek $\{1, \dots, n\}$-ben, tehát a jobb oldalon álló $\tilde{\sigma} = (f(x_1)\ f(x_2)\ \dots\ f(x_k))$ kifejezés valóban egy jóldefiniált $k$ hosszúságú ciklus.

Ahhoz, hogy belássuk a $f \circ \sigma \circ f^{-1} = \tilde{\sigma}$ egyenlőséget, megmutatjuk, hogy a két permutáció bármely $y \in \{1, 2, \dots, n\}$ elemen ugyanazt az értéket veszi fel. Két esetet különböztetünk meg:

1. **1. eset: $y \in \{f(x_1), f(x_2), \dots, f(x_k)\}$.**
   Ekkor létezik (pontosan egy) olyan $i \in \{1, 2, \dots, k\}$ index, amelyre $y = f(x_i)$.
   - *A bal oldal hatása $y$-ra:*
     Először $f^{-1}$ hat: $f^{-1}(y) = f^{-1}(f(x_i)) = x_i$.
     Másodszor $\sigma = (x_1 \dots x_k)$ hat: $\sigma(x_i) = x_{i+1}$.
     Harmadszor $f$ hat: $f(x_{i+1})$.
     Összefoglalva:
     $$(f \circ \sigma \circ f^{-1})(y) = f\big(\sigma(f^{-1}(f(x_i)))\big) = f(\sigma(x_i)) = f(x_{i+1}).$$
   - *A jobb oldal hatása $y$-ra:*
     A $\tilde{\sigma} = (f(x_1)\ \dots\ f(x_i)\ f(x_{i+1})\ \dots\ f(x_k))$ ciklus definíció szerint az $y = f(x_i)$ elemet a ciklusban utána következő $f(x_{i+1})$ elembe viszi:
     $$\tilde{\sigma}(y) = \tilde{\sigma}(f(x_i)) = f(x_{i+1}).$$
   A két oldal tehát megegyezik.

2. **2. eset: $y \notin \{f(x_1), f(x_2), \dots, f(x_k)\}$.**
   - *A bal oldal hatása $y$-ra:*
     Mivel $y$ nem eleme az $\{x_1, \dots, x_k\}$ halmaz $f$ szerinti képének, az ősképe sem lehet benne $\{x_1, \dots, x_k\}$-ban: $f^{-1}(y) \notin \{x_1, x_2, \dots, x_k\}$ (hiszen ha $f^{-1}(y) = x_i$ lenne, akkor $y = f(x_i)$ lenne).
     Mivel a $\sigma = (x_1 \dots x_k)$ ciklus minden $\{x_1, \dots, x_k\}$-n kívüli elemet fixen hagy, azért $\sigma(f^{-1}(y)) = f^{-1}(y)$.
     Így:
     $$(f \circ \sigma \circ f^{-1})(y) = f\big(\sigma(f^{-1}(y))\big) = f(f^{-1}(y)) = y.$$
   - *A jobb oldal hatása $y$-ra:*
     Mivel $y \notin \{f(x_1), \dots, f(x_k)\}$, az $y$ elem nem szerepel a $\tilde{\sigma} = (f(x_1) \dots f(x_k))$ ciklusban, tehát $\tilde{\sigma}$ is fixen hagyja:
     $$\tilde{\sigma}(y) = y.$$
   A két oldal ebben az esetben is megegyezik.

Mivel minden $y \in \{1, \dots, n\}$-re $(f \circ \sigma \circ f^{-1})(y) = \tilde{\sigma}(y)$, az azonosságot bebizonyítottuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — konjugálás és konjugáltosztályok a szimmetrikus csoportban (Cauchy tétele).**

Egy $G$ csoportban a $g \in G$ elem $f \in G$ elemmel vett **konjugáltján** az $f g f^{-1}$ elemet értjük.

**Tétel (Konjugálás és ciklustípus $S_n$-ben):** *Két permutáció, $\pi, \rho \in S_n$ pontosan akkor konjugált egymással $S_n$-ben (azaz létezik olyan $f \in S_n$, amelyre $\rho = f \pi f^{-1}$), ha a diszjunkt ciklusfelbontásukban ugyanannyi és ugyanolyan hosszúságú ciklusok szerepelnek (azaz **azonos a ciklustípusuk**).*

**Bizonyítás:**
1. *$\implies$ irány (a konjugálás megőrzi a ciklustípust):*
   Legyen $\pi = c_1 c_2 \cdots c_r$ a $\pi$ diszjunkt ciklusfelbontása (az 1 hosszúságú fixpont-ciklusokat is ideértve). Ekkor a szomszédos tényezők közé $f^{-1} f = \mathrm{id}$-t beszúrva:
   $$f \pi f^{-1} = f (c_1 c_2 \cdots c_r) f^{-1} = (f c_1 f^{-1})(f c_2 f^{-1}) \cdots (f c_r f^{-1}).$$
   A 12. feladat szerint ha $c_i = (x_{i,1} \dots x_{i,k_i})$, akkor $f c_i f^{-1} = (f(x_{i,1}) \dots f(x_{i,k_i}))$, ami egy ugyanolyan $k_i$ hosszúságú ciklus. Mivel $f$ bijekció, diszjunkt ciklusok képei is diszjunktak maradnak! Tehát $\rho = f \pi f^{-1}$ diszjunkt ciklusfelbontása pontosan ugyanolyan hosszúságú ciklusokból áll, mint $\pi$-é.
2. *$\impliedby$ irány (azonos ciklustípusú permutációk konjugáltak):*
   Tegyük fel, hogy $\pi$-nek és $\rho$-nak azonos a ciklustípusa. Írjuk fel mindkettő diszjunkt ciklusfelbontását (a fixpontokat is $1$-ciklusként kiírva) úgy, hogy a ciklusok hossz szerint növekvő sorrendben egymás alatt álljanak:
   $$\pi = (a_1 \dots a_{k_1})(a_{k_1+1} \dots a_{k_1+k_2}) \cdots (\dots a_n),$$
   $$\rho = (b_1 \dots b_{k_1})(b_{k_1+1} \dots b_{k_1+k_2}) \cdots (\dots b_n).$$
   Definiáljuk az $f \in S_n$ permutációt úgy, hogy minden pozíción a felső sor elemét az alatta álló elembe vigye: $f(a_j) = b_j$ ($j = 1, \dots, n$). Mivel mindkét sorban $\{1, \dots, n\}$ összes eleme pontosan egyszer szerepel, $f$ bijekció, és a 12. feladat szerint $f \pi f^{-1} = \rho$. $\blacksquare$
:::

---

## 13. feladat

Adott a $\pi = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 4 & 1 & 3 \end{pmatrix}$ permutáció. Írjuk fel a hozzá tartozó $P_\pi$ permutációs mátrixot (amelynek az $i$-edik sorában a $\pi(i)$-edik oszlopban áll 1-es, máshol 0), majd számítsuk ki a determinánsát. Hogyan kapcsolódik a kapott determináns a permutáció inverziószámához?

**Megoldás.**

### 1. A $P_\pi$ permutációs mátrix felírása

A definíció szerint a $P_\pi$ mátrix $(i, j)$-edik eleme $1$, ha $j = \pi(i)$, és $0$, ha $j \neq \pi(i)$:
- Az 1. sorban a $\pi(1) = 2$. oszlopban áll $1$-es: $(0, 1, 0, 0)$.
- A 2. sorban a $\pi(2) = 4$. oszlopban áll $1$-es: $(0, 0, 0, 1)$.
- A 3. sorban a $\pi(3) = 1$. oszlopban áll $1$-es: $(1, 0, 0, 0)$.
- A 4. sorban a $\pi(4) = 3$. oszlopban áll $1$-es: $(0, 0, 1, 0)$.

Így a permutációs mátrix (amely éppen az 1. feladat (e) részében szereplő mátrix):
$$P_\pi = \begin{pmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{pmatrix}.$$

### 2. A determináns kiszámítása és az inverziószám

- **A $\pi = (2, 4, 1, 3)$ permutáció inverziói:**
  - A $2$ után kisebb: $1$ ($1$ db: $(2,1)$)
  - A $4$ után kisebbek: $1, 3$ ($2$ db: $(4,1)$ és $(4,3)$)
  - Az $1$ és $3$ után nincs kisebb ($0$ db).
  Az inverziók száma tehát **$I(\pi) = 1 + 2 = 3$** (páratlan), így $\operatorname{sgn}(\pi) = (-1)^3 = -1$.
  *(Ciklusfelbontással is: $1 \mapsto 2 \mapsto 4 \mapsto 3 \mapsto 1$, vagyis $\pi = (1\,2\,4\,3)$ egyetlen $4$-ciklus, előjele $(-1)^{4-1} = -1$.)*

- **A $P_\pi$ mátrix determinánsa a Leibniz-definíció alapján:**
  $$\det P_\pi = \sum_{\sigma \in S_4} \operatorname{sgn}(\sigma)\, (P_\pi)_{1\sigma(1)} (P_\pi)_{2\sigma(2)} (P_\pi)_{3\sigma(3)} (P_\pi)_{4\sigma(4)}.$$
  Mivel a $P_\pi$ mátrix $i$-edik sorában kizárólag a $\pi(i)$-edik oszlopban áll $1$-es (minden más helyen $0$), a $(P_\pi)_{1\sigma(1)} \cdots (P_\pi)_{4\sigma(4)}$ szorzat pontosan akkor nem nulla, ha minden $i \in \{1, 2, 3, 4\}$-re $\sigma(i) = \pi(i)$, vagyis ha **$\sigma = \pi$**!
  Ezért a $4! = 24$ tagú összegben $23$ tag értéke $0$, és az egyetlen megmaradó ($\sigma = \pi$) tag értéke:
  $$\det P_\pi = \operatorname{sgn}(\pi) \cdot 1 \cdot 1 \cdot 1 \cdot 1 = \operatorname{sgn}(\pi) = (-1)^{I(\pi)} = (-1)^3 = \mathbf{-1}.$$

### 3. Az általános kapcsolat

Tetszőleges $\pi \in S_n$ permutációhoz tartozó $P_\pi$ permutációs mátrix determinánsa megegyezik a permutáció előjelével, azaz $(-1)$-nek az inverziószámodik hatványával:
$$\mathbf{\det P_\pi = \operatorname{sgn}(\pi) = (-1)^{I(\pi)}} = \begin{cases} +1, & \text{ha } I(\pi) \text{ páros ($\pi$ páros permutáció)}, \\ -1, & \text{ha } I(\pi) \text{ páratlan ($\pi$ páratlan permutáció)}. \end{cases}$$

::: elmelet
**Elméleti háttér és bizonyítás — permutációs mátrixok algebrája (szorzás, inverz, ortogonalitás).**

Legyen $(P_\pi)_{ij} = \delta_{j, \pi(i)}$ (ahol $\delta_{uv}$ a Kronecker-delta: $1$, ha $u = v$, és $0$, ha $u \neq v$).

**Tétel:** *Tetszőleges $\pi, \sigma \in S_n$ permutációkra:*
1. **Szorzás:** $P_\pi P_\sigma = P_{\sigma \circ \pi}$;
2. **Egységmátrix:** $P_{\mathrm{id}} = I_n$;
3. **Inverz és ortogonalitás:** $P_\pi$ ortogonális mátrix, és $P_\pi^{-1} = P_{\pi^{-1}} = P_\pi^T$;
4. **Determináns:** $\det P_\pi = \operatorname{sgn}(\pi) = (-1)^{I(\pi)}$.

**Bizonyítás:**
1. *Szorzás:* A mátrixszorzás definíciója szerint a $P_\pi P_\sigma$ szorzatmátrix $(i, j)$-edik eleme:
   $$(P_\pi P_\sigma)_{ij} = \sum_{k=1}^n (P_\pi)_{ik} (P_\sigma)_{kj} = \sum_{k=1}^n \delta_{k, \pi(i)} \delta_{j, \sigma(k)}.$$
   A szummában az első tényező csak a $k = \pi(i)$ indexre nem nulla (ott $1$), így az összeg egyetlen tagra redukálódik:
   $$(P_\pi P_\sigma)_{ij} = \delta_{j, \sigma(\pi(i))} = \delta_{j, (\sigma \circ \pi)(i)} = (P_{\sigma \circ \pi})_{ij}.$$
2. *Inverz és transzponált:* Az 1. pontból $P_\pi P_{\pi^{-1}} = P_{\pi^{-1} \circ \pi} = P_{\mathrm{id}} = I_n$, tehát $P_\pi^{-1} = P_{\pi^{-1}}$. Másrészt a transzponált $(i, j)$-edik eleme:
   $$(P_\pi^T)_{ij} = (P_\pi)_{ji} = \delta_{i, \pi(j)} = \delta_{\pi^{-1}(i), j} = (P_{\pi^{-1}})_{ij},$$
   hiszen $i = \pi(j) \iff j = \pi^{-1}(i)$. Tehát $P_\pi^T = P_{\pi^{-1}} = P_\pi^{-1}$, vagyis $P_\pi P_\pi^T = I_n$ ($P_\pi$ ortogonális!).
3. *Determináns sorcserékkel:* A $P_\pi$ mátrixot az $I_n$ egységmátrixból úgy kapjuk, hogy a sorait a $\pi$ permutáció szerint rendezzük át. Ha $\pi = \tau_1 \cdots \tau_m$ transzpozíciók szorzata, akkor $P_\pi$ pontosan $m$ darab sorcserével áll elő $I_n$-ből, így $\det P_\pi = (-1)^m \det I_n = (-1)^m = \operatorname{sgn}(\pi) = (-1)^{I(\pi)}$. $\blacksquare$
:::

# Algebra és számelmélet – 8. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Jelölések:** Az $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ mátrix $a_{ij}$ eleméhez tartozó **aldetermináns** $M_{ij}$ (az $i$-edik sor és a $j$-edik oszlop elhagyásával kapott $(n-1) \times (n-1)$-es determináns), az **előjeles aldetermináns (kofaktor)** pedig $A^*_{ij} = (-1)^{i+j}M_{ij}$. Az $n \times n$-es egységmátrixot $I$ (vagy $I_n$, a jegyzetben néhol $E$) jelöli.
- **Elemi sorműveletek és a determináns:**
  1. Két sor (vagy két oszlop) felcserélése a determináns előjelét megváltoztatja ($\det \mapsto -\det$).
  2. Egy sor (vagy oszlop) $c$-vel való megszorzása a determinánst $c$-szeresére változtatja ($\det \mapsto c \cdot \det$).
  3. Egy sorhoz (vagy oszlophoz) egy másik sor (oszlop) többszörösét hozzáadva a determináns nem változik.
- **Determinánsok szorzástétele (Cauchy–Binet):** $\det(AB) = \det A \cdot \det B$. Következmények: $\det(A^k) = (\det A)^k$, invertálható $A$ esetén $\det(A^{-1}) = \frac{1}{\det A}$, továbbá $\det(A^T) = \det A$.
- **Kifejtési és ferde kifejtési tétel (Laplace):** Tetszőleges $i, k \in \{1, \dots, n\}$ sorindexekre:
  $$\sum_{j=1}^n a_{ij} A^*_{kj} = \delta_{ik} \det A = \begin{cases} \det A, & \text{ha } i = k \text{ (kifejtési tétel)}, \\ 0, & \text{ha } i \neq k \text{ (ferde kifejtési tétel)}. \end{cases}$$
- **Adjungált mátrix és az inverz képlete:** Az **adjungált mátrix** az előjeles aldeterminánsok mátrixának **transzponáltja**, azaz $(\operatorname{adj} A)_{ij} = A^*_{ji} = (-1)^{i+j} M_{ji}$. Ha $\det A \neq 0$, akkor $A$ invertálható, és:
  $$A^{-1} = \frac{1}{\det A} \operatorname{adj} A, \qquad \text{azaz} \qquad (A^{-1})_{ij} = \frac{A^*_{ji}}{\det A} = \frac{(-1)^{i+j} M_{ji}}{\det A}.$$
- **Cramer-szabály:** Ha az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszerben $A \in \mathbb{R}^{n \times n}$ és $\det A \neq 0$, akkor a rendszernek pontosan egy megoldása van, és az $i$-edik ismeretlen:
  $$x_i = \frac{\det A_i}{\det A} \qquad (i = 1, 2, \dots, n),$$
  ahol $A_i$ az $A$ mátrixból az $i$-edik oszlopnak a jobb oldali $\mathbf{b}$ vektorra történő kicserélésével kapott mátrix.

---

## 1. feladat

Az $((a_{ij}))$ négyszer négyes mátrix determinánsának kiszámításakor mi lesz az alábbi tagok előjele: $a_{14}a_{23}a_{32}a_{41}$, $a_{12}a_{21}a_{34}a_{43}$, $a_{23}a_{41}a_{12}a_{34}$?

**Megoldás.**

A determináns Leibniz-féle definíciója szerint egy $4 \times 4$-es mátrix determinánsa $4! = 24$ tag előjeles összege:
$$\det A = \sum_{\pi \in S_4} \operatorname{sgn}(\pi)\, a_{1\pi(1)} a_{2\pi(2)} a_{3\pi(3)} a_{4\pi(4)}.$$
Egy szorzat előjelének meghatározásához a tényezőket először a **sorindexek (első indexek) szerint növekvő ($1, 2, 3, 4$) sorrendbe** rendezzük. Ekkor az **oszlopindexek (második indexek)** kijelölnek egy $\pi = (\pi(1), \pi(2), \pi(3), \pi(4)) \in S_4$ permutációt, és a tag előjele $\operatorname{sgn}(\pi) = (-1)^{I(\pi)}$, ahol $I(\pi)$ az inverziók száma.

1. **Első tag: $a_{14}a_{23}a_{32}a_{41}$**
   - A sorindexek ($1, 2, 3, 4$) már növekvő sorrendben állnak.
   - Az oszlopindexek permutációja: $\pi_1 = (4, 3, 2, 1)$.
   - *Inverziók számolása:* Ez a $4$ elemű „hátulról előre” permutáció, amelyben minden számpár inverziót alkot: $(4,3), (4,2), (4,1), (3,2), (3,1), (2,1)$, így $I(\pi_1) = 3 + 2 + 1 + 0 = \binom{4}{2} = 6$.
   - *Ciklusfelbontással:* $\pi_1 = (1\,4)(2\,3)$, két diszjunkt transzpozíció szorzata.
   - **Előjel:** $\operatorname{sgn}(\pi_1) = (-1)^6 = \mathbf{+}$ (pozitív).

2. **Második tag: $a_{12}a_{21}a_{34}a_{43}$**
   - A sorindexek ($1, 2, 3, 4$) már növekvő sorrendben állnak.
   - Az oszlopindexek permutációja: $\pi_2 = (2, 1, 4, 3)$.
   - *Inverziók számolása:* A $2$ után kisebb az $1$ ($1$ db), az $1$ után nincs kisebb ($0$ db), a $4$ után kisebb a $3$ ($1$ db), a $3$ után nincs kisebb ($0$ db). Az inverziók: $(2,1)$ és $(4,3)$, tehát $I(\pi_2) = 1 + 0 + 1 + 0 = 2$.
   - *Ciklusfelbontással:* $\pi_2 = (1\,2)(3\,4)$, két diszjunkt transzpozíció szorzata.
   - **Előjel:** $\operatorname{sgn}(\pi_2) = (-1)^2 = \mathbf{+}$ (pozitív).

3. **Harmadik tag: $a_{23}a_{41}a_{12}a_{34}$**
   - *1. lépés (rendezés sorindex szerint):* Mivel a valós (vagy komplex) számok szorzása kommutatív, a tényezők sorrendje a szorzat értékét nem befolyásolja. Rendezzük a tényezőket a sorindexek szerint növekvő sorrendbe:
     $$a_{23}a_{41}a_{12}a_{34} = a_{12}a_{23}a_{34}a_{41}.$$
   - *2. lépés (oszlopindexek permutációja):* $\pi_3 = (2, 3, 4, 1)$.
   - *Inverziók számolása:* A $2$, a $3$ és a $4$ is megelőzi a végén álló $1$-est, így az inverziók: $(2,1)$, $(3,1)$ és $(4,1)$, összesen $I(\pi_3) = 1 + 1 + 1 + 0 = 3$.
   - *Ciklusfelbontással:* $1 \mapsto 2 \mapsto 3 \mapsto 4 \mapsto 1$, azaz $\pi_3 = (1\,2\,3\,4)$ egyetlen $4$-ciklus, amely $4 - 1 = 3$ transzpozícióra bomlik.
   - **Előjel:** $\operatorname{sgn}(\pi_3) = (-1)^3 = \mathbf{-}$ (negatív).

::: elmelet
**Elméleti háttér és bizonyítás — a Leibniz-definíció szimmetrikus alakja.**

**Tétel:** *Ha a determináns egy tagjának tényezőit tetszőleges sorrendben, $a_{\sigma(1)\tau(1)} a_{\sigma(2)\tau(2)} \cdots a_{\sigma(n)\tau(n)}$ alakban írjuk fel (ahol $\sigma \in S_n$ a sorindexek, $\tau \in S_n$ az oszlopindexek permutációja), akkor ennek a tagnak az előjele a determinánsban:*
$$\operatorname{sgn}(\sigma) \cdot \operatorname{sgn}(\tau) = (-1)^{I(\sigma) + I(\tau)}.$$

**Bizonyítás:**
Rendezzük át a szorzat tényezőit úgy, hogy a sorindexek az $1, 2, \dots, n$ természetes sorrendben álljanak! Ha egy tényezőben a sorindex $i = \sigma(k)$, akkor $k = \sigma^{-1}(i)$, tehát ugyanezen tényező oszlopindexe $\tau(k) = \tau(\sigma^{-1}(i)) = (\tau \circ \sigma^{-1})(i)$.
Így a sorindexek szerint rendezett alak:
$$a_{\sigma(1)\tau(1)} \cdots a_{\sigma(n)\tau(n)} = a_{1, (\tau\circ\sigma^{-1})(1)} a_{2, (\tau\circ\sigma^{-1})(2)} \cdots a_{n, (\tau\circ\sigma^{-1})(n)}.$$
A Leibniz-definíció szerint ennek a tagnak az előjele:
$$\operatorname{sgn}(\tau \circ \sigma^{-1}) = \operatorname{sgn}(\tau) \cdot \operatorname{sgn}(\sigma^{-1}) = \operatorname{sgn}(\sigma) \cdot \operatorname{sgn}(\tau),$$
ahol felhasználtuk az előjel multiplikativitását és a $\operatorname{sgn}(\sigma^{-1}) = \operatorname{sgn}(\sigma)$ azonosságot. $\blacksquare$

*(Ellenőrzés a 3. tagra, $a_{23}a_{41}a_{12}a_{34}$-re átrendezés nélkül: itt a sorindexek permutációja $\sigma = (2, 4, 1, 3)$, amelynek $I(\sigma) = 3$ inverziója van; az oszlopindexek permutációja $\tau = (3, 1, 2, 4)$, amelynek $I(\tau) = 2$ inverziója van. Az előjel $(-1)^{3+2} = (-1)^5 = -1$, pontosan ugyanaz!)*
:::

---

## 2. feladat

Az $5 \times 5$-ös $((a_{ij}))$ determináns harmadik és ötödik oszlopa egyenlő. Az $a_{15}a_{21}a_{33}a_{44}a_{52}$ tagot melyik tag ejti ki biztosan?

**Megoldás.**

**A keresett tag az $a_{13}a_{21}a_{35}a_{44}a_{52}$** (amely a determinánsban negatív előjellel szerepel, míg az eredeti tag pozitív előjelű).

**Részletes levezetés és indoklás:**

1. **Hogyan találjuk meg a kiejtő párt?**
   A megadott $T = a_{15}a_{21}a_{33}a_{44}a_{52}$ szorzatban a sorindexek már növekvő ($1, 2, 3, 4, 5$) sorrendben állnak, az oszlopindexek pedig a
   $$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 5 & 1 & 3 & 4 & 2 \end{pmatrix}$$
   permutációt alkotják.
   Mivel a mátrix **3. és 5. oszlopa egyenlő**, minden $i \in \{1, 2, 3, 4, 5\}$ sorindexre igaz, hogy $a_{i3} = a_{i5}$.
   A $T$ szorzatban az $5$-ös oszlopindex az 1. sorban ($a_{15}$), a $3$-as oszlopindex pedig a 3. sorban ($a_{33}$) szerepel. Cseréljük fel ezt a két oszlopindexet ($3 \leftrightarrow 5$), a többi sorban pedig hagyjuk változatlanul az oszlopindexeket! Így a
   $$\pi' = (3\,5) \circ \pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 3 & 1 & 5 & 4 & 2 \end{pmatrix}$$
   permutációhoz tartozó
   $$T' = a_{13}a_{21}a_{35}a_{44}a_{52}$$
   szorzatot kapjuk.

2. **Miért egyenlő a két szorzat értéke?**
   A 3. és 5. oszlop egyenlősége miatt az 1. sorban $a_{13} = a_{15}$, a 3. sorban pedig $a_{35} = a_{33}$. A másik három tényező ($a_{21}, a_{44}, a_{52}$) mindkét szorzatban szó szerint ugyanaz. Ezért:
   $$T' = a_{13}a_{21}a_{35}a_{44}a_{52} = a_{15}a_{21}a_{33}a_{44}a_{52} = T.$$

3. **Miért ellentétes a két tag előjele a determinánsban?**
   Mivel $\pi'$ a $\pi$ permutációból egyetlen elemcserével (a $(3\,5)$ transzpozícióval) keletkezik, a paritástétel szerint előjelük biztosan ellentétes: $\operatorname{sgn}(\pi') = -\operatorname{sgn}(\pi)$.
   Számoljuk ki konkrétan is az inverziókat:
   - $\pi = (5, 1, 3, 4, 2)$ inverziói: $(5,1), (5,3), (5,4), (5,2), (3,2), (4,2)$ $\longrightarrow$ $I(\pi) = 4 + 0 + 1 + 1 + 0 = 6$ (páros, előjele **$+1$**).
   - $\pi' = (3, 1, 5, 4, 2)$ inverziói: $(3,1), (3,2), (5,4), (5,2), (4,2)$ $\longrightarrow$ $I(\pi') = 2 + 0 + 2 + 1 + 0 = 5$ (páratlan, előjele **$-1$**).

   A determináns Leibniz-összegében ez a két tag tehát $+a_{15}a_{21}a_{33}a_{44}a_{52} - a_{13}a_{21}a_{35}a_{44}a_{52} = 0$ alakban szerepel, és biztosan kiejti egymást.

::: elmelet
**Elméleti háttér és bizonyítás — a determináns alternáló tulajdonsága a Leibniz-definícióból.**

**Tétel:** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix két oszlopa (vagy két sora) megegyezik, akkor $\det A = 0$.*

**Bizonyítás (involúciós párba állítással):**
Tegyük fel, hogy az $A$ mátrix $p$-edik és $q$-adik oszlopa egyenlő ($1 \le p < q \le n$), azaz minden $i \in \{1, \dots, n\}$-re $a_{ip} = a_{iq}$.
Legyen $\tau = (p\,q) \in S_n$ a $p$-t és $q$-t felcserélő transzpozíció.
Tekintsük a $\Phi \colon S_n \to S_n$, $\Phi(\pi) = \tau \circ \pi$ leképezést:
1. $\Phi$ önmagának inverze (involúció), mert $\Phi(\Phi(\pi)) = \tau \circ (\tau \circ \pi) = \tau^2 \circ \pi = \pi$.
2. $\Phi$-nek nincs fixpontja ($\tau \circ \pi \neq \pi$ minden $\pi$-re).
3. Mivel $\tau$ transzpozíció, $\operatorname{sgn}(\tau \circ \pi) = -\operatorname{sgn}(\pi)$.

Ezért az $S_n$ csoport $n!$ eleme $\frac{n!}{2}$ darab kételemű $\{\pi, \tau \circ \pi\}$ párra bomlik, ahol minden párban az egyik permutáció páros ($A_n$-beli), a másik páratlan!
Bármely $\{\pi, \pi'\}$ párra (ahol $\pi' = \tau \circ \pi$), ha $r = \pi^{-1}(p)$ és $s = \pi^{-1}(q)$, akkor $\pi'(r) = q$, $\pi'(s) = p$, minden más $i \neq r, s$ indexre pedig $\pi'(i) = \pi(i)$.
Mivel $a_{rp} = a_{rq}$ és $a_{sq} = a_{sp}$, a két permutációhoz tartozó szorzat egyenlő, az előjelük viszont ellentétes:
$$\operatorname{sgn}(\pi) \prod_{i=1}^n a_{i\pi(i)} + \operatorname{sgn}(\pi') \prod_{i=1}^n a_{i\pi'(i)} = \operatorname{sgn}(\pi) \left( \prod_{i=1}^n a_{i\pi(i)} - \prod_{i=1}^n a_{i\pi(i)} \right) = 0.$$
Mivel az $n!$ tag páronként $0$-t ad összegül, a teljes összeg is $\det A = 0$. $\blacksquare$
:::

---

## 3. feladat

Egy $n \times n$-es $A$ mátrix determinánsa 5. Mennyi lesz annak a mátrixnak a determinánsa, amelyet úgy kapunk, hogy az $A$ mátrix első két sorát felcseréljük, majd egy harmadik sorát megszorozzuk 3-mal?

**Megoldás.**

**Az új mátrix determinánsa $-15$.**

**Részletes levezetés:**
Követjük a két elemi sorművelet hatását lépésről lépésre (a feladat megfogalmazása $n \ge 3$-at feltételez):
1. **1. lépés (az első két sor felcserélése, $S_1 \leftrightarrow S_2$):**
   Jelölje a kapott mátrixot $A_1$. Két sor felcserélése a determináns előjelét az ellentettjére változtatja:
   $$\det A_1 = -\det A = -5.$$
2. **2. lépés (egy harmadik sor megszorzása $3$-mal, $S_k \leftarrow 3S_k$):**
   Jelölje a kapott mátrixot $A_2$. A determináns soronkénti homogenitása miatt egyetlen sor $3$-mal való megszorzása a determináns értékét $3$-szorosára változtatja (teljesen mindegy, hogy melyik sort szorozzuk meg $3$-mal!):
   $$\det A_2 = 3 \cdot \det A_1 = 3 \cdot (-5) = \mathbf{-15}.$$

::: elmelet
**Elméleti háttér és bizonyítás — elemi sorműveletek és elemi mátrixok.**

Minden elemi sorművelet felírható úgy, hogy az $A$ mátrixot **balról megszorozzuk egy megfelelő $E$ elemi mátrixszal** (amelyet az $I_n$ egységmátrixból kapunk ugyanazzal az elemi sorművelettel):

| Elemi sorművelet | Elemi mátrix ($E$) | $\det E$ | Hatás: $\det(EA) = \det E \cdot \det A$ |
|:--|:--|:--:|:--|
| $i$-edik és $j$-edik sor cseréje ($S_i \leftrightarrow S_j$) | $P_{ij}$ (transzpozíciós permutációmátrix) | $-1$ | $\det(P_{ij} A) = -\det A$ |
| $i$-edik sor szorzása $c$-vel ($S_i \leftarrow cS_i$) | $D_i(c) = \operatorname{diag}(1,\dots,c,\dots,1)$ | $c$ | $\det(D_i(c) A) = c \cdot \det A$ |
| $j$-edik sor $c$-szeresének hozzáadása az $i$-edikhez ($S_i \leftarrow S_i + cS_j$, $i \neq j$) | $T_{ij}(c) = I_n + c E_{ij}$ (háromszögmátrix, főátlóján $1$-esek) | $1$ | $\det(T_{ij}(c) A) = \det A$ |

**Bizonyítás a Leibniz-definícióból arra, hogy $\det(EA) = \det E \cdot \det A$ bármely elemi mátrixra:**
1. *Sorcsere ($E = P_{ij}$):* Ha az $A$ mátrixban az $i$-edik és $j$-edik sort felcseréljük ($A'$), akkor a Leibniz-összeg minden $a'_{1\sigma(1)}\cdots a'_{n\sigma(n)}$ tagja megegyezik az $a_{1\tilde{\sigma}(1)}\cdots a_{n\tilde{\sigma}(n)}$ taggal, ahol $\tilde{\sigma} = \sigma \circ (i\,j)$. Mivel a $(i\,j)$ transzpozícióval való szorzás minden permutáció előjelét megfordítja ($\operatorname{sgn}(\tilde{\sigma}) = -\operatorname{sgn}(\sigma)$), az összeg minden tagja előjelet vált, így $\det(P_{ij}A) = -\det A = \det P_{ij} \cdot \det A$.
2. *Sor szorzása $c$-vel ($E = D_i(c)$):* Minden Leibniz-tagban pontosan egy elem szerepel az $i$-edik sorból ($c \cdot a_{i\sigma(i)}$), így $c$ minden tagból kiemelhető: $\det(D_i(c)A) = c \det A = \det D_i(c) \cdot \det A$.
3. *Másik sor $c$-szeresének hozzáadása ($E = T_{ij}(c)$):* Az $i$-edik sorban való additivitás és homogenitás miatt a determináns felbomlik az eredeti $\det A$-ra és egy olyan mátrix determinánsának $c$-szeresére, amelyben az $i$-edik és a $j$-edik sor egyaránt $S_j$; ez utóbbi a 2. feladat elméleti háttere szerint $0$. $\blacksquare$
:::

---

## 4. feladat

Legyenek $A$ és $B$ olyan $4 \times 4$-es mátrixok, amelyekre $\det A = 2$ és $\det B = 3$. Számítsuk ki az $A^T B^{-1} A^2$ mátrix determinánsát.

**Megoldás.**

**A determináns értéke $\dfrac{8}{3}$.**

**Részletes levezetés:**
Először is, mivel $\det B = 3 \neq 0$, a $B$ mátrix invertálható, tehát $B^{-1}$ létezik.
Alkalmazzuk a determinánsok szorzástételét ($\det(XY) = \det X \cdot \det Y$), amely tetszőleges számú négyzetes mátrix szorzatára kiterjeszthető:
$$\det\big(A^T B^{-1} A^2\big) = \det(A^T) \cdot \det(B^{-1}) \cdot \det(A^2).$$
Használjuk fel az egyes tényezők determinánsára vonatkozó azonosságokat:
1. **Transzponált determinánsa:** $\det(A^T) = \det A = 2$.
2. **Inverz mátrix determinánsa:** $\det(B^{-1}) = \frac{1}{\det B} = \frac{1}{3}$.
3. **Hatványmátrix determinánsa:** $\det(A^2) = \det(A \cdot A) = (\det A)^2 = 2^2 = 4$.

Ezeket összegezve:
$$\det\big(A^T B^{-1} A^2\big) = 2 \cdot \frac{1}{3} \cdot 4 = \mathbf{\frac{8}{3}}.$$
*(Érdemes megfigyelni, hogy a mátrixok $4 \times 4$-es méretére nincs szükség a számolásnál, mert a szorzástételben nincs méretfüggő kitevő — ellentétben a skalárral való $\det(cA) = c^4 \det A$ szorzással!)*

::: elmelet
**Elméleti háttér és bizonyítás — a determinánsok szorzástétele ($\det(AB) = \det A \cdot \det B$) és következményei.**

**Tétel (Determinánsok szorzástétele):** *Tetszőleges $A, B \in \mathbb{R}^{n \times n}$ mátrixokra:*
$$\det(AB) = \det A \cdot \det B.$$

**Bizonyítás (elemi mátrixok segítségével):**
A 3. feladat elméleti hátterében már beláttuk, hogy bármely $E$ elemi mátrixra és tetszőleges $M$ mátrixra $\det(EM) = \det E \cdot \det M$. Indukcióval bármely véges sok $E_1, \dots, E_k$ elemi mátrixra:
$$\det(E_1 E_2 \cdots E_k M) = \det E_1 \cdot \det E_2 \cdots \det E_k \cdot \det M.$$
Két esetet vizsgálunk az $A$ mátrix rangja szerint:
1. **1. eset: $A$ nem invertálható ($\operatorname{rang}(A) < n$).**
   Ekkor $\det A = 0$. Mivel a szorzatmátrix rangjára $\operatorname{rang}(AB) \le \operatorname{rang}(A) < n$, az $AB$ mátrix sem invertálható (sorai lineárisan összefüggők), tehát $\det(AB) = 0$. Így $\det(AB) = 0 = 0 \cdot \det B = \det A \cdot \det B$.
2. **2. eset: $A$ invertálható ($\operatorname{rang}(A) = n$).**
   Ekkor a Gauss–Jordan-elimináció az $A$ mátrixot az $I_n$ egységmátrixba viszi, ami azt jelenti, hogy $A$ előáll elemi mátrixok szorzataként:
   $$A = E_1 E_2 \cdots E_k.$$
   Ekkor egyrészt ($M = I_n$ választással):
   $$\det A = \det(E_1 \cdots E_k I_n) = \det E_1 \cdots \det E_k.$$
   Másrészt ($M = B$ választással):
   $$\det(AB) = \det(E_1 \cdots E_k B) = (\det E_1 \cdots \det E_k) \cdot \det B = \det A \cdot \det B. \quad \blacksquare$$

**Következmény (Az inverz mátrix determinánsa):**
Ha $A$ invertálható, akkor $A \cdot A^{-1} = I_n$. Mindkét oldal determinánsát véve a szorzástétel szerint:
$$\det A \cdot \det(A^{-1}) = \det(A A^{-1}) = \det I_n = 1.$$
Ebből azonnal következik, hogy $\det A \neq 0$, és $\det(A^{-1}) = \frac{1}{\det A}$. $\blacksquare$
:::

---

## 5. feladat

Legyenek $A, B, C$ olyan $n \times n$-es mátrixok, melyekre $\det A = 5$, $\det B = 2$, $\det C = 4$. Mennyi lesz az $A^2 B^3 C^{-1} A^{-2}$ mátrix determinánsa?

**Megoldás.**

**A determináns értéke $2$.**

**Részletes levezetés:**
Mivel $\det A = 5 \neq 0$ és $\det C = 4 \neq 0$, az $A^{-1}$ (és így $A^{-2} = (A^{-1})^2$) valamint $C^{-1}$ mátrixok léteznek.
A determinánsok szorzástétele és hatványozási szabálya ($\det(M^k) = (\det M)^k$ minden $k \in \mathbb{Z}$-re) alapján:
$$\begin{aligned}
\det\big(A^2 B^3 C^{-1} A^{-2}\big) &= \det(A^2) \cdot \det(B^3) \cdot \det(C^{-1}) \cdot \det(A^{-2}) \\
&= (\det A)^2 \cdot (\det B)^3 \cdot (\det C)^{-1} \cdot (\det A)^{-2} \\
&= 5^2 \cdot 2^3 \cdot \frac{1}{4} \cdot \frac{1}{5^2}.
\end{aligned}$$
Mivel a determinánsok már **valós számok**, és a valós számok szorzása **kommutatív**, a $5^2 = 25$ és $\frac{1}{5^2} = \frac{1}{25}$ tényezők kiejtik egymást:
$$\det\big(A^2 B^3 C^{-1} A^{-2}\big) = 25 \cdot 8 \cdot \frac{1}{4} \cdot \frac{1}{25} = \frac{8}{4} = \mathbf{2}.$$

::: elmelet
**Elméleti háttér és bizonyítás — nemkommutativitás vs. hasonló mátrixok determinánsa.**

**1. Miért NEM szabad a mátrixszorzatban közvetlenül egyszerűsíteni $A^2$-tel és $A^{-2}$-vel?**
A mátrixszorzás $n \ge 2$ esetén **nem kommutatív**: általában $A^2 (B^3 C^{-1}) A^{-2} \neq B^3 C^{-1}$, mert $A^2$-et nem vihetjük át a $B^3 C^{-1}$ tényező túloldalára!
*Konkrét ellenpélda:* Ha $X = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ és $Y = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$, akkor $X Y X^{-1} = \begin{pmatrix} 2 & 1 \\ -1 & 0 \end{pmatrix} \neq Y$.
A determináns viszont a mátrixok gyűrűjéből a valós számok $\mathbb{R}$ testébe képező multiplikatív függvény, és $\mathbb{R}$-ben a szorzás már kommutatív!

**2. Tétel (Hasonló mátrixok determinánsa):** *Ha $M, P \in \mathbb{R}^{n \times n}$ és $P$ invertálható, akkor a $P M P^{-1}$ mátrixot az $M$-hez **hasonló** mátrixnak nevezzük, és determinánsa megegyezik $M$ determinánsával:*
$$\det(P M P^{-1}) = \det M.$$
*Bizonyítás:* A szorzástétel és $\det(P^{-1}) = (\det P)^{-1}$ alapján:
$$\det(P M P^{-1}) = \det P \cdot \det M \cdot \det(P^{-1}) = \det P \cdot \det M \cdot \frac{1}{\det P} = \det M.$$
A feladatban szereplő $A^2 (B^3 C^{-1}) A^{-2} = P (B^3 C^{-1}) P^{-1}$ mátrix éppen a $B^3 C^{-1}$ mátrix konjugáltja (hasonló mátrixa) a $P = A^2$ mátrixszal, ezért a determinánsa megegyezik $\det(B^3 C^{-1}) = \frac{2^3}{4} = 2$-vel. $\blacksquare$
:::

---

## 6. feladat

Számítsuk ki az alábbi determináns értékét úgy, hogy a legalkalmasabb sor vagy oszlop szerint fejtjük ki.
$$\begin{vmatrix} 2 & 0 & -1 & 3 \\ 0 & 0 & 4 & 0 \\ 1 & 5 & -2 & 1 \\ 3 & 0 & 0 & -2 \end{vmatrix}$$

**Megoldás.**

**A determináns értéke $260$.**

**Részletes levezetés:**
A Laplace-féle kifejtési tétel alkalmazásakor mindig azt a sort vagy oszlopot érdemes választani, amelyikben a **legtöbb nulla** található. Vizsgáljuk meg a mátrixot:
- A **2. sorban** három nulla áll: $(0, 0, 4, 0)$, az egyetlen nem nulla elem $a_{23} = 4$.
- A **2. oszlopban** szintén három nulla áll: $(0, 0, 5, 0)^T$, az egyetlen nem nulla elem $a_{32} = 5$.

Mindkét választás egyetlen lépésben egyetlen $3 \times 3$-as determinánsra csökkenti a feladatot! Vezessük le mindkét úton:

### 1. út: Először a 2. oszlop, majd az új 2. sor szerint kifejtve
1. Fejtsük ki a $4 \times 4$-es determinánst a **2. oszlop** szerint! Az egyetlen nem nulla elem a 3. sor 2. oszlopában álló $a_{32} = 5$. Ennek előjele $(-1)^{3+2} = (-1)^5 = -1$, aldeterminánsa pedig a 3. sor és a 2. oszlop elhagyásával kapott $M_{32}$:
   $$\det A = (-1)^{3+2} \cdot 5 \cdot M_{32} = -5 \cdot \begin{vmatrix} 2 & -1 & 3 \\ 0 & 4 & 0 \\ 3 & 0 & -2 \end{vmatrix}.$$
2. A kapott $3 \times 3$-as determináns **2. sorában** $(0, 4, 0)$ áll, vagyis ismét csak egyetlen elem nem nulla: a középső ($2$. sor, $2$. oszlopbeli) $4$-es! Ennek előjele a $3 \times 3$-as mátrixban $(-1)^{2+2} = +1$:
   $$\begin{vmatrix} 2 & -1 & 3 \\ 0 & 4 & 0 \\ 3 & 0 & -2 \end{vmatrix} = (-1)^{2+2} \cdot 4 \cdot \begin{vmatrix} 2 & 3 \\ 3 & -2 \end{vmatrix} = 4 \cdot \big(2 \cdot (-2) - 3 \cdot 3\big) = 4 \cdot (-4 - 9) = 4 \cdot (-13) = -52.$$
3. Behelyettesítve:
   $$\det A = -5 \cdot (-52) = \mathbf{260}.$$

### 2. út (ellenőrzés): Először a 2. sor, majd az új 2. oszlop szerint kifejtve
1. A **2. sorban** az egyetlen nem nulla elem $a_{23} = 4$, előjele $(-1)^{2+3} = -1$:
   $$\det A = (-1)^{2+3} \cdot 4 \cdot M_{23} = -4 \cdot \begin{vmatrix} 2 & 0 & 3 \\ 1 & 5 & 1 \\ 3 & 0 & -2 \end{vmatrix}.$$
2. A $3 \times 3$-as determinánst a **2. oszlopa** szerint kifejtve (egyedül a középső $5$-ös nem nulla, előjele $(-1)^{2+2} = +1$):
   $$\det A = -4 \cdot \left( (+1) \cdot 5 \cdot \begin{vmatrix} 2 & 3 \\ 3 & -2 \end{vmatrix} \right) = -20 \cdot (-4 - 9) = -20 \cdot (-13) = \mathbf{260}. \quad \checkmark$$

::: elmelet
**Elméleti háttér és bizonyítás — a Laplace-féle kifejtési tétel és számítási bonyolultsága.**

**Tétel (Laplace-féle kifejtési tétel):** *Bármely $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ mátrixra és bármely rögzített $i \in \{1, \dots, n\}$ sorra (illetve $j \in \{1, \dots, n\}$ oszlopra):*
$$\det A = \sum_{j=1}^n (-1)^{i+j} a_{ij} M_{ij} = \sum_{i=1}^n (-1)^{i+j} a_{ij} M_{ij}.$$

**Bizonyítás (kifejtés az $i$-edik sor szerint):**
1. *Először az $i = 1$, $j = 1$ alapeset:* Ha az 1. sorban csak $a_{11} \neq 0$, azaz az 1. sor $(a_{11}, 0, \dots, 0)$, akkor a Leibniz-összegben ($\sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) a_{1\sigma(1)} \cdots a_{n\sigma(n)}$) csak azok a permutációk adnak nem nulla tagot, amelyekre $\sigma(1) = 1$. Az ilyen permutációk bijektív módon megfelelnek a $\{2, 3, \dots, n\}$ halmaz $\tilde{\sigma} \in S_{n-1}$ permutációinak, és mivel az $1$ az első helyen áll, nem vesz részt egyetlen inverzióban sem: $I(\sigma) = I(\tilde{\sigma})$, így $\operatorname{sgn}(\sigma) = \operatorname{sgn}(\tilde{\sigma})$. Ezért:
   $$\sum_{\sigma(1) = 1} \operatorname{sgn}(\sigma) a_{11} a_{2\sigma(2)}\cdots a_{n\sigma(n)} = a_{11} \sum_{\tilde{\sigma} \in S_{n-1}} \operatorname{sgn}(\tilde{\sigma}) a_{2\tilde{\sigma}(2)}\cdots a_{n\tilde{\sigma}(n)} = a_{11} M_{11}.$$
2. *Általános $(i, j)$ pozíció:* Írjuk fel az $i$-edik sort $n$ darab olyan vektor összegeként, amelyekben csak a $j$-edik koordináta $a_{ij}$, a többi $0$: $S_i = \sum_{j=1}^n (0, \dots, a_{ij}, \dots, 0)$. A determináns $i$-edik sorbeli additivitása miatt $\det A$ felbomlik ezen $n$ darab mátrix determinánsának összegére.
   A $j$-edik mátrixban vigyük fel az $i$-edik sort az 1. sorba $(i - 1)$ darab szomszédos sorcserével, majd a $j$-edik oszlopot az 1. oszlopba $(j - 1)$ darab szomszédos oszlopcserével (a többi sor és oszlop egymáshoz viszonyított sorrendje így megmarad, tehát a jobb alsó $(n-1) \times (n-1)$-es blokk pontosan az $M_{ij}$ aldetermináns mátrixa lesz!).
   Az összesen $(i - 1) + (j - 1) = i + j - 2$ darab csere a determinánst $(-1)^{i+j-2} = (-1)^{i+j}$-szeresére változtatja, az 1. pont szerint pedig az új mátrix determinánsa $a_{ij} M_{ij}$. Így a $j$-edik tag hozzájárulása $(-1)^{i+j} a_{ij} M_{ij}$. $\blacksquare$
:::

---

## 7. feladat

Írjuk fel a
$$A = \begin{pmatrix} 2 & 1 & 4 \\ 0 & 3 & 5 \\ 0 & 0 & 6 \end{pmatrix}$$
mátrix inverzében a második sor harmadik elemét a ferde kifejtési tétel alapján.

**Megoldás.**

**A keresett elem: $(A^{-1})_{23} = -\dfrac{5}{18}$.**

**Részletes levezetés:**

1. **Az inverz mátrix elemének képlete:**
   A ferde kifejtési tételből levezetett inverzképlet szerint ha $\det A \neq 0$, akkor
   $$A^{-1} = \frac{1}{\det A} \operatorname{adj} A,$$
   ahol az adjungált mátrix az előjeles aldeterminánsok mátrixának **transzponáltja**, vagyis az $(i, j)$-edik helyen a **$(j, i)$-edik** elemhez tartozó $A^*_{ji}$ előjeles aldetermináns áll:
   $$(A^{-1})_{ij} = \frac{A^*_{ji}}{\det A} = \frac{(-1)^{i+j} M_{ji}}{\det A}.$$
   A mi esetünkben a **2. sor 3. elemét** ($i = 2, j = 3$) keressük, ezért az indexek felcserélésével a **3. sor 2. eleméhez** ($a_{32}$) tartozó $A^*_{32}$ előjeles aldeterminánsra van szükségünk:
   $$(A^{-1})_{23} = \frac{A^*_{32}}{\det A}.$$

2. **A determináns ($\det A$) kiszámítása:**
   Az $A$ mátrix felső háromszögmátrix, így determinánsa a főátlóbeli elemek szorzata:
   $$\det A = 2 \cdot 3 \cdot 6 = 36 \neq 0.$$

3. **Az $A^*_{32}$ előjeles aldetermináns kiszámítása:**
   Hagyjuk el az $A$ mátrixból a **3. sort** és a **2. oszlopot**:
   $$M_{32} = \begin{vmatrix} 2 & 4 \\ 0 & 5 \end{vmatrix} = 2 \cdot 5 - 4 \cdot 0 = 10.$$
   A hozzátartozó sakktábla-előjel $(-1)^{3+2} = (-1)^5 = -1$, tehát:
   $$A^*_{32} = (-1)^{3+2} M_{32} = -10.$$

4. **A keresett elem:**
   $$(A^{-1})_{23} = \frac{A^*_{32}}{\det A} = \frac{-10}{36} = \mathbf{-\frac{5}{18}}.$$

*Ellenőrzés a teljes inverz mátrix felírásával:*
Számítsuk ki az összes előjeles aldeterminánst:
- $A^*_{11} = +\begin{vmatrix} 3 & 5 \\ 0 & 6 \end{vmatrix} = 18$, $\quad A^*_{12} = -\begin{vmatrix} 0 & 5 \\ 0 & 6 \end{vmatrix} = 0$, $\quad A^*_{13} = +\begin{vmatrix} 0 & 3 \\ 0 & 0 \end{vmatrix} = 0$,
- $A^*_{21} = -\begin{vmatrix} 1 & 4 \\ 0 & 6 \end{vmatrix} = -6$, $\quad A^*_{22} = +\begin{vmatrix} 2 & 4 \\ 0 & 6 \end{vmatrix} = 12$, $\quad A^*_{23} = -\begin{vmatrix} 2 & 1 \\ 0 & 0 \end{vmatrix} = 0$,
- $A^*_{31} = +\begin{vmatrix} 1 & 4 \\ 3 & 5 \end{vmatrix} = -7$, $\quad A^*_{32} = -\begin{vmatrix} 2 & 4 \\ 0 & 5 \end{vmatrix} = -10$, $\quad A^*_{33} = +\begin{vmatrix} 2 & 1 \\ 0 & 3 \end{vmatrix} = 6$.

Transzponálva és $36$-tal elosztva:
$$A^{-1} = \frac{1}{36} \begin{pmatrix} 18 & -6 & -7 \\ 0 & 12 & -10 \\ 0 & 0 & 6 \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{6} & -\frac{7}{36} \\ 0 & \frac{1}{3} & -\frac{5}{18} \\ 0 & 0 & \frac{1}{6} \end{pmatrix}.$$
A 2. sor 3. eleme valóban $-\frac{5}{18}$, és $A \cdot A^{-1} = I_3$. ✓

::: elmelet
**Elméleti háttér és bizonyítás — a ferde kifejtési tétel és az inverz mátrix adjungált képlete.**

**1. Tétel (Ferde kifejtési tétel):** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix $i$-edik sorának elemeit egy másik, $k$-adik ($k \neq i$) sor előjeles aldeterminánsaival szorozzuk össze és összeadjuk, az eredmény mindig $0$:*
$$\sum_{j=1}^n a_{ij} A^*_{kj} = 0 \qquad (\text{minden } i \neq k \text{ esetén}).$$
*(Ugyanez igaz oszlopokra is: $\sum_{i=1}^n a_{ij} A^*_{i\ell} = 0$ minden $j \neq \ell$ esetén.)*

**Bizonyítás:**
Készítsünk egy új $B \in \mathbb{R}^{n \times n}$ segédmátrixot úgy, hogy az $A$ mátrix $k$-adik sorát kicseréljük az $i$-edik sor másolatára (minden más sor marad ugyanaz, mint $A$-ban).
1. Mivel a $B$ mátrixban az $i$-edik és a $k$-adik sor megegyezik (mindkettő $A$ $i$-edik sora), a $B$ mátrixnak két egyenlő sora van, tehát **$\det B = 0$**.
2. Másrészt fejtsük ki $\det B$-t a **$k$-adik sora** szerint a rendes Laplace-féle kifejtési tétellel!
   - A $B$ mátrix $k$-adik sorában az $a_{i1}, a_{i2}, \dots, a_{in}$ elemek állnak.
   - Amikor a $B$ mátrixból elhagyjuk a $k$-adik sort és a $j$-edik oszlopot, pontosan ugyanazt az $(n-1) \times (n-1)$-es részmátrixot kapjuk, mint amikor az $A$ mátrixból hagyjuk el a $k$-adik sort és a $j$-edik oszlopot (hiszen $A$ és $B$ csak a $k$-adik sorban különbözött, amit most elhagytunk!). Ezért $B^*_{kj} = A^*_{kj}$ minden $j = 1, \dots, n$-re.
   Így $B$ kifejtése a $k$-adik sora szerint:
   $$0 = \det B = \sum_{j=1}^n b_{kj} B^*_{kj} = \sum_{j=1}^n a_{ij} A^*_{kj}. \quad \blacksquare$$

**2. Tétel (Az inverz mátrix képlete):** *Definiáljuk az $\operatorname{adj} A$ adjungált mátrixot az $(\operatorname{adj} A)_{jm} = A^*_{mj}$ szabállyal. Ekkor:*
$$A \cdot (\operatorname{adj} A) = (\operatorname{adj} A) \cdot A = (\det A) \cdot I_n.$$
*Következésképpen, ha $\det A \neq 0$, akkor $A^{-1} = \frac{1}{\det A} \operatorname{adj} A$.*

**Bizonyítás:**
Számítsuk ki az $A \cdot (\operatorname{adj} A)$ szorzatmátrix $(i, k)$-adik elemét a mátrixszorzás definíciója szerint:
$$\big(A \cdot (\operatorname{adj} A)\big)_{ik} = \sum_{j=1}^n a_{ij} (\operatorname{adj} A)_{jk} = \sum_{j=1}^n a_{ij} A^*_{kj}.$$
- Ha $i = k$ (főátlóbeli elem), akkor a rendes kifejtési tétel szerint ez az összeg $\det A$.
- Ha $i \neq k$ (főátlón kívüli elem), akkor a ferde kifejtési tétel szerint ez az összeg $0$.
Tehát $\big(A \cdot (\operatorname{adj} A)\big)_{ik} = \delta_{ik} \det A$, vagyis $A \cdot (\operatorname{adj} A) = (\det A) I_n$. (Az $(\operatorname{adj} A) \cdot A = (\det A) I_n$ egyenlőség pontosan ugyanígy adódik az oszlopokra vonatkozó kifejtési és ferde kifejtési tételből.) Ha $\det A \neq 0$, mindkét oldalt $\det A$-val elosztva kapjuk: $A^{-1} = \frac{1}{\det A} \operatorname{adj} A$. $\blacksquare$
:::

---

## 8. feladat

Oldjuk meg a Cramer-szabállyal a $2x + y = 3$, $x - y = 0$ egyenletrendszert.

**Megoldás.**

**Az egyenletrendszer egyetlen megoldása: $x = 1$, $y = 1$.**

**Részletes levezetés:**
Írjuk fel az egyenletrendszert mátrixos $A\mathbf{x} = \mathbf{b}$ alakban:
$$\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 3 \\ 0 \end{pmatrix}.$$

1. **Az alapdetermináns ($D = \det A$) kiszámítása:**
   $$D = \begin{vmatrix} 2 & 1 \\ 1 & -1 \end{vmatrix} = 2 \cdot (-1) - 1 \cdot 1 = -2 - 1 = -3.$$
   Mivel $D = -3 \neq 0$, a Cramer-szabály alkalmazható, és az egyenletrendszernek pontosan egy megoldása van.

2. **A $D_x$ és $D_y$ segéddeterminánsok kiszámítása:**
   - $D_x$-et úgy kapjuk, hogy az $A$ mátrix **1. oszlopát** (az $x$ együtthatóit) kicseréljük a jobb oldali $\mathbf{b} = \begin{pmatrix} 3 \\ 0 \end{pmatrix}$ oszlopvektorra:
     $$D_x = \begin{vmatrix} 3 & 1 \\ 0 & -1 \end{vmatrix} = 3 \cdot (-1) - 1 \cdot 0 = -3.$$
   - $D_y$-t úgy kapjuk, hogy az $A$ mátrix **2. oszlopát** (az $y$ együtthatóit) kicseréljük a jobb oldali $\mathbf{b} = \begin{pmatrix} 3 \\ 0 \end{pmatrix}$ oszlopvektorra:
     $$D_y = \begin{vmatrix} 2 & 3 \\ 1 & 0 \end{vmatrix} = 2 \cdot 0 - 3 \cdot 1 = -3.$$

3. **Az ismeretlenek meghatározása:**
   $$x = \frac{D_x}{D} = \frac{-3}{-3} = \mathbf{1}, \qquad y = \frac{D_y}{D} = \frac{-3}{-3} = \mathbf{1}.$$

*Ellenőrzés:* $2 \cdot 1 + 1 = 3$ ✓ és $1 - 1 = 0$ ✓.

::: elmelet
**Elméleti háttér és bizonyítás — a Cramer-szabály.**

**Tétel (Cramer-szabály):** *Legyen $A \in \mathbb{R}^{n \times n}$ olyan négyzetes mátrix, amelyre $\det A \neq 0$, és legyen $\mathbf{b} = (b_1, \dots, b_n)^T \in \mathbb{R}^n$ tetszőleges jobb oldali vektor. Ekkor az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszernek pontosan egy megoldása van, és annak $j$-edik koordinátája:*
$$x_j = \frac{\det A_j}{\det A} \qquad (j = 1, 2, \dots, n),$$
*ahol $A_j$ az $A$ mátrixból a $j$-edik oszlopnak a $\mathbf{b}$ vektorra történő kicserélésével kapott mátrix.*

**1. bizonyítás (az adjungált mátrixos inverzképlettel):**
Mivel $\det A \neq 0$, a 7. feladat elméleti hátterében bizonyított tétel szerint $A$ invertálható, és $A^{-1} = \frac{1}{\det A} \operatorname{adj} A$.
Az $A\mathbf{x} = \mathbf{b}$ egyenletet balról $A^{-1}$-gyel megszorozva az egyetlen megoldás:
$$\mathbf{x} = A^{-1} \mathbf{b} = \frac{1}{\det A} (\operatorname{adj} A) \mathbf{b}.$$
Írjuk fel ennek a vektornak a $j$-edik koordinátáját a mátrix-vektor szorzás és az $(\operatorname{adj} A)_{ji} = A^*_{ij}$ definíció alapján:
$$x_j = \frac{1}{\det A} \sum_{i=1}^n (\operatorname{adj} A)_{ji} b_i = \frac{1}{\det A} \sum_{i=1}^n b_i A^*_{ij}.$$
Nézzük meg a számlálóban álló $\sum_{i=1}^n b_i A^*_{ij}$ összeget! Az $A_j$ mátrix csak a $j$-edik oszlopában tér el $A$-tól (ott az $a_{ij}$ elemek helyén a $b_i$ elemek állnak), ezért a $j$-edik oszlop elhagyásával kapott $A^*_{ij}$ előjeles aldeterminánsok $A_j$-ben pontosan ugyanazok, mint $A$-ban!
Így a $\sum_{i=1}^n b_i A^*_{ij}$ összeg nem más, mint **$\det A_j$ kifejtése a $j$-edik oszlopa szerint**. Tehát $\sum_{i=1}^n b_i A^*_{ij} = \det A_j$, amiből $x_j = \frac{\det A_j}{\det A}$. $\blacksquare$

**2. bizonyítás (az oszlopok lineáris kombinációjával — inverz nélkül):**
Jelölje $O_1, \dots, O_n$ az $A$ mátrix oszlopait. Ekkor $A\mathbf{x} = \mathbf{b} \iff \mathbf{b} = \sum_{k=1}^n x_k O_k$.
Írjuk be ezt a $\mathbf{b}$ kifejezést az $A_j$ mátrix $j$-edik oszlopába, és használjuk a determináns $j$-edik oszlopbeli linearitását:
$$\det A_j = D\left(O_1, \dots, \sum_{k=1}^n x_k O_k, \dots, O_n\right) = \sum_{k=1}^n x_k\, D(O_1, \dots, \underbrace{O_k}_{j\text{-edik hely}}, \dots, O_n).$$
Minden $k \neq j$ indexre a jobb oldali determinánsban a $k$-adik és a $j$-edik oszlop megegyezik ($O_k$), így értékük $0$. Csak a $k = j$ tag marad, amelyben $D(O_1, \dots, O_j, \dots, O_n) = \det A$. Tehát $\det A_j = x_j \det A \implies x_j = \frac{\det A_j}{\det A}$. $\blacksquare$
:::

---

## 9. feladat

Legyen $Q$ egy $n \times n$-es ortogonális mátrix (azaz $Q^T Q = I$, ahol $I$ az egységmátrix). Bizonyítsuk be, hogy a $Q$ determinánsa csak $1$ vagy $-1$ lehet.

**Megoldás.**

**Bizonyítás:**
Induljunk ki az ortogonalitást definiáló $Q^T Q = I$ mátrixegyenletből, és vegyük mindkét oldal determinánsát:
$$\det(Q^T Q) = \det I.$$
Alkalmazzuk a bal oldalra a determinánsok szorzástételét ($\det(AB) = \det A \cdot \det B$) és a transzponált determinánsára vonatkozó $\det(Q^T) = \det Q$ azonosságot, a jobb oldalra pedig azt, hogy az egységmátrix determinánsa $\det I = 1$:
$$\det(Q^T) \cdot \det Q = 1 \implies (\det Q) \cdot (\det Q) = 1 \implies (\det Q)^2 = 1.$$
Mivel $\det Q$ valós szám, és az $x^2 = 1$ egyenlet megoldásai $\mathbb{R}$-ben $x = 1$ és $x = -1$, ezért:
$$\mathbf{\det Q = 1 \quad \text{vagy} \quad \det Q = -1}. \quad \blacksquare$$

*Megjegyzés (mindkét érték előfordul):*
- Az $I_n$ egységmátrix vagy a síkbeli $\alpha$ szögű forgatás $R_\alpha = \begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix}$ ortogonális, és $\det R_\alpha = \cos^2\alpha + \sin^2\alpha = \mathbf{+1}$.
- A tengelyes tükrözés $S = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ szintén ortogonális ($S^T S = S^2 = I_2$), és $\det S = \mathbf{-1}$.
- *Vigyázat:* Az állítás megfordítása **nem igaz**: attól, hogy $\det A = \pm 1$, a mátrix még nem feltétlenül ortogonális (pl. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ determinánsa $1$, de $A^T A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} \neq I_2$).

::: elmelet
**Elméleti háttér és bizonyítás — az ortogonális mátrixok jellemzése és geometriai jelentése.**

**Tétel (Az ortogonalitás ekvivalens jellemzései):** *Egy $Q \in \mathbb{R}^{n \times n}$ valós mátrixra az alábbi állítások ekvivalensek:*
1. $Q^T Q = I_n$ ($Q$ ortogonális);
2. $Q$ invertálható, és $Q^{-1} = Q^T$ (tehát $Q Q^T = I_n$ is teljesül);
3. $Q$ oszlopvektorai ($q_1, \dots, q_n$) **ortonormált bázist** alkotnak $\mathbb{R}^n$-ben, azaz $\langle q_i, q_j \rangle = q_i^T q_j = \delta_{ij}$ (egységhosszúak: $\|q_i\| = 1$, és páronként merőlegesek: $q_i \perp q_j$ minden $i \neq j$-re);
4. $Q$ sorvektorai ortonormált bázist alkotnak $\mathbb{R}^n$-ben;
5. $Q$ megtartja a skaláris szorzatot és a vektorok euklideszi hosszát (izometria): $\langle Q\mathbf{x}, Q\mathbf{y} \rangle = \langle \mathbf{x}, \mathbf{y} \rangle$ és $\|Q\mathbf{x}\| = \|\mathbf{x}\|$ minden $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$-re.

**Bizonyítás:**
- $(1) \iff (3)$: A $Q^T Q$ szorzatmátrix $(i, j)$-edik eleme a $Q^T$ $i$-edik sorának (ami a $q_i^T$ oszlopvektor transzponáltja) és a $Q$ $j$-edik oszlopának ($q_j$) a szorzata: $(Q^T Q)_{ij} = q_i^T q_j = \langle q_i, q_j \rangle$. Ez pontosan akkor egyenlő az egységmátrix $(I_n)_{ij} = \delta_{ij}$ elemével minden $(i, j)$-re, ha $\langle q_i, q_j \rangle = \delta_{ij}$.
- $(1) \iff (2) \iff (4)$: Négyzetes mátrixokra a bal oldali inverz egyben jobb oldali inverz is ($Q^T Q = I_n \iff Q^{-1} = Q^T \iff Q Q^T = I_n$), a $Q Q^T = I_n$ egyenlőség pedig az (1) $\iff$ (3) szerint éppen a $Q$ sorvektorainak ortonormáltságát jelenti.
- $(1) \implies (5)$: $\langle Q\mathbf{x}, Q\mathbf{y} \rangle = (Q\mathbf{x})^T (Q\mathbf{y}) = \mathbf{x}^T Q^T Q \mathbf{y} = \mathbf{x}^T I_n \mathbf{y} = \mathbf{x}^T \mathbf{y} = \langle \mathbf{x}, \mathbf{y} \rangle$, és $\mathbf{y} = \mathbf{x}$-re $\|Q\mathbf{x}\|^2 = \|\mathbf{x}\|^2$. $\blacksquare$
:::

---

## 10. feladat

Bizonyítsuk be, hogy ha egy $A$ $n \times n$-es, csupa egész számból álló mátrixnak az inverze is kizárólag egész számokat tartalmaz, akkor $\det A = 1$ vagy $\det A = -1$.

**Megoldás.**

**Bizonyítás:**
1. **A determinánsok egészsége:**
   A Leibniz-definíció szerint egy $M = (m_{ij}) \in \mathbb{Z}^{n \times n}$ mátrix determinánsa:
   $$\det M = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, m_{1\sigma(1)} m_{2\sigma(2)} \cdots m_{n\sigma(n)}.$$
   Mivel az egész számok $\mathbb{Z}$ halmaza zárt a szorzásra, az összeadásra és a kivonásra (gyűrűt alkot), egész számok szorzatainak $\pm 1$ előjeles összege is egész szám!
   A feladat feltétele szerint $A \in \mathbb{Z}^{n \times n}$ és $A^{-1} \in \mathbb{Z}^{n \times n}$, következésképpen mindkét mátrix determinánsa **egész szám**:
   $$\det A \in \mathbb{Z} \qquad \text{és} \qquad \det(A^{-1}) \in \mathbb{Z}.$$

2. **A szorzástétel alkalmazása:**
   Mivel $A \cdot A^{-1} = I_n$, a determinánsok szorzástétele alapján:
   $$\det A \cdot \det(A^{-1}) = \det(A \cdot A^{-1}) = \det I_n = 1.$$

3. **Oszthatóság $\mathbb{Z}$-ben:**
   A $\det A$ és $\det(A^{-1})$ tehát két olyan **egész szám**, amelyek szorzata $1$. Az egész számok körében az $1$-nek csak két osztója van: $+1$ és $-1$ ($u, v \in \mathbb{Z},\ uv = 1 \implies u = v = 1 \text{ vagy } u = v = -1$).
   Tehát szükségszerűen:
   $$\mathbf{\det A = 1 \quad \text{vagy} \quad \det A = -1}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — az állítás megfordítása és unimoduláris mátrixok tetszőleges kommutatív gyűrű felett.**

Azokat az egész elemű négyzetes mátrixokat, amelyek determinánsa $\pm 1$, **unimoduláris mátrixoknak** nevezzük (halmazukat $GL_n(\mathbb{Z})$ jelöli).

**Tétel (Az állítás megfordítása is igaz!):** *Egy $A \in \mathbb{Z}^{n \times n}$ egész elemű mátrixnak **pontosan akkor** létezik egész elemű inverze ($A^{-1} \in \mathbb{Z}^{n \times n}$), ha $\det A = \pm 1$.*

**Bizonyítás a megfordításra ($\det A = \pm 1 \implies A^{-1} \in \mathbb{Z}^{n \times n}$):**
Tegyük fel, hogy $A \in \mathbb{Z}^{n \times n}$ és $\det A = \pm 1 \neq 0$. Ekkor $A$ invertálható $\mathbb{R}^{n \times n}$-ben, és a 7. feladatban bizonyított adjungált képlet szerint:
$$A^{-1} = \frac{1}{\det A} \operatorname{adj} A = \pm \operatorname{adj} A.$$
Az $\operatorname{adj} A$ mátrix minden egyes eleme egy $(-1)^{i+j} M_{ji}$ előjeles aldetermináns, ahol $M_{ji}$ az egész elemű $A$ mátrix egy $(n-1) \times (n-1)$-es részmátrixának determinánsa. Mivel egész elemű mátrix determinánsa egész szám, $\operatorname{adj} A$ minden eleme egész szám, és $\pm 1$-gyel osztva (szorozva) is egész szám marad! Tehát $A^{-1} \in \mathbb{Z}^{n \times n}$. $\blacksquare$

**Általánosítás tetszőleges $R$ kommutatív, egységelemes gyűrűre:**
Pontos ugyanezzel a bizonyítással: egy $A \in R^{n \times n}$ mátrixnak pontosan akkor van $R^{n \times n}$-beli inverze, ha $\det A \in R^\times$ (azaz $\det A$ invertálható elem, **egység** az $R$ gyűrűben).
- $R = \mathbb{Z}$ esetén az egységek $\mathbb{Z}^\times = \{1, -1\}$, így $\det A = \pm 1$.
- $R = \mathbb{Z}_m$ (modulo $m$ maradékosztályok) esetén az egységek a $m$-hez relatív prím maradékosztályok, így $A \in \mathbb{Z}_m^{n \times n}$ pontosan akkor invertálható modulo $m$, ha $\operatorname{lnko}(\det A, m) = 1$!
:::

---

## 11. feladat

Legyen $A$ egy $n \times n$-es komplex elemű mátrix, amelyre igaz, hogy $A = -\overline{A}^T$. Mutassuk meg, hogy páratlan $n$ esetén a determináns értéke tisztán képzetes szám vagy nulla.

**Megoldás.**

**Bizonyítás:**
Vegyük az $A = -\overline{A}^T$ mátrixegyenlet mindkét oldalának determinánsát:
$$\det A = \det\big(-\overline{A}^T\big).$$
Alakítsuk át a jobb oldalt három alapvető determináns-tulajdonság lépésenkénti alkalmazásával:

1. **A $(-1)$-gyel való szorzás kiemelése ($\det(-M) = (-1)^n \det M$):**
   Mivel a $-\overline{A}^T = (-1) \cdot \overline{A}^T$ mátrix $n \times n$-es, mind az $n$ sorából külön-külön kiemelünk egy $(-1)$-es szorzótényezőt:
   $$\det\big(-\overline{A}^T\big) = (-1)^n \det\big(\overline{A}^T\big).$$

2. **A transzponálás elhagyása ($\det(M^T) = \det M$):**
   Egy mátrix transzponáltjának determinánsa megegyezik a mátrix determinánsával ($M = \overline{A}$ választással):
   $$(-1)^n \det\big(\overline{A}^T\big) = (-1)^n \det(\overline{A}).$$

3. **A komplex konjugálás kivitele a determináns elé ($\det(\overline{A}) = \overline{\det A}$):**
   A komplex konjugálás tisztán algebrai tulajdonsága, hogy összeg konjugáltja a konjugáltak összege ($\overline{z_1 + z_2} = \overline{z_1} + \overline{z_2}$), szorzat konjugáltja a konjugáltak szorzata ($\overline{z_1 z_2} = \overline{z_1}\cdot\overline{z_2}$), valós szám ($\operatorname{sgn}(\sigma) = \pm 1 \in \mathbb{R}$) konjugáltja pedig önmaga. Így a Leibniz-képletből:
   $$\det(\overline{A}) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, \overline{a_{1\sigma(1)}} \cdots \overline{a_{n\sigma(n)}} = \overline{\sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, a_{1\sigma(1)} \cdots a_{n\sigma(n)}} = \overline{\det A}.$$

A három lépést egyesítve:
$$\det A = (-1)^n\, \overline{\det A}.$$
Mivel a feladat feltétele szerint **$n$ páratlan**, azért $(-1)^n = -1$, tehát:
$$\det A = -\overline{\det A}.$$
Írjuk fel a $\det A \in \mathbb{C}$ komplex számot algebrai alakban: legyen $\det A = u + v i$, ahol $u = \operatorname{Re}(\det A) \in \mathbb{R}$ a valós rész, $v = \operatorname{Im}(\det A) \in \mathbb{R}$ pedig a képzetes rész. Ekkor $\overline{\det A} = u - v i$, így az egyenlet:
$$u + v i = -(u - v i) = -u + v i.$$
Mindkét oldalból $v i$-t kivonva:
$$u = -u \implies 2u = 0 \implies u = 0.$$
Tehát $\det A = v i$ ($v \in \mathbb{R}$), ami pontosan azt jelenti, hogy **a determináns tisztán képzetes szám ($v \neq 0$) vagy nulla ($v = 0$)**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — Hermite-féle, ferdén Hermite-féle és valós ferdén szimmetrikus mátrixok (Jacobi tétele).**

Egy $A \in \mathbb{C}^{n \times n}$ komplex mátrix transzponált konjugáltját $A^* = \overline{A}^T$-vel jelöljük (és $A$ **adjungáltjának** vagy Hermite-féle konjugáltjának nevezzük; nem összekeverendő a klasszikus $\operatorname{adj} A$ kofaktor-adjungálttal!).
1. Ha $A^* = A$ (azaz $a_{ij} = \overline{a_{ji}}$), a mátrix **Hermite-féle (önadjungált)**.
   - *Tétel:* Hermite-féle mátrix determinánsa mindig **valós szám** (tetszőleges $n$-re).
   - *Bizonyítás:* $\det A = \det(A^*) = \det(\overline{A}^T) = \overline{\det A} \implies \operatorname{Im}(\det A) = 0 \implies \det A \in \mathbb{R}$. $\blacksquare$
2. Ha $A^* = -A$ (mint a 11. feladatban), a mátrix **ferdén Hermite-féle**.
   - Páros $n$-re $\det A = (-1)^n \overline{\det A} = \overline{\det A}$, tehát determinánsa **valós**.
   - Páratlan $n$-re $\det A = -\overline{\det A}$, tehát determinánsa **tisztán képzetes vagy nulla**.
3. **Jacobi tétele valós ferdén szimmetrikus mátrixokra:**
   Ha $A \in \mathbb{R}^{n \times n}$ **valós** elemű mátrix és $A^T = -A$ (**ferdén szimmetrikus** vagy antiszimmetrikus mátrix, azaz $a_{ij} = -a_{ji}$, speciálisan a főátlóban $a_{ii} = 0$), akkor **páratlan $n$ esetén $\det A = 0$**!
   - *Bizonyítás:* Mivel $A$ valós, $\overline{A} = A$, így egyben ferdén Hermite-féle is, vagyis $\det A = \det(-A^T) = (-1)^n \det(A^T) = -\det A$ (páratlan $n$-re). Ebből $2\det A = 0 \implies \det A = 0$! (Másképp: valós mátrix determinánsa valós, a 11. feladat szerint viszont tisztán képzetes vagy nulla; a valós és a tisztán képzetes számok egyetlen közös eleme a $0$.) $\blacksquare$
:::

---

## 12. feladat

Egy $n \times n$-es determináns kiszámításakor a mátrix minden sorát megfordítjuk. Hogyan változik meg a determináns értéke?

**Megoldás.**

**A determináns $(-1)^{\binom{n}{2}} = (-1)^{\frac{n(n-1)}{2}}$-szeresére változik:**
- ha $n \equiv 0 \text{ vagy } 1 \pmod 4$, akkor a determináns **nem változik** ($+1$-szeresére változik);
- ha $n \equiv 2 \text{ vagy } 3 \pmod 4$, akkor a determináns **előjelet vált** ($-1$-szeresére változik).

**Részletes levezetés:**
Mit jelent az, hogy a mátrix *minden sorát* megfordítjuk (balról jobbra tükrözzük a mátrixot)?
Azt, hogy minden sorban az 1. elem átkerül az $n$-edik helyre, a 2. elem az $(n-1)$-edik helyre, …, általában a $j$-edik elem az $(n + 1 - j)$-edik helyre. Ez pontosan ugyanaz, mintha a mátrix **oszlopait rendeznénk át fordított sorrendbe**:
$$(O_1, O_2, \dots, O_{n-1}, O_n) \longrightarrow (O_n, O_{n-1}, \dots, O_2, O_1).$$

Számoljuk meg, hány oszlopcserével (transzpozícióval) valósítható meg ez a megfordítás!
- **1. módszer (páronkénti szimmetrikus oszlopcserékkel):**
  Cseréljük fel az 1. és az $n$-edik oszlopot ($O_1 \leftrightarrow O_n$), a 2. és az $(n-1)$-edik oszlopot ($O_2 \leftrightarrow O_{n-1}$), és így tovább, egészen középre érve!
  - Ha $n = 2k$ páros, akkor pontosan $k = \frac{n}{2}$ darab diszjunkt oszloppárt cserélünk fel.
  - Ha $n = 2k + 1$ páratlan, akkor a középső, $(k+1)$-edik oszlop helyben marad, és mellette $k = \frac{n-1}{2}$ darab oszloppárt cserélünk fel.
  Mindkét esetben a szükséges oszlopcserék száma $\lfloor n/2 \rfloor$. Mivel minden oszlopcsere $(-1)$-szeresére változtatja a determinánst, az előjeltényező $(-1)^{\lfloor n/2 \rfloor}$.
- **2. módszer (inverziószámmal / szomszédos cserékkel):**
  Az oszlopok a $\rho_n = \begin{pmatrix} 1 & 2 & \dots & n \\ n & n-1 & \dots & 1 \end{pmatrix}$ „hátulról előre” permutáció szerint rendeződnek át. A 7. feladatsor 8. feladatában láttuk, hogy ennek inverziószáma (és a szükséges szomszédos cserék száma):
  $$I(\rho_n) = (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2} = \binom{n}{2}.$$
  Így a determináns $\operatorname{sgn}(\rho_n) = (-1)^{n(n-1)/2}$-szeresére változik.

*(A két képlet természetesen minden $n$-re azonos: $\frac{n(n-1)}{2}$ pontosan akkor páratlan, ha $\lfloor n/2 \rfloor$ páratlan, azaz ha $n = 4m + 2$ vagy $n = 4m + 3$.)*

| $n \bmod 4$ | $n = 4m$ (pl. $4, 8$) | $n = 4m + 1$ (pl. $1, 5$) | $n = 4m + 2$ (pl. $2, 6$) | $n = 4m + 3$ (pl. $3, 7$) |
|:--:|:--:|:--:|:--:|:--:|
| $\binom{n}{2}$ | $2m(4m-1)$ (páros) | $2m(4m+1)$ (páros) | $(2m+1)(4m+1)$ (páratlan) | $(2m+1)(4m+3)$ (páratlan) |
| $\det A'$ | $+\det A$ (marad) | $+\det A$ (marad) | $-\det A$ (előjelváltás) | $-\det A$ (előjelváltás) |

::: elmelet
**Elméleti háttér és bizonyítás — sor- és oszloppermutációk mátrixszorzással, valamint a $180^\circ$-os elforgatás.**

**1. Tétel:** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix oszlopait (vagy sorait) egy $\sigma \in S_n$ permutáció szerint rendezzük át, a determináns $\operatorname{sgn}(\sigma)$-szorosára változik.*
*Bizonyítás:* Jelölje $J_\sigma = P_\sigma$ a $\sigma$-hoz tartozó permutációmátrixot (amelynek determinánsa a 7. feladatsor 13. feladata szerint $\det P_\sigma = \operatorname{sgn}(\sigma)$).
- A sorok $\sigma$ szerinti átrendezése a balról való $P_\sigma A$ szorzásnak, az oszlopok átrendezése pedig a jobbról való $A P_\sigma^T$ szorzásnak felel meg.
- A determinánsok szorzástétele szerint:
  $$\det(P_\sigma A) = \det P_\sigma \cdot \det A = \operatorname{sgn}(\sigma) \det A, \qquad \det(A P_\sigma^T) = \det A \cdot \det(P_\sigma^T) = \operatorname{sgn}(\sigma) \det A. \quad \blacksquare$$

**2. Érdekes kiegészítés: Mi történik, ha egy mátrixot $180^\circ$-kal elforgatunk (azaz a sorokat ÉS az oszlopokat is megfordítjuk)?**
Ekkor először az oszlopok megfordítása megszorozza a determinánst $(-1)^{\binom{n}{2}}$-nel, majd a sorok megfordítása *még egyszer* megszorozza $(-1)^{\binom{n}{2}}$-nel! Mivel $\left((-1)^{\binom{n}{2}}\right)^2 = (+1)$, **egy mátrix $180^\circ$-os elforgatása (középpontos tükrözése) SOHA nem változtatja meg a determináns értékét** ($\det(J_n A J_n) = (\det J_n)^2 \det A = \det A$)!
:::

---

## 13. feladat (házi feladat)

Bizonyítsuk be a kifejtési tétel segítségével, hogy az alábbi $n \times n$-es úgynevezett tridiagonális determináns értéke éppen $F_{n+1}$, az $(n+1)$-edik Fibonacci-szám.
$$D_n = \begin{vmatrix} 1 & 1 & 0 & \dots & 0 \\ -1 & 1 & 1 & \dots & 0 \\ 0 & -1 & 1 & \dots & 0 \\ \vdots & \vdots & \vdots & \ddots & 1 \\ 0 & 0 & 0 & -1 & 1 \end{vmatrix}$$

**Megoldás.**

A Fibonacci-számok definíciója: $F_1 = 1$, $F_2 = 1$, és minden $k \ge 3$-ra $F_k = F_{k-1} + F_{k-2}$ (így a sorozat első elemei: $F_1 = 1,\ F_2 = 1,\ F_3 = 2,\ F_4 = 3,\ F_5 = 5,\ F_6 = 8,\ F_7 = 13, \dots$).
A $D_n$ mátrix főátlójában ($a_{ii} = 1$) és a főátló feletti mellékátlóban ($a_{i,i+1} = 1$) csupa $1$-es, a főátló alatti mellékátlóban ($a_{i+1,i} = -1$) csupa $-1$-es, minden más helyen $0$ áll.

### 1. lépés: Kis $n$ értékek (kezdőértékek) ellenőrzése
- **$n = 1$:**
  $$D_1 = \begin{vmatrix} 1 \end{vmatrix} = 1 = F_2 = F_{1+1}.$$
- **$n = 2$:**
  $$D_2 = \begin{vmatrix} 1 & 1 \\ -1 & 1 \end{vmatrix} = 1 \cdot 1 - 1 \cdot (-1) = 1 + 1 = 2 = F_3 = F_{2+1}.$$
- *(Opcionálisan $n = 3$:*
  $$D_3 = \begin{vmatrix} 1 & 1 & 0 \\ -1 & 1 & 1 \\ 0 & -1 & 1 \end{vmatrix} = 1 \cdot \begin{vmatrix} 1 & 1 \\ -1 & 1 \end{vmatrix} - 1 \cdot \begin{vmatrix} -1 & 1 \\ 0 & 1 \end{vmatrix} = 2 - (-1) = 3 = F_4 = F_{3+1}.\text{)}$$

### 2. lépés: Rekurzió levezetése a kifejtési tétellel ($n \ge 3$)
Fejtsük ki az $n \times n$-es $D_n$ determinánst az **1. sora** szerint!
Az 1. sorban csak az első két elem nem nulla: $a_{11} = 1$ és $a_{12} = 1$. A Laplace-féle kifejtési tétel szerint:
$$D_n = (-1)^{1+1} a_{11} M_{11} + (-1)^{1+2} a_{12} M_{12} = M_{11} - M_{12}.$$
Vizsgáljuk meg külön-külön a két $(n-1) \times (n-1)$-es aldeterminánst:

1. **Az $M_{11}$ aldetermináns:**
   Ha elhagyjuk a $D_n$ mátrix 1. sorát és 1. oszlopát, a megmaradó jobb alsó $(n-1) \times (n-1)$-es blokk pontosan ugyanilyen szerkezetű tridiagonális mátrix (főátlóján $1$, felette $1$, alatta $-1$), tehát:
   $$M_{11} = D_{n-1}.$$

2. **Az $M_{12}$ aldetermináns:**
   Ha elhagyjuk a $D_n$ mátrix 1. sorát és **2. oszlopát**, a következő $(n-1) \times (n-1)$-es determinánst kapjuk:
   $$M_{12} = \begin{vmatrix} -1 & 1 & 0 & 0 & \dots & 0 \\ 0 & 1 & 1 & 0 & \dots & 0 \\ 0 & -1 & 1 & 1 & \dots & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots \\ 0 & 0 & \dots & -1 & 1 & 1 \\ 0 & 0 & \dots & 0 & -1 & 1 \end{vmatrix}_{(n-1)\times(n-1)}.$$
   Vegyük észre, hogy ennek a determinánsnak az **1. oszlopában** (ami az eredeti mátrix 1. oszlopának 2. sortól kezdődő része) egyetlen nem nulla elem áll, a bal felső sarokban lévő $-1$!
   Fejtsük ki tehát $M_{12}$-t az **1. oszlopa** szerint: az egyetlen tag a $(-1) \cdot (-1)^{1+1}$, megszorozva a jobb alsó $(n-2) \times (n-2)$-es blokk determinánsával, amely pedig pontosan a $D_{n-2}$ tridiagonális determináns! Így:
   $$M_{12} = (-1) \cdot D_{n-2} = -D_{n-2}.$$

Helyettesítsük vissza $M_{11}$ és $M_{12}$ értékét a $D_n = M_{11} - M_{12}$ képletbe:
$$D_n = D_{n-1} - (-D_{n-2}) = D_{n-1} + D_{n-2} \qquad (\text{minden } n \ge 3 \text{ esetén}).$$

### 3. lépés: Befejezés teljes indukcióval
Erős teljes indukcióval igazoljuk, hogy $D_n = F_{n+1}$ minden $n \ge 1$-re:
- **Indukciós bázis ($n = 1, 2$):** Az 1. lépésben láttuk, hogy $D_1 = 1 = F_2$ és $D_2 = 2 = F_3$, tehát $n = 1$-re és $n = 2$-re igaz az állítás.
- **Indukciós lépés ($n \ge 3$):** Tegyük fel, hogy $n - 2$-re és $n - 1$-re már igaz az állítás, vagyis $D_{n-2} = F_{n-1}$ és $D_{n-1} = F_n$. Ekkor a 2. lépésben bizonyított rekurzió és a Fibonacci-számok definíciója alapján:
  $$D_n = D_{n-1} + D_{n-2} = F_n + F_{n-1} = F_{n+1}.$$
Ezzel az állítást minden $n \ge 1$ pozitív egészre bebizonyítottuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — általános tridiagonális determinánsok (kontinuánsok) és kombinatorikus jelentésük.**

**1. Tétel (Általános tridiagonális determináns rekurziója):**
*Legyen $T_n$ egy tetszőleges $n \times n$-es tridiagonális mátrix, amelynek főátlójában $a_1, \dots, a_n$, a főátló felett $b_1, \dots, b_{n-1}$, a főátló alatt pedig $c_1, \dots, c_{n-1}$ áll (máshol $0$). Ekkor a bal felső $k \times k$-as főminorok $D_k$ determinánsai ($D_0 = 1$, $D_1 = a_1$) kielégítik az alábbi rekurziót:*
$$D_n = a_n D_{n-1} - b_{n-1} c_{n-1} D_{n-2} \qquad (n \ge 2).$$
*Bizonyítás (az utolsó, $n$-edik sor szerinti kifejtéssel):*
A $T_n$ mátrix utolsó sorában csak az utolsó két elem nem nulla: az $(n, n)$-edik helyen $a_n$, az $(n, n-1)$-edik helyen pedig $c_{n-1}$.
- Az $a_n$-hez tartozó előjeles aldetermináns $(-1)^{n+n} D_{n-1} = +D_{n-1}$.
- A $c_{n-1}$-hez tartozó előjeles aldeterminánsban $(-1)^{n+(n-1)} = -1$, és a kapott $(n-1) \times (n-1)$-es mátrix utolsó oszlopában már csak a legalsó helyen álló $b_{n-1}$ nem nulla! Azt az utolsó oszlopa szerint kifejtve (előjele $(-1)^{(n-1)+(n-1)} = +1$) a $b_{n-1} D_{n-2}$ értéket kapjuk.
Összesítve: $D_n = a_n D_{n-1} - c_{n-1} b_{n-1} D_{n-2}$. $\blacksquare$

**2. Kombinatorikus bizonyítás a Leibniz-definícióval (dominófedések!):**
Miért jön ki a 13. feladatban a Leibniz-képletből ($\sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) a_{1\sigma(1)} \cdots a_{n\sigma(n)}$) éppen $F_{n+1}$?
Mivel $a_{ij} \neq 0$ csak $|i - j| \le 1$ esetén teljesül, egy $\sigma \in S_n$ permutáció csak akkor ad nem nulla szorzatot, ha minden $i$-re $|\sigma(i) - i| \le 1$.
Ilyen permutációban minden elem vagy fixpont ($\sigma(i) = i$, ekkor $a_{ii} = 1$), vagy egy szomszédos elemével helyet cserél ($\sigma(i) = i+1$ és $\sigma(i+1) = i$, azaz egy $(i\ \ i+1)$ szomszédos transzpozíció!).
Minden $(i\ \ i+1)$ transzpozíció hozzájárulása a szorzathoz $a_{i,i+1} a_{i+1,i} = 1 \cdot (-1) = -1$, miközben a permutáció $\operatorname{sgn}(\sigma)$ előjelébe is behoz egy $(-1)$-es szorzót, így a teljes előjeles hozzájárulása $(-1) \cdot (-1) = \mathbf{+1}$!
Tehát a Leibniz-összegben **minden megengedett permutáció $+1$-et ad**, a megengedett permutációk pedig bijektív módon megfelelnek az $1 \times n$-es tábla $1 \times 1$-es négyzetekkel (fixpontok) és $1 \times 2$-es dominókkal (szomszédos transzpozíciók) történő lefedéseinek, amelyek száma közismerten $F_{n+1}$!
:::

---

## Házi feladat és gyakorlaton kijelölt feladatok: az 1. feladatsor 13. feladatának 4. és 5. mátrixa

### I. Az 1. feladatsor 13. feladatának 4. mátrixa (házi feladat)

Legyen
$$A = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix}.$$

**1. A determináns kiszámítása a Leibniz-definíció (Sarrus-szabály) szerint:**
Egy $3 \times 3$-as mátrix determinánsának Leibniz-képletében $3! = 6$ tag szerepel: a három páros permutáció ($123, 231, 312$) pozitív, a három páratlan permutáció ($132, 213, 321$) negatív előjellel:
$$\begin{aligned}
\det A &= a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32} - a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31} \\
&= 1 \cdot 2 \cdot 0 + (-1) \cdot (-1) \cdot 2 + 1 \cdot 0 \cdot 1 - 1 \cdot (-1) \cdot 1 - (-1) \cdot 0 \cdot 0 - 1 \cdot 2 \cdot 2 \\
&= 0 + 2 + 0 - (-1) - 0 - 4 = 2 + 1 - 4 = \mathbf{-1}.
\end{aligned}$$

**2. A determináns kiszámítása a kifejtési tétellel (az 1. oszlop szerint):**
Az 1. oszlop elemei $1, 0, 2$, előjeleik $+, -, +$:
$$\det A = +1 \cdot \begin{vmatrix} 2 & -1 \\ 1 & 0 \end{vmatrix} - 0 \cdot \begin{vmatrix} -1 & 1 \\ 1 & 0 \end{vmatrix} + 2 \cdot \begin{vmatrix} -1 & 1 \\ 2 & -1 \end{vmatrix} = 1 \cdot (0 - (-1)) - 0 + 2 \cdot (1 - 2) = 1 - 2 = \mathbf{-1}.$$

**3. Az inverz mátrix kiszámítása a ferde kifejtési tételből kapott képlettel ($A^{-1} = \frac{1}{\det A}\operatorname{adj} A$):**
Számítsuk ki mind a $9$ darab $A^*_{ij} = (-1)^{i+j} M_{ij}$ előjeles aldeterminánst:
- *1. sor kofaktorai:*
  $$A^*_{11} = +\begin{vmatrix} 2 & -1 \\ 1 & 0 \end{vmatrix} = 0 - (-1) = 1, \quad A^*_{12} = -\begin{vmatrix} 0 & -1 \\ 2 & 0 \end{vmatrix} = -(0 - (-2)) = -2, \quad A^*_{13} = +\begin{vmatrix} 0 & 2 \\ 2 & 1 \end{vmatrix} = 0 - 4 = -4.$$
- *2. sor kofaktorai:*
  $$A^*_{21} = -\begin{vmatrix} -1 & 1 \\ 1 & 0 \end{vmatrix} = -(0 - 1) = 1, \quad A^*_{22} = +\begin{vmatrix} 1 & 1 \\ 2 & 0 \end{vmatrix} = 0 - 2 = -2, \quad A^*_{23} = -\begin{vmatrix} 1 & -1 \\ 2 & 1 \end{vmatrix} = -(1 - (-2)) = -3.$$
- *3. sor kofaktorai:*
  $$A^*_{31} = +\begin{vmatrix} -1 & 1 \\ 2 & -1 \end{vmatrix} = 1 - 2 = -1, \quad A^*_{32} = -\begin{vmatrix} 1 & 1 \\ 0 & -1 \end{vmatrix} = -(-1 - 0) = 1, \quad A^*_{33} = +\begin{vmatrix} 1 & -1 \\ 0 & 2 \end{vmatrix} = 2 - 0 = 2.$$

Az $\operatorname{adj} A$ adjungált mátrix a kofaktormátrix **transzponáltja** (a sorokból oszlopok lesznek!):
$$\operatorname{adj} A = \begin{pmatrix} A^*_{11} & A^*_{21} & A^*_{31} \\ A^*_{12} & A^*_{22} & A^*_{32} \\ A^*_{13} & A^*_{23} & A^*_{33} \end{pmatrix} = \begin{pmatrix} 1 & 1 & -1 \\ -2 & -2 & 1 \\ -4 & -3 & 2 \end{pmatrix}.$$
Elosztva $\det A = -1$-gyel:
$$A^{-1} = \frac{1}{-1} \operatorname{adj} A = \mathbf{\begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix}}.$$

*Ellenőrzés szorzással:*
$$A \cdot A^{-1} = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix} \begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix} = \begin{pmatrix} -1-2+4 & -1-2+3 & 1+1-2 \\ 0+4-4 & 0+4-3 & 0-2+2 \\ -2+2+0 & -2+2+0 & 2-1+0 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} = I_3. \quad \checkmark$$

---

### II. Az 1. feladatsor 13. feladatának 5. mátrixa (gyakorlaton kijelölt feladat)

Legyen
$$B = \begin{pmatrix} 1 & -1 & 2 \\ 0 & 1 & -3 \\ 0 & 0 & 1 \end{pmatrix}.$$

**1. Inverz számítása Gauss–Jordan-eliminációval:**
$$\left(\begin{array}{ccc|ccc} 1 & -1 & 2 & 1 & 0 & 0 \\ 0 & 1 & -3 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right) \xrightarrow{\substack{S_2 \leftarrow S_2 + 3S_3 \\ S_1 \leftarrow S_1 - 2S_3}} \left(\begin{array}{ccc|ccc} 1 & -1 & 0 & 1 & 0 & -2 \\ 0 & 1 & 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right) \xrightarrow{S_1 \leftarrow S_1 + S_2} \left(\begin{array}{ccc|ccc} 1 & 0 & 0 & 1 & 1 & 1 \\ 0 & 1 & 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right).$$
Tehát:
$$B^{-1} = \mathbf{\begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix}}.$$

**2. Ugyanez az adjungált képlettel:**
Felső háromszögmátrixként $\det B = 1 \cdot 1 \cdot 1 = 1$. Az előjeles aldeterminánsok:
- $B^*_{11} = 1$, $B^*_{12} = 0$, $B^*_{13} = 0$,
- $B^*_{21} = -\begin{vmatrix} -1 & 2 \\ 0 & 1 \end{vmatrix} = 1$, $B^*_{22} = 1$, $B^*_{23} = 0$,
- $B^*_{31} = +\begin{vmatrix} -1 & 2 \\ 1 & -3 \end{vmatrix} = 3 - 2 = 1$, $B^*_{32} = -\begin{vmatrix} 1 & 2 \\ 0 & -3 \end{vmatrix} = 3$, $B^*_{33} = 1$.
Transzponálva: $B^{-1} = \frac{1}{1}\operatorname{adj} B = \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix}$. ✓

::: elmelet
**Elméleti háttér — az inverz mátrix kiszámításának két módszere (összehasonlítás).**

1. **Gauss–Jordan-elimináció ($[A \mid I_n] \to [I_n \mid A^{-1}]$):**
   - *Miért működik?* Ha az $E_k \cdots E_1$ elemi sorművelet-sorozat az $A$ mátrixot az $I_n$ egységmátrixba viszi, akkor $(E_k \cdots E_1) A = I_n \implies E_k \cdots E_1 = A^{-1}$. Ugyanezeket a sorműveleteket a jobb oldali $I_n$ blokkon elvégezve $(E_k \cdots E_1) I_n = A^{-1}$ keletkezik.
   - *Műveletigény:* $\approx n^3$ alapművelet, ezért $n \ge 4$ esetén (és numerikus számításoknál) ez a messze leghatékonyabb eljárás.
2. **Adjungált mátrixos képlet ($A^{-1} = \frac{1}{\det A} \operatorname{adj} A$):**
   - *Előnye:* Explicit algebrai képletet ad az inverz minden egyes elemére ($(A^{-1})_{ij} = \frac{A^*_{ji}}{\det A}$). Kiválóan alkalmas:
     - $2 \times 2$-es és $3 \times 3$-as mátrixokra;
     - ha az inverznek **csak egyetlen elemét** kérdezik (mint a 7. feladatban);
     - paraméteres vagy szimbolikus mátrixok vizsgálatára;
     - elméleti bizonyításokra (mint a Cramer-szabály vagy a 10. feladatbeli unimoduláris egész mátrixok tétele).
:::

# Algebra és számelmélet – 9. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Lineáris kombináció és generált altér:** Egy $V$ vektortér $v_1, \dots, v_k \in V$ vektorainak **lineáris kombinációja** bármely $c_1 v_1 + \dots + c_k v_k$ alakú vektor ($c_1, \dots, c_k \in \mathbb{R}$). Az összes ilyen lineáris kombináció halmaza a $v_1, \dots, v_k$ által **generált (kifeszített) altér**, jelölése $\operatorname{span}(v_1, \dots, v_k)$ vagy $\langle v_1, \dots, v_k \rangle$.
- **Lineáris függetlenség és összefüggőség:** A $\{v_1, \dots, v_k\}$ vektorrendszer **lineárisan független**, ha a
  $$c_1 v_1 + c_2 v_2 + \dots + c_k v_k = 0$$
  homogén vektoregyenletnek **csak a triviális** $c_1 = c_2 = \dots = c_k = 0$ megoldása létezik (azaz a nullvektor csakis csupa nulla együtthatóval állítható elő). Ha létezik olyan előállítása a nullvektornak, amelyben legalább egy $c_i \neq 0$ (nemtriviális nullakombináció), akkor a rendszer **lineárisan összefüggő**.
- **Maximális független részrendszer, bázis és rang:** Egy $S$ vektorrendszer egy $S' \subseteq S$ részrendszere **maximális lineárisan független részrendszer** $S$-ben, ha $S'$ lineárisan független, de bármely $v \in S \setminus S'$ elemmel bővítve az $S' \cup \{v\}$ rendszer már lineárisan összefüggő (ekvivalensen: $S'$ bázisa a $\operatorname{span}(S)$ altérnek). Minden ilyen $S'$ részrendszer elemszáma ugyanaz; ezt a közös számot az $S$ rendszer **rangjának** ($\operatorname{rang}(S) = \dim\operatorname{span}(S)$) nevezzük.
- **Mátrix sorrangja és oszloprangja (Rangtétel):** Egy $A \in \mathbb{R}^{m \times n}$ mátrix **sorrangja** ($\operatorname{rang}_{\text{sor}}(A)$) a sorvektorai által alkotott rendszer rangja, **oszloprangja** ($\operatorname{rang}_{\text{oszlop}}(A)$) pedig az oszlopvektorai által alkotott rendszer rangja. A **Frobenius-féle rangtétel** szerint bármely mátrix sorrangja és oszloprangja megegyezik:
  $$\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}_{\text{oszlop}}(A) = \operatorname{rang}(A).$$

---

## 1. feladat

Lineárisan függetlenek-e az alábbi mátrixok oszlop-, illetve sorvektorai? Határozzuk meg a mátrixok sor-, illetve oszloprangját, és mindegyik esetben adjunk meg egy maximális lineárisan független oszloprendszert.
$$\begin{pmatrix} 0 & 2 & 0 \\ 3 & 0 & 0 \\ 0 & 0 & 4 \end{pmatrix} \quad \begin{pmatrix} 1 & 1 & 1 \\ 2 & 2 & 2 \\ -1 & -1 & -1 \end{pmatrix} \quad \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 1 & 1 & 1 \end{pmatrix} \quad \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 0 & 0 & 1 \end{pmatrix}$$

**Megoldás.**

Jelöljük az egyes mátrixok oszlopvektorait $o_1, o_2, o_3 \in \mathbb{R}^3$-mal, sorvektorait pedig $s_1, s_2, s_3 \in \mathbb{R}^{1 \times 3}$-mal. Mivel mind a négy mátrix $3 \times 3$-as, a sorvektorok (illetve az oszlopvektorok) pontosan akkor lineárisan függetlenek, ha a sorrang (illetve az oszloprang) eléri a vektorok számát, azaz a $3$-at.

---

### (a) $A_1 = \begin{pmatrix} 0 & 2 & 0 \\ 3 & 0 & 0 \\ 0 & 0 & 4 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_1) = \operatorname{rang}_{\text{oszlop}}(A_1) = \operatorname{rang}(A_1) = \mathbf{3}$.
- **Függetlenség:** Mind a sorvektorok, mind az oszlopvektorok **lineárisan függetlenek**.
- **Maximális lineárisan független oszloprendszer:** Mindhárom oszlopvektor együttesen:
  $$\{o_1, o_2, o_3\} = \left\{ \begin{pmatrix} 0 \\ 3 \\ 0 \end{pmatrix}, \begin{pmatrix} 2 \\ 0 \\ 0 \end{pmatrix}, \begin{pmatrix} 0 \\ 0 \\ 4 \end{pmatrix} \right\}.$$

*Részletes indoklás:*
1. **Közvetlenül a definícióból:** Ha $c_1 o_1 + c_2 o_2 + c_3 o_3 = (0, 0, 0)^T$, akkor összeadva:
   $$\begin{pmatrix} 2c_2 \\ 3c_1 \\ 4c_3 \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 0 \end{pmatrix} \implies c_2 = 0,\ c_1 = 0,\ c_3 = 0.$$
   (Az oszlopvektorok a standard $e_2, e_1, e_3$ egységvektorok nem nulla skalárszorosai!)
2. **Gauss-eliminációval / determinánssal:** Egyetlen sorcserével ($S_1 \leftrightarrow S_2$) a mátrix a $\operatorname{diag}(3, 2, 4)$ diagonális mátrixba megy át, amely lépcsős alakú és $3$ nem nulla sora (vezéreleme) van, determinánsa pedig $\det(A_1) = -3 \cdot 2 \cdot 4 = -24 \neq 0$. Így a sor- és oszloprang is $3$, és mivel az egész $\{o_1, o_2, o_3\}$ rendszer független, önmaga az egyetlen maximális független részrendszere.

---

### (b) $A_2 = \begin{pmatrix} 1 & 1 & 1 \\ 2 & 2 & 2 \\ -1 & -1 & -1 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_2) = \operatorname{rang}_{\text{oszlop}}(A_2) = \operatorname{rang}(A_2) = \mathbf{1}$.
- **Függetlenség:** Sem a sorvektorok, sem az oszlopvektorok **nem függetlenek** (mindkét rendszer **lineárisan összefüggő**).
- **Maximális lineárisan független oszloprendszer:** Bármelyik egyetlen oszlopvektor önmagában, például:
  $$\{o_1\} = \left\{ \begin{pmatrix} 1 \\ 2 \\ -1 \end{pmatrix} \right\} \qquad (\text{vagy } \{o_2\} \text{ vagy } \{o_3\}).$$

*Részletes indoklás:*
- *Oszlopok vizsgálata:* Mindhárom oszlopvektor szó szerint ugyanaz a nem nulla vektor: $o_1 = o_2 = o_3 = (1, 2, -1)^T \neq \mathbf{0}$. Mivel $1 \cdot o_1 - 1 \cdot o_2 + 0 \cdot o_3 = \mathbf{0}$ nemtriviális nullakombináció, az oszlopok lineárisan összefüggők. Az általuk generált altér $\operatorname{span}(o_1, o_2, o_3) = \operatorname{span}(o_1)$ egyetlen origón átmenő egyenes ($1$-dimenziós altér), így az oszloprang $1$. Egyetlen nem nulla vektor önmagában mindig független, és mivel $o_2 = o_1$, $o_3 = o_1$ kifejezhető belőle, az $\{o_1\}$ egyelemű halmaz maximális független oszloprendszer.
- *Sorok vizsgálata:* $s_1 = (1, 1, 1)$, $s_2 = (2, 2, 2) = 2s_1$ és $s_3 = (-1, -1, -1) = -s_1$. Mindhárom sor az első sor skalárszorosa (pl. $2s_1 - s_2 = 0$), így a sorvektorok is lineárisan összefüggők, és a sorrang is $1$ (Gauss-eliminációval $S_2 \leftarrow S_2 - 2S_1$ és $S_3 \leftarrow S_3 + S_1$ után csak az 1. sor marad nem nulla).

---

### (c) $A_3 = \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 1 & 1 & 1 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_3) = \operatorname{rang}_{\text{oszlop}}(A_3) = \operatorname{rang}(A_3) = \mathbf{2}$.
- **Függetlenség:** Sem a sorvektorok, sem az oszlopvektorok **nem függetlenek** (mindkét rendszer **lineárisan összefüggő**).
- **Maximális lineárisan független oszloprendszer:** Bármely két oszlopvektor (például a lépcsős alak vezérelemeinek megfelelő első két oszlop):
  $$\{o_1, o_2\} = \left\{ \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix}, \begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix} \right\} \qquad (\text{de } \{o_1, o_3\} \text{ és } \{o_2, o_3\} \text{ is megfelelő}).$$

*Részletes indoklás:*
1. **Hozzuk lépcsős alakra a mátrixot Gauss-eliminációval:**
   $$\begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 1 & 1 & 1 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_1} \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 0 & 1 & -1 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_2} \begin{pmatrix} \fbox{1} & 0 & 2 \\ 0 & \fbox{1} & -1 \\ 0 & 0 & 0 \end{pmatrix}.$$
2. **A rang leolvasása:**
   A lépcsős alakban pontosan **2 darab nem nulla sor** (és 2 darab bekeretezett vezérelem/pivot) maradt, a 3. sor pedig kinullázódott. Ezért:
   $$\operatorname{rang}_{\text{sor}}(A_3) = \operatorname{rang}_{\text{oszlop}}(A_3) = 2.$$
3. **Miért összefüggők a sorok és az oszlopok?**
   Mivel 3 sorvektorunk és 3 oszlopvektorunk van, de a rangjuk csak $2 < 3$, mindkét háromelemű rendszer lineárisan összefüggő. Konkrétan:
   - *Sorok közötti összefüggés:* az eliminációból látszik, hogy $s_3 - s_1 - s_2 = 0$, azaz $s_3 = s_1 + s_2$ (a 3. sor az első két sor összege: $(1,0,2) + (0,1,-1) = (1,1,1)$).
   - *Oszlopok közötti összefüggés:* a redukált lépcsős alak 3. oszlopa $(2, -1, 0)^T = 2 \cdot (1, 0, 0)^T - 1 \cdot (0, 1, 0)^T$, és pontosan ugyanez a kapcsolat áll fenn az eredeti oszlopok között is:
     $$o_3 = \begin{pmatrix} 2 \\ -1 \\ 1 \end{pmatrix} = 2 \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix} - 1 \begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix} = 2o_1 - o_2 \iff 2o_1 - o_2 - o_3 = \mathbf{0}.$$
4. **Maximális független oszloprendszer:**
   A lépcsős alak vezérelemei az **1. és a 2. oszlopban** állnak, így az eredeti mátrix $\{o_1, o_2\}$ oszloppárja garantáltan lineárisan független (nem egymás skalárszorosai), és mivel $o_3 = 2o_1 - o_2 \in \operatorname{span}(o_1, o_2)$, az $\{o_1, o_2\}$ rendszer maximális független részrendszert alkot.

---

### (d) $A_4 = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 0 & 0 & 1 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_4) = \operatorname{rang}_{\text{oszlop}}(A_4) = \operatorname{rang}(A_4) = \mathbf{3}$.
- **Függetlenség:** Mind a sorvektorok, mind az oszlopvektorok **lineárisan függetlenek**.
- **Maximális lineárisan független oszloprendszer:** Mindhárom oszlopvektor együttesen:
  $$\{o_1, o_2, o_3\} = \left\{ \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix}, \begin{pmatrix} 3 \\ 4 \\ 1 \end{pmatrix} \right\}.$$

*Részletes indoklás:*
A mátrix már eleve **felső háromszög alakú** (lépcsős alakú), és mindhárom sorában van nem nulla vezérelem (a főátlóban álló három $1$-es: $\det(A_4) = 1 \cdot 1 \cdot 1 = 1 \neq 0$). Ezért a sorrang és az oszloprang is $3$, mind a három sorvektor, mind a három oszlopvektor lineárisan független, és a teljes $\{o_1, o_2, o_3\}$ oszloprendszer maximális független.

::: elmelet
**Elméleti háttér és bizonyítás — a Frobenius-féle rangtétel ($\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}_{\text{oszlop}}(A)$) és a vezérelemes oszlopok módszere.**

**Tétel (Rangtétel):** *Bármely $A \in \mathbb{R}^{m \times n}$ mátrix sorrangja és oszloprangja egyenlő. Ráadásul ha az $A$ mátrixot elemi sorműveletekkel egy $R$ lépcsős alakra hozzuk, akkor:*
1. *a sorrang megegyezik $R$ nem nulla sorainak számával ($r$);*
2. *az $R$ lépcsős alakban pontosan ugyanazok a lineáris összefüggések állnak fenn az oszlopok között, mint az eredeti $A$ mátrixban, ezért az $R$ **vezérelemeit (pivotjait) tartalmazó $j_1 < j_2 < \dots < j_r$ oszlopindexekhez** tartozó eredeti $\{o_{j_1}, o_{j_2}, \dots, o_{j_r}\}$ oszlopok maximális lineárisan független részrendszert (az oszloptér egy bázisát) alkotják $A$ oszlopai között!*

**Bizonyítás:**
1. *Az elemi sorműveletek nem változtatják a sorteret és a sorrangot:*
   Egy elemi sorművelet során az új sorok a régi sorok lineáris kombinációi, és megfordítva (mivel minden elemi sorművelet megfordítható), a régi sorok is az új sorok lineáris kombinációi. Így a sorok által kifeszített altér (a sortér) változatlan marad: $\operatorname{span}(A \text{ sorai}) = \operatorname{span}(R \text{ sorai})$.
   A lépcsős $R$ mátrix $r$ darab nem nulla sora lineárisan független (mert az $i$-edik sor vezéreleme a $j_i$-edik oszlopban áll, ahol minden alatta lévő sorban $0$ áll, így fentről lefelé haladva egy nullakombinációban minden együttható csak $0$ lehet). Tehát $\operatorname{rang}_{\text{sor}}(A) = r$.
2. *Az elemi sorműveletek megőrzik az oszlopok közötti összes lineáris összefüggést:*
   Jelölje $o_1, \dots, o_n$ az $A$ mátrix oszlopait, $r_1, \dots, r_n$ pedig az $R$ lépcsős mátrix oszlopait.
   Az $A$ oszlopai között fennálló $c_1 o_1 + \dots + c_n o_n = \mathbf{0}$ összefüggés mátrixos alakban: $A\mathbf{c} = \mathbf{0}$.
   Mivel $R$ az $A$-ból megfordítható elemi sorműveletekkel (azaz egy invertálható $P$ mátrixszal való bal oldali szorzással: $R = PA$) keletkezik:
   $$A\mathbf{c} = \mathbf{0} \iff P A\mathbf{c} = \mathbf{0} \iff R\mathbf{c} = \mathbf{0} \iff c_1 r_1 + \dots + c_n r_n = \mathbf{0}.$$
   Tehát az $A$ mátrix oszlopainak egy részhalmaza **pontosan akkor** lineárisan független, ha az $R$ lépcsős mátrix megfelelő indexű oszlopai lineárisan függetlenek!
3. *Az oszloprang meghatározása $R$-ből:*
   Az $R$ lépcsős mátrixban csak az első $r$ sor nem nulla, az alatta lévő $m - r$ sor csupa $0$.
   - A $j_1 < j_2 < \dots < j_r$ vezérelemes oszlopok felső $r$ koordinátája egy nem nulla főátlójú $r \times r$-es felső háromszögmátrixot alkot, így ez az $r$ darab oszlop **lineárisan független**.
   - Bármely további $r_k$ oszlopnak csak az első $r$ koordinátája lehet nem nulla, így kifejezhető az $r$ darab vezérelemes oszlop lineáris kombinációjaként.
   Ezért az $R$ (és a 2. pont miatt az eredeti $A$) oszlopainak maximális független részrendszere pontosan $r$ elemű ($\{o_{j_1}, \dots, o_{j_r}\}$), tehát $\operatorname{rang}_{\text{oszlop}}(A) = r = \operatorname{rang}_{\text{sor}}(A)$. $\blacksquare$
:::

---

## 2. feladat (házi feladat)

Döntsük el, hogy a $v_1 = (1, 2, 3)$, $v_2 = (0, 1, 1)$ és $v_3 = (1, 3, 4)$ vektorok lineárisan függetlenek-e $\mathbb{R}^3$-ben.

**Megoldás.**

A vektorok **nem függetlenek (lineárisan összefüggők)**.

Három különböző, egyaránt tanulságos módszerrel is igazoljuk:

### 1. módszer: Közvetlen észrevétel és a definíció alkalmazása
Vizsgáljuk meg a három vektor koordinátáit! Észrevehetjük, hogy az első két vektor koordinátánkénti összege éppen a harmadik vektort adja:
$$v_1 + v_2 = (1 + 0,\ 2 + 1,\ 3 + 1) = (1, 3, 4) = v_3.$$
Rendezzük át ezt az egyenlőséget úgy, hogy a jobb oldalon a nullvektor álljon:
$$1 \cdot v_1 + 1 \cdot v_2 + (-1) \cdot v_3 = (0, 0, 0).$$
Ezzel előállítottuk a nullvektort a $v_1, v_2, v_3$ vektorok olyan lineáris kombinációjaként, amelyben az együtthatók ($c_1 = 1, c_2 = 1, c_3 = -1$) nem mind nullák. A definíció szerint tehát a $\{v_1, v_2, v_3\}$ vektorrendszer **lineárisan összefüggő**.

### 2. módszer: Homogén lineáris egyenletrendszerrel / Gauss-eliminációval
Keressük meg az összes olyan $(c_1, c_2, c_3) \in \mathbb{R}^3$ együtthatóhármast, amelyre $c_1 v_1 + c_2 v_2 + c_3 v_3 = (0, 0, 0)$:
$$\begin{cases}
1 c_1 + 0 c_2 + 1 c_3 = 0 \\
2 c_1 + 1 c_2 + 3 c_3 = 0 \\
3 c_1 + 1 c_2 + 4 c_3 = 0
\end{cases}$$
Írjuk a vektorokat sorként egy mátrixba, és hozzuk lépcsős alakra:
$$M = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 1 & 3 & 4 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_1} \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_2} \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{pmatrix}.$$
A lépcsős alakban keletkezett egy csupa nulla sor, így $\operatorname{rang}(v_1, v_2, v_3) = 2 < 3$, tehát a $3$ vektor **lineárisan összefüggő**.

### 3. módszer: Determinánssal
Mivel $\mathbb{R}^3$-ban (3-dimenziós térben) pontosan $3$ vektorunk van, az általuk alkotott $M$ négyzetes mátrix determinánsa eldönti a függetlenséget. Fejtsük ki $\det M$-et az első oszlop szerint:
$$\det M = \begin{vmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 1 & 3 & 4 \end{vmatrix} = 1 \cdot \begin{vmatrix} 1 & 1 \\ 3 & 4 \end{vmatrix} - 0 + 1 \cdot \begin{vmatrix} 2 & 3 \\ 1 & 1 \end{vmatrix} = 1 \cdot (4 - 3) + 1 \cdot (2 - 3) = 1 - 1 = 0.$$
Mivel $\det M = 0$, a vektorok **lineárisan összefüggők**.

::: elmelet
**Elméleti háttér és bizonyítás — a lineáris függetlenség és a determináns kapcsolata $\mathbb{R}^n$-ben.**

**Tétel:** *Az $\mathbb{R}^n$ vektortér $n$ darab vektora, $v_1, v_2, \dots, v_n \in \mathbb{R}^n$ pontosan akkor lineárisan független, ha az általuk oszlopokként (vagy sorokként) alkotott $M = [v_1 \mid v_2 \mid \dots \mid v_n] \in \mathbb{R}^{n \times n}$ négyzetes mátrix determinánsa nem nulla ($\det M \neq 0$).*

**Bizonyítás:**
Írjuk fel a lineáris függetlenséget definiáló vektoregyenletet:
$$c_1 v_1 + c_2 v_2 + \dots + c_n v_n = \mathbf{0} \iff M \mathbf{c} = \mathbf{0},$$
ahol $\mathbf{c} = (c_1, \dots, c_n)^T \in \mathbb{R}^n$.
1. **Ha $\det M \neq 0$:** Ekkor a 8. feladatsorban bizonyított tétel szerint létezik az $M^{-1} = \frac{1}{\det M}\operatorname{adj} M$ inverz mátrix. Az $M\mathbf{c} = \mathbf{0}$ egyenletet balról $M^{-1}$-gyel megszorozva kapjuk:
   $$\mathbf{c} = M^{-1}\mathbf{0} = \mathbf{0} \implies c_1 = c_2 = \dots = c_n = 0.$$
   Tehát csak a triviális megoldás létezik, vagyis $v_1, \dots, v_n$ lineárisan függetlenek.
2. **Ha $\det M = 0$:** Ekkor a Gauss-elimináció során a mátrix lépcsős alakjában nem lehet mind az $n$ sorban nem nulla vezérelem (hiszen akkor a lépcsős felső háromszögmátrix főátlójának szorzata, és így $\det M$ is nem nulla lenne). Tehát a lépcsős alakban keletkezik legalább egy csupa nulla sor, azaz a vezérelemes ismeretlenek száma $r < n$, így marad legalább $n - r \ge 1$ **szabad paraméter** az $M\mathbf{c} = \mathbf{0}$ homogén egyenletrendszerben! A szabad paraméternek nem nulla értéket (pl. $1$-et) adva kapunk egy $\mathbf{c} \neq \mathbf{0}$ nemtriviális megoldást, tehát $v_1, \dots, v_n$ lineárisan összefüggők. $\blacksquare$
:::

---

## 3. feladat

Legyenek adottak a következő vektorok $\mathbb{R}^3$-ben: $u_1 = (1, -1, 0)$, $u_2 = (2, 0, 1)$, $u_3 = (0, 2, 1)$ és $u_4 = (3, -1, 1)$. Adjunk meg ezen vektorok egy maximális lineárisan független részrendszerét.

**Megoldás.**

**Egy maximális lineárisan független részrendszer például:**
$$\{u_1, u_2\} = \big\{(1, -1, 0),\ (2, 0, 1)\big\}.$$
*(A vektorrendszer rangja $2$, és a négy vektor közül bármelyik kettő választása maximális lineárisan független részrendszert alkot!)*

**Részletes levezetés két módszerrel:**

### 1. módszer: Az oszlopokba írt mátrix lépcsős alakra hozásával (pivot-oszlopok módszere)
Írjuk be az $u_1, u_2, u_3, u_4$ vektorokat egy $3 \times 4$-es $A$ mátrix **oszlopaiba**, és hozzuk a mátrixot redukált lépcsős alakra:
$$A = \begin{pmatrix} 1 & 2 & 0 & 3 \\ -1 & 0 & 2 & -1 \\ 0 & 1 & 1 & 1 \end{pmatrix} \xrightarrow{S_2 \leftarrow S_2 + S_1} \begin{pmatrix} 1 & 2 & 0 & 3 \\ 0 & 2 & 2 & 2 \\ 0 & 1 & 1 & 1 \end{pmatrix} \xrightarrow{\substack{S_2 \leftarrow \frac{1}{2}S_2 \\ S_3 \leftarrow S_3 - S_2}} \begin{pmatrix} \fbox{1} & 2 & 0 & 3 \\ 0 & \fbox{1} & 1 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix} \xrightarrow{S_1 \leftarrow S_1 - 2S_2} \begin{pmatrix} \fbox{1} & 0 & -2 & 1 \\ 0 & \fbox{1} & 1 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix}.$$
Mit olvasunk le a redukált lépcsős alakból?
1. **A rang:** A nem nulla sorok (vezérelemek) száma $2$, tehát $\operatorname{rang}(u_1, u_2, u_3, u_4) = 2$. Minden maximális független részrendszernek pontosan $2$ elemből kell állnia.
2. **A maximális független részrendszer:** A vezéregyesek az **1. és a 2. oszlopban** állnak, ezért az első két oszlopnak megfelelő **$\{u_1, u_2\}$** részrendszer maximális lineárisan független!
3. **A többi vektor kifejezése a bázisból:** A redukált lépcsős alak 3. oszlopa $(-2, 1, 0)^T$, a 4. oszlopa $(1, 1, 0)^T$. Az 1. feladat elméleti háttere szerint az oszlopok között pontosan ugyanezek a lineáris kombinációk állnak fenn az eredeti mátrixban is:
   $$u_3 = -2u_1 + 1u_2, \qquad u_4 = 1u_1 + 1u_2.$$
   *Ellenőrzés:*
   - $-2u_1 + u_2 = -2(1, -1, 0) + (2, 0, 1) = (0, 2, 1) = u_3$ ✓
   - $u_1 + u_2 = (1, -1, 0) + (2, 0, 1) = (3, -1, 1) = u_4$ ✓.

### 2. módszer: A sorokba írt mátrix lépcsős alakra hozásával
Ha a vektorokat sorként írjuk be egy $4 \times 3$-as mátrixba:
$$M = \begin{pmatrix} 1 & -1 & 0 \\ 2 & 0 & 1 \\ 0 & 2 & 1 \\ 3 & -1 & 1 \end{pmatrix} \xrightarrow{\substack{S_2 \leftarrow S_2 - 2S_1 \\ S_4 \leftarrow S_4 - 3S_1}} \begin{pmatrix} 1 & -1 & 0 \\ 0 & 2 & 1 \\ 0 & 2 & 1 \\ 0 & 2 & 1 \end{pmatrix} \xrightarrow{\substack{S_3 \leftarrow S_3 - S_2 \\ S_4 \leftarrow S_4 - S_2}} \begin{pmatrix} 1 & -1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
Az első két sor nem nulla maradt, míg a 3. és 4. sor az első két sor kombinációjaként kinullázódott ($u_3 = u_2 - 2u_1$ és $u_4 = u_1 + u_2$), így az első két sorhoz tartozó $\{u_1, u_2\}$ maximális független részrendszer.

::: elmelet
**Elméleti háttér és bizonyítás — a maximális független részrendszer jellemzése és a Steinitz-féle kicserélési tétel.**

**1. Tétel (Maximális független részrendszer és bázis):** *Legyen $S$ egy véges vektorrendszer egy $V$ vektortérben, és $S' \subseteq S$ egy lineárisan független részhalmaza. Ekkor az alábbi két állítás ekvivalens:*
1. $S'$ **maximális** lineárisan független részrendszer $S$-ben (azaz bármely $v \in S \setminus S'$ esetén $S' \cup \{v\}$ már összefüggő);
2. $S'$ generálja az egész $S$-et, azaz $S \subseteq \operatorname{span}(S')$ (és így $\operatorname{span}(S') = \operatorname{span}(S)$, tehát $S'$ **bázisa** a $\operatorname{span}(S)$ altérnek).

**Bizonyítás:**
Legyen $S' = \{v_1, \dots, v_r\}$ lineárisan független, és $v \in S \setminus S'$ tetszőleges.
- **$(1) \implies (2)$:** Mivel $S'$ maximális független, az $\{v_1, \dots, v_r, v\}$ rendszer már lineárisan összefüggő, tehát léteznek nem mind nulla $c_1, \dots, c_r, c$ skalárok, hogy:
  $$c_1 v_1 + \dots + c_r v_r + c v = 0.$$
  Itt $c \neq 0$ kell legyen! (Ugyanis ha $c = 0$ lenne, akkor $c_1 v_1 + \dots + c_r v_r = 0$ lenne úgy, hogy valamelyik $c_i \neq 0$, ami ellentmondana annak, hogy $S' = \{v_1, \dots, v_r\}$ lineárisan független!)
  Mivel $c \neq 0$, leoszthatunk $c$-vel:
  $$v = \left(-\frac{c_1}{c}\right) v_1 + \dots + \left(-\frac{c_r}{c}\right) v_r \in \operatorname{span}(S').$$
  Mivel ez minden $v \in S$-re igaz, $S \subseteq \operatorname{span}(S')$.
- **$(2) \implies (1)$:** Ha $S \subseteq \operatorname{span}(S')$, akkor bármely $v \in S \setminus S'$ felírható $v = c_1 v_1 + \dots + c_r v_r$ alakban, ahonnan $c_1 v_1 + \dots + c_r v_r + (-1)v = 0$ egy nemtriviális nullakombináció (hiszen $v$ együtthatója $-1 \neq 0$), így $S' \cup \{v\}$ összefüggő. $\blacksquare$

**2. Tétel (Steinitz-féle kicserélési lemma és a rang jóldefiniáltsága):** *Ha egy $U = \operatorname{span}(w_1, \dots, w_m)$ altér generálható $m$ darab vektorral, akkor $U$-ban bármely lineárisan független $\{v_1, \dots, v_k\}$ rendszer elemszáma legfeljebb $m$ ($k \le m$). Következésképpen egy altér bármely két bázisa (és egy vektorrendszer bármely két maximális független részrendszere) **ugyanannyi elemből áll**!*
*Bizonyítás:* Ha $k > m$ lenne, akkor a $v_j = \sum_{i=1}^m a_{ij} w_i$ kifejtések együtthatóiból alkotott $A = (a_{ij}) \in \mathbb{R}^{m \times k}$ mátrixnak több oszlopa ($k$) lenne, mint sora ($m$). Ekkor az $A\mathbf{c} = \mathbf{0}$ homogén egyenletrendszerben a Gauss-elimináció során legfeljebb $m < k$ vezérelem keletkezhet, így van legalább $k - m \ge 1$ szabad ismeretlen, tehát létezik $\mathbf{c} \neq \mathbf{0}$ nemtriviális megoldás! Ekkor viszont $\sum_{j=1}^k c_j v_j = \sum_{i=1}^m (A\mathbf{c})_i w_i = 0$, ami ellentmond $v_1, \dots, v_k$ függetlenségének!
Ha tehát $B_1$ és $B_2$ két bázis (maximális független részrendszer), akkor $B_1$ független és $B_2$ generátorrendszer $\implies |B_1| \le |B_2|$; szerepüket felcserélve $|B_2| \le |B_1|$, tehát $|B_1| = |B_2|$. $\blacksquare$
:::

---

## 4. feladat

Igazoljuk az alábbi állításokat a lineáris függetlenséggel kapcsolatban.

(1) Ha egy vektorrendszer tartalmaz két azonos vektort, akkor lineárisan összefüggő.

(2) Ha a $\{v_1, v_2, v_3\}$ vektorrendszer lineárisan független, akkor a $\{v_1 + v_2, v_2 + v_3, v_3 + v_1\}$ rendszer is lineárisan független.

(3) Ha a $\{v_1, v_2, \ldots, v_k\}$ rendszer lineárisan összefüggő, akkor bármilyen $u$ vektorra a $\{v_1, v_2, \ldots, v_k, u\}$ rendszer is összefüggő marad.

**Megoldás.**

### (1) Két azonos vektort tartalmazó rendszer összefüggősége
**Bizonyítás.**
Legyen $(v_1, v_2, \dots, v_k)$ egy olyan vektorrendszer, amelyben szerepel két azonos vektor: $v_i = v_j$ valamely $1 \le i < j \le k$ indexpárra.
Válasszuk a $v_i$ együtthatóját $c_i = 1$-nek, a $v_j$ együtthatóját $c_j = -1$-nek, az összes többi $m \notin \{i, j\}$ indexre pedig legyen $c_m = 0$:
$$1 \cdot v_i + (-1) \cdot v_j + \sum_{\substack{m=1 \\ m \neq i, j}}^k 0 \cdot v_m = v_i - v_j = 0 \qquad (\text{mivel } v_i = v_j).$$
Ebben a lineáris kombinációban az eredmény a nullvektor, miközben az együtthatók nem mind nullák ($c_i = 1 \neq 0$ és $c_j = -1 \neq 0$). A definíció szerint a vektorrendszer **lineárisan összefüggő**. $\blacksquare$

---

### (2) A $\{v_1 + v_2,\ v_2 + v_3,\ v_3 + v_1\}$ rendszer függetlensége
**Bizonyítás.**
Jelöljük az új vektorokat $w_1 = v_1 + v_2$, $w_2 = v_2 + v_3$ és $w_3 = v_3 + v_1$-gyel.
A lineáris függetlenség definíciója szerint induljunk ki a $w_1, w_2, w_3$ vektorok egy tetszőleges nullakombinációjából:
$$c_1 w_1 + c_2 w_2 + c_3 w_3 = 0 \qquad (c_1, c_2, c_3 \in \mathbb{R}).$$
Azt kell belátnunk, hogy ebből szükségszerűen $c_1 = c_2 = c_3 = 0$ következik.
1. **Behelyettesítés és átcsoportosítás:**
   Írjuk be a $w_1, w_2, w_3$ kifejezéseit, bontsuk fel a zárójeleket, majd gyűjtsük össze az eredeti $v_1, v_2, v_3$ vektorok együtthatóit:
   $$c_1(v_1 + v_2) + c_2(v_2 + v_3) + c_3(v_3 + v_1) = 0$$
   $$\Longleftrightarrow \quad (c_1 + c_3) v_1 + (c_1 + c_2) v_2 + (c_2 + c_3) v_3 = 0.$$
2. **Az eredeti rendszer függetlenségének felhasználása:**
   A feladat feltevése szerint a $\{v_1, v_2, v_3\}$ rendszer **lineárisan független**! Ezért a belőlük képzett fenti lineáris kombináció csak úgy adhatja a nullvektort, ha $v_1$, $v_2$ és $v_3$ együtthatója külön-külön mind $0$:
   $$\begin{cases}
   c_1 + c_3 = 0 & (1) \\
   c_1 + c_2 = 0 & (2) \\
   c_2 + c_3 = 0 & (3)
   \end{cases}$$
3. **Az egyenletrendszer megoldása:**
   Adjuk össze a három egyenletet (vagy fejezzük ki az első kettőből $c_3 = -c_1$, $c_2 = -c_1$ értékeit):
   $$2(c_1 + c_2 + c_3) = 0 \implies c_1 + c_2 + c_3 = 0.$$
   Ebből egyenként kivonva a $(3)$, $(1)$, $(2)$ egyenleteket:
   $$c_1 = (c_1 + c_2 + c_3) - (c_2 + c_3) = 0 - 0 = 0,$$
   $$c_2 = (c_1 + c_2 + c_3) - (c_1 + c_3) = 0 - 0 = 0,$$
   $$c_3 = (c_1 + c_2 + c_3) - (c_1 + c_2) = 0 - 0 = 0.$$
   Mivel csak a triviális $c_1 = c_2 = c_3 = 0$ megoldás létezik, a $\{v_1 + v_2,\ v_2 + v_3,\ v_3 + v_1\}$ rendszer **lineárisan független**. $\blacksquare$

*(Mátrixos bizonyítás: Az egyenletrendszer együtthatómátrixa $C = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$, amelynek determinánsa Sarrus-szabállyal $\det C = (1 + 0 + 1) - (0 + 0 + 0) = 2 \neq 0$, így a $C\mathbf{c} = \mathbf{0}$ homogén rendszernek csak a $\mathbf{c} = \mathbf{0}$ megoldása van.)*

---

### (3) Összefüggő rendszer bővítése összefüggő marad
**Bizonyítás.**
Mivel a $\{v_1, v_2, \dots, v_k\}$ rendszer a feltétel szerint lineárisan összefüggő, a definíció alapján léteznek olyan $c_1, c_2, \dots, c_k \in \mathbb{R}$ skalárok, amelyek **nem mind nullák** (azaz van olyan $i \in \{1, \dots, k\}$, amelyre $c_i \neq 0$), és amelyekre:
$$c_1 v_1 + c_2 v_2 + \dots + c_k v_k = 0.$$
Vegyük most a kibővített $\{v_1, v_2, \dots, v_k, u\}$ rendszert, és válasszuk az új $u$ vektor együtthatóját $c_{k+1} = 0$-nak! Ekkor:
$$c_1 v_1 + c_2 v_2 + \dots + c_k v_k + 0 \cdot u = 0 + 0 = 0.$$
Ebben a kibővített $(c_1, c_2, \dots, c_k, 0)$ együtthatósorozatban továbbra is szerepel a nem nulla $c_i \neq 0$ együttható, tehát nemtriviális nullakombinációt kaptunk a $\{v_1, \dots, v_k, u\}$ rendszerre. Következésképpen a bővített rendszer is **lineárisan összefüggő**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a lineáris összefüggőség karakterizációs tétele és a koordináták egyértelműsége.**

**1. Tétel (A lineáris függetlenség és összefüggőség alapvető tulajdonságai):**
- *Monotonitás:* Összefüggő rendszer minden bővítése összefüggő (4/3. feladat), és ennek kontrapozíciójaként: **lineárisan független rendszer minden részrendszere is lineárisan független**.
- *Nullvektor:* Bármely rendszer, amely tartalmazza a $0$ nullvektort, lineárisan összefüggő (hiszen $1 \cdot 0 + \sum 0 \cdot v_i = 0$).
- *Kifejezhetőség:* Egy $k \ge 2$ elemű $\{v_1, \dots, v_k\}$ rendszer **pontosan akkor** lineárisan összefüggő, ha valamelyik eleme előáll a többi elem lineáris kombinációjaként.
  *Bizonyítás:*
  - ($\implies$): Ha $\sum_{i=1}^k c_i v_i = 0$ és valamely $c_j \neq 0$, akkor $c_j$-vel leosztva: $v_j = \sum_{i \neq j} \left(-\frac{c_i}{c_j}\right) v_i$.
  - ($\impliedby$): Ha $v_j = \sum_{i \neq j} \alpha_i v_i$, akkor $\sum_{i \neq j} \alpha_i v_i + (-1)v_j = 0$, ahol a $v_j$ együtthatója $-1 \neq 0$. $\blacksquare$

**2. Tétel (A koordináták egyértelműsége):** *Egy $\{v_1, \dots, v_k\}$ rendszer pontosan akkor lineárisan független, ha a $\operatorname{span}(v_1, \dots, v_k)$ altér minden $w$ vektora **egyértelműen** írható fel a $v_1, \dots, v_k$ lineáris kombinációjaként.*
*Bizonyítás:* Tegyük fel, hogy egy $w$ vektornak két előállítása van:
$$w = \alpha_1 v_1 + \dots + \alpha_k v_k = \beta_1 v_1 + \dots + \beta_k v_k.$$
A két oldalt kivonva egymásból:
$$(\alpha_1 - \beta_1) v_1 + \dots + (\alpha_k - \beta_k) v_k = 0.$$
Ha $\{v_1, \dots, v_k\}$ lineárisan független, akkor minden $i$-re $\alpha_i - \beta_i = 0$, azaz $\alpha_i = \beta_i$ (az előállítás egyértelmű). Megfordítva, ha minden vektor (speciálisan a $w = 0$ nullvektor) előállítása egyértelmű, akkor a $0 = 0 v_1 + \dots + 0 v_k$ triviális előállításon kívül nincs más nullakombináció, tehát a rendszer független. $\blacksquare$
:::

---

## 5. feladat

Tegyük fel, hogy az $a, b, c$ vektorok lineárisan függetlenek egy $V$ vektortérben. Igazoljuk, hogy ha egy $x \in V$ vektorra az $\{a+x, b+x, c+x\}$ vektorrendszer lineárisan összefüggő, akkor $x$ felírható az $a, b$ és $c$ vektorok lineáris kombinációjaként.

**Megoldás.**

**Bizonyítás.**

1. **Az összefüggőség felírása:**
   Mivel az $\{a + x,\ b + x,\ c + x\}$ vektorrendszer a feltétel szerint lineárisan összefüggő, a definíció alapján léteznek olyan $\alpha, \beta, \gamma \in \mathbb{R}$ skalárok, amelyek **nem mind nullák** ($(\alpha, \beta, \gamma) \neq (0, 0, 0)$), és amelyekre:
   $$\alpha(a + x) + \beta(b + x) + \gamma(c + x) = 0.$$
   Bontsuk fel a zárójeleket, és különítsük el az $x$-et tartalmazó tagokat:
   $$\alpha a + \beta b + \gamma c + (\alpha + \beta + \gamma)x = 0.$$

2. **Kulcslépés — bizonyítsuk be, hogy $\alpha + \beta + \gamma \neq 0$:**
   Ahhoz, hogy a fenti egyenletből $x$-et ki tudjuk fejezni, el kell tudnunk osztani az $x$ előtti $S = \alpha + \beta + \gamma$ együtthatóval. Lássuk be **indirekt úton**, hogy $S \neq 0$!
   - *Indirekt feltevés:* Tegyük fel, hogy $\alpha + \beta + \gamma = 0$.
   - Ekkor az egyenletben az $(\alpha + \beta + \gamma)x = 0 \cdot x = 0$ tag kiesik, így az egyenlet a következőre egyszerűsödik:
     $$\alpha a + \beta b + \gamma c = 0.$$
   - A feladat feltétele szerint azonban az $\{a, b, c\}$ vektorrendszer **lineárisan független**! Ezért az $\alpha a + \beta b + \gamma c = 0$ egyenlőségből szükségszerűen következik, hogy:
     $$\alpha = 0, \qquad \beta = 0, \qquad \gamma = 0.$$
   - Ez viszont **ellentmond** annak, hogy $\alpha, \beta, \gamma$ nem mind nullák!
   - Az ellentmondás bizonyítja, hogy az indirekt feltevés hamis volt, tehát:
     $$S = \alpha + \beta + \gamma \neq 0.$$

3. **Az $x$ vektor kifejezése:**
   Rendezzük át az $\alpha a + \beta b + \gamma c + S x = 0$ egyenletet, és osszunk a nem nulla $S = \alpha + \beta + \gamma$ skalárral:
   $$(\alpha + \beta + \gamma)x = -\alpha a - \beta b - \gamma c$$
   $$\Longrightarrow \quad x = \left(-\frac{\alpha}{\alpha + \beta + \gamma}\right) a + \left(-\frac{\beta}{\alpha + \beta + \gamma}\right) b + \left(-\frac{\gamma}{\alpha + \beta + \gamma}\right) c.$$
   Ezzel explicit módon felírtuk $x$-et az $a, b, c$ vektorok lineáris kombinációjaként ($x \in \operatorname{span}(a, b, c)$). $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a tétel megfordítása (affin hipersík és eltolt bázisok).**

**Általános Tétel (Szükséges és elégséges feltétel):** *Legyenek $v_1, v_2, \dots, v_n \in V$ lineárisan független vektorok, és legyen $x \in V$. Ekkor az eltolt $\{v_1 + x,\ v_2 + x,\ \dots,\ v_n + x\}$ vektorrendszer **pontosan akkor** lineárisan összefüggő, ha $x$ előáll $v_1, \dots, v_n$ olyan lineáris kombinációjaként, amelyben az együtthatók összege $-1$:*
$$x = \lambda_1 v_1 + \lambda_2 v_2 + \dots + \lambda_n v_n, \qquad \text{ahol} \qquad \sum_{i=1}^n \lambda_i = -1.$$

**Bizonyítás:**
1. **($\implies$):** Pontosan az 5. feladat megoldásában látott módon: ha $\sum_{i=1}^n \alpha_i (v_i + x) = 0$ nem mind nulla $\alpha_i$-kkal, akkor $S = \sum_{i=1}^n \alpha_i \neq 0$ (különben $\sum \alpha_i v_i = 0 \implies \alpha_i = 0$ lenne), és $\lambda_i = -\frac{\alpha_i}{S}$ választással $x = \sum_{i=1}^n \lambda_i v_i$, ahol az együtthatók összege:
   $$\sum_{i=1}^n \lambda_i = \sum_{i=1}^n \left(-\frac{\alpha_i}{S}\right) = -\frac{\sum_{i=1}^n \alpha_i}{S} = -\frac{S}{S} = -1.$$
2. **($\impliedby$):** Megfordítva, ha $x = \sum_{i=1}^n \lambda_i v_i$ úgy, hogy $\sum_{i=1}^n \lambda_i = -1$, akkor (mivel az összegük $-1 \neq 0$, a $\lambda_i$ együtthatók biztosan nem mind nullák!) számítsuk ki a $\sum_{i=1}^n \lambda_i (v_i + x)$ lineáris kombinációt:
   $$\sum_{i=1}^n \lambda_i (v_i + x) = \sum_{i=1}^n \lambda_i v_i + \left(\sum_{i=1}^n \lambda_i\right) x = x + (-1)x = 0.$$
   Tehát az eltolt $\{v_1 + x, \dots, v_n + x\}$ rendszer valóban lineárisan összefüggő! $\blacksquare$

*(Geometriai jelentés: A $v_1, \dots, v_n$ végpontjain átmenő $(n-1)$-dimenziós affin hipersík pontjai éppen a $\sum \mu_i v_i$ ($\sum \mu_i = 1$) affin kombinációk. Ha a pontokat $x$-szel eltoljuk, az eltolt hipersík pontosan akkor megy át az origón — vagyis az eltolt vektorok pontosan akkor esnek egy $(n-1)$-dimenziós altérbe és válnak összefüggővé —, ha $-x$ rajta van az eredeti affin hipersíkon!)*
:::

---

## 6. feladat

Legyenek $v_1, v_2, \ldots, v_n$ lineárisan független vektorok egy vektortérben. Döntsük el, hogy a
$$w_1 = v_1, \quad w_2 = v_1 + v_2, \quad \ldots, \quad w_n = v_1 + v_2 + \cdots + v_n$$
vektorokból álló $\{w_1, w_2, \ldots, w_n\}$ rendszer lineárisan független-e.

**Megoldás.**

**Igen, a $\{w_1, w_2, \ldots, w_n\}$ vektorrendszer lineárisan független.**

Három különböző módon is bebizonyítjuk:

### 1. bizonyítás: Közvetlenül a definícióból (háromszög alakú egyenletrendszerrel)
Tegyük fel, hogy a $w_1, w_2, \dots, w_n$ vektorok valamely lineáris kombinációja a nullvektort adja:
$$c_1 w_1 + c_2 w_2 + c_3 w_3 + \dots + c_n w_n = 0 \qquad (c_1, \dots, c_n \in \mathbb{R}).$$
Helyettesítsük be a $w_k = v_1 + v_2 + \dots + v_k$ kifejezéseket:
$$c_1 v_1 + c_2(v_1 + v_2) + c_3(v_1 + v_2 + v_3) + \dots + c_n(v_1 + v_2 + \dots + v_n) = 0.$$
Csoportosítsuk át a bal oldalt az eredeti $v_1, v_2, \dots, v_n$ vektorok szerint (észrevéve, hogy $v_1$ mind az $n$ zárójelben szerepel, $v_2$ a 2.-tól az $n$.-ig, …, végül $v_n$ csak az utolsó, $c_n$-es tagban szerepel!):
$$(c_1 + c_2 + \dots + c_n) v_1 + (c_2 + \dots + c_n) v_2 + \dots + (c_{n-1} + c_n) v_{n-1} + c_n v_n = 0.$$
Mivel a $\{v_1, v_2, \dots, v_n\}$ rendszer a feltétel szerint **lineárisan független**, ez a kombináció csak akkor adhatja a nullvektort, ha minden egyes $v_j$ együtthatója $0$:
$$\begin{cases}
c_1 + c_2 + \dots + c_{n-1} + c_n = 0 \\
\phantom{c_1 + {}} c_2 + \dots + c_{n-1} + c_n = 0 \\
\phantom{c_1 + c_2 + {}} \ddots \\
\phantom{c_1 + c_2 + \dots + {}} c_{n-1} + c_n = 0 \\
\phantom{c_1 + c_2 + \dots + c_{n-1} + {}} c_n = 0
\end{cases}$$
Oldjuk meg ezt a felső háromszög alakú egyenletrendszert alulról felfelé (vagy vonjuk ki minden egyenletből a közvetlenül alatta állót!):
- Az utolsó ($n$-edik) egyenletből: $c_n = 0$.
- A $k$-adik egyenletből kivonva a $(k+1)$-edik egyenletet ($k = 1, 2, \dots, n-1$):
  $$(c_k + c_{k+1} + \dots + c_n) - (c_{k+1} + \dots + c_n) = 0 - 0 \implies c_k = 0.$$
Tehát $c_1 = c_2 = \dots = c_n = 0$, vagyis a $\{w_1, \dots, w_n\}$ rendszer **lineárisan független**. $\blacksquare$

### 2. bizonyítás: Az inverz előállítással és a generált altér dimenziójával
Vegyük észre, hogy az eredeti $v_1, \dots, v_n$ vektorok azonnal visszakaphatók a szomszédos $w_k$ részletösszegek különbségeként:
$$v_1 = w_1, \qquad v_2 = w_2 - w_1, \qquad v_3 = w_3 - w_2, \qquad \dots, \qquad v_n = w_n - w_{n-1}.$$
Ez azt mutatja, hogy minden $v_k \in \operatorname{span}(w_1, \dots, w_n)$, így $\operatorname{span}(w_1, \dots, w_n) = \operatorname{span}(v_1, \dots, v_n)$.
Mivel $v_1, \dots, v_n$ lineárisan független, az általuk generált $U = \operatorname{span}(v_1, \dots, v_n)$ altér dimenziója $n$. Egy $n$-dimenziós alteret generáló $n$ elemű $\{w_1, \dots, w_n\}$ rendszer pedig szükségszerűen bázis $U$-ban, tehát lineárisan független. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az általános bázistranszformációs tétel.**

**Tétel:** *Legyen $\{v_1, v_2, \dots, v_n\}$ lineárisan független vektorrendszer egy $V$ vektortérben, és képezzünk belőlük $n$ darab új $w_1, \dots, w_n$ vektort a $C = (c_{ij}) \in \mathbb{R}^{n \times n}$ áttérési mátrix segítségével:*
$$w_j = \sum_{i=1}^n c_{ij} v_i \qquad (j = 1, 2, \dots, n).$$
*Ekkor a $\{w_1, w_2, \dots, w_n\}$ vektorrendszer **pontosan akkor** lineárisan független, ha a $C$ áttérési mátrix invertálható, azaz $\det C \neq 0$.*

**Bizonyítás:**
Írjuk fel a $w_1, \dots, w_n$ vektorok egy tetszőleges $\sum_{j=1}^n x_j w_j = 0$ lineáris kombinációját, és helyettesítsük be $w_j$ definícióját:
$$0 = \sum_{j=1}^n x_j w_j = \sum_{j=1}^n x_j \left(\sum_{i=1}^n c_{ij} v_i\right) = \sum_{i=1}^n \left(\sum_{j=1}^n c_{ij} x_j\right) v_i.$$
Mivel $\{v_1, \dots, v_n\}$ lineárisan független, ez a kombináció pontosan akkor adja a nullvektort, ha minden $i = 1, \dots, n$-re a $v_i$ együtthatója $0$:
$$\sum_{j=1}^n c_{ij} x_j = 0 \quad (i = 1, \dots, n) \quad \Longleftrightarrow \quad C\mathbf{x} = \mathbf{0}.$$
Tehát a $\{w_1, \dots, w_n\}$ rendszer pontosan akkor lineárisan független, ha a $C\mathbf{x} = \mathbf{0}$ homogén lineáris egyenletrendszernek csak a triviális $\mathbf{x} = \mathbf{0}$ megoldása van, ami a 2. feladat elméleti hátterében bizonyított tétel szerint pontosan akkor teljesül, ha **$\det C \neq 0$**! $\blacksquare$

*(Alkalmazás a 4/2. és a 6. feladatra:*
- *A 4/2. feladatban $C = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$, amelyre $\det C = 2 \neq 0 \implies$ független.*
- *A 6. feladatban $C = \begin{pmatrix} 1 & 1 & \dots & 1 \\ 0 & 1 & \dots & 1 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & 1 \end{pmatrix}$ felső háromszögmátrix csupa $1$-essel a főátlóban, így $\det C = 1^n = 1 \neq 0 \implies$ független!)*
:::

---

## 7. feladat

Tegyük fel, hogy egy vektortérben az $X$ és $Y$ diszjunkt, véges vektorhalmazok. Igazoljuk, hogy az $X \cup Y$ vektorrendszer pontosan akkor lineárisan független, ha az $X$ és $Y$ is független, és az általuk generált alterek metszete csak a nullvektort tartalmazza.

**Megoldás.**

Legyen $X = \{x_1, x_2, \dots, x_k\}$ és $Y = \{y_1, y_2, \dots, y_m\}$ két diszjunkt ($X \cap Y = \emptyset$) véges vektorhalmaz a $V$ vektortérben, és jelölje az általuk generált altereket
$$V_X = \operatorname{span}(X) = \operatorname{span}(x_1, \dots, x_k) \qquad \text{és} \qquad V_Y = \operatorname{span}(Y) = \operatorname{span}(y_1, \dots, y_m).$$
Mivel az állítás egy ekvivalencia („pontosan akkor, ha”), mindkét irányt külön-külön bizonyítjuk.

---

### 1. irány ($\implies$): Ha $X \cup Y$ lineárisan független, akkor $X$ is, $Y$ is független, és $V_X \cap V_Y = \{0\}$

Tegyük fel, hogy az $X \cup Y = \{x_1, \dots, x_k, y_1, \dots, y_m\}$ rendszer lineárisan független.
1. **$X$ és $Y$ függetlensége:**
   Lineárisan független vektorrendszer bármely részhalmaza is lineárisan független (hiszen ha egy részhalmazban létezne nemtriviális nullakombináció, azt a kimaradó elemek $0$ együtthatójával kiegészítve az egész $X \cup Y$-ban is nemtriviális nullakombinációt kapnánk). Mivel $X \subseteq X \cup Y$ és $Y \subseteq X \cup Y$, ezért **$X$ is és $Y$ is lineárisan független**.
2. **Az alterek metszetének meghatározása ($V_X \cap V_Y = \{0\}$):**
   A $0$ nullvektor minden altérben benne van, így $\{0\} \subseteq V_X \cap V_Y$ mindig teljesül.
   Legyen most $v \in V_X \cap V_Y$ egy tetszőleges közös vektor!
   - Mivel $v \in V_X = \operatorname{span}(x_1, \dots, x_k)$, léteznek olyan $\alpha_1, \dots, \alpha_k \in \mathbb{R}$ skalárok, hogy:
     $$v = \alpha_1 x_1 + \alpha_2 x_2 + \dots + \alpha_k x_k.$$
   - Mivel $v \in V_Y = \operatorname{span}(y_1, \dots, y_m)$, léteznek olyan $\beta_1, \dots, \beta_m \in \mathbb{R}$ skalárok, hogy:
     $$v = \beta_1 y_1 + \beta_2 y_2 + \dots + \beta_m y_m.$$
   Vonjuk ki a két előállítást egymásból ($v - v = 0$):
   $$\alpha_1 x_1 + \dots + \alpha_k x_k - \beta_1 y_1 - \dots - \beta_m y_m = 0$$
   $$\Longleftrightarrow \quad \alpha_1 x_1 + \dots + \alpha_k x_k + (-\beta_1) y_1 + \dots + (-\beta_m) y_m = 0.$$
   Mivel $X \cap Y = \emptyset$, a bal oldalon az $X \cup Y$ rendszer $k + m$ darab különböző elemének egy nullakombinációja áll!
   Mivel $X \cup Y$ a feltevés szerint **lineárisan független**, ebben a nullakombinációban minden egyes együtthatónak nullának kell lennie:
   $$\alpha_1 = \alpha_2 = \dots = \alpha_k = 0 \qquad \text{és} \qquad -\beta_1 = -\beta_2 = \dots = -\beta_m = 0.$$
   Ezt visszahelyettesítve $v$ kifejezésébe:
   $$v = 0 \cdot x_1 + 0 \cdot x_2 + \dots + 0 \cdot x_k = 0.$$
   Tehát a metszetnek a nullvektoron kívül nincs más eleme: **$V_X \cap V_Y = \{0\}$**.

---

### 2. irány ($\impliedby$): Ha $X$ és $Y$ független, és $V_X \cap V_Y = \{0\}$, akkor $X \cup Y$ lineárisan független

Tegyük fel, hogy $X$ lineárisan független, $Y$ lineárisan független, és $V_X \cap V_Y = \{0\}$.
Induljunk ki az $X \cup Y = \{x_1, \dots, x_k, y_1, \dots, y_m\}$ rendszer egy tetszőleges nullakombinációjából:
$$\alpha_1 x_1 + \dots + \alpha_k x_k + \beta_1 y_1 + \dots + \beta_m y_m = 0.$$
1. **Szétválasztás a két altér szerint:**
   Vigyük át az $Y$-beli tagokat a jobb oldalra:
   $$\underbrace{\alpha_1 x_1 + \dots + \alpha_k x_k}_{\in V_X} = \underbrace{-\beta_1 y_1 - \dots - \beta_m y_m}_{\in V_Y}.$$
   Jelöljük ezt a közös vektort $w$-vel:
   $$w = \alpha_1 x_1 + \dots + \alpha_k x_k = (-\beta_1) y_1 + \dots + (-\beta_m) y_m.$$
2. **A metszetfeltétel alkalmazása:**
   - Az első felírás szerint $w$ az $x_1, \dots, x_k$ vektorok lineáris kombinációja, tehát $w \in V_X$.
   - A második felírás szerint $w$ az $y_1, \dots, y_m$ vektorok lineáris kombinációja, tehát $w \in V_Y$.
   Így $w$ mindkét altérnek eleme: $w \in V_X \cap V_Y$.
   A feltétel szerint azonban $V_X \cap V_Y = \{0\}$, tehát szükségszerűen **$w = 0$**, vagyis mindkét oldal külön-külön egyenlő a nullvektorral:
   $$\alpha_1 x_1 + \dots + \alpha_k x_k = 0 \qquad \text{és} \qquad \beta_1 y_1 + \dots + \beta_m y_m = 0.$$
3. **$X$ és $Y$ függetlenségének alkalmazása:**
   - Mivel $X = \{x_1, \dots, x_k\}$ lineárisan független, az első egyenletből $\alpha_1 = \dots = \alpha_k = 0$.
   - Mivel $Y = \{y_1, \dots, y_m\}$ lineárisan független, a második egyenletből $\beta_1 = \dots = \beta_m = 0$.
   Minden együttható nulla, tehát az $X \cup Y$ rendszer **lineárisan független**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — alterek összege, direkt összege és a Grassmann-féle dimenziótétel.**

Legyen $U$ és $W$ egy $V$ vektortér két véges dimenziós altere. Az **összegük** az $U + W = \{u + w \mid u \in U,\ w \in W\}$ altér (az $U \cup W$ által generált legkisebb altér). Az összeget **direkt összegnek** ($U \oplus W$) nevezzük, ha $U \cap W = \{0\}$ (ekkor minden $v \in U + W$ vektor *egyértelműen* bomlik fel $v = u + w$ alakban, hiszen $u_1 + w_1 = u_2 + w_2 \implies u_1 - u_2 = w_2 - w_1 \in U \cap W = \{0\} \implies u_1 = u_2$ és $w_1 = w_2$).

**Tétel (Grassmann-féle dimenziótétel alterekre):** *Bármely $U, W \le V$ véges dimenziós alterekre:*
$$\dim(U + W) = \dim U + \dim W - \dim(U \cap W).$$

**Bizonyítás:**
Legyen $\dim(U \cap W) = r$, $\dim U = k$ és $\dim W = m$.
1. Válasszunk egy $B_0 = \{z_1, \dots, z_r\}$ bázist az $U \cap W$ metszetaltérben.
2. Mivel $B_0 \subseteq U$ lineárisan független $U$-ban, a báziskiegészítési tétel szerint kiegészíthető $U$ egy bázisává:
   $$B_U = \{z_1, \dots, z_r, u_1, \dots, u_{k-r}\}.$$
3. Ugyanígy $B_0 \subseteq W$ kiegészíthető $W$ egy bázisává:
   $$B_W = \{z_1, \dots, z_r, w_1, \dots, w_{m-r}\}.$$
4. **Állítás:** A $B = B_U \cup B_W = \{z_1, \dots, z_r, u_1, \dots, u_{k-r}, w_1, \dots, w_{m-r}\}$ rendszer ($r + (k - r) + (m - r) = k + m - r$ darab vektor) **bázist** alkot az $U + W$ összegaltérben!
   - *Generálás:* Bármely $u + w \in U + W$ vektorban $u \in \operatorname{span}(B_U)$ és $w \in \operatorname{span}(B_W)$, így $u + w \in \operatorname{span}(B)$.
   - *Lineáris függetlenség:* Tegyük fel, hogy
     $$\sum_{i=1}^r \gamma_i z_i + \sum_{j=1}^{k-r} \alpha_j u_j + \sum_{\ell=1}^{m-r} \beta_\ell w_\ell = 0.$$
     Vigyük át a $w_\ell$-es tagokat a jobb oldalra:
     $$v = \underbrace{\sum_{i=1}^r \gamma_i z_i + \sum_{j=1}^{k-r} \alpha_j u_j}_{\in U} = \underbrace{-\sum_{\ell=1}^{m-r} \beta_\ell w_\ell}_{\in W}.$$
     Mivel a bal oldal $U$-beli, a jobb oldal $W$-beli, a közös $v$ vektor benne van az $U \cap W$ metszetben! Ezért $v$ kifejezhető az $U \cap W$ metszet $B_0 = \{z_1, \dots, z_r\}$ bázisából: $v = \sum_{i=1}^r \delta_i z_i$.
     Ezt összevetve a jobb oldallal: $\sum_{i=1}^r \delta_i z_i + \sum_{\ell=1}^{m-r} \beta_\ell w_\ell = 0$. Mivel $B_W = \{z_1, \dots, z_r, w_1, \dots, w_{m-r}\}$ bázis $W$-ben (független!), ezért minden $\beta_\ell = 0$ (és $\delta_i = 0$).
     Így az eredeti egyenletből már csak $\sum_{i=1}^r \gamma_i z_i + \sum_{j=1}^{k-r} \alpha_j u_j = 0$ marad, amiből $B_U$ függetlensége miatt minden $\gamma_i = 0$ és $\alpha_j = 0$!
   Tehát $B$ valóban bázisa $U + W$-nek, így $\dim(U + W) = |B| = k + m - r = \dim U + \dim W - \dim(U \cap W)$. $\blacksquare$
*(A 7. feladat ennek a $\dim(V_X \cap V_Y) = 0$ speciális esete: $\dim(V_X + V_Y) = |X| + |Y| \iff \dim(V_X \cap V_Y) = 0$.)*
:::

---

## 8. feladat

Adott az alábbi $A$ mátrix, amely egy $p \in \mathbb{R}$ valós paramétert tartalmaz:
$$A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & p & 2 \\ 3 & 6 & 3 \end{pmatrix}$$
Határozzuk meg a mátrix rangját a $p$ paraméter függvényében.

**Megoldás.**

**A mátrix rangja a $p \in \mathbb{R}$ paraméter függvényében:**
$$\operatorname{rang}(A) = \begin{cases} \mathbf{1}, & \text{ha } p = 4, \\ \mathbf{2}, & \text{ha } p \neq 4. \end{cases}$$
*(A mátrix rangja egyetlen $p \in \mathbb{R}$ értékre sem lehet $3$.)*

**Részletes levezetés két módszerrel:**

### 1. módszer: Gauss-eliminációval (lépcsős alakra hozással)
Végezzünk elemi sorműveleteket az $A$ mátrixon (az elemi sorműveletek nem változtatják meg a mátrix rangját):
$$A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & p & 2 \\ 3 & 6 & 3 \end{pmatrix} \xrightarrow{\substack{S_2 \leftarrow S_2 - 2S_1 \\ S_3 \leftarrow S_3 - 3S_1}} \begin{pmatrix} 1 & 2 & 1 \\ 0 & p - 4 & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
A kapott mátrix már lépcsős alakú, így a rangja közvetlenül leolvasható a nem nulla sorok számaként:
1. **1. eset: $p - 4 = 0 \iff p = 4$.**
   Ekkor a második sor is csupa nullává válik:
   $$\begin{pmatrix} \fbox{1} & 2 & 1 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
   Csupán **1 darab nem nulla sor** maradt, tehát $\operatorname{rang}(A) = \mathbf{1}$. *(Valóban, $p = 4$ esetén mindhárom sor az $(1, 2, 1)$ vektor többszöröse, és a 2. oszlop is az 1. oszlop kétszerese.)*
2. **2. eset: $p - 4 \neq 0 \iff p \neq 4$.**
   Ekkor a második sorban a $p - 4 \neq 0$ elem egy második vezérelemet (pivotot) ad, a harmadik sor pedig csupa nulla:
   $$\begin{pmatrix} \fbox{1} & 2 & 1 \\ 0 & \fbox{p - 4} & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
   Pontosan **2 darab nem nulla sor** van a lépcsős alakban, tehát $\operatorname{rang}(A) = \mathbf{2}$.

### 2. módszer: Aldeterminánsokkal (determinánsranggal)
- A mátrix **1. és 3. oszlopa minden $p$-re megegyezik** ($o_1 = o_3 = (1, 2, 3)^T$), és a **3. sora az 1. sor $3$-szorosa** ($s_3 = 3s_1$). Ezért a $3 \times 3$-as determináns minden $p$-re nulla: $\det A = 0$, tehát $\operatorname{rang}(A) \le 2$.
- Vizsgáljuk a $2 \times 2$-es aldeterminánsokat! Mivel a 3. sor az 1. sor $3$-szorosa és a 3. oszlop megegyezik az 1. oszloppal, minden nemtriviális $2 \times 2$-es aldetermináns a bal felső
  $$M_{33} = \begin{vmatrix} 1 & 2 \\ 2 & p \end{vmatrix} = p - 4$$
  aldetermináns számszorosa.
  - Ha $p \neq 4$, akkor $M_{33} = p - 4 \neq 0$, így van nem nulla $2 \times 2$-es aldetermináns $\implies \operatorname{rang}(A) = 2$.
  - Ha $p = 4$, akkor minden $2 \times 2$-es aldetermináns $0$, de van nem nulla $1 \times 1$-es elem ($a_{11} = 1 \neq 0$) $\implies \operatorname{rang}(A) = 1$.

::: elmelet
**Elméleti háttér és bizonyítás — a determinánsrang (aldeterminánsok és rang kapcsolata).**

Egy $A \in \mathbb{R}^{m \times n}$ mátrix egy **$k$-adrendű ($k \times k$-as) aldeterminánsán (minorán)** egy olyan $k \times k$-as részmátrix determinánsát értjük, amelyet $A$-ból $k$ darab kiválasztott sor és $k$ darab kiválasztott oszlop metszeteként kapunk.

**Tétel (Determinánsrang-tétel):** *Egy nem nulla $A \in \mathbb{R}^{m \times n}$ mátrix $\operatorname{rang}(A)$ rangja megegyezik a mátrixban található legnagyobb nem nulla aldetermináns $r$ méretével (azaz létezik nem nulla $r \times r$-es aldeterminánsa, de minden $k > r$ méretű aldeterminánsa $0$).*

**Bizonyítás:**
Legyen $\operatorname{rang}(A) = r$.
1. *Létezik nem nulla $r \times r$-es aldetermináns:*
   Mivel $A$ oszloprangja $r$, kiválasztható $A$-nak $r$ darab lineárisan független oszlopa; jelölje az ezekből alkotott $m \times r$-es részmátrixot $A'$. Mivel $A'$ oszloprangja $r$, a rangtétel szerint $A'$ sorrangja is $r$, tehát $A'$ soraiból kiválasztható $r$ darab lineárisan független sor! Az így kapott $r \times r$-es részmátrix sorai (és oszlopai) lineárisan függetlenek $\mathbb{R}^r$-ben, ezért a 2. feladat elméleti hátterében bizonyított tétel szerint a determinánsa **nem nulla**!
2. *Minden $k > r$ méretű aldetermináns $0$:*
   Bármely $k \times k$-as ($k > r$) részmátrix sorai az eredeti $A$ mátrix $k$ darab sorának leszűkítései. Mivel azonban $A$ összes sora egy $r$-dimenziós altérben fekszik, bármely $k > r$ darab sora már az egész $A$ mátrixban is lineárisan összefüggő! Egy sorokra fennálló lineáris összefüggés természetesen bármely kiválasztott $k$ darab oszlopra (koordinátára) leszűkítve is érvényben marad, így a $k \times k$-as részmátrix sorai is lineárisan összefüggők, tehát a determinánsa **$0$**. $\blacksquare$
:::

---

## 9. feladat

Tegyük fel, hogy az $A \in \mathbb{R}^{n \times k}$ és $B \in \mathbb{R}^{k \times m}$ mátrixok esetén létezik az $AB$ mátrixszorzat. Mely állítások igazak az alábbiak közül minden ilyen mátrixpárra?

(1) Ha a $B$ mátrix oszlopvektorai lineárisan összefüggők, akkor az $AB$ mátrix oszlopvektorai is lineárisan összefüggők.

(2) Ha az $A$ mátrix oszlopvektorai lineárisan összefüggők, akkor az $AB$ mátrix oszlopvektorai is lineárisan összefüggők.

(3) Az $AB$ mátrix rangja nem nagyobb, mint az $A$ mátrix rangja.

(4) Az $AB$ mátrix rangja nem nagyobb, mint a $B$ mátrix rangja.

**Megoldás.**

Az állítások közül minden ilyen mátrixpárra **igazak: az (1), a (3) és a (4)**.
A **(2) állítás hamis** (nem igaz minden mátrixpárra).

Vizsgáljuk meg és bizonyítsuk (illetve cáfoljuk) mind a négy állítást részletesen!
*(Hasznos jelölés: ha egy $M$ mátrix oszlopai $m_1, \dots, m_p$, akkor az oszlopok $\sum_{j=1}^p c_j m_j$ lineáris kombinációja éppen az $M\mathbf{c}$ mátrix-vektor szorzat! Így az $M$ mátrix oszlopai pontosan akkor lineárisan összefüggők, ha létezik $\mathbf{c} \neq \mathbf{0}$ nem nulla oszlopvektor, amelyre $M\mathbf{c} = \mathbf{0}$.)*

---

### (1) IGAZ: Ha $B$ oszlopai összefüggők, akkor $AB$ oszlopai is összefüggők
**Bizonyítás.**
Jelölje $b_1, b_2, \dots, b_m \in \mathbb{R}^k$ a $B$ mátrix oszlopvektorait. A mátrixszorzás szabálya szerint az $AB \in \mathbb{R}^{n \times m}$ szorzatmátrix $j$-edik oszlopvektora éppen az $A b_j \in \mathbb{R}^n$ vektor ($j = 1, \dots, m$).
- Mivel $B$ oszlopvektorai lineárisan összefüggők, léteznek olyan $c_1, c_2, \dots, c_m \in \mathbb{R}$ skalárok, amelyek **nem mind nullák** ($\mathbf{c} = (c_1, \dots, c_m)^T \neq \mathbf{0}$), és amelyekre:
  $$c_1 b_1 + c_2 b_2 + \dots + c_m b_m = \mathbf{0} \quad \Longleftrightarrow \quad B\mathbf{c} = \mathbf{0}.$$
- Képezzük most az $AB$ mátrix oszlopvektorainak ($A b_1, \dots, A b_m$) lineáris kombinációját **pontosan ugyanezekkel** a nem mind nulla $c_1, \dots, c_m$ együtthatókkal, és használjuk a mátrixszorzás disztributivitását és asszociativitását:
  $$c_1 (A b_1) + c_2 (A b_2) + \dots + c_m (A b_m) = A(c_1 b_1 + c_2 b_2 + \dots + c_m b_m) = A(B\mathbf{c}) = A \cdot \mathbf{0} = \mathbf{0}.$$
Mivel $c_1, \dots, c_m$ nem mind nullák, ez egy nemtriviális nullakombináció az $AB$ mátrix oszlopvektorai között, tehát **$AB$ oszlopvektorai is lineárisan összefüggők**. $\blacksquare$

---

### (2) HAMIS: Abból, hogy $A$ oszlopai összefüggők, NEM következik, hogy $AB$ oszlopai is összefüggők
**Indoklás és ellenpéldák.**
Miért lehet hamis a (2) állítás? Azért, mert a $B$ mátrixnak lehet kevesebb oszlopa ($m < k$), mint amennyi oszlopa $A$-nak van, és a $B$-vel való jobbról szorzás „kiválogathatja” az $A$ mátrixnak csak a lineárisan független oszlopait, miközben az összefüggőséget okozó felesleges oszlopokat $0$-val szorozza meg!

- **1. ellenpélda ($1 \times 2$-es és $2 \times 1$-es mátrixokkal):**
  Legyen $n = 1, k = 2, m = 1$, és:
  $$A = \begin{pmatrix} 1 & 0 \end{pmatrix} \in \mathbb{R}^{1 \times 2}, \qquad B = \begin{pmatrix} 1 \\ 0 \end{pmatrix} \in \mathbb{R}^{2 \times 1}.$$
  - Az $A$ mátrix két oszlopa $(1)$ és $(0)$: tartalmazza a nullvektort (és két vektor az $1$-dimenziós $\mathbb{R}^1$-ben), tehát $A$ oszlopai **lineárisan összefüggők**.
  - A szorzat viszont: $AB = \begin{pmatrix} 1 & 0 \end{pmatrix} \begin{pmatrix} 1 \\ 0 \end{pmatrix} = (1) \in \mathbb{R}^{1 \times 1}$, amelynek egyetlen oszlopa az $(1) \neq (0)$ vektor, ami önmagában **lineárisan független**!

- **2. ellenpélda ($2 \times 3$-as és $3 \times 2$-es mátrixokkal):**
  Legyen $n = 2, k = 3, m = 2$, és:
  $$A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} \in \mathbb{R}^{2 \times 3}, \qquad B = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 0 & 0 \end{pmatrix} \in \mathbb{R}^{3 \times 2}.$$
  - $A$-nak $3$ oszlopa van $\mathbb{R}^2$-ben (ráadásul a 3. oszlopa nullvektor), így $A$ oszlopai **lineárisan összefüggők**.
  - A szorzat: $AB = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I_2$, amelynek két oszlopa a standard bázis $\mathbb{R}^2$-ben, tehát **lineárisan függetlenek**!

---

### (3) IGAZ: $\operatorname{rang}(AB) \le \operatorname{rang}(A)$
**Bizonyítás.**
Jelölje $a_1, a_2, \dots, a_k \in \mathbb{R}^n$ az $A$ mátrix oszlopvektorait, a $B$ mátrix elemeit pedig $b_{\ell j}$ ($1 \le \ell \le k,\ 1 \le j \le m$).
A mátrixszorzás definíciója szerint az $AB$ szorzatmátrix $j$-edik oszlopvektora:
$$(AB)_j = A b_j = b_{1j} a_1 + b_{2j} a_2 + \dots + b_{kj} a_k = \sum_{\ell=1}^k b_{\ell j} a_\ell \qquad (j = 1, 2, \dots, m).$$
Ez a képlet azt mutatja, hogy **az $AB$ mátrix minden egyes oszlopvektora az $A$ mátrix oszlopvektorainak lineáris kombinációja**!
Következésképpen az $AB$ oszlopai által kifeszített altér (az $AB$ oszloptere) részhalmaza (részaltere) az $A$ oszlopterének:
$$\operatorname{span}\big((AB)_1, \dots, (AB)_m\big) \subseteq \operatorname{span}(a_1, \dots, a_k).$$
Mivel egy altér részalterének dimenziója nem haladhatja meg a tartalmazó altér dimenzióját, és az oszloptér dimenziója a rangtétel szerint a mátrix rangja:
$$\operatorname{rang}(AB) = \dim\operatorname{span}\big((AB)_1, \dots, (AB)_m\big) \le \dim\operatorname{span}(a_1, \dots, a_k) = \operatorname{rang}(A). \quad \blacksquare$$

---

### (4) IGAZ: $\operatorname{rang}(AB) \le \operatorname{rang}(B)$
**1. bizonyítás (a sorterek tartalmazásával):**
Jelölje $s'_1, s'_2, \dots, s'_k \in \mathbb{R}^{1 \times m}$ a $B$ mátrix sorvektorait. A mátrixszorzás definíciója szerint az $AB$ szorzatmátrix $i$-edik sorvektora:
$$(AB)_{i,:} = a_{i1} s'_1 + a_{i2} s'_2 + \dots + a_{ik} s'_k = \sum_{\ell=1}^k a_{i\ell} s'_\ell \qquad (i = 1, 2, \dots, n).$$
Vagyis **az $AB$ mátrix minden egyes sorvektora a $B$ mátrix sorvektorainak lineáris kombinációja**!
Ezért az $AB$ sortere részaltere a $B$ sortérének:
$$\operatorname{span}\big((AB)_{1,:}, \dots, (AB)_{n,:}\big) \subseteq \operatorname{span}(s'_1, \dots, s'_k).$$
A dimenziókra áttérve, a rangtétel ($\operatorname{rang} = \operatorname{rang}_{\text{sor}}$) alapján:
$$\operatorname{rang}(AB) \le \operatorname{rang}(B). \quad \blacksquare$$

**2. bizonyítás (transzponálással a (3) pontra visszavezetve):**
Bármely $M$ mátrixra a sor- és oszloprang egyenlősége miatt $\operatorname{rang}(M^T) = \operatorname{rang}(M)$. Alkalmazzuk a már bizonyított (3) pontot a $(AB)^T = B^T A^T$ szorzatra (ahol $B^T$ játssza az első tényező szerepét!):
$$\operatorname{rang}(AB) = \operatorname{rang}\big((AB)^T\big) = \operatorname{rang}(B^T A^T) \le \operatorname{rang}(B^T) = \operatorname{rang}(B). \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — a rang-nullitás tétel és a Sylvester-féle rangegyenlőtlenség.**

Egy $M \in \mathbb{R}^{n \times m}$ mátrix **magterén (nullterén)** az $\operatorname{Ker}(M) = \{\mathbf{x} \in \mathbb{R}^m \mid M\mathbf{x} = \mathbf{0}\}$ alteret, **képterén (oszlopterén)** pedig az $\operatorname{Im}(M) = \{M\mathbf{x} \mid \mathbf{x} \in \mathbb{R}^m\} = \operatorname{span}(m_1, \dots, m_m)$ alteret értjük.

**1. Tétel (Rang-nullitás tétel / Dimenziótétel mátrixokra):** *Bármely $M \in \mathbb{R}^{n \times m}$ mátrixra:*
$$\operatorname{rang}(M) + \dim\operatorname{Ker}(M) = m \qquad (\text{az oszlopok száma}).$$
*Bizonyítás:* Hozzuk az $M$ mátrixot redukált lépcsős alakra! Ha $\operatorname{rang}(M) = r$, akkor a lépcsős alakban $r$ darab vezérelemes (kötött) ismeretlen és $m - r$ darab **szabad ismeretlen** van. Ha a szabad ismeretleneknek egyenként az $(1, 0, \dots, 0), (0, 1, \dots, 0), \dots, (0, \dots, 0, 1)$ értékeket adjuk, a kötött ismeretlenek egyértelműen meghatározódnak, és $m - r$ darab lineárisan független megoldásvektort kapunk, amelyek bázist alkotnak az $M\mathbf{x} = \mathbf{0}$ megoldásterében ($\operatorname{Ker}(M)$-ben). Így $\dim\operatorname{Ker}(M) = m - r = m - \operatorname{rang}(M)$. $\blacksquare$

**2. Tétel (Sylvester-féle rangegyenlőtlenség):** *Ha $A \in \mathbb{R}^{n \times k}$ és $B \in \mathbb{R}^{k \times m}$, akkor:*
$$\operatorname{rang}(A) + \operatorname{rang}(B) - k \le \operatorname{rang}(AB) \le \min\big(\operatorname{rang}(A), \operatorname{rang}(B)\big).$$
*Bizonyítás az alsó becslésre:* Tekintsük az $A$ mátrix által definiált leképezés leszűkítését a $B$ képterére ($W = \operatorname{Im}(B) \le \mathbb{R}^k$, amelynek dimenziója $\dim W = \operatorname{rang}(B)$). Ennek a leszűkített $A|_W \colon W \to \mathbb{R}^n$ leképezésnek a képtere éppen $A(\operatorname{Im}(B)) = \operatorname{Im}(AB)$ (dimenziója $\operatorname{rang}(AB)$), a magtere pedig $W \cap \operatorname{Ker}(A) = \operatorname{Im}(B) \cap \operatorname{Ker}(A)$. A dimenziótétel szerint:
$$\operatorname{rang}(B) = \dim W = \operatorname{rang}(AB) + \dim\big(\operatorname{Im}(B) \cap \operatorname{Ker}(A)\big) \le \operatorname{rang}(AB) + \dim\operatorname{Ker}(A).$$
Mivel $\dim\operatorname{Ker}(A) = k - \operatorname{rang}(A)$, átrendezve kapjuk: $\operatorname{rang}(AB) \ge \operatorname{rang}(A) + \operatorname{rang}(B) - k$. $\blacksquare$
*(Következmény: ha $A$ vagy $B$ invertálható négyzetes mátrix, akkor vele szorozva a másik mátrix rangja **nem változik**!)*
:::

---

## 10. feladat

Legyen $A \in \mathbb{R}^{n \times n}$ egy négyzetes mátrix. Mely állítások ekvivalensek azzal a feltétellel, hogy az $A$ mátrix oszlopvektorai lineárisan függetlenek?

(1) Az $Ax = 0$ homogén lineáris egyenletrendszernek csak a triviális megoldása létezik.

(2) Bármely $b \in \mathbb{R}^n$ vektor esetén az $Ax = b$ inhomogén lineáris egyenletrendszernek pontosan egy megoldása van.

(3) Az $A$ mátrix sorvektorai lineárisan összefüggők.

(4) $\det(A) = 0$.

**Megoldás.**

Az alapfeltétellel (miszerint az $A \in \mathbb{R}^{n \times n}$ mátrix oszlopvektorai lineárisan függetlenek) az **(1) és a (2) állítások ekvivalensek**.
A **(3) és a (4) állítások NEM ekvivalensek** vele (sőt, mindkettő pontosan az alapfeltétel **tagadásával** ekvivalens!).

### Részletes indoklás pontonként

Jelölje $o_1, o_2, \dots, o_n \in \mathbb{R}^n$ az $A \in \mathbb{R}^{n \times n}$ négyzetes mátrix oszlopvektorait, $x = (x_1, \dots, x_n)^T \in \mathbb{R}^n$ pedig az ismeretlenek oszlopvektorát. Ekkor a mátrix-vektor szorzat:
$$Ax = x_1 o_1 + x_2 o_2 + \dots + x_n o_n.$$

1. **Az (1) állítás EKVIVALENS az alapfeltétellel.**
   - *Bizonyítás:* Írjuk fel az $Ax = 0$ homogén egyenletrendszert az oszlopvektorokkal:
     $$Ax = 0 \iff x_1 o_1 + x_2 o_2 + \dots + x_n o_n = 0.$$
     A lineáris függetlenség definíciója szó szerint az, hogy az $x_1 o_1 + \dots + x_n o_n = 0$ egyenlőség csak az $x_1 = x_2 = \dots = x_n = 0$ (azaz $x = 0$ triviális) esetben teljesül! Tehát az oszlopok lineáris függetlensége és az (1) állítás definíció szerint ugyanazt jelenti.

2. **A (2) állítás EKVIVALENS az alapfeltétellel.**
   - *Bizonyítás ($\text{Alapfeltétel} \implies (2)$):* Ha az $n$ darab $o_1, \dots, o_n \in \mathbb{R}^n$ oszlopvektor lineárisan független az $n$-dimenziós $\mathbb{R}^n$ térben, akkor $\operatorname{rang}(A) = n$, és az oszlopvektorok **bázist** alkotnak $\mathbb{R}^n$-ben. A bázis tulajdonsága szerint bármely $b \in \mathbb{R}^n$ vektor **pontosan egyféleképpen** írható fel az $o_1, \dots, o_n$ bázisvektorok lineáris kombinációjaként:
     $$b = x_1 o_1 + \dots + x_n o_n = Ax,$$
     vagyis az $Ax = b$ egyenletrendszernek minden $b \in \mathbb{R}^n$-re pontosan egy megoldása van.
   - *Bizonyítás ($(2) \implies \text{Alapfeltétel}$):* Ha minden $b \in \mathbb{R}^n$ vektorra pontosan egy megoldása van az $Ax = b$ rendszernek, akkor speciálisan a $b = 0$ nullvektorra is pontosan egy megoldása van az $Ax = 0$ rendszernek. Mivel $x = 0$ mindig megoldása a homogén rendszernek ($A \cdot 0 = 0$), ez az egyetlen megoldás csak a triviális $x = 0$ megoldás lehet, ami az (1) pont szerint ekvivalens az oszlopok lineáris függetlenségével.

3. **A (3) állítás NEM EKVIVALENS (az alapfeltétel tagadása).**
   - *Indoklás:* A Frobenius-féle rangtétel szerint bármely mátrix sorrangja megegyezik az oszloprangjával:
     $$\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}_{\text{oszlop}}(A).$$
     Az $n$ darab oszlopvektor pontosan akkor lineárisan független, ha $\operatorname{rang}_{\text{oszlop}}(A) = n$. Ekkor azonban $\operatorname{rang}_{\text{sor}}(A) = n$ is teljesül, ami azt jelenti, hogy az $A$ mátrix $n$ darab sorvektora is **lineárisan független**!
     A sorvektorok pontosan akkor lineárisan összefüggők, ha $\operatorname{rang}(A) < n$, vagyis amikor az oszlopvektorok is lineárisan **összefüggők**.

4. **A (4) állítás NEM EKVIVALENS (az alapfeltétel tagadása).**
   - *Indoklás:* A 2. feladat elméleti hátterében bizonyított tétel szerint egy $n \times n$-es négyzetes mátrix oszlopvektorai pontosan akkor lineárisan függetlenek, ha **$\det(A) \neq 0$**. A $\det(A) = 0$ egyenlőség pontosan akkor áll fenn, ha az oszlopvektorok lineárisan **összefüggők**.

::: elmelet
**Elméleti háttér és bizonyítás — az invertálható mátrixok főtétele (a lineáris algebra nagy ekvivalenciatétele).**

**Tétel (Az invertálhatóság főtétele):** *Egy $A \in \mathbb{R}^{n \times n}$ négyzetes mátrixra az alábbi állítások mind ekvivalensek egymással:*
1. $A$ oszlopvektorai lineárisan függetlenek;
2. Az $A\mathbf{x} = \mathbf{0}$ homogén egyenletrendszernek csak a triviális $\mathbf{x} = \mathbf{0}$ megoldása van ($\operatorname{Ker}(A) = \{\mathbf{0}\}$);
3. $\operatorname{rang}(A) = n$ (és $A$ redukált lépcsős alakja az $I_n$ egységmátrix);
4. $\det A \neq 0$;
5. $A$ invertálható (létezik olyan $A^{-1} \in \mathbb{R}^{n \times n}$, hogy $A A^{-1} = A^{-1} A = I_n$);
6. Minden $\mathbf{b} \in \mathbb{R}^n$ vektorra az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek pontosan egy megoldása van ($\mathbf{x} = A^{-1}\mathbf{b}$);
7. Minden $\mathbf{b} \in \mathbb{R}^n$ vektorra az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek van megoldása ($A$ oszlopai kifeszítik $\mathbb{R}^n$-t: $\operatorname{Im}(A) = \mathbb{R}^n$);
8. $A$ oszlopvektorai bázist alkotnak $\mathbb{R}^n$-ben;
9. $A$ sorvektorai lineárisan függetlenek (és bázist alkotnak $\mathbb{R}^{1 \times n}$-ben);
10. $A^T$ invertálható.

**A teljes körimpikáció rövid, zárt bizonyítása:**
- $(1) \iff (2)$: Definíció szerint $\sum x_j o_j = \mathbf{0} \iff A\mathbf{x} = \mathbf{0}$.
- $(2) \implies (3)$: Ha $\operatorname{rang}(A) = r < n$ lenne, a Gauss-eliminációban $n - r \ge 1$ szabad változó maradna, így végtelen sok nemtriviális megoldás lenne. Tehát $r = n$, és az $n$ darab vezéregyes miatt a redukált lépcsős alak csak $I_n$ lehet.
- $(3) \implies (4)$: Mivel $A$ elemi sorműveletekkel $I_n$-be vihető ($E_k \cdots E_1 A = I_n$), és $\det I_n = 1 \neq 0$, azért $\det A = (\det E_1 \cdots \det E_k)^{-1} \neq 0$.
- $(4) \implies (5)$: Ha $\det A \neq 0$, a 8. feladatsorban bizonyított adjungált képlet ($A^{-1} = \frac{1}{\det A}\operatorname{adj} A$) explicit megadja a kétoldali inverzet.
- $(5) \implies (6)$: Ha létezik $A^{-1}$, akkor $A\mathbf{x} = \mathbf{b}$ balról $A^{-1}$-gyel szorozva egyértelművé teszi a megoldást ($\mathbf{x} = A^{-1}\mathbf{b}$), és behelyettesítve $A(A^{-1}\mathbf{b}) = (AA^{-1})\mathbf{b} = \mathbf{b}$ valóban megoldás.
- $(6) \implies (7)$: Triviális (ha pontosan egy megoldás van, akkor létezik megoldás).
- $(7) \implies (2)$: A rang-nullitás tétel szerint $\dim\operatorname{Im}(A) + \dim\operatorname{Ker}(A) = n$. A (7) feltétel szerint $\operatorname{Im}(A) = \mathbb{R}^n$, így $\dim\operatorname{Im}(A) = n$, tehát $\dim\operatorname{Ker}(A) = n - n = 0 \implies \operatorname{Ker}(A) = \{\mathbf{0}\}$.
- $(1) \& (7) \iff (8)$: Bázis definíciója (lineárisan független generátorrendszer).
- $(3) \iff (9)$ és $(4) \iff (10)$: A Frobenius-féle rangtételből ($\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}(A) = n$) és a $\det(A^T) = \det A \neq 0$ azonosságból következik. $\blacksquare$
:::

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

# Algebra és számelmélet – 11. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Számelméleti függvény:** olyan $f \colon \mathbb{N}^+ \to \mathbb{C}$ leképezés, amely a pozitív egész számokhoz rendel komplex (vagy valós) számokat.
- **Multiplikatív függvény:** olyan számelméleti függvény, amelyre $f(1) = 1$, és tetszőleges relatív prím $a, b \in \mathbb{N}^+$ számokra ($\operatorname{lnko}(a, b) = 1$):
  $$f(ab) = f(a)f(b).$$
  Ha a feltétel tetszőleges (nem feltétlenül relatív prím) $a, b \in \mathbb{N}^+$-ra is fennáll, a függvény **teljesen multiplikatív**.
- **Additív függvény:** olyan számelméleti függvény, amelyre $f(ab) = f(a) + f(b)$ minden $\operatorname{lnko}(a, b) = 1$ esetén (ekkor szükségszerűen $f(1) = 0$). Ha minden $a, b \in \mathbb{N}^+$-ra teljesül, a függvény **teljesen additív**.
- **Dirichlet-konvolúció:** két számelméleti függvény $f * g$ konvolúciója:
  $$(f * g)(n) = \sum_{d \mid n} f(d) g\left(\frac{n}{d}\right) = \sum_{ab = n} f(a)g(b).$$
  A Dirichlet-konvolúció kommutatív, asszociatív, egységeleme az $\varepsilon(n) = \lfloor 1/n \rfloor$ függvény.
- **Nevezetes számelméleti függvények:**
  - $\varepsilon(n) = \begin{cases} 1, & \text{ha } n = 1 \\ 0, & \text{ha } n > 1 \end{cases}$ (Dirichlet-egységelem),
  - $\mathbf{1}(n) = 1$ minden $n$-re (konstans $1$ függvény),
  - $I(n) = n$ minden $n$-re (identitásfüggvény),
  - $d(n) = \sum_{d \mid n} 1 = (\mathbf{1} * \mathbf{1})(n)$ (pozitív osztók száma),
  - $\sigma(n) = \sum_{d \mid n} d = (I * \mathbf{1})(n)$ (pozitív osztók összege),
  - $\varphi(n)$ az Euler-féle totiens függvény ($\varphi * \mathbf{1} = I$),
  - $\mu(n)$ a Möbius-függvény: $\mu(1) = 1$, $\mu(p_1 \cdots p_k) = (-1)^k$ különböző prímekre, és $\mu(n) = 0$, ha $n$ nem négyzetmentes ($\mu * \mathbf{1} = \varepsilon$).
- **Möbius-féle megfordítási formula:**
  $$g(n) = \sum_{d \mid n} f(d) \iff f(n) = \sum_{d \mid n} \mu(d) g\left(\frac{n}{d}\right), \qquad \text{azaz } g = f * \mathbf{1} \iff f = g * \mu.$$

---

## 1. feladat

Két multiplikatív függvény szorzata, illetve hányadosa multiplikatív.

**Megoldás.**

Legyen $f$ és $g$ két multiplikatív számelméleti függvény. Ekkor a definíció szerint $f(1) = 1$ és $g(1) = 1$, továbbá bármely relatív prím $a, b \in \mathbb{N}^+$ számpár esetén ($\operatorname{lnko}(a, b) = 1$):
$$f(ab) = f(a)f(b) \qquad \text{és} \qquad g(ab) = g(a)g(b).$$

**1. A pontonkénti szorzatfüggvény ($h(n) = (f \cdot g)(n) = f(n)g(n)$) multiplikativitása:**
- *Az $n = 1$ helyen:*
  $$h(1) = f(1)g(1) = 1 \cdot 1 = 1.$$
- *Tetszőleges $\operatorname{lnko}(a, b) = 1$ relatív prím párra:*
  Felhasználva $f$ és $g$ multiplikativitását, valamint a komplex számok szorzásának kommutativitását és asszociativitását:
  $$h(ab) = f(ab)g(ab) = \big(f(a)f(b)\big)\big(g(a)g(b)\big) = \big(f(a)g(a)\big)\big(f(b)g(b)\big) = h(a)h(b).$$
Tehát a pontonkénti szorzatfüggvény multiplikatív.

**2. A pontonkénti hányadosfüggvény ($q(n) = (f / g)(n) = \frac{f(n)}{g(n)}$) multiplikativitása:**
*(Ahhoz, hogy a pontonkénti hányados minden pozitív egészre értelmezett legyen, fel kell tennünk, hogy $g(n) \neq 0$ minden $n \in \mathbb{N}^+$-ra.)*
- *Az $n = 1$ helyen:*
  $$q(1) = \frac{f(1)}{g(1)} = \frac{1}{1} = 1.$$
- *Tetszőleges $\operatorname{lnko}(a, b) = 1$ relatív prím párra:*
  $$q(ab) = \frac{f(ab)}{g(ab)} = \frac{f(a)f(b)}{g(a)g(b)} = \frac{f(a)}{g(a)} \cdot \frac{f(b)}{g(b)} = q(a)q(b).$$
Tehát a hányadosfüggvény is multiplikatív. *(És ha $f, g$ teljesen multiplikatívak, ugyanez a levezetés megmutatja, hogy $f \cdot g$ és $f/g$ is teljesen multiplikatív.)* $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a multiplikatív függvények kanonikus felbontási tétele.**

**Tétel:** *1. Ha egy $f \colon \mathbb{N}^+ \to \mathbb{C}$ függvény nem azonosan nulla ($\exists n_0 : f(n_0) \neq 0$) és minden $\operatorname{lnko}(a, b) = 1$ párra $f(ab) = f(a)f(b)$, akkor automatikusan $f(1) = 1$.*
*2. Ha $f$ multiplikatív, és $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n > 1$ szám kanonikus prímfelbontása, akkor:*
$$f(n) = f(p_1^{\alpha_1}) f(p_2^{\alpha_2}) \cdots f(p_k^{\alpha_k}).$$
*Ha pedig $f$ **teljesen multiplikatív**, akkor $f(p^\alpha) = (f(p))^\alpha$, így:*
$$f(n) = \big(f(p_1)\big)^{\alpha_1} \big(f(p_2)\big)^{\alpha_2} \cdots \big(f(p_k)\big)^{\alpha_k}.$$

**Bizonyítás:**
1. Mivel $\operatorname{lnko}(n_0, 1) = 1$, a multiplikativitási feltételből $f(n_0) = f(n_0 \cdot 1) = f(n_0) f(1)$. Mivel $f(n_0) \neq 0$, leoszthatunk vele: $f(1) = 1$.
2. A kanonikus prímfelbontásban szereplő $p_1^{\alpha_1}, p_2^{\alpha_2}, \dots, p_k^{\alpha_k}$ prímhatványok páronként relatív prímek, így $k$ szerinti teljes indukcióval:
   $$f\big(p_1^{\alpha_1} \cdots p_{k-1}^{\alpha_{k-1}} \cdot p_k^{\alpha_k}\big) = f\big(p_1^{\alpha_1} \cdots p_{k-1}^{\alpha_{k-1}}\big) \cdot f(p_k^{\alpha_k}) = \prod_{i=1}^k f(p_i^{\alpha_i}).$$
   *Tanulság:* Egy multiplikatív függvényt **teljesen és egyértelműen meghatároznak a $p^\alpha$ prímhatványokon felvett értékei** (és bármely prímhatványokon előírt értéksorozat egyértelműen kiterjeszthető multiplikatív függvénnyé!), egy teljesen multiplikatív függvényt pedig már a $p$ prímszámokon felvett értékei is egyértelműen meghatároznak! $\blacksquare$
:::

---

## 2. feladat

Két additív függvény összege, illetve különbsége additív.

**Megoldás.**

Legyen $f$ és $g$ két additív számelméleti függvény. Ekkor a definíció szerint tetszőleges relatív prím $a, b \in \mathbb{N}^+$ számpárra ($\operatorname{lnko}(a, b) = 1$):
$$f(ab) = f(a) + f(b) \qquad \text{és} \qquad g(ab) = g(a) + g(b).$$

**1. Az összegfüggvény ($s(n) = (f + g)(n) = f(n) + g(n)$) additivitása:**
Tetszőleges $\operatorname{lnko}(a, b) = 1$ esetén, az összeadás kommutativitását és asszociativitását használva:
$$s(ab) = f(ab) + g(ab) = \big(f(a) + f(b)\big) + \big(g(a) + g(b)\big) = \big(f(a) + g(a)\big) + \big(f(b) + g(b)\big) = s(a) + s(b).$$
Tehát az összegfüggvény additív.

**2. A különbségfüggvény ($d(n) = (f - g)(n) = f(n) - g(n)$) additivitása:**
Tetszőleges $\operatorname{lnko}(a, b) = 1$ esetén:
$$d(ab) = f(ab) - g(ab) = \big(f(a) + f(b)\big) - \big(g(a) + g(b)\big) = \big(f(a) - g(a)\big) + \big(f(b) - g(b)\big) = d(a) + d(b).$$
Tehát a különbségfüggvény is additív. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az additív függvények kanonikus felbontása és vektortér-struktúrája.**

**Tétel:** *Bármely $f \colon \mathbb{N}^+ \to \mathbb{C}$ additív számelméleti függvényre:*
1. *Szükségszerűen $f(1) = 0$ (annak ellenére, hogy ezt a definícióban nem kell külön kikötni!).*
2. *Ha $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n > 1$ kanonikus prímfelbontása, akkor:*
   $$f(n) = f(p_1^{\alpha_1}) + f(p_2^{\alpha_2}) + \dots + f(p_k^{\alpha_k}).$$
   *Ha pedig $f$ **teljesen additív**, akkor $f(p^\alpha) = \alpha f(p)$, így:*
   $$f(n) = \alpha_1 f(p_1) + \alpha_2 f(p_2) + \dots + \alpha_k f(p_k).$$
3. *Az additív (illetve a teljesen additív) függvények halmaza a pontonkénti összeadásra és skalárral való szorzásra nézve **vektorteret** alkot.*

**Bizonyítás:**
1. Mivel $\operatorname{lnko}(1, 1) = 1$, az additivitás definícióját $a = 1, b = 1$-re alkalmazva:
   $$f(1) = f(1 \cdot 1) = f(1) + f(1).$$
   Mindkét oldalból $f(1)$-et kivonva azonnal kapjuk, hogy **$f(1) = 0$**. (Ezért egyetlen olyan függvény sem lehet additív, amelyre $f(1) \neq 0$!)
2. A páronként relatív prím $p_i^{\alpha_i}$ prímhatványokra indukcióval $f(\prod p_i^{\alpha_i}) = \sum f(p_i^{\alpha_i})$. Teljesen additív esetben $f(p^\alpha) = f(p \cdot p^{\alpha-1}) = f(p) + f(p^{\alpha-1}) = \dots = \alpha f(p)$.
3. A 2. feladat szerint az összeg és különbség additív, és bármely $c \in \mathbb{C}$ skalárra $(cf)(ab) = c(f(a)+f(b)) = (cf)(a) + (cf)(b)$, tehát az additív függvények zártak a lineáris kombinációkra (altér a $\mathbb{C}^{\mathbb{N}^+}$ függvénytérben). $\blacksquare$
:::

---

## 3. feladat

Legyen $f$ számelméleti függvény, $f(n) > 0$ minden $n$ természetes számra. Igazoljuk, hogy ha $f$ multiplikatív, akkor $\log f$ additív.

**Megoldás.**

Mivel $f(n) > 0$ minden $n \in \mathbb{N}^+$ pozitív egész számra, a $h(n) = (\log f)(n) = \log(f(n))$ valós értékű számelméleti függvény minden $n \in \mathbb{N}^+$-ra értelmezett (bármely rögzített $a > 0, a \neq 1$ alapú logaritmusra, így a természetes $\ln$ vagy a $10$-es alapú logaritmusra is).

- *Ellenőrzés az $n = 1$ helyen:* Mivel $f$ multiplikatív, $f(1) = 1$, így $h(1) = \log(f(1)) = \log 1 = 0$.
- *Az additivitás igazolása:* Legyenek $a, b \in \mathbb{N}^+$ tetszőleges relatív prím számok ($\operatorname{lnko}(a, b) = 1$). Mivel $f$ multiplikatív:
  $$f(ab) = f(a)f(b).$$
  Vegyük mindkét pozitív oldal logaritmusát, és használjuk a logaritmus alaptulajdonságát ($\log(xy) = \log x + \log y$ minden $x, y > 0$-ra):
  $$h(ab) = \log(f(ab)) = \log\big(f(a)f(b)\big) = \log(f(a)) + \log(f(b)) = h(a) + h(b).$$
Ez pontosan az additivitás definíciója, tehát a $\log f$ függvény **additív**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — izomorfizmus a pozitív multiplikatív és a valós additív függvények között.**

**Tétel (Exponenciális–logaritmikus megfeleltetés):** *Legyen $c > 0, c \neq 1$ egy rögzített valós alap (pl. $c = e$ vagy $c = 2$). Ekkor:*
1. *Ha $f \colon \mathbb{N}^+ \to (0, \infty)$ pozitív értékű (teljesen) multiplikatív függvény, akkor $g(n) = \log_c f(n)$ valós értékű (teljesen) additív függvény.*
2. *Megfordítva: ha $g \colon \mathbb{N}^+ \to \mathbb{R}$ valós értékű (teljesen) additív függvény, akkor az $f(n) = c^{g(n)}$ függvény pozitív értékű (teljesen) multiplikatív függvény!*

**Bizonyítás a 2. állításra (amit a 4. feladatban mindjárt fel is használunk!):**
Legyen $g$ additív, és $f(n) = c^{g(n)}$.
- A 2. feladat elméleti háttere szerint additív függvényre $g(1) = 0$, így:
  $$f(1) = c^{g(1)} = c^0 = 1.$$
- Tetszőleges $\operatorname{lnko}(a, b) = 1$ (illetve teljesen additív $g$ esetén tetszőleges $a, b \in \mathbb{N}^+$) számpárra a hatványozás $c^{u+v} = c^u \cdot c^v$ azonossága miatt:
  $$f(ab) = c^{g(ab)} = c^{g(a) + g(b)} = c^{g(a)} \cdot c^{g(b)} = f(a)f(b).$$
Tehát $f(n) = c^{g(n)}$ valóban (teljesen) multiplikatív! $\blacksquare$
*(Algebrai nyelven: a $\log_c$ és $c^{(\cdot)}$ leképezések egymás inverzei, és csoportizomorfizmust létesítenek a pozitív multiplikatív függvények pontonkénti szorzási csoportja és a valós additív függvények pontonkénti összeadási csoportja között.)*
:::

---

## 4. feladat

Az alábbi $f \colon \mathbb{N} \to \mathbb{R}$ függvények közül melyek multiplikatívak, melyek additívak?
$$f(n) = n^3, \qquad f(n) = 2^{\omega(n)}, \qquad f(n) = n + 2.$$
($\omega(n)$ az $n$ különböző prímosztóinak számát jelöli)

**Megoldás.**

*(Megjegyzés: A számelméleti függvények értelmezési tartománya a pozitív egészek $\mathbb{N}^+ = \{1, 2, 3, \dots\}$ halmaza.)*

### 1. $f_1(n) = n^3$
- **Multiplikatív-e?** **Igen, multiplikatív (sőt, teljesen multiplikatív).**
  - $f_1(1) = 1^3 = 1$.
  - Tetszőleges $a, b \in \mathbb{N}^+$ (nemcsak relatív prím!) számokra a hatványozás azonossága szerint:
    $$f_1(ab) = (ab)^3 = a^3 b^3 = f_1(a)f_1(b).$$
- **Additív-e?** **Nem additív.**
  - *1. indoklás:* Egy additív függvényre $f(1) = 0$ kellene teljesüljön, de itt $f_1(1) = 1 \neq 0$.
  - *2. indoklás (konkrét ellenpélda):* Válasszuk az $a = 2, b = 3$ relatív prím párt ($\operatorname{lnko}(2, 3) = 1$). Ekkor:
    $$f_1(2 \cdot 3) = f_1(6) = 6^3 = 216, \qquad \text{míg} \qquad f_1(2) + f_1(3) = 2^3 + 3^3 = 8 + 27 = 35 \neq 216.$$

---

### 2. $f_2(n) = 2^{\omega(n)}$
- **Először vizsgáljuk az $\omega(n)$ függvényt** (az $n$ különböző prímosztóinak számát):
  - Az $1$-nek nincs prímosztója, így $\omega(1) = 0$.
  - Ha $\operatorname{lnko}(a, b) = 1$, akkor $a$-nak és $b$-nek **nincs közös prímosztója**! Ezért az $ab$ szorzat különböző prímosztóinak halmaza az $a$ prímosztóinak és a $b$ prímosztóinak **diszjunkt uniója**, tehát:
    $$\omega(ab) = \omega(a) + \omega(b) \qquad (\text{minden } \operatorname{lnko}(a, b) = 1 \text{ esetén}),$$
    vagyis az $\omega(n)$ függvény **additív**! *(De nem teljesen additív, mert pl. $\omega(2 \cdot 2) = \omega(4) = 1 \neq \omega(2) + \omega(2) = 1 + 1 = 2$.)*
- **Multiplikatív-e $f_2(n) = 2^{\omega(n)}$?** **Igen, multiplikatív** (de nem teljesen multiplikatív).
  - $f_2(1) = 2^{\omega(1)} = 2^0 = 1$.
  - Tetszőleges $\operatorname{lnko}(a, b) = 1$ esetén:
    $$f_2(ab) = 2^{\omega(ab)} = 2^{\omega(a) + \omega(b)} = 2^{\omega(a)} \cdot 2^{\omega(b)} = f_2(a)f_2(b).$$
  - *(Nem teljesen multiplikatív, mert $f_2(2 \cdot 2) = f_2(4) = 2^1 = 2 \neq f_2(2)f_2(2) = 2 \cdot 2 = 4$.)*
- **Additív-e $f_2(n) = 2^{\omega(n)}$?** **Nem additív.**
  - Egyrészt $f_2(1) = 1 \neq 0$.
  - Másrészt pl. $\operatorname{lnko}(2, 15) = 1$, és $f_2(30) = 2^{\omega(2\cdot 3\cdot 5)} = 2^3 = 8$, míg $f_2(2) + f_2(15) = 2^1 + 2^2 = 2 + 4 = 6 \neq 8$.

---

### 3. $f_3(n) = n + 2$
- **Multiplikatív-e?** **Nem multiplikatív.**
  - Egyrészt $f_3(1) = 1 + 2 = 3 \neq 1$.
  - Másrészt pl. $\operatorname{lnko}(2, 3) = 1$: $f_3(2 \cdot 3) = f_3(6) = 8$, míg $f_3(2)f_3(3) = 4 \cdot 5 = 20 \neq 8$.
- **Additív-e?** **Nem additív.**
  - Egyrészt $f_3(1) = 3 \neq 0$.
  - Másrészt $\operatorname{lnko}(2, 3) = 1$: $f_3(6) = 8$, míg $f_3(2) + f_3(3) = 4 + 5 = 9 \neq 8$.

**Összefoglaló táblázat:**

| Függvény | Multiplikatív? | Teljesen multiplikatív? | Additív? |
|:--:|:--:|:--:|:--:|
| $f(n) = n^3$ | **Igen** | **Igen** | Nem |
| $f(n) = 2^{\omega(n)}$ | **Igen** | Nem | Nem |
| $f(n) = n + 2$ | Nem | Nem | Nem |

::: elmelet
**Elméleti háttér és bizonyítás — az $\omega(n)$ és $\Omega(n)$ függvények, valamint a $2^{\omega(n)}$ kombinatorikus jelentése.**

**1. Két prímszámláló függvény: $\omega(n)$ vs. $\Omega(n)$:**
Legyen $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n$ kanonikus prímfelbontása.
- $\omega(n) = k$ (a **különböző** prímosztók száma): **additív**, de nem teljesen additív ($\omega(p^\alpha) = 1$ minden $\alpha \ge 1$-re).
- $\Omega(n) = \alpha_1 + \alpha_2 + \dots + \alpha_k$ (a prímosztók **multiplicitással** számolt száma): **teljesen additív**, mert a számelmélet alaptétele szerint tetszőleges $a, b \in \mathbb{N}^+$ szorzásakor a prímtényezők kitevői összeadódnak, így $\Omega(ab) = \Omega(a) + \Omega(b)$!
- *Következmény (3. feladat elméleti hátteréből):* Bármely $c \neq 0$ konstansra a $c^{\omega(n)}$ függvény **multiplikatív**, a $c^{\Omega(n)}$ függvény pedig **teljesen multiplikatív** (speciálisan $c = -1$-re a **Liouville-féle $\lambda(n) = (-1)^{\Omega(n)}$** függvény teljesen multiplikatív!).

**2. Tétel (Mit számol a $2^{\omega(n)}$ függvény?):** *Minden $n \in \mathbb{N}^+$ esetén:*
1. $2^{\omega(n)} = \sum_{d \mid n} |\mu(d)|$ *(az $n$ négyzetmentes pozitív osztóinak száma)*;
2. $2^{\omega(n)}$ *megegyezik az olyan $(a, b) \in \mathbb{N}^+ \times \mathbb{N}^+$ rendezett számpárok számával, amelyekre $a b = n$ és $\operatorname{lnko}(a, b) = 1$ (unitér osztópárok)!*

**Bizonyítás:**
Ha $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ ($k = \omega(n)$), akkor:
1. Egy $d \mid n$ osztó pontosan akkor négyzetmentes ($|\mu(d)| = 1$), ha minden $p_i$ prímtényező kitevője $d$-ben $0$ vagy $1$. Mivel a $k = \omega(n)$ darab prím mindegyikéről egymástól függetlenül $2$-féleképpen dönthetünk (benne van-e $d$-ben vagy sem), a négyzetmentes osztók száma pontosan $2^k = 2^{\omega(n)}$.
2. Ha $a b = n$ és $\operatorname{lnko}(a, b) = 1$, akkor egyetlen $p_i$ prím sem oszthatja egyszerre $a$-t és $b$-t is, ezért a teljes $p_i^{\alpha_i}$ prímhatványnak vagy teljes egészében $a$-ba, vagy teljes egészében $b$-be kell kerülnie ($2$ lehetőség minden $i = 1, \dots, k$-ra), ami ismét pontosan $2^k = 2^{\omega(n)}$ darab relatív prím osztópárt ad! $\blacksquare$
:::

---

## 5. feladat

A von Mangoldt-féle $\Lambda$ függvény definíciója a következő:
$$\Lambda(n) = \begin{cases} \log p, & \text{ha } n = p^\alpha, \text{ ahol } p \text{ prím és } \alpha \ge 1, \\ 0, & \text{különben.} \end{cases}$$
Igazoljuk, hogy $\Lambda$ nem additív.

**Megoldás.**

Az additivitás cáfolatához elegendő egyetlen olyan relatív prím $a, b \in \mathbb{N}^+$ számpárt ($\operatorname{lnko}(a, b) = 1$) mutatnunk, amelyre $\Lambda(ab) \neq \Lambda(a) + \Lambda(b)$.

- Válasszuk a két legkisebb prímszámot: legyen **$a = 2$** és **$b = 3$**. Mivel különböző prímek, relatív prímek egymáshoz: $\operatorname{lnko}(2, 3) = 1$.
- Számítsuk ki a függvényértékeket a definíció alapján:
  - $2 = 2^1$ prímhatvány ($p = 2, \alpha = 1$), ezért $\Lambda(2) = \log 2$.
  - $3 = 3^1$ prímhatvány ($p = 3, \alpha = 1$), ezért $\Lambda(3) = \log 3$.
  - A szorzatuk $ab = 2 \cdot 3 = 6$. A $6$ számnak két különböző prímosztója van ($2$ és $3$), tehát a **$6$ nem prímhatvány**! A definíció „különben” ága szerint ezért:
    $$\Lambda(6) = 0.$$
- Hasonlítsuk össze a két oldalt:
  $$\Lambda(2 \cdot 3) = \Lambda(6) = 0, \qquad \text{míg} \qquad \Lambda(2) + \Lambda(3) = \log 2 + \log 3 = \log 6 > 0.$$
  Mivel $0 \neq \log 6$, ezért $\Lambda(2 \cdot 3) \neq \Lambda(2) + \Lambda(3)$.

Tehát a von Mangoldt-féle $\Lambda$ függvény **nem additív** (és nem is multiplikatív, hiszen $\Lambda(1) = 0 \neq 1$). $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — miért vezették be a von Mangoldt-féle $\Lambda$ függvényt?**

A prímszámok eloszlásának vizsgálatakor a $\log n$ függvény teljesen additív: ha $n = \prod_{i=1}^k p_i^{\alpha_i}$, akkor
$$\log n = \sum_{i=1}^k \alpha_i \log p_i = \sum_{i=1}^k \underbrace{(\log p_i + \dots + \log p_i)}_{\alpha_i \text{ db}}.$$
A von Mangoldt-függvény pontosan úgy van megalkotva, hogy amikor összegezzük $n$ összes $d \mid n$ osztójára, minden $p_i \mid n$ prímhez az $n$-et osztó $p_i^1, p_i^2, \dots, p_i^{\alpha_i}$ prímhatványok mindegyike egy-egy $\log p_i$ tagot adjon (összesen $\alpha_i \log p_i$-t), míg az összetett (több különböző prímmel osztható) osztók $0$-t adjanak!
Így születik meg a 6. feladat (2) részében bizonyítandó fundamentális azonosság:
$$\sum_{d \mid n} \Lambda(d) = \log n \qquad \Longleftrightarrow \qquad \Lambda * \mathbf{1} = \log.$$
A Möbius-féle megfordítási formulával ebből azonnal adódik $\Lambda$ explicit kifejezése:
$$\Lambda = \log * \mu \qquad \Longleftrightarrow \qquad \Lambda(n) = \sum_{d \mid n} \mu(d) \log\left(\frac{n}{d}\right) = -\sum_{d \mid n} \mu(d) \log d$$
(mivel $\log(n/d) = \log n - \log d$, és $n > 1$-re $(\log n)\sum_{d \mid n} \mu(d) = 0$).
:::

---

## 6. feladat

Bizonyítsuk, hogy

(1) $\sum_{d \mid n} \mu(d) = \lfloor 1/n \rfloor$,

(2) (házi feladat) $\sum_{d \mid n} \Lambda(d) = \log n$.

**Megoldás.**

### (1) $\sum_{d \mid n} \mu(d) = \lfloor 1/n \rfloor = \varepsilon(n)$ bizonyítása

A jobb oldalon álló $\lfloor 1/n \rfloor$ kifejezés értéke $n = 1$-re $\lfloor 1/1 \rfloor = 1$, minden $n > 1$ pozitív egészre pedig $0 < 1/n < 1$ miatt $\lfloor 1/n \rfloor = 0$, vagyis ez éppen a $\varepsilon(n)$ Dirichlet-egységelem.
Két különböző (egy kombinatorikus-binomiális és egy multiplikativitási) bizonyítást is adunk:

**1. bizonyítás (a binomiális tétellel):**
- **Ha $n = 1$:** Az $1$ egyetlen pozitív osztója $d = 1$, így:
  $$\sum_{d \mid 1} \mu(d) = \mu(1) = 1 = \lfloor 1/1 \rfloor.$$
- **Ha $n > 1$:** Írjuk fel $n$ kanonikus prímfelbontását:
  $$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k} \qquad (k = \omega(n) \ge 1,\ \alpha_i \ge 1).$$
  A Möbius-függvény definíciója szerint $\mu(d) = 0$, valahányszor $d$-nek van négyzetes prímosztója ($p_i^2 \mid d$). Ezért az összegben kizárólag a **négyzetmentes** $d \mid n$ osztókat kell figyelembe vennünk!
  Egy négyzetmentes $d \mid n$ osztó a $\{p_1, p_2, \dots, p_k\}$ prímhalmaz valamely $j$ elemű részhalmazának szorzata ($0 \le j \le k$, ahol $j = 0$-hoz az üres szorzat, $d = 1$ tartozik):
  - Minden $j$ darab különböző prímből álló $d = p_{i_1} \cdots p_{i_j}$ osztóra $\mu(d) = (-1)^j$.
  - A $k$ darab prím közül $j$ darabot pontosan $\binom{k}{j}$-féleképpen választhatunk ki.
  Így az összeg $j = 0, 1, \dots, k$ szerint csoportosítva, majd a $(1 + x)^k = \sum_{j=0}^k \binom{k}{j} x^j$ binomiális tételt $x = -1$-re alkalmazva (mivel $k \ge 1$):
  $$\sum_{d \mid n} \mu(d) = \sum_{j=0}^k \binom{k}{j} (-1)^j = (1 - 1)^k = 0^k = 0 = \lfloor 1/n \rfloor. \quad \blacksquare$$

**2. bizonyítás (a multiplikativitás felhasználásával):**
A $\mu$ függvény multiplikatív ($\mu(1) = 1$, és ha $\operatorname{lnko}(a, b) = 1$, akkor $ab$ pontosan akkor négyzetmentes, ha $a$ és $b$ is az, és ekkor $\mu(ab) = (-1)^{\omega(a)+\omega(b)} = (-1)^{\omega(a)}(-1)^{\omega(b)} = \mu(a)\mu(b)$).
A 13. feladat (3) része szerint két multiplikatív függvény, $\mu$ és $\mathbf{1}$ konvolúciója, $F(n) = (\mu * \mathbf{1})(n) = \sum_{d \mid n} \mu(d)$ is **multiplikatív**!
Ezért $F(1) = 1$, és $n = \prod_{i=1}^k p_i^{\alpha_i} > 1$ értékét elég a $p^\alpha$ ($\alpha \ge 1$) prímhatványokon kiszámolni:
$$F(p^\alpha) = \sum_{d \mid p^\alpha} \mu(d) = \mu(1) + \mu(p) + \mu(p^2) + \dots + \mu(p^\alpha) = 1 + (-1) + 0 + \dots + 0 = 0.$$
Mivel minden $p_i^{\alpha_i}$ ($\alpha_i \ge 1$) prímhatványon $F(p_i^{\alpha_i}) = 0$, a multiplikativitás miatt minden $n > 1$-re:
$$F(n) = \prod_{i=1}^k F(p_i^{\alpha_i}) = \prod_{i=1}^k 0 = 0. \quad \blacksquare$$

---

### (2) (házi feladat) $\sum_{d \mid n} \Lambda(d) = \log n$ bizonyítása

- **Ha $n = 1$:** Az egyetlen osztó $d = 1$. Mivel az $1$ nem prímhatvány, $\Lambda(1) = 0$, a jobb oldal pedig $\log 1 = 0$, így $0 = 0$ teljesül.
- **Ha $n > 1$:** Írjuk fel $n$ kanonikus prímfelbontását:
  $$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k} \qquad (k \ge 1,\ \alpha_i \ge 1).$$
  Az $n$ pozitív osztói közül a $\Lambda(d)$ függvény definíció szerint **csak a $d = p_i^j$ prímhatványokon** vesz fel nem nulla értéket!
  Melyek azok a prímhatványok, amelyek osztói $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$-nek?
  Pontosan a
  $$d = p_i^j \qquad (i \in \{1, 2, \dots, k\},\quad j \in \{1, 2, \dots, \alpha_i\})$$
  alakú számok, és ezekre $\Lambda(p_i^j) = \log p_i$ (a $j$ kitevőtől függetlenül!).
  Minden egyéb osztóra ($d = 1$-re, valamint a legalább két különböző prímosztót tartalmazó osztókra) $\Lambda(d) = 0$.
  Így az összegben minden $p_i$ prímosztóhoz pontosan $\alpha_i$ darab ($j = 1, 2, \dots, \alpha_i$) egyenlő $\log p_i$ tag tartozik:
  $$\sum_{d \mid n} \Lambda(d) = \sum_{i=1}^k \sum_{j=1}^{\alpha_i} \Lambda(p_i^j) = \sum_{i=1}^k \sum_{j=1}^{\alpha_i} \log p_i = \sum_{i=1}^k \alpha_i \log p_i.$$
  Alkalmazzuk a logaritmus hatványra és szorzatra vonatkozó azonosságait ($c \log x = \log(x^c)$ és $\sum \log y_i = \log \prod y_i$):
  $$\sum_{i=1}^k \alpha_i \log p_i = \sum_{i=1}^k \log\big(p_i^{\alpha_i}\big) = \log\left(\prod_{i=1}^k p_i^{\alpha_i}\right) = \log n. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — a Möbius-függvény és a logikai szita (tartalmazás-kizárás elve), valamint a Legendre–Csebisev-képlet $n!$-ra.**

**1. Miért éppen $(-1)^k$ a Möbius-függvény értéke $k$ különböző prím szorzatán?**
A $\sum_{d \mid n} \mu(d) = \varepsilon(n)$ azonosság nem más, mint a **logikai szitaformula (tartalmazás-kizárás elve)** számelméleti alakja! Ha egy halmazban meg akarjuk számolni az $n = p_1^{\alpha_1}\cdots p_k^{\alpha_k}$ számhoz relatív prím elemeket (amelyek egyik $p_i$-vel sem oszthatók), akkor az összes elemből ($d = 1,\ \mu(1) = +1$) levonjuk az egyes $p_i$ prímekkel oszthatókat ($d = p_i,\ \mu(p_i) = -1$), visszaadjuk a páronkénti $p_i p_j$ szorzatokkal oszthatókat ($\mu(p_i p_j) = +1$), és így tovább! Egy elem, amelynek $\operatorname{lnko}$-ja $n$-nel $g > 1$, pontosan $\sum_{d \mid g} \mu(d) = 0$-szor kerül beszámításra, míg a relatív prím elemek ($g = 1$) pontosan $\mu(1) = 1$-szer!

**2. A $\sum_{d \mid m} \Lambda(d) = \log m$ azonosság alkalmazása $\log(n!)$-ra (Csebisev-azonosság):**
Összegezzük a 6/2. feladat azonosságát $m = 1, 2, \dots, n$-re:
$$\log(n!) = \sum_{m=1}^n \log m = \sum_{m=1}^n \sum_{d \mid m} \Lambda(d).$$
Cseréljük fel az összegzés sorrendjét! Egy adott $d \le n$ osztónak pontosan $\lfloor n/d \rfloor$ darab többszöröse van az $\{1, 2, \dots, n\}$ halmazban, így:
$$\log(n!) = \sum_{d=1}^n \Lambda(d) \left\lfloor \frac{n}{d} \right\rfloor = \sum_{p \le n} \log p \sum_{\alpha \ge 1} \left\lfloor \frac{n}{p^\alpha} \right\rfloor.$$
Ez egyetlen csapásra bebizonyítja a híres **Legendre-képletet**, miszerint az $n!$ prímfelbontásában bármely $p$ prím kitevője $v_p(n!) = \sum_{\alpha \ge 1} \lfloor n / p^\alpha \rfloor$!
:::

---

## 7. feladat

Melyek azok a pozitív egész számok, amelyeknek pontosan 3 pozitív osztójuk van?

**Megoldás.**

**A keresett számok pontosan a prímszámok négyzetei: $n = p^2$ ($p$ prímszám), azaz $4, 9, 25, 49, 121, 169, \dots$.**

**Részletes levezetés:**
Legyen $n \in \mathbb{N}^+$ ($n > 1$, hiszen $d(1) = 1 \neq 3$) kanonikus prímfelbontása:
$$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k} \qquad (k \ge 1,\ \alpha_1, \dots, \alpha_k \ge 1).$$
A pozitív osztók számának képlete szerint:
$$d(n) = (\alpha_1 + 1)(\alpha_2 + 1)\cdots(\alpha_k + 1) = 3.$$
Mivel minden $\alpha_i \ge 1$, a szorzat minden egyes $(\alpha_i + 1)$ tényezője legalább $2$-vel egyenlő egész szám ($\alpha_i + 1 \ge 2$).
A $3$ azonban **prímszám**, így $2$-nél nem kisebb pozitív egészek szorzataként kizárólag **egytényezős** szorzatként állhat elő:
$$k = 1 \qquad \text{és} \qquad \alpha_1 + 1 = 3 \implies \alpha_1 = 2.$$
Tehát az $n$ számnak egyetlen prímosztója van ($p_1 = p$), és annak kitevője $2$:
$$\mathbf{n = p^2} \qquad (p \text{ prímszám}).$$
*Ellenőrzés:* Egy $p^2$ ($p$ prím) alakú szám pozitív osztói $1, p, p^2$, ami valóban pontosan $3$ darab osztó. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az osztók számának képlete ($d(n)$) és nevezetes osztószám-osztályozások.**

**1. Tétel (Az osztók számának képlete):** *Ha $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ egy $n > 1$ pozitív egész kanonikus prímfelbontása, akkor pozitív osztóinak száma:*
$$d(n) = (\alpha_1 + 1)(\alpha_2 + 1)\cdots(\alpha_k + 1).$$

**Bizonyítás:**
A számelmélet alaptétele szerint egy $t \in \mathbb{N}^+$ szám pontosan akkor osztója $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$-nek, ha $t$ prímosztói csak a $p_1, \dots, p_k$ prímek közül kerülnek ki, és kitevőik nem haladják meg az $n$-beli kitevőket, vagyis ha $t$ egyértelműen felírható
$$t = p_1^{\beta_1} p_2^{\beta_2} \cdots p_k^{\beta_k} \qquad \text{alakban, ahol} \qquad 0 \le \beta_i \le \alpha_i \quad (i = 1, 2, \dots, k).$$
A $t$ osztók tehát bijektív megfeleltetésben állnak a $(\beta_1, \beta_2, \dots, \beta_k)$ kitevő-$k$-asokkal. Mivel $\beta_i \in \{0, 1, 2, \dots, \alpha_i\}$ egymástól függetlenül $(\alpha_i + 1)$-féle értéket vehet fel, a szorzási szabály szerint az összes választási lehetőség száma $\prod_{i=1}^k (\alpha_i + 1)$. $\blacksquare$

**2. Fontos következmények (Osztályozás $d(n)$ alapján):**
- $d(n) = 1 \iff n = 1$.
- $d(n) = 2 \iff n = p$ prímszám.
- Általában, ha $q$ prímszám, akkor $d(n) = q \iff n = p^{q-1}$ valamely $p$ prímszámra (a 7. feladat a $q = 3$ eset).
- **$d(n)$ páratlan $\iff n$ négyzetszám!** *Bizonyítás:* A $(\alpha_1 + 1)\cdots(\alpha_k + 1)$ szorzat pontosan akkor páratlan, ha minden egyes tényezője páratlan ($\alpha_i + 1$ páratlan), ami pontosan akkor teljesül, ha minden $\alpha_i$ kitevő **páros** ($\alpha_i = 2\gamma_i$), vagyis ha $n = \left(\prod p_i^{\gamma_i}\right)^2$ négyzetszám! $\blacksquare$
:::

---

## 8. feladat

Jelölje $d(n)$ az $n$ pozitív egész szám osztóinak számát. Lássuk be, hogy minden $n \ge 1$ esetén fennáll a $d(n) \le 2\sqrt{n}$ egyenlőtlenség.

**Megoldás.**

**Bizonyítás (az osztók komplementer párba állításával):**
Állítsuk párba az $n$ pozitív egész szám pozitív osztóit! Ha $d \mid n$, akkor a komplementer osztó, $d' = \frac{n}{d}$ szintén pozitív egész osztója $n$-nek, és szorzatuk $d \cdot d' = n$.
Vizsgáljuk meg bármely ilyen $\{d, d'\}$ osztópár két elemének nagyságát:
- Nem lehet mindkét elem szigorúan nagyobb, mint $\sqrt{n}$, hiszen ha $d > \sqrt{n}$ és $d' > \sqrt{n}$ lenne, akkor a szorzatukra $d \cdot d' > \sqrt{n} \cdot \sqrt{n} = n$ állna fenn, ami ellentmond a $d \cdot d' = n$ egyenlőségnek!
- Tehát minden $\{d, n/d\}$ osztópárban a két osztó közül a kisebbik (vagy egyenlőség esetén mindkettő) legfeljebb $\sqrt{n}$:
  $$\min\left(d, \frac{n}{d}\right) \le \sqrt{n}.$$
- Más szóval az $n$ pozitív osztói két részhalmazra oszthatók:
  $$D_{\le} = \{d \mid n : 1 \le d \le \sqrt{n}\} \qquad \text{és} \qquad D_{\ge} = \{d' \mid n : \sqrt{n} \le d' \le n\},$$
  és a $d \mapsto \frac{n}{d}$ leképezés bijekció a $D_{\le}$ és $D_{\ge}$ halmazok között, így $|D_{\le}| = |D_{\ge}|$, és minden osztó szerepel a két halmaz valamelyikében:
  $$d(n) \le |D_{\le}| + |D_{\ge}| = 2 \cdot |D_{\le}|.$$
- Hány elemű lehet a $D_{\le}$ halmaz? Mivel $D_{\le}$ elemei az $[1, \sqrt{n}]$ intervallumba eső pozitív egész számok közül kerülnek ki, és $[1, \sqrt{n}]$-ben összesen $\lfloor\sqrt{n}\rfloor \le \sqrt{n}$ darab pozitív egész szám van:
  $$|D_{\le}| \le \lfloor\sqrt{n}\rfloor \le \sqrt{n}.$$
Ezt behelyettesítve kapjuk:
$$d(n) \le 2 |D_{\le}| \le 2\lfloor\sqrt{n}\rfloor \le \mathbf{2\sqrt{n}}. \quad \blacksquare$$

*(Mikor áll fenn egyenlőség a $d(n) \le 2\sqrt{n}$ becslésben? Ha $n$ négyzetszám, a $d = \sqrt{n}$ osztó önmagának a párja, így $d(n) = 2|D_{\le}| - 1 < 2\sqrt{n}$; ha $n$ nem négyzetszám, akkor $\lfloor\sqrt{n}\rfloor < \sqrt{n}$, így $d(n) \le 2\lfloor\sqrt{n}\rfloor < 2\sqrt{n}$. Tehát a szigorú $d(n) < 2\sqrt{n}$ egyenlőtlenség is minden $n \ge 1$-re teljesül!)*

::: elmelet
**Elméleti háttér és bizonyítás — az osztópárosítás következményei és a $d(n)$ függvény aszimptotikus növekedése.**

**1. Az osztópárosítás három alapvető következménye:**
1. *Prímtesztelés $\sqrt{n}$-ig:* Ha $n > 1$ összetett szám, akkor van valódi osztópárja ($1 < d \le n/d < n$), amelynek kisebbik eleme $d \le \sqrt{n}$, így $n$ legkisebb prímosztója is $\le \sqrt{n}$. Ezért egy $n$ szám prímségének eldöntéséhez (és az Eratoszthenészi szitához) elég a $\le \sqrt{n}$ prímszámokkal való oszthatóságot ellenőrizni!
2. *Négyzetszámok és páratlan osztószám:* Az $t \mapsto n/t$ involúció az $n$ osztóit kételemű $\{t, n/t\}$ párokba állítja, kivéve a fixpontot ($t = n/t \iff t^2 = n \iff t = \sqrt{n}$). Fixpont tehát pontosan akkor létezik, ha $n$ négyzetszám, amiből prímtényezős felbontás nélkül is azonnal látszik, hogy **$d(n)$ pontosan akkor páratlan, ha $n$ négyzetszám**!

**2. Milyen gyorsan nő valójában a $d(n)$ függvény? ($d(n) = o(n^\varepsilon)$):**
A $2\sqrt{n} = 2n^{1/2}$ felső becslés elemi, de nagy $n$-ekre rendkívül bő: valójában **bármely tetszőlegesen kicsi $\varepsilon > 0$ kitevőre** igaz, hogy $\lim_{n \to \infty} \frac{d(n)}{n^\varepsilon} = 0$!
*Bizonyítás vázlata:* Írjuk fel a $\frac{d(n)}{n^\varepsilon} = \prod_{i=1}^k \frac{\alpha_i + 1}{p_i^{\varepsilon \alpha_i}}$ hányadost.
- Azokra a $p_i > 2^{1/\varepsilon}$ nagy prímekre, amelyekre $p_i^\varepsilon > 2$, minden $\alpha_i \ge 1$-re $\frac{\alpha_i + 1}{p_i^{\varepsilon \alpha_i}} < \frac{\alpha_i + 1}{2^{\alpha_i}} \le 1$.
- A véges sok $p_i \le 2^{1/\varepsilon}$ kis prímre pedig a $\frac{\alpha + 1}{p_i^{\varepsilon \alpha}}$ sorozat $\alpha \to \infty$ esetén $0$-hoz tart, így felülről korlátos egy $C(\varepsilon)$ konstanssal. $\blacksquare$
:::

---

## 9. feladat

Igazoljuk, hogy $\prod_{t \mid n} t = n^{d(n)/2}$.

**Megoldás.**

**Bizonyítás:**
Jelölje $P$ az $n$ pozitív egész szám összes pozitív osztójának szorzatát:
$$P = \prod_{t \mid n} t.$$
Amikor a $t$ változó végigfut $n$ összes pozitív osztóján (növekvő sorrendben: $1 = t_1 < t_2 < \dots < t_{d(n)} = n$), akkor a komplementer osztó, $t' = \frac{n}{t}$ szintén pontosan egyszer fut végig $n$ összes pozitív osztóján (csökkenő sorrendben: $n = \frac{n}{t_1} > \frac{n}{t_2} > \dots > \frac{n}{t_{d(n)}} = 1$).
Ezért a szorzat tényezőinek sorrendjét megfordítva felírhatjuk $P$-t a következő alakban is:
$$P = \prod_{t \mid n} \frac{n}{t}.$$
Szorozzuk össze a két egyenlőséget, és egyesítsük a két szorzatot közös $\prod_{t \mid n}$ jel alatt:
$$P^2 = \left(\prod_{t \mid n} t\right) \cdot \left(\prod_{t \mid n} \frac{n}{t}\right) = \prod_{t \mid n} \left(t \cdot \frac{n}{t}\right) = \prod_{t \mid n} n.$$
A jobb oldali szorzatban minden egyes $t \mid n$ osztóhoz egy-egy $n$ tényező tartozik. Mivel az $n$ pozitív osztóinak száma definíció szerint $d(n)$, a szorzatban pontosan $d(n)$ darab $n$ tényezőt szorzunk össze:
$$P^2 = \underbrace{n \cdot n \cdots n}_{d(n) \text{ db}} = n^{d(n)}.$$
Mivel $P > 0$ és $n > 0$, mindkét oldalból pozitív négyzetgyököt vonva:
$$P = \prod_{t \mid n} t = \big(n^{d(n)}\big)^{1/2} = \mathbf{n^{d(n)/2}}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — miért egész szám az $n^{d(n)/2}$ kifejezés akkor is, amikor $d(n)$ páratlan, és egy második bizonyítás prímtényezőkkel.**

**1. Miért nem ad soha irracionális gyököt a $d(n)/2$ törtkitevő?**
- Ha $n$ **nem négyzetszám**, akkor a 7. és 8. feladat elméleti háttere szerint az osztók száma, $d(n)$ **páros egész szám**, így a $k = \frac{d(n)}{2}$ kitevő egész szám, tehát $n^{d(n)/2} = n^k \in \mathbb{N}^+$.
- Ha $n$ **négyzetszám**, azaz $n = m^2$ ($m = \sqrt{n} \in \mathbb{N}^+$), akkor $d(n)$ páratlan, viszont az alapban lévő $n = m^2$ négyzetből gyököt vonva:
  $$n^{d(n)/2} = (m^2)^{d(n)/2} = m^{d(n)} \in \mathbb{N}^+,$$
  ami szintén egész szám!

**2. Alternatív bizonyítás a kanonikus prímfelbontásból:**
Legyen $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$. Mennyi a $p_1$ prím kitevője az összes $t = p_1^{\beta_1} \cdots p_k^{\beta_k}$ ($0 \le \beta_j \le \alpha_j$) osztó $\prod_{t \mid n} t$ szorzatában?
Amikor $\beta_1$ rögzített, a többi $(\beta_2, \dots, \beta_k)$ kitevő $\prod_{j=2}^k (\alpha_j + 1) = \frac{d(n)}{\alpha_1 + 1}$-féleképpen választható meg. Ezért $p_1$ teljes kitevője a szorzatban:
$$\frac{d(n)}{\alpha_1 + 1} \sum_{\beta_1 = 0}^{\alpha_1} \beta_1 = \frac{d(n)}{\alpha_1 + 1} \cdot \frac{\alpha_1(\alpha_1 + 1)}{2} = \alpha_1 \cdot \frac{d(n)}{2}.$$
Mivel ez minden $p_i$ prímosztóra igaz, $\prod_{t \mid n} t = \prod_{i=1}^k p_i^{\alpha_i d(n)/2} = \left(\prod_{i=1}^k p_i^{\alpha_i}\right)^{d(n)/2} = n^{d(n)/2}$. $\blacksquare$
:::

---

## 10. feladat

Oldjuk meg a $\sigma(x) = x + 7$ egyenletet a pozitív egész számok halmazán.

**Megoldás.**

**Az egyenlet egyetlen megoldása: $x = 8$.**

**Részletes levezetés:**
A $\sigma(x)$ függvény az $x$ pozitív egész szám összes pozitív osztójának összege.
Vonjuk ki mindkét oldalból magát az $x$ számot (amely mindig osztója önmagának):
$$\sigma(x) - x = \sum_{\substack{d \mid x \\ 1 \le d < x}} d = 7.$$
Ez azt jelenti, hogy **$x$ önmagánál kisebb pozitív osztóinak (valódi osztóinak és az $1$-nek) az összege pontosan $7$**.

Vizsgáljuk meg a lehetséges eseteket:
1. **$x = 1$:** Az $1$-nek nincs önmagánál kisebb pozitív osztója ($\sigma(1) - 1 = 0 \neq 7$), nem megoldás.
2. **$x = p$ prímszám:** Egy prímszám egyetlen önmagánál kisebb pozitív osztója az $1$, így $\sigma(p) - p = 1 \neq 7$, egyetlen prímszám sem megoldás.
3. **$x$ összetett szám:**
   Mivel $x > 1$, az $1$ mindig osztója $x$-nek, így a többi (valódi: $1 < d < x$) osztó összege:
   $$\sum_{\substack{d \mid x \\ 1 < d < x}} d = 7 - 1 = 6.$$
   Ebből azonnal következik, hogy **$x$ egyetlen valódi osztója sem lehet nagyobb $6$-nál**!
   - Ha $x$-nek csak **egyetlen** $1 < d < x$ valódi osztója van, akkor egyrészt ennek az egyetlen valódi osztónak $d = 6$-nak kell lennie, másrészt egy számnak pontosan akkor van egyetlen valódi osztója (azaz összesen $3$ osztója: $1, d, x$), ha a 7. feladat szerint prímszám négyzete ($d$ prím és $x = d^2$). Azonban $d = 6$ nem prím (ha $6 \mid x$, akkor $2 \mid x$ és $3 \mid x$ is valódi osztók!), így ez az eset lehetetlen.
   - Tehát $x$-nek **legalább két különböző** valódi osztója van az $\{2, 3, 4, 5\}$ halmazból, amelyek összege $6$:
     Két vagy több különböző, $\{2, 3, 4, 5\}$-beli szám összege kizárólag egyetlen módon lehet $6$:
     $$\mathbf{2 + 4 = 6}.$$
   Tehát $x$ valódi osztói pontosan a $2$ és a $4$ (összes pozitív osztója pedig $1, 2, 4, x$), amiből azonnal adódik, hogy **$x = 8 = 2^3$**.

*Ellenőrzés:* $x = 8$ pozitív osztói $1, 2, 4, 8$, összegük $\sigma(8) = 1 + 2 + 4 + 8 = 15 = 8 + 7$. ✓

::: elmelet
**Elméleti háttér és bizonyítás — az osztóösszeg-függvény ($\sigma(n)$) kanonikus képlete.**

**Tétel:** *Az $\sigma(n) = \sum_{d \mid n} d$ osztóösszeg-függvény multiplikatív, és ha $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n > 1$ kanonikus prímfelbontása, akkor:*
$$\sigma(n) = \prod_{i=1}^k \left(1 + p_i + p_i^2 + \dots + p_i^{\alpha_i}\right) = \prod_{i=1}^k \frac{p_i^{\alpha_i + 1} - 1}{p_i - 1}.$$

**Bizonyítás:**
1. *Közvetlen algebrai bizonyítás (a szorzat kibontásával):*
   Ha a $\prod_{i=1}^k (1 + p_i + p_i^2 + \dots + p_i^{\alpha_i})$ szorzatban a disztributivitás szerint minden zárójelből kiválasztunk egy-egy $p_i^{\beta_i}$ ($0 \le \beta_i \le \alpha_i$) tagot és összeszorozzuk őket, akkor a számelmélet alaptétele szerint pontosan egyszer kapjuk meg $n$ minden egyes $d = p_1^{\beta_1} \cdots p_k^{\beta_k}$ pozitív osztóját! Tehát a szorzat összege éppen $\sum_{d \mid n} d = \sigma(n)$.
2. *Bizonyítás Dirichlet-konvolúcióval:*
   Mivel $\sigma = I * \mathbf{1}$ két multiplikatív függvény ($I(n) = n$ és $\mathbf{1}(n) = 1$) Dirichlet-konvolúciója, a 13/3. feladat szerint $\sigma$ is multiplikatív. Egy $p^\alpha$ prímhatvány pozitív osztói $1, p, p^2, \dots, p^\alpha$, amelyek egy $q = p$ hányadosú mértani sorozatot alkotnak, így összegük:
   $$\sigma(p^\alpha) = 1 + p + p^2 + \dots + p^\alpha = \frac{p^{\alpha + 1} - 1}{p - 1}.$$
   A multiplikativitás miatt $\sigma(n) = \prod_{i=1}^k \sigma(p_i^{\alpha_i}) = \prod_{i=1}^k \frac{p_i^{\alpha_i + 1} - 1}{p_i - 1}$. $\blacksquare$
:::

---

## 11. feladat

Keressük meg az összes olyan pozitív egész $x$ számot, amelyre $\varphi(x) = x - 1$ teljesül.

**Megoldás.**

**Az egyenlet megoldásai pontosan a prímszámok: $x = p$ ($p$ prím).**

**Részletes levezetés:**
Az Euler-féle $\varphi(x)$ függvény definíció szerint az $\{1, 2, \dots, x\}$ halmaz azon $k$ elemeinek a száma, amelyek relatív prímek $x$-hez ($\operatorname{lnko}(k, x) = 1$).
1. **Vizsgáljuk az $x = 1$ esetet:**
   $\varphi(1) = 1$ (mivel $\operatorname{lnko}(1, 1) = 1$), míg a jobb oldal $x - 1 = 1 - 1 = 0$. Mivel $1 \neq 0$, az $x = 1$ **nem megoldás**.
2. **Vizsgáljuk az $x > 1$ eseteket:**
   - Mivel $x > 1$, maga a $k = x$ elem soha nem relatív prím $x$-hez, hiszen $\operatorname{lnko}(x, x) = x > 1$.
   - Ezért a relatív prím elemek csak az $\{1, 2, \dots, x - 1\}$ halmaz $x - 1$ darab eleméből kerülhetnek ki, így minden $x > 1$-re:
     $$\varphi(x) \le x - 1.$$
   - Mikor áll fenn a $\varphi(x) = x - 1$ egyenlőség?
     **Pontosan akkor, ha az $\{1, 2, \dots, x - 1\}$ halmaz MIND az $x - 1$ darab eleme relatív prím $x$-hez!**
   - Ha $x$ **prímszám**, akkor $1$-en és $x$-en kívül nincs más pozitív osztója, így minden $1 \le k \le x - 1$ számra $\operatorname{lnko}(k, x) = 1$, tehát $\varphi(x) = x - 1$ teljesül.
   - Ha $x > 1$ **összetett szám**, akkor létezik legalább egy olyan $d$ valódi osztója, amelyre $1 < d < x$. Ez a $d$ elem benne van az $\{1, 2, \dots, x - 1\}$ halmazban, de $\operatorname{lnko}(d, x) = d > 1$, így $d$ sem relatív prím $x$-hez! Tehát az $x$-en kívül a $d$ is kiesik, vagyis minden összetett $x$ számra $\varphi(x) \le x - 2 < x - 1$.

Következésképpen $\varphi(x) = x - 1$ pontosan akkor teljesül, ha **$x$ prímszám**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az Euler-féle $\varphi(n)$ függvény multiplikativitása és kanonikus képlete.**

**Tétel:** *Az Euler-féle $\varphi(n)$ függvény multiplikatív, és bármely $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ ($n \ge 1$) pozitív egész számra:*
$$\varphi(n) = \prod_{i=1}^k \left(p_i^{\alpha_i} - p_i^{\alpha_i - 1}\right) = \prod_{i=1}^k p_i^{\alpha_i - 1}(p_i - 1) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right).$$

**Bizonyítás:**
1. *Érték prímhatványokon ($\varphi(p^\alpha) = p^\alpha - p^{\alpha-1}$):*
   Egy $1 \le m \le p^\alpha$ egész szám pontosan akkor **nem** relatív prím a $p^\alpha$ prímhatványhoz ($\operatorname{lnko}(m, p^\alpha) > 1$), ha osztható az egyetlen $p$ prímosztóval: $p \mid m$.
   Az $\{1, 2, \dots, p^\alpha\}$ halmazban a $p$-vel osztható számok a $1\cdot p,\ 2\cdot p,\ 3\cdot p,\ \dots,\ p^{\alpha-1}\cdot p$, amelyek száma pontosan $p^{\alpha-1}$.
   Így a megmaradó (a $p^\alpha$-hoz relatív prím) számok száma:
   $$\varphi(p^\alpha) = p^\alpha - p^{\alpha-1} = p^{\alpha-1}(p - 1) = p^\alpha\left(1 - \frac{1}{p}\right).$$
2. *A $\varphi$ függvény multiplikativitása (a kínai maradéktétellel):*
   Legyen $\operatorname{lnko}(a, b) = 1$. A kínai maradéktétel szerint az $x \bmod ab \mapsto (x \bmod a,\ x \bmod b)$ leképezés gyűrűizomorfizmus a $\mathbb{Z}_{ab}$ és a $\mathbb{Z}_a \times \mathbb{Z}_b$ gyűrűk között. Egy $x$ maradékosztály pontosan akkor relatív prím $ab$-hez (egység $\mathbb{Z}_{ab}$-ben), ha relatív prím $a$-hoz ÉS relatív prím $b$-hez is (azaz egység $\mathbb{Z}_a$-ban és $\mathbb{Z}_b$-ben is). Így a redukált maradékosztályok között is bijekció áll fenn:
   $$\mathbb{Z}_{ab}^\times \cong \mathbb{Z}_a^\times \times \mathbb{Z}_b^\times \implies \varphi(ab) = |\mathbb{Z}_{ab}^\times| = |\mathbb{Z}_a^\times| \cdot |\mathbb{Z}_b^\times| = \varphi(a)\varphi(b).$$
3. *A kanonikus képlet:* Az 1. és 2. pontot összekapcsolva:
   $$\varphi(n) = \prod_{i=1}^k \varphi(p_i^{\alpha_i}) = \prod_{i=1}^k p_i^{\alpha_i}\left(1 - \frac{1}{p_i}\right) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right). \quad \blacksquare$$
:::

---

## 12. feladat

Keressük meg azt a pozitív egész $n$ számot, amelyre teljesül, hogy az osztóinak száma $d(n) = 6$, az osztóinak összege pedig $\sigma(n) = 28$.

**Megoldás.**

**A keresett pozitív egész szám: $n = 12$.**

**Részletes levezetés:**
Legyen $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ a keresett szám kanonikus prímfelbontása.
Először használjuk fel a $d(n) = (\alpha_1 + 1)\cdots(\alpha_k + 1) = 6$ feltételt!
Mivel minden $\alpha_i + 1 \ge 2$, a $6$ számot $2$-nél nem kisebb egész tényezők szorzatára csak kétféleképpen bonthatjuk fel: $6 = 6$ (egyetlen prímosztó, $\alpha_1 = 5$) vagy $6 = 3 \cdot 2$ (két különböző prímosztó, $\alpha_1 = 2$ és $\alpha_2 = 1$). Vizsgáljuk meg mindkét esetet!

### 1. eset: $n = p^5$ (ahol $p$ prímszám)
Ekkor az osztók összege:
$$\sigma(n) = \sigma(p^5) = 1 + p + p^2 + p^3 + p^4 + p^5.$$
Mivel a legkisebb prímszám a $p = 2$, és az összeg szigorúan monoton nő $p$-ben:
$$\sigma(p^5) \ge \sigma(2^5) = 1 + 2 + 4 + 8 + 16 + 32 = 63 > 28.$$
Tehát ebben az esetben nincs megoldás.

### 2. eset: $n = p^2 q$ (ahol $p$ és $q$ különböző prímszámok)
Mivel $\operatorname{lnko}(p^2, q) = 1$ és a $\sigma$ függvény multiplikatív:
$$\sigma(n) = \sigma(p^2) \cdot \sigma(q) = (1 + p + p^2)(1 + q) = 28.$$
Mivel $p \ge 2$ prímszám, az első tényezőre $1 + p + p^2 \ge 1 + 2 + 4 = 7$, és $(1 + p + p^2)$ osztója kell legyen a $28$-nak.
A $28$ pozitív osztói közül azok, amelyek $\ge 7$: a $7$, a $14$ és a $28$. Vizsgáljuk meg őket:
- **Ha $1 + p + p^2 = 7$:** Ekkor $p^2 + p - 6 = (p - 2)(p + 3) = 0$, amelynek egyetlen pozitív megoldása a **$p = 2$** prímszám!
  Ekkor a másik tényezőre:
  $$1 + q = \frac{28}{7} = 4 \implies \mathbf{q = 3}.$$
  Mivel $p = 2$ és $q = 3$ valóban különböző prímszámok, ez megoldást ad:
  $$\mathbf{n = p^2 q = 2^2 \cdot 3 = 12}.$$
- **Ha $1 + p + p^2 = 14$:** Ekkor $p(p + 1) = 13$, amelynek nincs egész megoldása ($3 \cdot 4 = 12 < 13 < 20 = 4 \cdot 5$).
- **Ha $1 + p + p^2 = 28$:** Ekkor $1 + q = 1 \implies q = 0$, ami nem prím (és $p(p+1) = 27$-nek sincs egész megoldása).

*Ellenőrzés:* $n = 12$ pozitív osztói $1, 2, 3, 4, 6, 12$: számuk $d(12) = 6$, összegük $\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = 28$. ✓

::: elmelet
**Elméleti háttér — miért érdemes mindig a $d(n)$ feltétellel kezdeni az ilyen egyenletrendszereket?**

Ha egy feladatban egyszerre szerepel $d(n)$ és $\sigma(n)$ (vagy $\varphi(n)$), mindig a **$d(n) = (\alpha_1 + 1)\cdots(\alpha_k + 1)$** egyenletből kell kiindulni!
*Miért?* Mert $d(n)$ kizárólag a prímfelbontás **kitevőitől** ($\alpha_1, \dots, \alpha_k$) és a prímosztók **számától** ($k$) függ, maguktól a $p_i$ prímszámoktól nem! Ezért egy konkrét $d(n) = M$ érték (az $M$ szám szorzattá bontásain keresztül) azonnal véges sok (legtöbbször 1–3 darab) lehetséges alakot enged meg $n$ kanonikus prímfelbontására. Ha már tudjuk az alakot (itt $p^5$ vagy $p^2 q$), a $\sigma(n)$ vagy $\varphi(n)$ multiplikatív szorzatképlete egyetlen konkrét diofantoszi szorzategyenletre redukálódik.
:::

---

## 13. feladat

Legyenek $f, g$ számelméleti függvények. Az $(f * g)(n) = \sum_{d \mid n} f(d)g(n/d)$ képlettel megadott számelméleti függvény az $f$ és $g$ Dirichlet-konvolúciója. Igazoljuk a következőket:

(1) $f * g = g * f$,

(2) $(f * g) * h = f * (g * h)$,

(3) Ha $f$ és $g$ multiplikatívak, akkor $f * g$ multiplikatív,

ahol $f, g, h$ tetszőleges számelméleti függvények.

**Megoldás.**

### (1) Kommutativitás: $f * g = g * f$
Tetszőleges $n \in \mathbb{N}^+$ pozitív egészre a definíció szerint:
$$(f * g)(n) = \sum_{d \mid n} f(d) g\left(\frac{n}{d}\right).$$
Vezessük be a $k = \frac{n}{d}$ új összegzési indexet! Amikor $d$ pontosan egyszer végigfut $n$ pozitív osztóin, a komplementer $k = \frac{n}{d}$ osztó is pontosan egyszer fut végig $n$ összes pozitív osztóján, és $d = \frac{n}{k}$. Így:
$$(f * g)(n) = \sum_{k \mid n} f\left(\frac{n}{k}\right) g(k) = \sum_{k \mid n} g(k) f\left(\frac{n}{k}\right) = (g * f)(n).$$
*(Szimmetrikus alakban: $(f * g)(n) = \sum_{ab = n} f(a)g(b) = \sum_{ba = n} g(b)f(a) = (g * f)(n)$.)*

---

### (2) Asszociativitás: $(f * g) * h = f * (g * h)$
Írjuk fel a konvolúciót a szimmetrikus $(u * v)(n) = \sum_{ab = n} u(a)v(b)$ alakban (ahol az összegzés az összes olyan $(a, b) \in (\mathbb{N}^+)^2$ rendezett párra történik, amelyre $ab = n$).
- A bal oldal értéke az $n$ helyen:
  $$\big((f * g) * h\big)(n) = \sum_{d c = n} (f * g)(d)\, h(c) = \sum_{d c = n} \left(\sum_{a b = d} f(a)g(b)\right) h(c) = \sum_{a b c = n} f(a)g(b)h(c),$$
  ahol az utolsó összeg az összes olyan $(a, b, c) \in (\mathbb{N}^+)^3$ rendezett számhármasra fut, amelyre $a b c = n$.
- A jobb oldal értéke az $n$ helyen:
  $$\big(f * (g * h)\big)(n) = \sum_{a m = n} f(a)\, (g * h)(m) = \sum_{a m = n} f(a) \left(\sum_{b c = m} g(b)h(c)\right) = \sum_{a b c = n} f(a)g(b)h(c).$$
Mivel mindkét oldal ugyanazzal a $\sum_{abc = n} f(a)g(b)h(c)$ hármas összeggel egyenlő minden $n \in \mathbb{N}^+$-ra, a Dirichlet-konvolúció asszociatív.

---

### (3) Multiplikativitás megőrzése: ha $f, g$ multiplikatív, akkor $f * g$ is multiplikatív
Tegyük fel, hogy $f$ és $g$ multiplikatívak.
1. **Az $n = 1$ helyen:**
   $$(f * g)(1) = \sum_{d \mid 1} f(d) g\left(\frac{1}{d}\right) = f(1)g(1) = 1 \cdot 1 = 1.$$
2. **Tetszőleges $\operatorname{lnko}(a, b) = 1$ relatív prím számpárra:**
   Mivel $\operatorname{lnko}(a, b) = 1$, az $ab$ szorzat bármely $d \mid ab$ pozitív osztója **egyértelműen** bomlik fel
   $$d = d_1 d_2 \qquad \text{alakban, ahol} \qquad d_1 \mid a \quad \text{és} \quad d_2 \mid b$$
   (konkrétan $d_1 = \operatorname{lnko}(d, a)$ és $d_2 = \operatorname{lnko}(d, b)$).
   Továbbá mivel $d_1 \mid a$, $\frac{a}{d_1} \mid a$ és $d_2 \mid b$, $\frac{b}{d_2} \mid b$, az $\operatorname{lnko}(a, b) = 1$ feltételből következik, hogy:
   $$\operatorname{lnko}(d_1, d_2) = 1 \qquad \text{és} \qquad \operatorname{lnko}\left(\frac{a}{d_1}, \frac{b}{d_2}\right) = 1.$$
   Így $f$ és $g$ multiplikativitását alkalmazhatjuk a $d = d_1 d_2$ és az $\frac{ab}{d} = \frac{a}{d_1} \cdot \frac{b}{d_2}$ szorzatokra:
   $$f(d) = f(d_1 d_2) = f(d_1)f(d_2) \qquad \text{és} \qquad g\left(\frac{ab}{d}\right) = g\left(\frac{a}{d_1}\cdot\frac{b}{d_2}\right) = g\left(\frac{a}{d_1}\right) g\left(\frac{b}{d_2}\right).$$
   Behelyettesítve ezt a konvolúciós összegbe, a $d \mid ab$ szerinti szummázás átalakul a $d_1 \mid a$ és $d_2 \mid b$ szerinti független kettős összeggé, amely két külön összeg szorzatára bontható szét:
   $$\begin{aligned}
   (f * g)(ab) &= \sum_{d \mid ab} f(d) g\left(\frac{ab}{d}\right) = \sum_{\substack{d_1 \mid a \\ d_2 \mid b}} f(d_1)f(d_2) g\left(\frac{a}{d_1}\right) g\left(\frac{b}{d_2}\right) \\
   &= \left(\sum_{d_1 \mid a} f(d_1) g\left(\frac{a}{d_1}\right)\right) \cdot \left(\sum_{d_2 \mid b} f(d_2) g\left(\frac{b}{d_2}\right)\right) \\
   &= (f * g)(a) \cdot (f * g)(b).
   \end{aligned}$$
Tehát $f * g$ valóban multiplikatív. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a relatív prím számok szorzatának osztófelbontási lemmája és az összegzési függvények tétele.**

**1. Lemma (Relatív prím számok szorzatának osztói):** *Ha $\operatorname{lnko}(a, b) = 1$, akkor a $\Phi(d_1, d_2) = d_1 d_2$ leképezés **bijekció** az $a$ pozitív osztói és a $b$ pozitív osztói Descartes-szorzata, $\{d_1 : d_1 \mid a\} \times \{d_2 : d_2 \mid b\}$, valamint az $ab$ pozitív osztóinak $\{d : d \mid ab\}$ halmaza között.*
*Bizonyítás:*
- Ha $d_1 \mid a$ és $d_2 \mid b$, akkor nyilván $d_1 d_2 \mid ab$.
- *Injektivitás és szürjektivitás:* Mivel $\operatorname{lnko}(a, b) = 1$, az $a$ és a $b$ számoknak nincsenek közös prímosztóik: $a = \prod_{i=1}^r p_i^{\alpha_i}$ és $b = \prod_{j=1}^s q_j^{\beta_j}$, ahol $\{p_1, \dots, p_r\} \cap \{q_1, \dots, q_s\} = \emptyset$. Így $ab = \prod_{i=1}^r p_i^{\alpha_i} \prod_{j=1}^s q_j^{\beta_j}$ kanonikus prímfelbontás! A számelmélet alaptétele szerint $ab$ bármely $d$ osztója egyértelműen írható fel $d = \left(\prod_{i=1}^r p_i^{\gamma_i}\right) \left(\prod_{j=1}^s q_j^{\delta_j}\right) = d_1 d_2$ alakban ($0 \le \gamma_i \le \alpha_i,\ 0 \le \delta_j \le \beta_j$), ahol az első tényező $d_1 \mid a$, a második $d_2 \mid b$. $\blacksquare$

**2. Fontos következmény (Összegzési függvény multiplikativitása):**
Mivel a konstans $\mathbf{1}(n) = 1$ függvény multiplikatív, bármely multiplikatív $f$ függvényre az $F(n) = \sum_{d \mid n} f(d) = (f * \mathbf{1})(n)$ **összegzési függvény is multiplikatív**!
- Mivel $\mathbf{1}$ multiplikatív $\implies d = \mathbf{1} * \mathbf{1}$ azonnal multiplikatív!
- Mivel $I(n) = n$ multiplikatív $\implies \sigma = I * \mathbf{1}$ azonnal multiplikatív!
*(Vigyázat: két teljesen multiplikatív függvény Dirichlet-konvolúciója általában **nem** teljesen multiplikatív! Például $\mathbf{1}$ teljesen multiplikatív, de $d = \mathbf{1} * \mathbf{1}$-re $d(2 \cdot 2) = d(4) = 3 \neq d(2)d(2) = 2 \cdot 2 = 4$.)*
:::

---

## 14. feladat

Írjuk fel a Möbius-féle megfordítási formulát a Dirichlet-konvolúció segítségével.

**Megoldás.**

A klasszikus Möbius-féle megfordítási formula így szól: tetszőleges $f, g$ számelméleti függvényekre
$$g(n) = \sum_{d \mid n} f(d) \quad (\forall n \in \mathbb{N}^+) \quad \Longleftrightarrow \quad f(n) = \sum_{d \mid n} \mu(d) g\left(\frac{n}{d}\right) \quad (\forall n \in \mathbb{N}^+).$$

**Felírás és bizonyítás a Dirichlet-konvolúció nyelvére lefordítva:**
1. A bal oldali $\sum_{d \mid n} f(d) = \sum_{d \mid n} f(d)\cdot \mathbf{1}(n/d)$ összeg pontosan az $f$ és a konstans $\mathbf{1}$ függvény Dirichlet-konvolúciója:
   $$g = f * \mathbf{1}.$$
2. A jobb oldali $\sum_{d \mid n} \mu(d) g(n/d)$ összeg pontosan a $\mu$ és a $g$ függvény Dirichlet-konvolúciója:
   $$f = \mu * g = g * \mu.$$
3. A 6. feladat (1) részében bebizonyítottuk, hogy $\sum_{d \mid n} \mu(d) = \varepsilon(n)$, ami a konvolúció nyelvén azt jelenti, hogy a $\mathbf{1}$ és a $\mu$ függvények **egymás inverzei** a Dirichlet-gyűrűben:
   $$\mathbf{1} * \mu = \mu * \mathbf{1} = \varepsilon.$$
4. Ebből az ekvivalencia egyetlen soros gyűrűelméleti szorzással adódik:
   - Ha $g = f * \mathbf{1}$, akkor mindkét oldalt $\mu$-vel konvolválva (a 13. feladatbeli asszociativitást használva):
     $$g * \mu = (f * \mathbf{1}) * \mu = f * (\mathbf{1} * \mu) = f * \varepsilon = f.$$
   - Megfordítva, ha $f = g * \mu$, akkor mindkét oldalt $\mathbf{1}$-gyel konvolválva:
     $$f * \mathbf{1} = (g * \mu) * \mathbf{1} = g * (\mu * \mathbf{1}) = g * \varepsilon = g.$$

A Möbius-féle megfordítási formula tehát a Dirichlet-konvolúcióval felírva:
$$\mathbf{g = f * \mathbf{1} \iff f = g * \mu \quad (= \mu * g)}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — a Möbius-inverzió klasszikus (szummacserés) bizonyítása és következménye a multiplikativitásra.**

**1. Klasszikus bizonyítás kettős összeg átrendezésével:**
Tegyük fel, hogy $g(n) = \sum_{c \mid n} f(c)$ minden $n \ge 1$-re. Helyettesítsük be ezt a $\sum_{d \mid n} \mu(d) g(n/d)$ összegbe:
$$\sum_{d \mid n} \mu(d) g\left(\frac{n}{d}\right) = \sum_{d \mid n} \mu(d) \left(\sum_{c \mid \frac{n}{d}} f(c)\right).$$
Vegyük észre, hogy a $d \mid n$ és $c \mid \frac{n}{d}$ feltételek pontosan azt jelentik, hogy $c d \mid n$, ami ekvivalens azzal, hogy $c \mid n$ és $d \mid \frac{n}{c}$! Cseréljük fel a két szummázás sorrendjét (először $c \mid n$ szerint, majd azon belül $d \mid \frac{n}{c}$ szerint összegezve):
$$= \sum_{c \mid n} f(c) \left(\sum_{d \mid \frac{n}{c}} \mu(d)\right) = \sum_{c \mid n} f(c)\, \varepsilon\left(\frac{n}{c}\right).$$
Mivel $\varepsilon(n/c) = 1$ csak $n/c = 1 \iff c = n$ esetén, minden más $c < n$ osztóra pedig $0$, az egész összegből egyetlen tag marad: $f(n) \cdot 1 = f(n)$. $\blacksquare$

**2. Fontos következmény:** *Ha $g = f * \mathbf{1}$ (azaz $g(n) = \sum_{d \mid n} f(d)$), akkor $g$ **pontosan akkor** multiplikatív, ha $f$ multiplikatív!*
*Bizonyítás:* Ha $f$ multiplikatív, akkor $g = f * \mathbf{1}$ két multiplikatív függvény konvolúciójaként multiplikatív (13/3. feladat). Megfordítva: ha $g$ multiplikatív, akkor a Möbius-inverzió szerint $f = g * \mu$, és mivel $\mu$ is multiplikatív, $f$ is két multiplikatív függvény konvolúciója, tehát $f$ is multiplikatív! $\blacksquare$
:::

---

## 15. feladat

Igazoljuk, hogy tetszőleges $n$ pozitív egész számra $\varphi(n) = n \sum_{d \mid n} \frac{\mu(d)}{d}$ teljesül.

**Megoldás.**

**1. bizonyítás (a Gauss-féle $\sum_{d \mid n} \varphi(d) = n$ tételből és a Möbius-inverzióból):**
1. Gauss klasszikus tétele szerint bármely $n \in \mathbb{N}^+$ pozitív egész szám pozitív osztóinak $\varphi$-értékeit összeadva magát az $n$ számot kapjuk:
   $$\sum_{d \mid n} \varphi(d) = n \qquad (\forall n \in \mathbb{N}^+).$$
2. A Dirichlet-konvolúció jelölésével ez az azonosság:
   $$\varphi * \mathbf{1} = I,$$
   ahol $I(n) = n$ az identitásfüggvény.
3. Alkalmazzuk erre a 14. feladatban felírt Möbius-féle megfordítási formulát ($g = f * \mathbf{1} \iff f = \mu * g$, itt $f = \varphi$ és $g = I$):
   $$\varphi = \mu * I.$$
4. Írjuk ki a $(\mu * I)(n)$ konvolúciót a definíció szerint ($I(n/d) = n/d$):
   $$\varphi(n) = (\mu * I)(n) = \sum_{d \mid n} \mu(d)\, I\left(\frac{n}{d}\right) = \sum_{d \mid n} \mu(d) \frac{n}{d} = \mathbf{n \sum_{d \mid n} \frac{\mu(d)}{d}}. \quad \blacksquare$$

**2. bizonyítás (az Euler-féle $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$ szorzatképlet kibontásával):**
Legyenek $p_1, p_2, \dots, p_k$ az $n$ különböző prímosztói. A 11. feladat elméleti hátterében bizonyított képlet szerint:
$$\varphi(n) = n \left(1 - \frac{1}{p_1}\right)\left(1 - \frac{1}{p_2}\right)\cdots\left(1 - \frac{1}{p_k}\right).$$
Ha a jobb oldalon elvégezzük a zárójelek beszorzását, akkor a $2^k$ darab tag pontosan az $n$ négyzetmentes $d = p_{i_1} \cdots p_{i_j}$ osztóinak felel meg, mégpedig $(-1)^j \frac{1}{p_{i_1}\cdots p_{i_j}} = \frac{\mu(d)}{d}$ alakban! Mivel a nem négyzetmentes $d \mid n$ osztókra $\mu(d) = 0$, az összeg kiterjeszthető $n$ összes pozitív osztójára:
$$\varphi(n) = n \sum_{d \mid n} \frac{\mu(d)}{d}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — Gauss tételének ($\sum_{d \mid n} \varphi(d) = n$) két klasszikus bizonyítása.**

A 15. feladat első megoldása a híres **Gauss-tételre** ($\sum_{d \mid n} \varphi(d) = n$) támaszkodott. Íme a tétel két elegáns, egymástól független bizonyítása:

**1. bizonyítás (az $\{1, 2, \dots, n\}$ halmaz osztályozásával a legnagyobb közös osztó szerint):**
Osszuk szét az $S = \{1, 2, \dots, n\}$ halmaz $n$ darab elemét csoportokba aszerint, hogy mennyi az $n$-nel vett legnagyobb közös osztójuk! Minden $k \in \{1, \dots, n\}$ elemre $g = \operatorname{lnko}(k, n)$ egy pozitív osztója $n$-nek ($g \mid n$).
Rögzítsünk egy $g \mid n$ osztót, és számoljuk meg, hány olyan $k \in \{1, \dots, n\}$ szám van, amelyre $\operatorname{lnko}(k, n) = g$!
- Mivel $g \mid k$, a $k$ szám $k = g \cdot a$ alakú, ahol $1 \le a \le \frac{n}{g}$.
- Az alapvető $\operatorname{lnko}$-tulajdonság szerint:
  $$\operatorname{lnko}(g \cdot a,\ n) = g \iff \operatorname{lnko}\left(a,\ \frac{n}{g}\right) = 1.$$
- Az olyan $1 \le a \le \frac{n}{g}$ egészek száma, amelyek relatív prímek $\frac{n}{g}$-hez, a $\varphi$ függvény definíciója szerint pontosan **$\varphi\left(\frac{n}{g}\right)$**!
Mivel minden $k \in \{1, \dots, n\}$ szám pontosan egy $g \mid n$ csoportba tartozik, a csoportok elemszámainak összege $n$:
$$n = \sum_{g \mid n} \varphi\left(\frac{n}{g}\right) = \sum_{d \mid n} \varphi(d) \qquad \left(d = \frac{n}{g} \text{ helyettesítéssel}\right). \quad \blacksquare$$

**2. bizonyítás (a multiplikativitás és teleszkopikus összeg segítségével):**
Mivel $\varphi$ és $\mathbf{1}$ multiplikatívak, a $F(n) = (\varphi * \mathbf{1})(n) = \sum_{d \mid n} \varphi(d)$ függvény is multiplikatív! Elég tehát ellenőrizni, hogy $F(n)$ és az $I(n) = n$ multiplikatív függvény megegyezik minden $p^\alpha$ ($\alpha \ge 1$) prímhatványon.
A $p^\alpha$ osztói $1, p, p^2, \dots, p^\alpha$, így a $\varphi(p^j) = p^j - p^{j-1}$ ($j \ge 1$) képletet beírva egy **teleszkopikus összeget** kapunk:
$$F(p^\alpha) = \varphi(1) + \varphi(p) + \varphi(p^2) + \dots + \varphi(p^\alpha) = 1 + (p - 1) + (p^2 - p) + \dots + (p^\alpha - p^{\alpha-1}) = p^\alpha = I(p^\alpha).$$
Mivel a két multiplikatív függvény minden prímhatványon megegyezik, minden $n \in \mathbb{N}^+$-ra $\sum_{d \mid n} \varphi(d) = n$. $\blacksquare$
:::

---

## 16. feladat

Bizonyítsuk az alábbi összefüggést:
$$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = 1.$$

**Megoldás.**

**1. bizonyítás (Dirichlet-konvolúcióval):**
1. A bal oldalon álló összeg a $\mu$ Möbius-függvény és a $d$ osztószám-függvény Dirichlet-konvolúciója az $n$ helyen:
   $$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = (\mu * d)(n).$$
2. Az osztószám-függvény definíciója szerint $d(m) = \sum_{c \mid m} 1 = (\mathbf{1} * \mathbf{1})(m)$, azaz:
   $$d = \mathbf{1} * \mathbf{1}.$$
3. Helyettesítsük ezt be, majd használjuk a Dirichlet-konvolúció asszociativitását (13/2. feladat), a $\mu * \mathbf{1} = \varepsilon$ azonosságot (6/1. feladat) és az $\varepsilon$ egységelem-tulajdonságát ($\varepsilon * f = f$):
   $$\mu * d = \mu * (\mathbf{1} * \mathbf{1}) = (\mu * \mathbf{1}) * \mathbf{1} = \varepsilon * \mathbf{1} = \mathbf{1}.$$
4. Mivel a konstans $\mathbf{1}$ függvény értéke minden $n \in \mathbb{N}^+$ helyen $1$:
   $$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = (\mu * d)(n) = \mathbf{1}(n) = \mathbf{1}. \quad \blacksquare$$

**2. bizonyítás (a Möbius-inverzió közvetlen alkalmazásával):**
Alkalmazzuk a Möbius-féle megfordítási formulát ($g(n) = \sum_{t \mid n} f(t) \iff f(n) = \sum_{t \mid n} \mu(t) g(n/t)$) az $f(n) = \mathbf{1}(n) = 1$ konstans függvényre! Ekkor $g(n) = \sum_{t \mid n} 1 = d(n)$, így a megfordított formula közvetlenül kiadja:
$$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = f(n) = 1. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — a nevezetes számelméleti függvények konvolúciós szótára.**

A Dirichlet-gyűrű $(\mathcal{A}, +, *)$ legfontosabb előnye, hogy a bonyolult osztóösszegeket egyszerű algebrai szorzásokká alakítja. Minden összefüggés a három alaprelációból ($\mu * \mathbf{1} = \varepsilon$, $d = \mathbf{1} * \mathbf{1}$, $\sigma = I * \mathbf{1}$, $\varphi * \mathbf{1} = I$) olvasható le:

| Konvolúciós alak | Kifejtett összegképlet ($\forall n \ge 1$) | Honnan jön? |
|:--:|:--:|:--|
| $\mu * \mathbf{1} = \varepsilon$ | $\sum_{d \mid n} \mu(d) = \lfloor 1/n \rfloor$ | 6. feladat (1) ($\mu$ és $\mathbf{1}$ egymás inverzei) |
| $\mathbf{1} * \mathbf{1} = d$ | $\sum_{d \mid n} 1 = d(n)$ | $d(n)$ definíciója |
| $\mu * d = \mathbf{1}$ | $\sum_{d \mid n} \mu(d) d(n/d) = 1$ | 16. feladat: $\mu * (\mathbf{1} * \mathbf{1}) = (\mu * \mathbf{1}) * \mathbf{1} = \mathbf{1}$ |
| $I * \mathbf{1} = \sigma$ | $\sum_{d \mid n} d = \sigma(n)$ | $\sigma(n)$ definíciója |
| $\mu * \sigma = I$ | $\sum_{d \mid n} \mu(d) \sigma(n/d) = n$ | 19. feladat: $\mu * (I * \mathbf{1}) = (\mu * \mathbf{1}) * I = I$ |
| $\varphi * \mathbf{1} = I$ | $\sum_{d \mid n} \varphi(d) = n$ | Gauss tétele (15. feladat) |
| $\mu * I = \varphi$ | $\sum_{d \mid n} \mu(d) \frac{n}{d} = \varphi(n)$ | 15. feladat: $(\varphi * \mathbf{1}) * \mu = \varphi$ |
| $\varphi * d = \sigma$ | $\sum_{d \mid n} \varphi(d) d(n/d) = \sigma(n)$ | $\varphi * (\mathbf{1} * \mathbf{1}) = (\varphi * \mathbf{1}) * \mathbf{1} = I * \mathbf{1} = \sigma$ |
| $\varphi * \sigma = I * (I * \mathbf{1})? \text{ Nem: } \varphi * \sigma = I * I$ | $\sum_{d \mid n} \varphi(d) \sigma(n/d) = n \cdot d(n)$ | $\varphi * (I * \mathbf{1}) = (\varphi * \mathbf{1}) * I = I * I = n d(n)$! |
:::

---

## 17. feladat

Bizonyítsuk be, hogy ha $n$ egy tökéletes szám, akkor az osztóinak reciprokösszege pontosan 2, azaz $\sum_{d \mid n} \frac{1}{d} = 2$.

**Megoldás.**

**Bizonyítás:**
1. **A tökéletes szám definíciója:**
   Egy $n \in \mathbb{N}^+$ pozitív egész számot **tökéletes számnak** nevezünk, ha az önmagánál kisebb pozitív osztóinak összege megegyezik magával a számmal ($\sum_{d \mid n, d < n} d = n$).
   Hozzáadva mindkét oldalhoz magát az $n$ osztót, ez pontosan azt jelenti, hogy $n$ összes pozitív osztójának összege $2n$:
   $$\sigma(n) = \sum_{d \mid n} d = 2n.$$

2. **Az osztók reciprokösszegének átalakítása (közös nevezőre hozással):**
   Írjuk fel az $n$ pozitív osztóinak reciprokösszegét, és bővítsünk minden $\frac{1}{d}$ törtet $\frac{n}{d}$-vel, hogy a közös nevező $n$ legyen (hiszen $d \mid n$ miatt $d' = \frac{n}{d}$ az $n$-nek a $d$-hez tartozó komplementer egész osztója!):
   $$\sum_{d \mid n} \frac{1}{d} = \sum_{d \mid n} \frac{n/d}{n} = \frac{1}{n} \sum_{d \mid n} \frac{n}{d}.$$
   Amikor $d$ végigfut $n$ összes pozitív osztóján, a komplementer $d' = \frac{n}{d}$ hányados is pontosan egyszer fut végig $n$ összes pozitív osztóján (fordított sorrendben), ezért:
   $$\sum_{d \mid n} \frac{n}{d} = \sum_{d' \mid n} d' = \sigma(n).$$

3. **A tökéletesség behelyettesítése:**
   $$\sum_{d \mid n} \frac{1}{d} = \frac{\sigma(n)}{n} = \frac{2n}{n} = \mathbf{2}. \quad \blacksquare$$

*(Konkrét példa a két legkisebb tökéletes számra: $n = 6$-ra $\frac{1}{1} + \frac{1}{2} + \frac{1}{3} + \frac{1}{6} = \frac{6+3+2+1}{6} = \frac{12}{6} = 2$; $n = 28$-ra $\frac{1}{1} + \frac{1}{2} + \frac{1}{4} + \frac{1}{7} + \frac{1}{14} + \frac{1}{28} = \frac{56}{28} = 2$.)*

::: elmelet
**Elméleti háttér és bizonyítás — a páros tökéletes számok Euklidész–Euler-féle karakterizációs tétele.**

**Tétel (Euklidész–Euler-tétel):** *Egy **páros** $n \in \mathbb{N}^+$ pozitív egész szám **pontosan akkor** tökéletes szám, ha felírható*
$$n = 2^{p-1}(2^p - 1)$$
*alakban, ahol $2^p - 1$ prímszám (ún. **Mersenne-prím**, amihez szükséges, hogy maga $p$ is prímszám legyen).*

**Teljes bizonyítás:**
1. **Euklidész iránya ($\impliedby$):** Tegyük fel, hogy $M_p = 2^p - 1$ prímszám, és $n = 2^{p-1}(2^p - 1)$. Mivel $2^p - 1$ páratlan prím, $\operatorname{lnko}(2^{p-1}, 2^p - 1) = 1$. A $\sigma$ függvény multiplikativitása miatt:
   $$\sigma(n) = \sigma(2^{p-1}) \cdot \sigma(M_p) = (2^p - 1) \cdot (M_p + 1) = (2^p - 1) \cdot 2^p = 2 \cdot \big(2^{p-1}(2^p - 1)\big) = 2n,$$
   tehát $n$ valóban tökéletes szám!
2. **Euler iránya ($\implies$):** Tegyük fel, hogy $n$ páros tökéletes szám. Emeljük ki $n$-ből a $2$ legmagasabb hatványát:
   $$n = 2^{k-1} m, \qquad \text{ahol } k \ge 2 \text{ (mert } n \text{ páros) és } m \text{ páratlan pozitív egész}.$$
   Mivel $\operatorname{lnko}(2^{k-1}, m) = 1$, a $\sigma$ multiplikativitása és a tökéletesség ($\sigma(n) = 2n = 2^k m$) miatt:
   $$\sigma(n) = \sigma(2^{k-1}) \sigma(m) = (2^k - 1)\sigma(m) = 2^k m.$$
   Mivel $\operatorname{lnko}(2^k - 1, 2^k) = 1$, a $(2^k - 1)$ tényezőnek osztania kell a jobb oldalon álló $m$ számot! Legyen $m = (2^k - 1) c$, ahol $c \in \mathbb{N}^+$. Ezt visszahelyettesítve és $(2^k - 1)$-gyel leosztva:
   $$\sigma(m) = 2^k c = (2^k - 1)c + c = m + c.$$
   Nézzük meg ezt a $\sigma(m) = m + c$ egyenlőséget! Tudjuk, hogy $m = (2^k - 1)c$ osztható $m$-mel és $c$-vel is (és mivel $k \ge 2$, $2^k - 1 \ge 3 > 1$, így $c < m$ két **különböző** pozitív osztója $m$-nek!).
   Ha $c > 1$ lenne, akkor $m$-nek legalább három különböző pozitív osztója lenne: $1, c, m$, így $\sigma(m) \ge m + c + 1 > m + c$ lenne, ami ellentmondás!
   Tehát szükségszerűen **$c = 1$**, amiből $m = 2^k - 1$ és $\sigma(m) = m + 1$, vagyis $m = 2^k - 1$ egyetlen osztói az $1$ és önmaga, tehát **$2^k - 1$ Mersenne-prím**, és $n = 2^{k-1}(2^k - 1)$! $\blacksquare$
*(Nyitott kérdés: Létezik-e egyáltalán **páratlan** tökéletes szám? Ez a számelmélet legrégebbi megoldatlan problémája; ma már tudjuk, hogy ha létezik, nagyobbnak kell lennie $10^{1500}$-nál és legalább $101$ prímtényezővel kell rendelkeznie.)*
:::

---

## 18. feladat

Mutassuk meg, hogy egyetlen $p$ prímszám, illetve $p^k$ prímhatvány sem lehet tökéletes szám ($k \ge 1$).

**Megoldás.**

Legyen $n = p^k$, ahol $p \ge 2$ prímszám és $k \ge 1$ pozitív egész (a $k = 1$ eset magában foglalja a prímszámokat is).
Azt kell belátnunk, hogy $\sigma(p^k) \neq 2p^k$ (pontosabban megmutatjuk, hogy minden $p$ prímre és $k \ge 1$-re szigorúan **$\sigma(p^k) < 2p^k$**, azaz minden prímhatvány hiányos szám!).

**1. bizonyítás (a valódi osztók összegének becslésével):**
A $p^k$ prímhatvány önmagánál kisebb pozitív osztói $1, p, p^2, \dots, p^{k-1}$. Ezek összege a mértani sorozat összegképletével:
$$\sigma(p^k) - p^k = 1 + p + p^2 + \dots + p^{k-1} = \frac{p^k - 1}{p - 1}.$$
Mivel $p$ prímszám, $p \ge 2$, tehát a nevezőre $p - 1 \ge 1$. Ezért:
$$\sigma(p^k) - p^k = \frac{p^k - 1}{p - 1} \le \frac{p^k - 1}{1} = p^k - 1 < p^k.$$
Mindkét oldalhoz $p^k$-t hozzáadva:
$$\sigma(p^k) \le 2p^k - 1 < 2p^k.$$
Mivel $\sigma(p^k)$ mindig szigorúan kisebb $2p^k$-nál (még a legkisebb $p = 2$ prímre is $1$-gyel kisebb: $\sigma(2^k) = 2^{k+1} - 1 = 2 \cdot 2^k - 1$), egyetlen $p^k$ prímhatvány sem lehet tökéletes szám! $\blacksquare$

**2. bizonyítás (algebrai egyenletrendezéssel):**
Ha $\sigma(p^k) = \frac{p^{k+1} - 1}{p - 1} = 2p^k$ teljesülne, akkor $(p - 1)$-gyel beszorozva és átrendezve:
$$p^{k+1} - 1 = 2p^{k+1} - 2p^k \iff 2p^k - p^{k+1} = 1 \iff p^k(2 - p) = 1.$$
Mivel $p \ge 2$ prímszám, $p = 2$-re a bal oldal $0 \neq 1$, $p \ge 3$-ra pedig $2 - p \le -1 < 0$, így a bal oldal negatív, a jobb oldal $+1$, ami lehetetlen. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az osztók reciprokösszegének ($\sigma(n)/n$) korlátja végtelen mértani sorral.**

A 17. feladatban láttuk, hogy egy $n$ szám pontosan akkor tökéletes, ha $\frac{\sigma(n)}{n} = \sum_{d \mid n} \frac{1}{d} = 2$.
Nézzük meg, mennyi lehet egy $n = p^k$ prímhatvány osztóinak reciprokösszege! A $p^k$ osztói $1, p, p^2, \dots, p^k$, így a reciprokösszeg egy véges mértani összeg, amely szigorúan kisebb a végtelen mértani sor összegénél:
$$\frac{\sigma(p^k)}{p^k} = 1 + \frac{1}{p} + \frac{1}{p^2} + \dots + \frac{1}{p^k} < \sum_{j=0}^\infty \left(\frac{1}{p}\right)^j = \frac{1}{1 - \frac{1}{p}} = \frac{p}{p - 1}.$$
- Ha $p = 2$, akkor $\frac{\sigma(2^k)}{2^k} < \frac{2}{2 - 1} = 2$.
- Ha $p \ge 3$ páratlan prím, akkor $\frac{\sigma(p^k)}{p^k} < \frac{3}{3 - 1} = 1{,}5 < 2$. (Sőt, még két különböző páratlan prím hatványainak szorzatára, $n = p^a q^b$-re is: ha $3 \le p < q$, akkor $\frac{\sigma(p^a q^b)}{p^a q^b} < \frac{3}{2} \cdot \frac{5}{4} = \frac{15}{8} = 1{,}875 < 2$, ami azonnal bizonyítja, hogy egy páratlan tökéletes számnak nem lehet $1$ vagy $2$ különböző prímosztója sem, hanem legalább $3$ különböző prímosztója kell legyen!)
:::

---

## 19. feladat

Számítsuk ki a következő összeget:
$$\sum_{d \mid n} \mu(d)\sigma\left(\frac{n}{d}\right).$$

**Megoldás.**

**Az összeg értéke minden $n \in \mathbb{N}^+$ pozitív egészre: $n$.**

**1. bizonyítás (Dirichlet-konvolúcióval):**
1. A keresett összeg a $\mu$ Möbius-függvény és a $\sigma$ osztóösszeg-függvény Dirichlet-konvolúciója az $n$ helyen:
   $$\sum_{d \mid n} \mu(d)\sigma\left(\frac{n}{d}\right) = (\mu * \sigma)(n).$$
2. A $\sigma(m) = \sum_{c \mid m} c = (I * \mathbf{1})(m)$ definíció alapján $\sigma = I * \mathbf{1}$, ahol $I(m) = m$ az identitásfüggvény.
3. A Dirichlet-konvolúció kommutativitását, asszociativitását és a $\mu * \mathbf{1} = \varepsilon$ azonosságot felhasználva:
   $$\mu * \sigma = \mu * (I * \mathbf{1}) = (\mu * \mathbf{1}) * I = \varepsilon * I = I.$$
4. Ezért minden $n \in \mathbb{N}^+$ esetén:
   $$\sum_{d \mid n} \mu(d)\sigma\left(\frac{n}{d}\right) = (\mu * \sigma)(n) = I(n) = \mathbf{n}. \quad \blacksquare$$

**2. bizonyítás (multiplikativitással prímhatványokon):**
Mivel $\mu$ és $\sigma$ is multiplikatív, a $h = \mu * \sigma$ konvolúciójuk is multiplikatív (13/3. feladat). Számítsuk ki $h$ értékét egy tetszőleges $p^\alpha$ ($\alpha \ge 1$) prímhatványon! Mivel $\mu(p^j) = 0$ minden $j \ge 2$-re, az összegben csak a $d = 1$ ($\mu(1) = 1$) és a $d = p$ ($\mu(p) = -1$) osztók maradnak:
$$h(p^\alpha) = \mu(1)\sigma(p^\alpha) + \mu(p)\sigma(p^{\alpha-1}) = (1 + p + \dots + p^{\alpha-1} + p^\alpha) - (1 + p + \dots + p^{\alpha-1}) = p^\alpha.$$
Mivel $h(p^\alpha) = p^\alpha$ minden prímhatványra, a multiplikativitás miatt bármely $n = \prod p_i^{\alpha_i}$ számra $h(n) = \prod h(p_i^{\alpha_i}) = \prod p_i^{\alpha_i} = \mathbf{n}$. $\blacksquare$

::: elmelet
**Elméleti háttér — általánosítás az osztók $k$-adik hatványösszegére ($\sigma_k(n)$).**

Definiáljuk bármely $\alpha \in \mathbb{C}$ kitevőre az $I_\alpha(n) = n^\alpha$ teljesen multiplikatív hatványfüggvényt, valamint a $\sigma_\alpha(n) = \sum_{d \mid n} d^\alpha$ általánosított osztóösszeg-függvényt ($\alpha = 0$-ra $\sigma_0 = d$, $\alpha = 1$-re $\sigma_1 = \sigma$).
Mivel $\sigma_\alpha = I_\alpha * \mathbf{1}$, a Möbius-féle megfordítási formula azonnal megadja a 16. ($\alpha = 0$) és a 19. ($\alpha = 1$) feladat közös általánosítását:
$$\mu * \sigma_\alpha = I_\alpha \qquad \Longleftrightarrow \qquad \sum_{d \mid n} \mu(d) \sigma_\alpha\left(\frac{n}{d}\right) = n^\alpha \qquad (\forall n \in \mathbb{N}^+,\ \forall \alpha \in \mathbb{C}).$$
:::

---

## 20. feladat

Legyen az $f(x)$ függvény értelmezve minden $x \in [0, 1]$ racionális számra, és definiáljuk a következőket:
$$F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right) \quad \text{és} \quad F_1(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n f\left(\frac{k}{n}\right).$$

(1) Mutassuk meg, hogy $F_1 = \mu * F$.

(2) Bizonyítsuk be, hogy
$$\mu(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \left(\cos \frac{2\pi k}{n} + i \sin \frac{2\pi k}{n}\right).$$

**Megoldás.**

### (1) Az $F_1 = \mu * F$ összefüggés bizonyítása

Vizsgáljuk meg az $F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right)$ összegben szereplő $\frac{1}{n}, \frac{2}{n}, \dots, \frac{n}{n}$ törteket!
Minden egyes $k \in \{1, 2, \dots, n\}$ számlálóhoz tekintsük a $d = \operatorname{lnko}(k, n)$ legnagyobb közös osztót (amely osztója $n$-nek: $d \mid n$), és **egyszerűsítsük a $\frac{k}{n}$ törtet $d$-vel** tovább már nem egyszerűsíthető alakra:
$$k = d \cdot j, \qquad n = d \cdot m \quad \left(\text{ahol } m = \frac{n}{d}\right) \qquad \Longrightarrow \qquad \frac{k}{n} = \frac{j}{m},$$
és az egyszerűsített törtben a számláló és a nevező már relatív prím:
$$1 \le j \le m = \frac{n}{d} \qquad \text{és} \qquad \operatorname{lnko}(j, m) = \operatorname{lnko}\left(j, \frac{n}{d}\right) = 1.$$
Megfordítva: bármely $m \mid n$ osztóhoz (ahol $d = n/m$) és bármely olyan $1 \le j \le m$ egészhez, amelyre $\operatorname{lnko}(j, m) = 1$, a $k = d \cdot j$ számlálóval képzett $\frac{k}{n} = \frac{j}{m}$ tört pontosan egyszer szerepel a $\frac{1}{n}, \frac{2}{n}, \dots, \frac{n}{n}$ törtek között!
Csoportosítsuk tehát az $F(n)$ összeg $n$ darab tagját az egyszerűsítés utáni $m = \frac{n}{d}$ nevező (illetve a $d = \operatorname{lnko}(k, n)$ egyszerűsítő tényező) szerint:
$$F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right) = \sum_{d \mid n} \left(\sum_{\substack{j=1 \\ (j, n/d) = 1}}^{n/d} f\left(\frac{j}{n/d}\right)\right).$$
Vegyük észre, hogy a zárójelben álló belső összeg az $F_1$ függvény definíciója szerint pontosan $F_1\left(\frac{n}{d}\right)$! Így:
$$F(n) = \sum_{d \mid n} F_1\left(\frac{n}{d}\right) = \sum_{m \mid n} F_1(m) = (F_1 * \mathbf{1})(n).$$
Mivel $F = F_1 * \mathbf{1}$, a 14. feladatban bizonyított Möbius-féle megfordítási formula alapján:
$$\mathbf{F_1 = F * \mu = \mu * F}. \quad \blacksquare$$

---

### (2) A $\mu(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \left(\cos \frac{2\pi k}{n} + i \sin \frac{2\pi k}{n}\right)$ azonosság bizonyítása

Alkalmazzuk az (1) részben bizonyított általános tételt az Euler-formulával felírt
$$f(x) = e^{2\pi i x} = \cos(2\pi x) + i \sin(2\pi x)$$
függvényre!
1. **Számítsuk ki először az $F(n)$ függvényt:**
   $$F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right) = \sum_{k=1}^n e^{2\pi i k / n} = \sum_{k=1}^n \omega_n^k, \qquad \text{ahol } \omega_n = e^{2\pi i / n}.$$
   Ez az összes $n$-edik komplex egységgyök összege:
   - **Ha $n = 1$:** $F(1) = e^{2\pi i \cdot 1} = \cos(2\pi) + i\sin(2\pi) = 1$.
   - **Ha $n > 1$:** Ekkor $\omega_n = e^{2\pi i / n} \neq 1$, viszont $\omega_n^n = e^{2\pi i} = 1$. Így a mértani sorozat összegképlete szerint:
     $$F(n) = \sum_{k=1}^n \omega_n^k = \omega_n \cdot \frac{\omega_n^n - 1}{\omega_n - 1} = \omega_n \cdot \frac{1 - 1}{\omega_n - 1} = 0.$$
   Tehát az $F$ függvény nem más, mint a Dirichlet-konvolúció $\varepsilon$ egységeleme:
   $$F(n) = \begin{cases} 1, & \text{ha } n = 1, \\ 0, & \text{ha } n > 1 \end{cases} \quad \Longleftrightarrow \quad F = \varepsilon.$$

2. **Alkalmazzuk az (1) rész $F_1 = \mu * F$ képletét:**
   Mivel $F = \varepsilon$ a konvolúció egységeleme, ezért:
   $$F_1 = \mu * F = \mu * \varepsilon = \mu.$$
   Beírva $F_1(n)$ definícióját:
   $$\mu(n) = F_1(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \left(\cos \frac{2\pi k}{n} + i \sin \frac{2\pi k}{n}\right). \quad \blacksquare$$
   *(Mivel a bal oldalon álló $\mu(n)$ valós szám, a jobb oldal valós és képzetes részét különvéve azt is megkaptuk, hogy $\mu(n) = \sum_{(k,n)=1} \cos\frac{2\pi k}{n}$ és $\sum_{(k,n)=1} \sin\frac{2\pi k}{n} = 0$!)*

::: elmelet
**Elméleti háttér és bizonyítás — a 20. feladat (1) részének további nevezetes alkalmazásai és a primitív egységgyökök.**

A 20. feladat (1) részében bizonyított $F(n) = \sum_{d \mid n} F_1(d) \iff F_1 = \mu * F$ tétel az $f(x)$ függvény különböző megválasztásaival egy csapásra bebizonyítja a számelmélet számos híres tételét:
1. **1. választás: $f(x) = 1$ (konstans $1$ függvény).**
   Ekkor $F(n) = \sum_{k=1}^n 1 = n = I(n)$, míg $F_1(n) = \sum_{(k,n)=1} 1 = \varphi(n)$! Az (1) pont így azonnal kiadja a **Gauss-tételt** ($I = \varphi * \mathbf{1}$) és a **15. feladatot** ($\varphi = \mu * I$)!
2. **2. választás: $f(x) = x$ (az $n$-hez relatív prím számok összege!).**
   Ekkor $F(n) = \sum_{k=1}^n \frac{k}{n} = \frac{n(n+1)}{2n} = \frac{n + 1}{2} = \frac{1}{2}\big(I(n) + \mathbf{1}(n)\big)$.
   Az (1) pont szerint a relatív prím törtek összege:
   $$F_1(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \frac{k}{n} = (\mu * F)(n) = \frac{1}{2}\big((\mu * I)(n) + (\mu * \mathbf{1})(n)\big) = \frac{1}{2}\big(\varphi(n) + \varepsilon(n)\big).$$
   Beszorozva $n$-nel, megkapjuk az $1 \le k \le n$, $\operatorname{lnko}(k, n) = 1$ számok összegének híres képletét minden $n > 1$-re:
   $$\sum_{\substack{k=1 \\ (k, n)=1}}^n k = \frac{n \varphi(n)}{2} \qquad (n > 1).$$
3. **3. választás: $f(x) = e^{2\pi i m x}$ (Ramanujan-összegek és primitív egységgyökök).**
   Az $e^{2\pi i k / n}$ ($\operatorname{lnko}(k, n) = 1$) komplex számok pontosan a **primitív $n$-edik egységgyökök** (az $n$-edik körosztási polinom, $\Phi_n(x)$ gyökei). A 20/2. feladat tehát azt mondja ki, hogy **a primitív $n$-edik egységgyökök összege $\mu(n)$**!
:::

---

## 21. feladat

Legyen $F, G \colon (0, \infty) \to \mathbb{R}$, és legyen $\alpha$ egy teljesen multiplikatív függvény. Mutassuk meg, hogy
$$G(x) = \sum_{n \le x} \alpha(n) F\left(\frac{x}{n}\right) \quad \text{minden } x \in (0, \infty) \text{ esetén}$$
akkor és csak akkor teljesül, ha
$$F(x) = \sum_{n \le x} \mu(n)\alpha(n) G\left(\frac{x}{n}\right) \quad \text{minden } x \in (0, \infty) \text{ esetén}.$$

**Megoldás.**

*(Megjegyzés: Az $n \le x$ összegzés mindenhol az $1 \le n \le x$ pozitív egész számokra fut; ha $0 < x < 1$, akkor az összeg üres, értéke $0$. Továbbá mivel $\alpha$ teljesen multiplikatív, definíció szerint $\alpha(1) = 1$, és minden $n, m \in \mathbb{N}^+$ pozitív egészre — nemcsak relatív prímekre! — fennáll $\alpha(nm) = \alpha(n)\alpha(m)$.)*

### 1. irány ($\implies$):
Tegyük fel, hogy minden $x > 0$ valós számra $G(x) = \sum_{m \le x} \alpha(m) F\left(\frac{x}{m}\right)$.
Írjuk fel ezt az összefüggést az $x$ helyett az $\frac{x}{n}$ argumentumra ($1 \le n \le x$):
$$G\left(\frac{x}{n}\right) = \sum_{m \le x/n} \alpha(m) F\left(\frac{x/n}{m}\right) = \sum_{m \le x/n} \alpha(m) F\left(\frac{x}{nm}\right).$$
Helyettesítsük be ezt a $G\left(\frac{x}{n}\right)$ kifejezést a bizonyítandó második egyenlőség jobb oldalába:
$$S(x) = \sum_{n \le x} \mu(n)\alpha(n) G\left(\frac{x}{n}\right) = \sum_{n \le x} \mu(n)\alpha(n) \left(\sum_{m \le x/n} \alpha(m) F\left(\frac{x}{nm}\right)\right).$$
1. **A teljes multiplikativitás felhasználása:**
   Vigük be az $\alpha(n)$ tényezőt a belső szummába! Mivel $\alpha$ **teljesen multiplikatív**, bármely $n, m \in \mathbb{N}^+$ párra (akkor is, ha nem relatív prímek!) igaz, hogy:
   $$\alpha(n)\alpha(m) = \alpha(nm).$$
2. **Az összegzés átindexelése a $k = nm$ szorzat szerint:**
   A kettős összegben az $(n, m) \in (\mathbb{N}^+)^2$ számpárokra a feltétel: $n \le x$ és $m \le \frac{x}{n}$, ami pontosan ekvivalens azzal, hogy a szorzatukra $1 \le nm \le x$.
   Csoportosítsuk a párokat a $k = nm$ szorzat értéke szerint ($1 \le k \le x$)! Egy rögzített $k \le x$ pozitív egészre az $nm = k$ egyenlőséget kielégítő $(n, m)$ pozitív egész párok pontosan úgy állnak elő, hogy $n$ végigfut $k$ összes pozitív osztóján ($n \mid k$), és $m = \frac{k}{n}$. Így:
   $$S(x) = \sum_{k \le x} \sum_{n \mid k} \mu(n) \alpha(k) F\left(\frac{x}{k}\right) = \sum_{k \le x} \alpha(k) F\left(\frac{x}{k}\right) \left(\sum_{n \mid k} \mu(n)\right).$$
3. **A $\sum_{n \mid k} \mu(n) = \varepsilon(k)$ azonosság alkalmazása:**
   A 6. feladat (1) része szerint a belső $\sum_{n \mid k} \mu(n)$ összeg értéke $k = 1$ esetén $1$, minden $k > 1$ esetén pedig $0$!
   Ezért a $k$ szerinti összegben minden $k \ge 2$ tag kiesik, és egyedül a $k = 1$ tag marad meg:
   $$S(x) = \alpha(1) F\left(\frac{x}{1}\right) \cdot 1 = 1 \cdot F(x) \cdot 1 = F(x).$$
   Ezzel az ($\implies$) irányt bebizonyítottuk.

---

### 2. irány ($\impliedby$):
Tegyük fel most, hogy minden $x > 0$-ra $F(x) = \sum_{m \le x} \mu(m)\alpha(m) G\left(\frac{x}{m}\right)$.
Helyettesítsük be $F\left(\frac{x}{n}\right)$ kifejezését az első egyenlőség jobb oldalába, majd pontosan az előzővel azonos módon használjuk fel az $\alpha(n)\alpha(m) = \alpha(nm)$ teljes multiplikativitást és a $k = nm \le x$ átindexelést:
$$\begin{aligned}
\sum_{n \le x} \alpha(n) F\left(\frac{x}{n}\right) &= \sum_{n \le x} \alpha(n) \left(\sum_{m \le x/n} \mu(m)\alpha(m) G\left(\frac{x}{nm}\right)\right) \\
&= \sum_{k \le x} \alpha(k) G\left(\frac{x}{k}\right) \left(\sum_{m \mid k} \mu(m)\right) \\
&= \sum_{k \le x} \alpha(k) G\left(\frac{x}{k}\right) \varepsilon(k) = \alpha(1) G\left(\frac{x}{1}\right) \cdot 1 = G(x).
\end{aligned}$$
Ezzel az ekvivalencia mindkét irányát bebizonyítottuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a $\star$-művelet és a teljesen multiplikatív függvénnyel való szorzás a Dirichlet-gyűrűben.**

A 21. feladat hátterében két gyönyörű algebrai törvényszerűség áll:

**1. Lemma (Pontonkénti szorzás teljesen multiplikatív függvénnyel):** *Ha $\alpha$ **teljesen multiplikatív** függvény, akkor a Dirichlet-gyűrűben az $\alpha$-val való pontonkénti szorzás ($\alpha f(n) = \alpha(n)f(n)$) széttartó a Dirichlet-konvolúcióra nézve (gyűrűendomorfizmus):*
$$\alpha(f * g) = (\alpha f) * (\alpha g) \qquad (\forall f, g \in \mathcal{A}).$$
*Speciálisan az $\alpha = \alpha \cdot \mathbf{1}$ függvény Dirichlet-konvolúciós inverze éppen a $\mu \alpha$ függvény:*
$$\alpha * (\mu \alpha) = (\alpha \mathbf{1}) * (\alpha \mu) = \alpha(\mathbf{1} * \mu) = \alpha \varepsilon = \varepsilon!$$
*Bizonyítás:* $\big((\alpha f) * (\alpha g)\big)(n) = \sum_{ab=n} \alpha(a)f(a)\alpha(b)g(b) = \sum_{ab=n} \alpha(ab)f(a)g(b) = \alpha(n)(f * g)(n)$. (Vigyázat: ehhez elengedhetetlen, hogy $\alpha$ *teljesen* multiplikatív legyen, mert az $ab = n$ felbontásban $a$ és $b$ nem feltétlenül relatív prímek!) $\blacksquare$

**2. Tétel (A számelméleti függvények $\star$-hatása a valós függvények terén):**
Definiáljuk bármely $f \in \mathcal{A}$ számelméleti függvény és $F \colon (0, \infty) \to \mathbb{C}$ valós változójú függvény között az $(f \star F)(x) = \sum_{n \le x} f(n) F(x/n)$ műveletet.
Ekkor bármely $f, g \in \mathcal{A}$ és $F \colon (0, \infty) \to \mathbb{C}$ esetén érvényes a vegyes asszociativitás:
$$f \star (g \star F) = (f * g) \star F \qquad \text{és} \qquad (\varepsilon \star F)(x) = F(x).$$
*Bizonyítás:* $\big(f \star (g \star F)\big)(x) = \sum_{n \le x} f(n) \sum_{m \le x/n} g(m) F\left(\frac{x}{nm}\right) = \sum_{k \le x} \left(\sum_{nm = k} f(n)g(m)\right) F\left(\frac{x}{k}\right) = \big((f * g) \star F\big)(x)$.
Ezzel a jelöléssel a 21. feladat állítása egyetlen sor: mivel $\alpha * (\mu\alpha) = \varepsilon$, azért:
$$G = \alpha \star F \iff (\mu\alpha) \star G = (\mu\alpha) \star (\alpha \star F) = \big((\mu\alpha) * \alpha\big) \star F = \varepsilon \star F = F! \quad \blacksquare$$
:::

# Algebra és számelmélet – 12. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Elem rendje:** Ha $\operatorname{lnko}(a, m) = 1$, az $a$ egész szám modulo $m$ vett **rendje** ($o_m(a)$) a legkisebb olyan $t \ge 1$ pozitív egész, amelyre $a^t \equiv 1 \pmod m$. Alaptulajdonságok: $a^u \equiv 1 \pmod m \iff o_m(a) \mid u$, így az Euler–Fermat-tétel ($a^{\varphi(m)} \equiv 1 \pmod m$) miatt mindig $o_m(a) \mid \varphi(m)$.
- **Primitív gyök:** Egy $g$ egész szám **primitív gyök** modulo $m$, ha $\operatorname{lnko}(g, m) = 1$ és $o_m(g) = \varphi(m)$. Ha $g$ primitív gyök modulo $m$, akkor a $g^0, g^1, \dots, g^{\varphi(m)-1}$ hatványok redukált maradékrendszert alkotnak modulo $m$ (azaz $\mathbb{Z}_m^\times$ ciklikus csoport), és összesen $\varphi(\varphi(m))$ darab inkongruens primitív gyök létezik modulo $m$. Primitív gyök pontosan az $m = 1, 2, 4, p^\alpha, 2p^\alpha$ modulusokra létezik ($p > 2$ páratlan prím, $\alpha \ge 1$).
- **Diszkrét logaritmus (index):** Ha $g$ primitív gyök modulo $m$ (speciálisan $m = p$ prím), és $\operatorname{lnko}(a, m) = 1$, akkor az $a$ elem $g$ alapú **indexe** ($\operatorname{ind}_g a$) az egyetlen olyan $0 \le k \le \varphi(m) - 1$ egész, amelyre $g^k \equiv a \pmod m$. Számolási szabályok modulo $\varphi(m)$:
  $$\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g a + \operatorname{ind}_g b \pmod{\varphi(m)}, \qquad \operatorname{ind}_g(a^k) \equiv k \cdot \operatorname{ind}_g a \pmod{\varphi(m)}.$$
- **Binom kongruenciák:** Ha $p$ prím, $k \ge 1$ és $p \nmid a$, akkor az $x^k \equiv a \pmod p$ kongruencia pontosan akkor oldható meg, ha:
  $$a^{\frac{p-1}{e}} \equiv 1 \pmod p, \qquad \text{ahol} \qquad e = \operatorname{lnko}(k, p - 1).$$
  Megoldhatóság esetén a kongruenciának pontosan $e$ darab inkongruens megoldása van modulo $p$.
- **Legendre-szimbólum és Euler-kritérium:** Ha $p > 2$ páratlan prím, akkor
  $$\left(\frac{a}{p}\right) = \begin{cases} +1, & \text{ha } p \nmid a \text{ és } a \text{ kvadratikus maradék modulo } p \text{ ($\exists x : x^2 \equiv a \pmod p$)}, \\ -1, & \text{ha } p \nmid a \text{ és } a \text{ kvadratikus nemmaradék modulo } p, \\ 0, & \text{ha } p \mid a. \end{cases}$$
  Teljesül az **Euler-féle kritérium**: $\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod p$, valamint a teljes multiplikativitás: $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$.
- **Kvadratikus reciprocitási tétel (Gauss):** Ha $p, q$ különböző páratlan prímek:
  $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}, \qquad \left(\frac{2}{p}\right) = (-1)^{\frac{p^2-1}{8}}, \qquad \left(\frac{p}{q}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{q-1}{2}} \left(\frac{q}{p}\right).$$
- **Jacobi-szimbólum:** Páratlan $P = p_1^{\alpha_1}\cdots p_k^{\alpha_k} > 1$ pozitív egész és $a \in \mathbb{Z}$ esetén $\left(\frac{a}{P}\right) = \prod_{i=1}^k \left(\frac{a}{p_i}\right)^{\alpha_i}$. Ha $\operatorname{lnko}(a, P) = 1$, a Jacobi-szimbólumra ugyanazok a redukciós, multiplikativitási, kiegészítési ($\left(\frac{-1}{P}\right)$, $\left(\frac{2}{P}\right)$) és reciprocitási ($\left(\frac{P}{Q}\right)$) képletek érvényesek, mint a Legendre-szimbólumra.

---

## 1. feladat

Határozzuk meg az alábbi elemrendeket: $o_{11}(3)$, $o_{13}(2)$, $o_{19}(3)$, $o_{32}(3)$, $o_{25}(3)$, $o_{100}(7)$.

**Megoldás.**

A rend alaptétele szerint minden $\operatorname{lnko}(a, m) = 1$ esetben $o_m(a) \mid \varphi(m)$, ezért nem kell minden kitevőt végigpróbálni: elegendő $\varphi(m)$ pozitív osztóit vizsgálni! Speciálisan: $o_m(a) = \varphi(m)$ (azaz $a$ primitív gyök) pontosan akkor teljesül, ha $\varphi(m)$ egyetlen $q$ prímosztójára sem áll fenn $a^{\varphi(m)/q} \equiv 1 \pmod m$.

1. **$o_{11}(3)$ meghatározása:**
   - Mivel $11$ prím, $\varphi(11) = 10 = 2 \cdot 5$. A lehetséges rendek ($10$ pozitív osztói): $1, 2, 5, 10$.
   - Számoljuk ki a hatványokat ezekre a kitevőkre modulo $11$:
     $$3^1 = 3 \not\equiv 1 \pmod{11}, \qquad 3^2 = 9 \equiv -2 \not\equiv 1 \pmod{11},$$
     $$3^5 = (3^2)^2 \cdot 3 \equiv (-2)^2 \cdot 3 = 12 \equiv 1 \pmod{11}.$$
   - A legkisebb pozitív kitevő, amelyre $1$-et kapunk, az $5$, tehát:
     $$\mathbf{o_{11}(3) = 5}.$$

2. **$o_{13}(2)$ meghatározása:**
   - Mivel $13$ prím, $\varphi(13) = 12 = 2^2 \cdot 3$. A lehetséges rendek: $1, 2, 3, 4, 6, 12$.
   - A $12$ maximális valódi osztói $12/2 = 6$ és $12/3 = 4$ (minden valódi osztó osztja a $4$-et vagy a $6$-ot!). Számoljuk ki a $2$ hatványait:
     $$2^2 = 4, \qquad 2^3 = 8, \qquad 2^4 = 16 \equiv 3 \not\equiv 1 \pmod{13},$$
     $$2^6 = (2^3)^2 = 64 = 5 \cdot 13 - 1 \equiv -1 \not\equiv 1 \pmod{13}.$$
   - Mivel sem $2^4 \equiv 1$, sem $2^6 \equiv 1$ nem teljesül, a rend nem oszthatja sem a $4$-et, sem a $6$-ot, így egyetlen valódi osztója sem lehet a $12$-nek! Tehát:
     $$\mathbf{o_{13}(2) = 12} \qquad (\text{a } 2 \text{ primitív gyök modulo } 13).$$

3. **$o_{19}(3)$ meghatározása:**
   - Mivel $19$ prím, $\varphi(19) = 18 = 2 \cdot 3^2$. A $18$ maximális valódi osztói $18/2 = 9$ és $18/3 = 6$.
   - Számoljuk ki a $3^3$, $3^6$ és $3^9$ hatványokat modulo $19$:
     $$3^3 = 27 \equiv 8 \pmod{19},$$
     $$3^6 = (3^3)^2 \equiv 8^2 = 64 = 3 \cdot 19 + 7 \equiv 7 \not\equiv 1 \pmod{19},$$
     $$3^9 = 3^6 \cdot 3^3 \equiv 7 \cdot 8 = 56 = 3 \cdot 19 - 1 \equiv -1 \not\equiv 1 \pmod{19}.$$
   - Mivel $3^6 \not\equiv 1$ és $3^9 \not\equiv 1 \pmod{19}$, a rend nem lehet a $18$ valódi osztója, tehát:
     $$\mathbf{o_{19}(3) = 18} \qquad (\text{a } 3 \text{ primitív gyök modulo } 19).$$

4. **$o_{32}(3)$ meghatározása:**
   - $\varphi(32) = \varphi(2^5) = 2^5 - 2^4 = 16 = 2^4$. A $16$ pozitív osztói a $2$ hatványai: $1, 2, 4, 8, 16$.
   - Sorozatos négyzetre emeléssel számoljuk ki a $3^{2^k} \bmod 32$ hatványokat:
     $$3^1 = 3 \not\equiv 1, \qquad 3^2 = 9 \not\equiv 1, \qquad 3^4 = 9^2 = 81 = 2 \cdot 32 + 17 \equiv 17 \not\equiv 1 \pmod{32},$$
     $$3^8 = (3^4)^2 \equiv 17^2 = (16 + 1)^2 = 256 + 32 + 1 = 9 \cdot 32 + 1 \equiv 1 \pmod{32}.$$
   - Tehát:
     $$\mathbf{o_{32}(3) = 8}.$$
   *(Megjegyzés: Modulo $2^\alpha$ ($\alpha \ge 3$) nem létezik primitív gyök, minden páratlan szám rendje legfeljebb $2^{\alpha-2} = \frac{\varphi(2^\alpha)}{2}$; $m = 32$-re a maximális elérhető rend $8$, amit a $3$ el is ér.)*

5. **$o_{25}(3)$ meghatározása:**
   - $\varphi(25) = \varphi(5^2) = 25 - 5 = 20 = 2^2 \cdot 5$. A $20$ maximális valódi osztói $20/2 = 10$ és $20/5 = 4$.
   - Számoljuk ki a $3^4$ és $3^{10}$ hatványokat modulo $25$:
     $$3^2 = 9, \qquad 3^4 = 81 = 3 \cdot 25 + 6 \equiv 6 \not\equiv 1 \pmod{25},$$
     $$3^{10} = (3^4)^2 \cdot 3^2 \equiv 6^2 \cdot 9 = 36 \cdot 9 \equiv 11 \cdot 9 = 99 = 4 \cdot 25 - 1 \equiv -1 \not\equiv 1 \pmod{25}.$$
   - Mivel sem $3^4$, sem $3^{10}$ nem kongruens $1$-gyel modulo $25$, a rend csak a $20$ lehet:
     $$\mathbf{o_{25}(3) = 20} \qquad (\text{a } 3 \text{ primitív gyök modulo } 25).$$

6. **$o_{100}(7)$ meghatározása:**
   - $\varphi(100) = \varphi(2^2 \cdot 5^2) = 2 \cdot 20 = 40$. Számoljuk ki a $7$ első néhány hatványát modulo $100$:
     $$7^1 = 7, \qquad 7^2 = 49, \qquad 7^3 = 343 \equiv 43 \pmod{100},$$
     $$7^4 = (7^2)^2 = 49^2 = (50 - 1)^2 = 2500 - 100 + 1 = 2401 \equiv 1 \pmod{100}.$$
   - Tehát:
     $$\mathbf{o_{100}(7) = 4}.$$

::: elmelet
**Elméleti háttér és bizonyítás — a rend alaptétele, a maximális valódi osztók tesztje és a $2^\alpha$ ($\alpha \ge 3$) modulusok.**

**1. Tétel (A rend alaptulajdonsága):** *Legyen $\operatorname{lnko}(a, m) = 1$, és jelölje $t = o_m(a)$ az $a$ modulo $m$ vett rendjét. Ekkor egy $u \ge 0$ egész számra:*
$$a^u \equiv 1 \pmod m \quad \Longleftrightarrow \quad o_m(a) \mid u.$$
*Speciálisan, mivel az Euler–Fermat-tétel szerint $a^{\varphi(m)} \equiv 1 \pmod m$, mindig teljesül, hogy **$o_m(a) \mid \varphi(m)$**!*

**Bizonyítás:**
- **($\impliedby$):** Ha $t = o_m(a) \mid u$, akkor $u = t \cdot q$ valamely $q \ge 0$ egészre, így $a^u = (a^t)^q \equiv 1^q = 1 \pmod m$.
- **($\implies$):** Tegyük fel, hogy $a^u \equiv 1 \pmod m$. Osszuk el $u$-t maradékosan $t = o_m(a)$-val:
  $$u = t \cdot q + r, \qquad \text{ahol} \qquad 0 \le r < t.$$
  Ekkor:
  $$1 \equiv a^u = a^{tq + r} = (a^t)^q \cdot a^r \equiv 1^q \cdot a^r = a^r \pmod m.$$
  Ha $r > 0$ lenne, akkor $r$ egy olyan pozitív egész lenne, amely szigorúan kisebb $t = o_m(a)$-nál ($1 \le r < t$) és mégis $a^r \equiv 1 \pmod m$, ami **ellentmond** annak, hogy $t$ a *legkisebb* ilyen pozitív kitevő!
  Tehát szükségszerűen $r = 0$, vagyis $t = o_m(a) \mid u$. $\blacksquare$

**2. Tétel (Maximális valódi osztók tesztje primitív gyökhöz):** *Egy $\operatorname{lnko}(g, m) = 1$ elem pontosan akkor primitív gyök modulo $m$ ($o_m(g) = \varphi(m)$), ha $\varphi(m)$ minden $q$ prímosztójára:*
$$g^{\varphi(m)/q} \not\equiv 1 \pmod m.$$
*Bizonyítás:* Ha $o_m(g) = d < \varphi(m)$ valódi osztója lenne $\varphi(m)$-nek, akkor az $\frac{\varphi(m)}{d} > 1$ hányadosnak lenne legalább egy $q$ prímosztója, így $d \mid \frac{\varphi(m)}{q}$ teljesülne, amiből az 1. Tétel szerint $g^{\varphi(m)/q} \equiv 1 \pmod m$ következne. Ha tehát egyik $\frac{\varphi(m)}{q}$ maximális valódi osztóra sem kapunk $1$-et, akkor $o_m(g)$ nem lehet valódi osztó, így $o_m(g) = \varphi(m)$. $\blacksquare$

**3. Tétel (Miért nincs primitív gyök modulo $2^\alpha$, ha $\alpha \ge 3$?):** *Minden $a$ páratlan egész számra és minden $\alpha \ge 3$ egészre:*
$$a^{2^{\alpha-2}} = a^{\frac{\varphi(2^\alpha)}{2}} \equiv 1 \pmod{2^\alpha}, \qquad \text{tehát } o_{2^\alpha}(a) \le 2^{\alpha-2} < 2^{\alpha-1} = \varphi(2^\alpha).$$
*Bizonyítás ($\alpha \ge 3$ szerinti teljes indukcióval):*
- *Alapeset ($\alpha = 3$, azaz $\bmod\ 8$):* Minden $a = 2k + 1$ páratlan szám négyzetére $a^2 = 4k(k+1) + 1 \equiv 1 \pmod 8$, mert $k(k+1)$ páros, tehát $a^{2^{3-2}} = a^2 \equiv 1 \pmod 8$.
- *Indukciós lépés ($\alpha \to \alpha + 1$):* Tegyük fel, hogy $a^{2^{\alpha-2}} \equiv 1 \pmod{2^\alpha}$, vagyis $a^{2^{\alpha-2}} = 1 + c \cdot 2^\alpha$ valamely $c \in \mathbb{Z}$-re. Emeljük mindkét oldalt négyzetre:
  $$a^{2^{\alpha-1}} = \left(a^{2^{\alpha-2}}\right)^2 = \left(1 + c \cdot 2^\alpha\right)^2 = 1 + c \cdot 2^{\alpha+1} + c^2 \cdot 2^{2\alpha} \equiv 1 \pmod{2^{\alpha+1}},$$
  mivel $\alpha \ge 3 \implies 2\alpha \ge \alpha + 3 > \alpha + 1$. $\blacksquare$
:::

---

## 2. feladat

Adjunk meg olyan egész számot, ami egyszerre primitív gyök modulo $10$ és modulo $13$ is.

**Megoldás.**

**Egy megfelelő szám például: $x = 7$** *(általánosan pedig minden olyan $x$ egész szám, amelyre $x \equiv 7, 13, 17, 33, 37, 63, 77 \text{ vagy } 83 \pmod{130}$).*

**Részletes levezetés:**
Határozzuk meg külön-külön az összes primitív gyököt modulo $10$, illetve modulo $13$:

1. **Primitív gyökök modulo $10$:**
   $\varphi(10) = \varphi(2 \cdot 5) = 4$. A $10$-hez relatív prím maradékok: $\{1, 3, 7, 9\}$ (és összesen $\varphi(\varphi(10)) = \varphi(4) = 2$ darab primitív gyök van modulo $10$):
   - $1^1 \equiv 1 \implies o_{10}(1) = 1 \neq 4$.
   - $9 \equiv -1 \pmod{10},\ 9^2 \equiv 1 \implies o_{10}(9) = 2 \neq 4$.
   - $3^2 = 9 \not\equiv 1 \pmod{10} \implies o_{10}(3) = 4$.
   - $7 \equiv -3 \pmod{10},\ 7^2 = 49 \equiv 9 \not\equiv 1 \pmod{10} \implies o_{10}(7) = 4$.
   Tehát a modulo $10$ primitív gyökök: **$3$ és $7 \pmod{10}$**.

2. **Primitív gyökök modulo $13$:**
   $\varphi(13) = 12$, így összesen $\varphi(\varphi(13)) = \varphi(12) = 4$ darab primitív gyök van modulo $13$.
   Az 1. feladatban már beláttuk, hogy **$g = 2$ primitív gyök modulo $13$** ($o_{13}(2) = 12$).
   Az összes primitív gyököt megkapjuk a $g^k = 2^k \bmod 13$ hatványokként, ahol $\operatorname{lnko}(k, 12) = 1$, azaz $k \in \{1, 5, 7, 11\}$:
   - $k = 1$: $2^1 \equiv \mathbf{2} \pmod{13}$,
   - $k = 5$: $2^5 = 32 = 2 \cdot 13 + 6 \equiv \mathbf{6} \pmod{13}$,
   - $k = 7$: $2^7 = 128 = 10 \cdot 13 - 2 \equiv \mathbf{11} \pmod{13}$,
   - $k = 11$: $2^{11} \equiv 2^{-1} \equiv \mathbf{7} \pmod{13}$ (mivel $2 \cdot 7 = 14 \equiv 1 \pmod{13}$).
   Tehát a modulo $13$ primitív gyökök: **$2, 6, 7, 11 \pmod{13}$**.

3. **Közös primitív gyök kiválasztása:**
   Összevetve a modulo $10$ primitív gyökök $\{3, 7\}$ és a modulo $13$ primitív gyökök $\{2, 6, 7, 11\}$ alapmaradékait, azonnal szembetűnik, hogy a **$7$** mindkét halmazban szerepel!
   Tehát **$x = 7$** egyszerre primitív gyök modulo $10$ és modulo $13$.

*(Megjegyzés: Mivel $\operatorname{lnko}(10, 13) = 1$, a kínai maradéktétel szerint a $\begin{cases} x \equiv a \pmod{10} & (a \in \{3, 7\}) \\ x \equiv b \pmod{13} & (b \in \{2, 6, 7, 11\}) \end{cases}$ kongruenciarendszernek mind a $2 \times 4 = 8$ darab $(a, b)$ párra létezik egyértelmű megoldása modulo $130$, és ezek adják az összes közös primitív gyököt.)*

::: elmelet
**Elméleti háttér és bizonyítás — hatvány rendje ($o_m(a^k)$) és a primitív gyökök száma ($\varphi(\varphi(m))$).**

**1. Tétel (Hatvány rendjének képlete):** *Legyen $\operatorname{lnko}(a, m) = 1$, és jelölje $t = o_m(a)$ az $a$ elem rendjét modulo $m$. Ekkor bármely $k \ge 1$ egész kitevőre az $a^k$ hatvány rendje:*
$$o_m(a^k) = \frac{t}{\operatorname{lnko}(t, k)} = \frac{o_m(a)}{\operatorname{lnko}(o_m(a), k)}.$$

**Bizonyítás:**
Jelölje $d = \operatorname{lnko}(t, k)$, és írjuk fel $t = d \cdot t_1$, $k = d \cdot k_1$, ahol $\operatorname{lnko}(t_1, k_1) = 1$. Azt kell belátnunk, hogy $o_m(a^k) = t_1 = \frac{t}{d}$, vagyis a legkisebb olyan $u \ge 1$ pozitív egész, amelyre $(a^k)^u \equiv 1 \pmod m$, éppen $u = t_1$.
Az 1. feladat elméleti hátterében bizonyított alaptétel szerint:
$$(a^k)^u = a^{k u} \equiv 1 \pmod m \iff t \mid k u \iff d \cdot t_1 \mid d \cdot k_1 u \iff t_1 \mid k_1 u.$$
Mivel $\operatorname{lnko}(t_1, k_1) = 1$, az euklideszi lemma szerint:
$$t_1 \mid k_1 u \iff t_1 \mid u.$$
A legkisebb olyan $u \ge 1$ pozitív egész pedig, amely osztható $t_1$-gyel, nyilván maga az $u = t_1 = \frac{t}{\operatorname{lnko}(t, k)}$ szám! $\blacksquare$

**2. Következmény (Az összes primitív gyök előállítása és száma):**
*Ha létezik egy $g$ primitív gyök modulo $m$ ($o_m(g) = \varphi(m)$), akkor:*
1. *A $g^0, g^1, g^2, \dots, g^{\varphi(m)-1}$ hatványok páronként inkongruensek, és kiadják az összes redukált maradékosztályt modulo $m$.*
2. *Egy $a \equiv g^k \pmod m$ ($0 \le k \le \varphi(m) - 1$) elem rendje $o_m(g^k) = \frac{\varphi(m)}{\operatorname{lnko}(\varphi(m), k)}$, így $g^k$ **pontosan akkor** primitív gyök modulo $m$, ha:*
   $$\operatorname{lnko}(k, \varphi(m)) = 1.$$
3. *Következésképpen modulo $m$ **pontosan $\varphi(\varphi(m))$ darab** inkongruens primitív gyök létezik!* $\blacksquare$
:::

---

## 3. feladat

Keressünk primitív gyököt $\bmod\ 19$, készítsünk indextáblázatot, majd oldjuk meg a $7x^{11} \equiv 5 \pmod{19}$ és az $5 \cdot 7^x \equiv 11 \pmod{19}$ *(házi feladat, határidő: dec. 8.)* kongruenciákat.

**Megoldás.**

### 1. Primitív gyök keresése modulo $19$
Mivel $19$ prím, $\varphi(19) = 18 = 2 \cdot 3^2$. A $18$ prímosztói $2$ és $3$, így a maximális valódi osztók $18/2 = 9$ és $18/3 = 6$.
Vizsgáljuk a legkisebb jelöltet, a $g = 2$ számot:
$$2^3 = 8, \qquad 2^6 = (2^3)^2 = 64 = 3 \cdot 19 + 7 \equiv 7 \not\equiv 1 \pmod{19},$$
$$2^9 = 2^6 \cdot 2^3 \equiv 7 \cdot 8 = 56 = 3 \cdot 19 - 1 \equiv -1 \not\equiv 1 \pmod{19}.$$
Mivel $2^6 \not\equiv 1 \pmod{19}$ és $2^9 \not\equiv 1 \pmod{19}$, azért $o_{19}(2) = 18$, tehát **$g = 2$ primitív gyök modulo $19$**. *(Megjegyzés: az 1. feladatban láttuk, hogy a $g = 3$ is primitív gyök modulo $19$; az alábbiakban a szokásos legkisebb $g = 2$ primitív gyökkel készítjük el az indextáblázatot.)*

---

### 2. Hatvány- és indextáblázat ($g = 2$ alapra, $\bmod\ 19$)
Számítsuk ki sorban a $2^j \bmod 19$ hatványokat $j = 0, 1, \dots, 17$-re (minden lépésben $2$-vel szorozva az előző maradékot, és $19$-et levonva, ha $\ge 19$; ráadásul $2^9 \equiv -1 \pmod{19}$ miatt a $j = 9, \dots, 17$ sor elemei egyszerűen az első sor elemeinek $19 - a$ ellentettjei!):

| $j$ (kitevő / index) | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
|---|---|---|---|---|---|---|---|---|---|
| $a \equiv 2^j \bmod 19$ | $1$ | $2$ | $4$ | $8$ | $16$ | $13$ | $7$ | $14$ | $9$ |

| $j$ (kitevő / index) | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ |
|---|---|---|---|---|---|---|---|---|---|
| $a \equiv 2^j \bmod 19$ | $18$ | $17$ | $15$ | $11$ | $3$ | $6$ | $12$ | $5$ | $10$ |

Rendezzük át a táblázatot az $a \in \{1, 2, \dots, 18\}$ maradékok szerinti növekvő sorrendbe, így megkapjuk a **$2$-es alapú indextáblázatot** ($\operatorname{ind}_2 a = j \iff 2^j \equiv a \pmod{19}$):

| $a$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ |
|---|---|---|---|---|---|---|---|---|---|
| $\operatorname{ind}_2 a$ | $0$ | $1$ | $13$ | $2$ | $16$ | $14$ | $6$ | $3$ | $8$ |

| $a$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ |
|---|---|---|---|---|---|---|---|---|---|
| $\operatorname{ind}_2 a$ | $17$ | $12$ | $15$ | $5$ | $7$ | $11$ | $4$ | $10$ | $9$ |

---

### 3. Az első kongruencia megoldása: $7x^{11} \equiv 5 \pmod{19}$
1. Mivel $x \equiv 0 \pmod{19}$ nem megoldás ($0 \not\equiv 5$), biztosan $\operatorname{lnko}(x, 19) = 1$, így vehetjük mindkét oldal $2$-es alapú diszkrét logaritmusát (indexét). **Vigázat:** az indexekre vonatkozó kongruencia modulusa **nem $19$, hanem $\varphi(19) = 18$**!
   $$\operatorname{ind}_2\big(7x^{11}\big) \equiv \operatorname{ind}_2 5 \pmod{18}$$
   $$\Longleftrightarrow \quad \operatorname{ind}_2 7 + 11 \cdot \operatorname{ind}_2 x \equiv \operatorname{ind}_2 5 \pmod{18}.$$
2. Helyettesítsük be az indextáblázatból kiolvasott $\operatorname{ind}_2 7 = 6$ és $\operatorname{ind}_2 5 = 16$ értékeket:
   $$6 + 11 \cdot \operatorname{ind}_2 x \equiv 16 \pmod{18} \implies 11 \cdot \operatorname{ind}_2 x \equiv 10 \pmod{18}.$$
3. Oldjuk meg ezt a lineáris kongruenciát $\operatorname{ind}_2 x$-re! Mivel $\operatorname{lnko}(11, 18) = 1$, pontosan egy megoldás van modulo $18$. A $11$ inverze modulo $18$ az $5$ (mivel $11 \cdot 5 = 55 = 3 \cdot 18 + 1 \equiv 1 \pmod{18}$), így mindkét oldalt $5$-tel megszorozva:
   $$\operatorname{ind}_2 x \equiv 5 \cdot 10 = 50 = 2 \cdot 18 + 14 \equiv 14 \pmod{18}.$$
4. Keressük vissza a hatványtáblázatból (vagy az indextáblázatból), melyik $x$ maradékhoz tartozik a $14$-es index:
   $$\operatorname{ind}_2 x = 14 \iff x \equiv 2^{14} \equiv \mathbf{6 \pmod{19}}.$$

---

### 4. A második kongruencia megoldása (házi feladat): $5 \cdot 7^x \equiv 11 \pmod{19}$
1. Vegyük mindkét oldal $2$-es alapú indexét modulo $\varphi(19) = 18$:
   $$\operatorname{ind}_2\big(5 \cdot 7^x\big) \equiv \operatorname{ind}_2 11 \pmod{18}$$
   $$\Longleftrightarrow \quad \operatorname{ind}_2 5 + x \cdot \operatorname{ind}_2 7 \equiv \operatorname{ind}_2 11 \pmod{18}.$$
2. Olvassuk le az indextáblázatból: $\operatorname{ind}_2 5 = 16$, $\operatorname{ind}_2 7 = 6$ és $\operatorname{ind}_2 11 = 12$:
   $$16 + 6x \equiv 12 \pmod{18} \implies 6x \equiv -4 \equiv 14 \pmod{18}.$$
3. Vizsgáljuk meg a kapott $6x \equiv 14 \pmod{18}$ lineáris kongruencia megoldhatóságát!
   Az $x$ együtthatójának és a $18$-as modulusnak a legnagyobb közös osztója:
   $$d = \operatorname{lnko}(6, 18) = 6.$$
   A jobb oldalon álló $14$ azonban **nem osztható $6$-tal** ($6 \nmid 14$)!
   Ezért a lineáris kongruenciának — és így az eredeti $5 \cdot 7^x \equiv 11 \pmod{19}$ exponenciális kongruenciának is — **nincs megoldása**.

*(Közvetlen magyarázat: A $7$ rendje modulo $19$: $o_{19}(7) = \frac{18}{\operatorname{lnko}(18, \operatorname{ind}_2 7)} = \frac{18}{\operatorname{lnko}(18, 6)} = 3$, tehát a $7^x$ hatványok csak $3$ különböző maradékot, az $\{1, 7, 11\}$ elemeket tudják felvenni modulo $19$, és ezek $5$-szörösei, $\{5, 16, 17\}$ között nem szerepel a $11$!)*

::: elmelet
**Elméleti háttér és bizonyítás — a diszkrét logaritmus azonosságai és a lineáris kongruenciák megoldhatósági tétele.**

**1. Tétel (A diszkrét logaritmus / index tulajdonságai):** *Legyen $g$ primitív gyök modulo $m$. Ekkor bármely $\operatorname{lnko}(a, m) = \operatorname{lnko}(b, m) = 1$ és $k \ge 0$ egészre:*
1. $g^u \equiv g^v \pmod m \iff u \equiv v \pmod{\varphi(m)}$;
2. $\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g a + \operatorname{ind}_g b \pmod{\varphi(m)}$;
3. $\operatorname{ind}_g(a^k) \equiv k \cdot \operatorname{ind}_g a \pmod{\varphi(m)}$.

*Bizonyítás:*
1. Ha $u \ge v$, akkor $\operatorname{lnko}(g^v, m) = 1$-gyel egyszerűsítve $g^u \equiv g^v \pmod m \iff g^{u-v} \equiv 1 \pmod m \iff o_m(g) = \varphi(m) \mid (u - v) \iff u \equiv v \pmod{\varphi(m)}$.
2. A definíció szerint $g^{\operatorname{ind}_g(ab)} \equiv ab \equiv g^{\operatorname{ind}_g a} \cdot g^{\operatorname{ind}_g b} = g^{\operatorname{ind}_g a + \operatorname{ind}_g b} \pmod m$. Az 1. pont szerint a két kitevő kongruens modulo $\varphi(m)$.
3. A 2. pontból $k$-ra vonatkozó teljes indukcióval azonnal adódik. $\blacksquare$
*(Algebrai jelentés: az $\operatorname{ind}_g \colon (\mathbb{Z}_m^\times, \cdot) \to (\mathbb{Z}_{\varphi(m)}, +)$ leképezés csoportizomorfizmus, amely a modulo $m$ szorzást modulo $\varphi(m)$ összeadássá, a hatványozást pedig szorzássá alakítja!)*

**2. Tétel (Lineáris kongruenciák megoldhatósága):** *Az $A x \equiv B \pmod M$ lineáris kongruencia **pontosan akkor** oldható meg, ha $d = \operatorname{lnko}(A, M) \mid B$. Megoldhatóság esetén a kongruencia ekvivalens az $\frac{A}{d} x \equiv \frac{B}{d} \pmod{\frac{M}{d}}$ kongruenciával, amelynek modulo $\frac{M}{d}$ pontosan $1$, az eredeti $M$ modulus szerint pedig **pontosan $d$ darab** inkongruens megoldása van.*
*Bizonyítás:* $Ax \equiv B \pmod M \iff \exists y \in \mathbb{Z} : Ax - My = B$. Mivel $d = \operatorname{lnko}(A, M)$ osztja a bal oldalt ($d \mid A$ és $d \mid M$), szükséges, hogy $d \mid B$ teljesüljön. Ha $d \mid B$, akkor $d$-vel végigosztva $\frac{A}{d} x \equiv \frac{B}{d} \pmod{\frac{M}{d}}$, ahol már $\operatorname{lnko}\left(\frac{A}{d}, \frac{M}{d}\right) = 1$, így $\frac{A}{d}$-nek van multiplikatív inverze modulo $\frac{M}{d}$, tehát $x \equiv x_0 \pmod{\frac{M}{d}}$ egyértelmű. Modulo $M$ ez az egyetlen modulo $\frac{M}{d}$ maradékosztály pontosan $d$ darab modulo $M$ maradékosztályra ($x_0 + j \cdot \frac{M}{d} \pmod M$, $j = 0, 1, \dots, d - 1$) bomlik. $\blacksquare$
:::

---

## 4. feladat

Hány megoldása van az $x^{12} \equiv 25 \pmod{37}$ kongruenciának?

**Megoldás.**

**A kongruenciának $0$ megoldása van (nem oldható meg).**

**Részletes levezetés:**
A modulus $p = 37$ prímszám, és $37 \nmid 25$. Ez egy $x^k \equiv a \pmod p$ alakú **binom kongruencia**, ahol $p = 37$, $k = 12$ és $a = 25$.
1. **A legnagyobb közös osztó ($e$) kiszámítása:**
   $$e = \operatorname{lnko}(k, p - 1) = \operatorname{lnko}(12, 36) = 12, \qquad \frac{p - 1}{e} = \frac{36}{12} = 3.$$
2. **A megoldhatósági feltétel ellenőrzése:**
   A binom kongruenciák megoldhatósági tétele szerint az $x^{12} \equiv 25 \pmod{37}$ kongruenciának pontosan akkor van megoldása (és ekkor $e = 12$ darab megoldása lenne), ha
   $$a^{\frac{p-1}{e}} = 25^3 \equiv 1 \pmod{37}.$$
   Számítsuk ki $25^3$ maradékát modulo $37$ (a számolás megkönnyítésére használjuk a $25 \equiv -12 \pmod{37}$ negatív maradékot):
   $$25^2 \equiv (-12)^2 = 144 = 4 \cdot 37 - 4 \equiv -4 \pmod{37},$$
   $$25^3 = 25^2 \cdot 25 \equiv (-4) \cdot (-12) = 48 = 1 \cdot 37 + 11 \equiv 11 \not\equiv 1 \pmod{37}.$$
3. **Következtetés:**
   Mivel $25^3 \equiv 11 \not\equiv 1 \pmod{37}$, a megoldhatósági feltétel nem teljesül, tehát a kongruenciának **$0$ megoldása van**. *(Ha külön tétel nélkül, közvetlenül érvelünk: bármely $x$ megoldásra $(x^{12})^3 = x^{36} \equiv 1 \pmod{37}$ kellene teljesüljön a kis Fermat-tétel szerint, míg a jobb oldal köbe $25^3 \equiv 11 \not\equiv 1 \pmod{37}$, ami ellentmondás!)*

::: elmelet
**Elméleti háttér és bizonyítás — a binom kongruenciák megoldhatóságának és megoldásszámának tétele.**

**Tétel (Binom kongruenciák tétele):** *Legyen $p$ prímszám, $k \ge 1$ pozitív egész, és $a \in \mathbb{Z}$ olyan, hogy $p \nmid a$. Legyen továbbá $e = \operatorname{lnko}(k, p - 1)$. Ekkor:*
1. *Az $x^k \equiv a \pmod p$ binom kongruencia **pontosan akkor** oldható meg, ha:*
   $$a^{\frac{p-1}{e}} \equiv 1 \pmod p.$$
2. *Ha ez a feltétel teljesül, akkor a kongruenciának **pontosan $e = \operatorname{lnko}(k, p - 1)$ darab** inkongruens megoldása van modulo $p$ (ellenkező esetben $0$ megoldása van).*

**Teljes bizonyítás (diszkrét logaritmus segítségével):**
Mivel $p$ prím, létezik egy $g$ primitív gyök modulo $p$. Mivel $p \nmid a$, bármely megoldásra $p \nmid x$, így vehetjük az $x^k \equiv a \pmod p$ kongruencia mindkét oldalának $g$ alapú indexét modulo $\varphi(p) = p - 1$:
$$x^k \equiv a \pmod p \quad \Longleftrightarrow \quad k \cdot \operatorname{ind}_g x \equiv \operatorname{ind}_g a \pmod{p - 1}.$$
Ez egy $A y \equiv B \pmod M$ alakú **lineáris kongruencia** az $y = \operatorname{ind}_g x \in \{0, 1, \dots, p - 2\}$ ismeretlenre, ahol $A = k$, $B = \operatorname{ind}_g a$ és $M = p - 1$!
A 3. feladat elméleti hátterében bizonyított lineáris kongruencia-tétel szerint:
- Ez a lineáris kongruencia **pontosan akkor** oldható meg, ha $e = \operatorname{lnko}(k, p - 1) \mid \operatorname{ind}_g a$;
- és amikor megoldható, akkor **pontosan $e$ darab** különböző $y = \operatorname{ind}_g x \in \{0, 1, \dots, p - 2\}$ megoldása van modulo $p - 1$. Mivel az $x \bmod p \mapsto \operatorname{ind}_g x \bmod (p - 1)$ hozzárendelés bijekció, ez pontosan $e$ darab inkongruens $x \pmod p$ megoldást jelent!

Már csak azt kell megmutatnunk, hogy az $e \mid \operatorname{ind}_g a$ oszthatósági feltétel ekvivalens az $a^{\frac{p-1}{e}} \equiv 1 \pmod p$ kongruenciával (amelynek az a hatalmas előnye, hogy **nem kell hozzá primitív gyököt és indexet keresni**!):
$$e \mid \operatorname{ind}_g a \iff \frac{\operatorname{ind}_g a}{e} \in \mathbb{Z} \iff \frac{p - 1}{e} \cdot \operatorname{ind}_g a \equiv 0 \pmod{p - 1} \iff \left(g^{\operatorname{ind}_g a}\right)^{\frac{p-1}{e}} \equiv g^0 = 1 \pmod p \iff a^{\frac{p-1}{e}} \equiv 1 \pmod p. \quad \blacksquare$$
:::

---

## 5. feladat

Mely $p$ prímszámokra és $k, a$ természetes számokra teljesül, hogy az $x^k \equiv a \pmod{p}$ kongruenciának pontosan $\frac{p-1}{2}$ megoldása van?

**Megoldás.**

Vizsgáljuk végig szisztematikusan az összes lehetséges esetet!

1. **A $p$ prímszám paritása:**
   A megoldások száma csak egész szám lehet, ezért $\frac{p-1}{2} \in \mathbb{Z}$ miatt $p - 1$ páros kell legyen, vagyis **$p > 2$ páratlan prímszám** (tehát $p = 2$-re sosincs megoldás, mert $\frac{2-1}{2} = \frac{1}{2} \notin \mathbb{Z}$). Ekkor $\frac{p-1}{2} \ge 1$.

2. **A $k = 0$ eset (ha a $0 \in \mathbb{N}$ megengedett):**
   $k = 0$ esetén a kongruencia $x^0 = 1 \equiv a \pmod p$, amelynek $a \not\equiv 1 \pmod p$ esetén $0$, $a \equiv 1 \pmod p$ esetén pedig $p - 1$ (vagy $0^0 = 1$ konvencióval $p$) megoldása van. Mivel $p > 2 \implies p - 1 > \frac{p-1}{2} > 0$, a **$k = 0$ eset soha nem ad $\frac{p-1}{2}$ megoldást**, tehát $k \ge 1$.

3. **Az $a \equiv 0 \pmod p$ ($p \mid a$) eset:**
   Ha $p \mid a$ és $k \ge 1$, akkor az $x^k \equiv 0 \pmod p$ kongruencia (mivel $p$ prím) pontosan akkor teljesül, ha $p \mid x$, azaz $x \equiv 0 \pmod p$. Tehát a kongruenciának **pontosan $1$ megoldása** van modulo $p$.
   Mikor egyenlő ez az $1$ megoldás $\frac{p-1}{2}$-vel?
   $$\frac{p - 1}{2} = 1 \iff p - 1 = 2 \iff \mathbf{p = 3}.$$
   Tehát **$p = 3$, tetszőleges $k \ge 1$ és $a \equiv 0 \pmod 3$** (azaz $3 \mid a$) egy érvényes megoldáscsalád!

4. **Az $a \not\equiv 0 \pmod p$ ($p \nmid a$) eset:**
   Ha $p > 2$ páratlan prím, $k \ge 1$ és $p \nmid a$, akkor a 4. feladat elméleti hátterében bizonyított binom kongruenciák tétele szerint a megoldások száma vagy $0$, vagy $e = \operatorname{lnko}(k, p - 1)$.
   Ahhoz tehát, hogy a megoldások száma pontosan $\frac{p-1}{2} \ge 1$ legyen, szükséges és elégséges, hogy:
   - **(i) A legnagyobb közös osztóra:**
     $$e = \operatorname{lnko}(k, p - 1) = \frac{p - 1}{2}.$$
     Mikor lesz $k$ és $p - 1 = 2 \cdot \frac{p-1}{2}$ legnagyobb közös osztója $\frac{p-1}{2}$? Pontosan akkor, ha $k$ osztható $\frac{p-1}{2}$-vel, de **nem** osztható $(p - 1)$-gyel, vagyis ha $k$ a $\frac{p-1}{2}$ páratlan többszöröse:
     $$k = (2m - 1) \cdot \frac{p - 1}{2} \quad (m \in \mathbb{N}^+) \qquad \Longleftrightarrow \qquad \mathbf{k \equiv \frac{p - 1}{2} \pmod{p - 1}}.$$
   - **(ii) A megoldhatósági feltételre ($a$-ra):**
     Mivel $\frac{p-1}{e} = \frac{p-1}{(p-1)/2} = 2$, a megoldhatóság szükséges és elégséges feltétele:
     $$a^{\frac{p-1}{e}} = a^2 \equiv 1 \pmod p \iff p \mid (a - 1)(a + 1) \iff \mathbf{a \equiv 1 \text{ vagy } a \equiv p - 1 \pmod p}.$$
     *(Megjegyzés: $p = 3$ esetén a $\pm 1 \bmod 3$ az $1$ és $2$ maradékokat adja, míg $k \equiv 1 \pmod 2$ a páratlan $k$-kat.)*

**Végső válasz összefoglalva:**
Az $x^k \equiv a \pmod p$ kongruenciának pontosan akkor van $\frac{p-1}{2}$ megoldása, ha:
1. **$p > 2$ tetszőleges páratlan prím**, **$k \equiv \frac{p-1}{2} \pmod{p - 1}$** (azaz $k$ a $\frac{p-1}{2}$ páratlan többszöröse), és **$a \equiv \pm 1 \pmod p$**;
2. vagy **$p = 3$**, **$k \ge 1$ tetszőleges pozitív egész**, és **$a \equiv 0 \pmod 3$** ($3 \mid a$).

::: elmelet
**Elméleti háttér és bizonyítás — a $k$-adik hatványozás mint csoporthomomorfizmus a $\mathbb{Z}_p^\times$ csoportban.**

Tekintsük a $\phi_k \colon \mathbb{Z}_p^\times \to \mathbb{Z}_p^\times$, $\phi_k(x) = x^k \bmod p$ leképezést!
Mivel $(xy)^k = x^k y^k$, a $\phi_k$ leképezés a $(p - 1)$ elemű $\mathbb{Z}_p^\times$ multiplikatív csoport önmagába vett **csoporthomomorfizmusa**.
1. **A magtér ($\operatorname{Ker}(\phi_k)$):** Azok az $x \in \mathbb{Z}_p^\times$ elemek, amelyekre $x^k \equiv 1 \pmod p$. A binom kongruenciák tétele szerint ($a = 1$-re $1^{(p-1)/e} = 1$ mindig teljesül!) a magtér elemszáma $|\operatorname{Ker}(\phi_k)| = e = \operatorname{lnko}(k, p - 1)$.
2. **A képtér ($\operatorname{Im}(\phi_k)$, a $k$-adik hatványmaradékok részcsoportja):** A homomorfizmustétel (Lagrange-tétel) szerint minden $a \in \operatorname{Im}(\phi_k)$ elemnek pontosan $|\operatorname{Ker}(\phi_k)| = e$ darab ősképe van (a $\operatorname{Ker}(\phi_k)$ mellékosztályai), így a $k$-adik hatványmaradékok száma:
   $$\big|\operatorname{Im}(\phi_k)\big| = \frac{|\mathbb{Z}_p^\times|}{|\operatorname{Ker}(\phi_k)|} = \frac{p - 1}{e}.$$
Az 5. feladatban $|\operatorname{Ker}(\phi_k)| = e = \frac{p-1}{2}$ volt előírva, amiből azonnal látszik, hogy a képtér elemszáma $|\operatorname{Im}(\phi_k)| = \frac{p-1}{(p-1)/2} = \mathbf{2}$, a $\mathbb{Z}_p^\times$ csoport egyetlen $2$ elemű részcsoportja pedig az $\{1, -1\} = \{1, p - 1\}$! $\blacksquare$
:::

---

## 6. feladat

Számítsuk ki a következő Legendre-szimbólumokat:
$$\left(\frac{85}{103}\right), \qquad \left(\frac{29}{79}\right), \qquad \left(\frac{-42}{61}\right).$$

**Megoldás.**

A számolások során a Legendre-szimbólum négy alapszabályát használjuk:
- **Redukció modulo $p$:** ha $a \equiv b \pmod p$, akkor $\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$;
- **Multiplikativitás:** $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$ (így különösen $\left(\frac{c^2}{p}\right) = 1$, ha $p \nmid c$);
- **Kiegészítési tételek:**
  $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}} = \begin{cases} +1, & p \equiv 1 \pmod 4, \\ -1, & p \equiv 3 \pmod 4, \end{cases} \qquad \left(\frac{2}{p}\right) = (-1)^{\frac{p^2-1}{8}} = \begin{cases} +1, & p \equiv \pm 1 \pmod 8, \\ -1, & p \equiv \pm 3 \pmod 8; \end{cases}$$
- **Gauss-féle kvadratikus reciprocitási tétel ($p \neq q$ páratlan prímekre):**
  $$\left(\frac{p}{q}\right) = \begin{cases} +\left(\frac{q}{p}\right), & \text{ha } p \equiv 1 \pmod 4 \text{ VAGY } q \equiv 1 \pmod 4, \\ -\left(\frac{q}{p}\right), & \text{ha } p \equiv 3 \pmod 4 \text{ ÉS } q \equiv 3 \pmod 4. \end{cases}$$

---

### 1. $\left(\dfrac{85}{103}\right)$ kiszámítása
1. Bontsuk prímtényezőkre a számlálót: $85 = 5 \cdot 17$. A multiplikativitás szerint:
   $$\left(\frac{85}{103}\right) = \left(\frac{5}{103}\right)\left(\frac{17}{103}\right).$$
2. Mivel $5 \equiv 1 \pmod 4$ és $17 \equiv 1 \pmod 4$ (mindkettő $4k + 1$ alakú prím!), a kvadratikus reciprocitási tétel szerint egyik megfordításnál sincs előjelváltás:
   $$\left(\frac{5}{103}\right) = +\left(\frac{103}{5}\right) = \left(\frac{3}{5}\right), \qquad \left(\frac{17}{103}\right) = +\left(\frac{103}{17}\right) = \left(\frac{1}{17}\right)$$
   (mivel $103 = 20 \cdot 5 + 3 \equiv 3 \pmod 5$ és $103 = 6 \cdot 17 + 1 \equiv 1 \pmod{17}$).
3. Értékeljük ki a két egyszerű szimbólumot:
   - $\left(\frac{3}{5}\right) = -1$ (mert modulo $5$ a nem nulla négyzetek $1^2 = 1$ és $2^2 = 4$, a $3$ nem szerepel köztük; vagy reciprocitással $\left(\frac{3}{5}\right) = \left(\frac{5}{3}\right) = \left(\frac{2}{3}\right) = -1$).
   - $\left(\frac{1}{17}\right) = \left(\frac{1^2}{17}\right) = +1$.
4. Összeszorozva:
   $$\left(\frac{85}{103}\right) = (-1) \cdot (+1) = \mathbf{-1}.$$

---

### 2. $\left(\dfrac{29}{79}\right)$ kiszámítása
1. A $29$ és a $79$ is páratlan prímszám. Mivel $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 4$, a reciprocitási tétellel előjelváltás nélkül megfordíthatjuk, majd redukálhatjuk ($79 = 2 \cdot 29 + 21 \equiv 21 \pmod{29}$):
   $$\left(\frac{29}{79}\right) = +\left(\frac{79}{29}\right) = \left(\frac{21}{29}\right).$$
2. Bontsuk prímtényezőkre a $21 = 3 \cdot 7$ számlálót:
   $$\left(\frac{21}{29}\right) = \left(\frac{3}{29}\right)\left(\frac{7}{29}\right).$$
3. Mivel a nevező továbbra is $29 \equiv 1 \pmod 4$, mindkét szimbólum előjelváltás nélkül megfordítható:
   - $\left(\frac{3}{29}\right) = +\left(\frac{29}{3}\right) = \left(\frac{2}{3}\right) = -1$ (mivel $29 = 9 \cdot 3 + 2 \equiv 2 \pmod 3$, és $3 \equiv 3 \pmod 8$).
   - $\left(\frac{7}{29}\right) = +\left(\frac{29}{7}\right) = \left(\frac{1}{7}\right) = +1$ (mivel $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 7$).
4. Összeszorozva:
   $$\left(\frac{29}{79}\right) = (-1) \cdot (+1) = \mathbf{-1}.$$

---

### 3. $\left(\dfrac{-42}{61}\right)$ kiszámítása
1. Bontsuk prímtényezőkre a számlálót: $-42 = (-1) \cdot 2 \cdot 3 \cdot 7$. A multiplikativitás szerint:
   $$\left(\frac{-42}{61}\right) = \left(\frac{-1}{61}\right)\left(\frac{2}{61}\right)\left(\frac{3}{61}\right)\left(\frac{7}{61}\right).$$
2. Számítsuk ki külön-külön a négy tényezőt (megfigyelve, hogy $61 = 4 \cdot 15 + 1 \equiv 1 \pmod 4$ és $61 = 8 \cdot 7 + 5 \equiv 5 \equiv -3 \pmod 8$):
   - **1. tényező:** $\left(\frac{-1}{61}\right) = +1$, mert $61 \equiv 1 \pmod 4$.
   - **2. tényező:** $\left(\frac{2}{61}\right) = -1$, mert $61 \equiv 5 \pmod 8$.
   - **3. tényező:** Mivel $61 \equiv 1 \pmod 4$, nincs előjelváltás:
     $$\left(\frac{3}{61}\right) = +\left(\frac{61}{3}\right) = \left(\frac{1}{3}\right) = +1 \qquad (61 = 20 \cdot 3 + 1).$$
   - **4. tényező:** Mivel $61 \equiv 1 \pmod 4$, majd a redukció után $5 \equiv 1 \pmod 4$, egyik megfordításnál sincs előjelváltás:
     $$\left(\frac{7}{61}\right) = +\left(\frac{61}{7}\right) = \left(\frac{5}{7}\right) = +\left(\frac{7}{5}\right) = \left(\frac{2}{5}\right) = -1 \qquad (\text{mivel } 5 \equiv 5 \pmod 8).$$
3. A négy tényezőt összeszorozva:
   $$\left(\frac{-42}{61}\right) = (+1) \cdot (-1) \cdot (+1) \cdot (-1) = \mathbf{+1}.$$

::: elmelet
**Elméleti háttér és bizonyítás — az Euler-kritérium és a Gauss-lemma.**

**1. Tétel (Euler-féle kritérium):** *Legyen $p > 2$ páratlan prím, és $a \in \mathbb{Z}$ olyan, hogy $p \nmid a$. Ekkor:*
$$\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod p.$$

**Bizonyítás:**
A kis Fermat-tétel szerint $a^{p-1} \equiv 1 \pmod p$, vagyis $p \mid (a^{p-1} - 1) = \left(a^{\frac{p-1}{2}} - 1\right)\left(a^{\frac{p-1}{2}} + 1\right)$. Mivel $p$ prím, $a^{\frac{p-1}{2}} \equiv +1 \text{ vagy } -1 \pmod p$ (és a két eset kizárja egymást, mert $p > 2 \implies 1 \not\equiv -1 \pmod p$).
- *Ha $a$ kvadratikus maradék ($\left(\frac{a}{p}\right) = +1$):* Ekkor létezik $x_0$ ($p \nmid x_0$), amelyre $x_0^2 \equiv a \pmod p$. Emeljük ezt $\frac{p-1}{2}$-edik hatványra, és használjuk a kis Fermat-tételt $x_0$-ra:
  $$a^{\frac{p-1}{2}} \equiv \left(x_0^2\right)^{\frac{p-1}{2}} = x_0^{p-1} \equiv +1 = \left(\frac{a}{p}\right) \pmod p.$$
- *Ha $a$ kvadratikus nemmaradék ($\left(\frac{a}{p}\right) = -1$):* Az $y^{\frac{p-1}{2}} - 1 \equiv 0 \pmod p$ polinomkongruenciának a $\mathbb{Z}_p$ testben legfeljebb $\frac{p-1}{2}$ darab gyöke lehet. Mivel azonban az összesen $\frac{p-1}{2}$ darab kvadratikus maradék mindegyike gyöke ennek a kongruenciának, az összes gyököt kimerítik! Ezért egyetlen kvadratikus nemmaradékra sem lehet $a^{\frac{p-1}{2}} \equiv +1 \pmod p$, így csak a másik lehetőség, $a^{\frac{p-1}{2}} \equiv -1 = \left(\frac{a}{p}\right) \pmod p$ állhat fenn! $\blacksquare$
*(Második bizonyítás a 4. feladat binom kongruencia-tételéből: az $x^2 \equiv a \pmod p$ kongruenciában $k = 2$, $e = \operatorname{lnko}(2, p - 1) = 2$, így a megoldhatóság szükséges és elégséges feltétele pontosan az $a^{\frac{p-1}{2}} \equiv 1 \pmod p$ kongruencia!)*

**2. Következmények az Euler-kritériumból:**
- *Multiplikativitás:* $\left(\frac{ab}{p}\right) \equiv (ab)^{\frac{p-1}{2}} = a^{\frac{p-1}{2}} b^{\frac{p-1}{2}} \equiv \left(\frac{a}{p}\right)\left(\frac{b}{p}\right) \pmod p$, és mivel mindkét oldal $\pm 1$ értékű és $p > 2$, valódi egyenlőség áll fenn: $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$.
- *Első kiegészítési tétel:* $a = -1$ választással $\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}$.
:::

---

## 7. feladat

Bizonyítsuk be, hogy ha $p > 2$ egy prímszám és $g$ egy primitív gyök modulo $p$, akkor $g$ biztosan nem lehet kvadratikus maradék modulo $p$. Igaz-e az állítás megfordítása?

**Megoldás.**

### 1. Az állítás bizonyítása ($g$ primitív gyök $\implies g$ kvadratikus nemmaradék)

**1. bizonyítás (az Euler-kritériummal és a rend definíciójával):**
Mivel $g$ primitív gyök modulo $p$, a rendje $o_p(g) = \varphi(p) = p - 1$.
A rend definíciója szerint $p - 1$ a *legkisebb* olyan pozitív kitevő, amelyre $g$-nek a hatványa $1$-gyel kongruens modulo $p$. Mivel $p > 2$ páratlan prím, az $1 \le \frac{p-1}{2} < p - 1$ kitevő szigorúan kisebb $(p - 1)$-nél, ezért:
$$g^{\frac{p-1}{2}} \not\equiv 1 \pmod p.$$
Az Euler-féle kritérium szerint azonban $\left(\frac{g}{p}\right) \equiv g^{\frac{p-1}{2}} \pmod p$, így $\left(\frac{g}{p}\right) \neq +1$, tehát szükségszerűen:
$$\left(\frac{g}{p}\right) = -1 \qquad \left(\text{és } g^{\frac{p-1}{2}} \equiv -1 \pmod p\right),$$
vagyis $g$ **kvadratikus nemmaradék** modulo $p$. $\blacksquare$

**2. bizonyítás (indirekt úton):**
Tegyük fel indirekt, hogy $g$ kvadratikus maradék modulo $p$, azaz létezik olyan $x$ egész ($p \nmid x$), amelyre $g \equiv x^2 \pmod p$. Ekkor a kis Fermat-tétel ($x^{p-1} \equiv 1 \pmod p$) szerint:
$$g^{\frac{p-1}{2}} \equiv \left(x^2\right)^{\frac{p-1}{2}} = x^{p-1} \equiv 1 \pmod p,$$
amiből $o_p(g) \le \frac{p-1}{2} < p - 1$ következne, ellentmondva annak, hogy $g$ primitív gyök! $\blacksquare$

---

### 2. Az állítás megfordítása: Igaz-e, hogy minden kvadratikus nemmaradék primitív gyök?

**Nem igaz** (általános $p > 2$ prímszámra a megfordítás hamis).

**Konkrét ellenpélda ($p = 7$, $a = 6 \equiv -1 \pmod 7$):**
- Mivel $p = 7 \equiv 3 \pmod 4$, az első kiegészítési tétel szerint $\left(\frac{6}{7}\right) = \left(\frac{-1}{7}\right) = (-1)^{\frac{7-1}{2}} = (-1)^3 = -1$, tehát az **$a = 6$ kvadratikus nemmaradék modulo $7$**.
- Ugyanakkor $6^2 \equiv (-1)^2 = 1 \pmod 7$, így a $6$ rendje modulo $7$ csupán **$o_7(6) = 2 < 6 = \varphi(7)$**, tehát a $6$ **nem primitív gyök** modulo $7$!
*(Hasonlóan bármely $p = 4k + 3 > 3$ prímszámra az $a = p - 1 \equiv -1 \pmod p$ elem kvadratikus nemmaradék, de a rendje mindig csak $o_p(-1) = 2 < p - 1$, így soha nem primitív gyök!)*

::: elmelet
**Elméleti háttér és bizonyítás — pontosan mely $p$ prímszámokra igaz mégis a megfordítás (Fermat-prímek)?**

Vizsgáljuk meg egy rögzített $g$ primitív gyök segítségével, mely elemek a kvadratikus maradékok, melyek a nemmaradékok, és melyek a primitív gyökök modulo $p$!
Bármely $a \in \{1, 2, \dots, p - 1\}$ elem egyértelműen írható fel $a \equiv g^k \pmod p$ alakban ($k = \operatorname{ind}_g a \in \{0, 1, \dots, p - 2\}$):
1. **$a \equiv g^k$ pontosan akkor kvadratikus maradék, ha $k$ páros**, és **pontosan akkor kvadratikus nemmaradék, ha $k$ páratlan**!
   *Bizonyítás:* Ha $k = 2m$ páros, akkor $a \equiv (g^m)^2$ négyzetszám; ha pedig $a \equiv x^2 \equiv (g^m)^2 = g^{2m} \pmod p$, akkor $k \equiv 2m \pmod{p - 1}$, és mivel $p - 1$ páros, $k$ is páros. Ezért a $\{0, 1, \dots, p - 2\}$ indexek közül a $\frac{p-1}{2}$ darab páros index adja a kvadratikus maradékokat, a $\frac{p-1}{2}$ darab páratlan index pedig a kvadratikus nemmaradékokat!
2. **$a \equiv g^k$ pontosan akkor primitív gyök, ha $\operatorname{lnko}(k, p - 1) = 1$** (2. feladat elméleti háttere). Mivel $p - 1$ páros, minden $\operatorname{lnko}(k, p - 1) = 1$ index szükségszerűen páratlan (ez egy újabb bizonyítás arra, hogy minden primitív gyök kvadratikus nemmaradék!).

**Tétel:** *Egy $p > 2$ páratlan prím esetén **minden** kvadratikus nemmaradék pontosan akkor primitív gyök modulo $p$, ha $\varphi(p - 1) = \frac{p - 1}{2}$, vagyis ha $p - 1 = 2^m$ kettőhatvány, azaz **$p = 2^m + 1$ Fermat-féle prímszám** (pl. $p = 3, 5, 17, 257, 65537$)!*
*Bizonyítás:* Minden kvadratikus nemmaradék (minden páratlan $k$ index) pontosan akkor ad primitív gyököt ($\operatorname{lnko}(k, p - 1) = 1$), ha $p - 1$-nek nincs páratlan prímosztója, azaz $p - 1 = 2^m$! $\blacksquare$
:::

---

## 8. feladat

Határozzuk meg, hogy mely $p > 3$ prímszámokra lesz a $-3$ kvadratikus maradék.

**Megoldás.**

**A $-3$ pontosan azokra a $p > 3$ prímszámokra kvadratikus maradék modulo $p$, amelyekre $p \equiv 1 \pmod 3$ (azaz $p = 6k + 1$ alakú prím, pl. $p = 7, 13, 19, 31, 37, 43, \dots$).**

**Részletes levezetés a kvadratikus reciprocitási tétellel:**
Mivel $p > 3$ prímszám, $p$ páratlan és $p \nmid -3$, így a $-3$ pontosan akkor kvadratikus maradék modulo $p$, ha a $\left(\frac{-3}{p}\right)$ Legendre-szimbólum értéke $+1$.
1. **Bontsuk szét a számlálót a multiplikativitással:**
   $$\left(\frac{-3}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{3}{p}\right).$$
2. **Alkalmazzuk az első kiegészítési tételt és a kvadratikus reciprocitási tételt:**
   - Az első tényezőre:
     $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}.$$
   - A második tényezőre (mivel $3$ és $p$ különböző páratlan prímek, és $\frac{3-1}{2} = 1$):
     $$\left(\frac{3}{p}\right) = (-1)^{\frac{3-1}{2}\cdot\frac{p-1}{2}} \left(\frac{p}{3}\right) = (-1)^{\frac{p-1}{2}} \left(\frac{p}{3}\right).$$
3. **Szorozzuk össze a két tényezőt:**
   Mivel $\left((-1)^{\frac{p-1}{2}}\right)^2 = (-1)^{p-1} = +1$ (hiszen $p - 1$ páros!), a két előjeltényező pontosan kiejti egymást:
   $$\left(\frac{-3}{p}\right) = (-1)^{\frac{p-1}{2}} \cdot (-1)^{\frac{p-1}{2}} \left(\frac{p}{3}\right) = \left(\frac{p}{3}\right).$$
4. **Értékeljük ki a $\left(\frac{p}{3}\right)$ Legendre-szimbólumot a $p$ szám $3$-mal való osztási maradéka szerint:**
   Mivel $p > 3$ prímszám, $3 \nmid p$, így $p \equiv 1 \text{ vagy } 2 \pmod 3$:
   - Ha **$p \equiv 1 \pmod 3$**: $\left(\frac{p}{3}\right) = \left(\frac{1}{3}\right) = \mathbf{+1}$ (tehát $-3$ kvadratikus maradék).
   - Ha **$p \equiv 2 \pmod 3$**: $\left(\frac{p}{3}\right) = \left(\frac{2}{3}\right) = \mathbf{-1}$ (tehát $-3$ kvadratikus nemmaradék).

*(Mivel minden $p > 3$ prímszám páratlan, a $p \equiv 1 \pmod 3$ feltétel a kínai maradéktétel szerint ekvivalens a **$p \equiv 1 \pmod 6$**, azaz $p = 6k + 1$ alakkal.)* $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — elemi bizonyítás a kvadratikus reciprocitási tétel nélkül (harmadik egységgyökökkel)!**

Miért függ a $-3$ kvadratikus maradék volta kizárólag attól, hogy $3 \mid (p - 1)$ (azaz $p \equiv 1 \pmod 3$)? Ezt a kvadratikus reciprocitási tétel felhasználása nélkül, pusztán a **harmadik egységgyökök (elemrend)** segítségével is gyönyörűen beláthatjuk!

**Elemi bizonyítás:**
Tekintsük az $x^2 \equiv -3 \pmod p$ kongruenciát ($p > 3$ prím).
Végezzük el az $x \equiv 2y + 1 \pmod p$ helyettesítést (mivel $p > 2$, a $2$ invertálható modulo $p$, így $y \equiv (x - 1)\cdot 2^{-1} \pmod p$ bijektív változócsere $x$ és $y$ között!):
$$x^2 \equiv -3 \pmod p \iff (2y + 1)^2 + 3 \equiv 0 \pmod p \iff 4y^2 + 4y + 4 \equiv 0 \pmod p \iff y^2 + y + 1 \equiv 0 \pmod p$$
(ahol az utolsó lépésben egyszerűsítettünk a $p$-hez relatív prím $4$-gyel).
Mikor van megoldása az $y^2 + y + 1 \equiv 0 \pmod p$ kongruenciának?
Mivel $y^3 - 1 = (y - 1)(y^2 + y + 1)$, és $y \equiv 1 \pmod p$ esetén $y^2 + y + 1 = 3 \not\equiv 0 \pmod p$ (hiszen $p > 3$), az $y^2 + y + 1 \equiv 0 \pmod p$ kongruencia megoldásai **pontosan a modulo $p$ vett $3$ rendű elemek** ($o_p(y) = 3$)!
- **Ha $p \equiv 1 \pmod 3$ (azaz $3 \mid p - 1$):** Egy $g$ primitív gyökre az $y \equiv g^{\frac{p-1}{3}} \pmod p$ elem rendje pontosan $o_p(y) = 3$, tehát van megoldás ($x \equiv 2g^{\frac{p-1}{3}} + 1 \pmod p$ négyzetre emelve $-3$-at ad)!
- **Ha $p \equiv 2 \pmod 3$ (azaz $3 \nmid p - 1$):** A rend alaptétele szerint minden elem rendje osztója $\varphi(p) = p - 1$-nek. Mivel $3 \nmid (p - 1)$, nem létezhet $3$ rendű elem modulo $p$, így nincs megoldás! $\blacksquare$
:::

---

## 9. feladat

Jelölje $p$ egy páratlan prímszámot. Mutassuk meg, hogy az $ax^2 + bx + c \equiv 0 \pmod{p}$ másodfokú kongruenciának (ahol $p \nmid a$) a megoldásszáma pontosan
$$1 + \left(\frac{b^2 - 4ac}{p}\right).$$

**Megoldás.**

**Bizonyítás (teljes négyzetté alakítással):**

1. **Ekvivalens átalakítás teljes négyzetté:**
   Mivel $p > 2$ páratlan prím és a feltétel szerint $p \nmid a$, azért $\operatorname{lnko}(4a, p) = 1$ (a $4a$ invertálható modulo $p$).
   Ezért az $ax^2 + bx + c \equiv 0 \pmod p$ kongruencia mindkét oldalát $4a$-val megszorozva vele **ekvivalens** (ugyanazon megoldáshalmazzal rendelkező) kongruenciát kapunk:
   $$4a^2 x^2 + 4ab x + 4ac \equiv 0 \pmod p.$$
   Vegyük észre, hogy $(2ax + b)^2 = 4a^2 x^2 + 4ab x + b^2$. Adjunk hozzá tehát mindkét oldalhoz $b^2 - 4ac$-t:
   $$(2ax + b)^2 \equiv b^2 - 4ac \pmod p.$$

2. **Bijektív változócsere ($y = 2ax + b$):**
   Jelöljük a diszkriminánst $D = b^2 - 4ac$-vel.
   Mivel $\operatorname{lnko}(2a, p) = 1$, az $x \bmod p \mapsto y = (2ax + b) \bmod p$ leképezés **bijekció** a modulo $p$ maradékosztályok $\mathbb{Z}_p$ halmazán (inverze $x \equiv (2a)^{-1}(y - b) \pmod p$).
   Ezért az eredeti $ax^2 + bx + c \equiv 0 \pmod p$ kongruencia modulo $p$ vett megoldásainak száma pontosan megegyezik az
   $$y^2 \equiv D \pmod p$$
   tiszta másodfokú kongruencia modulo $p$ vett megoldásainak számával!

3. **A három eset vizsgálata a $D = b^2 - 4ac$ diszkrimináns szerint:**
   - **1. eset: $p \mid D$ ($D \equiv 0 \pmod p$).**
     Ekkor a Legendre-szimbólum definíciója szerint $\left(\frac{D}{p}\right) = 0$, így a képlet értéke $1 + \left(\frac{D}{p}\right) = 1 + 0 = 1$.
     A kongruencia ekkor $y^2 \equiv 0 \pmod p$, amelynek (mivel $p$ prím) egyetlen megoldása az $y \equiv 0 \pmod p$ (azaz $x \equiv -b(2a)^{-1} \pmod p$). A megoldások száma valóban **$1$**.
   - **2. eset: $p \nmid D$ és $D$ kvadratikus maradék modulo $p$.**
     Ekkor $\left(\frac{D}{p}\right) = +1$, így a képlet értéke $1 + \left(\frac{D}{p}\right) = 1 + 1 = 2$.
     A kvadratikus maradék definíciója szerint létezik olyan $y_0 \not\equiv 0 \pmod p$, amelyre $y_0^2 \equiv D \pmod p$. Ekkor:
     $$y^2 \equiv D \equiv y_0^2 \pmod p \iff p \mid (y^2 - y_0^2) = (y - y_0)(y + y_0) \iff y \equiv y_0 \text{ vagy } y \equiv -y_0 \pmod p.$$
     Mivel $p > 2$ páratlan prím és $p \nmid y_0$, az $y_0$ és $-y_0$ maradékosztályok **különbözők** (hiszen $y_0 \equiv -y_0 \pmod p \implies 2y_0 \equiv 0 \pmod p \implies p \mid y_0$ lenne, ami ellentmondás!).
     Tehát a megoldások száma valóban **$2$**.
   - **3. eset: $p \nmid D$ és $D$ kvadratikus nemmaradék modulo $p$.**
     Ekkor $\left(\frac{D}{p}\right) = -1$, így a képlet értéke $1 + \left(\frac{D}{p}\right) = 1 + (-1) = 0$.
     A kvadratikus nemmaradék definíciója szerint az $y^2 \equiv D \pmod p$ kongruenciának nincs megoldása, tehát a megoldások száma valóban **$0$**.

Mindhárom esetben a megoldások száma pontosan $1 + \left(\frac{b^2 - 4ac}{p}\right)$. $\blacksquare$

::: elmelet
**Elméleti háttér — a moduláris másodfokú megoldóképlet és miért nem működik $p = 2$-re.**

**1. A moduláris megoldóképlet ($p > 2$ prímre):**
A 9. feladat levezetéséből nemcsak a megoldások száma, hanem maga a megoldóképlet is kiolvasható: ha $D = b^2 - 4ac \equiv y_0^2 \pmod p$, akkor $2ax + b \equiv \pm y_0 \pmod p$, ahonnan:
$$x_{1,2} \equiv (-b \pm y_0) \cdot (2a)^{-1} \pmod p,$$
ami a középiskolai $\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ megoldóképlet pontos megfelelője a $\mathbb{Z}_p$ testben!

**2. Miért elengedhetetlen a $p > 2$ feltétel?**
$p = 2$ esetén $2a \equiv 0 \pmod 2$ és $4a \equiv 0 \pmod 2$, így a $2a$-val való osztás (és a $4a$-val való szorzás) tilos! Valóban, $\mathbb{Z}_2$-ben az $x^2 + x + 1 \equiv 0 \pmod 2$ kongruencia „diszkriminánsa” $D = 1^2 - 4 = -3 \equiv 1 \pmod 2$ négyzetszám, a kongruenciának mégsem $2$, hanem **$0$ megoldása** van ($0^2 + 0 + 1 = 1 \not\equiv 0$ és $1^2 + 1 + 1 = 3 \equiv 1 \not\equiv 0 \pmod 2$)!
:::

---

## 10. feladat

Számítsuk ki az alábbi Jacobi-szimbólumokat:
$$\left(\frac{-35}{101}\right), \qquad \left(\frac{283}{511}\right), \qquad \left(\frac{1001}{991}\right), \qquad \left(\frac{226}{315}\right).$$

**Megoldás.**

A Jacobi-szimbólum kiszámításának legnagyobb előnye, hogy **a páratlan számlálót nem kell prímtényezőkre bontani**: elegendő mindig csak a $(-1)$-et és a $2$ hatványait kiemelni a számlálóból, majd a maradék páratlan számlálót és páratlan nevezőt az euklideszi algoritmushoz hasonlóan a kvadratikus reciprocitási szabállyal megfordítani és modulo redukálni!

1. **$\left(\dfrac{-35}{101}\right)$ kiszámítása:**
   - Válasszuk le a $(-1)$-et: mivel $101 = 4 \cdot 25 + 1 \equiv 1 \pmod 4$, azért $\left(\frac{-1}{101}\right) = +1$, és a $35 \leftrightarrow 101$ megfordításnál sincs előjelváltás:
     $$\left(\frac{-35}{101}\right) = \left(\frac{-1}{101}\right)\left(\frac{35}{101}\right) = (+1) \cdot \left(\frac{101}{35}\right) = \left(\frac{31}{35}\right) \qquad (101 = 2 \cdot 35 + 31).$$
   - Most $31 \equiv 3 \pmod 4$ és $35 \equiv 3 \pmod 4$ (mindkettő $4k + 3$ alakú!), ezért a reciprocitásnál **előjelváltás** történik:
     $$\left(\frac{31}{35}\right) = -\left(\frac{35}{31}\right) = -\left(\frac{4}{31}\right) = -\left(\frac{2^2}{31}\right) = -(1) = \mathbf{-1}.$$

2. **$\left(\dfrac{283}{511}\right)$ kiszámítása:**
   - Mindkét szám páratlan, és $283 = 4 \cdot 70 + 3 \equiv 3 \pmod 4$, valamint $511 = 4 \cdot 127 + 3 \equiv 3 \pmod 4$. A reciprocitási tétel szerint előjelváltással fordul meg ($511 = 1 \cdot 283 + 228$):
     $$\left(\frac{283}{511}\right) = -\left(\frac{511}{283}\right) = -\left(\frac{228}{283}\right).$$
   - Emeljük ki a $228 = 4 \cdot 57 = 2^2 \cdot 57$ számlálóból a $2^2 = 4$ négyzetszámot ($\left(\frac{4}{283}\right) = +1$):
     $$-\left(\frac{228}{283}\right) = -\left(\frac{4}{283}\right)\left(\frac{57}{283}\right) = -\left(\frac{57}{283}\right).$$
   - Mivel $57 = 4 \cdot 14 + 1 \equiv 1 \pmod 4$, a megfordításnál nincs előjelváltás ($283 = 4 \cdot 57 + 55$):
     $$-\left(\frac{57}{283}\right) = -\left(\frac{283}{57}\right) = -\left(\frac{55}{57}\right).$$
   - Ismét $57 \equiv 1 \pmod 4$, így nincs előjelváltás ($57 = 1 \cdot 55 + 2$):
     $$-\left(\frac{55}{57}\right) = -\left(\frac{57}{55}\right) = -\left(\frac{2}{55}\right).$$
   - Mivel $55 = 8 \cdot 7 - 1 \equiv -1 \pmod 8$, a második kiegészítési tétel szerint $\left(\frac{2}{55}\right) = +1$, tehát:
     $$\left(\frac{283}{511}\right) = -(+1) = \mathbf{-1}.$$

3. **$\left(\dfrac{1001}{991}\right)$ kiszámítása:**
   - Először redukáljuk a számlálót a nevezővel: $1001 = 1 \cdot 991 + 10 \equiv 10 \pmod{991}$:
     $$\left(\frac{1001}{991}\right) = \left(\frac{10}{991}\right) = \left(\frac{2}{991}\right)\left(\frac{5}{991}\right).$$
   - Mivel $991 = 8 \cdot 124 - 1 \equiv -1 \pmod 8$, azért $\left(\frac{2}{991}\right) = +1$.
   - Mivel $5 \equiv 1 \pmod 4$, a második tényező előjelváltás nélkül megfordítható ($991 = 198 \cdot 5 + 1 \equiv 1 \pmod 5$):
     $$\left(\frac{5}{991}\right) = +\left(\frac{991}{5}\right) = \left(\frac{1}{5}\right) = +1.$$
   - Összeszorozva:
     $$\left(\frac{1001}{991}\right) = (+1) \cdot (+1) = \mathbf{+1}.$$

4. **$\left(\dfrac{226}{315}\right)$ kiszámítása:**
   - Válasszuk le a $2$-t a páros számlálóból: $226 = 2 \cdot 113$ (észrevéve, hogy $\operatorname{lnko}(226, 315) = 1$, mert $2 \nmid 315$ és $315 = 2 \cdot 113 + 89$, $113$ prím):
     $$\left(\frac{226}{315}\right) = \left(\frac{2}{315}\right)\left(\frac{113}{315}\right).$$
   - Az első tényezőre: $315 = 8 \cdot 39 + 3 \equiv 3 \pmod 8$, így $\left(\frac{2}{315}\right) = -1$.
   - A második tényezőre: $113 = 4 \cdot 28 + 1 \equiv 1 \pmod 4$, így előjelváltás nélkül megfordítható ($315 = 2 \cdot 113 + 89$):
     $$\left(\frac{113}{315}\right) = +\left(\frac{315}{113}\right) = \left(\frac{89}{113}\right).$$
   - Mivel $89 = 4 \cdot 22 + 1 \equiv 1 \pmod 4$, ismét előjelváltás nélkül fordul meg ($113 = 1 \cdot 89 + 24$, és $24 = 2^2 \cdot 2 \cdot 3$):
     $$\left(\frac{89}{113}\right) = +\left(\frac{113}{89}\right) = \left(\frac{24}{89}\right) = \left(\frac{4}{89}\right)\left(\frac{2}{89}\right)\left(\frac{3}{89}\right) = 1 \cdot \left(\frac{2}{89}\right)\left(\frac{3}{89}\right).$$
   - Mivel $89 = 8 \cdot 11 + 1 \equiv 1 \pmod 8$, azért $\left(\frac{2}{89}\right) = +1$, továbbá $89 \equiv 1 \pmod 4$ miatt:
     $$\left(\frac{3}{89}\right) = +\left(\frac{89}{3}\right) = \left(\frac{2}{3}\right) = -1.$$
   - Összeszorozva az összes tényezőt:
     $$\left(\frac{226}{315}\right) = \underbrace{\left(\frac{2}{315}\right)}_{-1} \cdot \underbrace{\left(\frac{2}{89}\right)}_{+1} \cdot \underbrace{\left(\frac{3}{89}\right)}_{-1} = (-1) \cdot (+1) \cdot (-1) = \mathbf{+1}.$$

::: elmelet
**Elméleti háttér és bizonyítás — miért érvényesek a reciprocitási szabályok a Jacobi-szimbólumra, és mit jelent (illetve mit NEM jelent) az $\left(\frac{a}{P}\right) = +1$ eredmény?**

**1. Tétel (A Jacobi-szimbólum reciprocitási szabályainak bizonyítása):**
*Legyenek $P, Q > 1$ relatív prím páratlan pozitív egészek. Ekkor:*
$$\left(\frac{-1}{P}\right) = (-1)^{\frac{P-1}{2}}, \qquad \left(\frac{2}{P}\right) = (-1)^{\frac{P^2-1}{8}}, \qquad \left(\frac{P}{Q}\right)\left(\frac{Q}{P}\right) = (-1)^{\frac{P-1}{2}\cdot\frac{Q-1}{2}}.$$
*Bizonyítás:* A kulcs az alábbi elemi kongruencia-lemma páratlan számokra: ha $u_1, u_2$ páratlan egészek, akkor $\frac{u_1 - 1}{2}$ és $\frac{u_2 - 1}{2}$ egészek, szorzatukra pedig:
$$\frac{u_1 - 1}{2} \cdot \frac{u_2 - 1}{2} = \frac{u_1 u_2 - u_1 - u_2 + 1}{4} = \frac{u_1 u_2 - 1}{4} - \frac{u_1 - 1}{4} - \frac{u_2 - 1}{4} \implies \frac{u_1 u_2 - 1}{2} = \frac{u_1 - 1}{2} + \frac{u_2 - 1}{2} + 2\cdot\frac{u_1-1}{2}\frac{u_2-1}{2},$$
vagyis:
$$\frac{u_1 u_2 - 1}{2} \equiv \frac{u_1 - 1}{2} + \frac{u_2 - 1}{2} \pmod 2!$$
Indukcióval bármely $P = p_1 p_2 \cdots p_r$ (nem feltétlenül különböző páratlan prímekből álló) szorzatra:
$$\frac{P - 1}{2} \equiv \sum_{i=1}^r \frac{p_i - 1}{2} \pmod 2 \implies \left(\frac{-1}{P}\right) = \prod_{i=1}^r \left(\frac{-1}{p_i}\right) = \prod_{i=1}^r (-1)^{\frac{p_i - 1}{2}} = (-1)^{\sum \frac{p_i - 1}{2}} = (-1)^{\frac{P-1}{2}}.$$
Pontosan ugyanígy, ha $Q = q_1 \cdots q_s$, a Legendre-szimbólum reciprocitási tételét minden $(p_i, q_j)$ prím-párra alkalmazva:
$$\left(\frac{P}{Q}\right)\left(\frac{Q}{P}\right) = \prod_{i=1}^r \prod_{j=1}^s \left(\frac{p_i}{q_j}\right)\left(\frac{q_j}{p_i}\right) = (-1)^{\sum_{i=1}^r \sum_{j=1}^s \frac{p_i - 1}{2}\frac{q_j - 1}{2}} = (-1)^{\left(\sum_{i=1}^r \frac{p_i-1}{2}\right)\left(\sum_{j=1}^s \frac{q_j-1}{2}\right)} = (-1)^{\frac{P-1}{2}\frac{Q-1}{2}}. \quad \blacksquare$$

**2. Rendkívül fontos figyelmeztetés — a Jacobi-szimbólum és a kvadratikus maradékok kapcsolata:**
Ha $P = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ **összetett** páratlan szám és $\operatorname{lnko}(a, P) = 1$:
- Ha $\left(\frac{a}{P}\right) = -1$, akkor a $\prod_{i=1}^k \left(\frac{a}{p_i}\right)^{\alpha_i} = -1$ szorzatban biztosan van legalább egy olyan $p_i \mid P$ prímosztó, amelyre $\left(\frac{a}{p_i}\right) = -1$, tehát $a$ már modulo $p_i$ sem kvadratikus maradék, így **modulo $P$ sem lehet kvadratikus maradék**!
- Ha viszont **$\left(\frac{a}{P}\right) = +1$**, abból **NEM következik**, hogy $a$ kvadratikus maradék modulo $P$! Ugyanis $+1$ úgy is kijöhet a definíció szerinti szorzatból, hogy *páros sok* $(-1)$-et szorzunk össze (vagy egy $(-1)$ páros $\alpha_i$ kitevőn áll)!
  *Példa:* A 10. feladat 4. részében $\left(\frac{226}{315}\right) = +1$ jött ki, holott $315 = 3^2 \cdot 5 \cdot 7$, és $226 \equiv 2 \pmod 3$, $226 \equiv 2 \pmod 7$, ahol $\left(\frac{2}{3}\right) = -1$ (ez a $3^2$ négyzet miatt $( -1 )^2 = +1$-gyé vált!)! Tehát az $x^2 \equiv 226 \pmod{315}$ kongruenciának **nincs megoldása**, annak ellenére, hogy a Jacobi-szimbólum értéke $+1$! (Az $x^2 \equiv a \pmod P$ kongruencia, ha $\operatorname{lnko}(a, P) = 1$, pontosan akkor oldható meg, ha $P$ **minden egyes** $p_i$ prímosztójára külön-külön $\left(\frac{a}{p_i}\right) = +1$!)
:::

---

## 11. feladat

Bizonyítsuk be, hogy ha egy $a$ egész szám rendje $6$ modulo $p$ (ahol $p > 3$ prím), akkor az $a - 1$ szám rendje pontosan $3$ lesz modulo $p$.

**Megoldás.**

Két egymást kiegészítő, egyaránt nagyon tanulságos bizonyítást is mutatunk!

### 1. bizonyítás (szorzattá bontással és az $a^2 - a + 1 \equiv 0 \pmod p$ összefüggéssel)

1. **Mit tudunk abból, hogy $o_p(a) = 6$?**
   Egyrészt $a^6 \equiv 1 \pmod p$, másrészt minden $1 \le k < 6$ pozitív kitevőre $a^k \not\equiv 1 \pmod p$ (speciálisan $a^1 \not\equiv 1$, $a^2 \not\equiv 1$ és $a^3 \not\equiv 1 \pmod p$).
   Bontsuk szorzattá az $a^6 - 1$ kifejezést:
   $$a^6 - 1 = (a^3 - 1)(a^3 + 1) = (a^3 - 1)(a + 1)(a^2 - a + 1) \equiv 0 \pmod p.$$
   Mivel $p$ prímszám, a három tényező valamelyikét osztania kell:
   - $p \nmid (a^3 - 1)$, mert $a^3 \not\equiv 1 \pmod p$ ($o_p(a) = 6 > 3$).
   - $p \nmid (a + 1)$, mert ha $a \equiv -1 \pmod p$ lenne, akkor $a^2 \equiv (-1)^2 = 1 \pmod p$ teljesülne, ami ellentmond az $o_p(a) = 6 > 2$ feltételnek!
   Így $p$ szükségszerűen a harmadik tényezőt osztja:
   $$a^2 - a + 1 \equiv 0 \pmod p \quad \Longleftrightarrow \quad \mathbf{a^2 \equiv a - 1 \pmod p}.$$

2. **Az $a - 1$ elem rendjének meghatározása (egyetlen sorban!):**
   A fenti $a - 1 \equiv a^2 \pmod p$ kongruencia azt mutatja, hogy az $a - 1$ maradékosztály nem más, mint **magának az $a$ elemnek a négyzete** modulo $p$!
   Így a hatvány rendjére vonatkozó $o_p(a^k) = \frac{o_p(a)}{\operatorname{lnko}(o_p(a), k)}$ képlet (2. feladat elméleti háttere) alapján azonnal kapjuk:
   $$o_p(a - 1) = o_p(a^2) = \frac{o_p(a)}{\operatorname{lnko}(o_p(a), 2)} = \frac{6}{\operatorname{lnko}(6, 2)} = \frac{6}{2} = \mathbf{3}. \quad \blacksquare$$

---

### 2. bizonyítás (közvetlen köbre emeléssel, a hatványrend-képlet nélkül)

Az 1. pontban kapott $a^3 \equiv -1 \pmod p$ és $a^2 - a + 1 \equiv 0 \pmod p$ kongruenciák ismeretében emeljük köbre az $(a - 1)$ számot:
$$(a - 1)^3 = a^3 - 3a^2 + 3a - 1 = (a^3 + 1) - 3(a^2 - a + 1) + 1 \equiv 0 - 3 \cdot 0 + 1 = 1 \pmod p.$$
Mivel $(a - 1)^3 \equiv 1 \pmod p$, a rend alaptulajdonsága szerint $o_p(a - 1) \mid 3$. Mivel a $3$ prímszám, csak $o_p(a - 1) = 1$ vagy $o_p(a - 1) = 3$ lehetséges.
- Ha $o_p(a - 1) = 1$ lenne, akkor $a - 1 \equiv 1 \pmod p \implies a \equiv 2 \pmod p$ lenne. Ezt behelyettesítve az $a^2 - a + 1 \equiv 0 \pmod p$ kongruenciába: $2^2 - 2 + 1 = 3 \equiv 0 \pmod p$, azaz $p \mid 3$ adódna, ami ellentmond a $p > 3$ feltételnek!
Tehát $o_p(a - 1) \neq 1$, vagyis **$o_p(a - 1) = 3$**. $\blacksquare$

::: elmelet
**Elméleti háttér — a $3$. és a $6$. körosztási polinom kapcsolata $\mathbb{Z}_p$-ben.**

Az $x^6 - 1$ polinom felbontása irreducibilis körosztási polinomokra:
$$x^6 - 1 = \Phi_1(x)\Phi_2(x)\Phi_3(x)\Phi_6(x) = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1).$$
Egy $p > 3$ prímszám esetén (mivel $p \nmid 6$, a gyökök nem esnek egybe modulo $p$):
- Egy elem rendje pontosan akkor $1$, ha gyöke $\Phi_1(x) = x - 1$-nek;
- pontosan akkor $2$, ha gyöke $\Phi_2(x) = x + 1$-nek;
- pontosan akkor $3$, ha gyöke $\Phi_3(x) = x^2 + x + 1$-nek;
- pontosan akkor $6$, ha gyöke $\Phi_6(x) = x^2 - x + 1$-nek!
Mivel $\Phi_3(x - 1) = (x - 1)^2 + (x - 1) + 1 = x^2 - x + 1 = \Phi_6(x)$, egy $a$ elem pontosan akkor gyöke $\Phi_6$-nak ($o_p(a) = 6$), ha $b = a - 1$ gyöke $\Phi_3$-nak ($o_p(a - 1) = 3$)! (Komplex számsíkon: a szabályos hatszög $\zeta_6 = e^{i\pi/3} = \frac{1 + i\sqrt{3}}{2}$ csúcsából $1$-et kivonva a $\zeta_6 - 1 = \frac{-1 + i\sqrt{3}}{2} = e^{2\pi i/3} = \zeta_3$ harmadik egységgyököt kapjuk!)
:::

---

## 12. feladat

Legyen $p > 2$ prím és $(a, p) = 1$. Igazoljuk, hogy $o_p(a)$ pontosan akkor páros, ha létezik olyan $s$, amelyre $a^s \equiv -1 \pmod{p}$.

**Megoldás.**

Az ekvivalencia mindkét irányát külön-külön bizonyítjuk.

### 1. irány ($\implies$): Ha $o_p(a)$ páros, akkor létezik $s$, amelyre $a^s \equiv -1 \pmod p$
Tegyük fel, hogy $o_p(a)$ páros szám, azaz $o_p(a) = 2k$ valamely $k \ge 1$ pozitív egészre.
Válasszuk a keresett kitevőt a rend felének: legyen **$s = k = \frac{o_p(a)}{2}$**!
- Egyrészt $a^{2k} \equiv 1 \pmod p$, tehát:
  $$\left(a^k\right)^2 - 1 = \left(a^k - 1\right)\left(a^k + 1\right) \equiv 0 \pmod p.$$
  Mivel $p$ prímszám, $p \mid (a^k - 1)$ vagy $p \mid (a^k + 1)$.
- Másrészt $1 \le k < 2k = o_p(a)$, így a rend minimalitása miatt $a^k \not\equiv 1 \pmod p$, vagyis $p \nmid (a^k - 1)$.
- Ezért szükségszerűen a második tényező osztható $p$-vel: $p \mid (a^k + 1)$, azaz:
  $$a^k \equiv -1 \pmod p.$$
Tehát az $s = k = \frac{o_p(a)}{2}$ kitevőre valóban teljesül a kongruencia.

---

### 2. irány ($\impliedby$): Ha létezik $s$, amelyre $a^s \equiv -1 \pmod p$, akkor $o_p(a)$ páros
Tegyük fel, hogy valamely $s$ egészre $a^s \equiv -1 \pmod p$, és jelölje $t = o_p(a)$ az $a$ rendjét modulo $p$.
1. Emeljük négyzetre az $a^s \equiv -1 \pmod p$ kongruencia mindkét oldalát:
   $$a^{2s} = (a^s)^2 \equiv (-1)^2 = 1 \pmod p.$$
2. A rend alaptétele szerint (1. feladat elméleti háttere):
   $$a^{2s} \equiv 1 \pmod p \quad \Longrightarrow \quad t \mid 2s, \qquad \text{azaz } o_p(a) \mid 2s.$$
3. Tegyük fel **indirekt módon**, hogy $t = o_p(a)$ **páratlan**!
   - Ha $t$ páratlan, akkor $\operatorname{lnko}(t, 2) = 1$.
   - Mivel $t \mid 2s$ és $\operatorname{lnko}(t, 2) = 1$, az euklideszi lemma szerint $t$-nek osztania kell $s$-et is:
     $$t \mid s.$$
   - Ha azonban $t = o_p(a) \mid s$, akkor a rend alaptétele szerint:
     $$a^s \equiv 1 \pmod p.$$
   - Ezt összevetve a feladat $a^s \equiv -1 \pmod p$ feltételével:
     $$1 \equiv -1 \pmod p \implies p \mid (1 - (-1)) = 2,$$
     ami **ellentmond** annak, hogy $p > 2$ páratlan prímszám!
4. Az indirekt feltevés tehát hamis volt, vagyis $o_p(a)$ szükségszerűen **páros**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a $-1$ mint egyetlen $2$-odrendű elem $\mathbb{Z}_p^\times$-ben, és következménye az $a^n + 1$ alakú számok prímosztóira.**

**1. Pontosan mely $s$ kitevőkre teljesül $a^s \equiv -1 \pmod p$, ha $o_p(a) = 2k$?**
Mivel $a^k \equiv -1 \pmod p$, bármely $s$ kitevőre:
$$a^s \equiv -1 \equiv a^k \pmod p \iff a^{s - k} \equiv 1 \pmod p \iff 2k = o_p(a) \mid (s - k) \iff s \equiv k \pmod{2k}.$$
Tehát az $a^s \equiv -1 \pmod p$ kongruenciát pontosan a félrend ($k$) **páratlan többszörösei**, $s = (2m + 1)k$ elégítik ki!

**2. Fontos számelméleti alkalmazás ($a^{2^r} + 1$ és a Fermat-számok prímosztói):**
*Tétel:* Ha egy $p > 2$ páratlan prím osztja az $a^{2^r} + 1$ számot ($r \ge 1$), akkor $o_p(a) = 2^{r+1}$, és így $2^{r+1} \mid (p - 1)$, azaz $p = m \cdot 2^{r+1} + 1$ alakú!
*Bizonyítás:* A $p \mid (a^{2^r} + 1)$ feltétel szerint $a^{2^r} \equiv -1 \pmod p$, és négyzetre emelve $a^{2^{r+1}} \equiv 1 \pmod p$. Így $o_p(a) \mid 2^{r+1}$, de $o_p(a) \nmid 2^r$ (hiszen $a^{2^r} \equiv -1 \not\equiv 1 \pmod p$). A $2^{r+1}$ egyetlen olyan osztója, amely nem osztja $2^r$-t, maga a $2^{r+1}$, tehát $o_p(a) = 2^{r+1} \mid \varphi(p) = p - 1$. $\blacksquare$
:::

---

## 13. feladat

Legyen $p > 2$ prímszám. Igazoljuk, hogy ha $a$ és $b$ is primitív gyök modulo $p$, akkor a szorzatuk $ab$ biztosan nem lehet primitív gyök modulo $p$.

**Megoldás.**

Két különböző, egyaránt nagyon világos bizonyítást adunk:

### 1. bizonyítás (a $\frac{p-1}{2}$-edik hatvánnyal / kvadratikus maradékokkal)
1. Mivel $a$ és $b$ is primitív gyök modulo $p$, a 7. feladatban bizonyított tétel (illetve az Euler-kritérium) szerint egyikük sem lehet kvadratikus maradék modulo $p$, ezért mindkettő $\frac{p-1}{2}$-edik hatványa $-1$-gyel kongruens modulo $p$:
   $$a^{\frac{p-1}{2}} \equiv -1 \pmod p \qquad \text{és} \qquad b^{\frac{p-1}{2}} \equiv -1 \pmod p.$$
2. Emeljük az $ab$ szorzatot a $\frac{p-1}{2}$-edik hatványra modulo $p$:
   $$(ab)^{\frac{p-1}{2}} = a^{\frac{p-1}{2}} \cdot b^{\frac{p-1}{2}} \equiv (-1) \cdot (-1) = +1 \pmod p.$$
3. Mivel $(ab)^{\frac{p-1}{2}} \equiv 1 \pmod p$, a rend alaptulajdonsága szerint az $ab$ szorzat rendje osztja $\frac{p-1}{2}$-t, így legfeljebb $\frac{p-1}{2}$:
   $$o_p(ab) \le \frac{p - 1}{2} < p - 1 = \varphi(p).$$
   Tehát $o_p(ab) \neq p - 1$, vagyis az **$ab$ szorzat biztosan nem primitív gyök** modulo $p$ (sőt, az Euler-kritérium szerint $ab$ mindig kvadratikus maradék modulo $p$!). $\blacksquare$

---

### 2. bizonyítás (diszkrét logaritmus / indexek paritása segítségével)
Rögzítsünk egy $g$ primitív gyököt modulo $p$ (pl. magát $g = a$-t), és írjuk fel $a$-t és $b$-t a $g$ hatványaiként:
$$a \equiv g^k \pmod p \qquad \text{és} \qquad b \equiv g^\ell \pmod p.$$
- Mivel $a$ és $b$ primitív gyökök modulo $p$, a 2. feladat elméleti hátterében bizonyított tétel szerint:
  $$\operatorname{lnko}(k, p - 1) = 1 \qquad \text{és} \qquad \operatorname{lnko}(\ell, p - 1) = 1.$$
- Mivel $p > 2$ páratlan prím, a $p - 1$ szám **páros** ($2 \mid p - 1$). Egy szám csak úgy lehet relatív prím a páros $(p - 1)$-hez, ha maga a szám **páratlan**! Tehát $k$ is páratlan és $\ell$ is páratlan.
- Ekkor az $ab \equiv g^{k+\ell} \pmod p$ szorzat kitevője (indexe) két páratlan szám összegeként **páros**: $2 \mid (k + \ell)$.
- Mivel $2 \mid (k + \ell)$ és $2 \mid (p - 1)$, azért $\operatorname{lnko}(k + \ell, p - 1) \ge 2 > 1$, tehát $ab \equiv g^{k+\ell}$ **nem lehet primitív gyök** modulo $p$. $\blacksquare$

::: elmelet
**Elméleti háttér — a kvadratikus maradékok és nemmaradékok előjelszabálya ($\mathbb{Z}_p^\times / Q_p \cong \{+1, -1\}$).**

A Legendre-szimbólum $\chi_p \colon \mathbb{Z}_p^\times \to \{+1, -1\}$, $x \mapsto \left(\frac{x}{p}\right)$ egy szürjektív csoporthomomorfizmus, amelynek magtere a kvadratikus maradékok $Q_p$ részcsoportja ($|Q_p| = \frac{p-1}{2}$), mellékosztálya pedig a kvadratikus nemmaradékok $N_p$ halmaza ($|N_p| = \frac{p-1}{2}$).
A $\left(\frac{xy}{p}\right) = \left(\frac{x}{p}\right)\left(\frac{y}{p}\right)$ multiplikativitás miatt a kvadratikus maradékok (KM, $+1$) és nemmaradékok (KNM, $-1$) szorzása pontosan úgy viselkedik, mint a pozitív és negatív számok szorzása:
- $\text{KM} \cdot \text{KM} = \text{KM}$ ($(+1)\cdot(+1) = +1$),
- $\text{KM} \cdot \text{KNM} = \text{KNM}$ ($(+1)\cdot(-1) = -1$),
- **$\text{KNM} \cdot \text{KNM} = \text{KM}$** ($(-1)\cdot(-1) = +1$).

Mivel minden primitív gyök kvadratikus nemmaradék ($\text{PG} \subseteq \text{KNM}$), bármely két primitív gyök (sőt bármely páros sok primitív gyök!) szorzata kvadratikus maradék ($\text{KNM} \cdot \text{KNM} = \text{KM}$), így a $\frac{p-1}{2}$ elemű $Q_p$ részcsoportba esik, tehát soha nem lehet primitív gyök!
:::

---

## 14. feladat

Adjunk meg egy primitív gyököt modulo $343$ és egy olyan számot is, ami modulo $7$ primitív gyök, de modulo $343$ nem.

**Megoldás.**

Először írjuk fel a modulus prímhatvány alakját és az Euler-függvény értékét:
$$343 = 7^3, \qquad \varphi(343) = \varphi(7^3) = 7^3 - 7^2 = 343 - 49 = 294 = 2 \cdot 3 \cdot 7^2, \qquad \varphi(7) = 6 = 2 \cdot 3.$$
Modulo $7$ két primitív gyök van ($\varphi(\varphi(7)) = \varphi(6) = 2$): a **$3$** és az **$5$** (mert $3^2 \equiv 2,\ 3^3 \equiv 6 \equiv -1 \pmod 7$ és $5 \equiv -2,\ 5^2 \equiv 4,\ 5^3 \equiv -1 \pmod 7$).
Mivel bármely modulo $343$ vett primitív gyöknek modulo $7$ is primitív gyöknek kell lennie, a keresett számoknak $3 \text{ vagy } 5 \pmod 7$ alakúaknak kell lenniük!

---

### 1. Primitív gyök modulo $343$: $g = 3$

**Igazoljuk, hogy $o_{343}(3) = 294 = \varphi(343)$:**
- Mivel $3^{o_{343}(3)} \equiv 1 \pmod{343} \implies 3^{o_{343}(3)} \equiv 1 \pmod 7$, az $o_7(3) = 6$ rendnek osztania kell $o_{343}(3)$-at:
  $$6 \mid o_{343}(3) \qquad \text{és} \qquad o_{343}(3) \mid 294 = 6 \cdot 7^2.$$
  Ezért $o_{343}(3)$ csak $6$, $42 = 6 \cdot 7$ vagy $294 = 6 \cdot 7^2$ lehet! Elég tehát megmutatnunk, hogy $3^{42} \not\equiv 1 \pmod{343}$ (ami automatikusan magában foglalja $3^6 \not\equiv 1 \pmod{343}$-at is).
- Számítsuk ki először $3^6$-t:
  $$3^6 = 729 = 2 \cdot 343 + 43 = 1 + 728 = 1 + 7 \cdot 104 \equiv 1 + 42 = 1 + 6 \cdot 7 \pmod{343}.$$
- Emeljük a $3^6 \equiv 1 + 6 \cdot 7 \pmod{343}$ kongruenciát a $7$-edik hatványra a binomiális tétellel!
  Vegyük észre, hogy $(1 + 6 \cdot 7)^7$ kifejtésében a $j = 2$-edik tag $\binom{7}{2}(6 \cdot 7)^2 = 21 \cdot 36 \cdot 49 = 3 \cdot 36 \cdot 7^3 = 108 \cdot 343 \equiv 0 \pmod{343}$, és minden $j \ge 3$ tagban is szerepel $7^j \ge 7^3 = 343$ szorzótényező!
  Így modulo $343$ csak az első két tag ($j = 0$ és $j = 1$) marad:
  $$3^{42} = \left(3^6\right)^7 \equiv (1 + 6 \cdot 7)^7 \equiv 1 + \binom{7}{1} \cdot (6 \cdot 7) + 0 = 1 + 6 \cdot 49 = 1 + 294 = 295 \not\equiv 1 \pmod{343}.$$
- Mivel $3^{42} \not\equiv 1 \pmod{343}$, a rend csak a $294$ lehet: **$o_{343}(3) = 294$, tehát a $3$ primitív gyök modulo $343$**!

---

### 2. Olyan szám, amely modulo $7$ primitív gyök, de modulo $343$ NEM primitív gyök: $a = 19$ (vagy $a = 31$, illetve $a = 324$)

**1. konstrukció ($a = 19$, amelynek rendje modulo $343$ csupán $6$):**
- **Modulo $7$:** $19 = 2 \cdot 7 + 5 \equiv 5 \pmod 7$. Mivel az $5$ primitív gyök modulo $7$ ($o_7(5) = 6$), ezért **$19$ primitív gyök modulo $7$**.
- **Modulo $343$:** Számítsuk ki a $19$ első három hatványát modulo $343$:
  $$19^2 = 361 = 343 + 18 \equiv 18 \pmod{343},$$
  $$19^3 = 19^2 \cdot 19 \equiv 18 \cdot 19 = 342 = 343 - 1 \equiv -1 \pmod{343}!$$
  Emeljük négyzetre a $19^3 \equiv -1 \pmod{343}$ kongruenciát:
  $$19^6 = (19^3)^2 \equiv (-1)^2 = 1 \pmod{343}.$$
  Tehát $o_{343}(19) = 6 < 294 = \varphi(343)$, vagyis **$19$ nem primitív gyök modulo $343$**!

**2. szisztematikus konstrukció a $g = 3$ primitív gyökből ($a = 3^{49} \bmod 343 = 31$):**
Mivel $g = 3$ primitív gyök modulo $343$, bármely $k$ kitevőre az $a = 3^k$ elem rendje modulo $343$: $o_{343}(3^k) = \frac{294}{\operatorname{lnko}(294, k)}$, modulo $7$ pedig $o_7(3^k) = \frac{6}{\operatorname{lnko}(6, k)}$.
Ha tehát **$k = 7$** (vagy **$k = 49$**)-et választunk, akkor $\operatorname{lnko}(6, k) = 1$, így $a = 3^k$ **modulo $7$ primitív gyök** ($3^7 \equiv 3 \pmod 7$), viszont $\operatorname{lnko}(294, 7) = 7 > 1$, így modulo $343$ a rendje csak $294 / 7 = 42 < 294$ (illetve $k = 49$-re $294/49 = 6 < 294$, és $3^{49} \equiv 3 \cdot (3^6)^8 \equiv 31 \pmod{343}$)!

::: elmelet
**Elméleti háttér és bizonyítás — primitív gyökök felemelése $p$-ről $p^2$-re és $p^k$-ra (Hensel-felemelés).**

**Tétel (Primitív gyökök prímhatvány modulusokra):** *Legyen $p > 2$ páratlan prímszám, és legyen $g$ egy primitív gyök modulo $p$ ($o_p(g) = p - 1$).*
1. *A $g$ szám **pontosan akkor** primitív gyök modulo $p^2$, ha:*
   $$g^{p-1} \not\equiv 1 \pmod{p^2}.$$
   *Ha pedig $g^{p-1} \equiv 1 \pmod{p^2}$ lenne, akkor a $g' = g + p$ szám (amely modulo $p$ kongruens $g$-vel, tehát szintén primitív gyök modulo $p$) már garantáltan primitív gyök modulo $p^2$!*
2. *Ha $g$ primitív gyök modulo $p^2$, akkor $g$ automatikusan **minden $k \ge 2$ kitevőre primitív gyök modulo $p^k$ is**!*

**Teljes bizonyítás:**
1. *Az $m = p^2$ eset:* Mivel $g^{o_{p^2}(g)} \equiv 1 \pmod{p^2} \implies g^{o_{p^2}(g)} \equiv 1 \pmod p$, azért $(p - 1) = o_p(g) \mid o_{p^2}(g)$. Másrészt $o_{p^2}(g) \mid \varphi(p^2) = p(p - 1)$. Mivel $p$ prím, $o_{p^2}(g)$ csak $(p - 1)$ vagy $p(p - 1)$ lehet!
   Tehát $o_{p^2}(g) = p(p - 1) \iff o_{p^2}(g) \neq p - 1 \iff g^{p-1} \not\equiv 1 \pmod{p^2}$.
   Ha $g^{p-1} \equiv 1 \pmod{p^2}$ lenne, akkor a binomiális tétellel modulo $p^2$:
   $$(g + p)^{p-1} \equiv g^{p-1} + (p - 1) g^{p-2} p \equiv 1 - p \cdot g^{p-2} \not\equiv 1 \pmod{p^2} \qquad (\text{mert } p \nmid g^{p-2}),$$
   így $g + p$ már biztosan primitív gyök modulo $p^2$!
2. *Felemelés $p^2$-ről $p^k$-ra ($k \ge 3$):* Tegyük fel, hogy $g$ primitív gyök modulo $p^2$, azaz $g^{p-1} = 1 + c_1 p$, ahol **$p \nmid c_1$**.
   Indukcióval belátjuk minden $m \ge 1$-re, hogy:
   $$g^{(p-1)p^{m-1}} = 1 + c_m p^m, \qquad \text{ahol } p \nmid c_m!$$
   ($m = 1$-re igaz. Ha $m$-re igaz, akkor $p$-edik hatványra emelve a binomiális tétellel:
   $$g^{(p-1)p^m} = (1 + c_m p^m)^p = 1 + \binom{p}{1} c_m p^m + \binom{p}{2} c_m^2 p^{2m} + \dots = 1 + p^{m+1}\underbrace{\left(c_m + \frac{p-1}{2} c_m^2 p^m + \dots\right)}_{c_{m+1} \equiv c_m \not\equiv 0 \pmod p},$$
   mivel $p > 2$ páratlan prím esetén $\binom{p}{2} p^{2m} = \frac{p-1}{2} p^{2m+1}$ és $2m + 1 \ge m + 2$ minden $m \ge 1$-re!)
   Alkalmazzuk ezt $m = k - 1$-re: $g^{(p-1)p^{k-2}} = 1 + c_{k-1} p^{k-1} \not\equiv 1 \pmod{p^k}$ (mivel $p \nmid c_{k-1}$).
   Mivel $(p - 1) \mid o_{p^k}(g) \mid (p - 1)p^{k-1}$, az $o_{p^k}(g)$ rend $(p - 1)p^j$ alakú ($0 \le j \le k - 1$), és mivel $j = k - 2$-re még nem ad $1$-et modulo $p^k$, szükségszerűen $j = k - 1$, azaz $o_{p^k}(g) = (p - 1)p^{k-1} = \varphi(p^k)$! $\blacksquare$
:::

---

## 15. feladat

Oldjuk meg az alábbi kongruenciákat:

(1) $5x^2 + 4x + 6 \equiv 0 \pmod{11}$,

(2) $3x^2 + 7x \equiv 2 \pmod{13}$,

(3) $5x^{31} + 2x^3 + 7x \equiv 0 \pmod{29}$,

(4) $3x^{15} + 4x + 2 \equiv 0 \pmod{17}$.

**Megoldás.**

### (1) $5x^2 + 4x + 6 \equiv 0 \pmod{11}$
- Ez egy másodfokú kongruencia a $p = 11$ prímmodulusra ($11 \nmid 5$).
- Számítsuk ki a diszkriminánst modulo $11$:
  $$D = b^2 - 4ac = 4^2 - 4 \cdot 5 \cdot 6 = 16 - 120 = -104 = -10 \cdot 11 + 6 \equiv 6 \pmod{11}.$$
- Vizsgáljuk meg a 9. feladat alapján, hogy a $D \equiv 6 \pmod{11}$ kvadratikus maradék-e modulo $11$:
  $$\left(\frac{6}{11}\right) = \left(\frac{2}{11}\right)\left(\frac{3}{11}\right) = (-1) \cdot \left(-\left(\frac{11}{3}\right)\right) = (-1) \cdot \left(-\left(\frac{2}{3}\right)\right) = (-1) \cdot \big(-(-1)\big) = -1$$
  (mivel $11 \equiv 3 \pmod 8 \implies \left(\frac{2}{11}\right) = -1$, továbbá $11 \equiv 3 \pmod 4$ és $3 \equiv 3 \pmod 4$).
  *(Közvetlen felsorolással is: modulo $11$ a négyzetszámok $0^2 = 0,\ (\pm 1)^2 = 1,\ (\pm 2)^2 = 4,\ (\pm 3)^2 = 9,\ (\pm 4)^2 \equiv 5,\ (\pm 5)^2 \equiv 3$, a $6$ nem szerepel köztük.)*
- A megoldások száma $1 + \left(\frac{6}{11}\right) = 1 - 1 = 0$, tehát a kongruenciának **nincs megoldása**.

---

### (2) $3x^2 + 7x \equiv 2 \pmod{13}$
- Rendezzük nullára a másodfokú kongruenciát ($p = 13$ prím, $13 \nmid 3$):
  $$3x^2 + 7x - 2 \equiv 0 \pmod{13}.$$
- Számítsuk ki a diszkriminánst modulo $13$:
  $$D = b^2 - 4ac = 7^2 - 4 \cdot 3 \cdot (-2) = 49 + 24 = 73 = 5 \cdot 13 + 8 \equiv 8 \pmod{13}.$$
- Számítsuk ki a $\left(\frac{8}{13}\right)$ Legendre-szimbólumot:
  $$\left(\frac{8}{13}\right) = \left(\frac{4 \cdot 2}{13}\right) = \left(\frac{2^2}{13}\right)\left(\frac{2}{13}\right) = 1 \cdot \left(\frac{2}{13}\right) = -1,$$
  mivel $13 = 8 \cdot 1 + 5 \equiv 5 \pmod 8$.
- A megoldások száma $1 + \left(\frac{8}{13}\right) = 1 - 1 = 0$, tehát a kongruenciának **nincs megoldása**.

---

### (3) $5x^{31} + 2x^3 + 7x \equiv 0 \pmod{29}$
A modulus $p = 29$ prímszám, ezért $\varphi(29) = 28$. Válasszuk szét a vizsgálatot két esetre aszerint, hogy $29 \mid x$ vagy $29 \nmid x$:
1. **1. eset: $x \equiv 0 \pmod{29}$.**
   Behelyettesítve: $5 \cdot 0^{31} + 2 \cdot 0^3 + 7 \cdot 0 = 0 \equiv 0 \pmod{29}$, tehát az **$x \equiv 0 \pmod{29}$ megoldás**!
2. **2. eset: $x \not\equiv 0 \pmod{29}$ ($\operatorname{lnko}(x, 29) = 1$).**
   Ekkor a kis Fermat-tétel szerint $x^{28} \equiv 1 \pmod{29}$, így a $31$-edik hatvány redukálható:
   $$x^{31} = x^{28} \cdot x^3 \equiv 1 \cdot x^3 = x^3 \pmod{29}.$$
   Ezt behelyettesítve a kongruenciába:
   $$5x^3 + 2x^3 + 7x = 7x^3 + 7x = 7x(x^2 + 1) \equiv 0 \pmod{29}.$$
   Mivel $29$ prím, $29 \nmid 7$ és ebben az esetben $29 \nmid x$, leoszthatunk $7x$-szel:
   $$x^2 + 1 \equiv 0 \pmod{29} \quad \Longleftrightarrow \quad x^2 \equiv -1 \pmod{29}.$$
   Mivel $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 4$, azért $\left(\frac{-1}{29}\right) = +1$, tehát van két megoldás!
   Keressük meg azt a számot, amelynek négyzete $-1 \equiv 28 \pmod{29}$ (vagyis $x^2 = 29k - 1$):
   - $k = 1$: $28$ (nem négyzet),
   - $k = 2$: $57$ (nem négyzet),
   - $k = 5$: $5 \cdot 29 - 1 = 144 = 12^2$!
   Tehát $x \equiv \pm 12 \pmod{29}$, azaz $x \equiv 12 \pmod{29}$ és $x \equiv -12 \equiv 17 \pmod{29}$.

Az összes megoldás:
$$\mathbf{x \equiv 0,\ 12,\ 17 \pmod{29}}.$$

---

### (4) $3x^{15} + 4x + 2 \equiv 0 \pmod{17}$
A modulus $p = 17$ prímszám, így a kis Fermat-tétel kitevője $p - 1 = 16$.
1. Ellenőrizzük az $x \equiv 0 \pmod{17}$ esetet: behelyettesítve $0 + 0 + 2 = 2 \not\equiv 0 \pmod{17}$, tehát **$x \equiv 0 \pmod{17}$ nem megoldás**.
2. Mivel minden esetleges megoldásra $\operatorname{lnko}(x, 17) = 1$, a kongruencia mindkét oldalát **$x$-szel megszorozva ekvivalens kongruenciát kapunk** (és ezzel a $15$-ödik hatványból éppen a kis Fermat-tételhez illeszkedő $16$-odik hatványt csinálunk!):
   $$3x^{16} + 4x^2 + 2x \equiv 0 \pmod{17}.$$
3. A kis Fermat-tétel szerint minden $x \not\equiv 0 \pmod{17}$-re $x^{16} \equiv 1 \pmod{17}$, így a kongruencia másodfokúvá egyszerűsödik:
   $$4x^2 + 2x + 3 \equiv 0 \pmod{17}.$$
4. Számítsuk ki a másodfokú kongruencia diszkriminánsát modulo $17$:
   $$D = b^2 - 4ac = 2^2 - 4 \cdot 4 \cdot 3 = 4 - 48 = -44 = -3 \cdot 17 + 7 \equiv 7 \pmod{17}.$$
5. Vizsgáljuk a $\left(\frac{7}{17}\right)$ Legendre-szimbólumot (mivel $17 \equiv 1 \pmod 4$, nincs előjelváltás):
   $$\left(\frac{7}{17}\right) = +\left(\frac{17}{7}\right) = \left(\frac{3}{7}\right) = -\left(\frac{7}{3}\right) = -\left(\frac{1}{3}\right) = -1$$
   (ahol a $3 \leftrightarrow 7$ megfordításnál $3 \equiv 3 \pmod 4$ és $7 \equiv 3 \pmod 4$ miatt előjelváltás történt).
- Mivel $\left(\frac{D}{17}\right) = -1$, a másodfokú kongruenciának — és vele együtt az eredeti 15-ödfokú kongruenciának is — **nincs megoldása**.

::: elmelet
**Elméleti háttér és bizonyítás — polinomkongruenciák fokszámcsökkentése a kis Fermat-tétellel és négyzetgyökvonás modulo $p$.**

**1. A fokszámcsökkentés általános elve ($\bmod\ p$):**
A 10. feladatsor 7. feladatánál bizonyítottuk, hogy a $\mathbb{Z}_p$ test minden elemére $x^p \equiv x \pmod p$ (és minden nem nulla elemére $x^{p-1} \equiv 1 \pmod p$).
- Ezért bármely $f(x) \equiv 0 \pmod p$ polinomkongruenciában minden $x^k$ ($k \ge p$) hatvány helyére beírhatjuk az $x^{k - (p-1)}$ hatványt (vagyis $f(x)$ maradékosan elosztható $(x^p - x)$-szel), így **minden modulo $p$ polinomkongruencia ekvivalens egy legfeljebb $(p - 1)$-edfokú polinomkongruenciával**!
- Ráadásul ha egy tagban a kitevő $(p - 2)$ (mint a (4) feladatban az $x^{15} = x^{17-2}$), vagy $(p - 3)$, akkor az $x \not\equiv 0 \pmod p$ feltevés mellett $x$-szel (illetve $x^2$-tel) **megszorozva** az egész kongruenciát, a magas fokú tag $x^{p-1} \equiv 1 \pmod p$ konstanssá válik!

**2. Tétel (Explicit négyzetgyökvonó képlet $p \equiv 3 \pmod 4$ alakú prímekre):**
*Ha $p = 4k + 3$ alakú prímszám, és $a$ kvadratikus maradék modulo $p$ ($\left(\frac{a}{p}\right) = +1$), akkor az $x^2 \equiv a \pmod p$ kongruencia két megoldása próbálgatás nélkül, közvetlen hatványozással felírható:*
$$x_{1,2} \equiv \pm a^{\frac{p+1}{4}} = \pm a^{k+1} \pmod p.$$
*Bizonyítás:* Mivel $p = 4k + 3$, a $\frac{p+1}{4} = k + 1$ kitevő egész szám. Emeljük négyzetre a megadott $x = \pm a^{\frac{p+1}{4}}$ értéket, és használjuk az Euler-kritériumot ($a^{\frac{p-1}{2}} \equiv \left(\frac{a}{p}\right) = +1 \pmod p$):
$$x^2 \equiv \left(\pm a^{\frac{p+1}{4}}\right)^2 = a^{\frac{p+1}{2}} = a^{\frac{p-1}{2} + 1} = a^{\frac{p-1}{2}} \cdot a \equiv (+1) \cdot a = a \pmod p. \quad \blacksquare$$
:::

---

## 16. feladat

Számítsuk ki az
$$\left(\frac{1}{p}\right), \ \left(\frac{2}{p}\right), \ \dots, \ \left(\frac{p-1}{p}\right)$$
Legendre-szimbólumok összegét és szorzatát.

**Megoldás.**

A Legendre-szimbólum definíciója szerint $p > 2$ páratlan prímszám.
Az $\{1, 2, \dots, p - 1\}$ redukált maradékrendszer $p - 1$ darab eleme közül pontosan a fele, azaz $\frac{p-1}{2}$ darab elem kvadratikus maradék modulo $p$ (ezekre $\left(\frac{k}{p}\right) = +1$), a másik fele, azaz $\frac{p-1}{2}$ darab elem pedig kvadratikus nemmaradék modulo $p$ (ezekre $\left(\frac{k}{p}\right) = -1$).

### 1. Az összeg kiszámítása
Mivel a $(p - 1)$ tagú összegben pontosan $\frac{p-1}{2}$ darab $(+1)$ és pontosan $\frac{p-1}{2}$ darab $(-1)$ szerepel, ezek páronként kiejtik egymást:
$$\sum_{k=1}^{p-1} \left(\frac{k}{p}\right) = \frac{p - 1}{2} \cdot (+1) + \frac{p - 1}{2} \cdot (-1) = \mathbf{0}.$$

### 2. A szorzat kiszámítása
**1. módszer (a $+1$-ek és $-1$-ek darabszámával):**
A szorzatban $\frac{p-1}{2}$ darab $(+1)$ és $\frac{p-1}{2}$ darab $(-1)$ tényezőt szorzunk össze:
$$\prod_{k=1}^{p-1} \left(\frac{k}{p}\right) = (+1)^{\frac{p-1}{2}} \cdot (-1)^{\frac{p-1}{2}} = \mathbf{(-1)^{\frac{p-1}{2}}} = \begin{cases} \mathbf{+1}, & \text{ha } p \equiv 1 \pmod 4, \\ \mathbf{-1}, & \text{ha } p \equiv 3 \pmod 4. \end{cases}$$

**2. módszer (a Legendre-szimbólum multiplikativitásával és a Wilson-tétellel):**
A multiplikativitás ($\prod \left(\frac{k}{p}\right) = \left(\frac{\prod k}{p}\right)$) és a **Wilson-tétel** ($(p - 1)! \equiv -1 \pmod p$) alapján:
$$\prod_{k=1}^{p-1} \left(\frac{k}{p}\right) = \left(\frac{1 \cdot 2 \cdots (p - 1)}{p}\right) = \left(\frac{(p - 1)!}{p}\right) = \left(\frac{-1}{p}\right) = \mathbf{(-1)^{\frac{p-1}{2}}}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — miért van pontosan $\frac{p-1}{2}$ kvadratikus maradék és $\frac{p-1}{2}$ nemmaradék modulo $p$, és a karakterortogonalitási bizonyítás.**

**1. Tétel:** *Bármely $p > 2$ páratlan prím esetén az $\{1, 2, \dots, p - 1\}$ redukált maradékok között pontosan $\frac{p-1}{2}$ darab kvadratikus maradék és pontosan $\frac{p-1}{2}$ darab kvadratikus nemmaradék van, mégpedig a kvadratikus maradékokat az*
$$1^2,\ 2^2,\ 3^2,\ \dots,\ \left(\frac{p - 1}{2}\right)^2 \pmod p$$
*számok adják páronként inkongruens maradékokként.*

**Bizonyítás:**
Mivel $p \mid x \iff p \mid x^2$, a nem nulla kvadratikus maradékok pontosan az $x \in \{1, 2, \dots, p - 1\}$ elemek $x^2 \bmod p$ négyzeteiként állnak elő. Vizsgáljuk meg, mikor ad két elem, $x, y \in \{1, 2, \dots, p - 1\}$ azonos négyzetet modulo $p$:
$$x^2 \equiv y^2 \pmod p \iff p \mid (x^2 - y^2) = (x - y)(x + y) \iff p \mid (x - y) \text{ vagy } p \mid (x + y).$$
Mivel $1 \le x, y \le p - 1$, azért $-(p - 2) \le x - y \le p - 2$ és $2 \le x + y \le 2p - 2$, tehát:
- $p \mid (x - y) \iff x = y$;
- $p \mid (x + y) \iff x + y = p \iff y = p - x$.
Továbbá mivel $p$ páratlan, $x = p - x \iff 2x = p$ egyetlen egész $x$-re sem teljesülhet!
Ez azt jelenti, hogy a $p - 1$ darab redukált maradék pontosan $\frac{p-1}{2}$ darab kételemű $\{x, p - x\}$ párra ($x = 1, 2, \dots, \frac{p-1}{2}$) oszlik: egy pár két eleme ugyanazt a négyzetet adja ($x^2 \equiv (p - x)^2 \pmod p$), különböző párok elemei pedig **páronként különböző** négyzeteket adnak!
Így a különböző nem nulla kvadratikus maradékok száma pontosan $\frac{p-1}{2}$, a fennmaradó $(p - 1) - \frac{p-1}{2} = \frac{p-1}{2}$ darab elem pedig kvadratikus nemmaradék. $\blacksquare$

**2. Elegáns algebrai bizonyítás a $\sum_{k=1}^{p-1} \left(\frac{k}{p}\right) = 0$ összegre (leszámlálás nélkül, karakterortogonalitással!):**
Jelölje $S = \sum_{k=1}^{p-1} \left(\frac{k}{p}\right)$, és válasszunk egy tetszőleges $c$ kvadratikus nemmaradékot modulo $p$ (pl. egy primitív gyököt; erre $\left(\frac{c}{p}\right) = -1$ és $\operatorname{lnko}(c, p) = 1$).
Mivel $\operatorname{lnko}(c, p) = 1$, amikor $k$ végigfut az $1, 2, \dots, p - 1$ redukált maradékrendszeren, a $c k \bmod p$ szorzatok is pontosan egyszer futnak végig az $1, 2, \dots, p - 1$ maradékokon (csupán más sorrendben)! Ezért az összeg nem változik, ha $k$ helyére $c k$-t írunk, majd kiemeljük $\left(\frac{c}{p}\right) = -1$-et:
$$S = \sum_{k=1}^{p-1} \left(\frac{c k}{p}\right) = \sum_{k=1}^{p-1} \left(\frac{c}{p}\right)\left(\frac{k}{p}\right) = \left(\frac{c}{p}\right) \sum_{k=1}^{p-1} \left(\frac{k}{p}\right) = (-1) \cdot S = -S.$$
Az $S = -S$ egyenlőségből $2S = 0 \implies \mathbf{S = 0}$! $\blacksquare$
:::

# Algebra és számelmélet – 1. ZH (2023) – megoldások

### Bsc algebra és számelmélet normál gyakorlat · Első zárthelyi (2023. október 20.)

## 1. feladat

a) Adjuk meg a $19x + 35y = 149$ egyenlet összes megoldását, majd azokat, ahol $x$ és $y$ is pozitív egész.

b) Számítsuk ki $16^{123456789123}$ osztási maradékát 36-tal osztva.

**Megoldás.**

**a) Az összes egész megoldás:**
$$\mathbf{x = 6 + 35u, \quad y = 1 - 19u \quad (u \in \mathbb{Z})}.$$
**Az egyetlen pozitív egész megoldás:**
$$\mathbf{x = 6, \quad y = 1}.$$

*Levezetés:*
1. Keressük a $19x + 35y = 1$ egyenlet megoldását a kiterjesztett euklideszi algoritmussal:
   $$\begin{aligned}
   35 &= 1 \cdot 19 + 16 \\
   19 &= 1 \cdot 16 + 3 \\
   16 &= 5 \cdot 3 + 1
   \end{aligned}$$
   Visszafelé kifejezve:
   $$1 = 16 - 5 \cdot 3 = 16 - 5(19 - 16) = 6 \cdot 16 - 5 \cdot 19 = 6(35 - 19) - 5 \cdot 19 = 6 \cdot 35 - 11 \cdot 19.$$
   Tehát $19 \cdot (-11) + 35 \cdot 6 = 1$.
2. Partikuláris megoldás keresése modulo 35 kongruenciával:
   $$19x \equiv 149 \equiv 9 \pmod{35}.$$
   Mivel $19 \cdot (-11) \equiv 1 \pmod{35}$:
   $$x \equiv 9 \cdot (-11) = -99 \equiv -99 + 3 \cdot 35 = -99 + 105 = 6 \pmod{35}.$$
   Ha $x = 6$, akkor:
   $$19 \cdot 6 + 35y = 149 \implies 114 + 35y = 149 \implies 35y = 35 \implies y = 1.$$
   Egy partikuláris megoldás tehát $x_0 = 6, y_0 = 1$.
3. Az általános megoldás:
   Mivel $\lnko(19, 35) = 1$:
   $$x = 6 + 35u, \quad y = 1 - 19u \quad (u \in \mathbb{Z}).$$
4. Pozitív egész megoldások ($x > 0, y > 0$):
   $$\begin{aligned}
   x > 0 &\iff 6 + 35u \ge 1 \iff 35u \ge -5 \iff u \ge 0, \\
   y > 0 &\iff 1 - 19u \ge 1 \iff 19u \le 0 \iff u \le 0.
   \end{aligned}$$
   Az egyetlen lehetséges egész paraméter $u = 0$, amely az $x = 6, y = 1$ megoldást adja.

---

**b) A keresett osztási maradék: $\mathbf{28}$.**

Mivel $36 = 4 \cdot 9$ és $\lnko(4, 9) = 1$, a kínai maradéktétel szerint elegendő a maradékot modulo 4 és modulo 9 meghatározni.

1. **Modulo 4:**
   Mivel $16 = 4 \cdot 4 \equiv 0 \pmod 4$, tetszőleges $N \ge 1$ pozitív egészre:
   $$16^N \equiv 0 \pmod 4.$$
2. **Modulo 9:**
   Mivel $\lnko(16, 9) = 1$, alkalmazható az Euler–Fermat-tétel. $\varphi(9) = 9(1 - 1/3) = 6$, így:
   $$16^6 \equiv 1 \pmod 9.$$
   Vizsgáljuk a kitevőt, $N = 123456789123$-at modulo 6:
   - A szám páratlan (az utolsó jegye 3), így $N \equiv 1, 3 \text{ vagy } 5 \pmod 6$.
   - A számjegyeinek összege:
     $$1+2+3+4+5+6+7+8+9+1+2+3 = 45 + 6 = 51.$$
     Mivel $3 \mid 51$, a szám osztható 3-mal: $3 \mid N$.
   - Egy szám pontosan akkor osztható 3-mal és páratlan, ha modulo 6 kongruens 3-mal:
     $$N \equiv 3 \pmod 6.$$
   Ezért:
   $$16^N \equiv 16^3 \equiv (-2)^3 = -8 \equiv 1 \pmod 9.$$
3. **Összevetés (kínai maradéktétel):**
   Olyan $X \in \{0, 1, \dots, 35\}$ maradékot keresünk, amelyre:
   $$\begin{cases} X \equiv 0 \pmod 4 \\ X \equiv 1 \pmod 9 \end{cases}$$
   A modulo 9-ben 1 maradékot adó számok $0$ és $35$ között: $1, 10, 19, 28$.
   Ezek közül néggyel csak a **28** osztható ($28 = 4 \cdot 7$).
   Tehát $16^{123456789123} \equiv 28 \pmod{36}$.

::: elmelet
**Elméleti háttér — lineáris diofantikus egyenletek és kínai maradéktétel.** Az $ax + by = c$ egyenlet pontosan akkor oldható meg egészben, ha $d = \lnko(a, b) \mid c$. Ekkor az általános megoldás $x = x_0 + \frac{b}{d}u$, $y = y_0 - \frac{a}{d}u$. Összetett modulus ($m = m_1 m_2$, relatív prím tényezőkkel) szerinti hatványozásnál a maradékot külön-külön kiszámítjuk a prímhatvány-tényezőkre (Euler–Fermat-tétellel), majd a kínai maradéktétellel egyesítjük.
:::

## 2. feladat

a) Számítsuk ki (trigonometrikus alakban) és ábrázoljuk a $-32$ komplex szám összes ötödik gyökét.

b) Ábrázoljuk azoknak a $z$ komplex számoknak a halmazát a síkon, melyekre $|z + 1| \le |\overline{z} - 1 - i|$.

**Megoldás.**

**a) A $-32$ ötödik gyökei:**
A $-32$ trigonometrikus alakja:
$$-32 = 32(\cos 180^\circ + i \sin 180^\circ) = 2^5(\cos \pi + i \sin \pi).$$
Az ötödik gyökök ($k = 0, 1, 2, 3, 4$):
$$w_k = 2\left(\cos \frac{180^\circ + 360^\circ k}{5} + i \sin \frac{180^\circ + 360^\circ k}{5}\right).$$
- $\mathbf{k = 0: \quad w_0 = 2(\cos 36^\circ + i \sin 36^\circ)}$
- $\mathbf{k = 1: \quad w_1 = 2(\cos 108^\circ + i \sin 108^\circ)}$
- $\mathbf{k = 2: \quad w_2 = 2(\cos 180^\circ + i \sin 180^\circ) = -2}$
- $\mathbf{k = 3: \quad w_3 = 2(\cos 252^\circ + i \sin 252^\circ)}$
- $\mathbf{k = 4: \quad w_4 = 2(\cos 324^\circ + i \sin 324^\circ)}$

*Ábrázolás:* Origó középpontú, 2 sugarú körbe írt szabályos ötszög csúcsai, melynek egyik csúcsa a valós tengelyen a $-2$ pontban található.

---

**b) A ponthalmaz meghatározása és ábrázolása:**

**1. módszer (algebrai koordinátákkal):**
Legyen $z = x + iy$ ($x, y \in \mathbb{R}$). Ekkor:
- $|z + 1| = |(x + 1) + iy| \implies |z + 1|^2 = (x + 1)^2 + y^2$.
- $\overline{z} - 1 - i = (x - iy) - 1 - i = (x - 1) - i(y + 1) \implies |\overline{z} - 1 - i|^2 = (x - 1)^2 + (y + 1)^2$.

Az egyenlőtlenséget négyzetre emelve:
$$(x + 1)^2 + y^2 \le (x - 1)^2 + (y + 1)^2$$
$$x^2 + 2x + 1 + y^2 \le x^2 - 2x + 1 + y^2 + 2y + 1$$
$$2x \le -2x + 2y + 1 \implies 2y \ge 4x - 1 \implies \mathbf{y \ge 2x - \frac{1}{2}}.$$

**2. módszer (geometriai értelmezés):**
Használjuk fel, hogy tetszőleges $w$ komplex számra $|\overline{w}| = |w|$:
$$|\overline{z} - 1 - i| = |\overline{z - (1 - i)}| = |z - (1 - i)|.$$
Az egyenlőtlenség tehát:
$$|z - (-1)| \le |z - (1 - i)|.$$
Ez a sík azon pontjainak halmaza, amelyek közelebb vannak (vagy egyenlő távolságra) a $u_1 = -1$ ponthoz, mint a $u_2 = 1 - i$ ponthoz.
A határoló vonal a $-1$ és $1 - i$ pontokat összekötő szakasz **felezőmerőlegese**:
- Felezőpont: $\frac{-1 + (1 - i)}{2} = -\frac{1}{2}i$, azaz $\left(0, -\frac{1}{2}\right)$.
- Irányvektor a két pont között: $(1 - i) - (-1) = 2 - i$, iránya $(2, -1)$, így a felezőmerőleges normálvektora $(2, -1)$.
- A határoló egyenes egyenlete: $2x - y = 2(0) - \left(-\frac{1}{2}\right) = \frac{1}{2} \implies y = 2x - \frac{1}{2}$.

*Ábrázolás:* Az $\mathbf{y = 2x - \frac{1}{2}}$ **egyenes és az általa határolt zárt felső félsík** (beleértve magát a határvonalat is).

::: elmelet
**Elméleti háttér — komplex egyenlőtlenségek geometriája.** A $|z - a| \le |z - b|$ egyenlőtlenség geometriailag az $a$ és $b$ pontok Voronoj-celláját (felezőmerőleges által határolt félsíkot) írja le. A $|\overline{w}| = |w|$ azonosság révén a konjugáltat tartalmazó kifejezések gyakran visszavezethetők standard ponttávolságokra.
:::

## 3. feladat

a) Ha $a$ és $b$ relatív prímek, akkor mik $7a + 5b$ és $5a + 3b$ legnagyobb közös osztójának lehetséges (pozitív) értékei? Mindegyikhez adjunk is meg egy-egy konkrét $a$ és $b$ egész számot, ami megvalósítja.

b) Mely $n \ge 0$ egészekre lesz $(n^7 - n + 5)^6 + 6$ prímszám?

**Megoldás.**

**a) A lehetséges értékek: $\mathbf{1, \ 2, \ 4}$.**

*Indoklás:*
Legyen $d = \lnko(7a + 5b, \ 5a + 3b)$. Ekkor $d$ osztója a kifejezések bármely egész együtthatós lineáris kombinációjának:
$$\begin{aligned}
d &\mid 5(7a + 5b) - 7(5a + 3b) = (35a + 25b) - (35a + 21b) = 4b, \\
d &\mid 3(7a + 5b) - 5(5a + 3b) = (21a + 15b) - (25a + 15b) = -4a \implies d \mid 4a.
\end{aligned}$$
Mivel $d \mid 4a$ és $d \mid 4b$, így $d$ osztója a legnagyobb közös osztójuknak is:
$$d \mid \lnko(4a, 4b) = 4 \lnko(a, b) = 4 \cdot 1 = 4.$$
Mivel $d$ pozitív egész és $d \mid 4$, a lehetséges értékek a 4 pozitív osztói: **1, 2 és 4**.

*Megvalósítás konkrét relatív prím $a, b$ párokkal:*
- **$d = 1$:** Legyen $a = 1, b = 2$ ($\lnko(1, 2) = 1$).
  $$7(1) + 5(2) = 17, \quad 5(1) + 3(2) = 11 \implies \lnko(17, 11) = 1.$$
- **$d = 2$:** Legyen $a = 1, b = 3$ ($\lnko(1, 3) = 1$).
  $$7(1) + 5(3) = 22, \quad 5(1) + 3(3) = 14 \implies \lnko(22, 14) = 2.$$
- **$d = 4$:** Legyen $a = 1, b = 1$ ($\lnko(1, 1) = 1$).
  $$7(1) + 5(1) = 12, \quad 5(1) + 3(1) = 8 \implies \lnko(12, 8) = 4.$$

---

**b) Egyetlen $n \ge 0$ egészre sem lesz prímszám (nincs ilyen $n$).**

*Indoklás:*
Vizsgáljuk a kifejezést modulo 7:
1. Mivel 7 prím, a kis Fermat-tétel szerint minden $n \in \mathbb{Z}$-re $n^7 \equiv n \pmod 7$.
   Ezért a belső alap:
   $$n^7 - n + 5 \equiv n - n + 5 = 5 \pmod 7.$$
2. Mivel $\lnko(5, 7) = 1$, a kis Fermat-tétel szerint $5^{7-1} = 5^6 \equiv 1 \pmod 7$.
   Így:
   $$(n^7 - n + 5)^6 + 6 \equiv 5^6 + 6 \equiv 1 + 6 = 7 \equiv 0 \pmod 7.$$
   Tehát a kifejezés **minden $n \ge 0$ egészre osztható 7-tel**.

3. Vizsgáljuk a kifejezés nagyságát:
   Minden $n \ge 0$ egészre $n^7 - n = n(n^6 - 1) \ge 0$ (hiszen $n = 0$-ra és $n = 1$-re $0$, $n \ge 2$-re pedig szigorúan pozitív).
   Így az alap legalább 5:
   $$n^7 - n + 5 \ge 5.$$
   Ezért:
   $$(n^7 - n + 5)^6 + 6 \ge 5^6 + 6 = 15\,625 + 6 = 15\,631 > 7.$$

Mivel a kifejezés értéke minden $n \ge 0$-ra 7-nél szigorúan nagyobb és osztható 7-tel, **összetett szám**, így soha nem lehet prím.

::: elmelet
**Elméleti háttér — kis Fermat-tétel és determináns-módszer lnko-ra.** Két kifejezés, $A = c_1 a + d_1 b$ és $B = c_2 a + d_2 b$ közös osztója osztja a mátrix determinánsát: $\det \begin{pmatrix} 7 & 5 \\ 5 & 3 \end{pmatrix} = 21 - 25 = -4$, így $d \mid 4 \lnko(a, b)$. A prímteszteknél az $n^p - n \equiv 0 \pmod p$ azonosság azonnal mutatja, hogy a polinom értékének maradéka független $n$-től.
:::

## 4. feladat

Adjuk meg Gauss-eliminációval az
$$\begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} x & y \\ u & v \end{pmatrix} \begin{pmatrix} 1 & 2 \\ 1 & 2 \end{pmatrix}$$
lineáris egyenletrendszer általános megoldását. Jelezzük is, melyek a szabad változók.

**Megoldás.**

**A szabad változók: $u$ és $v$ (tetszőleges valós számok).**
**A kötött változók kifejezése:**
$$\mathbf{x = \frac{v}{2}, \quad y = u + \frac{v}{2}}.$$
*(Általános megoldás: $\begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} v/2 & u + v/2 \\ u & v \end{pmatrix}$, ahol $u, v \in \mathbb{R}$.)*

*Levezetés:*
Végezzük el a mátrixszorzásokat mindkét oldalon:
- Bal oldal:
  $$\begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} 2x + u & 2y + v \\ 2x + u & 2y + v \end{pmatrix}.$$
- Jobb oldal:
  $$\begin{pmatrix} x & y \\ u & v \end{pmatrix} \begin{pmatrix} 1 & 2 \\ 1 & 2 \end{pmatrix} = \begin{pmatrix} x + y & 2x + 2y \\ u + v & 2u + 2v \end{pmatrix}.$$

Egyenlővé téve a megfelelő pozíciókat:
$$\begin{aligned}
(1, 1): \quad 2x + u &= x + y \implies x - y + u = 0 \\
(1, 2): \quad 2y + v &= 2x + 2y \implies -2x + v = 0 \\
(2, 1): \quad 2x + u &= u + v \implies 2x - v = 0 \\
(2, 2): \quad 2y + v &= 2u + 2v \implies 2y - 2u - v = 0
\end{aligned}$$

Írjuk fel a kibővített mátrixot az $(x, y, u, v)$ változósorrendben:
$$\left(\begin{array}{cccc|c}
1 & -1 & 1 & 0 & 0 \\
-2 & 0 & 0 & 1 & 0 \\
2 & 0 & 0 & -1 & 0 \\
0 & 2 & -2 & -1 & 0
\end{array}\right)$$

Gauss-elimináció lépései:
1. $S_3 \leftarrow S_3 + S_2$: a 3. sor csupa 0 lesz: $(0, 0, 0, 0 \mid 0)$, majd cseréljük fel a 3. és a 4. sort ($S_3 \leftrightarrow S_4$), hogy a zérussor alulra kerüljön.
2. $S_2 \leftarrow S_2 + 2S_1$:
   $$\left(\begin{array}{cccc|c}
   1 & -1 & 1 & 0 & 0 \\
   0 & -2 & 2 & 1 & 0 \\
   0 & 2 & -2 & -1 & 0 \\
   0 & 0 & 0 & 0 & 0
   \end{array}\right)$$
3. $S_3 \leftarrow S_3 + S_2$:
   $$\left(\begin{array}{cccc|c}
   1 & -1 & 1 & 0 & 0 \\
   0 & -2 & 2 & 1 & 0 \\
   0 & 0 & 0 & 0 & 0 \\
   0 & 0 & 0 & 0 & 0
   \end{array}\right)$$

A lépcsős alakból leolvasható:
- A rang 2, így a 4 változóból $4 - 2 = 2$ darab **szabad változó** van: válasszuk az **$u$ és $v$** változókat szabad paraméternek.
- A második egyenletből:
  $$-2y + 2u + v = 0 \implies 2y = 2u + v \implies y = u + \frac{v}{2}.$$
- Az első egyenletből:
  $$x = y - u = \left(u + \frac{v}{2}\right) - u = \frac{v}{2}.$$

::: elmelet
**Elméleti háttér — homogén lineáris egyenletrendszer megoldásaltere.** Homogén rendszernél az oszlopok száma $n$, a rang $r$. A szabad változók száma $n - r$, a megoldások alteret alkotnak $\mathbb{R}^n$-ben, melynek dimenziója $n - r = 4 - 2 = 2$.
:::

## 5. feladat

Határozzuk meg $9x^4 + 15x^3 + 16x^2 + 7x + 1$ racionális, majd az összes komplex gyökeit is, és ezek multiplicitását.

**Megoldás.**

- **Racionális gyök:** $\mathbf{x = -\frac{1}{3}}$ (multiplicitása 2).
- **Összes komplex gyök:**
  - $\mathbf{x_1 = x_2 = -\frac{1}{3}}$ (kétszeres valós/racionális gyök),
  - $\mathbf{x_3 = -\frac{1}{2} + i\frac{\sqrt{3}}{2}}$ (egyszeres komplex gyök),
  - $\mathbf{x_4 = -\frac{1}{2} - i\frac{\sqrt{3}}{2}}$ (egyszeres komplex gyök).

*Levezetés:*
Jelölje a polinomot $P(x) = 9x^4 + 15x^3 + 16x^2 + 7x + 1$.

1. **Racionális gyökteszt:**
   Ha $\frac{p}{q}$ redukált tört gyöke $P(x)$-nek, akkor $p \mid 1 \implies p \in \{\pm 1\}$ és $q \mid 9 \implies q \in \{1, 3, 9\}$.
   Mivel $P(x)$ minden együtthatója pozitív, pozitív gyök nem lehet. A lehetséges racionális gyökök:
   $$-1, \quad -\frac{1}{3}, \quad -\frac{1}{9}.$$

2. **Horner-elrendezés $x = -\frac{1}{3}$-ra:**
   $$\begin{array}{c|ccccc}
   & 9 & 15 & 16 & 7 & 1 \\
   -\frac{1}{3} & 9 & 12 & 12 & 3 & 0
   \end{array}$$
   A maradék $0$, tehát $x = -\frac{1}{3}$ gyök, és a hányadospolinom:
   $$Q(x) = 9x^3 + 12x^2 + 12x + 3 = 3(3x^3 + 4x^2 + 4x + 1).$$

3. **Újabb Horner-lépés a $3x^3 + 4x^2 + 4x + 1$ polinomra $-\frac{1}{3}$-mal:**
   $$\begin{array}{c|cccc}
   & 3 & 4 & 4 & 1 \\
   -\frac{1}{3} & 3 & 3 & 3 & 0
   \end{array}$$
   A maradék ismét $0$, tehát $-\frac{1}{3}$ legalább kétszeres gyök, és a kapott hányados:
   $$3x^2 + 3x + 3 = 3(x^2 + x + 1).$$

4. **A másodfokú tényező gyökei:**
   $$x^2 + x + 1 = 0 \implies x_{3,4} = \frac{-1 \pm \sqrt{1 - 4}}{2} = -\frac{1}{2} \pm i\frac{\sqrt{3}}{2}.$$
   Mivel $-\frac{1}{3}$ nem gyöke $x^2 + x + 1$-nek ($(-1/3)^2 + (-1/3) + 1 = 7/9 \ne 0$), a $-\frac{1}{3}$ multiplicitása pontosan 2.
   A másik két gyök nem valós, egymás konjugáltjai, és mindkettő multiplicitása 1 (harmadik primitív egységgyökök).

A polinom gyöktényezős felbontása:
$$P(x) = (3x + 1)^2 (x^2 + x + 1) = 9\left(x + \frac{1}{3}\right)^2 \left(x + \frac{1}{2} - i\frac{\sqrt{3}}{2}\right)\left(x + \frac{1}{2} + i\frac{\sqrt{3}}{2}\right).$$

::: elmelet
**Elméleti háttér — racionális gyökteszt és körosztási polinomok.** A racionális gyökök leválasztása után megmaradó $x^2 + x + 1$ polinom a harmadik körosztási polinom ($\Phi_3(x)$), melynek gyökei a primitív 3. egységgyökök: $\varepsilon = \cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3} = -\frac{1}{2} + i\frac{\sqrt{3}}{2}$ és $\overline{\varepsilon}$.
:::

## 6. feladat

Oldjuk meg az $x^2 + 5xy + 6y^2 = 3$ diofantikus egyenletet.

**Megoldás.**

**A megoldások: $\mathbf{(x, y) \in \{(3, -2), \ (-3, 2), \ (7, -2), \ (-7, 2)\}}$.**

*Levezetés:*
Bontsuk szorzattá a bal oldali másodfokú homogén kifejezést:
$$x^2 + 5xy + 6y^2 = (x + 2y)(x + 3y).$$
Az egyenlet tehát:
$$(x + 2y)(x + 3y) = 3.$$
Mivel $x, y \in \mathbb{Z}$, a tényezők ($x + 2y$ és $x + 3y$) szintén egész számok.
A 3 prím, így egész osztói a $\{1, -1, 3, -3\}$ számok. Négy eset lehetséges:

1. **Eset 1:** $\begin{cases} x + 2y = 1 \\ x + 3y = 3 \end{cases}$
   A második egyenletből kivonva az elsőt: $y = 3 - 1 = 2$.
   Ekkor $x = 1 - 2y = 1 - 4 = -3$.
   Megoldás: **$(-3, 2)$**.
   *Ellenőrzés:* $(-3)^2 + 5(-3)(2) + 6(2)^2 = 9 - 30 + 24 = 3$.

2. **Eset 2:** $\begin{cases} x + 2y = 3 \\ x + 3y = 1 \end{cases}$
   Kivonva a két egyenletet: $y = 1 - 3 = -2$.
   Ekkor $x = 3 - 2(-2) = 7$.
   Megoldás: **$(7, -2)$**.
   *Ellenőrzés:* $7^2 + 5(7)(-2) + 6(-2)^2 = 49 - 70 + 24 = 3$.

3. **Eset 3:** $\begin{cases} x + 2y = -1 \\ x + 3y = -3 \end{cases}$
   Kivonva: $y = -3 - (-1) = -2$.
   Ekkor $x = -1 - 2(-2) = 3$.
   Megoldás: **$(3, -2)$**.
   *Ellenőrzés:* $3^2 + 5(3)(-2) + 6(-2)^2 = 9 - 30 + 24 = 3$.

4. **Eset 4:** $\begin{cases} x + 2y = -3 \\ x + 3y = -1 \end{cases}$
   Kivonva: $y = -1 - (-3) = 2$.
   Ekkor $x = -3 - 2(2) = -7$.
   Megoldás: **$(-7, 2)$**.
   *Ellenőrzés:* $(-7)^2 + 5(-7)(2) + 6(2)^2 = 49 - 70 + 24 = 3$.

::: elmelet
**Elméleti háttér — szorzattá alakításos diofantikus egyenletek.** Ha egy kétváltozós diofantikus egyenlet bal oldala lineáris tényezők szorzatára bontható ($F(x, y) = L_1(x, y)L_2(x, y) = c$), akkor a jobb oldal egész osztóinak véges sok felbontására vizsgálva az egyenlet véges sok $2 \times 2$-es lineáris egyenletrendszerre esik szét, melyek mindegyike közvetlenül megoldható.
:::

# Algebra és számelmélet – 1. ZH (2026 minta) – megoldások

## 1. feladat

a) Invertáljuk a következő mátrixot:
$$A = \begin{pmatrix} \frac{2}{3} & \frac{1}{3} & -\frac{1}{3} \\ \frac{1}{3} & -\frac{1}{3} & \frac{1}{3} \\ -\frac{1}{3} & \frac{1}{3} & \frac{1}{6} \end{pmatrix}$$

b) Oldjuk meg az alábbi egyenletrendszert:
$$\begin{aligned}
x + y &= -3 \\
x + 2z &= 9 \\
2y + 2z &= 6
\end{aligned}$$

**Megoldás.**

**a) A mátrix inverze:**
$$A^{-1} = \begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 2 \\ 0 & 2 & 2 \end{pmatrix}.$$

*Levezetés Gauss–Jordan-eliminációval ($[A \mid I] \to [I \mid A^{-1}]$):*
$$\left(\begin{array}{ccc|ccc}
\frac{2}{3} & \frac{1}{3} & -\frac{1}{3} & 1 & 0 & 0 \\
\frac{1}{3} & -\frac{1}{3} & \frac{1}{3} & 0 & 1 & 0 \\
-\frac{1}{3} & \frac{1}{3} & \frac{1}{6} & 0 & 0 & 1
\end{array}\right)$$

1. Adjuk hozzá a második sort az elsőhöz ($S_1 \leftarrow S_1 + S_2$), valamint a harmadikhoz ($S_3 \leftarrow S_3 + S_2$):
   $$\left(\begin{array}{ccc|ccc}
   1 & 0 & 0 & 1 & 1 & 0 \\
   \frac{1}{3} & -\frac{1}{3} & \frac{1}{3} & 0 & 1 & 0 \\
   0 & 0 & \frac{1}{2} & 0 & 1 & 1
   \end{array}\right)$$
2. Az első sor segítségével kinullázzuk a második sor első elemét: $S_2 \leftarrow S_2 - \frac{1}{3}S_1$:
   $$\left(\begin{array}{ccc|ccc}
   1 & 0 & 0 & 1 & 1 & 0 \\
   0 & -\frac{1}{3} & \frac{1}{3} & -\frac{1}{3} & \frac{2}{3} & 0 \\
   0 & 0 & \frac{1}{2} & 0 & 1 & 1
   \end{array}\right)$$
3. Szorozzuk a harmadik sort 2-vel: $S_3 \leftarrow 2S_3$:
   $$\left(\begin{array}{ccc|ccc}
   1 & 0 & 0 & 1 & 1 & 0 \\
   0 & -\frac{1}{3} & \frac{1}{3} & -\frac{1}{3} & \frac{2}{3} & 0 \\
   0 & 0 & 1 & 0 & 2 & 2
   \end{array}\right)$$
4. Vonjuk ki a harmadik sor $\frac{1}{3}$-szorosát a második sorból: $S_2 \leftarrow S_2 - \frac{1}{3}S_3$:
   $$\left(\begin{array}{ccc|ccc}
   1 & 0 & 0 & 1 & 1 & 0 \\
   0 & -\frac{1}{3} & 0 & -\frac{1}{3} & 0 & -\frac{2}{3} \\
   0 & 0 & 1 & 0 & 2 & 2
   \end{array}\right)$$
5. Végül szorozzuk a második sort $(-3)$-mal: $S_2 \leftarrow -3S_2$:
   $$\left(\begin{array}{ccc|ccc}
   1 & 0 & 0 & 1 & 1 & 0 \\
   0 & 1 & 0 & 1 & 0 & 2 \\
   0 & 0 & 1 & 0 & 2 & 2
   \end{array}\right)$$

*Ellenőrzés szorzással:*
$$A \cdot A^{-1} = \begin{pmatrix} \frac{2}{3} & \frac{1}{3} & -\frac{1}{3} \\ \frac{1}{3} & -\frac{1}{3} & \frac{1}{3} \\ -\frac{1}{3} & \frac{1}{3} & \frac{1}{6} \end{pmatrix} \begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 2 \\ 0 & 2 & 2 \end{pmatrix} = \begin{pmatrix} \frac{2+1}{3} & \frac{2-2}{3} & \frac{2-2}{3} \\ \frac{1-1}{3} & \frac{1+0}{3} + \frac{2}{3} & \frac{-2+2}{3} \\ \frac{-1+1}{3} & \frac{-1}{3} + \frac{2}{6} & \frac{2}{3} + \frac{2}{6} \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$

---

**b) Az egyenletrendszer megoldása:**
$$\mathbf{x = -1, \quad y = -2, \quad z = 5}.$$

*Levezetés:*
Írjuk fel az egyenletrendszert mátrixos alakban:
$$\begin{pmatrix} 1 & 1 & 0 \\ 1 & 0 & 2 \\ 0 & 2 & 2 \end{pmatrix} \begin{pmatrix} x \\ y \\ z \end{pmatrix} = \begin{pmatrix} -3 \\ 9 \\ 6 \end{pmatrix}.$$
Vegyük észre, hogy az együtthatómátrix pontosan az előző részfeladatban meghatározott $A^{-1}$ mátrix!
Az egyenlet tehát $A^{-1}\mathbf{v} = \mathbf{b}$ alakú, ahol $\mathbf{v} = (x, y, z)^T$ és $\mathbf{b} = (-3, 9, 6)^T$.

Mivel $(A^{-1})^{-1} = A$, mindkét oldalt balról megszorozva $A$-val:
$$\mathbf{v} = A \mathbf{b} = \begin{pmatrix} \frac{2}{3} & \frac{1}{3} & -\frac{1}{3} \\ \frac{1}{3} & -\frac{1}{3} & \frac{1}{3} \\ -\frac{1}{3} & \frac{1}{3} & \frac{1}{6} \end{pmatrix} \begin{pmatrix} -3 \\ 9 \\ 6 \end{pmatrix}.$$
Kiszámítva a szorzatot:
$$\begin{aligned}
x &= \frac{2}{3}(-3) + \frac{1}{3}(9) - \frac{1}{3}(6) = -2 + 3 - 2 = -1, \\
y &= \frac{1}{3}(-3) - \frac{1}{3}(9) + \frac{1}{3}(6) = -1 - 3 + 2 = -2, \\
z &= -\frac{1}{3}(-3) + \frac{1}{3}(9) + \frac{1}{6}(6) = 1 + 3 + 1 = 5.
\end{aligned}$$

::: elmelet
**Elméleti háttér — mátrixinverz és lineáris egyenletrendszerek.** Egy négyzetes $M$ mátrix invertálható, ha $\det M \ne 0$. A Gauss–Jordan-elimináció lépései elemi mátrixokkal való szorzásoknak felelnek meg, így az egységmátrixra ugyanazon műveleteket végezve $M^{-1}$-et kapjuk. Ha az $M\mathbf{x} = \mathbf{b}$ rendszerben $M = A^{-1}$, akkor közvetlenül $\mathbf{x} = A\mathbf{b}$.
:::

## 2. feladat

Határozzuk meg a 95 és 26 legnagyobb közös osztóját és írjuk fel $95x + 26y$ alakban valamely $x, y$ egész számokra.

**Megoldás.**

**$\lnko(95, 26) = 1$, és felírása: $1 = 95 \cdot (-3) + 26 \cdot 11$ (azaz $x = -3, y = 11$).**

*1. Euklideszi algoritmus a legnagyobb közös osztó meghatározására:*
$$\begin{aligned}
95 &= 3 \cdot 26 + 17 \\
26 &= 1 \cdot 17 + 9 \\
17 &= 1 \cdot 9 + 8 \\
9 &= 1 \cdot 8 + 1 \\
8 &= 8 \cdot 1 + 0
\end{aligned}$$
Az utolsó nem nulla maradék $1$, tehát $\lnko(95, 26) = 1$ (a két szám relatív prím).

*2. Kiterjesztett euklideszi algoritmus (visszahelyettesítés):*
Kifejezzük a maradékokat:
$$\begin{aligned}
17 &= 95 - 3 \cdot 26 \\
9 &= 26 - 17 = 26 - (95 - 3 \cdot 26) = -95 + 4 \cdot 26 \\
8 &= 17 - 9 = (95 - 3 \cdot 26) - (-95 + 4 \cdot 26) = 2 \cdot 95 - 7 \cdot 26 \\
1 &= 9 - 8 = (-95 + 4 \cdot 26) - (2 \cdot 95 - 7 \cdot 26) = -3 \cdot 95 + 11 \cdot 26
\end{aligned}$$

Tehát $x = -3$ és $y = 11$.

*Ellenőrzés:*
$$95 \cdot (-3) + 26 \cdot 11 = -285 + 286 = 1.$$

::: elmelet
**Elméleti háttér — Bézout-lemma és a kiterjesztett euklideszi algoritmus.** Bármely $a, b \in \mathbb{Z}$ egészekre léteznek olyan $x, y \in \mathbb{Z}$ egész számok, amelyekre $ax + by = \lnko(a, b)$. Ezen $x, y$ együtthatók az euklideszi algoritmus osztási lépéseinek visszafelé történő helyettesítésével szisztematikusan megkaphatók.
:::

## 3. feladat

Adjuk meg az $f(x) = 4x^4 + 12x^3 + 17x^2 + 10x + 2$ polinom racionális, majd összes komplex gyökét. Írjuk fel gyöktényezős alakban.

**Megoldás.**

- **Racionális gyök:** $\mathbf{x = -\frac{1}{2}}$ (multiplicitása 2).
- **Összes komplex gyök:** $\mathbf{-\frac{1}{2}}$ (kétszeres), $\mathbf{-1 + i}$ (egyszeres), $\mathbf{-1 - i}$ (egyszeres).
- **Gyöktényezős alak:**
  $$f(x) = 4\left(x + \frac{1}{2}\right)^2 (x + 1 - i)(x + 1 + i) = (2x + 1)^2 (x + 1 - i)(x + 1 + i).$$

*Levezetés:*

1. **Racionális gyökteszt:**
   Ha $\frac{p}{q}$ redukált tört gyöke $f(x)$-nek, akkor $p \mid 2$ és $q \mid 4$:
   $$p \in \{\pm 1, \pm 2\}, \quad q \in \{1, 2, 4\}.$$
   Mivel $f(x)$ minden együtthatója szigorúan pozitív, pozitív gyök nem létezhet ($x \ge 0 \implies f(x) \ge 2 > 0$).
   A lehetséges racionális gyökök tehát:
   $$-1, \quad -2, \quad -\frac{1}{2}, \quad -\frac{1}{4}.$$

2. **Horner-elrendezés $x = -\frac{1}{2}$-re:**
   $$\begin{array}{c|ccccc}
   & 4 & 12 & 17 & 10 & 2 \\
   -\frac{1}{2} & 4 & 10 & 12 & 4 & 0
   \end{array}$$
   A maradék $0$, tehát $x = -\frac{1}{2}$ gyök, és a hányadospolinom:
   $$g(x) = 4x^3 + 10x^2 + 12x + 4.$$

3. **Újabb Horner-lépés $x = -\frac{1}{2}$-re a hányadosra:**
   $$\begin{array}{c|cccc}
   & 4 & 10 & 12 & 4 \\
   -\frac{1}{2} & 4 & 8 & 8 & 0
   \end{array}$$
   A maradék ismét $0$, így $x = -\frac{1}{2}$ legalább kétszeres gyök, és a maradék másodfokú polinom:
   $$h(x) = 4x^2 + 8x + 8 = 4(x^2 + 2x + 2).$$

4. **A másodfokú tényező gyökei:**
   $$x^2 + 2x + 2 = 0 \implies x_{3,4} = \frac{-2 \pm \sqrt{4 - 8}}{2} = \frac{-2 \pm 2i}{2} = -1 \pm i.$$
   Mivel $-1 \pm i \notin \mathbb{R}$, ezek egyszeres komplex gyökök, és $-\frac{1}{2}$ pontosan kétszeres gyök.

::: elmelet
**Elméleti háttér — racionális gyökteszt és gyöktényezős alak.** Egész együtthatós $a_n x^n + \dots + a_0$ polinom racionális $p/q$ gyökeire $p \mid a_0$ és $q \mid a_n$. A gyökök megtalálása után a Horner-elrendezéssel faktoriálunk. A polinom gyöktényezős alakja $a_n \prod (x - \alpha_i)^{m_i}$, ahol $\alpha_i$ a komplex gyökök és $m_i$ a multiplicitásaik.
:::

## 4. feladat

Igazoljuk, hogy minden $n \ge 2$ természetes számra
$$\prod_{k=2}^n \left(1 - \frac{1}{k^2}\right) = \frac{n + 1}{2n}.$$

**Megoldás.**

**1. módszer: Teljes indukcióval $n$ szerint.**

- **Bázis ($n = 2$):**
  A bal oldal: $1 - \frac{1}{2^2} = 1 - \frac{1}{4} = \frac{3}{4}$.
  A jobb oldal: $\frac{2 + 1}{2 \cdot 2} = \frac{3}{4}$.
  Az egyenlőség teljesül.
- **Indukciós feltevés:** Tegyük fel, hogy valamely $n \ge 2$-re igaz az állítás:
  $$\prod_{k=2}^n \left(1 - \frac{1}{k^2}\right) = \frac{n + 1}{2n}.$$
- **Indukciós lépés ($n + 1$-re):**
  Számítsuk ki a szorzatot $n + 1$-ig:
  $$\prod_{k=2}^{n+1} \left(1 - \frac{1}{k^2}\right) = \left[\prod_{k=2}^n \left(1 - \frac{1}{k^2}\right)\right] \cdot \left(1 - \frac{1}{(n+1)^2}\right).$$
  Az indukciós feltevést behelyettesítve:
  $$= \frac{n+1}{2n} \cdot \frac{(n+1)^2 - 1}{(n+1)^2} = \frac{n+1}{2n} \cdot \frac{n^2 + 2n}{(n+1)^2} = \frac{n+1}{2n} \cdot \frac{n(n+2)}{(n+1)^2}.$$
  Egyszerűsítve $(n+1)$-gyel és $n$-nel:
  $$= \frac{n+2}{2(n+1)} = \frac{(n+1) + 1}{2(n+1)}.$$
  Ez éppen a bizonyítandó formula $n + 1$-re. Ezzel az indukció kész. $\blacksquare$

---

**2. módszer: Teleszkopikus szorzatként közvetlenül.**
Alakítsuk szorzattá a tényezőket a számlálóban:
$$1 - \frac{1}{k^2} = \frac{k^2 - 1}{k^2} = \frac{(k - 1)(k + 1)}{k \cdot k} = \frac{k - 1}{k} \cdot \frac{k + 1}{k}.$$
A teljes szorzat két szorzatra esik szét:
$$\prod_{k=2}^n \left(1 - \frac{1}{k^2}\right) = \left(\prod_{k=2}^n \frac{k-1}{k}\right) \cdot \left(\prod_{k=2}^n \frac{k+1}{k}\right).$$
- Az első szorzat: $\frac{1}{2} \cdot \frac{2}{3} \cdot \frac{3}{4} \cdots \frac{n-1}{n} = \frac{1}{n}$.
- A második szorzat: $\frac{3}{2} \cdot \frac{4}{3} \cdot \frac{5}{4} \cdots \frac{n+1}{n} = \frac{n+1}{2}$.
A kettő szorzata:
$$\frac{1}{n} \cdot \frac{n+1}{2} = \frac{n+1}{2n}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — teleszkopikus szorzatok és teljes indukció.** Egy szorzat akkor teleszkopikus, ha a szomszédos tényezők kiejtik egymást. A másodfokú algebrai azonosság ($k^2 - 1 = (k-1)(k+1)$) lineáris faktorokra bontja a tagokat, melyek számlálói és nevezői átlósan egyszerűsíthetők, csak a szélső tagokat hagyva meg.
:::

## 5. feladat

a) Milyen maradékot ad $11^{20262026}$ 45-tel osztva?

b) Mi a megoldása a $12x \equiv 5 \pmod{17}$ kongruenciának?

**Megoldás.**

**a) A keresett osztási maradék: $\mathbf{31}$.**

Mivel $45 = 9 \cdot 5$, és $\lnko(11, 45) = 1$, alkalmazhatjuk az **Euler–Fermat-tételt**:
$$\varphi(45) = \varphi(9 \cdot 5) = \varphi(3^2) \cdot \varphi(5) = (9 - 3)(5 - 1) = 6 \cdot 4 = 24.$$
Az Euler–Fermat-tétel szerint:
$$11^{24} \equiv 1 \pmod{45}.$$
Vizsgáljuk a kitevőt modulo 24:
$$20262026 = 24 \cdot 844251 + 2 \implies 20262026 \equiv 2 \pmod{24}.$$
Ezért:
$$11^{20262026} \equiv 11^2 = 121 \pmod{45}.$$
Mivel $121 = 2 \cdot 45 + 31$:
$$121 \equiv 31 \pmod{45}.$$
A maradék tehát **31**.

---

**b) A kongruencia megoldása: $\mathbf{x \equiv 16 \equiv -1 \pmod{17}}$.**

*1. módszer (elemi kongruencia-átalakítás):*
Mivel $12 \equiv -5 \pmod{17}$:
$$12x \equiv 5 \pmod{17} \iff -5x \equiv 5 \pmod{17}.$$
Mivel $\lnko(-5, 17) = 1$, oszthatunk $(-5)$-tel:
$$x \equiv -1 \equiv 16 \pmod{17}.$$

*2. módszer (inverz keresése a kis Fermat-tétellel):*
Mivel 17 prím és $\lnko(12, 17) = 1$, a kis Fermat-tétel szerint $12^{16} \equiv 1 \pmod{17}$.
Így $12^{-1} \equiv 12^{15} \pmod{17}$, és a megoldás:
$$x \equiv 12^{15} \cdot 5 \pmod{17}.$$
Gyors hatványozással modulo 17 ($12 \equiv -5$):
$$\begin{aligned}
12^2 &= 144 \equiv 8 \pmod{17}, \\
12^4 &\equiv 8^2 = 64 \equiv 13 \pmod{17}, \\
12^8 &\equiv 13^2 = 169 \equiv 16 \equiv -1 \pmod{17}.
\end{aligned}$$
Ekkor:
$$12^{15} = 12^8 \cdot 12^4 \cdot 12^2 \cdot 12^1 \equiv (-1) \cdot 13 \cdot 8 \cdot 12 \equiv (-1) \cdot 13 \cdot 96 \equiv (-1) \cdot 13 \cdot 11 = -143 \equiv 10 \pmod{17}.$$
Tehát:
$$x \equiv 10 \cdot 5 = 50 \equiv 16 \equiv -1 \pmod{17}.$$

::: elmelet
**Elméleti háttér — Euler–Fermat-tétel és lineáris kongruenciák.** Ha $\lnko(a, m) = 1$, akkor $a^{\varphi(m)} \equiv 1 \pmod m$, így a kitevő modulo $\varphi(m)$ redukálható. Az $ax \equiv b \pmod m$ lineáris kongruencia pontosan akkor oldható meg, ha $d = \lnko(a, m) \mid b$; ekkor $d$ darab megoldás van modulo $m$. Ha $m$ prím és $p \nmid a$, a megoldás egyértelmű modulo $p$.
:::

## 6. feladat

Mik a $z = -50\sqrt{3} - 50i$ komplex szám ötödik gyökei? A gyököket trigonometrikus alakban adjuk meg és ábrázoljuk őket vázlatosan a komplex számsíkon.

**Megoldás.**

Írjuk fel $z$-t trigonometrikus alakban:
- Abszolút érték:
  $$r = |z| = \sqrt{(-50\sqrt{3})^2 + (-50)^2} = \sqrt{7500 + 2500} = \sqrt{10000} = 100.$$
- Főérték (szög):
  $$\cos \varphi = \frac{-50\sqrt{3}}{100} = -\frac{\sqrt{3}}{2}, \quad \sin \varphi = \frac{-50}{100} = -\frac{1}{2}.$$
  Mivel mind a valós, mind a képzetes rész negatív, $z$ a 3. síknegyedbe esik:
  $$\varphi = \pi + \frac{\pi}{6} = \frac{7\pi}{6} = 210^\circ.$$
Így $z = 100 \left(\cos \frac{7\pi}{6} + i \sin \frac{7\pi}{6}\right)$.

A komplex gyökvonás képlete szerint az ötödik gyökök ($k = 0, 1, 2, 3, 4$):
$$w_k = \sqrt[5]{100} \left(\cos \frac{\frac{7\pi}{6} + 2k\pi}{5} + i \sin \frac{\frac{7\pi}{6} + 2k\pi}{5}\right) = \sqrt[5]{100} \left(\cos \frac{7\pi + 12k\pi}{30} + i \sin \frac{7\pi + 12k\pi}{30}\right).$$

A gyökök kifejtve:
- **$k = 0$:** $w_0 = \sqrt[5]{100} \left(\cos \frac{7\pi}{30} + i \sin \frac{7\pi}{30}\right) = \sqrt[5]{100} (\cos 42^\circ + i \sin 42^\circ)$
- **$k = 1$:** $w_1 = \sqrt[5]{100} \left(\cos \frac{19\pi}{30} + i \sin \frac{19\pi}{30}\right) = \sqrt[5]{100} (\cos 114^\circ + i \sin 114^\circ)$
- **$k = 2$:** $w_2 = \sqrt[5]{100} \left(\cos \frac{31\pi}{30} + i \sin \frac{31\pi}{30}\right) = \sqrt[5]{100} (\cos 186^\circ + i \sin 186^\circ)$
- **$k = 3$:** $w_3 = \sqrt[5]{100} \left(\cos \frac{43\pi}{30} + i \sin \frac{43\pi}{30}\right) = \sqrt[5]{100} (\cos 258^\circ + i \sin 258^\circ)$
- **$k = 4$:** $w_4 = \sqrt[5]{100} \left(\cos \frac{55\pi}{30} + i \sin \frac{55\pi}{30}\right) = \sqrt[5]{100} \left(\cos \frac{11\pi}{6} + i \sin \frac{11\pi}{6}\right) = \sqrt[5]{100} (\cos 330^\circ + i \sin 330^\circ)$

**Geometriai ábrázolás a komplex számsíkon:**
A gyökök egy origó középpontú, $R = \sqrt[5]{100} \approx 2{,}512$ sugarú körön helyezkednek el, és egy **szabályos ötszög** csúcsait alkotják. A szomszédos gyökök szögtávolsága $\frac{2\pi}{5} = 72^\circ$. Az első gyök a pozitív valós tengelyhez képest $42^\circ$-os szögben áll az 1. síknegyedben.

::: elmelet
**Elméleti háttér — komplex gyökvonás geometriája.** Ha $z = r(\cos\varphi + i\sin\varphi)$, akkor $\sqrt[n]{z}$ értékei $\sqrt[n]{r}\left(\cos\frac{\varphi + 2k\pi}{n} + i\sin\frac{\varphi + 2k\pi}{n}\right)$ ($k = 0, \dots, n-1$). Geometriailag ezek egy $\sqrt[n]{r}$ sugarú körbe írt szabályos $n$-szög csúcsai, melyek $2\pi/n$ szöggel vannak elforgatva egymáshoz képest.
:::

## 7. feladat

Egy $A \in \mathbb{C}^{3 \times 3}$ mátrix transzponált konjugáltja $A^* = \overline{A^T}$, ahol a konjugálás mátrixelemenkénti konjugálást jelent. Igazoljuk, hogy tetszőleges $A, B \in \mathbb{C}^{3 \times 3}$ mátrixokra:

a) $(A + B)^* = A^* + B^*$,

b) tetszőleges $c \in \mathbb{C}$ komplex számra $(cA)^* = \overline{c}A^*$,

c) $(A^*)^* = A$,

d) $(AB)^* = B^* A^*$,

e) ha $A$ invertálható, akkor $A^*$ is invertálható és $(A^*)^{-1} = (A^{-1})^*$,

f) $\det(A^*) = \overline{\det(A)}$.

**Megoldás.**

Jelölje $A$ elemeit $a_{ij}$, $B$ elemeit $b_{ij}$. Ekkor a definíció szerint $(A^*)_{ij} = \overline{a_{ji}}$.

**a) $(A + B)^* = A^* + B^*$:**
Az $(i, j)$-edik elemre a transzponálás és a konjugálás linearitása miatt:
$$((A + B)^*)_{ij} = \overline{(A + B)^T_{ij}} = \overline{(A + B)_{ji}} = \overline{a_{ji} + b_{ji}} = \overline{a_{ji}} + \overline{b_{ji}} = (A^*)_{ij} + (B^*)_{ij}.$$
Mivel ez minden $(i, j)$ párra teljesül, $(A + B)^* = A^* + B^*$. $\blacksquare$

**b) $(cA)^* = \overline{c}A^*$:**
A definíció szerint:
$$((cA)^*)_{ij} = \overline{(cA)^T_{ij}} = \overline{(cA)_{ji}} = \overline{c \cdot a_{ji}} = \overline{c} \cdot \overline{a_{ji}} = \overline{c} \cdot (A^*)_{ij} = (\overline{c}A^*)_{ij}.$$
Tehát $(cA)^* = \overline{c}A^*$. $\blacksquare$

**c) $(A^*)^* = A$:**
A kettős transzponálás és kettős konjugálás tulajdonságaiból:
$$((A^*)^*)_{ij} = \overline{(A^*)_{ji}} = \overline{\overline{a_{ij}}} = a_{ij} = (A)_{ij}.$$
Tehát $(A^*)^* = A$. $\blacksquare$

**d) $(AB)^* = B^* A^*$:**
A mátrixszorzás definíciója szerint $(AB)_{ji} = \sum_{k=1}^3 a_{jk} b_{ki}$.
Ekkor az $(i, j)$-edik elem:
$$((AB)^*)_{ij} = \overline{(AB)^T_{ij}} = \overline{(AB)_{ji}} = \overline{\sum_{k=1}^3 a_{jk} b_{ki}} = \sum_{k=1}^3 \overline{a_{jk} b_{ki}} = \sum_{k=1}^3 \overline{b_{ki}} \cdot \overline{a_{jk}}.$$
Mivel $\overline{b_{ki}} = (B^*)_{ik}$ és $\overline{a_{jk}} = (A^*)_{kj}$:
$$((AB)^*)_{ij} = \sum_{k=1}^3 (B^*)_{ik} (A^*)_{kj} = (B^* A^*)_{ij}.$$
Ez minden koordinátára igaz, így $(AB)^* = B^* A^*$. $\blacksquare$

**e) Ha $A$ invertálható, akkor $A^*$ is invertálható és $(A^*)^{-1} = (A^{-1})^*$:**
Mivel $A$ invertálható, létezik $A^{-1}$, amelyre $A A^{-1} = A^{-1} A = I$, ahol $I$ a $3 \times 3$-as egységmátrix.
Alkalmazzuk mindkét egyenlőségre a d) pontban igazolt szorzási szabályt:
$$(A A^{-1})^* = (A^{-1})^* A^* \quad \text{és} \quad I^* = \overline{I^T} = \overline{I} = I.$$
Így:
$$(A^{-1})^* A^* = I.$$
Hasonlóan a másik sorrendre:
$$(A^{-1} A)^* = A^* (A^{-1})^* = I^* = I.$$
Mivel $(A^{-1})^*$ mindkét oldalról megszorozva $A^*$-ot az egységmátrixot adja, az invertálhatóság definíciója szerint $A^*$ invertálható, és inverze
$$(A^*)^{-1} = (A^{-1})^*. \quad \blacksquare$$

**f) $\det(A^*) = \overline{\det(A)}$:**
A transzponált mátrix determinánsa megegyezik az eredeti mátrix determinánsával: $\det(M^T) = \det(M)$.
Ezért:
$$\det(A^*) = \det(\overline{A^T}) = \det(\overline{A}^T) = \det(\overline{A}).$$
A determináns Leibniz-féle permutációs definíciója szerint:
$$\det(\overline{A}) = \sum_{\sigma \in S_3} \operatorname{sgn}(\sigma) \prod_{i=1}^3 \overline{a_{i,\sigma(i)}}.$$
Mivel az összeg és szorzat konjugáltja megegyezik a konjugáltak összegével és szorzatával, valamint $\operatorname{sgn}(\sigma) \in \{+1, -1\} \subset \mathbb{R}$:
$$\det(\overline{A}) = \overline{\sum_{\sigma \in S_3} \operatorname{sgn}(\sigma) \prod_{i=1}^3 a_{i,\sigma(i)}} = \overline{\det(A)}.$$
Tehát $\det(A^*) = \overline{\det(A)}$. $\blacksquare$

::: elmelet
**Elméleti háttér — adjungált (Hermite-féle transzponált) tulajdonságai.** A komplex vektorterekben a transzponálás természetes megfelelője a transzponált konjugált (más néven Hermite-féle adjungált, $A^* = A^H$). A művelet anti-lineáris és anti-multiplikatív ($(AB)^* = B^*A^*$), a determinánst pedig komplex konjugálja. Azok a mátrixok, amelyekre $A^* = A$, az önadjungált (vagy Hermite-féle) mátrixok, amelyek a valós szimmetrikus mátrixok komplex megfelelői.
:::

# Algebra és számelmélet – 1. ZH (2026) – megoldások

### Bsc algebra és számelmélet normál gyakorlat · Első zárthelyi (2026. október 21.)

## 1. feladat

a) Adjuk meg a $15x + 21y = 360$ diofantikus egyenlet általános megoldását, valamint az összes olyan megoldását, ahol $x$ és $y$ is pozitív egész.

b) Számítsuk ki $78^{123456783}$ utolsó két számjegyét a tízes számrendszerben.

**Megoldás.**

**a) Az összes egész megoldás:**
$$\mathbf{x = 3 + 7t, \quad y = 15 - 5t \quad (t \in \mathbb{Z})}$$
*(vagy ekvivalensen például $x = 10 + 7k, y = 10 - 5k$, $k \in \mathbb{Z}$).*

**Az összes pozitív egész megoldás:**
$$\mathbf{(x, y) \in \{(3, 15), (10, 10), (17, 5)\}}.$$

*Levezetés:*
1. **Egyszerűsítés:** A bal oldali együtthatók legnagyobb közös osztója $\lnko(15, 21) = 3$. Mivel $3 \mid 360$, az egyenlet mindkét oldala osztható 3-mal:
   $$5x + 7y = 120.$$
   Mivel $\lnko(5, 7) = 1$, az egyenlet megoldható az egész számok körében.
2. **Partikuláris megoldás keresése:**
   Tekintsük az egyenletet modulo 7:
   $$5x \equiv 120 \equiv 1 \pmod 7.$$
   Mivel $3 \cdot 5 = 15 \equiv 1 \pmod 7$, szorozzuk be a kongruencia mindkét oldalát 3-mal:
   $$x \equiv 3 \pmod 7.$$
   Választhatjuk az $x_0 = 3$ értéket partikuláris megoldásnak. Ekkor:
   $$5 \cdot 3 + 7y = 120 \implies 15 + 7y = 120 \implies 7y = 105 \implies y_0 = 15.$$
   *(Közvetlenül is észrevehető az $x_0 = 10, y_0 = 10$ partikuláris megoldás, hiszen $5 \cdot 10 + 7 \cdot 10 = 120$.)*
3. **Általános megoldás:**
   Mivel $\lnko(5, 7) = 1$, a diofantikus egyenlet általános megoldása:
   $$x = 3 + 7t, \quad y = 15 - 5t \quad (t \in \mathbb{Z}).$$
4. **Pozitív egész megoldások ($x > 0, y > 0$):**
   $$\begin{aligned}
   x > 0 &\iff 3 + 7t \ge 1 \iff 7t \ge -2 \iff t \ge 0, \\
   y > 0 &\iff 15 - 5t \ge 1 \iff 5t \le 14 \iff t \le 2.
   \end{aligned}$$
   Az egész $t$ paraméter lehetséges értékei tehát $t \in \{0, 1, 2\}$.
   - $t = 0 \implies x = 3, \quad y = 15$;
   - $t = 1 \implies x = 10, \quad y = 10$;
   - $t = 2 \implies x = 17, \quad y = 5$.

---

**b) Az utolsó két számjegy: $\mathbf{52}$.**

*Levezetés:*
Egy szám utolsó két számjegye a tízes számrendszerben a $100$-zal való osztási maradékával egyezik meg. Mivel $100 = 4 \cdot 25$ és $\lnko(4, 25) = 1$, a kínai maradéktételt használjuk: meghatározzuk a hatvány maradékát modulo 4 és modulo 25.

1. **Modulo 4:**
   $$78 \equiv 2 \equiv -2 \pmod 4.$$
   Mivel a kitevő $N = 123456783 \ge 2$, ezért:
   $$78^N = 78^2 \cdot 78^{N-2} \equiv 2^2 \cdot 78^{N-2} = 4 \cdot 78^{N-2} \equiv 0 \pmod 4.$$
2. **Modulo 25:**
   $$78 \equiv 3 \pmod{25}.$$
   Mivel $\lnko(3, 25) = 1$, alkalmazható az Euler–Fermat-tétel. Az Euler-féle $\varphi$-függvény értéke:
   $$\varphi(25) = 25 \left(1 - \frac{1}{5}\right) = 20,$$
   így $3^{20} \equiv 1 \pmod{25}$.
   A kitevőt modulo 20 vizsgálva:
   $$123456783 = 123456780 + 3 \equiv 3 \pmod{20}.$$
   Ennek megfelelően:
   $$78^{123456783} \equiv 3^{123456783} \equiv 3^3 = 27 \equiv 2 \pmod{25}.$$
3. **Egyesítés a kínai maradéktétellel:**
   Olyan $X \in \{0, 1, \dots, 99\}$ számot keresünk, amelyre:
   $$\begin{cases} X \equiv 0 \pmod 4 \\ X \equiv 2 \pmod{25} \end{cases}$$
   A modulo 25-ben 2 maradékot adó nemnegatív, 100 alatti számok:
   $$2, \quad 27, \quad 52, \quad 77.$$
   Ezek közül megvizsgálva a modulo 4 maradékokat:
   - $2 \equiv 2 \pmod 4 \ne 0$,
   - $27 \equiv 3 \pmod 4 \ne 0$,
   - $52 = 4 \cdot 13 \equiv 0 \pmod 4$,
   - $77 \equiv 1 \pmod 4 \ne 0$.
   Egyedül az $X = 52$ teljesíti mindkét feltételt.
   Tehát $78^{123456783} \equiv 52 \pmod{100}$, így az utolsó két számjegy **52**.

::: elmelet
**Elméleti háttér — lineáris diofantikus egyenletek és utolsó számjegyek.**
- Az $ax + by = c$ kétismeretlenes lineáris diofantikus egyenlet pontosan akkor oldható meg egész számokban, ha $d = \lnko(a, b) \mid c$. Ha $x_0, y_0$ egy partikuláris megoldás, akkor a teljes megoldáshalmaz $x = x_0 + \frac{b}{d}t$, $y = y_0 - \frac{a}{d}t$ ($t \in \mathbb{Z}$).
- Egy szám tízes számrendszerbeli utolsó két számjegye a modulo 100 maradéka. Ha a modulus összetett ($100 = 4 \cdot 25$), a maradékot prímhatvány-tényezőnként érdemes számolni (Euler–Fermat-tétellel: $a^{\varphi(m)} \equiv 1 \pmod m$, ha $\lnko(a, m) = 1$), majd a kínai maradéktétellel egyesíteni.
:::

## 2. feladat

a) Számítsuk ki és ábrázoljuk $\sqrt{3} - \sqrt{3}i$ három köbgyökét.

b) Ábrázoljuk azoknak a $z$ komplex számoknak a halmazát a síkon, melyekre $|4\overline{z} - 4 + i| = \operatorname{Im}(4z + i)$.

**Megoldás.**

**a) A három köbgyök trigonometrikus alakja:**
$$z_0 = \sqrt[6]{6} \left(\cos 105^\circ + i \sin 105^\circ\right) = \sqrt[6]{6} \left(\cos \frac{7\pi}{12} + i \sin \frac{7\pi}{12}\right),$$
$$z_1 = \sqrt[6]{6} \left(\cos 225^\circ + i \sin 225^\circ\right) = \sqrt[6]{6} \left(\cos \frac{5\pi}{4} + i \sin \frac{5\pi}{4}\right),$$
$$z_2 = \sqrt[6]{6} \left(\cos 345^\circ + i \sin 345^\circ\right) = \sqrt[6]{6} \left(\cos \frac{23\pi}{12} + i \sin \frac{23\pi}{12}\right).$$

*(Algebrai alakban például $z_1 = -\sqrt[6]{6}\frac{\sqrt{2}}{2}(1 + i) = -\frac{\sqrt[3]{6}}{2}(1 + i)$, míg $z_0, z_2 = \sqrt[6]{6}\left(\frac{\pm(\sqrt{2}-\sqrt{6})}{4} + i\frac{\sqrt{6}+\sqrt{2}}{4}\right)$.)*

*Levezetés:*
1. Írjuk fel a $w = \sqrt{3} - \sqrt{3}i$ komplex számot trigonometrikus alakban:
   - Abszolút érték:
     $$|w| = \sqrt{(\sqrt{3})^2 + (-\sqrt{3})^2} = \sqrt{3 + 3} = \sqrt{6}.$$
   - Irányszög: Mivel $\operatorname{Re}(w) = \sqrt{3} > 0$ és $\operatorname{Im}(w) = -\sqrt{3} < 0$, a szám a IV. síknegyedben helyezkedik el.
     $$\tan \varphi = \frac{-\sqrt{3}}{\sqrt{3}} = -1 \implies \varphi = -\frac{\pi}{4} = \frac{7\pi}{4} = 315^\circ.$$
   Tehát:
   $$w = \sqrt{6}\left(\cos 315^\circ + i \sin 315^\circ\right) = \sqrt{6}\left(\cos \frac{7\pi}{4} + i \sin \frac{7\pi}{4}\right).$$
2. A komplex köbgyökvonás képlete:
   $$z_k = \sqrt[3]{\sqrt{6}} \left(\cos \frac{315^\circ + 360^\circ k}{3} + i \sin \frac{315^\circ + 360^\circ k}{3}\right), \quad k \in \{0, 1, 2\}.$$
   A gyökök abszolút értéke:
   $$R = \sqrt[3]{\sqrt{6}} = (6^{1/2})^{1/3} = 6^{1/6} = \sqrt[6]{6} \approx 1{,}348.$$
   Az irányszögek:
   - $k = 0$: $\theta_0 = \frac{315^\circ}{3} = 105^\circ = \frac{7\pi}{12}$,
   - $k = 1$: $\theta_1 = 105^\circ + 120^\circ = 225^\circ = \frac{5\pi}{4}$,
   - $k = 2$: $\theta_2 = 225^\circ + 120^\circ = 345^\circ = \frac{23\pi}{12}$ *(vagy $-15^\circ$)*.

*Ábrázolás a komplex síkon:*
A három köbgyök az origó középpontú, $R = \sqrt[6]{6} \approx 1{,}348$ sugarú körre esik, és egy olyan origó középpontú szabályos háromszög csúcsait alkotják, melynek csúcsai a $105^\circ$ (II. síknegyed), $225^\circ$ (III. síknegyed, a harmadik síknegyed szögfelezőjén), valamint $345^\circ$ (IV. síknegyed) polárszögeknél találhatók.

---

**b) A ponthalmaz:**
$$\mathbf{y = (x - 1)^2}$$
**egy felfelé nyíló parabola a komplex síkon, melynek tengelypontja (csúcsa) az $(1, 0)$, azaz az $1 + 0i$ valós pont, szimmetriatengelye az $x = 1$ függőleges egyenes, fókusza az $F\left(1, \frac{1}{4}\right) = 1 + \frac{1}{4}i$, vezéregyenese pedig a $d: y = -\frac{1}{4}$ egyenes.**

*Levezetés (algebrai koordinátákkal):*
Legyen $z = x + iy$, ahol $x, y \in \mathbb{R}$. Ekkor $\overline{z} = x - iy$.
1. A bal oldal kifejtése:
   $$4\overline{z} - 4 + i = 4(x - iy) - 4 + i = (4x - 4) + i(1 - 4y).$$
   Ennek abszolút értéke:
   $$|4\overline{z} - 4 + i| = \sqrt{(4x - 4)^2 + (1 - 4y)^2} = \sqrt{16(x - 1)^2 + (1 - 4y)^2}.$$
2. A jobb oldal kifejtése:
   $$4z + i = 4(x + iy) + i = 4x + i(4y + 1) \implies \operatorname{Im}(4z + i) = 4y + 1.$$
3. Egyenlet és ekvivalens átalakítások:
   $$\sqrt{16(x - 1)^2 + (1 - 4y)^2} = 4y + 1.$$
   Mivel a bal oldal abszolút érték, értéke nemnegatív, ezért a megoldáshoz szükséges feltétel:
   $$4y + 1 \ge 0 \iff y \ge -\frac{1}{4}.$$
   E feltétel mellett mindkét oldalt négyzetre emelhetjük:
   $$16(x - 1)^2 + (1 - 4y)^2 = (4y + 1)^2.$$
   Kifejtve a négyzeteket:
   $$(1 - 4y)^2 = 1 - 8y + 16y^2, \qquad (4y + 1)^2 = 1 + 8y + 16y^2.$$
   Behelyettesítve:
   $$16(x - 1)^2 + 1 - 8y + 16y^2 = 1 + 8y + 16y^2.$$
   Mindkét oldalból kivonva az $1 + 16y^2$-et:
   $$16(x - 1)^2 - 8y = 8y \implies 16(x - 1)^2 = 16y \implies y = (x - 1)^2.$$
4. A feltétel ellenőrzése:
   Mivel minden valós $x$-re $(x - 1)^2 \ge 0 > -\frac{1}{4}$, a feltétel automatikusan teljesül minden valós $x$-re.
   A keresett ponthalmaz tehát a teljes $y = (x - 1)^2$ parabola.

*Geometriai meggondolás (fókusz-vezéregyenes értelmezés):*
Osszuk el az eredeti egyenlet mindkét oldalát 4-gyel, és használjuk fel, hogy $|\overline{w}| = |w|$:
$$\left|\overline{z - \left(1 + \frac{i}{4}\right)}\right| = \left|z - \left(1 + \frac{i}{4}\right)\right| = y + \frac{1}{4} = y - \left(-\frac{1}{4}\right).$$
A bal oldal a $z$ pont távolsága a sík $F\left(1, \frac{1}{4}\right)$ rögzített pontjától, a jobb oldal pedig (ha $y \ge -\frac{1}{4}$) a $z$ pont távolsága a $d: y = -\frac{1}{4}$ vízszintes vezéregyenestől. Azon pontok mértani helye, amelyek egy ponttól és egy egyenestől egyenlő távolságra vannak, a definíció szerint parabola.

::: elmelet
**Elméleti háttér — komplex gyökvonás és másodrendű görbék.**
- A $w = r(\cos \varphi + i \sin \varphi)$ szám $n$-edik gyökei egy origó középpontú, $\sqrt[n]{r}$ sugarú körbe írt szabályos $n$-szög csúcsait alkotják a síkon.
- A komplex síkon távolságokat abszolút értékkel fejezünk ki: $|z - z_0|$ a $z$ és $z_0$ távolsága. Ha egy pont távolsága egy fókuszponttól megegyezik egy egyenestől mért távolságával, a mértani hely parabola.
:::

## 3. feladat

a) Mik $m^2 + m + 4$ és $m^2 + 2$ legnagyobb közös osztójának lehetséges (pozitív) értékei? Mindegyikhez adjunk is meg egy-egy konkrét $m$ egész számot, ami megvalósítja.

b) Mely $n \ge 0$ egészekre lesz $n^3 - 8$ pozitív vagy negatív prímszám?

**Megoldás.**

**a) A legnagyobb közös osztó lehetséges értékei:**
$$\mathbf{d \in \{1, 2, 3, 6\}}.$$

**Megvalósító konkrét $m$ egész számok:**
- $\mathbf{d = 1}$-re például $\mathbf{m = 3}$: ekkor $3^2 + 3 + 4 = 16$ és $3^2 + 2 = 11$, $\lnko(16, 11) = 1$.
- $\mathbf{d = 2}$-re például $\mathbf{m = 0}$: ekkor $0^2 + 0 + 4 = 4$ és $0^2 + 2 = 2$, $\lnko(4, 2) = 2$.
- $\mathbf{d = 3}$-re például $\mathbf{m = 1}$: ekkor $1^2 + 1 + 4 = 6$ és $1^2 + 2 = 3$, $\lnko(6, 3) = 3$.
- $\mathbf{d = 6}$-ra például $\mathbf{m = 4}$: ekkor $4^2 + 4 + 4 = 24$ és $4^2 + 2 = 18$, $\lnko(24, 18) = 6$.

*Levezetés:*
1. Legyen $d = \lnko(m^2 + m + 4, m^2 + 2)$.
   Mivel $d$ mindkét kifejezést osztja, osztja azok különbségét is:
   $$d \mid (m^2 + m + 4) - (m^2 + 2) = m + 2.$$
2. Mivel $d \mid (m + 2)$, ezért $d$ osztja az $(m + 2)$ bármely egész együtthatós többszörösét is. Vonjuk ki az $(m - 2)(m + 2) = m^2 - 4$ szorzatot az $m^2 + 2$ kifejezésből:
   $$d \mid (m^2 + 2) - (m - 2)(m + 2) = m^2 + 2 - (m^2 - 4) = 6.$$
   *(Kongruenciával fogalmazva: $d \mid (m + 2) \implies m \equiv -2 \pmod d$, így $m^2 + 2 \equiv (-2)^2 + 2 = 6 \equiv 0 \pmod d$, azaz $d \mid 6$.)*
3. Mivel a legnagyobb közös osztó definíció szerint pozitív egész és $d \mid 6$, $d$ lehetséges értékei kizárólag a 6 pozitív osztói lehetnek:
   $$d \in \{1, 2, 3, 6\}.$$
4. A fenti példák mutatják, hogy mind a 4 lehetséges érték valóban realizálható egész $m$ értékekkel.

---

**b) A keresett nemnegatív egészek:**
$$\mathbf{n = 1 \quad \text{és} \quad n = 3}.$$
*(Az $n = 1$ esetben $n^3 - 8 = -7$, ami negatív prím; az $n = 3$ esetben $n^3 - 8 = 19$, ami pozitív prím.)*

*Levezetés:*
1. Bontsuk szorzattá a kifejezést a köbök különbségének azonosságával ($a^3 - b^3 = (a - b)(a^2 + ab + b^2)$):
   $$n^3 - 8 = n^3 - 2^3 = (n - 2)(n^2 + 2n + 4).$$
2. Az egész számok gyűrűjében egy szám akkor (pozitív vagy negatív) prímszám (azaz felbonthatatlan elem), ha pontosan négy osztója van: $\pm 1$ és $\pm p$ (ahol $|p| > 1$).
   Ha két egész szám szorzata prím, akkor az egyik tényezőnek feltétlenül $\pm 1$-nek kell lennie.
3. Vizsgáljuk a második tényezőt tetszőleges $n \ge 0$ egész esetén:
   $$n^2 + 2n + 4 = (n + 1)^2 + 3.$$
   Mivel $n \ge 0$, ezért $n + 1 \ge 1 \implies (n + 1)^2 \ge 1$, amiből:
   $$n^2 + 2n + 4 \ge 1 + 3 = 4.$$
   A második tényező tehát minden $n \ge 0$-ra legalább 4, így soha nem lehet sem $1$, sem $-1$.
4. A szorzat tehát kizárólag akkor lehet prím, ha az első tényező értéke $\pm 1$:
   - **1. eset: $n - 2 = 1 \implies n = 3$.**
     Ekkor $n^3 - 8 = 3^3 - 8 = 27 - 8 = 19$.
     Mivel a 19 pozitív prímszám, az $n = 3$ megoldás.
   - **2. eset: $n - 2 = -1 \implies n = 1$.**
     Ekkor $n^3 - 8 = 1^3 - 8 = 1 - 8 = -7$.
     Mivel $|-7| = 7$ prím, a $-7$ negatív prímszám, így az $n = 1$ is megoldás.
5. Egyéb $n \ge 0$ egészek vizsgálata:
   - $n = 0$: $n^3 - 8 = -8 = (-2) \cdot 4$, összetett szám (nem prím).
   - $n = 2$: $n^3 - 8 = 0$, nem prím.
   - $n \ge 4$: ekkor $n - 2 \ge 2$ és $n^2 + 2n + 4 \ge 28$, azaz két 1-nél szigorúan nagyobb egész szorzata, így összetett szám.
   Tehát csak az $n = 1$ és $n = 3$ felel meg a feltételeknek.

::: elmelet
**Elméleti háttér — euklideszi algoritmus polinomokra és felbonthatatlanság.**
- Polinomok egész helyettesítési értékeinek legnagyobb közös osztójánál az euklideszi lépésekkel a fokszám redukálható: $\lnko(A, B) = \lnko(B, A - qB)$. Ha eljutunk egy konstans $C$ egészhez, a lehetséges $\lnko$-k a $C$ osztói.
- Az egész számok gyűrűjében a felbonthatatlan (irreducibilis) és a prím elemek fogalma egybeesik. Ha egy egész szorzat prím, az egyik szorzótényező egység ($\pm 1$) kell legyen.
:::

## 4. feladat

Adjuk meg Gauss-eliminációval az
$$\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix} \begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} x & y \\ u & v \end{pmatrix} \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$$
lineáris egyenletrendszer általános megoldását.

**Megoldás.**

**Az egyenletrendszer általános megoldása:**
$$\mathbf{\begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} t - s & s \\ 0 & t \end{pmatrix} \quad (s, t \in \mathbb{R})}$$
*(vagy az $r = t - s \in \mathbb{R}$ paraméterezéssel:*
$$\mathbf{\begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} r & s \\ 0 & r + s \end{pmatrix} \quad (r, s \in \mathbb{R})}).$$

*Levezetés Gauss-eliminációval:*
1. Végezzük el a mátrixszorzásokat mindkét oldalon:
   - Bal oldal:
     $$\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix} \begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} 2x + u & 2y + v \\ 3u & 3v \end{pmatrix}.$$
   - Jobb oldal:
     $$\begin{pmatrix} x & y \\ u & v \end{pmatrix} \begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix} = \begin{pmatrix} 2x & x + 3y \\ 2u & u + 3v \end{pmatrix}.$$
2. A két mátrix egyenlőségéből pozíciónként felírjuk az egyenleteket:
   $$\begin{aligned}
   (1, 1): \quad 2x + u &= 2x \implies u = 0 \\
   (1, 2): \quad 2y + v &= x + 3y \implies -x - y + v = 0 \\
   (2, 1): \quad 3u &= 2u \implies u = 0 \\
   (2, 2): \quad 3v &= u + 3v \implies u = 0
   \end{aligned}$$
3. Írjuk fel a homogén lineáris egyenletrendszer kibővített mátrixát az $(x, y, u, v)$ oszloprendben:
   $$\left(\begin{array}{cccc|c}
   0 & 0 & 1 & 0 & 0 \\
   -1 & -1 & 0 & 1 & 0 \\
   0 & 0 & 1 & 0 & 0 \\
   0 & 0 & -1 & 0 & 0
   \end{array}\right)$$
4. Gauss-elimináció lépései:
   - Cseréljük meg az 1. és 2. sort ($S_1 \leftrightarrow S_2$), majd szorozzuk meg az új 1. sort $(-1)$-gyel ($S_1 \leftarrow -S_1$):
     $$\left(\begin{array}{cccc|c}
     1 & 1 & 0 & -1 & 0 \\
     0 & 0 & 1 & 0 & 0 \\
     0 & 0 & 1 & 0 & 0 \\
     0 & 0 & -1 & 0 & 0
     \end{array}\right)$$
   - Vonjuk ki a 2. sort a 3. sorból ($S_3 \leftarrow S_3 - S_2$), és adjuk hozzá a 4. sorhoz ($S_4 \leftarrow S_4 + S_2$):
     $$\left(\begin{array}{cccc|c}
     1 & 1 & 0 & -1 & 0 \\
     0 & 0 & 1 & 0 & 0 \\
     0 & 0 & 0 & 0 & 0 \\
     0 & 0 & 0 & 0 & 0
     \end{array}\right)$$
5. **A lépcsős alak elemzése:**
   - A vezéregyesek az 1. és a 3. oszlopban állnak, így a **kötött változók**: $x$ és $u$.
   - A 2. és a 4. oszlop nem tartalmaz vezérelemet, így a **szabad változók**: $y$ és $v$.
6. A megoldás kifejezése:
   - A 2. sor szerint:
     $$u = 0.$$
   - Az 1. sor szerint:
     $$x + y - v = 0 \implies x = v - y.$$
   Legyen a két szabad paraméter $y = s \in \mathbb{R}$ és $v = t \in \mathbb{R}$. Ekkor:
   $$x = t - s, \quad y = s, \quad u = 0, \quad v = t.$$
   Mátrix alakban felírva:
   $$\begin{pmatrix} x & y \\ u & v \end{pmatrix} = \begin{pmatrix} t - s & s \\ 0 & t \end{pmatrix} = t \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + s \begin{pmatrix} -1 & 1 \\ 0 & 0 \end{pmatrix} \quad (s, t \in \mathbb{R}).$$

::: elmelet
**Elméleti háttér — mátrixok kommutátora és Gauss-elimináció.**
- Azon mátrixok halmaza, amelyek kommutálnak egy rögzített $A$ mátrixszal ($AX = XA$), alteret alkotnak $\mathbb{R}^{n \times n}$-ben (az $A$ kommutánsa).
- A Gauss-elimináció során az elemi sorműveletekkel (sorcsere, számmal szorzás, sor hozzáadása másikhoz) lépcsős alakra hozzuk a kibővített mátrixot. A vezérelemek oszlopaihoz tartoznak a kötött változók, a többihez a szabad változók.
:::

## 5. feladat

Határozzuk meg $4x^4 + 12x^3 + 17x^2 + 10x + 2$ racionális, majd az összes komplex gyökeit is, és ezek multiplicitását.

**Megoldás.**

**Racionális gyökök:**
$$\mathbf{x_1 = -\frac{1}{2} \quad \text{(multiplicitása 2)}}.$$

**Összes komplex gyök és multiplicitásuk:**
$$\mathbf{x_1 = -\frac{1}{2} \quad \text{(multiplicitása 2)}},$$
$$\mathbf{x_2 = -1 + i \quad \text{(multiplicitása 1)}},$$
$$\mathbf{x_3 = -1 - i \quad \text{(multiplicitása 1)}}.$$

**Gyöktényezős felbontás:**
$$4x^4 + 12x^3 + 17x^2 + 10x + 2 = 4\left(x + \frac{1}{2}\right)^2 (x + 1 - i)(x + 1 + i) = (2x + 1)^2 (x^2 + 2x + 2).$$

*Levezetés:*
1. **Racionális gyökteszt:**
   Legyen $f(x) = 4x^4 + 12x^3 + 17x^2 + 10x + 2$.
   Ha $\frac{p}{q}$ egy egyszerűsített alakú racionális gyök ($\lnko(p, q) = 1$):
   - $p \mid a_0 = 2 \implies p \in \{\pm 1, \pm 2\}$,
   - $q \mid a_4 = 4 \implies q \in \{1, 2, 4\}$.
   A lehetséges racionális gyökök jelöltjei:
   $$\pm 1, \quad \pm 2, \quad \pm \frac{1}{2}, \quad \pm \frac{1}{4}.$$
   Mivel $f(x)$ minden együtthatója szigorúan pozitív ($4, 12, 17, 10, 2 > 0$), ha $x \ge 0$, akkor $f(x) \ge 2 > 0$. Így $f(x)$-nek nem létezhet nemnegatív valós gyöke, elegendő csak a negatív számokat ellenőrizni:
   $$-1, \quad -2, \quad -\frac{1}{2}, \quad -\frac{1}{4}.$$
2. **Gyökkeresés és Horner-elrendezés:**
   - $x = -1$: $f(-1) = 4(-1)^4 + 12(-1)^3 + 17(-1)^2 + 10(-1) + 2 = 4 - 12 + 17 - 10 + 2 = 1 \ne 0$.
   - $x = -2$: $f(-2) = 4(16) + 12(-8) + 17(4) + 10(-2) + 2 = 64 - 96 + 68 - 20 + 2 = 18 \ne 0$.
   - $x = -\frac{1}{2}$:
     Készítsük el a Horner-táblázatot az $f(x)$ együtthatóira a $-\frac{1}{2}$ helyen:
     $$\begin{array}{c|ccccc}
     & 4 & 12 & 17 & 10 & 2 \\
     -\frac{1}{2} & 4 & 10 & 12 & 4 & \mathbf{0}
     \end{array}$$
     A maradék 0, tehát $x = -\frac{1}{2}$ valóban gyök!
     A kapott hányadospolinom:
     $$g(x) = 4x^3 + 10x^2 + 12x + 4 = 2(2x^3 + 5x^2 + 6x + 2).$$
3. **Multiplicitás vizsgálata:**
   Nézzük meg, hogy $x = -\frac{1}{2}$ többszörös gyök-e. Alkalmazzuk újra a Horner-elrendezést a $2x^3 + 5x^2 + 6x + 2$ polinomra a $-\frac{1}{2}$ helyen:
   $$\begin{array}{c|cccc}
   & 2 & 5 & 6 & 2 \\
   -\frac{1}{2} & 2 & 4 & 4 & \mathbf{0}
   \end{array}$$
   A maradék ismét 0, így $x = -\frac{1}{2}$ legalább kétszeres gyök!
   A megmaradt másodfokú hányadospolinom:
   $$2x^2 + 4x + 4 = 2(x^2 + 2x + 2).$$
   Helyettesítsük be $x = -\frac{1}{2}$-et a megmaradt $x^2 + 2x + 2$ kifejezésbe:
   $$\left(-\frac{1}{2}\right)^2 + 2\left(-\frac{1}{2}\right) + 2 = \frac{1}{4} - 1 + 2 = \frac{5}{4} \ne 0.$$
   Tehát $x = -\frac{1}{2}$ **pontosan 2 multiplicitású** racionális gyök.
4. **A további komplex gyökök meghatározása:**
   A hiányzó két gyök a megmaradt $x^2 + 2x + 2 = 0$ másodfokú egyenletből adódik:
   $$(x + 1)^2 + 1 = 0 \iff (x + 1)^2 = -1 \iff x + 1 = \pm i \iff x = -1 \pm i.$$
   Mivel ezek a számok nem valósak és különböznek egymástól (valamint a $-\frac{1}{2}$-től is), mindkettő multiplicitása 1.

::: elmelet
**Elméleti háttér — polinomok gyökei és multiplicitása.**
- *Racionális gyökteszt:* egész együtthatós $a_n x^n + \dots + a_0$ polinom tetszőleges $\frac{p}{q}$ racionális gyökére $p \mid a_0$ és $q \mid a_n$.
- *Horner-elrendezés:* gyors algoritmus a behelyettesítési érték kiszámítására és az $(x - c)$ gyöktényezővel való maradékos osztásra.
- *Multiplicitás:* a $c$ gyök multiplicitása $k$, ha $(x - c)^k \mid f(x)$, de $(x - c)^{k+1} \nmid f(x)$.
- Valós együtthatós polinom nemvalós komplex gyökei mindig konjugált párokban lépnek fel azonos multiplicitással.
:::

## 6. feladat

Adjuk meg az $x^2 - y^2 = 32$ diofantikus egyenlet összes pozitív egész megoldását.

**Megoldás.**

**Az összes pozitív egész megoldáspár:**
$$\mathbf{(x, y) \in \{(6, 2), (9, 7)\}}.$$

*Levezetés:*
1. **Szorzattá alakítás:**
   Alkalmazzuk a négyzetek különbségének azonosságát a bal oldalon:
   $$(x - y)(x + y) = 32.$$
2. **A szorzótényezők tulajdonságai:**
   Vezessük be az $u = x - y$ és $v = x + y$ jelöléseket.
   Mivel a feladat feltétele szerint $x, y \in \mathbb{Z}^+$ (azaz $x \ge 1, y \ge 1$ egész számok):
   - $v = x + y \ge 1 + 1 = 2 > 0$, így $v$ pozitív egész.
   - Mivel $u \cdot v = 32 > 0$ és $v > 0$, ebből következik, hogy $u = x - y > 0$ is szigorúan pozitív egész.
   - Mivel $y > 0$, ezért $x - y < x + y$, vagyis $u < v$.
   - **Paritásvizsgálat:**
     $$v - u = (x + y) - (x - y) = 2y.$$
     Mivel $2y$ páros egész szám, $u$ és $v$ különbsége páros, ami azt jelenti, hogy $u$ és $v$ **azonos paritásúak** (vagy mindkettő páros, vagy mindkettő páratlan).
     Mivel szorzatuk $u \cdot v = 32 = 2^5$ páros szám, nem lehet mindkettő páratlan, így $u$-nak és $v$-nek **mindkettőnek párosnak kell lennie**.
3. **Lehetséges osztópárok vizsgálata:**
   A 32 pozitív osztói: $1, 2, 4, 8, 16, 32$.
   A lehetséges $(u, v)$ párok, amelyekre $u < v$, $u \cdot v = 32$, és mindkét tag páros:
   - **1. eset: $u = 2, v = 16$.**
     $$\begin{cases} x - y = 2 \\ x + y = 16 \end{cases}$$
     A két egyenletet összeadva: $2x = 18 \implies x = 9$.
     Kivonva a másodikat az elsőből: $2y = 14 \implies y = 7$.
     Mindkettő pozitív egész.
     *Ellenőrzés:* $9^2 - 7^2 = 81 - 49 = 32$. Helyes!
   - **2. eset: $u = 4, v = 8$.**
     $$\begin{cases} x - y = 4 \\ x + y = 8 \end{cases}$$
     A két egyenletet összeadva: $2x = 12 \implies x = 6$.
     Kivonva: $2y = 4 \implies y = 2$.
     Mindkettő pozitív egész.
     *Ellenőrzés:* $6^2 - 2^2 = 36 - 4 = 32$. Helyes!
4. **Teljesség:**
   Mivel $u < v$ és $u \cdot v = 32$, szükségképpen $u < \sqrt{32} \approx 5{,}65$. Az $5{,}65$-nél kisebb páros pozitív egészek kizárólag a 2 és a 4, így más eset nem létezik.
   *(Az egyetlen további pozitív osztópár az $u = 1, v = 32$ volna, de itt $u$ páratlan és $v$ páros, a paritásuk különbözik, ami $2x = 33 \implies x = \frac{33}{2} \notin \mathbb{Z}$ nem egész megoldásra vezetne.)*
   Az egyenletnek tehát pontosan két pozitív egész megoldáspárja van: $(6, 2)$ és $(9, 7)$.

::: elmelet
**Elméleti háttér — szorzattá alakítható diofantikus egyenletek.**
- Az $x^2 - y^2 = c$ típusú egyenletek az $(x - y)(x + y) = c$ faktorizációval a $c$ egész szám osztópárjainak felbontására vezethetők vissza.
- A paritáskulcs: $x + y$ és $x - y$ paritása mindig megegyezik, mert összegük és különbségük ($2x$, illetve $2y$) páros. Emiatt $c \equiv 2 \pmod 4$ esetén az egyenletnek egyáltalán nincs egész megoldása, páros $c$ esetén pedig mindkét tényezőnek párosnak kell lennie.
:::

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
