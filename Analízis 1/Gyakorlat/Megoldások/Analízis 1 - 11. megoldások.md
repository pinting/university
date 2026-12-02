# Analízis 1 – 11. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

Alapfogalmak és tételek a feladatsorhoz:

- **Szakadási helyek osztályozása:** megszüntethető szakadás, elsőfajú (ugrási) szakadás, másodfajú szakadás.
- **Folytonos függvények szerkezeti tulajdonságai:** pontonkénti infimum (felülről félig folytonosság), folytonos $\mathbb{R} \to \mathbb{R}$ függvények számossága ($|C(\mathbb{R})| = \mathfrak{c}$), vízszintes húrok tétele (Lévy).
- **Szakadások számossága:** monoton függvény szakadási helyei (sűrű is lehet), tetszőleges függvény elsőfajú szakadási helyeinek megszámlálhatósága.
- **Globális szélsőértékek nem korlátos intervallumon:** Weierstrass-tétel kiterjesztése végtelenbeli azonos határértékek esetén.

## 111. feladat

Határozzuk meg a következő függvények szakadási pontjait. Milyen típusú a szakadás?

a) $f(x) = \dfrac{x^3 - 1}{x - 1}$, b) $g(x) = \dfrac{x^2 - 1}{|x - 1|}$, c) $h_1(x) = x\left[\dfrac{1}{x}\right]$, d) $h_2(x) = x^2\left[\dfrac{1}{x}\right]$.

**Megoldás.**

*Definíciós emlékeztető:* egy $a \in \mathbb{R}$ pont, amelynek egy pontozott környezetében a függvény értelmezve van, **szakadási hely**, ha a függvény $a$-ban nem folytonos (beleértve azt is, ha $a \notin D$, hiszen folytonos kiterjesztés szempontjából ezek az izolált hiányok is szakadások). Típusai:
1. **Megszüntethető szakadás:** létezik a véges $\lim_{x \to a} \varphi(x) = L \in \mathbb{R}$ határérték, de $a \notin D(\varphi)$ vagy $\varphi(a) \neq L$.
2. **Elsőfajú szakadás (ugrás):** léteznek a véges $\varphi(a - 0)$ és $\varphi(a + 0)$ féloldali határértékek, de $\varphi(a - 0) \neq \varphi(a + 0)$.
3. **Másodfajú szakadás:** legalább az egyik féloldali határérték nem létezik vagy végtelen ($\pm\infty$).

**a) $f(x) = \dfrac{x^3 - 1}{x - 1}$:**
- *Értelmezési tartomány:* $D(f) = \mathbb{R} \setminus \{1\}$.
- *Vizsgálat $x \neq 1$-re:* $x^3 - 1 = (x - 1)(x^2 + x + 1)$, így $x \neq 1$-re egyszerűsíthetünk:
  $$f(x) = x^2 + x + 1 \qquad (x \neq 1).$$
  Mivel $x^2 + x + 1$ polinom, $f$ minden $x \in \mathbb{R} \setminus \{1\}$ pontban folytonos.
- *Az $x = 1$ pontban:* $1 \notin D(f)$, és a határérték
  $$\lim_{x \to 1} f(x) = \lim_{x \to 1} (x^2 + x + 1) = 1 + 1 + 1 = 3 \in \mathbb{R}.$$
- **Válasz:** egyetlen szakadási hely az **$x = 1$**, és ott **megszüntethető szakadás** van (az $f(1) := 3$ kiterjesztéssel folytonos).

**b) $g(x) = \dfrac{x^2 - 1}{|x - 1|}$:**
- *Értelmezési tartomány:* $D(g) = \mathbb{R} \setminus \{1\}$.
- *Szakaszonkénti felírás:* mivel $x^2 - 1 = (x - 1)(x + 1)$:
  $$g(x) = \begin{cases} \dfrac{(x - 1)(x + 1)}{x - 1} = x + 1, & \text{ha } x > 1, \\ \dfrac{(x - 1)(x + 1)}{-(x - 1)} = -(x + 1), & \text{ha } x < 1. \end{cases}$$
  Az $(-\infty, 1)$ és $(1, +\infty)$ nyílt félegyeneseken $g$ elsőfokú polinom, tehát folytonos.
- *Az $x = 1$ pontban:*
  $$g(1 - 0) = \lim_{x \to 1 - 0} \bigl(-(x + 1)\bigr) = -2, \qquad g(1 + 0) = \lim_{x \to 1 + 0} (x + 1) = 2.$$
  Mindkét féloldali határérték véges, de $-2 \neq 2$.
- **Válasz:** egyetlen szakadási hely az **$x = 1$**, és ott **elsőfajú szakadás (ugrás)** van ($|2 - (-2)| = 4$ ugrásnagysággal).

**c) $h_1(x) = x\left[\dfrac{1}{x}\right]$:**
- *Értelmezési tartomány:* $D(h_1) = \mathbb{R} \setminus \{0\}$.
- *Vizsgálat $x \neq 0$ pontokban:* a $u \mapsto [u]$ egészrészfüggvény pontosan az egész számoknál szakad, különben környezetében lokálisan konstans. Mivel $x \mapsto \frac{1}{x}$ folytonos $\mathbb{R} \setminus \{0\}$-n, $h_1$ minden olyan $x_0 \neq 0$ pontban folytonos, ahol $\frac{1}{x_0} \notin \mathbb{Z}$ (ott ugyanis egy kis környezetben $\left[\frac{1}{x}\right] = m$ konstans, és $m x$ folytonos).
  Szakadás tehát legfeljebb a $\frac{1}{x} = k \in \mathbb{Z} \setminus \{0\}$, azaz az $x = \frac{1}{k}$ ($k \in \mathbb{Z} \setminus \{0\}$) helyeken lehetséges. Vizsgáljuk meg ezeket!
  - *Ha $x_0 = \frac{1}{k}$, $k \in \mathbb{N}$ ($k \ge 1$):*
    - Balról ($\frac{1}{k+1} < x \le \frac{1}{k}$): $k \le \frac{1}{x} < k + 1 \implies \left[\frac{1}{x}\right] = k$, tehát $h_1(x) = kx$, így
      $$h_1\!\left(\frac{1}{k} - 0\right) = k \cdot \frac{1}{k} = 1 = h_1\!\left(\frac{1}{k}\right).$$
    - Jobbról ($\frac{1}{k} < x < \frac{1}{k-1}$, illetve $k = 1$-re $x > 1$): $k - 1 < \frac{1}{x} < k \implies \left[\frac{1}{x}\right] = k - 1$, tehát $h_1(x) = (k - 1)x$, így
      $$h_1\!\left(\frac{1}{k} + 0\right) = (k - 1) \cdot \frac{1}{k} = \frac{k - 1}{k} = 1 - \frac{1}{k}.$$
    Mivel $1 \neq 1 - \frac{1}{k}$, itt **elsőfajú szakadás (ugrás)** van ($\frac{1}{k}$ nagyságú ugrással).
  - *Ha $x_0 = -\frac{1}{m}$, $m \in \mathbb{N}$ ($m \ge 1$, azaz $k = -m$):*
    - Balról ($-\frac{1}{m-1} < x \le -\frac{1}{m}$, illetve $m = 1$-re $x \le -1$): $-m \le \frac{1}{x} < -m + 1 \implies \left[\frac{1}{x}\right] = -m$, tehát $h_1(x) = -mx$, így
      $$h_1\!\left(-\frac{1}{m} - 0\right) = -m \cdot \left(-\frac{1}{m}\right) = 1 = h_1\!\left(-\frac{1}{m}\right).$$
    - Jobbról ($-\frac{1}{m} < x < -\frac{1}{m+1}$): $-(m + 1) < \frac{1}{x} < -m \implies \left[\frac{1}{x}\right] = -(m + 1)$, tehát $h_1(x) = -(m + 1)x$, így
      $$h_1\!\left(-\frac{1}{m} + 0\right) = -(m + 1)\left(-\frac{1}{m}\right) = \frac{m + 1}{m} = 1 + \frac{1}{m}.$$
    Mivel $1 \neq 1 + \frac{1}{m}$, itt is **elsőfajú szakadás (ugrás)** van ($\frac{1}{m}$ nagyságú ugrással).
- *Az $x = 0$ pontban:* $0 \notin D(h_1)$. Az $\frac{1}{x} - 1 < \left[\frac{1}{x}\right] \le \frac{1}{x}$ egyenlőtlenséget használva (vagy $h_1(x) = 1 - x\left\{\frac{1}{x}\right\}$ és $0 \le \left\{\frac{1}{x}\right\} < 1$ alapján):
  $$|h_1(x) - 1| = |x|\left\{\frac{1}{x}\right\} < |x| \xrightarrow{x \to 0} 0 \implies \lim_{x \to 0} h_1(x) = 1.$$
- **Válasz:** az $x = \frac{1}{k}$ ($k \in \mathbb{Z} \setminus \{0\}$) helyeken **elsőfajú szakadás (ugrás)** van, az $x = 0$ helyen pedig **megszüntethető szakadás** (a $h_1(0) := 1$ definiálással folytonossá tehető a $0$-ban).

**d) $h_2(x) = x^2\left[\dfrac{1}{x}\right]$:**
- *Értelmezési tartomány:* $D(h_2) = \mathbb{R} \setminus \{0\}$.
- Mivel $h_2(x) = x \cdot h_1(x)$ ($x \neq 0$), ahol az $x \mapsto x$ tényező mindenütt folytonos és az $x = \frac{1}{k}$ helyeken nem nulla, a szakadási helyek pontosan ugyanazok, mint $h_1$-nél:
  - *Ha $x_0 = \frac{1}{k}$ ($k \in \mathbb{N}$):* $h_2(\frac{1}{k} - 0) = \frac{1}{k} \cdot 1 = \frac{1}{k} = h_2(\frac{1}{k})$, míg $h_2(\frac{1}{k} + 0) = \frac{1}{k} \cdot \frac{k - 1}{k} = \frac{k - 1}{k^2}$. Különbségük $\frac{1}{k^2} \neq 0$, tehát **elsőfajú szakadás (ugrás)**.
  - *Ha $x_0 = -\frac{1}{m}$ ($m \in \mathbb{N}$):* $h_2(-\frac{1}{m} - 0) = -\frac{1}{m} \cdot 1 = -\frac{1}{m} = h_2(-\frac{1}{m})$, míg $h_2(-\frac{1}{m} + 0) = -\frac{1}{m} \cdot \frac{m + 1}{m} = -\frac{m + 1}{m^2}$. Különbségük $\frac{1}{m^2} \neq 0$, tehát **elsőfajú szakadás (ugrás)**.
- *Az $x = 0$ pontban:* $0 \notin D(h_2)$, és $\lim_{x \to 0} h_2(x) = \lim_{x \to 0} \bigl(x \cdot h_1(x)\bigr) = 0 \cdot 1 = 0 \in \mathbb{R}$.
- **Válasz:** az $x = \frac{1}{k}$ ($k \in \mathbb{Z} \setminus \{0\}$) helyeken **elsőfajú szakadás (ugrás)** van, az $x = 0$ helyen pedig **megszüntethető szakadás** (a $h_2(0) := 0$ kiegészítéssel a $0$-ban folytonos, ld. 94. c)).

::: elmelet
**Elméleti háttér — szakadási helyek feltérképezése és lokális állandóság.**

*Szakadási jelöltek keresése.* Elemi folytonos függvényekből ($x^n, |x|, \sin x$, stb.) műveletekkel (összeg, szorzat, hányados, kompozíció) épített függvény automatikusan folytonos minden olyan pontban, ahol értelmezve van és a felépítő elemek is folytonosak. Így szakadás **kizárólag** két helyen léphet fel:
1. ahol valamilyen művelet elromlik (pl. a nevező $0$, mint a), b), c), d)-ben);
2. ahol a képlet „törik” (elágazás, $|\cdot|$, $\operatorname{sgn}$, egészrész $[g(x)]$ esetén ahol $g(x) \in \mathbb{Z}$).

*Figyelem a $0 \notin D$ esetre!* Egyes tankönyvek a szakadási helyet csak $D(f)$ pontjaira értelmezik, az Analízis 1 gyakorlati hagyomány viszont (amint az $\frac{x^3-1}{x-1}$ példa mutatja!) minden olyan pontot vizsgál, amelynek pontozott környezetében a függvény értelmezve van: ha $\lim_{x\to a} f(x) \in \mathbb{R}$, de $a \notin D(f)$, azt **megszüntethető szakadásnak** tekintjük. (Ha szigorúan csak $a \in D(f)$-re néznénk, a) és b)-nek $D(f)$-en egyetlen szakadási helye sem volna.)
:::

## 112. feladat

Következik-e abból, hogy $\forall n \in \mathbb{N}$-re $f_n \in C(\mathbb{R})$, hogy $f(x) \overset{\text{def}}{=} \inf_{n \in \mathbb{N}} f_n(x)$ is folytonos $\mathbb{R}$-en.

**Megoldás.**

**Nem következik.** Sőt még az is előfordulhat, hogy az infimum véges (értelmezhető valós függvényként), mégis szakad! (Továbbá az infimum általában még véges sem feltétlenül: $f_n(x) = -n$ esetén $\inf_{n \in \mathbb{N}} f_n(x) = -\infty$.)

**Konkrét ellenpélda (véges határfüggvénnyel):**
Minden $n \in \mathbb{N}$-re definiáljuk a következő „sátorfüggvényt”:
$$f_n(x) = \max(0,\ 1 - n|x|), \qquad x \in \mathbb{R}.$$
1. *Minden $f_n$ folytonos $\mathbb{R}$-en:* hiszen $x \mapsto 0$ és $x \mapsto 1 - n|x|$ folytonos $\mathbb{R}$-en, a 100. feladat szerint pedig két folytonos függvény maximuma is folytonos.
2. *Számítsuk ki az $f(x) = \inf_{n \in \mathbb{N}} f_n(x)$ értéket minden $x \in \mathbb{R}$-re:*
   - Ha $x = 0$: akkor minden $n \in \mathbb{N}$-re $f_n(0) = \max(0, 1) = 1$, tehát
     $$f(0) = \inf_{n \in \mathbb{N}} 1 = 1.$$
   - Ha $x \neq 0$: az arkhimédészi axióma szerint létezik olyan $N \in \mathbb{N}$, hogy $N \ge \frac{1}{|x|}$, azaz $1 - N|x| \le 0$. Ekkor $f_N(x) = \max(0, 1 - N|x|) = 0$. Mivel nyilván minden $n \in \mathbb{N}$-re $f_n(x) \ge 0$, így az infimum pontosan $0$:
     $$f(x) = \inf_{n \in \mathbb{N}} f_n(x) = 0 \qquad (x \neq 0).$$
Tehát
$$f(x) = \begin{cases} 1, & x = 0, \\ 0, & x \neq 0. \end{cases}$$
Ez a függvény az $x = 0$ pontban **nem folytonos**, mert $\lim_{x \to 0} f(x) = 0 \neq 1 = f(0)$ (megszüntethető szakadás). $\blacksquare$

*(Másik szép ellenpélda: $f_n(x) = \frac{1}{1 + nx^2} \in C(\mathbb{R})$, amelyre $f_n(0) = 1$, míg $x \neq 0$-ra $\inf_n f_n(x) = \lim_{n \to \infty} \frac{1}{1 + nx^2} = 0$ — ez még az $x$-ben is végtelen sokszor differenciálható!)*

::: elmelet
**Elméleti háttér — véges minimum vs. végtelen infimum és a félig folytonosság.**

*Miért romlik el végtelen sok függvénynél?* Véges sok folytonos függvénynél az $\varepsilon$-hoz tartozó $\delta$-t vehetjük a $\min\{\delta_1, \dots, \delta_k\}$-ként, ami pozitív marad. Végtelen sok $f_n$ esetén a $\delta_n$-ek alsó határa ($\inf_n \delta_n$) már lehet $0$ — itt a $f_n$ sátrak szélessége $\frac{2}{n} \to 0$, ezért $x = 0$ közelében nincs közös $\delta$!

*Félig folytonosság.* Bár folytonosság nem öröklődik, egy gyengébb tulajdonság mégis megmarad (ha $\inf f_n > -\infty$): folytonos függvények pontonkénti infimuma mindig **felülről félig folytonos** ($\limsup_{x \to a} f(x) \le f(a)$), vagyis a függvényérték legfeljebb „felfelé” ugorhat ki (ahogy $f(0) = 1 > 0$ is tette!). Hasonlóan folytonos függvények szuprémuma mindig **alulról félig folytonos**.

*Mikor marad meg a folytonosság?* Például akkor, ha $f_n$ **egyenletesen** konvergál (azaz $f_n$ és $\inf f_n$ között az eltérés $x$-től függetlenül tart $0$-hoz), vagy speciálisan **Dini tétele** szerint: ha $[a, b]$-n a folytonos $f_n$ sorozat monoton csökkenve ($f_1 \ge f_2 \ge \dots$) konvergál egy már *eleve folytonos* $f$ határfüggvényhez, akkor a konvergencia egyenletes.
:::

## 113*. feladat

Hány folytonos $\mathbb{R} \to \mathbb{R}$ függvény van? (Megszámlálható? Kontinuum sok? Még több?)

**Megoldás.**

A $C(\mathbb{R})$ folytonos $\mathbb{R} \to \mathbb{R}$ függvények halmazának számossága **pontosan kontinuum** ($|C(\mathbb{R})| = \mathfrak{c} = |\mathbb{R}| = 2^{\aleph_0}$). Ez ugyanannyi, mint a valós számoké, és (Cantor tétele szerint) szigorúan kevesebb, mint az összes $\mathbb{R} \to \mathbb{R}$ függvény halmazának számossága ($\mathfrak{c}^{\mathfrak{c}} = 2^{\mathfrak{c}}$).

Bizonyítsuk be a **Cantor–Bernstein-tétel** segítségével két egyenlőtlenséggel:

**1. Alsó becslés ($|C(\mathbb{R})| \ge \mathfrak{c}$):**
Minden $c \in \mathbb{R}$ valós számhoz rendeljük hozzá a $f_c(x) \equiv c$ konstans függvényt. Minden konstans függvény folytonos $\mathbb{R}$-en ($f_c \in C(\mathbb{R})$), és ha $c_1 \neq c_2$, akkor $f_{c_1}(0) = c_1 \neq c_2 = f_{c_2}(0)$, tehát $c \mapsto f_c$ injekció $\mathbb{R}$-ből $C(\mathbb{R})$-be. Így
$$\mathfrak{c} = |\mathbb{R}| \le |C(\mathbb{R})|.$$

**2. Felső becslés ($|C(\mathbb{R})| \le \mathfrak{c}$):**
A 101. feladat érvelése alapján (amely egész $\mathbb{R}$-en ugyanúgy működik, hiszen $\mathbb{Q}$ sűrű $\mathbb{R}$-ben): ha két folytonos függvény $f, g \in C(\mathbb{R})$ minden racionális pontban megegyezik ($f|_{\mathbb{Q}} = g|_{\mathbb{Q}}$), akkor minden valós pontban is megegyezik ($f = g$). Valóban, tetszőleges $x \in \mathbb{R}$-hez van $r_n \in \mathbb{Q}$, $r_n \to x$, amiből $f(x) = \lim f(r_n) = \lim g(r_n) = g(x)$.

Ez pontosan azt jelenti, hogy a leszűkítés leképezés:
$$\Phi : C(\mathbb{R}) \to \mathbb{R}^{\mathbb{Q}}, \qquad \Phi(f) = f|_{\mathbb{Q}}$$
**injektív** ($\mathbb{R}^{\mathbb{Q}}$ a $\mathbb{Q} \to \mathbb{R}$ függvények halmaza). Következésképpen $|C(\mathbb{R})| \le |\mathbb{R}^{\mathbb{Q}}|$.

Számítsuk ki $|\mathbb{R}^{\mathbb{Q}}|$-t! Mivel $|\mathbb{Q}| = \aleph_0 = |\mathbb{N}|$ és $|\mathbb{R}| = 2^{\aleph_0}$:
$$|\mathbb{R}^{\mathbb{Q}}| = |\mathbb{R}|^{|\mathbb{Q}|} = \left(2^{\aleph_0}\right)^{\aleph_0} = 2^{\aleph_0 \cdot \aleph_0} = 2^{\aleph_0} = \mathfrak{c}.$$
*(A $\aleph_0 \cdot \aleph_0 = \aleph_0$ azonosságot láttuk az 1. feladatlapon: $\mathbb{N} \times \mathbb{N}$ megszámlálható, azaz két megszámlálható indexpár egyetlen sorozatban kódolható — például egy valós számsorozat egyes elemei a kettedes jegyeikkel egy $\mathbb{N} \times \mathbb{N}$-es táblázatot alkotnak, amely egyetlen $0$–$1$ sorozatba, azaz egy valós számba fésülhető össze.)*

Így $\mathfrak{c} \le |C(\mathbb{R})| \le \mathfrak{c}$, ahonnan a **Cantor–Bernstein-tétel** szerint
$$|C(\mathbb{R})| = \mathfrak{c}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — miért olyan „ritkák” a folytonos függvények?**

*Kontinuum vs. $2^{\mathfrak{c}}$.* Az összes $\mathbb{R} \to \mathbb{R}$ függvény halmaza $\mathbb{R}^{\mathbb{R}}$, számossága $\mathfrak{c}^{\mathfrak{c}} = (2^{\aleph_0})^{\mathfrak{c}} = 2^{\aleph_0 \cdot \mathfrak{c}} = 2^{\mathfrak{c}}$, ami Cantor tétele szerint szigorúan nagyobb $\mathfrak{c}$-nél (hiszen minden $H \subseteq \mathbb{R}$ karakterisztikus függvényével $|\mathcal{P}(\mathbb{R})| = 2^{\mathfrak{c}} \le |\mathbb{R}^{\mathbb{R}}|$). A folytonosság tehát óriási megkötés: egy folytonos függvényt már a *megszámlálhatóan sok* racionális pontban felvett értékei egyértelműen meghatároznak, így a szabadsági fok $\mathfrak{c}$-ről $\aleph_0$-ra csökken.

*Ugyanez más függvényosztályokra:*
- *Polinomok $\mathbb{R}[x]$:* csak $\aleph_0$ (ha racionális együtthatós) vagy $\mathfrak{c}$ (ha valós együtthatós: $\bigcup_{n=0}^\infty \mathbb{R}^{n+1}$ számossága $\aleph_0 \cdot \mathfrak{c} = \mathfrak{c}$).
- *Monoton függvények:* szintén $\mathfrak{c}$ számosságúak! Ugyanis a megszámlálhatóan sok szakadási pontnál vett értékek és a $\mathbb{Q}$-beli értékek (vagy például a grafikon feletti $\mathbb{Q} \times \mathbb{Q}$ pontok halmaza) egyértelműen meghatározzák a monoton függvényt.
:::

## 114. feladat

Legyen $f \in C[0, 1]$, $f(0) = f(1) = 0$.

a) Mutassuk meg, hogy $f$-nek van $1/2$ hosszúságú vízszintes húrja, azaz $\exists x \in [0, 1/2]$, hogy $f(x + \frac12) = f(x)$.

b\*) Mutassuk meg, hogy $\forall n \in \mathbb{N}$-re $f$-nek van $1/n$ hosszúságú vízszintes húrja, azaz $\exists x \in [0, 1 - \frac1n]$, hogy $f(x + \frac1n) = f(x)$.

**Megoldás.**

**a) $1/2$ hosszúságú vízszintes húr:**
Definiáljuk a különbségfüggvényt a $[0, \frac{1}{2}]$ intervallumon:
$$g(x) = f\!\left(x + \frac{1}{2}\right) - f(x), \qquad x \in \left[0, \frac{1}{2}\right].$$
Mivel $x \mapsto x + \frac{1}{2}$ folytonos és $[0, \frac{1}{2}]$-et $[\frac{1}{2}, 1]$-re képezi, $f \in C[0, 1]$ miatt $g \in C[0, \frac{1}{2}]$.
Vizsgáljuk $g$ értékeit a két végpontban ($f(0) = f(1) = 0$ felhasználásával):
$$g(0) = f\!\left(\frac{1}{2}\right) - f(0) = f\!\left(\frac{1}{2}\right), \qquad g\!\left(\frac{1}{2}\right) = f(1) - f\!\left(\frac{1}{2}\right) = -f\!\left(\frac{1}{2}\right).$$
- Ha $f(\frac{1}{2}) = 0$, akkor $g(0) = 0$, vagyis $x = 0 \in [0, \frac{1}{2}]$ megoldás ($f(0) = f(\frac{1}{2}) = 0$).
- Ha $f(\frac{1}{2}) \neq 0$, akkor $g(0)$ és $g(\frac{1}{2}) = -g(0)$ szigorúan ellentétes előjelűek ($g(0) \cdot g(\frac{1}{2}) = -f(\frac{1}{2})^2 < 0$). A **Bolzano-tétel** szerint van $x \in (0, \frac{1}{2})$, amelyre $g(x) = 0$, vagyis $f(x + \frac{1}{2}) = f(x)$.

**b\*) $1/n$ hosszúságú vízszintes húr minden $n \in \mathbb{N}$-re:**
Ha $n = 1$, akkor $[0, 1 - \frac{1}{1}] = \{0\}$, és $x = 0$ jó: $f(0 + 1) = f(1) = 0 = f(0)$.

Legyen most $n \ge 2$ rögzített, és tekintsük a különbségfüggvényt a $[0, 1 - \frac{1}{n}]$ intervallumon:
$$g(x) = f\!\left(x + \frac{1}{n}\right) - f(x), \qquad x \in \left[0, 1 - \frac{1}{n}\right].$$
Ismét $g \in C[0, 1 - \frac{1}{n}]$. Tekintsük a $\frac{k}{n}$ ($k = 0, 1, \dots, n - 1$) pontokat (mivel $k \le n - 1 \implies \frac{k}{n} \le 1 - \frac{1}{n}$, mind benne vannak $g$ értelmezési tartományában). Számoljuk ki ezen $n$ darab érték összegét: az összeg **teleszkopikus**!
$$\sum_{k=0}^{n-1} g\!\left(\frac{k}{n}\right) = \sum_{k=0}^{n-1} \left(f\!\left(\frac{k + 1}{n}\right) - f\!\left(\frac{k}{n}\right)\right) = f\!\left(\frac{n}{n}\right) - f(0) = f(1) - f(0) = 0 - 0 = 0.$$
Mivel ennek a $n$ darab számnak az összege $0$:
- ha valamelyik $k$-ra $g(\frac{k}{n}) = 0$, akkor $x = \frac{k}{n} \in [0, 1 - \frac{1}{n}]$ már jó;
- ha egyik sem $0$, akkor nem lehet az összes tag pozitív (különben összegük $> 0$ volna), és nem lehet az összes tag negatív sem (különben összegük $< 0$ volna). Létezik tehát két index, $i, j \in \{0, \dots, n - 1\}$, hogy $g(\frac{i}{n}) > 0$ és $g(\frac{j}{n}) < 0$.
Mivel $g$ folytonos a $\frac{i}{n}$ és $\frac{j}{n}$ közötti zárt intervallumon (amely részhalmaza $[0, 1 - \frac{1}{n}]$-nek), a **Bolzano-tétel** szerint van közöttük egy $x \in (0, 1 - \frac{1}{n})$ pont, amelyre $g(x) = 0$, azaz $f(x + \frac{1}{n}) = f(x)$. $\blacksquare$

::: elmelet
**Elméleti háttér — a vízszintes húrok tétele (Paul Lévy, 1934).**

*Mi történik, ha $h$ nem $\frac{1}{n}$ alakú?* Meglepő módon a tétel **csak** $h = \frac{1}{n}$ ($n \in \mathbb{N}$) hosszúságokra igaz! Ha $h \in (0, 1)$ nem reciproka egyetlen pozitív egésznek sem ($\frac{1}{h} \notin \mathbb{N}$), akkor $\sin\left(\frac{\pi}{h}\right) \neq 0$, és az
$$f(x) = \sin^2\!\left(\frac{\pi x}{h}\right) - x \sin^2\!\left(\frac{\pi}{h}\right)$$
függvényre $f \in C[0, 1]$, $f(0) = 0$, $f(1) = \sin^2(\frac{\pi}{h}) - \sin^2(\frac{\pi}{h}) = 0$, ugyanakkor minden $x \in [0, 1 - h]$-ra a $\sin^2$ $\pi$-periodicitása miatt:
$$f(x + h) - f(x) = \sin^2\!\left(\frac{\pi x}{h} + \pi\right) - \sin^2\!\left(\frac{\pi x}{h}\right) - h\sin^2\!\left(\frac{\pi}{h}\right) = -h\sin^2\!\left(\frac{\pi}{h}\right) \neq 0,$$
tehát az ellenpélda grafikonján egyetlen $h$ hosszú vízszintes húr sincs! (Ez az éles választóvonal tette híressé Lévy tételét.)
:::

## 115. feladat

a) Adjunk meg olyan $f : [0, 1] \to [0, 1]$ függvényt, amely monoton és végtelen sok szakadási helye van.

b\*) Adjunk meg olyan $f : [0, 1] \to [0, 1]$ függvényt, amely monoton és a szakadási helyei sűrű halmazt alkotnak $[0, 1]$-ben.

**Megoldás.**

**a) Monoton függvény $[0, 1] \to [0, 1]$, végtelen sok szakadási hellyel:**
Definiáljunk egy a $0$ felé sűrűsödő lépcsőfüggvényt:
$$f(x) = \begin{cases} 0, & x = 0, \\ \dfrac{1}{n}, & \dfrac{1}{n + 1} < x \le \dfrac{1}{n} \quad (n \in \mathbb{N}). \end{cases}$$
Ellenőrizzük a tulajdonságokat:
1. *Jól-definiáltság és értékkészlet:* a $\left(\frac{1}{n+1}, \frac{1}{n}\right]$ ($n = 1, 2, \dots$) félig nyílt intervallumok páronként diszjunktak, és egyesítésük pontosan a $(0, 1]$ intervallum. Minden függvényérték $0$ vagy $\frac{1}{n} \in (0, 1]$, így $f : [0, 1] \to [0, 1]$.
2. *Monoton növő:* ha $0 < x_1 < x_2 \le 1$, és $x_1 \in \left(\frac{1}{n+1}, \frac{1}{n}\right]$, $x_2 \in \left(\frac{1}{m+1}, \frac{1}{m}\right]$, akkor $\frac{1}{n+1} < x_1 < x_2 \le \frac{1}{m} \implies m < n + 1 \implies m \le n$ (egészek miatt), tehát $f(x_1) = \frac{1}{n} \le \frac{1}{m} = f(x_2)$. Emellett $f(0) = 0 < f(x)$ ($x > 0$).
3. *Szakadási helyei:* minden $n \ge 2$ egészre az $x_n = \frac{1}{n} \in (0, 1)$ pontban:
   $$f\!\left(\frac{1}{n} - 0\right) = \frac{1}{n} = f\!\left(\frac{1}{n}\right), \qquad f\!\left(\frac{1}{n} + 0\right) = \frac{1}{n - 1} \neq \frac{1}{n},$$
   tehát $f$ az $\frac{1}{2}, \frac{1}{3}, \frac{1}{4}, \dots$ pontok mindegyikében ugrik — vagyis **végtelen sok szakadási helye van**. *(Érdekességként: $1$-ben balról folytonos, és $0$-ban jobbról folytonos, mert $\frac{1}{n+1} < x \le \frac{1}{n} \implies f(x) = \frac{1}{n} < 2x \to 0 = f(0)$.)*

**b\*) Monoton függvény $[0, 1] \to [0, 1]$, amelynek szakadási helyei sűrűek $[0, 1]$-ben:**
Mivel $\mathbb{Q} \cap (0, 1)$ megszámlálhatóan végtelen halmaz, soroljuk fel az összes elemét egy bijektív sorozatba: $q_1, q_2, q_3, \dots$ (tehát minden $r \in \mathbb{Q} \cap (0, 1)$ pontosan egy $n$ indexhez tartozik). Definiáljuk $f$-et a következőképpen:
$$f(x) = \sum_{\substack{n \in \mathbb{N} \\ q_n < x}} \frac{1}{2^n}, \qquad x \in [0, 1].$$
*(Üres összeg értéke $0$, vagyis $f(0) = 0$.)*

Ellenőrizzük minden egyes feltételt!
1. *Jól-definiáltság és értékkészlet ($[0, 1]$):* Mivel $\sum_{n=1}^\infty \frac{1}{2^n} = 1$ abszolút konvergens mértani sor, bármely $I \subseteq \mathbb{N}$ részhalmazra $\sum_{n \in I} \frac{1}{2^n}$ konvergens (a részletösszegei monoton nőnek és felülről $1$-gyel korlátosak), és értéke $[0, 1]$-ben van ($f(0) = 0$, $f(1) = \sum_{n=1}^\infty \frac{1}{2^n} = 1$).
2. *Szigorúan monoton növő:* ha $0 \le x < y \le 1$, akkor a racionális számok sűrűsége miatt létezik olyan $q_k \in \mathbb{Q} \cap (0, 1)$, hogy $x < q_k < y$. Ekkor $\{n : q_n < x\} \subsetneq \{n : q_n < y\}$ (mert $k$ az utóbbiba beleesik, az előbbibe nem), és mivel minden tag pozitív ($\frac{1}{2^n} > 0$),
   $$f(y) - f(x) = \sum_{x \le q_n < y} \frac{1}{2^n} \ge \frac{1}{2^k} > 0,$$
   azaz $f(x) < f(y)$.
3. *Minden $q_k \in \mathbb{Q} \cap (0, 1)$ szakadási hely:* tetszőleges $x > q_k$ esetén $q_k$ maga is benne van a $q_n < x$ feltételben (míg a $q_n < q_k$ feltételben még nincs benne!), így
   $$f(x) \ge f(q_k) + \frac{1}{2^k} \qquad (\forall x \in (q_k, 1]).$$
   Ezért a jobb oldali határértékre $f(q_k + 0) \ge f(q_k) + \frac{1}{2^k} > f(q_k)$, vagyis $f$ minden $q_k$ pontban **szakad** (pontosabban ugrása van).
   Mivel $\mathbb{Q} \cap (0, 1)$ sűrű $[0, 1]$-ben, a szakadási helyek halmaza (amely legalább $\mathbb{Q} \cap (0, 1)$-et tartalmazza) sűrű $[0, 1]$-ben. $\blacksquare$

*(Kiegészítés: megmutatható, hogy ez a függvény pontosan az irracionális pontokban — valamint $0$-ban és $1$-ben — folytonos, és minden $q_k$-ban balról folytonos, az ugrása pedig pontosan $\frac{1}{2^k}$! Valóban, adott $x \in [0, 1] \setminus (\mathbb{Q} \cap (0, 1))$ és $\varepsilon > 0$ esetén válasszunk $N$-et úgy, hogy $\sum_{n > N} 2^{-n} = 2^{-N} < \varepsilon$. A véges sok $q_1, \dots, q_N$ ponttól pozitív $\delta$ távolságban van $x$; ha $|y - x| < \delta$, akkor $x$ és $y$ között egyik $q_1, \dots, q_N$ sem eshet, így $|f(y) - f(x)| \le \sum_{n > N} 2^{-n} < \varepsilon$.)*

::: elmelet
**Elméleti háttér — monoton függvények szakadási halmazának jellemzése.**

*Teljes jellemzés.* Tudjuk, hogy tetszőleges monoton függvénynek csak elsőfajú (ugrási) szakadásai lehetnek, és ezek halmaza mindig **legfeljebb megszámlálható**. A 115. b) feladat bizonyítja ennek megfordítását: **bármely** megszámlálható $S \subseteq (a, b)$ halmaz előáll egy monoton függvény szakadási helyeinek pontos halmazaként! Ehhez elég venni az $S = \{a_1, a_2, \dots\}$ felsorolását és egy pozitív tagú konvergens sort ($\sum c_n < \infty$), majd képezni az $f(x) = \sum_{a_n < x} c_n$ „ugrásfüggvényt”: pontosan az $a_n$ pontokban fog szakadni, mégpedig $c_n$ nagyságú ugrással.
:::

## 116*. feladat

Bizonyítsuk be, hogy bármely $f : \mathbb{R} \to \mathbb{R}$ függvény elsőfajú szakadási helyeinek halmaza megszámlálható.

**Megoldás.**

*(Megjegyzés a terminológiáról: az Analízis 1 gyakorlatokon az elsőfajú szakadások közé soroljuk az **ugrást** és néha a **megszüntethető szakadást** is — vagyis minden olyan $a \in \mathbb{R}$ szakadási helyet, ahol mindkét féloldali határérték, $f(a - 0)$ és $f(a + 0)$ létezik és véges. A lenti bizonyítás *mindkét* típust lefedi egyszerre!)*

Jelölje $E$ az összes olyan $a \in \mathbb{R}$ pont halmazát, ahol $f(a - 0) \in \mathbb{R}$ és $f(a + 0) \in \mathbb{R}$ létezik és véges, de $f$ nem folytonos $a$-ban. Bontsuk fel $E$-t négy részhalmazra:
1. $E_1 = \{a \in E : f(a - 0) < f(a + 0)\}$,
2. $E_2 = \{a \in E : f(a - 0) > f(a + 0)\}$,
3. $E_3 = \{a \in E : f(a - 0) = f(a + 0) < f(a)\}$,
4. $E_4 = \{a \in E : f(a - 0) = f(a + 0) > f(a)\}$.

Ha $f(a - 0) = f(a + 0) = f(a)$, akkor $f$ folytonos $a$-ban, tehát $E = E_1 \cup E_2 \cup E_3 \cup E_4$. Ha mindegyik $E_i$-ről igazoljuk, hogy legfeljebb megszámlálható (azaz injektíven leképezhető a megszámlálható $\mathbb{Q}^3 = \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}$ halmazba), akkor uniójukként $E$ is legfeljebb megszámlálható.

- **$E_1$ megszámlálhatósága:**
  Minden $a \in E_1$-re $f(a - 0) < f(a + 0)$. A racionális számok sűrűsége miatt válasszunk először egy $r \in \mathbb{Q}$-t úgy, hogy
  $$f(a - 0) < r < f(a + 0).$$
  A féloldali határértékek definíciója és $\mathbb{Q}$ sűrűsége szerint léteznek $p, q \in \mathbb{Q}$, $p < a < q$ úgy, hogy
  $$f(x) < r \quad (\forall x \in (p, a)), \qquad \text{és} \qquad f(x) > r \quad (\forall x \in (a, q)).$$
  Rendeljük $a$-hoz a $\Phi(a) = (p, q, r) \in \mathbb{Q}^3$ racionális számhármast.
  *Bizonyítjuk, hogy $\Phi : E_1 \to \mathbb{Q}^3$ injektív:* Tegyük fel indirekt, hogy két különböző pontra, $a < b \in E_1$-re $\Phi(a) = \Phi(b) = (p, q, r)$. Ekkor $p < a < b < q$. Válasszunk tetszőlegesen egy $x \in (a, b)$ pontot (pl. $x = \frac{a + b}{2}$).
  - Mivel $a < x < b < q$, az $a$-hoz tartozó feltétel szerint $x \in (a, q)$, tehát $f(x) > r$.
  - Mivel $p < a < x < b$, a $b$-hez tartozó feltétel szerint $x \in (p, b)$, tehát $f(x) < r$.
  Ez $r < f(x) < r$ ellentmondás! Így $\Phi$ injektív, tehát $|E_1| \le |\mathbb{Q}^3| = \aleph_0$.

- **$E_2$ megszámlálhatósága:**
  $E_2(f) = E_1(-f)$, hiszen $(-f)(a \pm 0) = -f(a \pm 0)$, tehát az előző pontot $-f$-re alkalmazva $E_2$ is legfeljebb megszámlálható.

- **$E_3$ megszámlálhatósága:**
  Minden $a \in E_3$-ra $L = f(a - 0) = f(a + 0) < f(a)$. Válasszunk $\mathbb{Q}$ sűrűsége révén $r \in \mathbb{Q}$-t úgy, hogy
  $$L < r < f(a).$$
  Mivel $\lim_{x \to a} f(x) = L < r$, van $a$-nak olyan $(p, q)$ ($p, q \in \mathbb{Q}$, $p < a < q$) környezete, hogy minden $x \in (p, q) \setminus \{a\}$ pontban $f(x) < r$. Rendeljük $a$-hoz a $\Psi(a) = (p, q, r) \in \mathbb{Q}^3$ hármast.
  *Bizonyítjuk, hogy $\Psi : E_3 \to \mathbb{Q}^3$ injektív:* ha $a \neq b \in E_3$ és $\Psi(a) = \Psi(b) = (p, q, r)$, akkor $p < b < q$ és $b \neq a$, tehát $b \in (p, q) \setminus \{a\}$. Emiatt az $a$-hoz tartozó feltétel szerint $f(b) < r$, miközben a $b$-hez tartozó választás alapján $f(b) > r$ — ellentmondás! Így $|E_3| \le |\mathbb{Q}^3| = \aleph_0$.

- **$E_4$ megszámlálhatósága:**
  $E_4(f) = E_3(-f)$, így az előző pontot $-f$-re alkalmazva $E_4$ is legfeljebb megszámlálható.

Következésképpen $E = E_1 \cup E_2 \cup E_3 \cup E_4$ négy legfeljebb megszámlálható halmaz egyesítéseként legfeljebb megszámlálható. $\blacksquare$

::: elmelet
**Elméleti háttér — a „racionális tanúk” módszere és az ugrásfüggvények.**

*A tanú-módszer szerkezete.* A topológiában és a valós analízisben ez az egyik legszebb általános trükk: amikor egy valós halmaz megszámlálhatóságát akarjuk belátni, minden pontjához hozzárendelünk véges sok racionális számot (egy kis környezet határait és egy elválasztó szintet), majd megmutatjuk, hogy **két különböző pont nem kaphatja ugyanazt a racionális kódot**. Mivel a véges hosszú racionális sorozatok halmaza ($\mathbb{Q}^k$) megszámlálható, az injektivitás rögtön adja a megszámlálhatóságot!

*Hogyan viszonyul a monoton függvények tételéhez?* Monoton függvénynél a határértékek eleve léteznek mindenütt, így csak $E_1$ (vagy csak $E_2$) fordulhat elő, és ott még az sem kell, hogy $\mathbb{Q}^3$-ba képezzünk: egyetlen $r \in \mathbb{Q}$ is elég, mert az intervallumok eleve diszjunktak. Tetszőleges $f$-nél nincs monotonitás, ezért átfedhetik egymást az ugrás-szintek, és kellenek a $(p, q)$ intervallumhatárok is a $\mathbb{Q}^3$-ban.

*Másodfajú szakadások:* ha a végtelen vagy nem létező féloldali határértéket is megengedjük, a szakadási pontok halmaza már lehet kontinuum sok is (pl. a Dirichlet-függvény az egész $\mathbb{R}$-en szakad).
:::

## 117. feladat

Mutassuk meg, hogy ha $f \in C(\mathbb{R})$ és $\lim\limits_{x \to \infty} f(x) = \lim\limits_{x \to -\infty} f(x)$, akkor $f$-nek vagy van legnagyobb, vagy van legkisebb értéke. (Mindkettő nem feltétlenül.)

**Megoldás.**

Jelölje $L \in \overline{\mathbb{R}} = \mathbb{R} \cup \{-\infty, +\infty\}$ a közös határértéket:
$$L = \lim_{x \to +\infty} f(x) = \lim_{x \to -\infty} f(x).$$
Vizsgáljuk külön a véges és a végtelen eseteket!

**1. eset: $L \in \mathbb{R}$ (véges közös határérték):**
- *Ha $f(x) = L$ minden $x \in \mathbb{R}$-re* (konstans függvény): akkor minden pontban felveszi mind a legnagyobb, mind a legkisebb értékét ($L$-t).
- *Ha $f \not\equiv L$:* létezik $x_0 \in \mathbb{R}$, hogy $f(x_0) \neq L$.
  - Tegyük fel először, hogy $f(x_0) > L$. Legyen $\varepsilon = f(x_0) - L > 0$. Mivel $\lim_{x \to +\infty} f(x) = L$ és $\lim_{x \to -\infty} f(x) = L$, léteznek $K_1, K_2 \in \mathbb{R}$, hogy $x > K_1 \implies f(x) < L + \varepsilon = f(x_0)$, illetve $x < K_2 \implies f(x) < L + \varepsilon = f(x_0)$.
    Válasszuk a $K = \max\{|K_1|,\ |K_2|,\ |x_0|\} \ge 0$ küszöböt. Ekkor:
    - minden $|x| > K$ pontban $f(x) < f(x_0)$;
    - $x_0 \in [-K, K]$, és mivel $f \in C[-K, K]$, a **Weierstrass-tétel** szerint létezik olyan $c \in [-K, K]$, hogy
      $$f(c) = \max_{x \in [-K, K]} f(x).$$
    Ebből következik, hogy $f(c) \ge f(x_0)$ (mivel $x_0 \in [-K, K]$). Másrészt minden $|x| > K$-ra $f(x) < f(x_0) \le f(c)$. Tehát **$f(c) \ge f(x)$ minden $x \in \mathbb{R}$-re**, vagyis $f$-nek létezik **legnagyobb értéke** (abszolút maximuma).
  - Ha $f(x_0) < L$, akkor pontosan ugyanígy (vagy a $-f$ függvényre alkalmazva az előzőt) látható, hogy $f$-nek van **legkisebb értéke** (abszolút minimuma).

**2. eset: $L = +\infty$ (vagy $L = -\infty$):**
- Ha $L = +\infty$: rögzítsük $x_0 = 0$-t (és $y_0 = f(0)$-t). Mivel $\lim_{x \to \pm\infty} f(x) = +\infty$, létezik $K \ge 0$ úgy, hogy minden $|x| > K$-ra $f(x) > f(0)$. A $[-K, K]$ korlátos zárt intervallumon $f$ folytonos, így a **Weierstrass-tétel** szerint van $c \in [-K, K]$, amelyre $f(c) = \min_{x \in [-K, K]} f(x) \le f(0)$. Ekkor $|x| > K$-ra $f(x) > f(0) \ge f(c)$, így **$f(c)$ az $f$ legkisebb értéke** az egész $\mathbb{R}$-en.
- Ha $L = -\infty$: az előző gondolatmenet $-f$-re alkalmazva megadja, hogy $f$-nek van **legnagyobb értéke** $\mathbb{R}$-en.

**Nem feltétlenül van mindkettő (ellenpéldák):**
- *Van maximum, nincs minimum:* $f(x) = \dfrac{1}{1 + x^2}$. Ekkor $f \in C(\mathbb{R})$, $\lim_{x \to \pm\infty} f(x) = 0$, legnagyobb értéke $f(0) = 1$, de mivel $f(x) > 0$ minden $x$-re és $\inf f = 0$, legkisebb értéke nincs.
- *Van minimum, nincs maximum:* $f(x) = x^2$. Ekkor $f \in C(\mathbb{R})$, $\lim_{x \to \pm\infty} f(x) = +\infty$, legkisebb értéke $f(0) = 0$, de nem korlátos felülről, így legnagyobb értéke nincs. $\blacksquare$

::: elmelet
**Elméleti háttér — kompaktifikáció és a Weierstrass-tétel kiterjesztése.**

*Mi a közös lényege az összes esetnek?* A Weierstrass-tétel közvetlenül csak korlátos, zárt $[a, b]$ intervallumon működik. Azonban ha a függvény a végtelenbe kimenve „rosszabb” (kisebb, ha maximumot keresünk; nagyobb, ha minimumot keresünk), mint egyetlen konkrét pontban felvett értéke, akkor a keresés egy elég nagy $[-K, K]$ korlátos, zárt intervallumra szűkíthető le — mert a külvilágon már úgysem nyerhet!

*Páros fokú polinomok következménye.* Minden pozitív főegyütthatós, páros fokú polinom ($p(x) = a_{2k}x^{2k} + \dots + a_0$, $a_{2k} > 0$) kielégíti a $\lim_{x \to \pm\infty} p(x) = +\infty$ feltételt, tehát a 2. eset alapján mindig van abszolút minimuma $\mathbb{R}$-en (ezt az algebra alaptételének egyes bizonyításaiban is használják!).
:::

## Röpzhra

**Definíciók:** szakadási helyek.

**Tételek:** folytonosság/határérték és kompozíció, folytonosság és korlátosság, Weierstrass és Bolzano–Darboux tétel, folytonos függvények értékkészlete, inverz függvény folytonossága, monoton függvények féloldali határértékei és szakadási helyei, konvexitás és folytonosság ($h_{a,b}$-s lemma is).

### Definíciók és tételek kidolgozása

#### Definíciók

- **Szakadási helyek osztályozása:** Legyen $f$ értelmezve az $x_0$ egy pontozott környezetében. Ha $f$ nem folytonos $x_0$-ban (vagy $x_0 \notin D(f)$), akkor $x_0$ **szakadási hely**.
  - **Megszüntethető szakadás:** létezik a véges $\lim_{x \to x_0} f(x) = L \in \mathbb{R}$ határérték, de vagy $x_0 \notin D(f)$, vagy $f(x_0) \ne L$.
  - **Elsőfajú szakadás (ugrás):** léteznek a véges egyoldali határértékek: $f(x_0 - 0) = \lim_{x \to x_0 - 0} f(x) \in \mathbb{R}$ és $f(x_0 + 0) = \lim_{x \to x_0 + 0} f(x) \in \mathbb{R}$, de $f(x_0 - 0) \ne f(x_0 + 0)$. Az ugrás nagysága: $|f(x_0 + 0) - f(x_0 - 0)|$. *(Megjegyzés: egyes tárgyalások a megszüntethető szakadást is az elsőfajúak közé sorolják, mivel ott is mindkét egyoldali határérték véges.)*
  - **Másodfajú szakadás (lényeges szakadás):** a két egyoldali határérték közül legalább az egyik nem létezik vagy nem véges ($\pm\infty$).

#### Tételek

- **Folytonosság / határérték és kompozíció:** Ha $g$ folytonos az $u_0 = f(x_0)$ pontban, és $f$ folytonos az $x_0$ pontban, akkor $g \circ f$ is folytonos az $x_0$ pontban. Határértékre: ha $\lim_{x \to x_0} f(x) = u_0$ és $g$ folytonos $u_0$-ban (vagy $\lim_{u \to u_0} g(u) = c$ és $f(x) \neq u_0$ az $x_0$ egy pontozott környezetében), akkor $\lim_{x \to x_0} g(f(x)) = g(u_0)$ (illetve $c$).
- **Folytonosság és korlátosság (lokális és globális):**
  - *Lokális:* Ha $f$ folytonos az $x_0$ pontban, akkor $x_0$-nak létezik olyan környezete, amelyben $f$ korlátos.
  - *Globális (Weierstrass I.):* Korlátos és zárt $[a, b]$ intervallumon folytonos függvény korlátos: $\exists K > 0: \forall x \in [a, b]: |f(x)| \le K$.
- **Weierstrass-tétel (szélsőértéktétel):** Ha $f \in C[a, b]$, akkor $f$ felveszi a maximumát és minimumát $[a, b]$-n, azaz léteznek $\xi_{\min}, \xi_{\max} \in [a, b]$ pontok, hogy minden $x \in [a, b]$-re $f(\xi_{\min}) \le f(x) \le f(\xi_{\max})$.
- **Bolzano–Darboux-tétel (közbülsőérték-tétel):** Ha $f \in C[a, b]$ és $f(a) < c < f(b)$ (vagy fordítva), akkor létezik olyan $\xi \in (a, b)$, amelyre $f(\xi) = c$.
- **Folytonos függvények értékkészlete:** Ha $I \subseteq \mathbb{R}$ tetszőleges intervallum és $f \in C(I)$, akkor az értékkészlet $f(I)$ is intervallum. Speciálisan ha $I = [a, b]$ korlátos és zárt, akkor $f([a, b]) = [\min f, \max f]$ is korlátos és zárt intervallum.
- **Inverz függvény folytonossága:** Ha $f$ egy $I$ intervallumon értelmezett szigorúan monoton és folytonos függvény, akkor $J = f(I)$ is intervallum, és az $f^{-1} : J \to I$ inverz függvény létezik, szigorúan monoton (ugyanolyan irányban), és folytonos $J$-n.
- **Monoton függvények féloldali határértékei és szakadási helyei:** Ha $f$ monoton egy $(a, b)$ intervallumon, akkor minden $x_0 \in (a, b)$ pontban léteznek a véges egyoldali határértékek: monoton növő $f$-re $f(x_0 - 0) = \sup_{x < x_0} f(x) \le f(x_0) \le \inf_{x > x_0} f(x) = f(x_0 + 0)$. Következésképpen monoton függvénynek csak elsőfajú (ugrási) szakadási helyei lehetnek, és a szakadási helyek halmaza legfeljebb megszámlálható.
- **Konvexitás és folytonosság ($h_{a,b}$-s lemma):** Legyen $h_{a,b}(x) = f(a) + \frac{f(b) - f(a)}{b - a}(x - a)$ az $(a, f(a))$ és $(b, f(b))$ pontokon átmenő húr egyenese.
  - *Lemma:* Ha $f$ konvex az $I$ intervallumon, $a, b \in I$, $a < b$, akkor $x \in (a, b)$ esetén $f(x) \le h_{a,b}(x)$, míg $x \in I \setminus [a, b]$ esetén $f(x) \ge h_{a,b}(x)$ (a húr $[a, b]$-n a függvény fölött, azon kívül alatta van).
  - *Tétel:* Ha $f$ konvex az $I$ **nyílt** intervallumon, akkor $f \in C(I)$. *(Bizonyítás: $c \in I$-hez válasszunk $a < c < b$ pontokat $I$-ből; $x \in (c, b)$ esetén a lemma és a konvexitás szerint $h_{a,c}(x) \le f(x) \le h_{c,b}(x)$, és $x \to c + 0$ esetén mindkét lineáris szélső tag $f(c)$-hez tart, így a rendőrelv szerint $f$ jobbról folytonos $c$-ben; balról hasonlóan.)* Zárt intervallum végpontjában a konvex függvény nem feltétlenül folytonos (felfelé ugorhat).
