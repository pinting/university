# Analízis 1 – 14. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Házi feladat (a 13. feladatlapról):** 132., 134., 135., 136., 138. **Gyakorlásként:** 141. a).

Alapfogalmak és tételek a feladatsorhoz:

- **Összetett differenciálási technikák:** szorzat-, hányados- és láncszabály kombinálása, sok tényezős szorzat deriválása, inverz függvény differenciálási szabálya.
- **Elemi függvények deriváltjai:** trigonometrikus, arkusz, exponenciális ($\lim_{x\to 0} \frac{\sin x}{x} = 1$, $n(\sqrt[n]{2}-1) \to \log 2$), racionális kitevőjű hatvány ($x^{p/q}$), hiperbolikus ($\operatorname{sh}, \operatorname{ch}, \operatorname{th}, \operatorname{cth}$) és area ($\operatorname{arsh}, \operatorname{arch}, \operatorname{arth}$) függvények deriváltjai.
- **Patológiák és érintési feladatok:** mindenütt differenciálható függvény nem korlátos deriválttal ($x^2\sin(1/x^2)$), harmadfokú polinom érintése az $x$-tengellyel ($4p^3 + 27q^2 = 0$).

## 140. feladat

$f(x) = x(x + 1) \cdots (x + 100)$. $f'(0) = ?$

**Megoldás.**

Írjuk fel $f$-et úgy, hogy leválasztjuk belőle az $x$ tényezőt: legyen
$$g(x) = (x + 1)(x + 2) \cdots (x + 100),$$
így $f(x) = x \cdot g(x)$ és $f(0) = 0$.

**1. módszer (közvetlenül a derivált definíciójából — a leggyorsabb!):**
$$f'(0) = \lim_{h \to 0} \frac{f(0 + h) - f(0)}{h} = \lim_{h \to 0} \frac{h \cdot g(h) - 0}{h} = \lim_{h \to 0} g(h).$$
Mivel $g$ polinom, folytonos a $0$-ban, ezért behelyettesíthetünk:
$$f'(0) = g(0) = (0 + 1)(0 + 2) \cdots (0 + 100) = 1 \cdot 2 \cdots 100 = \mathbf{100!}.$$

**2. módszer (szorzatszabállyal):**
A $f(x) = x \cdot g(x)$ szorzatra a szorzatszabályt alkalmazva:
$$f'(x) = (x)' \cdot g(x) + x \cdot g'(x) = g(x) + x \cdot g'(x).$$
Helyettesítsük be $x = 0$-t (ekkor $0 \cdot g'(0) = 0$, tehát $g'(0)$-t ki sem kell számolni!):
$$f'(0) = g(0) + 0 \cdot g'(0) = g(0) = \mathbf{100!}.$$

::: elmelet
**Elméleti háttér — sok tényezős szorzat deriváltja gyökhelyen.**

Teljes indukcióval az $n$-tényezős szorzatszabály:
$$(f_1 f_2 \cdots f_n)' = \sum_{i=1}^n f_1 \cdots f_{i-1} f_i' f_{i+1} \cdots f_n.$$
Ha a vizsgált $a$ pontban pontosan egy tényező ($f_k(a) = 0$) tűnik el, akkor a $n$ tagú összegből a többi $n - 1$ tag mind tartalmazza a $0$ értékű $f_k(a)$ tényezőt, így kiesnek, és egyetlen tag marad meg: $f_k'(a) \prod_{i \neq k} f_i(a)$. Ugyanígy a fenti $f$-re bármely $k \in \{0, 1, \dots, 100\}$ gyöknél: $f'(-k) = (-1)^k k!\,(100 - k)!$.
:::

## 141. feladat

Határozzuk meg a következő függvények deriváltjait:

a) $\dfrac{x^2 + 7x - 1}{7x^3 + 8}$; b) $x^7 \sqrt{x + 3\sqrt{x}}$; c) $(x^{10} + 6x + 1)^{2019}$.

**Megoldás.**

**a) $f(x) = \dfrac{x^2 + 7x - 1}{7x^3 + 8}$:**
- *Értelmezési tartomány és differenciálhatóság:* $7x^3 + 8 \neq 0 \iff x^3 \neq -\frac{8}{7} \iff x \neq -\sqrt[3]{\frac{8}{7}}$. Az $D(f) = \mathbb{R} \setminus \left\{-\sqrt[3]{\frac{8}{7}}\right\}$ halmazon mindenhol differenciálható (racionális törtfüggvény).
- *Számolás a hányadosszabállyal* $\bigl(\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}\bigr)$:
  $$f'(x) = \frac{(x^2 + 7x - 1)'(7x^3 + 8) - (x^2 + 7x - 1)(7x^3 + 8)'}{(7x^3 + 8)^2} = \frac{(2x + 7)(7x^3 + 8) - (x^2 + 7x - 1) \cdot 21x^2}{(7x^3 + 8)^2}.$$
  Bontsuk fel a számláló zárójeleit:
  $$(2x + 7)(7x^3 + 8) = 14x^4 + 49x^3 + 16x + 56,$$
  $$(x^2 + 7x - 1) \cdot 21x^2 = 21x^4 + 147x^3 - 21x^2.$$
  Kivonva a másodikat az elsőből:
  $$(14 - 21)x^4 + (49 - 147)x^3 + 21x^2 + 16x + 56 = -7x^4 - 98x^3 + 21x^2 + 16x + 56.$$
  Tehát:
  $$f'(x) = \mathbf{\frac{-7x^4 - 98x^3 + 21x^2 + 16x + 56}{(7x^3 + 8)^2}} \qquad \left(x \neq -\sqrt[3]{\frac{8}{7}}\right).$$

**b) $g(x) = x^7 \sqrt{x + 3\sqrt{x}}$:**
- *Értelmezési tartomány:* $\sqrt{x}$ miatt $x \ge 0$ szükséges; ekkor $x + 3\sqrt{x} \ge 0$ is automatikusan teljesül, tehát $D(g) = [0, +\infty)$.
- *Számolás $x > 0$-ra* (itt mind $x^7$, mind a belső $x + 3\sqrt{x} > 0$, mind a külső $\sqrt{\cdot}$ differenciálható): a szorzatszabállyal, majd $(\sqrt{u})' = \frac{u'}{2\sqrt{u}}$ láncszabállyal:
  $$g'(x) = (x^7)'\sqrt{x + 3\sqrt{x}} + x^7\left(\sqrt{x + 3\sqrt{x}}\right)' = 7x^6\sqrt{x + 3\sqrt{x}} + x^7 \cdot \frac{1 + \dfrac{3}{2\sqrt{x}}}{2\sqrt{x + 3\sqrt{x}}}.$$
  Hozzuk közös nevezőre ($4\sqrt{x + 3\sqrt{x}}$ megfelelő bővítéssel):
  $$\begin{aligned}
  g'(x) &= \frac{14x^6(x + 3\sqrt{x}) + x^7\left(1 + \frac{3}{2\sqrt{x}}\right)}{2\sqrt{x + 3\sqrt{x}}} = \frac{14x^7 + 42x^6\sqrt{x} + x^7 + \frac{3}{2}x^6\sqrt{x}}{2\sqrt{x + 3\sqrt{x}}} \\
  &= \frac{15x^7 + \frac{87}{2}x^6\sqrt{x}}{2\sqrt{x + 3\sqrt{x}}} = \mathbf{\frac{30x^7 + 87x^6\sqrt{x}}{4\sqrt{x + 3\sqrt{x}}}} \qquad (x > 0).
  \end{aligned}$$
  *(Megjegyzés a végpontról: $x = 0$-ban $g$ csak jobbról értelmezett, és $\frac{g(h) - g(0)}{h} = h^6\sqrt{h + 3\sqrt{h}} \xrightarrow{h \to 0^+} 0$, tehát $g'_+(0) = 0$.)*

**c) $h(x) = (x^{10} + 6x + 1)^{2019}$:**
- *Értelmezési tartomány:* minden $x \in \mathbb{R}$-en értelmezett és differenciálható (polinom).
- *Számolás a láncszabállyal* (külső függvény $u^{2019}$, belső $u(x) = x^{10} + 6x + 1$):
  $$h'(x) = 2019(x^{10} + 6x + 1)^{2018} \cdot (x^{10} + 6x + 1)' = \mathbf{2019(x^{10} + 6x + 1)^{2018}(10x^9 + 6)}.$$

::: elmelet
**Elméleti háttér — a láncszabály szisztematikus alkalmazása („kívülről befelé”).**

Összetett függvény deriválásakor mindig a legkülső művelettől haladunk befelé:
- $\bigl(u(x)^n\bigr)' = n\,u(x)^{n-1}\,u'(x)$,
- $\bigl(\sqrt{u(x)}\bigr)' = \frac{u'(x)}{2\sqrt{u(x)}}$ (csak ahol $u(x) > 0$!),
- mindig először rögzítsük az értelmezési tartományt és a gyök/nevező miatti kizárt pontokat, majd csak azokon kívül alkalmazzuk vakon a képleteket!
:::

## 142. feladat

Tegyük fel, hogy $f(x)$ differenciálható $\mathbb{R}$-en és $y = f(x^2)$. $y' = ?$

**Megoldás.**

Tekintsük az $y = (f \circ g)(x) = f\bigl(g(x)\bigr)$ kompozíciót, ahol a belső függvény $g(x) = x^2$.
- $g$ minden $x \in \mathbb{R}$-re differenciálható, és $g'(x) = 2x$.
- $f$ a feltevés szerint az egész $\mathbb{R}$-en (így speciálisan minden $g(x) = x^2$ helyen) differenciálható.

A **láncszabály** szerint tehát $y$ is minden $x \in \mathbb{R}$-re differenciálható, és:
$$y'(x) = f'\bigl(g(x)\bigr) \cdot g'(x) = \mathbf{2x\,f'(x^2)}.$$

*(Vigyázat! Az $f'(x^2)$ jelölés az $f'$ függvény helyettesítési értékét jelenti az $x^2$ helyen — először deriváljuk $f$-et a változója szerint, majd behelyettesítjük $x^2$-et, és csak ezután szorzunk $2x$-szel! Például $f(t) = \sin t$ esetén $f'(t) = \cos t$, így $\bigl(\sin(x^2)\bigr)' = 2x\cos(x^2)$.)*

::: elmelet
**Elméleti háttér — miért működik $x = 0$-ban is gond nélkül?**

Az $a = 0$ pontban a belső $g(x) = x^2$ függvény nem injektív ($g(h) = g(-h)$), így a hagyományos $\frac{f(g(x))-f(g(a))}{g(x)-g(a)} \cdot \frac{g(x)-g(a)}{x-a}$ bővítés (bár itt $g(x) \neq g(0)$ pontozott környezetben teljesül) általában (pl. $x^2 \sin(1/x)$ belső függvényre) csődöt mondana! Az $f^*$-os bizonyítás azonban feltétel nélkül igazolja a láncszabályt: itt $y'(0) = 2 \cdot 0 \cdot f'(0) = 0$.
:::

## 143*. feladat

Van-e olyan $f : \mathbb{R} \to \mathbb{R}$ függvény mely minden pontban differenciálható, de $f'$ nem korlátos $[0, 1]$-en?

**Megoldás.**

**Van.** Definiáljuk a következő függvényt $\mathbb{R}$-en:
$$f(x) = \begin{cases} x^2 \sin\!\left(\dfrac{1}{x^2}\right), & \text{ha } x \neq 0, \\ 0, & \text{ha } x = 0. \end{cases}$$

Ellenőrizzük mindkét feltételt:
1. **$f$ minden $x \in \mathbb{R}$-re differenciálható:**
   - *Ha $x \neq 0$:* itt $x^2$, $\frac{1}{x^2}$ és $\sin$ differenciálhatók, így a szorzat- és a láncszabály alapján:
     $$f'(x) = 2x\sin\!\left(\frac{1}{x^2}\right) + x^2\cos\!\left(\frac{1}{x^2}\right) \cdot \left(-\frac{2}{x^3}\right) = 2x\sin\!\left(\frac{1}{x^2}\right) - \frac{2}{x}\cos\!\left(\frac{1}{x^2}\right).$$
   - *Ha $x = 0$:* használjuk a derivált definícióját ($h \neq 0$):
     $$0 \le \left|\frac{f(h) - f(0)}{h}\right| = \left|\frac{h^2 \sin(1/h^2)}{h}\right| = |h|\left|\sin\!\left(\frac{1}{h^2}\right)\right| \le |h| \xrightarrow{h \to 0} 0.$$
     A rendőrelv szerint $\lim_{h \to 0} \frac{f(h) - f(0)}{h} = 0$, így $f$ differenciálható a $0$-ban is, és **$f'(0) = 0$**.

2. **$f'$ nem korlátos a $[0, 1]$ intervallumon:**
   Tekintsük az $x_k = \dfrac{1}{\sqrt{2k\pi}}$ ($k \in \mathbb{N} = \{1, 2, \dots\}$) sorozatot. Minden $k \ge 1$-re $0 < x_k < \frac{1}{\sqrt{2\pi}} < 1$, tehát $x_k \in (0, 1) \subset [0, 1]$. Ezeken a pontokon $\frac{1}{x_k^2} = 2k\pi$, tehát $\sin(2k\pi) = 0$ és $\cos(2k\pi) = 1$, így:
   $$f'(x_k) = 2x_k \cdot 0 - \frac{2}{x_k} \cdot 1 = -2\sqrt{2k\pi} \xrightarrow{k \to \infty} -\infty.$$
   *(Hasonlóan $y_k = \frac{1}{\sqrt{(2k+1)\pi}} \in (0, 1)$ mentén $f'(y_k) = +2\sqrt{(2k+1)\pi} \to +\infty$.)*
   Tehát $f'$ sem alulról, sem felülről nem korlátos a $[0, 1]$ korlátos, zárt intervallumon. $\blacksquare$

::: elmelet
**Elméleti háttér — folytonos vs. nem folytonos deriváltak, Weierstrass-tétel.**

Ha $f'$ *folytonos* lenne $[0, 1]$-en ($f \in C^1[0, 1]$), akkor a Weierstrass-tétel szerint $f'$ biztosan korlátos volna $[0, 1]$-en! A fenti ellenpélda éppen ezért csak úgy jöhet létre, hogy $f'$ **szakad a $0$-ban** (másodfajú szakadása van). Viszont megfigyelhető, hogy Darboux tétele továbbra is igaz marad: $f'$ minden két értéke között minden értéket felvesz $(0, 1)$-en!
*(Figyelem: az egyszerűbb $x^2 \sin(1/x)$ példában $f'(x) = 2x\sin(1/x) - \cos(1/x)$ még korlátos maradt $[0, 1]$-en — ott már szakad $f'$, de a nem korlátossághoz gyorsabb belső szögfrekvencia, pl. $1/x^2$ kell!)*
:::

## 144. feladat

a) $\displaystyle\lim_{x \to 0} \frac{\sin 5x}{x} = ?$ b) $\displaystyle\lim_{x \to 0} \frac{1 - \cos x}{x^2} = ?$

**Megoldás.**

Alkalmazzuk az alaphatárértéket: $\displaystyle\lim_{u \to 0} \frac{\sin u}{u} = 1$.

**a)** $x \neq 0$ esetén bővítsük a számlálót és a nevezőt $5$-tel:
$$\frac{\sin 5x}{x} = 5 \cdot \frac{\sin(5x)}{5x}.$$
Mivel az $u = \varphi(x) = 5x$ belső függvény folytonos, $x \to 0$ esetén $u \to 0$, és $x \neq 0 \implies u = 5x \neq 0$, az összetett függvény határértékére vonatkozó tétel szerint:
$$\lim_{x \to 0} \frac{\sin 5x}{x} = 5 \cdot \lim_{u \to 0} \frac{\sin u}{u} = 5 \cdot 1 = \mathbf{5}.$$

**b)** Használjuk az $1 - \cos x = 2\sin^2\frac{x}{2}$ trigonometrikus félszögazonosságot ($\cos 2\alpha = 1 - 2\sin^2\alpha$, $\alpha = \frac{x}{2}$ választással):
$$\frac{1 - \cos x}{x^2} = \frac{2\sin^2\!\left(\frac{x}{2}\right)}{x^2} = \frac{2\sin^2\!\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2} = \frac{1}{2}\left(\frac{\sin\!\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2 \qquad (x \neq 0).$$
Az $u = \frac{x}{2} \to 0$ ($u \neq 0$) helyettesítéssel és a négyzetre emelés folytonosságával:
$$\lim_{x \to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2} \cdot \left(\lim_{u \to 0} \frac{\sin u}{u}\right)^2 = \frac{1}{2} \cdot 1^2 = \mathbf{\frac{1}{2}}.$$

*(Alternatív megoldás b)-re: bővítsünk $(1 + \cos x)$-szel ($x$ egy kis pontozott környezetében $1 + \cos x > 0$):*
$$\frac{1 - \cos x}{x^2} = \frac{1 - \cos^2 x}{x^2(1 + \cos x)} = \left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1 + \cos x} \xrightarrow{x \to 0} 1^2 \cdot \frac{1}{1 + 1} = \frac{1}{2}.$$

::: elmelet
**Elméleti háttér — az elsőrendű és másodrendű trigonometrikus nevezetes határértékek.**

A két kapott határérték:
$$\sin x \sim x \quad (x \to 0) \qquad \text{és} \qquad 1 - \cos x \sim \frac{x^2}{2} \quad (x \to 0)$$
(azaz $\cos x = 1 - \frac{x^2}{2} + o(x^2)$). Általánosabb formában tetszőleges $a, b \neq 0$-ra $\lim_{x \to 0} \frac{\sin(ax)}{\sin(bx)} = \frac{a}{b}$, és $\lim_{x \to 0} \frac{1 - \cos(ax)}{x^2} = \frac{a^2}{2}$.
:::

## 145. feladat

A tanult differenciálási szabályokat felhasználva határozzuk meg a következő függvények deriváltjait:

a) $\sin(\sin(\sin x))$; b) $\sqrt{x + \sqrt{x + \sqrt{x}}}$; c) $\dfrac{\sin^2 x}{\sin x^2}$; d) $\arccos\left(\dfrac1x\right)$; e) $\operatorname{arctg} \dfrac{1 + x}{1 - x}$;

f) $\arcsin(\sin^2 x)$; g) $\log(\log x)$; h) $e^{x^2} \cdot \operatorname{ctg} x$; i) $\log\left(\operatorname{tg} \frac{x}{2}\right)$.

**Megoldás.**

*(Minden feladatban meghatározzuk az értelmezési és differenciálhatósági tartományt is, és $\log$ a természetes alapú logaritmust jelenti.)*

**a) $\bigl(\sin(\sin(\sin x))\bigr)'$:**
- *Tartomány:* minden $x \in \mathbb{R}$-en értelmezett és differenciálható.
- *Láncszabály kétszer:*
  $$\bigl(\sin(\sin(\sin x))\bigr)' = \cos\bigl(\sin(\sin x)\bigr) \cdot \bigl(\sin(\sin x)\bigr)' = \mathbf{\cos\bigl(\sin(\sin x)\bigr) \cdot \cos(\sin x) \cdot \cos x}.$$

**b) $\left(\sqrt{x + \sqrt{x + \sqrt{x}}}\right)'$:**
- *Tartomány:* $\sqrt{x}$ miatt $x \ge 0$; ekkor a belső gyökök alatti mennyiségek $\ge 0$. A deriválhatósághoz $x > 0$ szükséges (a $0$-ban $\sqrt{x}$ miatt jobb oldali deriváltja sincs: $\frac{\sqrt{h + \sqrt{h+\sqrt{h}}}}{h} \ge \frac{h^{1/4}}{h} \to +\infty$).
- *Háromszoros láncszabály ($x > 0$):*
  $$\left(\sqrt{x + \sqrt{x + \sqrt{x}}}\right)' = \mathbf{\frac{1}{2\sqrt{x + \sqrt{x + \sqrt{x}}}} \cdot \left(1 + \frac{1}{2\sqrt{x + \sqrt{x}}} \cdot \left(1 + \frac{1}{2\sqrt{x}}\right)\right)}.$$

**c) $\left(\dfrac{\sin^2 x}{\sin x^2}\right)'$:**
- *Tartomány:* $\sin(x^2) \neq 0 \iff x^2 \neq k\pi$ ($k \in \mathbb{N}_0 = \{0, 1, 2, \dots\}$), vagyis $x \neq 0$ és $x \neq \pm\sqrt{k\pi}$ ($k \in \mathbb{N}$).
- *Hányados- és láncszabály* ($(\sin^2 x)' = 2\sin x\cos x = \sin 2x$, $(\sin(x^2))' = 2x\cos(x^2)$):
  $$\left(\frac{\sin^2 x}{\sin x^2}\right)' = \frac{2\sin x\cos x \cdot \sin(x^2) - \sin^2 x \cdot 2x\cos(x^2)}{\sin^2(x^2)} = \mathbf{\frac{\sin 2x \cdot \sin(x^2) - 2x\sin^2 x \cos(x^2)}{\sin^2(x^2)}}.$$

**d) $\left(\arccos\left(\dfrac{1}{x}\right)\right)'$:**
- *Tartomány:* $-1 \le \frac{1}{x} \le 1 \iff |x| \ge 1$. Az $\arccos u$ pontosan a $(-1, 1)$ nyílt intervallumon differenciálható, tehát a kompozíció a $|x| > 1$ tartományon ($x \in (-\infty, -1) \cup (1, +\infty)$) differenciálható (az $x = \pm 1$ helyeken függőleges érintő van).
- *Láncszabály ($|x| > 1$):*
  $$\left(\arccos\frac{1}{x}\right)' = -\frac{1}{\sqrt{1 - \frac{1}{x^2}}} \cdot \left(-\frac{1}{x^2}\right) = \frac{1}{x^2 \cdot \frac{\sqrt{x^2 - 1}}{|x|}} = \mathbf{\frac{1}{|x|\sqrt{x^2 - 1}}}.$$
  *(Vigyázat! Ne írjuk $x$-et $|x|$ helyett, mert $\sqrt{x^2} = |x|$! Negatív $x < -1$ esetén a derivált ugyanúgy pozitív, hiszen $x \mapsto \frac{1}{x}$ csökken és $\arccos$ is csökken, két csökkenő függvény kompozíciója pedig növekvő!)*

**e) $\left(\operatorname{arctg}\dfrac{1 + x}{1 - x}\right)'$:**
- *Tartomány:* $x \neq 1$, ezen a $\mathbb{R} \setminus \{1\}$ tartományon mindenütt differenciálható.
- *Lánc- és hányadosszabály ($x \neq 1$):*
  Először $\left(\frac{1 + x}{1 - x}\right)' = \frac{1 \cdot (1 - x) - (1 + x) \cdot (-1)}{(1 - x)^2} = \frac{2}{(1 - x)^2}$, valamint
  $$1 + \left(\frac{1 + x}{1 - x}\right)^2 = \frac{(1 - x)^2 + (1 + x)^2}{(1 - x)^2} = \frac{1 - 2x + x^2 + 1 + 2x + x^2}{(1 - x)^2} = \frac{2(1 + x^2)}{(1 - x)^2}.$$
  Így:
  $$\left(\operatorname{arctg}\frac{1 + x}{1 - x}\right)' = \frac{1}{1 + \left(\frac{1 + x}{1 - x}\right)^2} \cdot \frac{2}{(1 - x)^2} = \frac{(1 - x)^2}{2(1 + x^2)} \cdot \frac{2}{(1 - x)^2} = \mathbf{\frac{1}{1 + x^2}} \qquad (x \neq 1).$$
  *(Miért ilyen egyszerű? A tangens addíciós képlete szerint $\operatorname{tg}\left(\operatorname{arctg} x + \frac{\pi}{4}\right) = \frac{x + 1}{1 - x}$, így $\operatorname{arctg}\frac{1 + x}{1 - x} = \operatorname{arctg} x + \frac{\pi}{4}$ ha $x < 1$, illetve $\operatorname{arctg} x - \frac{3\pi}{4}$ ha $x > 1$ — mindkét szakaszon egy konstansban tér el $\operatorname{arctg} x$-től!)*

**f) $\bigl(\arcsin(\sin^2 x)\bigr)'$:**
- *Tartomány:* $\sin^2 x \in [0, 1] \subseteq [-1, 1]$, így az egész $\mathbb{R}$-en értelmezett. Az $\arcsin$ azonban a $\pm 1$ végpontokban nem differenciálható, ezért a kompozíció csak ott differenciálható, ahol $\sin^2 x < 1$, azaz $\cos x \neq 0$ ($x \neq \frac{\pi}{2} + k\pi$, $k \in \mathbb{Z}$).
- *Láncszabály ($\cos x \neq 0$):* használjuk, hogy $1 - \sin^4 x = (1 - \sin^2 x)(1 + \sin^2 x) = \cos^2 x (1 + \sin^2 x)$:
  $$\bigl(\arcsin(\sin^2 x)\bigr)' = \frac{(\sin^2 x)'}{\sqrt{1 - (\sin^2 x)^2}} = \frac{2\sin x \cos x}{\sqrt{\cos^2 x(1 + \sin^2 x)}} = \frac{2\sin x \cos x}{|\cos x|\sqrt{1 + \sin^2 x}} = \mathbf{\operatorname{sgn}(\cos x) \frac{2\sin x}{\sqrt{1 + \sin^2 x}}}.$$
  *(Az $x = \frac{\pi}{2} + k\pi$ pontokban a féloldali deriváltak $\pm\sqrt{2}$, tehát ott töréspont van.)*

**g) $\bigl(\log(\log x)\bigr)'$:**
- *Tartomány:* $\log x > 0 \iff x > 1$, ezen az $(1, +\infty)$ tartományon differenciálható.
- *Láncszabály ($x > 1$):*
  $$\bigl(\log(\log x)\bigr)' = \frac{1}{\log x} \cdot (\log x)' = \mathbf{\frac{1}{x \log x}}.$$

**h) $\bigl(e^{x^2} \cdot \operatorname{ctg} x\bigr)'$:**
- *Tartomány:* $\sin x \neq 0 \iff x \neq k\pi$ ($k \in \mathbb{Z}$), itt mindenütt differenciálható.
- *Szorzat- és láncszabály ($x \neq k\pi$):*
  $$\bigl(e^{x^2} \cdot \operatorname{ctg} x\bigr)' = (e^{x^2})' \operatorname{ctg} x + e^{x^2} (\operatorname{ctg} x)' = 2x e^{x^2} \operatorname{ctg} x - \frac{e^{x^2}}{\sin^2 x} = \mathbf{e^{x^2}\left(2x \operatorname{ctg} x - \frac{1}{\sin^2 x}\right)}.$$

**i) $\left(\log\left(\operatorname{tg}\dfrac{x}{2}\right)\right)'$:**
- *Tartomány:* $\operatorname{tg}\frac{x}{2} > 0 \iff k\pi < \frac{x}{2} < k\pi + \frac{\pi}{2} \iff x \in (2k\pi,\ (2k + 1)\pi)$ ($k \in \mathbb{Z}$), ezeken a nyílt intervallumokon differenciálható.
- *Láncszabály és trigonometrikus egyszerűsítés ($x \in (2k\pi, (2k+1)\pi)$):*
  $$\left(\log\left(\operatorname{tg}\frac{x}{2}\right)\right)' = \frac{1}{\operatorname{tg}\frac{x}{2}} \cdot \frac{1}{\cos^2\frac{x}{2}} \cdot \frac{1}{2} = \frac{\cos\frac{x}{2}}{\sin\frac{x}{2}} \cdot \frac{1}{2\cos^2\frac{x}{2}} = \frac{1}{2\sin\frac{x}{2}\cos\frac{x}{2}} = \mathbf{\frac{1}{\sin x}}.$$
  *(Ez az i) képlet az integrálszámítás egyik nevezetes helyettesítésének alapja: $\int \frac{1}{\sin x}\,dx = \log\left|\operatorname{tg}\frac{x}{2}\right| + C$!)*

::: elmelet
**Elméleti háttér — az elemi függvények deriváltjainak teljes összefoglalása és buktatói.**

1. *Gyök alatt négyzet:* $\sqrt{u^2} = |u|$ — emiatt jelenik meg abszolút érték d)-ben és f)-ben!
2. *Inverz függvények végpontjai:* $\arcsin u$ és $\arccos u$ csak $(-1, 1)$-en differenciálható (a $\pm 1$-ben a $\sin, \cos$ deriváltja $0$, ezért az inverzeknek függőleges érintőjük van). Ezért f)-ben kiesnek a $\sin^2 x = 1$ ($\cos x = 0$) pontok.
:::

## 146. feladat

Mutassuk meg, hogy $(\operatorname{sh} x)' = \operatorname{ch} x$, $(\operatorname{ch} x)' = \operatorname{sh} x$, $(\operatorname{th} x)' = \dfrac{1}{\operatorname{ch}^2 x}$, $(\operatorname{cth} x)' = -\dfrac{1}{\operatorname{sh}^2 x}$. (Ezeket a formulákat meg kell jegyezni!)

**Megoldás.**

Felhasználjuk, hogy $(e^x)' = e^x$ és a láncszabály szerint $(e^{-x})' = e^{-x} \cdot (-1) = -e^{-x}$ minden $x \in \mathbb{R}$-re.

1. **$(\operatorname{sh} x)' = \operatorname{ch} x$ ($x \in \mathbb{R}$):**
   $$(\operatorname{sh} x)' = \left(\frac{e^x - e^{-x}}{2}\right)' = \frac{e^x - (-e^{-x})}{2} = \frac{e^x + e^{-x}}{2} = \operatorname{ch} x.$$

2. **$(\operatorname{ch} x)' = \operatorname{sh} x$ ($x \in \mathbb{R}$):**
   $$(\operatorname{ch} x)' = \left(\frac{e^x + e^{-x}}{2}\right)' = \frac{e^x + (-e^{-x})}{2} = \frac{e^x - e^{-x}}{2} = \operatorname{sh} x.$$

3. **$(\operatorname{th} x)' = \dfrac{1}{\operatorname{ch}^2 x}$ ($x \in \mathbb{R}$):**
   Mivel $\operatorname{th} x = \frac{\operatorname{sh} x}{\operatorname{ch} x}$ és minden $x \in \mathbb{R}$-re $\operatorname{ch} x \ge 1 > 0$, a hányadosszabállyal és a $\operatorname{ch}^2 x - \operatorname{sh}^2 x = 1$ hiperbolikus alapképlettel:
   $$(\operatorname{th} x)' = \frac{(\operatorname{sh} x)' \operatorname{ch} x - \operatorname{sh} x (\operatorname{ch} x)'}{\operatorname{ch}^2 x} = \frac{\operatorname{ch} x \cdot \operatorname{ch} x - \operatorname{sh} x \cdot \operatorname{sh} x}{\operatorname{ch}^2 x} = \frac{\operatorname{ch}^2 x - \operatorname{sh}^2 x}{\operatorname{ch}^2 x} = \frac{1}{\operatorname{ch}^2 x}.$$

4. **$(\operatorname{cth} x)' = -\dfrac{1}{\operatorname{sh}^2 x}$ ($x \in \mathbb{R} \setminus \{0\}$):**
   Mivel $\operatorname{sh} x = 0 \iff x = 0$, a $\operatorname{cth} x = \frac{\operatorname{ch} x}{\operatorname{sh} x}$ hányados $\mathbb{R} \setminus \{0\}$-n értelmezett és differenciálható:
   $$(\operatorname{cth} x)' = \frac{(\operatorname{ch} x)' \operatorname{sh} x - \operatorname{ch} x (\operatorname{sh} x)'}{\operatorname{sh}^2 x} = \frac{\operatorname{sh}^2 x - \operatorname{ch}^2 x}{\operatorname{sh}^2 x} = -\frac{\operatorname{ch}^2 x - \operatorname{sh}^2 x}{\operatorname{sh}^2 x} = -\frac{1}{\operatorname{sh}^2 x}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — miért nincs mínuszjel a $(\operatorname{ch} x)'$-ben?**

A trigonometriai képletekhez képest az egyetlen szembetűnő különbség $(\cos x)' = -\sin x$ vs. $(\operatorname{ch} x)' = +\operatorname{sh} x$. Ez azért van, mert $e^x$ és $e^{-x}$ deriváláskor csak a második tag kap mínuszt, ami $\operatorname{ch}$-t $\operatorname{sh}$-ba és vissza viszi anélkül, hogy átfordítaná az előjelet ($\operatorname{sh}'' = \operatorname{sh}$, $\operatorname{ch}'' = \operatorname{ch}$). Emiatt $\operatorname{th}' x = 1 - \operatorname{th}^2 x$, míg $\operatorname{tg}' x = 1 + \operatorname{tg}^2 x$.
:::

## 147. feladat

Az inverz függvény differenciálási szabálya segítségével mutassuk meg, hogy $(\operatorname{arsh} x)' = \dfrac{1}{\sqrt{x^2 + 1}}$, $(\operatorname{arch} x)' = \dfrac{1}{\sqrt{x^2 - 1}}$, $(\operatorname{arth} x)' = \dfrac{1}{1 - x^2}$. (Ezeket a formulákat meg kell jegyezni!)

**Megoldás.**

Emlékeztető az **inverz függvény differenciálási szabályára**: ha $f$ folytonos és szigorúan monoton egy intervallumon, $c$ belső pont és $f'(c) \neq 0$, akkor az $f^{-1}$ inverz függvény differenciálható $x = f(c)$-ben, és $(f^{-1})'(x) = \dfrac{1}{f'(c)}$, ahol $c = f^{-1}(x)$.

1. **$(\operatorname{arsh} x)' = \dfrac{1}{\sqrt{x^2 + 1}}$ ($x \in \mathbb{R}$):**
   Az $f(t) = \operatorname{sh} t$ függvény folytonos és szigorúan monoton nő $\mathbb{R}$-en ($\mathbb{R} \to \mathbb{R}$ bijekció), deriváltja $f'(t) = \operatorname{ch} t \ge 1 > 0$. Legyen $x \in \mathbb{R}$ és $c = \operatorname{arsh} x$, azaz $\operatorname{sh} c = x$. Mivel $\operatorname{ch} c > 0$ és $\operatorname{ch}^2 c - \operatorname{sh}^2 c = 1$, ezért $\operatorname{ch} c = +\sqrt{1 + \operatorname{sh}^2 c} = \sqrt{1 + x^2}$. Így:
   $$(\operatorname{arsh} x)' = \frac{1}{\operatorname{ch} c} = \frac{1}{\sqrt{x^2 + 1}} \qquad (x \in \mathbb{R}).$$

2. **$(\operatorname{arch} x)' = \dfrac{1}{\sqrt{x^2 - 1}}$ ($x > 1$):**
   Az $\operatorname{arch} : [1, +\infty) \to [0, +\infty)$ a $\operatorname{ch}|_{[0, +\infty)}$ szigorúan monoton növő és folytonos függvény inverze. Legyen $x > 1$, ekkor $c = \operatorname{arch} x > 0$ belső pont, és $\operatorname{ch} c = x$. Mivel $c > 0$, itt $\operatorname{ch}'(c) = \operatorname{sh} c > 0$ (mert $\operatorname{sh} c = \frac{e^c - e^{-c}}{2} > 0$), és $\operatorname{ch}^2 c - \operatorname{sh}^2 c = 1$-ből a pozitív gyököt kell venni: $\operatorname{sh} c = +\sqrt{\operatorname{ch}^2 c - 1} = \sqrt{x^2 - 1}$. Így:
   $$(\operatorname{arch} x)' = \frac{1}{\operatorname{sh} c} = \frac{1}{\sqrt{x^2 - 1}} \qquad (x > 1).$$
   *(Az $x = 1$ végpontban $c = 0$, ahol $\operatorname{sh} 0 = 0$, így $\operatorname{arch}$ az $1$-ben jobbról sem differenciálható: függőleges érintője van.)*

3. **$(\operatorname{arth} x)' = \dfrac{1}{1 - x^2}$ ($|x| < 1$):**
   A $f(t) = \operatorname{th} t$ függvény folytonos és szigorúan monoton nő $\mathbb{R}$-en ($f'(t) = \frac{1}{\operatorname{ch}^2 t} > 0$), értékkészlete $(-1, 1)$, így inverze $\operatorname{arth} : (-1, 1) \to \mathbb{R}$. Legyen $x \in (-1, 1)$ és $c = \operatorname{arth} x$, azaz $\operatorname{th} c = x$. Osszuk el a $\operatorname{ch}^2 c - \operatorname{sh}^2 c = 1$ azonosságot $\operatorname{ch}^2 c > 0$-nal:
   $$1 - \operatorname{th}^2 c = \frac{1}{\operatorname{ch}^2 c}.$$
   Ebből az inverz szabálya szerint:
   $$(\operatorname{arth} x)' = \frac{1}{f'(c)} = \frac{1}{\frac{1}{\operatorname{ch}^2 c}} = \frac{1}{1 - \operatorname{th}^2 c} = \frac{1}{1 - x^2} \qquad (-1 < x < 1). \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — ellenőrzés a logaritmikus alakból és integrálási alkalmazás.**

A 126. feladatban levezettük a zárt logaritmikus alakokat is, amelyekből a láncszabály közvetlenül igazolja ugyanezeket:
- $\bigl(\log(x + \sqrt{x^2 + 1})\bigr)' = \frac{1 + \frac{x}{\sqrt{x^2 + 1}}}{x + \sqrt{x^2 + 1}} = \frac{\sqrt{x^2 + 1} + x}{\sqrt{x^2 + 1}(x + \sqrt{x^2 + 1})} = \frac{1}{\sqrt{x^2 + 1}}$;
- ugyanígy $\operatorname{arch}$ és $\operatorname{arth} x = \frac{1}{2}\log\frac{1+x}{1-x}$ esetén is. Ezek a deriváltak az $\int \frac{dx}{\sqrt{x^2 \pm 1}}$ és $\int \frac{dx}{1 - x^2}$ primitív függvényeit adják az integrálszámításban!
:::

## 148. feladat

Mutassuk meg a differenciálási szabályokat használva, hogy $\left(x^{\frac{p}{q}}\right)' = \frac{p}{q} x^{\frac{p}{q} - 1}$.

**Megoldás.**

Legyen $p \in \mathbb{Z}$, $q \in \mathbb{N} = \{1, 2, \dots\}$ és $x > 0$ (ahol a racionális kitevőjű hatvány minden $p, q$-ra értelmezett és pozitív). Bontsuk a bizonyítást három természetes lépésre!

1. **Egész kitevő ($n \in \mathbb{Z}$):**
   - Ha $n \in \mathbb{N}$: a $137.$ feladatban igazoltuk, hogy $(t^n)' = n t^{n-1}$.
   - Ha $n = 0$: $(t^0)' = (1)' = 0 = 0 \cdot t^{-1}$.
   - Ha $n = -m$ ($m \in \mathbb{N}$): a reciprokszabállyal ($t \neq 0$-ra):
     $$(t^{-m})' = \left(\frac{1}{t^m}\right)' = -\frac{(t^m)'}{(t^m)^2} = -\frac{m t^{m-1}}{t^{2m}} = -m t^{-m-1} = n t^{n-1}.$$
   Tehát $(t^p)' = p t^{p-1}$ minden $p \in \mathbb{Z}$-re ($t > 0$).

2. **Törzskitevő ($x^{1/q}$, $q \in \mathbb{N}$):**
   Ha $q = 1$, akkor $(x^1)' = 1 = 1 \cdot x^0$. Ha $q \ge 2$, akkor a $\varphi(x) = x^{1/q} = \sqrt[q]{x}$ ($x > 0$) függvény a $g(t) = t^q$ ($t > 0$) szigorúan monoton növekvő, folytonos bijekció inverze. Mivel $g$ differenciálható $(0, +\infty)$-en és $g'(t) = q t^{q-1} > 0$, az **inverz függvény differenciálási szabálya** szerint $t = x^{1/q}$ helyettesítéssel:
   $$\left(x^{1/q}\right)' = \frac{1}{g'\!\left(x^{1/q}\right)} = \frac{1}{q\left(x^{1/q}\right)^{q-1}} = \frac{1}{q\,x^{\frac{q-1}{q}}} = \frac{1}{q}\,x^{\frac{1}{q} - 1}.$$

3. **Általános racionális kitevő ($x^{p/q}$):**
   Mivel $x^{p/q} = \left(x^{1/q}\right)^p$, ez a külső $u \mapsto u^p$ ($u > 0$) és a belső $u(x) = x^{1/q}$ függvények kompozíciója. Alkalmazzuk a **láncszabályt** az 1. és 2. lépés felhasználásával:
   $$\left(x^{\frac{p}{q}}\right)' = p\left(x^{\frac{1}{q}}\right)^{p-1} \cdot \left(x^{\frac{1}{q}}\right)' = p\,x^{\frac{p - 1}{q}} \cdot \frac{1}{q}\,x^{\frac{1}{q} - 1} = \frac{p}{q}\,x^{\frac{p - 1}{q} + \frac{1}{q} - 1} = \frac{p}{q}\,x^{\frac{p}{q} - 1}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — az $x^\alpha$ képlet felépítése és $x \le 0$ esetei.**

A $(x^\alpha)' = \alpha x^{\alpha - 1}$ azonosság tehát már minden racionális $\alpha \in \mathbb{Q}$-ra igazolt pusztán az alapszabályokból, még az $e^x$-től függetlenül! Valós $\alpha \in \mathbb{R}$-re az $x^\alpha = e^{\alpha \log x}$ definícióval adódik ugyanez a láncszabályból. Páratlan $q$ esetén $x^{p/q}$ értelmezhető $x < 0$-ra is (és $x = 0$-ra ha $p/q > 0$; $0$-ban csak akkor differenciálható, ha $p/q > 1$, amikor a derivált $0$).
:::

## 149. feladat

$\lim_{n \to \infty} n\left(\sqrt[n]{2} - 1\right) = ?$

**Megoldás.**

**1. módszer (a derivált és az átviteli elv segítségével):**
Tekintsük az $f(x) = 2^x$ ($x \in \mathbb{R}$) függvényt és a $h_n = \frac{1}{n} \to 0$ ($h_n \neq 0$) sorozatot. Mivel $2^0 = 1$ és $\sqrt[n]{2} = 2^{1/n}$, a vizsgált sorozat éppen $f$ differenciahányadosa az $x = 0$ pontban:
$$n\left(\sqrt[n]{2} - 1\right) = \frac{2^{1/n} - 2^0}{\frac{1}{n}} = \frac{f(0 + h_n) - f(0)}{h_n}.$$
Tudjuk, hogy az $f(x) = 2^x$ exponenciális függvény differenciálható $0$-ban, és $(a^x)' = a^x \log a$, tehát $f'(x) = 2^x \log 2$ (ahol $\log = \ln$). Az **átviteli elv** alapján:
$$\lim_{n \to \infty} n\left(\sqrt[n]{2} - 1\right) = f'(0) = 2^0 \log 2 = \mathbf{\log 2} \quad (\approx 0{,}6931).$$

**2. módszer (deriválás nélkül, a 129. feladat segítségével):**
Legyen $u_n = \sqrt[n]{2} - 1$. Tudjuk, hogy $u_n > 0$ és $\lim_{n \to \infty} \sqrt[n]{2} = 1$, tehát $u_n \to 0+0$. A $\sqrt[n]{2} = 1 + u_n$ egyenlőségből $\log$ alapú logaritmussal $\frac{1}{n}\log 2 = \log(1 + u_n)$, azaz $n = \frac{\log 2}{\log(1 + u_n)}$. Behelyettesítve:
$$n\left(\sqrt[n]{2} - 1\right) = \log 2 \cdot \frac{u_n}{\log(1 + u_n)} = \frac{\log 2}{\dfrac{\log(1 + u_n)}{u_n}} \xrightarrow{n \to \infty} \frac{\log 2}{1} = \mathbf{\log 2}$$
(mivel a 129. feladat és az átviteli elv szerint $\frac{\log(1 + u_n)}{u_n} \to 1$).

::: elmelet
**Elméleti háttér — az exponenciális függvény deriváltja és a $(2^{1/n}-1)$ gyorsasága.**

A feladat megmutatja, hogy $\sqrt[n]{2}$ pontosan $1 + \frac{\log 2}{n} + o\!\left(\frac{1}{n}\right)$ ütemben tart $1$-hez. Általánosan bármely $a > 0$-ra $\lim_{n \to \infty} n(\sqrt[n]{a} - 1) = \log a$.
:::

## 150. feladat

a) $\Big(\log\left(x^2 + \sin(5x + 3)\right)\Big)' = ?$, b) $\Big(\operatorname{ctg}\left(\operatorname{arsh}(x^2) + \arcsin(5^x)\right)\Big)' = ?$

**Megoldás.**

**a) $f(x) = \log\bigl(x^2 + \sin(5x + 3)\bigr)$:**
- *Tartomány:* ott értelmezett és differenciálható, ahol a logaritmus argumentuma pozitív: $x^2 + \sin(5x + 3) > 0$ (mivel $\sin \ge -1$, ez minden $|x| > 1$-re biztosan teljesül, és $[-1, 1]$-ben is pl. $x = 0$-ban $\sin 3 > 0$).
- *Kétszeres láncszabály* ($(\log u)' = \frac{u'}{u}$, $(\sin(5x + 3))' = 5\cos(5x + 3)$):
  $$f'(x) = \frac{1}{x^2 + \sin(5x + 3)} \cdot \bigl(x^2 + \sin(5x + 3)\bigr)' = \mathbf{\frac{2x + 5\cos(5x + 3)}{x^2 + \sin(5x + 3)}}.$$

**b) $g(x) = \operatorname{ctg}\bigl(\operatorname{arsh}(x^2) + \arcsin(5^x)\bigr)$:**
- *Tartomány és differenciálhatóság:*
  - Az $\arcsin(5^x)$ miatt $5^x \le 1 \iff x \le 0$ szükséges; mivel $\arcsin$ a $(-1, 1)$ nyílt intervallumon differenciálható, itt **$x < 0$** kell ($5^x < 1$).
  - A külső $\operatorname{ctg} u$ miatt az argumentum nem lehet $\pi$ egész többszöröse: $u(x) = \operatorname{arsh}(x^2) + \arcsin(5^x) \neq k\pi$ ($k \in \mathbb{Z}$; az $x < 0$ tartományon $u(x) > 0$, így $k \in \mathbb{N}$ zárt ki egyes negatív $x$-eket, pl. $x \approx -3{,}34$-nél $u(x) = \pi$).
- *Láncszabály kívülről befelé* ($(\operatorname{ctg} u)' = -\frac{u'}{\sin^2 u}$, $(\operatorname{arsh} v)' = \frac{v'}{\sqrt{v^2 + 1}}$, $(\arcsin w)' = \frac{w'}{\sqrt{1 - w^2}}$, $(5^x)' = 5^x \log 5$):
  Először a belső $u(x)$ deriváltja ($x < 0$-ra):
  $$u'(x) = \frac{(x^2)'}{\sqrt{(x^2)^2 + 1}} + \frac{(5^x)'}{\sqrt{1 - (5^x)^2}} = \frac{2x}{\sqrt{x^4 + 1}} + \frac{5^x \log 5}{\sqrt{1 - 5^{2x}}}.$$
  Ezzel a külső $\operatorname{ctg}$ deriváltjával kombinálva (ahol $x < 0$ és $\sin u(x) \neq 0$):
  $$g'(x) = \mathbf{-\frac{1}{\sin^2\bigl(\operatorname{arsh}(x^2) + \arcsin(5^x)\bigr)} \cdot \left(\frac{2x}{\sqrt{x^4 + 1}} + \frac{5^x \log 5}{\sqrt{1 - 5^{2x}}}\right)}.$$

::: elmelet
**Elméleti háttér — az „értelmezési lánc” követése.**

Összetett függvények deriválásánál nem elég mechanikusan írni a képletet: az $x \le 0$ tartomány végpontja ($x = 0$) és a belső szinusz zérushelyei ($u(x) = k\pi$) kizárják az adott pontokat a differenciálhatóságból. A $(5^x)^2 = 5^{2x}$ átírás pedig segít az egyenlet és a gyök alatti kifejezés tiszta alakban tartásában.
:::

## 151. feladat

Az $f(x) = x^3 + px + q$ függvény a $p$ és $q$ paraméterek milyen értékei esetén érinti az $x$-tengelyt?

**Megoldás.**

Az $f$ függvény grafikonja pontosan akkor érinti az $x$-tengelyt ($y = 0$ egyenest) valamely $x_0 \in \mathbb{R}$ pontban, ha az $(x_0, f(x_0))$ pontbeli érintő egybeesik az $y = 0$ egyenessel:
$$f'(x_0)(x - x_0) + f(x_0) \equiv 0 \iff f(x_0) = 0 \quad \text{és} \quad f'(x_0) = 0.$$
*(Ekvivalensen: a görbe átmegy az $(x_0, 0)$ ponton, és ott vízszintes az érintője.)*

Számoljuk ki a deriváltat: $f'(x) = 3x^2 + p$. Így a keresett két feltétel az $(x_0, p, q)$ változókra:
$$\begin{cases} x_0^3 + p x_0 + q = 0, \\ 3x_0^2 + p = 0. \end{cases}$$

1. **Szükségesség:**
   A második egyenletből $3x_0^2 = -p$, azaz $x_0^2 = -\frac{p}{3}$ (ez már önmagában megköveteli, hogy $p \le 0$ legyen).
   Helyettesítsük be $x_0^2 = -\frac{p}{3}$-at az első egyenletbe:
   $$x_0(x_0^2 + p) + q = 0 \implies x_0\left(-\frac{p}{3} + p\right) + q = 0 \implies \frac{2p}{3} x_0 = -q.$$
   Emeljük négyzetre mindkét oldalt, és ismét írjuk be $x_0^2 = -\frac{p}{3}$-at:
   $$\frac{4p^2}{9} x_0^2 = q^2 \implies \frac{4p^2}{9} \left(-\frac{p}{3}\right) = q^2 \implies -\frac{4p^3}{27} = q^2 \iff 4p^3 + 27q^2 = 0.$$

2. **Elégségesség:**
   Tegyük fel, hogy teljesül a $4p^3 + 27q^2 = 0$ összefüggés! Ekkor $4p^3 = -27q^2 \le 0$, tehát szükségszerűen $p \le 0$. Mutassunk egy $x_0$ érintési pontot:
   - *Ha $p = 0$:* akkor $27q^2 = 0 \implies q = 0$, így $f(x) = x^3$, és $x_0 = 0$-ra $f(0) = 0$, $f'(0) = 0$ (érinti az $x$-tengelyt az origóban).
   - *Ha $p < 0$:* akkor definiáljuk az $x_0 = -\dfrac{3q}{2p}$ számot! Ellenőrizzük mindkét feltételt:
     $$f'(x_0) = 3\left(-\frac{3q}{2p}\right)^2 + p = \frac{27q^2}{4p^2} + p = \frac{27q^2 + 4p^3}{4p^2} = \frac{0}{4p^2} = 0,$$
     $$f(x_0) = x_0(x_0^2 + p) + q = x_0\left(-\frac{p}{3} + p\right) + q = \left(-\frac{3q}{2p}\right) \cdot \frac{2p}{3} + q = -q + q = 0.$$
   Mindkét esetben tehát $f$ valóban érinti az $x$-tengelyt az $x_0$ pontban.

**Válasz:** az $f(x) = x^3 + px + q$ függvény pontosan akkor érinti az $x$-tengelyt, ha
$$\mathbf{4p^3 + 27q^2 = 0}.$$

::: elmelet
**Elméleti háttér — a redukált harmadfokú egyenlet diszkriminánsa.**

A $\Delta = -(4p^3 + 27q^2)$ mennyiség az $x^3 + px + q$ polinom **diszkriminánsa**:
- Ha $\Delta > 0$ ($4p^3 + 27q^2 < 0$, vagyis a lokális maximum $> 0$ és a lokális minimum $< 0$): **3 különböző valós gyök** van.
- Ha $\Delta = 0$ ($4p^3 + 27q^2 = 0$): **többszörös valós gyök** van (vagy egy kétszeres és egy egyszeres gyök, ha $p < 0$; vagy egy háromszoros gyök $p = q = 0$-nál) — éppen ekkor érinti a görbe az $x$-tengelyt!
- Ha $\Delta < 0$ ($4p^3 + 27q^2 > 0$): **1 valós gyök** (és 2 konjugált komplex gyök) van.
:::

## Röpzhra

**Tételek:** Inverz függvény differenciálási szabálya, $\lim_{x \to 0} \frac{\sin x}{x} = ?$, trigonometrikus függvények differenciálási szabályai.

### Definíciók és tételek kidolgozása

#### Tételek

- **Inverz függvény differenciálási szabálya:** Legyen $f$ szigorúan monoton és folytonos az $[a, b]$ intervallumon, $c \in (a, b)$, és létezzen $f'(c) \ne 0$. Ekkor $\varphi = f^{-1}$ differenciálható a $d = f(c)$ pontban, és
  $$\varphi'(d) = \frac{1}{f'(c)} = \frac{1}{f'(\varphi(d))}.$$
  *Bizonyítás.* $\varphi$ folytonos (szigorúan monoton, folytonos függvény inverze), így $v \to d$ esetén $\varphi(v) \to c$, és a szigorú monotonitás miatt $v \ne d \Rightarrow \varphi(v) \ne c$. Az $u = \varphi(v)$ helyettesítéssel, az összetett függvény határértékére vonatkozó tétel szerint
  $$\lim_{v \to d}\frac{\varphi(v) - \varphi(d)}{v - d} = \lim_{v \to d}\frac{\varphi(v) - c}{f(\varphi(v)) - f(c)} = \lim_{u \to c}\frac{1}{\frac{f(u) - f(c)}{u - c}} = \frac{1}{f'(c)}.$$
- **$\displaystyle\lim_{x \to 0}\frac{\sin x}{x} = 1$.**
  *Bizonyítás.* $0 < x < \frac\pi2$-re a geometriai egyenlőtlenség $\sin x < x < \operatorname{tg} x$. Ezt $\sin x > 0$-val osztva $1 < \frac{x}{\sin x} < \frac{1}{\cos x}$, reciprokot véve
  $$\cos x < \frac{\sin x}{x} < 1.$$
  Mivel $\cos$ folytonos és $\cos 0 = 1$, a rendőrelv szerint $\lim_{x \to 0+0}\frac{\sin x}{x} = 1$. A $\frac{\sin x}{x}$ páros függvény, így a bal oldali határérték is $1$.
  Következmény: $\lim_{x \to 0}\frac{\cos x - 1}{x} = \lim_{x \to 0}\left(-\sin\frac x2\right) \cdot \frac{\sin\frac x2}{\frac x2} = 0$.
- **Trigonometrikus függvények differenciálási szabályai:**
  $$(\sin x)' = \cos x, \qquad (\cos x)' = -\sin x \qquad (x \in \mathbb{R}),$$
  $$(\operatorname{tg} x)' = \frac{1}{\cos^2 x} \quad \left(x \ne \frac\pi2 + k\pi\right), \qquad (\operatorname{ctg} x)' = -\frac{1}{\sin^2 x} \quad (x \ne k\pi),$$
  $$(\arcsin x)' = \frac{1}{\sqrt{1 - x^2}}, \qquad (\arccos x)' = -\frac{1}{\sqrt{1 - x^2}} \qquad (|x| < 1),$$
  $$(\operatorname{arctg} x)' = \frac{1}{1 + x^2}, \qquad (\operatorname{arcctg} x)' = -\frac{1}{1 + x^2} \qquad (x \in \mathbb{R}).$$
  *Bizonyítás vázlata.*

  - $\sin$: az addíciós képlettel $\frac{\sin(x + h) - \sin x}{h} = \cos x\frac{\sin h}{h} + \sin x\frac{\cos h - 1}{h} \to \cos x \cdot 1 + \sin x \cdot 0$.
  - $\cos$: $\cos x = \sin\left(\frac\pi2 - x\right)$, láncszabállyal $(\cos x)' = -\cos\left(\frac\pi2 - x\right) = -\sin x$.
  - $\operatorname{tg}$, $\operatorname{ctg}$: hányadosszabállyal, $(\operatorname{tg} x)' = \frac{\cos x\cos x - \sin x(-\sin x)}{\cos^2 x} = \frac{1}{\cos^2 x}$, hasonlóan $\operatorname{ctg}$.
  - $\arcsin$: az inverz függvény szabályával, $c = \arcsin x \in \left(-\frac\pi2, \frac\pi2\right)$, $\cos c > 0$: $(\arcsin x)' = \frac{1}{\cos c} = \frac{1}{\sqrt{1 - \sin^2 c}} = \frac{1}{\sqrt{1 - x^2}}$; $\arccos x = \frac\pi2 - \arcsin x$.
  - $\operatorname{arctg}$: $(\operatorname{arctg} x)' = \cos^2 c = \frac{1}{1 + \operatorname{tg}^2 c} = \frac{1}{1 + x^2}$, ahol $c = \operatorname{arctg} x$; $\operatorname{arcctg} x = \frac\pi2 - \operatorname{arctg} x$.
