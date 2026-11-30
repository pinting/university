<!-- Generated file, do not edit! Source: Algebra és számelmélet/Gyakorlat/Megoldások/, regenerate with: make concat -->

# Algebra és számelmélet – 1. feladatsor – megoldások

## 1. feladat

Oldjuk meg az alábbi lineáris egyenletrendszereket.

(1)
$$\begin{aligned} -x + 3y + 3z &= 2 \\ 3x + y + z &= 4 \\ 2x - 2y + 3z &= 10 \end{aligned}$$

(2)
$$\begin{aligned} 2x + 3y + z &= 11 \\ x - y - 2z &= -7 \\ 3x + 2y - z &= 2 \end{aligned}$$

(3)
$$\begin{aligned} x - y + z + t &= 2 \\ -3x + 0y + 0z + 3t &= 0 \\ -2x - y + z + 4t &= 2 \\ 4x - y + z - 2t &= 2 \end{aligned}$$

**Megoldás.**

**(1)** Az első egyenlet 3-szorosát a másodikhoz, 2-szeresét a harmadikhoz adva:
$$10y + 10z = 10, \qquad 4y + 9z = 14.$$
Az elsőből $y = 1 - z$, ezt behelyettesítve $4 - 4z + 9z = 14$, azaz $z = 2$, $y = -1$. Végül $x = 3y + 3z - 2 = 1$. **Egyetlen megoldás: $(x, y, z) = (1, -1, 2)$.** (Ellenőrzés: $-1 - 3 + 6 = 2$, $3 - 1 + 2 = 4$, $2 + 2 + 6 = 10$.)

**(2)** (A lapon „$x + -y - 2z = -7$" áll, azaz $x - y - 2z = -7$.) A második egyenletből $x = y + 2z - 7$. Behelyettesítve:
$$\text{első: } 2(y + 2z - 7) + 3y + z = 11 \iff 5y + 5z = 25,$$
$$\text{harmadik: } 3(y + 2z - 7) + 2y - z = 2 \iff 5y + 5z = 23.$$
A kettő ellentmond egymásnak ($25 \ne 23$), tehát **nincs megoldás**.

**(3)** A második egyenletből $-3x + 3t = 0$, azaz $t = x$. Ezt a többibe helyettesítve:
$$\text{első: } 2x - y + z = 2, \quad \text{harmadik: } 2x - y + z = 2, \quad \text{negyedik: } 2x - y + z = 2.$$
Mindhárom ugyanaz az egyenlet, így $z = 2 - 2x + y$. **Végtelen sok megoldás**, két szabad paraméterrel:
$$(x, y, z, t) = (x,\ y,\ 2 - 2x + y,\ x), \qquad x, y \in \mathbb{R}.$$

::: elmelet
**Elméleti háttér — Gauss-elimináció.** Az **elemi sorműveletek** (egyenlet szorzása nem nulla számmal, egyenlet többszörösének hozzáadása egy másikhoz, egyenletek cseréje) nem változtatják meg a megoldáshalmazt, mert megfordíthatók. Ezekkel lépcsős alakra hozzuk a rendszert. Ekkor: ha van $0 = c$ ($c \ne 0$) tilos sor, nincs megoldás; különben a vezéregyes nélküli oszlopok ismeretlenjei **szabad paraméterek**, és ha van ilyen, végtelen sok, ha nincs, pontosan egy megoldás van.
:::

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

Valós együtthatós lineáris egyenletrendszer megoldásainak száma mindig $0$, $1$ vagy $\infty$. Egy-egy (minél egyszerűbb) példa, illetve N, ha az eset lehetetlen:

| Általános | $t = 0$ | $t = 1$ | $t = \infty$ |
|:---:|:---:|:---:|:---:|
| $m < n$ | $x = 0$, $x = 1$ | $x = 1$, $2x = 2$ | $0x = 0$, $0x = 0$ |
| $m = n$ | $0x = 1$ | $x = 1$ | $0x = 0$ |
| $m > n$ | $0x + 0y = 1$ | N | $x + y = 0$ |

| Homogén | $t = 0$ | $t = 1$ | $t = \infty$ |
|:---:|:---:|:---:|:---:|
| $m < n$ | N | $x = 0$, $2x = 0$ | $0x = 0$, $0x = 0$ |
| $m = n$ | N | $x = 0$ | $0x = 0$ |
| $m > n$ | N | N | $x + y = 0$ |

Indoklás a lehetetlen esetekre:

- **Homogén, $t = 0$:** a csupa nulla vektor mindig megoldás.
- **$m > n$, $t = 1$:** Gauss-eliminációval a lépcsős alakban legfeljebb $n < m$ vezérelem van, tehát van szabad ismeretlen; ha a rendszer megoldható, akkor végtelen sok megoldása van.

::: elmelet
**Elméleti háttér — a megoldások száma.** Egy test feletti lineáris egyenletrendszer megoldásainak száma $0$, $1$ vagy végtelen (végtelen test esetén): ha két különböző megoldás van, a különbségük a homogén rendszer nemtriviális megoldása, és annak minden skalárszorosát hozzáadva újabb megoldást kapunk. **Homogén** rendszernek mindig megoldása a nullvektor. Ha az ismeretlenek száma nagyobb a vezérelemek lehetséges számánál (az egyenletek számánál), mindig van szabad ismeretlen, így $t = 1$ lehetetlen.
:::

## 3. feladat

Adott 1849 szám úgy, hogy közülük bármelyik 1848 összege 1849. Melyek ezek a számok?

**Megoldás.**

Legyenek a számok $a_1, \dots, a_{1849}$, összegük $S$. Az $a_i$-t kihagyva a maradék összege $S - a_i = 1849$, tehát $a_i = S - 1849$ **minden $i$-re ugyanaz**, mondjuk $a$. Ekkor $S = 1849a$, és $1848a = 1849$, azaz
$$a_1 = a_2 = \dots = a_{1849} = \frac{1849}{1848}.$$

::: elmelet
**Elméleti háttér — szimmetria kihasználása.** Ha egy feltétel minden indexre ugyanaz („bármelyik 1848 összege”), érdemes az **összes** elem összegét bevezetni: a feltételből minden elem ugyanazzal a kifejezéssel áll elő, tehát mind egyenlők. Ez valójában egy speciális lineáris egyenletrendszer, amelynek a mátrixa $J - I$ alakú ($J$ a csupa-1 mátrix), és amely invertálható, így a megoldás egyértelmű.
:::

## 4. feladat

Mely valós $c$-re hány valós megoldása van az alábbi egyenletrendszernek? A $c = 2$ esetben adjuk meg $z$ értékét annál a megoldásnál, melynél az $xy$ szorzat maximális.
$$\begin{aligned} x + 2z &= 1 \\ y - cz &= 1 \\ x + cy - 2z &= 3 \end{aligned}$$

**Megoldás.**

Az első egyenletből $x = 1 - 2z$, a másodikból $y = 1 + cz$. A harmadikba helyettesítve:
$$(1 - 2z) + c(1 + cz) - 2z = 3 \iff (c^2 - 4)z = 2 - c.$$

- **$c \neq \pm 2$:** $z = \frac{2 - c}{c^2 - 4} = -\frac{1}{c + 2}$, és ebből $x$, $y$ egyértelmű: **pontosan egy megoldás**.
- **$c = 2$:** $0 \cdot z = 0$, $z$ szabad: **végtelen sok megoldás**.
- **$c = -2$:** $0 \cdot z = 4$: **nincs megoldás**.

A $c = 2$ esetben $x = 1 - 2z$, $y = 1 + 2z$, így
$$xy = (1 - 2z)(1 + 2z) = 1 - 4z^2 \le 1,$$
és a maximum pontosan $z = 0$-nál van. **A keresett érték $z = 0$** (ekkor $x = y = 1$).

::: elmelet
**Elméleti háttér — paraméteres rendszer.** Kiküszöbölés után a rendszer egyetlen $\alpha(c)\,z = \beta(c)$ egyenletre redukálódik. Három eset: $\alpha(c) \ne 0$ — egyértelmű megoldás; $\alpha(c) = 0 = \beta(c)$ — $z$ szabad, végtelen sok megoldás; $\alpha(c) = 0 \ne \beta(c)$ — ellentmondás. A maximumkeresés a szabad paraméter függvényében egy egyváltozós szélsőérték-feladat (itt teljes négyzet).
:::

## 5. feladat

Ha egy $\mathbb{Q}$ feletti homogén lineáris egyenletrendszernek van nemtriviális komplex megoldása, akkor hány racionális megoldása van? Ha egy $\mathbb{R}$ feletti lineáris egyenletrendszernek van komplex nem valós megoldása, akkor hány valós megoldása van?

**Megoldás.**

**Első kérdés: végtelen sok racionális megoldása van.** A Gauss-elimináció csak a négy alapműveletet használja, így a racionális együtthatós $A$ mátrix lépcsős alakja (és rangja) ugyanaz, akár $\mathbb{Q}$, akár $\mathbb{C}$ felett végezzük. Ha van nemtriviális komplex megoldás, akkor $\operatorname{rang} A$ kisebb az ismeretlenek számánál, azaz van szabad ismeretlen. A szabad ismeretleneknek tetszőleges racionális értéket adva racionális megoldást kapunk; így végtelen sok (megszámlálhatóan végtelen) racionális megoldás van. Pl. ha $v$ nemtriviális racionális megoldás, akkor $qv$ is az minden $q \in \mathbb{Q}$-ra.

**Második kérdés: végtelen sok valós megoldása van.** Legyen $A\mathbf{z} = \mathbf{b}$ ($A$, $\mathbf{b}$ valós), és $\mathbf{z} = \mathbf{u} + i\mathbf{v}$ megoldás, ahol $\mathbf{u}, \mathbf{v}$ valós vektorok és $\mathbf{v} \neq \mathbf{0}$. Ekkor $A\mathbf{u} + iA\mathbf{v} = \mathbf{b}$, és a valós, illetve képzetes részeket összevetve $A\mathbf{u} = \mathbf{b}$, $A\mathbf{v} = \mathbf{0}$. Így $\mathbf{u} + t\mathbf{v}$ minden $t \in \mathbb{R}$-re valós megoldás, és ezek különbözőek.

::: elmelet
**Elméleti háttér — a rang nem függ a testbővítéstől.** A Gauss-elimináció csak a négy alapműveletet használja, ezért ha az együtthatók egy $K$ részteshez (pl. $\mathbb Q$, $\mathbb R$) tartoznak, a lépcsős alak és a rang ugyanaz $K$ felett és a bővebb test ($\mathbb C$) felett is. Valós rendszer komplex megoldásánál a **valós és képzetes rész szétválasztása** két valós rendszert ad: $A\mathbf u = \mathbf b$, $A\mathbf v = \mathbf 0$.
:::

## 6. feladat

Az $AB$, $BA$, $BC$, $CB - C$ műveletek közül végezzük el az elvégezhetőket, ha
$$A = \begin{pmatrix} 2 & -1 & 1 \\ 0 & 2 & -2 \end{pmatrix}, \quad B = \begin{pmatrix} 1 & 3 \\ 2 & 1 \end{pmatrix}, \quad C^T = \begin{pmatrix} 1 & 2 & -1 \\ 3 & 0 & 1 \end{pmatrix}.$$

**Megoldás.**

A méretek: $A$ $2 \times 3$-as, $B$ $2 \times 2$-es, $C$ $3 \times 2$-es, mert
$$C = \begin{pmatrix} 1 & 3 \\ 2 & 0 \\ -1 & 1 \end{pmatrix}.$$

- $AB$: $(2 \times 3)(2 \times 2)$ – **nem végezhető el.**
- $BA$: $(2 \times 2)(2 \times 3) = 2 \times 3$:
$$BA = \begin{pmatrix} 1 & 3 \\ 2 & 1 \end{pmatrix}\begin{pmatrix} 2 & -1 & 1 \\ 0 & 2 & -2 \end{pmatrix} = \begin{pmatrix} 2 & 5 & -5 \\ 4 & 0 & 0 \end{pmatrix}.$$
- $BC$: $(2 \times 2)(3 \times 2)$ – **nem végezhető el.**
- $CB - C$: $CB$ $(3 \times 2)(2 \times 2) = 3 \times 2$, ugyanakkora, mint $C$:
$$CB = \begin{pmatrix} 7 & 6 \\ 2 & 6 \\ 1 & -2 \end{pmatrix}, \qquad CB - C = \begin{pmatrix} 6 & 3 \\ 0 & 6 \\ 2 & -3 \end{pmatrix}.$$

::: elmelet
**Elméleti háttér — mátrixszorzás és méretek.** Az $AB$ szorzat pontosan akkor értelmezett, ha $A$ oszlopainak száma egyenlő $B$ sorainak számával; ekkor $(n \times m)(m \times k) = n \times k$, és $(AB)_{ij} = \sum_r a_{ir}b_{rj}$ („$i$-edik sor szor $j$-edik oszlop”). Összeadni csak azonos méretű mátrixokat lehet. A transzponálás felcseréli a sorokat és oszlopokat ($(C^T)^T = C$).
:::

## 7. feladat

Végezzük el az alábbi mátrixműveleteket, ha lehetséges: $A + A$, $A + B$, $AB$, $AC$, $AC^T$, $DD^T$, $D^TD$, $AC + 2C$, $AD - 3D$, $D^2$, $BC$, $CB$. Itt
$$A = \begin{pmatrix} 2 & 1 & 0 \\ 1 & 2 & -1 \\ 0 & 1 & 2 \end{pmatrix}, \quad B = \begin{pmatrix} 2 & -1 & 3 \end{pmatrix}, \quad C = \begin{pmatrix} -2 \\ 1 \\ 2 \end{pmatrix}, \quad D = \begin{pmatrix} 1 & -1 \\ 2 & 0 \\ -1 & 2 \end{pmatrix}.$$

**Megoldás.**

Méretek: $A$: $3 \times 3$, $B$: $1 \times 3$, $C$: $3 \times 1$, $D$: $3 \times 2$.

- $A + A = 2A = \begin{pmatrix} 4 & 2 & 0 \\ 2 & 4 & -2 \\ 0 & 2 & 4 \end{pmatrix}$.
- $A + B$: különböző méretűek – **nem végezhető el.**
- $AB$: $(3 \times 3)(1 \times 3)$ – **nem végezhető el.**
- $AC = \begin{pmatrix} -3 \\ -2 \\ 5 \end{pmatrix}$.
- $AC^T$: $(3 \times 3)(1 \times 3)$ – **nem végezhető el.**
- $DD^T = \begin{pmatrix} 2 & 2 & -3 \\ 2 & 4 & -2 \\ -3 & -2 & 5 \end{pmatrix}$ (szimmetrikus, $3 \times 3$).
- $D^TD = \begin{pmatrix} 6 & -3 \\ -3 & 5 \end{pmatrix}$ (szimmetrikus, $2 \times 2$).
- $AC + 2C = \begin{pmatrix} -3 \\ -2 \\ 5 \end{pmatrix} + \begin{pmatrix} -4 \\ 2 \\ 4 \end{pmatrix} = \begin{pmatrix} -7 \\ 0 \\ 9 \end{pmatrix}$.
- $AD - 3D$: $AD = \begin{pmatrix} 4 & -2 \\ 6 & -3 \\ 0 & 4 \end{pmatrix}$, így $AD - 3D = \begin{pmatrix} 1 & 1 \\ 0 & -3 \\ 3 & -2 \end{pmatrix}$.
- $D^2$: $(3 \times 2)(3 \times 2)$ – **nem végezhető el.**
- $BC = (2 \cdot (-2) + (-1) \cdot 1 + 3 \cdot 2) = (1)$, egy $1 \times 1$-es mátrix.
- $CB = \begin{pmatrix} -4 & 2 & -6 \\ 2 & -1 & 3 \\ 4 & -2 & 6 \end{pmatrix}$ ($3 \times 3$-as, 1 rangú).

::: elmelet
**Elméleti háttér — mátrixműveletek.** Az összeadás és a skalárral szorzás elemenként történik (azonos méret kell), a szorzás „sor-oszlop” szabállyal. Hasznos megfigyelések: $DD^T$ és $D^TD$ mindig értelmezett és **szimmetrikus** ($(DD^T)^T = DD^T$); egy oszlop- és egy sorvektor szorzata ($CB$) **1 rangú** mátrix (minden sora ugyanannak a sornak többszöröse), míg a fordított sorrendű szorzat ($BC$) egy szám (skaláris szorzat).
:::

## 8. feladat

Bizonyítsuk be, hogy két felső háromszögmátrix szorzata is felső háromszögmátrix.

**Megoldás.**

Legyenek $A = (a_{ij})$, $B = (b_{ij})$ $n \times n$-es felső háromszögmátrixok: $a_{ij} = 0$ és $b_{ij} = 0$, ha $i > j$. Legyen $i > j$. Ekkor
$$(AB)_{ij} = \sum_{k=1}^{n} a_{ik} b_{kj}.$$
Minden tagban vagy $k < i$, és akkor $a_{ik} = 0$; vagy $k \ge i > j$, és akkor $b_{kj} = 0$. Tehát $(AB)_{ij} = 0$ minden $i > j$-re, azaz $AB$ felső háromszögmátrix. $\blacksquare$

::: elmelet
**Elméleti háttér — indexes érvelés mátrixszorzatra.** Szorzat egy elemének eltűnését úgy látjuk be, hogy a $\sum_k a_{ik}b_{kj}$ összeg **minden tagjáról** megmutatjuk, hogy valamelyik tényezője $0$. A felső háromszög tulajdonság ($a_{ik} = 0$, ha $i > k$) és az összegzési index két esete ($k < i$ vagy $k \ge i$) lefedi az összes tagot.
:::

## 9. feladat

Bizonyítsuk be, hogy a mátrixszorzás asszociatív, azaz ha $A \in \mathbb{R}^{n \times m}$, $B \in \mathbb{R}^{m \times k}$ és $C \in \mathbb{R}^{k \times \ell}$, akkor $(AB)C = A(BC)$.

**Megoldás.**

Mindkét oldal $n \times \ell$-es. Az $(i, j)$ elemek:
$$((AB)C)_{ij} = \sum_{s=1}^{k} (AB)_{is}\,c_{sj} = \sum_{s=1}^{k}\sum_{r=1}^{m} a_{ir}b_{rs}c_{sj},$$
$$(A(BC))_{ij} = \sum_{r=1}^{m} a_{ir}\,(BC)_{rj} = \sum_{r=1}^{m}\sum_{s=1}^{k} a_{ir}b_{rs}c_{sj}.$$
A két véges összeg csak az összegzés sorrendjében különbözik (a valós számok összeadása kommutatív és asszociatív, és a szorzás disztributív), tehát egyenlők. $\blacksquare$

::: elmelet
**Elméleti háttér — asszociativitás a skalárok tulajdonságaiból.** A mátrixszorzás asszociativitása elemenként egy **kettős összeg** átrendezése: a véges összegek sorrendje felcserélhető, mert a test összeadása kommutatív és asszociatív, a szorzás pedig disztributív. Ugyanez a bizonyítás bármely kommutatív gyűrű feletti mátrixokra működik.
:::

## 10. feladat

Ha
$$\begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix} N = \begin{pmatrix} 2 & -3 & 4 \\ 0 & 0 & 0 \end{pmatrix},$$
akkor mi az $N$ mátrix második sorának első eleme?

**Megoldás.**

$N$ $2 \times 3$-as; legyenek sorai $\mathbf{n}_1$, $\mathbf{n}_2$. A szorzat sorai a bal oldali mátrix sorai szerinti lineáris kombinációk:
$$\begin{pmatrix} 0 & -1 \\ 0 & 0 \end{pmatrix} N = \begin{pmatrix} -\mathbf{n}_2 \\ \mathbf{0} \end{pmatrix} = \begin{pmatrix} 2 & -3 & 4 \\ 0 & 0 & 0 \end{pmatrix}.$$
Tehát $\mathbf{n}_2 = (-2, 3, -4)$, és **$N$ második sorának első eleme $-2$**. ($N$ első sora tetszőleges lehet.)

::: elmelet
**Elméleti háttér — sorok lineáris kombinációja.** Az $AN$ szorzat $i$-edik sora $N$ sorainak lineáris kombinációja, az együtthatók $A$ $i$-edik sorának elemei: $(AN)_{i\cdot} = \sum_k a_{ik}\,N_{k\cdot}$. (Hasonlóan $NA$ oszlopai $N$ oszlopainak kombinációi.) Így egy mátrixegyenletből közvetlenül kiolvasható, mely sorokra van feltétel és melyek szabadok.
:::

## 11. feladat

Adjuk meg azokat az $A \in \mathbb{R}^{2 \times 2}$ mátrixokat, melyekre
$$\begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix} A = A^T \begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix}.$$

**Megoldás.**

Legyen $M = \begin{pmatrix} 2 & -1 \\ -4 & 2 \end{pmatrix}$, $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$. Ekkor
$$MA = \begin{pmatrix} 2a - c & 2b - d \\ -4a + 2c & -4b + 2d \end{pmatrix}, \qquad A^TM = \begin{pmatrix} 2a - 4c & -a + 2c \\ 2b - 4d & -b + 2d \end{pmatrix}.$$
Az elemenkénti egyenlőség:

- $(1,1)$: $2a - c = 2a - 4c \Rightarrow c = 0$;
- $(2,2)$: $-4b + 2d = -b + 2d \Rightarrow b = 0$;
- $(1,2)$: $2b - d = -a + 2c \Rightarrow a = d$;
- $(2,1)$: $-4a + 2c = 2b - 4d \Rightarrow a = d$.

**A megoldások: $A = \begin{pmatrix} a & 0 \\ 0 & a \end{pmatrix} = aI$, $a \in \mathbb{R}$.**

::: elmelet
**Elméleti háttér — mátrixegyenlet mint lineáris rendszer.** Egy ismeretlen mátrixra vonatkozó egyenlet (itt $MA = A^TM$) az elemekre nézve **lineáris egyenletrendszer**: mindkét oldalt kiszámoljuk, és az elemeket összevetjük. A megoldáshalmaz altér (itt az $I$ skalárszorosai), mert az egyenlet homogén és lineáris az $A$ elemeiben.
:::

## 12. feladat

Számítsuk ki az $5 \times 5$-ös $N = ((n_{ij}))$ mátrix első öt hatványát, ahol $n_{ij} = 1$, ha $j - i = 1$, és $0$ egyébként. Tegyük fel, hogy egy $n \times n$-es $M = ((m_{ij}))$ mátrix főátlójában és ez alatt csupa nulla van (azaz $m_{ij} = 0$, ha $i \ge j$). Bizonyítsuk be, hogy $M^n = 0$.

**Megoldás.**

$N$-ben az egyesek a főátló feletti első mellékátlóban állnak. Indukcióval: $(N^k)_{ij} = 1$, ha $j - i = k$, és $0$ egyébként. Valóban, $(N^{k+1})_{ij} = \sum_s (N^k)_{is} N_{sj}$, és egy tag csak $s = i + k$ és $j = s + 1$ esetén nem nulla, azaz ha $j = i + k + 1$. Tehát
$$N = \begin{pmatrix} 0&1&0&0&0\\0&0&1&0&0\\0&0&0&1&0\\0&0&0&0&1\\0&0&0&0&0 \end{pmatrix}, \quad N^2 = \begin{pmatrix} 0&0&1&0&0\\0&0&0&1&0\\0&0&0&0&1\\0&0&0&0&0\\0&0&0&0&0 \end{pmatrix}, \quad N^3 = \begin{pmatrix} 0&0&0&1&0\\0&0&0&0&1\\0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0 \end{pmatrix},$$
$$N^4 = \begin{pmatrix} 0&0&0&0&1\\0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0\\0&0&0&0&0 \end{pmatrix}, \qquad N^5 = 0.$$

**Általános állítás.** Ha $m_{ij} = 0$ minden $i \ge j$-re, akkor indukcióval: $(M^k)_{ij} = 0$, ha $j - i < k$. $k = 1$-re ez a feltétel. Ha $k$-ra igaz, akkor
$$(M^{k+1})_{ij} = \sum_{s} (M^k)_{is}\,m_{sj},$$
és egy tag csak akkor lehet nem nulla, ha $s - i \ge k$ és $j - s \ge 1$, azaz $j - i \ge k + 1$. Tehát $j - i < k + 1$ esetén $(M^{k+1})_{ij} = 0$. Mivel $j - i \le n - 1 < n$ mindig, $M^n = 0$. $\blacksquare$

::: elmelet
**Elméleti háttér — szigorúan felső háromszögmátrix nilpotens.** Ha $m_{ij} = 0$ minden $i \ge j$-re, akkor indukcióval $M^k$ nem nulla elemei csak a főátló fölötti $k$-adik mellékátlón és afölött lehetnek: minden szorzás legalább eggyel „feljebb tolja” a nem nulla sávot. $n \times n$-es mátrixban csak $n - 1$ mellékátló van a főátló fölött, ezért $M^n = 0$. (A „nilpotens” mátrixok tipikus példája a **shift-mátrix** $N$.)
:::

## 13. feladat

Invertáljuk Gauss-elimináció segítségével az alábbi mátrixokat. Ellenőrizzük szorzással a kapott eredményeket. Írjuk fel a harmadik és a negyedik mátrix inverzét a ferde kifejtési tételből kapott képlet segítségével is.
$$\begin{pmatrix} 3 & 5 \\ 1 & 2 \end{pmatrix}, \quad \begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}, \quad \begin{pmatrix} a & b \\ c & d \end{pmatrix}, \quad \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 1 & -1 & 2 \\ 0 & 1 & -3 \\ 0 & 0 & 1 \end{pmatrix}$$

**Megoldás.**

**1.** $\begin{pmatrix} 3 & 5 \\ 1 & 2 \end{pmatrix}$: Gauss-elimináció a $[A \mid I]$ mátrixon:
$$\left(\begin{array}{cc|cc} 3 & 5 & 1 & 0 \\ 1 & 2 & 0 & 1 \end{array}\right) \to \left(\begin{array}{cc|cc} 1 & 2 & 0 & 1 \\ 3 & 5 & 1 & 0 \end{array}\right) \to \left(\begin{array}{cc|cc} 1 & 2 & 0 & 1 \\ 0 & -1 & 1 & -3 \end{array}\right) \to \left(\begin{array}{cc|cc} 1 & 0 & 2 & -5 \\ 0 & 1 & -1 & 3 \end{array}\right).$$
$A^{-1} = \begin{pmatrix} 2 & -5 \\ -1 & 3 \end{pmatrix}$. Ellenőrzés: $\begin{pmatrix} 3 & 5 \\ 1 & 2 \end{pmatrix}\begin{pmatrix} 2 & -5 \\ -1 & 3 \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$.

**2.** $\begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}$: sorcsere, majd mindkét sor $(-1)$-szerese adja az inverzet, ami **önmaga**: $\begin{pmatrix} 0 & -1 \\ -1 & 0 \end{pmatrix}^2 = I$.

**3.** $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$: pontosan akkor invertálható, ha $\Delta = ad - bc \neq 0$. Ha $a \neq 0$: a második sorból kivonva az első $\frac ca$-szorosát $\left(0,\ \frac{\Delta}{a} \mid -\frac ca,\ 1\right)$ adódik; ezt $\frac a\Delta$-val szorozva, majd az első sorból kivonva a megfelelő többszörösét és az első sort $a$-val osztva:
$$A^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}.$$
(Ha $a = 0$, akkor $\Delta \ne 0$ miatt $c \ne 0$, és sorcsere után ugyanez jön ki.)

*A ferde kifejtési tételből* (adjungált mátrixszal): $A^{-1} = \frac{1}{\det A}\operatorname{adj}(A)$, ahol $\operatorname{adj}(A)_{ij} = (-1)^{i+j}M_{ji}$ (az előjeles aldeterminánsok mátrixának transzponáltja). Itt az előjeles aldeterminánsok $A_{11} = d$, $A_{12} = -c$, $A_{21} = -b$, $A_{22} = a$, transzponálva ugyanazt a képletet kapjuk.

**4.** $M = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix}$. Gauss-elimináció:

- $S_3 \leftarrow S_3 - 2S_1$: $(0, 3, -2 \mid -2, 0, 1)$;
- $S_2 \leftarrow \frac12 S_2$: $(0, 1, -\frac12 \mid 0, \frac12, 0)$;
- $S_3 \leftarrow S_3 - 3S_2$: $(0, 0, -\frac12 \mid -2, -\frac32, 1)$, majd $S_3 \leftarrow -2S_3$: $(0, 0, 1 \mid 4, 3, -2)$;
- $S_2 \leftarrow S_2 + \frac12 S_3$: $(0, 1, 0 \mid 2, 2, -1)$;
- $S_1 \leftarrow S_1 - S_3 + S_2$: $(1, 0, 0 \mid -1, -1, 1)$.

$$M^{-1} = \begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix}.$$

*Ferde kifejtéssel:* $\det M = 1 \cdot (0 + 1) - (-1)(0 + 2) + 1 \cdot (0 - 4) = -1$. Az előjeles aldeterminánsok:
$$A_{11} = 1,\ A_{12} = -2,\ A_{13} = -4,\quad A_{21} = 1,\ A_{22} = -2,\ A_{23} = -3,\quad A_{31} = -1,\ A_{32} = 1,\ A_{33} = 2.$$
$$M^{-1} = \frac{1}{-1}\begin{pmatrix} A_{11} & A_{21} & A_{31} \\ A_{12} & A_{22} & A_{32} \\ A_{13} & A_{23} & A_{33} \end{pmatrix} = -\begin{pmatrix} 1 & 1 & -1 \\ -2 & -2 & 1 \\ -4 & -3 & 2 \end{pmatrix},$$
ugyanaz. Ellenőrzés: $MM^{-1} = I$ (pl. az első sor és első oszlop szorzata $-1 - 2 + 4 = 1$, az első sor és második oszlopé $-1 - 2 + 3 = 0$ stb.).

**5.** $U = \begin{pmatrix} 1 & -1 & 2 \\ 0 & 1 & -3 \\ 0 & 0 & 1 \end{pmatrix}$ felső háromszögmátrix, visszahelyettesítéssel: $S_2 \leftarrow S_2 + 3S_3$, $S_1 \leftarrow S_1 - 2S_3$, majd $S_1 \leftarrow S_1 + S_2$:
$$U^{-1} = \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix}.$$
Ellenőrzés: pl. az első sor és harmadik oszlop szorzata $1 - 3 + 2 = 0$.

::: elmelet
**Elméleti háttér — inverz Gauss-eliminációval és adjungálttal.** Ha az $[A \mid I]$ mátrixot sorműveletekkel $[I \mid X]$ alakra hozzuk, akkor $X = A^{-1}$ (a sorműveletek elemi mátrixokkal való balról szorzások, és $EA = I \Rightarrow E = A^{-1}$). Másik út a **ferde kifejtési tétel**: $\sum_j a_{ij}A_{kj} = \delta_{ik}\det A$, amiből $A^{-1} = \frac{1}{\det A}\operatorname{adj}(A)$, ahol $\operatorname{adj}(A)$ az előjeles aldeterminánsok mátrixának **transzponáltja**. $A$ pontosan akkor invertálható, ha $\det A \ne 0$.
:::

## 14. feladat

Bizonyítsuk be, hogy invertálható mátrixok szorzata is invertálható. Adjunk ellenpéldát a következő állításra: invertálható mátrixok összege is invertálható.

**Megoldás.**

Ha $A$ és $B$ invertálható ($n \times n$-es), akkor
$$(AB)(B^{-1}A^{-1}) = A(BB^{-1})A^{-1} = AA^{-1} = I, \qquad (B^{-1}A^{-1})(AB) = B^{-1}(A^{-1}A)B = I,$$
tehát $AB$ invertálható, és $(AB)^{-1} = B^{-1}A^{-1}$.

**Ellenpélda az összegre:** $I$ és $-I$ invertálható, de $I + (-I) = 0$ nem.

::: elmelet
**Elméleti háttér — invertálható mátrixok csoportja.** Az invertálható $n \times n$-es mátrixok szorzásra **csoportot** alkotnak ($GL_n$): zárt a szorzásra, $(AB)^{-1} = B^{-1}A^{-1}$ (fordított sorrend — mint a ruha felvétele és levétele), és van egységelem. Összeadásra viszont nem zárt: az invertálhatóság nem lineáris tulajdonság, egy ellenpélda elég.
:::

## 15. feladat

Bizonyítsuk be, hogy $(AB)^T = B^T A^T$, és ha $A \in \mathbb{R}^{n \times n}$ invertálható, akkor $A^T$ is invertálható, továbbá $(A^T)^{-1} = (A^{-1})^T$.

**Megoldás.**

$$((AB)^T)_{ij} = (AB)_{ji} = \sum_k a_{jk}b_{ki} = \sum_k (B^T)_{ik}(A^T)_{kj} = (B^TA^T)_{ij}.$$
Ha $A$ invertálható, akkor ezt felhasználva
$$A^T(A^{-1})^T = (A^{-1}A)^T = I^T = I, \qquad (A^{-1})^TA^T = (AA^{-1})^T = I,$$
tehát $A^T$ invertálható, és $(A^T)^{-1} = (A^{-1})^T$. $\blacksquare$

::: elmelet
**Elméleti háttér — transzponálás és szorzás.** $(AB)^T = B^TA^T$ (fordított sorrend), ami elemenként a $\sum_k a_{jk}b_{ki}$ összeg kétféle olvasata. Ebből az inverz is „átvihető”: egy mátrix inverzének ellenőrzéséhez elég megmutatni, hogy mindkét oldalról szorozva az egységmátrixot adja, és a transzponálás az egységmátrixot önmagába viszi.
:::

## 16. feladat

Egy mátrix első két sorát megcseréljük. Hogyan változik meg az inverze?

**Megoldás.**

Az első két sor cseréje balról szorzás a $P$ permutációmátrixszal (az egységmátrix első két sorát cseréljük fel): $A' = PA$. Nyilván $P^2 = I$, így $P^{-1} = P$, és
$$(A')^{-1} = (PA)^{-1} = A^{-1}P^{-1} = A^{-1}P.$$
Jobbról $P$-vel szorozva az oszlopok cserélődnek: **az inverz első két oszlopa cserélődik fel.**

::: elmelet
**Elméleti háttér — elemi mátrixok.** Minden elemi sorművelet egy **elemi mátrixszal** való balról szorzás (az egységmátrixon végrehajtott ugyanazon művelet). A sorcsere mátrixa $P$, és $P^{-1} = P$. Mivel $(PA)^{-1} = A^{-1}P^{-1}$, és jobbról szorzás **oszlopműveletet** jelent, a sorcsere az inverzben a megfelelő oszlopok cseréjét okozza.
:::

## 17. feladat

Döntsük el, melyek igazak az alábbi következtetések közül.

(a) Ha az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszernek létezik egynél több megoldása, akkor az $A\mathbf{x} = \mathbf{0}$ homogén lineáris egyenletrendszernek létezik nem triviális megoldása.

(b) Ha az $A\mathbf{x} = \mathbf{0}$ homogén lineáris egyenletrendszernek létezik nem triviális megoldása, akkor az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszernek létezik egynél több megoldása.

(c) Ha $A \in \mathbb{R}^{5 \times 5}$, $\mathbf{b} \in \mathbb{R}^5$, és az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek egyértelmű a megoldása, akkor bármely $\mathbf{c} \in \mathbb{R}^5$-re létezik megoldása az $A\mathbf{x} = \mathbf{c}$ egyenletrendszernek is.

(d) Ha $A \in \mathbb{R}^{6 \times 5}$, $\mathbf{b} \in \mathbb{R}^6$, és az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek egyértelmű a megoldása, akkor bármely $\mathbf{c} \in \mathbb{R}^6$-ra létezik megoldása az $A\mathbf{x} = \mathbf{c}$ egyenletrendszernek is.

**Megoldás.**

**(a) Igaz.** Ha $\mathbf{x}_1 \neq \mathbf{x}_2$ megoldások, akkor $A(\mathbf{x}_1 - \mathbf{x}_2) = \mathbf{b} - \mathbf{b} = \mathbf{0}$, és $\mathbf{x}_1 - \mathbf{x}_2 \neq \mathbf{0}$.

**(b) Hamis.** Az $A\mathbf{x} = \mathbf{b}$ rendszernek lehet, hogy egyáltalán nincs megoldása: $A = \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix}$, $\mathbf{b} = \begin{pmatrix} 1 \\ 2 \end{pmatrix}$; a homogén rendszernek $(1, -1)$ nemtriviális megoldása, de $x + y = 1$ és $x + y = 2$ ellentmondó. (Ha $A\mathbf{x} = \mathbf{b}$ megoldható, akkor igaz.)

**(c) Igaz.** Az egyértelműség miatt a homogén rendszernek csak a triviális megoldása van (különben az (a)-beli gondolatmenet fordítottjával két megoldás volna), így $A$ oszlopai lineárisan függetlenek, $\operatorname{rang} A = 5$. Négyzetes mátrixról lévén szó, $A$ invertálható, és $\mathbf{x} = A^{-1}\mathbf{c}$ megoldás minden $\mathbf{c}$-re.

**(d) Hamis.** $A$ képtere legfeljebb 5 dimenziós altere $\mathbb{R}^6$-nak, tehát nem minden $\mathbf{c}$ áll elő. Pl. $A = \begin{pmatrix} I_5 \\ \mathbf{0}^T \end{pmatrix}$ (az utolsó sor nulla), $\mathbf{b} = \mathbf{0}$: a megoldás egyértelmű ($\mathbf{x} = \mathbf{0}$), de $\mathbf{c} = \mathbf{e}_6$-ra nincs megoldás.

::: elmelet
**Elméleti háttér — a megoldáshalmaz szerkezete.** Az $A\mathbf x = \mathbf b$ megoldáshalmaza — ha nem üres — egy partikuláris megoldás és a homogén rendszer megoldásainak (a **magtérnek**) összege: $\mathbf x_0 + \operatorname{Ker} A$. Ezért egyértelműség $\iff$ $\operatorname{Ker} A = \{\mathbf 0\}$ (de létezést nem garantál). Négyzetes mátrixnál $\operatorname{Ker} A = \{\mathbf 0\} \iff A$ invertálható $\iff$ minden $\mathbf c$-re megoldható; nem négyzetes ($6 \times 5$) mátrix képtere legfeljebb $5$ dimenziós, így nem lehet egész $\mathbb R^6$ (rang–nullitás tétel).
:::

# Algebra és számelmélet – 2. feladatsor – megoldások

## 1. feladat

Mutassuk meg, hogy $1^2 + 2^2 + \dots + n^2 = \dfrac{n(n+1)(2n+1)}{6}$.

**Megoldás.**

Teljes indukció. $n = 1$: $1 = \frac{1 \cdot 2 \cdot 3}{6}$. Ha $n$-re igaz, akkor
$$\frac{n(n+1)(2n+1)}{6} + (n+1)^2 = \frac{(n+1)\big(n(2n+1) + 6(n+1)\big)}{6} = \frac{(n+1)(2n^2 + 7n + 6)}{6} = \frac{(n+1)(n+2)(2n+3)}{6},$$
ami éppen az állítás $n + 1$-re. $\blacksquare$

::: elmelet
**Elméleti háttér — teljes indukció összegképletre.** Kezdőlépés ($n = 1$) és indukciós lépés: az $n$-re feltett zárt alakhoz hozzáadjuk az $(n+1)$-edik tagot, és algebrai átalakítással (kiemelés, szorzattá bontás) a zárt alak $n+1$-es értékét kapjuk. Gyakori fogás a **közös tényező kiemelése** ($(n+1)$), hogy a maradékot könnyen szorzattá bonthassuk.
:::

## 2. feladat

Bizonyítsuk be, hogy $1^3 + 2^3 + \dots + n^3 = (1 + 2 + \dots + n)^2$.

**Megoldás.**

Tudjuk, hogy $1 + 2 + \dots + n = \frac{n(n+1)}{2}$, tehát azt kell igazolni, hogy $1^3 + \dots + n^3 = \frac{n^2(n+1)^2}{4}$. Indukció: $n = 1$-re $1 = 1$. Ha $n$-re igaz, akkor
$$\frac{n^2(n+1)^2}{4} + (n+1)^3 = \frac{(n+1)^2(n^2 + 4n + 4)}{4} = \frac{(n+1)^2(n+2)^2}{4}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — indukció ismert képletre visszavezetve.** Ha az állítás egy másik ismert zárt alakkal fogalmazható át ($1 + \dots + n = \frac{n(n+1)}{2}$), először ezt tesszük, hogy a bizonyítandó állítás tisztán polinomazonosság legyen; utána a szokásos indukció megy. Az indukciós lépésben itt is az $(n+1)^2$ kiemelése a kulcs.
:::

## 3. feladat

Igazoljuk, hogy minden $n \in \mathbb{N}^+$ esetén $27 \mid 10^n + 18n - 1$.

**Megoldás.**

Legyen $a_n = 10^n + 18n - 1$. Indukció: $a_1 = 27$. A lépéshez:
$$a_{n+1} - 10a_n = 10^{n+1} + 18n + 17 - 10^{n+1} - 180n + 10 = 27 - 162n = 27(1 - 6n),$$
tehát $a_{n+1} = 10a_n + 27(1 - 6n)$, és ha $27 \mid a_n$, akkor $27 \mid a_{n+1}$. $\blacksquare$

*Másik bizonyítás:* $10^n - 1 = 9R_n$, ahol $R_n = 11\dots1$ ($n$ darab egyes). A jegyösszeg miatt $R_n \equiv n \pmod 3$, így $10^n - 1 + 18n = 9(R_n + 2n)$, és $R_n + 2n \equiv 3n \equiv 0 \pmod 3$.

::: elmelet
**Elméleti háttér — oszthatóság indukcióval.** Oszthatósági állításnál az indukciós lépésben $a_{n+1}$-et úgy írjuk fel, mint $a_n$ egy többszörösét plusz egy nyilvánvalóan osztható maradékot: ha $d \mid a_n$ és $d \mid a_{n+1} - c\,a_n$, akkor $d \mid a_{n+1}$. A második bizonyítás a **9-es (illetve 3-as) oszthatósági szabályt** használja: egy szám maradéka 3-mal (9-cel) osztva ugyanaz, mint a jegyösszegéé.
:::

## 4. feladat

Igazoljuk, hogy minden pozitív egész $n$ esetén $2^n \mid (n+1)(n+2) \cdots (2n)$.

**Megoldás.**

$(n+1)(n+2)\cdots(2n) = \dfrac{(2n)!}{n!}$. A $(2n)!$ szorzatot páros és páratlan tényezőkre bontva:
$$(2n)! = (2 \cdot 4 \cdots 2n)\cdot(1 \cdot 3 \cdots (2n-1)) = 2^n\,n! \cdot (1 \cdot 3 \cdots (2n-1)).$$
Így $(n+1)(n+2)\cdots(2n) = 2^n \cdot 1 \cdot 3 \cdots (2n - 1)$, ami osztható $2^n$-nel (sőt a $2$ kitevője pontosan $n$). $\blacksquare$

::: elmelet
**Elméleti háttér — prímkitevők számolása.** Egy szorzatban egy prím kitevőjét úgy követhetjük, hogy a tényezőket ügyesen csoportosítjuk: a $(2n)!$ páros tényezőiből kiemelhető $2^n$, és ami marad, az $n!$ és a páratlan számok szorzata. Így $\frac{(2n)!}{n!} = 2^n \cdot (2n-1)!!$, ahol a második tényező páratlan.
:::

## 5. feladat

Legyenek $a$ és $b$ tetszőleges, egymástól különböző egész számok. Bizonyítsuk be, hogy minden $n \ge 1$ egész számra $a - b \mid a^n - b^n$.

**Megoldás.**

Az azonosság
$$a^n - b^n = (a - b)(a^{n-1} + a^{n-2}b + \dots + ab^{n-2} + b^{n-1})$$
(a jobb oldalt kibontva teleszkopikusan kiesnek a tagok) szerint $a^n - b^n$ az $a - b$ egész számszorosa. (Indukcióval is: $a^{n+1} - b^{n+1} = a(a^n - b^n) + b^n(a - b)$.) $\blacksquare$

::: elmelet
**Elméleti háttér — az $a^n - b^n$ szorzattá bontása.** $a^n - b^n = (a - b)\sum_{j=0}^{n-1} a^{n-1-j}b^j$ egész számokra (sőt bármely kommutatív gyűrűben). Ebből $a - b \mid a^n - b^n$; ugyanez kongruenciákkal: $a \equiv b \pmod{a - b}$, és kongruenciák hatványozhatók, így $a^n \equiv b^n$.
:::

## 6. feladat

Ha $2^n - 1$ prímszám, akkor $n$ prímszám.

**Megoldás.**

Ha $n = 1$, akkor $2^1 - 1 = 1$ nem prím. Ha $n$ összetett, $n = rs$, $1 < r, s < n$, akkor az előző feladat szerint
$$2^{rs} - 1 = (2^r)^s - 1^s = (2^r - 1)\left(2^{r(s-1)} + \dots + 2^r + 1\right),$$
és $1 < 2^r - 1 < 2^n - 1$, tehát $2^n - 1$ összetett. Így ha $2^n - 1$ prím, akkor $n$ prím. $\blacksquare$ (A megfordítás nem igaz: $2^{11} - 1 = 2047 = 23 \cdot 89$. A $2^p - 1$ alakú prímek a Mersenne-prímek.)

::: elmelet
**Elméleti háttér — Mersenne-számok.** Ha $n = rs$ összetett, akkor $2^r - 1 \mid 2^{rs} - 1$ (az előző feladat $a = 2^r$, $b = 1$ esettel), és ez valódi osztó. Egy szám prímségének cáfolatához elég egy **valódi osztót** mutatni. A megfordítás hamis, egy ellenpélda elég.
:::

## 7. feladat

Ha $2^n + 1$ prímszám, akkor $n$ kettőhatvány.

**Megoldás.**

Tegyük fel, hogy $n$-nek van $m > 1$ páratlan osztója: $n = mk$. Páratlan $m$-re $x^m + y^m = (x + y)(x^{m-1} - x^{m-2}y + \dots + y^{m-1})$, így
$$2^n + 1 = (2^k)^m + 1^m$$
osztható $2^k + 1$-gyel, és $1 < 2^k + 1 < 2^n + 1$. Tehát $2^n + 1$ összetett. Ha tehát $2^n + 1$ prím, akkor $n$-nek nincs $1$-nél nagyobb páratlan osztója, azaz $n$ kettőhatvány. $\blacksquare$ (A $2^{2^k} + 1$ alakú prímek a Fermat-prímek.)

::: elmelet
**Elméleti háttér — páratlan kitevős összeg szorzattá bontása.** Páratlan $m$-re $x^m + y^m = (x + y)(x^{m-1} - x^{m-2}y + \dots + y^{m-1})$, mert $x \equiv -y \pmod{x + y}$, és páratlan hatványnál $(-y)^m = -y^m$. Ha $n$-nek van páratlan $m > 1$ osztója, a $2^n + 1$ szám valódi osztót kap. A kitevő tehát csak kettőhatvány lehet (Fermat-számok).
:::

## 8. feladat

Legyenek $f, g, h \in \mathbb{R}[x]$ tetszőleges valós együtthatós polinomok. Bizonyítsuk az oszthatóság azonosságait:

(1) Minden $f$-re $f \mid f$ (*reflexivitás*).

(2) Ha $f \mid g$ és $g \mid h$, akkor $f \mid h$ (*tranzitivitás*).

(3) Ha $f \mid g$ és $f \mid h$, akkor $f \mid g + h$.

(4) Ha $f \mid g$, akkor $f \mid kg$, sőt $kf \mid kg$ minden $k$ valós polinomra. Megfordítva, ha $k \neq 0$ (azaz $k$ nem a nullpolinom), akkor $kf \mid kg$-ből $f \mid g$ következik.

**Megoldás.**

Definíció: $f \mid g$, ha van $h \in \mathbb{R}[x]$, hogy $g = fh$.

(1) $f = f \cdot 1$.

(2) $g = fu$, $h = gv$ $\Rightarrow$ $h = f(uv)$.

(3) $g = fu$, $h = fv$ $\Rightarrow$ $g + h = f(u + v)$.

(4) $g = fu$ $\Rightarrow$ $kg = f(ku)$ és $kg = (kf)u$. Megfordítva, ha $kg = (kf)u$, akkor $k(g - fu) = 0$. Mivel $\mathbb{R}[x]$ nullosztómentes (két nem nulla polinom szorzatának foka a fokszámok összege, így nem nulla), és $k \neq 0$, ezért $g - fu = 0$, azaz $f \mid g$. $\blacksquare$

::: elmelet
**Elméleti háttér — oszthatóság integritástartományban.** Az oszthatóság definíciója ($f \mid g \iff \exists h: g = fh$) bármely kommutatív gyűrűben értelmes; a reflexivitás, tranzitivitás és a lineáris kombinációra való zártság a definícióból közvetlenül adódik. Az **egyszerűsítés** ($kf \mid kg \Rightarrow f \mid g$) a **nullosztómentességen** múlik: $\mathbb R[x]$-ben a fokszám additív ($\deg(uv) = \deg u + \deg v$), így nem nulla polinomok szorzata nem nulla.
:::

## 9. feladat

Igazoljuk, hogy végtelen sok $4k - 1$, illetve $6k - 1$ alakú prímszám van.

**Megoldás.**

**$4k - 1$ alakú prímek.** Tegyük fel, hogy csak véges sok van: $p_1, \dots, p_r$. Legyen $N = 4p_1 \cdots p_r - 1$. $N$ páratlan és $N \equiv 3 \pmod 4$. $N$ prímtényezői páratlanok, tehát $1$ vagy $3$ maradékúak mod 4. Ha mind $\equiv 1$ volna, a szorzatuk is $\equiv 1$ lenne; tehát van $q \mid N$ prím, $q \equiv 3 \pmod 4$. Ez nem lehet egyik $p_i$ sem, mert $p_i \mid N$ esetén $p_i \mid 4p_1\cdots p_r - N = 1$ volna. Ellentmondás.

**$6k - 1$ alakú prímek.** Ugyanígy $N = 6p_1 \cdots p_r - 1 \equiv 5 \pmod 6$. $N$ relatív prím $6$-hoz, így minden prímtényezője $\equiv \pm 1 \pmod 6$; ha mind $\equiv 1$ volna, $N \equiv 1$ lenne. Tehát van $q \equiv -1 \pmod 6$ prímtényező, és ez az előzőhöz hasonlóan nem lehet egyik $p_i$ sem. $\blacksquare$

::: elmelet
**Elméleti háttér — Euklidesz-típusú bizonyítás maradékosztályokkal.** Feltesszük, hogy véges sok adott alakú prím van, és ezekből olyan $N$ számot képezünk, amely (1) a vizsgált maradékosztályba esik, (2) egyik feltételezett prímmel sem osztható. Ha egy szám $\equiv -1 \pmod 4$ (vagy $6$), akkor nem lehet minden prímtényezője $\equiv 1$, mert az $\equiv 1$ osztály zárt a szorzásra — így van „új” $-1$ maradékú prímtényező.
:::

## 10. feladat

Határozzuk meg az $x$ és $y$ számjegyeket úgy, hogy teljesüljön az alábbi oszthatóság (adjuk meg az összes lehetséges megoldást):

(1) $72 \mid \overline{4x57y}$

(2) $45 \mid \overline{51x2y}$

(3) $99 \mid \overline{8x34y2}$.

**Megoldás.**

**(1)** $72 = 8 \cdot 9$, $(8, 9) = 1$. A 8-cal való oszthatóság az utolsó három jegytől függ: $570 + y \equiv 2 + y \pmod 8$, tehát $y = 6$. A 9-cel való oszthatóság: $4 + x + 5 + 7 + 6 = 22 + x$ osztható 9-cel, tehát $x = 5$. **Egyetlen megoldás: $45576 = 72 \cdot 633$.**

**(2)** $45 = 5 \cdot 9$. Az 5-tel való oszthatóság miatt $y \in \{0, 5\}$. A jegyösszeg $8 + x + y$.

- $y = 0$: $8 + x \equiv 0 \pmod 9 \Rightarrow x = 1$: $51120$.
- $y = 5$: $13 + x \equiv 0 \pmod 9 \Rightarrow x = 5$: $51525$.

**Megoldások: $51120$ és $51525$.**

**(3)** $99 = 9 \cdot 11$. 9-cel: $8 + x + 3 + 4 + y + 2 = 17 + x + y$ osztható 9-cel, tehát $x + y \in \{1, 10\}$. 11-gyel (váltakozó jegyösszeg jobbról): $2 - y + 4 - 3 + x - 8 = x - y - 5$ osztható 11-gyel, tehát $x - y \in \{5, -6\}$. Mivel $x + y$ és $x - y$ azonos paritású, csak az $(x + y, x - y) = (1, 5)$ és $(10, -6)$ párok jöhetnek szóba; az elsőből $y = -2$ adódna, ami nem számjegy, a másodikból $x = 2$, $y = 8$. **Egyetlen megoldás: $823482 = 99 \cdot 8318$.**

::: elmelet
**Elméleti háttér — oszthatósági szabályok és relatív prím tényezők.** Ha $m = m_1m_2$ és $(m_1, m_2) = 1$, akkor $m \mid N \iff m_1 \mid N$ és $m_2 \mid N$. A szabályok: $8$-cal az utolsó három jegy, $5$-tel az utolsó jegy, $9$-cel a jegyösszeg, $11$-gyel a **váltakozó jegyösszeg** dönt (mert $10 \equiv -1 \pmod{11}$, $10 \equiv 1 \pmod 9$, $1000 \equiv 0 \pmod 8$). Paritási megfontolások szűkítik a lehetséges párokat.
:::

## 11. feladat

Egy hatjegyű szám alakja $\overline{abcabc}$ (ahol $a \neq 0$). Mutassuk meg, hogy ez a szám mindig osztható 7-tel, 11-gyel és 13-mal is, függetlenül a számjegyek konkrét értékétől.

**Megoldás.**

$$\overline{abcabc} = 1000 \cdot \overline{abc} + \overline{abc} = 1001 \cdot \overline{abc} = 7 \cdot 11 \cdot 13 \cdot \overline{abc},$$
tehát a szám osztható 7-tel, 11-gyel és 13-mal. $\blacksquare$

::: elmelet
**Elméleti háttér — helyiértékes írás algebrai alakja.** Egy ismétlődő jegysorozat a helyiérték szerint szorzatként írható: $\overline{abcabc} = 1001 \cdot \overline{abc}$. Így elég a $1001$ prímtényezős felbontását ismerni ($7 \cdot 11 \cdot 13$), és az oszthatóság a jegyektől függetlenül adódik.
:::

## 12. feladat

Egy sokszög átlóinak száma prímszám. Hány oldalú a sokszög?

**Megoldás.**

Egy $n$-szög átlóinak száma $\frac{n(n-3)}{2}$ ($n \ge 4$-re pozitív). Legyen ez a $p$ prím: $n(n-3) = 2p$.

- Ha $n$ páros: $\frac n2 \cdot (n - 3) = p$, így vagy $\frac n2 = 1$ ($n = 2$, nem sokszög), vagy $n - 3 = 1$, azaz $n = 4$: $2$ átló, prím. ✓
- Ha $n$ páratlan: $n \cdot \frac{n-3}{2} = p$, így $\frac{n-3}{2} = 1$, azaz $n = 5$: $5$ átló, prím. ✓ (Az $n = 1$ eset értelmetlen.)

**A sokszög négyszög vagy ötszög.**

::: elmelet
**Elméleti háttér — prím mint szorzat.** Ha egy prím két pozitív egész szorzata, akkor az egyik tényező $1$ (a prím definíciója: csak $1$ és önmaga az osztója). A feladat egy szorzatra bontott diofantoszi egyenlet, ahol a paritás szerint szétválasztva derül ki, melyik tényező lehet $1$.
:::

## 13. feladat

Határozzuk meg azokat a pozitív egész $n$ számokat, amelyekre az $n^4 + n^2 + 1$ kifejezés prímszám.

**Megoldás.**

$$n^4 + n^2 + 1 = (n^2 + 1)^2 - n^2 = (n^2 - n + 1)(n^2 + n + 1).$$
Mindkét tényező pozitív, és $n^2 - n + 1 < n^2 + n + 1$. Prím csak akkor lehet, ha $n^2 - n + 1 = 1$, azaz $n = 1$ (pozitív $n$-re). Ekkor az érték $3$, prím. **Egyetlen megoldás: $n = 1$.**

::: elmelet
**Elméleti háttér — szorzattá bontás „négyzetkiegészítéssel”.** $n^4 + n^2 + 1 = (n^2 + 1)^2 - n^2$ két négyzet különbsége, tehát $(n^2 - n + 1)(n^2 + n + 1)$. Prím csak akkor lehet, ha a kisebbik tényező $1$. Ez a „Sophie Germain-szerű” átalakítás a negyedfokú kifejezések klasszikus trükkje.
:::

## 14. feladat

Melyek azok a $p$ prímszámok, amelyek felírhatók $p = n^3 - 1$ alakban, ahol $n$ egy természetes szám?

**Megoldás.**

$n^3 - 1 = (n - 1)(n^2 + n + 1)$. $n \ge 2$-re $n^2 + n + 1 \ge 7 > 1$, így prím csak $n - 1 = 1$, azaz $n = 2$ esetén lehet: $p = 7$. ($n = 0, 1$ nem ad prímet.) **Egyetlen ilyen prím: $p = 7$.**

::: elmelet
**Elméleti háttér — $n^3 - 1$ szorzattá bontása.** $n^3 - 1 = (n - 1)(n^2 + n + 1)$ (az 5. feladat azonossága). Prímnél az egyik tényező $1$; mivel a második mindig nagy, az elsőnek kell $1$-nek lennie.
:::

## 15. feladat

Adjuk meg az összes olyan $n$ természetes számot, amelyre az $n^2 + 5n + 13$ kifejezés egy egész szám négyzete.

**Megoldás.**

Legyen $E = n^2 + 5n + 13$, $n \ge 0$. Ekkor
$$E - (n+2)^2 = n + 9 > 0, \qquad (n+3)^2 - E = n - 4, \qquad (n+4)^2 - E = 3n + 3 > 0.$$

- Ha $n > 4$: $(n+2)^2 < E < (n+3)^2$, két szomszédos négyzetszám közé esik, nem négyzetszám.
- Ha $n < 4$: $(n+3)^2 < E < (n+4)^2$, szintén nem négyzetszám.
- Ha $n = 4$: $E = 49 = 7^2$. ✓

**Egyetlen megoldás: $n = 4$.**

::: elmelet
**Elméleti háttér — négyzetszámok közé szorítás.** Ha egy egész kifejezés két szomszédos négyzetszám **közé esik** ($k^2 < E < (k+1)^2$), akkor nem lehet négyzetszám. Ezért összehasonlítjuk $(n + c)^2$-tel különböző $c$-kre, és csak véges sok kivételes $n$ marad, amelyeket egyenként ellenőrzünk.
:::

## 16. feladat

Bizonyítsuk be, hogy $30 \mid n^5 - n$ minden $n$ egész számra.

**Megoldás.**

$n^5 - n = n(n^4 - 1) = (n - 1)n(n + 1)(n^2 + 1)$.

- **2-vel osztható:** $n(n-1)$ két szomszédos egész szorzata.
- **3-mal osztható:** $(n-1)n(n+1)$ három szomszédos egész szorzata.
- **5-tel osztható:** ha $n \equiv 0, \pm1 \pmod 5$, akkor $n$, $n - 1$ vagy $n + 1$ osztható 5-tel; ha $n \equiv \pm 2$, akkor $n^2 + 1 \equiv 5 \equiv 0$. (Vagy a kis Fermat-tétel: $n^5 \equiv n \pmod 5$.)

Mivel $2, 3, 5$ páronként relatív prímek, $30 \mid n^5 - n$. $\blacksquare$

::: elmelet
**Elméleti háttér — oszthatóság relatív prím tényezőkre bontva.** $30 = 2 \cdot 3 \cdot 5$, és páronként relatív prím számokkal való oszthatóságból a szorzattal való oszthatóság következik. Egymást követő egészek szorzatában mindig van $k$-val osztható ($k$ szomszédos egész között). Az $5$-tel való oszthatósághoz maradékosztályonkénti vizsgálat vagy a **kis Fermat-tétel** ($n^p \equiv n \pmod p$) kell.
:::

## 17. feladat

Igazoljuk, hogy ha $17 \mid 2a + 3b$, akkor $17 \mid 9a + 5b$ is teljesül.

**Megoldás.**

$$9a + 5b = 13(2a + 3b) - 17(a + 2b).$$
(Ellenőrzés: $26a - 17a = 9a$, $39b - 34b = 5b$.) Ha $17 \mid 2a + 3b$, akkor a jobb oldal mindkét tagja osztható 17-tel, tehát $17 \mid 9a + 5b$. $\blacksquare$ (A $13$ szorzót úgy kapjuk, hogy $13 \cdot 2 \equiv 9$ és $13 \cdot 3 \equiv 5 \pmod{17}$.)

::: elmelet
**Elméleti háttér — lineáris kombináció és kongruencia.** Ha $d \mid x$ és $d \mid y$, akkor $d$ osztja $x$ és $y$ minden egész együtthatós lineáris kombinációját. A szorzót úgy keressük meg, hogy modulo $17$ számolunk: olyan $c$ kell, amelyre $c(2a + 3b) \equiv 9a + 5b \pmod{17}$, azaz $2c \equiv 9$ és $3c \equiv 5$ — ez a $2$ inverzével ($9$) megoldható, és a két feltétel konzisztens.
:::

## 18. feladat

Bizonyítsuk be, hogy ha $37 \mid \overline{abc}$, akkor $37 \mid \overline{bca}$.

**Megoldás.**

$\overline{abc} = 100a + 10b + c$ és $\overline{bca} = 100b + 10c + a$. Ekkor
$$10 \cdot \overline{abc} = 1000a + 100b + 10c = 999a + \overline{bca}.$$
Mivel $999 = 27 \cdot 37$, ezért $\overline{bca} = 10 \cdot \overline{abc} - 999a$ osztható 37-tel, ha $\overline{abc}$ az. $\blacksquare$

::: elmelet
**Elméleti háttér — ciklikus jegyeltolás.** A helyiértékekkel: $10 \cdot \overline{abc} = 1000a + \overline{bca}$, és $1000 \equiv 1 \pmod{37}$ (mert $999 = 27 \cdot 37$). Így $\overline{bca} \equiv 10 \cdot \overline{abc} \pmod{37}$, és az oszthatóság öröklődik. Általában: ha $10^k \equiv 1 \pmod m$, akkor a $k$ jegyű számok ciklikus eltolása megtartja az $m$-mel való oszthatóságot.
:::

## 19. feladat

Mely $p$ pozitív egész számokra lehet $p$, $p + 2$ és $p + 4$ egyszerre prím?

**Megoldás.**

A $p$, $p + 2$, $p + 4$ számok mod 3 maradékai $p$, $p + 2$, $p + 1$ – ezek az összes maradékot kiadják, így pontosan egyikük osztható 3-mal. Hogy mindhárom prím legyen, az az egyik csak a $3$ lehet: $p = 3$ (ekkor $3, 5, 7$ – mind prím), $p + 2 = 3$ esetén $p = 1$ nem prím, $p + 4 = 3$ lehetetlen. **Egyetlen megoldás: $p = 3$.**

::: elmelet
**Elméleti háttér — teljes maradékrendszer.** Három szám, amelyek $3$-mal osztva különböző maradékot adnak, közül pontosan egy osztható $3$-mal. Ha mindháromnak prímnek kell lennie, az a szám csak a $3$ lehet. Ilyen „maradékosztályos” érvelés sok prímes feladat kulcsa.
:::

## 20. feladat

Halhatatlan kapitánynak három halhatatlan unokája van, akiknek az életkora három különböző prímszám, és ezek négyzetösszege is prímszám. Hány éves a kapitány legkisebb unokája?

**Megoldás.**

Legyenek a korok $p < q < r$ különböző prímek, és $p^2 + q^2 + r^2$ prím.

- **Egyik sem 2:** ha valamelyik 2 lenne, a másik kettő páratlan, és $4 + \text{páratlan} + \text{páratlan}$ páros és $2$-nél nagyobb – nem prím.
- **Valamelyik 3:** ha egyik sem osztható 3-mal, akkor mindhárom négyzet $\equiv 1 \pmod 3$, így az összeg osztható 3-mal és nagyobb 3-nál – nem prím.

Tehát mindhárom páratlan, és az egyik a $3$, ami a legkisebb páratlan prím. **A legkisebb unoka 3 éves.** (Ilyen hármas létezik: $3^2 + 5^2 + 7^2 = 83$ prím.)

::: elmelet
**Elméleti háttér — négyzetek maradékai.** Egy négyzetszám $3$-mal osztva $0$ vagy $1$ maradékot ad ($(\pm1)^2 \equiv 1$), $2$-vel pedig a szám paritását örökli. Ha három négyzet egyike sem osztható $3$-mal, az összegük $\equiv 3 \equiv 0 \pmod 3$; paritással pedig kizárható a $2$. Így a prímség csak a $3$ jelenlétével lehetséges.
:::

## 21. feladat

Oldjuk meg a prímszámok körében a $p^2 - 6q^2 = 1$ egyenletet.

**Megoldás.**

$p^2 = 6q^2 + 1$ páratlan, tehát $p$ páratlan, és $(p - 1)(p + 1) = 6q^2$. $p - 1$ és $p + 1$ szomszédos páros számok, így egyikük 4-gyel is osztható, szorzatuk osztható 8-cal. Tehát $8 \mid 6q^2$, azaz $4 \mid 3q^2$, így $2 \mid q$, és $q = 2$. Ekkor $p^2 = 25$, $p = 5$. **Egyetlen megoldás: $p = 5$, $q = 2$.**

::: elmelet
**Elméleti háttér — szorzattá bontás és 2-es kitevő.** $p^2 - 1 = (p - 1)(p + 1)$, és két szomszédos páros szám szorzata osztható $8$-cal (az egyik $4$-gyel is osztható). Ezt a jobb oldal $2$-es kitevőjével összevetve ($6q^2 = 2 \cdot 3 \cdot q^2$) kiderül, hogy $q$ páros, vagyis $q = 2$.
:::

## 22. feladat

Adjunk meg végtelen sok olyan $n$-et, amelyre $17 \mid 3^n + 5^n$.

**Megoldás.**

Számoljunk mod 17. $3^4 = 81 \equiv 13$ és $5^4 = 625 \equiv 13 \pmod{17}$. Így $n = 4k + 2$ esetén
$$3^{4k+2} + 5^{4k+2} \equiv 13^k \cdot 9 + 13^k \cdot 25 = 13^k \cdot 34 \equiv 0 \pmod{17}.$$
**Minden $n = 4k + 2$ ($k \ge 0$) megfelel**, pl. $n = 2$: $9 + 25 = 34 = 2 \cdot 17$. (Más $n$ nem jó: $5 \cdot 3^{-1} \equiv 13 \equiv -4$, és $(-4)^n \equiv -1 \pmod{17}$ pontosan akkor, ha $n \equiv 2 \pmod 4$.)

::: elmelet
**Elméleti háttér — hatványok rendje modulo $p$.** Modulo prím számolva a hatványok periodikusak (kis Fermat: $a^{p-1} \equiv 1$). Az $a^n + b^n \equiv 0 \pmod p$ feltétel ekvivalens $(ab^{-1})^n \equiv -1$-gyel; ha az $ab^{-1}$ elem **rendje** $2r$, akkor ez pontosan $n \equiv r \pmod{2r}$ esetén teljesül. Itt $-4$ rendje $4$ modulo $17$, így $n \equiv 2 \pmod 4$.
:::

# Algebra és számelmélet – 3. feladatsor – megoldások

## 1. feladat

Számítsuk ki a következő összegeket és szorzatokat:

$\displaystyle\sum_{i=3}^{10} (-1)^i$, $\displaystyle\sum_{i=0}^{n} (-1)^i$, $\displaystyle\sum_{j=1}^{5} 2j+1$, $\displaystyle\sum_{j=1}^{n} 2j+1$, $\displaystyle\sum_{\substack{1 < p \le 7 \\ p \text{ prím}}} p^2$, $\displaystyle\sum_{2 < j < k < 6} jk$, $\displaystyle\sum_{i=1}^{n} i$,

$\displaystyle\prod_{i=1}^{n} 2^i$, $\displaystyle\sum_{i=1}^{93}\sum_{j=1}^{21} ij - \sum_{j=1}^{21}\sum_{i=1}^{93} ij$, $\displaystyle\sum_{j=0}^{n} q^j$, $\displaystyle\prod_{j=0}^{n} q^{r^j}$, $\displaystyle(a-b)\sum_{i=0}^{n-1} a^i b^{n-i-1}$,

$\displaystyle\sum_{i=0}^{252} \binom{252}{i}$, $\displaystyle\sum_{i=0}^{87} 2^i \binom{87}{i}$, $\displaystyle\sum_{i=0}^{471} (-1)^i \binom{471}{i}$, $\displaystyle\sum_{i=0}^{100} \binom{100}{2i}$, $\displaystyle\left(\sum_{i=1}^{n} a_i\right) \cdot \left(\sum_{j=1}^{k} b_j\right)$.

**Megoldás.**

A $\sum 2j + 1$ alakokat $\sum (2j + 1)$-ként értelmezzük.

- $\sum_{i=3}^{10} (-1)^i = -1 + 1 - 1 + 1 - 1 + 1 - 1 + 1 = 0$ (8 tag, páronként kiesnek).
- $\sum_{i=0}^{n} (-1)^i = \frac{1 + (-1)^n}{2}$, azaz $1$, ha $n$ páros, és $0$, ha $n$ páratlan.
- $\sum_{j=1}^{5} (2j + 1) = 3 + 5 + 7 + 9 + 11 = 35$.
- $\sum_{j=1}^{n} (2j + 1) = 2 \cdot \frac{n(n+1)}{2} + n = n^2 + 2n$.
- $\sum_{1 < p \le 7,\ p \text{ prím}} p^2 = 2^2 + 3^2 + 5^2 + 7^2 = 87$.
- $\sum_{2 < j < k < 6} jk$: a $j < k$ párok a $\{3, 4, 5\}$ halmazból: $3 \cdot 4 + 3 \cdot 5 + 4 \cdot 5 = 47$.
- $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$.
- $\prod_{i=1}^{n} 2^i = 2^{1 + 2 + \dots + n} = 2^{n(n+1)/2}$.
- $\sum_{i=1}^{93}\sum_{j=1}^{21} ij - \sum_{j=1}^{21}\sum_{i=1}^{93} ij = 0$, mert véges összegben az összegzés sorrendje felcserélhető.
- $\sum_{j=0}^{n} q^j = \frac{q^{n+1} - 1}{q - 1}$, ha $q \neq 1$, és $n + 1$, ha $q = 1$.
- $\prod_{j=0}^{n} q^{r^j} = q^{\sum_{j=0}^n r^j} = q^{\frac{r^{n+1} - 1}{r - 1}}$, ha $r \neq 1$, és $q^{n+1}$, ha $r = 1$.
- $(a - b)\sum_{i=0}^{n-1} a^i b^{n-i-1} = a^n - b^n$ (kibontva a tagok teleszkopikusan kiesnek).
- $\sum_{i=0}^{252} \binom{252}{i} = (1 + 1)^{252} = 2^{252}$ (binomiális tétel).
- $\sum_{i=0}^{87} 2^i\binom{87}{i} = (1 + 2)^{87} = 3^{87}$.
- $\sum_{i=0}^{471} (-1)^i\binom{471}{i} = (1 - 1)^{471} = 0$.
- $\sum_{i=0}^{100} \binom{100}{2i} = 2^{99}$: ($i > 50$-re a tagok nullák) a páros indexű binomiális együtthatók összege, és $(1+1)^{100} + (1-1)^{100} = 2\sum_{k \text{ páros}}\binom{100}{k}$, tehát az összeg $\frac{2^{100}}{2} = 2^{99}$.
- $\left(\sum_{i=1}^{n} a_i\right)\left(\sum_{j=1}^{k} b_j\right) = \sum_{i=1}^{n}\sum_{j=1}^{k} a_i b_j$ (disztributivitás).

::: elmelet
**Elméleti háttér — a $\Sigma$ és $\Pi$ jelölés szabályai.** Véges összegeknél: (1) az összegzés sorrendje felcserélhető (kettős összegek); (2) konstans kiemelhető, összeg szétbontható; (3) a hatványok szorzata a kitevők összegével számolható. Nevezetes összegek: számtani sor $\frac{n(n+1)}{2}$, mértani sor $\frac{q^{n+1}-1}{q-1}$, binomiális tétel $\sum_i \binom ni a^ib^{n-i} = (a+b)^n$. A páros indexű binomiális együtthatók összegét az $(1+1)^n + (1-1)^n$ kombinációból kapjuk.
:::

## 2. feladat

Alakítsuk szorzattá az $a^3 + b^3$ kifejezést. Általánosan, mi lesz $a^n + b^n$ szorzat alakja, ha $n$ páratlan?

**Megoldás.**

$$a^3 + b^3 = (a + b)(a^2 - ab + b^2).$$
Páratlan $n$-re $a^n + b^n = a^n - (-b)^n$, így az $x^n - y^n = (x - y)\sum_{i=0}^{n-1}x^{n-1-i}y^i$ azonosságot $x = a$, $y = -b$-re alkalmazva
$$a^n + b^n = (a + b)\left(a^{n-1} - a^{n-2}b + a^{n-3}b^2 - \dots - ab^{n-2} + b^{n-1}\right).$$

::: elmelet
**Elméleti háttér — nevezetes azonosságok.** $x^n - y^n = (x - y)(x^{n-1} + x^{n-2}y + \dots + y^{n-1})$ minden $n$-re; páratlan $n$-re $y \mapsto -y$ helyettesítéssel $x^n + y^n = (x + y)(x^{n-1} - x^{n-2}y + \dots + y^{n-1})$. Az azonosság teleszkopikus kibontással ellenőrizhető.
:::

## 3. feladat

Gyöktelenítsük az alábbi törtek nevezőjét:
$$\frac{\sqrt{5} - \sqrt{2}}{\sqrt{5} + \sqrt{2}}, \quad \frac{2}{\sqrt[3]{3} + 1}, \quad \frac{4}{\sqrt[3]{9} - \sqrt[3]{3} + 1}, \quad \frac{3}{\sqrt[3]{25} + \sqrt[3]{10} + \sqrt[3]{4}}, \quad \frac{1}{\sqrt{2} + \sqrt{3} + \sqrt{5}}.$$

**Megoldás.**

- $\dfrac{\sqrt5 - \sqrt2}{\sqrt5 + \sqrt2} = \dfrac{(\sqrt5 - \sqrt2)^2}{5 - 2} = \dfrac{7 - 2\sqrt{10}}{3}$.
- $\dfrac{2}{\sqrt[3]{3} + 1}$: az $a^3 + 1 = (a + 1)(a^2 - a + 1)$ azonossággal ($a = \sqrt[3]{3}$):
$$\frac{2(\sqrt[3]{9} - \sqrt[3]{3} + 1)}{3 + 1} = \frac{\sqrt[3]{9} - \sqrt[3]{3} + 1}{2}.$$
- $\dfrac{4}{\sqrt[3]{9} - \sqrt[3]{3} + 1}$: ugyanazzal az azonossággal:
$$\frac{4(\sqrt[3]{3} + 1)}{3 + 1} = \sqrt[3]{3} + 1.$$
- $\dfrac{3}{\sqrt[3]{25} + \sqrt[3]{10} + \sqrt[3]{4}}$: $a = \sqrt[3]{5}$, $b = \sqrt[3]{2}$ esetén a nevező $a^2 + ab + b^2$, és $(a - b)(a^2 + ab + b^2) = a^3 - b^3 = 3$. Így a tört értéke $\sqrt[3]{5} - \sqrt[3]{2}$.
- $\dfrac{1}{\sqrt2 + \sqrt3 + \sqrt5}$: bővítsünk $(\sqrt2 + \sqrt3 - \sqrt5)$-tel: a nevező $(\sqrt2 + \sqrt3)^2 - 5 = 2\sqrt6$. Majd $\sqrt6$-tal bővítve:
$$\frac{\sqrt2 + \sqrt3 - \sqrt5}{2\sqrt6} = \frac{(\sqrt2 + \sqrt3 - \sqrt5)\sqrt6}{12} = \frac{2\sqrt3 + 3\sqrt2 - \sqrt{30}}{12}.$$

::: elmelet
**Elméleti háttér — gyöktelenítés konjugálttal.** A nevezőt olyan kifejezéssel bővítjük, amellyel szorozva egy nevezetes azonosság racionális számot ad: négyzetgyököknél $(a - b)(a + b) = a^2 - b^2$, köbgyököknél $(a \pm b)(a^2 \mp ab + b^2) = a^3 \pm b^3$. Több tagnál lépésenként haladunk (először két tagot csoportosítunk, a maradék gyököt egy újabb lépésben távolítjuk el).
:::

## 4. feladat

Oldjuk meg az $x^3 + 3x^2 + 3x + 1 = 0$, $x^3 - 3x^2 + 3x - 1 = 0$, $x^3 + 3x^2 + 3x + 2 = 0$ egyenleteket.

**Megoldás.**

- $x^3 + 3x^2 + 3x + 1 = (x + 1)^3 = 0$: $x = -1$ (háromszoros gyök).
- $x^3 - 3x^2 + 3x - 1 = (x - 1)^3 = 0$: $x = 1$ (háromszoros gyök).
- $x^3 + 3x^2 + 3x + 2 = (x + 1)^3 + 1 = 0$, azaz $(x + 1)^3 = -1$. A valós megoldás $x + 1 = -1$, $x = -2$. Szorzattá alakítva $(x + 2)(x^2 + x + 1) = 0$, és $x^2 + x + 1$-nek nincs valós gyöke (diszkrimináns $-3$); a komplex gyökök $x = \frac{-1 \pm i\sqrt3}{2}$.

::: elmelet
**Elméleti háttér — teljes köbbé alakítás.** $x^3 \pm 3x^2 + 3x \pm 1 = (x \pm 1)^3$ (binomiális tétel $n = 3$-ra). Ha egy harmadfokú egyenletben ez a minta látszik, $y = x \pm 1$ helyettesítéssel tiszta $y^3 = c$ egyenletet kapunk. Egy talált gyök után a gyöktényező kiemelése a maradékot másodfokúvá teszi, amelynek gyökei a megoldóképletből jönnek.
:::

## 5. feladat

Alakítsuk szorzattá az $x^2 - 7x + 10$ kifejezést. Adjuk meg az $u + v = 7$, $uv = 10$, majd az $u + v = 6$, $uv = 9$ egyenletrendszer **összes** valós megoldását.

**Megoldás.**

$x^2 - 7x + 10 = (x - 2)(x - 5)$.

A Viète-formulák szerint $u + v = s$, $uv = p$ pontosan akkor, ha $u$ és $v$ a $t^2 - st + p = 0$ egyenlet gyökei.

- $u + v = 7$, $uv = 10$: $t^2 - 7t + 10 = (t - 2)(t - 5)$, így **$(u, v) = (2, 5)$ vagy $(5, 2)$**.
- $u + v = 6$, $uv = 9$: $t^2 - 6t + 9 = (t - 3)^2$, így **egyetlen megoldás: $u = v = 3$**.

::: elmelet
**Elméleti háttér — Viète-formulák.** A $t^2 - st + p$ polinom gyökei $u, v$ pontosan akkor, ha $u + v = s$ és $uv = p$ (a $(t - u)(t - v)$ kibontásából). Így egy „összeg–szorzat” egyenletrendszer egy másodfokú egyenletre vezet, és **minden** megoldását (a gyökök sorrendjeit) megkapjuk.
:::

## 6. feladat

Végezzük el az alábbi műveleteket a polinomok körében, és állapítsuk meg az eredmény fokát: $(2x^4 - x^2 + 5) - (2x^4 + 3x^3 - x)$, $(x^3 - 2x + 1)(2x^2 + x)$.

**Megoldás.**

- $(2x^4 - x^2 + 5) - (2x^4 + 3x^3 - x) = -3x^3 - x^2 + x + 5$, **foka 3** (a negyedfokú tagok kiestek).
- $(x^3 - 2x + 1)(2x^2 + x) = 2x^5 + x^4 - 4x^3 - 2x^2 + 2x^2 + x = 2x^5 + x^4 - 4x^3 + x$, **foka 5** $= 3 + 2$.

::: elmelet
**Elméleti háttér — fokszám összegnél és szorzatnál.** $\deg(f + g) \le \max\{\deg f, \deg g\}$ (egyenlőtlenség, mert a főtagok kiejthetik egymást); $\deg(fg) = \deg f + \deg g$ (test feletti, sőt integritástartomány feletti polinomokra, mert a főegyütthatók szorzata nem nulla).
:::

## 7. feladat

Mi lesz a 15-ödfokú tag együtthatója az $(x^8 - 3x^5 + 2)(x^{10} + 2x^7 - x^2 + 5)$ polinomban?

**Megoldás.**

Az $x^{15}$ tag azokból a szorzatokból jön, ahol a kitevők összege 15: $x^8 \cdot 2x^7$ (együttható $2$) és $(-3x^5) \cdot x^{10}$ (együttható $-3$). **Az együttható $2 - 3 = -1$.**

::: elmelet
**Elméleti háttér — szorzat együtthatója (konvolúció).** $\left(\sum a_ix^i\right)\left(\sum b_jx^j\right)$-ben az $x^k$ együtthatója $\sum_{i + j = k} a_ib_j$: minden olyan tagpárt össze kell gyűjteni, amelyek kitevőinek összege $k$.
:::

## 8. feladat

Egy nyolcadfokú és egy $m$-edfokú polinom összege harmadfokú. Mik $m$ lehetséges értékei?

**Megoldás.**

Ha $m \neq 8$, akkor az összeg foka $\max\{8, m\} \ge 8$ volna. Tehát **$m = 8$**, és a két polinom főegyütthatója egymás ellentettje (sőt az $x^8, \dots, x^4$ együtthatók is kiejtik egymást).

::: elmelet
**Elméleti háttér — fokszám és kiejtés.** Ha két polinom foka különböző, az összeg foka a nagyobbik (a nagyobb fokú főtag nem ejtődhet ki). Ha az összeg foka kisebb mindkettőnél, a fokuk szükségképpen egyenlő, és a főegyütthatók egymás ellentettjei.
:::

## 9. feladat

Két polinom szorzata tizedfokú, az összegük pedig negyedfokú. Mennyi lehet a két polinom fokszáma?

**Megoldás.**

Legyenek a fokszámok $a$ és $b$; ekkor $a + b = 10$ (a szorzat foka a fokok összege). Ha $a \neq b$, akkor az összeg foka $\max\{a, b\}$, ami $a + b = 10$ miatt legalább $6$ – nem lehet $4$. Tehát $a = b = 5$, és az összegben a főtagok kiejtik egymást. **Mindkét polinom ötödfokú.** Példa: $f = x^5 + x^4$, $g = -x^5$: $fg = -x^{10} - x^9$, $f + g = x^4$.

::: elmelet
**Elméleti háttér — fokszám-egyenletek.** A szorzat foka meghatározza a fokok összegét ($a + b = 10$), az összeg foka pedig megköveteli a kiejtést, ami csak egyenlő fokoknál lehetséges. A két feltételből a fokok egyértelműek.
:::

## 10. feladat

Emeljük ki az $x - 2$ gyöktényezőt az $x^3 - 4x^2 + x + 6$ polinomból, majd határozzuk meg az összes gyökét.

**Megoldás.**

Horner-elrendezés a $2$ helyen:

|   | $1$ | $-4$ | $1$ | $6$ |
|:---:|:---:|:---:|:---:|:---:|
| $2$ | $1$ | $-2$ | $-3$ | $0$ |

Tehát $x^3 - 4x^2 + x + 6 = (x - 2)(x^2 - 2x - 3) = (x - 2)(x - 3)(x + 1)$. **A gyökök: $2$, $3$, $-1$.**

::: elmelet
**Elméleti háttér — gyöktényező kiemelése (Horner).** Ha $f(c) = 0$, akkor $f(x) = (x - c)g(x)$ (gyöktényező-tétel, a maradékos osztásból: $f(x) = (x - c)g(x) + f(c)$). A **Horner-elrendezés** egyszerre adja $f(c)$-t (utolsó elem) és $g$ együtthatóit (a többi elem). A kapott másodfokú hányadost szorzattá bontva megkapjuk az összes gyököt.
:::

## 11. feladat

A Horner-elrendezés segítségével döntsük el, hogy az $f(x) = x^6 - 3x^5 + 2x^3 - x + 5$ polinomnak gyöke-e a 2 szám, és írjuk is fel $f(x)$-et $(x - 2)g(x) + f(2)$ alakban.

**Megoldás.**

Az együtthatók (a hiányzó tagok $0$-val): $1, -3, 0, 2, 0, -1, 5$.

|   | $1$ | $-3$ | $0$ | $2$ | $0$ | $-1$ | $5$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $2$ | $1$ | $-1$ | $-2$ | $-2$ | $-4$ | $-9$ | $-13$ |

$f(2) = -13 \neq 0$, tehát **a 2 nem gyök**, és
$$f(x) = (x - 2)(x^5 - x^4 - 2x^3 - 2x^2 - 4x - 9) - 13.$$
(Ellenőrzés: $f(2) = 64 - 96 + 16 - 2 + 5 = -13$.)

::: elmelet
**Elméleti háttér — Horner-elrendezés és maradéktétel.** A Horner-séma rekurziója $b_{k} = a_k + c\,b_{k+1}$; az utolsó elem $f(c)$, a többi a $g$ hányados együtthatói, és $f(x) = (x - c)g(x) + f(c)$ (**maradéktétel**: lineáris polinommal való osztás maradéka a behelyettesítési érték). A hiányzó tagokat $0$ együtthatóval kell beírni.
:::

## 12. feladat

Hányszoros gyöke az $x^4 + 2x^3 + 2x^2 + 2x + 1$ polinomnak a $-1$? (Iterált Horner.)

**Megoldás.**

Iterált Horner a $-1$ helyen:

|   | $1$ | $2$ | $2$ | $2$ | $1$ |
|:---:|:---:|:---:|:---:|:---:|:---:|
| $-1$ | $1$ | $1$ | $1$ | $1$ | $\mathbf{0}$ |
| $-1$ | $1$ | $0$ | $1$ | $\mathbf{0}$ | |
| $-1$ | $1$ | $-1$ | $\mathbf{2}$ | | |

Az első két maradék $0$, a harmadik $2 \neq 0$, így **a $-1$ kétszeres gyök**: $x^4 + 2x^3 + 2x^2 + 2x + 1 = (x + 1)^2(x^2 + 1)$.

::: elmelet
**Elméleti háttér — gyök multiplicitása iterált Hornerrel.** $c$ pontosan $k$-szoros gyök, ha $(x - c)^k \mid f$, de $(x - c)^{k+1} \nmid f$. A Horner-sémát a kapott hányadosra újra és újra alkalmazva: ahány egymás utáni maradék $0$, annyiszoros a gyök (az első nem nulla maradéknál megállunk).
:::

## 13. feladat

Iterált Hornerrel írjuk fel az $f(x) = 3x^5 - 2x^4 + 4x^3 - 5x^2 + x - 4$ polinomot $(x - 2)$ polinomjaként, azaz keressük meg azt a $g(x)$ polinomot, melyre $f(x) = g(x - 2)$.

**Megoldás.**

Iterált Horner a $2$ helyen; az egymás utáni maradékok adják $g$ együtthatóit (az $(x - 2)^0, (x - 2)^1, \dots$ tagokét):

|   | $3$ | $-2$ | $4$ | $-5$ | $1$ | $-4$ |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| $2$ | $3$ | $4$ | $12$ | $19$ | $39$ | $\mathbf{74}$ |
| $2$ | $3$ | $10$ | $32$ | $83$ | $\mathbf{205}$ | |
| $2$ | $3$ | $16$ | $64$ | $\mathbf{211}$ | | |
| $2$ | $3$ | $22$ | $\mathbf{108}$ | | | |
| $2$ | $3$ | $\mathbf{28}$ | | | | |
| $2$ | $\mathbf{3}$ | | | | | |

$$\begin{aligned} f(x) &= 3(x-2)^5 + 28(x-2)^4 + 108(x-2)^3 \\ &\quad + 211(x-2)^2 + 205(x-2) + 74, \end{aligned}$$
azaz $g(y) = 3y^5 + 28y^4 + 108y^3 + 211y^2 + 205y + 74$. (Ellenőrzés: $g(1) = 629 = f(3)$, és $g(0) = 74 = f(2)$.)

::: elmelet
**Elméleti háttér — Taylor-alak iterált Hornerrel.** Bármely $f$ polinom egyértelműen felírható $\sum_k d_k(x - c)^k$ alakban. Az iterált Horner-séma egymás utáni maradékai éppen $d_0, d_1, d_2, \dots$, mert $f = (x - c)q_1 + d_0$, $q_1 = (x - c)q_2 + d_1$ stb. (Ezek a $\frac{f^{(k)}(c)}{k!}$ Taylor-együtthatók.)
:::

## 14. feladat

Az $n$-edfokú $f(x)$ polinomba behelyettesítjük a $b$ számot. Hány szorzásra van szükség $f(b)$ kiszámításához, ha egyáltalán nem trükközünk; ha a $b$ hatványait előre kiszámoljuk; ha a Horner-elrendezést használjuk?

**Megoldás.**

Legyen $f(x) = a_nx^n + \dots + a_1x + a_0$.

- **Trükközés nélkül:** az $a_kb^k$ tag $k$ szorzás ($k - 1$ a hatványhoz, $1$ az együtthatóval), összesen $1 + 2 + \dots + n = \frac{n(n+1)}{2}$ szorzás.
- **A hatványokat előre kiszámolva:** $b^2, \dots, b^n$ összesen $n - 1$ szorzás ($b^{k} = b^{k-1} \cdot b$), majd az $n$ együtthatóval való szorzás: összesen $2n - 1$.
- **Horner-elrendezéssel:** $f(b) = (\dots((a_nb + a_{n-1})b + a_{n-2})b + \dots)b + a_0$, összesen **$n$ szorzás** (és $n$ összeadás).

::: elmelet
**Elméleti háttér — műveletigény.** A Horner-séma az $f(b) = (\dots(a_nb + a_{n-1})b + \dots)b + a_0$ zárójelezés, amelyben minden együtthatóhoz pontosan egy szorzás és egy összeadás tartozik: $n$ szorzás, és ez optimális általános polinomra. A naiv módszer $\Theta(n^2)$, a hatványok tárolásával $2n - 1$ szorzás kell.
:::

## 15. feladat

Bizonyítsuk be, hogy nem létezik olyan egész együtthatós $v(x)$ polinom, amelyre igaz, hogy $v(7) = 11$ és $v(11) = 13$.

**Megoldás.**

Egész együtthatós $v$-re és egész $a, b$-re $a - b \mid v(a) - v(b)$, mert $v(a) - v(b) = \sum_k c_k(a^k - b^k)$, és $a - b \mid a^k - b^k$. Itt $11 - 7 = 4$ kellene, hogy osztója legyen $v(11) - v(7) = 13 - 11 = 2$-nek – ez hamis. Tehát nincs ilyen polinom. $\blacksquare$

::: elmelet
**Elméleti háttér — $a - b \mid v(a) - v(b)$.** Egész együtthatós polinomra minden egész $a, b$-re $a - b \mid v(a) - v(b)$, mert $v(a) - v(b) = \sum_k c_k(a^k - b^k)$, és minden tag osztható $a - b$-vel. Ez kongruenciával: $a \equiv b \pmod m \Rightarrow v(a) \equiv v(b) \pmod m$. Egyetlen sérülő oszthatóság elég a lehetetlenség igazolásához.
:::

## 16. feladat

Bizonyítsuk be, hogy egyetlen nem konstans, egész együtthatós $v(x)$ polinom sem adhat minden $x$ egész számra prímszám értéket.

**Megoldás.**

Tegyük fel, hogy $v$ nem konstans, egész együtthatós, és minden egész helyen prímet vesz fel. Legyen $a$ egész és $p = v(a)$ (prím). Minden $k$ egészre $(a + kp) - a = kp \mid v(a + kp) - v(a)$, így $p \mid v(a + kp)$. Mivel $v(a + kp)$ prím és osztható $p$-vel, $v(a + kp) = p$ (illetve negatív prímeket is megengedve $\pm p$). Tehát $v - p$ (vagy $v + p$) végtelen sok helyen nulla, így azonosan nulla, azaz $v$ konstans – ellentmondás. $\blacksquare$

::: elmelet
**Elméleti háttér — polinom gyökeinek száma.** Egy nem nulla, $d$-edfokú polinomnak legfeljebb $d$ gyöke van (test felett). Ha tehát egy polinom végtelen sok helyen felvesz egy értéket, akkor konstans. A $v(a + kp) \equiv v(a) \equiv 0 \pmod p$ kongruencia (az előző feladat elve) a végtelen sok egyenlő értéket kikényszeríti.
:::

## 17. feladat

(Schur tétele polinomokra) Bizonyítsuk be, hogy ha $v(x)$ egy egész együtthatós, nem konstans polinom, akkor a $v(1), v(2), v(3), \dots$ helyettesítési értékeknek összesen végtelen sok különböző prímosztója van.

**Megoldás.**

Legyen $v(x) = c_dx^d + \dots + c_1x + c_0$, $d \ge 1$.

**1. eset: $c_0 \neq 0$.** Tegyük fel, hogy csak véges sok prím, $p_1, \dots, p_k$ osztja valamelyik $v(n)$-t ($n \ge 1$), és legyen $P = p_1 \cdots p_k$. Pozitív egész $t$-re
$$v(|c_0|Pt) = c_0 + \sum_{j \ge 1} c_j(|c_0|Pt)^j = c_0\left(1 + Pt\,w(t)\right)$$
valamely $w \in \mathbb{Z}[t]$-vel, mert minden $j \ge 1$-re a tag osztható $c_0Pt$-vel. Mivel $v$ nem konstans, $|v(x)| \to \infty$, így elég nagy $t$-re $|1 + Pt\,w(t)| > 1$, tehát van $q$ prímosztója. De $1 + Pt\,w(t) \equiv 1 \pmod{p_i}$ minden $i$-re, így $q$ egyik $p_i$-vel sem egyenlő, mégis osztja $v(|c_0|Pt)$-t – ellentmondás.

**2. eset: $c_0 = 0$.** Írjuk $v(x) = x^mu(x)$ alakba, $u(0) \neq 0$. Ha $u$ konstans, akkor $v(p) = u \cdot p^m$ minden $p$ prímre osztható $p$-vel – végtelen sok prímosztó. Ha $u$ nem konstans, akkor az 1. eset szerint az $u(n)$ értékeknek végtelen sok prímosztója van, és ezek $v(n)$-t is osztják. $\blacksquare$

::: elmelet
**Elméleti háttér — Schur tétele, Euklidesz-típusú érveléssel.** Feltesszük, hogy véges sok prím osztja az értékeket, és egy olyan helyet választunk ($x = |c_0|Pt$), ahol a polinom értéke $c_0(1 + P\cdot \text{valami})$ alakú: a második tényező minden feltételezett prímmel osztva $1$ maradékot ad, tehát „új” prímtényezője van. A kulcs: $v(x) - v(0)$ osztható $x$-szel, és nem konstans polinom abszolút értéke végtelenbe tart.
:::

## 18. feladat

Ha a 2 (pontosan) háromszoros gyöke $f$-nek és négyszeres gyöke $g$-nek, akkor hányszoros gyöke $f + g$-nek, illetve $f + g + fg$-nek?

**Megoldás.**

Írjuk $f = (x - 2)^3 f_1$, $g = (x - 2)^4 g_1$, ahol $f_1(2) \ne 0$ és $g_1(2) \ne 0$. Ekkor
$$f + g = (x - 2)^3\big(f_1 + (x - 2)g_1\big),$$
és a zárójel értéke a $2$ helyen $f_1(2) \neq 0$: **$f + g$-nek a 2 pontosan háromszoros gyöke.** Hasonlóan
$$f + g + fg = (x - 2)^3\big(f_1 + (x - 2)g_1 + (x - 2)^4f_1g_1\big),$$
a zárójel értéke a $2$-ben ismét $f_1(2) \neq 0$: **$f + g + fg$-nek is pontosan háromszoros gyöke.**

::: elmelet
**Elméleti háttér — multiplicitás kiemeléssel.** $c$ pontosan $k$-szoros gyöke $f$-nek $\iff$ $f = (x - c)^kf_1$, ahol $f_1(c) \ne 0$. Összegnél és szorzatnál a legkisebb közös hatványt emeljük ki, és megnézzük, hogy a maradék tényező értéke a $c$ helyen nulla-e. Ha a multiplicitások különbözők, az összegé a kisebbik.
:::

## 19. feladat

Igazoljuk, hogy az $x^2 + bx + c$-nek pontosan akkor van kétszeres gyöke, ha $b^2 = 4c$.

**Megoldás.**

Teljes négyzetté alakítva
$$x^2 + bx + c = \left(x + \frac b2\right)^2 - \frac{b^2 - 4c}{4}.$$
Ha $b^2 = 4c$, akkor $x^2 + bx + c = \left(x + \frac b2\right)^2$, tehát $-\frac b2$ kétszeres gyök. Megfordítva, ha $r$ kétszeres gyök, akkor (a polinom normált és másodfokú) $x^2 + bx + c = (x - r)^2 = x^2 - 2rx + r^2$, így $b = -2r$, $c = r^2$, és $b^2 = 4r^2 = 4c$. $\blacksquare$

::: elmelet
**Elméleti háttér — teljes négyzetté alakítás és diszkrimináns.** $x^2 + bx + c = \left(x + \frac b2\right)^2 - \frac{D}{4}$, ahol $D = b^2 - 4c$ a **diszkrimináns**. $D = 0$ esetén a polinom teljes négyzet, tehát kétszeres gyöke van; megfordítva egy normált másodfokú polinom kétszeres gyök esetén $(x - r)^2$, és az együtthatók összevetése $D = 0$-t ad.
:::

## 20. feladat

(A racionális gyökteszt) Bizonyítsuk be, hogy ha a $\frac{p}{q}$ (ahol $p$ és $q$ relatív prím egész számok) racionális szám gyöke az $f(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$ egész együtthatós polinomnak, akkor $p \mid a_0$ és $q \mid a_n$.

**Megoldás.**

$f\left(\frac pq\right) = 0$-t $q^n$-nel szorozva:
$$a_np^n + a_{n-1}p^{n-1}q + \dots + a_1pq^{n-1} + a_0q^n = 0.$$
Az $a_0q^n$ kivételével minden tag osztható $p$-vel, így $p \mid a_0q^n$. Mivel $(p, q) = 1$, $(p, q^n) = 1$, tehát $p \mid a_0$. Ugyanígy az $a_np^n$ kivételével minden tag osztható $q$-val, így $q \mid a_np^n$, és $(q, p^n) = 1$ miatt $q \mid a_n$. $\blacksquare$

::: elmelet
**Elméleti háttér — racionális gyökteszt.** Ha $\frac pq$ (egyszerűsített tört) gyöke az egész együtthatós $f$-nek, akkor $p \mid a_0$ és $q \mid a_n$. A bizonyítás: a nevezővel felszorzunk, és minden tag osztható $p$-vel (illetve $q$-val), egy kivételével; a kivételes tagra az **Euklideszi lemma** ($p \mid ab$, $(p, b) = 1 \Rightarrow p \mid a$) alkalmazható.
:::

## 21. feladat

A racionális gyökteszt segítségével soroljuk fel a lehetséges racionális gyököket, majd határozzuk meg az $f(x) = 2x^3 - 3x^2 - 11x + 6$ polinom összes racionális gyökét.

**Megoldás.**

$a_0 = 6$, $a_3 = 2$; a lehetséges racionális gyökök $\frac pq$, ahol $p \mid 6$ és $q \mid 2$ ($q > 0$):
$$\pm1,\ \pm2,\ \pm3,\ \pm6,\ \pm\frac12,\ \pm\frac32.$$
Próbálgatással $f(3) = 54 - 27 - 33 + 6 = 0$. Horner:

|   | $2$ | $-3$ | $-11$ | $6$ |
|:---:|:---:|:---:|:---:|:---:|
| $3$ | $2$ | $3$ | $-2$ | $0$ |

$f(x) = (x - 3)(2x^2 + 3x - 2) = (x - 3)(2x - 1)(x + 2)$. **A racionális gyökök: $3$, $\frac12$, $-2$** (és ez az összes gyök).

::: elmelet
**Elméleti háttér — racionális gyökök keresése.** A racionális gyökteszt véges jelöltlistát ad ($\pm \frac{a_0 \text{ osztói}}{a_n \text{ osztói}}$). Egy talált gyököt Hornerrel kiemelünk, és a hányadosra (amely már alacsonyabb fokú) folytatjuk; másodfokú hányadosnál a megoldóképlet vagy szorzattá bontás befejezi a munkát.
:::

# Algebra és számelmélet – 4. feladatsor – megoldások

## 1. feladat

Milyen maradékot adhat egy négyzetszám 3-mal, 4-gyel, 5-tel, 8-cal, illetve 9-cel osztva?

**Megoldás.**

Elég az összes maradékosztály egy-egy reprezentánsát négyzetre emelni:

| modulus | $0^2, 1^2, 2^2, \dots$ maradékai | lehetséges maradékok |
|:---:|:---|:---:|
| 3 | $0, 1, 1$ | $0, 1$ |
| 4 | $0, 1, 0, 1$ | $0, 1$ |
| 5 | $0, 1, 4, 4, 1$ | $0, 1, 4$ |
| 8 | $0, 1, 4, 1, 0, 1, 4, 1$ | $0, 1, 4$ |
| 9 | $0, 1, 4, 0, 7, 7, 0, 4, 1$ | $0, 1, 4, 7$ |

::: elmelet
**Elméleti háttér — kongruenciák és maradékosztályok.** $a \equiv b \pmod m$, ha $m \mid a - b$; a kongruencia összeadással, szorzással és hatványozással kompatibilis. Ezért egy kifejezés ($x^2$) maradéka csak $x$ maradékától függ, és elég a $0, 1, \dots, m-1$ reprezentánsokat végignézni. (Szimmetria: $(-x)^2 = x^2$, így elég a „fél” maradékrendszer.)
:::

## 2. feladat

Határozzuk meg a $3^{2026}$ utolsó számjegyét.

**Megoldás.**

$3$ hatványainak utolsó jegye 4-es periódussal ismétlődik: $3, 9, 7, 1, 3, \dots$ (mert $3^4 = 81 \equiv 1 \pmod{10}$). Mivel $2026 = 4 \cdot 506 + 2$, $3^{2026} \equiv 3^2 = 9 \pmod{10}$. **Az utolsó jegy 9.**

::: elmelet
**Elméleti háttér — hatványok periodicitása.** Egy szám hatványainak maradéka modulo $m$ periodikus (véges sok maradék van, és a következő tag csak az előzőtől függ). Ha $a^k \equiv 1 \pmod m$, akkor $a^n \equiv a^{n \bmod k} \pmod m$, így elég a kitevő maradékát ismerni ($k$-val osztva). Utolsó jegy = maradék $10$-zel osztva.
:::

## 3. feladat

Milyen számjegyre végződik a $4^{100} + 5^{100}$ összeg?

**Megoldás.**

$4^{100} = 16^{50}$, és $6$-ra végződő szám minden hatványa $6$-ra végződik. $5^{100}$ $5$-re végződik. $6 + 5 = 11$, így **az összeg 1-re végződik.**

::: elmelet
**Elméleti háttér — utolsó jegy kongruenciával.** Az utolsó jegy a $10$-es maradék, és a kongruenciák összeadhatók. Bizonyos jegyek „fixpontok” a hatványozásra ($0, 1, 5, 6$ minden hatványa ugyanarra végződik), ezért a kitevőt alkalmasan átírva ($4^{100} = 16^{50}$) a maradék azonnal látszik.
:::

## 4. feladat

Lehet-e $1! + 2! + 3! + \dots + 2026!$ egy egész szám négyzete?

**Megoldás.**

**Nem.** $1! + 2! + 3! + 4! = 1 + 2 + 6 + 24 = 33$, és $k \ge 5$-re $k!$ osztható 10-zel. Így az összeg $3$-ra végződik. Négyzetszám viszont csak $0, 1, 4, 5, 6, 9$-re végződhet (az $0^2, \dots, 9^2$ utolsó jegyei). (Ugyanez mod 5: az összeg $\equiv 3$, a négyzetek $\equiv 0, 1, 4$.)

::: elmelet
**Elméleti háttér — négyzetszámok kizárása maradékkal.** Egy szám nem négyzetszám, ha olyan maradékot ad valamely modulus szerint, amelyet négyzetszám nem adhat (kvadratikus maradékok). A faktoriálisok egy indextől kezdve oszthatók a modulussal, így az összeg maradéka csak az első néhány tagtól függ.
:::

## 5. feladat

Igazoljuk, hogy három egymást követő egész szám négyzetösszege 3-mal osztva mindig 2-t ad maradékul.

**Megoldás.**

$$(n - 1)^2 + n^2 + (n + 1)^2 = 3n^2 + 2 \equiv 2 \pmod 3. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — szimmetrikus változóválasztás.** Három egymást követő számot $n - 1, n, n + 1$ alakban írva a lineáris tagok kiesnek, és a kifejezés egyszerű: $3n^2 + 2$. A maradék ebből leolvasható (a $3n^2$ tag osztható $3$-mal).
:::

## 6. feladat

Számítsuk ki az euklideszi algoritmus segítségével a $(420, 154)$ értéket, majd fejezzük ki az eredményt a két szám egész együtthatós lineáris kombinációjaként.

**Megoldás.**

Euklideszi algoritmus:
$$420 = 2 \cdot 154 + 112, \quad 154 = 1 \cdot 112 + 42, \quad 112 = 2 \cdot 42 + 28, \quad 42 = 1 \cdot 28 + 14, \quad 28 = 2 \cdot 14.$$
Tehát **$(420, 154) = 14$**. Visszafelé helyettesítve:
$$14 = 42 - 28 = 42 - (112 - 2 \cdot 42) = 3 \cdot 42 - 112 = 3(154 - 112) - 112 = 3 \cdot 154 - 4 \cdot 112,$$
$$14 = 3 \cdot 154 - 4(420 - 2 \cdot 154) = 11 \cdot 154 - 4 \cdot 420.$$
(Ellenőrzés: $1694 - 1680 = 14$.)

::: elmelet
**Elméleti háttér — euklideszi algoritmus és Bézout-azonosság.** $(a, b) = (b, a \bmod b)$, mert a közös osztók ugyanazok; az ismételt maradékos osztás véges sok lépésben megáll, és az utolsó nem nulla maradék a legnagyobb közös osztó. Az egyenlőségeket visszafelé behelyettesítve $(a, b) = ua + vb$ alakot kapunk (**Bézout-azonosság**, „kibővített euklideszi algoritmus”).
:::

## 7. feladat

Bizonyítsuk be, hogy minden $n \in \mathbb{N}$ esetén $(2n + 1, 9n + 4) = 1$.

**Megoldás.**

$$2(9n + 4) - 9(2n + 1) = -1,$$
így bármely közös osztó osztja $1$-et: $(2n + 1, 9n + 4) = 1$. $\blacksquare$

::: elmelet
**Elméleti háttér — lnko lineáris kombinációval.** Ha $d \mid x$ és $d \mid y$, akkor $d$ osztja $x$ és $y$ minden egész lineáris kombinációját. Ha találunk olyan kombinációt, amely $\pm 1$, akkor a közös osztó csak $1$ lehet: a két szám relatív prím. A kombinációt úgy keressük, hogy a változó ($n$) kiessen.
:::

## 8. feladat

Határozzuk meg a $(3n + 5, 2n + 3)$ és a $(n^2 + n, 2n + 1)$ értékét, ha $n$ tetszőleges pozitív egész szám.

**Megoldás.**

- $3(2n + 3) - 2(3n + 5) = -1$, tehát **$(3n + 5, 2n + 3) = 1$**.
- $(n, 2n + 1) = (n, 1) = 1$ és $(n + 1, 2n + 1) = (n + 1, 2n + 1 - 2(n+1)) = (n + 1, -1) = 1$. Mivel $2n + 1$ relatív prím $n$-hez és $n + 1$-hez is, a szorzatukhoz is: **$(n^2 + n, 2n + 1) = 1$**.

::: elmelet
**Elméleti háttér — relatív prímség és szorzat.** Ha $(a, c) = 1$ és $(b, c) = 1$, akkor $(ab, c) = 1$ (mert egy közös prímosztó $a$-t vagy $b$-t osztaná). Lineáris kifejezések lnko-jánál az euklideszi lépésekkel ($(a, b) = (a, b - ka)$) a változót kiküszöböljük.
:::

## 9. feladat

Határozzuk meg a $p(x) = x^4 - 2x^3 + 2x - 1$ és a $q(x) = x^3 - x^2 - x + 1$ polinomok kitüntetett közös osztóját az $\mathbb{R}[x]$ polinomgyűrűben.

**Megoldás.**

Szorzattá alakítva:
$$q(x) = x^2(x - 1) - (x - 1) = (x - 1)(x^2 - 1) = (x - 1)^2(x + 1),$$
$$p(x) = (x^2 - 1)(x^2 - 2x + 1) = (x - 1)^3(x + 1).$$
(Ellenőrzés: $(x^2 - 1)(x^2 - 2x + 1) = x^4 - 2x^3 + 2x - 1$.) A kitüntetett (normált) legnagyobb közös osztó
$$(p, q) = (x - 1)^2(x + 1) = x^3 - x^2 - x + 1 = q(x).$$
Az euklideszi algoritmus egy lépésben ugyanezt adja: $p(x) = (x - 1)\,q(x) + 0$.

::: elmelet
**Elméleti háttér — polinomok lnko-ja.** $K[x]$-ben is van maradékos osztás, így euklideszi algoritmus és legnagyobb közös osztó; ez csak konstans szorzó erejéig egyértelmű, a **kitüntetett** (normált, főegyüttható $1$) változatot választjuk. Ha a polinomok gyöktényezős alakja ismert, az lnko a közös gyöktényezők a kisebbik multiplicitással (mint egészeknél a prímkitevők minimuma).
:::

## 10. feladat

Tegyük fel, hogy az $a$ és $b$ egész számok relatív prímek, azaz $(a, b) = 1$. Határozzuk meg az $(a + b, a - b)$ legnagyobb közös osztó lehetséges értékeit.

**Megoldás.**

Legyen $d = (a + b, a - b)$. Ekkor $d \mid (a + b) + (a - b) = 2a$ és $d \mid (a + b) - (a - b) = 2b$, így $d \mid (2a, 2b) = 2(a, b) = 2$. Tehát **$d \in \{1, 2\}$**, és mindkettő előfordul: $a = 2, b = 1$: $(3, 1) = 1$; $a = 3, b = 1$: $(4, 2) = 2$. ($d = 2$ pontosan akkor, ha $a$ és $b$ mindkettő páratlan.)

::: elmelet
**Elméleti háttér — a közös osztó mindkét számot „örökli”.** $d = (a + b, a - b)$ osztja az összegüket és különbségüket ($2a$, $2b$), tehát $d \mid (2a, 2b) = 2(a, b) = 2$. A lehetséges értékeket példákkal igazoljuk. (Általában: invertálható egész együtthatós lineáris transzformáció — itt determináns $-2$ — legfeljebb a determináns osztóival változtatja az lnko-t.)
:::

## 11. feladat

Keressük meg az összes olyan $x, y$ természetes számokból álló párt, amelyekre a legkisebb közös többszörös és a legnagyobb közös osztó értéke: $[x, y] = 168$ és $(x, y) = 14$.

**Megoldás.**

Legyen $x = 14a$, $y = 14b$, ahol $(a, b) = 1$. Ekkor $[x, y] = 14ab = 168$, azaz $ab = 12$. A relatív prím felbontások: $1 \cdot 12$, $3 \cdot 4$ (a $2 \cdot 6$ nem jó). **A megoldások:**
$$(x, y) \in \{(14, 168),\ (168, 14),\ (42, 56),\ (56, 42)\}.$$

::: elmelet
**Elméleti háttér — lnko és lkkt kapcsolata.** $(x, y)\,[x, y] = xy$, és ha $d = (x, y)$, akkor $x = da$, $y = db$, ahol $(a, b) = 1$, és $[x, y] = dab$. Így a feladat a $\frac{[x,y]}{(x,y)}$ szám **relatív prím** tényezőpárokra bontására vezet (egy prímhatvány nem oszolhat meg $a$ és $b$ között).
:::

## 12. feladat

Mely pozitív egész $n$ számok esetén teljesül, hogy $n + 3 \mid n^2 + 7$?

**Megoldás.**

$n^2 + 7 = (n + 3)(n - 3) + 16$, tehát $n + 3 \mid n^2 + 7 \iff n + 3 \mid 16$. Mivel $n + 3 \ge 4$: $n + 3 \in \{4, 8, 16\}$, azaz **$n \in \{1, 5, 13\}$**. (Ellenőrzés: $4 \mid 8$, $8 \mid 32$, $16 \mid 176$.)

::: elmelet
**Elméleti háttér — polinomosztás és oszthatóság.** Ha $n^2 + 7 = (n + 3)q(n) + r$ (maradékos osztás polinomként, egész maradékkal), akkor $n + 3 \mid n^2 + 7 \iff n + 3 \mid r$. Így a végtelen sok $n$-re vonatkozó kérdés egy rögzített szám ($16$) osztóinak felsorolására redukálódik.
:::

## 13. feladat

Melyik igaz az alábbi állítások közül:

(1) Ha $d \mid 7x + 2y$ és $d \mid 3x + y$, akkor $d \mid x$ és $d \mid y$.

(2) Ha $d \mid 4x + 3y$ és $d \mid 2x + y$, akkor $d \mid x$ és $d \mid y$.

**Megoldás.**

**(1) Igaz.** $x$ és $y$ kifejezhető a két számból egész együtthatókkal:
$$x = (7x + 2y) - 2(3x + y), \qquad y = 7(3x + y) - 3(7x + 2y).$$
(Az együttható-mátrix determinánsa $7 - 6 = 1$.)

**(2) Hamis.** Itt a determináns $4 \cdot 1 - 3 \cdot 2 = -2$, és valóban: $d = 2$, $x = 1$, $y = 0$ esetén $4x + 3y = 4$ és $2x + y = 2$ osztható 2-vel, de $x = 1$ nem.

::: elmelet
**Elméleti háttér — unimoduláris transzformáció.** Ha $(u, v) = (x, y)M$ egy egész mátrixszal, akkor $x$ és $y$ pontosan akkor fejezhető ki egész együtthatókkal $u$-ból és $v$-ből, ha $\det M = \pm 1$ (az inverz mátrix is egész). Ekkor a közös osztók halmaza ugyanaz. Ha $|\det M| > 1$, a determináns prímosztói „elrejthetnek” osztót — erre ellenpéldát keresünk.
:::

## 14. feladat

Legyen $F_n$ az $n$-edik Fibonacci-szám ($F_1 = 1$, $F_2 = 1$, $F_{n+1} = F_n + F_{n-1}$). Igazoljuk, hogy tetszőleges $n \ge 1$ egész számra $(F_n, F_{n+1}) = 1$.

**Megoldás.**

Az euklideszi lépés $(a, b) = (a, b - a)$ szerint
$$(F_n, F_{n+1}) = (F_n, F_{n+1} - F_n) = (F_n, F_{n-1}) = (F_{n-1}, F_n) = \dots = (F_1, F_2) = (1, 1) = 1.$$
(Formálisan: indukció $n$ szerint.) $\blacksquare$

::: elmelet
**Elméleti háttér — euklideszi lépés Fibonacci-számokon.** $(a, b) = (a, b - a)$, és a Fibonacci-rekurzió szerint $F_{n+1} - F_n = F_{n-1}$: az euklideszi algoritmus a Fibonacci-sorozaton visszafelé lépked, amíg $(1, 1) = 1$-hez ér. (Ez a legrosszabb eset az euklideszi algoritmusban: Lamé tétele.)
:::

## 15. feladat

Bizonyítsuk be, hogy ha $p \ge 5$ prímszám, akkor a $p^2 - 1$ kifejezés osztható 24-gyel.

**Megoldás.**

$p^2 - 1 = (p - 1)(p + 1)$.

- $p$ páratlan, így $p - 1$ és $p + 1$ két szomszédos páros szám, egyikük 4-gyel is osztható: $8 \mid p^2 - 1$.
- $3 \nmid p$, így $p - 1, p, p + 1$ közül (három szomszédos szám) $p - 1$ vagy $p + 1$ osztható 3-mal: $3 \mid p^2 - 1$.

Mivel $(8, 3) = 1$, $24 \mid p^2 - 1$. $\blacksquare$

::: elmelet
**Elméleti háttér — oszthatóság relatív prím tényezőkre bontva.** $24 = 8 \cdot 3$, $(8, 3) = 1$. $8$-cal: két szomszédos páros szám szorzata (az egyik $4$-gyel is osztható). $3$-mal: három egymást követő szám közül egy osztható $3$-mal, és ez nem $p$ (mert $p \ge 5$ prím). Kongruenciával: $p \equiv \pm 1 \pmod 6$, így $p^2 \equiv 1 \pmod{24}$.
:::

## 16. feladat

Igazoljuk, hogy egy pozitív egész szám pozitív osztóinak száma pontosan akkor páratlan, ha a szám egy egész szám négyzete.

**Megoldás.**

Párosítsuk az $n$ szám $d$ osztóját az $\frac nd$ osztóval. Ez a párosítás involúció; egy osztó akkor és csak akkor van párban önmagával, ha $d = \frac nd$, azaz $d^2 = n$. A többi osztó kételemű párokba rendeződik. Tehát az osztók száma pontosan akkor páratlan, ha van $d$, amelyre $d^2 = n$, vagyis ha $n$ négyzetszám. $\blacksquare$

(Képlettel: $n = \prod p_i^{\alpha_i}$ esetén az osztók száma $\prod(\alpha_i + 1)$, ami pontosan akkor páratlan, ha minden $\alpha_i$ páros.)

::: elmelet
**Elméleti háttér — párosítás involúcióval.** Ha egy véges halmazon adott egy önmaga inverz leképezés ($d \mapsto \frac nd$), akkor az elemek kételemű párokba és fixpontokba rendeződnek, így a halmaz elemszámának paritása a fixpontok számának paritása. Itt fixpont csak $d = \sqrt n$ lehet. Az osztószám-függvény $d(n) = \prod(\alpha_i + 1)$ képlete ugyanezt mutatja.
:::

## 17. feladat

Igazoljuk a Legendre-formulát, vagyis hogy a $p$ prímszám kitevője az $n!$ prímtényezős felbontásában
$$v_p(n!) = \sum_{k=1}^{\infty} \left\lfloor \frac{n}{p^k} \right\rfloor.$$
Ezt felhasználva lássuk be a $v_p(n!) < \frac{n}{p-1}$ egyenlőtlenséget.

**Megoldás.**

**Legendre-formula.** $v_p(n!) = \sum_{m=1}^{n} v_p(m)$, és $v_p(m)$ azon $k \ge 1$ kitevők száma, amelyekre $p^k \mid m$. Kettős leszámlálással (az $(m, k)$ párokat $k$ szerint csoportosítva):
$$v_p(n!) = \sum_{m=1}^{n}\#\{k \ge 1 : p^k \mid m\} = \sum_{k \ge 1}\#\{m \le n : p^k \mid m\} = \sum_{k=1}^{\infty}\left\lfloor \frac{n}{p^k}\right\rfloor,$$
hiszen $1$ és $n$ között $\lfloor n/p^k \rfloor$ darab $p^k$-val osztható szám van. Az összeg valójában véges: $p^k > n$-re a tagok nullák.

**Becslés.** $\lfloor x \rfloor \le x$ miatt, és mert csak véges sok nem nulla tag van, míg a végtelen mértani sor minden tagja pozitív:
$$v_p(n!) = \sum_{k=1}^{K}\left\lfloor \frac{n}{p^k}\right\rfloor \le \sum_{k=1}^{K}\frac{n}{p^k} < \sum_{k=1}^{\infty}\frac{n}{p^k} = \frac{n/p}{1 - 1/p} = \frac{n}{p - 1}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — Legendre-formula kettős leszámlálással.** $v_p(n!) = \sum_{m \le n} v_p(m)$, és $v_p(m)$ = azon $k$-k száma, amelyekre $p^k \mid m$. Az $(m, k)$ párokat kétféleképpen számolva (előbb $m$, majd $k$ szerint) a $\sum_k \lfloor n/p^k \rfloor$ alakot kapjuk. A becsléshez $\lfloor x \rfloor \le x$ és a **mértani sor összege** ($\sum_{k \ge 1} p^{-k} = \frac{1}{p-1}$) elég.
:::

## 18. feladat

Lássuk be, hogy minden $x \ge 1$ valós számra fennáll a
$$\sum_{n \le x} \frac{1}{n} < \prod_{p \le x} \left(1 - \frac{1}{p}\right)^{-1}$$
egyenlőtlenség, ahol a szorzat az $x$-nél nem nagyobb prímszámokon fut végig.

**Megoldás.**

Minden $p$ prímre a mértani sor összegképlete szerint
$$\left(1 - \frac1p\right)^{-1} = \sum_{k=0}^{\infty}\frac{1}{p^k}.$$
A $p \le x$ prímekre (véges sok) ezeket a nemnegatív tagú, konvergens sorokat összeszorozva, majd tagonként kifejtve:
$$\prod_{p \le x}\left(1 - \frac1p\right)^{-1} = \sum_{k_1, \dots, k_r \ge 0}\frac{1}{p_1^{k_1}\cdots p_r^{k_r}} = \sum_{n \in S_x}\frac1n,$$
ahol $p_1, \dots, p_r$ az $x$-nél nem nagyobb prímek, és $S_x$ azon pozitív egészek halmaza, amelyeknek minden prímtényezője $\le x$. Itt a számelmélet alaptétele miatt minden $n \in S_x$ pontosan egyszer szerepel.

Minden $n \le x$ prímtényezői $\le x$, így $\{1, \dots, \lfloor x \rfloor\} \subseteq S_x$, és
$$\sum_{n \le x}\frac1n \le \sum_{n \in S_x}\frac1n = \prod_{p \le x}\left(1 - \frac1p\right)^{-1}.$$
Ha $x \ge 2$, az egyenlőtlenség **szigorú**, mert pl. $2^k \in S_x$ minden $k$-ra, és $2^k > x$ is előfordul. $\blacksquare$

*Megjegyzés:* $1 \le x < 2$ esetén nincs $x$-nél nem nagyobb prím, a szorzat üres ($= 1$), és a bal oldal is $1$ – itt egyenlőség áll, tehát a szigorú egyenlőtlenség $x \ge 2$-re igaz. *Következmény:* mivel a harmonikus sor divergens, $\prod_p (1 - 1/p)^{-1} = \infty$, amiből $\sum_p \frac1p = \infty$ is adódik.

::: elmelet
**Elméleti háttér — Euler-szorzat (elemi változat).** A $(1 - \frac1p)^{-1} = \sum_k p^{-k}$ mértani sorokat összeszorozva és kifejtve **minden** olyan $n$ reciproka pontosan egyszer jelenik meg, amelynek prímtényezői $\le x$ — ez a **számelmélet alaptételének** (egyértelmű prímfelbontás) következménye. Az $n \le x$ számok mind ilyenek, ezért a szorzat legalább a harmonikus részletösszeg. Mivel a harmonikus sor divergens, a prímek reciprokainak összege is divergens (Euler).
:::

# Algebra és számelmélet – 5. feladatsor – megoldások

## 1. feladat

Bizonyítsuk be, hogy a komplex számok szorzása asszociatív és disztributív, vagyis $\forall x, y, z \in \mathbb{C}$-re $(xy)z = x(yz)$, $x(y + z) = xy + xz$, $(x + y)z = xz + yz$.

**Megoldás.**

Legyen $x = a + bi$, $y = c + di$, $z = e + fi$; a szorzás definíciója $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$.

**Asszociativitás.** $xy = (ac - bd) + (ad + bc)i$, így
$$(xy)z = (ace - bde - adf - bcf) + (acf - bdf + ade + bce)i.$$
$yz = (ce - df) + (cf + de)i$, így
$$x(yz) = (ace - adf - bcf - bde) + (acf + ade + bce - bdf)i.$$
A két eredmény tagról tagra megegyezik.

**Disztributivitás.**
$$x(y + z) = \big(a(c + e) - b(d + f)\big) + \big(a(d + f) + b(c + e)\big)i = \big[(ac - bd) + (ad + bc)i\big] + \big[(ae - bf) + (af + be)i\big] = xy + xz.$$
A szorzás kommutatív (a képlet szimmetrikus $x$-ben és $y$-ban), így $(x + y)z = z(x + y) = zx + zy = xz + yz$. $\blacksquare$

::: elmelet
**Elméleti háttér — $\mathbb C$ mint test.** A komplex számok rendezett valós számpárok, $(a, b) \leftrightarrow a + bi$, a szorzás definíciója $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$. A testaxiómák (asszociativitás, disztributivitás stb.) a valós számok megfelelő tulajdonságaiból **komponensenkénti számolással** adódnak. Ugyanezt adja, ha $\mathbb C$-t az $\mathbb R[x]/(x^2 + 1)$ faktorgyűrűként fogjuk fel.
:::

## 2. feladat

Végezzük el az alábbi műveleteket: $(2 - 3i)(1 + 4i)$, $-2/i$, $(2 + 5i)/(1 - 2i)$, $|\overline{(3 - 2i)}/(3 - 2i)|$, $|(5 - 2026i)^{50}/(5 + 2026i)^{50}|$, $(1 - i)^2$, $(1 - i)^{1024}$, $(1 - i\sqrt{3})^3$.

**Megoldás.**

- $(2 - 3i)(1 + 4i) = 2 + 8i - 3i - 12i^2 = 14 + 5i$.
- $-\dfrac2i = -2 \cdot \dfrac{-i}{1} = 2i$ (mert $\frac1i = -i$).
- $\dfrac{2 + 5i}{1 - 2i} = \dfrac{(2 + 5i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \dfrac{2 + 4i + 5i - 10}{5} = \dfrac{-8 + 9i}{5}$.
- $\left|\dfrac{\overline{3 - 2i}}{3 - 2i}\right| = \dfrac{|3 + 2i|}{|3 - 2i|} = \dfrac{\sqrt{13}}{\sqrt{13}} = 1$.
- $\left|\dfrac{(5 - 2026i)^{50}}{(5 + 2026i)^{50}}\right| = \left(\dfrac{|5 - 2026i|}{|5 + 2026i|}\right)^{50} = 1$ (konjugáltak abszolút értéke egyenlő).
- $(1 - i)^2 = 1 - 2i + i^2 = -2i$.
- $(1 - i)^{1024} = \left((1 - i)^2\right)^{512} = (-2i)^{512} = 2^{512}\,i^{512} = 2^{512}$, mert $4 \mid 512$.
- $(1 - i\sqrt3)^3 = 1 - 3i\sqrt3 + 3(i\sqrt3)^2 - (i\sqrt3)^3 = 1 - 3\sqrt3\,i - 9 + 3\sqrt3\,i = -8$. (Trigonometrikusan: $1 - i\sqrt3 = 2(\cos(-60^\circ) + i\sin(-60^\circ))$, köbe $8(\cos(-180^\circ) + i\sin(-180^\circ)) = -8$.)

::: elmelet
**Elméleti háttér — számolás algebrai és trigonometrikus alakban.** Osztásnál **a nevező konjugáltjával bővítünk**: $\frac{w}{z} = \frac{w\overline z}{|z|^2}$, mert $z\overline z = |z|^2$ valós. Az abszolút érték **multiplikatív** ($|zw| = |z||w|$, $|z^n| = |z|^n$), és $|\overline z| = |z|$. Hatványozásnál trigonometrikus alakban (Moivre) vagy kis hatványok kiszámolásával ($(1 - i)^2 = -2i$, $i^4 = 1$) haladunk.
:::

## 3. feladat

Igazoljuk, hogy $z \in \mathbb{C}$ abszolút értéke akkor és csak akkor 1, ha reciproka megegyezik a konjugáltjával.

**Megoldás.**

$z \neq 0$ esetén
$$\frac1z = \overline z \iff z\overline z = 1 \iff |z|^2 = 1 \iff |z| = 1. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — $z\overline z = |z|^2$.** A konjugált és az abszolút érték kapcsolata: $z\overline z = a^2 + b^2 = |z|^2$. Ebből $z \ne 0$ esetén $\frac1z = \frac{\overline z}{|z|^2}$, így a reciprok és a konjugált pontosan az egységkörön egyezik meg. (Az egységkör pontjai a szorzásra csoportot alkotnak.)
:::

## 4. feladat

Határozzuk meg a következő összeg algebrai alakját: $i^{123} + i^{124} + i^{125} + i^{126}$.

**Megoldás.**

$i^{123} = i^{120} \cdot i^3 = -i$, $i^{124} = 1$, $i^{125} = i$, $i^{126} = -1$. Az összeg $-i + 1 + i - 1 = \mathbf{0}$. (Vagy: $i^{123}(1 + i + i^2 + i^3) = i^{123} \cdot 0$.)

::: elmelet
**Elméleti háttér — $i$ hatványai.** $i^4 = 1$, ezért $i^n$ csak $n \bmod 4$-től függ: $1, i, -1, -i$. Négy egymást követő hatvány összege $i^m(1 + i + i^2 + i^3) = 0$ (az egységgyökök összege nulla, ld. 20. feladat).
:::

## 5. feladat

Oldjuk meg a komplex számok halmazán az alábbi egyenletet: $3z + 2\overline{z} = 10 - 4i$.

**Megoldás.**

Legyen $z = a + bi$. Ekkor $3z + 2\overline z = 3a + 3bi + 2a - 2bi = 5a + bi = 10 - 4i$, így $a = 2$, $b = -4$. **$z = 2 - 4i$.**

::: elmelet
**Elméleti háttér — egyenlet valós és képzetes részre bontva.** Egy komplex egyenlet két valós egyenletet jelent: $u = v \iff \operatorname{Re} u = \operatorname{Re} v$ és $\operatorname{Im} u = \operatorname{Im} v$. Ha az egyenletben $\overline z$ is szerepel, az nem „komplex-lineáris”, ezért $z = a + bi$ helyettesítéssel érdemes valós rendszerre bontani.
:::

## 6. feladat

Oldjuk meg $\mathbb{C}$-ben: $x = (4 - 3i)\overline{x}$; $x = 2i\operatorname{Im}(x)$; $\operatorname{Im}(x) = x - \overline{x}$.

**Megoldás.**

- $x = (4 - 3i)\overline x$: abszolút értéket véve $|x| = |4 - 3i|\,|\overline x| = 5|x|$, így $|x| = 0$. **Csak $x = 0$.**
- $x = 2i\operatorname{Im}(x)$: $x = a + bi$ esetén $a + bi = 2bi$, így $a = 0$ és $b = 2b$, azaz $b = 0$. **Csak $x = 0$.**
- $\operatorname{Im}(x) = x - \overline x$: $x - \overline x = 2bi$, így $b = 2bi$, azaz $b(1 - 2i) = 0$, tehát $b = 0$. **A megoldások a valós számok: $x \in \mathbb{R}$.**

::: elmelet
**Elméleti háttér — abszolút érték és felbontás.** Ha $z = cw$ alakú egyenletben a két oldal abszolút értékét vesszük, $|z| = |c|\,|w|$; ha $|c| \ne 1$ és $|z| = |w|$, csak a $0$ lehet megoldás. Egyébként az algebrai alakra bontás ($x = a + bi$, $\overline x = a - bi$, $x - \overline x = 2bi$) valós egyenletrendszert ad.
:::

## 7. feladat

Tegyük föl, hogy $(x + iy)^k = 12 - 5i$ (itt $x, y \in \mathbb{R}$). Mennyi lesz ekkor $(x^2 + y^2)^k$?

**Megoldás.**

Az abszolút érték multiplikatív:
$$(x^2 + y^2)^k = |x + iy|^{2k} = \left|(x + iy)^k\right|^2 = |12 - 5i|^2 = 144 + 25 = \mathbf{169}.$$

::: elmelet
**Elméleti háttér — az abszolút érték multiplikativitása.** $|z^k| = |z|^k$ és $|x + iy|^2 = x^2 + y^2$. Így egy hatvány abszolút értéke meghatározza az alap abszolút értékét, anélkül hogy a hatványgyököt ki kellene számolni.
:::

## 8. feladat

Oldjuk meg a következő egyenletrendszert a komplex számok halmazán, ahol $z$ és $w$ is komplex számok:
$$\begin{aligned} (1 + i)z - w &= -1 + 5i \\ 2z + (1 - i)w &= 6 + 2i \end{aligned}$$

**Megoldás.**

Az első egyenletből $w = (1 + i)z + 1 - 5i$. Ezt a másodikba helyettesítve, $(1 - i)(1 + i) = 2$ és $(1 - i)(1 - 5i) = -4 - 6i$ felhasználásával:
$$2z + 2z - 4 - 6i = 6 + 2i \iff 4z = 10 + 8i \iff z = \frac52 + 2i.$$
Ebből $w = (1 + i)\left(\frac52 + 2i\right) + 1 - 5i = \left(\frac12 + \frac92 i\right) + 1 - 5i = \frac32 - \frac12 i$.

**Megoldás: $z = \frac52 + 2i$, $w = \frac32 - \frac12 i$.** (Ellenőrzés: $(1 + i)z - w = -1 + 5i$, $2z + (1 - i)w = (5 + 4i) + (1 - 2i) = 6 + 2i$.)

::: elmelet
**Elméleti háttér — lineáris egyenletrendszer $\mathbb C$ felett.** A Gauss-elimináció (és a behelyettesítéses módszer) bármely test felett ugyanúgy működik, így $\mathbb C$ felett is; csak a számolás komplex számokkal történik. Hasznos: $(1 - i)(1 + i) = 2$ (konjugált párok szorzata valós).
:::

## 9. feladat

Mutassuk meg, hogy ha az $m$ és $n$ egész számok előállnak két négyzetszám összegeként, akkor $mn$ is előáll így.

**Megoldás.**

Ha $m = a^2 + b^2 = |a + bi|^2$ és $n = c^2 + d^2 = |c + di|^2$, akkor az abszolút érték multiplikativitása miatt
$$mn = |(a + bi)(c + di)|^2 = |(ac - bd) + (ad + bc)i|^2 = (ac - bd)^2 + (ad + bc)^2,$$
ami két egész szám négyzetének összege. $\blacksquare$

::: elmelet
**Elméleti háttér — Brahmagupta–Fibonacci-azonosság.** A $|zw|^2 = |z|^2|w|^2$ multiplikativitás egész komponensű komplex számokra (Gauss-egészekre) azt mondja, hogy két négyzetösszeg szorzata is négyzetösszeg: $(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2$. A komplex számok itt egy egész számelméleti azonosság „gépezetét” adják.
:::

## 10. feladat

Oldjuk meg az alábbi egyenleteket: $x^2 + 9 = 0$, $x^2 = -8$, $x^2 - 4x + 13 = 0$, $x^2 - 4ix - 5 = 0$. Írjuk is föl a megfelelő polinomokat gyöktényezős alakban $\mathbb{C}$ fölött.

**Megoldás.**

- $x^2 + 9 = 0$: $x = \pm 3i$; $\;x^2 + 9 = (x - 3i)(x + 3i)$.
- $x^2 = -8$: $x = \pm 2\sqrt2\,i$; $\;x^2 + 8 = (x - 2\sqrt2\,i)(x + 2\sqrt2\,i)$.
- $x^2 - 4x + 13 = 0$: $D = 16 - 52 = -36$, $x = \frac{4 \pm 6i}{2} = 2 \pm 3i$; $\;x^2 - 4x + 13 = (x - 2 - 3i)(x - 2 + 3i)$.
- $x^2 - 4ix - 5 = 0$: $D = (4i)^2 + 20 = 4$, $x = \frac{4i \pm 2}{2} = \pm 1 + 2i$; $\;x^2 - 4ix - 5 = (x - 1 - 2i)(x + 1 - 2i)$.

::: elmelet
**Elméleti háttér — másodfokú egyenlet $\mathbb C$-ben.** $ax^2 + bx + c = 0$ megoldása $x = \frac{-b \pm \sqrt D}{2a}$, ahol $\sqrt D$ a $D$ bármelyik komplex négyzetgyöke (a $\pm$ a másikat is lefedi). $\mathbb C$ felett minden polinom gyöktényezőkre bomlik (az algebra alaptétele): $ax^2 + bx + c = a(x - x_1)(x - x_2)$.
:::

## 11. feladat

Határozzuk meg azokat a $c + di$ számokat, melyek négyzete $5 + 12i$. Oldjuk meg az $x^2 + (2i - 3)x + (5 - i) = 0$ egyenletet.

**Megoldás.**

$(c + di)^2 = (c^2 - d^2) + 2cd\,i = 5 + 12i$, továbbá az abszolút értékekből $c^2 + d^2 = |5 + 12i| = 13$. Így $c^2 = 9$, $d^2 = 4$, és $cd = 6 > 0$: **$c + di = \pm(3 + 2i)$.**

Az $x^2 + (2i - 3)x + (5 - i) = 0$ egyenlet diszkriminánsa
$$D = (2i - 3)^2 - 4(5 - i) = (5 - 12i) - 20 + 4i = -15 - 8i.$$
Ennek négyzetgyöke (ugyanígy: $c^2 - d^2 = -15$, $c^2 + d^2 = 17$, $cd = -4$): $\pm(1 - 4i)$. Így
$$x = \frac{3 - 2i \pm (1 - 4i)}{2}, \qquad x_1 = 2 - 3i, \quad x_2 = 1 + i.$$
(Ellenőrzés Viète-tel: $x_1 + x_2 = 3 - 2i$, $x_1x_2 = 2 + 2i - 3i + 3 = 5 - i$.)

::: elmelet
**Elméleti háttér — komplex négyzetgyök algebrai alakban.** $(c + di)^2 = A + Bi$ esetén $c^2 - d^2 = A$, $2cd = B$, és az abszolút értékből $c^2 + d^2 = |A + Bi|$. A három egyenletből $c^2$ és $d^2$ kijön, az előjeleket a $2cd = B$ feltétel köti össze. Komplex együtthatós másodfokú egyenletnél a diszkrimináns négyzetgyökét így számoljuk, és a megoldóképlet változatlanul érvényes. Ellenőrzés: Viète-formulák.
:::

## 12. feladat

Hozzuk trigonometrikus alakra a következő komplex számokat: $\sqrt{3} + i$, $-2 + 2i$, $-1 - \sqrt{3}i$, $-5i$, $-1 + i$, $\sqrt{3} - 3i$, $-\sin(20^\circ) + i\cos(20^\circ)$, $-\cos\beta + i\sin\beta$, $1 + \cos\alpha + i\sin\alpha$ és $\dfrac{1 - i\operatorname{tg}\beta}{1 + i\operatorname{tg}\beta}$.

**Megoldás.**

$z = r(\cos\varphi + i\sin\varphi)$ alakban (szögek fokban):

- $\sqrt3 + i = 2(\cos 30^\circ + i\sin 30^\circ)$.
- $-2 + 2i = 2\sqrt2(\cos 135^\circ + i\sin 135^\circ)$.
- $-1 - \sqrt3\,i = 2(\cos 240^\circ + i\sin 240^\circ)$.
- $-5i = 5(\cos 270^\circ + i\sin 270^\circ)$.
- $-1 + i = \sqrt2(\cos 135^\circ + i\sin 135^\circ)$.
- $\sqrt3 - 3i = 2\sqrt3(\cos 300^\circ + i\sin 300^\circ)$ (mert $r = \sqrt{12}$, $\cos\varphi = \frac12$, $\sin\varphi = -\frac{\sqrt3}{2}$).
- $-\sin 20^\circ + i\cos 20^\circ = \cos 110^\circ + i\sin 110^\circ$.
- $-\cos\beta + i\sin\beta = \cos(180^\circ - \beta) + i\sin(180^\circ - \beta)$.
- $1 + \cos\alpha + i\sin\alpha$:
$$1 + \cos\alpha + i\sin\alpha = 2\cos^2\frac\alpha2 + 2i\sin\frac\alpha2\cos\frac\alpha2 = 2\cos\frac\alpha2\left(\cos\frac\alpha2 + i\sin\frac\alpha2\right).$$
  Ez trigonometrikus alak, ha $\cos\frac\alpha2 > 0$; ha $\cos\frac\alpha2 < 0$, akkor
$$-2\cos\frac\alpha2\left(\cos\left(\frac\alpha2 + 180^\circ\right) + i\sin\left(\frac\alpha2 + 180^\circ\right)\right);$$
  ha $\cos\frac\alpha2 = 0$, a szám $0$.
- $\dfrac{1 - i\operatorname{tg}\beta}{1 + i\operatorname{tg}\beta}$:
$$\frac{1 - i\operatorname{tg}\beta}{1 + i\operatorname{tg}\beta} = \frac{\cos\beta - i\sin\beta}{\cos\beta + i\sin\beta} = \cos(-2\beta) + i\sin(-2\beta)$$
  ($\cos\beta \neq 0$; a számlálót és a nevezőt $\cos\beta$-val bővítettük, majd a szögek kivonódnak).

::: elmelet
**Elméleti háttér — trigonometrikus alak.** $z = r(\cos\varphi + i\sin\varphi)$, ahol $r = |z| \ge 0$, $\varphi$ az argumentum ($2\pi$ többszöröséig egyértelmű). Fontos, hogy $r$ **nemnegatív** legyen: ha egy átalakításból negatív szorzó jön ki, $\varphi$-t $180^\circ$-kal eltoljuk. Trigonometrikus azonosságokkal (pótszög, félszögképletek: $1 + \cos\alpha = 2\cos^2\frac\alpha2$) sok kifejezés közvetlenül ilyen alakra hozható.
:::

## 13. feladat

Legyen $u = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ és $v = 3\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$. Számítsuk ki az $u \cdot v$ és az $\frac{u}{v}$ kifejezések értékét! A végeredményt trigonometrikus alakban adjuk meg.

**Megoldás.**

Trigonometrikus alakban szorzáskor az abszolút értékek szorzódnak, a szögek összeadódnak:
$$u \cdot v = 6\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right), \qquad \frac uv = \frac23\left(\cos\left(-\frac{\pi}{12}\right) + i\sin\left(-\frac{\pi}{12}\right)\right) = \frac23\left(\cos\frac{23\pi}{12} + i\sin\frac{23\pi}{12}\right).$$

::: elmelet
**Elméleti háttér — szorzás és osztás trigonometrikus alakban.** $r_1(\cos\varphi_1 + i\sin\varphi_1)\cdot r_2(\cos\varphi_2 + i\sin\varphi_2) = r_1r_2(\cos(\varphi_1 + \varphi_2) + i\sin(\varphi_1 + \varphi_2))$ — az abszolút értékek szorzódnak, a szögek összeadódnak (az addíciós tételek miatt); osztásnál osztódnak, illetve kivonódnak. Geometriailag: a szorzás **forgatva nyújtás**.
:::

## 14. feladat

Mennyi $-\cos(50^\circ) - i\sin(50^\circ)$ szöge? Ha $z$ szöge $75^\circ$, akkor mennyi $2026/\overline{z}^4$ szöge? Ha $w$ abszolút értéke 1, szöge pedig $45^\circ$, akkor mennyi $w^3/\overline{w}$?

**Megoldás.**

- $-\cos 50^\circ - i\sin 50^\circ = \cos 230^\circ + i\sin 230^\circ$, **a szöge $230^\circ$.**
- $\arg z = 75^\circ$ esetén $\arg\overline z = -75^\circ$, $\arg\overline z^4 = -300^\circ \equiv 60^\circ$, és mivel $2026$ pozitív valós, $\arg\dfrac{2026}{\overline z^4} = -60^\circ \equiv$ **$300^\circ$**.
- $|w| = 1$ esetén $\overline w = \frac1w$, így $\dfrac{w^3}{\overline w} = w^4 = \cos 180^\circ + i\sin 180^\circ = \mathbf{-1}$.

::: elmelet
**Elméleti háttér — argumentum számolási szabályai.** $\arg(zw) = \arg z + \arg w$, $\arg(1/z) = -\arg z$, $\arg\overline z = -\arg z$, $\arg(z^n) = n\arg z$ (mind $360^\circ$ többszöröséig). Pozitív valós szám argumentuma $0$. Egységnyi abszolút értékű számra $\overline w = w^{-1}$.
:::

## 15. feladat

Mondjuk ki, és bizonyítsuk be a Moivre-formulát természetes kitevőkre. A formula, valamint a binomiális tétel felhasználásával fejezzük ki a $\cos(3x)$ és a $\sin(3x)$ függvényeket kizárólag $\cos x$ és $\sin x$ hatványainak segítségével.

**Megoldás.**

**Moivre-formula:** $n \in \mathbb{N}$-re
$$(\cos x + i\sin x)^n = \cos(nx) + i\sin(nx).$$
*Bizonyítás* indukcióval: $n = 0, 1$ triviális. A lépés az addíciós tételekkel:
$$(\cos nx + i\sin nx)(\cos x + i\sin x) = (\cos nx\cos x - \sin nx\sin x) + i(\sin nx\cos x + \cos nx\sin x) = \cos(n+1)x + i\sin(n+1)x.$$
(Általában $z = r(\cos\varphi + i\sin\varphi)$ esetén $z^n = r^n(\cos n\varphi + i\sin n\varphi)$.)

**Alkalmazás:** $c = \cos x$, $s = \sin x$ jelöléssel a binomiális tétel szerint
$$\cos 3x + i\sin 3x = (c + is)^3 = c^3 + 3c^2(is) + 3c(is)^2 + (is)^3 = (c^3 - 3cs^2) + i(3c^2s - s^3).$$
A valós és képzetes részeket összevetve:
$$\cos 3x = \cos^3 x - 3\cos x\sin^2 x = 4\cos^3x - 3\cos x,$$
$$\sin 3x = 3\cos^2 x\sin x - \sin^3 x = 3\sin x - 4\sin^3 x.$$

::: elmelet
**Elméleti háttér — Moivre-formula és többszörös szögek.** $(\cos x + i\sin x)^n = \cos nx + i\sin nx$, indukcióval az addíciós tételekből. A bal oldalt a **binomiális tétellel** kifejtve, és a valós/képzetes részeket összevetve $\cos nx$ és $\sin nx$ $\cos x$ és $\sin x$ polinomjaként adódik (Csebisev-polinomok); $\sin^2 + \cos^2 = 1$-gyel egyetlen függvényre is átírható.
:::

## 16. feladat

Mennyi az értéke a $(\sin(\pi/12) + i\cos(\pi/12))^{12}$ és a $(1 + \cos(\pi/5) + i\sin(\pi/5))^5$ kifejezéseknek?

**Megoldás.**

**Első:** $\sin\frac{\pi}{12} + i\cos\frac{\pi}{12} = \cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}$ (pótszögek). A Moivre-formulával
$$\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)^{12} = \cos 5\pi + i\sin 5\pi = \mathbf{-1}.$$

**Második:** a 12. feladat szerint $1 + \cos\frac\pi5 + i\sin\frac\pi5 = 2\cos\frac{\pi}{10}\left(\cos\frac{\pi}{10} + i\sin\frac{\pi}{10}\right)$, így
$$\left(1 + \cos\frac\pi5 + i\sin\frac\pi5\right)^5 = 32\cos^5\frac{\pi}{10}\left(\cos\frac\pi2 + i\sin\frac\pi2\right) = 32\cos^5\frac{\pi}{10}\cdot i.$$
Mivel $\cos^2\frac{\pi}{10} = \frac{1 + \cos(\pi/5)}{2} = \frac{5 + \sqrt5}{8}$, az érték
$$32\left(\frac{5 + \sqrt5}{8}\right)^2\sqrt{\frac{5 + \sqrt5}{8}}\; i = (15 + 5\sqrt5)\sqrt{\frac{5 + \sqrt5}{8}}\; i \approx 24{,}90\, i.$$

::: elmelet
**Elméleti háttér — hatványozás trigonometrikus alakra hozással.** Először trigonometrikus alakra hozzuk az alapot (pótszögekkel, illetve $1 + \cos\alpha + i\sin\alpha = 2\cos\frac\alpha2(\cos\frac\alpha2 + i\sin\frac\alpha2)$), aztán Moivre-formula: $z^n = r^n(\cos n\varphi + i\sin n\varphi)$. A pontos érték a félszögképletből ($\cos^2\frac\alpha2 = \frac{1 + \cos\alpha}{2}$) adódik.
:::

## 17. feladat

A Moivre-képlet felhasználásával számítsuk ki az $(1 - i)^{12}$ kifejezés értékét! A számolást trigonometrikus alakban végezzük el, de a végeredményt algebrai alakban adjuk meg.

**Megoldás.**

$1 - i = \sqrt2\left(\cos\left(-\frac\pi4\right) + i\sin\left(-\frac\pi4\right)\right)$, így
$$(1 - i)^{12} = (\sqrt2)^{12}\left(\cos(-3\pi) + i\sin(-3\pi)\right) = 64 \cdot (-1) = \mathbf{-64}.$$

::: elmelet
**Elméleti háttér — Moivre-formula egész kitevőre.** $z = r(\cos\varphi + i\sin\varphi) \Rightarrow z^n = r^n(\cos n\varphi + i\sin n\varphi)$. Nagy kitevőnél a szög $n\varphi$-t $2\pi$ többszöröseivel csökkentjük, és a végén visszaírjuk algebrai alakra.
:::

## 18. feladat

Oldjuk meg az $x^4 = 5$ és az $x^3 = -27$ egyenleteket a komplex számok között. Adjuk meg az $x^6 = -1 + i\sqrt{3}$ és az $x^n = i$ egyenletek összes megoldását is.

**Megoldás.**

$z = r(\cos\varphi + i\sin\varphi)$ $n$-edik gyökei:
$$\sqrt[n]{r}\left(\cos\frac{\varphi + 2k\pi}{n} + i\sin\frac{\varphi + 2k\pi}{n}\right), \qquad k = 0, 1, \dots, n - 1.$$

- $x^4 = 5$: $x \in \{\sqrt[4]5,\ \sqrt[4]5\,i,\ -\sqrt[4]5,\ -\sqrt[4]5\,i\}$.
- $x^3 = -27 = 27(\cos 180^\circ + i\sin 180^\circ)$:
$$x = 3\left(\cos(60^\circ + k \cdot 120^\circ) + i\sin(60^\circ + k\cdot 120^\circ)\right),$$
  azaz
$$x \in \left\{\frac32 + \frac{3\sqrt3}{2}i,\ -3,\ \frac32 - \frac{3\sqrt3}{2}i\right\}.$$
- $x^6 = -1 + i\sqrt3 = 2(\cos 120^\circ + i\sin 120^\circ)$:
$$x = \sqrt[6]2\left(\cos(20^\circ + k \cdot 60^\circ) + i\sin(20^\circ + k\cdot 60^\circ)\right), \qquad k = 0, \dots, 5;$$
  a szögek $20^\circ, 80^\circ, 140^\circ, 200^\circ, 260^\circ, 320^\circ$.
- $x^n = i = \cos\frac\pi2 + i\sin\frac\pi2$:
$$x_k = \cos\frac{(4k + 1)\pi}{2n} + i\sin\frac{(4k + 1)\pi}{2n}, \qquad k = 0, 1, \dots, n - 1$$
  (a szög $\frac{\pi/2 + 2k\pi}{n}$).

::: elmelet
**Elméleti háttér — $n$-edik gyökvonás $\mathbb C$-ben.** Egy nem nulla komplex számnak pontosan $n$ darab $n$-edik gyöke van: $\sqrt[n]r\left(\cos\frac{\varphi + 2k\pi}{n} + i\sin\frac{\varphi + 2k\pi}{n}\right)$, $k = 0, \dots, n-1$. Ezek egy origó középpontú szabályos $n$-szög csúcsai. A $2k\pi$ tag azért kell, mert a szög csak $2\pi$ többszöröséig meghatározott, és $n$-nel osztva ezek különböző szögeket adnak.
:::

## 19. feladat

Határozzuk meg a $z = -8 + 8\sqrt{3}i$ komplex szám összes harmadik gyökét! A gyököket trigonometrikus alakban adjuk meg.

**Megoldás.**

$|z| = \sqrt{64 + 192} = 16$, $\cos\varphi = -\frac12$, $\sin\varphi = \frac{\sqrt3}{2}$, így $\varphi = 120^\circ$: $z = 16(\cos 120^\circ + i\sin 120^\circ)$. A harmadik gyökök ($\sqrt[3]{16} = 2\sqrt[3]2$):
$$w_k = 2\sqrt[3]2\left(\cos(40^\circ + k \cdot 120^\circ) + i\sin(40^\circ + k\cdot 120^\circ)\right), \quad k = 0, 1, 2,$$
azaz a szögek $40^\circ$, $160^\circ$, $280^\circ$.

::: elmelet
**Elméleti háttér — gyökök trigonometrikus alakban.** Előbb trigonometrikus alakra hozzuk a számot ($r = |z|$, $\varphi$ a $\cos\varphi = \frac ar$, $\sin\varphi = \frac br$ egyenletekből — mindkettőt figyelembe véve, hogy a helyes síknegyedet kapjuk), majd a gyökvonás képletét alkalmazzuk: az abszolút érték valós $n$-edik gyöke, a szögek $\frac{\varphi + 2k\pi}{n}$.
:::

## 20. feladat

Legyen $k$ egy pozitív egész szám, és $\varepsilon = \cos(\frac{2\pi i}{k}) + \sin(\frac{2\pi i}{k})$. Mutassuk meg, hogy egy tetszőleges $n$ egész szám esetén az $S = \sum_{j=0}^{k-1} \varepsilon^{jn}$ összeg értéke $k$, ha $k \mid n$, és $0$, ha $k \nmid n$.

**Megoldás.**

(A lapon szereplő képletben elírás van; a szándékolt definíció $\varepsilon = \cos\frac{2\pi}{k} + i\sin\frac{2\pi}{k}$, a primitív $k$-adik egységgyök.)

A Moivre-formula szerint $\varepsilon^n = \cos\frac{2\pi n}{k} + i\sin\frac{2\pi n}{k}$, és $\varepsilon^n = 1 \iff k \mid n$.

- Ha $k \mid n$: minden tag $\varepsilon^{jn} = (\varepsilon^n)^j = 1$, így $S = k$.
- Ha $k \nmid n$: $q = \varepsilon^n \neq 1$, de $q^k = (\varepsilon^k)^n = 1$. A mértani összeg képlete szerint
$$S = \sum_{j=0}^{k-1} q^j = \frac{q^k - 1}{q - 1} = 0. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — egységgyökök összege.** $\varepsilon = \cos\frac{2\pi}{k} + i\sin\frac{2\pi}{k}$ **primitív** $k$-adik egységgyök: $\varepsilon^n = 1 \iff k \mid n$. Az $S$ összeg egy mértani sor $q = \varepsilon^n$ hányadossal; ha $q \ne 1$, akkor $q^k = 1$ miatt a $\frac{q^k - 1}{q - 1}$ képlet $0$-t ad. Ez a **diszkrét Fourier-transzformáció** és a „gyökszűrő” technika alapja (pl. minden $k$-adik binomiális együttható összegének kiszámítása).
:::

## 21. feladat

A komplex számok trigonometrikus alakja és a binomiális tétel felhasználásával hozzuk zárt alakra (vagyis szumma nélküli kifejezésre) az alábbi két összeget:
$$S_n = \sum_{k=0}^{n} \binom{n}{k} \cos(kx), \quad \text{illetve} \quad T_n = \sum_{k=0}^{n} \binom{n}{k} \sin(kx).$$

**Megoldás.**

Legyen $w = \cos x + i\sin x$. A Moivre-formula szerint $w^k = \cos kx + i\sin kx$, így a binomiális tétellel
$$S_n + iT_n = \sum_{k=0}^n\binom nk w^k = (1 + w)^n.$$
Mivel $1 + w = 1 + \cos x + i\sin x = 2\cos\frac x2\left(\cos\frac x2 + i\sin\frac x2\right)$ (ld. 12. feladat), ezért
$$(1 + w)^n = 2^n\cos^n\frac x2\left(\cos\frac{nx}{2} + i\sin\frac{nx}{2}\right).$$
($S_n$ és $T_n$ valós, így a valós és képzetes részek összevetésével:)
$$S_n = 2^n\cos^n\frac x2\,\cos\frac{nx}{2}, \qquad T_n = 2^n\cos^n\frac x2\,\sin\frac{nx}{2}.$$
(Ez az azonosság minden $x$-re érvényes, $\cos\frac x2$ előjelétől függetlenül.)

::: elmelet
**Elméleti háttér — valós trigonometrikus összegek komplex úton.** Egy $\sum c_k\cos kx$ összeget egy komplex összeg valós részeként írunk fel ($\cos kx = \operatorname{Re} e^{ikx}$, Moivre szerint $w^k$), a komplex összeget zárt alakra hozzuk (itt binomiális tétellel $(1 + w)^n$), majd visszatérünk a valós és képzetes részekre. A $\sin$-os összeg ugyanannak a komplex kifejezésnek a képzetes része — egy számolás mindkettőt megadja.
:::

## 22. feladat

Rajzoljuk le a komplex síkon a következő halmazokat: $\{z : \operatorname{Im}(z - 2 + i) \ge 1\}$, $\{z : \operatorname{Re}(z - 2i) \le \operatorname{Im}(z + 1)\}$, $\{z : |z + 2 - 3i| < 2\}$, $\{z : |z - 1 - i| = |z + 3 + i|\}$, $\{z : z - \overline{z} = 4i\}$, $\{z : z\overline{z} - 2\operatorname{Re}(z) = 0\}$, $\{z : 1/z = 2\overline{z}\}$, $\{z \in \mathbb{C} : \operatorname{Im}((z - i)/(z + i)) = 0\}$.

**Megoldás.**

Legyen $z = x + yi$.

1. $\operatorname{Im}(z - 2 + i) = y + 1 \ge 1 \iff y \ge 0$: **a zárt felső félsík.**
2. $\operatorname{Re}(z - 2i) = x$, $\operatorname{Im}(z + 1) = y$: $x \le y$, **az $y = x$ egyenes és a felette lévő zárt félsík.**
3. $|z - (-2 + 3i)| < 2$: **nyílt körlap**, középpont $-2 + 3i$, sugár $2$.
4. $|z - (1 + i)| = |z - (-3 - i)|$: az $1 + i$ és $-3 - i$ pontokat összekötő szakasz **felezőmerőlegese**. Négyzetre emelve: $(x - 1)^2 + (y - 1)^2 = (x + 3)^2 + (y + 1)^2 \iff y = -2x - 2$.
5. $z - \overline z = 2yi = 4i \iff y = 2$: **vízszintes egyenes.**
6. $z\overline z - 2\operatorname{Re} z = x^2 + y^2 - 2x = 0 \iff (x - 1)^2 + y^2 = 1$: **kör**, középpont $1$, sugár $1$.
7. $\frac1z = 2\overline z \iff 2z\overline z = 1 \iff |z| = \frac{1}{\sqrt2}$ ($z \neq 0$): **origó középpontú, $\frac{1}{\sqrt2}$ sugarú kör.**
8. $z \neq -i$ esetén
$$\frac{z - i}{z + i} = \frac{(z - i)(\overline z - i)}{|z + i|^2} = \frac{x^2 + y^2 - 1 - 2xi}{|z + i|^2},$$
ennek képzetes része pontosan akkor $0$, ha $x = 0$: **a képzetes tengely, a $-i$ pont kivételével.**

::: elmelet
**Elméleti háttér — komplex síkbeli halmazok.** $|z - a|$ a $z$ és $a$ pontok **távolsága**; így $|z - a| < r$ nyílt körlap, $|z - a| = |z - b|$ felezőmerőleges. $\operatorname{Re}$, $\operatorname{Im}$ feltételek egyenesek, félsíkok. Bonyolultabb feltételeknél $z = x + yi$ helyettesítéssel valós egyenletet (egyenlőtlenséget) kapunk, amit a koordinátageometriából ismerünk fel (kör, egyenes). A hányados képzetes részéhez a nevező konjugáltjával bővítünk.
:::

## 23. feladat

A sík mely geometriai transzformációinak felelnek meg a komplex számok halmazának alábbi leképezései: $z \mapsto -2z + 1 - i$, $z \mapsto (1 - i\sqrt{3})z$, $z \mapsto 1/\overline{z}$.

**Megoldás.**

- $z \mapsto -2z + 1 - i$: középpontos hasonlóság $-2$ aránnyal (azaz $180^\circ$-os forgatás és kétszeres nagyítás), majd eltolás az $(1, -1)$ vektorral. Fixpontja $z = -2z + 1 - i$, azaz $z_0 = \frac{1 - i}{3}$; a leképezés tehát **$z_0$ középpontú, $-2$ arányú középpontos hasonlóság**: $z - z_0 \mapsto -2(z - z_0)$.
- $z \mapsto (1 - i\sqrt3)z$: mivel $1 - i\sqrt3 = 2(\cos(-60^\circ) + i\sin(-60^\circ))$, ez **origó körüli $-60^\circ$-os (óramutató járásával egyező) forgatás és kétszeres nagyítás** (forgatva nyújtás).
- $z \mapsto \frac{1}{\overline z} = \frac{z}{|z|^2}$ ($z \neq 0$): a kép ugyanazon az origóból induló félegyenesen van, $\frac{1}{|z|}$ távolságra: **inverzió az egységkörre.**

::: elmelet
**Elméleti háttér — komplex leképezések geometriai jelentése.** $z \mapsto az + b$ ($a \ne 0$) **hasonlósági transzformáció**: $|a|$ arányú nyújtás, $\arg a$ szögű forgatás és eltolás; ha $a \ne 1$, van fixpontja, és körülötte forgatva nyújtás. $z \mapsto \overline z$ tükrözés a valós tengelyre. $z \mapsto \frac{1}{\overline z} = \frac{z}{|z|^2}$ az egységkörre vonatkozó **inverzió**: a pontot a saját félegyenesén $\frac{1}{|z|}$ távolságra viszi.
:::

## 24. feladat

Igazoljuk, hogy egy paralelogramma oldalai hosszának négyzetösszege ugyanaz, mint az átlói hosszának négyzetösszege, és fogalmazzuk meg a megfelelő komplex azonosságot.

**Megoldás.**

Legyen a paralelogramma négy csúcsa $0$, $u$, $v$, $u + v$ (komplex számok). Az oldalak hossza $|u|$ és $|v|$ (mindkettő kétszer), az átlóké $|u + v|$ és $|u - v|$. A megfelelő komplex azonosság:
$$|u + v|^2 + |u - v|^2 = 2|u|^2 + 2|v|^2.$$
*Bizonyítás:* $|w|^2 = w\overline w$ felhasználásával
$$|u \pm v|^2 = (u \pm v)(\overline u \pm \overline v) = |u|^2 + |v|^2 \pm (u\overline v + \overline u v),$$
és a két egyenlőséget összeadva a vegyes tagok kiesnek. $\blacksquare$

::: elmelet
**Elméleti háttér — $|w|^2 = w\overline w$ és a paralelogramma-szabály.** A hossznégyzetek $w\overline w$ alakban algebrai kifejezésekként kezelhetők: $|u \pm v|^2 = |u|^2 + |v|^2 \pm 2\operatorname{Re}(u\overline v)$, és összeadva a vegyes tag kiesik. A komplex számok vektorként kezelik a sík pontjait, így geometriai tételek algebrai azonosságokká válnak.
:::

# Algebra és számelmélet – 6. feladatsor – megoldások

## 1. feladat

Igazoljuk a kongruencia alábbi elemi tulajdonságait:

(1) $a \equiv b \pmod m$, akkor $b \equiv a \pmod m$

(2) $a \equiv b \pmod m$ és $b \equiv c \pmod m$, akkor $a \equiv c \pmod m$

(3) $a \equiv a' \pmod m$ és $b \equiv b' \pmod m$, akkor $a + a' \equiv b + b' \pmod m$, $ab \equiv a'b' \pmod m$

(4) $x, y \in \mathbb{Z}$, $a \equiv a' \pmod m$ és $b \equiv b' \pmod m$, akkor $xa + yb \equiv xa' + yb' \pmod m$.

**Megoldás.**

Definíció szerint $a \equiv b \pmod m \iff m \mid a - b$.

(1) Ha $m \mid a - b$, akkor $m \mid -(a - b) = b - a$, azaz $b \equiv a$.

(2) Ha $m \mid a - b$ és $m \mid b - c$, akkor $m \mid (a - b) + (b - c) = a - c$, azaz $a \equiv c$.

(3) A lapon szereplő $a + a' \equiv b + b'$ elírás; a helyes állítás $a + b \equiv a' + b'$. (Az elírt alak nem igaz: $a = a' = 0$, $b = b' = 1$, $m = 3$ esetén $0 \not\equiv 2$.)

- Összeg: $(a + b) - (a' + b') = (a - a') + (b - b')$, és mindkét tag osztható $m$-mel.
- Szorzat: $ab - a'b' = a(b - b') + b'(a - a')$, és mindkét tag osztható $m$-mel.

(4) $(xa + yb) - (xa' + yb') = x(a - a') + y(b - b')$ osztható $m$-mel. $\blacksquare$

::: elmelet
**Elméleti háttér — a kongruencia ekvivalenciareláció és kompatibilis a műveletekkel.** $a \equiv b \pmod m \iff m \mid a - b$. Reflexív, szimmetrikus, tranzitív, és **összeadással, szorzással felcserélhető** — ezért a maradékosztályokkal számolhatunk ($\mathbb Z_m$ gyűrű). A bizonyítások mind arra épülnek, hogy $m$ többszöröseinek összege és egész számszorosa is $m$ többszöröse; a szorzatnál a „hozzáadunk és elveszünk” fogás: $ab - a'b' = a(b - b') + b'(a - a')$.
:::

## 2. feladat

Adjunk meg egy-egy teljes maradékrendszert mod 7, amely (1) csupa páratlan számból, (2) csupa negatív számból áll, illetve (3) csupa prímszámból áll.

**Megoldás.**

Teljes maradékrendszer mod 7: 7 szám, amelyek páronként különböző maradékot adnak (minden maradék $0, \dots, 6$ pontosan egyszer).

1. **Csupa páratlan:** $1, 3, 5, 7, 9, 11, 13$; maradékaik $1, 3, 5, 0, 2, 4, 6$.
2. **Csupa negatív:** $-1, -2, -3, -4, -5, -6, -7$; maradékaik $6, 5, 4, 3, 2, 1, 0$.
3. **Csupa prím:** $7, 29, 2, 3, 11, 5, 13$; maradékaik rendre $0, 1, 2, 3, 4, 5, 6$.

::: elmelet
**Elméleti háttér — teljes maradékrendszer.** $m$ darab egész, amelyek páronként inkongruensek modulo $m$ (így minden maradékosztályból pontosan egyet tartalmaznak). Bármely osztályból tetszőleges reprezentáns választható; a feladat a reprezentánsok ügyes megválasztása (páratlan: $+7$ eltolással, negatív: $-7$-tel, prím: **Dirichlet-tétel** szerint minden $(a, 7) = 1$ osztályban van prím, a $0$ osztályban a $7$).
:::

## 3. feladat

Redukált maradékrendszert alkot-e a $\{7, 19, 31, 43, 55, 67, 79, 91\}$ halmaz mod 30?

**Megoldás.**

**Nem.** A redukált maradékrendszer elemei relatív prímek a modulushoz. A $\varphi(30) = 8$ elemszám stimmel, de $55 = 5 \cdot 11$ és $(55, 30) = 5 \neq 1$.

(Ráadásul a maradékok sem különbözőek: mod 30 a halmaz $7, 19, 1, 13, 25, 7, 19, 1$, hiszen az elemek $12$-esével nőnek.)

::: elmelet
**Elméleti háttér — redukált maradékrendszer.** $\varphi(m)$ darab, $m$-hez relatív prím, páronként inkongruens egész. Két feltétel: (1) minden elem relatív prím $m$-hez, (2) nincs két kongruens elem. Egyetlen sérülő feltétel elég a cáfolathoz. (Ha egy számtani sorozat különbsége nem relatív prím a modulushoz, a maradékok ismétlődnek.)
:::

## 4. feladat

Határozzuk meg a $7^{2026}$ szám utolsó két számjegyét.

**Megoldás.**

Az utolsó két számjegy a mod 100 maradék. $7^2 = 49$ és $7^4 = 2401 \equiv 1 \pmod{100}$. Mivel $2026 = 4 \cdot 506 + 2$:
$$7^{2026} = (7^4)^{506} \cdot 7^2 \equiv 1 \cdot 49 \pmod{100}.$$
**Az utolsó két számjegy: 49.**

::: elmelet
**Elméleti háttér — utolsó két jegy és a rend.** Az utolsó két jegy a $100$-as maradék. Ha egy kis kitevőre $a^k \equiv 1 \pmod{100}$ (itt $k = 4$, a $7$ **rendje**), akkor a kitevőt elég $k$-val osztva venni. Általános korlát: az Euler–Fermat-tétel szerint $k \mid \varphi(100) = 40$.
:::

## 5. feladat (házi feladat)

Igazoljuk, hogy ha $m$ prím, akkor a kongruenciákból négyzetgyököt vonhatunk: ha $a^2 \equiv b^2 \pmod m$, akkor $a \equiv b$ vagy $a \equiv -b \pmod m$. Igaz-e ez minden összetett $m$ modulusra?

**Megoldás.**

**$m$ prím.** $a^2 \equiv b^2 \pmod m \iff m \mid a^2 - b^2 = (a - b)(a + b)$. Prím szorzatot csak úgy oszthat, ha valamelyik tényezőt osztja. Tehát $m \mid a - b$ vagy $m \mid a + b$, azaz $a \equiv b$ vagy $a \equiv -b$. $\blacksquare$

**Összetett modulusra nem igaz minden esetben.** Ellenpéldák:

- $m = 4$: $0^2 \equiv 2^2 \pmod 4$, de $0 \not\equiv \pm 2 \pmod 4$.
- $m = 15$: $1^2 \equiv 4^2 = 16 \pmod{15}$, de $1 \not\equiv \pm 4 \pmod{15}$.

Van viszont olyan összetett modulus, amelyre igaz, például $m = 6$. Pontosan a $m = 2p$ ($p$ páratlan prím) alakú összetett számok ilyenek:

- Ha $p^2 \mid m$ valamely $p$ prímre, akkor $a = 0$, $b = m/p$ ellenpélda: $m \mid b^2$, de $b \not\equiv 0$.
- Egyébként $m$ négyzetmentes. Ha két különböző páratlan prímosztója van, $p$ és $q$, akkor $(m/q, q) = 1$. A kínai maradéktétel szerint van olyan $b$, hogy $b \equiv 1 \pmod{m/q}$ és $b \equiv -1 \pmod q$. Ekkor $b^2 \equiv 1 \pmod m$, de $b \not\equiv 1$ (mod $q$ nem) és $b \not\equiv -1$ (mod $p$ nem). Tehát $a = 1$ és ez a $b$ ellenpélda.
- $m = 2p$-re: mod 2 mindig $b \equiv -b$, mod $p$ pedig $a \equiv \pm b$. Ezért $a \equiv \pm b \pmod{2p}$.

::: elmelet
**Elméleti háttér — prímmodulus: $\mathbb Z_p$ test.** Prím $p$ esetén $p \mid xy \Rightarrow p \mid x$ vagy $p \mid y$ (Euklideszi lemma), ezért $\mathbb Z_p$ nullosztómentes (test). $a^2 - b^2 = (a - b)(a + b)$, így négyzetgyökvonás „$\pm$ erejéig” egyértelmű. Összetett modulusnál nullosztók vannak, és a **kínai maradéktétel** lehetővé teszi, hogy a prímtényezőkre külön-külön különböző előjelet válasszunk — ezért ott több négyzetgyök is lehet.
:::

## 6. feladat

Számítsuk ki az alábbi hatványok maradékait a megadott modulusokra nézve: $12^{1003} \pmod{17}$ és $5^{123} \pmod{18}$.

**Megoldás.**

**$12^{1003} \bmod 17$:** a kis Fermat-tétel szerint $12^{16} \equiv 1 \pmod{17}$, és $1003 = 16 \cdot 62 + 11$, így $12^{1003} \equiv 12^{11}$. Mivel $12 \equiv -5$:
$$(-5)^2 = 25 \equiv 8,\quad (-5)^4 \equiv 64 \equiv -4,\quad (-5)^8 \equiv 16 \equiv -1 \pmod{17},$$
$$12^{11} \equiv (-5)^8 \cdot (-5)^2 \cdot (-5) \equiv (-1) \cdot 8 \cdot (-5) = 40 \equiv 6 \pmod{17}.$$
**A maradék 6.**

**$5^{123} \bmod 18$:** $(5, 18) = 1$ és $\varphi(18) = 6$, így az Euler–Fermat-tétel szerint $5^6 \equiv 1$. Mivel $123 = 6 \cdot 20 + 3$:
$$5^{123} \equiv 5^3 = 125 = 6 \cdot 18 + 17 \equiv 17 \pmod{18}.$$
**A maradék 17.**

::: elmelet
**Elméleti háttér — kis Fermat- és Euler–Fermat-tétel.** Ha $(a, m) = 1$, akkor $a^{\varphi(m)} \equiv 1 \pmod m$ (prím $m = p$-re $a^{p-1} \equiv 1$). Így a kitevő $\varphi(m)$ szerint redukálható: $a^n \equiv a^{n \bmod \varphi(m)}$. A maradék hatványt ismételt négyzetre emeléssel (és negatív reprezentánsok használatával) számoljuk.
:::

## 7. feladat

Bizonyítsuk be, hogy az $n^7 - n$ kifejezés minden $n$ egész szám esetén osztható 42-vel.

**Megoldás.**

$42 = 2 \cdot 3 \cdot 7$, páronként relatív prím tényezőkkel. Elég tehát mindhárommal való oszthatóságot igazolni.

- **7:** a kis Fermat-tétel szerint $n^7 \equiv n \pmod 7$.
- **2 és 3:** $n^7 - n = n(n^6 - 1) = n(n^3 - 1)(n^3 + 1) = (n - 1)n(n + 1)(n^2 + n + 1)(n^2 - n + 1)$. Ebben szerepel három szomszédos egész, $(n - 1)n(n + 1)$ szorzata, ami osztható 2-vel és 3-mal.

Tehát $42 \mid n^7 - n$. $\blacksquare$

::: elmelet
**Elméleti háttér — oszthatóság prímtényezőnként.** $42 = 2 \cdot 3 \cdot 7$ páronként relatív prím tényezőkkel; mindegyikkel külön elég. A kis Fermat-tétel $n^p \equiv n \pmod p$ alakja **minden** egészre igaz (a $p \mid n$ esetben is). Kisebb prímekre szorzattá bontással szomszédos számok szorzatát keressük.
:::

## 8. feladat

Legyen $m$ páros, és $a_1, a_2, \dots, a_m$ illetve $b_1, b_2, \dots, b_m$ egy-egy teljes maradékrendszer mod $m$. Igazoljuk, hogy $a_1 + b_1, a_2 + b_2, \dots, a_m + b_m$ nem teljes maradékrendszer mod $m$.

**Megoldás.**

Mindkét rendszer elemei a $0, 1, \dots, m - 1$ maradékokat adják valamilyen sorrendben. Ezért
$$\sum_{i=1}^m a_i \equiv \sum_{i=1}^m b_i \equiv 0 + 1 + \dots + (m - 1) = \frac{m(m - 1)}{2} \pmod m.$$
Páros $m$-re $\frac{m(m-1)}{2} = \frac m2 (m - 1) = \frac m2 \cdot m - \frac m2 \equiv -\frac m2 \equiv \frac m2 \pmod m$.

Ha $a_i + b_i$ teljes maradékrendszer volna, az összegük $\equiv \frac m2 \pmod m$ lenne. Valójában
$$\sum (a_i + b_i) = \sum a_i + \sum b_i \equiv \frac m2 + \frac m2 = m \equiv 0 \pmod m,$$
és $\frac m2 \not\equiv 0 \pmod m$. Ellentmondás. $\blacksquare$

::: elmelet
**Elméleti háttér — invariáns: a maradékrendszer összege.** Egy teljes maradékrendszer elemeinek összege mindig $0 + 1 + \dots + (m-1) = \frac{m(m-1)}{2}$ modulo $m$, függetlenül a reprezentánsoktól. Páros $m$-re ez $\frac m2 \not\equiv 0$, páratlanra $\equiv 0$. Ha egy feltételezett rendszer összege más maradékot ad, nem lehet teljes maradékrendszer — invariáns-érvelés.
:::

## 9. feladat

Legyen $p$ egy $4k + 3$ alakú prímszám. Igazoljuk, hogy az $x^2 \equiv -1 \pmod p$ kongruenciának nincs megoldása az egész számok körében. (*Segítség.* Kis Fermat-tétel)

**Megoldás.**

Tegyük fel, hogy $x^2 \equiv -1 \pmod p$. Ekkor $p \nmid x$ (különben $0 \equiv -1$ lenne). A kis Fermat-tétel szerint $x^{p - 1} \equiv 1$. Másrészt $p - 1 = 4k + 2$, így
$$x^{p-1} = (x^2)^{2k + 1} \equiv (-1)^{2k + 1} = -1 \pmod p.$$
Tehát $1 \equiv -1 \pmod p$, azaz $p \mid 2$. Ez ellentmondás, mert $p \ge 3$. $\blacksquare$

::: elmelet
**Elméleti háttér — kis Fermat-tétel és rend.** Ha $x^2 \equiv -1 \pmod p$, akkor $x^4 \equiv 1$, tehát $x$ rendje $4$, és a rend osztja $p - 1$-et (kis Fermat). $p = 4k + 3$-ra $4 \nmid p - 1$, ellentmondás. A bizonyítás ugyanezt mondja ki közvetlenül: $x^{p-1} = (x^2)^{(p-1)/2} \equiv (-1)^{\text{páratlan}}$. (Ez a **kvadratikus maradékok** elméletének első lépése: $-1$ pontosan akkor négyzet mod $p$, ha $p \equiv 1 \pmod 4$.)
:::

## 10. feladat

Oldjuk meg az alábbi kongruenciákat: $5x \equiv 8 \pmod{23}$, $17^{41}x \equiv 3 \pmod{100}$, $15x \equiv 7 \pmod{55}$.

**Megoldás.**

**$5x \equiv 8 \pmod{23}$:** $(5, 23) = 1$, és $5 \cdot 14 = 70 = 3 \cdot 23 + 1$, tehát $5^{-1} \equiv 14$. Így $x \equiv 8 \cdot 14 = 112 \equiv 20 \pmod{23}$. **$x \equiv 20 \pmod{23}$.** (Ellenőrzés: $5 \cdot 20 = 100 = 4 \cdot 23 + 8$.)

**$17^{41}x \equiv 3 \pmod{100}$:** $(17, 100) = 1$ és $\varphi(100) = 40$, így $17^{41} \equiv 17$. Az egyenlet $17x \equiv 3 \pmod{100}$. Mivel $17 \cdot 53 = 901 \equiv 1$, kapjuk: $x \equiv 3 \cdot 53 = 159 \equiv 59$. **$x \equiv 59 \pmod{100}$.** (Ellenőrzés: $17 \cdot 59 = 1003$.)

**$15x \equiv 7 \pmod{55}$:** $(15, 55) = 5$, és $5 \nmid 7$. **Nincs megoldás.** ($15x - 55y$ mindig osztható 5-tel.)

::: elmelet
**Elméleti háttér — lineáris kongruencia.** $ax \equiv b \pmod m$ pontosan akkor oldható meg, ha $d = (a, m) \mid b$, és ekkor $d$ megoldás van modulo $m$ (egy modulo $\frac md$). Ha $(a, m) = 1$, egyetlen megoldás van: $x \equiv a^{-1}b$, ahol az inverz a kibővített euklideszi algoritmusból (vagy próbálgatással) jön. Hatványos együtthatót előbb Euler–Fermattal redukálunk.
:::

## 11. feladat

Egy egyetemi rendezvényre 300 forintos és 500 forintos szendvicseket rendeltek, összesen pontosan 7300 forint értékben. Hány darabot vehettek az egyes szendvicsekből, ha mindkét fajtából rendeltek legalább egyet?

**Megoldás.**

Legyen $x$ a 300 Ft-os, $y$ az 500 Ft-os szendvicsek száma, $x, y \ge 1$:
$$300x + 500y = 7300 \iff 3x + 5y = 73.$$
Mod 3: $5y \equiv 2y \equiv 73 \equiv 1$, így $y \equiv 2 \pmod 3$, azaz $y = 2, 5, 8, 11, 14, \dots$; $x = \frac{73 - 5y}{3}$ pozitív kell legyen, tehát $y \le 14$.

| $y$ (500 Ft) | 2 | 5 | 8 | 11 | 14 |
|---|---|---|---|---|---|
| $x$ (300 Ft) | 21 | 16 | 11 | 6 | 1 |

**Öt lehetőség van:** $(x, y) = (21, 2), (16, 5), (11, 8), (6, 11), (1, 14)$.

::: elmelet
**Elméleti háttér — lineáris diofantoszi egyenlet pozitív megoldásai.** $ax + by = c$ megoldásai — ha $(a, b) \mid c$ — egy partikuláris megoldásból és a homogén egyenlet megoldásaiból állnak: $x = x_0 + \frac{b}{d}t$, $y = y_0 - \frac adt$. Modulo $a$ (vagy $b$) vett kongruencia gyorsan adja az egyik változó lehetséges maradékát, a pozitivitási feltételek pedig véges sok $t$-re szűkítenek.
:::

## 12. feladat

Oldjuk meg az egész számok halmazán a következő lineáris diofantoszi egyenleteket:

(1) $14x + 35y = 91$

(2) $15x + 21y = 38$.

**Megoldás.**

(1) $(14, 35) = 7 \mid 91$, így van megoldás. 7-tel osztva $2x + 5y = 13$. Egy partikuláris megoldás $x_0 = 4$, $y_0 = 1$. A homogén egyenlet $2x + 5y = 0$ megoldásai $(5t, -2t)$. Tehát
$$x = 4 + 5t, \quad y = 1 - 2t \qquad (t \in \mathbb{Z}).$$

(2) $(15, 21) = 3$, de $3 \nmid 38$. **Nincs egész megoldás.**

::: elmelet
**Elméleti háttér — megoldhatóság és általános megoldás.** $ax + by = c$ pontosan akkor oldható meg egészekben, ha $(a, b) \mid c$ (a bal oldal mindig osztható $(a, b)$-vel; a Bézout-azonosság pedig mutat megoldást). $d$-vel osztva relatív prím együtthatókat kapunk, és az általános megoldás $x = x_0 + \frac bd t$, $y = y_0 - \frac ad t$, $t \in \mathbb Z$.
:::

## 13. feladat

Igazoljuk, hogy ha $N$ nem $m$-edik hatvány, akkor $\sqrt[m]{N}$ irracionális.

**Megoldás.**

Legyen $N$ pozitív egész, $m \ge 2$, és tegyük fel, hogy $\sqrt[m]{N} = \frac pq$, ahol $p, q$ pozitív egészek és $(p, q) = 1$. Ekkor
$$N q^m = p^m.$$
Ha $q > 1$, legyen $r$ a $q$ egy prímosztója. Ekkor $r \mid p^m$, így (prím lévén) $r \mid p$, ami ellentmond $(p, q) = 1$-nek. Tehát $q = 1$ és $N = p^m$, azaz $N$ $m$-edik hatvány. Ez ellentmond a feltevésnek. $\blacksquare$

(Másképp: a számelmélet alaptétele szerint $p^m$ kanonikus alakjában minden kitevő osztható $m$-mel, és $q^m$-ben is. Így $N = p^m/q^m$-ben is, tehát $N$ $m$-edik hatvány.)

::: elmelet
**Elméleti háttér — irracionalitás prímtényezőkkel.** Ha $\sqrt[m]N = \frac pq$ egyszerűsített tört, akkor $Nq^m = p^m$; a nevező bármely prímosztója az **Euklideszi lemma** szerint $p$-t is osztaná, ellentmondva az egyszerűsítettségnek. Így $q = 1$, és $N$ teljes $m$-edik hatvány. Ez a $\sqrt2 \notin \mathbb Q$ bizonyítás általánosítása.
:::

## 14. feladat

Határozzuk meg az összes olyan primitív pitagoraszi számhármast, amelyben az egyik szám 15.

**Megoldás.**

A primitív pitagoraszi számhármasok alakja
$$a = u^2 - v^2, \quad b = 2uv, \quad c = u^2 + v^2,$$
ahol $u > v > 0$, $(u, v) = 1$, és $u, v$ különböző paritású. 15 páratlan, így nem lehet $b$.

- **$c = 15$:** $u^2 + v^2 = 15$ nem lehetséges, mert $15 \equiv 3 \pmod 4$ nem áll elő két négyzetszám összegeként.
- **$a = 15$:** $(u - v)(u + v) = 15$, ahol $u - v < u + v$:
  - $u - v = 1$, $u + v = 15$: $u = 8$, $v = 7$, a hármas $(15, 112, 113)$;
  - $u - v = 3$, $u + v = 5$: $u = 4$, $v = 1$, a hármas $(15, 8, 17)$.

  Mindkét esetben $(u, v) = 1$ és $u, v$ különböző paritású, tehát a hármasok primitívek.

**A megoldások: $(8, 15, 17)$ és $(15, 112, 113)$.** (A $(9, 12, 15)$, $(15, 20, 25)$, $(15, 36, 39)$ hármasok nem primitívek.)

::: elmelet
**Elméleti háttér — pitagoraszi számhármasok paraméterezése.** A primitív megoldások pontosan $(u^2 - v^2, 2uv, u^2 + v^2)$, ahol $u > v > 0$, $(u, v) = 1$, $u \not\equiv v \pmod 2$. Adott elem esetén eldöntjük, melyik szerepet töltheti be (páratlan elem nem lehet $2uv$; az átfogó $u^2 + v^2$ nem lehet $\equiv 3 \pmod 4$), majd a megfelelő egyenletet szorzattá bontjuk ($u^2 - v^2 = (u - v)(u + v)$).
:::

## 15. feladat

Keressük meg az összes olyan derékszögű háromszöget, amelynek oldalhosszai egész számok, és a területének mérőszáma pontosan megegyezik a kerületének mérőszámával.

**Megoldás.**

Legyenek a derékszögű háromszög befogói $a$ és $b$, átfogója $c$ ($a, b, c \in \mathbb{Z}^+$, feltehető, hogy $a \le b$). A feltétel szerint
$$\frac{ab}{2} = a + b + c \iff ab - 2(a + b) = 2c.$$
Négyzetre emelve mindkét oldalt, és kihasználva a Pitagorasz-tételt ($c^2 = a^2 + b^2$):
$$(ab - 2(a + b))^2 = 4c^2 = 4(a^2 + b^2).$$
Kifejtve a bal oldalt:
$$a^2 b^2 - 4ab(a + b) + 4(a^2 + 2ab + b^2) = 4a^2 + 8ab + 4b^2.$$
Mindkét oldalból kivonva $4a^2 + 8ab + 4b^2$-et:
$$a^2 b^2 - 4ab(a + b) + 8ab = 0.$$
Mivel $a, b > 0$, így $ab \neq 0$, oszthatunk $ab$-vel:
$$ab - 4(a + b) + 8 = 0 \iff ab - 4a - 4b + 8 = 0.$$
Ezt szorzattá alakítva:
$$(a - 4)(b - 4) = 8.$$
Mivel $a \le b$ pozitív egészek, és $a - 4 \le b - 4$, a 8 lehetséges pozitív szorzatfelbontásai:
1. $a - 4 = 1$ és $b - 4 = 8 \implies a = 5$, $b = 12$. Ekkor $c = \sqrt{5^2 + 12^2} = 13$.
   - Kerület: $K = 5 + 12 + 13 = 30$.
   - Terület: $T = \frac{5 \cdot 12}{2} = 30$.
2. $a - 4 = 2$ és $b - 4 = 4 \implies a = 6$, $b = 8$. Ekkor $c = \sqrt{6^2 + 8^2} = 10$.
   - Kerület: $K = 6 + 8 + 10 = 24$.
   - Terület: $T = \frac{6 \cdot 8}{2} = 24$.

Negatív osztópárok nem adnak megoldást, mert $a, b \ge 1$ miatt $a - 4 \ge -3$, így $a - 4$ nem lehet $-4$ vagy $-8$.

(Megjegyzés: Geometriai úton is célhoz érünk: a beírt kör sugara $r = \frac{T}{s} = \frac{2T}{K} = 2$. Derékszögű háromszögben $r = \frac{a+b-c}{2} = 2$, amiből $c = a + b - 4$. Ezt az $a^2 + b^2 = c^2$ egyenletbe helyettesítve szintén az $(a - 4)(b - 4) = 8$ egyenlet adódik.)

**A megoldások: az $(5, 12, 13)$ és a $(6, 8, 10)$ oldalú háromszögek.**

::: elmelet
**Elméleti háttér — egész oldalú háromszögek és diofantoszi egyenletek.** A geometriai feltételek ($T = K$ és $a^2 + b^2 = c^2$) diofantoszi egyenletre vezetnek. Az $ab - 4a - 4b + 8 = 0$ alakú bilineáris egyenletek standard megoldása a szorzattá alakítás: $(a - u)(b - v) = uv - C$, amellyel a probléma véges sok osztópár vizsgálatára redukálódik. Geometriai szempontból a feltétel rögzíti a beírt kör sugarát ($r = T/s = 2$).
:::

## 16. feladat

Igazoljuk, hogy a Nagy Fermat-tétel bizonyításához elegendő belátni, hogy az $x^n + y^n = z^n$ egyenletnek nincs pozitív egész megoldása $n = 4$, valamint $n = p$ esetekben.

**Megoldás.**

A Nagy Fermat-tétel állítása szerint az $x^n + y^n = z^n$ egyenletnek semmilyen $n \ge 3$ egész kitevőre nincsenek $x, y, z \in \mathbb{Z}^+$ megoldásai. (A feladatban $p$ tetszőleges páratlan prímet jelöl, hiszen $p = 2$ esetén végtelen sok pozitív egész megoldás létezik, a pitagoraszi számhármasok.)

Tegyük fel, hogy az állítást már igazoltuk az $n = 4$ esetre, valamint minden $n = p$ páratlan prímre. Legyen $n \ge 3$ egy tetszőleges egész szám. Két eset lehetséges:

1. **$n$-nek van páratlan prímosztója:** Jelölje ezt $p$. Ekkor $n = p \cdot k$ valamely $k \ge 1$ egészre. Ha létezne olyan $(x, y, z)$ pozitív egész számhármas, amelyre $x^n + y^n = z^n$, akkor a hatványozás azonosságai szerint:
$$(x^k)^p + (y^k)^p = (z^k)^p.$$
Legyen $X = x^k$, $Y = y^k$, $Z = z^k$. Mivel $x, y, z \ge 1$ és $k \ge 1$, az $X, Y, Z$ számok szintén pozitív egészek, és kielégítik az $X^p + Y^p = Z^p$ egyenletet. Ez azonban ellentmond annak a feltevésnek, hogy páratlan $p$ prím esetén az egyenletnek nincs pozitív egész megoldása.

2. **$n$-nek nincs páratlan prímosztója:** Mivel $n > 1$, ezért $n$ egyetlen lehetséges prímosztója a 2, vagyis $n = 2^m$ alakú 2-hatvány. Mivel $n \ge 3$, ezért $m \ge 2$, amiből következik, hogy $4 \mid n$. Így $n = 4 \cdot k$ valamely $k \ge 1$ egészre. Ekkor:
$$(x^k)^4 + (y^k)^4 = (z^k)^4,$$
így $X = x^k, Y = y^k, Z = z^k \in \mathbb{Z}^+$ megoldása lenne az $X^4 + Y^4 = Z^4$ egyenletnek. Ez ellentmond annak a feltevésnek, hogy $n = 4$-re sincs pozitív egész megoldás.

Mivel minden $n \ge 3$ egész szám vagy osztható legalább egy páratlan prímmel, vagy osztható 4-gyel, ezért bármely $n \ge 3$ kitevőjű megoldás maga után vonna egy megoldást valamely páratlan prímre vagy 4-re is. Így valóban elegendő ezeket az eseteket igazolni. $\blacksquare$

::: elmelet
**Elméleti háttér — a Nagy Fermat-tétel redukciója.** Ha az $x^n + y^n = z^n$ egyenletnek van megoldása, akkor minden olyan $d$ kitevőre is van, amely osztja $n$-et, hiszen $(x^{n/d})^d + (y^{n/d})^d = (z^{n/d})^d$. Emiatt a megoldhatatlanság az osztókról öröklődik a többszörösökre: elegendő a minimális kitevőkre bizonyítani. Mivel minden $n \ge 3$ szám osztható vagy egy páratlan prímmel, vagy $4$-gyel, a feladat a páratlan prímekre és a 4-re redukálódik.
:::

## 17. feladat

Oldjuk meg a következő szimultán kongruenciarendszert a kínai maradéktétel segítségével:
$$\begin{aligned}
x &\equiv 1 \pmod 4 \\
x &\equiv 2 \pmod 5 \\
x &\equiv 3 \pmod 7
\end{aligned}$$

**Megoldás.**

A modulusok $m_1 = 4$, $m_2 = 5$, $m_3 = 7$ páronként relatív prímek: $(4, 5) = (4, 7) = (5, 7) = 1$. A kínai maradéktétel szerint létezik megoldás, és az egyértelmű modulo $M = 4 \cdot 5 \cdot 7 = 140$.

Alkalmazzuk a kínai maradéktétel standard konstrukcióját:
- $M_1 = \frac{M}{m_1} = \frac{140}{4} = 35$,
- $M_2 = \frac{M}{m_2} = \frac{140}{5} = 28$,
- $M_3 = \frac{M}{m_3} = \frac{140}{7} = 20$.

Meghatározzuk az $M_i y_i \equiv 1 \pmod{m_i}$ inverzeket:
1. $35 y_1 \equiv 1 \pmod 4 \iff 3 y_1 \equiv 1 \pmod 4 \iff -y_1 \equiv 1 \implies y_1 \equiv 3 \pmod 4$.
2. $28 y_2 \equiv 1 \pmod 5 \iff 3 y_2 \equiv 1 \pmod 5 \iff 3 y_2 \equiv 6 \implies y_2 \equiv 2 \pmod 5$.
3. $20 y_3 \equiv 1 \pmod 7 \iff 6 y_3 \equiv 1 \pmod 7 \iff -y_3 \equiv 1 \implies y_3 \equiv 6 \pmod 7$.

A megoldás:
$$x_0 = c_1 M_1 y_1 + c_2 M_2 y_2 + c_3 M_3 y_3,$$
ahol $c_1 = 1$, $c_2 = 2$, $c_3 = 3$.
Behelyettesítve az értékeket:
$$x_0 = 1 \cdot 35 \cdot 3 + 2 \cdot 28 \cdot 2 + 3 \cdot 20 \cdot 6 = 105 + 112 + 360 = 577.$$
Modulo 140 redukálva ($577 = 4 \cdot 140 + 17$):
$$x_0 \equiv 17 \pmod{140}.$$

(Ellenőrzés: $17 = 4 \cdot 4 + 1 \equiv 1 \pmod 4$, $17 = 3 \cdot 5 + 2 \equiv 2 \pmod 5$, $17 = 2 \cdot 7 + 3 \equiv 3 \pmod 7$.)

**A megoldás: $x \equiv 17 \pmod{140}$.**

::: elmelet
**Elméleti háttér — kínai maradéktétel.** Ha az $m_1, \dots, m_k$ modulusok páronként relatív prímek, akkor az $x \equiv c_i \pmod{m_i}$ rendszer megoldható, és a megoldás modulo $M = \prod m_i$ egyértelmű. Az $M_i = M/m_i$ számokhoz megkeressük az $M_i y_i \equiv 1 \pmod{m_i}$ inverzeket. Ekkor az $e_i = M_i y_i$ számokra $e_i \equiv 1 \pmod{m_i}$ és $e_i \equiv 0 \pmod{m_j}$ ($j \neq i$), vagyis $x = \sum c_i e_i$ kielégíti a rendszert.
:::

## 18. feladat

Keresd meg azt a legkisebb pozitív egész számot, amely 3-mal osztva 2-t, 5-tel osztva 3-at, 7-tel osztva pedig 2-t ad maradékul.

**Megoldás.**

A feltételek kongruenciákkal felírva:
$$\begin{aligned}
x &\equiv 2 \pmod 3 \\
x &\equiv 3 \pmod 5 \\
x &\equiv 2 \pmod 7
\end{aligned}$$
A modulusok prímek (így páronként relatív prímek), a szorzatuk $M = 3 \cdot 5 \cdot 7 = 105$.

Mivel az első és a harmadik kongruenciában a maradék megegyezik ($x \equiv 2 \pmod 3$ és $x \equiv 2 \pmod 7$), és $(3, 7) = 1$, ez egyenértékű azzal, hogy
$$x \equiv 2 \pmod{21}.$$
Ezért $x = 21k + 2$ valamely $k \in \mathbb{Z}$ egészre. Behelyettesítve a második kongruenciába:
$$21k + 2 \equiv 3 \pmod 5 \iff 1k + 2 \equiv 3 \pmod 5 \iff k \equiv 1 \pmod 5.$$
Így $k = 5t + 1$ ($t \in \mathbb{Z}$), amiből
$$x = 21(5t + 1) + 2 = 105t + 23 \implies x \equiv 23 \pmod{105}.$$

(A standard formulával: $M_1 = 35 \implies y_1 \equiv 2$, $M_2 = 21 \implies y_2 \equiv 1$, $M_3 = 15 \implies y_3 \equiv 1$. Ekkor $x = 2 \cdot 35 \cdot 2 + 3 \cdot 21 \cdot 1 + 2 \cdot 15 \cdot 1 = 140 + 63 + 30 = 233 \equiv 23 \pmod{105}$.)

A legkisebb pozitív egész megoldást a $t = 0$ adja: $x = 23$.

(Ellenőrzés: $23 = 7 \cdot 3 + 2$, $23 = 4 \cdot 5 + 3$, $23 = 3 \cdot 7 + 2$.)

**A legkisebb pozitív egész szám: 23.**

::: elmelet
**Elméleti háttér — szimultán kongruenciák egyszerűsítése.** Ha egy rendszerben két kongruenciának azonos a maradéka ($x \equiv c \pmod{m_1}$ és $x \equiv c \pmod{m_2}$), akkor azok összevonhatók egyetlen $x \equiv c \pmod{[m_1, m_2]}$ kongruenciává. A kapott $x \equiv x_0 \pmod M$ megoldáshalmaz legkisebb pozitív eleme a $0 < x \le M$ feltételnek eleget tevő reprezentáns.
:::

## 19. feladat

Egy kalózhajón a legénység aranypénzeket zsákmányolt. Ha 11 egyenlő részre osztják a kincset, akkor 6 érme marad ki. Ha 13 egyenlő részre osztják, akkor 4 érme marad, ha pedig 17-re, akkor 12. Legalább hány aranypénzt zsákmányoltak?

**Megoldás.**

Jelölje $N$ az aranypénzek számát ($N \in \mathbb{Z}^+$). A szöveg alapján az alábbi szimultán kongruenciarendszert kapjuk:
$$\begin{aligned}
N &\equiv 6 \pmod{11} \\
N &\equiv 4 \pmod{13} \\
N &\equiv 12 \pmod{17}
\end{aligned}$$
A modulusok prímszámok, így páronként relatív prímek. A közös modulus:
$$M = 11 \cdot 13 \cdot 17 = 143 \cdot 17 = 2431.$$

Kiszámítjuk az $M_i = \frac{M}{m_i}$ értékeket és azok inverzeit modulo $m_i$:
1. $M_1 = 13 \cdot 17 = 221$. Mivel $221 = 20 \cdot 11 + 1 \equiv 1 \pmod{11}$, ezért:
   $$1 \cdot y_1 \equiv 1 \pmod{11} \implies y_1 \equiv 1 \pmod{11}.$$
2. $M_2 = 11 \cdot 17 = 187$. Mivel $187 = 14 \cdot 13 + 5 \equiv 5 \pmod{13}$, ezért:
   $$5 y_2 \equiv 1 \pmod{13} \iff 5 y_2 \equiv 40 \pmod{13} \implies y_2 \equiv 8 \pmod{13}.$$
3. $M_3 = 11 \cdot 13 = 143$. Mivel $143 = 8 \cdot 17 + 7 \equiv 7 \pmod{17}$, ezért:
   $$7 y_3 \equiv 1 \pmod{17} \iff 7 y_3 \equiv 35 \pmod{17} \implies y_3 \equiv 5 \pmod{17}.$$

A partikuláris megoldás:
$$N_0 = c_1 M_1 y_1 + c_2 M_2 y_2 + c_3 M_3 y_3 = 6 \cdot 221 \cdot 1 + 4 \cdot 187 \cdot 8 + 12 \cdot 143 \cdot 5.$$
A szorzatok értékei:
$$6 \cdot 221 = 1326,$$
$$4 \cdot 187 \cdot 8 = 4 \cdot 1496 = 5984,$$
$$12 \cdot 143 \cdot 5 = 60 \cdot 143 = 8580.$$
Összegük:
$$N_0 = 1326 + 5984 + 8580 = 15890.$$
Modulo 2431 redukálva ($15890 = 6 \cdot 2431 + 1304$):
$$N \equiv 1304 \pmod{2431}.$$

(Ellenőrzés: $1304 = 118 \cdot 11 + 6$, $1304 = 100 \cdot 13 + 4$, $1304 = 76 \cdot 17 + 12$.)

Mivel pozitív darabszámot keresünk, a legkisebb lehetséges érték az $1304$.

**Legalább 1304 aranypénzt zsákmányoltak.**

::: elmelet
**Elméleti háttér — szöveges feladatok modellezése kongruenciákkal.** Az osztási maradékokra vonatkozó feltételek szimultán kongruenciarendszerként formalizálhatók. Páronként relatív prím modulusok esetén a kínai maradéktétel garantálja az egyértelmű megoldhatóságot modulo $M = \prod m_i$. A valós problémákban a minimális pozitív megoldás a kongruenciaosztály legkisebb pozitív eleme.
:::

## 20. feladat

Oldjuk meg az $x^3 + x + 57 \equiv 0 \pmod{27}$ kongruenciát.

**Megoldás.**

A modulus $27 = 3^3$ prímhatvány. A magasabb fokú prímhatvány modulusú kongruenciákat lépésről lépésre, a prím hatványai szerint felemelve (Hensel-felemeléssel) oldjuk meg. Legyen $f(x) = x^3 + x + 57$.

**1. lépés: Megoldás modulo 3.**
Mivel $57 = 3 \cdot 19 \equiv 0 \pmod 3$, a kongruencia modulo 3:
$$x^3 + x \equiv 0 \pmod 3.$$
A kis Fermat-tétel szerint minden egészre $x^3 \equiv x \pmod 3$, így
$$x^3 + x \equiv x + x = 2x \equiv -x \equiv 0 \pmod 3 \implies x \equiv 0 \pmod 3.$$
(A maradékokat behelyettesítve is látható: $f(0) \equiv 0$, $f(1) \equiv 2$, $f(2) \equiv 1 \pmod 3$, tehát $x \equiv 0 \pmod 3$ az egyetlen megoldás.)

**2. lépés: Felemelés modulo $3^2 = 9$-re.**
Az $x \equiv 0 \pmod 3$ feltétel miatt a megoldást $x = 3t$ alakban keressük ($t \in \{0, 1, 2\}$). Helyettesítsük be az $f(x)$ polinomba modulo 9:
$$f(3t) = (3t)^3 + 3t + 57 = 27t^3 + 3t + 57.$$
Mivel $27t^3 \equiv 0 \pmod 9$ és $57 = 6 \cdot 9 + 3 \equiv 3 \pmod 9$:
$$f(3t) \equiv 3t + 3 \equiv 0 \pmod 9 \iff 3t \equiv -3 \equiv 6 \pmod 9.$$
3-mal osztva a kongruenciát és a modulust is:
$$t \equiv 2 \pmod 3.$$
Tehát modulo 9 egyetlen megoldás van: $x = 3 \cdot 2 = 6$, azaz
$$x \equiv 6 \pmod 9.$$
(Ellenőrzés: $f(6) = 6^3 + 6 + 57 = 216 + 6 + 57 = 279 = 31 \cdot 9 \equiv 0 \pmod 9$.)

**3. lépés: Felemelés modulo $3^3 = 27$-re.**
Az $x \equiv 6 \pmod 9$ miatt a megoldás $x = 6 + 9u$ alakba írható ($u \in \{0, 1, 2\}$).
Kifejtve $f(6 + 9u)$-t modulo 27:
$$(6 + 9u)^3 = 6^3 + 3 \cdot 6^2 \cdot (9u) + 3 \cdot 6 \cdot (9u)^2 + (9u)^3.$$
Mivel $3 \cdot 36 \cdot 9u = 27 \cdot 36 u \equiv 0 \pmod{27}$ és a további tagok a $9^2 = 81$ többszörösei, ezért
$$(6 + 9u)^3 \equiv 6^3 = 216 \equiv 0 \pmod{27} \quad (\text{mivel } 216 = 8 \cdot 27).$$
Így:
$$f(6 + 9u) \equiv 6^3 + (6 + 9u) + 57 \equiv 0 + 9u + 63 \pmod{27}.$$
Mivel $63 = 2 \cdot 27 + 9 \equiv 9 \pmod{27}$:
$$9u + 9 \equiv 0 \pmod{27} \iff 9u \equiv -9 \equiv 18 \pmod{27}.$$
9-cel osztva az egyenletet és a modulust is:
$$u \equiv 2 \pmod 3.$$
Így modulo 27 a megoldás:
$$x = 6 + 9 \cdot 2 = 24 \pmod{27}.$$

(Ellenőrzés: $24 \equiv -3 \pmod{27}$. Kiszámítva: $f(-3) = (-3)^3 + (-3) + 57 = -27 - 3 + 57 = 27 \equiv 0 \pmod{27}$.)

**A megoldás: $x \equiv 24 \pmod{27}$.**

::: elmelet
**Elméleti háttér — kongruenciák megoldása prímhatvány modulusra és a Hensel-lemma.** Egy $f(x) \equiv 0 \pmod{p^k}$ kongruenciát lépésről lépésre oldunk meg: először modulo $p$, majd a kapott gyököket feloldjuk modulo $p^2, p^3, \dots$ hatványokra. Ha $x_0$ megoldás mod $p^j$, akkor a követező lépésben $x = x_0 + t p^j$ alakban keresünk megoldást modulo $p^{j+1}$. A Taylor-fejtés szerint $f(x_0 + t p^j) \equiv f(x_0) + t p^j f'(x_0) \pmod{p^{j+1}}$. Ha $f'(x_0) \not\equiv 0 \pmod p$, a megoldás minden lépésben egyértelműen emelhető fel (Hensel-lemma). Jelen esetben $f'(x) = 3x^2 + 1$, így $f'(0) = 1 \not\equiv 0 \pmod 3$, ami biztosította az egyértelmű felemelést.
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
