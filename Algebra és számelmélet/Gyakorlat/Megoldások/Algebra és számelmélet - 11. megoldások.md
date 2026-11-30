# Algebra és számelmélet – 11. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Számelméleti függvény:** olyan $f \colon \mathbb{N}^+ \to \mathbb{C}$ leképezés, amely a pozitív egész számokhoz rendel komplex (vagy valós) számokat.
- **Multiplikatív függvény:** olyan számelméleti függvény, amelyre $f(1) = 1$, és tetszőleges relatív prím $a, b \in \mathbb{N}^+$ számokra ($\operatorname{lnko}(a, b) = 1$):
  $$f(ab) = f(a)f(b).$$
  Ha a feltétel tetszőleges (nem feltétlenül relatív prím) $a, b \in \mathbb{N}^+$-ra is fennáll, a függvény **teljesen multiplikatív**.
- **Additív függvény:** olyan számelméleti függvény, amelyre $f(ab) = f(a) + f(b)$ minden $\operatorname{lnko}(a, b) = 1$ esetén (ekkor szükségszerűen $f(1) = 0$). Ha minden $a, b \in \mathbb{N}^+$-ra teljesül, a függvény **teljesen additív**.
- **Dirichlet-konvolúció:** két számelméleti függvény $f * g$ konvolúciója:
  $$(f * g)(n) = \sum_{d \mid n} f(d) g\left(\frac{n}{d}\right) = \sum_{ab = n} f(a)g(b).$$
  A Dirichlet-konvolúció kommutatív, asszociatív, egységeleme az $\varepsilon(n) = \lfloor 1/n \rfloor$ függvény.
- **Nevezetes számelméleti függvények:**
  - $\varepsilon(n) = \begin{cases} 1, & \text{ha } n = 1 \\ 0, & \text{ha } n > 1 \end{cases}$ (Dirichlet-egységelem),
  - $\mathbf{1}(n) = 1$ minden $n$-re (konstans $1$ függvény),
  - $I(n) = n$ minden $n$-re (identitásfüggvény),
  - $d(n) = \sum_{d \mid n} 1 = (\mathbf{1} * \mathbf{1})(n)$ (pozitív osztók száma),
  - $\sigma(n) = \sum_{d \mid n} d = (I * \mathbf{1})(n)$ (pozitív osztók összege),
  - $\varphi(n)$ az Euler-féle totiens függvény ($\varphi * \mathbf{1} = I$),
  - $\mu(n)$ a Möbius-függvény: $\mu(1) = 1$, $\mu(p_1 \cdots p_k) = (-1)^k$ különböző prímekre, és $\mu(n) = 0$, ha $n$ nem négyzetmentes ($\mu * \mathbf{1} = \varepsilon$).
- **Möbius-féle megfordítási formula:**
  $$g(n) = \sum_{d \mid n} f(d) \iff f(n) = \sum_{d \mid n} \mu(d) g\left(\frac{n}{d}\right), \qquad \text{azaz } g = f * \mathbf{1} \iff f = g * \mu.$$

---

## 1. feladat

Két multiplikatív függvény szorzata, illetve hányadosa multiplikatív.

**Megoldás.**

Legyen $f$ és $g$ két multiplikatív számelméleti függvény. Ekkor a definíció szerint $f(1) = 1$ és $g(1) = 1$, továbbá bármely relatív prím $a, b \in \mathbb{N}^+$ számpár esetén ($\operatorname{lnko}(a, b) = 1$):
$$f(ab) = f(a)f(b) \qquad \text{és} \qquad g(ab) = g(a)g(b).$$

**1. A pontonkénti szorzatfüggvény ($h(n) = (f \cdot g)(n) = f(n)g(n)$) multiplikativitása:**
- *Az $n = 1$ helyen:*
  $$h(1) = f(1)g(1) = 1 \cdot 1 = 1.$$
- *Tetszőleges $\operatorname{lnko}(a, b) = 1$ relatív prím párra:*
  Felhasználva $f$ és $g$ multiplikativitását, valamint a komplex számok szorzásának kommutativitását és asszociativitását:
  $$h(ab) = f(ab)g(ab) = \big(f(a)f(b)\big)\big(g(a)g(b)\big) = \big(f(a)g(a)\big)\big(f(b)g(b)\big) = h(a)h(b).$$
Tehát a pontonkénti szorzatfüggvény multiplikatív.

**2. A pontonkénti hányadosfüggvény ($q(n) = (f / g)(n) = \frac{f(n)}{g(n)}$) multiplikativitása:**
*(Ahhoz, hogy a pontonkénti hányados minden pozitív egészre értelmezett legyen, fel kell tennünk, hogy $g(n) \neq 0$ minden $n \in \mathbb{N}^+$-ra.)*
- *Az $n = 1$ helyen:*
  $$q(1) = \frac{f(1)}{g(1)} = \frac{1}{1} = 1.$$
- *Tetszőleges $\operatorname{lnko}(a, b) = 1$ relatív prím párra:*
  $$q(ab) = \frac{f(ab)}{g(ab)} = \frac{f(a)f(b)}{g(a)g(b)} = \frac{f(a)}{g(a)} \cdot \frac{f(b)}{g(b)} = q(a)q(b).$$
Tehát a hányadosfüggvény is multiplikatív. *(És ha $f, g$ teljesen multiplikatívak, ugyanez a levezetés megmutatja, hogy $f \cdot g$ és $f/g$ is teljesen multiplikatív.)* $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a multiplikatív függvények kanonikus felbontási tétele.**

**Tétel:** *1. Ha egy $f \colon \mathbb{N}^+ \to \mathbb{C}$ függvény nem azonosan nulla ($\exists n_0 : f(n_0) \neq 0$) és minden $\operatorname{lnko}(a, b) = 1$ párra $f(ab) = f(a)f(b)$, akkor automatikusan $f(1) = 1$.*
*2. Ha $f$ multiplikatív, és $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n > 1$ szám kanonikus prímfelbontása, akkor:*
$$f(n) = f(p_1^{\alpha_1}) f(p_2^{\alpha_2}) \cdots f(p_k^{\alpha_k}).$$
*Ha pedig $f$ **teljesen multiplikatív**, akkor $f(p^\alpha) = (f(p))^\alpha$, így:*
$$f(n) = \big(f(p_1)\big)^{\alpha_1} \big(f(p_2)\big)^{\alpha_2} \cdots \big(f(p_k)\big)^{\alpha_k}.$$

**Bizonyítás:**
1. Mivel $\operatorname{lnko}(n_0, 1) = 1$, a multiplikativitási feltételből $f(n_0) = f(n_0 \cdot 1) = f(n_0) f(1)$. Mivel $f(n_0) \neq 0$, leoszthatunk vele: $f(1) = 1$.
2. A kanonikus prímfelbontásban szereplő $p_1^{\alpha_1}, p_2^{\alpha_2}, \dots, p_k^{\alpha_k}$ prímhatványok páronként relatív prímek, így $k$ szerinti teljes indukcióval:
   $$f\big(p_1^{\alpha_1} \cdots p_{k-1}^{\alpha_{k-1}} \cdot p_k^{\alpha_k}\big) = f\big(p_1^{\alpha_1} \cdots p_{k-1}^{\alpha_{k-1}}\big) \cdot f(p_k^{\alpha_k}) = \prod_{i=1}^k f(p_i^{\alpha_i}).$$
   *Tanulság:* Egy multiplikatív függvényt **teljesen és egyértelműen meghatároznak a $p^\alpha$ prímhatványokon felvett értékei** (és bármely prímhatványokon előírt értéksorozat egyértelműen kiterjeszthető multiplikatív függvénnyé!), egy teljesen multiplikatív függvényt pedig már a $p$ prímszámokon felvett értékei is egyértelműen meghatároznak! $\blacksquare$
:::

---

## 2. feladat

Két additív függvény összege, illetve különbsége additív.

**Megoldás.**

Legyen $f$ és $g$ két additív számelméleti függvény. Ekkor a definíció szerint tetszőleges relatív prím $a, b \in \mathbb{N}^+$ számpárra ($\operatorname{lnko}(a, b) = 1$):
$$f(ab) = f(a) + f(b) \qquad \text{és} \qquad g(ab) = g(a) + g(b).$$

**1. Az összegfüggvény ($s(n) = (f + g)(n) = f(n) + g(n)$) additivitása:**
Tetszőleges $\operatorname{lnko}(a, b) = 1$ esetén, az összeadás kommutativitását és asszociativitását használva:
$$s(ab) = f(ab) + g(ab) = \big(f(a) + f(b)\big) + \big(g(a) + g(b)\big) = \big(f(a) + g(a)\big) + \big(f(b) + g(b)\big) = s(a) + s(b).$$
Tehát az összegfüggvény additív.

**2. A különbségfüggvény ($d(n) = (f - g)(n) = f(n) - g(n)$) additivitása:**
Tetszőleges $\operatorname{lnko}(a, b) = 1$ esetén:
$$d(ab) = f(ab) - g(ab) = \big(f(a) + f(b)\big) - \big(g(a) + g(b)\big) = \big(f(a) - g(a)\big) + \big(f(b) - g(b)\big) = d(a) + d(b).$$
Tehát a különbségfüggvény is additív. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az additív függvények kanonikus felbontása és vektortér-struktúrája.**

**Tétel:** *Bármely $f \colon \mathbb{N}^+ \to \mathbb{C}$ additív számelméleti függvényre:*
1. *Szükségszerűen $f(1) = 0$ (annak ellenére, hogy ezt a definícióban nem kell külön kikötni!).*
2. *Ha $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n > 1$ kanonikus prímfelbontása, akkor:*
   $$f(n) = f(p_1^{\alpha_1}) + f(p_2^{\alpha_2}) + \dots + f(p_k^{\alpha_k}).$$
   *Ha pedig $f$ **teljesen additív**, akkor $f(p^\alpha) = \alpha f(p)$, így:*
   $$f(n) = \alpha_1 f(p_1) + \alpha_2 f(p_2) + \dots + \alpha_k f(p_k).$$
3. *Az additív (illetve a teljesen additív) függvények halmaza a pontonkénti összeadásra és skalárral való szorzásra nézve **vektorteret** alkot.*

**Bizonyítás:**
1. Mivel $\operatorname{lnko}(1, 1) = 1$, az additivitás definícióját $a = 1, b = 1$-re alkalmazva:
   $$f(1) = f(1 \cdot 1) = f(1) + f(1).$$
   Mindkét oldalból $f(1)$-et kivonva azonnal kapjuk, hogy **$f(1) = 0$**. (Ezért egyetlen olyan függvény sem lehet additív, amelyre $f(1) \neq 0$!)
2. A páronként relatív prím $p_i^{\alpha_i}$ prímhatványokra indukcióval $f(\prod p_i^{\alpha_i}) = \sum f(p_i^{\alpha_i})$. Teljesen additív esetben $f(p^\alpha) = f(p \cdot p^{\alpha-1}) = f(p) + f(p^{\alpha-1}) = \dots = \alpha f(p)$.
3. A 2. feladat szerint az összeg és különbség additív, és bármely $c \in \mathbb{C}$ skalárra $(cf)(ab) = c(f(a)+f(b)) = (cf)(a) + (cf)(b)$, tehát az additív függvények zártak a lineáris kombinációkra (altér a $\mathbb{C}^{\mathbb{N}^+}$ függvénytérben). $\blacksquare$
:::

---

## 3. feladat

Legyen $f$ számelméleti függvény, $f(n) > 0$ minden $n$ természetes számra. Igazoljuk, hogy ha $f$ multiplikatív, akkor $\log f$ additív.

**Megoldás.**

Mivel $f(n) > 0$ minden $n \in \mathbb{N}^+$ pozitív egész számra, a $h(n) = (\log f)(n) = \log(f(n))$ valós értékű számelméleti függvény minden $n \in \mathbb{N}^+$-ra értelmezett (bármely rögzített $a > 0, a \neq 1$ alapú logaritmusra, így a természetes $\ln$ vagy a $10$-es alapú logaritmusra is).

- *Ellenőrzés az $n = 1$ helyen:* Mivel $f$ multiplikatív, $f(1) = 1$, így $h(1) = \log(f(1)) = \log 1 = 0$.
- *Az additivitás igazolása:* Legyenek $a, b \in \mathbb{N}^+$ tetszőleges relatív prím számok ($\operatorname{lnko}(a, b) = 1$). Mivel $f$ multiplikatív:
  $$f(ab) = f(a)f(b).$$
  Vegyük mindkét pozitív oldal logaritmusát, és használjuk a logaritmus alaptulajdonságát ($\log(xy) = \log x + \log y$ minden $x, y > 0$-ra):
  $$h(ab) = \log(f(ab)) = \log\big(f(a)f(b)\big) = \log(f(a)) + \log(f(b)) = h(a) + h(b).$$
Ez pontosan az additivitás definíciója, tehát a $\log f$ függvény **additív**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — izomorfizmus a pozitív multiplikatív és a valós additív függvények között.**

**Tétel (Exponenciális–logaritmikus megfeleltetés):** *Legyen $c > 0, c \neq 1$ egy rögzített valós alap (pl. $c = e$ vagy $c = 2$). Ekkor:*
1. *Ha $f \colon \mathbb{N}^+ \to (0, \infty)$ pozitív értékű (teljesen) multiplikatív függvény, akkor $g(n) = \log_c f(n)$ valós értékű (teljesen) additív függvény.*
2. *Megfordítva: ha $g \colon \mathbb{N}^+ \to \mathbb{R}$ valós értékű (teljesen) additív függvény, akkor az $f(n) = c^{g(n)}$ függvény pozitív értékű (teljesen) multiplikatív függvény!*

**Bizonyítás a 2. állításra (amit a 4. feladatban mindjárt fel is használunk!):**
Legyen $g$ additív, és $f(n) = c^{g(n)}$.
- A 2. feladat elméleti háttere szerint additív függvényre $g(1) = 0$, így:
  $$f(1) = c^{g(1)} = c^0 = 1.$$
- Tetszőleges $\operatorname{lnko}(a, b) = 1$ (illetve teljesen additív $g$ esetén tetszőleges $a, b \in \mathbb{N}^+$) számpárra a hatványozás $c^{u+v} = c^u \cdot c^v$ azonossága miatt:
  $$f(ab) = c^{g(ab)} = c^{g(a) + g(b)} = c^{g(a)} \cdot c^{g(b)} = f(a)f(b).$$
Tehát $f(n) = c^{g(n)}$ valóban (teljesen) multiplikatív! $\blacksquare$
*(Algebrai nyelven: a $\log_c$ és $c^{(\cdot)}$ leképezések egymás inverzei, és csoportizomorfizmust létesítenek a pozitív multiplikatív függvények pontonkénti szorzási csoportja és a valós additív függvények pontonkénti összeadási csoportja között.)*
:::

---

## 4. feladat

Az alábbi $f \colon \mathbb{N} \to \mathbb{R}$ függvények közül melyek multiplikatívak, melyek additívak?
$$f(n) = n^3, \qquad f(n) = 2^{\omega(n)}, \qquad f(n) = n + 2.$$
($\omega(n)$ az $n$ különböző prímosztóinak számát jelöli)

**Megoldás.**

*(Megjegyzés: A számelméleti függvények értelmezési tartománya a pozitív egészek $\mathbb{N}^+ = \{1, 2, 3, \dots\}$ halmaza.)*

### 1. $f_1(n) = n^3$
- **Multiplikatív-e?** **Igen, multiplikatív (sőt, teljesen multiplikatív).**
  - $f_1(1) = 1^3 = 1$.
  - Tetszőleges $a, b \in \mathbb{N}^+$ (nemcsak relatív prím!) számokra a hatványozás azonossága szerint:
    $$f_1(ab) = (ab)^3 = a^3 b^3 = f_1(a)f_1(b).$$
- **Additív-e?** **Nem additív.**
  - *1. indoklás:* Egy additív függvényre $f(1) = 0$ kellene teljesüljön, de itt $f_1(1) = 1 \neq 0$.
  - *2. indoklás (konkrét ellenpélda):* Válasszuk az $a = 2, b = 3$ relatív prím párt ($\operatorname{lnko}(2, 3) = 1$). Ekkor:
    $$f_1(2 \cdot 3) = f_1(6) = 6^3 = 216, \qquad \text{míg} \qquad f_1(2) + f_1(3) = 2^3 + 3^3 = 8 + 27 = 35 \neq 216.$$

---

### 2. $f_2(n) = 2^{\omega(n)}$
- **Először vizsgáljuk az $\omega(n)$ függvényt** (az $n$ különböző prímosztóinak számát):
  - Az $1$-nek nincs prímosztója, így $\omega(1) = 0$.
  - Ha $\operatorname{lnko}(a, b) = 1$, akkor $a$-nak és $b$-nek **nincs közös prímosztója**! Ezért az $ab$ szorzat különböző prímosztóinak halmaza az $a$ prímosztóinak és a $b$ prímosztóinak **diszjunkt uniója**, tehát:
    $$\omega(ab) = \omega(a) + \omega(b) \qquad (\text{minden } \operatorname{lnko}(a, b) = 1 \text{ esetén}),$$
    vagyis az $\omega(n)$ függvény **additív**! *(De nem teljesen additív, mert pl. $\omega(2 \cdot 2) = \omega(4) = 1 \neq \omega(2) + \omega(2) = 1 + 1 = 2$.)*
- **Multiplikatív-e $f_2(n) = 2^{\omega(n)}$?** **Igen, multiplikatív** (de nem teljesen multiplikatív).
  - $f_2(1) = 2^{\omega(1)} = 2^0 = 1$.
  - Tetszőleges $\operatorname{lnko}(a, b) = 1$ esetén:
    $$f_2(ab) = 2^{\omega(ab)} = 2^{\omega(a) + \omega(b)} = 2^{\omega(a)} \cdot 2^{\omega(b)} = f_2(a)f_2(b).$$
  - *(Nem teljesen multiplikatív, mert $f_2(2 \cdot 2) = f_2(4) = 2^1 = 2 \neq f_2(2)f_2(2) = 2 \cdot 2 = 4$.)*
- **Additív-e $f_2(n) = 2^{\omega(n)}$?** **Nem additív.**
  - Egyrészt $f_2(1) = 1 \neq 0$.
  - Másrészt pl. $\operatorname{lnko}(2, 15) = 1$, és $f_2(30) = 2^{\omega(2\cdot 3\cdot 5)} = 2^3 = 8$, míg $f_2(2) + f_2(15) = 2^1 + 2^2 = 2 + 4 = 6 \neq 8$.

---

### 3. $f_3(n) = n + 2$
- **Multiplikatív-e?** **Nem multiplikatív.**
  - Egyrészt $f_3(1) = 1 + 2 = 3 \neq 1$.
  - Másrészt pl. $\operatorname{lnko}(2, 3) = 1$: $f_3(2 \cdot 3) = f_3(6) = 8$, míg $f_3(2)f_3(3) = 4 \cdot 5 = 20 \neq 8$.
- **Additív-e?** **Nem additív.**
  - Egyrészt $f_3(1) = 3 \neq 0$.
  - Másrészt $\operatorname{lnko}(2, 3) = 1$: $f_3(6) = 8$, míg $f_3(2) + f_3(3) = 4 + 5 = 9 \neq 8$.

**Összefoglaló táblázat:**

| Függvény | Multiplikatív? | Teljesen multiplikatív? | Additív? |
|:--:|:--:|:--:|:--:|
| $f(n) = n^3$ | **Igen** | **Igen** | Nem |
| $f(n) = 2^{\omega(n)}$ | **Igen** | Nem | Nem |
| $f(n) = n + 2$ | Nem | Nem | Nem |

::: elmelet
**Elméleti háttér és bizonyítás — az $\omega(n)$ és $\Omega(n)$ függvények, valamint a $2^{\omega(n)}$ kombinatorikus jelentése.**

**1. Két prímszámláló függvény: $\omega(n)$ vs. $\Omega(n)$:**
Legyen $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n$ kanonikus prímfelbontása.
- $\omega(n) = k$ (a **különböző** prímosztók száma): **additív**, de nem teljesen additív ($\omega(p^\alpha) = 1$ minden $\alpha \ge 1$-re).
- $\Omega(n) = \alpha_1 + \alpha_2 + \dots + \alpha_k$ (a prímosztók **multiplicitással** számolt száma): **teljesen additív**, mert a számelmélet alaptétele szerint tetszőleges $a, b \in \mathbb{N}^+$ szorzásakor a prímtényezők kitevői összeadódnak, így $\Omega(ab) = \Omega(a) + \Omega(b)$!
- *Következmény (3. feladat elméleti hátteréből):* Bármely $c \neq 0$ konstansra a $c^{\omega(n)}$ függvény **multiplikatív**, a $c^{\Omega(n)}$ függvény pedig **teljesen multiplikatív** (speciálisan $c = -1$-re a **Liouville-féle $\lambda(n) = (-1)^{\Omega(n)}$** függvény teljesen multiplikatív!).

**2. Tétel (Mit számol a $2^{\omega(n)}$ függvény?):** *Minden $n \in \mathbb{N}^+$ esetén:*
1. $2^{\omega(n)} = \sum_{d \mid n} |\mu(d)|$ *(az $n$ négyzetmentes pozitív osztóinak száma)*;
2. $2^{\omega(n)}$ *megegyezik az olyan $(a, b) \in \mathbb{N}^+ \times \mathbb{N}^+$ rendezett számpárok számával, amelyekre $a b = n$ és $\operatorname{lnko}(a, b) = 1$ (unitér osztópárok)!*

**Bizonyítás:**
Ha $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ ($k = \omega(n)$), akkor:
1. Egy $d \mid n$ osztó pontosan akkor négyzetmentes ($|\mu(d)| = 1$), ha minden $p_i$ prímtényező kitevője $d$-ben $0$ vagy $1$. Mivel a $k = \omega(n)$ darab prím mindegyikéről egymástól függetlenül $2$-féleképpen dönthetünk (benne van-e $d$-ben vagy sem), a négyzetmentes osztók száma pontosan $2^k = 2^{\omega(n)}$.
2. Ha $a b = n$ és $\operatorname{lnko}(a, b) = 1$, akkor egyetlen $p_i$ prím sem oszthatja egyszerre $a$-t és $b$-t is, ezért a teljes $p_i^{\alpha_i}$ prímhatványnak vagy teljes egészében $a$-ba, vagy teljes egészében $b$-be kell kerülnie ($2$ lehetőség minden $i = 1, \dots, k$-ra), ami ismét pontosan $2^k = 2^{\omega(n)}$ darab relatív prím osztópárt ad! $\blacksquare$
:::

---

## 5. feladat

A von Mangoldt-féle $\Lambda$ függvény definíciója a következő:
$$\Lambda(n) = \begin{cases} \log p, & \text{ha } n = p^\alpha, \text{ ahol } p \text{ prím és } \alpha \ge 1, \\ 0, & \text{különben.} \end{cases}$$
Igazoljuk, hogy $\Lambda$ nem additív.

**Megoldás.**

Az additivitás cáfolatához elegendő egyetlen olyan relatív prím $a, b \in \mathbb{N}^+$ számpárt ($\operatorname{lnko}(a, b) = 1$) mutatnunk, amelyre $\Lambda(ab) \neq \Lambda(a) + \Lambda(b)$.

- Válasszuk a két legkisebb prímszámot: legyen **$a = 2$** és **$b = 3$**. Mivel különböző prímek, relatív prímek egymáshoz: $\operatorname{lnko}(2, 3) = 1$.
- Számítsuk ki a függvényértékeket a definíció alapján:
  - $2 = 2^1$ prímhatvány ($p = 2, \alpha = 1$), ezért $\Lambda(2) = \log 2$.
  - $3 = 3^1$ prímhatvány ($p = 3, \alpha = 1$), ezért $\Lambda(3) = \log 3$.
  - A szorzatuk $ab = 2 \cdot 3 = 6$. A $6$ számnak két különböző prímosztója van ($2$ és $3$), tehát a **$6$ nem prímhatvány**! A definíció „különben” ága szerint ezért:
    $$\Lambda(6) = 0.$$
- Hasonlítsuk össze a két oldalt:
  $$\Lambda(2 \cdot 3) = \Lambda(6) = 0, \qquad \text{míg} \qquad \Lambda(2) + \Lambda(3) = \log 2 + \log 3 = \log 6 > 0.$$
  Mivel $0 \neq \log 6$, ezért $\Lambda(2 \cdot 3) \neq \Lambda(2) + \Lambda(3)$.

Tehát a von Mangoldt-féle $\Lambda$ függvény **nem additív** (és nem is multiplikatív, hiszen $\Lambda(1) = 0 \neq 1$). $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — miért vezették be a von Mangoldt-féle $\Lambda$ függvényt?**

A prímszámok eloszlásának vizsgálatakor a $\log n$ függvény teljesen additív: ha $n = \prod_{i=1}^k p_i^{\alpha_i}$, akkor
$$\log n = \sum_{i=1}^k \alpha_i \log p_i = \sum_{i=1}^k \underbrace{(\log p_i + \dots + \log p_i)}_{\alpha_i \text{ db}}.$$
A von Mangoldt-függvény pontosan úgy van megalkotva, hogy amikor összegezzük $n$ összes $d \mid n$ osztójára, minden $p_i \mid n$ prímhez az $n$-et osztó $p_i^1, p_i^2, \dots, p_i^{\alpha_i}$ prímhatványok mindegyike egy-egy $\log p_i$ tagot adjon (összesen $\alpha_i \log p_i$-t), míg az összetett (több különböző prímmel osztható) osztók $0$-t adjanak!
Így születik meg a 6. feladat (2) részében bizonyítandó fundamentális azonosság:
$$\sum_{d \mid n} \Lambda(d) = \log n \qquad \Longleftrightarrow \qquad \Lambda * \mathbf{1} = \log.$$
A Möbius-féle megfordítási formulával ebből azonnal adódik $\Lambda$ explicit kifejezése:
$$\Lambda = \log * \mu \qquad \Longleftrightarrow \qquad \Lambda(n) = \sum_{d \mid n} \mu(d) \log\left(\frac{n}{d}\right) = -\sum_{d \mid n} \mu(d) \log d$$
(mivel $\log(n/d) = \log n - \log d$, és $n > 1$-re $(\log n)\sum_{d \mid n} \mu(d) = 0$).
:::

---

## 6. feladat

Bizonyítsuk, hogy

(1) $\sum_{d \mid n} \mu(d) = \lfloor 1/n \rfloor$,

(2) (házi feladat) $\sum_{d \mid n} \Lambda(d) = \log n$.

**Megoldás.**

### (1) $\sum_{d \mid n} \mu(d) = \lfloor 1/n \rfloor = \varepsilon(n)$ bizonyítása

A jobb oldalon álló $\lfloor 1/n \rfloor$ kifejezés értéke $n = 1$-re $\lfloor 1/1 \rfloor = 1$, minden $n > 1$ pozitív egészre pedig $0 < 1/n < 1$ miatt $\lfloor 1/n \rfloor = 0$, vagyis ez éppen a $\varepsilon(n)$ Dirichlet-egységelem.
Két különböző (egy kombinatorikus-binomiális és egy multiplikativitási) bizonyítást is adunk:

**1. bizonyítás (a binomiális tétellel):**
- **Ha $n = 1$:** Az $1$ egyetlen pozitív osztója $d = 1$, így:
  $$\sum_{d \mid 1} \mu(d) = \mu(1) = 1 = \lfloor 1/1 \rfloor.$$
- **Ha $n > 1$:** Írjuk fel $n$ kanonikus prímfelbontását:
  $$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k} \qquad (k = \omega(n) \ge 1,\ \alpha_i \ge 1).$$
  A Möbius-függvény definíciója szerint $\mu(d) = 0$, valahányszor $d$-nek van négyzetes prímosztója ($p_i^2 \mid d$). Ezért az összegben kizárólag a **négyzetmentes** $d \mid n$ osztókat kell figyelembe vennünk!
  Egy négyzetmentes $d \mid n$ osztó a $\{p_1, p_2, \dots, p_k\}$ prímhalmaz valamely $j$ elemű részhalmazának szorzata ($0 \le j \le k$, ahol $j = 0$-hoz az üres szorzat, $d = 1$ tartozik):
  - Minden $j$ darab különböző prímből álló $d = p_{i_1} \cdots p_{i_j}$ osztóra $\mu(d) = (-1)^j$.
  - A $k$ darab prím közül $j$ darabot pontosan $\binom{k}{j}$-féleképpen választhatunk ki.
  Így az összeg $j = 0, 1, \dots, k$ szerint csoportosítva, majd a $(1 + x)^k = \sum_{j=0}^k \binom{k}{j} x^j$ binomiális tételt $x = -1$-re alkalmazva (mivel $k \ge 1$):
  $$\sum_{d \mid n} \mu(d) = \sum_{j=0}^k \binom{k}{j} (-1)^j = (1 - 1)^k = 0^k = 0 = \lfloor 1/n \rfloor. \quad \blacksquare$$

**2. bizonyítás (a multiplikativitás felhasználásával):**
A $\mu$ függvény multiplikatív ($\mu(1) = 1$, és ha $\operatorname{lnko}(a, b) = 1$, akkor $ab$ pontosan akkor négyzetmentes, ha $a$ és $b$ is az, és ekkor $\mu(ab) = (-1)^{\omega(a)+\omega(b)} = (-1)^{\omega(a)}(-1)^{\omega(b)} = \mu(a)\mu(b)$).
A 13. feladat (3) része szerint két multiplikatív függvény, $\mu$ és $\mathbf{1}$ konvolúciója, $F(n) = (\mu * \mathbf{1})(n) = \sum_{d \mid n} \mu(d)$ is **multiplikatív**!
Ezért $F(1) = 1$, és $n = \prod_{i=1}^k p_i^{\alpha_i} > 1$ értékét elég a $p^\alpha$ ($\alpha \ge 1$) prímhatványokon kiszámolni:
$$F(p^\alpha) = \sum_{d \mid p^\alpha} \mu(d) = \mu(1) + \mu(p) + \mu(p^2) + \dots + \mu(p^\alpha) = 1 + (-1) + 0 + \dots + 0 = 0.$$
Mivel minden $p_i^{\alpha_i}$ ($\alpha_i \ge 1$) prímhatványon $F(p_i^{\alpha_i}) = 0$, a multiplikativitás miatt minden $n > 1$-re:
$$F(n) = \prod_{i=1}^k F(p_i^{\alpha_i}) = \prod_{i=1}^k 0 = 0. \quad \blacksquare$$

---

### (2) (házi feladat) $\sum_{d \mid n} \Lambda(d) = \log n$ bizonyítása

- **Ha $n = 1$:** Az egyetlen osztó $d = 1$. Mivel az $1$ nem prímhatvány, $\Lambda(1) = 0$, a jobb oldal pedig $\log 1 = 0$, így $0 = 0$ teljesül.
- **Ha $n > 1$:** Írjuk fel $n$ kanonikus prímfelbontását:
  $$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k} \qquad (k \ge 1,\ \alpha_i \ge 1).$$
  Az $n$ pozitív osztói közül a $\Lambda(d)$ függvény definíció szerint **csak a $d = p_i^j$ prímhatványokon** vesz fel nem nulla értéket!
  Melyek azok a prímhatványok, amelyek osztói $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$-nek?
  Pontosan a
  $$d = p_i^j \qquad (i \in \{1, 2, \dots, k\},\quad j \in \{1, 2, \dots, \alpha_i\})$$
  alakú számok, és ezekre $\Lambda(p_i^j) = \log p_i$ (a $j$ kitevőtől függetlenül!).
  Minden egyéb osztóra ($d = 1$-re, valamint a legalább két különböző prímosztót tartalmazó osztókra) $\Lambda(d) = 0$.
  Így az összegben minden $p_i$ prímosztóhoz pontosan $\alpha_i$ darab ($j = 1, 2, \dots, \alpha_i$) egyenlő $\log p_i$ tag tartozik:
  $$\sum_{d \mid n} \Lambda(d) = \sum_{i=1}^k \sum_{j=1}^{\alpha_i} \Lambda(p_i^j) = \sum_{i=1}^k \sum_{j=1}^{\alpha_i} \log p_i = \sum_{i=1}^k \alpha_i \log p_i.$$
  Alkalmazzuk a logaritmus hatványra és szorzatra vonatkozó azonosságait ($c \log x = \log(x^c)$ és $\sum \log y_i = \log \prod y_i$):
  $$\sum_{i=1}^k \alpha_i \log p_i = \sum_{i=1}^k \log\big(p_i^{\alpha_i}\big) = \log\left(\prod_{i=1}^k p_i^{\alpha_i}\right) = \log n. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — a Möbius-függvény és a logikai szita (tartalmazás-kizárás elve), valamint a Legendre–Csebisev-képlet $n!$-ra.**

**1. Miért éppen $(-1)^k$ a Möbius-függvény értéke $k$ különböző prím szorzatán?**
A $\sum_{d \mid n} \mu(d) = \varepsilon(n)$ azonosság nem más, mint a **logikai szitaformula (tartalmazás-kizárás elve)** számelméleti alakja! Ha egy halmazban meg akarjuk számolni az $n = p_1^{\alpha_1}\cdots p_k^{\alpha_k}$ számhoz relatív prím elemeket (amelyek egyik $p_i$-vel sem oszthatók), akkor az összes elemből ($d = 1,\ \mu(1) = +1$) levonjuk az egyes $p_i$ prímekkel oszthatókat ($d = p_i,\ \mu(p_i) = -1$), visszaadjuk a páronkénti $p_i p_j$ szorzatokkal oszthatókat ($\mu(p_i p_j) = +1$), és így tovább! Egy elem, amelynek $\operatorname{lnko}$-ja $n$-nel $g > 1$, pontosan $\sum_{d \mid g} \mu(d) = 0$-szor kerül beszámításra, míg a relatív prím elemek ($g = 1$) pontosan $\mu(1) = 1$-szer!

**2. A $\sum_{d \mid m} \Lambda(d) = \log m$ azonosság alkalmazása $\log(n!)$-ra (Csebisev-azonosság):**
Összegezzük a 6/2. feladat azonosságát $m = 1, 2, \dots, n$-re:
$$\log(n!) = \sum_{m=1}^n \log m = \sum_{m=1}^n \sum_{d \mid m} \Lambda(d).$$
Cseréljük fel az összegzés sorrendjét! Egy adott $d \le n$ osztónak pontosan $\lfloor n/d \rfloor$ darab többszöröse van az $\{1, 2, \dots, n\}$ halmazban, így:
$$\log(n!) = \sum_{d=1}^n \Lambda(d) \left\lfloor \frac{n}{d} \right\rfloor = \sum_{p \le n} \log p \sum_{\alpha \ge 1} \left\lfloor \frac{n}{p^\alpha} \right\rfloor.$$
Ez egyetlen csapásra bebizonyítja a híres **Legendre-képletet**, miszerint az $n!$ prímfelbontásában bármely $p$ prím kitevője $v_p(n!) = \sum_{\alpha \ge 1} \lfloor n / p^\alpha \rfloor$!
:::

---

## 7. feladat

Melyek azok a pozitív egész számok, amelyeknek pontosan 3 pozitív osztójuk van?

**Megoldás.**

**A keresett számok pontosan a prímszámok négyzetei: $n = p^2$ ($p$ prímszám), azaz $4, 9, 25, 49, 121, 169, \dots$.**

**Részletes levezetés:**
Legyen $n \in \mathbb{N}^+$ ($n > 1$, hiszen $d(1) = 1 \neq 3$) kanonikus prímfelbontása:
$$n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k} \qquad (k \ge 1,\ \alpha_1, \dots, \alpha_k \ge 1).$$
A pozitív osztók számának képlete szerint:
$$d(n) = (\alpha_1 + 1)(\alpha_2 + 1)\cdots(\alpha_k + 1) = 3.$$
Mivel minden $\alpha_i \ge 1$, a szorzat minden egyes $(\alpha_i + 1)$ tényezője legalább $2$-vel egyenlő egész szám ($\alpha_i + 1 \ge 2$).
A $3$ azonban **prímszám**, így $2$-nél nem kisebb pozitív egészek szorzataként kizárólag **egytényezős** szorzatként állhat elő:
$$k = 1 \qquad \text{és} \qquad \alpha_1 + 1 = 3 \implies \alpha_1 = 2.$$
Tehát az $n$ számnak egyetlen prímosztója van ($p_1 = p$), és annak kitevője $2$:
$$\mathbf{n = p^2} \qquad (p \text{ prímszám}).$$
*Ellenőrzés:* Egy $p^2$ ($p$ prím) alakú szám pozitív osztói $1, p, p^2$, ami valóban pontosan $3$ darab osztó. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az osztók számának képlete ($d(n)$) és nevezetes osztószám-osztályozások.**

**1. Tétel (Az osztók számának képlete):** *Ha $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ egy $n > 1$ pozitív egész kanonikus prímfelbontása, akkor pozitív osztóinak száma:*
$$d(n) = (\alpha_1 + 1)(\alpha_2 + 1)\cdots(\alpha_k + 1).$$

**Bizonyítás:**
A számelmélet alaptétele szerint egy $t \in \mathbb{N}^+$ szám pontosan akkor osztója $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$-nek, ha $t$ prímosztói csak a $p_1, \dots, p_k$ prímek közül kerülnek ki, és kitevőik nem haladják meg az $n$-beli kitevőket, vagyis ha $t$ egyértelműen felírható
$$t = p_1^{\beta_1} p_2^{\beta_2} \cdots p_k^{\beta_k} \qquad \text{alakban, ahol} \qquad 0 \le \beta_i \le \alpha_i \quad (i = 1, 2, \dots, k).$$
A $t$ osztók tehát bijektív megfeleltetésben állnak a $(\beta_1, \beta_2, \dots, \beta_k)$ kitevő-$k$-asokkal. Mivel $\beta_i \in \{0, 1, 2, \dots, \alpha_i\}$ egymástól függetlenül $(\alpha_i + 1)$-féle értéket vehet fel, a szorzási szabály szerint az összes választási lehetőség száma $\prod_{i=1}^k (\alpha_i + 1)$. $\blacksquare$

**2. Fontos következmények (Osztályozás $d(n)$ alapján):**
- $d(n) = 1 \iff n = 1$.
- $d(n) = 2 \iff n = p$ prímszám.
- Általában, ha $q$ prímszám, akkor $d(n) = q \iff n = p^{q-1}$ valamely $p$ prímszámra (a 7. feladat a $q = 3$ eset).
- **$d(n)$ páratlan $\iff n$ négyzetszám!** *Bizonyítás:* A $(\alpha_1 + 1)\cdots(\alpha_k + 1)$ szorzat pontosan akkor páratlan, ha minden egyes tényezője páratlan ($\alpha_i + 1$ páratlan), ami pontosan akkor teljesül, ha minden $\alpha_i$ kitevő **páros** ($\alpha_i = 2\gamma_i$), vagyis ha $n = \left(\prod p_i^{\gamma_i}\right)^2$ négyzetszám! $\blacksquare$
:::

---

## 8. feladat

Jelölje $d(n)$ az $n$ pozitív egész szám osztóinak számát. Lássuk be, hogy minden $n \ge 1$ esetén fennáll a $d(n) \le 2\sqrt{n}$ egyenlőtlenség.

**Megoldás.**

**Bizonyítás (az osztók komplementer párba állításával):**
Állítsuk párba az $n$ pozitív egész szám pozitív osztóit! Ha $d \mid n$, akkor a komplementer osztó, $d' = \frac{n}{d}$ szintén pozitív egész osztója $n$-nek, és szorzatuk $d \cdot d' = n$.
Vizsgáljuk meg bármely ilyen $\{d, d'\}$ osztópár két elemének nagyságát:
- Nem lehet mindkét elem szigorúan nagyobb, mint $\sqrt{n}$, hiszen ha $d > \sqrt{n}$ és $d' > \sqrt{n}$ lenne, akkor a szorzatukra $d \cdot d' > \sqrt{n} \cdot \sqrt{n} = n$ állna fenn, ami ellentmond a $d \cdot d' = n$ egyenlőségnek!
- Tehát minden $\{d, n/d\}$ osztópárban a két osztó közül a kisebbik (vagy egyenlőség esetén mindkettő) legfeljebb $\sqrt{n}$:
  $$\min\left(d, \frac{n}{d}\right) \le \sqrt{n}.$$
- Más szóval az $n$ pozitív osztói két részhalmazra oszthatók:
  $$D_{\le} = \{d \mid n : 1 \le d \le \sqrt{n}\} \qquad \text{és} \qquad D_{\ge} = \{d' \mid n : \sqrt{n} \le d' \le n\},$$
  és a $d \mapsto \frac{n}{d}$ leképezés bijekció a $D_{\le}$ és $D_{\ge}$ halmazok között, így $|D_{\le}| = |D_{\ge}|$, és minden osztó szerepel a két halmaz valamelyikében:
  $$d(n) \le |D_{\le}| + |D_{\ge}| = 2 \cdot |D_{\le}|.$$
- Hány elemű lehet a $D_{\le}$ halmaz? Mivel $D_{\le}$ elemei az $[1, \sqrt{n}]$ intervallumba eső pozitív egész számok közül kerülnek ki, és $[1, \sqrt{n}]$-ben összesen $\lfloor\sqrt{n}\rfloor \le \sqrt{n}$ darab pozitív egész szám van:
  $$|D_{\le}| \le \lfloor\sqrt{n}\rfloor \le \sqrt{n}.$$
Ezt behelyettesítve kapjuk:
$$d(n) \le 2 |D_{\le}| \le 2\lfloor\sqrt{n}\rfloor \le \mathbf{2\sqrt{n}}. \quad \blacksquare$$

*(Mikor áll fenn egyenlőség a $d(n) \le 2\sqrt{n}$ becslésben? Ha $n$ négyzetszám, a $d = \sqrt{n}$ osztó önmagának a párja, így $d(n) = 2|D_{\le}| - 1 < 2\sqrt{n}$; ha $n$ nem négyzetszám, akkor $\lfloor\sqrt{n}\rfloor < \sqrt{n}$, így $d(n) \le 2\lfloor\sqrt{n}\rfloor < 2\sqrt{n}$. Tehát a szigorú $d(n) < 2\sqrt{n}$ egyenlőtlenség is minden $n \ge 1$-re teljesül!)*

::: elmelet
**Elméleti háttér és bizonyítás — az osztópárosítás következményei és a $d(n)$ függvény aszimptotikus növekedése.**

**1. Az osztópárosítás három alapvető következménye:**
1. *Prímtesztelés $\sqrt{n}$-ig:* Ha $n > 1$ összetett szám, akkor van valódi osztópárja ($1 < d \le n/d < n$), amelynek kisebbik eleme $d \le \sqrt{n}$, így $n$ legkisebb prímosztója is $\le \sqrt{n}$. Ezért egy $n$ szám prímségének eldöntéséhez (és az Eratoszthenészi szitához) elég a $\le \sqrt{n}$ prímszámokkal való oszthatóságot ellenőrizni!
2. *Négyzetszámok és páratlan osztószám:* Az $t \mapsto n/t$ involúció az $n$ osztóit kételemű $\{t, n/t\}$ párokba állítja, kivéve a fixpontot ($t = n/t \iff t^2 = n \iff t = \sqrt{n}$). Fixpont tehát pontosan akkor létezik, ha $n$ négyzetszám, amiből prímtényezős felbontás nélkül is azonnal látszik, hogy **$d(n)$ pontosan akkor páratlan, ha $n$ négyzetszám**!

**2. Milyen gyorsan nő valójában a $d(n)$ függvény? ($d(n) = o(n^\varepsilon)$):**
A $2\sqrt{n} = 2n^{1/2}$ felső becslés elemi, de nagy $n$-ekre rendkívül bő: valójában **bármely tetszőlegesen kicsi $\varepsilon > 0$ kitevőre** igaz, hogy $\lim_{n \to \infty} \frac{d(n)}{n^\varepsilon} = 0$!
*Bizonyítás vázlata:* Írjuk fel a $\frac{d(n)}{n^\varepsilon} = \prod_{i=1}^k \frac{\alpha_i + 1}{p_i^{\varepsilon \alpha_i}}$ hányadost.
- Azokra a $p_i > 2^{1/\varepsilon}$ nagy prímekre, amelyekre $p_i^\varepsilon > 2$, minden $\alpha_i \ge 1$-re $\frac{\alpha_i + 1}{p_i^{\varepsilon \alpha_i}} < \frac{\alpha_i + 1}{2^{\alpha_i}} \le 1$.
- A véges sok $p_i \le 2^{1/\varepsilon}$ kis prímre pedig a $\frac{\alpha + 1}{p_i^{\varepsilon \alpha}}$ sorozat $\alpha \to \infty$ esetén $0$-hoz tart, így felülről korlátos egy $C(\varepsilon)$ konstanssal. $\blacksquare$
:::

---

## 9. feladat

Igazoljuk, hogy $\prod_{t \mid n} t = n^{d(n)/2}$.

**Megoldás.**

**Bizonyítás:**
Jelölje $P$ az $n$ pozitív egész szám összes pozitív osztójának szorzatát:
$$P = \prod_{t \mid n} t.$$
Amikor a $t$ változó végigfut $n$ összes pozitív osztóján (növekvő sorrendben: $1 = t_1 < t_2 < \dots < t_{d(n)} = n$), akkor a komplementer osztó, $t' = \frac{n}{t}$ szintén pontosan egyszer fut végig $n$ összes pozitív osztóján (csökkenő sorrendben: $n = \frac{n}{t_1} > \frac{n}{t_2} > \dots > \frac{n}{t_{d(n)}} = 1$).
Ezért a szorzat tényezőinek sorrendjét megfordítva felírhatjuk $P$-t a következő alakban is:
$$P = \prod_{t \mid n} \frac{n}{t}.$$
Szorozzuk össze a két egyenlőséget, és egyesítsük a két szorzatot közös $\prod_{t \mid n}$ jel alatt:
$$P^2 = \left(\prod_{t \mid n} t\right) \cdot \left(\prod_{t \mid n} \frac{n}{t}\right) = \prod_{t \mid n} \left(t \cdot \frac{n}{t}\right) = \prod_{t \mid n} n.$$
A jobb oldali szorzatban minden egyes $t \mid n$ osztóhoz egy-egy $n$ tényező tartozik. Mivel az $n$ pozitív osztóinak száma definíció szerint $d(n)$, a szorzatban pontosan $d(n)$ darab $n$ tényezőt szorzunk össze:
$$P^2 = \underbrace{n \cdot n \cdots n}_{d(n) \text{ db}} = n^{d(n)}.$$
Mivel $P > 0$ és $n > 0$, mindkét oldalból pozitív négyzetgyököt vonva:
$$P = \prod_{t \mid n} t = \big(n^{d(n)}\big)^{1/2} = \mathbf{n^{d(n)/2}}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — miért egész szám az $n^{d(n)/2}$ kifejezés akkor is, amikor $d(n)$ páratlan, és egy második bizonyítás prímtényezőkkel.**

**1. Miért nem ad soha irracionális gyököt a $d(n)/2$ törtkitevő?**
- Ha $n$ **nem négyzetszám**, akkor a 7. és 8. feladat elméleti háttere szerint az osztók száma, $d(n)$ **páros egész szám**, így a $k = \frac{d(n)}{2}$ kitevő egész szám, tehát $n^{d(n)/2} = n^k \in \mathbb{N}^+$.
- Ha $n$ **négyzetszám**, azaz $n = m^2$ ($m = \sqrt{n} \in \mathbb{N}^+$), akkor $d(n)$ páratlan, viszont az alapban lévő $n = m^2$ négyzetből gyököt vonva:
  $$n^{d(n)/2} = (m^2)^{d(n)/2} = m^{d(n)} \in \mathbb{N}^+,$$
  ami szintén egész szám!

**2. Alternatív bizonyítás a kanonikus prímfelbontásból:**
Legyen $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$. Mennyi a $p_1$ prím kitevője az összes $t = p_1^{\beta_1} \cdots p_k^{\beta_k}$ ($0 \le \beta_j \le \alpha_j$) osztó $\prod_{t \mid n} t$ szorzatában?
Amikor $\beta_1$ rögzített, a többi $(\beta_2, \dots, \beta_k)$ kitevő $\prod_{j=2}^k (\alpha_j + 1) = \frac{d(n)}{\alpha_1 + 1}$-féleképpen választható meg. Ezért $p_1$ teljes kitevője a szorzatban:
$$\frac{d(n)}{\alpha_1 + 1} \sum_{\beta_1 = 0}^{\alpha_1} \beta_1 = \frac{d(n)}{\alpha_1 + 1} \cdot \frac{\alpha_1(\alpha_1 + 1)}{2} = \alpha_1 \cdot \frac{d(n)}{2}.$$
Mivel ez minden $p_i$ prímosztóra igaz, $\prod_{t \mid n} t = \prod_{i=1}^k p_i^{\alpha_i d(n)/2} = \left(\prod_{i=1}^k p_i^{\alpha_i}\right)^{d(n)/2} = n^{d(n)/2}$. $\blacksquare$
:::

---

## 10. feladat

Oldjuk meg a $\sigma(x) = x + 7$ egyenletet a pozitív egész számok halmazán.

**Megoldás.**

**Az egyenlet egyetlen megoldása: $x = 8$.**

**Részletes levezetés:**
A $\sigma(x)$ függvény az $x$ pozitív egész szám összes pozitív osztójának összege.
Vonjuk ki mindkét oldalból magát az $x$ számot (amely mindig osztója önmagának):
$$\sigma(x) - x = \sum_{\substack{d \mid x \\ 1 \le d < x}} d = 7.$$
Ez azt jelenti, hogy **$x$ önmagánál kisebb pozitív osztóinak (valódi osztóinak és az $1$-nek) az összege pontosan $7$**.

Vizsgáljuk meg a lehetséges eseteket:
1. **$x = 1$:** Az $1$-nek nincs önmagánál kisebb pozitív osztója ($\sigma(1) - 1 = 0 \neq 7$), nem megoldás.
2. **$x = p$ prímszám:** Egy prímszám egyetlen önmagánál kisebb pozitív osztója az $1$, így $\sigma(p) - p = 1 \neq 7$, egyetlen prímszám sem megoldás.
3. **$x$ összetett szám:**
   Mivel $x > 1$, az $1$ mindig osztója $x$-nek, így a többi (valódi: $1 < d < x$) osztó összege:
   $$\sum_{\substack{d \mid x \\ 1 < d < x}} d = 7 - 1 = 6.$$
   Ebből azonnal következik, hogy **$x$ egyetlen valódi osztója sem lehet nagyobb $6$-nál**!
   - Ha $x$-nek csak **egyetlen** $1 < d < x$ valódi osztója van, akkor egyrészt ennek az egyetlen valódi osztónak $d = 6$-nak kell lennie, másrészt egy számnak pontosan akkor van egyetlen valódi osztója (azaz összesen $3$ osztója: $1, d, x$), ha a 7. feladat szerint prímszám négyzete ($d$ prím és $x = d^2$). Azonban $d = 6$ nem prím (ha $6 \mid x$, akkor $2 \mid x$ és $3 \mid x$ is valódi osztók!), így ez az eset lehetetlen.
   - Tehát $x$-nek **legalább két különböző** valódi osztója van az $\{2, 3, 4, 5\}$ halmazból, amelyek összege $6$:
     Két vagy több különböző, $\{2, 3, 4, 5\}$-beli szám összege kizárólag egyetlen módon lehet $6$:
     $$\mathbf{2 + 4 = 6}.$$
   Tehát $x$ valódi osztói pontosan a $2$ és a $4$ (összes pozitív osztója pedig $1, 2, 4, x$), amiből azonnal adódik, hogy **$x = 8 = 2^3$**.

*Ellenőrzés:* $x = 8$ pozitív osztói $1, 2, 4, 8$, összegük $\sigma(8) = 1 + 2 + 4 + 8 = 15 = 8 + 7$. ✓

::: elmelet
**Elméleti háttér és bizonyítás — az osztóösszeg-függvény ($\sigma(n)$) kanonikus képlete.**

**Tétel:** *Az $\sigma(n) = \sum_{d \mid n} d$ osztóösszeg-függvény multiplikatív, és ha $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ az $n > 1$ kanonikus prímfelbontása, akkor:*
$$\sigma(n) = \prod_{i=1}^k \left(1 + p_i + p_i^2 + \dots + p_i^{\alpha_i}\right) = \prod_{i=1}^k \frac{p_i^{\alpha_i + 1} - 1}{p_i - 1}.$$

**Bizonyítás:**
1. *Közvetlen algebrai bizonyítás (a szorzat kibontásával):*
   Ha a $\prod_{i=1}^k (1 + p_i + p_i^2 + \dots + p_i^{\alpha_i})$ szorzatban a disztributivitás szerint minden zárójelből kiválasztunk egy-egy $p_i^{\beta_i}$ ($0 \le \beta_i \le \alpha_i$) tagot és összeszorozzuk őket, akkor a számelmélet alaptétele szerint pontosan egyszer kapjuk meg $n$ minden egyes $d = p_1^{\beta_1} \cdots p_k^{\beta_k}$ pozitív osztóját! Tehát a szorzat összege éppen $\sum_{d \mid n} d = \sigma(n)$.
2. *Bizonyítás Dirichlet-konvolúcióval:*
   Mivel $\sigma = I * \mathbf{1}$ két multiplikatív függvény ($I(n) = n$ és $\mathbf{1}(n) = 1$) Dirichlet-konvolúciója, a 13/3. feladat szerint $\sigma$ is multiplikatív. Egy $p^\alpha$ prímhatvány pozitív osztói $1, p, p^2, \dots, p^\alpha$, amelyek egy $q = p$ hányadosú mértani sorozatot alkotnak, így összegük:
   $$\sigma(p^\alpha) = 1 + p + p^2 + \dots + p^\alpha = \frac{p^{\alpha + 1} - 1}{p - 1}.$$
   A multiplikativitás miatt $\sigma(n) = \prod_{i=1}^k \sigma(p_i^{\alpha_i}) = \prod_{i=1}^k \frac{p_i^{\alpha_i + 1} - 1}{p_i - 1}$. $\blacksquare$
:::

---

## 11. feladat

Keressük meg az összes olyan pozitív egész $x$ számot, amelyre $\varphi(x) = x - 1$ teljesül.

**Megoldás.**

**Az egyenlet megoldásai pontosan a prímszámok: $x = p$ ($p$ prím).**

**Részletes levezetés:**
Az Euler-féle $\varphi(x)$ függvény definíció szerint az $\{1, 2, \dots, x\}$ halmaz azon $k$ elemeinek a száma, amelyek relatív prímek $x$-hez ($\operatorname{lnko}(k, x) = 1$).
1. **Vizsgáljuk az $x = 1$ esetet:**
   $\varphi(1) = 1$ (mivel $\operatorname{lnko}(1, 1) = 1$), míg a jobb oldal $x - 1 = 1 - 1 = 0$. Mivel $1 \neq 0$, az $x = 1$ **nem megoldás**.
2. **Vizsgáljuk az $x > 1$ eseteket:**
   - Mivel $x > 1$, maga a $k = x$ elem soha nem relatív prím $x$-hez, hiszen $\operatorname{lnko}(x, x) = x > 1$.
   - Ezért a relatív prím elemek csak az $\{1, 2, \dots, x - 1\}$ halmaz $x - 1$ darab eleméből kerülhetnek ki, így minden $x > 1$-re:
     $$\varphi(x) \le x - 1.$$
   - Mikor áll fenn a $\varphi(x) = x - 1$ egyenlőség?
     **Pontosan akkor, ha az $\{1, 2, \dots, x - 1\}$ halmaz MIND az $x - 1$ darab eleme relatív prím $x$-hez!**
   - Ha $x$ **prímszám**, akkor $1$-en és $x$-en kívül nincs más pozitív osztója, így minden $1 \le k \le x - 1$ számra $\operatorname{lnko}(k, x) = 1$, tehát $\varphi(x) = x - 1$ teljesül.
   - Ha $x > 1$ **összetett szám**, akkor létezik legalább egy olyan $d$ valódi osztója, amelyre $1 < d < x$. Ez a $d$ elem benne van az $\{1, 2, \dots, x - 1\}$ halmazban, de $\operatorname{lnko}(d, x) = d > 1$, így $d$ sem relatív prím $x$-hez! Tehát az $x$-en kívül a $d$ is kiesik, vagyis minden összetett $x$ számra $\varphi(x) \le x - 2 < x - 1$.

Következésképpen $\varphi(x) = x - 1$ pontosan akkor teljesül, ha **$x$ prímszám**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az Euler-féle $\varphi(n)$ függvény multiplikativitása és kanonikus képlete.**

**Tétel:** *Az Euler-féle $\varphi(n)$ függvény multiplikatív, és bármely $n = p_1^{\alpha_1} p_2^{\alpha_2} \cdots p_k^{\alpha_k}$ ($n \ge 1$) pozitív egész számra:*
$$\varphi(n) = \prod_{i=1}^k \left(p_i^{\alpha_i} - p_i^{\alpha_i - 1}\right) = \prod_{i=1}^k p_i^{\alpha_i - 1}(p_i - 1) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right).$$

**Bizonyítás:**
1. *Érték prímhatványokon ($\varphi(p^\alpha) = p^\alpha - p^{\alpha-1}$):*
   Egy $1 \le m \le p^\alpha$ egész szám pontosan akkor **nem** relatív prím a $p^\alpha$ prímhatványhoz ($\operatorname{lnko}(m, p^\alpha) > 1$), ha osztható az egyetlen $p$ prímosztóval: $p \mid m$.
   Az $\{1, 2, \dots, p^\alpha\}$ halmazban a $p$-vel osztható számok a $1\cdot p,\ 2\cdot p,\ 3\cdot p,\ \dots,\ p^{\alpha-1}\cdot p$, amelyek száma pontosan $p^{\alpha-1}$.
   Így a megmaradó (a $p^\alpha$-hoz relatív prím) számok száma:
   $$\varphi(p^\alpha) = p^\alpha - p^{\alpha-1} = p^{\alpha-1}(p - 1) = p^\alpha\left(1 - \frac{1}{p}\right).$$
2. *A $\varphi$ függvény multiplikativitása (a kínai maradéktétellel):*
   Legyen $\operatorname{lnko}(a, b) = 1$. A kínai maradéktétel szerint az $x \bmod ab \mapsto (x \bmod a,\ x \bmod b)$ leképezés gyűrűizomorfizmus a $\mathbb{Z}_{ab}$ és a $\mathbb{Z}_a \times \mathbb{Z}_b$ gyűrűk között. Egy $x$ maradékosztály pontosan akkor relatív prím $ab$-hez (egység $\mathbb{Z}_{ab}$-ben), ha relatív prím $a$-hoz ÉS relatív prím $b$-hez is (azaz egység $\mathbb{Z}_a$-ban és $\mathbb{Z}_b$-ben is). Így a redukált maradékosztályok között is bijekció áll fenn:
   $$\mathbb{Z}_{ab}^\times \cong \mathbb{Z}_a^\times \times \mathbb{Z}_b^\times \implies \varphi(ab) = |\mathbb{Z}_{ab}^\times| = |\mathbb{Z}_a^\times| \cdot |\mathbb{Z}_b^\times| = \varphi(a)\varphi(b).$$
3. *A kanonikus képlet:* Az 1. és 2. pontot összekapcsolva:
   $$\varphi(n) = \prod_{i=1}^k \varphi(p_i^{\alpha_i}) = \prod_{i=1}^k p_i^{\alpha_i}\left(1 - \frac{1}{p_i}\right) = n \prod_{p \mid n} \left(1 - \frac{1}{p}\right). \quad \blacksquare$$
:::

---

## 12. feladat

Keressük meg azt a pozitív egész $n$ számot, amelyre teljesül, hogy az osztóinak száma $d(n) = 6$, az osztóinak összege pedig $\sigma(n) = 28$.

**Megoldás.**

**A keresett pozitív egész szám: $n = 12$.**

**Részletes levezetés:**
Legyen $n = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ a keresett szám kanonikus prímfelbontása.
Először használjuk fel a $d(n) = (\alpha_1 + 1)\cdots(\alpha_k + 1) = 6$ feltételt!
Mivel minden $\alpha_i + 1 \ge 2$, a $6$ számot $2$-nél nem kisebb egész tényezők szorzatára csak kétféleképpen bonthatjuk fel: $6 = 6$ (egyetlen prímosztó, $\alpha_1 = 5$) vagy $6 = 3 \cdot 2$ (két különböző prímosztó, $\alpha_1 = 2$ és $\alpha_2 = 1$). Vizsgáljuk meg mindkét esetet!

### 1. eset: $n = p^5$ (ahol $p$ prímszám)
Ekkor az osztók összege:
$$\sigma(n) = \sigma(p^5) = 1 + p + p^2 + p^3 + p^4 + p^5.$$
Mivel a legkisebb prímszám a $p = 2$, és az összeg szigorúan monoton nő $p$-ben:
$$\sigma(p^5) \ge \sigma(2^5) = 1 + 2 + 4 + 8 + 16 + 32 = 63 > 28.$$
Tehát ebben az esetben nincs megoldás.

### 2. eset: $n = p^2 q$ (ahol $p$ és $q$ különböző prímszámok)
Mivel $\operatorname{lnko}(p^2, q) = 1$ és a $\sigma$ függvény multiplikatív:
$$\sigma(n) = \sigma(p^2) \cdot \sigma(q) = (1 + p + p^2)(1 + q) = 28.$$
Mivel $p \ge 2$ prímszám, az első tényezőre $1 + p + p^2 \ge 1 + 2 + 4 = 7$, és $(1 + p + p^2)$ osztója kell legyen a $28$-nak.
A $28$ pozitív osztói közül azok, amelyek $\ge 7$: a $7$, a $14$ és a $28$. Vizsgáljuk meg őket:
- **Ha $1 + p + p^2 = 7$:** Ekkor $p^2 + p - 6 = (p - 2)(p + 3) = 0$, amelynek egyetlen pozitív megoldása a **$p = 2$** prímszám!
  Ekkor a másik tényezőre:
  $$1 + q = \frac{28}{7} = 4 \implies \mathbf{q = 3}.$$
  Mivel $p = 2$ és $q = 3$ valóban különböző prímszámok, ez megoldást ad:
  $$\mathbf{n = p^2 q = 2^2 \cdot 3 = 12}.$$
- **Ha $1 + p + p^2 = 14$:** Ekkor $p(p + 1) = 13$, amelynek nincs egész megoldása ($3 \cdot 4 = 12 < 13 < 20 = 4 \cdot 5$).
- **Ha $1 + p + p^2 = 28$:** Ekkor $1 + q = 1 \implies q = 0$, ami nem prím (és $p(p+1) = 27$-nek sincs egész megoldása).

*Ellenőrzés:* $n = 12$ pozitív osztói $1, 2, 3, 4, 6, 12$: számuk $d(12) = 6$, összegük $\sigma(12) = 1 + 2 + 3 + 4 + 6 + 12 = 28$. ✓

::: elmelet
**Elméleti háttér — miért érdemes mindig a $d(n)$ feltétellel kezdeni az ilyen egyenletrendszereket?**

Ha egy feladatban egyszerre szerepel $d(n)$ és $\sigma(n)$ (vagy $\varphi(n)$), mindig a **$d(n) = (\alpha_1 + 1)\cdots(\alpha_k + 1)$** egyenletből kell kiindulni!
*Miért?* Mert $d(n)$ kizárólag a prímfelbontás **kitevőitől** ($\alpha_1, \dots, \alpha_k$) és a prímosztók **számától** ($k$) függ, maguktól a $p_i$ prímszámoktól nem! Ezért egy konkrét $d(n) = M$ érték (az $M$ szám szorzattá bontásain keresztül) azonnal véges sok (legtöbbször 1–3 darab) lehetséges alakot enged meg $n$ kanonikus prímfelbontására. Ha már tudjuk az alakot (itt $p^5$ vagy $p^2 q$), a $\sigma(n)$ vagy $\varphi(n)$ multiplikatív szorzatképlete egyetlen konkrét diofantoszi szorzategyenletre redukálódik.
:::

---

## 13. feladat

Legyenek $f, g$ számelméleti függvények. Az $(f * g)(n) = \sum_{d \mid n} f(d)g(n/d)$ képlettel megadott számelméleti függvény az $f$ és $g$ Dirichlet-konvolúciója. Igazoljuk a következőket:

(1) $f * g = g * f$,

(2) $(f * g) * h = f * (g * h)$,

(3) Ha $f$ és $g$ multiplikatívak, akkor $f * g$ multiplikatív,

ahol $f, g, h$ tetszőleges számelméleti függvények.

**Megoldás.**

### (1) Kommutativitás: $f * g = g * f$
Tetszőleges $n \in \mathbb{N}^+$ pozitív egészre a definíció szerint:
$$(f * g)(n) = \sum_{d \mid n} f(d) g\left(\frac{n}{d}\right).$$
Vezessük be a $k = \frac{n}{d}$ új összegzési indexet! Amikor $d$ pontosan egyszer végigfut $n$ pozitív osztóin, a komplementer $k = \frac{n}{d}$ osztó is pontosan egyszer fut végig $n$ összes pozitív osztóján, és $d = \frac{n}{k}$. Így:
$$(f * g)(n) = \sum_{k \mid n} f\left(\frac{n}{k}\right) g(k) = \sum_{k \mid n} g(k) f\left(\frac{n}{k}\right) = (g * f)(n).$$
*(Szimmetrikus alakban: $(f * g)(n) = \sum_{ab = n} f(a)g(b) = \sum_{ba = n} g(b)f(a) = (g * f)(n)$.)*

---

### (2) Asszociativitás: $(f * g) * h = f * (g * h)$
Írjuk fel a konvolúciót a szimmetrikus $(u * v)(n) = \sum_{ab = n} u(a)v(b)$ alakban (ahol az összegzés az összes olyan $(a, b) \in (\mathbb{N}^+)^2$ rendezett párra történik, amelyre $ab = n$).
- A bal oldal értéke az $n$ helyen:
  $$\big((f * g) * h\big)(n) = \sum_{d c = n} (f * g)(d)\, h(c) = \sum_{d c = n} \left(\sum_{a b = d} f(a)g(b)\right) h(c) = \sum_{a b c = n} f(a)g(b)h(c),$$
  ahol az utolsó összeg az összes olyan $(a, b, c) \in (\mathbb{N}^+)^3$ rendezett számhármasra fut, amelyre $a b c = n$.
- A jobb oldal értéke az $n$ helyen:
  $$\big(f * (g * h)\big)(n) = \sum_{a m = n} f(a)\, (g * h)(m) = \sum_{a m = n} f(a) \left(\sum_{b c = m} g(b)h(c)\right) = \sum_{a b c = n} f(a)g(b)h(c).$$
Mivel mindkét oldal ugyanazzal a $\sum_{abc = n} f(a)g(b)h(c)$ hármas összeggel egyenlő minden $n \in \mathbb{N}^+$-ra, a Dirichlet-konvolúció asszociatív.

---

### (3) Multiplikativitás megőrzése: ha $f, g$ multiplikatív, akkor $f * g$ is multiplikatív
Tegyük fel, hogy $f$ és $g$ multiplikatívak.
1. **Az $n = 1$ helyen:**
   $$(f * g)(1) = \sum_{d \mid 1} f(d) g\left(\frac{1}{d}\right) = f(1)g(1) = 1 \cdot 1 = 1.$$
2. **Tetszőleges $\operatorname{lnko}(a, b) = 1$ relatív prím számpárra:**
   Mivel $\operatorname{lnko}(a, b) = 1$, az $ab$ szorzat bármely $d \mid ab$ pozitív osztója **egyértelműen** bomlik fel
   $$d = d_1 d_2 \qquad \text{alakban, ahol} \qquad d_1 \mid a \quad \text{és} \quad d_2 \mid b$$
   (konkrétan $d_1 = \operatorname{lnko}(d, a)$ és $d_2 = \operatorname{lnko}(d, b)$).
   Továbbá mivel $d_1 \mid a$, $\frac{a}{d_1} \mid a$ és $d_2 \mid b$, $\frac{b}{d_2} \mid b$, az $\operatorname{lnko}(a, b) = 1$ feltételből következik, hogy:
   $$\operatorname{lnko}(d_1, d_2) = 1 \qquad \text{és} \qquad \operatorname{lnko}\left(\frac{a}{d_1}, \frac{b}{d_2}\right) = 1.$$
   Így $f$ és $g$ multiplikativitását alkalmazhatjuk a $d = d_1 d_2$ és az $\frac{ab}{d} = \frac{a}{d_1} \cdot \frac{b}{d_2}$ szorzatokra:
   $$f(d) = f(d_1 d_2) = f(d_1)f(d_2) \qquad \text{és} \qquad g\left(\frac{ab}{d}\right) = g\left(\frac{a}{d_1}\cdot\frac{b}{d_2}\right) = g\left(\frac{a}{d_1}\right) g\left(\frac{b}{d_2}\right).$$
   Behelyettesítve ezt a konvolúciós összegbe, a $d \mid ab$ szerinti szummázás átalakul a $d_1 \mid a$ és $d_2 \mid b$ szerinti független kettős összeggé, amely két külön összeg szorzatára bontható szét:
   $$\begin{aligned}
   (f * g)(ab) &= \sum_{d \mid ab} f(d) g\left(\frac{ab}{d}\right) = \sum_{\substack{d_1 \mid a \\ d_2 \mid b}} f(d_1)f(d_2) g\left(\frac{a}{d_1}\right) g\left(\frac{b}{d_2}\right) \\
   &= \left(\sum_{d_1 \mid a} f(d_1) g\left(\frac{a}{d_1}\right)\right) \cdot \left(\sum_{d_2 \mid b} f(d_2) g\left(\frac{b}{d_2}\right)\right) \\
   &= (f * g)(a) \cdot (f * g)(b).
   \end{aligned}$$
Tehát $f * g$ valóban multiplikatív. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a relatív prím számok szorzatának osztófelbontási lemmája és az összegzési függvények tétele.**

**1. Lemma (Relatív prím számok szorzatának osztói):** *Ha $\operatorname{lnko}(a, b) = 1$, akkor a $\Phi(d_1, d_2) = d_1 d_2$ leképezés **bijekció** az $a$ pozitív osztói és a $b$ pozitív osztói Descartes-szorzata, $\{d_1 : d_1 \mid a\} \times \{d_2 : d_2 \mid b\}$, valamint az $ab$ pozitív osztóinak $\{d : d \mid ab\}$ halmaza között.*
*Bizonyítás:*
- Ha $d_1 \mid a$ és $d_2 \mid b$, akkor nyilván $d_1 d_2 \mid ab$.
- *Injektivitás és szürjektivitás:* Mivel $\operatorname{lnko}(a, b) = 1$, az $a$ és a $b$ számoknak nincsenek közös prímosztóik: $a = \prod_{i=1}^r p_i^{\alpha_i}$ és $b = \prod_{j=1}^s q_j^{\beta_j}$, ahol $\{p_1, \dots, p_r\} \cap \{q_1, \dots, q_s\} = \emptyset$. Így $ab = \prod_{i=1}^r p_i^{\alpha_i} \prod_{j=1}^s q_j^{\beta_j}$ kanonikus prímfelbontás! A számelmélet alaptétele szerint $ab$ bármely $d$ osztója egyértelműen írható fel $d = \left(\prod_{i=1}^r p_i^{\gamma_i}\right) \left(\prod_{j=1}^s q_j^{\delta_j}\right) = d_1 d_2$ alakban ($0 \le \gamma_i \le \alpha_i,\ 0 \le \delta_j \le \beta_j$), ahol az első tényező $d_1 \mid a$, a második $d_2 \mid b$. $\blacksquare$

**2. Fontos következmény (Összegzési függvény multiplikativitása):**
Mivel a konstans $\mathbf{1}(n) = 1$ függvény multiplikatív, bármely multiplikatív $f$ függvényre az $F(n) = \sum_{d \mid n} f(d) = (f * \mathbf{1})(n)$ **összegzési függvény is multiplikatív**!
- Mivel $\mathbf{1}$ multiplikatív $\implies d = \mathbf{1} * \mathbf{1}$ azonnal multiplikatív!
- Mivel $I(n) = n$ multiplikatív $\implies \sigma = I * \mathbf{1}$ azonnal multiplikatív!
*(Vigyázat: két teljesen multiplikatív függvény Dirichlet-konvolúciója általában **nem** teljesen multiplikatív! Például $\mathbf{1}$ teljesen multiplikatív, de $d = \mathbf{1} * \mathbf{1}$-re $d(2 \cdot 2) = d(4) = 3 \neq d(2)d(2) = 2 \cdot 2 = 4$.)*
:::

---

## 14. feladat

Írjuk fel a Möbius-féle megfordítási formulát a Dirichlet-konvolúció segítségével.

**Megoldás.**

A klasszikus Möbius-féle megfordítási formula így szól: tetszőleges $f, g$ számelméleti függvényekre
$$g(n) = \sum_{d \mid n} f(d) \quad (\forall n \in \mathbb{N}^+) \quad \Longleftrightarrow \quad f(n) = \sum_{d \mid n} \mu(d) g\left(\frac{n}{d}\right) \quad (\forall n \in \mathbb{N}^+).$$

**Felírás és bizonyítás a Dirichlet-konvolúció nyelvére lefordítva:**
1. A bal oldali $\sum_{d \mid n} f(d) = \sum_{d \mid n} f(d)\cdot \mathbf{1}(n/d)$ összeg pontosan az $f$ és a konstans $\mathbf{1}$ függvény Dirichlet-konvolúciója:
   $$g = f * \mathbf{1}.$$
2. A jobb oldali $\sum_{d \mid n} \mu(d) g(n/d)$ összeg pontosan a $\mu$ és a $g$ függvény Dirichlet-konvolúciója:
   $$f = \mu * g = g * \mu.$$
3. A 6. feladat (1) részében bebizonyítottuk, hogy $\sum_{d \mid n} \mu(d) = \varepsilon(n)$, ami a konvolúció nyelvén azt jelenti, hogy a $\mathbf{1}$ és a $\mu$ függvények **egymás inverzei** a Dirichlet-gyűrűben:
   $$\mathbf{1} * \mu = \mu * \mathbf{1} = \varepsilon.$$
4. Ebből az ekvivalencia egyetlen soros gyűrűelméleti szorzással adódik:
   - Ha $g = f * \mathbf{1}$, akkor mindkét oldalt $\mu$-vel konvolválva (a 13. feladatbeli asszociativitást használva):
     $$g * \mu = (f * \mathbf{1}) * \mu = f * (\mathbf{1} * \mu) = f * \varepsilon = f.$$
   - Megfordítva, ha $f = g * \mu$, akkor mindkét oldalt $\mathbf{1}$-gyel konvolválva:
     $$f * \mathbf{1} = (g * \mu) * \mathbf{1} = g * (\mu * \mathbf{1}) = g * \varepsilon = g.$$

A Möbius-féle megfordítási formula tehát a Dirichlet-konvolúcióval felírva:
$$\mathbf{g = f * \mathbf{1} \iff f = g * \mu \quad (= \mu * g)}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — a Möbius-inverzió klasszikus (szummacserés) bizonyítása és következménye a multiplikativitásra.**

**1. Klasszikus bizonyítás kettős összeg átrendezésével:**
Tegyük fel, hogy $g(n) = \sum_{c \mid n} f(c)$ minden $n \ge 1$-re. Helyettesítsük be ezt a $\sum_{d \mid n} \mu(d) g(n/d)$ összegbe:
$$\sum_{d \mid n} \mu(d) g\left(\frac{n}{d}\right) = \sum_{d \mid n} \mu(d) \left(\sum_{c \mid \frac{n}{d}} f(c)\right).$$
Vegyük észre, hogy a $d \mid n$ és $c \mid \frac{n}{d}$ feltételek pontosan azt jelentik, hogy $c d \mid n$, ami ekvivalens azzal, hogy $c \mid n$ és $d \mid \frac{n}{c}$! Cseréljük fel a két szummázás sorrendjét (először $c \mid n$ szerint, majd azon belül $d \mid \frac{n}{c}$ szerint összegezve):
$$= \sum_{c \mid n} f(c) \left(\sum_{d \mid \frac{n}{c}} \mu(d)\right) = \sum_{c \mid n} f(c)\, \varepsilon\left(\frac{n}{c}\right).$$
Mivel $\varepsilon(n/c) = 1$ csak $n/c = 1 \iff c = n$ esetén, minden más $c < n$ osztóra pedig $0$, az egész összegből egyetlen tag marad: $f(n) \cdot 1 = f(n)$. $\blacksquare$

**2. Fontos következmény:** *Ha $g = f * \mathbf{1}$ (azaz $g(n) = \sum_{d \mid n} f(d)$), akkor $g$ **pontosan akkor** multiplikatív, ha $f$ multiplikatív!*
*Bizonyítás:* Ha $f$ multiplikatív, akkor $g = f * \mathbf{1}$ két multiplikatív függvény konvolúciójaként multiplikatív (13/3. feladat). Megfordítva: ha $g$ multiplikatív, akkor a Möbius-inverzió szerint $f = g * \mu$, és mivel $\mu$ is multiplikatív, $f$ is két multiplikatív függvény konvolúciója, tehát $f$ is multiplikatív! $\blacksquare$
:::

---

## 15. feladat

Igazoljuk, hogy tetszőleges $n$ pozitív egész számra $\varphi(n) = n \sum_{d \mid n} \frac{\mu(d)}{d}$ teljesül.

**Megoldás.**

**1. bizonyítás (a Gauss-féle $\sum_{d \mid n} \varphi(d) = n$ tételből és a Möbius-inverzióból):**
1. Gauss klasszikus tétele szerint bármely $n \in \mathbb{N}^+$ pozitív egész szám pozitív osztóinak $\varphi$-értékeit összeadva magát az $n$ számot kapjuk:
   $$\sum_{d \mid n} \varphi(d) = n \qquad (\forall n \in \mathbb{N}^+).$$
2. A Dirichlet-konvolúció jelölésével ez az azonosság:
   $$\varphi * \mathbf{1} = I,$$
   ahol $I(n) = n$ az identitásfüggvény.
3. Alkalmazzuk erre a 14. feladatban felírt Möbius-féle megfordítási formulát ($g = f * \mathbf{1} \iff f = \mu * g$, itt $f = \varphi$ és $g = I$):
   $$\varphi = \mu * I.$$
4. Írjuk ki a $(\mu * I)(n)$ konvolúciót a definíció szerint ($I(n/d) = n/d$):
   $$\varphi(n) = (\mu * I)(n) = \sum_{d \mid n} \mu(d)\, I\left(\frac{n}{d}\right) = \sum_{d \mid n} \mu(d) \frac{n}{d} = \mathbf{n \sum_{d \mid n} \frac{\mu(d)}{d}}. \quad \blacksquare$$

**2. bizonyítás (az Euler-féle $\varphi(n) = n \prod_{p \mid n} (1 - 1/p)$ szorzatképlet kibontásával):**
Legyenek $p_1, p_2, \dots, p_k$ az $n$ különböző prímosztói. A 11. feladat elméleti hátterében bizonyított képlet szerint:
$$\varphi(n) = n \left(1 - \frac{1}{p_1}\right)\left(1 - \frac{1}{p_2}\right)\cdots\left(1 - \frac{1}{p_k}\right).$$
Ha a jobb oldalon elvégezzük a zárójelek beszorzását, akkor a $2^k$ darab tag pontosan az $n$ négyzetmentes $d = p_{i_1} \cdots p_{i_j}$ osztóinak felel meg, mégpedig $(-1)^j \frac{1}{p_{i_1}\cdots p_{i_j}} = \frac{\mu(d)}{d}$ alakban! Mivel a nem négyzetmentes $d \mid n$ osztókra $\mu(d) = 0$, az összeg kiterjeszthető $n$ összes pozitív osztójára:
$$\varphi(n) = n \sum_{d \mid n} \frac{\mu(d)}{d}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — Gauss tételének ($\sum_{d \mid n} \varphi(d) = n$) két klasszikus bizonyítása.**

A 15. feladat első megoldása a híres **Gauss-tételre** ($\sum_{d \mid n} \varphi(d) = n$) támaszkodott. Íme a tétel két elegáns, egymástól független bizonyítása:

**1. bizonyítás (az $\{1, 2, \dots, n\}$ halmaz osztályozásával a legnagyobb közös osztó szerint):**
Osszuk szét az $S = \{1, 2, \dots, n\}$ halmaz $n$ darab elemét csoportokba aszerint, hogy mennyi az $n$-nel vett legnagyobb közös osztójuk! Minden $k \in \{1, \dots, n\}$ elemre $g = \operatorname{lnko}(k, n)$ egy pozitív osztója $n$-nek ($g \mid n$).
Rögzítsünk egy $g \mid n$ osztót, és számoljuk meg, hány olyan $k \in \{1, \dots, n\}$ szám van, amelyre $\operatorname{lnko}(k, n) = g$!
- Mivel $g \mid k$, a $k$ szám $k = g \cdot a$ alakú, ahol $1 \le a \le \frac{n}{g}$.
- Az alapvető $\operatorname{lnko}$-tulajdonság szerint:
  $$\operatorname{lnko}(g \cdot a,\ n) = g \iff \operatorname{lnko}\left(a,\ \frac{n}{g}\right) = 1.$$
- Az olyan $1 \le a \le \frac{n}{g}$ egészek száma, amelyek relatív prímek $\frac{n}{g}$-hez, a $\varphi$ függvény definíciója szerint pontosan **$\varphi\left(\frac{n}{g}\right)$**!
Mivel minden $k \in \{1, \dots, n\}$ szám pontosan egy $g \mid n$ csoportba tartozik, a csoportok elemszámainak összege $n$:
$$n = \sum_{g \mid n} \varphi\left(\frac{n}{g}\right) = \sum_{d \mid n} \varphi(d) \qquad \left(d = \frac{n}{g} \text{ helyettesítéssel}\right). \quad \blacksquare$$

**2. bizonyítás (a multiplikativitás és teleszkopikus összeg segítségével):**
Mivel $\varphi$ és $\mathbf{1}$ multiplikatívak, a $F(n) = (\varphi * \mathbf{1})(n) = \sum_{d \mid n} \varphi(d)$ függvény is multiplikatív! Elég tehát ellenőrizni, hogy $F(n)$ és az $I(n) = n$ multiplikatív függvény megegyezik minden $p^\alpha$ ($\alpha \ge 1$) prímhatványon.
A $p^\alpha$ osztói $1, p, p^2, \dots, p^\alpha$, így a $\varphi(p^j) = p^j - p^{j-1}$ ($j \ge 1$) képletet beírva egy **teleszkopikus összeget** kapunk:
$$F(p^\alpha) = \varphi(1) + \varphi(p) + \varphi(p^2) + \dots + \varphi(p^\alpha) = 1 + (p - 1) + (p^2 - p) + \dots + (p^\alpha - p^{\alpha-1}) = p^\alpha = I(p^\alpha).$$
Mivel a két multiplikatív függvény minden prímhatványon megegyezik, minden $n \in \mathbb{N}^+$-ra $\sum_{d \mid n} \varphi(d) = n$. $\blacksquare$
:::

---

## 16. feladat

Bizonyítsuk az alábbi összefüggést:
$$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = 1.$$

**Megoldás.**

**1. bizonyítás (Dirichlet-konvolúcióval):**
1. A bal oldalon álló összeg a $\mu$ Möbius-függvény és a $d$ osztószám-függvény Dirichlet-konvolúciója az $n$ helyen:
   $$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = (\mu * d)(n).$$
2. Az osztószám-függvény definíciója szerint $d(m) = \sum_{c \mid m} 1 = (\mathbf{1} * \mathbf{1})(m)$, azaz:
   $$d = \mathbf{1} * \mathbf{1}.$$
3. Helyettesítsük ezt be, majd használjuk a Dirichlet-konvolúció asszociativitását (13/2. feladat), a $\mu * \mathbf{1} = \varepsilon$ azonosságot (6/1. feladat) és az $\varepsilon$ egységelem-tulajdonságát ($\varepsilon * f = f$):
   $$\mu * d = \mu * (\mathbf{1} * \mathbf{1}) = (\mu * \mathbf{1}) * \mathbf{1} = \varepsilon * \mathbf{1} = \mathbf{1}.$$
4. Mivel a konstans $\mathbf{1}$ függvény értéke minden $n \in \mathbb{N}^+$ helyen $1$:
   $$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = (\mu * d)(n) = \mathbf{1}(n) = \mathbf{1}. \quad \blacksquare$$

**2. bizonyítás (a Möbius-inverzió közvetlen alkalmazásával):**
Alkalmazzuk a Möbius-féle megfordítási formulát ($g(n) = \sum_{t \mid n} f(t) \iff f(n) = \sum_{t \mid n} \mu(t) g(n/t)$) az $f(n) = \mathbf{1}(n) = 1$ konstans függvényre! Ekkor $g(n) = \sum_{t \mid n} 1 = d(n)$, így a megfordított formula közvetlenül kiadja:
$$\sum_{t \mid n} \mu(t) d\left(\frac{n}{t}\right) = f(n) = 1. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — a nevezetes számelméleti függvények konvolúciós szótára.**

A Dirichlet-gyűrű $(\mathcal{A}, +, *)$ legfontosabb előnye, hogy a bonyolult osztóösszegeket egyszerű algebrai szorzásokká alakítja. Minden összefüggés a három alaprelációból ($\mu * \mathbf{1} = \varepsilon$, $d = \mathbf{1} * \mathbf{1}$, $\sigma = I * \mathbf{1}$, $\varphi * \mathbf{1} = I$) olvasható le:

| Konvolúciós alak | Kifejtett összegképlet ($\forall n \ge 1$) | Honnan jön? |
|:--:|:--:|:--|
| $\mu * \mathbf{1} = \varepsilon$ | $\sum_{d \mid n} \mu(d) = \lfloor 1/n \rfloor$ | 6. feladat (1) ($\mu$ és $\mathbf{1}$ egymás inverzei) |
| $\mathbf{1} * \mathbf{1} = d$ | $\sum_{d \mid n} 1 = d(n)$ | $d(n)$ definíciója |
| $\mu * d = \mathbf{1}$ | $\sum_{d \mid n} \mu(d) d(n/d) = 1$ | 16. feladat: $\mu * (\mathbf{1} * \mathbf{1}) = (\mu * \mathbf{1}) * \mathbf{1} = \mathbf{1}$ |
| $I * \mathbf{1} = \sigma$ | $\sum_{d \mid n} d = \sigma(n)$ | $\sigma(n)$ definíciója |
| $\mu * \sigma = I$ | $\sum_{d \mid n} \mu(d) \sigma(n/d) = n$ | 19. feladat: $\mu * (I * \mathbf{1}) = (\mu * \mathbf{1}) * I = I$ |
| $\varphi * \mathbf{1} = I$ | $\sum_{d \mid n} \varphi(d) = n$ | Gauss tétele (15. feladat) |
| $\mu * I = \varphi$ | $\sum_{d \mid n} \mu(d) \frac{n}{d} = \varphi(n)$ | 15. feladat: $(\varphi * \mathbf{1}) * \mu = \varphi$ |
| $\varphi * d = \sigma$ | $\sum_{d \mid n} \varphi(d) d(n/d) = \sigma(n)$ | $\varphi * (\mathbf{1} * \mathbf{1}) = (\varphi * \mathbf{1}) * \mathbf{1} = I * \mathbf{1} = \sigma$ |
| $\varphi * \sigma = I * (I * \mathbf{1})? \text{ Nem: } \varphi * \sigma = I * I$ | $\sum_{d \mid n} \varphi(d) \sigma(n/d) = n \cdot d(n)$ | $\varphi * (I * \mathbf{1}) = (\varphi * \mathbf{1}) * I = I * I = n d(n)$! |
:::

---

## 17. feladat

Bizonyítsuk be, hogy ha $n$ egy tökéletes szám, akkor az osztóinak reciprokösszege pontosan 2, azaz $\sum_{d \mid n} \frac{1}{d} = 2$.

**Megoldás.**

**Bizonyítás:**
1. **A tökéletes szám definíciója:**
   Egy $n \in \mathbb{N}^+$ pozitív egész számot **tökéletes számnak** nevezünk, ha az önmagánál kisebb pozitív osztóinak összege megegyezik magával a számmal ($\sum_{d \mid n, d < n} d = n$).
   Hozzáadva mindkét oldalhoz magát az $n$ osztót, ez pontosan azt jelenti, hogy $n$ összes pozitív osztójának összege $2n$:
   $$\sigma(n) = \sum_{d \mid n} d = 2n.$$

2. **Az osztók reciprokösszegének átalakítása (közös nevezőre hozással):**
   Írjuk fel az $n$ pozitív osztóinak reciprokösszegét, és bővítsünk minden $\frac{1}{d}$ törtet $\frac{n}{d}$-vel, hogy a közös nevező $n$ legyen (hiszen $d \mid n$ miatt $d' = \frac{n}{d}$ az $n$-nek a $d$-hez tartozó komplementer egész osztója!):
   $$\sum_{d \mid n} \frac{1}{d} = \sum_{d \mid n} \frac{n/d}{n} = \frac{1}{n} \sum_{d \mid n} \frac{n}{d}.$$
   Amikor $d$ végigfut $n$ összes pozitív osztóján, a komplementer $d' = \frac{n}{d}$ hányados is pontosan egyszer fut végig $n$ összes pozitív osztóján (fordított sorrendben), ezért:
   $$\sum_{d \mid n} \frac{n}{d} = \sum_{d' \mid n} d' = \sigma(n).$$

3. **A tökéletesség behelyettesítése:**
   $$\sum_{d \mid n} \frac{1}{d} = \frac{\sigma(n)}{n} = \frac{2n}{n} = \mathbf{2}. \quad \blacksquare$$

*(Konkrét példa a két legkisebb tökéletes számra: $n = 6$-ra $\frac{1}{1} + \frac{1}{2} + \frac{1}{3} + \frac{1}{6} = \frac{6+3+2+1}{6} = \frac{12}{6} = 2$; $n = 28$-ra $\frac{1}{1} + \frac{1}{2} + \frac{1}{4} + \frac{1}{7} + \frac{1}{14} + \frac{1}{28} = \frac{56}{28} = 2$.)*

::: elmelet
**Elméleti háttér és bizonyítás — a páros tökéletes számok Euklidész–Euler-féle karakterizációs tétele.**

**Tétel (Euklidész–Euler-tétel):** *Egy **páros** $n \in \mathbb{N}^+$ pozitív egész szám **pontosan akkor** tökéletes szám, ha felírható*
$$n = 2^{p-1}(2^p - 1)$$
*alakban, ahol $2^p - 1$ prímszám (ún. **Mersenne-prím**, amihez szükséges, hogy maga $p$ is prímszám legyen).*

**Teljes bizonyítás:**
1. **Euklidész iránya ($\impliedby$):** Tegyük fel, hogy $M_p = 2^p - 1$ prímszám, és $n = 2^{p-1}(2^p - 1)$. Mivel $2^p - 1$ páratlan prím, $\operatorname{lnko}(2^{p-1}, 2^p - 1) = 1$. A $\sigma$ függvény multiplikativitása miatt:
   $$\sigma(n) = \sigma(2^{p-1}) \cdot \sigma(M_p) = (2^p - 1) \cdot (M_p + 1) = (2^p - 1) \cdot 2^p = 2 \cdot \big(2^{p-1}(2^p - 1)\big) = 2n,$$
   tehát $n$ valóban tökéletes szám!
2. **Euler iránya ($\implies$):** Tegyük fel, hogy $n$ páros tökéletes szám. Emeljük ki $n$-ből a $2$ legmagasabb hatványát:
   $$n = 2^{k-1} m, \qquad \text{ahol } k \ge 2 \text{ (mert } n \text{ páros) és } m \text{ páratlan pozitív egész}.$$
   Mivel $\operatorname{lnko}(2^{k-1}, m) = 1$, a $\sigma$ multiplikativitása és a tökéletesség ($\sigma(n) = 2n = 2^k m$) miatt:
   $$\sigma(n) = \sigma(2^{k-1}) \sigma(m) = (2^k - 1)\sigma(m) = 2^k m.$$
   Mivel $\operatorname{lnko}(2^k - 1, 2^k) = 1$, a $(2^k - 1)$ tényezőnek osztania kell a jobb oldalon álló $m$ számot! Legyen $m = (2^k - 1) c$, ahol $c \in \mathbb{N}^+$. Ezt visszahelyettesítve és $(2^k - 1)$-gyel leosztva:
   $$\sigma(m) = 2^k c = (2^k - 1)c + c = m + c.$$
   Nézzük meg ezt a $\sigma(m) = m + c$ egyenlőséget! Tudjuk, hogy $m = (2^k - 1)c$ osztható $m$-mel és $c$-vel is (és mivel $k \ge 2$, $2^k - 1 \ge 3 > 1$, így $c < m$ két **különböző** pozitív osztója $m$-nek!).
   Ha $c > 1$ lenne, akkor $m$-nek legalább három különböző pozitív osztója lenne: $1, c, m$, így $\sigma(m) \ge m + c + 1 > m + c$ lenne, ami ellentmondás!
   Tehát szükségszerűen **$c = 1$**, amiből $m = 2^k - 1$ és $\sigma(m) = m + 1$, vagyis $m = 2^k - 1$ egyetlen osztói az $1$ és önmaga, tehát **$2^k - 1$ Mersenne-prím**, és $n = 2^{k-1}(2^k - 1)$! $\blacksquare$
*(Nyitott kérdés: Létezik-e egyáltalán **páratlan** tökéletes szám? Ez a számelmélet legrégebbi megoldatlan problémája; ma már tudjuk, hogy ha létezik, nagyobbnak kell lennie $10^{1500}$-nál és legalább $101$ prímtényezővel kell rendelkeznie.)*
:::

---

## 18. feladat

Mutassuk meg, hogy egyetlen $p$ prímszám, illetve $p^k$ prímhatvány sem lehet tökéletes szám ($k \ge 1$).

**Megoldás.**

Legyen $n = p^k$, ahol $p \ge 2$ prímszám és $k \ge 1$ pozitív egész (a $k = 1$ eset magában foglalja a prímszámokat is).
Azt kell belátnunk, hogy $\sigma(p^k) \neq 2p^k$ (pontosabban megmutatjuk, hogy minden $p$ prímre és $k \ge 1$-re szigorúan **$\sigma(p^k) < 2p^k$**, azaz minden prímhatvány hiányos szám!).

**1. bizonyítás (a valódi osztók összegének becslésével):**
A $p^k$ prímhatvány önmagánál kisebb pozitív osztói $1, p, p^2, \dots, p^{k-1}$. Ezek összege a mértani sorozat összegképletével:
$$\sigma(p^k) - p^k = 1 + p + p^2 + \dots + p^{k-1} = \frac{p^k - 1}{p - 1}.$$
Mivel $p$ prímszám, $p \ge 2$, tehát a nevezőre $p - 1 \ge 1$. Ezért:
$$\sigma(p^k) - p^k = \frac{p^k - 1}{p - 1} \le \frac{p^k - 1}{1} = p^k - 1 < p^k.$$
Mindkét oldalhoz $p^k$-t hozzáadva:
$$\sigma(p^k) \le 2p^k - 1 < 2p^k.$$
Mivel $\sigma(p^k)$ mindig szigorúan kisebb $2p^k$-nál (még a legkisebb $p = 2$ prímre is $1$-gyel kisebb: $\sigma(2^k) = 2^{k+1} - 1 = 2 \cdot 2^k - 1$), egyetlen $p^k$ prímhatvány sem lehet tökéletes szám! $\blacksquare$

**2. bizonyítás (algebrai egyenletrendezéssel):**
Ha $\sigma(p^k) = \frac{p^{k+1} - 1}{p - 1} = 2p^k$ teljesülne, akkor $(p - 1)$-gyel beszorozva és átrendezve:
$$p^{k+1} - 1 = 2p^{k+1} - 2p^k \iff 2p^k - p^{k+1} = 1 \iff p^k(2 - p) = 1.$$
Mivel $p \ge 2$ prímszám, $p = 2$-re a bal oldal $0 \neq 1$, $p \ge 3$-ra pedig $2 - p \le -1 < 0$, így a bal oldal negatív, a jobb oldal $+1$, ami lehetetlen. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az osztók reciprokösszegének ($\sigma(n)/n$) korlátja végtelen mértani sorral.**

A 17. feladatban láttuk, hogy egy $n$ szám pontosan akkor tökéletes, ha $\frac{\sigma(n)}{n} = \sum_{d \mid n} \frac{1}{d} = 2$.
Nézzük meg, mennyi lehet egy $n = p^k$ prímhatvány osztóinak reciprokösszege! A $p^k$ osztói $1, p, p^2, \dots, p^k$, így a reciprokösszeg egy véges mértani összeg, amely szigorúan kisebb a végtelen mértani sor összegénél:
$$\frac{\sigma(p^k)}{p^k} = 1 + \frac{1}{p} + \frac{1}{p^2} + \dots + \frac{1}{p^k} < \sum_{j=0}^\infty \left(\frac{1}{p}\right)^j = \frac{1}{1 - \frac{1}{p}} = \frac{p}{p - 1}.$$
- Ha $p = 2$, akkor $\frac{\sigma(2^k)}{2^k} < \frac{2}{2 - 1} = 2$.
- Ha $p \ge 3$ páratlan prím, akkor $\frac{\sigma(p^k)}{p^k} < \frac{3}{3 - 1} = 1{,}5 < 2$. (Sőt, még két különböző páratlan prím hatványainak szorzatára, $n = p^a q^b$-re is: ha $3 \le p < q$, akkor $\frac{\sigma(p^a q^b)}{p^a q^b} < \frac{3}{2} \cdot \frac{5}{4} = \frac{15}{8} = 1{,}875 < 2$, ami azonnal bizonyítja, hogy egy páratlan tökéletes számnak nem lehet $1$ vagy $2$ különböző prímosztója sem, hanem legalább $3$ különböző prímosztója kell legyen!)
:::

---

## 19. feladat

Számítsuk ki a következő összeget:
$$\sum_{d \mid n} \mu(d)\sigma\left(\frac{n}{d}\right).$$

**Megoldás.**

**Az összeg értéke minden $n \in \mathbb{N}^+$ pozitív egészre: $n$.**

**1. bizonyítás (Dirichlet-konvolúcióval):**
1. A keresett összeg a $\mu$ Möbius-függvény és a $\sigma$ osztóösszeg-függvény Dirichlet-konvolúciója az $n$ helyen:
   $$\sum_{d \mid n} \mu(d)\sigma\left(\frac{n}{d}\right) = (\mu * \sigma)(n).$$
2. A $\sigma(m) = \sum_{c \mid m} c = (I * \mathbf{1})(m)$ definíció alapján $\sigma = I * \mathbf{1}$, ahol $I(m) = m$ az identitásfüggvény.
3. A Dirichlet-konvolúció kommutativitását, asszociativitását és a $\mu * \mathbf{1} = \varepsilon$ azonosságot felhasználva:
   $$\mu * \sigma = \mu * (I * \mathbf{1}) = (\mu * \mathbf{1}) * I = \varepsilon * I = I.$$
4. Ezért minden $n \in \mathbb{N}^+$ esetén:
   $$\sum_{d \mid n} \mu(d)\sigma\left(\frac{n}{d}\right) = (\mu * \sigma)(n) = I(n) = \mathbf{n}. \quad \blacksquare$$

**2. bizonyítás (multiplikativitással prímhatványokon):**
Mivel $\mu$ és $\sigma$ is multiplikatív, a $h = \mu * \sigma$ konvolúciójuk is multiplikatív (13/3. feladat). Számítsuk ki $h$ értékét egy tetszőleges $p^\alpha$ ($\alpha \ge 1$) prímhatványon! Mivel $\mu(p^j) = 0$ minden $j \ge 2$-re, az összegben csak a $d = 1$ ($\mu(1) = 1$) és a $d = p$ ($\mu(p) = -1$) osztók maradnak:
$$h(p^\alpha) = \mu(1)\sigma(p^\alpha) + \mu(p)\sigma(p^{\alpha-1}) = (1 + p + \dots + p^{\alpha-1} + p^\alpha) - (1 + p + \dots + p^{\alpha-1}) = p^\alpha.$$
Mivel $h(p^\alpha) = p^\alpha$ minden prímhatványra, a multiplikativitás miatt bármely $n = \prod p_i^{\alpha_i}$ számra $h(n) = \prod h(p_i^{\alpha_i}) = \prod p_i^{\alpha_i} = \mathbf{n}$. $\blacksquare$

::: elmelet
**Elméleti háttér — általánosítás az osztók $k$-adik hatványösszegére ($\sigma_k(n)$).**

Definiáljuk bármely $\alpha \in \mathbb{C}$ kitevőre az $I_\alpha(n) = n^\alpha$ teljesen multiplikatív hatványfüggvényt, valamint a $\sigma_\alpha(n) = \sum_{d \mid n} d^\alpha$ általánosított osztóösszeg-függvényt ($\alpha = 0$-ra $\sigma_0 = d$, $\alpha = 1$-re $\sigma_1 = \sigma$).
Mivel $\sigma_\alpha = I_\alpha * \mathbf{1}$, a Möbius-féle megfordítási formula azonnal megadja a 16. ($\alpha = 0$) és a 19. ($\alpha = 1$) feladat közös általánosítását:
$$\mu * \sigma_\alpha = I_\alpha \qquad \Longleftrightarrow \qquad \sum_{d \mid n} \mu(d) \sigma_\alpha\left(\frac{n}{d}\right) = n^\alpha \qquad (\forall n \in \mathbb{N}^+,\ \forall \alpha \in \mathbb{C}).$$
:::

---

## 20. feladat

Legyen az $f(x)$ függvény értelmezve minden $x \in [0, 1]$ racionális számra, és definiáljuk a következőket:
$$F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right) \quad \text{és} \quad F_1(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n f\left(\frac{k}{n}\right).$$

(1) Mutassuk meg, hogy $F_1 = \mu * F$.

(2) Bizonyítsuk be, hogy
$$\mu(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \left(\cos \frac{2\pi k}{n} + i \sin \frac{2\pi k}{n}\right).$$

**Megoldás.**

### (1) Az $F_1 = \mu * F$ összefüggés bizonyítása

Vizsgáljuk meg az $F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right)$ összegben szereplő $\frac{1}{n}, \frac{2}{n}, \dots, \frac{n}{n}$ törteket!
Minden egyes $k \in \{1, 2, \dots, n\}$ számlálóhoz tekintsük a $d = \operatorname{lnko}(k, n)$ legnagyobb közös osztót (amely osztója $n$-nek: $d \mid n$), és **egyszerűsítsük a $\frac{k}{n}$ törtet $d$-vel** tovább már nem egyszerűsíthető alakra:
$$k = d \cdot j, \qquad n = d \cdot m \quad \left(\text{ahol } m = \frac{n}{d}\right) \qquad \Longrightarrow \qquad \frac{k}{n} = \frac{j}{m},$$
és az egyszerűsített törtben a számláló és a nevező már relatív prím:
$$1 \le j \le m = \frac{n}{d} \qquad \text{és} \qquad \operatorname{lnko}(j, m) = \operatorname{lnko}\left(j, \frac{n}{d}\right) = 1.$$
Megfordítva: bármely $m \mid n$ osztóhoz (ahol $d = n/m$) és bármely olyan $1 \le j \le m$ egészhez, amelyre $\operatorname{lnko}(j, m) = 1$, a $k = d \cdot j$ számlálóval képzett $\frac{k}{n} = \frac{j}{m}$ tört pontosan egyszer szerepel a $\frac{1}{n}, \frac{2}{n}, \dots, \frac{n}{n}$ törtek között!
Csoportosítsuk tehát az $F(n)$ összeg $n$ darab tagját az egyszerűsítés utáni $m = \frac{n}{d}$ nevező (illetve a $d = \operatorname{lnko}(k, n)$ egyszerűsítő tényező) szerint:
$$F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right) = \sum_{d \mid n} \left(\sum_{\substack{j=1 \\ (j, n/d) = 1}}^{n/d} f\left(\frac{j}{n/d}\right)\right).$$
Vegyük észre, hogy a zárójelben álló belső összeg az $F_1$ függvény definíciója szerint pontosan $F_1\left(\frac{n}{d}\right)$! Így:
$$F(n) = \sum_{d \mid n} F_1\left(\frac{n}{d}\right) = \sum_{m \mid n} F_1(m) = (F_1 * \mathbf{1})(n).$$
Mivel $F = F_1 * \mathbf{1}$, a 14. feladatban bizonyított Möbius-féle megfordítási formula alapján:
$$\mathbf{F_1 = F * \mu = \mu * F}. \quad \blacksquare$$

---

### (2) A $\mu(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \left(\cos \frac{2\pi k}{n} + i \sin \frac{2\pi k}{n}\right)$ azonosság bizonyítása

Alkalmazzuk az (1) részben bizonyított általános tételt az Euler-formulával felírt
$$f(x) = e^{2\pi i x} = \cos(2\pi x) + i \sin(2\pi x)$$
függvényre!
1. **Számítsuk ki először az $F(n)$ függvényt:**
   $$F(n) = \sum_{k=1}^n f\left(\frac{k}{n}\right) = \sum_{k=1}^n e^{2\pi i k / n} = \sum_{k=1}^n \omega_n^k, \qquad \text{ahol } \omega_n = e^{2\pi i / n}.$$
   Ez az összes $n$-edik komplex egységgyök összege:
   - **Ha $n = 1$:** $F(1) = e^{2\pi i \cdot 1} = \cos(2\pi) + i\sin(2\pi) = 1$.
   - **Ha $n > 1$:** Ekkor $\omega_n = e^{2\pi i / n} \neq 1$, viszont $\omega_n^n = e^{2\pi i} = 1$. Így a mértani sorozat összegképlete szerint:
     $$F(n) = \sum_{k=1}^n \omega_n^k = \omega_n \cdot \frac{\omega_n^n - 1}{\omega_n - 1} = \omega_n \cdot \frac{1 - 1}{\omega_n - 1} = 0.$$
   Tehát az $F$ függvény nem más, mint a Dirichlet-konvolúció $\varepsilon$ egységeleme:
   $$F(n) = \begin{cases} 1, & \text{ha } n = 1, \\ 0, & \text{ha } n > 1 \end{cases} \quad \Longleftrightarrow \quad F = \varepsilon.$$

2. **Alkalmazzuk az (1) rész $F_1 = \mu * F$ képletét:**
   Mivel $F = \varepsilon$ a konvolúció egységeleme, ezért:
   $$F_1 = \mu * F = \mu * \varepsilon = \mu.$$
   Beírva $F_1(n)$ definícióját:
   $$\mu(n) = F_1(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \left(\cos \frac{2\pi k}{n} + i \sin \frac{2\pi k}{n}\right). \quad \blacksquare$$
   *(Mivel a bal oldalon álló $\mu(n)$ valós szám, a jobb oldal valós és képzetes részét különvéve azt is megkaptuk, hogy $\mu(n) = \sum_{(k,n)=1} \cos\frac{2\pi k}{n}$ és $\sum_{(k,n)=1} \sin\frac{2\pi k}{n} = 0$!)*

::: elmelet
**Elméleti háttér és bizonyítás — a 20. feladat (1) részének további nevezetes alkalmazásai és a primitív egységgyökök.**

A 20. feladat (1) részében bizonyított $F(n) = \sum_{d \mid n} F_1(d) \iff F_1 = \mu * F$ tétel az $f(x)$ függvény különböző megválasztásaival egy csapásra bebizonyítja a számelmélet számos híres tételét:
1. **1. választás: $f(x) = 1$ (konstans $1$ függvény).**
   Ekkor $F(n) = \sum_{k=1}^n 1 = n = I(n)$, míg $F_1(n) = \sum_{(k,n)=1} 1 = \varphi(n)$! Az (1) pont így azonnal kiadja a **Gauss-tételt** ($I = \varphi * \mathbf{1}$) és a **15. feladatot** ($\varphi = \mu * I$)!
2. **2. választás: $f(x) = x$ (az $n$-hez relatív prím számok összege!).**
   Ekkor $F(n) = \sum_{k=1}^n \frac{k}{n} = \frac{n(n+1)}{2n} = \frac{n + 1}{2} = \frac{1}{2}\big(I(n) + \mathbf{1}(n)\big)$.
   Az (1) pont szerint a relatív prím törtek összege:
   $$F_1(n) = \sum_{\substack{k=1 \\ (k, n)=1}}^n \frac{k}{n} = (\mu * F)(n) = \frac{1}{2}\big((\mu * I)(n) + (\mu * \mathbf{1})(n)\big) = \frac{1}{2}\big(\varphi(n) + \varepsilon(n)\big).$$
   Beszorozva $n$-nel, megkapjuk az $1 \le k \le n$, $\operatorname{lnko}(k, n) = 1$ számok összegének híres képletét minden $n > 1$-re:
   $$\sum_{\substack{k=1 \\ (k, n)=1}}^n k = \frac{n \varphi(n)}{2} \qquad (n > 1).$$
3. **3. választás: $f(x) = e^{2\pi i m x}$ (Ramanujan-összegek és primitív egységgyökök).**
   Az $e^{2\pi i k / n}$ ($\operatorname{lnko}(k, n) = 1$) komplex számok pontosan a **primitív $n$-edik egységgyökök** (az $n$-edik körosztási polinom, $\Phi_n(x)$ gyökei). A 20/2. feladat tehát azt mondja ki, hogy **a primitív $n$-edik egységgyökök összege $\mu(n)$**!
:::

---

## 21. feladat

Legyen $F, G \colon (0, \infty) \to \mathbb{R}$, és legyen $\alpha$ egy teljesen multiplikatív függvény. Mutassuk meg, hogy
$$G(x) = \sum_{n \le x} \alpha(n) F\left(\frac{x}{n}\right) \quad \text{minden } x \in (0, \infty) \text{ esetén}$$
akkor és csak akkor teljesül, ha
$$F(x) = \sum_{n \le x} \mu(n)\alpha(n) G\left(\frac{x}{n}\right) \quad \text{minden } x \in (0, \infty) \text{ esetén}.$$

**Megoldás.**

*(Megjegyzés: Az $n \le x$ összegzés mindenhol az $1 \le n \le x$ pozitív egész számokra fut; ha $0 < x < 1$, akkor az összeg üres, értéke $0$. Továbbá mivel $\alpha$ teljesen multiplikatív, definíció szerint $\alpha(1) = 1$, és minden $n, m \in \mathbb{N}^+$ pozitív egészre — nemcsak relatív prímekre! — fennáll $\alpha(nm) = \alpha(n)\alpha(m)$.)*

### 1. irány ($\implies$):
Tegyük fel, hogy minden $x > 0$ valós számra $G(x) = \sum_{m \le x} \alpha(m) F\left(\frac{x}{m}\right)$.
Írjuk fel ezt az összefüggést az $x$ helyett az $\frac{x}{n}$ argumentumra ($1 \le n \le x$):
$$G\left(\frac{x}{n}\right) = \sum_{m \le x/n} \alpha(m) F\left(\frac{x/n}{m}\right) = \sum_{m \le x/n} \alpha(m) F\left(\frac{x}{nm}\right).$$
Helyettesítsük be ezt a $G\left(\frac{x}{n}\right)$ kifejezést a bizonyítandó második egyenlőség jobb oldalába:
$$S(x) = \sum_{n \le x} \mu(n)\alpha(n) G\left(\frac{x}{n}\right) = \sum_{n \le x} \mu(n)\alpha(n) \left(\sum_{m \le x/n} \alpha(m) F\left(\frac{x}{nm}\right)\right).$$
1. **A teljes multiplikativitás felhasználása:**
   Vigük be az $\alpha(n)$ tényezőt a belső szummába! Mivel $\alpha$ **teljesen multiplikatív**, bármely $n, m \in \mathbb{N}^+$ párra (akkor is, ha nem relatív prímek!) igaz, hogy:
   $$\alpha(n)\alpha(m) = \alpha(nm).$$
2. **Az összegzés átindexelése a $k = nm$ szorzat szerint:**
   A kettős összegben az $(n, m) \in (\mathbb{N}^+)^2$ számpárokra a feltétel: $n \le x$ és $m \le \frac{x}{n}$, ami pontosan ekvivalens azzal, hogy a szorzatukra $1 \le nm \le x$.
   Csoportosítsuk a párokat a $k = nm$ szorzat értéke szerint ($1 \le k \le x$)! Egy rögzített $k \le x$ pozitív egészre az $nm = k$ egyenlőséget kielégítő $(n, m)$ pozitív egész párok pontosan úgy állnak elő, hogy $n$ végigfut $k$ összes pozitív osztóján ($n \mid k$), és $m = \frac{k}{n}$. Így:
   $$S(x) = \sum_{k \le x} \sum_{n \mid k} \mu(n) \alpha(k) F\left(\frac{x}{k}\right) = \sum_{k \le x} \alpha(k) F\left(\frac{x}{k}\right) \left(\sum_{n \mid k} \mu(n)\right).$$
3. **A $\sum_{n \mid k} \mu(n) = \varepsilon(k)$ azonosság alkalmazása:**
   A 6. feladat (1) része szerint a belső $\sum_{n \mid k} \mu(n)$ összeg értéke $k = 1$ esetén $1$, minden $k > 1$ esetén pedig $0$!
   Ezért a $k$ szerinti összegben minden $k \ge 2$ tag kiesik, és egyedül a $k = 1$ tag marad meg:
   $$S(x) = \alpha(1) F\left(\frac{x}{1}\right) \cdot 1 = 1 \cdot F(x) \cdot 1 = F(x).$$
   Ezzel az ($\implies$) irányt bebizonyítottuk.

---

### 2. irány ($\impliedby$):
Tegyük fel most, hogy minden $x > 0$-ra $F(x) = \sum_{m \le x} \mu(m)\alpha(m) G\left(\frac{x}{m}\right)$.
Helyettesítsük be $F\left(\frac{x}{n}\right)$ kifejezését az első egyenlőség jobb oldalába, majd pontosan az előzővel azonos módon használjuk fel az $\alpha(n)\alpha(m) = \alpha(nm)$ teljes multiplikativitást és a $k = nm \le x$ átindexelést:
$$\begin{aligned}
\sum_{n \le x} \alpha(n) F\left(\frac{x}{n}\right) &= \sum_{n \le x} \alpha(n) \left(\sum_{m \le x/n} \mu(m)\alpha(m) G\left(\frac{x}{nm}\right)\right) \\
&= \sum_{k \le x} \alpha(k) G\left(\frac{x}{k}\right) \left(\sum_{m \mid k} \mu(m)\right) \\
&= \sum_{k \le x} \alpha(k) G\left(\frac{x}{k}\right) \varepsilon(k) = \alpha(1) G\left(\frac{x}{1}\right) \cdot 1 = G(x).
\end{aligned}$$
Ezzel az ekvivalencia mindkét irányát bebizonyítottuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a $\star$-művelet és a teljesen multiplikatív függvénnyel való szorzás a Dirichlet-gyűrűben.**

A 21. feladat hátterében két gyönyörű algebrai törvényszerűség áll:

**1. Lemma (Pontonkénti szorzás teljesen multiplikatív függvénnyel):** *Ha $\alpha$ **teljesen multiplikatív** függvény, akkor a Dirichlet-gyűrűben az $\alpha$-val való pontonkénti szorzás ($\alpha f(n) = \alpha(n)f(n)$) széttartó a Dirichlet-konvolúcióra nézve (gyűrűendomorfizmus):*
$$\alpha(f * g) = (\alpha f) * (\alpha g) \qquad (\forall f, g \in \mathcal{A}).$$
*Speciálisan az $\alpha = \alpha \cdot \mathbf{1}$ függvény Dirichlet-konvolúciós inverze éppen a $\mu \alpha$ függvény:*
$$\alpha * (\mu \alpha) = (\alpha \mathbf{1}) * (\alpha \mu) = \alpha(\mathbf{1} * \mu) = \alpha \varepsilon = \varepsilon!$$
*Bizonyítás:* $\big((\alpha f) * (\alpha g)\big)(n) = \sum_{ab=n} \alpha(a)f(a)\alpha(b)g(b) = \sum_{ab=n} \alpha(ab)f(a)g(b) = \alpha(n)(f * g)(n)$. (Vigyázat: ehhez elengedhetetlen, hogy $\alpha$ *teljesen* multiplikatív legyen, mert az $ab = n$ felbontásban $a$ és $b$ nem feltétlenül relatív prímek!) $\blacksquare$

**2. Tétel (A számelméleti függvények $\star$-hatása a valós függvények terén):**
Definiáljuk bármely $f \in \mathcal{A}$ számelméleti függvény és $F \colon (0, \infty) \to \mathbb{C}$ valós változójú függvény között az $(f \star F)(x) = \sum_{n \le x} f(n) F(x/n)$ műveletet.
Ekkor bármely $f, g \in \mathcal{A}$ és $F \colon (0, \infty) \to \mathbb{C}$ esetén érvényes a vegyes asszociativitás:
$$f \star (g \star F) = (f * g) \star F \qquad \text{és} \qquad (\varepsilon \star F)(x) = F(x).$$
*Bizonyítás:* $\big(f \star (g \star F)\big)(x) = \sum_{n \le x} f(n) \sum_{m \le x/n} g(m) F\left(\frac{x}{nm}\right) = \sum_{k \le x} \left(\sum_{nm = k} f(n)g(m)\right) F\left(\frac{x}{k}\right) = \big((f * g) \star F\big)(x)$.
Ezzel a jelöléssel a 21. feladat állítása egyetlen sor: mivel $\alpha * (\mu\alpha) = \varepsilon$, azért:
$$G = \alpha \star F \iff (\mu\alpha) \star G = (\mu\alpha) \star (\alpha \star F) = \big((\mu\alpha) * \alpha\big) \star F = \varepsilon \star F = F! \quad \blacksquare$$
:::
