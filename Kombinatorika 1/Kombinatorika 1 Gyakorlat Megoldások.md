<!-- Generated file, do not edit! Source: Kombinatorika 1/Gyakorlat/Megoldások/, regenerate with: make concat -->

# Kombinatorika 1 – 1. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

## 1. feladat

Hány átlója van egy konvex 100-szögnek?

**Megoldás.**

Minden csúcsból $n - 3$ átló indul (önmagához és a két szomszédjához nem), és így minden átlót kétszer számolunk: egy konvex $n$-szög átlóinak száma $\frac{n(n-3)}{2}$. $n = 100$-ra **$\frac{100 \cdot 97}{2} = 4850$.**

::: elmelet
**Elméleti háttér — tehénszabály.** Ha minden objektumot pontosan ugyanannyiszor (itt $2$-szer) számoltunk meg, akkor a kapott számot ezzel osztva megkapjuk az objektumok számát. A „csúcsonként $n - 3$ átló” számolás minden átlót mindkét végpontjánál egyszer, összesen pontosan kétszer számol, ezért szabad $2$-vel osztani. Másképp: az átlók a csúcsok $\binom{n}{2}$ párja közül azok, amelyek nem oldalak: $\binom{n}{2} - n = \frac{n(n-3)}{2}$ („dobjuk ki a rosszat”).
:::

## 2. feladat

Egy futóversenyen 20 versenyző indult; egyikük sem adta fel, és holtverseny sem alakult ki. **a)** Hányféleképpen alakulhatott a végeredmény? **b)** Hányféleképpen alakulhatott az első három hely sorsa? **c)** A megyei hírlap közli az első három helyezett nevét ábécésorrendben. Ez hányféle lehet?

**Megoldás.**

a) A 20 versenyző sorrendje: **$20! \approx 2{,}43 \cdot 10^{18}$.**

b) Az első három hely (sorrend számít): **$20 \cdot 19 \cdot 18 = 6840$** (ismétlés nélküli variáció).

c) Csak a hármas halmaz számít: **$\binom{20}{3} = 1140$.**

::: elmelet
**Elméleti háttér — permutáció, variáció, kombináció.** Ha $n$ különböző elemből $k$-t választunk, a válasz attól függ, számít-e a sorrend. *Számít:* független választás, az első helyre $n$, a másodikra $n - 1$, … lehetőség, összesen $\frac{n!}{(n-k)!}$ (ismétlés nélküli variáció; $k = n$-re $n!$, permutáció). *Nem számít:* minden $k$ elemű halmazt a sorrendes számolás pontosan $k!$-szor ad meg, így a tehénszabály szerint $\binom{n}{k} = \frac{n!}{k!\,(n-k)!}$. A c) részben az ábécésorrend nem hordoz információt, ezért csak a halmaz számít.
:::

## 3. feladat

Hányféleképpen festhetjük be egy $n$ emeletes ház szintjeit a piros, sárga és kék színek használatával? (Minden szint egyszínű legyen.) Mi a helyzet akkor, ha a szomszédos szintek nem lehetnek azonos színűek?

**Megoldás.**

Minden szintnek 3 színe lehet, egymástól függetlenül: **$3^n$.**

Ha a szomszédos szintek nem lehetnek azonos színűek: a földszint $3$-féle, minden további szint az alatta lévőtől különböző, tehát $2$-féle: **$3 \cdot 2^{n-1}$.**

::: elmelet
**Elméleti háttér — független választás (szorzási szabály).** Ha egy objektumot lépésenként választunk, és minden lépésben a lehetőségek *száma* nem függ a korábbi választásoktól, akkor a lehetőségek száma a lépésenkénti számok szorzata. A második esetben a választható színek *halmaza* függ az alatta lévő szinttől, de a *száma* mindig $2$ — ezért alkalmazható a szabály.
:::

## 4. feladat

Különböző színű gyöngyökből nyakláncot fűzünk. Hány különböző nyakláncot tudunk készíteni **a)** 4 gyöngyből, **b)** 8 gyöngyből? *Ha a forgatással egymásba vihető nyakláncokat egyformának tekintjük. És ha nem csak a forgatással, de a tükrözéssel egymásba vihetőket is egyformának tekintjük?*

**Megoldás.**

A gyöngyök mind páronként különböző színűek. Rögzítsük először a kör mentén (szabályos $n$-szög csúcsaiban) elhelyezkedő $n$ darab helyet úgy, hogy a helyeket megkülönböztetjük egymástól (nem forgatunk, nem tükrözünk). Az 1. helyre $n$-féle, a 2.-ra $(n-1)$-féle, $\dots$, az $n$-edikre $1$-féle gyöngy kerülhet, így a **rögzített helyek kitöltéseinek száma $n!$**.

Ugyanannak a nyakláncnak az elforgatott és tükrözött helyzetei azonban több különböző kitöltésként jelennek meg ebben az $n!$ darab elrendezésben. A kérdés az, hány különböző kitöltést ad egyetlen valódi nyaklánc:

- **Csak forgatás:** Egy rögzített kitöltés $n$ darab elforgatottja ($\frac{360^\circ}{n}$ egész számú többszöröseivel) mind különböző, hiszen a kiválasztott $P$ (piros) gyöngy minden elforgatásban másik helyre kerül. Így a különböző nyakláncok száma $\frac{n!}{n} = (n-1)!$.
- **Forgatás és tükrözés ($n \ge 3$):** Képzeljük el a nyakláncot a síkban fekvő szabályos $n$-szögként; nevezzük két oldalát **A** és **B** oldalnak. A síkbeli tükrözést fizikailag a térben a nyaklánc síkjában fekvő tükörtengely körüli $180^\circ$-os átfordítással valósíthatjuk meg — átfordítás után mindig a másik oldal kerül felülre. Tetszőleges forgatások és tükrözések sorozatával tehát legfeljebb $2n$ helyzet érhető el: az **A oldal** $n$ elforgatottja és a **B oldal** $n$ elforgatottja.
  - Az A oldal $n$ elforgatottjában a piros gyöngy mindig másik üregbe kerül, ezért ezek különbözők (ugyanígy a B oldal $n$ elforgatottja is páronként különböző).
  - Egy A oldali és egy B oldali kitöltés sem eshet egybe ($n \ge 3$ esetén): ha úgy forgatnánk őket, hogy a piros gyöngy ugyanarra a helyre kerüljön, akkor a két szomszédja az A és a B oldalon ellentétes körüljárási sorrendben állna (pl. $n = 8$-ra az A oldalon az óramutató járásával megegyező irányban a kék szomszéd, a B oldalon a zöld szomszéd következik). Mivel minden gyöngy különböző színű, e két szomszéd különböző, így az A és a B oldali helyzetek sem egyezhetnek meg!
  - *(Megjegyzés: Ha a gyöngyök nem volnának mind különböző színűek — például mind pirosak lennének, vagy váltakozva pirosak és kékek —, akkor ugyanazon nyakláncnak kevesebb, akár csak $1$ vagy $2$ különböző kitöltése volna, így nem oszthatnánk egyszerűen $2n$-nel!)*

Így valódi nyaklánconként **pontosan $2n$** kitöltés jelenik meg, vagyis a nyakláncok száma $\frac{n!}{2n} = \frac{(n-1)!}{2}$. (Algebrai szempontból: a szabályos $n$-szög $n$ forgatása és $n$ tükrözése a $2n$ elemű $D_n$ diédercsoportot alkotja.)

a) $n = 4$: **$3! = 6$**, illetve tükrözéssel $\frac{4!}{8} = \frac{3!}{2} =$ **$3$**.

b) $n = 8$: **$7! = 5040$**, illetve tükrözéssel $\frac{8!}{16} = \frac{7!}{2} =$ **$2520$**. (Nyolc gyöngy esetén a szabályos nyolcszögnek $8$ tükörtengelye van: $4$ szemközti csúcsokon, $4$ szemközti oldalfelezőkön megy át, és az A, illetve B oldal $8$-$8$ elforgatottja összesen $16$ különböző helyzetet ad.)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.85,
  bead/.style={circle, draw=black, minimum size=15pt, inner sep=1pt, font=\scriptsize\bfseries},
  axisnode/.style={circle, draw=black!60, fill=black!8, minimum size=13pt, inner sep=1pt}
]
  % Bal: 8 tukortengely szemleltetese
  \begin{scope}[xshift=-4.3cm]
    \draw[draw=black!40, thick] (0,0) circle (1.35cm);
    \foreach \k in {0, 45, ..., 315} {
      \node[axisnode] at (\k:1.35cm) {};
    }
    \foreach \k in {0, 45, 90, 135} {
      \draw[draw=black!80, thick] (\k:1.75cm) -- (\k+180:1.75cm);
    }
    \foreach \k in {22.5, 67.5, 112.5, 157.5} {
      \draw[draw=black!50, dashed, thick] (\k:1.75cm) -- (\k+180:1.75cm);
    }
    \node[text width=4.2cm, align=center] at (0, -2.35) {\scriptsize $4$ csúcstengely (folytonos) + $4$ oldalfelező tengely (szaggatott) $= 8$ tükörtengely};
  \end{scope}

  % Kozep: A oldal
  \begin{scope}[xshift=0.3cm]
    \draw[draw=black!35, thick] (0,0) circle (1.35cm);
    \draw[draw=black!75, dashed, thick] (0, 1.75) -- (0, -1.75);
    \draw[->, thick] (90:1.75cm) arc (90:35:1.75cm);
    \node[bead, fill=red!20] at (90:1.35cm) {P};
    \node[bead, fill=blue!18] at (45:1.35cm) {K};
    \node[bead, fill=yellow!30] at (0:1.35cm) {S};
    \node[bead, fill=violet!20] at (315:1.35cm) {L};
    \node[bead, fill=orange!25] at (270:1.35cm) {N};
    \node[bead, fill=teal!20] at (225:1.35cm) {T};
    \node[bead, fill=brown!25] at (180:1.35cm) {B};
    \node[bead, fill=green!20] at (135:1.35cm) {Z};
    \node[text width=3.4cm, align=center] at (0, -2.35) {\scriptsize \textbf{A oldal}: $P$ után óramutatóval $K$ következik};
  \end{scope}

  % Atforditas nyil
  \draw[-{Stealth[scale=0.9]}, very thick] (2.15, 0.25) to[bend left=22] node[above, text width=2.2cm, align=center] {\scriptsize $180^\circ$ átfordítás ($PN$ körül)} (4.15, 0.25);

  % Jobb: B oldal
  \begin{scope}[xshift=6.0cm]
    \draw[draw=black!35, thick] (0,0) circle (1.35cm);
    \draw[draw=black!75, dashed, thick] (0, 1.75) -- (0, -1.75);
    \node[bead, fill=red!20] at (90:1.35cm) {P};
    \node[bead, fill=green!20] at (45:1.35cm) {Z};
    \node[bead, fill=brown!25] at (0:1.35cm) {B};
    \node[bead, fill=teal!20] at (315:1.35cm) {T};
    \node[bead, fill=orange!25] at (270:1.35cm) {N};
    \node[bead, fill=violet!20] at (225:1.35cm) {L};
    \node[bead, fill=yellow!30] at (180:1.35cm) {S};
    \node[bead, fill=blue!18] at (135:1.35cm) {K};
    \node[text width=3.4cm, align=center] at (0, -2.35) {\scriptsize \textbf{B oldal}: $P$ után óramutatóval $Z$ következik};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — tehénszabály azonos méretű osztályokra ($D_n$ szimmetriák).** Ha egy véges halmazt (itt a címkézett elrendezések $n!$ elemű halmazát) olyan osztályokra bontunk, amelyek mind ugyanakkora ($d$ elemű) méretűek, akkor az osztályok száma $\frac{\text{elemszám}}{d}$. Itt egy osztály az egymásba forgatható (illetve forgatható vagy tükrözhető) elrendezések halmaza. A kulcs annak ellenőrzése, hogy minden osztály *pontosan* $n$ (illetve $2n$) elemű, vagyis egyetlen nem triviális forgatás vagy tükrözés ($n \ge 3$ esetén) sem hagyja változatlanul a gyöngykiosztást — ez garantáltan teljesül, ha a gyöngyök páronként különböző színűek.
:::

## 5. feladat

Öt házaspár hányféleképpen tud egy kerek asztal köré leülni úgy, hogy mindenki a házastársa mellett üljön? Most azonosnak tekintünk két leülést, ha azok forgatással egymásba vihetők.

**Megoldás.**

A 10 szék körben; a párok egymás mellé ülnek, így a székek $5$ szomszédos párra oszlanak – ez kétféleképpen lehetséges (az $(1,2), (3,4), \dots$ vagy a $(2,3), \dots, (10,1)$ párosítás). Címkézett székekre: $2$ párosítás, a házaspárok elhelyezése a székpárokon $5!$, és minden pár $2$-féleképpen ülhet: $2 \cdot 5! \cdot 2^5 = 7680$. Forgatással azonosítva (10 forgatás, egyik sem hagy helyben ültetést) **$\frac{7680}{10} = 768$.**

(Ugyanez „blokkokkal": az 5 házaspár mint 5 egység körben $(5 - 1)! = 24$-féleképpen, a párokon belül $2^5 = 32$-féleképpen: $24 \cdot 32 = 768$.)

::: elmelet
**Elméleti háttér — blokkok és körsorrend.** Két gyakori fogás. (1) Ha bizonyos elemeknek egymás mellett kell lenniük, ragasszuk őket egy **blokkba**: a blokkokat rendezzük el, majd minden blokkon belül a belső sorrendet (független választás). (2) $m$ objektum **körsorrendjeinek** száma forgatás erejéig $\frac{m!}{m} = (m-1)!$, mert minden körsorrend pontosan $m$ címkézett elrendezésből jön (tehénszabály; különböző objektumoknál nincs önmagába vivő forgatás).
:::

## 6. feladat

**a)** Hány (nem feltétlenül értelmes) anagrammája van a KOMBINATORIKA szónak? (Vagyis hányféleképpen lehet sorba rendezni a KOMBINATORIKA szó betűit?) **b)** Általánosan, hány anagrammája van egy szónak, ami $k_A$ db A betűből, $k_B$ db B betűből stb. áll?

**Megoldás.**

a) A KOMBINATORIKA szó 13 betűje: K, O, I, A kétszer, M, B, N, T, R egyszer. Az ismétléses permutációk száma
$$\frac{13!}{2!\,2!\,2!\,2!} = \frac{6\,227\,020\,800}{16} = 389\,188\,800.$$

b) Ha a szó $k_A$ darab A-ból, $k_B$ darab B-ből stb. áll, és $n = k_A + k_B + \dots$, akkor az anagrammák száma
$$\frac{n!}{k_A!\,k_B!\cdots}.$$
(Indoklás: ha az azonos betűket megkülönböztetnénk, $n!$ sorrend volna; minden anagramma pontosan $k_A!\,k_B!\cdots$ ilyen sorrendből keletkezik.)

::: elmelet
**Elméleti háttér — ismétléses permutáció.** Ha $n$ elem között $k_1, k_2, \dots$ egyformából álló csoportok vannak, a sorrendek száma $\frac{n!}{k_1!\,k_2!\cdots}$. Bizonyítás a tehénszabállyal: az egyforma elemeket ideiglenesen megkülönböztetve $n!$ sorrend van, és minden „valódi” sorrend pontosan $k_1!\,k_2!\cdots$-szor fordul elő (ennyiféleképpen permutálhatók a csoportokon belül a megkülönböztetett példányok).
:::

## 7. feladat

Egy játékboltban 5-féle plüssállat kapható. Hányféleképpen vehetünk 12 állatkát?

**Megoldás.**

12 állatkát választunk 5 fajtából ismétléssel (a sorrend nem számít): ismétléses kombináció,
$$\binom{12 + 5 - 1}{5 - 1} = \binom{16}{4} = 1820.$$
(„Csillagok és vonalak": 12 csillag és 4 elválasztó vonal sorrendje.)

::: elmelet
**Elméleti háttér — ismétléses kombináció.** $n$-féle elemből $k$ darabot ismétléssel, sorrend nélkül $\binom{n + k - 1}{k} = \binom{n + k - 1}{n - 1}$-féleképpen választhatunk. Bijekció: egy választás $\leftrightarrow$ egy $k$ csillagból és $n - 1$ elválasztó vonalból álló sorozat (az $i$-edik és $(i+1)$-edik vonal közötti csillagok száma az $i$-edik fajtából vett darabszám). Az ilyen sorozatok száma: a $k + n - 1$ helyből kiválasztjuk a vonalak helyét.
:::

## 8. feladat

Hány olyan hétjegyű szám van, melyben a számjegyek szigorúan monoton csökkennek?

**Megoldás.**

Egy szigorúan csökkenő jegyű szám egyértelműen meghatározott a jegyeinek halmazával (a jegyeket csökkenő sorrendbe kell írni). Hét különböző jegyet kell választani a $0, \dots, 9$ közül; a $0$ ha szerepel, az utolsó helyre kerül, így az első jegy sosem $0$. **$\binom{10}{7} = 120$.**

::: elmelet
**Elméleti háttér — bijekció részhalmazokkal.** Ha egy objektumot egyértelműen meghatároz egy halmaz, és minden (alkalmas) halmaz pontosan egy objektumot ad, akkor a bijekció-elv szerint elég a halmazokat megszámolni. Itt a $7$ elemű jegyhalmazokból csökkenő sorrendben egyetlen szám írható fel, és ez mindig érvényes hétjegyű szám, mert a $0$ (ha szerepel) a legkisebb, így a végére kerül.
:::

## 9. feladat

Hány részhalmaza van egy $n$ elemű halmaznak? Ezek közül hány páros elemszámú?

**Megoldás.**

Minden elemről eldöntjük, benne van-e: **$2^n$** részhalmaz.

Páros elemszámú: $n \ge 1$ esetén **$2^{n-1}$**. Rögzítsünk egy $x$ elemet; az $A \mapsto A \triangle \{x\}$ (az $x$ hozzávétele vagy elhagyása) bijekció a páros és a páratlan elemszámú részhalmazok között. (Vagy: $\sum_k (-1)^k\binom nk = (1 - 1)^n = 0$.) $n = 0$-ra $1$.

::: elmelet
**Elméleti háttér — részhalmazok és a binomiális tétel.** Részhalmaz $\leftrightarrow$ $0$–$1$ sorozat (benne van-e az elem), ezért $2^n$ van belőlük. A páros és páratlan részhalmazok egyenlő számát kétféleképpen is látjuk: *bijekcióval* (egy rögzített elem „ki-bekapcsolása” megváltoztatja a paritást, és önmaga inverze), vagy a *binomiális tételből*: $(1 + x)^n = \sum_k \binom{n}{k}x^k$-ba $x = -1$-et helyettesítve a páros és páratlan indexű együtthatók összege egyenlő.
:::

## 10. feladat

Hányféleképpen állhat fel egy fényképezéshez $n$ fiú és $n$ lány egy sorba úgy, hogy sem két fiú, sem két lány nem állhat egymás mellett?

**Megoldás.**

Váltakozva kell állniuk: a sor FLFL… vagy LFLF… mintázatú ($2$ lehetőség), a fiúk sorrendje $n!$, a lányoké $n!$: **$2\,(n!)^2$.**

::: elmelet
**Elméleti háttér — esetszétválasztás és független választás.** Először a *mintázatot* rögzítjük (FLFL… vagy LFLF…; két diszjunkt eset, összeadjuk), majd egy rögzített mintázaton belül a fiúk és a lányok sorrendje egymástól függetlenül választható (szorzunk). Ez a „struktúra, majd kitöltés” felbontás a leszámlálás egyik leggyakoribb sémája.
:::

## 11. feladat

Hányféleképpen tehetünk fel egy sakktáblára 8 egyforma bástyát úgy, hogy semelyik kettő ne álljon ütő pozícióban egymással? *Igaz-e, hogy minden ilyen esetben páros sok bástya áll fekete mezőn?*

**Megoldás.**

Ütésmentesen minden sorban és minden oszlopban pontosan egy bástya áll, tehát az elhelyezés egy $\sigma$ permutáció (az $i$-edik sorban a $\sigma(i)$-edik oszlopban áll bástya): **$8! = 40\,320$.**

**Igaz, hogy páros sok bástya áll fekete mezőn.** Színezzük a táblát úgy, hogy az $(i, j)$ mező fekete $\iff i + j$ páros (az a1 mező fekete). Mivel
$$\sum_{i=1}^{8}(i + \sigma(i)) = 2(1 + \dots + 8) = 72$$
páros, a páratlan $i + \sigma(i)$ összegek száma páros, azaz páros sok bástya áll fehér mezőn. Mivel összesen 8 bástya van, a fekete mezőn állók száma is páros. $\blacksquare$

::: elmelet
**Elméleti háttér — bijekció permutációkkal és paritás.** Az ütésmentes bástyaelhelyezések kölcsönösen egyértelműen megfelelnek a $\{1, \dots, 8\}$ permutációinak, mert minden sorban és oszlopban pontosan egy bástya áll. A paritásos állításnál **invariánst** keresünk: az $\sum_i (i + \sigma(i))$ összeg bármely $\sigma$-ra ugyanaz ($2 \cdot 36$), mert $\sigma$ bijekció, így $\sum_i \sigma(i) = \sum_i i$. Páros sok páratlan tag összege páros — ebből következik, hogy a „rossz színű” mezők száma páros.
:::

## 12. feladat

Hányféleképpen tudunk 25 darab 10 Ft-ost szétosztani 5 gyerek között, ha a pénzérméket megkülönböztetjük? És ha csak az számít, hogy ki mennyi pénzt kap?

**Megoldás.**

- **Megkülönböztetett érmék:** minden érme 5 gyerek közül kerül valakihez: **$5^{25}$.**
- **Csak az összeg számít:** $x_1 + \dots + x_5 = 25$ nemnegatív egész megoldásai: **$\binom{25 + 4}{4} = \binom{29}{4} = 23\,751$.**

::: elmelet
**Elméleti háttér — megkülönböztethető és egyforma tárgyak szétosztása.** $k$ *különböző* tárgy szétosztása $n$ ember között $n^k$-féle (minden tárgyra független választás: kié lesz) — ez a $[k] \to [n]$ függvények száma. $k$ *egyforma* tárgy esetén csak a darabszámok számítanak, ez az $x_1 + \dots + x_n = k$ egyenlet nemnegatív egész megoldásainak száma, vagyis ismétléses kombináció: $\binom{k + n - 1}{n - 1}$.
:::

## 13. feladat

Hányféleképpen írhatjuk be az $1, 2, \dots, 8$ számokat a relációs jelek közé a vonalakra?
$$\_\_ < \_\_ < \_\_ < \_\_ > \_\_ > \_\_ > \_\_ > \_\_$$

**Megoldás.**

$\_ < \_ < \_ < \_ > \_ > \_ > \_ > \_$: a negyedik helyen álló szám mindegyik másiknál nagyobb (a bal oldaliaknál a növekedés, a jobb oldaliaknál a csökkenés miatt), tehát az a $8$. A maradék 7 számból kiválasztjuk, melyik 3 kerül balra – ezek sorrendje (növekvő) és a jobb oldali 4 sorrendje (csökkenő) már kötött. **$\binom73 = 35$.**

::: elmelet
**Elméleti háttér — szerkezeti megfigyelés, majd kiválasztás.** Egy feltételrendszert gyakran úgy számolunk le, hogy először kiderítjük, mi van *kényszerítve* (itt: a „csúcs” helyén csak a legnagyobb szám állhat), aztán észrevesszük, hogy a maradék elrendezést egy *halmaz kiválasztása* egyértelműen meghatározza (a monotonitás miatt a sorrend már kötött). Így a feladat egy $\binom{n}{k}$-ra vezet.
:::

## 14. feladat

A $8 \times 8$-as sakktábla bal alsó sarkából hányféleképpen tudunk felmenni a jobb felső sarokba, feltéve, hogy mindig csak jobbra vagy felfelé léphetünk egy mezőt?

**Megoldás.**

A bal alsó mezőről a jobb felsőre 7 jobbra és 7 felfelé lépés kell, tetszőleges sorrendben: **$\binom{14}{7} = 3432$.**

::: elmelet
**Elméleti háttér — rácsutak.** Egy jobbra/felfelé lépő út $(0,0)$-ból $(a, b)$-be pontosan $a$ jobbra és $b$ felfelé lépésből áll, és az utat egyértelműen meghatározza, hogy az $a + b$ lépés közül melyik $a$ a jobbra lépés. A bijekció-elv szerint az utak száma $\binom{a+b}{a}$. (Egy $8 \times 8$-as táblán a mezőközéppontok között $a = b = 7$.)
:::

## 15. feladat

Hány olyan 7 jegyű telefonszám van, amelyben valamely két szomszédos jegy megegyezik?

**Megoldás.**

Összesen $10^7$ hétjegyű telefonszám van (a $0$ is lehet első jegy). Azok, ahol semelyik két szomszédos jegy nem egyezik: az első jegy $10$-féle, minden további $9$-féle (az előzőtől különböző): $10 \cdot 9^6 = 5\,314\,410$. A keresett szám a komplementer:
$$10^7 - 10 \cdot 9^6 = 4\,685\,590.$$

::: elmelet
**Elméleti háttér — „dobjuk ki a rosszat” (komplementer).** Ha a „valahol teljesül” típusú feltételt nehéz számolni (több hely, átfedések), számoljuk a komplementerét: „sehol sem teljesül”. Ez itt független választással megy (minden jegy az előzőtől különböző: $9$-féle), és $|\text{jó}| = |\text{összes}| - |\text{rossz}|$.
:::

## 16. feladat

Hány $f : \{1, 2, \dots, m\} \to \{1, 2, \dots, n\}$ szigorúan monoton növő függvény van? És hány monoton növő?

**Megoldás.**

- **Szigorúan monoton növő:** az $f$ értékkészlete egy $m$ elemű részhalmaza $\{1, \dots, n\}$-nek, és ez $f$-et egyértelműen meghatározza: **$\binom nm$** (ha $m > n$, akkor $0$).
- **Monoton növő:** az $f(1) \le f(2) \le \dots \le f(m)$ sorozat egy $m$ elemű multihalmaz $\{1, \dots, n\}$-ből: **$\binom{n + m - 1}{m}$.** (Vagy: $g(i) = f(i) + i - 1$ szigorúan növő $\{1, \dots, m\} \to \{1, \dots, n + m - 1\}$ függvény.)

::: elmelet
**Elméleti háttér — monoton függvények mint (multi)halmazok.** Egy szigorúan növő $f\colon [m] \to [n]$ függvényt egyértelműen meghatároz az értékkészlete (az elemeket csak növő sorrendben lehet felsorolni), ezért $\binom nm$ van. Gyengén növő függvényeknél az értékek ismétlődhetnek: ez egy $m$ elemű *multihalmaz* $[n]$-ből, vagyis ismétléses kombináció. Az eltolásos bijekció ($g(i) = f(i) + i - 1$) a két esetet kapcsolja össze: a gyenge egyenlőtlenségeket szigorúvá „húzza szét”.
:::

## 17. feladat

Egy $K$ konvex húszszögről tudjuk, hogy $K$ semelyik belső pontján át sem halad $K$-nak kettőnél több átlója. Hány pontban metszik egymást $K$ átlói?

**Megoldás.**

Konvex sokszögben két átló pontosan akkor metszi egymást belső pontban, ha végpontjaik négy különböző csúcsot alkotnak, és ezek az átlók a négy csúcs által meghatározott konvex négyszög átlói. Így minden 4 csúcs pontosan egy metszéspontot ad, és mivel egy ponton legfeljebb két átló megy át, különböző csúcsnégyesek különböző pontokat adnak: **$\binom{20}{4} = 4845$.**

::: elmelet
**Elméleti háttér — kettős leszámlálás bijekcióval.** Konvex sokszögben két átló pontosan akkor metszi egymást belül, ha négy különböző végpontjuk váltakozva helyezkedik el a kerületen; adott négy csúcs pontosan egy ilyen átlópárt határoz meg (a négyszög két átlóját). A feltétel (egy ponton legfeljebb két átló) garantálja, hogy különböző csúcsnégyesek különböző pontokat adnak, vagyis a metszéspontok és a csúcsnégyesek között bijekció van.
:::

## 18. feladat

Egy jótündér elárulja nekünk, hogy a következő ötöslottó-húzáson nem lesz két szomszédos kihúzott szám. Legalább hány szelvényt kell vennünk, ha biztosan nyerni akarunk?

**Megoldás.**

(Ötöslottó: 5 számot húznak 1 és 90 között. Feltesszük, hogy a „biztos nyerés" az öttalálatost jelenti, ezért minden lehetséges húzásra kell egy-egy szelvény.)

Az $a_1 < a_2 < \dots < a_5$ számok közül semelyik kettő sem szomszédos, azaz $a_{i+1} - a_i \ge 2$. A $b_i = a_i - (i - 1)$ transzformáció bijekció ezek és az $1 \le b_1 < \dots < b_5 \le 86$ ötösök között. **Legalább $\binom{86}{5} = 34\,826\,302$ szelvény kell** (ennyi elég is: minden lehetséges húzásra egy-egy).

::: elmelet
**Elméleti háttér — „hézagos” kiválasztás eltolással.** Az $\{1, \dots, m\}$-ből választott, páronként nem szomszédos $k$ elemű halmazok száma $\binom{m - k + 1}{k}$. Bijekció: $a_1 < \dots < a_k$, $a_{i+1} - a_i \ge 2$ $\mapsto$ $b_i = a_i - (i - 1)$; a $b_i$-k szigorúan nőnek, és $1 \le b_i \le m - k + 1$, és az inverz $a_i = b_i + (i-1)$ visszaállítja a hézagokat.
:::

## 19. feladat

Hány részre osztja a síkot $n$ általános helyzetű egyenes?

**Megoldás.**

Legyen $R_n$ a tartományok száma. $R_0 = 1$. Az $n$-edik egyenest az előző $n - 1$ egyenes (általános helyzet: nincs két párhuzamos, nincs három egy ponton átmenő) $n - 1$ különböző pontban metszi, ezek $n$ darabra vágják; mindegyik darab egy régi tartományt kettévág. Így $R_n = R_{n-1} + n$, és
$$R_n = 1 + (1 + 2 + \dots + n) = 1 + \frac{n(n+1)}{2} = \frac{n^2 + n + 2}{2}.$$

::: elmelet
**Elméleti háttér — rekurzió.** Nevezzük el a keresett mennyiséget ($R_n$), és vizsgáljuk meg, hogyan változik, ha egy új egyenest hozzáveszünk: az új egyenes annyi új tartományt hoz létre, ahány darabra a korábbi egyenesek felvágják (minden darab egy régi tartományt kettévág). Általános helyzetben ez $n$ darab, így $R_n = R_{n-1} + n$, amiből teleszkopikus összegzéssel (vagy indukcióval) adódik a zárt képlet.
:::

## 20. feladat (házi feladat)

Egy 4 személyes kártyajátékban az 52 lapos francia kártya összes lapját kiosztják 4 játékos között (mindenki 13 lapot kap). Az erős lapok ebben a játékban az összes pikk és az ászok. Akkor erős a kezünk, ha legalább 4 erős kártyalapunk van. Hányféleképpen lehet erős kezünk?

**Megoldás.**

Erős lap: 13 pikk + 3 nem pikk ász = **16 erős**, 36 gyenge lap. A kezünk (13 lap) akkor erős, ha legalább 4 erős lap van benne:
$$\sum_{k=4}^{13}\binom{16}{k}\binom{36}{13 - k} = \binom{52}{13} - \sum_{k=0}^{3}\binom{16}{k}\binom{36}{13 - k} = 398\,234\,651\,920.$$
(Ez az összes, $\binom{52}{13} = 635\,013\,559\,600$ lehetséges kéz kb. $62{,}7\%$-a.)

::: elmelet
**Elméleti háttér — esetszétválasztás és komplementer.** A kéz erős lapjainak száma szerint diszjunkt esetekre bontunk: pontosan $k$ erős lap $\binom{16}{k}\binom{36}{13-k}$-féleképpen (az erős és a gyenge lapokat egymástól függetlenül választjuk). A „legalább 4” esetet gyorsabb a komplementerből („legfeljebb 3”) számolni. Fontos, hogy az erős lapokat ne számoljuk kétszer: a pikk ász pikk is, ász is, ezért csak $13 + 3 = 16$ erős lap van (szita két halmazra).
:::

## 21. feladat (házi feladat)

Egy boltban 7 féle sört árulnak. Hányféleképpen vásárolhatunk, ha **a)** pontosan 30-at, **b)** legfeljebb 30-at, **c)** pontosan 30-at, de mindegyikből legalább 1-et akarunk venni?

**Megoldás.**

A $7$ sörfajtából vett darabszámok: $x_1 + \dots + x_7$, $x_i \ge 0$ (ismétléses kombináció).

a) Pontosan 30: $\binom{30 + 6}{6} = \binom{36}{6} = \mathbf{1\,947\,792}$.

b) Legfeljebb 30: vezessünk be egy 8. „nem vett" változót: $x_1 + \dots + x_8 = 30$, így $\binom{30 + 7}{7} = \binom{37}{7} = \mathbf{10\,295\,472}$.

c) Pontosan 30, mindegyikből legalább 1: $y_i = x_i - 1 \ge 0$, $\sum y_i = 23$: $\binom{23 + 6}{6} = \binom{29}{6} = \mathbf{475\,020}$.

::: elmelet
**Elméleti háttér — ismétléses kombináció és változócsere.** Az $x_1 + \dots + x_n = k$, $x_i \ge 0$ egyenlet megoldásainak száma $\binom{k + n - 1}{n - 1}$. Két fogás: „legfeljebb $k$” esetén egy **pótlólagos (slack) változó** egyenlőséget csinál az egyenlőtlenségből; „legalább $1$” esetén az $y_i = x_i - 1$ **eltolás** visszavezet a nemnegatív esetre.
:::

## 22. feladat (házi feladat)

Egy 12-szögnek hányféleképpen tudjuk 4 csúcsát kiválasztani, ha nem választhatunk szomszédos csúcsokat?

**Megoldás.**

Számozzuk a csúcsokat $1, \dots, 12$ körben. Egy egyenes vonalon (nem körben) $m$ pontból $k$ páronként nem szomszédosat $\binom{m - k + 1}{k}$-féleképpen választhatunk (az előző feladatbeli transzformációval).

- Ha az 1-es csúcsot választjuk: a 2-es és 12-es kiesik, a maradék 3 csúcsot a $3, \dots, 11$ egyenesből (9 pont) választjuk: $\binom{7}{3} = 35$.
- Ha az 1-es csúcsot nem választjuk: 4 csúcs a $2, \dots, 12$ egyenesből (11 pont): $\binom{8}{4} = 70$.

**Összesen $105$.** (Általános képlet: $\frac{n}{n - k}\binom{n-k}{k} = \frac{12}{8}\binom84 = 105$.)

::: elmelet
**Elméleti háttér — körből egyenes esetszétválasztással.** Körben az első és az utolsó elem is szomszédos, ezért a „hézagos” kiválasztás egyenesre vonatkozó képlete közvetlenül nem alkalmazható. Egy rögzített elem (az 1-es csúcs) szerint két diszjunkt esetre bontunk; mindkét esetben a kör „felvágódik” egy egyenessé, és arra már érvényes a $\binom{m - k + 1}{k}$ képlet.
:::

# Kombinatorika 1 – 2. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

## 23. feladat

Néhány feladat, hogy emlékezzünk a teljes indukcióra. *Az első ötre érdemes fejből emlékezni!*

a) $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$; b) $\sum_{i=1}^{n} i^2 = \frac{n(n+1)(2n+1)}{6}$.

c) $\sum_{i=1}^{n} i^3 = \left(\frac{n(n+1)}{2}\right)^2$, azaz $1^3 + 2^3 + \dots + n^3 = (1 + 2 + \dots + n)^2$.

d) $\sum_{i=1}^{n} 2i = n(n+1)$, azaz $2 + 4 + \dots + 2n = n(n+1)$; e) $\sum_{i=1}^{n} (2i - 1) = n^2$, azaz $1 + 3 + \dots + (2n - 1) = n^2$.

f) $\sum_{i=1}^{n} \frac{1}{i(i+1)} = \frac{n}{n+1}$, azaz $\frac{1}{1\cdot 2} + \frac{1}{2 \cdot 3} + \frac{1}{3 \cdot 4} + \dots + \frac{1}{n(n+1)} = \frac{n}{n+1}$.

g) $\sum_{k=1}^{n} k(k+1) = \frac{n(n+1)(n+2)}{3}$, azaz $1 \cdot 2 + 2 \cdot 3 + 3 \cdot 4 + \dots + n(n+1) = \frac{n(n+1)(n+2)}{3}$; h) $\sum_{k=1}^{n} k(k!) = (n+1)! - 1$.

**Megoldás.**

Mindegyiket teljes indukcióval: $n = 1$-re ellenőrizzük, majd az $n$-re feltett állításhoz hozzáadjuk az $(n+1)$-edik tagot.

a) $n = 1$: $1 = \frac{1 \cdot 2}{2}$. Lépés: $\frac{n(n+1)}{2} + (n + 1) = \frac{(n+1)(n+2)}{2}$.

b) $n = 1$: $1 = \frac{1 \cdot 2 \cdot 3}{6}$. Lépés: $\frac{n(n+1)(2n+1)}{6} + (n+1)^2 = \frac{(n+1)(2n^2 + 7n + 6)}{6} = \frac{(n+1)(n+2)(2n+3)}{6}$.

c) $n = 1$: $1 = 1$. Lépés: $\frac{n^2(n+1)^2}{4} + (n+1)^3 = \frac{(n+1)^2(n^2 + 4n + 4)}{4} = \frac{(n+1)^2(n+2)^2}{4}$.

d) $\sum_{i=1}^n 2i = 2 \cdot \frac{n(n+1)}{2} = n(n+1)$ (az a) részből; vagy indukcióval: $n(n+1) + 2(n+1) = (n+1)(n+2)$).

e) $n = 1$: $1 = 1^2$. Lépés: $n^2 + (2n + 1) = (n + 1)^2$.

f) $n = 1$: $\frac12 = \frac12$. Lépés: $\frac{n}{n+1} + \frac{1}{(n+1)(n+2)} = \frac{n(n+2) + 1}{(n+1)(n+2)} = \frac{(n+1)^2}{(n+1)(n+2)} = \frac{n+1}{n+2}$. (Teleszkopikusan is: $\frac{1}{i(i+1)} = \frac1i - \frac{1}{i+1}$.)

g) $n = 1$: $2 = \frac{1 \cdot 2 \cdot 3}{3}$. Lépés: $\frac{n(n+1)(n+2)}{3} + (n+1)(n+2) = \frac{(n+1)(n+2)(n+3)}{3}$.

h) $n = 1$: $1 = 2! - 1$. Lépés: $(n+1)! - 1 + (n+1)(n+1)! = (n+2)(n+1)! - 1 = (n+2)! - 1$. (Teleszkopikusan is: $k \cdot k! = (k+1)! - k!$.)

::: elmelet
**Elméleti háttér — teljes indukció.** Ha egy $P(n)$ állítás (1) igaz $n = 1$-re (**kezdőlépés**), és (2) minden $n$-re $P(n)$-ből következik $P(n+1)$ (**indukciós lépés**), akkor minden pozitív egész $n$-re igaz. Összegképleteknél az indukciós lépés mindig ugyanaz: $S_{n+1} = S_n + a_{n+1}$, és a feltevés szerinti zárt alakhoz hozzáadva az új tagot meg kell kapnunk a zárt alak $n+1$-es értékét. Alternatíva a **teleszkopikus összeg**: ha $a_i = b_{i+1} - b_i$ alakban írható, akkor $\sum_{i=1}^n a_i = b_{n+1} - b_1$ (f) és h) így is megy).
:::

## 24. feladat

Legalább hány diáknak kell egy osztályba járnia ahhoz, hogy biztosan legyen

a) olyan hónap, amelyben legalább 4 születésnap van? b) legalább két olyan hónap, amelyekben legalább 2 születésnap van?

**Megoldás.**

a) Skatulya-elv 12 hónappal: ha legfeljebb 36 diák van, előfordulhat, hogy minden hónapra pontosan 3 születésnap jut. **37 diák** esetén valamelyik hónapra legalább $\lceil 37/12 \rceil = 4$ jut.

b) **Nincs ilyen létszám.** Bármekkora osztályban előfordulhat, hogy mindenki ugyanabban a hónapban (pl. januárban) született; ekkor csak egyetlen hónapban van legalább 2 születésnap. (A „biztosan" a legrosszabb esetre vonatkozik, és ez a szélsőséges eloszlás bármely létszám mellett előfordulhat.)

::: elmelet
**Elméleti háttér — skatulyaelv és a „legrosszabb eset”.** A „legalább hány kell, hogy *biztosan*…” kérdésre a válasz: a legnagyobb olyan létszám, amelynél még **létezik** rossz eset, plusz egy. Ezért két dolgot kell megmutatni: (1) egy rossz konstrukciót a válasznál eggyel kisebb létszámra, (2) hogy a válasznál már nincs rossz eset (itt az általános skatulyaelv: $12$ skatulyába $12k$-nál több golyóból valahova legalább $k + 1$ jut). Ha minden létszámra van rossz eset, akkor nincs megfelelő létszám (b).
:::

## 25. feladat

Egy dobozban 15 piros, 25 sárga és 40 zöld golyó található. Becsukott szemmel legalább hány golyót kell kihúznunk ahhoz, hogy biztosan legyen a kihúzottak között

a) sárga golyó? b) három különböző színű golyó? c) három azonos színű golyó? d) húsz azonos színű golyó? e) két közvetlenül egymás után kihúzott zöld golyó?

**Megoldás.**

Összesen 15 piros, 25 sárga, 40 zöld, azaz 80 golyó. Mindig a legrosszabb esetet vizsgáljuk.

a) Sárga golyó: a legrosszabb esetben előbb az összes $15 + 40 = 55$ nem sárgát húzzuk ki: **56.**

b) Három különböző szín: a legrosszabb esetben a két legnagyobb színosztályt húzzuk ki teljesen ($25 + 40 = 65$): **66.**

c) Három azonos színű: legfeljebb $2 + 2 + 2 = 6$ golyó lehet úgy, hogy egyik színből sincs 3: **7.**

d) Húsz azonos színű: pirosból legfeljebb 15 van, sárgából és zöldből 19–19 húzható úgy, hogy egyikből sincs 20: $15 + 19 + 19 = 53$, tehát **54.**

e) **Nem biztosítható**, még mind a 80 golyót kihúzva sem: a 40 zöld és 40 nem zöld golyó húzható váltakozva (Z, N, Z, N, …), és ekkor soha nincs két egymás utáni zöld.

::: elmelet
**Elméleti háttér — a legrosszabb eset konstruálása.** „Biztosan” $\iff$ a legkedvezőtlenebb húzássorrendben is. A válasz = (a leghosszabb olyan húzássorozat hossza, amelyben a kívánt esemény még nem következik be) $+ 1$. Ehhez mindig két lépés kell: a leghosszabb „rossz” sorozat megadása, és annak belátása (általában skatulyaelvvel), hogy hosszabb rossz sorozat nincs. Ha a rossz sorozat az összes golyót felhasználhatja (e), akkor nincs megfelelő szám.
:::

## 26. feladat

a) Egy $10 \times 10$ méteres kertbe szeretnénk minél több gyümölcsfát ültetni oly módon, hogy bármely kettő távolsága legalább 5 m legyen. Hányat ültethetünk bele?

b) Egy $7 \times 7$ méteres kertbe szeretnénk minél több ribizlibokrot ültetni oly módon, hogy bármely kettő távolsága legalább 1 m legyen. Hányat ültethetünk bele? [Kivételes eset: Nem kell igazolni a megoldást, elég a helyes válasz!]

**Megoldás.**

a) **9 fa.** Elhelyezés: a $3 \times 3$-as rács pontjai $0$, $5$, $10$ m koordinátákkal – bármely kettő távolsága legalább 5 m. Több nem fér el: osszuk a kertet $9$ darab $\frac{10}{3} \times \frac{10}{3}$-as négyzetre; egy ilyen (zárt) négyzet átmérője $\frac{10\sqrt2}{3} \approx 4{,}71 < 5$, tehát mindegyikbe legfeljebb egy fa kerülhet.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.85,
  tree/.style={circle, draw=green!50!black, fill=green!35, inner sep=2.2pt, thick}
]
  \draw[step=1.1cm, dashed, black!50] (0,0) grid (3.3,3.3);
  \draw[very thick] (0,0) rectangle (3.3,3.3);
  \draw[<->, >=Stealth, red!75!black, thick] (0,0) -- node[midway, fill=white, inner sep=1pt, font=\tiny] {$\frac{10\sqrt{2}}{3} < 5$} (1.1,1.1);
  \foreach \x in {0, 1.65, 3.3} {
    \foreach \y in {0, 1.65, 3.3} {
      \node[tree] at (\x, \y) {};
    }
  }
  \node[below] at (1.65, -0.2) {\scriptsize $9$ darab $\frac{10}{3}\times\frac{10}{3}$-as rész (szaggatott) és a $9$ fa optimális elhelyezése ($5\text{ m}$-es rács)};
\end{tikzpicture}
\end{adjustbox}
\end{center}

b) **68 bokor** (a feladat szerint elég a válasz). A $8 \times 8 = 64$-es négyzetrácsnál jobb a háromszögrács: a sorok távolsága $\frac{\sqrt3}{2} \approx 0{,}866$ m, így $8 \cdot 0{,}866 \approx 6{,}93 \le 7$ miatt 9 sor fér el. A sorokban felváltva 8 bokor (a $0, 1, \dots, 7$ m helyeken) és 7 bokor (a $0{,}5;\ 1{,}5; \dots;\ 6{,}5$ m helyeken) áll. A szomszédos sorok bokrai pontosan 1 m-re vannak. Összesen $5 \cdot 8 + 4 \cdot 7 = 68$.

::: elmelet
**Elméleti háttér — geometriai skatulyaelv.** A felső becsléshez a síkidomot $k$ darab kisebb (zárt) részre bontjuk, amelyek **átmérője** (két pontjuk legnagyobb távolsága) kisebb a megkövetelt távolságnál: ekkor minden részbe legfeljebb egy pont kerülhet, így legfeljebb $k$ pont van. Az alsó becsléshez egy konkrét elrendezés kell. A kettő együtt adja a pontos maximumot. (Négyzet átmérője az átlója: $a\sqrt2$.)
:::

## 27. feladat

Lásd be a következő binomiális együtthatókkal kapcsolatos azonosságokat:

a) $\binom{n}{k} = \binom{n}{n-k}$; b) $\binom{n}{k} = \frac{n}{k}\binom{n-1}{k-1}$; c) $\binom{n}{k} + \binom{n}{k+1} = \binom{n+1}{k+1}$; d) $\binom{n}{m}\binom{m}{k} = \binom{n}{k}\binom{n-k}{m-k}$.

**Megoldás.**

Kombinatorikus (kettős leszámlálásos) bizonyítások egy $n$ elemű halmazon; algebrailag a $\binom nk = \frac{n!}{k!(n-k)!}$ képletből is azonnal adódnak.

a) Egy $k$ elemű részhalmaz kiválasztása egyenértékű a kimaradó $n - k$ elem kiválasztásával.

b) $k\binom nk = n\binom{n-1}{k-1}$: egy $k$ fős bizottságot választunk elnökkel. Előbb a bizottság, aztán az elnök: $\binom nk \cdot k$; előbb az elnök, aztán a többi $k - 1$ tag: $n\binom{n-1}{k-1}$. Átosztva $k$-val adódik az állítás.

c) $\binom nk + \binom{n}{k+1} = \binom{n+1}{k+1}$: egy $n + 1$ elemű halmaz $(k+1)$ elemű részhalmazai vagy tartalmazzák az utolsó elemet (ekkor a többi $k$-t $n$ elemből választjuk: $\binom nk$), vagy nem ($\binom{n}{k+1}$).

d) $\binom nm\binom mk = \binom nk\binom{n-k}{m-k}$: egy $m$ fős bizottságot és azon belül egy $k$ fős albizottságot választunk. Előbb a bizottság, majd az albizottság: bal oldal. Előbb az albizottság ($\binom nk$), majd a bizottság többi $m - k$ tagja a maradék $n - k$ emberből: jobb oldal.

::: elmelet
**Elméleti háttér — kettős leszámlálás.** Egy azonosság kombinatorikus bizonyítása: találunk egy halmazt, amelynek elemszáma a bal oldal az egyik számolási móddal, és a jobb oldal a másikkal. Tipikus fogások: komplementer (a), „bizottság elnökkel” (b: $k\binom nk = n\binom{n-1}{k-1}$), esetszétválasztás egy kitüntetett elem szerint (c: Pascal-szabály), két lépésben választás különböző sorrendben (d).
:::

## 28. feladat

a) Hányféleképpen lehet egy adott $n$ elemű halmaz egy $x$ elemét és egy $A$ részhalmazát kiválasztani úgy, hogy $x \in A$?

b) Hányféleképpen lehet egy adott $n$ elemű halmaznak egy $A$ és egy $B$ részhalmazát kiválasztani úgy, hogy $A \subseteq B$?

**Megoldás.**

a) **$n \cdot 2^{n-1}$.** Előbb $x$-et választjuk ($n$-féle), majd $A$-t, amely $x$-et tartalmazza – a többi $n - 1$ elemről szabadon döntünk: $2^{n-1}$. (A másik sorrendben: $\sum_k k\binom nk$, így $\sum_k k\binom nk = n2^{n-1}$.)

b) **$3^n$.** Minden elemről háromféle döntés: $A$-ban van (és így $B$-ben is), $B \setminus A$-ban van, vagy $B$-n kívül van.

::: elmelet
**Elméleti háttér — kettős leszámlálás és „háromállapotú” döntések.** a) A párokat kétféle sorrendben választva $\sum_k k\binom nk = n\,2^{n-1}$ adódik. b) Egy $A \subseteq B \subseteq [n]$ pár minden elemhez az „$A$-ban”, „$B \setminus A$-ban”, „$B$-n kívül” címkék egyikét rendeli, és fordítva, minden ilyen címkézés pontosan egy párt ad: ez bijekció a $[n] \to \{1,2,3\}$ függvényekkel, így $3^n$. (Ugyanez binomiális tétellel: $\sum_k \binom nk 2^k = 3^n$.)
:::

## 29. feladat

Egy két méter oldalú, négyzet alakú céltáblába belelövünk 5 golyót. Mutassuk meg, hogy lesz két olyan lyuk, amelyek távolsága legfeljebb 1,5 méter! Állíthatunk-e ennél erősebbet is?

**Megoldás.**

Osszuk a $2 \times 2$-es céltáblát négy $1 \times 1$-es négyzetre. Az 5 lyuk közül a skatulya-elv szerint kettő ugyanabba a (zárt) kis négyzetbe esik, és ezek távolsága legfeljebb a kis négyzet átlója, $\sqrt2 \approx 1{,}414 \le 1{,}5$ m.

**Erősebb állítás:** mindig van két lyuk legfeljebb $\sqrt2$ m távolságra, és ez **éles**: a négy sarok és a középpont esetén a legkisebb távolság pontosan $\sqrt2$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=red!80!black, fill=red!25, inner sep=2pt, thick}
]
  \draw[dashed, black!55] (1.3, 0) -- (1.3, 2.6);
  \draw[dashed, black!55] (0, 1.3) -- (2.6, 1.3);
  \draw[very thick] (0, 0) rectangle (2.6, 2.6);
  \node[pt] (c1) at (0, 0) {};
  \node[pt] (c2) at (2.6, 0) {};
  \node[pt] (c3) at (2.6, 2.6) {};
  \node[pt] (c4) at (0, 2.6) {};
  \node[pt] (m) at (1.3, 1.3) {};
  \draw[<->, >=Stealth, blue!75!black, thick] (c1) -- node[midway, below right, inner sep=1pt, font=\scriptsize] {$\sqrt{2}\text{ m}$} (m);
  \node[below] at (1.3, -0.25) {\scriptsize $4$ darab $1\times 1\text{ m}$-es skatulya és az éles $5$ pontos elrendezés};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — skatulyaelv területfelosztással.** $5$ pont $4$ részre: valamelyik részbe kettő jut (skatulyaelv). Ha minden rész átmérője legfeljebb $d$, akkor ez a két pont legfeljebb $d$ távolságra van. Az állítás **élességét** egy konkrét ellenpélda mutatja (itt az öt pont, amelynél a minimális távolság pontosan $\sqrt2$), tehát $\sqrt2$-nél kisebb korlát nem bizonyítható.
:::

## 30. feladat

Legfeljebb hány természetes szám adható meg úgy, hogy semelyik kettő különbsége ne legyen osztható 153-mal?

**Megoldás.**

Két szám különbsége pontosan akkor osztható 153-mal, ha ugyanaz a maradékuk 153-mal osztva. Tehát a számoknak páronként különböző maradékúnak kell lenniük, és csak 153 maradék van: **legfeljebb 153 szám** adható meg, pl. $0, 1, \dots, 152$.

::: elmelet
**Elméleti háttér — maradékosztályok mint skatulyák.** $m \mid a - b \iff a \equiv b \pmod m$, vagyis $a$ és $b$ maradéka $m$-mel osztva azonos. A maradékosztályok ($m$ darab) a skatulyák: ha $m$-nél több szám van, kettő ugyanabba az osztályba esik. A maximum tehát $m$, amit egy teljes maradékrendszer el is ér.
:::

## 31. feladat

a) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy semelyik kettő ne legyen relatív prím?

b) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy bármely 3 között legyen 2, amelyek nem relatív prímek?

c) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy ne legyen köztük kettő, hogy egyik osztja a másikat?

d) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy ne legyen közöttük három különböző szám $x$, $y$ és $z$, amelyekre teljesül $x + y = z$?

**Megoldás.**

a) **60.** Az összes páros szám ($2, 4, \dots, 120$) megfelel: bármely kettő legnagyobb közös osztója legalább 2. Több nem lehet: az $(1, 2), (3, 4), \dots, (119, 120)$ 60 pár mindegyike két szomszédos, tehát relatív prím számból áll, így mindegyik párból legfeljebb egyet választhatunk.

b) **80.** Választás: az összes páros szám (60 db) és a 3 páratlan többszörösei ($3, 9, 15, \dots, 117$; 20 db). Bármely 3 kiválasztott közül kettő ugyanabba az osztályba esik, és azoknak közös osztója a 2, illetve a 3.

Több nem lehet: osszuk az $1, \dots, 120$ számokat 20 blokkra: $\{6k+1, \dots, 6k+6\}$. Egy blokkban a következő hármasok páronként relatív prímek: $\{6k+1, 6k+2, 6k+3\}$, $\{6k+3, 6k+4, 6k+5\}$, $\{6k+1, 6k+2, 6k+5\}$ (szomszédos számok relatív prímek; két páratlan szám, amelyek különbsége 2 vagy 4, relatív prím; $6k+2$ és $6k+5$ különbsége 3, és $3 \nmid 6k+5$). Ha egy blokkból 5 számot választanánk, akkor a kimaradó szám az első két hármas mindegyikében benne kellene legyen, tehát az $6k+3$ volna – de akkor a harmadik hármas teljesen ki van választva. Tehát blokkonként legfeljebb 4 szám, összesen legfeljebb 80.

c) **60.** A $61, \dots, 120$ számok közül egyik sem osztja a másikat (a legkisebb valódi többszörös $2 \cdot 61 > 120$). Több nem lehet: minden szám egyértelműen $2^a \cdot m$ alakú, $m$ páratlan; a 60 páratlan $m \in \{1, 3, \dots, 119\}$ szerint 60 „lánc" ($m, 2m, 4m, \dots$) keletkezik, és egy láncon belül bármely két szám közül az egyik osztja a másikat – tehát láncönként legfeljebb egyet választhatunk.

d) **61.** A $60, 61, \dots, 120$ számok (61 db) megfelelnek: két különböző közülük összege legalább $60 + 61 = 121 > 120$. Több nem lehet: legyen $M$ a választott legnagyobb szám. Az $\{k, M - k\}$ párok ($1 \le k < \frac M2$) mindegyikéből legfeljebb egy választható (különben $k + (M - k) = M$ három különböző számmal). Ha $M$ páros, az $1, \dots, M - 1$ számok $\frac M2 - 1$ párra és az $\frac M2$ számra oszlanak, így legfeljebb $\frac M2$ választható közülük, $M$-mel együtt $\frac M2 + 1 \le 61$. Ha $M$ páratlan, $\frac{M - 1}{2}$ pár van, így legfeljebb $\frac{M-1}{2} + 1 \le 60$.

::: elmelet
**Elméleti háttér — szélsőérték-feladatok skatulyaelvvel.** Minden ilyen feladat két részből áll: egy **konstrukció** (alsó becslés) és egy **felosztás** (felső becslés): az alaphalmazt olyan „skatulyákra” bontjuk, amelyek mindegyikéből legfeljebb $c$ elem választható; ha $s$ skatulya van, legfeljebb $cs$ elem. a) skatulya: szomszédos számok párja (relatív prímek); b) hatos blokkok, ahol páronként relatív prím hármasok miatt legfeljebb $4$ választható; c) láncok $m, 2m, 4m, \dots$ (oszthatósági láncon belül bármely kettő összehasonlítható); d) az $\{k, M-k\}$ párok. Ha a konstrukció és a felső korlát egyezik, megvan a maximum.
:::

## 32. feladat

Lásd be a következő binomiális együtthatókkal kapcsolatos azonosságokat:

a) $\binom{k}{k} + \binom{k+1}{k} + \dots + \binom{n}{k} = \binom{n+1}{k+1}$; b) $\binom{n}{0}\binom{m}{k} + \binom{n}{1}\binom{m}{k-1} + \dots + \binom{n}{k}\binom{m}{0} = \binom{n+m}{k}$.

**Megoldás.**

a) $\binom kk + \binom{k+1}{k} + \dots + \binom nk = \binom{n+1}{k+1}$ („hokiütő-azonosság"): az $\{1, \dots, n + 1\}$ halmaz $(k+1)$ elemű részhalmazait legnagyobb elemük szerint osztályozzuk. Ha a legnagyobb elem $m + 1$ ($k \le m \le n$), akkor a többi $k$ elemet az $\{1, \dots, m\}$-ből választjuk: $\binom mk$.

b) Vandermonde-azonosság: $n$ férfi és $m$ nő közül $k$ főt választunk: $\binom{n+m}{k}$. A választottak között lévő férfiak száma $i$ szerint osztályozva: $\binom ni\binom{m}{k - i}$, ezek összege a bal oldal.

::: elmelet
**Elméleti háttér — osztályozás egy paraméter szerint.** Mindkét azonosság úgy jön ki, hogy a jobb oldal által számolt halmazt (részhalmazok) diszjunkt osztályokra bontjuk egy természetes paraméter szerint: a) a legnagyobb elem értéke, b) a kiválasztott „férfiak” száma. Az osztályok elemszámainak összege a bal oldal (esetszétválasztás).
:::

## 33. feladat

$\binom{n}{0}^2 + \binom{n}{1}^2 + \dots + \binom{n}{n}^2 = ?$

**Megoldás.**

$\binom ni = \binom{n}{n-i}$ miatt a 32. b) azonosság $m = k = n$ esetével:
$$\sum_{i=0}^n\binom ni^2 = \sum_{i=0}^n\binom ni\binom{n}{n-i} = \binom{2n}{n}.$$

::: elmelet
**Elméleti háttér — Vandermonde-azonosság speciális esete.** $\binom ni = \binom{n}{n-i}$ (szimmetria) után a bal oldal $\sum_i \binom ni\binom{n}{n-i}$, ami $n + n$ elemből $n$ választása az első csoportból választottak száma szerint osztályozva. Kombinatorikusan: $n$ fiúból és $n$ lányból $n$ fős csapat; ha $i$ fiú van benne, a fiúkat $\binom ni$-, a lányokat $\binom{n}{n-i}$-féleképpen választjuk.
:::

## 34. feladat

Maximum hány huszárt helyezhetünk el a sakktáblán úgy, hogy semelyik kettő ne üsse egymást?

**Megoldás.**

**32 huszár.** Ha az összes huszárt azonos színű mezőkre (pl. a 32 fehér mezőre) tesszük, egyik sem üti a másikat, mert a huszár lépése mindig ellenkező színű mezőre visz.

Több nem lehet: osszuk a táblát nyolc $2 \times 4$-es téglalapra. Egy $2 \times 4$-es téglalap 8 mezője 4 párba rendezhető úgy, hogy minden pár egymástól egy huszárlépésnyire legyen (sorok $1, 2$, oszlopok $1..4$): $(1,1)$–$(2,3)$, $(1,2)$–$(2,4)$, $(1,3)$–$(2,1)$, $(1,4)$–$(2,2)$. Így a tábla 32 ilyen párra bomlik, és minden párban legfeljebb egy huszár állhat.

::: elmelet
**Elméleti háttér — párosítás mint felső korlát.** Ha a táblát (a gráf csúcsait) diszjunkt „ütő párokra” tudjuk bontani, akkor minden párból legfeljebb egy huszár választható, így a maximum legfeljebb a párok száma. A konstrukció a színezésre épül: a huszár mindig ellenkező színű mezőre lép, tehát az egyszínű mezők halmaza ütésmentes. A két becslés egyezése adja a pontos választ.
:::

## 35. feladat (házi feladat)

Adj zárt formulát az alábbi összegre, és kettős leszámlálás módszerével igazold az azonosságot: $\displaystyle\sum_{k=1}^{n} k \cdot 2^{k-1} \cdot \binom{n}{k}$.

**Megoldás.**

**Zárt formula:** $\displaystyle\sum_{k=1}^{n}k \cdot 2^{k-1}\binom nk = n \cdot 3^{n-1}$.

**Kettős leszámlálás.** Számoljuk meg azokat a $(B, x, A)$ hármasokat, ahol $A \subseteq \{1, \dots, n\}$ egy bizottság, $x \in A$ az elnöke, és $B \subseteq A \setminus \{x\}$ egy albizottság.

- Ha előbb az $|A| = k$ elemű bizottságot választjuk ($\binom nk$), majd az elnököt ($k$), majd a maradék $k - 1$ tag közül az albizottságot ($2^{k-1}$): a bal oldalt kapjuk.
- Ha előbb az elnököt választjuk ($n$), majd a többi $n - 1$ ember mindegyikéről eldöntjük, hogy kívül van, a bizottságban van, de az albizottságban nem, vagy az albizottságban is benne van ($3^{n-1}$): a jobb oldalt kapjuk.

(Ellenőrzés: $n = 2$-re $1 \cdot 1 \cdot 2 + 2 \cdot 2 \cdot 1 = 6 = 2 \cdot 3$.)

::: elmelet
**Elméleti háttér — kettős leszámlálás „háromállapotú” címkézéssel.** Egy összeget úgy azonosítunk, hogy a tagjait egy halmaz osztályainak elemszámaként értelmezzük ($\binom nk$: bizottság, $k$: elnök, $2^{k-1}$: albizottság), majd ugyanazt a halmazt más sorrendben számoljuk meg. Az elnök kiválasztása után minden további ember három állapot egyikében van — ez adja a $3^{n-1}$ tényezőt.
:::

## 36. feladat (házi feladat)

Mivel lesz egyenlő az alábbi kifejezés? A választ a kettős leszámlálás módszerével igazoljuk!
$$\binom{n-1}{k-2} + 2 \cdot \binom{n-1}{k-1} + \binom{n-1}{k} = \ ?$$

**Megoldás.**

$$\binom{n-1}{k-2} + 2\binom{n-1}{k-1} + \binom{n-1}{k} = \binom{n+1}{k}.$$
**Kettős leszámlálás:** egy $n + 1$ elemű halmaz – $n - 1$ „közönséges" elem és két kitüntetett elem, $a$ és $b$ – $k$ elemű részhalmazait számoljuk. Aszerint osztályozva, hogy a kitüntetett elemek közül hány van benne:

- $a$ és $b$ is benne van: a többi $k - 2$ elem $\binom{n-1}{k-2}$-féle;
- pontosan az egyik ($2$-féle): $2\binom{n-1}{k-1}$;
- egyik sincs benne: $\binom{n-1}{k}$.

(Algebrailag ez a Pascal-azonosság kétszeri alkalmazása.)

::: elmelet
**Elméleti háttér — esetszétválasztás kitüntetett elemek szerint.** A Pascal-szabály általánosítása: ha az alaphalmazban kijelölünk néhány elemet, a $k$ elemű részhalmazok a kijelölt elemekből tartalmazott rész szerint diszjunkt osztályokra bomlanak. Két kijelölt elem esetén az osztályok súlya $1, 2, 1$ — ezek a $(1 + x)^2$ együtthatói, ezért algebrailag ez a $(1+x)^{n+1} = (1+x)^{n-1}(1+x)^2$ összefüggés.
:::

## 37. feladat (házi feladat)

Egy szabályos húszszög csúcsai mind kékre vagy pirosra vannak festve. A piros csúcsok száma 9, a kék csúcsok száma 11. Bizonyítsuk be, hogy találhatunk három kék csúcsot úgy, hogy azok derékszögű háromszöget alkotnak!

**Megoldás.**

Egy körbe írt háromszög akkor és csak akkor derékszögű, ha egyik oldala a kör átmérője (Thalész-tétel és megfordítása). A szabályos 20-szög csúcsai 10 átellenes párt (átmérőt) alkotnak. A 11 kék csúcs a skatulya-elv szerint nem fér el úgy, hogy minden párból legfeljebb egy legyen kék: **van olyan átmérő, amelynek mindkét végpontja kék.** Ehhez bármely harmadik kék csúcsot (van még 9) hozzávéve a Thalész-tétel szerint derékszögű háromszöget kapunk. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  bluept/.style={circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt, thick},
  redpt/.style={circle, draw=red!80!black, fill=red!25, inner sep=1.6pt}
]
  \draw[black!30] (0,0) circle (1.6cm);
  \foreach \k in {0, 18, ..., 162} {
    \draw[dashed, black!25] (\k:1.6) -- (\k+180:1.6);
  }
  \fill[blue!10] (18:1.6) -- (198:1.6) -- (108:1.6) -- cycle;
  \draw[very thick, blue!80!black] (18:1.6) -- (198:1.6) -- (108:1.6) -- cycle;
  \foreach \k in {18, 36, 54, 90, 108, 126, 162, 198, 234, 288, 324} {
    \node[bluept] at (\k:1.6) {};
  }
  \foreach \k in {0, 72, 144, 180, 216, 252, 270, 306, 342} {
    \node[redpt] at (\k:1.6) {};
  }
  \node[below] at (0, -1.85) {\scriptsize $10$ átmérő (skatulya): $11$ kék csúcsból legalább egy átmérő mindkét végpontja kék};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Thalész-tétel és skatulyaelv.** Egy körbe írt háromszög pontosan akkor derékszögű, ha egyik oldala átmérő. Szabályos $2m$-szögben a csúcsok $m$ átellenes párba (átmérőbe) rendeződnek: ezek a skatulyák. $m$-nél több kék csúcsból valamelyik párba kettő jut — ez egy kék átmérő, és bármely további kék csúcs vele derékszögű háromszöget alkot.
:::

# Kombinatorika 1 – 3. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

## 38. feladat

Bizonyítsd be, hogy két egymás után következő Fibonacci-szám ($F_n$ és $F_{n+1}$) mindig relatív prím!

**Megoldás.**

Jelölés: $F_0 = 0$, $F_1 = F_2 = 1$, $F_{n+1} = F_n + F_{n-1}$.

Az euklideszi algoritmus egy lépése szerint $(a, b) = (a - b, b)$. Így
$$(F_{n+1}, F_n) = (F_{n+1} - F_n, F_n) = (F_{n-1}, F_n) = \dots = (F_2, F_1) = (1, 1) = 1.$$
Indukcióval: $(F_2, F_1) = 1$. Ha $d \mid F_{n+1}$ és $d \mid F_n$, akkor $d \mid F_{n+1} - F_n = F_{n-1}$, tehát $d \mid (F_n, F_{n-1}) = 1$. $\blacksquare$

::: elmelet
**Elméleti háttér — az euklideszi algoritmus invarianciája.** A legnagyobb közös osztó nem változik, ha az egyik számból kivonjuk a másikat: $(a, b) = (a - b, b)$, mert $a$ és $b$ közös osztói pontosan $a - b$ és $b$ közös osztói. A Fibonacci-rekurzió $F_{n+1} - F_n = F_{n-1}$ éppen egy ilyen kivonás, így az euklideszi algoritmus a Fibonacci-sorozaton „visszafelé lépked”, és végül $(1, 1) = 1$-hez ér.
:::

## 39. feladat

Egy $n$ emeletes ház emeleteit hányféleképpen színezhetjük ki a piros és kék színekkel úgy, hogy ne legyen két szomszédos emelet piros?

**Megoldás.**

**$F_{n+2}$ féleképpen.**

Legyen $a_n$ a jó színezések száma. A legfelső emelet szerint két eset van:

- **kék:** az alatta levő $n - 1$ emelet tetszőleges jó színezés, $a_{n-1}$ lehetőség;
- **piros:** az alatta levő kék, alatta pedig $n - 2$ emelet tetszőleges jó színezése, $a_{n-2}$ lehetőség.

Így $a_n = a_{n-1} + a_{n-2}$, $a_1 = 2$, $a_2 = 3$ (PK, KP, KK). Ez a Fibonacci-sorozat eltolva: $a_1 = F_3$, $a_2 = F_4$, tehát $a_n = F_{n+2}$.

::: elmelet
**Elméleti háttér — rekurzió esetszétválasztással.** Ha egy feltétel csak szomszédos elemekre vonatkozik, a szélső elem állapota szerint bontunk esetekre: a maradék rész egy kisebb, ugyanilyen típusú feladat. Így kapunk lineáris rekurziót. Ha a rekurzió és a kezdőértékek megegyeznek egy ismert sorozatéval (indexeltolással), akkor — mivel egy másodrendű rekurziót az első két tag egyértelműen meghatároz — a két sorozat azonos.
:::

## 40. feladat

Mutassuk meg, hogy tetszőleges $1 < m$ egész számra a Fibonacci-sorozat tagjainak $m$-mel vett osztási maradékai periodikus sorozatot alkotnak!

**Megoldás.**

Legyen $r_n = F_n \bmod m$. A sorozatot egy szomszédos pár egyértelműen meghatározza mindkét irányban:

- előre: $r_{n+1} \equiv r_n + r_{n-1}$;
- visszafelé: $r_{n-1} \equiv r_{n+1} - r_n \pmod m$.

Az $(r_n, r_{n+1})$ párok legfeljebb $m^2$ különböző értéket vehetnek fel. A skatulya-elv szerint van $i < j$, hogy $(r_i, r_{i+1}) = (r_j, r_{j+1})$. Előre lépve ebből $r_{n} = r_{n + (j - i)}$ minden $n \ge i$-re. Visszafelé lépve ugyanez $n < i$-re is igaz. Tehát a sorozat $p = j - i$ szerint periodikus, mégpedig rögtön az elejétől (tisztán periodikus). $\blacksquare$

(Például mod 2 a maradékok $0, 1, 1, 0, 1, 1, \dots$, a periódus 3.)

::: elmelet
**Elméleti háttér — skatulyaelv véges állapottérben.** Egy sorozat, amelynek minden tagját az előző $r$ tag egyértelműen meghatározza, és amelynek tagjai véges halmazból (itt $\mathbb{Z}_m$) valók, véges sok „állapotot” vehet fel (itt $m^2$ szomszédos párt). A skatulyaelv szerint valamikor egy állapot ismétlődik, és onnantól a sorozat ismétlődik. Ha a lépés **visszafelé is egyértelmű** (itt $r_{n-1} = r_{n+1} - r_n$), akkor az ismétlődés a sorozat elejére is visszaterjed: a sorozat tisztán periodikus.
:::

## 41. feladat

Mutasd meg, hogy

a) $F_n^2 - F_{n+1}F_{n-1} = (-1)^{n+1}$.

b) $F_1 + F_2 + \dots + F_n = F_{n+2} - 1$.

c) $F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1}$.

**Megoldás.**

Mindhármat $n$ szerinti indukcióval bizonyítjuk.

a) $n = 1$: $F_1^2 - F_2 F_0 = 1 - 0 = 1 = (-1)^2$. Lépés ($F_{n+2} = F_{n+1} + F_n$, $F_{n+1} - F_n = F_{n-1}$):
$$F_{n+1}^2 - F_{n+2}F_n = F_{n+1}^2 - F_{n+1}F_n - F_n^2 = F_{n+1}(F_{n+1} - F_n) - F_n^2 = F_{n+1}F_{n-1} - F_n^2 = -(-1)^{n+1} = (-1)^{n+2}.$$

b) $n = 1$: $F_1 = 1 = F_3 - 1$. Lépés: $(F_{n+2} - 1) + F_{n+1} = F_{n+3} - 1$.

c) $n = 1$: $F_1^2 = 1 = F_1 F_2$. Lépés: $F_n F_{n+1} + F_{n+1}^2 = F_{n+1}(F_n + F_{n+1}) = F_{n+1}F_{n+2}$.

(A c) rész szemléletesen: az $F_1 \times F_1, F_2 \times F_2, \dots, F_n \times F_n$ négyzetek kirakják az $F_n \times F_{n+1}$-es téglalapot.) $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.55]
  \draw[thick, fill=blue!10] (0,0) rectangle (1,1) node[midway, font=\tiny] {$1^2$};
  \draw[thick, fill=red!10] (1,0) rectangle (2,1) node[midway, font=\tiny] {$1^2$};
  \draw[thick, fill=green!12] (0,1) rectangle (2,3) node[midway, font=\scriptsize] {$2^2$};
  \draw[thick, fill=yellow!18] (2,0) rectangle (5,3) node[midway, font=\small] {$3^2$};
  \draw[thick, fill=orange!15] (0,3) rectangle (5,8) node[midway] {$5^2$};
  \draw[<->, >=Stealth] (0,-0.45) -- node[midway, below, font=\scriptsize] {$F_5 = 5$} (5,-0.45);
  \draw[<->, >=Stealth] (5.45,0) -- node[midway, right, font=\scriptsize] {$F_6 = 8$} (5.45,8);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — indukció rekurzív sorozatokra.** Rekurzióval definiált sorozat azonosságait természetes módon indukcióval bizonyítjuk: az indukciós lépésben a rekurziót ($F_{n+2} = F_{n+1} + F_n$) használjuk arra, hogy az $(n+1)$-es állítást az $n$-es állításra (vagy több korábbira) vezessük vissza. Az a) rész (Cassini-azonosság) azért működik, mert az $F_n^2 - F_{n+1}F_{n-1}$ kifejezés egy lépésben előjelet vált.
:::

## 42. feladat

Hány olyan 1000-nél nem nagyobb pozitív egész szám van, amely nem osztható se 2-vel, se 3-mal, se 5-tel.

**Megoldás.**

Szita-formula. Jelölje $A_d$ az 1000-ig terjedő, $d$-vel osztható számok halmazát; $|A_d| = \lfloor 1000/d \rfloor$.
$$|A_2 \cup A_3 \cup A_5| = (500 + 333 + 200) - (166 + 100 + 66) + 33 = 1033 - 332 + 33 = 734.$$
**A keresett számok száma $1000 - 734 = 266$.**

::: elmelet
**Elméleti háttér — logikai szita.** $|A \setminus (A_1 \cup \dots \cup A_k)| = \sum_{I} (-1)^{|I|}\,|A_I|$, ahol $A_I$ az $I$-beli halmazok metszete. Oszthatóságnál a metszetek könnyen számolhatók: különböző prímekre $p \mid x$ és $q \mid x$ $\iff$ $pq \mid x$, és $[1, N]$-ben a $d$-vel osztható számok száma $\lfloor N/d \rfloor$.
:::

## 43. feladat

Egy szabályos dobókockával 12-szer dobunk. Mennyi a valószínűsége, hogy mind a hat lehetséges szám előfordul a 12 dobás alatt?

**Megoldás.**

Az összes kimenetel $6^{12}$, mind egyformán valószínű. Szita-formulával számoljuk, hány dobássorozatban fordul elő mind a hat szám. Legyen $B_j$ azoknak a sorozatoknak a halmaza, amelyekből a $j$ szám hiányzik. Ekkor $i$ rögzített szám hiányzása $(6 - i)^{12}$ sorozatot enged meg, így
$$\sum_{i=0}^{6} (-1)^i \binom6i (6 - i)^{12} = 6^{12} - 6 \cdot 5^{12} + 15 \cdot 4^{12} - 20 \cdot 3^{12} + 15 \cdot 2^{12} - 6 \cdot 1 = 953\,029\,440.$$
**A valószínűség**
$$\frac{953\,029\,440}{6^{12}} = \frac{1\,654\,565}{3\,779\,136} \approx 0{,}4378.$$
(A számláló $6! \cdot S(12, 6)$, ahol $S(12, 6) = 1\,323\,652$ másodfajú Stirling-szám.)

::: elmelet
**Elméleti háttér — szürjekciók száma szitával.** A „mind a $6$ szám előfordul” sorozatok éppen a $[12] \to [6]$ **szürjektív** függvények. A „$j$ hiányzik” események szitájával: $\sum_{i}(-1)^i\binom6i(6-i)^{12}$, mert $i$ rögzített érték hiányzása mellett minden dobás a maradék $6 - i$ értékből választ. Klasszikus valószínűségnél (egyenlően valószínű kimenetelek) a valószínűség = kedvező / összes.
:::

## 44. feladat

a) Mennyi a 3-mal vagy 5-tel vagy 7-tel osztható egészek száma 1-től 1000-ig?

b) Mennyi a 3-mal vagy 5-tel vagy 7-tel osztható egészek összege 1-től 1000-ig?

**Megoldás.**

a) Szita-formula, $|A_d| = \lfloor 1000/d \rfloor$:
$$(333 + 200 + 142) - (66 + 47 + 28) + 9 = 675 - 141 + 9 = \mathbf{543}.$$
(Itt $A_{15}$, $A_{21}$, $A_{35}$ a páronkénti, $A_{105}$ a hármas metszet.)

b) A $d$-vel osztható számok összege 1000-ig, ahol $k = \lfloor 1000/d \rfloor$:
$$S(d) = d(1 + 2 + \dots + k) = d \cdot \frac{k(k+1)}{2}.$$

| $d$ | 3 | 5 | 7 | 15 | 21 | 35 | 105 |
|---|---|---|---|---|---|---|---|
| $k$ | 333 | 200 | 142 | 66 | 47 | 28 | 9 |
| $S(d)$ | 166 833 | 100 500 | 71 071 | 33 165 | 23 688 | 14 210 | 4 725 |

A szita-formula ugyanúgy működik összegekre is:
$$(166\,833 + 100\,500 + 71\,071) - (33\,165 + 23\,688 + 14\,210) + 4\,725 = 338\,404 - 71\,063 + 4\,725 = \mathbf{272\,066}.$$

::: elmelet
**Elméleti háttér — a szita súlyozott változata.** A szita nemcsak elemszámra, hanem bármely **additív** mennyiségre (például az elemek összegére) is érvényes: ha minden $x$ elemet $w(x)$ súllyal számolunk, a szitaformula bizonyítása szó szerint ugyanaz (minden elem együtthatója a végén $1$ vagy $0$). A $d$-vel osztható számok összege számtani sorozat összege: $d \cdot \frac{k(k+1)}{2}$.
:::

## 45. feladat

Bizonyítsd be, hogy $0 < k < m$ esetén $\sum_{i=k}^{m} F_i F_{i+3}$ összetett szám.

**Megoldás.**

A $F_i = F_{i+2} - F_{i+1}$ és $F_{i+3} = F_{i+2} + F_{i+1}$ összefüggésekből
$$F_i F_{i+3} = (F_{i+2} - F_{i+1})(F_{i+2} + F_{i+1}) = F_{i+2}^2 - F_{i+1}^2.$$
Az összeg teleszkopikus:
$$\sum_{i=k}^m F_i F_{i+3} = F_{m+2}^2 - F_{k+1}^2 = (F_{m+2} - F_{k+1})(F_{m+2} + F_{k+1}).$$
Mindkét tényező nagyobb 1-nél. $k + 1 \le m$ és a Fibonacci-sorozat monoton, így
$$F_{m+2} - F_{k+1} \ge F_{m+2} - F_m = F_{m+1} \ge F_3 = 2,$$
hiszen $m \ge 2$. A második tényező ennél is nagyobb. Tehát az összeg összetett. $\blacksquare$

(Példa: $k = 1$, $m = 2$: $F_1F_4 + F_2F_5 = 3 + 5 = 8 = (3 - 1)(3 + 1)$.)

::: elmelet
**Elméleti háttér — teleszkopikus összeg és szorzattá bontás.** Ha a tag $a_i = b_{i+1} - b_i$ alakú, az összeg $b_{m+1} - b_k$. Itt a rekurzióval $F_iF_{i+3}$-at két szomszédos négyzet különbségeként írjuk fel ($x^2 - y^2 = (x-y)(x+y)$ az $F_{i+2} \pm F_{i+1}$ alakból). Egy szám összetettségéhez elég két, $1$-nél nagyobb tényezőre bontás.
:::

## 46. feladat

Hány olyan 10 hosszú karaktersorozat készíthető a (26 betűből álló) angol ábécé nagybetűiből, mely tartalmaz A-t, B-t és C-t is? *Tehát például a MATEMATBSC egy ilyen karaktersorozat.*

**Megoldás.**

Szita-formula. Az összes sorozat $26^{10}$. Ebből levonjuk azokat, amelyekből az A, a B vagy a C hiányzik:
$$26^{10} - 3 \cdot 25^{10} + 3 \cdot 24^{10} - 23^{10} = \mathbf{3\,848\,432\,413\,980}.$$

::: elmelet
**Elméleti háttér — szita „tiltott” értékekre.** „Tartalmazza A-t, B-t és C-t” = „egyik sem hiányzik”. Legyen $H_X$ azoknak a szavaknak a halmaza, amelyekből $X$ hiányzik; $|H_X| = 25^{10}$, két betű hiányzása $24^{10}$, háromé $23^{10}$ (független választás a megmaradt betűkből). A szita a szimmetria miatt binomiális együtthatókkal súlyozott összeg.
:::

## 47. feladat

Hányféleképpen fedhetünk le egy $2 \times n$-es táblát $1 \times 2$-es dominókkal?

**Megoldás.**

**$F_{n+1}$ féleképpen.**

Legyen $t_n$ a lefedések száma. Nézzük a tábla bal szélét:

- vagy egy függőleges dominó fedi az első oszlopot, és a maradék $2 \times (n-1)$-es: $t_{n-1}$ lehetőség;
- vagy két vízszintes dominó fedi az első két oszlopot, és a maradék $2 \times (n-2)$-es: $t_{n-2}$ lehetőség.

(Ha a bal felső mezőt vízszintes dominó fedi, a bal alsót is az kell.) Így $t_n = t_{n-1} + t_{n-2}$, $t_1 = 1$, $t_2 = 2$, tehát $t_n = F_{n+1}$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.65]
  % 1. eset: fuggoleges domino
  \begin{scope}[xshift=0cm]
    \draw[thick, fill=blue!18] (0,0) rectangle (1,2);
    \draw[thick, fill=black!5] (1,0) rectangle (5,2) node[midway, font=\small] {$2 \times (n-1)$ ($t_{n-1}$)};
    \draw[dashed, black!40] (1,1) -- (5,1);
  \end{scope}
  % 2. eset: ket vizszintes domino
  \begin{scope}[xshift=6.5cm]
    \draw[thick, fill=red!18] (0,1) rectangle (2,2);
    \draw[thick, fill=red!18] (0,0) rectangle (2,1);
    \draw[thick, fill=black!5] (2,0) rectangle (5,2) node[midway, font=\small] {$2 \times (n-2)$ ($t_{n-2}$)};
    \draw[dashed, black!40] (2,1) -- (5,1);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — csempézések rekurziója.** Egy szélső mező (itt a bal felső) lefedési módja szerint esetszétválasztás: minden eset a tábla egy kisebb, ugyanolyan típusú darabját hagyja szabadon. Fontos ellenőrizni, hogy az esetek **diszjunktak és teljesek** (vízszintes dominó a bal felső sarokban kikényszeríti a bal alsó vízszintes dominót). Így $t_n = t_{n-1} + t_{n-2}$, a Fibonacci-rekurzió.
:::

## 48. feladat

$2n$ darab kártyalapon az $1, 1, 2, 2, \dots, n, n$ számok szerepelnek (az azonos számot tartalmazó kártyák teljesen egyformák). Hányféleképpen képezhetünk segítségükkel egy $2n$ hosszú számsorozatot úgy, hogy azonos számok nem állhatnak közvetlenül egymás után?

**Megoldás.**

$$\sum_{k=0}^{n} (-1)^k \binom nk \frac{(2n - k)!}{2^{\,n-k}}.$$

Szita-formula. Legyen $A_i$ azoknak a sorozatoknak a halmaza, amelyekben a két $i$ egymás mellett áll. Ha egy rögzített $k$ elemű számhalmaz párjai mind szomszédosak, ezeket a párokat egy-egy blokká ragasztjuk. Így $2n - k$ objektumot rendezünk, amelyek közül $n - k$ szám kétszer szerepel. Ez $\frac{(2n-k)!}{2^{n-k}}$ sorrend. A szita-formula ebből adja a fenti összeget.

Kis értékek: $n = 1$: $0$; $n = 2$: $2$ (1212, 2121); $n = 3$: $30$; $n = 4$: $864$.

::: elmelet
**Elméleti háttér — szita blokkosítással.** A „rossz” tulajdonság: egy adott szám két példánya egymás mellett áll ($A_i$). A metszetek számolásához a szomszédos párokat egy-egy **blokkba** ragasztjuk, és a kapott objektumokat ismétléses permutációként rendezzük ($\frac{\text{objektumok}!}{2^{\text{megmaradt párok}}}$). A szita ezekből adja a jó sorozatok számát; a szimmetria miatt csak $|I| = k$ számít, ezért $\binom nk$-val szorzunk.
:::

## 49. feladat

Egy turista minden nap egyet vásárol az alábbi áruk közül: fagylalt (1 Ft), gyümölcslé (2 Ft), képeslap (2 Ft). Hányféleképpen költhet így el 150 forintot?

**Megoldás.**

**$\dfrac{2^{151} + 1}{3}$ féleképpen.**

A vásárlások sorrendje számít (minden nap egy áru). Legyen $a_n$ az $n$ forint elköltésének módjainak száma. Az első nap szerint:

- fagylalt: utána $a_{n-1}$ lehetőség;
- gyümölcslé vagy képeslap: utána $2a_{n-2}$ lehetőség.

Tehát $a_n = a_{n-1} + 2a_{n-2}$, $a_0 = 1$, $a_1 = 1$. A karakterisztikus egyenlet $x^2 = x + 2$, gyökei $2$ és $-1$. A kezdőértékekből
$$a_n = \frac{2^{n+1} + (-1)^n}{3}$$
($1, 1, 3, 5, 11, 21, \dots$). Így $a_{150} = \dfrac{2^{151} + 1}{3}$.

::: elmelet
**Elméleti háttér — másodrendű lineáris rekurzió megoldása.** $a_n = c_1a_{n-1} + c_2a_{n-2}$ esetén a karakterisztikus egyenlet $q^2 = c_1q + c_2$. Ha két különböző gyöke van, $q_1 \ne q_2$, akkor minden megoldás $a_n = \alpha q_1^n + \beta q_2^n$ alakú, és $\alpha, \beta$ az $a_0, a_1$ kezdőértékekből egyértelműen adódik (lineáris egyenletrendszer). A rekurziót az *első* nap vásárlása szerinti esetszétválasztás adja (a gyümölcslé és a képeslap két különböző eset, ezért a $2$-es szorzó).
:::

## 50. feladat

Az $a, b, c, d$ betűkből hány db $n$ hosszú szót képezhetünk, ha az $a$ és $b$ betűk egyike után sem állhat közvetlenül a $c$ és $d$ betűk egyike sem?

**Megoldás.**

**$(n + 1)\,2^n$ szó.**

Ha egy szóban megjelenik egy $a$ vagy $b$ betű, utána csak $a$ vagy $b$ állhat, hiszen $c$ vagy $d$ nem követheti közvetlenül. Így egy jó szó egy $c, d$ betűkből álló, $k$ hosszú szakasz, amit egy $a, b$ betűkből álló, $n - k$ hosszú szakasz követ ($0 \le k \le n$). Fordítva, minden ilyen szó jó. Ezért
$$\sum_{k=0}^{n} 2^k \cdot 2^{n-k} = (n + 1)\,2^n.$$

::: elmelet
**Elméleti háttér — szerkezeti leírás.** Egy tiltott szomszédsági szabály gyakran „egyirányú” szerkezetet kényszerít: ha egyszer belépünk az $\{a, b\}$ betűk közé, onnan nem lehet kilépni. Ezért a jó szavak pontosan a „$\{c,d\}$-blokk, majd $\{a,b\}$-blokk” alakúak; a határ helye szerint esetszétválasztás ($n + 1$ eset), minden esetben független választás ($2^n$).
:::

## 51. feladat

Hányféleképpen bonthatunk fel egy konvex $n$-szöget egymást nem metsző átlókkal háromszögekre?

**Megoldás.**

**$C_{n-2} = \dfrac{1}{n - 1}\dbinom{2n - 4}{n - 2}$ féleképpen** (Catalan-szám).

Legyen $T_n$ a konvex $n$-szög háromszögeléseinek száma, és $T_2 = 1$ (konvenció: egy „kétszög", azaz egyetlen oldal). Számozzuk a csúcsokat $1, \dots, n$-nel. Az $1n$ oldal pontosan egy háromszögben van, ennek harmadik csúcsa valamely $k$ ($2 \le k \le n - 1$). Ez a háromszög két részre vágja a sokszöget:

- az $1, \dots, k$ csúcsú $k$-szögre;
- a $k, \dots, n$ csúcsú $(n - k + 1)$-szögre.

Ezeket egymástól függetlenül háromszögelhetjük. Így
$$T_n = \sum_{k=2}^{n-1} T_k\, T_{n-k+1}, \qquad T_2 = 1.$$
$T_3 = 1$, $T_4 = 2$, $T_5 = 5$, $T_6 = 14$, … Ez a Catalan-rekurzió ($C_0 = 1$, $C_{m+1} = \sum_{i=0}^m C_i C_{m-i}$), $T_n = C_{n-2}$-vel. A zárt képletet az 52. feladatnál igazoljuk.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  \node[pt, label=below left:{\scriptsize $1$}] (v1) at (-1.3, -1.2) {};
  \node[pt, label=below right:{\scriptsize $n$}] (vn) at (1.3, -1.2) {};
  \node[pt, label=left:{\scriptsize $2$}] (v2) at (-1.9, -0.1) {};
  \node[pt, label=above left:{\scriptsize $3$}] (v3) at (-1.4, 1.0) {};
  \node[pt, fill=red!20, label=above:{\scriptsize $k$}] (vk) at (0, 1.5) {};
  \node[pt, label=above right:{\scriptsize $n-2$}] (vn2) at (1.4, 1.0) {};
  \node[pt, label=right:{\scriptsize $n-1$}] (vn1) at (1.9, -0.1) {};
  \fill[red!12] (v1.center) -- (vk.center) -- (vn.center) -- cycle;
  \draw[thick] (v1) -- (v2) -- (v3) -- (vk) -- (vn2) -- (vn1) -- (vn);
  \draw[very thick, red!80!black] (v1) -- (vn);
  \draw[thick, red!80!black, dashed] (v1) -- (vk) -- (vn);
  \node[font=\scriptsize] at (-1.05, 0.15) {$T_k$};
  \node[font=\scriptsize] at (1.05, 0.15) {$T_{n-k+1}$};
  \node[font=\scriptsize, red!75!black] at (0, -0.5) {$\triangle(1,k,n)$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Catalan-rekurzió háromszögelésekre.** Egy kitüntetett oldal (itt $1n$) pontosan egy háromszög oldala; e háromszög harmadik csúcsa szerint esetszétválasztunk, és a háromszög két független, kisebb részfeladatra bontja a sokszöget (szorzat). A $T_2 = 1$ konvenció kezeli a degenerált esetet. A kapott rekurzió a Catalan-számoké ($C_{m} = \sum_{i=0}^{m-1} C_iC_{m-1-i}$), így indukcióval $T_n = C_{n-2}$.
:::

## 52. feladat

Hányféleképpen zárójelezhetünk egy $n$ tényezős szorzatot? A tényezők sorrendjét nem változtatjuk meg, és minden szorzást két tényező között végzünk; egy tényező lehet változó vagy már zárójelezett kifejezés.

**Megoldás.**

**$C_{n-1} = \dfrac1n\dbinom{2n - 2}{n - 1}$ féleképpen.**

*Rekurzió.* Legyen $P_n$ a zárójelezések száma. Az utoljára elvégzett szorzás az első $k$ és az utolsó $n - k$ tényező között történik ($1 \le k \le n - 1$), és a két oldal függetlenül zárójelezhető:
$$P_n = \sum_{k=1}^{n-1} P_k P_{n-k}, \qquad P_1 = 1.$$
$P_2 = 1$, $P_3 = 2$, $P_4 = 5$, … tehát $P_n = C_{n-1}$. (Kapcsolat az 51. feladattal: az $(n+1)$-szög háromszögelései bijekcióban vannak az $n$ tényezős zárójelezésekkel, $T_{n+1} = P_n$.)

*A zárt képlet.* A zárójelezés bijekcióban áll a $2(n-1)$ hosszú helyes zárójelsorozatokkal (Dyck-utakkal). Minden szorzásnak egy nyitó és egy záró zárójel felel meg; ez $n - 1$ pár.

Számoljuk meg a rossz sorozatokat: $n - 1$ nyitó és $n - 1$ záró zárójel, de valamely kezdőszeletben több a záró. Az első ilyen hely utáni részben cseréljük fel a zárójeleket (tükrözési elv). Ez bijekció a rossz sorozatok és az $n$ záró, $n - 2$ nyitó zárójelből álló összes sorozat között. Így a jó sorozatok száma ($m = n - 1$):
$$\binom{2m}{m} - \binom{2m}{m+1} = \frac{1}{m+1}\binom{2m}{m}.$$

::: elmelet
**Elméleti háttér — Catalan-számok és a tükrözési elv.** A helyes zárójelezések (Dyck-utak) számát úgy kapjuk, hogy az összes $m$ nyitó és $m$ záró zárójelből álló sorozatból ($\binom{2m}{m}$) levonjuk a rosszakat. Egy rossz sorozatban az első „túlcsorduló” hely utáni rész felcserélése (tükrözés) bijekció a rossz sorozatok és az $m+1$ záró, $m-1$ nyitó zárójelből álló sorozatok között. Így $C_m = \binom{2m}{m} - \binom{2m}{m+1} = \frac{1}{m+1}\binom{2m}{m}$.
:::

## 53. feladat (házi feladat)

Tekintsünk egy körasztal körül $n$ embert. Hány olyan részhalmaza van az embereknek, amelyben nincs két szomszédos ember?

**Megoldás.**

**$F_{n+1} + F_{n-1} = L_n$** (Lucas-szám), $n \ge 3$-ra.

A 39. feladat szerint egy $k$ hosszú *sorban* (út mentén) a nem szomszédos részhalmazok száma $F_{k+2}$. Tekintsük az 1. embert:

- **nincs a részhalmazban:** a többi $n - 1$ ember egy sort alkot, $F_{n+1}$ lehetőség;
- **benne van:** két szomszédja kimarad, a maradék $n - 3$ ember sort alkot, $F_{n-1}$ lehetőség.

Összesen $F_{n+1} + F_{n-1}$, például $n = 3$: $4$; $n = 4$: $7$; $n = 5$: $11$; $n = 6$: $18$. ($n = 1$-re $2$, $n = 2$-re $3$, ha a két ember szomszédos.)

::: elmelet
**Elméleti háttér — körből út kitüntetett elem szerint.** Körön a szomszédsági feltétel „körbeér”, ezért egy rögzített elem (az 1. ember) szerint két esetre bontunk; mindkét esetben a kör egy **útra** (sorra) egyszerűsödik, amelyre a 39. feladat rekurziója (Fibonacci) már érvényes. Ez a „kör felvágása” általános fogás.
:::

## 54. feladat (házi feladat)

Hányféleképpen ülhet le egy kerek asztal köré 5 házaspár, ha senki sem akar a hitvese mellett ülni?

**Megoldás.**

**$112\,512$ féleképpen** (az asztal körüli elforgatással egymásba vihető ültetéseket azonosnak tekintve; ha a székek meg vannak különböztetve, ennek 10-szerese, $1\,125\,120$).

Szita-formula. 10 ember kerek asztal körül $9!$ féleképpen ülhet. Ha $k$ rögzített házaspár mindegyike egymás mellett ül, minden ilyen párt egy blokknak tekintünk, amelyen belül 2 sorrend lehet. Így $10 - k$ objektumot ültetünk körbe: $(9 - k)!\, 2^k$ lehetőség. Ezért
$$\sum_{k=0}^{5} (-1)^k \binom5k 2^k (9 - k)!$$
$$= 362\,880 - 403\,200 + 201\,600 - 57\,600 + 9\,600 - 768 = 112\,512.$$

::: elmelet
**Elméleti háttér — szita körsorrendre.** A rossz esemény $A_i$: az $i$-edik házaspár egymás mellett ül. A metszetekben a szomszédos párok blokkokká ragaszthatók (blokkonként $2$ belső sorrend), és a $10 - k$ objektum körsorrendjeinek száma $(10 - k - 1)!$. A szita váltakozó előjelű összege adja a senki sem ül a hitvese mellett ültetések számát.
:::

## 55. feladat (házi feladat)

Mennyi $F_0 + F_2 + \dots + F_{2n}$?

**Megoldás.**

**$F_0 + F_2 + \dots + F_{2n} = F_{2n+1} - 1$.**

$F_{2k} = F_{2k+1} - F_{2k-1}$ ($k \ge 1$), így az összeg teleszkopikus:
$$\sum_{k=0}^{n} F_{2k} = 0 + \sum_{k=1}^n (F_{2k+1} - F_{2k-1}) = F_{2n+1} - F_1 = F_{2n+1} - 1.$$
(Ellenőrzés: $n = 2$: $0 + 1 + 3 = 4 = F_5 - 1$.)

::: elmelet
**Elméleti háttér — teleszkopikus összeg rekurzióból.** A rekurziót átrendezve ($F_{2k} = F_{2k+1} - F_{2k-1}$) minden tag két, egymástól kettővel arrébb levő Fibonacci-szám különbsége, és az összeg „összecsukódik”: csak az első és az utolsó tag marad.
:::

# Kombinatorika 1 – 4. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

## 56. feladat

Legyen a $G$ gráf csúcsainak halmaza $\{1, 2, \dots, 100\}$. Határozzuk meg $G$ éleinek és összefüggőségi komponenseinek számát, ha az éleket a következőképpen adjuk meg: $i$ és $j$ pontosan akkor van összekötve, ha

a) $i - j$ páratlan;

b) $i - j$ osztható 3-mal és $i \neq j$;

c) $|i - j| = 3$ vagy $|i - j| = 8$? (A három részben három különböző gráfról van szó.)

**Megoldás.**

a) $i - j$ páratlan $\iff$ $i$ és $j$ különböző paritású. A gráf a teljes páros gráf $K_{50,50}$: egyik osztály a páratlan, másik a páros számok. **Élek száma $50 \cdot 50 = 2500$, komponens 1.**

b) Az élek a mod 3 maradékosztályokon belül futnak, és egy osztályon belül bármely kettő össze van kötve. Három teljes gráf:

- az $1$ maradékú osztály $\{1, 4, \dots, 100\}$: 34 elem;
- a $2$ maradékú $\{2, \dots, 98\}$: 33 elem;
- a $0$ maradékú $\{3, \dots, 99\}$: 33 elem.

**Élek száma $\binom{34}{2} + 2\binom{33}{2} = 561 + 2 \cdot 528 = 1617$, komponens 3.**

c) $|i - j| = 3$ párból $97$ van ($i = 1, \dots, 97$), $|i - j| = 8$ párból $92$. **Élek száma $97 + 92 = 189$.**

**Komponens 1:** megmutatjuk, hogy minden $i$ össze van kötve $i + 1$-gyel.

- Ha $i \le 91$: $i \to i + 3 \to i + 6 \to i + 9 \to i + 1$ (lépések: $+3, +3, +3, -8$; minden csúcs $1$ és $100$ közé esik).
- Ha $i \ge 92$ (és $i \le 99$): $i \to i - 8 \to i - 5 \to i - 2 \to i + 1$ (lépések: $-8, +3, +3, +3$).

::: elmelet
**Elméleti háttér — élszám és komponensek.** Az élek számát a definiáló feltételt kielégítő párok közvetlen leszámlálásával kapjuk (például osztályonként teljes gráf: $\binom{m}{2}$ él). A komponensek a „van köztük séta” ekvivalenciareláció osztályai. Összefüggőség bizonyításához elég megmutatni, hogy minden $i$ és $i + 1$ között van séta: a tranzitivitás miatt ekkor bármely kettő között van. Ha az élek egy invariánst őriznek (b-ben a $3$-mal vett maradékot), akkor a komponensek ennek az invariánsnak az osztályain belül maradnak.
:::

## 57. feladat

Egy körmérkőzéses sakkversenyen 27-en indultak. Lehetett olyan pillanat, amikor mindenki pontosan 9 ellenfélen volt túl?

**Megoldás.**

**Nem.** Ha mindenki pontosan 9 meccsen lett volna túl, akkor a lejátszott meccsek gráfjában (27 csúcs, él = lejátszott meccs) minden fokszám 9 lenne. A fokszámok összege $27 \cdot 9 = 243$ páratlan volna. Ez lehetetlen, mert a fokszámösszeg az élszám kétszerese.

::: elmelet
**Elméleti háttér — kézfogási lemma.** Minden gráfban $\sum_v \deg(v) = 2|E|$, mert minden élt mindkét végpontjánál egyszer számolunk. Következmény: a fokszámösszeg páros, és a páratlan fokú csúcsok száma páros. Páratlan sok csúcsú gráf tehát nem lehet páratlan fokszámú reguláris.
:::

## 58. feladat

Mutass olyan négy, öt, illetve hat csúcsú egyszerű gráfot, ami izomorf a komplementerével! (Egy egyszerű $G$ gráf komplementere az a gráf, melynek csúcsai $G$ csúcsai, és két (különböző) csúcsot pontosan akkor köt össze él, ha $G$-ben nincs köztük él.)

**Megoldás.**

- **4 csúcs:** a $P_4$ út: $a - b - c - d$. Komplementerének élei $ac$, $ad$, $bd$, ez a $c - a - d - b$ út, tehát szintén $P_4$.
- **5 csúcs:** a $C_5$ kör. A komplementere az 5 átló, ami szintén 5 hosszú kör (az „ötágú csillag").
- **6 csúcs: nincs ilyen.** Önkomplementer gráfban $G$ és $\overline G$ együtt $\binom n2$ élt tartalmaz, és egyenlő sok élük van. Tehát $G$-nek $\frac{n(n-1)}{4}$ éle van, ami $n = 6$-ra $\frac{15}{2}$, nem egész. (Lásd a 69. feladatot is.)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % P4 es komplementere
  \begin{scope}[xshift=0cm]
    \node[font=\small\bfseries] at (1.5, 2.3) {$G \cong P_4$};
    \node[v] (a) at (0, 1.2) {$a$};
    \node[v] (b) at (1, 1.2) {$b$};
    \node[v] (c) at (2, 1.2) {$c$};
    \node[v] (d) at (3, 1.2) {$d$};
    \draw[thick] (a) -- (b) -- (c) -- (d);

    \node[font=\small\bfseries] at (1.5, -0.2) {$\overline{G} \cong P_4$};
    \node[v] (ca) at (0, -1.2) {$c$};
    \node[v] (cb) at (1, -1.2) {$a$};
    \node[v] (cc) at (2, -1.2) {$d$};
    \node[v] (cd) at (3, -1.2) {$b$};
    \draw[thick] (ca) -- (cb) -- (cc) -- (cd);
  \end{scope}

  % C5 es komplementere
  \begin{scope}[xshift=6.5cm, yshift=0cm]
    \node[font=\small\bfseries] at (0, 2.3) {$G \cong C_5$};
    \foreach \i in {1,...,5} {
      \node[v] (u\i) at ({90 + (\i-1)*72}:1.3) {};
    }
    \draw[thick] (u1) -- (u2) -- (u3) -- (u4) -- (u5) -- (u1);

    \node[font=\small\bfseries] at (3.5, 2.3) {$\overline{G} \cong C_5$};
    \foreach \i in {1,...,5} {
      \node[v] (w\i) at ({3.5 + 1.3*cos(90 + (\i-1)*72)}, {1.3*sin(90 + (\i-1)*72)}) {};
    }
    \draw[thick] (w1) -- (w3) -- (w5) -- (w2) -- (w4) -- (w1);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — komplementer és izomorfia.** $G$ és $\overline{G}$ élhalmaza diszjunkt, uniójuk a teljes gráf $\binom n2$ éle. Izomorf gráfoknak ugyanannyi élük van, így egy önkomplementer gráfnak pontosan $\frac{n(n-1)}{4}$ éle van — ennek egésznek kell lennie (szükséges feltétel). A létezést egy konkrét izomorfizmus megadása igazolja (pl. $P_4$-nél az $a \mapsto c$, $b \mapsto a$, $c \mapsto d$, $d \mapsto b$ megfeleltetés éltartó $G$ és $\overline G$ között).
:::

## 59. feladat

Egy 6 pontú, egyszerű, összefüggő gráfban van 1, 2, 3, 4 és 5 fokú csúcs is. Adjuk meg az összes olyan értéket, ami a hatodik csúcs foka lehet!

**Megoldás.**

**A hatodik csúcs foka csak 3 lehet.**

- A fokszámösszeg $1 + 2 + 3 + 4 + 5 + x$ páros, így $x$ páratlan. Összefüggő gráfban nincs 0 fokú csúcs, és $x \le 5$, tehát $x \in \{1, 3, 5\}$.
- **$x = 5$ nem lehet:** két 5-ödfokú csúcs mindegyike mind a többi csúccsal szomszédos. Így minden csúcs foka legalább 2 lenne, de van 1-edfokú.
- **$x = 1$ nem lehet:** az 5-ödfokú csúcs mindenkivel szomszédos. A két 1-edfokú csúcsnak más szomszédja nincs. A 4-edfokú csúcs így legfeljebb az 5-ödfokúval, a 2-edfokúval és a 3-adfokúval lehet szomszédos: csak 3 szomszéd.
- **$x = 3$ megvalósítható:** legyenek a fokok $v_1 : 5$, $v_2 : 4$, $v_3, v_4 : 3$, $v_5 : 2$, $v_6 : 1$. Élek: $v_1$ mind az öt másikkal, valamint $v_2v_3$, $v_2v_4$, $v_2v_5$, $v_3v_4$. A gráf összefüggő, mert $v_1$ mindenkivel szomszédos.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.05,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  \node[v, fill=yellow!20, label=above:{$v_1 \ (d=5)$}] (v1) at (0, 0) {$v_1$};
  \node[v, label=above:{$v_2 \ (d=4)$}] (v2) at (90:2) {$v_2$};
  \node[v, label=right:{$v_3 \ (d=3)$}] (v3) at (18:2) {$v_3$};
  \node[v, label=below right:{$v_4 \ (d=3)$}] (v4) at (-54:2) {$v_4$};
  \node[v, label=below left:{$v_5 \ (d=2)$}] (v5) at (-126:2) {$v_5$};
  \node[v, label=left:{$v_6 \ (d=1)$}] (v6) at (162:2) {$v_6$};

  % v1 osszes ele
  \draw[thick] (v1) -- (v2);
  \draw[thick] (v1) -- (v3);
  \draw[thick] (v1) -- (v4);
  \draw[thick] (v1) -- (v5);
  \draw[thick] (v1) -- (v6);

  % tobbi el
  \draw[thick] (v2) -- (v3);
  \draw[thick] (v2) -- (v4);
  \draw[thick] (v2) -- (v5);
  \draw[thick] (v3) -- (v4);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — szükséges feltételek és konstrukció.** Fokszámsorozatoknál először a szükséges feltételeket használjuk a lehetséges értékek szűkítésére: paritás (kézfogási lemma), $0 < d \le n - 1$ (összefüggő, egyszerű), és a „mindenkivel szomszédos” csúcsok következményei (egy $(n-1)$-edfokú csúcs mellett nincs izolált csúcs, két ilyen mellett nincs elsőfokú). A megmaradt értéknél a létezést konstrukcióval igazoljuk.
:::

## 60. feladat

Bizonyítsuk be, hogy egy $n$ csúcsú, egyszerű $G$ gráfra az alábbi állítások közül bármely kettő ekvivalens egymással:

a) $G$ fa (azaz összefüggő és körmentes)

b) $G$ összefüggő és $n - 1$ éle van

c) $G$ körmentes és $n - 1$ éle van

d) $G$ minimálisan összefüggő gráf (azaz összefüggő, de bármely élét elhagyva már nem lenne az)

e) $G$ maximálisan körmentes gráf (azaz körmentes, de bármely két csúcsa közé élt húzva már nem lenne az)

f) $G$-ben bármely két csúcs között pontosan egy út vezet.

**Megoldás.**

Megmutatjuk, hogy mindegyik állítás ekvivalens az a)-val. Két segédállítás:

**1. lemma.** Minden legalább 2 csúcsú fában van elsőfokú csúcs (sőt kettő, ld. 61. a)). Vegyünk egy leghosszabb $v_0 v_1 \dots v_m$ utat ($m \ge 1$). $v_0$-nak nincs az úton kívüli szomszédja, különben az út meghosszabbítható lenne. Az úton csak $v_1$ lehet a szomszédja, mert $v_i$ ($i \ge 2$) szomszédsága kört adna. Tehát $\deg v_0 = 1$.

**2. lemma.** Az $n$ csúcsú fának $n - 1$ éle van. Indukció $n$ szerint. Egy elsőfokú csúcsot az élével együtt elhagyva $n - 1$ csúcsú fát kapunk: összefüggő marad, mert a levél nem belső pontja egyetlen útnak sem, és körmentes marad.

**a) $\Leftrightarrow$ f).**

- ($\Rightarrow$) Összefüggés miatt van út bármely két csúcs között. Ha két különböző $u$–$v$ út volna, a szétválásuk és az első újra-találkozásuk közti két szakasz kört alkotna.
- ($\Leftarrow$) Az utak létezése miatt $G$ összefüggő. Ha volna kör, annak két szomszédos csúcsa között két út vezetne: maga az él, és a kör többi része.

**a) $\Leftrightarrow$ d).** Összefüggő $G$-ben az $e = uv$ él elhagyása pontosan akkor tartja meg az összefüggőséget, ha $e$ rajta van egy körön. Ha $G - e$-ben van $u$–$v$ út, az $e$-vel kört ad. Fordítva: ha $e$ körön van, a kör többi része helyettesíti. Tehát egy összefüggő gráf pontosan akkor minimálisan összefüggő, ha egyik éle sincs körön, azaz körmentes.

**a) $\Leftrightarrow$ e).**

- ($\Rightarrow$) Fában bármely nem szomszédos $u, v$ között van út, ehhez az $uv$ élt hozzávéve kör keletkezik. Tehát a fa maximálisan körmentes.
- ($\Leftarrow$) Ha a körmentes $G$ nem volna összefüggő, két különböző komponense közé húzott él nem hozna létre kört, mert nincs még út a végpontjai között. Ez ellentmond a maximalitásnak.

**a) $\Rightarrow$ b), c):** a 2. lemma.

**b) $\Rightarrow$ a).** Amíg van kör, hagyjuk el egy körön levő élét: ez nem rontja el az összefüggőséget. Végül összefüggő, körmentes feszítő részgráfot, azaz fát kapunk, amelynek $n - 1$ éle van. Mivel $G$-nek is $n - 1$ éle volt, nem hagytunk el semmit, tehát $G$ körmentes.

**c) $\Rightarrow$ a).** Ha a körmentes $G$-nek $k$ komponense van, $n_1, \dots, n_k$ csúccsal, akkor mindegyik fa. Az élszám $\sum (n_i - 1) = n - k$. Ez $n - 1$, így $k = 1$: $G$ összefüggő.

Mivel mind a hat állítás ekvivalens a)-val, bármely kettő ekvivalens egymással. $\blacksquare$

::: elmelet
**Elméleti háttér — a fák jellemzési tétele.** A hat állítás a fa hat egyenértékű definíciója. A bizonyítás kulcslépései: (1) egy legalább $2$ csúcsú fának van levele (leghosszabb út végpontja); (2) levél letépése után fa marad, ebből indukcióval $|E| = n - 1$; (3) egy él pontosan akkor nem elvágó él, ha körön van; (4) két különböző út két csúcs között kört tartalmaz; (5) körmentes gráf komponensei fák, így $|E| = n - (\text{komponensek száma})$. Elég mindegyik állítást az a)-val ekvivalensnek látni (az ekvivalencia tranzitív).
:::

## 61. feladat

a) Bizonyítsuk be, hogy minden fában van legalább 2 elsőfokú csúcs!

b) Igazoljuk, hogy ha egy fában van $k$-adfokú csúcs, akkor legalább $k$ darab elsőfokú csúcs van benne!

c) Hány éle van egy $n$ pontú $k$ komponensű, körmentes egyszerű gráfnak?

**Megoldás.**

a) (Legalább 2 csúcsú fára.) Az $n$ csúcsú fa fokszámösszege $2(n - 1)$, és minden fok legalább 1. Ha legfeljebb egy elsőfokú csúcs volna, a fokszámösszeg legalább $1 + 2(n - 1) > 2(n - 1)$ lenne. (Vagy: egy leghosszabb út mindkét végpontja elsőfokú, ld. 60. feladat, 1. lemma.)

b) Legyen $L$ az elsőfokú csúcsok száma, $v$ a $k$-adfokú csúcs, $k \ge 2$. ($k = 1$-re az a) rész adja.) Mivel $\sum \deg = 2n - 2$,
$$\sum_{u} (\deg u - 2) = -2.$$
Az elsőfokú csúcsok $-1$-gyel járulnak hozzá, $v$ $(k - 2)$-vel, a többi csúcs ($\deg \ge 2$) nemnegatívval. Így $-2 \ge -L + (k - 2)$, azaz **$L \ge k$**. $\blacksquare$

(Szemléletesen: a $v$-ből induló $k$ él mindegyikén elindulva és a fában tovább haladva egy-egy különböző levélben kell véget érni.)

c) Mindegyik komponens fa: az $n_i$ csúcsú komponensnek $n_i - 1$ éle van. Az élszám $\sum_{i=1}^k (n_i - 1) =$ **$n - k$**.

::: elmelet
**Elméleti háttér — fokszámösszeg fában.** Egy $n$ csúcsú fában $\sum \deg = 2(n-1)$, vagyis $\sum (\deg u - 2) = -2$. Ebből az átlagos fok $2$ alatt van, így a $2$-nél nagyobb fokú csúcsok „többletét” levelek ellensúlyozzák: minden $k$-adfokú csúcs legalább $k - 2$ többletet jelent, amit legalább $k - 2 + 2 = k$ levél kompenzál. Erdő esetén komponensenként alkalmazzuk az $n_i - 1$ képletet.
:::

## 62. feladat

a) Mutasd meg, hogy bármely egyszerű gráfban van két csúcs, melyeknek ugyanannyi a foka! Igaz-e ez nem feltétlenül egyszerű gráfokra is?

b) Bizonyítsd be, hogy egy egyszerű gráfban a páratlan fokú csúcsok száma páros!

c) Melyek azok a gráfok, amelyekben bármely két élnek van közös végpontja?

**Megoldás.**

a) Legyen $n \ge 2$. A fokszámok a $\{0, 1, \dots, n - 1\}$ halmazból kerülnek ki. A $0$ és az $n - 1$ nem fordulhat elő egyszerre: az $(n - 1)$-edfokú csúcs mindenkivel szomszédos, így nincs izolált csúcs. Tehát $n$ csúcsra legfeljebb $n - 1$ különböző érték jut, és a skatulya-elv szerint két csúcs foka egyenlő.

**Nem egyszerű gráfra nem igaz.** Példa: csúcsok $a, b, c$, élek: $ab$ és két párhuzamos $bc$ él. Ekkor $\deg a = 1$, $\deg b = 3$, $\deg c = 2$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  \node[v, label=below:{\scriptsize $\deg(a)=1$}] (a) at (0, 0) {$a$};
  \node[v, label=below:{\scriptsize $\deg(b)=3$}] (b) at (2, 0) {$b$};
  \node[v, label=below:{\scriptsize $\deg(c)=2$}] (c) at (4, 0) {$c$};
  \draw[thick] (a) -- (b);
  \draw[thick] (b) to[bend left=22] (c);
  \draw[thick] (b) to[bend right=22] (c);
\end{tikzpicture}
\end{adjustbox}
\end{center}

b) $\sum_v \deg v = 2|E|$ páros. A páros fokú csúcsok összege páros, így a páratlan fokú csúcsok fokainak összege is páros. Ez csak úgy lehet, ha páros sok páratlan fokú csúcs van. $\blacksquare$

c) (Egyszerű gráfokra, az izolált csúcsoktól eltekintve.) **Csillagok (egy csúcs, amely minden élnek végpontja) és a háromszög.**

Ezek jók. Fordítva, tegyük fel, hogy nincs minden élen rajta levő közös csúcs. Legyen $e_1 = ab$. Nem minden él tartalmazza $a$-t, de kell olyan él, ami igen, különben minden él tartalmazná $b$-t, és $b$ közös csúcs volna. Legyen $e_2 = ac$, ahol $c \neq b$. Van $a$-t nem tartalmazó $e_3$ él; ez $e_1$-et és $e_2$-t is metszi, így $e_3 = bc$.

Bármely további él metszi $ab$-t, $bc$-t és $ca$-t is. Ehhez két végpontja $\{a, b, c\}$-ben kell legyen: egyetlen $\{a,b,c\}$-beli végpont legfeljebb két élet metsz a háromból. Egyszerű gráfban ez csak $ab$, $bc$ vagy $ca$ lehet. Tehát a gráf a háromszög.

(Nem egyszerű gráfban ezek többszörös élekkel, illetve a csillag középpontjában hurokélekkel is előfordulhatnak.)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % Haromszog K3
  \begin{scope}[xshift=0cm]
    \node[font=\small\bfseries] at (0, 1.8) {Háromszög ($K_3$)};
    \node[v] (a) at (90:1.1) {$a$};
    \node[v] (b) at (210:1.1) {$b$};
    \node[v] (c) at (330:1.1) {$c$};
    \draw[thick] (a) -- (b) -- (c) -- (a);
  \end{scope}

  % Csillag K_{1,k}
  \begin{scope}[xshift=5.5cm]
    \node[font=\small\bfseries] at (0, 1.8) {Csillag ($K_{1,k}$, pl. $K_{1,5}$)};
    \node[v, fill=blue!15] (c) at (0, 0) {$c$};
    \foreach \i in {1,...,5} {
      \node[v] (l\i) at ({(\i-1)*72}:1.3) {};
      \draw[thick] (c) -- (l\i);
    }
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — skatulyaelv fokszámokra és a kézfogási lemma.** a) Egyszerű $n$ csúcsú gráfban a fokok $\{0, \dots, n-1\}$-ből valók, de $0$ és $n - 1$ egyszerre nem fordulhat elő, így csak $n - 1$ lehetséges érték marad $n$ csúcsra (skatulyaelv). Többszörös élekkel a fok tetszőlegesen nagy lehet, ezért az érvelés összeomlik. b) A kézfogási lemma paritásos következménye. c) Esetszétválasztás: vagy van minden élen rajta levő csúcs (csillag), vagy a metszési feltétel egy háromszöget kényszerít ki, és utána minden további élnek a háromszög két csúcsát kellene összekötnie.
:::

## 63. feladat

Bizonyítsd be, hogy egy hattagú társaságban van három ember, akik ismerik egymást, vagy van három olyan ember, akik közül senki sem ismeri a másik kettőt!

**Megoldás.**

Gráffal: 6 csúcs (emberek), él = ismeretség. Legyen $v$ egy ember; az 5 másik közül a skatulya-elv szerint legalább 3-at ismer, vagy legalább 3-at nem ismer.

- **Legalább 3-at ismer**, legyenek $x, y, z$. Ha közülük két ember ismeri egymást, azok $v$-vel együtt három kölcsönös ismerős. Ha nem, akkor $x, y, z$ közül senki sem ismeri a másik kettőt.
- **Legalább 3-at nem ismer:** ugyanez a komplementer gráfban, a szerepek felcserélésével. $\blacksquare$

(Ez az $R(3, 3) \le 6$ Ramsey-állítás. 5 emberre nem igaz: az ötszög és komplementere is háromszögmentes.)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % Bal: v es 3 ismerose x, y, z
  \begin{scope}[xshift=0cm]
    \node[v, fill=yellow!20] (v) at (0, 0) {$v$};
    \node[v] (x) at (2.2, 1.0) {$x$};
    \node[v] (y) at (2.2, 0.0) {$y$};
    \node[v] (z) at (2.2, -1.0) {$z$};
    \draw[thick, blue!80!black] (v) -- (x);
    \draw[thick, blue!80!black] (v) -- (y);
    \draw[thick, blue!80!black] (v) -- (z);
    \draw[dashed, red!80!black, thick] (x) -- (y) -- (z) -- (x);
    \node at (1.1, -1.65) {\scriptsize $v$-nek $\ge 3$ szomszédja van: köztük vagy van él ($K_3$), vagy nincs ($\overline{K_3}$)};
  \end{scope}

  % Jobb: n=5 ellenpelda (C5)
  \begin{scope}[xshift=6.8cm]
    \foreach \i in {1,...,5} {
      \node[v] (p\i) at ({90 + (\i-1)*72}:1.1) {};
    }
    \draw[thick, blue!80!black] (p1) -- (p2) -- (p3) -- (p4) -- (p5) -- (p1);
    \draw[dashed, red!75!black] (p1) -- (p3) -- (p5) -- (p2) -- (p4) -- (p1);
    \node at (0, -1.65) {\scriptsize $n = 5$ ellenpélda: $C_5$ és $\overline{C_5}$ is $K_3$-mentes};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Ramsey-típusú érvelés skatulyaelvvel.** Egy csúcs $5$ „élét” két osztályba soroljuk (ismeri / nem ismeri): a skatulyaelv szerint valamelyik osztályban legalább $\lceil 5/2 \rceil = 3$ van. Ezután a kapott hármason belüli kapcsolatokat vizsgáljuk: bármelyik eset jó. A szimmetria (gráf $\leftrightarrow$ komplementer) miatt elég az egyik esetet végiggondolni. Az élesség ellenpéldája ($C_5$) mutatja, hogy $6$ a legkisebb ilyen létszám.
:::

## 64. feladat

a) Mutassuk meg, hogy ha egy véges gráf minden pontjának foka legalább kettő, akkor a gráfban van kör! Igaz-e, hogy bármely pont benne van egy körben? (És mi a helyzet végtelen gráfok esetén?)

b) Mutassuk meg, hogy ha egy véges egyszerű gráf minden pontjának foka legalább $k$, akkor a gráfban van olyan kör, mely legalább $k + 1$ csúcsot tartalmaz!

**Megoldás.**

a) Ha van hurokél vagy többszörös él, az már kör (1, ill. 2 hosszú). Különben vegyünk egy leghosszabb $P = v_0 v_1 \dots v_m$ utat; véges gráfban ilyen van. $v_0$-nak $v_1$-en kívül van még szomszédja, mert foka legalább 2. Ez a szomszéd az úton van (különben $P$ meghosszabbítható lenne), legyen $v_i$, $i \ge 2$. Ekkor $v_0 v_1 \dots v_i v_0$ kör. $\blacksquare$

**Nem minden pont van körön.** Két háromszöget kössünk össze egy $w$ csúcson átmenő 2 hosszú úttal. Minden fok legalább 2, de $w$ nincs körön: mindkét éle elvágó él.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % Bal: leghosszabb ut visszakotese
  \begin{scope}[xshift=0cm]
    \node[v, fill=yellow!20] (v0) at (0, 0) {$v_0$};
    \node[v] (v1) at (1.1, 0) {$v_1$};
    \node[font=\small] (d1) at (2.0, 0) {$\dots$};
    \node[v, fill=blue!15] (vi) at (2.9, 0) {$v_i$};
    \node[font=\small] (d2) at (3.8, 0) {$\dots$};
    \node[v] (vm) at (4.7, 0) {$v_m$};
    \draw[thick] (v0) -- (v1) -- (d1) -- (vi) -- (d2) -- (vm);
    \draw[very thick, blue!80!black] (v0) to[bend left=38] (vi);
    \node at (2.35, -0.8) {\scriptsize Leghosszabb út: $v_0$ szomszédja ($v_i$, $i \ge k$) kört zár be};
  \end{scope}

  % Jobb: w nincs koron
  \begin{scope}[xshift=8.2cm]
    \node[v] (a1) at (-2.2, 0.7) {};
    \node[v] (a2) at (-2.2, -0.7) {};
    \node[v] (a3) at (-1.2, 0) {};
    \node[v, fill=red!20] (w) at (0, 0) {$w$};
    \node[v] (b3) at (1.2, 0) {};
    \node[v] (b1) at (2.2, 0.7) {};
    \node[v] (b2) at (2.2, -0.7) {};
    \draw[thick] (a1) -- (a2) -- (a3) -- (a1);
    \draw[thick] (b1) -- (b2) -- (b3) -- (b1);
    \draw[very thick, red!80!black] (a3) -- (w) -- (b3);
    \node at (0, -1.05) {\scriptsize Minden fok $\ge 2$, de $w$ egyetlen körön sincs rajta};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Végtelen gráfokra az állítás hamis:** a kétirányban végtelen út ($\mathbb{Z}$, szomszédos egészek összekötve) minden csúcsa másodfokú, de nincs benne kör.

b) Legyen $k \ge 2$, és $P = v_0 v_1 \dots v_m$ egy leghosszabb út. $v_0$ minden szomszédja az úton van (maximalitás). Egyszerű gráfban ezek különböző csúcsok, és legalább $k$ darab van, így a legtávolabbi, $v_i$ indexére $i \ge k$. A $v_0 v_1 \dots v_i v_0$ kör $i + 1 \ge k + 1$ csúcsot tartalmaz. $\blacksquare$

::: elmelet
**Elméleti háttér — leghosszabb út módszer.** Véges gráfban van leghosszabb út; ennek végpontja **minden** szomszédja az úton van (különben meghosszabbítható volna). Ha a végpont foka legalább $2$ (illetve $k$), akkor van szomszédja az úton „messzebb” is, és a visszakötés kört ad, amelynek hossza a szomszéd indexével becsülhető. Végtelen gráfban nincs garantáltan leghosszabb út, ezért ott az érvelés nem működik.
:::

## 65. feladat

Mutasd meg, hogy ha $G$ tetszőleges egyszerű gráf, akkor $G$ és $\overline{G}$ ($G$ komplementere) közül legalább az egyik összefüggő! Lehet-e $G$ és $\overline{G}$ is összefüggő, ha a csúcsok száma legalább kettő?

**Megoldás.**

Tegyük fel, hogy $G$ nem összefüggő. Megmutatjuk, hogy $\overline G$ összefüggő. Legyen $u, v$ két csúcs.

- Ha $G$ különböző komponenseiben vannak, akkor $G$-ben nem szomszédosak, tehát $\overline G$-ben igen.
- Ha $G$ ugyanazon komponensében vannak, legyen $w$ egy másik komponensbeli csúcs. Ekkor $uw, vw \in E(\overline G)$, így $u - w - v$ út $\overline G$-ben.

**Lehet mindkettő összefüggő, ha $n \ge 4$**, például a $P_4$ út: önkomplementer (58. feladat). Általában a $P_n$ út komplementere $n \ge 4$-re összefüggő.

$n = 2$ és $n = 3$ esetén nem lehet. $n = 2$-re egy él és az üres gráf a két lehetőség. $n = 3$-ra az összefüggő gráfok a $P_3$ és a $K_3$; komplementerük $K_2 + K_1$, illetve az üres gráf, egyik sem összefüggő.

::: elmelet
**Elméleti háttér — komplementer és távolság.** Ha $G$ nem összefüggő, akkor a különböző komponensek közötti összes pár $\overline G$-ben él, és ugyanabban a komponensben levő csúcsok egy másik komponensbeli csúcson át $2$ lépésben elérik egymást $\overline G$-ben. Mindkettő akkor lehet összefüggő, ha a csúcsszám elég nagy ahhoz, hogy egy út és komplementere is „átérje” a gráfot.
:::

## 66. feladat

Igazold, hogy ha $G$ összefüggő gráf, akkor $G$-ben bármely két leghosszabb útnak van közös csúcsa! Igaz-e az állítás nem összefüggő gráfra is?

**Megoldás.**

Tegyük fel, hogy $P$ és $Q$ két leghosszabb út (hosszuk $L$ él), amelyeknek nincs közös csúcsa. Az összefüggőség miatt van út $P$ egy csúcsából $Q$ egy csúcsába. Vegyük a legrövidebbet, $R$-t, a $p \in P$ és $q \in Q$ végpontokkal. Ennek belső csúcsai nincsenek $P \cup Q$-ban, és hossza legalább 1.

$p$ két részre vágja $P$-t; a hosszabbik rész, $P'$ hossza legalább $L/2$. Ugyanígy $Q$-nak van legalább $L/2$ hosszú, $q$-ban végződő $Q'$ része. A $P' + R + Q'$ út hossza legalább $\frac L2 + 1 + \frac L2 = L + 1$, ellentmondás. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt}
]
  \draw[draw=black!35, thick] (0, 1.2) -- (1.8, 1.2);
  \draw[very thick, blue!80!black] (1.8, 1.2) -- node[above, font=\scriptsize] {$P'$ ($\ge L/2$)} (4.5, 1.2);
  \draw[draw=black!35, thick] (0, 0) -- (2.2, 0);
  \draw[very thick, blue!80!black] (2.2, 0) -- node[below, font=\scriptsize] {$Q'$ ($\ge L/2$)} (4.5, 0);
  \draw[very thick, red!80!black] (1.8, 1.2) -- node[left, font=\scriptsize] {$R$ ($\ge 1$)} (2.2, 0);
  \node[pt] at (0, 1.2) {}; \node[pt] at (4.5, 1.2) {};
  \node[pt] at (0, 0) {}; \node[pt] at (4.5, 0) {};
  \node[pt, fill=red!25, label=above:{\scriptsize $p$}] at (1.8, 1.2) {};
  \node[pt, fill=red!25, label=below:{\scriptsize $q$}] at (2.2, 0) {};
  \node[left] at (-0.2, 1.2) {\small $P$:};
  \node[left] at (-0.2, 0) {\small $Q$:};
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Nem összefüggő gráfra nem igaz:** két diszjunkt él (2 komponens). Mindkettő leghosszabb út, és nincs közös csúcsuk.

::: elmelet
**Elméleti háttér — szélsőérték-elv (extremális érvelés).** Feltesszük az állítás ellenkezőjét, és a feltételezett objektumokból (két diszjunkt leghosszabb út és egy összekötő út) **hosszabb** objektumot építünk, ami ellentmond a maximalitásnak. A kulcs: egy út bármely belső pontja két részre osztja, amelyek közül a hosszabbik legalább fél hosszúságú.
:::

## 67. feladat

Van-e olyan egyszerű gráf, amelyben a csúcsok foka

a) $3, 3, 3, 2, 2, 2, 1, 1, 1$? b) $6, 6, 5, 4, 4, 3, 2, 2, 1$? c) $7, 7, 7, 6, 6, 6, 5, 5, 5$? d) $1, 3, 3, 4, 5, 6, 6$?

e) $5, 2, 2, 2, 1$? f) $5, 5, 2, 2, 1, 1$? g) $6, 6, 6, 6, 3, 3, 2, 2$?

**Megoldás.**

Hasznos eszközök:

- a fokszámösszeg páros;
- egyszerű $n$ csúcsú gráfban a fok legfeljebb $n - 1$;
- a Havel–Hakimi-algoritmus: a legnagyobb $d$ fokú csúcsot elhagyva a következő $d$ legnagyobb fokot 1-gyel csökkentjük, és a sorozat pontosan akkor realizálható, ha a kapott sorozat az;
- az Erdős–Gallai-feltétel: $\sum_{i \le k} d_i \le k(k-1) + \sum_{i > k}\min(d_i, k)$ minden $k$-ra, csökkenő sorrendben.

a) **Van.** Havel–Hakimi (minden lépésben a legnagyobb fokú csúcsot hagyjuk el, és a következő ennyi fokot csökkentjük, majd rendezünk):
$$3,3,3,2,2,2,1,1,1 \to 2,2,2,2,1,1,1,1 \to 2,1,1,1,1,1,1 \to 1,1,1,1,0,0.$$
A maradék négy 1-es két független él, tehát a sorozat realizálható.

Konkrét példa: egy $C_6$ kör, amelynek három (nem szomszédos) csúcsához egy-egy függő élt kötünk. A fokok $3,3,3,2,2,2,1,1,1$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % C6 csucsai
  \foreach \i in {1,...,6} {
    \node[v] (c\i) at ({(\i-1)*60}:1.4) {};
  }
  \draw[thick] (c1) -- (c2) -- (c3) -- (c4) -- (c5) -- (c6) -- (c1);

  % 3 fuggo el (1, 3, 5 csucsokhoz)
  \node[v, label=right:{$1$}] (l1) at (0:2.5) {};
  \node[v, label=above left:{$1$}] (l3) at (120:2.5) {};
  \node[v, label=below left:{$1$}] (l5) at (240:2.5) {};
  \draw[thick] (c1) -- (l1);
  \draw[thick] (c3) -- (l3);
  \draw[thick] (c5) -- (l5);

  % Fokszam feliratok a belso csucsokra
  \node[font=\scriptsize, left=2pt] at (c1) {$3$};
  \node[font=\scriptsize, below left] at (c2) {$2$};
  \node[font=\scriptsize, below right] at (c3) {$3$};
  \node[font=\scriptsize, right=2pt] at (c4) {$2$};
  \node[font=\scriptsize, above right] at (c5) {$3$};
  \node[font=\scriptsize, above left] at (c6) {$2$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

b) **Nincs:** a fokszámösszeg $33$ páratlan.

c) **Van.** A komplementer fokai ($8 - d$): $1,1,1,2,2,2,3,3,3$. Ilyen gráf: két diszjunkt háromszög, az egyik háromszög csúcsaihoz egy-egy függő él a három maradék csúcsból. (Az egyik háromszög csúcsai 3-adfokúak, a másiké 2-odfokúak, a függő csúcsok 1-edfokúak.) Ennek komplementere a keresett gráf.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\scriptsize}
]
  % 1. haromszog + 3 fuggo el (fokok: 3,3,3 es 1,1,1)
  \begin{scope}[xshift=0cm]
    \node[v] (t1) at (90:0.9) {$3$};
    \node[v] (t2) at (210:0.9) {$3$};
    \node[v] (t3) at (330:0.9) {$3$};
    \draw[thick] (t1) -- (t2) -- (t3) -- (t1);
    \node[v] (l1) at (90:1.9) {$1$};
    \node[v] (l2) at (210:1.9) {$1$};
    \node[v] (l3) at (330:1.9) {$1$};
    \draw[thick] (t1) -- (l1); \draw[thick] (t2) -- (l2); \draw[thick] (t3) -- (l3);
  \end{scope}
  % 2. haromszog (fokok: 2,2,2)
  \begin{scope}[xshift=4.2cm]
    \node[v] (s1) at (90:0.9) {$2$};
    \node[v] (s2) at (210:0.9) {$2$};
    \node[v] (s3) at (330:0.9) {$2$};
    \draw[thick] (s1) -- (s2) -- (s3) -- (s1);
  \end{scope}
  \node at (2.1, -1.6) {\scriptsize A $\overline{G}$ komplementer gráf realizációja $(3,3,3,2,2,2,1,1,1)$ fokszámokkal};
\end{tikzpicture}
\end{adjustbox}
\end{center}

d) **Nincs:** 7 csúcs, két 6-odfokú csúcs mindenkivel szomszédos, így minden fok legalább 2. Az 1-es fok lehetetlen.

e) **Nincs:** 5 csúcson a fok legfeljebb 4.

f) **Nincs:** 6 csúcs, két 5-ödfokú csúcs miatt minden fok legalább 2.

g) **Nincs.** Az Erdős–Gallai-feltétel $k = 4$-re sérül:
$$6 + 6 + 6 + 6 = 24 > 4 \cdot 3 + (3 + 3 + 2 + 2) = 22.$$
Szemléletesen: a négy 6-odfokú csúcs egymás között legfeljebb 6 élt, azaz 12 fokot használ el. Kifelé még $24 - 12 = 12$ élvég kellene, de a többi négy csúcs fokainak összege csak $10$.

::: elmelet
**Elméleti háttér — fokszámsorozat realizálhatósága.** Egyszerű gráfra a szükséges és elégséges feltétel az **Erdős–Gallai-tétel**: csökkenő $d_1 \ge \dots \ge d_n$ esetén $\sum d_i$ páros, és minden $k$-ra $\sum_{i \le k} d_i \le k(k-1) + \sum_{i>k}\min(d_i, k)$ (a $k$ legnagyobb fokú csúcs egymás közt legfeljebb $k(k-1)$ fokot „nyel el”, a többi csúcs mindegyike legfeljebb $\min(d_i, k)$ élt fogadhat tőlük). Algoritmikus változat a **Havel–Hakimi-tétel**: a sorozat pontosan akkor realizálható, ha a legnagyobb elem elhagyásával és a következő $d_1$ elem $1$-gyel csökkentésével kapott sorozat az. A komplementerre váltás ($d \mapsto n - 1 - d$) gyakran egyszerűbb sorozatot ad.
:::

## 68. feladat

Melyik az a legnagyobb $X$ szám, melyre a $8, 8, 7, 5, 4, 4, 3, 2, 1, X$ számsorozat realizálható egy egyszerű gráf fokszámsorozataként?

**Megoldás.**

**$X = 6$.**

- 10 csúcs van, így $X \le 9$. A fokszámösszeg $42 + X$ páros, tehát $X$ páros: $X \le 8$.
- **$X = 8$ nem jó.** A sorozat $8,8,8,7,5,4,4,3,2,1$, és az Erdős–Gallai-feltétel $k = 4$-re sérül:
$$8 + 8 + 8 + 7 = 31 > 4 \cdot 3 + (4 + 4 + 4 + 3 + 2 + 1) = 30.$$
  (A $k = 3$ eset még éppen teljesül: $24 \le 3 \cdot 2 + (3 + 3 + 3 + 3 + 3 + 2 + 1) = 24$.) Szemléletesen: a négy legnagyobb fokú csúcs egymás közt legfeljebb $6$ élt, azaz $12$ fokot „nyel el”, kifelé tehát legalább $31 - 12 = 19$ él kellene, de a maradék hat csúcs mindegyike legfeljebb $\min(d_i, 4)$ élt fogadhat tőlük, összesen $18$-at.
- **$X = 6$ jó.** A sorozat $8,8,7,6,5,4,4,3,2,1$. Havel–Hakimi:
$$8,8,7,6,5,4,4,3,2,1 \to 7,6,5,4,3,3,2,1,1 \to 5,4,3,2,2,1,1,0 \to 3,2,1,1,1,0,0 \to 1,1,0,0,0,0,$$
  ami egyetlen él, realizálható.

::: elmelet
**Elméleti háttér — Erdős–Gallai és Havel–Hakimi együtt.** A maximum megtalálásához szűkítjük a jelölteket (fok $\le n - 1$, paritás), a nagyobb jelölteket egy sérülő Erdős–Gallai-egyenlőtlenséggel kizárjuk (ehhez a megfelelő $k$-t kell megtalálni: itt $k = 4$), a legnagyobb megmaradót pedig Havel–Hakimi-lépésekkel igazoljuk. A Havel–Hakimi-tétel miatt elég, ha a redukált sorozat realizálható: a lépéseket visszafelé végrehajtva a gráf meg is konstruálható.
:::

## 69. feladat

Igazold, hogy minden önkomplementer gráf összefüggő és csúcsszáma 4-gyel osztva 0 vagy 1 maradékot ad! *Önkomplementer:* olyan egyszerű gráf, amely izomorf a komplementerével.

**Megoldás.**

**Összefüggőség:** a 65. feladat szerint $G$ és $\overline G$ közül az egyik összefüggő. Mivel izomorfak, mindkettő az.

**Csúcsszám:** $G$ és $\overline G$ élhalmaza diszjunkt, uniójuk $K_n$ élhalmaza, és élszámuk egyenlő. Így $|E(G)| = \frac{n(n-1)}{4}$, tehát $4 \mid n(n - 1)$. $n$ és $n - 1$ közül pontosan egy páros, annak oszthatónak kell lennie 4-gyel. Tehát $n \equiv 0$ vagy $n \equiv 1 \pmod 4$. $\blacksquare$

::: elmelet
**Elméleti háttér — izomorfia-invariánsok.** Izomorf gráfoknak ugyanazok az izomorfia-invariáns tulajdonságaik (élszám, összefüggőség, fokszámsorozat stb.). Így ha $G \cong \overline G$, akkor $|E(G)| = |E(\overline G)| = \frac{1}{2}\binom n2$, és az összefüggőség is egyszerre teljesül vagy nem teljesül. Az egészrészfeltétel számelméleti: $4 \mid n(n-1)$, és két szomszédos szám közül csak az egyik páros.
:::

## 70. feladat

a) Legyen $G$ egy $n$ csúcsú egyszerű gráf, melyben minden pont foka legalább $(n - 1)/2$. Mutassuk meg, hogy $G$ összefüggő! Mutassunk ellenpéldát nem egyszerű $G$ esetén!

b) Legyen $G$ egy $n$ csúcsú egyszerű gráf, melyben bármely két nem szomszédos pont fokszámának összege legalább $n - 1$. Mutassuk meg, hogy $G$ összefüggő. És ha $G$ nem egyszerű?

**Megoldás.**

a) Legyen $u, v$ két nem szomszédos csúcs. Szomszédságaik $V \setminus \{u, v\}$-ben vannak, ami $n - 2$ elemű, és
$$|N(u)| + |N(v)| \ge \frac{n-1}{2} + \frac{n-1}{2} = n - 1 > n - 2.$$
Tehát van közös szomszédjuk, azaz bármely két csúcs távolsága legfeljebb 2, és $G$ összefüggő. $\blacksquare$

**Nem egyszerű gráfra hamis.** Két csúcs, mindegyiken egy hurokél ($n = 2$, a fokok $2 \ge \frac12$), de nincs köztük él. Nagyobb példa: két diszjunkt, sok párhuzamos élt tartalmazó komponens.

b) Ugyanaz a bizonyítás: két nem szomszédos $u, v$-re $|N(u)| + |N(v)| = \deg u + \deg v \ge n - 1 > n - 2$, így van közös szomszéd. $\blacksquare$

**Nem egyszerű gráfra ez is hamis**, ugyanazzal a példával: a két hurkos csúcs nem szomszédos, fokszámösszegük $4 \ge 1$, és a gráf nem összefüggő. (A bizonyítás ott bukik el, hogy a fokszám nem egyezik a szomszédok számával.)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  \node[v, label=below:{\scriptsize $\deg(u)=2$}] (u) at (0, 0) {$u$};
  \node[v, label=below:{\scriptsize $\deg(v)=2$}] (v) at (2.6, 0) {$v$};
  \draw[thick] (u) to[out=135, in=45, looseness=10] (u);
  \draw[thick] (v) to[out=135, in=45, looseness=10] (v);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — közös szomszéd skatulyaelvvel.** Két nem szomszédos csúcs szomszédsága a maradék $n - 2$ csúcs között van. Ha a két szomszédság mérete együtt nagyobb $n - 2$-nél, a skatulyaelv szerint van közös elemük: a két csúcs távolsága $2$. Ha bármely két csúcs távolsága legfeljebb $2$, a gráf összefüggő. Egyszerű gráfban a fok egyenlő a szomszédok számával — hurok- és többszörös élekkel ez már nem igaz, ezért ott az érvelés megbukik.
:::

## 71. feladat

Adott négy darab egyenként ötcsúcsú fa, négy páronként diszjunkt csúcshalmazon. A négy fában szereplő összesen 20 csúcs közül néhány összekötésével hány különböző módon egészíthető ki ez a négy fa egyetlen nagy fává, ha a csúcsokat címkézettnek tekintjük?

**Megoldás.**

**$5^4 \cdot 20^2 = 250\,000$ féleképpen.**

Pontosan 3 új élt kell behúzni, és ezeknek a négy fát (mint „szuper-csúcsokat") fává kell összekötniük. Általános tétel: $k$ komponens, $n_1, \dots, n_k$ csúccsal, összesen $n$ csúcs, pontosan
$$n_1 n_2 \cdots n_k \cdot n^{k-2}$$
módon köthető össze egyetlen fává.

*Indoklás.* Rögzítsük, milyen fát alkotnak a komponensek egymás között. Ha az $i$-edik komponens foka ebben a fában $d_i$, ilyen fa a Prüfer-kód szerint $\frac{(k-2)!}{\prod (d_i - 1)!}$ van. Az $i$-edik komponensből induló $d_i$ él végpontját $n_i^{d_i}$ féleképpen választhatjuk. Összegezve a multinomiális tétellel:
$$\sum_{d_1 + \dots + d_k = 2k - 2} \frac{(k-2)!}{\prod(d_i - 1)!}\prod n_i^{d_i} = \prod n_i \cdot (n_1 + \dots + n_k)^{k-2}.$$

Itt $k = 4$, $n_i = 5$, $n = 20$: $5^4 \cdot 20^2 = 625 \cdot 400 = 250\,000$.

::: elmelet
**Elméleti háttér — Cayley-tétel általánosítása.** A Cayley-tétel ($n^{n-2}$ címkézett fa) Prüfer-kódos bizonyításából az is kiolvasható, hogy adott $d_1, \dots, d_k$ fokszámú címkézett fák száma $\frac{(k-2)!}{\prod (d_i - 1)!}$ (a $i$ címke pontosan $d_i - 1$-szer szerepel a kódban — ismétléses permutáció). Ha a „szuper-csúcsok” komponensek, minden él végpontját a komponensen belül is meg kell választani ($n_i$-féle), és a multinomiális tétel összegzi az eseteket.
:::

## 72. feladat (házi feladat)

Elhelyezhető-e 15 ló egy $100 \times 100$-as sakktáblára úgy, hogy mindegyik

a) pontosan három másik lovat üssön?

b) pontosan kettő másik lovat üssön?

**Megoldás.**

Tekintsük azt a gráfot, amelynek csúcsai a 15 ló, és két ló között akkor van él, ha ütik egymást.

a) **Nem.** A gráf 3-reguláris lenne 15 csúcson, így a fokszámösszeg $45$ páratlan volna.

b) **Nem.** Ha mindenki pontosan két másikat üt, a gráf 2-reguláris, azaz diszjunkt körök uniója. A ló mindig ellenkező színű mezőre lép, ezért a gráf páros: minden él egy fehér és egy fekete mező között fut. Így minden köre páros hosszú, és a körök összes csúcsszáma páros. 15 páratlan, ellentmondás.

::: elmelet
**Elméleti háttér — reguláris és páros gráfok.** a) A kézfogási lemma szerint páratlan sok csúcsú gráf nem lehet páratlan fokú reguláris. b) A $2$-reguláris gráfok pontosan a diszjunkt körök uniói. A lóugrás-gráf **páros** (kétszínezhető a sakktábla színezésével), páros gráfban pedig minden kör páros hosszú (a színek váltakoznak). Így a csúcsszám, mint páros számok összege, páros.
:::

## 73. feladat (házi feladat)

Legyen $k \ge 2$. Az $n$ csúcsú $G$ egyszerű gráfnak legalább $(k - 1)n$ éle van. Bizonyítsd be, hogy ekkor van $G$-ben legalább $k + 1$ hosszú kör.

**Megoldás.**

Hagyjunk el ismételten egy-egy legfeljebb $(k - 1)$-edfokú csúcsot (a pillanatnyi gráfban), amíg van ilyen. Minden lépés legfeljebb $k - 1$ élt töröl.

Ha a folyamat az összes csúcsot elhagyná, összesen legfeljebb $(k - 1)(n - 1)$ élt törölnénk: az utolsó csúcs már izolált. Ez kevesebb, mint $(k - 1)n \le |E(G)|$, ellentmondás.

Tehát a folyamat egy nem üres $H$ részgráfnál áll meg, amelyben minden fok legalább $k$. A 64. b) feladat szerint $H$-ban, így $G$-ben is van legalább $k + 1$ csúcsú, azaz legalább $k + 1$ hosszú kör. $\blacksquare$

::: elmelet
**Elméleti háttér — magas minimális fokú részgráf (degeneráltság).** Ha egy gráfnak „sok” éle van (legalább $(k-1)n$), akkor ismételten elhagyva a $k$-nál kisebb fokú csúcsokat nem fogyhat el minden él, így marad egy nem üres részgráf, amelyben minden fok legalább $k$. Erre már alkalmazható a leghosszabb út módszer (64. b), amely legalább $k + 1$ hosszú kört ad.
:::

## 74. feladat (házi feladat)

Egy összefüggő gráfban minden fokszám páros. Bizonyítsd be, hogy ha kitöröljük egy élét, továbbra is összefüggő marad.

**Megoldás.**

Hagyjuk el az $e = uv$ élt. Tegyük fel, hogy $G - e$ nem összefüggő, és legyen $C$ az $u$-t tartalmazó komponense. Ekkor $v \notin C$, különben $e$ elhagyása nem bontaná szét a gráfot.

$C$-ben $u$ foka $\deg_G u - 1$, ami páratlan, minden más csúcs foka változatlan, tehát páros. Így $C$-ben pontosan egy páratlan fokú csúcs van. Ez ellentmond annak, hogy minden gráfban páros sok páratlan fokú csúcs van (62. b)). Tehát $G - e$ összefüggő. $\blacksquare$

(Másképp: $G$-ben van Euler-kör. Ebből $e$-t elhagyva egy Euler-vonal marad, ami minden élt és így minden csúcsot bejár.)

::: elmelet
**Elméleti háttér — paritás komponensenként.** A kézfogási lemma *minden* gráfra, így egy komponensre (mint önálló gráfra) is érvényes: minden komponensben páros sok páratlan fokú csúcs van. Egy él törlése pontosan két csúcs fokát változtatja meg $1$-gyel; ha a két végpont különböző komponensbe kerülne, mindkét komponensben egy-egy páratlan fokú csúcs lenne — ellentmondás.
:::

# Kombinatorika 1 – 5. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

## 75. feladat

Adott egy véges egyszerű gráf. Mutasd meg, hogy a csúcsai két színnel színezhetőek úgy, hogy az élek legalább fele különböző színű csúcsokat kössön össze.

**Megoldás.**

Nevezzük egy élt **jónak**, ha a két végpontja különböző színű, és **rossznak**, ha azonos színű. A csúcsok $2$-színezéseinek száma véges ($2^n$), tehát van olyan színezés, amelyben a jó élek száma **maximális**. Megmutatjuk, hogy ez megfelel.

Legyen $v$ tetszőleges csúcs, és jelölje $j(v)$, illetve $r(v)$ a $v$-re illeszkedő jó, illetve rossz élek számát. Ha $r(v) > j(v)$ volna, akkor $v$ színét átváltva a $v$-re illeszkedő rossz élek jókká, a jók rosszakká válnának, a többi él nem változna. A jó élek száma így $r(v) - j(v) > 0$-val nőne, ellentmondásban a maximalitással. Tehát minden csúcsra $j(v) \ge r(v)$.

Összegezzük ezt az összes csúcsra! Minden jó él két végpontjánál is jó élként számít, így $\sum_v j(v) = 2J$, ahol $J$ a jó élek száma; ugyanígy $\sum_v r(v) = 2R$. Tehát $2J \ge 2R$, azaz $J \ge R$, és mivel $J + R = |E|$, kapjuk, hogy $J \ge \frac{|E|}{2}$. $\blacksquare$

::: elmelet
**Elméleti háttér — szélsőérték-elv és helyi javítás.** Ha egy véges halmazon (itt a színezéseken) egy mennyiséget maximalizálunk, akkor a maximumban egyetlen „helyi lépés” (egy csúcs átszínezése) sem javíthat. Ez a helyi feltétel ($j(v) \ge r(v)$ minden csúcsra) a fokszámok összegzésével (kézfogási lemma: minden él két végpontnál számít) globális állítássá válik. Ugyanez a módszer algoritmust is ad: amíg van olyan csúcs, amelynél a rossz élek vannak többségben, színezzük át — minden lépés növeli a jó élek számát, tehát legfeljebb $|E|$ lépés után megállunk. (Egy másik bizonyítás: véletlen színezésnél minden él $\frac12$ valószínűséggel jó, így a jó élek várható száma $\frac{|E|}{2}$, tehát van olyan színezés, amelyben legalább ennyi.)
:::

## 76. feladat

a) Hány éle van annak a 100 csúcsú gráfnak, melynek 5 komponense van, melyek mindegyike fa? Általában hány éle van egy $n$ csúcsú, $k$ komponensű körmentes gráfnak?

b) Mutass két olyan számozott fát, melyek nem azonosak, de izomorfak!

c) Egy fa Prüfer-kódja csupa különböző számot tartalmaz. Hogy néz ki a fa?

**Megoldás.**

a) Ha a komponensek $n_1, \dots, n_k$ csúcsú fák ($n_1 + \dots + n_k = n$), akkor az $i$-edik komponensnek $n_i - 1$ éle van, így az élek száma
$$\sum_{i=1}^k (n_i - 1) = n - k.$$
Egy körmentes gráf komponensei fák, tehát **$n$ csúcsú, $k$ komponensű körmentes gráfnak $n - k$ éle van**. A konkrét esetben: **$100 - 5 = 95$ él.**

b) Például a $\{1, 2, 3\}$ csúcshalmazon az $1 - 2 - 3$ út (élei $\{1,2\}, \{2,3\}$) és a $2 - 1 - 3$ út (élei $\{1,2\}, \{1,3\}$). Mindkettő $3$ csúcsú út, tehát izomorfak, de az élhalmazuk különböző, így számozott fákként nem azonosak. (Az első fában a $2$, a másodikban az $1$ a középső csúcs.)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  pt/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % 1-2-3 ut
  \begin{scope}[xshift=0cm]
    \node[font=\small\bfseries] at (1, 0.8) {$T_1: E = \{\{1,2\}, \{2,3\}\}$};
    \node[pt] (1) at (0, 0) {1};
    \node[pt] (2) at (1, 0) {2};
    \node[pt] (3) at (2, 0) {3};
    \draw[thick] (1) -- (2) -- (3);
  \end{scope}

  % 2-1-3 ut
  \begin{scope}[xshift=6cm]
    \node[font=\small\bfseries] at (1, 0.8) {$T_2: E = \{\{1,2\}, \{1,3\}\}$};
    \node[pt] (2b) at (0, 0) {2};
    \node[pt] (1b) at (1, 0) {1};
    \node[pt] (3b) at (2, 0) {3};
    \draw[thick] (2b) -- (1b) -- (3b);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

c) A Prüfer-kódban az $i$ csúcs pontosan $\deg(i) - 1$-szer szerepel. Ha a kód $n - 2$ eleme csupa különböző, akkor $n - 2$ csúcs pontosan egyszer szerepel, ezek foka $2$; a maradék $2$ csúcs nem szerepel, ezek levelek. **A fa tehát egy út** (egy fa, amelynek minden csúcsa legfeljebb másodfokú, út), és a kódban éppen az út belső csúcsai szerepelnek. Megfordítva, minden út kódja csupa különböző számból áll, mert minden belső csúcs foka $2$. (A kód a belső csúcsokat általában nem az úton elfoglalt sorrendjükben sorolja fel.)

::: elmelet
**Elméleti háttér — erdők élszáma és a Prüfer-kód fokszám-tulajdonsága.** Egy fának eggyel kevesebb éle van, mint csúcsa; körmentes gráfra (erdőre) ebből komponensenként összegezve $|E| = n - k$. Megfordítva, egy $n$ csúcsú, $n - k$ élű gráf pontosan akkor körmentes, ha $k$ komponense van. A Prüfer-kódnál a kulcs: az $i$ szám annyiszor kerül a kódba, ahányszor egy szomszédját letépjük, és ez $\deg(i) - 1$ — így a kódból azonnal leolvasható a fokszámsorozat, és a levelek pontosan a kódban nem szereplő csúcsok. Az „izomorf” és az „azonos” (számozott fáknál: ugyanaz az élhalmaz) fogalmát gondosan meg kell különböztetni: a Cayley-tétel ($n^{n-2}$) a számozott fákat számolja, nem az izomorfia-osztályokat.
:::

## 77. feladat

Határozd meg az alábbi fák Prüfer-kódját!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \begin{scope}
    \node[pt, label=above:{4}] (4) at (0, 2) {};
    \node[pt, label=above:{8}] (8) at (1, 2) {};
    \node[pt, label=left:{5}] (5) at (0, 1) {};
    \node[pt, label=above right:{1}] (1) at (1, 1) {};
    \node[pt, label=right:{7}] (7) at (2, 1) {};
    \node[pt, label=left:{6}] (6) at (0, 0) {};
    \node[pt, label=above:{2}] (2) at (1, 0) {};
    \node[pt, label=right:{3}] (3) at (2, 0) {};
    \draw (4) -- (1); \draw (8) -- (1); \draw (5) -- (1); \draw (1) -- (7);
    \draw (5) -- (6); \draw (5) -- (2); \draw (2) -- (3);
  \end{scope}
  \begin{scope}[xshift=5.2cm, yshift=0.6cm]
    \node[pt, label=above:{6}] (6) at (-1, 0.6) {};
    \node[pt, label=below:{5}] (5) at (-1, -0.6) {};
    \node[pt, label=below:{4}] (4) at (0, 0) {};
    \node[pt, label=above:{3}] (3) at (1, 0) {};
    \node[pt, label=right:{7}] (7) at (1, -0.8) {};
    \node[pt, label=below right:{2}] (2) at (2, 0) {};
    \node[pt, label=right:{8}] (8) at (2, -0.8) {};
    \node[pt, label=right:{1}] (1) at (3, 0) {};
    \node[pt, label=right:{9}] (9) at (1.5, 0.8) {};
    \node[pt, label=right:{11}] (11) at (1.0, 1.5) {};
    \node[pt, label=right:{10}] (10) at (2.4, 0.8) {};
    \draw (6) -- (4); \draw (5) -- (4); \draw (4) -- (3); \draw (3) -- (7); \draw (3) -- (2);
    \draw (2) -- (8); \draw (2) -- (1); \draw (2) -- (9); \draw (9) -- (11); \draw (2) -- (10);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

**Bal oldali fa** ($n = 8$, a kód $6$ hosszú). Élei: $\{1,4\}, \{1,8\}, \{1,5\}, \{1,7\}, \{5,6\}, \{5,2\}, \{2,3\}$. Kezdetben a levelek: $3, 4, 6, 7, 8$. Mindig a legkisebb levelet tépjük le, és a szomszédját jegyezzük fel:

| levél (mit) | 3 | 2 | 4 | 6 | 5 | 7 | *1* |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| szomszéd (hova) | **2** | **5** | **1** | **5** | **1** | **1** | *8* |

(A $3$ letépése után a $2$ levéllé válik és ő a legkisebb; a $6$ letépése után az $5$ válik levéllé.) **A Prüfer-kód: $(2, 5, 1, 5, 1, 1)$.**

*Ellenőrzés:* $\deg(1) = 4$ és az $1$ háromszor szerepel; $\deg(5) = 3$, kétszer; $\deg(2) = 2$, egyszer; a levelek nem szerepelnek.

**Jobb oldali fa** ($n = 11$, a kód $9$ hosszú). Élei: $\{4,6\}, \{4,5\}, \{4,3\}, \{3,7\}, \{3,2\}, \{2,8\}, \{2,1\}, \{2,9\}, \{9,11\}, \{2,10\}$. Kezdetben a levelek: $1, 5, 6, 7, 8, 10, 11$.

| levél (mit) | 1 | 5 | 6 | 4 | 7 | 3 | 8 | 10 | 2 | *9* |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| szomszéd (hova) | **2** | **4** | **4** | **3** | **3** | **2** | **2** | **2** | **9** | *11* |

**A Prüfer-kód: $(2, 4, 4, 3, 3, 2, 2, 2, 9)$.**

*Ellenőrzés:* $\deg(2) = 5$, a $2$ négyszer szerepel; $\deg(3) = \deg(4) = 3$, kétszer-kétszer; $\deg(9) = 2$, egyszer.

::: elmelet
**Elméleti háttér — a Prüfer-kódolás.** Egy $n \ge 2$ csúcsú számozott fából $n - 2$-szer letépjük a **legkisebb sorszámú levelet**, és feljegyezzük a **szomszédját**. Letépés után új levelek keletkezhetnek (itt a $2$, az $5$, a $4$, a $3$), ezért minden lépésben újra meg kell keresni a legkisebb levelet. A legnagyobb sorszámú csúcs ($n$) sosem kerül letépésre, így az utolsó, meg nem jegyzett él mindig az $n$-be fut. Önellenőrzésre a fokszám-tulajdonság szolgál: az $i$ csúcs $\deg(i) - 1$-szer szerepel a kódban.
:::

## 78. feladat

Rajzoljuk le azt a fát, melynek Prüfer-kódja **a)** $1, 2, 3, 4, 5, 4, 3$; **b)** $2, 5, 10, 1, 9, 3, 8$.

**Megoldás.**

a) A kód $7$ hosszú, tehát $n = 9$, a csúcsok $1, \dots, 9$. Dekódolás: minden lépésben a legkisebb olyan, még fel nem használt szám a levél, amely a kód **hátralevő** részében nem szerepel; ezt a hátralevő kód első elemével kötjük össze.

| lépés | hátralevő kód | levél | szomszéd |
|:-:|:--|:-:|:-:|
| 1 | $1, 2, 3, 4, 5, 4, 3$ | 6 | 1 |
| 2 | $2, 3, 4, 5, 4, 3$ | 1 | 2 |
| 3 | $3, 4, 5, 4, 3$ | 2 | 3 |
| 4 | $4, 5, 4, 3$ | 7 | 4 |
| 5 | $5, 4, 3$ | 8 | 5 |
| 6 | $4, 3$ | 5 | 4 |
| 7 | $3$ | 4 | 3 |
| — | (a két megmaradó csúcs) | 3 | 9 |

A végén megmaradó két csúcs a $3$ és a $9$. **Élek:** $\{6,1\}, \{1,2\}, \{2,3\}, \{7,4\}, \{8,5\}, \{5,4\}, \{4,3\}, \{3,9\}$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \node[pt, label=above:{6}] (6) at (0, 0) {};
  \node[pt, label=above:{1}] (1) at (1, 0) {};
  \node[pt, label=above:{2}] (2) at (2, 0) {};
  \node[pt, label=above:{3}] (3) at (3, 0) {};
  \node[pt, label=above:{9}] (9) at (4, 0) {};
  \node[pt, label=left:{4}] (4) at (3, -1) {};
  \node[pt, label=left:{7}] (7) at (2.3, -1.8) {};
  \node[pt, label=right:{5}] (5) at (3.7, -1.8) {};
  \node[pt, label=right:{8}] (8) at (3.7, -2.7) {};
  \draw (6) -- (1) -- (2) -- (3) -- (9); \draw (3) -- (4); \draw (4) -- (7); \draw (4) -- (5); \draw (5) -- (8);
\end{tikzpicture}
\end{adjustbox}
\end{center}

*Ellenőrzés:* a $3$ és a $4$ kétszer szerepel a kódban, fokuk $3$; az $1, 2, 5$ egyszer, fokuk $2$; a levelek $6, 7, 8, 9$.

b) **Ilyen fa nincs.** A kód $7$ hosszú, tehát egy $n = 9$ csúcsú, $1, \dots, 9$ számozású fa kódja volna — de a kódban szerepel a $10$, ami nem csúcs. (Egy $10$ csúcsú fa kódja $8$ hosszú volna.) Az $n$ csúcsú fák Prüfer-kódjai pontosan az $[n]^{n-2}$ halmaz elemei; a $2, 5, 10, 1, 9, 3, 8$ sorozat nem eleme $[9]^7$-nek.

::: elmelet
**Elméleti háttér — dekódolás és a kódok halmaza.** A dekódolásnál az első letépett levél a kódban nem szereplő legkisebb szám (a levelek pontosan a kódban nem szereplő csúcsok), szomszédja a kód első eleme; ezután a kód első elemét elhagyjuk, a levelet „elhasználtnak” jelöljük, és ugyanígy folytatjuk. A végén két fel nem használt csúcs marad, ezeket összekötjük (az egyik mindig $n$). A Prüfer-megfeleltetés bijekció az $n$ csúcsú számozott fák és az $[n]^{n-2}$ sorozatok között; ebből jön a Cayley-tétel ($n^{n-2}$ fa). Egy sorozat tehát pontosan akkor Prüfer-kód, ha hossza $n - 2$ és minden eleme $1$ és $n$ közé esik.
:::

## 79. feladat

Hány olyan fa van $n$ számozott csúcson, **a)** ami nem egy csillag; **b)** amelynek minden csúcsa legfeljebb másodfokú; **c)** amelyben az 1 indexű csúcs elsőfokú?

**Megoldás.**

A Cayley-tétel szerint az összes számozott fa száma $n^{n-2}$.

a) Egy csillagot a középpontja egyértelműen meghatároz, és $n \ge 3$ esetén a középpont is egyértelmű (az egyetlen nem levél), tehát $n$ csillag van. Így **$n \ge 3$-ra $n^{n-2} - n$** fa nem csillag. ($n \le 2$-re az egyetlen fa csillag, a válasz $0$; $n = 3$-ra a képlet is $0$-t ad, hiszen minden $3$ csúcsú fa út, azaz csillag.)

b) Egy fa, amelynek minden foka legfeljebb $2$, egy **út**. Egy út a csúcsok egy sorrendje, de a két irányból olvasott sorrend ugyanazt az utat adja (tehénszabály), így **$n \ge 2$-re $\frac{n!}{2}$** ilyen fa van ($n = 1$-re $1$).

c) Az $1$ csúcs pontosan akkor levél, ha **nem szerepel a Prüfer-kódban**. Az ilyen kódok olyan $n - 2$ hosszú sorozatok, amelyek elemei a $2, \dots, n$ számok közül kerülnek ki: **$(n-1)^{n-2}$** fa ($n \ge 2$).

*Ellenőrzés $n = 3$-ra:* $3$ fa van (melyik csúcs van középen); ebből $2$-ben levél az $1$, és valóban $(3-1)^1 = 2$.

::: elmelet
**Elméleti háttér — leszámlálás Prüfer-kóddal.** A Prüfer-kód bijekciója a fák egy-egy tulajdonságát a kódok egyszerű tulajdonságává fordítja: „$i$ levél” $\iff$ „$i$ nem szerepel a kódban”, „$\deg(i) = d$” $\iff$ „$i$ pontosan $d - 1$-szer szerepel”. Ezért a fokszámra vonatkozó feltételek ismétléses variációk és permutációk számolására vezetnek; például a $d_1, \dots, d_n$ fokszámú fák száma $\frac{(n-2)!}{\prod_i (d_i - 1)!}$. A csillagok kódja konstans ($c, c, \dots, c$), az utak kódja csupa különböző elemből áll (76. c) feladat) — ez is egy út a b) részhez: $n(n-1)\cdots 3 = \frac{n!}{2}$ sorozat áll különböző elemekből.
:::

## 80. feladat

Legyen $G$ egy élsúlyozott teljes gráf $n$ számozott csúcson, aminek az $(1, 2)$ éle 1 súlyú, a többi pedig 2 súlyú. Hány minimális súlyú feszítőfája van $G$-nek?

**Megoldás.**

Minden feszítőfának $n - 1$ éle van. Ha a fa tartalmazza az $\{1, 2\}$ élt, a súlya $1 + 2(n-2) = 2n - 3$; ha nem, $2(n - 1) = 2n - 2$. A minimális súlyú feszítőfák tehát **pontosan az $\{1, 2\}$ élt tartalmazó feszítőfák** (ilyen van, pl. a Kruskal-algoritmus elsőként ezt az élt választja). Ezeket kell megszámolni.

**1. megoldás (kettős leszámlálás).** Számoljuk meg a (feszítőfa, a fa egy éle) párokat. Egyrészt $n^{n-2}$ fa van, mindegyiknek $n - 1$ éle: $n^{n-2}(n - 1)$ pár. Másrészt a $K_n$ szimmetriája miatt (a csúcsok átszámozása élt élbe, fát fába visz) minden él ugyanannyi, mondjuk $t$ fában szerepel, és $\binom{n}{2}$ él van: $\binom{n}{2} t$ pár. Tehát
$$t = \frac{n^{n-2}(n-1)}{\binom{n}{2}} = \frac{n^{n-2}(n-1) \cdot 2}{n(n-1)} = 2n^{n-3}.$$

**2. megoldás (Prüfer-kóddal).** Húzzuk össze az $\{1, 2\}$ élt egyetlen $v^*$ csúccsá. Egy $\{1, 2\}$-t tartalmazó $T$ feszítőfából így egy $n - 1$ csúcsú (a $v^*, 3, 4, \dots, n$ csúcsokon) számozott $T'$ fa lesz, és $T$-t a $T'$ és az a választás határozza meg, hogy a $v^*$-ra illeszkedő $\deg_{T'}(v^*)$ él mindegyike az $1$-be vagy a $2$-be fut. Tehát a keresett szám
$$\sum_{T'} 2^{\deg_{T'}(v^*)} = 2 \sum_{T'} 2^{\deg_{T'}(v^*) - 1}.$$
A $T'$ Prüfer-kódja $n - 3$ hosszú sorozat $n - 1$ jelből, és $\deg_{T'}(v^*) - 1$ a $v^*$ előfordulásainak száma a kódban. Ha a kód minden pozíciójához $2$ súlyt rendelünk, ha ott $v^*$ áll, és $1$-et különben, akkor $2^{\deg(v^*) - 1}$ a súlyok szorzata, és az összes kódra összegezve
$$\sum_{T'} 2^{\deg_{T'}(v^*) - 1} = (\underbrace{2}_{v^*} + \underbrace{1 + \dots + 1}_{n - 2})^{n - 3} = n^{n-3}.$$

**A minimális feszítőfák száma $2n^{n-3}$** ($n \ge 2$; $n = 2$-re $1$, $n = 3$-ra $2$).

::: elmelet
**Elméleti háttér — a legolcsóbb él mindig benne van; adott élt tartalmazó fák.** Ha egy gráfban egyetlen legkisebb súlyú él van, akkor minden minimális feszítőfa tartalmazza: ha egy $T$ fa nem tartalmazná, $T + e$ egyetlen körén van egy $e$-nél nehezebb él, amelyet elhagyva olcsóbb feszítőfát kapnánk. Az adott élt tartalmazó feszítőfák száma $K_n$-ben $2n^{n-3}$; általánosabban, egy rögzített, $a_1, \dots, a_k$ csúcsú komponensekből álló feszítő erdőt tartalmazó fák száma $K_n$-ben $n^{k-2} a_1 a_2 \cdots a_k$ (itt $k = n - 1$, egy komponens $2$ csúcsú: $n^{n-3} \cdot 2$). A 2. megoldás súlyozott Prüfer-összegzése ennek a képletnek a bizonyítási ötlete is.
:::

## 81. feladat

Adjuk meg az ábrán látható gráf egy minimális súlyú feszítőfáját! Hány különböző minimális súlyú feszítőfája van?

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.05,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt},
  w/.style={fill=white, inner sep=1pt, font=\small}
]
  \node[pt] (T) at (4, 3.2) {};
  \node[pt] (L) at (1.3, 2.1) {};
  \node[pt] (R) at (6.7, 2.1) {};
  \node[pt] (M) at (2.9, 1.6) {};
  \node[pt] (N) at (5.1, 1.6) {};
  \node[pt] (BL) at (0.8, 0.3) {};
  \node[pt] (BM) at (4, 0.3) {};
  \node[pt] (BR) at (7.2, 0.3) {};
  \draw (L) -- node[w] {1} (T);
  \draw (M) -- node[w, pos=0.6] {1} (T);
  \draw (L) -- node[w] {1} (M);
  \draw (T) -- node[w, pos=0.45] {4} (N);
  \draw (T) -- node[w] {4} (R);
  \draw (M) -- node[w] {2} (N);
  \draw (N) -- node[w] {4} (R);
  \draw (L) -- node[w] {3} (BL);
  \draw (M) -- node[w] {6} (BL);
  \draw (M) -- node[w] {2} (BM);
  \draw (N) -- node[w] {2} (BM);
  \draw (N) -- node[w] {6} (BR);
  \draw (R) -- node[w] {5} (BR);
  \draw (BL) -- node[w] {6} (BM);
  \draw (BM) -- node[w] {6} (BR);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

Nevezzük el a csúcsokat: $T$ a csúcs, $L$ és $R$ a bal, illetve jobb felső, $M$ és $N$ a két középső, $P$, $Q$, $S$ az alsó (bal, középső, jobb) csúcs. Az élek súly szerint:

- $1$: $LT$, $MT$, $LM$ (háromszög);
- $2$: $MN$, $MQ$, $NQ$ (háromszög);
- $3$: $LP$;
- $4$: $TN$, $TR$, $NR$;
- $5$: $RS$;
- $6$: $MP$, $NS$, $PQ$, $QS$.

**Kruskal-algoritmus** (mindig a legolcsóbb olyan élt vesszük, amely nem zár be kört):

1. Az $1$ súlyú háromszögből $2$ élt vehetünk (a harmadik kört zárna): $\{L, T, M\}$ összefügg.
2. A $2$ súlyú háromszögből $2$ élt: $\{L, T, M, N, Q\}$ összefügg.
3. $LP$ ($3$): $P$ is bekerül.
4. A $4$ súlyú élek közül $TN$ kört zárna; $TR$ és $NR$ közül pontosan egyet vehetünk: $R$ bekerül.
5. $RS$ ($5$): $S$ is bekerül. Ezzel $7 = 8 - 1$ élünk van, a fa kész.

Egy minimális feszítőfa például: $LT, MT, MN, MQ, LP, NR, RS$ (vastag élek az ábrán). **A súlya $1 + 1 + 2 + 2 + 3 + 4 + 5 = 18$.**

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.05,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt},
  w/.style={fill=white, inner sep=1pt, font=\small},
  t/.style={line width=2.2pt},
  n/.style={draw=black!40}
]
  \node[pt, label=above:{$T$}] (T) at (4, 3.2) {};
  \node[pt, label=left:{$L$}] (L) at (1.3, 2.1) {};
  \node[pt, label=right:{$R$}] (R) at (6.7, 2.1) {};
  \node[pt, label=below left:{$M$}] (M) at (2.9, 1.6) {};
  \node[pt, label=below right:{$N$}] (N) at (5.1, 1.6) {};
  \node[pt, label=below:{$P$}] (BL) at (0.8, 0.3) {};
  \node[pt, label=below:{$Q$}] (BM) at (4, 0.3) {};
  \node[pt, label=below:{$S$}] (BR) at (7.2, 0.3) {};
  \draw[t] (L) -- node[w] {1} (T);
  \draw[t] (M) -- node[w, pos=0.6] {1} (T);
  \draw[n] (L) -- node[w] {1} (M);
  \draw[n] (T) -- node[w, pos=0.45] {4} (N);
  \draw[n] (T) -- node[w] {4} (R);
  \draw[t] (M) -- node[w] {2} (N);
  \draw[t] (N) -- node[w] {4} (R);
  \draw[t] (L) -- node[w] {3} (BL);
  \draw[n] (M) -- node[w] {6} (BL);
  \draw[t] (M) -- node[w] {2} (BM);
  \draw[n] (N) -- node[w] {2} (BM);
  \draw[n] (N) -- node[w] {6} (BR);
  \draw[t] (R) -- node[w] {5} (BR);
  \draw[n] (BL) -- node[w] {6} (BM);
  \draw[n] (BM) -- node[w] {6} (BR);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Hány minimális feszítőfa van?** Minden minimális feszítőfa megkapható a Kruskal-algoritmussal, ha az egyenlő súlyú éleket alkalmas sorrendben vizsgáljuk. Ráadásul minden $w$-re igaz, hogy egy minimális feszítőfa legfeljebb $w$ súlyú élei a legfeljebb $w$ súlyú élek gráfjának egy feszítő erdőjét alkotják (ugyanannyi komponenssel). A választási lehetőségek szintenként:

- $1$-es szint: a háromszög $3$ feszítőfája közül bármelyik — $3$ lehetőség;
- $2$-es szint: az $\{L, T, M\}$ összehúzása után az $MN$, $MQ$, $NQ$ élek háromszöget alkotnak — $3$ lehetőség;
- $3$-as szint: $LP$ kötelező — $1$;
- $4$-es szint: $TN$ kört zárna, $TR$ és $NR$ közül pontosan az egyik — $2$ lehetőség;
- $5$-ös szint: $RS$ kötelező — $1$.

A választások függetlenek, így **$3 \cdot 3 \cdot 2 = 18$ különböző minimális súlyú feszítőfa** van (mind $18$ súlyú).

::: elmelet
**Elméleti háttér — Kruskal-algoritmus és a minimális feszítőfák szerkezete.** A mohó (optimista) Kruskal-algoritmus a súly szerint növekvő sorrendben veszi az éleket, és minden olyat megtart, amely nem zár be kört; mindig minimális feszítőfát ad. Ha a súlyok különbözők, a minimális feszítőfa egyértelmű; egyenlő súlyoknál a döntetlenek feloldása adja a különböző optimumokat. Minden $w$ küszöbre a minimális feszítőfa $\le w$ súlyú élei a $G_{\le w}$ gráf (a $\le w$ súlyú élek) feszítő erdőjét alkotják; így a minimális feszítőfák száma szintenként szorzódik: minden szinten a korábbi komponensek összehúzásával kapott (multi)gráf feszítő erdőinek száma számít. Itt minden szint egy kis háromszög vagy párhuzamos élpár volt.
:::

## 82. feladat

Egy fa Prüfer-kódja $1, 3, x, 3, 2, 2, x, 4, 5$. Mi lehet az $x$ legkisebb értéke, ha a fában minden csúcs foka legfeljebb 3? Rajzold is fel a kapott fát!

**Megoldás.**

A kód $9$ hosszú, így $n = 11$, és $x \in \{1, \dots, 11\}$. Az $i$ csúcs foka $1 + (\text{az } i \text{ előfordulásainak száma})$, tehát a feltétel: **egyik szám sem szerepelhet $2$-nél többször** a kódban. Az $x$ nélkül: az $1$, a $4$, az $5$ egyszer, a $2$ és a $3$ kétszer szerepel. Az $x$ kétszer szerepel, így

- $x \in \{2, 3\}$ esetén ez a szám $4$-szer szerepelne (fok $5$);
- $x \in \{1, 4, 5\}$ esetén $3$-szor (fok $4$);
- $x = 6$ esetén a $6$ kétszer szerepel (fok $3$) — ez jó.

**Az $x$ legkisebb értéke $6$.** A kód $(1, 3, 6, 3, 2, 2, 6, 4, 5)$, dekódolva:

| lépés | hátralevő kód | levél | szomszéd |
|:-:|:--|:-:|:-:|
| 1 | $1, 3, 6, 3, 2, 2, 6, 4, 5$ | 7 | 1 |
| 2 | $3, 6, 3, 2, 2, 6, 4, 5$ | 1 | 3 |
| 3 | $6, 3, 2, 2, 6, 4, 5$ | 8 | 6 |
| 4 | $3, 2, 2, 6, 4, 5$ | 9 | 3 |
| 5 | $2, 2, 6, 4, 5$ | 3 | 2 |
| 6 | $2, 6, 4, 5$ | 10 | 2 |
| 7 | $6, 4, 5$ | 2 | 6 |
| 8 | $4, 5$ | 6 | 4 |
| 9 | $5$ | 4 | 5 |
| — | (a két megmaradó csúcs) | 5 | 11 |

**Élek:** $\{7,1\}, \{1,3\}, \{8,6\}, \{9,3\}, \{3,2\}, \{10,2\}, \{2,6\}, \{6,4\}, \{4,5\}, \{5,11\}$. A fa egy $7 - 1 - 3 - 2 - 6 - 4 - 5 - 11$ út, amelynek $3$, $2$, $6$ csúcsaira egy-egy levél ($9$, $10$, $8$) csatlakozik:

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \foreach \v/\x in {7/0, 1/1, 3/2, 2/3, 6/4, 4/5, 5/6, 11/7} { \node[pt, label=above:{\v}] (n\v) at (\x, 0) {}; }
  \node[pt, label=below:{9}] (n9) at (2, -1) {};
  \node[pt, label=below:{10}] (n10) at (3, -1) {};
  \node[pt, label=below:{8}] (n8) at (4, -1) {};
  \draw (n7) -- (n1) -- (n3) -- (n2) -- (n6) -- (n4) -- (n5) -- (n11);
  \draw (n3) -- (n9); \draw (n2) -- (n10); \draw (n6) -- (n8);
\end{tikzpicture}
\end{adjustbox}
\end{center}

Minden fok legfeljebb $3$ (a $2$, $3$, $6$ csúcsoké pontosan $3$).

::: elmelet
**Elméleti háttér — fokszámkorlát Prüfer-kódban.** Mivel $\deg(i) = 1 + (\text{az } i \text{ előfordulásainak száma})$, a „minden fok legfeljebb $D$” feltétel azt jelenti, hogy egyik szám sem szerepel $D - 1$-nél többször a kódban. Ismeretlen kódelemeknél tehát a már meglévő előfordulásokat kell megszámolni, és azt a legkisebb értéket keresni, amelynél egyik szám sem lépi túl a korlátot. A dekódolás után érdemes a fokszámokat ellenőrizni.
:::

## 83. feladat

Olyan fát szeretnék készíteni, melyben csak két különböző fokszám fordul elő: az egyik fajta 9-szer, a másik fajta 92-szer. Mi lehet a szóban forgó két fokszám?

**Megoldás.**

A fának $n = 9 + 92 = 101$ csúcsa és $100$ éle van, így a fokszámok összege $2 \cdot 100 = 200$. Egy legalább $2$ csúcsú fában van levél, tehát az egyik fokszám $1$.

- Ha $9$ levél van és $92$ darab $d$ fokú csúcs: $9 + 92d = 200$, $92d = 191$ — nem egész. Lehetetlen.
- Ha $92$ levél van és $9$ darab $d$ fokú csúcs: $92 + 9d = 200$, $9d = 108$, $d = 12$.

**A két fokszám csak $1$ és $12$ lehet** ($92$ levél, $9$ darab $12$ fokú csúcs). Ilyen fa létezik: vegyünk egy $9$ csúcsú utat; a két végpontjára $11$-$11$, a $7$ belső csúcsára $10$-$10$ levelet kötve minden útcsúcs foka $12$ lesz, a levelek száma $2 \cdot 11 + 7 \cdot 10 = 92$. (Általában is: $\sum d_i = 2(n - 1)$, $d_i \ge 1$ esetén mindig van ilyen fa.)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  hub/.style={circle, draw=blue!80!black, fill=blue!15, inner sep=2pt, font=\scriptsize\bfseries},
  leaf/.style={circle, draw=black, fill=black, inner sep=1.2pt}
]
  \node[hub, label=above:{\scriptsize $v_1 \ (d=12)$}] (v1) at (0, 0) {};
  \node[hub, label=above:{\scriptsize $v_2 \ (d=12)$}] (v2) at (2.2, 0) {};
  \node[font=\small] (dots) at (3.9, 0) {$\dots$};
  \node[hub, label=above:{\scriptsize $v_8 \ (d=12)$}] (v8) at (5.6, 0) {};
  \node[hub, label=above:{\scriptsize $v_9 \ (d=12)$}] (v9) at (7.8, 0) {};
  \draw[very thick, blue!80!black] (v1) -- (v2) -- (dots) -- (v8) -- (v9);
  \foreach \k/\dx in {1/-0.5, 2/-0.15, 3/0.2, 4/0.5} {
    \node[leaf] (l1\k) at (\dx, -1.0) {}; \draw (v1) -- (l1\k);
    \node[leaf] (l2\k) at (2.2+\dx, -1.0) {}; \draw (v2) -- (l2\k);
    \node[leaf] (l8\k) at (5.6+\dx, -1.0) {}; \draw (v8) -- (l8\k);
    \node[leaf] (l9\k) at (7.8+\dx, -1.0) {}; \draw (v9) -- (l9\k);
  }
  \node[font=\tiny] at (0, -1.35) {$11$ levél};
  \node[font=\tiny] at (2.2, -1.35) {$10$ levél};
  \node[font=\tiny] at (5.6, -1.35) {$10$ levél};
  \node[font=\tiny] at (7.8, -1.35) {$11$ levél};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — fák fokszámsorozatai.** Egy $d_1, \dots, d_n$ ($n \ge 2$) sorozat pontosan akkor egy fa fokszámsorozata, ha minden $d_i \ge 1$ és $\sum d_i = 2(n - 1)$. A szükségesség a kézfogási lemmából és az élszámból ($n - 1$) jön; az elégségesség például Prüfer-kóddal: írjuk le az $i$ számot $d_i - 1$-szer, ez $\sum (d_i - 1) = n - 2$ hosszú sorozat, tehát egy fa kódja, amelyben $\deg(i) = d_i$. Itt a két feltétel egy lineáris diofantoszi egyenletet ad.
:::

## 84. feladat

Bergengócia három nagy szigetből áll. Mindhárom szigeten 10-10 város található. A Bergengóciai Közlekedési Minisztérium szeretné elérni, hogy bármely városból bármelyikbe el lehessen jutni tömegközlekedéssel (esetleg átszállásokkal). Ehhez városok között indíthatnak közvetlen járatokat. Bármely két azonos szigeten lévő város között indulhat buszjárat, melynek költsége évi 1 millió buznyák. Bármely két különböző szigeten lévő város között indulhat hajójárat, melynek költsége évi 2 millió buznyák. A Minisztérium célja természetesen, hogy a lehető legolcsóbban lehessen üzemeltetni a hálózatot.

a) Mennyi ez a minimális üzemeltetési költség éves szinten?

b) Hányféleképpen nézhet ki egy minimális üzemeltetési költséggel működő hálózat?

**Megoldás.**

Modell: a $30$ város a csúcsok, a lehetséges járatok az élek (teljes gráf), a buszjáratok súlya $1$, a hajójáratoké $2$ (millió buznyák). Egy hálózat akkor jó, ha összefüggő feszítő részgráf. Minimális költségű hálózat **fa**: ha volna benne kör, a kör egy élét elhagyva olcsóbb, még mindig összefüggő hálózatot kapnánk. Tehát minimális súlyú feszítőfát keresünk.

a) Egy feszítőfának $29$ éle van; legyen $b$ a buszjáratok, $h$ a hajójáratok száma, $b + h = 29$. Egy szigeten belüli buszjáratok körmentesek, így szigetenként legfeljebb $9$, összesen $b \le 27$, tehát $h \ge 2$. A költség
$$b + 2h = 29 + h \ge 31.$$
Egyenlőség pontosan akkor van, ha $h = 2$ és $b = 27$, vagyis **minden szigeten a buszjáratok a sziget $10$ városának egy feszítőfáját alkotják** ($9$ él), és a **$2$ hajójárat a három szigetet összeköti**. Ilyen hálózat létezik, tehát **a minimális költség évi $31$ millió buznyák.**

b) A minimális hálózatokat a fenti szerkezet szerint választjuk ki:

- Szigetenként a buszhálózat a $10$ város egy feszítőfája: a Cayley-tétel szerint $10^8$-féle, a három szigeten együtt $(10^8)^3 = 10^{24}$.
- A $2$ hajójárat a három szigetet „fává” köti: el kell dönteni, melyik sziget van középen ($3$-féle), és mindkét hajójárat egy-egy végpontját a középső szigeten ($10$-féle) és a másik szigeten ($10$-féle) kell kiválasztani: $3 \cdot 100 \cdot 100 = 3 \cdot 10^4$.

**Összesen $10^{24} \cdot 3 \cdot 10^4 = 3 \cdot 10^{28}$ minimális költségű hálózat** van.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=black, inner sep=1.4pt}
]
  \foreach \i/\x/\lbl in {1/0/1. sziget, 2/3.8/2. sziget (középső), 3/7.6/3. sziget} {
    \draw[rounded corners=10pt, fill=green!8, draw=green!50!black, thick] (\x-1.2, -0.9) rectangle (\x+1.2, 0.9);
    \node[font=\scriptsize\bfseries, green!40!black] at (\x, 1.18) {\lbl};
    \node[font=\tiny] at (\x, -1.2) {$10$ város, $9$ busz ($10^8$ fa)};
    \node[pt] (a\i) at (\x-0.6, 0.3) {};
    \node[pt] (b\i) at (\x-0.1, -0.3) {};
    \node[pt] (c\i) at (\x+0.5, 0.4) {};
    \node[pt] (d\i) at (\x+0.7, -0.2) {};
    \node[pt] (e\i) at (\x-0.7, -0.4) {};
    \draw[thick] (e\i) -- (a\i) -- (b\i) -- (c\i) -- (d\i);
  }
  \draw[very thick, blue!80!black, dashed] (d1) to[bend left=18] node[above, font=\scriptsize] {hajó ($2\text{ M}$)} (a2);
  \draw[very thick, blue!80!black, dashed] (d2) to[bend left=18] node[above, font=\scriptsize] {hajó ($2\text{ M}$)} (a3);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — minimális feszítőfa két súlyértékkel.** Ha az élsúlyok csak kétfélék, a minimális feszítőfa szerkezete közvetlenül leolvasható: a Kruskal-algoritmus először a könnyű élek gráfjának egy feszítő erdőjét építi fel (itt három $K_{10}$ feszítőfáit), majd a komponenseket a lehető legkevesebb nehéz éllel (komponensszám mínusz $1$) köti össze. A leszámlálásnál a két szint függetlenül választható; a komponensek összekötésének száma a „szuper-csúcsokon” vett fák száma, élenként a végpontok választásával súlyozva — ez az $n^{k-2} a_1 \cdots a_k$ képlet ($30^{1} \cdot 10^3 = 3 \cdot 10^4$).
:::

## 85*. feladat

Legyen $G$ véges, összefüggő, élsúlyozott gráf, $T_1$ és $T_2$ pedig két minimális feszítőfája. Bizonyítsd be, hogy bármely $e \in E(T_1) \setminus E(T_2)$ élhez található olyan $f \in E(T_2) \setminus E(T_1)$ él, amelyre mind $T_1 - e + f$, mind $T_2 - f + e$ minimális feszítőfa.

**Megoldás.**

Legyen $w$ a súlyfüggvény és $W = w(T_1) = w(T_2)$ a minimális feszítőfák közös súlya.

*Az $f$ él kiválasztása.* Ha $T_1$-ből elhagyjuk az $e$ élt, két komponens marad; legyen ezek csúcshalmaza $S$ és $V \setminus S$. $T_1$-nek $e$ az egyetlen éle, amely $S$ és $V \setminus S$ között fut (a többi éle valamelyik komponensen belül van). Mivel $e \notin E(T_2)$, a $T_2 + e$ gráfban pontosan egy kör van, a $C$, amely tartalmazza $e$-t. A $C$ kör $e$ mentén átlép $S$ és $V \setminus S$ között, és mivel zárt, **még egyszer át kell lépnie**: van egy $f \ne e$ éle, amely szintén $S$ és $V \setminus S$ között fut. Mivel $f \in C \setminus \{e\} \subseteq E(T_2)$, és $T_1$-nek az $e$-n kívül nincs $S$ és $V \setminus S$ közötti éle, $f \notin E(T_1)$. Tehát $f \in E(T_2) \setminus E(T_1)$.

*Mindkét csere feszítőfát ad.* $T_1 - e + f$ feszítőfa, mert az $f$ él összeköti a $T_1 - e$ két komponensét ($n - 1$ éle van és összefüggő). $T_2 - f + e$ feszítőfa, mert $f$ a $T_2 + e$ egyetlen körén van, így elhagyva összefüggő gráf marad, $n - 1$ éllel.

*Mindkettő minimális.* A minimalitás miatt
$$W \le w(T_1 - e + f) = W - w(e) + w(f) \;\Rightarrow\; w(e) \le w(f),$$
$$W \le w(T_2 - f + e) = W - w(f) + w(e) \;\Rightarrow\; w(f) \le w(e).$$
Tehát $w(e) = w(f)$, és mindkét új fa súlya $W$: mindkettő minimális feszítőfa. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick}
]
  \draw[rounded corners=12pt, fill=black!5, draw=black!50, thick] (-2.4, -1.1) rectangle (-0.5, 1.1);
  \draw[rounded corners=12pt, fill=black!5, draw=black!50, thick] (0.5, -1.1) rectangle (2.4, 1.1);
  \node[font=\small\bfseries] at (-1.45, 1.38) {$S$};
  \node[font=\small\bfseries] at (1.45, 1.38) {$V \setminus S$};
  \node[pt] (u1) at (-0.9, 0.55) {};
  \node[pt] (v1) at (0.9, 0.55) {};
  \node[pt] (u2) at (-0.9, -0.55) {};
  \node[pt] (v2) at (0.9, -0.55) {};
  \node[pt] (s1) at (-1.8, 0.0) {};
  \node[pt] (s2) at (1.8, 0.0) {};
  \draw[very thick, red!80!black] (u1) -- node[above, font=\scriptsize\bfseries] {$e \in T_1 \setminus T_2$} (v1);
  \draw[very thick, blue!80!black] (u2) -- node[below, font=\scriptsize\bfseries] {$f \in T_2 \setminus T_1$} (v2);
  \draw[thick, blue!80!black, dashed] (u1) -- (s1) -- (u2);
  \draw[thick, blue!80!black, dashed] (v1) -- (s2) -- (v2);
  \node[font=\tiny, blue!80!black] at (-1.65, -0.78) {$T_2$-beli út};
  \node[font=\tiny, blue!80!black] at (1.65, -0.78) {$T_2$-beli út};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — vágások, körök és élcsere.** Egy fa egy élének elhagyása a csúcsokat két részre vágja, és a fa ennek az élnek a **fundamentális vágását** határozza meg; egy nem fabeli él hozzávétele pedig egyetlen **fundamentális kört** hoz létre. Egy kör és egy vágás mindig páros sok élben metszi egymást — ezért kellett lennie egy második átlépő élnek. Ez a „szimmetrikus báziscsere” tulajdonság (a matroidelmélet egyik alaptétele) mutatja, hogy bármely két minimális feszítőfa lépésenként, minimális feszítőfákon keresztül egymásba vihető, és hogy a minimális feszítőfák súlyainak multihalmaza mind ugyanaz.
:::

## 86. feladat (házi feladat)

Egy gráfban minden csúcs foka legfeljebb 5. Bizonyítsd be, hogy a csúcsok 3 színnel színezhetők úgy, hogy minden csúcsnak legfeljebb 1 vele megegyező színű szomszédja legyen.

**Megoldás.**

(A gráf véges.) Nevezzük **rossznak** az azonos színű csúcsokat összekötő éleket. Válasszunk a csúcsok $3$-színezései közül egy olyat, amelyben a rossz élek száma **minimális** (véges sok színezés van, így ilyen létezik). Megmutatjuk, hogy ebben minden csúcsnak legfeljebb $1$ azonos színű szomszédja van.

Tegyük fel, hogy egy $v$ csúcsnak legalább $2$ azonos színű szomszédja van. $v$-nek legfeljebb $5$ szomszédja van, ebből legalább $2$ a $v$ színével azonos, így a másik két szín együtt legfeljebb $3$ szomszédon fordul elő. Ezért valamelyik másik szín **legfeljebb $1$** szomszédon szerepel. Színezzük át $v$-t erre a színre: a $v$-re illeszkedő rossz élek száma legalább $2$-ről legfeljebb $1$-re csökken, a többi él nem változik. Így a rossz élek száma csökkent — ellentmondás a minimalitással. $\blacksquare$

::: elmelet
**Elméleti háttér — szélsőérték-elv színezéseknél (Lovász-féle „hibás” színezés).** Ugyanaz a módszer, mint a 75. feladatban: a rossz élek számát minimalizáljuk, és megmutatjuk, hogy egy hibás csúcs átszínezése javítana. Általánosan: ha $\Delta(G) \le d$ és $k$ színt használunk, akkor van olyan színezés, amelyben minden csúcsnak legfeljebb $\lfloor d/k \rfloor$ azonos színű szomszédja van (skatulyaelv: a legritkább szín legfeljebb $\lfloor d/k \rfloor$-szor fordul elő a szomszédok között). Itt $d = 5$, $k = 3$: $\lfloor 5/3 \rfloor = 1$. A $k = 2$ esetből a 75. feladat egy változata adódik.
:::

## 87. feladat (házi feladat)

Egy teljes gráf ponthalmaza $x_1, x_2, \dots, x_k, y_1, y_2, \dots, y_l$. Az $(x_i, x_j)$ élek költsége (súlya) 1, az $(y_i, y_j)$ éleké 2, az $(x_i, y_j)$ éleké 3. Hány legolcsóbb feszítőfája van a gráfnak és mennyibe kerülnek ezek?

**Megoldás.**

Legyen $k, l \ge 1$. Egy feszítőfának $k + l - 1$ éle van; legyen $a$ az $xx$-, $b$ az $yy$-, $c$ az $xy$-élek száma. A fa körmentes, így $a \le k - 1$ és $b \le l - 1$; továbbá $c \ge 1$, hiszen a fa összefüggő. A költség
$$a + 2b + 3c = 3(a + b + c) - 2a - b = 3(k + l - 1) - 2a - b \ge 3(k + l - 1) - 2(k - 1) - (l - 1) = k + 2l.$$
Egyenlőség pontosan akkor van, ha $a = k - 1$, $b = l - 1$, $c = 1$, vagyis ha az $xx$-élek az $x$-csúcsok egy feszítőfáját, az $yy$-élek az $y$-csúcsok egy feszítőfáját alkotják, és egyetlen $xy$-él köti össze a kettőt. **A legolcsóbb feszítőfák költsége $k + 2l$.**

**Számuk:** az $x$-csúcsok feszítőfája $k^{k-2}$-féle, az $y$-csúcsoké $l^{l-2}$-féle (Cayley), az összekötő él $k \cdot l$-féle. Összesen
$$k^{k-2} \cdot l^{l-2} \cdot kl = k^{k-1}\, l^{l-1}.$$

*Ellenőrzés:* $k = l = 1$-re egyetlen él van, $3 = 1 + 2$ költséggel, és $1^0 \cdot 1^0 = 1$ fa. (Ha $l = 0$, a gráf $K_k$, a válasz $k^{k-2}$ fa, $k - 1$ költséggel; ha $k = 0$, akkor $l^{l-2}$ fa, $2(l - 1)$ költséggel.)

::: elmelet
**Elméleti háttér — Kruskal-algoritmus szintenként.** A Kruskal-algoritmus először az összes $1$ súlyú élt vizsgálja: ezekből az $x$-klikk egy feszítőfáját választja; utána a $2$ súlyúakból az $y$-klikk egy feszítőfáját; végül a két komponenst egyetlen $3$ súlyú él köti össze. A számolás a 84. feladatéval azonos: a szintek függetlenek, a választások száma szorzódik. A fenti egyenlőtlenséges érvelés a Kruskal-algoritmus helyességét ebben a speciális esetben közvetlenül is igazolja.
:::

## 88. feladat (házi feladat)

a) Mi lehet az $x$ értéke, ha a $2, 10, 4, 6, 10, 1, 3, x$ Prüfer-kódhoz tartozó fában négy levél van? Rajzoljuk fel az $x$ legnagyobb értékéhez tartozó fát!

b) Válasszuk meg $x$ értékét úgy, hogy az alábbi sorozat olyan fát kódoljon, melynek minden foka páratlan: $2, 3, x, 3, 2, 4, 4, 3$. Rajzold is fel a kapott fát!

**Megoldás.**

a) A kód $8$ hosszú, így $n = 10$ és $x \in \{1, \dots, 10\}$. A levelek pontosan a kódban nem szereplő csúcsok. Az $x$ nélkül a kódban szereplő különböző számok: $1, 2, 3, 4, 6, 10$; a nem szereplők: $5, 7, 8, 9$.

- Ha $x \in \{1, 2, 3, 4, 6, 10\}$, a levelek $5, 7, 8, 9$: **$4$ levél**.
- Ha $x \in \{5, 7, 8, 9\}$, az $x$ már nem levél: csak $3$ levél van.

**Tehát $x \in \{1, 2, 3, 4, 6, 10\}$**, a legnagyobb érték $x = 10$. A $(2, 10, 4, 6, 10, 1, 3, 10)$ kód dekódolása:

| lépés | hátralevő kód | levél | szomszéd |
|:-:|:--|:-:|:-:|
| 1 | $2, 10, 4, 6, 10, 1, 3, 10$ | 5 | 2 |
| 2 | $10, 4, 6, 10, 1, 3, 10$ | 2 | 10 |
| 3 | $4, 6, 10, 1, 3, 10$ | 7 | 4 |
| 4 | $6, 10, 1, 3, 10$ | 4 | 6 |
| 5 | $10, 1, 3, 10$ | 6 | 10 |
| 6 | $1, 3, 10$ | 8 | 1 |
| 7 | $3, 10$ | 1 | 3 |
| 8 | $10$ | 3 | 10 |
| — | (a két megmaradó csúcs) | 9 | 10 |

**Élek:** $\{5,2\}, \{2,10\}, \{7,4\}, \{4,6\}, \{6,10\}, \{8,1\}, \{1,3\}, \{3,10\}, \{9,10\}$. A $10$ (fokszáma $4$) négy ágat tart: $10 - 2 - 5$, $10 - 6 - 4 - 7$, $10 - 3 - 1 - 8$ és $10 - 9$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \node[pt, label=above left:{10}] (10) at (0, 0) {};
  \node[pt, label=above:{2}] (2) at (-1, 0) {};
  \node[pt, label=above:{5}] (5) at (-2, 0) {};
  \node[pt, label=above:{6}] (6) at (1, 0) {};
  \node[pt, label=above:{4}] (4) at (2, 0) {};
  \node[pt, label=above:{7}] (7) at (3, 0) {};
  \node[pt, label=right:{3}] (3) at (0, -0.9) {};
  \node[pt, label=right:{1}] (1) at (0, -1.8) {};
  \node[pt, label=right:{8}] (8) at (0, -2.7) {};
  \node[pt, label=right:{9}] (9) at (0, 0.9) {};
  \draw (5) -- (2) -- (10) -- (6) -- (4) -- (7);
  \draw (10) -- (3) -- (1) -- (8); \draw (10) -- (9);
\end{tikzpicture}
\end{adjustbox}
\end{center}

b) A kód $8$ hosszú, így $n = 10$. Minden fok páratlan $\iff$ minden $\deg(i) - 1$ páros $\iff$ **minden szám páros sokszor szerepel a kódban**. Az $x$ nélkül: a $2$ kétszer, a $4$ kétszer, a $3$ **háromszor** szerepel. Az egyetlen $x$ csak egy szám előfordulását változtatja, és a $3$ előfordulásainak számát párossá kell tenni: **$x = 3$**. Ekkor a $3$ négyszer szerepel (fok $5$), a $2$ és a $4$ kétszer (fok $3$), a többi csúcs levél (fok $1$) — minden fok páratlan.

A $(2, 3, 3, 3, 2, 4, 4, 3)$ kód dekódolása:

| lépés | hátralevő kód | levél | szomszéd |
|:-:|:--|:-:|:-:|
| 1 | $2, 3, 3, 3, 2, 4, 4, 3$ | 1 | 2 |
| 2 | $3, 3, 3, 2, 4, 4, 3$ | 5 | 3 |
| 3 | $3, 3, 2, 4, 4, 3$ | 6 | 3 |
| 4 | $3, 2, 4, 4, 3$ | 7 | 3 |
| 5 | $2, 4, 4, 3$ | 8 | 2 |
| 6 | $4, 4, 3$ | 2 | 4 |
| 7 | $4, 3$ | 9 | 4 |
| 8 | $3$ | 4 | 3 |
| — | (a két megmaradó csúcs) | 3 | 10 |

**Élek:** $\{1,2\}, \{5,3\}, \{6,3\}, \{7,3\}, \{8,2\}, \{2,4\}, \{9,4\}, \{4,3\}, \{3,10\}$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \node[pt, label=below:{3}] (3) at (0, 0) {};
  \node[pt, label=right:{5}] (5) at (0.9, 0.9) {};
  \node[pt, label=right:{6}] (6) at (1.2, 0) {};
  \node[pt, label=right:{7}] (7) at (0.9, -0.9) {};
  \node[pt, label=above:{10}] (10) at (0, 1.1) {};
  \node[pt, label=above:{4}] (4) at (-1.2, 0) {};
  \node[pt, label=below:{9}] (9) at (-1.2, -1) {};
  \node[pt, label=above:{2}] (2) at (-2.4, 0) {};
  \node[pt, label=left:{1}] (1) at (-3.2, 0.7) {};
  \node[pt, label=left:{8}] (8) at (-3.2, -0.7) {};
  \draw (3) -- (5); \draw (3) -- (6); \draw (3) -- (7); \draw (3) -- (10);
  \draw (3) -- (4) -- (2); \draw (4) -- (9); \draw (2) -- (1); \draw (2) -- (8);
\end{tikzpicture}
\end{adjustbox}
\end{center}

A fokszámok: $\deg(3) = 5$, $\deg(2) = \deg(4) = 3$, a többi $1$.

::: elmelet
**Elméleti háttér — levelek és fokparitás a Prüfer-kódból.** A levelek száma $n$ mínusz a kódban szereplő **különböző** számok száma, így egy ismeretlen kódelem pontosan akkor nem változtat a levelek számán, ha egy már szereplő értéket vesz fel. A fokok paritását az előfordulások paritása határozza meg ($\deg(i) - 1$ előfordulás), így a „minden fok páratlan” feltétel azt jelenti, hogy minden szám páros sokszor szerepel. Ebből az is következik, hogy minden fokszámában páratlan fának páros sok csúcsa van (a kód hossza, $n - 2$, a páros előfordulások összege, tehát páros) — összhangban a kézfogási lemmával.
:::

# Kombinatorika 1 – 6. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Séta (walk):** Csúcsok és élek váltakozó sorozata: $v_0, e_1, v_1, e_2, \dots, e_k, v_k$, ahol $e_i = \{v_{i-1}, v_i\}$. A séta hossza az élek száma ($k$). Ismétlődhetnek benne csúcsok és élek is.
- **Vonal (trail):** Olyan séta, amelyben minden él különböző (élismétlés nélküli séta).
- **Út (path):** Olyan séta, amelyben minden csúcs különböző (csúcsismétlés nélküli séta). Minden út vonal is egyben.
- **Zárt séta, zárt vonal (körvonal), kör:** Ha $v_0 = v_k$. A **kör** (cycle) olyan zárt séta ($k \ge 3$), amelyben a kezdő- és végpont kivételével minden csúcs különböző, és minden él különböző.
- **Euler-vonal:**
  - **Zárt Euler-vonal:** Olyan zárt vonal, amely a gráf *minden élét* pontosan egyszer tartalmazza. Létezésének szükséges és elégséges feltétele: a gráf (az izolált csúcsoktól eltekintve) összefüggő, és minden csúcsának foka páros.
  - **Nyílt Euler-vonal:** Olyan nyílt vonal, amely a gráf minden élét pontosan egyszer tartalmazza. Feltétele: a gráf (az izolált csúcsoktól eltekintve) összefüggő, és pontosan két páratlan fokú csúcsa van (a vonal ezek között halad).
- **Hamilton-út és Hamilton-kör:**
  - **Hamilton-út:** Olyan út, amely a gráf *minden csúcsát* pontosan egyszer tartalmazza.
  - **Hamilton-kör:** Olyan kör, amely a gráf minden csúcsát pontosan egyszer tartalmazza.
- **Csúcstörlős szükséges feltétel (Toughness):**
  - Ha $G$-ben van Hamilton-kör, akkor tetszőleges nem üres $S \subset V$ csúcshalmaz elhagyása után a megmaradó gráf komponenseinek száma:
    $$c(G - S) \le |S|.$$
  - Ha $G$-ben van Hamilton-út, akkor tetszőleges $S \subset V$ esetén:
    $$c(G - S) \le |S| + 1.$$
- **Dirac-tétel:** Ha egy $n \ge 3$ csúcsú egyszerű gráfban minden csúcs foka legalább $\frac{n}{2}$ ($\delta(G) \ge \frac{n}{2}$), akkor a gráf tartalmaz Hamilton-kört.
- **Ore-tétel:** Ha egy $n \ge 3$ csúcsú egyszerű gráfban bármely két nem szomszédos $u, v$ csúcsra $d(u) + d(v) \ge n$, akkor a gráf tartalmaz Hamilton-kört.

---

## 89. feladat

Rajzold fel azt az egyszerű gráfot, amelynek csúcsai az $A = \{1, 2, 3\}$ halmaz részhalmazai, és amelyben két *különböző* csúcsot akkor köt össze él, ha a megfelelő részhalmazok közül az egyik tartalmazza a másikat!

a) Milyen hosszú a legrövidebb séta az $\{1, 2\}$ és az $\{1, 3\}$ csúcs között?

b) Milyen hosszú a leghosszabb út ebben a gráfban?

c) Milyen hosszú a leghosszabb séta a gráfban?

d) Van-e olyan négy hosszú vonal az $\{1, 2\}$ és a $\{2\}$ csúcs között, amely nem út?

e) Van-e négy, öt, illetve hat hosszú kör a gráfban? És olyan hat hosszú zárt vonal (körvonal), amely nem kör?

**Megoldás.**

A gráf csúcshalmaza $\mathcal{P}(\{1, 2, 3\})$, összesen $2^3 = 8$ csúcs:
- $\emptyset$ (0 elemű),
- $\{1\}, \{2\}, \{3\}$ (1 eleműek),
- $\{1, 2\}, \{1, 3\}, \{2, 3\}$ (2 eleműek),
- $\{1, 2, 3\}$ (3 elemű).

Az élek a valódi tartalmazási relációknak felelnek meg:
- Az $\emptyset$ részhalmaza az összes többi 7 részhalmaznak, így foka $d(\emptyset) = 7$.
- Az $\{1, 2, 3\}$ tartalmazza az összes többi 7 részhalmazt, így foka $d(\{1, 2, 3\}) = 7$.
- Bármely $\{i\}$ egyelemű részhalmaz szomszédai: $\emptyset$, $\{1, 2, 3\}$, valamint a két őt tartalmazó kételemű halmaz (foka $1 + 1 + 2 = 4$).
- Bármely $\{i, j\}$ kételemű részhalmaz szomszédai: $\emptyset$, $\{1, 2, 3\}$, valamint az ő két egyelemű részhalmaza $\{i\}$ és $\{j\}$ (foka $1 + 1 + 2 = 4$).

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.05,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % Csucsok szintenkent (Hasse-diagram elrendezesben)
  \node[v] (empty) at (0, 0) {$\emptyset$};
  
  \node[v] (1) at (-2.5, 1.8) {$\{1\}$};
  \node[v] (2) at (0, 1.8) {$\{2\}$};
  \node[v] (3) at (2.5, 1.8) {$\{3\}$};
  
  \node[v] (12) at (-2.5, 3.6) {$\{1,2\}$};
  \node[v] (13) at (0, 3.6) {$\{1,3\}$};
  \node[v] (23) at (2.5, 3.6) {$\{2,3\}$};
  
  \node[v] (123) at (0, 5.4) {$\{1,2,3\}$};

  % Ures halmazbol indulo elek (mind a 7 csucsba)
  \draw[thick] (empty) -- (1);
  \draw[thick] (empty) -- (2);
  \draw[thick] (empty) -- (3);
  \draw[gray, dashed] (empty) to[bend left=25] (12);
  \draw[gray, dashed] (empty) to[bend right=25] (23);
  \draw[gray, dashed] (empty) to[bend left=10] (13);
  \draw[gray, dashed] (empty) to[bend right=55] (123);

  % 1-es es 2-es szintek kozotti elek
  \draw[thick] (1) -- (12);
  \draw[thick] (1) -- (13);
  \draw[thick] (2) -- (12);
  \draw[thick] (2) -- (23);
  \draw[thick] (3) -- (13);
  \draw[thick] (3) -- (23);

  % Teljes halmazba futo elek (mind a 7 csucsbol)
  \draw[thick] (12) -- (123);
  \draw[thick] (13) -- (123);
  \draw[thick] (23) -- (123);
  \draw[gray, dashed] (1) to[bend left=30] (123);
  \draw[gray, dashed] (2) to[bend right=15] (123);
  \draw[gray, dashed] (3) to[bend right=30] (123);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**a)** Az $\{1, 2\}$ és $\{1, 3\}$ csúcsok nem szomszédosak (egyik sem tartalmazza a másikat), így nem létezik 1 hosszú séta. Létezik viszont 2 hosszú út (és így séta is) köztük, például az $\{1\}$ közös részhalmazon át:
$$\{1, 2\} - \{1\} - \{1, 3\}$$
(továbbá az $\emptyset$ és az $\{1, 2, 3\}$ csúcsokon keresztül is). Tehát a legrövidebb séta hossza **2**.

**b)** Az út definíció szerint nem ismételhet csúcsot. Mivel a gráfnak 8 csúcsa van, egy egyszerű út legfeljebb $8 - 1 = 7$ élből állhat. Megadható 7 hosszú út, amely a gráf összes csúcsát bejárja (Hamilton-út):
$$\{2\} - \{2, 3\} - \{3\} - \{1, 3\} - \{1\} - \{1, 2\} - \emptyset - \{1, 2, 3\}.$$
Minden szomszédos pár tartalmazza a másikat, és mind a 8 csúcs pontosan egyszer szerepel. Tehát a leghosszabb út hossza **7**.

**c)** A séta ismételhet csúcsokat és éleket is. Mivel a gráf összefüggő és tartalmaz éleket (sőt köröket is), tetszőleges élen ide-oda lépkedve **tetszőlegesen hosszú séta** készíthető (nincs maximális hossz, a hossz tetszőlegesen nagy egész szám lehet).

**d)** **Igen, van.** A vonal élismétlés nélküli séta. Olyan 4 élből álló vonalat keresünk $\{1, 2\}$ és $\{2\}$ között, amelyben legalább egy csúcs ismétlődik.
Tekintsük az alábbi élsorozatot:
1. $e_1 = \{\{1, 2\}, \emptyset\}$
2. $e_2 = \{\emptyset, \{1, 2, 3\}\}$
3. $e_3 = \{\{1, 2, 3\}, \{1, 2\}\}$
4. $e_4 = \{\{1, 2\}, \{2\}\}$

Ez a séta a következő csúcsokat érinti sorrendben:
$$\{1, 2\} \to \emptyset \to \{1, 2, 3\} \to \{1, 2\} \to \{2\}.$$
A 4 él mind különböző, tehát ez egy vonal. Hossza 4, végpontjai $\{1, 2\}$ és $\{2\}$, és a kezdő $\{1, 2\}$ csúcs a 3. lépés után újra megjelenik (csúcsismétlés), így **nem út**.

**e)**
- **4 hosszú kör:** Létezik, például:
  $$\{1\} - \{1, 2\} - \{2\} - \emptyset - \{1\}.$$
  (Mind a 4 csúcs különböző, az egymást követők tartalmazzák egymást).
- **5 hosszú kör:** Létezik, például:
  $$\emptyset - \{1\} - \{1, 2\} - \{1, 2, 3\} - \{2, 3\} - \emptyset.$$
  (5 különböző csúcs, a szomszédosak tartalmazzák egymást: $\emptyset \subset \{1\} \subset \{1, 2\} \subset \{1, 2, 3\} \supset \{2, 3\} \supset \emptyset$).
- **6 hosszú kör:** Létezik, például az 1 és 2 elemű halmazok alternálásával:
  $$\{1\} - \{1, 2\} - \{2\} - \{2, 3\} - \{3\} - \{1, 3\} - \{1\}.$$
- **6 hosszú zárt vonal, amely nem kör:**
  Két olyan 3 hosszú kört (háromszöget) veszünk, amelyeknek pontosan egy közös csúcsuk van, így élük nem közös. Legyen a közös csúcs az $\emptyset$:
  - 1. háromszög: $\emptyset - \{1\} - \{1, 2\} - \emptyset$ (élek: $\{\emptyset, \{1\}\}$, $\{\{1\}, \{1, 2\}\}$, $\{\{1, 2\}, \emptyset\}$).
  - 2. háromszög: $\emptyset - \{3\} - \{2, 3\} - \emptyset$ (élek: $\{\emptyset, \{3\}\}$, $\{\{3\}, \{2, 3\}\}$, $\{\{2, 3\}, \emptyset\}$).
  Ezek élei mind különbözők. A zárt séta:
  $$\emptyset \to \{1\} \to \{1, 2\} \to \emptyset \to \{3\} \to \{2, 3\} \to \emptyset.$$
  Ez 6 hosszú zárt vonal, de nem kör, mert az $\emptyset$ csúcsot kétszer is érinti a bejárás során.

::: elmelet
**Elméleti háttér — séta, vonal, út és kör.** A négy alapfogalom szigorodó láncot alkot: **séta** (bármi ismétlődhet; ha van él az összefüggő komponensben, tetszőlegesen hosszú lehet) $\supset$ **vonal** (él nem ismétlődhet, csúcs igen) $\supset$ **út** (csúcs sem ismétlődhet, így hossza legfeljebb $n - 1$). Hasonlóan zárt esetben a **zárt vonal (körvonal)** több, közös csúcsban érintkező egyszerű kör összefűzésével (pl. nyolcas alakban két háromszögből) úgy is előállhat, hogy nem egyszerű **kör**.
:::

---

## 90. feladat

a) Van-e olyan hatcsúcsú, 3-reguláris egyszerű gráf, amelyben nincs Hamilton-kör?

b) Mutass példát olyan 3-reguláris egyszerű összefüggő gráfra, amelyben nincs Hamilton-út!

**Megoldás.**

**a)** **Nincs ilyen gráf.**
Legyen $G$ egy 6 csúcsú, 3-reguláris egyszerű gráf.
A komplementere, $\overline{G}$ szintén egyszerű gráf 6 csúcson, és minden csúcsának foka $6 - 1 - 3 = 2$, vagyis $\overline{G}$ 2-reguláris gráf.
A 6 csúcsú 2-reguláris gráfok diszjunkt körök uniói. A 6 felbontásai legalább 3 hosszú körök összegeként:
1. Egyetlen 6 hosszú kör: $\overline{G} \cong C_6$.
2. Két diszjunkt 3 hosszú kör: $\overline{G} \cong C_3 \cup C_3$.

Vizsgáljuk meg mindkét esetet:
1. Ha $\overline{G} \cong C_3 \cup C_3$: ekkor a komplementer gráf a $K_{3,3}$ teljes páros gráf. A $K_{3,3}$ páros gráfban ($A = \{a_1, a_2, a_3\}, B = \{b_1, b_2, b_3\}$) létezik Hamilton-kör, például:
   $$a_1 - b_1 - a_2 - b_2 - a_3 - b_3 - a_1.$$
2. Ha $\overline{G} \cong C_6$: jelölje a komplementer kör csúcsait sorban $1, 2, 3, 4, 5, 6$. Ekkor $G$-ben pontosan azok a csúcspárok vannak összekötve, amelyek nem szomszédosak a $C_6$-ban. Könnyen találunk benne Hamilton-kört:
   $$1 - 3 - 5 - 2 - 6 - 4 - 1.$$
   Ellenőrzés: a használt élek különbségei mod 6: $|3-1|=2$, $|5-3|=2$, $|2-5|=3$, $|6-2|=4 \equiv -2$, $|4-6|=2$, $|1-4|=3$. Egyik sem 1 mod 6, tehát mind élei $G$-nek!

Mivel nincs más 6 csúcsú 3-reguláris egyszerű gráf, **minden 6 csúcsú 3-reguláris egyszerű gráfban van Hamilton-kör**.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\scriptsize}
]
  % 1. eset: K3,3
  \begin{scope}[xshift=0cm]
    \node[v] (a1) at (0, 1.4) {$a_1$};
    \node[v] (a2) at (1.3, 1.4) {$a_2$};
    \node[v] (a3) at (2.6, 1.4) {$a_3$};
    \node[v] (b1) at (0, 0) {$b_1$};
    \node[v] (b2) at (1.3, 0) {$b_2$};
    \node[v] (b3) at (2.6, 0) {$b_3$};
    \foreach \i in {1,2,3} {
      \foreach \j in {1,2,3} {
        \draw[black!30] (a\i) -- (b\j);
      }
    }
    \draw[very thick, blue!80!black] (a1) -- (b1) -- (a2) -- (b2) -- (a3) -- (b3) -- (a1);
    \node at (1.3, -0.65) {\scriptsize 1. eset: $G \cong K_{3,3}$ ($\overline{G} \cong 2C_3$)};
  \end{scope}

  % 2. eset: C6 komplementere (haromszog hasab)
  \begin{scope}[xshift=6.5cm, yshift=0.7cm]
    \foreach \i in {1,...,6} {
      \node[v] (c\i) at ({150 - (\i-1)*60}:1.15) {$\i$};
    }
    \draw[black!30] (c1) -- (c4); \draw[black!30] (c2) -- (c5); \draw[black!30] (c3) -- (c6);
    \draw[very thick, blue!80!black] (c1) -- (c3) -- (c5) -- (c2) -- (c6) -- (c4) -- (c1);
    \node at (0, -1.55) {\scriptsize 2. eset: $G \cong \overline{C_6}$ ($\overline{G} \cong C_6$)};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

**b)** Olyan összefüggő, 3-reguláris egyszerű gráfot keresünk, amelyben nincs Hamilton-út.
Alkalmazzuk a csúcstörlős szükséges feltételt: ha egy gráfban létezik Hamilton-út, akkor tetszőleges $S \subset V$ esetén $c(G - S) \le |S| + 1$.
Ha találunk egy olyan gráfot, amelyben egyetlen csúcs elhagyásával legalább 3 komponens keletkezik ($|S| = 1$ mellett $c(G - S) \ge 3 > 2$), abban nem létezhet Hamilton-út!

**Konstrukció:**
Készítsünk egy olyan 5 csúcsú $H$ részgráfot, amelyben egy kitüntetett $u$ csúcs foka 2, a többi 4 csúcs foka pedig 3:
- Vegyünk 5 csúcsot: $\{u, a, b, c, d\}$.
- Kössük össze a teljes $K_5$ éleivel, majd hagyjunk el belőle 3 élt: az $u$-ból induló $ua$ és $ub$ éleket, valamint a $cd$ élt.
- Ekkor az élek száma $\binom{5}{2} - 3 = 10 - 3 = 7$.
- A fokszámok: $d(u) = 4 - 2 = 2$ (szomszédai $c$ és $d$); $d(a) = 4 - 1 = 3$; $d(b) = 4 - 1 = 3$; $d(c) = 4 - 1 = 3$; $d(d) = 4 - 1 = 3$.
- Tehát $H$-ban $u$ foka 2, minden más csúcs foka 3.

Most vegyünk egy független $w$ csúcsot, és 3 darab diszjunkt másolatot $H$-ból: $H_1, H_2, H_3$, kitüntetett csúcsaik rendre $u_1, u_2, u_3$.
Kössük össze $w$-t az $u_1, u_2, u_3$ csúcsokkal!
- A gráf csúcsszáma $1 + 3 \times 5 = 16$.
- $w$ foka 3 (szomszédai $u_1, u_2, u_3$).
- Minden $u_i$ foka $2 + 1 = 3$ lett.
- A többi csúcs foka már eredetileg is 3 volt.
- A kapott $G$ gráf egyszerű, összefüggő és 3-reguláris!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small},
  cut/.style={circle, draw=red!80!black, fill=red!15, inner sep=2.5pt, font=\small\bfseries}
]
  % Kozponti vagocsucs
  \node[cut] (w) at (0, 0) {$w$};

  % H1 komponens (felul)
  \begin{scope}[shift={(0, 2.2)}]
    \node[v] (u1) at (0, 0) {$u_1$};
    \node[v] (c1) at (-1.1, 1.0) {$c_1$};
    \node[v] (d1) at (1.1, 1.0) {$d_1$};
    \node[v] (a1) at (-0.7, 2.2) {$a_1$};
    \node[v] (b1) at (0.7, 2.2) {$b_1$};
    \draw (u1) -- (c1); \draw (u1) -- (d1);
    \draw (a1) -- (b1); \draw (a1) -- (c1); \draw (a1) -- (d1);
    \draw (b1) -- (c1); \draw (b1) -- (d1);
  \end{scope}

  % H2 komponens (bal lent)
  \begin{scope}[shift={(-2.8, -1.6)}]
    \node[v] (u2) at (0.8, 0.4) {$u_2$};
    \node[v] (c2) at (-0.2, 1.1) {$c_2$};
    \node[v] (d2) at (0.4, -0.7) {$d_2$};
    \node[v] (a2) at (-1.3, 0.4) {$a_2$};
    \node[v] (b2) at (-0.8, -0.8) {$b_2$};
    \draw (u2) -- (c2); \draw (u2) -- (d2);
    \draw (a2) -- (b2); \draw (a2) -- (c2); \draw (a2) -- (d2);
    \draw (b2) -- (c2); \draw (b2) -- (d2);
  \end{scope}

  % H3 komponens (jobb lent)
  \begin{scope}[shift={(2.8, -1.6)}]
    \node[v] (u3) at (-0.8, 0.4) {$u_3$};
    \node[v] (c3) at (0.2, 1.1) {$c_3$};
    \node[v] (d3) at (-0.4, -0.7) {$d_3$};
    \node[v] (a3) at (1.3, 0.4) {$a_3$};
    \node[v] (b3) at (0.8, -0.8) {$b_3$};
    \draw (u3) -- (c3); \draw (u3) -- (d3);
    \draw (a3) -- (b3); \draw (a3) -- (c3); \draw (a3) -- (d3);
    \draw (b3) -- (c3); \draw (b3) -- (d3);
  \end{scope}

  % w osszekotese a harom komponenssel
  \draw[very thick, red!80!black] (w) -- (u1);
  \draw[very thick, red!80!black] (w) -- (u2);
  \draw[very thick, red!80!black] (w) -- (u3);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Miért nincs benne Hamilton-út?**
Ha elhagyjuk az $S = \{w\}$ egyelemű csúcshalmazt, a $G - \{w\}$ gráf a három független $H_1, H_2, H_3$ komponensre esik szét, így:
$$c(G - \{w\}) = 3 > |\{w\}| + 1 = 2.$$
A csúcstörlős kritérium miatt a gráfban **nem létezhet Hamilton-út**.

::: elmelet
**Elméleti háttér — komplementerrel való osztályozás és vágócsúcsos ellenpélda.** Kis csúcsszámú, magas fokszámú reguláris gráfokat a komplementerük ($\overline{d} = n - 1 - d$) alapján a legkönnyebb felsorolni: a $2$-reguláris gráfok egyszerűen diszjunkt körök uniói. A b) részben a $c(G - S) \le |S| + 1$ szükséges feltételt sértjük meg $|S| = 1$ vágócsúccsal ($c = 3$): a párosság miatt egy $3$-reguláris gráfból egyetlen éllel (híddal) leváló részgráf páratlan fokszámösszeget kapna az eredeti fokokból, ezért a $w$ csúcs elágazásait nem $1$ csúcson, hanem egy olyan $5$ csúcsú blokkon ($K_5$ mínusz két szomszédos és egy diszjunkt él) zárjuk le, amelyben egy csúcs foka $2$, négy csúcsé $3$.
:::

---

## 91. feladat

Az alábbi gráfok közül melyekben van nyílt, illetve zárt Euler-vonal? Mindhárom esetben $V = \{1, 2, \dots, 102\}$, és az élhalmaz:

a) $E_1 = \{\{i, j\} : 1 \le i < j \le 102, \ j - i \le 2\}$;

b) $E_2 = \{\{i, j\} : 1 \le i < j \le 102, \ j - i \le 3\}$;

c) $E_3 = \{\{i, j\} : 1 \le i < j \le 102, \ j - i \text{ páros}\}$.

**Megoldás.**

Euler tétele szerint egy összefüggő gráfban:
- pontosan akkor van zárt Euler-vonal, ha minden csúcs foka páros;
- pontosan akkor van nyílt Euler-vonal, ha pontosan 2 csúcs foka páratlan (a többi páros).

**a)** $E_1$: az $i$ és $j$ csúcs akkor van összekötve, ha különbségük 1 vagy 2.
A csúcsok fokszámai:
- Az 1-es csúcs szomszédai: 2, 3 $\implies d(1) = 2$ (páros).
- A 2-es csúcs szomszédai: 1, 3, 4 $\implies d(2) = 3$ (**páratlan**).
- Minden $3 \le i \le 100$ csúcs szomszédai: $i-2, i-1, i+1, i+2 \implies d(i) = 4$ (páros).
- A 101-es csúcs szomszédai: 99, 100, 102 $\implies d(101) = 3$ (**páratlan**).
- A 102-es csúcs szomszédai: 100, 101 $\implies d(102) = 2$ (páros).

A gráf összefüggő (az $1 - 2 - 3 - \dots - 102$ út benne van), és pontosan két páratlan fokú csúcsa van (a 2 és a 101).
Ezért a gráfban **zárt Euler-vonal nincs**, de **nyílt Euler-vonal van** (a 2 és a 101 csúcsok között).

**b)** $E_2$: a különbség legfeljebb 3.
A csúcsok fokszámai:
- $d(1) = 3$ (szomszédai: 2, 3, 4) — **páratlan**.
- $d(2) = 4$ (szomszédai: 1, 3, 4, 5) — páros.
- $d(3) = 5$ (szomszédai: 1, 2, 4, 5, 6) — **páratlan**.
- $d(100) = 5$ (szomszédai: 97, 98, 99, 101, 102) — **páratlan**.
- $d(101) = 4$ — páros.
- $d(102) = 3$ — **páratlan**.

A páratlan fokú csúcsok száma legalább 4 (az 1, 3, 100, 102 csúcsok mind páratlanok). Mivel a páratlan csúcsok száma nem 0 és nem 2, a gráfban **sem zárt, sem nyílt Euler-vonal nincs**.

**c)** $E_3$: $j - i$ páros.
Két szám különbsége pontosan akkor páros, ha azonos a paritásuk.
Tehát a páratlan számok mind össze vannak kötve az összes többi páratlan számmal, a páros számok pedig az összes többi páros számmal, de páratlan és páros szám között egyetlen él sincs!
A gráf két diszjunkt teljes gráf uniója: egy $K_{51}$ az $\{1, 3, 5, \dots, 101\}$ halmazon, és egy másik $K_{51}$ a $\{2, 4, 6, \dots, 102\}$ halmazon.
Mivel mindkét komponensben van él ($51 \ge 2$), egyetlen séta sem járhatja be mindkét komponens éleit.
A gráf nem összefüggő (két külön éllel rendelkező komponense van), így **sem zárt, sem nyílt Euler-vonal nincs**.

::: elmelet
**Elméleti háttér — Euler-tétel: összefüggőség és fokparitás.** Egy gráfban pontosan akkor van zárt, illetve nyílt Euler-vonal, ha (az izolált csúcsoktól eltekintve) **összefüggő**, és a páratlan fokú csúcsok száma **$0$**, illetve **$2$**. Mindkét feltételt külön ellenőrizni kell: a c) részben bár minden csúcs foka $50$ (páros!), a gráf két diszjunkt $K_{51}$ komponensre esik szét, ezért nincs Euler-vonal.
:::

---

## 92. feladat

Van-e Hamilton-kör az alábbi gráfokban? És Hamilton-út?

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=white, inner sep=2.5pt}
]
  % 1. graf (haziko K4 alappal)
  \begin{scope}[xshift=0cm]
    \node[pt] (T) at (1, 2.5) {};
    \node[pt] (TL) at (0.2, 1.2) {};
    \node[pt] (TR) at (1.8, 1.2) {};
    \node[pt] (BL) at (0.2, 0) {};
    \node[pt] (BR) at (1.8, 0) {};
    \draw (T) -- (TL); \draw (T) -- (TR);
    \draw (TL) -- (TR); \draw (TL) -- (BL); \draw (TR) -- (BR); \draw (BL) -- (BR);
    \draw (TL) -- (BR); \draw (TR) -- (BL);
  \end{scope}

  % 2. graf (ket K4 egy kozos C csuccsal)
  \begin{scope}[xshift=3.8cm, yshift=0.3cm]
    \node[pt] (C) at (1.5, 0.8) {};
    \node[pt] (L_left) at (0, 0.8) {};
    \node[pt] (L_top) at (0.8, 1.5) {};
    \node[pt] (L_bot) at (0.8, 0.1) {};
    \node[pt] (R_right) at (3.0, 0.8) {};
    \node[pt] (R_top) at (2.2, 1.5) {};
    \node[pt] (R_bot) at (2.2, 0.1) {};
    % Bal oldali K4
    \draw (L_left) -- (L_top);
    \draw (L_top) -- (C);
    \draw (C) -- (L_bot);
    \draw (L_bot) -- (L_left);
    \draw (L_left) -- (C);
    \draw (L_top) -- (L_bot);
    % Jobb oldali K4
    \draw (C) -- (R_top);
    \draw (R_top) -- (R_right);
    \draw (R_right) -- (R_bot);
    \draw (R_bot) -- (C);
    \draw (C) -- (R_right);
    \draw (R_top) -- (R_bot);
  \end{scope}

  % 3. graf (ket K4 es also haromszog egy kozos C csuccsal)
  \begin{scope}[xshift=8.5cm, yshift=0.3cm]
    \node[pt] (C) at (1.5, 1.0) {};
    % felso bal K4
    \node[pt] (TL_top) at (0.9, 2.1) {};
    \node[pt] (TL_left) at (0.2, 1.0) {};
    \node[pt] (TL_mid) at (0.9, 1.4) {};
    \draw (C) -- (TL_top);
    \draw (TL_top) -- (TL_left);
    \draw (TL_left) -- (C);
    \draw (TL_mid) -- (C);
    \draw (TL_mid) -- (TL_top);
    \draw (TL_mid) -- (TL_left);
    % felso jobb K4
    \node[pt] (TR_top) at (2.1, 2.1) {};
    \node[pt] (TR_right) at (2.8, 1.0) {};
    \node[pt] (TR_mid) at (2.1, 1.4) {};
    \draw (C) -- (TR_top);
    \draw (TR_top) -- (TR_right);
    \draw (TR_right) -- (C);
    \draw (TR_mid) -- (C);
    \draw (TR_mid) -- (TR_top);
    \draw (TR_mid) -- (TR_right);
    % also haromszog
    \node[pt] (B_left) at (0.8, 0.0) {};
    \node[pt] (B_right) at (2.2, 0.0) {};
    \draw (C) -- (B_left);
    \draw (B_left) -- (B_right);
    \draw (B_right) -- (C);
  \end{scope}

  % 4. graf (racs: kulso es belso 8-as negyzet + 4 kullo)
  \begin{scope}[xshift=13.0cm]
    % kulso negyzet
    \node[pt] (O1) at (0, 0) {};
    \node[pt] (O2) at (1.4, 0) {};
    \node[pt] (O3) at (2.8, 0) {};
    \node[pt] (O4) at (2.8, 1.4) {};
    \node[pt] (O5) at (2.8, 2.8) {};
    \node[pt] (O6) at (1.4, 2.8) {};
    \node[pt] (O7) at (0, 2.8) {};
    \node[pt] (O8) at (0, 1.4) {};
    \draw (O1) -- (O2);
    \draw (O2) -- (O3);
    \draw (O3) -- (O4);
    \draw (O4) -- (O5);
    \draw (O5) -- (O6);
    \draw (O6) -- (O7);
    \draw (O7) -- (O8);
    \draw (O8) -- (O1);
    % belso negyzet
    \node[pt] (I1) at (0.6, 0.6) {};
    \node[pt] (I2) at (1.4, 0.6) {};
    \node[pt] (I3) at (2.2, 0.6) {};
    \node[pt] (I4) at (2.2, 1.4) {};
    \node[pt] (I5) at (2.2, 2.2) {};
    \node[pt] (I6) at (1.4, 2.2) {};
    \node[pt] (I7) at (0.6, 2.2) {};
    \node[pt] (I8) at (0.6, 1.4) {};
    \draw (I1) -- (I2);
    \draw (I2) -- (I3);
    \draw (I3) -- (I4);
    \draw (I4) -- (I5);
    \draw (I5) -- (I6);
    \draw (I6) -- (I7);
    \draw (I7) -- (I8);
    \draw (I8) -- (I1);
    % kozeppont es kullok
    \node[pt] (M) at (1.4, 1.4) {};
    \draw (O2) -- (I2); \draw (I2) -- (M); \draw (M) -- (I6); \draw (I6) -- (O6);
    \draw (O8) -- (I8); \draw (I8) -- (M); \draw (M) -- (I4); \draw (I4) -- (O4);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

**1. gráf (házikó alakú gráf, 5 csúcs):**
A gráf egy alsó 4 csúcsú teljes részgráfból ($K_4$) és egy felső csúcsból áll, amely a $K_4$ két felső csúcsához kapcsolódik.
Jelölje a csúcsokat: $T$ (felső tetőcsúcs), $TL, TR$ (felső bal és jobb), $BL, BR$ (alsó bal és jobb).
- **Hamilton-kör:** Létezik:
  $$T - TL - BL - BR - TR - T.$$
  Ez az 5 csúcsú egyszerű kör mind az 5 csúcsot tartalmazza.
- **Hamilton-út:** Mivel van Hamilton-kör, annak bármelyik élét elhagyva **Hamilton-út is van**.

**2. gráf (pillangó / két $K_4$ egyetlen közös csúccsal, 7 csúcs):**
A bal oldali 3 csúcs a központi $C$ csúccsal egy $K_4$-et alkot, a jobb oldali 3 csúcs szintén a $C$ csúccsal egy $K_4$-et alkot. A két részgráf kizárólag a $C$ csúcsban találkozik.
- **Hamilton-kör:** Ha elhagyjuk az $S = \{C\}$ csúcsot, a megmaradó gráf 2 komponensre esik: $c(G - \{C\}) = 2 > |\{C\}| = 1$. A csúcstörlős feltétel miatt **nincs Hamilton-kör**.
- **Hamilton-út:** Létezik: bejárjuk a bal oldali $K_4$ három külső csúcsát, átmegyünk $C$-be, majd bejárjuk a jobb oldali $K_4$ három külső csúcsát:
  $$L_1 - L_2 - L_3 - C - R_1 - R_2 - R_3.$$
  Ez 7 csúcsú út, tehát **van Hamilton-út**.

**3. gráf (két $K_4$ és egy háromszög egyetlen közös csúccsal, 9 csúcs):**
A gráfban a központi $C$ csúcshoz két diszjunkt $K_4$ és egy alsó háromszög ($K_3$) csatlakozik, amelyek kizárólag a $C$ csúcsban érintkeznek.
- **Hamilton-kör:** Töröljük az $S = \{C\}$ csúcsot ($|S| = 1$). A megmaradó gráf $3$ komponensre esik szét: $c(G - \{C\}) = 3 > |\{C\}| = 1$. A csúcstörlős szükséges feltétel megsérülése miatt **nincs Hamilton-kör**.
- **Hamilton-út:** Ugyanezen $S = \{C\}$ csúcs törlésével $c(G - \{C\}) = 3 > |\{C\}| + 1 = 2$, így a csúcstörlős szükséges feltétel szerint **nincs Hamilton-út sem**. (Szemléletesen: egy egyszerű út legfeljebb két blokkot tud összekötni a $C$ vágócsúcson való egyszeri áthaladással, a harmadik blokk csúcsai elérhetetlenek maradnak.)

**4. gráf (17 csúcsú rács-szerű, koncentrikus körökből álló gráf):**
A gráf csúcsai:
- Külső 8-as kör: $O_1, O_2, \dots, O_8$.
- Belső 8-as kör: $I_1, I_2, \dots, I_8$.
- Középpont: $M$.
Összeköttetések: a páros indexű külső csúcsok össze vannak kötve a megfelelő belső csúcsokkal ($O_{2k} - I_{2k}$), és a 4 belső páros csúcs össze van kötve $M$-mel ($I_{2k} - M$).

*1. észrevétel (Párosság):*
A gráf páros! Színezzük a csúcsokat két színnel ($A$ és $B$):
- $A$ osztály: a külső kör páratlan csúcsai ($O_1, O_3, O_5, O_7$) és a belső kör páros csúcsai ($I_2, I_4, I_6, I_8$). Mérete: $|A| = 4 + 4 = 8$.
- $B$ osztály: a külső kör páros csúcsai ($O_2, O_4, O_6, O_8$), a belső kör páratlan csúcsai ($I_1, I_3, I_5, I_7$), valamint a középpont $M$. Mérete: $|B| = 4 + 4 + 1 = 9$.
Minden él $A$ és $B$ között fut, így a gráf valóban páros.
Mivel a két színosztály elemszáma különböző ($|A| = 8 \ne 9 = |B|$), a gráfban **nem létezhet Hamilton-kör** (hiszen egy Hamilton-kör váltakozva látogatná az $A$ és $B$ osztályokat, amihez $|A| = |B|$ szükséges).

*2. észrevétel (Hamilton-út hiánya csúcstörléssel):*
Tekintsük az $S = \{I_2, I_4, I_6, I_8\}$ csúcshalmazt ($|S| = 4$).
Ha töröljük az $S$-beli 4 csúcsot a gráfból:
- $M$ izolált csúcs lesz (1 komponens),
- $I_1, I_3, I_5, I_7$ mind izolált csúcsok lesznek (4 különálló komponens),
- a külső csúcsok a külső körön keresztül összefüggők maradnak (1 komponens).
Így a komponensek száma:
$$c(G - S) = 1 + 4 + 1 = 6.$$
A Hamilton-út létezésének szükséges feltétele szerint $c(G - S) \le |S| + 1$ kellene legyen, de:
$$6 > 4 + 1 = 5.$$
Tehát a 4. gráfban **Hamilton-út sem létezik**.

::: elmelet
**Elméleti háttér — a Hamilton-kör és Hamilton-út kizárásának két fő eszköze.**
1. **Csúcstörlős kritérium:** Ha létezik olyan $S \subset V$ vágóhalmaz, amelyet elhagyva $c(G - S) > |S|$, akkor nincs Hamilton-kör; ha $c(G - S) > |S| + 1$, akkor Hamilton-út sincs (hiszen egy körben, illetve útban $|S|$ csúcs törlése legfeljebb $|S|$, illetve $|S| + 1$ szakaszra vághatja szét a bejárást).
2. **Páros gráfok színosztályai:** Páros gráfban minden séta felváltva lépked a két színosztály ($A$ és $B$) között, ezért Hamilton-körhöz $|A| = |B|$, Hamilton-úthoz pedig $\big||A| - |B|\big| \le 1$ szükséges.
:::

---

## 93. feladat

a) Mutass ellenpéldát a Dirac-tétel megfordítására!

b) Mutass olyan gráfot, amelyben van Hamilton-kör, és ezt az Ore-tétel segítségével be tudod bizonyítani, de a Dirac-tétellel nem!

c) Mutasd meg, hogy az Ore-tétel feltétele nem szükséges a Hamilton-kör létezéséhez!

**Megoldás.**

**a)** A Dirac-tétel azt mondja ki, hogy ha egy $n \ge 3$ csúcsú egyszerű gráfban minden csúcs foka $d(v) \ge \frac{n}{2}$, akkor van benne Hamilton-kör.
A tétel megfordítása így hangzana: *„Ha egy egyszerű gráfban van Hamilton-kör, akkor minden csúcs foka legalább $\frac{n}{2}$.”*
**Ellenpélda:** Tetszőleges $C_n$ körgráf, ahol $n \ge 5$ (például $C_5$).
A $C_5$ gráfban van Hamilton-kör (maga a kör), de minden csúcs foka $2$, ami szigorúan kisebb, mint $\frac{n}{2} = \frac{5}{2} = 2.5$. Tehát a megfordítás hamis.

**b)** Olyan gráfot keresünk, amelyre teljesül az Ore-feltétel ($d(u) + d(v) \ge n$ minden nem szomszédos párra), de van olyan csúcsa, amelynek foka kisebb, mint $\frac{n}{2}$ (így a Dirac-tétel nem alkalmazható).
**Példa:** Legyen $n = 5$, és tekintsük a $G$ gráfot az $\{1, 2, 3, 4, 5\}$ csúcshalmazon úgy, hogy a $\{2, 3, 4, 5\}$ csúcsok egy $K_4$-et alkotnak, az $1$-es csúcs pedig csak a $2$ és $3$ csúcsokkal van összekötve.
- Fokszámok:
  $d(1) = 2$,
  $d(2) = 4$,
  $d(3) = 4$,
  $d(4) = 3$,
  $d(5) = 3$.
- Mivel $d(1) = 2 < \frac{5}{2} = 2.5$, a **Dirac-tétel nem alkalmazható**.
- A nem szomszédos csúcspárok kizárólag az $\{1, 4\}$ és $\{1, 5\}$:
  $d(1) + d(4) = 2 + 3 = 5 \ge 5$,
  $d(1) + d(5) = 2 + 3 = 5 \ge 5$.
  Minden nem szomszédos pár fokszámösszege legalább $n = 5$, így az **Ore-tétel alkalmazható**, és garantálja a Hamilton-kör létezését (amely valóban létezik, pl. $1 - 2 - 4 - 5 - 3 - 1$).

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.05,
  v/.style={circle, draw=black, fill=white, inner sep=2.5pt, font=\small}
]
  \node[v, label=left:{$1 \ (\deg=2)$}] (1) at (0, 1.2) {1};
  \node[v, label=above:{$2 \ (\deg=4)$}] (2) at (2, 2.2) {2};
  \node[v, label=below:{$3 \ (\deg=4)$}] (3) at (2, 0.2) {3};
  \node[v, label=above:{$4 \ (\deg=3)$}] (4) at (4, 2.2) {4};
  \node[v, label=below:{$5 \ (\deg=3)$}] (5) at (4, 0.2) {5};

  % 1 csatlakozasa 2-hoz es 3-hoz
  \draw[thick] (1) -- (2);
  \draw[thick] (1) -- (3);

  % {2,3,4,5} K4 reszgraf
  \draw[thick] (2) -- (4) -- (5) -- (3) -- (2);
  \draw[thick] (2) -- (5);
  \draw[thick] (3) -- (4);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**c)** Az Ore-tétel feltétele nem szükséges: tekintsük újra az $n \ge 5$ csúcsú $C_n$ kört (pl. $C_5$).
Van benne Hamilton-kör, de bármely két nem szomszédos csúcs fokszámösszege $2 + 2 = 4 < 5 = n$. Tehát van Hamilton-kör anélkül, hogy az Ore-feltétel teljesülne.

::: elmelet
**Elméleti háttér — Dirac- és Ore-feltétel viszonya.** A három állítás szigorú következményláncot alkot ($n \ge 3$ egyszerű gráfokra):
$$\text{Dirac-feltétel } \big(\forall v: d(v) \ge \tfrac{n}{2}\big) \implies \text{Ore-feltétel } \big(\forall uv \notin E: d(u) + d(v) \ge n\big) \implies \text{van Hamilton-kör}.$$
Egyik nyíl sem fordítható meg: a b) rész gráfja teljesíti az Ore-feltételt, de van $< n/2$ fokú csúcsa (szomszédai mind nagy fokúak); a $C_5$ körben pedig van Hamilton-kör, de nem teljesíti az Ore-feltételt.
:::

---

## 94. feladat

a) Mutass olyan gráfot, amelyben minden csúcs foka páros, még sincs benne zárt Euler-vonal!

b) Mutass olyan gráfot, amely nem összefüggő, de van benne zárt Euler-vonal!

**Megoldás.**

**a)** Vegyünk két diszjunkt háromszöget: $G = C_3 \cup C_3$.
Ebben a gráfban 6 csúcs van, és minden csúcs foka pontosan 2 (tehát páros). Ennek ellenére nincs zárt Euler-vonal, mivel a gráf nem összefüggő, így egyetlen séta nem tartalmazhatja mindkét diszjunkt háromszög éleit.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2.5pt}
]
  % 1. C3
  \node[v] (a1) at (0, 0) {};
  \node[v] (a2) at (1.4, 0) {};
  \node[v] (a3) at (0.7, 1.1) {};
  \draw[thick] (a1) -- (a2);
  \draw[thick] (a2) -- (a3);
  \draw[thick] (a3) -- (a1);

  % 2. C3
  \node[v] (b1) at (2.6, 0) {};
  \node[v] (b2) at (4.0, 0) {};
  \node[v] (b3) at (3.3, 1.1) {};
  \draw[thick] (b1) -- (b2);
  \draw[thick] (b2) -- (b3);
  \draw[thick] (b3) -- (b1);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**b)** Euler tétele megengedi, hogy a gráfban legyenek olyan komponensek, amelyek egyetlen izolált csúcsból állnak (nem tartalmaznak élt).
Legyen $G$ egy 3 hosszú kör és egy izolált csúcs uniója:
$$V = \{1, 2, 3, 4\}, \qquad E = \{\{1, 2\}, \{2, 3\}, \{3, 1\}\}.$$
A 4-es csúcs foka 0, így a gráf nem összefüggő (két komponense van: $\{1, 2, 3\}$ és $\{4\}$).
Ugyanakkor az $1 - 2 - 3 - 1$ zárt séta a gráf **összes élét** pontosan egyszer tartalmazza, vagyis definíció szerint zárt Euler-vonal!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2.5pt, font=\small}
]
  \node[v] (c1) at (0, 0) {1};
  \node[v] (c2) at (1.4, 0) {2};
  \node[v] (c3) at (0.7, 1.1) {3};
  \draw[thick] (c1) -- (c2);
  \draw[thick] (c2) -- (c3);
  \draw[thick] (c3) -- (c1);

  \node[v, fill=gray!20] (c4) at (2.6, 0.5) {4};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — izolált csúcsok és az Euler-tétel pontos megfogalmazása.** Az Euler-vonal definíciója azt követeli meg, hogy a vonal a gráf **minden élét** pontosan egyszer tartalmazza (a csúcsok érintését nem írja elő). Ezért a szükséges és elégséges feltételben az összefüggőség pontosan azt jelenti, hogy **legfeljebb egy olyan komponens van, amely tartalmaz élt** (az izolált csúcsok nem akadályozzák az Euler-vonalat, viszont két külön éllel rendelkező komponens már igen).
:::

---

## 95. feladat

a) Mutass olyan egyszerű gráfot, amelyben nincs Hamilton-út, de a csúcstörlős kritériummal ezt nem lehet kimutatni!

b) Adj analóg példát Hamilton-körre is, legalább három csúcson!

c) Mutass olyan egyszerű gráfot, amelyben van Hamilton-út és zárt Euler-vonal, de nincs Hamilton-kör!

**Megoldás.**

**a)** Olyan egyszerű gráfot kell megadnunk, amelyben **nincs Hamilton-út**, de **minden** $S \subset V$ csúcshalmazra teljesül a csúcstörlős szükséges feltétel:
$$c(G - S) \le |S| + 1.$$

**Konstrukció:**
Tekintsünk két kitüntetett csúcsot, $x$-et és $y$-t, amelyeket összekötünk egymással.
Csatoljunk hozzájuk 3 darab független komponenst: $C_1, C_2, C_3$.
Mindegyik $C_i$ legyen egy olyan 4 csúcsú gráf ($v_{i,1}, v_{i,2}, v_{i,3}, v_{i,4}$), amely a $K_4$-ből egyetlen él elhagyásával keletkezik (a hiányzó él $\{v_{i,2}, v_{i,4}\}$).
Mindhárom komponensben $x$-et kössük össze $v_{i,1}$-gyel, $y$-t pedig $v_{i,3}$-mal.
A gráf összesen $2 + 3 \times 4 = 14$ csúcsú.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=2.2pt, font=\small},
  hub/.style={circle, draw=black, fill=blue!15, inner sep=2.5pt, font=\small\bfseries}
]
  % Kituntetett csucsok: x es y
  \node[hub] (x) at (-1.5, 2.5) {$x$};
  \node[hub] (y) at (1.5, 2.5) {$y$};
  \draw[very thick] (x) -- (y);

  % C1 komponens (bal)
  \node[pt] (v11) at (-3.8, 1.1) {$v_{1,1}$};
  \node[pt] (v13) at (-2.6, 1.1) {$v_{1,3}$};
  \node[pt] (v12) at (-4.2, 0.0) {$v_{1,2}$};
  \node[pt] (v14) at (-2.2, 0.0) {$v_{1,4}$};
  \draw[thick] (v11) -- (v12) -- (v13) -- (v14) -- (v11);
  \draw[thick] (v11) -- (v13);
  \draw[thick, blue!80!black] (x) -- (v11);
  \draw[thick, blue!80!black] (y) -- (v13);

  % C2 komponens (kozep)
  \node[pt] (v21) at (-0.6, 1.1) {$v_{2,1}$};
  \node[pt] (v23) at (0.6, 1.1) {$v_{2,3}$};
  \node[pt] (v22) at (-1.0, 0.0) {$v_{2,2}$};
  \node[pt] (v24) at (1.0, 0.0) {$v_{2,4}$};
  \draw[thick] (v21) -- (v22) -- (v23) -- (v24) -- (v21);
  \draw[thick] (v21) -- (v23);
  \draw[thick, blue!80!black] (x) -- (v21);
  \draw[thick, blue!80!black] (y) -- (v23);

  % C3 komponens (jobb)
  \node[pt] (v31) at (2.6, 1.1) {$v_{3,1}$};
  \node[pt] (v33) at (3.8, 1.1) {$v_{3,3}$};
  \node[pt] (v32) at (2.2, 0.0) {$v_{3,2}$};
  \node[pt] (v34) at (4.2, 0.0) {$v_{3,4}$};
  \draw[thick] (v31) -- (v32) -- (v33) -- (v34) -- (v31);
  \draw[thick] (v31) -- (v33);
  \draw[thick, blue!80!black] (x) -- (v31);
  \draw[thick, blue!80!black] (y) -- (v33);
\end{tikzpicture}
\end{adjustbox}
\end{center}

*Miért nincs benne Hamilton-út?*
Egy Hamilton-útnak mindhárom $C_1, C_2, C_3$ komponenst be kell járnia. Mivel a komponensek között csak $x$-en és $y$-on keresztül lehet átjárni, és egy út $x$-et legfeljebb egyszer, $y$-t is legfeljebb egyszer érintheti:
- Legfeljebb két komponens tartalmazhatja az út végpontjait (egyikben indul, másikban végződik).
- A harmadik (közbenső) komponensbe az útnak az egyik kitüntetett csúcson (pl. $x$-en át $v_{i,1}$-nél) be kell lépnie, és a másikon (pl. $y$-on át $v_{i,3}$-nál) ki kell lépnie, miközben bejárja a komponens *összes* csúcsát!
Azonban a $K_4 \setminus \{v_{i,2}, v_{i,4}\}$ gráfban a $v_{i,2}$ és $v_{i,4}$ csúcsok szomszédai kizárólag a $\{v_{i,1}, v_{i,3}\}$ csúcspár. Ezért bármely $v_{i,1}$-ből induló és $v_{i,3}$-ban végződő egyszerű út legfeljebb az egyiküket tudja meglátogatni ($v_{i,1} - v_{i,2} - v_{i,3}$ vagy $v_{i,1} - v_{i,4} - v_{i,3}$), de mindkettőt egyszerre sosem!
Így egyik komponens sem tud közbenső komponensként viselkedni, tehát a gráfban **nincs Hamilton-út**.

*Miért nem mutatja ezt ki a csúcstörlős feltétel?*
Az $S = \{x, y\}$ törlésével ($|S| = 2$) a megmaradó gráf komponenseinek száma 3 ($C_1, C_2, C_3$).
A feltétel szerint $c(G - S) \le |S| + 1 = 2 + 1 = 3$, ami teljesül!
Minden más $S$ részhalmazra szintén igazolható (akár gépi ellenőrzéssel is), hogy $c(G - S) \le |S| + 1$, tehát a csúcstörlős feltétellel a Hamilton-út hiánya nem mutatható ki.

**b)** Hamilton-körre az analóg tulajdonság: a gráfban nincs Hamilton-kör, de minden $S \subset V$ esetén $c(G - S) \le |S|$.
A klasszikus példa a **Petersen-gráf** ($n = 10$ csúcs, 15 él):
- Ismert tétel, hogy a Petersen-gráfban **nincs Hamilton-kör** (például a külső 5-szög és belső 5-ágú csillag közötti küllők paritásos számlálásával igazolható).
- Ugyanakkor a Petersen-gráf 3-szorosan összefüggő, és tetszőleges $S \subset V$ csúcshalmazra $c(G - S) \le |S|$, vagyis a csúcstörlős kritérium nem tudja kimutatni a Hamilton-kör hiányát.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2.5pt}
]
  % Kulso 5-szog
  \foreach \i in {1,...,5} {
    \node[v] (O\i) at ({90 + (\i-1)*72}:2.2) {};
  }
  \draw[thick] (O1) -- (O2) -- (O3) -- (O4) -- (O5) -- (O1);

  % Belso 5-szog / csillag
  \foreach \i in {1,...,5} {
    \node[v] (I\i) at ({90 + (\i-1)*72}:1.1) {};
  }
  \draw[thick] (I1) -- (I3) -- (I5) -- (I2) -- (I4) -- (I1);

  % Kullok
  \foreach \i in {1,...,5} {
    \draw[thick] (O\i) -- (I\i);
  }
\end{tikzpicture}
\end{adjustbox}
\end{center}

**c)** Olyan gráfot keresünk, amelyben van Hamilton-út és zárt Euler-vonal, de nincs Hamilton-kör.
**Példa:** A „pillangó gráf” (két háromszög egy közös csúccsal):
Legyen $V = \{v, a_1, a_2, b_1, b_2\}$, és az élek a két háromszög élei: $v - a_1 - a_2 - v$ és $v - b_1 - b_2 - v$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2.5pt, font=\small}
]
  \node[v, fill=red!15] (v) at (0, 0) {$v$};
  \node[v] (a1) at (-1.8, 0.9) {$a_1$};
  \node[v] (a2) at (-1.8, -0.9) {$a_2$};
  \node[v] (b1) at (1.8, 0.9) {$b_1$};
  \node[v] (b2) at (1.8, -0.9) {$b_2$};

  \draw[thick] (v) -- (a1);
  \draw[thick] (a1) -- (a2);
  \draw[thick] (a2) -- (v);
  \draw[thick] (v) -- (b1);
  \draw[thick] (b1) -- (b2);
  \draw[thick] (b2) -- (v);
\end{tikzpicture}
\end{adjustbox}
\end{center}
- **Zárt Euler-vonal:** Minden csúcs foka páros ($d(v) = 4$, $d(a_1) = d(a_2) = d(b_1) = d(b_2) = 2$), és a gráf összefüggő, így van zárt Euler-vonal:
  $$v - a_1 - a_2 - v - b_1 - b_2 - v.$$
- **Hamilton-út:** Létezik:
  $$a_1 - a_2 - v - b_1 - b_2.$$
  Ez mind az 5 csúcsot bejárja.
- **Hamilton-kör nincs:** Ha töröljük a $v$ csúcsot, a gráf 2 komponensre esik ($c(G - \{v\}) = 2 > |\{v\}| = 1$), így a csúcstörlős feltétel miatt nem tartalmazhat Hamilton-kört.

::: elmelet
**Elméleti háttér — a csúcstörlős feltétel csak szükséges, de nem elégséges.** Bár a $c(G - S) \le |S|$ (Hamilton-körre), illetve $c(G - S) \le |S| + 1$ (Hamilton-útra) feltétel a leggyakoribb módszer a nemlétezés bizonyítására, vannak olyan gráfok (például a Petersen-gráf vagy a belsőleg „zsákutcát” tartalmazó $K_4 - e$ blokkokkal felépített gráfok), amelyek minden $S$-re teljesítik az egyenlőtlenséget, mégsem Hamilton-gráfok. Az Euler- és a Hamilton-tulajdonság egymástól független: a pillangógráf Euler-gráf (minden foka páros), de vágócsúcsa miatt nincs benne Hamilton-kör.
:::

---

## 96. feladat

A bal oldali palotaalaprajz szerint a) legkevesebb hány ajtót kell befalazni ahhoz, hogy tehessünk olyan sétát, amely során minden megmaradó ajtón pontosan egyszer megyünk át? b) És ha még vissza is akarunk érni a kiindulási terembe?

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.85]
  % Kulso fal
  \draw[very thick] (0, 0) rectangle (8, 4);

  % Fuggoleges falak
  \draw[thick] (1.5, 0) -- (1.5, 0.26);
  \draw[thick] (1.5, 0.76) -- (1.5, 1.26);
  \draw[thick] (1.5, 1.76) -- (1.5, 2.26);
  \draw[thick] (1.5, 2.76) -- (1.5, 3.26);
  \draw[thick] (1.5, 3.76) -- (1.5, 4);

  \draw[thick] (3, 1) -- (3, 1.26);
  \draw[thick] (3, 1.76) -- (3, 2.26);
  \draw[thick] (3, 2.76) -- (3, 3);

  \draw[thick] (4, 0) -- (4, 1.26);
  \draw[thick] (4, 1.76) -- (4, 2.26);
  \draw[thick] (4, 2.76) -- (4, 4);

  \draw[thick] (5, 1) -- (5, 1.26);
  \draw[thick] (5, 1.76) -- (5, 2.26);
  \draw[thick] (5, 2.76) -- (5, 3);

  \draw[thick] (6.5, 0) -- (6.5, 0.26);
  \draw[thick] (6.5, 0.76) -- (6.5, 1.26);
  \draw[thick] (6.5, 1.76) -- (6.5, 2.26);
  \draw[thick] (6.5, 2.76) -- (6.5, 3.26);
  \draw[thick] (6.5, 3.76) -- (6.5, 4);

  % Vizszintes falak
  \draw[thick] (0, 2) -- (0.16, 2);
  \draw[thick] (0.56, 2) -- (0.96, 2);
  \draw[thick] (1.36, 2) -- (1.5, 2);

  \draw[thick] (1.5, 1) -- (3.26, 1);
  \draw[thick] (3.76, 1) -- (4.26, 1);
  \draw[thick] (4.76, 1) -- (6.5, 1);

  \draw[thick] (3, 2) -- (5, 2);

  \draw[thick] (1.5, 3) -- (3.26, 3);
  \draw[thick] (3.76, 3) -- (4.26, 3);
  \draw[thick] (4.76, 3) -- (6.5, 3);

  \draw[thick] (6.5, 2) -- (6.66, 2);
  \draw[thick] (7.06, 2) -- (7.46, 2);
  \draw[thick] (7.86, 2) -- (8, 2);

  % Ajtok zaro vonalai
  \draw (0.16, 1.85) -- (0.16, 2.15); \draw (0.56, 1.85) -- (0.56, 2.15);
  \draw (0.96, 1.85) -- (0.96, 2.15); \draw (1.36, 1.85) -- (1.36, 2.15);
  \draw (6.66, 1.85) -- (6.66, 2.15); \draw (7.06, 1.85) -- (7.06, 2.15);
  \draw (7.46, 1.85) -- (7.46, 2.15); \draw (7.86, 1.85) -- (7.86, 2.15);
  \draw (1.35, 0.26) -- (1.65, 0.26); \draw (1.35, 0.76) -- (1.65, 0.76);
  \draw (1.35, 1.26) -- (1.65, 1.26); \draw (1.35, 1.76) -- (1.65, 1.76);
  \draw (1.35, 2.26) -- (1.65, 2.26); \draw (1.35, 2.76) -- (1.65, 2.76);
  \draw (1.35, 3.26) -- (1.65, 3.26); \draw (1.35, 3.76) -- (1.65, 3.76);
  \draw (6.35, 0.26) -- (6.65, 0.26); \draw (6.35, 0.76) -- (6.65, 0.76);
  \draw (6.35, 1.26) -- (6.65, 1.26); \draw (6.35, 1.76) -- (6.65, 1.76);
  \draw (6.35, 2.26) -- (6.65, 2.26); \draw (6.35, 2.76) -- (6.65, 2.76);
  \draw (6.35, 3.26) -- (6.65, 3.26); \draw (6.35, 3.76) -- (6.65, 3.76);
  \draw (2.85, 1.26) -- (3.15, 1.26); \draw (2.85, 1.76) -- (3.15, 1.76);
  \draw (2.85, 2.26) -- (3.15, 2.26); \draw (2.85, 2.76) -- (3.15, 2.76);
  \draw (4.85, 1.26) -- (5.15, 1.26); \draw (4.85, 1.76) -- (5.15, 1.76);
  \draw (4.85, 2.26) -- (5.15, 2.26); \draw (4.85, 2.76) -- (5.15, 2.76);
  \draw (3.85, 1.26) -- (4.15, 1.26); \draw (3.85, 1.76) -- (4.15, 1.76);
  \draw (3.85, 2.26) -- (4.15, 2.26); \draw (3.85, 2.76) -- (4.15, 2.76);
  \draw (3.26, 0.85) -- (3.26, 1.15); \draw (3.76, 0.85) -- (3.76, 1.15);
  \draw (4.26, 0.85) -- (4.26, 1.15); \draw (4.76, 0.85) -- (4.76, 1.15);
  \draw (3.26, 2.85) -- (3.26, 3.15); \draw (3.76, 2.85) -- (3.76, 3.15);
  \draw (4.26, 2.85) -- (4.26, 3.15); \draw (4.76, 2.85) -- (4.76, 3.15);

  % Termek feliratai
  \node[font=\footnotesize, gray] at (0.75, 3) {$S_1$};
  \node[font=\footnotesize, gray] at (0.75, 1) {$S_2$};
  \node[font=\footnotesize, gray] at (2.25, 3.5) {$F_1$};
  \node[font=\footnotesize, gray] at (2.25, 0.5) {$F_2$};
  \node[font=\footnotesize, gray] at (2.25, 2) {$K_1$};
  \node[font=\footnotesize, gray] at (3.5, 2.5) {$B_1$};
  \node[font=\footnotesize, gray] at (3.5, 1.5) {$B_2$};
  \node[font=\footnotesize, gray] at (4.5, 2.5) {$B_3$};
  \node[font=\footnotesize, gray] at (4.5, 1.5) {$B_4$};
  \node[font=\footnotesize, gray] at (5.75, 2) {$K_2$};
  \node[font=\footnotesize, gray] at (5.75, 3.5) {$F_3$};
  \node[font=\footnotesize, gray] at (5.75, 0.5) {$F_4$};
  \node[font=\footnotesize, gray] at (7.25, 3) {$S_3$};
  \node[font=\footnotesize, gray] at (7.25, 1) {$S_4$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

Modellezzük a palotát gráffal (duális gráf): a gráf csúcsai a palota termei, és két csúcs között pontosan akkor fut él, ha a két megfelelő terem között van ajtó.

### A palota gráfjának felépítése

A palota alaprajzán az alábbi 14 terem található (vízszintes és függőleges szimmetriával):
- **Bal szárny (7 terem):**
  - $S_1$ (bal-felső sarokterem) és $S_2$ (bal-alsó sarokterem)
  - $F_1$ (felső-bal folyosó) és $F_2$ (alsó-bal folyosó)
  - $K_1$ (középső-bal terem)
  - $B_1$ (belső felső-bal terem) és $B_2$ (belső alsó-bal terem)
- **Jobb szárny (7 terem):**
  - $B_3$ (belső felső-jobb terem) és $B_4$ (belső alsó-jobb terem)
  - $K_2$ (középső-jobb terem)
  - $F_3$ (felső-jobb folyosó) és $F_4$ (alsó-jobb folyosó)
  - $S_3$ (jobb-felső sarokterem) és $S_4$ (jobb-alsó sarokterem)

A palotában összesen **22 ajtó** (él) található:
- $S_1$ és $S_2$ között a válaszfalon **2 ajtó** nyílik (párhuzamos élek). Hasonlóan $S_3$ és $S_4$ között is **2 ajtó** van.
- A bal szárnyon belül: $S_1 - F_1$, $S_1 - K_1$, $S_2 - F_2$, $S_2 - K_1$, $F_1 - B_1$, $F_2 - B_2$, $K_1 - B_1$, $K_1 - B_2$ (8 ajtó).
- A jobb szárnyon belül szimmetrikusan: $S_3 - F_3$, $S_3 - K_2$, $S_4 - F_4$, $S_4 - K_2$, $F_3 - B_3$, $F_4 - B_4$, $K_2 - B_3$, $K_2 - B_4$ (8 ajtó).
- A **két szárny közötti egyetlen összeköttetést** a két belső átjáró alkotja:
  - $B_1 - B_3$ (felső átjáró a középső függőleges falon)
  - $B_2 - B_4$ (alsó átjáró a középső függőleges falon)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.05,
  room/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small},
  oddroom/.style={circle, draw=red!80!black, fill=red!15, inner sep=2pt, font=\small\bfseries},
  hall/.style={rectangle, rounded corners=3pt, draw=blue!70!black, fill=blue!10, inner sep=3pt, font=\small},
  corridor/.style={rectangle, draw=gray, fill=gray!15, inner sep=2.5pt, font=\small},
  door/.style={thick}
]
  % Csucsok
  \node[room] (S1) at (0, 3) {$S_1$ \scriptsize (4)};
  \node[room] (S2) at (0, 1) {$S_2$ \scriptsize (4)};
  \node[corridor] (F1) at (2.2, 3.5) {$F_1$ \scriptsize (2)};
  \node[corridor] (F2) at (2.2, 0.5) {$F_2$ \scriptsize (2)};
  \node[hall] (K1) at (1.8, 2) {$K_1$ \scriptsize (4)};
  \node[oddroom] (B1) at (3.3, 2.6) {$B_1$ \scriptsize (3)};
  \node[oddroom] (B2) at (3.3, 1.4) {$B_2$ \scriptsize (3)};

  \node[oddroom] (B3) at (4.7, 2.6) {$B_3$ \scriptsize (3)};
  \node[oddroom] (B4) at (4.7, 1.4) {$B_4$ \scriptsize (3)};
  \node[hall] (K2) at (6.2, 2) {$K_2$ \scriptsize (4)};
  \node[corridor] (F3) at (5.8, 3.5) {$F_3$ \scriptsize (2)};
  \node[corridor] (F4) at (5.8, 0.5) {$F_4$ \scriptsize (2)};
  \node[room] (S3) at (8, 3) {$S_3$ \scriptsize (4)};
  \node[room] (S4) at (8, 1) {$S_4$ \scriptsize (4)};

  % Elek
  \draw[door] (S1) to[bend left=20] (S2);
  \draw[door] (S1) to[bend right=20] (S2);
  \draw[door] (S1) -- (F1);
  \draw[door] (S1) -- (K1);
  \draw[door] (S2) -- (F2);
  \draw[door] (S2) -- (K1);
  \draw[door] (F1) -- (B1);
  \draw[door] (F2) -- (B2);
  \draw[door] (K1) -- (B1);
  \draw[door] (K1) -- (B2);

  \draw[door, very thick] (B1) -- node[above, font=\scriptsize] {felső átjáró} (B3);
  \draw[door, very thick] (B2) -- node[below, font=\scriptsize] {alsó átjáró} (B4);

  \draw[door] (B3) -- (K2);
  \draw[door] (B4) -- (K2);
  \draw[door] (B3) -- (F3);
  \draw[door] (B4) -- (F4);
  \draw[door] (F3) -- (S3);
  \draw[door] (F4) -- (S4);
  \draw[door] (K2) -- (S3);
  \draw[door] (K2) -- (S4);
  \draw[door] (S3) to[bend left=20] (S4);
  \draw[door] (S3) to[bend right=20] (S4);
\end{tikzpicture}
\end{adjustbox}
\end{center}

Számoljuk meg a termek fokszámait (az ajtók számát):
- **4 páratlan fokú terem:** $d(B_1) = d(B_2) = d(B_3) = d(B_4) = 3$.
- **10 páros fokú terem:**
  - $d(F_1) = d(F_2) = d(F_3) = d(F_4) = 2$,
  - $d(S_1) = d(S_2) = d(S_3) = d(S_4) = 4$,
  - $d(K_1) = d(K_2) = 4$.

Egy ajtó befalazása pontosan egy él törlését jelenti a gráfból, ami a két érintett terem fokszámát $1$-gyel csökkenti, így azok paritását az ellenkezőjére változtatja.

---

### a) Olyan séta, amely minden megmaradó ajtón pontosan egyszer megy át

Ez egy **nyílt (vagy zárt) Euler-vonal**.
Euler tétele szerint egy összefüggő gráfban akkor és csak akkor létezik nyílt Euler-vonal, ha a páratlan fokú csúcsok száma legfeljebb $2$ (pontosan $0$ vagy $2$).

1. Jelenleg $4$ páratlan fokú csúcs van, így legalább egy befalazás szükséges ($0$ nem elég).
2. Egyetlen ajtó befalazásával két szomszédos csúcs fokszáma csökken $1$-gyel. Ha olyan ajtót választunk, amely két páratlan csúcsot köt össze, akkor mindkét érintett csúcs párossá válik, így a páratlan csúcsok száma $4 - 2 = 2$-re csökken.
3. Befalazzuk a két felső belső terem közötti **$B_1 - B_3$ felső átjárót**:
   - $B_1$ és $B_3$ foka $3$-ról $2$-re csökken (**páros** lesz).
   - $B_2$ és $B_4$ foka változatlanul $3$ marad (**páratlan**).
   - A többi 10 terem foka változatlanul páros.
   - **Összefüggőség:** A palota megmaradó ajtóinak gráfja **összefüggő marad**, hiszen a bal és jobb szárnyat az alsó átjáró ($B_2 - B_4$) továbbra is közvetlenül összeköti.

Így pontosan 2 páratlan fokú csúcs ($B_2$ és $B_4$) marad egy összefüggő gráfban, tehát létezik nyílt Euler-séta (amely a $B_2$ és $B_4$ termek egyike és másika között halad).

**Válasz: Legkevesebb 1 ajtót kell befalazni.**

---

### b) Visszatérés a kiindulási terembe (zárt Euler-vonal)

A feltétel egy **zárt Euler-vonal** létezését írja elő.
Euler tétele szerint ehhez a megmaradó ajtók gráfjának **összefüggőnek** kell lennie, és **minden terem foka páros** kell legyen ($0$ páratlan csúcs).

#### Miért hibás a naiv „2 ajtó elég” állítás?
A 4 páratlan csúcs paritásának párosra változtatásához 2 él elhagyásával a 2 élnek a 4 páratlan csúcs között kellene futnia:
- a felső $B_1 - B_3$ átjárónak, és
- az alsó $B_2 - B_4$ átjárónak.

Csakhogy a $\{B_1 - B_3, \ B_2 - B_4\}$ élpár a palota bal szárnya ($7$ terem) és jobb szárnya ($7$ terem) közötti **egyetlen összeköttetés (egy 2 élű vágás)**!
Ha mindkét átjárót befalazzuk, a gráf **két diszjunkt összefüggő komponensre esik szét** (mindkét komponensben 10-10 megmaradó ajtóval). Két diszjunkt épületrész ajtóit egyetlen összefüggő sétával lehetetlen bejárni, így **2 ajtó befalazásával nem valósítható meg zárt Euler-séta**.

#### Miért nem elegendő 3 ajtó befalazása sem?
Egy zárt Euler-vonalat tartalmazó gráfban **egyetlen vágás sem lehet páratlan méretű** (speciálisan nem tartalmazhat hidat / vágóélt), hiszen a séta ahányszor átmegy a vágáson az egyik oldalra, pontosan annyiszor kell visszatérnie a másik oldalra.
- Ha a két szárnyat összekötő átjárók közül pontosan 1-et falazunk be, a másik megmaradó átjáró híd lesz a két oldal között, amin zárt séta nem mehet át minden ajtón pontosan egyszer.
- Ha mindkét összekötő átjáró ($B_1 - B_3$ és $B_2 - B_4$) megmarad, akkor a 4 belső terem ($B_1, B_2, B_3, B_4$) fokát kizárólag a saját szárnyuk felé néző ajtókkal lehet csökkenteni. Mivel mind a 4 teremhez külön, nem közös ajtók vezetnek a többi terem felől, mind a 4 terem paritásának megváltoztatásához legalább $1-1$ külön ajtót – összesen tehát legalább 4 ajtót – kell befalazni.

#### Megvalósítás 4 ajtó befalazásával
Befalazzuk a 4 belső terem és a szomszédos nagy termek ($K_1, K_2$) közötti ajtókat:
1. $K_1 - B_1$
2. $K_1 - B_2$
3. $K_2 - B_3$
4. $K_2 - B_4$

Ekkor a fokszámok:
- $\deg(B_1) = \deg(B_2) = \deg(B_3) = \deg(B_4) = 3 - 1 = 2$ (**páros**).
- $\deg(K_1) = \deg(K_2) = 4 - 2 = 2$ (**páros** maradt).
- Az összes többi terem foka változatlan: $\deg(F_i) = 2$, $\deg(S_i) = 4$ (mind **páros**).
- **Összefüggőség:** A palota teljesen összefüggő marad: a bal és jobb oldal között mindkét átjáró ($B_1 - B_3$ és $B_2 - B_4$) nyitva áll, és a termek körbejárhatók a folyosókon ($F_1, F_2, F_3, F_4$) és a saroktermeken ($S_1, S_2, S_3, S_4$) keresztül.

Mivel minden csúcs foka páros és a gráf összefüggő, létezik zárt Euler-séta.

**Válasz: Legkevesebb 4 ajtót kell befalazni.**

::: elmelet
**Elméleti háttér — élkihagyás Euler-tulajdonsághoz: fokparitás és összefüggőség (vágások).** Egy él törlése két csúcs fokának paritását változtatja meg, ezért $2k$ páratlan fokú csúcs eltüntetéséhez legalább $k$ él törlése szükséges. A zárt Euler-vonalhoz azonban az is kell, hogy a megmaradó gráf **összefüggő** és **hídmentes** legyen (minden vágásban páros sok, tehát nemüres vágásban legalább $2$ él maradjon!). Itt a két szárny közötti $\{B_1B_3, B_2B_4\}$ kétélű vágás egyik élét sem szabad törölni zárt bejáráshoz, így a $4$ páratlan csúcs paritását $4$ külön él törlésével kell javítani.
:::

---

## 97. feladat

Mutasd meg, hogy a jobb oldali gráfban a) van Hamilton-út és Hamilton-kör (például a csúcsok megfelelő felsorolásával); b) nincs olyan Hamilton-kör, amelyben az $X$ és az $Y$ szomszédos!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.05,
  pt/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small\bfseries}
]
  \node[pt] (A) at (90:2.3) {$A$};
  \node[pt] (B) at (54:2.3) {$B$};
  \node[pt] (C) at (18:2.3) {$C$};
  \node[pt] (D) at (-18:2.3) {$D$};
  \node[pt] (E) at (-54:2.3) {$E$};
  \node[pt] (F) at (-90:2.3) {$F$};
  \node[pt] (G) at (-126:2.3) {$G$};
  \node[pt] (H) at (-162:2.3) {$H$};
  \node[pt] (I) at (162:2.3) {$I$};
  \node[pt] (J) at (126:2.3) {$J$};
  \node[pt, fill=blue!10] (X) at (0, 1.1) {$X$};
  \node[pt, fill=blue!10] (Y) at (0, -1.1) {$Y$};

  \draw (A) -- (C); \draw (A) -- (I); \draw (A) -- (X);
  \draw (B) -- (D); \draw (B) -- (H); \draw (B) -- (J);
  \draw (C) -- (E); \draw (C) -- (G);
  \draw (D) -- (F); \draw (D) -- (X);
  \draw (E) -- (G); \draw (E) -- (X); \draw (E) -- (Y);
  \draw (F) -- (H); \draw (F) -- (Y);
  \draw (G) -- (I);
  \draw (H) -- (J);
  \draw (I) -- (Y);
  \draw (J) -- (X); \draw (J) -- (Y);
  \draw (X) -- (Y);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

A gráf 12 csúcsú: 10 külső csúcs ($A, B, C, D, E, F, G, H, I, J$) egy tízszög mentén, valamint 2 belső csúcs ($X, Y$).

**a)** **Hamilton-kör és Hamilton-út létezése:**
Adjuk meg a csúcsok egy olyan ciklikus felsorolását, ahol minden szomszédos pár között van él:
$$A - X - J - H - B - D - F - Y - I - G - E - C - A.$$
Ellenőrizzük az éleket a megadott gráfban:
1. $A - X$: él (van)
2. $X - J$: él (van)
3. $J - H$: él (van)
4. $H - B$: él (van)
5. $B - D$: él (van)
6. $D - F$: él (van)
7. $F - Y$: él (van)
8. $Y - I$: él (van)
9. $I - G$: él (van)
10. $G - E$: él (van)
11. $E - C$: él (van)
12. $C - A$: él (van)
Mind a 12 csúcs pontosan egyszer szerepel, és a kör bezárul. Ez egy **Hamilton-kör**.
Egy tetszőleges élét (pl. $C - A$) elhagyva a kapott sorozat **Hamilton-út**.

**b)** **Nincs olyan Hamilton-kör, amelyben $X$ és $Y$ szomszédos:**
Vizsgáljuk meg a 10 külső csúcs közötti éleket:
- A páratlan betűk halmaza $C_1 = \{A, C, E, G, I\}$ egy 5 hosszú kört alkot belső átlókkal: az élek $A-C, C-E, E-G, G-I, I-A$, valamint átlók mint $C-G$. Egyetlen él sem megy $C_1$-ből a páros betűk felé!
- A páros betűk halmaza $C_2 = \{B, D, F, H, J\}$ szintén egy 5 hosszú kört alkot ($B-D, D-F, F-H, H-J, J-B$), egy átlóval ($B-H$).
- A külső csúcsok között **egyetlen él sincs $C_1$ és $C_2$ között**! A $G - \{X, Y\}$ részgráf két diszjunkt összefüggő komponensre esik: $C_1$-re és $C_2$-re.

Tegyük fel indirekt, hogy létezik olyan $H$ Hamilton-kör, amelyben $X$ és $Y$ szomszédos (azaz $H$ tartalmazza az $\{X, Y\}$ élt).
- Ekkor az $\{X, Y\}$ él a kör egyik éle mindkét csúcsnál.
- Mivel egy körben minden csúcs foka pontosan 2, $X$-nek a körben pontosan egyetlen további éle van a külső csúcsok felé (legyen ez egy $u \in C_1 \cup C_2$ csúcs felé mutató él).
- Hasonlóan, $Y$-nak a körben pontosan egyetlen további éle van a külső csúcsok felé (legyen ez egy $v \in C_1 \cup C_2$ felé mutató él).
- Ha a $H$ körből elhagyjuk az $X$ és $Y$ csúcsokat, a megmaradt csúcsok egyetlen összefüggő utat kell alkossanak $u$ és $v$ között a $G - \{X, Y\}$ gráfban.
Azonban $G - \{X, Y\}$-ban nincsenek élek $C_1$ és $C_2$ között:
- Ha $u$ és $v$ mindketten $C_1$-ben lennének, az út sosem érhetné el $C_2$-t, így $C_2$ csúcsai kimaradnának a körből.
- Ha $u$ és $v$ mindketten $C_2$-ben lennének, $C_1$ csúcsai maradnának ki.
- Ha az egyik $C_1$-ben, a másik $C_2$-ben van, akkor nem létezhet köztük összefüggő út $G - \{X, Y\}$-ban.
Mindegyik eset ellentmondásra vezet, így **nem létezhet olyan Hamilton-kör, amelyben $X$ és $Y$ szomszédos**. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  c1/.style={circle, draw=blue!80!black, fill=blue!12, inner sep=1.8pt, font=\scriptsize\bfseries},
  c2/.style={circle, draw=red!80!black, fill=red!12, inner sep=1.8pt, font=\scriptsize\bfseries},
  xy/.style={circle, draw=black, fill=yellow!25, inner sep=2pt, font=\scriptsize\bfseries}
]
  % C1 komponens (bal)
  \node[c1] (A) at (-2.6, 1.3) {A};
  \node[c1] (C) at (-1.5, 0.5) {C};
  \node[c1] (E) at (-1.8, -0.9) {E};
  \node[c1] (G) at (-3.4, -0.9) {G};
  \node[c1] (I) at (-3.7, 0.5) {I};
  \draw[blue!40] (A) -- (I); \draw[blue!40] (C) -- (G);
  \draw[very thick, blue!80!black] (I) -- (G) -- (E) -- (C) -- (A);

  % X es Y hidcsucsok (kozep)
  \node[xy] (X) at (0, 0.9) {X};
  \node[xy] (Y) at (0, -0.9) {Y};
  \draw[dashed, black!45] (X) -- (Y);

  % C2 komponens (jobb)
  \node[c2] (J) at (1.5, 0.5) {J};
  \node[c2] (H) at (2.6, 1.3) {H};
  \node[c2] (B) at (3.7, 0.5) {B};
  \node[c2] (D) at (3.4, -0.9) {D};
  \node[c2] (F) at (1.8, -0.9) {F};
  \draw[red!40] (J) -- (B); \draw[red!40] (F) -- (H);
  \draw[very thick, red!80!black] (J) -- (H) -- (B) -- (D) -- (F);

  % X, Y kapcsolatai es a Hamilton-kor atjaroi
  \draw[very thick] (A) -- (X) -- (J);
  \draw[very thick] (F) -- (Y) -- (I);
  \draw[black!25] (E) -- (X); \draw[black!25] (D) -- (X);
  \draw[black!25] (E) -- (Y); \draw[black!25] (J) -- (Y);

  \node at (-2.6, -1.55) {\scriptsize $C_1 = \{A,C,E,G,I\}$};
  \node at (2.6, -1.55) {\scriptsize $C_2 = \{B,D,F,H,J\}$};
  \node at (0, -1.55) {\scriptsize $S = \{X,Y\}$ vágás};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — rejtett $2$-es csúcsvágás és tiltott él Hamilton-körben.** A szimmetrikus tízszögű rajzon nem azonnal látszik, hogy a külső $10$ csúcs valójában két egymástól teljesen független $5$-ös komponensre ($C_1$ és $C_2$, a páratlan és a páros sorszámú betűkre) esik szét, amelyeket kizárólag az $S = \{X, Y\}$ kételemű vágóhalmaz köt össze! Mivel egy Hamilton-körnek az egyik komponensből a másikba át kell mennie és vissza is kell térnie, az $X$ és $Y$ csúcsok mindkettőnek egy-egy $C_1$-beli és egy-egy $C_2$-beli élét kell használniuk a körben — így az $XY$ élre már nem marad szabad fokszám egyiküknél sem.
:::

---

## 98. feladat

Tíz házaspár mindegyik tagjára igaz, hogy a maradék kilenc házaspár mindegyikének legalább egyik tagját ismeri. Az ismeretség kölcsönös, és mindenki ismeri a saját házastársát is. Bizonyítsd be, hogy a húsz személy leültethető egy húszszemélyes, kör alakú asztalhoz úgy, hogy mindenki ismerje mindkét szomszédját!

**Megoldás.**

Készítsünk ismeretségi gráfot:
- A csúcsok a személyek: $n = 10 \times 2 = 20$ csúcs.
- Két csúcs között él fut, ha a két személy ismeri egymást.
- A feladat kérdése az, hogy van-e Hamilton-kör ebben a 20 csúcsú egyszerű gráfban.

Becsüljük meg egy tetszőleges $P$ személy fokszámát (az ismerőseinek számát):
1. $P$ ismeri a saját házastársát: ez legalább 1 személy.
2. A maradék 9 házaspár mindegyikéből ismeri legalább az egyik tagot: ez további legalább 9 személy.
Tehát bármely $P$ csúcs foka:
$$d(P) \ge 1 + 9 = 10.$$

Mivel a csúcsszám $n = 20 \ge 3$, és minden csúcsra:
$$d(P) \ge 10 = \frac{20}{2} = \frac{n}{2},$$
a **Dirac-tétel** feltétele teljesül!
A Dirac-tétel értelmében a gráfban létezik Hamilton-kör.
A Hamilton-kör mentén leültetve a személyeket az asztal köré, mindenki mindkét mellette ülő szomszédját ismerni fogja. $\blacksquare$

::: elmelet
**Elméleti háttér — a Dirac-tétel közvetlen alkalmazása.** Ha $n \ge 3$ személy ismeretségi gráfjában mindenki legalább $n/2$ másik embert ismer ($\delta(G) \ge n/2$), akkor a Dirac-tétel azonnal garantálja a Hamilton-kör (vagyis a körasztal körüli jó leültetés) létezését.
:::

---

## 99. feladat

Hány Hamilton-út, illetve Hamilton-kör van a $K_{n,n}$ teljes páros gráfban, ha $n \ge 2$? Két utat vagy kört akkor tekintünk különbözőnek, ha eltér az élhalmazuk.

**Megoldás.**

Jelölje a két színosztályt $A = \{a_1, \dots, a_n\}$ és $B = \{b_1, \dots, b_n\}$.

**1. Hamilton-körök száma:**
Egy Hamilton-kör $2n$ csúcsú, és felváltva kell látogatnia $A$ és $B$ csúcsait:
$$a_{i_1} - b_{j_1} - a_{i_2} - b_{j_2} - \dots - a_{i_n} - b_{j_n} - a_{i_1}.$$
- A ciklikus elforgatások kiküszöbölésére rögzítsük a kezdőcsúcsot: legyen ez az $a_1 \in A$ csúcs.
- A maradék $n-1$ darab $A$-beli csúcs sorrendje $(n-1)!$-féleképpen választható meg.
- Az $n$ darab $B$-beli csúcs beiktatási sorrendje $n!$-féleképpen választható meg.
- Mivel a kört a két ellentétes körüljárási irányban bejárva ugyanazt az élhalmazt kapjuk, osztanunk kell 2-vel:
$$\text{Hamilton-körök száma} = \frac{(n-1)! \cdot n!}{2}.$$

**2. Hamilton-utak száma:**
Egy Hamilton-út $2n$ csúcsot tartalmaz, így $2n-1$ éle van. Felváltva látogatja $A$ és $B$ csúcsait:
- Vagy $A$-ban kezdődik és $B$-ben végződik: $a_{i_1}, b_{j_1}, \dots, a_{i_n}, b_{j_n}$.
  Az $A$ csúcsainak sorrendje $n!$, a $B$ csúcsainak sorrendje $n!$, ez $n! \cdot n! = (n!)^2$ lehetőség.
- Vagy $B$-ben kezdődik és $A$-ban végződik: $b_{j_1}, a_{i_1}, \dots, b_{j_n}, a_{i_n}$.
  Ez szintén $(n!)^2$ lehetőség.
Összesen $2 \cdot (n!)^2$ irányított csúcssorozat van.
Mivel két utat akkor tekintünk azonosnak, ha megegyezik az élhalmazuk, és egy irányítatlan utat pontosan a két végpontja felől indulva olvashatunk ki (az egyik $A$-ban, a másik $B$-ben kezdődik), minden élhalmaz pontosan 2 irányított sorozatnak felel meg.
Ezért:
$$\text{Hamilton-utak száma} = \frac{2 \cdot (n!)^2}{2} = (n!)^2.$$

::: elmelet
**Elméleti háttér — leszámlálás páros gráfokban és irányítatlan szimmetriák.** A $K_{n,n}$ gráfban minden út és kör szigorúan váltogatja az $A$ és $B$ osztályokat. Köröknél egy rögzített $a_1 \in A$ csúccsal indítva kiküszöböljük az $n$-szeres forgatási többszörözést, a két körüljárási irány miatt pedig $2$-vel osztunk: $\frac{(n-1)!\,n!}{2}$. Utaknál az egyik végpont $A$-ban, a másik $B$-ben van, így az $A$-ból $B$-be irányított utak száma $(n!)^2$, és minden irányítatlan út pontosan egyszer indul $A$-ból.
:::

---

## 100. feladat

Az $F$ fának 17 csúcsa van, és minden csúcsának fokszáma 1 vagy 4. Határozd meg, legalább hány élt kell $F$-be behúzni ahhoz, hogy a keletkező egyszerű gráfnak legyen zárt Euler-vonala!

**Megoldás.**

Legyen a fa csúcsszáma $n = 17$. Egy $n$ csúcsú fa éleinek száma $e = n - 1 = 16$.
A fokszámösszeg a kézfogási lemma szerint:
$$\sum_{v \in V} d_F(v) = 2e = 32.$$
Jelölje $k$ a 4-edfokú csúcsok, $\ell$ pedig az 1-edfokú csúcsok (levelek) számát:
$$k + \ell = 17,$$
$$4k + \ell = 32.$$
A második egyenletből kivonva az elsőt: $3k = 15 \implies k = 5$, és így $\ell = 17 - 5 = 12$.
Tehát a fának **5 darab páros (4-edfokú)** és **12 darab páratlan (1-edfokú)** csúcsa van.

Olyan új $E'$ élhalmazt akarunk behúzni, hogy a keletkező $G = (V, E \cup E')$ egyszerű gráfban minden csúcs foka páros legyen (hiszen $G$ összefüggő, mivel tartalmazza az $F$ fát).
Jelölje $d_{E'}(v)$ a behúzott élek számát a $v$ csúcsnál:
- Ha $v$ 4-edfokú volt $F$-ben, akkor $d_G(v) = 4 + d_{E'}(v)$ párosságához $d_{E'}(v)$-nek **párosnak** kell lennie ($\ge 0$).
- Ha $v$ 1-edfokú volt $F$-ben, akkor $d_G(v) = 1 + d_{E'}(v)$ párosságához $d_{E'}(v)$-nek **páratlannak** kell lennie ($\ge 1$).

A behúzott élek fokszámösszege a 12 levélre:
$$\sum_{u \text{ levél}} d_{E'}(u) \ge 12 \times 1 = 12.$$
Mivel a behúzott élek fokszámösszege $2|E'|$:
$$2|E'| = \sum_{v \in V} d_{E'}(v) \ge \sum_{u \text{ levél}} d_{E'}(u) \ge 12 \implies |E'| \ge 6.$$
Tehát legalább **6 élt** be kell húzni.

Megmutatjuk, hogy 6 él behúzása elegendő:
Ha a 12 levelet párokba állítjuk, és behúzunk közéjük 6 független élt (egy teljes párosítást a leveleken):
- Ekkor minden levél foka $1 + 1 = 2$ (páros) lesz.
- Az 5 belső csúcs foka változatlanul 4 (páros) marad.
- A keletkező gráf egyszerű marad, mert két levél semmiképp sem volt szomszédos az $F$ fában (ha két levél szomszédos lenne egy fában, akkor a fának csak 2 csúcsa lenne, de itt $n = 17$).
Így a keletkező egyszerű gráf minden csúcsa páros fokú és összefüggő, tehát van benne zárt Euler-vonal.
A minimális élszám tehát **6**.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  hub/.style={circle, draw=black, fill=blue!15, inner sep=2pt, font=\scriptsize},
  leaf/.style={circle, draw=black, fill=white, inner sep=1.6pt}
]
  \node[hub] (v1) at (0, 0) {$4$};
  \node[hub] (v2) at (1.5, 0) {$4$};
  \node[hub] (v3) at (3.0, 0) {$4$};
  \node[hub] (v4) at (4.5, 0) {$4$};
  \node[hub] (v5) at (6.0, 0) {$4$};
  \draw[thick] (v1) -- (v2) -- (v3) -- (v4) -- (v5);

  % 12 level
  \node[leaf] (l1) at (-0.9, 0.7) {};
  \node[leaf] (l2) at (-0.9, -0.7) {};
  \node[leaf] (l3) at (0, 1.0) {};
  \node[leaf] (l4) at (1.5, 1.0) {};
  \node[leaf] (l5) at (1.5, -1.0) {};
  \node[leaf] (l6) at (3.0, 1.0) {};
  \node[leaf] (l7) at (3.0, -1.0) {};
  \node[leaf] (l8) at (4.5, 1.0) {};
  \node[leaf] (l9) at (4.5, -1.0) {};
  \node[leaf] (l10) at (6.0, 1.0) {};
  \node[leaf] (l11) at (6.9, 0.7) {};
  \node[leaf] (l12) at (6.9, -0.7) {};

  \draw[thick] (v1) -- (l1); \draw[thick] (v1) -- (l2); \draw[thick] (v1) -- (l3);
  \draw[thick] (v2) -- (l4); \draw[thick] (v2) -- (l5);
  \draw[thick] (v3) -- (l6); \draw[thick] (v3) -- (l7);
  \draw[thick] (v4) -- (l8); \draw[thick] (v4) -- (l9);
  \draw[thick] (v5) -- (l10); \draw[thick] (v5) -- (l11); \draw[thick] (v5) -- (l12);

  % 6 uj el a levelek kozott
  \draw[very thick, red!80!black, dashed] (l1) -- (l2);
  \draw[very thick, red!80!black, dashed] (l3) -- (l4);
  \draw[very thick, red!80!black, dashed] (l6) -- (l8);
  \draw[very thick, red!80!black, dashed] (l5) -- (l7);
  \draw[very thick, red!80!black, dashed] (l9) to[bend right=18] (l12);
  \draw[very thick, red!80!black, dashed] (l10) -- (l11);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — páratlan fokú csúcsok párosítása.** Egy összefüggő gráfban, amelyben $2m$ páratlan fokú csúcs van, egyetlen új él behúzása legfeljebb $2$ páratlan fokú csúcs paritását javítja meg, így legalább $m$ új élre van szükség a zárt Euler-vonalhoz. Fában ($n \ge 3$) a levelek között egyetlen él sem fut eredetileg (különben $K_2$ komponens volna), így a $2m$ levelet bármilyen $m$ darab diszjunkt éllel párba állítva egyszerű Euler-gráfot kapunk.
:::

---

## 101. feladat

Bizonyítsd be, hogy ha egy $n \ge 3$ csúcsú egyszerű $G$ gráf kielégíti az Ore-tétel feltételét, vagyis bármely két nem szomszédos csúcsának fokszámösszege legalább $n$, akkor

a) bármely két csúcsának távolsága legfeljebb kettő;

b) a csúcsok legalább felének fokszáma legalább $n/2$.

**Megoldás.**

**a)** Legyen $u, v \in V$ két tetszőleges különböző csúcs.
- Ha $u$ és $v$ szomszédosak, akkor köztük a távolság 1, ami $\le 2$.
- Ha $u$ és $v$ nem szomszédosak:
  Az Ore-feltétel szerint $d(u) + d(v) \ge n$.
  Mind $u$, mind $v$ szomszédai a maradék $V \setminus \{u, v\}$ halmazban találhatók, amelynek mérete $|V \setminus \{u, v\}| = n - 2$.
  A skatulyaelv (vagy a szita-formula) szerint a közös szomszédaik száma:
  $$|N(u) \cap N(v)| = |N(u)| + |N(v)| - |N(u) \cup N(v)| \ge n - (n - 2) = 2 \ge 1.$$
  Mivel van közös szomszédjuk (sőt legalább kettő is), jelöljön egyet $w \in N(u) \cap N(v)$.
  Ekkor $u - w - v$ egy 2 hosszú út $u$ és $v$ között, tehát $\text{dist}(u, v) \le 2$. $\blacksquare$

**b)** Legyen $S = \{v \in V : d(v) < n/2\}$ a kis fokszámú csúcsok halmaza, és legyen $k = |S|$.
Azt kell belátnunk, hogy a csúcsok legalább fele legalább $n/2$ fokú, azaz $k \le n/2$.

Tegyük fel indirekt, hogy $k > n/2$.
1. Először belátjuk, hogy **$S$-ben bármely két csúcs szomszédos**:
   Ha létezne két nem szomszédos $u, v \in S$ csúcs, akkor az Ore-tétel szerint $d(u) + d(v) \ge n$ lenne.
   Azonban a definíció szerint $d(u) < n/2$ és $d(v) < n/2$, amiből
   $$d(u) + d(v) < \frac{n}{2} + \frac{n}{2} = n,$$
   ami ellentmondás!
   Tehát az $S$ halmaz feszített részgráfja teljes gráf: $G[S] \cong K_k$.
2. Mivel $S$ egy $k$ méretű teljes gráf, minden $v \in S$ csúcsnak már $S$-en belül van legalább $k - 1$ szomszédja, így:
   $$d(v) \ge k - 1.$$
3. Vizsgáljuk meg a $k > n/2$ feltételt:
   - Ha $n$ páros ($n = 2m$): $k > m \implies k \ge m + 1$, amiből $d(v) \ge k - 1 \ge m = n/2$, ami ellentmond annak, hogy $v \in S$ (hiszen $d(v) < n/2$).
   - Ha $n$ páratlan ($n = 2m + 1$): $n/2 = m + 0.5$. $k > n/2 \implies k \ge m + 1$.
     - Ha $k \ge m + 2$, akkor $d(v) \ge k - 1 \ge m + 1 > n/2$, ami ellentmondás.
     - Ha $k = m + 1$: ekkor $k - 1 = m$. Mivel $v \in S$, $d(v) < m + 0.5$, azaz $d(v) \le m$. Mivel $d(v) \ge k - 1 = m$, ebből következik, hogy **minden $v \in S$ csúcsra $d(v) = m$**.
       Ez azt jelenti, hogy az $S$-beli csúcsoknak **egyáltalán nincs élük $S$-en kívülre** (csak az $S$-beli $k-1=m$ másik csúcshoz kapcsolódnak).
       Ekkor $S$ a gráf egy izolált komponense.
       A gráf többi csúcsának halmaza $V \setminus S$, amelynek mérete $n - k = (2m + 1) - (m + 1) = m \ge 1$ (mivel $n \ge 3 \implies m \ge 1$).
       Válasszunk egy $u \in S$ és egy $w \in V \setminus S$ csúcsot! Mivel nincsenek élek $S$ és $V \setminus S$ között, $u$ és $w$ nem szomszédosak.
       Az Ore-feltétel szerint:
       $$d(u) + d(w) \ge n = 2m + 1.$$
       Mivel $d(u) = m$, ebből $d(w) \ge (2m + 1) - m = m + 1$ következne.
       Azonban $w$-nek sincs éle $S$ felé, így $w$ csak a $V \setminus S$ halmaz többi csúcsához kapcsolódhat, amiből legfeljebb $|V \setminus S| - 1 = m - 1$ darab van!
       Így $d(w) \le m - 1 < m + 1$, ami ellentmondás!

Minden esetben ellentmondásra jutottunk, tehát feltevésünk hamis volt: $k \le n/2$.
Így legalább $n - k \ge n/2$ csúcs fokszáma legalább $n/2$. $\blacksquare$

::: elmelet
**Elméleti háttér — az Ore-feltétel szerkezeti következményei.** Az Ore-feltétel ($d(u) + d(v) \ge n$ minden nem szomszédos párra) két erős tulajdonságot kényszerít ki: (1) bármely két nem szomszédos csúcsnak a maradék $n - 2$ csúcs között a skatulyaelv szerint legalább $n - (n - 2) = 2$ közös szomszédja van (tehát az átmérő $\le 2$); (2) az $< n/2$ fokú csúcsok halmaza szükségképpen klikket alkot (különben két nem szomszédos elemének fokszámösszege $< n$ volna), ezért nem lehet túl nagy.
:::

---

## 102. feladat

Legyen $G$ csúcshalmaza $\{1, 2, \dots, 100\}$. Van-e $G$-ben Hamilton-út, ha két *különböző* $i, j$ csúcsot pontosan az alábbi feltétel teljesülésekor kötünk össze?

a) $0 < |i - j| \le 2$;

b) $|i - j| = 2 \text{ vagy } 3$;

c) $i \mid j \text{ vagy } j \mid i$;

d) $|i - j| > 23$.

**Megoldás.**

**a)** **Van Hamilton-út.**
A feltétel megengedi az 1 különbségű szomszédokat is, így az
$$1 - 2 - 3 - \dots - 100$$
sorozat minden szomszédos elemére $|(i+1) - i| = 1 \le 2$, ami egy triviális Hamilton-út. (Sőt a páros és páratlan számokon oda-vissza lépkedve Hamilton-kör is készíthető).

**b)** **Van Hamilton-út.**
Konstruálhatunk explicit Hamilton-utat. Osszuk a csúcsokat 20 darab 5 elemű blokkra: $\{5k+1, \dots, 5k+5\}$, $k = 0, 1, \dots, 19$. A $k$-adik blokkot a következő sorrendben járjuk be:
$$5k+3 \xrightarrow{-2} 5k+1 \xrightarrow{+3} 5k+4 \xrightarrow{-2} 5k+2 \xrightarrow{+3} 5k+5.$$
A blokk utolsó csúcsából ($5k+5$) a következő blokk első csúcsába ($5k+8$) $+3$-mal lépünk át. Így a teljes út:
$$3, 1, 4, 2, 5, 8, 6, 9, 7, 10, 13, 11, \dots, 98, 96, 99, 97, 100.$$
Minden lépés $2$ vagy $3$ hosszú, és mind a 100 csúcsot pontosan egyszer érintjük. Tehát létezik Hamilton-út.

**c)** **Nincs Hamilton-út.**
Tekintsük az 50-nél nagyobb prímszámokat $\{1, 2, \dots, 100\}$-ban:
$$53, 59, 61, 67, 71, 73, 79, 83, 89, 97.$$
Összesen 10 ilyen prím van.
Egy tetszőleges $p > 50$ prím osztói csak az 1 és a $p$. Többszörösei a halmazban: $1 \cdot p = p$ és $2p > 100$, tehát a halmazban nincs nála nagyobb többszöröse.
Ez azt jelenti, hogy **bármely $p > 50$ prímnek az egész gráfban egyetlen szomszédja van: az 1-es szám**!
A gráfban tehát legalább 10 darab olyan 1-fokú (levél) csúcs van, amelyek mind kizárólag az 1-es csúcshoz csatlakoznak.
Egy egyszerű útban egyetlen csúcsnak legfeljebb 2 szomszédja lehet. Az 1-es csúcson keresztül legfeljebb 2 levél látogatható meg (az egyik lehet az út kezdőpontja, a másik a végpontja).
A maradék legalább 8 levél-prímet egyetlen egyszerű út sem tudja meglátogatni!
(Formálisan a csúcstörlős feltétellel: $S = \{1\}$ elhagyásával a 10 darab prím mind izolált komponenssé válik, így $c(G - \{1\}) \ge 10 > |\{1\}| + 1 = 2$).
Tehát a gráfban **nem létezik Hamilton-út**.

**d)** **Van Hamilton-út.**
A csúcsok száma $n = 100$. Két csúcs pontosan akkor van összekötve, ha $|i - j| \ge 24$.
Bármely $i \in \{1, \dots, 100\}$ esetén azok a $j \ne i$ csúcsok, amelyek *nincsenek* összekötve $i$-vel, kielégítik a $|i - j| \le 23$ egyenlőtlenséget.
Legfeljebb 23 darab nála kisebb és legfeljebb 23 darab nála nagyobb szám lehet, így a nem-szomszédok száma legfeljebb $23 + 23 = 46$.
Ezért minden $i$ csúcs foka:
$$d(i) \ge (100 - 1) - 46 = 53.$$
Mivel $n = 100$ és minden csúcsra:
$$d(i) \ge 53 \ge 50 = \frac{n}{2},$$
a **Dirac-tétel** szerint a gráfban nemcsak Hamilton-út, hanem **Hamilton-kör is van**!

::: elmelet
**Elméleti háttér — a Hamilton-út vizsgálatának eszköztára számelméleti gráfokon.** A négy részfeladat a négy fő módszert szemlélteti: **a)** közvetlen természetes sorrend; **b)** periodikus blokkok ($5$-ös csoportok) belsejének lokális bejárása és összefűzése; **c)** elsőfokú csúcsok (az $> n/2$ prímek mind csak az $1$-gyel szomszédosak!) keresése, amiből egy egyszerű úton legfeljebb kettő szerepelhet; **d)** minimális fokszám becslése a nem-szomszédok leszámlálásával, majd a Dirac-tétel alkalmazása.
:::

---

## 103. feladat (házi feladat)

$G$ egy százcsúcsú egyszerű összefüggő $2k$-reguláris gráf, vagyis minden csúcsának foka $2k$. Bizonyítsd be, hogy $G$ néhány élét ki lehet színezni pirosra úgy, hogy minden csúcsra pontosan $k$ piros él illeszkedjen!

**Megoldás.**

Mivel $G$ összefüggő és minden csúcsának foka $2k$ (páros szám), Euler tétele értelmében a gráfban létezik egy $W$ **zárt Euler-vonal**:
$$v_0, e_1, v_1, e_2, v_2, \dots, e_m, v_0,$$
ahol $m$ a gráf összes éleinek száma:
$$m = \frac{100 \cdot 2k}{2} = 100k.$$
Mivel 100 páros, az élek $m = 100k$ száma **páros szám**.

Színezzük ki az éleket a zárt Euler-vonal mentén haladva felváltva pirosra és kékre:
- $e_1$ piros,
- $e_2$ kék,
- $e_3$ piros,
- és így tovább, általában $e_{2i-1}$ piros, $e_{2i}$ kék minden $i = 1, \dots, 50k$ esetén.
Mivel $m$ páros, az utolsó $e_m$ él kék lesz, így a zárt vonalon a paritás nem törik meg ($e_m$ kék, a rákövetkező $e_1$ piros).

Vizsgáljuk meg a csúcsokra illeszkedő élek színeit:
- A zárt Euler-vonal minden $v$ csúcsot pontosan $k$-szor látogat meg (mivel minden látogatáskor 2 illeszkedő élet használ el, és a fokszám $2k$).
- Bármelyik látogatás során a vonal egy belépő élen ($e_t$) érkezik $v$-be, és egy kilépő élen ($e_{t+1}$) távozik.
- Mivel a színek szigorúan alternálnak a vonal mentén, az $\{e_t, e_{t+1}\}$ élpár közül az egyik szükségképpen **piros**, a másik pedig **kék**.
- (A kezdő $v_0$ csúcsnál a befejező él $e_m$ kék, a kezdő él $e_1$ piros, így ott is 1 piros és 1 kék él keletkezik).

Mivel minden csúcsot pontosan $k$-szor látogatunk meg, és minden látogatás pontosan 1 piros és 1 kék élet ad a csúcsnak, a bejárás végén minden csúcsra **pontosan $k$ darab piros él** és $k$ darab kék él fog illeszkedni. $\blacksquare$

::: elmelet
**Elméleti háttér — páros csúcsszámú $2k$-reguláris gráf felezése Euler-körrel.** Minden összefüggő, páros fokszámú és **páros élszámú** gráf élhalmaza két olyan részre osztható, amelyekben minden csúcs foka az eredeti fok fele: elég egy zárt Euler-vonal mentén felváltva két színnel színezni az éleket. (Páratlan élszámnál a kezdőpontban két azonos színű él találkozna — például a $K_3$ háromszög élei nem felezhetők.)
:::

---

## 104. feladat (házi feladat)

Egy sakktáblát szeretnénk bejárni lóugrásban úgy, hogy minden mezőre pontosan egyszer lépjünk. Lehetséges-e ez, ha a tábla a) $4 \times 4$-es; b) $5 \times 5$-ös; c) $3 \times 5$-ös? És ha zárt bejárást szeretnénk, vagyis az utolsó mezőről egy lóugrással vissza is akarunk érkezni az elsőre?

**Megoldás.**

A sakktábla mezőit a szokásos módon színezzük fekete és fehér színekre.
Mivel a huszár minden lépéssel megváltoztatja a mező színét (fehérről feketére vagy feketéről fehérre lép), a **huszárgráf páros gráf**.
- Zárt bejárás (Hamilton-kör) csak páros számú mező esetén létezhet, és szükséges hozzá, hogy a fekete és fehér mezők száma megegyezzen.
- Nyílt bejárás (Hamilton-út) esetén a két színosztály mezőszámának különbsége legfeljebb 1 lehet.

**a) $4 \times 4$-es tábla (16 mező):**
- **Zárt bejárás (Hamilton-kör):** **Nem lehetséges.**
- **Nyílt bejárás (Hamilton-út):** **Nem lehetséges.**

*Bizonyítás csúcstörléssel:*
Tekintsük a 4 belső mezőt: $S = \{(2,2), (2,3), (3,2), (3,3)\}$ ($|S| = 4$).
A 4 sarokmező ($(1,1), (1,4), (4,1), (4,4)$) mindegyikéből egy huszár kizárólag a 4 belső mező valamelyikére tud lépni!
Például az $(1,1)$ szomszédai a táblán csak a $(2,3)$ és a $(3,2)$.
Ha töröljük az $S$ halmaz 4 csúcsát:
- a 4 sarokmező mindegyike izolált ponttá válik (4 komponens);
- a maradék 8 peremmező két diszjunkt 4 hosszú kört alkot: $(1,2) - (3,1) - (4,3) - (2,4) - (1,2)$ és $(1,3) - (2,1) - (4,2) - (3,4) - (1,3)$, ami további 2 komponenst jelent.
Így $G - S$ komponenseinek száma:
$$c(G - S) = 4 + 2 = 6.$$
A Hamilton-út létezésének szükséges feltétele szerint $c(G - S) \le |S| + 1$ kellene, de:
$$6 > 4 + 1 = 5.$$
Ezért a $4 \times 4$-es táblán **sem nyílt, sem zárt bejárás nem lehetséges**.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.0]
  % 4x4 sakktabla racs
  \draw[step=1cm, gray!60, very thin] (0, 0) grid (4, 4);

  % Sarkok (izolaltak S torlese utan): sarga
  \foreach \x/\y in {0/0, 0/3, 3/0, 3/3} {
    \fill[yellow!25] (\x, \y) rectangle ++(1, 1);
  }
  % S belso mezok (torolt csucsok): piros
  \foreach \x/\y in {1/1, 1/2, 2/1, 2/2} {
    \fill[red!20] (\x, \y) rectangle ++(1, 1);
    \node[red!80!black, font=\bfseries] at (\x+0.5, \y+0.5) {$S$};
  }

  % Csucspontok
  \node[circle, draw=black, fill=yellow!60, inner sep=1.8pt] (c11) at (0.5, 3.5) {};
  \node[circle, draw=black, fill=yellow!60, inner sep=1.8pt] (c14) at (3.5, 3.5) {};
  \node[circle, draw=black, fill=yellow!60, inner sep=1.8pt] (c41) at (0.5, 0.5) {};
  \node[circle, draw=black, fill=yellow!60, inner sep=1.8pt] (c44) at (3.5, 0.5) {};

  % 1. ciklus mezopontjai (kek)
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (c12) at (1.5, 3.5) {};
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (c31) at (0.5, 1.5) {};
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (c43) at (2.5, 0.5) {};
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (c24) at (3.5, 2.5) {};
  \draw[very thick, blue!80!black] (c12) -- (c31) -- (c43) -- (c24) -- (c12);

  % 2. ciklus mezopontjai (zold)
  \node[circle, draw=green!60!black, fill=green!30, inner sep=1.8pt] (c13) at (2.5, 3.5) {};
  \node[circle, draw=green!60!black, fill=green!30, inner sep=1.8pt] (c21) at (0.5, 2.5) {};
  \node[circle, draw=green!60!black, fill=green!30, inner sep=1.8pt] (c42) at (1.5, 0.5) {};
  \node[circle, draw=green!60!black, fill=green!30, inner sep=1.8pt] (c34) at (3.5, 1.5) {};
  \draw[very thick, green!60!black] (c13) -- (c21) -- (c42) -- (c34) -- (c13);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**b) $5 \times 5$-ös tábla (25 mező):**
- **Zárt bejárás:** **Nem lehetséges**, mert a mezők száma (25) páratlan, így páros gráfban nem tartalmazhat Hamilton-kört.
- **Nyílt bejárás:** **Lehetséges.**
  Explicit bejárási sorrend a mezők sorszámozásával ($1$-től $25$-ig):

$$\begin{array}{|c|c|c|c|c|}
\hline
1 & 12 & 25 & 18 & 3 \\ \hline
22 & 17 & 2 & 13 & 24 \\ \hline
11 & 8 & 23 & 4 & 19 \\ \hline
16 & 21 & 6 & 9 & 14 \\ \hline
7 & 10 & 15 & 20 & 5 \\ \hline
\end{array}$$

Könnyen ellenőrizhető, hogy minden $k \to k+1$ lépés szabályos huszárlépés, és a tábla minden mezője pontosan egyszer szerepel.

**c) $3 \times 5$-ös tábla (15 mező):**
- **Zárt bejárás:** **Nem lehetséges**, mert a mezők száma (15) páratlan.
- **Nyílt bejárás:** **Nem lehetséges.**

*Bizonyítás csúcstörléssel:*
Színezzük a mezőket sakktáblaszerűen úgy, hogy a sarkok feketék legyenek. Ekkor 8 fekete és 7 fehér mező van.
A 4 sarokmező ($(1,1), (1,5), (3,1), (3,5)$) mindegyike fekete.
A sarkok szomszédai mind fehérek:
- $(1,1)$ szomszédai: $(2,3)$ és $(3,2)$;
- $(1,5)$ szomszédai: $(2,3)$ és $(3,4)$;
- $(3,1)$ szomszédai: $(2,3)$ és $(1,2)$;
- $(3,5)$ szomszédai: $(2,3)$ és $(1,4)$.
Válasszuk ki az alábbi 5 fehér mezőből álló halmazt:
$$S = \{(1,2), (1,4), (2,3), (3,2), (3,4)\} \qquad (|S| = 5).$$
Ha ezt az 5 csúcsot töröljük a gráfból, a 4 fekete sarokmező mindegyike izolált ponttá válik; a $(2,2)$ és $(2,4)$ mezők szomszédai ($(1,4), (3,4)$, illetve $(1,2), (3,2)$) mind $S$-ben vannak, így ezek is izoláltak lesznek; végül a megmaradó $(1,3), (2,1), (3,3), (2,5)$ mezők egy 4 hosszú kört alkotnak. Összesen tehát $c(G - S) = 4 + 2 + 1 = 7$ komponens keletkezik.
A Hamilton-útra vonatkozó feltétel szerint $c(G - S) \le |S| + 1$ kellene, de:
$$7 > 5 + 1 = 6.$$
Ezért a $3 \times 5$-ös táblán **sem nyílt, sem zárt bejárás nem lehetséges**.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.0]
  % 3x5 sakktabla racs (5 oszlop: x=0..5, 3 sor: y=0..3)
  \draw[step=1cm, gray!60, very thin] (0, 0) grid (5, 3);

  % 4 sarok es 2 belso izolalt mezo: sarga
  \foreach \x/\y in {0/0, 0/2, 4/0, 4/2, 1/1, 3/1} {
    \fill[yellow!25] (\x, \y) rectangle ++(1, 1);
  }
  % S: 5 torolt feher mezo: piros
  \foreach \x/\y in {1/2, 3/2, 2/1, 1/0, 3/0} {
    \fill[red!20] (\x, \y) rectangle ++(1, 1);
    \node[red!80!black, font=\bfseries] at (\x+0.5, \y+0.5) {$S$};
  }

  % 6 izolalt csucspont
  \foreach \x/\y in {0.5/2.5, 4.5/2.5, 0.5/0.5, 4.5/0.5, 1.5/1.5, 3.5/1.5} {
    \node[circle, draw=black, fill=yellow!60, inner sep=1.8pt] at (\x, \y) {};
  }

  % 4-es ciklus (kek): (1,3)-(2,1)-(3,3)-(2,5)
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (m13) at (2.5, 2.5) {};
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (m21) at (0.5, 1.5) {};
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (m33) at (2.5, 0.5) {};
  \node[circle, draw=blue!80!black, fill=blue!30, inner sep=1.8pt] (m25) at (4.5, 1.5) {};
  \draw[very thick, blue!80!black] (m13) -- (m21) -- (m33) -- (m25) -- (m13);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — huszárgráfok: sakktábla-paritás és sarokmezők.** A huszár minden lépésben színt vált, így a huszárgráf páros: páratlan mezőszámú ($m \cdot n$ páratlan) táblán sosem létezik zárt huszárkör. A nyílt bejárás kizárásához a kis fokszámú sarokmezők szomszédait érdemes a törlendő $S$ halmazba választani, mert így a sarkok azonnal izolált komponensekké válnak.
:::

---

## 105. feladat (házi feladat)

Legyen $n \ge 1$. A $G$ gráf $2^n$ csúcsa egy $n$ elemű halmaz részhalmazainak felel meg. Két *különböző* csúcs között akkor megy irányítatlan él, ha a megfelelő részhalmazok közül az egyik tartalmazza a másikat.

a) Hány éle van $G$-nek?

b) Van-e benne nyílt vagy zárt Euler-vonal?

c) És Hamilton-kör?

**Megoldás.**

**a)** A gráf élei a rendezetlen $\{X, Y\}$ részhalmazpároknak felelnek meg, ahol $X \subsetneq Y$ vagy $Y \subsetneq X$.
Minden él pontosan egy olyan $(X, Y)$ rendezett párt határoz meg, amelyre $X \subsetneq Y$.
Számoljuk meg az összes olyan $(X, Y)$ párt, amelyre $X \subseteq Y$:
Az alaphalmaz minden egyes $i \in \{1, \dots, n\}$ elemére pontosan 3 lehetőség van:
1. $i \notin Y$ (és így $i \notin X$ sem),
2. $i \in Y$, de $i \notin X$,
3. $i \in X$ és $i \in Y$.
Ezért összesen $3^n$ darab olyan $(X, Y)$ pár van, ahol $X \subseteq Y$.
Ezek közül pontosan $2^n$ esetben egyezik meg a két halmaz ($X = Y$).
Így a szigorú tartalmazást ($X \subsetneq Y$) kielégítő párok száma:
$$\text{Élek száma} = 3^n - 2^n.$$

*(Ellenőrzés: $n=1$-re $3^1 - 2^1 = 1$; $n=3$-ra $3^3 - 2^3 = 27 - 8 = 19$, összhangban a 89. feladattal).*

**b)** Számítsuk ki egy tetszőleges $k$-elemű $X$ csúcs fokszámát ($0 \le k \le n$):
- $X$ valódi részhalmazainak száma: $2^k - 1$.
- $X$-et valódi részként tartalmazó bővebb halmazok száma: $2^{n-k} - 1$.
Ezért a fokszám:
$$d(X) = (2^k - 1) + (2^{n-k} - 1) = 2^k + 2^{n-k} - 2.$$

Vizsgáljuk meg $d(X)$ paritását:
- Ha $k = 0$ ($X = \emptyset$): $d(\emptyset) = 2^0 + 2^n - 2 = 2^n - 1$, ami **páratlan** minden $n \ge 1$ esetén.
- Ha $k = n$ ($X$ a teljes halmaz): $d(V) = 2^n + 2^0 - 2 = 2^n - 1$, ami szintén **páratlan** minden $n \ge 1$ esetén.
- Ha $1 \le k \le n - 1$: ekkor mind $k \ge 1$, mind $n - k \ge 1$, így $2^k$ és $2^{n-k}$ is páros számok. Ekkor $d(X) = 2^k + 2^{n-k} - 2$ két páros szám összege mínusz 2, ami **páros**!

Ez azt jelenti, hogy:
- **Minden $n \ge 1$ esetén pontosan két csúcs foka páratlan** (az üres halmaz és a teljes halmaz), az összes többi $2^n - 2$ csúcs foka páros.
- A gráf összefüggő, mivel minden csúcs össze van kötve az üres halmazzal.
Ezért:
- **Zárt Euler-vonal sosem létezik** (mindig van páratlan fokú csúcs).
- **Nyílt Euler-vonal minden $n \ge 1$ esetén létezik** (amely az $\emptyset$ és a teljes halmaz között fut).

**c)**
- **$n = 1$ esetén:** A gráfnak 2 csúcsa van ($\emptyset$ és $\{1\}$). Egy egyszerű körhöz legalább 3 csúcs szükséges, így $n = 1$-re **nincs Hamilton-kör**.
- **$n \ge 2$ esetén:** **Mindig van Hamilton-kör.**
  *Bizonyítás:* A hiperkockagráf ($Q_n$) csúcsai szintén a részhalmazok, és két halmaz akkor szomszédos, ha szimmetrikus differenciájuk 1 elemű (azaz az egyik úgy keletkezik a másikból, hogy hozzáadunk vagy elhagyunk egyetlen elemet).
  Mivel ha $|Y \setminus X| = 1$ és $X \subset Y$, akkor az egyik tartalmazza a másikat, a $Q_n$ hiperkocka minden éle a mi $G$ gráfunknak is éle (azaz $Q_n \subseteq G$).
  Ismert tétel, hogy a $Q_n$ hiperkockában minden $n \ge 2$ esetén létezik Hamilton-kör (ezt adja meg a bináris Gray-kód).
  Mivel $Q_n$ részgráfja $G$-nek, a $Q_n$-beli Hamilton-kör a $G$ gráfban is Hamilton-kör!
  *(Például $n=2$-re: $\emptyset - \{1\} - \{1, 2\} - \{2\} - \emptyset$; $n=3$-ra: $\emptyset - \{1\} - \{1, 2\} - \{2\} - \{2, 3\} - \{3\} - \{1, 3\} - \{1, 2, 3\} - \emptyset$).*

::: elmelet
**Elméleti háttér — részhalmaz-tartalmazási gráf és a Gray-kód.** Az $X \subsetneq Y$ párok száma a $\{1, 2, 3\}^n$ háromállapotú karakterisztikus vektorokból ($3^n - 2^n$) azonnal adódik. A Hamilton-kör létezését pedig a $Q_n$ hiperkockagráf részgráfként való megtalálása (az $1$ elemszámkülönbségű szomszédos részhalmazok élei, amelyek mentén a bináris Gray-kód végighalad) adja meg minden $n \ge 2$-re.
:::

# Kombinatorika 1 – 7. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

**Kuratowski tétele.** Egy véges gráf pontosan akkor nem síkbarajzolható, ha valamelyik részgráfja a $K_5$ vagy a $K_{3,3}$ *soros bővítése (felosztása)*. Soros bővítéskor minden élbe tetszőleges számú (akár nulla) új, másodfokú csúcsot hozunk létre.

**Euler-féle poliédertétel.** Ha egy összefüggő síkgráfnak $n$ csúcsa, $e$ éle és $t$ tartománya van (a külsőt is beleszámítva), akkor $n - e + t = 2$.

**Élszámbecslés.** Legyen $G$ egy $n \ge 3$ csúcsú, $e$ élű *egyszerű* síkgráf. Ekkor $e \le 3n - 6$.

*Bizonyítás.* Az egyszerűség feltevése szerint $G$-ben nincs hurokél, és bármely két különböző csúcsot legfeljebb egy él köt össze. Egy élt **hídnak** nevezünk, ha törlése növeli a gráf összefüggő komponenseinek számát. Egy él pontosan akkor híd, ha egyetlen körön sem fekszik. Tegyük fel először, hogy $G$ összefüggő. Járjuk körbe mind a $t$ tartomány határát, a külsőét is. Minden él mindkét oldalát pontosan egyszer járjuk be. Ha az él híd, akkor ugyanannak a tartománynak a határán járjuk be oda és vissza. A határhosszak összege tehát $2e$.

Minden tartomány határhossza legalább $3$; valóban, az $1$ hosszú határhoz hurokél, a két különböző élből álló $2$ hosszú határhoz párhuzamos élek kellenének, ezeket az egyszerűség kizárja. Ha a teljes határ egyetlen él oda-vissza bejárásából állna, mindkét végpontja elsőfokú volna (különben ott másik élen folytatódna a bejárás). Az összefüggőség miatt ekkor a gráf $K_2$ volna, holott $n \ge 3$.

A $t$ tartomány határainak hosszát összeadva így $3t \le 2e$. Az Euler-formula szerint $t = e - n + 2$, tehát
$$3(e - n + 2) = 3t \le 2e, \qquad \text{amiből} \qquad e \le 3n - 6.$$
Ha több komponens van, rajzoljuk őket egymás mellé, majd a külső tartományban húzott új élekkel sorban kössük össze őket. Az így kapott összefüggő, egyszerű síkgráfnak is $n$ csúcsa van, és tartalmazza az eredeti gráf összes élét. Ezért az eredeti gráfban is $e \le 3n - 6$.

---

## 106. feladat

Egy térképen az országok összefüggő tartományok. Két ország akkor szomszédos, ha van közös határszakaszuk.
a) Egy nemzetközi konferencián egy asztalnál öt különböző ország egy-egy képviselője ül. Bizonyítsd be, hogy van köztük kettő, akiknek az országa nem szomszédos!
b) Adj meg olyan térképet, amelyen négy ország közül bármely kettő szomszédos!

**Megoldás.**

**a)** Készítsük el a térkép **duális gráfját** a $5$ szóban forgó országra szorítkozva: minden országnak feleltessünk meg egy-egy csúcsot (az ország belsejében egy „fővárost”), és ha két ország szomszédos, kössük össze a két pontot egy, a közös határszakaszon áthaladó úttal (éllel) úgy, hogy az utak csak a két ország belsejében és a választott közös határpontban haladnak, ezért nem keresztezik egymást. (Mivel az országok összefüggőek, ez megtehető.)

Ha mind az $5$ ország páronként szomszédos volna, akkor egy $K_5$ teljes gráfot kaptunk volna síkba rajzolva keresztezés nélkül. Ez azonban lehetetlen, hiszen $K_5$ nem síkbarajzolható (az $5$ csúcsú egyszerű síkgráf élszámkorlátja $3 \cdot 5 - 6 = 9 < 10 = \binom{5}{2}$). Tehát biztosan van két nem szomszédos ország az öt között! $\blacksquare$

**b)** Négy ország lehet páronként szomszédos, mert $K_4$ síkbarajzolható! Például: a középen fekvő háromszög alakú $O_1$ ország három oldala mentén három külső ország ($O_2, O_3, O_4$) találkozik egymással is egy-egy szakaszon.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.0]
  \fill[black!8] (90:0.95) -- (210:0.95) -- (-30:0.95) -- cycle;
  \draw[very thick] (0,0) circle (2.1cm);
  \draw[very thick] (90:0.95) -- (210:0.95) -- (-30:0.95) -- cycle;
  \draw[very thick] (90:0.95) -- (90:2.1);
  \draw[very thick] (210:0.95) -- (210:2.1);
  \draw[very thick] (-30:0.95) -- (-30:2.1);
  \node at (0, 0.1) {\small $O_1$};
  \node at (150:1.45) {\small $O_2$};
  \node at (30:1.45) {\small $O_3$};
  \node at (-90:1.45) {\small $O_4$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — térképek szomszédsági gráfja és a négyes korlát.** Egy síkbeli (vagy gömbfelszíni) térkép összefüggő országainak szomszédsági gráfja mindig síkbarajzolható, ezért nem tartalmazhat $K_5$-öt: nem létezik $5$ egymással páronként közös határszakasszal bíró összefüggő ország (míg egy-egy pontban való találkozást megengedve természetesen végtelen sok ország is összefuthatna egy csúcsban, de az nem közös *határszakasz*).
:::

---

## 107. feladat

Síkbarajzolhatók-e az alábbi gráfok? Nemleges válasz esetén Kuratowski tételével indokolj! Az ábrákon csak a megjelölt pontok csúcsok.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  % a) Haziko K4 alappal
  \begin{scope}[xshift=0cm]
    \node[pt] (T) at (0, 1.95) {};
    \node[pt] (UL) at (-0.65, 1.0) {};
    \node[pt] (UR) at (0.65, 1.0) {};
    \node[pt] (BL) at (-0.65, -0.2) {};
    \node[pt] (BR) at (0.65, -0.2) {};
    \draw (T) -- (UL) -- (UR) -- (T);
    \draw (UL) -- (BL) -- (BR) -- (UR);
    \draw (UL) -- (BR);
    \draw (UR) -- (BL);
    \node at (0, -0.85) {\textbf{a)}};
  \end{scope}

  % b) Hatszog + 3 foatlo (K3,3)
  \begin{scope}[xshift=2.8cm, yshift=0.85cm]
    \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
      \node[pt] (b\i) at (\ang:1.05) {};
    }
    \draw (b1) -- (b2) -- (b3) -- (b4) -- (b5) -- (b6) -- (b1);
    \draw (b1) -- (b4); \draw (b2) -- (b5); \draw (b3) -- (b6);
    \node at (0, -1.70) {\textbf{b)}};
  \end{scope}

  % c) Hatszog + fuggoleges + 2 vizszintes (hasab)
  \begin{scope}[xshift=5.6cm, yshift=0.85cm]
    \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
      \node[pt] (c\i) at (\ang:1.05) {};
    }
    \draw (c1) -- (c2) -- (c3) -- (c4) -- (c5) -- (c6) -- (c1);
    \draw (c1) -- (c4); \draw (c6) -- (c2); \draw (c5) -- (c3);
    \node at (0, -1.70) {\textbf{c)}};
  \end{scope}

  % d) Hetszog C_7^2
  \begin{scope}[xshift=8.5cm, yshift=0.85cm]
    \foreach \i in {0,...,6} {
      \pgfmathsetmacro{\ang}{90 - \i * 360 / 7}
      \node[pt] (d\i) at (\ang:1.05) {};
    }
    \draw (d0) -- (d1) -- (d2) -- (d3) -- (d4) -- (d5) -- (d6) -- (d0);
    \draw (d0) -- (d2) -- (d4) -- (d6) -- (d1) -- (d3) -- (d5) -- (d0);
    \node at (0, -1.70) {\textbf{d)}};
  \end{scope}

  % e) Petersen-graf
  \begin{scope}[xshift=11.5cm, yshift=0.85cm]
    \foreach \i/\ang in {1/90, 2/18, 3/-54, 4/-126, 5/162} {
      \node[pt] (eo\i) at (\ang:1.05) {};
      \node[pt] (ei\i) at (\ang:0.48) {};
    }
    \draw (eo1) -- (eo2) -- (eo3) -- (eo4) -- (eo5) -- (eo1);
    \draw (ei1) -- (ei3) -- (ei5) -- (ei2) -- (ei4) -- (ei1);
    \foreach \i in {1,...,5} {
      \draw (eo\i) -- (ei\i);
    }
    \node at (0, -1.70) {\textbf{e)}};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

- **a) Síkbarajzolható!** A gráfnak $5$ csúcsa ($T$ csúcs, $U_L, U_R, B_L, B_R$) és $8$ éle van. Egyedül a $K_4$ alapot alkotó $\{U_L, U_R, B_L, B_R\}$ négyes két átlója metszi egymást: ha az egyik átlót (pl. $B_L U_R$) kívülről, a háromszögeket megkerülve vezetjük el, teljesen keresztezésmentes rajzot kapunk.
- **b) Nem síkbarajzolható!** A $6$ csúcsot váltakozva színezve ($A = \{1, 3, 5\}$, $B = \{2, 4, 6\}$) mind a hatszög külső élei, mind a három főátló ($1-4$, $2-5$, $3-6$) mindig $A$-beli és $B$-beli csúcsot köt össze, tehát ez a gráf **pontos mása a $K_{3,3}$-nak**, ami Kuratowski tétele szerint nem síkbarajzolható.
- **c) Síkbarajzolható!** A gráf két háromszögből ($\{1, 2, 6\}$ és $\{3, 4, 5\}$) és három összekötő élből ($1-4, 2-3, 6-5$) áll — ez a **háromszög alapú hasáb** élgráfja. Ha a $\{3, 4, 5\}$ háromszöget a $\{1, 2, 6\}$ háromszög belsejébe rajzoljuk, keresztezés nélkül lerajzolható (lásd az alábbi ábrát).
- **d) Nem síkbarajzolható!** Ez a $7$ csúcsú $C_7^2$ gráf: a csúcsok körben $1, 2, 3, 4, 5, 6, 7$, minden csúcs össze van kötve az $1$ és a $2$ távolságra lévő szomszédaival ($n = 7, e = 14$). Ez tartalmazza a **$K_{3,3}$ soros bővítését**: válasszuk ki az $A = \{4, 7, 3\}$ és $B = \{6, 2, 5\}$ csúcshármasokat!
  - A $4$-es csúcs szomszédai $\{2, 3, 5, 6\} \supseteq \{6, 2, 5\} = B$.
  - A $7$-es csúcs szomszédai $\{5, 6, 1, 2\} \supseteq \{6, 2, 5\} = B$.
  - A $3$-as csúcs szomszédai között megvan a $2$ és az $5$, a hiányzó $\{3, 6\}$ él helyén pedig az $1$-es csúcson átmenő **$3 - 1 - 6$** út áll rendelkezésre (mert $1$ szomszédos $3$-mal és $6$-tal is).
  Tehát a gráf tartalmaz egy $K_{3,3}$ felosztást, nem síkbarajzolható! $\blacksquare$
- **e) Nem síkbarajzolható!** Ez a $10$ csúcsú **Petersen-gráf** ($o_1, \dots, o_5$ külső ötszög, $i_1, \dots, i_5$ belső ötágú csillag, küllők $o_k i_k$). Hagyjuk el belőle az $o_1$ csúcsot; a megmaradó $9$ csúcsból álló részgráf a **$K_{3,3}$ soros bővítése**:
  Legyen a két főosztály $A = \{o_3, i_4, i_5\}$ és $B = \{o_4, i_3, i_2\}$! Ellenőrizzük a $9$ elágazás nélküli, belső csúcsban diszjunkt utat $A$ és $B$ között:
  - $o_3 \in A$: közvetlenül kapcsolódik $o_4$-hez és $i_3$-hoz, az $i_2$-höz pedig az $o_3 - o_2 - i_2$ úton jut el (az $o_2$ osztóponton át);
  - $i_4 \in A$: közvetlenül kapcsolódik $o_4$-hez és $i_2$-höz, az $i_3$-hoz az $i_4 - i_1 - i_3$ úton jut el (az $i_1$ osztóponton át);
  - $i_5 \in A$: közvetlenül kapcsolódik $i_3$-hoz és $i_2$-höz, az $o_4$-hez az $i_5 - o_5 - o_4$ úton jut el (az $o_5$ osztóponton át).
  Mivel a három köztes csúcs ($o_2, i_1, o_5$) páronként különböző és diszjunkt $A \cup B$-től, ez valóban egy $K_{3,3}$-felosztás. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.92,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick},
  ptA/.style={circle, draw=red!80!black, fill=red!18, inner sep=1.8pt, thick},
  ptB/.style={circle, draw=blue!80!black, fill=blue!18, inner sep=1.8pt, thick},
  sub/.style={circle, draw=black, fill=black!15, inner sep=1.5pt, thick}
]
  % a) sikrajz
  \begin{scope}[xshift=0cm]
    \node[pt] (T) at (0, 2.0) {};
    \node[pt] (UL) at (-0.8, 1.0) {};
    \node[pt] (UR) at (0.8, 1.0) {};
    \node[pt] (BL) at (-0.8, -0.3) {};
    \node[pt] (BR) at (0.8, -0.3) {};
    \draw (T) -- (UL) -- (UR) -- (T);
    \draw (UL) -- (BL) -- (BR) -- (UR);
    \draw (UL) -- (BR);
    \draw (UR) to[out=25, in=-45, looseness=1.7] (0, -0.95) to[out=135, in=-135, looseness=1.2] (BL);
    \node at (0, -1.55) {\scriptsize \textbf{a)} síkrajza};
  \end{scope}

  % c) sikrajz (haromszog hasab)
  \begin{scope}[xshift=3.4cm, yshift=0.85cm]
    \node[pt] (o1) at (90:1.25) {};
    \node[pt] (o2) at (210:1.25) {};
    \node[pt] (o6) at (-30:1.25) {};
    \node[pt] (i4) at (90:0.52) {};
    \node[pt] (i5) at (210:0.52) {};
    \node[pt] (i3) at (-30:0.52) {};
    \draw (o1) -- (o2) -- (o6) -- (o1);
    \draw (i4) -- (i5) -- (i3) -- (i4);
    \draw (o1) -- (i4); \draw (o2) -- (i5); \draw (o6) -- (i3);
    \node at (0, -1.65) {\scriptsize \textbf{c)} síkrajza (hasáb)};
  \end{scope}

  % d) K3,3 felosztas
  \begin{scope}[xshift=7.0cm, yshift=0.85cm]
    \foreach \idx/\lbl/\st in {0/1/sub, 1/2/ptB, 2/3/ptA, 3/4/ptA, 4/5/ptB, 5/6/ptB, 6/7/ptA} {
      \pgfmathsetmacro{\ang}{90 - \idx * 360 / 7}
      \node[\st, label=\ang:{\tiny \lbl}] (d\lbl) at (\ang:1.1) {};
    }
    \draw[draw=black!20] (d1) -- (d2) -- (d3) -- (d4) -- (d5) -- (d6) -- (d7) -- (d1);
    \draw[draw=black!20] (d1) -- (d3) -- (d5) -- (d7) -- (d2) -- (d4) -- (d6) -- (d1);
    \draw[very thick] (d4) -- (d6); \draw[very thick] (d4) -- (d2); \draw[very thick] (d4) -- (d5);
    \draw[very thick] (d7) -- (d6); \draw[very thick] (d7) -- (d2); \draw[very thick] (d7) -- (d5);
    \draw[very thick] (d3) -- (d2); \draw[very thick] (d3) -- (d5);
    \draw[very thick, dashed] (d3) -- (d1) -- (d6);
    \node at (0, -1.65) {\scriptsize \textbf{d)} $K_{3,3}$-felosztás};
  \end{scope}

  % e) Petersen K3,3 felosztas
  \begin{scope}[xshift=10.6cm, yshift=0.85cm]
    \node[pt, draw=black!30] (po1) at (90:1.15) {};
    \node[sub] (po2) at (18:1.15) {};
    \node[ptA] (po3) at (-54:1.15) {};
    \node[ptB] (po4) at (-126:1.15) {};
    \node[sub] (po5) at (162:1.15) {};
    \node[sub] (pi1) at (90:0.52) {};
    \node[ptB] (pi2) at (18:0.52) {};
    \node[ptB] (pi3) at (-54:0.52) {};
    \node[ptA] (pi4) at (-126:0.52) {};
    \node[ptA] (pi5) at (162:0.52) {};
    \draw[draw=black!20] (po1) -- (po2); \draw[draw=black!20] (po1) -- (po5); \draw[draw=black!20] (po1) -- (pi1);
    \draw[very thick] (po3) -- (po4); \draw[very thick] (po3) -- (pi3);
    \draw[very thick, dashed] (po3) -- (po2) -- (pi2);
    \draw[very thick] (pi4) -- (po4); \draw[very thick] (pi4) -- (pi2);
    \draw[very thick, dashed] (pi4) -- (pi1) -- (pi3);
    \draw[very thick] (pi5) -- (pi3); \draw[very thick] (pi5) -- (pi2);
    \draw[very thick, dashed] (pi5) -- (po5) -- (po4);
    \node at (0, -1.65) {\scriptsize \textbf{e)} Petersen $K_{3,3}$-felosztás};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — a két legkisebb nem síkbarajzolható csíra.** Bár a szimmetrikus rajzokon sok az élkereszteződés (mint az **a)** és a **c)** gráfban), a síkbarajzolhatóság csak *egy* keresztezésmentes rajz létezését követeli. Ha viszont nem síkbarajzolható a gráf (és az $e \le 3n - 6$ korlát nem sértett, mint **d)** $14 \le 15$ és **e)** $15 \le 24$ esetén), akkor Kuratowski tétele alapján $6$ főcsúcsú $K_{3,3}$- vagy $5$ főcsúcsú $K_5$-felosztást kell benne találnunk (a maradék csúcsok legfeljebb kettő fokszámmal, felosztópontként vagy elhagyva szerepelnek).
:::

---

## 108. feladat

Síkbarajzolhatók-e az alábbi gráfok? Ha igen, adj keresztezésmentes rajzot! Ha nem, bizonyítsd be!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.9pt}
]
  % a) 8 csucs, 13 el
  \begin{scope}[xshift=0cm]
    \node[pt] (Lt) at (0, 2.0) {};
    \node[pt] (Mt) at (1.15, 2.0) {};
    \node[pt] (Rt) at (2.3, 2.0) {};
    \node[pt] (Et) at (3.6, 2.0) {};
    \node[pt] (Mm) at (1.15, 0.7) {};
    \node[pt] (Lb) at (0, 0) {};
    \node[pt] (Rb) at (2.3, 0) {};
    \node[pt] (Eb) at (3.6, 0) {};
    \draw (Lt) -- (Mt) -- (Rt);
    \draw (Lb) -- (Rb) -- (Eb);
    \draw (Lt) -- (Lb); \draw (Rt) -- (Rb); \draw (Et) -- (Eb);
    \draw (Lt) -- (Mm); \draw (Lb) -- (Mt); \draw (Mt) -- (Eb);
    \draw (Mm) -- (Rt); \draw (Mm) -- (Et); \draw (Rb) -- (Et);
    \node at (1.8, -0.65) {\textbf{a)}};
  \end{scope}

  % b) Negyzet alapu antihasab (8 csucs, 16 el)
  \begin{scope}[xshift=6.5cm, yshift=0.85cm]
    \node[pt] (o1) at (90:1.3) {};
    \node[pt] (o2) at (18:1.3) {};
    \node[pt] (o3) at (-54:1.3) {};
    \node[pt] (o4) at (-126:1.3) {};
    \node[pt] (o5) at (162:1.3) {};
    \node[pt] (i1) at (-0.52, 0.402) {};
    \node[pt] (i2) at (-0.70, -0.25) {};
    \node[pt] (i3) at (0.58, -0.25) {};
    \draw (o1) -- (o2) -- (o3) -- (o4) -- (o5) -- (o1);
    \draw (o5) -- (i1) -- (o2); \draw (o1) -- (i1) -- (i2);
    \draw (o5) -- (i2) -- (o4); \draw (i2) -- (o3);
    \draw (o1) -- (i3) -- (o2); \draw (o4) -- (i3) -- (o3);
    \node at (0, -1.50) {\textbf{b)}};
  \end{scope}

  % c) 8 csucs, 17 el
  \begin{scope}[xshift=9.2cm]
    \node[pt] (Bl) at (0, 0) {};
    \node[pt] (Bm) at (1.3, 0) {};
    \node[pt] (Br) at (3.1, 0) {};
    \node[pt] (Tr) at (2.6, 2.0) {};
    \node[pt] (Tl) at (0.85, 2.0) {};
    \node[pt] (Lu) at (0, 1.35) {};
    \node[pt] (Ml) at (0.65, 0.70) {};
    \node[pt] (Mr) at (1.55, 0.70) {};
    \draw (Bl) -- (Bm) -- (Br) -- (Tr) -- (Tl) -- (Lu) -- (Bl);
    \draw (Lu) -- (Ml) -- (Bl);
    \draw (Bm) -- (Ml) -- (Mr) -- (Bm);
    \draw (Mr) -- (Br);
    \draw (Tl) -- (Ml) -- (Tr);
    \draw (Tl) -- (Mr) -- (Tr);
    \draw (Tl) -- (Br);
    \node at (1.55, -0.65) {\textbf{c)}};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

Jelöljük a csúcsokat az eredeti ábrák elrendezése szerint.

- **a) Nem síkbarajzolható!**
  Jelöljük a felső sor $4$ csúcsát balról jobbra $T_1, T_2, T_3, T_4$-gyel, az alsó sor $3$ csúcsát $B_1, B_2, B_3$-mal, a középső belső csúcsot pedig $M$-mel. Tekintsük az alábbi két csúcshármast:
  $$X = \{M, B_2, T_2\} \qquad \text{és} \qquad Y = \{T_1, T_3, T_4\}.$$
  A két osztály között mind a $9$ kapcsolat megvan egymástól független, belső csúcsaikban diszjunkt utakon:
  - $M$ közvetlenül össze van kötve $T_1$-gyel, $T_3$-mal és $T_4$-gyel;
  - $B_2$ közvetlenül össze van kötve $T_3$-mal és $T_4$-gyel, $T_1$-hez pedig a $B_2 - B_1 - T_1$ úton kapcsolódik (a $B_1$ felosztóponton át);
  - $T_2$ közvetlenül össze van kötve $T_1$-gyel és $T_3$-mal, $T_4$-hez pedig a $T_2 - B_3 - T_4$ úton kapcsolódik (a $B_3$ felosztóponton át).
  Mivel $B_1$ és $B_3$ különbözőek és kívül esnek $X \cup Y$-on, a gráf tartalmazza a **$K_{3,3}$ soros bővítését**, így nem síkbarajzolható. $\blacksquare$

- **b) Síkbarajzolható!**
  A gráfnak $8$ csúcsa van ($o_1, \dots, o_5$ a külső ötszög csúcsai, $i_1$ a felső belső, $i_2$ a bal alsó belső, $i_3$ a jobb alsó belső csúcs), és minden csúcsa pontosan $4$ fokú ($16$ él — ez a négyzet alapú antihasáb élgráfja!).
  Helyezzük el az $o_1, o_2, o_3, o_4$ csúcsokat egy vízszintes sorba, alattuk középen $i_3$-at (összekötve mind a néggyel), fölöttük balra $i_1$-et ($o_1, o_2$-vel összekötve), jobbra $i_2$-t ($o_3, o_4$-gyel és $i_1$-gyel összekötve), és legfelül középen $o_5$-öt ($o_1, o_4, i_1, i_2$-vel összekötve): így teljesen egyenes szakaszokból álló, keresztezésmentes síkrajzot kapunk!

- **c) Nem síkbarajzolható!**
  Jelöljük a külső hat csúcsot balról felfelé haladva $B_l, L_u, T_l, T_r, B_r, B_m$-mel ($B_m$ az alsó él közepén lévő csúcs), a két belső csúcsot pedig balról jobbra $M_l$-lel és $M_r$-rel. Figyeljük meg az alábbi $5$ csúcsot:
  $$\{T_l, T_r, M_l, M_r, B_r\}.$$
  - A $\{T_l, T_r, M_l, M_r\}$ négy csúcs között minden lehetséges ($\binom{4}{2} = 6$) él be van húzva (egy $K_4$-et alkotnak).
  - A $B_r$ csúcs közvetlenül szomszédos $T_r$-rel, $T_l$-lel és $M_r$-rel, az $M_l$ csúcshoz pedig a $B_r - B_m - M_l$ kétélű úton jut el (a $B_m$ osztóponton át).
  Ezért a gráf tartalmazza a **$K_5$ soros bővítését**, így Kuratowski tétele szerint nem síkbarajzolható! $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.88,
  pt/.style={circle, draw=black, fill=black, inner sep=1.8pt},
  ptA/.style={circle, draw=red!80!black, fill=red!65!black, inner sep=2pt},
  ptB/.style={circle, draw=blue!80!black, fill=blue!70!black, inner sep=2pt},
  sub/.style={circle, draw=black, fill=white, thick, inner sep=1.8pt}
]
  % a) K3,3
  \begin{scope}[xshift=0cm]
    \node[ptB, label=above:{\tiny $T_1$}] (Lt) at (0, 2.0) {};
    \node[ptA, label=above:{\tiny $T_2$}] (Mt) at (1.15, 2.0) {};
    \node[ptB, label=above:{\tiny $T_3$}] (Rt) at (2.3, 2.0) {};
    \node[ptB, label=above:{\tiny $T_4$}] (Et) at (3.5, 2.0) {};
    \node[ptA, label=below:{\tiny $M$}] (Mm) at (1.15, 0.7) {};
    \node[sub, label=below:{\tiny $B_1$}] (Lb) at (0, 0) {};
    \node[ptA, label=below:{\tiny $B_2$}] (Rb) at (2.3, 0) {};
    \node[sub, label=below:{\tiny $B_3$}] (Eb) at (3.5, 0) {};
    \draw[very thick] (Lt) -- (Mt) -- (Rt);
    \draw[very thick, dashed] (Lb) -- (Rb); \draw[draw=black!25] (Rb) -- (Eb);
    \draw[very thick, dashed] (Lt) -- (Lb); \draw[very thick] (Rt) -- (Rb);
    \draw[very thick, dashed] (Et) -- (Eb);
    \draw[very thick] (Lt) -- (Mm) -- (Rt); \draw[very thick] (Mm) -- (Et);
    \draw[draw=black!25] (Lb) -- (Mt);
    \draw[very thick, dashed] (Mt) -- (Eb); \draw[very thick] (Rb) -- (Et);
    \node at (1.75, -0.8) {\scriptsize \textbf{a)} $K_{3,3}$-felosztás};
  \end{scope}

  % b) Sikrajz (negyzet alapu antihasab)
  \begin{scope}[xshift=7.0cm, yshift=1.1cm]
    \node[pt, label=below:{\tiny $i_3$}] (bi3) at (0, -1.1) {};
    \node[pt, label=left:{\tiny $o_1$}] (bo1) at (-2.1, 0) {};
    \node[pt, label=below left:{\tiny $o_2$}] (bo2) at (-0.7, 0) {};
    \node[pt, label=below right:{\tiny $o_3$}] (bo3) at (0.7, 0) {};
    \node[pt, label=right:{\tiny $o_4$}] (bo4) at (2.1, 0) {};
    \node[pt, label=left:{\tiny $i_1$}] (bi1) at (-0.85, 0.7) {};
    \node[pt, label=right:{\tiny $i_2$}] (bi2) at (0.85, 0.7) {};
    \node[pt, label=above:{\tiny $o_5$}] (bo5) at (0, 1.8) {};
    \draw[thick] (bo1) -- (bo2) -- (bo3) -- (bo4);
    \draw[thick] (bi3) -- (bo1); \draw[thick] (bi3) -- (bo2);
    \draw[thick] (bi3) -- (bo3); \draw[thick] (bi3) -- (bo4);
    \draw[thick] (bo5) -- (bo1) -- (bi1) -- (bo2);
    \draw[thick] (bo5) -- (bo4) -- (bi2) -- (bo3);
    \draw[thick] (bi1) -- (bi2) -- (bo5) -- (bi1);
    \node at (0, -1.9) {\scriptsize \textbf{b)} keresztezésmentes síkrajz};
  \end{scope}

  % c) K5 felosztas
  \begin{scope}[xshift=10.4cm]
    \node[pt, draw=black!35, fill=black!35] (cBl) at (0, 0) {};
    \node[sub, label=below:{\tiny $B_m$}] (cBm) at (1.3, 0) {};
    \node[ptA, label=below right:{\tiny $B_r$}] (cBr) at (3.1, 0) {};
    \node[ptA, label=above right:{\tiny $T_r$}] (cTr) at (2.6, 2.0) {};
    \node[ptA, label=above left:{\tiny $T_l$}] (cTl) at (0.85, 2.0) {};
    \node[pt, draw=black!35, fill=black!35] (cLu) at (0, 1.35) {};
    \node[ptA, label=left:{\tiny $M_l$}] (cMl) at (0.65, 0.70) {};
    \node[ptA, label=below right:{\tiny $M_r$}] (cMr) at (1.55, 0.70) {};
    \draw[draw=black!20] (cBl) -- (cBm); \draw[draw=black!20] (cBl) -- (cLu) -- (cTl);
    \draw[draw=black!20] (cLu) -- (cMl) -- (cBl);
    \draw[very thick, dashed] (cBr) -- (cBm) -- (cMl);
    \draw[very thick] (cBr) -- (cTr) -- (cTl) -- (cMr) -- (cBr);
    \draw[very thick] (cTl) -- (cMl) -- (cMr);
    \draw[very thick] (cMl) -- (cTr) -- (cMr);
    \draw[very thick] (cTl) -- (cBr);
    \node at (1.55, -0.8) {\scriptsize \textbf{c)} $K_5$-felosztás};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — az élszám-korlát alatti gráfok eldöntése.** A **108. a)**, **b)** és **c)** gráfokra egyaránt igaz, hogy $n = 8$ és $e \le 3(8) - 6 = 18$ ($13, 16, 17$), így az egyszerű Euler-korlát egyiket sem zárja ki. Az alapos szerkezeti elemzés dönti el a választ: vagy keresztezésmentes átrajzolást adunk (mint a **b)** antihasábnál), vagy $K_{3,3}$- / $K_5$-felosztást mutatunk fel (mint az **a)** és **c)** esetben).
:::

---

## 109. feladat

Mutass példát ugyanannak a gráfnak két olyan síkbeli lerajzolására, amelyek duálisai nem izomorfak!

**Megoldás.**

Tekintsük az alábbi $6$ csúcsú, $8$ élű $G$ gráfot: két háromszögből álló rombusz ($A-B-C-D-A$ az $AC$ átlóval) és a $C$ csúcsra illesztett független $CEF$ háromszög ($C$ elválasztó csúcs).

- **1. síkrajz ($CEF$ az $ABCD$ négyszögön kívül):**
  A tartományok határhosszai (vagyis a duális gráf csúcsainak fokszámai!): $ABC$ belső háromszöge ($3$), $ACD$ belső háromszöge ($3$), $CEF$ belső háromszöge ($3$), és a külső végtelen tartomány, amelyet az $A-B-C-E-F-C-D-A$ határ jár körbe ($7$ él). A duális $G_1^*$ gráf fokszámsorozata tehát **$(7, 3, 3, 3)$**.
- **2. síkrajz ($CEF$ az $ABC$ háromszög belsejében):**
  A tartományok határhosszai: $ACD$ ($3$), $CEF$ ($3$), a külső tartomány ($ABCD$, $4$ él), valamint az $ABC \setminus CEF$ gyűrű alakú tartomány ($3 + 3 = 6$ él). A duális $G_2^*$ gráf fokszámsorozata tehát **$(6, 4, 3, 3)$**.

Mivel a két duális gráfnak eltérő a fokszámsorozata ($7$-es fokú csúcs az egyikben van, a másikban nincs), ezért $G_1^*$ és $G_2^*$ **nem izomorfak**!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  % 1. rajz: kivul
  \begin{scope}[xshift=0cm]
    \node[pt, label=left:{\scriptsize $A$}] (A1) at (0, 0) {};
    \node[pt, label=above:{\scriptsize $B$}] (B1) at (1.1, 1.1) {};
    \node[pt, label=above:{\scriptsize $C$}] (C1) at (2.2, 0) {};
    \node[pt, label=below:{\scriptsize $D$}] (D1) at (1.1, -1.1) {};
    \node[pt, label=above right:{\scriptsize $E$}] (E1) at (3.4, 0.7) {};
    \node[pt, label=below right:{\scriptsize $F$}] (F1) at (3.4, -0.7) {};
    \draw[thick] (A1) -- (B1) -- (C1) -- (D1) -- (A1) -- (C1);
    \draw[thick] (C1) -- (E1) -- (F1) -- (C1);
    \node at (1.7, -1.65) {\scriptsize 1. síkrajz: duális fokszámok $(7,3,3,3)$};
  \end{scope}

  % 2. rajz: belul
  \begin{scope}[xshift=6.5cm]
    \node[pt, label=left:{\scriptsize $A$}] (A2) at (0, 0) {};
    \node[pt, label=above:{\scriptsize $B$}] (B2) at (1.5, 1.45) {};
    \node[pt, label=right:{\scriptsize $C$}] (C2) at (3.0, 0) {};
    \node[pt, label=below:{\scriptsize $D$}] (D2) at (1.5, -1.1) {};
    \node[pt, label=left:{\tiny $E$}] (E2) at (1.45, 0.65) {};
    \node[pt, label=below:{\tiny $F$}] (F2) at (1.8, 0.25) {};
    \draw[thick] (A2) -- (B2) -- (C2) -- (D2) -- (A2) -- (C2);
    \draw[thick] (C2) -- (E2) -- (F2) -- (C2);
    \node at (1.5, -1.65) {\scriptsize 2. síkrajz: duális fokszámok $(6,4,3,3)$};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}
*(Megjegyzés: megfigyelhetjük, hogy $3$-szorosan összefüggő síkgráfnál — Whitney tétele szerint — a tartományok szerkezete egyértelmű, tehát itt éppen a $C$ elválasztó csúcs tette lehetővé a két különböző tartományszerkezetű lerajzolást.)*

::: elmelet
**Elméleti háttér — duális gráf és tartományhatárok.** A duális gráf csúcsai az eredeti síkrajz tartományai, és minden tartomány foka a duálisban éppen a tartomány határhosszával egyenlő. Két síkba ágyazás nem izomorf duálisát legegyszerűbben egy elválasztó csúcs vagy $2$-es vágás mentén „belülre fordított” résszel kaphatjuk.
:::

---

## 110. feladat

Egy gömbre keresztezés nélkül felrajzolunk egy egyszerű, $16$ élű, $4$-reguláris gráfot (azaz minden csúcs foka négy). Hány tartománya lesz?

**Megoldás.**

A kézfogás-tétel szerint a csúcsok száma $n$:
$$4n = 2e = 2 \cdot 16 = 32 \implies n = 8.$$

Ellenőrizzük az összefüggőséget: mivel a gráf egyszerű és minden csúcs foka $4$, minden komponensben legalább $1 + 4 = 5$ csúcsnak kell lennie. Ha két komponense volna, akkor legalább $5 + 5 = 10 > 8$ csúcs kellene, tehát a gráf **szükségképpen összefüggő**!

A gömbre való keresztezésmentes rajz ekvivalens a síkbarajzolással (sztereografikus vetítés), így teljesül az Euler-féle poliédertétel ($n - e + t = 2$):
$$t = 2 - n + e = 2 - 8 + 16 = \mathbf{10}.$$

**Válasz:** A gráfnak **$10$ tartománya** lesz.

::: elmelet
**Elméleti háttér — az összefüggőség ellenőrzése Euler előtt.** Az $n - e + t = 2$ képlet csak **összefüggő** síkgráfokra érvényes ($k$ komponens esetén $n - e + t = k + 1$). Ezért egy ilyen feladatnál mindig röviden igazolni kell, hogy a fokszámok és a csúcsszám kizárják a több komponenst!
:::

---

## 111. feladat

Egy $20$ csúcsú konvex poliédernek $12$ lapja van. Hány oldala van egy lapjának, ha tudjuk, hogy ez a szám minden lapra azonos?

**Megoldás.**

Egy konvex poliéder csúcshálója összefüggő síkgráf, ahol $n = 20$ és $t = 12$. Az Euler-formula szerint az élek száma:
$$20 - e + 12 = 2 \implies e = 30.$$

Jelölje $k$ egy lap oldalainak (a határán lévő éleknek) a számát. Minden lap $k$ élet határol, és minden él pontosan $2$ lap határán szerepel:
$$k \cdot t = 2e \implies 12k = 2 \cdot 30 = 60 \implies k = \mathbf{5}.$$

**Válasz:** Minden lap **$5$ oldalú** (ötszög; ez pontosan a szabályos dodekaéder szerkezete).

::: elmelet
**Elméleti háttér — szabályos testek számolása Eulerrel.** A poliéder $n - e + t = 2$ összefüggése mellett a lapok oldalhatárának összeszámolása ($kt = 2e$) és a fokszámok összegzése ($dn = 2e$) együtt határozzák meg az öt platóni testet (szabályos dodekaéder: $n=20, e=30, t=12$, minden lap ötszög, minden csúcs $3$-adfokú).
:::

---

## 112. feladat

a) Igaz-e, hogy minden $n$ csúcsú, legfeljebb $3n - 6$ élű gráf síkbarajzolható?
b) Ha nem volt előadáson, igazold, hogy egy $n \ge 3$ csúcsú egyszerű, páros síkgráfnak legfeljebb $2n - 4$ éle van! Gyengíthető-e a párosság feltétele úgy, hogy ugyanez az élkorlát érvényben maradjon?

**Megoldás.**

**a) Nem igaz!** Az $e \le 3n - 6$ feltétel csak *szükséges* ($n \ge 3$-ra), de nem *elégséges*.
Ellenpélda: a **$K_{3,3}$** gráf, amelyben $n = 6$ és $e = 9 \le 3 \cdot 6 - 6 = 12$, mégsem síkbarajzolható! (Vagy bármely $n \ge 6$ csúcsú gráf, amely tartalmaz egy $K_{3,3}$-at vagy $K_5$-öt és kevés további éle van, pl. $K_5$ egy izolált csúccsal: $n = 6, e = 10 \le 12$.)

**b)** Legyen $G$ egy $n \ge 3$ csúcsú, egyszerű, páros síkgráf.
- Tegyük fel először, hogy $G$ **összefüggő**. Ha $G$ fa, akkor $e = n - 1$, és $n \ge 3$-ra $n - 1 \le 2n - 4 \iff n \ge 3$ teljesül.
  Ha $G$ tartalmaz kört, akkor mivel $G$ páros és egyszerű, minden körének hossza legalább $4$ (páros, $\ge 4$, nincs benne hurokél vagy párhuzamos él, és nincs $3$-as kör sem). Vizsgáljuk meg egy tetszőleges $T$ tartomány határhosszát: $1$ vagy $2$ nem lehet az egyszerűség és az $n \ge 3$ feltétel miatt; és $3$ sem lehet, mert egy $3$ élű zárt séta vagy háromszöget tartalmazna (lehetetlen páros gráfban!), vagy egy élt tartalmazna háromszor vagy páratlan ciklusra esne szét (lehetetlen). Tehát minden tartomány határhossza legalább $4$:
  $$4t \le 2e.$$
  Az Euler-formula szerint $t = e - n + 2$, behelyettesítve:
  $$4(e - n + 2) \le 2e \implies 2e \le 4n - 8 \implies \mathbf{e \le 2n - 4}.$$
- Ha $G$ **nem összefüggő**, színezzük ki minden komponensét $2$ színnel ($A_i, B_i$), és a külső tartományon keresztül kössük össze a szomszédos komponenseket egy-egy új éllel úgy, hogy mindig $A$-beli csúcsot $B$-beli csúcshoz csatlakoztassunk. Az így kapott gráf már összefüggő, továbbra is egyszerű, páros és síkbarajzolható $n$ csúccsal, több éllel, így eredetileg is $e \le 2n - 4$. $\blacksquare$

**Gyengíthető-e a feltétel?**
**Igen!** A bizonyításban valójában kizárólag azt használtuk fel, hogy $G$-ben nincs $3$-as kör! Így az $e \le 2n - 4$ élkorlát minden $n \ge 3$ csúcsú **háromszögmentes ($C_3$-mentes)** egyszerű síkgráfra is érvényes marad (holott például az ötszöget vagy dodekaédert tartalmazó háromszögmentes síkgráfok nem párosak).

::: elmelet
**Elméleti háttér — háromszögmentesség és körhossz-korlátok.** Általánosan igaz a girth-$g$ (legrövidebb kör legalább $g$) síkgráfokra is: $g(e - n + 2) \le 2e \implies e \le \frac{g}{g - 2}(n - 2)$. Itt $g = 3$-ra $e \le 3n - 6$, $g = 4$-re (háromszögmentes, speciálisan páros gráfokra) $e \le 2n - 4$, $g = 5$-re pedig $e \le \frac{5}{3}(n - 2)$.
:::

---

## 113. feladat

Egy hurokélmentes gráf maximális fokszáma $d$. Bizonyítsd be, hogy a csúcsai $d + 1$ színnel kiszínezhetők!

**Megoldás.**

Alkalmazzuk a mohó színezési eljárást (vagy teljes indukciót a $n$ csúcsszámra).

Soroljuk fel a gráf csúcsait tetszőleges sorrendben: $v_1, v_2, \dots, v_n$, és rendeljünk hozzájuk sorban színeket az $\{1, 2, \dots, d + 1\}$ színpalettáról.
Amikor a $v_k$ csúcshoz érünk ($1 \le k \le n$), $v_k$-nak az egész gráfban legfeljebb $d$ szomszédja van (mivel hurokél nincs, párhuzamos élek pedig egyetlen szomszédnak felelnek meg vagy legfeljebb $d$ szomszédhoz vezethetnek). Ezért a már korábban ($v_1, \dots, v_{k-1}$) kiszínezett szomszédai összesen legfeljebb $d$ különböző színt viselhetnek.

Mivel rendelkezésünkre áll $d + 1$ különböző szín, mindig marad legalább $(d + 1) - d = 1$ szabad szín, amellyel $v_k$-t szabályosan ki tudjuk színezni. Az eljárás végén minden csúcs jó színezést kap legfeljebb $d + 1$ színnel, azaz $\chi(G) \le d + 1$. $\blacksquare$

::: elmelet
**Elméleti háttér — a $\chi(G) \le \Delta(G) + 1$ korlát és a Brooks-tétel.** A mohó színezési tétel minden hurokélmentes véges gráfra érvényes. Brooks tétele pontosítja: összefüggő egyszerű gráf esetén az egyenlőség ($\chi = \Delta + 1$) kizárólag a teljes gráfokra ($K_n$) és a páratlan körökre ($C_{2k+1}$) teljesül.
:::

---

## 114. feladat

Legyen $T$ a síkbarajzolt $G$ gráf egy tetszőleges tartománya. Mutasd meg, hogy $G$ úgy is lerajzolható a síkban, hogy a $T$-t határoló élek a végtelen tartományt határolják!

**Megoldás.**

A **sztereografikus vetítés** segítségével visszük át a síkrajzot a gömbre, majd onnan vissza egy másik síkba:
1. Vetítsük fel az eredeti síkon fekvő $G$ síkrajzot az érintő vagy alatta lévő gömb felszínére a sztereografikus vetítés inverzével (az Északi-sarkról $N$ kiindulva a sík pontjait a gömb $S^2 \setminus \{N\}$ pontjaira vetítjük; a végtelen tartomány belsejében van az Északi-sark képe). Ezzel a $G$-t keresztezésmentesen felrajzoltuk a gömb felszínére, minden tartomány — így $T$ is — a gömbfelszín egy összefüggő nyílt tartományára képeződik.
2. Forgassuk el a gömböt úgy, hogy egy tetszőleges, a $T$ tartomány *belsejében* fekvő $P \in T$ pont kerüljön az új Északi-sarkba!
3. Vetítsük vissza a gömbről a síkra az új Északi-sarkból ($P$-ből) kiinduló sztereografikus vetítéssel! Mivel $P$ nem illeszkedik a gráf egyetlen csúcsára vagy élére sem, a $G$ minden csúcsa és éle véges síkbeli képet kap keresztezés nélkül, és az a gömbi tartomány, amely az Északi-sarkot tartalmazza — vagyis pontosan **$T$** —, a síkon a **külső, végtelen tartományra** képeződik! $\blacksquare$

::: elmelet
**Elméleti háttér — sztereografikus vetítés és külső tartomány.** A topológiai síkon valójában nincs kitüntetett különbség a „belső” és a „külső” tartomány között: mindegyik ugyanazt a szerepet játssza a gömbre való egy-egy pontosítás (egypontos kompaktifikáció) révén. Bármely tartomány kijelölhető külső tartománynak úgy, hogy a tartományok és határaik gráfszerkezete teljesen megmarad!
:::

---

## 115. feladat

Mi a duálisa a következő síkgráfoknak?
a) $C_n$ \qquad b) $K_4$ \qquad c) a kocka élhálózata \qquad d) az oktaéder élhálózata

**Megoldás.**

- **a) $C_n$ duálisa:** A $C_n$ körgráfnak $2$ tartománya (a belső és a külső) és $n$ éle van, amelyek mindkét tartományt határolják. Ezért duálisa a **$2$ csúcsú gráf, amelynek két csúcsát $n$ darab párhuzamos él köti össze** (ún. $n$-szoros dipólus vagy $C_n^*$).
- **b) $K_4$ duálisa:** Ön-duális, azaz maga a **$K_4$**. ($4$ csúcs, $6$ él, $4$ háromszög alakú tartomány; mindegyik tartomány szomszédos mind a másik hárommal.)
- **c) A kocka élhálózatának duálisa:** Az **oktaéder élhálózata**. (A kockának $8$ csúcsa, $12$ éle és $6$ négyzet alakú lapja van $\implies$ duálisának $6$ csúcsa, $12$ éle, $8$ háromszög lapja van és $4$-reguláris.)
- **d) Az oktaéder élhálózatának duálisa:** A **kocka élhálózata** (a duális duálisa összefüggő síkgráfban izomorf az eredeti síkgráffal).

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.88,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick},
  dpt/.style={circle, draw=red!80!black, fill=red!65!black, inner sep=1.7pt}
]
  % a) Cn es dualisa
  \begin{scope}[xshift=0cm]
    \node[pt] (c1) at (-0.8, 0.8) {};
    \node[pt] (c2) at (0.8, 0.8) {};
    \node[pt] (c3) at (0.8, -0.8) {};
    \node[pt] (c4) at (-0.8, -0.8) {};
    \draw[thick] (c1) -- (c2) -- (c3) -- (c4) -- (c1);
    \node[dpt] (din) at (0, 0) {};
    \node[dpt] (dout) at (1.55, 0) {};
    \draw[red!80!black, thick, dashed] (din) to[out=75, in=105] (dout);
    \draw[red!80!black, thick, dashed] (din) to[out=20, in=160] (dout);
    \draw[red!80!black, thick, dashed] (din) to[out=-20, in=-160] (dout);
    \draw[red!80!black, thick, dashed] (din) to[out=-75, in=-105] (dout);
    \node at (0.35, -1.55) {\scriptsize \textbf{a)} $C_n$ és duálisa ($2$ csúcs, $n$ él)};
  \end{scope}

  % b) K4 on-dualis
  \begin{scope}[xshift=4.6cm]
    \node[pt] (k1) at (90:1.15) {};
    \node[pt] (k2) at (210:1.15) {};
    \node[pt] (k3) at (-30:1.15) {};
    \node[pt] (k4) at (0, 0) {};
    \draw[thick] (k1) -- (k2) -- (k3) -- (k1);
    \draw[thick] (k4) -- (k1); \draw[thick] (k4) -- (k2); \draw[thick] (k4) -- (k3);
    \node[dpt] (d1) at (30:0.45) {};
    \node[dpt] (d2) at (150:0.45) {};
    \node[dpt] (d3) at (-90:0.45) {};
    \node[dpt] (d4) at (90:1.55) {};
    \draw[red!80!black, thick, dashed] (d1) -- (d2) -- (d3) -- (d1);
    \draw[red!80!black, thick, dashed] (d4) to[bend left=25] (d1);
    \draw[red!80!black, thick, dashed] (d4) to[bend right=25] (d2);
    \draw[red!80!black, thick, dashed] (d4) to[out=0, in=0, looseness=1.6] (d3);
    \node at (0, -1.55) {\scriptsize \textbf{b)} $K_4^* \cong K_4$ (önduális)};
  \end{scope}

  % c-d) Kocka <-> Oktaeder
  \begin{scope}[xshift=9.5cm]
    \node[pt] (o1) at (-1.15, 1.15) {};
    \node[pt] (o2) at (1.15, 1.15) {};
    \node[pt] (o3) at (1.15, -1.15) {};
    \node[pt] (o4) at (-1.15, -1.15) {};
    \node[pt] (i1) at (-0.45, 0.45) {};
    \node[pt] (i2) at (0.45, 0.45) {};
    \node[pt] (i3) at (0.45, -0.45) {};
    \node[pt] (i4) at (-0.45, -0.45) {};
    \draw[thick] (o1) -- (o2) -- (o3) -- (o4) -- (o1);
    \draw[thick] (i1) -- (i2) -- (i3) -- (i4) -- (i1);
    \draw[thick] (o1) -- (i1); \draw[thick] (o2) -- (i2);
    \draw[thick] (o3) -- (i3); \draw[thick] (o4) -- (i4);
    \node[dpt] (fc) at (0, 0) {};
    \node[dpt] (ft) at (0, 0.8) {};
    \node[dpt] (fb) at (0, -0.8) {};
    \node[dpt] (fl) at (-0.8, 0) {};
    \node[dpt] (fr) at (0.8, 0) {};
    \node[dpt] (fo) at (1.65, 0) {};
    \draw[red!80!black, thick, dashed] (fc) -- (ft) -- (fr) -- (fb) -- (fl) -- (ft);
    \draw[red!80!black, thick, dashed] (fc) -- (fr) -- (fo);
    \draw[red!80!black, thick, dashed] (fc) -- (fb); \draw[red!80!black, thick, dashed] (fc) -- (fl);
    \draw[red!80!black, thick, dashed] (ft) to[bend left=22] (fo);
    \draw[red!80!black, thick, dashed] (fb) to[bend right=22] (fo);
    \draw[red!80!black, thick, dashed] (fl) to[out=100, in=90, looseness=1.6] (fo);
    \node at (0.2, -1.55) {\scriptsize \textbf{c–d)} Kocka $\leftrightarrow$ Oktaéder};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — összefüggő síkgráf duálisának paraméterei.** Ha $G$ összefüggő síkgráf $n$ csúccsal, $e$ éllel és $t$ tartománnyal, akkor duálisa $G^*$ is összefüggő síkgráf $n^* = t$ csúccsal, $e^* = e$ éllel és $t^* = n$ tartománnyal, továbbá $(G^*)^* \cong G$.
:::

---

## 116. feladat

Mutasd meg, hogy ha a síkbarajzolt $G$ gráf minden tartományának határhossza páros, akkor $G$ páros gráf! A tartomány határán a hidakat kétszer számoljuk.

**Megoldás.**

Egy gráf pontosan akkor páros, ha nem tartalmaz páratlan hosszúságú kört. Tekintsünk tehát egy tetszőleges egyszerű $C$ kört $G$-ben, és bizonyítsuk be, hogy $|E(C)|$ páros!

A Jordan-féle görbetétel szerint a $C$ kör a síkot egy véges belső területre (tartományra) és egy végtelen külső területre osztja. Legyenek $T_1, T_2, \dots, T_m$ mindazok a tartományai $G$-nek, amelyek $C$ **belsejében** helyezkednek el (a $C$ kört felbontják belsejében lévő élek és hidak).

Adjuk össze e belső tartományok határhosszait: $\displaystyle\sum_{i=1}^m h(T_i)$.
Nézzük meg, hányszor szerepel egy-egy él ebben az összegben:
- A $C$ kör egy éle pontosan $1$-szer szerepel a $C$ belsejéből tekintett tartományhatáron (a másik oldala $C$-n kívül van), így az összeghez **$1$-gyel** járul hozzá.
- Minden olyan él (beleértve a hidakat is), amely szigorúan $C$ belsejében halad (és valamely $T_i$-t határolja), pontosan **kétszer** fordul elő a belső tartományok határbejárásai során: vagy két különböző $T_i, T_j$ határán $1$-$1$-szer, vagy (ha híd) ugyanazon $T_i$ határán oda-vissza $2$-szer. Így ezek az élek **$2$-vel** járulnak hozzá az összeghez.
- Minden $C$-n kívüli él $0$-szor szerepel.

Ezért ha $b$ jelöli a $C$ belsejében haladó élek számát:
$$\sum_{i=1}^m h(T_i) = |E(C)| + 2b \implies |E(C)| = \sum_{i=1}^m h(T_i) - 2b.$$

A feladat feltétele szerint minden $h(T_i)$ páros, és $2b$ is páros, ezért $|E(C)|$ **páros**! Mivel $G$ egyetlen köre sem páratlan, $G$ páros gráf. $\blacksquare$

::: elmelet
**Elméleti háttér — az „összes belső tartomány határa” elve és duális állítása.** Ez a tétel a párosság és a fokszámok közötti duális kapcsolat fele: síkgráfban a tartományok határhossza pont a duális gráf csúcsainak fokszáma! Így a tétel pontosan duálisa a **123. feladatnak** (ha minden csúcs foka páros, a tartományok $2$-színezhetők $\iff$ ha minden tartományhatár páros, a csúcsok $2$-színezhetők).
:::

---

## 117. feladat

Mutasd meg, hogy a $K_8$ bármely síkbeli lerajzolásában a) legalább $10$, b) legalább $14$ élkereszteződés van! A rajzon szomszédos élek csak a közös végpontjukban találkoznak, és egy kereszteződésben pontosan két él vesz részt.

**Megoldás.**

A $K_8$ teljes gráfnak $n = 8$ csúcsa és $e = \binom{8}{2} = 28$ éle van. Jelölje $c$ egy adott síkbeli lerajzolásban előforduló élkereszteződések számát.

**a) $c \ge 10$ (élszám-becsléssel):**
Minden élkereszteződésből töröljük a két metsző él egyikét (ha egy él több helyen is metsz, akkor már az első törlésnél eltávolítjuk). Így legfeljebb $c$ élt törlünk, a megmaradó $G'$ gráf pedig keresztezésmentes (egyszerű síkgráf) $n = 8$ csúccsal, tehát az élszámbecslés szerint legfeljebb $3 \cdot 8 - 6 = 18$ éle lehet:
$$28 - c \le e(G') \le 18 \implies \mathbf{c \ge 10}.$$

**b) $c \ge 14$ ($K_5$ részgráfok kettős leszámlálásával):**
A $K_8$ csúcsai közül bármely $5$-ös kiválasztásával egy $K_5$ részgráfot kapunk; ilyen részgráfok száma $\binom{8}{5} = \mathbf{56}$.
- Mivel $K_5$ nem síkbarajzolható, mind az $56$ darab $K_5$ részgráf rajzában kell legyen **legalább $1$ élkereszteződés** (két nem szomszédos él között, hiszen szomszédos élek nem metszik egymást).
- Másrészt egy rögzített kereszteződésben két nem szomszédos él vesz részt, vagyis pontosan **$4$ különböző csúcs** határozza meg azt. Ez a $4$ csúcs a maradék $8 - 4 = 4$ csúcs valamelyikével kiegészítve pontosan **$4$ darab $K_5$ részgráfban** szerepel!

Számoljuk össze kétféleképpen az $(H, X)$ párokat, ahol $H$ egy $5$-csúcsú részgráf ($K_5$) és $X$ egy olyan élkereszteződés, amelynek mindkét éle $H$-beli:
- $H$ szerint összegezve: legalább $56 \cdot 1 = 56$ pár.
- $X$ szerint összegezve: pontosan $c \cdot 4 = 4c$ pár.

Így $4c \ge 56$, ahonnan:
$$\mathbf{c \ge 14}. \ \blacksquare$$

*(Megjegyzés: a $K_8$ valódi metszési száma egyébként $\operatorname{cr}(K_8) = 18$.)*

::: elmelet
**Elméleti háttér — metszési szám becslése részgráfokkal.** Az a) rész a legegyszerűbb alsó becslés ($\operatorname{cr}(G) \ge e - (3n - 6)$), amely azonban nagyobb $e$-knél már nem elég éles. Ha a $K_5$ (vagy $K_{3,3}$) egy-egy metszését felfogjuk úgy, mint ami legfeljebb $\binom{n-4}{k-4}$ részgráfot ront el egyszerre, azonnal pontosabb alsó korlátot kapunk (ez az Ajtai–Chvátal–Newborn–Szemerédi–Leighton-féle metszési lemma alapgondolatának speciális esete).
:::

---

## 118. feladat

Bizonyítsd be, hogy $\chi(G) \le 6$ minden olyan hurokélmentes $G$ gráfra, amely legfeljebb öt élének elhagyásával síkbarajzolhatóvá tehető!

**Megoldás.**

A párhuzamos élek elhagyása nem változtatja meg a csúcsszínezhetőséget ($\chi$), és ugyanazon $\le 5$ él elhagyásából egy részhalmaz elhagyásával az egyszerűsített gráf is síkbarajzolható marad. Tegyük fel tehát WLOG, hogy $G$ **egyszerű** gráf!

Megmutatjuk, hogy $G$ minden $H$ részgráfjában (legyen $|V(H)| = m$) van legalább egy legfeljebb $5$-ödfokú csúcs ($\delta(H) \le 5$):
- Ha $m \le 6$, akkor minden csúcs fokszáma legfeljebb $m - 1 \le 5$.
- Ha $m \ge 3$ általánosan: a $H$ feszített részgráf is síkbarajzolhatóvá tehető legfeljebb ugyanazon $5$ él törlésével (hiszen azok közül csak legfeljebb $5$ esik $H$-ba!). A törlés után kapott $m$ csúcsú egyszerű síkgráf élszáma legfeljebb $3m - 6$, ezért
  $$e(H) \le (3m - 6) + 5 = 3m - 1.$$
  A kézfogás-tétel alapján $H$ átlagos fokszáma:
  $$\frac{2e(H)}{m} \le \frac{6m - 2}{m} = 6 - \frac{2}{m} < 6.$$
  Mivel az átlagos fokszám szigorúan kisebb $6$-nál, **van $H$-ban olyan csúcs, amelynek a foka legfeljebb $5$**!

Ezért $G$ csúcsai sorban eltávolíthatók úgy, hogy minden lépésben egy legfeljebb $5$ fokú csúcsot veszünk ki (teljes indukció $n$-re):
- $n \le 6$ esetén triviálisan $\chi(G) \le n \le 6$.
- Ha $n > 6$, válasszunk egy $\deg_G(v) \le 5$ csúcsot. Az indukciós feltevés szerint $G - v$ kiszínezhető $6$ színnel; mivel $v$-nek legfeljebb $5$ szomszédja van, marad legalább egy szabad szín $v$-nek is! Így $\chi(G) \le 6$. $\blacksquare$

::: elmelet
**Elméleti háttér — degeneráltság és a hat-szín tétel kiterjesztése.** Gyakran az élszám-becslés ($e \le 3n - 6 + k$) azonnali átlagfok-korlátot ad *minden* részgráfra, ami a legegyszerűbb út a $d$-degenerált színezéshez (nincs szükség sem a négyszín-, sem az ötszín-tételre a $\le 6$ bizonyításához, még $+5$ plusz él esetén sem!).
:::

---

## 119. feladat

Bizonyítsd be, hogy tetszőleges hurokélmentes $G$ gráfra $e(G) \ge \binom{\chi(G)}{2}$, ahol $e(G)$ a gráf éleinek száma. Összefüggő gráfra mikor áll fenn egyenlőség?

**Megoldás.**

**1. Az egyenlőtlenség bizonyítása:**
Legyen $k = \chi(G)$, és tekintsünk egy jó $k$-színezést a $V(G)$ csúcshalmazon, amely $k$ színosztályra ($V_1, V_2, \dots, V_k$) bontja a csúcsokat.
Állítjuk, hogy bármely két különböző $V_i$ és $V_j$ ($1 \le i < j \le k$) színosztály között fut **legalább egy él**. Ha ugyanis $V_i$ és $V_j$ között egyetlen él sem volna, akkor a $V_i \cup V_j$ halmazon belül sem volna él (hiszen $V_i$ és $V_j$ külön-külön is független csúcshalmazok), így $V_i$-t és $V_j$-t közös színre átszínezve $G$-nek létezne $(k - 1)$-színezése, ami ellentmond a $\chi(G) = k$ minimalitásnak.

Mivel két különböző színosztálypár közötti élhalmazok diszjunktak, minden $\binom{k}{2}$ darab $\{i, j\}$ párhoz tartozik legalább $1$ él:
$$e(G) \ge \binom{k}{2} = \binom{\chi(G)}{2}. \ \blacksquare$$

**2. Mikor áll fenn egyenlőség összefüggő gráfra?**
Állítjuk, hogy összefüggő $G$-re pontosan akkor teljesül $e(G) = \binom{k}{2}$, ha **$G \cong K_k$** (teljes gráf: $k = 1$-re az izolált $K_1$ csúcs, $k = 2$-re $K_2$, $k \ge 3$-ra $K_k$, párhuzamos élek nélkül!).
- *Elégségesség:* $K_k$-ban $\chi(K_k) = k$ és $e(K_k) = \binom{k}{2}$.
- *Szükségesség:* Tegyük fel, hogy $G$ összefüggő, $\chi(G) = k$ és $e(G) = \binom{k}{2}$. Ha $k = 1$, akkor $e(G) = 0$, így az összefüggőség miatt $G \cong K_1$.
  Ha $k \ge 2$, hagyjunk el $G$-ből csúcsokat (és éleket) mindaddig, amíg egy csúcsokra minimális $k$-kromatikus $H \subseteq G$ részgráfot kapunk ($\chi(H) = k$, de bármely $v \in V(H)$-ra $\chi(H - v) < k$).
  - Minden $v \in V(H)$-nak legalább $k - 1$ **különböző szomszédja** kell legyen $H$-ban: ha ugyanis kevesebb volna, akkor $H - v$ optimális $(k - 1)$-színezésében $v$ kaphatna egy szabad színt a $k - 1$ közül, így $\chi(H) \le k - 1$ adódna (ellentmondás).
  - Tehát a $H$-beli egyszerű élek száma legalább $\frac{|V(H)|(k - 1)}{2}$. Mivel $H$ $k$-színezhető nem-triviálisan, $|V(H)| \ge k$; és ha $|V(H)| > k$ volna, akkor $e(H) \ge \frac{(k+1)(k-1)}{2} > \frac{k(k-1)}{2} = \binom{k}{2} = e(G)$ adódna, ami lehetetlen!
  - Ezért $|V(H)| = k$, minden $v \in V(H)$-nak pontosan $k - 1$ szomszédja van $H$-ban (azaz az összes másik csúcs), és $e(H) \ge \binom{k}{2} = e(G)$ miatt **az összes él $H$-ban van** (sem párhuzamos él, sem $H$-n kívüli él nem létezik).
  - Mivel $G$ összefüggő és $|V(H)| \ge 2$, nem lehet $H$-n kívüli izolált csúcs sem, következésképpen $V(G) = V(H)$ és **$G \cong K_k$**. $\blacksquare$

::: elmelet
**Elméleti háttér — minimális élszám és a $k$-kritikus csúcshalmaz.** Bár színezéssel rögtön látszik az $e(G) \ge \binom{\chi}{2}$ korlát, az egyenlőség jellemzéséhez vigyázni kell az „üres ágakra”: önmagában a színosztályok közti $1$-$1$ él létezéséből még *nem* azonnal triviális (bár igaz), hogy nincs többletcsúcs ugyanabban a színosztályban; a $k$-kritikus részgráf fokszám-korlátja ($\deg_H(v) \ge k - 1$) azonban azonnal és elegánsan lezárja a kérdést, akár párhuzamos élek megengedése mellett is!
:::

---

## 120. feladat

Határozd meg a következő gráfok kromatikus számát és élkromatikus számát!

a) a $K_n$ teljes gráf \qquad b) a $K_{n,m}$ teljes páros gráf \qquad c) a $C_n$ kör

d) a Petersen-gráf \qquad e) egy $20$ csúcsú fa \qquad f) egy $C_n$ kör egy átlóval

g) a $G$ gráf, ahol $V(G) = \{1, 2, \dots, 100\}$, és $ij \in E(G) \iff 0 < |i - j| \le 2$.

**Megoldás.**

- **a) $K_n$ ($n \ge 1$):**
  - $\chi(K_n) = \mathbf{n}$ (minden két csúcs szomszédos).
  - $\chi'(K_n) = \begin{cases} 0, & \text{ha } n = 1, \\ \mathbf{n - 1}, & \text{ha } n \text{ páros}, \\ \mathbf{n}, & \text{ha } n \ge 3 \text{ páratlan}. \end{cases}$
    *(Indoklás: páros $n$-re a reguláris $n$-szög szabályos $1$-faktorizációja — minden színosztály egy teljes párosítás — $(n-1)$ színt használ; páratlan $n$-re egy szín legfeljebb $\frac{n-1}{2}$ élt kaphat, ezért $\chi' \ge \frac{n(n-1)/2}{(n-1)/2} = n$, és $K_{n+1}$ $(n)$-színezéséből egy csúcs törlésével megvalósítható $n$ színnel.)*

- **b) $K_{n,m}$ ($n, m \ge 1$):**
  - $\chi(K_{n,m}) = \mathbf{2}$ (páros gráf, van benne él).
  - $\chi'(K_{n,m}) = \mathbf{\max(n, m)}$ (Kőnig tétele: minden páros gráfban $\chi'(G) = \Delta(G)$).

- **c) $C_n$ ($n \ge 3$):**
  - Ha $n$ páros: $\chi(C_n) = \mathbf{2}$, $\chi'(C_n) = \mathbf{2}$.
  - Ha $n$ páratlan: $\chi(C_n) = \mathbf{3}$, $\chi'(C_n) = \mathbf{3}$ (sem a csúcsok, sem az élek nem színezhetők $2$ színnel egy páratlan körön).

- **d) Petersen-gráf ($P$):**
  - $\chi(P) = \mathbf{3}$: van benne $5$-ös kör ($\chi \ge 3$), és például a külső $C_5$-re $(1, 2, 1, 2, 3)$, a megfelelő belső csúcsokra $(2, 3, 3, 1, 2)$ színezést adva minden él különböző végpontú.
  - $\chi'(P) = \mathbf{4}$: $\Delta(P) = 3$, tehát $\chi' \ge 3$. Ha $3$-élszínezhető volna, mindhárom színosztály egy $5$ élből álló teljes párosítás volna. A külső $o_1..o_5$ és belső $i_1..i_5$ $5$-ös köröket összekötő $5$ küllő mindegyike része valamely színnek; mindkét kör páratlan méretű ($5$ csúcs), így minden teljes párosítás **páratlan sok ($1, 3$ vagy $5$) küllőt** használ!
    - Ha egy színosztály mind az $5$ küllőt viszi, marad két különálló $C_5$, amik $2$ színnel már nem élszínezhetők!
    - Ha a három szín $(1, 1, 3)$ küllőt tartalmaz, akkor a $3$ küllős teljes párosítás két szomszédos $o_k, o_{k+1}$ csúcsát köti össze a külső körön (különben nem maradna párosítható $2$ külső csúcs), ami miatt a belső oldalon a két szabad maradék csúcs $i_k$ és $i_{k+1}$ kellene legyen — csakhogy $i_k$ és $i_{k+1}$ **nem** szomszédos az ötágú belső csillagban! Így $3$ szín lehetetlen.
    - $4$ szín elegendő: színezzük a külső $C_5$-öt $\{1, 2, 3\}$-mal, a belső $C_5$-öt is $\{1, 2, 3\}$-mal, és mind az $5$ küllőt a $4$-es színnel!

- **e) $20$ csúcsú fa ($T$):**
  - $\chi(T) = \mathbf{2}$ (minden $n \ge 2$ csúcsú fa páros és van éle).
  - $\chi'(T) = \mathbf{\Delta(T)}$ (a fa maximális fokszáma; értékét a fa alakja szabja meg $2 \le \Delta(T) \le 19$ között).

- **f) $C_n$ kör egy átlóval ($n \ge 4$):**
  - Legyen $u$ és $v$ az átló két végpontja; ezek a kört két diszjunkt útra vágják, amelyek hossza $p \ge 2$ és $q \ge 2$ ($p + q = n$).
  - $\chi(G)$: ha $n$ páratlan (vagy ha $n$ páros, de $p$ és $q$ **páratlan**, így az átló által létrehozott két kör páratlan), akkor $\chi = \mathbf{3}$; ha pedig $p$ és $q$ **páros** (pl. $C_4$ főátlóval? Vigyázat: $C_4$ átlója két háromszöget ad, mert $p=2, q=2 \implies p+1=3$ páratlan! Viszont $C_6$ szemközti átlója $p=3, q=3 \implies$ két $4$-es kör, páros!), vagyis **ha $p$ és $q$ egyaránt páratlan ($\ge 3$)**, akkor két páros kör keletkezik, tehát $G$ páros és $\chi = \mathbf{2}$, különben $\chi = \mathbf{3}$.
  - $\chi'(G) = \mathbf{3}$ mindig ($n \ge 4$)! Valóban: $\Delta(G) = 3 \implies \chi' \ge 3$; és a $3$-élszínezés mindig konstruálható: színezzük az $u-v$ átlót $3$-as színnel; az első $p$ élű $u-v$ utat színezzük $\{1, 2\}$-vel felváltva $u$-nál $1$-gyel indulva (így $v$-nél $c_1 \in \{1, 2\}$-vel ér véget); a második $q \ge 2$ élű $u-v$ utat $u$-nál $2$-vel indítjuk, $v$-nél pedig $c_2 = 3 - c_1$-gyel fejezzük be ($q$ párosnál egyszerű `2, 1, 2, 1, ...`; $q \ge 3$ páratlannál `2, 3, 1, 2, 1, ...` ha `1` kell a végére, ill. `2, 1, 3, 2, ...` ha `2`), elkerülve a $3$-ast az $u$ és $v$ végpontokban!

- **g) $V(G) = \{1, \dots, 100\}$, $ij \in E(G) \iff 0 < |i - j| \le 2$:**
  - $\chi(G) = \mathbf{3}$: az $\{1, 2, 3\}$ csúcsok háromszöget alkotnak ($\chi \ge 3$), és a $c(i) = i \bmod 3$ ($3$-as maradék szerinti) színezés jó, mert $|i - j| \in \{1, 2\}$ sosem ad azonos $3$-as maradékot.
  - $\chi'(G) = \mathbf{4}$: minden belső csúcs ($3 \le i \le 98$) foka $4$, tehát $\Delta(G) = 4 \implies \chi' \ge 4$. Másrészt az $\{i, i+1\}$ éleket felváltva $1, 2, 1, 2, \dots$ színekkel színezve, az $\{i, i+2\}$ élek két útját (páratlanok és párosok) pedig felváltva $3, 4, 3, 4, \dots$ színekkel színezve szabályos $4$-élszínezést kapunk!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  c1/.style={circle, draw=red!80!black, fill=red!20, inner sep=1.7pt, font=\tiny\bfseries},
  c2/.style={circle, draw=blue!80!black, fill=blue!20, inner sep=1.7pt, font=\tiny\bfseries},
  c3/.style={circle, draw=green!55!black, fill=green!20, inner sep=1.7pt, font=\tiny\bfseries}
]
  % d) Petersen 3-szinezese
  \begin{scope}[xshift=0cm, yshift=0.7cm]
    \node[c1] (o1) at (90:1.15) {1};
    \node[c2] (o2) at (18:1.15) {2};
    \node[c1] (o3) at (-54:1.15) {1};
    \node[c2] (o4) at (-126:1.15) {2};
    \node[c3] (o5) at (162:1.15) {3};
    \node[c2] (i1) at (90:0.52) {2};
    \node[c3] (i2) at (18:0.52) {3};
    \node[c3] (i3) at (-54:0.52) {3};
    \node[c1] (i4) at (-126:0.52) {1};
    \node[c2] (i5) at (162:0.52) {2};
    \draw[thick] (o1)--(o2)--(o3)--(o4)--(o5)--(o1);
    \draw[thick] (i1)--(i3)--(i5)--(i2)--(i4)--(i1);
    \foreach \k in {1,...,5} { \draw[thick] (o\k)--(i\k); }
    \node at (0, -1.6) {\scriptsize \textbf{d)} Petersen: $\chi=3, \chi'=4$};
  \end{scope}

  % g) Tavolsag <= 2 graf
  \begin{scope}[xshift=4.2cm, yshift=0.7cm]
    \node[c1] (v1) at (0, 0) {1};
    \node[c2] (v2) at (1.1, 0) {2};
    \node[c3] (v3) at (2.2, 0) {3};
    \node[c1] (v4) at (3.3, 0) {4};
    \node[c2] (v5) at (4.4, 0) {5};
    \node[c3] (v6) at (5.5, 0) {6};
    \node[font=\small] at (6.3, 0) {$\dots$};
    \draw[very thick, red!80!black] (v1) -- node[below, font=\tiny] {1} (v2);
    \draw[very thick, blue!80!black] (v2) -- node[below, font=\tiny] {2} (v3);
    \draw[very thick, red!80!black] (v3) -- node[below, font=\tiny] {1} (v4);
    \draw[very thick, blue!80!black] (v4) -- node[below, font=\tiny] {2} (v5);
    \draw[very thick, red!80!black] (v5) -- node[below, font=\tiny] {1} (v6);
    \draw[thick, green!55!black] (v1) to[bend left=38] node[above, font=\tiny] {3} (v3);
    \draw[thick, orange!85!black] (v3) to[bend left=38] node[above, font=\tiny] {4} (v5);
    \draw[thick, green!55!black] (v2) to[bend right=38] node[below, font=\tiny] {3} (v4);
    \draw[thick, orange!85!black] (v4) to[bend right=38] node[below, font=\tiny] {4} (v6);
    \node at (3.0, -1.6) {\scriptsize \textbf{g)} $0 < |i-j| \le 2$: $\chi=3$ (csúcsok $\bmod 3$), $\chi'=4$ (élszínek $1..4$)};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Vizing-osztályozás és páros gráfok.** A Vizing-tétel szerint minden egyszerű gráfra $\Delta(G) \le \chi'(G) \le \Delta(G) + 1$. Kőnig tétele garantálja, hogy a páros gráfok (mint a $K_{n,m}$, a páros $C_n$ és a fák) mind az alsó határon ($\chi' = \Delta$) vannak, míg a nem-bipartit Petersen-gráf és a páratlan $K_{2k+1}$, $C_{2k+1}$ esetek elérik a $\Delta + 1$ felső határt.
:::

---

## 121. feladat

a) Mutass végtelen sok $n$-re olyan $n$ csúcsú, $n$ élű gráfot, amely nem síkbarajzolható!
b) Mutasd meg, hogy minden $n$ csúcsú, $n$ élű összefüggő gráf síkbarajzolható!
c) Mutass végtelen sok $n$-re olyan $n$ csúcsú, $n + 3$ élű, összefüggő gráfot, amely nem síkbarajzolható!

**Megoldás.**

- **a)** Nem összefüggő gráfnál szabadon tehetünk be izolált csúcsokat és egy egy-egy élű erdőt egy nem síkbarajzolható komponens mellé: például minden $n \ge 9$-re vegyük a $K_{3,3}$-at ($6$ csúcs, $9$ él), és egészítsük ki a maradék $n - 6$ csúcs között egy $n - 8$ csúcsú úttal ($n - 9$ él) meg $2$ izolált csúccsal! Így a csúcsok száma $6 + (n - 6) = n$, az élek száma $9 + (n - 9) = n$, és $K_{3,3}$ részgráfja miatt nem síkbarajzolható!
- **b)** Ha egy $G$ gráf összefüggő, $n$ csúcsú és $n$ élű, akkor egy feszítőfája $n - 1$ élből áll, vagyis $G$ egy feszítőfa $+$ egyetlen további él. Ezért $G$-ben **pontosan egyetlen kör** van (ez lehetséges hurokél vagy $2$-es kör multigráfban, illetve $\ge 3$ hosszú egyszerű kör egyszerű gráfban). Egy kört nyilván le lehet rajzolni a síkban konvex sokszögként (keresztezés nélkül), az ebben a körben nem szereplő többi élet (amelyek a kör csúcsaihoz kifelé ágazó fák) pedig a kör külső (végtelen) tartományába egymástól elszeparálva keresztezés nélkül lerajzolhatók! (Másképp: egy $K_5$ vagy $K_{3,3}$ felosztásában legalább $4$ független kör van, azaz $e - n \ge 3$, míg itt $e - n = 0$.) $\blacksquare$
- **c)** Minden $n \ge 6$ esetén vegyük a $K_{3,3}$ gráfot ($6$ csúcs, $9$ él, összefüggő), és az egyik csúcsára láncoljunk fel egy $(n - 6)$ csúcsú „farkat” (utat), vagyis $n - 6$ új csúcsot és $n - 6$ új élt. Így:
  - a csúcsok száma $6 + (n - 6) = n$,
  - az élek száma $9 + (n - 6) = n + 3$,
  - a gráf összefüggő, és tartalmazza a $K_{3,3}$-at, tehát nem síkbarajzolható! $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.88,
  pt/.style={circle, draw=black, fill=white, inner sep=1.6pt, thick}
]
  % a) K3,3 + ut + 2 izolalt
  \begin{scope}[xshift=0cm]
    \foreach \i in {1,2,3} {
      \node[pt] (a\i) at (\i*0.7-0.7, 1.0) {};
      \node[pt] (b\i) at (\i*0.7-0.7, 0.0) {};
    }
    \foreach \i in {1,2,3} { \foreach \j in {1,2,3} { \draw (a\i)--(b\j); } }
    \node[pt] (p1) at (2.1, 0.8) {}; \node[pt] (p2) at (2.8, 0.8) {}; \draw (p1)--(p2);
    \node[pt] at (2.1, 0.1) {}; \node[pt] at (2.8, 0.1) {};
    \node at (1.4, -0.65) {\scriptsize \textbf{a)} $K_{3,3} \cup P_{n-8} \cup 2K_1$ ($e=n$)};
  \end{scope}

  % b) Egykoros osszefuggo graf (sikbarajzolhato)
  \begin{scope}[xshift=5.3cm, yshift=0.5cm]
    \foreach \i/\ang in {1/90, 2/18, 3/-54, 4/-126, 5/162} {
      \node[pt] (c\i) at (\ang:0.7) {};
    }
    \draw[very thick, blue!80!black] (c1)--(c2)--(c3)--(c4)--(c5)--(c1);
    \node[pt] (t1) at (-0.9, 1.1) {}; \node[pt] (t2) at (0.9, 1.1) {};
    \node[pt] (t3) at (1.4, 0.2) {}; \node[pt] (t4) at (1.4, -0.5) {};
    \draw (c1)--(t1); \draw (c1)--(t2); \draw (c2)--(t3)--(t4);
    \node at (0.2, -1.15) {\scriptsize \textbf{b)} Egyetlen kör + fák ($e=n$, síkgráf)};
  \end{scope}

  % c) K3,3 + farok (e = n+3)
  \begin{scope}[xshift=9.2cm]
    \foreach \i in {1,2,3} {
      \node[pt] (ca\i) at (\i*0.7-0.7, 1.0) {};
      \node[pt] (cb\i) at (\i*0.7-0.7, 0.0) {};
    }
    \foreach \i in {1,2,3} { \foreach \j in {1,2,3} { \draw (ca\i)--(cb\j); } }
    \node[pt] (t1) at (2.1, 0.5) {};
    \node[pt] (t2) at (2.8, 0.5) {};
    \node[pt] (t3) at (3.5, 0.5) {};
    \draw[thick] (ca3)--(t1)--(t2)--(t3);
    \node at (1.75, -0.65) {\scriptsize \textbf{c)} $K_{3,3}$ + út-farok ($e=n+3$)};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — körmélység ($e - n + c$) és síkbarajzolhatóság.** Egy $n$ csúcsú összefüggő gráf esetén $e - n + 1$ a feszítőfán felüli élek száma (a körtér dimenziója). Mivel mind a $K_{3,3}$ ($9 - 6 + 1 = 4$), mind a $K_5$ ($10 - 5 + 1 = 6$) legalább $4$-dimenziós körtérrel bír, összefüggő nem síkbarajzolható gráfnak szükségképpen legalább $n + 3$ éle kell legyen! Ez mutatja, hogy a **c)** részben az $n + 3$ küszöb teljesen éles.
:::

---

## 122. feladat

A $K_{7,7}$ teljes páros gráf élhalmazát két részre osztottuk. Lehetséges-e, hogy mindkét rész síkbarajzolható gráfot határoz meg?

**Megoldás.**

**Nem lehetséges!**

A $K_{7,7}$ gráfnak $n = 7 + 7 = 14$ csúcsa és $e = 7 \cdot 7 = 49$ éle van. Ha élhalmazát felbontjuk két részre ($E_1 \sqcup E_2 = E(K_{7,7})$), akkor a $G_1 = (V, E_1)$ és $G_2 = (V, E_2)$ részgráfok egyaránt $n = 14$ csúcsú, egyszerű, **páros** gráfok.

A **112. b)** feladatban bizonyított élkorlát szerint minden $n = 14$ csúcsú, egyszerű, páros síkgráfnak legfeljebb
$$2n - 4 = 2 \cdot 14 - 4 = 24$$
éle lehet! Tehát ha mind $G_1$, mind $G_2$ síkbarajzolható volna, akkor az összes élszám legfeljebb
$$|E_1| + |E_2| \le 24 + 24 = 48$$
lehetne — ez azonban ellentmond annak, hogy $K_{7,7}$-nek $49$ éle van ($49 > 48$). $\blacksquare$

::: elmelet
**Elméleti háttér — a gráf „vastagsága” ($\theta$).** Egy gráf *vastagsága* a minimális számú síkbarajzolható részgráf száma, amelyek uniója kiadja a gráfot. A fenti becslés azt mutatja, hogy $\theta(K_{7,7}) \ge \left\lceil \frac{49}{24} \right\rceil = 3$ (holott $\theta(K_{6,6}) = 2$ még teljesülhet és valóban igaz is!).
:::

---

## 123. feladat

Igazold, hogy ha egy összefüggő, síkbarajzolt gráfban minden fokszám páros, akkor a tartományai kiszínezhetők sakktáblaszerűen két színnel úgy, hogy az élben szomszédos tartományok színe különböző legyen!

**Megoldás.**

Kétféleképpen is könnyen igazolhatjuk:

**1. megoldás (duális gráffal és a 116. feladattal):**
Tekintsük a síkbarajzolt $G$ gráf $G^*$ duális gráfját!
- Mivel $G$ összefüggő és minden csúcsa páros fokú, $G$-ben nincs híd (minden él benne van egy zárt Euler-vonalban, azaz körön), ezért $G$ minden élének két különböző tartomány van a két oldalán — következésképpen **$G^*$ hurokélmentes** (síkbarajzolt összefüggő gráf).
- A $G^*$ minden tartománya $G$ egy-egy csúcsát veszi körül, és a tartomány határhossza $G^*$-ban pontosan a körülzárt $G$-beli csúcs fokszáma — tehát **$G^*$ minden tartományának határhossza páros**!
- A **116. feladat** állítását alkalmazva a $G^*$ síkgráfra: $G^*$ csúcsai (amelyek éppen $G$ tartományainak felelnek meg!) szabályosan kiszínezhetők $2$ színnel, azaz $G$ két szomszédos (közös élen osztozó) tartománya mindig eltérő színt kap! $\blacksquare$

**2. megoldás (közvetlen paritásérveléssel):**
Mivel $G$ összefüggő és minden csúcsának foka páros, az élei felbonthatók véges sok zárt kör élhalmazára (Euler-körsétából induktív körleválasztással). Minden egyszerű kör sakktáblaszerűen $2$-színezi a síkot (a belseje sötét, külseje világos), több szuperponált kör színezését pedig minden pontban „összeadjuk” modulo $2$ (ahányszor páratlan sok kör belsejében van a tartomány, az legyen fekete, ahányszor páros sokban, az fehér). Egy $e$ élen átlépve pontosan azon egyetlen kör belsejéből lépünk ki vagy be, amelyik $e$-t tartalmazza, így az átlépett tartományok színe garantáltan megváltozik! $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  \fill[black!18] (-1.8, 0) -- (0, 1.3) -- (0, -1.3) -- cycle;
  \fill[black!18] (1.8, 0) -- (0, 1.3) -- (0, -1.3) -- cycle;
  \fill[white] (-0.7, 0) -- (0, 0.55) -- (0.7, 0) -- (0, -0.55) -- cycle;
  \draw[very thick] (-1.8, 0) -- (0, 1.3) -- (1.8, 0) -- (0, -1.3) -- cycle;
  \draw[very thick] (-0.7, 0) -- (0, 0.55) -- (0.7, 0) -- (0, -0.55) -- cycle;
  \draw[very thick] (0, 1.3) -- (0, 0.55);
  \draw[very thick] (0, -1.3) -- (0, -0.55);
  \node[pt] at (-1.8, 0) {}; \node[pt] at (1.8, 0) {};
  \node[pt] at (0, 1.3) {}; \node[pt] at (0, -1.3) {};
  \node[pt] at (-0.7, 0) {}; \node[pt] at (0.7, 0) {};
  \node[pt] at (0, 0.55) {}; \node[pt] at (0, -0.55) {};
  \node at (0, -1.75) {\scriptsize Minden csúcs páros fokú ($2$ vagy $4$) $\implies$ a tartományok sakktáblaszerűen $2$-színezhetők};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Euler-gráfok és tartomány-kétszínezés.** Míg tetszőleges síkgráf tartományainak (térképek országainak) színezéséhez $4$ szín kell, addig az Euler-síkgráfok (minden fokszám páros) duálisai mindig párosak, így már **2 szín** is elegendő a sakktáblaszerű tartományszínezéshez!
:::

---

## 124. feladat (házi feladat)

A $K_4$, $K_7$, $K_{4,5}$ és $K_{7,2}$ gráfok közül melyek síkbarajzolhatók?

**Megoldás.**

- **$K_4$: Síkbarajzolható.** (Például egy háromszög és a közepén lévő negyedik csúcs a három csúccsal összekötve.)
- **$K_7$: Nem síkbarajzolható.** ($n = 7$, $e = \binom{7}{2} = 21 > 3 \cdot 7 - 6 = 15$, és tartalmaz $K_5$-öt.)
- **$K_{4,5}$: Nem síkbarajzolható.** ($n = 9$, páros egyszerű gráfként $e = 4 \cdot 5 = 20 > 2 \cdot 9 - 4 = 14$, és tartalmaz $K_{3,3}$-at.)
- **$K_{7,2}$: Síkbarajzolható!** ($n = 9, e = 14 = 2 \cdot 9 - 4$ még éppen teljesül, és könnyen lerajzolható keresztezés nélkül: helyezzük a $2$ csúcsú osztályt egy függőleges oszlop aljára és tetejére, a $7$ csúcsú osztály csúcsait pedig közöttük vízszintes sorba, majd húzzuk be mindegyikhez a két-két szakaszt!)

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.82,
  pt/.style={circle, draw=black, fill=black, inner sep=1.7pt}
]
  \node[pt] (a1) at (0, 1.3) {};
  \node[pt] (a2) at (0, -1.3) {};
  \foreach \k in {-3,-2,-1,0,1,2,3} {
    \node[pt] (b\k) at (\k*0.85, 0) {};
    \draw (a1) -- (b\k) -- (a2);
  }
  \node at (0, -1.8) {\scriptsize A $K_{7,2}$ keresztezésmentes síkrajza};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — a $K_{n,2}$ család síkbarajzolhatósága.** Minden $K_{2, n}$ teljes páros gráf síkbarajzolható bármilyen nagy $n$-re (a fenti „lampion”-elrendezés miatt), hiszen $K_{3,3}$-hoz legalább mindkét osztályban $3$-$3$ csúcs kell!
:::

---

## 125. feladat (házi feladat)

Egy egyszerű gráf tartalmaz három különböző, páronként éldiszjunkt feszítőfát. Mutasd meg, hogy van olyan részgráfja, amely a $K_5$ vagy a $K_{3,3}$ soros bővítése!

**Megoldás.**

Jelölje $n$ a $G$ egyszerű gráf csúcsainak számát. Mindhárom feszítőfának $n - 1$ éle van, és páronként éldiszjunktak, ezért
$$e(G) \ge 3(n - 1) = 3n - 3.$$

Továbbá mivel a fák *különbözőek* és *éldiszjunktak*, nem lehet $n = 1$ (egy csúcson csak egyetlen üres fa van, nem három különböző) és $n \in \{2, 3, 4, 5\}$ esetén egy egyszerű gráfnak összesen csak $\binom{n}{2}$ éle lehet, márpedig
$$\binom{n}{2} \ge 3n - 3 \iff n(n - 1) \ge 6(n - 1) \iff n \ge 6 \quad (n \ge 2\text{-re}).$$
Tehát szükségképpen **$n \ge 6 \ge 3$**, és
$$e(G) \ge 3n - 3 > 3n - 6.$$
Az élszámbecslés ($e \le 3n - 6$) ellentmondása miatt $G$ **nem síkbarajzolható**, így **Kuratowski tétele** szerint szükségképpen van olyan részgráfja, amely a $K_5$ vagy a $K_{3,3}$ soros bővítése! $\blacksquare$

::: elmelet
**Elméleti háttér — arboricitás és síkbarajzolhatóság.** Egy gráf *arboricitása* a legkevesebb erdő száma, amire az élhalmaza felbontható; síkgráfra az $e \le 3n - 6$ korlátból következik (Nash–Williams tétele nyomán is), hogy minden síkgráf élhalmaza felbontható legfeljebb **3** erdőre, viszont soha nem tartalmazhat $3$ teljes feszítőfát egyszerre (mert $3(n-1) > 3n - 6$).
:::

---

## 126. feladat (házi feladat)

Egy egyszerű, $n$ csúcsú síkgráf valamennyi csúcsa egy közös tartomány határán fekszik. Legfeljebb hány éle, illetve hány tartománya lehet a gráfnak?

**Megoldás.**

*(Az ilyen síkgráfokat **külsíkgráfoknak** nevezzük; $n \le 2$ esetén az eredmény triviális: $n=1$-re $e=0, t=1$, $n=2$-re $e \le 1, t=1$. Tekintsük az $n \ge 3$ esetet!)*

1. **Legfeljebb hány éle lehet?**
   Mivel $G$ valamennyi csúcsa egyetlen közös $T$ tartomány (amelyet a 114. feladat szerint akár a végtelen külső tartománynak is választhatunk) határán fekszik, elhelyezhetünk a $T$ tartomány *belsejében* egy új $v_0$ csúcsot, és $v_0$-t egymást nem metsző görbékkel (a $T$-n belül haladva) összeköthetjük mind az $n$ eredeti csúccsal!
   Az így kapott $G'$ gráf $n + 1 \ge 4$ csúcsú, **egyszerű síkgráf**, amelynek élszáma $e(G) + n$. Az élszámbecslés szerint:
   $$e(G) + n \le 3(n + 1) - 6 = 3n - 3 \implies \mathbf{e(G) \le 2n - 3} \qquad (n \ge 3).$$
   Ez az élszám megvalósítható: egy konvex $n$-szög ($n$ él) bármely háromszögelésében ($n - 3$ egymást nem metsző belső átló) összesen $n + (n - 3) = 2n - 3$ él van, és minden csúcs a külső tartomány határán fekszik!

2. **Hány tartománya ($t$) lehet?**
   - **Legfeljebb $n - 1$ tartománya lehet ($n \ge 3$):** Ha $G$ nem összefüggő ($c$ komponens), a közös külső tartományon belül húzott $c - 1$ éllel összeköthetjük a komponenseket úgy, hogy ez az új élhalmaz hidakat képezve *nem bont fel tartományt* (a tartományok $t$ száma változatlan marad!), miközben az $e$ élszám csak nőhet ($e' \le 2n - 3$). Ezért az összefüggő gráfra alkalmazva az Euler-formulát:
     $$t = e' - n + 2 \le (2n - 3) - n + 2 = \mathbf{n - 1}.$$
     *(Ezt pontosan az előbbi háromszögelt $n$-szög éri el: $n - 2$ belső háromszög + $1$ külső tartomány $= n - 1$ tartomány.)*
   - *Megvalósítható tartományszámok:* $1 \le t \le n - 1$ közül **bármelyik** előáll (például $t = 1$-re egy fa vagy az üres gráf, $t = k$-ra $1 \le k \le n - 2$ belső átló húzása a $C_n$ körbe, ami $k + 1$ tartományt ad, így végül $t \in \{1, 2, \dots, n - 1\}$).

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.85,
  pt/.style={circle, draw=black, fill=black, inner sep=1.6pt}
]
  \begin{scope}[xshift=-2.8cm]
    \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
      \node[pt] (a\i) at (\ang:1.2) {};
    }
    \draw[thick] (a1) -- (a2) -- (a3) -- (a4) -- (a5) -- (a6) -- (a1);
    \draw[thick] (a1) -- (a3) -- (a5) -- (a1);
    \node at (0, -1.7) {\scriptsize Maximális külsíkgráf ($n=6$): $e=9, t=5$};
  \end{scope}
  \begin{scope}[xshift=2.8cm]
    \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
      \node[pt] (b\i) at (\ang:1.2) {};
    }
    \node[pt, fill=white, thick, label=right:{\tiny $v_0$}] (v0) at (1.95, 0.9) {};
    \draw[thick] (b1) -- (b2) -- (b3) -- (b4) -- (b5) -- (b6) -- (b1);
    \draw[thick] (b1) -- (b3) -- (b5) -- (b1);
    \draw[dashed, black!70] (v0) -- (b1); \draw[dashed, black!70] (v0) -- (b2);
    \draw[dashed, black!70] (v0) to[out=-65, in=10] (b3);
    \draw[dashed, black!70] (v0) to[out=-50, in=-20, looseness=1.35] (b4);
    \draw[dashed, black!70] (v0) to[out=-30, in=-110, looseness=1.7] (b5);
    \draw[dashed, black!70] (v0) to[out=135, in=105, looseness=1.35] (b6);
    \node at (0.3, -1.7) {\scriptsize A $v_0$ csúcs bekötése a külső tartományon át};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — külsíkgráfok ($e \le 2n - 3$ és $3$-színezhetőség).** Az olyan síkgráfokat, amelyek lerajzolhatók úgy, hogy minden csúcs a külső tartomány határára essen, **külsíkgráfoknak** nevezzük. Ezeknél az élszám-korlát a síkgráfok $3n - 6$-jánál szigorúbb: $2n - 3$ (és mindig van bennük legfeljebb $2$-edfokú csúcs, ezért minden külsíkgráf $3$ színnel csúcsszínezhető). A $v_0$ segédcsúcs beillesztése a leggyorsabb bizonyítás, mert $e + n \le 3(n+1) - 6$ azonnal kiadja a felső határt!
:::

# Kombinatorika 1 – 8. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Gráfparaméterek ($G = (V, E)$, $n = |V(G)|$):**
  - $\chi(G)$ (**kromatikus szám**): a csúcsok jó színezéséhez szükséges színek minimális száma.
  - $\chi'(G)$ (**élkromatikus szám**): az élek jó színezéséhez szükséges színek minimális száma.
  - $\omega(G)$ (**klikkszám**): a legnagyobb teljes részgráf ($K_k$) csúcsainak száma.
  - $\alpha(G)$ (**függetlenségi szám**): a páronként nem szomszédos (független) csúcsok maximális száma.
  - $\tau(G)$ (**lefogó csúcsok minimális száma**): a legkisebb olyan $T \subseteq V$ halmaz mérete, amely a gráf minden éléből tartalmaz legalább egy végpontot.
  - $\nu(G)$ (**párosítási szám / független élek maximális száma**): a páronként közös végpont nélküli élek (párosítás) maximális mérete.
  - $\varrho(G)$ (**lefogó élek minimális száma**): a legkisebb olyan $F \subseteq E$ élhalmaz mérete, amely a gráf minden csúcsát lefedi (csak izolált csúcs nélküli gráfra értelmezett).
- **Gallai-tételek:** Minden $n$ csúcsú gráfra $\alpha(G) + \tau(G) = n$, és ha $G$-ben nincs izolált csúcs, akkor $\nu(G) + \varrho(G) = n$.
- **Kőnig-tétel:** Minden páros gráfban $\nu(G) = \tau(G)$ (és ha nincs izolált csúcs, $\alpha(G) = \varrho(G)$), továbbá $\chi'(G) = \Delta(G)$.
- **Hall- és Frobenius-tétel:** Az $(A, B)$ osztályú páros gráfban pontosan akkor van $A$-t fedő párosítás, ha minden $X \subseteq A$-ra $|N(X)| \ge |X|$ (**Hall-feltétel**); teljes párosítás pedig pontosan akkor van, ha $|A| = |B|$ és teljesül a Hall-feltétel.
- **Tutte-tétel:** Egy $G$ gráfban pontosan akkor van teljes párosítás, ha minden $X \subseteq V(G)$ csúcshalmazra a $G - X$ gráf páratlan csúcsszámú komponenseinek száma legfeljebb $|X|$, azaz $c_{\mathrm{ptl}}(X) \le |X|$.

---

## 127. feladat

Legyen a $G$ gráf csúcshalmaza $\{1, 2, \dots, 88\}$. Az $i$ és $j$ csúcsok pontosan akkor szomszédosak, ha $0 < |i - j| \le 2$. Határozd meg a $\chi(G)$, $\chi'(G)$, $\omega(G)$, $\nu(G)$, $\tau(G)$, $\varrho(G)$ és $\alpha(G)$ gráfparaméterek értékét. Indokolj!

**Megoldás.**

A gráf csúcsainak száma $n = |V(G)| = 88$, és nincs benne izolált csúcs.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  c1/.style={circle, draw=red!80!black, fill=red!20, inner sep=1.8pt, font=\scriptsize\bfseries},
  c2/.style={circle, draw=blue!80!black, fill=blue!18, inner sep=1.8pt, font=\scriptsize},
  c3/.style={circle, draw=green!55!black, fill=green!18, inner sep=1.8pt, font=\scriptsize}
]
  \node[c1] (v1) at (0, 0) {1};
  \node[c2] (v2) at (1.2, 0) {2};
  \node[c3] (v3) at (2.4, 0) {3};
  \node[c1] (v4) at (3.6, 0) {4};
  \node[c2] (v5) at (4.8, 0) {5};
  \node[c3] (v6) at (6.0, 0) {6};
  \node[font=\small] (dots) at (7.1, 0) {$\dots$};
  \node[c3] (v87) at (8.2, 0) {87};
  \node[c1] (v88) at (9.4, 0) {88};

  \draw[very thick, red!80!black] (v1) -- (v2);
  \draw[thick, black!60] (v2) -- (v3);
  \draw[very thick, red!80!black] (v3) -- (v4);
  \draw[thick, black!60] (v4) -- (v5);
  \draw[very thick, red!80!black] (v5) -- (v6);
  \draw[very thick, red!80!black] (v87) -- (v88);

  \draw[thick, black!55] (v1) to[bend left=35] (v3);
  \draw[thick, black!55] (v3) to[bend left=35] (v5);
  \draw[thick, black!55] (v2) to[bend right=35] (v4);
  \draw[thick, black!55] (v4) to[bend right=35] (v6);

  \draw[rounded corners=5pt, dashed, blue!70!black] (-0.4, -0.55) rectangle (2.8, 0.65);
  \draw[rounded corners=5pt, dashed, blue!70!black] (3.2, -0.55) rectangle (6.4, 0.65);
  \node[font=\tiny, blue!75!black] at (1.2, -0.82) {$K_3$ blokk};
  \node[font=\tiny, blue!75!black] at (4.8, -0.82) {$K_3$ blokk};
\end{tikzpicture}
\end{adjustbox}
\end{center}

1. **Klikkszám ($\omega(G) = \mathbf{3}$):**
   - Bármely három egymást követő szám (pl. $\{1, 2, 3\}$) páronként legfeljebb $2$ különbségű, így háromszöget ($K_3$) alkot $\implies \omega(G) \ge 3$.
   - Ha kiválasztunk $4$ különböző csúcsot, $i_1 < i_2 < i_3 < i_4$, akkor $i_4 - i_1 \ge 3 > 2$, tehát $i_1$ és $i_4$ nem szomszédosak $\implies$ nincs $K_4$, vagyis $\omega(G) = \mathbf{3}$.

2. **Kromatikus szám ($\chi(G) = \mathbf{3}$):**
   - Mivel $\omega(G) = 3$, szükséges legalább $3$ szín: $\chi(G) \ge \omega(G) = 3$.
   - A $c(i) = (i \bmod 3) \in \{0, 1, 2\}$ színezés szabályos $3$-színezés, mert ha $0 < |i - j| \le 2$, akkor $i - j$ nem osztható $3$-mal, így $c(i) \neq c(j)$. Tehát $\chi(G) = \mathbf{3}$.

3. **Élkromatikus szám ($\chi'(G) = \mathbf{4}$):**
   - Minden $3 \le i \le 86$ belső csúcsnak $4$ szomszédja van ($i-2, i-1, i+1, i+2$), így a maximális fokszám $\Delta(G) = 4 \implies \chi'(G) \ge \Delta(G) = 4$.
   - Az élek $4$ színnel kiszínezhetők $3$ él-diszjunkt útra bontva:
     - az $\{i, i+1\}$ ($i = 1, \dots, 87$) út éleit felváltva az $1$-es és $2$-es színnel,
     - a páratlan csúcsok $\{1, 3\}, \{3, 5\}, \dots, \{85, 87\}$ útjának éleit felváltva a $3$-as és $4$-es színnel,
     - a páros csúcsok $\{2, 4\}, \{4, 6\}, \dots, \{86, 88\}$ útjának éleit szintén felváltva a $3$-as és $4$-es színnel színezzük.
     Így $\chi'(G) = \mathbf{4}$.

4. **Párosítási szám ($\nu(G) = \mathbf{44}$):**
   - Mivel $n = 88$, bármely párosítás legfeljebb $\lfloor 88/2 \rfloor = 44$ élt tartalmazhat ($\nu(G) \le 44$).
   - Az $M = \{\{1, 2\}, \{3, 4\}, \dots, \{87, 88\}\}$ élhalmaz $44$ darab páronként csúcsdiszjunkt élből áll (teljes párosítás), így $\nu(G) = \mathbf{44}$.

5. **Lefogó élek minimális száma ($\varrho(G) = \mathbf{44}$):**
   - A második Gallai-tétel szerint $\nu(G) + \varrho(G) = n = 88$, ahonnan $\varrho(G) = 88 - 44 = \mathbf{44}$. (Ugyanaz a $44$ élű teljes párosítás minden csúcsot lefed, és egy él legfeljebb $2$ csúcsot fedhet, így $\varrho(G) \ge 88/2 = 44$.)

6. **Függetlenségi szám ($\alpha(G) = \mathbf{30}$):**
   - Osszuk a $\{1, 2, \dots, 88\}$ csúcshalmazt $29$ darab hármas blokkra és egyetlen maradék csúcsra ($88 = 29 \cdot 3 + 1$):
     $$B_k = \{3k - 2, 3k - 1, 3k\} \quad (k = 1, \dots, 29), \qquad B_{30} = \{88\}.$$
     Mivel minden $B_k$ ($1 \le k \le 29$) egy $K_3$ klikk, bármely független csúcshalmaz minden $B_k$-ból legfeljebb $1$ csúcsot tartalmazhat, és $B_{30}$-ból is legfeljebb $1$-et, így $\alpha(G) \le 29 + 1 = 30$.
   - Másrészt az $I = \{1, 4, 7, \dots, 85, 88\} = \{3k + 1 : 0 \le k \le 29\}$ halmaz pontosan $30$ elemű, és bármely két elemének különbsége legalább $3 > 2$, tehát független! Így $\alpha(G) = \mathbf{30}$.

7. **Lefogó csúcsok minimális száma ($\tau(G) = \mathbf{58}$):**
   - Az első Gallai-tétel szerint $\alpha(G) + \tau(G) = n = 88$, ahonnan $\tau(G) = 88 - 30 = \mathbf{58}$. (Közvetlenül: a $29$ darab diszjunkt $B_k$ háromszög mindegyikének éleit csak legalább $2$-$2$ csúccsal lehet lefogni, így $\tau(G) \ge 29 \cdot 2 = 58$, és a $V(G) \setminus I$ halmaz $58$ csúcsa minden élt lefog.)

**Összefoglalva:** $\chi(G) = 3$, $\chi'(G) = 4$, $\omega(G) = 3$, $\nu(G) = 44$, $\tau(G) = 58$, $\varrho(G) = 44$, $\alpha(G) = 30$.

::: elmelet
**Elméleti háttér — a hét gráfparaméter meghatározásának sémája.** Egy konkrét gráfnál minden paraméterhez érdemes **alsó és felső becslést** adni: $\omega$ és $\chi$ egymást szorítja ($\omega \le \chi$, és egy $k$-színezés $\chi \le k$-t ad); $\chi'$-t a $\Delta \le \chi'$ korlát és egy konkrét élszínezés; $\nu$-t és $\alpha$-t egy konkrét párosítás, illetve klikk-felbontás ($V = \bigsqcup B_k \implies \alpha \le \sum \alpha(G[B_k])$); végül $\tau = n - \alpha$ és $\varrho = n - \nu$ a két Gallai-tételből azonnal adódik.
:::

---

## 128. feladat

Határozd meg az $\alpha(\overline{C_n})$, $\nu(\overline{C_n})$, $\tau(\overline{C_n})$, $\varrho(\overline{C_n})$ értékeket. Itt $\overline{C_n}$ az $n$ hosszúságú kör komplementerét jelöli.

**Megoldás.**

Jelölje a $C_n$ kör csúcsait sorban $1, 2, \dots, n$ ($n \ge 3$).

**Speciális eset ($n = 3$):** A $C_3 = K_3$ komplementere a $\overline{C_3} = \overline{K_3}$ üres gráf ($3$ izolált csúcs, $0$ él). Erre:
$$\alpha(\overline{C_3}) = \mathbf{3}, \qquad \nu(\overline{C_3}) = \mathbf{0}, \qquad \tau(\overline{C_3}) = \mathbf{0}, \qquad \varrho(\overline{C_3}) \text{ \textbf{nem értelmezett} (izolált csúcsok miatt)}.$$

**Általános eset ($n \ge 4$):** Ekkor $\overline{C_n}$ minden csúcsának foka $n - 3 \ge 1$, tehát nincs izolált csúcs.

1. **$\alpha(\overline{C_n}) = \mathbf{2}$ ($n \ge 4$):**
   Egy csúcshalmaz pontosan akkor független $\overline{C_n}$-ben, ha teljes részgráfot (klikket) feszít $C_n$-ben, vagyis $\alpha(\overline{C_n}) = \omega(C_n)$. Mivel $n \ge 4$ esetén a $C_n$ körben van él, de nincs háromszög ($K_3$), ezért $\omega(C_n) = 2$, így **$\alpha(\overline{C_n}) = 2$**.

2. **$\tau(\overline{C_n}) = \mathbf{n - 2}$ ($n \ge 4$):**
   Az első Gallai-tétel ($\alpha + \tau = n$) alapján:
   $$\tau(\overline{C_n}) = n - \alpha(\overline{C_n}) = \mathbf{n - 2}.$$

3. **$\nu(\overline{C_n}) = \mathbf{\lfloor n/2 \rfloor}$ ($n \ge 4$):**
   - Bármely $n$ csúcsú gráfban $\nu \le \lfloor n/2 \rfloor$.
   - Megmutatjuk, hogy $k = \lfloor n/2 \rfloor \ge 2$ darab független él (főátló) mindig kiválasztható $\overline{C_n}$-ben:
     $$M = \big\{\{1, k+1\},\ \{2, k+2\},\ \dots,\ \{k, 2k\}\big\}.$$
     Ez a $k = \lfloor n/2 \rfloor$ darab él páronként diszjunkt (az $1, 2, \dots, 2k$ csúcsokat fedi le), és mindegyikük valóban éle $\overline{C_n}$-nek, mert a két végpont távolsága a $C_n$ körön $\min(k, n - k) \ge 2$ (hiszen $n \ge 4 \implies k = \lfloor n/2 \rfloor \ge 2$ és $n - k = \lceil n/2 \rceil \ge 2$, tehát nem szomszédosak $C_n$-ben).
     Ezért **$\nu(\overline{C_n}) = \lfloor n/2 \rfloor$**.

4. **$\varrho(\overline{C_n}) = \mathbf{\lceil n/2 \rceil}$ ($n \ge 4$):**
   Mivel $n \ge 4$-re nincs izolált csúcs, a második Gallai-tétel ($\nu + \varrho = n$) szerint:
   $$\varrho(\overline{C_n}) = n - \nu(\overline{C_n}) = n - \lfloor n/2 \rfloor = \mathbf{\lceil n/2 \rceil}.$$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick}
]
  % C4 komplementere (n=4)
  \begin{scope}[xshift=0cm]
    \foreach \i/\ang in {1/135, 2/45, 3/-45, 4/-135} {
      \node[pt, label=\ang:{\scriptsize \i}] (a\i) at (\ang:1.05) {};
    }
    \draw[dashed, black!30] (a1)--(a2)--(a3)--(a4)--(a1);
    \draw[very thick, red!80!black] (a1)--(a3);
    \draw[very thick, red!80!black] (a2)--(a4);
    \node at (0, -1.55) {\scriptsize $\overline{C_4} \cong 2K_2$: $\nu=2, \varrho=2$};
  \end{scope}

  % C5 komplementere (n=5)
  \begin{scope}[xshift=4.3cm]
    \foreach \i in {1,...,5} {
      \pgfmathsetmacro{\ang}{90 - (\i-1)*72}
      \node[pt, label=\ang:{\scriptsize \i}] (b\i) at (\ang:1.05) {};
    }
    \draw[thick, black!45] (b1)--(b3)--(b5)--(b2)--(b4)--(b1);
    \draw[very thick, red!80!black] (b1)--(b3);
    \draw[very thick, red!80!black] (b2)--(b4);
    \node at (0, -1.55) {\scriptsize $\overline{C_5} \cong C_5$: $\nu=2, \varrho=3$};
  \end{scope}

  % C6 komplementere (n=6)
  \begin{scope}[xshift=8.6cm]
    \foreach \i in {1,...,6} {
      \pgfmathsetmacro{\ang}{90 - (\i-1)*60}
      \node[pt, label=\ang:{\scriptsize \i}] (c\i) at (\ang:1.05) {};
    }
    \draw[thick, black!35] (c1)--(c3)--(c5)--(c1);
    \draw[thick, black!35] (c2)--(c4)--(c6)--(c2);
    \draw[very thick, red!80!black] (c1)--(c4);
    \draw[very thick, red!80!black] (c2)--(c5);
    \draw[very thick, red!80!black] (c3)--(c6);
    \node at (0, -1.55) {\scriptsize $\overline{C_6}$: $3$ főátló, $\nu=3, \varrho=3$};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — komplementer gráf paraméterei.** Komplementer gráfra mindig igaz, hogy $\alpha(\overline{G}) = \omega(G)$ (és $\omega(\overline{G}) = \alpha(G)$), így $\tau(\overline{G}) = n - \omega(G)$ azonnal számolható az eredeti gráfból. A párosítási számra ($\nu$) nincs egyszerű képlet a komplementerből, de $\overline{C_n}$-ben ($n \ge 4$) a szemközti ($\lfloor n/2 \rfloor$ lépésnyi távolságú) csúcspárok mindig független átlókat adnak.
:::

---

## 129. feladat

Döntsd el minden állításról, hogy az izolált csúcs nélküli egyszerű gráfok mindegyikére (M), csak némelyikére (N), vagy egyikére sem (S) igaz. Bizonyíts, vagy adj példát és ellenpéldát.

| Állítás | Válasz | Állítás | Válasz |
| :--- | :---: | :--- | :---: |
| 1. $|V(G)| = 20, \ \nu(G) = 12$ | **S** | 5. $\alpha(G) \ge \nu(G)$ | **N** |
| 2. $G \text{ páros} \Rightarrow \alpha(G) \ge \Delta(G)$ | **M** | 6. $\varrho(G) \ge \alpha(G)$ | **M** |
| 3. $\alpha(G) \ge 2$ | **N** | 7. $\nu(G) = \tau(G)$ | **N** |
| 4. $\varrho(G) \ge \tau(G)$ | **N** | 8. $G \text{ fa} \Rightarrow \nu(G) = 1$ | **N** |

**Megoldás és indoklás.** *(Alapsokaság: izolált csúcs nélküli egyszerű gráfok, tehát $\delta(G) \ge 1$ és $n = |V(G)| \ge 2$.)*

1. **$|V(G)| = 20, \ \nu(G) = 12$ — S (egyikére sem igaz):**
   Egy $\nu(G)$ élből álló párosítás élei páronként csúcsdiszjunktak, így összesen $2\nu(G)$ különböző csúcsot fednek le. Ezért minden gráfban $2\nu(G) \le |V(G)|$, azaz $|V(G)| = 20$ esetén $\nu(G) \le 10 < 12$.

2. **$G \text{ páros} \Rightarrow \alpha(G) \ge \Delta(G)$ — M (mindegyikére igaz):**
   Ha $G$ nem páros, az implikáció előtagja hamis, így az állítás igaz. Ha $G = (A, B, E)$ páros gráf, legyen $v \in V(G)$ egy maximális fokú csúcs ($d(v) = \Delta(G)$). Mivel $G$ egyszerű és páros, $v$ összes szomszédja ($N(v)$, amelynek mérete $\Delta(G)$) a másik színosztályban helyezkedik el, így $N(v)$ független csúcshalmaz! Következésképpen $\alpha(G) \ge |N(v)| = \Delta(G)$. $\blacksquare$

3. **$\alpha(G) \ge 2$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* $G = P_3$ ($3$ csúcsú út): két végpontja nem szomszédos, így $\alpha(P_3) = 2 \ge 2$.
   - *Ellenpélda (hamis):* $G = K_2$ (vagy bármely $K_n$, $n \ge 2$): nincs izolált csúcsa, és bármely két csúcs szomszédos, így $\alpha(K_n) = 1 < 2$.

4. **$\varrho(G) \ge \tau(G)$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* $G = K_{1,3}$ csillaggráf: $\varrho(K_{1,3}) = 3 \ge 1 = \tau(K_{1,3})$ (vagy $G = K_2$: $\varrho = 1 \ge 1 = \tau$).
   - *Ellenpélda (hamis):* $G = K_4$ teljes gráf ($n = 4$): egyetlen csúcs sem szomszédos önmagával, de minden pár között van él, így $\alpha(K_4) = 1 \implies \tau(K_4) = 4 - 1 = 3$; ugyanakkor két diszjunkt él lefedi mind a $4$ csúcsot, így $\nu(K_4) = 2 \implies \varrho(K_4) = 4 - 2 = 2 < 3 = \tau(K_4)$.

5. **$\alpha(G) \ge \nu(G)$ — N (csak némelyikére igaz):**
   *(Megjegyzés: a két Gallai-tételből $\alpha + \tau = n = \nu + \varrho \implies \alpha - \nu = \varrho - \tau$, tehát ez az állítás minden izolált csúcs nélküli gráfra pontosan akkor igaz, amikor az előző 4. állítás!)*
   - *Példa (igaz):* $G = K_{1,3}$ csillaggráf: $\alpha(K_{1,3}) = 3 \ge 1 = \nu(K_{1,3})$.
   - *Ellenpélda (hamis):* $G = K_4$: $\alpha(K_4) = 1 < 2 = \nu(K_4)$.

6. **$\varrho(G) \ge \alpha(G)$ — M (mindegyikére igaz):**
   Legyen $U$ egy maximális független csúcshalmaz ($|U| = \alpha(G)$) és $F$ egy minimális lefogó élhalmaz ($|F| = \varrho(G)$). Az $F$ élhalmaz minden $u \in U$ csúcsot lefed, de mivel $U$-n belül egyetlen él sem fut, $F$ minden éle legfeljebb egyetlen $U$-beli csúcsra illeszkedhet. Így $U$ lefedéséhez legalább $|U|$ külön él kell: $|F| \ge |U|$, azaz $\varrho(G) \ge \alpha(G)$. $\blacksquare$

7. **$\nu(G) = \tau(G)$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* Bármely páros gráf (Kőnig tétele), pl. $G = K_2$ ($\nu = \tau = 1$) vagy $G = C_4$ ($\nu = \tau = 2$).
   - *Ellenpélda (hamis):* $G = K_3$ háromszög: $\nu(K_3) = 1$, de egyetlen csúcs csak $2$ élt fog le, a szemközti élt nem, így $\tau(K_3) = 2 \neq 1$.

8. **$G \text{ fa} \Rightarrow \nu(G) = 1$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* $G = K_{1,3}$ csillagfa: fa, és minden éle a középpontban találkozik, így $\nu(K_{1,3}) = 1$.
   - *Ellenpélda (hamis):* $G = P_4$ ($4$ csúcsú út: $1 - 2 - 3 - 4$): fa, nincs izolált csúcsa, de a $\{1, 2\}$ és $\{3, 4\}$ élek függetlenek, így $\nu(P_4) = 2 \neq 1$.

::: elmelet
**Elméleti háttér — paraméter-egyenlőtlenségek és a Gallai-kapcsolat.** Az általánosan mindig igaz alapegyenlőtlenségek: $\nu \le \tau$, $\alpha \le \varrho$, $2\nu \le n \le 2\varrho$. A Gallai-tételek ($\alpha + \tau = n = \nu + \varrho$) miatt bármely két paraméter összehasonlítása átírható a párjukra: például $\alpha \ge \nu \iff \varrho \ge \tau$. Ez az egyenlőtlenség a „ritka, csillagszerű” gráfokra teljesül, a „sűrű, klikkszerű” gráfokra ($K_n$, $n \ge 4$) viszont megfordul!
:::

---

## 130. feladat

Bizonyítsuk be, hogy tetszőleges egyszerű gráfra fennáll a $|V(G)| \le \chi(G) \cdot \alpha(G)$ egyenlőtlenség!

**Megoldás.**

Legyen $k = \chi(G)$, és tekintsük a $G$ gráf csúcsainak egy szabályos $k$-színezését. Ez a színezés a $V(G)$ csúcshalmazt $k$ darab páronként diszjunkt színosztályra bontja:
$$V(G) = V_1 \sqcup V_2 \sqcup \dots \sqcup V_k.$$
Mivel a színezés szabályos, azonos színű csúcsok között nem futhat él, vagyis minden egyes $V_i$ ($i = 1, \dots, k$) színosztály **független csúcshalmaz** $G$-ben.
A függetlenségi szám definíciója szerint egyetlen független csúcshalmaz mérete sem haladhatja meg $\alpha(G)$-t, azaz minden $i = 1, \dots, k$-ra:
$$|V_i| \le \alpha(G).$$
Összeadva ezt a $k = \chi(G)$ darab színosztályra:
$$|V(G)| = \sum_{i=1}^{\chi(G)} |V_i| \le \sum_{i=1}^{\chi(G)} \alpha(G) = \chi(G) \cdot \alpha(G). \ \blacksquare$$

::: elmelet
**Elméleti háttér — színosztályok mint független halmazok.** Egy gráf jó $k$-színezése nem más, mint a csúcshalmaz particionálása $k$ darab független részhalmazra. Ebből azonnal következik a $\chi(G) \ge \left\lceil \frac{|V(G)|}{\alpha(G)} \right\rceil$ alsó korlát a kromatikus számra, amely akkor a legerősebb, amikor a gráfban kicsi a maximális független halmaz (pl. páratlan köröknél $\alpha(C_{2m+1}) = m \implies \chi \ge \lceil \frac{2m+1}{m} \rceil = 3$).
:::

---

## 131. feladat

Bizonyítsuk be, hogy ha $G$-ben nincs izolált csúcs, akkor $|V(G)| \le (\Delta(G) + 1)\tau(G)$.

**Megoldás.**

*(Az állítás egyszerű gráfokra vonatkozik, ahol egy csúcs szomszédainak száma megegyezik a fokszámával.)*

Legyen $T \subseteq V(G)$ egy minimális méretű lefogó csúcshalmaz, azaz $|T| = \tau(G)$.
Vizsgáljuk a $T$-n kívüli csúcsok halmazát, $V(G) \setminus T$-t:
- Mivel $G$-ben nincs izolált csúcs, minden $u \in V(G) \setminus T$ csúcsra illeszkedik legalább egy $uv \in E(G)$ él.
- Mivel $T$ lefogja a gráf összes élét és $u \notin T$, az $uv$ él másik végpontjának szükségképpen $T$-ben kell lennie: $v \in T$.
- Ez azt jelenti, hogy $V(G) \setminus T$ minden egyes csúcsa szomszédos **legalább egy** $T$-beli csúccsal, vagyis:
  $$V(G) \setminus T \subseteq \bigcup_{v \in T} N(v).$$

Mivel bármely $v \in T$ csúcsnak legfeljebb $d(v) \le \Delta(G)$ szomszédja van, a $T$-beli csúcsok összesen legfeljebb $|T| \cdot \Delta(G)$ szomszéddal rendelkezhetnek:
$$|V(G) \setminus T| \le \sum_{v \in T} |N(v)| \le |T| \cdot \Delta(G) = \Delta(G)\tau(G).$$
Hozzáadva a $T$-beli csúcsok $|T| = \tau(G)$ számát:
$$|V(G)| = |T| + |V(G) \setminus T| \le \tau(G) + \Delta(G)\tau(G) = (\Delta(G) + 1)\tau(G). \ \blacksquare$$

*(Másik, nagyon rövid bizonyítás az élszámon keresztül: a $T$-beli $\tau(G)$ csúcs mindegyike legfeljebb $\Delta(G)$ élt fog le, így $|E(G)| \le \Delta(G)\tau(G)$. Másrészt nincs izolált csúcs, tehát minden $u \notin T$ csúcsból indul legalább egy él, amelynek másik vége $T$-ben van, így $|V(G) \setminus T| \le |E(G)| \le \Delta(G)\tau(G)$, amiből $|V(G)| = |T| + |V(G) \setminus T| \le (\Delta(G)+1)\tau(G)$.)*

::: elmelet
**Elméleti háttér — lefogó halmazok kapacitáskorlátja.** Egyetlen csúcs legfeljebb $\Delta(G)$ élt és rajtuk keresztül önmagával együtt legfeljebb $\Delta(G) + 1$ nem-izolált csúcsot tud „elintézni”. Az egyenlőség ($\tau$ darab diszjunkt $\Delta$-ágú csillag, $G = \tau \cdot K_{1,\Delta}$) pontosan akkor áll fenn, ha a lefogó csúcsok hatáskörei nem fedik át egymást.
:::

---

## 132. feladat

A független élhalmazt *párosításnak* is nevezzük. Egy $P$ párosítás *fed* egy $X$ csúcshalmazt, ha minden $X$-beli csúcsra illeszkedik $P$-beli él. A párosítás *teljes*, ha az egész csúcshalmazt fedi. Van-e teljes párosítás az alábbi gráfokban?

a) $K_n$, \qquad b) $C_n$, \qquad c) $K_{m,n}$, \qquad d) Petersen-gráf.

Itt $K_{m,n}$ az $m$ és $n$ osztályméretű teljes páros gráfot jelöli.

**Megoldás.**

- **a) $K_n$ teljes gráf:**
  - **Ha $n$ páros:** **Van** teljes párosítás (a csúcsokat tetszőlegesen $\frac{n}{2}$ diszjunkt párba osztva mindegyik pár között van él).
  - **Ha $n$ páratlan:** **Nincs** teljes párosítás (minden párosítás páros sok, $2|P|$ csúcsot fed le, így páratlan sok csúcsú gráfban sosem létezik teljes párosítás).

- **b) $C_n$ kör ($n \ge 3$):**
  - **Ha $n$ páros:** **Van** teljes párosítás (a kör mentén felváltva minden második élt kiválasztva $\frac{n}{2}$ független élt kapunk, amelyek minden csúcsot lefednek).
  - **Ha $n$ páratlan:** **Nincs** teljes párosítás (páratlan csúcsszám miatt).

- **c) $K_{m,n}$ teljes páros gráf ($m, n \ge 1$):**
  - **Ha $m = n$:** **Van** teljes párosítás (az $A = \{a_1, \dots, a_n\}$ és $B = \{b_1, \dots, b_n\}$ osztályok között az $\{\{a_1, b_1\}, \dots, \{a_n, b_n\}\}$ élhalmaz teljes párosítás).
  - **Ha $m \neq n$:** **Nincs** teljes párosítás (minden él egy $A$-beli és egy $B$-beli csúcsot köt össze, ezért bármely $P$ párosítás ugyanannyi csúcsot fed le $A$-ban, mint $B$-ben; ha $|A| \neq |B|$, a nagyobb osztályból legalább $|m - n| > 0$ csúcs fedetlen marad).

- **d) Petersen-gráf ($10$ csúcs):**
  - **Van** teljes párosítás! A külső ötszög ($o_1, \dots, o_5$) és a belső ötágú csillag ($i_1, \dots, i_5$) megfelelő csúcsait összekötő **$5$ darab küllő** ($\{o_1, i_1\}, \{o_2, i_2\}, \{o_3, i_3\}, \{o_4, i_4\}, \{o_5, i_5\}$) páronként csúcsdiszjunkt, és mind a $10$ csúcsot lefedi.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.88,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  % a) K4
  \begin{scope}[xshift=0cm]
    \node[pt] (k1) at (-0.8, 0.8) {}; \node[pt] (k2) at (0.8, 0.8) {};
    \node[pt] (k3) at (0.8, -0.8) {}; \node[pt] (k4) at (-0.8, -0.8) {};
    \draw[black!30] (k1)--(k2)--(k3)--(k4)--(k1); \draw[black!30] (k1)--(k3); \draw[black!30] (k2)--(k4);
    \draw[very thick, red!80!black] (k1)--(k2);
    \draw[very thick, red!80!black] (k4)--(k3);
    \node at (0, -1.45) {\scriptsize \textbf{a)} $K_4$ ($n$ páros)};
  \end{scope}

  % b) C6
  \begin{scope}[xshift=3.4cm]
    \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
      \node[pt] (c\i) at (\ang:0.95) {};
    }
    \draw[black!30] (c1)--(c2)--(c3)--(c4)--(c5)--(c6)--(c1);
    \draw[very thick, red!80!black] (c1)--(c2);
    \draw[very thick, red!80!black] (c3)--(c4);
    \draw[very thick, red!80!black] (c5)--(c6);
    \node at (0, -1.45) {\scriptsize \textbf{b)} $C_6$ ($n$ páros)};
  \end{scope}

  % c) K3,3
  \begin{scope}[xshift=6.8cm]
    \foreach \i in {1,2,3} {
      \node[pt] (a\i) at (\i*0.8-1.6, 0.8) {};
      \node[pt] (b\i) at (\i*0.8-1.6, -0.8) {};
    }
    \foreach \i in {1,2,3} { \foreach \j in {1,2,3} { \draw[black!25] (a\i)--(b\j); } }
    \foreach \i in {1,2,3} { \draw[very thick, red!80!black] (a\i)--(b\i); }
    \node at (0, -1.45) {\scriptsize \textbf{c)} $K_{3,3}$ ($m=n$)};
  \end{scope}

  % d) Petersen
  \begin{scope}[xshift=10.4cm]
    \foreach \i/\ang in {1/90, 2/18, 3/-54, 4/-126, 5/162} {
      \node[pt] (po\i) at (\ang:1.0) {};
      \node[pt] (pi\i) at (\ang:0.45) {};
    }
    \draw[black!30] (po1)--(po2)--(po3)--(po4)--(po5)--(po1);
    \draw[black!30] (pi1)--(pi3)--(pi5)--(pi2)--(pi4)--(pi1);
    \foreach \i in {1,...,5} { \draw[very thick, red!80!black] (po\i)--(pi\i); }
    \node at (0, -1.45) {\scriptsize \textbf{d)} Petersen ($5$ küllő)};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — a teljes párosítás legelemibb szükséges feltételei.** Teljes párosítás csak **páros csúcsszámú** gráfban létezhet ($\nu = n/2$), páros gráfban pedig az is szükséges, hogy a két színosztály **azonos méretű** legyen ($|A| = |B|$). Érdekesség, hogy a Petersen-gráfban nincs Hamilton-kör és nem $3$-élszínezhető, mégis van benne teljes párosítás (sőt, Petersen tétele szerint minden hídmentes $3$-reguláris gráfban van teljes párosítás!).
:::

---

## 133. feladat

Egy munkahelyen 8 állásra hatan jelentkeztek. A táblázat mutatja, melyik jelentkező mely állásokra jöhet szóba. Ha minden állásra legfeljebb egy ember kell, maximum hányat tudnak hatuk közül foglalkoztatni?

| Jelentkező | A | B | C | D | E | F |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Állások sorszáma | $1, 2, 3, 4, 5, 6$ | $2, 5, 8$ | $2, 5$ | $2, 8$ | $2, 8$ | $1, 2, 3, 4, 7$ |

**Megoldás.**

Ábrázoljuk a feladatot egy $G = (\mathcal{A}, \mathcal{B}, E)$ páros gráffal, ahol $\mathcal{A} = \{A, B, C, D, E, F\}$ a $6$ jelentkező halmaza, $\mathcal{B} = \{1, 2, \dots, 8\}$ a $8$ állás halmaza, és az élek a megpályázható állásokat jelzik. A kérdés a maximális párosítás mérete: $\nu(G)$.

1. **Felső becslés ($6$ ember nem foglalkoztatható, $\nu(G) \le 5$):**
   Tekintsük a $B, C, D, E$ jelentkezőkből álló $4$ fős részhalmazt:
   $$X = \{B, C, D, E\} \subseteq \mathcal{A}, \qquad |X| = 4.$$
   Ők négyen együttesen kizárólag a $2$-es, $5$-ös és $8$-as állásokra jöhetnek szóba:
   $$N(X) = \{2, 5, 8\} \cup \{2, 5\} \cup \{2, 8\} \cup \{2, 8\} = \{2, 5, 8\}, \qquad |N(X)| = 3.$$
   Mivel $|N(X)| = 3 < 4 = |X|$, a **Hall-feltétel megsérül** (az $X$ halmaz hiánya $d(X) = |X| - |N(X)| = 4 - 3 = 1$). A $4$ embernek összesen csak $3$ állás felel meg, így közülük legfeljebb $3$-at tudnak alkalmazni. Következésképpen a $6$ jelentkezőből legfeljebb **$6 - 1 = 5$ főt** lehet foglalkoztatni.

2. **Konstrukció ($5$ fő foglalkoztatható, $\nu(G) = 5$):**
   Megadunk egy $5$ élű párosítást (pl. $E$-t szabadon hagyva):
   $$A \to 1, \qquad B \to 5, \qquad C \to 2, \qquad D \to 8, \qquad F \to 7.$$
   Mind az $5$ kijelölt állás különböző és szerepel az adott jelentkező listáján.

**Válasz:** Maximum **$5$ jelentkezőt** tudnak foglalkoztatni.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.92,
  app/.style={circle, draw=black, fill=white, inner sep=1.8pt, font=\scriptsize\bfseries},
  appX/.style={circle, draw=red!80!black, fill=red!15, inner sep=1.8pt, font=\scriptsize\bfseries},
  job/.style={circle, draw=black, fill=white, inner sep=1.8pt, font=\scriptsize},
  jobN/.style={circle, draw=blue!80!black, fill=blue!15, inner sep=1.8pt, font=\scriptsize\bfseries}
]
  \node[app] (A) at (0, 1.8) {A};
  \node[appX] (B) at (1.4, 1.8) {B};
  \node[appX] (C) at (2.8, 1.8) {C};
  \node[appX] (D) at (4.2, 1.8) {D};
  \node[appX] (E) at (5.6, 1.8) {E};
  \node[app] (F) at (7.0, 1.8) {F};

  \node[job] (j1) at (0, 0) {1};
  \node[jobN] (j2) at (1, 0) {2};
  \node[job] (j3) at (2, 0) {3};
  \node[job] (j4) at (3, 0) {4};
  \node[jobN] (j5) at (4, 0) {5};
  \node[job] (j6) at (5, 0) {6};
  \node[job] (j7) at (6, 0) {7};
  \node[jobN] (j8) at (7, 0) {8};

  \foreach \j in {2,3,4,5,6} { \draw[black!22] (A)--(j\j); }
  \draw[black!22] (B)--(j2); \draw[black!22] (B)--(j8);
  \draw[black!22] (C)--(j5);
  \draw[black!22] (D)--(j2);
  \draw[black!22] (E)--(j2); \draw[black!22] (E)--(j8);
  \foreach \j in {1,2,3,4} { \draw[black!22] (F)--(j\j); }

  % 5 elu parositas
  \draw[very thick, green!55!black] (A)--(j1);
  \draw[very thick, green!55!black] (B)--(j5);
  \draw[very thick, green!55!black] (C)--(j2);
  \draw[very thick, green!55!black] (D)--(j8);
  \draw[very thick, green!55!black] (F)--(j7);

  \draw[rounded corners=5pt, dashed, red!75!black] (1.0, 1.42) rectangle (6.0, 2.22);
  \node[red!75!black, font=\scriptsize] at (3.5, 2.48) {$X = \{B, C, D, E\}$ ($|X|=4$, de $|N(X)| = |\{2,5,8\}| = 3$)};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — deficites Hall-tétel munkahelyi hozzárendelésre.** A deficites Hall-tétel szerint $\nu(G) = |\mathcal{A}| - \max_{X \subseteq \mathcal{A}}(|X| - |N(X)|)$. Ezért annak igazolására, hogy legfeljebb $|\mathcal{A}| - d$ jelentkező vehető fel, nem kell az összes lehetséges esetet végigpróbálni: elég **egyetlen** olyan $X$ szűk keresztmetszetet (tanúsítványt) felmutatni, amelyre $|X| - |N(X)| = d$, majd megadni egy $|\mathcal{A}| - d$ méretű konkrét beosztást!
:::

---

## 134. feladat

Mutasd meg, hogy egy izolált csúcsot nem tartalmazó, $\mathcal{A}, \mathcal{B}$ osztályú páros gráfban van $\mathcal{A}$-t fedő párosítás, ha az alábbi feltételek egyike teljesül.

a) $G$ egyszerű, és az $\mathcal{A}$-beli csúcsok fokai mind különbözők.

b) $d(a) = r$ minden $a \in \mathcal{A}$ és $d(b) = s$ minden $b \in \mathcal{B}$ esetén, továbbá $r \ge s$.

c) $d(a) \ge d(b)$ minden $a \in \mathcal{A}$ és $b \in \mathcal{B}$ esetén.

Milyen tulajdonság adódik a fentiekből egy reguláris páros gráfra?

**Megoldás.**

Mindhárom részben azt igazoljuk, hogy tetszőleges nemüres $X \subseteq \mathcal{A}$ részhalmazra teljesül a **Hall-feltétel**: $|N(X)| \ge |X|$ (az $X = \emptyset$ esetre $0 \ge 0$ triviális). Mivel nincs izolált csúcs, minden csúcs foka legalább $1$.

**a)** Legyen $X \subseteq \mathcal{A}$ egy tetszőleges $k = |X| \ge 1$ elemű részhalmaz.
- Mivel $X$ mind a $k$ csúcsának foka pozitív egész szám ($\ge 1$), és a feltétel szerint az $\mathcal{A}$-beli csúcsok fokszámai **páronként különbözők**, az $X$-beli $k$ darab különböző pozitív egész fokszám közül a legnagyobb értékűnek legalább $k$-nak kell lennie! (Hiszen $k$ különböző pozitív egész szám közül a legnagyobb legalább $1, 2, \dots, k$ maximuma, ami $k$.)
- Legyen $a^* \in X$ az a csúcs, amelyre $d(a^*) = \max_{a \in X} d(a) \ge k$.
- Mivel $G$ **egyszerű** gráf, az $a^*$ csúcsnak pontosan $d(a^*)$ darab különböző szomszédja van $\mathcal{B}$-ben, és ezek mindegyike benne van $N(X)$-ben:
  $$|N(X)| \ge |N(a^*)| = d(a^*) \ge k = |X|.$$
Tehát a Hall-feltétel teljesül, így a Hall-tétel szerint van $\mathcal{A}$-t fedő párosítás. $\blacksquare$

**b)** *(Ez a **c)** rész speciális esete is, de közvetlenül egyetlen fokszámlálással adódik.)*
Legyen $X \subseteq \mathcal{A}$, és számoljuk össze az $X$ és $N(X)$ között futó élek $e(X, N(X))$ számát:
- $X$ minden csúcsából pontosan $r$ él indul, és ezek mind $N(X)$-be érkeznek, így $e(X, N(X)) = r|X|$.
- Másrészt ez az $e(X, N(X))$ él mind $N(X)$ valamely csúcsára illeszkedik, és $N(X)$ minden csúcsára összesen $s$ él illeszkedik az egész gráfban (amelyek egy része esetleg $\mathcal{A} \setminus X$-ből érkezik), így $e(X, N(X)) \le s|N(X)|$.
A kettőt összevetve ($r \ge s \ge 1$ miatt):
$$r|X| = e(X, N(X)) \le s|N(X)| \implies |N(X)| \ge \frac{r}{s}|X| \ge |X|.$$
A Hall-tétel szerint tehát van $\mathcal{A}$-t fedő párosítás. $\blacksquare$

**c)** Legyen $X \subseteq \mathcal{A}$ nemüres. Jelölje $r_0 = \min_{a \in X} d(a)$ az $X$-beli csúcsok legkisebb fokszámát, $s_0 = \max_{b \in N(X)} d(b)$ pedig az $N(X)$-beli csúcsok legnagyobb fokszámát.
A feladat feltétele szerint minden $a \in \mathcal{A}$ és $b \in \mathcal{B}$ párra $d(a) \ge d(b)$, így speciálisan a szélsőértékekre is fennáll:
$$r_0 \ge s_0 \ge 1.$$
Becsüljük meg alulról és felülről az $X$ és $N(X)$ között futó élek $e(X, N(X))$ számát:
$$r_0 |X| \le \sum_{a \in X} d(a) = e(X, N(X)) \le \sum_{b \in N(X)} d(b) \le s_0 |N(X)| \le r_0 |N(X)|.$$
Mivel $r_0 \ge 1$, átosztva $r_0$-lal kapjuk, hogy $|N(X)| \ge |X|$. A Hall-tétel szerint tehát van $\mathcal{A}$-t fedő párosítás. $\blacksquare$

**Következmény reguláris páros gráfra:**
Ha $G$ egy $r$-reguláris ($r \ge 1$) páros gráf, akkor minden csúcs foka $r$, így a **b)** (és a **c)**) feltétel $r = s$ választással teljesül, továbbá $r|\mathcal{A}| = |E| = r|\mathcal{B}| \implies |\mathcal{A}| = |\mathcal{B}|$. Egy $|\mathcal{A}| = |\mathcal{B}|$ osztályméretű páros gráfban minden $\mathcal{A}$-t fedő párosítás $\mathcal{B}$-t is fedi, tehát **minden $r$-reguláris ($r \ge 1$) páros gráfban van teljes párosítás**!

::: elmelet
**Elméleti háttér — a Hall-feltétel igazolása kettős élszámlálással.** Amikor egy páros gráfban a fokszámokra van feltételünk, a Hall-feltételt ($|N(X)| \ge |X|$) szinte mindig az $X$ és $N(X)$ közötti $e(X, N(X))$ élek kétoldali becslésével igazoljuk: $\min_{X} d(a) \cdot |X| \le e(X, N(X)) \le \max_{N(X)} d(b) \cdot |N(X)|$. Figyeljük meg, hogy a **b)** és **c)** bizonyítás többszörös élek esetén is változtatás nélkül érvényes, míg az **a)** részben lényeges volt az egyszerűség ($|N(a^*)| = d(a^*)$).
:::

---

## 135. feladat

a) Legyen $G$ tetszőleges páros gráf. Mutasd meg, hogy $G$-hez hozzáadhatunk csúcsokat és éleket úgy, hogy a kapott gráf páros maradjon, és minden csúcs foka $\Delta(G)$ legyen!

b) Egy páros gráfban minden csúcs foka legfeljebb $\Delta$. Bizonyítsd be, hogy az élek $\Delta$ színnel színezhetők. (Többszörös élek is lehetnek.)

**Megoldás.**

**a)** Legyen $G = (A, B, E)$ páros gráf, és jelölje $\Delta = \Delta(G)$ a maximális fokszámát.

- **1. konstrukció (ha többszörös élek megengedettek — ez a b) részhez már elegendő):**
  1. Ha $|A| \neq |B|$, egészítsük ki a kisebb elemszámú osztályt $\big||A| - |B|\big|$ darab új, izolált csúccsal, hogy a két osztály mérete megegyezzen: $|A'| = |B'| = m$.
  2. Minden $v \in A' \cup B'$ csúcshoz tekintsük a $\Delta - d(v) \ge 0$ „hiányzó fokszámot”. Mivel a két osztályban a jelenlegi fokszámok összege egyaránt $|E|$, a hiányzó fokszámok összege is megegyezik a két oldalon:
     $$\sum_{a \in A'} (\Delta - d(a)) = m\Delta - |E| = \sum_{b \in B'} (\Delta - d(b)).$$
  3. Amíg ez a közös hiányösszeg pozitív, biztosan van egy $a \in A'$ és egy $b \in B'$ csúcs, amelyek foka $< \Delta$. Húzzunk be egy új $ab$ élet közéjük! Ezzel a gráf páros marad, mindkét oldalon $1$-gyel csökken a hiányösszeg, és egyetlen fokszám sem lépi túl $\Delta$-t. Véges sok ($m\Delta - |E|$) él behúzása után minden csúcs foka pontosan $\Delta$ lesz!

- **2. konstrukció (ha $G$ egyszerű, és a bővített gráfnak is egyszerűnek kell maradnia):**
  Ha $G$ még nem $\Delta$-reguláris, készítsünk $G$-ből egy vele izomorf, diszjunkt $G' = (A', B', E')$ másolatot, és helyezzük el fordított állásban $G$ mellé úgy, hogy az új páros gráf két osztálya $\mathcal{A} = A \cup B'$ és $\mathcal{B} = B \cup A'$ legyen.
  Minden olyan $v \in V(G)$ csúcsra, amelynek foka $d_G(v) < \Delta$, kössük össze egyetlen új éllel a $v$ csúcsot a saját $v'$ másolatával! (Mivel $v \in A \implies v' \in A' \subseteq \mathcal{B}$, illetve $v \in B \implies v' \in B' \subseteq \mathcal{A}$, minden új él $\mathcal{A}$ és $\mathcal{B}$ között fut, és korábban nem volt él $G$ és $G'$ között, így a gráf **egyszerű és páros** marad!)
  Ebben az új gráfban a maximális fokszám változatlanul $\Delta$, de a minimális fokszám $1$-gyel nőtt! Az eljárást $\Delta - \delta(G)$ alkalommal megismételve egyszerű, $\Delta$-reguláris páros gráfot kapunk. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  \draw[rounded corners=6pt, draw=black!50, fill=blue!5] (-0.5, 1.3) rectangle (1.7, 2.1);
  \draw[rounded corners=6pt, draw=black!50, fill=red!5] (-0.5, -0.3) rectangle (1.7, 0.5);
  \node[font=\scriptsize\bfseries] at (-0.9, 1.7) {$A$};
  \node[font=\scriptsize\bfseries] at (-0.9, 0.1) {$B$};
  \node[pt] (a1) at (0.1, 1.7) {}; \node[pt] (a2) at (1.1, 1.7) {};
  \node[pt] (b1) at (0.1, 0.1) {}; \node[pt] (b2) at (1.1, 0.1) {};
  \draw[thick] (a1)--(b1); \draw[thick] (a1)--(b2);

  \draw[rounded corners=6pt, draw=black!50, fill=red!5] (3.3, 1.3) rectangle (5.5, 2.1);
  \draw[rounded corners=6pt, draw=black!50, fill=blue!5] (3.3, -0.3) rectangle (5.5, 0.5);
  \node[font=\scriptsize\bfseries] at (5.9, 1.7) {$B'$};
  \node[font=\scriptsize\bfseries] at (5.9, 0.1) {$A'$};
  \node[pt] (bp1) at (3.9, 1.7) {}; \node[pt] (bp2) at (4.9, 1.7) {};
  \node[pt] (ap1) at (3.9, 0.1) {}; \node[pt] (ap2) at (4.9, 0.1) {};
  \draw[thick] (ap1)--(bp1); \draw[thick] (ap1)--(bp2);

  % Hianyzo fokszamu csucsok osszekotese a masolatukkal
  \draw[very thick, blue!80!black, dashed] (a2) -- (ap2);
  \draw[very thick, red!80!black, dashed] (b1) -- (bp1);
  \draw[very thick, red!80!black, dashed] (b2) -- (bp2);
  \node at (2.5, -0.8) {\scriptsize Tükrözött duplázás: a $<\Delta$ fokú csúcsokat összekötjük a másolatukkal ($\delta$ nő $1$-gyel)};
\end{tikzpicture}
\end{adjustbox}
\end{center}

**b)** *(Kőnig élszínezési tétele: $\chi'(G) \le \Delta$ páros gráfokra.)*
1. Az **a)** rész (1. konstrukciója) szerint a $G$ páros (multi)gráfhoz hozzávehetünk új csúcsokat és éleket úgy, hogy egy $\Delta$-reguláris $H$ páros (multi)gráfot kapjunk, amelynek $G$ részgráfja ($E(G) \subseteq E(H)$).
2. Teljes indukcióval $\Delta$ szerint belátjuk, hogy a $\Delta$-reguláris $H$ páros multigráf élei kiszínezhetők $\Delta$ színnel ($\Delta = 0$-ra nincs él, igaz):
   - Ha $\Delta \ge 1$, akkor a **134. b)** feladat szerint (amely többszörös élekre is érvényes!) a $\Delta$-reguláris $H$ páros gráfban létezik egy $M_1$ **teljes párosítás**.
   - Színezzük $M_1$ összes élét az $1$-es színnel, majd hagyjuk el $M_1$ éleit $H$-ból!
   - Mivel $M_1$ minden csúcsra pontosan egy élt illeszt, a visszamaradó $H - M_1$ gráf egy $(\Delta - 1)$-reguláris páros multigráf, amelynek élei az indukciós feltevés szerint kiszínezhetők a maradék $\Delta - 1$ színnel ($2, 3, \dots, \Delta$).
3. A $H$ gráf így kapott jó $\Delta$-élszínezését az $E(G) \subseteq E(H)$ élhalmazra megszorítva a $G$ gráf egy szabályos $\Delta$-élszínezését kapjuk! $\blacksquare$

::: elmelet
**Elméleti háttér — regularizálás és Kőnig élszínezési tétele.** Egy páros gráfban azért nem tudunk közvetlenül teljes párosításokat leválasztani az élszínezéshez, mert a kisebb fokú csúcsok miatt nem feltétlenül van teljes párosítás. A **regularizálási trükk** (a gráf kiegészítése $\Delta$-reguláris páros gráffá) azonban egy csapásra alkalmazhatóvá teszi a Frobenius-tételt: a bővített gráf élhalmaza $\Delta$ darab diszjunkt teljes párosításra bomlik, és a felesleges segédéleket a színezés végén egyszerűen elhagyjuk.
:::

---

## 136. feladat

Egy $G = (S, T, E)$ páros gráfban az $X \subseteq S$ és az $Y \subseteq T$ halmaz külön-külön fedhető egy párosítással. Bizonyítsuk be, hogy ekkor $X \cup Y$ is fedhető egy párosítással. (A párosítás tetszőleges méretű lehet.)

**Megoldás.**

*(Mendelsohn–Dulmage-tétel.)* Legyen $M_1$ egy olyan párosítás $G$-ben, amely lefedi $X$-et, és $M_2$ egy olyan párosítás $G$-ben, amely lefedi $Y$-t.
Tekintsük a két párosítás uniója által alkotott $H = (S \cup T, M_1 \cup M_2)$ részgráfot (ahol a közös $M_1 \cap M_2$-beli éleket egyszeresen, vagy akár kétszeres élként tekintjük).
Mivel minden csúcsra legfeljebb egy $M_1$-beli és legfeljebb egy $M_2$-beli él illeszkedik, $H$-ban minden csúcs foka legfeljebb $2$:
$$d_H(v) \le 2 \qquad (\forall v \in S \cup T).$$
Ezért $H$ összefüggő komponensei kizárólag az alábbi típusúak lehetnek; megmutatjuk, hogy **minden egyes $K$ komponensben** választható olyan $M_K \subseteq E(K)$ párosítás (vagy $M_1 \cap E(K)$, vagy $M_2 \cap E(K)$), amely a komponensbe eső összes $(X \cup Y) \cap V(K)$ csúcsot lefedi:

1. **Izolált csúcs ($d_H(v) = 0$):** Sem $M_1$, sem $M_2$ nem fedi, így $v \notin X \cup Y$.
2. **Közös él ($e \in M_1 \cap M_2$):** Mindkét végpontját lefedi; válasszuk $e$-t!
3. **Alternáló kör (felváltva $M_1$- és $M_2$-beli élekből álló páros hosszú kör):** A kör minden csúcsát mind $M_1$, mind $M_2$ lefedi; válasszuk például a kör $M_1$-beli éleit!
4. **Alternáló út ($P$, amelynek élei felváltva $M_1 \setminus M_2$- és $M_2 \setminus M_1$-beliek):**
   - **a) Ha $P$ páratlan hosszúságú (páros sok csúcsú):** Ekkor $P$ első és utolsó éle ugyanabból a párosításból (mondjuk $M_i$-ből, $i \in \{1, 2\}$) származik, és $M_i \cap E(P)$ az út **összes** csúcsát (a két végpontot és az összes belső csúcsot is!) lefedi. Válasszuk $M_i \cap E(P)$-t!
   - **b) Ha $P$ páros hosszúságú (páratlan sok csúcsú):** Mivel $G$ **páros gráf**, egy páros lépésszámú út kezdő- és végpontja **ugyanabban a színosztályban** van (vagy mindkettő $S$-ben, vagy mindkettő $T$-ben)!
     - *Ha $P$ mindkét végpontja $S$-ben van:* Ekkor $P$ minden $T$-beli csúcsa **belső csúcsa** az útnak, így őket $M_1 \cap E(P)$ és $M_2 \cap E(P)$ is lefedi! Speciálisan $M_1 \cap E(P)$ lefedi $P \cap T$ minden csúcsát (köztük $Y \cap V(P)$-t), és mivel $M_1$ eredetileg lefedte $X$-et, $M_1 \cap E(P)$ lefedi $X \cap V(P)$-t is! Válasszuk tehát **$M_1 \cap E(P)$**-t!
     - *Ha $P$ mindkét végpontja $T$-ben van:* Szimmetrikusan, ekkor $P$ minden $S$-beli csúcsa belső csúcs, így **$M_2 \cap E(P)$** lefedi $P \cap S$ összes csúcsát (köztük $X \cap V(P)$-t), és $M_2$ miatt lefedi $Y \cap V(P)$-t is! Válasszuk tehát **$M_2 \cap E(P)$**-t!

A komponensenként kiválasztott párosítások uniója, $M = \bigcup_K M_K$, párosítás $G$-ben, és lefedi $X \cup Y$-t. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  snode/.style={circle, draw=blue!80!black, fill=blue!15, inner sep=1.8pt, font=\scriptsize\bfseries},
  tnode/.style={circle, draw=red!80!black, fill=red!15, inner sep=1.8pt, font=\scriptsize\bfseries}
]
  % Paros hosszusagu alternalo ut: mindket vegpont S-ben
  \begin{scope}[xshift=0cm]
    \node[snode, label=above:{\scriptsize $s_1 \in X$}] (s1) at (0, 1.4) {};
    \node[tnode, label=below:{\scriptsize $t_1$}] (t1) at (1.0, 0) {};
    \node[snode, label=above:{\scriptsize $s_2$}] (s2) at (2.0, 1.4) {};
    \node[tnode, label=below:{\scriptsize $t_2$}] (t2) at (3.0, 0) {};
    \node[snode, label=above:{\scriptsize $s_3 \notin X$}] (s3) at (4.0, 1.4) {};
    \draw[very thick, blue!80!black] (s1)-- node[left, font=\tiny] {$M_1$} (t1);
    \draw[thick, red!80!black, dashed] (t1)-- node[right, font=\tiny] {$M_2$} (s2);
    \draw[very thick, blue!80!black] (s2)-- node[left, font=\tiny] {$M_1$} (t2);
    \draw[thick, red!80!black, dashed] (t2)-- node[right, font=\tiny] {$M_2$} (s3);
    \node at (2.0, -0.75) {\scriptsize Mindkét végpont $S$-ben: $M_1$ (folytonos) minden $T$-beli csúcsot és $X$-et is fedi};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — két párosítás uniójának komponensbontása.** Két párosítás ($M_1$ és $M_2$) együttes vizsgálatánál mindig az $M_1 \cup M_2$ (vagy $M_1 \triangle M_2$) gráfot tekintjük: mivel $\Delta \le 2$, ez diszjunkt alternáló utakra és páros körökre esik szét. A tétel kulcsa, hogy páros gráfban egy páros hosszú út két végpontja azonos osztályba esik, így az egyik végpont biztosan nem tartozik a másik osztály fedendő halmazába!
:::

---

## 137. feladat

Lehet-e teljes párosítás a $G$ gráfban, ha van benne

a) olyan csúcs, amelyet törölve három, egyenként háromcsúcsú komponenst kapunk?

b) olyan csúcs, amelyet törölve három, egyenként 42 csúcsú komponenst kapunk?

c) olyan csúcs, amelyet törölve egy két-, egy három- és egy négycsúcsú komponens keletkezik?

d) két csúcs, amelyek törlése után a komponensek mérete 3, 5, 8 és 11?

Milyen általános megfigyelést tudsz ezek alapján tenni?

**Megoldás.**

Jelölje $X$ a törölt csúcsok halmazát, és alkalmazzuk a teljes párosítás létezésének szükséges feltételeit (a csúcsszám párosságát és a Tutte-feltételt: $c_{\mathrm{ptl}}(X) \le |X|$):

- **a) Nem lehet!**
  Itt $|X| = 1$, és a törlés után $3$ darab páratlan ($3$ csúcsú) komponens keletkezik:
  $$c_{\mathrm{ptl}}(X) = 3 > 1 = |X|.$$
  (Szemléletesen: mindhárom $3$ csúcsú komponensből legalább $1$-$1$ csúcsot kívülre, azaz $X$-be kellene párosítani, de $X$-ben csak $1$ csúcs van.)

- **b) Nem lehet!**
  A gráf összes csúcsainak száma:
  $$|V(G)| = 1 + 3 \cdot 42 = 127,$$
  ami **páratlan** szám! Páratlan csúcsszámú gráfban nem létezhet teljes párosítás. (A Tutte-tételben ez az $X = \emptyset$ esetnek felel meg: $c_{\mathrm{ptl}}(\emptyset) \ge 1 > 0 = |\emptyset|$.)

- **c) Igen, lehet!**
  Itt $|X| = 1$, az összes csúcsszám $|V(G)| = 1 + 2 + 3 + 4 = 10$ (páros), és a komponensek ($2, 3, 4$) közül csak egyetlenegy páratlan ($3$ csúcsú), így $c_{\mathrm{ptl}}(X) = 1 \le 1 = |X|$.
  *Konkrét példa:* Legyen a $2$ csúcsú komponens egy $\{a_1, a_2\}$ él, a $4$ csúcsú komponens két élből álló $b_1 - b_2 - b_3 - b_4$ út, a $3$ csúcsú komponens egy $c_1 - c_2 - c_3$ út, és a törölt $x$ csúcs legyen összekötve $a_1$-gyel, $b_1$-gyel és $c_1$-gyel. Ekkor $x$ törlése után valóban $2, 3, 4$ méretű komponensek maradnak, és az $\{\{a_1, a_2\}, \{b_1, b_2\}, \{b_3, b_4\}, \{c_2, c_3\}, \{c_1, x\}\}$ élhalmaz teljes párosítás!

- **d) Nem lehet!**
  Itt $|X| = 2$, és a keletkező komponensek ($3, 5, 8, 11$) közül háromnak ($3, 5, 11$) is páratlan a mérete, így:
  $$c_{\mathrm{ptl}}(X) = 3 > 2 = |X|$$
  (ráadásul az összes csúcsszám $2 + 3 + 5 + 8 + 11 = 29$ is páratlan!).

**Általános megfigyelés:**
Ahhoz, hogy egy $X$ csúcshalmaz törlése után kapott $m_1, m_2, \dots, m_k$ komponensméretek mellett létezhessen teljes párosítás $G$-ben, szükséges (és megfelelő komponens- és összekötő élek választásával elégséges is), hogy egyszerre teljesüljön:
1. **A páratlan komponensek száma legfeljebb $|X|$ legyen** ($c_{\mathrm{ptl}}(X) \le |X|$, Tutte-feltétel);
2. **A gráf teljes csúcsszáma, $|X| + \sum_{i=1}^k m_i$ páros legyen** (azaz a páratlan komponensek száma ugyanolyan paritású legyen, mint $|X|$: $c_{\mathrm{ptl}}(X) \equiv |X| \pmod 2$).

::: elmelet
**Elméleti háttér — a Tutte-feltétel és a paritási kongruencia.** Mivel $|V(G)| = |X| + \sum |C_i| \equiv |X| + c_{\mathrm{ptl}}(X) \pmod 2$, egy páros csúcsszámú gráfban bármely $X$ halmazra $|X|$ és $c_{\mathrm{ptl}}(X)$ **azonos paritású**. Ezért a b) részben az $|X| = 1$ (páratlan) és $c_{\mathrm{ptl}}(X) = 0$ (páros) ellentmondása azonnal jelzi, hogy az egész gráf csúcsszáma páratlan!
:::

---

## 138. feladat

Mutasd meg, hogy egy 3-reguláris, Hamilton-kört tartalmazó egyszerű gráf élhalmaza előáll három diszjunkt teljes párosítás uniójaként!

**Megoldás.**

Legyen $G = (V, E)$ egy $n$ csúcsú, $3$-reguláris egyszerű gráf, és legyen $C$ egy Hamilton-kör $G$-ben.
1. **A csúcsszám ($n$) páros:**
   A kézfogási lemma szerint $3n = \sum_{v \in V} d(v) = 2|E|$, ami csak úgy lehetséges, ha $n$ páros szám ($n = 2k$).
2. **A Hamilton-kör felbontása két teljes párosításra:**
   Mivel a $C = (v_1, e_1, v_2, e_2, \dots, v_{2k}, e_{2k}, v_1)$ Hamilton-kör páros hosszúságú ($2k$ élből áll), az élei felváltva két diszjunkt teljes párosításra bomlanak:
   $$M_1 = \{e_1, e_3, \dots, e_{2k-1}\}, \qquad M_2 = \{e_2, e_4, \dots, e_{2k}\}.$$
   Mind $M_1$, mind $M_2$ pontosan $k = n/2$ darab páronként diszjunkt élből áll, tehát mindkettő teljes párosítás.
3. **A maradék élek ($M_3$) vizsgálata:**
   Hagyjuk el $G$-ből a $C$ Hamilton-kör éleit: legyen $M_3 = E(G) \setminus E(C)$.
   Mivel $G$-ben minden csúcs foka $3$, a $C$ körben pedig minden csúcs foka $2$, a visszamaradó $(V, M_3)$ feszítő részgráfban **minden csúcs foka pontosan $3 - 2 = 1$**!
   Egy olyan feszítő részgráf, amelyben minden csúcs foka $1$, pontosan $n/2$ darab páronként csúcsdiszjunkt élből áll, vagyis **$M_3$ is teljes párosítás**.

Tehát $E(G) = M_1 \sqcup M_2 \sqcup M_3$ három diszjunkt teljes párosítás uniója. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick}
]
  \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
    \node[pt] (v\i) at (\ang:1.15) {};
  }
  \draw[very thick, red!80!black] (v1)--(v2);
  \draw[very thick, red!80!black] (v3)--(v4);
  \draw[very thick, red!80!black] (v5)--(v6);
  \draw[very thick, blue!80!black] (v2)--(v3);
  \draw[very thick, blue!80!black] (v4)--(v5);
  \draw[very thick, blue!80!black] (v6)--(v1);
  \draw[very thick, green!55!black, dashed] (v1)--(v4);
  \draw[very thick, green!55!black, dashed] (v2)--(v6);
  \draw[very thick, green!55!black, dashed] (v3)--(v5);
  \node at (0, -1.65) {\scriptsize A Hamilton-kör két teljes párosításra (piros $M_1$, kék $M_2$), a húrok a harmadikra (zöld $M_3$) bomlanak};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — $1$-faktorizáció és $\chi'(G) = 3$ Hamilton-gráfokban.** Egy $3$-reguláris gráf élhalmazának felbontása $3$ diszjunkt teljes párosításra ($1$-faktorra) pontosan azt jelenti, hogy $\chi'(G) = 3$ (minden színosztály egy teljes párosítás). A tétel megfordítása miatt ha egy $3$-reguláris gráfnak $\chi'(G) = 4$ (mint a Petersen-gráfnak), akkor biztosan **nincs benne Hamilton-kör**!
:::

---

## 139. feladat

Legyen $G = (V, E)$ tetszőleges gráf, $P$ pedig egy párosítás $G$-ben. Mutasd meg, hogy ha van $P$-nél nagyobb párosítás, akkor van javító út $P$-re nézve.

**Megoldás.**

*(Berge-tétel.)* Legyen $Q$ egy olyan párosítás $G$-ben, amelyre $|Q| > |P|$.
Tekintsük a két párosítás szimmetrikus differenciájából álló $H = (V, P \triangle Q)$ részgráfot, ahol
$$P \triangle Q = (P \setminus Q) \cup (Q \setminus P).$$
Mivel minden csúcsra legfeljebb egy $P$-beli és legfeljebb egy $Q$-beli él illeszkedik, $H$-ban minden csúcs foka legfeljebb $2$ ($d_H(v) \le 2$). Ezért $H$ összefüggő komponensei csak az alábbiak lehetnek:
1. **Izolált csúcsok** ($0$ él);
2. **Alternáló körök:** olyan páros hosszúságú körök, amelyekben a $P \setminus Q$-beli és a $Q \setminus P$-beli élek váltakoznak — minden ilyen körben **ugyanannyi** $Q \setminus P$-beli él van, mint $P \setminus Q$-beli;
3. **Alternáló utak:** olyan egyszerű utak, amelyekben a $P \setminus Q$-beli és a $Q \setminus P$-beli élek váltakoznak.

Mivel $|Q| > |P|$, a közös $|P \cap Q|$ éleket mindkettőből elhagyva $|Q \setminus P| > |P \setminus Q|$ adódik, vagyis $H$-ban szigorúan több a $Q \setminus P$-beli él, mint a $P \setminus Q$-beli.
Mivel a körkomponensekben a kétféle él száma egyenlő, szükségképpen létezik $H$-nak **legalább egy olyan $W$ útkomponense**, amelyben több a $Q \setminus P$-beli él, mint a $P \setminus Q$-beli!

Egy alternáló úton a kétféle él váltakozik, így $Q \setminus P$-beli élből pontosan akkor van több, ha az út **mindkét szélső éle $Q \setminus P$-beli**.
Vizsgáljuk meg ennek a $W$ útnak a két végpontját ($u$-t és $v$-t):
- Mivel $W$ egy teljes összefüggő komponense $H$-nak, és a végpontjaiba $Q \setminus P$-beli él fut be, $u$-ra és $v$-re nem illeszkedhet $P \setminus Q$-beli él (különben az út tovább folytatódna $H$-ban).
- $u$-ra és $v$-re $P \cap Q$-beli él sem illeszkedhet (mert már illeszkedik rájuk egy $Q \setminus P$-beli él, és $Q$ párosítás lévén egy csúcsra csak egy $Q$-beli él illeszkedhet).
- Tehát **$u$ és $v$ egyaránt fedetlenek a $P$ párosításban**, a köztük vezető $W$ egyszerű út élei pedig felváltva $P$-n kívüliek és $P$-beliek.

Ez a $W$ út tehát definíció szerint egy **javító út $P$-re nézve**. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick},
  endpt/.style={circle, draw=red!80!black, fill=red!20, inner sep=2.2pt, thick}
]
  \node[endpt, label=below:{\scriptsize $u$ ($P$-fedetlen)}] (v0) at (0, 0) {};
  \node[pt] (v1) at (1.5, 0) {};
  \node[pt] (v2) at (3.0, 0) {};
  \node[pt] (v3) at (4.5, 0) {};
  \node[pt] (v4) at (6.0, 0) {};
  \node[endpt, label=below:{\scriptsize $v$ ($P$-fedetlen)}] (v5) at (7.5, 0) {};
  \draw[very thick, blue!80!black] (v0) -- node[above, font=\scriptsize] {$Q \setminus P$} (v1);
  \draw[very thick, red!80!black, dashed] (v1) -- node[above, font=\scriptsize] {$P \setminus Q$} (v2);
  \draw[very thick, blue!80!black] (v2) -- node[above, font=\scriptsize] {$Q \setminus P$} (v3);
  \draw[very thick, red!80!black, dashed] (v3) -- node[above, font=\scriptsize] {$P \setminus Q$} (v4);
  \draw[very thick, blue!80!black] (v4) -- node[above, font=\scriptsize] {$Q \setminus P$} (v5);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Berge tétele és a szimmetrikus differencia.** Berge tétele kimondja, hogy egy $P$ párosítás tetszőleges (nem feltétlenül páros!) gráfban pontosan akkor maximális ($|P| = \nu(G)$), ha nincs hozzá javító út. A bizonyítás a $P \triangle Q$ szimmetrikus differencia komponensbontására épül: mivel $|Q| - |P|$ a komponensenkénti különbségek összege, és egy komponensben a különbség legfeljebb $+1$ lehet (éppen a javító utakon), $|Q| > |P|$ esetén legalább $|Q| - |P|$ darab csúcsdiszjunkt javító út található $P$-hez!
:::

---

## 140. feladat

Vegyük $K_3$-at. Bármely csúcsát elhagyva két szomszédos csúcs marad, így nem keletkezik páratlan komponens. Bármely két csúcsát elhagyva csak egy csúcs marad. Így Tutte tétele szerint van $K_3$-ban teljes párosítás. Hol a hiba ebben az okoskodásban?

**Megoldás.**

A hiba az, hogy a Tutte-tétel feltételét ($c_{\mathrm{ptl}}(X) \le |X|$) **minden** $X \subseteq V(G)$ részhalmazra ellenőrizni kell — **beleértve az $X = \emptyset$ üres halmazt is**!

Az okoskodás csak az $|X| = 1$ és $|X| = 2$ eseteket vizsgálta (és $|X| = 3$-ra is $0 \le 3$ teljesül), de kifelejtette az **$X = \emptyset$** ($|X| = 0$) esetet:
Ha egyetlen csúcsot sem hagyunk el a $K_3$-ból, akkor a megmaradó $K_3 - \emptyset = K_3$ gráf egyetlen, $3$ csúcsú (tehát **páratlan** csúcsszámú!) összefüggő komponensből áll, így:
$$c_{\mathrm{ptl}}(\emptyset) = 1 > 0 = |\emptyset|.$$
A Tutte-feltétel tehát $X = \emptyset$-ra megsérül, összhangban azzal, hogy a $3$ csúcsú $K_3$-ban nincs teljes párosítás.

::: elmelet
**Elméleti háttér — az $X = \emptyset$ eset szerepe a Tutte-tételben.** A Tutte-tétel szövegében azért nem kell külön kikötni, hogy a gráf csúcsszáma (és minden komponensének csúcsszáma) páros legyen, mert ezt az **$X = \emptyset$** választás automatikusan tartalmazza: $c_{\mathrm{ptl}}(\emptyset) \le |\emptyset| = 0$ pontosan azt jelenti, hogy magának a $G$ gráfnak egyetlen páratlan csúcsszámú komponense sincs!
:::

---

## 141. feladat

*(Deficites Tutte-tétel.)* Tegyük föl, hogy a $G = (V, E)$ gráfból tetszőleges $X$ csúcshalmazt törölve legfeljebb $|X| + d$ páratlan csúcsszámú komponens keletkezik. Igazold, hogy ekkor van $G$-ben olyan párosítás, amely legfeljebb $d$ csúcsot nem fed.

**Megoldás.**

*(Berge–Tutte-tétel.)* Legyen $n = |V(G)|$.
Először vegyük észre, hogy tetszőleges $X \subseteq V$ esetén a páratlan komponensek száma és $|X|$ különbsége mindig $n$-nel azonos paritású:
$$n = |X| + \sum_{C \text{ komp.}} |V(C)| \equiv |X| + c_{\mathrm{ptl}}(X) \pmod 2 \implies c_{\mathrm{ptl}}(X) - |X| \equiv n \pmod 2.$$
- Ha $d$ és $n$ különböző paritású ($d \not\equiv n \pmod 2$), akkor mivel minden $X$-re $c_{\mathrm{ptl}}(X) - |X| \le d$ és a két oldal paritása eltér, valójában minden $X$-re $c_{\mathrm{ptl}}(X) - |X| \le d - 1$ is teljesül! (Továbbá $X = \emptyset$-ra $0 \le c_{\mathrm{ptl}}(\emptyset) \le d$ miatt $d \ge 1$.) Így $d$ helyett $d - 1$-gyel számolva feltehetjük, hogy **$n + d$ páros szám** ($d \equiv n \pmod 2$).

**Segédgráf konstrukciója:**
Bővítsük ki a $G$ gráfot egy $d$ elemű új $W = \{w_1, \dots, w_d\}$ csúcshalmazzal ($V \cap W = \emptyset$), és kössük össze $W$ minden egyes csúcsát $V \cup W$ összes többi csúcsával! Jelölje a kapott $n + d$ csúcsú gráfot $G'$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.92,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick},
  wpt/.style={circle, draw=blue!80!black, fill=blue!20, inner sep=1.9pt, thick}
]
  \draw[rounded corners=10pt, draw=blue!75!black, fill=blue!6, thick] (0, 1.5) rectangle (4.0, 2.3);
  \node[blue!80!black, font=\small\bfseries] at (-1.1, 1.9) {$W$ ($d$ csúcs)};
  \node[wpt] (w1) at (0.8, 1.9) {};
  \node[wpt] (w2) at (2.0, 1.9) {};
  \node[wpt] (w3) at (3.2, 1.9) {};
  \draw[blue!70!black] (w1)--(w2)--(w3);

  \draw[rounded corners=10pt, draw=black!60, fill=black!4, thick] (-0.5, -0.5) rectangle (4.5, 0.7);
  \node[font=\small\bfseries] at (-1.1, 0.1) {$G$ ($n$ csúcs)};
  \node[pt] (v1) at (0.3, 0.1) {};
  \node[pt] (v2) at (1.4, 0.1) {};
  \node[pt] (v3) at (2.6, 0.1) {};
  \node[pt] (v4) at (3.7, 0.1) {};
  \draw[very thick, red!80!black] (v1)--(v2);
  \draw[very thick, red!80!black] (v3)--(w2);
  \draw[very thick, red!80!black] (v4)--(w3);
  \foreach \w in {1,2,3} {
    \foreach \v in {1,2,3,4} {
      \draw[black!18] (w\w)--(v\v);
    }
  }
\end{tikzpicture}
\end{adjustbox}
\end{center}

Ellenőrizzük, hogy $G'$ teljesíti a **Tutte-feltételt**, azaz minden $Y \subseteq V(G')$ csúcshalmazra $c_{\mathrm{ptl}}^{G'}(Y) \le |Y|$:
1. **Ha $Y = \emptyset$:**
   - Ha $d = 0$, akkor a feladat feltétele szerint $c_{\mathrm{ptl}}^G(\emptyset) \le 0$.
   - Ha $d \ge 1$, akkor $W$ minden csúcsa össze van kötve $G'$ összes csúcsával, így $G'$ összefüggő, és csúcsszáma $n + d$ **páros**, tehát $c_{\mathrm{ptl}}^{G'}(\emptyset) = 0 = |\emptyset|$.
2. **Ha $Y \neq \emptyset$ és $W \not\subseteq Y$:**
   Ekkor van legalább egy olyan $w \in W \setminus Y$ segédcsúcs, amely megmarad $G' - Y$-ban. Mivel $w$ a $G' - Y$ gráf minden más csúcsával szomszédos, $G' - Y$ **összefüggő** (egyetlen komponensből áll), így:
   $$c_{\mathrm{ptl}}^{G'}(Y) \le 1 \le |Y|.$$
3. **Ha $W \subseteq Y$:**
   Ekkor $Y = X \cup W$, ahol $X = Y \cap V \subseteq V$ és $|Y| = |X| + d$. Mivel $W$ összes csúcsát töröltük, a megmaradó gráf pontosan $G' - Y = G - X$, így a feladat feltétele szerint:
   $$c_{\mathrm{ptl}}^{G'}(Y) = c_{\mathrm{ptl}}^G(X) \le |X| + d = |Y|.$$

A **Tutte-tétel** értelmében tehát $G'$-ben létezik egy $M'$ **teljes párosítás**, amely $G'$ minden csúcsát — így $V(G)$ mind az $n$ csúcsát is — lefedi!
Hagyjuk el $M'$-ből a $W$ csúcsaira illeszkedő éleket, és legyen $M = M' \cap E(G)$ a $G$-ben maradó párosítás. Mivel $|W| = d$, az $M'$ párosításnak **legfeljebb $d$ éle** köthetett össze egy $V$-beli csúcsot egy $W$-beli csúccsal, így $V(G)$ csúcsai közül **legfeljebb $d$ csúcs marad fedetlen** az $M$ párosításban! $\blacksquare$

::: elmelet
**Elméleti háttér — a deficites tételek visszavezetése univerzális segédcsúcsokkal.** Pontosan ugyanúgy, ahogy a deficites Hall-tételt a rendes Hall-tételre vezettük vissza $d$ darab, minden $A$-beli csúccsal összekötött új $B$-beli segédcsúcs felvételével, a deficites Tutte-tétel (a Berge–Tutte-képlet: $n - 2\nu(G) = \max_{X \subseteq V}(c_{\mathrm{ptl}}(X) - |X|)$) is egyetlen lépésben adódik a Tutte-tételből $d$ darab mindenkivel összekötött univerzális segédcsúcs hozzáadásával!
:::

---

## 142. feladat

Egy $15 \times 15$-ös mátrix minden sorában és oszlopában nyolc 1-es és hét 0 szerepel.

a) Bizonyítsuk be, hogy van a determinánsának nemnulla kifejtési tagja.

b) Mutasd meg, hogy a mátrix felbontható permutációmátrixok összegére. (A permutációmátrix minden sorában és oszlopában pontosan egy 1-es van, a többi elem 0.)

**Megoldás.**

Rendeljünk az $A = (a_{ij})_{15 \times 15}$ mátrixhoz egy $G = (S, O, E)$ páros gráfot:
- az egyik osztály a $15$ sor: $S = \{s_1, s_2, \dots, s_{15}\}$,
- a másik osztály a $15$ oszlop: $O = \{o_1, o_2, \dots, o_{15}\}$,
- és $s_i o_j \in E(G) \iff a_{ij} = 1$.

Mivel minden sorban és minden oszlopban pontosan nyolc $1$-es áll, $G$ egy **$8$-reguláris egyszerű páros gráf**.

**a)** A determináns kifejtési tagjai $\pm \prod_{i=1}^{15} a_{i, \sigma(i)}$ alakúak, ahol $\sigma$ az $\{1, \dots, 15\}$ egy permutációja. Egy kifejtési tag pontosan akkor nemnulla (értéke $\pm 1$), ha minden $i$-re $a_{i, \sigma(i)} = 1$, vagyis ha az
$$M = \big\{\{s_1, o_{\sigma(1)}\},\ \{s_2, o_{\sigma(2)}\},\ \dots,\ \{s_{15}, o_{\sigma(15)}\}\big\}$$
élhalmaz egy **teljes párosítás** $G$-ben!
A **134. feladat** szerint minden $r$-reguláris ($r \ge 1$) páros gráfban — így a $8$-reguláris $G$ gráfban is — létezik teljes párosítás. Ez a teljes párosítás kijelöl egy $\sigma$ permutációt, amelyhez tartozó kifejtési tag $\pm 1 \neq 0$. $\blacksquare$

**b)** Egy $P$ permutációmátrixhoz tartozó páros gráf éppen egy $15$ élből álló teljes párosítás $S$ és $O$ között.
A **135. b)** feladatban látott eljárással (Kőnig élszínezési tétele) a $8$-reguláris $G$ páros gráf élhalmaza egymás után leválasztott teljes párosításokkal felbontható **$8$ darab páronként éldiszjunkt teljes párosításra**:
$$E(G) = M_1 \sqcup M_2 \sqcup \dots \sqcup M_8.$$
(Minden $M_k$ teljes párosítás elhagyása után a fokszámok minden csúcsban $1$-gyel csökkennek, így egy $(8-k)$-reguláris páros gráf marad, amelyben a 134. feladat szerint újra van teljes párosítás.)
Ha $P_k$ jelöli az $M_k$ teljes párosításnak megfelelő permutációmátrixot ($k = 1, \dots, 8$), akkor:
$$A = P_1 + P_2 + \dots + P_8,$$
tehát a mátrix felbontható $8$ darab permutációmátrix összegére. $\blacksquare$

::: elmelet
**Elméleti háttér — párosítási mátrixok és a Birkhoff–von Neumann-tétel.** Egy $N \times N$-es $0$–$1$ mátrix és egy $(N, N)$ osztályméretű egyszerű páros gráf ugyanannak az objektumnak két nyelve: a sor- és oszlopösszegek a fokszámok, a permutációmátrixok pedig a teljes párosítások. Az, hogy minden $r$-reguláris $0$–$1$ mátrix felbomlik $r$ darab permutációmátrix összegére, a híres Birkhoff–von Neumann-tétel (minden kétszeresen sztochasztikus mátrix permutációmátrixok konvex kombinációja) diszkrét alapesete.
:::

---

## 143. feladat

Bizonyítsd be, hogy tetszőleges $n$ csúcsú $G$ egyszerű gráfra

a) $\chi(G) \cdot \chi(\overline{G}) \ge n$, \qquad b) $\chi(G) + \chi(\overline{G}) \le n + 1$.

**Megoldás.**

*(Nordhaus–Gaddum-egyenlőtlenségek.)*

**a) $\chi(G) \cdot \chi(\overline{G}) \ge n$:**
- A **130. feladat** szerint minden egyszerű gráfra:
  $$n = |V(G)| \le \chi(G) \cdot \alpha(G).$$
- Másrészt egy $G$-beli független csúcshalmaz a $\overline{G}$ komplementer gráfban teljes részgráfot (klikket) alkot, így $\alpha(G) = \omega(\overline{G})$ (lásd 145. a)).
- Egy klikk csúcsai páronként szomszédosak, ezért $\overline{G}$ bármely jó színezésében különböző színeket kell kapniuk, tehát $\omega(\overline{G}) \le \chi(\overline{G})$ (lásd 145. d)).
A három egyenlőtlenséget összekapcsolva:
$$n \le \chi(G) \cdot \alpha(G) = \chi(G) \cdot \omega(\overline{G}) \le \chi(G) \cdot \chi(\overline{G}). \ \blacksquare$$

*(Alternatív, közvetlen bizonyítás szorzat-színezéssel: legyen $c_1 \colon V \to \{1, \dots, \chi(G)\}$ a $G$ egy jó színezése, $c_2 \colon V \to \{1, \dots, \chi(\overline{G})\}$ pedig $\overline{G}$ egy jó színezése. Ekkor a $v \mapsto (c_1(v), c_2(v))$ leképezés injektív — hiszen bármely két különböző $u, v$ csúcs vagy $G$-ben, vagy $\overline{G}$-ben szomszédos, így vagy $c_1(u) \neq c_1(v)$, vagy $c_2(u) \neq c_2(v)$ —, ezért a csúcsok $n$ száma legfeljebb a színpárok $\chi(G)\chi(\overline{G})$ száma!)*

**b) $\chi(G) + \chi(\overline{G}) \le n + 1$:**
Teljes indukcióval bizonyítjuk a csúcsok $n$ számára.
- *Alapeset ($n = 1$):* $\chi(K_1) + \chi(\overline{K_1}) = 1 + 1 = 2 \le 1 + 1$, igaz.
- *Indukciós lépés ($n - 1 \to n$, ahol $n \ge 2$):*
  Válasszunk ki egy tetszőleges $v \in V(G)$ csúcsot, és hagyjuk el a gráfból! Mivel $\overline{G - v} = \overline{G} - v$, az $(n - 1)$ csúcsú $G - v$ gráfra az indukciós feltevés szerint:
  $$\chi(G - v) + \chi(\overline{G} - v) \le (n - 1) + 1 = n.$$
  A $v$ csúcs visszavételekor mind $G - v$, mind $\overline{G} - v$ kromatikus száma legfeljebb $1$-gyel nőhet (hiszen $v$-nek adhatunk egyetlen új színt):
  $$\chi(G) \le \chi(G - v) + 1 \qquad \text{és} \qquad \chi(\overline{G}) \le \chi(\overline{G} - v) + 1.$$
  - **1. eset:** Ha $\chi(G - v) + \chi(\overline{G} - v) \le n - 1$, akkor még ha mindkét kromatikus szám $1$-gyel nő is:
    $$\chi(G) + \chi(\overline{G}) \le \chi(G - v) + \chi(\overline{G} - v) + 2 \le (n - 1) + 2 = n + 1.$$
  - **2. eset:** Ha $\chi(G - v) + \chi(\overline{G} - v) = n$, megmutatjuk, hogy **nem nőhet meg mindkét kromatikus szám $1$-gyel**!
    - Ahhoz, hogy $\chi(G) = \chi(G - v) + 1$ legyen, a $v$ csúcsnak $G$-ben szomszédosnak kell lennie a $G - v$ egy optimális színezésének *minden* színosztályával, amihez $d_G(v) \ge \chi(G - v)$ szükséges (különben valamelyik meglévő szín kimaradna $v$ szomszédai közül, és azzal $v$ beszínezhető volna új szín nélkül!).
    - Ugyanígy ahhoz, hogy $\chi(\overline{G}) = \chi(\overline{G} - v) + 1$ legyen, $d_{\overline{G}}(v) \ge \chi(\overline{G} - v)$ szükséges.
    - Csakhogy egy $n$ csúcsú egyszerű gráfban $v$ fokszámainak összege $G$-ben és $\overline{G}$-ben pontosan $n - 1$:
      $$d_G(v) + d_{\overline{G}}(v) = n - 1 < n = \chi(G - v) + \chi(\overline{G} - v),$$
      így a $d_G(v) \ge \chi(G - v)$ és $d_{\overline{G}}(v) \ge \chi(\overline{G} - v)$ egyenlőtlenségek **nem teljesülhetnek egyszerre**!
    - Tehát a két kromatikus szám közül legalább az egyik nem nő meg $v$ visszavételekor, amiből:
      $$\chi(G) + \chi(\overline{G}) \le \chi(G - v) + \chi(\overline{G} - v) + 1 = n + 1. \ \blacksquare$$

::: elmelet
**Elméleti háttér — Nordhaus–Gaddum-tételek.** Egy gráf és komplementere között az élek megoszlanak ($e(G) + e(\overline{G}) = \binom{n}{2}$, $d_G(v) + d_{\overline{G}}(v) = n - 1$), ezért nem lehet mindkettőnek egyszerre túl nagy vagy túl kicsi a kromatikus száma. Mindkét korlát éles: $G = K_n$ és $\overline{G} = \overline{K_n}$ esetén $\chi(G) = n$ és $\chi(\overline{G}) = 1$, így $\chi(G)\cdot\chi(\overline{G}) = n$ és $\chi(G) + \chi(\overline{G}) = n + 1$ is egyenlőséggel teljesül!
:::

---

## 144. feladat (házi feladat)

Egy $G$ gráfból töröltünk 5 csúcsot. A kapott gráf két $K_5$, három $C_4$, egy $K_{2,3}$ és három $C_7$ diszjunkt uniója. Igaz-e, hogy a gráfban van teljes párosítás?

**Megoldás.**

**Nem igaz (nincs benne teljes párosítás).**

Jelölje $X$ a törölt $5$ csúcsból álló halmazt ($|X| = 5$). Vizsgáljuk meg a $G - X$ gráf összefüggő komponenseit és azok csúcsszámainak paritását:
- $2$ darab $K_5$: egyenként $5$ csúcsú (**páratlan**), ez **$2$** páratlan komponens;
- $3$ darab $C_4$: egyenként $4$ csúcsú (páros), ez $0$ páratlan komponens;
- $1$ darab $K_{2,3}$: összesen $2 + 3 = 5$ csúcsú (**páratlan**), ez **$1$** páratlan komponens;
- $3$ darab $C_7$: egyenként $7$ csúcsú (**páratlan**), ez **$3$** páratlan komponens.

A $G - X$ gráf páratlan csúcsszámú komponenseinek száma tehát:
$$c_{\mathrm{ptl}}(X) = 2 + 1 + 3 = \mathbf{6}.$$
Mivel
$$c_{\mathrm{ptl}}(X) = 6 > 5 = |X|,$$
a **Tutte-tétel** szükséges feltétele megsérül (sőt, a gráf összes csúcsainak száma $|V(G)| = 5 + 2\cdot 5 + 3\cdot 4 + 5 + 3\cdot 7 = 53$, ami páratlan!), így a gráfban **nem létezhet teljes párosítás**. $\blacksquare$

::: elmelet
**Elméleti háttér — összefüggő komponensek csúcsszáma.** Vigyázzunk a $K_{2,3}$ jelölésre: a teljes páros gráf csúcsainak száma a két osztály méretének összege ($2 + 3 = 5$), tehát páratlan csúcsszámú komponens!
:::

---

## 145. feladat (házi feladat)

Bizonyítsd be, hogy bármely egyszerű $G$ gráfra teljesülnek az alábbi állítások. A c) részben tegyük fel, hogy $G$-ben nincs izolált csúcs.

a) $\omega(G) = \alpha(\overline{G})$, \qquad b) $\nu(G) \le \tau(G)$, \qquad c) $\alpha(G) \le \varrho(G)$, \qquad d) $\omega(G) \le \chi(G)$.

**Megoldás.**

- **a) $\omega(G) = \alpha(\overline{G})$:**
  A komplementer gráf definíciója szerint két különböző csúcs pontosan akkor van összekötve $G$-ben, ha nincs összekötve $\overline{G}$-ben. Ezért egy $U \subseteq V(G)$ csúcshalmaz pontosan akkor alkot **teljes részgráfot (klikket) $G$-ben**, ha semelyik két eleme között nincs él $\overline{G}$-ben, vagyis ha $U$ **független csúcshalmaz $\overline{G}$-ben**. Mivel $G$ klikkjei és $\overline{G}$ független csúcshalmazai pontosan ugyanazok a részhalmazok, a maximális méretük is megegyezik: $\omega(G) = \alpha(\overline{G})$. $\blacksquare$

- **b) $\nu(G) \le \tau(G)$:**
  Legyen $M \subseteq E(G)$ egy maximális méretű párosítás ($|M| = \nu(G)$), és legyen $T \subseteq V(G)$ egy minimális méretű lefogó csúcshalmaz ($|T| = \tau(G)$).
  Mivel $T$ a gráf minden élét lefogja, $M$ minden egyes élének legalább az egyik végpontja $T$-ben van. Mivel $M$ élei páronként csúcsdiszjunktak (függetlenek), egyetlen $T$-beli csúcs is **legfeljebb egy** $M$-beli élre illeszkedhet. Ezért az $|M|$ darab független él lefogásához $T$-nek legalább $|M|$ különböző csúcsot kell tartalmaznia:
  $$\nu(G) = |M| \le |T| = \tau(G). \ \blacksquare$$

- **c) $\alpha(G) \le \varrho(G)$ (ha nincs izolált csúcs):**
  Legyen $U \subseteq V(G)$ egy maximális méretű független csúcshalmaz ($|U| = \alpha(G)$), és legyen $F \subseteq E(G)$ egy minimális méretű lefogó élhalmaz ($|F| = \varrho(G)$).
  Mivel $F$ a gráf minden csúcsát lefedi, $U$ minden egyes csúcsára illeszkedik legalább egy $F$-beli él. Mivel $U$ független csúcshalmaz, semelyik két $U$-beli csúcs között nem fut él, így egyetlen $F$-beli él is **legfeljebb egy** $U$-beli csúcsot fedhet le. Ezért az $|U|$ darab független csúcs lefedéséhez $F$-nek legalább $|U|$ különböző élt kell tartalmaznia:
  $$\alpha(G) = |U| \le |F| = \varrho(G). \ \blacksquare$$

- **d) $\omega(G) \le \chi(G)$:**
  Legyen $K \subseteq V(G)$ egy maximális méretű klikk ($|K| = \omega(G)$), és tekintsük $G$ egy optimális, $\chi(G)$ színt használó jó csúcsszínezését.
  Mivel $K$ bármely két különböző csúcsa szomszédos $G$-ben, a jó színezésben $K$ összes csúcsának **páronként különböző színt** kell kapnia. Ehhez tehát legalább $|K|$ különböző szín szükséges:
  $$\omega(G) = |K| \le \chi(G). \ \blacksquare$$

::: elmelet
**Elméleti háttér — gyenge dualitás (független vs. lefogó struktúrák).** A **b)**, **c)** és **d)** egyenlőtlenségek mind ugyanannak a skatulyaelves dualitásnak a megnyilvánulásai: ha van $k$ darab egymástól „független” objektum (diszjunkt élek, nem szomszédos csúcsok, páronként szomszédos klikkcsúcsok), és olyan halmazt keresünk, amely mindegyiket lefedi/kiszínezi, akkor a függetlenség miatt egyetlen lefogó elem (csúcs, él, színosztály) legfeljebb egyetlen független elemet képes kiszolgálni, így mindig $\text{max független} \le \text{min lefogó}$.
:::

---

## 146. feladat (házi feladat)

Mutasd meg, hogy egy $n$ csúcsú $G$ páros gráfban akkor és csak akkor van teljes párosítás, ha $\alpha(G) = n/2$.

**Megoldás.**

Kapcsoljuk össze az **első Gallai-tételt** és a **Kőnig-tételt**:
1. Az első Gallai-tétel szerint bármely $n$ csúcsú gráfban:
   $$\alpha(G) + \tau(G) = n.$$
2. Mivel $G$ **páros gráf**, Kőnig tétele szerint a maximális párosítás mérete megegyezik a lefogó csúcsok minimális számával:
   $$\nu(G) = \tau(G).$$
3. A két összefüggésből minden $n$ csúcsú páros gráfra:
   $$\alpha(G) + \nu(G) = n \iff \nu(G) = n - \alpha(G).$$

Egy $n$ csúcsú gráfban definíció szerint pontosan akkor van teljes párosítás (amely mind az $n$ csúcsot lefedi), ha $\nu(G) = \frac{n}{2}$. A fenti azonosság alapján:
$$\text{van teljes párosítás } \iff \nu(G) = \frac{n}{2} \iff n - \alpha(G) = \frac{n}{2} \iff \alpha(G) = \frac{n}{2}. \ \blacksquare$$

::: elmelet
**Elméleti háttér — az $\alpha(G) + \nu(G) = n$ azonosság páros gráfokban.** Tetszőleges gráfban $\nu \le \tau = n - \alpha$, így általában csak $\alpha(G) + \nu(G) \le n$ igaz (például $K_3$-ban $\alpha = 1, \nu = 1$, összegük $2 < 3$). Páros gráfokban viszont Kőnig $\nu = \tau$ tétele miatt mindig $\alpha(G) + \nu(G) = n$ teljesül, így a teljes párosítás ($\nu = n/2$) létezése egyenértékű azzal, hogy nincs $n/2$-nél nagyobb független csúcshalmaz ($\alpha = n/2$).
:::

# Kombinatorika 1 – Gyakorló feladatok (2. ZH előtt) – megoldások

### Kombinatorika 1 normál · 2026.

## 1. feladat

Adott négy, páronként diszjunkt csúcshalmazú fa, egyenként öt címkézett csúccsal. Hányféleképpen egészíthető ki az egyesítésük egyetlen fává úgy, hogy minden csúcsra legfeljebb egy új él illeszkedjen?

**Megoldás.**

**$150\,000$ féleképpen.**

A négy fa egyesítése egy $20$ csúcsú, $4$ komponensű erdő ($4 \cdot 4 = 16$ éllel). Ahhoz, hogy ebből egyetlen ($20$ csúcsú, $19$ élű) fát kapjunk, pontosan $3$ új élt kell behúznunk úgy, hogy ha a négy komponensét ($T_1, T_2, T_3, T_4$) egy-egy „szupercsúccsá” húzzuk össze, a kapott $4$ csúcsú gráf feszítőfa legyen (ellenkező esetben a feszített gráf vagy nem lenne összefüggő, vagy kört tartalmazna).

Egy $4$ címkézett csúcson ($T_1, T_2, T_3, T_4$) értelmezett fa kétféle típusú lehet (Cayley tétele szerint összesen $4^2 = 16$ darab van belőlük):

1. **Csillag ($K_{1,3}$):** A középponti komponenst $4$-féleképpen választhatjuk ki (a csúcsok fokszámai $3, 1, 1, 1$).
   - A középponti komponensben $3$ új él fut ki a másik $3$ komponensbe. Mivel minden csúcsra legfeljebb egy új él illeszkedhet, e három élnek a középponti fa $3$ **különböző** csúcsából kell indulnia; ezt az $5$ csúcsból (rendre az adott három levélkomponenshez rendelve) $5 \cdot 4 \cdot 3 = 60$-féleképpen választhatjuk meg.
   - A három levélkomponens mindegyikében egy-egy csúcsot kell választanunk az új él végpontjául, erre $5 \cdot 5 \cdot 5 = 5^3 = 125$ lehetőség van.
   - Így a csillag típusú kiegészítések száma: $4 \cdot 60 \cdot 125 = 30\,000$.

2. **Út ($P_4$):** Négy címkézett csúcson $\frac{4!}{2} = 12$-féle irányítatlan út létezik (a fokszámok $1, 2, 2, 1$). Rögzítsünk egy ilyen $T_a - T_b - T_c - T_d$ utat.
   - A két szélső ($1$-es fokú) komponensben egy-egy csúcsot kell választani ($5 \cdot 5 = 25$ lehetőség).
   - A két belső ($2$-es fokú) komponens mindegyikében $2$ **különböző** csúcsra van szükség: egyik a bal, másik a jobb szomszédos komponens felé futó új él végpontja, ez komponensenként $5 \cdot 4 = 20$ választás.
   - Így az út típusú kiegészítések száma: $12 \cdot 5^2 \cdot 20^2 = 12 \cdot 25 \cdot 400 = 120\,000$.

A két eset diszjunkt, és minden jó élhármas pontosan egyszer szerepel bennük, tehát az összes lehetőség száma:
$$30\,000 + 120\,000 = \mathbf{150\,000}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — komponensek összekötése fává fokszámkorláttal.** Ha $k$ darab $m$-csúcsú címkézett fát szeretnénk $k - 1$ új éllel egyetlen fává kiegészíteni, az új élek komponensek közötti szerkezete egy $S$ címkézett fa a $\{1, \dots, k\}$ halmazon. Ha az $S$-beli fokszámok $d_1, \dots, d_k$, akkor korlátozás nélkül az összekötések száma $\prod_{i=1}^k m^{d_i}$ (ez adja a 4. feladatsor 71. feladatában a $16 \cdot 5^6 = 250\,000$ eredményt). Ha azonban minden eredeti csúcs legfeljebb egy új élben vehet részt, akkor minden komponensben $d_i$ **különböző** csúcsot kell választani a $d_i$ kifutó élhez, ami $\prod_{i=1}^k \frac{m!}{(m - d_i)!}$ választást jelent. Speciálisan $k = 4$-re a $4^2 = 16$ fa a Prüfer-kódja szerint oszlik két osztályra: a $4$ egyforma elemű kód ($11, 22, 33, 44$) a $4$ csillag, a $12$ különböző elemű kód a $12$ út.
:::

---

## 2. feladat

Milyen $n$-re létezik olyan $n$ csúcsú konvex poliéder, amelyben minden lapnak legalább $6$ éle van, és a poliéder éleinek száma legalább $\frac{3}{2}n$?

**Megoldás.**

**Egyetlen $n$-re sem létezik ilyen konvex poliéder.**

Legyen a konvex poliéder csúcsainak száma $n$, éleinek száma $e$, lapjainak száma $t$. Egy konvex poliéder csúcshálója összefüggő (sőt $3$-szorosan összefüggő egyszerű) síkgráf, így teljesül rá az Euler-féle poliédertétel:
$$n - e + t = 2.$$

Mivel minden él pontosan két lap határán fekszik, és minden lap határán legalább $6$ él van, a $( \text{lap}, \text{él} )$ illeszkedések kettős leszámlálásával:
$$6t \le 2e \implies t \le \frac{e}{3}.$$
Ezt az Euler-formulába helyettesítve:
$$2 = n - e + t \le n - e + \frac{e}{3} = n - \frac{2}{3}e \implies \frac{2}{3}e \le n - 2 \implies e \le \frac{3}{2}n - 3.$$

Ez azonban ellentmond a feladat $e \ge \frac{3}{2}n$ feltételének (hiszen $\frac{3}{2}n - 3 < \frac{3}{2}n$). Tehát egyetlen $n$ értékre sem létezik a feltételeknek megfelelő konvex poliéder. $\blacksquare$

::: elmelet
**Elméleti háttér — az Euler-formula és a lapok/csúcsok élszáma.** Egy konvex poliéderben minden csúcs foka legalább $3$, ezért a kézfogási lemma alapján $2e \ge 3n \implies e \ge \frac{3}{2}n$ **mindig** automatikusan teljesül! A feladat tehát valójában azt bizonyítja, hogy *egyetlen konvex poliéderben sem lehet minden lapnak legalább $6$ éle* — mindig kell lennie háromszög-, négyszög- vagy ötszöglapnak (ahogy a futball-labdán, azaz a csonkolt ikozaéderen is kellenek az ötszögek a hatszögek mellé).
:::

---

## 3. feladat

Egy konvex sokszöget egymást a belsejükben nem metsző átlókkal részekre osztottunk. Ki tudod-e színezni a részeket két színnel úgy, hogy a közös oldalú részek különböző színűek legyenek?

**Megoldás.**

**Igen, mindig kiszínezhető.**

*1. bizonyítás (a duális gráffal).* Tekintsük a felosztás belső tartományainak (részeinek) **duális gráfját** $G^*$-ot: minden részhez rendeljünk egy csúcsot, és két csúcsot pontosan akkor kössünk össze éllel, ha a két megfelelő résznek közös oldala (közös átlója) van.

Belátjuk, hogy $G^*$ **fa** (speciálisan páros gráf, tehát $2$-színezhető). Indukcióval az átlók $m$ számára:
- Ha $m = 0$, akkor $1$ rész van és $0$ él, ami fa.
- Ha $m \ge 1$, válasszunk ki egy $d$ átlót. Mivel az átlók a belsejükben nem metszik egymást, $d$ a konvex sokszöget két kisebb konvex sokszögre ($P_1$-re és $P_2$-re) vágja szét úgy, hogy minden további átló teljes egészében vagy $P_1$-ben, vagy $P_2$-ben halad. Az indukciós feltevés szerint $P_1$ és $P_2$ duális gráfja egy-egy fa, a $d$ átló pedig pontosan egy új éllel (a $d$ két oldalán fekvő két részt összekötő éllel) köti össze ezt a két fát — így az egyesített $G^*$ gráf is fa.

Mivel minden fa páros gráf, $\chi(G^*) \le 2$, tehát a részek mindig kiszínezhetők két színnel úgy, hogy a közös oldalúak különböző színűek legyenek. $\blacksquare$

*2. bizonyítás (közvetlenül indukcióval).* A fenti gondolatmenettel egyetlen $d$ átló mentén kettévágjuk a sokszöget $P_1$-re és $P_2$-re. Indukcióval mindkettő jó $2$-színezhető (például pirosra és kékre). Ha a $d$ átló két oldalán lévő két rész azonos színű lett, akkor $P_2$ minden részén cseréljük fel a két színt; mivel $P_1$ és $P_2$ között csak a $d$ átlón át van szomszédság, ez érvényes $2$-színezést ad az egész sokszögre. $\blacksquare$

::: elmelet
**Elméleti háttér — belső átlók és külsíkgráfok duálisa.** Egy konvex sokszög egymást nem metsző átlóival kapott felosztása egy ún. **külsíkgráf** (outerplanar graph), amelynek minden csúcsa a külső tartomány határán fekszik. Az ilyen felosztások belső tartományainak duális gráfja (a külső tartomány elhagyásával) mindig **fa**, mert minden belső átló elvágja a sokszöget, így a duális megfelelője híd. Általános síkbarajzolásnál a belső duális tartalmazhat kört is (ha egy csúcs a felosztás belsejébe esik); itt azért nem fordul elő ilyen, mert az átlók nem metszik egymást a belsejükben, így nincs belső metszéspont.
:::

---

## 4. feladat

Egy társaságban mindenki $4$ másik embert ismer (az ismeretség kölcsönös). Bizonyítsd be, hogy leültethetők néhány körasztal köré úgy, hogy mindenki ismerje mindkét szomszédját (minden asztal körül legalább három ember üljön)! Igaz-e ugyanez az állítás, ha mindenki $6$ másik embert ismer?

**Megoldás.**

**Mindkét esetben igaz ($4$ és $6$ ismerős esetén is).**

Tekintsük az ismeretségi gráfot, $G$-t: ez egy véges, egyszerű, $2k$-reguláris gráf (az első kérdésben $k = 2$, a másodikban $k = 3$). Azt kell belátnunk, hogy $G$-ben létezik olyan feszítő részgráf, amelynek minden csúcsa $2$-edfokú (egy ún. **$2$-faktor**), hiszen egy véges, egyszerű, $2$-reguláris gráf minden összefüggő komponense egy legalább három hosszú kör — ezek mentén ültetjük le a társaságot az egyes körasztalok köré.

A bizonyítás mindkét esetre egységesen ($k \ge 1$, speciálisan $k = 2$-re és $k = 3$-ra is) működik (Petersen $2$-faktor-tétele):

1. **Euler-körséta és irányítás.** Mivel $G$ minden csúcsának foka $2k$, vagyis **páros**, ezért $G$ minden összefüggő komponensében létezik zárt Euler-séta. Válasszunk minden komponensben egyet, és irányítsuk meg $G$ éleit a séta bejárási irányának megfelelően. Mivel a zárt Euler-séta minden $v$ csúcsba pontosan annyiszor lép be, ahányszor kilép onnan, és $v$ összes $2k$ élén egyszer halad át, az irányított gráfban minden $v \in V(G)$ csúcsra
   $$d^+(v) = d^-(v) = k.$$
2. **Páros gráf készítése csúcsszétvágással.** Készítsünk egy $B$ páros gráfot, amelynek két csúcsosztálya $V^+ = \{v^+ : v \in V(G)\}$ és $V^- = \{v^- : v \in V(G)\}$. Minden irányított $u \to v$ élhez vegyünk fel egy $\{u^+, v^-\}$ élt $B$-ben. Ekkor $B$ egy **$k$-reguláris egyszerű páros gráf** (egyszerű, mert $G$ egyszerű volt, így az $uv$ él csak egyetlen irányban szerepelt az Euler-sétában).
3. **Teljes párosítás és visszaalakítás.** A reguláris páros gráfokról tanult tétel szerint minden $k$-reguláris ($k \ge 1$) páros gráfban létezik **teljes párosítás** $M$. Húzzuk össze újra a $v^+$ és $v^-$ csúcsokat $v$-vé, és tartsuk meg $G$-ben az $M$ éleinek megfelelő éleket; jelölje ezt a feszítő részgráfot $H$.
   - Minden $v \in V(G)$ csúcsból pontosan egy $M$-beli él indul ki ($v^+$ párja) és pontosan egy $M$-beli él érkezik bele ($v^-$ párja), tehát $\deg_H(v) = 2$.
   - Nem keletkezhet $2$-hosszú kör ($u \to v$ és $v \to u$ egyszerre): mivel $G$ egyszerű, az $\{u, v\}$ élnek csak egyetlen iránya létezik az irányítás után, így $\{u^+, v^-\}$ és $\{v^+, u^-\}$ közül legfeljebb az egyik szerepelhet $B$-ben (és hurokél sincs, mert $G$ hurokélmentes).
4. **Körökre bontás.** Így $H$ egy véges, egyszerű, $2$-reguláris gráf, amely tehát diszjunkt, legalább $3$ csúcsú körök uniója. Minden kört egy-egy körasztal köré ültetve mindenki mindkét szomszédját ismeri, és minden asztalnál legalább $3$-an ülnek. $\blacksquare$

::: elmelet
**Elméleti háttér — Petersen $2$-faktor-tétele.** Julius Petersen (1891) híres tétele szerint minden páros fokszámú ($2k$-reguláris, $k \ge 1$) gráf felbontható élidegen $2$-faktorokra (vagyis $k$ darab feszítő, $2$-reguláris részgráf uniójára). Valóban: a fenti bizonyításban a $k$-reguláris $B$ páros gráf élei Kőnig tétele ($\chi'(B) = \Delta(B) = k$) alapján $k$ darab diszjunkt teljes párosításra oszthatók ($M_1, \dots, M_k$), amelyek visszavetítve $k$ darab éldiszjunkt körasztal-rendszert adnak! Páratlan regularitás esetén (pl. $3$-reguláris gráfokban) már nem garantált $2$-faktor létezése, ha a gráfban van híd (bár hídmentes $3$-reguláris gráfokban Petersen tétele szintén garantálja).
:::

---

## 5. feladat

Legalább hányszor kell felemelni a ceruzát a $K_{29,60}$ teljes páros gráf lerajzolása közben? (Egy megrajzolt vonalat keresztezhetünk, de nem haladhatunk rajta.)

**Megoldás.**

**Legalább $29$-szer kell felemelni a ceruzát.**

A $K_{29,60}$ gráf két csúcsosztályában $29$, illetve $60$ csúcs van:
- A $29$-es osztály csúcsainak foka $60$ (**páros**).
- A $60$-as osztály csúcsainak foka $29$ (**páratlan**).

Összesen tehát pontosan $60$ darab páratlan fokú csúcs van a gráfban (és nincs izolált csúcs, a gráf összefüggő).

1. **Alsó becslés ($\ge 29$ felemelés):** A feltétel szerint egyetlen élen sem haladhatunk át kétszer, így minden ceruzafelemelés nélküli szakasz a gráf egy **vonala** (élismétlés nélküli sétája). Ha a ceruzát $m$-szer emeljük fel rajzolás közben, akkor $m + 1$ darab élidegen vonallal fedjük le $K_{29,60}$ összes élét. Egyetlen vonalon belül bármely belső áthaladáskor két különböző él csatlakozik az adott csúcshoz, így egy csúcs fokszámához egy vonal csak akkor járul hozzá páratlan számmal, ha a csúcs a vonal kezdő- vagy végpontja (és nem zárt a vonal). Egy vonal tehát legfeljebb $2$ páratlan fokú csúcs fokparitását teheti páratlanná. Mivel $60$ páratlan fokú csúcs van, legalább $\frac{60}{2} = 30$ vonalra van szükség, vagyis $m + 1 \ge 30 \implies m \ge 29$.
2. **Megvalósíthatóság ($29$ felemeléssel):** Párosítsuk össze a $60$ páratlan fokú csúcsot $30$ diszjunkt párba, és képzeletben kössük össze mindegyik párt egy-egy új, „fiktív” éllel. Az így kapott gráf összefüggő, és minden csúcsának foka páros ($60$, illetve $30$), ezért Euler tétele szerint van benne **zárt Euler-séta**. Ebből a körsétából elhagyva a $30$ fiktív élt, a megmaradó $30$ élidegen vonal pontosan lefedi $K_{29,60}$ összes élét. Ezeket egymás után lerajzolva pontosan $30 - 1 = 29$-szer kell felemelnünk a ceruzát. $\blacksquare$

::: elmelet
**Elméleti háttér — élek lefedése minimális számú vonallal.** Egy izolált csúcsok nélküli összefüggő gráf, amelyben $2k$ ($k \ge 1$) páratlan fokú csúcs van, minimálisan $k$ darab élidegen nyílt vonallal fedhető le — ehhez a rajzolás közben minimálisan **$k - 1$** ceruzafelemelés szükséges. (Ha $k = 0$, azaz minden fokszám páros, $1$ zárt Euler-vonal elég, $0$ felemeléssel; $k = 1$, azaz $2$ páratlan fokú csúcs esetén $1$ nyílt Euler-vonal elég, szintén $0$ felemeléssel.)
:::

---

## 6. feladat

Egy egyszerű gráf minden élét pirosra vagy kékre színeztük úgy, hogy nincs egyszínű kör. Bizonyítsuk be, hogy a gráf csúcsai négy színnel jól színezhetők (vagyis úgy, hogy azonos színű csúcsok között nem fut él).

**Megoldás.**

Jelölje $G = (V, E)$ a gráfot, $E_P$ a piros, $E_K$ a kék élek halmazát ($E = E_P \cup E_K$). Tekintsük külön a csak piros élekből álló $G_P = (V, E_P)$ és a csak kék élekből álló $G_K = (V, E_K)$ feszítő részgráfokat.

Mivel $G$-ben nincs egyszínű kör, sem $G_P$, sem $G_K$ nem tartalmaz kört — vagyis **mindkettő erdő** (körmentes gráf). Minden erdő páros gráf (nincs benne páratlan kör; vagy közvetlenül: minden fa komponensében egy gyökértől mért távolság paritása jó $2$-színezést ad), tehát mind $G_P$, mind $G_K$ jól színezhető $2$ színnel:
- Legyen $c_P : V \to \{0, 1\}$ egy jó csúcsszínezése $G_P$-nek.
- Legyen $c_K : V \to \{0, 1\}$ egy jó csúcsszínezése $G_K$-nak.

Definiáljuk $G$ csúcsain a $c : V \to \{0, 1\} \times \{0, 1\}$ színezést a két szín párba állításával:
$$c(v) = \big(c_P(v),\, c_K(v)\big).$$
Ennek a színezésnek legfeljebb $2 \cdot 2 = 4$ különböző színe van: $(0,0)$, $(0,1)$, $(1,0)$ és $(1,1)$.

Ellenőrizzük, hogy $c$ jó színezése $G$-nek: legyen $uv \in E(G)$ tetszőleges él.
- Ha $uv$ piros ($uv \in E_P$), akkor $c_P(u) \neq c_P(v)$, így $c(u) \neq c(v)$.
- Ha $uv$ kék ($uv \in E_K$), akkor $c_K(u) \neq c_K(v)$, így $c(u) \neq c(v)$.

Tehát $G$ egyetlen élének két végpontja sem kapja ugyanazt a színt, vagyis $G$ jól színezhető négy színnel ($\chi(G) \le 4$). $\blacksquare$

::: elmelet
**Elméleti háttér — szorzatszínezés és degeneráltság.** A bizonyítás a színezések szorzatának módszerét használja: ha egy gráf élhalmaza felbontható $G_1$ és $G_2$ részgráfokra, akkor $\chi(G) \le \chi(G_1)\cdot\chi(G_2)$. Egy másik, szintén elegáns bizonyítás a **degeneráltságon** alapul: $G$ minden nemüres $H$ feszített részgráfjában a piros és a kék részgráf is erdő, így $|E(H)| \le (|V(H)| - 1) + (|V(H)| - 1) = 2|V(H)| - 2$. A kézfogási lemma szerint $H$-ban a fokszámok átlaga $\frac{2|E(H)|}{|V(H)|} \le 4 - \frac{4}{|V(H)|} < 4$, tehát van legfeljebb $3$-adfokú csúcsa. Indukcióval (a legfeljebb $3$-adfokú csúcs levágásával, majd mohó visszaszínezéssel) azonnal adódik $\chi(G) \le 4$. (Érdemes megjegyezni, hogy $K_4$ színezhető két színnel egyszínű kör nélkül — pl. egy $P_4$ piros, a komplementere $P_4$ kék —, $K_5$-ben viszont $10$ él van, míg két erdőnek legfeljebb $4 + 4 = 8$ éle lehet, így $K_5$ nem bontható fel két erdőre.)
:::

# Kombinatorika 1 – Gyakorló feladatsor: Lineáris rekurziók – megoldások

### Kombinatorika 1 normál · Gyakorló feladatsor megoldásai

## 1. feladat

Oldd meg az alábbi rekurziókat!

a) $a_1 = 2$, $a_2 = 7$, $n > 2$-re $a_n = 2a_{n-1} + 3a_{n-2}$;

b) $a_1 = 2$, $a_2 = 6$, $n > 2$-re $a_n = 2a_{n-1} - 2a_{n-2}$; *(Különböző komplex gyökök esetén ugyanúgy kell eljárni, mint különböző valós gyökök esetén, a végeredmény valós lesz.)*

c) $a_1 = 1$, $a_2 = 3$, $n > 2$-re pedig $a_n = 10a_{n-1} - 25a_{n-2}$.

**Megoldás.**

**a)** A karakterisztikus egyenlet:
$$r^2 - 2r - 3 = 0 \iff (r - 3)(r + 1) = 0 \implies r_1 = 3, \quad r_2 = -1.$$
Mivel a gyökök különbözők, az általános megoldás $a_n = c_1 \cdot 3^n + c_2 \cdot (-1)^n$. A kezdőfeltételekből ($n = 1, 2$):
$$\begin{aligned}
n &= 1: & 3c_1 - c_2 &= 2, \\
n &= 2: & 9c_1 + c_2 &= 7.
\end{aligned}$$
A két egyenletet összeadva $12c_1 = 9 \implies c_1 = \frac{3}{4}$, innen $c_2 = \frac{9}{4} - 2 = \frac{1}{4}$. Tehát minden $n \ge 1$-re:
$$a_n = \frac{3}{4} \cdot 3^n + \frac{1}{4} \cdot (-1)^n = \mathbf{\frac{3^{n+1} + (-1)^n}{4}}.$$
*(Megjegyzés: $a_0 = \frac{3 + 1}{4} = 1$-re is teljesül a rekurzió, hiszen $2a_1 + 3a_0 = 4 + 3 = 7 = a_2$.)*

**b)** A karakterisztikus egyenlet:
$$r^2 - 2r + 2 = 0 \implies r_{1,2} = \frac{2 \pm \sqrt{4 - 8}}{2} = 1 \pm i.$$
Mivel a két komplex gyök különböző, itt is $a_n = c_1(1 + i)^n + c_2(1 - i)^n$ alakban keressük a megoldást. (Számolási könnyebbségként a rekurzióból meghatározhatjuk $a_0$-t is: $a_2 = 2a_1 - 2a_0 \implies 6 = 4 - 2a_0 \implies a_0 = -1$.) Ekkor $n = 0$ és $n = 1$-re:
$$\begin{aligned}
n &= 0: & c_1 + c_2 &= -1, \\
n &= 1: & (1 + i)c_1 + (1 - i)c_2 &= (c_1 + c_2) + i(c_1 - c_2) = 2.
\end{aligned}$$
Behelyettesítve $c_1 + c_2 = -1$-et: $i(c_1 - c_2) = 3 \implies c_1 - c_2 = -3i$. Innen $c_1 = \frac{-1 - 3i}{2}$ és $c_2 = \frac{-1 + 3i}{2}$, így a komplex alak minden $n \ge 1$-re:
$$a_n = \mathbf{\frac{(-1 - 3i)(1 + i)^n + (-1 + 3i)(1 - i)^n}{2}}.$$

*Trigonometrikus (valós) alak:* Írjuk fel az $1 \pm i$ gyököket trigonometrikus alakban: $|1 \pm i| = \sqrt{2}$, szögük $\pm\frac{\pi}{4}$, tehát $(1 \pm i)^n = 2^{n/2}\left(\cos\frac{n\pi}{4} \pm i\sin\frac{n\pi}{4}\right)$. Behelyettesítve:
$$a_n = 2^{n/2}\left[(c_1 + c_2)\cos\frac{n\pi}{4} + i(c_1 - c_2)\sin\frac{n\pi}{4}\right] = \mathbf{2^{n/2}\left(3\sin\frac{n\pi}{4} - \cos\frac{n\pi}{4}\right)} \qquad (n \ge 1).$$

*Kifejtés maradékosztályonként:* Mivel $(1 \pm i)^4 = (\pm 2i)^2 = -4$, az $n = 4k + r$ ($k \ge 0$, $r \in \{1, 2, 3, 4\}$) alakú indexekre $a_{4k+r} = (-4)^k a_r$:
- $a_{4k+1} = 2(-4)^k$,
- $a_{4k+2} = 6(-4)^k$,
- $a_{4k+3} = 8(-4)^k$,
- $a_{4k+4} = 4(-4)^k$.

**c)** A karakterisztikus egyenlet:
$$r^2 - 10r + 25 = 0 \iff (r - 5)^2 = 0,$$
tehát $r = 5$ **kétszeres gyök**. Ekkor az általános megoldás $a_n = (c_1 + c_2 n)\cdot 5^n$. A kezdőfeltételekből ($n = 1, 2$):
$$\begin{aligned}
n &= 1: & 5(c_1 + c_2) &= 1 \implies c_1 + c_2 = \frac{1}{5}, \\
n &= 2: & 25(c_1 + 2c_2) &= 3 \implies c_1 + 2c_2 = \frac{3}{25}.
\end{aligned}$$
Kivonva az elsőből a másodikat (vagy a másodikból az elsőt): $c_2 = \frac{3}{25} - \frac{5}{25} = -\frac{2}{25}$, majd $c_1 = \frac{5}{25} + \frac{2}{25} = \frac{7}{25}$. Tehát minden $n \ge 1$-re:
$$a_n = \left(\frac{7}{25} - \frac{2}{25}n\right) 5^n = \mathbf{(7 - 2n)5^{n-2}}.$$

::: elmelet
**Elméleti háttér — a másodrendű karakterisztikus egyenlet három esete.** Az $a_n = c_1 a_{n-1} + c_2 a_{n-2}$ rekurzió karakterisztikus egyenlete $r^2 - c_1 r - c_2 = 0$:
1. Ha két különböző valós gyök van ($r_1 \neq r_2$), $a_n = A r_1^n + B r_2^n$.
2. Ha két konjugált komplex gyök van ($r_{1,2} = \rho e^{\pm i\varphi}$), a komplex alak ugyanúgy érvényes, amely valós formában $\rho^n(u\cos(n\varphi) + v\sin(n\varphi))$ oszcilláló sorozatot ad.
3. Ha $r_0$ kétszeres gyök, az alaptér bázisa $r_0^n$ és $n r_0^n$, így $a_n = (A + Bn)r_0^n$.
:::

---

## 2. feladat

Jelölje $a_n$ azt, hogy

a) hány $n$ betűs szó készíthető az $a, b$ és $c$ betűkből, ha nincs két $b$ egymás mellett;

b) az $\{1, 2, \dots, n\}$ halmaznak hány olyan részhalmaza van, amiben nincs két szomszédos szám;

c) hányféleképpen költhet el egy turista $n$ eurót, ha minden nap egyet vásárol az alábbiak közül: fagyi ($1$ euró), képeslap ($1$ euró), buszjegy ($2$ euró);

d) hány $n$ betűs szó készíthető az $a, b$ és $c$ betűkből, ha nincs benne $bc$ ($cb$ lehet).

Mennyi $a_1, a_2$? Írj fel rekurziót $a_n$-re! Mennyi $a_0$?

**Megoldás.**

Mindegyik esetben $a_0 = \mathbf{1}$ (egy üres szó / az üres halmaz / $0$ euró elköltése egyetlen mód, azaz „nem vásárolunk semmit”), és az alábbi rekurziók $n \ge 2$-re érvényesek.

**a) $\{a, b, c\}$-szavak $bb$ nélkül:**
- Kis értékek: $a_0 = 1$, $a_1 = \mathbf{3}$ ($a, b, c$), $a_2 = 3^2 - 1 = \mathbf{8}$ (csak $bb$ tiltott).
- Rekurzió ($n \ge 2$): Nézzük egy jó $n$ betűs szó **első** betűjét (vagy utolsó betűjét):
  - Ha az első betű $a$ vagy $c$ ($2$ lehetőség), a maradék $(n - 1)$ betű tetszőleges jó szó lehet: $2a_{n-1}$ lehetőség.
  - Ha az első betű $b$, akkor a második betű nem lehet $b$, így a második betű $a$ vagy $c$ ($2$ lehetőség), az ezután következő $(n - 2)$ betű pedig ismét tetszőleges jó szó: $2a_{n-2}$ lehetőség.
  A két eset kizárja egymást:
  $$\mathbf{a_n = 2a_{n-1} + 2a_{n-2}} \qquad (n \ge 2).$$

**b) Szomszédos elemeket nem tartalmazó részhalmazok az $\{1, \dots, n\}$-ből:**
- Kis értékek: $a_0 = 1$, $a_1 = \mathbf{2}$ ($\emptyset, \{1\}$), $a_2 = \mathbf{3}$ ($\emptyset, \{1\}, \{2\}$).
- Rekurzió ($n \ge 2$): Döntsünk az $n$ szám beválasztásáról:
  - Ha $n \notin R$, akkor $R \subseteq \{1, \dots, n - 1\}$ tetszőleges jó részhalmaz: $a_{n-1}$ lehetőség.
  - Ha $n \in R$, akkor $(n - 1) \notin R$, így $R \setminus \{n\} \subseteq \{1, \dots, n - 2\}$ tetszőleges jó részhalmaz: $a_{n-2}$ lehetőség.
  Összesen (ez éppen a Fibonacci-sorozat eltolva, $a_n = F_{n+2}$):
  $$\mathbf{a_n = a_{n-1} + a_{n-2}} \qquad (n \ge 2).$$

**c) $n$ euró elköltése ($1$ € fagyi, $1$ € képeslap, $2$ € buszjegy):**
- Kis értékek: $a_0 = 1$, $a_1 = \mathbf{2}$ (fagyi vagy képeslap), $a_2 = 2 \cdot 2 + 1 = \mathbf{5}$ (két $1$ €-s vásárlás $4$-féleképpen + $1$ buszjegy).
- Rekurzió ($n \ge 2$): Az első napon választott termék ára szerint:
  - Ha $1$ euróst veszünk ($2$-féle: fagyi vagy képeslap), a maradék $n - 1$ euróra $a_{n-1}$ mód marad: $2a_{n-1}$.
  - Ha $2$ euróst veszünk ($1$-féle: buszjegy), a maradék $n - 2$ euróra $a_{n-2}$ mód marad: $a_{n-2}$.
  Összesen:
  $$\mathbf{a_n = 2a_{n-1} + a_{n-2}} \qquad (n \ge 2).$$

**d) $\{a, b, c\}$-szavak $bc$ nélkül ($cb$ megengedett):**
- Kis értékek: $a_0 = 1$, $a_1 = \mathbf{3}$ ($a, b, c$), $a_2 = 3^2 - 1 = \mathbf{8}$ (csak $bc$ tiltott).
- Rekurzió ($n \ge 2$): Elemezzük egy $bc$-mentes $n$-betűs szó első betűjét ($n \ge 2$):
  - Ha az első betű $a$ vagy $c$, elé tehetjük tetszőleges jó $(n - 1)$-betűs szó elé, hiszen sem $a\dots$, sem $c\dots$ kezdet nem hoz létre $bc$ részszót! Ez **$2a_{n-1}$** szó.
  - Ha az első betű $b$, akkor a maradék $(n - 1)$ hosszú szó jó kell legyen, *és nem kezdődhet $c$-vel*. Az összes jó $(n - 1)$ hosszú szó száma $a_{n-1}$, és pontosan $a_{n-2}$ darab kezdődik közülük $c$-vel (mivel minden jó $(n - 2)$-betűs szó elé szabad $c$-t írni!). Így a $b$-vel kezdődő jó szavak száma $a_{n-1} - a_{n-2}$.
  Összeadva a két csoportot:
  $$a_n = 2a_{n-1} + (a_{n-1} - a_{n-2}) = \mathbf{3a_{n-1} - a_{n-2}} \qquad (n \ge 2).$$
  *(Ellenőrzés: $a_2 = 3 \cdot 3 - 1 = 8$; $a_3 = 3 \cdot 8 - 3 = 21$, és valóban a $27$ hárombetűs szóból a $bc*$ ($3$) és $*bc$ ($3$) szavak diszjunktak, így $27 - 6 = 21$ jó szó van.)*

::: elmelet
**Elméleti háttér — rekurziófelírás esetszétválasztással és kivonással.** Az **a–c)** típusoknál az első lépés rögzítése azonnal kisebb hosszúságú azonos típusú feladatra redukál. A **d)** feladat trükkje különösen fontos: egy tiltott $bc$ párnál a $b$-vel kezdődő folytatások száma nem közvetlenül $k \cdot a_{n-2}$, hanem „összes $(n-1)$-es jó szó mínusz $c$-vel kezdődő jó szavak” ($a_{n-1} - a_{n-2}$), ami először vezet negatív ($-a_{n-2}$) tagot tartalmazó rekurzióhoz!
:::

---

## 3. feladat

Adj meg olyan rekurziót, melynek megoldása
a) $a_n = 5 \cdot 2^n - 3 \cdot 5^n$;
b) $a_n = n \cdot \pi^n$!

**Megoldás.**

**a)** A képlet két exponenciális tag lineáris kombinációja, amelyek alapjai $r_1 = 2$ és $r_2 = 5$. Ezért olyan másodrendű lineáris rekurziót keresünk, amelynek a karakterisztikus gyökei $2$ és $5$:
$$(r - 2)(r - 5) = r^2 - 7r + 10 = 0 \implies r^2 = 7r - 10.$$
Ennek megfelelő rekurzió:
$$a_n = 7a_{n-1} - 10a_{n-2} \qquad (n \ge 3).$$
Számoljuk ki a kezdeti értékeket ($n = 1, 2$):
$$a_1 = 5 \cdot 2 - 3 \cdot 5 = 10 - 15 = -5, \qquad a_2 = 5 \cdot 4 - 3 \cdot 25 = 20 - 75 = -55.$$
*(Vagy $a_0 = 5 - 3 = 2, a_1 = -5$-tel már $n \ge 2$-től érvényes.)*

**Válasz:** $a_1 = -5$, $a_2 = -55$, és $n \ge 3$-ra $\mathbf{a_n = 7a_{n-1} - 10a_{n-2}}$.

**b)** Az $a_n = n \cdot \pi^n$ alak ($0 \cdot \pi^n + 1 \cdot n\pi^n$) akkor jelenik meg a megoldásban, ha $r = \pi$ **kétszeres gyöke** a karakterisztikus egyenletnek:
$$(r - \pi)^2 = r^2 - 2\pi r + \pi^2 = 0 \implies r^2 = 2\pi r - \pi^2.$$
Ennek megfelelő rekurzió:
$$a_n = 2\pi a_{n-1} - \pi^2 a_{n-2} \qquad (n \ge 3).$$
Kezdeti értékek ($n = 1, 2$):
$$a_1 = 1 \cdot \pi^1 = \pi, \qquad a_2 = 2 \cdot \pi^2 = 2\pi^2.$$
*(Megjegyzés: $a_0 = 0$-val már $n \ge 2$-re is működik.)*

**Válasz:** $a_1 = \pi$, $a_2 = 2\pi^2$, és $n \ge 3$-ra $\mathbf{a_n = 2\pi a_{n-1} - \pi^2 a_{n-2}}$.

::: elmelet
**Elméleti háttér — rekurzió visszaállítása zárt alakból.** A $(r - r_1)(r - r_2) = 0$ vagy többszörös gyök esetén $(r - r_0)^k = 0$ karakterisztikus polinom kibontása közvetlenül megadja a legkisebb rendű homogén lineáris rekurziót, az adott képlet $n = 1, 2, \dots$-re való behelyettesítése pedig egyértelműen rögzíti a kezdőfeltételeket.
:::

---

## 4. feladat

Jelölje $a_n$ azt, hogy hányféleképpen költhet el egy gyerek $n$ eurót, ha minden nap egy vagy két gombóc fagyit vesz a hatféléből, gombóconként $2$ euróért (a két gombóc sorrendje nem számít, és egyforma ízek is választhatók). Add meg $a_n$-et rekurzióval! *(Megoldani nem kell.)*

**Megoldás.**

Mivel egy gombóc ára $2$ euró, a gyerek naponta:
- vagy **egy gombócot** vesz **$2$ euróért**: erre $\binom{6}{1} = 6$-féle lehetőség van (a $6$ ízből $1$);
- vagy **két gombócot** vesz **$4$ euróért**: mivel a két gombóc sorrendje nem számít, és azonos íz is választható, ez $6$-ból $2$ ismétléses kombinációja (vagy $6$ különböző ízű gombócpár $+$ $6$ egyforma ízű gombócpár):
  $$\binom{6 + 2 - 1}{2} = \binom{7}{2} = 15 + 6 = 21 \text{ lehetőség}.$$

**Kezdőértékek ($0 \le n \le 3$):**
- $a_0 = \mathbf{1}$ ($0$ eurót $1$-féleképpen költ el: nem vesz semmit).
- $a_1 = \mathbf{0}$, $a_3 = \mathbf{0}$ (valójában minden páratlan $n$-re $a_n = 0$, mert minden vásárlás páros összegű).
- $a_2 = \mathbf{6}$ ($2$ euróból pontosan $1$ napon vesz $1$ gombócot).

**Rekurzió ($n \ge 4$):** Ha $n \ge 4$, nézzük az első napi vásárlást:
- Ha az első nap $1$ gombócot vesz ($2$ euró, $6$ lehetőség), marad $n - 2$ eurója: $6a_{n-2}$ mód.
- Ha az első nap $2$ gombócot vesz ($4$ euró, $21$ lehetőség), marad $n - 4$ eurója: $21a_{n-4}$ mód.

Így a rekurzió és a hozzá tartozó kezdőfeltételek:
$$\mathbf{a_0 = 1, \quad a_1 = 0, \quad a_2 = 6, \quad a_3 = 0, \qquad a_n = 6a_{n-2} + 21a_{n-4} \quad (n \ge 4).}$$

*(Megjegyzés: ha gombóconként $1$ egységnyi párokra — azaz $k = n/2$ gombócra — indexeljük át páros $n = 2k$ esetén a $b_k = a_{2k}$ sorozatot, akkor a $b_0 = 1$, $b_1 = 6$, $b_k = 6b_{k-1} + 21b_{k-2}$ másodrendű rekurziót kapjuk.)*

::: elmelet
**Elméleti háttér — magasabb rendű és páros lépésközű rekurziók.** Amikor az egyes döntések költsége több napra/lépésre ugrik ($2$ euró és $4$ euró), a rekurzió rendje a legnagyobb lépésköz (itt $4$), ezért $4$ kezdőértékre van szükség az egyértelmű meghatározáshoz. A $2$ fagyigombóc sorrendnélküli és ismétlést megengedő választása az ismétléses kombináció ($\binom{n+k-1}{k}$) szép alkalmazása.
:::

# Kombinatorika 1 – Gyakorló feladatsor: Skatulyaelv – megoldások

### Kombinatorika 1 normál · Gyakorló feladatsor megoldásai

## 1. feladat

Egy bűvész cilinderében $3$ nyúl és $5$ galamb van. A cilinderből véletlenszerűen varázsolja elő az állatokat. Eddig kihúzott $5$ állatot. A következő állítások közül melyik igaz biztosan a kihúzott állatokra?

- $A$: Van közöttük két nyúl.
- $B$: Van közöttük két galamb.
- $C$: Van közöttük két egyforma fajta állat.
- $D$: Van közöttük galamb.

a) Mit mondhatunk a cilinderben maradt $3$ állatról?

b) Legkevesebb hány állatot kell kihúzni, hogy az $A$ állítás biztosan igaz legyen?

c) Legkevesebb hány állatot kell kihúzni, hogy a $B$ állítás biztosan igaz legyen?

d) Legkevesebb hány állatot kell kihúzni, hogy a $C$ állítás biztosan igaz legyen?

e) Legkevesebb hány állatot kell kihúzni, hogy a $D$ állítás biztosan igaz legyen?

f) Legkevesebb hány állatot kell kihúzni, hogy az $A$ és $B$ állítás biztosan igaz legyen?

g) Legkevesebb hány állatot kell kihúzni, hogy az $A$ vagy $D$ állítás biztosan igaz legyen?

**Megoldás.**

Mivel legfeljebb $3$ nyúl van összesen, $5$ kihúzott állat között legalább $5 - 3 = 2$ galamb biztosan található (ezért **$B$, $C$ és $D$ biztosan igaz**; $A$ viszont hamis lehet, hiszen kihúzhatta mind az $5$ galambot).

- **a)** A cilinderben $8 - 5 = 3$ állat maradt. Mivel $2$ fajta állat létezik, a skatulyaelv szerint e $3$ állat között **biztosan van legalább kettő azonos fajtából** (vagyis vagy legalább $2$ nyúl, vagy legalább $2$ galamb maradt bent; konkrétan lehetséges $3$ nyúl, $2$ nyúl $+$ $1$ galamb, $1$ nyúl $+$ $2$ galamb és $3$ galamb is).
- **b)** Az $A$ állításhoz (legalább $2$ nyúl): legrosszabb esetben először kihúzza mind az $5$ galambot, ezután kell még $2$ nyúl: $5 + 2 = \mathbf{7}$ állat.
- **c)** A $B$ állításhoz (legalább $2$ galamb): legrosszabb esetben először mind a $3$ nyulat húzza ki, majd $2$ galambot: $3 + 2 = \mathbf{5}$ állat.
- **d)** A $C$ állításhoz (két egyforma fajta): $2$ fajta van, ezért skatulyaelvvel $\mathbf{3}$ állat elég (és $2$ kevés az $1$ nyúl $+$ $1$ galamb miatt).
- **e)** A $D$ állításhoz (legalább $1$ galamb): legrosszabb esetben mind a $3$ nyulat húzza ki először, utána $1$ galambot: $3 + 1 = \mathbf{4}$ állat.
- **f)** Az $A$ **és** $B$ együttes teljesüléséhez mindkét alsó határt el kell érni: $\max(7, 5) = \mathbf{7}$ állat ($6$ állatnál lehet $5$ galamb $+$ $1$ nyúl, ami megsérti $A$-t; $7$ állatnál legfeljebb $1$ állat marad bent, így biztosan van legalább $2$ nyúl és legalább $4$ galamb is).
- **g)** Az $A$ **vagy** $D$ teljesüléséhez: mikor *nem* igaz egyik sem? Ha legfeljebb $1$ nyulat húztunk ki ÉS $0$ galambot (vagyis összesen legfeljebb $1$ állatot: $1$ nyulat). Már **$2$** kihúzott állatnál vagy van köztük galamb ($D$ igaz), vagy nincs ($2$ nyúl van, tehát $A$ igaz). A válasz: **$\mathbf{2}$ állat**.

::: elmelet
**Elméleti háttér — logikai „és” / „vagy” feltételek legrosszabb esete.** A „legkevesebb hány húzás biztosítja az állítást?” típusú kérdések mindig az állítás *negációját* kielégítő legnagyobb halmaz méretét $+1$-gyel keresik. Figyeljük meg a **g)** részt: $(A \lor D)$ tagadása $\neg A \land \neg D$, vagyis egyszerre legfeljebb $1$ nyúl és $0$ galamb — ami csak $1$ húzásig lehetséges!
:::

---

## 2. feladat

Az osztály $33$ tanulója közül idegen nyelvként $15$ angolt tanul, $13$ németet és $5$ franciát. Melyik idegen nyelvi csoportról mondhatjuk el, hogy biztosan van a csoportban legalább két olyan tanuló, akik ugyanabban a hónapban születtek?

**Megoldás.**

Az évben $12$ hónap ($12$ skatulya) van. Ahhoz, hogy biztosan legyen két azonos hónapban született tanuló, a csoport létszámának nagyobbnak kell lennie $12$-nél ($> 12$).
- Angol csoport: $15 > 12 \implies$ **biztosan van**.
- Német csoport: $13 > 12 \implies$ **biztosan van**.
- Francia csoport: $5 \le 12 \implies$ **nem biztos** (születhettek mind különböző hónapokban).

**Válasz:** Az **angol** és a **német** nyelvi csoportról mondhatjuk el biztosan.

---

## 3. feladat

Egy osztály $33$ tanulója megírta a magyardolgozatot, amelyet az $1$–$5$ jegyekkel értékeltek. Mutassuk meg, hogy van köztük $7$ olyan tanuló, akik ugyanolyan jegyet kaptak.

**Megoldás.**

Az $5$ lehetséges érdemjegy ($1, 2, 3, 4, 5$) alkotja az $5$ skatulyát, a $33$ dolgozat pedig a golyókat.
Ha mindegyik érdemjegyből legfeljebb $6$ darab volna, akkor összesen legfeljebb $5 \cdot 6 = 30$ dolgozat született volna. Mivel $33 > 30$ (vagyis $\lceil 33/5 \rceil = 7$), a skatulyaelv általános alakja szerint van olyan érdemjegy, amelyet legalább $7$ tanuló kapott meg. $\blacksquare$

---

## 4. feladat

Egy iskolában van $52$ tanár, illetve $745$ diák, akik $20$ osztályba járnak. A következő állítások közül melyik igaz rájuk?

- $A$: Biztosan van két olyan diák, akiknek ugyanazon a napon van a születésnapjuk.
- $B$: Biztosan van olyan osztály, amelybe legalább $38$ tanuló jár.
- $C$: Biztosan van olyan diák, amelyik ugyanazon a napon született, mint valamelyik tanár.
- $D$: Az év minden napján valamelyik diáknak születésnapja van.
- $E$: Biztosan van olyan hónapja az évnek, amikor legalább $5$ tanárnak van születésnapja.

**Megoldás.**

- **$A$: Igaz!** Egy évben legfeljebb $366$ nap (szökőnappal együtt) van; mivel $745 > 366$, a skatulyaelv szerint biztosan van két azonos napon született diák.
- **$B$: Igaz!** Ha mind a $20$ osztályba legfeljebb $37$ tanuló járna, legfeljebb $20 \cdot 37 = 740$ diák lenne az iskolában; mivel $745 > 740$, legalább egy osztályban van legalább $38$ tanuló.
- **$C$: Nem biztos!** Például születhetett minden tanár január $1$-jén, míg minden diák január $2$-án (szökőnappal sem kényszeríthető egybeesés, amíg nem minden nap foglalt tanárokkal vagy diákokkal).
- **$D$: Nem biztos!** Mind a $745$ diák születhetett ugyanazon a napon (vagy az év első három napján).
- **$E$: Igaz!** $12$ hónap van, és $52 > 12 \cdot 4 = 48$, így a skatulyaelv alapján legalább egy hónapban van legalább $5$ tanárnak születésnapja.

**Válasz:** Az **$A$, $B$ és $E$** állítások igazak biztosan.

---

## 5. feladat

Egy dobozban háromféle golyó van: $14$ piros, $17$ kék és $21$ zöld. Legkevesebb hány golyót kell visszatevés nélkül véletlenszerűen kihúzni, hogy a kihúzott golyók között legyen:

a) legalább kettő azonos színű;

b) mindhárom színből legalább egy;

c) legalább két zöld;

d) legalább két piros?

**Megoldás.**

- **a) Legalább kettő azonos színű:** $3$ szín (skatulya) van, így $3 + 1 = \mathbf{4}$ golyó.
- **b) Mindhárom színből legalább egy:** A legrosszabb eset az, ha előbb kihúzzuk a két legnagyobb létszámú színt (összesen $17$ kéket és $21$ zöldet), majd a következő már biztosan piros lesz: $17 + 21 + 1 = \mathbf{39}$ golyó.
- **c) Legalább két zöld:** Legrosszabb esetben kihúzzuk az összes nem-zöld golyót ($14$ piros $+$ $17$ kék), majd még $2$ zöldet: $14 + 17 + 2 = \mathbf{33}$ golyó.
- **d) Legalább két piros:** Legrosszabb esetben kihúzzuk az összes nem-piros golyót ($17$ kék $+$ $21$ zöld), majd még $2$ pirosat: $17 + 21 + 2 = \mathbf{40}$ golyó.

---

## 6. feladat

Egy dobozban háromféle golyó van: $4$ piros, $7$ kék és $11$ zöld. Visszatevés nélkül, véletlenszerűen kivettünk $5$ golyót. A következő állítások közül melyek igazak biztosan a dobozban maradt golyókra?

- $A$: Nincsen köztük piros golyó.
- $B$: Mindhárom színből maradt.
- $C$: Maradt kék golyó.
- $D$: Legalább kétféle színű golyó maradt.

**Megoldás.**

Összesen $4 + 7 + 11 = 22$ golyó volt, így $5$ kivétele után $17$ golyó maradt a dobozban.
- **$A$: Nem biztos!** Ha például $5$ zöldet vettünk ki, maradt $4$ piros is.
- **$B$: Nem biztos!** Ha például kihúztuk mind a $4$ pirosat és $1$ kéket, akkor piros már nem maradt.
- **$C$: Igaz!** Eredetileg $7$ kék golyó volt; mivel csak $5$-öt vettünk ki, legalább $7 - 5 = 2 \ge 1$ kék golyó biztosan maradt.
- **$D$: Igaz!** Ugyanazért: mind kék ($7 > 5$), mind zöld ($11 > 5$) biztosan maradt a dobozban (ráadásul a legtöbb azonos színű golyó is csak $11$, míg bent $17$ golyó maradt).

**Válasz:** A **$C$ és $D$** állítások igazak biztosan.

---

## 7. feladat

a) Gabi fiókjában nagy összevisszaságban $5$ pár különböző kesztyű van (a balkezes kesztyű különbözik a jobbkezestől). Legkevesebb hány kesztyűt kell odafigyelés nélkül kirántania, hogy a kivett kesztyűk között biztosan legyen egy összeillő pár?

b) Zsuzsi fiókjában nagy összevisszaságban $5$ pár egyforma kesztyű van (a balkezes kesztyű különbözik a jobbkezestől). Legkevesebb hány kesztyűt kell odafigyelés nélkül kirántania, hogy a kivett kesztyűk között biztosan legyen egy összeillő pár?

**Megoldás.**

- **a)** Mivel az $5$ pár kesztyű *különböző* (pl. $5$ eltérő színű/mintájú pár), egy összeillő párhoz ugyanazon pár bal és jobb kesztyűjét kell kivennünk. Az $5$ pár jelenti az $5$ skatulyát: legfeljebb $5$ kesztyűt vehetünk ki úgy, hogy minden párból legfeljebb $1$ kerüljön a kezünkbe (például az $5$ balkezest). A **$6.$** kesztyű már biztosan kiegészít egy párt $\implies \mathbf{6}$ kesztyű.
- **b)** Mivel mind az $5$ pár *egyforma*, bármely balkezes kesztyű párba áll bármely jobbkezessel! Itt a skatulya a kéz (bal és jobb, mindegyikből $5$ darab van). Legrosszabb esetben kihúzzuk mind az $5$ egyforma oldali (pl. balkezes) kesztyűt; a következő már szükségképpen a másik oldali $\implies$ itt is $5 + 1 = \mathbf{6}$ kesztyű.

::: elmelet
**Elméleti háttér — azonos végeredmény két különböző skatulyaelvből.** Érdemes megfigyelni, hogy bár mindkét részfeladat eredménye $6$, a mechanizmus más: az **a)**-ban $5$ skatulyából (*párokból*) húzunk egyet-egyet, míg a **b)**-ben csak $2$ skatulyából (*bal/jobb*), és az $5$-ös határt a készlet mérete adja ($10$ párnál például a válaszaik $11$ és $11$ maradnának, míg páratlan számú bal/jobb esetén elválnának!).
:::

---

## 8. feladat

Egy ládában négyfajta alma van, minden fajtából egyenlő mennyiségű, összesen $100$ darab. Hány almát kell bekötött szemmel kivenni, hogy valamelyik fajtából legalább $10$ alma biztosan legyen? Hány almát kell bekötött szemmel kivenni, hogy mindegyik fajtából legalább $1$ alma biztosan legyen?

**Megoldás.**

- **Valamelyik fajtából legalább $10$:** Ha mindegyikből legfeljebb $9$-et húznánk, az legfeljebb $4 \cdot 9 = 36$ alma volna. Tehát $36 + 1 = \mathbf{37}$ almát kell kivenni.
- **Mindegyik fajtából legalább $1$:** Legrosszabb esetben $3$ fajta összes almáját kihúzzuk ($3 \cdot 25 = 75$ db), mielőtt a $4.$ fajtához nyúlnánk: $75 + 1 = \mathbf{76}$ almát kell kivenni.

---

## 9. feladat

Egy sötét szobában egy fiókban $12$ piros és $12$ kék zokni van.

a) Legkevesebb hány zoknit kell kivennem a fiókból ahhoz, hogy biztosan legyen legalább két azonos színű zokni köztük?

b) Legkevesebb hány zoknit kell kivennem, hogy biztosan legyen köztük két piros zokni?

**Megoldás.**

- **a) Két azonos színű:** $2$ szín (skatulya) van, így $2 + 1 = \mathbf{3}$ zokni.
- **b) Két piros:** Legrosszabb esetben kihúzzuk mind a $12$ kék zoknit, majd $2$ pirosat: $12 + 2 = \mathbf{14}$ zokni.

---

## 10. feladat

Tegyük fel, hogy valahány kék és valahány piros zokni van egy fiókban, és tudjuk, hogy legalább annyi zoknit kell kivennem ahhoz, hogy biztosan legyen egy pár egyforma színű zoknim, mint amennyit ahhoz kell minimálisan kivenni, hogy biztosan legyen két különböző színű zoknim. Hány zokni van a fiókban?

**Megoldás.**

- Két **egyforma** színű zokni biztos kivételéhez ($k, p \ge 1$ és $\max(k, p) \ge 2$ esetén) pontosan **$3$** zoknit kell kivenni (két zokni lehet $1$ kék $+$ $1$ piros, háromnál a skatulyaelv garantálja az egyezést).
- Két **különböző** színű zokni biztos kivételéhez legrosszabb esetben kihúzzuk a gyakoribb szín összes darabját, tehát **$\max(k, p) + 1$** zoknit kell minimálisan kivenni.

A feltétel szerint:
$$3 \ge \max(k, p) + 1 \implies \max(k, p) \le 2.$$
Mivel egy egyforma színű pár létezéséhez $\max(k, p) \ge 2$ szükséges, ezért szükségképpen **$\max(k, p) = 2$** (és mindkét esetben pontosan $3 = 3$ teljesül). A másik szín darabszáma ($\min(k, p) \ge 1$) tehát $1$ vagy $2$ lehet:
- **$2$ az egyik, $1$ a másik színből:** összesen **$3$ zokni**;
- **$2$ kék és $2$ piros:** összesen **$4$ zokni**.

**Válasz:** A fiókban **$3$ vagy $4$ zokni** van (vagy $2+1$, vagy $2+2$ eloszlásban).

---

## 11. feladat

Egy lemezre írjunk „$1$”-t, két lemezre „$2$”-t, háromra „$3$”-t, és így tovább, harmincra „$30$”-at. Tegyük a lemezeket egy dobozba, ebből húzunk véletlenszerűen lemezeket anélkül, hogy visszatennénk. Legkevesebb hány lemezt kell kihúzni ahhoz, hogy biztosan legyen legalább $10$ lemez, amelyre ugyanaz a szám van írva?

**Megoldás.**

Keressük meg, legfeljebb hány lemezt tudunk úgy kihúzni, hogy egyik számból se legyen $10$ darab:
- Az $1, 2, \dots, 9$ számokból *mindegyikből kevesebb mint $10$* van összesen, ezért ezeket maradéktalanul kihúzhatjuk: $1 + 2 + \dots + 9 = \frac{9 \cdot 10}{2} = 45$ lemez.
- A $10, 11, \dots, 30$ számok ($21$ féle szám) mindegyikéből legfeljebb $9$-$9$ darabot húzhatunk ki: $21 \cdot 9 = 189$ lemez.

Így legfeljebb $45 + 189 = 234$ lemez húzható ki a feltétel sérülése nélkül, tehát a válasz:
$$234 + 1 = \mathbf{235} \text{ lemez}.$$

---

## 12. feladat

Egy bálon $100$ ember vesz részt, mindegyikük vagy szőke, vagy barna hajú. Tetszőlegesen helyezkednek el négy teremben. Keressük azt a legnagyobb $n$-t, amelyre biztosan találunk olyan termet, amelyben van $n$ ember, akiknek egyforma a hajszíne.

**Megoldás.**

A lehetséges (terem, hajszín) párok száma $4 \cdot 2 = 8$ (ez a $8$ skatulya). Mivel
$$100 = 8 \cdot 12 + 4 > 8 \cdot 12,$$
a skatulyaelv szerint mindig van legalább egy teremben olyan hajszín, amelyhez tartozóknak száma legalább $\lceil 100/8 \rceil = \mathbf{13}$.
Másrészt $n = 14$ már nem garantálható: minden terembe betehetünk $13$ szőkét és $12$ barnát ($4 \cdot 25 = 100$ ember), ekkor egyik teremben sincs $14$ azonos hajszínű ember.

**Válasz:** **$n = 13$**.

---

## 13. feladat

Egy $6\text{ dm}$ oldalú, négyzet alakú céltáblára $10$ lövés érkezik. Mutassuk meg, hogy biztosan van két lövés, amelyek távolsága legfeljebb $3\text{ dm}$.

**Megoldás.**

Osszuk fel a $6\text{ dm} \times 6\text{ dm}$-es négyzetet $3 \times 3 = 9$ darab egybevágó, $2\text{ dm} \times 2\text{ dm}$-es kis négyzetre (a közös határokon lévő pontokat tetszőlegesen rendeljük az egyik érintett kis négyzethez).

Mivel $10$ lövés érkezik a $9$ kis négyzetbe, a skatulyaelv szerint legalább egy $2\text{ dm} \times 2\text{ dm}$-es kis négyzetbe (határával együtt) legalább $2$ lövés esik. Egy $2\text{ dm}$ oldalú négyzet bármely két pontjának távolsága legfeljebb az átlója hossza:
$$\sqrt{2^2 + 2^2} = \sqrt{8} = 2\sqrt{2}\text{ dm} \approx 2{,}83\text{ dm} < 3\text{ dm},$$
tehát e két lövés távolsága biztosan legfeljebb $3\text{ dm}$! $\blacksquare$

---

## 14. feladat

Egy $40\text{ cm}$ oldalú, szabályos hatszög alakú céltáblára $7$ lövés érkezik. Mutassuk meg, hogy van közöttük legalább két olyan, amelyek egymástól mért távolsága nem nagyobb $40\text{ cm}$-nél.

**Megoldás.**

Osszuk fel a szabályos hatszöget a három főátlójával $6$ darab, egyenként $40\text{ cm}$ oldalhosszúságú szabályos háromszögre! (A közös éleken és középponton fekvő lövéseket valamelyik érintett háromszöghöz soroljuk.)

Mivel $7 > 6$ lövésünk van, a skatulyaelv alapján legalább két lövés ugyanabba a kis szabályos háromszögbe (vagy annak határára) esik. Egy $40\text{ cm}$ oldalú szabályos háromszög két pontjának távolsága legfeljebb az oldala hossza, vagyis $40\text{ cm}$. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.88]
  % 13. feladat: 3x3 negyzet (6 dm)
  \begin{scope}[xshift=0cm]
    \fill[blue!10] (0,0) rectangle (0.9,0.9);
    \draw[step=0.9cm, dashed, black!55] (0,0) grid (2.7,2.7);
    \draw[very thick] (0,0) rectangle (2.7,2.7);
    \draw[<->, >=Stealth, red!80!black, thick] (0,0) -- node[midway, fill=white, inner sep=0.8pt, font=\tiny] {$2\sqrt{2} < 3$} (0.9,0.9);
    \node at (1.35, -0.45) {\scriptsize \textbf{13.} $9$ db $2\times 2\text{ dm}$-es négyzet};
  \end{scope}

  % 14. feladat: szabalyos hatszog 6 szabalyos haromszogre bontva
  \begin{scope}[xshift=6.0cm, yshift=1.35cm]
    \fill[green!12] (0,0) -- (0:1.35) -- (60:1.35) -- cycle;
    \foreach \ang in {0, 60, ..., 300} {
      \draw[very thick] (\ang:1.35) -- (\ang+60:1.35);
      \draw[dashed, black!60, thick] (0,0) -- (\ang:1.35);
    }
    \node[font=\tiny] at (30:0.8) {$\le 40\text{ cm}$};
    \node at (0, -1.8) {\scriptsize \textbf{14.} $6$ db $40\text{ cm}$ oldalú szabályos háromszög};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

---

## 15. feladat

Az $1$ egység oldalú négyzetbe helyezzünk el $30$ pontot. Igaz-e, hogy mindig található a pontok között $4$ olyan, hogy ezek egy $0{,}25$ sugarú körlappal lefedhetők? (A körlap egy része kívül lehet a négyzeten.)

**Megoldás.**

**Igaz!** Osszuk fel az $1 \times 1$-es négyzetet $3 \times 3 = \mathbf{9}$ darab egybevágó, $\frac{1}{3} \times \frac{1}{3}$ oldalú kis négyzetre!

Mivel $30 > 9 \cdot 3 = 27$, a skatulyaelv általános alakja szerint legalább egy $\frac{1}{3} \times \frac{1}{3}$-as kis négyzet (határával együtt) tartalmaz legalább $\lceil 30/9 \rceil = \mathbf{4}$ pontot.

Ennek a kis négyzetnek a köré írható kör sugara (a félátló):
$$r = \frac{1}{2}\sqrt{\left(\frac{1}{3}\right)^2 + \left(\frac{1}{3}\right)^2} = \frac{\sqrt{2}}{6} = \sqrt{\frac{2}{36}} = \sqrt{\frac{1}{18}} < \sqrt{\frac{1}{16}} = \frac{1}{4} = 0{,}25.$$
Ezért a kis négyzet középpontja köré írt $0{,}25$ sugarú körlap az egész kis négyzetet — benne a $4$ pontot is — teljes egészében lefedi! $\blacksquare$

---

## 16. feladat

Adott a síkon $18$ egyenes úgy, hogy nincs köztük két párhuzamos. Igaz-e, hogy mindig van köztük kettő, amelyek által bezárt szög legfeljebb $10^\circ$?

**Megoldás.**

**Igaz!** Toljuk el mind a $18$ egyenest önmagával párhuzamosan úgy, hogy mindannyian átmenjenek egy közös $O$ ponton (a párhuzamos eltolás megtartja az egyenesek bezárt szögét).

A $18$ egyenes az $O$ körüli félsíkot ($180^\circ$-ot) $18$ szomszédos szögtartományra osztja (vagy a teljes $360^\circ$-os szöget $36$ körcikkre, amelyek csúcsszögpárokba állva $18$ párt adnak, mindegyik párban azonos szög van). E $18$ szomszédos szög összege $180^\circ$. Ha mindegyik szög szigorúan nagyobb volna $10^\circ$-nál, összegük $> 18 \cdot 10^\circ = 180^\circ$ volna — ellentmondás. Így van két (szomszédos irányú) egyenes, amelyek szöge legfeljebb $\frac{180^\circ}{18} = 10^\circ$. $\blacksquare$

---

## 17*. feladat

Egy téglalapot $13$ egyenes metsz úgy, hogy mindegyik egyenes két olyan négyszögre bontja a téglalapot, amelyek területének aránya $1 : 5$. Mutassuk meg, hogy ekkor van $4$ olyan egyenes, amelyek egy pontban metszik egymást.

**Megoldás.**

Helyezzük el a téglalapot a koordináta-rendszerbe a $[0, a] \times [0, b]$ tartományra ($a, b > 0$). Ahhoz, hogy egy egyenes a téglalapot **két négyszögre** vágja szét, szükségképpen a téglalap két szemközti oldalát kell metszenie (ha két szomszédos oldalt metszene, az egyik rész háromszög, a másik ötszög volna).

- **1. eset (a vízszintes $y = 0$ és $y = b$ oldalakat metszi):**
  Legyenek a metszéspontok $x$-koordinátái $x_1$ és $x_2$; ekkor a két trapéz területe $b \cdot \frac{x_1 + x_2}{2}$ és $b \cdot \frac{(a - x_1) + (a - x_2)}{2} = b \cdot \left(a - \frac{x_1 + x_2}{2}\right)$. A középvonal felezőpontjának $x$-koordinátája $x_m = \frac{x_1 + x_2}{2}$, $y$-koordinátája $\frac{b}{2}$. A területarány pontosan akkor $1 : 5$ (valamelyik irányban), ha
  $$x_m = \frac{1}{6}a \quad \text{vagy} \quad x_m = \frac{5}{6}a.$$
- **2. eset (a függőleges $x = 0$ és $x = a$ oldalakat metszi):**
  Teljes szimmetria miatt a szakasz felezőpontja $(a/2, y_m)$, ahol a területarány pontosan akkor $1 : 5$, ha
  $$y_m = \frac{1}{6}b \quad \text{vagy} \quad y_m = \frac{5}{6}b.$$

Következésképpen minden ilyen egyenes szükségképpen áthalad az alábbi **4 rögzített pont** valamelyikén:
$$P_1 = \left(\frac{a}{6}, \frac{b}{2}\right), \quad P_2 = \left(\frac{5a}{6}, \frac{b}{2}\right), \quad P_3 = \left(\frac{a}{2}, \frac{b}{6}\right), \quad P_4 = \left(\frac{a}{2}, \frac{5b}{6}\right).$$
Ez a $4$ pont alkotja a skatulyákat; mivel $13 > 4 \cdot 3 = 12$, a skatulyaelv alapján legalább $\lceil 13/4 \rceil = \mathbf{4}$ egyenes áthalad ugyanazon a $P_i$ ponton, vagyis $4$ egyenes egy pontban metszi egymást! $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.85,
  pt/.style={circle, draw=black, fill=black, inner sep=1.7pt}
]
  \draw[very thick] (0,0) rectangle (6,3.6);
  \draw[dotted, black!55] (0, 1.8) -- (6, 1.8);
  \draw[dotted, black!55] (3, 0) -- (3, 3.6);
  \node[pt, label=above left:{\scriptsize $P_1$}] (P1) at (1, 1.8) {};
  \node[pt, label=above right:{\scriptsize $P_2$}] (P2) at (5, 1.8) {};
  \node[pt, label=below right:{\scriptsize $P_3$}] (P3) at (3, 0.6) {};
  \node[pt, label=above right:{\scriptsize $P_4$}] (P4) at (3, 3.0) {};
  \draw[thick, red!75!black] (0.3, 0) -- (1.7, 3.6);
  \draw[thick, blue!75!black] (0, 0.25) -- (6, 0.95);
  \node[below] at (0.3, 0) {\tiny $\frac{1}{6} T$};
  \node[below] at (4.5, 0) {\tiny $\frac{5}{6} T$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

---

## 18. feladat

Egy $5\text{ m} \times 6\text{ m} \times 3\text{ m}$-es teremben $100$ légy röpköd. Igaz-e, hogy mindig van köztük kettő, melyek egymástól való távolsága $2\text{ m}$-nél kisebb?

**Megoldás.**

**Igaz!** Osszuk fel az $5 \times 6 \times 3$ méteres téglatestet $1\text{ m} \times 1\text{ m} \times 1\text{ m}$ élű egységkockákra: számuk $5 \cdot 6 \cdot 3 = \mathbf{90}$ (skatulya).

Mivel $100 > 90$ légy van, a skatulyaelv szerint legalább két légy ugyanabba az $1\text{ m}$-es kockába (határával együtt) kerül. Ebben a kockában bármely két pont távolsága legfeljebb a testátló:
$$\sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}\text{ m} \approx 1{,}732\text{ m} < 2\text{ m}.$$
Tehát biztosan van két légy $2\text{ m}$-nél közelebb egymáshoz! $\blacksquare$

---

## 19. feladat

Egy $4$ egység élhosszúságú kocka belsejében véletlenszerűen választunk $2001$ pontot. Mutassuk meg, hogy ezek közül kiválaszthatunk $32$ pontot úgy, hogy akármilyen sorrendben kötjük össze a $32$ pontot zárt törött vonalat alkotva, a törött vonal hossza nem lehet nagyobb, mint $32 \cdot \sqrt{3}$.

**Megoldás.**

Osszuk fel a $4 \times 4 \times 4$-es kockát $4 \cdot 4 \cdot 4 = \mathbf{64}$ darab $1 \times 1 \times 1$-es egységkockára.
Mivel $2001 > 64 \cdot 31 = 1984$, a skatulyaelv általános alakja szerint legalább egy egységkockába (határával együtt) esik legalább $\lceil 2001/64 \rceil = \mathbf{32}$ pont!

Válasszunk ki ebbe az egy egységkockába eső pontok közül $32$-t. Az egységkocka bármely két pontjának távolsága legfeljebb az egységkocka testátlója, azaz $\sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}$. Ha a $32$ pontot akármilyen sorrendben összekötjük egy zárt törött vonallá, az pontosan $32$ szakaszból áll, és mindegyik szakasz hossza legfeljebb $\sqrt{3}$, ezért az összhossza legfeljebb $32\sqrt{3}$! $\blacksquare$

---

## 20. feladat

Egy $10$-tagú társaságban néhányan kezet fogtak egymással. Egyszer mindenkit megkérdeztek, hogy hány emberrel fogott kezet. Van-e mindig két olyan ember, akik ugyanannyi emberrel fogtak kezet a társaságban?

**Megoldás.**

**Igen!** Egy kézfogásszám lehetséges értékei $0, 1, \dots, 9$ ($10$ érték). Azonban a **$0$ és a $9$ nem szerepelhet egyszerre**: ha van olyan ember, aki mind a $9$ másikkal kezet fogott, akkor mindenki fogott vele kezet, vagyis senkinek sem lehet $0$ kézfogása. Tehát legfeljebb $9$ különböző kézfogásszám (skatulya) fordulhat elő a $10$ ember számára $\implies$ a skatulyaelv szerint legalább két ember ugyanannyiszor fogott kezet. $\blacksquare$

---

## 21. feladat

Egy bajnokságban $8$ csapat játszik, mindenki mindenkivel egyszer játszik. A bajnokság közben megszámolták, hogy kinek hány meccse volt addig, és megállapították, hogy mindegyik csapat különböző számú meccset játszott. Helyes volt-e ez a megállapítás?

**Megoldás.**

**Nem helyes (lehetetlen)!** Mivel minden pár legfeljebb egyszer játszik egymással, egy csapat addig lejátszott meccseinek száma $\{0, 1, 2, 3, 4, 5, 6, 7\}$ közül kerülhet ki ($8$ érték). Pontosan mint a 20. feladatban: a $0$ és a $7$ nem fordulhat elő egyidejűleg (ha az egyik csapat mind a $7$ másikkal játszott már, akkor mind a $7$ másik játszott már legalább $1$ meccset). Így legfeljebb $7$ különböző meccsszám lehetséges $8$ csapatra $\implies$ biztosan van két azonos számú meccset játszott csapat. $\blacksquare$

---

## 22. feladat

Legkevesebb hány egész számot kell felírni, hogy biztosan legyen köztük kettő, amelyek különbsége osztható $8$-cal?

**Megoldás.**

Két egész szám különbsége pontosan akkor osztható $8$-cal, ha ugyanaz a $8$-as maradékuk. A lehetséges $8$-as maradékok $\{0, 1, \dots, 7\}$ ($8$ skatulya). $8$ számmal elkerülhető az egyezés (pl. $0, 1, \dots, 7$), míg $8 + 1 = \mathbf{9}$ számmal már biztosan azonos maradékú két szám kerül felírásra. A válasz: **$\mathbf{9}$ szám**.

---

## 23. feladat

a) Igaz-e, hogy ha felírtunk $15$ egymás utáni egész számot, akkor biztosan van köztük kettő, amelyek összege osztható $15$-tel?

b) Igaz-e, hogy ha felírunk $15$ pozitív egész számot, akkor biztosan van köztük kettő, amelyek összege osztható $15$-tel?

c) Legfeljebb hány egész számot írhatunk fel úgy, hogy semelyik kettő összege és semelyik kettő különbsége sem osztható $15$-tel?

**Megoldás.**

- **a) Igaz!** $15$ egymás utáni egész szám között pontosan egyszer szerepel mind a $15$ különböző maradék modulo $15$. Speciálisan található $1 \pmod{15}$ és $14 \pmod{15}$ maradékú szám is; e kettő összege $1 + 14 = 15 \equiv 0 \pmod{15}$. $\blacksquare$
- **b) Hamis!** Ha például felírjuk a tizenöt darab $1$-est (vagy egymástól különbözőként $1, 16, 31, \dots, 211$ számokat, amelyek mind $\equiv 1 \pmod{15}$), bármely két szám összege $\equiv 2 \pmod{15}$, sosem osztható $15$-tel.
- **c)** Egy osztályból (azonos $15$-ös maradékból) legfeljebb $1$ számot választhatunk (különben a különbségük osztható $15$-tel). Továbbá az egymást $15$-re kiegészítő maradékpárokból — $\{1, 14\}, \{2, 13\}, \{3, 12\}, \{4, 11\}, \{5, 10\}, \{6, 9\}, \{7, 8\}$ ($7$ pár) — páronként legfeljebb $1$ számot választhatunk (különben az összegük osztható $15$-tel), a $\{0\}$ osztályból pedig szintén legfeljebb $1$-et.
  Így legfeljebb $1 + 7 = \mathbf{8}$ szám írható fel. Ez el is érhető: például $\{0, 1, 2, 3, 4, 5, 6, 7\}$ esetén semelyik kettő különbsége ($1..7$) és összege ($1..13$) sem osztható $15$-tel!

---

## 24. feladat

Az $1 - 2 - 3 - 4 - 5 - 6 - 7 - \dots - 2001$ kifejezésben zárójelpárok alkalmas elhelyezésével jelölhetjük ki a műveletek elvégzésének sorrendjét. Bizonyítsuk be, hogy vannak olyan zárójelezések, melyek ugyanazt az eredményt adják.

**Megoldás.**

- **Lehetséges eredmények száma:** Bármely zárójelezés kiértékelése egy egész szám, amelynek abszolút értéke nem lehet nagyobb az összes szám összegénél:
  $$M = 1 + 2 + \dots + 2001 = \frac{2001 \cdot 2002}{2} = 2\,003\,001.$$
  Tehát a lehetséges eredmények száma (a $[-M, M]$ intervallum egészei, ez a skatulyák száma) legfeljebb $2M + 1 = 4\,006\,003$ (egészen pontosan még kevesebb, hiszen minden összeg azonos paritású és az $1$-es pozitív, a $2$-es negatív előjellel szerepel).
- **Zárójelezések száma:** Nézzük például a páratlan–páros számpárokat $(3, 4), (5, 6), \dots, (1999, 2000)$ — ez $999$ diszjunkt pár! Minden ilyen $(2k+1, 2k+2)$ párnál kétféleképpen járhatunk el egymástól függetlenül: vagy zárójelbe tesszük a párt mint $-\big((2k+1) - (2k+2)\big)$, vagy nem teszünk rá belső zárójelet mint $-(2k+1) - (2k+2)$. Ez egymástól különböző **$2^{999}$** szintaktikai zárójelezést ad! *(A teljes bináris zárójelezések összes száma pedig $C_{2000}$.)*

Mivel $2^{999} > 2^{22} = 4\,194\,304 > 4\,006\,003$, a skatulyaelv szerint biztosan létezik legalább két különböző zárójelezés, amely pontosan ugyanazt a végeredményt adja! $\blacksquare$

---

## 25. feladat

Igaz-e, hogy tetszőleges öt pozitív egész szám közül mindig ki lehet választani néhányat (egyet, kettőt, hármat, négyet vagy ötöt) úgy, hogy a kiválasztott számok összege osztható $5$-tel? Milyen számot írhatunk az $5$ helyett?

**Megoldás.**

**Igaz — és az $5$ helyére bármely $n \ge 1$ pozitív egész szám írható!**
Bizonyítsuk általánosan $n$-re ($a_1, a_2, \dots, a_n \in \mathbb{Z}^+$): tekintsük a $n$ darab kezdő összeget (részletösszeget):
$$S_1 = a_1, \quad S_2 = a_1 + a_2, \quad \dots, \quad S_n = a_1 + a_2 + \dots + a_n.$$
- Ha valamelyik $S_k$ osztható $n$-nel, akkor máris találtunk jó részhalmazt ($\{a_1, \dots, a_k\}$).
- Ha egyik sem osztható $n$-nel, akkor mind a $n$ összeg $n$-es maradéka az $\{1, 2, \dots, n - 1\}$ halmazba ($n - 1$ skatulyába) esik. A skatulyaelv szerint van $1 \le i < j \le n$, hogy $S_i \equiv S_j \pmod{n}$. Ekkor a különbségük,
  $$S_j - S_i = a_{i+1} + a_{i+2} + \dots + a_j$$
  (legalább egy tagból álló összeg!) osztható $n$-nel! $\blacksquare$

---

## 26. feladat

Két játékos felváltva ír pozitív egész számokat egy papírra. Az a játékos nyer, amelyik az ellenfél száma után talál a leírt számok között néhányat, amelyek összege osztható $5$-tel. Játsszunk! Kinek van nyerő stratégiája, és legfeljebb hány lépésben ér véget a játék, ha a játékosok figyelmesek, és jól számolnak?

**Megoldás.**

**Az ELSŐ játékosnak (kezdőnek) van nyerő stratégiája, és a játék legfeljebb $4$ lépésben véget ér!**

*(Figyelem: az „ellenfél száma után” nyerési feltétel azt jelenti, hogy az veszít, aki a lépésével olyan halmazt hoz létre, amelyben van $5$-tel osztható összegű nemüres részhalmaz — az ellenfél ezt észreveszi és nyer! A 25. feladat szerint $5$ szám már biztosan tartalmaz ilyet, de megnézzük, hogy már korábban kényszeríthető-e a vesztes lépés.)*

Számoljunk minden leírt számmal modulo $5$:
1. **1. lépés (Kezdő):** Ír egy $5$-tel nem osztható számot, pl. $1$-et ($a_1 \equiv 1 \pmod 5$; minden más nemnulla $a_1$ eset ugyanilyen egy szorzással $\bmod 5$). Eddigi részhalmaz-összegek $\bmod 5$: $\{1\}$.
2. **2. lépés (Második):** Nem írhat $0$-t (veszítene) és nem írhat $4$-et sem ($1 + 4 \equiv 0$, veszítene). Tehát $a_2 \in \{1, 2, 3\} \pmod 5$ közül választhat:
   - Ha $a_2 \equiv 1$: részösszegek $\{1, 2\}$;
   - Ha $a_2 \equiv 2$: részösszegek $\{1, 2, 3\}$;
   - Ha $a_2 \equiv 3$: részösszegek $\{1, 3, 4\}$.
3. **3. lépés (Kezdő):** Minden esetre tud válaszolni úgy, hogy *ne* legyen $0 \pmod 5$, ugyanakkor **mind a négy nemnulla maradék $\{1, 2, 3, 4\}$ előálljon részhalmaz-összegként**!
   - Ha $a_2 \equiv 1$: írjon $a_3 \equiv 2$-t $\implies (1, 1, 2)$ részösszegei: $\{1, 2, 3, 4\}$.
   - Ha $a_2 \equiv 2$: írjon $a_3 \equiv 1$-et $\implies (1, 2, 1)$ részösszegei: $\{1, 2, 3, 4\}$.
   - Ha $a_2 \equiv 3$: írjon $a_3 \equiv 3$-at $\implies (1, 3, 3)$ részösszegei: $1, 3, 4, 3+3 \equiv 1, 1+3+3 \equiv 2$, azaz $\{1, 2, 3, 4\}$.
4. **4. lépés (Második):** Bármilyen $a_4$ számot ír a második játékos:
   - Ha $a_4 \equiv 0 \pmod 5$, önmaga adja az $5$-tel osztható összeget;
   - Ha $a_4 \equiv r \in \{1, 2, 3, 4\} \pmod 5$, akkor mivel $5 - r \in \{1, 2, 3, 4\}$ már szerepel az első $3$ szám valamely részösszegeként, azzal együtt $a_4$ összege $5 \equiv 0 \pmod 5$ lesz!

Így a 4. lépés után az **első játékos** biztosan talál $5$-tel osztható összeget és **nyer**! (Ha a második játékos hibázik, akár már a 2. lépésben véget érhet.) $\blacksquare$

::: elmelet
**Elméleti háttér — miért nem 5, hanem 4 lépés?** Bár a **25. feladat** $5$ számot garantál tetszőleges választásoknál, itt a *kezdő játékos szándékosan tudja lefedni* mind a $4$ nemnulla maradékosztályt mindössze $3$ szám részösszegeivel (a $(1, 1, 2)$ vagy $(1, 3, 3)$ „teljes nemnulla” hármasokkal), így a $4.$ szám már elkerülhetetlenül bezárja a $0 \pmod 5$ kört!
:::

---

## 27. feladat

Van-e olyan $2001$-gyel kezdődő természetes szám, amely osztható $17$-tel?

**Megoldás.**

**Igen!** Tekintsük például a $200100, 200101, \dots, 200116$ egymást követő $17$ természetes számot (vagy $200100, 200101, \dots, 200199$-et, $100 > 17$ számot). Mivel $17$ egymást követő egész szám minden $17$-es maradékot felvesz (skatulyaelv: ha két szám maradéka nem egyezik a $17$-ből, mind a $17$ maradék előfordul, köztük a $0$ is), van köztük $17$-tel osztható.
Konkrétan: $200100 = 17 \cdot 11770 + 10$, tehát **$200107 = 17 \cdot 11771$** osztható $17$-tel és $2001$-gyel kezdődik. $\blacksquare$

---

## 28. feladat

Van-e olyan csupa $1$ és $0$ számjegyekből álló természetes szám, amely osztható $17$-tel?

**Megoldás.**

**Igen!** Tekintsük az első $18$ darab csupa $1$-esből álló számot:
$$R_1 = 1, \quad R_2 = 11, \quad R_3 = 111, \quad \dots, \quad R_{18} = \underbrace{11\dots 1}_{18\text{ db}}.$$
A $17$-tel való osztási maradékok száma $17$ ($0, 1, \dots, 16$), és itt $18$ számunk van, ezért a skatulyaelv alapján létezik $1 \le i < j \le 18$, hogy $R_i$ és $R_j$ ugyanazt a maradékot adja $17$-tel osztva. Ekkor különbségük:
$$R_j - R_i = \underbrace{11\dots 1}_{j - i\text{ db}}\underbrace{00\dots 0}_{i\text{ db}}$$
csupa $1$-esből és $0$-ból álló pozitív egész szám, és osztható $17$-tel! $\blacksquare$ *(Sőt, mivel $\lnko(10, 17) = 1$, a végéről elhagyva a $i$ db $0$-t, még csupa $1$-esből álló is található: pl. $R_{16}$ osztható $17$-tel.)*

---

## 29. feladat

*(Az [1. ZH (2023), 4. feladat]-ban szereplő $10$-es különbségű probléma továbbgondolása:)* Az első $100$ pozitív egész számot ráírtuk egy-egy cédulára, és beletettük egy kalapba. Bekötött szemmel, visszatevés nélkül kihúzunk $55$ számot. Az említett feladatban láttuk, hogy biztosan lesz köztük két szám, amelyek különbsége éppen $10$. Vizsgáljuk a problémát $10$ helyett **$11$-re**, majd **$12$-re** is!

**Megoldás.**

*(Emlékeztető: $d = 10$ esetén a válasz **igen** volt, mert a $10$ db $10$-es lánc egyenként legfeljebb $5$, összesen $50 < 55$ számot engedett meg — lásd ZH 1 (2023), 4. feladat.)*

- **$d = 11$ esetén: NEM igaz (elkerülhető)!**
  Osszuk az $\{1, 2, \dots, 100\}$ halmazt a modulo $11$ maradékosztályok szerinti $11$ számtani sorozatra ($100 = 9 \cdot 11 + 1$):
  - Az $r = 1$ lánc ($1, 12, 23, \dots, 100$) $10$ elemű: ebből legfeljebb $5$ szám választható úgy, hogy ne legyen köztük szomszédos (pl. $\{1, 23, 45, 67, 89\}$).
  - A többi $10$ lánc ($r = 2, 3, \dots, 11$) mind $9$ elemű ($r, r+11, \dots, r+88$): egy $9$ elemű láncból az $1., 3., 5., 7., 9.$ elem kiválasztásával osztályonként legfeljebb **$\lceil 9/2 \rceil = 5$** szám választható $11$-es különbség nélkül!
  Összesen tehát $1 \cdot 5 + 10 \cdot 5 = \mathbf{55}$ szám választható ki $11$-es különbség nélkül! Például az
  $$\{1, \dots, 11\} \cup \{23, \dots, 33\} \cup \{45, \dots, 55\} \cup \{67, \dots, 77\} \cup \{89, \dots, 99\}$$
  halmaz pontosan $5 \cdot 11 = 55$ elemű, és semelyik két elemének különbsége nem $11$ (a közeli blokkok között mindig marad egy $11$-es sáv)!

- **$d = 12$ esetén: IGEN, igaz (biztosan van két szám $12$ különbséggel)!**
  Osszuk az $\{1, 2, \dots, 100\}$ halmazt a modulo $12$ maradékosztályok szerinti $12$ láncra ($100 = 8 \cdot 12 + 4$):
  - Az első $4$ lánc ($r = 1, 2, 3, 4$) $9$ elemű: mindegyik felosztható $4$ diszjunkt, $12$ különbségű számpárra $+$ $1$ magányos elemre (így láncanként legfeljebb $5$ szám választható ütközés nélkül).
  - A többi $8$ lánc ($r = 5, 6, \dots, 12$) mind $8$ elemű: mindegyik pontosan $4$ diszjunkt, $12$ különbségű párra osztható (így láncanként legfeljebb $4$ szám választható).
  Az egész $\{1, \dots, 100\}$ halmazból így összesen legfeljebb
  $$4 \cdot 5 + 8 \cdot 4 = 20 + 32 = 52$$
  szám választható ki $12$ különbségű pár nélkül (más szóval: a $4 \cdot 4 + 8 \cdot 4 = 48$ párt és a $4$ magányos számot tekintve $52$ skatulyánkból $55$ kihúzott szám esetén legalább egy pár mindkét tagját kihúztuk!). Mivel $55 > 52$, **biztosan van köztük két olyan szám, amelyek különbsége $12$**. $\blacksquare$

::: elmelet
**Elméleti háttér — maradékosztály-láncok és a $d$-paritás csapdája.** Intuitíve azt várnánk, hogy nagyobb $d$ esetén könnyebb elkerülni a $d$ különbséget — ám mivel $100$-ból álló láncok hossza $9$ vagy $10$, és $\lceil 9/2 \rceil = \lceil 10/2 \rceil = 5$ (páratlan hosszú láncokból is $5$-öt lehet kivenni, pontosan ugyanannyit, mint $10$-ből!), a $d = 11$ speciális eset megugorja a határt $50$-ről $55$-re, míg $d = 12$-nél a $8$ elemű láncok már csak $4$-et engednek meg ($52$)!
:::

# Kombinatorika 1 – Házi feladat (2026.11.20-ra) – megoldások

### Kombinatorika 1 normál · Házi feladat · 2026.11.20.

*(Az eredeti 1. feladat megoldása az [5. megoldások] 86. feladatánál található.)*

## 1. feladat (az eredeti lap 2. feladata)

A $G$ egyszerű, élsúlyozott gráfban legyen $T_1$ és $T_2$ két különböző minimális feszítőfa. Bizonyítsd be, hogy minden $k$ pozitív egészre ugyanannyi $k$ súlyú él szerepel $T_1$-ben, mint $T_2$-ben.

*Megjegyzés:* A gyakorlaton megbeszélt feladatok állításait bizonyítás nélkül szabadon felhasználhatod. Azt is szabadon felhasználhatod, hogy a Kruskal-algoritmus minimális feszítőfát határoz meg, és hogy minden minimális feszítőfa megkapható a Kruskal-algoritmussal, az azonos súlyú élek megfelelő sorrendű választásával. (Ezek csak lehetőségek, nincs rájuk feltétlenül szükség.)

**Példa egy rossz megoldásra:** A Kruskal-algoritmus megadja a minimális összsúlyt. Mivel $T_1$ és $T_2$ is minimális feszítőfa, összsúlyuk ugyanannyi. Mindkét fának $|V(G)| - 1$ éle van, tehát ugyanannyi élsúlyt adunk össze. Ha valamelyik $k$ súly különböző számban fordulna elő a két fában, akkor az összeadandók nem egyeznének meg, ezért az összegük sem lehetne azonos. Ez ellentmond annak, hogy a két minimális feszítőfa összsúlya egyenlő. Tehát minden $k$ súlyú élből ugyanannyi van a két fában.

*Ez nem jó megoldás*, nem nehéz ugyanis olyan $G$ gráfot konstruálni, melyben van $2 + 2 + 2$ és $1 + 2 + 3$ élsúlyú feszítőfa is. Az összeg és az összeadandók száma tehát általában nem határozza meg a súlyok eloszlását. A feladat pont azt megmutatni, hogy minimális súlyú feszítőfánál viszont egyértelmű a súlyok eloszlása (tehát a bekezdés eleji $G$ gráfban a $6$ súlyú feszítőfák nem minimális súlyúak).

**Megoldás.**

A feladat állítását két különböző, egyaránt teljes bizonyítással is igazoljuk (az első közvetlenül az élcserére, a második a Kruskal-algoritmusra épít).

**1. bizonyítás (indukcióval és szimmetrikus élcserével — vö. 85*. feladat):**

Bizonyítsuk az állítást teljes indukcióval a két fa eltérő éleinek számára, $d = |E(T_1) \setminus E(T_2)|$-re. (Mivel $G$ csúcshalmaza véges, a két $n - 1$ élű feszítőfában $d \ge 0$ véges egész.)

- *Alapeset ($d = 0$):* Ha $E(T_1) \setminus E(T_2) = \emptyset$, akkor $|E(T_1)| = |E(T_2)|$ miatt $T_1 = T_2$, tehát minden $k$ súlyú élből ugyanannyi van a két fában.
- *Indukciós lépés ($d \ge 1$):* Válasszunk egy tetszőleges $e \in E(T_1) \setminus E(T_2)$ élt. A gyakorlatról ismert **85*. feladat** szerint létezik olyan $f \in E(T_2) \setminus E(T_1)$ él, amelyre mind $T'_1 = T_1 - e + f$, mind $T'_2 = T_2 - f + e$ feszítőfa.
  *(Ennek közvetlen igazolása: a $T_1 - e$ erdő két komponensre, egy $(A, B)$ csúcsvágásra bontja $V(G)$-t; a $T_2 + e$ gráfban keletkező egyetlen alapkör az $e$ élet $T_2$-beli élekből álló úttal kerüli meg $A$-tól $B$-ig, így van ezen a körön egy $A$ és $B$ között futó $f \in E(T_2)$ él, amely nyilván nem lehet $E(T_1)$-ben. Ekkor $T_1 - e + f$ összeköti a két komponenst, tehát feszítőfa, $T_2 - f + e$ pedig az alapkör egy élét cseréli ki, így szintén feszítőfa.)*

  Mivel $T_1$ és $T_2$ **minimális** feszítőfák, egyetlen feszítőfa összsúlya sem lehet kisebb náluk:
  $$w(T_1) \le w(T'_1) = w(T_1) - w(e) + w(f) \implies w(e) \le w(f),$$
  $$w(T_2) \le w(T'_2) = w(T_2) - w(f) + w(e) \implies w(f) \le w(e).$$
  A kettőből együtt:
  $$w(e) = w(f).$$
  Következésképpen $T'_1 = T_1 - e + f$ is minimális feszítőfa, és mivel a kicserélt $e$ és $f$ élek súlya megegyezik, minden $k$-ra **ugyanannyi $k$ súlyú él van $T'_1$-ben, mint $T_1$-ben**. Másrészt $f \in E(T_2)$, ezért $|E(T'_1) \setminus E(T_2)| = d - 1$. Az indukciós feltevés szerint $T'_1$-ben és $T_2$-ben minden $k$ súlyú él ugyanannyiszor szerepel, tehát $T_1$-ben és $T_2$-ben is. $\blacksquare$

**2. bizonyítás (a Kruskal-algoritmussal):**

A megjegyzés szerint mind $T_1$, mind $T_2$ megkapható a Kruskal-algoritmussal az élek (azonos súlyokon belüli) megfelelő sorba rendezésével. Rögzítsünk egy tetszőleges $k \ge 1$ pozitív egészt, és jelölje $G_{\le k}$ a $G$-nek azt a részgráfját, amely $V(G)$ összes csúcsából és a legfeljebb $k$ súlyú élekből áll.

Vizsgáljuk meg, hol tart a Kruskal-algoritmus egy tetszőleges $T$ minimális feszítőfa felépítésekor pontosan akkor, amikor **az összes legfeljebb $k$ súlyú élet megvizsgálta**:
- Az algoritmus csak a $\le k$ súlyú élek közül vett be éleket $T$-be, és egy olyan $uv \in E(G_{\le k})$ élt csak akkor hagyhatott ki, ha $u$ és $v$ már ugyanabban az addig felépített komponensben volt.
- Ezért $T_{\le k}$ (a $T$-beli legfeljebb $k$ súlyú élek erdeje) **pontosan ugyanazokra az összefüggő komponensekre osztja $V(G)$-t, mint a teljes $G_{\le k}$ részgráf**!
- Ha $G_{\le k}$-nak $c(G_{\le k})$ darab összefüggő komponense van ($n = |V(G)|$ csúcson), akkor egy minden komponenst kifeszítő erdőnek komponensenként $(|C_i| - 1)$, összesen tehát **pontosan $n - c(G_{\le k})$ éle** van — függetlenül attól, milyen sorrendben választotta a Kruskal-algoritmus az azonos súlyú éleket!

Ugyanez igaz $k - 1$-re is ($c(G_{\le 0}) = n$, mivel minden élsúly pozitív egész), így a pontosan $k$ súlyú élek száma mind $T_1$-ben, mind $T_2$-ben:
$$\big(n - c(G_{\le k})\big) - \big(n - c(G_{\le k-1})\big) = c(G_{\le k-1}) - c(G_{\le k}),$$
ami kizárólag a $G$ gráftól függ, nem magától a feszítőfától. $\blacksquare$

*(Megjegyzés a hibás megoldáshoz: ha egy $4$ csúcsú gráfban egy $4$-kör két átlójával együtt ad két feszítőfát, például az egyikben $2, 2, 2$, a másikban $1, 2, 3$ súlyú élekkel, a súlyösszegük ugyan mindkét esetben $6$, mégis eltér a súlyeloszlás — de ott az $1$-es súlyú él miatt $6$ nem minimális, hiszen létezik olcsóbb fa!)*

::: elmelet
**Elméleti háttér — minimális feszítőfák súlyeloszlásának egyértelműsége.** Ezt a tételt a kombinatorikus optimalizálásban a minimális feszítőfák **erős ekvivalencia-tulajdonságának** nevezik (általánosítása a matroidok mohó algoritmusára is érvényes). Nemcsak az összsúly egyértelmű minden minimális feszítőfában, hanem a súlyok teljes multihalmaza is — és az 1. bizonyítás egyben azt is megmutatja, hogy bármely két minimális feszítőfa azonos súlyú egyesével végzett élcserékkel átvihető egymásba.
:::

# Kombinatorika 1 – Régi ZH feladatok (2024) – megoldások

### Kombinatorika 1 normál · 2024.

Emlékeztetőül, a Fibonacci-sorozat definíciója: $F_0 = 0$, $F_1 = 1$, $n \ge 2$ esetén $F_n = F_{n-1} + F_{n-2}$.

## 75. feladat

Egy 13 csúcsú fában van két 6 fokú csúcs. Mutassuk meg, hogy a fában nincs 3 fokú csúcs!

**Megoldás.**

Egy $n = 13$ csúcsú fának $n - 1 = 12$ éle van, így a kézfogási lemma szerint a csúcsok fokszámának összege
$$\sum_{v \in V} \deg(v) = 2|E| = 2 \cdot 12 = 24.$$
Mivel a fa összefüggő és $n \ge 2$, nincsenek benne izolált pontok, azaz minden csúcs foka legalább 1: $\deg(v) \ge 1$.

Jelölje a két 6 fokú csúcsot $u$ és $v$, a maradék 11 csúcs fokszámait pedig $d_1, d_2, \dots, d_{11}$. Ekkor:
$$\deg(u) + \deg(v) + \sum_{i=1}^{11} d_i = 6 + 6 + \sum_{i=1}^{11} d_i = 24 \implies \sum_{i=1}^{11} d_i = 12.$$
Mivel mind a 11 darab $d_i$ szám pozitív egész ($d_i \ge 1$), összegük csak úgy lehet 12, ha közülük 10 darab értéke 1, és 1 darab értéke 2:
$$10 \cdot 1 + 1 \cdot 2 = 12.$$
Ha ugyanis létezne olyan csúcs, amelynek foka legalább 3 (azaz valamelyik $d_i \ge 3$), akkor a maradék 10 csúcs foka legalább 1 lévén a fokszámösszeg legalább
$$3 + 10 \cdot 1 = 13 > 12$$
volna, ami ellentmondás.

Tehát a fa fokszámsorozata szükségképpen $6, 6, 2, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1$. Így a fában **nem lehet 3 fokú csúcs**. $\blacksquare$

::: elmelet
**Elméleti háttér — fokszámösszeg fákban.** Egy $n$ csúcsú fa élszáma mindig $|E| = n - 1$, és a fokszámok összege $2(n - 1)$. Mivel minden összefüggő, $n \ge 2$ csúcsú gráfban a minimális fokszám $\delta(G) \ge 1$, a nagy fokú csúcsok erősen korlátozzák a többi csúcs lehetséges fokait: az átlagos fokszám $\frac{2n-2}{n} < 2$, ezért minél nagyobb fokú csúcsok vannak a fában, annál több 1-edfokú csúcsnak (levélnek) kell lennie.
:::

## 76. feladat

Egy paintball meccsen mindenki hat másik embert talált el és a meccs után nincs két olyan ember, akit ugyanannyi találat ért. Hány fős társaság paintballozott egymással?

**Megoldás.**

**A társaság 13 fős volt.**

Tekintsük a játékot egy olyan irányított gráfként, ahol a csúcsok a résztvevők ($n$ ember), és egy $u \to v$ irányított él pontosan akkor fut, ha $u$ eltalálta $v$-t.

- Mivel mindenki pontosan 6 másik embert talált el, minden csúcs kimenő foka $d^+(v) = 6$. Így az élek (összes leadott érvényes találat) száma:
  $$|E| = \sum_{v \in V} d^+(v) = 6n.$$
- Egy $v$ csúcs bejövő foka $d^-(v)$ azt adja meg, hogy $v$-t hány találat érte. Mivel nincs két ember, akit ugyanannyi találat ért volna, a $\{d^-(v) : v \in V\}$ bejövő fokok mind különböző nemnegatív egész számok.
- Mindenki legfeljebb a többi $n - 1$ másik embertől kaphatott találatot, így minden csúcsra $0 \le d^-(v) \le n - 1$.
- Mivel $n$ darab csúcs van, a lehetséges értékek száma szintén $n$ (a $\{0, 1, 2, \dots, n - 1\}$ halmaz), és ezek mind különbözők, így a bejövő fokok pontosan a $0, 1, 2, \dots, n - 1$ számok valamilyen sorrendben.

A bejövő fokok összege:
$$\sum_{v \in V} d^-(v) = 0 + 1 + 2 + \dots + (n - 1) = \frac{(n - 1)n}{2}.$$
Mivel minden élnek van egy kezdőpontja és egy végpontja, az összes kimenő fok összege megegyezik az összes bejövő fok összegével:
$$6n = \frac{(n - 1)n}{2}.$$
Mivel mindenki 6 embert talált el, $n \ge 7 > 0$, így oszthatunk $n$-nel:
$$6 = \frac{n - 1}{2} \implies n - 1 = 12 \implies n = 13.$$

*Létezik is ilyen 13 fős játék.* Az eddigiek csak azt mutatták meg, hogy más létszám nem lehetséges; azt is ellenőrizni kell, hogy $13$ fővel a feltételek teljesíthetők. Legyenek a játékosok $E_0, E_1, \dots, E_{12}$, és $E_j$-t érje pontosan $j$ találat. Az alábbi táblázat egy megfelelő meccset ad meg (minden sorban hat név áll, és az $E_j$ név pontosan $j$ sorban fordul elő — ez oszloponként megszámolva könnyen ellenőrizhető):

| játékos | akiket eltalált |
|:-:|:--|
| $E_0$ | $E_5, E_8, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_1$ | $E_5, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_2$ | $E_5, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_3$ | $E_4, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_4$ | $E_3, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_5$ | $E_4, E_6, E_8, E_{10}, E_{11}, E_{12}$ |
| $E_6$ | $E_4, E_5, E_8, E_{10}, E_{11}, E_{12}$ |
| $E_7$ | $E_4, E_6, E_8, E_{10}, E_{11}, E_{12}$ |
| $E_8$ | $E_3, E_6, E_7, E_9, E_{11}, E_{12}$ |
| $E_9$ | $E_3, E_6, E_7, E_8, E_{11}, E_{12}$ |
| $E_{10}$ | $E_2, E_6, E_7, E_8, E_9, E_{12}$ |
| $E_{11}$ | $E_2, E_6, E_8, E_9, E_{10}, E_{12}$ |
| $E_{12}$ | $E_1, E_5, E_8, E_9, E_{10}, E_{11}$ |

(Senki sem lőtte önmagát. A táblázatot mohón készítettük: a legtöbb találatot igénylő $E_{12}$-től lefelé haladva minden $E_j$-hez azt a $j$ játékost választottuk lövőnek, akinek a legtöbb lövése maradt még.)

::: elmelet
**Elméleti háttér — irányított gráfok fokszámösszege és a skatulyaelv.** Bármely irányított gráfban az összes kimenő fok összege megegyezik az összes bejövő fok összegével és az élek számával: $\sum d^+(v) = \sum d^-(v) = |E|$. Ha $n$ csúcson $n$ darab különböző fokszám szerepel a $\{0, 1, \dots, n-1\}$ tartományból, akkor azok szükségképpen a $0, 1, \dots, n-1$ számok teljes permutációját alkotják, így összegük determinisztikusan $\binom{n}{2}$.
:::

## 77. feladat

Mutasd meg, hogy ha egy egyszerű gráfban minden pont foka legalább három, akkor a gráfban van páros hosszúságú kör!

**Megoldás.**

Tekintsük a gráf egy **leghosszabb egyszerű útját**:
$$P = v_1 v_2 \dots v_m.$$

1. **A kezdőpont szomszédai mind a pályára illeszkednek:**
   Mivel $P$ maximális hosszúságú egyszerű út a gráfban, a $v_1$ végpont nem köthető össze egyetlen olyan csúccsal sem, amely nem szerepel a $P$ úton (ellenkező esetben a sétát az új csúccsal meghosszabbítva egy $m+1$ csúcsú egyszerű utat kapnánk, ami ellentmondana $P$ maximalitásának).
   Ezért $v_1$ minden szomszédja szükségképpen a $P$ út csúcsai közül kerül ki:
   $$N(v_1) \subseteq \{v_2, v_3, \dots, v_m\}.$$

2. **Legalább három szomszéd az úton:**
   Mivel $G$ egyszerű gráf és minden pont foka legalább $3$, a $v_1$ csúcsnak legalább 3 szomszédja van $P$-n. A közvetlen szomszédja $v_2$, így létezik még legalább két további szomszédja a $P$ úton.
   Jelölje e két szomszédot $v_i$ és $v_j$, ahol indexeikre:
   $$2 < i < j \le m.$$

3. **Három egyszerű kör képzése:**
   A $v_1 v_i$ és $v_1 v_j$ élek a $P$ út szakaszaival három egyszerű kört határoznak meg:
   - $C_1 = v_1 v_2 \dots v_i v_1$, melynek hossza $i$;
   - $C_2 = v_1 v_2 \dots v_j v_1$, melynek hossza $j$;
   - $C_3 = v_1 v_i v_{i+1} \dots v_j v_1$, amely a $v_1 v_i$ élből, a $P$ út $v_i$-től $v_j$-ig tartó szakaszából ($j - i$ darab él) és a $v_j v_1$ élből áll. Ennek hossza:
     $$|C_3| = 1 + (j - i) + 1 = j - i + 2.$$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.1,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % P ut csucsai
  \node[v, fill=yellow!20] (v1) at (0, 0) {$v_1$};
  \node[v] (v2) at (1.2, 0) {$v_2$};
  \node[font=\small] (dots1) at (2.2, 0) {$\dots$};
  \node[v, fill=blue!15] (vi) at (3.2, 0) {$v_i$};
  \node[font=\small] (dots2) at (4.2, 0) {$\dots$};
  \node[v, fill=green!15] (vj) at (5.2, 0) {$v_j$};
  \node[font=\small] (dots3) at (6.2, 0) {$\dots$};
  \node[v] (vm) at (7.2, 0) {$v_m$};

  % P ut szakaszai
  \draw[very thick] (v1) -- (v2) -- (dots1) -- (vi) -- (dots2) -- (vj) -- (dots3) -- (vm);

  % Hurkok (v1-bol vi-be es vj-be)
  \draw[thick, blue!80!black] (v1) to[bend left=35] node[above, font=\scriptsize] {$v_1 v_i \text{ húr}$} (vi);
  \draw[thick, red!80!black] (v1) to[bend left=45] node[above, font=\scriptsize] {$v_1 v_j \text{ húr}$} (vj);

  % Feliratok a harom korre
  \node[font=\footnotesize, blue!80!black] at (1.6, 0.7) {$C_1 \ (h=i)$};
  \node[font=\footnotesize, red!80!black] at (2.6, 1.4) {$C_2 \ (h=j)$};
  \node[font=\footnotesize, green!50!black] at (4.2, -0.5) {$C_3 \ (h=j-i+2)$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

4. **Paritásvizsgálat:**
   - Ha $i$ páros, akkor $C_1$ egy **páros hosszúságú kör**.
   - Ha $j$ páros, akkor $C_2$ egy **páros hosszúságú kör**.
   - Ha mind $i$, mind $j$ páratlan szám, akkor a különbségük $j - i$ páros szám (két páratlan szám különbsége páros). Ekkor
     $$|C_3| = j - i + 2$$
     szintén **páros szám**, tehát $C_3$ egy **páros hosszúságú kör**.

Mivel minden esetben találunk páros hosszúságú kört, a gráfban **biztosan van páros hosszúságú kör**. $\blacksquare$

::: elmelet
**Elméleti háttér — leghosszabb út technika és körparitás.** Az extremális gráfelmélet egyik legerősebb módszere a leghosszabb út vizsgálata: ha egy $P$ egyszerű út maximális hosszúságú, akkor végpontjaiból nem indulhat él a $P$-n kívüli csúcsokba, így minden szomszédjuk magán a $P$ úton helyezkedik el. Ha a minimális fokszám $\delta(G) \ge 3$, akkor a kezdőpontnak a közvetlen szomszédján kívül még legalább két éle (húrja) vezet az út későbbi pontjaiba, melyek három különböző kört határoznak meg. A három kör hosszai ($i$, $j$ és $j - i + 2$) közül a paritási összefüggések miatt legalább az egyik szükségszerűen páros.
:::

## 78. feladat

Adott $n \ge 5$ valós szám. Minden lehetséges módon számpárokat képeztünk belőlük, és vettük minden számpárban a számok összegét. Az így kapott $\binom{n}{2}$ összeg közül legalább $(n^2 - 3n + 4)/2$ racionális. Bizonyítsuk be, hogy akkor az összes összeg racionális. Következik-e a feltételből az is, hogy minden megadott szám racionális?

**Megoldás.**

Jelölje a megadott valós számokat $x_1, x_2, \dots, x_n$. Tekintsük azt az $n$ csúcsú $G$ egyszerű gráfot, amelynek csúcsai az indexek, és az $\{i, j\}$ él pontosan akkor van behúzva, ha az $x_i + x_j$ összeg racionális ($x_i + x_j \in \mathbb{Q}$).

A komplementer gráf, $\overline{G}$ élei a nem racionális (irracionális) összegeknek felelnek meg.
A racionális összegek száma legalább:
$$|E(G)| \ge \frac{n^2 - 3n + 4}{2} = \binom{n-1}{2} + 1.$$
Így a komplementer gráf élszáma legfeljebb:
$$|E(\overline{G})| = \binom{n}{2} - |E(G)| \le \frac{n(n-1)}{2} - \frac{n^2 - 3n + 4}{2} = \frac{2n - 4}{2} = n - 2.$$

1. **A $G$ gráf összefüggő:**
   Ha $G$ nem volna összefüggő, akkor legalább 2 komponensre esne. Ha ezen komponensek csúcsszáma $k$ és $n - k$ ($1 \le k \le n - 1$), akkor $\overline{G}$-ban az összes komponensek közötti élnek szerepelnie kellene. Így
   $$|E(\overline{G})| \ge k(n - k) \ge 1 \cdot (n - 1) = n - 1.$$
   Ez ellentmond annak, hogy $|E(\overline{G})| \le n - 2$. Tehát $G$ összefüggő.

2. **$G$-ben van háromszög (páratlan kör):**
   Mantel tétele (illetve Turán tétele) szerint egy $n$ csúcsú háromszögmentes (speciálisan páros) egyszerű gráfban legfeljebb $\lfloor n^2/4 \rfloor$ él lehet. Hasonlítsuk össze $|E(G)|$ minimális értékét $\frac{n^2}{4}$-gyel $n \ge 5$ esetén:
   $$|E(G)| - \frac{n^2}{4} \ge \frac{n^2 - 3n + 4}{2} - \frac{n^2}{4} = \frac{n^2 - 6n + 8}{4} = \frac{(n-2)(n-4)}{4}.$$
   Mivel $n \ge 5$, $n - 2 \ge 3$ és $n - 4 \ge 1$, tehát $\frac{(n-2)(n-4)}{4} \ge \frac{3}{4} > 0$.
   Mivel $|E(G)| > \lfloor n^2/4 \rfloor$, a $G$ gráf nem lehet páros, azaz **$G$-ben biztosan van háromszög** (páratlan kör).

3. **A háromszög csúcsai racionálisak:**
   Legyen a háromszög három csúcsa $a, b, c$. Ekkor:
   $$x_a + x_b = q_1 \in \mathbb{Q}, \quad x_b + x_c = q_2 \in \mathbb{Q}, \quad x_c + x_a = q_3 \in \mathbb{Q}.$$
   Összeadva és kivonva:
   $$2x_a = (x_a + x_b) - (x_b + x_c) + (x_c + x_a) = q_1 - q_2 + q_3 \in \mathbb{Q} \implies x_a \in \mathbb{Q}.$$
   Hasonlóan $x_b = \frac{q_1 + q_2 - q_3}{2} \in \mathbb{Q}$ és $x_c = \frac{-q_1 + q_2 + q_3}{2} \in \mathbb{Q}$.

4. **Minden szám és minden összeg racionális:**
   Mivel $x_a \in \mathbb{Q}$, és $G$ összefüggő, bármely $i$ csúcshoz vezet út $a$-ból $G$-ben: $a = v_0, v_1, \dots, v_m = i$.
   Ha $x_{v_k} \in \mathbb{Q}$, és $v_k v_{k+1} \in E(G)$ (azaz $x_{v_k} + x_{v_{k+1}} \in \mathbb{Q}$), akkor
   $$x_{v_{k+1}} = (x_{v_k} + x_{v_{k+1}}) - x_{v_k} \in \mathbb{Q}.$$
   Indukcióval a komponens minden csúcsára, vagyis **minden $x_i$ szám racionális** ($x_i \in \mathbb{Q}$ minden $i = 1, \dots, n$-re).

Mivel minden megadott szám racionális, bármely két szám összege $x_i + x_j$ is két racionális szám összege, tehát **az összes összeg racionális**.

**Válasz a kérdésre:** Igen, a feltételből az is következik, hogy **mind az $n$ megadott szám racionális**. $\blacksquare$

::: elmelet
**Elméleti háttér — Mantel-tétel és algebrai összefüggőség.** Ha egy gráf éleinek száma meghaladja a $\lfloor n^2/4 \rfloor$ Turán-korlátot, a gráfban garantáltan van háromszög ($K_3$). Egy háromszög három élének összegeiből a csúcsok értékei lineárisan kifejezhetők (egy páratlan körön a váltakozó összeg a csúcs kétszeresét adja). Ha egy csúcs racionális, az összefüggőség révén az egész komponens összes csúcsa racionálissá válik.

*A Mantel-tétel bizonyítása.* Legyen $H$ egy $n$ csúcsú, $e$ élű háromszögmentes gráf. Ha $xy$ él, akkor $x$-nek és $y$-nak nincs közös szomszédja (különben háromszög volna), így $\deg(x) + \deg(y) \le n$. Ezt minden élre összeadva a bal oldalon minden $v$ csúcs $\deg(v)$-szer szerepel ($\deg(v)$ élnek végpontja), tehát
$$\sum_{v} \deg(v)^2 \le n\,e.$$
A számtani és négyzetes közép közti egyenlőtlenség (Cauchy–Schwarz) szerint $\sum_v \deg(v)^2 \ge \frac{1}{n}\Big(\sum_v \deg(v)\Big)^2 = \frac{(2e)^2}{n}$. A kettőt összevetve $\frac{4e^2}{n} \le ne$, azaz $e \le \frac{n^2}{4}$. (A korlát éles: a $K_{\lfloor n/2\rfloor, \lceil n/2\rceil}$ teljes páros gráf háromszögmentes, és $\lfloor n^2/4 \rfloor$ éle van.)
:::

## 79. feladat

Bizonyítsd be, hogy minden pozitív egész szám felírható különböző Fibonacci számok összegeként.

**Megoldás.**

A Fibonacci-sorozat elemei: $F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, F_7 = 13, \dots$
A kétértelműség elkerülése végett tekintsük a szigorúan növekvő sorozatot a 2. tagtól:
$$f_1 = F_2 = 1, \quad f_2 = F_3 = 2, \quad f_3 = F_4 = 3, \quad f_4 = F_5 = 5, \quad f_5 = F_6 = 8, \quad \dots$$
ahol $f_k = F_{k+1}$ ($k \ge 1$).

Az állítást $N$ szerinti teljes indukcióval bizonyítjuk a **mohó algoritmus** segítségével:
- **Bázis:** $N = 1 = f_1 = F_2$ (vagy $F_1$), az állítás igaz.
- **Indukciós feltevés:** Tegyük fel, hogy minden $1 \le k < N$ egész szám felírható különböző Fibonacci-számok összegeként.
- **Indukciós lépés:** Tekintsük az $N$ számot. Válasszuk ki a legnagyobb olyan $F_m$ Fibonacci-számot ($m \ge 2$), amely még nem haladja meg $N$-et:
  $$F_m \le N < F_{m+1}.$$
  - Ha $N = F_m$, akkor $N$ maga egy Fibonacci-szám, a felírás készen van.
  - Ha $N > F_m$, képezzük az $N' = N - F_m$ maradékot.
    Mivel $F_m \ge 1$, világos, hogy $1 \le N' < N$.
    Az indukciós feltevés szerint $N'$ felírható különböző Fibonacci-számok összegeként:
    $$N' = F_{i_1} + F_{i_2} + \dots + F_{i_r}, \quad \text{ahol } i_1 < i_2 < \dots < i_r.$$
    Megmutatjuk, hogy a legnagyobb felhasznált indexre $i_r < m$, azaz $F_m$ biztosan nem szerepel $N'$ felbontásában.
    Mivel $F_{m+1} = F_m + F_{m-1}$, a definícióból:
    $$N' = N - F_m < F_{m+1} - F_m = F_{m-1}.$$
    Mivel $N' < F_{m-1}$, a felbontásban szereplő minden tagra $F_{i_j} \le N' < F_{m-1} < F_m$.
    Ezért $i_r \le m - 2 < m$.

Így $N = F_m + N' = F_m + F_{i_1} + \dots + F_{i_r}$ csupa különböző Fibonacci-szám összege. $\blacksquare$

*(Megjegyzés: ez a bizonyítás azt is mutatja, hogy $N$ felírható olyan különböző Fibonacci-számok összegeként, amelyek között nincsenek szomszédosak — ez a híres Zeckendorf-tétel.)*

::: elmelet
**Elméleti háttér — Zeckendorf-tétel és mohó felbontás.** A Fibonacci-számok rekurziójából ($F_{m+1} - F_m = F_{m-1}$) következik, hogy a legnagyobb $\le N$ Fibonacci-szám levonása után maradó rész szigorúan kisebb, mint az azt megelőző $F_{m-1}$. Emiatt a mohó algoritmus nemcsak különböző, hanem nem szomszédos Fibonacci-számok összegére bontja fel a számot, és ez az előállítás egyértelmű (Zeckendorf-tétel).
:::

## 80. feladat

Hozd zárt alakra a következő kifejezést és igazold az egyenlőséget a kettős leszámlálás módszerével:
$$\sum_{k=m}^n \binom{n}{k} \binom{k}{m}$$

**Megoldás.**

**A zárt alak: $\mathbf{\binom{n}{m} 2^{n-m}}$.**

**Bizonyítás kettős leszámlálással:**

Tekintsünk egy $n$ fős társaságot. A célunk megszámolni, hogy hányféleképpen lehet kiválasztani a társaságból egy tetszőleges $k$ fős bizottságot, és a bizottság tagjai közül egy $m$ fős elnökséget ($m \le k \le n$).

- **1. számlálás (előbb a bizottság, majd az elnökség):**
  Rögzítsük a bizottság létszámát: legyen ez $k$ ($m \le k \le n$).
  1. Az $n$ emberből a $k$ fős bizottságot $\binom{n}{k}$ módon választhatjuk ki.
  2. A kiválasztott $k$ tag közül az $m$ fős elnökséget $\binom{k}{m}$ módon jelölhetjük ki.
  Mivel a bizottság mérete $k = m, m+1, \dots, n$ lehet, az összes lehetőség száma az esetek összege:
  $$\sum_{k=m}^n \binom{n}{k} \binom{k}{m}.$$

- **2. számlálás (előbb az elnökség, majd a többi bizottsági tag):**
  1. Először közvetlenül az egész $n$ fős társaságból válasszuk ki az $m$ fős elnökséget: erre $\binom{n}{m}$ lehetőség van.
  2. A maradék $n - m$ ember mindegyikéről függetlenül döntsük el, hogy tagja legyen-e a bizottságnak (mint sima bizottsági tag) vagy sem. Mivel minden személyre 2 lehetőség van (bekerül / nem kerül be), a maradék emberekből a bizottságot $2^{n-m}$ féleképpen egészíthetjük ki.
  Így a lehetőségek száma:
  $$\binom{n}{m} 2^{n-m}.$$

Mivel mindkét eljárás ugyanazokat a struktúrákat (elnökség $\subseteq$ bizottság $\subseteq$ társaság) számolja meg, a két kifejezés egyenlő:
$$\sum_{k=m}^n \binom{n}{k} \binom{k}{m} = \binom{n}{m} 2^{n-m}. \quad \blacksquare$$

*(Algebrai ellenőrzés: $\binom{n}{k}\binom{k}{m} = \frac{n!}{k!(n-k)!}\frac{k!}{m!(k-m)!} = \frac{n!}{m!(n-m)!}\frac{(n-m)!}{(k-m)!(n-k)!} = \binom{n}{m}\binom{n-m}{k-m}$. Összegezve $j = k - m$-re: $\binom{n}{m} \sum_{j=0}^{n-m}\binom{n-m}{j} = \binom{n}{m}2^{n-m}$.)*

::: elmelet
**Elméleti háttér — kettős leszámlálás részhalmazpárokra.** Részhalmazpárok $\{(A, B) : B \subseteq A \subseteq S, |B| = m\}$ megszámlálásakor a sorrend felcserélhető: $A$ választása után $B$ kijelölése a $\sum \binom{n}{k}\binom{k}{m}$ összeget adja, míg $B$ azonnali rögzítése után $A \setminus B$ az $S \setminus B$ tetszőleges részhalmaza lehet, ami $\binom{n}{m}2^{n-m}$ lehetőséget ad.
:::

## 81. feladat

17 doboz mindegyikében piros, kék, sárga és zöld golyók vannak. Bizonyítsuk be, hogy található két olyan doboz, amelyekben együttvéve mind a négyféle golyóból páros sok van!

**Megoldás.**

Jellemezzünk minden dobozt a benne található négyféle golyó számának paritásával! Rendeljünk a dobozhoz egy $(p_1, p_2, p_3, p_4) \in \{0, 1\}^4$ paritásvektort, ahol a koordináták értéke $0$, ha a megfelelő színű golyóból páros sok van a dobozban, és $1$, ha páratlan sok:
- $p_1$: piros golyók paritása,
- $p_2$: kék golyók paritása,
- $p_3$: sárga golyók paritása,
- $p_4$: zöld golyók paritása.

Két dobozban egy adott színű golyók összege pontosan akkor páros, ha a két dobozban az adott szín paritása megegyezik:
- páros + páros = páros ($0 + 0 \equiv 0 \pmod 2$),
- páratlan + páratlan = páros ($1 + 1 \equiv 0 \pmod 2$),
- páros + páratlan = páratlan ($0 + 1 \equiv 1 \pmod 2$).

Tehát két dobozban együttvéve **mind a négyféle golyóból pontosan akkor van páros sok**, ha a hozzájuk tartozó paritásvektor mind a 4 koordinátában megegyezik, azaz **a két dobozhoz pontosan ugyanaz a paritásvektor tartozik**.

Hány különböző paritásvektor létezik?
Mivel mind a 4 koordináta 2 lehetséges értéket vehet fel ($0$ vagy $1$), a lehetséges paritásvektorok száma:
$$2^4 = 16.$$
Mivel 17 dobozunk van, de csak 16 különböző paritásvektor, a **skatulya-elv** szerint létezik legalább két olyan doboz, amelyhez ugyanaz a paritásvektor tartozik.

Ebben a két dobozban mind a négyféle golyó összege páros. $\blacksquare$

::: elmelet
**Elméleti háttér — skatulyaelv $\mathbb{Z}_2^d$ felett.** Ha $d$ darab független paritási feltételt vizsgálunk, az állapotok a $d$ dimenziós bináris tér elemei, melynek mérete $2^d$. Ha több mint $2^d$ objektumunk van, a skatulyaelv miatt legalább kettő azonos állapotú lesz. Mivel modulo $2$ a különbség megegyezik az összeggel ($x + y \equiv 0 \iff x \equiv y$), az azonos állapotú párok összege minden koordinátában páros.
:::

## 82. feladat

Hány olyan egymilliónál kisebb pozitív egész szám van, melyben a számjegyek összege 25?

**Megoldás.**

**53 262 ilyen szám van.**

Egy egymilliónál kisebb pozitív egész szám legfeljebb 6 számjegyből áll. Írjuk fel a számokat 6 jegyű formában, szükség esetén balról vezető nullákkal kiegészítve:
$$d_1 d_2 d_3 d_4 d_5 d_6, \quad \text{ahol } 0 \le d_i \le 9 \text{ minden } i \in \{1, \dots, 6\}\text{-ra}.$$
A feladat feltétele:
$$d_1 + d_2 + d_3 + d_4 + d_5 + d_6 = 25.$$
*(Mivel a számjegyek összege $25 > 0$, a csupa 0 számjegyű $0$ nem adódhat, így minden megoldás automatikusan egy pozitív egész számnak felel meg.)*

Ez egy diofantikus egyenlet nemnegatív egész megoldásainak száma a $d_i \le 9$ felső korláttal. Használjuk a **logikai szita formulát**!

1. **Alaphalmaz korlát nélkül:**
   A $d_1 + \dots + d_6 = 25$ egyenlet nemnegatív egész ($d_i \ge 0$) megoldásainak száma (25 golyó szétosztása 6 dobozba):
   $$|S| = \binom{25 + 6 - 1}{6 - 1} = \binom{30}{5} = \frac{30 \cdot 29 \cdot 28 \cdot 27 \cdot 26}{120} = 142\,506.$$

2. **Rossz tulajdonságok ($A_i$: $d_i \ge 10$):**
   - **Egy feltétel sérül:** Ha $d_i \ge 10$, legyen $d_i' = d_i - 10 \ge 0$. Ekkor az új változók összege $25 - 10 = 15$:
     $$|A_i| = \binom{15 + 6 - 1}{5} = \binom{20}{5} = \frac{20 \cdot 19 \cdot 18 \cdot 17 \cdot 16}{120} = 15\,504.$$
     Mivel 6 számjegy van, $\binom{6}{1} = 6$ ilyen eset van.
   - **Két feltétel sérül:** Ha $d_i \ge 10$ és $d_j \ge 10$ ($i \ne j$), akkor az összegből $20$-at levonva az új változók összege $25 - 20 = 5$:
     $$|A_i \cap A_j| = \binom{5 + 6 - 1}{5} = \binom{10}{5} = \frac{10 \cdot 9 \cdot 8 \cdot 7 \cdot 6}{120} = 252.$$
     Ilyen párból $\binom{6}{2} = 15$ van.
   - **Három vagy több feltétel sérül:** Három számjegy összege már legalább $3 \cdot 10 = 30 > 25$ lenne, így nem sérülhet 3 vagy több feltétel: $|A_i \cap A_j \cap A_k| = 0$.

A szitaformula szerint a jó megoldások száma:
$$N = |S| - \binom{6}{1}|A_1| + \binom{6}{2}|A_1 \cap A_2| = \binom{30}{5} - 6 \binom{20}{5} + 15 \binom{10}{5}$$
$$N = 142\,506 - 6 \cdot 15\,504 + 15 \cdot 252 = 142\,506 - 93\,024 + 3\,780 = \mathbf{53\,262}.$$

::: elmelet
**Elméleti háttér — szitaformula számjegyösszegre.** Felső korláttal terhelt összegek számlálásánál ($x_1 + \dots + x_n = K$, $0 \le x_i \le M$) a standard módszer a logikai szita: a komplementer feltételek ($x_i \ge M + 1$) változócserével ($x_i' = x_i - (M+1)$) sima nemnegatív diofantikus egyenletekre vezetnek, melyek megoldásszáma az $\binom{K' + n - 1}{n - 1}$ képlettel adódik.
:::

## 83. feladat

Hány anagrammája van a KRASZNAHORKAI szónak, amelyben

a) nem követi egymást közvetlenül három A betű?

b) semelyik két A nincs egymás mellett?

**Megoldás.**

Számoljuk meg a KRASZNAHORKAI szó betűit:
- K: 2 db,
- R: 2 db,
- A: 3 db,
- S: 1 db,
- Z: 1 db,
- N: 1 db,
- H: 1 db,
- O: 1 db,
- I: 1 db.

Összesen: $2 + 2 + 3 + 1 + 1 + 1 + 1 + 1 + 1 = 13$ betű.
Az összes lehetséges anagramma száma (ismétléses permutáció):
$$N_{\text{összes}} = \frac{13!}{2! \, 2! \, 3! \, 1! \, 1! \, 1! \, 1! \, 1! \, 1!} = \frac{13!}{24} = 259\,459\,200.$$

---

**a) Nem követi egymást közvetlenül három A betű:**

Számoljuk ki a komplementer esetet: hány olyan anagramma van, ahol a három A egymás mellett áll, vagyis tartalmazza az „AAA” blokkot.

Kössük össze a három A betűt egyetlen szimbólummá: $[AAA]$.
Ekkor a felhasznált elemek:
$$\{[AAA], K, K, R, R, S, Z, N, H, O, I\},$$
ez összesen $13 - 3 + 1 = 11$ elem, melyek között 2 darab K és 2 darab R van.
Ezek sorrendjeinek száma:
$$\frac{11!}{2! \, 2!} = \frac{11!}{4} = 9\,979\,200.$$

A keresett anagrammák száma tehát az összes esetből a komplementer levonásával:
$$N_{\text{összes}} - \frac{11!}{4} = \frac{13!}{24} - \frac{11!}{4} = \frac{11!}{4} \left(\frac{13 \cdot 12}{6} - 1\right) = \frac{11!}{4} (26 - 1) = 25 \cdot 9\,979\,200 = \mathbf{249\,480\,000}.$$

---

**b) Semelyik két A nincs egymás mellett:**

Először helyezzük el a többi $13 - 3 = 10$ darab betűt: $\{K, K, R, R, S, Z, N, H, O, I\}$.
Ezek száma:
$$\frac{10!}{2! \, 2!} = \frac{10!}{4} = 907\,200.$$

A 10 lehelyezett betű között és a két végén összesen $10 + 1 = 11$ lehetséges hely van:
$$\_ \, B_1 \, \_ \, B_2 \, \_ \, B_3 \, \_ \, \dots \, \_ \, B_{10} \, \_$$
Ahhoz, hogy semelyik két A ne kerüljön egymás mellé, ezen 11 hely közül kell kiválasztanunk 3-at, mindegyikbe pontosan egy A betűt téve. Erre $\binom{11}{3}$ lehetőség van:
$$\binom{11}{3} = \frac{11 \cdot 10 \cdot 9}{6} = 165.$$

A kedvező anagrammák száma a szorzási szabály szerint:
$$\frac{10!}{4} \cdot \binom{11}{3} = 907\,200 \cdot 165 = \mathbf{149\,688\,000}.$$

::: elmelet
**Elméleti háttér — anagrammák és tiltott szomszédságok.** Ismétléses permutációnál az azonos betűk megkülönböztethetetlenek. (a) Egymás melletti betűknél a betűcsoportot egyetlen új szimbólumként kezeljük („összeragasztás”), majd a komplementer elvvel vonjuk le az összesből. (b) Ha semelyik két azonos betű nem lehet szomszédos, a többi betűt rendezzük el először, és a köztük keletkező résekbe skatulyázzuk be az azonos betűket kombinációval ($\binom{m+1}{k}$).
:::

## 84. feladat

Egy trafikban $k$ fajta képeslap kapható. Hányféleképpen küldhetünk belőlük $n$ barátunknak 2–2 különbözőt úgy, hogy egy fajta képeslapot több barátunknak is elküldhetünk, de azt szeretnénk, hogy ne legyen olyan, amit mindegyiküknek elküldtünk?

**Megoldás.**

**$\mathbf{\binom{k}{2}^n - k(k - 1)^n + \binom{k}{2}}$ féleképpen.**

Egy barátnak a $k$ fajta képeslapból 2 különbözőt küldünk, erre $\binom{k}{2}$ lehetőség van.
Ha semmilyen megkötés nincs, az $n$ barátnak összesen
$$\binom{k}{2}^n$$
féleképpen küldhetünk képeslapokat.

Azt szeretnénk kizárni, hogy legyen olyan képeslapfajta, amelyet **mind az $n$ barát megkap**.
Használjuk a **logikai szita formulát**!
Jelölje $A_i$ ($i = 1, \dots, k$) azon választások halmazát, ahol az $i$-edik fajta képeslapot mind az $n$ barát megkapta.

- **Egy rögzített képeslapot ($i$) mindenki megkapott ($|A_i|$):**
  Ekkor az $i$-edik képeslapot minden barát megkapta, így minden barát számára a második képeslapot a maradék $k - 1$ képeslap közül kell kiválasztani: erre barátonként $k - 1$ lehetőség van.
  Az $n$ barátra függetlenül: $(k - 1)^n$.
  Ilyen képeslapból $\binom{k}{1} = k$ darab van.

- **Két rögzített képeslapot ($i$ és $j$) mindenki megkapott ($|A_i \cap A_j|$):**
  Mivel minden barát pontosan 2 képeslapot kap, ha az $i$-ediket és a $j$-ediket is mindenki megkapta, akkor minden barát pontosan ezt a $\{i, j\}$ párt kapta meg! Erre barátonként csak 1 lehetőség van, így $n$ barátra: $1^n = 1$.
  Ilyen párból $\binom{k}{2}$ darab van.

- **Három vagy több rögzített képeslapot mindenki megkapott:**
  Mivel minden barát legfeljebb 2 képeslapot kap, lehetetlen, hogy 3 vagy több különböző képeslapot mindenki megkapjon:
  $$|A_{i_1} \cap A_{i_2} \cap A_{i_3}| = 0.$$

A szitaformula szerint a jó elrendezések száma:
$$N = \binom{k}{2}^n - \sum_{i=1}^k |A_i| + \sum_{1 \le i < j \le k} |A_i \cap A_j|$$
$$N = \binom{k}{2}^n - k(k - 1)^n + \binom{k}{2}.$$

::: elmelet
**Elméleti háttér — szitaformula és metszetek leállása.** A szitaformula alkalmazásakor a magasabb rendű metszetek gyakran strukturális okokból üressé válnak: mivel egy személy kapacitása $2$ képeslap, semelyik személy nem kaphat $3$ közös képeslapot, így a háromszoros és magasabb metszetek mind $0$-k. A formula emiatt mindössze három tagból áll.
:::

# Kombinatorika 1 – 1. ZH (régi) – megoldások

### Kombinatorika 1 normál · 2023. október 21.

Emlékeztetőül, a Fibonacci-sorozat definíciója: $F_0 = 0$, $F_1 = 1$, $n \ge 2$ esetén $F_n = F_{n-1} + F_{n-2}$.

## 1. feladat

Bizonyítsd be, hogy minden pozitív egész szám felírható különböző Fibonacci számok összegeként.

**Megoldás.**

A Fibonacci-sorozat: $F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, F_7 = 13, \dots$
A szigorúan növekvő tagokat $F_2 = 1$-től kezdve indexeljük, hogy ne használjunk két azonos értékű 1-est:
$$f_1 = F_2 = 1, \quad f_2 = F_3 = 2, \quad f_3 = F_4 = 3, \quad f_4 = F_5 = 5, \quad \dots$$

Az állítást $N$ szerinti teljes indukcióval igazoljuk:
- **Bázis:** $N = 1 = F_2$, kész.
- **Indukciós lépés:** Tegyük fel, hogy minden $k < N$ pozitív egész szám felírható különböző Fibonacci-számok összegeként.
  Válasszuk ki a legnagyobb olyan $F_m$ Fibonacci-számot, amelyre $F_m \le N$.
  - Ha $N = F_m$, akkor $N$ maga egy Fibonacci-szám.
  - Ha $N > F_m$, képezzük az $N' = N - F_m$ maradékot ($1 \le N' < N$).
    Az indukciós feltevés szerint $N'$ felírható különböző Fibonacci-számok összegeként:
    $$N' = F_{i_1} + F_{i_2} + \dots + F_{i_r}, \quad \text{ahol } i_1 < i_2 < \dots < i_r.$$
    Mivel $F_m$ a maximális Fibonacci-szám $\le N$, a rákövetkező $F_{m+1} > N$. A Fibonacci-rekurzió miatt:
    $$N' = N - F_m < F_{m+1} - F_m = F_{m-1}.$$
    Mivel $N' < F_{m-1}$, a felbontásában szereplő minden tagra $F_{i_j} \le N' < F_{m-1} < F_m$.
    Ezért $i_r \le m - 2 < m$, tehát $F_m$ nem szerepelhet $N'$ felírásában.

Ezzel $N = F_m + F_{i_1} + \dots + F_{i_r}$ csupa különböző Fibonacci-szám összege. $\blacksquare$

::: elmelet
**Elméleti háttér — Zeckendorf-tétel és mohó felbontás.** A Fibonacci-sorozat rekurziója ($F_{m+1} - F_m = F_{m-1}$) biztosítja, hogy a mohó algoritmussal levont legnagyobb tag után maradó rész szigorúan kisebb, mint az azt megelőző Fibonacci-szám. Ez garantálja, hogy a felhasznált számok mind különbözők, sőt nem szomszédosak a Fibonacci-sorozatban (Zeckendorf-tétel).
:::

## 2. feladat

Hány anagrammája van a KRASZNAHORKAI szónak, amelyben

a) nem követi egymást közvetlenül három A betű?

b) semelyik két A nincs egymás mellett?

**Megoldás.**

A betűk száma: K: 2, R: 2, A: 3, S: 1, Z: 1, N: 1, H: 1, O: 1, I: 1; összesen 13 betű.
Az összes anagramma száma:
$$N_{\text{összes}} = \frac{13!}{2! \, 2! \, 3!} = \frac{13!}{24} = 259\,459\,200.$$

**a) Nem követi egymást közvetlenül 3 db A:**
A komplementer eset: a 3 db A egymás mellett áll ($[AAA]$ blokk).
Ekkor 11 szimbólum van ($[AAA]$, 2 db K, 2 db R és az 5 egyszeri betű), ezek száma:
$$\frac{11!}{2! \, 2!} = \frac{11!}{4} = 9\,979\,200.$$
A jó esetek száma:
$$N_{\text{összes}} - \frac{11!}{4} = \frac{13!}{24} - \frac{11!}{4} = \frac{11!}{4}(26 - 1) = 25 \cdot 9\,979\,200 = \mathbf{249\,480\,000}.$$

**b) Semelyik két A nincs egymás mellett:**
A 10 egyéb betűt elrendezzük: $\frac{10!}{2! \, 2!} = 907\,200$ módon.
A betűk között és a széleken keletkező 11 helyre tesszük a 3 db A betűt: $\binom{11}{3} = 165$ módon.
A kedvező anagrammák száma:
$$\frac{10!}{4} \cdot \binom{11}{3} = 907\,200 \cdot 165 = \mathbf{149\,688\,000}.$$

::: elmelet
**Elméleti háttér — szomszédsági feltételek permutációkban.** Tiltott szomszédságoknál a közvetlen egymás mellettiséget blokk-képzéssel (szuperbetű) és komplementer leszámlálással számoljuk. Ha semelyik két elem nem lehet szomszédos, a többi elemet helyezzük le előbb, és a köztük lévő résekbe választunk helyet kombinációval.
:::

## 3. feladat

Hány olyan egymilliónál kisebb pozitív egész szám van, melyben a számjegyek összege 25?

**Megoldás.**

**53 262 ilyen szám van.**

A számokat 6 jegyű formában írjuk fel: $d_1 d_2 d_3 d_4 d_5 d_6$, ahol $0 \le d_i \le 9$ és $\sum_{i=1}^6 d_i = 25$.
Logikai szita formulával:
- Korlátozás nélküli nemnegatív egész megoldások: $|S| = \binom{25 + 6 - 1}{5} = \binom{30}{5} = 142\,506$.
- Legalább egy számjegy $\ge 10$ ($A_i$): $25 - 10 = 15$ marad az összegre, $|A_i| = \binom{15 + 6 - 1}{5} = \binom{20}{5} = 15\,504$.
- Legalább két számjegy $\ge 10$ ($A_i \cap A_j$): $25 - 20 = 5$ marad, $|A_i \cap A_j| = \binom{5 + 6 - 1}{5} = \binom{10}{5} = 252$.
- Három számjegy $\ge 10$ összege legalább $30 > 25$, így a háromszoros metszet üres.

A megoldásszám:
$$N = \binom{30}{5} - \binom{6}{1}\binom{20}{5} + \binom{6}{2}\binom{10}{5} = 142\,506 - 6 \cdot 15\,504 + 15 \cdot 252 = \mathbf{53\,262}.$$

::: elmelet
**Elméleti háttér — korlátozott diofantikus egyenletek szitával.** Ha $x_1 + \dots + x_n = K$ egyenletet oldunk meg $0 \le x_i \le 9$ feltétellel, az $x_i \ge 10$ tulajdonságok szitálásával kapjuk meg a megoldást.
:::

## 4. feladat

Az első 100 pozitív egész számot felírtuk egy-egy cédulára, és beletettük egy kalapba. Bekötött szemmel, visszatevés nélkül kihúzunk 55 számot. Igaz-e, hogy a kihúzott számok között biztosan van két olyan szám, melyek különbsége éppen 10?

**Megoldás.**

**Igaz.**

Bontsuk az $\{1, 2, \dots, 100\}$ halmazt 10 darab, modulo 10 maradékosztály szerinti láncra:
$$C_r = \{r, r + 10, r + 20, \dots, r + 90\}, \quad \text{ahol } r \in \{1, 2, \dots, 10\}.$$
Minden $C_r$ halmaz pontosan 10 darab számot tartalmaz:
$$C_r = \{a_0, a_1, \dots, a_9\}, \quad \text{ahol } a_t = r + 10t \ (0 \le t \le 9).$$

Két szám különbsége egy $C_r$ osztályon belül pontosan akkor 10, ha szomszédosak a láncban ($|t_1 - t_2| = 1$).
Párosítsuk össze a $C_r$-beli számokat diszjunkt párokba:
$$\{a_0, a_1\}, \ \{a_2, a_3\}, \ \{a_4, a_5\}, \ \{a_6, a_7\}, \ \{a_8, a_9\}.$$
Ez $C_r$-enként 5 pár. A 10 darab osztályban összesen
$$10 \cdot 5 = 50 \text{ darab diszjunkt pár}$$
keletkezik, és ezek a párok együttesen lefedik mind a 100 számot.

Minden ilyen párban a két szám különbsége pontosan 10:
$$(r + 10(2k + 1)) - (r + 10(2k)) = 10.$$

Tekintsük ezt az 50 párt mint 50 „skatulyát”.
Amikor kihúzunk 55 számot a kalapból, a **skatulya-elv** szerint az 50 skatulya közül legalább egybe legalább $\lceil 55/50 \rceil = 2$ szám fog esni.
Mivel minden skatulya egyetlen 10 különbségű számpárból áll, ez a két szám pontosan a skatulya mindkét elemét jelenti.

Így a kihúzott 55 szám között **biztosan van két olyan szám, amelyek különbsége pontosan 10**. $\blacksquare$

*(Megjegyzés: legfeljebb 50 számot lehetne úgy kihúzni, hogy ne legyen köztük 10 különbségű pár: például minden láncból a páros indexűeket választva: $\{r, r + 20, r + 40, r + 60, r + 80\}$, ami $10 \cdot 5 = 50$ szám. 55 számnál ez már lehetetlen.)*

::: elmelet
**Elméleti háttér — skatulyaelv particionálással.** Ha azt akarjuk igazolni, hogy egy részhalmazban biztosan van egy tiltott relációt (itt $|x - y| = 10$) teljesítő pár, az alaphalmazt olyan diszjunkt párokra bontjuk, melyek mindegyike teljesíti a relációt. Ha a kiválasztott elemek száma meghaladja a párok számát, a skatulyaelv miatt legalább egy teljes pár bekerül a kiválasztottak közé.
:::

## 5. feladat

Hozd zárt alakra a következő kifejezést és igazold az egyenlőséget a kettős leszámlálás módszerével:
$$\sum_{k=m}^n \binom{n}{k} \binom{k}{m}$$

[2 pontért megmondjuk, mi a zárt alak]

**Megoldás.**

**A zárt alak: $\mathbf{\binom{n}{m} 2^{n-m}}$.**

**Bizonyítás kettős leszámlálással:**

Tekintsünk egy $n$ elemű társaságot. Azt számoljuk meg kétféleképpen, hogy hányféleképpen választhatunk ki egy tetszőleges méretű $k$ fős bizottságot és azon belül egy $m$ fős elnökséget ($m \le k \le n$).

- **1. számlálás:** Először a $k$ fős bizottságot választjuk ki az $n$ emberből $\binom{n}{k}$ módon, majd a bizottság $k$ tagja közül az $m$ fős elnökséget $\binom{k}{m}$ módon. Összegezve a lehetséges $k = m, \dots, n$ értékekre:
  $$\sum_{k=m}^n \binom{n}{k} \binom{k}{m}.$$
- **2. számlálás:** Először közvetlenül az $n$ ember közül választjuk ki az $m$ fős elnökséget $\binom{n}{m}$ módon. Ezután a megmaradt $n - m$ ember mindegyikéről függetlenül eldöntjük, hogy a bizottság sima tagja legyen-e vagy sem ($2^{n-m}$ lehetőség). Így a lehetőségek száma:
  $$\binom{n}{m} 2^{n-m}.$$

Mivel mindkét módszer ugyanazt a halmazt számlálja meg:
$$\sum_{k=m}^n \binom{n}{k} \binom{k}{m} = \binom{n}{m} 2^{n-m}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — beágyazott részhalmazok kettős leszámlálása.** A kettős leszámlálás lényege a kiválasztási lépések sorrendjének felcserélése: az elnökség kijelölése a bizottság előtt lényegesen egyszerűbb, közvetlen szorzatalakot ad.
:::

## 6. feladat

Egy paintball meccsen mindenki hat másik embert talált el és a meccs után nincs két olyan ember, akit ugyanannyi találat ért. Hány fős társaság paintballozott egymással?

**Megoldás.**

**A társaság 13 fős volt.**

Legyen a résztvevők száma $n$. Tekintsük a játékot irányított gráfként ($u \to v$ él jelzi, ha $u$ eltalálta $v$-t).
- Mindenki kimenő foka $d^+(v) = 6$, így az élek száma $|E| = 6n$.
- A bejövő fokok $d^-(v)$ adják a kapott találatokat. Mivel mindenkit más számú találat ért, a bejövő fokok különböző nemnegatív egészek.
- Senkit sem érhetett több találat, mint ahány másik ember van a pályán, így $0 \le d^-(v) \le n - 1$.
- $n$ darab csúcsra $n$ darab különböző érték jut $\{0, 1, \dots, n - 1\}$-ből, tehát a bejövő fokok pontosan a $0, 1, \dots, n - 1$ számok.

A bejövő fokok összege:
$$\sum_{v \in V} d^-(v) = \frac{(n-1)n}{2}.$$
Mivel $\sum d^+(v) = \sum d^-(v)$:
$$6n = \frac{n(n-1)}{2} \implies 12 = n - 1 \implies n = 13.$$

*Létezik is ilyen 13 fős játék.* Az eddigiek csak azt mutatták meg, hogy más létszám nem lehetséges; azt is ellenőrizni kell, hogy $13$ fővel a feltételek teljesíthetők. Legyenek a játékosok $E_0, E_1, \dots, E_{12}$, és $E_j$-t érje pontosan $j$ találat. Az alábbi táblázat egy megfelelő meccset ad meg (minden sorban hat név áll, és az $E_j$ név pontosan $j$ sorban fordul elő — ez oszloponként megszámolva könnyen ellenőrizhető):

| játékos | akiket eltalált |
|:-:|:--|
| $E_0$ | $E_5, E_8, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_1$ | $E_5, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_2$ | $E_5, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_3$ | $E_4, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_4$ | $E_3, E_7, E_9, E_{10}, E_{11}, E_{12}$ |
| $E_5$ | $E_4, E_6, E_8, E_{10}, E_{11}, E_{12}$ |
| $E_6$ | $E_4, E_5, E_8, E_{10}, E_{11}, E_{12}$ |
| $E_7$ | $E_4, E_6, E_8, E_{10}, E_{11}, E_{12}$ |
| $E_8$ | $E_3, E_6, E_7, E_9, E_{11}, E_{12}$ |
| $E_9$ | $E_3, E_6, E_7, E_8, E_{11}, E_{12}$ |
| $E_{10}$ | $E_2, E_6, E_7, E_8, E_9, E_{12}$ |
| $E_{11}$ | $E_2, E_6, E_8, E_9, E_{10}, E_{12}$ |
| $E_{12}$ | $E_1, E_5, E_8, E_9, E_{10}, E_{11}$ |

(Senki sem lőtte önmagát. A táblázatot mohón készítettük: a legtöbb találatot igénylő $E_{12}$-től lefelé haladva minden $E_j$-hez azt a $j$ játékost választottuk lövőnek, akinek a legtöbb lövése maradt még.)

::: elmelet
**Elméleti háttér — fokszámösszeg irányított gráfban.** Irányított gráfban az élek száma a kimenő fokok és a bejövő fokok összegeként is megkapható. A skatulyaelv miatt $n$ darab különböző, legfeljebb $n-1$ értékű nemnegatív egész összege szükségszerűen $\binom{n}{2}$.
:::

## 7. feladat

Adott $n \ge 5$ valós szám. Minden lehetséges módon számpárokat képeztünk belőlük, és vettük minden számpárban a számok összegét. Az így kapott $\binom{n}{2}$ összeg közül legalább $(n^2 - 3n + 4)/2$ racionális. Bizonyítsuk be, hogy akkor az összes összeg racionális. Következik-e a feltételből az is, hogy minden megadott szám racionális?

**Megoldás.**

Jelölje a számokat $x_1, \dots, x_n$. Legyen $G$ az a gráf, melyben $\{i, j\}$ él, ha $x_i + x_j \in \mathbb{Q}$.
A komplementer élhalmaza:
$$|E(\overline{G})| = \binom{n}{2} - |E(G)| \le \frac{n(n-1)}{2} - \frac{n^2 - 3n + 4}{2} = n - 2.$$

1. **$G$ összefüggő:** Ha $G$-nek legalább 2 komponense volna ($k$ és $n - k$ méretűek), akkor $|E(\overline{G})| \ge k(n - k) \ge n - 1$ volna, ami ellentmondás.
2. **$G$-ben van háromszög ($K_3$):** Mantel tétele szerint egy háromszögmentes gráf élszáma legfeljebb $\lfloor n^2/4 \rfloor$. Mivel $n \ge 5$-re
   $$|E(G)| - \frac{n^2}{4} \ge \frac{(n-2)(n-4)}{4} > 0,$$
   $G$-ben biztosan van háromszög, csúcsai legyenek $a, b, c$.
3. **Minden szám racionális:** A háromszög éleiből $x_a + x_b = q_1, x_b + x_c = q_2, x_c + x_a = q_3 \in \mathbb{Q}$, amiből
   $$x_a = \frac{q_1 - q_2 + q_3}{2} \in \mathbb{Q}.$$
   Mivel $G$ összefüggő, bármely más csúcsra $x_j \in \mathbb{Q}$, mert az élek mentén $x_j = (x_i + x_j) - x_i$.

Mivel **mind az $n$ megadott szám racionális**, bármely két szám összege $x_i + x_j$ is racionális, tehát **az összes összeg racionális**.

**Válasz:** Igen, következik, hogy mindegyik megadott szám racionális. $\blacksquare$

::: elmelet
**Elméleti háttér — Mantel-tétel és gráf-összefüggőség.** Az élek nagy száma ($> n^2/4$) kikényszeríti a háromszöget. A háromszög három egyenletéből a három ismeretlen egyértelműen kiszámolható és racionálisnak adódik. Az összefüggőség ezután a racionális tulajdonságot az egész gráfra kiterjeszti.

*A Mantel-tétel bizonyítása.* Legyen $H$ egy $n$ csúcsú, $e$ élű háromszögmentes gráf. Ha $xy$ él, akkor $x$-nek és $y$-nak nincs közös szomszédja (különben háromszög volna), így $\deg(x) + \deg(y) \le n$. Ezt minden élre összeadva a bal oldalon minden $v$ csúcs $\deg(v)$-szer szerepel ($\deg(v)$ élnek végpontja), tehát
$$\sum_{v} \deg(v)^2 \le n\,e.$$
A számtani és négyzetes közép közti egyenlőtlenség (Cauchy–Schwarz) szerint $\sum_v \deg(v)^2 \ge \frac{1}{n}\Big(\sum_v \deg(v)\Big)^2 = \frac{(2e)^2}{n}$. A kettőt összevetve $\frac{4e^2}{n} \le ne$, azaz $e \le \frac{n^2}{4}$. (A korlát éles: a $K_{\lfloor n/2\rfloor, \lceil n/2\rceil}$ teljes páros gráf háromszögmentes, és $\lfloor n^2/4 \rfloor$ éle van.)
:::

# Kombinatorika 1 – 1. javító ZH (régi) – megoldások

### Kombinatorika 1 normál · 2023. november 25.

Emlékeztetőül, a Fibonacci-sorozat definíciója: $F_0 = 0$, $F_1 = 1$, $n \ge 2$ esetén $F_n = F_{n-1} + F_{n-2}$.

## 1. feladat

a) Hányféleképpen írhatjuk fel a 25-öt pontosan 5 darab pozitív egész szám összegeként, ha figyelembe vesszük az összeadandók sorrendjét is? (Tehát az $1+1+1+1+21$ és az $1+1+21+1+1$ felírásokat különbözőnek tekintjük.)

b) Hányféleképpen írhatjuk fel a 25-öt legalább két darab pozitív egész szám összegeként, ha figyelembe vesszük az összeadandók sorrendjét is?

**Megoldás.**

**a) $\mathbf{\binom{24}{4} = 10\,626}$ féleképpen.**

A feladat az $x_1 + x_2 + x_3 + x_4 + x_5 = 25$ egyenlet pozitív egész ($x_i \ge 1$) megoldásainak száma.
Képzeljünk el 25 darab 1-est egy sorban. Közöttük $25 - 1 = 24$ lehetséges hely van. Ezen 24 hely közül $5 - 1 = 4$ helyre teszünk elválasztójelet:
$$\binom{25 - 1}{5 - 1} = \binom{24}{4} = \frac{24 \cdot 23 \cdot 22 \cdot 21}{24} = 23 \cdot 22 \cdot 21 = \mathbf{10\,626}.$$

*(Vagy új változókkal: $y_i = x_i - 1 \ge 0$, ekkor $y_1 + \dots + y_5 = 20$, megoldásszám $\binom{20 + 5 - 1}{5 - 1} = \binom{24}{4}$.)*

**b) $\mathbf{2^{24} - 1 = 16\,777\,215}$ féleképpen.**

A 25 szám összes lehetséges rendezett felbontásában (kompozíciójában) a 25 darab 1-es közötti 24 hely mindegyikén vagy teszünk vágást, vagy nem. Mivel mind a 24 helyen egymástól függetlenül dönthetünk (2 lehetőség helyenként), az összes kompozíciók száma:
$$2^{24} = 16\,777\,216.$$
Ezek közül pontosan egyetlen olyan felírás van, amelyben a tagok száma nem legalább 2: az 1 tagú felírás, azaz maga a $25$ (ahol egyetlen helyre sem tettünk vágást).
Tehát a legalább két tagú felírások száma:
$$2^{24} - 1 = 16\,777\,216 - 1 = \mathbf{16\,777\,215}.$$

::: elmelet
**Elméleti háttér — kompozíciók és pálcika-golyó módszer.** Egy $n$ szám $k$ darab pozitív egész tag összegére való felbontásainak száma a sorrend figyelembevételével $\binom{n-1}{k-1}$. Az összes pozitív tagú kompozíciók száma tetszőleges tagszám mellett $\sum_{k=1}^n \binom{n-1}{k-1} = 2^{n-1}$.
:::

## 2. feladat

Egy polcon lévő $n$ könyv közül hányféleképpen vehetünk le néhányat, ha nem szeretnénk szomszédos könyveket levenni?

**Megoldás.**

**$\mathbf{F_{n+2}}$ féleképpen (ha a 0 könyv levétele is megengedett), illetve $\mathbf{F_{n+2} - 1}$ féleképpen (ha legalább 1 könyvet le kell venni).**

Jelölje $a_n$ az $\{1, 2, \dots, n\}$ sorozat olyan részhalmazainak számát, amelyek nem tartalmaznak két szomszédos számot.

Bontsuk az eseteket az $n$-edik könyv állapota szerint:
- **Ha az $n$-edik könyvet NEM vesszük le:** ekkor az első $n - 1$ könyv közül kell szomszédmentes részhalmazt választanunk, erre a definíció szerint $a_{n-1}$ lehetőség van.
- **Ha az $n$-edik könyvet LEVESSZÜK:** ekkor az $(n-1)$-edik könyvet a feltétel miatt nem vehetjük le, a maradék első $n - 2$ könyv közül választhatunk szomszédmentesen, erre $a_{n-2}$ lehetőség van.

Ez a két eset egymást kizárja és lefedi az összes esetet, így:
$$a_n = a_{n-1} + a_{n-2}.$$

Nézzük a kezdőértékeket:
- $n = 0$: $a_0 = 1$ (az üres választás: 0 könyv levétele),
- $n = 1$: $a_1 = 2$ (nem veszünk le semmit, vagy levesszük az 1-es könyvet),
- $n = 2$: $a_2 = 3$ ($\emptyset, \{1\}, \{2\}$),
- $n = 3$: $a_3 = 5$ ($\emptyset, \{1\}, \{2\}, \{3\}, \{1, 3\}$).

A Fibonacci-sorozat definíciója szerint $F_0 = 0, F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, \dots$
Látható, hogy $a_n = F_{n+2}$.
- Ha a „néhány” könyv megengedi a 0 könyv levételét is (üres halmaz), akkor az eredmény: **$F_{n+2}$**.
- Ha legalább egy könyvet le kell venni (nem üres halmaz), akkor az eredmény: **$F_{n+2} - 1$**.

::: elmelet
**Elméleti háttér — szomszédmentes részhalmazok és Fibonacci-rekurzió.** Az utolsó elem szerinti esetszétválasztás közvetlenül a Fibonacci-rekurzióra ($a_n = a_{n-1} + a_{n-2}$) vezet. Ismert összefüggés a binomiális együtthatókkal is: $a_n = \sum_{k \ge 0} \binom{n - k + 1}{k} = F_{n+2}$.
:::

## 3. feladat

Egy $2025 \times 2025$-ös táblázat mezőibe tetszőlegesen beírjuk az 1, 2, 3 számok valamelyikét és kiszámítjuk a 2025 darab sorban, a 2025 darab oszlopban és a főátlóban (mely a bal felső saroktól a jobb alsó sarokig húzódik) az ott lévő számok összegét. Tudjuk, hogy a főátlóban páros sok 2-es szerepel, igaz-e, hogy a kapott összegek között lesz két azonos?

**Megoldás.**

**Igaz, biztosan lesz két azonos összeg.**

A kiszámított összegek száma:
$$2025 \text{ (sorösszeg)} + 2025 \text{ (oszlopösszeg)} + 1 \text{ (főátló összege)} = 4051 \text{ darab összeg}.$$

1. **A lehetséges összegek tartománya:**
   Minden sorban, oszlopban és a főátlóban pontosan 2025 darab szám van, és mindegyik szám az $\{1, 2, 3\}$ halmazból való.
   - A legkisebb lehetséges összeg: $2025 \cdot 1 = 2025$ (ha csupa 1-es van).
   - A legnagyobb lehetséges összeg: $2025 \cdot 3 = 6075$ (ha csupa 3-as van).
   A lehetséges összegek száma:
   $$6075 - 2025 + 1 = 4051 \text{ darab lehetséges egész érték}.$$

2. **Indirekt feltevés:**
   Tegyük fel indirekt, hogy a 4051 összeg **mind különböző**.
   Mivel pontosan 4051 összegünk van és pontosan 4051 lehetséges érték a $[2025, 6075]$ intervallumban, a kapott összegeknek a $\{2025, 2026, \dots, 6075\}$ halmaz **minden egyes elemét pontosan egyszer** fel kell venniük!

3. **Paritásvizsgálat:**
   - **A 4051 összeg teljes összege a táblázat mezői alapján:**
     Legyen $S = \sum_{i,j} a_{i,j}$ a táblázat összes mezőjében lévő számok összege.
     Minden mező pontosan egy sorban és egy oszlopban szerepel. Így a 2025 sorösszeg összege $S$, a 2025 oszlopösszeg összege szintén $S$.
     A 4051 összeg összege tehát:
     $$\Sigma_{\text{összes}} = \sum_{i=1}^{2025} (\text{sor}_i) + \sum_{j=1}^{2025} (\text{oszlop}_j) + (\text{főátló}) = S + S + (\text{főátló}) = 2S + (\text{főátló}).$$
     Mivel $2S$ páros egész szám, a teljes összeg paritása **megegyezik a főátló összegének paritásával**:
     $$\Sigma_{\text{összes}} \equiv (\text{főátló}) \pmod 2.$$

   - **A főátló összegének paritása:**
     A főátlóban 2025 darab szám áll az $\{1, 2, 3\}$ halmazból. Modulo 2 vizsgálva:
     $$1 \equiv 1, \quad 3 \equiv 1, \quad 2 \equiv 0 \pmod 2.$$
     Tehát a főátló összege páros $\iff$ páros sok páratlan szám (1-es és 3-as) van benne.
     A feltétel szerint a főátlóban **páros sok 2-es** szerepel.
     Mivel a főátlóban a számok teljes száma 2025 (páratlan), az 1-esek és 3-asok száma:
     $$2025 - (\text{páros}) = \text{PÁRATLAN}.$$
     Mivel páratlan sok páratlan szám van a főátlóban, **a főátló összege PÁRATLAN**:
     $$(\text{főátló}) \equiv 1 \pmod 2 \implies \Sigma_{\text{összes}} \equiv 1 \pmod 2.$$

   - **A $\{2025, \dots, 6075\}$ halmaz elemeinek összege:**
     Ha mind a 4051 szám megjelenne egyszer, az összegük:
     $$\sum_{k=2025}^{6075} k = \frac{2025 + 6075}{2} \cdot 4051 = 4100 \cdot 4051 = 16\,609\,100,$$
     ami **PÁROS** szám (hiszen a 4100 páros)!
     *(Vagy paritással: az intervallum első száma 2025 (páratlan), utolsó száma 6075 (páratlan). A páratlan számok száma $\frac{6075 - 2025}{2} + 1 = 2026$, ami páros, így a páratlan számok összege páros, a párosaké páros, a teljes összeg páros.)*

4. **Ellentmondás:**
   A táblázat mezőinek összeadásából $\Sigma_{\text{összes}}$ páratlan, míg a feltételezett 4051 különböző érték összege páros.
   Ez lehetetlen, tehát az indirekt feltevés hamis: **nem lehet mind a 4051 összeg különböző**, vagyis biztosan van legalább két azonos összeg. $\blacksquare$

::: elmelet
**Elméleti háttér — kettős összegzés és paritási invariáns.** Amikor az értékek elméleti tartománya méretében megegyezik a minták számával, az injektivitás (különbözőség) szürjektivitást kényszerít ki: minden lehetséges értéknek pontosan egyszer kell előfordulnia. Ezt gyakran paritási ellentmondással cáfoljuk: a rendszert leíró összesített invariáns (itt $2S + \text{átló}$) paritása összevethető a teljes értékkészlet összegének paritásával.
:::

## 4. feladat

Adott 6 levél és minden levélhez egy megcímkézett boríték. Hányféleképpen helyezhetjük el a leveleket a megcímkézett borítékokba úgy, hogy semelyik levél se kerüljön a hozzá tartozó borítékba, ha

a) minden borítékba pontosan egy levél kerül?

b) egy borítékba több levél is kerülhet?

**Megoldás.**

**a) Minden borítékba pontosan egy levél kerül:**

**265 féleképpen.**

Ez a klasszikus derangement (fixpontmentes permutáció) feladat 6 elemre ($D_6$).
Jelölje $A_i$ ($i = 1, \dots, 6$) azon bijekciókat, ahol az $i$-edik levél a saját borítékjába kerül.
A logikai szita formula szerint:
$$D_6 = 6! \sum_{k=0}^6 \frac{(-1)^k}{k!} = 720 \left(1 - 1 + \frac{1}{2!} - \frac{1}{3!} + \frac{1}{4!} - \frac{1}{5!} + \frac{1}{6!}\right)$$
$$D_6 = 720 \left(\frac{1}{2} - \frac{1}{6} + \frac{1}{24} - \frac{1}{120} + \frac{1}{720}\right) = 360 - 120 + 30 - 6 + 1 = \mathbf{265}.$$

---

**b) Egy borítékba több levél is kerülhet:**

**$\mathbf{5^6 = 15\,625}$ féleképpen.**

Mivel egy borítékba tetszőlegesen több levél is kerülhet (és boríték üresen is maradhat), a levelek elhelyezése egymástól teljesen független.
Az $i$-edik levél tetszőleges borítékba tehető, kivéve az $i$-edik borítékot.
Mivel 6 boríték van, minden levél számára pontosan $6 - 1 = 5$ megengedett boríték áll rendelkezésre.
A 6 levélre a független döntések száma a szorzási szabály szerint:
$$5^6 = \mathbf{15\,625}.$$

::: elmelet
**Elméleti háttér — derangement és független függvények.** (a) Bijekciók esetén (minden dobozba 1 golyó) a feltételek erősen csatoltak, a megoldást a szitaformula általános derangement-képlete ($n! \sum \frac{(-1)^k}{k!} = [\frac{n!}{e}]$) adja. (b) Általános leképezéseknél a kapacitáskorlát nélkül a komponensek szétesnek független választások szorzatára: minden elem a sajátján kívüli $n - 1$ dobozba mehet, így a válasz $(n - 1)^n$.
:::

## 5. feladat

Keressünk zárt formulát az alábbi kifejezésre és igazoljuk az egyenlőséget a kettős leszámlálás módszerével!
$$\sum_{k=0}^n k^2 \binom{n}{k}$$

[2 pontért megmondjuk, mi a zárt alak]

**Megoldás.**

**A zárt alak: $\mathbf{n(n+1) 2^{n-2}}$ (vagy $n 2^{n-1} + n(n-1)2^{n-2}$).**

**Bizonyítás kettős leszámlálással:**

Tekintsünk egy $n$ fős társaságot. Azt számoljuk meg kétféleképpen, hogy hányféleképpen választhatunk ki a társaságból egy tetszőleges méretű bizottságot, és a bizottság tagjai közül egy **elnököt** és egy **titkárt**, ha az elnök és a titkár **lehet ugyanaz a személy is**.

- **1. számlálás (előbb a bizottság, majd a tisztviselők):**
  Rögzítsük a bizottság létszámát: legyen ez $k$ ($1 \le k \le n$).
  1. A $k$ fős bizottságot $\binom{n}{k}$ módon választhatjuk ki.
  2. A kiválasztott $k$ ember közül az elnököt $k$ módon választhatjuk ki.
  3. A titkárt szintén a bizottság tagjai közül $k$ módon választhatjuk ki (mivel megengedett, hogy ugyanaz a személy töltse be mindkét posztot).
  Ez a bizottság kijelölése után $k \cdot k = k^2$ lehetőség.
  Összegezve az összes $k = 0, 1, \dots, n$ értékre (a $k = 0$ eset 0-t ad):
  $$\sum_{k=0}^n k^2 \binom{n}{k}.$$

- **2. számlálás (előbb a tisztviselők, majd a többi bizottsági tag):**
  Bontsuk a lehetőségeket két diszjunkt esetre:
  1. **Az elnök és a titkár ugyanaz a személy:**
     Ezt a közös tisztséget viselő embert $n$ féleképpen választhatjuk ki az $n$ főből.
     A megmaradt $n - 1$ ember mindegyikéről függetlenül eldöntjük, hogy tagja legyen-e a bizottságnak vagy sem: erre $2^{n-1}$ lehetőség van.
     Ebben az esetben a lehetőségek száma:
     $$n 2^{n-1}.$$
  2. **Az elnök és a titkár két különböző személy:**
     Az elnököt $n$ féleképpen, a titkárt tőle különbözően $n - 1$ féleképpen választhatjuk ki: ez $n(n - 1)$ lehetőség.
     A maradék $n - 2$ ember mindegyikéről függetlenül döntünk a bizottsági tagságról: erre $2^{n-2}$ lehetőség van.
     Ebben az esetben a lehetőségek száma:
     $$n(n - 1) 2^{n-2}.$$

  A két diszjunkt eset összege:
  $$n 2^{n-1} + n(n - 1) 2^{n-2} = n 2^{n-2} \cdot 2 + n(n - 1) 2^{n-2} = n 2^{n-2} (2 + n - 1) = \mathbf{n(n+1) 2^{n-2}}.$$

Mivel mindkét számolás ugyanannak a struktúrának a száma:
$$\sum_{k=0}^n k^2 \binom{n}{k} = n(n+1) 2^{n-2}. \quad \blacksquare$$

*(Algebrai levezetés deriválással: $(1 + x)^n = \sum \binom{n}{k} x^k$. Deriválva: $n(1+x)^{n-1} = \sum k \binom{n}{k} x^{k-1}$. Megszorozva $x$-szel: $nx(1+x)^{n-1} = \sum k \binom{n}{k} x^k$. Újra deriválva: $n(1+x)^{n-1} + n(n-1)x(1+x)^{n-2} = \sum k^2 \binom{n}{k} x^{k-1}$. Behelyettesítve $x = 1$-et: $n 2^{n-1} + n(n-1)2^{n-2} = n(n+1)2^{n-2}$.)*

::: elmelet
**Elméleti háttér — tisztviselő-választás modell és generátorfüggvények.** A $k^2$ szorzó kombinatorikusan egy rendezett pár kiválasztását jelenti a $k$ elemű halmazból. Mivel a pár két eleme lehet azonos vagy különböző, az esetbontás a $k^2 = k(k-1) + k$ azonosság kombinatorikus megfelelője (ahol $\binom{k}{2} = \frac{k(k-1)}{2}$ két különböző elem kiválasztása).
:::

## 6. feladat

Mutasd meg, hogy ha egy egyszerű gráfban minden pont foka legalább három, akkor a gráfban van páros hosszúságú kör!

**Megoldás.**

Tekintsük a gráf egy **leghosszabb egyszerű útját**:
$$P = v_1 v_2 \dots v_m.$$

1. **A kezdőpont szomszédai mind a pályára illeszkednek:**
   Mivel $P$ maximális hosszúságú egyszerű út a gráfban, a $v_1$ végpont nem köthető össze egyetlen olyan csúccsal sem, amely nem szerepel a $P$ úton (ellenkező esetben a sétát az új csúccsal meghosszabbítva egy $m+1$ csúcsú egyszerű utat kapnánk, ami ellentmondana $P$ maximalitásának).
   Ezért $v_1$ minden szomszédja szükségképpen a $P$ út csúcsai közül kerül ki:
   $$N(v_1) \subseteq \{v_2, v_3, \dots, v_m\}.$$

2. **Legalább három szomszéd az úton:**
   Mivel $G$ egyszerű gráf és minden pont foka legalább $3$, a $v_1$ csúcsnak legalább 3 szomszédja van $P$-n. A közvetlen szomszédja $v_2$, így létezik még legalább két további szomszédja a $P$ úton.
   Jelölje e két szomszédot $v_i$ és $v_j$, ahol indexeikre:
   $$2 < i < j \le m.$$

3. **Három egyszerű kör képzése:**
   A $v_1 v_i$ és $v_1 v_j$ élek a $P$ út szakaszaival három egyszerű kört határoznak meg:
   - $C_1 = v_1 v_2 \dots v_i v_1$, melynek hossza $i$;
   - $C_2 = v_1 v_2 \dots v_j v_1$, melynek hossza $j$;
   - $C_3 = v_1 v_i v_{i+1} \dots v_j v_1$, amely a $v_1 v_i$ élből, a $P$ út $v_i$-től $v_j$-ig tartó szakaszából ($j - i$ darab él) és a $v_j v_1$ élből áll. Ennek hossza:
     $$|C_3| = 1 + (j - i) + 1 = j - i + 2.$$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.1,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % P ut csucsai
  \node[v, fill=yellow!20] (v1) at (0, 0) {$v_1$};
  \node[v] (v2) at (1.2, 0) {$v_2$};
  \node[font=\small] (dots1) at (2.2, 0) {$\dots$};
  \node[v, fill=blue!15] (vi) at (3.2, 0) {$v_i$};
  \node[font=\small] (dots2) at (4.2, 0) {$\dots$};
  \node[v, fill=green!15] (vj) at (5.2, 0) {$v_j$};
  \node[font=\small] (dots3) at (6.2, 0) {$\dots$};
  \node[v] (vm) at (7.2, 0) {$v_m$};

  % P ut szakaszai
  \draw[very thick] (v1) -- (v2) -- (dots1) -- (vi) -- (dots2) -- (vj) -- (dots3) -- (vm);

  % Hurkok (v1-bol vi-be es vj-be)
  \draw[thick, blue!80!black] (v1) to[bend left=35] node[above, font=\scriptsize] {$v_1 v_i \text{ húr}$} (vi);
  \draw[thick, red!80!black] (v1) to[bend left=45] node[above, font=\scriptsize] {$v_1 v_j \text{ húr}$} (vj);

  % Feliratok a harom korre
  \node[font=\footnotesize, blue!80!black] at (1.6, 0.7) {$C_1 \ (h=i)$};
  \node[font=\footnotesize, red!80!black] at (2.6, 1.4) {$C_2 \ (h=j)$};
  \node[font=\footnotesize, green!50!black] at (4.2, -0.5) {$C_3 \ (h=j-i+2)$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

4. **Paritásvizsgálat:**
   - Ha $i$ páros, akkor $C_1$ egy **páros hosszúságú kör**.
   - Ha $j$ páros, akkor $C_2$ egy **páros hosszúságú kör**.
   - Ha mind $i$, mind $j$ páratlan szám, akkor a különbségük $j - i$ páros szám (két páratlan szám különbsége páros). Ekkor
     $$|C_3| = j - i + 2$$
     szintén **páros szám**, tehát $C_3$ egy **páros hosszúságú kör**.

Mivel minden esetben találunk páros hosszúságú kört, a gráfban **biztosan van páros hosszúságú kör**. $\blacksquare$

::: elmelet
**Elméleti háttér — leghosszabb út technika és körparitás.** Az extremális gráfelmélet egyik legerősebb módszere a leghosszabb út vizsgálata: ha egy $P$ egyszerű út maximális hosszúságú, akkor végpontjaiból nem indulhat él a $P$-n kívüli csúcsokba, így minden szomszédjuk magán a $P$ úton helyezkedik el. Ha a minimális fokszám $\delta(G) \ge 3$, akkor a kezdőpontnak a közvetlen szomszédján kívül még legalább két éle (húrja) vezet az út későbbi pontjaiba, melyek három különböző kört határoznak meg. A három kör hosszai ($i$, $j$ és $j - i + 2$) közül a paritási összefüggések miatt legalább az egyik szükségszerűen páros.
:::

## 7. feladat

Mutasd meg, hogy ha 51 db pozitív egész összege 100, akkor két csoportba oszthatóak úgy, hogy a számok összege mindkét csoportban 50.

**Megoldás.**

Jelölje a megadott számokat $a_1, a_2, \dots, a_{51} \in \mathbb{Z}^+$, összegük $\sum_{i=1}^{51} a_i = 100$.

Rendezzük a számokat tetszőleges rögzített sorrendbe, és tekintsük az első 51 darab részletösszeget (prefixösszeget):
$$s_0 = 0, \quad s_1 = a_1, \quad s_2 = a_1 + a_2, \quad \dots, \quad s_m = \sum_{k=1}^m a_k, \quad \dots, \quad s_{50} = \sum_{k=1}^{50} a_k.$$

Mivel mindegyik $a_i$ pozitív egész ($a_i \ge 1$), a részletösszegek sorozata szigorúan monoton növekvő:
$$0 = s_0 < s_1 < s_2 < \dots < s_{50}.$$
Mivel az összes 51 szám összege 100, és az utolsó szám $a_{51} \ge 1$, az $s_{50}$ összegre:
$$s_{50} = 100 - a_{51} \le 100 - 1 = 99 < 100.$$
Ez a sorozat tehát összesen **51 darab különböző egész számot** tartalmaz, melyek mind a $[0, 99]$ tartományba esnek ($0 \le s_m < 100$).

Tekintsük ezen 51 szám **modulo 50 vett maradékait**:
$$r_m = s_m \bmod 50 \in \{0, 1, 2, \dots, 49\} \quad (m = 0, 1, \dots, 50).$$
A lehetséges maradékosztályok száma pontosan **50**.

Mivel 51 darab számunk van, de csak 50 lehetséges maradékosztály létezik, a **skatulya-elv** szerint van legalább két olyan index, $0 \le i < j \le 50$, amelyekhez azonos maradék tartozik:
$$s_j \equiv s_i \pmod{50} \implies 50 \mid (s_j - s_i).$$

Mivel $s_j > s_i$, a különbségük pozitív, továbbá $s_j < 100$ és $s_i \ge 0$ miatt:
$$0 < s_j - s_i \le s_{50} < 100.$$

A 0 és 100 nyílt intervallumba eső egészek között egyetlenegy 50-nel osztható szám létezik: maga az **50**. Szükségképpen tehát:
$$s_j - s_i = 50.$$

Mivel $s_j - s_i = \sum_{k=i+1}^j a_k = 50$, az $\{a_{i+1}, a_{i+2}, \dots, a_j\}$ számok összege **pontosan 50**.
A megmaradt számok összege szintén:
$$\sum_{k=1}^{51} a_k - 50 = 100 - 50 = \mathbf{50}.$$

Ez a kiválasztás a megadott 51 darab számot pontosan két olyan csoportra osztja, amelyekben az elemek összege 50. $\blacksquare$

::: elmelet
**Elméleti háttér — prefixösszegek és skatulyaelv részösszegekre.** A prefixösszegek módszere a részösszegek keresésének leghatékonyabb eszköze: egymást követő tagok összege két prefixösszeg különbségeként ($s_j - s_i = \sum_{k=i+1}^j a_k$) fejezhető ki. Ha csupán az első 51 prefixösszeget vizsgáljuk ($s_0, s_1, \dots, s_{50}$), akkor a skatulyaelv miatt azonnal kapunk két mod 50 kongruens összeget, miközben $s_{50} < 100$ miatt a különbségük szigorúan 0 és 100 közé esik — így a 100-as határeset vizsgálata nélkül, közvetlenül az 50 adódik.
:::

# Kombinatorika 1 – 1. ZH (2026) – megoldások

### Kombinatorika 1 normál · 2026. október 19.

## 1. feladat

Egy cukrászdában négyféle muffin kapható. Hányféleképpen rendelhetünk

a) pontosan 16 muffint;

b) legfeljebb 16 muffint,

ha mindkét esetben minden fajtából legalább kettőt kérünk? A rendelésnél csak az számít, hogy az egyes fajtákból hányat kérünk.

**Megoldás.**

**a) $\binom{11}{3} = 165$; b) $\binom{12}{4} = 495$.**

Jelölje $x_1, x_2, x_3, x_4$ az egyes fajtákból kért muffinok számát. Egy rendelés éppen egy $(x_1, x_2, x_3, x_4)$ számnégyes, ahol $x_i \ge 2$.

**a)** Az $x_1 + x_2 + x_3 + x_4 = 16$, $x_i \ge 2$ egyenlet megoldásait keressük. A kötelező $2 \cdot 4 = 8$ muffint előre „lefoglaljuk”: legyen $y_i = x_i - 2 \ge 0$. Ekkor
$$y_1 + y_2 + y_3 + y_4 = 16 - 8 = 8, \qquad y_i \ge 0,$$
és ez kölcsönösen egyértelmű megfeleltetés a két egyenlet megoldásai között. A nemnegatív megoldások száma az ismétléses kombináció képlete (pöttyök és elválasztók: $8$ pötty és $3$ elválasztó $11$ helyen) szerint
$$\binom{8 + 4 - 1}{4 - 1} = \binom{11}{3} = \frac{11 \cdot 10 \cdot 9}{6} = 165.$$

**b)** Most $x_1 + x_2 + x_3 + x_4 \le 16$, $x_i \ge 2$, azaz $y_1 + y_2 + y_3 + y_4 \le 8$, $y_i \ge 0$. Vezessünk be egy ötödik, „fiktív” változót, a **hiányt**: $y_5 = 8 - (y_1 + y_2 + y_3 + y_4) \ge 0$. Ekkor
$$y_1 + y_2 + y_3 + y_4 + y_5 = 8, \qquad y_i \ge 0,$$
és ez ismét bijekció (az első négy változó egyértelműen meghatározza $y_5$-öt, és fordítva). A megoldások száma
$$\binom{8 + 5 - 1}{5 - 1} = \binom{12}{4} = \frac{12 \cdot 11 \cdot 10 \cdot 9}{24} = 495.$$

*Ellenőrzés esetszétválasztással.* Ha a rendelt muffinok száma $8 + s$ ($s = 0, 1, \dots, 8$), akkor az a) rész szerint $\binom{s + 3}{3}$ rendelés van, és a „hokiütő-azonosság” szerint
$$\sum_{s=0}^{8}\binom{s+3}{3} = \binom{3}{3} + \binom{4}{3} + \dots + \binom{11}{3} = \binom{12}{4} = 495.$$

::: elmelet
**Elméleti háttér — ismétléses kombináció alsó és felső korláttal.**

- *Ismétléses kombináció:* az $x_1 + \dots + x_k = m$, $x_i \ge 0$ egyenlet megoldásainak száma $\binom{m + k - 1}{k - 1}$ (bijekció $m$ pötty és $k - 1$ elválasztó sorozataival).
- *Alsó korlát:* ha $x_i \ge c_i$, az $y_i = x_i - c_i$ eltolás a feltételt $y_i \ge 0$-ra, az összeget $m - \sum c_i$-re változtatja.
- *Egyenlőtlenség:* az $x_1 + \dots + x_k \le m$ feltétel egy új, $x_{k+1} = m - \sum x_i \ge 0$ **hiányváltozóval** egyenletté alakul, eggyel több változóval: $\binom{m + k}{k}$ megoldás.
- *Hokiütő-azonosság:* $\sum_{s=0}^{N}\binom{s + r}{r} = \binom{N + r + 1}{r + 1}$. (Kombinatorikusan: az $[N + r + 1]$ halmaz $r + 1$ elemű részhalmazait a legnagyobb elemük szerint csoportosítjuk; ha a legnagyobb elem $s + r + 1$, a többi $r$ elemet $\binom{s + r}{r}$-féleképpen választhatjuk.) A b) rész két megoldása éppen ezt az azonosságot igazolja.
:::

## 2. feladat

Hány különböző anagrammája van az ALKOHOLTILALOM szónak

a) minden további megkötés nélkül;

b) ha semelyik két O betű nem áll egymás mellett?

Az anagrammában a szó összes betűjét felhasználjuk. Az azonos betűk felcserélése nem ad új anagrammát.

**Megoldás.**

A szó 14 betűs. Betűgyakoriságok: L: 4, O: 3, A: 2, K, H, T, I, M: 1-1 (ellenőrzés: $4 + 3 + 2 + 5 = 14$).

**a) $\dfrac{14!}{4!\,3!\,2!} = 302\,702\,400$.**

Ismétléses permutáció: ha a 14 betűt megkülönböztetnénk, $14!$ sorrend volna; minden anagrammát annyiszor kapunk meg, ahányféleképpen az L-ek ($4!$), az O-k ($3!$) és az A-k ($2!$) egymás között permutálhatók. A tehénszabály szerint
$$\frac{14!}{4!\,3!\,2!} = \frac{87\,178\,291\,200}{288} = 302\,702\,400.$$

**b) $\dfrac{11!}{4!\,2!}\cdot\dbinom{12}{3} = 831\,600 \cdot 220 = 182\,952\,000$.**

Először rakjuk sorba a 11 nem-O betűt (L: 4, A: 2, K, H, T, I, M: 1-1):
$$\frac{11!}{4!\,2!} = \frac{39\,916\,800}{48} = 831\,600$$
féleképpen. A 11 betű között és a két szélen összesen $12$ „rés” van:
$$\_\ B_1\ \_\ B_2\ \_\ \cdots\ \_\ B_{11}\ \_$$
Két O pontosan akkor nem kerül egymás mellé, ha a három O három **különböző** résbe kerül (egy résbe legfeljebb egy). Mivel az O-k egyformák, csak az számít, melyik három rést választjuk: $\binom{12}{3} = 220$ lehetőség. Minden jó anagramma pontosan egyszer keletkezik (a nem-O betűk sorrendje és az O-k helye egyértelműen leolvasható belőle), így a független választás elve szerint a válasz $831\,600 \cdot 220 = 182\,952\,000$.

::: elmelet
**Elméleti háttér — ismétléses permutáció és a „rések” módszere.** $n$ elem sorrendjeinek száma, ha az elemek között $n_1, \dots, n_k$ darab egyforma van: $\frac{n!}{n_1!\cdots n_k!}$ (tehénszabály: minden valódi sorrendet $n_1!\cdots n_k!$-szor számolunk, ha az egyformákat megkülönböztetjük). **Tiltott szomszédság** esetén a „rossz” betűket utoljára helyezzük el: a többi $m$ betű között $m + 1$ rés van, és ha $r$ egyforma betűből semelyik kettő nem lehet szomszédos, akkor ezeket $\binom{m+1}{r}$-féleképpen tehetjük a résekbe. (Ha az $r$ betű különböző volna, $\binom{m+1}{r}r!$ lehetőség lenne.) A módszer azért helyes, mert két O pontosan akkor szomszédos, ha ugyanabba a résbe kerülnek.
:::

## 3. feladat

Legyen $n \ge 2$ egész. Hozd zárt alakra az alábbi összeget, és igazold az eredményt kettős leszámlálással!
$$\sum_{k=2}^{n} k(k-1)\binom{n}{k}.$$

**Megoldás.**

**A zárt alak: $n(n-1)\,2^{n-2}$.**

Egy $n$ fős társaságból válasszunk ki egy (tetszőleges létszámú) **bizottságot**, és a bizottság tagjai közül egy **elnököt** és egy tőle különböző **titkárt**. Számoljuk meg kétféleképpen, hányféleképpen tehetjük ezt meg.

- **Előbb a bizottság.** Ha a bizottság $k$ tagú, akkor $\binom{n}{k}$-féleképpen választhatjuk ki, majd az elnököt $k$-féleképpen, a titkárt a többi $k - 1$ tag közül $(k-1)$-féleképpen. Egy elnökhöz és egy tőle különböző titkárhoz legalább két tag kell, így $k \ge 2$ (a $k = 0, 1$ esetek $0$-t adnának, összhangban azzal, hogy $k(k-1) = 0$). Esetszétválasztással a lehetőségek száma
$$\sum_{k=2}^{n} \binom{n}{k}\,k(k-1).$$
- **Előbb a tisztségviselők.** Az elnököt az $n$ ember közül $n$-féleképpen, a titkárt a többi közül $(n-1)$-féleképpen választhatjuk. A maradék $n - 2$ emberről egyenként, egymástól függetlenül eldöntjük, hogy bekerül-e a bizottságba (a tisztségviselők automatikusan tagok): $2^{n-2}$ lehetőség. Összesen
$$n(n-1)\,2^{n-2}.$$

Mindkét számolás ugyanazokat a (bizottság, elnök, titkár) hármasokat számolja meg, minden hármast pontosan egyszer, így
$$\sum_{k=2}^{n} k(k-1)\binom{n}{k} = n(n-1)\,2^{n-2}. \qquad \blacksquare$$

*Ellenőrzés:* $n = 3$-ra $2 \cdot 1 \cdot 3 + 3 \cdot 2 \cdot 1 = 12 = 3 \cdot 2 \cdot 2$.

*Algebrai ellenőrzés:* $k(k-1)\binom{n}{k} = n(n-1)\binom{n-2}{k-2}$ (a faktoriálisok kiírásával), és $\sum_{k=2}^{n}\binom{n-2}{k-2} = 2^{n-2}$.

::: elmelet
**Elméleti háttér — kettős leszámlálás és a „kitüntetett elemek” szorzója.** A kettős leszámlálás lényege: egy alkalmasan választott halmazt kétféle sorrendben építünk fel, és a két eredményt egyenlővé tesszük. A $\binom{n}{k}$ mellett álló szorzók kombinatorikus jelentése: $k$ — egy kitüntetett tag (elnök) a $k$ közül; $k(k-1)$ — két különböző, sorrendben kitüntetett tag (elnök és titkár); $k^2$ — két kitüntetett tag, akik egybe is eshetnek. Fordított sorrendben előbb a kitüntetett tagokat választjuk az egész társaságból, majd a többiekről szabadon döntünk ($2^{\text{maradék}}$). Így kapjuk a $\sum k\binom{n}{k} = n2^{n-1}$, $\sum k(k-1)\binom{n}{k} = n(n-1)2^{n-2}$ és $\sum k^2\binom{n}{k} = n(n+1)2^{n-2}$ azonosságokat. (Ugyanezek a binomiális tétel deriválásával is adódnak: $(1+x)^n$ második deriváltja az $x = 1$ helyen.)
:::

## 4. feladat

Egy varázsló kétféle támadóvarázslatot ismer: tűzgolyót és villámcsapást, valamint háromféle védekezővarázslatot: védőpajzsot, gyógyítást és láthatatlanná válást.

A párbaj szabályai szerint, ha egyszer védekezővarázslatot használ, utána már nem használhat támadóvarázslatot. Bármelyik varázslat többször is szerepelhet. Csak támadó- vagy csak védekezővarázslatokból álló sorozat is megengedett.

Jelölje $a_n$ a megengedett, $n$ varázslatból álló sorozatok számát.

a) Állíts fel lineáris rekurziót az $a_n$ sorozatra, és add meg a szükséges kezdőértékeket!

b) Adj képletet az alábbi lineáris rekurzió $n$-edik tagjára: $b_0 = 0$, $b_1 = 1$, $n > 1$-re $b_n = 2b_{n-1} + 2b_{n-2}$.

**Megoldás.**

**a)** Egy megengedett sorozat szerkezete: néhány ($0, 1, \dots, n$) támadóvarázslat, utána csupa védekezővarázslat — hiszen az első védekezés után már csak védekezés jöhet.

*Első rekurzió (az utolsó varázslat szerint).* Legyen $n \ge 1$.

- Ha az utolsó varázslat **védekező** ($3$ féle), akkor az első $n - 1$ varázslat tetszőleges megengedett sorozat: egy védekezés a végén sosem sérti a szabályt. Ez $3a_{n-1}$ sorozat.
- Ha az utolsó varázslat **támadó**, akkor előtte nem lehetett védekezés (különben a végén álló támadás tilos volna), tehát mind az $n$ varázslat támadó: $2^n$ sorozat.

Így
$$a_n = 3a_{n-1} + 2^n \qquad (n \ge 1), \qquad a_0 = 1.$$
($a_0 = 1$: az üres sorozat. Ha a $0$ hosszú sorozatot nem akarjuk értelmezni: $a_1 = 5$, hiszen mind az $5$ varázslat önmagában megengedett.)

*Homogén lineáris rekurzió.* Írjuk fel az előzőt $n - 1$-re is, és vonjuk ki a kétszeresét:
$$a_n - 3a_{n-1} = 2^n, \qquad 2\,(a_{n-1} - 3a_{n-2}) = 2 \cdot 2^{n-1} = 2^n,$$
ahonnan
$$\boxed{a_n = 5a_{n-1} - 6a_{n-2} \quad (n \ge 2), \qquad a_0 = 1,\ a_1 = 5}$$
(vagy egyenértékűen $a_1 = 5$, $a_2 = 19$, és a rekurzió $n \ge 3$-ra).

*Ellenőrzés:* $a_2 = 5 \cdot 5 - 6 \cdot 1 = 19$; közvetlenül: a $25$ kéttagú sorozatból csak a „védekezés, majd támadás” típusú $3 \cdot 2 = 6$ tilos, $25 - 6 = 19$. ✓

*Zárt alak (nem kérdezték, de jó ellenőrzés).* A karakterisztikus egyenlet $q^2 - 5q + 6 = (q-2)(q-3) = 0$, gyökei $2$ és $3$, így $a_n = \alpha 2^n + \beta 3^n$; $a_0 = 1$, $a_1 = 5$ alapján $\alpha = -2$, $\beta = 3$:
$$a_n = 3^{n+1} - 2^{n+1}.$$
Ez közvetlenül is látszik: ha pontosan $k$ támadás van az elején, $2^k3^{n-k}$ sorozat van, és $\sum_{k=0}^{n}2^k3^{n-k} = \frac{3^{n+1} - 2^{n+1}}{3 - 2}$ (mértani összeg).

**b) $b_n = \dfrac{(1+\sqrt3)^n - (1-\sqrt3)^n}{2\sqrt3}$.**

1. *Karakterisztikus egyenlet:* $q^2 = 2q + 2$, azaz $q^2 - 2q - 2 = 0$, gyökei
$$q_{1,2} = \frac{2 \pm \sqrt{4 + 8}}{2} = 1 \pm \sqrt3.$$
2. *Általános megoldás* (két különböző gyök): $b_n = \alpha(1+\sqrt3)^n + \beta(1-\sqrt3)^n$.
3. *Kezdőértékek:*
   - $n = 0$: $\alpha + \beta = 0$, tehát $\beta = -\alpha$;
   - $n = 1$: $\alpha(1 + \sqrt3) - \alpha(1 - \sqrt3) = 2\sqrt3\,\alpha = 1$, tehát $\alpha = \frac{1}{2\sqrt3}$, $\beta = -\frac{1}{2\sqrt3}$.
4. *Eredmény:*
$$b_n = \frac{1}{2\sqrt3}\Big[(1+\sqrt3)^n - (1-\sqrt3)^n\Big].$$

*Ellenőrzés:* a rekurzióból $b_2 = 2$, $b_3 = 6$, $b_4 = 16$. A képletből $b_2 = \frac{(4 + 2\sqrt3) - (4 - 2\sqrt3)}{2\sqrt3} = 2$, és $b_3 = \frac{(10 + 6\sqrt3) - (10 - 6\sqrt3)}{2\sqrt3} = 6$. ✓

::: elmelet
**Elméleti háttér — lineáris rekurziók.** Az $a_n = c_1a_{n-1} + c_2a_{n-2}$ alakú (állandó együtthatós, homogén, másodrendű) rekurzió megoldásai kétdimenziós vektorteret alkotnak, és egy megoldást az első két tagja egyértelműen meghatároz. A $q^n$ alakú megoldásokat a $q^2 - c_1q - c_2 = 0$ **karakterisztikus egyenlet** gyökei adják; két különböző gyök esetén minden megoldás $\alpha q_1^n + \beta q_2^n$ alakú, $\alpha$ és $\beta$ a kezdőértékekből számolható. **Inhomogén** rekurzió ($a_n = 3a_{n-1} + 2^n$) homogénné alakítható, ha a „zavaró” tagot kiejtjük: az eltolt egyenlet megfelelő többszörösét levonva ($2^n = 2\cdot 2^{n-1}$) a karakterisztikus egyenlethez egy új gyök ($2$) adódik hozzá. **Leszámlálási rekurzió felállításakor** az utolsó (vagy első) lépés szerint választunk szét eseteket, és minden esetben a maradékot egy kisebb, *ugyanilyen típusú* feladatként számoljuk meg.
:::

## 5. feladat

Legyen $n \ge 1$ egész. Bizonyítsd be, hogy minden olyan $4n$ csúcsú egyszerű gráfban, amelyben minden csúcs fokszáma legfeljebb 3, kiválasztható $n$ csúcs úgy, hogy a kiválasztott csúcsok közül semelyik kettő nincs éllel összekötve!

**Megoldás.**

*1. bizonyítás (színezéssel).* A gráf maximális fokszáma $\Delta \le 3$, ezért a mohó színezés szerint $\chi(G) \le \Delta + 1 \le 4$: a csúcsok kiszínezhetők $4$ színnel úgy, hogy szomszédos csúcsok különböző színűek. A négy színosztály a $4n$ csúcsot négy diszjunkt részre bontja, így a skatulyaelv szerint valamelyik osztályban legalább $\frac{4n}{4} = n$ csúcs van. Egy színosztályon belül nem fut él (független halmaz), tehát ennek bármely $n$ csúcsa megfelel. $\blacksquare$

*2. bizonyítás (mohó kiválasztással).* Válasszunk ki egy tetszőleges $v_1$ csúcsot, majd töröljük a gráfból $v_1$-et és **összes szomszédját** — ez legfeljebb $1 + 3 = 4$ csúcs. A maradék gráfból válasszunk ki egy $v_2$ csúcsot, töröljük őt és a (megmaradt) szomszédait, és így tovább. Minden lépésben legfeljebb $4$ csúcsot törlünk, így $n - 1$ lépés után még legalább $4n - 4(n-1) = 4 > 0$ csúcs marad, tehát az $n$-edik lépést is meg tudjuk tenni. A kiválasztott $v_1, \dots, v_n$ csúcsok függetlenek: ha $i < j$, akkor $v_j$ az $i$-edik lépés után is megmaradt, tehát nem szomszédja $v_i$-nek. $\blacksquare$

*Az állítás éles.* $n$ diszjunkt $K_4$ egy $4n$ csúcsú, $3$-reguláris gráf, amelyben minden $K_4$-ből legfeljebb egy csúcs választható, tehát $n + 1$ független csúcs már nincs.

::: elmelet
**Elméleti háttér — független halmazok és kromatikus szám.** Egy jó $k$-színezés színosztályai független halmazok, és együtt lefedik a csúcshalmazt; ezért $\alpha(G) \ge \frac{n}{\chi(G)}$, ahol $\alpha(G)$ a legnagyobb független csúcshalmaz mérete. A mohó színezés $\chi(G) \le \Delta(G) + 1$ korlátjával együtt: $\alpha(G) \ge \frac{n}{\Delta + 1}$. A mohó kiválasztás ugyanezt adja közvetlenül: minden kiválasztott csúcs legfeljebb $\Delta + 1$ csúcsot „fogyaszt el”. (Brooks tétele szerint, ha egy összefüggő gráf nem teljes gráf és nem páratlan kör, akkor $\chi \le \Delta$, így $\alpha \ge \frac{n}{\Delta}$ is igaz — de itt erre nincs szükség.)
:::

## 6. feladat

Hány olyan hatjegyű szám van, amelynek minden számjegye az 1, 2, 3, 4, 5 számjegyek valamelyike, és a számjegyeinek összege 20?

**Megoldás.**

**1506 ilyen szám van.**

Jelölje a számjegyeket $d_1, \dots, d_6 \in \{1, \dots, 5\}$; a feltétel $d_1 + \dots + d_6 = 20$. (Mivel $0$ nem fordul elő, minden ilyen sorozat valódi hatjegyű szám.) Legyen $y_i = d_i - 1 \in \{0, 1, 2, 3, 4\}$, ekkor
$$y_1 + y_2 + \dots + y_6 = 20 - 6 = 14, \qquad 0 \le y_i \le 4.$$

Logikai szita. Az alaphalmaz $S$ az $y_1 + \dots + y_6 = 14$, $y_i \ge 0$ egyenlet megoldásainak halmaza, a „rossz” tulajdonság $A_i$: $y_i \ge 5$.

- $|S| = \binom{14 + 5}{5} = \binom{19}{5} = 11\,628$.
- $|A_i|$: $y_i' = y_i - 5 \ge 0$ helyettesítéssel az összeg $9$, így $|A_i| = \binom{9 + 5}{5} = \binom{14}{5} = 2002$; ilyen $i$ $6$ van.
- $|A_i \cap A_j|$: az összeg $14 - 10 = 4$, $|A_i \cap A_j| = \binom{4 + 5}{5} = \binom{9}{5} = 126$; ilyen pár $\binom62 = 15$ van.
- Három vagy több feltétel nem sérülhet egyszerre, mert $3 \cdot 5 = 15 > 14$.

A szitaformula szerint
$$\binom{19}{5} - 6\binom{14}{5} + 15\binom{9}{5} = 11\,628 - 12\,012 + 1\,890 = 1506.$$

*Ellenőrzés szimmetriával.* A $d_i \mapsto 6 - d_i$ csere bijekció az $\{1, \dots, 5\}$ számjegyű hatjegyű számok között, és a számjegyösszeget $S$-ről $36 - S$-re változtatja; így a $20$ összegűek száma egyenlő a $16$ összegűekével. Ugyanazt kapjuk: $\binom{15}{5} - 6\binom{10}{5} + 15\binom{5}{5} = 3003 - 1512 + 15 = 1506$.

::: elmelet
**Elméleti háttér — korlátos változójú egyenletek a logikai szitával.** Az $x_1 + \dots + x_k = m$, $0 \le x_i \le M$ egyenlet megoldásainak száma
$$\sum_{j \ge 0}(-1)^j\binom{k}{j}\binom{m - j(M+1) + k - 1}{k - 1},$$
ahol az összegzés addig tart, amíg $m - j(M+1) \ge 0$. A $j$-edik tag azokat a megoldásokat számolja, amelyekben $j$ rögzített változó „túlcsordult” ($x_i \ge M + 1$); a túlcsordult változókból $M + 1$-et levonva ismét korlát nélküli ismétléses kombinációt kapunk. A szitaformula helyessége azon múlik, hogy minden megoldást, amely pontosan $t \ge 1$ feltételt sért, $\sum_j (-1)^j\binom{t}{j} = 0$-szor számolunk.
:::

## 7. feladat

Egy sorban felírtunk 10 egész számot: $a_1, a_2, \dots, a_{10}$. Bizonyítsd be, hogy kiválasztható belőlük egy nem üres, egymást követő számokból álló szakasz, vagyis $a_i, a_{i+1}, \dots, a_j$ valamely $1 \le i \le j \le 10$ indexekre, amelyben a számok összege osztható 10-zel!

**Megoldás.**

Tekintsük a **részletösszegeket** (prefixösszegeket):
$$s_0 = 0,\quad s_1 = a_1,\quad s_2 = a_1 + a_2,\quad \dots,\quad s_{10} = a_1 + \dots + a_{10}.$$
Ez $11$ egész szám. A $10$-zel való osztási maradék csak $10$-féle lehet ($0, 1, \dots, 9$), így a skatulyaelv szerint van két index, $0 \le k < j \le 10$, amelyre $s_k$ és $s_j$ ugyanazt a maradékot adja. Ekkor $10 \mid s_j - s_k$, és
$$s_j - s_k = a_{k+1} + a_{k+2} + \dots + a_j.$$
Ez egy nem üres ($k + 1 \le j$), egymást követő számokból álló szakasz összege; $i = k + 1$-gyel kész vagyunk. $\blacksquare$

*Megjegyzés.* A $10$ nem lényeges: bármely $m$ egész szám között van egymást követő számokból álló, nem üres szakasz, amelynek összege osztható $m$-mel. Kevesebb szám nem elég: $m - 1$ darab $1$-es esetén minden szakasz összege $1$ és $m - 1$ közé esik.

::: elmelet
**Elméleti háttér — skatulyaelv részletösszegekre.** Egymást követő tagokból álló szakasz összege két részletösszeg különbsége: $a_{k+1} + \dots + a_j = s_j - s_k$. Ezért a „van-e osztható összegű szakasz” kérdés azzal egyenértékű, hogy van-e két azonos maradékú részletösszeg. A kulcs az $s_0 = 0$ (üres összeg) felvétele: így $m$ számhoz $m + 1$ részletösszeg tartozik, ami már több, mint a maradékok száma. Ha valamelyik $s_j$ maga osztható $m$-mel, az az $s_0$-val alkotott párnak felel meg (az $a_1, \dots, a_j$ szakasz).
:::

# Kombinatorika 1 – 1. javító ZH (2026) – megoldások

### Kombinatorika 1 normál · 2026.

## 1. feladat

Az 1, 2, 3, 4, 5, 6 számokból nyolctagú nemcsökkenő sorozatokat készítünk; egy szám többször is szerepelhet. Hány ilyen sorozat van, ha

a) pontosan három különböző szám szerepel benne;

b) mind a hat szám szerepel benne?

A nemcsökkenő feltétel azt jelenti, hogy minden tag legalább akkora, mint az előző.

**Megoldás.**

Egy nyolctagú nemcsökkenő sorozatban a tagok nagyság szerint rendezettek: $1 \le x_1 \le x_2 \le \dots \le x_8 \le 6$.
Egy ilyen sorozatot egyértelműen meghatároz az, hogy az egyes számjegyeket hányszor használjuk fel. Ha az $i \in \{1, 2, \dots, 6\}$ szám előfordulási száma $k_i \ge 0$, akkor:
$$k_1 + k_2 + k_3 + k_4 + k_5 + k_6 = 8.$$

**a)** Pontosan három különböző szám szerepel a sorozatban:
1. Válasszuk ki a 6 lehetséges szám közül azt a 3 számot, amelyik szerepel a sorozatban: erre $\binom{6}{3}$-féle lehetőség van.
2. A kiválasztott 3 szám előfordulási száma legyen $y_1, y_2, y_3$. Mivel pontosan ezek a számok szerepelnek, mindegyikük előfordulási száma legalább 1:
   $$y_1 + y_2 + y_3 = 8, \qquad y_i \ge 1 \text{ egész}.$$
   A pozitív egész megoldások száma (8 elem közé 2 elválasztófal elhelyezése a lehetséges 7 helyre):
   $$\binom{8-1}{3-1} = \binom{7}{2} = \frac{7 \cdot 6}{2} = 21.$$
3. Mivel a számok sorrendje a nemcsökkenő feltétel miatt kötött, az előfordulási számok egyértelműen meghatározzák a sorozatot.

Ezért a lehetséges sorozatok száma:
$$\binom{6}{3} \cdot \binom{7}{2} = 20 \cdot 21 = \mathbf{420}.$$

**b)** Mind a hat szám szerepel a sorozatban:
Ekkor mind a 6 szám előfordulási száma legalább 1:
$$k_1 + k_2 + k_3 + k_4 + k_5 + k_6 = 8, \qquad k_i \ge 1 \text{ egész}.$$
A pozitív egész megoldások száma (8 elem közé 5 elválasztófal a 7 lehetséges helyre):
$$\binom{8-1}{6-1} = \binom{7}{5} = \binom{7}{2} = \mathbf{21}.$$

::: elmelet
**Elméleti háttér — ismétléses kombináció / gombócos módszer.** Egy $k$-tagú nemcsökkenő sorozatot $1 \le x_1 \le \dots \le x_k \le m$ egyértelműen az határoz meg, hogy az egyes értékek hányszor fordulnak elő. Az $x_1 + \dots + x_m = k$ egyenlet $x_i \ge 1$ pozitív egész megoldásainak száma $\binom{k-1}{m-1}$ (a $k$ gombóc közötti $k-1$ résbe $m-1$ elválasztó pálcika választása).
:::

---

## 2. feladat

Nyolc különböző személy, köztük Anna, Béla, Csilla és Dénes, egy kerekasztal köré ül. Két ültetést azonosnak tekintünk, ha az egyik az asztal körüli elforgatással a másikba vihető; a tükörképeket nem azonosítjuk. Hány különböző ültetés lehetséges, ha

a) Anna és Béla egymás mellett ül;

b) Anna és Béla egymás mellett ül, de Csilla és Dénes nem ül egymás mellett?

**Megoldás.**

Összesen 8 személy ül a kerekasztal körül. Elforgatás erejéig $n$ különböző személyt $(n-1)!$-féleképpen ültethetünk le.

**a)** Anna és Béla egymás mellett ül:
- Fogjuk össze Annát és Bélát egyetlen blokkba: $\{A, B\}$.
- Ezzel a blokkal és a többi 6 személlyel együtt összesen $1 + 6 = 7$ egységet kell leültetnünk a kerekasztal köré.
- 7 egység leültetése az asztal körüli forgatások erejéig $(7-1)! = 6! = 720$-féleképpen lehetséges.
- A blokkon belül Anna és Béla kétféle sorrendben ülhet egymás mellett ($AB$ vagy $BA$).
Ezért a keresett ültetések száma:
$$2 \cdot 6! = 2 \cdot 720 = \mathbf{1440}.$$

**b)** Anna és Béla egymás mellett ül, de Csilla és Dénes nem:
Alkalmazzuk a komplementer módszert: az a) részben kiszámított összes olyan ültetésből, ahol $A$ és $B$ egymás mellett ül (1440), vonjuk ki azokat, ahol $A$ és $B$ **is**, valamint $C$ és $D$ **is** egymás mellett ül!
- Tekintsük az $\{A, B\}$ és a $\{C, D\}$ blokkokat, valamint a maradék 4 független személyt.
- Összesen $1 + 1 + 4 = 6$ egység ül a kerekasztal körül: ezek $(6-1)! = 5! = 120$-féleképpen rendezhetők el.
- Az $\{A, B\}$ blokkon belüli sorrend 2-féle, a $\{C, D\}$ blokkon belüli sorrend szintén 2-féle lehet.
- Azon ültetések száma tehát, ahol mindkét pár egymás mellett ül:
  $$2 \cdot 2 \cdot 5! = 4 \cdot 120 = 480.$$

Ezért a feltételnek megfelelő ültetések száma:
$$1440 - 480 = \mathbf{960}.$$

::: elmelet
**Elméleti háttér — blokk-képzés és körsorrend.** Ha bizonyos elemeknek egymás mellett kell ülniük, összevonjuk őket egy blokká (megszorozva a blokkon belüli sorrendek számával), majd a kapott $k$ egységet $(k-1)!$-féleképpen ültetjük kerekasztal köré (mert csak elforgatással azonosítunk, tükörképpel nem). Tiltó feltételnél (*de C és D nem*) komplementert veszünk.
:::

---

## 3. feladat

Legyen $n \ge 1$ egész. Adj zárt alakot az alábbi összegre, és igazold az eredményt kettős leszámlálással!
$$\sum_{k=0}^{n} k \binom{n}{k}^2.$$

**Megoldás.**

**Zárt alak meghatározása:**
Használjuk fel a $k \binom{n}{k} = n \binom{n-1}{k-1}$ összefüggést és a binomiális együtthatók szimmetriáját $\binom{n}{k} = \binom{n}{n-k}$:
$$\sum_{k=0}^{n} k \binom{n}{k}^2 = \sum_{k=1}^{n} k \binom{n}{k} \binom{n}{n-k} = \sum_{k=1}^{n} n \binom{n-1}{k-1} \binom{n}{n-k} = n \sum_{k=1}^{n} \binom{n-1}{k-1} \binom{n}{n-k}.$$
A belső összeg a Vandermonde-azonosság alapján egy $(n-1) + n = 2n-1$ elemű halmazból választ ki $(k-1) + (n-k) = n-1$ elemet, így értéke $\binom{2n-1}{n-1}$.
Tehát a zárt alak:
$$n \binom{2n-1}{n-1}.$$

**Bizonyítás kettős leszámlálással:**
Tegyük fel, hogy egy intézményben $n$ nő és $n$ férfi dolgozik (összesen $2n$ személy).
Szeretnénk megalakítani egy **$n$ tagú bizottságot**, amelynek **elnöke egy nő**.
Számoljuk meg ezen bizottságok lehetséges összeállításait kétféle módon!

- **1. számolási mód (a nők száma szerint bontva):**
  Tegyük fel, hogy a kiválasztott bizottságban pontosan $k$ nő van ($1 \le k \le n$).
  Ekkor a bizottság többi tagja férfi, azaz pontosan $n - k$ férfit kell választani az $n$ férfi közül:
  - A $k$ nő kiválasztása az $n$ nő közül: $\binom{n}{k}$-féleképpen történhet.
  - A bizottság női elnökének kijelölése a beválasztott $k$ nő közül: $k$-féleképpen lehetséges.
  - A maradék $n - k$ férfi kiválasztása az $n$ férfi közül: $\binom{n}{n-k} = \binom{n}{k}$-féleképpen történhet.
  Egy adott $k$ esetén a lehetőségek száma $k \binom{n}{k} \binom{n}{k} = k \binom{n}{k}^2$.
  Összegezve az összes lehetséges $k \in \{0, 1, \dots, n\}$ értékre (a $k=0$ tag értéke 0):
  $$\sum_{k=0}^{n} k \binom{n}{k}^2.$$

- **2. számolási mód (először az elnököt választva):**
  - Először válasszuk ki a bizottság női elnökét az $n$ nő közül: erre $n$ lehetőség van.
  - Ezután a bizottság maradék $n - 1$ tagját kell kiválasztanunk a fennmaradó összes személy közül.
  A fennmaradó személyek száma: $(n - 1)$ nő és $n$ férfi, összesen $(n - 1) + n = 2n - 1$ személy.
  Ezek közül $n - 1$ további tagot választunk tetszőlegesen: erre $\binom{2n-1}{n-1}$ lehetőség van.
  Összesen így:
  $$n \binom{2n-1}{n-1}$$
  lehetőség adódik.

Mivel mindkét gondolatmenet ugyanazt a halmazt (az $n$ tagú, női elnökkel rendelkező bizottságokat) számlálja meg, a két kifejezés szükségképpen egyenlő:
$$\sum_{k=0}^{n} k \binom{n}{k}^2 = \mathbf{n \binom{2n-1}{n-1}}. \ \blacksquare$$

::: elmelet
**Elméleti háttér — kettős leszámlálás $(S, a)$ párokkal.** A $\sum_{k=0}^n k \binom{n}{k}^2$ összegben az egyik $\binom{n}{k}$-t $\binom{n}{n-k}$-ra írva át látjuk, hogy $n$ tagú részhalmazt választunk egy $n + n = 2n$ elemű $A \cup B$ halmazból, amelynek egy $a \in S \cap A$ eleme ki van tüntetve. A másik oldal azonosítja ugyanezt fordított sorrendben: először a kitüntetett $a \in A$ elemet választjuk ki ($n$ mód), majd a maradék $n-1$ elemet a maradék $2n-1$ elemből.
:::

---

## 4. feladat

a) Egy $1 \times n$ méretű táblát $1 \times 1$-es és $1 \times 2$-es lapokkal fedünk le, átfedés és hézag nélkül. Minden $1 \times 1$-es lap kétféle, minden $1 \times 2$-es lap háromféle színű lehet. A táblát balról jobbra irányítottnak tekintjük, és két lefedés különböző, ha valamely lap helye, mérete vagy színe eltér. Jelölje $a_n$ a lefedések számát, az üres tábla lefedését pedig egy lehetőségnek tekintsük. Állíts fel homogén lineáris rekurziót az $a_n$ sorozatra, és add meg a szükséges kezdőértékeket!

b) Adj zárt képletet a $b_0 = 0, b_1 = 1, b_n = 3b_{n-1} + b_{n-2}$ ($n \ge 2$) homogén lineáris rekurzióval megadott sorozat $n$-edik tagjára!

**Megoldás.**

**a)** Tekintsük az $1 \times n$ tábla legutolsó (jobb szélső) lapját ($n \ge 2$):
1. Ha a jobb szélső lap egy $1 \times 1$-es lap:
   - A lap mérete 1, így a maradék $1 \times (n-1)$-es táblát kell lefedni, amelyre $a_{n-1}$ lehetőség van.
   - Az utolsó $1 \times 1$-es lap 2 különböző színű lehet.
   - Ez $2 a_{n-1}$ lehetőséget ad.
2. Ha a jobb szélső lap egy $1 \times 2$-es lap:
   - A lap mérete 2, így a maradék $1 \times (n-2)$-es táblát kell lefedni, amelyre $a_{n-2}$ lehetőség van.
   - Az utolsó $1 \times 2$-es lap 3 különböző színű lehet.
   - Ez $3 a_{n-2}$ lehetőséget ad.

Mivel a két eset kölcsönösen kizárja egymást és minden esetet lefed, a rekurzió:
$$a_n = 2a_{n-1} + 3a_{n-2} \qquad (n \ge 2).$$

A kezdőértékek:
- $a_0 = \mathbf{1}$ (az üres tábla lefedése a megfogalmazás szerint 1 lehetőség).
- $a_1 = \mathbf{2}$ (egy darab $1 \times 1$-es lap 2 színben).

*(Megjegyzés: a rekurzióból $a_2 = 2 a_1 + 3 a_0 = 2 \cdot 2 + 3 \cdot 1 = 7$, ami megegyezik a két darab $1 \times 1$-es lap ($2 \times 2 = 4$) és egy darab $1 \times 2$-es lap (3) együttesével).*

**b)** A rekurzió: $b_n - 3b_{n-1} - b_{n-2} = 0$ ($n \ge 2$), kezdőértékekkel: $b_0 = 0, b_1 = 1$.
A karakterisztikus egyenlet:
$$x^2 - 3x - 1 = 0.$$
A másodfokú egyenlet gyökei a megoldóképlettel:
$$x_{1,2} = \frac{3 \pm \sqrt{(-3)^2 - 4 \cdot 1 \cdot (-1)}}{2} = \frac{3 \pm \sqrt{13}}{2}.$$
Mivel a két gyök különböző, az általános megoldás alakja:
$$b_n = c_1 \left(\frac{3 + \sqrt{13}}{2}\right)^n + c_2 \left(\frac{3 - \sqrt{13}}{2}\right)^n.$$

Határozzuk meg a konstansokat a kezdőértékekből:
- $n = 0$:
  $$b_0 = c_1 + c_2 = 0 \implies c_2 = -c_1.$$
- $n = 1$:
  $$b_1 = c_1 \left(\frac{3 + \sqrt{13}}{2}\right) - c_1 \left(\frac{3 - \sqrt{13}}{2}\right) = c_1 \cdot \sqrt{13} = 1 \implies c_1 = \frac{1}{\sqrt{13}}, \quad c_2 = -\frac{1}{\sqrt{13}}.$$

A zárt képlet tehát:
$$b_n = \mathbf{\frac{1}{\sqrt{13}} \left[ \left(\frac{3 + \sqrt{13}}{2}\right)^n - \left(\frac{3 - \sqrt{13}}{2}\right)^n \right]}.$$

::: elmelet
**Elméleti háttér — homogén lineáris rekurziók és a karakterisztikus egyenlet.** Lefedéses feladatokban az első (vagy utolsó) csempe mérete és színei adják az előző kisebb táblákra visszavezetett rekurziót. Az $a_n = c_1 a_{n-1} + c_2 a_{n-2}$ másodrendű lineáris rekurzió karakterisztikus egyenlete $x^2 - c_1 x - c_2 = 0$; két különböző gyök ($x_1 \ne x_2$) esetén az általános megoldás $c_1 x_1^n + c_2 x_2^n$, ahol $c_1, c_2$-t a kezdőértékek egyértelműen meghatározzák.
:::

---

## 5. feladat

Legyen $n \ge 1$ egész. Bizonyítsd be, hogy minden olyan véges egyszerű gráfban, amelynek legalább $5n$ éle van, és minden csúcsának fokszáma legfeljebb 3, kiválasztható $n$ él úgy, hogy semelyik kettőnek nincs közös végpontja!

**Megoldás.**

Olyan élek halmazát, amelyek közül semelyik kettőnek nincs közös végpontja, **független élhalmaznak** vagy **párosításnak** (matching) nevezzük. Azt kell bizonyítanunk, hogy $G$-ben létezik legalább $n$ méretű párosítás.

Válasszunk ki egy **maximális párosítást** $M$-et $G$-ben (azaz olyan párosítást, amely nem bővíthető további éllel). Jelölje $k = |M|$ az $M$-beli élek számát.
A párosításban szereplő csúcsok halmaza $V(M)$, amelynek elemszáma $|V(M)| = 2k$.

Mivel $M$ maximális párosítás, a gráf **minden egyes $e \in E(G)$ élének legalább az egyik végpontja $V(M)$-be esik**.
(Ha ugyanis létezne olyan él, amelynek egyik végpontja sincs benne $V(M)$-ben, akkor ez az él hozzávehető lenne $M$-hez, független élhalmazt alkotva, ami ellentmondana $M$ maximalitásának).

Számoljuk meg, hogy az $M$-beli élek csúcsaira legfeljebb hány él illeszkedhet a teljes gráfban:
Tekintsünk egy tetszőleges $e = \{u, v\} \in M$ párosításbeli élt:
- Az $u$ csúcs foka legfeljebb 3, így az $e$ élen kívül legfeljebb $3 - 1 = 2$ egyéb él illeszkedik $u$-ra.
- A $v$ csúcs foka legfeljebb 3, így az $e$ élen kívül legfeljebb $3 - 1 = 2$ egyéb él illeszkedik $v$-re.
- Maga az $e = \{u, v\}$ él mindkét csúcsra illeszkedik, de a gráfban ez egyetlen él.
Ezért az $\{u, v\}$ csúcspárra illeszkedő élek száma a gráfban legfeljebb:
$$1 + (d(u) - 1) + (d(v) - 1) \le 1 + 2 + 2 = 5.$$

Mivel a gráf minden éle illeszkedik legalább egy $e \in M$ él végpontjára, a gráf összes éleinek száma legfeljebb az egyes párosításbeli élekhez tartozó csúcspárokra illeszkedő élek összege:
$$|E(G)| \le \sum_{e \in M} 5 = 5 \cdot |M| = 5k.$$

A feladat feltétele szerint a gráfban legalább $5n$ él van:
$$5k \ge |E(G)| \ge 5n \implies k \ge n.$$
Tehát a maximális párosítás éleinek száma legalább $n$.
Ennek a párosításnak bármely $n$ elemű részhalmaza pontosan $n$ olyan élt ad, amelyek közül semelyik kettőnek sincs közös végpontja. $\blacksquare$

*(Alternatív bizonyítás mohó élválasztással: válasszunk ki egy tetszőleges $uv$ élt, majd töröljük az $u$ és $v$ csúcsokat az összes rájuk illeszkedő éllel együtt. Ezzel legfeljebb $d(u) + d(v) - 1 \le 3 + 3 - 1 = 5$ élt törlünk, hiszen az $uv$ élt a két fokszámban kétszer számoltuk. A maradó gráfban is minden fokszám $\le 3$. Ha $t < n$ élt már kiválasztottunk, legfeljebb $5t$ élt töröltünk, így még legalább $5n - 5t = 5(n - t) > 0$ él maradt, tehát az eljárás $n$ lépésig folytatható.)*

::: elmelet
**Elméleti háttér — maximális párosítás és mohó csúcstörlés.** Egyszerű gráfban egy $\{u, v\}$ él mindkét végpontjának fokszáma legfeljebb $\Delta$, így az $\{u, v\}$-vel incidens élek száma legfeljebb $2\Delta - 1$ (mivel magát $\{u,v\}$-t nem számoljuk kétszer). Ezért minden $\Delta$-reguláris (vagy $\Delta(G) \le \Delta$) gráfnak van legalább $\lceil |E(G)| / (2\Delta - 1) \rceil$ méretű független élhalmaza (párosítása).
:::

---

## 6. feladat

Nyolc különböző hallgatót négy számozott szemináriumi csoportba osztunk be. Minden hallgató pontosan egy csoportba kerül, egyik csoport sem maradhat üresen, és két kijelölt hallgató, Anna és Béla, nem kerülhet ugyanabba a csoportba. Hány különböző beosztás lehetséges? Egy csoporton belül a hallgatók sorrendje nem számít.

**Megoldás.**

Nyolc különböző elemet osztunk be 4 számozott csoportba úgy, hogy egyik csoport sem üres. Ez megegyezik a 8 elemű halmazból a 4 elemű halmazba képező **szürjektív függvények** számával, amely $4! \cdot S(8, 4)$, ahol $S(n, k)$ a másodfajú Stirling-szám.

Alkalmazzuk a komplementer módszert: az összes lehetséges (egyik csoportot sem üresen hagyó) beosztás számából vonjuk ki azokat, ahol Anna és Béla **ugyanabba a csoportba** kerül!

**1. Összes megengedett beosztás Anna és Béla feltétele nélkül:**
A logikai szita-formulával a szürjektív leképezések száma 8 elemből 4 számozott csoportba:
$$\sum_{j=0}^{4} (-1)^j \binom{4}{j} (4 - j)^8 = \binom{4}{0} 4^8 - \binom{4}{1} 3^8 + \binom{4}{2} 2^8 - \binom{4}{3} 1^8$$
$$= 1 \cdot 65536 - 4 \cdot 6561 + 6 \cdot 256 - 4 \cdot 1$$
$$= 65536 - 26244 + 1536 - 4 = 40824.$$

**2. Azon beosztások száma, ahol Anna és Béla ugyanabba a csoportba kerül:**
Tekintsük Annát és Bélát egyetlen összevont hallgatónak. Ekkor $8 - 1 = 7$ különböző entitást kell beosztanunk a 4 számozott csoportba úgy, hogy egyik se legyen üres:
$$\sum_{j=0}^{4} (-1)^j \binom{4}{j} (4 - j)^7 = \binom{4}{0} 4^7 - \binom{4}{1} 3^7 + \binom{4}{2} 2^7 - \binom{4}{3} 1^7$$
$$= 1 \cdot 16384 - 4 \cdot 2187 + 6 \cdot 128 - 4 \cdot 1$$
$$= 16384 - 8748 + 768 - 4 = 8400.$$

**3. A keresett beosztások száma:**
$$40824 - 8400 = \mathbf{32\,424}.$$

*(Alternatív megoldás Anna és Béla rögzítésével, Stirling-számok nélkül: először Annának választunk csoportot $4$-féleképpen, majd Bélának a maradék $3$ egyikét — ez $4 \cdot 3 = 12$ lehetőség. Anna és Béla csoportja már nem üres; a maradék $6$ hallgatóra a másik két előírt csoport ürességét tiltjuk szitával: $4^6 - 2 \cdot 3^6 + 2^6 = 4096 - 1458 + 64 = 2702$. Összesen $12 \cdot 2702 = \mathbf{32\,424}$.)*

::: elmelet
**Elméleti háttér — szürjekciók száma és logikai szita.** $n$ megkülönböztethető elem beosztása $k$ számozott, nemüres csoportba a szürjekciók száma: $\sum_{j=0}^k (-1)^j \binom{k}{j} (k-j)^n$. Érdemes figyelni, hogy először a különleges feltételű elemek (Anna és Béla) elhelyezésével itt már csak *két* halmaz ürességét kellett szitálni.
:::

---

## 7. feladat

a) Egy három sorból és hét oszlopból álló táblázat minden mezőjét pirosra vagy kékre színezzük. Bizonyítsd be, hogy kiválasztható két különböző sor és két különböző oszlop úgy, hogy a négy metszésükben álló mező mind azonos színű legyen! A kiválasztott soroknak és oszlopoknak nem kell szomszédosnak lenniük.

b) Mutasd meg egy megfelelő színezéssel, hogy hat oszlop esetén az állítás már nem feltétlenül igaz!

**Megoldás.**

**a)** Tekintsük a $3 \times 7$-es táblázat oszlopait.
Minden oszlopban 3 mező van, és mindegyik piros (P) vagy kék (K) színű.
A skatulyaelv miatt minden oszlopban van legalább két azonos színű mező (hiszen 3 mező és 2 szín van).
Rögzítsünk minden oszlopban egy azonos színű mezőpárt (ha mindhárom mező azonos színű, válasszunk tetszőlegesen kettőt közülük).

Egy ilyen azonos színű mezőpár:
- A sorindexek tekintetében a 3 sor közül $\binom{3}{2} = 3$-féle sorpárban helyezkedhet el: $\{1, 2\}$, $\{1, 3\}$ vagy $\{2, 3\}$.
- A közös szín 2-féle lehet: piros vagy kék.
Ezért összesen legfeljebb
$$\binom{3}{2} \cdot 2 = 3 \cdot 2 = 6$$
különböző (sorpár, szín) típusú konfiguráció létezik.

A táblázatban azonban **7 oszlop** van.
Mivel $7 > 6$, a skatulyaelv alapján létezik legalább két olyan oszlop, amelyben az azonos színű pár **ugyanabban a sorpárban és ugyanolyan színű**.
Ez a két oszlop és a kiválasztott sorpár pontosan egy olyan $2 \times 2$-es részhálót (téglalapot) határoz meg, amelynek mind a 4 mezője azonos színű. $\blacksquare$

**b)** 6 oszlop esetén az állítás nem feltétlenül igaz: készíthető olyan $3 \times 6$-os színezés, amely nem tartalmaz monokromatikus téglalapot.
Használjuk fel, hogy 6 oszlop van, és a 6 lehetséges (sorpár, szín) konfiguráció mindegyikét pontosan egy-egy oszlopban valósítjuk meg!

Tekintsük az alábbi $3 \times 6$-os táblázatot:

$$\begin{pmatrix}
P & P & K & K & K & P \\
P & K & P & K & P & K \\
K & P & P & P & K & K
\end{pmatrix}$$

Ellenőrizzük mind a 3 lehetséges sorpárt:
- **1. és 2. sor:**
  - Mindkettő piros ($P, P$): kizárólag az 1. oszlopban fordul elő (1 oszlop).
  - Mindkettő kék ($K, K$): kizárólag a 4. oszlopban fordul elő (1 oszlop).
- **1. és 3. sor:**
  - Mindkettő piros ($P, P$): kizárólag a 2. oszlopban fordul elő (1 oszlop).
  - Mindkettő kék ($K, K$): kizárólag az 5. oszlopban fordul elő (1 oszlop).
- **2. és 3. sor:**
  - Mindkettő piros ($P, P$): kizárólag a 3. oszlopban fordul elő (1 oszlop).
  - Mindkettő kék ($K, K$): kizárólag a 6. oszlopban fordul elő (1 oszlop).

Mivel semelyik sorpárban sincs két olyan oszlop, ahol a mezők színe azonos (akár mindkettő piros, akár mindkettő kék) lenne, a táblázatban **egyetlen olyan $2 \times 2$-es részháló sincs, amelynek mind a 4 mezője azonos színű**.
Ez a színezés igazolja, hogy 6 oszlopra az állítás nem feltétlenül igaz. $\blacksquare$

::: elmelet
**Elméleti háttér — Zarankiewicz-probléma és skatulyaelv kettős alkalmazása.** Egy $3 \times c$-es kétféle színnel színezett rácsban egyszínű $2 \times 2$-es részháló (kék vagy piros $K_{2,2}$ a kétszínű teljes páros gráfban) elkerülhetetlenségét az oszloponként kötelező azonos színű párok (belső skatulyaelv: $3 > 2$) és az összes lehetséges $(\text{sorpár}, \text{szín})$ típus száma ($\binom{3}{2} \cdot 2 = 6$) közötti skatulyaelv dönti el. Ha $c = 6$, minden konfigurációt pontosan egyszer megvalósítva éles ellenpéldát kapunk.
:::
