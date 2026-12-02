# Analízis 1 – 10. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Évfolyamzh:** november 3-a kedd, 10:00–12:00, helyszín: Északi Tömb 0.83 Eötvös terem (keddi előadás helyszíne).

Alapfogalmak és tételek a feladatsorhoz:

- **Folytonosság tulajdonságai és folytonosságot őrző műveletek:** $|f|$, $\max(f, g)$, $\min(f, g)$ folytonossága; sűrű halmazon megegyező folytonos függvények azonossága.
- **Globális folytonossági tételek zárt intervallumon:** Bolzano–Darboux-tétel (közbülsőérték-tétel), Weierstrass-féle szélsőértéktétel, injektív folytonos függvény szigorú monotonitása, 1D Brouwer-fixponttétel.
- **Konvex függvények:** három húr lemma, konvex függvény viselkedése a végtelenben.
- **Darboux-tulajdonság:** viszonya a folytonossághoz ($\sin\frac{1}{x}$, kettedes számjegyek aszimptotikus átlaga).

## 99. feladat

Bizonyítsuk be, hogy ha $f$ folytonos egy pontban, akkor $|f|$ is folytonos ugyanitt. Fordítva, $|f|$ folytonosságából következik-e $f$ folytonossága?

**Megoldás.**

**1. $f$ folytonos $a$-ban $\implies$ $|f|$ folytonos $a$-ban:**
Legyen $a \in D(f)$, és használjuk a fordított háromszög-egyenlőtlenséget minden $x \in D(f)$-re:
$$\bigl|\,|f(x)| - |f(a)|\,\bigr| \le |f(x) - f(a)|.$$
Adott $\varepsilon > 0$-hoz $f$ folytonossága miatt létezik olyan $\delta > 0$, hogy minden $x \in D(f)$, $|x - a| < \delta$ esetén $|f(x) - f(a)| < \varepsilon$. Ekkor ugyanezen $x$-ekre:
$$\bigl|\,|f(x)| - |f(a)|\,\bigr| \le |f(x) - f(a)| < \varepsilon,$$
tehát $|f|$ is folytonos $a$-ban. $\blacksquare$

*(Másik nézőpont: $|f| = h \circ f$, ahol $h(u) = |u|$ mindenhol folytonos az $\mathbb{R}$-en, így a kompozíció folytonossági tétele szerint $|f|$ folytonos $a$-ban.)*

**2. A megfordítás NEM igaz:**
Legyen például az alábbi ugró függvény az $\mathbb{R}$-en:
$$f(x) = \begin{cases} 1, & \text{ha } x \ge 0, \\ -1, & \text{ha } x < 0. \end{cases}$$
Ekkor $|f(x)| = 1$ minden $x \in \mathbb{R}$-re (konstans függvény), tehát $|f|$ minden pontban folytonos. Ugyanakkor $f$ a $0$-ban **nem folytonos**, mert például $x_n = -\frac{1}{n} \to 0$ esetén $f(x_n) = -1 \not\to 1 = f(0)$.

*(Még erősebb ellenpélda: $f(x) = \begin{cases} 1, & x \in \mathbb{Q}, \\ -1, & x \notin \mathbb{Q} \end{cases}$ **egyetlen pontban sem folytonos**, mégis $|f| \equiv 1$ mindenütt folytonos!)*

*(Mikor igaz mégis a megfordítás?)* Ha $f(a) = 0$, akkor $\bigl|\,|f(x)| - |f(a)|\,\bigr| = |f(x) - f(a)|$, tehát $f$ pontosan akkor folytonos $a$-ban, ha $|f|$ folytonos $a$-ban. (Általánosabban akkor is igaz, ha $f$ egy környezetben nem vált előjelet, hiszen ott $f = |f|$ vagy $f = -|f|$.)

::: elmelet
**Elméleti háttér — a kompozíció folytonossága és az előjel-információ.**

*A kompozíció folytonossági tétele.* Ha $f$ folytonos $a$-ban és $h$ folytonos $b = f(a)$-ban, akkor $h \circ f$ is folytonos $a$-ban. *Bizonyítás:* $\varepsilon > 0$-hoz $h$ folytonossága ad $\eta > 0$-t, hogy $|u - f(a)| < \eta \implies |h(u) - h(f(a))| < \varepsilon$; majd $\eta$-hoz $f$ folytonossága ad $\delta > 0$-t, hogy $|x - a| < \delta \implies |f(x) - f(a)| < \eta$. Speciálisan ha $h$ **1-Lipschitz** ($|h(u) - h(v)| \le |u - v|$), mint az $u \mapsto |u|$, akkor $\eta = \varepsilon$ választható.

*Előjelváltás és hálóműveletek.* Tetszőleges $f$ függvény pozitív és negatív része: $f^+ = \max(f, 0) = \frac{|f| + f}{2}$ és $f^- = \max(-f, 0) = \frac{|f| - f}{2}$; ezek segítségével $f = f^+ - f^-$ és $|f| = f^+ + f^-$. A tétel szerint folytonos függvény pozitív és negatív része is folytonos.
:::

## 100. feladat

Bizonyítsuk be, hogy ha $f$ és $g$ folytonosak az $a$ pontban, akkor $\max(f, g)$ és $\min(f, g)$ is azok.

**Megoldás.**

Először igazoljunk két egyszerű azonosságot tetszőleges $u, v \in \mathbb{R}$ valós számokra:
$$\max(u, v) = \frac{u + v + |u - v|}{2}, \qquad \min(u, v) = \frac{u + v - |u - v|}{2}.$$
*Ellenőrzés esetekkel:*
- Ha $u \ge v$, akkor $|u - v| = u - v$, így $\frac{u + v + (u - v)}{2} = u = \max(u, v)$ és $\frac{u + v - (u - v)}{2} = v = \min(u, v)$.
- Ha $u < v$, akkor $|u - v| = v - u$, így $\frac{u + v + (v - u)}{2} = v = \max(u, v)$ és $\frac{u + v - (v - u)}{2} = u = \min(u, v)$.

Ezek alapján függvényekre ($D = D(f) \cap D(g)$-n, amely tartalmazza $a$-t):
$$\max(f, g) = \frac{f + g + |f - g|}{2}, \qquad \min(f, g) = \frac{f + g - |f - g|}{2}.$$
Mivel $f$ és $g$ folytonosak $a$-ban:
1. $f + g$ és $f - g$ folytonosak $a$-ban (a folytonos függvények műveleti tételei szerint);
2. a 99. feladat alapján $|f - g|$ is folytonos $a$-ban;
3. így folytonos függvények összege/különbsége és $\frac{1}{2}$-szerese révén $\max(f, g)$ és $\min(f, g)$ is folytonos $a$-ban. $\blacksquare$

::: elmelet
**Elméleti háttér — véges vs. végtelen burkoló és a Lipschitz-tulajdonság.**

*Véges sok függvény.* Teljes indukcióval azonnali, hogy tetszőleges véges $n$ számú, $a$-ban folytonos függvény maximuma és minimuma ($\max(f_1, \dots, f_n) = \max(\max(f_1, \dots, f_{n-1}), f_n)$) is folytonos $a$-ban.

*Végtelen sok függvényre NEM marad meg!* A szuprémum és az infimum elronthatja a folytonosságot: például $f_n(x) = \min(1, n|x|)$ minden $n$-re folytonos $\mathbb{R}$-en, de $\sup_{n \in \mathbb{N}} f_n(x) = \begin{cases} 0, & x = 0, \\ 1, & x \neq 0 \end{cases}$ szakad a $0$-ban (és hasonlóan $\inf_n \max(0, 1 - n|x|)$ a 112. feladatban).

*Közvetlen $\varepsilon$–$\delta$ bizonyítás.* Ha $|f(x) - f(a)| < \varepsilon$ és $|g(x) - g(a)| < \varepsilon$, akkor $f(a) - \varepsilon < f(x) < f(a) + \varepsilon$ és $g(a) - \varepsilon < g(x) < g(a) + \varepsilon$, amiből mindkét oldal maximumát/minimumát véve
$$\max(f(a), g(a)) - \varepsilon < \max(f(x), g(x)) < \max(f(a), g(a)) + \varepsilon,$$
és ugyanígy a minimumra is. Ez nem is használja az algebrai átírást!
:::

## 101. feladat

Bizonyítsuk be, hogy ha $f, g \in C[0, 1]$ és $\forall x \in \mathbb{Q} \cap [0, 1]$-re $f(x) = g(x)$, akkor $\forall x \in [0, 1]$-re $f(x) = g(x)$.

**Megoldás.**

Legyen $x \in [0, 1]$ tetszőleges valós szám. Mivel a racionális számok sűrűek $\mathbb{R}$-ben, létezik olyan $(r_n)_{n=1}^\infty$ sorozat, hogy $r_n \in \mathbb{Q} \cap [0, 1]$ minden $n \in \mathbb{N}$-re és $\lim_{n \to \infty} r_n = x$.

*(Konkrét konstrukció egészrésszel:* legyen $r_n = \frac{[nx]}{n}$. Mivel $0 \le x \le 1$, ezért $0 \le nx \le n$, amiből $0 \le [nx] \le n$, vagyis $r_n \in \mathbb{Q} \cap [0, 1]$. Másrészt $nx - 1 < [nx] \le nx$, így $x - \frac{1}{n} < r_n \le x$, és a rendőrelv szerint $r_n \to x$.)*

Mivel $f$ és $g$ folytonosak az $x \in [0, 1]$ pontban, a **Heine-féle átviteli elv** folytonos függvényekre vonatkozó alakja szerint:
$$f(x) = \lim_{n \to \infty} f(r_n) \qquad \text{és} \qquad g(x) = \lim_{n \to \infty} g(r_n).$$
A feltétel szerint $r_n \in \mathbb{Q} \cap [0, 1]$ miatt $f(r_n) = g(r_n)$ minden $n \in \mathbb{N}$-re, így a két sorozat tagonként megegyezik, tehát határértékeik is egyenlők:
$$f(x) = \lim_{n \to \infty} f(r_n) = \lim_{n \to \infty} g(r_n) = g(x).$$
Mivel $x \in [0, 1]$ tetszőleges volt, $f(x) = g(x)$ minden $x \in [0, 1]$-re teljesül. $\blacksquare$

::: elmelet
**Elméleti háttér — sűrű halmazokon való meghatározottság és következményei.**

*Általános tétel.* Ha $f, g$ folytonosak egy $I \subseteq \mathbb{R}$ intervallumon, és megegyeznek egy olyan $S \subseteq I$ halmazon, amely **sűrű** $I$-ben (azaz $I$ minden pontjának minden környezetében van $S$-beli pont), akkor $f \equiv g$ az egész $I$-n. (Speciálisan $h = f - g$ zérushelyeinek halmaza zárt $I$-ben: ha egy sűrű halmazt tartalmaz, akkor egyenlő $I$-vel.)

*Miért alapvető ez az analízisben?*
1. **Exponenciális és hatványfüggvény kiterjesztése:** Az $a^x$ függvényt először csak racionális kitevőkre definiáljuk ($a^{p/q} = \sqrt[q]{a^p}$). Ezután legfeljebb **egyetlen** folytonos kiterjesztése létezik $\mathbb{R}$-re; továbbá az olyan azonosságok, mint $a^{x+y} = a^x a^y$, racionálisokról azonnal átöröklődnek minden valósra.
2. **Függvényegyenletek:** Ha $f \in C(\mathbb{R})$ kielégíti a Cauchy-féle $f(x + y) = f(x) + f(y)$ egyenletet, akkor racionálisokra $f(r) = f(1)r$ (teljes indukcióval és osztással), majd a sűrűség miatt minden $x \in \mathbb{R}$-re $f(x) = f(1)x$.
3. **Számosság:** A folytonos függvényt teljesen meghatározza a $\mathbb{Q}$-beli értékei (egy számsorozat), ezért legfeljebb $|\mathbb{R}^{\mathbb{N}}| = \mathfrak{c}$ folytonos függvény van (vö. 113*. feladat).
:::

## 102. feladat

Tegyük fel, hogy $f$ monoton növő $[a, b]$-ben és minden $f(a)$ és $f(b)$ közötti értéket felvesz. Mutassuk meg, hogy $f \in C[a, b]$.

**Megoldás.**

A $[a, b]$ intervallumon való folytonossághoz be kell látnunk, hogy $f$ minden $c \in [a, b)$ pontban **jobbról folytonos**, és minden $c \in (a, b]$ pontban **balról folytonos** (belső pontban a kettő együtt jelenti a folytonosságot).

**1. Jobbról folytonosság $c \in [a, b)$-ben:**
Legyen $\varepsilon > 0$ tetszőleges. Két eset lehetséges:
- *Ha $f(c) = f(b)$:* mivel $f$ monoton növő, minden $x \in [c, b]$-re $f(c) \le f(x) \le f(b) = f(c)$, így $f$ konstans $[c, b]$-n, tehát nyilván jobbról folytonos $c$-ben (bármely $\delta > 0$ jó).
- *Ha $f(c) < f(b)$:* válasszunk egy $y$ értéket szigorúan $f(c)$ fölött, mégis $\varepsilon$-on belül és legfeljebb $f(b)$-ig:
  $$y = \min\left\{f(c) + \frac{\varepsilon}{2},\ f(b)\right\}.$$
  Ekkor $f(a) \le f(c) < y \le f(b)$, így a feladat feltétele szerint létezik olyan $\xi \in [a, b]$, amelyre $f(\xi) = y$. Mivel $f(\xi) = y > f(c)$ és $f$ monoton növő, nem lehet $\xi \le c$ (különben $f(\xi) \le f(c)$ volna), tehát $\xi > c$, így $\delta = \xi - c > 0$ (és $c + \delta = \xi \le b$).
  Ekkor minden $x \in [a, b]$-re, amelyre $c \le x < c + \delta = \xi$, a monotonitás miatt:
  $$f(c) \le f(x) \le f(\xi) = y \le f(c) + \frac{\varepsilon}{2} < f(c) + \varepsilon,$$
  vagyis $|f(x) - f(c)| < \varepsilon$. Tehát $f$ jobbról folytonos $c$-ben.

**2. Balról folytonosság $c \in (a, b]$-ben:**
Hasonlóan, adott $\varepsilon > 0$-hoz:
- *Ha $f(c) = f(a)$:* a monotonitás miatt $f$ konstans $[a, c]$-n, így balról folytonos $c$-ben.
- *Ha $f(c) > f(a)$:* legyen $y = \max\left\{f(c) - \frac{\varepsilon}{2},\ f(a)\right\}$. Ekkor $f(a) \le y < f(c) \le f(b)$, tehát a feltétel szerint van $\xi \in [a, b]$ úgy, hogy $f(\xi) = y$. Mivel $f(\xi) < f(c)$, a monotonitás miatt $\xi < c$; legyen $\delta = c - \xi > 0$. Minden $x \in [a, b]$-re, amelyre $\xi = c - \delta < x \le c$, teljesül:
  $$f(c) - \varepsilon < f(c) - \frac{\varepsilon}{2} \le y = f(\xi) \le f(x) \le f(c),$$
  így $|f(x) - f(c)| < \varepsilon$. Tehát $f$ balról folytonos $c$-ben.

Mivel $f$ minden $c \in (a, b)$-ben balról és jobbról is folytonos, $a$-ban jobbról, $b$-ben balról folytonos, ezért $f \in C[a, b]$. $\blacksquare$

::: elmelet
**Elméleti háttér — monoton függvények ugrásai és a Darboux-tulajdonság ekvivalenciája.**

*Monoton függvények féloldali határértékei.* Ha $f$ monoton növő $[a, b]$-n, akkor minden $c \in (a, b)$-ben léteznek a véges féloldali határértékek:
$$f(c - 0) = \sup_{a \le x < c} f(x) \le f(c) \le \inf_{c < x \le b} f(x) = f(c + 0),$$
és a végpontokban $f(a) \le f(a + 0)$, illetve $f(b - 0) \le f(b)$. Ezért egy monoton függvénynek csak **elsőfajú (ugrási) szakadásai** lehetnek (ha valamelyik egyenlőtlenség szigorú).

*Miért ad itt Darboux-tulajdonság folytonosságot?* Egy szakadási helyen az ugrás miatt $f$ értékkészlete kihagy egy nyílt intervallumot (például ha $f(c) < f(c + 0)$, akkor az $(f(c), f(c + 0))$ nyílt intervallum egyetlen értékét sem veszi fel, hiszen $x \le c \implies f(x) \le f(c)$ és $x > c \implies f(x) \ge f(c + 0)$). Ha viszont $f$ minden $f(a)$ és $f(b)$ közötti értéket felvesz, nem maradhat ki ilyen intervallum, tehát sehol sem lehet ugrása!

*Összegzés monoton $f : [a, b] \to \mathbb{R}$ függvényekre:* az alábbi három állítás **ekvivalens**:
1. $f \in C[a, b]$ (folytonos);
2. $f$ Darboux-tulajdonságú;
3. $R(f) = [f(a), f(b)]$ (az értékkészlet a teljes intervallum).
(Ezzel szemben általános, nem monoton függvényre a Bolzano-tétel szerint $(1) \implies (2)$ igaz, de $(2) \;\not\Longrightarrow\; (1)$, ld. 110. feladat.)
:::

## 103. feladat

Van-e olyan $(5, +\infty)$-en folytonos függvény, melyre $\lim\limits_{x \to 5+0} f(x) = +\infty$, de $f$ az 5 egyetlen pontozott jobboldali környezetében sem monoton.

**Megoldás.**

**Van.** Legyen
$$f(x) = \frac{1}{x - 5}\left(2 + \sin\frac{1}{x - 5}\right), \qquad x \in (5, +\infty).$$

Ellenőrizzük mindhárom követelményt:
1. **Folytonos $(5, +\infty)$-en:** az $x \mapsto \frac{1}{x - 5}$ függvény folytonos $(5, +\infty)$-en (a nevező pozitív), a $\sin$ mindenütt folytonos, így a kompozíció, az összeg és a szorzat is folytonos $(5, +\infty)$-en.
2. **$\lim\limits_{x \to 5 + 0} f(x) = +\infty$:** mivel minden valós számra $\sin t \ge -1$, így $2 + \sin\frac{1}{x - 5} \ge 1$. Mivel $x > 5$-re $\frac{1}{x - 5} > 0$, kapjuk:
   $$f(x) \ge \frac{1}{x - 5} \xrightarrow{x \to 5 + 0} +\infty.$$
   A határértékre vonatkozó egyenlőtlenségi (kisebbségi) elv szerint $\lim_{x \to 5 + 0} f(x) = +\infty$.
3. **Az $5$ egyetlen $(5, 5 + \delta)$ ($\delta > 0$) jobb oldali környezetében sem monoton:**
   Legyen $t = \frac{1}{x - 5}$, így $x = 5 + \frac{1}{t}$ ($t > 0$); a $t \mapsto 5 + \frac{1}{t}$ leképezés szigorúan csökkenő bijekció $(0, +\infty) \to (5, +\infty)$. Ekkor $f(5 + \frac{1}{t}) = t(2 + \sin t)$.
   Tekintsük az alábbi sorozatokat $n \in \mathbb{N}$-re:
   $$t_n = \frac{\pi}{2} + 2n\pi \quad (\text{ahol } \sin t_n = 1), \qquad s_n = \frac{3\pi}{2} + 2n\pi \quad (\text{ahol } \sin s_n = -1).$$
   Minden $n \in \mathbb{N}$-re teljesül $t_n < s_n < t_{n+1}$, ezért a megfelelő $x$-pontokra $x_{n+1} < y_n < x_n$, ahol
   $$x_n = 5 + \frac{1}{t_n}, \qquad y_n = 5 + \frac{1}{s_n}, \qquad x_{n+1} = 5 + \frac{1}{t_{n+1}}.$$
   Számoljuk ki a függvényértékeket ebben a három pontban:
   $$f(x_{n+1}) = 3t_{n+1} = \frac{3\pi}{2} + 6(n + 1)\pi, \qquad f(y_n) = s_n = \frac{3\pi}{2} + 2n\pi, \qquad f(x_n) = 3t_n = \frac{3\pi}{2} + 6n\pi.$$
   Mivel $n \ge 1$ esetén $6n\pi > 2n\pi$, látjuk, hogy
   $$f(x_{n+1}) > f(y_n) \qquad \text{és} \qquad f(x_n) > f(y_n),$$
   vagyis a függvényértékek csökkennek, majd újra nőnek ($x_{n+1} < y_n < x_n$ mellett $f(x_{n+1}) > f(y_n) < f(x_n)$).
   Adott $\delta > 0$-hoz válasszunk $n \in \mathbb{N}$-et olyan nagynak, hogy $\frac{1}{t_n} < \delta$. Ekkor $5 < x_{n+1} < y_n < x_n < 5 + \delta$, tehát mindhárom pont benne van a $(5, 5 + \delta)$ félkörnyezetben, ahol emiatt $f$ nem lehet sem monoton növő, sem monoton csökkenő. $\blacksquare$

::: elmelet
**Elméleti háttér — határérték és helyi monotonitás függetlensége.**

*Aszimptotikus nagyságrend vs. lokális változás.* A $\lim_{x \to 5+0} f(x) = +\infty$ tulajdonság pusztán azt garantálja, hogy $f$ értékei „nagyok” (minden $P$-hez van félkörnyezet, ahol $f > P$). Ez semmit nem mond arról, hogyan *változik* (nő vagy fogy) $f$ a félkörnyezeten belül. A trükk egy $+\infty$-be tartó és pozitív tényező ($\frac{1}{x-5}$) megszorzása egy pozitív alsó korláttal rendelkező, de végtelen sokszor oszcilláló tényezővel ($2 + \sin\frac{1}{x-5} \in [1, 3]$).

*Nem-monotonitás igazolása.* Egy $I$ intervallumon $f$ pontosan akkor *nem* monoton, ha létezik három pont $u < v < w \in I$, hogy $f(v) < \min\{f(u), f(w)\}$ (völgy) vagy $f(v) > \max\{f(u), f(w)\}$ (csúcs).

*Hasonló meglepő példák a deriválhatóságnál is:* a $g(x) = x + 2x^2\sin\frac{1}{x}$ ($g(0) = 0$) függvény differenciálható $0$-ban és $g'(0) = 1 > 0$, mégsem monoton $0$ egyetlen környezetében sem (mert $g'(x) = 1 + 4x\sin\frac{1}{x} - 2\cos\frac{1}{x}$ a $0$ közelében felváltva pozitív és negatív értékeket vesz fel).
:::

## 104. feladat

a) Legyen $f$ konvex $\mathbb{R}$-en és tegyük fel, hogy $\lim\limits_{x \to -\infty} f(x) = \infty$. Lehetséges-e, hogy $\lim\limits_{x \to \infty} f(x) = -\infty$?

b\*) Legyen $f$ szigorúan konvex $\mathbb{R}$-en és tegyük fel, hogy $\lim\limits_{x \to -\infty} f(x) = \infty$. Lehetséges-e, hogy $\lim\limits_{x \to \infty} f(x) = -\infty$?

c) Legyen $f$ konvex $\mathbb{R}$-en és tegyük fel, hogy $\lim\limits_{x \to -\infty} f(x) = 0$. Lehetséges-e, hogy $\lim\limits_{x \to \infty} f(x) = -\infty$?

**Megoldás.**

**a) Igen, lehetséges.**
Legyen $f(x) = -x$. Mivel lineáris függvény, minden $x, y \in \mathbb{R}$ és $\lambda \in [0, 1]$ esetén $f(\lambda x + (1-\lambda)y) = \lambda f(x) + (1-\lambda)f(y)$, tehát egyenlőséggel teljesül a konvexitás definíciója (minden lineáris függvény konvex és konkáv is). Emellett $\lim_{x \to -\infty} (-x) = +\infty$ és $\lim_{x \to +\infty} (-x) = -\infty$.

**b\*) Igen, lehetséges.**
Legyen $f(x) = \sqrt{x^2 + 1} - 2x$ ($x \in \mathbb{R}$). Ellenőrizzük a szigorú konvexitást és a két határértéket!

1. *Szigorú konvexitás:* Mivel lineáris függvény ($-2x$) hozzáadása megőrzi a szigorú konvexitást — ugyanis $(h + \ell)(\lambda x + \mu y) = h(\lambda x + \mu y) + \lambda\ell(x) + \mu\ell(y)$ —, elég megmutatni, hogy $h(x) = \sqrt{x^2 + 1}$ szigorúan konvex $\mathbb{R}$-en.
   Legyen $x \neq y$ valósak, $\lambda \in (0, 1)$ és $\mu = 1 - \lambda \in (0, 1)$. Mindkét oldal pozitív ($h > 0$), ezért a $h(\lambda x + \mu y) < \lambda h(x) + \mu h(y)$ egyenlőtlenség ekvivalens a négyzetek közötti egyenlőtlenséggel. Használva, hogy $1 = (\lambda + \mu)^2 = \lambda^2 + 2\lambda\mu + \mu^2$:
   $$h(\lambda x + \mu y)^2 = (\lambda x + \mu y)^2 + 1 = \lambda^2(x^2 + 1) + \mu^2(y^2 + 1) + 2\lambda\mu(xy + 1),$$
   $$\bigl(\lambda h(x) + \mu h(y)\bigr)^2 = \lambda^2(x^2 + 1) + \mu^2(y^2 + 1) + 2\lambda\mu\sqrt{(x^2 + 1)(y^2 + 1)}.$$
   A kettő különbsége:
   $$\bigl(\lambda h(x) + \mu h(y)\bigr)^2 - h(\lambda x + \mu y)^2 = 2\lambda\mu\left(\sqrt{(x^2 + 1)(y^2 + 1)} - (xy + 1)\right).$$
   Mivel $x \neq y$, teljesül:
   $$(x^2 + 1)(y^2 + 1) - (xy + 1)^2 = (x^2 y^2 + x^2 + y^2 + 1) - (x^2 y^2 + 2xy + 1) = (x - y)^2 > 0,$$
   tehát $\sqrt{(x^2 + 1)(y^2 + 1)} > |xy + 1| \ge xy + 1$. Mivel $\lambda\mu > 0$, a négyzetek különbsége pozitív, így $h(\lambda x + \mu y) < \lambda h(x) + \mu h(y)$, azaz $h$ (és így $f$) szigorúan konvex $\mathbb{R}$-en. *(Ha a deriválás már ismert: $f''(x) = (x^2 + 1)^{-3/2} > 0$, vagy $f(x) = e^{-x} - x$ szintén megfelelő példa.)*

2. *Határértékek:*
   - $x \to -\infty$ ($x < 0$): mivel $\sqrt{x^2 + 1} > 0$, $f(x) > -2x \xrightarrow{x \to -\infty} +\infty$, így $\lim_{x \to -\infty} f(x) = +\infty$.
   - $x \to +\infty$ ($x > 0$): ekkor $x^2 + 1 < x^2 + 2x + 1 = (x + 1)^2$, amiből $\sqrt{x^2 + 1} < x + 1$, ezért
     $$f(x) < (x + 1) - 2x = 1 - x \xrightarrow{x \to +\infty} -\infty,$$
     tehát $\lim_{x \to +\infty} f(x) = -\infty$.

**c) Nem lehetséges.**
Megmutatjuk, hogy ha $f$ konvex $\mathbb{R}$-en és $\lim_{x \to -\infty} f(x) = 0$, akkor $f$ **monoton növő** (és $f \ge 0$), így nem tarthat $-\infty$-hez!

Használjuk a konvex függvények **három húr lemmáját** (bizonyítása lent az elméleti háttérben): tetszőleges $z < x < y$ pontokra a húrok meredeksége növekvő:
$$\frac{f(x) - f(z)}{x - z} \le \frac{f(y) - f(x)}{y - x}.$$
Tegyük fel indirekt, hogy $f$ nem monoton növő, vagyis van olyan $x < y$, hogy $f(x) > f(y)$. Jelölje $m = \frac{f(x) - f(y)}{y - x} > 0$ (azaz $\frac{f(y) - f(x)}{y - x} = -m$). Ekkor minden $z < x$-re a három húr lemma szerint:
$$\frac{f(x) - f(z)}{x - z} \le -m \implies f(x) - f(z) \le -m(x - z) \implies f(z) \ge f(x) + m(x - z).$$
Mivel $m > 0$, ahogy $z \to -\infty$, a jobb oldal $+\infty$-hez tart ($f(x) + m(x - z) \to +\infty$), így $\lim_{z \to -\infty} f(z) = +\infty$, ami ellentmond annak, hogy $\lim_{z \to -\infty} f(z) = 0$!

Tehát $f$ szükségképpen **monoton növő** az egész $\mathbb{R}$-en. Ekkor $z < x \implies f(z) \le f(x)$, és $z \to -\infty$-nél az egyenlőtlenségek megőrzéséből $0 \le f(x)$ minden $x \in \mathbb{R}$-re. Mivel $f(x) \ge 0$ (és monoton nő), $\lim_{x \to +\infty} f(x) = -\infty$ lehetetlen (sőt, $\lim_{x \to +\infty} f(x)$ létezik és $0 \le \lim_{x \to +\infty} f(x) \le +\infty$). $\blacksquare$

::: elmelet
**Elméleti háttér — a három húr lemma és a konvex függvény globális alakja.**

*A három húr lemma és bizonyítása.* Legyen $f$ konvex $I$-n, és $z < x < y \in I$. Ekkor $x$ felírható $z$ és $y$ konvex kombinációjaként: $x = \lambda z + (1 - \lambda)y$, ahol $\lambda = \frac{y - x}{y - z} \in (0, 1)$ és $1 - \lambda = \frac{x - z}{y - z}$. A konvexitási egyenlőtlenség szerint:
$$f(x) \le \frac{y - x}{y - z} f(z) + \frac{x - z}{y - z} f(y).$$
Mivel $(y - z)f(x) = (y - x)f(x) + (x - z)f(x)$, átrendezve:
$$(x - z)\bigl(f(y) - f(x)\bigr) \ge (y - x)\bigl(f(x) - f(z)\bigr) \iff \frac{f(x) - f(z)}{x - z} \le \frac{f(y) - f(x)}{y - x}.$$
Ugyanígy adódik, hogy $\frac{f(x) - f(z)}{x - z} \le \frac{f(y) - f(z)}{y - z} \le \frac{f(y) - f(x)}{y - x}$. $\blacksquare$

*A konvex függvények három lehetséges globális viselkedése $\mathbb{R}$-en.* Mivel a húrok meredeksége balról jobbra haladva monoton növekszik, egy $\mathbb{R}$-en konvex függvény:
1. vagy végig monoton nő (minden húr meredeksége $\ge 0$);
2. vagy végig monoton fogy (minden húr meredeksége $\le 0$; például a) és b) példái);
3. vagy létezik egy minimumhely (vagy minimumintervallum), amelytől balra fogy, jobbra nő.

Ha akár egyetlen negatív meredekségű húr van ($f(x) > f(y)$ valamely $x < y$-ra), attól balra minden húr meredeksége még kisebb (negatívabb), így a függvény $-\infty$ felé legalább lineárisan $+\infty$-hez szalad. Ezért ha $\lim_{x \to -\infty} f(x)$ véges (pl. $0$), akkor nem lehet sehol sem csökkenő szakasza, tehát monoton nő! (Megjegyzés: ha $\lim_{-\infty} f = 0$ és $f$ konvex, nem is feltétlenül konstans $0$: például $f(x) = e^x$ vagy $f(x) = \max(0, x)$.)
:::

## 105. feladat

Mutassuk meg, hogy az $x^7 - 3x^2 + 5 = 0$ egyenletnek van valós gyöke.

**Megoldás.**

Legyen $p(x) = x^7 - 3x^2 + 5$ ($x \in \mathbb{R}$). Mivel $p$ polinom, ezért folytonos az egész $\mathbb{R}$-en (így bármely $[a, b]$ korlátos zárt intervallumon is).

Keressünk két pontot, ahol $p$ ellentétes előjelű értékeket vesz fel!
- $x = 0$-ban $p(0) = 5 > 0$, sőt $x = -1$-ben is:
  $$p(-1) = (-1)^7 - 3(-1)^2 + 5 = -1 - 3 + 5 = 1 > 0.$$
- $x = -2$-ben a páratlan főtag dominál:
  $$p(-2) = (-2)^7 - 3(-2)^2 + 5 = -128 - 12 + 5 = -135 < 0.$$

Mivel $p \in C[-2, -1]$ és $p(-2) \cdot p(-1) = -135 < 0$ (vagy $p(-2) < 0 < p(-1)$), a **Bolzano-tétel** szerint létezik olyan $c \in (-2, -1)$, amelyre $p(c) = 0$. Tehát az egyenletnek van valós gyöke (mégpedig a $(-2, -1)$ intervallumban). $\blacksquare$

::: elmelet
**Elméleti háttér — páratlan fokú polinomok és a Bolzano-tétel korlátai.**

*Általános tétel páratlan fokú polinomokra.* Tetszőleges páratlan $n = 2k + 1$ fokszámú, valós együtthatós $p(x) = a_n x^n + \dots + a_0$ ($a_n \neq 0$) polinomnak van legalább egy valós gyöke. *Bizonyítás:* $a_n > 0$ esetén $\lim_{x \to +\infty} p(x) = +\infty$ és $\lim_{x \to -\infty} p(x) = -\infty$ (mert $p(x) = x^n(a_n + a_{n-1}/x + \dots + a_0/x^n)$), így van $a < b$, hogy $p(a) < 0 < p(b)$, amiből a Bolzano-tétel gyököt ad ($a_n < 0$-ra ugyanígy, ellentétes előjelekkel). Páros fokú polinomokra ez hamis ($x^2 + 1 > 0$).

*A feltételek szükségessége.*
- A folytonosság nem elhagyható: $f(x) = \frac{1}{x}$ ($x \neq 0$), $f(0) = 1$ a $[-1, 1]$-en $-1$-ben negatív, $1$-ben pozitív, mégsem $0$ sehol.
- A valós számok teljessége is kell: $x^2 - 2$ a $[1, 2] \cap \mathbb{Q}$-n ellentétes előjelű a végpontokon, még sincs racionális gyöke!

*(Megjegyzés a gyökök számára:* itt $p(x) = x^7 - 3x^2 + 5$-nek $p'(x) = 7x^6 - 6x = x(7x^5 - 6)$, amelyből látható — a differenciálszámítással később kényelmesen —, hogy a lokális minimumhelyén $x_0 = \sqrt[5]{6/7} \approx 0{,}97$, $p(x_0) > 5 - 3 \cdot 1 = 2 > 0$, így pontosan **egyetlen** valós gyöke van, $\approx -1{,}12$ körül.)*
:::

## 106. feladat

Tegyük föl, hogy $f \in C[a, b]$ és $x_1, \dots, x_n \in [a, b]$. Mutassuk meg, hogy $\exists\, c \in [a, b]$, hogy $f(c) = \dfrac{f(x_1) + \dots + f(x_n)}{n}$.

**Megoldás.**

Jelölje $A = \dfrac{f(x_1) + f(x_2) + \dots + f(x_n)}{n}$ a szóban forgó $n$ függvényérték számtani közepét.

Mivel véges sok valós számról ($f(x_1), \dots, f(x_n)$) van szó, létezik közöttük legkisebb és legnagyobb érték: válasszunk $i, j \in \{1, \dots, n\}$ indexeket úgy, hogy
$$m = f(x_i) = \min_{1 \le k \le n} f(x_k), \qquad M = f(x_j) = \max_{1 \le k \le n} f(x_k).$$
Ekkor minden $k \in \{1, \dots, n\}$-re $m \le f(x_k) \le M$. Összeadva ezt a $n$ darab egyenlőtlenséget és elosztva $n > 0$-val:
$$f(x_i) = m = \frac{n m}{n} \le \frac{f(x_1) + \dots + f(x_n)}{n} \le \frac{n M}{n} = M = f(x_j),$$
tehát $f(x_i) \le A \le f(x_j)$.

- Ha $A = f(x_i)$, akkor $c = x_i \in [a, b]$ jó (sőt ha $m = M$, akkor minden $c = x_k$ jó).
- Ha $f(x_i) < A < f(x_j)$, akkor $x_i \neq x_j$. Legyen $I$ az $x_i$ és $x_j$ közötti zárt intervallum (tehát $[x_i, x_j]$, ha $x_i < x_j$, illetve $[x_j, x_i]$, ha $x_j < x_i$). Mivel $x_i, x_j \in [a, b]$, azért $I \subseteq [a, b]$, így $f \in C(I)$. A **Bolzano-tétel (közbülsőérték-tétel)** szerint $f$ felveszi az $I$ végpontjaiban felvett $f(x_i)$ és $f(x_j)$ értékek közé eső $A$ értéket valamilyen belső $c \in I \subseteq [a, b]$ pontban. $\blacksquare$

::: elmelet
**Elméleti háttér — az értékkészlet intervallum-tulajdonsága és az átlagérték.**

*Súlyozott középértékre is igaz.* Bármely $p_1, \dots, p_n \ge 0$, $\sum_{k=1}^n p_k = 1$ súlyokra $\min f(x_k) \le \sum_{k=1}^n p_k f(x_k) \le \max f(x_k)$, tehát bármely konvex kombinációt felveszi a függvény a $[\min x_k, \max x_k] \subseteq [a, b]$ intervallumban. (Az integrálszámítás középértéktétele ugyanennek a folytonos határ esete: $\frac{1}{b-a}\int_a^b f(x)\,dx = f(c)$.)

*A Weierstrass–Bolzano kettős következmény.* Ha $f \in C[a, b]$, akkor a Weierstrass-tétel szerint létezik $m = \min_{x \in [a, b]} f(x)$ és $M = \max_{x \in [a, b]} f(x)$, a Bolzano-tétel szerint pedig minden $[m, M]$-beli érték felvétetik, így $f([a, b]) = [m, M]$. Általánosan is igaz: folytonos függvény intervallumot (sőt összefüggő halmazt) intervallumba képez.
:::

## 107. feladat

Tegyük fel, hogy $f, g \in C[0, 1]$ és $(f(0) - g(0))(f(1) - g(1)) < 0$. Mutassuk meg, hogy az $f(x) = g(x)$ egyenletnek van megoldása a $(0, 1)$-ben.

**Megoldás.**

Definiáljuk a különbségfüggvényt a $[0, 1]$ intervallumon:
$$h(x) = f(x) - g(x), \qquad x \in [0, 1].$$
1. Mivel $f, g \in C[0, 1]$, két folytonos függvény különbségeként $h \in C[0, 1]$.
2. A feladat feltétele pontosan azt mondja ki, hogy
   $$h(0) \cdot h(1) < 0,$$
   vagyis $h(0)$ és $h(1)$ szigorúan ellentétes előjelűek ($h(0) < 0 < h(1)$ vagy $h(1) < 0 < h(0)$).
3. A **Bolzano-tétel** szerint létezik olyan $c \in (0, 1)$, amelyre $h(c) = 0$. (Mivel $h(0) \neq 0$ és $h(1) \neq 0$, a gyök nem eshet a végpontokra, tehát valóban a nyílt $(0, 1)$ intervallumban van.)
4. $h(c) = 0 \iff f(c) - g(c) = 0 \iff f(c) = g(c)$, tehát az $f(x) = g(x)$ egyenletnek van megoldása a $(0, 1)$ intervallumban. $\blacksquare$

::: elmelet
**Elméleti háttér — az $f(x) = g(x)$ egyenlet visszavezetése zérushelyre.**

*Geometriai jelentés.* Ha két folytonos görbe közül az $[0, 1]$ intervallum egyik végén az egyik van felül ($f(0) > g(0)$), a másik végén pedig a másik ($f(1) < g(1)$), akkor a két görbének legalább egyszer metszenie kell egymást $(0, 1)$-ben.

*Fontos megjegyzések:*
- A szigorú $< 0$ egyenlőtlenség biztosítja a $(0, 1)$ *nyílt* intervallumba eső megoldást; ha csak $\le 0$ állna, a megoldás a zárt $[0, 1]$-ben lenne garantált (lehetne $c = 0$ vagy $c = 1$).
- A megoldás egyértelműségét a Bolzano-tétel nem garantálja; ha például $f$ szigorúan monoton növő és $g$ monoton csökkenő (vagy fordítva), akkor $h = f - g$ szigorúan monoton, így pontosan **egy** gyök van.
:::

## 108. feladat

a) T.f.h. $f \in C[a, b]$. Mutassuk meg, hogy ha $f$ minden $R(f)$-beli értéket pontosan egyszer vesz fel, akkor szigorúan monoton.

b) Létezik-e $f \in C[a, b]$, mely minden $R(f)$-beli értéket pontosan kétszer vesz fel?

c) T.f.h. $f \in C[a, b]$. Mutassuk meg, hogy ha $f$ minden $R(f)$-beli értéket legfeljebb kétszer vesz fel, akkor három szigorúan monoton darabból áll.

**Megoldás.**

**a) Injektív folytonos függvény intervallumon szigorúan monoton:**
A feltétel szerint $f$ injektív $[a, b]$-n: $x \neq y \implies f(x) \neq f(y)$.

*Kulcslemma:* Ha $a \le x < y < z \le b$, akkor $f(y)$ szigorúan $f(x)$ és $f(z)$ közé esik (vagy $f(x) < f(y) < f(z)$, vagy $f(z) < f(y) < f(x)$).
*Bizonyítás:* Az injektivitás miatt $f(x), f(y), f(z)$ páronként különbözők. Tegyük fel indirekt, hogy $f(y) > \max\{f(x), f(z)\}$. Válasszunk tetszőlegesen egy $v$ számot úgy, hogy $\max\{f(x), f(z)\} < v < f(y)$. Mivel $f$ folytonos, a Bolzano-tétel szerint $f$ felveszi a $v$ értéket valahol $(x, y)$-ban is ($f(c_1) = v$), és valahol $(y, z)$-ben is ($f(c_2) = v$). Mivel $c_1 < y < c_2$, ezek két különböző helyek, ellentmondásban az injektivitással! Ugyanígy $f(y) < \min\{f(x), f(z)\}$ sem lehetséges.

Most vizsgáljuk $f(a)$ és $f(b)$ viszonyát: mivel $a < b$, $f(a) \neq f(b)$. Feltehető, hogy $f(a) < f(b)$ (ha $f(a) > f(b)$, akkor $-f$-re igazoljuk a szigorú növekedést, amiből $f$ szigorú csökkenése következik). Igazoljuk, hogy minden $a \le x < y \le b$-re $f(x) < f(y)$:
- Ha $x = a$ és $y = b$, ez a feltevésünk ($f(a) < f(b)$).
- Ha $x = a < y < b$, a kulcslemma az $a < y < b$ hármasra megadja, hogy $f(y)$ szigorúan $f(a)$ és $f(b)$ között van, és mivel $f(a) < f(b)$, ezért $f(a) < f(y) < f(b)$, tehát $f(x) < f(y)$.
- Ha $a < x < y = b$, ugyanebből $f(x) < f(b) = f(y)$.
- Ha $a < x < y < b$, akkor az előző pont szerint $f(a) < f(y)$, és a kulcslemmát az $(a, x, y)$ hármasra alkalmazva $f(x)$ szigorúan $f(a)$ és $f(y)$ között van, tehát $f(a) < f(x) < f(y)$.

Így $f$ szigorúan monoton növő (illetve $f(a) > f(b)$ esetben csökkenő) $[a, b]$-n. $\blacksquare$

**b) Nem létezik:**
Tegyük fel indirekt, hogy létezik ilyen $f \in C[a, b]$. A függvény nem lehet konstans (különben az egyetlen értékét végtelen sokszor venné fel). A **Weierstrass-tétel** szerint $f$ felveszi $m = \min_{[a,b]} f$ minimumát és $M = \max_{[a,b]} f$ maximumát, és mivel $f$ nem konstans, $m < M$.

A feltétel szerint $f$ a minimumát ($m$-et) pontosan $2$ helyen, a maximumát ($M$-et) is pontosan $2$ helyen veszi fel; mivel $m \neq M$, ez $4$ különböző pont $[a, b]$-ben. Az $[a, b]$ intervallumnak csak $2$ végpontja van ($a$ és $b$), így e $4$ szélsőértékhely közül legalább kettő a nyílt $(a, b)$ intervallum belsejébe esik!

Válasszunk ki egy ilyen belső szélsőértékhelyet $\xi \in (a, b)$. Ha $\xi$ minimumhely, tekintsük $f$ helyett $-f$-et (amelyre pontosan ugyanazok a feltételek teljesülnek), így feltehető, hogy $\xi \in (a, b)$ **maximumhely** ($f(\xi) = M$). Legyen $\eta \in [a, b] \setminus \{\xi\}$ a másik maximumhely ($f(\eta) = M$). Ha $\eta < \xi$ volna, alkalmazzuk az $x \mapsto f(a + b - x)$ tükrözést: ekkor az új maximumhelyek $\xi' = a + b - \xi \in (a, b)$ és $\eta' = a + b - \eta > \xi'$ lesznek. Így az általánosság megszorítása nélkül feltehető, hogy
$$a < \xi < \eta \le b.$$
Mivel $M$ pontosan $\xi$-ben és $\eta$-ban vétetik fel, azért:
- $f(a) < M$ (mert $a < \xi < \eta$);
- az $w = \frac{\xi + \eta}{2} \in (\xi, \eta)$ felezőpontban is $f(w) < M$.

Legyen tehát
$$\max\{f(a),\ f(w)\} < y < M.$$
Ekkor a Bolzano-tétel szerint $f$ felveszi az $y$ értéket:
- az $(a, \xi)$ intervallumban (mert $f(a) < y < M = f(\xi)$),
- a $(\xi, w)$ intervallumban (mert $f(w) < y < M = f(\xi)$),
- és a $(w, \eta)$ intervallumban is (mert $f(w) < y < M = f(\eta)$).
Ez a három diszjunkt nyílt intervallumban három különböző felvételi helyet ad $y$-nak, ami ellentmond annak, hogy minden érték pontosan kétszer vétetik fel! $\blacksquare$

**c) Legfeljebb három szigorúan monoton darabból áll:**
Pontosan megmutatjuk, hogy léteznek $a \le c_1 \le c_2 \le b$ osztópontok úgy, hogy $f$ szigorúan monoton az $[a, c_1]$, $[c_1, c_2]$ és $[c_2, b]$ intervallumok mindegyikén.

- *0. lépés (nincs konstans szakasz):* Ha $f$ egy $[\alpha, \beta]$ ($\alpha < \beta$) nem elfajuló részintervallumon konstans volna, akkor ott egy értéket végtelen sokszor venne fel, ami tilos.
- *1. lépés (nincs „5 ponton fel-le-fel-le” cikcakk):* Állítjuk, hogy nem létezik öt pont $x_1 < x_2 < x_3 < x_4 < x_5 \in [a, b]$ úgy, hogy $y_i = f(x_i)$-re
  $$y_1 < y_2 > y_3 < y_4 > y_5 \qquad \text{(és }-f\text{-re alkalmazva a } y_1 > y_2 < y_3 > y_4 < y_5 \text{ minta sem)}.$$
  *Bizonyítás:*
  - Ha $y_1 < y_4$: mivel $y_3 < y_4$ és $y_1 < y_2$, $y_3 < y_2$, ezért $\max\{y_1, y_3\} < \min\{y_2, y_4\}$. Választva egy $v$ értéket e két szám közé, a Bolzano-tétel szerint $f$ felveszi $v$-t $(x_1, x_2)$-ben, $(x_2, x_3)$-ban és $(x_3, x_4)$-ben is — háromszor, ellentmondás!
  - Ha $y_5 < y_2$: hasonlóan $\max\{y_3, y_5\} < \min\{y_2, y_4\}$, így a közbülső $v$ érték $(x_2, x_3)$-ban, $(x_3, x_4)$-ben és $(x_4, x_5)$-ben is felvétetik — háromszor, ellentmondás!
  - Ha egyik eset sem áll fenn, akkor $y_2 \le y_5 < y_4 \le y_1 < y_2$, ami $y_2 < y_2$ ellentmondásra vezet.
- *2. lépés (legfeljebb két belső lokális szélsőértékhely):* Jelölje $T$ a $(a, b)$ nyílt intervallumba eső lokális szélsőértékhelyek halmazát. Ha $t \in T$, akkor az $f(t)$ értéket $f$ legfeljebb még egyetlen $t' \neq t$ helyen veheti fel, tehát $t$ egy kis környezetében (például $(t - \delta, t + \delta) \subset (a, b) \setminus \{t'\}$) $f(x) \neq f(t)$ minden $x \neq t$-re — vagyis minden $t \in T$ **szigorú** lokális szélsőértékhely!
  Tegyük fel indirekt, hogy $|T| \ge 3$, és válasszunk $t_1 < t_2 < t_3 \in T$ pontokat. Válasszunk minden $i \in \{1, 2, 3\}$-hoz olyan $u_i < t_i < v_i$ pontokat, amelyekre $v_1 < u_2$, $v_2 < u_3$, és $u_i, v_i$ elég közel van $t_i$-hez ahhoz, hogy mindkettőben $f(u_i), f(v_i) < f(t_i)$ (ha $t_i$ lokális maximum) vagy mindkettőben $f(u_i), f(v_i) > f(t_i)$ (ha $t_i$ lokális minimum) legyen. Tekintsük a $9$ pontot:
  $$u_1 < t_1 < v_1 < u_2 < t_2 < v_2 < u_3 < t_3 < v_3.$$
  Ha $f(v_1) = f(u_2)$, hagyjuk el $u_2$-t a listából (hiszen ekkor $f(v_1) = f(u_2) \gtrless f(t_2)$, tehát $v_1$ ugyanazt a szerepet tölti be $t_2$ mellett, mint $u_2$); ugyanígy ha $f(v_2) = f(u_3)$, hagyjuk el $u_3$-at! Így a megmaradó $7, 8$ vagy $9$ pontos szigorúan növekvő listában **minden** szomszédos pár függvényértékei különbözők, és a $t_1, t_2, t_3$ pontok mind bent maradtak úgy, hogy közvetlen bal és jobb szomszédjukkal ellentétes irányba változnak (három különböző előjelváltás történik: $t_1$-ben, $t_2$-ben és $t_3$-ban, sőt esetleg $v_1, v_2$-ben is). A szigorúan előjelváltó szakaszok száma így legalább $4$ (legalább $3$ irányváltás miatt). Kiválasztva az első $4$ maximális monoton szakasz összesen $5$ végpontját, éppen az 1. lépésben kizárt $5$-pontos váltakozó mintát kapjuk — ellentmondás! Tehát $|T| \le 2$.
- *3. lépés (felbontás monoton darabokra):* Ha $|T| = 0$, legyen $c_1 = c_2 = b$; ha $|T| = 1$, $T = \{c_1\}$ és $c_2 = b$; ha $|T| = 2$, $T = \{c_1, c_2\}$ ($c_1 < c_2$). Tekintsük az $[a, c_1]$, $[c_1, c_2]$, $[c_2, b]$ intervallumok bármely nem elfajuló $[\alpha, \beta]$ darabját (ha $c_1 = a$ vagy $c_2 = c_1$ stb., az egyetlen ponton triviálisan monoton). Ennek belsejében nincs $T$-beli pont. Állítjuk, hogy $f$ injektív $[\alpha, \beta]$-n: ha ugyanis létezne $\alpha \le x < z \le \beta$ úgy, hogy $f(x) = f(z)$, akkor a 0. lépés miatt $f$ nem konstans $[x, z]$-n, így a Weierstrass-tétel szerinti maximuma és minimuma közül legalább az egyik különbözik a közös $f(x) = f(z)$ végpont-értéktől, vagyis egy belső $s \in (x, z) \subseteq (\alpha, \beta)$ pontban vétetik fel! Ez az $s$ viszont lokális szélsőértékhely lenne $(\alpha, \beta)$-ban, így $s \in T \cap (\alpha, \beta) = \emptyset$, ellentmondás!
  Tehát $f$ injektív és folytonos minden nem elfajuló $[\alpha, \beta]$ darabon, így az a) rész alapján minden darabon szigorúan monoton. $\blacksquare$

*(Megjegyzés: ténylegesen előfordulhat három darab — pl. a $(0, 2), (1, 3), (2, 0), (3, 1)$ csúcspontokat összekötő „N-alakú” töröttvonal a $[0, 3]$-on minden $[0, 3]$-beli értéket legfeljebb kétszer vesz fel, és három szigorúan monoton darabból áll: nő–csökken–nő.)*

::: elmelet
**Elméleti háttér — szintszámok és folytonos függvények alakja.**

*Miért érdekes ez a három állítás együtt?* Az a)–c) feladatok azt vizsgálják, hogyan korlátozza az $f^{-1}(y)$ „szinthalmazok” számossága egy folytonos függvény geometriáját:
- Ha minden szint legfeljebb $1$ elemű (a) rész): nincs lokális szélsőérték a belső pontokban, a függvény egyetlen szigorúan monoton darab.
- Ha minden szint **pontosan** $2$ elemű (b) rész): ez zárt intervallumon (és egyébként az egész $\mathbb{R}$-en is!) lehetetlen, mert a maximum- és minimumhelyek közül valamelyik belső pont lesz, és annak közelében egy közeli értéket a „másik oldalról” jövő ággal együtt már $3$-szor kell felvenni. *(Érdekesség: ha egy körvonalon definiáljuk, pl. $\sin x$ a $[0, 2\pi)$-n, ott sem pontosan kétszer veszi fel a $\pm 1$-et! Viszont pontosan $3$-szor minden értéket felvevő folytonos $\mathbb{R} \to \mathbb{R}$ függvény már létezik: végtelen „lépcsős cikcakk”, és $[0, 1]$-en is van olyan, ami az értékek egy részét $3$-szor, de zárt intervallumon *mindet* $3$-szor felvevő sincs!)*
- Ha minden szint legfeljebb $2$ elemű (c) rész): legfeljebb $2$ belső fordulópont lehet, ami legfeljebb $3$ szigorúan monoton darabra bontja $[a, b]$-t. Általánosan igazolható: ha minden értéket legfeljebb $k$-szor vesz fel $f \in C[a, b]$, akkor legfeljebb $k + 1$ szigorúan monoton darabból áll? Vigyázat: $k = 1 \implies 1$, $k = 2 \implies 3$, $k = 3 \implies 5$ stb. (minden lokális szélsőérték egy többlet felvételt okozhat, a széleken külön vizsgálattal $2k - 1$ darab adódik — és itt $k = 2$-re $2 \cdot 2 - 1 = 3$!).
:::

## 109. feladat

Egy kukac alszik a $[0, 1]$ intervallumban. Először egyenletesen elnyúlik a 0 és 1 között (egyik vége a 0-ban a másik vége az 1-ben). Majd felébred és fészkelődni kezd. A fészkelődés után is a $[0, 1]$-ben marad és nem szakad el. Mutassuk meg, hogy van olyan pontja, amelyik ugyanoda került a fészkelődés után, ahol eredetileg volt.

**Megoldás.**

**Matematikai modell:**
Jelölje $x \in [0, 1]$ a kukac egy tetszőleges pontjának eredeti helyzetét (a $0$-hoz mért távolságát az egyenletes elnyúlás állapotában), és legyen $f(x)$ ugyanennek a pontnak a helyzete a fészkelődés után.
- Mivel a kukac a fészkelődés után is a $[0, 1]$ intervallumban marad, $f(x) \in [0, 1]$ minden $x \in [0, 1]$-re, tehát $f : [0, 1] \to [0, 1]$.
- Mivel a kukac nem szakad el (a közeli pontok közel maradnak egymáshoz), $f$ **folytonos** a $[0, 1]$-en, tehát $f \in C[0, 1]$.

A kérdés pontosan az, hogy létezik-e olyan $c \in [0, 1]$ pont (**fixpont**), amelyre $f(c) = c$.

**Bizonyítás:**
Tekintsük a $g(x) = f(x) - x$ ($x \in [0, 1]$) függvényt. Mivel $f$ és az $x \mapsto x$ függvény folytonosak, $g \in C[0, 1]$. Vizsgáljuk meg $g$ értékét a két végpontban (használva, hogy $0 \le f(x) \le 1$):
$$g(0) = f(0) - 0 = f(0) \ge 0, \qquad g(1) = f(1) - 1 \le 0.$$
- Ha $g(0) = 0$, akkor $c = 0$ fixpont ($f(0) = 0$).
- Ha $g(1) = 0$, akkor $c = 1$ fixpont ($f(1) = 1$).
- Ha $g(0) > 0$ és $g(1) < 0$, akkor a **Bolzano-tétel** szerint létezik olyan $c \in (0, 1)$, amelyre $g(c) = 0$, azaz $f(c) = c$.

Tehát mindenképpen van olyan $c \in [0, 1]$ pontja a kukacnak, amelyik pontosan ugyanoda került, ahol eredetileg volt. $\blacksquare$

::: elmelet
**Elméleti háttér — az egydimenziós Brouwer-fixponttétel.**

*Tétel.* Minden folytonos $f : [a, b] \to [a, b]$ leképezésnek van legalább egy fixpontja, azaz olyan $c \in [a, b]$, amelyre $f(c) = c$. *(Bizonyítása a $g(x) = f(x) - x$ függvényre pontosan ugyanaz: $g(a) = f(a) - a \ge 0$ és $g(b) = f(b) - b \le 0$.)*

*A feltételek mindegyike nélkülözhetetlen:*
- **Folytonosság nélkül** hamis: $f(x) = 1$ ($x < \frac{1}{2}$), $f(x) = 0$ ($x \ge \frac{1}{2}$) — nincs fixpont.
- **Zárt intervallum helyett nyílt intervallumon** hamis: $f : (0, 1) \to (0, 1)$, $f(x) = \frac{x}{2}$ folytonos, mégis $f(x) < x$ minden $x \in (0, 1)$-re.
- **Önmagába képezés nélkül** hamis: $f(x) = x + 1$ a $[0, 1]$-en folytonos, de nincs fixpontja (kilép $[0, 1]$-ből).

*Általánosítások:* **Brouwer fixponttétele** kimondja, hogy $n$ dimenzióban is minden zárt gömb (vagy kocka) folytonos önmagába képezésének van fixpontja (a bizonyítás $n \ge 2$-re már algebrai topológiát vagy a Sperner-lemmát igényli). A **Banach-féle kontrakciós fixponttétel** pedig akkor garantálja a fixpont *egyértelműségét* és iteratív ($x_{n+1} = f(x_n)$) megtalálhatóságát, ha $|f(x) - f(y)| \le q|x - y|$ valamilyen $q < 1$-re.
:::

## 110. feladat

Egy függvény Darboux tulajdonságú az $I \subset \mathbb{R}$ intervallumban, ha $\forall a, b \in I$, $a < b$-re teljesül, hogy minden olyan $y$-hoz, ami $f(a)$ és $f(b)$ közé esik található $c \in (a, b)$, hogy $f(c) = y$.

a) Mutassuk meg, hogy a folytonos függvények rendelkeznek a Darboux tulajdonsággal.

b) Adjunk példát olyan függvényre, ami rendelkezik a Darboux tulajdonsággal $I = \mathbb{R}$-en, de nem folytonos.

c\*) Adjunk példát olyan függvényre, ami rendelkezik a Darboux tulajdonsággal $I = \mathbb{R}$-en, de egyetlen pontban sem folytonos.

**Megoldás.**

**a) Folytonos függvény Darboux-tulajdonságú:**
Legyen $f \in C(I)$, $a, b \in I$ ($a < b$), és legyen $y$ szigorúan $f(a)$ és $f(b)$ között (ha $f(a) = f(b)$, akkor nincs ilyen $y$; egyébként vagy $f(a) < y < f(b)$, vagy $f(b) < y < f(a)$). Mivel $[a, b] \subseteq I$, azért $f \in C[a, b]$. A $h(x) = f(x) - y \in C[a, b]$ függvényre $h(a) \cdot h(b) < 0$, így a **Bolzano-tétel** szerint van $c \in (a, b)$, amelyre $h(c) = 0$, azaz $f(c) = y$. $\blacksquare$

*(Ha a feladat megengedné a végponttal egyenlő $y = f(a)$ esetet is — „közé esik” általában szigorú közbül esést jelent —, akkor vagy triviálisan $c = a$, ha $[a, b]$-t nézünk, vagy a definíció eleve $f(a) < y < f(b)$ / $f(b) < y < f(a)$-ra szól.)*

**b) Darboux-tulajdonságú függvény $\mathbb{R}$-en, ami nem folytonos:**
Legyen
$$f(x) = \begin{cases} \sin\dfrac{1}{x}, & \text{ha } x \neq 0, \\ 0, & \text{ha } x = 0. \end{cases}$$

1. *Nem folytonos a $0$-ban:* az $x_n = \frac{1}{\frac{\pi}{2} + 2n\pi} \to 0$ sorozatra $f(x_n) = \sin\left(\frac{\pi}{2} + 2n\pi\right) = 1 \not\to 0 = f(0)$.
2. *Kulcsészrevétel:* bármely $\varepsilon > 0$ esetén a $(0, \varepsilon)$ intervallumon $f$ felveszi a $[-1, 1]$ intervallum **minden** értékét! Valóban, adott $y \in [-1, 1]$-hez létezik $\theta \in [-\frac{\pi}{2}, \frac{\pi}{2}]$, hogy $\sin\theta = y$. Választva $n \in \mathbb{N}$-et úgy, hogy $\theta + 2n\pi > \max\left\{0, \frac{1}{\varepsilon}\right\}$, az $x = \frac{1}{\theta + 2n\pi}$ pontra $0 < x < \varepsilon$ és $f(x) = \sin(\theta + 2n\pi) = \sin\theta = y$. Mivel $f$ páratlan ($f(-x) = -f(x)$), ugyanígy a $(-\varepsilon, 0)$ intervallumon is felveszi az összes $[-1, 1]$-beli értéket!
3. *Darboux-tulajdonság ellenőrzése:* legyen $a < b \in \mathbb{R}$ és $y$ szigorúan $f(a)$ és $f(b)$ között (mivel $-1 \le f \le 1$, ezért $y \in (-1, 1) \subset [-1, 1]$).
   - Ha $0 \notin [a, b]$: akkor $f$ folytonos $[a, b]$-n (mert $0$ kívül van), így az a) rész szerint $f(c) = y$ valamely $c \in (a, b)$-re.
   - Ha $0 \in [a, b]$: ekkor az $(a, b)$ nyílt intervallum tartalmaz vagy egy $(0, \varepsilon)$ intervallumot (ha $a \ge 0$, hiszen $b > 0$), vagy egy $(-\varepsilon, 0)$ intervallumot (ha $a < 0$). A kulcsészrevétel szerint $f$ már ezen a kis részen felveszi a teljes $[-1, 1]$-et, így speciálisan $y$-t is valamely $c \in (a, b)$-ben!

**c\*) Darboux-tulajdonságú függvény $\mathbb{R}$-en, ami egyetlen pontban sem folytonos:**
Minden $x \in \mathbb{R}$-re tekintsük az $\{x\} \in [0, 1)$ törtrész egyértelmű kettes számrendszerbeli előállítását (ahol kizárjuk a csupa $1$-esre végződő sorozatokat):
$$\{x\} = \sum_{k=1}^\infty d_k 2^{-k} = 0{,}d_1 d_2 d_3 \dots_{(2)}, \qquad d_k = d_k(x) \in \{0, 1\}.$$
Definiáljuk a függvényt az első $n$ kettedes jegy átlagának limesz szuperiorjaként:
$$f(x) = \limsup_{n \to \infty} \frac{d_1 + d_2 + \dots + d_n}{n} \in [0, 1].$$

*Kulcsállítás:* **$f$ minden $(a, b)$ ($a < b$) nyílt intervallumon felveszi a $[0, 1]$ összes értékét.**
*Bizonyítás:* Legyen $a < b$ és $y \in [0, 1]$ tetszőleges.
1. Válasszunk $m \in \mathbb{N}$-et úgy, hogy $\frac{1}{2^m} < \frac{b - a}{2}$, és legyen $p = \lfloor 2^m a \rfloor + 1 \in \mathbb{Z}$. Ekkor $2^m a < p \le 2^m a + 1$, így $a < \frac{p}{2^m} < \frac{p+1}{2^m} \le a + \frac{2}{2^m} < b$, vagyis a $J = \left[\frac{p}{2^m},\ \frac{p+1}{2^m}\right)$ intervallum teljes egészében benne van $(a, b)$-ben.
   Az $x = \frac{p + t}{2^m} \in J$ ($t \in [0, 1)$) számok törtrészének első $m$ kettedes jegye $\left(\text{az }\left\{\frac{p}{2^m}\right\} \text{ jegyei}\right)$ rögzített $d_1, \dots, d_m$, míg az $(m+1)$-edik jegytől kezdve a jegyek éppen $t$ tetszőleges (nem csupa $1$-esre végződő) kettedes jegyei!
2. Konstruáljunk egy nem csupa $1$-esre végződő $(e_k)_{k=1}^\infty$ ($e_k \in \{0, 1\}$) sorozatot úgy, hogy $\lim_{n \to \infty} \frac{e_1 + \dots + e_n}{n} = y$:
   - Ha $y \in [0, 1)$: legyen $e_k = \lfloor ky \rfloor - \lfloor (k - 1)y \rfloor$. Mivel $0 \le y < 1$, fennáll $(k-1)y \le ky < (k-1)y + 1 < \lfloor (k-1)y \rfloor + 2$, így az egész szám $e_k$ csak $0$ vagy $1$ lehet! Ráadásul a részletösszeg teleszkopikus:
     $$\sum_{k=1}^n e_k = \lfloor ny \rfloor - \lfloor 0 \rfloor = \lfloor ny \rfloor \implies \frac{\lfloor ny \rfloor}{n} \xrightarrow{n \to \infty} y$$
     (mivel $\frac{ny - 1}{n} < \frac{\lfloor ny \rfloor}{n} \le y$). Nem végződhet csupa $1$-esre, mert különben az átlag $1$-hez tartana, holott $y < 1$.
   - Ha $y = 1$: legyen $e_k = 0$, ha $k$ kettőhatvány ($k = 2^r$, $r \ge 0$), és $e_k = 1$ egyébként. Ekkor végtelen sok $0$ van (így nem végződik csupa $1$-esre), és ha $2^r \le n < 2^{r+1}$, akkor $1, \dots, n$ között pontosan $r + 1$ kettőhatvány van, tehát
     $$1 \ge \frac{e_1 + \dots + e_n}{n} = 1 - \frac{r + 1}{n} \ge 1 - \frac{r + 1}{2^r} \xrightarrow{r \to \infty} 1.$$
3. Legyen $t = \sum_{k=1}^\infty e_k 2^{-k} \in [0, 1)$ (szigorúan kisebb $1$-nél, mert $(e_k)$ nem csupa $1$-es), és $x = \frac{p + t}{2^m} \in J \subset (a, b)$. Ekkor $x$ kettedes jegyei $d_1, \dots, d_m, e_1, e_2, \dots$, és
   $$\frac{d_1 + \dots + d_m + e_1 + \dots + e_n}{m + n} = \frac{d_1 + \dots + d_m}{m + n} + \frac{n}{m + n} \cdot \frac{e_1 + \dots + e_n}{n} \xrightarrow{n \to \infty} 0 + 1 \cdot y = y.$$
   Mivel az átlagok sorozata konvergál $y$-hoz, $\limsup$-ja is $y$, tehát $f(x) = y$.

*Következmények:*
- **Darboux-tulajdonságú $\mathbb{R}$-en:** Mivel $R(f) \subseteq [0, 1]$, ha $a < b$ és $y$ szigorúan $f(a)$ és $f(b)$ között van, akkor $y \in (0, 1) \subset [0, 1]$, így a kulcsállítás szerint van $c \in (a, b)$, hogy $f(c) = y$.
- **Sehol sem folytonos:** Bármely $x_0 \in \mathbb{R}$ és $\delta > 0$ esetén az $(x_0 - \delta, x_0 + \delta)$ környezetben $f$ felveszi a $0$-t is és az $1$-et is, tehát biztosan van olyan $x \in (x_0 - \delta, x_0 + \delta)$, amelyre $|f(x) - f(x_0)| \ge \frac{1}{2}$ (ha $f(x_0) \le \frac{1}{2}$, az $f(x)=1$-et választjuk; ha $f(x_0) > \frac{1}{2}$, az $f(x)=0$-t). Így $\varepsilon = \frac{1}{2}$-hez nincs alkalmas $\delta$. $\blacksquare$

*(Más híres c)-beli példa a **Conway-féle 13-as alapú függvény**, amely minden intervallumon az összes valós értéket felveszi; kiválasztási axióma használatával pedig a $75^*$. feladat $\mathbb{R}/\mathbb{Q}$ mellékosztályos függvénye is ilyen.)*

::: elmelet
**Elméleti háttér — közbülsőérték-tulajdonság vs. folytonosság és Darboux tétele.**

*Összefoglaló hierarchia egy $I$ intervallumon:*
$$\text{folytonos} \implies \text{derivált függvény (Darboux tétele)} \implies \text{Darboux-tulajdonságú}.$$
Egyik visszafelé implikáció sem igaz:
- $x^2 \sin\frac{1}{x}$ ($0$-ban $0$) mindenütt differenciálható, deriváltja $2x \sin\frac{1}{x} - \cos\frac{1}{x}$ ($0$-ban $0$) mindenütt létezik (tehát Darboux-tulajdonságú!), mégis szakad a $0$-ban;
- a b) rész $\sin\frac{1}{x}$ függvénye Darboux-tulajdonságú, de szakad $0$-ban;
- a c) rész kettedes-jegyes függvénye Darboux-tulajdonságú, mégis **sehol sem folytonos** (így szemléletesen az „egyetlen vonással megrajzolhatóság” matematikai megfelelője a *folytonosság*, és még csak véletlenül sem a közbülsőérték-tulajdonság!).
:::

## Röpzhra

**Definíciók:** folytonosság, féloldali folytonosság, $f \in C[a, b]$.

**Tételek:** határérték és alapműveletek, határérték és kompozíció, egyenlőtlenségek és határérték (két tétel), átviteli elv folytonos függvényekre.
