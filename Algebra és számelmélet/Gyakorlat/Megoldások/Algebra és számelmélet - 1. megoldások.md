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
