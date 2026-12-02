# Analízis 1 – 16. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Házi feladat (a 15. feladatlapról):** 155.

Alapfogalmak és tételek a feladatsorhoz:

- **Egyenlőtlenségek differenciálszámítással:** monotonitási lánc ($f_1', f_2' \ge 0$), $\log(1+x)$ és $\sin x$ polinomiális közelítései, $f' = f$ differenciálegyenlet.
- **Magasabb rendű deriváltak, konvexitás, inflexió:** $|x|^3$ deriválhatósági rendje, $\operatorname{tg} x$ konvexitási vizsgálata, szigorúan konvex függvény maximum-elve $[a, b]$-n.
- **Optimalizálás és csatolt sebességek:** zárt és nyílt intervallumos szélsőértékek, henger felszínminimuma ($m = 2r$), létra süllyedési sebessége, távolságminimum parabolán ($y = x^2/8$), $3-4-5$ háromszögbe írt téglalap, toronyba bevihető leghosszabb létra ($(h^{2/3}+d^{2/3})^{3/2}$).

## 162. feladat

Bizonyítsuk be, hogy

a) $\forall x \ge 0$-re $x - \dfrac{x^2}{2} \le \log(1 + x) \le x - \dfrac{x^2}{2} + \dfrac{x^3}{3}$;

b) $\forall x \ge 0$-re $x - \dfrac{x^3}{3!} \le \sin x \le x - \dfrac{x^3}{3!} + \dfrac{x^5}{5!}$.

**Megoldás.**

*(Itt $\log = \ln$.)* Mindkét részben a **monotonitási módszert** alkalmazzuk: egy $h(x) \ge 0$ egyenlőtlenséget úgy igazolunk $x \ge 0$-ra, hogy ellenőrizzük $h(0) = 0$-t, majd belátjuk, hogy $h'(x) \ge 0$ (vagy többszöri deriválással $h'' \ge 0$ és $h'(0) = 0$).

**a)** $x = 0$ esetén mindhárom kifejezés értéke $0$ ($0 \le \log 1 \le 0$), tehát egyenlőséggel teljesül.

1. *A bal oldali egyenlőtlenség:* legyen
   $$f_1(x) = \log(1 + x) - \left(x - \frac{x^2}{2}\right), \qquad x \ge 0.$$
   Ekkor $f_1 \in C[0, +\infty)$, differenciálható $[0, +\infty)$-en ($x = 0$-ban jobbról), és $f_1(0) = \log 1 - 0 = 0$. Deriváltja ($x \ge 0$-ra):
   $$f_1'(x) = \frac{1}{1 + x} - (1 - x) = \frac{1 - (1 - x)(1 + x)}{1 + x} = \frac{1 - (1 - x^2)}{1 + x} = \frac{x^2}{1 + x} \ge 0$$
   (és $x > 0$-ra szigorúan pozitív). A monotonitási tétel szerint $f_1$ szigorúan monoton nő $[0, +\infty)$-en, tehát $x \ge 0$-ra $f_1(x) \ge f_1(0) = 0$, azaz $x - \frac{x^2}{2} \le \log(1 + x)$.

2. *A jobb oldali egyenlőtlenség:* legyen
   $$f_2(x) = \left(x - \frac{x^2}{2} + \frac{x^3}{3}\right) - \log(1 + x), \qquad x \ge 0.$$
   Ekkor $f_2(0) = 0$, és deriváltja ($x \ge 0$-ra):
   $$f_2'(x) = 1 - x + x^2 - \frac{1}{1 + x} = \frac{(1 - x + x^2)(1 + x) - 1}{1 + x} = \frac{(1 + x^3) - 1}{1 + x} = \frac{x^3}{1 + x} \ge 0$$
   (és $x > 0$-ra $> 0$). Tehát $f_2$ is szigorúan monoton nő $[0, +\infty)$-en, így $f_2(x) \ge f_2(0) = 0$, vagyis $\log(1 + x) \le x - \frac{x^2}{2} + \frac{x^3}{3}$.

**b)** $x = 0$-ban ismét $0 \le 0 \le 0$ teljesül. Használjuk fel az alapvető becslést: minden $x \ge 0$-ra $\sin x \le x$, vagyis $h_0(x) = x - \sin x \ge 0$ (mert $h_0(0) = 0$ és $h_0'(x) = 1 - \cos x \ge 0$).

1. *A bal oldali egyenlőtlenség:* legyen
   $$g_1(x) = \sin x - \left(x - \frac{x^3}{6}\right), \qquad x \ge 0 \qquad (3! = 6).$$
   Számoljuk ki $g_1$-et és első két deriváltját a $0$-ban és $x \ge 0$-ra:
   $$g_1(0) = 0,$$
   $$g_1'(x) = \cos x - 1 + \frac{x^2}{2} \implies g_1'(0) = 1 - 1 + 0 = 0,$$
   $$g_1''(x) = -\sin x + x = x - \sin x = h_0(x) \ge 0 \qquad (\forall x \ge 0).$$
   Mivel $g_1''(x) \ge 0$ a $[0, +\infty)$ intervallumon, $g_1'$ monoton nő $[0, +\infty)$-en, így $g_1'(x) \ge g_1'(0) = 0$ minden $x \ge 0$-ra. Ebből viszont $g_1$ is monoton nő $[0, +\infty)$-en, tehát $g_1(x) \ge g_1(0) = 0$ minden $x \ge 0$-ra, vagyis $x - \frac{x^3}{3!} \le \sin x$.

2. *A jobb oldali egyenlőtlenség:* legyen
   $$g_2(x) = \left(x - \frac{x^3}{6} + \frac{x^5}{120}\right) - \sin x, \qquad x \ge 0 \qquad (5! = 120).$$
   Deriváljunk kétszer és használjuk az előző pont eredményét:
   $$g_2(0) = 0,$$
   $$g_2'(x) = 1 - \frac{x^2}{2} + \frac{x^4}{24} - \cos x \implies g_2'(0) = 1 - 1 = 0,$$
   $$g_2''(x) = -x + \frac{x^3}{6} + \sin x = \sin x - \left(x - \frac{x^3}{6}\right) = g_1(x) \ge 0 \qquad (\forall x \ge 0).$$
   Ugyanúgy, mint az előbb: $g_2'' \ge 0$ és $g_2'(0) = 0 \implies g_2'(x) \ge 0$ ($\forall x \ge 0$), majd $g_2' \ge 0$ és $g_2(0) = 0 \implies g_2(x) \ge 0$ ($\forall x \ge 0$), azaz $\sin x \le x - \frac{x^3}{3!} + \frac{x^5}{5!}$. $\blacksquare$

::: elmelet
**Elméleti háttér — Taylor-polinomok váltakozó előjelű közrefogása.**

Mind a $\log(1+x)$ (a $(0, 1]$-en), mind a $\sin x$ (egész $\mathbb{R}$-en) $0$ körüli Taylor-sora váltakozó előjelű:
$$\log(1+x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \dots, \qquad \sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \frac{x^7}{7!} + \dots$$
A feladat becslései azonban még a Taylor-sor konvergenciája *nélkül*, sőt $\log(1+x)$-re a Taylor-sor konvergencia-sugarán ($x = 1$) túl is — **minden $x \ge 0$-ra** — érvényesek maradnak! A deriválási lánc automatikusan adja a $T_{2m}(x) \le f(x) \le T_{2m+1}(x)$ alakú egyenlőtlenségek végtelen sorozatát.
:::

## 163. feladat

Tegyük föl, hogy $f$ differenciálható $\mathbb{R}$-en és $f' = f$. Mutassuk meg, hogy $\exists\, c \in \mathbb{R}$, hogy $f(x) = c e^x$.

**Megoldás.**

Tekintsük a következő segédfüggvényt az egész $\mathbb{R}$-en (kihasználva, hogy $e^x > 0$ sohasem nulla):
$$g(x) = f(x) \cdot e^{-x} = \frac{f(x)}{e^x}, \qquad x \in \mathbb{R}.$$
Mivel $f$ és $e^{-x}$ is differenciálható $\mathbb{R}$-en, $g$ is differenciálható $\mathbb{R}$-en. Számítsuk ki a deriváltját a szorzat- és a láncszabállyal (mivel $(e^{-x})' = -e^{-x}$):
$$g'(x) = f'(x)e^{-x} + f(x)(-e^{-x}) = \bigl(f'(x) - f(x)\bigr)e^{-x}.$$
A feltétel szerint $f'(x) = f(x)$ minden $x \in \mathbb{R}$-re, ezért $f'(x) - f(x) = 0$, így:
$$g'(x) = 0 \cdot e^{-x} = 0 \qquad (\forall x \in \mathbb{R}).$$

Mivel $\mathbb{R}$ összefüggő intervallum és $g' \equiv 0$ az egész $\mathbb{R}$-en, a Lagrange-féle középértéktétel következménye szerint $g$ **konstans** $\mathbb{R}$-en! *(Ellenőrzésképpen: tetszőleges $x \neq 0$-ra a $0$ és $x$ közötti intervallumon van $\xi$, hogy $\frac{g(x) - g(0)}{x - 0} = g'(\xi) = 0$, így $g(x) = g(0)$.)*

Legyen $c = g(0) = f(0) e^0 = f(0) \in \mathbb{R}$. Ekkor minden $x \in \mathbb{R}$-re:
$$\frac{f(x)}{e^x} = c \implies f(x) = c e^x. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — az $y' = ky$ differenciálegyenlet egyértelműsége.**

Ez az állítás az exponenciális függvény legfontosabb jellemzése: az $y' = y$ (általánosabban $y' = ky$, ahol $f(x)e^{-kx}$-et tekintünk) differenciálegyenlet **összes** megoldása a $c e^x$ (illetve $c e^{kx}$) alakú függvénycsalád, és a kezdeti feltétel ($f(0) = c$) egyértelműen rögzíti a megoldást. Az $e^{-x}$ „integráló tényezővel” való beszorzás az elsőrendű lineáris differenciálegyenletek megoldásának alaphúzása.
:::

## 164. feladat

Határozzuk meg egy henger alakú $4\text{ dl}$ térfogatú konzervdoboz optimális méreteit, ha szeretnénk a felhasznált fém mennyiségét (a henger felszínét) minimalizálni.

**Megoldás.**

Jelölje a zárt körhenger alapkörének sugarát $r > 0$, magasságát pedig $m > 0$ ($\text{cm}$-ben).
A térfogat:
$$V = 4\text{ dl} = 0{,}4\text{ dm}^3 = 400\text{ cm}^3.$$
A henger térfogatképlete $V = \pi r^2 m$, ahonnan a magasság kifejezhető $r$-rel:
$$m = \frac{V}{\pi r^2}.$$
A felhasznált lemez mennyisége a két alapkör és a palást összterülete (a teljes felszín):
$$A(r) = 2\pi r^2 + 2\pi r m = 2\pi r^2 + 2\pi r \cdot \frac{V}{\pi r^2} = 2\pi r^2 + \frac{2V}{r} \qquad \bigl(r \in (0, +\infty)\bigr).$$

1. **Minimumhely keresése $(0, +\infty)$-en:**
   Deriváljuk $A(r)$-et $r$ szerint:
   $$A'(r) = 4\pi r - \frac{2V}{r^2} = \frac{4\pi r^3 - 2V}{r^2}.$$
   A stacionárius pont ($A'(r) = 0$):
   $$4\pi r^3 - 2V = 0 \iff r^3 = \frac{V}{2\pi} \iff r_0 = \sqrt[3]{\frac{V}{2\pi}}.$$
2. **Globális minimum igazolása:**
   - *Előjelvizsgálattal:* $r \in (0, r_0)$ esetén $4\pi r^3 - 2V < 0 \implies A'(r) < 0$ ($A$ szigorúan fogy); $r \in (r_0, +\infty)$ esetén $A'(r) > 0$ ($A$ szigorúan nő).
   - *(Második deriválttal is: $A''(r) = 4\pi + \frac{4V}{r^3} > 0$ minden $r > 0$-ra, tehát $A$ szigorúan konvex $(0, +\infty)$-en.)*
   Így $r_0$ valóban az egyetlen, globális **abszolút minimumhely**.

3. **Az optimális magasság és számszerűsítés ($V = 400\text{ cm}^3$):**
   $$m_0 = \frac{V}{\pi r_0^2} = \frac{2\pi r_0^3}{\pi r_0^2} = 2r_0.$$
   Tehát az optimális konzervdoboz **magassága megegyezik az átmérőjével ($m_0 = 2r_0$)** — tengelymetszete négyzet!
   Numerikusan $V = 400\text{ cm}^3$-re:
   $$r_0 = \sqrt[3]{\frac{400}{2\pi}} = \sqrt[3]{\frac{200}{\pi}} \approx 3{,}9929\text{ cm} \approx 4{,}0\text{ cm},$$
   $$m_0 = 2r_0 \approx 7{,}9859\text{ cm} \approx 8{,}0\text{ cm}.$$
   *(A minimális felszín: $A_{\min} = 6\pi r_0^2 \approx 300{,}53\text{ cm}^2$.)*

**Válasz:** az optimális henger sugara $r = \sqrt[3]{\dfrac{200}{\pi}} \approx \mathbf{3{,}99\text{ cm}}$ (átmérője $\approx 7{,}99\text{ cm}$), magassága pedig $m = 2r \approx \mathbf{7{,}99\text{ cm}}$.

::: elmelet
**Elméleti háttér — deriválás nélküli megoldás (SZM–MM) és a gyakorlati szempont.**

A számtani–mértani közép egyenlőtlenségével három tagra bontva:
$$A(r) = 2\pi r^2 + \frac{V}{r} + \frac{V}{r} \ge 3\sqrt[3]{2\pi r^2 \cdot \frac{V}{r} \cdot \frac{V}{r}} = 3\sqrt[3]{2\pi V^2},$$
egyenlőség pontosan akkor áll fenn, ha $2\pi r^2 = \frac{V}{r} \iff m = 2r$. *(Érdekesség: ha felül nyitott hengert — pl. vödröt vagy poharat — minimalizálunk, akkor $A = \pi r^2 + \frac{2V}{r}$ esetén $m = r$ adódik; ha a peremek hegesztési hulladékát vagy a körök négyzetből való kivágását is számoljuk, a magasság kissé megnő — ezért magasabbak a valódi konzervdobozok a négyzetnél.)*
:::

## 165. feladat

Egy $6{,}5\text{ m}$ magas létrát a falnak támasztottunk. Ha a létra alját $0{,}25\,\dfrac{\text{m}}{\text{s}}$ sebességgel húzzuk el a faltól milyen gyorsan fog a létra teteje süllyedni akkor, amikor az alja $2{,}5\text{ m}$-nyire van a faltól?

**Megoldás.**

Jelölje $t$ az eltelt időt másodpercben, $x(t)$ a létra aljának faltól mért távolságát, $y(t)$ pedig a létra tetejének a talajtól mért magasságát méterben ($x(t), y(t) > 0$).

1. **Geometriai összefüggés:**
   A létra hossza állandó: $L = 6{,}5\text{ m}$. A fal, a talaj és a létra derékszögű háromszöget alkot, így a Pitagorasz-tétel szerint minden $t$ pillanatban:
   $$x(t)^2 + y(t)^2 = L^2 = 6{,}5^2 = 42{,}25.$$

2. **A vizsgált pillanat adatai:**
   Amikor $x(t_0) = 2{,}5\text{ m}$, akkor $y(t_0)$ értéke:
   $$y(t_0) = \sqrt{6{,}5^2 - 2{,}5^2} = \sqrt{(6{,}5 - 2{,}5)(6{,}5 + 2{,}5)} = \sqrt{4 \cdot 9} = \sqrt{36} = 6\text{ m}.$$
   Továbbá tudjuk, hogy a létra aljának távolodási sebessége ekkor $x'(t_0) = +0{,}25\,\frac{\text{m}}{\text{s}} = \frac{1}{4}\,\frac{\text{m}}{\text{s}}$.

3. **Implicit deriválás az idő szerint (láncszabály):**
   Deriváljuk az $x(t)^2 + y(t)^2 = L^2$ azonosság mindkét oldalát $t$ szerint (a jobb oldal konstans, deriváltja $0$):
   $$2x(t)x'(t) + 2y(t)y'(t) = 0 \implies y'(t) = -\frac{x(t)}{y(t)}\,x'(t).$$
   Helyettesítsük be a $t = t_0$ pillanat értékeit ($x = 2{,}5$, $y = 6$, $x' = \frac{1}{4}$):
   $$y'(t_0) = -\frac{2{,}5}{6} \cdot \frac{1}{4} = -\frac{5/2}{6} \cdot \frac{1}{4} = -\frac{5}{48}\,\frac{\text{m}}{\text{s}} \approx -0{,}1042\,\frac{\text{m}}{\text{s}}.$$

A negatív előjel azt mutatja, hogy $y(t)$ csökken (a létra teteje lefelé csúszik).

**Válasz:** a létra teteje pontosan **$\dfrac{5}{48}\,\dfrac{\text{m}}{\text{s}} \approx 0{,}104\,\dfrac{\text{m}}{\text{s}}$** ($\approx 10{,}4\,\frac{\text{cm}}{\text{s}}$) sebességgel süllyed.

::: elmelet
**Elméleti háttér — csatolt sebességek (related rates).**

Ha két időben változó mennyiség ($x(t)$ és $y(t)$) között egy $F(x(t), y(t)) = C$ egyenlet áll fenn, akkor $t$ szerinti deriválással a láncszabály közvetlenül összeköti $x'(t)$-t és $y'(t)$-t anélkül, hogy $x(t)$-t időfüggvényként ismernünk kellene. Érdekes fizikai megfigyelés: amint $y \to 0^+$, a $|y'| = \frac{x}{y} x'$ modellbeli süllyedési sebesség $+\infty$-hez tartana — a valóságban egy bizonyos sebességnél a létra teteje elválik a faltól!
:::

## 166. feladat

Tegyük fel, hogy $f$ folytonos és szigorúan konvex $[a, b]$-n. Hol veszi fel $[a, b]$-n a maximumát?

**Megoldás.**

1. **A maximum létezése:**
   Mivel $f \in C[a, b]$, a **Weierstrass-tétel** szerint $f$ biztosan felveszi a maximumát az $[a, b]$ korlátos, zárt intervallum legalább egy pontjában.

2. **Belső pont nem lehet maximumhely:**
   Legyen $x \in (a, b)$ tetszőleges belső pont. Ekkor $x$ felírható a két végpont szigorú konvex kombinációjaként:
   $$x = (1 - \lambda)a + \lambda b, \qquad \text{ahol } \lambda = \frac{x - a}{b - a} \in (0, 1).$$
   Mivel $f$ **szigorúan konvex** $[a, b]$-n és $a \neq b$, $\lambda \in (0, 1)$, a szigorú konvexitás definíciója szerint:
   $$f(x) < (1 - \lambda)f(a) + \lambda f(b).$$
   Mivel $(1 - \lambda) > 0$, $\lambda > 0$ és $(1 - \lambda) + \lambda = 1$, a súlyozott átlag nem haladhatja meg a két szám maximumát:
   $$(1 - \lambda)f(a) + \lambda f(b) \le (1 - \lambda)\max\bigl\{f(a), f(b)\bigr\} + \lambda\max\bigl\{f(a), f(b)\bigr\} = \max\bigl\{f(a), f(b)\bigr\}.$$
   Összevetve minden belső $x \in (a, b)$ pontra szigorúan teljesül:
   $$f(x) < \max\bigl\{f(a), f(b)\bigr\}.$$
   Ezért egyetlen belső $x \in (a, b)$ pontban sem vehető fel a maximum!

3. **Következtetés a végpontokra:**
   A maximum szükségképpen kizárólag a végpontokban vétetik fel:
   - ha $f(a) > f(b)$, akkor kizárólag $x = a$-ban;
   - ha $f(b) > f(a)$, akkor kizárólag $x = b$-ben;
   - ha $f(a) = f(b)$, akkor pontosan mindkét végpontban ($x = a$ és $x = b$).

**Válasz:** $f$ kizárólag az intervallum **végpontjában (vagy mindkét végpontjában, ha $f(a) = f(b)$)** veszi fel a maximumát, és értéke $\max\{f(a), f(b)\}$.

::: elmelet
**Elméleti háttér — mi kell pontosan a végponti maximumhoz?**

Észrevehető, hogy a belső egyenlőtlenséghez valójában a **folytonosságra sem volt szükség** a maximum helyének kizárásához (a $[a, b]$ intervallumon minden konvex függvény a végpontokon már nagyobb vagy egyenlő minden belső értéknél, szigorú konvexitásnál pedig szigorúan nagyobb!) — a Weierstrass-tétel / folytonosság csupán kényelmesen garantálja a maximum létezését (bár ha az egyik végpont felfelé ugrik, szigorú konvexitás mellett amúgy is az a maximum!). Ha csak (nem szigorúan) konvex $f$-et veszünk, akkor konstans függvény esetén belső pontban is felvehető a maximum, de *kizárólag* akkor, ha az egész $[a, b]$-n konstans, tehát végpontban akkor is felveszi.
:::

## 167. feladat

Legyen $f(x) = |x|^3$, $f^{(2)}(x) = ?$; $f^{(3)}(x) = ?$

**Megoldás.**

Írjuk fel $f$-et esetszétválasztással ($|x| = x$ ha $x \ge 0$, és $-x$ ha $x < 0$):
$$f(x) = \begin{cases} x^3, & \text{ha } x \ge 0, \\ -x^3, & \text{ha } x < 0. \end{cases}$$

1. **Az első derivált ($f'$):**
   - $x > 0$-ra (nyílt környezetben $x^3$): $f'(x) = 3x^2$.
   - $x < 0$-ra (nyílt környezetben $-x^3$): $f'(x) = -3x^2$.
   - $x = 0$-ban a definícióból:
     $$f'(0) = \lim_{h \to 0} \frac{|h|^3 - 0}{h} = \lim_{h \to 0} \operatorname{sgn}(h) h^2 = 0$$
     (mert $\left|\frac{|h|^3}{h}\right| = h^2 \to 0$).
   Tehát $f'(x) = 3x|x| = \begin{cases} 3x^2, & x \ge 0, \\ -3x^2, & x < 0 \end{cases}$ az egész $\mathbb{R}$-en.

2. **A második derivált ($f'' = f^{(2)}$):**
   - $x > 0$-ra: $f''(x) = (3x^2)' = 6x$.
   - $x < 0$-ra: $f''(x) = (-3x^2)' = -6x$.
   - $x = 0$-ban vizsgáljuk a két féloldali differenciahányadost:
     $$\lim_{h \to 0 + 0} \frac{f'(h) - f'(0)}{h} = \lim_{h \to 0 + 0} \frac{3h^2 - 0}{h} = \lim_{h \to 0 + 0} (3h) = 0,$$
     $$\lim_{h \to 0 - 0} \frac{f'(h) - f'(0)}{h} = \lim_{h \to 0 - 0} \frac{-3h^2 - 0}{h} = \lim_{h \to 0 - 0} (-3h) = 0.$$
     A két féloldali derivált megegyezik ($0 = 0$), tehát létezik $f''(0) = 0$!
   Tehát a második derivált is az egész $\mathbb{R}$-en értelmezett:
   $$f^{(2)}(x) = \mathbf{6|x|} = \begin{cases} 6x, & x \ge 0, \\ -6x, & x < 0. \end{cases}$$

3. **A harmadik derivált ($f''' = f^{(3)}$):**
   - $x > 0$-ra: $f'''(x) = (6x)' = 6$.
   - $x < 0$-ra: $f'''(x) = (-6x)' = -6$.
   - $x = 0$-ban a féloldali differenciahányadosok:
     $$\lim_{h \to 0 + 0} \frac{f''(h) - f''(0)}{h} = \lim_{h \to 0 + 0} \frac{6h}{h} = 6, \qquad \lim_{h \to 0 - 0} \frac{f''(h) - f''(0)}{h} = \lim_{h \to 0 - 0} \frac{-6h}{h} = -6.$$
     Mivel $6 \neq -6$, a $0$-ban **nem létezik** $f^{(3)}(0)$!
   Tehát:
   $$f^{(3)}(x) = \mathbf{6\operatorname{sgn}(x)} = \begin{cases} 6, & x > 0, \\ -6, & x < 0, \end{cases} \qquad D\bigl(f^{(3)}\bigr) = \mathbb{R} \setminus \{0\}.$$

::: elmelet
**Elméleti háttér — a simasági osztály ($C^k$) fogalma.**

Általánosan tetszőleges $k \in \mathbb{N}$-re az $f(x) = |x|^k$ (vagy páratlan $k = 2m + 1$ esetén: páros $k$-ra $|x|^{2m} = x^{2m}$ polinom!) függvény pontosan $(2m)$-szer differenciálható folytonosan az origóban ($f \in C^{2m}(\mathbb{R})$), a $(2m+1)$-edik derivált azonban $0$-ban ugrik, így ott már nem létezik. (Ugyanígy pl. $x^3$-mal szorozva függvényeket „simíthatjuk” őket adott rendig, ami a spline-interpoláció alapja.)
:::

## 168. feladat

Vizsgáljuk meg konvexitás szempontjából a $\operatorname{tg} x$ függvényt.

**Megoldás.**

A $f(x) = \operatorname{tg} x = \frac{\sin x}{\cos x}$ függvény értelmezési tartománya:
$$D(f) = \mathbb{R} \setminus \left\{\frac{\pi}{2} + k\pi : k \in \mathbb{Z}\right\} = \bigcup_{k \in \mathbb{Z}} \left(k\pi - \frac{\pi}{2},\ k\pi + \frac{\pi}{2}\right).$$
Mivel a konvexitás kizárólag *összefüggő intervallumon* értelmezhető, és $\operatorname{tg}$ $\pi$-periodikus, elég az alapintervallumon, az $I_0 = \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ szakaszon megvizsgálni, majd $\pi$-periodikusan eltolni!

Számoljuk ki az első és második deriváltat $D(f)$-en:
$$f'(x) = \frac{1}{\cos^2 x} = (\cos x)^{-2},$$
$$f''(x) = -2(\cos x)^{-3} \cdot (-\sin x) = \frac{2\sin x}{\cos^3 x}.$$

Vizsgáljuk $f''(x)$ előjelét az $I_0 = \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ intervallumon! Itt végig $\cos x > 0$, tehát $\cos^3 x > 0$, vagyis $f''(x)$ előjele pontosan $\sin x$ előjelével egyezik meg:
- Ha $x \in \left(-\frac{\pi}{2}, 0\right)$: $\sin x < 0 \implies f''(x) < 0$. Mivel $f$ folytonos a $\left(-\frac{\pi}{2}, 0\right]$ intervallumon, itt **szigorúan konkáv**.
- Ha $x \in \left(0, \frac{\pi}{2}\right)$: $\sin x > 0 \implies f''(x) > 0$. Mivel $f$ folytonos a $\left[0, \frac{\pi}{2}\right)$ intervallumon, itt **szigorúan konvex**.
- Az $x = 0$ pontban: létezik $f'(0) = 1$, és balról szigorúan konkáv, jobbról szigorúan konvex (a $f''$ előjelet vált), tehát $x = 0$ **inflexiós hely** (az $(0, 0)$ inflexiós ponttal, érintője $y = x$).

**Összegzés a $\pi$-periodicitás felhasználásával ($k \in \mathbb{Z}$):**
- **Szigorúan konkáv** minden $\left(k\pi - \frac{\pi}{2},\ k\pi\right]$ intervallumon;
- **Szigorúan konvex** minden $\left[k\pi,\ k\pi + \frac{\pi}{2}\right)$ intervallumon;
- **Inflexiós pontjai:** az $(k\pi, 0)$ pontok ($k \in \mathbb{Z}$).

::: elmelet
**Elméleti háttér — az inflexiós helyek érintői és az értelmezési tartomány darabjai.**

*(Vigyázat!)* Az $x = \frac{\pi}{2} + k\pi$ aszimptoták két oldalán a függvény előjele $+\infty$-ből $-\infty$-be ugrik, és nem is értelmezett a pontban — így ott természetesen nincs sem konvexitás a két darabon átnyúlva, sem inflexiós pont! Csak az összefüggő $\left(k\pi - \frac{\pi}{2}, k\pi + \frac{\pi}{2}\right)$ intervallumokon belül van értelme a konvexitásnak. A $(0, 0)$ inflexiós pontban az érintő $y = x$, ahonnan adódik a jól ismert $\operatorname{tg} x > x$ ($x \in (0, \frac{\pi}{2})$) és $\operatorname{tg} x < x$ ($x \in (-\frac{\pi}{2}, 0)$) egyenlőtlenség is!
:::

## 169. feladat

Határozzuk meg az alábbi függvények abszolút szélsőértékeit a megadott intervallumokon:

a) $x + e^{-x}$, $[-2, 2]$; b) $x - \operatorname{arctg} x$, $[-1, 1]$; c) $x \cdot \log x$, $(0, \infty)$.

**Megoldás.**

**a) $f(x) = x + e^{-x}$ a $[-2, 2]$ zárt intervallumon:**
- Mivel $f \in C[-2, 2]$ (Weierstrass-tétel), biztosan van abszolút minimuma és maximuma $[-2, 2]$-n.
- *Derivált és stacionárius pontok:*
  $$f'(x) = 1 - e^{-x} = 0 \iff e^{-x} = 1 \iff x = 0 \in (-2, 2).$$
  Ellenőrzésképpen $f''(x) = e^{-x} > 0$ minden $x$-re (szigorúan konvex, sőt $f'(x) < 0$ ha $x < 0$, és $f'(x) > 0$ ha $x > 0$), így $x = 0$ lokális minimumhely.
- *A jelölt pontok (belső stacionárius pont + végpontok) kiértékelése:*
  - $f(0) = 0 + e^0 = 1$,
  - $f(-2) = -2 + e^2 \approx -2 + 7{,}3891 = 5{,}3891$,
  - $f(2) = 2 + e^{-2} \approx 2 + 0{,}1353 = 2{,}1353$.
- *Összehasonlítás:* $e > 2{,}7 \implies e^2 > 7{,}29$, így $e^2 - 2 > 5{,}29 > 3 > 2 + e^{-2} > 1$ (mivel $e^{-2} < 1$).
- **Válasz a)-ra:** abszolút minimuma **$1$** (az $x = 0$ helyen), abszolút maximuma **$e^2 - 2$** (az $x = -2$ helyen).

**b) $f(x) = x - \operatorname{arctg} x$ a $[-1, 1]$ zárt intervallumon:**
- *Derivált:*
  $$f'(x) = 1 - \frac{1}{1 + x^2} = \frac{1 + x^2 - 1}{1 + x^2} = \frac{x^2}{1 + x^2}.$$
  Minden $x \in [-1, 1]$-re $f'(x) \ge 0$, és $f'(x) = 0$ csak az egyetlen $x = 0$ pontban teljesül!
- *Monotonitás:* mivel $f' > 0$ a $[-1, 0)$ és a $(0, 1]$ intervallumokon és $f$ folytonos a $0$-ban (vagy általánosan: $f' \ge 0$ és nem konstans egyetlen részintervallumon sem), $f$ **szigorúan monoton növekvő** a teljes $[-1, 1]$ intervallumon! *(Tehát $x = 0$-ban stacionárius ugyan a függvény, de NEM szélsőértékhely, hanem inflexiós pont!)*
- *Végpontok:*
  - $f(-1) = -1 - \operatorname{arctg}(-1) = -1 + \frac{\pi}{4} = \frac{\pi}{4} - 1 \approx -0{,}2146$,
  - $f(1) = 1 - \operatorname{arctg}(1) = 1 - \frac{\pi}{4} \approx 0{,}2146$.
- **Válasz b)-re:** abszolút minimuma **$\dfrac{\pi}{4} - 1$** (az $x = -1$ helyen), abszolút maximuma **$1 - \dfrac{\pi}{4}$** (az $x = 1$ helyen).

**c) $f(x) = x \cdot \log x$ a $(0, +\infty)$ nyílt félegyenesen:**
- Itt az intervallum nem zárt és nem korlátos, ezért a Weierstrass-tétel nem garantál automatikusan szélsőértéket — a függvény menetét végig kell követni!
- *Derivált és stacionárius pont ($x > 0$):*
  $$f'(x) = 1 \cdot \log x + x \cdot \frac{1}{x} = \log x + 1.$$
  $$f'(x) = 0 \iff \log x = -1 \iff x_0 = e^{-1} = \frac{1}{e} \in (0, +\infty).$$
- *Előjelvizsgálat (és második derivált):*
  - $x \in (0, \frac{1}{e})$ esetén $\log x < -1 \implies f'(x) < 0$ ($f$ szigorúan fogy);
  - $x \in (\frac{1}{e}, +\infty)$ esetén $\log x > -1 \implies f'(x) > 0$ ($f$ szigorúan nő).
  *(Továbbá $f''(x) = \frac{1}{x} > 0$, szigorúan konvex $(0, +\infty)$-en.)*
  Ezért $x_0 = \frac{1}{e}$ **globális abszolút minimumhely** $(0, +\infty)$-en, a minimális érték:
  $$f\!\left(\frac{1}{e}\right) = \frac{1}{e}\log\!\left(\frac{1}{e}\right) = -\frac{1}{e} \approx -0{,}3679.$$
- *Határviselkedés (van-e maximum?):*
  - $x \to +\infty$ esetén $x \to +\infty$ és $\log x \to +\infty$, tehát $\lim_{x \to +\infty} x\log x = +\infty$, vagyis $f$ felülről nem korlátos: **nincs abszolút maximuma**!
  - *(Megjegyzés a bal szélről: $\lim_{x \to 0+0} x \log x = 0$ — pl. $x = e^{-t}$, $t \to +\infty$-nel $-t e^{-t} \to 0$ vagy L'Hospital-szabállyal —, így a $(0, \frac{1}{e}]$ darabon $-\frac{1}{e} \le f(x) < 0$.)*
- **Válasz c)-re:** abszolút minimuma **$-\dfrac{1}{e}$** (az $x = \dfrac{1}{e}$ helyen), **abszolút maximuma nincs**.

::: elmelet
**Elméleti háttér — az abszolút szélsőérték-keresés lépései zárt vs. nyílt tartományon.**

- **Zárt $[a, b]$ intervallumon (a, b rész):** elég megtalálni az összes belső pontot, ahol $f'(x) = 0$ vagy $f'$ nem létezik, és ezekben + az $a, b$ végpontokban kiszámítani $f$ értékét: a legnagyobb az abszolút maximum, a legkisebb az abszolút minimum (Weierstrass miatt biztosan van mindkettő!). A b) feladat figyelmeztet: az $f'(x_0) = 0$ pont *önmagában* még nem garantál lokális szélsőértéket ($f'(x) = \frac{x^2}{1+x^2}$ nem vált előjelet $0$-ban)!
- **Nyílt/végtelen tartományon (c rész):** kötelező az $f'$ előjelének globális vizsgálata (vagy $f'' > 0$ szigorú konvexitás igazolása) és a határokban vett határértékek ellenőrzése.
:::

## 170. feladat

Határozzuk meg az $y = x^2/8$ parabolán a $(0, 6)$ ponthoz legközelebbi ponto(ka)t.

**Megoldás.**

A parabola egy tetszőleges pontjának koordinátái $P\left(x, \frac{x^2}{8}\right)$ ($x \in \mathbb{R}$). A $Q(0, 6)$ ponttól mért euklideszi távolsága:
$$d(x) = \sqrt{(x - 0)^2 + \left(\frac{x^2}{8} - 6\right)^2}.$$
Mivel $t \mapsto \sqrt{t}$ ($t \ge 0$) szigorúan monoton növekvő, a $d(x)$ távolság pontosan ugyanott veszi fel a minimumát, ahol a távolság négyzete:
$$D(x) = d(x)^2 = x^2 + \left(\frac{x^2}{8} - 6\right)^2 = x^2 + \frac{x^4}{64} - \frac{12x^2}{8} + 36 = \frac{x^4}{64} - \frac{1}{2}x^2 + 36.$$

1. **Helyettesítéses egyszerűsítés ($u = x^2 \ge 0$):**
   Mivel $D(x)$ páros függvény, vezessük be az $u = x^2 \in [0, +\infty)$ változót! Ekkor:
   $$g(u) = \frac{u^2}{64} - \frac{u}{2} + 36 \qquad (u \ge 0).$$
   Ez egy felfelé nyíló másodfokú függvény, amelynek deriváltja:
   $$g'(u) = \frac{2u}{64} - \frac{1}{2} = \frac{u}{32} - \frac{1}{2}.$$
   A stacionárius pont:
   $$g'(u) = 0 \iff \frac{u}{32} = \frac{1}{2} \iff u = 16.$$
   Mivel $u = 16 > 0$ és $g''(u) = \frac{1}{32} > 0$ (vagy teljes négyzetté alakítással: $g(u) = \frac{1}{64}(u - 16)^2 + 32 \ge 32$), az $u = 16$ helyen van $g$ globális minimuma $[0, +\infty)$-en, értéke pedig $g(16) = 32$.

2. **Visszatérés $x$-re és $y$-ra:**
   $$x^2 = 16 \iff x = -4 \quad \text{vagy} \quad x = 4.$$
   A hozzájuk tartozó $y$-koordináták: $y = \frac{(\pm 4)^2}{8} = \frac{16}{8} = 2$.
   *(Megjegyzés: közvetlenül $D'(x) = \frac{x^3}{16} - x = \frac{x(x^2 - 16)}{16} = 0$ is megadja $x = 0, \pm 4$-et; $x = 0$-nál $D(0) = 36$ **lokális maximum**, mert $D''(0) = -1 < 0$, míg $x = \pm 4$-nél $D(\pm 4) = 32$ a globális minimum!)*

A legközelebbi pontok távolsága $d_{\min} = \sqrt{32} = 4\sqrt{2} \approx 5{,}657 < 6 = d(0)$.

**Válasz:** a parabola $(0, 6)$ ponthoz legközelebbi pontjai a **$(-4, 2)$ és $(4, 2)$** pontok (távolságuk $4\sqrt{2}$).

::: elmelet
**Elméleti háttér — a távolságnégyzet trükkje és az érintő–normális merőlegessége.**

Két fontos tanulság:
1. Soha ne deriváljuk feleslegesen a négyzetgyököt, ha $\sqrt{D(x)}$-et kell minimalizálni ($D > 0$): a $D(x)$ négyzet minimalizálása pontosan ugyanazt a minimumhelyet adja, sokkal tisztább számolással!
2. Geometriailag a külső $Q(0, 6)$ pontból a parabolához húzott legrövidebb $QP$ szakasz mindig merőleges a parabola $P$-beli érintőjére (azaz $QP$ a parabola **normálisa** $P$-ben). Valóban: $P(4, 2)$-ben $y'(4) = \frac{4}{4} = 1$, míg $QP$ meredeksége $\frac{2 - 6}{4 - 0} = -1$, szorzatuk $-1$! Az $x = 0$ csúcspontban is merőleges a $QP_0$ szakasz az érintőre (az $y$-tengely merőleges az $x$-tengelyre), ott azonban lokális maximum van, mert a $Q(0, 6)$ pont a parabola $0$-beli görbületi sugaránál ($R_{\text{görb}} = 4$) távolabb fekszik a tengelyponttól!
:::

## 171. feladat

Egy $3 - 4 - 5$ oldalhosszúságú derékszögű háromszögbe írunk téglalapokat, úgy hogy egyik oldaluk a háromszög $5$ egység hosszúságú átfogóján van. Határozzuk meg ezen téglalapok közül a maximális területűt.

**Megoldás.**

1. **A háromszög magassága és a hasonlóság:**
   A háromszög befogói $a = 3$, $b = 4$, átfogója $c = 5$ (valóban $3^2 + 4^2 = 5^2$). A háromszög területe $T_\Delta = \frac{3 \cdot 4}{2} = 6$, így az átfogóhoz tartozó $m_c$ magasság:
   $$T_\Delta = \frac{c \cdot m_c}{2} \implies 6 = \frac{5 m_c}{2} \implies m_c = \frac{12}{5} = 2{,}4.$$

   Jelölje a beírt téglalap átfogón fekvő oldalát $x$, a rá merőleges (magasság irányú) oldalát pedig $y$ ($0 \le y \le m_c$). A téglalap átfogóval szemközti oldala párhuzamos az átfogóval, így a derékszögű csúcsnál egy az eredetihez **hasonló** kis háromszöget vág le, amelynek átfogója $x$ és átfogóhoz tartozó magassága $m_c - y$. A hasonlóság miatt az alapok és magasságok aránya egyenlő:
   $$\frac{x}{c} = \frac{m_c - y}{m_c} \implies x(y) = c\left(1 - \frac{y}{m_c}\right) = 5\left(1 - \frac{5}{12}y\right).$$

2. **A terület maximalizálása:**
   A téglalap területe $y$ függvényében:
   $$T(y) = x(y) \cdot y = 5y\left(1 - \frac{5}{12}y\right) = 5y - \frac{25}{12}y^2, \qquad y \in \left[0,\ \frac{12}{5}\right].$$
   *(Megengedhetjük a zárt $[0, \frac{12}{5}]$ intervallumot, mert a $0$ és $\frac{12}{5}$ végpontokban $T = 0$, ami biztosan nem lehet maximum.)*
   Deriváljunk $y$ szerint:
   $$T'(y) = 5 - \frac{25}{6}y = 0 \iff \frac{25}{6}y = 5 \iff y_0 = \frac{30}{25} = \frac{6}{5} = 1{,}2 \in \left(0,\ \frac{12}{5}\right).$$
   Mivel $T''(y) = -\frac{25}{6} < 0$ (lefelé nyíló parabola!), $y_0 = 1{,}2$ az egyetlen, globális maximumhely. Ekkor a másik oldal:
   $$x_0 = 5\left(1 - \frac{5}{12} \cdot \frac{6}{5}\right) = 5 \cdot \frac{1}{2} = \frac{5}{2} = 2{,}5,$$
   a maximális terület pedig:
   $$T_{\max} = x_0 \cdot y_0 = \frac{5}{2} \cdot \frac{6}{5} = \mathbf{3}.$$

**Válasz:** a maximális területű beírt téglalap területe **$3$** (éppen a háromszög területének fele), oldalai pedig **$2{,}5$** (az átfogón) és **$1{,}2$**.

::: elmelet
**Elméleti háttér — miért mindig pontosan $\frac{1}{2} T_\Delta$?**

Tetszőleges alapú ($c$) és magasságú ($m_c$) háromszögnél $T(y) = c y(1 - \frac{y}{m_c})$ egy olyan lefelé nyíló parabola, amelynek gyökei $0$ és $m_c$, így csúcspontja szimmetriából $y_0 = \frac{m_c}{2}$, amire $x_0 = \frac{c}{2}$ és $T_{\max} = \frac{c m_c}{4} = \frac{T_\Delta}{2}$! Érdemes megfigyelni, hogy e téglalap felső csúcsai a két befogó felezőpontjai. (Ha a téglalap két oldala a *két befogón* fekszik, ugyanez a $T_{\max} = \frac{T_\Delta}{2} = 3$ adódik $1{,}5 \times 2$ oldalakkal!)
:::

## 172. feladat

Milyen hosszú létrát vihetünk be egy toronyba a $h$ magasságú ajtón, ha az ajtóval szemközti fal az ajtótól $d$ távolságra van?

**Megoldás.**

*(Feltesszük, hogy a létra egyenes, vékony rúd, amelyet függőleges síkban mozgatunk a keresztmetszetben — az ajtó magassága $h > 0$, a fal távolsága az ajtótól $d > 0$.)*

1. **A geometriai modell és a célfüggvény:**
   Ahogy a létrát az ajtón áttolva felemeljük vagy döntjük a belső tér felé, minden egyes $\theta \in (0, \frac{\pi}{2})$ dőlésszögnél (a vízszintes talajhoz képest) a legszűkebb helyzetben a létra érintkezik a külső talajjal, az ajtó felső peremével és a szemközti belső fallal egyszerre.
   Az ajtó felső pereme két derékszögű háromszögre osztja ezt az átférő szakaszt:
   - a külső talaj és az ajtó teteje közötti rész átfogója egy $h$ függőleges befogójú, $\theta$ szögű háromszögnek, hossza $\dfrac{h}{\sin\theta}$;
   - az ajtó teteje és a szemközti fal közötti rész átfogója egy $d$ vízszintes befogójú, $\theta$ szögű háromszögnek, hossza $\dfrac{d}{\cos\theta}$.

   Így $\theta$ dőlésszög esetén a még átférő legnagyobb rúd-hosszúság:
   $$L(\theta) = \frac{h}{\sin\theta} + \frac{d}{\cos\theta}, \qquad \theta \in \left(0,\ \frac{\pi}{2}\right).$$
   Mivel a létra bevitele során a szög folytonosan végigfut egy kritikus tartományon (a vízszintes felől a függőlegesebb helyzet felé forgatva), **akkor és csak akkor fér be** egy $\ell$ hosszú létra, ha minden $\theta \in (0, \frac{\pi}{2})$ helyzetben $\ell \le L(\theta)$. Ezért a bevihető **leghosszabb** létra hossza pontosan az $L(\theta)$ függvény **minimuma**:
   $$\ell_{\max} = \min_{\theta \in (0, \pi/2)} L(\theta).$$

2. **Az $L(\theta)$ minimumának meghatározása:**
   Deriváljuk $L(\theta)$-t a $(0, \frac{\pi}{2})$ intervallumon:
   $$L'(\theta) = -\frac{h \cos\theta}{\sin^2\theta} + \frac{d \sin\theta}{\cos^2\theta} = \frac{d\sin^3\theta - h\cos^3\theta}{\sin^2\theta \cos^2\theta}.$$
   Mivel $\sin\theta > 0$ és $\cos\theta > 0$ a $(0, \frac{\pi}{2})$ intervallumon, $L'(\theta)$ előjele pontosan a számlálóéval egyezik meg; osszuk el a számlálót $\cos^3\theta > 0$-nal a könnyebb áttekintéshez:
   $$d\sin^3\theta - h\cos^3\theta = d\cos^3\theta\left(\operatorname{tg}^3\theta - \frac{h}{d}\right).$$
   Mivel $\operatorname{tg}\theta$ szigorúan monoton nő $(0, \frac{\pi}{2})$-en ($0$-tól $+\infty$-ig), pontosan egyetlen $\theta_0 \in (0, \frac{\pi}{2})$ szögben tűnik el a derivált:
   $$\operatorname{tg}^3\theta_0 = \frac{h}{d} \iff \operatorname{tg}\theta_0 = \left(\frac{h}{d}\right)^{1/3}.$$
   - Ha $0 < \theta < \theta_0$, akkor $\operatorname{tg}^3\theta < \frac{h}{d} \implies L'(\theta) < 0$ ($L$ szigorúan fogy);
   - Ha $\theta_0 < \theta < \frac{\pi}{2}$, akkor $\operatorname{tg}^3\theta > \frac{h}{d} \implies L'(\theta) > 0$ ($L$ szigorúan nő).
   Tehát $\theta_0$ valóban a függvény egyetlen, **globális minimumhelye** $(0, \frac{\pi}{2})$-en.

3. **A minimális $L(\theta_0)$ kiszámítása:**
   A $\operatorname{tg}\theta_0 = \frac{h^{1/3}}{d^{1/3}}$ értékhez tartozó $\sin\theta_0$ és $\cos\theta_0$ ($\theta_0 \in (0, \frac{\pi}{2})$ miatt mindkettő pozitív, pl. egy $h^{1/3}$ és $d^{1/3}$ befogójú derékszögű háromszögből, amelynek átfogója $\sqrt{h^{2/3} + d^{2/3}}$):
   $$\sin\theta_0 = \frac{h^{1/3}}{\sqrt{h^{2/3} + d^{2/3}}}, \qquad \cos\theta_0 = \frac{d^{1/3}}{\sqrt{h^{2/3} + d^{2/3}}}.$$
   Helyettesítsük be ezeket $L(\theta_0)$-ba:
   $$\begin{aligned}
   L(\theta_0) &= \frac{h}{\frac{h^{1/3}}{\sqrt{h^{2/3} + d^{2/3}}}} + \frac{d}{\frac{d^{1/3}}{\sqrt{h^{2/3} + d^{2/3}}}} \\
   &= h^{2/3}\sqrt{h^{2/3} + d^{2/3}} + d^{2/3}\sqrt{h^{2/3} + d^{2/3}} \\
   &= \bigl(h^{2/3} + d^{2/3}\bigr)\sqrt{h^{2/3} + d^{2/3}} = \bigl(h^{2/3} + d^{2/3}\bigr)^{3/2}.
   \end{aligned}$$

**Válasz:** a toronyba bevihető leghosszabb létra hossza
$$\mathbf{\left(h^{2/3} + d^{2/3}\right)^{3/2}} = \left(\sqrt[3]{h^2} + \sqrt[3]{d^2}\right)^{3/2}.$$

::: elmelet
**Elméleti háttér — a maximin elv (miért a *minimum* adja a *leghosszabb* létrát?) és az asztroid.**

*Szélsőérték-feladatok buktatója.* Amikor „maximális méretű átférő tárgyat” keresünk egy folyamat során, a tárgy minden pillanatban át kell férjen a keresztmetszeten: tehát a tárgy hossza nem lehet nagyobb a *legszűkebb* keresztmetszetnél ($\min_\theta L(\theta)$). Ez a mérnöki gyakorlatban is lépten-nyomon előforduló „szűk keresztmetszet” (minimax/maximin) elv! (Ha a torony belsejének magassága véges, vagy az ajtónak is van szélessége, a 3D-s változat még érdekesebb; pl. az ajtó $w$ szélességével a létra elfordítható a síkból, ami egy plusz tengely menti optimalizálást ad.)
*(Speciális eset ellenőrzése: $h = d$ esetén $(2h^{2/3})^{3/2} = 2\sqrt{2}\,h \approx 2{,}828\,h$, ami $\theta_0 = 45^\circ$-nál teljesül: $\frac{h}{\sqrt{2}/2} + \frac{h}{\sqrt{2}/2} = 2\sqrt{2}h$!)*
:::

## Röpzhra

**Definíciók:** $f''$, $f^{(k)}$, inflexiós hely.

**Tételek:** Elégs. felt. szig. lok. min./max-ra $f''$ segítségével; $(f + g)^{(n)}$, $(f \cdot g)^{(n)}$; konvexitás és $f'$, konvexitás és $f''$, Hölder egyenlőtlenség, konvexitás és érintők.

### Definíciók és tételek kidolgozása

#### Definíciók

- **Második derivált ($f''$):** Ha az $f'$ deriváltfüggvény differenciálható az $a \in D(f')$ pontban, akkor $(f')'(a)$-t az $f$ függvény $a$-beli **második deriváltjának** nevezzük; jelölése $f''(a)$ vagy $f^{(2)}(a)$.
- **$k$-adik derivált ($f^{(k)}$):** Teljes indukcióval: $f^{(0)} \stackrel{\text{def}}{=} f$. Ha $f^{(k-1)}$ differenciálható $a$-ban, akkor $(f^{(k-1)})'(a)$-t az $f$ függvény $a$-beli **$k$-adik deriváltjának** nevezzük, jele $f^{(k)}(a)$.
- **Inflexiós hely:** Az $a$ pont az $f$ függvény **inflexiós helye**, ha $f$-nek létezik (véges vagy végtelen) deriváltja $a$-ban, és létezik olyan $\delta > 0$, hogy $f$ konvex az $(a - \delta, a]$ intervallumon és konkáv az $[a, a + \delta)$ intervallumon, vagy fordítva (azaz a görbület jellege megváltozik az $a$ pontban).

#### Tételek

- **Elégséges feltétel szigorú lokális min./max-ra $f''$ segítségével:**
  Tegyük fel, hogy $f$ differenciálható az $a$ egy környezetében, létezik $f''(a)$, és $f'(a) = 0$.
  1. Ha $f''(a) > 0$, akkor $a$ szigorú lokális minimumhely.
  2. Ha $f''(a) < 0$, akkor $a$ szigorú lokális maximumhely.
  *Bizonyítás (az 1. állításra).* Mivel $f''(a) = (f')'(a) > 0$, az $f'$ függvény szigorúan lokálisan nő az $a$ pontban. Mivel $f'(a) = 0$, létezik $\delta > 0$, hogy:
  $$x \in (a - \delta, a) \implies f'(x) < f'(a) = 0,$$
  $$x \in (a, a + \delta) \implies f'(x) > f'(a) = 0.$$
  A monotonitási tétel szerint $f$ szigorúan monoton csökken az $(a - \delta, a]$ intervallumon, és szigorúan monoton nő az $[a, a + \delta)$ intervallumon. Ezért minden $x \in \dot{B}(a, \delta)$-ra $f(x) > f(a)$, vagyis $a$ szigorú lokális minimumhely.
- **$(f + g)^{(n)}$ és $(f \cdot g)^{(n)}$ (Leibniz-szabály):**
  Ha $f$ és $g$ $n$-szer differenciálható $a$-ban:
  1. $(f + g)^{(n)}(a) = f^{(n)}(a) + g^{(n)}(a)$.
  2. **Leibniz-szabály:** $(f \cdot g)^{(n)}(a) = \sum_{k=0}^n \binom{n}{k} f^{(k)}(a) g^{(n-k)}(a)$.
  *Bizonyítás (a Leibniz-szabályra, teljes indukcióval).* $n = 1$-re a szorzatszabály: $(fg)' = f'g + fg'$. Tegyük fel, hogy $n$-re igaz. Ekkor:
  $$(fg)^{(n+1)} = \left(\sum_{k=0}^n \binom{n}{k} f^{(k)} g^{(n-k)}\right)' = \sum_{k=0}^n \binom{n}{k} \left(f^{(k+1)} g^{(n-k)} + f^{(k)} g^{(n-k+1)}\right).$$
  Az azonos $f^{(j)} g^{(n+1-j)}$ tagok együtthatója $\binom{n}{j-1} + \binom{n}{j} = \binom{n+1}{j}$ (Pascal-azonosság), így adódik a formula $(n + 1)$-re.
- **Konvexitás és $f'$:**
  Tegyük fel, hogy $f$ differenciálható az $I$ intervallumon.
  $f$ konvex $I$-n $\iff f'$ monoton növekvő $I$-n.
  $f$ szigorúan konvex $I$-n $\iff f'$ szigorúan monoton növekvő $I$-n.
  *Bizonyítás.*
  $(\Rightarrow)$ Ha $f$ konvex, tetszőleges $a < b$ esetén a húrmeredekségek monotonitásából $f'(a) \le \frac{f(b) - f(a)}{b - a} \le f'(b)$, így $f'(a) \le f'(b)$.
  $(\Leftarrow)$ Ha $f'$ monoton nő, és $a < x < b$, akkor a Lagrange-tétel szerint $\frac{f(x) - f(a)}{x - a} = f'(u) \le f'(v) = \frac{f(b) - f(x)}{b - x}$ ($u \in (a, x), v \in (x, b)$), amiből átrendezéssel $f(x) \le f(a) + \frac{f(b) - f(a)}{b - a}(x - a)$, ami a konvexitás.
- **Konvexitás és $f''$:**
  Tegyük fel, hogy $f$ kétszer differenciálható az $I$ intervallumon.
  $f$ konvex $I$-n $\iff f''(x) \ge 0$ minden $x \in I$-re.
  Ha $f''(x) > 0$ minden $x \in I$-re, akkor $f$ szigorúan konvex $I$-n.
  *Bizonyítás.* Az előző tétel és a derivált előjele és monotonitása közötti kapcsolat ($f'$ monoton nő $\iff (f')' = f'' \ge 0$) közvetlen következménye.
- **Hölder-egyenlőtlenség:**
  Ha $p, q > 1$, $\frac{1}{p} + \frac{1}{q} = 1$, és $a_k, b_k \ge 0$ ($k = 1, \dots, n$), akkor
  $$\sum_{k=1}^n a_k b_k \le \left(\sum_{k=1}^n a_k^p\right)^{1/p} \left(\sum_{k=1}^n b_k^q\right)^{1/q}.$$
  *Bizonyítás.* Az $\ln$ függvény szigorúan konkáv, így a Young-egyenlőtlenség érvényes ($a, b > 0$-ra $\ln(ab) = \frac{1}{p}\ln(a^p) + \frac{1}{q}\ln(b^q) \le \ln(\frac{a^p}{p} + \frac{b^q}{q})$, amiből): $ab \le \frac{a^p}{p} + \frac{b^q}{q}$.
  Legyen $A = \left(\sum a_k^p\right)^{1/p}$ és $B = \left(\sum b_k^q\right)^{1/q}$ (ha $A = 0$ vagy $B = 0$, az egyenlőtlenség triviális $0 \le 0$).
  Alkalmazzuk a Young-egyenlőtlenséget az $\frac{a_k}{A}$ és $\frac{b_k}{B}$ számokra:
  $$\frac{a_k b_k}{AB} \le \frac{1}{p} \frac{a_k^p}{A^p} + \frac{1}{q} \frac{b_k^q}{B^q}.$$
  Összegezve $k = 1$-től $n$-ig:
  $$\frac{\sum a_k b_k}{AB} \le \frac{1}{p} \frac{\sum a_k^p}{A^p} + \frac{1}{q} \frac{\sum b_k^q}{B^q} = \frac{1}{p} \cdot 1 + \frac{1}{q} \cdot 1 = \frac{1}{p} + \frac{1}{q} = 1.$$
  Mindkét oldalt megszorozva $AB$-vel, megkapjuk a tételt.
- **Konvexitás és érintők:**
  Ha $f$ differenciálható az $I$ intervallumon, akkor $f$ akkor és csak akkor konvex $I$-n, ha minden érintője a grafikon alatt halad:
  $$f(x) \ge f(a) + f'(a)(x - a) \qquad \forall a, x \in I.$$
  *Bizonyítás.* A konvexitás miatt $a < x$-re $\frac{f(x) - f(a)}{x - a} \ge f'(a)$, megszorozva a pozitív $(x - a)$-val kapjuk az egyenlőtlenséget. Ha $x < a$, akkor $\frac{f(a) - f(x)}{a - x} \le f'(a)$, megszorozva $(a - x)$-szel: $f(a) - f(x) \le f'(a)(a - x) \iff f(x) \ge f(a) + f'(a)(x - a)$.
  Megfordítva, ha az egyenlőtlenség teljesül, akkor $a < b$-re $f'(a) \le \frac{f(b) - f(a)}{b - a} \le f'(b)$, így $f'$ monoton nő, tehát $f$ konvex.

*(Ábrák a lap alján: balra létra bevitele $h$ magasságú ajtón a faltól $d$ távolságra [172. feladat]; középen $3-4-5$ derékszögű háromszög átfogójára támaszkodó beírt téglalap [171. feladat]; jobbra a $\sin x$ függvény és Taylor-polinomjai: $x - x^3/3!$ és $x - x^3/3! + x^5/5!$ [162. b) feladat].)*
