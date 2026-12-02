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
