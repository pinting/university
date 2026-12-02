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
