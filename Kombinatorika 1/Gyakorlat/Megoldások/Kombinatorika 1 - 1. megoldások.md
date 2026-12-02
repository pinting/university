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
