# Analízis 1 – 5. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

Alapfogalmak és tételek a feladatsorhoz:
- **Végtelen határérték ($\pm\infty$):** $\lim_{n \to \infty} a_n = +\infty$, ha $\forall K \in \mathbb{R}\ \exists N \in \mathbb{N}\ \forall n \ge N : a_n > K$; hasonlóan $\lim_{n \to \infty} a_n = -\infty$, ha $\forall K \in \mathbb{R}\ \exists N \in \mathbb{N}\ \forall n \ge N : a_n < K$.
- **Műveleti szabályok és kritikus (határozatlan) alakok:** Véges határértékek esetén $\lim(a_n \pm b_n) = \lim a_n \pm \lim b_n$, $\lim(a_n b_n) = \lim a_n \cdot \lim b_n$, és $\lim \frac{a_n}{b_n} = \frac{\lim a_n}{\lim b_n}$ (ha $\lim b_n \neq 0$). Kritikus típusok: $\infty - \infty$, $0 \cdot \infty$, $\frac{0}{0}$, $\frac{\infty}{\infty}$, $\frac{a}{0}$ ($a \neq 0$), $1^\infty$, $0^0$, $\infty^0$.
- **Rendőrelv:** Ha egy indextől kezdve $b_n \le a_n \le c_n$ és $\lim b_n = \lim c_n = L$, akkor $\lim a_n = L$. (Tágabb változat: ha $b_n \le a_n$ és $b_n \to +\infty$, akkor $a_n \to +\infty$.)
- **Korlátos $\times$ nullsorozat:** Ha $(b_n)$ korlátos és $a_n \to 0$, akkor $a_n b_n \to 0$.
- **Cauchy-kritérium:** Egy $(a_n)$ valós sorozat pontosan akkor konvergens, ha Cauchy-sorozat: $\forall \varepsilon > 0\ \exists N \in \mathbb{N}\ \forall m, n \ge N : |a_m - a_n| < \varepsilon$.

---

## 44. feladat

Mondjuk ki a $\lim\limits_{n \to \infty} a_n = -\infty$ definícióját és annak tagadását.

**Megoldás.**

### 1. A definíció

Egy $(a_n)$ valós számsorozat **határértéke $-\infty$** (jelölése: $\lim_{n \to \infty} a_n = -\infty$ vagy $a_n \to -\infty$), ha tetszőleges $K$ valós számhoz létezik olyan küszöbindex, amelytől kezdve a sorozat minden tagja szigorúan kisebb $K$-nál:
$$\forall K \in \mathbb{R}\ \exists N \in \mathbb{N}\ \forall n \ge N : a_n < K.$$
*(Ekvivalens megfogalmazások: $-a_n \to +\infty$, illetve a sorozatnak minden $K \in \mathbb{R}$-re csak véges sok olyan tagja van, amely $\ge K$.)*

### 2. A definíció tagadása

Használjuk a kvantorok tagadási szabályát ($\neg\forall \equiv \exists\neg$, $\neg\exists \equiv \forall\neg$, és $\neg(a_n < K) \iff a_n \ge K$):
$$\lim_{n \to \infty} a_n \neq -\infty \iff \exists K \in \mathbb{R}\ \forall N \in \mathbb{N}\ \exists n \ge N : a_n \ge K.$$
*Szavakban:* Létezik olyan $K$ valós szám (korlát), amelynél nagyobb vagy egyenlő tagja **végtelen sok** van a sorozatnak (vagyis a sorozatnak van alulról korlátos részsorozata).

*Példa:* Az $a_n = (-1)^n \cdot n$ sorozat nem tart $-\infty$-hez, mert bár a páratlan indexű tagok ($-1, -3, -5, \dots$) bármilyen $K$ alá mennek, a páros indexű tagok ($2, 4, 6, \dots$) mind $\ge K = 0$ maradnak! $\blacksquare$

::: elmelet
**Elméleti háttér — a bővített számegyenes környezetei és a három határérték egysége.**

A $\overline{\mathbb{R}} = \mathbb{R} \cup \{-\infty, +\infty\}$ bővített számegyenesen a pontok környezetei:
- $a \in \mathbb{R}$ pont környezetei: $(a - \varepsilon, a + \varepsilon)$ ($\varepsilon > 0$);
- $+\infty$ környezetei: $(K, +\infty)$ ($K \in \mathbb{R}$);
- $-\infty$ környezetei: $(-\infty, K)$ ($K \in \mathbb{R}$).

Ezzel a véges, a $+\infty$ és a $-\infty$ határérték definíciója **egyetlen közös mondattá** egyesül:
> $\lim_{n \to \infty} a_n = A \in \overline{\mathbb{R}}$ pontosan akkor, ha $A$ minden $U$ környezetéhez létezik olyan $N \in \mathbb{N}$, hogy minden $n \ge N$-re $a_n \in U$.

*Fontos figyelmeztetés:* A $-\infty$ **nem** valós szám, ezért az olyan írásmódok, mint „$|a_n - (-\infty)| < \varepsilon$”, értelmetlenek! Továbbá az, hogy egy sorozat *alulról nem korlátos*, még **nem elég** az $a_n \to -\infty$-hez (pl. $0, -2, 0, -4, 0, -6, \dots$ alulról nem korlátos, de végtelen sokszor $0$, így nem tart $-\infty$-hez).
:::

---

## 45. feladat

Mutassuk meg, hogy $\lim\limits_{n \to \infty} a_n = \infty$ acsa, ha $\forall K \in \mathbb{R}$-re az $(a_n)$-nek csak véges sok tagja kisebb $K$-nál.

**Megoldás.**

A $\lim_{n \to \infty} a_n = +\infty$ definíciója:
$$\forall K \in \mathbb{R}\ \exists N \in \mathbb{N}\ \forall n \ge N : a_n > K.$$

- **($\implies$) Ha $\lim_{n \to \infty} a_n = +\infty$, akkor $\forall K \in \mathbb{R}$-re csak véges sok tag kisebb $K$-nál:**
  Legyen $K \in \mathbb{R}$ tetszőleges. A definíció szerint létezik olyan $N \in \mathbb{N}$, hogy minden $n \ge N$ esetén $a_n > K$. Ez azt jelenti, hogy az $a_n < K$ egyenlőtlenség legfeljebb az $n \in \{1, 2, \dots, N - 1\}$ indexekre teljesülhet — ezek száma pedig legfeljebb $N - 1$, vagyis **véges**.

- **($\impliedby$) Ha $\forall K \in \mathbb{R}$-re csak véges sok tag kisebb $K$-nál, akkor $\lim_{n \to \infty} a_n = +\infty$:**
  Legyen $K \in \mathbb{R}$ tetszőleges! *(Vigyázat: a definíció szigorúan $a_n > K$-t kíván, míg a „nem kisebb $K$-nál” csak $a_n \ge K$-t adna — ezért a feltételt $K' = K + 1$-re alkalmazzuk!)*
  A feltétel szerint a $K + 1$-nél kisebb tagok indexeinek halmaza,
  $$E = \{n \in \mathbb{N} : a_n < K + 1\},$$
  véges halmaz.
  - Ha $E = \emptyset$, válasszuk $N = 1$-et.
  - Ha $E \neq \emptyset$, akkor mint nemüres véges természetes számokból álló halmaznak, van legnagyobb eleme; válasszuk $N = \max E + 1 \in \mathbb{N}$-et.
  Mindkét esetben minden $n \ge N$ indexre $n \notin E$, vagyis:
  $$a_n \ge K + 1 > K.$$
  Mivel ez minden $K \in \mathbb{R}$-re megtehető, $\lim_{n \to \infty} a_n = +\infty$. $\blacksquare$

::: elmelet
**Elméleti háttér — a „majdnem minden” nyelv és a sorozat átrendezése.**

**1. „Egy indextől kezdve” $\iff$ „véges sok kivétellel”:**
Egy $P(n)$ tulajdonság pontosan akkor igaz $\exists N\ \forall n \ge N : P(n)$ módon, ha a $\{n \in \mathbb{N} : \neg P(n)\}$ kivételhalmaz véges. Ez a nézőpontváltás teszi átláthatóvá két alapvető tulajdonság bizonyítását:
- *Véges sok tag megváltoztatása:* Ha véges sok indexen megváltoztatjuk a sorozat értékét, a kivételhalmazhoz legfeljebb véges sok új index kerül, tehát véges marad — a határérték (és konvergencia) változatlan.
- *Sorozat átrendezése:* Ha $\pi : \mathbb{N} \to \mathbb{N}$ bijekció, és $b_n = a_{\pi(n)}$, akkor $\pi^{-1}(E)$ szintén véges halmaz (mert bijekció alatt véges halmaz ősképe véges)! Ezért bármely sorozat tetszőleges átrendezése pontosan ugyanoda konvergál (vagy ugyanúgy divergál), mint az eredeti sorozat! *(Figyelem: ez sorozatokra igaz, **végtelen sorok** tagjainak átrendezésekor viszont megváltozhat az összeg — Riemann átrendezési tétele!)*

**2. Miért kellett a $K + 1$-trükk?**
A szigorú ($a_n > K$) és a gyenge ($a_n \ge K$) feltétel ekvivalens minden határérték-definícióban, mert egy $1$-gyel nagyobb $K + 1$ küszöbre alkalmazott gyenge egyenlőtlenség szigorút ad $K$-ra.
:::

---

## 46. feladat

Adjunk meg adott $K$-hoz $n_K$-t a következő sorozatok esetében:

a) $n - \sqrt{n}$; b) $(1 + \dots + n)/n$; c) $(\sqrt{1} + \sqrt{2} + \dots + \sqrt{n})/n$; d) $\dfrac{n^2 - 10n}{10n + 100}$; e) $2^n/n$.

**Megoldás.**

Olyan $n_K \in \mathbb{N}$ küszöbindexet adunk meg, amelyre minden $n \ge n_K$ (így minden $n > n_K$) esetén $a_n > K$ teljesül. Ha $K \le 0$, elegendő $K' = \max\{K, 0\}$ helyett egy pozitív $K$-val számolnunk, vagy a képletben $\max$-ot vennünk úgy, hogy $n_K \in \mathbb{N}$ biztosan teljesüljön.

### (a) $a_n = n - \sqrt{n}$
Emeljük ki a domináns tényezőt: $n - \sqrt{n} = \sqrt{n}(\sqrt{n} - 1)$.
Ha $n \ge 4$, akkor $\sqrt{n} \ge 2 \implies \frac{\sqrt{n}}{2} \ge 1 \implies \sqrt{n} - 1 \ge \frac{\sqrt{n}}{2}$. Ezért minden $n \ge 4$-re:
$$n - \sqrt{n} = \sqrt{n}(\sqrt{n} - 1) \ge \sqrt{n} \cdot \frac{\sqrt{n}}{2} = \frac{n}{2}.$$
Elegendő tehát, ha $\frac{n}{2} > K \iff n > 2K$ (és $n \ge 4$). Így minden $K \in \mathbb{R}$-re jó választás:
$$n_K = \max\{4,\ \lfloor 2K \rfloor + 1\}.$$

### (b) $a_n = \frac{1 + 2 + \dots + n}{n}$
Használjuk az $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ összegképletet:
$$a_n = \frac{\frac{n(n + 1)}{2}}{n} = \frac{n + 1}{2}.$$
Oldjuk meg közvetlenül az $\frac{n + 1}{2} > K$ egyenlőtlenséget:
$$\frac{n + 1}{2} > K \iff n + 1 > 2K \iff n > 2K - 1.$$
Mivel az egészrész tulajdonsága szerint $\lfloor 2K \rfloor > 2K - 1$, ezért ha még az $n_K \ge 1$ feltételt is biztosítjuk (ha $K \le 0$, $\lfloor 2K \rfloor \le 0$ volna!), jó választás:
$$n_K = \max\{1,\ \lfloor 2K \rfloor\} \qquad (\text{vagy } \max\{1,\ \lfloor 2K \rfloor + 1\}).$$

### (c) $a_n = \frac{\sqrt{1} + \sqrt{2} + \dots + \sqrt{n}}{n}$
Használjuk a „nagy fél” becslési módszert! Hagyjuk el az összeg első felét, és tartsuk meg csak az $\frac{n}{2} \le k \le n$ indexű tagokat:
- ha $n = 2m$ páros, a $k = m, m + 1, \dots, 2m$ tagok száma $m + 1 > \frac{n}{2}$, és mindegyik $\ge \sqrt{m} = \sqrt{\frac{n}{2}}$;
- ha $n = 2m + 1$ páratlan, a $k = m + 1, \dots, 2m + 1$ tagok száma $m + 1 > \frac{n}{2}$, és mindegyik $\ge \sqrt{m + 1} > \sqrt{\frac{n}{2}}$.

Tehát minden $n \in \mathbb{N}$-re igaz az alsó becslés:
$$a_n \ge \frac{1}{n} \cdot \frac{n}{2} \sqrt{\frac{n}{2}} = \frac{\sqrt{n}}{2\sqrt{2}} = \sqrt{\frac{n}{8}}.$$
Ha $K < 0$, akkor $n = 1$-re is $a_1 = 1 > K$; ha $K \ge 0$, akkor
$$\sqrt{\frac{n}{8}} > K \iff \frac{n}{8} > K^2 \iff n > 8K^2.$$
Így minden $K \in \mathbb{R}$-re jó választás (ha $K' = \max\{K, 0\}$):
$$n_K = \lfloor 8(\max\{K, 0\})^2 \rfloor + 1.$$

### (d) $a_n = \frac{n^2 - 10n}{10n + 100}$
Becsüljük a számlálót alulról, a nevezőt felülről!
- Ha $n \ge 20$, akkor $10n \le \frac{n}{2}\cdot n = \frac{n^2}{2}$, tehát $n^2 - 10n \ge n^2 - \frac{n^2}{2} = \frac{n^2}{2} > 0$.
- Ugyanakkor $n \ge 20$-ra $100 \le 5n$, így a nevezőre $0 < 10n + 100 \le 10n + 5n = 15n$.

A két becslést egyesítve minden $n \ge 20$-ra:
$$a_n = \frac{n^2 - 10n}{10n + 100} \ge \frac{n^2 / 2}{15n} = \frac{n}{30}.$$
Elegendő tehát, ha $\frac{n}{30} > K \iff n > 30K$ (és $n \ge 20$), vagyis:
$$n_K = \max\{20,\ \lfloor 30K \rfloor + 1\}.$$

### (e) $a_n = \frac{2^n}{n}$
Minden $n \ge 2$ esetén a binomiális tételből tartsuk meg a $k = 2$ tagot (minden elhagyott tag pozitív):
$$2^n = (1 + 1)^n = \sum_{k=0}^n \binom{n}{k} > \binom{n}{2} = \frac{n(n - 1)}{2}.$$
Osszuk el mindkét oldalt $n > 0$-val:
$$\frac{2^n}{n} > \frac{n - 1}{2} \qquad (\forall n \ge 2).$$
Elegendő, ha $\frac{n - 1}{2} > K \iff n > 2K + 1$ (és $n \ge 2$), ezért jó választás:
$$n_K = \max\{2,\ \lfloor 2K \rfloor + 2\}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — az explicit $n_K$ küszöbkeresés alapsémája.**

Ha $\lim_{n \to \infty} a_n = +\infty$ igazolásához $n_K$-t kell adni, az eljárás pontosan párhuzamos a véges határértéknél használt $\varepsilon$–$n_\varepsilon$ kereséssel, csak itt **alulról** becslünk:
1. Keressünk egy $n_0 \in \mathbb{N}$ indextől kezdve olyan egyszerű, monoton növő $b_n$ alsó becslést ($a_n \ge b_n$), amelyről ránézésre megoldható a $b_n > K$ egyenlőtlenség!
2. Vigyázzunk két buktatóra:
   - Az $n_K$ küszöbnek **mindig $\ge n_0$-nak és $\ge 1$-nek** kell lennie (különben negatív vagy $0$ is kijöhet kis/negatív $K$-kra, vagy olyan $n$, ahol a becslésünk még hamis volt). Ezért írunk $\max\{n_0, \dots\}$-ot!
   - A „nagy fél” trükk ($c$ rész) különösen hasznos növekvő tagok összegeinél: $\sum_{k=1}^n f(k) \ge \frac{n}{2} f(n/2)$.
:::

---

## 47. feladat

Bizonyítandó, hogy egy konvergens sorozatnak mindig van legkisebb vagy legnagyobb tagja.

**Megoldás.**

Legyen $(a_n)$ konvergens sorozat, és jelölje $a = \lim_{n \to \infty} a_n \in \mathbb{R}$ a határértékét. Három esetet különböztetünk meg attól függően, hogyan helyezkednek el a sorozat tagjai az $a$ határértékhez képest:

1. **1. eset: A sorozat minden tagja egyenlő $a$-val** ($\forall n \in \mathbb{N} : a_n = a$).
   Ekkor a sorozat állandó, így bármely tagja egyszerre legkisebb **és** legnagyobb tagja is a sorozatnak.

2. **2. eset: Létezik a határértéknél szigorúan nagyobb tag**, azaz van olyan $m \in \mathbb{N}$, amelyre $a_m > a$.
   Ekkor megmutatjuk, hogy a sorozatnak van **legnagyobb tagja**.
   Legyen $\varepsilon = a_m - a > 0$. Mivel $a_n \to a$, a konvergencia definíciója szerint létezik olyan $N \in \mathbb{N}$ küszöbindex, hogy
   $$\forall n \ge N : |a_n - a| < \varepsilon \implies a_n < a + \varepsilon = a_m.$$
   *(Megjegyzés: ebből azonnal következik, hogy $m < N$, hiszen $n = m$-re $a_m < a_m$ lehetetlen volna!)*
   Tekintsük most az első $N - 1$ tag véges halmazát ($N - 1 \ge m \ge 1$, tehát nemüres), és legyen ennek maximuma:
   $$M = \max\{a_1, a_2, \dots, a_{N-1}\}.$$
   Mivel $m \le N - 1$, azért $M \ge a_m$, és $M$ szerepel a sorozatban (egyenlő valamelyik $a_k$-val, $1 \le k \le N - 1$). Továbbá minden $n \in \mathbb{N}$-re:
   - ha $n < N$, akkor $a_n \le M$ a maximum definíciója szerint;
   - ha $n \ge N$, akkor $a_n < a_m \le M$.
   Tehát $M$ a sorozat **legnagyobb tagja**!

3. **3. eset: Létezik a határértéknél szigorúan kisebb tag**, azaz van olyan $m \in \mathbb{N}$, amelyre $a_m < a$.
   Szimmetrikusan (vagy a $(-a_n)$ sorozatra alkalmazva a 2. esetet): legyen $\varepsilon = a - a_m > 0$. Van $N \in \mathbb{N}$, hogy $n \ge N$-re $a_n > a - \varepsilon = a_m$, amiből $m < N$. Ekkor $m_0 = \min\{a_1, \dots, a_{N-1}\}$ a sorozat **legkisebb tagja**!

Mivel ha nem minden tag $a$, akkor van $a$-tól különböző tag (amely vagy $> a$, vagy $< a$), a három eset lefedi az összes lehetőséget. Tehát minden konvergens sorozatnak van legkisebb vagy legnagyobb tagja. $\blacksquare$

::: elmelet
**Elméleti háttér — a „fej + farok” módszer, és az $\{a_n\}$ értékkészlet szuprémuma.**

**1. A „fej + farok” szétválasztás:**
A konvergencia definíciója szerint tetszőleges $\varepsilon > 0$-ra a sorozat két részre bontható:
- egy **véges „fejre”** ($a_1, \dots, a_{N-1}$), amelynek véges halmazként mindig van minimuma és maximuma, és
- egy **végtelen „farokra”** ($n \ge N$), amely teljesen az $(a - \varepsilon, a + \varepsilon)$ sávban marad.

Ugyanez a felbontás bizonyítja a kurzus egyik alaptételét: *minden konvergens sorozat korlátos* ($\varepsilon = 1$-gyel: $|a_n| \le \max\{|a_1|, \dots, |a_{N-1}|, |a| + 1\}$).

**2. Miért nem biztos, hogy *mindkettő* (min és max is) létezik?**
- Ha van $a$-nál nagyobb *és* $a$-nál kisebb tag is (pl. $a_n = \frac{(-1)^n}{n}$), akkor mind minimum, mind maximum létezik.
- Ha minden tag $> a$ (pl. $a_n = \frac{1}{n} \to 0$), akkor maximum van ($1$), de minimum nincs ($\inf = 0 \notin \{a_n\}$).
- Ha minden tag $< a$ (pl. $a_n = -\frac{1}{n} \to 0$), akkor minimum van ($-1$), de maximum nincs.
Ha viszont *egyik* szélső tag sincs meg (52. feladat), a sorozat biztosan **divergens**!
:::

---

## 48. feladat

Bizonyítsuk be, hogy ha $A \subset \mathbb{R}$, $A \neq \emptyset$ és $\sup A = \alpha \notin A$, akkor létezik olyan $(a_n)$ sorozat, amelyre $\forall n \in \mathbb{N}$-re $a_n \in A$, $(a_n)$ szigorúan monoton növekedő és $a_n \to \alpha$. Igaz-e az állítás akkor is, ha $\alpha \in A$?

**Megoldás.**

### 1. Bizonyítás az $\alpha \notin A$ esetben (rekurzív konstrukció)

- **Kezdőelem ($n = 1$):** Mivel $A \neq \emptyset$, válasszunk ki egy tetszőleges $a_1 \in A$ elemet. Mivel $\alpha = \sup A$ felső korlátja $A$-nak, $a_1 \le \alpha$; mivel azonban $\alpha \notin A$, egyenlőség nem állhat fenn, tehát $a_1 < \alpha$.
- **Rekurzív lépés ($n \to n + 1$):** Tegyük fel, hogy az $a_1 < a_2 < \dots < a_n$ ($a_i \in A$) tagokat már úgy választottuk meg, hogy $a_n < \alpha$.
  Definiáljuk a következő küszöböt:
  $$c_n = \max\left\{a_n,\ \alpha - \frac{1}{n}\right\}.$$
  Mivel $a_n < \alpha$ és $\alpha - \frac{1}{n} < \alpha$, a két szám maximuma is szigorúan kisebb $\alpha$-nál: $c_n < \alpha$.
  Mivel $\alpha = \sup A$ a *legkisebb* felső korlátja $A$-nak, a nála kisebb $c_n$ **nem** felső korlát, tehát létezik olyan $a_{n+1} \in A$ elem, amelyre:
  $$a_{n+1} > c_n = \max\left\{a_n,\ \alpha - \frac{1}{n}\right\}.$$
  Ugyanakkor $a_{n+1} \in A$ és $\alpha \notin A$, ezért $a_{n+1} < \alpha$.

- **A három kívánt tulajdonság ellenőrzése:**
  1. $a_n \in A$ minden $n \in \mathbb{N}$-re (a konstrukció szerint).
  2. $a_{n+1} > c_n \ge a_n$, tehát $(a_n)$ **szigorúan monoton növekvő**.
  3. Minden $n \ge 2$-re ($k = n - 1$-gyel) $a_n > c_{n-1} \ge \alpha - \frac{1}{n - 1}$, tehát:
     $$\alpha - \frac{1}{n - 1} < a_n < \alpha \qquad (\forall n \ge 2).$$
     Mivel $\alpha - \frac{1}{n - 1} \to \alpha$ és $\alpha \to \alpha$, a rendőrelv alapján **$a_n \to \alpha$**. $\blacksquare$

### 2. Igaz-e az állítás akkor is, ha $\alpha \in A$?

**Általában NEM igaz!**
- *Ellenpélda:* Legyen $A = \{0\}$ (vagy általánosabban $A = [0, 1] \cup \{2\}$, amelyben $\alpha = 2$ egy **izolált pont**, azaz van olyan környezete, amelyben rajta kívül nincs $A$-beli elem).
  - $A = \{0\}$ esetén $\sup A = 0 \in A$, de $A$-ban egyetlen szigorúan monoton növekvő sorozat sem létezik (hiszen csak a $0$ eleme van).
  - $A = [0, 1] \cup \{2\}$ esetén $\sup A = 2 \in A$: bármely $a_n \in A$ sorozat, amely $2$-höz tart, egy indextől kezdve az $(1{,}5,\ 2{,}5)$ környezetben kell legyen, ahol az $A$ egyetlen eleme a $2$, így a sorozat egy indextől állandóan $2$ — tehát nem lehet *szigorúan* növekvő!
- *Mikor igaz mégis $\alpha \in A$ esetén?* Akkor, ha $\alpha$ **balról torlódási pontja** $A$-nak (pl. $A = [0, 1]$, ahol $a_n = 1 - \frac{1}{n} \in [0, 1]$ szigorúan nő és $1$-hez tart).

::: elmelet
**Elméleti háttér — a szuprémum sorozatos jellemzése és a „két feltétel maximuma” technika.**

**1. Tétel (A szuprémum sorozatos jellemzése):**
*Legyen $\emptyset \neq A \subseteq \mathbb{R}$ felülről korlátos. Ekkor $\alpha = \sup A$ pontosan akkor áll fenn, ha $\alpha$ felső korlátja $A$-nak, és létezik olyan $(a_n)$ sorozat $A$-ban, amelyre $a_n \to \alpha$ (nem feltétlenül szigorúan monoton).*
*(Bizonyítás: Ha nem követeljük meg a szigorú monotonitást, elég minden $n$-re $\alpha - \frac{1}{n} < a_n \le \alpha$-t választani — így $\alpha \in A$ esetén is igaz az állítás, pl. konstans $\alpha$-val!)*

**2. Miért kellett az $c_n = \max\{a_n, \alpha - \frac{1}{n}\}$?**
Ha csak $\alpha - \frac{1}{n} < a_n$ szerint választottunk volna, a tagok „visszafelé” is ugrálhattak volna ($a_{n+1} < a_n$); ha csak $a_n < a_{n+1}$-et kértük volna, a sorozat megragadhatott volna egy $\alpha$-nál kisebb korlátnál (pl. $\frac{\alpha}{2}$ felé tartva). A kettő maximuma feletti választás **egyszerre** kényszeríti ki a szigorú növekedést és az $\alpha$-hoz való tartást.
:::

---

## 49. feladat

a) $\sqrt[n]{2^n + 3^n + 1000n^3} \to ?$ b) $\dfrac{1}{n^2} + \dfrac{2}{n^2} + \dots + \dfrac{n}{n^2} \to ?$ c) $\sqrt[n]{1 + \frac{1}{2} + \dots + \frac{1}{n}} \to ?$

**Megoldás.**

### (a) $\lim_{n \to \infty} \sqrt[n]{2^n + 3^n + 1000n^3} = 3$

Alkalmazzuk a **rendőrelvet** a legnagyobb növekedésű (domináns) $3^n$ tag kiemelésével!
- *Alsó becslés:* Mivel $2^n > 0$ és $1000n^3 > 0$, a gyök alatti összeg szigorúan nagyobb $3^n$-nél:
  $$\sqrt[n]{2^n + 3^n + 1000n^3} > \sqrt[n]{3^n} = 3.$$
- *Felső becslés:* Mivel $2^n < 3^n$, ezért $2^n + 3^n + 1000n^3 < 2 \cdot 3^n + 1000n^3$. Sőt, $n \ge 1$-re $3^n \ge 1$ (vagy emeljük ki közvetlenül a $3^n$-t: $1000n^3 \le 1000n^3 \cdot 3^n$), így:
  $$2^n + 3^n + 1000n^3 < 3^n(2 + 1000n^3) \le 3^n \cdot 1002 n^3.$$
  *(Vagy megjegyezve, hogy elég nagy $n$-re $1000n^3 < 3^n$, tehát $2^n + 3^n + 1000n^3 < 3 \cdot 3^n$ — de a $3^n \cdot 1002 n^3$ becslés minden $n \ge 1$-re érvényes, és nem igényel küszöböt!)*
  $n$-edik gyököt vonva:
  $$\sqrt[n]{2^n + 3^n + 1000n^3} < \sqrt[n]{3^n \cdot 1002 n^3} = 3 \cdot \sqrt[n]{1002} \cdot \left(\sqrt[n]{n}\right)^3.$$
  Mivel a nevezetes határértékek szerint $\sqrt[n]{1002} \to 1$ és $\sqrt[n]{n} \to 1$, a felső korlát határértéke $3 \cdot 1 \cdot 1^3 = 3$.

A rendőrelv alapján a sorozat határértéke **$3$**.

### (b) $\lim_{n \to \infty} \left(\frac{1}{n^2} + \frac{2}{n^2} + \dots + \frac{n}{n^2}\right) = \frac{1}{2}$

*(Vigyázat: itt a tagok száma $n$ — tehát végtelenbe nő —, így a tagonkénti $0$ határértékből NEM következik $0$! Előbb zárt alakra kell hozni a változó hosszúságú összeget!)*
Hozzuk közös nevezőre és alkalmazzuk az $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ összegképletet:
$$\frac{1}{n^2} + \frac{2}{n^2} + \dots + \frac{n}{n^2} = \frac{1 + 2 + \dots + n}{n^2} = \frac{n(n + 1)}{2n^2} = \frac{n^2 + n}{2n^2} = \frac{1}{2} + \frac{1}{2n}.$$
Mivel $\frac{1}{2n} \to 0$, a határérték **$\frac{1}{2}$**.

### (c) $\lim_{n \to \infty} \sqrt[n]{1 + \frac{1}{2} + \dots + \frac{1}{n}} = 1$

Jelölje $H_n = 1 + \frac{1}{2} + \dots + \frac{1}{n}$ az $n$-edik harmonikus számot.
- *Alsó becslés:* Mivel minden összeadandó pozitív, az első tag $1$-et megtartva $H_n \ge 1$.
- *Felső becslés:* Minden $k \in \{1, 2, \dots, n\}$-re $\frac{1}{k} \le 1$, így az $n$ darab tag összege legfeljebb $n$:
  $$1 \le 1 + \frac{1}{2} + \dots + \frac{1}{n} \le \underbrace{1 + 1 + \dots + 1}_{n \text{ db}} = n.$$
Vonjunk $n$-edik gyököt (a $t \mapsto \sqrt[n]{t}$ függvény szigorúan monoton nő $(0, +\infty)$-en):
$$1 = \sqrt[n]{1} \le \sqrt[n]{1 + \frac{1}{2} + \dots + \frac{1}{n}} \le \sqrt[n]{n}.$$
Mivel $\lim_{n \to \infty} \sqrt[n]{n} = 1$, a rendőrelv szerint a határérték **$1$**. $\blacksquare$

::: elmelet
**Elméleti háttér — az „összeadás műveleti tétele” korlátja és a domináns tag $n$-edik gyöke.**

**1. Miért nem lehet (b)-ben tagonként határértéket venni?**
A $\lim(a_n + b_n) = \lim a_n + \lim b_n$ műveleti tétel **rögzített, véges számú** tag összegére vonatkozik! Ha a tagok száma is nő $n$-nel, a „végtelen sok kicsi” összege nem biztos, hogy kicsi: itt $n$ darab $\approx \frac{1}{n}$ nagyságú tag összege $\frac{1}{2}$ lett! (Hasonlóan (c)-ben $H_n = \sum_{k=1}^n \frac{1}{k} \to +\infty$, pedig minden egyes tagja $0$-hoz tart.) Ezért változó hosszúságú összegeknél mindig vagy zárt képletre hozzuk az összeget, vagy alulról-felülről becsüljük, és rendőrelvet alkalmazunk.

**2. Általános domináns-tag tétel $n$-edik gyökökre:**
Ha $0 < a_1 \le a_2 \le \dots \le a_k$ és $P_i(n)$ pozitív együtthatós polinomok, akkor:
$$\lim_{n \to \infty} \sqrt[n]{P_1(n)a_1^n + \dots + P_k(n)a_k^n} = a_k.$$
Mert $a_k^n \le \text{összeg} \le k \cdot P_{\max}(n) \cdot a_k^n$, és $\sqrt[n]{P_{\max}(n)} \to 1$, $\sqrt[n]{k} \to 1$.
:::

---

## 50. feladat

Példák konstruálásával mutassuk meg, hogy ha $a_n \to 0$ és $b_n \to +\infty$, akkor $a_n b_n$ kritikus.

**Megoldás.**

Azt, hogy a $0 \cdot (+\infty)$ alak **kritikus (határozatlan)**, úgy igazoljuk, hogy olyan $(a_n), (b_n)$ sorozatpárokat adunk meg, amelyek mindegyikére $a_n \to 0$ és $b_n \to +\infty$, mégis az $a_n b_n$ szorzat viselkedése minden lehetséges kimenetelt produkál: konvergálhat tetszőleges $c \in \mathbb{R}$ számhoz (köztük $0$-hoz), tarthat $+\infty$-be vagy $-\infty$-be, és oszcillálva divergálhat is!

| Eset | $a_n$ ($a_n \to 0$) | $b_n$ ($b_n \to +\infty$) | Szorzat: $a_n b_n$ | $\lim_{n \to \infty} (a_n b_n)$ |
|:---|:---:|:---:|:---:|:---:|
| **1. Tetszőleges valós $c \in \mathbb{R}$** | $\dfrac{c}{n}$ | $n$ | $c$ | **$c$** |
| **2. Nulla ($0$)** | $\dfrac{1}{n^2}$ | $n$ | $\dfrac{1}{n}$ | **$0$** |
| **3. Pozitív végtelen ($+\infty$)** | $\dfrac{1}{n}$ | $n^2$ | $n$ | **$+\infty$** |
| **4. Negatív végtelen ($-\infty$)** | $-\dfrac{1}{n}$ | $n^2$ | $-n$ | **$-\infty$** |
| **5. Korlátos oszcilláló (divergens)** | $\dfrac{(-1)^n}{n}$ | $n$ | $(-1)^n$ | **nem létezik** |
| **6. Nem korlátos oszcilláló** | $\dfrac{(-1)^n}{n}$ | $n^2$ | $(-1)^n n$ | **nem létezik** |

Mivel ugyanazon $a_n \to 0$, $b_n \to +\infty$ feltételek mellett az $a_n b_n$ szorzat határértéke bármi lehet, a tényezők határértékei önmagukban **nem** határozzák meg a szorzat határértékét — tehát a $0 \cdot \infty$ típus valóban kritikus. $\blacksquare$

::: elmelet
**Elméleti háttér — az összes kritikus (határozatlan) alak és feloldásuk.**

**1. Miért válik kritikussá a $0 \cdot \infty$?**
Mert „két ellentétes erő versenyez”: az egyik tényező $0$-hoz húzza a szorzatot, a másik $\infty$-be növeli. A végeredményt kizárólag a **gyorsaságuk aránya** dönti el ($n^2$ gyorsabb, mint $\frac{1}{n}$ $\implies \infty$; $n$ lassabb, mint $\frac{1}{n^2}$ $\implies 0$; azonos rendűek $\implies c$).

**2. A határozatlan alakok teljes listája:**
- **Műveletiek:** $\infty - \infty$, $0 \cdot (\pm\infty)$, $\dfrac{0}{0}$, $\dfrac{\pm\infty}{\pm\infty}$ (és előjelváltogatós $\dfrac{c}{0}$, ahol $c \neq 0$).
- **Hatványosak:** $1^\infty$, $0^0$, $\infty^0$ (logaritmusukkal $b_n \ln a_n$, ezek mind visszavezethetők a $0 \cdot \infty$ alakú kritikus szorzatra!).

*(Ellenpéldaként: a $\infty + \infty$ vagy $c \cdot \infty$ ($c > 0$) vagy $0^{+\infty}$ ($= 0$) alakok **nem** kritikusak, ott a végeredmény mindig egyértelmű!)*
:::

---

## 51. feladat

Mutassuk meg, hogy ha $a_n \to 0$ és $a_n \neq 0$, akkor $\frac{1}{|a_n|} \to \infty$.

**Megoldás.**

A $+\infty$ határérték definíciója szerint azt kell megmutatnunk, hogy minden $K \in \mathbb{R}$ valós számhoz létezik olyan $N \in \mathbb{N}$ küszöbindex, amelyre minden $n \ge N$ esetén $\frac{1}{|a_n|} > K$.

1. Ha $K \le 0$: Mivel $a_n \neq 0$, minden $n \in \mathbb{N}$-re $|a_n| > 0$, így $\frac{1}{|a_n|} > 0 \ge K$ már $N = 1$-től teljesül.
2. Ha $K > 0$: Definiáljuk az $\varepsilon = \frac{1}{K} > 0$ pozitív számot!
   Mivel $\lim_{n \to \infty} a_n = 0$, az $a_n \to 0$ definíciója szerint ehhez az $\varepsilon = \frac{1}{K} > 0$-hoz létezik olyan $N \in \mathbb{N}$, hogy minden $n \ge N$-re:
   $$|a_n - 0| = |a_n| < \frac{1}{K}.$$
   Mivel a feltétel szerint $a_n \neq 0$, azért $|a_n| > 0$ minden $n$-re, tehát:
   $$0 < |a_n| < \frac{1}{K}.$$
   Mindkét oldal pozitív, ezért reciprokot véve az egyenlőtlenség iránya megfordul:
   $$\frac{1}{|a_n|} > K \qquad (\forall n \ge N).$$

Ezzel beláttuk, hogy $\lim_{n \to \infty} \frac{1}{|a_n|} = +\infty$. $\blacksquare$

::: elmelet
**Elméleti háttér — miért nélkülözhetetlen az abszolút érték és az $a_n \neq 0$ feltétel?**

**1. Miért kell az $|a_n|$ (abszolút érték)?**
Ha az $a_n \to 0$ sorozat előjele váltakozik (pl. $a_n = \frac{(-1)^n}{n} \neq 0$), akkor $\frac{1}{a_n} = (-1)^n \cdot n$ **nem** tart $+\infty$-be (és $-\infty$-be sem), mert felváltva nagy pozitív és nagy negatív értékeket vesz fel!
- Ha $a_n \to 0$ és egy indextől $a_n > 0$ (jele: $a_n \to 0^+$), akkor $\frac{1}{a_n} \to +\infty$.
- Ha $a_n \to 0$ és egy indextől $a_n < 0$ (jele: $a_n \to 0^-$), akkor $\frac{1}{a_n} \to -\infty$.

**2. Miért kell az $a_n \neq 0$ feltétel?**
Különben $\frac{1}{|a_n|}$ értelmetlen lenne azon indexeken, ahol $a_n = 0$. (Valójában elég, ha csak *egy indextől kezdve* $a_n \neq 0$!)

**3. A megfordítás:**
Igaz-e fordítva is? Igen: ha $|b_n| \to +\infty$, akkor $\frac{1}{b_n} \to 0$ (mert $|b_n| > \frac{1}{\varepsilon} \implies |\frac{1}{b_n} - 0| < \varepsilon$, itt még az előjel sem zavar!).
:::

---

## 52. feladat

Van-e olyan sorozat, amelyik korlátos, de se minimuma, se maximuma nincs?

**Megoldás.**

**Igen, van ilyen sorozat.**

### Példa és részletes ellenőrzés

Tekintsük a következő sorozatot ($n \in \mathbb{N} = \{1, 2, 3, \dots\}$):
$$a_n = (-1)^n \left(1 - \frac{1}{n}\right).$$
Az első néhány tagja:
$$a_1 = 0,\quad a_2 = \frac{1}{2},\quad a_3 = -\frac{2}{3},\quad a_4 = \frac{3}{4},\quad a_5 = -\frac{4}{5},\quad a_6 = \frac{5}{6},\quad \dots$$

1. **Korlátosság:** Minden $n \ge 1$-re $0 \le 1 - \frac{1}{n} < 1$, ezért
   $$|a_n| = 1 - \frac{1}{n} < 1 \implies -1 < a_n < 1 \qquad (\forall n \in \mathbb{N}).$$
   Tehát $(a_n)$ alulról ($-1$-gyel) és felülről ($1$-gyel) is korlátos.

2. **Nincs legnagyobb tagja (maximuma):**
   - A páratlan indexű tagok ($n = 2k - 1 \ge 1$): $a_{2k-1} = -\left(1 - \frac{1}{2k-1}\right) \le 0$.
   - A páros indexű tagok ($n = 2k \ge 2$): $a_{2k} = 1 - \frac{1}{2k} > 0$, és **szigorúan monoton nőnek**:
     $$a_{2k} = 1 - \frac{1}{2k} < 1 - \frac{1}{2k + 2} = a_{2k+2}.$$
   - Ezért bármely $n \in \mathbb{N}$ tagot veszünk is, ha $n$ páratlan, akkor $a_2 = \frac{1}{2} > 0 \ge a_n$; ha $n = 2k$ páros, akkor $a_{2k+2} > a_{2k}$. Tehát minden tagnál van nála szigorúan nagyobb tag a sorozatban — **maximum nincs** ($\sup\{a_n\} = 1$, de $1 \notin \{a_n\}$).

3. **Nincs legkisebb tagja (minimuma):**
   - A páros indexű tagok mind $\ge 0$ (mivel $1 - \frac{1}{2k} > 0$), míg $a_3 = -\frac{2}{3} < 0$.
   - A páratlan indexű tagok ($n = 2k - 1 \ge 1$): $a_{2k-1} = -1 + \frac{1}{2k-1}$ **szigorúan monoton csökkennek** ($a_{2k+1} < a_{2k-1}$).
   - Így minden tagnál létezik nála szigorúan kisebb tag — **minimum nincs** ($\inf\{a_n\} = -1$, de $-1 \notin \{a_n\}$). $\blacksquare$

*(Egy még egyszerűbb példa $0$ nélkül, $n \ge 2$-től vagy $n \ge 1$-től: $a_n = (-1)^n \frac{n}{n + 1}$, amely $-\frac{1}{2}, \frac{2}{3}, -\frac{3}{4}, \frac{4}{5}, \dots$ értékeket vesz fel!)*

::: elmelet
**Elméleti háttér — kapcsolat a 47. feladattal és a Bolzano–Weierstrass-tétellel.**

**1. Miért kellett a példának divergensnek lennie?**
A **47. feladatban** bebizonyítottuk, hogy minden *konvergens* sorozatnak van legkisebb *vagy* legnagyobb tagja! Ebből a kontrapozíció alapján azonnal következik, hogy ha egy sorozatnak sem minimuma, sem maximuma nincs, az **szükségszerűen divergens**!

**2. Miért lesz $\sup\{a_n\}$ és $\inf\{a_n\}$ sűrűsödési pont?**
Ha egy felülről korlátos sorozatnak nincs maximuma, akkor minden $\varepsilon > 0$-ra van $a_n > \sup\{a_n\} - \varepsilon$, sőt a maximumnál való hiány miatt nem lehet véges sok indexre korlátozva (különben az első $N$ tag maximuma volna a legnagyobb!) — így végtelen sok tag esik $(\sup - \varepsilon, \sup)$-ba, azaz $\sup\{a_n\}$ szükségképpen sűrűsödési pont ($\limsup a_n = \sup\{a_n\}$). Ugyanígy $\liminf a_n = \inf\{a_n\}$. Ha tehát nincs min és nincs max, a sorozatnak legalább két különböző sűrűsödési értéke van ($\liminf < \limsup$), tehát valóban divergens!
:::

---

## 53. feladat

Határozzuk meg az alábbi sorozatok határértékét.

a) $a_n = \dfrac{3n + 16}{4n - 25}$, b) $b_n = n \cdot \left(\sqrt{1 + \dfrac{1}{n}} - 1\right)$, c) $c_n = \dfrac{1}{n} \cdot \dfrac{n^2 + 1}{n^3 + 1}$, d) $d_n = \dfrac{5 - 2n^2}{4 + n}$,

e) $e_n = \dfrac{\sin(n) + n}{n}$, f) $f_n = \dfrac{2n^3 + 3\sqrt{n}}{1 - n^3}$, g) $g_n = \sqrt[n]{n + 5^n}$, h) $h_n = \dfrac{2^n + n!}{n^n - n^{1000}}$,

i) $i_n = \sqrt[n]{n^n - 5^n}$, j) $j_n = \dfrac{\sin(n)}{n}$, k) $k_n = \dfrac{5n^2 + (-1)^n}{8n}$, l) $l_n = \dfrac{6n + 2n^2 \cdot (-1)^n}{n^2}$.

**Megoldás.**

### (a) $a_n = \frac{3n + 16}{4n - 25} \longrightarrow \mathbf{\frac{3}{4}}$
*(Értelmezett minden $n \in \mathbb{N}$-re, hiszen $4n - 25 \neq 0$ egészekre.)* Osszuk a számlálót és a nevezőt $n$-nel:
$$a_n = \frac{3 + \frac{16}{n}}{4 - \frac{25}{n}} \longrightarrow \frac{3 + 0}{4 - 0} = \mathbf{\frac{3}{4}}.$$

### (b) $b_n = n\left(\sqrt{1 + \frac{1}{n}} - 1\right) \longrightarrow \mathbf{\frac{1}{2}}$
*(Kritikus $\infty \cdot 0$ alak.)* Gyöktelenítsük a konjugálttal:
$$b_n = n \cdot \frac{\left(\sqrt{1 + \frac{1}{n}} - 1\right)\left(\sqrt{1 + \frac{1}{n}} + 1\right)}{\sqrt{1 + \frac{1}{n}} + 1} = \frac{n \cdot \frac{1}{n}}{\sqrt{1 + \frac{1}{n}} + 1} = \frac{1}{\sqrt{1 + \frac{1}{n}} + 1} \longrightarrow \frac{1}{\sqrt{1 + 0} + 1} = \mathbf{\frac{1}{2}}.$$

### (c) $c_n = \frac{1}{n} \cdot \frac{n^2 + 1}{n^3 + 1} \longrightarrow \mathbf{0}$
Szorozzuk össze a törteket, és osszuk el a számlálót és a nevezőt a nevező legnagyobb hatványával, $n^4$-nel:
$$c_n = \frac{n^2 + 1}{n^4 + n} = \frac{\frac{1}{n^2} + \frac{1}{n^4}}{1 + \frac{1}{n^3}} \longrightarrow \frac{0 + 0}{1 + 0} = \mathbf{0}.$$
*(Vagy tényezőnként: $\frac{1}{n} \to 0$ és $\frac{n^2+1}{n^3+1} = \frac{1/n + 1/n^3}{1 + 1/n^3} \to 0$, szorzatuk $0 \cdot 0 = 0$.)*

### (d) $d_n = \frac{5 - 2n^2}{4 + n} \longrightarrow \mathbf{-\infty}$
Emeljük ki a legmagasabb hatványokat (vagy osszunk $n$-nel):
$$d_n = \frac{n^2\left(\frac{5}{n^2} - 2\right)}{n\left(\frac{4}{n} + 1\right)} = n \cdot \frac{\frac{5}{n^2} - 2}{\frac{4}{n} + 1}.$$
Itt $n \to +\infty$, míg a tört $\frac{0 - 2}{0 + 1} = -2 < 0$-hoz tart, tehát a szorzat $(+\infty) \cdot (-2) = \mathbf{-\infty}$-be tart!
*(Közvetlen becsléssel $n \ge 4$-re: $5 - 2n^2 \le 4 - 2n^2$ helyett $5 \le n^2 \implies 5 - 2n^2 \le -n^2$, és $0 < 4 + n \le 2n \implies d_n \le -\frac{n^2}{2n} = -\frac{n}{2} \to -\infty$.)*

### (e) $e_n = \frac{\sin(n) + n}{n} \longrightarrow \mathbf{1}$
Bontsuk két tagra:
$$e_n = \frac{\sin n}{n} + 1.$$
Mivel $|\sin n| \le 1$, ezért $-\frac{1}{n} \le \frac{\sin n}{n} \le \frac{1}{n}$, ahonnan a rendőrelv szerint $\frac{\sin n}{n} \to 0$, tehát $e_n \to 0 + 1 = \mathbf{1}$.

### (f) $f_n = \frac{2n^3 + 3\sqrt{n}}{1 - n^3} \longrightarrow \mathbf{-2}$
*(Értelmezett $n \ge 2$-re, mert $n = 1$-re $1 - n^3 = 0$.)* Osszuk el a számlálót és a nevezőt $n^3$-nal:
$$f_n = \frac{2 + \frac{3\sqrt{n}}{n^3}}{\frac{1}{n^3} - 1} = \frac{2 + 3n^{-5/2}}{n^{-3} - 1} \longrightarrow \frac{2 + 0}{0 - 1} = \mathbf{-2}.$$

### (g) $g_n = \sqrt[n]{n + 5^n} \longrightarrow \mathbf{5}$
Becslés a domináns $5^n$ taggal ($n < 5^n$ minden $n \ge 1$-re):
$$5 = \sqrt[n]{5^n} < \sqrt[n]{n + 5^n} < \sqrt[n]{5^n + 5^n} = \sqrt[n]{2 \cdot 5^n} = 5\sqrt[n]{2}.$$
Mivel $\sqrt[n]{2} \to 1$, azért $5\sqrt[n]{2} \to 5$, és a rendőrelv szerint $g_n \to \mathbf{5}$.

### (h) $h_n = \frac{2^n + n!}{n^n - n^{1000}} \longrightarrow \mathbf{0}$
*(Értelmezett $n \ge 2$-re.)* Becsüljük meg $h_n$-et elég nagy $n$-ekre ($n \ge 1001$):
- *Nevező alulról:* Ha $n \ge 1001$, akkor $n^{n - 1000} \ge 1001^1 \ge 2$, így $n^{1000} \le \frac{n^n}{2}$, ezért:
  $$n^n - n^{1000} \ge n^n - \frac{n^n}{2} = \frac{n^n}{2} > 0.$$
- *Számláló felülről:* Teljes indukcióval minden $n \ge 4$-re $2^n \le n!$ ($4 \to 16 \le 24$, és $2^{n+1} = 2\cdot 2^n \le (n+1)n! = (n+1)!$). Tehát $n \ge 4$-re $2^n + n! \le 2 \cdot n!$.
A két becslést egyesítve minden $n \ge 1001$-re:
$$0 < h_n \le \frac{2 \cdot n!}{n^n / 2} = 4 \cdot \frac{n!}{n^n} = 4 \cdot \underbrace{\frac{1}{n}}_{\le \frac{1}{n}} \cdot \underbrace{\frac{2}{n} \cdot \frac{3}{n} \cdots \frac{n}{n}}_{\text{mind } \le 1} \le \frac{4}{n}.$$
Mivel $\frac{4}{n} \to 0$, a rendőrelv szerint $h_n \to \mathbf{0}$.

### (i) $i_n = \sqrt[n]{n^n - 5^n} \longrightarrow \mathbf{+\infty}$
*(Értelmezett minden $n \ge 5$-re; $n = 5$-re $i_5 = 0$.)* Emeljük ki a gyök alól a domináns $n^n$ tagot:
$$i_n = \sqrt[n]{n^n\left(1 - \left(\frac{5}{n}\right)^n\right)} = n \sqrt[n]{1 - \left(\frac{5}{n}\right)^n}.$$
Ha $n \ge 10$, akkor $\frac{5}{n} \le \frac{1}{2}$, tehát $\left(\frac{5}{n}\right)^n \le \left(\frac{1}{2}\right)^n \le \frac{1}{2}$, így $1 - \left(\frac{5}{n}\right)^n \ge \frac{1}{2}$. Ezért minden $n \ge 10$-re:
$$i_n \ge n \sqrt[n]{\frac{1}{2}} \ge n \cdot \frac{1}{2} = \frac{n}{2} \longrightarrow +\infty$$
*(mert $0 < \frac{1}{2} \le 1 \implies \sqrt[n]{1/2} \ge \frac{1}{2}$, sőt $\sqrt[n]{1/2} \to 1$)*, így $i_n \to \mathbf{+\infty}$.

### (j) $j_n = \frac{\sin(n)}{n} \longrightarrow \mathbf{0}$
Mivel $-1 \le \sin n \le 1$, ezért $-\frac{1}{n} \le \frac{\sin n}{n} \le \frac{1}{n}$ minden $n \ge 1$-re. Mivel $-\frac{1}{n} \to 0$ és $\frac{1}{n} \to 0$, a rendőrelv szerint $j_n \to \mathbf{0}$ *(vagy: korlátos $\times$ nullsorozat)*.

### (k) $k_n = \frac{5n^2 + (-1)^n}{8n} \longrightarrow \mathbf{+\infty}$
Osszunk $n$-nel (vagy becsüljük alulról a $(-1)^n \ge -1$ felhasználásával):
$$k_n = \frac{5n + \frac{(-1)^n}{n}}{8} \ge \frac{5n - 1}{8} \ge \frac{4n}{8} = \frac{n}{2} \longrightarrow \mathbf{+\infty}.$$

### (l) $l_n = \frac{6n + 2n^2 \cdot (-1)^n}{n^2}$ — **divergens (nincs határértéke)**
Egyszerűsítsünk $n^2$-tel:
$$l_n = \frac{6}{n} + 2(-1)^n.$$
Vizsgáljuk külön a páros és a páratlan indexű részsorozatokat:
- *Páros indexek ($n = 2k$):* $l_{2k} = \frac{6}{2k} + 2 \cdot 1 \longrightarrow 0 + 2 = 2$.
- *Páratlan indexek ($n = 2k - 1$):* $l_{2k-1} = \frac{6}{2k - 1} + 2 \cdot (-1) \longrightarrow 0 - 2 = -2$.

Mivel két részsorozat két különböző határértékhez tart ($2 \neq -2$), a sorozat **divergens** (sem véges, sem végtelen határértéke nincs). $\blacksquare$

::: elmelet
**Elméleti háttér — az „összekapcsolódó” részsorozatok elve és a racionális törtek szabálya.**

**1. Racionális törtek határértéke (fokszámszabály):**
Ha $P(n) = a_k n^k + \dots$ és $Q(n) = b_m n^m + \dots$ ($a_k, b_m \neq 0$), akkor
$$\lim_{n \to \infty} \frac{P(n)}{Q(n)} = \begin{cases} 0, & \text{ha } k < m, \\ \dfrac{a_k}{b_m}, & \text{ha } k = m, \\ +\infty \text{ vagy } -\infty \text{ (az } \frac{a_k}{b_m} \text{ előjele szerint)}, & \text{ha } k > m. \end{cases}$$

**2. Páros és páratlan részsorozatok használata:**
- Ha egy sorozatnak van két olyan részsorozata, amelyek különböző helyekre konvergálnak (mint (l)-ben $2$ és $-2$), akkor a sorozat **divergens** (hiszen konvergens sorozat minden részsorozata ugyanahhoz a határértékhez tart).
- *Megfordítva:* Ha a páros indexű $(a_{2k})$ és a páratlan indexű $(a_{2k-1})$ részsorozatok **ugyanahhoz** az $A$ határértékhez tartanak, akkor maga az $(a_n)$ sorozat is $A$-hoz tart (mert $N = \max\{2N_1, 2N_2 - 1\}$ megfelelő küszöb lesz).
:::

---

## 54. feladat

Bizonyítsuk be, hogy ha $|a_{n+1} - a_n| \le 2^{-n}$ minden $n$-re, akkor $(a_n)$ konvergens.

**Megoldás.**

A **Cauchy-konvergenciakritériumot** használjuk: ha megmutatjuk, hogy $(a_n)$ Cauchy-sorozat, akkor $\mathbb{R}$ teljessége miatt konvergens.

Legyenek $m > n \ge 1$ tetszőleges természetes számok. Írjuk fel az $a_m - a_n$ különbséget **teleszkopikus összegként**:
$$a_m - a_n = (a_m - a_{m-1}) + (a_{m-1} - a_{m-2}) + \dots + (a_{n+1} - a_n) = \sum_{k=n}^{m-1} (a_{k+1} - a_k).$$
Alkalmazzuk a háromszög-egyenlőtlenséget és a feladat feltételét ($|a_{k+1} - a_k| \le 2^{-k}$):
$$|a_m - a_n| \le \sum_{k=n}^{m-1} |a_{k+1} - a_k| \le \sum_{k=n}^{m-1} \frac{1}{2^k}.$$
Ez egy **véges mértani összeg**, amelynek első tagja $2^{-n}$, hányadosa $\frac{1}{2}$, tagjainak száma $m - n$:
$$\sum_{k=n}^{m-1} \left(\frac{1}{2}\right)^k = 2^{-n} \cdot \frac{1 - \left(\frac{1}{2}\right)^{m-n}}{1 - \frac{1}{2}} = 2^{1 - n}\left(1 - 2^{-(m - n)}\right) < 2^{1 - n}.$$
*(Vagy elemi úton: $2^{-n} + 2^{-(n+1)} + \dots + 2^{-(m-1)} = 2^{1-n} - 2^{1-m} < 2^{1-n}$!)*

Most legyen $\varepsilon > 0$ tetszőleges! Mivel $2^{1 - n} = \frac{2}{2^n} < \frac{2}{n}$ (minden $n \ge 1$-re $2^n > n$), az arkhimédészi tulajdonság szerint választható olyan $N \in \mathbb{N}$, amelyre $N > \frac{2}{\varepsilon}$, és ekkor $2^{1 - N} < \frac{2}{N} < \varepsilon$.
Így bármely $m > n \ge N$ (és $m = n$-re triviálisan $0 < \varepsilon$) esetén:
$$|a_m - a_n| < 2^{1 - n} \le 2^{1 - N} < \varepsilon.$$
Tehát $(a_n)$ **Cauchy-sorozat**, amiből a Cauchy-kritérium szerint következik, hogy **$(a_n)$ konvergens**. $\blacksquare$

::: elmelet
**Elméleti háttér — kontrakciós elv, Cauchy-kritérium és miért NEM elég $|a_{n+1} - a_n| \to 0$!**

**1. Összevetés a 40. feladattal:**
A 40. feladatban láttuk, hogy ha csak $a_{n+1} - a_n \to 0$ (pl. $\frac{1}{n}$ vagy $\frac{1}{2\sqrt{n}}$ nagyságrendben), a sorozat még lehet **divergens**! Itt viszont $|a_{n+1} - a_n| \le 2^{-n}$, amelynek összege korlátos — a lépések **összegezhetők** ($\sum_{k=1}^\infty |a_{k+1} - a_k| < +\infty$). Általánosan is igaz:
> Ha $\sum_{k=1}^\infty |a_{k+1} - a_k|$ konvergens (vagyis $|a_{k+1} - a_k| \le c_k$, ahol $\sum c_k < \infty$), akkor $(a_n)$ konvergens!

**2. Banach-féle fixponttétel (kontrakciós elv) az analízisben:**
Ha egy $a_{n+1} = f(a_n)$ rekurzív sorozatban $f$ **kontrakció**, vagyis létezik olyan $0 \le q < 1$ állandó, hogy $|f(x) - f(y)| \le q|x - y|$, akkor:
$$|a_{n+1} - a_n| = |f(a_n) - f(a_{n-1})| \le q|a_n - a_{n-1}| \le \dots \le q^{n-1}|a_2 - a_1|.$$
Ugyanaz a véges mértani összeges Cauchy-becslés ($|a_m - a_n| \le \frac{q^{n-1}}{1-q}|a_2 - a_1|$) azonnal garantálja a sorozat konvergenciáját — sőt azt is, hogy a hiba exponenciálisan csökken!
:::

---

## Röpzhra

**Definíciók:** megszámlálhatóan végtelen halmaz, megszámlálható halmaz, algebrai/transzcendens szám.

**Tételek:** határérték és alapműveletek, Bolzano–Weierstrass-tétel és a hozzá szükséges lemma, Cauchy-kritérium.
