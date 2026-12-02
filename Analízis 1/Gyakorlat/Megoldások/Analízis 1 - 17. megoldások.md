# Analízis 1 – 17. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

Alapfogalmak és tételek a feladatsorhoz:

- **Magasabb rendű deriváltak:** $f^{(6)} \equiv 0$ (polinomok), racionális törtfüggvény $n$-edik deriváltja parciális törtekkel, trigonometrikus szorzatok összegalakba írása, Leibniz-szabály $x e^{-x}$-re, változó kitevős $\sqrt[\varphi(x)]{\psi(x)}$ deriválása.
- **Konvexitás, inflexió, derivált viselkedése:** konvexitás és inflexió polinomra és töréspontos függvényre ($2 - |x^5 - 1|$), $\lim_{x \to a} \frac{f(x) - f(a)}{x - a} = \infty$ nem vonja maga után $\lim_{x \to a} f'(x) = \infty$-t, görbevázolás magasabb deriváltakból.
- **Egyenlőtlenségek, Taylor-sorok és alkalmazások:** $e^x + e^{-x} \ge 2 + x^2$, egységgömbbe írt maximális körkúp, $f'(x) = x^2$ primitív függvénye, $e^x - p(x)$ gyökszáma, Jensen- és általánosított Hölder-egyenlőtlenség.

## 173. feladat

Határozzuk meg az összes olyan függvényt, amelyre $f^{(6)}(x) = 0$ teljesül $\forall x \in \mathbb{R}$-re.

**Megoldás.**

Használjuk a Lagrange-féle középértéktétel egyik legfontosabb következményét: ha egy összefüggő intervallumon (itt $\mathbb{R}$-en) értelmezett differenciálható $g$ függvényre $g'(x) = 0$ minden $x \in \mathbb{R}$-re, akkor $g$ konstans $\mathbb{R}$-en.

Alkalmazzuk ezt hatszor egymás után (vagy bizonyítsuk indukcióval):
1. $f^{(6)}(x) = (f^{(5)})'(x) = 0$ ($\forall x \in \mathbb{R}$) $\implies f^{(5)}(x) = c_5$ valamely $c_5 \in \mathbb{R}$ konstansra.
2. Tekintsük a $g_4(x) = f^{(4)}(x) - c_5 x$ függvényt: deriváltja $g_4'(x) = f^{(5)}(x) - c_5 = 0$, így $g_4(x) = c_4$, vagyis $f^{(4)}(x) = c_5 x + c_4$.
3. Tekintsük a $g_3(x) = f'''(x) - \left(\frac{c_5}{2}x^2 + c_4 x\right)$ függvényt: $g_3'(x) = f^{(4)}(x) - c_5 x - c_4 = 0$, így $f'''(x) = \frac{c_5}{2}x^2 + c_4 x + c_3$.
4. Ugyanígy tovább integrálva még háromszor ($f''$, $f'$, majd $f$):
   - $f''(x) = \frac{c_5}{6}x^3 + \frac{c_4}{2}x^2 + c_3 x + c_2$,
   - $f'(x) = \frac{c_5}{24}x^4 + \frac{c_4}{6}x^3 + \frac{c_3}{2}x^2 + c_2 x + c_1$,
   - $f(x) = \frac{c_5}{120}x^5 + \frac{c_4}{24}x^4 + \frac{c_3}{6}x^3 + \frac{c_2}{2}x^2 + c_1 x + c_0$.
   Átnevezve az együtthatókat $a_k = \frac{c_k}{k!} \in \mathbb{R}$-re ($k = 0, \dots, 5$): minden ilyen $f$ egy **legfeljebb $5$-ödfokú valós polinom**!

**Megfordítva:** ha $f(x) = \sum_{k=0}^5 a_k x^k$ tetszőleges legfeljebb $5$-ödfokú valós polinom ($a_k \in \mathbb{R}$), akkor minden egyes deriválás $1$-gyel csökkenti a fokszámot, így $f^{(5)}(x) = 120 a_5$ konstans, és $f^{(6)}(x) = 0$ minden $x \in \mathbb{R}$-re.

**Válasz:** az összes legfeljebb $5$-ödfokú valós együtthatós polinom:
$$f(x) = a_5 x^5 + a_4 x^4 + a_3 x^3 + a_2 x^2 + a_1 x + a_0 \qquad (a_0, a_1, \dots, a_5 \in \mathbb{R}).$$

::: elmelet
**Elméleti háttér — az $f^{(n)} \equiv 0$ egyenlet és a Taylor-polinomok egyértelműsége.**

Általánosan egy $I$ intervallumon $f^{(n)} \equiv 0 \iff f$ legfeljebb $(n-1)$-edfokú polinom. Ennek szép következménye: ha két függvénynek ugyanabban az $a$ pontban a $0, 1, \dots, (n-1)$-edik deriváltjai egyeznek, különbségüknek és az összes $(n-1)$-ig vett deriváltjának értéke $0$ az $a$-ban — ha pedig $f^{(n)} \equiv g^{(n)}$, akkor $f - g \equiv 0$!
*(Fontos megjegyzés: ha az értelmezési tartomány NEM összefüggő intervallum, pl. $\mathbb{R} \setminus \{0\}$, akkor a két félegyenesen különböző legfeljebb $5$-ödfokú polinomok is megengedettek!)*
:::

## 174. feladat

$$\left(\frac{1}{x^2 - 1}\right)^{(20)} = \ ?$$

**Megoldás.**

A függvény értelmezési tartománya $x \in \mathbb{R} \setminus \{-1, 1\}$.

1. **Parciális törtekre bontás:**
   Mivel $x^2 - 1 = (x - 1)(x + 1)$ és $(x + 1) - (x - 1) = 2$:
   $$\frac{1}{x^2 - 1} = \frac{1}{(x - 1)(x + 1)} = \frac{1}{2}\left(\frac{1}{x - 1} - \frac{1}{x + 1}\right) = \frac{1}{2}\Bigl((x - 1)^{-1} - (x + 1)^{-1}\Bigr).$$

2. **Az $(x - c)^{-1}$ függvény $n$-edik deriváltja ($x \neq c$):**
   Számoljuk ki az első néhány deriváltat a mintázat felismeréséhez:
   - $n = 1$: $\bigl((x - c)^{-1}\bigr)' = -(x - c)^{-2} = (-1)^1 \cdot 1! \cdot (x - c)^{-2}$,
   - $n = 2$: $\bigl((x - c)^{-1}\bigr)'' = (-1)(-2)(x - c)^{-3} = (-1)^2 \cdot 2! \cdot (x - c)^{-3}$,
   - Teljes indukcióval minden $n \in \mathbb{N}$-re:
     $$\frac{d^n}{dx^n}\Bigl((x - c)^{-1}\Bigr) = (-1)^n \cdot n! \cdot (x - c)^{-(n+1)}.$$
     *(Indukciós lépés: deriválva $(-1)^n n! \cdot (-(n+1))(x-c)^{-(n+2)} = (-1)^{n+1}(n+1)!(x-c)^{-(n+2)}$.)*

3. **Behelyettesítés $n = 20$-ra ($c = 1$ és $c = -1$, $(-1)^{20} = +1$):**
   A deriválás linearitása miatt:
   $$\left(\frac{1}{x^2 - 1}\right)^{(20)} = \frac{1}{2}\Bigl(20!(x - 1)^{-21} - 20!(x + 1)^{-21}\Bigr) = \mathbf{\frac{20!}{2}\left(\frac{1}{(x - 1)^{21}} - \frac{1}{(x + 1)^{21}}\right)} = \mathbf{\frac{20!}{2}\cdot \frac{(x + 1)^{21} - (x - 1)^{21}}{(x^2 - 1)^{21}}}.$$

::: elmelet
**Elméleti háttér — miért a parciális törtekre bontás a királyi út?**

Ha a hányadosszabályt használnánk $20$-szor, a nevező és a számláló fokszáma kezelhetetlenül megnőne. Ezzel szemben a parciális törtekre bontás **lineáris kombinációvá** alakítja a racionális törtfüggvényt $\frac{1}{(x - c)^k}$ alaptagokból, amelyek magasabb rendű deriváltjai zárt alakban egyetlen szorzattal megadhatók. (Ugyanígy működik a hatványsorba fejtésnél és az integrálásnál is!)
:::

## 175. feladat

$$(\sin 5x \cos 2x)^{(4)} = \ ?$$

**Megoldás.**

1. **Alakítsuk át a szorzatot összeggé:**
   A trigonometriai szorzat-összeg azonosság: $\sin\alpha \cos\beta = \frac{1}{2}\bigl(\sin(\alpha + \beta) + \sin(\alpha - \beta)\bigr)$ (közvetlen ellenőrzés: $\sin(\alpha+\beta) + \sin(\alpha-\beta) = 2\sin\alpha\cos\beta$). Itt $\alpha = 5x$, $\beta = 2x$:
   $$\sin 5x \cos 2x = \frac{1}{2}\bigl(\sin(5x + 2x) + \sin(5x - 2x)\bigr) = \frac{1}{2}\bigl(\sin 7x + \sin 3x\bigr).$$

2. **A $\sin(kx)$ negyedik deriváltja:**
   Deriváljuk $\sin(kx)$-et négyszer egymás után a láncszabállyal:
   - $(\sin(kx))' = k\cos(kx)$,
   - $(\sin(kx))'' = -k^2\sin(kx)$,
   - $(\sin(kx))''' = -k^3\cos(kx)$,
   - $(\sin(kx))^{(4)} = k^4\sin(kx)$.

3. **Alkalmazás $k = 7$-re és $k = 3$-ra:**
   Mivel $7^4 = (49)^2 = 2401$ és $3^4 = 81$, a deriválás linearitásával:
   $$(\sin 5x \cos 2x)^{(4)} = \frac{1}{2}\Bigl((\sin 7x)^{(4)} + (\sin 3x)^{(4)}\Bigr) = \frac{1}{2}\bigl(7^4 \sin 7x + 3^4 \sin 3x\bigr) = \mathbf{\frac{2401}{2}\sin 7x + \frac{81}{2}\sin 3x}.$$

::: elmelet
**Elméleti háttér — miért gyorsabb a trigonometrikus linearizálás a Leibniz-szabálynál?**

A Leibniz-szabállyal $\binom{4}{0} + \binom{4}{1} + \dots + \binom{4}{4}$ öt külön $\sin/\cos$ szorzatot kapnánk különböző $5^k 2^{4-k}$ együtthatókkal, amelyeket utána össze kellene vonni. A szorzat–összeg alak azonnal független $e^{\text{frekvencia}}$ komponensekre bontja a kifejezést (ez gyakorlatilag a **Fourier-felbontás**!), ahol a 4-szeri deriválás pusztán $k^4$-nel szoroz.
:::

## 176. feladat

Adjuk meg a $g(x) = x \cdot e^{-x}$ függvény $n$-edik deriváltját, $g^{(n)}(x)$-et.

**Megoldás.**

Alkalmazzuk a **Leibniz-szabályt** az $u(x) = x$ és $v(x) = e^{-x}$ tényezők szorzatára minden $n \in \mathbb{N}$-re:
$$g^{(n)}(x) = (u \cdot v)^{(n)}(x) = \sum_{k=0}^n \binom{n}{k} u^{(k)}(x)\, v^{(n-k)}(x).$$

Számítsuk ki a két tényező deriváltjait:
- $u(x) = x$ elsőfokú polinom:
  $$u^{(0)}(x) = x, \qquad u^{(1)}(x) = 1, \qquad \text{és minden } k \ge 2\text{-re } u^{(k)}(x) = 0.$$
- $v(x) = e^{-x}$ esetén minden deriválás $(-1)$-szeres szorzót hoz ki (indukcióval):
  $$v^{(m)}(x) = (-1)^m e^{-x} \qquad (\forall m \in \mathbb{N}_0).$$

Mivel $k \ge 2$ esetén $u^{(k)}(x) = 0$, a Leibniz-összegben **kizárólag a $k = 0$ és $k = 1$ tag marad meg**:
$$\begin{aligned}
g^{(n)}(x) &= \binom{n}{0} u^{(0)}(x) v^{(n)}(x) + \binom{n}{1} u^{(1)}(x) v^{(n-1)}(x) \\
&= 1 \cdot x \cdot (-1)^n e^{-x} + n \cdot 1 \cdot (-1)^{n-1} e^{-x}.
\end{aligned}$$
Használva, hogy $(-1)^{n-1} = -(-1)^n$:
$$g^{(n)}(x) = (-1)^n x e^{-x} - n(-1)^n e^{-x} = \mathbf{(-1)^n (x - n) e^{-x}} \qquad (\forall n \in \mathbb{N},\ x \in \mathbb{R}).$$
*(Ez $n = 0$-ra is érvényes: $(-1)^0(x - 0)e^{-x} = x e^{-x}$. Ellenőrzés $n = 1$-re: $(-1)(x-1)e^{-x} = (1-x)e^{-x} = 1 \cdot e^{-x} - x e^{-x}$; $n = 2$-re: $(x-2)e^{-x}$.)*

::: elmelet
**Elméleti háttér — teljes indukciós ellenőrzés és polinom-szorzatok.**

A kapott $g^{(n)}(x) = (-1)^n(x - n)e^{-x}$ képlet teljes indukcióval is azonnal ellenőrizhető: ha igaz $n$-re, akkor deriválva
$$g^{(n+1)}(x) = (-1)^n\bigl(1 \cdot e^{-x} + (x - n)(-e^{-x})\bigr) = (-1)^n(1 - x + n)e^{-x} = (-1)^{n+1}\bigl(x - (n+1)\bigr)e^{-x}.$$
Általában ha $p(x)$ egy $d$-edfokú polinom, akkor $(p(x)e^{ax})^{(n)}$ ugyanígy csupán $d + 1$ tagból áll a Leibniz-szabály szerint.
:::

## 177. feladat

Vizsgáljuk meg konvexitás szempontjából az $f(x) = x^4 + x^3 - 18x^2 + 24x - 12$ és a $g(x) = 2 - |x^5 - 1|$ függvényeket.

**Megoldás.**

### 1. $f(x) = x^4 + x^3 - 18x^2 + 24x - 12$

A függvény polinom, így az egész $\mathbb{R}$-en folytonos és tetszőlegesen sokszor differenciálható.
Számítsuk ki az első két deriváltját:
$$f'(x) = 4x^3 + 3x^2 - 36x + 24,$$
$$f''(x) = 12x^2 + 6x - 36 = 6(2x^2 + x - 6).$$
Bontsuk gyöktényezőkre a $2x^2 + x - 6 = 0$ másodfokú kifejezést (a gyökök $x = \frac{-1 \pm \sqrt{1 + 48}}{4} = \frac{-1 \pm 7}{4}$, azaz $x_1 = -2$ és $x_2 = \frac{3}{2}$):
$$f''(x) = 6(2x - 3)(x + 2).$$
Mivel a parabola felfelé nyíló ($12 > 0$):
- $x \in (-\infty, -2)$ esetén $f''(x) > 0$;
- $x \in \left(-2, \frac{3}{2}\right)$ esetén $f''(x) < 0$;
- $x \in \left(\frac{3}{2}, +\infty\right)$ esetén $f''(x) > 0$.

Mivel $f$ folytonos a határpontokban is:
- **$f$ szigorúan konvex** a **$(-\infty, -2]$** és a **$\left[\frac{3}{2}, +\infty\right)$** intervallumokon.
- **$f$ szigorúan konkáv** a **$\left[-2, \frac{3}{2}\right]$** intervallumon.
- **Inflexiós helyek:** $x_1 = -2$ és $x_2 = \frac{3}{2}$ (mivel létezik a derivált és $f''$ előjelet vált).
  - Inflexiós pontok értékei:
    $$f(-2) = (-2)^4 + (-2)^3 - 18(-2)^2 + 24(-2) - 12 = 16 - 8 - 72 - 48 - 12 = -124,$$
    $$f\!\left(\frac{3}{2}\right) = \frac{81}{16} + \frac{27}{8} - 18 \cdot \frac{9}{4} + 24 \cdot \frac{3}{2} - 12 = \frac{81 + 54 - 648 + 384}{16} = -\frac{129}{16} = -8{,}0625.$$
  *(Inflexiós pontok: $(-2, -124)$ és $\left(\frac{3}{2}, -\frac{129}{16}\right)$.)*

### 2. $g(x) = 2 - |x^5 - 1|$

Bontsuk fel az abszolút értéket: mivel $x \mapsto x^5$ szigorúan növekvő, $x^5 - 1 \ge 0 \iff x \ge 1$, tehát
$$g(x) = \begin{cases} 2 - (1 - x^5) = x^5 + 1, & \text{ha } x \le 1, \\ 2 - (x^5 - 1) = 3 - x^5, & \text{ha } x \ge 1. \end{cases}$$

Vizsgáljuk a két nyílt félegyenest külön:
- **Ha $x < 1$:** $g(x) = x^5 + 1$, így $g'(x) = 5x^4$ és $g''(x) = 20x^3$.
  - $x \in (-\infty, 0)$-ra $g''(x) < 0$;
  - $x \in (0, 1)$-re $g''(x) > 0$.
- **Ha $x > 1$:** $g(x) = 3 - x^5$, így $g'(x) = -5x^4$ és $g''(x) = -20x^3 < 0$ (mert $x > 1 > 0$).

Mivel $g$ folytonos $\mathbb{R}$-en ($1^5 + 1 = 2 = 3 - 1^5$):
- **$g$ szigorúan konkáv** a **$(-\infty, 0]$** és a **$[1, +\infty)$** intervallumokon.
- **$g$ szigorúan konvex** a **$[0, 1]$** intervallumon.

*Vizsgáljuk a csatlakozási pontokat az inflexió szempontjából!*
- **$x = 0$:** itt $g'(0) = 0$ létezik, és a $0$-tól balra szigorúan konkáv, jobbra szigorúan konvex a függvény, tehát **$x = 0$ inflexiós hely** (az inflexiós pont $(0, 1)$).
- **$x = 1$:** bár a függvény a $1$-től balra ($[0, 1]$-en) konvex, jobbra ($[1, +\infty)$-en) konkáv, nézzük meg a féloldali deriváltakat $x = 1$-ben:
  $$g'_-(1) = \lim_{x \to 1 - 0} 5x^4 = 5, \qquad g'_+(1) = \lim_{x \to 1 + 0} (-5x^4) = -5.$$
  Mivel $g'_-(1) \neq g'_+(1)$, az $x = 1$ helyen **nem létezik** $g'(1)$ (éles csúcs / lokális maximum van itt: $g(1) = 2$), így a definíció szerint **$x = 1$ NEM inflexiós hely**!

::: elmelet
**Elméleti háttér — miért követeli meg az inflexiós hely definíciója a derivált létezését?**

Az Analízis 1 tananyagban $a$ akkor *inflexiós hely*, ha $f$-nek létezik (véges vagy végtelen) deriváltja $a$-ban, és a két oldalán váltakozik a konvexitás és a konkávitás. Geometriailag ez biztosítja, hogy a pontban létezik **egyetlen egyértelmű érintőegyenes**, amelyet a görbe átmetsz (alulról fölfelé vagy fölülről lefelé). Egy $2 - |x^5 - 1|$ típusú töréspontban ($x = 1$) két különböző félérintő találkozik, és $x = 1$-nél „hegyes csúcs” (lokális maximum!) van, amely vizuálisan és analitikusan sem inflexió.
:::

## 178*. feladat

Legyen $f$ differenciálható $a$ egy pontozott környezetében és legyen $\displaystyle\lim_{x \to a} \frac{f(x) - f(a)}{x - a} = \infty$. Következik-e ebből, hogy $\displaystyle\lim_{x \to a} f'(x) = \infty$?

**Megoldás.**

**Nem következik!** (Sem $\infty$, sem $+\infty$ értelemben nem igaz az állítás.)

Adjunk konkrét ellenpéldát $a = 0$ esetén: legyen
$$f(x) = \begin{cases} \sqrt[3]{x} + x^2 \sin\!\left(\dfrac{1}{x^2}\right), & \text{ha } x \neq 0, \\ 0, & \text{ha } x = 0. \end{cases}$$

Ellenőrizzük a feladat összes feltevését és a cáfolatot:
1. **$f$ differenciálható a $0$ egy pontozott környezetében (sőt az egész $\mathbb{R} \setminus \{0\}$-on):**
   Minden $x \neq 0$-ra $\sqrt[3]{x} = x^{1/3}$ differenciálható (mert $\frac{1}{x^2} \implies (\sqrt[3]{x})' = \frac{1}{3} x^{-2/3} = \frac{1}{3\sqrt[3]{x^2}}$ az $(t^3)' = 3t^2 \neq 0$ inverzeként), és $x^2 \sin(1/x^2)$ is differenciálható:
   $$f'(x) = \frac{1}{3}x^{-2/3} + 2x\sin\!\left(\frac{1}{x^2}\right) - \frac{2}{x}\cos\!\left(\frac{1}{x^2}\right) \qquad (x \neq 0).$$
2. **A differenciahányados határértéke $+\infty$ (így $\infty$ is) $x \to 0$-ban:**
   Mivel $f(0) = 0$, minden $x \neq 0$-ra:
   $$\frac{f(x) - f(0)}{x - 0} = \frac{\sqrt[3]{x}}{x} + x\sin\!\left(\frac{1}{x^2}\right) = \frac{1}{\sqrt[3]{x^2}} + x\sin\!\left(\frac{1}{x^2}\right).$$
   Itt $\lim_{x \to 0} \frac{1}{\sqrt[3]{x^2}} = +\infty$ (mert $\sqrt[3]{x^2} > 0$ és $\to 0$), miközben $\left|x\sin(1/x^2)\right| \le |x| \xrightarrow{x \to 0} 0$ korlátos (nullába tartó). Tehát:
   $$\lim_{x \to 0} \frac{f(x) - f(0)}{x - 0} = +\infty \quad (\text{speciálisan } \infty).$$
3. **Az $\lim_{x \to 0} f'(x)$ határérték mégsem létezik:**
   Válasszunk két $0$-hoz tartó sorozatot az átviteli elvvel:
   - Legyen $x_k = \dfrac{1}{\sqrt{2k\pi}} \to 0^+$ ($k \in \mathbb{N}$). Ekkor $\frac{1}{x_k^2} = 2k\pi$, tehát $\sin(2k\pi) = 0$ és $\cos(2k\pi) = 1$, így:
     $$f'(x_k) = \frac{1}{3}(2k\pi)^{1/3} - 2\sqrt{2k\pi} = (2k\pi)^{1/3}\left(\frac{1}{3} - 2(2k\pi)^{1/6}\right) \xrightarrow{k \to \infty} -\infty.$$
   - Legyen $y_k = \dfrac{1}{\sqrt{(2k+1)\pi}} \to 0^+$ ($k \in \mathbb{N}$). Ekkor $\frac{1}{y_k^2} = (2k+1)\pi$, tehát $\sin((2k+1)\pi) = 0$ és $\cos((2k+1)\pi) = -1$, így:
     $$f'(y_k) = \frac{1}{3}\bigl((2k+1)\pi\bigr)^{1/3} + 2\sqrt{(2k+1)\pi} \xrightarrow{k \to \infty} +\infty.$$
   (Ráadásul mivel $f'$ folytonos $(0, +\infty)$-en, $f'$ minden valós értéket, köztük a $0$-t is végtelen sokszor felveszi $0$ közelében — sőt $|f'(z_k)| = 0 \not\to \infty$!)

Tehát az $\lim_{x \to 0} f'(x)$ határérték **nem létezik** (sem véges, sem $+\infty$, sem előjel nélküli $\infty$ értelemben). $\blacksquare$

::: elmelet
**Elméleti háttér — L'Hospital megfordításának kudarca és az oszcilláló zavar.**

A **L'Hospital-szabály** (és a Lagrange-tétel következménye: ha $f$ folytonos $a$-ban, differenciálható $\dot{U}(a)$-ban és létezik $\lim_{x\to a} f'(x) = L \in \overline{\mathbb{R}}$, akkor $f$ differenciálható $a$-ban — esetleg végtelen deriválttal — és $f'(a) = L$) **egyirányú**: $\lim_{x \to a} f'(x)$-ből következik $f'(a)$ létezése, de **fordítva nem igaz**! Az $x^2 \sin(1/x^2)$ tag $x = 0$-ban elég „lapos” ahhoz, hogy el ne rontsa a különbségi hányados $\sqrt[3]{x}/x$ főtagját, ugyanakkor deriváláskor a láncszabály kihoz egy $-2/x$ faktort, ami dominálja a $\frac{1}{3}x^{-2/3}$ tagot ($1 > 2/3$) és tetszőlegesen nagy $\pm$ kilengéseket okoz.
:::

## 179. feladat

Bizonyítsuk be, hogy $e^x + e^{-x} \ge 2 + x^2$ ha $x \in \mathbb{R}$.

**Megoldás.**

Mutassunk két szép, önálló bizonyítást!

**1. módszer (Taylor-sorfejtéssel):**
Az exponenciális függvény az egész $\mathbb{R}$-en előáll a Maclaurin-sorának összegeként:
$$e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!} = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \frac{x^4}{4!} + \dots,$$
$$e^{-x} = \sum_{n=0}^{\infty} \frac{(-x)^n}{n!} = 1 - x + \frac{x^2}{2!} - \frac{x^3}{3!} + \frac{x^4}{4!} - \dots$$
Két konvergens sor tagonként összeadható (a páratlan kitevőjű tagok pontosan kiejtik egymást, a páros kitevőjűek megduplázódnak):
$$e^x + e^{-x} = 2\sum_{k=0}^{\infty} \frac{x^{2k}}{(2k)!} = 2\left(1 + \frac{x^2}{2!} + \frac{x^4}{4!} + \frac{x^6}{6!} + \dots\right) = 2 + x^2 + 2\sum_{k=2}^{\infty} \frac{x^{2k}}{(2k)!}.$$
Mivel minden $k \ge 2$-re $\frac{x^{2k}}{(2k)!} \ge 0$, a maradéksor minden tagja nemnegatív, tehát az összege $\ge 0$ (egyenlőség csak $x = 0$-ra), így
$$e^x + e^{-x} \ge 2 + x^2 \qquad \forall x \in \mathbb{R}. \qquad \blacksquare$$

**2. módszer (elemi monotonitással és második deriválttal):**
Legyen $h(x) = e^x + e^{-x} - 2 - x^2$ ($x \in \mathbb{R}$). Mivel $h(-x) = h(x)$, a függvény páros, így elég belátni, hogy $h(x) \ge 0$ minden $x \ge 0$-ra.
Számoljuk ki a deriváltakat:
- $h(0) = e^0 + e^0 - 2 - 0 = 0$;
- $h'(x) = e^x - e^{-x} - 2x \implies h'(0) = 1 - 1 - 0 = 0$;
- $h''(x) = e^x + e^{-x} - 2 = \left(e^{x/2} - e^{-x/2}\right)^2 \ge 0$ minden $x \in \mathbb{R}$-re!
Mivel $h'' \ge 0$ $[0, +\infty)$-en, $h'$ monoton növő $[0, +\infty)$-en, így $h'(x) \ge h'(0) = 0$ ($x \ge 0$). Ebből $h$ is monoton növő $[0, +\infty)$-en, tehát $h(x) \ge h(0) = 0$ minden $x \ge 0$-ra (és párosságból minden $x \in \mathbb{R}$-re). $\blacksquare$

::: elmelet
**Elméleti háttér — a $\operatorname{ch} x \ge 1 + \frac{x^2}{2}$ alapbecslés.**

Az egyenlőtlenség $2$-vel való osztása után $\operatorname{ch} x \ge 1 + \frac{x^2}{2}$ adódik minden valós $x$-re (ez $\operatorname{ch} x$ másodfokú Taylor-polinomja, amely a páros kitevők nemnegativitása miatt mindig alulról közelít!).
:::

## 180. feladat

Vázoljuk az $f$ függvény grafikonját az $x = -1$ pont környezetében, ha tudjuk, hogy $f(-1) = 2$, $f'(-1) = -1$, $f''(-1) = 0$, $f'''(x) > 0$, $x \in \mathbb{R}$.

**Megoldás.**

Elemezzük sorban az összes adott információ grafikai jelentését $x = -1$ közelében:
1. **Érték és érintő:** $f(-1) = 2$ miatt a grafikon áthalad a $(-1; 2)$ ponton. Az $f'(-1) = -1$ érték azt jelenti, hogy a $(-1; 2)$ pontbeli érintő meredeksége $-1$, egyenlete:
   $$y = f'(-1)\bigl(x - (-1)\bigr) + f(-1) = -(x + 1) + 2 = 1 - x.$$
   Mivel $f'(-1) = -1 < 0$ és $f'$ differenciálható (így folytonos), az $x = -1$ egy kis környezetében $f'(x) < 0$, vagyis $f$ **szigorúan csökken** $-1$ közelében.
2. **Görbület és inflexió:** Mivel $f'''(x) = (f'')'(x) > 0$ minden $x \in \mathbb{R}$-re, az $f''$ függvény szigorúan monoton növekvő $\mathbb{R}$-en. Tudva, hogy $f''(-1) = 0$:
   - Ha $x < -1$: $f''(x) < f''(-1) = 0$, így $f$ **szigorúan konkáv** a $(-\infty, -1]$ intervallumon (a grafikon az $y = 1 - x$ érintő **alatt** halad).
   - Ha $x > -1$: $f''(x) > f''(-1) = 0$, így $f$ **szigorúan konvex** a $[-1, +\infty)$ intervallumon (a grafikon az $y = 1 - x$ érintő **fölött** halad).
   Következésképpen $(-1; 2)$ **inflexiós pont**: a csökkenő görbe $-1$-nél $-1$ meredekséggel keresztezi az $y = 1 - x$ érintőjét, balról konkáv (érintő alatti), jobbról pedig konvex (érintő fölötti) ívvel.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.05,
  axis/.style={draw=black!70, -{Stealth[scale=0.8]}, thick},
  gridline/.style={draw=black!15, thin}
]
  \draw[gridline] (-3, -0.5) grid (1.5, 4.5);
  \draw[axis] (-3.1, 0) -- (1.7, 0) node[right] {\footnotesize $x$};
  \draw[axis] (0, -0.6) -- (0, 4.7) node[above] {\footnotesize $y$};
  \foreach \x in {-3, -2, -1, 1} {
    \draw (\x, 0.07) -- (\x, -0.07) node[below] {\scriptsize $\x$};
  }
  \foreach \y in {1, 2, 3, 4} {
    \draw (0.07, \y) -- (-0.07, \y) node[left] {\scriptsize $\y$};
  }
  % Erinto y = 1 - x
  \draw[dashed, black!70, thick] (-2.6, 3.6) -- (1.1, -0.1) node[right] {\scriptsize érintő: $y = 1 - x$};
  % Mintagorbe: f(x) = 2 - (x+1) + 0.45*(x+1)^3
  \draw[draw=blue!80!black, very thick, domain=-2.45:0.45, samples=80]
    plot (\x, {2 - (\x + 1) + 0.45*(\x + 1)*(\x + 1)*(\x + 1)});
  \draw[dotted, black!50] (-1, 0) -- (-1, 2) -- (0, 2);
  \fill[green!55!black] (-1.07, 1.93) rectangle (-0.93, 2.07);
  \node[above right] at (-1, 2.05) {\scriptsize Infl. $(-1; 2)$};
  \node[above] at (-2.1, 1.55) {\scriptsize konkáv ($f'' < 0$)};
  \node[right] at (-0.1, 1.65) {\scriptsize konvex ($f'' > 0$)};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — az érintőtől való eltérés jele a Taylor-formulából.**

Az $a = -1$ körüli másodfokú Taylor-formula szerint tetszőleges $x \in \mathbb{R}$-re létezik $c$ az $x$ és $-1$ között úgy, hogy:
$$f(x) - \underbrace{\bigl(f(-1) + f'(-1)(x + 1)\bigr)}_{\text{érintő}} = \frac{f''(-1)}{2!}(x + 1)^2 + \frac{f'''(c)}{3!}(x + 1)^3 = \frac{f'''(c)}{6}(x + 1)^3.$$
Mivel $f'''(c) > 0$, az eltérés előjele minden $x \neq -1$-re pontosan megegyezik $(x + 1)^3$ előjelével ($x < -1 \implies$ görbe az érintő alatt; $x > -1 \implies$ görbe az érintő fölött)! *(Megfigyelhető az ábrán is, hogy $-1$-től távolabb a jobbra haladó konvex ágnak akár minimuma is lehet, amint az a $2 - (x+1) + 0{,}45(x+1)^3$ mintagörbén látszik is.)*
:::

## 181. feladat

Tegyük fel, hogy $\varphi$ és $\psi$ differenciálható pozitív értékű függvények. Legyen $f(x) = \sqrt[\varphi(x)]{\psi(x)}$. Határozzuk meg $f'(x)$-et.

**Megoldás.**

Mivel $\varphi(x) > 0$ és $\psi(x) > 0$ minden vizsgált $x$-re, az $n$-edik gyök / valós kitevőjű hatvány definíciója szerint átírhatjuk $f$-et exponenciális alakra:
$$f(x) = \psi(x)^{\frac{1}{\varphi(x)}} = e^{\frac{\log \psi(x)}{\varphi(x)}} > 0.$$
*(Itt $\log = \ln$.)* Mivel $\psi(x) > 0$ és $\varphi(x) > 0$ differenciálhatók, a $\frac{\log \psi(x)}{\varphi(x)}$ hányados és így $f(x)$ is differenciálható.

Alkalmazzuk a láncszabályt és a hányadosszabályt:
$$\begin{aligned}
f'(x) &= e^{\frac{\log \psi(x)}{\varphi(x)}} \cdot \left(\frac{\log \psi(x)}{\varphi(x)}\right)' \\
&= \sqrt[\varphi(x)]{\psi(x)} \cdot \frac{\bigl(\log \psi(x)\bigr)' \varphi(x) - \log \psi(x) \cdot \varphi'(x)}{\varphi(x)^2} \\
&= \mathbf{\sqrt[\varphi(x)]{\psi(x)} \cdot \frac{\dfrac{\psi'(x)}{\psi(x)}\varphi(x) - \varphi'(x)\log \psi(x)}{\varphi(x)^2}} \\
&= \mathbf{\sqrt[\varphi(x)]{\psi(x)} \cdot \frac{\psi'(x)\varphi(x) - \varphi'(x)\psi(x)\log \psi(x)}{\varphi(x)^2 \psi(x)}}.
\end{aligned}$$

*(Alternatív út — logaritmikus deriválással: $\log f(x) = \frac{\log \psi(x)}{\varphi(x)}$, mindkét oldalt deriválva $\frac{f'(x)}{f(x)} = \frac{\frac{\psi'(x)}{\psi(x)}\varphi(x) - \varphi'(x)\log\psi(x)}{\varphi(x)^2}$, és megszorozva $f(x)$-szel ugyanazt kapjuk.)*

::: elmelet
**Elméleti háttér — az exponenciális-hatvány függvények deriválása.**

Ha mind az alap, mind a kitevő változik ($u(x)^{v(x)}$, $u > 0$), sem a hatványfüggvény ($u^c \implies cu^{c-1}$), sem az exponenciális függvény ($a^v \implies a^v \log a$) szabálya nem alkalmazható közvetlenül önmagában; a biztonságos megoldás mindig az $e^{v(x)\log u(x)}$ átírás (vagy a logaritmikus deriválás), ami egyetlen műveletben automatikusan összeadja mindkét változás hatását.
:::

## 182. feladat

Melyik az egységgömbbe írható maximális térfogatú egyenes körkúp?

**Megoldás.**

Legyen az $R = 1$ sugarú gömbbe írt egyenes körkúp magassága $m$ és alapkörének sugara $r$. Mivel a kúp csúcsa és alapkörének kerülete a gömbfelületen fekszik, nyilván $m \in (0, 2)$.

1. **A $r$ és $m$ közötti geometriai kapcsolat:**
   Tekintsük a kúp tengelymetszetét ($O$ a gömb középpontja, $T$ a kúp csúcsa, $C$ az alapkör középpontja, $B$ az alapkör egy kerületi pontja). Az $OC$ távolság $|m - 1|$ (mert $m > 1$ esetén $C$ a középpont alatt van $m - 1$ távolságra, $m \le 1$ esetén fölötte $1 - m$ távolságra; egy rövid kúp nyilván kisebb térfogatú is, mint a $m > 1$-es párja, de a négyzetes képlet mindkét esetre egységes!). Az $OCB$ derékszögű háromszögre alkalmazva a Pitagorasz-tételt ($OB = R = 1$):
   $$r^2 + (m - 1)^2 = 1^2 \implies r^2 = 1 - (m^2 - 2m + 1) = 2m - m^2.$$

2. **A térfogatfüggvény maximalizálása:**
   A kúp térfogata $m \in (0, 2)$ függvényében:
   $$V(m) = \frac{1}{3}\pi r^2 m = \frac{\pi}{3}(2m - m^2)m = \frac{\pi}{3}\bigl(2m^2 - m^3\bigr) \qquad \bigl(m \in (0, 2)\bigr).$$
   Deriváljunk $m$ szerint:
   $$V'(m) = \frac{\pi}{3}(4m - 3m^2) = \frac{\pi}{3}m(4 - 3m).$$
   A $(0, 2)$ nyílt intervallumban $m > 0$, így $V'(m) = 0$ egyetlen megoldása:
   $$4 - 3m = 0 \iff m_0 = \frac{4}{3} \in (0, 2).$$
   *Előjelvizsgálat:*
   - $m \in (0, \frac{4}{3})$ esetén $4 - 3m > 0 \implies V'(m) > 0$ ($V$ szigorúan nő);
   - $m \in (\frac{4}{3}, 2)$ esetén $4 - 3m < 0 \implies V'(m) < 0$ ($V$ szigorúan fogy).
   *(Ellenőrzésképpen: $V''(4/3) = \frac{\pi}{3}(4 - 6 \cdot \frac{4}{3}) = -\frac{4\pi}{3} < 0$.)*
   Tehát $m_0 = \frac{4}{3}$ az egyetlen, globális maximumhely $(0, 2)$-n.

3. **Az alapkör sugara és a maximális térfogat:**
   $$r_0 = \sqrt{2 \cdot \frac{4}{3} - \left(\frac{4}{3}\right)^2} = \sqrt{\frac{24 - 16}{9}} = \frac{2\sqrt{2}}{3},$$
   $$V_{\max} = \frac{1}{3}\pi r_0^2 m_0 = \frac{\pi}{3} \cdot \frac{8}{9} \cdot \frac{4}{3} = \frac{32\pi}{81}.$$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.5,
  pt/.style={circle, draw=black, fill=black, inner sep=1.2pt}
]
  \draw[thick] (0,0) circle (1);
  \coordinate (O) at (0,0);
  \coordinate (T) at (0,1);
  \coordinate (C) at (0,-0.3333);
  \coordinate (A) at (-0.9428,-0.3333);
  \coordinate (B) at (0.9428,-0.3333);
  \fill[black!7] (T) -- (A) -- (B) -- cycle;
  \draw[very thick] (T) -- (A) -- (B) -- cycle;
  \draw[dashed] (T) -- (C);
  \draw[dashed] (O) -- node[above right=-1pt] {\scriptsize $1$} (B);
  \draw (0.12, -0.3333) -- (0.12, -0.2133) -- (0, -0.2133);
  \node[pt, label=left:{\scriptsize $O$}] at (O) {};
  \node[pt] at (C) {};
  \node[left] at (-0.02, -0.18) {\scriptsize $m-1$};
  \node[below] at (0.47, -0.35) {\scriptsize $r$};
  \node[right] at (1.05, 0) {\scriptsize gömb ($R=1$)};
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Válasz:** a maximális térfogatú egyenes körkúp **magassága $m = \dfrac{4}{3}$**, **alapsugara $r = \dfrac{2\sqrt{2}}{3}$** (maximális térfogata $V_{\max} = \dfrac{32\pi}{81}$, ami a gömb $\frac{4\pi}{3}$ térfogatának pontosan a $\frac{8}{27}$-ed része).

::: elmelet
**Elméleti háttér — az $\frac{8}{27}$-es arány és a számtani–mértani közép.**

A $V(m) = \frac{\pi}{3} m^2 (2 - m)$ függvény deriválás nélkül is maximalizálható: $m^2(2 - m) = 4 \cdot \left(\frac{m}{2}\right)\left(\frac{m}{2}\right)(2 - m)$. Mivel a három tényező összege állandó ($\frac{m}{2} + \frac{m}{2} + (2 - m) = 2$), szorzatuk a számtani–mértani egyenlőtlenség szerint akkor maximális, ha a tényezők egyenlők: $\frac{m}{2} = 2 - m \iff \frac{3}{2}m = 2 \iff m = \frac{4}{3}$!
:::

## 183. feladat

Bizonyítandó, hogy ha $f'(x) = x^2$, $\forall x \in \mathbb{R}$-re, akkor van olyan konstans, hogy $f(x) = \frac{x^3}{3} + c$.

**Megoldás.**

Tekintsük a különbségfüggvényt:
$$g(x) = f(x) - \frac{x^3}{3}, \qquad x \in \mathbb{R}.$$
Mivel $f$ és az $x \mapsto \frac{x^3}{3}$ polinomfüggvény is differenciálható az egész $\mathbb{R}$-en, ezért $g$ is differenciálható (és folytonos) $\mathbb{R}$-en, és deriváltja minden $x \in \mathbb{R}$-re:
$$g'(x) = f'(x) - \left(\frac{x^3}{3}\right)' = x^2 - x^2 = 0.$$

Legyen $c = g(0) = f(0) \in \mathbb{R}$. Mutassuk meg, hogy minden $x \in \mathbb{R}$-re $g(x) = c$:
- ha $x = 0$, akkor $g(0) = c$ definíció szerint teljesül;
- ha $x \neq 0$, alkalmazzuk a **Lagrange-féle középértéktételt** a $g$ függvényre a $0$ és $x$ közötti zárt intervallumon (tehát $[0, x]$-en ha $x > 0$, vagy $[x, 0]$-on ha $x < 0$). Létezik olyan $\xi$ a nyílt intervallumban, hogy:
  $$\frac{g(x) - g(0)}{x - 0} = g'(\xi) = 0 \implies g(x) - g(0) = 0 \implies g(x) = g(0) = c.$$

Következésképpen minden $x \in \mathbb{R}$-re $f(x) - \frac{x^3}{3} = c$, azaz
$$f(x) = \frac{x^3}{3} + c. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — az integrálszámítás és differenciálegyenletek alapköve.**

Ha két függvénynek ugyanaz a deriváltja egy összefüggő $I$ intervallumon ($F_1' \equiv F_2'$), akkor különbségük deriváltja $0$, így csak egy additív $c$ konstansban térhetnek el egymástól ($F_1(x) = F_2(x) + c$). Ezért írjuk a határozatlan integrál végére a $+ C$ integrálási konstanst — és pontosan ez a tétel biztosítja a Newton–Leibniz-formula bizonyítását is!
:::

## 184. feladat

Bizonyítsuk be, hogy ha $p$ egy $n$-edfokú polinom, akkor az $e^x - p(x)$ függvénynek legfeljebb $n + 1$ valós gyöke van.

**Megoldás.**

Legyen $g(x) = e^x - p(x)$ ($x \in \mathbb{R}$). Mivel $e^x$ és a $p$ polinom is akárhányszor differenciálható $\mathbb{R}$-en, $g$ is tetszőlegesen sokszor differenciálható $\mathbb{R}$-en.

1. **A $(n + 1)$-edik derivált kiszámítása:**
   Mivel $p$ egy $n$-edfokú polinom, $n$-edik deriváltja konstans, $(n + 1)$-edik deriváltja pedig azonosan nulla ($\forall x \in \mathbb{R}$: $p^{(n+1)}(x) = 0$). Másrészt $(e^x)^{(n+1)} = e^x$. Tehát:
   $$g^{(n+1)}(x) = \bigl(e^x\bigr)^{(n+1)} - p^{(n+1)}(x) = e^x - 0 = e^x > 0 \qquad (\forall x \in \mathbb{R}).$$

2. **Indirekt bizonyítás a Rolle-tétel iterálásával:**
   Tegyük fel indirekt, hogy $g$-nek van legalább $n + 2$ különböző valós gyöke: $x_1 < x_2 < \dots < x_{n+2}$.
   A **Rolle-tétel** szerint egy intervallumon differenciálható függvény bármely két különböző gyöke között van legalább egy gyöke a deriváltjának:
   - Mivel $g(x_1) = g(x_2) = \dots = g(x_{n+2}) = 0$, az $(x_1, x_2), (x_2, x_3), \dots, (x_{n+1}, x_{n+2})$ diszjunkt nyílt intervallumok mindegyikében van egy-egy gyöke $g'$-nek: tehát $g'$-nek legalább **$n + 1$** különböző valós gyöke van.
   - Ezt megismételve $g'$-re, majd $g''$-re, és így tovább teljes indukcióval $k = 1, 2, \dots, n + 1$-re: minden deriválás legfeljebb $1$-gyel csökkenti a garantált különböző gyökök számát, így $g^{(k)}$-nak legalább $(n + 2) - k$ különböző valós gyöke van!
   - Speciálisan $k = n + 1$ esetén $g^{(n+1)}$-nek léteznie kell legalább $(n + 2) - (n + 1) = 1$ valós gyökének: van $\xi \in \mathbb{R}$, amelyre $g^{(n+1)}(\xi) = 0$.

   Azonban az 1. lépés szerint $g^{(n+1)}(\xi) = e^\xi > 0$ minden $\xi \in \mathbb{R}$-re — ellentmondás!

Tehát az $e^x - p(x) = 0$ egyenletnek **legfeljebb $n + 1$** különböző valós gyöke lehet. $\blacksquare$

::: elmelet
**Elméleti háttér — éles-e az $n + 1$ korlát?**

Igen! Például $n = 0$ esetén $p(x) = 1 \implies e^x - 1 = 0$ ($1$ gyök); $n = 1$ esetén $p(x) = x + 2 \implies e^x - x - 2 = 0$ ($2$ gyök, egy negatív és egy pozitív); és általánosan is tetszőleges $n$-hez konstruálható olyan $n$-edfokú $p$ polinom, amelynél $e^x - p(x)$-nek pontosan $n + 1$ különböző valós gyöke van (elég $e^x$-et $n+1$ pontban interpolálni!).
:::

## 185. feladat

Mutassuk meg, hogy $a, b, c > 0$ esetén $a + b + c \le \sqrt[3]{9}\sqrt[3]{a^3 + b^3 + c^3}$.

**Megoldás.**

Mindkét módszerrel látható, hogy az egyenlőtlenség valójában a **hatványközepek közötti $M_1 \le M_3$ egyenlőtlenség**: osszuk el az állítást $3$-mal ($3 = \sqrt[3]{27}$):
$$\frac{a + b + c}{3} \le \frac{\sqrt[3]{9}}{3}\sqrt[3]{a^3 + b^3 + c^3} = \sqrt[3]{\frac{9(a^3 + b^3 + c^3)}{27}} = \sqrt[3]{\frac{a^3 + b^3 + c^3}{3}}.$$

**1. megoldás (Jensen-egyenlőtlenséggel):**
Tekintsük az $f(x) = x^3$ függvényt a $(0, +\infty)$ intervallumon. Mivel $f''(x) = 6x > 0$ minden $x > 0$-ra, $f$ szigorúan konvex a $(0, +\infty)$ intervallumon. Alkalmazzuk a **Jensen-egyenlőtlenséget** az $a, b, c > 0$ számokra egyenlő $\lambda_1 = \lambda_2 = \lambda_3 = \frac{1}{3}$ súlyokkal:
$$f\!\left(\frac{a + b + c}{3}\right) \le \frac{f(a) + f(b) + f(c)}{3} \iff \left(\frac{a + b + c}{3}\right)^3 \le \frac{a^3 + b^3 + c^3}{3}.$$
Szorozzuk meg mindkét oldalt $27$-tel:
$$(a + b + c)^3 \le 9\bigl(a^3 + b^3 + c^3\bigr).$$
Mivel az $y \mapsto \sqrt[3]{y}$ függvény szigorúan monoton növekvő, köbgyököt vonva az egyenlőtlenség iránya megmarad:
$$a + b + c \le \sqrt[3]{9}\sqrt[3]{a^3 + b^3 + c^3}. \qquad \blacksquare$$
*(A szigorú konvexitás miatt egyenlőség pontosan akkor áll fenn, ha $a = b = c$.)*

**2. megoldás (Hölder-egyenlőtlenséggel):**
Alkalmazzuk a **Hölder-egyenlőtlenséget** a $p = 3$, $q = \frac{3}{2}$ konjugált kitevőkkel ($\frac{1}{3} + \frac{2}{3} = 1$) az $(a, b, c)$ és az $(1, 1, 1)$ számhármasokra:
$$a \cdot 1 + b \cdot 1 + c \cdot 1 \le \bigl(a^3 + b^3 + c^3\bigr)^{1/3}\bigl(1^{3/2} + 1^{3/2} + 1^{3/2}\bigr)^{2/3} = \sqrt[3]{a^3 + b^3 + c^3} \cdot 3^{2/3} = \sqrt[3]{9}\sqrt[3]{a^3 + b^3 + c^3}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — az $M_1 \le M_p$ hatványközép-egyenlőtlenség általában.**

Tetszőleges $n \in \mathbb{N}$, $x_1, \dots, x_n > 0$ és $p \ge 1$ esetén az $x^p$ konvexitásából (vagy Hölder-egyenlőtlenségből az $1$-esekkel) közvetlenül adódik:
$$\frac{x_1 + \dots + x_n}{n} \le \left(\frac{x_1^p + \dots + x_n^p}{n}\right)^{1/p} \iff \sum_{k=1}^n x_k \le n^{1 - 1/p} \left(\sum_{k=1}^n x_k^p\right)^{1/p}.$$
Itt $n = 3$ és $p = 3$ esetén a szorzó $3^{1 - 1/3} = 3^{2/3} = \sqrt[3]{9}$.
:::

## 186*. feladat

Legyenek $a_k, b_k, c_k \ge 0$ ($k = 1, \dots, n$) valós számok. Mutassuk meg, hogy
$$\sum_{k=1}^{n} a_k b_k c_k \le \left(\sum_{k=1}^{n} a_k^2\right)^{1/2} \left(\sum_{k=1}^{n} b_k^3\right)^{1/3} \left(\sum_{k=1}^{n} c_k^6\right)^{1/6}.$$

**Megoldás.**

*(Ellenőrzésképpen a kitevők reciproka: $\frac{1}{2} + \frac{1}{3} + \frac{1}{6} = \frac{3 + 2 + 1}{6} = 1$!)*

**1. megoldás (háromtényezős Young-egyenlőtlenséggel és normálással):**
Ha a jobb oldal három tényezője közül bármelyik $0$, akkor a hozzá tartozó sorozat ($a_k$, $b_k$ vagy $c_k$) minden tagja $0$, így mindkét oldal $0$, az egyenlőtlenség teljesül.
Tegyük fel tehát, hogy mindhárom tényező pozitív:
$$A = \left(\sum_{k=1}^n a_k^2\right)^{1/2} > 0, \qquad B = \left(\sum_{k=1}^n b_k^3\right)^{1/3} > 0, \qquad C = \left(\sum_{k=1}^n c_k^6\right)^{1/6} > 0.$$

Először igazoljuk a **háromtényezős Young-egyenlőtlenséget**: tetszőleges $u, v, w \ge 0$-ra
$$u v w \le \frac{u^2}{2} + \frac{v^3}{3} + \frac{w^6}{6}.$$
Valóban: ha $u, v, w$ közül bármelyik $0$, akkor a bal oldal $0 \le \text{jobb oldal}$; ha pedig $u, v, w > 0$, akkor az $x \mapsto \log x$ függvény konkávitása (vagy $\log''(x) = -\frac{1}{x^2} < 0$) miatt a $\frac{1}{2}, \frac{1}{3}, \frac{1}{6}$ súlyokkal alkalmazott **Jensen-egyenlőtlenség** szerint:
$$\log(uvw) = \frac{1}{2}\log(u^2) + \frac{1}{3}\log(v^3) + \frac{1}{6}\log(w^6) \le \log\!\left(\frac{u^2}{2} + \frac{v^3}{3} + \frac{w^6}{6}\right).$$
Mivel az exponenciális függvény szigorúan monoton nő, kapjuk a háromtényezős Young-egyenlőtlenséget.

Most normáljunk: legyen $u_k = \frac{a_k}{A}$, $v_k = \frac{b_k}{B}$, $w_k = \frac{c_k}{C}$ ($k = 1, \dots, n$). Ekkor $\sum_{k=1}^n u_k^2 = 1$, $\sum_{k=1}^n v_k^3 = 1$, $\sum_{k=1}^n w_k^6 = 1$. Alkalmazva az egyenlőtlenséget minden $k$-ra, és összegezve $k = 1$-től $n$-ig:
$$\frac{1}{ABC}\sum_{k=1}^n a_k b_k c_k = \sum_{k=1}^n u_k v_k w_k \le \frac{1}{2}\sum_{k=1}^n u_k^2 + \frac{1}{3}\sum_{k=1}^n v_k^3 + \frac{1}{6}\sum_{k=1}^n w_k^6 = \frac{1}{2} + \frac{1}{3} + \frac{1}{6} = 1.$$
Mindkét oldalt megszorozva a pozitív $ABC$-vel, pontosan a kívánt egyenlőtlenséget kapjuk! $\blacksquare$

**2. megoldás (a kéttényezős Hölder-egyenlőtlenség kétszeri alkalmazásával):**
1. Először a Cauchy–Bunyakovszkij–Schwarz-egyenlőtlenséggel ($p = 2, q = 2$) az $a_k$ és $(b_k c_k)$ sorozatokra:
   $$\sum_{k=1}^n a_k (b_k c_k) \le \left(\sum_{k=1}^n a_k^2\right)^{1/2} \left(\sum_{k=1}^n b_k^2 c_k^2\right)^{1/2}.$$
2. Másodszor alkalmazzuk a Hölder-egyenlőtlenséget a $b_k^2$ és $c_k^2$ sorozatokra a $p' = \frac{3}{2}$ és $q' = 3$ kitevőkkel (mivel $\frac{1}{3/2} + \frac{1}{3} = \frac{2}{3} + \frac{1}{3} = 1$):
   $$\sum_{k=1}^n b_k^2 c_k^2 \le \left(\sum_{k=1}^n (b_k^2)^{3/2}\right)^{2/3} \left(\sum_{k=1}^n (c_k^2)^3\right)^{1/3} = \left(\sum_{k=1}^n b_k^3\right)^{2/3} \left(\sum_{k=1}^n c_k^6\right)^{1/3}.$$
Vegyük az utóbbi egyenlőtlenség négyzetgyökét (az $(\cdot)^{1/2}$ szigorúan növekvő), és írjuk vissza az 1. becslésbe:
$$\sum_{k=1}^n a_k b_k c_k \le \left(\sum_{k=1}^n a_k^2\right)^{1/2} \left(\sum_{k=1}^n b_k^3\right)^{1/3} \left(\sum_{k=1}^n c_k^6\right)^{1/6}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — általánosított Hölder-egyenlőtlenség és egyenlőségi feltétel.**

Tetszőleges $m \in \mathbb{N}$ tényezőre, ha $p_1, \dots, p_m > 1$ úgy, hogy $\sum_{j=1}^m \frac{1}{p_j} = 1$, akkor nemnegatív sorozatokra:
$$\sum_{k=1}^n \prod_{j=1}^m x_{j,k} \le \prod_{j=1}^m \left(\sum_{k=1}^n x_{j,k}^{p_j}\right)^{1/p_j}.$$
A 1. bizonyítás szinte változatlanul működik az $m$-tagú Young-egyenlőtlenséggel, míg a 2. bizonyítás $m$ szerint teljes indukcióval is kiadja! Egyenlőség akkor áll fenn (ha egyik tényező sem $0$), ha az $(a_k^2)$, $(b_k^3)$ és $(c_k^6)$ vektorok páronként arányosak egymással.
:::

## Röpzhra

**Definíciók:** aszimptoták, differenciál, Taylor polinomok.

**Tételek:** L'Hospital szabály, Taylor-formula, lemma bizonyos Taylor sorfejtés konvergenciájáról, $e^x$, $\sin x$, $\cos x$ sorfejtései.

### Definíciók és tételek kidolgozása

#### Definíciók

- **Aszimptoták:**
  - *Ferde (speciálisan vízszintes) aszimptota:* Ha $\displaystyle\lim_{x \to +\infty}\big(f(x) - (ax + b)\big) = 0$ (ahol $a, b \in \mathbb{R}$), akkor az $y = ax + b$ egyenest az $f$ függvény **$+\infty$-beli aszimptotájának** nevezzük. (Hasonlóan a $-\infty$-ben; $a = 0$ esetén vízszintes aszimptota.)
  - *Függőleges aszimptota:* Az $x = c$ egyenes az $f$ **függőleges aszimptotája**, ha $\displaystyle\lim_{x \to c^-} |f(x)| = \infty$ vagy $\displaystyle\lim_{x \to c^+} |f(x)| = \infty$.
- **Differenciál:** Ha $f$ differenciálható az $a$ helyen, akkor az
  $$df(h) = f'(a) \cdot h \qquad (h \in \mathbb{R})$$
  lineáris függvényt az $f$ függvény $a$ pontbeli **differenciáljának** nevezzük. Ez a függvény megváltozásának lineáris főrésze ($f(a + h) - f(a) \approx f'(a)h$).
- **Taylor-polinomok:** Ha $f$ $n$-szer differenciálható az $a$ pontban, akkor az
  $$T_n(x) = f(a) + \frac{f'(a)}{1!}(x - a) + \frac{f''(a)}{2!}(x - a)^2 + \dots + \frac{f^{(n)}(a)}{n!}(x - a)^n = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x - a)^k$$
  polinomot az $f$ függvény $a$ körüli **$n$-edik Taylor-polinomjának** nevezzük. (Ez az egyetlen legfeljebb $n$-edfokú polinom, amelynek $a$-ban a $0, 1, \dots, n$-edik deriváltjai megegyeznek $f$ megfelelő deriváltjaival, illetve amelyre $\lim_{x\to a} \frac{f(x) - p(x)}{(x - a)^n} = 0$.)

#### Tételek

- **L'Hospital-szabály:**
  Legyen $f$ és $g$ differenciálható az $a$ egy $\dot{U}(a)$ pontozott környezetében, ahol $g \neq 0$ és $g' \neq 0$, továbbá teljesüljön az alábbiak közül valamelyik:
  1. $\displaystyle\lim_{x\to a} f(x) = \lim_{x\to a} g(x) = 0$ (a $\frac{0}{0}$ eset), vagy
  2. $\displaystyle\lim_{x\to a} |g(x)| = \infty$ (a $\frac{\ast}{\infty}$ eset).
  Ekkor, ha $\displaystyle\lim_{x\to a}\frac{f'(x)}{g'(x)} = A$, akkor $\displaystyle\lim_{x\to a}\frac{f(x)}{g(x)} = A$. (Érvényes mind a $15$ határérték-típusra: $a \in \{-\infty, c-0, c, c+0, +\infty\}$, $A \in \{-\infty, b \in \mathbb{R}, +\infty\}$.)
  *Bizonyítás (az $a+0$, $A = b \in \mathbb{R}$, $\frac{0}{0}$ esetre).* Legyen $\varepsilon > 0$. Létezik $\delta > 0$ úgy, hogy minden $t \in (a, a+\delta)$-ra $\left|\frac{f'(t)}{g'(t)} - b\right| < \frac{\varepsilon}{2}$. Legyen $a < y < x < a + \delta$. A Cauchy-féle középértéktétel szerint van $c \in (y, x)$, hogy
  $$\frac{f(x) - f(y)}{g(x) - g(y)} = \frac{f'(c)}{g'(c)} \in \left(b - \frac{\varepsilon}{2},\ b + \frac{\varepsilon}{2}\right).$$
  Rögzített $x$ mellett tartsunk $y \to a + 0$-hoz: mivel $f(y) \to 0$ és $g(y) \to 0$, a bal oldal $\frac{f(x)}{g(x)}$-hez tart, így $\frac{f(x)}{g(x)} \in \left[b - \frac{\varepsilon}{2}, b + \frac{\varepsilon}{2}\right]$ minden $x \in (a, a + \delta)$-ra, azaz $\frac{f(x)}{g(x)} \to b$. $\blacksquare$

- **Taylor-formula:**
  Tegyük fel, hogy $f$ $(n+1)$-szer differenciálható az $[a, x]$ (vagy $[x, a]$) intervallumon. Ekkor létezik $c$ az $a$ és $x$ közötti nyílt intervallumban úgy, hogy
  $$f(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x - a)^k + \frac{f^{(n+1)}(c)}{(n+1)!}(x - a)^{n+1} \qquad (\text{Lagrange-féle maradéktag}),$$
  továbbá létezik $d$ ugyanezen nyílt intervallumban úgy, hogy
  $$f(x) = \sum_{k=0}^{n} \frac{f^{(k)}(a)}{k!}(x - a)^k + \frac{f^{(n+1)}(d)}{n!}(x - d)^n (x - a) \qquad (\text{Cauchy-féle maradéktag}).$$
  *Bizonyítás (a Lagrange-féle maradéktagra, $a < x$ esetén).* Rögzített $x$ mellett tekintsük a $t \in [a, x]$ változójú
  $$R(t) = \sum_{k=0}^{n} \frac{f^{(k)}(t)}{k!}(x - t)^k - f(x)$$
  függvényt. Ekkor $R(x) = 0$ és $R(a) = T_n(x) - f(x)$. Deriválva $t$ szerint minden közbülső tag teleszkopikusan kiesik:
  $$R'(t) = \frac{f^{(n+1)}(t)}{n!}(x - t)^n.$$
  Legyen $h(t) = (x - t)^{n+1}$, ekkor $h(x) = 0$ és $h'(t) = -(n+1)(x - t)^n \neq 0$ ($t \in (a, x)$). A Cauchy-középértéktételt $R$-re és $h$-ra alkalmazva $[a, x]$-en létezik $c \in (a, x)$ úgy, hogy
  $$\frac{R(x) - R(a)}{h(x) - h(a)} = \frac{R'(c)}{h'(c)} \implies \frac{R(a)}{(x - a)^{n+1}} = -\frac{f^{(n+1)}(c)}{(n+1)!} \implies f(x) - T_n(x) = \frac{f^{(n+1)}(c)}{(n+1)!}(x - a)^{n+1}. \ \blacksquare$$

- **Lemma bizonyos Taylor-sorfejtés konvergenciájáról:**
  Legyen $a, x \in \mathbb{R}$, $I$ az $a$ és $x$ közötti zárt intervallum. Ha $f$ az $I$ minden pontjában akárhányszor differenciálható, és létezik $M \ge 0$, amelyre $|f^{(n)}(y)| \le M$ minden $y \in I$ és $n \in \mathbb{N}$ esetén, akkor
  $$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x - a)^n.$$
  *Bizonyítás.* A Taylor-formula szerint $|f(x) - T_n(x)| = \left|\frac{f^{(n+1)}(c_n)}{(n+1)!}(x - a)^{n+1}\right| \le M \frac{|x - a|^{n+1}}{(n+1)!}$. Mivel minden rögzített $k \in \mathbb{R}$-re $\lim_{n\to\infty} \frac{k^n}{n!} = 0$ (hiszen $n \ge 3$-ra $(n!)^2 = \prod_{j=1}^n j(n+1-j) > n^n$, így $n! > n^{n/2}$, amiből $\left|\frac{k^n}{n!}\right| < \left(\frac{|k|}{\sqrt{n}}\right)^n \to 0$), a maradéktag $0$-hoz tart, tehát $T_n(x) \to f(x)$. $\blacksquare$

- **Az $e^x$, $\sin x$ és $\cos x$ sorfejtései:**
  - *$e^x$:* Az $[0, x]$ (ill. $[x, 0]$) intervallumon $\left|(e^t)^{(n)}\right| = e^t \le \max(1, e^x) = M$, és $a = 0$-ban minden derivált $1$. A fenti lemma szerint minden $x \in \mathbb{R}$-re:
    $$e^x = \sum_{n=0}^{\infty} \frac{x^n}{n!} = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \dots$$
  - *$\sin x$ és $\cos x$:* Mivel valamennyi magasabb rendű deriváltjuk $\pm \sin t$ vagy $\pm \cos t$, ezért $|(\sin t)^{(n)}| \le 1$ és $|(\cos t)^{(n)}| \le 1$ minden $t \in \mathbb{R}$-re ($M = 1$). Az $a = 0$-beli deriváltértékeket ($\sin 0 = 0, \cos 0 = 1$) behelyettesítve minden $x \in \mathbb{R}$-re:
    $$\sin x = \sum_{n=0}^{\infty} \frac{(-1)^n x^{2n+1}}{(2n+1)!} = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \dots,$$
    $$\cos x = \sum_{n=0}^{\infty} \frac{(-1)^n x^{2n}}{(2n)!} = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \dots$$
