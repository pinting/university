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
