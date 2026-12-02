# Analízis 1 – 13. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Házi feladat (a 12. feladatlapról):** 122. a), 123., 125., 126.

Alapfogalmak és tételek a feladatsorhoz:

- **A differenciálhányados (derivált) definíciója:** $f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a} = \lim_{h \to 0} \frac{f(a+h) - f(a)}{h}$, féloldali deriváltak ($f'_+(a), f'_-(a)$), folytonosság mint szükséges feltétel.
- **Geometriai jelentés és érintő:** érintő egyenlete $y = f'(a)(x - a) + f(a)$, görbék metszésszöge.
- **Alapvető differenciálási szabályok és elemi deriváltak:** $(x^n)' = nx^{n-1}$ indukcióval, $(\sqrt{x})' = \frac{1}{2\sqrt{x}}$, $\lim_{h \to 0} \frac{\log(1+h)}{h} = 1$, $f^*$-os ekvivalencia és láncszabály.
- **Differenciálhatóság vizsgálata nevezetes pontokban:** töréspontok, ugrások és torlódási pontok, Riemann-függvény differenciálhatatlansága.

## 127. feladat

a) $\displaystyle\lim_{x \to 1} \frac{x^{2026} - 1}{x - 1} = ?$; b) $\displaystyle\lim_{h \to 0} \frac{\frac{1}{2 + h} - \frac12}{h} = ?$ Milyen differenciálhányadosokat számoltunk ki e határértékekkel?

**Megoldás.**

**a)** Az $x = 1$ helyettesítés „$\frac{0}{0}$” határozatlan alakot ad. Alkalmazzuk az $x^n - 1 = (x - 1)(x^{n-1} + x^{n-2} + \dots + x + 1)$ algebrai azonosságot ($n = 2026$ esetén, $x \neq 1$-re):
$$\frac{x^{2026} - 1}{x - 1} = \frac{(x - 1)(x^{2025} + x^{2024} + \dots + x + 1)}{x - 1} = x^{2025} + x^{2024} + \dots + x + 1.$$
Mivel a jobb oldal egy $2026$ tagú polinom (tehát mindenütt folytonos), az $x \to 1$ határérték behelyettesítéssel kapható:
$$\lim_{x \to 1} \frac{x^{2026} - 1}{x - 1} = \underbrace{1 + 1 + \dots + 1}_{2026\text{ darab}} = \mathbf{2026}.$$
*Melyik derivált ez?* Ha $f(x) = x^{2026}$, akkor $f(1) = 1$, így ez pontosan a $\lim_{x \to 1} \frac{f(x) - f(1)}{x - 1}$ differenciahányados határértéke, vagyis az **$f(x) = x^{2026}$ függvény $x = 1$ helyen vett deriváltja: $f'(1) = 2026$**.

**b)** Szintén „$\frac{0}{0}$” alak ($h \neq 0$, és $2$ egy kis környezetében $2 + h \neq 0$, azaz $h \neq -2$). Hozzuk közös nevezőre a számlálót:
$$\frac{\frac{1}{2 + h} - \frac{1}{2}}{h} = \frac{\frac{2 - (2 + h)}{2(2 + h)}}{h} = \frac{-h}{2(2 + h)h} = -\frac{1}{2(2 + h)} \qquad (h \neq 0, -2).$$
Mivel $h \mapsto -\frac{1}{2(2 + h)}$ folytonos $h = 0$-ban:
$$\lim_{h \to 0} \frac{\frac{1}{2 + h} - \frac{1}{2}}{h} = -\frac{1}{2(2 + 0)} = \mathbf{-\frac{1}{4}}.$$
*Melyik derivált ez?* Ha $g(x) = \frac{1}{x}$, akkor $g(2) = \frac{1}{2}$, így ez pontosan $\lim_{h \to 0} \frac{g(2 + h) - g(2)}{h}$, vagyis a **$g(x) = \frac{1}{x}$ függvény $x = 2$ helyen vett deriváltja: $g'(2) = -\frac{1}{4}$** (összhangban azzal, hogy $(x^{-1})' = -x^{-2}$).

::: elmelet
**Elméleti háttér — a derivált mint differenciahányados határértéke.**

Egy $f$ függvény $a$-beli differenciálhányadosa (deriváltja) két egyenértékű alakban írható fel:
$$f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a} = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h}$$
(a két alak között a $h = x - a$ helyettesítés teremt kapcsolatot). Geometriailag a differenciahányados az $(a, f(a))$ és $(x, f(x))$ pontokat összekötő **szelő meredeksége**; ahogy $x \to a$, a szelők határhelyzete az érintő egyenes lesz, meredeksége $f'(a)$.
:::

## 128. feladat

Legyen $f(x) = x^2$, ha $x \le 1$ és $f(x) = ax + b$ ha $x > 1$. Milyen $a$ és $b$ esetén lesz $f$ mindenütt differenciálható?

**Megoldás.**

Először nézzük meg az $x \neq 1$ pontokat!
- Ha $x < 1$, akkor $x$ egy kis nyílt környezetében $f(t) = t^2$ polinom, így $f$ differenciálható $x$-ben és $f'(x) = 2x$.
- Ha $x > 1$, akkor $x$ egy kis nyílt környezetében $f(t) = at + b$ polinom, így $f$ differenciálható $x$-ben és $f'(x) = a$.

Tehát kizárólag a csatlakozási pont, az **$x_0 = 1$** vizsgálata szükséges. Itt $f(1) = 1^2 = 1$.

1. **Szükséges feltétel — folytonosság $x_0 = 1$-ben:**
   Mivel minden differenciálható függvény folytonos, ahhoz hogy $f$ differenciálható legyen $1$-ben, szükségszerűen fenn kell állnia, hogy
   $$\lim_{x \to 1 + 0} f(x) = f(1) \iff \lim_{x \to 1 + 0} (ax + b) = 1 \iff a + b = 1.$$
   *(Balról automatikusan teljesül: $\lim_{x \to 1 - 0} x^2 = 1 = f(1)$.)*

2. **Féloldali deriváltak egyenlősége:**
   - *Bal oldali derivált ($h \to 0 - 0$, azaz $1 + h < 1$):*
     $$\frac{f(1 + h) - f(1)}{h} = \frac{(1 + h)^2 - 1}{h} = \frac{1 + 2h + h^2 - 1}{h} = 2 + h \xrightarrow{h \to 0 - 0} 2,$$
     tehát $f'_-(1) = 2$ (bármely $a, b$-re).
   - *Jobb oldali derivált ($h \to 0 + 0$, azaz $1 + h > 1$):* az $a + b = 1 \iff b = 1 - a$ folytonossági feltétel mellett:
     $$\frac{f(1 + h) - f(1)}{h} = \frac{a(1 + h) + b - 1}{h} = \frac{(a + b - 1) + ah}{h} = \frac{ah}{h} = a \xrightarrow{h \to 0 + 0} a,$$
     tehát $f'_+(1) = a$. *(Megjegyzés: ha $a + b \neq 1$, akkor a jobb oldali hányados $\frac{(a+b-1) + ah}{h}$ nem véges határértékű, hanem $\pm\infty$-hez tart.)*

Mivel $\exists f'(1) \iff \exists f'_-(1),\ \exists f'_+(1)$ és $f'_-(1) = f'_+(1)$, pontosan akkor létezik $f'(1)$, ha:
$$a = 2 \qquad \text{és} \qquad b = 1 - a = -1.$$
*(Ekkor $f'(1) = 2$, és a jobb oldali lineáris ág az $y = 2x - 1$ egyenes, ami pontosan az $y = x^2$ parabola $(1, 1)$ pontbeli érintője!)*

**Válasz:** **$a = 2$ és $b = -1$** esetén lesz $f$ mindenütt differenciálható $\mathbb{R}$-en.

::: elmelet
**Elméleti háttér — szakaszonként definiált függvények sima csatlakoztatása.**

*(Vigyázat — tipikus hiba!)* Nem elég pusztán a két ág deriváltképletét egyenlővé tenni ($2 \cdot 1 = a \implies a = 2$)! Ha például $a = 2, b = 5$, akkor mindkét oldalon létezik a függvény deriváltjának határértéke ($\lim_{x\to 1^-} f'(x) = 2 = \lim_{x\to 1^+} f'(x)$), mégsem differenciálható (sőt nem is folytonos!) az $1$-ben, mert $f$ ugrik $1$-ről $7$-re. Mindig ellenőrizni kell a **folytonosságot** is a csatlakozási pontban!
:::

## 129. feladat

$\displaystyle\lim_{h \to 0+0} \frac{\log(1 + h)}{h} = ?$

**Megoldás.**

*(Itt $\log$ a természetes alapú logaritmust, azaz $\ln$-t jelöli.)*

Használjuk a logaritmus hatványra vonatkozó azonosságát ($c \log A = \log(A^c)$, itt $h > 0$ és $1 + h > 0$):
$$\frac{\log(1 + h)}{h} = \frac{1}{h}\log(1 + h) = \log\!\left((1 + h)^{1/h}\right).$$
Tekintsük a belső kifejezés határértékét $h \to 0 + 0$ esetén! Az $x = \frac{1}{h}$ helyettesítéssel: ahogy $h \to 0 + 0$, úgy $x \to +\infty$, tehát:
$$\lim_{h \to 0 + 0} (1 + h)^{1/h} = \lim_{x \to +\infty} \left(1 + \frac{1}{x}\right)^x = e$$
(hiszen $\left[\frac{1}{x}\right] \le x < \left[\frac{1}{h}\right] + 1$ segítségével az $\left(1 + \frac{1}{n}\right)^n \to e$ definícióból rendőrelvvel adódik).

Mivel a $\log : (0, +\infty) \to \mathbb{R}$ függvény **folytonos** az $e > 0$ pontban, az összetett függvény határértékére vonatkozó tétel szerint a $\log$ felcserélhető a határértékkel:
$$\lim_{h \to 0 + 0} \frac{\log(1 + h)}{h} = \lim_{h \to 0 + 0} \log\!\left((1 + h)^{1/h}\right) = \log\!\left(\lim_{h \to 0 + 0} (1 + h)^{1/h}\right) = \log e = \mathbf{1}.$$

*(Értelmezés deriváltként: ez éppen a $\log x$ függvény jobb oldali deriváltja az $x = 1$ helyen, $\log'_+(1) = 1$. Ugyanezzel a módszerrel $h \to 0 - 0$ esetén is $(1+h)^{1/h} \to e$, tehát $\log'(1) = 1$, amiből tetszőleges $x > 0$-ra $(\log x)' = \frac{1}{x}$.)*

::: elmelet
**Elméleti háttér — miért természetes az $e$ alap?**

Tetszőleges $a > 0, a \neq 1$ alapra ugyanez a számolás a $\lim_{h \to 0} \frac{\log_a(1 + h)}{h} = \log_a e = \frac{1}{\ln a}$ határértéket adja, így $(\log_a x)' = \frac{1}{x \ln a}$, és az inverznél $(a^x)' = a^x \ln a$. Kizárólag az $a = e$ választásnál tűnik el a $\ln a$ konstans szorzó (lesz $1$), ezért az $e$ alap a differenciál- és integrálszámítás „természetes” alapja.
:::

## 130. feladat

A derivált definícióját használva határozzuk meg $f(x) = \sqrt{x}$ deriváltját. Írjuk fel az $f$ függvény grafikonja $(4, 2)$-ponton áthaladó érintőjének egyenletét!

**Megoldás.**

A függvény értelmezési tartománya $D(f) = [0, +\infty)$.

**1. A derivált meghatározása definícióból:**
- *Belső pontokban ($x > 0$):* legyen $h \neq 0$ olyan kicsi, hogy $x + h > 0$ (pl. $|h| < x$). Bővítsük a differenciahányadost a konjugálttal (gyöktelenítés):
  $$\frac{f(x + h) - f(x)}{h} = \frac{\sqrt{x + h} - \sqrt{x}}{h} = \frac{(\sqrt{x + h} - \sqrt{x})(\sqrt{x + h} + \sqrt{x})}{h\bigl(\sqrt{x + h} + \sqrt{x}\bigr)} = \frac{(x + h) - x}{h\bigl(\sqrt{x + h} + \sqrt{x}\bigr)} = \frac{h}{h\bigl(\sqrt{x + h} + \sqrt{x}\bigr)} = \frac{1}{\sqrt{x + h} + \sqrt{x}}.$$
  Mivel a $\sqrt{\cdot}$ függvény folytonos $x > 0$-ban, $h \to 0$ esetén $\sqrt{x + h} \to \sqrt{x} > 0$, így:
  $$f'(x) = \lim_{h \to 0} \frac{1}{\sqrt{x + h} + \sqrt{x}} = \frac{1}{\sqrt{x} + \sqrt{x}} = \mathbf{\frac{1}{2\sqrt{x}}} \qquad (x > 0).$$
- *A végpontban ($x = 0$):* itt csak jobb oldali differenciahányados értelmes ($h > 0$):
  $$\frac{\sqrt{0 + h} - \sqrt{0}}{h} = \frac{\sqrt{h}}{h} = \frac{1}{\sqrt{h}} \xrightarrow{h \to 0 + 0} +\infty.$$
  Mivel a határérték végtelen (nem véges), $f$ a $0$-ban **nem differenciálható** (még jobbról sem — geometriailag a parabola „fekvő” ágának $(0, 0)$-beli érintője függőleges, az $x = 0$ egyenes).

**2. Az érintő egyenlete a $(4, 2)$ pontban:**
Ellenőrzés: $f(4) = \sqrt{4} = 2$, tehát a $(4, 2)$ pont valóban rajta van a grafikonon.
Az érintő meredeksége az $a = 4$ helyen:
$$m = f'(4) = \frac{1}{2\sqrt{4}} = \frac{1}{2 \cdot 2} = \frac{1}{4}.$$
Az érintő egyenlete az $y = f'(a)(x - a) + f(a)$ képlet alapján:
$$y = \frac{1}{4}(x - 4) + 2 = \frac{1}{4}x - 1 + 2 = \mathbf{\frac{x}{4} + 1}.$$

::: elmelet
**Elméleti háttér — gyöktelenítés és tangenciális lineáris közelítés.**

A $\sqrt{x + h} - \sqrt{x}$ különbséget az $(A - B)(A + B) = A^2 - B^2$ azonosság alakítja racionálissá; $n$-edik gyök ($\sqrt[n]{x}$) esetén ugyanígy az $A^n - B^n = (A - B)(A^{n-1} + A^{n-2}B + \dots + B^{n-1})$ azonosság működik. A kiszámított $y = \frac{x}{4} + 1$ érintővel például $\sqrt{4{,}04} \approx \frac{4{,}04}{4} + 1 = 2{,}01$ (a valódi érték $\approx 2{,}009975$).
:::

## 131. feladat

Bizonyítsuk be, hogy az $x^2$ függvény akkor és csak akkor érinti az $y = mx + b$ egyenest, ha pontosan egy közös pontjuk van.

**Megoldás.**

Legyen $f(x) = x^2$ ($x \in \mathbb{R}$), amelynek deriváltja $f'(x) = 2x$.

- **Mikortól érintő az $y = mx + b$ egyenes?**
  Az $y = mx + b$ egyenes pontosan akkor érinti $f$ grafikonját valamely $a \in \mathbb{R}$ pontban (azaz a $(a, a^2)$ pontban), ha egybeesik a grafikon $(a, a^2)$-beli érintőjével:
  $$y = f'(a)(x - a) + f(a) = 2a(x - a) + a^2 = 2ax - a^2.$$
  Ez az egyenes pontosan akkor azonos az $y = mx + b$ egyenessel (két lineáris polinom együtthatói megegyeznek), ha létezik olyan $a \in \mathbb{R}$, hogy:
  $$m = 2a \qquad \text{és} \qquad b = -a^2.$$
  Az első egyenletből $a = \frac{m}{2}$ egyértelműen kifejezhető; ezt a másodikba helyettesítve kapjuk, hogy az érintés szükséges és elégséges feltétele:
  $$b = -\left(\frac{m}{2}\right)^2 = -\frac{m^2}{4} \iff m^2 + 4b = 0.$$
  *(Ha ez teljesül, az érintési pont $x$-koordinátája $a = \frac{m}{2}$.)*

- **Mikortól van pontosan egy közös pontjuk?**
  Az $(x, y)$ pont pontosan akkor esik rá mind az $y = x^2$ parabolára, mind az $y = mx + b$ egyenesre, ha $x$ kielégíti a következő másodfokú egyenletet:
  $$x^2 = mx + b \iff x^2 - mx - b = 0.$$
  Ennek a másodfokú egyenletnek a diszkriminánsa:
  $$D = (-m)^2 - 4 \cdot 1 \cdot (-b) = m^2 + 4b.$$
  Egy valós együtthatós másodfokú egyenletnek pontosan akkor van egyetlen valós megoldása (vagyis pontosan akkor van egyetlen közös pontja a parabolának és az egyenesnek), ha a diszkriminánsa nulla:
  $$D = 0 \iff m^2 + 4b = 0$$
  (és ekkor ez az egyetlen közös pont $x = \frac{m}{2}$).

Látjuk, hogy mindkét feltétel pontosan az **$m^2 + 4b = 0$** egyenlettel ekvivalens, tehát $y = x^2$ akkor és csak akkor érinti az $y = mx + b$ egyenest, ha pontosan egy közös pontjuk van! $\blacksquare$

*(Vigyázat! Ez az ekvivalencia csak az $y = mx + b$ alakú **nem függőleges** egyenesekre igaz: az $x = c$ függőleges egyenesnek is pontosan egy közös pontja van a parabolával, $(c, c^2)$, mégsem érintő!)*

::: elmelet
**Elméleti háttér — algebrai érintés vs. differenciálgeometriai érintő.**

Egy $p$ polinom görbéjét az $y = \ell(x)$ lineáris függvény az $a$ pontban pontosan akkor érinti, ha $p(a) = \ell(a)$ és $p'(a) = \ell'(a)$, ami azzal ekvivalens, hogy $a$ a $p(x) - \ell(x)$ polinomnak **legalább kétszeres gyöke** ($p(x) - \ell(x) = (x - a)^2 q(x)$).
Másodfokú $p$ esetén $p - \ell$ is másodfokú, így kétszeres gyöke pontosan akkor van, ha $D = 0$ (egyetlen gyök). Magasabb fokszámú polinomoknál ez már szétválik: például az $y = x^3$ és az $y = 0$ egyenesnek egy háromszoros közös gyöke van (érinti), de az $y = x^3$ és az $y = x + 2$ egyenesnek is csak egyetlen valós metszéspontja van ($x^3 - x - 2 = 0$), ott mégis átmetszi a görbét ($3x^2 - 1 \neq 0$ a gyökben), és egy érintő a $y = x^3$-ot egy másik pontban még egyszer el is metszheti (mint $x^3 - 3x + 2 = (x-1)^2(x+2)$)!
:::

## 132. feladat

A derivált definícióját használva adjuk meg $f(a) = \dfrac{1}{a^2 + 4a}$ deriváltját!

**Megoldás.**

Először állapítsuk meg az értelmezési tartományt: a nevező $a^2 + 4a = a(a + 4) = 0 \iff a = 0$ vagy $a = -4$, tehát
$$D(f) = \mathbb{R} \setminus \{0, -4\}.$$

Legyen $a \in D(f)$ tetszőleges, és tekintsük $h \neq 0$-t olyan kis környezetben, hogy $a + h \in D(f)$ (azaz $a + h \neq 0$ és $a + h \neq -4$, ami $|h| < \min\{|a|, |a + 4|\}$ esetén biztosan teljesül).

Számoljuk ki a differenciahányadost a $g(t) = t^2 + 4t$ jelöléssel! Először:
$$g(a + h) - g(a) = \bigl((a + h)^2 + 4(a + h)\bigr) - (a^2 + 4a) = (a^2 + 2ah + h^2 + 4a + 4h) - (a^2 + 4a) = 2ah + h^2 + 4h = h(2a + 4 + h).$$
Most helyettesítsük be a differenciahányadosba közös nevezőre hozással:
$$\frac{f(a + h) - f(a)}{h} = \frac{1}{h}\left(\frac{1}{g(a + h)} - \frac{1}{g(a)}\right) = \frac{1}{h} \cdot \frac{g(a) - g(a + h)}{g(a + h)\,g(a)} = \frac{-h(2a + 4 + h)}{h\,g(a + h)\,g(a)} = -\frac{2a + 4 + h}{(a + h)^2 + 4(a + h)} \cdot \frac{1}{a^2 + 4a}.$$
*(Pontosan: $-\dfrac{2a + 4 + h}{\bigl((a + h)^2 + 4(a + h)\bigr)(a^2 + 4a)}$.)*

Mivel $g(t) = t^2 + 4t$ polinom, ezért folytonos $a$-ban, így $\lim_{h \to 0} g(a + h) = g(a) = a^2 + 4a \neq 0$. A határérték műveleti szabályai szerint:
$$f'(a) = \lim_{h \to 0} \left(-\frac{2a + 4 + h}{g(a + h)\,g(a)}\right) = -\frac{2a + 4}{g(a) \cdot g(a)} = \mathbf{-\frac{2a + 4}{(a^2 + 4a)^2}} \qquad \bigl(a \in \mathbb{R} \setminus \{0, -4\}\bigr).$$

*(Ellenőrzés a reciprokszabállyal: $\left(\frac{1}{g}\right)' = -\frac{g'}{g^2} = -\frac{2a + 4}{(a^2 + 4a)^2}$.)*

::: elmelet
**Elméleti háttér — a reciprokszabály közvetlen kiolvasása.**

A fenti számolás pontosan a $\left(\frac{1}{g}\right)'(a) = -\frac{g'(a)}{g(a)^2}$ szabály bizonyításának egyedi esete: a $\frac{1/g(a+h) - 1/g(a)}{h}$ hányadosban a közös nevező kiadja az $-\frac{1}{g(a+h)g(a)} \cdot \frac{g(a+h)-g(a)}{h}$ szorzatot, ahol $g$ folytonossága miatt $g(a+h) \to g(a) \neq 0$, a második tényező pedig éppen $g'(a)$-hoz tart.
:::

## 133. feladat

Hol differenciálható, mi a derivált?

a) $f(x) = \begin{cases} 2^{-n} & \text{ha } x = \frac1n, \\ 0 & \text{ha } x \ne \frac1n, \end{cases}$ $n \in \mathbb{N}$;

b) $f(x) = \dfrac{1}{n!}$ ha $\frac{1}{2^{n+1}} \le x < \frac{1}{2^n}$, $f(x) = 0$ egyébként.

**Megoldás.**

*(A kurzus jelölése szerint $\mathbb{N} = \{1, 2, 3, \dots\}$.)*

**a)** Jelölje $H = \left\{\frac{1}{n} : n \in \mathbb{N}\right\} = \{1, \frac{1}{2}, \frac{1}{3}, \dots\}$. A függvény $H$-n kívül mindenhol $0$, a $H$ pontjaiban pedig pozitív ($f(1/n) = 2^{-n}$). Vizsgáljuk meg külön a három esetet:

1. **$x_0 \notin H \cup \{0\}$:**
   Mivel $H$ egyetlen torlódási pontja a $0$, minden $x_0 \notin H \cup \{0\}$ ponthoz létezik olyan $\delta > 0$ (ha $x_0 < 0$, elég $\delta = |x_0|$; ha $x_0 > 1$, elég $\delta = x_0 - 1$; ha $0 < x_0 < 1$, válasszuk a szomszédos $\frac{1}{n+1} < x_0 < \frac{1}{n}$ pontoktól mért kisebbik távolságot), hogy az $(x_0 - \delta, x_0 + \delta)$ környezet **egyáltalán nem metszi $H$-t**. Ezen a környezeten $f \equiv 0$ konstans, tehát $f$ differenciálható $x_0$-ban és **$f'(x_0) = 0$**.

2. **$x_0 = \frac{1}{n} \in H$ ($n \in \mathbb{N}$):**
   Mivel $\frac{1}{n}$ izolált pontja $H$-nak, van olyan $\delta > 0$ környezete, amelyen belül (önmagán kívül) minden $x$ kívül esik $H$-n, azaz $f(x) = 0$. Így
   $$\lim_{x \to 1/n} f(x) = 0 \neq 2^{-n} = f\!\left(\frac{1}{n}\right).$$
   Tehát $f$ nem folytonos $\frac{1}{n}$-ben (megszüntethető szakadás), ennélfogva **nem is differenciálható** a $H$ halmaz pontjaiban.

3. **$x_0 = 0$:**
   Itt $f(0) = 0$. Vizsgáljuk a differenciahányadost $h \neq 0$-ra:
   $$\frac{f(h) - f(0)}{h} = \frac{f(h)}{h} = \begin{cases} \dfrac{2^{-n}}{1/n} = \dfrac{n}{2^n}, & \text{ha } h = \dfrac{1}{n}\ (n \in \mathbb{N}), \\ 0, & \text{ha } h \notin H. \end{cases}$$
   Megmutatjuk, hogy $\lim_{n \to \infty} \frac{n}{2^n} = 0$: minden $n \ge 2$-re a binomiális tételből $2^n = (1 + 1)^n \ge \binom{n}{2} = \frac{n(n - 1)}{2}$, így
   $$0 < \frac{n}{2^n} \le \frac{2}{n - 1} \xrightarrow{n \to \infty} 0.$$
   Adott $\varepsilon > 0$-hoz válasszunk tehát $N \in \mathbb{N}$-et úgy, hogy $n > N \implies \frac{n}{2^n} < \varepsilon$. Ekkor ha $0 < |h| < \frac{1}{N}$:
   - ha $h \notin H$, akkor $\left|\frac{f(h)}{h}\right| = 0 < \varepsilon$;
   - ha $h = \frac{1}{n} \in H$, akkor $\frac{1}{n} < \frac{1}{N} \implies n > N \implies \left|\frac{f(h)}{h}\right| = \frac{n}{2^n} < \varepsilon$.
   Tehát $\lim_{h \to 0} \frac{f(h) - f(0)}{h} = 0$, vagyis $f$ differenciálható $0$-ban, és **$f'(0) = 0$**.

- **Válasz a)-ra:** $f$ pontosan az $\mathbb{R} \setminus \left\{\frac{1}{n} : n \in \mathbb{N}\right\}$ halmazon differenciálható, és deriváltja mindenhol **$f'(x) = 0$** (ahol értelmezett).

**b)** Az $\left[\frac{1}{2^{n+1}},\ \frac{1}{2^n}\right)$ ($n \in \mathbb{N} = \{1, 2, \dots\}$) félig nyílt intervallumok páronként diszjunktak, uniójuk pedig $(0, \frac{1}{2})$. Így $f$ a $(-\infty, 0]$ és a $[\frac{1}{2}, +\infty)$ halmazokon azonosan $0$, míg az $\left[\frac{1}{2^{n+1}}, \frac{1}{2^n}\right)$ lépcsőkön $\frac{1}{n!}$.

1. **$x_0 \neq 0$ és $x_0 \notin \left\{\frac{1}{2^n} : n \in \mathbb{N}\right\}$:**
   Ekkor $x_0$ beleesik vagy a $(-\infty, 0)$, vagy a $(\frac{1}{2}, +\infty)$, vagy valamely $\left(\frac{1}{2^{n+1}}, \frac{1}{2^n}\right)$ nyílt intervallumba. Így $x_0$ egy környezetében $f$ konstans, tehát differenciálható, és **$f'(x_0) = 0$**.

2. **$x_0 = \frac{1}{2}$ ($n = 1$):**
   Balról (a $[\frac{1}{4}, \frac{1}{2})$ intervallumon) $f(x) = \frac{1}{1!} = 1$, míg $x = \frac{1}{2}$-ben és attól jobbra $f(x) = 0$. Ugrás van ($1 \neq 0$), így $f$ nem folytonos, tehát **nem differenciálható** $\frac{1}{2}$-ben.

3. **$x_0 = \frac{1}{2^n}$ ($n \ge 2$):**
   - Balról, a $\left[\frac{1}{2^{n+1}}, \frac{1}{2^n}\right)$ intervallumon $f(x) = \frac{1}{n!}$, tehát $f\!\left(\frac{1}{2^n} - 0\right) = \frac{1}{n!}$.
   - A pontban és jobbról, a $\left[\frac{1}{2^n}, \frac{1}{2^{n-1}}\right)$ intervallumon $f(x) = \frac{1}{(n - 1)!}$, tehát $f\!\left(\frac{1}{2^n} + 0\right) = \frac{1}{(n - 1)!}$.
   Mivel $n \ge 2 \implies n! > (n - 1)! \implies \frac{1}{n!} \neq \frac{1}{(n - 1)!}$, itt is ugrás van, tehát $f$ nem folytonos, és **nem differenciálható** $\frac{1}{2^n}$-ben.

4. **$x_0 = 0$:**
   Itt $f(0) = 0$.
   - *Balról ($h < 0$):* minden $h < 0$-ra $f(h) = 0$, így $\frac{f(h) - f(0)}{h} = 0$, vagyis $f'_-(0) = 0$.
   - *Jobbról ($0 < h < \frac{1}{2}$):* minden ilyen $h$ pontosan egy $\left[\frac{1}{2^{n+1}}, \frac{1}{2^n}\right)$ ($n \in \mathbb{N}$) intervallumba esik, ezért $h \ge \frac{1}{2^{n+1}}$ (azaz $\frac{1}{h} \le 2^{n+1}$) és $f(h) = \frac{1}{n!}$. Ebből:
     $$0 < \frac{f(h) - f(0)}{h} = \frac{1}{n! \cdot h} \le \frac{2^{n+1}}{n!}.$$
     Mivel $n \ge 4$ esetén $n! = 24 \cdot 5 \cdot 6 \cdots n \ge 24 \cdot 5^{n-4}$, ezért $0 < \frac{2^{n+1}}{n!} \le \frac{32}{24} \left(\frac{2}{5}\right)^{n-4} \xrightarrow{n \to \infty} 0$. Ahogy $h \to 0 + 0$, úgy az egyedi intervallum $n$ indexe tart $+\infty$-hez ($n > \log_2(1/h) - 1$, vagy egyszerűbben $\frac{1}{2^n} > h \implies 2^n < \frac{1}{h}$, sőt $\frac{1}{2^{n+1}} \le h \implies n + 1 \ge \dots$, pontosabban adott $N$-re $0 < h < \frac{1}{2^N} \implies n \ge N$). A rendőrelv szerint tehát $f'_+(0) = 0$.
   Mivel $f'_-(0) = f'_+(0) = 0$, $f$ differenciálható a $0$-ban, és **$f'(0) = 0$**.

- **Válasz b)-re:** $f$ pontosan az $\mathbb{R} \setminus \left\{\frac{1}{2^n} : n \in \mathbb{N}\right\}$ halmazon differenciálható, és deriváltja mindenhol **$f'(x) = 0$** (ahol értelmezett).

*(Megjegyzés a $0 \in \mathbb{N}_0$ konvenció esetére: ha a $0$-t is megengednénk $n$-nek, akkor a $[\frac{1}{2}, 1)$ szakaszon is $f = \frac{1}{0!} = 1 = \frac{1}{1!}$ volna, így az $x_0 = \frac{1}{2}$ pontban a két érték összeérne és ott $f$ folytonossá, sőt differenciálhatóvá válna $f'(1/2)=0$-val, miközben az $x_0 = 1$ pont lépne be új ugrási helyként.)*

::: elmelet
**Elméleti háttér — differenciálhatóság a szakadások torlódási pontjában.**

Bár $f$-nek mindkét feladatban végtelen sok szakadása van a $0$ minden pontozott környezetében, a $0$ pontban mégis nemcsak folytonos, hanem **differenciálható** is! Ennek az oka az, hogy a differenciahányados $\frac{f(h)}{h}$ a $0$ közelében nem $f(h) \to 0$-t követel meg (ami elég a folytonossághoz), hanem az ennél erősebb $\frac{f(h)}{h} \to 0$ (**másodrendű** vagy legalább $o(|h|)$ gyorsaságú) eltűnést: az a) részben a $2^{-n} \ll n^{-1}$, a b) részben pedig a $(n!)^{-1} \ll 2^{-(n+1)}$ gyorsaság biztosítja ezt.
:::

## 134. feladat

Hol differenciálható a $\left(\{x\} - \frac12\right)^2$ függvény?

**Megoldás.**

Jelölje $g(x) = \left(\{x\} - \frac{1}{2}\right)^2$ ($x \in \mathbb{R}$), ahol $\{x\} = x - [x] \in [0, 1)$. Mivel $\{x + 1\} = \{x\}$, $g$ mindenütt értelmezett és $1$ szerint periodikus.

1. **A $(k, k + 1)$ nyílt intervallumokon ($k \in \mathbb{Z}$):**
   Minden $x \in (k, k + 1)$-re $[x] = k$, tehát $\{x\} = x - k$, vagyis ezen a nyílt intervallumon:
   $$g(x) = \left(x - k - \frac{1}{2}\right)^2.$$
   Ez egy másodfokú polinom, tehát a $(k, k + 1)$ intervallum minden pontjában differenciálható, és deriváltja:
   $$g'(x) = 2\left(x - k - \frac{1}{2}\right) = 2\{x\} - 1 \qquad (x \in \mathbb{R} \setminus \mathbb{Z}).$$

2. **Az $x = k \in \mathbb{Z}$ egész pontokban:**
   Először ellenőrizzük a függvényértéket és a folytonosságot: $\{k\} = 0$, így $g(k) = \left(0 - \frac{1}{2}\right)^2 = \frac{1}{4}$.
   - Jobbról ($x \in [k, k + 1)$): $g(x) = \left(x - k - \frac{1}{2}\right)^2 \xrightarrow{x \to k + 0} \left(-\frac{1}{2}\right)^2 = \frac{1}{4}$.
   - Balról ($x \in (k - 1, k)$): $[x] = k - 1$, így $\{x\} = x - (k - 1)$, tehát $g(x) = \left(x - k + \frac{1}{2}\right)^2 \xrightarrow{x \to k - 0} \left(\frac{1}{2}\right)^2 = \frac{1}{4}$.
   Tehát $g$ **folytonos** az egész számokban is! (Az egészrész ugrása azért tűnik el, mert $(t - \frac{1}{2})^2$ ugyanazt veszi fel $t = 0$-ban és $t \to 1^-$-nél.)

   Most vizsgáljuk a két **féloldali deriváltat** $x = k$-ban!
   - *Jobb oldali derivált ($h \in (0, 1)$):* ekkor $k + h \in (k, k + 1)$, így $\{k + h\} = h$, és
     $$\frac{g(k + h) - g(k)}{h} = \frac{\left(h - \frac{1}{2}\right)^2 - \frac{1}{4}}{h} = \frac{h^2 - h + \frac{1}{4} - \frac{1}{4}}{h} = \frac{h^2 - h}{h} = h - 1 \xrightarrow{h \to 0 + 0} -1,$$
     azaz $g'_+(k) = -1$.
   - *Bal oldali derivált ($h \in (-1, 0)$):* ekkor $k + h \in (k - 1, k)$, így $\{k + h\} = 1 + h$, és
     $$\frac{g(k + h) - g(k)}{h} = \frac{\left(1 + h - \frac{1}{2}\right)^2 - \frac{1}{4}}{h} = \frac{\left(h + \frac{1}{2}\right)^2 - \frac{1}{4}}{h} = \frac{h^2 + h}{h} = h + 1 \xrightarrow{h \to 0 - 0} +1,$$
     azaz $g'_-(k) = +1$.

   Mivel $g'_-(k) = 1 \neq -1 = g'_+(k)$, $g$ **nem differenciálható** az egész pontokban (töréspontjai vannak a $(k, \frac{1}{4})$ csúcsokban).

**Válasz:** $g$ pontosan az **$\mathbb{R} \setminus \mathbb{Z}$** halmazon differenciálható (és ott $g'(x) = 2\{x\} - 1$), miközben az egész $\mathbb{R}$-en folytonos.

::: elmelet
**Elméleti háttér — folytonos összeragasztás törésponttal („fűrészfog-parabola”).**

Ha a $\{x\}$ helyére olyan $h$ függvényt írunk, amelynek a $0$-beli és az $1$-beli határértéke megegyezik ($h(0) = h(1^-)$), akkor a $h(\{x\})$ periodikus függvény mindenütt **folytonos** lesz. Azonban a sima (differenciálható) illesztéshez az is kellene, hogy a meredekségek is összeérjenek: $h'_+(0) = h'_-(1)$. Itt $h(t) = (t - \frac{1}{2})^2$ esetén $h(0) = h(1) = \frac{1}{4}$, de $h'(0) = -1 \neq +1 = h'(1)$, ezért „csúcsos” töréspontok keletkeznek. (Ellenben $h(t) = \sin^2(\pi t)$ vagy $t^2(1-t)^2$ mindenütt differenciálható volna!)
:::

## 135. feladat

Van-e olyan pont, ahol a Riemann függvény differenciálható?

**Megoldás.**

**Nincs:** a Riemann-függvény **egyetlen pontban sem differenciálható**.

Emlékeztető: a Riemann-függvény definíciója:
$$R(x) = \begin{cases} \dfrac{1}{q}, & \text{ha } x = \dfrac{p}{q} \in \mathbb{Q} \text{ egyszerűsíthetetlen tört } (p \in \mathbb{Z},\ q \in \mathbb{N},\ \gcd(|p|, q) = 1), \\ 0, & \text{ha } x \in \mathbb{R} \setminus \mathbb{Q} \end{cases}$$
(ahol $0 = \frac{0}{1}$, tehát $R(0) = 1$).

Vizsgáljuk meg külön a racionális és az irracionális pontokat!

1. **$a \in \mathbb{Q}$ (racionális pont):**
   A 87. és 94. feladatok szerint $\lim_{x \to a} R(x) = 0$ minden $a \in \mathbb{R}$-re. Ha $a \in \mathbb{Q}$, akkor $R(a) = \frac{1}{q} > 0 \neq 0$, így $R$ **nem folytonos** $a$-ban. Mivel a folytonosság szükséges feltétele a differenciálhatóságnak, $R$ nem differenciálható egyetlen racionális pontban sem.

2. **$a \in \mathbb{R} \setminus \mathbb{Q}$ (irracionális pont):**
   Itt $R$ folytonos, hiszen $R(a) = 0 = \lim_{x \to a} R(x)$. Nézzük meg, létezhet-e
   $$\lim_{x \to a} \frac{R(x) - R(a)}{x - a} = \lim_{x \to a} \frac{R(x)}{x - a}.$$
   - Egyrészt, ha $x_n \to a$ ($x_n \neq a$) **irracionális** sorozat (pl. $x_n = a + \frac{1}{n} \notin \mathbb{Q}$), akkor $R(x_n) = 0$, így $\frac{R(x_n)}{x_n - a} = 0 \to 0$. Tehát ha $R'(a)$ létezne, csak $0$ lehetne.
   - Másrészt igazoljuk a **Dirichlet-féle diofantoszi approximációs tétel** segítségével (skatulyaelvvel), hogy $a$ minden kis környezetében vannak olyan racionális pontok, ahol $\frac{R(x)}{|x - a|}$ tetszőlegesen nagy!

   *Dirichlet-közelítés lemmája:* Tetszőleges $N \in \mathbb{N}$-re osszuk fel a $[0, 1)$ intervallumot $N$ darab egyenlő hosszú félig nyílt részintervallumra:
   $$I_j = \left[\frac{j}{N},\ \frac{j + 1}{N}\right) \qquad (j = 0, 1, \dots, N - 1).$$
   Tekintsük az alábbi $N + 1$ darab szám törtrészét $[0, 1)$-ben:
   $$\{0 \cdot a\},\ \{1 \cdot a\},\ \{2 \cdot a\},\ \dots,\ \{N \cdot a\}.$$
   A **skatulyaelv** szerint e $N + 1$ elem közül legalább kettő ugyanabba az $I_j$ intervallumba esik, legyenek ezek $\{k_1 a\}$ és $\{k_2 a\}$ ($0 \le k_2 < k_1 \le N$). Mivel az $I_j$ intervallum hossza $\frac{1}{N}$, a két törtrész különbsége szigorúan kisebb $\frac{1}{N}$-nél:
   $$\bigl|\{k_1 a\} - \{k_2 a\}\bigr| < \frac{1}{N}.$$
   Írjuk fel mindkettőt a $\{t\} = t - [t]$ definícióval, és legyen $q_0 = k_1 - k_2 \in \{1, 2, \dots, N\}$, valamint $p_0 = [k_1 a] - [k_2 a] \in \mathbb{Z}$:
   $$\bigl|q_0 a - p_0\bigr| = \bigl|(k_1 a - [k_1 a]) - (k_2 a - [k_2 a])\bigr| = \bigl|\{k_1 a\} - \{k_2 a\}\bigr| < \frac{1}{N} \le \frac{1}{q_0}.$$
   Elosztva $q_0 > 0$-val (és egyszerűsítve $\frac{p_0}{q_0} = \frac{p}{q}$-ra, ahol $1 \le q \le q_0 \le N$ és $\gcd(|p|, q) = 1$):
   $$0 < \left|a - \frac{p}{q}\right| = \left|a - \frac{p_0}{q_0}\right| < \frac{1}{q_0 N} \le \frac{1}{q_0^2} \le \frac{1}{q^2}, \qquad \text{és különösen} \qquad \left|a - \frac{p}{q}\right| < \frac{1}{N}.$$
   *(Az alsó $0 <$ azért teljesül, mert $a$ irracionális, így $a \neq \frac{p}{q}$.)*

   *Befejezés:* Minden $N \in \mathbb{N}$-hez kapunk tehát egy olyan $r_N = \frac{p_N}{q_N}$ egyszerűsíthetetlen törtet, hogy $0 < |r_N - a| < \frac{1}{N}$ (így $r_N \to a$ és $r_N \neq a$!). Ekkor a differenciahányados abszolút értéke:
   $$\left|\frac{R(r_N) - R(a)}{r_N - a}\right| = \frac{\frac{1}{q_N}}{\left|\frac{p_N}{q_N} - a\right|} > \frac{1/q_N}{1/q_N^2} = q_N.$$
   Végül $q_N \to \infty$ (mert ha $q_N$ korlátos volna, mondjuk $q_N \le M$, akkor egy $M!$-nál nagyobb $N$-re bármely legfeljebb $M$ nevezőjű és $a$-tól $\neq 0$ távolságú törtnek van egy pozitív minimális távolsága $a$-tól, hiszen egy korlátos intervallumban csak véges sok $\le M$ nevezőjű tört van; mivel $r_N \to a$, a nevezőknek szükségképpen végtelenhez kell tartaniuk!).

   Tehát $\left|\frac{R(r_N) - R(a)}{r_N - a}\right| > q_N \to +\infty$, így a differenciahányados nem tarthat $0$-hoz (és egyetlen véges számhoz sem). $R$ tehát **az irracionális pontokban sem differenciálható**. $\blacksquare$

::: elmelet
**Elméleti háttér — folytonosság sűrűn vs. differenciálhatatlanság mindenhol.**

*A Riemann-függvény különleges helye az analízisben.* $R(x)$ pontosan az irracionális számokon folytonos (tehát majdnem mindenütt folytonos!), mégis **egyetlen pontban sem differenciálható** (szemben pl. Weierstrass sehol sem differenciálható *folytonos* függvényével, itt a racionálisokban levő szakadások miatt eleve nem folytonos mindenhol).

*Mi történne $R_s(x) = q^{-s}$ esetén?* A fenti becslésből azonnal látszik: ha $R_s(p/q) = \frac{1}{q^s}$, akkor $|R_s(p/q) / (p/q - a)| > q^{2 - s}$, így $s \le 2$-re továbbra sem differenciálható sehol. Ha viszont $s > 2$ (például $s = 3$), akkor olyan **rosszul approximálható** irracionális számokban (pl. $\sqrt{2}$, vagy általában másodfokú irracionálisok / aranymetszés, amelyekre $\left|a - \frac{p}{q}\right| \ge \frac{c}{q^2}$), a hányados $\le \frac{1}{c q^{s-2}} \to 0$, tehát $R_3$ már **differenciálható** $\sqrt{2}$-ben (míg a Liouville-számokban továbbra sem)!
:::

## 136. feladat

Milyen szögben metszi az $y = x^2$ függvény grafikonja az $y = 2x$ egyenest? (Azaz mekkora a közös pontokban az érintő és az egyenes szöge?)

**Megoldás.**

1. **A közös pontok (metszéspontok) meghatározása:**
   Oldjuk meg az $x^2 = 2x$ egyenletet:
   $$x^2 - 2x = 0 \iff x(x - 2) = 0 \iff x_1 = 0 \quad \text{vagy} \quad x_2 = 2.$$
   A két közös pont tehát $P_1 = (0, 0)$ és $P_2 = (2, 4)$.

2. **Az érintők és az egyenes meredeksége:**
   Az $y = x^2$ parabola deriváltja $y'(x) = 2x$, az $y = 2x$ egyenes meredeksége pedig állandóan $m = 2$.
   - A $P_1(0, 0)$ pontban a parabola érintőjének meredeksége: $m_1 = y'(0) = 0$.
   - A $P_2(2, 4)$ pontban a parabola érintőjének meredeksége: $m_2 = y'(2) = 4$.

3. **A metszésszögek kiszámítása:**
   Ha két nem függőleges egyenes meredeksége $m$ és $m'$ ($mm' \neq -1$), akkor az irányszögeik $\alpha = \operatorname{arctg} m$ és $\alpha' = \operatorname{arctg} m'$, bezárt hegyesszögük $\varphi \in \left[0, \frac{\pi}{2}\right)$ pedig teljesíti a tangens különbségi képletét:
   $$\operatorname{tg} \varphi = \bigl|\operatorname{tg}(\alpha - \alpha')\bigr| = \left|\frac{m - m'}{1 + m m'}\right|.$$

   - **A $(0, 0)$ pontban ($m = 2$, $m_1 = 0$):**
     $$\operatorname{tg} \varphi_1 = \left|\frac{2 - 0}{1 + 2 \cdot 0}\right| = 2 \implies \varphi_1 = \mathbf{\operatorname{arctg} 2} \approx 63{,}43^\circ \quad (\approx 1{,}107\text{ rad}).$$
     *(Geometriailag: itt a parabola érintője az $y = 0$ vízszintes tengely, így a metszésszög egyszerűen az $y = 2x$ egyenes irányszöge.)*

   - **A $(2, 4)$ pontban ($m = 2$, $m_2 = 4$):**
     $$\operatorname{tg} \varphi_2 = \left|\frac{4 - 2}{1 + 4 \cdot 2}\right| = \frac{2}{9} \implies \varphi_2 = \mathbf{\operatorname{arctg} \frac{2}{9}} \approx 12{,}53^\circ \quad (\approx 0{,}219\text{ rad}).$$

::: elmelet
**Elméleti háttér — két egyenes, illetve két görbe bezárt szöge.**

Két egyenes két szöget zár be egymással ($\varphi$ és $\pi - \varphi$); „metszésszögön” a hegyesszöget ($\varphi \in [0, \frac{\pi}{2}]$) értjük. Ha $1 + mm' = 0$ ($mm' = -1$), akkor $\varphi = \frac{\pi}{2}$ (merőleges metszés). A $\operatorname{tg}\varphi = \left|\frac{m - m'}{1 + mm'}\right|$ képlet közvetlenül azért igaz, mert $\varphi$ vagy $|\alpha - \alpha'|$, vagy $\pi - |\alpha - \alpha'|$, amelyek tangensének abszolút értéke azonos: $|\operatorname{tg}(\alpha - \alpha')|$.
:::

## 137. feladat

Mutassuk meg, hogy $x' = 1$ és $(x^n)' = nx^{n-1}$ ha $n \in \mathbb{N}$.

(Két bizonyítás is adható. Indukcióval és közvetlenül a definícióból is bizonyíthatunk. Ez utóbbi volt előadáson, így adjunk indukciós bizonyítást.)

**Megoldás.**

**1. Az $x' = 1$ bizonyítása a definícióból:**
Legyen $f_1(x) = x$ ($x \in \mathbb{R}$). Tetszőleges $x \in \mathbb{R}$ pontban a derivált definíciója szerint ($h \neq 0$):
$$f_1'(x) = \lim_{h \to 0} \frac{f_1(x + h) - f_1(x)}{h} = \lim_{h \to 0} \frac{(x + h) - x}{h} = \lim_{h \to 0} \frac{h}{h} = \lim_{h \to 0} 1 = 1.$$
Tehát $x' = 1$ minden $x \in \mathbb{R}$-re.

**2. Az $(x^n)' = n x^{n-1}$ bizonyítása teljes indukcióval ($n \in \mathbb{N} = \{1, 2, \dots\}$):**
- *Indukciós alap ($n = 1$):*
  Az $n = 1$ esetben $(x^1)' = x' = 1 = 1 \cdot x^{1 - 1}$ (az $x^0 \equiv 1$ konvencióval ez $x = 0$-ra is fennáll: $1 \cdot 1 = 1$), tehát az állítás igaz $n = 1$-re.
- *Indukciós lépés ($n \to n + 1$):*
  Tegyük fel, hogy egy rögzített $n \in \mathbb{N}$-re már igaz az állítás: $f_n(x) = x^n$ differenciálható minden $x \in \mathbb{R}$-re, és $(x^n)' = n x^{n-1}$.
  Írjuk fel az $x^{n+1}$ függvényt szorzatként:
  $$x^{n+1} = x \cdot x^n = f_1(x) \cdot f_n(x).$$
  Mivel mindkét tényező differenciálható az egész $\mathbb{R}$-en, a **szorzatszabály** szerint a szorzatuk is differenciálható minden $x \in \mathbb{R}$-re, és:
  $$(x^{n+1})' = (x \cdot x^n)' = (x)' \cdot x^n + x \cdot (x^n)' = 1 \cdot x^n + x \cdot (n x^{n-1}) = x^n + n x^n = (n + 1)x^n.$$
  Ez pontosan az $(n + 1)$-re kimondott képlet.

A teljes indukció elve szerint tehát $(x^n)' = n x^{n-1}$ minden $n \in \mathbb{N}$-re és minden $x \in \mathbb{R}$-re teljesül. $\blacksquare$

::: elmelet
**Elméleti háttér — a két bizonyítás összehasonlítása.**

1. *Indukciós bizonyítás (szorzatszabállyal):* rövid, átlátható, nem igényli az $y^n - x^n$ szorzattá bontást vagy a binomiális tételt, cserébe előfeltételezi a szorzatszabályt — amiből egyébként azonnal tovább vihető negatív egész kitevőkre is a reciprokszabállyal: $(x^{-n})' = \left(\frac{1}{x^n}\right)' = -\frac{nx^{n-1}}{x^{2n}} = -nx^{-n-1}$.
2. *Közvetlen bizonyítás a definícióból:* az $a^n - b^n = (a - b)\sum_{k=0}^{n-1} a^{n-1-k} b^k$ azonossággal $(x + h)^n - x^n = h\sum_{k=0}^{n-1} (x+h)^{n-1-k} x^k$, így $h$-val osztás és $h \to 0$ után pontosan $n$ darab $x^{n-1}$ összege adódik.
:::

## 138. feladat

$\displaystyle\lim_{n \to \infty} n\left(\left(5 + \frac1n\right)^{101} - 5^{101}\right) = ?$

**Megoldás.**

Ismerjük fel a sorozat tagjában egy ismert függvény differenciahányadosát!
Legyen $f(x) = x^{101}$ ($x \in \mathbb{R}$), $a = 5$, és $h_n = \frac{1}{n}$ ($n \in \mathbb{N}$). Ekkor a kérdéses sorozat pontosan a következő alakba írható:
$$n\left(\left(5 + \frac{1}{n}\right)^{101} - 5^{101}\right) = \frac{\left(5 + \frac{1}{n}\right)^{101} - 5^{101}}{\frac{1}{n}} = \frac{f(5 + h_n) - f(5)}{h_n}.$$
Mivel az $f(x) = x^{101}$ függvény differenciálható az $x = 5$ pontban, és deriváltja a $137.$ feladat képlete szerint $f'(x) = 101 x^{100}$, a derivált definíciója szerint létezik a $\lim_{h \to 0} \frac{f(5 + h) - f(5)}{h} = f'(5)$ határérték.

Mivel $h_n = \frac{1}{n} \to 0$ és $h_n \neq 0$ minden $n \in \mathbb{N}$-re, a függvényhatárérték **Heine-féle átviteli elve** szerint:
$$\lim_{n \to \infty} n\left(\left(5 + \frac{1}{n}\right)^{101} - 5^{101}\right) = \lim_{n \to \infty} \frac{f(5 + h_n) - f(5)}{h_n} = f'(5) = \mathbf{101 \cdot 5^{100}}.$$

*(Ellenőrzés a binomiális tétellel:*
$$n\left(\left(5 + \frac{1}{n}\right)^{101} - 5^{101}\right) = n\left(\binom{101}{1}5^{100}\frac{1}{n} + \sum_{k=2}^{101}\binom{101}{k}5^{101-k}\frac{1}{n^k}\right) = 101 \cdot 5^{100} + \sum_{k=2}^{101}\binom{101}{k}\frac{5^{101-k}}{n^{k-1}} \xrightarrow{n \to \infty} 101 \cdot 5^{100}$$
*mivel $k \ge 2 \implies \frac{1}{n^{k-1}} \to 0$, és az összeg véges sok tagból áll.)*

::: elmelet
**Elméleti háttér — az átviteli elv használata differenciálható függvényekkel.**

Bármely, az $a$ pontban differenciálható $f$ függvény és bármely $h_n \to 0$ ($h_n \neq 0$) nullsorozat esetén fennáll:
$$\lim_{n \to \infty} \frac{f(a + h_n) - f(a)}{h_n} = f'(a).$$
Speciálisan a $h_n = \frac{1}{n}$ választás gyakori trükk sorozathatárértékek gyors kiszámítására (pl. $n(\sqrt[n]{a} - 1) \to \ln a$, $n\sin\frac{1}{n} \to 1$, $n\operatorname{arctg}\frac{1}{n} \to 1$).
:::

## 139. feladat

Legyen $f(x) = x^2\left\{\frac1x\right\}$, ha $x \ne 0$ és $f(0) = 0$. Hol differenciálható $f$?

**Megoldás.**

Vizsgáljuk a differenciálhatóságot a lehetséges problémás helyek szétválasztásával!

1. **Az $x_0 = 0$ pontban:**
   Mivel $f(0) = 0$, a $0$-beli differenciahányados ($h \neq 0$):
   $$\frac{f(h) - f(0)}{h} = \frac{h^2 \left\{\frac{1}{h}\right\}}{h} = h\left\{\frac{1}{h}\right\}.$$
   Mivel minden valós szám törtrészére $0 \le \left\{\frac{1}{h}\right\} < 1$, ezért
   $$0 \le \left|\frac{f(h) - f(0)}{h}\right| = |h|\left\{\frac{1}{h}\right\} \le |h| \xrightarrow{h \to 0} 0.$$
   A rendőrelv szerint $\lim_{h \to 0} \frac{f(h) - f(0)}{h} = 0$, tehát **$f$ differenciálható a $0$-ban, és $f'(0) = 0$**.

2. **Az $x_0 = \frac{1}{k}$ ($k \in \mathbb{Z} \setminus \{0\}$) helyeken:**
   Ezekben a pontokban $\frac{1}{x_0} = k \in \mathbb{Z}$, így $\left\{\frac{1}{x_0}\right\} = 0$, tehát $f\!\left(\frac{1}{k}\right) = 0$.
   Nézzük meg, mi történik, ha $x$ **jobbról** tart $x_0$-hoz ($x \to x_0 + 0$), azaz $x > x_0$ és $x$ nagyon közel van $x_0$-hoz! Mivel az $t \mapsto \frac{1}{t}$ függvény szigorúan csökkenő mind a $(0, +\infty)$, mind a $(-\infty, 0)$ félegyenesen, $x > x_0 = \frac{1}{k}$ (és közel $x_0$-hoz) **mindkét előjelű $k$ esetén** azt jelenti, hogy $\frac{1}{x}$ szigorúan kisebb $k$-nál, mégpedig $k - 1 < \frac{1}{x} < k$!
   *(Ellenőrzés példával: ha $k = 2, x_0 = 0{,}5$ és $x = 0{,}51$, akkor $\frac{1}{x} \approx 1{,}96 \in (1, 2)$; ha $k = -2, x_0 = -0{,}5$ és $x = -0{,}49 > -0{,}5$, akkor $\frac{1}{x} \approx -2{,}04 \in (-3, -2)$!)*
   Tehát ha $x$ egy elég kis jobb oldali félkörnyezetben van ($x > x_0$, $k - 1 < \frac{1}{x} < k$), akkor $\left[\frac{1}{x}\right] = k - 1$, így:
   $$\left\{\frac{1}{x}\right\} = \frac{1}{x} - (k - 1) \xrightarrow{x \to x_0 + 0} k - (k - 1) = 1.$$
   Következésképpen:
   $$\lim_{x \to 1/k + 0} f(x) = \lim_{x \to 1/k + 0} x^2\left\{\frac{1}{x}\right\} = \frac{1}{k^2} \cdot 1 = \frac{1}{k^2} \neq 0 = f\!\left(\frac{1}{k}\right)$$
   *(míg balról $\lim_{x \to 1/k - 0} f(x) = 0$)*. Tehát az $x_0 = \frac{1}{k}$ ($k \in \mathbb{Z} \setminus \{0\}$) helyeken $f$-nek ugrási szakadása van, nem folytonos, így **nem is differenciálható**.

3. **Minden egyéb pontban ($x_0 \neq 0$ és $\frac{1}{x_0} \notin \mathbb{Z}$):**
   Ekkor $\frac{1}{x_0}$ szigorúan két szomszédos egész közé esik: $m < \frac{1}{x_0} < m + 1$, ahol $m = \left[\frac{1}{x_0}\right] \in \mathbb{Z}$. Mivel $x \mapsto \frac{1}{x}$ folytonos $x_0 \neq 0$-ban, van $x_0$-nak olyan környezete (amely nem tartalmazza a $0$-t), hogy abban végig $m < \frac{1}{x} < m + 1$, tehát $\left[\frac{1}{x}\right] = m$ konstans. Ezen a környezeten:
   $$f(x) = x^2\left(\frac{1}{x} - m\right) = x - mx^2.$$
   Ez egy másodfokú polinom, amely differenciálható $x_0$-ban, és deriváltja:
   $$f'(x_0) = 1 - 2mx_0 = 1 - 2x_0\left[\frac{1}{x_0}\right].$$

**Válasz:** $f$ pontosan az **$\mathbb{R} \setminus \left\{\frac{1}{k} : k \in \mathbb{Z} \setminus \{0\}\right\}$** halmazon differenciálható (beleértve a $0$-t is!), és deriváltja:
$$f'(x) = \begin{cases} 0, & x = 0, \\ 1 - 2x\left[\dfrac{1}{x}\right], & x \neq 0,\ \dfrac{1}{x} \notin \mathbb{Z}. \end{cases}$$

::: elmelet
**Elméleti háttér — az $x^2 \cdot (\text{korlátos})$ elv a $0$-ban.**

Ha egy $g$ függvény korlátos a $0$ egy pontozott környezetében ($|g(x)| \le M$), akkor a $h(x) = x^2 g(x)$ ($x \neq 0$), $h(0) = 0$ függvény *mindenképpen* differenciálható a $0$-ban és $h'(0) = 0$, függetlenül attól, hányszor szakad $g$ a $0$ közelében — hiszen $\left|\frac{h(x) - h(0)}{x}\right| = |x g(x)| \le M|x| \to 0$. (Vö. $x^2[1/x]$ a 94. c)-ből: ott $x^2[1/x] = x - x^2\{1/x\}$, így $x=0$-ban annak is létezik a deriváltja, méghozzá $1 - 0 = 1$!)
:::

## Röpzhra

**Definíciók:** $\log_a x$, az $e$ definíciója, $f'(a)$, $f'_+(a)$, érintő.

**Tételek:** $\log_a x$ tulajdonságai, a logaritmus azonosságai, differenciálási szabályok, $f^*(x)$-es ekvivalencia a differenciálhatósággal, Láncszabály.

### Definíciók és tételek kidolgozása

#### Definíciók

- **$\log_a x$:** Legyen $a > 0$, $a \ne 1$. Az $x \mapsto a^x$ függvény szigorúan monoton, folytonos, és $R(a^x) = (0, \infty)$, tehát van inverze. Ezt az inverzet **$a$ alapú logaritmusnak** nevezzük:
  $$\log_a x = y \iff a^y = x \qquad (x > 0,\ y \in \mathbb{R}).$$
- **Az $e$ szám:** Az $e_n = \left(1 + \frac1n\right)^n$ sorozat szigorúan monoton nő, az $f_n = \left(1 + \frac1n\right)^{n+1}$ szigorúan monoton fogy, $e_n < f_m$ minden $n, m$-re, és $f_n - e_n \to 0$. Így közös határértékük van:
  $$e \overset{\text{def}}{=} \lim_{n \to \infty}\left(1 + \frac1n\right)^n = \lim_{n \to \infty}\left(1 + \frac1n\right)^{n+1} = 2{,}71828\dots$$
  A $\log_e x$ jelölése $\ln x$ vagy $\log x$ (természetes alapú logaritmus).
- **$f'(a)$:** Az $f$ **differenciálható** az $a$ pontban, ha $f$ értelmezett $a$ egy környezetében, és a
  $$f'(a) = \lim_{x \to a} \frac{f(x) - f(a)}{x - a} = \lim_{h \to 0} \frac{f(a + h) - f(a)}{h}$$
  határérték létezik és véges. Az $f'(a)$ szám az $f$ **deriváltja** (differenciálhányadosa) $a$-ban.
- **$f'_+(a)$:** Az $f$ **jobbról differenciálható** $a$-ban, ha értelmezett $a$ egy jobb oldali környezetében ($[a, a + \delta)$), és az
  $$f'_+(a) = \lim_{x \to a + 0} \frac{f(x) - f(a)}{x - a}$$
  határérték létezik és véges. Hasonlóan $f'_-(a)$. $\exists f'(a) \iff \exists f'_+(a),\ \exists f'_-(a)$ és $f'_+(a) = f'_-(a)$.
- **Érintő:** Ha $f$ differenciálható $a$-ban, akkor az
  $$y = f'(a)(x - a) + f(a)$$
  egyenest az $f$ grafikonjának $(a, f(a))$ pontbeli **érintőjének** nevezzük.

#### Tételek

- **$\log_a x$ tulajdonságai** ($a > 0$, $a \ne 1$):
  1. $D(\log_a) = (0, \infty)$, $R(\log_a) = \mathbb{R}$;
  2. $\log_a$ folytonos $(0, \infty)$-en (folytonos, szigorúan monoton függvény inverze);
  3. $a > 1$ esetén szigorúan monoton nő, $0 < a < 1$ esetén szigorúan monoton fogy;
  4. $a > 1$ esetén $\lim_{x \to +\infty}\log_a x = +\infty$, $\lim_{x \to 0+0}\log_a x = -\infty$; $0 < a < 1$ esetén fordítva.
- **A logaritmus azonosságai** ($x, y > 0$, $b \in \mathbb{R}$, $a, c > 0$, $a, c \ne 1$):
  $$\log_a(xy) = \log_a x + \log_a y, \qquad \log_a \frac xy = \log_a x - \log_a y, \qquad \log_a x^b = b\log_a x, \qquad \log_a x = \frac{\log_c x}{\log_c a}.$$
  *(Bizonyítás: mindkét oldalt $a$ kitevőjébe írjuk, a hatványozás azonosságait használjuk, majd $a^t$ injektivitását; pl. $a^{\log_a(x^b)} = x^b = \left(a^{\log_a x}\right)^b = a^{b\log_a x}$.)*
- **Differenciálási szabályok:** Ha $f$ és $g$ differenciálható $a$-ban, $c \in \mathbb{R}$, akkor
  $$(cf)'(a) = cf'(a), \qquad (f \pm g)'(a) = f'(a) \pm g'(a), \qquad (fg)'(a) = f'(a)g(a) + f(a)g'(a),$$
  és ha $g(a) \ne 0$, akkor
  $$\left(\frac1g\right)'(a) = -\frac{g'(a)}{g^2(a)}, \qquad \left(\frac fg\right)'(a) = \frac{f'(a)g(a) - f(a)g'(a)}{g^2(a)}.$$
  *(A szorzatszabály bizonyítása: $f(x)g(x) - f(a)g(a) = \big(f(x) - f(a)\big)g(x) + f(a)\big(g(x) - g(a)\big)$, osztunk $(x - a)$-val, és $g(x) \to g(a)$ a folytonosság miatt.)*
- **$f^*$-os ekvivalencia:** $f$ pontosan akkor differenciálható $a$-ban, ha létezik olyan, az $a$-ban folytonos $f^*$ függvény, amelyre
  $$f(x) - f(a) = f^*(x)(x - a) \qquad \forall x \in D(f);$$
  ekkor $f'(a) = f^*(a)$.
  *(Bizonyítás: $\Rightarrow$: $f^*(x) = \frac{f(x) - f(a)}{x - a}$, ha $x \ne a$, és $f^*(a) = f'(a)$; ez a derivált definíciója szerint folytonos $a$-ban. $\Leftarrow$: $x \ne a$-ra $\frac{f(x) - f(a)}{x - a} = f^*(x) \to f^*(a)$.)*
- **Láncszabály:** Ha $f$ differenciálható $a$-ban, $g$ pedig $f(a)$-ban, akkor $g \circ f$ differenciálható $a$-ban, és
  $$(g \circ f)'(a) = g'(f(a)) \cdot f'(a).$$
  *(Bizonyítás: $g(f(x)) - g(f(a)) = g^*(f(x))\big(f(x) - f(a)\big) = g^*(f(x)) f^*(x)(x - a)$, és $h^* = (g^* \circ f) \cdot f^*$ folytonos $a$-ban, mert $f$ folytonos $a$-ban, $g^*$ folytonos $f(a)$-ban, $f^*$ folytonos $a$-ban. Így $(g \circ f)'(a) = h^*(a) = g'(f(a))f'(a)$. Az $f^*$-os alak azért kell, mert $\frac{g(f(x)) - g(f(a))}{f(x) - f(a)}$-val nem bővíthetünk, ha $f(x) = f(a)$ lehet.)*
