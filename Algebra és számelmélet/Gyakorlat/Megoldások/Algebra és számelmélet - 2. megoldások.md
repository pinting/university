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
