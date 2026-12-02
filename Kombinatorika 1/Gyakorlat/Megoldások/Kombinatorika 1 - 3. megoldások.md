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
