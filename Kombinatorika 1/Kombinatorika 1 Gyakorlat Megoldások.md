<!-- Generated file, do not edit! Source: Kombinatorika 1/Gyakorlat/Megoldások/, regenerate with: make concat -->

# Kombinatorika 1 – 1. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Összeadási és szorzási szabály:**
  - *Összeadási szabály (esetszétválasztás):* Ha egy $S$ véges halmazt páronként diszjunkt $S_1, S_2, \dots, S_k$ részekre bontunk ($S = S_1 \sqcup \dots \sqcup S_k$), akkor $|S| = \sum_{i=1}^k |S_i|$.
  - *Szorzási szabály (független választás):* Ha egy objektumot $k$ egymást követő lépésben állítunk elő úgy, hogy az $i$-edik lépésben a korábbi döntésektől függetlenül mindig $n_i$ lehetőség közül választhatunk (a lehetőségek *halmaza* függhet az előzményektől, de a *száma* nem), akkor az előállítható különböző objektumok száma $n_1 \cdot n_2 \cdots n_k$.
- **Bijekció-elv és tehénszabály:**
  - *Bijekció-elv:* Ha két véges halmaz között létezik kölcsönösen egyértelmű megfeleltetés (bijekció), akkor elemszámuk egyenlő.
  - *Tehénszabály (ekvivalenciaosztályok):* Ha egy véges halmaz minden elemét pontosan $d$-szer számoltuk meg (azaz egy $N$ elemű halmazt egyforma, $d$ méretű osztályokra bontottunk), akkor a különböző elemek száma $\frac{N}{d}$.
- **Alapvető leszámlálások ($n$ különböző elemből $k$-t választunk):**
  - *Permutáció (összes sorrend):* $n!$ ($0! = 1$).
  - *Ismétlés nélküli variáció (sorrend számít, nincs ismétlés):* $\frac{n!}{(n-k)!} = n(n-1)\cdots(n-k+1)$.
  - *Ismétléses variáció (sorrend számít, van ismétlés):* $n^k$.
  - *Ismétléses permutáció ($n$ elem között $k_1, k_2, \dots, k_r$ darab egyforma van, $\sum k_i = n$):* $\frac{n!}{k_1!\,k_2!\cdots k_r!}$.
  - *Kombináció (sorrend nem számít, nincs ismétlés):* $\binom{n}{k} = \frac{n!}{k!\,(n-k)!}$ ($0 \le k \le n$; ha $k > n$ vagy $k < 0$, akkor $0$).
  - *Ismétléses kombináció (sorrend nem számít, van ismétlés; az $x_1 + \dots + x_n = k$, $x_i \ge 0$ egyenlet egész megoldásai):* $\binom{n + k - 1}{k} = \binom{n + k - 1}{n - 1}$.

---

## 1. feladat

Hány átlója van egy konvex 100-szögnek?

**Megoldás.**

**Egy konvex 100-szögnek $4850$ átlója van.**

**1. módszer (csúcsonkénti számolás és a tehénszabály):**
Tekintsünk általánosan egy konvex $n$-szöget ($n \ge 3$). Az átlók olyan szakaszok, amelyek két *nem szomszédos* csúcsot kötnek össze.
1. Rögzítsünk egy tetszőleges csúcsot! Ebből a csúcsból a sokszög többi $n - 1$ csúcsába húzhatnánk szakaszt, azonban:
   - önmagához nem húzunk átlót ($1$ csúcs kiesik),
   - a két közvetlen szomszédjához húzott szakasz a sokszög **oldala**, nem átlója ($2$ csúcs kiesik).
   Így minden egyes csúcsból pontosan $n - 3$ darab átló indul ki.
2. Mivel a sokszögnek $n$ csúcsa van, ha mindegyiknél megszámoljuk a belőle induló átlókat, összesen $n(n - 3)$ átlóvéget számolunk össze.
3. Minden egyes átlónak pontosan **2 végpontja** van, ezért ebben a szorzatban minden átlót kétszer számoltunk meg (egyszer az egyik, egyszer a másik végpontjánál). A tehénszabály értelmében osztanunk kell $2$-vel:
   $$d_n = \frac{n(n - 3)}{2}.$$
4. Behelyettesítve $n = 100$-at:
   $$d_{100} = \frac{100 \cdot (100 - 3)}{2} = \frac{100 \cdot 97}{2} = 50 \cdot 97 = \mathbf{4850}.$$

**2. módszer („dobjuk ki a rosszat” — az összes csúcspár alapján):**
A $100$ csúcsból bármely kettőt összekötve összesen $\binom{100}{2}$ szakaszt kapunk. Ezek közül pontosan a sokszög $100$ oldala nem átló, minden más szakasz átló (konvex sokszögnél mindegyik a sokszög belsejében halad):
$$d_{100} = \binom{100}{2} - 100 = \frac{100 \cdot 99}{2} - 100 = 4950 - 100 = \mathbf{4850}.$$
*(Kis értékek ellenőrzése: $n = 3$ háromszögre $\frac{3 \cdot 0}{2} = 0$; $n = 4$ négyszögre $\frac{4 \cdot 1}{2} = 2$; $n = 5$ ötszögre $\frac{5 \cdot 2}{2} = 5$. ✓)*

::: elmelet
**Elméleti háttér — tehénszabály és komplementer számolás.**
1. *Tehénszabály:* Ha egy halmaz elemeit úgy számoljuk meg, hogy közben minden objektumot pontosan ugyanannyiszor (itt $2$-szer) veszünk figyelembe, akkor a valódi elemszámot a többszörözési tényezővel való osztással kapjuk meg. (A módszer csak akkor működik, ha a többszörözés mértéke *minden* objektumra azonos!)
2. *Komplementer számolás:* Az $\binom{n}{2} - n = \frac{n(n-1)}{2} - n = \frac{n(n-3)}{2}$ levezetés az objektumok egy nagyobb, könnyen számolható halmazából ($\binom{n}{2}$ csúcspár) vonja ki a „rossz” eseteket ($n$ oldal). A képlet gráfnyelven a $K_n$ teljes gráf éleinek és a $C_n$ kör éleinek különbsége.
:::

---

## 2. feladat

Egy futóversenyen 20 versenyző indult; egyikük sem adta fel, és holtverseny sem alakult ki. **a)** Hányféleképpen alakulhatott a végeredmény? **b)** Hányféleképpen alakulhatott az első három hely sorsa? **c)** A megyei hírlap közli az első három helyezett nevét ábécésorrendben. Ez hányféle lehet?

**Megoldás.**

Mivel egyikük sem adta fel és holtverseny sincs, a végeredmény a $20$ különböző versenyző egy szigorú sorrendje.

### (a) A teljes végeredmény: $20!$

A $20$ helyezést sorban töltjük fel:
- Az 1. helyre $20$ különböző futó közül bárki beérhet.
- A 2. helyre a maradék $19$ futó közül kerül valaki.
- $\dots$
- A 20. helyre az utolsó $1$ futó marad.

A szorzási szabály szerint az összes lehetséges befutási sorrend (ismétlés nélküli permutáció):
$$20 \cdot 19 \cdot 18 \cdots 2 \cdot 1 = \mathbf{20!} \approx 2{,}4329 \cdot 10^{18}.$$

### (b) Az első három hely sorsa: $6840$

Itt csak az 1., 2. és 3. helyezett számít, **a sorrendjük is fontos** (nem mindegy, ki az arany-, ezüst- vagy bronzérmes):
- Az 1. helyre $20$,
- a 2. helyre $19$,
- a 3. helyre $18$ futó kerülhet.

A szorzási szabály (vagy az ismétlés nélküli variáció képlete) alapján:
$$20 \cdot 19 \cdot 18 = \frac{20!}{(20 - 3)!} = \mathbf{6840}.$$

### (c) Az első három helyezett neve ábécésorrendben: $1140$

Ha az újság a dobogósok nevét **ábécésorrendben** közli, akkor az újságban megjelenő lista kizárólag attól függ, **melyik 3 versenyző** végzett az első három helyen — azt ugyanis az ő belső sorrendjük (ki volt az 1., 2., 3.) már egyáltalán nem befolyásolja, mert az ábécésorrend rögzített.

Kétféleképpen jutunk az eredményhez:
- *Tehénszabállyal a b) részből:* A dobogósok $3$-elemű halmazának minden lehetséges összetételét pontosan $3! = 6$-féleképpen tudják egymás között kiosztani az 1., 2., 3. helyet, és mind a $6$ sorrend pontosan ugyanahhoz a hírlapbeli listához vezet. Így:
  $$\frac{6840}{3!} = \frac{6840}{6} = \mathbf{1140}.$$
- *Közvetlenül kombinációval:* A $20$ versenyző közül egy $3$ elemű részhalmazt választunk ki:
  $$\binom{20}{3} = \frac{20 \cdot 19 \cdot 18}{3 \cdot 2 \cdot 1} = 20 \cdot 19 \cdot 3 = \mathbf{1140}.$$

::: elmelet
**Elméleti háttér — permutáció, variáció, kombináció.**
Ha egy $n$ elemű halmazból $k$ darab *különböző* elemet választunk ($0 \le k \le n$):
- **Ismétlés nélküli variáció** (a sorrend számít): $V_n^k = \frac{n!}{(n - k)!} = n(n - 1)\cdots(n - k + 1)$, mert az $i$-edik pozícióra mindig $n - i + 1$ szabad elem marad. Speciálisan $k = n$-re kapjuk az $n$ elem **permutációinak** számát: $P_n = n!$.
- **Kombináció** (a sorrend nem számít): Minden $k$ elemű részhalmaz elemei pontosan $k!$-féle sorrendben írhatók le, így a tehénszabály szerint a $k$ elemű részhalmazok száma:
  $$C_n^k = \binom{n}{k} = \frac{n!}{k!\,(n - k)!}.$$
Az „ábécésorrendbe rendezés” vagy „növekvő sorrendbe írás” a kombinatorikában mindig azt jelenti, hogy egy halmaz egyetlen, rögzített (kanonikus) sorrendjét választjuk — vagyis bijekció van az ilyen listák és a részhalmazok között.
:::

---

## 3. feladat

Hányféleképpen festhetjük be egy $n$ emeletes ház szintjeit a piros, sárga és kék színek használatával? (Minden szint egyszínű legyen.) Mi a helyzet akkor, ha a szomszédos szintek nem lehetnek azonos színűek?

**Megoldás.**

*(Megjegyzés: A szóhasználat szerint a ház összesen $n \ge 1$ szintből áll; ha a földszinten felül értjük az $n$ emeletet, azaz $n + 1$ szint van, minden képletben $n$ helyére $n + 1$ írandó.)*

### 1. eset: Nincs megkötés a szomszédos szintekre

Az egyes szinteket alulról felfelé ($1., 2., \dots, n.$ szint) egymástól teljesen függetlenül festjük be. Minden szintnél a $3$ szín (piros, sárga, kék) bármelyikét választhatjuk. A szorzási szabály szerint a színezések száma (ismétléses variáció):
$$\underbrace{3 \cdot 3 \cdots 3}_{n \text{ db}} = \mathbf{3^n}.$$

### 2. eset: Szomszédos szintek nem lehetnek azonos színűek

Haladjunk ismét alulról felfelé:
1. Az $1.$ (legalsó) szint színe még szabadon választható: **$3$** lehetőség.
2. A $2.$ szint nem lehet ugyanolyan színű, mint az $1.$ szint, így a maradék **$2$** szín közül választhatunk.
3. A $3.$ szint csak a $2.$ szint színével nem egyezhet meg (az $1.$ szintével újra megegyezhet!), ezért ehhez is mindig pontosan **$2$** szín választható.
4. Általánosan, minden $k \ge 2$ esetén a $k$-adik szintnél a választható színek halmaza pontosan a $(k-1)$-edik szint színének elhagyásával kapott $2$-elemű halmaz, így a lehetőségek száma minden lépésben állandó, **$2$**.

A szorzási szabály alapján (a földszint $3$ választása és a további $n - 1$ szint $2$-$2$ választása):
$$3 \cdot \underbrace{2 \cdot 2 \cdots 2}_{n-1 \text{ db}} = \mathbf{3 \cdot 2^{n-1}} \qquad (n \ge 1).$$
*(Ellenőrzés: $n = 1$-re $3 \cdot 2^0 = 3$; $n = 2$-re $3 \cdot 2^1 = 6$, valóban a $3^2 = 9$ színezésből a $3$ egyszínű esik ki. Vigyázat: $n = 0$-ra formálisan $3^0 = 1$ lenne, míg $3 \cdot 2^{-1}$ nem egész, tehát a második képlet csak $n \ge 1$-re érvényes!)*

::: elmelet
**Elméleti háttér — a szorzási szabály pontos alkalmazhatósága.**
Gyakori tévhit, hogy a szorzási szabály csak akkor alkalmazható, ha a következő lépés *lehetőségeinek halmaza* független a korábbi döntésektől. Valójában elég, ha a lehetőségek **száma** állandó marad minden ágon! Itt például ha az $1.$ szint piros, a $2.$ szintnél $\{\text{sárga}, \text{kék}\}$ a paletta; ha az $1.$ szint kék, akkor $\{\text{piros}, \text{sárga}\}$. A választási fa minden csúcsából pontosan $2$ ág indul ki, ezért a levelek száma $3 \cdot 2^{n-1}$. (Gráfelméleti nyelven: egy $n$ csúcsú út kromatikus polinomja $\chi(P_n, x) = x(x - 1)^{n-1}$, itt $x = 3$-ra $3 \cdot 2^{n-1}$.)
:::

---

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

**a)** $n = 4$: csak forgatással **$3! = 6$**, forgatással és tükrözéssel $\frac{4!}{8} = \frac{3!}{2} =$ **$3$**.

**b)** $n = 8$: csak forgatással **$7! = 5040$**, forgatással és tükrözéssel $\frac{8!}{16} = \frac{7!}{2} =$ **$2520$**. (Nyolc gyöngy esetén a szabályos nyolcszögnek $8$ tükörtengelye van: $4$ szemközti csúcsokon, $4$ szemközti oldalfelezőkön megy át, és az A, illetve B oldal $8$-$8$ elforgatottja összesen $16$ különböző helyzetet ad.)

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
**Elméleti háttér — tehénszabály azonos méretű osztályokra ($D_n$ szimmetriák).** Ha egy véges halmazt (itt a címkézett elrendezések $n!$ elemű halmazát) olyan osztályokra bontunk, amelyek mind ugyanakkora ($d$ elemű) méretűek, akkor az osztályok száma $\frac{\text{elemszám}}{d}$. Itt egy osztály az egymásba forgatható (illetve forgatható vagy tükrözhető) elrendezések halmaza. A kulcs annak ellenőrzése, hogy minden osztály *pontosan* $n$ (illetve $2n$) elemű, vagyis egyetlen nem triviális forgatás vagy tükrözés ($n \ge 3$ esetén) sem hagyja változatlanul a gyöngykiosztást — ez garantáltan teljesül, ha a gyöngyök páronként különböző színűek. ($n = 1, 2$ esetén minden elrendezés szimmetrikus tükrözésre is, így ott $1$ a válasz.)
:::

---

## 5. feladat

Öt házaspár hányféleképpen tud egy kerek asztal köré leülni úgy, hogy mindenki a házastársa mellett üljön? Most azonosnak tekintünk két leülést, ha azok forgatással egymásba vihetők.

**Megoldás.**

**$768$ féleképpen.**

Mutassunk két szemléletes módszert is, amelyek ugyanarra az eredményre vezetnek!

**1. módszer (blokkosítás — a leggyorsabb út):**
Mivel minden házaspár két tagja egymás mellett ül, „ragasszuk össze” mind az $5$ házaspárt egy-egy $2$ fős **blokká** ($P_1, P_2, P_3, P_4, P_5$)!
1. **A blokkok körsorrendje:** Az $5$ különböző blokkot (mint $5$ különböző objektumot) egy kerek asztal köré forgatás erejéig $(5 - 1)! = 4! = 24$-féleképpen ültethetjük le. (Valóban: rögzítsük az $1.$ házaspár blokkját az asztal „tetejére”, a maradék $4$ blokk sorrendje az óramutató járása szerint $4!$-féle.)
2. **Belső sorrend a blokkokon belül:** Minden házaspár saját blokkján belül a két házastárs $2$-féleképpen cserélhet helyet (balra a férj / jobbra a feleség, vagy fordítva). Az $5$ blokk belső sorrendjét egymástól függetlenül választva ez $2^5 = 32$ lehetőség.

A szorzási szabály szerint:
$$4! \cdot 2^5 = 24 \cdot 32 = \mathbf{768}.$$
*(Minden körsorrend pontosan egyszer szerepel: a különböző emberek miatt egyetlen nem triviális forgatás sem hagy helyben ültetést, és az $1.$ házaspár blokkjának helyzete egyértelműen rögzíti a többi blokkét.)*

**2. módszer (címkézett székekkel és tehénszabállyal):**
Számozzuk meg először a $10$ széket $1, 2, \dots, 10$-zel.
1. Hogyan oszthatjuk fel a $10$ széket $5$ szomszédos párra? Attól függően, hogy az $1$-es szék a $2$-essel vagy a $10$-essel alkot párt, pontosan **$2$** párosítás létezik:
   - $\{(1,2), (3,4), (5,6), (7,8), (9,10)\}$, vagy
   - $\{(2,3), (4,5), (6,7), (8,9), (10,1)\}$.
2. Egy rögzített székpárosításhoz az $5$ házaspárt $5!$-féleképpen rendelhetjük hozzá, majd minden páron belül $2$-féleképpen ülhetnek: ez $2 \cdot 5! \cdot 2^5 = 2 \cdot 120 \cdot 32 = 7680$ címkézett leülés.
3. Mivel a $10$ személy mind különböző, egy rögzített leülés $10$ elforgatottja ($36^\circ$ többszöröseivel) mind különböző címkézett leülést ad. A tehénszabály alapján osztunk $10$-zel:
   $$\frac{7680}{10} = \mathbf{768}.$$

::: elmelet
**Elméleti háttér — blokkosítás és körsorrendek.**
1. *Blokkosítás:* Ha bizonyos elemeknek egymás mellett kell állniuk, vonjuk össze őket egyetlen „szuper-elemmé” (blokká). Az összes elrendezés száma ilyenkor $(\text{blokkok elrendezései}) \times \prod_i (\text{az } i\text{-edik blokk belső sorrendjei})$.
2. *Körsorrend:* $m$ különböző objektum kerek asztal körüli ültetéseinek száma (forgatásokkal azonosítva) $\frac{m!}{m} = (m - 1)!$. Ennek két oka van: egyrészt a tehénszabály ($m$ elforgatás), másrészt egy kitüntetett objektum rögzítése a kör egy pontjára — az utóbbi az „asztalforgatás” szabadságát azonnal megszünteti, és a maradék $m - 1$ objektum lineáris sorrendjévé teszi a feladatot.
:::

---

## 6. feladat

**a)** Hány (nem feltétlenül értelmes) anagrammája van a KOMBINATORIKA szónak? (Vagyis hányféleképpen lehet sorba rendezni a KOMBINATORIKA szó betűit?) **b)** Általánosan, hány anagrammája van egy szónak, ami $k_A$ db A betűből, $k_B$ db B betűből stb. áll?

**Megoldás.**

### (a) A KOMBINATORIKA szó anagrammái: $389\,188\,800$

Számoljuk meg először a szó betűinek típus szerinti gyakoriságát!
A **KOMBINATORIKA** szó $13$ betűből áll:
- **K:** 2 db (`K`OMBINATORI`K`A)
- **O:** 2 db (K`O`MBINAT`O`RIKA)
- **I:** 2 db (KOMB`I`NATOR`I`KA)
- **A:** 2 db (KOMBIN`A`TORIK`A`)
- **M, B, N, T, R:** egyenként 1-1 db ($5$ db különböző egyesével előforduló betű).

*(Ellenőrzés: $2 + 2 + 2 + 2 + 5 \cdot 1 = 13$ betű.)*

Ha az azonos betűket ideiglenesen megkülönböztetnénk (például $K_1, K_2$, $O_1, O_2$, $I_1, I_2$, $A_1, A_2$), akkor $13$ különböző jelből $13!$ sorrend létezne.
Azonban egy rögzített anagrammában a két $K$ ($2!$), a két $O$ ($2!$), a két $I$ ($2!$) és a két $A$ ($2!$) belső felcserélése egymástól függetlenül ugyanazt a szót hagyja. Így minden valódi anagramma pontosan $2! \cdot 2! \cdot 2! \cdot 2! = 16$-szor szerepel a $13!$ listában. A tehénszabály alapján:
$$\frac{13!}{2!\,2!\,2!\,2!} = \frac{6\,227\,020\,800}{16} = \mathbf{389\,188\,800}.$$

### (b) Az általános képlet: $\dfrac{n!}{k_A!\,k_B!\cdots}$

Legyen a szó teljes hossza $n = k_A + k_B + \dots$
1. **Tehénszabállyal:** Címkézzük meg az azonos betűket alsó indexekkel ($A_1, \dots, A_{k_A}$, $B_1, \dots, B_{k_B}$ stb.). Ekkor $n$ különböző jelünk van, ezeknek $n!$ sorrendje létezik. Bármely megcímkézetlen anagramma pontosan akkor keletkezik ugyanabból a két megcímkézett sorrendből, ha azok csak az egyes azonos betűcsoportokon belüli indexelésekben térnek el. Mivel az $A$-k $k_A!$-féleképpen, a $B$-k $k_B!$-féleképpen stb. permutálhatók egymástól függetlenül, minden anagramma pontosan $k_A!\,k_B!\cdots$ címkézett sorrendből adódik. Tehát az anagrammák száma:
   $$\mathbf{\frac{n!}{k_A!\,k_B!\cdots}}.$$
2. **Helyválasztással (második levezetés):** A $n$ üres helyből először kiválasztjuk a $k_A$ darab $A$ betű helyét $\binom{n}{k_A}$-féleképpen; majd a maradék $n - k_A$ helyből a $k_B$ darab $B$ helyét $\binom{n - k_A}{k_B}$-féleképpen, és így tovább. A binomiális együtthatók szorzata teleszkopikusan egyszerűsödik:
   $$\binom{n}{k_A}\binom{n-k_A}{k_B}\cdots = \frac{n!}{k_A!(n-k_A)!} \cdot \frac{(n-k_A)!}{k_B!(n-k_A-k_B)!}\cdots = \frac{n!}{k_A!\,k_B!\cdots}.$$

::: elmelet
**Elméleti háttér — ismétléses permutáció és multinomiális együttható.**
A $\binom{n}{k_1, k_2, \dots, k_r} := \frac{n!}{k_1!\,k_2!\cdots k_r!}$ (ahol $\sum_{i=1}^r k_i = n$) számot **multinomiális együtthatónak** nevezzük. Három egyenértékű kombinatorikus jelentése van:
1. $n$ elemű multihalmaz ($k_1$ egyforma az $1.$ fajtából, $\dots$, $k_r$ egyforma az $r$-edik fajtából) sorrendjeinek (ismétléses permutációinak) száma.
2. Egy $n$ elemű halmaz felbontása $r$ darab *megkülönböztetett* (címkézett) dobozba úgy, hogy az $i$-edik dobozba pontosan $k_i$ elem kerüljön.
3. A $(x_1 + x_2 + \dots + x_r)^n$ polinom kifejtésében az $x_1^{k_1} x_2^{k_2} \cdots x_r^{k_r}$ tag együtthatója (multinomiális tétel).
:::

---

## 7. feladat

Egy játékboltban 5-féle plüssállat kapható. Hányféleképpen vehetünk 12 állatkát?

**Megoldás.**

**$1820$ féleképpen.**

A vásárláskor csak az számít, hogy az $5$ fajtából mennyit veszünk (egy fajtából többet is vehetünk, akár $0$-t is, és a sorrendjük nem számít). Jelölje $x_1, x_2, x_3, x_4, x_5$ az egyes fajtákból vásárolt plüssállatok számát. Ekkor egy vásárlás pontosan megfelel az
$$x_1 + x_2 + x_3 + x_4 + x_5 = 12, \qquad x_1, x_2, x_3, x_4, x_5 \ge 0 \text{ egészek}$$
egyenlet egy megoldásának.

**Levezetés „csillagok és vonalak” (pöttyök és elválasztók) módszerével:**
Képzeljük el a $12$ plüssállatot $12$ egyforma csillagként ($\star$), amelyeket $5 - 1 = 4$ elválasztó vonallal ($\mid$) $5$ rekeszre osztunk:
- az $1.$ vonal előtti csillagok száma $x_1$,
- az $1.$ és $2.$ vonal közötti csillagok száma $x_2$,
- $\dots$,
- a $4.$ vonal utáni csillagok száma $x_5$.

Például a $\star\star\mid\mid\star\star\star\star\mid\star\star\star\star\star\mid\star$ elrendezés a $(2, 0, 4, 5, 1)$ vásárlásnak felel meg.
Ez **bijekció** a vásárlások és a $12$ csillagból, illetve $4$ elválasztó vonalból álló $12 + 4 = 16$ hosszú sorozatok között. Egy ilyen sorozatot egyértelműen meghatároz, hogy a $16$ pozíció közül melyik $4$-re kerül a vonal (vagy melyik $12$-re a csillag):
$$\binom{12 + 5 - 1}{5 - 1} = \binom{16}{4} = \frac{16 \cdot 15 \cdot 14 \cdot 13}{4 \cdot 3 \cdot 2 \cdot 1} = 4 \cdot 5 \cdot 7 \cdot 13 = \mathbf{1820}.$$

::: elmelet
**Elméleti háttér — ismétléses kombináció.**
$n$ fajta elemből $k$ darabot sorrend nélkül, ismétléssel (bármely fajtából $0$ is választható)
$$\left(\!\!\binom{n}{k}\!\!\right) := \binom{n + k - 1}{k} = \binom{n + k - 1}{n - 1}$$
féleképpen választhatunk ki.
*Bijektív bizonyítás kétféleképpen:*
1. *Csillagok és vonalak:* Minden $x_1 + \dots + x_n = k$ ($x_i \ge 0$) megoldáshoz pontosan egy $k$ db $\star$-ból és $n - 1$ db $\mid$-ből álló $n + k - 1$ hosszú sorozat tartozik (a vonalak számolják a rekeszhatárokat).
2. *Eltolás szigorúan növekvő sorozattá:* Ha a kiválasztott $k$ elemet nemcsökkenő sorrendbe írjuk: $1 \le a_1 \le a_2 \le \dots \le a_k \le n$, akkor a $b_i = a_i + (i - 1)$ eltolással szigorúan növekvő $1 \le b_1 < b_2 < \dots < b_k \le n + k - 1$ sorozatot kapunk (lásd a 16. feladatot!), amelyek száma $\binom{n + k - 1}{k}$.
:::

---

## 8. feladat

Hány olyan hétjegyű szám van, melyben a számjegyek szigorúan monoton csökkennek?

**Megoldás.**

**$120$ ilyen hétjegyű szám van.**

Legyen a hétjegyű szám $\overline{d_1 d_2 d_3 d_4 d_5 d_6 d_7}$, ahol $d_1, \dots, d_7 \in \{0, 1, \dots, 9\}$, $d_1 \neq 0$, és a jegyek szigorúan monoton csökkennek:
$$9 \ge d_1 > d_2 > d_3 > d_4 > d_5 > d_6 > d_7 \ge 0.$$

Vizsgáljuk meg a két alapvető tulajdonságot:
1. **A számjegyek mind különbözők:** Mivel a reláció szigorú ($>$), egyetlen számjegy sem fordulhat elő kétszer. Így a számjegyek a $\{0, 1, \dots, 9\}$ tíz elemű halmaz egy $7$ elemű részhalmazát alkotják.
2. **A halmaz egyértelműen meghatározza a számot (és sosem kezdődik 0-val):**
   - Ha kiválasztunk *bármely* $7$ különböző számjegyet a $\{0, 1, \dots, 9\}$-ből, akkor ezeket **egyetlen módon** tudjuk szigorúan csökkenő sorrendbe rendezni ($d_1 > d_2 > \dots > d_7$).
   - Mivel $d_1$ a kiválasztott $7$ különböző számjegy *legnagyobbika*, biztosan $d_1 \ge 6 > 0$! (A $0$ még ha bele is kerül a kiválasztott $7$ jegy közé, legkisebbként csak a legutolsó, $d_7$ helyre kerülhet.) Tehát minden $7$ elemű jegyhalmazból **valódi, érvényes hétjegyű szám** keletkezik.

A bijekció-elv alapján tehát pontosan annyi ilyen szám van, ahány $7$ elemű részhalmaza van a $\{0, 1, \dots, 9\}$ ($10$ elemű) halmaznak:
$$\binom{10}{7} = \binom{10}{3} = \frac{10 \cdot 9 \cdot 8}{3 \cdot 2 \cdot 1} = 10 \cdot 3 \cdot 4 = \mathbf{120}.$$

*(Vigyázat — összehasonlítás a szigorúan növekvő esettel! Ha szigorúan **növekvő** hétjegyű számokat kérdeznének, a $0$ nem szerepelhetne az első helyen — sőt a növekvő sorrend miatt sehol sem szerepelhetne! Így ott csak a $\{1, \dots, 9\}$ kilenc jegyből választhatnánk: $\binom{9}{7} = 36$ lenne a válasz.)*

::: elmelet
**Elméleti háttér — kanonikus rendezési bijekció részhalmazokkal.**
Ha egy sorozatra szigorú monotonitást ($a_1 < a_2 < \dots < a_k$ vagy $a_1 > a_2 > \dots > a_k$) írunk elő egy rendezett alaphalmazban, akkor a sorozat elemei mind különböznek, és adott $k$-elemű részhalmaz elemei pontosan egyféleképpen rendezhetők a megadott irányba. Így az ilyen sorozatok száma $\binom{|A|}{k}$. Számjegyes feladatoknál mindig külön ellenőrizni kell a $0$ számjegy szerepét az első helyen!
:::

---

## 9. feladat

Hány részhalmaza van egy $n$ elemű halmaznak? Ezek közül hány páros elemszámú?

**Megoldás.**

Legyen az alaphalmaz $S = \{x_1, x_2, \dots, x_n\}$ ($n \ge 0$).

### 1. Összes részhalmaz száma: $2^n$

Minden $A \subseteq S$ részhalmaz egyértelműen leírható azzal, hogy az egyes elemekről egymástól függetlenül eldöntjük: **benne van-e** $A$-ban vagy **nincs benne** ($2$ lehetőség elemenként). Ez bijekció a részhalmazok és az $n$ hosszú $0$–$1$ sorozatok (karakterisztikus vektorok) között, tehát a szorzási szabály szerint:
$$|\mathcal{P}(S)| = \underbrace{2 \cdot 2 \cdots 2}_{n \text{ db}} = \mathbf{2^n}.$$
*(A binomiális tétellel: $\sum_{k=0}^n \binom{n}{k} = (1 + 1)^n = 2^n$.)*

### 2. Páros elemszámú részhalmazok száma: $2^{n-1}$ ($n \ge 1$), illetve $1$ ($n = 0$)

*Figyeljünk az $n = 0$ határesetre:* ha $S = \emptyset$ ($n = 0$), akkor egyetlen részhalmaz létezik, maga az $\emptyset$, amelynek elemszáma $0$ (páros!), tehát **$n = 0$-ra $1$** páros részhalmaz van (nem $2^{-1} = \frac{1}{2}$!).

Legyen most $n \ge 1$. Ekkor pontosan **$2^{n-1}$** páros elemszámú részhalmaz van. Ezt három különböző, egyaránt tanulságos úton is igazolhatjuk:

**1. bizonyítás (párosító bijekcióval — szimmetrikus differencia):**
Mivel $n \ge 1$, az $S$ halmaz nem üres; rögzítsük egy tetszőleges $x_1 \in S$ elemét!
Tekintsük a következő leképezést a részhalmazok halmazán:
$$f(A) = A \triangle \{x_1\} = \begin{cases} A \setminus \{x_1\}, & \text{ha } x_1 \in A, \\ A \cup \{x_1\}, & \text{ha } x_1 \notin A. \end{cases}$$
- Ha $A$ elemszáma páros, akkor $f(A)$ elemszáma $|A| \pm 1$, ami **páratlan**; ha $A$ páratlan elemszámú, akkor $f(A)$ **páros** elemszámú.
- Ráadásul $f(f(A)) = A$ (önmaga inverze, azaz involúció), tehát $f$ **bijekció** a páros és a páratlan elemszámú részhalmazok között!
Következésképpen pontosan ugyanannyi páros elemszámú részhalmaz van, mint páratlan elemszámú, vagyis mindkettő az összes ($2^n$) részhalmaz fele:
$$\frac{2^n}{2} = \mathbf{2^{n-1}}.$$

**2. bizonyítás (az utolsó elem elhagyásával — közvetlen konstrukció):**
Válasszuk ki tetszőlegesen a maradék $\{x_2, x_3, \dots, x_n\}$ halmaz bármely $B$ részhalmazát — erre $2^{n-1}$ lehetőség van.
- Ha $|B|$ páros, hagyjuk ki $x_1$-et: $A = B$.
- Ha $|B|$ páratlan, tegyük hozzá $x_1$-et: $A = B \cup \{x_1\}$.
Minden $B$-hez **egyértelműen** tartozik egy páros elemszámú $A \subseteq S$ (hiszen $A \cap \{x_2, \dots, x_n\} = B$, és $x_1$ jelenléte kötött a paritás miatt), tehát a páros elemszámú részhalmazok száma $2^{n-1}$.

**3. bizonyítás (a binomiális tétellel):**
Alkalmazzuk a binomiális tételt $x = 1$-re és $x = -1$-re ($n \ge 1$):
$$2^n = (1 + 1)^n = \sum_{k=0}^n \binom{n}{k}, \qquad 0 = (1 - 1)^n = \sum_{k=0}^n (-1)^k \binom{n}{k}.$$
Adjuk össze a két egyenletet! A páratlan $k$ indexű tagok kiejtik egymást, a páros $k$ indexűek megduplázódnak:
$$2^n = 2 \sum_{\substack{0 \le k \le n \\ k \text{ páros}}} \binom{n}{k} \implies \sum_{\substack{0 \le k \le n \\ k \text{ páros}}} \binom{n}{k} = \mathbf{2^{n-1}}.$$

::: elmelet
**Elméleti háttér — karakterisztikus vektorok és az involúciós bijekció.**
Egy véges $S$ halmaz hatványhalmazának ($\mathcal{P}(S)$) elemszáma a $\{0, 1\}^n$ bináris szavakkal való bijekció miatt $2^n$. Az a tény, hogy $n \ge 1$-re a páros és páratlan részhalmazok száma egyenlő ($2^{n-1}$), kombinatorikus példaképe az **involúciós bijekció** módszerének: egy rögzített elem „ki-bekapcsolása” ($A \mapsto A \triangle \{x_1\}$) pontosan $1$-gyel változtatja az elemszámot, így párokba állítja a páros és páratlan halmazokat. Az $n = 0$ kivétel emlékeztet arra, hogy ehhez léteznie kell legalább egy választható $x_1 \in S$ elemnek!
:::

---

## 10. feladat

Hányféleképpen állhat fel egy fényképezéshez $n$ fiú és $n$ lány egy sorba úgy, hogy sem két fiú, sem két lány nem állhat egymás mellett?

**Megoldás.**

**$2\,(n!)^2$ féleképpen** (ha $n \ge 1$; $n = 0$-ra az egyetlen üres sor miatt $1$).

Legyen $n \ge 1$. A $2n$ helyet jelöljük $1, 2, \dots, 2n$-nel.
1. **A nemek szerinti mintázat meghatározása:**
   Mivel sem két fiú, sem két lány nem állhat egymás mellett, a nemeknek a sorban **szigorúan váltakozniuk** kell. Az első helyre kerülő személy neme egyértelműen meghatározza az összes többi hely nemét:
   - *1. eset:* **FLFL…FL** (páratlan helyeken fiúk, páros helyeken lányok);
   - *2. eset:* **LFLF…LF** (páratlan helyeken lányok, páros helyeken fiúk).
   Ez pontosan **$2$** diszjunkt eset (mivel $n \ge 1$, a két mintázat valóban különbözik).
2. **A fiúk és lányok sorba rendezése adott mintázaton belül:**
   Bármelyik mintázat rögzítése után van $n$ hely a fiúknak és $n$ hely a lányoknak:
   - A $n$ különböző fiú a kijelölt $n$ helyre $n!$-féleképpen állhat.
   - A $n$ különböző lány a kijelölt $n$ helyre ettől függetlenül $n!$-féleképpen állhat.
3. **Összesítés:**
   Az összeadási és szorzási szabály szerint:
   $$n! \cdot n! + n! \cdot n! = \mathbf{2\,(n!)^2}.$$
   *(Ellenőrzés $n = 1$-re: FL vagy LF, $2 \cdot (1!)^2 = 2$. $n = 2$-re: $2 \cdot (2!)^2 = 8$. ✓)*

::: elmelet
**Elméleti háttér — „először a szerkezet (mintázat), majd a kitöltés”.**
Ha szomszédsági korlátozások vannak (mint itt a váltakozás), nem érdemes egyszerre az emberekkel foglalkozni: először tisztázzuk, milyen *nemek szerinti mintázatok* megengedettek (esetszétválasztás), majd egy rögzített mintázat „üres székeire” ültetjük a megkülönböztethető személyeket (független permutációk szorzata). Vigyázat: ha $n$ fiú és $n + 1$ lány volna, akkor már csak egyetlen mintázat (LFL…FL) létezne, így a válasz $(n+1)!\,n!$ volna, $2$-es szorzó nélkül!
:::

---

## 11. feladat

Hányféleképpen tehetünk fel egy sakktáblára 8 egyforma bástyát úgy, hogy semelyik kettő ne álljon ütő pozícióban egymással? *Igaz-e, hogy minden ilyen esetben páros sok bástya áll fekete mezőn?*

**Megoldás.**

### 1. Az ütésmentes bástyaelhelyezések száma: $8! = 40\,320$

A sakktáblán $8$ sor és $8$ oszlop van. Két bástya pontosan akkor üti egymást, ha ugyanabban a sorban vagy ugyanabban az oszlopban állnak.
Mivel $8$ bástyát kell elhelyeznünk $8$ sorba úgy, hogy egy sorban legfeljebb $1$ bástya állhasson, a skatulyaelv szerint **minden sorban pontosan $1$ bástya áll**.
Haladjunk fentről lefelé az $i = 1, 2, \dots, 8$ sorokon, és jelölje $\sigma(i) \in \{1, 2, \dots, 8\}$ az $i$-edik sorba tett bástya oszlopindexét!
- Az $1.$ sorban lévő bástya $8$ oszlop közül bárhová kerülhet.
- A $2.$ sorban lévő bástya a maradék $7$ oszlop valamelyikébe kerülhet (mert nem állhat ugyanabban az oszlopban, mint az első).
- $\dots$
- A $8.$ sorban lévő bástya az utolsó megmaradt $1$ oszlopba kerül.

Mivel a bástyák **egyformák**, csak az számít, hogy melyik $8$ mező van elfoglalva — és ez egy kölcsönösen egyértelmű megfeleltetés (bijekció) a $\{1, 2, \dots, 8\}$ halmaz $\sigma$ permutációival! Így a lehetséges elhelyezések száma:
$$8! = 8 \cdot 7 \cdot 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1 = \mathbf{40\,320}.$$

### 2. Páros sok bástya áll-e fekete mezőn?

**Igaz, minden ilyen elhelyezésben páros sok ($0, 2, 4, 6$ vagy $8$) bástya áll fekete mezőn.**

*Bizonyítás paritás-invariánssal:*
Számozzuk a sorokat $i \in \{1, \dots, 8\}$ és az oszlopokat $j \in \{1, \dots, 8\}$ számokkal úgy, hogy az $(1, 1)$ sarokmező (a1) fekete legyen. A sakktáblaszínezés szabálya szerint:
- az $(i, j)$ mező **fekete** $\iff$ $i + j$ **páros**,
- az $(i, j)$ mező **fehér** $\iff$ $i + j$ **páratlan**.
*(Ha az ellenkező színezést használnánk, a fehér és fekete szerepe felcserélődne, de mivel $8$ páros, ha az egyik színűből páros sok van, a másikból is páros sok!)*

Tekintsünk egy tetszőleges $\sigma$ ütésmentes bástyaelhelyezést, ahol a bástyák az $(i, \sigma(i))$ ($i = 1, \dots, 8$) mezőkön állnak. Adjuk össze mind a $8$ bástya sor- és oszlopindexét:
$$S = \sum_{i=1}^{8} \big(i + \sigma(i)\big) = \sum_{i=1}^{8} i + \sum_{i=1}^{8} \sigma(i).$$
Mivel $\sigma$ permutáció, a $\{\sigma(1), \sigma(2), \dots, \sigma(8)\}$ számok pontosan az $1, 2, \dots, 8$ számok valamilyen sorrendben! Tehát a második összeg is ugyanannyi, mint az első:
$$S = 2 \sum_{i=1}^{8} i = 2 \cdot 36 = 72.$$
Ez az összeg **páros**.
Másrészt az $i + \sigma(i)$ tagok közül pontosan azok páratlanok, amelyek **fehér** mezőn álló bástyákhoz tartoznak, míg a **fekete** mezőn állókhoz páros tagok tartoznak. Egy összeg csak akkor lehet páros, ha páros sok páratlan összeadandóból áll!
Tehát **páros sok** bástya áll fehér mezőn, és mivel összesen $8$ (páros) bástya van, a fekete mezőn álló bástyák száma is $8 - (\text{páros}) =$ **páros**. $\blacksquare$

*(Megjegyzés: ha nem $8 \times 8$-as, hanem $n \times n$-es táblán tesszük fel ugyanezt a kérdést, akkor $S = n(n+1)$ mindig páros, tehát **minden $n \ge 1$-re** páros sok bástya áll az egyik színen — konkrétan azon a színen, amelyikre a páratlan $(i+j)$-k esnek! Ha $n$ páratlan, pl. $n = 3$ és a sarkok feketék, akkor $3$ bástya a főátlón mind fekete mezőn áll, tehát páratlan sok fekete, de páros sok ($0$) fehér van! Páros $n$-nél mindkét színből ugyanaz a paritás, így biztosan páros sok fekete és páros sok fehér van.)*

::: elmelet
**Elméleti háttér — permutációs mátrixok és invariáns összegek.**
Egy $n \times n$-es táblán $n$ ütésmentes bástya pontosan egy $n \times n$-es **permutációmátrixnak** felel meg, számuk $n!$. A paritási tulajdonság szép példája az **invariáns módszernek**: bár a bástyák helyzete változik, az $\sum_{i=1}^n (i + \sigma(i)) = n(n+1)$ koordináta-összeg független a $\sigma$ permutációtól! Ebből $\pmod 2$ azonnal adódik, hogy a páratlan $i + \sigma(i)$ koordináta-összegű (azaz az $(1,1)$ mezővel ellentétes színű) mezőkön álló bástyák száma mindig páros — páros $n$-re így mindkét színosztályban páros sok bástya áll.
:::

---

## 12. feladat

Hányféleképpen tudunk 25 darab 10 Ft-ost szétosztani 5 gyerek között, ha a pénzérméket megkülönböztetjük? És ha csak az számít, hogy ki mennyi pénzt kap?

**Megoldás.**

### 1. Ha a pénzérméket megkülönböztetjük: $5^{25}$

Ekkor a $25$ érme $25$ különböző tárgy ($e_1, e_2, \dots, e_{25}$), az $5$ gyerek pedig $5$ különböző „doboz”. (Egy gyerek $0$ érmét is kaphat.)
Minden egyes $e_i$ érméről egymástól függetlenül eldöntjük, hogy az $5$ gyerek közül melyikhez kerül ($5$ lehetőség érménként). A szorzási szabály szerint:
$$\underbrace{5 \cdot 5 \cdots 5}_{25 \text{ db}} = \mathbf{5^{25}} \approx 2{,}98 \cdot 10^{17}.$$
*(Ez megegyezik a $\{1, \dots, 25\} \to \{1, \dots, 5\}$ függvények számával.)*

### 2. Ha csak az számít, ki mennyi pénzt kap (az érmék egyformák): $23\,751$

Mivel csak az összeg számít, egy szétosztást egyértelműen meghatároz az $(x_1, x_2, x_3, x_4, x_5)$ számnégyes+egy, ahol $x_i \ge 0$ az $i$-edik gyereknek jutó 10 Ft-osok darabszáma:
$$x_1 + x_2 + x_3 + x_4 + x_5 = 25, \qquad x_i \ge 0 \text{ egészek}.$$
Ez ismétléses kombináció ($25$ egyforma csillag és $5 - 1 = 4$ elválasztó vonal elrendezése):
$$\binom{25 + 5 - 1}{5 - 1} = \binom{29}{4} = \frac{29 \cdot 28 \cdot 27 \cdot 26}{4 \cdot 3 \cdot 2 \cdot 1} = 29 \cdot 7 \cdot 9 \cdot 13 = \mathbf{23\,751}.$$

::: elmelet
**Elméleti háttér — a „tizenkétszeres út” (Twelvefold way) két alapesete.**
$k$ tárgy szétosztása $n$ megkülönböztetett dobozba (üres dobozok megengedettek):
- *Különböző tárgyak:* Minden tárgy sorsa külön döntés, ez a $[k] \to [n]$ leképezések száma: **$n^k$**.
- *Egyforma tárgyak:* Csak a darabszámok $(x_1, \dots, x_n)$ számítanak ($\sum x_i = k$, $x_i \ge 0$), ez ismétléses kombináció: **$\binom{k + n - 1}{n - 1}$**.
Figyeljük meg a hatalmas méretkülönbséget: $5^{25}$ több mint tizenkétszeres nagyságrenddel nagyobb, mint $\binom{29}{4}$, mert egy egyforma érmés eloszlásnál az érmék megcímkézése további $\frac{25!}{x_1!\cdots x_5!}$ esetet hoz létre!
:::

---

## 13. feladat

Hányféleképpen írhatjuk be az $1, 2, \dots, 8$ számokat a relációs jelek közé a vonalakra?
$$\_\_ < \_\_ < \_\_ < \_\_ > \_\_ > \_\_ > \_\_ > \_\_$$

**Megoldás.**

**$35$ féleképpen.**

Jelöljük a $8$ helyet balról jobbra $a_1, a_2, a_3, a_4, a_5, a_6, a_7, a_8$-cal:
$$a_1 < a_2 < a_3 < a_4 > a_5 > a_6 > a_7 > a_8.$$

Elemezzük, mi van **kényszerítve**, és mi választható szabadon:
1. **A csúcs ($a_4$) helyzete kényszerített:**
   A bal oldali növekvő láncból $a_4 > a_3 > a_2 > a_1$, a jobb oldali csökkenő láncból pedig $a_4 > a_5 > a_6 > a_7 > a_8$ következik. Tehát $a_4$ szigorúan nagyobb *minden* másik számnál, vagyis **$a_4 = 8$** kötelezően!
2. **A bal és jobb oldal felosztása:**
   A megmaradt $7$ darab számot ($\{1, 2, 3, 4, 5, 6, 7\}$) kell szétosztani a bal oldalon lévő $3$ hely ($a_1, a_2, a_3$) és a jobb oldalon lévő $4$ hely ($a_5, a_6, a_7, a_8$) között.
   - Ha kiválasztjuk, **melyik $3$ szám** kerül a bal oldalra ($a_1, a_2, a_3$), akkor ezek belső sorrendje már egyértelműen kötött (szigorúan növekvőnek kell lenniük: $a_1 < a_2 < a_3$).
   - A fennmaradó $4$ szám automatikusan a jobb oldalra kerül, és ezek belső sorrendje is egyértelműen kötött (szigorúan csökkenőnek kell lenniük: $a_5 > a_6 > a_7 > a_8$).
   - Fordítva: bármely $3$ elemű $B \subset \{1, \dots, 7\}$ részhalmazból pontosan egy érvényes kitöltés áll elő ($8$ a negyedik helyen, $B$ növekvőben balra, $\{1, \dots, 7\} \setminus B$ csökkenőben jobbra).

Ez tehát bijekció a keresett kitöltések és a $\{1, \dots, 7\}$ halmaz $3$ elemű részhalmazai között, így számuk:
$$\binom{7}{3} = \frac{7 \cdot 6 \cdot 5}{3 \cdot 2 \cdot 1} = \mathbf{35}.$$

*(Általánosítás: ha $n$ számot kell beírni úgy, hogy az első $k$ tag nő, majd az utolsó $n - k + 1$ tag csökken, a válasz $\binom{n - 1}{k - 1}$.)*

::: elmelet
**Elméleti háttér — unimodális permutációk és kanonikus rendezés.**
Az olyan permutációkat, amelyek egy pontig növekednek, majd utána csökkennek, **unimodális permutációknak** nevezzük. Mivel a csúcson kizárólag a legnagyobb elem ($n$) állhat, és a két oldal rendezése kötött, egy adott csúcspozíciójú ($k$-adik helyen álló $n$-es) unimodális permutációt egyedül a bal oldal elemeinek halmaza határoz meg ($\binom{n-1}{k-1}$). Összegezve az összes lehetséges csúcspozícióra ($k = 1, \dots, n$): az összes unimodális permutáció száma $\sum_{k=1}^n \binom{n-1}{k-1} = 2^{n-1}$.
:::

---

## 14. feladat

A $8 \times 8$-as sakktábla bal alsó sarkából hányféleképpen tudunk felmenni a jobb felső sarokba, feltéve, hogy mindig csak jobbra vagy felfelé léphetünk egy mezőt?

**Megoldás.**

**$3432$ féleképpen.**

*(Vigyázat a rács vs. mezők megkülönböztetésére! A feladat kifejezetten „egy mezőt” lépésről beszél a sakktáblán.)*
Számozzuk meg a sakktábla mezőit $(x, y)$ koordinátákkal, ahol $x \in \{1, 2, \dots, 8\}$ az oszlop (balról jobbra), $y \in \{1, 2, \dots, 8\}$ pedig a sor (alulról felfelé).
- A kiinduló mező (bal alsó sarok, a1): $(1, 1)$.
- A célmező (jobb felső sarok, h8): $(8, 8)$.

Egy „jobbra” lépés $(x, y) \mapsto (x + 1, y)$, egy „felfelé” lépés pedig $(x, y) \mapsto (x, y + 1)$.
Ahhoz, hogy $(1, 1)$-ből eljussunk $(8, 8)$-ba, pontosan $8 - 1 = \mathbf{7}$ jobbra (`J`) és $8 - 1 = \mathbf{7}$ felfelé (`F`) lépést kell tennünk valamilyen sorrendben (és semelyik lépés nem hagyja el a táblát, hiszen $x$ és $y$ monoton nő $1$-től $8$-ig!).

Így minden szabályos út egyértelműen megfelel egy $14$ betűből álló, $7$ darab `J` és $7$ darab `F` betűt tartalmazó karaktersorozatnak (rácsút-bijekció). A $14$ lépésből kiválasztva, melyik $7$ lesz a jobbra lépés:
$$\binom{14}{7} = \frac{14 \cdot 13 \cdot 12 \cdot 11 \cdot 10 \cdot 9 \cdot 8}{7 \cdot 6 \cdot 5 \cdot 4 \cdot 3 \cdot 2 \cdot 1} = 13 \cdot 11 \cdot 3 \cdot 8 = \mathbf{3432}.$$

*(Megjegyzés: ha egy $8 \times 8$-as négyzetrács **rácspontjain** menne a séta a bal alsó csúcspontból $(0,0)$ a jobb felső csúcspontba $(8,8)$, akkor $8$ jobbra és $8$ felfelé lépés kellene, ami $\binom{16}{8} = 12\,870$ út volna.)*

::: elmelet
**Elméleti háttér — rácsutak (monoton utak a $\mathbb{Z}^2$ rácson).**
A $(0, 0)$ pontból az $(a, b)$ pontba ($a, b \ge 0$) vezető, csak $(1, 0)$ (jobbra) és $(0, 1)$ (felfelé) lépésekből álló utak száma pontosan $\binom{a + b}{a} = \binom{a + b}{b}$. Ennek oka a bijekció az utak és az $a$ darab `J`, $b$ darab `F` betűből álló sorozatok (ismétléses permutációk: $\frac{(a+b)!}{a!\,b!}$) között. Mivel a lépések csak növelik a koordinátákat, a $[0, a] \times [0, b]$ téglalapból egyetlen ilyen sorozat sem lép ki.
:::

---

## 15. feladat

Hány olyan 7 jegyű telefonszám van, amelyben valamely két szomszédos jegy megegyezik?

**Megoldás.**

**$4\,685\,590$ ilyen telefonszám van.**

Telefonszámokról lévén szó, **bármelyik jegy — így az első is — lehet $0$** (a $0, 1, \dots, 9$ tíz számjegy mindegyike megengedett minden pozíción).

Közvetlenül számolni nehéz volna, mert egy telefonszámban több helyen is lehet egyforma szomszédos jegy (pl. `1122334`), ami bonyolult esetszétválasztást igényelne. Ezért alkalmazzuk a **komplementer módszert („dobjuk ki a rosszat”)**:
1. **Az összes 7 jegyű telefonszám:**
   Mind a $7$ helyre függetlenül $10$-féle jegy írható:
   $$|\text{összes}| = 10^7 = 10\,000\,000.$$
2. **A „rossz” telefonszámok (amelyekben *semelyik* két szomszédos jegy nem egyezik meg):**
   Haladjunk balról jobbra!
   - Az $1.$ jegy tetszőleges lehet: **$10$** lehetőség.
   - A $2.$ jegy nem egyezhet meg az $1.$-vel: **$9$** lehetőség.
   - A $3.$ jegy nem egyezhet meg a $2.$-kal (az $1.$-vel igen!): **$9$** lehetőség.
   - $\dots$
   - A $7.$ jegy nem egyezhet meg a $6.$-kal: **$9$** lehetőség.
   A szorzási szabály szerint a csupa különböző szomszédú számok száma:
   $$|\text{rossz}| = 10 \cdot 9^6 = 10 \cdot 531\,441 = 5\,314\,410.$$
3. **Kivonás:**
   A keresett (legalább egy azonos szomszédos jegypárt tartalmazó) telefonszámok száma:
   $$10^7 - 10 \cdot 9^6 = 10\,000\,000 - 5\,314\,410 = \mathbf{4\,685\,590}.$$

::: elmelet
**Elméleti háttér — komplementer elv és helyi kizárás.**
A „van legalább egy olyan hely, ahol teljesül a $P$ tulajdonság” alakú kérdések tagadása: „**minden** helyen sérül a $P$ tulajdonság”. Gyakran a tagadás (a komplementer halmaz) szerkezete lényegesen egyszerűbb, mert minden pozícióra ugyanaz a lokális feltétel vonatkozik, így a szorzási szabály közvetlenül alkalmazható (ahogy a 3. feladat házszínezésénél is $10 \cdot 9^{n-1}$ alakú választ kapunk).
:::

---

## 16. feladat

Hány $f : \{1, 2, \dots, m\} \to \{1, 2, \dots, n\}$ szigorúan monoton növő függvény van? És hány monoton növő?

**Megoldás.**

Jelölje $[m] = \{1, 2, \dots, m\}$ és $[n] = \{1, 2, \dots, n\}$ ($m, n \ge 1$).

### 1. Szigorúan monoton növő függvények: $\binom{n}{m}$

Egy $f \colon [m] \to [n]$ függvény pontosan akkor szigorúan monoton növő, ha
$$1 \le f(1) < f(2) < \dots < f(m) \le n.$$
Mivel a függvényértékek szigorúan nőnek, mind a $m$ érték **páronként különböző**, tehát az $f([m]) = \{f(1), f(2), \dots, f(m)\}$ értékkészlet a $[n]$ halmaz egy $m$ elemű részhalmaza.
- Megfordítva: a $[n]$ halmaz bármely $m$ elemű $R = \{y_1, y_2, \dots, y_m\}$ részhalmazához ($y_1 < y_2 < \dots < y_m$) **egyetlen** szigorúan monoton növő függvény tartozik, mégpedig az $f(i) = y_i$ ($i = 1, \dots, m$) hozzárendelés.
- Ha $m > n$, nem választható $m$ különböző érték, így ilyen függvény nem létezik ($0$ darab), ami összhangban van a $\binom{n}{m} = 0$ ($m > n$) konvencióval.

Tehát a szigorúan monoton növő függvények száma:
$$\mathbf{\binom{n}{m}}.$$

### 2. Monoton növő (nemcsökkenő) függvények: $\binom{n + m - 1}{m}$

Egy $f \colon [m] \to [n]$ függvény pontosan akkor monoton növő, ha
$$1 \le f(1) \le f(2) \le \dots \le f(m) \le n.$$

**1. bizonyítás („széthúzó” eltolásos bijekcióval):**
Vezessük be az alábbi új $g \colon [m] \to \{1, 2, \dots, n + m - 1\}$ függvényt:
$$g(i) := f(i) + (i - 1) \qquad (i = 1, 2, \dots, m).$$
Ellenőrizzük a bijekció két irányát:
- Ha $f$ monoton növő és értékei $1$ és $n$ között vannak, akkor minden $1 \le i < m$-re $f(i) \le f(i+1)$, így
  $$g(i) = f(i) + i - 1 < f(i+1) + i = g(i+1),$$
  továbbá $1 \le g(1) = f(1)$ és $g(m) = f(m) + m - 1 \le n + m - 1$. Tehát $g$ egy **szigorúan monoton növő** $[m] \to [n + m - 1]$ függvény!
- Fordítva: ha $g \colon [m] \to [n + m - 1]$ tetszőleges szigorúan monoton növő függvény ($g(i+1) - g(i) \ge 1$), akkor $f(i) := g(i) - (i - 1)$ esetén $f(i+1) - f(i) = g(i+1) - g(i) - 1 \ge 0$, és $1 \le f(1) \le f(m) \le n$.

Tehát pontosan annyi monoton növő $[m] \to [n]$ függvény van, ahány szigorúan monoton növő $[m] \to [n + m - 1]$ függvény, vagyis az 1. rész alapján:
$$\mathbf{\binom{n + m - 1}{m}}.$$

**2. bizonyítás (ismétléses kombinációként):**
Minden monoton növő sorozatot egyértelműen meghatároz, hogy az $1, 2, \dots, n$ értékek közül melyik hányszor szerepel a függvényértékek között ($k_1 + k_2 + \dots + k_n = m$, $k_j \ge 0$), ami az $n$ fajta elemből választott $m$ elemű multihalmazok száma: $\binom{n + m - 1}{m}$.

*(Ellenőrzés $m = 2, n = 3$-ra: szigorúan növő $(1,2), (1,3), (2,3)$ $\to \binom{3}{2} = 3$; monoton növő még a $(1,1), (2,2), (3,3)$ is $\to \binom{4}{2} = 6$. ✓)*

::: elmelet
**Elméleti háttér — az eltolásos bijekció.**
A $g(i) = f(i) + i - 1$ transzformáció a kombinatorika egyik legfontosabb „szerszáma”: minden szomszédos egyenlőtlenséghez hozzáad egy plusz $1$-es különbséget, így a **gyenge egyenlőtlenségeket ($\le$) szigorúakká ($<$)** alakítja át az értékkészlet felső korlátjának $m - 1$-gyel való növelése árán. Ez a módszer adja a hidat az ismétléses kombináció ($\binom{n+m-1}{m}$) és a sima kombináció ($\binom{N}{m}$) között.
:::

---

## 17. feladat

Egy $K$ konvex húszszögről tudjuk, hogy $K$ semelyik belső pontján át sem halad $K$-nak kettőnél több átlója. Hány pontban metszik egymást $K$ átlói?

**Megoldás.**

**$4845$ pontban.**

*(Megjegyzés: A kérdés $K$ belső metszéspontjaira vonatkozik; ha két átló egy csúcsban találkozik, az a csúcspont, nem metszéspont.)*

Vizsgáljuk meg, hogyan keletkeznek a belső metszéspontok egy konvex $n$-szögben ($n = 20$):
1. **Mikor metszi egymást két átló a sokszög belsejében?**
   Tekintsünk két átlót!
   - Ha van közös végpontjuk, akkor a konvex sokszögben ebben a közös csúcsban találkoznak, a sokszög belsejében már nem metszik egymást (két különböző egyenes legfeljebb egy pontban metszheti egymást).
   - Ha nincs közös végpontjuk, akkor a két átló végpontjai **4 különböző csúcsot** alkotnak. Ezt a 4 csúcsot összekötve egy konvex négyszöget kapunk (mert egy konvex sokszög bármely 4 csúcsa konvex négyszöget feszít ki). A 4 csúcs által meghatározott két szemközti élpár nem metszi egymást, míg **a két átló pontosan egy belső pontban metszi egymást**!
2. **Bijekció a belső metszéspontok és a csúcsnégyesek között:**
   - Minden $4$-elemű csúcshalmaz pontosan egy egymást metsző átlópárt (a feszített konvex négyszög két átlóját), és így pontosan egy belső metszéspontot határoz meg.
   - Megfordítva: minden belső metszésponton a feltétel szerint **legfeljebb két** átló halad át (vagyis pontosan kettő, mert metszéspontot kettő alkot). Ennek a két átlónak a $4$ végpontja egyértelműen meghatároz egy $4$-elemű csúcshalmazt — vagyis két különböző csúcsnégyes **nem adhatja ugyanazt a metszéspontot**! (Ha adná, azon a ponton legalább $3$ átló menne át, ami tiltott.)

Tehát a belső metszéspontok és a húszszög $4$ elemű csúcshalmazai között **bijekció** van! Számuk:
$$\binom{20}{4} = \frac{20 \cdot 19 \cdot 18 \cdot 17}{4 \cdot 3 \cdot 2 \cdot 1} = 5 \cdot 19 \cdot 3 \cdot 17 = \mathbf{4845}.$$
*(Kis értékek ellenőrzése: $n = 4$-re $\binom{4}{4} = 1$ metszéspont; $n = 5$-re $\binom{5}{4} = 5$ metszéspont az ötágú csillag belsejében. ✓)*

::: elmelet
**Elméleti háttér — geometriai bijekció és általános helyzet.**
Konvex $n$-szögben két átló pontosan akkor metszi egymást a sokszög belsejében, ha négy különböző végpontjuk a kerület mentén váltakozva helyezkedik el (AC és BD az ABCD négyszögben). Ezért minden $\binom{n}{4}$ csúcsnégyes pontosan egy belső metsző átlópárt ad. A „semelyik belső ponton sem megy át kettőnél több átló” feltétel pontosan azt garantálja, hogy nincs két átlópár, amely *ugyanabban* a pontban metszené egymást (szabályos páros sokszögekben, pl. szabályos $6$-szögben a $3$ főátló egy pontban metszi egymást, így ott kevesebb metszéspont van!).
:::

---

## 18. feladat

Egy jótündér elárulja nekünk, hogy a következő ötöslottó-húzáson nem lesz két szomszédos kihúzott szám. Legalább hány szelvényt kell vennünk, ha biztosan nyerni akarunk?

**Megoldás.**

**Legalább $\mathbf{\binom{86}{5} = 34\,826\,302}$ szelvényt kell vennünk.**

*(Értelmezés: A magyar ötöslottón az $\{1, 2, \dots, 90\}$ halmazból húznak ki $5$ különböző számot. A „biztosan nyerni akarunk” alatt az öttalálatos főnyeremény garantálását értjük: ehhez minden lehetséges, a jótündér által engedélyezett $5$-ös kombinációt meg kell játszanunk, hiszen bármelyik megtörténhet, és csak akkor nyerünk biztosan öttalálatost, ha a kihúzott ötös szerepel a szelvényeink között.)*

Számoljuk meg az $\{1, 2, \dots, 90\}$ halmaz olyan $5$ elemű $\{a_1, a_2, a_3, a_4, a_5\}$ részhalmazait ($a_1 < a_2 < a_3 < a_4 < a_5$), amelyekben nincs két szomszédos szám:
$$a_2 - a_1 \ge 2, \quad a_3 - a_2 \ge 2, \quad a_4 - a_3 \ge 2, \quad a_5 - a_4 \ge 2.$$

**1. módszer (összehúzó eltolásos bijekcióval):**
Definiáljuk az új számötöst az alábbi képlettel ($i = 1, 2, 3, 4, 5$):
$$b_i := a_i - (i - 1), \quad \text{azaz} \quad b_1 = a_1,\ b_2 = a_2 - 1,\ b_3 = a_3 - 2,\ b_4 = a_4 - 3,\ b_5 = a_5 - 4.$$
Ellenőrizzük a bijekció két irányát:
- Mivel $a_{i+1} - a_i \ge 2$, azért $b_{i+1} - b_i = (a_{i+1} - i) - (a_i - i + 1) = a_{i+1} - a_i - 1 \ge 1$, tehát $b_1 < b_2 < b_3 < b_4 < b_5$ **szigorúan növekvő**.
- A korlátok: $1 \le a_1 = b_1$ és $b_5 = a_5 - 4 \le 90 - 4 = 86$.
- Megfordítva: bármely $1 \le b_1 < b_2 < b_3 < b_4 < b_5 \le 86$ ötösből az $a_i := b_i + (i - 1)$ visszaállítás $1 \le a_1$ és $a_5 \le 86 + 4 = 90$ számokat ad, ahol $a_{i+1} - a_i = b_{i+1} - b_i + 1 \ge 2$.

Tehát pontosan annyi szomszédmentes lottóötös van, ahány $5$ elemű részhalmaza van az $\{1, 2, \dots, 86\}$ halmaznak:
$$\binom{86}{5} = \frac{86 \cdot 85 \cdot 84 \cdot 83 \cdot 82}{5 \cdot 4 \cdot 3 \cdot 2 \cdot 1} = 86 \cdot 17 \cdot 7 \cdot 83 \cdot 41 = \mathbf{34\,826\,302}.$$

**2. módszer („hézagok” és csillagok-vonalak segítségével):**
Az $5$ kihúzott szám a $90$ szám sorában $85$ ki nem húzott számot hagy meg. Ezeket a $85$ egyforma nem-kihúzott számot képzeljük el $85$ golyóként, amelyek között és két szélén $86$ lehetséges rés van. Hogy két kihúzott szám ne legyen szomszédos, az $5$ kihúzott számot (az elválasztó „kihúzott” jeleket) $5$ **különböző** résbe kell tennünk a $86$-ból: ez szintén $\binom{86}{5}$ lehetőség!

*(Összehasonlításképp: a teljes ötöslottó $\binom{90}{5} = 43\,949\,268$ szelvényből áll, a jótündér tehát kb. $9{,}1$ millió szelvényt spórolt meg nekünk.)*

::: elmelet
**Elméleti háttér — hézagos kiválasztás egyenes mentén.**
Az $\{1, 2, \dots, m\}$ halmaz olyan $k$ elemű részhalmazainak száma, amelyekben semelyik két elem nem szomszédos (vagy általánosabban bármely kettő különbsége legalább $d$), az eltolásos bijekcióval ($b_i = a_i - (d-1)(i-1)$):
$$\binom{m - (d - 1)(k - 1)}{k}.$$
$d = 2$-re (nincs szomszédos elem): $\binom{m - k + 1}{k}$. (Lásd még a 22. feladatot, ahol kör mentén kell ugyanezt alkalmazni!)
:::

---

## 19. feladat

Hány részre osztja a síkot $n$ általános helyzetű egyenes?

**Megoldás.**

**$\dfrac{n^2 + n + 2}{2} = \dfrac{n(n+1)}{2} + 1$ részre** (minden $n \ge 0$-ra).

*Mit jelent az „általános helyzet”?* Azt, hogy
1. nincs két párhuzamos egyenes (tehát bármely kettő metszi egymást), és
2. nincs három egy ponton átmenő egyenes (tehát bármely metszéspontban pontosan két egyenes találkozik).

Jelölje $R_n$ a sík részeinek (tartományainak) számát $n$ általános helyzetű egyenes esetén!

1. **Kezdőértékek megfigyelése:**
   - $n = 0$: nincs egyenes, az egész sík egyetlen tartomány: $R_0 = 1$.
   - $n = 1$: egy egyenes két félsíkra osztja a síkot: $R_1 = 2$.
   - $n = 2$: két metsző egyenes $4$ tartományra osztja a síkot: $R_2 = 4$.
   - $n = 3$: a háromszöget bezáró $3$ egyenes $7$ tartományt ad ($1$ belső háromszög + $6$ külső tartomány): $R_3 = 7$.

2. **Rekurzió felállítása ($n \ge 1$):**
   Tegyük fel, hogy már megrajzoltunk $n - 1$ általános helyzetű egyenest, amelyek $R_{n-1}$ tartományt hoztak létre, és most húzzuk be az $n$-edik egyenest ($e_n$)!
   - Az $e_n$ egyenes az előző $n - 1$ egyenes mindegyikét metszi (mert nincs párhuzamos), és ezek a metszéspontok mind különbözők (mert nincs három egy ponton átmenő egyenes).
   - A rajta lévő $n - 1$ különböző metszéspont az $e_n$ egyenest pontosan **$(n - 1) + 1 = n$ darab nyílt szakaszra/félegyenesre** bontja.
   - E $n$ darab szakasz mindegyike egy-egy meglévő tartomány belsejében halad végig két egyeneshatár között, és **pontosan két részre vágja azt a tartományt**, így mindegyik darab $1$-gyel növeli a tartományok számát! (Mivel $e_n$ egyenes, ugyanabba a konvex tartományba legfeljebb egyszer léphet be.)
   Így a tartományok számára teljesül a rekurzió:
   $$R_n = R_{n-1} + n \qquad (n \ge 1), \qquad R_0 = 1.$$

3. **Zárt képlet levezetése teleszkopikus összegzéssel:**
   Írjuk fel az $R_k - R_{k-1} = k$ egyenlőségeket $k = 1, 2, \dots, n$-re, és adjuk össze őket:
   $$R_n - R_0 = \sum_{k=1}^n (R_k - R_{k-1}) = 1 + 2 + \dots + n = \frac{n(n + 1)}{2}.$$
   Mivel $R_0 = 1$:
   $$R_n = 1 + \frac{n(n + 1)}{2} = \mathbf{\frac{n^2 + n + 2}{2}}.$$
   *(Ellenőrzés: $n = 0 \to 1$, $n = 1 \to 2$, $n = 2 \to 4$, $n = 3 \to 7$. ✓)*

::: elmelet
**Elméleti háttér — rekurzió, konvex tartományok és Euler-formula.**
Miért vág ketté minden szakasz pontosan egy korábbi tartományt? Mert az egyenesek által határolt tartományok félsíkok metszetei, így **konvexek**. Egy egyenes egy konvex tartományt nem metszhet kétszer (különben két belső pont közötti szakasza kimegy a tartományból, ami ellentmond a konvexitásnak).
*Kapcsolat a binomiális együtthatókkal:* $R_n = \binom{n}{0} + \binom{n}{1} + \binom{n}{2} = 1 + n + \frac{n(n-1)}{2}$. (Általánosabban, $d$-dimenziós térben $n$ általános helyzetű hipersík $\sum_{i=0}^d \binom{n}{i}$ tartományra osztja a teret — $3$D-ben $n$ sík $\binom{n}{0}+\binom{n}{1}+\binom{n}{2}+\binom{n}{3}$ részre!)
:::

---

## 20. feladat (házi feladat)

Egy 4 személyes kártyajátékban az 52 lapos francia kártya összes lapját kiosztják 4 játékos között (mindenki 13 lapot kap). Az erős lapok ebben a játékban az összes pikk és az ászok. Akkor erős a kezünk, ha legalább 4 erős kártyalapunk van. Hányféleképpen lehet erős kezünk?

**Megoldás.**

**$398\,234\,651\,920$ féleképpen.**

1. **Az erős és gyenge lapok megszámlálása (vigyázat az átfedésre!):**
   Az $52$ lapos francia kártyában $4$ szín van (pikk, kőr, káró, treff), mindegyikből $13$ lap, köztük $1$ ász.
   - Összes pikk: $13$ lap.
   - Összes ász: $4$ lap.
   - A **pikk ász** mindkét halmazba beletartozik, így nem szabad kétszer számolni!
   Ezért az erős lapok száma (logikai szita két halmazra):
   $$|\text{pikk} \cup \text{ász}| = 13 + 4 - 1 = \mathbf{16} \text{ erős lap}.$$
   A többi lap gyenge: $52 - 16 = \mathbf{36}$ gyenge lap.

2. **A 13 lapos kéz kiválasztása:**
   A saját kezünkbe kapott $13$ lap sorrendje nem számít, így összesen $\binom{52}{13} = 635\,013\,559\,600$ lehetséges kezünk lehet.
   Akkor erős a kezünk, ha a $13$ lap között **legalább $4$** erős lap van (azaz $4, 5, \dots, 13$ db erős lap, a többi $13 - k$ pedig a $36$ gyenge lap közül kerül ki).
   Közvetlenül felírva:
   $$N = \sum_{k=4}^{13} \binom{16}{k}\binom{36}{13 - k}.$$
   Sokkal gyorsabb azonban a **komplementerrel** számolni (a „rossz” kezekben $k = 0, 1, 2$ vagy $3$ erős lap van):
   $$N = \binom{52}{13} - \sum_{k=0}^{3} \binom{16}{k}\binom{36}{13 - k}.$$
   Számoljuk ki az egyes tagokat:
   - $\binom{52}{13} = 635\,013\,559\,600$,
   - $k = 0$: $\binom{16}{0}\binom{36}{13} = 1 \cdot 2\,310\,789\,600 = 2\,310\,789\,600$,
   - $k = 1$: $\binom{16}{1}\binom{36}{12} = 16 \cdot 1\,251\,677\,700 = 20\,026\,843\,200$,
   - $k = 2$: $\binom{16}{2}\binom{36}{11} = 120 \cdot 600\,805\,296 = 72\,096\,635\,520$,
   - $k = 3$: $\binom{16}{3}\binom{36}{10} = 560 \cdot 254\,186\,856 = 142\,344\,639\,360$.
   A gyenge kezek száma összesen: $236\,778\,907\,680$.
   Ezt kivonva az összes lehetséges kézből:
   $$N = 635\,013\,559\,600 - 236\,778\,907\,680 = \mathbf{398\,234\,651\,920}$$
   *(ez az összes kéz kb. $62{,}71\%$-a).*

::: elmelet
**Elméleti háttér — hipergeometrikus eloszlás (kétosztályú kiválasztás) és szita.**
Ha egy $N$ elemű halmaz $M$ „jó” és $N - M$ „rossz” elemből áll, akkor egy $n$ elemű részhalmazban pontosan $k$ jó elem $\binom{M}{k}\binom{N - M}{n - k}$-féleképpen fordulhat elő (a jók és a rosszak független választása). Mivel az osztályok száma fix ($13$), a $\sum_{k=0}^{13} \binom{16}{k}\binom{36}{13-k} = \binom{52}{13}$ Vandermonde-azonosság értelmében a komplementer számolással $10$ tag helyett csak $4$ tagot kell összegezni.
:::

---

## 21. feladat (házi feladat)

Egy boltban 7 féle sört árulnak. Hányféleképpen vásárolhatunk, ha **a)** pontosan 30-at, **b)** legfeljebb 30-at, **c)** pontosan 30-at, de mindegyikből legalább 1-et akarunk venni?

**Megoldás.**

Jelölje $x_1, x_2, \dots, x_7$ az egyes sörfajtákból vásárolt üvegek számát ($x_i \ge 0$ egészek). Mivel csak a darabszámok számítanak, ismétléses kombinációval dolgozunk.

### (a) Pontosan 30 sör: $\binom{36}{6} = 1\,947\,792$

Az $x_1 + x_2 + \dots + x_7 = 30$ ($x_i \ge 0$) egyenlet megoldásainak száma ($30$ csillag és $7 - 1 = 6$ elválasztó vonal):
$$\binom{30 + 7 - 1}{7 - 1} = \binom{36}{6} = \frac{36 \cdot 35 \cdot 34 \cdot 33 \cdot 32 \cdot 31}{720} = \mathbf{1\,947\,792}.$$

### (b) Legfeljebb 30 sör: $\binom{37}{7} = 10\,295\,472$

Most az $x_1 + x_2 + \dots + x_7 \le 30$ ($x_i \ge 0$) egyenlőtlenség megoldásait keressük ($0$ darab sör vétele is megengedett).
Vezessünk be egy 8., **„meg nem vett sör” (hiány-) változót**:
$$x_8 := 30 - (x_1 + x_2 + \dots + x_7) \ge 0.$$
Ekkor az eredeti egyenlőtlenség minden $(x_1, \dots, x_7)$ megoldása pontosan egy
$$x_1 + x_2 + \dots + x_7 + x_8 = 30, \qquad x_i \ge 0$$
egyenletmegoldásnak felel meg (és viszont, az $x_8$ elhagyásával). Így a lehetőségek száma $30$ csillag és $8 - 1 = 7$ elválasztó vonal sorrendje:
$$\binom{30 + 8 - 1}{8 - 1} = \binom{37}{7} = \frac{37 \cdot 36 \cdot 35 \cdot 34 \cdot 33 \cdot 32 \cdot 31}{5040} = \mathbf{10\,295\,472}.$$
*(Összhang a hokiütő-azonossággal: $\sum_{k=0}^{30} \binom{k + 6}{6} = \binom{37}{7}$.)*

### (c) Pontosan 30 sör, mindegyikből legalább 1: $\binom{29}{6} = 475\,020$

Most $x_1 + \dots + x_7 = 30$ úgy, hogy $x_i \ge 1$ minden $i = 1, \dots, 7$-re.
Tegyünk be előre a kosárba mind a $7$ fajtából $1$-$1$ kötelező sört! Ezután még $30 - 7 = 23$ sört kell szabadon választanunk, korlátozás nélkül. Formálisan az $y_i := x_i - 1 \ge 0$ változókkal:
$$y_1 + y_2 + \dots + y_7 = 23, \qquad y_i \ge 0.$$
Ennek megoldásszáma ($23$ csillag és $6$ vonal, vagy másképp: $30$ sör közötti $29$ résből $6$ elválasztóhely kiválasztása):
$$\binom{23 + 7 - 1}{7 - 1} = \binom{29}{6} = \frac{29 \cdot 28 \cdot 27 \cdot 26 \cdot 25 \cdot 24}{720} = \mathbf{475\,020}.$$

::: elmelet
**Elméleti háttér — változócsere lineáris diofantoszi egyenlőtlenségekben.**
Az $x_1 + \dots + x_n = k$ ($x_i \ge 0$) egyenlet $\binom{k+n-1}{n-1}$ alapképlete két standard átalakítással szinte minden korlátos összegfeladatot megold:
1. **Alsó korlát ($x_i \ge c_i$):** Az $y_i = x_i - c_i \ge 0$ eltolás az összeget $k - \sum c_i$-re csökkenti (válasz: $\binom{k - \sum c_i + n - 1}{n - 1}$, ha $k \ge \sum c_i$).
2. **Felső összegkorlát ($\sum_{i=1}^n x_i \le k$):** Egy pótlólagos $x_{n+1} = k - \sum_{i=1}^n x_i \ge 0$ „kuka/hiány” változó egyenletté alakítja az egyenlőtlenséget eggyel több változóban ($\binom{k+n}{n}$).
:::

---

## 22. feladat (házi feladat)

Egy 12-szögnek hányféleképpen tudjuk 4 csúcsát kiválasztani, ha nem választhatunk szomszédos csúcsokat?

**Megoldás.**

**$105$ féleképpen.**

Számozzuk meg a $12$-szög csúcsait a kerület mentén $1, 2, \dots, 12$-vel! A feladat nehezítése a 18. feladathoz képest az, hogy a csúcsok **körben** állnak: az $1$-es és a $12$-es csúcs is szomszédos egymással.

A 18. feladatból (lásd ottani elmélet) már tudjuk, hogy egy *egyenes vonal* mentén sorakozó $m$ pontból $k$ darab páronként nem szomszédos pontot $\binom{m - k + 1}{k}$-féleképpen választhatunk ki.

Bontsuk a keresett $4$-elemű részhalmazokat két egymást kizáró esetre az **$1$-es csúcs** szereplése szerint („vágjuk fel a kört” az $1$-es csúcsnál):
1. **Ha az $1$-es csúcsot KIVÁLASZTJUK ($1 \in A$):**
   Mivel nem választhatunk szomszédos csúcsokat, az $1$-es két szomszédja — a $2$-es és a $12$-es — automatikusan kiesik. A maradék $3$ csúcsot tehát a $\{3, 4, 5, 6, 7, 8, 9, 10, 11\}$ sorozatból ($m = 9$ pontból álló egyenesből!) kell kiválasztanunk úgy, hogy ne legyen köztük két szomszédos (a $3$-as és a $11$-es között már nincs él az egyenesen, hiszen $1, 2, 12$-vel el vannak választva!). Így:
   $$\binom{9 - 3 + 1}{3} = \binom{7}{3} = \frac{7 \cdot 6 \cdot 5}{6} = 35 \text{ lehetőség}.$$
2. **Ha az $1$-es csúcsot NEM VÁLASZTJUK KI ($1 \notin A$):**
   Ekkor mind a $4$ csúcsot a $\{2, 3, \dots, 12\}$ sorozatból ($m = 11$ pontból álló egyenesből!) kell kiválasztanunk szomszédosak nélkül (a $2$-es és a $12$-es itt sem szomszédos, mert köztük a tiltott $1$-es áll!). Így:
   $$\binom{11 - 4 + 1}{4} = \binom{8}{4} = \frac{8 \cdot 7 \cdot 6 \cdot 5}{24} = 70 \text{ lehetőség}.$$

A két diszjunkt eset összege:
$$35 + 70 = \mathbf{105}.$$

*(Ellenőrzés az általános képlettel — lásd alább: $\frac{12}{12 - 4}\binom{12 - 4}{4} = \frac{12}{8}\binom{8}{4} = \frac{3}{2} \cdot 70 = 105$. ✓)*

::: elmelet
**Elméleti háttér — körből egyenes esetszétválasztással és a zárt képlet.**
Egy $n$ csúcsú körből $k$ páronként nem szomszédos csúcs kiválasztásának száma ($n \ge 2k$ esetén):
$$\binom{n - k - 1}{k - 1} + \binom{n - k}{k} = \frac{n}{n - k}\binom{n - k}{k}.$$
*Bizonyítás:* A fenti két eset összege:
$$\binom{n - k - 1}{k - 1} + \binom{n - k}{k} = \frac{(n - k - 1)!}{(k - 1)!(n - 2k)!} + \frac{(n - k)!}{k!(n - 2k)!} = \frac{(n - k - 1)!}{k!(n - 2k)!}\big(k + (n - k)\big) = \frac{n}{n - k}\binom{n - k}{k}. \ \blacksquare$$
*(Közvetlen értelmezése: $n - k$ darab „üres” hely és $k$ kiválasztott csúcs körben $n$-féleképpen forgatható el, vagy egy rögzített pont és blokkok kombinálásával is adódik.)*
:::

# Kombinatorika 1 – 2. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Teljes indukció:** Legyen $P(n)$ minden $n \ge n_0$ egész számra megfogalmazott állítás. Ha
  1. $P(n_0)$ igaz (**alapeset / bázislépés**), és
  2. minden $n \ge n_0$-ra a $P(n)$ feltevésből (**indukciós feltevés**) következik $P(n + 1)$ (**indukciós lépés**),
  akkor $P(n)$ minden $n \ge n_0$ egészre igaz.
- **Teleszkopikus összeg:** Ha egy sorozat tagjai felírhatók $a_i = b_{i+1} - b_i$ (vagy $b_i - b_{i+1}$) különbségként, akkor $\sum_{i=1}^n (b_{i+1} - b_i) = b_{n+1} - b_1$, mert a közbenső tagok páronként kiejtik egymást.
- **Skatulyaelv (Dirichlet-elv):**
  - *Alapalak:* Ha $n + 1$ (vagy több) golyót helyezünk el $n$ skatulyában, akkor van olyan skatulya, amelybe legalább $2$ golyó kerül.
  - *Általános alak:* Ha $N$ golyót helyezünk el $k$ skatulyában, akkor van olyan skatulya, amelybe legalább $\lceil N/k \rceil$ golyó kerül (ha $N > m \cdot k$, akkor legalább $m + 1$ golyó).
- **Kettős leszámlálás:** Egy azonosság igazolására keresünk egy olyan véges $S$ halmazt, amelynek elemszámát két különböző módon (pl. eltérő választási sorrenddel vagy paraméter szerinti osztályozással) számoljuk meg: az így kapott két kifejezés szükségképpen egyenlő.
- **Nevezetes binomiális azonosságok:**
  - Szimmetria: $\binom{n}{k} = \binom{n}{n-k}$.
  - Bizottság–elnök (beszívási) azonosság: $k\binom{n}{k} = n\binom{n-1}{k-1}$.
  - Pascal-azonosság: $\binom{n}{k} + \binom{n}{k+1} = \binom{n+1}{k+1}$.
  - Hokiütő-azonosság: $\sum_{m=k}^n \binom{m}{k} = \binom{n+1}{k+1}$.
  - Vandermonde-azonosság: $\sum_{i=0}^k \binom{n}{i}\binom{m}{k-i} = \binom{n+m}{k}$.

---

## 23. feladat

Néhány feladat, hogy emlékezzünk a teljes indukcióra. *Az első ötre érdemes fejből emlékezni!*

a) $\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$; b) $\sum_{i=1}^{n} i^2 = \frac{n(n+1)(2n+1)}{6}$.

c) $\sum_{i=1}^{n} i^3 = \left(\frac{n(n+1)}{2}\right)^2$, azaz $1^3 + 2^3 + \dots + n^3 = (1 + 2 + \dots + n)^2$.

d) $\sum_{i=1}^{n} 2i = n(n+1)$, azaz $2 + 4 + \dots + 2n = n(n+1)$; e) $\sum_{i=1}^{n} (2i - 1) = n^2$, azaz $1 + 3 + \dots + (2n - 1) = n^2$.

f) $\sum_{i=1}^{n} \frac{1}{i(i+1)} = \frac{n}{n+1}$, azaz $\frac{1}{1\cdot 2} + \frac{1}{2 \cdot 3} + \frac{1}{3 \cdot 4} + \dots + \frac{1}{n(n+1)} = \frac{n}{n+1}$.

g) $\sum_{k=1}^{n} k(k+1) = \frac{n(n+1)(n+2)}{3}$, azaz $1 \cdot 2 + 2 \cdot 3 + 3 \cdot 4 + \dots + n(n+1) = \frac{n(n+1)(n+2)}{3}$; h) $\sum_{k=1}^{n} k(k!) = (n+1)! - 1$.

**Megoldás.**

Mind a nyolc azonosságot $n \ge 1$ szerinti **teljes indukcióval** igazoljuk (ahol különösen tanulságos, ott a teleszkopikus vagy kombinatorikus bizonyítást is bemutatjuk). Az indukciós lépésben mindenhol felírjuk a bal oldalt $n + 1$-re mint $\sum_{i=1}^{n+1} a_i = \left(\sum_{i=1}^n a_i\right) + a_{n+1}$, majd behelyettesítjük az indukciós feltevést.

### (a) $\sum_{i=1}^n i = \frac{n(n+1)}{2}$
- *Alapeset ($n = 1$):* Bal oldal: $1$. Jobb oldal: $\frac{1 \cdot 2}{2} = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):* Tegyük fel, hogy $\sum_{i=1}^n i = \frac{n(n+1)}{2}$. Ekkor:
  $$\sum_{i=1}^{n+1} i = \left(\sum_{i=1}^n i\right) + (n + 1) = \frac{n(n + 1)}{2} + (n + 1) = (n + 1)\left(\frac{n}{2} + 1\right) = \frac{(n + 1)(n + 2)}{2},$$
  ami pontosan a képlet $(n + 1)$-re. $\blacksquare$

### (b) $\sum_{i=1}^n i^2 = \frac{n(n+1)(2n+1)}{6}$
- *Alapeset ($n = 1$):* Bal oldal: $1^2 = 1$. Jobb oldal: $\frac{1 \cdot 2 \cdot 3}{6} = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):* Az indukciós feltevés szerint:
  $$\begin{aligned}
  \sum_{i=1}^{n+1} i^2 &= \frac{n(n+1)(2n+1)}{6} + (n+1)^2 = \frac{(n+1)\big[n(2n+1) + 6(n+1)\big]}{6} \\
  &= \frac{(n+1)(2n^2 + 7n + 6)}{6}.
  \end{aligned}$$
  Bontsuk szorzattá a másodfokú polinomot! Mivel $2n^2 + 7n + 6 = 2n^2 + 4n + 3n + 6 = 2n(n+2) + 3(n+2) = (n+2)(2n+3)$:
  $$\sum_{i=1}^{n+1} i^2 = \frac{(n+1)(n+2)(2n+3)}{6} = \frac{(n+1)\big((n+1)+1\big)\big(2(n+1)+1\big)}{6}. \ \blacksquare$$

### (c) $\sum_{i=1}^n i^3 = \left(\frac{n(n+1)}{2}\right)^2$
- *Alapeset ($n = 1$):* Bal oldal: $1^3 = 1$. Jobb oldal: $\left(\frac{1 \cdot 2}{2}\right)^2 = 1^2 = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):*
  $$\begin{aligned}
  \sum_{i=1}^{n+1} i^3 &= \frac{n^2(n+1)^2}{4} + (n+1)^3 = \frac{(n+1)^2\big[n^2 + 4(n+1)\big]}{4} \\
  &= \frac{(n+1)^2(n^2 + 4n + 4)}{4} = \frac{(n+1)^2(n+2)^2}{4} = \left(\frac{(n+1)(n+2)}{2}\right)^2. \ \blacksquare
  \end{aligned}$$

### (d) $\sum_{i=1}^n 2i = n(n+1)$
- *Alapeset ($n = 1$):* Bal oldal: $2 \cdot 1 = 2$. Jobb oldal: $1 \cdot 2 = 2$. Igaz.
- *Indukciós lépés ($n \to n + 1$):*
  $$\sum_{i=1}^{n+1} 2i = n(n + 1) + 2(n + 1) = (n + 1)(n + 2). \ \blacksquare$$
*(Megjegyzés: az a) részből közvetlenül is adódik: $\sum_{i=1}^n 2i = 2\sum_{i=1}^n i = 2 \cdot \frac{n(n+1)}{2} = n(n+1)$.)*

### (e) $\sum_{i=1}^n (2i - 1) = n^2$
- *Alapeset ($n = 1$):* Bal oldal: $2 \cdot 1 - 1 = 1$. Jobb oldal: $1^2 = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):* Az $(n+1)$-edik páratlan szám $2(n+1) - 1 = 2n + 1$, így:
  $$\sum_{i=1}^{n+1} (2i - 1) = n^2 + (2n + 1) = (n + 1)^2. \ \blacksquare$$
*(Szemléletesen: egy $n \times n$-es négyzethez alulról és jobbról hozzáillesztve egy $2n + 1$ egységből álló L-alakú „szegélyt”, éppen az $(n+1) \times (n+1)$-es négyzetet kapjuk!)*

### (f) $\sum_{i=1}^n \frac{1}{i(i+1)} = \frac{n}{n+1}$
- *Alapeset ($n = 1$):* Bal oldal: $\frac{1}{1 \cdot 2} = \frac{1}{2}$. Jobb oldal: $\frac{1}{1+1} = \frac{1}{2}$. Igaz.
- *Indukciós lépés ($n \to n + 1$):*
  $$\sum_{i=1}^{n+1} \frac{1}{i(i+1)} = \frac{n}{n+1} + \frac{1}{(n+1)(n+2)} = \frac{n(n+2) + 1}{(n+1)(n+2)} = \frac{n^2 + 2n + 1}{(n+1)(n+2)} = \frac{(n+1)^2}{(n+1)(n+2)} = \frac{n+1}{n+2}. \ \blacksquare$$
- *Teleszkopikus bizonyítás (indukció nélkül):* Mivel $\frac{1}{i(i+1)} = \frac{1}{i} - \frac{1}{i+1}$, a szomszédos tagok kiejtik egymást:
  $$\sum_{i=1}^n \left(\frac{1}{i} - \frac{1}{i+1}\right) = \left(1 - \frac{1}{2}\right) + \left(\frac{1}{2} - \frac{1}{3}\right) + \dots + \left(\frac{1}{n} - \frac{1}{n+1}\right) = 1 - \frac{1}{n+1} = \frac{n}{n+1}.$$

### (g) $\sum_{k=1}^n k(k+1) = \frac{n(n+1)(n+2)}{3}$
- *Alapeset ($n = 1$):* Bal oldal: $1 \cdot 2 = 2$. Jobb oldal: $\frac{1 \cdot 2 \cdot 3}{3} = 2$. Igaz.
- *Indukciós lépés ($n \to n + 1$):*
  $$\sum_{k=1}^{n+1} k(k+1) = \frac{n(n+1)(n+2)}{3} + (n+1)(n+2) = (n+1)(n+2)\left(\frac{n}{3} + 1\right) = \frac{(n+1)(n+2)(n+3)}{3}. \ \blacksquare$$
*(Teleszkopikusan is: $k(k+1) = \frac{k(k+1)(k+2) - (k-1)k(k+1)}{3}$, vagy a hokiütő-azonossággal: $2\sum_{k=1}^n \binom{k+1}{2} = 2\binom{n+2}{3}$.)*

### (h) $\sum_{k=1}^n k(k!) = (n+1)! - 1$
- *Alapeset ($n = 1$):* Bal oldal: $1 \cdot 1! = 1$. Jobb oldal: $(1+1)! - 1 = 2 - 1 = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):*
  $$\sum_{k=1}^{n+1} k(k!) = \big((n+1)! - 1\big) + (n+1)\cdot (n+1)! = \big(1 + (n+1)\big)(n+1)! - 1 = (n+2)(n+1)! - 1 = (n+2)! - 1. \ \blacksquare$$
- *Teleszkopikus bizonyítás:* Mivel $k \cdot k! = ((k + 1) - 1)k! = (k + 1)! - k!$, az összeg azonnal teleszkopál:
  $$\sum_{k=1}^n \big((k+1)! - k!\big) = (n+1)! - 1! = (n+1)! - 1.$$

::: elmelet
**Elméleti háttér — teljes indukció és a véges differenciák (teleszkopálás).**
1. A teljes indukció a természetes számok jólrendezési tulajdonságán alapszik: ha egy állítás hamis lenne valamely $n$-re, akkor létezne egy *legkisebb* olyan $m$ egész, amelyre hamis. Az alapeset kizárja $m = n_0$-t, az indukciós lépés pedig kizárja $m > n_0$-t (hiszen ha $m - 1$-re igaz, akkor $m$-re is igaznak kellene lennie).
2. Összegképleteknél a teleszkopálás ($a_k = b_{k+1} - b_k$) valójában a határozott integrálás diszkrét megfelelője: ahhoz, hogy $\sum_{k=1}^n a_k = b_{n+1} - b_1$ teljesüljön, pontosan $b_{k+1} - b_k = a_k$ kell legyen — ami nem más, mint az indukciós lépés algebrája!
:::

---

## 24. feladat

Legalább hány diáknak kell egy osztályba járnia ahhoz, hogy biztosan legyen

a) olyan hónap, amelyben legalább 4 születésnap van? b) legalább két olyan hónap, amelyekben legalább 2 születésnap van?

**Megoldás.**

### (a) Legalább 4 születésnap egy hónapban: $37$ diák

Az év $12$ hónapja alkotja a $12$ skatulyát, a diákok születésnapjai pedig a golyók.
- **36 diák még nem elég (ellenpélda):** Ha pontosan $36$ diák jár az osztályba, előfordulhat, hogy az év minden hónapjában pontosan $3$-$3$ diák született ($12 \cdot 3 = 36$). Ekkor *egyetlen* hónapban sincs legalább $4$ születésnap.
- **37 diák már biztosan elég (skatulyaelv):** Ha legalább $37$ diák van, és feltesszük indirekt, hogy mind a $12$ hónapban legfeljebb $3$ születésnap van, akkor a diákok száma legfeljebb $12 \cdot 3 = 36$ lehetne — ellentmondás! (Az általános skatulyaelv szerint $\lceil 37 / 12 \rceil = 4$.)

Tehát legalább **$37$ diáknak** kell az osztályba járnia.

### (b) Legalább két hónap, amelyekben legalább 2 születésnap van: nincs ilyen létszám

**Nincs olyan véges osztálylétszám, amely ezt biztosítaná.**

*Indoklás:* A „biztosan legyen” azt követeli, hogy a kívánt esemény *minden lehetséges* születésnap-eloszlás mellett teljesüljön — vagyis a legrosszabb esetben is. Azonban bármekkora $N \ge 1$ létszám esetén előfordulhat az a szélsőséges eset, hogy **minden diák ugyanabban a hónapban** (például januárban) született! Ekkor a többi $11$ hónapban $0$ születésnap van, tehát *csak egyetlen* hónapban van legalább $2$ születésnap (legalább kettőben nincs).

::: elmelet
**Elméleti háttér — a skatulyaelv és az „optimális legrosszabb eset”.**
A „legalább hány objektum kell, hogy *biztosan* teljesüljön a $P$ tulajdonság?” kérdés megválaszolásához mindig két lépés szükséges:
1. *Alsó korlát (konstrukció):* Mutatunk egy olyan megoszlást $N - 1$ objektumra, ahol $P$ **nem** teljesül.
2. *Felső korlát (bizonyítás):* Belátjuk, hogy $N$ objektumnál $P$ **már nem kerülhető el**.
Ha minden akármilyen nagy $N$-re létezik $P$-t sértő megoszlás (mint a b) részben az egyetlen hónapba zsúfolás), akkor a feladatnak nincs megoldása. (Az a) rész képlete általánosan $k$ hónapba $m$ egybeeséshez: $(m - 1)k + 1$.)
:::

---

## 25. feladat

Egy dobozban 15 piros, 25 sárga és 40 zöld golyó található. Becsukott szemmel legalább hány golyót kell kihúznunk ahhoz, hogy biztosan legyen a kihúzottak között

a) sárga golyó? b) három különböző színű golyó? c) három azonos színű golyó? d) húsz azonos színű golyó? e) két közvetlenül egymás után kihúzott zöld golyó?

**Megoldás.**

A dobozban $15$ piros (P), $25$ sárga (S) és $40$ zöld (Z) golyó van (összesen $80$ golyó). Becsukott szemmel, visszatevés nélkül húzunk; minden kérdésnél megkeressük a **leghosszabb olyan húzássorozatot, amelyben a kívánt feltétel még NEM teljesül**, majd ehhez hozzáadunk $1$-et!

### (a) Sárga golyó: $56$
- *Legrosszabb eset:* Először kihúzzuk az összes nem-sárga golyót, vagyis mind a $15$ pirosat és mind a $40$ zöldet — ez $15 + 40 = 55$ golyó sárga nélkül.
- A következő, **$56.$** golyó már biztosan sárga lesz, hiszen a dobozban már csak sárga golyók maradtak.
- **Válasz:** **$56$** golyó.

### (b) Három különböző színű golyó: $66$
- *Legrosszabb eset:* Először csak a két *legnagyobb* létszámú színből húzunk — így legfeljebb $40$ zöldet és $25$ sárgát húzhatunk ki úgy, hogy piros még egy sincs köztük ($40 + 25 = 65$ golyó).
- A **$66.$** golyó csak piros lehet, így ekkor már mindhárom szín szerepel.
- **Válasz:** **$66$** golyó. *(Gyakori hiba a kisebb színeket összeadni: a legrosszabb esethez mindig a két legnagyobb színosztályt kell kimeríteni!)*

### (c) Három azonos színű golyó: $7$
- *Legrosszabb eset:* Mindhárom színből legfeljebb $2$-$2$ golyót húzunk ki: $2 + 2 + 2 = 6$ golyó úgy, hogy egyik színből sincs $3$.
- A **$7.$** golyó a skatulyaelv szerint valamelyik $2$-es csoportot $3$-ra egészíti ki.
- **Válasz:** **$7$** golyó.

### (d) Húsz azonos színű golyó: $54$
- *Legrosszabb eset:* Mindegyik színből megpróbálunk minél többet, de $20$-nál kevesebbet kihúzni:
  - pirosból összesen csak $15$ van (még $19$-et sem tudunk belőle húzni, csak mind a $15$-öt),
  - sárgából legfeljebb $19$-et,
  - zöldből legfeljebb $19$-et.
  Így legfeljebb $15 + 19 + 19 = 53$ golyó húzható ki úgy, hogy egyik színből sincs $20$ darab.
- A **$54.$** golyó már csak sárga vagy zöld lehet (piros elfogyott), így valamelyikből meglesz a $20.$ darab!
- **Válasz:** **$54$** golyó.

### (e) Két közvetlenül egymás után kihúzott zöld golyó: nem biztosítható
- **Nem biztosítható** (semmilyen húzásszámnál, még mind a $80$ golyót kihúzva sem)!
- *Indoklás:* A nem-zöld golyók száma $15 + 25 = 40$, a zöld golyók száma szintén $40$. Így akár mind a $80$ golyót kihúzhatjuk úgy, hogy pontosan felváltva következik egy zöld és egy nem-zöld golyó:
  $$\text{Z, N, Z, N, Z, N, \dots, Z, N}$$
  ($40$ pár). Ebben a teljes $80$ hosszúságú sorozatban semelyik két zöld golyó nem áll közvetlenül egymás után!

::: elmelet
**Elméleti háttér — az „elkerülő” konstrukció és a kapacitáskorlátos skatulyaelv.**
Ha $c_1, c_2, \dots, c_r$ darab golyónk van $r$ színből, és az a cél, hogy az $i$-edik színből legyen legalább $k_i$ darab valamelyiknél, akkor a legrosszabb esetben minden színből $\min(c_i, k_i - 1)$ golyót húzhatunk ki — így a minimálisan szükséges húzások száma:
$$1 + \sum_{i=1}^r \min(c_i, k_i - 1).$$
A d) rész pontosan ennek a kapacitáskorlátos skatulyaelvnek a példája ($\min(15, 19) = 15$!). Ha pedig a feltétel nem a kihúzott *halmazra*, hanem a húzás *sorrendjére* vonatkozik (mint az e) részben), az elkerülés kérdése egy sorozat-konstrukcióra vezet.
:::

---

## 26. feladat

a) Egy $10 \times 10$ méteres kertbe szeretnénk minél több gyümölcsfát ültetni oly módon, hogy bármely kettő távolsága legalább 5 m legyen. Hányat ültethetünk bele?

b) Egy $7 \times 7$ méteres kertbe szeretnénk minél több ribizlibokrot ültetni oly módon, hogy bármely kettő távolsága legalább 1 m legyen. Hányat ültethetünk bele? [Kivételes eset: Nem kell igazolni a megoldást, elég a helyes válasz!]

**Megoldás.**

*(Megjegyzés: A fák és bokrok pontszerűek, és a kert határára/sarkaira is ültethetünk.)*

### (a) $10 \times 10\text{ m}$-es kert, min. $5\text{ m}$ távolság: $9$ fa

Két lépésből áll a teljes bizonyítás: egy alsó becslésből (konstrukció $9$ fára) és egy felső becslésből (miért nem lehet $10$ vagy több).

1. **Konstrukció $9$ fára:**
   Helyezzük a fákat a $(0,0)$ és $(10,10)$ közötti $5\text{ m}$-es négyzetrács $3 \times 3 = 9$ rácspontjára:
   $$\{0, 5, 10\} \times \{0, 5, 10\}.$$
   Mivel két különböző rácspont koordinátái közül legalább az egyik legalább $5$-tel különbözik, bármely két fa távolsága legalább $5\text{ m}$!
2. **Felső becslés (több mint $9$ nem fér el):**
   Osszuk fel a $10 \times 10$-es négyzetet $3 \times 3 = 9$ darab egybevágó, $\frac{10}{3} \times \frac{10}{3}$ méteres kis négyzetre (a közös éleken lévő pontokat tetszőlegesen rendeljük az egyik szomszédos kis négyzethez).
   Bármely két pont távolsága ugyanabban a zárt $\frac{10}{3} \times \frac{10}{3}$-as négyzetben legfeljebb a kis négyzet átlója:
   $$d_{\max} = \frac{10}{3}\sqrt{2} = \sqrt{\frac{200}{9}} \approx 4{,}714\text{ m} < \sqrt{\frac{225}{9}} = 5\text{ m}.$$
   Mivel minden kis négyzet átmérője szigorúan kisebb $5\text{ m}$-nél, egy kis négyzetbe **legfeljebb $1$ fa** kerülhet!
   Ha legalább $10$ fát ültetnénk a $9$ kis négyzetbe, a skatulyaelv szerint valamelyik kis négyzetbe legalább $2$ fa jutna, amelyek távolsága $< 5\text{ m}$ lenne — ellentmondás!

Tehát legfeljebb **$9$ gyümölcsfa** ültethető el.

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

### (b) $7 \times 7\text{ m}$-es kert, min. $1\text{ m}$ távolság: $68$ bokor

A feladat megengedi, hogy bizonyítás nélkül adjuk meg a helyes számot: a válasz **$68$ bokor**.

*Miért több ez, mint a naiv négyzetrács ($8 \times 8 = 64$)?*
A síkon a körök legsűrűbb elhelyezése nem a négyzetrács, hanem a **szabályos háromszögrács** (méhsejtrács)!
- Vegyünk vízszintes sorokat $\frac{\sqrt{3}}{2} \approx 0{,}8660\text{ m}$ sorközzel: $y_j = j \cdot \frac{\sqrt{3}}{2}$ ($j = 0, 1, \dots, 8$).
- Mivel $8 \cdot \frac{\sqrt{3}}{2} = 4\sqrt{3} = \sqrt{48} < \sqrt{49} = 7$, pontosan **$9$ sor** fér el a $[0, 7]$ magasságban!
- A páros indexű sorokba ($j = 0, 2, 4, 6, 8$ — ez **$5$ sor**) az $x \in \{0, 1, 2, 3, 4, 5, 6, 7\}$ helyekre **$8$-$8$ bokrot** ültetünk.
- A páratlan indexű sorokba ($j = 1, 3, 5, 7$ — ez **$4$ sor**) az $x \in \{0{,}5,\ 1{,}5,\ \dots,\ 6{,}5\}$ eltolt helyekre **$7$-$7$ bokrot** ültetünk.

Ellenőrizzük a távolságokat:
- Egy soron belül két szomszédos bokor távolsága $1\text{ m}$.
- Szomszédos sorokban a legközelebbi bokrok távolsága $\sqrt{\left(\frac{1}{2}\right)^2 + \left(\frac{\sqrt{3}}{2}\right)^2} = \sqrt{\frac{1}{4} + \frac{3}{4}} = 1\text{ m}$.
- Másodszomszédos sorok távolsága $\sqrt{3} \approx 1{,}732 > 1\text{ m}$.
Összes bokorszám:
$$5 \cdot 8 + 4 \cdot 7 = 40 + 28 = \mathbf{68}.$$
*(Ismert, de nehéz geometriai pakolási eredmény, hogy $69$ bokor már nem helyezhető el ebben a négyzetben — ezért nem kéri a feladat a bizonyítást!)*

::: elmelet
**Elméleti háttér — geometriai skatulyaelv és átmérő.**
Egy zárt $D \subset \mathbb{R}^2$ síkidom **átmérője** $\operatorname{diam}(D) := \sup_{P, Q \in D} |PQ|$ (egy $a$ oldalú négyzetnél $a\sqrt{2}$). Ha a céltartományt lefedjük $k$ darab olyan zárt résszel, amelyek átmérője szigorúan kisebb $d$-nél (vagy ha a pontok csak nyílt/félig nyílt módon eshetnek bele, $\le d$), akkor legfeljebb $k$ pont helyezhető el legalább $d$ páronkénti távolsággal.
:::

---

## 27. feladat

Lásd be a következő binomiális együtthatókkal kapcsolatos azonosságokat:

a) $\binom{n}{k} = \binom{n}{n-k}$; b) $\binom{n}{k} = \frac{n}{k}\binom{n-1}{k-1}$; c) $\binom{n}{k} + \binom{n}{k+1} = \binom{n+1}{k+1}$; d) $\binom{n}{m}\binom{m}{k} = \binom{n}{k}\binom{n-k}{m-k}$.

**Megoldás.**

Mind a négy azonosságot **kettős leszámlálással** (kombinatorikusan) igazoljuk egy $n$ (illetve $n+1$) elemű $S$ alaphalmazon, és mindenhol feltüntetjük az algebrai ellenőrzést is!

### (a) Szimmetria: $\binom{n}{k} = \binom{n}{n-k}$ ($0 \le k \le n$)
- *Kombinatorikus bizonyítás:* Az $S$ ($|S| = n$) halmaz minden $A$ ($|A| = k$) részhalmazához rendeljük hozzá a komplementerét, az $S \setminus A$ ($|S \setminus A| = n - k$) részhalmazt! Mivel $S \setminus (S \setminus A) = A$, ez **bijekció** az $n$ elemű halmaz $k$ elemű részhalmazai és $(n - k)$ elemű részhalmazai között. Tehát pontosan ugyanannyi van belőlük. $\blacksquare$
- *Algebrai ellenőrzés:* $\binom{n}{n-k} = \frac{n!}{(n-k)!(n - (n-k))!} = \frac{n!}{(n-k)!\,k!} = \binom{n}{k}$.

### (b) Bizottság és elnök: $\binom{n}{k} = \frac{n}{k}\binom{n-1}{k-1}$ ($1 \le k \le n$)
Szorozzuk meg mindkét oldalt $k$-val, így az egész együtthatós $k\binom{n}{k} = n\binom{n-1}{k-1}$ egyenlőséget igazoljuk!
- *Kombinatorikus bizonyítás:* Egy $n$ fős társaságból válasszunk ki egy $k$ fős bizottságot, és a bizottságból egy **elnököt** (azaz egy $(B, e)$ párt, ahol $B \subseteq S$, $|B| = k$ és $e \in B$):
  1. **Előbb a bizottság, majd az elnök:** A $k$ fős bizottságot $\binom{n}{k}$-féleképpen választjuk, utána a $k$ tagból $k$-féleképpen jelöljük ki az elnököt: **$k\binom{n}{k}$**.
  2. **Előbb az elnök, majd a maradék bizottsági tagok:** Az elnököt az $n$ ember közül $n$-féleképpen választjuk ki, a maradék $k - 1$ bizottsági helyet pedig a többi $n - 1$ emberből $\binom{n-1}{k-1}$-féleképpen töltjük fel: **$n\binom{n-1}{k-1}$**.
  Mindkét számolás ugyanazt a halmazt adja, így $k\binom{n}{k} = n\binom{n-1}{k-1}$. Végül $k \ge 1$-gyel átosztva megkapjuk a kívánt képletet. $\blacksquare$
- *Algebrai ellenőrzés:* $\frac{n}{k}\binom{n-1}{k-1} = \frac{n}{k} \cdot \frac{(n-1)!}{(k-1)!(n-k)!} = \frac{n!}{k!(n-k)!} = \binom{n}{k}$.

### (c) Pascal-azonosság: $\binom{n}{k} + \binom{n}{k+1} = \binom{n+1}{k+1}$ ($0 \le k \le n - 1$, illetve kiterjesztve minden $k \in \mathbb{Z}$-re)
- *Kombinatorikus bizonyítás:* Tekintsünk egy $n + 1$ elemű $S' = \{x_1, \dots, x_n, x_{n+1}\}$ halmazt, és számoljuk meg a $(k + 1)$ elemű részhalmazait!
  - Egyrészt közvetlenül **$\binom{n+1}{k+1}$** ilyen részhalmaz van.
  - Másrészt osztályozzuk ezeket a $(k + 1)$ elemű $A \subseteq S'$ részhalmazokat aszerint, hogy tartalmazzák-e a kitüntetett $x_{n+1}$ elemet:
    1. *Ha $x_{n+1} \in A$:* Ekkor $A$-ban az $x_{n+1}$ mellé még $k$ elemet kell választanunk a maradék $n$ elemből ($x_1, \dots, x_n$): ez **$\binom{n}{k}$** eset.
    2. *Ha $x_{n+1} \notin A$:* Ekkor mind a $k + 1$ elemet az $n$ elemből választjuk: ez **$\binom{n}{k+1}$** eset.
  A két osztály diszjunkt és lefedi az összes $(k+1)$ elemű részhalmazt, így összeadva: $\binom{n}{k} + \binom{n}{k+1} = \binom{n+1}{k+1}$. $\blacksquare$
- *Algebrai ellenőrzés:*
  $$\binom{n}{k} + \binom{n}{k+1} = \frac{n!}{k!(n-k)!} + \frac{n!}{(k+1)!(n-k-1)!} = \frac{n!\big((k+1) + (n-k)\big)}{(k+1)!(n-k)!} = \frac{(n+1)!}{(k+1)!(n-k)!} = \binom{n+1}{k+1}.$$

### (d) Albizottság-azonosság: $\binom{n}{m}\binom{m}{k} = \binom{n}{k}\binom{n-k}{m-k}$ ($0 \le k \le m \le n$)
- *Kombinatorikus bizonyítás:* Egy $n$ fős társaságból válasszunk ki egy $m$ fős bizottságot ($B$) és azon belül egy $k$ fős szűkebb elnökséget/albizottságot ($A \subseteq B \subseteq S$, $|A| = k, |B| = m$):
  1. **Előbb a nagyobb bizottság, majd az albizottság:** Előbb $n$-ből választunk $m$-et ($\binom{n}{m}$), majd abból az $m$-ből választjuk ki az $A$ albizottságot ($\binom{m}{k}$): **$\binom{n}{m}\binom{m}{k}$**.
  2. **Előbb az albizottság, majd a bizottság többi tagja:** Előbb $n$-ből közvetlenül kijelöljük az $A$ albizottság $k$ tagját ($\binom{n}{k}$); ezek automatikusan tagjai $B$-nek is. A $B$ bizottság további $m - k$ „sima” tagját a fennmaradó $n - k$ emberből választjuk ki ($\binom{n-k}{m-k}$): **$\binom{n}{k}\binom{n-k}{m-k}$**.
  Mindkét számolás ugyanazt az $(A, B)$ párt számlálja meg, így a két kifejezés egyenlő. $\blacksquare$
- *Algebrai ellenőrzés:* Mindkét oldal értéke a multinomiális együttható: $\frac{n!}{k!\,(m-k)!\,(n-m)!}$.

::: elmelet
**Elméleti háttér — a Pascal-háromszög és a faktoriális nélküli bizonyítás.**
A kettős leszámlálásos bizonyítások nemcsak elegánsabbak az algebrai törtösszeadásnál, hanem azt is megmutatják, *miért* igaz az azonosság. Figyeljük meg a **d)** rész általánosabb formáját: ha a $B \setminus A$ ($m-k$ elem) és $S \setminus B$ ($n-m$ elem) szerepét cseréljük fel, az tulajdonképpen ugyanannak a $(A,\ B \setminus A,\ S \setminus B)$ háromfelé bontásnak két különböző csoportosítása, amelynek értéke $\binom{n}{k,\ m-k,\ n-m}$.
:::

---

## 28. feladat

a) Hányféleképpen lehet egy adott $n$ elemű halmaz egy $x$ elemét és egy $A$ részhalmazát kiválasztani úgy, hogy $x \in A$?

b) Hányféleképpen lehet egy adott $n$ elemű halmaznak egy $A$ és egy $B$ részhalmazát kiválasztani úgy, hogy $A \subseteq B$?

**Megoldás.**

Jelölje $S$ a rögzített $n$ elemű halmazt ($n \ge 0$).

### (a) $(x, A)$ párok, ahol $x \in A \subseteq S$: $n \cdot 2^{n-1}$

*(Ha $n = 0$, $S = \emptyset$-nek nincs $x$ eleme, a képlet $0 \cdot 2^{-1}$ helyett nyilván $0$-t ad. Legyen tehát $n \ge 1$!)*
Válasszuk ki az $x$ elemet és az $A$ részhalmazt úgy, hogy a kettő egymáshoz kapcsolódását a legkönnyebb legyen kezelni:
1. **Előbb válasszuk ki $x$-et:** $S$-nek $n$ eleme van, így $x \in S$ választására **$n$** lehetőség van.
2. **Ezután válasszuk ki $A$-t:** Mivel $x \in A$ kötelező, az $x$ elem biztosan belekerül $A$-ba. A fennmaradó $n - 1$ elem ($S \setminus \{x\}$) mindegyikéről egymástól függetlenül eldönthetjük, hogy bekerül-e $A$-ba vagy sem — ez $S \setminus \{x\}$ tetszőleges részhalmazának kiválasztása, amire **$2^{n-1}$** lehetőség van!

A szorzási szabály szerint a keresett $(x, A)$ párok száma:
$$\mathbf{n \cdot 2^{n-1}}.$$
*(Kettős leszámlálásos melléktermék: Ha fordítva, először az $|A| = k$ méretű részhalmazt választjuk ($\binom{n}{k}$), majd belőle $x$-et ($k$), akkor $\sum_{k=1}^n k\binom{n}{k}$ adódik — ezzel bebizonyítottuk a $\sum_{k=1}^n k\binom{n}{k} = n\,2^{n-1}$ híres azonosságot!)*

### (b) $(A, B)$ párok, ahol $A \subseteq B \subseteq S$: $3^n$

**1. módszer (elemenkénti háromállapotú döntés):**
Az $S$ halmaz minden egyes $s \in S$ elemére nézve az $A \subseteq B$ feltétel miatt pontosan **3 egymást kizáró lehetőség** van:
1. $s \in A$ (ekkor $A \subseteq B$ miatt automatikusan $s \in B$ is),
2. $s \in B \setminus A$ (benne van $B$-ben, de nincs benne $A$-ban),
3. $s \notin B$ (egyikben sincs benne).

Ez **bijekció** az $A \subseteq B \subseteq S$ részhalmazpárok és az $S \to \{1, 2, 3\}$ függvények (címkézések) között: minden elemről egymástól függetlenül $3$-féleképpen döntünk, így a szorzási szabály szerint a párok száma:
$$\underbrace{3 \cdot 3 \cdots 3}_{n \text{ db}} = \mathbf{3^n}.$$
*(Kis értékek ellenőrzése: $n = 0$-ra $(\emptyset, \emptyset) \to 1 = 3^0$; $n = 1$-re $(\emptyset,\emptyset), (\emptyset,\{1\}), (\{1\},\{1\}) \to 3 = 3^1$. ✓)*

**2. módszer (összegezve $|B| = k$ szerint):**
Ha előbb a $k$ elemű $B$-t választjuk ($\binom{n}{k}$), utána az $A \subseteq B$ részhalmazt $2^k$-féleképpen, majd összegezzük: $\sum_{k=0}^n \binom{n}{k} 2^k = (1 + 2)^n = 3^n$ (binomiális tétel).

::: elmelet
**Elméleti háttér — az „elemenkénti állapotok” módszere.**
Amikor több részhalmaz között tartalmazási vagy diszjunktsági feltételek vannak ($A \subseteq B$, vagy $A \cap B = \emptyset$, vagy $A \cup B = S$), a legjobb szemlélet a **Venn-diagram tartományainak** megszámlálása: hány megengedett tartományba kerülhet egy tetszőleges $s \in S$ elem?
- $A \subseteq B$ esetén $3$ tartomány van ($A$, $B \setminus A$, $S \setminus B$) $\implies 3^n$.
- $A \cap B = \emptyset$ esetén szintén $3$ tartomány van ($A$, $B$, $S \setminus (A \cup B)$) $\implies 3^n$.
- Tetszőleges $A, B$ esetén $4$ tartomány $\implies 4^n$.
:::

---

## 29. feladat

Egy két méter oldalú, négyzet alakú céltáblába belelövünk 5 golyót. Mutassuk meg, hogy lesz két olyan lyuk, amelyek távolsága legfeljebb 1,5 méter! Állíthatunk-e ennél erősebbet is?

**Megoldás.**

### 1. Az állítás igazolása ($\le 1{,}5\text{ m}$)

Osszuk fel a $2\text{ m} \times 2\text{ m}$-es négyzet alakú céltáblát a két középvonalával $4$ darab egybevágó, $1\text{ m} \times 1\text{ m}$-es kis négyzetre! (A közös határvonalakon lévő pontokat tetszőlegesen rendeljük hozzá az egyik szomszédos zárt kis négyzethez.)

- Ez a $4$ kis négyzet alkotja a $4$ skatulyát, az $5$ lövés pedig az $5$ golyó.
- Mivel $5 > 4$, a **skatulyaelv** szerint legalább egy $1\text{ m} \times 1\text{ m}$-es kis négyzetbe (határával együtt) kerül legalább $2$ lyuk.
- Egy $1\text{ m}$ oldalú zárt négyzet bármely két pontjának távolsága legfeljebb a négyzet átlójának hossza (Pitagorasz-tétellel):
  $$d_{\max} = \sqrt{1^2 + 1^2} = \sqrt{2}\text{ m} \approx 1{,}414\text{ m}.$$
Mivel $\sqrt{2} < 1{,}5$ (hiszen $2 < 2{,}25 = 1{,}5^2$), biztosan van két olyan lyuk, amelyek távolsága legfeljebb $1{,}5\text{ m}$! $\blacksquare$

### 2. Állíthatunk-e ennél erősebbet?

**Igen!** Az iménti bizonyítás valójában azt igazolta, hogy mindig található két olyan lyuk, amelyek távolsága **legfeljebb $\sqrt{2}\text{ m}$** ($\approx 1{,}414\text{ m}$).

Ennél erősebbet (kisebb felső korlátot) azonban **már nem állíthatunk**, tehát a $\sqrt{2}\text{ m}$ korlát **éles**!
*Élességi konstrukció (ellenpélda bármely $<\sqrt{2}$ korlátra):*
Lőjünk a céltábla **négy sarkába**: $(0, 0)$, $(2, 0)$, $(2, 2)$, $(0, 2)$ és a **középpontjába**: $(1, 1)$!
- A sarkok egymástól $2\text{ m}$ (oldal) vagy $2\sqrt{2}\text{ m}$ (átló) távolságra vannak.
- A középpont és bármely sarok távolsága pontosan $\sqrt{1^2 + 1^2} = \sqrt{2}\text{ m}$.
Így ennél az $5$ lövésnél a legkisebb páronkénti távolság pontosan $\sqrt{2}\text{ m}$, tehát egyetlen $\sqrt{2}$-nél kisebb korlát sem lehet mindig igaz!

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
**Elméleti háttér — miért az átló egy négyzet legnagyobb távolsága, és mi az élesség?**
Legyen $P = (x_1, y_1)$ és $Q = (x_2, y_2)$ két pont egy $[0, a] \times [0, a]$ négyzetben. Ekkor $|x_1 - x_2| \le a$ és $|y_1 - y_2| \le a$, így
$$|PQ| = \sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2} \le \sqrt{a^2 + a^2} = a\sqrt{2},$$
és egyenlőség csak az átellenes sarkokra teljesül. Egy becslést akkor mondunk **élesnek**, ha mutatunk egy konkrét konfigurációt, amelyben a becsült érték pontosan elérhető (vagy ha nyílt intervallumról van szó, tetszőlegesen megközelíthető).
:::

---

## 30. feladat

Legfeljebb hány természetes szám adható meg úgy, hogy semelyik kettő különbsége ne legyen osztható 153-mal?

**Megoldás.**

**Legfeljebb $153$ természetes szám adható meg.**

1. **Számelméleti átfogalmazás:**
   Két egész szám ($a$ és $b$) különbsége pontosan akkor osztható $153$-mal, ha ugyanazt a maradékot adják $153$-mal osztva:
   $$153 \mid (a - b) \iff a \equiv b \pmod{153}.$$
2. **Felső korlát ($\le 153$) a skatulyaelvvel:**
   Egy szám $153$-mal vett osztási maradéka csak a $\{0, 1, 2, \dots, 152\}$ halmaz egyike lehet — tehát pontosan **$153$** maradékosztály (skatulya) létezik.
   Ha $154$ (vagy több) természetes számot adnánk meg, akkor a skatulyaelv szerint lenne közöttük kettő, amelyek ugyanabba a maradékosztályba esnek, vagyis különbségük osztható volna $153$-mal! Így legfeljebb $153$ szám adható meg.
3. **Konstrukció ($153$ megadható):**
   Vegyük például az első $153$ természetes számot (egy teljes maradékrendszert modulo $153$):
   $$\{0, 1, 2, \dots, 152\} \quad (\text{vagy } \{1, 2, \dots, 153\}).$$
   Bármely két különböző elem különbségének abszolút értéke $1$ és $152$ közé esik, így egyikük sem osztható $153$-mal!

::: elmelet
**Elméleti háttér — teljes maradékrendszer és skatulyaelv.**
Általánosan bármely $m \ge 1$ pozitív egészre: ha egy halmaz elemei közül semelyik kettő különbsége nem osztható $m$-mel, akkor az elemeknek páronként különböző modulo $m$ maradékosztályba kell tartozniuk, így a halmaz elemszáma legfeljebb $m$. A maximumot pontosan az úgynevezett **teljes maradékrendszerek** érik el.
:::

---

## 31. feladat

a) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy semelyik kettő ne legyen relatív prím?

b) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy bármely 3 között legyen 2, amelyek nem relatív prímek?

c) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy ne legyen köztük kettő, hogy egyik osztja a másikat?

d) Legfeljebb hány számot választhatunk ki 1-től 120-ig úgy, hogy ne legyen közöttük három különböző szám $x$, $y$ és $z$, amelyekre teljesül $x + y = z$?

**Megoldás.**

Mind a négy részfeladat klasszikus **szélsőérték-feladat**: minden esetben megadunk egy **konstrukciót** (alsó becslést), majd az $\{1, \dots, 120\}$ halmaz alkalmas **skatulyákra bontásával** igazoljuk a **felső becslést**!

### (a) Semelyik kettő nem relatív prím: $60$
- **Konstrukció ($60$ db):** Válasszuk az összes **páros** számot: $\{2, 4, 6, \dots, 120\}$ ($60$ db). Bármely kettőjük osztható $2$-vel, így $\lnko(a, b) \ge 2 > 1$, egyik pár sem relatív prím!
- **Felső korlát ($\le 60$):** Osszuk az $1, \dots, 120$ számokat $60$ darab egymást követő számpárba (skatulyába):
  $$\{1, 2\}, \ \{3, 4\}, \ \{5, 6\}, \ \dots, \ \{119, 120\}.$$
  Két szomszédos egész szám ($k$ és $k + 1$) **mindig relatív prím** (ha $d \mid k$ és $d \mid k + 1$, akkor $d \mid (k + 1) - k = 1 \implies d = 1$). Ezért mind a $60$ párból **legfeljebb $1$** számot választhatunk ki, azaz összesen legfeljebb $60$-at.

### (b) Bármely 3 között van 2, amelyek nem relatív prímek: $80$
*(Másképp fogalmazva: nincs köztük $3$ páronként relatív prím szám!)*
- **Konstrukció ($80$ db):** Válasszuk a $2$-vel vagy $3$-mal osztható számokat $\{1, \dots, 120\}$-ból!
  - Páros számok: $120 / 2 = 60$ db.
  - Páratlan, $3$-mal osztható számok ($3, 9, 15, \dots, 117$): $120 / 6 = 20$ db.
  Összesen $60 + 20 = 80$ szám. Miért jó? Mert bármely $3$ kiválasztott szám közül a skatulyaelv szerint vagy legalább kettő az első csoportba esik (mindkettő páros, $\lnko \ge 2$), vagy legalább kettő a másodikba (mindkettő osztható $3$-mal, $\lnko \ge 3$)!
- **Felső korlát ($\le 80$):** Osszuk az $1, \dots, 120$ számokat $20$ darab hatos blokkra:
  $$B_k = \{6k + 1,\ 6k + 2,\ 6k + 3,\ 6k + 4,\ 6k + 5,\ 6k + 6\} \qquad (k = 0, 1, \dots, 19).$$
  Állítjuk, hogy **egy $B_k$ blokkból legfeljebb $4$ számot választhatunk ki**!
  Tekintsük az alábbi három hármast $B_k$-n belül:
  - $H_1 = \{6k + 1,\ 6k + 2,\ 6k + 3\}$: $6k+1$ és $6k+2$, illetve $6k+2$ és $6k+3$ szomszédosak (relatív prímek); $6k+1$ és $6k+3$ különbsége $2$, és mindketten páratlanok, tehát relatív prímek!
  - $H_2 = \{6k + 3,\ 6k + 4,\ 6k + 5\}$: pontosan ugyanígy páronként relatív prímek!
  - $H_3 = \{6k + 1,\ 6k + 2,\ 6k + 5\}$: $6k+1$ és $6k+2$ szomszédosak; $6k+1$ és $6k+5$ különbsége $4$ és páratlanok (relatív prímek); $6k+2$ és $6k+5$ különbsége $3$, de $3 \nmid (6k + 2)$ (maradék $2$), tehát szintén relatív prímek!
  Ha egy $B_k$ blokkból $5$ számot választanánk (azaz csak $1$ maradna ki), akkor a kimaradó számnak mindhárom tiltott hármasban ($H_1, H_2, H_3$) szerepelnie kellene — csakhogy $H_1 \cap H_2 \cap H_3 = \emptyset$ (valójában $H_1 \cap H_2 = \{6k + 3\}$, de $6k + 3 \notin H_3$!). Így valamelyik hármas teljesen beleesne a kiválasztottak közé, ellentmondás!
  Tehát a $20$ blokk mindegyikéből legfeljebb $4$ szám választható, vagyis összesen legfeljebb $20 \cdot 4 = \mathbf{80}$.

### (c) Egyik sem osztja a másikat (láncmentes / antilánc): $60$
- **Konstrukció ($60$ db):** Válasszuk a felső fél számait: $\{61, 62, \dots, 120\}$ ($60$ db). Ha $61 \le a < b \le 120$, akkor $b$ valódi többszörösei legalább $2a \ge 122 > 120$, tehát $a$ nem oszthatja $b$-t!
- **Felső korlát ($\le 60$):** Minden $n \in \{1, \dots, 120\}$ pozitív egész egyértelműen felírható $n = 2^a \cdot m$ alakban, ahol $a \ge 0$ és $m$ **páratlan** ($m \in \{1, 3, 5, \dots, 119\}$).
  Csoportosítsuk a számokat a páratlan részük ($m$) szerint $60$ darab „oszthatósági láncba”:
  $$L_m = \{m,\ 2m,\ 4m,\ 8m,\ \dots\} \cap \{1, \dots, 120\}.$$
  Minden szám pontosan egy $L_m$ láncba tartozik, és egy adott lánc bármely két eleme ($2^a m$ és $2^b m$, $a < b$) közül az egyik osztja a másikat! Így minden láncból **legfeljebb $1$** elem választható, vagyis összesen legfeljebb $60$. *(Ez Erdős egy híres, klasszikus tétele!)*

### (d) Nincs három különböző számra $x + y = z$: $61$
- **Konstrukció ($61$ db):** Válasszuk a $\{60, 61, 62, \dots, 120\}$ halmazt ($120 - 60 + 1 = 61$ db)!
  Miért jó? Bármely két *különböző* kiválasztott $x, y$ szám összege legalább $60 + 61 = 121 > 120$, így ez az összeg ($z = x + y$) biztosan nincs a halmazban! *(Vigyázat: a $60$ azért fér be, mert $x, y, z$ különbözőek — tehát $60 + 60 = 120$ nem tilos!)*
- **Felső korlát ($\le 61$):** Tegyük fel, hogy kiválasztottunk egy jó $A \subseteq \{1, \dots, 120\}$ halmazt, és legyen $M = \max A \le 120$ a legnagyobb kiválasztott szám.
  Tekintsük az $M$-nél kisebb számok közötti $M$-re kiegészítő párokat: $\{k, M - k\}$, ahol $1 \le k < \frac{M}{2}$.
  - Egyik ilyen párból sem választhatjuk ki mindkét elemet ($k$-t és $M - k$-t is), mert $k, M - k, M$ három *különböző* elem volna $A$-ban, és $k + (M - k) = M$!
  - **Ha $M$ páros** ($M = 2r \le 120 \implies r \le 60$): Az $\{1, \dots, M - 1\}$ számok szétoszlanak $r - 1$ darab $\{k, M - k\}$ párra ($1 \le k \le r - 1$) és a középső $r = M/2$ számra (amely önmagával adna $M$-et, így nem ütközik különböző számokként!). A $r - 1$ párból legfeljebb $r - 1$, a $r$-ből legfeljebb $1$, és $M$-ből $1$ választható:
    $$|A| \le (r - 1) + 1 + 1 = r + 1 = \frac{M}{2} + 1 \le \frac{120}{2} + 1 = 61.$$
  - **Ha $M$ páratlan** ($M = 2r + 1 \le 119 \implies r \le 59$): Az $\{1, \dots, M - 1\}$ számok pontosan $r$ darab $\{k, M - k\}$ párra oszlanak ($1 \le k \le r$), nincs középső elem. Így $M$-mel együtt:
    $$|A| \le r + 1 = \frac{M - 1}{2} + 1 \le 59 + 1 = 60 < 61.$$
  Minden esetben $|A| \le \mathbf{61}$. $\blacksquare$

::: elmelet
**Elméleti háttér — az extremális konstrukció–partíció duálpár.**
Mind a négy részfeladat ugyanarra az általános sémára épül:
1. A maximumot sejtjük egy természetes szerkezettel (páros számok, $2$-vel vagy $3$-mal oszthatók, felső fél $[n/2+1, n]$, illetve $[n/2, n]$).
2. A felső korlátot az alaphalmaz olyan diszjunkt **skatulyákra** (párokra, hatos blokkokra, $2$-hatvány-láncokra, $M$-re kiegészítő párokra) való bontásával bizonyítjuk, amelyekben a feltétel nem sérülhet meg egy megadott darabszám felett.
Figyeljük meg a **d)** rész finomságát: ha $x = y$ is megengedett volna ($x + y = z$, nem feltétlenül különböző $x, y$), akkor a $60$ nem szerepelhetne együtt a $120$-szal, és a maximum a páratlan számok $\{1, 3, 5, \dots, 119\}$ ($60$ db) vagy $\{61, \dots, 120\}$ ($60$ db) lenne!
:::

---

## 32. feladat

Lásd be a következő binomiális együtthatókkal kapcsolatos azonosságokat:

a) $\binom{k}{k} + \binom{k+1}{k} + \dots + \binom{n}{k} = \binom{n+1}{k+1}$; b) $\binom{n}{0}\binom{m}{k} + \binom{n}{1}\binom{m}{k-1} + \dots + \binom{n}{k}\binom{m}{0} = \binom{n+m}{k}$.

**Megoldás.**

Mindkét azonosságot **kettős leszámlálással** igazoljuk (osztályozással egy alkalmas paraméter szerint).

### (a) Hokiütő-azonosság: $\sum_{j=k}^n \binom{j}{k} = \binom{n+1}{k+1}$ ($0 \le k \le n$)

Tekintsük az $S = \{1, 2, \dots, n + 1\}$ halmazt, és számoljuk meg a $(k + 1)$ elemű részhalmazait kétféleképpen!
- **1. számlálás (közvetlenül):** Az $n + 1$ elemű halmaznak pontosan **$\binom{n+1}{k+1}$** darab $(k + 1)$ elemű részhalmaza van.
- **2. számlálás (osztályozás a legnagyobb elem szerint):**
  Minden $(k + 1)$ elemű $A \subseteq \{1, \dots, n + 1\}$ részhalmaznak van egy egyértelmű legnagyobb eleme, jelölje ezt $j + 1$.
  - Mivel $A$-ban a $j + 1$ előtt még $k$ különböző pozitív egésznek kell állnia, $j + 1$ legkisebb lehetséges értéke $k + 1$ (vagyis $j \ge k$), a legnagyobb lehetséges értéke pedig $n + 1$ (vagyis $j \le n$).
  - Rögzített $j \in \{k, k + 1, \dots, n\}$ esetén, ha $A$ legnagyobb eleme $j + 1$, akkor a maradék $k$ elemet a $\{1, 2, \dots, j\}$ halmazból választhatjuk ki tetszőlegesen, amire **$\binom{j}{k}$** lehetőség van!
  Mivel a legnagyobb elem értéke szerint ezek a halmazok páronként diszjunkt osztályokat alkotnak:
  $$\sum_{j=k}^n \binom{j}{k} = \binom{k}{k} + \binom{k+1}{k} + \dots + \binom{n}{k}.$$

A két számlálás egyenlősége adja a hokiütő-azonosságot. $\blacksquare$
*(Teleszkopikus ellenőrzés a Pascal-szabállyal: $\binom{j}{k} = \binom{j+1}{k+1} - \binom{j}{k+1}$ minden $j \ge k$-ra, ha $\binom{k}{k+1} = 0$, így $\sum_{j=k}^n \binom{j}{k} = \binom{n+1}{k+1} - \binom{k}{k+1} = \binom{n+1}{k+1}$.)*

### (b) Vandermonde-azonosság: $\sum_{i=0}^k \binom{n}{i}\binom{m}{k-i} = \binom{n+m}{k}$ ($n, m, k \ge 0$)

*(Ha $i > n$ vagy $k - i > m$, akkor a megfelelő binomiális együttható értéke $0$.)*
Tekintsünk egy csoportot, amely $n$ piros és $m$ kék golyóból (összesen $n + m$ különböző golyóból) áll, és számoljuk meg, hányféleképpen választhatunk ki belőlük pontosan $k$ darab golyót!
- **1. számlálás (közvetlenül):** A $n + m$ különböző golyóból $k$ darabot **$\binom{n+m}{k}$**-féleképpen választhatunk ki.
- **2. számlálás (osztályozás a piros golyók száma szerint):**
  Jelölje $i$ a kiválasztott $k$ golyó között található piros golyók számát ($0 \le i \le k$).
  - Rögzített $i$ mellett a $n$ piros golyóból $i$ darabot $\binom{n}{i}$-féleképpen,
  - a $m$ kék golyóból pedig a maradék $k - i$ darabot $\binom{m}{k - i}$-féleképpen választhatjuk ki.
  A szorzási szabály szerint rögzített $i$-re $\binom{n}{i}\binom{m}{k-i}$ lehetőség van. Mivel a különböző $i$ értékekhez tartozó esetek diszjunktak és lefedik az összes választást, összeadva:
  $$\binom{n}{0}\binom{m}{k} + \binom{n}{1}\binom{m}{k-1} + \dots + \binom{n}{k}\binom{m}{0} = \binom{n+m}{k}. \ \blacksquare$$

::: elmelet
**Elméleti háttér — a Vandermonde-azonosság generátorfüggvénnyel is.**
A Vandermonde-azonosság algebrailag a $(1 + x)^{n+m} = (1 + x)^n (1 + x)^m$ polinomazonosságból adódik: ha mindkét oldalon megkeressük az $x^k$ tag együtthatóját a binomiális tétel szerint, a bal oldalon $\binom{n+m}{k}$, a jobb oldalon pedig az $x^i \cdot x^{k-i}$ szorzatok összegeként $\sum_{i=0}^k \binom{n}{i}\binom{m}{k-i}$ áll! A **hokiütő-azonosság** neve pedig onnan származik, hogy a Pascal-háromszög egy átlójában lefelé összeadva a számokat és a végén egyet „kanyarodva” egy hokiütőt formáznak.
:::

---

## 33. feladat

$\binom{n}{0}^2 + \binom{n}{1}^2 + \dots + \binom{n}{n}^2 = ?$

**Megoldás.**

**Az összeg értéke $\mathbf{\binom{2n}{n}}$.**

**1. levezetés (a 32. b) Vandermonde-azonosság alkalmazásával):**
A szimmetria-azonosság (27. a)) szerint $\binom{n}{i} = \binom{n}{n-i}$ minden $0 \le i \le n$-re. Így minden négyzet szorzatként írható fel:
$$\sum_{i=0}^n \binom{n}{i}^2 = \sum_{i=0}^n \binom{n}{i}\binom{n}{n-i}.$$
Ez pontosan a 32. b) feladatban igazolt Vandermonde-azonosság $m = n$ és $k = n$ speciális esete:
$$\sum_{i=0}^n \binom{n}{i}\binom{n}{n-i} = \binom{n + n}{n} = \mathbf{\binom{2n}{n}}.$$

**2. levezetés (közvetlen kettős leszámlálással — rácsutakkal vagy csapattal):**
- *Csapatos értelmezés:* Egy $n$ fiúból és $n$ lányból álló $2n$ fős társaságból válasszunk ki egy $n$ fős csapatot ($\binom{2n}{n}$ lehetőség). Ha a csapatban $i$ fiú van ($0 \le i \le n$), akkor $n - i$ lány van benne — de ha az $n$ lány közül $n - i$-t választunk ki, az egyenértékű azzal, hogy melyik $i$ lány *marad ki*: így $\binom{n}{i}\binom{n}{n-i} = \binom{n}{i}^2$ lehetőség van, összegezve a bal oldal!
- *Rácsutas értelmezés:* A $(0, 0)$-ból $(n, n)$-be vezető $\binom{2n}{n}$ rácsutat osztályozzuk aszerint, hogy $n$ lépés után a mellékátló melyik $(i, n - i)$ pontján haladnak át ($0 \le i \le n$). A $(0, 0) \to (i, n - i)$ út $\binom{n}{i}$-féle, az $(i, n - i) \to (n, n)$ út $\binom{n}{n - i} = \binom{n}{i}$-féle!

*(Ellenőrzés $n = 3$-ra: $1^2 + 3^2 + 3^2 + 1^2 = 1 + 9 + 9 + 1 = 20 = \binom{6}{3}$. ✓)*

::: elmelet
**Elméleti háttér — a központi binomiális együttható és a $(1 + x)^{2n}$ azonosság.**
A $\binom{2n}{n}$ számot **központi binomiális együtthatónak** nevezzük (a Pascal-háromszög $2n$-edik sorának középső eleme). Mivel minden tag négyzete szerepel az összegben, azonnal látszik például, hogy $\binom{2n}{n} \ge \binom{n}{k}^2$ minden $k$-ra, sőt $\sum_{i=0}^n \binom{n}{i}^2$ a $(1+x)^n (1+x)^n = (1+x)^{2n}$ kifejtésének $x^n$-es együtthatója.
:::

---

## 34. feladat

Maximum hány huszárt helyezhetünk el a sakktáblán úgy, hogy semelyik kettő ne üsse egymást?

**Megoldás.**

**Maximum $32$ huszárt helyezhetünk el a $8 \times 8$-as sakktáblán.**

1. **Alsó becslés — konstrukció $32$ huszárra:**
   Színezzük a $8 \times 8$-as sakktáblát a szokásos módon $32$ fehér és $32$ világos/fekete mezőre!
   Ha a huszárokat az **összes fekete** (vagy az összes fehér) mezőre helyezzük fel, az pontosan **$32$ huszár**.
   Miért nem üti egyik sem a másikat? A huszár lépése egy $( \pm 1, \pm 2 )$ vagy $( \pm 2, \pm 1 )$ elmozdulás, amelynek koordináta-összege $\pm 1 \pm 2 \in \{-3, -1, 1, 3\}$ **mindig páratlan**! Ezért a huszár minden egyes lépésével **ellentétes színű mezőre** lép. Következésképpen két azonos színű mezőn álló huszár *sosem* ütheti egymást.

2. **Felső becslés — miért nem fér el $33$ vagy több huszár?**
   Osszuk fel a $8 \times 8$-as sakktáblát $8$ darab egybevágó, $2 \times 4$ méretű téglalapra (például $4$ vízszintes, $2$ sor magas sáv mindegyikét felezve a középső függőleges vonallal).
   Vizsgáljunk meg egyetlen $2 \times 4$-es téglalapot! Jelöljük mezőit $(r, c)$ alakban ($r \in \{1, 2\}$ sor, $c \in \{1, 2, 3, 4\}$ oszlop). A $8$ mező felosztható $4$ olyan diszjunkt párra, amelyek egy huszárlépésre vannak egymástól:
   - $\{(1, 1),\ (2, 3)\}$ (jobbra $2$, le $1$),
   - $\{(1, 2),\ (2, 4)\}$ (jobbra $2$, le $1$),
   - $\{(1, 3),\ (2, 1)\}$ (balra $2$, le $1$),
   - $\{(1, 4),\ (2, 2)\}$ (balra $2$, le $1$).
   Minden pár két mezője üti egymást, ezért egy párba **legfeljebb $1$ huszár** állítható!
   Így a $8$ darab $2 \times 4$-es téglalapon keresztül az egész sakktáblát felbontottuk $8 \cdot 4 = \mathbf{32}$ darab, egymást ütő mezőpárra (skatulyára). Ha $33$ huszárt tennénk fel, a skatulyaelv szerint valamelyik pár mindkét mezőjére kerülne huszár — amelyek ütnék egymást!

Tehát a maximum pontosan **$32$**. $\blacksquare$

::: elmelet
**Elméleti háttér — függetlenségi szám és párosítás mint tanúsítvány.**
Gráfelméleti nyelven a feladat a $8 \times 8$-as **huszárgráf** $\alpha(G)$ függetlenségi számát kérdezi:
- A sakktábla színezése megmutatja, hogy a huszárgráf **páros gráf** két $32$ méretű színosztállyal — ezért $\alpha(G) \ge 32$.
- A $2 \times 4$-es téglalapok felbontása valójában egy **teljes párosítást** ($32$ független élből álló élhalmazt) ad meg a huszárgráfban ($\nu(G) = 32$)! Mivel minden párosításbeli él legfeljebb $1$ csúcsot enged be egy független halmazba, $\alpha(G) \le 64 - \nu(G) = 32$ (sőt ez itt Kőnig tétele miatt egyenlő is: $\alpha = \varrho = 32$!).
:::

---

## 35. feladat (házi feladat)

Adj zárt formulát az alábbi összegre, és kettős leszámlálás módszerével igazold az azonosságot: $\displaystyle\sum_{k=1}^{n} k \cdot 2^{k-1} \cdot \binom{n}{k}$.

**Megoldás.**

**A zárt formula: $\mathbf{n \cdot 3^{n-1}}$** (minden $n \ge 1$-re).

*(Előzetes sejtés kis értékekből: $n = 1$-re $1 \cdot 1 \cdot 1 = 1 = 1 \cdot 3^0$; $n = 2$-re $1 \cdot 1 \cdot 2 + 2 \cdot 2 \cdot 1 = 6 = 2 \cdot 3^1$; $n = 3$-ra $1 \cdot 1 \cdot 3 + 2 \cdot 2 \cdot 3 + 3 \cdot 4 \cdot 1 = 27 = 3 \cdot 3^2$. Sejtés: $n \cdot 3^{n-1}$!)*

**Bizonyítás kettős leszámlálással:**
Egy $n$ fős cégből szeretnénk összeállítani egy tetszőleges létszámú **bizottságot** ($A$), amelyen belül kijelölünk egy **elnököt** ($e \in A$), továbbá a bizottság többi tagja közül kiválasztunk egy tetszőleges (akár üres) **albizottságot** ($B \subseteq A \setminus \{e\}$).
Számoljuk meg kétféleképpen az összes lehetséges $(A, e, B)$ hármast!

1. **1. számlálás (előbb a bizottság $A$, majd $e$ és $B$):**
   Osztályozzuk a választásokat a bizottság $k = |A|$ létszáma szerint ($1 \le k \le n$, hiszen legalább az elnöknek tagnak kell lennie):
   - A $k$ fős $A$ bizottságot $\binom{n}{k}$-féleképpen választhatjuk ki az $n$ emberből.
   - Az elnököt ($e \in A$) a $k$ tag közül $k$-féleképpen választhatjuk ki.
   - A bizottság fennmaradó $k - 1$ tagja ($A \setminus \{e\}$) közül az $B$ albizottságot tetszőleges részhalmazként $2^{k-1}$-féleképpen választhatjuk ki.
   A szorzási szabály és az $1 \le k \le n$ esetek összeadása szerint a lehetőségek száma:
   $$\sum_{k=1}^n \binom{n}{k} \cdot k \cdot 2^{k-1}.$$

2. **2. számlálás (előbb az elnök $e$, majd a többi $n - 1$ ember sorsa):**
   - Válasszuk ki először az $e$ elnököt az $n$ emberből: erre **$n$** lehetőség van (ő automatikusan tagja $A$-nak, és nem tagja $B$-nek).
   - A megmaradó $n - 1$ ember mindegyikéről egymástól függetlenül döntsük el, melyik kategóriába kerül a lehetséges **$3$** közül:
     1. nincs benne a bizottságban ($x \notin A$),
     2. tagja a bizottságnak, de az albizottságnak nem ($x \in A \setminus (B \cup \{e\})$),
     3. tagja mind a bizottságnak, mind az albizottságnak ($x \in B$).
   Ez a $n - 1$ emberre $3^{n-1}$ választást ad.
   Így a lehetőségek száma összesen:
   $$n \cdot 3^{n-1}.$$

Mivel mindkét számlálás pontosan ugyanazokat az $(A, e, B)$ konfigurációkat számolja meg, a két oldal egyenlő:
$$\sum_{k=1}^n k \cdot 2^{k-1} \binom{n}{k} = \mathbf{n \cdot 3^{n-1}}. \ \blacksquare$$

*(Algebrai ellenőrzés: $k\binom{n}{k} = n\binom{n-1}{k-1}$, így az összeg $n \sum_{k=1}^n \binom{n-1}{k-1} 2^{k-1} = n (1 + 2)^{n-1} = n \cdot 3^{n-1}$ a binomiális tételből!)*

::: elmelet
**Elméleti háttér — az „elnök és háromállapotú címkézés” és a deriválás.**
A $\sum_{k=1}^n k \binom{n}{k} x^{k-1} = n(1 + x)^{n-1}$ általános azonosságot kétféleképpen érdemes fejben tartani:
- *Analitikusan:* Ez pontosan a $(1 + x)^n = \sum_{k=0}^n \binom{n}{k} x^k$ binomiális tétel $x$ szerinti deriváltja! Itt $x = 2$-t helyettesítettünk be.
- *Kombinatorikusan:* Ha $x$ pozitív egész, az $x^{k-1}$ tényező azt jelenti, hogy az elnökön kívüli $k - 1$ bizottsági tag mindegyikének még egy $x$-féle szerepet (színt/feladatot) adunk. Fordított sorrendben előbb az elnököt választjuk ($n$), majd a többi $n - 1$ ember mindegyike vagy kimarad ($1$), vagy bekerül valamelyik $x$ szerepben ($1 + x$ lehetőség): így $n(1 + x)^{n-1}$!
:::

---

## 36. feladat (házi feladat)

Mivel lesz egyenlő az alábbi kifejezés? A választ a kettős leszámlálás módszerével igazoljuk!
$$\binom{n-1}{k-2} + 2 \cdot \binom{n-1}{k-1} + \binom{n-1}{k} = \ ?$$

**Megoldás.**

**A kifejezés egyenlő $\mathbf{\binom{n+1}{k}}$-val** ($n \ge 1$, $k \in \mathbb{Z}$, a szokásos $\binom{m}{r} = 0$ ha $r < 0$ vagy $r > m$ konvencióval).

**Bizonyítás kettős leszámlálással:**
Tekintsünk egy $n + 1$ elemű $S$ halmazt, amelyben kijelölünk két kitüntetett elemet, $a$-t és $b$-t ($a \neq b$), valamint a többi $n - 1$ „közönséges” elemet:
$$S = \{a, b\} \cup \{x_1, x_2, \dots, x_{n-1}\}.$$
Számoljuk meg kétféleképpen az $S$ halmaz $k$ elemű részhalmazainak számát!

1. **1. számlálás (közvetlenül):**
   Mivel $|S| = n + 1$, a $k$ elemű részhalmazok száma definíció szerint **$\binom{n+1}{k}$**.

2. **2. számlálás (osztályozás $a$ és $b$ szereplése szerint):**
   Bontsuk az összes $k$ elemű $R \subseteq S$ részhalmazt páronként diszjunkt osztályokra aszerint, hogy $a$ és $b$ közül melyik van benne $R$-ben:
   - *1. eset: $a \in R$ és $b \in R$ (mindkettő benne van).*
     Ekkor a maradék $k - 2$ elemet az $n - 1$ közönséges elemből kell kiválasztani: **$\binom{n-1}{k-2}$** részhalmaz.
   - *2. eset: $a \in R$ és $b \notin R$ (csak $a$ van benne).*
     Ekkor a maradék $k - 1$ elemet az $n - 1$ közönséges elemből választjuk: **$\binom{n-1}{k-1}$** részhalmaz.
   - *3. eset: $a \notin R$ és $b \in R$ (csak $b$ van benne).*
     Ugyanígy: **$\binom{n-1}{k-1}$** részhalmaz.
   - *4. eset: $a \notin R$ és $b \notin R$ (egyik sincs benne).*
     Ekkor mind a $k$ elemet az $n - 1$ közönséges elemből választjuk: **$\binom{n-1}{k}$** részhalmaz.

   A négy diszjunkt eset összege pontosan a megadott kifejezés:
   $$\binom{n-1}{k-2} + 2\binom{n-1}{k-1} + \binom{n-1}{k}.$$

Tehát
$$\binom{n-1}{k-2} + 2\binom{n-1}{k-1} + \binom{n-1}{k} = \mathbf{\binom{n+1}{k}}. \ \blacksquare$$

*(Algebrai ellenőrzés a Pascal-azonosság kétszeri alkalmazásával: $\big[\binom{n-1}{k-2} + \binom{n-1}{k-1}\big] + \big[\binom{n-1}{k-1} + \binom{n-1}{k}\big] = \binom{n}{k-1} + \binom{n}{k} = \binom{n+1}{k}$.)*

::: elmelet
**Elméleti háttér — általánosított Pascal-szabály (Vandermonde-összefüggés).**
Ha egy $n + m$ elemű halmazból $m$ elemet kitüntetünk, és ezekből $j$-t választunk ($0 \le j \le m$), akkor a $\binom{m}{j}$ választás mellett a maradék $n$ elemből $\binom{n}{k - j}$ választás adódik — ez a $\sum_{j=0}^m \binom{m}{j}\binom{n}{k-j} = \binom{n+m}{k}$ Vandermonde-azonosság! A jelen feladat pontosan az $m = 2$ (és $n \to n - 1$) speciális eset, ahol a súlyok $\binom{2}{0}=1$, $\binom{2}{1}=2$, $\binom{2}{2}=1$.
:::

---

## 37. feladat (házi feladat)

Egy szabályos húszszög csúcsai mind kékre vagy pirosra vannak festve. A piros csúcsok száma 9, a kék csúcsok száma 11. Bizonyítsuk be, hogy találhatunk három kék csúcsot úgy, hogy azok derékszögű háromszöget alkotnak!

**Megoldás.**

1. **Geometriai kulcs — Thalész-tétel és megfordítása:**
   A szabályos húszszög minden csúcsa rajta fekszik a sokszög köré írható körön. A **Thalész-tétel és megfordítása** szerint egy körbe írt háromszög pontosan akkor derékszögű, ha egyik oldala a kör **átmérője** (és ekkor az átmérővel szemközti csúcsnál van a derékszög).
2. **Skatulyaelv az átmérőkre:**
   A szabályos $20$-szögnek $20$ csúcsa van, és minden csúcsnak van egy vele átellenes csúcsa (a középpontra tükrös csúcsa), amellyel összekötő szakasza a köré írt kör átmérője.
   Így a $20$ csúcs páronként diszjunkt **átellenes csúcspárokba** rendezhető — összesen $\frac{20}{2} = \mathbf{10}$ darab átmérőnk (skatulya) van!
3. **Kék átmérő létezése:**
   A $11$ kék csúcsot ebbe a $10$ skatulyába helyezzük el. Mivel $11 > 10$, a skatulyaelv szerint van legalább egy olyan átmérő, amelynek **mindkét végpontja kék** ($K_1$ és $K_2$).
4. **A derékszögű háromszög megalkotása:**
   Mivel összesen $11$ kék csúcs van, a $K_1, K_2$ csúcsokon kívül még van $11 - 2 = 9 \ge 1$ további kék csúcs. Válasszunk ki közülük egy tetszőleges $K_3$ kék csúcsot!
   Mivel $K_1 K_2$ a kör átmérője és $K_3$ is a körvonalon fekszik, a Thalész-tétel szerint a $K_1 K_2 K_3$ háromszög **$K_3$-nál derékszögű**, és mindhárom csúcsa kék! $\blacksquare$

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
**Elméleti háttér — átmérők és páros csúcsszámú szabályos sokszögek.**
Általánosan, egy szabályos $2m$-szög csúcsai $m$ átmérőt alkotnak. Ha több mint $m$ kék csúcs van (tehát legalább $m + 1$, és $m \ge 2$, hogy maradjon harmadik kék csúcs is), akkor a skatulyaelv miatt biztosan van teljesen kék átmérő, így van csupa kék derékszögű háromszög. ($m$ kék csúcs esetén még elkerülhető, ha minden átmérőnek $1$ kék és $1$ piros végpontja van!)
:::

# Kombinatorika 1 – 3. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Fibonacci-sorozat:** $F_0 = 0$, $F_1 = 1$, és minden $n \ge 2$-re $F_n = F_{n-1} + F_{n-2}$ (első tagjai: $0, 1, 1, 2, 3, 5, 8, 13, 21, 34, \dots$).
- **Logikai szita-formula:** Legyenek $A_1, A_2, \dots, A_k$ egy $U$ alaphalmaz részhalmazai. Ekkor egyetlen $A_i$-be sem eső elemek száma:
  $$\left|U \setminus \bigcup_{i=1}^k A_i\right| = |U| - \sum_{i=1}^k |A_i| + \sum_{1 \le i < j \le k} |A_i \cap A_j| - \dots + (-1)^k |A_1 \cap \dots \cap A_k| = \sum_{I \subseteq \{1,\dots,k\}} (-1)^{|I|} |A_I|,$$
  ahol $A_\emptyset = U$ és $A_I = \bigcap_{i \in I} A_i$. Az unió elemszáma: $\left|\bigcup_{i=1}^k A_i\right| = \sum_{\emptyset \neq I \subseteq \{1,\dots,k\}} (-1)^{|I|-1} |A_I|$.
- **Állandó együtthatós lineáris rekurziók:** Az $a_n = c_1 a_{n-1} + c_2 a_{n-2}$ ($c_2 \neq 0$) másodrendű homogén lineáris rekurzió **karakterisztikus egyenlete** $q^2 - c_1 q - c_2 = 0$. Ha két különböző gyöke van ($q_1 \neq q_2$), akkor az összes megoldás $a_n = \alpha q_1^n + \beta q_2^n$ alakú; ha $q_0$ kétszeres gyök, akkor $a_n = (\alpha + \beta n)q_0^n$. Az $\alpha, \beta$ állandókat a két kezdőérték ($a_0, a_1$) egyértelműen meghatározza.
- **Catalan-számok:** $C_0 = 1$, $C_n = \sum_{i=0}^{n-1} C_i C_{n-1-i}$ ($n \ge 1$). Zárt alakjuk:
  $$C_n = \frac{1}{n + 1}\binom{2n}{n} = \binom{2n}{n} - \binom{2n}{n+1}$$
  (első értékei $n = 0, 1, 2, 3, 4, 5$-re: $1, 1, 2, 5, 14, 42$).

---

## 38. feladat

Bizonyítsd be, hogy két egymás után következő Fibonacci-szám ($F_n$ és $F_{n+1}$) mindig relatív prím!

**Megoldás.**

Jelölés: $F_0 = 0$, $F_1 = 1$, $F_2 = 1$, és minden $n \ge 1$-re $F_{n+1} = F_n + F_{n-1}$. Azt kell belátnunk, hogy $\lnko(F_n, F_{n+1}) = 1$ minden $n \ge 0$ (különösen $n \ge 1$) egészre.

**1. bizonyítás (az euklideszi algoritmus lépésével):**
Használjuk az euklideszi algoritmus alapegyenlőségét: tetszőleges $a, b \in \mathbb{Z}$ esetén $\lnko(a, b) = \lnko(a - b, b)$ (mivel ugyanazok a közös osztói $a$-nak és $b$-nek, mint $a - b$-nek és $b$-nek).
Alkalmazzuk ezt $F_{n+1}$-re és $F_n$-re a $F_{n+1} - F_n = F_{n-1}$ rekurzió segítségével:
$$\lnko(F_{n+1}, F_n) = \lnko(F_{n+1} - F_n, F_n) = \lnko(F_{n-1}, F_n) = \lnko(F_n, F_{n-1}).$$
Ezt $n - 1$ lépésen keresztül ismételve a legnagyobb közös osztó egyáltalán nem változik:
$$\lnko(F_{n+1}, F_n) = \lnko(F_n, F_{n-1}) = \dots = \lnko(F_2, F_1) = \lnko(1, 1) = \mathbf{1}. \ \blacksquare$$
*(Megjegyzés: $n = 0$-ra is igaz: $\lnko(F_1, F_0) = \lnko(1, 0) = 1$.)*

**2. bizonyítás (teljes indukcióval és közvetlen oszthatósággal):**
- *Alapeset ($n = 1$):* $\lnko(F_1, F_2) = \lnko(1, 1) = 1$.
- *Indukciós lépés ($n \to n + 1$):* Tegyük fel, hogy $\lnko(F_n, F_{n+1}) = 1$. Legyen $d > 0$ egy közös osztója $F_{n+1}$-nek és $F_{n+2}$-nek, azaz $d \mid F_{n+1}$ és $d \mid F_{n+2}$.
  Ekkor $d$ osztja a különbségüket is:
  $$d \mid (F_{n+2} - F_{n+1}) = F_n.$$
  Tehát $d$ közös osztója $F_n$-nek és $F_{n+1}$-nek is! Az indukciós feltevés szerint $\lnko(F_n, F_{n+1}) = 1$, így $d \mid 1 \implies d = 1$. Következésképpen $\lnko(F_{n+1}, F_{n+2}) = 1$. $\blacksquare$

::: elmelet
**Elméleti háttér — az euklideszi algoritmus és a Cassini-azonosság.**
1. *Miért igaz $\lnko(a, b) = \lnko(a - b, b)$?* Ha $d \mid a$ és $d \mid b$, akkor $d \mid (a - b)$; megfordítva, ha $d \mid (a - b)$ és $d \mid b$, akkor $d \mid (a - b) + b = a$. Tehát a két számpár közös osztóinak halmaza — így a legnagyobb közös osztójuk is — azonos.
2. *Kapcsolat a 41. a) feladattal:* A $F_n^2 - F_{n+1}F_{n-1} = (-1)^{n+1}$ Cassini-azonosság (ha $n$ és $n+1$ szerepét megvizsgáljuk) szintén azonnali bizonyítékot ad: ha $d \mid F_n$ és $d \mid F_{n+1}$, akkor $d \mid F_n^2 - F_{n+1}F_{n-1} = (-1)^{n+1} = \pm 1$, tehát $d = 1$! (Érdekesség: a Fibonacci-számok adják az euklideszi algoritmus leglassabb, legtöbb lépéses bemeneteit, Lamé tétele.)
:::

---

## 39. feladat

Egy $n$ emeletes ház emeleteit hányféleképpen színezhetjük ki a piros és kék színekkel úgy, hogy ne legyen két szomszédos emelet piros?

**Megoldás.**

**$F_{n+2}$ féleképpen** (ha a ház összesen $n$ szintből áll; ha a földszinten felül értjük az $n$ emeletet, azaz $n + 1$ szint van, akkor $F_{n+3}$).

Jelölje $a_n$ az $n$ szintű ház jó színezéseinek számát ($n \ge 1$, és formálisan $a_0 = 1$, a $0$ szintű „üres ház” egyetlen színezése).

1. **Kezdőértékek ($n = 1, 2$):**
   - $n = 1$: P, K $\implies a_1 = 2$.
   - $n = 2$: PK, KP, KK (csak a PP tiltott) $\implies a_2 = 3$.
   - $n = 3$: KKK, KKP, KPK, PKK, PKP (összes $8$-ból kiesik PPP, PPK, KPP) $\implies a_3 = 5$.

2. **Rekurzió felállítása ($n \ge 2$):**
   Tekintsünk egy tetszőleges jó, $n$ szintű színezést! Vizsgáljuk meg a **legfelső** ($n$-edik) szint színét — ez két egymást kizáró esetet ad:
   - **1. eset: A legfelső szint KÉK.**
     Ekkor a közvetlenül alatta lévő $(n - 1)$-edik szint *bármilyen* színű lehet (kék után piros és kék is megengedett!). Az alsó $n - 1$ szint tehát pontosan egy tetszőleges jó $(n - 1)$ szintű színezést alkot: ez **$a_{n-1}$** lehetőség.
   - **2. eset: A legfelső szint PIROS.**
     Mivel nem lehet két szomszédos piros szint, a közvetlenül alatta lévő $(n - 1)$-edik szint **kötelezően KÉK** kell legyen! Így a legfelső két szint színe kötött (`KP` fentről `PK`), az alattuk lévő maradék $n - 2$ szint pedig ismét bármilyen jó színezés lehet: ez **$a_{n-2}$** lehetőség.

   A két eset diszjunkt és lefedi az összes jó színezést, tehát:
   $$a_n = a_{n-1} + a_{n-2} \qquad (n \ge 2), \qquad a_0 = 1,\ a_1 = 2.$$

3. **Azonosítás a Fibonacci-számokkal:**
   A rekurzió pontosan a Fibonacci-rekurzió! Hasonlítsuk össze a kezdőértékeket ($F_0 = 0, F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, \dots$):
   - $a_0 = 1 = F_2$,
   - $a_1 = 2 = F_3$.
   Mivel egy másodrendű rekurziót az első két tagja és a rekurziós szabály egyértelműen meghatároz (indukcióval könnyen látható), minden $n \ge 0$-ra:
   $$\mathbf{a_n = F_{n+2}}.$$

::: elmelet
**Elméleti háttér — szomszédos tiltások rekurziója és binomiális képlet.**
Ha egy hosszúsági paraméter ($n$) mentén lokális, csak a szomszédokra vonatkozó korlát van (itt `PP` tilos), a szélső elem állapota szerinti bontás *önmagára visszavezető* lineáris rekurziót ad.
*Érdekesség:* Közvetlen kombinatorikus számolással is megkaphatjuk $a_n$-et (vö. 18. feladat, nem szomszédos piros szintek): ha pontosan $k$ piros szint van ($0 \le k \le \lceil n/2 \rceil$), akkor azokat $\binom{n - k + 1}{k}$-féleképpen választhatjuk ki, tehát
$$F_{n+2} = \sum_{k=0}^{\lfloor (n+1)/2 \rfloor} \binom{n - k + 1}{k}$$
— a Fibonacci-számok pontosan a Pascal-háromszög „sekély átlóinak” összegei!
:::

---

## 40. feladat

Mutassuk meg, hogy tetszőleges $1 < m$ egész számra a Fibonacci-sorozat tagjainak $m$-mel vett osztási maradékai periodikus sorozatot alkotnak!

**Megoldás.**

Jelölje $r_n \in \{0, 1, \dots, m - 1\}$ az $F_n$ szám $m$-mel való osztási maradékát ($n \ge 0$), vagyis $r_n \equiv F_n \pmod{m}$.

1. **A sorozat meghatározottsága mindkét irányban:**
   Mivel az összeadás és a kivonás kompatibilis a modulo $m$ kongruenciával:
   - **Előre:** bármely két szomszédos maradék meghatározza a következőt:
     $$r_{n+1} = (r_n + r_{n-1}) \bmod m \qquad (\forall n \ge 1).$$
   - **Visszafelé:** ugyanígy bármely két szomszédos maradék meghatározza az *előzőt* is:
     $$r_{n-1} = (r_{n+1} - r_n) \bmod m \qquad (\forall n \ge 1).$$

2. **A skatulyaelv alkalmazása az $(r_n, r_{n+1})$ párokra:**
   Minden $n \ge 0$-ra tekintsük az egymást követő maradékok $(r_n, r_{n+1})$ párját!
   Mivel $r_n$ is és $r_{n+1}$ is a $\{0, 1, \dots, m - 1\}$ halmaz $m$ lehetséges értékének egyikét veszi fel, az összes lehetséges különböző pár (skatulya) száma véges: pontosan $m \cdot m = m^2$ darab (sőt a $(0, 0)$ pár sosem léphet fel, mert akkor visszafelé lépkedve $r_1 = r_0 = 0$ volna, ellentétben az $r_1 = 1$-gyel, így legfeljebb $m^2 - 1$ pár fordulhat elő).

   Tekintsük az első $m^2 + 1$ darab párt: $(r_0, r_1), (r_1, r_2), \dots, (r_{m^2}, r_{m^2 + 1})$. A **skatulyaelv** szerint van két index, $0 \le i < j \le m^2$, amelyekre a két pár megegyezik:
   $$(r_i, r_{i+1}) = (r_j, r_{j+1}).$$

3. **Periodicitás előre és visszafelé (tiszta periodicitás):**
   Legyen $p = j - i \ge 1$ (valójában $1 \le p \le m^2 - 1$).
   - *Indukcióval előrefelé:* Mivel $r_i = r_j$ és $r_{i+1} = r_{j+1}$, a rekurzió egyértelműsége miatt $r_{i+2} \equiv r_i + r_{i+1} \equiv r_j + r_{j+1} \equiv r_{j+2} \pmod m$, tehát $r_{i+2} = r_{j+2}$, és indukcióval minden $k \ge 0$-ra:
     $$r_{i+k} = r_{j+k} = r_{i+k+p}.$$
   - *Indukcióval visszafelé:* Ha $i > 0$, akkor a visszafelé szóló szabályból:
     $$r_{i-1} \equiv r_{i+1} - r_i \equiv r_{j+1} - r_j \equiv r_{j-1} \pmod m \implies r_{i-1} = r_{j-1}.$$
     Ezt $i$-szer visszafelé alkalmazva eljutunk $0$-ig: $r_0 = r_p$, $r_1 = r_{p+1}$, ..., tehát **minden $n \ge 0$ indexre**:
     $$r_{n + p} = r_n.$$

Így az $(r_n)$ sorozat **tisztán periodikus** (már az elejétől fogva ismétlődik), és a legkisebb periódusa (a Pisano-periódus) legfeljebb $m^2 - 1$. $\blacksquare$
*(Példák: $m = 2$-re $0, 1, 1, 0, 1, 1, \dots$ — periódus $3$; $m = 3$-ra $0, 1, 1, 2, 0, 2, 2, 1, 0, 1, 1, \dots$ — periódus $8$.)*

::: elmelet
**Elméleti háttér — véges determinisztikus állapotgép és megfordíthatóság.**
Ha egy sorozatot egy véges $S$ állapothalmazon (itt $S = \mathbb{Z}_m \times \mathbb{Z}_m$) definiált $f \colon S \to S$ átmenetfüggvény generál ($s_{n+1} = f(s_n)$), akkor a skatulyaelv miatt a sorozat előbb-utóbb ismétli egy állapotát, így *előbb-utóbb periodikussá* válik (ún. „$\rho$-gráf”: egy bevezető szár, majd egy ciklus). Azért **nincs bevezető szár** (azaz ezért *tisztán* periodikus a sorozat), mert az állapotátmenet itt **bijekció** ($(a, b) \mapsto (b, a+b)$ inverze $(u, v) \mapsto (v - u, u)$ mod $m$)! Ha a rekurzió $F_n = F_{n-1} + 2F_{n-2}$ volna mod $4$, ott a szorzás $2$-vel nem invertálható mod $4$, így ott megjelenhetne előzetes nem-periodikus szakasz is!
:::

---

## 41. feladat

Mutasd meg, hogy

a) $F_n^2 - F_{n+1}F_{n-1} = (-1)^{n+1}$.

b) $F_1 + F_2 + \dots + F_n = F_{n+2} - 1$.

c) $F_1^2 + F_2^2 + \dots + F_n^2 = F_n F_{n+1}$.

**Megoldás.**

Mindhárom azonosságot $n \ge 1$ szerinti **teljes indukcióval** bizonyítjuk (és ahol lehetséges, a teleszkopikus és szemléletes bizonyítást is megadjuk).

### (a) Cassini-azonosság: $F_n^2 - F_{n+1}F_{n-1} = (-1)^{n+1}$ ($n \ge 1$)
- *Alapeset ($n = 1$):* Bal oldal: $F_1^2 - F_2 F_0 = 1^2 - 1 \cdot 0 = 1$. Jobb oldal: $(-1)^{1+1} = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):* Tegyük fel, hogy $F_n^2 - F_{n+1}F_{n-1} = (-1)^{n+1}$. Írjuk fel a bal oldalt $(n + 1)$-re, és a legnagyobb indexű tagot ($F_{n+2}$) bontsuk fel a $F_{n+2} = F_{n+1} + F_n$ rekurzióval:
  $$\begin{aligned}
  F_{n+1}^2 - F_{n+2} F_n &= F_{n+1}^2 - (F_{n+1} + F_n) F_n \\
  &= F_{n+1}^2 - F_{n+1}F_n - F_n^2 \\
  &= F_{n+1}(F_{n+1} - F_n) - F_n^2.
  \end{aligned}$$
  A rekurzió szerint $F_{n+1} - F_n = F_{n-1}$, így:
  $$F_{n+1}^2 - F_{n+2} F_n = F_{n+1}F_{n-1} - F_n^2 = -\big(F_n^2 - F_{n+1}F_{n-1}\big) = -(-1)^{n+1} = (-1)^{n+2}. \ \blacksquare$$
  *(Elegáns mátrixos ellenőrzés: $\begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}^n = \begin{pmatrix} F_{n+1} & F_n \\ F_n & F_{n-1} \end{pmatrix}$, ennek determinánsa egyrészt $F_{n+1}F_{n-1} - F_n^2$, másrészt $(-1)^n$, amiből szorzással $(-1)$ mindkét oldalon azonnal adódik az állítás!)*

### (b) Az első $n$ Fibonacci-szám összege: $\sum_{i=1}^n F_i = F_{n+2} - 1$ ($n \ge 1$)
- *Alapeset ($n = 1$):* Bal oldal: $F_1 = 1$. Jobb oldal: $F_3 - 1 = 2 - 1 = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):* Az indukciós feltevés és a $F_{n+2} + F_{n+1} = F_{n+3}$ rekurzió felhasználásával:
  $$\sum_{i=1}^{n+1} F_i = \left(\sum_{i=1}^n F_i\right) + F_{n+1} = (F_{n+2} - 1) + F_{n+1} = (F_{n+2} + F_{n+1}) - 1 = F_{n+3} - 1. \ \blacksquare$$
- *Teleszkopikus bizonyítás:* Mivel $F_i = F_{i+2} - F_{i+1}$, az összeg:
  $$\sum_{i=1}^n (F_{i+2} - F_{i+1}) = F_{n+2} - F_2 = F_{n+2} - 1.$$

### (c) Az első $n$ Fibonacci-szám négyzetösszege: $\sum_{i=1}^n F_i^2 = F_n F_{n+1}$ ($n \ge 1$)
- *Alapeset ($n = 1$):* Bal oldal: $F_1^2 = 1$. Jobb oldal: $F_1 F_2 = 1 \cdot 1 = 1$. Igaz.
- *Indukciós lépés ($n \to n + 1$):*
  $$\sum_{i=1}^{n+1} F_i^2 = F_n F_{n+1} + F_{n+1}^2 = F_{n+1}(F_n + F_{n+1}) = F_{n+1}F_{n+2}. \ \blacksquare$$
- *Geometriai (téglalap-kirakós) szemléltetés:* Kezdjük két egymás mellé tett $1 \times 1$-es ($F_1^2, F_2^2$) négyzettel, amelyek egy $1 \times 2$-es téglalapot adnak; erre rakjuk rá a $2 \times 2$-es ($F_3^2$) négyzetet, így egy $2 \times 3$-as téglalapot kapunk; mellé a $3 \times 3$-ast, így $3 \times 5$-öst, és így tovább — minden lépésben az aktuális $F_i \times F_{i+1}$ téglalap hosszabbik ($F_{i+1}$) oldalához illesztjük az $F_{i+1} \times F_{i+1}$ négyzetet, ami egy $F_{i+1} \times (F_i + F_{i+1}) = F_{i+1} \times F_{i+2}$ téglalapot ad!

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
**Elméleti háttér — Fibonacci-azonosságok bizonyítási eszközei.**
Három klasszikus módszer egészíti ki egymást:
1. *Teljes indukció + rekurzió:* Az $(n+1)$-es tag szétbontása ($F_{n+2} = F_{n+1} + F_n$) az indukciós feltevésre vezet vissza.
2. *Teleszkopikus átírás:* $F_i = F_{i+2} - F_{i+1}$, illetve $F_i^2 = F_i(F_{i+1} - F_{i-1}) = F_i F_{i+1} - F_{i-1}F_i$ — a c) rész így indukció nélkül is teleszkopál: $\sum_{i=1}^n (F_i F_{i+1} - F_{i-1}F_i) = F_n F_{n+1} - F_0 F_1 = F_n F_{n+1}$!
3. *Geometriai és mátrixos értelmezés:* A $Q = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ mátrix hatványozása és determinánsa az a) típusú nemlineáris azonosságokat teszi teljesen átláthatóvá.
:::

---

## 42. feladat

Hány olyan 1000-nél nem nagyobb pozitív egész szám van, amely nem osztható se 2-vel, se 3-mal, se 5-tel.

**Megoldás.**

**$266$ ilyen szám van.**

Legyen az alaphalmaz $U = \{1, 2, \dots, 1000\}$, így $|U| = 1000$.
Definiáljuk a „rossz” halmazokat — azokat a számokat $U$-ban, amelyek oszthatók $2$-vel, $3$-mal, illetve $5$-tel:
- $A_2 = \{x \in U : 2 \mid x\}$,
- $A_3 = \{x \in U : 3 \mid x\}$,
- $A_5 = \{x \in U : 5 \mid x\}$.

A keresett számok pontosan az $U \setminus (A_2 \cup A_3 \cup A_5)$ halmazba tartoznak.

1. **A metszetek meghatározása:**
   Mivel $2, 3, 5$ páronként relatív prímek (különböző prímszámok), egy szám pontosan akkor eleme két vagy három halmaz metszetének, ha osztható a prímek szorzatával! Az $1, \dots, 1000$ intervallumban a $d$-vel osztható számok száma pontosan $\lfloor 1000 / d \rfloor$:
   - Egyes halmazok:
     $$|A_2| = \left\lfloor\frac{1000}{2}\right\rfloor = 500, \qquad |A_3| = \left\lfloor\frac{1000}{3}\right\rfloor = 333, \qquad |A_5| = \left\lfloor\frac{1000}{5}\right\rfloor = 200.$$
   - Páronkénti metszetek:
     $$|A_2 \cap A_3| = |A_6| = \left\lfloor\frac{1000}{6}\right\rfloor = 166,$$
     $$|A_2 \cap A_5| = |A_{10}| = \left\lfloor\frac{1000}{10}\right\rfloor = 100,$$
     $$|A_3 \cap A_5| = |A_{15}| = \left\lfloor\frac{1000}{15}\right\rfloor = 66.$$
   - Hármas metszet:
     $$|A_2 \cap A_3 \cap A_5| = |A_{30}| = \left\lfloor\frac{1000}{30}\right\rfloor = 33.$$

2. **A logikai szita alkalmazása:**
   Az $A_2 \cup A_3 \cup A_5$ unió elemszáma:
   $$\begin{aligned}
   |A_2 \cup A_3 \cup A_5| &= (|A_2| + |A_3| + |A_5|) - (|A_2 \cap A_3| + |A_2 \cap A_5| + |A_3 \cap A_5|) + |A_2 \cap A_3 \cap A_5| \\
   &= (500 + 333 + 200) - (166 + 100 + 66) + 33 \\
   &= 1033 - 332 + 33 = 734.
   \end{aligned}$$
   A keresett számok száma:
   $$|U| - |A_2 \cup A_3 \cup A_5| = 1000 - 734 = \mathbf{266}.$$

*(Gyors becslés-ellenőrzés: minden $30$-as periódusban $\varphi(30) = 30(1-\frac12)(1-\frac13)(1-\frac15) = 8$ ilyen szám van; $1000 = 33 \cdot 30 + 10$, és $33 \cdot 8 = 264$, továbbá az utolsó $10$ számban — $991..1000$, azaz mod $30$: $1..10$ — pontosan $2$ relatív prím van ($1$ és $7$, vagyis $991$ és $997$): $264 + 2 = 266$. ✓)*

::: elmelet
**Elméleti háttér — a logikai szitaformula bizonyítása.**
*Tétel:* Tetszőleges véges $U$ halmaz $A_1, \dots, A_k$ részhalmazaira:
$$\left|U \setminus \bigcup_{i=1}^k A_i\right| = \sum_{I \subseteq \{1,\dots,k\}} (-1)^{|I|} |A_I|.$$
*Bizonyítás (elemek hozzájárulásával):* Vizsgáljunk meg egy tetszőleges $x \in U$ elemet! Tegyük fel, hogy $x$ pontosan $m$ darab $A_i$ halmazban van benne ($0 \le m \le k$).
- Ha $m = 0$ (azaz $x$ jó, egyikben sincs benne), akkor $x$ kizárólag az $I = \emptyset$ tagnál ($A_\emptyset = U$) számít bele az összegbe: $(-1)^0 \cdot 1 = \mathbf{1}$-szer.
- Ha $m \ge 1$ (azaz $x$ rossz), akkor $x \in A_I$ pontosan akkor teljesül, ha $I$ részhalmaza annak a $m$ elemű halmaznak, amelynek elemei tartalmazzák $x$-et. Egy $j$ elemű ilyen $I$ halmaz $(-1)^j$ előjellel számít bele, így $x$ összesített együtthatója a jobb oldalon:
  $$\sum_{j=0}^m (-1)^j \binom{m}{j} = (1 - 1)^m = \mathbf{0}$$
  (a binomiális tételből!). Tehát a jobb oldal minden jó elemet pontosan $1$-szer, minden rossz elemet pontosan $0$-szor számol meg, így valóban a jó elemek számát adja. $\blacksquare$
:::

---

## 43. feladat

Egy szabályos dobókockával 12-szer dobunk. Mennyi a valószínűsége, hogy mind a hat lehetséges szám előfordul a 12 dobás alatt?

**Megoldás.**

**A valószínűség $\dfrac{1\,654\,565}{3\,779\,136} \approx 0{,}4378$ (kb. $43{,}78\%$).**

1. **A valószínűségi modell:**
   A $12$ dobás kimenetele egy $12$ hosszú számsorozat az $\{1, 2, 3, 4, 5, 6\}$ halmazból (azaz egy $\{1, \dots, 12\} \to \{1, \dots, 6\}$ függvény).
   Mivel a dobókocka szabályos, mind a $6^{12} = 2\,176\,782\,336$ sorozat egyformán valószínű. A keresett valószínűség:
   $$P = \frac{\text{kedvező sorozatok száma}}{6^{12}}.$$

2. **A kedvező sorozatok megszámlálása logikai szitával:**
   A „mind a hat szám előfordul” pontosan azokat a dobássorozatokat jelenti, amelyek **szürjektívek** $\{1, \dots, 6\}$-ra.
   Legyen $U = \{1, \dots, 6\}^{12}$ az összes sorozat halmaza ($|U| = 6^{12}$), és minden $j \in \{1, \dots, 6\}$-ra jelölje $B_j$ azon sorozatok halmazát, amelyekből **hiányzik** a $j$-es szám! Ekkor a jó sorozatok halmaza $U \setminus \bigcup_{j=1}^6 B_j$.

   Számoljuk meg az $i$ elemű metszeteket ($0 \le i \le 6$): ha $i$ rögzített szám ($I \subseteq \{1, \dots, 6\}$, $|I| = i$) mindegyike hiányzik a sorozatból, akkor mind a $12$ dobás csak a megmaradt $6 - i$ szám közül kerülhet ki, így:
   $$|B_I| = (6 - i)^{12}.$$
   Mivel $\binom{6}{i}$ módon választhatunk ki $i$ hiányzó számot, a logikai szita-formula alapján a kedvező sorozatok száma:
   $$\begin{aligned}
   N &= \sum_{i=0}^6 (-1)^i \binom{6}{i} (6 - i)^{12} \\
   &= \binom{6}{0} 6^{12} - \binom{6}{1} 5^{12} + \binom{6}{2} 4^{12} - \binom{6}{3} 3^{12} + \binom{6}{4} 2^{12} - \binom{6}{5} 1^{12} + \binom{6}{6} 0^{12} \\
   &= 1 \cdot 2\,176\,782\,336 - 6 \cdot 244\,140\,625 + 15 \cdot 16\,777\,216 - 20 \cdot 531\,441 + 15 \cdot 4\,096 - 6 \cdot 1 + 0 \\
   &= 2\,176\,782\,336 - 1\,464\,843\,750 + 251\,658\,240 - 10\,628\,820 + 61\,440 - 6 \\
   &= \mathbf{953\,029\,440}.
   \end{aligned}$$

3. **A valószínűség és egyszerűsítés:**
   $$P = \frac{953\,029\,440}{2\,176\,782\,336}.$$
   Mivel $953\,029\,440 = 6! \cdot 1\,323\,652$ és $6^{12} = 2^{12} \cdot 3^{12}$, egyszerűsítve $\lnko = 576 = 2^6 \cdot 3^2$-vel:
   $$P = \frac{1\,654\,565}{3\,779\,136} \approx \mathbf{0{,}4378}.$$

::: elmelet
**Elméleti háttér — szürjektív függvények és a másodfajú Stirling-számok.**
Általánosan, az $[n] \to [k]$ **szürjektív függvények** száma a hiányzó értékek halmazaira alkalmazott logikai szitával:
$$\operatorname{Surj}(n, k) = \sum_{i=0}^k (-1)^i \binom{k}{i} (k - i)^n = k! \cdot S(n, k),$$
ahol $S(n, k)$ a **másodfajú Stirling-szám**, vagyis egy $n$ elemű halmaz $k$ darab nem üres, *címkézetlen* részre való particionálásainak száma (mivel a $k$ részhalmazt $k!$-féleképpen rendelhetjük hozzá a $[k]$ elemeihez, hogy szürjektív függvényt kapjunk). A fenti képletből közvetlen explicit összeg adódik $S(n, k)$-ra is: $S(n, k) = \frac{1}{k!} \sum_{i=0}^k (-1)^i \binom{k}{i} (k - i)^n$.
:::

---

## 44. feladat

a) Mennyi a 3-mal vagy 5-tel vagy 7-tel osztható egészek száma 1-től 1000-ig?

b) Mennyi a 3-mal vagy 5-tel vagy 7-tel osztható egészek összege 1-től 1000-ig?

**Megoldás.**

Legyen $U = \{1, 2, \dots, 1000\}$, és jelölje $A_d$ az $U$-beli, $d$-vel osztható egészek halmazát. Mivel $3, 5, 7$ páronként relatív prímek, a közös többszörösök egyszerűen a szorzatok ($15, 21, 35, 105$).

### (a) A 3-mal, 5-tel vagy 7-tel osztható számok darabszáma: $543$

Itt az unió, $|A_3 \cup A_5 \cup A_7|$ elemszámát keressük! Minden $d$-re $|A_d| = \lfloor 1000 / d \rfloor$:
- $|A_3| = \lfloor 1000/3 \rfloor = 333$, $\quad |A_5| = \lfloor 1000/5 \rfloor = 200$, $\quad |A_7| = \lfloor 1000/7 \rfloor = 142$;
- $|A_{15}| = \lfloor 1000/15 \rfloor = 66$, $\quad |A_{21}| = \lfloor 1000/21 \rfloor = 47$, $\quad |A_{35}| = \lfloor 1000/35 \rfloor = 28$;
- $|A_{105}| = \lfloor 1000/105 \rfloor = 9$.

A logikai szita-formulával (vigyázat: most az **uniót** kérdezik, tehát az első tagok pozitívak!):
$$|A_3 \cup A_5 \cup A_7| = (333 + 200 + 142) - (66 + 47 + 28) + 9 = 675 - 141 + 9 = \mathbf{543}.$$

### (b) A 3-mal, 5-tel vagy 7-tel osztható számok összege: $272\,066$

A logikai szita-formula **nemcsak elemszámokra**, hanem tetszőleges **súlyozott összegekre** (így a számok saját értékének összegére!) is pontosan ugyanazzal az előjel-váltakozással érvényes! Valóban: ha minden $x \in A_3 \cup A_5 \cup A_7$ elemet az $x$ értékével súlyozunk, akkor $x$ pontosan $1$-szer szerepel a végösszegben (ha $m \ge 1$ halmazban van benne, akkor $\sum_{j=1}^m (-1)^{j-1}\binom{m}{j} = 1$-szer számítódik!).

Jelölje $S(d)$ az $1$-től $1000$-ig terjedő, $d$-vel osztható számok összegét! Ha $k = \lfloor 1000 / d \rfloor$, akkor ezek a $d, 2d, \dots, kd$ számok, amelyek összege egy számtani sorozat összege:
$$S(d) = d + 2d + \dots + kd = d(1 + 2 + \dots + k) = d \cdot \frac{k(k + 1)}{2}.$$

Számoljuk ki $S(d)$-t mind a hét osztóra:

| $d$ | $3$ | $5$ | $7$ | $15$ | $21$ | $35$ | $105$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $k = \lfloor 1000/d \rfloor$ | $333$ | $200$ | $142$ | $66$ | $47$ | $28$ | $9$ |
| $\frac{k(k+1)}{2}$ | $55\,611$ | $20\,100$ | $10\,153$ | $2\,211$ | $1\,128$ | $406$ | $45$ |
| $S(d) = d \cdot \frac{k(k+1)}{2}$ | $166\,833$ | $100\,500$ | $71\,071$ | $33\,165$ | $23\,688$ | $14\,210$ | $4\,725$ |

Behelyettesítve a szita-formulába:
$$\begin{aligned}
\sum_{x \in A_3 \cup A_5 \cup A_7} x &= \big(S(3) + S(5) + S(7)\big) - \big(S(15) + S(21) + S(35)\big) + S(105) \\
&= (166\,833 + 100\,500 + 71\,071) - (33\,165 + 23\,688 + 14\,210) + 4\,725 \\
&= 338\,404 - 71\,063 + 4\,725 = \mathbf{272\,066}.
\end{aligned}$$

::: elmelet
**Elméleti háttér — a súlyozott logikai szita.**
Legyen $w \colon U \to \mathbb{R}$ tetszőleges súlyfüggvény, és jelölje $w(H) := \sum_{x \in H} w(x)$ egy $H \subseteq U$ részhalmaz súlyösszegét! A 42. feladat elméleti hátterében adott bizonyítás szó szerint átvihető: mivel minden $x \in \bigcup_{i=1}^k A_i$ elemhez az unióbeli összeg $\sum_{\emptyset \neq I} (-1)^{|I|-1} \mathbf{1}_{x \in A_I} = 1 - (1 - 1)^m = 1$ együtthatót rendel, azért
$$\sum_{x \in \bigcup_{i=1}^k A_i} w(x) = \sum_{\emptyset \neq I \subseteq \{1,\dots,k\}} (-1)^{|I| - 1} w(A_I).$$
Az elemszám ennek a $w(x) \equiv 1$ speciális esete, itt pedig a $w(x) = x$ választást használtuk!
:::

---

## 45. feladat

Bizonyítsd be, hogy $0 < k < m$ esetén $\sum_{i=k}^{m} F_i F_{i+3}$ összetett szám.

**Megoldás.**

*(Feltesszük, hogy $k, m$ egészek, így $0 < k < m$ azt jelenti, hogy $k \ge 1$ és $m \ge k + 1 \ge 2$.)*

1. **Teleszkopikus átalakítás a Fibonacci-rekurzióval:**
   Vegyük észre, hogy a két tényező ($F_i$ és $F_{i+3}$) egyaránt kifejezhető a közbülső két szomszédos Fibonacci-szám, $F_{i+2}$ és $F_{i+1}$ segítségével!
   - A $F_{i+2} = F_{i+1} + F_i$ rekurzióból: $F_i = F_{i+2} - F_{i+1}$.
   - A $F_{i+3} = F_{i+2} + F_{i+1}$ rekurzió pontosan ezt a két tagot adja össze!
   Szorozzuk össze a kettőt az $(a - b)(a + b) = a^2 - b^2$ azonossággal:
   $$F_i F_{i+3} = (F_{i+2} - F_{i+1})(F_{i+2} + F_{i+1}) = F_{i+2}^2 - F_{i+1}^2.$$

2. **Az összeg kiszámítása teleszkopálással:**
   Helyettesítsük be ezt az összeget:
   $$\begin{aligned}
   \sum_{i=k}^m F_i F_{i+3} &= \sum_{i=k}^m \big(F_{i+2}^2 - F_{i+1}^2\big) \\
   &= (F_{k+2}^2 - F_{k+1}^2) + (F_{k+3}^2 - F_{k+2}^2) + \dots + (F_{m+2}^2 - F_{m+1}^2) \\
   &= F_{m+2}^2 - F_{k+1}^2.
   \end{aligned}$$

3. **Szorzattá bontás és annak igazolása, hogy mindkét tényező $> 1$:**
   Alkalmazzuk újra a két négyzet különbségének azonosságát:
   $$\sum_{i=k}^m F_i F_{i+3} = F_{m+2}^2 - F_{k+1}^2 = (F_{m+2} - F_{k+1})(F_{m+2} + F_{k+1}).$$
   Mutassuk meg, hogy ez egy valódi nemtriviális szorzat, azaz mindkét tényező legalább $2$ egész szám!
   - Mivel $0 < k < m$ egész számok, azért $k \ge 1$, $k + 1 \le m$ és $m \ge 2$.
   - A Fibonacci-sorozat $n \ge 1$-re monoton növő ($1 = F_1 \le F_2 < F_3 < F_4 < \dots$), így $k + 1 \le m$ miatt $F_{k+1} \le F_m$.
   - Ezért az első tényező:
     $$F_{m+2} - F_{k+1} \ge F_{m+2} - F_m = F_{m+1} \ge F_3 = 2 > 1$$
     (mivel $m \ge 2 \implies m + 1 \ge 3$).
   - A második tényező pedig szigorúan nagyobb az elsőnél:
     $$F_{m+2} + F_{k+1} > F_{m+2} - F_{k+1} \ge 2.$$
   Mivel két $1$-nél nagyobb pozitív egész szorzataként állítottuk elő, az összeg **összetett szám**. $\blacksquare$

*(Példa: $k = 1, m = 2$-re $F_1 F_4 + F_2 F_5 = 1 \cdot 3 + 1 \cdot 5 = 8 = (F_4 - F_2)(F_4 + F_2) = (3 - 1)(3 + 1) = 2 \cdot 4$. ✓)*

::: elmelet
**Elméleti háttér — miért volt szükség az $0 < k < m$ feltételre?**
Ha $k = m$ volna megengedve, egyetlen tagból állna az összeg: például $k = m = 1$-re $F_1 F_4 = 1 \cdot 3 = 3$, ami prímszám! Valóban, $k = m = 1$ esetén $F_3 - F_2 = 2 - 1 = 1$, vagyis az első tényező pontosan $1$-re csökkenne. Általánosan, ha egy összetettséget bizonyító feladatban két tényezőre bontunk ($A \cdot B$), sosem elég felírni a szorzatot: mindig gondosan ellenőrizni kell, hogy egyik tényező sem $\pm 1$ és egyik sem $0$!
:::

---

## 46. feladat

Hány olyan 10 hosszú karaktersorozat készíthető a (26 betűből álló) angol ábécé nagybetűiből, mely tartalmaz A-t, B-t és C-t is? *Tehát például a MATEMATBSC egy ilyen karaktersorozat.*

**Megoldás.**

**$3\,848\,432\,413\,980$ ilyen karaktersorozat van.**

Legyen $U$ az összes $10$ hosszú, a $26$ angol nagybetűből álló karaktersorozat halmaza: $|U| = 26^{10}$.
A „tartalmaz A-t, B-t és C-t is” feltételt nehéz közvetlenül számolni, mert nem tudjuk, hány A, B, C szerepel és milyen pozíciókon. Ezért a **komplementer tulajdonságokra** alkalmazzuk a **logikai szita-formulát**:
- $H_A$: azon szavak halmaza $U$-ban, amelyekben **nem szerepel** az `A` betű.
- $H_B$: azon szavak halmaza $U$-ban, amelyekben **nem szerepel** a `B` betű.
- $H_C$: azon szavak halmaza $U$-ban, amelyekben **nem szerepel** a `C` betű.

A keresett szavak pontosan az $U \setminus (H_A \cup H_B \cup H_C)$ halmazba esnek!

Számoljuk meg a halmazokat és metszeteiket:
- **Egy tiltott betű ($|H_A|, |H_B|, |H_C|$):** Ha az adott betű nem szerepelhet, mind a $10$ helyre a maradék $26 - 1 = 25$ betűből választhatunk: $|H_A| = |H_B| = |H_C| = 25^{10}$. ($\binom{3}{1} = 3$ eset.)
- **Két tiltott betű ($|H_A \cap H_B|$ stb.):** Mind a $10$ helyre a maradék $26 - 2 = 24$ betűből választunk: $24^{10}$. ($\binom{3}{2} = 3$ eset.)
- **Mindhárom betű tiltva ($|H_A \cap H_B \cap H_C|$):** Mind a $10$ helyre a maradék $26 - 3 = 23$ betűből választunk: $23^{10}$. ($\binom{3}{3} = 1$ eset.)

A logikai szita-formulával:
$$\begin{aligned}
N &= 26^{10} - 3 \cdot 25^{10} + 3 \cdot 24^{10} - 23^{10} \\
&= 141\,167\,095\,653\,376 - 3 \cdot 95\,367\,431\,640\,625 + 3 \cdot 63\,403\,380\,965\,376 - 41\,426\,511\,213\,649 \\
&= 141\,167\,095\,653\,376 - 286\,102\,294\,921\,875 + 190\,210\,142\,896\,128 - 41\,426\,511\,213\,649 \\
&= \mathbf{3\,848\,432\,413\,980}
\end{aligned}$$
*(ez az összes $10$-betűs szó kb. $2{,}73\%$-a).*

::: elmelet
**Elméleti háttér — szita „legalább egyszer szerepel” típusú feltételekre.**
Ha egy $n$ hosszúságú, $k$ betűs ábécéből alkotott szóban $r$ darab kitüntetett betűnek ($r \le k$) mindegyikének szerepelnie kell legalább egyszer, akkor a tiltott betűhalmazokra felírt szita azonnal zárt képletet ad:
$$\sum_{j=0}^r (-1)^j \binom{r}{j} (k - j)^n.$$
Figyeljük meg, hogy $r = k$ esetén ez pontosan a $k!\,S(n, k)$ szürjekció-formula (43. feladat)!
:::

---

## 47. feladat

Hányféleképpen fedhetünk le egy $2 \times n$-es táblát $1 \times 2$-es dominókkal?

**Megoldás.**

**$F_{n+1}$ féleképpen** ($n \ge 1$-re; és $t_0 = 1 = F_1$ az üres $2 \times 0$-s táblára).

Jelölje $t_n$ a $2 \times n$-es tábla $1 \times 2$-es (és $2 \times 1$-es forgatott) dominókkal való hézag- és átfedésmentes lefedéseinek számát ($n \ge 1$).

1. **Kezdőértékek ($n = 1, 2$):**
   - $n = 1$ ($2 \times 1$-es oszlop): egyetlen függőleges dominóval fedhető le $\implies t_1 = 1$.
   - $n = 2$ ($2 \times 2$-es négyzet): vagy két függőleges, vagy két vízszintes dominóval fedhető le $\implies t_2 = 2$.

2. **Rekurzió felállítása ($n \ge 3$):**
   Vizsgáljuk meg a tábla **bal szélső oszlopát**, pontosabban a bal felső mező lefedését! Ez a mező csak kétféleképpen lehet lefedve:
   - **1. eset: A bal felső mezőt egy FÜGGŐLEGES dominó fedi.**
     Ez a dominó egyben a bal alsó mezőt is lefedi, tehát az egész első oszlopot kitölti. A megmaradó fedetlen rész egy $2 \times (n - 1)$-es téglalap, amely tetszőleges módon lefedhető tovább: ez **$t_{n-1}$** lehetőség.
   - **2. eset: A bal felső mezőt egy VÍZSZINTES dominó fedi.**
     Ez a dominó az első sor első két mezőjét foglalja el. Mi történhet most a bal alsó mezővel? Függőleges dominó nem fedheti (a felette lévő mező már foglalt!), tehát **a bal alsó mezőt is kötelezően egy vízszintes dominónak kell fednie**, amely a második sor első két mezőjét foglalja el!
     E két vízszintes dominó tehát teljesen lefedi az első két oszlopot, a megmaradó rész pedig egy $2 \times (n - 2)$-es téglalap: ez **$t_{n-2}$** lehetőség.

   A két eset diszjunkt (a bal felső mezőre illeszkedő dominó iránya egyértelműen szétválasztja őket) és kimeríti az összes lehetőséget, tehát:
   $$t_n = t_{n-1} + t_{n-2} \qquad (n \ge 3), \qquad t_1 = 1,\ t_2 = 2.$$
   *(Ha $t_0 = 1$-et felveszünk, $n = 2$-re is működik: $t_2 = t_1 + t_0 = 1 + 1 = 2$.)*

3. **Azonosítás a Fibonacci-sorozattal:**
   Mivel $F_1 = 1, F_2 = 1, F_3 = 2$ és a rekurzió is megegyezik, indukcióval minden $n \ge 1$-re:
   $$\mathbf{t_n = F_{n+1}}.$$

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
**Elméleti háttér — csempézések bijekciója és rekurziója.**
Érdemes észrevenni a közvetlen **bijekciót** a 39. feladat ($n$ emeletes ház piros/kék színezése szomszédos piros nélkül) és e feladat között: ha a $2 \times n$-es tábla dominóit egy $1 \times n$-es csík lefedéseként olvassuk ($1$-es lépés: függőleges dominó; $2$-es lépés: két vízszintes dominó párban), pontosan ugyanazt az $a_n = a_{n-1} + a_{n-2}$ rekurziót kapjuk, $t_n = F_{n+1}$ értékkel (míg $a_n = F_{n+2}$ egy $n + 1$-es hosszúságnak felel meg, mert ott $1$-gyel több kezdeti választás volt!).
:::

---

## 48. feladat

$2n$ darab kártyalapon az $1, 1, 2, 2, \dots, n, n$ számok szerepelnek (az azonos számot tartalmazó kártyák teljesen egyformák). Hányféleképpen képezhetünk segítségükkel egy $2n$ hosszú számsorozatot úgy, hogy azonos számok nem állhatnak közvetlenül egymás után?

**Megoldás.**

**$\displaystyle\sum_{k=0}^{n} (-1)^k \binom{n}{k} \frac{(2n - k)!}{2^{\,n-k}}$ féleképpen.**

Alkalmazzuk a **logikai szita-formulát** és a **blokkosítást**!

1. **Alaphalmaz ($U$) és rossz halmazok ($A_i$):**
   - Legyen $U$ a $2n$ kártyalap *összes* lehetséges $2n$ hosszú sorozatának halmaza (megkötés nélkül). Ez egy ismétléses permutáció $2n$ elemmel, amelyben mind az $n$ különböző szám $2$-szer szerepel:
     $$|U| = \frac{(2n)!}{(2!)^n} = \frac{(2n)!}{2^n}.$$
   - Minden $i \in \{1, 2, \dots, n\}$-re jelölje $A_i$ azon sorozatok halmazát $U$-ban, amelyekben a két $i$-es kártya **közvetlenül egymás mellett** áll!
   A jó sorozatok pontosan az $U \setminus \bigcup_{i=1}^n A_i$ halmaz elemei.

2. **A $k$-szoros metszetek kiszámítása ($0 \le k \le n$):**
   Rögzítsünk egy $k$ elemű $I \subseteq \{1, 2, \dots, n\}$ halmazt! Számoljuk meg $|A_I|$-t, vagyis azon sorozatok számát, amelyekben minden $i \in I$-re a két $i$-es egymás mellett áll!
   - Minden $i \in I$ esetén ragasszuk össze a két $i$-es kártyát egyetlen $[ii]$ **blokká** (mivel a két kártya egyforma, a blokkon belül csak $1$-féle sorrend van!).
   - Így a $2n$ kártyalapból $k$ darab pár összevonásával összesen $2n - k$ darab objektumunk marad:
     - $k$ darab különböző $[ii]$ blokk ($1$-$1$ példányban),
     - $n - k$ darab „szabad” számpár, amelyek továbbra is $2$-$2$ egyforma kártyából állnak (és ezek akár állhatnak egymás mellett, akár nem).
   - E $2n - k$ objektum összes sorrendjének száma (ismétléses permutációval):
     $$|A_I| = \frac{(2n - k)!}{2^{\,n-k}}.$$

3. **A szita-formula felírása:**
   Mivel $|A_I|$ értéke kizárólag $|I| = k$-tól függ, és $\binom{n}{k}$-féleképpen választhatunk $k$ darab egymás mellett álló számpárt, a szita-formula szerint a jó sorozatok száma:
   $$N = \sum_{k=0}^n (-1)^k \binom{n}{k} \frac{(2n - k)!}{2^{\,n-k}}.$$

4. **Kis értékek ellenőrzése:**
   - $n = 1$: $\frac{2!}{2} - \frac{1!}{1} = 1 - 1 = 0$ (a két $1$-es kártya kénytelen egymás mellett állni). ✓
   - $n = 2$: $\frac{4!}{4} - 2 \cdot \frac{3!}{2} + 1 \cdot \frac{2!}{1} = 6 - 6 + 2 = 2$ (valóban csak a `1212` és `2121` sorozatok jók!). ✓
   - $n = 3$: $\frac{6!}{8} - 3 \cdot \frac{5!}{4} + 3 \cdot \frac{4!}{2} - \frac{3!}{1} = 90 - 90 + 36 - 6 = 30$. ✓
   - $n = 4$: $\frac{8!}{16} - 4\frac{7!}{8} + 6\frac{6!}{4} - 4\frac{5!}{2} + 4! = 2520 - 2520 + 1080 - 240 + 24 = 864$. ✓

::: elmelet
**Elméleti háttér — az első két tag kioltása és a blokk-szita.**
Érdekes megfigyelni a fenti értékeknél, hogy az első két tag ($k = 0$ és $k = 1$) értéke *mindig megegyezik*:
$$\frac{(2n)!}{2^n} - n \frac{(2n - 1)!}{2^{n-1}} = \frac{(2n)! - 2n(2n-1)!}{2^n} = 0!$$
(Mert az átlagos sorozatban a két $1$-es esélye a szomszédságra $1/n$ körüli, összegük $n$-szer éppen $1$.) Ezért az összeg tulajdonképpen $k = 2$-től indul! Az ilyen, blokkosítással kombinált szitaformula általánosan is működik többpéldányos betűkkel, például ha arra vagyunk kíváncsiak, hány szónak nincs két azonos szomszédos betűje.
:::

---

## 49. feladat

Egy turista minden nap egyet vásárol az alábbi áruk közül: fagylalt (1 Ft), gyümölcslé (2 Ft), képeslap (2 Ft). Hányféleképpen költhet így el 150 forintot?

**Megoldás.**

**$\dfrac{2^{151} + 1}{3}$ féleképpen.**

*(Megjegyzés: Mivel minden nap egy árut vásárol, a vásárlások **sorrendje** számít — például (fagyi, gyümölcslé) és (gyümölcslé, fagyi) különböző elköltési módok, ráadásul a két $2$ Ft-os áru is különböző.)*

Jelölje $a_n$ az $n$ forint elköltésének lehetséges módjainak számát ($n \ge 0$).

1. **Kezdőértékek ($n = 0, 1, 2$):**
   - $a_0 = 1$ ($0$ Ft elköltése $1$ mód: $0$ napon vásárolunk).
   - $a_1 = 1$ ($1$ Ft-ból csak egyetlen fagylalt vehető).
   - $a_2 = 3$ (vehet $2$ nap alatt fagyit–fagyit, vagy $1$ nap alatt gyümölcslevet, vagy képeslapot).

2. **Rekurzió felállítása ($n \ge 2$):**
   Tekintsük az **első napi** vásárlást ($n \ge 2$)! Három egymást kizáró lehetőség van:
   - Ha az első nap **fagylaltot** vesz ($1$ Ft), marad $n - 1$ Ft-ja, amit $a_{n-1}$-féleképpen költhet el.
   - Ha az első nap **gyümölcslevet** vesz ($2$ Ft), marad $n - 2$ Ft-ja, amit $a_{n-2}$-féleképpen költhet el.
   - Ha az első nap **képeslapot** vesz ($2$ Ft), marad $n - 2$ Ft-ja, amit $a_{n-2}$-féleképpen költhet el.
   Összeadva a diszjunkt eseteket:
   $$a_n = a_{n-1} + 2a_{n-2} \qquad (n \ge 2), \qquad a_0 = 1,\ a_1 = 1.$$

3. **A másodrendű lineáris rekurzió megoldása karakterisztikus egyenlettel:**
   Keressük a megoldást $q^n$ alakban ($q \neq 0$):
   $$q^n = q^{n-1} + 2q^{n-2} \iff q^2 - q - 2 = 0 \iff (q - 2)(q + 1) = 0.$$
   A karakterisztikus egyenlet két **különböző** gyöke: $q_1 = 2$ és $q_2 = -1$.
   Ezért a rekurzió minden megoldása (így $a_n$ is) felírható
   $$a_n = \alpha \cdot 2^n + \beta \cdot (-1)^n$$
   alakban. Határozzuk meg $\alpha$-t és $\beta$-t a kezdőértékekből ($n = 0$ és $n = 1$):
   $$\begin{cases}
   n = 0: & \alpha + \beta = 1 \\
   n = 1: & 2\alpha - \beta = 1
   \end{cases}$$
   Adjuk össze a két egyenletet: $3\alpha = 2 \implies \alpha = \frac{2}{3}$. Ezt az elsőbe visszahelyettesítve: $\beta = 1 - \frac{2}{3} = \frac{1}{3}$.
   Így minden $n \ge 0$-ra:
   $$a_n = \frac{2}{3} \cdot 2^n + \frac{1}{3} \cdot (-1)^n = \frac{2^{n+1} + (-1)^n}{3}.$$
   *(Ellenőrzés kis $n$-re: $a_0 = \frac{2+1}{3} = 1$, $a_1 = \frac{4-1}{3} = 1$, $a_2 = \frac{8+1}{3} = 3$, $a_3 = \frac{16-1}{3} = 5$; valóban $a_3 = a_2 + 2a_1 = 3 + 2 = 5$. ✓)*

4. **Behelyettesítés $n = 150$-re:**
   Mivel $150$ páros, $(-1)^{150} = +1$, így:
   $$a_{150} = \frac{2^{151} + (-1)^{150}}{3} = \mathbf{\frac{2^{151} + 1}{3}}.$$

::: elmelet
**Elméleti háttér — miért adja az $\alpha q_1^n + \beta q_2^n$ képlet az ÖSSZES megoldást?**
Az $a_n = c_1 a_{n-1} + c_2 a_{n-2}$ ($c_2 \neq 0$) rekurzió megoldásai vektorteret alkotnak (két megoldás összege és skalárszorosa is megoldás), és mivel $(a_0, a_1)$ egyértelműen meghatározza a teljes sorozatot, ez a vektortér $2$-dimenziós. Ha $q_1 \neq q_2$ a $q^2 - c_1 q - c_2 = 0$ egyenlet gyökei, akkor mind $q_1^n$, mind $q_2^n$ kielégíti a rekurziót (mert $q_i^n = c_1 q_i^{n-1} + c_2 q_i^{n-2} \iff q_i^2 = c_1 q_i + c_2$), és a $\begin{cases} \alpha + \beta = a_0 \\ \alpha q_1 + \beta q_2 = a_1 \end{cases}$ rendszer determinánsa $q_2 - q_1 \neq 0$, tehát bármely $(a_0, a_1)$ kezdőpárhoz létezik egyértelmű $(\alpha, \beta)$.
:::

---

## 50. feladat

Az $a, b, c, d$ betűkből hány db $n$ hosszú szót képezhetünk, ha az $a$ és $b$ betűk egyike után sem állhat közvetlenül a $c$ és $d$ betűk egyike sem?

**Megoldás.**

**$(n + 1)\,2^n$ darab ilyen szó képezhető** (minden $n \ge 0$-ra).

Vizsgáljuk meg a tiltott szomszédság szerkezeti következményét! A szabály szerint tiltottak az $ac, ad, bc, bd$ részszavak (azaz $\{a, b\}$-beli betűt nem követhet közvetlenül $\{c, d\}$-beli betű).

1. **A jó szavak szerkezete:**
   - **Szükségesség:** Tegyük fel, hogy egy $n$ hosszú szó jó, és előfordul benne $\{a, b\}$-beli betű. Legyen az **első** $\{a, b\}$-beli betű a $(k + 1)$-edik pozíción ($0 \le k \le n - 1$).
     - Az előtte lévő $k$ helyen kizárólag $c$ vagy $d$ betű állhat.
     - Mi állhat a $(k + 1)$-edik pozíció *után*? A $(k + 2)$-edik helyen *nem* állhat $c$ vagy $d$ (tiltott!), tehát ott is csak $a$ vagy $b$ állhat; ebből indukcióval a szó végéig *minden* további betű csak $a$ vagy $b$ lehet!
     Ha pedig egyáltalán nincs $\{a, b\}$-beli betű a szóban, akkor mind az $n$ betű $c$ vagy $d$ (ez a $k = n$ eset).
   - **Elégségesség:** Fordítva, ha egy szó először $k$ darab $\{c, d\}$-beli betűből, majd $n - k$ darab $\{a, b\}$-beli betűből áll ($0 \le k \le n$), akkor sehol sem áll $\{a, b\}$ után közvetlenül $\{c, d\}$!

   Tehát egy szó **akkor és csak akkor** jó, ha egy $k$ hosszú $\{c, d\}$-szóból és egy azt követő $(n - k)$ hosszú $\{a, b\}$-szóból áll valamely $k \in \{0, 1, \dots, n\}$-re!

2. **Leszámlálás:**
   Rögzített $k \in \{0, 1, \dots, n\}$-re:
   - az első $k$ helyre $2^k$-féleképpen választhatunk $c$ és $d$ közül,
   - az utolsó $n - k$ helyre $2^{n - k}$-féleképpen választhatunk $a$ és $b$ közül.
   A szorzási szabály szerint adott $k$-ra $2^k \cdot 2^{n-k} = 2^n$ szó van. Mivel a különböző $k$ értékek diszjunkt halmazokat adnak (hiszen $k$ az első $\{a,b\}$ előtti betűk száma, ami egyértelmű!), összegezve $k = 0$-tól $n$-ig ($n + 1$ tag):
   $$\sum_{k=0}^n 2^k \cdot 2^{n-k} = \sum_{k=0}^n 2^n = \mathbf{(n + 1)\,2^n}.$$
   *(Ellenőrzés: $n = 0 \to 1$; $n = 1 \to 4$; $n = 2 \to 3 \cdot 4 = 12$ — valóban a $16$ kétbetűs szóból a $4$ tiltott $ac, ad, bc, bd$ esik ki. ✓)*

   *(Alternatív út rekurzióval: $s_n = 2s_{n-1} + 2^n$ — mert ha a vége $a$ vagy $b$, előtte tetszőleges jó szó állhat: $2s_{n-1}$, ha a vége $c$ vagy $d$, az egész szó $c,d$-ből áll: $2^n$ — és ebből $s_0 = 1$-gyel indukcióval $(n+1)2^n$!)*

::: elmelet
**Elméleti háttér — monoton állapotátmenet és két gyöktényező egybeesése.**
Az $\{c, d\} \to \{a, b\}$ átmenet megengedett, a visszaút tilos: ez egy kétállapotú véges automata, amelyben nincs visszacsatolás! Az ehhez tartozó $s_n = 2s_{n-1} + 2^n$ rekurziót homogénné téve ($s_n - 4s_{n-1} + 4s_{n-2} = 0$) a karakterisztikus egyenlet $(q - 2)^2 = 0$, amelynek a $2$ **kétszeres gyöke** — pontosan ezért jelenik meg a megoldásban az $(A + Bn)2^n = (1 + n)2^n$ lineáris tényező!
:::

---

## 51. feladat

Hányféleképpen bonthatunk fel egy konvex $n$-szöget egymást nem metsző átlókkal háromszögekre?

**Megoldás.**

**$C_{n-2} = \dfrac{1}{n - 1}\dbinom{2n - 4}{n - 2}$ féleképpen** ($n \ge 3$-ra).

Jelölje $T_n$ a rögzített csúcsú (címkézett) konvex $n$-szög háromszögeléseinek számát ($n \ge 3$), és vezessük be konvencióként a $T_2 = 1$ értéket (egy elfajult „kétszög”, azaz egyetlen oldal $1$-féleképpen „háromszögelhető”, $0$ darab háromszöggel).

1. **Kis értékek:**
   - $n = 3$ (háromszög): már háromszög, $0$ átló húzható be $\implies T_3 = 1$.
   - $n = 4$ (négyszög): a két átló egyike választható $\implies T_4 = 2$.
   - $n = 5$ (ötszög): minden átló $5$ van, két nem metsző átló egy csúcsból indulhat ($5$-féle) $\implies T_5 = 5$.

2. **Rekurzió felállítása ($n \ge 3$):**
   Számozzuk meg a konvex $n$-szög csúcsait körüljárás szerint $1, 2, \dots, n$-nel, és tekintsük az $\{1, n\}$ **alapoldalt**!
   A sokszög bármely háromszögelésében az $\{1, n\}$ oldal **pontosan egyetlen háromszögnek** az oldala. Ennek a háromszögnek a harmadik csúcsa a maradék csúcsok egyike: valamely $k \in \{2, 3, \dots, n - 1\}$.
   Ez az $\triangle(1, k, n)$ háromszög két, egymástól független, kisebb konvex sokszögre vágja szét a maradék részt:
   - a bal oldalon az $1, 2, \dots, k$ csúcsok által alkotott **$k$-szögre** (amely $T_k$-féleképpen háromszögelhető; ha $k = 2$, ez csak az $12$ oldal, $T_2 = 1$),
   - a jobb oldalon a $k, k+1, \dots, n$ csúcsok által alkotott **$(n - k + 1)$-szögre** (amely $T_{n - k + 1}$-féleképpen háromszögelhető; ha $k = n - 1$, ez csak az $(n-1)n$ oldal, $T_2 = 1$).
   Mivel a $k$ csúcs választásai ($2 \le k \le n - 1$) páronként kizárják egymást, és rögzített $k$-nál a két oldal függetlenül háromszögelhető:
   $$T_n = \sum_{k=2}^{n-1} T_k \, T_{n - k + 1} \qquad (n \ge 3), \qquad T_2 = 1.$$

3. **Kapcsolat a Catalan-számokkal és a zárt alak:**
   Vezessük be a $C_m := T_{m + 2}$ sorozatot ($m = n - 2 \ge 0$). Ekkor $C_0 = T_2 = 1$, és $i = k - 2$ ($0 \le i \le m - 1$) helyettesítéssel:
   $$C_m = T_{m+2} = \sum_{k=2}^{m+1} T_k T_{m+3-k} = \sum_{i=0}^{m-1} T_{i+2} T_{(m-1-i)+2} = \sum_{i=0}^{m-1} C_i C_{m-1-i}.$$
   Ez pontosan a **Catalan-számok** rekurziója! Az **52. feladatban** levezetett $C_m = \frac{1}{m+1}\binom{2m}{m}$ zárt képletet $m = n - 2$-re alkalmazva:
   $$T_n = C_{n-2} = \mathbf{\frac{1}{n - 1}\binom{2n - 4}{n - 2}}.$$
   *(Ellenőrzés: $T_3 = C_1 = 1$, $T_4 = C_2 = \frac{1}{3}\binom{4}{2} = 2$, $T_5 = C_3 = \frac{1}{4}\binom{6}{3} = 5$, $T_6 = C_4 = \frac{1}{5}\binom{8}{4} = 14$. ✓)*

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
**Elméleti háttér — a Catalan-rekurzió anatómiája.**
A $C_m = \sum_{i=0}^{m-1} C_i C_{m-1-i}$ nemlineáris (konvolúciós) rekurzió akkor bukkan fel, amikor egy struktúra **első (vagy kitüntetett) építőeleme** pontosan két független, ugyanilyen típusú kisebb részstruktúrára bontja a feladatot (itt az $\{1, n\}$ oldalhoz tartozó $\triangle(1, k, n)$ háromszög vágja két kisebb sokszögre az $n$-szöget). Az Euler-féle háromszögelési probléma (1751) volt a Catalan-számok történetének legelső feladata!
:::

---

## 52. feladat

Hányféleképpen zárójelezhetünk egy $n$ tényezős szorzatot? A tényezők sorrendjét nem változtatjuk meg, és minden szorzást két tényező között végzünk; egy tényező lehet változó vagy már zárójelezett kifejezés.

**Megoldás.**

**$C_{n-1} = \dfrac{1}{n}\dbinom{2n - 2}{n - 1}$ féleképpen** ($n \ge 1$-re).

*(Példák: $n = 1$-re $x_1 \to 1$; $n = 2$-re $(x_1 x_2) \to 1$; $n = 3$-ra $((x_1 x_2)x_3)$ és $(x_1(x_2 x_3)) \to 2$; $n = 4$-re $5$ zárójelezés.)*

### 1. Rekurzió felállítása ($P_n = C_{n-1}$)

Jelölje $P_n$ az $n$ tényezős $x_1 x_2 \cdots x_n$ szorzat helyes zárójelezéseinek számát ($P_1 = 1$).
Ha $n \ge 2$, nézzük a **legutoljára elvégzett szorzást** (a külső zárójelpár belsejében lévő legfőbb műveletet)! Ez az első $k$ tényező zárójelezett szorzatát szorozza össze az utolsó $n - k$ tényező zárójelezett szorzatával valamely $k \in \{1, 2, \dots, n - 1\}$-re:
$$\big( \underbrace{x_1 \cdots x_k}_{P_k\text{-féle}} \big) \cdot \big( \underbrace{x_{k+1} \cdots x_n}_{P_{n-k}\text{-féle}} \big).$$
A $k$ vágási helyek diszjunktak, rögzített $k$-ra a bal és jobb oldal függetlenül zárójelezhető:
$$P_n = \sum_{k=1}^{n-1} P_k \, P_{n-k} \qquad (n \ge 2), \qquad P_1 = 1.$$
Az $m = n - 1$ eltolással ($C_m := P_{m+1}$) pontosan a Catalan-rekurziót kapjuk: $C_0 = 1$, $C_m = \sum_{i=0}^{m-1} C_i C_{m-1-i}$, tehát $P_n = C_{n-1}$ (így $P_n = T_{n+1}$ az 51. feladatból!).

### 2. A zárt képlet bizonyítása: $C_m = \dfrac{1}{m+1}\dbinom{2m}{m}$ (Dyck-szavak és tükrözési elv)

**1. lépés: Bijekció a helyes zárójelsorozatokkal.**
Egy $n$ tényezős, teljesen zárójelezett szorzatban pontosan $n - 1$ szorzás van, tehát pontosan $m = n - 1$ nyitó `(` és $m$ záró `)` zárójel szerepel (ha pl. minden szorzat elé írjuk a `(`-t, vagy minden tényezőt és `)`-t leolvasva: ha töröljük a változókat és a `(`-ket, vagy ha csak a zárójeleket tartjuk meg a szorzásfából — mélyebben: az $n - 1$ belső csúcsú bináris fa bejárásával — az $n$ tényezős szorzat minden szorzása egy `(` és egy `)` párt ad, vagy még egyszerűbben: írjuk ki mind az $n - 1$ nyitó és záró zárójelet, pontosabban: hagyjuk el a változókat és a legkülső zárójelet vagy tekintsük a lengyel/bináris kódolást!).
*Pontos bijekció egy lépésben:* Hagyjuk el az összes `x_i` betűt, kivéve, hogy minden szorzás elé egy `(`-t és a szorzás utáni első tényező (vagy az egész bal blokk után...):
A legegyszerűbb bijekció: a teljes szorzatot (egy $n$-levelű teljes bináris fát, $n - 1$ belső csúccsal) úgy kódoljuk $m = n - 1$ nyitó és $m$ záró zárójellel, hogy **minden szorzásnál csak a bal zárójelet töröljük**? Nem: **minden `x_i`-t hagyjunk el**, de egy két tényezős szorzatnál `(x_1 x_2)` csak $1$ pár van! Helyesen: $n$ tényezős zárójelezésben $n - 1$ pár zárójel van, ha mind a $n - 1$ szorzás köré teszünk zárójelpárt, DE például `((x1 x2) x3)`-ban két zárójelpár is az első `x1` előtt nyílik, tehát ugyanaz a `(() )` zárójelsorozat! Várjunk: próbáljuk ki $n = 3$-ra!
- `((x1 x2) x3)` $\to$ töröljük `x1, x2, x3`-at $\to$ `(())`!
- `(x1 (x2 x3))` $\to$ töröljük `x1, x2, x3`-at $\to$ `(() )` = `(())`!!
**VIGYÁZAT!** Ha egyszerűen kitöröljük az $x_1, x_2, x_3$ változókat a `((x1 x2) x3)` és `(x1 (x2 x3))` kifejezésekből, **mindkettő ugyanazt a `(())` sorozatot adja**! Ez egy híres csapda — tegyük rendbe a bijekciót teljesen precízen!

*Helyes bijekció (lengyel forma / „töröljük az x_i-ket és a zárójelek felét, vagy: csak a nyitó zárójelek és x-ek”):*
Tekintsük egy $n$ tényezős teljesen zárójelezett szorzat karaktersorozatát, és **hagyjuk el belőle az összes `)` záró zárójelet ÉS az utolsó `x_n` változót**! (Vagy ekvivalensen: olvassuk balról jobbra: minden `(` helyett írjunk `+1`-et / nyitó zárójelet, és az $x_1, \dots, x_{n-1}$ változók helyett `-1`-et / záró zárójelet — az $x_n$-t elhagyjuk!)
Ellenőrizzük $n = 3$-ra ($m = 2$):
- `((x1 x2) x3)` $\longrightarrow$ töröljük a `)`-ket és az `x3`-at $\longrightarrow$ `( ( x1 x2` $\longrightarrow$ **`( ( ) )`**!
- `(x1 (x2 x3))` $\longrightarrow$ töröljük a `)`-ket és az `x3`-at $\longrightarrow$ `( x1 ( x2` $\longrightarrow$ **`( ) ( )`**!
*Miért bijekció ez általánosan?*
1. Minden teljesen zárójelezett kifejezésben $n - 1 = m$ szorzás van, tehát pontosan $m$ darab `(` nyitó zárójel és $n$ darab $x_i$ változó; elhagyva $x_n$-t marad $m$ darab `(` és $m$ darab $x_i$ ($i = 1, \dots, n-1$).
2. Minden $x_i$ elhagyása után a kifejezés még érvényes lengyel (prefix) alakú szorzásfa: a sorozat minden kezdőszeletében a már elolvasott szorzások (`(`-k) száma legalább akkora kell legyen, mint a már lezárt bal oldali operandusok (`x_i`-k) száma (mivel egyetlen `x_n` hiányzik csak a végéről, és egy $k$ szorzásos részfában $k + 1$ változó van, amiből legfeljebb a legutolsó hiányozhat a végén)!
3. Fordítva: bármely $m$ db `(`-ből és $m$ db `x`-ből álló helyes (Dyck-) sorozat végére odatéve az $x_n$-t egyértelmű prefix kifejezést kapunk, amelyből a zárójelezett szorzat egyértelműen visszaállítható (rekurzívan: az első `(` a főszorzás, amely után a legelső helyen, ahol az `x`-ek száma utoléri a `(`-k számát, véget ér a bal tényező)!

**2. lépés: A jó zárójelsorozatok leszámlálása (André-féle tükrözési elv).**
Most már $m = n - 1$ darab `(` és $m$ darab `)` jelből álló, $2m$ hosszú **helyes zárójelsorozatokat** (Dyck-szavakat) kell megszámolnunk (ahol minden kezdőszeletben $\text{nyitók} \ge \text{zárók}$).
- Az **összes** $m$ db `(` és $m$ db `)` jelből álló sorozat száma: $\binom{2m}{m}$.
- Egy sorozat **rossz**, ha valamely pozíción a `)`-k száma először meghaladja a `(`-k számát. Legyen ez az első „túlcsordulás” a $p$-edik pozíción (tehát az első $p$ jelben $k$ db `(` és $k + 1$ db `)` áll, ahol $p = 2k + 1$ páratlan, és a $p$-edik jel egy `)`).
- **Tükrözés:** A $p$-edik pozíció **után** következő maradék $2m - p$ jelben cseréljük meg az összes `(`-t `)`-re és az összes `)`-t `(`-re!
  - Az eredeti maradékban $m - k$ db `(` és $m - k - 1$ db `)` volt.
  - A tükrözés után a maradékban $m - k - 1$ db `(` és $m - k$ db `)` lesz.
  - Így az új, teljes $2m$ hosszú sorozatban összesen $k + (m - k - 1) = \mathbf{m - 1}$ db `(` és $(k + 1) + (m - k) = \mathbf{m + 1}$ db `)` szerepel!
- **Miért bijekció ez?** Tetszőleges $m - 1$ db `(`-ből és $m + 1$ db `)`-ből álló $2m$ hosszú sorozatban az összdarabszámok különbsége $(m + 1) - (m - 1) = +2 > 0$, tehát biztosan létezik egy **legelső** olyan $p$ pozíció, ahol a `)`-k száma $1$-gyel meghaladja a `(`-k számát! Ha e $p$ utáni részt visszatükrözzük, visszakapjuk az eredeti rossz $(m, m)$-sorozatot!

Ezért a rossz sorozatok száma pontosan $\binom{2m}{m + 1}$, a helyes zárójelsorozatok (és így az $n$ tényezős zárójelezések) száma pedig ($m = n - 1$):
$$C_m = \binom{2m}{m} - \binom{2m}{m + 1} = \binom{2m}{m} - \frac{m}{m + 1}\binom{2m}{m} = \frac{1}{m + 1}\binom{2m}{m} \implies P_n = \mathbf{\frac{1}{n}\binom{2n - 2}{n - 1}}.$$

::: elmelet
**Elméleti háttér — Catalan-számok, Dyck-utak és a tükrözési elv.**
A $C_m = \frac{1}{m+1}\binom{2m}{m}$ képlet kombinatorikus bizonyításának lelke az **André-féle tükrözési elv** (1887): egy $(0,0)$-ból $(2m, 0)$-ba vezető $(+1, +1)$ és $(+1, -1)$ lépésekből álló rácsút pontosan akkor „rossz”, ha érinti az $y = -1$ egyenest. Az első érintési pont utáni szakaszt tükrözve az $y = -1$ tengelyre, az út végpontja $(2m, 0)$-ból $(2m, -2)$-be kerül — ahol $m - 1$ felfelé és $m + 1$ lefelé lépés van ($\binom{2m}{m+1}$ út). A $P_n = C_{n-1}$ azonosság miatt láttuk azt is, miért nem szabad egyszerűen törölni a változókat a zárójelezett szorzatból: ehelyett a prefix-kóddal (a `)`-k és $x_n$ elhagyásával) kapunk valódi bijekciót!
:::

---

## 53. feladat (házi feladat)

Tekintsünk egy körasztal körül $n$ embert. Hány olyan részhalmaza van az embereknek, amelyben nincs két szomszédos ember?

**Megoldás.**

**$F_{n+1} + F_{n-1}$ féleképpen** ($n \ge 3$-ra; ez az $n$-edik $L_n$ Lucas-szám; speciálisan $n = 1$-re $2$, $n = 2$-re $3$).

*(Figyelem: itt az emberek egy körasztalnál adott rögzített helyeken ülnek — azaz a személyek megkülönböztetettek, nem forgatjuk össze a részhalmazokat!)*

Jelölje $b_k$ annak a számát, hogy egy *egyenes sorban* ülő $k$ ember közül hányféleképpen választható ki szomszédmentes részhalmaz ($b_0 = 1, b_1 = 2, b_2 = 3$). A **39. feladat** szerint (ahol a piros = beválasztott, kék = kimaradt szerepnek felel meg!) egy $k$ emberből álló sorban pontosan
$$b_k = F_{k+2} \qquad (\forall k \ge 0)$$
jó részhalmaz van!

Számozzuk meg a körasztal körül ülő $n$ embert sorban $1, 2, \dots, n$-nel ($n \ge 3$). Vágjuk fel a kört az **$1$-es ember** szerint két egymást kizáró esetre:
1. **1. eset: Az $1$-es ember NINCS benne a részhalmazban ($1 \notin R$).**
   Ekkor a többi $n - 1$ ember ($2, 3, \dots, n$) egy *egyenes sort* alkot (hiszen a $2$-es és az $n$-es közötti szomszédságot az üresen hagyott $1$-es megszakítja!). Így ezekből szomszédosak nélkül $b_{n-1} = F_{(n-1)+2} = \mathbf{F_{n+1}}$ részhalmaz választható.
2. **2. eset: Az $1$-es ember BENNE VAN a részhalmazban ($1 \in R$).**
   Mivel nem lehet két szomszédos ember a részhalmazban, az $1$-es két szomszédja — a $2$-es és az $n$-es ember — biztosan **kimarad** ($n \ge 3$ miatt ez két különböző ember!). A megmaradt $n - 3$ ember ($3, 4, \dots, n - 1$) ismét egy egyenes sort alkot, így belőlük $b_{n-3} = F_{(n-3)+2} = \mathbf{F_{n-1}}$ részhalmaz választható.

A két diszjunkt eset összege adja a keresett részhalmazok számát ($n \ge 3$-ra):
$$L_n = \mathbf{F_{n+1} + F_{n-1}}.$$
*(Kis értékek ellenőrzése:*
- *$n = 3$ (háromszög):* $\emptyset, \{1\}, \{2\}, \{3\} \to 4$ részhalmaz; $F_4 + F_2 = 3 + 1 = 4$. ✓
- *$n = 4$ (négyszög):* $\emptyset$, $4$ egyelemű, $2$ átellenes pár ($\{1,3\}, \{2,4\}$) $\to 7$ részhalmaz; $F_5 + F_3 = 5 + 2 = 7$. ✓
- *$n = 5$:* $F_6 + F_4 = 8 + 3 = 11$. ✓
- *Kis $n < 3$ esetek:* $n = 1$-re az embernek nincs másik szomszédja, $\emptyset, \{1\} \to 2$; $n = 2$-re a két ember szomszédos, $\emptyset, \{1\}, \{2\} \to 3$.)

::: elmelet
**Elméleti háttér — a Lucas-számok ($L_n$) és a „kör felvágása”.**
Az $L_n = F_{n+1} + F_{n-1}$ sorozatot **Lucas-sorozatnak** nevezzük ($L_0 = 2, L_1 = 1, L_2 = 3, L_3 = 4, L_4 = 7, L_5 = 11, \dots$). Ugyanazt az $L_n = L_{n-1} + L_{n-2}$ rekurziót elégíti ki, mint a Fibonacci-számok, csak más kezdőértékekkel (zárt alakja $L_n = \varphi^n + \psi^n$, ahol $\varphi, \psi = \frac{1 \pm \sqrt{5}}{2}$). Látható a módszer ereje: egy kitüntetett elem ($1$) szerinti esetszétválasztással a körgráf ($C_n$) független halmazainak számolása két útgráfra ($P_{n-1}$ és $P_{n-3}$) esett szét!
:::

---

## 54. feladat (házi feladat)

Hányféleképpen ülhet le egy kerek asztal köré 5 házaspár, ha senki sem akar a hitvese mellett ülni?

**Megoldás.**

**$112\,512$ féleképpen** (ha az asztal körüli elforgatással egymásba vihető ültetéseket azonosnak tekintjük; ha a $10$ szék megkülönböztetett, akkor ennek $10$-szerese, $1\,125\,120$).

*(Szokásos kerekasztal-megállapodás szerint — vö. 5. feladat — a körbeforgatással egymásba vihető ültetéseket egyformának tekintjük, míg a tükrözést nem.)*

Alkalmazzuk a **logikai szita-formulát** és a **blokkosítást** (a 48. feladat és az 5. feladat módszereinek ötvözésével)!

1. **Alaphalmaz ($U$) és a rossz események ($A_i$):**
   - Legyen $U$ az $5$ házaspár ($10$ különböző személy) *összes* lehetséges körasztal körüli leülésének halmaza. Mivel $10$ különböző ember van, körsorrendjeik száma:
     $$|U| = (10 - 1)! = 9! = 362\,880.$$
   - Jelölje $A_i$ ($i = 1, 2, 3, 4, 5$) azon ültetések halmazát, amelyekben az $i$-edik házaspár két tagja **egymás mellett** ül!
   A keresett jó ültetések halmaza: $U \setminus \bigcup_{i=1}^5 A_i$.

2. **A $k$-szoros metszetek kiszámítása ($0 \le k \le 5$):**
   Rögzítsünk egy $k$ elemű $I \subseteq \{1, 2, 3, 4, 5\}$ házaspár-halmazt! Számoljuk meg $|A_I|$-t, vagyis azon ültetések számát, amelyekben minden $i \in I$ házaspár együtt ül (a többi $5 - k$ házaspár ülhet együtt is, külön is)!
   - Mind a $k$ darab rögzített házaspárt kössük össze egy-egy $2$ fős **blokká**.
   - Így a $10$ ember helyett $k$ darab $2$-es blokkot és $10 - 2k$ darab egyedülálló embert, vagyis összesen
     $$k + (10 - 2k) = \mathbf{10 - k}$$
     különböző objektumot ültetünk le a kerek asztal köré!
   - A $10 - k$ különböző objektum körsorrendjeinek száma (forgatások erejéig): $(10 - k - 1)! = (9 - k)!$.
   - Mind a $k$ blokkon belül a férj és a feleség sorrendje egymástól függetlenül $2$-féleképpen választható meg: ez $2^k$ szorzót jelent.
   Tehát minden $|I| = k$ esetén:
   $$|A_I| = 2^k \cdot (9 - k)!$$
   *(Ellenőrzés $k = 5$-re: $2^5 \cdot 4! = 32 \cdot 24 = 768$, pontosan az 5. feladat eredménye! ✓)*

3. **A szita-formula kiértékelése:**
   Mivel $\binom{5}{k}$ módon választhatunk $k$ házaspárt, a szita-formula szerint a jó ültetések száma:
   $$\begin{aligned}
   N &= \sum_{k=0}^5 (-1)^k \binom{5}{k} 2^k (9 - k)! \\
   &= \binom{5}{0}\cdot 1 \cdot 9! - \binom{5}{1}\cdot 2 \cdot 8! + \binom{5}{2}\cdot 4 \cdot 7! - \binom{5}{3}\cdot 8 \cdot 6! + \binom{5}{4}\cdot 16 \cdot 5! - \binom{5}{5}\cdot 32 \cdot 4! \\
   &= 1 \cdot 362\,880 - 10 \cdot 40\,320 + 40 \cdot 5\,040 - 80 \cdot 720 + 80 \cdot 120 - 32 \cdot 24 \\
   &= 362\,880 - 403\,200 + 201\,600 - 57\,600 + 9\,600 - 768 \\
   &= \mathbf{112\,512}.
   \end{aligned}$$
   *(Ez az összes leülés $112\,512 / 362\,880 \approx 31{,}01\%$-a!)*

::: elmelet
**Elméleti háttér — házaspárok problémája (Ménage-rokon feladat) és blokk-szita.**
Ez a feladat szép kombinációja három alapelvnek: (1) a körsorrendek $(m-1)!$ képlete, (2) a szomszédos párok blokkosítása ($2^k$ belső sorrenddel), és (3) a logikai szitaformula. Vigyázat: ha $k = 5$ vagy bármely $k$, a $10 - k \ge 5 \ge 1$ objektum mindig körben ül, így $(9 - k)!$ sosem válik negatív faktoriálissá!
:::

---

## 55. feladat (házi feladat)

Mennyi $F_0 + F_2 + \dots + F_{2n}$?

**Megoldás.**

**$F_0 + F_2 + \dots + F_{2n} = F_{2n+1} - 1$** (minden $n \ge 0$-ra).

**1. levezetés (teleszkopikus összegzéssel — a legelegánsabb út):**
Használjuk fel a Fibonacci-rekurziót a páratlan indexű tagokra: $F_{2k+1} = F_{2k} + F_{2k-1}$ ($k \ge 1$). Átrendezve minden páros indexű Fibonacci-szám kifejezhető két szomszédos páratlan indexű Fibonacci-szám különbségeként:
$$F_{2k} = F_{2k+1} - F_{2k-1} \qquad (\forall k \ge 1).$$
Írjuk be ezt az összegbe ($F_0 = 0$ elhagyásával):
$$\begin{aligned}
\sum_{k=0}^n F_{2k} &= F_0 + \sum_{k=1}^n (F_{2k+1} - F_{2k-1}) \\
&= 0 + (F_3 - F_1) + (F_5 - F_3) + (F_7 - F_5) + \dots + (F_{2n+1} - F_{2n-1}) \\
&= F_{2n+1} - F_1 = \mathbf{F_{2n+1} - 1}.
\end{aligned}$$
*(Az $n = 0$ esetre is teljesül: $F_0 = 0 = F_1 - 1 = 1 - 1$. ✓)*

**2. levezetés (teljes indukcióval $n$ szerint):**
- *Alapeset ($n = 0$):* $F_0 = 0$, jobb oldal $F_1 - 1 = 1 - 1 = 0$. Igaz.
- *Indukciós lépés ($n \to n + 1$):* Az indukciós feltevés alapján:
  $$\sum_{k=0}^{n+1} F_{2k} = (F_{2n+1} - 1) + F_{2n+2} = (F_{2n+2} + F_{2n+1}) - 1 = F_{2n+3} - 1 = F_{2(n+1)+1} - 1. \ \blacksquare$$

*(Ellenőrzés kis értékekre: $n = 1$: $0 + 1 = 1 = F_3 - 1$; $n = 2$: $0 + 1 + 3 = 4 = F_5 - 1$; $n = 3$: $0 + 1 + 3 + 8 = 12 = F_7 - 1 = 13 - 1$. ✓)*

::: elmelet
**Elméleti háttér — a páros és páratlan indexű Fibonacci-összegek párja.**
Hasonló teleszkopálással ($F_{2k-1} = F_{2k} - F_{2k-2}$) a páratlan indexű tagok összege is azonnal megkapható:
$$\sum_{k=1}^n F_{2k-1} = \sum_{k=1}^n (F_{2k} - F_{2k-2}) = F_{2n} - F_0 = F_{2n}.$$
Ha a két összeget összeadjuk ($F_0 + F_1 + \dots + F_{2n}$), akkor $(F_{2n+1} - 1) + F_{2n} = F_{2n+2} - 1$ adódik — pontosan visszakapjuk a **41. b)** feladat összegképletét!
:::

# Kombinatorika 1 – 4. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Egyszerű gráf és multigráf:** Egy $G = (V, E)$ **egyszerű gráf** $V$ csúcsokból és két különböző csúcsot összekötő $E$ élekből áll, ahol nincsenek hurokélek és párhuzamos (többszörös) élek. (Általános gráfban hurokél és párhuzamos él is megengedett.)
- **Fokszám és kézfogási lemma:** Egy $v$ csúcs **fokszáma** ($\deg(v)$ vagy $d(v)$) a rá illeszkedő élvégek száma (hurokél $2$-t számít). Minden véges gráfban:
  $$\sum_{v \in V} \deg(v) = 2|E|.$$
  Következmény: a fokszámösszeg mindig páros, és **a páratlan fokú csúcsok száma páros**.
- **Komplementer gráf ($\overline{G}$) és izomorfia:** Az egyszerű $G = (V, E)$ gráf komplementerében pontosan azok a különböző csúcspárok szomszédosak, amelyek $G$-ben nem azok ($|E(G)| + |E(\overline{G})| = \binom{|V|}{2}$). Két gráf **izomorf** ($G \cong H$), ha van éltartó bijekció a csúcsaik között; az izomorf gráfok **önkomplementerek**, ha $G \cong \overline{G}$.
- **Összefüggőség, út, kör, fa és erdő:**
  - *Összefüggő komponensek:* A „vezet köztük séta” ekvivalenciareláció osztályai.
  - *Fa:* Összefüggő, körmentes gráf. Egy $n$ csúcsú fában pontosan $n - 1$ él van ($n \ge 1$).
  - *Erdő:* Körmentes gráf; ha $n$ csúcsa és $k$ komponense van, akkor éleinek száma $n - k$.
- **Páros gráf:** A csúcshalmaz felbontható $A \sqcup B$ részekre úgy, hogy minden él $A$ és $B$ között fut. Egy gráf pontosan akkor páros, ha **nincs benne páratlan hosszúságú kör**.
- **Fokszámsorozatok:**
  - *Havel–Hakimi-tétel:* A $d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ sorozat pontosan akkor realizálható egyszerű gráfként, ha a $d_1$ elhagyásával és a következő $d_1$ fok $1$-gyel csökkentésével kapott sorozat realizálható.
  - *Erdős–Gallai-tétel:* Csökkenő $d_1 \ge \dots \ge d_n \ge 0$ sorozat pontosan akkor realizálható egyszerű gráfként, ha $\sum_{i=1}^n d_i$ páros, és minden $k \in \{1, \dots, n\}$-re:
    $$\sum_{i=1}^k d_i \le k(k - 1) + \sum_{i=k+1}^n \min(d_i, k).$$
- **Cayley-tétel és Prüfer-kód:** $n$ címkézett csúcson pontosan $n^{n-2}$ darab különböző fa van ($n \ge 2$). Minden fához bijektív módon tartozik egy $n - 2$ hosszú $[n]^{n-2}$-beli Prüfer-kód, amelyben az $i$ csúcs $\deg(i) - 1$-szer szerepel.

---

## 56. feladat

Legyen a $G$ gráf csúcsainak halmaza $\{1, 2, \dots, 100\}$. Határozzuk meg $G$ éleinek és összefüggőségi komponenseinek számát, ha az éleket a következőképpen adjuk meg: $i$ és $j$ pontosan akkor van összekötve, ha

a) $i - j$ páratlan;

b) $i - j$ osztható 3-mal és $i \neq j$;

c) $|i - j| = 3$ vagy $|i - j| = 8$? (A három részben három különböző gráfról van szó.)

**Megoldás.**

Mindhárom gráfban $n = 100$ csúcsunk van.

### (a) $i - j$ páratlan: $2500$ él, $1$ komponens

1. **A gráf szerkezete:**
   Két egész szám különbsége pontosan akkor páratlan, ha **különböző a paritásuk** (egyik páros, a másik páratlan).
   Osszuk a $100$ csúcsot két osztályba:
   - $P_1 = \{1, 3, 5, \dots, 99\}$ (páratlanok, $|P_1| = 50$),
   - $P_2 = \{2, 4, 6, \dots, 100\}$ (párosok, $|P_2| = 50$).
   $P_1$-en belül és $P_2$-n belül egyetlen él sincs, viszont *minden* $P_1$-beli és *minden* $P_2$-beli csúcs össze van kötve! Tehát a gráf pontosan a **$K_{50, 50}$ teljes páros gráf**.
2. **Élek száma:** $50 \cdot 50 = \mathbf{2500}$.
3. **Komponensek száma:** Bármely páratlan szám össze van kötve az $2$-essel, bármely két páratlan szám pedig a $2$-esen keresztül két lépésben elérhető ($p_1 - 2 - p_2$), és ugyanígy bármely páros szám elérhető az $1$-esen át. Így a gráf **összefüggő**, vagyis **$1$ komponense** van.

### (b) $3 \mid (i - j)$ és $i \neq j$: $1617$ él, $3$ komponens

1. **A gráf szerkezete:**
   Két különböző szám különbsége pontosan akkor osztható $3$-mal, ha **ugyanaz a $3$-mal vett osztási maradékuk**. Tehát különböző maradékosztályok között nincs él, egy osztályon belül viszont *minden* két különböző csúcs össze van kötve (teljes gráf!).
   Számoljuk meg a három maradékosztály méretét $\{1, \dots, 100\}$-ban ($100 = 3 \cdot 33 + 1$):
   - $M_1 = \{1, 4, 7, \dots, 100\}$ ($\equiv 1 \pmod 3$): $34$ csúcs $\implies$ egy $K_{34}$ teljes gráf;
   - $M_2 = \{2, 5, 8, \dots, 98\}$ ($\equiv 2 \pmod 3$): $33$ csúcs $\implies$ egy $K_{33}$ teljes gráf;
   - $M_0 = \{3, 6, 9, \dots, 99\}$ ($\equiv 0 \pmod 3$): $33$ csúcs $\implies$ egy $K_{33}$ teljes gráf.
2. **Komponensek száma:** A három teljes gráf egymástól teljesen elszigetelt, de mindegyik önmagában összefüggő, így pontosan **$3$ komponens** van.
3. **Élek száma:**
   $$\binom{34}{2} + \binom{33}{2} + \binom{33}{2} = \frac{34 \cdot 33}{2} + 2 \cdot \frac{33 \cdot 32}{2} = 561 + 2 \cdot 528 = 561 + 1056 = \mathbf{1617}.$$

### (c) $|i - j| = 3$ vagy $|i - j| = 8$: $189$ él, $1$ komponens

1. **Élek száma:**
   A két feltétel ($|i - j| = 3$ és $|i - j| = 8$) kizárja egymást, tehát nincs duplán számolt él:
   - A $|i - j| = 3$ feltételt kielégítő $\{i, i + 3\}$ élek száma ($1 \le i \le 97$): **$97$** db.
   - A $|i - j| = 8$ feltételt kielégítő $\{i, i + 8\}$ élek száma ($1 \le i \le 92$): **$92$** db.
   Összesen: $97 + 92 = \mathbf{189}$ él.
2. **Komponensek száma ($1$ — összefüggő):**
   Mivel $\lnko(3, 8) = 1$, sejtjük, hogy el tudunk lépkedni $+1$-et bármely szomszédos csúcspár között, csak vigyáznunk kell, hogy ne lépjünk ki az $\{1, \dots, 100\}$ halmazból!
   Mutassuk meg, hogy minden $i \in \{1, 2, \dots, 99\}$ esetén van séta $i$ és $i + 1$ között a gráfon belül:
   - *1. eset ($1 \le i \le 91$):* Lépjünk előre hármat $3$-asával, majd egyet vissza $8$-assal ($3 + 3 + 3 - 8 = +1$):
     $$i \to i + 3 \to i + 6 \to i + 9 \to i + 1.$$
     Mivel $i \le 91$, minden érintett csúcs legfeljebb $91 + 9 = 100$ és legalább $1$, tehát végig a gráfban maradunk!
   - *2. eset ($92 \le i \le 99$):* Most előre nem mehetünk $9$-et, ezért először lépjünk hátra $8$-at, majd előre hármat $3$-asával ($-8 + 3 + 3 + 3 = +1$):
     $$i \to i - 8 \to i - 5 \to i - 2 \to i + 1.$$
     Mivel $92 \le i \le 99$, a legkisebb érintett csúcs $i - 8 \ge 84 \ge 1$, a legnagyobb pedig $i + 1 \le 100$, így ez a séta is végig a gráfban marad!
   Mivel minden $i$ össze van kötve $i + 1$-gyel valamilyen sétával, a tranzitivitás miatt $1$-ből eljutunk $2$-be, onnan $3$-ba, ..., $100$-ba, tehát a gráf **összefüggő ($1$ komponens)**.

::: elmelet
**Elméleti háttér — maradékosztály-gráfok és a generált részcsoport elve.**
- Az **a)** és **b)** feladat egy **ekvivalenciareláció** (azonos paritás komplementere, illetve mod $3$ kongruencia) gráfját vizsgálja: ha az élek definíciója egy $m$-es maradékot őriz meg, a komponensek a maradékosztályok belsejében maradnak.
- A **c)** rész azt példázza, hogy a $\mathbb{Z}$-n $\lnko(a, b) = 1$ lépésközökkel bármely két pont összeköthető (Bézout-tétel: $3 \cdot 3 - 8 \cdot 1 = 1$), és a korlátos $\{1, \dots, N\}$ intervallumon az $N \ge a + b - 1$ (itt $100 \ge 10$) feltétel biztosítja, hogy a „+3, +3, +3, -8” vagy a „-8, +3, +3, +3” sorozat sose lépjen ki a határokból!
:::

---

## 57. feladat

Egy körmérkőzéses sakkversenyen 27-en indultak. Lehetett olyan pillanat, amikor mindenki pontosan 9 ellenfélen volt túl?

**Megoldás.**

**Nem lehetett ilyen pillanat.**

Modellezzük a verseny adott pillanatbeli állását egy $G = (V, E)$ **egyszerű gráffal**:
- a csúcsok a versenyzők ($|V| = 27$),
- két játékos között pontosan akkor van él, ha már lejátszották az egymás elleni meccsüket (mivel körmérkőzéses a verseny, legfeljebb egyszer játszhatnak egymással, és senki sem játszik önmagával, tehát a gráf egyszerű).

Egy csúcs fokszáma ($\deg(v)$) pontosan az adott játékos által addig lejátszott meccsek száma.
Ha mindenki pontosan $9$ ellenfélen lett volna túl, akkor mind a $27$ csúcs fokszáma $9$ lenne, így a fokszámok összege:
$$\sum_{v \in V} \deg(v) = 27 \cdot 9 = 243.$$
A **kézfogási lemma** szerint viszont minden véges gráfban a fokszámok összege egyenlő az élek számának kétszeresével:
$$\sum_{v \in V} \deg(v) = 2|E|,$$
ami szükségképpen **páros** egész szám!
Mivel a $243$ páratlan szám, ellentmondásra jutottunk — tehát **nem** alakulhatott ki olyan állás, ahol mindenki $9$ meccsen van túl. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a kézfogási lemma.**
*Tétel:* Minden véges $G = (V, E)$ gráfban $\sum_{v \in V} \deg(v) = 2|E|$.
*Bizonyítás (kettős leszámlálás):* Számoljuk meg az $(e, v)$ illeszkedő (él, végpont) párokat (hurokélnél $2$-szeres multiplicítással)! Egyrészt minden $v$ csúcsnál pontosan $\deg(v)$ ilyen pár van, összesen $\sum_{v \in V} \deg(v)$. Másrészt minden $e \in E$ élnek pontosan $2$ vége van, így az élek felől számolva $2|E|$ párt kapunk. $\blacksquare$
*Következmény reguláris gráfokra:* Ha egy $n$ csúcsú gráf $k$-reguláris (minden foka $k$), akkor $nk = 2|E|$ páros kell legyen — tehát **$n$ és $k$ nem lehet egyszerre páratlan**!
:::

---

## 58. feladat

Mutass olyan négy, öt, illetve hat csúcsú egyszerű gráfot, ami izomorf a komplementerével! (Egy egyszerű $G$ gráf komplementere az a gráf, melynek csúcsai $G$ csúcsai, és két (különböző) csúcsot pontosan akkor köt össze él, ha $G$-ben nincs köztük él.)

**Megoldás.**

### 1. $4$ csúcsú önkomplementer gráf: a $P_4$ út

Legyen $G$ a $4$ csúcsú út: $V = \{a, b, c, d\}$, élei $E(G) = \{ab, bc, cd\}$.
Nézzük a $\overline{G}$ komplementer gráf éleit — azok a párok, amelyek $G$-ben *nem* voltak összekötve:
$$E(\overline{G}) = \{ca, ad, db\}.$$
Ez pontosan a $c - a - d - b$ sorrendű $4$ csúcsú út!
Írjuk fel expliciten az izomorfizmust: a $\varphi \colon V(G) \to V(\overline{G})$ bijekció
$$\varphi(a) = c, \quad \varphi(b) = a, \quad \varphi(c) = d, \quad \varphi(d) = b$$
éltartó ($ab \mapsto ca$, $bc \mapsto ad$, $cd \mapsto db$), tehát $G \cong \overline{G}$.

### 2. $5$ csúcsú önkomplementer gráf: a $C_5$ ötszög

Legyen $G$ az $5$ csúcsú kör ($1 - 2 - 3 - 4 - 5 - 1$).
A $\overline{G}$ komplementer gráf élei pontosan az ötszög $5$ átlója: $\{13, 35, 52, 24, 41\}$, amelyek egy „ötágú csillagot”, vagyis a $1 - 3 - 5 - 2 - 4 - 1$ ötszöget alkotják!
Explicit izomorfizmus: $\varphi(1) = 1$, $\varphi(2) = 3$, $\varphi(3) = 5$, $\varphi(4) = 2$, $\varphi(5) = 4$ (általában $i \mapsto (2i - 1) \bmod 5$). Tehát $C_5 \cong \overline{C_5}$.

### 3. $6$ csúcsú önkomplementer gráf: NEM létezik!

Egy $6$ csúcsú teljes gráfnak $\binom{6}{2} = \frac{6 \cdot 5}{2} = 15$ éle van.
Mivel $G$ és $\overline{G}$ élhalmaza diszjunkt, és egyesítésük kiadja a teljes $K_6$ éleit:
$$|E(G)| + |E(\overline{G})| = 15.$$
Ha $G \cong \overline{G}$ lenne, akkor két izomorf gráfnak ugyanannyi éle kell legyen: $|E(G)| = |E(\overline{G})|$, amiből
$$2|E(G)| = 15 \implies |E(G)| = \frac{15}{2} = 7{,}5,$$
ami lehetetlen, hiszen az élek száma egész! *(Lásd a 69. feladat általános bizonyítását is.)*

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
**Elméleti háttér — az izomorfia szükséges feltételei és az élszám-paritás.**
Két gráf izomorfiájának igazolásához mindig meg kell adni egy konkrét csúcsbijekciót, amely élt élbe, nem-élt nem-élbe visz. A nemlétezéshez pedig elég egy **gráfinvariánst** találni, amely $G$-ben és $\overline{G}$-ben nem egyezhet meg: itt az élek száma! Mivel $|E(G)| + |E(\overline{G})| = \binom{n}{2}$, önkomplementer gráfhoz $\binom{n}{2}$-nek párosnak kell lennie, vagyis $4 \mid n(n - 1)$, ami $n \equiv 0$ vagy $1 \pmod 4$-et követel meg ($n = 6 \equiv 2 \pmod 4$ kiesik!).
:::

---

## 59. feladat

Egy 6 pontú, egyszerű, összefüggő gráfban van 1, 2, 3, 4 és 5 fokú csúcs is. Adjuk meg az összes olyan értéket, ami a hatodik csúcs foka lehet!

**Megoldás.**

**A hatodik csúcs foka kizárólag $3$ lehet.**

Jelölje $x$ a hatodik csúcs fokszámát!

1. **Elemi korlátok és paritás ($x \in \{1, 3, 5\}$):**
   - A gráf $6$ csúcsú és egyszerű, így minden csúcs foka legfeljebb $6 - 1 = 5$.
   - A gráf összefüggő (és $n = 6 \ge 2$), ezért nem lehet benne $0$-fokú (izolált) csúcs: $x \ge 1$.
   - A kézfogási lemma szerint a fokszámösszeg páros:
     $$1 + 2 + 3 + 4 + 5 + x = 15 + x \text{ páros} \implies x \text{ páratlan}.$$
   Tehát a lehetséges jelöltek halmaza: $x \in \{1, 3, 5\}$.

2. **A jelöltek vizsgálata egyenként:**
   - **$x = 5$ kizárása:**
     Ha két $5$-ödfokú csúcs volna ($6$ csúcsú egyszerű gráfban!), akkor mindkét $5$-ödfokú csúcs *összes* többi csúccsal szomszédos lenne! Így a gráf minden másik csúcsa össze volna kötve mindkettővel, tehát minden csúcs foka legalább $2$ volna — viszont a feltétel szerint van $1$-edfokú csúcs, ellentmondás!
   - **$x = 1$ kizárása:**
     Legyen a csúcsok foka $5, 4, 3, 2, 1, 1$. Az egyetlen $5$-ödfokú csúcs ($v_1$) össze van kötve az összes többi $5$ csúccsal — így a két $1$-edfokú csúcs mindegyikének $v_1$ az egyetlen szomszédja, más él már nem futhat beléjük!
     Nézzük most a $4$-edfokú csúcsot ($v_2$)! Egyszerű gráfban $v_2$ nem szomszédos önmagával, és nem szomszédos a két $1$-edfokú csúccsal sem (mert azoknak csak $v_1$ a szomszédja!). Így $v_2$ legfeljebb a fennmaradó $3$ csúccsal ($v_1$-gyel, a $3$-adfokúval és a $2$-odfokúval) lehet szomszédos, azaz $\deg(v_2) \le 3 < 4$ — ellentmondás!
     *(Erdős–Gallai-ellenőrzéssel $k = 2$-re: $5 + 4 = 9 > 2 \cdot 1 + (2 + 2 + 1 + 1) = 8$.)*
   - **$x = 3$ megvalósíthatósága (konstrukció):**
     A fokszámsorozat: $5, 4, 3, 3, 2, 1$. Könnyen felrajzolható:
     - $v_1$ ($d = 5$) szomszédos mind az öt többivel ($v_2, v_3, v_4, v_5, v_6$);
     - a maradék $5$ csúcson a maradék fokok ($3, 2, 2, 1, 0$): húzzuk be $v_2$-ből $v_3, v_4, v_5$-be az éleket, valamint a $v_3 v_4$ élt!
     Ellenőrzés: $d(v_1) = 5$, $d(v_2) = 4$, $d(v_3) = 3$, $d(v_4) = 3$, $d(v_5) = 2$, $d(v_6) = 1$, egyszerű és összefüggő (mert $v_1$ mindenkivel szomszédos). ✓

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
**Elméleti háttér — az „univerzális csúcs” trükk és a megvalósíthatóság.**
Ha egy $n$ csúcsú egyszerű gráfban van $(n - 1)$-edfokú (univerzális) csúcs, az automatikusan biztosítja az összefüggőséget, és minden más csúcsból „leeszik” $1$ fokot — így az ő törlésével egy $(n - 1)$ csúcsú, $d_i - 1$ fokszámú egyszerű gráfot kapunk (ez pontosan a Havel–Hakimi-lépés)! Itt $v_1$ törlése után a többi fokból $1$-et levonva $x = 3$-nál $(3, 2, 2, 1, 0)$, azaz $4$ csúcson $(3, 2, 2, 1)$ marad, ami nyilván megvalósítható ($K_4$-ből egy él híján).
:::

---

## 60. feladat

Bizonyítsuk be, hogy egy $n$ csúcsú, egyszerű $G$ gráfra az alábbi állítások közül bármely kettő ekvivalens egymással:

a) $G$ fa (azaz összefüggő és körmentes)

b) $G$ összefüggő és $n - 1$ éle van

c) $G$ körmentes és $n - 1$ éle van

d) $G$ minimálisan összefüggő gráf (azaz összefüggő, de bármely élét elhagyva már nem lenne az)

e) $G$ maximálisan körmentes gráf (azaz körmentes, de bármely két csúcsa közé élt húzva már nem lenne az)

f) $G$-ben bármely két csúcs között pontosan egy út vezet.

**Megoldás.**

*(Megjegyzés: $n = 1$-re minden állítás triviálisan igaz az egyetlen csúcsú, $0$ élű gráfra. Legyen a továbbiakban $n \ge 2$.)*

Mivel az ekvivalencia tranzitív, elég bebizonyítani, hogy **a)** ekvivalens mindegyik másik állítással: $\text{a)} \Leftrightarrow \text{f)}$, $\text{a)} \Leftrightarrow \text{d)}$, $\text{a)} \Leftrightarrow \text{e)}$, $\text{a)} \Leftrightarrow \text{b)}$ és $\text{a)} \Leftrightarrow \text{c)}$.

Először két alaplemmát bizonyítunk be a fákról:

- **1. lemma (Levél létezése):** *Minden $n \ge 2$ csúcsú fában van legalább egy elsőfokú csúcs (levél).*
  *Bizonyítás:* Mivel a gráf véges és van benne él, vegyünk egy leghosszabb egyszerű utat: $P = v_0 v_1 \dots v_m$ ($m \ge 1$). Nézzük a $v_0$ végpont szomszédait!
  - $v_0$-nak nem lehet $P$-n *kívüli* $w$ szomszédja, különben a $w v_0 v_1 \dots v_m$ út hosszabb volna $P$-nél.
  - $v_0$-nak nem lehet $v_i$ ($i \ge 2$) sem szomszédja az úton, mert akkor $v_0 v_1 \dots v_i v_0$ egy kör lenne $G$-ben (pedig a fa körmentes!).
  Tehát $v_0$ egyetlen szomszédja $v_1$, azaz $\deg(v_0) = 1$. $\blacksquare$

- **2. lemma (A fa élszáma):** *Minden $n \ge 1$ csúcsú fának $n - 1$ éle van.*
  *Bizonyítás ($n$ szerinti teljes indukcióval):*
  - $n = 1$-re az egycsúcsú, egyszerű, körmentes gráfnak $0 = 1 - 1$ éle van.
  - Ha $n \ge 2$, az 1. lemma szerint van $G$-ben egy $\deg(v) = 1$ levél. Töröljük $v$-t a rá illeszkedő egyetlen éllel együtt! A kapott $G - v$ gráf:
    - *összefüggő marad*, mert egy elsőfokú csúcs nem lehet belső pontja egyetlen két másik csúcs közötti egyszerű útnak sem;
    - *körmentes marad*, mert részgráfja a körmentes $G$-nek.
    Így $G - v$ egy $(n - 1)$ csúcsú fa, amelynek az indukciós feltevés szerint $n - 2$ éle van. A letörölt éllel együtt $G$-nek $(n - 2) + 1 = n - 1$ éle van. $\blacksquare$

Most igazoljuk az öt ekvivalenciát:

### 1. $\text{a)} \Leftrightarrow \text{f)}$ (fa $\iff$ bármely két csúcs között pontosan egy út van)
- **($\text{a)} \Rightarrow \text{f)}$):** Mivel $G$ összefüggő, bármely két csúcs ($u, v$) között van *legalább egy* út. Tegyük fel indirekt, hogy létezik két különböző $u$–$v$ út, $P$ és $Q$! Induljunk el $u$-ból mindkettőn, és jelölje $x$ az utolsó közös csúcsot, ahol szétválnak, majd $y$-t az első későbbi csúcs, ahol újra találkoznak. Ekkor $P$ és $Q$ $x$ és $y$ közötti két szakasza belső csúcsaikban diszjunkt, és együtt egy egyszerű kört alkotnak $G$-ben — ellentmondás a körmentességgel!
- **($\text{f)} \Rightarrow \text{a)}$):** Ha bármely két csúcs között van út, akkor $G$ összefüggő. Ha volna kör $G$-ben, akkor a kör két szomszédos $u, v$ csúcsa között legalább *két* különböző út vezetne: maga az $uv$ él és a kör $u$-tól $v$-ig futó többi része — ellentmondás! Tehát $G$ körmentes is, vagyis fa.

### 2. $\text{a)} \Leftrightarrow \text{d)}$ (fa $\iff$ minimálisan összefüggő)
*Kulcsészrevétel:* Egy összefüggő $G$ gráfból egy $e = uv$ él elhagyása **akkor és csak akkor** hagyja összefüggőnek a gráfot, ha $e$ rajta van egy körön! (Ha $G - e$-ben marad $u$–$v$ út, az $e$-vel együtt kört zár be; ha $e$ körön van, a kör többi része helyettesíti $e$-t bármely $e$-n áthaladó sétában.)
- Következésképpen egy összefüggő gráf pontosan akkor minimálisan összefüggő (egyetlen éle sem hagyható el az összefüggőség elvesztése nélkül), ha egyetlen éle sincs körön, azaz ha körmentes — vagyis ha fa!

### 3. $\text{a)} \Leftrightarrow \text{e)}$ (fa $\iff$ maximálisan körmentes)
*Megjegyzés:* Ha $G$ már teljes gráf ($K_n$, $n \ge 3$), van benne kör; $n = 2$-re pedig a $K_2$ fa, nem húzható be új él, üresen teljesül.
- **($\text{a)} \Rightarrow \text{e)}$):** $G$ körmentes. Ha bármely két nem szomszédos $u, v$ csúcs közé behúzunk egy új $e = uv$ élt, akkor mivel $G$-ben már eleve volt $u$–$v$ út, ez az út az $uv$ éllel egy kört alkot! Így $G + uv$ már nem körmentes.
- **($\text{e)} \Rightarrow \text{a)}$):** $G$ körmentes. Ha nem volna összefüggő, akkor két különböző komponenséből választva egy-egy $u, v$ csúcsot, $G$-ben nincs $u$–$v$ út, ezért a behúzott $uv$ él nem lehet egy körön sem (azaz $G + uv$ is körmentes maradna) — ellentmondás a maximalitással!

### 4. $\text{a)} \Leftrightarrow \text{b)}$ (fa $\iff$ összefüggő és $n - 1$ élű)
- **($\text{a)} \Rightarrow \text{b)}$):** A 2. lemma közvetlenül megadja.
- **($\text{b)} \Rightarrow \text{a)}$):** Legyen $G$ összefüggő, $n - 1$ élű gráf. Amíg $G$-ben van kör, hagyjuk el egy körön lévő élét — a fenti kulcsészrevétel szerint az összefüggőség minden lépésben megmarad! Amikor már nincs kör, egy összefüggő, körmentes gráfot (fát) kaptunk ugyanazon az $n$ csúcson, amelynek a 2. lemma szerint $n - 1$ éle van. Mivel $G$-nek is $n - 1$ éle volt, **egyetlen élet sem hagyhattunk el**, tehát már $G$ maga körmentes (fa) volt!

### 5. $\text{a)} \Leftrightarrow \text{c)}$ (fa $\iff$ körmentes és $n - 1$ élű)
- **($\text{a)} \Rightarrow \text{c)}$):** A 2. lemma közvetlenül megadja.
- **($\text{c)} \Rightarrow \text{a)}$):** Legyen $G$ körmentes, $n - 1$ élű gráf, és jelölje $k \ge 1$ az összefüggő komponenseinek számát, $n_1, n_2, \dots, n_k$ pedig a komponensek csúcsszámait ($\sum_{i=1}^k n_i = n$). Mivel $G$ körmentes, minden komponens összefüggő és körmentes, vagyis fa! A 2. lemma szerint a komponensek éleinek száma rendre $n_1 - 1, \dots, n_k - 1$, így $G$ összes élének száma:
  $$|E(G)| = \sum_{i=1}^k (n_i - 1) = \sum_{i=1}^k n_i - k = n - k.$$
  Mivel a feltétel szerint $|E(G)| = n - 1$, ezért $n - k = n - 1 \implies k = 1$, tehát $G$ **összefüggő**, azaz fa! $\blacksquare$

::: elmelet
**Elméleti háttér — a fák három alapvető tulajdonságának kapcsolata.**
Egy $n$ csúcsú gráf három kulcstulajdonsága az **(1) összefüggőség**, a **(2) körmentesség** és az **(3) $|E| = n - 1$ élszám**. A jellemzési tétel lényege, hogy **bármelyik kettőből következik a harmadik** (és egyben az is, hogy az „összefüggő” minimális, a „körmentes” pedig maximális az élszámra nézve!). Az f) pont pedig azt mondja ki, hogy a fa a lehető legegyszerűbb összefüggő hálózat: minden csúcspár között egyetlen egyedi útvonal létezik.
:::

---

## 61. feladat

a) Bizonyítsuk be, hogy minden fában van legalább 2 elsőfokú csúcs!

b) Igazoljuk, hogy ha egy fában van $k$-adfokú csúcs, akkor legalább $k$ darab elsőfokú csúcs van benne!

c) Hány éle van egy $n$ pontú $k$ komponensű, körmentes egyszerű gráfnak?

**Megoldás.**

### (a) Minden legalább $2$ csúcsú fában van legalább $2$ elsőfokú csúcs

*(Megjegyzés: Az $1$ csúcsú, $0$ élű fában nincs $1$-edfokú csúcs, mert ott $\deg = 0$; az állítás tehát minden $n \ge 2$ csúcsú fára vonatkozik.)*

**1. bizonyítás (fokszámösszeggel):**
Egy $n \ge 2$ csúcsú fa összefüggő, így minden csúcs foka legalább $1$ ($\deg(v) \ge 1$). A 60. feladat szerint a fának $n - 1$ éle van, tehát a kézfogási lemma alapján a fokszámok összege:
$$\sum_{v \in V} \deg(v) = 2(n - 1) = 2n - 2.$$
Tegyük fel indirekt, hogy legfeljebb $1$ darab elsőfokú csúcs van a fában! Ekkor a többi $n - 1$ csúcs foka legalább $2$, így a fokszámösszeg legalább:
$$1 + 2(n - 1) = 2n - 1 > 2n - 2,$$
ami ellentmondás! Tehát legalább $2$ elsőfokú csúcs van. $\blacksquare$

**2. bizonyítás (leghosszabb úttal):**
Legyen $P = v_0 v_1 \dots v_m$ ($m \ge 1$) egy leghosszabb egyszerű út a fában! A 60. feladat 1. lemmájának érvelésével sem $v_0$-nak, sem $v_m$-nek nem lehet az úton kívüli és az úton belüli távolabbi szomszédja sem (különben az út meghosszabbítható lenne, vagy kör jönne létre). Így $\deg(v_0) = 1$ és $\deg(v_m) = 1$, és $m \ge 1$ miatt $v_0 \neq v_m$ két különböző elsőfokú csúcs!

### (b) Ha van $k$-adfokú csúcs, akkor legalább $k$ elsőfokú csúcs van

*(Ha $k = 1$, az állítás triviális; ha $k \ge 2$, akkor $n \ge k + 1 \ge 3$.)*

**1. bizonyítás (algebrai, a fokszámok átlagolásával):**
Jelölje $L$ a fa elsőfokú csúcsainak (leveleinek) számát, és legyen $v$ a $k$-adfokú csúcs ($k \ge 2$). Mivel $\sum_{u \in V} \deg(u) = 2n - 2$, vonjunk ki minden csúcsnál $2$-t:
$$\sum_{u \in V} (\deg(u) - 2) = (2n - 2) - 2n = -2.$$
Elemezzük az összeg tagjait:
- A $L$ darab elsőfokú csúcs mindegyike $(1 - 2) = \mathbf{-1}$-et ad (ez összesen $-L$).
- A $v$ csúcs hozzájárulása $\mathbf{k - 2} \ge 0$ (ő nem elsőfokú!).
- Minden más csúcs foka legalább $2$, így hozzájárulásuk $\deg(u) - 2 \ge 0$.
Ezért:
$$-2 = \sum_{u \in V} (\deg(u) - 2) \ge -L + (k - 2) \implies \mathbf{L \ge k}. \ \blacksquare$$

**2. bizonyítás (szemléletes, áganként):**
A $v$ csúcs törlésével a fa $k$ darab független komponensre (ágra) esik szét — mindegyik ág egy-egy fa, amelyben a $v$-vel összekötött csúcsból kiindulva egy leghosszabb út végpontja (vagy ha az ág $1$ csúcsú, maga az a csúcs) levél lesz az eredeti fában! Így mind a $k$ ágban van legalább $1$ levél, és ezek különbözőek.

### (c) $n$ pontú, $k$ komponensű körmentes egyszerű gráf élszáma: $n - k$

Mivel a gráf körmentes, mindegyik összefüggő komponense maga is körmentes és összefüggő, azaz **fa**!
Jelölje a $k$ darab komponens csúcsszámait $n_1, n_2, \dots, n_k$ ($n_1 + n_2 + \dots + n_k = n$).
A 60. feladat szerint az $i$-edik komponensnek $n_i - 1$ éle van, így az összes él száma:
$$|E| = \sum_{i=1}^k (n_i - 1) = (n_1 + n_2 + \dots + n_k) - k = \mathbf{n - k}.$$

::: elmelet
**Elméleti háttér — az „$\sum (\deg(u) - 2) = -2$” mérleg formula.**
A $\sum_{u \in V} (\deg(u) - 2) = -2$ azonosság a fák fokszámszerkezetének leghasznosabb mérlege: a levelek „$-1$-et nyomnak a mérlegen”, a $2$-es fokú belső csúcsok „$0$-t”, a $d \ge 3$ fokú elágazások pedig „$(d - 2)$-t”. Egyensúlyban ($-2$ összegnél) pontosan így kapható meg a fa leveleinek száma is:
$$L = 2 + \sum_{\deg(u) \ge 3} (\deg(u) - 2).$$
Ebből a b) állításnál erősebb is azonnal látszik: $L \ge 2 + (\Delta - 2) = \Delta$!
:::

---

## 62. feladat

a) Mutasd meg, hogy bármely egyszerű gráfban van két csúcs, melyeknek ugyanannyi a foka! Igaz-e ez nem feltétlenül egyszerű gráfokra is?

b) Bizonyítsd be, hogy egy egyszerű gráfban a páratlan fokú csúcsok száma páros!

c) Melyek azok a gráfok, amelyekben bármely két élnek van közös végpontja?

**Megoldás.**

### (a) Két azonos fokú csúcs egyszerű gráfban (és ellenpélda nem egyszerűre)

*(Megjegyzés: Az állítás természetesen $n \ge 2$ csúcsú gráfokra értendő, hiszen $1$ csúcsú gráfban nincs két különböző csúcs.)*

1. **Egyszerű gráfra mindig igaz ($n \ge 2$):**
   Egy $n$ csúcsú egyszerű gráfban egyetlen csúcs sem lehet szomszédos önmagával, és egyetlen más csúccsal sem lehet egynél több éllel összekötve, ezért minden csúcs foka a következő $n$ érték valamelyike lehet:
   $$\deg(v) \in \{0, 1, 2, \dots, n - 1\}.$$
   Első pillantásra $n$ csúcsra $n$ lehetséges érték jut, tehát a skatulyaelv még nem működik azonnal! Azonban figyeljük meg a két szélső értéket ($0$ és $n - 1$):
   - Ha van a gráfban $0$-fokú (izolált) csúcs, akkor ő senkivel sem szomszédos — ezért *egyetlen* másik csúcs sem lehet szomszédos mind a másik $n - 1$ csúccsal (hiszen ezzel az izolált csúccsal nem szomszédos!), vagyis nem létezhet $(n - 1)$-edfokú csúcs.
   - Megfordítva, ha van $(n - 1)$-edfokú csúcs, az mindenkivel szomszédos, így nem létezhet $0$-fokú csúcs.
   Következésképpen a $0$ és az $n - 1$ fokszám **nem fordulhat elő egyszerre** ugyanabban az egyszerű gráfban! Így a $n$ csúcs fokszámai valójában csak legfeljebb **$n - 1$** különböző értéket vehetnek fel (vagy $\{0, \dots, n - 2\}$-ből, vagy $\{1, \dots, n - 1\}$-ből). A skatulyaelv szerint van két csúcs, amelyek foka megegyezik! $\blacksquare$

2. **Nem egyszerű gráfra NEM igaz:**
   Ha megengedünk hurokéleket vagy párhuzamos éleket, már egy $2$ csúcsú gráfban is lehetnek különbözőek a fokok!
   - *Példa hurokéllel ($n = 2$):* Csúcsok $a, b$; élek: az $ab$ él és egy hurokél $b$-n. Ekkor $\deg(a) = 1$, $\deg(b) = 3$ (vagy csak $1$ hurokél $b$-n: $\deg(a) = 0, \deg(b) = 2$).
   - *Példa hurokél nélkül, csak többszörös élekkel ($n = 3$):* Csúcsok $a, b, c$; élek: $ab$ és két párhuzamos $bc$ él. Ekkor $\deg(a) = 1$, $\deg(b) = 3$, $\deg(c) = 2$ — mind különböző!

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

### (b) A páratlan fokú csúcsok száma páros

Osszuk a $V$ csúcshalmazt a páros fokú ($V_{\mathrm{ps}}$) és páratlan fokú ($V_{\mathrm{ptl}}$) csúcsok halmazára. A kézfogási lemma szerint:
$$\sum_{v \in V_{\mathrm{ps}}} \deg(v) + \sum_{v \in V_{\mathrm{ptl}}} \deg(v) = \sum_{v \in V} \deg(v) = 2|E|.$$
A jobb oldal ($2|E|$) és az első összeg (csupa páros szám összege) egyaránt páros, ezért a második összegnek, $\sum_{v \in V_{\mathrm{ptl}}} \deg(v)$-nek is **párosnak** kell lennie!
Mivel minden $v \in V_{\mathrm{ptl}}$-re $\deg(v)$ páratlan, páratlan számok összege pedig pontosan akkor páros, ha az összeadandók száma ($|V_{\mathrm{ptl}}|$) **páros**, ezért a páratlan fokú csúcsok száma páros. $\blacksquare$ *(Megjegyzés: ez hurok- és párhuzamos éleket tartalmazó gráfokra is igaz!)*

### (c) Gráfok, amelyekben bármely két élnek van közös végpontja

Vizsgáljuk meg először **egyszerű gráfokra** (és az esetleges izolált csúcsokról ne feledkezzünk meg — azok tetszőleges számban hozzáadhatók, hiszen nem visznek be új élet!).

**Állítás (egyszerű gráfokra):** *Egy egyszerű gráfban akkor és csak akkor van bármely két élnek közös végpontja, ha az izolált csúcsoktól eltekintve a gráf vagy **üres**, vagy **csillag ($K_{1, k}$, $k \ge 1$)**, vagy **háromszög ($K_3$)**.*

*Bizonyítás:*
1. *Elégségesség:* Üres gráfban és $1$ élű ($K_{1,1}$) gráfban üresen igaz. A $K_{1, k}$ csillagban minden él tartalmazza a középpontot; a $K_3$ háromszögben bármely két él a $3$ csúcs közül közösben találkozik (skatulyaelv: $2 + 2 = 4 > 3$).
2. *Szükségesség:* Tegyük fel, hogy a gráfnak van legalább $2$ éle, és bármely két élnek van közös végpontja.
   - Ha létezik olyan $c$ csúcs, amely **minden élnek végpontja**, akkor minden él $c$-ből indul, tehát az izolált csúcsoktól eltekintve a gráf egy **$K_{1, k}$ csillag**!
   - Tegyük fel tehát, hogy *nincs* ilyen közös $c$ csúcs!
     Vegyünk egy tetszőleges $e_1 = ab$ élt.
     - Mivel nem minden él tartalmazza $b$-t, van $b$-t nem tartalmazó él; mivel annak metszenie kell $ab$-t, szükségképpen átmegy $a$-n! Legyen egy ilyen él $e_2 = ac$ ($c \neq b$).
     - Mivel nem minden él tartalmazza $a$-t sem, van $a$-t nem tartalmazó $e_3$ él. Ennek metszenie kell $e_1 = ab$-t (tehát áthalad $b$-n) és $e_2 = ac$-t (tehát áthalad $c$-n) is! Egyszerű gráfban így $e_3 = bc$.
     - Így megjelent a $\{a, b, c\}$ háromszög ($ab, ac, bc$)!
     - Lehet-e ezeken kívül bármilyen negyedik $e_4$ él a gráfban? Az $e_4$ élnek egyszerre metszenie kell $ab$-t, $bc$-t és $ca$-t! Ha $e_4$ két végpontja közül legalább az egyik nem $\{a, b, c\}$-beli lenne, akkor a másik végpontja legfeljebb a háromszög két élét érinthetné, a szemközti harmadikat nem! Tehát $e_4$ *mindkét* végpontjának $\{a, b, c\}$-ben kell lennie — egyszerű gráfban azonban $\{a, b, c\}$ között már mind a három él szerepel!
     Így az izolált csúcsoktól eltekintve a gráf kizárólag a **$K_3$ háromszög** lehet. $\blacksquare$

*(Kiegészítés nem egyszerű gráfokra: ha párhuzamos élek vagy hurokélek megengedettek, akkor az izolált csúcsok mellett bármely csillag többszörös élekkel és a középpontján hurokélekkel, illetve a $K_3$ többszörös élekkel — de hurokélek nélkül, mert egy csúcson lévő hurokél nem metszi a szemközti oldalt! — adja az összes megoldást.)*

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
**Elméleti háttér — a Helly-tulajdonság és az Erdős–Ko–Rado alapötlete.**
A c) feladat gráfnyelvi megfogalmazása egy metsző halmazrendszernek: a gráf élei $2$ elemű részhalmazok, amelyek páronként metszik egymást! Ha minden halmaz átmegy egy rögzített ponton, az a „triviális” (csillag) metsző család; a nemtriviális metsző $2$-halmazcsalád egyetlen lehetséges alakja a $K_3$ háromszög (ez az Erdős–Ko–Rado-tétel $k = 2$-es speciális esete!).
:::

---

## 63. feladat

Bizonyítsd be, hogy egy hattagú társaságban van három ember, akik ismerik egymást, vagy van három olyan ember, akik közül senki sem ismeri a másik kettőt!

**Megoldás.**

Modellezzük a társaságot egy $6$ csúcsú teljes gráffal ($K_6$), amelyben a $6$ ember a csúcs, és az összes $\binom{6}{2} = 15$ csúcspár közötti élet két színnel színezzük:
- **kék él:** a két ember ismeri egymást (ez a $G$ ismeretségi gráf éle);
- **piros szaggatott él:** a két ember nem ismeri egymást (ez a $\overline{G}$ komplementer gráf éle).

A bizonyítandó állítás az, hogy ebben a kétszínű $K_6$-ban van **egyszínű háromszög** (vagy egy kék $K_3$, vagy egy piros $K_3$).

**Bizonyítás:**
1. Válasszunk ki egy tetszőleges $v$ csúcsot! Mivel rajta kívül még $5$ csúcs van, $v$-ből pontosan **$5$ él** indul ki (mindegyik kék vagy piros).
2. A $5$ élet a $2$ szín (kék / piros) skatulyáiba soroljuk. A skatulyaelv általános alakja szerint ($\lceil 5/2 \rceil = 3$) a két színből legalább az egyikből indul **legalább $3$ él** $v$-ből.
3. A szimmetria miatt (a kék és piros szerepének felcserélhetősége okán) feltehetjük, hogy $v$-ből legalább $3$ **kék** él indul; jelölje ezek három másik végpontját $x, y, z$!
4. Vizsgáljuk meg az $\{x, y, z\}$ háromszöget alkotó $\{xy, yz, zx\}$ éleket:
   - **1. eset:** Ha $x, y, z$ közül legalább két csúcs között **kék** él fut (mondjuk $xy$ kék), akkor $v, x, y$ között mind a három él ($vx, vy, xy$) kék — tehát találtunk egy **kék háromszöget** (három kölcsönös ismerőst)!
   - **2. eset:** Ha $x, y, z$ között *egyetlen* kék él sincs, akkor az $\{xy, yz, zx\}$ élek mindegyike **piros** — tehát $\{x, y, z\}$ egy **piros háromszöget** alkot (három embert, akik közül senki sem ismeri a másik kettőt)!

Mindkét esetben találtunk egyszínű háromszöget, amivel az állítást igazoltuk. $\blacksquare$

*(Élesség — miért nem elég $5$ ember? Ha a társaság csak $5$ tagú, a $C_5$ ötszög éleit kékre, a komplementerét — az ötágú csillagot — pirosra festve sem kék, sem piros háromszög nem keletkezik, hiszen $C_5$ is és $\overline{C_5} \cong C_5$ is háromszögmentes!)*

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
**Elméleti háttér — Ramsey tétele és az $R(3, 3) = 6$ Ramsey-szám.**
Jelölje $R(k, l)$ azt a legkisebb $n$ csúcsszámot, amelyre a $K_n$ teljes gráf bármely piros–kék élszínezésében van vagy egy kék $K_k$, vagy egy piros $K_l$. A 63. feladat pontosan azt bizonyította be (a $C_5$-ös ellenpéldával együtt), hogy **$R(3, 3) = 6$**! Ugyanezzel a „rögzítsünk egy $v$ csúcsot és alkalmazzuk a skatulyaelvet a szomszédaira” ötlettel bizonyítható általában a Ramsey-számok létezése és az $R(k, l) \le R(k - 1, l) + R(k, l - 1)$ becslés is.
:::

---

## 64. feladat

a) Mutassuk meg, hogy ha egy véges gráf minden pontjának foka legalább kettő, akkor a gráfban van kör! Igaz-e, hogy bármely pont benne van egy körben? (És mi a helyzet végtelen gráfok esetén?)

b) Mutassuk meg, hogy ha egy véges egyszerű gráf minden pontjának foka legalább $k$, akkor a gráfban van olyan kör, mely legalább $k + 1$ csúcsot tartalmaz!

**Megoldás.**

### (a) $\delta(G) \ge 2$ véges gráfban van kör

1. **A kör létezése:**
   - Ha a gráf nem egyszerű, és van benne hurokél vagy párhuzamos élpár, akkor ezek máris $1$-, illetve $2$-hosszú kört alkotnak, készen vagyunk!
   - Ha nincs hurok- és párhuzamos él, vegyünk egy **leghosszabb egyszerű utat** a gráfban:
     $$P = v_0 v_1 v_2 \dots v_m$$
     (véges gráfban csak véges sok egyszerű út van, és mivel van legalább egy csúcs, amelynek foka $\ge 2$, az élek száma nem $0$, így $m \ge 1$).
   - Vizsgáljuk meg a $v_0$ kezdőpont szomszédait!
     - Mivel $P$ a *leghosszabb* egyszerű út, $v_0$-nak nem lehet $P$-n *kívüli* $u$ szomszédja (különben az $u v_0 v_1 \dots v_m$ út hosszabb volna $P$-nél!).
     - Tehát $v_0$ összes szomszédja a $\{v_1, v_2, \dots, v_m\}$ csúcsok közül kerül ki.
   - Mivel $\deg(v_0) \ge 2$ és $v_0$ egyszerűen kapcsolódik, $v_1$-en kívül van legalább még egy szomszédja az úton: jelölje ezt $v_i$ ($i \ge 2$).
   - Ekkor a $v_0 v_1 \dots v_i v_0$ csúcssorozat egy $i + 1 \ge 3$ csúcsú **egyszerű kör** a gráfban! $\blacksquare$

2. **Igaz-e, hogy bármely pont benne van egy körben? NEM!**
   *Ellenpélda:* Vegyünk két diszjunkt háromszöget, és kössünk egy-egy csúcsukat egy új közbülső $w$ csúcson áthaladó $2$-hosszú úttal össze! (Lásd a jobb oldali ábrát.)
   Ebben a $7$ csúcsú egyszerű gráfban minden csúcs foka $2$ vagy $3$ (tehát minden fok $\ge 2$), azonban a középső $w$ csúcs **egyetlen körön sincs rajta** (mindkét ráfutó él elvágó él / híd, törlésük kettévágja a gráfot!).

3. **Mi a helyzet végtelen gráfok esetén? HAMIS!**
   *Ellenpélda:* Tekintsük azt a végtelen gráfot, amelynek csúcsai az egész számok ($\mathbb{Z} = \{\dots, -2, -1, 0, 1, 2, \dots\}$), és minden $n \in \mathbb{Z}$-t csak az $n - 1$-gyel és az $n + 1$-gyel kötünk össze (egy kétirányban végtelen út). Minden egyes csúcs foka pontosan $2$, a gráf mégsem tartalmaz kört! *(A fenti bizonyítás ott bukik meg, hogy végtelen gráfban nem biztos, hogy létezik leghosszabb út!)*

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
    \node at (2.35, -0.8) {\scriptsize Leghosszabb út: $v_0$ szomszédja ($v_i$, $i \ge 2$) kört zár be};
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

### (b) Ha egy véges egyszerű gráfban minden fok $\ge k$ ($k \ge 2$), akkor van legalább $k + 1$ csúcsú kör

*(Megjegyzés: Ha $k = 1$, a $K_2$ gráfban minden fok $1$, és nincs kör — egy egyszerű körnek legalább $3$ csúcsa van, így a feladat hallgatólagosan $k \ge 2$-t feltételez.)*

1. Vegyünk újra egy **leghosszabb egyszerű utat** a gráfban: $P = v_0 v_1 \dots v_m$ (mivel $\delta(G) \ge k \ge 2$, biztosan van él, és valójában $m \ge k$ is lesz!).
2. A maximalitás miatt $v_0$ minden szomszédja rajta van a $P$ úton: $N(v_0) \subseteq \{v_1, v_2, \dots, v_m\}$.
3. Mivel $G$ **egyszerű**, $v_0$-nak legalább $k$ darab *különböző* szomszédja van $P$-n!
4. Jelölje $v_i$ a $v_0$ **legnagyobb indexű** (a sorban legtávolabbi) szomszédját $P$-n! Mivel a $\{v_1, v_2, \dots, v_i\}$ halmaz tartalmazza $v_0$ mind a legalább $k$ szomszédját, elemszáma legalább $k$:
   $$i \ge k.$$
5. Ekkor a $v_0 v_1 v_2 \dots v_i v_0$ zárt séta egy egyszerű kör, amely $v_0$-tól $v_i$-ig pontosan **$i + 1 \ge k + 1$** csúcsot (és ugyanannyi élt) tartalmaz! $\blacksquare$

::: elmelet
**Elméleti háttér — a leghosszabb út módszere és az élesség.**
A leghosszabb út (extrémális) érvelése alapvető gráfelméleti eszköz: ha egy véges $P$ út maximális, a végpontok *teljes szomszédsága* az út belsejébe kényszerül! Ebből egyszerű gráfban azonnal adódik a $C_{\ge \delta + 1}$ kör (sőt a $K_{k+1}$ teljes gráf megmutatja, hogy a $k + 1$ csúcsszám **éles**: $K_{k+1}$-ben minden fok $k$, és a leghosszabb kör is csak $k + 1$ csúcsú!). Figyeljük meg, hogy az **egyszerűség** döntő volt: ha párhuzamos élek megengedettek lennének, két csúcs között $k$ párhuzamos éllel minden fok $k$ lehetne úgy, hogy csak $2$ hosszú körök vannak!
:::

---

## 65. feladat

Mutasd meg, hogy ha $G$ tetszőleges egyszerű gráf, akkor $G$ és $\overline{G}$ ($G$ komplementere) közül legalább az egyik összefüggő! Lehet-e $G$ és $\overline{G}$ is összefüggő, ha a csúcsok száma legalább kettő?

**Megoldás.**

### 1. $G$ és $\overline{G}$ közül legalább az egyik összefüggő

*(Ha $|V| = 1$, mindkét gráf egyetlen izolált csúcsból áll, tehát mindkettő összefüggő.)*

Tegyük fel, hogy $G$ **nem összefüggő**! Azt fogjuk belátni, hogy ekkor $\overline{G}$ szükségképpen **összefüggő**.
Legyen $u$ és $v$ két tetszőleges különböző csúcsa $V$-nek! Vizsgáljuk meg két eset szerint, hogy van-e út köztük $\overline{G}$-ben:
- **1. eset: $u$ és $v$ a $G$ gráf *különböző* összefüggő komponenseiben vannak.**
  Ekkor $G$-ben biztosan nincs $uv$ él köztük (különben ugyanabban a komponensben lennének). Következésképpen a $\overline{G}$ komplementer gráfban $uv$ **él**! Tehát $u$ és $v$ között $1$ lépésben vezet út $\overline{G}$-ben.
- **2. eset: $u$ és $v$ a $G$ gráf *ugyanazon* összefüggő komponensében vannak.**
  Mivel $G$ nem összefüggő, létezik legalább egy másik komponense $G$-nek — válasszunk abból egy tetszőleges $w$ csúcsot!
  Ekkor $w$ különböző komponensben van mind $u$-tól, mind $v$-től $G$-ben, így $uw \notin E(G)$ és $vw \notin E(G)$. A komplementer definíciója miatt ezért mind $uw$, mind $vw$ éle $\overline{G}$-nek:
  $$u - w - v$$
  egy $2$ hosszú út $u$ és $v$ között $\overline{G}$-ben!

Mivel bármely két különböző $u, v$ csúcs között van út $\overline{G}$-ben (hossza $1$ vagy $2$), a $\overline{G}$ gráf **összefüggő**! $\blacksquare$

### 2. Lehet-e mindkettő összefüggő, ha $n \ge 2$?

**Igen, ha $n \ge 4$! Ha $n = 2$ vagy $n = 3$, akkor NEM.**

Elemezzük $n$ értékei szerint:
- **$n = 2$:** Csak $2$ egyszerű gráf van: vagy van köztük él ($K_2$, összefüggő, komplementere $2K_1$ nem összefüggő), vagy nincs él ($2K_1$, nem összefüggő, komplementere $K_2$). Nem lehet mindkettő összefüggő!
- **$n = 3$:** Egy $3$ csúcsú összefüggő gráfnak legalább $2$ éle van ($P_3$ vagy $K_3$). Ekkor a komplementernek legfeljebb $\binom{3}{2} - 2 = 1$ éle van, márpedig egy $3$ csúcsú gráfnak az összefüggőséghez legalább $2$ él kell! Így nem lehet mindkettő összefüggő.
- **$n \ge 4$:** Mindig van ilyen! Például vegyük az $n$ csúcsú **$P_n$ utat** ($1 - 2 - \dots - n$):
  - $P_n$ nyilván összefüggő.
  - $\overline{P_n}$ is összefüggő minden $n \ge 4$-re! Speciálisan $n = 4$-re $\overline{P_4} \cong P_4$ ($3 - 1 - 4 - 2$ út, ld. 58. feladat); általánosan pedig $n \ge 4$-re a $2 - n - 1 - (n - 1)$ és $(n-1) - 2 - \dots$ éleken át minden csúcs elérhető (mivel $1$ szomszédos $3, \dots, n$-nel, a $2$ pedig $n$-nel és $4, \dots, n$-nel).

::: elmelet
**Elméleti háttér — az élszám-feltétel és a komplementer átmérője.**
A bizonyítás azt is megmutatja, hogy ha $G$ nem összefüggő, akkor $\overline{G}$ nemcsak összefüggő, hanem **átmérője legfeljebb $2$** (minden két csúcs távolsága $1$ vagy $2$)! Az $n = 2, 3$ kizárása általánosabb alapelvből is kijön: $n$ csúcsú gráfnak az összefüggőséghez legalább $n - 1$ él kell, így ha $G$ és $\overline{G}$ is összefüggő, akkor $\binom{n}{2} = |E(G)| + |E(\overline{G})| \ge 2(n - 1)$, ami $n^2 - 5n + 4 = (n - 1)(n - 4) \ge 0 \iff n \ge 4$ ($n \ge 2$-re)!
:::

---

## 66. feladat

Igazold, hogy ha $G$ összefüggő gráf, akkor $G$-ben bármely két leghosszabb útnak van közös csúcsa! Igaz-e az állítás nem összefüggő gráfra is?

**Megoldás.**

### 1. Összefüggő gráfra igaz

Jelölje $L$ a $G$ gráfban található leghosszabb egyszerű utak hosszát (élszámát; ha $n = 1$, $L = 0$ és az egyetlen csúcs közös; tegyük fel $L \ge 1$).
Tegyük fel indirekt, hogy létezik két olyan $L$ hosszúságú egyszerű út, $P$ és $Q$, amelyeknek **nincs közös csúcsa** ($V(P) \cap V(Q) = \emptyset$).

1. Mivel $G$ összefüggő, létezik út $P$ csúcsai és $Q$ csúcsai között. Válasszunk az összes olyan út közül, amely $P$-ből indul és $Q$-ba érkezik, egy **legrövidebb** $R$ utat!
   Legyen $R$ kezdőpontja $p \in V(P)$, végpontja pedig $q \in V(Q)$.
   *Fontos tulajdonság:* Az $R$ minimalitása miatt $R$ egyetlen *belső* csúcsa sem esik sem $P$-be, sem $Q$-ba (ha ugyanis egy belső csúcsa $P$-ben vagy $Q$-ban volna, onnan vagy odáig egy rövidebb összekötő utat kapnánk)! Továbbá $V(P) \cap V(Q) = \emptyset$ miatt $p \neq q$, így $R$ hossza $|E(R)| \ge 1$.
2. A $p$ csúcs a $P$ utat két szakaszra vágja (az egyik lehet $0$ hosszú, ha $p$ végpont), amelyek hosszának összege $L$. Ezért a két szakasz közül a hosszabbik — jelölje ezt $P'$ — legalább fél hosszúságú:
   $$|E(P')| \ge \frac{L}{2}.$$
3. Hasonlóan, a $q$ csúcs a $Q$ utat két szakaszra osztja, és a hosszabbik — jelölje $Q'$ — szintén legalább $\frac{L}{2}$ hosszú:
   $$|E(Q')| \ge \frac{L}{2}.$$
4. Fűzzük össze a $P'$ szakaszt (a végétől $p$-ig), az $R$ összekötő utat ($p$-től $q$-ig) és a $Q'$ szakaszt ($q$-tól a végéig)!
   - Mivel $P' \subseteq P$, $Q' \subseteq Q$, és $R$ belső csúcsai kívül esnek $P \cup Q$-n, az összefűzött $P' + R + Q'$ séta **egyszerű út** (egyetlen csúcsa sem ismétlődik)!
   - Ennek az új útnak a hossza:
     $$|E(P')| + |E(R)| + |E(Q')| \ge \frac{L}{2} + 1 + \frac{L}{2} = L + 1 > L.$$
   Ez ellentmond annak, hogy $L$ volt a leghosszabb egyszerű út hossza $G$-ben!

Tehát bármely két leghosszabb útnak van közös csúcsa. $\blacksquare$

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

### 2. Nem összefüggő gráfra NEM igaz

*Ellenpélda:* Vegyünk két diszjunkt élt ($G = K_2 \cup K_2$, azaz $4$ csúcs és $2$ független él). Mindkét él egy $1$ hosszú leghosszabb út $G$-ben, és nincs közös csúcsuk!

::: elmelet
**Elméleti háttér — az útfelezős extremális érv.**
A bizonyítás klasszikus mintapéldája az **indirekt szélsőérték-bővítésnek**: feltesszük két diszjunkt maximum létezését, és a félbevágott feleik összekötésével még nagyobbat építünk. Érdekesség, hogy bár *bármely két* leghosszabb útnak van közös csúcsa, az már **nem** igaz, hogy *minden* leghosszabb útnak van egy *egyetlen* közös csúcsa (azaz $3$ leghosszabb út metszete már lehet üres — bár sokáig nyitott Gallai-sejtés volt!).
:::

---

## 67. feladat

Van-e olyan egyszerű gráf, amelyben a csúcsok foka

a) $3, 3, 3, 2, 2, 2, 1, 1, 1$? b) $6, 6, 5, 4, 4, 3, 2, 2, 1$? c) $7, 7, 7, 6, 6, 6, 5, 5, 5$? d) $1, 3, 3, 4, 5, 6, 6$?

e) $5, 2, 2, 2, 1$? f) $5, 5, 2, 2, 1, 1$? g) $6, 6, 6, 6, 3, 3, 2, 2$?

**Megoldás.**

A fokszámsorozatok eldöntéséhez a **kézfogási lemmát** (páros összeg), a **maximális fokszámot** ($d_i \le n - 1$), a **Havel–Hakimi-algoritmust** és az **Erdős–Gallai-egyenlőtlenségeket** használjuk.

### (a) $3, 3, 3, 2, 2, 2, 1, 1, 1$: VAN
Fokszámösszeg: $9 + 6 + 3 = 18$ (páros), $n = 9$.
Alkalmazzuk a **Havel–Hakimi-algoritmust** (elhagyjuk az első $d_1$ csúcsot, a következő $d_1$ csúcs fokából $1$-et levonunk, és csökkenő sorrendbe rendezzük):
$$(\mathbf{3}, 3, 3, 2, 2, 2, 1, 1, 1) \longrightarrow (2, 2, 1, 2, 2, 1, 1, 1) \stackrel{\text{rend.}}{=} (\mathbf{2}, 2, 2, 2, 1, 1, 1, 1)$$
$$\longrightarrow (1, 1, 2, 1, 1, 1, 1) \stackrel{\text{rend.}}{=} (\mathbf{2}, 1, 1, 1, 1, 1, 1) \longrightarrow (0, 0, 1, 1, 1, 1) \stackrel{\text{rend.}}{=} (1, 1, 1, 1, 0, 0).$$
A kapott $(1, 1, 1, 1, 0, 0)$ sorozat nyilván realizálható (két független él + két izolált csúcs), így a Havel–Hakimi-tétel szerint az eredeti sorozat is realizálható!
*Konkrét konstrukció:* Egy $C_6$ kör minden második csúcsára ragasszunk egy-egy függő élt (levelet): ekkor a körön $3$ csúcs foka $3$, $3$ csúcs foka $2$, és a $3$ levél foka $1$.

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

### (b) $6, 6, 5, 4, 4, 3, 2, 2, 1$: NINCS
Számoljuk össze a fokokat:
$$6 + 6 + 5 + 4 + 4 + 3 + 2 + 2 + 1 = 33,$$
ami **páratlan**! A kézfogási lemma szerint ilyen gráf nem létezhet.

### (c) $7, 7, 7, 6, 6, 6, 5, 5, 5$: VAN
Itt $n = 9$ csúcs van, a fokok nagyok! Váltsunk át a **komplementer gráf** ($\overline{G}$) fokszámaira: minden $d_i$ helyett $\overline{d}_i = (n - 1) - d_i = 8 - d_i$ adódik!
Az eredeti $(7, 7, 7, 6, 6, 6, 5, 5, 5)$ sorozat komplementer fokszámai:
$$(1, 1, 1,\ 2, 2, 2,\ 3, 3, 3).$$
Ez pontosan az **a)** részben már igazolt $(3, 3, 3, 2, 2, 2, 1, 1, 1)$ sorozat (csak fordított sorrendben)!
Mivel van ilyen $\overline{G}$ egyszerű gráf (az alábbi ábrán például két diszjunkt háromszög, ahol az egyikhez $3$ függő él csatlakozik), ennek komplementere, $G = \overline{\overline{G}}$, pontosan a keresett egyszerű gráf.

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

### (d) $1, 3, 3, 4, 5, 6, 6$: NINCS
Itt $n = 7$ csúcs van, és szerepel benne **két darab $6$-odfokú** csúcs! Egy $7$ csúcsú egyszerű gráfban egy $6$-odfokú csúcs az összes többi csúccsal össze van kötve, tehát ha kettő is van belőle, minden másik csúcs össze van kötve mindkettővel $\implies$ minden csúcs foka legalább $2$ kell legyen! Ezért az $1$-es fokszám lehetetlen.

### (e) $5, 2, 2, 2, 1$: NINCS
A sorozatban $n = 5$ csúcs van; egy $5$ csúcsú egyszerű gráfban bármely csúcs legfeljebb a többi $4$ csúccsal lehet szomszédos ($\deg \le 4$), így $5$-ödfokú csúcs nem létezhet!

### (f) $5, 5, 2, 2, 1, 1$: NINCS
Itt $n = 6$ csúcs van, és két $5$-ödfokú csúcs is szerepel. Pontosan ugyanúgy, mint a d) részben: a két $5$-ödfokú csúcs mindenkivel szomszédos, ezért egyetlen csúcs foka sem lehet $1$ (minden fok $\ge 2$).

### (g) $6, 6, 6, 6, 3, 3, 2, 2$: NINCS
A csúcsszám $n = 8$, a fokszámösszeg $24 + 10 = 34$ (páros), és $d_i \le 7$, így a naiv feltételek teljesülnek. Nézzük azonban a **4 legnagyobb fokú csúcsot** (Erdős–Gallai-feltétel $k = 4$-re):
- E $4$ csúcs fokainak összege: $6 + 6 + 6 + 6 = 24$.
- Egymás között legfeljebb $\binom{4}{2} = 6$ élt húzhatnak be, ami $2 \cdot 6 = 12$ fokot használ el.
- A maradék $4$ csúcs (amelyek foka $3, 3, 2, 2$) felé még legalább $24 - 12 = 12$ élnek kellene mennie — csakhogy a maradék $4$ csúcs összes fokának összege csak $3 + 3 + 2 + 2 = 10 < 12$!
*(Formálisan az Erdős–Gallai-egyenlőtlenség $k = 4$-re: $24 \le 4 \cdot 3 + \min(3,4) + \min(3,4) + \min(2,4) + \min(2,4) = 12 + 10 = 22$, ellentmondás!)*

::: elmelet
**Elméleti háttér — az Erdős–Gallai-feltétel szemléletes jelentése.**
Miért szól az Erdős–Gallai-feltétel úgy, hogy $\sum_{i=1}^k d_i \le k(k-1) + \sum_{i=k+1}^n \min(d_i, k)$?
Tekintsük a csökkenőbe rendezett csúcsok közül az első $k$-t ($A$ halmaz) és a többi $n - k$-t ($B$ halmaz)! A bal oldalon az $A$-beli csúcsok fokainak összege áll. Hova futhatnak az $A$-ból induló élvégek?
1. Az $A$-n belüli élek mindegyike $2$ élvéget ad $A$-ban, és egy $k$ csúcsú egyszerű gráfban legfeljebb $\binom{k}{2}$ él van, tehát legfeljebb $2\binom{k}{2} = k(k - 1)$ fok fogyhat el $A$-n belül.
2. Minden $B$-beli $v_i$ ($i > k$) csúcsba $A$-ból legfeljebb $d_i$ él mehet (mert ennyi a foka), és legfeljebb $k$ él mehet (mert $A$-ban csak $k$ csúcs van és a gráf egyszerű!), tehát legfeljebb $\min(d_i, k)$ él érkezhet bele $A$-ból!
Ez igazolja az Erdős–Gallai-feltétel **szükségességét**; a mély tétel az, hogy ez (a páros összeggel együtt) **elégséges** is!
:::

---

## 68. feladat

Melyik az a legnagyobb $X$ szám, melyre a $8, 8, 7, 5, 4, 4, 3, 2, 1, X$ számsorozat realizálható egy egyszerű gráf fokszámsorozataként?

**Megoldás.**

**A legnagyobb lehetséges érték $X = 6$.**

1. **Elemi felső becslés és paritás ($X \le 8$, $X$ páros):**
   - A sorozatban $n = 10$ csúcs van, így egyszerű gráfban $X \le 10 - 1 = 9$.
   - A megadott $9$ fok összege: $8 + 8 + 7 + 5 + 4 + 4 + 3 + 2 + 1 = 42$ (páros). A kézfogási lemma miatt a teljes összegnek ($42 + X$-nek) párosnak kell lennie, tehát **$X$ páros**.
   Így $X \le 8$ (jelöltjeink felülről: $8, 6, 4, \dots$).

2. **Az $X = 8$ eset kizárása:**
   Ha $X = 8$, a csökkenő fokszámsorozat:
   $$8, 8, 8, 7, 5, 4, 4, 3, 2, 1.$$
   Vizsgáljuk meg az első $k = 4$ csúcsot (Erdős–Gallai-feltétel $k = 4$-re):
   - A négy legnagyobb fokú csúcs fokösszege: $8 + 8 + 8 + 7 = 31$.
   - Egymás között legfeljebb $\binom{4}{2} = 6$ élt köthetnek be, ami $4 \cdot 3 = 12$ fokot köt le.
   - A többi $6$ csúcs ($5, 4, 4, 3, 2, 1$) mindegyike legfeljebb $\min(d_i, 4)$ élt fogadhat ettől a $4$ csúcstól — tehát az $5$-ödfokú is legfeljebb $4$-et! Az ő befogadóképességük összesen:
     $$\min(5, 4) + \min(4, 4) + \min(4, 4) + \min(3, 4) + \min(2, 4) + \min(1, 4) = 4 + 4 + 4 + 3 + 2 + 1 = 18.$$
   - Összesen tehát a négy csúcs legfeljebb $12 + 18 = 30$ fokot érhet el, de nekik $31$ fok kellene ($31 > 30$)!
   *(Figyeljük meg, hogy a $k = 3$ feltétel éppen teljesült volna: $8+8+8 = 24 \le 3\cdot 2 + (3+3+3+3+3+2+1) = 24$, tehát a $k = 4$-ig kellett elmenni!)*
   Ezért $X = 8$ **nem** realizálható.

3. **Az $X = 6$ eset igazolása (Havel–Hakimi-algoritmussal):**
   Ha $X = 6$, a csökkenő fokszámsorozat: $8, 8, 7, 6, 5, 4, 4, 3, 2, 1$. Futtassuk le a Havel–Hakimi-lépéseket:
   - $(\mathbf{8}, 8, 7, 6, 5, 4, 4, 3, 2, 1) \longrightarrow (7, 6, 5, 4, 3, 3, 2, 1, 1)$
   - $(\mathbf{7}, 6, 5, 4, 3, 3, 2, 1, 1) \longrightarrow (5, 4, 3, 2, 2, 1, 1, 1)$ *(rendezve)* — pontosan: $6-1=5, 5-1=4, 4-1=3, 3-1=2, 3-1=2, 2-1=1, 1-1=0$, és marad az utolsó $1$: $(5, 4, 3, 2, 2, 1, 1, 0)$!
   - $(\mathbf{5}, 4, 3, 2, 2, 1, 1, 0) \longrightarrow (3, 2, 1, 1, 1, 1, 0)$? Nézzük pontosan: $4-1=3, 3-1=2, 2-1=1, 2-1=1, 1-1=0$, és marad $1, 0$, tehát $(3, 2, 1, 1, 1, 0, 0)$!
   - $(\mathbf{3}, 2, 1, 1, 1, 0, 0) \longrightarrow (1, 0, 0, 1, 0, 0) = (1, 1, 0, 0, 0, 0)$.
   Az $(1, 1, 0, 0, 0, 0)$ sorozat egyetlen élből és $4$ izolált csúcsból áll, tehát realizálható! A Havel–Hakimi-tétel értelmében $X = 6$-ra **létezik** a keresett egyszerű gráf.

::: elmelet
**Elméleti háttér — a Havel–Hakimi-tétel bizonyítási alapötlete.**
Miért ekvivalens egy sorozat realizálhatósága a Havel–Hakimi-redukcióéval?
1. *($\Leftarrow$):* Ha a redukált sorozatnak van realizációja $n - 1$ csúcson, hozzáveszünk egy új csúcsot, és összekötjük a megjelölt $d_1$ csúccsal — az új csúcs foka $d_1$, az összekötötteké $1$-gyel nő, így megkapjuk az eredeti sorozatot!
2. *($\Rightarrow$):* Ha az eredeti sorozat realizálható, választható olyan realizációja, amelyben a $d_1$ fokú $v_1$ csúcs éppen a $d_1$ legnagyobb fokú másik csúccsal szomszédos! Ha ugyanis $v_1$ egy kisebb fokú $u$-val szomszédos, de egy nagyobb fokú $w$-vel ($d(w) > d(u)$) nem, akkor $w$-nek van olyan $z$ szomszédja, amely $u$-nak nem szomszédja; a $\{v_1 u, w z\}$ éleket kicserélve $\{v_1 w, u z\}$-re a fokszámok változatlanok maradnak, de $v_1$ szomszédsága feljebb tolódik! Végül $v_1$ törlésével megkapjuk a redukált sorozat realizációját. $\blacksquare$
:::

---

## 69. feladat

Igazold, hogy minden önkomplementer gráf összefüggő és csúcsszáma 4-gyel osztva 0 vagy 1 maradékot ad! *Önkomplementer:* olyan egyszerű gráf, amely izomorf a komplementerével.

**Megoldás.**

Legyen $G$ egy $n$ csúcsú önkomplementer egyszerű gráf, tehát $G \cong \overline{G}$.

### 1. $G$ összefüggő

A **65. feladat** szerint bármely $G$ egyszerű gráfra igaz, hogy $G$ és $\overline{G}$ közül legalább az egyik összefüggő.
Mivel $G$ és $\overline{G}$ izomorfak, az összefüggőség pedig izomorfia-invariáns tulajdonság (vagy egyikük sem összefüggő, vagy mindkettő összefüggő!), ezért **mind $G$, mind $\overline{G}$ összefüggő**. $\blacksquare$

### 2. $n \equiv 0$ vagy $n \equiv 1 \pmod 4$

Egy $n$ csúcsú $K_n$ teljes gráfnak $\binom{n}{2} = \frac{n(n-1)}{2}$ éle van. Mivel $G$ és $\overline{G}$ élhalmaza diszjunkt és uniójuk $E(K_n)$, fennáll:
$$|E(G)| + |E(\overline{G})| = \frac{n(n - 1)}{2}.$$
Mivel $G \cong \overline{G}$, az izomorfia miatt élszámuk egyenlő ($|E(G)| = |E(\overline{G})|$), tehát:
$$2|E(G)| = \frac{n(n - 1)}{2} \implies |E(G)| = \frac{n(n - 1)}{4}.$$
Mivel $|E(G)|$ egész szám, a $4$-nek osztania kell az $n(n - 1)$ szorzatot:
$$4 \mid n(n - 1).$$
Két egymást követő egész szám ($n$ és $n - 1$) közül pontosan az egyik páros, a másik páratlan (így relatív prímek!). Ezért a $2$-es prímtényező mindkét példányának ugyanabba a tényezőbe kell esnie, vagyis:
- vagy $4 \mid n \implies n \equiv 0 \pmod 4$,
- vagy $4 \mid (n - 1) \implies n \equiv 1 \pmod 4$. $\blacksquare$

::: elmelet
**Elméleti háttér — az állítás megfordítása is igaz!**
Meglepő, de igaz, hogy a feltétel megfordítása is fennáll: **minden** $n \equiv 0$ vagy $1 \pmod 4$ pozitív egészhez *létezik* $n$ csúcsú önkomplementer gráf!
- Ha $n = 4k$: osszuk a csúcsokat négy $k$-as csoportra ($A, B, C, D$), ahol $A$ és $D$ klikk, $B$ és $C$ független halmaz, az élek pedig az $A - B$, $B - C$, $C - D$ teljes páros gráfok (ez a $P_4$ felfújt változata: a $P_4$ komplementere önmaga!).
- Ha $n = 4k + 1$: az előbbi konstrukcióhoz vegyünk hozzá egy $v$ csúcsot, és kössük össze $B \cup C$ minden csúcsával ($2k$ él).
:::

---

## 70. feladat

a) Legyen $G$ egy $n$ csúcsú egyszerű gráf, melyben minden pont foka legalább $(n - 1)/2$. Mutassuk meg, hogy $G$ összefüggő! Mutassunk ellenpéldát nem egyszerű $G$ esetén!

b) Legyen $G$ egy $n$ csúcsú egyszerű gráf, melyben bármely két nem szomszédos pont fokszámának összege legalább $n - 1$. Mutassuk meg, hogy $G$ összefüggő. És ha $G$ nem egyszerű?

**Megoldás.**

*(Megjegyzés: Az a) rész pontosan a b) rész speciális esete — hiszen ha minden $v$-re $\deg(v) \ge \frac{n-1}{2}$, akkor bármely két $u, v$-re $\deg(u) + \deg(v) \ge n - 1$! Mindenesetre mindkettő ugyanolyan átlátható közös szomszédos érveléssel bizonyítható.)*

### 1. Az összefüggőség bizonyítása egyszerű gráfra (a) és b) rész)

*(Ha $n = 1$, a gráf egyetlen csúcsból áll, triviálisan összefüggő. Legyen $n \ge 2$.)*
Legyen $u$ és $v$ a $G$ gráf két tetszőleges különböző csúcsa! Azt fogjuk megmutatni, hogy a köztük lévő távolság legfeljebb $2$ (tehát vagy szomszédosak, vagy van közös szomszédjuk)!
- **1. eset:** Ha $u$ és $v$ szomszédosak, akkor az $uv$ él egy $1$ hosszú út köztük.
- **2. eset:** Ha $u$ és $v$ **nem szomszédosak**, akkor:
  - az **a)** rész feltételéből $\deg(u) + \deg(v) \ge \frac{n - 1}{2} + \frac{n - 1}{2} = n - 1$,
  - a **b)** rész feltételéből közvetlenül $\deg(u) + \deg(v) \ge n - 1$.
  Mivel $G$ **egyszerű** gráf, és $uv \notin E(G)$, mind $u$ szomszédai ($N(u)$), mind $v$ szomszédai ($N(v)$) a fennmaradó $V \setminus \{u, v\}$ csúcshalmazba esnek, továbbá $|N(u)| = \deg(u)$ és $|N(v)| = \deg(v)$.
  Mivel azonban $|V \setminus \{u, v\}| = n - 2$, de a két részhalmaz méretének összege
  $$|N(u)| + |N(v)| = \deg(u) + \deg(v) \ge n - 1 > n - 2,$$
  a skatulyaelv (vagy a szitaformula: $|N(u) \cap N(v)| = |N(u)| + |N(v)| - |N(u) \cup N(v)| \ge (n - 1) - (n - 2) = 1$) szerint létezik legalább egy közös szomszédjuk: $w \in N(u) \cap N(v)$!
  Ekkor az $u - w - v$ út összeköti $u$-t és $v$-t.

Mivel bármely két csúcs között vezet út (sőt legfeljebb $2$ hosszú út!), $G$ **összefüggő**. $\blacksquare$

### 2. Ellenpélda nem egyszerű gráfra (mind a)-hoz, mind b)-hez)

Ha a gráf **nem egyszerű** (megengedett a hurokél vagy a párhuzamos él), egyik állítás sem igaz!
- *Legkisebb ellenpélda hurokéllel ($n = 2$):* Legyen $V = \{u, v\}$, az élek pedig egy-egy hurokél $u$-n és $v$-n (és nincs $uv$ él)! Ekkor $\deg(u) = \deg(v) = 2 \ge \frac{2-1}{2} = \frac{1}{2}$, valamint az egyetlen nem szomszédos párra $\deg(u) + \deg(v) = 4 \ge 1 = n - 1$ — mégis $2$ komponensű (nem összefüggő)!
- *Ellenpélda hurokél nélkül, csak többszörös élekkel ($n = 4$):* Két diszjunkt élpár, amelyben mindkét él meg van duplázva ($2$ párhuzamos él $u_1, u_2$ között és $2$ párhuzamos él $v_1, v_2$ között). Ekkor minden csúcs foka $2 \ge \frac{4-1}{2} = 1{,}5$ és bármely két nem szomszédos fokösszege $4 \ge 3$, mégsem összefüggő!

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
**Elméleti háttér — miért bukik meg a bizonyítás nem egyszerű gráfokra, és éles-e a korlát?**
1. Egyszerű gráfban $|N(u)| = \deg(u)$, míg hurok- és párhuzamos élekkel $|N(u)|$ jóval kisebb lehet $\deg(u)$-nál — ezért a $|N(u)| + |N(v)| \ge n - 1$ becslés már nem következik a fokszámokból!
2. Az $n - 1$ korlát **teljesen éles**: páros $n = 2m$ esetén a két diszjunkt $K_m$ klikkből álló gráfban minden csúcs foka $m - 1 = \frac{n}{2} - 1$ (és két nem szomszédos csúcs fokösszege $n - 2$), a gráf mégsem összefüggő! (Figyeljük meg a kapcsolatot az **Ore-tétellel** is: $\deg(u) + \deg(v) \ge n - 1 \implies$ összefüggő, míg $\ge n \implies$ Hamilton-kör!)
:::

---

## 71. feladat

Adott négy darab egyenként ötcsúcsú fa, négy páronként diszjunkt csúcshalmazon. A négy fában szereplő összesen 20 csúcs közül néhány összekötésével hány különböző módon egészíthető ki ez a négy fa egyetlen nagy fává, ha a csúcsokat címkézettnek tekintjük?

**Megoldás.**

**$5^4 \cdot 20^2 = 250\,000$ féleképpen.**

1. **Szerkezeti elemzés:**
   A kiinduló gráf $4$ darab $5$ csúcsú komponensből álló erdő, amelynek $n = 20$ csúcsa és $4 \cdot 4 = 16$ éle van.
   Egy $20$ csúcsú fának $19$ éle van, ezért pontosan $19 - 16 = \mathbf{3}$ új élt kell behúznunk!
   Ha a $4$ komponensét ($T_1, T_2, T_3, T_4$) egy-egy „szupercsúccsá” húzzuk össze (zsugorítjuk), akkor a behúzott $3$ él pontosan akkor alkot az egész gráfból egyetlen fát, ha ezek az új élek a $\{T_1, T_2, T_3, T_4\}$ négy szupercsúcson egy **fát** ($S$) alkotnak! (Ha az összehúzott gráfban kör vagy izolált szupercsúcs lenne, a $20$ csúcsú gráfban is volna kör, illetve nem volna összefüggő.)

2. **1. módszer — a Prüfer-kód és a multinomiális tétel segítségével (általános képlet):**
   Igazoljuk általánosan is: ha $k$ darab diszjunkt komponensünk van rendre $n_1, n_2, \dots, n_k$ címkézett csúccsal (összesen $n = \sum_{i=1}^k n_i$ csúcs), akkor a komponenseket egyetlen fává kiegészítő $(k - 1)$ élű halmazok száma:
   $$n_1 n_2 \cdots n_k \cdot n^{k - 2}.$$
   *Bizonyítás:*
   - Rögzítsük először a szupercsúcsok közötti $S$ fát! Ha $S$-ben a $T_i$ szupercsúcs fokszáma $d_i$ ($d_i \ge 1$, $\sum_{i=1}^k d_i = 2k - 2$), akkor az adott $(d_1, \dots, d_k)$ fokszámsorozatú $S$ fák száma a Prüfer-kódból **$\frac{(k - 2)!}{(d_1 - 1)!\cdots(d_k - 1)!}$** (mivel a $k - 2$ hosszú kódban az $i$ címke pontosan $d_i - 1$-szer szerepel!).
   - Egy rögzített $S$ fa esetén minden $S$-beli $\{T_i, T_j\}$ élhez meg kell választanunk a valódi végpontokat $T_i$-ben és $T_j$-ben ($n_i$-féleképpen $T_i$-ből, $n_j$-féleképpen $T_j$-ből). Mivel $T_i$-ből pontosan $d_i$ darab új él indul, $T_i$-ben a végpontokat $n_i^{d_i}$-féleképpen választhatjuk ki (egy csúcsra több új él is illeszkedhet!).
   - Összegezve az összes lehetséges $(d_1, \dots, d_k)$ fokszámsorozatra — vezessük be az $e_i := d_i - 1 \ge 0$ jelölést, ekkor $\sum_{i=1}^k e_i = (2k - 2) - k = k - 2$:
     $$\sum_{\substack{d_1 + \dots + d_k = 2k - 2 \\ d_i \ge 1}} \frac{(k - 2)!}{\prod_{i=1}^k (d_i - 1)!} \prod_{i=1}^k n_i^{d_i} = \left(\prod_{i=1}^k n_i\right) \sum_{e_1 + \dots + e_k = k - 2} \frac{(k - 2)!}{e_1! \cdots e_k!} n_1^{e_1} \cdots n_k^{e_k}.$$
   - A **multinomiális tétel** szerint a jobb oldali összeg pontosan $(n_1 + n_2 + \dots + n_k)^{k-2} = n^{k-2}$! Így a kiegészítések száma:
     $$n_1 n_2 \cdots n_k \cdot n^{k - 2}. \ \blacksquare$$

   Behelyettesítve $k = 4$, $n_1 = n_2 = n_3 = n_4 = 5$ és $n = 20$ értékeket:
   $$5^4 \cdot 20^{4-2} = 625 \cdot 400 = \mathbf{250\,000}.$$

3. **2. módszer — közvetlen esetszétválasztással $k = 4$-re (ellenőrzés):**
   A $4$ szupercsúcson Cayley tétele szerint $4^2 = 16$ fa van, két alakban:
   - **Csillag ($K_{1,3}$):** $4$ lehetőség (melyik komponens a középpont). A középpontból induló $3$ él végpontja $5^3$-féle, a $3$ levélkomponensben $5^3$-féle: $4 \cdot 5^6 = 4 \cdot 15\,625 = 62\,500$.
   - **Út ($P_4$):** $\frac{4!}{2} = 12$ lehetőség (irányítatlan utak száma $4$ csúcson). A két belső komponensben $5^2 \cdot 5^2$, a két szélsőben $5 \cdot 5$ végpontválasztás: $12 \cdot 5^6 = 12 \cdot 15\,625 = 187\,500$.
   Összesen: $62\,500 + 187\,500 = 16 \cdot 5^6 = \mathbf{250\,000}$. ✓

::: elmelet
**Elméleti háttér — az általánosított Cayley-formula.**
Ha $k = n$ és minden komponens $1$ csúcsú ($n_1 = \dots = n_n = 1$), a fenti formula visszaadja a klasszikus Cayley-tételt ($1 \cdot n^{n-2} = n^{n-2}$). A bizonyításból az is leolvasható, hogy egy $n$ csúcsú címkézett fában egy adott $k$ komponensű erdőt pontosan $n_1 \cdots n_k \cdot n^{k-2}$ feszítőfa tartalmaz részgráfként! (Összevetésként lásd a *Gyakorló (2. ZH előtt)* 1. feladatát, ahol további feltételként kikötöttük, hogy minden csúcsra legfeljebb egy új él illeszkedhet.)
:::

---

## 72. feladat (házi feladat)

Elhelyezhető-e 15 ló egy $100 \times 100$-as sakktáblára úgy, hogy mindegyik

a) pontosan három másik lovat üssön?

b) pontosan kettő másik lovat üssön?

**Megoldás.**

Tekintsük az adott elhelyezéshez tartozó $G$ **ütési gráfot**: a csúcsok a $15$ ló (huszár), és két ló között akkor van él, ha egy huszárlépésnyire állnak egymástól (ütik egymást). Ez egy $15$ csúcsú **egyszerű** gráf.

### (a) Mindegyik pontosan $3$ másikat üt: NEM helyezhető el

Ha minden ló pontosan $3$ másikat ütne, akkor $G$ minden csúcsának foka $3$ volna ($3$-reguláris gráf $15$ csúcson).
A csúcsok fokszámának összege ebben az esetben:
$$\sum_{v \in V} \deg(v) = 15 \cdot 3 = 45,$$
ami **páratlan**, ellentmondásban a kézfogási lemmával ($\sum \deg(v) = 2|E|$ mindig páros)! Tehát **nem** helyezhető el így $15$ ló.

### (b) Mindegyik pontosan $2$ másikat üt: NEM helyezhető el

Ha minden ló pontosan $2$ másikat ütne, akkor $G$ minden csúcsának foka $2$ volna ($2$-reguláris egyszerű gráf $15$ csúcson).
1. **A $2$-reguláris gráfok szerkezete:** Egy véges, egyszerű, $2$-reguláris gráf minden összefüggő komponense egy **egyszerű kör** ($C_{m_1}, C_{m_2}, \dots, C_{m_r}$)! (Valóban: induljunk el bármely csúcsból és kövessük az éleket — mivel minden fok $2$, nem akadunk el, és amint először visszatérünk egy már érintett csúcsba, az csak a kiinduló csúcs lehet, bezárva egy kört.)
2. **A huszárgráf párossága:** Színezzük a $100 \times 100$-as táblát sakktáblaszerűen feketére és fehérre! Mivel a lóugrás koordináta-összege $(\pm 1 \pm 2)$ mindig páratlan, a ló minden lépése egy fekete és egy fehér mező között fut — vagyis a $G$ gráf **páros gráf**!
3. **Körök hossza páros gráfban:** Egy páros gráfban bármely kör csúcsainak színe felváltva fekete–fehér–fekete–..., ezért **minden kör hossza (csúcsszáma) páros**!
4. **Ellentmondás a csúcsszámmal:** Mivel $G$ diszjunkt páros körök uniója ($m_1, \dots, m_r$ mind párosak), az összes csúcs száma:
   $$15 = m_1 + m_2 + \dots + m_r$$
   csupa páros szám összege, ami páros kellene legyen — csakhogy $15$ **páratlan**! Ellentmondás!

Tehát sem $3$-as, sem $2$-es ütésszámmal **nem** helyezhető el $15$ ló a sakktáblán. $\blacksquare$

::: elmelet
**Elméleti háttér — a páros gráfok jellemzési tétele (Kőnig-tétel előzménye).**
Egy gráf akkor és csak akkor páros ($2$-színezhető), ha **nem tartalmaz páratlan hosszúságú kört**.
- ($\Rightarrow$): Ha $G$ $2$-színezhető, bármely körön haladva a két szín váltakozik, így a kezdőszínbe való visszatéréshez páros sok lépés kell.
- ($\Leftarrow$): Ha nincs páratlan kör, komponensenként rögzítünk egy $r$ gyökércsúcsot, és az $r$-től mért legrövidebb távolság paritása szerint színezzük a csúcsokat: ha két azonos színű (azonos távolság-paritású) csúcs között lenne él, akkor az $r$-ből hozzájuk vezető két legrövidebb út az éllel együtt páratlan zárt sétát, így páratlan kört tartalmazna!
Ezért egy páros gráf $2$-reguláris részgráfjaiban (diszjunkt köreiben) az össz-csúcsszám mindig páros.
:::

---

## 73. feladat (házi feladat)

Legyen $k \ge 2$. Az $n$ csúcsú $G$ egyszerű gráfnak legalább $(k - 1)n$ éle van. Bizonyítsd be, hogy ekkor van $G$-ben legalább $k + 1$ hosszú kör.

**Megoldás.**

*(Megjegyzés: Mivel $G$ egyszerű, $k \ge 2$-re $e \le \binom{n}{2}$ és $e \ge (k-1)n \implies \frac{n(n-1)}{2} \ge (k-1)n \implies n \ge 2k - 1 \ge 3$ automatikusan teljesül!)*

A 64. b) feladatban már bebizonyítottuk: ha egy véges egyszerű gráfban *minden* csúcs foka legalább $k$ ($\delta \ge k$), akkor van benne legalább $k + 1$ hosszú kör. Itt azonban nem minden csúcs foka nagy, csak az *átlagos fok* nagy ($\frac{2e}{n} \ge 2k - 2$)! A trükk az, hogy **megtisztítjuk** a gráfot a kis fokú csúcsoktól!

**1. lépés: A kis fokú csúcsok ismételt elhagyása („lefejtés”).**
Alkalmazzuk a következő eljárást:
- Induljunk a $G_0 = G$ gráfból.
- Amíg az aktuális $G_i$ gráfban **van olyan csúcs, amelynek foka az aktuális $G_i$ gráfban legfeljebb $k - 1$** ($\deg_{G_i}(v) \le k - 1$), töröljük ezt a $v$ csúcsot és az összes rá illeszkedő élt, és nevezzük a kapott gráfot $G_{i+1}$-nek!

**2. lépés: Nem fogyhat el a gráf ($H$ nem üres)!**
Tegyük fel indirekt, hogy az eljárás az összes csúcsot elhagyja (tehát $n$ lépés után az üres gráfhoz jutunk)!
Számoljuk össze, legfeljebb hány élet törölhettünk az $n$ lépés során:
- Az első $n - 1$ lépés mindegyikében legfeljebb $k - 1$ élt töröltünk.
- Az utolsó ($n$-edik) lépésben az egyetlen megmaradt csúcsnak már $0$ éle van (hiszen egyszerű gráf!), tehát ekkor $0$ élt törlünk!
*(Sőt: valójában már az utolsó $k$ csúcs törlésekor legfeljebb $(k-1)+(k-2)+\dots+0 = \binom{k}{2}$ él törölhető, de nekünk elég az utolsó $0$ is!)*
Így az összes törölt él száma legfeljebb:
$$(n - 1)(k - 1) + 0 = (k - 1)n - (k - 1) < (k - 1)n \le |E(G)|$$
(hiszen $k \ge 2 \implies k - 1 \ge 1$)!
Ez ellentmondás: nem tudtuk eltüntetni az összes élt, tehát **az eljárásnak meg kell állnia egy nem üres $H$ részgráfnál**!

**3. lépés: A 64. b) feladat alkalmazása $H$-ra.**
Mivel az eljárás leállt $H$-nál, $H$-ban már nincs legfeljebb $(k - 1)$-edfokú csúcs — azaz a $H$ egyszerű, véges (és nem üres) gráfban **minden csúcs foka legalább $k$**!
A **64. b)** feladat szerint ekkor $H$-ban — és így a $G$ gráfban is — létezik legalább $k + 1$ csúcsú (vagyis legalább $k + 1$ hosszú) egyszerű kör! $\blacksquare$

::: elmelet
**Elméleti háttér — degeneráltság (magas minimális fokú mag / $k$-core).**
Egy gráf **$k$-magja ($k$-core)** az a maximális feszített részgráf, amelyben minden csúcs foka legalább $k$; pontosan ezt kapjuk meg a $< k$ fokú csúcsok ismételt lefejtésével! A bizonyítás pontosan azt mutatja, hogy ha egy $n$ csúcsú egyszerű gráfban nincs $k$-mag (vagyis $(k-1)$-degenerált a gráf), akkor éleinek száma legfeljebb $(k - 1)n - \binom{k}{2} < (k - 1)n$. Ez a lefejtési módszer az egyik leggyakoribb technika az extremális gráfelméletben!
:::

---

## 74. feladat (házi feladat)

Egy összefüggő gráfban minden fokszám páros. Bizonyítsd be, hogy ha kitöröljük egy élét, továbbra is összefüggő marad.

**Megoldás.**

*(Vagyis egy összefüggő, csupa páros fokú gráfban nincs híd / elvágó él.)*

Legyen $G = (V, E)$ összefüggő gráf, amelyben minden csúcs foka páros, és töröljünk ki belőle egy tetszőleges $e = \{u, v\}$ élt!
- Ha $e$ **hurokél** ($u = v$), akkor törlése nyilván nem szüntet meg semmilyen két különböző csúcs közötti utat, így $G - e$ összefüggő marad.
- Legyen most $u \neq v$. Tegyük fel indirekt, hogy $G - e$ **nem összefüggő**!

**1. bizonyítás (komponensenkénti paritással — a kézfogási lemma alkalmazása):**
Mivel $G$ összefüggő volt, és csak egyetlen $e = uv$ élt töröltünk, a $G - e$ gráfnak pontosan két összefüggő komponense keletkezik: az egyikben $u$ van (jelölje $C_u$), a másikban $v$ van (jelölje $C_v$, ahol $C_u \cap C_v = \emptyset$).
Vizsgáljuk meg a csúcsok fokszámát a $C_u$ komponensben (mint önálló véges gráfban):
- Az $u$ csúcsról pontosan egyetlen élt (az $e$ élt) töröltük, így $C_u$-ban a foka:
  $$\deg_{C_u}(u) = \deg_G(u) - 1,$$
  ami **páratlan** (mivel $\deg_G(u)$ páros volt).
- A $C_u$ komponens összes többi $w \neq u$ csúcsáról egyetlen él sem törlődött, így fokszámuk változatlanul **páros**: $\deg_{C_u}(w) = \deg_G(w)$.

Következésképpen a $C_u$ gráfban **pontosan egyetlen ($1$ db)** páratlan fokú csúcs található (maga $u$). Ez azonban ellentmond a kézfogási lemma paritáskövetkezményének (62. b) feladat), amely szerint *minden* véges gráfban **páros sok** páratlan fokú csúcsnak kell lennie!
Tehát $G - e$ szükségképpen **összefüggő**. $\blacksquare$

**2. bizonyítás (Euler-vonal segítségével):**
Mivel $G$ összefüggő és minden csúcsának foka páros, Euler tétele szerint van benne zárt Euler-vonal (amely a gráf minden élét pontosan egyszer járja be, és így érint minden csúcsot, hiszen összefüggő). Ha ebből a zárt vonalból elhagyjuk az $e = uv$ élt, a visszamaradó szakasz egy nyílt Euler-vonal $u$ és $v$ között $G - e$-ben, amely továbbra is tartalmazza a gráf összes csúcsát — tehát $G - e$ összefüggő! $\blacksquare$

::: elmelet
**Elméleti háttér — miért nincs híd Euler-gráfban?**
Általánosan, ha egy él elvág egy gráfot két ($A$ és $B$) oldalra úgy, hogy az az egyetlen $A$ és $B$ közötti él, akkor az $A$ részgráf fokszámösszegében $e$ egyszeres ($1$) hozzájárulást ad, míg a többi $A$-beli él kétszerest ($2$):
$$\sum_{w \in A} \deg_G(w) = 2|E(G[A])| + 1 \equiv 1 \pmod 2!$$
Tehát egy vágóél (híd) két oldalán fekvő csúcshalmazokban az eredeti fokszámok összege **mindig páratlan**, így mindkét oldalon kell lennie páratlan fokú csúcsnak! Ha minden csúcs foka páros, akkor egyetlen él törlésével sosem szakadhat szét a gráf — általánosabban, minden vágáson páros sok élnek kell átmennie.
:::

# Kombinatorika 1 – 5. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Fák és erdők élszáma:** Egy $n$ csúcsú fa ($n \ge 1$) éleinek száma $n - 1$. Általánosabban, egy $n$ csúcsú, $k$ összefüggő komponensű körmentes gráf (erdő) éleinek száma $n - k$.
- **Prüfer-kód és Cayley-tétel:**
  - *Kódolás:* Egy $n \ge 2$ csúcsú, $\{1, 2, \dots, n\}$-nel számozott fából $(n - 2)$-szer egymás után letépjük az aktuális **legkisebb sorszámú levelet**, és felírjuk az egyetlen **szomszédját**. Az így kapott $n - 2$ hosszú sorozat a fa Prüfer-kódja.
  - *Tulajdonság:* Az $i \in \{1, \dots, n\}$ csúcs pontosan $\deg(i) - 1$-szer szerepel a kódban. Speciálisan a levelek pontosan azok a csúcsok, amelyek **nem** szerepelnek a kódban.
  - *Dekódolás:* Minden lépésben a még fel nem használt csúcsok közül a legkisebb olyan csúcsot, amely a kód **hátralévő** részében nem szerepel, összekötjük a hátralévő kód első elemével (majd az elemet elhagyjuk). A végén megmaradó két csúcsot összekötjük (ezek egyike mindig $n$).
  - *Cayley-tétel:* A Prüfer-kód bijekció az $\{1, \dots, n\}$ csúcshalmazú számozott fák és az $[n]^{n-2}$ sorozatok között, így a számozott fák száma $n^{n-2}$. (Adott $d_1, \dots, d_n \ge 1$, $\sum d_i = 2n - 2$ fokszámsorozattal $\frac{(n-2)!}{(d_1-1)!\cdots(d_n-1)!}$ számozott fa van.)
- **Minimális súlyú feszítőfa és Kruskal-algoritmus:**
  - *Feszítőfa:* Egy összefüggő $G$ gráf olyan feszítő részgráfja, amely fa.
  - *Kruskal-algoritmus:* Az éleket súly szerint növekvő sorrendbe állítjuk, és sorban bevesszük mindazokat, amelyek a már beválasztottakkal nem zárnak be kört. Az eredmény mindig minimális összsúlyú feszítőfa, és **minden** minimális feszítőfa előállítható így az azonos súlyú élek alkalmas sorrendjével.
  - *Erős ekvivalencia:* Két minimális feszítőfában minden $w$ súlyú él ugyanannyiszor fordul elő.
- **Színezés és szélsőérték-elv:** Helyi optimalitással (a „rossz” élek számának maximalizálásával/minimalizálásával) gyakran igazolhatók globális fok- és élfeltételek.

---

## 75. feladat

Adott egy véges egyszerű gráf. Mutasd meg, hogy a csúcsai két színnel színezhetőek úgy, hogy az élek legalább fele különböző színű csúcsokat kössön össze.

**Megoldás.**

*(Megjegyzés: Ha $|E| = 0$, az állítás triviálisan teljesül. Legyen a két szín piros és kék.)*

Nevezzünk egy élt **jónak**, ha a két végpontja különböző színű, és **rossznak**, ha a két végpontja azonos színű. Minden színezésben $J + R = |E|$, ahol $J$ a jó élek, $R$ a rossz élek száma; azt kell belátnunk, hogy van olyan színezés, amelyre $J \ge \frac{|E|}{2}$ (azaz $J \ge R$).

**1. bizonyítás (szélsőérték-elvvel — maximális jó élszámú színezés):**
1. **Szélsőérték létezése:** Mivel a gráf véges ($n$ csúcs), a csúcsok $2$-színezéseinek száma véges ($2^n$). Ezért létezik köztük egy olyan $c$ színezés, amelyben a jó élek $J$ száma **maximális**. Megmutatjuk, hogy ez a $c$ színezés teljesíti a feltételt.
2. **Helyi optimalitási feltétel:** Tekintsünk egy tetszőleges $v \in V$ csúcsot! Jelölje $j(v)$ a $v$-re illeszkedő jó élek, $r(v)$ pedig a $v$-re illeszkedő rossz élek számát ($j(v) + r(v) = \deg(v)$).
   Állítjuk, hogy minden csúcsra
   $$j(v) \ge r(v).$$
   *Indoklás:* Ha volna olyan $v$ csúcs, amelyre $r(v) > j(v)$, akkor változtassuk meg egyedül $v$ színét az ellenkezőjére (ha piros volt, legyen kék, és fordítva)! Ezzel a változtatással:
   - a $v$-re illeszkedő eddigi rossz élek (amelyek végpontjai azonosak voltak) most jó élekké válnak ($r(v)$ db új jó él),
   - a $v$-re illeszkedő eddigi jó élek most rosszakká válnak ($j(v)$ db elvesztett jó él),
   - a $v$-re nem illeszkedő élek állapota változatlan marad.
   Így a jó élek új száma $J' = J + r(v) - j(v) > J$ lenne — ami ellentmond annak, hogy $c$-ben a jó élek száma maximális volt! Tehát valóban $j(v) \ge r(v)$ minden $v \in V$-re.
3. **Globális összegzés a kézfogási lemmával:**
   Összegezzük a $j(v) \ge r(v)$ egyenlőtlenséget a gráf összes csúcsára!
   Mivel minden jó élnek pontosan $2$ végpontja van (és a gráf egyszerű, nincs hurokél), minden jó él pontosan $2$-szer számít bele a $\sum_{v \in V} j(v)$ összegbe — és ugyanígy minden rossz él $2$-szer a $\sum_{v \in V} r(v)$ összegbe:
   $$2J = \sum_{v \in V} j(v) \ge \sum_{v \in V} r(v) = 2R \implies J \ge R.$$
   Mivel $J + R = |E|$, ebből $2J \ge J + R = |E|$, vagyis **$J \ge \frac{|E|}{2}$**. $\blacksquare$

**2. bizonyítás (valószínűségi módszerrel — rövid alternatíva):**
Színezzük ki minden egyes csúcsot egymástól függetlenül $\frac{1}{2}$-$\frac{1}{2}$ valószínűséggel pirosra vagy kékre! Minden egyes $e = uv$ él pontosan $\frac{1}{2}$ valószínűséggel kap különböző színű végpontokat (a $(P, K)$ és $(K, P)$ párok a $4$ egyforma valószínűségű kimenetel közül). A linearitás miatt a jó élek számának várható értéke pontosan $\frac{|E|}{2}$, így biztosan létezik legalább egy olyan színezés, amelyben a jó élek száma legalább $\frac{|E|}{2}$. $\blacksquare$

::: elmelet
**Elméleti háttér — a Max-Cut lokális keresési algoritmusa.**
A fenti szélsőérték-bizonyítás egyben egy hatékony **mohó algoritmust** is ad egy nagy páros részgráf (Max-Cut) megtalálására: induljunk tetszőleges $2$-színezésből, és amíg van olyan csúcs, amelynél több a rossz él, mint a jó, színezzük át azt a csúcsot! Mivel minden lépés szigorúan növeli (legalább $1$-gyel) az egész értékű $J$-t, és $J \le |E|$, az algoritmus legfeljebb $|E|$ lépés után megáll — a végeredmény pedig garantáltan eléri az élek legalább felét.
*(Érdemes megjegyezni, hogy még ennél több, $J \ge \frac{|E|}{2} + \frac{n - 1}{4}$ is mindig igaz összefüggő gráfban, az Edwards–Erdős-korlát!)*
:::

---

## 76. feladat

a) Hány éle van annak a 100 csúcsú gráfnak, melynek 5 komponense van, melyek mindegyike fa? Általában hány éle van egy $n$ csúcsú, $k$ komponensű körmentes gráfnak?

b) Mutass két olyan számozott fát, melyek nem azonosak, de izomorfak!

c) Egy fa Prüfer-kódja csupa különböző számot tartalmaz. Hogy néz ki a fa?

**Megoldás.**

### (a) Erdők élszáma: $95$, általánosan $n - k$

Legyen a gráf $n$ csúcsú, körmentes, $k$ összefüggő komponenssel!
Mivel a gráf körmentes, minden összefüggő komponense maga is körmentes és összefüggő, azaz **fa**.
Jelölje az egyes komponensek csúcsszámait $n_1, n_2, \dots, n_k$ (ahol $\sum_{i=1}^k n_i = n$).
Minden $n_i$ csúcsú fának $n_i - 1$ éle van, ezért a teljes gráf éleinek száma:
$$|E| = \sum_{i=1}^k (n_i - 1) = (n_1 + n_2 + \dots + n_k) - k = \mathbf{n - k}.$$
A konkrét esetben $n = 100$ és $k = 5$, így a gráfnak $100 - 5 = \mathbf{95}$ éle van.

### (b) Két különböző, de izomorf számozott fa

Két számozott fa **azonos**, ha csúcshalmazuk megegyezik és pontosan ugyanazok a csúcspárok vannak összekötve bennük (ugyanaz az élhalmazuk). Két fa **izomorf**, ha a csúcsok átszámozásával (egy éltartó bijekcióval) egymásba vihetők.

Válasszuk a $\{1, 2, 3\}$ csúcshalmazon az alábbi két $3$-csúcsú utat ($P_3$):
- **$T_1$:** $1 - 2 - 3$, azaz $E(T_1) = \big\{\{1, 2\},\ \{2, 3\}\big\}$.
- **$T_2$:** $2 - 1 - 3$, azaz $E(T_2) = \big\{\{1, 2\},\ \{1, 3\}\big\}$.

Ellenőrzés:
- **Nem azonosak**, mert $\{2, 3\} \in E(T_1)$, de $\{2, 3\} \notin E(T_2)$ (más a $2$-es csúcs foka is: $T_1$-ben $\deg(2) = 2$, míg $T_2$-ben $\deg(2) = 1$).
- **Izomorfak**, mert a $\varphi(1) = 2$, $\varphi(2) = 1$, $\varphi(3) = 3$ átszámozás éltartó bijekció $T_1$ és $T_2$ között (mindkettő egyetlen $3$ csúcsú út).

*(Megjegyzés: Az összes $3$ csúcsú számozott fa száma a Cayley-tétel szerint $3^{3-2} = 3$, és mind a három $P_3$-mal izomorf, csak más csúcs van középen!)*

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

### (c) Csupa különböző elemű Prüfer-kódhoz tartozó fa: egy út ($P_n$)

Legyen a fa csúcsszáma $n \ge 2$ (ha $n = 2$, a kód üres, ami vákuumosan csupa különböző elemű, és a fa $K_2 = P_2$).
A Prüfer-kód hossza $n - 2$, és alapvető tulajdonsága, hogy minden $i \in \{1, \dots, n\}$ csúcs pontosan $\deg(i) - 1$-szer szerepel a kódban.
Ha a kód mind a $n - 2$ eleme **páronként különböző**:
1. A kódban pontosan $n - 2$ különböző csúcs szerepel, és mindegyik **pontosan $1$-szer** — tehát e $n - 2$ csúcs mindegyikének foka $1 + 1 = \mathbf{2}$.
2. A maradék $n - (n - 2) = 2$ csúcs **egyszer sem** szerepel a kódban — tehát e $2$ csúcs foka $0 + 1 = \mathbf{1}$ (levelek).

Milyen az az $n$ csúcsú fa, amelynek két $1$-edfokú csúcsa és $n - 2$ darab $2$-odfokú csúcsa van?
Induljunk el az egyik levélből, és menjünk tovább a $2$-odfokú csúcsokon keresztül, amíg a másik levélbe nem érünk! Mivel minden belső csúcs foka $2$ és a fa összefüggő (és körmentes), ez az eljárás az összes csúcsot bejárja — tehát **a fa pontosan egy $n$ csúcsú út ($P_n$)**!
*(Vigyázat: a Prüfer-kódban szereplő számok sorrendje általában **nem** egyezik meg az úton való sorrenddel! Például a $(2, 1)$ kód az $1, 2, 3, 4$ csúcsokon dekódolva a $3 - 2 - 1 - 4$ utat adja, de a $(1, 2)$ kód a $3 - 1 - 2 - 4$ utat!)*

::: elmelet
**Elméleti háttér — az „azonos” és „izomorf” különbsége, és az utak leszámlálása.**
- A **b)** pont tanulsága, hogy a **Cayley-tétel ($n^{n-2}$)** a *címkézett* (számozott) fákat számolja meg, ahol két fát akkor tekintünk különbözőnek, ha az élhalmazuk eltér. Izomorfia erejéig például $n = 3$-ra csak $1$ fa van ($P_3$), $n = 4$-re $2$ fa ($P_4$ és $K_{1,3}$), míg számozott fából $3^1 = 3$, illetve $4^2 = 16$ van.
- A **c)** pontból azonnal leolvasható, hogy hány számozott **út** van $n$ csúcson ($n \ge 2$): annyi, ahány csupa különböző elemű $n - 2$ hosszú sorozat képezhető az $\{1, \dots, n\}$ halmazból, vagyis $n(n - 1)\cdots 3 = \frac{n!}{2}$! (Összhangban a 79. b) feladattal!)
:::

---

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

A Prüfer-kód előállítása lépésenként: amíg több mint $2$ csúcs van, minden lépésben megkeressük az aktuális fa **legkisebb sorszámú levelét** (elsőfokú csúcsát), letépjük a hozzá tartozó éllel együtt, és feljegyezzük a **szomszédját** (azt a csúcsot, amelyhez csatlakozott).

### 1. Bal oldali fa ($n = 8$ csúcs $\implies 6$ hosszú kód)

Olvassuk le az éleket: $\{1, 4\}, \{1, 8\}, \{1, 5\}, \{1, 7\}, \{5, 6\}, \{5, 2\}, \{2, 3\}$.
Kezdeti levelek: $\{3, 4, 6, 7, 8\}$.
1. A legkisebb levél a $3$, szomszédja **$2$**. ($3$-at letépjük; a $2$-es fokszáma $2$-ről $1$-re csökken, így új levél lesz! Levelek: $\{2, 4, 6, 7, 8\}$.)
2. A legkisebb levél a $2$, szomszédja **$5$**. ($2$-t letépjük; az $5$ fokszáma $3$-ról $2$-re csökken. Levelek: $\{4, 6, 7, 8\}$.)
3. A legkisebb levél a $4$, szomszédja **$1$**. ($4$-et letépjük; $1$ foka $4$-ről $3$-ra csökken. Levelek: $\{6, 7, 8\}$.)
4. A legkisebb levél a $6$, szomszédja **$5$**. ($6$-ot letépjük; most $5$ foka $2$-ről $1$-re csökken, tehát az $5$ új levél! Levelek: $\{5, 7, 8\}$.)
5. A legkisebb levél az $5$, szomszédja **$1$**. ($5$-öt letépjük; $1$ foka $3$-ról $2$-re csökken. Levelek: $\{7, 8\}$.)
6. A legkisebb levél a $7$, szomszédja **$1$**. ($7$-et letépjük; megmarad az $\{1, 8\}$ él, megállunk!)

| Lépés | Aktuális levelek | Legkisebb levél | Feljegyzett szomszéd |
|:-:|:--|:-:|:-:|
| 1 | $\{3, 4, 6, 7, 8\}$ | $3$ | **$2$** |
| 2 | $\{2, 4, 6, 7, 8\}$ | $2$ | **$5$** |
| 3 | $\{4, 6, 7, 8\}$ | $4$ | **$1$** |
| 4 | $\{6, 7, 8\}$ | $6$ | **$5$** |
| 5 | $\{5, 7, 8\}$ | $5$ | **$1$** |
| 6 | $\{7, 8\}$ | $7$ | **$1$** |
| (marad) | $\{1, 8\}$ | — | — |

**A bal oldali fa Prüfer-kódja: $(2, 5, 1, 5, 1, 1)$.**
*Ellenőrzés a fokszámokkal:* $\deg(1) = 4$ ($3$-szor szerepel), $\deg(5) = 3$ ($2$-szer szerepel), $\deg(2) = 2$ ($1$-szer szerepel); a többi $5$ csúcs levél ($\deg = 1$, $0$-szor szerepel). ✓

---

### 2. Jobb oldali fa ($n = 11$ csúcs $\implies 9$ hosszú kód)

Olvassuk le az éleket: $\{4, 6\}, \{4, 5\}, \{4, 3\}, \{3, 7\}, \{3, 2\}, \{2, 8\}, \{2, 1\}, \{2, 9\}, \{9, 11\}, \{2, 10\}$.
Kezdeti levelek: $\{1, 5, 6, 7, 8, 10, 11\}$.

| Lépés | Aktuális levelek | Legkisebb levél | Feljegyzett szomszéd | Megjegyzés |
|:-:|:--|:-:|:-:|:--|
| 1 | $\{1, 5, 6, 7, 8, 10, 11\}$ | $1$ | **$2$** | $\deg(2): 5 \to 4$ |
| 2 | $\{5, 6, 7, 8, 10, 11\}$ | $5$ | **$4$** | $\deg(4): 3 \to 2$ |
| 3 | $\{6, 7, 8, 10, 11\}$ | $6$ | **$4$** | $\deg(4): 2 \to 1 \implies 4$ új levél! |
| 4 | $\{4, 7, 8, 10, 11\}$ | $4$ | **$3$** | $\deg(3): 3 \to 2$ |
| 5 | $\{7, 8, 10, 11\}$ | $7$ | **$3$** | $\deg(3): 2 \to 1 \implies 3$ új levél! |
| 6 | $\{3, 8, 10, 11\}$ | $3$ | **$2$** | $\deg(2): 4 \to 3$ |
| 7 | $\{8, 10, 11\}$ | $8$ | **$2$** | $\deg(2): 3 \to 2$ |
| 8 | $\{10, 11\}$ | $10$ | **$2$** | $\deg(2): 2 \to 1 \implies 2$ új levél! |
| 9 | $\{2, 11\}$ | $2$ | **$9$** | $\deg(9): 2 \to 1$; marad $\{9, 11\}$ |

**A jobb oldali fa Prüfer-kódja: $(2, 4, 4, 3, 3, 2, 2, 2, 9)$.**
*Ellenőrzés a fokszámokkal:* $\deg(2) = 5$ ($4$-szer), $\deg(3) = 3$ ($2$-szer), $\deg(4) = 3$ ($2$-szer), $\deg(9) = 2$ ($1$-szer); összesen $4 + 2 + 2 + 1 = 9$ elem, a $7$ eredeti levél ($1, 5, 6, 7, 8, 10, 11$) nem szerepel. ✓

::: elmelet
**Elméleti háttér — miért marad meg mindig a legnagyobb csúcs ($n$) a végére?**
Minden lépésben a fában legalább $2$ levél van (61. a) feladat), és ezek közül a *legkisebb* sorszámút tépjük le. Mivel a legnagyobb csúcs ($n$) szigorúan nagyobb bármely másik csúcsnál, ha az $n$ levél is éppen, a másik levél sorszáma biztosan kisebb nála! Így az $n$ csúcs **sosem** tépődik le az első $n - 2$ lépés során, mindig ott lesz az utolsó megmaradó él egyik végén (ahol a bal oldalon $8$, a jobb oldalon $11$ maradt a végére!).
:::

---

## 78. feladat

Rajzoljuk le azt a fát, melynek Prüfer-kódja **a)** $1, 2, 3, 4, 5, 4, 3$; **b)** $2, 5, 10, 1, 9, 3, 8$.

**Megoldás.**

### (a) $(1, 2, 3, 4, 5, 4, 3)$ dekódolása

A kód hossza $L = 7$, ezért a csúcsok száma $n = L + 2 = 9$, a csúcshalmaz $\{1, 2, \dots, 9\}$.
*A dekódolás algoritmusa:* Vezessük az aktuálisan még fel nem használt (még le nem tépett) csúcsok $R$ halmazát (kezdetben $R = \{1, 2, \dots, 9\}$). Minden lépésben:
1. Megkeressük az $R$-ből a **legkisebb** olyan $u$ csúcsot, amely a kód **hátralévő** részében nem fordul elő (ő volt a letépett legkisebb levél!).
2. Behúzzuk az $\{u, x\}$ élt, ahol $x$ a hátralévő kód legelső eleme.
3. Eltávolítjuk $u$-t az $R$ halmazból, és $x$-et a kód elejéről.
4. A végén $R$-ben pontosan $2$ csúcs marad — ezeket összekötjük az utolsó éllel!

| Lépés | Hátralévő kód | Még szabad csúcsok ($R$) | Kódmentesek $R$-ben | Legkisebb ($u$) | Él $\{u, x\}$ |
|:-:|:--|:--|:--|:-:|:-:|
| 1 | $1, 2, 3, 4, 5, 4, 3$ | $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ | $\{6, 7, 8, 9\}$ | $6$ | **$\{6, 1\}$** |
| 2 | $2, 3, 4, 5, 4, 3$ | $\{1, 2, 3, 4, 5, 7, 8, 9\}$ | $\{1, 7, 8, 9\}$ | $1$ | **$\{1, 2\}$** |
| 3 | $3, 4, 5, 4, 3$ | $\{2, 3, 4, 5, 7, 8, 9\}$ | $\{2, 7, 8, 9\}$ | $2$ | **$\{2, 3\}$** |
| 4 | $4, 5, 4, 3$ | $\{3, 4, 5, 7, 8, 9\}$ | $\{7, 8, 9\}$ | $7$ | **$\{7, 4\}$** |
| 5 | $5, 4, 3$ | $\{3, 4, 5, 8, 9\}$ | $\{8, 9\}$ | $8$ | **$\{8, 5\}$** |
| 6 | $4, 3$ | $\{3, 4, 5, 9\}$ | $\{5, 9\}$ | $5$ | **$\{5, 4\}$** |
| 7 | $3$ | $\{3, 4, 9\}$ | $\{4, 9\}$ | $4$ | **$\{4, 3\}$** |
| Vége | (üres) | $\{3, 9\}$ | — | — | **$\{3, 9\}$** |

**A fa élei:** $\{6, 1\}, \{1, 2\}, \{2, 3\}, \{7, 4\}, \{8, 5\}, \{5, 4\}, \{4, 3\}, \{3, 9\}$.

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

*Ellenőrzés:* A kapott fa fokszámai: $\deg(3) = 3$ ($2$-szer a kódban), $\deg(4) = 3$ ($2$-szer), $\deg(1) = \deg(2) = \deg(5) = 2$ ($1$-$1$-szer), a többi ($6, 7, 8, 9$) mind levél ($0$-szor). Ha visszakódoljuk, pontosan az $(1, 2, 3, 4, 5, 4, 3)$ sorozatot kapjuk! ✓

### (b) $(2, 5, 10, 1, 9, 3, 8)$: ILYEN FA NINCS!

A megadott sorozat $L = 7$ elemből áll.
- Egy $n$ csúcsú fa Prüfer-kódjának hossza mindig $n - 2$, tehát egy $7$ hosszú Prüfer-kód kizárólag egy **$n = 7 + 2 = 9$** csúcsú (azaz az $\{1, 2, \dots, 9\}$ csúcshalmazon lévő) fa kódja lehetne!
- A sorozat 3. eleme azonban a **$10$**, amely nem eleme az $\{1, 2, \dots, 9\}$ halmaznak! (Egy $10$ csúcsú fa Prüfer-kódja $10 - 2 = 8$ hosszú volna.)
Tehát a megadott sorozat **nem** érvényes Prüfer-kód, nem tartozik hozzá fa.

::: elmelet
**Elméleti háttér — miért ad a dekódolás mindig fát és miért inverze a kódolásnak?**
Egy $L = n - 2$ hosszú, $\{1, \dots, n\}$-beli sorozat dekódolásakor minden lépésben $1$ elem van a kód elején, és a maradék kód hossza legfeljebb $|R| - 3$ (hiszen kezdetben $|R| = n$, a maradék kód hossza $n - 2 - t$, míg $|R| = n - t$ — mindig marad legalább $2$ olyan csúcs $R$-ben, amely nincs a maradék kódban!). Tehát a dekódolás sosem akad el, minden lépésben egy új levelet köt egy még $R$-ben lévő (a maradék kódban biztosan szereplő!) csúcshoz, így $n - 1$ éllel körmentes, összefüggő fát épít, amelynek a fokszámai pontosan $1 + (\text{előfordulások száma})$. Ebből következik, hogy a kódolás és dekódolás egymás inverzei, vagyis a leképezés **bijekció** az $n$ csúcsú számozott fák és az $[n]^{n-2}$ halmaz között.
:::

---

## 79. feladat

Hány olyan fa van $n$ számozott csúcson, **a)** ami nem egy csillag; **b)** amelynek minden csúcsa legfeljebb másodfokú; **c)** amelyben az 1 indexű csúcs elsőfokú?

**Megoldás.**

A Cayley-tétel értelmében az $\{1, 2, \dots, n\}$ számozott csúcshalmazon lévő összes fa száma $n^{n-2}$ ($n \ge 2$; $n = 1$-re $1$ fa van).

### (a) Nem csillag fák száma: $n^{n-2} - n$ ($n \ge 3$), illetve $0$ ($n = 1, 2$)

Alkalmazzuk a **komplementer módszert**: számoljuk meg a **csillagokat**!
- Ha $n = 1$ ($K_1$) vagy $n = 2$ ($K_2$): az egyetlen létező fa egyben csillag is ($K_{1,0}$ ill. $K_{1,1}$), így nem csillag fából **$0$** van. *(Vigyázat: $n = 2$-re $2^0 - 2 = -1$ hamis lenne, mert a $K_2$-nek mindkét csúcsa tekinthető középpontnak!)*
- Ha $n \ge 3$: egy $n$ csúcsú csillag ($K_{1, n-1}$) egy olyan fa, amelyben egyetlen kitüntetett középponti csúcs foka $n - 1 \ge 2$, a többi $n - 1$ csúcs pedig levél ($\deg = 1$).
  Mivel a középpont egyértelmű (az egyetlen $>1$ fokú csúcs), egy csillagot pontosan a középpont megválasztása határoz meg (vagy Prüfer-kóddal: a csillagok pontosan a $(c, c, \dots, c)$ konstans kódok, ahol $c \in \{1, \dots, n\}$!). Így $n \ge 3$-re pontosan **$n$** darab csillag van.
  Ezt kivonva az összes fából:
  $$\mathbf{n^{n-2} - n} \qquad (n \ge 3).$$
  *(Ellenőrzés: $n = 3$-ra $3^1 - 3 = 0$ — valóban minden $3$ csúcsú fa $P_3 \cong K_{1,2}$ csillag! $n = 4$-re $4^2 - 4 = 16 - 4 = 12$, pontosan a $12$ út! ✓)*

### (b) Minden csúcs legfeljebb másodfokú: $\dfrac{n!}{2}$ ($n \ge 2$), illetve $1$ ($n = 1$)

*(Ha $n = 1$, az egyetlen $0$-fokú csúcs megfelel: válasz $1$. Legyen $n \ge 2$!)*

Milyen fa az, amelyben minden csúcs foka legfeljebb $2$?
A fokszámok összege $2n - 2$. Ha $n \ge 2$, a fának van legalább $2$ elsőfokú csúcsa (61. a)); mivel a többi $n - 2$ csúcs foka legfeljebb $2$, összegük pedig $(2n - 2) - 2 = 2(n - 2)$, ezért kötelezően pontosan két $1$-edfokú csúcs (a két végpont) és $n - 2$ darab $2$-odfokú csúcs van — azaz a fa **egy út ($P_n$)**!

**1. számolás (permutációk + tehénszabály):**
Egy $n$ csúcsú számozott utat megadhatunk a csúcsok $n!$ sorrendjével: $v_1 - v_2 - \dots - v_n$.
Azonban ugyanazt a számozott utat (ugyanazt az élhalmazt!) pontosan akkor kapjuk meg két sorrendből, ha azok egymás **megfordításai** ($v_1 - v_2 - \dots - v_n$ és $v_n - \dots - v_2 - v_1$), mivel a fának csak két vége van, és $n \ge 2$-re e két irány különbözik!
Tehát a tehénszabály alapján $2$-vel osztunk:
$$\mathbf{\frac{n!}{2}} \qquad (n \ge 2).$$

**2. számolás (Prüfer-kóddal — a 76. c) feladatból):**
A 76. c) feladatban láttuk, hogy az utak pontosan a **csupa különböző elemű** Prüfer-kódokhoz tartoznak! Egy $n - 2$ hosszú, csupa különböző elemű sorozat $\{1, \dots, n\}$-ből ismétlés nélküli variációval $n(n - 1)\cdots 3 = \frac{n!}{2!}$ módon választható ki. ✓

### (c) Az $1$-es csúcs elsőfokú: $(n - 1)^{n-2}$ ($n \ge 2$), illetve $0$ ($n = 1$)

*(Ha $n = 1$, nincs elsőfokú csúcs, válasz $0$. Legyen $n \ge 2$!)*
A Prüfer-kód alapvető tulajdonsága szerint:
$$\deg(1) = 1 \iff \text{az } 1\text{-es szám } (1 - 1) = \mathbf{0\text{-szor}} \text{ szerepel a Prüfer-kódban!}$$
A Prüfer-kód $n - 2$ pozíciójának mindegyikére tehát az $1$-es kivételével bármelyik számot választhatjuk a $\{2, 3, \dots, n\}$ halmazból ($n - 1$ lehetőség pozíciónként, egymástól függetlenül).
A Prüfer-bijekció miatt az ilyen számozott fák száma pontosan:
$$\mathbf{(n - 1)^{n-2}} \qquad (n \ge 2).$$
*(Ellenőrzés kis $n$-re: $n = 2$-re $(2-1)^0 = 1$, a $K_2$-ben az $1$ levél. $n = 3$-ra $(3-1)^1 = 2$, a $3$ útból $2$-ben — $1-2-3$ és $1-3-2$ — levél az $1$, a $2-1-3$-ban nem. ✓)*

::: elmelet
**Elméleti háttér — leszámlálások a Prüfer-kóddal (és az $(n-1)^{n-2}$ közvetlen jelentése).**
A c) rész $(n - 1)^{n-2}$ képletének van egy szép közvetlen kombinatorikus magyarázata is: ha az $1$-es csúcs levél, akkor ő pontosan egy élen lóg valamelyik másik csúcson! A maradék $\{2, \dots, n\}$ csúcsokon lévő $(n - 1)$ csúcsú számozott fák száma Cayley tétele szerint $(n - 1)^{(n-1)-2} = (n - 1)^{n-3}$; és ezek mindegyikén az $1$-es csúcsot $(n - 1)$-féleképpen akaszthatjuk rá valamelyik csúcsra: $(n - 1)^{n-3} \cdot (n - 1) = (n - 1)^{n-2}$! (Figyeljük meg, hogy $n = 2$-re $1^{-1} = 1$ itt is csak $n \ge 3$-tól kényelmes, míg a Prüfer-kód azonnal adja $n = 2$-re is a $1^0 = 1$-et!)
:::

---

## 80. feladat

Legyen $G$ egy élsúlyozott teljes gráf $n$ számozott csúcson, aminek az $(1, 2)$ éle 1 súlyú, a többi pedig 2 súlyú. Hány minimális súlyú feszítőfája van $G$-nek?

**Megoldás.**

**$2n^{n-3}$ minimális súlyú feszítőfája van** ($n \ge 2$ esetén; $n = 2$-re $2 \cdot 2^{-1} = 1$).

1. **Mely feszítőfák minimálisak?**
   Minden feszítőfa pontosan $n - 1$ élből áll ($n \ge 2$).
   - Ha egy $T$ feszítőfa **tartalmazza** az $\{1, 2\}$ élt ($1$ súlyú), akkor a többi $n - 2$ éle $2$ súlyú, így összsúlya $1 + 2(n - 2) = 2n - 3$.
   - Ha egy $T$ feszítőfa **nem tartalmazza** az $\{1, 2\}$ élt, akkor mind a $n - 1$ éle $2$ súlyú, így összsúlya $2(n - 1) = 2n - 2$.
   Mivel létezik $\{1, 2\}$-t tartalmazó feszítőfa (pl. az $1$-esből mindenki másba húzott csillag), a minimális összsúly $2n - 3$, és a minimális súlyú feszítőfák **pontosan az $\{1, 2\}$ élt tartalmazó feszítőfák**!

   Tehát a feladat kérdése: *hány olyan számozott feszítőfa van $K_n$-ben, amely tartalmazza az $\{1, 2\}$ élt?*

2. **1. módszer (kettős leszámlálás szimmetriával — a legegyszerűbb):**
   Számoljuk össze kétféleképpen az összes $(T, e)$ párt, ahol $T$ egy számozott feszítőfa $K_n$-ben, és $e \in E(T)$ a $T$ fa egy éle!
   - **Fák felől:** Cayley tétele szerint $n^{n-2}$ feszítőfa van, és mindegyikben $n - 1$ él szerepel, így a párok száma:
     $$n^{n-2}(n - 1).$$
   - **Élek felől:** A $K_n$ teljes gráfban $\binom{n}{2} = \frac{n(n-1)}{2}$ él van. A csúcsok szimmetriája miatt (bármelyik két él átvihető egymásba a csúcsok átszámozásával, ami fát fába visz!) minden él pontosan ugyanannyi, mondjuk $t$ darab fában szerepel! Így a párok száma:
     $$\binom{n}{2} \cdot t = \frac{n(n - 1)}{2} \cdot t.$$
   A két kifejezést egyenlővé téve ($n \ge 2$):
   $$\frac{n(n - 1)}{2} \cdot t = n^{n-2}(n - 1) \implies t = \frac{2n^{n-2}}{n} = \mathbf{2n^{n-3}}.$$

3. **2. módszer (élösszehúzással és Prüfer-kóddal):**
   Húzzuk össze egy $T$ ($\{1, 2\}$-t tartalmazó) fa $\{1, 2\}$ élét egyetlen $v^*$ csúccsá!
   Ezzel $T$-ből egy $(n - 1)$ csúcsú (a $\{v^*, 3, 4, \dots, n\}$ csúcsokon lévő) számozott $T'$ fa keletkezik. Hány $T$ tartozik egy adott $T'$-hez? A $v^*$-ra illeszkedő $\deg_{T'}(v^*)$ darab él mindegyikéről el kell döntenünk, hogy az eredeti $T$-ben az $1$-hez vagy a $2$-höz csatlakozott — ez $2^{\deg_{T'}(v^*)}$ lehetőség!
   Ha $n = 2$, akkor $T'$ $1$-csúcsú ($\deg = 0$), és $2^0 = 1$. Ha $n \ge 3$, $T'$ Prüfer-kódja $(n - 3)$ hosszú, és $v^*$ előfordulásainak száma benne $\deg_{T'}(v^*) - 1$. Így a keresett szám:
   $$\sum_{T'} 2^{\deg_{T'}(v^*)} = 2 \sum_{T'} 2^{\deg_{T'}(v^*) - 1}.$$
   A belső összegben a $T'$ Prüfer-kódok $(n - 3)$ helyén minden pozícióhoz $2$ súlyt adunk, ha ott $v^*$ áll, és $1$ súlyt, ha a többi $n - 2$ csúcs ($3, \dots, n$) valamelyike áll ott. A disztributivitás miatt:
   $$\sum_{T'} 2^{\deg_{T'}(v^*) - 1} = (2 + \underbrace{1 + \dots + 1}_{n - 2})^{n - 3} = n^{n-3},$$
   tehát a minimális feszítőfák száma $2 \cdot n^{n-3} = \mathbf{2n^{n-3}}$.

   *(Ellenőrzés kis $n$-re: $n = 2 \to 2 \cdot 2^{-1} = 1$; $n = 3 \to 2 \cdot 3^0 = 2$ (valóban $1-2-3$ és $2-1-3$); $n = 4 \to 2 \cdot 4^1 = 8$ (valóban a $16$ fából $\frac{3}{6}$ arányban $16 \cdot \frac{1}{2} = 8$ tartalmazza az $\{1,2\}$ élt!). ✓)*

::: elmelet
**Elméleti háttér — az élek valószínűsége egy véletlen fában és az általános erdőkiegészítés.**
A 1. módszer gyönyörű eredménye, hogy egy véletlenszerűen választott $n$-csúcsú számozott fában bármely adott $\{u, v\}$ él pontosan $\frac{n - 1}{\binom{n}{2}} = \frac{2}{n}$ valószínűséggel fordul elő ($2n^{n-3} / n^{n-2} = 2/n$). A 2. módszer ugyanezt adja a 71. feladat $n^{k-2} a_1 \cdots a_k$ képletéből is: az $\{1, 2\}$ él már adott ($a_1 = 2$, a többi $n - 2$ csúcs egyedül van, $a_i = 1$, komponensek száma $k = n - 1$), így $n^{(n-1)-2} \cdot 2 \cdot 1^{n-2} = 2n^{n-3}$.
:::

---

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

A gráfnak $n = 8$ csúcsa és $15$ éle van (tehát egy feszítőfának $7$ éle lesz). Címkézzük meg a csúcsokat az átláthatóság kedvéért: $T$ a legfelső, $L$ és $R$ a bal/jobb felső, $M$ és $N$ a két belső, $P, Q, S$ pedig az alsó sor bal, középső, jobb csúcsa.

Rendezzük az éleket súly szerint növekvő sorrendbe:
- $1$ súlyúak ($3$ db): $LT, MT, LM$ (egy háromszög),
- $2$ súlyúak ($3$ db): $MN, MQ, NQ$ (egy háromszög),
- $3$ súlyú ($1$ db): $LP$,
- $4$ súlyúak ($3$ db): $TN, TR, NR$,
- $5$ súlyú ($1$ db): $RS$,
- $6$ súlyúak ($4$ db): $MP, NS, PQ, QS$.

### 1. Egy minimális súlyú feszítőfa megtalálása (Kruskal-algoritmus)

Haladjunk végig az éleken növekvő súly szerint, és vegyük be az élt, ha nem zár be kört:
1. **$1$-es élek:** Vegyük be a $LT$ és $MT$ éleket (a harmadik, $LM$ kört zárna, kimarad). Komponensek: $\{L, T, M\}$ és öt egyedülálló csúcs.
2. **$2$-es élek:** Vegyük be az $MN$ és $MQ$ éleket (a harmadik, $NQ$ kört zárna, kimarad). Komponens: $\{L, T, M, N, Q\}$.
3. **$3$-as él:** Vegyük be az $LP$ élt ($P$ becsatlakozik). Komponens: $\{L, T, M, N, Q, P\}$.
4. **$4$-es élek:** A $TN$ él mindkét végpontja már ugyanabban a komponensben van (kört zárna!), így kimarad. A $TR$ és $NR$ közül az egyiket — például az **$NR$** élt — bevesszük (a másik ekkor már kört zárna). Komponens: $\{L, T, M, N, Q, P, R\}$.
5. **$5$-ös él:** Vegyük be az **$RS$** élt ($S$ is becsatlakozik).
Most $7$ élünk van és mind a $8$ csúcs összefüggő, az algoritmus leáll!

**Egy minimális feszítőfa:** $\{LT, MT, MN, MQ, LP, NR, RS\}$ (vastagítva az ábrán), **összsúlya:** $1 + 1 + 2 + 2 + 3 + 4 + 5 = \mathbf{18}$.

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

### 2. Hány különböző minimális súlyú feszítőfa van? ($18$)

Mivel *minden* minimális feszítőfa ugyanannyi $w$ súlyú élt tartalmaz (erős ekvivalencia — a Kruskal-algoritmus során az $G_{\le w}$ részgráf komponensei rögzítettek!), minden minimális feszítőfának pontosan:
- **$2$** darab $1$-es élt,
- **$2$** darab $2$-es élt,
- **$1$** darab $3$-as élt,
- **$1$** darab $4$-es élt,
- **$1$** darab $5$-ös élt (és $0$ darab $6$-os élt) kell tartalmaznia!

Vizsgáljuk meg a választási szabadságot szintenként:
1. **$1$-es szint:** A $\{LT, MT, LM\}$ háromszög bármely $2$ éle választható ($3$ feszítőfa): **$3$ lehetőség**. (Akármelyiket választjuk, az összekötött komponens $\{L, T, M\}$ lesz!)
2. **$2$-es szint:** Az $\{MN, MQ, NQ\}$ háromszög élei közt nincs közös él az előzővel, és a két komponens csak az $M$-ben érintkezik, így innen bármely $2$ él választható ($3$ feszítőfa): **$3$ lehetőség**. (Komponensünk immár $\{L, T, M, N, Q\}$.)
3. **$3$-as szint:** Egyetlen $3$-as él van, az $LP$, amely új csúcsot ($P$) kapcsol be: **$1$ lehetőség** (kötelező).
4. **$4$-es szint:** A három $4$-es él közül $TN$ mindkét vége a már összekötött $\{L, T, M, N, Q, P\}$ komponensben van, ezért $TN$ sosem választható; $TR$ és $NR$ mindkettő az új $R$ csúcsot kapcsolja be ehhez a komponenshez, tehát ezek közül pontosan az egyik választható: **$2$ lehetőség**.
5. **$5$-ös szint:** Egyetlen $5$-ös él van, az $RS$, amely az utolsó $S$ csúcsot kapcsolja be: **$1$ lehetőség** (kötelező).

Mivel az egyes szinteken meghozott választások egymástól teljesen függetlenek, a szorzási szabály szerint a különböző minimális feszítőfák száma:
$$3 \cdot 3 \cdot 1 \cdot 2 \cdot 1 = \mathbf{18}.$$

::: elmelet
**Elméleti háttér — miért számolhatók szintenként a minimális feszítőfák?**
Egy összefüggő élsúlyozott $G$ gráf tetszőleges $T$ minimális feszítőfájára igaz, hogy minden $w$ küszöbsúlyra a $T$-beli legfeljebb $w$ súlyú élek pontosan a $G_{\le w}$ részgráf egy maximális feszítő erdejét alkotják (ugyanazokkal a komponensekkel, mint $G_{\le w}$!). Ezért ha $G_{\le w - 1}$ komponenseit egy-egy ponttá zsugorítjuk össze, a $w$ súlyú élek a zsugorított komponensek között egy $H_w$ multigráfot alkotnak, és a $w$ súlyú élek választása pontosan a $H_w$ gráf (komponensenkénti) feszítőfáinak választását jelenti — függetlenül a többi szint választásától!
:::

---

## 82. feladat

Egy fa Prüfer-kódja $1, 3, x, 3, 2, 2, x, 4, 5$. Mi lehet az $x$ legkisebb értéke, ha a fában minden csúcs foka legfeljebb 3? Rajzold is fel a kapott fát!

**Megoldás.**

**Az $x$ legkisebb lehetséges értéke $6$.**

1. **A csúcsszám és a fokszámfeltétel:**
   A Prüfer-kód hossza $9$, ezért a fa csúcsainak száma $n = 9 + 2 = \mathbf{11}$, és az érvényes címkék halmaza $\{1, 2, \dots, 11\}$, vagyis $x \in \{1, 2, \dots, 11\}$.
   Mivel a Prüfer-kódban az $i$ csúcs pontosan $\deg(i) - 1$-szer fordul elő, a „minden csúcs foka legfeljebb $3$” feltétel pontosan azzal egyenértékű, hogy **egyik szám sem szerepelhet $3 - 1 = 2$-nél többször a kódban**!

2. **Az előfordulások ellenőrzése:**
   A két $x$ helyén kívül a kód többi $7$ eleme: $1, 3, 3, 2, 2, 4, 5$. Az előfordulások száma jelenleg:
   - $2$: **2-szer** (már elérte a max $2$ előfordulást, azaz $\deg = 3$!),
   - $3$: **2-szer** (már elérte a max $2$ előfordulást, azaz $\deg = 3$!),
   - $1, 4, 5$: **1-szer** (ha $x$ e három valamelyike lenne, akkor a két $x$ miatt $1 + 2 = 3$-szor szerepelne, vagyis $\deg = 4 > 3$ lenne!),
   - $6, 7, 8, 9, 10, 11$: **0-szor**.
   Ha tehát $x \in \{1, 2, 3, 4, 5\}$, akkor lesz $4$-es vagy $5$-ös fokú csúcs. A legkisebb szóba jöhető érték tehát $x = \mathbf{6}$, amely mellett a $6$ pontosan $2$-szer szerepel ($\deg(6) = 3 \le 3$).

3. **A $(1, 3, 6, 3, 2, 2, 6, 4, 5)$ kód dekódolása ($n = 11$):**

| Lépés | Hátralévő kód | Még szabad csúcsok | Legkisebb kódmentes levél | Behúzott él |
|:-:|:--|:--|:-:|:-:|
| 1 | $1, 3, 6, 3, 2, 2, 6, 4, 5$ | $\{1, \dots, 11\}$ | $7$ | **$\{7, 1\}$** |
| 2 | $3, 6, 3, 2, 2, 6, 4, 5$ | $\{1, 2, 3, 4, 5, 6, 8, 9, 10, 11\}$ | $1$ | **$\{1, 3\}$** |
| 3 | $6, 3, 2, 2, 6, 4, 5$ | $\{2, 3, 4, 5, 6, 8, 9, 10, 11\}$ | $8$ | **$\{8, 6\}$** |
| 4 | $3, 2, 2, 6, 4, 5$ | $\{2, 3, 4, 5, 6, 9, 10, 11\}$ | $9$ | **$\{9, 3\}$** |
| 5 | $2, 2, 6, 4, 5$ | $\{2, 3, 4, 5, 6, 10, 11\}$ | $3$ | **$\{3, 2\}$** |
| 6 | $2, 6, 4, 5$ | $\{2, 4, 5, 6, 10, 11\}$ | $10$ | **$\{10, 2\}$** |
| 7 | $6, 4, 5$ | $\{2, 4, 5, 6, 11\}$ | $2$ | **$\{2, 6\}$** |
| 8 | $4, 5$ | $\{4, 5, 6, 11\}$ | $6$ | **$\{6, 4\}$** |
| 9 | $5$ | $\{4, 5, 11\}$ | $4$ | **$\{4, 5\}$** |
| Vége | (üres) | $\{5, 11\}$ | — | **$\{5, 11\}$** |

**A fa élei:** $\{7,1\}, \{1,3\}, \{8,6\}, \{9,3\}, \{3,2\}, \{10,2\}, \{2,6\}, \{6,4\}, \{4,5\}, \{5,11\}$.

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

*Ellenőrzés:* $\deg(2) = \deg(3) = \deg(6) = 3$, $\deg(1) = \deg(4) = \deg(5) = 2$, $\deg(7) = \deg(8) = \deg(9) = \deg(10) = \deg(11) = 1$. Minden fok $\le 3$! ✓

::: elmelet
**Elméleti háttér — fokszámkorlátok vizsgálata a Prüfer-kódban.**
Mivel $\deg(i) = 1 + c_i$ (ahol $c_i$ az $i$ előfordulásainak száma a kódban), a fák fokszámaira vonatkozó feltételek közvetlenül a kód előfordulási számaira fordíthatók le:
- $\Delta(T) \le D \iff$ minden elem legfeljebb $(D - 1)$-szer szerepel a kódban;
- az $x$ változó $m$ alkalommal való szereplése $m$-mel növeli a választott érték előfordulását (tehát jelen esetben $c_x + 2 \le 2 \implies c_x = 0$!).
:::

---

## 83. feladat

Olyan fát szeretnék készíteni, melyben csak két különböző fokszám fordul elő: az egyik fajta 9-szer, a másik fajta 92-szer. Mi lehet a szóban forgó két fokszám?

**Megoldás.**

**A két fokszám kizárólag $1$ és $12$ lehet** ($92$ darab $1$-edfokú és $9$ darab $12$-edfokú csúcs).

1. **A csúcsszám és a fokszámösszeg meghatározása:**
   A fának összesen $n = 9 + 92 = \mathbf{101}$ csúcsa van, így éleinek száma $101 - 1 = 100$.
   A kézfogási lemma szerint a csúcsok fokszámának összege:
   $$\sum_{v \in V} \deg(v) = 2 \cdot 100 = 200.$$

2. **Az egyik fokszám kötelezően $1$:**
   Mivel $n = 101 \ge 2$, a fában biztosan van legalább $2$ elsőfokú csúcs (61. a) feladat). Mivel összesen csak kétféle fokszám fordul elő, az egyik fokszám **szükségképpen $1$**! A másik fokszám legyen $d \ge 2$ egész szám.

3. **Két lehetséges eset a gyakoriságokra:**
   - **1. eset ($9$ db $1$-edfokú és $92$ db $d$-edfokú csúcs):**
     Ekkor a fokszámösszegből:
     $$9 \cdot 1 + 92 \cdot d = 200 \implies 92d = 191.$$
     Azonban $92 \nmid 191$ (hiszen $92 \cdot 2 = 184 < 191 < 276 = 92 \cdot 3$), tehát nincs egész megoldás $d$-re! *(Sőt, ha $d \ge 2$, már $92 \cdot 2 + 9 = 193$, míg ha $d \ge 3$, sokkal nagyobb $200$-nál; egyetlen számmal nem adható ki $200$.)*
   - **2. eset ($92$ db $1$-edfokú és $9$ db $d$-edfokú csúcs):**
     Ekkor a fokszámösszegből:
     $$92 \cdot 1 + 9 \cdot d = 200 \implies 9d = 108 \implies d = \mathbf{12}.$$

4. **Létezik-e ilyen fa? (Elégségesség ellenőrzése!)**
   Nem elég csak megoldani a diofantoszi egyenletet — igazolni kell azt is, hogy *létezik* olyan fa, amelynek fokszámsorozata $92$ darab $1$-esből és $9$ darab $12$-esből áll!
   - *Prüfer-kóddal:* Írjuk fel az $1, 2, \dots, 9$ csúcsok mindegyikét $12 - 1 = 11$-szer egy sorozatba! Ez $9 \cdot 11 = 99 = 101 - 2$ hosszúságú sorozat az $\{1, \dots, 101\}$ halmazból — tehát egy érvényes Prüfer-kód, amelyhez tartozó fában $1, \dots, 9$ foka $12$, és a kódban nem szereplő $10, \dots, 101$ csúcsok foka $1$!
   - *Közvetlen konstrukcióval:* Vegyünk egy $9$ csúcsú utat ($v_1 - v_2 - \dots - v_9$); a két végpontjára ($v_1, v_9$) akasszunk $11$-$11$ levelet, a $7$ belső csúcsára ($v_2, \dots, v_8$) pedig $10$-$10$ levelet! Így minden $v_i$ foka $12$, a levelek száma $2 \cdot 11 + 7 \cdot 10 = 92$.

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
**Elméleti háttér — fák fokszámsorozatai (szükséges és elégséges feltétel).**
*Tétel:* Egy $d_1, d_2, \dots, d_n$ ($n \ge 2$) számsorozat pontosan akkor realizálható egy $n$ csúcsú fa fokszámsorozataként, ha
1. minden $d_i \ge 1$ pozitív egész, és
2. $\sum_{i=1}^n d_i = 2(n - 1)$.
*Bizonyítás:* A szükségesség az összefüggőségből ($\deg \ge 1$) és a $n - 1$ élszámból ($\sum \deg = 2(n-1)$) adódik. Az elégségesség azonnali a Prüfer-kód bijekcióból: mivel $\sum_{i=1}^n (d_i - 1) = (2n - 2) - n = n - 2$ és $d_i - 1 \ge 0$, bármely olyan $n - 2$ hosszú sorozat, amelyben $i$ pontosan $d_i - 1$-szer szerepel, egy olyan számozott fát kódol, amelynek fokszámai pontosan $d_1, \dots, d_n$! $\blacksquare$
:::

---

## 84. feladat

Bergengócia három nagy szigetből áll. Mindhárom szigeten 10-10 város található. A Bergengóciai Közlekedési Minisztérium szeretné elérni, hogy bármely városból bármelyikbe el lehessen jutni tömegközlekedéssel (esetleg átszállásokkal). Ehhez városok között indíthatnak közvetlen járatokat. Bármely két azonos szigeten lévő város között indulhat buszjárat, melynek költsége évi 1 millió buznyák. Bármely két különböző szigeten lévő város között indulhat hajójárat, melynek költsége évi 2 millió buznyák. A Minisztérium célja természetesen, hogy a lehető legolcsóbban lehessen üzemeltetni a hálózatot.

a) Mennyi ez a minimális üzemeltetési költség éves szinten?

b) Hányféleképpen nézhet ki egy minimális üzemeltetési költséggel működő hálózat?

**Megoldás.**

Modellezzük a hálózatot a $30$ város teljes gráfjaként ($K_{30}$):
- Azonos szigeten belüli élek (buszjáratok): súlyuk $1$ millió buznyák.
- Különböző szigetek közötti élek (hajójáratok): súlyuk $2$ millió buznyák.
Egy hálózat akkor megfelelő, ha összefüggő feszítő részgráfja $K_{30}$-nak. Mivel minden járat pozitív költségű, ha egy hálózat tartalmazna kört, a kör egy élét elhagyva továbbra is összefüggő, de olcsóbb hálózatot kapnánk — tehát a legolcsóbb hálózat szükségképpen **minimális súlyú feszítőfa**.

### (a) A minimális üzemeltetési költség: évi $31$ millió buznyák

Legyen egy feszítőfában $b$ darab buszjárat és $h$ darab hajójárat.
- Egy $30$ csúcsú feszítőfának pontosan $29$ éle van: $b + h = 29$.
- Hány buszjárat lehet legfeljebb? Egy $10$ városból álló szigeten belüli buszjáratok körmentesek (erdőt alkotnak $10$ csúcson), így szigetenként legfeljebb $10 - 1 = 9$ buszjárat lehet. A három szigeten együtt:
  $$b \le 9 + 9 + 9 = 27 \implies h = 29 - b \ge 2.$$
  *(Szemléletesen: a három különálló sziget összekötéséhez legalább $3 - 1 = 2$ szigetközi hajójárat kell!)*
- A teljes éves költség:
  $$K = 1 \cdot b + 2 \cdot h = (b + h) + h = 29 + h \ge 29 + 2 = \mathbf{31} \text{ millió buznyák}.$$
- **Egyenlőség feltétele:** $K = 31$ pontosan akkor teljesül, ha $h = 2$ és $b = 27$ — vagyis:
  1. minden egyes szigeten a buszjáratok a sziget $10$ városának egy **feszítőfáját** ($9$-$9$ buszjárat) alkotják, és
  2. a **$2$ hajójárat** a három szigetet köti össze (egy $3$-csúcsú fává, vagyis egy $2$-élű úttá a szigetek között)!
Ilyen hálózat nyilván létezik, tehát a minimális költség **évi $31$ millió buznyák**.

### (b) A minimális költségű hálózatok száma: $3 \cdot 10^{28}$

Számoljuk meg az a) részben jellemzett minimális fák számát független választásokkal:
1. **A három sziget belső buszhálózatai:**
   Mindhárom sziget $10$ megkülönböztetett városán egy-egy feszítőfát kell választanunk. Cayley tétele szerint egy $10$ csúcsú címkézett gráfban $10^{10-2} = 10^8$ feszítőfa van, így a három szigetre egymástól függetlenül:
   $$10^8 \cdot 10^8 \cdot 10^8 = 10^{24} \text{ lehetőség}.$$
2. **A két hajójárat kiválasztása:**
   A $3$ szigetet összekötő két hajójárat csak két különböző sziget között mehet úgy, hogy a három szigetet összekössék (egy $P_3$ utat alkossanak a szigetek között):
   - Válasszuk ki, **melyik sziget legyen a középső** (amelyből mindkét hajójárat indul a másik két sziget felé): **$3$ lehetőség** (a $3$ sziget bármelyike).
   - Ezután a két hajójárat mindkét végpontját külön-külön ki kell választanunk a $10$-$10$ városból (vigyázat: a középső szigeten a két hajójárat indulhat *ugyanabból* a városból és *különböző* városokból is!):
     - az 1. hajójárat két végpontja: $10 \cdot 10 = 100$ lehetőség,
     - a 2. hajójárat két végpontja: $10 \cdot 10 = 100$ lehetőség.
   Összesen a hajójáratokra: $3 \cdot 100 \cdot 100 = 3 \cdot 10^4 = 30\,000$ lehetőség.
   *(Ellenőrzés a 71. feladat $n_1 n_2 n_3 \cdot n^{k-2}$ képletével: $k = 3$ komponens, $n_1 = n_2 = n_3 = 10$, $n = 30 \implies 10 \cdot 10 \cdot 10 \cdot 30^{3-2} = 30\,000$! ✓)*

A szorzási szabály szerint a minimális költségű hálózatok száma:
$$10^{24} \cdot 3 \cdot 10^4 = \mathbf{3 \cdot 10^{28}}.$$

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
**Elméleti háttér — minimális feszítőfa két súlyértékkel (és a 71. feladat képlete).**
Két különböző élsúllyal ($w_1 < w_2$) ellátott teljes gráfban a Kruskal-algoritmus először a könnyű ($w_1$-es) élek gráfjának feszítő erdőjét választja ki (itt $3$ független $K_{10}$ feszítőfáját), majd a komponenseket minimális számú ($k - 1$) nehéz éllel köti össze. Mivel a komponensek száma $k = 3$ és méreteik $10, 10, 10$, a 71. feladatból kapott $(n_1 n_2 n_3)\cdot n^{3-2}$ formula egyetlen sorban kiadja a hajójárat-választások $3 \cdot 10^4$-es számát, szorozva a belső fák $(10^8)^3$ számával!
:::

---

## 85*. feladat

Legyen $G$ véges, összefüggő, élsúlyozott gráf, $T_1$ és $T_2$ pedig két minimális feszítőfája. Bizonyítsd be, hogy bármely $e \in E(T_1) \setminus E(T_2)$ élhez található olyan $f \in E(T_2) \setminus E(T_1)$ él, amelyre mind $T_1 - e + f$, mind $T_2 - f + e$ minimális feszítőfa.

**Megoldás.**

Jelölje $w$ a súlyfüggvényt, és $W = w(T_1) = w(T_2)$ a minimális feszítőfák közös összsúlyát.

1. **Az $f$ él megkeresése (vágás és alapkör metszete):**
   - Ha a $T_1$ fából elhagyjuk az $e$ élt, akkor a $T_1 - e$ gráf két összefüggő komponensre esik szét; jelölje ezek csúcshalmazait $S$ és $V \setminus S$ (ahol $e$ egyik végpontja $S$-ben, a másik $V \setminus S$-ben van).
   - Mivel $T_1$ fa, az $e$ él az **egyetlen** éle $T_1$-nek, amely $S$ és $V \setminus S$ között fut!
   - Most tekintsük a $T_2$ fát és tegyük hozzá az $e \notin E(T_2)$ élt! Mivel $T_2$ összefüggő, az $e$ két végpontja között már létezik egy egyedi út $T_2$-ben; ez az út az $e$ éllel együtt pontosan egy egyszerű **$C$ kört** (az $e$ élhez tartozó alapkört) alkot $T_2 + e$-ben.
   - Mivel a $C$ kör az $e$ él mentén átlép $S$-ből $V \setminus S$-be, és zárt görbeként vissza is kell térnie $S$-be, a $C \setminus \{e\}$ útnak (amely teljes egészében $T_2$ éleiből áll!) tartalmaznia kell legalább egy olyan $f \in E(T_2)$ élt, amely szintén $S$ és $V \setminus S$ között fut!
   - Mivel $T_1$-nek az $e$-n kívül egyetlen $S$–$(V \setminus S)$ éle sincs és $f \neq e$, biztosan $f \notin E(T_1)$, tehát $f \in E(T_2) \setminus E(T_1)$.

2. **Mindkét kapott gráf feszítőfa:**
   - **$T_1 - e + f$ feszítőfa:** A $T_1 - e$ erdőnek két komponense van ($S$ és $V \setminus S$), összesen $n - 2$ éllel; az $f$ él pontosan e két komponenst köti össze, így az eredmény összefüggő, $n - 1$ élű gráf, tehát feszítőfa!
   - **$T_2 - f + e$ feszítőfa:** A $T_2 + e$ gráfnak $n$ éle és egyetlen köre van (a $C$ kör). Mivel $f \in E(C)$ rajta van ezen az egyetlen körön, $f$ elhagyásával egy $n - 1$ élű, körmentes (és összefüggő) gráfot, tehát feszítőfát kapunk!

3. **Mindkét feszítőfa minimális súlyú:**
   Mivel semelyik feszítőfa súlya nem lehet kisebb a $W$ minimális összsúlynál:
   $$W \le w(T_1 - e + f) = W - w(e) + w(f) \implies w(e) \le w(f),$$
   $$W \le w(T_2 - f + e) = W - w(f) + w(e) \implies w(f) \le w(e).$$
   A két egyenlőtlenségből együtt következik, hogy **$w(e) = w(f)$**!
   Ebből viszont $w(T_1 - e + f) = W - w(e) + w(f) = W$ és $w(T_2 - f + e) = W - w(f) + w(e) = W$, vagyis **mindkét új feszítőfa minimális súlyú**! $\blacksquare$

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
**Elméleti háttér — fundamentális vágás/kör és a szimmetrikus báziscsere.**
Ez az állítás a gráfelmélet és a matroidelmélet egyik alaptétele:
- Az $e$ és $f$ szerepe valójában duális: $e$ a $T_2$ fában egy alapkört hoz létre, amely metszi a $T_1$-beli $e$ él fundamentális vágását $(S, V \setminus S)$.
- Következménye (lásd a *2026.11.20-i házi feladat* 1. bizonyítását!): $T_1$ és $T_2$ súlymultihalmaza azonos, sőt bármely két minimális feszítőfa átvihető egymásba egyesével végzett, összsúlyt megőrző élcserékkel!
:::

---

## 86. feladat (házi feladat)

Egy gráfban minden csúcs foka legfeljebb 5. Bizonyítsd be, hogy a csúcsok 3 színnel színezhetők úgy, hogy minden csúcsnak legfeljebb 1 vele megegyező színű szomszédja legyen.

**Megoldás.**

*(Véges, egyszerű — vagy legalábbis hurokélmentes — gráfra; ha párhuzamos élek megengedettek, akkor „szomszéd” alatt a szomszédos csúcsokat értjük, de ha minden él szomszédsági incidenciát jelent, ugyanaz a bizonyítás érvényes a rossz élekre, ami erősebb!)*

Nevezzünk egy élt **rossznak** (monokromatikusnak), ha a két végpontja azonos színű. (Egy $v$ csúcsnak pontosan annyi vele megegyező színű szomszédja van egyszerű gráfban, ahány rossz él illeszkedik $v$-re!)

1. **Szélsőérték választása:**
   Mivel a gráf véges, véges sok ($3^n$) olyan színezés létezik, amely a $\{1, 2, 3\}$ színeket használja. Válasszunk ezek közül egy olyan $c$ színezést, amelyben a **rossz élek száma minimális**!
   Megmutatjuk, hogy ekkor *minden* csúcsnak legfeljebb $1$ vele megegyező színű szomszédja van.

2. **Indirekt feltevés és átszínezés (skatulyaelv a szomszédokra):**
   Tegyük fel indirekt, hogy van egy olyan $v$ csúcs, amelyhez **legalább $2$** azonos színű szomszéd (vagyis legalább $2$ rossz él) tartozik!
   - A $v$ csúcs színe legyen például az $1$-es. Ekkor $v$ legfeljebb $5$ szomszédja (rá illeszkedő éle) közül legalább $2$ szintén $1$-es színű.
   - A maradék két színre ($2$-es és $3$-as) így összesen legfeljebb $5 - 2 = \mathbf{3}$ szomszéd jut!
   - A skatulyaelv szerint a $2$-es és $3$-as szín közül **legalább az egyik legfeljebb $\lfloor 3/2 \rfloor = 1$ alkalommal** fordul elő $v$ szomszédai között! (Ha ugyanis mindkettő legalább $2$-szer fordulna elő, akkor legalább $2 + 2 = 4 > 3$ szomszéd lenne e két színből.)
   - Színezzük át $v$-t erre a ritkább színre (amelyikből legfeljebb $1$ van a szomszédok közt)!
     - A $v$-re illeszkedő rossz élek száma legalább $2$-ről legfeljebb $1$-re csökken (tehát legalább $1$-gyel csökken!).
     - A $v$-re nem illeszkedő élek állapota változatlan marad.
   - Következésképpen az egész gráfban a rossz élek száma szigorúan csökkent — ami ellentmond annak, hogy $c$-ben a rossz élek száma minimális volt!

Tehát ebben a minimális rossz élű $3$-színezésben minden csúcsnak legfeljebb $1$ vele megegyező színű szomszédja van. $\blacksquare$

::: elmelet
**Elméleti háttér — Lovász-féle hibás színezési lemma.**
*Általános tétel:* Ha egy véges egyszerű gráf maximális fokszáma $\Delta(G) \le d$, és $k$ színnel színezünk, akkor mindig létezik olyan $k$-színezés, amelyben minden csúcsnak legfeljebb $\left\lfloor \frac{d}{k} \right\rfloor$ azonos színű szomszédja van!
*Bizonyítás:* Minimalizáljuk a rossz élek számát! Ha egy $v$ csúcsnál $> \lfloor d/k \rfloor$ (azaz $\ge \lfloor d/k \rfloor + 1$) azonos színű szomszéd van, akkor a maradék $k - 1$ színre legfeljebb $d - (\lfloor d/k \rfloor + 1)$ szomszéd jut. Mivel $d < k(\lfloor d/k \rfloor + 1)$, ezért $d - (\lfloor d/k \rfloor + 1) < (k - 1)(\lfloor d/k \rfloor + 1)$, vagyis a skatulyaelv alapján a maradék $k - 1$ színből van egy olyan, amelyből legfeljebb $\lfloor d/k \rfloor$ található a szomszédok között — erre átszínezve csökken a rossz élek száma! $\blacksquare$
*(Itt $d = 5, k = 3 \implies \lfloor 5/3 \rfloor = 1$; a 75. feladatnál pedig $k = 2$ esetén minden csúcsnál $\le \lfloor \deg(v)/2 \rfloor$ rossz él van!)*
:::

---

## 87. feladat (házi feladat)

Egy teljes gráf ponthalmaza $x_1, x_2, \dots, x_k, y_1, y_2, \dots, y_l$. Az $(x_i, x_j)$ élek költsége (súlya) 1, az $(y_i, y_j)$ éleké 2, az $(x_i, y_j)$ éleké 3. Hány legolcsóbb feszítőfája van a gráfnak és mennyibe kerülnek ezek?

**Megoldás.**

*(Tegyük fel, hogy $k, l \ge 1$; a $k = 0$ vagy $l = 0$ elfajult eseteket külön is megadjuk a végén.)*

**A legolcsóbb feszítőfák költsége $\mathbf{k + 2l}$, és számuk $\mathbf{k^{k-1}\, l^{l-1}}$.**

### 1. A minimális költség és a minimális fák szerkezete ($k, l \ge 1$)

Jelölje $X = \{x_1, \dots, x_k\}$ és $Y = \{y_1, \dots, y_l\}$. A teljes gráfban $k + l$ csúcs van, tehát minden feszítőfának pontosan $k + l - 1$ éle van.
Egy tetszőleges $T$ feszítőfában jelölje:
- $a$ az $X$-en belüli ($1$ súlyú) élek számát,
- $b$ az $Y$-on belüli ($2$ súlyú) élek számát,
- $c$ az $X$ és $Y$ között futó ($3$ súlyú) élek számát.

Ekkor teljesülnek az alábbi feltételek:
1. $a + b + c = k + l - 1$ (összes élszám).
2. Mivel $T$ körmentes, az $X$-en belüli élek körmentes részgráfot alkotnak $k$ csúcson, így $a \le k - 1$; ugyanígy $b \le l - 1$.
3. Mivel $T$ összefüggő és $X, Y \neq \emptyset$, kell lennie legalább egy $X$ és $Y$ közötti élnek, azaz $c \ge 1$.

Írjuk fel a $T$ feszítőfa összköltségét, és helyettesítsük be a $c = (k + l - 1) - a - b$ összefüggést (vagy becsüljük közvetlenül!):
$$w(T) = a + 2b + 3c = 3(a + b + c) - 2a - b = 3(k + l - 1) - 2a - b.$$
Mivel $a \le k - 1$ és $b \le l - 1$:
$$w(T) \ge 3(k + l - 1) - 2(k - 1) - (l - 1) = (3k - 2k) + (3l - l) + (-3 + 2 + 1) = \mathbf{k + 2l}.$$

**Mikor áll fenn az egyenlőség?**
Pontosabban akkor, ha $a = k - 1$ és $b = l - 1$ (és ekkor $c = (k + l - 1) - (k - 1) - (l - 1) = 1$).
Ez pontosan azt jelenti, hogy egy $T$ feszítőfa **akkor és csak akkor** legolcsóbb ($k + 2l$ súlyú), ha:
- az $a = k - 1$ darab $XX$-él egy feszítőfát alkot az $X$ csúcsokon (hiszen $k$ csúcson $k - 1$ körmentes él = fa!),
- a $b = l - 1$ darab $YY$-él egy feszítőfát alkot az $Y$ csúcsokon, és
- pontosan **$1$ darab $XY$-él** köti össze az $X$-fát és az $Y$-fát!
*(Fordítva: ha e három teljesül, a kapott gráf összefüggő és $k + l - 1$ élű, tehát valóban feszítőfa, amelynek súlya $(k - 1)\cdot 1 + (l - 1)\cdot 2 + 1 \cdot 3 = k + 2l$!)*

### 2. A legolcsóbb feszítőfák száma ($k, l \ge 1$)

A fenti jellemzés szerint a három választás teljesen független egymástól:
- Az $X$ ($k$ címkézett csúcs) feszítőfáját Cayley tétele szerint **$k^{k-2}$**-féleképpen választhatjuk ($k = 1$-re $1^{-1} = 1$).
- Az $Y$ ($l$ címkézett csúcs) feszítőfáját Cayley tétele szerint **$l^{l-2}$**-féleképpen választhatjuk ($l = 1$-re $1^{-1} = 1$).
- A két fát összekötő egyetlen $x_i y_j$ élet **$k \cdot l$**-féleképpen választhatjuk ki ($k$ végpont $X$-ből, $l$ végpont $Y$-ból).

A szorzási szabály szerint a legolcsóbb feszítőfák száma:
$$k^{k-2} \cdot l^{l-2} \cdot (k \cdot l) = \mathbf{k^{k-1}\, l^{l-1}}.$$
*(Ellenőrzés: $k = l = 1$-re egyetlen $x_1 y_1$ él van: súlya $1 + 2 = 3$, száma $1^0 \cdot 1^0 = 1$. $k = 2, l = 2$-re: súlya $2 + 4 = 6$, száma $2^1 \cdot 2^1 = 4$ (az $X$-ben $x_1 x_2$, az $Y$-ban $y_1 y_2$, és a $4$ lehetséges keresztél egyike). ✓)*

*(Elfajult esetek: ha $l = 0$ és $k \ge 1$, a gráf $K_k$, a minimális költség $k - 1$, a fák száma $k^{k-2}$; ha $k = 0$ és $l \ge 1$, a gráf $K_l$, a költség $2(l - 1)$, a fák száma $l^{l-2}$.)*

::: elmelet
**Elméleti háttér — a Kruskal-algoritmus szintre bontása.**
A Kruskal-algoritmus természetesen ugyanezt az eredményt adja: először az $1$ súlyú élekből választ egy feszítőfát $X$-en ($k - 1$ él), majd a $2$ súlyúakból egy feszítőfát $Y$-on ($l - 1$ él), végül egyetlen $3$ súlyú éllel összekapcsolja a két komponenst. Az egyenlőtlenséges bizonyítás külön előnye, hogy közvetlenül igazolja, hogy *egyetlen más szerkezetű* feszítőfa sem érheti el az optimális költséget!
:::

---

## 88. feladat (házi feladat)

a) Mi lehet az $x$ értéke, ha a $2, 10, 4, 6, 10, 1, 3, x$ Prüfer-kódhoz tartozó fában négy levél van? Rajzoljuk fel az $x$ legnagyobb értékéhez tartozó fát!

b) Válasszuk meg $x$ értékét úgy, hogy az alábbi sorozat olyan fát kódoljon, melynek minden foka páratlan: $2, 3, x, 3, 2, 4, 4, 3$. Rajzold is fel a kapott fát!

**Megoldás.**

Mindkét feladatban a Prüfer-kód hossza $8$, ezért a csúcsszám $n = 8 + 2 = \mathbf{10}$, és a csúcsok $\{1, 2, \dots, 10\}$. Tehát $x \in \{1, 2, \dots, 10\}$.

### (a) $2, 10, 4, 6, 10, 1, 3, x$ — pontosan $4$ levél

Egy fa **levelei** pontosan azok a csúcsok, amelyek **nem szerepelnek a Prüfer-kódban**!
Nézzük meg, mely csúcsok szerepelnek az $x$ nélküli $7$ elemű $\{2, 10, 4, 6, 10, 1, 3\}$ kódrészletben:
- *Szereplő csúcsok:* $\{1, 2, 3, 4, 6, 10\}$ ($6$ db különböző csúcs).
- *Még nem szereplő csúcsok:* $\{5, 7, 8, 9\}$ ($4$ db csúcs).

Ahhoz, hogy a fának pontosan $4$ levele legyen, az utolsó $x$ pozíció **nem csökkentheti** a nem szereplő csúcsok számát — vagyis $x$-nek olyan számnak kell lennie, amely **már szerepel** a kódban!
- Ha $x \in \{5, 7, 8, 9\}$, akkor az a csúcs többé nem levél, így csak $3$ levél maradna.
- Ha $x \in \{1, 2, 3, 4, 6, 10\}$, akkor pontosan a $\{5, 7, 8, 9\}$ csúcsok lesznek a levelek ($4$ db).

Tehát **$x \in \{1, 2, 3, 4, 6, 10\}$**, és a legnagyobb lehetséges érték **$x = 10$**.

Dekódoljuk a $(2, 10, 4, 6, 10, 1, 3, 10)$ Prüfer-kódot ($n = 10$):

| Lépés | Hátralévő kód | Még szabad csúcsok | Legkisebb kódmentes levél | Behúzott él |
|:-:|:--|:--|:-:|:-:|
| 1 | $2, 10, 4, 6, 10, 1, 3, 10$ | $\{1, \dots, 10\}$ | $5$ | **$\{5, 2\}$** |
| 2 | $10, 4, 6, 10, 1, 3, 10$ | $\{1, 2, 3, 4, 6, 7, 8, 9, 10\}$ | $2$ | **$\{2, 10\}$** |
| 3 | $4, 6, 10, 1, 3, 10$ | $\{1, 3, 4, 6, 7, 8, 9, 10\}$ | $7$ | **$\{7, 4\}$** |
| 4 | $6, 10, 1, 3, 10$ | $\{1, 3, 4, 6, 8, 9, 10\}$ | $4$ | **$\{4, 6\}$** |
| 5 | $10, 1, 3, 10$ | $\{1, 3, 6, 8, 9, 10\}$ | $6$ | **$\{6, 10\}$** |
| 6 | $1, 3, 10$ | $\{1, 3, 8, 9, 10\}$ | $8$ | **$\{8, 1\}$** |
| 7 | $3, 10$ | $\{1, 3, 9, 10\}$ | $1$ | **$\{1, 3\}$** |
| 8 | $10$ | $\{3, 9, 10\}$ | $3$ | **$\{3, 10\}$** |
| Vége | (üres) | $\{9, 10\}$ | — | **$\{9, 10\}$** |

**A fa élei:** $\{5,2\}, \{2,10\}, \{7,4\}, \{4,6\}, \{6,10\}, \{8,1\}, \{1,3\}, \{3,10\}, \{9,10\}$ (ellenőrzés: a levelek pontosan $\{5, 7, 8, 9\}$, számuk $4$; $\deg(10) = 4$!).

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

### (b) $2, 3, x, 3, 2, 4, 4, 3$ — minden fok páratlan

Egy $i$ csúcs foka $\deg(i) = 1 + c_i$, ahol $c_i$ az $i$ előfordulásainak száma a Prüfer-kódban.
Ezért $\deg(i)$ pontosan akkor **páratlan**, ha $c_i = \deg(i) - 1$ **páros** — azaz **minden egyes szám páros sokszor ($0, 2, 4, \dots$) szerepel a kódban**!

Számoljuk meg az előfordulásokat az $x$ nélküli $7$ pozíción ($2, 3, 3, 2, 4, 4, 3$):
- $2$: **2-szer** (páros),
- $4$: **2-szer** (páros),
- $3$: **3-szor** (**páratlan**!),
- minden más szám ($1, 5, 6, 7, 8, 9, 10$): **0-szor** (páros).

Ha $x \neq 3$ lenne, akkor $3$ továbbra is $3$-szor szerepelne ($\deg(3) = 4$, páros!), és $x$ is $1$-szer ($\deg(x) = 2$, páros!). Egyedül **$x = 3$** teszi a $3$ előfordulásait párossá ($3 + 1 = 4$-szer, azaz $\deg(3) = 5$), miközben a többi szám előfordulása páros marad!

Tehát **$x = 3$**. Dekódoljuk a $(2, 3, 3, 3, 2, 4, 4, 3)$ Prüfer-kódot ($n = 10$):

| Lépés | Hátralévő kód | Még szabad csúcsok | Legkisebb kódmentes levél | Behúzott él |
|:-:|:--|:--|:-:|:-:|
| 1 | $2, 3, 3, 3, 2, 4, 4, 3$ | $\{1, \dots, 10\}$ | $1$ | **$\{1, 2\}$** |
| 2 | $3, 3, 3, 2, 4, 4, 3$ | $\{2, 3, 4, 5, 6, 7, 8, 9, 10\}$ | $5$ | **$\{5, 3\}$** |
| 3 | $3, 3, 2, 4, 4, 3$ | $\{2, 3, 4, 6, 7, 8, 9, 10\}$ | $6$ | **$\{6, 3\}$** |
| 4 | $3, 2, 4, 4, 3$ | $\{2, 3, 4, 7, 8, 9, 10\}$ | $7$ | **$\{7, 3\}$** |
| 5 | $2, 4, 4, 3$ | $\{2, 3, 4, 8, 9, 10\}$ | $8$ | **$\{8, 2\}$** |
| 6 | $4, 4, 3$ | $\{2, 3, 4, 9, 10\}$ | $2$ | **$\{2, 4\}$** |
| 7 | $4, 3$ | $\{3, 4, 9, 10\}$ | $9$ | **$\{9, 4\}$** |
| 8 | $3$ | $\{3, 4, 10\}$ | $4$ | **$\{4, 3\}$** |
| Vége | (üres) | $\{3, 10\}$ | — | **$\{3, 10\}$** |

**A fa élei:** $\{1,2\}, \{5,3\}, \{6,3\}, \{7,3\}, \{8,2\}, \{2,4\}, \{9,4\}, \{4,3\}, \{3,10\}$.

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

*Ellenőrzés:* $\deg(3) = 5$, $\deg(2) = \deg(4) = 3$, a többi $7$ csúcs ($1, 5, 6, 7, 8, 9, 10$) foka $1$ — valóban minden fokszám páratlan! ✓

::: elmelet
**Elméleti háttér — levelek és fokparitás a Prüfer-kódból.**
A Prüfer-kód két azonnali inverz kapcsolatot ad a fa szerkezetével:
1. A fa leveleinek száma $L = n - (\text{a kódban szereplő különböző számok száma})$ — ezért bármely fa pontosan annyi levelű, ahány szám kimarad a kódból.
2. Minden csúcs foka pontosan akkor páratlan, ha a kódban minden elem páros sokszor szerepel; ebből az is látszik, hogy a kód hossza ($n - 2$) páros, vagyis **csak páros csúcsszámú fában lehet minden csúcs foka páratlan** (ami persze a kézfogási lemmából is azonnal következik!).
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

Alapfogalmak és tételek a feladatsorhoz:

- **Kuratowski tétele.** Egy véges gráf pontosan akkor nem síkbarajzolható, ha valamelyik részgráfja a $K_5$ vagy a $K_{3,3}$ *soros bővítése (felosztása)*. Soros bővítéskor minden élbe tetszőleges számú (akár nulla) új, másodfokú csúcsot hozunk létre.

- **Euler-féle poliédertétel.** Ha egy összefüggő síkgráfnak $n$ csúcsa, $e$ éle és $t$ tartománya van (a külsőt is beleszámítva), akkor $n - e + t = 2$.

- **Élszámbecslés.** Legyen $G$ egy $n \ge 3$ csúcsú, $e$ élű *egyszerű* síkgráf. Ekkor $e \le 3n - 6$. (Ha $G$ ráadásul háromszögmentes, azaz minden tartomány határhossza legalább $4$, akkor $e \le 2n - 4$.)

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
Amikor a $v_k$ csúcshoz érünk ($1 \le k \le n$), $v_k$-nak az egész gráfban legfeljebb $d$ fokszáma van (egyszerű vagy többszörös élű, hurokmentes gráfban legfeljebb $d$ szomszédja lehet, mert hurokél nincs, a párhuzamos élek pedig ugyanabba a szomszédba futnak, tehát még csökkentik is a különböző szomszédok számát). Ezért a már korábban ($v_1, \dots, v_{k-1}$) kiszínezett szomszédai összesen legfeljebb $d$ különböző színt viselhetnek.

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
  - Legyen $u$ és $v$ az átló két végpontja; ezek a kört két belsőpont-diszjunkt útra vágják, amelyek hossza $p \ge 2$ és $q \ge 2$ ($p + q = n$). Az átlóval együtt két kör jön létre a gráfban, amelyek hossza $p + 1$ és $q + 1$.
  - $\chi(G)$: Ha $p$ és $q$ **egyaránt páratlan** ($p, q \ge 3$, ami csak páros $n \ge 6$ esetén fordulhat elő), akkor $p + 1$ és $q + 1$ egyaránt páros, az eredeti $C_n$ kör is páros, és minden kör hosszának paritása e két alapciklus összegéből adódva páros, tehát $G$ páros gráf és $\chi = \mathbf{2}$. Minden más esetben — így ha $n$ páratlan, vagy ha $n$ páros és $p, q$ egyaránt páros (például $C_4$-nél $p = q = 2$, ami két háromszögre bont) — legalább az egyik keletkező kör páratlan, tehát $\chi = \mathbf{3}$.
  - $\chi'(G) = \mathbf{3}$ mindig ($n \ge 4$)! Valóban: $\Delta(G) = 3 \implies \chi' \ge 3$, és a $3$-élszínezés minden $(p, q)$ párra konstruálható a következőképpen. Színezzük az $u-v$ átlót a `3`-as színnel (így sem $u$-ban, sem $v$-ben egyik út sem indulhat `3`-assal):
    1. *Ha $p$ és $q$ is páros ($p, q \ge 2$):* az első utat színezzük felváltva `1, 2, 1, 2, ..., 1, 2`-vel ($u$-nál `1`, $v$-nél `2`), a másodikat pedig `2, 1, 2, 1, ..., 2, 1`-gyel ($u$-nál `2`, $v$-nél `1`).
    2. *Ha $p$ és $q$ is páratlan ($p, q \ge 3$):* az első utat színezzük `1, 2, 1, ..., 2, 1`-gyel ($u$-nál és $v$-nél is `1`). A második utat ($q \ge 3$ páratlan) $u$-nál és $v$-nél is `2`-vel kell befejeznünk: $q = 3$-ra `2, 3, 2`, általános páratlan $q \ge 5$-re pedig `2, 3, 2` után $(1, 2)$ párokkal folytatjuk (pl. `2, 3, 2, 1, 2`). A `3`-as szín sosem érintkezik $u$-val vagy $v$-vel.
    3. *Ha $p$ és $q$ különböző paritású ($n$ páratlan):* az szimmetria miatt feltehető, hogy $q \ge 2$ a páros és $p \ge 3$ a páratlan út. A páros $q$ utat színezzük `2, 1, ..., 2, 1`-gyel ($u$-nál `2`, $v$-nél `1`). A páratlan $p \ge 3$ útnak így $u$-nál `1`-gyel kell indulnia és $v$-nél `2`-vel kell végződnie: $p = 3$-ra `1, 3, 2`, általános páratlan $p \ge 5$-re pedig `1, 3, 2` után `(1, 2)` párokkal folytatjuk (pl. `1, 3, 2, 1, 2`), így itt sem kerül `3`-as szín $u$-hoz vagy $v$-hez!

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

Alapfogalmak és tételek a feladatsorhoz:

- **Cayley tétele és komponensek összekötése fává.** Egy $k$ csúcsú címkézett teljes gráf feszítőfáinak száma $k^{k-2}$. Ha $k$ diszjunkt komponenst ($m$-csúcsú fákat) kötünk össze egyetlen fává úgy, hogy a csúcsokon fokszámkorlát van (pl. minden csúcsra legfeljebb egy új él illeszkedhet), akkor a „szuperfa” $d_1, \dots, d_k$ fokszámaiból minden komponensben $d_i$ különböző végpontot kell kijelölnünk.
- **Euler-féle poliédertétel és konvex poliéderek.** Egy konvex poliéder csúcs-él gráfa $3$-szorosan összefüggő egyszerű síkgráf, így teljesül rá az $n - e + t = 2$ egyenlet, valamint a kézfogási lemma a lapokra ($2e = \sum f_i$) és a csúcsokra ($2e = \sum \deg(v)$).
- **Duális gráf és síkgráfok színezése.** Egy felosztás tartományainak duális gráfjában akkor szerepel él, ha két tartománynak közös határéle van; külső tartomány nélkül a konvex sokszög nem metsző átlói által adott felosztás belső duálisa fa, tehát $2$-színezhető.
- **Petersen $2$-faktor-tétele és Euler-séták.** Minden páros fokszámú reguláris gráf felbontható élidegen $2$-reguláris feszítő részgráfokra ($2$-faktorokra, azaz körök diszjunkt uniójára). Általában egy $2k$ ($k \ge 1$) páratlan fokú csúccsal rendelkező összefüggő gráf minimálisan $k$ élidegen nyílt vonallal rajzolható le ($k - 1$ ceruzafelemeléssel).
- **Szorzatszínezés és erdőbontás.** Ha egy egyszerű gráf élhalmaza két erdőre bontható, akkor kromatikus száma legfeljebb $2 \cdot 2 = 4$.

---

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

Alapfogalmak és tételek a feladatsorhoz:

- **Másodrendű állandó együtthatós homogén lineáris rekurzió.** Az $a_n = A a_{n-1} + B a_{n-2}$ ($B \neq 0$) rekurzió megoldástere $2$-dimenziós vektortér (a megoldást $2$ kezdőérték, pl. $a_1, a_2$ vagy $a_0, a_1$ egyértelműen meghatározza).
- **Karakterisztikus egyenlet és gyöktípusok.** Az $a_n = r^n$ próbamegoldás az $r^2 - Ar - B = 0$ egyenletre vezet:
  - két különböző (valós vagy konjugált komplex) gyök ($r_1 \neq r_2$) esetén az általános megoldás $a_n = c_1 r_1^n + c_2 r_2^n$;
  - egyetlen kétszeres gyök ($r_0$) esetén az általános megoldás $a_n = (c_1 + c_2 n) r_0^n$.
- **Rekurzió felírása kombinatorikai objektumokra.** Az első vagy utolsó elem esetszétválasztásával (diszjunkt esetek összege, vagy komplementer eset kivonása) az $n$ hosszúságú objektumok számát visszavezetjük az $n-1, n-2, \dots$ hosszúságúakra, ügyelve az $a_0 = 1$ (üres szó / üres halmaz / $0$ költés) és $a_1, a_2$ kezdőértékekre.

---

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
**Elméleti háttér — a megoldótér szerkezete és a kétszeres gyök bizonyítása.** Az $a_n = A a_{n-1} + B a_{n-2}$ ($B \neq 0$) rekurziót kielégítő sorozatok $2$-dimenziós vektorteret alkotnak (mivel két egymást követő tag, $a_0$ és $a_1$, már egyértelműen rögzíti az összes többit). Így elég két lineárisan független megoldást találni!
1. Ha két különböző valós gyök van ($r_1 \neq r_2$), $r_1^n$ és $r_2^n$ függetlenek, így $a_n = c_1 r_1^n + c_2 r_2^n$.
2. Ha két konjugált komplex gyök van ($r_{1,2} = \rho e^{\pm i\varphi}$), a komplex alak ugyanúgy érvényes, és mivel az együtthatók konjugáltjai egymásnak, valós formában $\rho^n(u\cos(n\varphi) + v\sin(n\varphi))$ oszcilláló sorozatot ad.
3. **Tétel (kétszeres gyök).** Ha $r_0$ kétszeres gyöke $r^2 - Ar - B = 0$-nak (azaz $A = 2r_0$ és $B = -r_0^2$, továbbá $r_0 \neq 0$), akkor $b_n = n r_0^n$ is megoldása a rekurziónak, és lineárisan független $r_0^n$-től.
   *Bizonyítás.* Helyettesítsük $b_n = n r_0^n$-et a rekurzió jobb oldalába:
   $$A b_{n-1} + B b_{n-2} = 2r_0 \cdot (n - 1)r_0^{n-1} - r_0^2 \cdot (n - 2)r_0^{n-2} = \big(2(n - 1) - (n - 2)\big) r_0^n = n r_0^n = b_n.$$
   Mivel $b_n / r_0^n = n$ nem konstans, $r_0^n$ és $n r_0^n$ lineárisan függetlenek, így együtt kifeszítik a teljes $2$-dimenziós megoldóteret: $a_n = (c_1 + c_2 n)r_0^n$. $\blacksquare$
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

Alapfogalmak és tételek a feladatsorhoz:

- **Skatulyaelv (Dirichlet-elv, alapforma).** Ha $k + 1$ vagy több objektumot (golyót) helyezünk el $k$ darab rekeszbe (skatulya), akkor létezik legalább egy olyan skatulya, amelybe legalább $2$ objektum kerül.
- **Általánosított skatulyaelv.** Ha $N$ darab objektumot helyezünk el $k$ skatulyába ($k \ge 1$), akkor van olyan skatulya, amelyben legalább $\lceil N/k \rceil$ objektum van, és olyan is, amelyben legfeljebb $\lfloor N/k \rfloor$. Ekvivalensen: ha minden skatulyában legfeljebb $m$ objektum lehet, akkor az objektumok összlétszáma legfeljebb $k \cdot m$.
- **A legrosszabb eset elve (élesség, konstruktív alsó korlát).** Amikor arra keresünk választ, *legkevesebb* hány elemet kell kiválasztani ahhoz, hogy egy tulajdonság *biztosan* teljesüljön, két dolgot kell megmutatnunk: (1) a kívánt tulajdonság nélkül legfeljebb $M$ elem választható ki, és (2) egy konkrét $M$ elemű választás valóban el is kerüli a tulajdonságot. Ekkor a keresett minimum pontosan $M + 1$.
- **Komplementer (maradék) vizsgálat.** Ha egy dobozból $h$ elemet húzunk ki, a bent maradó és a kihúzott elemek együttesen adják ki az eredeti készletet; egy szín akkor „marad biztosan”, ha a kihúzottak száma kisebb az adott szín darabszámánál.
- **Geometriai skatulyaelv.** Pontok, szakaszok vagy egyenesek halmazán a tartományt (négyzetet, hatszöget, kockát, körcikket) olyan egybevágó kis részekre (skatulyákra) bontjuk, amelyek átmérője (két pont lehetséges legnagyobb távolsága) kisebb vagy egyenlő a kívánt távolságkorlátnál.
- **Maradékosztályok és összeg-/különbségfeltételek.** Két egész szám különbsége pontosan akkor osztható $m$-mel, ha ugyanaz az $m$-es maradékuk ($m$ skatulya). Összegük akkor osztható $m$-mel, ha maradékaik összege $0$ vagy $m$, így az ellentett maradékpárok alkotják a skatulyákat.

---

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

Először az $5$ kihúzott állatra vonatkozó $A, B, C, D$ állításokat elemezzük. Mivel $3$ nyúl és $5$ galamb van a cilinderben, $5$ állat kihúzásával előfordulhat az „$5$ galamb, $0$ nyúl” eset is:
- **$A$ (nem igaz biztosan):** Ha mind az $5$ kihúzott állat galamb, akkor egyetlen nyulat sem húzott ki ($0 < 2$).
- **$B$ (biztosan igaz):** Mivel összesen csak $3$ nyúl van, az $5$ kihúzott állat között legfeljebb $3$ lehet nyúl, így legalább $5 - 3 = 2$ biztosan galamb!
- **$C$ (biztosan igaz):** Csak $2$ állatfajta (nyúl, galamb) van, és $5 \ge 3$ állatot húztunk ki (sőt már $B$ teljesülése is azonnal maga után vonja $C$-t).
- **$D$ (biztosan igaz):** Mivel a $B$ szerint legalább $2$ galamb van közöttük, természetesen legalább $1$ galamb is van (és még $3$ nyúl mellett is marad legalább $5 - 3 = 2 \ge 1$ galamb).

Összefoglalva az első kérdésre: a $B$, $C$ és $D$ állítás igaz biztosan.

Most válaszoljunk az **a)–g)** kérdésekre!

- **a) A cilinderben maradt $3$ állatról:**
  Összesen $3 + 5 = 8$ állat volt, ebből $5$-öt kihúztunk, így $3$ állat maradt bent. Mivel a galambokból $5$ van, és $5$ kihúzás esetén akár mind az $5$ galambot is kihúzhattuk, akár $3$ nyulat is maradhatott bent, továbbá $3$ galamb is maradhatott bent (ha $3$ nyulat és $2$ galambot húztunk ki). Ebből az is látszik, hogy a bent maradt $3$ állatról nem garantálható sem nyúl, sem galamb megléte — viszont mivel csak $2$ állatfajta létezik és $3 > 2$ állat maradt bent, a skatulyaelv alapján **a cilinderben maradt $3$ állat között is biztosan van két egyforma fajtájú**.
  *(További pontos leltár: ha $r \in \{0,1,2,3\}$ nyúl jött ki, akkor $3-r$ nyúl és $r$ galamb maradt bent — vagyis a bent maradt nyulak száma megegyezik azzal, hogy hány galamb maradt ki a húzásból, azaz pontosan a maradt $3$ állat fajonkénti eloszlása $(3-r, r)$ valamilyen $0 \le r \le 3$-ra.)*

- **b) Hogy $A$ („van két nyúl”) biztosan igaz legyen:**
  A legrosszabb esetben először kihúzzuk az összes galambot ($5$ db), majd még csak $1$ nyulat ($5 + 1 = 6$ húzás után még csak $1$ nyúl van). A következő állat már garantáltan a második nyúl lesz, tehát **$5 + 2 = 7$** állatot kell kihúzni.

- **c) Hogy $B$ („van két galamb”) biztosan igaz legyen:**
  A legrosszabb esetben először kihúzzuk az összes nyulat ($3$ db), és még $1$ galambot ($4$ húzásnál még csak $1$ galamb van). A következő már biztosan a második galamb, tehát **$3 + 2 = 5$** állatot kell kihúzni.

- **d) Hogy $C$ („van két egyforma fajtájú”) biztosan igaz legyen:**
  A fajták alkotják a $2$ skatulyát (nyúl, galamb). $2$ húzással még lehet $1$ nyúl és $1$ galamb, de $3$ húzás már biztosan ismétlődést ad. Így **$2 + 1 = 3$** állatot kell kihúzni.

- **e) Hogy $D$ („van galamb”) biztosan igaz legyen:**
  A legrosszabb esetben az összes nyulat kihúzzuk először ($3$ db), és ezután a következő már csak galamb lehet. Így **$3 + 1 = 4$** állatot kell kihúzni.

- **f) Hogy $A$ ÉS $B$ egyaránt biztosan igaz legyen:**
  Ahhoz, hogy egy $n$ darabos húzás *minden* lehetséges kimenetelében igaz legyen egyszerre $A$ és $B$, annak kell teljesülnie, hogy $n$ elég nagy legyen $A$-hoz *is* (legalább $7$), és $B$-hez *is* (legalább $5$). Tehát $n = \max(7, 5) = \mathbf{7}$.
  *(Ellenőrzés: $6$ állatnál az „$1$ nyúl, $5$ galamb” húzásban $A$ sérül; $7$ állatnál a maradék $1$ állat legfeljebb $1$ nyúl és legfeljebb $1$ galamb, így bent maradhat legfeljebb $1$ az egyikből, tehát kijön legalább $3-1=2$ nyúl és legalább $5-1=4 \ge 2$ galamb.)*

- **g) Hogy $A$ VAGY $D$ biztosan igaz legyen:**
  Vizsgáljuk meg, mikor **hamis** az „$A$ vagy $D$” állítás! Ez pontosan akkor fordul elő, ha $A$ is hamis ($< 2$ nyúl) **és** $D$ is hamis ($0$ galamb). Mivel $0$ galamb mellett a kihúzott állatok mind nyulak, és $< 2$ nyúl van köztük, legfeljebb **$1$ nyulat** tudunk úgy kihúzni, hogy sem $A$, sem $D$ ne teljesüljön! Ha már legalább **$2$ állatot** húzunk ki, akkor vagy van köztük galamb ($D$ igaz), vagy mindkettő nyúl ($A$ igaz). Tehát elég **$2$** állatot kihúzni!

::: elmelet
**Elméleti háttér — logikai műveletek a legrosszabb eset elvével.** Gyakori vizsgacsapda a „vagy” ($A \lor D$) és az „és” ($A \land B$) feltételek összekeverése:
- Egy **konjunkció** ($A \land B$) garantált teljesüléséhez az *összes* feltételt egyenként el kell rontani tudni, ezért a szükséges minimum a két korlát **maximuma**: $\max(n_A, n_B)$.
- Egy **diszjunkció** ($A \lor D$) megdöntéséhez a tagadását, vagyis $\neg A \land \neg D$-t kell maximalizálni! Így ez gyakran sokkal kisebb lehet, mint $\min(n_A, n_D)$: itt $\min(n_A, n_D) = \min(7, 4) = 4$, mégis már **$2$ húzás** elég, mert a legrosszabb esetek ($5$ galamb és $0$ nyúl, illetve $3$ nyúl és $0$ galamb) nem egyeztethetők össze $2$ vagy több állatnál!
:::

---

## 2. feladat

Az osztály $33$ tanulója közül idegen nyelvként $15$ angolt tanul, $13$ németet és $5$ franciát. Melyik idegen nyelvi csoportról mondhatjuk el, hogy biztosan van a csoportban legalább két olyan tanuló, akik ugyanabban a hónapban születtek?

**Megoldás.**

Mivel egy évben $12$ hónap van, a születési hónapok adják a **$k = 12$ skatulyát**, egy-egy nyelvi csoport tanulói pedig az objektumokat (golyókat). A skatulyaelv szerint egy $N$ fős csoportban pontosan akkor garantálható két azonos hónapban született tanuló, ha $N > 12$ (azaz $N \ge 13$):
- **Angol csoport ($N = 15$):** Mivel $15 > 12$, az általánosított skatulyaelv szerint legalább $\lceil 15/12 \rceil = 2$ tanuló születési hónapja biztosan megegyezik.
- **Német csoport ($N = 13$):** Mivel $13 > 12$, itt is biztosan akad legalább $\lceil 13/12 \rceil = 2$ azonos hónapban született tanuló.
- **Francia csoport ($N = 5$):** Mivel $5 \le 12$, **nem biztos**, hiszen az $5$ diák születhetett akár $5$ különböző hónapban (például januárban, februárban, márciusban, áprilisban és májusban).

**Válasz:** Az **angol** és a **német** nyelvi csoportról mondhatjuk el biztosan.

::: elmelet
**Elméleti háttér — az éles határ ($k+1$ vs. $k$).** A Dirichlet-elv élességét itt a német és a francia csoport összehasonlítása mutatja: $12$ hónap esetén $N = 13$ a legkisebb létszám, amely már kierőszakolja az egybeesést, míg bármely $N \le 12$ létszám esetén létezik injektív hozzárendelés a diákok halmazából a $12$ hónap halmazába.
:::

---

## 3. feladat

Egy osztály $33$ tanulója megírta a magyardolgozatot, amelyet az $1$–$5$ jegyekkel értékeltek. Mutassuk meg, hogy van köztük $7$ olyan tanuló, akik ugyanolyan jegyet kaptak.

**Megoldás.**

A skatulyák az $5$ lehetséges érdemjegy ($\{1, 2, 3, 4, 5\}$, így $k = 5$), a golyók pedig a $33$ tanuló dolgozatai ($N = 33$).

Tegyük fel indirekt módon, hogy minden érdemjegyből legfeljebb $6$ darab született! Ekkor a dolgozatok összlétszáma legfeljebb
$$5 \cdot 6 = 30$$
lehetne, ami ellentmond annak, hogy $33 > 30$ dolgozatot írtak.

Ezért legalább az egyik érdemjegyből több mint $6$, azaz **legalább $7$ tanuló** kapott ugyanolyan jegyet. (Képlettel: $\lceil 33/5 \rceil = 7$.) $\blacksquare$

::: elmelet
**Elméleti háttér — miért indirekt az általánosított skatulyaelv bizonyítása?** Az általánosított skatulyaelv ($N$ objektum, $k$ skatulya $\implies$ van legalább $\lceil N/k \rceil$ elemet tartalmazó skatulya) minden esetben egy egyszerű átlagbecslésen alapul: ha a maximum $M < N/k$ volna, az átlaguk is $< N/k$, tehát az összeg $< k \cdot (N/k) = N$ volna, ami lehetetlen. Így egyben azt is látjuk, hogy a $33$-as létszámnál már $31$ tanuló is garantálja a $7$ egyforma jegyet ($\lceil 31/5 \rceil = 7$).
:::

---

## 4. feladat

Egy iskolában van $52$ tanár, illetve $745$ diák, akik $20$ osztályba járnak. A következő állítások közül melyik igaz rájuk?

- $A$: Biztosan van két olyan diák, akiknek ugyanazon a napon van a születésnapjuk.
- $B$: Biztosan van olyan osztály, amelybe legalább $38$ tanuló jár.
- $C$: Biztosan van olyan diák, amelyik ugyanazon a napon született, mint valamelyik tanár.
- $D$: Az év minden napján valamelyik diáknak születésnapja van.
- $E$: Biztosan van olyan hónapja az évnek, amikor legalább $5$ tanárnak van születésnapja.

**Megoldás.**

Vizsgáljuk meg sorban mind az öt állítást! (Ügyeljünk arra, hogy egy év legfeljebb $366$ napból állhat, a szökőnapot is beleszámítva!)

- **$A$: IGAZ.** Egy évben legfeljebb $366$ különböző naptári nap van (skatulyák). Mivel $745 > 366$ (sőt $745 = 2 \cdot 366 + 13 > 2 \cdot 366$, tehát már $3$ azonos napon született diák is biztosan van!), biztosan akad legalább két olyan diák, akiknek ugyanazon a napon van a születésnapjuk.
- **$B$: IGAZ.** A $745$ diák oszlik el a $20$ osztályban. Ha minden osztályba legfeljebb $37$ diák járna, akkor az iskola összlétszáma legfeljebb $20 \cdot 37 = 740$ fő volna. Mivel $745 > 740$, legalább az egyik osztályba legalább $38$ tanuló jár ($\lceil 745/20 \rceil = 38$).
- **$C$: HAMIS.** Elképzelhető (ellenpélda), hogy mind az $52$ tanár január $1$-jén, míg mind a $745$ diák január $2$-án született; ekkor nincs közös születésnap tanár és diák között. (A skatulyaelv csak *azonos fajta* dolgok ismétlődését tudja kikényszeríteni, két különböző halmaz metszetét önmagában nem.)
- **$D$: HAMIS.** Annak ellenére, hogy $745 > 366$, semmi nem tiltja, hogy az összes diák ugyanazon az egy napon (például május $1$-jén) vagy csak néhány kiválasztott napon szülessen; ekkor az év többi napján egyetlen diáknak sincs születésnapja.
- **$E$: IGAZ.** Az $52$ tanár születési hónapja a $12$ hónap (skatulyák) egyikébe esik. Ha minden hónapra legfeljebb $4$ tanár jutna, összesen legfeljebb $12 \cdot 4 = 48$ tanár lenne. Mivel $52 > 48$, van olyan hónap, amelyben legalább $5$ tanárnak van születésnapja ($\lceil 52/12 \rceil = 5$).

**Válasz:** Az **$A$**, a **$B$** és az **$E$** állítás igaz biztosan.

::: elmelet
**Elméleti háttér — az „üres skatulya” csapdája.** Gyakori tévedés ($D$ állítás), hogy ha több objektumunk van, mint skatulyánk ($N > k$), akkor *minden* skatulyába jut legalább egy objektum. Ez természetesen hamis: a skatulyaelv csak *legalább egy* teli (vagy túlcsorduló) skatulyát garantál, a tömörülés miatt viszont a többi skatulya akár teljesen üresen is maradhat! Ugyanígy a $C$ állításnál a szétválasztott két populáció különböző skatulyákba gyűjthető.
:::

---

## 5. feladat

Egy dobozban háromféle golyó van: $14$ piros, $17$ kék és $21$ zöld. Legkevesebb hány golyót kell visszatevés nélkül véletlenszerűen kihúzni, hogy a kihúzott golyók között legyen:

a) legalább kettő azonos színű;

b) mindhárom színből legalább egy;

c) legalább két zöld;

d) legalább két piros?

**Megoldás.**

Minden részfeladatban a *legrosszabb lehetséges húzási sorozatot* (amely a lehető legtovább elkerüli a célt) keressük meg, majd hozzáadunk $1$-et!

- **a) Legalább kettő azonos színű:**
  A $3$ szín jelenti a $3$ skatulyát. Minden színből legfeljebb $1$ darabot tudunk kihúzni ütközés nélkül (pl. $1$ piros, $1$ kék, $1$ zöld = $3$ golyó). A következő golyó már biztosan megismétel egy korábbi színt, ezért
  $$3 + 1 = \mathbf{4} \text{ golyó}.$$

- **b) Mindhárom színből legalább egy:**
  A célt úgy kerülhetjük el a legtovább, ha a *két legtöbb darabot tartalmazó* színt teljesen kiürítjük, mielőtt a harmadik (legkisebb létszámú, piros) színből húznánk. A legrosszabb sorozat így a $21$ zöld és a $17$ kék golyó, vagyis $21 + 17 = 38$ golyó. A következő már biztosan piros lesz:
  $$21 + 17 + 1 = \mathbf{39} \text{ golyó}.$$

- **c) Legalább két zöld:**
  A célt úgy kerülhetjük el a legtovább, ha először kihúzzuk az összes nem-zöld golyót ($14$ piros $+$ $17$ kék $= 31$ db), majd $1$ darab zöldet ($32$ db). A következő már garantáltan a második zöld golyó lesz:
  $$(14 + 17) + 2 = 31 + 2 = \mathbf{33} \text{ golyó}.$$

- **d) Legalább két piros:**
  Hasonlóan: a legrosszabb esetben az összes nem-piros golyó kijön először ($17$ kék $+$ $21$ zöld $= 38$ db), és még $1$ piros ($39$ db), így a második piroshoz
  $$(17 + 21) + 2 = 38 + 2 = \mathbf{40} \text{ golyó}$$
  szükséges.

::: elmelet
**Elméleti háttér — szimmetrikus vs. név szerint rögzített feltételek.** Érdemes összevetni a **b)** és a **c)–d)** pontokat:
- A *„legalább kettő azonos színű”* ($4$) szimmetrikus feltétel: bármelyik szín nyerhet, így csak a színek számától függ.
- A *„legalább egy mindegyikből”* ($39$) kényszerít a *legritkább* szín megjelenésére, ezért a többi szín összlétszámát ($21+17$) kell áttörni.
- A *„legalább $m$ darab egy adott $S$ színből”* ($m \le |S|$) feltétel képlete általánosan: $(\text{összes nem-}S\text{ golyó}) + m$.
:::

---

## 6. feladat

Egy dobozban háromféle golyó van: $4$ piros, $7$ kék és $11$ zöld. Visszatevés nélkül, véletlenszerűen kivettünk $5$ golyót. A következő állítások közül melyek igazak biztosan a dobozban maradt golyókra?

- $A$: Nincsen köztük piros golyó.
- $B$: Mindhárom színből maradt.
- $C$: Maradt kék golyó.
- $D$: Legalább kétféle színű golyó maradt.

**Megoldás.**

A dobozban eredetileg $4 + 7 + 11 = 22$ golyó volt; $5$ golyó kivétele után **$17$ golyó maradt** a dobozban. Vizsgáljuk meg egyenként a maradék golyókra vonatkozó állításokat:

- **$A$ (HAMIS — nem biztos):** Előfordulhat, hogy például $5$ zöld golyót vettünk ki; ekkor mind a $4$ piros golyó a dobozban maradt. (Másrészt ha $4$ pirosat és $1$ kéket vettünk ki, akkor valóban nem maradt piros — tehát sem az nem biztos, hogy maradt piros, sem az, hogy nem maradt.)
- **$B$ (HAMIS — nem biztos):** Ha például mind a $4$ piros golyót és $1$ zöld golyót vettünk ki (összesen $5$ golyó), akkor a dobozban nem maradt piros golyó, vagyis nem maradt mindhárom színből.
- **$C$ (IGAZ — biztosan teljesül):** Eredetileg $7$ kék golyó volt a dobozban, és összesen csak $5$ golyót húztunk ki. Legfeljebb $5$ kék golyót vehettünk ki, ezért legalább $7 - 5 = 2 \ge 1$ kék golyó biztosan maradt a dobozban.
- **$D$ (IGAZ — biztosan teljesül):** Egyrészt $C$ alapján maradt kék golyó, és hasonlóan az eredeti $11$ zöldből legalább $11 - 5 = 6$ zöld is biztosan maradt — tehát mindkét színből van bent! (Skatulyaelvvel is: $17$ golyó maradt bent, és még a leggyakoribb színből, a zöldből is csak $11 < 17$ létezik, így a $17$ bent maradt golyó nem származhat egyetlen színből.)

**Válasz:** A **$C$** és a **$D$** állítás igaz biztosan.

::: elmelet
**Elméleti háttér — az „elég kevés kivétel” komplementer elve.** Ha $N$ golyóból $h$-t veszünk ki, egy adott szín akkor és csak akkor marad biztosan a dobozban, ha eredeti darabszáma szigorúan nagyobb $h$-nál ($> h$). A maradékban található színek száma legalább $2$, ha a bent maradó $N - h$ szám nagyobb, mint bármely egyetlen szín eredeti darabszáma.
:::

---

## 7. feladat

a) Gabi fiókjában nagy összevisszaságban $5$ pár különböző kesztyű van (a balkezes kesztyű különbözik a jobbkezestől). Legkevesebb hány kesztyűt kell odafigyelés nélkül kirántania, hogy a kivett kesztyűk között biztosan legyen egy összeillő pár?

b) Zsuzsi fiókjában nagy összevisszaságban $5$ pár egyforma kesztyű van (a balkezes kesztyű különbözik a jobbkezestől). Legkevesebb hány kesztyűt kell odafigyelés nélkül kirántania, hogy a kivett kesztyűk között biztosan legyen egy összeillő pár?

**Megoldás.**

Mindkét fiókban $5 \cdot 2 = 10$ kesztyű ($5$ balkezes és $5$ jobbkezes) van, de a párt alkotás feltétele teljesen más!

- **a) $5$ pár különböző kesztyű:**
  Mivel a párok különböző mintájúak/színűek (pl. $1., 2., 3., 4., 5.$ típus), egy összeillő párhoz **ugyanazon típusnak** a jobb és a bal darabja is kell. A $5$ pár képezi tehát az **$5$ skatulyát**.
  - $5$ húzással még elkerülhető a pár: kivehetjük mind az $5$ típus *jobbkezes* kesztyűjét (vagy vegyesen minden típusból $1$-et, összesen $5$-öt).
  - A **$6.$ kesztyű** szükségképpen egy már korábban kihúzott típus másik (azaz párba illő) darabja lesz, hiszen mind az $5$ párnak már van egy tagja a kezünkben!
  Így legkevesebb **$5 + 1 = 6$** kesztyűt kell kivenni.

- **b) $5$ pár egyforma kesztyű:**
  Mivel mind az $5$ pár teljesen egyforma, **bármely balkezes kesztyű összeillik bármely jobbkezessel**! Itt tehát csak az a cél, hogy legyen legalább egy balkezes és legalább egy jobbkezes darabunk.
  - A legrosszabb esetben egymás után kihúzzuk egyazon oldal összes kesztyűjét, például mind az $5$ balkezest ($5$ húzás után még nincs pár).
  - A **$6.$ kesztyű** már garantáltan jobbkezes lesz, így kialakul az összeillő pár!
  Így itt is legkevesebb **$5 + 1 = 6$** kesztyűt kell kivenni.

::: elmelet
**Elméleti háttér — azonos végeredmény két teljesen eltérő mechanizmusból.** Bár mindkét részfeladat eredménye $6$, általános $n$ pár kesztyű esetén az **a)** és a **b)** feladat válasza egyáltalán nem mindig egyezik meg — az $n = 5$ véletlen egybeesés helyett valójában *ugyanarra a képletre* jutnak:
- **a)** esetben az $n$ pár alkotja az $n$ skatulyát, így mindig **$n + 1$** kesztyű kell (azonos a zoknis feladattal).
- **b)** esetben a *kéz* (bal vs. jobb) a $2$ skatulya, és egyikben sem szeretnénk maradni, tehát egy teljes skatulya kiürítése után **$n + 1$** kesztyű kell.
Bár $n$-re véletlenül mindkettő $n + 1$, a *legrosszabb eset* teljesen más: **a)**-ban $5$ különböző bal kesztyű, **b)**-ben $5$ egyforma bal kesztyű okozza a holtpontot — sőt **a)**-ban ha kiveszünk $6$-ot, akkor akár *bal és jobb különböző típusból* nem jön ki, míg **b)**-ben *két azonos kezű egyforma* már $3$-ra meglenne, itt viszont kifejezetten ellentétes kezű kell!
:::

---

## 8. feladat

Egy ládában négyfajta alma van, minden fajtából egyenlő mennyiségű, összesen $100$ darab. Hány almát kell bekötött szemmel kivenni, hogy valamelyik fajtából legalább $10$ alma biztosan legyen? Hány almát kell bekötött szemmel kivenni, hogy mindegyik fajtából legalább $1$ alma biztosan legyen?

**Megoldás.**

A $4$ fajta alma egyenlő mennyiségben van jelen, ezért mindegyik fajtából $100 / 4 = \mathbf{25}$ darab van a ládában.

1. **Valamelyik fajtából legalább $10$ alma legyen:**
   A $4$ fajta alkotja a $4$ skatulyát. A legrosszabb esetben minden fajtából pontosan $9$-$9$ darabot húzunk ki, ami összesen $4 \cdot 9 = 36$ alma, és még egyik fajtából sincs $10$. A következő alma már valamelyik fajta $10.$ darabja lesz:
   $$4 \cdot 9 + 1 = \mathbf{37} \text{ alma}.$$

2. **Mindegyik fajtából legalább $1$ alma legyen:**
   A célt úgy kerülhetjük el a legtovább, ha kivesszük $3$ fajta összes almáját ($3 \cdot 25 = 75$ alma), mielőtt a $4.$ fajtából egyetlen darabot is húznánk. A következő alma szükségképpen a $4.$ fajtából való lesz:
   $$3 \cdot 25 + 1 = \mathbf{76} \text{ alma}.$$

::: elmelet
**Elméleti háttér — azonos eloszlású készletek szélső értékei.** Ha $k$ fajta elem mindegyikéből $m$ darab áll rendelkezésre ($N = k \cdot m$), akkor:
- Valamely fajtából $r \le m$ darab biztos eléréséhez $k(r - 1) + 1$ húzás szükséges (az általánosított skatulyaelv inverze).
- Minden fajtából legalább $1$ darab eléréséhez $(k - 1)m + 1$ húzás szükséges (a komplementer legrosszabb eset).
:::

---

## 9. feladat

Egy sötét szobában egy fiókban $12$ piros és $12$ kék zokni van.

a) Legkevesebb hány zoknit kell kivennem a fiókból ahhoz, hogy biztosan legyen legalább két azonos színű zokni köztük?

b) Legkevesebb hány zoknit kell kivennem, hogy biztosan legyen köztük két piros zokni?

**Megoldás.**

- **a) Legalább két azonos színű zokni:**
  Csak $2$ szín (piros és kék — ez a $2$ skatulya) létezik. $2$ zokni lehet $1$ piros és $1$ kék, a $3.$ zokni azonban már biztosan párba áll valamelyikkel. Tehát **$2 + 1 = 3$** zokni. *(Figyeljük meg: ez független attól, hogy $12$-$12$ vagy $1000$-$1000$ zokni van a fiókban, amíg legalább egy pár létezik.)*

- **b) Legalább két piros zokni:**
  Itt egy konkrét szín ($piros$) van előírva. A legrosszabb esetben először kihúzzuk az összes nem-piros (azaz az összes $12$ kék) zoknit, majd még $1$ pirosat ($13$ zokni után is még csak $1$ pirosunk van). A következő már garantáltan a második piros lesz, így **$12 + 2 = 14$** zoknit kell kivenni.

::: elmelet
**Elméleti háttér — színfüggetlen vs. színhez kötött kérdés.** Az a) és b) pont klasszikus példája annak, hogyan változtatja meg egyetlen jelző a feladat természetét: a) tiszta skatulyaelv ($k + 1 = 3$), amelyben $12$ szerepe csupán annyi, hogy $12 \ge 2$ miatt létezzen két egyforma; b) viszont az ellenfél maximális elkerülő stratégiájára épül, és közvetlenül a másik szín $12$-es darabszámát használja fel.
:::

---

## 10. feladat

Tegyük fel, hogy valahány kék és valahány piros zokni van egy fiókban, és tudjuk, hogy legalább annyi zoknit kell kivennem ahhoz, hogy biztosan legyen egy pár egyforma színű zoknim, mint amennyit ahhoz kell minimálisan kivenni, hogy biztosan legyen két különböző színű zoknim. Hány zokni van a fiókban?

**Megoldás.**

Jelölje $k$ a kék, $p$ a piros zoknik számát a fiókban! A feladat feltétele csak akkor értelmes, ha mindkét esemény lehetséges a fiókból, azaz:
- létezik legalább egy pár különböző színű zokni $\implies k \ge 1$ és $p \ge 1$;
- létezik legalább egy pár egyforma színű zokni $\implies \max(k, p) \ge 2$.

Most számoljuk ki mindkét minimális húzásszámot $k$ és $p$ függvényében:
1. **Egy pár egyforma színű zoknihoz:** Mivel $2$ szín van és $\max(k, p) \ge 2$, pontosan **$3$** zoknit kell kivenni ($2$ lehet $1$ kék $+$ $1$ piros, $3$-ból kettő biztosan azonos színű).
2. **Két különböző színű zoknihoz:** A legrosszabb esetben kihúzzuk a gyakoribb szín összes darabját, majd még $1$ darabot a másik színből, így pontosan **$\max(k, p) + 1$** zoknit kell kivenni.

A feladat feltétele szerint az első szám legalább akkora, mint a második:
$$3 \ge \max(k, p) + 1 \implies \max(k, p) \le 2.$$

Mivel másrészt $\max(k, p) \ge 2$ szükséges az egyforma színű pár meglétéhez, ezért szükségképpen **$\max(k, p) = 2$** (tehát mindkét minimális húzásszám pontosan $3$). A kevesebb darabszámú szín értéke pedig $\min(k, p) \ge 1$ miatt csak $1$ vagy $2$ lehet:
- $(k, p) \in \{(2, 1), (1, 2)\}$: összesen $2 + 1 = \mathbf{3}$ zokni van a fiókban;
- $(k, p) = (2, 2)$: összesen $2 + 2 = \mathbf{4}$ zokni van a fiókban.

**Válasz:** A fiókban **$3$ vagy $4$ zokni** van (egyik színből $2$, a másikból $1$ vagy $2$).

::: elmelet
**Elméleti háttér — fordított skatulyaelvi feladatok.** Amikor nem a húzásszámot kérdezik, hanem a húzásszámokra vonatkozó egyenlőtlenségből kell a készlet méretét visszafejteni, kulcsfontosságú először ellenőrizni a *létezési feltételeket* ($k, p \ge 1$ és $\max(k,p) \ge 2$), különben olyan hamis megoldások is becsúszhatnának, mint $k=1, p=1$ (ahol nem is létezik egyforma pár!).
:::

---

## 11. feladat

Egy lemezre írjunk „$1$”-t, két lemezre „$2$”-t, háromra „$3$”-t, és így tovább, harmincra „$30$”-at. Tegyük a lemezeket egy dobozba, ebből húzunk véletlenszerűen lemezeket anélkül, hogy visszatennénk. Legkevesebb hány lemezt kell kihúzni ahhoz, hogy biztosan legyen legalább $10$ lemez, amelyre ugyanaz a szám van írva?

**Megoldás.**

Határozzuk meg, **legfeljebb hány lemezt** tudunk úgy kihúzni, hogy *egyetlen számból se* jöjjön össze $10$ darab!

Az $i$ számot hordozó lemezek képezik a $30$ skatulyát ($i = 1, 2, \dots, 30$), ahol az $i$-edik skatulyában összesen $i$ darab lemez van. Minden skatulyából legfeljebb $9$ darabot választhatunk — természetesen ha egy skatulyában kevesebb mint $10$ lemez van, akkor abból *az összeset* ($i$ darabot) kihúzhatjuk veszélytelenül:
- Az $1 \le i \le 9$ számoknál $i < 10$, így mindegyiket teljes egészében kivehetjük:
  $$1 + 2 + \dots + 9 = \frac{9 \cdot 10}{2} = 45 \text{ lemez}.$$
- A $10 \le i \le 30$ számoknál ($30 - 9 = 21$ féle szám van) mindegyikből legfeljebb $9$ darabot vehetünk ki anélkül, hogy elérnénk a $10$-et:
  $$21 \cdot 9 = 189 \text{ lemez}.$$

A két halmaz uniójaként legfeljebb
$$45 + 189 = 234 \text{ lemez}$$
húzható ki $10$ egyforma nélkül (és ez pontosan ennyi példánnyal el is érhető). A következő, $235.$ lemez szükségképpen az egyik $i \ge 10$ számú csoport $10.$ darabja lesz!

**Válasz:** Legkevesebb **$235$** lemezt kell kihúzni.

::: elmelet
**Elméleti háttér — inhomogén kapacitású skatulyák.** Ha a skatulyák mérete eltérő ($c_1, c_2, \dots, c_k$) és a cél bármelyik skatulyában legalább $r$ elem összegyűjtése, akkor a maximális elkerülő mennyiség minden skatulyából $\min(c_i, r - 1)$ elem kivételével adódik:
$$n_{\min} = 1 + \sum_{i=1}^k \min(c_i, r - 1).$$
*(Természetesen a feladat csak akkor értelmes, ha legalább egy skatulyára $c_i \ge r$.)*
:::

---

## 12. feladat

Egy bálon $100$ ember vesz részt, mindegyikük vagy szőke, vagy barna hajú. Tetszőlegesen helyezkednek el négy teremben. Keressük azt a legnagyobb $n$-t, amelyre biztosan találunk olyan termet, amelyben van $n$ ember, akiknek egyforma a hajszíne.

**Megoldás.**

Minden vendég egyedülálló módon hozzárendelhető egy $(\text{terem}, \text{hajszín})$ párhoz. Mivel $4$ terem és $2$ hajszín van, a lehetséges párok száma:
$$k = 4 \cdot 2 = 8 \text{ (skatulya)}.$$

1. **Alsó becslés ($n \ge 13$):** Ha minden $(\text{terem}, \text{hajszín})$ kategóriába legfeljebb $12$ ember tartozna, akkor a bálozók összlétszáma legfeljebb $8 \cdot 12 = 96$ lenne. Mivel azonban $100 > 96$ résztvevő van (pontosabban $100 = 8 \cdot 12 + 4$), az általánosított skatulyaelv alapján biztosan akad legalább egy teremben olyan hajszín, amelyet legalább $\lceil 100/8 \rceil = \mathbf{13}$ ember képvisel.
2. **Felső becslés ($n \le 13$, vagyis az élesség igazolása):** Mutassunk konkrét elrendezést, amelyben sehol sincs $14$ azonos hajszínű ember! Osszuk el a $100$ embert egyenletesen a $4$ terembe (termenként $25$ fővel) úgy, hogy minden teremben pontosan **$13$ szőke és $12$ barna hajú** vendég tartózkodjon ($4 \cdot (13 + 12) = 100$). Ebben az elrendezésben minden teremben minden hajszínből legfeljebb $13$ ember van, tehát $n = 14$ már nem garantálható.

**Válasz:** A keresett legnagyobb szám **$n = 13$**.

::: elmelet
**Elméleti háttér — összetett (szorzat-típusú) skatulyák.** Gyakran az objektumok két vagy több független tulajdonsága (itt: terem $\times$ hajszín) határozza meg közösen a skatulyákat. A skatulyák száma ilyenkor a Descartes-szorzat mérete: $|A \times B| = |A| \cdot |B|$. Ha még az sem biztos, hogyan oszlanak el az egyes termek között a vendégek vagy mekkora a szőke/barna arány, a garantált maximum mindig a $\lceil N / (|A|\cdot|B|) \rceil$ korlát, amelyet a legkiegyenlítettebb felosztás tesz élessé.
:::

---

## 13. feladat

Egy $6\text{ dm}$ oldalú, négyzet alakú céltáblára $10$ lövés érkezik. Mutassuk meg, hogy biztosan van két lövés, amelyek távolsága legfeljebb $3\text{ dm}$.

**Megoldás.**

Osszuk fel a $6\text{ dm} \times 6\text{ dm}$-es négyzetet $3 \times 3 = \mathbf{9}$ darab egybevágó, $2\text{ dm} \times 2\text{ dm}$ oldalú kis négyzetre! (Ha egy lövés két kis négyzet közös határvonalára esik, rendeljük hozzá tetszőlegesen a kettő közül az egyikhez.)

- A $9$ kis négyzet alkotja a $9$ skatulyát, a $10$ lövés pedig a golyókat.
- Mivel $10 > 9$, a skatulyaelv szerint legalább egy $2\text{ dm} \times 2\text{ dm}$-es kis négyzetbe (határát is beleértve) legalább $2$ lövés esik.
- Egy $a$ oldalú zárt négyzet bármely két pontja közötti legnagyobb lehetséges távolság az átló hossza, vagyis $a\sqrt{2}$. Esetünkben $a = 2\text{ dm}$, tehát e két lövés távolsága legfeljebb
  $$\sqrt{2^2 + 2^2} = \sqrt{8} = 2\sqrt{2}\text{ dm} \approx 2{,}828\text{ dm} < 3\text{ dm}.$$

Tehát biztosan van két lövés, amelyek távolsága legfeljebb $3\text{ dm}$! $\blacksquare$

::: elmelet
**Elméleti háttér — négyzetek felosztása átmérő szerint.** Egy $L$ oldalú négyzetet $m \times m = m^2$ darab $L/m$ oldalú részre vágva $m^2 + 1$ pont garantál egy olyan párt, amelynek távolsága legfeljebb $\frac{L\sqrt{2}}{m}$. Érdemes megfigyelni, hogy $m=2$ ($5$ lövés) itt nem lett volna elég jó a $3\text{ dm}$ bizonyításához, mert $3\sqrt{2} \approx 4{,}24 > 3$; viszont $m=3$-ra ($2\sqrt{2} < 3$) pontosan kijön a $9+1=10$ lövéses feltétel! (Egyébként a $10$ még kisebb távolságot, $2\sqrt{2}\text{ dm}$-t is garantál.)
:::

---

## 14. feladat

Egy $40\text{ cm}$ oldalú, szabályos hatszög alakú céltáblára $7$ lövés érkezik. Mutassuk meg, hogy van közöttük legalább két olyan, amelyek egymástól mért távolsága nem nagyobb $40\text{ cm}$-nél.

**Megoldás.**

Húzzuk be a $40\text{ cm}$ oldalú szabályos hatszög három főátlóját! Ezek a hatszöget $6$ darab egybevágó, egyenként $40\text{ cm}$ oldalhosszúságú szabályos háromszögre bontják fel (a belső határvonalakon és a középponton lévő pontokat tetszőlegesen besorolhatjuk valamelyik érintett háromszögbe).

- A $6$ szabályos háromszög alkotja a $6$ skatulyát, a $7$ lövés pedig a golyókat.
- Mivel $7 > 6$, a skatulyaelv alapján legalább egy $40\text{ cm}$ oldalú szabályos háromszögbe legalább $2$ lövés esik.
- Egy $a$ oldalhosszúságú zárt szabályos háromszög bármely két pontjának távolsága legfeljebb $a$ (ezt az összefüggést az alábbi dobozban külön is igazoljuk). Esetünkben $a = 40\text{ cm}$, így e két lövés egymástól mért távolsága biztosan legfeljebb $40\text{ cm}$. $\blacksquare$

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

::: elmelet
**Elméleti háttér — konvex sokszög átmérője és az élesség megjegyzése.**
- **Lemma:** Egy $a$ oldalú szabályos $ABC$ háromszög bármely $P, Q$ pontjának távolsága legfeljebb $a$.
  *Bizonyítás.* Konvex halmazban a távolságfüggvény mindkét változójában konvex (rögzített $P$ körül az $|PQ| \le r$ zárt körlap konvex, tehát ha az $A, B, C$ csúcsok benne vannak, az egész háromszög benne van). Ezért $\max_{Q \in \triangle ABC} |PQ|$ valamelyik $A, B, C$ csúcsban adódik, majd erre ismét konvexitással $\max_{P, Q \in \triangle ABC} |PQ| = \max_{X,Y \in \{A,B,C\}} |XY| = a$. $\blacksquare$
- **Élesség ($6$ lövés nem elég):** Ha a $6$ lövést a hatszög $6$ csúcsába helyezzük, bármely kettő távolsága legalább $40\text{ cm}$ — sőt ha picit „összébb húzni” sem lehet $40$-nél nagyobbra? Vigyázat: $6$ pont elhelyezhető szigorúan $40\text{ cm}$-nél nagyobb távolságokra? A hatszög csúcsaiban pontosan $40\text{ cm}$ a minimális távolság (nem nagyobb), így a feladat „nem nagyobb $40\text{ cm}$-nél” megfogalmazása $7$ lövésre a hatszög közepén plusz $6$ csúcsnál pontosan $40\text{ cm}$ különbséggel élessé válik (ha szigorúan $< 40\text{ cm}$-t kérnénk, a közép + $6$ csúcs elrendezésben minden távolság $\ge 40\text{ cm}$!).
:::

---

## 15. feladat

Az $1$ egység oldalú négyzetbe helyezzünk el $30$ pontot. Igaz-e, hogy mindig található a pontok között $4$ olyan, hogy ezek egy $0{,}25$ sugarú körlappal lefedhetők? (A körlap egy része kívül lehet a négyzeten.)

**Megoldás.**

**Igaz!** Osszuk fel az $1 \times 1$-es négyzetet $3 \times 3 = \mathbf{9}$ darab egybevágó, $\frac{1}{3} \times \frac{1}{3}$ oldalhosszúságú kis négyzetre (a határon lévő pontokat rendeljük tetszőlegesen valamelyik érintett kis négyzethez).

1. **Pontszámbecslés az általánosított skatulyaelvvel:**
   Ha mind a $9$ kis négyzetben legfeljebb $3$ pont volna, akkor összesen legfeljebb $9 \cdot 3 = 27$ pont lehetne a nagy négyzetben. Mivel azonban $30 > 27$ pontunk van ($30 = 9 \cdot 3 + 3$), legalább az egyik $\frac{1}{3} \times \frac{1}{3}$-as kis négyzetbe (határával együtt) biztosan esik legalább $\lceil 30/9 \rceil = \mathbf{4}$ pont! (Sőt már $28$ pont esetén is igaz lenne!)

2. **Lefedhetőség ellenőrzése a körlappal:**
   Egy $\frac{1}{3}$ oldalú kis négyzet köré írt körének középpontja a kis négyzet középpontja, sugara pedig a félátló:
   $$R = \frac{1}{2} \cdot \sqrt{\left(\frac{1}{3}\right)^2 + \left(\frac{1}{3}\right)^2} = \frac{\sqrt{2}}{6}.$$
   Hasonlítsuk össze $R$-et az engedélyezett $0{,}25 = \frac{1}{4}$ sugárral (négyzetre emeléssel, hogy kerekítés nélkül is egzakt legyen):
   $$R^2 = \frac{2}{36} = \frac{1}{18} < \frac{1}{16} = \left(\frac{1}{4}\right)^2 \implies R = \frac{\sqrt{2}}{6} \approx 0{,}2357 < 0{,}25.$$

Mivel az egész $\frac{1}{3} \times \frac{1}{3}$-as kis négyzet benne fekszik a középpontja körüli $R < 0{,}25$ sugarú körlapban, a benne lévő legalább $4$ pont biztosan lefedhető egy $0{,}25$ sugarú körlappal! $\blacksquare$

::: elmelet
**Elméleti háttér — miért volt engedmény, hogy „a körlap egy része kívül lehet”?** Ha a kis négyzet éppen az egységnégyzet egyik sarkánál fekszik, a középpontja körüli $\frac{1}{4}$ sugarú körlap túlnyúlik az egységnégyzet határán (mert a kis négyzet középpontja csak $\frac{1}{6} < \frac{1}{4}$ távolságra van az egységnégyzet két oldalától). A zárójeles megjegyzés nélkül az ilyen sarokban fekvő kis négyzetre is igaz volna, ha a kör középpontját beljebb toljuk? Kipróbálható: a $(0,0)$ csúcs és a $(\frac{1}{3}, \frac{1}{3})$ csúcs távolsága $\frac{\sqrt{2}}{3} \approx 0{,}471 < 0{,}5$, vagyis a kör átmérője nagyobb a kis négyzet átlójánál, így mindenképpen belefér akár külön mozgatással is!
:::

---

## 16. feladat

Adott a síkon $18$ egyenes úgy, hogy nincs köztük két párhuzamos. Igaz-e, hogy mindig van köztük kettő, amelyek által bezárt szög legfeljebb $10^\circ$?

**Megoldás.**

**Igaz!** Toljuk el mind a $18$ egyenest önmagával párhuzamosan úgy, hogy mindannyian átmenjenek egy közös $O$ ponton! Mivel a párhuzamos eltolás megtartja az egyenesek irányát és így az általuk bezárt szöget is, az eredeti egyenesek között pontosan akkor van legfeljebb $10^\circ$-os szögű pár, ha az $O$-n átmenő eltoltak között van.

Mivel eredetileg nem volt köztük két párhuzamos egyenes, az $O$ ponton átmenő $18$ egyenes mind különböző lesz. Ezek az $O$ pont körüli teljes $360^\circ$-ot $36$ szomszédos körcikkre osztják (minden egyenes két szemközti félegyenest ad $O$-ból), vagy egy $O$-n átmenő egyenessel (nem feltétlenül az adottak közül, pontosabban választva $O$ egyik félbevágott egyenesétől indulva $180^\circ$-on) vizsgálva: a körbefordulás során az $1., 2., \dots, 18.$ egymás után következő irányok között $18$ szomszédos hegyes/derékszögű rés keletkezik, amelyek **összege pontosan $180^\circ$** (a $36$ körcikk szögei csúcsszögpárokba állnak, így $2(\alpha_1 + \alpha_2 + \dots + \alpha_{18}) = 360^\circ \implies \alpha_1 + \dots + \alpha_{18} = 180^\circ$).

Ha mind a $18$ szög szigorúan nagyobb volna $10^\circ$-nál, akkor összegük
$$\alpha_1 + \alpha_2 + \dots + \alpha_{18} > 18 \cdot 10^\circ = 180^\circ$$
volna, ami ellentmondás! (A skatulyaelv folytonos változata szerint a $18$ darab szög minimuma $\le \frac{180^\circ}{18} = 10^\circ$.) Tehát biztosan van két egyenes, amelyek bezárt szöge legfeljebb $10^\circ$. $\blacksquare$

::: elmelet
**Elméleti háttér — a folytonos (átlag-) skatulyaelv.** Itt az objektumok már nem diszkrét golyók, hanem egy adott összegű ($S$) mennyiség $k$ részre osztása: $\sum_{i=1}^k \alpha_i = S \implies \min_i \alpha_i \le S/k \le \max_i \alpha_i$. Megfogalmazhatjuk diszkrét skatulyaelvvel is: osszuk a $180^\circ$-os félsíkot $18$ darab egyenlő, $10^\circ$-os tartományra (ha két egyenes ugyanazon félsík-tartományba vagy szomszédosakba esik, egy tartományon belül két egyenes szöge $\le 10^\circ$, kivéve hogy egy tartományba $17$ is elég lenne a garantált egyezéshez, hiszen $18$ irányból kettő a $18$-ban épp ha minden rekeszben van egy — például $5^\circ, 15^\circ, \dots, 175^\circ$ mind külön rekeszben van, mégis szomszédosak szöge $10^\circ$!). Ezért szebb itt a szomszédos körcikkek összegéből dolgozni: ez azonnal kiadja a pontos $180^\circ / 18 = 10^\circ$ korlátot!
:::

---

## 17*. feladat

Egy téglalapot $13$ egyenes metsz úgy, hogy mindegyik egyenes két olyan négyszögre bontja a téglalapot, amelyek területének aránya $1 : 5$. Mutassuk meg, hogy ekkor van $4$ olyan egyenes, amelyek egy pontban metszik egymást.

**Megoldás.**

Helyezzük el a téglalapot a koordináta-rendszerbe a $[0, a] \times [0, b]$ tartományra ($a, b > 0$). Ahhoz, hogy egy egyenes a téglalapot **két négyszögre** vágja szét, szükségképpen a téglalap két *szemközti* oldalát kell metszenie (ha két szomszédos oldalt metszene, az egyik rész háromszög, a másik ötszög volna; ha pedig csúcson menne át, legalább az egyik rész háromszög volna).

Így minden szóban forgó egyenes két eset valamelyikébe tartozik:
- **1. eset (a vízszintes $y = 0$ és $y = b$ oldalakat metszi):**
  Legyenek a metszéspontok $x$-koordinátái $x_1 \in (0, a)$ és $x_2 \in (0, a)$. Ekkor az egyenes két derékszögű trapézra bontja a téglalapot, amelyek magassága egyaránt $b$, területe pedig:
  $$T_1 = b \cdot \frac{x_1 + x_2}{2}, \qquad T_2 = b \cdot \frac{(a - x_1) + (a - x_2)}{2} = b \cdot \left(a - \frac{x_1 + x_2}{2}\right).$$
  Legyen a két metszéspont közti szakasz felezőpontjának $x$-koordinátája $x_m = \frac{x_1 + x_2}{2}$, $y$-koordinátája pedig nyilván $\frac{b}{2}$. Mivel a teljes terület $T = ab$, a $T_1 : T_2 = 1 : 5$ vagy $5 : 1$ arány pontosan akkor teljesül, ha $T_1 = \frac{1}{6}ab$ vagy $T_1 = \frac{5}{6}ab$, vagyis ha
  $$x_m = \frac{1}{6}a \quad \text{vagy} \quad x_m = \frac{5}{6}a.$$
  Mivel a metsző egyenes tartalmazza a szakasz $(x_m, b/2)$ felezőpontját is, az egyenes szükségképpen áthalad vagy a $P_1 = \left(\frac{a}{6}, \frac{b}{2}\right)$, vagy a $P_2 = \left(\frac{5a}{6}, \frac{b}{2}\right)$ ponton!

- **2. eset (a függőleges $x = 0$ és $x = a$ oldalakat metszi):**
  Teljes szimmetria alapján a metsző szakasz felezőpontja $(a/2, y_m)$, ahol a $1 : 5$ területarány pontosan akkor teljesül, ha
  $$y_m = \frac{1}{6}b \quad \text{vagy} \quad y_m = \frac{5}{6}b.$$
  Így ebben az esetben az egyenes áthalad vagy a $P_3 = \left(\frac{a}{2}, \frac{b}{6}\right)$, vagy a $P_4 = \left(\frac{a}{2}, \frac{5b}{6}\right)$ ponton!

Következésképpen mind a $13$ egyenes szükségképpen áthalad a következő **$4$ rögzített pont** valamelyikén:
$$P_1 = \left(\frac{a}{6}, \frac{b}{2}\right), \quad P_2 = \left(\frac{5a}{6}, \frac{b}{2}\right), \quad P_3 = \left(\frac{a}{2}, \frac{b}{6}\right), \quad P_4 = \left(\frac{a}{2}, \frac{5b}{6}\right).$$
Ezek a $P_1, P_2, P_3, P_4$ pontok alkotják a $4$ skatulyát, a $13$ egyenes pedig a golyókat. Mivel $13 > 4 \cdot 3 = 12$, az általánosított skatulyaelv alapján legalább $\lceil 13/4 \rceil = \mathbf{4}$ egyenes ugyanabba a skatulyába kerül — vagyis átmegy ugyanazon a $P_i$ ponton, tehát egy pontban metszik egymást! $\blacksquare$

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

::: elmelet
**Elméleti háttér — az általános $\alpha : \beta$ arányú vágások $4$ fókuszpontja.** Tetszőleges $\alpha : \beta$ pozitív arány esetén ($p = \frac{\alpha}{\alpha+\beta} \in (0, 1)$, $p \ne \frac{1}{2}$) pontosan ugyanígy $4$ pont keletkezik a középvonalakon: $(pa, b/2)$, $((1-p)a, b/2)$, $(a/2, pb)$, $(a/2, (1-p)b)$. Ha $p = 1/2$ (területfelezés!), a négy pont egybeesik a téglalap középpontjával ($1$ skatulya!), így akkor már mind az összes egyenes átmegy a középponton!
:::

---

## 18. feladat

Egy $5\text{ m} \times 6\text{ m} \times 3\text{ m}$-es teremben $100$ légy röpköd. Igaz-e, hogy mindig van köztük kettő, melyek egymástól való távolsága $2\text{ m}$-nél kisebb?

**Megoldás.**

**Igaz!** Osszuk fel az $5\text{ m} \times 6\text{ m} \times 3\text{ m}$-es téglatestet egymással párhuzamos síkokkal $1\text{ m} \times 1\text{ m} \times 1\text{ m}$ élhosszúságú egységkockákra! (A határlapokra, élekre vagy csúcsokra eső legyeket tetszőlegesen rendeljük az egyik érintett kockához.)

1. **A skatulyák száma:**
   $$k = 5 \cdot 6 \cdot 3 = \mathbf{90} \text{ egységkocka}.$$
2. **A skatulyaelv alkalmazása:**
   Mivel $100 > 90$ légy van a teremben, a skatulyaelv szerint legalább az egyik $1\text{ m} \times 1\text{ m} \times 1\text{ m}$-es egységkockába legalább $2$ légy kerül.
3. **Távolságbecslés:**
   Egy egységkocka bármely két pontja közötti távolság legfeljebb a kocka testátlójának hossza:
   $$d \le \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}\text{ m} \approx 1{,}732\text{ m} < 2\text{ m}.$$

Tehát biztosan van két légy, amelyek távolsága $2\text{ m}$-nél kisebb! $\blacksquare$

::: elmelet
**Elméleti háttér — térbeli rácsok ($3$D skatulyaelv).** Három dimenzióban egy $a \times b \times c$-es téglatestet $d$ élű kockákra bontva a kapott részek száma $(a/d)(b/d)(c/d)$, átmérőjük pedig $d\sqrt{3}$ (a tér átlós gyöke miatt a $\sqrt{2}$ helyett $\sqrt{3}$ szerepel!). Itt az $1\text{ m}$-es felbontás adta meg pontosan $\sqrt{3} < 2$ mellett a $90 < 100$ viszonyt.
:::

---

## 19. feladat

Egy $4$ egység élhosszúságú kocka belsejében véletlenszerűen választunk $2001$ pontot. Mutassuk meg, hogy ezek közül kiválaszthatunk $32$ pontot úgy, hogy akármilyen sorrendben kötjük össze a $32$ pontot zárt törött vonalat alkotva, a törött vonal hossza nem lehet nagyobb, mint $32 \cdot \sqrt{3}$.

**Megoldás.**

Osszuk fel a $4 \times 4 \times 4$-es kockát $4 \cdot 4 \cdot 4 = \mathbf{64}$ darab $1 \times 1 \times 1$-es egységkockára (a közös lapokon lévő pontokat tetszőlegesen valamelyik érintett egységkockához soroljuk).

1. **Pontsűrűség egy egységkockában:**
   Ha mind a $64$ egységkockában legfeljebb $31$ pont volna, a pontok összlétszáma legfeljebb
   $$64 \cdot 31 = 1984$$
   lehetne. Mivel $2001 > 1984$ (valójában $2001 = 64 \cdot 31 + 17$), az általánosított skatulyaelv alapján létezik olyan egységkocka, amelyben **legalább $\lceil 2001/64 \rceil = \mathbf{32}$ pont** helyezkedik el!

2. **A zárt törött vonal hosszának becslése:**
   Válasszunk ki ebből az egy egységkockából $32$ pontot: $P_1, P_2, \dots, P_{32}$. Akármilyen sorrendben fűzzük fel őket egy zárt törött vonalra (vagyis vesszük a $P_1P_2, P_2P_3, \dots, P_{31}P_{32}, P_{32}P_1$ szakaszokat), ez összesen pontosan **$32$ szakaszból** áll. Mivel mind a $32$ pont ugyanabban az $1 \times 1 \times 1$-es egységkockában van, bármelyik két pont közötti távolság legfeljebb a kocka testátlója:
   $$|P_i P_j| \le \sqrt{1^2 + 1^2 + 1^2} = \sqrt{3}.$$
   A $32$ szakasz hosszát összeadva a zárt törött vonal teljes hossza:
   $$H \le \underbrace{\sqrt{3} + \sqrt{3} + \dots + \sqrt{3}}_{32\text{ db}} = 32\sqrt{3}.$$

Ezzel az állítást igazoltuk. $\blacksquare$

::: elmelet
**Elméleti háttér — az „akármilyen sorrend” ereje.** A feladatban direkt csavar az *„akármilyen sorrendben”* kifejezés: nem kell okos (rövid) Hamilton-kört keresnünk a pontokon, mert *bármely* két pont egyetlen skatulyán belül már elég közel van egymáshoz! Ezért a legszerencsétlenebbül cikázó $32$ lépéses zárt törött vonal sem tudja túllépni a $32 \cdot \text{átmérő} = 32\sqrt{3}$ korlátot.
:::

---

## 20. feladat

Egy $10$-tagú társaságban néhányan kezet fogtak egymással. Egyszer mindenkit megkérdeztek, hogy hány emberrel fogott kezet. Van-e mindig két olyan ember, akik ugyanannyi emberrel fogtak kezet a társaságban?

**Megoldás.**

**Igen, mindig van két olyan ember!** *(Ez a gráfelmélet klasszikus alapfeladata: egy $n \ge 2$ csúcsú egyszerű gráfban mindig van két azonos fokszámú csúcs.)*

Mivel egy $10$-tagú társaságban két különböző ember között legfeljebb egy kézfogás számít (és senki nem fog kezet önmagával), bármelyik személy kézfogásszáma a $\{0, 1, 2, \dots, 9\}$ halmazból kerül ki. Ez első ránézésre $10$ különböző lehetséges érték $10$ emberre.

Tegyük fel indirekt módon, hogy mind a $10$ ember különböző számú kézfogást hajtott végre! Ekkor mindegyik értéknek a $\{0, 1, \dots, 9\}$ közül pontosan egyszer kell előfordulnia:
- Van tehát egy olyan $A$ ember, aki $0$-val (senkivel sem) fogott kezet;
- és van egy olyan $B$ ember is, aki $9$-cel (vagyis a rajta kívüli *összes* $10 - 1 = 9$ emberrel, köztük $A$-val is!) kezet fogott.

Ez azonban lehetetlen, mert ha $B$ mindenkivel kezet fogott, akkor $A$-nak is legalább $1$ kézfogása volna (hiszen a kézfogás szimmetrikus reláció), ellentmondva annak, hogy $A$ kézfogásszáma $0$!

Következésképpen a $0$ és a $9$ érték nem fordulhat elő egyszerre ugyanabban a társaságban, tehát legfeljebb **$9$ különböző kézfogásszám** ($0..8$ vagy $1..9$) létezhet. Mivel $10 > 9$ emberünk van, a skatulyaelv szerint biztosan van köztük kettő, akik ugyanannyi emberrel fogtak kezet! $\blacksquare$

::: elmelet
**Elméleti háttér — az elérhető skatulyák szűkítése kizárással.** Ha az elméleti skatulya-szám ($10$) pontosan megegyezik az elemek számával ($10$), érdemes megvizsgálni, hogy az összes skatulya *egyszerre betölthető-e*. Egy $n \ge 2$ csúcsú egyszerű gráf fokszámai közt a $0$ (izolált csúcs) és az $n - 1$ (univerzális csúcs) egymást kölcsönösen kizárja, így a ténylegesen egyszerre előforduló értékek száma legfeljebb $n - 1$. Általánosabban: a fokszám-sorozatnak egyetlen izolálatlan komponensben vagy az egész gráfban mindig van ismétlődő eleme ($n \ge 2$-re), viszont irányított gráfoknál vagy többszörös éleknél az állítás már *hamis*!
:::

---

## 21. feladat

Egy bajnokságban $8$ csapat játszik, mindenki mindenkivel egyszer játszik. A bajnokság közben megszámolták, hogy kinek hány meccse volt addig, és megállapították, hogy mindegyik csapat különböző számú meccset játszott. Helyes volt-e ez a megállapítás?

**Megoldás.**

**Nem helyes (lehetetlen)!**

Modellezzük a bajnokság addigi állását egy $8$ csúcsú egyszerű gráffal: a csúcsok a $8$ csapat, és két csapatot akkor kötünk össze éllel, ha már lejátszották az egymás elleni meccsüket (mivel „mindenki mindenkivel egyszer játszik”, nincs visszavágó és nincs saját csapat elleni meccs). Ebben a gráfban egy csapat addigi meccsszáma pontosan a csúcs fokszáma.

Egy $8$ csapatos bajnokság bármely pillanatában egy csapat eddigi meccseinek száma $0$ és $7$ közötti egész lehet ($\{0, 1, 2, 3, 4, 5, 6, 7\}$ — ez $8$ lehetséges érték).

Ha mind a $8$ csapat különböző számú meccset játszott volna, akkor az összes fenti értéknek szerepelnie kellene pontosan egyszer: lenne egy olyan csapat, amelyik még egyáltalán nem játszott ($0$ meccs), és lenne egy olyan csapat is, amelyik már *mindenki mással* játszott ($7$ meccs), így különösen a $0$ meccses csapattal is játszania kellett volna — ami ellentmondás!

*(Közvetlen kizárással is látható: ha van $0$ meccses csapat, minden csapatnak legfeljebb $6$ meccse lehet, tehát csak a $\{0, 1, \dots, 6\}$ halmaz $7$ értéke jöhet szóba a $8$ csapat számára; ha nincs $0$ meccses, csak a $\{1, 2, \dots, 7\}$ halmaz $7$ értéke jöhet szóba.)* Mindkét esetben a skatulyaelv szerint van legalább két csapat ugyanannyi meccsel. $\blacksquare$

::: elmelet
**Elméleti háttér — az izomorf problémamodellezés (20. és 21. feladat).** A kézfogások (20.) és a körmérkőzés pillanatnyi állása (21.) matematikai szempontból *ugyanaz a gráfelméleti probléma* ($n = 10$ helyett $n = 8$ csúcson). Érdemes viszont figyelni a különbségre: *ha többfordulós* lenne a bajnokság (pl. oda-visszavágós), akkor az eddigi meccsek száma $0$ és $2(n-1)$ közötti lenne, így simán lehetne $8$ különböző érték ($0, 1, 2, 3, 4, 5, 6, 7$ mind $0$-s nélkül is? Nem, a $0$ kizárná a... vigyázat: ha legfeljebb $2$ meccs per pár, a $0$ kizárja $13, 14$-et, még marad $13$ érték $8$ csapatra!). Az egyszerű gráf feltétele tehát itt elengedhetetlen!
:::

---

## 22. feladat

Legkevesebb hány egész számot kell felírni, hogy biztosan legyen köztük kettő, amelyek különbsége osztható $8$-cal?

**Megoldás.**

Két egész szám, $a$ és $b$ különbsége pontosan akkor osztható $8$-cal ($8 \mid a - b$), ha $a$ és $b$ osztási maradéka $8$-cal osztva megegyezik ($a \equiv b \pmod 8$).

A $8$-cal való osztási maradékok halmaza:
$$\{0, 1, 2, 3, 4, 5, 6, 7\},$$
ami pontosan **$8$ skatulyát** jelent.
- Ha $8$ számot írunk fel (például $0, 1, 2, 3, 4, 5, 6, 7$), akkor mindegyik különböző maradékosztályba eshet, és semelyik kettő különbsége nem osztható $8$-cal (mivel bármely két különböző kiválasztott szám különbsége $1$ és $7$ közé esik).
- Ha **$8 + 1 = 9$** egész számot írunk fel, a skatulyaelv szerint legalább kettő azonos $8$-as maradékot ad, így különbségük osztható $8$-cal.

**Válasz:** Legkevesebb **$9$** egész számot kell felírni.

::: elmelet
**Elméleti háttér — maradékosztályos ekvivalencia.** Tetszőleges $m \ge 1$ modulus esetén az egész számok pontosan $m$ darab maradékosztályra bomlanak $\bmod\ m$. Ezért bármely $m + 1$ egész szám között mindig van kettő kongruens, vagyis $m$-mel osztható különbségű. Vigyázat: a *különbség* oszthatósága $m + 1$ számnál mindig garantált, míg az *összeg* oszthatósága (mint a következő, 23. feladatban látszik!) sokkal szűkebb feltétel — ott általánosan $\lfloor m/2 \rfloor + 2$ kell ahelyett, hogy $m + 1$ elég volna!
:::

---

## 23. feladat

a) Igaz-e, hogy ha felírtunk $15$ egymás utáni egész számot, akkor biztosan van köztük kettő, amelyek összege osztható $15$-tel?

b) Igaz-e, hogy ha felírunk $15$ pozitív egész számot, akkor biztosan van köztük kettő, amelyek összege osztható $15$-tel?

c) Legfeljebb hány egész számot írhatunk fel úgy, hogy semelyik kettő összege és semelyik kettő különbsége sem osztható $15$-tel?

**Megoldás.**

*(Vegyük észre: „kettő” alatt természetesen két **különböző** felírt számot értünk!)*

- **a) Igaz!**
  Mivel a számok $15$ **egymás utáni** egészből állnak (pl. $k, k+1, \dots, k+14$), közöttük pontosan egyszer szerepel mind a $15$ darab modulo $15$ maradékosztály ($0, 1, \dots, 14$). Speciálisan biztosan szerepel egy $1$-es maradékot adó szám ($a \equiv 1 \pmod{15}$) és egy $14$-es maradékot adó szám ($b \equiv 14 \pmod{15}$). Ezek természetesen különbözők, és összegük:
  $$a + b \equiv 1 + 14 = 15 \equiv 0 \pmod{15},$$
  tehát osztható $15$-tel! *(Sőt a $0$-s maradékon kívül az összes többi maradék párba áll: $(1,14), (2,13), \dots, (7,8)$, így rögtön $7$ jó pár is van közöttük!)*

- **b) Hamis!**
  Ha a $15$ szám *nem* egymás utáni, akkor mindet választhatjuk például ugyanabból az $1$-es maradékosztályból: legyenek a számok $1, 16, 31, \dots, 211$ (vagy akár $15$ darab $1$-es, ha az egyenlőség is megengedett — a fenti aritmetikai sorozat mind *különböző* pozitív egészekből áll!). Ekkor bármely két szám összege $\equiv 1 + 1 = 2 \pmod{15}$, ami nyilvánvalóan sosem osztható $15$-tel.

- **c) Legfeljebb hány egész szám írható fel úgy, hogy semelyik kettő összege és különbsége se legyen osztható $15$-tel?**
  Vizsgáljuk a számokat a modulo $15$ maradékuk szerint!
  - Két szám különbsége akkor nem osztható $15$-tel, ha *különböző* maradékosztályba esnek.
  - Két szám összege akkor nem osztható $15$-tel, ha maradékaik összege $\not\equiv 0 \pmod{15}$, vagyis ha az $\{r, 15 - r\}$ **komplementer párból** legfeljebb az egyik elemből választunk! (Kivétel a $0$ maradékosztály: ha ebből $1$ számot választunk, a különbségfeltétel miatt másikat már nem vehetünk belőle, így önmaga $0 + 0$ összege nem szerepel.)
  
  Csoportosítsuk tehát a $15$ maradékosztályt az alábbi **$8$ skatulyába**:
  $$\{0\}, \quad \{1, 14\}, \quad \{2, 13\}, \quad \{3, 12\}, \quad \{4, 11\}, \quad \{5, 10\}, \quad \{6, 9\}, \quad \{7, 8\}.$$
  Bármely skatulyából *legfeljebb $1$ darab* számot választhatunk ki: ha egy pár két különböző tagját (pl. $3$ és $12$) választanánk, összegük osztható volna $15$-tel; ha ugyanabból a maradékosztályból kettőt (pl. $3$ és $18$), akkor különbségük volna osztható $15$-tel! Így **legfeljebb $8$** szám írható fel.

  **Elérhetőség ($8$ szám konstrukciója):** Válasszuk minden fenti skatulya kisebbik képviselőjét:
  $$\{0, 1, 2, 3, 4, 5, 6, 7\}.$$
  Bármely két különböző elem összege $1 \le x + y \le 6 + 7 = 13 < 15$, különbsége pedig $1 \le |x - y| \le 7 < 15$, tehát valóban semelyik kettő összege és semelyik kettő különbsége sem osztható $15$-tel!

**Válasz:** **a)** Igaz. **b)** Hamis. **c)** Legfeljebb **$8$** szám írható fel.

::: elmelet
**Elméleti háttér — általánosított c) kérdés páros és páratlan modulusra.** Tetszőleges $m \ge 2$ esetén az $\{r, m - r\}$ skatulyák száma:
- Ha $m = 2k + 1$ **páratlan**, akkor a skatulyák $\{0\}, \{1, 2k\}, \dots, \{k, k+1\}$, összesen **$k + 1 = \frac{m + 1}{2}$** skatulya (itt $15$-re $8$).
- Ha $m = 2k$ **páros**, akkor a $\{0\}$ mellett a $\{k\}$ maradékosztály is önmagával áll párban ($k + k \equiv 0 \pmod{2k}$), ezért belőle is legfeljebb $1$ elem választható, így a skatulyák $\{0\}, \{k\}, \{1, 2k-1\}, \dots, \{k-1, k+1\}$, összesen **$k + 1 = \frac{m}{2} + 1$** skatulya (és a $\{0, 1, \dots, k\}$ halmaz el is éri ezt, mert legnagyobb összege $(k-1)+k = 2k-1 < m$).
:::

---

## 24. feladat

Az $1 - 2 - 3 - 4 - 5 - 6 - 7 - \dots - 2001$ kifejezésben zárójelpárok alkalmas elhelyezésével jelölhetjük ki a műveletek elvégzésének sorrendjét. Bizonyítsuk be, hogy vannak olyan zárójelezések, melyek ugyanazt az eredményt adják.

**Megoldás.**

Hasonlítsuk össze a *különböző zárójelezések számát* (golyók) a *lehetséges végeredmények számával* (skatulyák)!

1. **A lehetséges eredmények száma (skatulyák):**
   Akármilyen zárójelezést alkalmazunk is az $1 - 2 - 3 - \dots - 2001$ kifejezésen, a műveletek során csak kivonásokat és előjelváltásokat hajtunk végre, így a végeredmény mindig egy $1 \pm 2 \pm 3 \pm \dots \pm 2001$ alakú egész szám. Ennek abszolút értéke nem lehet nagyobb az összes szám összegénél:
   $$M = 1 + 2 + \dots + 2001 = \frac{2001 \cdot 2002}{2} = 2\,003\,001.$$
   Ezért minden lehetséges eredmény a $[-M, M]$ intervallum egész számai közé esik. Ennek az intervallumnak az elemei adják a skatulyákat, számuk legfeljebb:
   $$2M + 1 = 4\,006\,003.$$

2. **Különböző zárójelezések száma (golyók):**
   Nem szükséges az összes lehetséges zárójelezést (a Catalan-számot) kiszámolni — elég egy sokkal egyszerűbb alsó becslés is, amely máris nagyobb $4\,006\,003$-nál!
   Tekintsük a $3$-tól $2000$-ig tartó egymást követő szomszédos párokat:
   $$(3, 4), \quad (5, 6), \quad (7, 8), \quad \dots, \quad (1999, 2000).$$
   Ez összesen $\frac{2000 - 2}{2} = \mathbf{999}$ diszjunkt számpár. Mindegyik párnál szabadon eldönthetjük, hogy **teszünk-e köré zárójelpárt vagy sem** (például a teljes kifejezés maradékát balról jobbra értékelve ki). Ez $2^{999}$ nyilvánvalóan különböző szintaktikai zárójelezést eredményez!
   *(Ha azt szeretnénk kizárni, hogy formálisan egy felesleges zárójel „üresnek” számítson, vegyük észre, hogy $(a - b)$ bevezetése megváltoztatja a kiértékelési fát, hiszen az $1 - 2 - \dots - a - b$ helyett $((...)-a)-b$ helyett $(...)-(a-b)$ műveletfát kapunk.)*

3. **Összevetés:**
   Mivel $2^{10} = 1024 > 10^3$, ezért már $2^{22} = 4\,194\,304 > 4\,006\,003$, amiből bőven következik:
   $$2^{999} > 2^{22} = 4\,194\,304 > 4\,006\,003.$$
   A skatulyaelv szerint tehát biztosan létezik legalább két különböző zárójelezés, amelyek azonos eredményt adnak! *(Valójában ugyanez az érv már $n = 25$ körül is működik a teljes $C_{n-1}$ Catalan-számmal, hiszen $C_{n-1}$ exponenciálisan nő mint $\sim \frac{4^{n-1}}{\sqrt{\pi} n^{3/2}}$, míg $2M+1 \approx n^2$ csak másodfokú!)* $\blacksquare$

::: elmelet
**Elméleti háttér — mi az eredmények valódi halmaza?** Érdekesség, hogy a $[-M, M]$ intervallum felét eleve ki is zárhatjuk paritással: a $2001$ szám közül $1001$ páratlan és $1000$ páros, így akármilyen előjelezést választunk ($+$ vagy $-$), a végeredmény paritása megegyezik $1001 \cdot 1$-ével, vagyis **minden lehetséges eredmény páratlan**. Sőt a $-2$ előtt mindig $-$ áll (az $1$ és a $2$ közötti kivonás előtti $-$ előjele nem váltható át, amíg $1$ van legelöl!), és a $1 - (2 - \dots)$ miatt az $1$ mindig pozitív marad, a $2$ mindig negatív. Mindez tovább szűkíti a skatulyák számát, ami még jobban erősíti a skatulyaelvi becslést!
:::

---

## 25. feladat

Igaz-e, hogy tetszőleges öt pozitív egész szám közül mindig ki lehet választani néhányat (egyet, kettőt, hármat, négyet vagy ötöt) úgy, hogy a kiválasztott számok összege osztható $5$-tel? Milyen számot írhatunk az $5$ helyett?

**Megoldás.**

**Igaz — és az $5$ helyére tetszőleges $n \ge 1$ pozitív egész számot írhatunk!** *(A tétel egyaránt érvényes tetszőleges egész számokra is, nem csak pozitívakra!)*

Bizonyítsuk az állítást rögtön általánosan tetszőleges $n \ge 1$ számra! Legyenek a megadott számok $a_1, a_2, \dots, a_n$. Képezzük az egymást követő kezdő összegeket (prefix-összegeket):
$$S_1 = a_1, \quad S_2 = a_1 + a_2, \quad S_3 = a_1 + a_2 + a_3, \quad \dots, \quad S_n = a_1 + a_2 + \dots + a_n.$$

Vizsgáljuk e $n$ darab összeg $n$-nel vett osztási maradékát! Két eset lehetséges:
1. **1. eset:** Valamelyik $S_k$ ($1 \le k \le n$) osztható $n$-nel ($S_k \equiv 0 \pmod n$). Ekkor rögtön készen vagyunk: az első $k$ darab szám ($a_1, \dots, a_k$) nemüres összege osztható $n$-nel!
2. **2. eset:** Egyetlen $S_k$ sem osztható $n$-nel. Ekkor mind a $n$ összeg maradéka az $\{1, 2, \dots, n - 1\}$ halmazba esik, ami csupán **$n - 1$ lehetséges értéket** (skatulyát) jelent a $n$ összeg számára!
   A skatulyaelv szerint van két különböző index, $1 \le i < j \le n$, amelyekre $S_i \equiv S_j \pmod n$. Vonjuk ki a kettőt egymásból:
   $$S_j - S_i = a_{i+1} + a_{i+2} + \dots + a_j \equiv 0 \pmod n.$$
   Mivel $i < j$, ez a $a_{i+1}, \dots, a_j$ elemekből álló részhalmaz nemüres (legalább $1$, legfeljebb $n-1$ tagból áll), és az elemeinek összege osztható $n$-nel!

*(A konkretizált $n = 5$ esetre természetesen ugyanez működik: $S_1, \dots, S_5$ öt prefix-összeg van és csak négy nemnulla maradék $\{1, 2, 3, 4\}$.)* $\blacksquare$

::: elmelet
**Elméleti háttér — az „összefüggő blokk” erősebb tulajdonsága és az élesség.**
- A bizonyítás valójában *még erősebb* állítást igazol: a számokat tetszőleges sorrendbe téve még **egymás mellett álló (összefüggő)** elemekből is kiválasztható olyan nemüres blokk, amelynek összege osztható $n$-nel!
- **Élesség ($n - 1$ szám már kevés):** Ha $n - 1$ darab $1$-est választunk ($1, 1, \dots, 1$), bármely nemüres részhalmazuk összege $1$ és $n - 1$ közé esik, így egyik sem osztható $n$-nel! Tehát az $n$ a minimális darabszám, amely garantálja az $n$-nel osztható részösszeget.
:::

---

## 26. feladat

Két játékos felváltva ír pozitív egész számokat egy papírra. Az a játékos nyer, amelyik az ellenfél száma után talál a leírt számok között néhányat, amelyek összege osztható $5$-tel. Játsszunk! Kinek van nyerő stratégiája, és legfeljebb hány lépésben ér véget a játék, ha a játékosok figyelmesek, és jól számolnak?

**Megoldás.**

**Az ELSŐ játékosnak (kezdőnek) van nyerő stratégiája, és a játék legfeljebb $4$ lépésben véget ér!** *(Ha egy lépésnek egy szám leírását nevezzük — az első lépés a kezdő első száma, a negyedik a második játékos második száma —, akkor a 4. lépés után az első játékos biztosan győztesként kiált.)*

*(Megjegyzés a játékszabályhoz: „az a játékos nyer, amelyik az ellenfél száma után talál…” pontosan azt jelenti, hogy az **veszít**, aki olyan számot ír le, amely után a már leírt számok között létezik $5$-tel osztható összegű nemüres részhalmaz! A 25. feladatból tudjuk, hogy $5$ szám már biztosan tartalmaz ilyet — kérdés, hogy a kezdő képes-e már a 4. lépésben kényszeríteni a másodikat erre!)*

Számoljunk minden leírt számmal kizárólag modulo $5$ (hiszen az $5$-tel való oszthatóság csak az $5$-ös maradéktól függ):

1. **1. lépés (Első játékos):** Írjon egy $5$-tel nem osztható számot, mondjuk $a_1 = 1$-et ($a_1 \equiv 1 \pmod 5$; minden más $r \not\equiv 0$ kezdéssel ugyanez a stratégia működik $r$-rel szorozva $\bmod 5$).
   Eddigi részhalmaz-összegek $\bmod\ 5$: $\{1\}$.

2. **2. lépés (Második játékos):** Ha $a_2 \equiv 0 \pmod 5$ (önmaga osztható $5$-tel) vagy $a_2 \equiv 4 \pmod 5$ ($a_1 + a_2 \equiv 1 + 4 \equiv 0 \pmod 5$), akkor a kezdő azonnal nyer a 2. lépés után! Így ha a második játékos el akarja kerülni az azonnali vereséget, csak $a_2 \equiv 1$, $2$ vagy $3 \pmod 5$ közül választhat.

3. **3. lépés (Első játékos):** A kezdő minden lehetséges válaszra képes úgy írni a harmadik számot, hogy ő maga *ne* hozzon létre $0 \pmod 5$ részösszeget, ugyanakkor **a három szám részhalmaz-összegei kiadják mind a négy nemnulla maradékot** ($\{1, 2, 3, 4\}$)! Ellenőrizzük mindhárom ágat:
   - Ha $a_2 \equiv 1 \pmod 5$: a kezdő írjon $a_3 \equiv 2 \pmod 5$-öt (pl. $2$-t). A $(1, 1, 2)$ hármas nemüres részösszegei:
     $$1, \quad 2, \quad 1+1=2, \quad 1+2=3, \quad 1+1+2=4 \pmod 5 \implies \{1, 2, 3, 4\}.$$
   - Ha $a_2 \equiv 2 \pmod 5$: a kezdő írjon $a_3 \equiv 1 \pmod 5$-öt (pl. $1$-et). A $(1, 2, 1)$ hármas pontosan az előző számok átrendezése, részösszegei $\{1, 2, 3, 4\}$.
   - Ha $a_2 \equiv 3 \pmod 5$: a kezdő írjon $a_3 \equiv 3 \pmod 5$-öt (pl. $3$-at). A $(1, 3, 3)$ hármas részösszegei modulo $5$:
     $$1, \quad 3, \quad 1+3=4, \quad 3+3=6 \equiv 1, \quad 1+3+3=7 \equiv 2 \pmod 5 \implies \{1, 2, 3, 4\}.$$
   Látható, hogy egyik esetben sem keletkezett $0 \pmod 5$ részösszeg, viszont *mind a négy* nemnulla maradék már szerepel előállítható részösszegként!

4. **4. lépés (Második játékos):** Bármilyen $a_4$ pozitív egészt ír is most a második játékos:
   - ha $a_4 \equiv 0 \pmod 5$, akkor $\{a_4\}$ összege osztható $5$-tel;
   - ha $a_4 \equiv r \in \{1, 2, 3, 4\} \pmod 5$, akkor mivel $5 - r \in \{1, 2, 3, 4\}$ már előáll az első három szám valamely $H$ részhalmazának összegeként, a $H \cup \{a_4\}$ részhalmaz összege $(5 - r) + r = 5 \equiv 0 \pmod 5$!

Tehát a 4. lépés után az **első játékos** garantáltan talál $5$-tel osztható részösszeget és **nyer**! (Ha a második játékos már a 2. lépésben rosszat lép, akár hamarabb is.) $\blacksquare$

::: elmelet
**Elméleti háttér — „teljes nemnulla fedés” vs. 25. feladat.** Bár a **25. feladat** szerint $5$ szám kell ahhoz, hogy *tetszőleges* választások esetén garantált legyen a $0 \pmod 5$ részösszeg, a kezdő játékos azzal tudja $4$ lépésre csökkenteni a játékot, hogy *szándékosan szétteríti* az eddigi részösszegeket mind a $4$ nemnulla maradékosztályba. Ehhez $\mathbb{Z}_5$-ben elég mindössze $3$ elem (a $(1, 1, 2)$ és az $(1, 3, 3)$ típusú sorozatok $2^3 - 1 = 7$ nemüres részhalmaza épp lefedheti a $4$ nemnulla maradékot úgy, hogy közben elkerüli a $0$-t!).
:::

---

## 27. feladat

Van-e olyan $2001$-gyel kezdődő természetes szám, amely osztható $17$-tel?

**Megoldás.**

**Igen, van!**

Bizonyítsuk először **tiszta skatulyaelvvel** (számolás nélkül!): tekintsük a következő $17$ darab egymást követő természetes számot, amelyek mindegyike $2001$-gyel kezdődik (a végükre két számjegyet írtunk):
$$200100, \quad 200101, \quad 200102, \quad \dots, \quad 200116.$$
Mivel ez $17$ egymást követő egész szám, mind a $17$ darab lehetséges $17$-es osztási maradék ($0, 1, \dots, 16$) pontosan egyszer fordul elő közöttük — speciálisan a $0$ maradékot adó, azaz $17$-tel osztható szám is biztosan szerepel köztük! *(Skatulyaelvvel: ha azt is elkerülnénk, hogy egy $0$ legyen közöttük, a $16$ nemnulla maradékba nem férne el $17$ szám, így kettőnek egyenlő volna a maradéka; de itt konkrétan egymást követők, tehát a $17$-tel osztható közvetlenül megvan köztük.)*

**Konkrét példa (osztással):**
$$200100 = 17 \cdot 11770 + 10 \equiv 10 \pmod{17},$$
így ha $17 - 10 = 7$-et hozzáadunk, a **$200107 = 17 \cdot 11771$** szám osztható $17$-tel és $2001$-gyel kezdődik! *(Vagy a skatulyaelvből $18$ véletlenszerűen meghosszabbított számmal, pl. $2001, 20010, \dots$ mint a 28. feladatban!)* $\blacksquare$

::: elmelet
**Elméleti háttér — az „adott prefixszel kezdődő többszörös” általános tétele.** Tetszőleges $P$ pozitív egész (előtag) és tetszőleges $m \ge 1$ osztó esetén *mindig* létezik $P$-vel kezdődő, $m$-mel osztható szám! Ehhez egyszerűen elég a $P$ mögé annyi $0$-t tenni, hogy $10^k \ge m$ legyen: a $P \cdot 10^k, P \cdot 10^k + 1, \dots, P \cdot 10^k + (m - 1)$ intervallum bármely száma $P$-vel kezdődik ($00\dots0$-tól $0\dots(m-1)$-ig a $k$ utolsó jegyen), és mivel hossza $m$, pontosan egy eleme osztható $m$-mel!
:::

---

## 28. feladat

Van-e olyan csupa $1$ és $0$ számjegyekből álló természetes szám, amely osztható $17$-tel?

**Megoldás.**

**Igen, van!**

Tekintsük az első $18$ darab, csupa $1$-es számjegyből álló pozitív egész számot (ún. *repunit* számokat):
$$R_1 = 1, \quad R_2 = 11, \quad R_3 = 111, \quad \dots, \quad R_{18} = \underbrace{11\dots 1}_{18\text{ db }1\text{-es}}.$$

Minden $R_k$ ($1 \le k \le 18$) $17$-tel való osztási maradéka a $\{0, 1, 2, \dots, 16\}$ halmaz valamelyik eleme ($17$ skatulya). Mivel $18 > 17$ számunk van, a skatulyaelv szerint létezik két különböző index, $1 \le i < j \le 18$, amelyekre $R_j$ és $R_i$ ugyanazt a maradékot adja $17$-tel osztva:
$$R_j \equiv R_i \pmod{17}.$$

Ekkor a két szám különbsége osztható $17$-tel:
$$R_j - R_i = \underbrace{11\dots 1}_{j - i\text{ db }1\text{-es}}\underbrace{00\dots 0}_{i\text{ db }0\text{-ás}}.$$
Ez a szám nyilvánvalóan pozitív ($j > i$), kizárólag $1$ és $0$ számjegyekből áll, és osztható $17$-tel! $\blacksquare$

*(Konkrétan a legkisebb ilyen szám: mivel $\lnko(10, 17) = 1$, a végéről az összes $0$ elhagyásával maga a $R_{j-i}$ csupa $1$-es szám is osztható $17$-tel! A kis Fermat-tétel alapján $10^{16} \equiv 1 \pmod{17}$, így a $16$ darab $1$-esből álló $R_{16} = \frac{10^{16}-1}{9}$ garantáltan osztható $17$-tel — és mivel $10$ primitív gyök $\bmod\ 17$, ez egyben a legkisebb ilyen csupa $1$-es szám is!)*

::: elmelet
**Elméleti háttér — mikor hagyható el a nullák sora a végéről?** Az $R_j - R_i = 10^i \cdot R_{j-i}$ szorzat mindig osztható $m$-mel tetszőleges $m \ge 1$-re! Ha $\lnko(10, m) = 1$ (vagyis $m$ sem $2$-vel, sem $5$-tel nem osztható), akkor az Euklidesz-lemma szerint $m \mid R_{j-i}$, tehát létezik **csupa $1$-esből álló** többszörös is! Ha viszont $2 \mid m$ vagy $5 \mid m$, akkor nyilvánvalóan minden többszörösnek $0$-ra kell végződnie (ha csak $0$ és $1$ megengedett), így a véghúzódó nullák elengedhetetlenek — és a fenti skatulyaelvi konstrukció ezeket automatikusan meg is adja!
:::

---

## 29. feladat

*(Az [1. ZH (2023), 4. feladat]-ban szereplő $10$-es különbségű probléma továbbgondolása:)* Az első $100$ pozitív egész számot ráírtuk egy-egy cédulára, és beletettük egy kalapba. Bekötött szemmel, visszatevés nélkül kihúzunk $55$ számot. Az említett feladatban láttuk, hogy biztosan lesz köztük két szám, amelyek különbsége éppen $10$. Vizsgáljuk a problémát $10$ helyett **$11$-re**, majd **$12$-re** is!

**Megoldás.**

*(Emlékeztető: $d = 10$ esetén azért volt a válasz **igen**, mert a $\{1, \dots, 100\}$ halmaz a $\bmod\ 10$ maradékok szerint $10$ darab $10$-elemű láncra oszlik, és minden $10$-elemű láncból legfeljebb $5$ szám vehető ki szomszédos (azaz $10$ különbségű) pár nélkül, így legfeljebb $10 \cdot 5 = 50 < 55$ szám választható.)*

Most vizsgáljuk meg ugyanazzal a módszerrel a $d = 11$ és $d = 12$ eseteket!

- **$d = 11$ esetén: NEM igaz (elkerülhető a $11$-es különbség)!**
  Osszuk az $\{1, 2, \dots, 100\}$ halmazt a modulo $11$ maradékosztályok szerinti $11$ számtani sorozatra (láncra)! Mivel $100 = 9 \cdot 11 + 1$:
  - Az $r = 1$ lánc ($1, 12, 23, \dots, 100$) pontosan **$10$ elemű**; ebből a láncból legfeljebb $\lceil 10/2 \rceil = \mathbf{5}$ szám választható úgy, hogy ne legyen benne két szomszédos (azaz $11$ különbségű) elem.
  - A többi $10$ lánc ($r = 2, 3, \dots, 11$, pl. $2, 13, \dots, 90$) mind **$9$ elemű**; egy $9$ elemű láncból az $1., 3., 5., 7., 9.$ elemeket kiválasztva azonban szintén **$\lceil 9/2 \rceil = \mathbf{5}$** szám választható $11$-es különbség nélkül!
  
  Összesen tehát a teljes $100$ elemű halmazból legfeljebb $1 \cdot 5 + 10 \cdot 5 = \mathbf{55}$ szám választható ki úgy, hogy semelyik kettő különbsége ne legyen $11$! Mivel éppen $55$ számot húzunk ki, nem kényszeríthető ki az ütközés!
  *Konkrét $55$ elemű ellenpélda:* Vegyük az összes lánc páratlan sorszámú elemeit, azaz a következő $5$ sávot:
  $$\{1, \dots, 11\} \cup \{23, \dots, 33\} \cup \{45, \dots, 55\} \cup \{67, \dots, 77\} \cup \{89, \dots, 99\}.$$
  Minden sáv $11$ számból áll, így $5 \cdot 11 = 55$ számunk van, és két szomszédos sáv elemei között legalább $23 - 11 = 12 > 11$ a különbség (míg egy sávon belül legfeljebb $10 < 11$), tehát **egyetlen számpár különbsége sem $11$**!

- **$d = 12$ esetén: IGEN, igaz (biztosan van két szám $12$ különbséggel)!**
  Osszuk az $\{1, 2, \dots, 100\}$ halmazt a modulo $12$ maradékosztályok szerinti $12$ láncra! Mivel $100 = 8 \cdot 12 + 4$:
  - Az első $4$ lánc ($r = 1, 2, 3, 4$) egyenként **$9$ elemű**: mindegyik lánc felbontható $4$ diszjunkt, $12$ különbségű számpárra $+$ $1$ magányos elemre (így láncanként legfeljebb $\lceil 9/2 \rceil = 5$ szám választható ütközés nélkül).
  - A többi $8$ lánc ($r = 5, 6, \dots, 12$) egyenként **$8$ elemű**: mindegyik pontosan $4$ diszjunkt, $12$ különbségű párra osztható fel (így láncanként legfeljebb $8/2 = 4$ szám választható).
  
  Az $\{1, \dots, 100\}$ halmazból így összesen legfeljebb
  $$4 \cdot 5 + 8 \cdot 4 = 20 + 32 = \mathbf{52}$$
  szám választható ki $12$ különbségű pár nélkül! *(Skatulyaelvi skatulyák: a $4 \cdot 4 + 8 \cdot 4 = 48$ számpár $+$ a $4$ magányos elem összesen $52$ skatulyát ad; $55 > 52$ húzott szám esetén tehát legalább egy pár mindkét tagját kihúztuk!)* Mivel $55 > 52$, **biztosan van köztük két olyan szám, amelyek különbsége $12$**. $\blacksquare$

::: elmelet
**Elméleti háttér — maradékosztály-láncok és a $d$-paritás csapdája.** Intuitíve azt várnánk, hogy nagyobb $d$ esetén könnyebb elkerülni a $d$ különbséget — vagy fordítva, a nagyobb $d$ több vagy kevesebb ütközést okoz. Ám az $\{1, \dots, N\}$ halmazban a $\bmod\ d$ láncok hossza $\lfloor N/d \rfloor$ és $\lceil N/d \rceil$. Amikor a lánchossz **páratlan** ($9$), akkor $\lceil 9/2 \rceil = 5$ független elem fér bele — pontosan ugyanannyi, mint egy $10$ hosszú láncba ($\lceil 10/2 \rceil = 5$)!
- $d = 10$-re mind a $10$ lánc hossza $10$ ($\implies \max = 50$);
- $d = 11$-re $10$ lánc $9$ hosszú és $1$ lánc $10$ hosszú, így a láncok száma $10$-ről $11$-re nőtt anélkül, hogy az egy láncból kivehető maximum $5$-ről csökkent volna ($\implies \max = 55$);
- $d = 12$-re a láncok többsége már **páros** $8$ hosszú lesz, ahonnan csak $4$ elem vehető ki ($\implies \max = 52 < 55$).
Általános képlet $\{1, \dots, N\}$-ből a $d$ különbséget elkerülő részhalmaz maximális méretére ($N = qd + r$, $0 \le r < d$):
$$f(N, d) = r \cdot \left\lceil \frac{q + 1}{2} \right\rceil + (d - r) \cdot \left\lceil \frac{q}{2} \right\rceil.$$
:::

# Kombinatorika 1 – Házi feladat (2026.11.20-ra) – megoldások

### Kombinatorika 1 normál · Házi feladat · 2026.11.20.

Alapfogalmak és tételek a feladatsorhoz:

- **Minimális feszítőfa és Kruskal-algoritmus.** Egy összefüggő élsúlyozott gráf minimális összsúlyú feszítőfája megtalálható a Kruskal-algoritmussal (az éleket nemcsökkenő súlysorrendben vizsgálva mindig felvesszük a kört nem záró élt); azonos súlyok különböző sorrendjével *minden* minimális feszítőfa előállítható.
- **Élcsere-tulajdonság.** Két különböző feszítőfa bármely $e \in E(T_1) \setminus E(T_2)$ éléhez létezik olyan $f \in E(T_2) \setminus E(T_1)$ él, hogy $T_1 - e + f$ és $T_2 - f + e$ is feszítőfa; ha $T_1$ és $T_2$ minimálisak, akkor szükségképpen $w(e) = w(f)$.

*(Az eredeti 1. feladat megoldása az [5. megoldások] 86. feladatánál található.)*

---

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

Alapfogalmak és tételek a feladatsorhoz:

- **Fák fokszámsorozata és irányított fokszámösszeg.** Egy $n$ csúcsú fa élszáma $n-1$, így $\sum \deg(v) = 2(n-1)$; irányított gráfban $\sum d^+(v) = \sum d^-(v) = |E|$.
- **Körök, komplementer gráf és háromszög-létezés.** Maximális útból kiinduló élek három kört hoznak létre, melyek közül legalább egy páros; ha $|E(G)| \ge \binom{n-1}{2} + 1$, akkor $|E(\overline{G})| \le n - 2$, ami garantálja $G$ összefüggőségét, $n \ge 5$-re pedig Turán/Mantel-érték felett egy $K_3$-at is.
- **Fibonacci-számok és skatulyaelv paritásvektorokon.** $F_0 = 0$, $F_1 = 1$, $F_n = F_{n-1} + F_{n-2}$ ($n \ge 2$); különböző páronként összegzett halmazoknál a Zeckendorf-felbontás és a bináris paritásvektorok ($2^k$) adnak direkt skatulyaelvi becslést.
- **Kettős leszámlálás, anagrammák és logikai szita.** Részhalmaz-párok fordított sorrendű leszámlálása ($\sum \binom{n}{k}\binom{k}{m} = \binom{n}{m}2^{n-m}$), ismétléses permutációk résekkel, és korlátos változós egyenletek / univerzális metszetek kizárása szitaformulával.

---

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

---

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

---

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

---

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

---

## 79. feladat

Bizonyítsd be, hogy minden pozitív egész szám felírható különböző Fibonacci számok összegeként.

**Megoldás.**

A Fibonacci-sorozat elemei: $F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, F_7 = 13, \dots$
A kétértelműség elkerülése végett tekintsük a szigorúan növekvő sorozatot a 2. tagtól:
$$f_1 = F_2 = 1, \quad f_2 = F_3 = 2, \quad f_3 = F_4 = 3, \quad f_4 = F_5 = 5, \quad f_5 = F_6 = 8, \quad \dots$$
ahol $f_k = F_{k+1}$ ($k \ge 1$).

Az állítást $N$ szerinti teljes indukcióval bizonyítjuk a **mohó algoritmus** segítségével:
- **Bázis:** $N = 1 = f_1 = F_2$ (vagy $F_1$), az állítás igaz.
- **Indukciós feltevés:** Tegyük fel, hogy minden $1 \le k < N$ egész szám felírható az $\{F_2, F_3, \dots\}$ sorozat különböző elemeinek összegeként.
- **Indukciós lépés:** Tekintsük az $N$ számot. Válasszuk ki a legnagyobb olyan $F_m$ Fibonacci-számot ($m \ge 2$), amely még nem haladja meg $N$-et:
  $$F_m \le N < F_{m+1}.$$
  - Ha $N = F_m$, akkor $N$ maga egy Fibonacci-szám, a felírás készen van.
  - Ha $N > F_m$, akkor szükségképpen $N \ge 4$ és $m \ge 4$ (hiszen $1 = F_2, 2 = F_3, 3 = F_4$), így képezve az $N' = N - F_m$ maradékot világos, hogy $1 \le N' < N$ és $F_{m-1} \ge F_3 = 2$.
    Az indukciós feltevés szerint $N'$ felírható a $\{F_2, F_3, \dots\}$ sorozat különböző elemeinek összegeként:
    $$N' = F_{i_1} + F_{i_2} + \dots + F_{i_r}, \quad \text{ahol } 2 \le i_1 < i_2 < \dots < i_r.$$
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

---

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

---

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

---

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

---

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

---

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
$$N = \binom{k}{2}^n - \sum_{i=1}^k |A_i| + \sum_{1 \le i < j \le k} |A_i \cap A_j| = \binom{k}{2}^n - k(k - 1)^n + \binom{k}{2}.$$

*(Ellenőrzés kis értékekre: $k = 3, n = 2$ esetén minden barát $2$-t kap $3$ képeslapból, így skatulyaelv szerint biztosan lesz közös lapjuk — és valóban $\binom{3}{2}^2 - 3 \cdot 2^2 + \binom{3}{2} = 9 - 12 + 3 = 0$. Ha viszont $k = 3, n = 3$, akkor a három barátnak a $\{1,2\}, \{2,3\}, \{1,3\}$ párokat oszthatjuk ki tetszőleges $3! = 6$ sorrendben, és a képletből is $3^3 - 3 \cdot 2^3 + 3 = 27 - 24 + 3 = 6$ adódik!)*

::: elmelet
**Elméleti háttér — szitaformula és metszetek leállása.** A szitaformula alkalmazásakor a magasabb rendű metszetek gyakran strukturális okokból üressé válnak: mivel egy személy kapacitása $2$ képeslap, semelyik személy nem kaphat $3$ közös képeslapot, így a háromszoros és magasabb metszetek mind $0$-k. A formula emiatt mindössze három tagból áll.
:::

# Kombinatorika 1 – 1. ZH (régi) – megoldások

### Kombinatorika 1 normál · 2023. október 21.

Alapfogalmak és tételek a feladatsorhoz:

- **Fibonacci-sorozat és Zeckendorf-felbontás.** $F_0 = 0$, $F_1 = 1$, $n \ge 2$ esetén $F_n = F_{n-1} + F_{n-2}$; a mohó algoritmus $F_2 = 1$-től induló különböző (sőt nem szomszédos) Fibonacci-számok összegére bont minden pozitív egészet.
- **Ismétléses permutáció és rések módszere.** Tiltott szomszédos blokkokat összevonással és komplementer elvvel, általános nem-szomszédságot a többi betű közti résekbe helyezéssel számolunk.
- **Logikai szita (részletesen korlátos változókra).** Ha több változón van felső korlát, a túlcsorduló változók halmazain alkalmazzuk a szitaformulát.
- **Skatulyaelv maradékosztály-láncokon és párosított paritás.** Párhuzamosan párosítható számláncokon a párok képezik a skatulyákat; páratlan számú és értékű paritásvektoroknál a $2^4 = 16$ osztály kényszerít ismétlődést.
- **Kettős leszámlálás, irányított gráfok és komplementer-érvelés.** Félkifokos/kifok-összeg ($\sum d^+ = \sum d^-$), komplementer gráf élszámkorlátai ($|E(\overline{G})| \le n - 2 \implies G$ összefüggő) és háromszög-kényszer ($\lfloor n^2/4 \rfloor$ felett van $K_3$).

---

## 1. feladat

Bizonyítsd be, hogy minden pozitív egész szám felírható különböző Fibonacci számok összegeként.

**Megoldás.**

A Fibonacci-sorozat: $F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, F_7 = 13, \dots$
A szigorúan növekvő tagokat $F_2 = 1$-től kezdve indexeljük, hogy ne használjunk két azonos értékű 1-est:
$$f_1 = F_2 = 1, \quad f_2 = F_3 = 2, \quad f_3 = F_4 = 3, \quad f_4 = F_5 = 5, \quad \dots$$

Az állítást $N$ szerinti teljes indukcióval igazoljuk:
- **Bázis:** $N = 1 = F_2$, kész.
- **Indukciós lépés:** Tegyük fel, hogy minden $k < N$ pozitív egész szám felírható az $\{F_2, F_3, \dots\}$ sorozat különböző elemeinek összegeként.
  Válasszuk ki a legnagyobb olyan $F_m$ Fibonacci-számot ($m \ge 2$), amelyre $F_m \le N$.
  - Ha $N = F_m$, akkor $N$ maga egy Fibonacci-szám.
  - Ha $N > F_m$, akkor szükségképpen $N \ge 4$ és $m \ge 4$ (hiszen $1 = F_2, 2 = F_3, 3 = F_4$), így az $N' = N - F_m$ maradékra $1 \le N' < N$ és $F_{m-1} \ge F_3 = 2$.
    Az indukciós feltevés szerint $N'$ felírható a $\{F_2, F_3, \dots\}$ sorozat különböző elemeinek összegeként:
    $$N' = F_{i_1} + F_{i_2} + \dots + F_{i_r}, \quad \text{ahol } 2 \le i_1 < i_2 < \dots < i_r.$$
    Mivel $F_m$ a maximális Fibonacci-szám $\le N$, a rákövetkező $F_{m+1} > N$. A Fibonacci-rekurzió miatt:
    $$N' = N - F_m < F_{m+1} - F_m = F_{m-1}.$$
    Mivel $N' < F_{m-1}$, a felbontásában szereplő minden tagra $F_{i_j} \le N' < F_{m-1} < F_m$.
    Ezért $i_r \le m - 2 < m$, tehát $F_m$ nem szerepelhet $N'$ felírásában.

Ezzel $N = F_m + F_{i_1} + \dots + F_{i_r}$ csupa különböző Fibonacci-szám összege. $\blacksquare$

::: elmelet
**Elméleti háttér — Zeckendorf-tétel és mohó felbontás.** A Fibonacci-sorozat rekurziója ($F_{m+1} - F_m = F_{m-1}$) biztosítja, hogy a mohó algoritmussal levont legnagyobb tag után maradó rész szigorúan kisebb, mint az azt megelőző Fibonacci-szám. Ez garantálja, hogy a felhasznált számok mind különbözők, sőt nem szomszédosak a Fibonacci-sorozatban (Zeckendorf-tétel).
:::

---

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

---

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

---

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

---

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

---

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

---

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

Alapfogalmak és tételek a feladatsorhoz:

- **Fibonacci-sorozat.** $F_0 = 0$, $F_1 = 1$, és $n \ge 2$ esetén $F_n = F_{n-1} + F_{n-2}$.
- **Kompozíciók (rendezett felbontások) és ismétléses kombináció.** Az $N$ szám $k$ pozitív összeadandóra való bontásainak száma $\binom{N-1}{k-1}$, tetszőleges számú tagra bontva $2^{N-1}$.
- **Skatulyaelv paritási és prefixösszeg-érveléssel.** Táblázatösszegeknél a kétszeres leszámlálás paritása ellentmondást adhat a teljes értéktartomány összegének paritásával; prefixösszegeknél ($s_0 = 0, s_1, \dots$) két azonos $\bmod\ m$ maradék ad $m$-mel osztható részösszeget.
- **Logikai szita (derangement) és kettős leszámlálás.** Fixpontmentes permutációk száma $D_n = n!\sum_{k=0}^n \frac{(-1)^k}{k!}$; a $\sum k^2 \binom{n}{k} = n(n+1)2^{n-2}$ azonosság „bizottság + elnök + titkár (akik egybeeshetnek)” leszámlálásával igazolható.
- **Leghosszabb út módszere ($\delta(G) \ge 3$).** Maximális egyszerű út végpontjának minden szomszédja az úton van, így három belső kör keletkezik, amelyek közül legalább egy páros hosszúságú.

---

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

---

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

---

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
     $$\sum_{k=2025}^{6075} k = \frac{2025 + 6075}{2} \cdot 4051 = 4050 \cdot 4051 = 16\,406\,550,$$
     ami **PÁROS** szám (hiszen a $4050$ páros)!
     *(Vagy paritással: az intervallum első száma 2025 (páratlan), utolsó száma 6075 (páratlan). A páratlan számok száma $\frac{6075 - 2025}{2} + 1 = 2026$, ami páros, így a páratlan számok összege páros, a párosaké páros, a teljes összeg páros.)*

4. **Ellentmondás:**
   A táblázat mezőinek összeadásából $\Sigma_{\text{összes}}$ páratlan, míg a feltételezett 4051 különböző érték összege páros.
   Ez lehetetlen, tehát az indirekt feltevés hamis: **nem lehet mind a 4051 összeg különböző**, vagyis biztosan van legalább két azonos összeg. $\blacksquare$

::: elmelet
**Elméleti háttér — kettős összegzés és paritási invariáns.** Amikor az értékek elméleti tartománya méretében megegyezik a minták számával, az injektivitás (különbözőség) szürjektivitást kényszerít ki: minden lehetséges értéknek pontosan egyszer kell előfordulnia. Ezt gyakran paritási ellentmondással cáfoljuk: a rendszert leíró összesített invariáns (itt $2S + \text{átló}$) paritása összevethető a teljes értékkészlet összegének paritásával.
:::

---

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

---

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

---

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

---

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

Alapfogalmak és tételek a feladatsorhoz:

- **Ismétléses kombináció alsó korláttal és hiányváltozóval.** Az $x_1 + \dots + x_k = m$ egyenlet nemnegatív megoldásainak száma $\binom{m+k-1}{k-1}$; egyenlőtlenségnél ($x_1 + \dots + x_k \le m$) az új $x_{k+1} = m - \sum x_i \ge 0$ hiányváltozóval $\binom{m+k}{k}$ megoldás adódik.
- **Ismétléses permutáció és rések módszere.** Azonos betűket tartalmazó szavak anagrammáinak száma $\frac{n!}{k_1!\dots k_m!}$; tiltott szomszédságnál a maradék betűk közti $m + 1$ résből választjuk ki a helyeket.
- **Kettős leszámlálás és lineáris rekurziók.** Ugyanazt a kitüntetett elemes struktúrát két irányból számoljuk meg; inhomogén vagy esetszétválasztásos rekurzióknál az utolsó lépés szerint bontunk, majd a karakterisztikus egyenlettel oldjuk meg.
- **Független csúcshalmazok, logikai szita és skatulyaelv.** Mohó színezéssel $\alpha(G) \ge \frac{|V(G)|}{\Delta(G) + 1}$; felülről korlátos összegproblémáknál a szitaformula kezeli a túlcsorduló változókat; részletösszegekkel ($s_0 = 0, \dots, s_m$) mindig található $m$-mel osztható összefüggő szakasz.

---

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

---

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

---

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

---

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

---

## 5. feladat

Legyen $n \ge 1$ egész. Bizonyítsd be, hogy minden olyan $4n$ csúcsú egyszerű gráfban, amelyben minden csúcs fokszáma legfeljebb 3, kiválasztható $n$ csúcs úgy, hogy a kiválasztott csúcsok közül semelyik kettő nincs éllel összekötve!

**Megoldás.**

*1. bizonyítás (színezéssel).* A gráf maximális fokszáma $\Delta \le 3$, ezért a mohó színezés szerint $\chi(G) \le \Delta + 1 \le 4$: a csúcsok kiszínezhetők $4$ színnel úgy, hogy szomszédos csúcsok különböző színűek. A négy színosztály a $4n$ csúcsot négy diszjunkt részre bontja, így a skatulyaelv szerint valamelyik osztályban legalább $\frac{4n}{4} = n$ csúcs van. Egy színosztályon belül nem fut él (független halmaz), tehát ennek bármely $n$ csúcsa megfelel. $\blacksquare$

*2. bizonyítás (mohó kiválasztással).* Válasszunk ki egy tetszőleges $v_1$ csúcsot, majd töröljük a gráfból $v_1$-et és **összes szomszédját** — ez legfeljebb $1 + 3 = 4$ csúcs. A maradék gráfból válasszunk ki egy $v_2$ csúcsot, töröljük őt és a (megmaradt) szomszédait, és így tovább. Minden lépésben legfeljebb $4$ csúcsot törlünk, így $n - 1$ lépés után még legalább $4n - 4(n-1) = 4 > 0$ csúcs marad, tehát az $n$-edik lépést is meg tudjuk tenni. A kiválasztott $v_1, \dots, v_n$ csúcsok függetlenek: ha $i < j$, akkor $v_j$ az $i$-edik lépés után is megmaradt, tehát nem szomszédja $v_i$-nek. $\blacksquare$

*Az állítás éles.* $n$ diszjunkt $K_4$ egy $4n$ csúcsú, $3$-reguláris gráf, amelyben minden $K_4$-ből legfeljebb egy csúcs választható, tehát $n + 1$ független csúcs már nincs.

::: elmelet
**Elméleti háttér — független halmazok és kromatikus szám.** Egy jó $k$-színezés színosztályai független halmazok, és együtt lefedik a csúcshalmazt; ezért $\alpha(G) \ge \frac{n}{\chi(G)}$, ahol $\alpha(G)$ a legnagyobb független csúcshalmaz mérete. A mohó színezés $\chi(G) \le \Delta(G) + 1$ korlátjával együtt: $\alpha(G) \ge \frac{n}{\Delta + 1}$. A mohó kiválasztás ugyanezt adja közvetlenül: minden kiválasztott csúcs legfeljebb $\Delta + 1$ csúcsot „fogyaszt el”. (Brooks tétele szerint, ha egy összefüggő gráf nem teljes gráf és nem páratlan kör, akkor $\chi \le \Delta$, így $\alpha \ge \frac{n}{\Delta}$ is igaz — de itt erre nincs szükség.)
:::

---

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

---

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

Alapfogalmak és tételek a feladatsorhoz:

- **Ismétléses kombináció (kompozíciók és nemcsökkenő sorozatok).** Az $y_1 + \dots + y_m = k$ egyenlet nemnegatív megoldásainak száma $\binom{k + m - 1}{m - 1}$, pozitív megoldásainak ($y_i \ge 1$) száma $\binom{k - 1}{m - 1}$.
- **Körkörös elrendezés és komplementer leszámlálás.** $n$ megkülönböztethető elem kerekasztal melletti elforgatástól eltekintett elrendezéseinek száma $(n-1)!$; összeragasztott blokkokkal és szimmetrikus tiltások kivonásával kezeljük a szomszédsági feltételeket.
- **Kettős leszámlálás és Vandermonde-azonosság.** Ugyanazt a kitüntetett elemes kombinatorikai konfigurációt két sorrendben számoljuk le (pl. női elnökös $n$-tagú bizottság); hasonlóan $\sum_{k=0}^r \binom{a}{k}\binom{b}{r-k} = \binom{a+b}{r}$.
- **Homogén lineáris rekurziók és szürjekciók.** Az állandó együtthatós lineáris rekurzió zárt alakja a karakterisztikus egyenlet gyökeiből adódik; $n$ elem $k$ megkülönböztethető nemüres halmazba történő beosztásainak száma a szitaformula segítségével $\sum_{j=0}^k (-1)^j \binom{k}{j}(k-j)^n$.
- **Maximális párosítás és kétdimenziós skatulyaelv.** Maximális párosítás minden $e$ éléhez a többi él csatlakozik, így nagy fokszámkorlát mellett alsó korlát adható $\nu(G)$-re; táblázatok kétszínű színezésénél az oszloponkénti skatulyaelv a sorpárok száma felett kényszerít monokromatikus téglalapot.

---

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

# Kombinatorika 1 – 2. ZH (2025) – megoldások

### Kombinatorika 1 normál · 2025. december 12.

Alapfogalmak és tételek a feladatsorhoz:

- **Euler-formula és nagy bőségű síkgráfok.** Összefüggő síkgráfra $n - e + t = 2$; ha a gráf tartalmaz kört és minden körének hossza legalább $p \ge 3$, akkor $pt \le 2e$, ahonnan $e \le \frac{p}{p-2}(n - 2)$.
- **Gráfparaméterek és Gallai-tételek.** Minden $n$ csúcsú gráfra $\alpha(G) + \tau(G) = n$, és izolált csúcsok nélkül $\nu(G) + \varrho(G) = n$; felső korlát $\alpha$-ra a klikk-partíció, teljes párosítással $\nu = \varrho = n/2$.
- **Dirac-tétel.** Ha egy $n \ge 3$ csúcsú egyszerű gráfban minden csúcs foka legalább $n/2$, akkor van benne Hamilton-kör.
- **Euler-séták és ceruzafelemelések.** Egy izolált csúcs nélküli összefüggő gráf $2k$ ($k \ge 1$) páratlan fokú csúccsal minimálisan $k$ élidegen vonallal rajzolható le ($k - 1$ ceruzafelemeléssel).
- **Turán-gráf és $k$-kromatikus gráfok élszáma.** Az $n$ csúcsú, $\chi(G) = k$ ($1 \le k \le n$) kromatikus számú egyszerű gráfok közül a kiegyensúlyozott osztályméretű teljes $k$ osztályú $T(n, k)$ Turán-gráfnak van a legtöbb éle.
- **Hall- és Frobenius-tétel.** Az $(A, B)$ osztályú páros gráfban pontosan akkor van teljes párosítás, ha $|A| = |B|$ és minden $X \subseteq A$-ra $|N(X)| \ge |X|$.
- **Petersen $2$-faktor-tétele.** Minden $2k$-reguláris ($k \ge 1$) egyszerű gráfban létezik feszítő $2$-reguláris részgráf ($2$-faktor), amely diszjunkt körök uniójára esik szét.

---

## 1. feladat

Milyen $n$-re létezik olyan $n$ csúcsú egyszerű síkgráf, amelyben minden kör hossza legalább 6, az élek száma legalább $\frac{3}{2}n$?

**Megoldás.**

**Egyetlen $n \ge 1$ értékre sem létezik ilyen gráf.** *(Természetesen nemüres gráfokat tekintünk, tehát $n \ge 1$.)*

Legyen $G$ egy $n \ge 1$ csúcsú, $e$ élű egyszerű síkgráf, amelyben minden kör hossza legalább $6$. Megmutatjuk, hogy ekkor szükségszerűen $e < \frac{3}{2}n$.

**1. eset: $G$ összefüggő.**

- Ha $G$ **körmentes**, akkor fa, így $e = n - 1$. Mivel $n \ge 1$, fennáll az
  $$e = n - 1 < \frac{3}{2}n$$
  egyenlőtlenség (hiszen $\frac{3}{2}n - (n - 1) = \frac{n}{2} + 1 > 0$).
- Ha $G$ **tartalmaz kört**, akkor egy síkbeli lerajzolásában legyen $t$ a tartományok száma. Mivel $G$ összefüggő és tartalmaz kört, minden egyes $T$ tartomány határvonala tartalmaz legalább egy kört. *(Valóban: ha valamely $T$ tartomány határán nem lenne kör, akkor minden határéle csak híd lehetne, így $T$ körbeérne mindegyikük két oldalán; ekkor az összefüggőség miatt $G$ minden éle ehhez a fához tartozna, ami ellentmond annak, hogy $G$-ben van kör.)* Mivel $G$-ben minden kör hossza legalább $6$, minden tartomány határának hossza (azaz a határán végigjárható zárt séta élszáma, a hidakat kétszer számolva) legalább $6$.

  Számoljuk össze kétféleképpen az illeszkedő $(\text{él}, \text{tartomány})$ párokat (minden hidat kétszer számolva annak a tartománynak a határán, amelyikbe benyúlik):
  - Tartományonként legalább $6$ határél van, így a párok száma legalább $6t$.
  - Minden él két oldalán egy-egy (esetleg azonos) tartomány fekszik, így minden él legfeljebb $2$-szer szerepel, vagyis a párok száma legfeljebb $2e$.

  Ebből:
  $$6t \le 2e \implies t \le \frac{e}{3}.$$
  Az összefüggő síkgráfokra érvényes **Euler-formula** szerint $n - e + t = 2$. Behelyettesítve a $t$-re kapott felső becslést:
  $$2 = n - e + t \le n - e + \frac{e}{3} = n - \frac{2}{3}e \implies \frac{2}{3}e \le n - 2 \implies e \le \frac{3}{2}n - 3 < \frac{3}{2}n.$$

**2. eset: $G$ nem összefüggő.**

Legyenek $G$ összefüggő komponensei $G_1, \dots, G_c$ ($c \ge 2$), amelyek csúcsszáma $n_1, \dots, n_c \ge 1$ és élszáma $e_1, \dots, e_c$ ($\sum_{i=1}^c n_i = n$, $\sum_{i=1}^c e_i = e$). Minden egyes $G_i$ komponens maga is összefüggő egyszerű síkgráf, amelyben minden kör hossza legalább $6$, így az 1. eset alapján minden $i = 1, \dots, c$-re $e_i < \frac{3}{2}n_i$. Ezeket összegezve:
$$e = \sum_{i=1}^{c} e_i < \sum_{i=1}^{c} \frac{3}{2}n_i = \frac{3}{2}n.$$
*(Alternatív indoklás: a $c$ komponenst a külső tartományon keresztül $c - 1$ új éllel összeköthetjük egyetlen összefüggő egyszerű síkgráffá $n$ csúccsal és $e' = e + c - 1 \ge e$ éllel úgy, hogy nem keletkezik új kör; így az 1. esetből $e \le e' < \frac{3}{2}n$.)*

Minden $n \ge 1$-re tehát $e < \frac{3}{2}n$, ami ellentmond az $e \ge \frac{3}{2}n$ feltételnek. Így egyetlen $n$-re sem létezik ilyen gráf. $\blacksquare$

::: elmelet
**Elméleti háttér — adott bőségű síkgráfok élszáma és kis fokú csúcs.** Ha egy összefüggő síkgráf tartalmaz kört, és legrövidebb körének hossza (a **bősége**) legalább $p \ge 3$, akkor a $pt \le 2e$ és az $n - e + t = 2$ Euler-formula együttesen adja az
$$e \le \frac{p}{p-2}(n - 2)$$
korlátot ($p = 3$-ra $e \le 3n - 6$, $p = 4$-re $e \le 2n - 4$, $p = 6$-ra $e \le \frac{3}{2}n - 3$). Ebből a kézfogási lemmával azonnal következik, hogy minden legalább $6$ bőségű egyszerű síkgráfban $\sum \deg(v) = 2e < 3n$, vagyis **mindig van legfeljebb $2$-edfokú csúcs** ($\delta(G) \le 2$, így a gráf $3$ színnel is mindig színezhető).
:::

---

## 2. feladat

Legyen a $G$ gráf csúcshalmaza a $8 \times 8$-as sakktábla mezőinek halmaza, és két mező között pontosan akkor legyen él, ha át lehet lépni egyikről a másikra futóval (a futó átlósan tud lépni, ÉNY, ÉK, DNY, DK irányokba, akármekkora távolságra). Mennyi $\alpha(G)$, $\tau(G)$, $\varrho(G)$, $\nu(G)$?

**Megoldás.**

**$\alpha(G) = 14$, $\tau(G) = 50$, $\nu(G) = 32$, $\varrho(G) = 32$.**

Indexeljük a sakktábla mezőit $(r, c)$ párokkal ($1 \le r, c \le 8$), ahol $r$ a sor, $c$ az oszlop sorszáma. A gráf csúcsszáma $|V(G)| = 64$. Két különböző $(r_1, c_1)$ és $(r_2, c_2)$ mező között pontosan akkor van él, ha ugyanazon az átlón fekszenek, azaz $r_1 + c_1 = r_2 + c_2$ (ÉK–DNY átló) vagy $r_1 - c_1 = r_2 - c_2$ (ÉNY–DK átló). Megjegyezzük, hogy $G$-ben nincs izolált csúcs (minden mezőnek legalább $7$ szomszédja van), így $\varrho(G)$ is értelmezett.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.45]
  % Bal abra: 14 fuggetlen futo
  \begin{scope}[xshift=0cm]
    \foreach \r in {0,2,4,6} {
      \foreach \c in {0,2,4,6} {
        \fill[black!12] (\c, \r) rectangle (\c+1, \r+1);
        \fill[black!12] (\c+1, \r+1) rectangle (\c+2, \r+2);
      }
    }
    \draw[thick] (0,0) rectangle (8,8);
    \foreach \k in {1,...,7} {
      \draw[black!30, thin] (\k, 0) -- (\k, 8);
      \draw[black!30, thin] (0, \k) -- (8, \k);
    }
    \foreach \c in {1,...,8} {
      \node[circle, draw=red!80!black, fill=red!25, inner sep=1.7pt, thick] at (\c-0.5, 0.5) {};
    }
    \foreach \c in {2,...,7} {
      \node[circle, draw=red!80!black, fill=red!25, inner sep=1.7pt, thick] at (\c-0.5, 7.5) {};
    }
    \node at (4, -0.75) {\footnotesize $\alpha(G) = 14$ független futó};
  \end{scope}

  % Jobb abra: teljes parositas 2x2-es blokkokban
  \begin{scope}[xshift=10.2cm]
    \foreach \r in {0,2,4,6} {
      \foreach \c in {0,2,4,6} {
        \fill[black!12] (\c, \r) rectangle (\c+1, \r+1);
        \fill[black!12] (\c+1, \r+1) rectangle (\c+2, \r+2);
      }
    }
    \draw[thick] (0,0) rectangle (8,8);
    \foreach \k in {1,3,5,7} {
      \draw[black!25, thin] (\k, 0) -- (\k, 8);
      \draw[black!25, thin] (0, \k) -- (8, \k);
    }
    \foreach \k in {2,4,6} {
      \draw[black!65, thick] (\k, 0) -- (\k, 8);
      \draw[black!65, thick] (0, \k) -- (8, \k);
    }
    \foreach \a in {0,1,2,3} {
      \foreach \b in {0,1,2,3} {
        \draw[blue!80!black, thick] (2*\b+0.5, 2*\a+0.5) -- (2*\b+1.5, 2*\a+1.5);
        \draw[red!80!black, thick] (2*\b+0.5, 2*\a+1.5) -- (2*\b+1.5, 2*\a+0.5);
        \fill[blue!80!black] (2*\b+0.5, 2*\a+0.5) circle (2.2pt);
        \fill[blue!80!black] (2*\b+1.5, 2*\a+1.5) circle (2.2pt);
        \fill[red!80!black] (2*\b+0.5, 2*\a+1.5) circle (2.2pt);
        \fill[red!80!black] (2*\b+1.5, 2*\a+0.5) circle (2.2pt);
      }
    }
    \node at (4, -0.75) {\footnotesize $\nu(G) = 32$ élű teljes párosítás};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

1. **Függetlenségi szám ($\alpha(G) = 14$):**
   - *Felső becslés ($\alpha(G) \le 14$):* Osszuk fel a $64$ mezőt a $15$ darab ÉK–DNY irányú átlóra:
     $$D_k = \{(r, c) : r + c = k\} \qquad (k = 2, 3, \dots, 16).$$
     Mindegyik $D_k$ klikket alkot $G$-ben, tehát egy $I$ független csúcshalmaz mindegyikből legfeljebb $1$ mezőt tartalmazhat. Továbbá a két sarokátló egy-egy mezője, $D_2 = \{(1, 1)\}$ és $D_{16} = \{(8, 8)\}$ ugyanazon az ÉNY–DK főátlón ($r - c = 0$) fekszik, vagyis éllel vannak összekötve. Így $|I \cap (D_2 \cup D_{16})| \le 1$, és a maradék $13$ átlóból ($D_3, \dots, D_{15}$) legfeljebb $1$-$1$ mező választható:
     $$|I| \le 1 + 13 = 14.$$
   - *Konstrukció ($14$ független futó):* Helyezzünk $8$ futót az első sor összes mezőjére: $(1, 1), (1, 2), \dots, (1, 8)$, és $6$ futót a nyolcadik sor belső mezőire: $(8, 2), (8, 3), \dots, (8, 7)$. Ellenőrizzük, hogy semelyik kettő nem üti egymást:
     - az első sor mezőin $r + c \in \{2, 3, \dots, 9\}$ és $r - c \in \{0, -1, \dots, -7\}$;
     - a nyolcadik sor kiválasztott mezőin $r + c \in \{10, 11, \dots, 15\}$ és $r - c \in \{6, 5, \dots, 1\}$.
     Mind a $14$ összeg ($r + c$) és mind a $14$ különbség ($r - c$) páronként különböző, tehát ez a $14$ mező független csúcshalmazt alkot. Így **$\alpha(G) = 14$**.

2. **Lefogó csúcsok minimális száma ($\tau(G) = 50$):**
   Az első **Gallai-tétel** szerint minden $n$ csúcsú gráfra $\alpha(G) + \tau(G) = n$, tehát:
   $$\tau(G) = 64 - 14 = \mathbf{50}.$$
   *(Közvetlenül is: a $D_2 \cup D_{16}, D_3, D_4, \dots, D_{15}$ halmazok $14$ páronként diszjunkt klikkre bontják $V(G)$-t, így egy lefogó csúcshalmaz mindegyikből legfeljebb egyetlen csúcsot hagyhat ki, vagyis $\tau(G) \ge 64 - 14 = 50$; a fenti $14$-elemű $I$ független halmaz komplementere, $V(G) \setminus I$ eléri ezt.)*

3. **Független élek maximális száma ($\nu(G) = 32$):**
   - *Felső becslés:* Mivel $64$ csúcs van, bármely párosítás legfeljebb $\frac{64}{2} = 32$ élt tartalmazhat ($\nu(G) \le 32$).
   - *Teljes párosítás konstrukciója:* Osszuk a $8 \times 8$-as sakktáblát $16$ darab diszjunkt $2 \times 2$-es négyzetre: az $(a, b)$ blokk ($1 \le a, b \le 4$) mezői $(2a-1, 2b-1)$, $(2a-1, 2b)$, $(2a, 2b-1)$, $(2a, 2b)$. Minden $2 \times 2$-es blokkban kössük párba a két-két átlósan szemközti mezőt:
     $$e_{a,b}^{(1)} = \big\{(2a-1, 2b-1),\, (2a, 2b)\big\}, \qquad e_{a,b}^{(2)} = \big\{(2a-1, 2b),\, (2a, 2b-1)\big\}.$$
     Mindkét pár egy-egy szabályos ($1$ hosszúságú átlós) futólépés, tehát valódi él $G$-ben. A $16 \cdot 2 = 32$ él páronként csúcsdiszjunkt és lefedi a sakktábla mind a $64$ mezőjét, azaz **teljes párosítás** $G$-ben. Így **$\nu(G) = 32$**.

4. **Lefedő élek minimális száma ($\varrho(G) = 32$):**
   Mivel $G$-ben nincs izolált csúcs, a második **Gallai-tétel** ($\nu(G) + \varrho(G) = |V(G)|$) szerint:
   $$\varrho(G) = 64 - 32 = \mathbf{32}.$$
   *(Ugyanez közvetlenül is nyilvánvaló: egy él legfeljebb $2$ csúcsot fed le, így $\varrho(G) \ge 64/2 = 32$, és a fenti $32$ élű teljes párosítás minden csúcsot lefed.)* $\blacksquare$

::: elmelet
**Elméleti háttér — sakkgráfok és blokkos párosítások.** Az $N \times N$-es sakktáblán ($N \ge 2$) a futógráf két izomorf komponensre esik (világos és sötét mezők). A fenti gondolatmenettel általánosan $\alpha = 2N - 2$ ($N \ge 2$), $\tau = N^2 - 2N + 2$, és páros $N$ esetén a $2 \times 2$-es blokkos felbontás azonnal $\nu = \varrho = N^2/2$-t ad. (Páratlan $N$-re mindkét színosztály páratlan méretű — $\frac{N^2+1}{2}$ és $\frac{N^2-1}{2}$ —, ezért teljes párosítás nem létezhet, hanem mindkét komponensből $1$-$1$ csúcs kimarad.)
:::

---

## 3. feladat

A boltban színes gyöngyöket vásároltunk, mégpedig úgy, hogy minden színből a vásárolt gyöngyöknek kevesebb, mint a fele készült ugyanabból a színből. Bizonyítsuk be, hogy lehet olyan nyakláncot készíteni az összes gyöngy felhasználásával, amelyben azonos színű gyöngyök nem kerülnek egymás mellé!

**Megoldás.**

Jelölje $n$ a vásárolt gyöngyök összes számát. Először ellenőrizzük, hogy szükségképpen $n \ge 3$ (ha egyáltalán vásároltunk gyöngyöt):
- $n = 1$ esetén az egyetlen gyöngy színéből $1 > \frac{1}{2}$ darab van, ami ellentmond a feltételnek;
- $n = 2$ esetén az előforduló színek mindegyikéből legalább $1 = \frac{2}{2}$ darab van, ami szintén nem szigorúan kevesebb a felénél.

Tehát $n \ge 3$.

Készítsük el a következő $G = (V, E)$ egyszerű gráfot:
- a csúcshalmaz $V$ legyen a $n$ darab megvásárolt gyöngy (minden gyöngy egy-egy megkülönböztetett csúcs);
- két különböző csúcsot (gyöngyöt) pontosan akkor kössünk össze éllel, ha **különböző színűek**.

Egy az összes gyöngyből álló olyan nyaklánc, amelyben semelyik két szomszédos gyöngy nem azonos színű, pontosan a $G$ gráf egy **Hamilton-körének** felel meg (a nyaklánc zárt körében minden gyöngy a két szomszédjával van összekötve).

Becsüljük meg egy tetszőleges $v \in V$ csúcs fokszámát! Ha $v$ színe a $c$ szín, és ebből a színből összesen $k_c$ gyöngy van, akkor $v$ pontosan az összes többi színű gyönggyel szomszédos:
$$\deg(v) = n - k_c.$$
A feladat feltétele szerint minden színre $k_c < \frac{n}{2}$, így minden $v \in V$ csúcsra
$$\deg(v) = n - k_c > n - \frac{n}{2} = \frac{n}{2}.$$

Alkalmazzuk a **Dirac-tételt**, amely kimondja: *ha egy $n \ge 3$ csúcsú egyszerű gráfban minden csúcs foka legalább $\frac{n}{2}$, akkor a gráfban létezik Hamilton-kör.*

Mivel $G$ egyszerű gráf, csúcsszáma $n \ge 3$, és minden csúcsára $\deg(v) > \frac{n}{2}$ (speciálisan $\deg(v) \ge \frac{n}{2}$), a Dirac-tétel feltételei teljesülnek. Tehát $G$-ben létezik Hamilton-kör, vagyis a gyöngyök felfűzhetők egy olyan nyakláncra, amelyben szomszédos gyöngyök különböző színűek. $\blacksquare$

::: elmelet
**Elméleti háttér — Dirac tétele és a feltétel élessége.** A feladat modelljében $G$ valójában egy teljes többrészes gráf ($K_{k_1, k_2, \dots, k_m}$). Érdekesség, hogy a feltétel valójában gyengíthető $k_c \le \lfloor n/2 \rfloor$-re is $n \ge 3$ mellett: páros $n = 2m$ és $k_c = m$ esetén még mindig igaz marad $\deg(v) \ge n/2$, így Dirac tétele továbbra is biztosítja a Hamilton-kört (pl. $m$ piros és $m$ kék gyöngy váltakozva felfűzhető). Páratlan $n = 2m + 1$ esetén viszont $k_c = m + 1$ mellett a skatulyaelv miatt a körön már biztosan lenne két szomszédos azonos színű gyöngy. A szigorú $k_c < n/2$ feltétel automatikusan kizárja az $n = 2$ (1 piros, 1 kék) esetet is, ahol $2$ hosszú kör nem létezik.
:::

---

## 4. feladat

Legalább hányszor kell felemelni a ceruzát a $K_{29,60}$ teljes páros gráf lerajzolása közben? (Egy megrajzolt vonalat keresztezhetünk, de nem haladhatunk rajta.)

**Megoldás.**

**Legalább $29$-szer kell felemelni a ceruzát.**

A $K_{29,60}$ gráf összefüggő (és nincs izolált csúcsa), két csúcsosztályában $29$, illetve $60$ csúcs van:
- a $29$ elemű osztály minden csúcsának foka $60$ (**páros**);
- a $60$ elemű osztály minden csúcsának foka $29$ (**páratlan**).

A gráfban tehát pontosan $60$ darab páratlan fokú csúcs található.

1. **Alsó becslés ($\ge 29$ felemelés):**
   A feladat feltétele szerint egyetlen megrajzolt élen sem haladhatunk végig többször, ezért minden ceruzafelemelés nélküli folytonos szakasz a gráf egy **vonala** (élismétlés nélküli sétája). Ha a ceruzát rajzolás közben $m$-szer emeljük fel, akkor a gráf összes élét $m + 1$ darab élidegen vonallal fedjük le.

   Tekintsünk egy tetszőleges vonalat e fedésből: bármely közbülső csúcson áthaladva a vonal $2$-vel (páros számmal) járul hozzá a csúcs fokszámához, így egy csúcson páratlan számú élt csak a vonal két végpontja (ha a vonal nyílt, azaz a kezdő- és végpont különböző) kaphat belőle. Egy vonal tehát legfeljebb $2$ páratlan fokú csúcs fokparitását teheti páratlanná. Mivel $60$ páratlan fokú csúcs van, és minden él pontosan egy vonalhoz tartozik, legalább $\frac{60}{2} = 30$ vonal szükséges:
   $$m + 1 \ge 30 \implies m \ge 29.$$

2. **Megvalósíthatóság ($29$ felemeléssel):**
   Párosítsuk össze a $60$ páratlan fokú csúcsot $30$ diszjunkt párba, és kössük össze mindegyik párt egy-egy új, „fiktív” éllel. Az így kapott $G'$ gráf továbbra is összefüggő, és minden csúcsának foka páros ($60$, illetve $30$), ezért **Euler tétele** szerint létezik benne **zárt Euler-vonal** (zárt Euler-séta).

   Ha ebből a körbejárásból elhagyjuk a $30$ fiktív élt, a körséta pontosan $30$ darab élidegen vonalra szakad szét, amelyek együttesen lefedik $K_{29,60}$ minden élét (a lerajzolást az egyik fiktív él utáni csúcsnál kezdjük el). Ezt a $30$ vonalat egymás után megrajzolva pontosan $30 - 1 = 29$-szer kell felemelnünk a ceruzát. $\blacksquare$

::: elmelet
**Elméleti háttér — minimális vonalfedés és ceruzafelemelés.** Ha egy izolált csúcsok nélküli összefüggő gráfban $2k$ ($k \ge 1$) páratlan fokú csúcs van, akkor élei minimálisan $k$ élidegen vonalra bonthatók fel, ami $k - 1$ ceruzafelemelésnek felel meg. ($k = 0$ vagy $k = 1$ esetén $1$ zárt, illetve nyílt Euler-vonal elegendő, $0$ felemeléssel.)
:::

---

## 5. feladat

Legfeljebb hány éle lehet egy $n$ csúcsú 2 kromatikus számú gráfnak? És egy $n$ csúcsú $k$ kromatikus számú gráfnak?

**Megoldás.**

Egyszerű gráfokról van szó (ha többszörös élek megengedettek lennének, két különböző színű csúcs között végtelen sok él futhatna a kromatikus szám megváltozása nélkül).

- **2 kromatikus számú $n$ csúcsú gráf ($n \ge 2$):** legfeljebb **$\left\lfloor \dfrac{n^2}{4} \right\rfloor = \left\lfloor \dfrac{n}{2} \right\rfloor \cdot \left\lceil \dfrac{n}{2} \right\rceil$** éle lehet. *(Az $n = 1$ esetben nem létezik $2$ kromatikus számú gráf, mert $\chi(K_1) = 1$.)*
- **$k$ kromatikus számú $n$ csúcsú gráf ($1 \le k \le n$):** legfeljebb
  $$e\big(T(n, k)\big) = \binom{n}{2} - r\binom{q + 1}{2} - (k - r)\binom{q}{2} = \frac{n^2 - r(q+1)^2 - (k - r)q^2}{2}$$
  éle lehet, ahol $n = qk + r$ ($q = \lfloor n/k \rfloor$, $0 \le r < k$), vagyis a $T(n, k)$ **Turán-gráf** élszáma a maximum. *(Ha $k > n$, nincs $n$ csúcsú $k$ kromatikus számú gráf.)*

**Bizonyítás.**

1. **A $\chi(G) = 2$ eset ($n \ge 2$):**
   Mivel $\chi(G) = 2$, a gráf csúcshalmaza felbontható két diszjunkt független színosztályra: $V(G) = A \cup B$, $|A| = a$, $|B| = b$, ahol $a + b = n$ ($a, b \ge 1$). Mivel sem $A$-n, sem $B$-n belül nem fut él, és az egyszerűség miatt két különböző osztálybeli csúcs között legfeljebb egy él lehet,
   $$e(G) \le a \cdot b.$$
   A számtani és mértani közép közötti egyenlőtlenség alapján:
   $$a \cdot b \le \left(\frac{a + b}{2}\right)^2 = \frac{n^2}{4}.$$
   Mivel $e(G)$ egész szám, $e(G) \le \left\lfloor \frac{n^2}{4} \right\rfloor$.

   *Elérhetőség:* Válasszuk a $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$ teljes páros gráfot. Ennek élszáma $\lfloor n/2 \rfloor \cdot \lceil n/2 \rceil$: páros $n = 2m$-re $m^2 = \frac{n^2}{4}$, páratlan $n = 2m+1$-re $m(m+1) = \frac{n^2 - 1}{4} = \left\lfloor \frac{n^2}{4} \right\rfloor$. Mivel $n \ge 2$, mindkét osztály nemüres, így van benne él, tehát $\chi(K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}) = 2$.

2. **Az általános $\chi(G) = k$ eset ($1 \le k \le n$):**
   Ha $k = 1$, a gráfban egyáltalán nincs él, így a maximum $0 = e(T(n, 1))$. Legyen most $2 \le k \le n$.

   Mivel $\chi(G) = k$, a csúcshalmaz felbontható $k$ darab nemüres, diszjunkt, független színosztályra: $V(G) = V_1 \cup \dots \cup V_k$, méreteik legyenek $n_1, \dots, n_k \ge 1$ ($\sum_{i=1}^k n_i = n$). (Ha valamelyik osztály üres lenne, $\chi(G) \le k - 1$ volna.) Az osztályokon belül nincs él, így a $K_n$ összes $\binom{n}{2}$ éléből legalább az osztályokon belüli élek hiányoznak:
   $$e(G) \le \binom{n}{2} - \sum_{i=1}^{k} \binom{n_i}{2}.$$
   Rögzített $(n_1, \dots, n_k)$ mellett az egyenlőséget a teljes $k$ osztályú gráf éri el.

   Belátjuk, hogy a $k$ osztályú $n$ csúcsú gráfok közül a kiegyensúlyozott osztályméretű **Turán-gráfnak**, $T(n, k)$-nak van a legtöbb éle: tegyük fel, hogy egy maximális élszámú $k$ osztályú gráfban van két osztály $a$ és $b$ mérettel, amelyekre $a \ge b + 2$. Ha a nagyobb osztályból átteszünk egy $x$ csúcsot a kisebbikbe (és összekötjük a régi osztálytársaival, míg az új osztálytársaival való éleit töröljük), akkor $x$ elveszít $b$ élt és nyer $a - 1$ élt, a többi él nem változik. Az élszám így $(a - 1) - b \ge 1$-gyel nő, ami ellentmond a maximalitásnak.

   Tehát a maximumot adó osztályméretek legfeljebb $1$-gyel térhetnek el egymástól: $n = qk + r$ ($0 \le r < k$) esetén pontosan $r$ osztály mérete $q + 1 = \lceil n/k \rceil$, és $k - r$ osztály mérete $q = \lfloor n/k \rfloor$. Ez éppen a $T(n, k)$ Turán-gráf, amelynek élszáma:
   $$e\big(T(n, k)\big) = \binom{n}{2} - r\binom{q + 1}{2} - (k - r)\binom{q}{2} = \frac{n^2 - r(q+1)^2 - (k - r)q^2}{2}.$$
   *(Az utolsó alak az $\binom{n}{2} - \sum \binom{n_i}{2} = \frac{n(n-1) - \sum (n_i^2 - n_i)}{2} = \frac{n^2 - \sum n_i^2}{2}$ azonosságból adódik, hiszen $\sum n_i = n$.)*

   *Ellenőrzés, hogy $\chi(T(n, k)) = k$:* Mivel $k \le n$, teljesül, hogy $q = \lfloor n/k \rfloor \ge 1$, tehát mind a $k$ színosztály nemüres. Mivel $T(n, k)$ teljes $k$ osztályú, minden osztályból egy-egy csúcsot választva egy $K_k$ klikket kapunk, így $\chi(T(n, k)) \ge \omega(T(n, k)) = k$, másrészt $k$-színezhető, tehát valóban $\chi(T(n, k)) = k$. $\blacksquare$

::: elmelet
**Elméleti háttér — Turán-gráf és a gyengébb felső korlát.** A Cauchy–Schwarz-egyenlőtlenség szerint $\sum_{i=1}^k n_i^2 \ge \frac{1}{k}\big(\sum_{i=1}^k n_i\big)^2 = \frac{n^2}{k}$, amiből adódik a jól ismert zárt felső becslés:
$$e\big(T(n, k)\big) \le \frac{n^2}{2}\left(1 - \frac{1}{k}\right).$$
Fontos megjegyezni, hogy ez a felső becslés $k \mid n$ esetén pontos, és $k = 2$-re az egészrésze is mindig pontos ($\lfloor n^2/4 \rfloor$), azonban nagyobb $k$-ra az egészrész már eltérhet $e(T(n, k))$-tól! Például $n = 12, k = 8$ esetén a osztályméretek $2,2,2,2,1,1,1,1$, így $e(T(12,8)) = \frac{144 - 20}{2} = 62$, miközben $\lfloor (1 - 1/8)\cdot 72 \rfloor = 63$. Ezért $k$ kromatikus számú gráfra a pontos válasz a $T(n, k)$ élszáma. Turán tétele ennél is erősebb: $e(T(n, k))$ még az összes $K_{k+1}$-mentes gráf között is a maximum.
:::

---

## 6. feladat

A 100 hektáros Margit-sziget 100 db egyenként 1 hektáros parcellából áll. A nyulak pártja 10 db, egyenként 10 parcellából álló nyúl kerületre osztja a szigetet, és hasonlóan jár el a vadkacsák pártja is, mely a nyulak akciójáról mit sem sejtve, 10 db, egyenként 10 parcellából álló vadkacsa kerületet hoz létre. A Bölcs Vezető feladata, hogy a 10 tagú kutyák pártja minden tagjának kiutaljon egy-egy különböző nyúl kerületet, illetve egy-egy különböző vadkacsa kerületet, vadászterületként. Szét tudja-e osztani Bölcs Vezető úgy a kerületeket, hogy minden kutya olyan parcellára tudja állítani az ólját, mely egyszerre tartozik a neki kiosztott nyúl és a neki kiosztott vadkacsa kerülethez?

**Megoldás.**

**Igen, a Bölcs Vezető mindig szét tudja osztani a kerületeket a kívánt módon.**

Jelölje $A = \{R_1, R_2, \dots, R_{10}\}$ a $10$ nyúl kerület, $B = \{D_1, D_2, \dots, D_{10}\}$ pedig a $10$ vadkacsa kerület halmazát. Mind az $A$-beli, mind a $B$-beli kerületek páronként diszjunktak, mindegyik $10$ parcellából áll, és együtt lefedik a sziget mind a $100$ parcelláját.

Tekintsük azt a $G = (A, B, E)$ egyszerű páros gráfot, amelyben egy $R_i \in A$ nyúl kerületet és egy $D_j \in B$ vadkacsa kerületet pontosan akkor kötünk össze éllel, ha van közös parcellájuk, azaz $R_i \cap D_j \ne \emptyset$.

A Bölcs Vezető pontosan akkor tudja a $10$ kutyának kiutalni az $(R_i, D_{\pi(i)})$ kerületpárokat úgy, hogy mindegyik kutya kapjon egy-egy különböző nyúl és egy-egy különböző vadkacsa kerületet, és minden kijelölt párnak legyen közös parcellája, ha $G$-ben létezik **teljes párosítás**.

Ellenőrizzük a **Frobenius-tétel** (a teljes párosításokra vonatkozó **Hall-tétel**) feltételeit:
1. $|A| = |B| = 10$.
2. **Hall-feltétel:** Legyen $X \subseteq A$ tetszőleges részhalmaz, mérete legyen $|X| = m$ ($0 \le m \le 10$), és jelölje $N(X) \subseteq B$ az $X$ szomszédainak halmazát $G$-ben (vagyis azon vadkacsa kerületeket, amelyek metszenek legalább egy $X$-beli nyúl kerületet).
   - Mivel a nyúl kerületek páronként diszjunktak és mindegyik $10$ parcellából áll, az $X$-beli kerületek uniójában, $\bigcup_{R \in X} R$-ben pontosan **$10m$** parcella található.
   - E $10m$ parcella mindegyike tartozik valamelyik vadkacsa kerülethez is; ha egy $p \in R$ ($R \in X$) parcella a $D \in B$ vadkacsa kerületben van, akkor $p \in R \cap D \ne \emptyset$, tehát $D \in N(X)$. Így
     $$\bigcup_{R \in X} R \subseteq \bigcup_{D \in N(X)} D.$$
   - Mivel a vadkacsa kerületek is páronként diszjunktak és egyenként $10$ parcellásak, a jobb oldalon legfeljebb $10|N(X)|$ parcella van. Összevetve:
     $$10m = \left|\bigcup_{R \in X} R\right| \le \left|\bigcup_{D \in N(X)} D\right| = 10|N(X)| \implies |N(X)| \ge m = |X|.$$

A Hall-feltétel tehát minden $X \subseteq A$-ra teljesül, így a **Frobenius-tétel** szerint $G$-ben létezik teljes párosítás. Ha a párosítás $10$ éléhez tartozó $(R_i, D_j)$ kerületpárokat kiosztjuk a $10$ kutya között, minden kutya az $R_i \cap D_j \ne \emptyset$ metszet valamely parcellájára állíthatja az ólját. $\blacksquare$

::: elmelet
**Elméleti háttér — a multigráfos nézőpont és Kőnig tétele.** Ha az $A$ és $B$ osztályok között **minden egyes parcella** helyett egy-egy élt húzunk (az őt tartalmazó nyúl és vadkacsa kerület közé), egy $100$ élű, **$10$-reguláris páros multigráfot** kapunk (mert minden kerület $10$ parcellás). Egy $r$-reguláris ($r \ge 1$) páros multigráfban is mindig teljesül a Hall-feltétel ($r|X| = e(X, N(X)) \le r|N(X)| \implies |N(X)| \ge |X|$), sőt Kőnig élszínezési tétele alapján az élek $10$ darab diszjunkt teljes párosításra oszthatók — vagyis ha $10$ egymást követő napon akarnának új területpárokat kiosztani úgy, hogy minden parcellát pontosan egyszer használjanak, az is lehetséges volna!
:::

---

## 7. feladat

Egy társaságban mindenki 4 másik embert ismer (az ismeretség kölcsönös). Bizonyítsd be, hogy leültethetők néhány körasztal köré úgy, hogy mindenki ismerje mindkét szomszédját (minden asztal körül legalább három ember üljön)!

**Megoldás.**

Tekintsük az ismeretségi gráfot, $G$-t: ez egy véges, egyszerű, **$4$-reguláris** gráf. A feladat feltétele azt jelenti, hogy létezik $G$-ben egy olyan feszítő részgráf $H$, amelynek minden csúcsa $2$-edfokú (egy ún. **$2$-faktor**), hiszen egy véges, egyszerű, $2$-reguláris gráf minden összefüggő komponense egy legalább $3$ hosszú kör — ezek mentén ültetjük le a társaságot az egyes körasztalok köré.

*1. bizonyítás (Petersen $2$-faktor-tétele, csúcsszétvágással).*

1. **Euler-körséta és irányítás.** Mivel $G$ minden csúcsának foka $4$, vagyis **páros**, ezért $G$ minden összefüggő komponensében létezik zárt Euler-séta. Válasszunk minden komponensben egyet, és irányítsuk meg $G$ éleit a séta bejárási irányának megfelelően. Mivel a zárt Euler-séta minden $v$ csúcsba pontosan annyiszor lép be, ahányszor kilép onnan, és $v$ összes $4$ élén egyszer halad át, az irányított gráfban minden $v \in V(G)$ csúcsra
   $$d^+(v) = d^-(v) = 2.$$
2. **Páros gráf készítése.** Készítsünk egy $B$ páros gráfot, amelynek két csúcsosztálya $V^+ = \{v^+ : v \in V(G)\}$ és $V^- = \{v^- : v \in V(G)\}$. Minden irányított $u \to v$ élhez vegyünk fel egy $\{u^+, v^-\}$ élt $B$-ben. Ekkor $B$ egy **$2$-reguláris egyszerű páros gráf** (egyszerű, mert $G$ is egyszerű, így minden $\{u, v\}$ él csak egyetlen irányban szerepelt az irányítás után).
3. **Teljes párosítás és visszaalakítás.** A reguláris páros gráfokra vonatkozó tétel (Frobenius-tétel) szerint minden $r$-reguláris ($r \ge 1$) páros gráfban létezik **teljes párosítás** $M$. Húzzuk össze újra a $v^+$ és $v^-$ csúcsokat $v$-vé, és tartsuk meg $G$-ben az $M$ éleinek megfelelő éleket; jelölje ezt a feszítő részgráfot $H$.
   - Minden $v \in V(G)$ csúcsból pontosan egy $M$-beli él indul ki ($v^+$ párja) és pontosan egy $M$-beli él érkezik bele ($v^-$ párja), tehát $\deg_H(v) = 2$.
   - Nem keletkezhet kétszeres él (vagy $2$-hosszú kör): mivel $G$ egyszerű, az $\{u, v\}$ élnek csak egyetlen iránya létezik az irányítás után, így $\{u^+, v^-\}$ és $\{v^+, u^-\}$ közül legfeljebb az egyik szerepelhet $B$-ben.
4. **Körökre bontás.** Így $H$ egy véges, egyszerű, $2$-reguláris gráf, amely tehát diszjunkt, legalább $3$ csúcsú körök uniója. Minden kört egy-egy körasztal köré ültetve mindenki ismeri mindkét szomszédját, és minden asztalnál legalább $3$-an ülnek. $\blacksquare$

*2. bizonyítás (közvetlenül, a zárt Euler-séta éleinek váltakozó színezésével).*

Mivel $G$ $4$-reguláris, minden $C$ összefüggő komponensében a csúcsszám $n_C$-re a kézfogási lemma alapján
$$2|E(C)| = 4n_C \implies |E(C)| = 2n_C,$$
ami **páros szám**. Mivel $C$ minden foka páros ($4$), létezik benne $e_1, e_2, \dots, e_{2n_C}$ zárt Euler-séta. Színezzük a páratlan indexű éleket ($e_1, e_3, \dots, e_{2n_C-1}$) **pirosra**, a páros indexűeket ($e_2, e_4, \dots, e_{2n_C}$) **kékre**.

Mivel $2n_C$ páros, a séta záródásánál ($e_{2n_C}$ után $e_1$) is különböző színű élek találkoznak: bármely csúcson áthaladva a séta egy bizonyos színű élen érkezik és a másik színű élen távozik. Mivel minden $v \in V(C)$ foka $4$, a séta pontosan kétszer halad át $v$-n, minden áthaladásnál $1$ piros és $1$ kék élt érintve — így összességében minden $v$ csúcsra pontosan **$2$ piros** és **$2$ kék** él illeszkedik. A piros élek tehát minden komponensben (így az egész $G$-ben is) egy egyszerű, $2$-reguláris feszítő részgráfot alkotnak, amely diszjunkt, legalább $3$ hosszú körökre bomlik szét. $\blacksquare$

::: elmelet
**Elméleti háttér — a két bizonyítás hatóköre.** A 2. bizonyítás azért működik ilyen elemi módon $4$-reguláris gráfra, mert minden komponens élszáma $2n_C$ (mindig páros!), és minden csúcs foka kettéosztva éppen $2$-t ad ($4 / 2 = 2$). Ha azonban mindenki $6$ másik embert ismerne, a 2. bizonyítás már nem alkalmazható (az élszám $3n_C$ páratlan is lehet, felezve pedig $3$-reguláris részgráfot adna, nem $2$-regulárist), míg az 1. bizonyítás (Petersen $2$-faktor-tétele) tetszőleges $2k$-reguláris gráfra ($k \ge 1$) változatlanul működik!
:::
