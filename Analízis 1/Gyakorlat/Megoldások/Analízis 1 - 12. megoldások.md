# Analízis 1 – 12. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

Alapfogalmak és tételek a feladatsorhoz:

- **Periodikus függvények:** folytonos periodikus függvény korlátossága (Weierstrass-tétel segítségével).
- **Trigonometrikus és arkusz függvények:** addíciós képletek ($\operatorname{tg}(x+y)$), leszűkítések és értékkészletek ($\sin(\arcsin x)$ vs. $\arcsin(\sin x)$, azonosságok igazolása tartomány-ellenőrzéssel), Csebisev-polinomok ($T_n(\cos x) = \cos nx$).
- **Exponenciális, logaritmus és hiperbolikus függvények:** hatványozás és logaritmus azonosságai, $\operatorname{sh}, \operatorname{ch}$ addíciós képletei és inverzeik ($\operatorname{arsh}, \operatorname{arch}$) logaritmikus alakja.

## 118. feladat

Legyen $f \in C(\mathbb{R})$ periodikus. Mutassuk meg, hogy $f$ korlátos.

**Megoldás.**

Mivel $f$ periodikus, létezik olyan $p \neq 0$ periódus, hogy $f(x + p) = f(x)$ minden $x \in \mathbb{R}$-re. Ha $p < 0$ volna, akkor $-p > 0$ is periódus ($f(x - p) = f((x - p) + p) = f(x)$), így feltehető, hogy $p > 0$. Teljes indukcióval (előre és hátrafelé is) következik, hogy minden $k \in \mathbb{Z}$ egészre és minden $x \in \mathbb{R}$-re
$$f(x + kp) = f(x).$$

1. **Korlátosság egy periódusintervallumon:**
   Tekintsük a $[0, p]$ korlátos és zárt intervallumot. Mivel $f \in C(\mathbb{R})$, különösen $f \in C[0, p]$, így a **Weierstrass-tétel** szerint $f$ korlátos a $[0, p]$-n: létezik olyan $M > 0$ korlát, hogy
   $$|f(t)| \le M \qquad \forall t \in [0, p].$$
   *(Sőt $f$ fel is veszi a $[0, p]$-n vett $\min$ és $\max$ értékeit.)*

2. **Kiterjesztés az egész $\mathbb{R}$-re:**
   Legyen $x \in \mathbb{R}$ tetszőleges. Osszuk el $x$-et $p$-vel „maradékosan”: legyen $k = \left[\dfrac{x}{p}\right] \in \mathbb{Z}$, és $t = x - kp$. Az egészrész definíciója szerint
   $$k \le \frac{x}{p} < k + 1 \implies kp \le x < kp + p \implies 0 \le x - kp < p,$$
   azaz $t \in [0, p) \subset [0, p]$. A periodicitás miatt tehát
   $$|f(x)| = |f(t + kp)| = |f(t)| \le M.$$
   Mivel $x \in \mathbb{R}$ tetszőleges volt, $f$ korlátos az egész $\mathbb{R}$-en (sőt abszolút minimuma és maximuma is van $\mathbb{R}$-en). $\blacksquare$

::: elmelet
**Elméleti háttér — periodikus függvény értékkészlete és a folytonosság szerepe.**

*Az értékkészlet redukciója.* Egy $p > 0$ szerint periodikus $f : \mathbb{R} \to \mathbb{R}$ függvény bármely $p$ hosszúságú $[a, a + p]$ intervallumon felveszi az összes lehetséges értékét: $R(f) = f([a, a+p])$. Folytonosság esetén a Weierstrass-tétel és a Bolzano-tétel együtt azt adja, hogy $R(f) = [m, M]$ korlátos zárt intervallum.

*Folytonosság nélkül az állítás hamis!* Például az $f(x) = \begin{cases} \frac{1}{\{x\}}, & x \notin \mathbb{Z}, \\ 0, & x \in \mathbb{Z} \end{cases}$ függvény $1$ szerint periodikus az egész $\mathbb{R}$-en, mégsem korlátos (hiszen $x = \frac{1}{n} \to 0^+$ mentén $f(\frac{1}{n}) = n \to +\infty$). A $\operatorname{tg} x$ is $\pi$-periodikus és nem korlátos, ott azonban már az értelmezési tartományból is hiányoznak a $\frac{\pi}{2} + k\pi$ pontok.
:::

## 119. feladat

A $\sin$ és $\cos$ addíciós képleteiből vezessük le, hogy $\operatorname{tg}(x + y) = \dfrac{\operatorname{tg} x + \operatorname{tg} y}{1 - \operatorname{tg} x \cdot \operatorname{tg} y}$.

**Megoldás.**

Először tisztázzuk az értelmezési tartományt! Ahhoz, hogy a képlet mindkét oldala értelmes legyen, szükséges, hogy $\operatorname{tg} x$, $\operatorname{tg} y$ és $\operatorname{tg}(x + y)$ is létezzen, azaz
$$\cos x \neq 0, \qquad \cos y \neq 0, \qquad \cos(x + y) \neq 0.$$
*(Ellenőrizzük a jobb oldal nevezőjét is! Mivel $\cos(x + y) = \cos x \cos y - \sin x \sin y$, ezért $\cos x \cos y \neq 0$ mellett:*
$$1 - \operatorname{tg} x \operatorname{tg} y = 1 - \frac{\sin x \sin y}{\cos x \cos y} = \frac{\cos x \cos y - \sin x \sin y}{\cos x \cos y} = \frac{\cos(x + y)}{\cos x \cos y} \neq 0 \iff \cos(x + y) \neq 0.$$
*Tehát $\cos x, \cos y \neq 0$ mellett a bal oldal létezése ekvivalens azzal, hogy a jobb oldal nevezője ne legyen nulla!)*

Most írjuk fel $\operatorname{tg}(x + y)$-t a definíció és a $\sin$, $\cos$ addíciós képletei segítségével:
$$\operatorname{tg}(x + y) = \frac{\sin(x + y)}{\cos(x + y)} = \frac{\sin x \cos y + \cos x \sin y}{\cos x \cos y - \sin x \sin y}.$$
Mivel $\cos x \neq 0$ és $\cos y \neq 0$, a $\cos x \cos y \neq 0$ szorzattal eloszthatjuk mind a számlálót, mind a nevezőt:
$$\operatorname{tg}(x + y) = \frac{\dfrac{\sin x \cos y + \cos x \sin y}{\cos x \cos y}}{\dfrac{\cos x \cos y - \sin x \sin y}{\cos x \cos y}} = \frac{\dfrac{\sin x}{\cos x} + \dfrac{\sin y}{\cos y}}{1 - \dfrac{\sin x}{\cos x} \cdot \dfrac{\sin y}{\cos y}} = \frac{\operatorname{tg} x + \operatorname{tg} y}{1 - \operatorname{tg} x \cdot \operatorname{tg} y}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — tangens-képletek és származékaik.**

*A különbség és a kétszeres szög képlete.* Helyettesítve $y$ helyére $(-y)$-t és felhasználva, hogy $\operatorname{tg}(-y) = -\operatorname{tg} y$ (páratlan függvény):
$$\operatorname{tg}(x - y) = \frac{\operatorname{tg} x - \operatorname{tg} y}{1 + \operatorname{tg} x \operatorname{tg} y}, \qquad \operatorname{tg}(2x) = \frac{2\operatorname{tg} x}{1 - \operatorname{tg}^2 x}$$
(az utóbbi feltétele $\cos x \neq 0$ és $\cos 2x \neq 0$, azaz $\operatorname{tg} x \neq \pm 1$).

*Az $\operatorname{arctg}$ addíciós képlete.* Ha $\alpha = \operatorname{arctg} a$, $\beta = \operatorname{arctg} b$, és $|\alpha + \beta| < \frac{\pi}{2}$ (ami pontosan $ab < 1$ esetén teljesül), akkor $\operatorname{tg}(\alpha + \beta) = \frac{a + b}{1 - ab}$-ből:
$$\operatorname{arctg} a + \operatorname{arctg} b = \operatorname{arctg}\frac{a + b}{1 - ab} \qquad (ab < 1).$$
*(Ha $ab > 1$, $\pm\pi$ korrekció jelenik meg előjeltől függően — az értékkészlet vizsgálata itt is döntő!)*
:::

## 120. feladat

Ábrázoljuk a $\sin(\arcsin x)$ és az $\arcsin(\sin x)$ függvényeket!

**Megoldás.**

Emlékeztető az $\arcsin$ definíciójára: a $\sin$ függvényt leszűkítjük a $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ intervallumra, ahol szigorúan monoton növő és folytonos bijekció $\left[-\frac{\pi}{2}, \frac{\pi}{2}\right] \to [-1, 1]$. Ennek az inverze az
$$\arcsin : [-1, 1] \to \left[-\frac{\pi}{2}, \frac{\pi}{2}\right].$$

**1. $f(x) = \sin(\arcsin x)$:**
- *Értelmezési tartomány:* a belső $\arcsin x$ függvény kizárólag a $[-1, 1]$ intervallumon értelmezett, így $D(f) = [-1, 1]$.
- *Képlet:* az inverz függvény definíciója ($g(g^{-1}(x)) = x$) alapján minden $x \in [-1, 1]$-re
  $$\sin(\arcsin x) = x.$$
- *Grafikon:* az $y = x$ egyenes kizárólag a $[-1, 1]$ fölötti **szakasza**, a $(-1, -1)$ és $(1, 1)$ végpontokkal! *(Vigyázat: a $[-1, 1]$-en kívül a függvény nem létezik, ne húzzuk tovább az egyenest!)*

**2. $g(x) = \arcsin(\sin x)$:**
- *Értelmezési tartomány:* mivel $\sin x \in [-1, 1]$ minden valós $x$-re, így $D(g) = \mathbb{R}$.
- *Értékkészlet és szimmetriák:* az $\arcsin$ értékkészlete miatt $g(x) \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ minden $x \in \mathbb{R}$-re. Továbbá $g$ **$2\pi$ szerint periodikus** (mivel $\sin(x + 2\pi) = \sin x$) és **páratlan** (mivel mind a $\sin$, mind az $\arcsin$ páratlan: $\arcsin(\sin(-x)) = \arcsin(-\sin x) = -\arcsin(\sin x)$).
- *Szakaszonkénti képlet:* elég az alapintervallumok felírása!
  - Ha $x \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$: itt a $\sin$ bijektív leszűkítésén belül vagyunk, így $g^{-1}(g(x)) = x$, azaz
    $$\arcsin(\sin x) = x.$$
  - Ha $x \in \left[\frac{\pi}{2}, \frac{3\pi}{2}\right]$: itt vigyázni kell, mert $x \notin [-\frac{\pi}{2}, \frac{\pi}{2}]$! Azonban $\sin x = \sin(\pi - x)$, és $x \in [\frac{\pi}{2}, \frac{3\pi}{2}] \iff \pi - x \in [-\frac{\pi}{2}, \frac{\pi}{2}]$. Tehát a külső $\arcsin$ pontosan a $\pi - x$ szöget adja vissza:
    $$\arcsin(\sin x) = \arcsin\bigl(\sin(\pi - x)\bigr) = \pi - x.$$
  - Általánosan, ha $x \in \left[k\pi - \frac{\pi}{2},\ k\pi + \frac{\pi}{2}\right]$ ($k \in \mathbb{Z}$), akkor $x - k\pi \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ és $\sin x = (-1)^k \sin(x - k\pi) = \sin\bigl((-1)^k(x - k\pi)\bigr)$, így
    $$\arcsin(\sin x) = (-1)^k (x - k\pi).$$
- *Grafikon:* folytonos, szakaszonként $\pm 1$ meredekségű lineáris szakaszokból álló „**háromszöghullám**” (fűrészfog-görbe) a $y = -\frac{\pi}{2}$ és $y = \frac{\pi}{2}$ sávban, amelynek csúcsai a $\left(\frac{\pi}{2} + 2k\pi,\ \frac{\pi}{2}\right)$ és $\left(-\frac{\pi}{2} + 2k\pi,\ -\frac{\pi}{2}\right)$ pontok.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.62,
  axis/.style={draw=black!60, -{Stealth[scale=0.8]}},
  graph/.style={draw=black, very thick}
]
  \begin{scope}
    \draw[axis] (-2.2, 0) -- (2.4, 0) node[right] {\footnotesize $x$};
    \draw[axis] (0, -2.2) -- (0, 2.4) node[above] {\footnotesize $y$};
    \draw[graph] (-1.5, -1.5) -- (1.5, 1.5);
    \fill (-1.5, -1.5) circle (2pt); \fill (1.5, 1.5) circle (2pt);
    \draw (1.5, 0.08) -- (1.5, -0.08) node[below] {\scriptsize $1$};
    \draw (-1.5, 0.08) -- (-1.5, -0.08) node[below] {\scriptsize $-1$};
    \draw (0.08, 1.5) -- (-0.08, 1.5) node[left] {\scriptsize $1$};
    \node at (0, -2.9) {\footnotesize $y = \sin(\arcsin x)$, $x \in [-1, 1]$};
  \end{scope}
  \begin{scope}[xshift=12cm]
    \draw[axis] (-8.2, 0) -- (8.6, 0) node[right] {\footnotesize $x$};
    \draw[axis] (0, -2.2) -- (0, 2.4) node[above] {\footnotesize $y$};
    \draw[graph] (-7.854, -1.5708) -- (-4.712, 1.5708) -- (-1.5708, -1.5708) -- (1.5708, 1.5708) -- (4.712, -1.5708) -- (7.854, 1.5708);
    \draw[draw=black!30, dashed] (-8, 1.5708) -- (8, 1.5708);
    \draw[draw=black!30, dashed] (-8, -1.5708) -- (8, -1.5708);
    \node[left] at (-8, 1.5708) {\scriptsize $\frac\pi2$};
    \node[left] at (-8, -1.5708) {\scriptsize $-\frac\pi2$};
    \foreach \x/\l in {1.5708/{\frac\pi2}, 3.1416/{\pi}, 4.712/{\frac{3\pi}2}, -3.1416/{-\pi}} {
      \draw (\x, 0.08) -- (\x, -0.08) node[below] {\scriptsize $\l$};
    }
    \node at (0, -2.9) {\footnotesize $y = \arcsin(\sin x)$};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — leszűkített inverzek és a másik három pár.**

A nem injektív trigonometrikus függvényeket úgy invertáljuk, hogy előbb egy szigorúan monoton, teljes értékkészletet átfogó intervallumra szűkítjük le őket. Ennek a következményei az összetett függvényekre:
- **$\cos$ és $\arccos$:** $\cos(\arccos x) = x$ csak $x \in [-1, 1]$-re; míg $\arccos(\cos x)$ az egész $\mathbb{R}$-en értelmezett, $2\pi$-periodikus és páros: $[0, \pi]$-n $x$, $[-\pi, 0]$-n $-x$ (vagyis $[-\pi, \pi]$-n $|x|$, szintén háromszöghullám a $[0, \pi]$ sávban).
- **$\operatorname{tg}$ és $\operatorname{arctg}$:** $\operatorname{tg}(\operatorname{arctg} x) = x$ minden $x \in \mathbb{R}$-re; míg $\operatorname{arctg}(\operatorname{tg} x)$ csak $x \neq \frac{\pi}{2} + k\pi$-ra értelmezett, $\pi$-periodikus „fűrészfog”, és $\left(k\pi - \frac{\pi}{2}, k\pi + \frac{\pi}{2}\right)$-n $x - k\pi$.
:::

## 121. feladat

Bizonyítsuk be, hogy az $x \cdot \sin x = 100$ egyenletnek végtelen sok gyöke van.

**Megoldás.**

Tekintsük az
$$g(x) = x \sin x - 100, \qquad x \in \mathbb{R}$$
függvényt. Mivel $x$ és $\sin x$ mindenütt folytonos $\mathbb{R}$-en, $g \in C(\mathbb{R})$.

Keressünk végtelen sok, páronként diszjunkt zárt $[a_k, b_k]$ intervallumot úgy, hogy $g$ a végpontokban ellentétes előjelű értékeket vegyen fel! Mivel $\sin x$ a $2k\pi$ pontokban $0$, a $2k\pi + \frac{\pi}{2}$ pontokban pedig $+1$, válasszuk minden $k \in \mathbb{N}$-re a következő intervallumot:
$$I_k = \left[a_k,\ b_k\right] = \left[2k\pi,\ 2k\pi + \frac{\pi}{2}\right].$$
Számoljuk ki $g$ értékét a végpontokban:
- A bal végpontban ($\sin(2k\pi) = 0$):
  $$g(a_k) = 2k\pi \cdot \sin(2k\pi) - 100 = 0 - 100 = -100 < 0.$$
- A jobb végpontban ($\sin(2k\pi + \frac{\pi}{2}) = 1$):
  $$g(b_k) = \left(2k\pi + \frac{\pi}{2}\right) \cdot 1 - 100 = 2k\pi + \frac{\pi}{2} - 100.$$
  Mikor pozitív ez? Mivel $\pi > 3{,}14$, $k = 15$ esetén $30\pi + \frac{\pi}{2} = 30{,}5 \pi \approx 95{,}82 < 100$, de minden **$k \ge 16$** egészre már
  $$2k\pi + \frac{\pi}{2} \ge 32\pi + \frac{\pi}{2} > 32 \cdot 3{,}14 = 100{,}48 > 100,$$
  vagyis $g(b_k) > 0$.

Mivel $g \in C[a_k, b_k]$ és minden $k \ge 16$-ra $g(a_k) < 0 < g(b_k)$, a **Bolzano-tétel** szerint minden $k \ge 16$ egészhez létezik olyan $x_k \in (a_k, b_k)$ gyök, hogy $g(x_k) = 0$, azaz $x_k \sin x_k = 100$.

Mivel a $b_k = 2k\pi + \frac{\pi}{2} < 2(k + 1)\pi = a_{k+1}$ egyenlőtlenség miatt az $(a_k, b_k)$ ($k \ge 16$) nyílt intervallumok **páronként diszjunktak**, a bennük talált $x_{16} < x_{17} < x_{18} < \dots$ gyökök mind páronként különbözők. Tehát az egyenletnek végtelen sok gyöke van. $\blacksquare$

*(Megjegyzés: ugyanígy a $(2k\pi + \frac{\pi}{2}, (2k+1)\pi)$ intervallumokban is van egy-egy gyök $k \ge 16$-tól, sőt mivel $x \sin x$ páros függvény, minden $x_k$ pozitív gyökhöz $-x_k$ is megoldás!)*

::: elmelet
**Elméleti háttér — oszcilláló egyenletek végtelen sok gyökének igazolása.**

*A módszer általános sémája.* Ha $h(x) = c$ típusú egyenletnél $h$ folytonos, és az oszcilláló tényező (itt $\sin x$) nevezetes helyei mentén két végtelen sorozatot találunk úgy, hogy egyik mentén $h \to 0$ (vagy $< c$), a másik mentén pedig $h \to +\infty$ (vagy $> c$), akkor minden elég nagy periódusban teljesül a Bolzano-tétel feltétele, és az intervallumok automatikus szeparációja garantálja a gyökök különbözőségét.

*Ellenpélda-veszély (korlátos amplitúdó).* Ha az $x$ helyett valami korlátos áll, pl. $\sin x = 2$, természetesen nincs gyök; ha pedig $\frac{\sin x}{x} = 0{,}01$, akkor csak véges sok gyök van (mivel $\frac{\sin x}{x} \to 0$). Itt az $x$ szorzó felnagyítja a hullámok amplitúdóját $+\infty$-ig, ezért metszi át az $y = 100$ vízszintes egyenest végtelen sokszor.
:::

## 122. feladat

Bizonyítsuk be, hogy

a) $\arcsin x = \arccos \sqrt{1 - x^2}$, $x \in [0, 1]$,

b) $\operatorname{arctg} x = \arcsin \dfrac{x}{\sqrt{1 + x^2}}$, $x \in \mathbb{R}$.

**Megoldás.**

Mindkét feladatban ugyanazt a kétlépéses szög-módszert alkalmazzuk:
1. Nevezzük el a bal oldalt $\alpha$-nak (ez rögzíti $\alpha$ szögtartományát az arkusz függvény értékkészletében).
2. Számítsuk ki $\alpha$-nak a jobb oldali külső függvényhez tartozó szögfüggvényét, és **ellenőrizzük, hogy $\alpha$ benne van-e annak a leszűkített értékkészletében**!

**a) $\arcsin x = \arccos \sqrt{1 - x^2}$ ($x \in [0, 1]$):**
Legyen $\alpha = \arcsin x$.
- *Szögtartomány:* az $\arcsin$ definíciója szerint $\sin\alpha = x$ és $\alpha \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$. Mivel a feltétel szerint $x \in [0, 1]$, azaz $\sin\alpha \ge 0$, ezért pontosabban
  $$\alpha \in \left[0,\ \frac{\pi}{2}\right].$$
- *Koszinusz kiszámítása:* mivel $\alpha \in [0, \frac{\pi}{2}]$, ezen a tartományon $\cos\alpha \ge 0$, így a Pitagorasz-azonosságból ($\sin^2\alpha + \cos^2\alpha = 1$) a nemnegatív gyököt kell venni:
  $$\cos\alpha = +\sqrt{1 - \sin^2\alpha} = \sqrt{1 - x^2}.$$
- *Az $\arccos$ alkalmazása:* mivel $\alpha \in \left[0, \frac{\pi}{2}\right] \subseteq [0, \pi]$, és $\arccos$ a $\cos|_{[0, \pi]}$ inverze ($\arccos(\cos t) = t$ minden $t \in [0, \pi]$-re), alkalmazhatjuk az $\arccos$ függvényt a $\cos\alpha = \sqrt{1 - x^2}$ egyenlőségre:
  $$\arccos\sqrt{1 - x^2} = \arccos(\cos\alpha) = \alpha = \arcsin x. \qquad \blacksquare$$

*(Vigyázat! Az $x \in [0, 1]$ feltétel elengedhetetlen: ha $x \in [-1, 0)$, akkor $\alpha = \arcsin x \in [-\frac{\pi}{2}, 0)$, amely már **nincs** $[0, \pi]$-ben! Ott $\cos\alpha = \sqrt{1 - x^2}$ még igaz, de $\arccos(\cos\alpha) = -\alpha = -\arcsin x$, tehát $\arcsin x = -\arccos\sqrt{1 - x^2}$.)*

**b) $\operatorname{arctg} x = \arcsin \dfrac{x}{\sqrt{1 + x^2}}$ ($x \in \mathbb{R}$):**
Legyen $x \in \mathbb{R}$ tetszőleges, és jelölje $\alpha = \operatorname{arctg} x$.
- *Szögtartomány:* az $\operatorname{arctg}$ értékkészlete szerint $\alpha \in \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ és $\operatorname{tg}\alpha = x$.
- *Szinusz kiszámítása:* mivel $\alpha \in \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$, ezen a nyílt intervallumon $\cos\alpha > 0$. Az $1 + \operatorname{tg}^2\alpha = 1 + \frac{\sin^2\alpha}{\cos^2\alpha} = \frac{1}{\cos^2\alpha}$ azonosságból ($\cos\alpha > 0$ miatt):
  $$\cos\alpha = \frac{1}{\sqrt{1 + \operatorname{tg}^2\alpha}} = \frac{1}{\sqrt{1 + x^2}}.$$
  Ebből $\sin\alpha = \operatorname{tg}\alpha \cdot \cos\alpha$ felhasználásával:
  $$\sin\alpha = x \cdot \frac{1}{\sqrt{1 + x^2}} = \frac{x}{\sqrt{1 + x^2}}.$$
- *Az $\arcsin$ alkalmazása:* mivel $\alpha \in \left(-\frac{\pi}{2}, \frac{\pi}{2}\right) \subset \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, és az $\arcsin$ a $\sin|_{[-\pi/2, \pi/2]}$ inverze, következik:
  $$\arcsin\frac{x}{\sqrt{1 + x^2}} = \arcsin(\sin\alpha) = \alpha = \operatorname{arctg} x. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — derékszögű háromszög-szemlélet és az arkusz-azonosságok buktatója.**

*Geometriai kép ($x > 0$-ra).* Egy olyan derékszögű háromszögben, amelynek átfogója $1$ és az $\alpha$ szöggel szemközti befogója $x$, a másik befogó $\sqrt{1 - x^2}$ — ebből azonnal leolvasható $\sin\alpha = x$ és $\cos\alpha = \sqrt{1 - x^2}$ (a) rész). Hasonlóan az $x$ és $1$ befogójú háromszög átfogója $\sqrt{1 + x^2}$, így $\operatorname{tg}\alpha = x \implies \sin\alpha = \frac{x}{\sqrt{1+x^2}}$ (b) rész).

*Miért kötelező az értékkészlet ellenőrzése?* Az $f^{-1}(f(\alpha)) = \alpha$ egyenlőség **kizárólag** akkor igaz, ha $\alpha$ abban a tartományban van, amelyre a szögfüggvényt leszűkítettük:
- $\arcsin : [-1, 1] \to [-\frac{\pi}{2}, \frac{\pi}{2}]$,
- $\arccos : [-1, 1] \to [0, \pi]$,
- $\operatorname{arctg} : \mathbb{R} \to (-\frac{\pi}{2}, \frac{\pi}{2})$,
- $\operatorname{arcctg} : \mathbb{R} \to (0, \pi)$.
*(Egy másik klasszikus próbakő: $\operatorname{arctg} x + \operatorname{arctg}\frac{1}{x} = \begin{cases} \frac{\pi}{2}, & x > 0, \\ -\frac{\pi}{2}, & x < 0, \end{cases}$ ahol $x < 0$ esetén a $-\frac{\pi}{2}$ adódik a két szög összegeként!)*
:::

## 123. feladat

Bizonyítsuk be, hogy $\log_a(x/y) = (\log_a x) - \log_a y$.

**Megoldás.**

Először rögzítsük az értelmezési feltételeket: az alapra $a > 0$ és $a \neq 1$, az argumentumokra pedig $x > 0$ és $y > 0$ (ekkor $x/y > 0$ is teljesül).

A $\log_a : (0, +\infty) \to \mathbb{R}$ függvény az $t \mapsto a^t$ ($\mathbb{R} \to (0, +\infty)$) szigorúan monoton, folytonos bijekció inverze. Definíciója szerint minden $z > 0$-ra és $t \in \mathbb{R}$-re:
$$\log_a z = t \iff a^t = z.$$

Jelölje $u = \log_a x$ és $v = \log_a y$. A logaritmus definíciója szerint:
$$a^u = x \qquad \text{és} \qquad a^v = y.$$
Használjuk a valós kitevőjű hatványozás alaptulajdonságait ($a^{s + t} = a^s \cdot a^t$ és $a^{-v} = \frac{1}{a^v}$):
$$a^{u - v} = a^{u + (-v)} = a^u \cdot a^{-v} = \frac{a^u}{a^v} = \frac{x}{y}.$$
Mivel az $t \mapsto a^t$ függvény szigorúan monoton ($a > 1$-re növő, $0 < a < 1$-re csökkenő), ezért **injektív** (kölcsönösen egyértelmű), tehát az $a^{u - v} = \frac{x}{y}$ egyenlőségből a logaritmus definíciója alapján egyértelműen következik:
$$\log_a\!\left(\frac{x}{y}\right) = u - v = \log_a x - \log_a y. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — az exponenciális és a logaritmusfüggvény kettőssége.**

*Minden logaritmus-azonosság a hatványozás azonosságainak tükörképe:*
- $a^{u+v} = a^u a^v \iff \log_a(xy) = \log_a x + \log_a y$,
- $a^{u-v} = a^u / a^v \iff \log_a(x/y) = \log_a x - \log_a y$,
- $(a^u)^b = a^{bu} \iff \log_a(x^b) = b \log_a x$ ($b \in \mathbb{R}$, $x > 0$),
- alapcsere: $x = a^{\log_a x} \implies \log_c x = \log_c\bigl(a^{\log_a x}\bigr) = (\log_a x)(\log_c a) \implies \log_a x = \frac{\log_c x}{\log_c a}$.

Az alapvető bizonyítási sablon mindig ugyanaz: az ismeretlen logaritmusokat elnevezzük ($u, v$), áttérünk a hatványalakra ($a^u = x, a^v = y$), elvégezzük a műveletet a hatványozás szabályaival, majd az $a^t$ szigorú monotonitására (injektivitására) hivatkozva visszatérünk a logaritmushoz.
:::

## 124*. feladat

Bizonyítsuk be, hogy ha $n$ pozitív egész, akkor $\cos nx$ felírható mint $\cos x$ $n$-edfokú polinomja, azaz létezik egy $T_n$ $n$-edfokú polinom úgy, hogy $\cos nx = T_n(\cos x)$ minden $x$-re.

**Megoldás.**

*(Megjegyzés: egy polinom pontosan akkor $n$-edfokú, ha főegyütthatója $\neq 0$, tehát ezt is ellenőriznünk kell, hogy ne csökkenhessen le a fokszám!)*

**1. Rekurziós összefüggés a $\cos nx$-re:**
Írjuk fel a koszinusz addíciós képletét $(n + 1)x = nx + x$-re és $(n - 1)x = nx - x$-re ($n \ge 1$):
$$\cos\bigl((n + 1)x\bigr) = \cos(nx)\cos x - \sin(nx)\sin x,$$
$$\cos\bigl((n - 1)x\bigr) = \cos(nx)\cos x + \sin(nx)\sin x.$$
A két egyenlőséget összeadva a $\sin(nx)\sin x$ tagok kiesnek:
$$\cos\bigl((n + 1)x\bigr) + \cos\bigl((n - 1)x\bigr) = 2\cos x \cdot \cos(nx),$$
amiből kifejezve $\cos((n + 1)x)$-et:
$$\cos\bigl((n + 1)x\bigr) = 2\cos x \cdot \cos(nx) - \cos\bigl((n - 1)x\bigr).$$

**2. A $T_n$ polinomok definíciója és teljes indukció:**
Tekintsük a következőképpen rekurzívan definiált polinomsorozatot (bevéve a $n = 0$ esetet segédeszközként):
$$T_0(t) = 1, \qquad T_1(t) = t,$$
és minden $n \ge 1$-re:
$$T_{n+1}(t) = 2t \cdot T_n(t) - T_{n-1}(t).$$

Igazoljuk erős (kétlépéses) teljes indukcióval minden $n \ge 0$ egészre a következő két állítást egyszerre:
- *(i)* $\cos(nx) = T_n(\cos x)$ minden $x \in \mathbb{R}$-re;
- *(ii)* $T_n$ valóban $n$-edfokú polinom (speciálisan $n = 0$-ra $0$-adfokú, $1$ főegyütthatóval; $n \ge 1$-re pedig $n$-edfokú, és főegyütthatója $2^{n-1} \neq 0$).

*Indukciós alap ($n = 0$ és $n = 1$):*
- $n = 0$-ra: $\cos(0 \cdot x) = \cos 0 = 1 = T_0(\cos x)$, és $T_0(t) = 1$ fokszáma $0$, főegyütthatója $1$.
- $n = 1$-re: $\cos(1 \cdot x) = \cos x = T_1(\cos x)$, és $T_1(t) = t$ fokszáma $1$, főegyütthatója $1 = 2^{1-1}$.

*Indukciós lépés:* Tegyük fel, hogy egy rögzített $n \ge 1$ esetén az állítás igaz $n - 1$-re és $n$-re is. Bizonyítsuk be $n + 1$-re!
- *(i) Az azonosság:* a rekurzió és az indukciós feltevés alapján minden $x \in \mathbb{R}$-re:
  $$\cos\bigl((n + 1)x\bigr) = 2\cos x \cdot \cos(nx) - \cos\bigl((n - 1)x\bigr) = 2\cos x \cdot T_n(\cos x) - T_{n-1}(\cos x) = T_{n+1}(\cos x).$$
- *(ii) A fokszám és főegyüttható:* az indukciós feltevés szerint $T_n(t) = 2^{n-1} t^n + \text{(kisebb fokú tagok)}$, és $T_{n-1}(t)$ foka $n - 1$ (tehát szigorúan kisebb $n + 1$-nél). Így a
  $$T_{n+1}(t) = 2t \cdot T_n(t) - T_{n-1}(t) = 2t\bigl(2^{n-1}t^n + \dots\bigr) - T_{n-1}(t) = 2^n t^{n+1} + (\text{legfeljebb } n\text{-edfokú tagok})$$
  polinom foka pontosan $n + 1$, főegyütthatója pedig $2^n = 2^{(n+1)-1} \neq 0$ (mivel $T_{n-1}$ foka $< n + 1$, nem tudja kiütni a $t^{n+1}$-es főtagot!).

Ezzel az állítást minden $n \ge 0$-ra, tehát minden $n \in \mathbb{N}$ pozitív egészre is bebizonyítottuk. $\blacksquare$

*Az első néhány Csebisev-polinom ellenőrzése:*
$$T_2(t) = 2t \cdot t - 1 = 2t^2 - 1 \qquad (\cos 2x = 2\cos^2 x - 1),$$
$$T_3(t) = 2t(2t^2 - 1) - t = 4t^3 - 3t \qquad (\cos 3x = 4\cos^3 x - 3\cos x),$$
$$T_4(t) = 2t(4t^3 - 3t) - (2t^2 - 1) = 8t^4 - 8t^2 + 1.$$

::: elmelet
**Elméleti háttér — Csebisev-polinomok ($T_n$) és egyediségük.**

*Egyediség.* Vajon létezhet-e két különböző $T_n$ és $\tilde{T}_n$ polinom, amelyre $T_n(\cos x) = \tilde{T}_n(\cos x)$ minden $x$-re? Nem! Ugyanis $t = \cos x$ felveszi a teljes $[-1, 1]$ intervallum végtelen sok értékét, két polinom pedig, amelyek végtelen sok pontban megegyeznek, azonos polinomok.

*Miért fontosak a Csebisev-polinomok?*
1. A numerikus analízisben a $2^{-(n-1)} T_n(t)$ főegyütthatóval normált $n$-edfokú polinomnak a legkisebb a maximális abszolút értéke a $[-1, 1]$ intervallumon az összes $1$ főegyütthatós $n$-edfokú polinom közül ($\max_{[-1,1]} |2^{1-n}T_n| = 2^{1-n}$), ezért optimális approximációs és interpolációs alappontokat adnak (**Csebisev-csomópontok**).
2. Hasonlóan a $\sin\bigl((n + 1)x\bigr) / \sin x = U_n(\cos x)$ hányados adja a másodfajú Csebisev-polinomokat ($U_0(t) = 1$, $U_1(t) = 2t$, $U_{n+1} = 2t U_n - U_{n-1}$).
:::

## 125. feladat

Vezessük le az $\operatorname{sh}(x \pm y) = \operatorname{sh} x \operatorname{ch} y \pm \operatorname{ch} x \operatorname{sh} y$ és az $\operatorname{ch}(x \pm y) = \operatorname{ch} x \operatorname{ch} y \pm \operatorname{sh} x \operatorname{sh} y$ addíciós képleteket.

**Megoldás.**

A hiperbolikus függvények definíciója minden $t \in \mathbb{R}$-re:
$$\operatorname{sh} t = \frac{e^t - e^{-t}}{2}, \qquad \operatorname{ch} t = \frac{e^t + e^{-t}}{2}.$$
Ebből azonnal következik a paritásuk: $\operatorname{sh}(-t) = -\operatorname{sh} t$ (páratlan) és $\operatorname{ch}(-t) = \operatorname{ch} t$ (páros).

**1. A $+$ előjelű képletek levezetése:**
Számoljuk ki mindkét jobb oldalt a definícióból, felhasználva az exponenciális függvény $e^{a+b} = e^a e^b$ azonosságát!

- **$\operatorname{sh}(x + y)$-ra:**
  $$\begin{aligned}
  \operatorname{sh} x \operatorname{ch} y + \operatorname{ch} x \operatorname{sh} y &= \frac{e^x - e^{-x}}{2} \cdot \frac{e^y + e^{-y}}{2} + \frac{e^x + e^{-x}}{2} \cdot \frac{e^y - e^{-y}}{2} \\
  &= \frac{\bigl(e^{x+y} + e^{x-y} - e^{-x+y} - e^{-x-y}\bigr) + \bigl(e^{x+y} - e^{x-y} + e^{-x+y} - e^{-x-y}\bigr)}{4} \\
  &= \frac{2e^{x+y} - 2e^{-(x+y)}}{4} = \frac{e^{x+y} - e^{-(x+y)}}{2} = \operatorname{sh}(x + y).
  \end{aligned}$$
  *(A vegyes $e^{x-y}$ és $e^{-x+y}$ tagok pontosan kiejtik egymást!)*

- **$\operatorname{ch}(x + y)$-ra:**
  $$\begin{aligned}
  \operatorname{ch} x \operatorname{ch} y + \operatorname{sh} x \operatorname{sh} y &= \frac{e^x + e^{-x}}{2} \cdot \frac{e^y + e^{-y}}{2} + \frac{e^x - e^{-x}}{2} \cdot \frac{e^y - e^{-y}}{2} \\
  &= \frac{\bigl(e^{x+y} + e^{x-y} + e^{-x+y} + e^{-x-y}\bigr) + \bigl(e^{x+y} - e^{x-y} - e^{-x+y} + e^{-x-y}\bigr)}{4} \\
  &= \frac{2e^{x+y} + 2e^{-(x+y)}}{4} = \frac{e^{x+y} + e^{-(x+y)}}{2} = \operatorname{ch}(x + y).
  \end{aligned}$$

**2. A $-$ előjelű képletek levezetése:**
Írjunk a fenti $+$ előjelű képletekbe $y$ helyére $(-y)$-t (ez minden $x, y \in \mathbb{R}$-re érvényes), és használjuk a paritási tulajdonságokat ($\operatorname{ch}(-y) = \operatorname{ch} y$ és $\operatorname{sh}(-y) = -\operatorname{sh} y$):
$$\operatorname{sh}(x - y) = \operatorname{sh}\bigl(x + (-y)\bigr) = \operatorname{sh} x \operatorname{ch}(-y) + \operatorname{ch} x \operatorname{sh}(-y) = \operatorname{sh} x \operatorname{ch} y - \operatorname{ch} x \operatorname{sh} y,$$
$$\operatorname{ch}(x - y) = \operatorname{ch}\bigl(x + (-y)\bigr) = \operatorname{ch} x \operatorname{ch}(-y) + \operatorname{sh} x \operatorname{sh}(-y) = \operatorname{ch} x \operatorname{ch} y - \operatorname{sh} x \operatorname{sh} y. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — a hiperbolikus függvények szimmetriája és trigonometrikus analógiája.**

*Elegánsabb levezetés az $e^t = \operatorname{ch} t + \operatorname{sh} t$ páros-páratlan felbontásból.*
Mivel $e^{x+y} = e^x \cdot e^y$, fejezzük ki mindkét oldalt $\operatorname{ch}$ és $\operatorname{sh}$ segítségével:
$$\operatorname{ch}(x + y) + \operatorname{sh}(x + y) = (\operatorname{ch} x + \operatorname{sh} x)(\operatorname{ch} y + \operatorname{sh} y) = (\operatorname{ch} x \operatorname{ch} y + \operatorname{sh} x \operatorname{sh} y) + (\operatorname{sh} x \operatorname{ch} y + \operatorname{ch} x \operatorname{sh} y).$$
Cseréljük ki mindkét változó előjelét ($(x, y) \mapsto (-x, -y)$): ekkor a bal oldal $\operatorname{ch}(x + y) - \operatorname{sh}(x + y)$, a jobb oldalon pedig az első zárójel változatlan marad (páros), a második előjelet vált (páratlan)! Így a páros–páratlan felbontás egyértelműsége (74. feladat!) miatt tagonként egyenlők — egy csapásra megvan mindkét képlet!

*Összehasonlítás a trigonometriával (Osborn-szabály):*
- $\cos^2 x + \sin^2 x = 1$ vs. $\operatorname{ch}^2 x - \operatorname{sh}^2 x = 1$ (a $\operatorname{ch}(x-y)$ képletbe $y=x$-et téve: $\operatorname{ch} 0 = 1 = \operatorname{ch}^2 x - \operatorname{sh}^2 x$!);
- $\cos(x \pm y) = \cos x \cos y \mp \sin x \sin y$ vs. $\operatorname{ch}(x \pm y) = \operatorname{ch} x \operatorname{ch} y \pm \operatorname{sh} x \operatorname{sh} y$ (ahol $\sin \cdot \sin$ van, ott előjelváltás történik, mert $\sin(it) = i\operatorname{sh} t$ és $i^2 = -1$).
:::

## 126. feladat

Mutassuk meg, hogy $\operatorname{arsh}(x) = \log\left(x + \sqrt{x^2 + 1}\right)$ és $\operatorname{arch} x = \log\left(x + \sqrt{x^2 - 1}\right)$.

**Megoldás.**

*(Itt $\log$ a természetes alapú logaritmust, azaz $\ln$-t jelöli, az $e^t$ inverzét.)*

**1. Az $\operatorname{arsh}(x)$ képlete ($x \in \mathbb{R}$):**
- *Invertálhatóság:* az $\operatorname{sh}(t) = \frac{e^t - e^{-t}}{2}$ függvény szigorúan monoton növő $\mathbb{R}$-en (hiszen $e^t$ szigorúan nő, $-e^{-t}$ is szigorúan nő), folytonos, továbbá $\lim_{t \to -\infty} \operatorname{sh} t = -\infty$ és $\lim_{t \to +\infty} \operatorname{sh} t = +\infty$. Tehát $\operatorname{sh} : \mathbb{R} \to \mathbb{R}$ bijekció, inverze az $\operatorname{arsh} : \mathbb{R} \to \mathbb{R}$ függvény.
- *Az egyenlet megoldása:* rögzítsünk tetszőleges $x \in \mathbb{R}$-t, és keressük azt az egyetlen $t \in \mathbb{R}$-t, amelyre $\operatorname{sh} t = x$ (ekkor $t = \operatorname{arsh} x$):
  $$\frac{e^t - e^{-t}}{2} = x \iff e^t - e^{-t} = 2x.$$
  Szorozzuk meg az egyenlet mindkét oldalát $e^t > 0$-val (ekvivalens átalakítás!):
  $$e^{2t} - 1 = 2x\,e^t \iff (e^t)^2 - 2x\,e^t - 1 = 0.$$
  Vezessük be az $u = e^t > 0$ új változót; így a következő másodfokú egyenletet kapjuk $u$-ra:
  $$u^2 - 2xu - 1 = 0.$$
  A megoldóképlettel:
  $$u_{1,2} = \frac{2x \pm \sqrt{4x^2 + 4}}{2} = x \pm \sqrt{x^2 + 1}.$$
  Mivel minden $x \in \mathbb{R}$-re $\sqrt{x^2 + 1} > \sqrt{x^2} = |x| \ge \pm x$, ezért:
  - $u_2 = x - \sqrt{x^2 + 1} < 0$ (nem lehet egyenlő $e^t > 0$-val);
  - $u_1 = x + \sqrt{x^2 + 1} > 0$ (az egyetlen érvényes pozitív gyök).
  Tehát $e^t = x + \sqrt{x^2 + 1}$, ahonnan logaritmust véve:
  $$\operatorname{arsh}(x) = t = \log\left(x + \sqrt{x^2 + 1}\right) \qquad (\forall x \in \mathbb{R}).$$

**2. Az $\operatorname{arch} x$ képlete ($x \ge 1$):**
- *Leszűkítés és invertálhatóság:* a $\operatorname{ch}(t) = \frac{e^t + e^{-t}}{2}$ függvény páros ($\operatorname{ch}(-t) = \operatorname{ch} t$), így egész $\mathbb{R}$-en nem injektív. Szigorúan monoton leszűkítésként a $[0, +\infty)$ félegyenest választjuk (ahogy $\cos$-nál a $[0, \pi]$-t): itt $\operatorname{ch}$ szigorúan monoton növő (mert ha $0 \le t_1 < t_2$, akkor $\operatorname{ch} t_2 - \operatorname{ch} t_1 = 2\operatorname{sh}\frac{t_2 + t_1}{2}\operatorname{sh}\frac{t_2 - t_1}{2} > 0$, vagy egyszerűbben $e^t + e^{-t}$ az $u \mapsto u + \frac{1}{u}$ függvény az $u = e^t \ge 1$ szigorúan növő tartományán), folytonos, $\operatorname{ch} 0 = 1$, és $\lim_{t \to +\infty} \operatorname{ch} t = +\infty$. Így $\operatorname{ch}|_{[0, \infty)} : [0, +\infty) \to [1, +\infty)$ bijekció, inverze az
  $$\operatorname{arch} : [1, +\infty) \to [0, +\infty).$$
- *Az egyenlet megoldása:* rögzítsünk tetszőleges $x \ge 1$-et, és keressük azt az egyetlen $t \ge 0$-t, amelyre $\operatorname{ch} t = x$ (ekkor $t = \operatorname{arch} x$):
  $$\frac{e^t + e^{-t}}{2} = x \iff e^t + e^{-t} = 2x.$$
  Ismét $e^t > 0$-val szorozva, és $u = e^t$ helyettesítéssel:
  $$u^2 - 2xu + 1 = 0, \qquad \text{ahol } t \ge 0 \iff u = e^t \ge 1.$$
  A másodfokú egyenlet két gyöke ($x \ge 1$ miatt a diszkrimináns $x^2 - 1 \ge 0$):
  $$u_{1,2} = x \pm \sqrt{x^2 - 1}.$$
  A Viète-formulák szerint a két gyök szorzata $u_1 u_2 = 1$, továbbá mindkettő pozitív ($x \ge 1 > \sqrt{x^2 - 1}$), és
  $$u_1 = x + \sqrt{x^2 - 1} \ge 1, \qquad u_2 = x - \sqrt{x^2 - 1} = \frac{1}{x + \sqrt{x^2 - 1}} \le 1$$
  (egyenlőség pontosan $x = 1$ esetén áll fenn, amikor $u_1 = u_2 = 1$ és $t = 0$). Mivel a $t \ge 0$ feltétel miatt $u = e^t \ge 1$ szükséges, kizárólag az $u_1$ gyök felel meg! Így $e^t = x + \sqrt{x^2 - 1}$, ahonnan:
  $$\operatorname{arch} x = t = \log\left(x + \sqrt{x^2 - 1}\right) \qquad (\forall x \ge 1). \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — az area függvények és az $u_2$ gyök jelentése.**

*Miért éppen $u_2 = \frac{1}{u_1}$ az $\operatorname{arch}$ egyenletben?* Ha logaritmáljuk a kisebbik gyököt, $\log\left(x - \sqrt{x^2 - 1}\right) = \log\left(\frac{1}{x + \sqrt{x^2 - 1}}\right) = -\log\left(x + \sqrt{x^2 - 1}\right) = -\operatorname{arch} x$. Ez pontosan a $\operatorname{ch} t = x$ egyenlet másik (negatív) megoldása: mivel $\operatorname{ch}$ páros, ha $t = \operatorname{arch} x \ge 0$ megoldás, akkor $-t \le 0$ is az! A $[0, +\infty)$-re való leszűkítés választja ki a két szimmetrikus gyök közül a nemnegatívat.

*Hasonlóképpen az $\operatorname{arth}$ és $\operatorname{arcth}$:*
- $\operatorname{th} t = \frac{e^t - e^{-t}}{e^t + e^{-t}} = \frac{e^{2t} - 1}{e^{2t} + 1} = x$ ($|x| < 1$) $\implies e^{2t} = \frac{1 + x}{1 - x} \implies \operatorname{arth} x = \frac{1}{2}\log\frac{1 + x}{1 - x}$ ($|x| < 1$).
:::

## Röpzhra

**Definíciók:** $\sin x$, $\cos x$, $\operatorname{tg} x$, $\operatorname{ctg} x$, arkusz függvények, $a^x$ ($x \in \mathbb{R}$).

**Tételek:** addíciós képletek, $\sin x$ becslése, megváltozása/folytonossága, hatványozás azonosságai, $a^x$ monotonitása, folytonossága, határértékei, $x^b$ monotonitása, folytonossága, határértékei.

### Definíciók és tételek kidolgozása

#### Definíciók

- **$\sin x$ és $\cos x$:** Tetszőleges $x \in [0, 2\pi)$ esetén mérjünk fel az origó középpontú egységkörre egy $x$ hosszúságú körívet pozitív (óramutató járásával ellentétes) irányban a $(1, 0)$ pontból indulva. Az így kapott pont első koordinátája $\cos x$, második koordinátája $\sin x$. Tetszőleges $x \in \mathbb{R}$-re a $2\pi$-periodikus kiterjesztés: ha $x = x_0 + 2k\pi$ ($x_0 \in [0, 2\pi), k \in \mathbb{Z}$), akkor $\cos x = \cos x_0$ és $\sin x = \sin x_0$.
- **$\operatorname{tg} x$ és $\operatorname{ctg} x$:**
  $$\operatorname{tg} x = \frac{\sin x}{\cos x}, \qquad D(\operatorname{tg}) = \mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi : k \in \mathbb{Z}\right\},$$
  $$\operatorname{ctg} x = \frac{\cos x}{\sin x}, \qquad D(\operatorname{ctg}) = \mathbb{R} \setminus \{k\pi : k \in \mathbb{Z}\}.$$
- **Arkusz függvények (ciklometrikus függvények):** A trigonometrikus függvények megfelelő szigorúan monoton leszűkítéseinek inverzei:
  - $\arcsin = \left(\sin|_{[-\pi/2, \pi/2]}\right)^{-1} : [-1, 1] \to \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$ (szigorúan monoton növő);
  - $\arccos = \left(\cos|_{[0, \pi]}\right)^{-1} : [-1, 1] \to [0, \pi]$ (szigorúan monoton csökkenő);
  - $\operatorname{arctg} = \left(\operatorname{tg}|_{(-\pi/2, \pi/2)}\right)^{-1} : \mathbb{R} \to \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ (szigorúan monoton növő);
  - $\operatorname{arcctg} = \left(\operatorname{ctg}|_{(0, \pi)}\right)^{-1} : \mathbb{R} \to (0, \pi)$ (szigorúan monoton csökkenő).
- **$a^x$ ($x \in \mathbb{R}$, $a > 0$):**
  - Ha $x = n \in \mathbb{N}$: $a^n = \underbrace{a \cdot a \cdots a}_{n\text{-szer}}$.
  - Egész kitevőre: $a^0 = 1$, $a^{-n} = \frac{1}{a^n}$ ($n \in \mathbb{N}$).
  - Racionális kitevőre: $a^{p/q} = \sqrt[q]{a^p}$ ($p \in \mathbb{Z}, q \in \mathbb{N}$).
  - Tetszőleges valós $x \in \mathbb{R}$-re:
    - Ha $a > 1$: $a^x = \sup\{a^r : r \in \mathbb{Q}, r < x\} = \inf\{a^s : s \in \mathbb{Q}, s > x\}$.
    - Ha $0 < a < 1$: $a^x = \inf\{a^r : r \in \mathbb{Q}, r < x\} = \sup\{a^s : s \in \mathbb{Q}, s > x\}$.
    - Ha $a = 1$: $1^x = 1$.

#### Tételek

- **Addíciós képletek:** Minden $x, y \in \mathbb{R}$-re
  $$\sin(x \pm y) = \sin x \cos y \pm \cos x \sin y,$$
  $$\cos(x \pm y) = \cos x \cos y \mp \sin x \sin y.$$
  *(Következmények: $\sin 2x = 2\sin x \cos x$, $\cos 2x = \cos^2 x - \sin^2 x = 2\cos^2 x - 1 = 1 - 2\sin^2 x$, valamint a különbség szorzattá alakítása: $\sin x - \sin y = 2\sin\frac{x - y}{2}\cos\frac{x + y}{2}$.)*
- **$\sin x$ becslése:**
  - Ha $x > 0$, akkor $\sin x < x$.
  - Ha $x \ne 0$, akkor $|\sin x| < |x|$.
  *(Bizonyítás: $0 < x < \pi/2$ esetén a körív hossza nagyobb a húr hosszánál, azaz $2x > 2\sin x$; $x \ge \pi/2$-re $\sin x \le 1 < \pi/2 \le x$. Páratlanságból adódik $x < 0$-ra is.)*
- **$\sin x$ megváltozása és folytonossága (Lipschitz-tulajdonság):** Minden $x, y \in \mathbb{R}$-re
  $$|\sin x - \sin y| \le |x - y|, \qquad |\cos x - \cos y| \le |x - y|.$$
  *(Bizonyítás: $|\sin x - \sin y| = 2\left|\sin\frac{x - y}{2}\right|\left|\cos\frac{x + y}{2}\right| \le 2\cdot \frac{|x - y|}{2}\cdot 1 = |x - y|$. Ebből következik, hogy $\sin$ és $\cos$ Lipschitz-folytonosak $L = 1$-gyel, tehát egyenletesen folytonosak és speciálisan folytonosak az egész $\mathbb{R}$-en.)*
- **A hatványozás azonosságai:** Bármely $a, b > 0$ és $x, y \in \mathbb{R}$ esetén
  1. $(ab)^x = a^x b^x$,
  2. $a^{x + y} = a^x a^y$,
  3. $(a^x)^y = a^{xy}$.
- **Az $a^x$ exponenciális függvény tulajdonságai:**
  - *Monotonitás:* ha $a > 1$, akkor $x_1 < x_2 \implies a^{x_1} < a^{x_2}$ (szigorúan monoton növő); ha $0 < a < 1$, akkor $x_1 < x_2 \implies a^{x_1} > a^{x_2}$ (szigorúan monoton csökkenő).
  - *Folytonosság:* minden $a > 0$-ra az $x \mapsto a^x$ függvény folytonos $\mathbb{R}$-en ($a^x \in C(\mathbb{R})$).
  - *Határértékei:*
    - Ha $a > 1$: $\lim_{x \to +\infty} a^x = +\infty$ és $\lim_{x \to -\infty} a^x = 0$.
    - Ha $0 < a < 1$: $\lim_{x \to +\infty} a^x = 0$ és $\lim_{x \to -\infty} a^x = +\infty$.
- **Az $x^b$ hatványfüggvény tulajdonságai ($x > 0$):**
  - *Monotonitás:* ha $b > 0$, akkor $x^b$ szigorúan monoton növő $(0, \infty)$-en; ha $b < 0$, akkor $x^b$ szigorúan monoton csökkenő $(0, \infty)$-en.
  - *Folytonosság:* minden rögzített $b \in \mathbb{R}$-re az $x \mapsto x^b$ függvény folytonos a $(0, \infty)$ intervallumon.
  - *Határértékei:*
    - Ha $b > 0$: $\lim_{x \to 0+0} x^b = 0$ és $\lim_{x \to +\infty} x^b = +\infty$.
    - Ha $b < 0$: $\lim_{x \to 0+0} x^b = +\infty$ és $\lim_{x \to +\infty} x^b = 0$.
