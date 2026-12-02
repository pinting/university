# Analízis 1 – 4. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

Alapfogalmak és tételek a feladatsorhoz:
- **Számsorozat határértéke:** Az $(a_n)$ sorozat **konvergál** az $a \in \mathbb{R}$ számhoz ($\lim_{n \to \infty} a_n = a$, vagy $a_n \to a$), ha
  $$\forall \varepsilon > 0\ \exists n_\varepsilon \in \mathbb{N}\ \forall n \ge n_\varepsilon : |a_n - a| < \varepsilon.$$
  (Szavakban: az $a$ bármely $\varepsilon$ sugarú $B(a, \varepsilon)$ környezetén kívül csak véges sok tagja van a sorozatnak.) Ha nincs ilyen $a \in \mathbb{R}$, a sorozat **divergens**.
- **Végtelen határérték:** $a_n \to +\infty$, ha $\forall K \in \mathbb{R}\ \exists N \in \mathbb{N}\ \forall n \ge N : a_n > K$ (és $a_n \to -\infty$ hasonlóan $a_n < K$-val).
- **Alaptételek:**
  1. Konvergens sorozat határértéke **egyértelmű**, és minden konvergens sorozat **korlátos**.
  2. **Monoton sorozatok tétele:** Monoton növekvő és felülről korlátos (illetve monoton csökkenő és alulról korlátos) sorozat konvergens.
  3. **Rendőrelv:** Ha egy indextől kezdve $b_n \le a_n \le c_n$, és $b_n \to L$, $c_n \to L$, akkor $a_n \to L$.
  4. **Nevezetes határértékek:** $\frac{1}{n^p} \to 0$ ($p > 0$), $\sqrt[n]{c} \to 1$ ($c > 0$), $\sqrt[n]{n} \to 1$, $q^n \to 0$ ($|q| < 1$).

---

## 34. feladat

Legyen $a_1 = 1$ és $a_{n+1} = \sqrt{2a_n + 3}$. Bizonyítsuk be, hogy $a_n \le a_{n+1}$ $\forall n \in \mathbb{N}$-re.

**Megoldás.**

### 1. A sorozat jóldefiniáltsága ($a_n > 0$)

Először ellenőrizzük, hogy a négyzetgyök alatti kifejezés soha nem válik negatívvá! Teljes indukcióval azonnal adódik, hogy minden $n \in \mathbb{N}$-re $a_n \ge 1 > 0$:
- $n = 1$: $a_1 = 1 \ge 1$.
- Ha $a_n \ge 1$, akkor $2a_n + 3 \ge 5 > 0$, tehát $a_{n+1} = \sqrt{2a_n + 3} \ge \sqrt{5} > 1$.
Így a sorozat minden tagja létezik és pozitív.

### 2. A monoton növekedés bizonyítása ($a_n \le a_{n+1}$)

Bizonyítsunk **teljes indukcióval** $n \in \mathbb{N}$-re!

- **Kezdőlépés ($n = 1$):**
  $a_1 = 1$, míg $a_2 = \sqrt{2a_1 + 3} = \sqrt{2 \cdot 1 + 3} = \sqrt{5} \approx 2{,}236$.
  Mivel $1 < 5$, azért $1 = \sqrt{1} < \sqrt{5}$, azaz $a_1 \le a_2$ (sőt szigorúan $a_1 < a_2$).
- **Indukciós feltevés:**
  Tegyük fel, hogy egy adott $n \in \mathbb{N}$-re teljesül az $a_n \le a_{n+1}$ egyenlőtlenség.
- **Indukciós lépés ($n \to n + 1$):**
  Szorozzuk meg az indukciós feltevést $2$-vel ($> 0$) és adjunk hozzá $3$-at:
  $$a_n \le a_{n+1} \implies 2a_n \le 2a_{n+1} \implies 2a_n + 3 \le 2a_{n+1} + 3.$$
  Mivel mindkét oldal pozitív és a $t \mapsto \sqrt{t}$ függvény a $[0, +\infty)$ halmazon szigorúan monoton növekszik ($0 \le u \le v \implies \sqrt{u} \le \sqrt{v}$, hiszen $(\sqrt{v} - \sqrt{u})(\sqrt{v} + \sqrt{u}) = v - u \ge 0$), gyököt vonva:
  $$a_{n+1} = \sqrt{2a_n + 3} \le \sqrt{2a_{n+1} + 3} = a_{n+2}.$$
  A teljes indukció elve szerint $a_n \le a_{n+1}$ minden $n \in \mathbb{N}$-re igaz (sőt $a_1 < a_2$-ből ugyanígy $a_n < a_{n+1}$ szigorú növekedés is adódik). $\blacksquare$

*(Kiegészítés — a sorozat korlátossága és határértéke: Indukcióval az is igazolható, hogy $a_n < 3$ minden $n$-re: $a_1 = 1 < 3$, és ha $a_n < 3$, akkor $a_{n+1} = \sqrt{2a_n + 3} < \sqrt{2\cdot 3 + 3} = \sqrt{9} = 3$. Mivel $(a_n)$ monoton növekvő és felülről korlátos, konvergens: legyen $A = \lim_{n \to \infty} a_n$. Ekkor $A \ge a_1 = 1$, és a rekurzióban határértéket véve $A = \sqrt{2A + 3} \implies A^2 - 2A - 3 = 0 \implies (A - 3)(A + 1) = 0$. Mivel $A \ge 1$, csak **$A = 3$** lehetséges!)*

::: elmelet
**Elméleti háttér — rekurzív sorozatok vizsgálatának alapsémája.**

Ha egy sorozatot $a_{n+1} = f(a_n)$ alakban adnak meg, a vizsgálat négy standard lépésből áll:
1. **Jóldefiniáltság és invariáns intervallum:** Mutassuk meg indukcióval, hogy a tagok végig egy olyan $I$ intervallumban maradnak, ahol $f$ értelmezett ($f(I) \subseteq I$). Itt $I = [1, 3]$ invariáns, mert $f([1, 3]) = [\sqrt{5}, 3] \subseteq [1, 3]$.
2. **Monotonitás:**
   - Ha $f$ **monoton növekvő** $I$-n (mint itt $\sqrt{2x + 3}$), akkor a monotonitás iránya öröklődik, tehát *az első két tag összehasonlítása* ($a_1 \le a_2$ vagy $a_1 \ge a_2$) eldönti a teljes sorozat monotonitását!
   - *(Másik módszer ugyanerre: $a_{n+1} - a_n = \sqrt{2a_n + 3} - a_n = \frac{3 + 2a_n - a_n^2}{\sqrt{2a_n+3} + a_n} = \frac{(3 - a_n)(a_n + 1)}{\sqrt{2a_n+3} + a_n} > 0$, amíg $1 \le a_n < 3$!)*
3. **Konvergencia (monoton sorozatok tétele):** Ha $(a_n)$ monoton növő és felülről korlátos, akkor konvergál a $L = \sup\{a_n\}$ értékhez.
4. **Fixpontegyenlet ($L = f(L)$):** *Csak a konvergencia igazolása után* írjuk fel! Divergens sorozatnál a fixpontegyenlet hamis jelöltet adhat (pl. $a_{n+1} = 2a_n + 1$, $a_1 = 1$-re $L = 2L + 1 \implies L = -1$ jönne ki, miközben $a_n \to +\infty$!).
:::

---

## 35. feladat

Keressünk olyan $N_0$ számot, hogy $\forall n > N_0$ esetén teljesüljön, hogy

a) $\sqrt{n+1} - \sqrt{n} < \frac{1}{100}$, b) $\sqrt{n^2 + 5} - n < 0{,}01$.

**Megoldás.**

Mindkét kifejezés két közel azonos nagy szám különbsége ($\infty - \infty$ alakú), ezért **gyöktelenítéssel** (a konjugálttal való bővítéssel) alakítjuk át őket olyan törtté, amelynek számlálója állandó, nevezője pedig tart a végtelenbe.

### (a) $\sqrt{n + 1} - \sqrt{n} < \frac{1}{100}$

Bővítsük a különbséget a $\sqrt{n + 1} + \sqrt{n} > 0$ konjugált kifejezéssel (felhasználva az $(a - b)(a + b) = a^2 - b^2$ azonosságot):
$$\sqrt{n + 1} - \sqrt{n} = \frac{\left(\sqrt{n + 1} - \sqrt{n}\right)\left(\sqrt{n + 1} + \sqrt{n}\right)}{\sqrt{n + 1} + \sqrt{n}} = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt{n}} = \frac{1}{\sqrt{n + 1} + \sqrt{n}}.$$
Mivel $\sqrt{n + 1} > \sqrt{n}$, a nevezőt alulról becsülhetjük $2\sqrt{n}$-nel (kisebb nevező nagyobb törtet ad):
$$\sqrt{n + 1} - \sqrt{n} = \frac{1}{\sqrt{n + 1} + \sqrt{n}} < \frac{1}{\sqrt{n} + \sqrt{n}} = \frac{1}{2\sqrt{n}}.$$
Azt szeretnénk, hogy ez a felső becslés legfeljebb $\frac{1}{100}$ legyen (akkor a nála kisebb eredeti kifejezés szigorúan kisebb lesz $\frac{1}{100}$-nál):
$$\frac{1}{2\sqrt{n}} \le \frac{1}{100} \iff 2\sqrt{n} \ge 100 \iff \sqrt{n} \ge 50 \iff n \ge 2500.$$
Mivel a feladat $\forall n > N_0$ alakú küszöböt kér ($n > N_0 \iff n \ge N_0 + 1$ egészekre), **$N_0 = 2499$** megfelel!
*(Megjegyzés: ez a legkisebb lehetséges egész küszöb is, mert $n = 2499$-re $\sqrt{2500} + \sqrt{2499} = 50 + \sqrt{2499} < 50 + 50 = 100$, így $\frac{1}{\sqrt{2500} + \sqrt{2499}} > \frac{1}{100}$, tehát $n = 2499$-re még nem teljesül!)*

### (b) $\sqrt{n^2 + 5} - n < 0{,}01 = \frac{1}{100}$

Bővítsünk a $\sqrt{n^2 + 5} + n > 0$ konjugálttal:
$$\sqrt{n^2 + 5} - n = \frac{\left(\sqrt{n^2 + 5} - n\right)\left(\sqrt{n^2 + 5} + n\right)}{\sqrt{n^2 + 5} + n} = \frac{(n^2 + 5) - n^2}{\sqrt{n^2 + 5} + n} = \frac{5}{\sqrt{n^2 + 5} + n}.$$
Mivel $\sqrt{n^2 + 5} > \sqrt{n^2} = n$ (hiszen $n \in \mathbb{N}$ pozitív), a nevező szigorúan nagyobb $2n$-nél:
$$\sqrt{n^2 + 5} - n = \frac{5}{\sqrt{n^2 + 5} + n} < \frac{5}{n + n} = \frac{5}{2n}.$$
Elég tehát, ha a felső becslés $\le \frac{1}{100}$:
$$\frac{5}{2n} \le \frac{1}{100} \iff 2n \ge 500 \iff n \ge 250.$$
Tehát minden $n > 249$ ($n \ge 250$) egészre teljesül az egyenlőtlenség, vagyis **$N_0 = 249$** megfelelő.
*(Ez is a legkisebb egész küszöb: $n = 249$-re $249^2 + 5 = 62\,006 < 249{,}02^2 = 62\,010{,}9604$, így $\sqrt{249^2 + 5} + 249 < 498{,}02 < 500$, tehát a hányados $> \frac{5}{500} = 0{,}01$.)* $\blacksquare$

::: elmelet
**Elméleti háttér — gyöktelenítés és mikor nem $0$ az $\infty - \infty$ határérték.**

**1. A gyöktelenítés két fő típusa:**
- *Négyzetgyökökre:* $\sqrt{u} - \sqrt{v} = \dfrac{u - v}{\sqrt{u} + \sqrt{v}}$.
- *Köbgyökökre (vagy $k$-adik gyökökre):* $\sqrt[3]{u} - \sqrt[3]{v} = \dfrac{u - v}{\sqrt[3]{u^2} + \sqrt[3]{uv} + \sqrt[3]{v^2}}$.

**2. Vigyázat a hibás intuitív közelítéssel:**
Az $\sqrt{n^2 + 5} - n \to 0$ eredményt látva könnyű azt hinni, hogy az $\sqrt{n^2 + \dots} - n$ alakok mindig $0$-hoz tartanak! Nézzük meg viszont $\sqrt{n^2 + an + b} - n$-et:
$$\sqrt{n^2 + an + b} - n = \frac{an + b}{\sqrt{n^2 + an + b} + n} = \frac{a + \frac{b}{n}}{\sqrt{1 + \frac{a}{n} + \frac{b}{n^2}} + 1} \longrightarrow \frac{a}{2}!$$
Ha tehát a gyök alatt lineáris $an$ tag van ($a \neq 0$), a határérték $\frac{a}{2} \neq 0$! Itt azért kaptunk $0$-t, mert az $n$-es tag együtthatója $a = 0$ volt (csak konstans $5$ állt $n^2$ mellett).
:::

---

## 36. feladat

Előadáson szerepelt, hogy $\lim\limits_{n \to \infty} \frac{(-1)^n}{2n} = 0$. Adjunk $\varepsilon = 0{,}01$-hoz $n_\varepsilon$-t. Illetve általában $\varepsilon > 0$-hoz $n_\varepsilon$-t.

**Megoldás.**

A konvergencia definíciója szerint olyan $n_\varepsilon \in \mathbb{N}$ küszöbindexet keresünk, amelyre minden $n \ge n_\varepsilon$ esetén:
$$\left|a_n - 0\right| < \varepsilon.$$
Számítsuk ki az eltérést $a_n = \frac{(-1)^n}{2n}$-re! Mivel $|(-1)^n| = 1$ és $2n > 0$ minden $n \in \mathbb{N}$-re:
$$\left|\frac{(-1)^n}{2n} - 0\right| = \frac{|(-1)^n|}{|2n|} = \frac{1}{2n}.$$
Tehát a feltétel pontosan ezzel az egyenlőtlenséggel ekvivalens:
$$\frac{1}{2n} < \varepsilon \iff 2n > \frac{1}{\varepsilon} \iff n > \frac{1}{2\varepsilon}.$$

1. **Konkrét érték: $\varepsilon = 0{,}01 = \frac{1}{100}$ esetén:**
   $$n > \frac{1}{2 \cdot 0{,}01} = \frac{1}{0{,}02} = 50.$$
   Mivel az $n > 50$ feltétel természetes számokra pontosan az $n \ge 51$-et jelenti, választható **$n_\varepsilon = 51$** (ez a legkisebb ilyen küszöbindex, de bármely nagyobb, pl. $100$ is jó volna).

2. **Általános $\varepsilon > 0$ esetén:**
   Olyan természetes számot kell megadnunk, amely szigorúan nagyobb $\frac{1}{2\varepsilon}$-nál. Az **arkhimédészi tulajdonság** garantálja, hogy ilyen természetes szám mindig létezik; konkrét képlettel (alsó egészrésszel):
   $$n_\varepsilon = \left\lfloor \frac{1}{2\varepsilon} \right\rfloor + 1.$$
   Valóban: mivel az egészrész definíciója szerint $\lfloor x \rfloor \le x < \lfloor x \rfloor + 1$, azért minden $n \ge n_\varepsilon$-re:
   $$n \ge \left\lfloor \frac{1}{2\varepsilon} \right\rfloor + 1 > \frac{1}{2\varepsilon} \implies \left|\frac{(-1)^n}{2n} - 0\right| = \frac{1}{2n} < \varepsilon. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — az $\varepsilon$–$n_\varepsilon$ játék és az egészrész használata.**

**1. Mit mond valójában a határérték definíciója?**
$$\forall \varepsilon > 0\ \exists n_\varepsilon \in \mathbb{N}\ \forall n \ge n_\varepsilon : |a_n - a| < \varepsilon.$$
Gondolhatunk rá játékként: az ellenfél ad egy tetszőleges $\varepsilon > 0$ tűréshatárt (ez az a pontosság, amin belül kell maradnunk), nekünk pedig ehhez meg kell adnunk egy $n_\varepsilon$ indexet, amelytől kezdve *minden* további tag távolsága $a$-tól kisebb $\varepsilon$-nál. Minél kisebb $\varepsilon$-t ad az ellenfél, általában annál nagyobb $n_\varepsilon$-t kell választanunk.

**2. Miért éppen $\left\lfloor \frac{1}{2\varepsilon} \right\rfloor + 1$?**
Ha $n > x$ (ahol $x > 0$ valós szám), akkor az $x$-nél szigorúan nagyobb *legkisebb* pozitív egész éppen $\lfloor x \rfloor + 1$ (ha $x = 50$, akkor $50 + 1 = 51$; ha $x = 50{,}3$, akkor $50 + 1 = 51$). Sokszor ugyanolyan jó (bár nem minimális) választás $\lceil x \rceil + 1$ vagy egy egyszerűbb felső korlát is — a lényeg, hogy az $n_\varepsilon$ biztosan $\in \mathbb{N}$ legyen és teljesítse az egyenlőtlenséget.

**3. Miért nem zavar be a $(-1)^n$ oszcilláció?**
Mert a definícióban $|a_n - 0|$ szerepel, és $|(-1)^n b_n| = |b_n|$: egy nullához tartó sorozat előjelváltogatása nem rontja el a $0$-hoz való konvergenciát. (Ezzel szemben $1 + \frac{(-1)^n}{2n} \to 1$, de $(-1)^n + \frac{1}{2n}$ már divergens!)
:::

---

## 37. feladat

a) Mondjuk ki, hogy $a_n \not\to a$.

b) Mondjuk ki, hogy $(a_n)$ divergens.

**Megoldás.**

A kvantoros állítások tagadási szabálya szerint minden kvantor megfordul ($\forall \leftrightarrow \exists$), a halmazra vonatkozó korlátozás változatlan marad, és a belső állítás tagadódik ($\neg(|a_n - a| < \varepsilon) \iff |a_n - a| \ge \varepsilon$).

### (a) $a_n \not\to a$ (a sorozat nem tart az $a$ számhoz)

Induljunk ki az $a_n \to a$ definíciójából:
$$\forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall n \ge N : |a_n - a| < \varepsilon.$$
Ennek tagadása:
$$\exists \varepsilon > 0\ \forall N \in \mathbb{N}\ \exists n \ge N : |a_n - a| \ge \varepsilon.$$
*Szavakban:* Létezik olyan $\varepsilon > 0$ (az $a$ pontnak egy $\varepsilon$ sugarú környezete), hogy bármilyen nagy $N$ küszöbindexet is választunk, mindig akad legalább egy $n \ge N$ index, amelyre $|a_n - a| \ge \varepsilon$ — azaz **az $a$ pont $\varepsilon$-környezetén kívül a sorozatnak végtelen sok tagja helyezkedik el**.

### (b) $(a_n)$ divergens (a sorozat semmilyen valós számhoz nem konvergál)

Az „$(a_n)$ konvergens” állítás azt jelenti, hogy létezik olyan $a \in \mathbb{R}$, amelyhez tart:
$$\exists a \in \mathbb{R}\ \forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall n \ge N : |a_n - a| < \varepsilon.$$
Tagadjuk ezt a négykvantoros formulát (az első $\exists a \in \mathbb{R}$-ből $\forall a \in \mathbb{R}$ lesz, a többi ugyanúgy fordul meg, mint az (a) részben):
$$\forall a \in \mathbb{R}\ \exists \varepsilon > 0\ \forall N \in \mathbb{N}\ \exists n \ge N : |a_n - a| \ge \varepsilon.$$
*Szavakban:* Bármely $a \in \mathbb{R}$ jelölthöz található olyan $\varepsilon > 0$, hogy a $B(a, \varepsilon)$ környezeten kívül a sorozatnak végtelen sok tagja van (így egyetlen valós szám sem lehet a sorozat határértéke). $\blacksquare$

::: elmelet
**Elméleti háttér — a „végtelen sokszor” kvantor-szerkezete és a divergencia bizonyítása a gyakorlatban.**

**1. Két fontos kvantorpár az analízisben:**
- $\exists N\ \forall n \ge N : P(n)$ jelentése: **„egy indextől kezdve mindig”** (más szóval: majdnem minden $n$-re, legfeljebb véges sok kivétellel).
- Ennek tagadása $\forall N\ \exists n \ge N : \neg P(n)$, jelentése: **„végtelen sok $n$-re”** ($\neg P(n)$ teljesül végtelen sok indexre).

**2. Miért nem egyenlő a „divergens” azzal, hogy „$\pm\infty$-hez tart”?**
A $a_n \to +\infty$ definíciója: $\forall K \in \mathbb{R}\ \exists N \in \mathbb{N}\ \forall n \ge N : a_n > K$. Ez **divergens** (tágabb értelemben vett végtelen határérték). De egy sorozat lehet úgy is divergens, hogy *sem* véges számhoz, *sem* $+\infty$-hez vagy $-\infty$-hez nem tart — például $a_n = (-1)^n$ korlátos, mégis oszcillál (két sűrűsödési pontja van: $1$ és $-1$).

**3. Hogyan bizonyítunk divergenciát a gyakorlatban?**
Közvetlenül a 4-kvantoros definíció helyett általában két egyszerűbb úton bizonyítunk:
1. Mutatunk két részsorozatot, amelyek különböző számhoz konvergálnak (pl. $a_{2k} = 1$, $a_{2k-1} = -1$).
2. Megmutatjuk, hogy a sorozat nem korlátos (minden konvergens sorozat korlátos, tehát a kontrapozíció szerint korlátlan sorozat divergens).
:::

---

## 38. feladat

Határozzuk meg az alábbi sorozatok határértékét, és adjunk meg adott $\varepsilon > 0$-hoz $n_\varepsilon$-t:

a) $1/\sqrt{n}$; b) $1/\sqrt[3]{n}$; c) $(2n+1)/(n+1)$; d) $1/(n - \sqrt{n})$; e) $(1 + \dots + n)/n^2$; f) $\sqrt[n]{7}$; g) $n \cdot \left(\sqrt{1 + (1/n)} - 1\right)$; h) $\sqrt{n^2+1} + \sqrt{n^2-1} - 2n$; i) $\sqrt[3]{n+2} - \sqrt[3]{n-2}$; j) $\sqrt[n]{n}$.

**Megoldás.**

Minden feladatban először meghatározzuk az $A$ határértéket, majd az $|a_n - A|$ kifejezést egyszerűsítjük vagy felülről megbecsüljük úgy, hogy az $\varepsilon > 0$ egyenlőtlenség megoldható legyen $n$-re, és megadjuk az explicit $n_\varepsilon \in \mathbb{N}$ küszöbindexet.

### (a) $a_n = \frac{1}{\sqrt{n}}$
- **Határérték:** $0$.
- **Küszöbindex:** Minden $n \in \mathbb{N}$-re $|a_n - 0| = \frac{1}{\sqrt{n}}$.
  $$\frac{1}{\sqrt{n}} < \varepsilon \iff \sqrt{n} > \frac{1}{\varepsilon} \iff n > \frac{1}{\varepsilon^2}.$$
  Így **$n_\varepsilon = \left\lfloor \frac{1}{\varepsilon^2} \right\rfloor + 1$**.

### (b) $a_n = \frac{1}{\sqrt[3]{n}}$
- **Határérték:** $0$.
- **Küszöbindex:** $|a_n - 0| = \frac{1}{\sqrt[3]{n}}$.
  $$\frac{1}{\sqrt[3]{n}} < \varepsilon \iff \sqrt[3]{n} > \frac{1}{\varepsilon} \iff n > \frac{1}{\varepsilon^3}.$$
  Így **$n_\varepsilon = \left\lfloor \frac{1}{\varepsilon^3} \right\rfloor + 1$**.

### (c) $a_n = \frac{2n + 1}{n + 1}$
- **Határérték:** $2$.
  Valóban: $\frac{2n + 1}{n + 1} = \frac{2(n + 1) - 1}{n + 1} = 2 - \frac{1}{n + 1} \to 2 - 0 = 2$.
- **Küszöbindex:**
  $$|a_n - 2| = \left|2 - \frac{1}{n + 1} - 2\right| = \frac{1}{n + 1} < \frac{1}{n}.$$
  Ha $\frac{1}{n} < \varepsilon \iff n > \frac{1}{\varepsilon}$, akkor $\frac{1}{n + 1} < \varepsilon$ is teljesül (sőt pontosan $\frac{1}{n+1} < \varepsilon \iff n > \frac{1}{\varepsilon} - 1$).
  Így például **$n_\varepsilon = \left\lfloor \frac{1}{\varepsilon} \right\rfloor + 1$** jó választás (vagy az éles $\max\{1, \lfloor \frac{1}{\varepsilon} - 1 \rfloor + 1\}$).

### (d) $a_n = \frac{1}{n - \sqrt{n}}$ *(értelmezve $n \ge 2$-re, mert $n = 1$-re a nevező $0$)*
- **Határérték:** $0$.
- **Küszöbindex:** Becsüljük meg alulról a nevezőt! Ha $n \ge 4$, akkor $\sqrt{n} \ge 2 \implies \frac{\sqrt{n}}{2} \ge 1 \iff n \ge 2\sqrt{n} \iff \sqrt{n} \le \frac{n}{2}$. Ezért minden $n \ge 4$-re:
  $$n - \sqrt{n} \ge n - \frac{n}{2} = \frac{n}{2} > 0 \implies 0 < \frac{1}{n - \sqrt{n}} \le \frac{2}{n}.$$
  Azt akarjuk, hogy $\frac{2}{n} < \varepsilon \iff n > \frac{2}{\varepsilon}$, és figyelni kell arra, hogy $n \ge 4$ is fennálljon:
  $$n_\varepsilon = \max\left\{4,\ \left\lfloor \frac{2}{\varepsilon} \right\rfloor + 1\right\}.$$

### (e) $a_n = \frac{1 + 2 + \dots + n}{n^2}$
- **Határérték:** $\frac{1}{2}$.
  Használjuk az $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ összegképletet:
  $$a_n = \frac{n(n + 1)}{2n^2} = \frac{n^2 + n}{2n^2} = \frac{1}{2} + \frac{1}{2n} \to \frac{1}{2}.$$
- **Küszöbindex:**
  $$\left|a_n - \frac{1}{2}\right| = \frac{1}{2n} < \varepsilon \iff n > \frac{1}{2\varepsilon},$$
  tehát **$n_\varepsilon = \left\lfloor \frac{1}{2\varepsilon} \right\rfloor + 1$**.

### (f) $a_n = \sqrt[n]{7}$
- **Határérték:** $1$.
- **Küszöbindex:** Mivel $7 > 1$, azért $\sqrt[n]{7} > 1$; írjuk fel $\sqrt[n]{7} = 1 + h_n$ alakban ($h_n > 0$). A Bernoulli-egyenlőtlenség szerint:
  $$7 = (1 + h_n)^n \ge 1 + n h_n \implies 6 \ge n h_n \implies 0 < h_n \le \frac{6}{n}.$$
  Tehát $|\sqrt[n]{7} - 1| = h_n \le \frac{6}{n} < \varepsilon$, mihelyt $n > \frac{6}{\varepsilon}$. Így **$n_\varepsilon = \left\lfloor \frac{6}{\varepsilon} \right\rfloor + 1$**.

### (g) $a_n = n \left(\sqrt{1 + \frac{1}{n}} - 1\right)$
- **Határérték:** $\frac{1}{2}$.
  Gyöktelenítsük a zárójeles különbséget:
  $$a_n = n \cdot \frac{\left(1 + \frac{1}{n}\right) - 1}{\sqrt{1 + \frac{1}{n}} + 1} = \frac{n \cdot \frac{1}{n}}{\sqrt{1 + \frac{1}{n}} + 1} = \frac{1}{\sqrt{1 + \frac{1}{n}} + 1} \to \frac{1}{1 + 1} = \frac{1}{2}.$$
- **Küszöbindex:** Jelölje $s = \sqrt{1 + \frac{1}{n}} > 1$. Számítsuk ki a hibát:
  $$\left|a_n - \frac{1}{2}\right| = \left|\frac{1}{s + 1} - \frac{1}{2}\right| = \frac{s - 1}{2(s + 1)}.$$
  Továbbá a gyöktelenítéssel $s - 1 = \sqrt{1 + \frac{1}{n}} - 1 = \frac{1/n}{\sqrt{1 + 1/n} + 1} = \frac{1}{n(s + 1)}$. Behelyettesítve, és felhasználva, hogy $s > 1 \implies s + 1 > 2$:
  $$\left|a_n - \frac{1}{2}\right| = \frac{1}{2n(s + 1)^2} < \frac{1}{2n \cdot 2^2} = \frac{1}{8n}.$$
  Ez biztosan $< \varepsilon$, ha $\frac{1}{8n} \le \varepsilon$... vagy szigorúan $\frac{1}{8n} < \varepsilon \iff n > \frac{1}{8\varepsilon}$, tehát **$n_\varepsilon = \left\lfloor \frac{1}{8\varepsilon} \right\rfloor + 1$** (már $n \ge \frac{1}{8\varepsilon}$ is jó lenne, mert az előző becslés szigorú!).

### (h) $a_n = \sqrt{n^2 + 1} + \sqrt{n^2 - 1} - 2n$ *(értelmezve $n \ge 1$-re)*
- **Határérték:** $0$.
  Osszuk el a $-2n$-t a két gyök között, és gyöktelenítsük mindkét párt külön:
  $$a_n = \left(\sqrt{n^2 + 1} - n\right) + \left(\sqrt{n^2 - 1} - n\right) = \frac{(n^2 + 1) - n^2}{\sqrt{n^2 + 1} + n} + \frac{(n^2 - 1) - n^2}{\sqrt{n^2 - 1} + n} = \frac{1}{\sqrt{n^2 + 1} + n} - \frac{1}{n + \sqrt{n^2 - 1}}.$$
  Mivel $n \ge 1$-re mindkét nevező $\to +\infty$, mindkét tört $0$-hoz tart, így $a_n \to 0$.
- **Küszöbindex:** A háromszög-egyenlőtlenséggel (és mivel $\sqrt{n^2 + 1} + n > 2n$, illetve $n + \sqrt{n^2 - 1} \ge n$ minden $n \ge 1$-re):
  $$|a_n - 0| \le \frac{1}{\sqrt{n^2 + 1} + n} + \frac{1}{n + \sqrt{n^2 - 1}} < \frac{1}{2n} + \frac{1}{n} = \frac{3}{2n}.$$
  *(Sőt élesebben: mivel $0 < \frac{1}{\sqrt{n^2+1}+n} < \frac{1}{n+\sqrt{n^2-1}} \le \frac{1}{n}$, azért $|a_n| < \frac{1}{n}$ is igaz!)*
  A $\frac{3}{2n} < \varepsilon$ feltételből **$n_\varepsilon = \left\lfloor \frac{3}{2\varepsilon} \right\rfloor + 1$** (vagy az élesebb becsléssel $\lfloor 1/\varepsilon \rfloor + 1$).

### (i) $a_n = \sqrt[3]{n + 2} - \sqrt[3]{n - 2}$
- **Határérték:** $0$.
  Használjuk az $A - B = \frac{A^3 - B^3}{A^2 + AB + B^2}$ azonosságot az $A = \sqrt[3]{n + 2}$ és $B = \sqrt[3]{n - 2}$ választással:
  $$a_n = \frac{(n + 2) - (n - 2)}{\sqrt[3]{(n + 2)^2} + \sqrt[3]{(n + 2)(n - 2)} + \sqrt[3]{(n - 2)^2}} = \frac{4}{\sqrt[3]{(n + 2)^2} + \sqrt[3]{n^2 - 4} + \sqrt[3]{(n - 2)^2}}.$$
- **Küszöbindex:** Ha $n \ge 2$, akkor $B = \sqrt[3]{n - 2} \ge 0$ és $A = \sqrt[3]{n + 2} > \sqrt[3]{n} > 0$, tehát a nevező mindhárom tagja nemnegatív, és a nevező $\ge A^2 = (n + 2)^{2/3} > n^{2/3}$:
  $$0 < a_n < \frac{4}{n^{2/3}}.$$
  *(Vigyázat: $n = 1$-re $B = -1 < 0$, így $AB < 0$, ezért fontos az $n \ge 2$ kikötés!)*
  A $\frac{4}{n^{2/3}} < \varepsilon \iff n^{2/3} > \frac{4}{\varepsilon} \iff n > \left(\frac{4}{\varepsilon}\right)^{3/2}$ feltételből:
  $$n_\varepsilon = \max\left\{2,\ \left\lfloor \left(\frac{4}{\varepsilon}\right)^{3/2} \right\rfloor + 1\right\}.$$

### (j) $a_n = \sqrt[n]{n}$
- **Határérték:** $1$.
- **Küszöbindex:** Írjuk fel $\sqrt[n]{n} = 1 + h_n$ alakban ($h_1 = 0$, és minden $n \ge 2$-re $h_n > 0$). $n \ge 2$ esetén alkalmazzuk a binomiális tételt, és tartsuk meg az $1$ és a $k = 2$-es tagot (minden elhagyott tag pozitív):
  $$n = (1 + h_n)^n = 1 + n h_n + \binom{n}{2} h_n^2 + \dots + h_n^n > 1 + \frac{n(n - 1)}{2} h_n^2.$$
  Vonjunk ki $1$-et mindkét oldalból, majd osszunk $\frac{n(n - 1)}{2} > 0$-val ($n \ge 2$):
  $$n - 1 > \frac{n(n - 1)}{2} h_n^2 \implies 1 > \frac{n}{2} h_n^2 \implies h_n^2 < \frac{2}{n} \implies 0 < h_n < \sqrt{\frac{2}{n}}.$$
  *(Ellenőrzés $n = 1$-re is: $h_1 = |\sqrt[1]{1} - 1| = 0 < \varepsilon$, tehát a becslés $n = 1$-re is érvényes!)*
  Így $|\sqrt[n]{n} - 1| = h_n < \sqrt{\frac{2}{n}} < \varepsilon \iff \frac{2}{n} < \varepsilon^2 \iff n > \frac{2}{\varepsilon^2}$.
  Tehát **$n_\varepsilon = \left\lfloor \frac{2}{\varepsilon^2} \right\rfloor + 1$** minden $\varepsilon > 0$-ra jó küszöb! $\blacksquare$

::: elmelet
**Elméleti háttér — az explicit küszöbkeresés öt alapeszköze.**

1. **Közvetlen invertálás** (a, b, c, e): amikor $|a_n - A|$ egyszerűen megoldható $n$-re.
2. **Nevező csökkentése / számláló növelése** (c, d, h, i): ha a nevezőben több tag van (pl. $n - \sqrt{n}$), egy $N_1$ indextől kezdve az egyik tagot becsüljük a főtag törtrészével ($\sqrt{n} \le n/2$ $n \ge 4$-től), így egyetlen hatványra egyszerűsödik.
3. **Konjugáltas gyöktelenítés** (g, h, i): $k$-adik gyökök különbségét az $A^k - B^k = (A - B)(A^{k-1} + \dots + B^{k-1})$ azonossággal alakítjuk törtté.
4. **Bernoulli-egyenlőtlenség** (f): $\sqrt[n]{c} = 1 + h_n \implies c \ge 1 + nh_n \implies h_n \le \frac{c-1}{n}$ ($c > 1$).
5. **Binomiális tétel négyzetes tagja** (j): $\sqrt[n]{n}$-hez a Bernoulli-féle $n \ge 1 + nh_n$ csak $h_n \le 1$-et adna (nem elég!), ezért egy fokkal feljebb lépünk a $\binom{n}{2}h_n^2$ taghoz, ami már $h_n < \sqrt{2/n} \to 0$-t ad.
:::

---

## 39. feladat

a) Mutassuk meg, hogy $a_n \to a$ acsa, ha $(a_n - a) \to 0$.

b) Mutassuk meg, hogy $a_n \to 0$ acsa, ha $|a_n| \to 0$.

c) Bizonyítandó, hogy ha $(a_n)$ konvergens, akkor $(|a_n|)$ is konvergens. Igaz-e az állítás megfordítása?

**Megoldás.**

### (a) $a_n \to a \iff (a_n - a) \to 0$

Írjuk fel mindkét konvergencia-állítást a határérték definíciójával:
- $a_n \to a$ definíciója:
  $$\forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall n \ge N : |a_n - a| < \varepsilon.$$
- $(a_n - a) \to 0$ definíciója:
  $$\forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall n \ge N : |(a_n - a) - 0| < \varepsilon.$$
Mivel minden valós számra $|(a_n - a) - 0| = |a_n - a|$, a két állítás szimbólumról szimbólumra megegyezik, így ekvivalensek.

### (b) $a_n \to 0 \iff |a_n| \to 0$

Hasonlóan:
- $a_n \to 0$ jelentése: $\forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall n \ge N : |a_n - 0| < \varepsilon$.
- $|a_n| \to 0$ jelentése: $\forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall n \ge N : \big||a_n| - 0\big| < \varepsilon$.
Mivel $\big||a_n| - 0\big| = ||a_n|| = |a_n| = |a_n - 0|$ minden $n$-re (hiszen $|a_n| \ge 0$), a két feltétel ismét azonos, tehát $a_n \to 0 \iff |a_n| \to 0$.

### (c) Ha $(a_n)$ konvergens, akkor $(|a_n|)$ is konvergens; a megfordítás hamis

- **Direkt irány:** Tegyük fel, hogy $(a_n)$ konvergens, legyen $\lim_{n \to \infty} a_n = a \in \mathbb{R}$. Állítjuk, hogy $\lim_{n \to \infty} |a_n| = |a|$.
  Alkalmazzuk a **fordított háromszög-egyenlőtlenséget**:
  $$\big||a_n| - |a|\big| \le |a_n - a| \qquad (\forall n \in \mathbb{N}).$$
  Legyen $\varepsilon > 0$ tetszőleges! Mivel $a_n \to a$, létezik olyan $N \in \mathbb{N}$, amelyre minden $n \ge N$ esetén $|a_n - a| < \varepsilon$. Ugyanerre az $N$-re minden $n \ge N$ esetén:
  $$\big||a_n| - |a|\big| \le |a_n - a| < \varepsilon,$$
  vagyis $|a_n| \to |a|$, tehát $(|a_n|)$ konvergens.
- **A megfordítás NEM igaz:**
  Legyen $a_n = (-1)^n$ ($n \in \mathbb{N}$).
  Ekkor $|a_n| = |(-1)^n| = 1$ állandó sorozat, így $|a_n| \to 1$ (**konvergens**).
  Magának az $(a_n) = (-1, 1, -1, 1, \dots)$ sorozatnak viszont nincs határértéke (**divergens**, mert a páros részsorozat $1$-hez, a páratlan $-1$-hez tart; $\varepsilon = \frac{1}{2}$-re egyetlen $a \in \mathbb{R}$ sem lehet $1$-től és $-1$-től is $< \frac{1}{2}$ távolságra).
  *(Megjegyzés: a (b) rész mutatja, hogy a megfordítás pontosan a $0$ határérték esetén mégis igaz!)* $\blacksquare$

::: elmelet
**Elméleti háttér — nullsorozatok, $1$-Lipschitz-leképezések és a folytonosság előképe.**

**1. Nullsorozatok szerepe:**
Az (a) pont miatt minden $a_n \to a$ állítás átírható $a_n = a + \varepsilon_n$ alakra, ahol $\varepsilon_n \to 0$ nullsorozat. Ez rendkívül megkönnyíti a határérték-számítási műveleti tételek (összeg, szorzat, hányados) bizonyítását.

**2. Miért őrzi meg a konvergenciát az abszolút érték?**
Az $f(x) = |x|$ függvény $1$-Lipschitz-folytonos ($|f(x) - f(y)| \le 1 \cdot |x - y|$). Általában is igaz, hogy ha egy függvény folytonos az $a$ pontban, és $a_n \to a$, akkor $f(a_n) \to f(a)$ (**átviteli elv**). Azonban ha $f$ nem injektív ($f(a) = f(-a)$), akkor $f(a_n)$ konvergenciájából nem következik $a_n$ konvergenciája — ugyanez a helyzet az $a_n^2 \to 1$ vagy $\sin a_n \to 0$ esetekben is!
:::

---

## 40. feladat

a) Készítendő divergens $(a_n)$ sorozat, melyre $a_{n+1} - a_n \to 0$.

b) Tegyük fel, hogy $a_{n+1} - a_n \to 0$. Következik-e ebből, hogy $a_{2n} - a_n \to 0$?

**Megoldás.**

### (a) Divergens sorozat $a_{n+1} - a_n \to 0$ tulajdonsággal

Vegyük az
$$a_n = \sqrt{n} \qquad (n \in \mathbb{N})$$
sorozatot!
1. **$(a_n)$ divergens:** Bármely $K > 0$ korlátra ha $n > K^2$, akkor $\sqrt{n} > K$, tehát $\lim_{n \to \infty} \sqrt{n} = +\infty$, így a sorozat divergens (véges határértéke nincs).
2. **$a_{n+1} - a_n \to 0$:** Gyöktelenítéssel:
   $$a_{n+1} - a_n = \sqrt{n + 1} - \sqrt{n} = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt{n}} = \frac{1}{\sqrt{n + 1} + \sqrt{n}}.$$
   Mivel $0 < \frac{1}{\sqrt{n+1} + \sqrt{n}} < \frac{1}{2\sqrt{n}} \to 0$, a rendőrelv szerint $a_{n+1} - a_n \to 0$.

*(Másik klasszikus példa a harmonikus sor részletösszegeinek sorozata: $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$, amelyre $H_{n+1} - H_n = \frac{1}{n + 1} \to 0$, mégis $H_n \to +\infty$, vagy akár egy korlátos, oszcilláló divergens példa: $a_n = \sin(\sqrt{n})$!)*

### (b) Következik-e $a_{n+1} - a_n \to 0$-ból, hogy $a_{2n} - a_n \to 0$?

**Nem következik.**

- **1. ellenpélda ($a_n = \sqrt{n}$):**
  Az (a) részben igazoltuk, hogy $a_{n+1} - a_n \to 0$. Ugyanakkor
  $$a_{2n} - a_n = \sqrt{2n} - \sqrt{n} = (\sqrt{2} - 1)\sqrt{n} \longrightarrow +\infty \neq 0.$$
- **2. ellenpélda ($H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$, még a lassabb logaritmikus növekedéssel is elromlik!):**
  Itt $H_{n+1} - H_n = \frac{1}{n + 1} \to 0$, mégis
  $$H_{2n} - H_n = \frac{1}{n + 1} + \frac{1}{n + 2} + \dots + \frac{1}{2n} \ge \underbrace{\frac{1}{2n} + \dots + \frac{1}{2n}}_{n \text{ db}} = \frac{n}{2n} = \frac{1}{2},$$
  tehát $H_{2n} - H_n \not\to 0$ (valójában $H_{2n} - H_n \to \ln 2 \approx 0{,}693$).
- **3. ellenpélda (korlátos sorozat!):**
  Legyen $a_n = \sin\left(\ln n\right)$ (vagy $\sin(\sqrt{n})$): ekkor $|a_{n+1} - a_n| \le |\ln(n+1) - \ln n| = \ln\left(1 + \frac{1}{n}\right) \to 0$, viszont $a_{2n} - a_n = \sin(\ln n + \ln 2) - \sin(\ln n)$ nem tart $0$-hoz, mert $(\ln n)$ végtelen sokszor megközelíti a $2k\pi$ pontokat. $\blacksquare$

::: elmelet
**Elméleti háttér — a Cauchy-konvergenciakritérium és az egymást követő tagok különbsége.**

**1. Miért nem elégséges feltétel az $a_{n+1} - a_n \to 0$ a konvergenciához?**
Egy sorozat pontosan akkor konvergens, ha **Cauchy-sorozat**:
$$\forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall m, n \ge N : |a_m - a_n| < \varepsilon.$$
Ebben a kritériumban *bármely két* $m, n \ge N$ index távolságának kicsinek kell lennie — akár $m = 2n$, akár $m = n^2$! Ezzel szemben az $a_{n+1} - a_n \to 0$ feltétel csak az $m = n + 1$ szomszédos lépéseket korlátozza. Mivel $a_{2n} - a_n = \sum_{k=n}^{2n-1} (a_{k+1} - a_k)$ összesen $n$ darab kis lépésből áll, ha az egyes lépések $\frac{1}{n}$ (vagy nagyobb, pl. $\frac{1}{\sqrt{n}}$) nagyságrendűek, akkor $n$ darab lépés alatt a teljes elmozdulás $\ge c > 0$ marad, vagy akár a végtelenbe nő!

**2. Kapcsolat a végtelen sorokkal:**
Ha $s_n = \sum_{k=1}^n b_k$ egy sor részletösszege, akkor $s_{n} - s_{n-1} = b_n$. A feladat pontosan azt szemlélteti, hogy a $b_n \to 0$ feltétel **szükséges**, de **nem elégséges** a $\sum b_n$ sor konvergenciájához (a $\sum \frac{1}{n}$ harmonikus sor a leghíresebb példa erre).
:::

---

## 41. feladat

Hogyan viszonyulnak az $a_n \to a$ állításhoz a következő állítások?

a) $\forall \varepsilon > 0,\ \exists n_\varepsilon\ \forall n \ge n_\varepsilon\ |a_n - a| \le 5\varepsilon$;

b) $\forall \varepsilon > 0,\ \exists n_\varepsilon\ \forall n \ge n_\varepsilon\ |a_n - a| < \varepsilon^2$;

c) $\forall \varepsilon > 0,\ \exists n_\varepsilon\ \forall n \ge n_\varepsilon\ |a_n - a| < 1 + \varepsilon$;

d) $\forall \varepsilon > 0,\ \exists n_\varepsilon\ \forall n \ge n_\varepsilon\ |a_n - a| \le \sqrt{\varepsilon}$;

e) $\forall \varepsilon > 0,\ \exists n_\varepsilon\ \forall n \ge n_\varepsilon\ |a_n - a| < \varepsilon - 1$;

f) $\forall \varepsilon > 0,\ \exists n_\varepsilon\ \forall n \ge n_\varepsilon\ |a_n - a| < \frac{1}{\varepsilon}$;

g) $\forall \varepsilon > 0,\ \exists n_\varepsilon\ \forall n \ge n_\varepsilon\ |a_n - \varepsilon| \le 10$.

**Megoldás.**

Mindegyik állításnál megvizsgáljuk mindkét irányt: következik-e az $a_n \to a$ állításból az adott állítás ($a_n \to a \implies (*)$), illetve következik-e az adott állításból az $a_n \to a$ ($(*) \implies a_n \to a$)?

### (a) $|a_n - a| \le 5\varepsilon$: **Ekvivalens** ($a_n \to a \iff \text{(a)}$)
- **($\implies$):** Ha $a_n \to a$, akkor adott $\varepsilon > 0$-hoz létezik $n_\varepsilon$, hogy $\forall n \ge n_\varepsilon$-re $|a_n - a| < \varepsilon$. Mivel $\varepsilon > 0$, azért $\varepsilon < 5\varepsilon$, így $|a_n - a| \le 5\varepsilon$ is teljesül (ugyanazzal az $n_\varepsilon$-nal).
- **($\impliedby$):** Tegyük fel, hogy (a) teljesül, és legyen $\varepsilon' > 0$ tetszőleges! Alkalmazzuk az (a) tulajdonságot az $\varepsilon = \frac{\varepsilon'}{10} > 0$ választással: ekkor létezik $n_\varepsilon$, hogy $\forall n \ge n_\varepsilon$-re
  $$|a_n - a| \le 5 \cdot \frac{\varepsilon'}{10} = \frac{\varepsilon'}{2} < \varepsilon'.$$
  Tehát $a_n \to a$.

### (b) $|a_n - a| < \varepsilon^2$: **Ekvivalens** ($a_n \to a \iff \text{(b)}$)
- **($\implies$):** Ha $a_n \to a$ és adott $\varepsilon > 0$, akkor $\varepsilon^2 > 0$ is pozitív! Alkalmazzuk az $a_n \to a$ definíciót az $\tilde{\varepsilon} = \varepsilon^2 > 0$ hibakorlátra: van olyan $N$, hogy $\forall n \ge N$-re $|a_n - a| < \varepsilon^2$.
- **($\impliedby$):** Ha (b) teljesül, akkor adott $\varepsilon' > 0$-hoz alkalmazzuk (b)-t az $\varepsilon = \sqrt{\varepsilon'} > 0$ választással: kapunk egy $n_\varepsilon$-t, amelytől kezdve $|a_n - a| < (\sqrt{\varepsilon'})^2 = \varepsilon'$. Tehát $a_n \to a$.

### (c) $|a_n - a| < 1 + \varepsilon$: **Gyengébb** ($a_n \to a \implies \text{(c)}$, de $\text{(c)} \;\not\Longrightarrow\; a_n \to a$)
- **($\implies$):** Ha $a_n \to a$, akkor adott $\varepsilon > 0$-hoz egy indextől kezdve $|a_n - a| < \varepsilon < 1 + \varepsilon$, így (c) teljesül.
- **($\not\Longleftarrow$):** Tekintsük az $a_n = a + \frac{(-1)^n}{2}$ sorozatot! Itt minden $n$-re $|a_n - a| = \frac{1}{2} < 1 < 1 + \varepsilon$ (bármely $\varepsilon > 0$-ra jó az $n_\varepsilon = 1$), tehát (c) teljesül; mégis $a_n$ divergens ($a + \frac{1}{2}$ és $a - \frac{1}{2}$ között ugrál), így $a_n \not\to a$. *(Valójában (c) pontosan azzal ekvivalens, hogy $\limsup_{n\to\infty} |a_n - a| \le 1$.)*

### (d) $|a_n - a| \le \sqrt{\varepsilon}$: **Ekvivalens** ($a_n \to a \iff \text{(d)}$)
- **($\implies$):** Ha $a_n \to a$ és $\varepsilon > 0$, akkor $\sqrt{\varepsilon} > 0$, tehát az $a_n \to a$ definíciót $\tilde{\varepsilon} = \sqrt{\varepsilon}$-ra alkalmazva létezik $N$, amelytől $|a_n - a| < \sqrt{\varepsilon} \implies |a_n - a| \le \sqrt{\varepsilon}$.
- **($\impliedby$):** Adott $\varepsilon' > 0$-hoz válasszuk az $\varepsilon = \frac{(\varepsilon')^2}{4} > 0$ értéket! A (d) feltétel szerint egy indextől kezdve $|a_n - a| \le \sqrt{\frac{(\varepsilon')^2}{4}} = \frac{\varepsilon'}{2} < \varepsilon'$. Tehát $a_n \to a$.

### (e) $|a_n - a| < \varepsilon - 1$: **Erősebb / lehetetlen** (egyetlen sorozatra sem teljesül: $\text{(e)} \implies a_n \to a$ üresen igaz, de $a_n \to a \;\not\Longrightarrow\; \text{(e)}$)
- Válasszuk például az $\varepsilon = 1 > 0$ értéket (vagy bármely $0 < \varepsilon \le 1$-et)! Ekkor $\varepsilon - 1 \le 0$. Mivel minden valós számra $|a_n - a| \ge 0$, az $|a_n - a| < \varepsilon - 1 \le 0$ egyenlőtlenség **soha** nem teljesülhet!
- Tehát (e) **egyetlen sorozatra sem igaz** (még a konstans $a_n = a$-ra sem!). Logikailag hamis állításból bármi következik ($\text{(e)} \implies a_n \to a$ triviálisan igaz, mert a feltétel hamis), míg $a_n \to a \;\not\Longrightarrow\; \text{(e)}$.

### (f) $|a_n - a| < \frac{1}{\varepsilon}$: **Ekvivalens** ($a_n \to a \iff \text{(f)}$)
- **($\implies$):** Ha $a_n \to a$, akkor bármely $\varepsilon > 0$-hoz a $\tilde{\varepsilon} = \frac{1}{\varepsilon} > 0$ szintén pozitív, így a definíció szerint létezik $N$, amelytől $|a_n - a| < \frac{1}{\varepsilon}$.
- **($\impliedby$):** Ha (f) teljesül, és $\varepsilon' > 0$ tetszőleges, akkor alkalmazzuk (f)-et a $\varepsilon = \frac{1}{\varepsilon'} > 0$ (nagy!) értékre: ekkor létezik $n_\varepsilon$, hogy $\forall n \ge n_\varepsilon$-re
  $$|a_n - a| < \frac{1}{1 / \varepsilon'} = \varepsilon'.$$
  *(A kulcs: mivel az állítás **minden** $\varepsilon > 0$-ra szól, a nagyon nagy $\varepsilon$-ok adják a nagyon kicsi $\frac{1}{\varepsilon}$ hibakorlátokat!)*

### (g) $|a_n - \varepsilon| \le 10$: **Erősebb / lehetetlen** (egyetlen sorozatra sem teljesül: $\text{(g)} \implies a_n \to a$ üresen igaz, de $a_n \to a \;\not\Longrightarrow\; \text{(g)}$)
- Figyeljük meg, hogy ebben az állításban $\varepsilon$ nem a hibakorlát, hanem a **célpont** szerepében áll, és az állítás $a$-tól független!
- Vegyük egyszer $\varepsilon = 1$-re: egy $N_1$ indextől kezdve $|a_n - 1| \le 10 \implies a_n \le 11$.
- Vegyük másodszor $\varepsilon = 100$-ra: egy $N_2$ indextől kezdve $|a_n - 100| \le 10 \implies a_n \ge 90$.
- Ekkor minden $n \ge \max\{N_1, N_2\}$ indexre egyszerre kellene teljesülnie $a_n \le 11$-nek és $a_n \ge 90$-nek, ami **lehetetlen**!
- Tehát (g) szintén **egyetlen sorozatra sem teljesül**, így $a_n \to a \;\not\Longrightarrow\; \text{(g)}$, míg formálisan (üresen) $\text{(g)} \implies a_n \to a$ igaz. $\blacksquare$

::: elmelet
**Elméleti háttér — az általános $g(\varepsilon)$-teszt a határérték-definíció variációira.**

**Tétel:** *Legyen $g : (0, +\infty) \to \mathbb{R}$ tetszőleges függvény, és tekintsük a*
$$(*) \quad \forall \varepsilon > 0\ \exists n_\varepsilon \in \mathbb{N}\ \forall n \ge n_\varepsilon : |a_n - a| < g(\varepsilon) \quad (\text{vagy } \le g(\varepsilon))$$
*állítást.*
1. **Ha $g(\varepsilon) > 0$ minden $\varepsilon > 0$-ra, és $\inf_{\varepsilon > 0} g(\varepsilon) = 0$**, akkor $(*)$ **ekvivalens** az $a_n \to a$ állítással.
   *Bizonyítás:* Ha $a_n \to a$, alkalmazzuk $a_n \to a$-t a $g(\varepsilon) > 0$ hibakorlátra (szigorú egyenlőtlenségből $\le$ is következik). Megfordítva, adott $\varepsilon' > 0$-hoz az $\inf g = 0$ miatt létezik olyan $\varepsilon > 0$, amelyre $0 < g(\varepsilon) < \varepsilon'$ (és akkor $|a_n - a| \le g(\varepsilon) < \varepsilon'$). Ezért ekvivalens az $5\varepsilon$, $\varepsilon^2$, $\sqrt{\varepsilon}$ és $\frac{1}{\varepsilon}$ is!
2. **Ha $g(\varepsilon) > 0$ minden $\varepsilon > 0$-ra, de $\inf_{\varepsilon > 0} g(\varepsilon) = c > 0$**, akkor $(*)$ **gyengébb**: pontosan azt jelenti, hogy egy indextől a tagok lényegében $c$-nél nem sokkal távolabb vannak $a$-tól ($\limsup |a_n - a| \le c$, pl. $1 + \varepsilon$ esetén $c = 1$).
3. **Ha létezik $\varepsilon > 0$, amelyre $g(\varepsilon) < 0$ (vagy szigorú $<$ esetén $g(\varepsilon) \le 0$)**, akkor $(*)$ **ellentmondásos** és egyetlen sorozatra sem teljesül (pl. $\varepsilon - 1$).
:::

---

## 42*. feladat

Bontsuk fel a számegyenest végtelen sok páronként diszjunkt sűrű halmaz egyesítésére.

**Megoldás.**

### Konstrukció (a $\mathbb{Q}$ racionális számok eltoltjai $\sqrt{2}$ többszöröseivel)

Minden $k \in \mathbb{N} = \{1, 2, 3, \dots\}$ pozitív egészre definiáljuk a következő halmazt:
$$A_k = \mathbb{Q} + k\sqrt{2} = \{q + k\sqrt{2} : q \in \mathbb{Q}\}.$$
Az ezeken kívül maradó összes valós számot gyűjtsük össze az $A_0$ halmazba:
$$A_0 = \mathbb{R} \setminus \bigcup_{k=1}^{\infty} A_k.$$

Ellenőrizzük a felbontás mindhárom kívánt tulajdonságát!

1. **Egyesítésük a teljes $\mathbb{R}$ számegyenes:**
   Az $A_0$ definíciója miatt nyilvánvalóan:
   $$\bigcup_{k=0}^{\infty} A_k = A_0 \cup \bigcup_{k=1}^{\infty} A_k = \mathbb{R}.$$

2. **A halmazok páronként diszjunktak:**
   - Az $A_0$ halmaz definíciója szerint diszjunkt minden $A_k$-tól ($k \ge 1$).
   - Legyenek $k \neq l$ ($k, l \ge 1$), és tegyük fel indirekt, hogy létezik közös elem: $x \in A_k \cap A_l$. Ekkor léteznek $q_1, q_2 \in \mathbb{Q}$ számok, amelyekre:
     $$q_1 + k\sqrt{2} = q_2 + l\sqrt{2} \implies (k - l)\sqrt{2} = q_2 - q_1.$$
     Mivel $k \neq l$, oszthatunk $(k - l) \in \mathbb{Z} \setminus \{0\}$-val:
     $$\sqrt{2} = \frac{q_2 - q_1}{k - l} \in \mathbb{Q},$$
     hiszen racionális számok különbsége és hányadosa racionális. Ez azonban ellentmond annak, hogy $\sqrt{2}$ irracionális! Tehát $A_k \cap A_l = \emptyset$.

3. **Mindegyik $A_k$ ($k \ge 0$) sűrű $\mathbb{R}$-ben:**
   *(Egy $H \subseteq \mathbb{R}$ halmaz sűrű, ha minden nemüres $(a, b)$ nyílt intervallumban van legalább egy eleme.)*
   - **$A_k$ sűrű minden $k \ge 1$-re:** Legyen $(a, b)$ tetszőleges nyílt intervallum ($a < b$). Tekintsük a balra eltolt $(a - k\sqrt{2},\ b - k\sqrt{2})$ nemüres nyílt intervallumot! Mivel $\mathbb{Q}$ sűrű $\mathbb{R}$-ben (5. feladat elméleti háttere), létezik olyan $q \in \mathbb{Q}$, amelyre:
     $$a - k\sqrt{2} < q < b - k\sqrt{2} \iff a < q + k\sqrt{2} < b.$$
     Így a $q + k\sqrt{2} \in A_k$ elem beleesik az $(a, b)$ intervallumba.
   - **$A_0$ sűrű:** Állítjuk, hogy $\mathbb{Q} \subseteq A_0$! Valóban, bármely $k \ge 1$ és $q \in \mathbb{Q}$ esetén a $q + k\sqrt{2}$ szám irracionális (2. feladat: racionális és nemnulla racionális $\times$ irracionális összege irracionális), így $\bigcup_{k=1}^{\infty} A_k \subseteq \mathbb{R} \setminus \mathbb{Q}$. Ebből következik, hogy minden racionális szám az $A_0$ komplementerben marad: $\mathbb{Q} \subseteq A_0$. Mivel $\mathbb{Q}$ sűrű $\mathbb{R}$-ben, az őt tartalmazó $A_0$ is sűrű $\mathbb{R}$-ben. $\blacksquare$

*(Megjegyzés: létezik ennél elemibb, $\sqrt{2}$ nélküli konstrukció is, például a különböző prímszám-hatványú nevezőjű törtek: $B_k = \left\{\frac{m}{p_k^r} : m \in \mathbb{Z} \setminus p_k\mathbb{Z},\ r \in \mathbb{N}\right\}$, ahol $p_k$ a $k$-adik prím, és $B_0 = \mathbb{R} \setminus \bigcup_{k \ge 1} B_k$!)*

::: elmelet
**Elméleti háttér — az $\mathbb{R}$ csoportjának $\mathbb{Q}$-mellékosztályai és a Vitali-halmaz.**

**1. Mellékosztályok:**
Definiáljunk egy relációt $\mathbb{R}$-en: $x \sim y \iff x - y \in \mathbb{Q}$. Könnyű ellenőrizni, hogy ez **ekvivalenciareláció** (reflexív: $0 \in \mathbb{Q}$; szimmetrikus: $-(x-y) \in \mathbb{Q}$; tranzitív: $(x-y)+(y-z) \in \mathbb{Q}$). Az $x$-et tartalmazó ekvivalenciaosztály éppen az $x + \mathbb{Q} = \{x + q : q \in \mathbb{Q}\}$ halmaz, és **minden egyes ekvivalenciaosztály sűrű $\mathbb{R}$-ben** (ugyanúgy, mint $\mathbb{Q} + k\sqrt{2}$)!
Mivel $\mathbb{Q}$ csak megszámlálható, $\mathbb{R}$ pedig nem az, ezért valójában **kontinuum sok** páronként diszjunkt, megszámlálható és sűrű mellékosztály létezik — a feladat megoldása ezek közül választott ki megszámlálhatóan sokat ($A_1, A_2, \dots$), és az összes többit egybefogta $A_0$-ba.

**2. Kapcsolat a mértékelmélettel (Vitali-tétel):**
Ha minden $x + \mathbb{Q}$ ekvivalenciaosztályból kiválasztunk pontosan egy pontot a $[0, 1]$ intervallumban (kiválasztási axióma), a kapott $V$ halmaznak nem adható értelmes „hosszúság” (Lebesgue-mérték), amely eltolás-invariáns és megszámlálhatóan additív: ez a híres nem-mérhető Vitali-halmaz.
:::

---

## 43*. feladat

Adjunk meg olyan számsorozatot, melyben minden természetes szám végtelen sokszor szerepel.

**Megoldás.**

A feladatban $\mathbb{N} = \{1, 2, 3, \dots\}$ (de a módszer azonnal kiegészíthető a $0$-ra is). Adunk két teljesen különböző típusú konstrukciót: egy szemléletes „blokkos” konstrukciót és egy zárt számelméleti képletet.

### 1. konstrukció: Növekvő blokkok egymás után írása

Írjuk le egymás után a $k$-adik blokkban az $1, 2, \dots, k$ számokat ($k = 1, 2, 3, \dots$):
$$(a_n) = \underbrace{1}_{1.\text{ blokk}};\ \underbrace{1, 2}_{2.\text{ blokk}};\ \underbrace{1, 2, 3}_{3.\text{ blokk}};\ \underbrace{1, 2, 3, 4}_{4.\text{ blokk}};\ \dots$$
Azaz az első néhány tag: $1, 1, 2, 1, 2, 3, 1, 2, 3, 4, 1, 2, 3, 4, 5, \dots$
- *Igazolás:* Legyen $m \in \mathbb{N}$ tetszőleges természetes szám. Mivel minden $k \ge m$ esetén a $k$-adik blokk az $1, 2, \dots, k$ számokból áll, az $m$ szám szerepel az $m$-edik, az $(m + 1)$-edik, az $(m + 2)$-edik, … blokkban is — vagyis pontosan végtelen sokszor fordul elő a sorozatban! *(Ha $0$-t is akarjuk, kezdjük minden blokkot $0$-val: $0; 0,1; 0,1,2; \dots$)*

*(Zárt indexképlet ehhez a sorozathoz: a $k$-adik blokk $\frac{k(k-1)}{2}$ tag után kezdődik; pontosabban ha $k$ a legnagyobb egész, amelyre $\frac{k(k-1)}{2} < n$, akkor $a_n = n - \frac{k(k-1)}{2}$.)*

### 2. konstrukció: Számelméleti képlet (prímhatvány-kitevővel)

Minden $n \in \mathbb{N}$ pozitív egész egyértelműen felírható egy $2$-hatvány és egy páratlan pozitív egész szorzataként (a $2$-es prímtényező kitevője $v_2(n)$ a prímtényezős felbontásban):
$$n = 2^{a} \cdot (2b - 1), \qquad \text{ahol } a \in \{0, 1, 2, \dots\} \text{ és } b \in \mathbb{N}.$$
Definiáljuk a sorozatot így:
$$x_n = a + 1 \qquad (\text{azaz a } 2\text{-es kitevője növelve } 1\text{-gyel}).$$
Az első néhány tag ($n = 1, 2, 3, 4, 5, 6, 7, 8, \dots$-ra):
$$1,\ 2,\ 1,\ 3,\ 1,\ 2,\ 1,\ 4,\ \dots$$
- *Igazolás:* Tetszőleges $m \in \mathbb{N}$-re válasszuk $a = m - 1$-et és futtassuk végig $b = 1, 2, 3, \dots$-ot! Ekkor az $n_b = 2^{m - 1}(2b - 1)$ indexek végtelen sok különböző természetes számot adnak ($n_1 < n_2 < n_3 < \dots$), és mindegyikükre $x_{n_b} = (m - 1) + 1 = m$. Így minden $m \in \mathbb{N}$ végtelen sokszor szerepel! $\blacksquare$

::: elmelet
**Elméleti háttér — sűrűsödési értékek és a teljessé tett konstrukció a racionális számokra.**

**1. Sűrűsödési pontok:**
Ha egy $m$ érték végtelen sokszor előfordul egy $(a_n)$ sorozatban ($a_{n_k} = m$), akkor az $(a_{n_k})$ állandó részsorozat $m$-hez konvergál, így $m$ a sorozat **sűrűsödési pontja** (torlódási pontja). A fenti sorozatnak tehát minden $m \in \mathbb{N}$ sűrűsödési pontja, $\liminf a_n = 1$ és $\limsup a_n = +\infty$.

**2. Lehet-e egy sorozatnak *minden valós szám* a sűrűsödési pontja?**
**Igen!** Ha az $1, 2, 3, \dots$ számok helyett a racionális számok egy $q_1, q_2, q_3, \dots$ felsorolását írjuk le ugyanebben a blokkos sémában:
$$q_1;\ q_1, q_2;\ q_1, q_2, q_3;\ \dots$$
akkor ebben minden racionális szám végtelen sokszor szerepel! Mivel $\mathbb{Q}$ sűrű $\mathbb{R}$-ben, bármely $x \in \mathbb{R}$ valós számhoz és bármely $\varepsilon > 0$-hoz van $q_m \in (x - \varepsilon, x + \varepsilon)$, és mivel $q_m$ végtelen sokszor szerepel, az $x$ bármely $\varepsilon$-környezetében végtelen sok sorozattag esik — vagyis ennek az egyetlen sorozatnak **az egész $\mathbb{R}$** a sűrűsödési pontjainak halmaza!
:::

---

## Röpzhra

**Definíciók:** $\lim a_n = a$, $\lim a_n = +\infty$, sorozat átrendezése.

**Tételek:** $a_n \to a$-val ekvivalens tulajdonság $B(a, \varepsilon)$-beli tagokkal, $a_n \to a$ és korlátosság, monoton növő sorozatok és konvergencia, rendőrelv.
