# Analízis 1 – 15. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

Alapfogalmak és tételek a feladatsorhoz:

- **Implicit és inverz differenciálás, geometriai alkalmazások:** ortogonális görbeseregek ($x^2 - y^2 = a$ és $xy = b$), páros függvény deriváltjának paritása, parabola optikai fókuszáló tulajdonsága, inverz deriváltja konkrét pontban ($x^x$).
- **Középértéktételek és következményeik:** Rolle-tétel (gyökök számának felső becslése), Lagrange-féle középértéktétel (Lipschitz-tulajdonság $\operatorname{arctg}$-re, egyenlőtlenség-bizonyítás $f'\ge g'$-ből), Cauchy-féle középértéktétel teljes bizonyítása.
- **Deriváltfüggvények tulajdonságai és szélsőérték-számítás:** a derivált Baire 1 tulajdonsága, $x^m(1-x)^n$ abszolút szélsőértékei $[0, 1]$-en.

## 152. feladat

Bizonyítsuk be, hogy az $x^2 - y^2 = a$ és az $xy = b$ görbék merőlegesen metszik egymást!

**Megoldás.**

Legyen $(x_0, y_0) \in \mathbb{R}^2$ a két görbe egy tetszőleges közös pontja, tehát $x_0^2 - y_0^2 = a$ és $x_0 y_0 = b$. Két görbe pontosan akkor metszi egymást merőlegesen ebben a pontban, ha az ott húzott érintőik merőlegesek egymásra.

**1. eset: $b \neq 0$ (általános eset — hiperbolák metszése):**
Mivel $x_0 y_0 = b \neq 0$, egyik koordináta sem nulla: $x_0 \neq 0$ és $y_0 \neq 0$. Emiatt $(x_0, y_0)$ egy kis környezetében mindkét görbe lokálisan kifejezhető egy differenciálható $y = y(x)$ függvény alakjában:
- Az $xy = b$ görbe $x_0$ közelében az $y_2(x) = \frac{b}{x}$ függvény grafikonja, amelynek érintőmeredeksége $x_0$-ban:
  $$y_2'(x_0) = -\frac{b}{x_0^2} = -\frac{x_0 y_0}{x_0^2} = -\frac{y_0}{x_0}.$$
  *(Implicit deriválással ugyanez: $(xy)' = y + x y' = 0 \implies y_2' = -\frac{y_0}{x_0}$.)*
- Az $x^2 - y^2 = a$ görbe $(x_0, y_0)$ közelében — mivel $y_0 \neq 0$, és $x_0^2 - a = y_0^2 > 0$ — az $y_1(x) = \operatorname{sgn}(y_0)\sqrt{x^2 - a}$ függvény grafikonja, amely differenciálható $x_0$-ban:
  $$y_1'(x_0) = \operatorname{sgn}(y_0) \frac{2x_0}{2\sqrt{x_0^2 - a}} = \frac{x_0}{\operatorname{sgn}(y_0)|y_0|} = \frac{x_0}{y_0}.$$
  *(Implicit deriválással ugyanez: $2x - 2y y' = 0 \implies y_1' = \frac{x_0}{y_0}$.)*

Számítsuk ki a két érintő meredekségének szorzatát:
$$y_1'(x_0) \cdot y_2'(x_0) = \frac{x_0}{y_0} \cdot \left(-\frac{y_0}{x_0}\right) = -1.$$
Mivel két egyenes meredekségeinek szorzata $-1$, az érintők merőlegesek egymásra!

**2. eset: $b = 0$ (a koordinátatengelyek és a hiperbolák metszése):**
Ha $b = 0$, akkor az $xy = 0$ egyenlet a koordinátatengelyek uniója ($x = 0$ vagy $y = 0$).
- Ha $a > 0$: az $x^2 - y^2 = a$ egyenletből $y = 0$ esetén $x = \pm\sqrt{a}$ (a két tengelypont). A $(\pm\sqrt{a}, 0)$ pontokban a hiperbola érintője függőleges (hiszen $x = \pm\sqrt{a + y^2}$ és $\frac{dx}{dy}\big|_{y=0} = 0$), míg az $y = 0$ egyenes ($x$-tengely) vízszintes — a két érintő tehát merőleges.
- Ha $a < 0$: $x = 0$ esetén $y = \pm\sqrt{-a}$. A $(0, \pm\sqrt{-a})$ pontokban a hiperbola érintője vízszintes ($y'_1(0) = 0$), az $x = 0$ ($y$-tengely) pedig függőleges — itt is merőlegesen metszik egymást!
- *(Ha $a = b = 0$: az $x^2 - y^2 = 0$ egyenlet az $y = \pm x$ két egyenes, amely az $x$- és $y$-tengelyeket az origóban $45^\circ$-os szögben metszi — a $(0, 0)$ szinguláris pontban egyik görbének sincs egyetlen érintője, így az állítás nyilván a $(a, b) \neq (0, 0)$ sima metszéspontokra vonatkozik.)* $\blacksquare$

::: elmelet
**Elméleti háttér — ortogonális trajektóriák és a komplex négyzetre emelés.**

*Miért merőleges ez a két hiperbolasereg?* Tekintsük a komplex síkon a $w = z^2$ függvényt ($z = x + iy$):
$$z^2 = (x + iy)^2 = (x^2 - y^2) + i(2xy).$$
Ennek valós része $u(x, y) = x^2 - y^2$, képzetes része $v(x, y) = 2xy$. A komplex analízis szerint egy szöghelyes (konform) leképezés valós és képzetes részének szintvonalai ($u = a$ és $v = 2b$) minden reguláris pontban merőlegesek egymásra, hiszen a szintvonalak normálvektorai $\nabla u = (2x, -2y)$ és $\nabla v = (2y, 2x)$, skaláris szorzatuk pedig $4xy - 4xy = 0$.
:::

## 153. feladat

Mutassuk meg, hogy ha $f : \mathbb{R} \to \mathbb{R}$ páros és differenciálható, akkor $f'$ páratlan.

**Megoldás.**

A feltétel szerint $f(-x) = f(x)$ minden $x \in \mathbb{R}$-re. Azt kell igazolnunk, hogy $f'(-x) = -f'(x)$ minden $x \in \mathbb{R}$-re.

**1. módszer (a láncszabály segítségével):**
Tekintsük a $g(x) = f(-x)$ függvényt ($\mathbb{R} \to \mathbb{R}$). Ez felírható $g = f \circ \varphi$ kompozícióként, ahol $\varphi(x) = -x$ mindenütt differenciálható és $\varphi'(x) = -1$. Mivel $f$ is differenciálható $\mathbb{R}$-en, a láncszabály szerint:
$$g'(x) = f'(\varphi(x)) \cdot \varphi'(x) = f'(-x) \cdot (-1) = -f'(-x).$$
Másrészt $f$ páros volta miatt $g(x) = f(x)$ minden $x \in \mathbb{R}$-re, tehát deriváltjaik is azonosak: $g'(x) = f'(x)$. Összevetve:
$$f'(x) = -f'(-x) \iff f'(-x) = -f'(x) \qquad \forall x \in \mathbb{R}.$$

**2. módszer (közvetlenül a derivált definíciójából):**
Legyen $x \in \mathbb{R}$ tetszőleges. A definíció szerint $-x$-ben:
$$f'(-x) = \lim_{h \to 0} \frac{f(-x + h) - f(-x)}{h}.$$
Használjuk fel $f$ párosságát mindkét tagra ($f(-x + h) = f(-(x - h)) = f(x - h)$ és $f(-x) = f(x)$):
$$f'(-x) = \lim_{h \to 0} \frac{f(x - h) - f(x)}{h}.$$
Alkalmazzuk a $k = -h$ helyettesítést ($h \to 0 \iff k \to 0$, és $h \neq 0 \iff k \neq 0$):
$$f'(-x) = \lim_{k \to 0} \frac{f(x + k) - f(x)}{-k} = -\lim_{k \to 0} \frac{f(x + k) - f(x)}{k} = -f'(x).$$
Mindkét módszerrel igazoltuk, hogy $f'$ páratlan. $\blacksquare$

::: elmelet
**Elméleti háttér — szimmetria és deriválás.**

*Geometriai kép.* Páros függvény grafikonja tengelyesen szimmetrikus az $y$-tengelyre: az $(-x, f(-x))$ pontbeli érintő az $(x, f(x))$ pontbeli érintő tükörképe, ezért meredeksége az ellentettje ($f'(-x) = -f'(x)$). Speciálisan $x = 0$-ra $f'(0) = -f'(0) \implies f'(0) = 0$: minden az origóban differenciálható páros függvénynek ott vízszintes érintője van (pl. $\cos x, x^2, x^4$).

Ugyanígy igazolható:
- *páratlan* differenciálható függvény deriváltja *páros*;
- *$p$-periodikus* differenciálható függvény deriváltja szintén *$p$-periodikus*.
:::

## 154. feladat

Elfogadva azt a tényt, hogy az $f(x) = x^x$ függvény szigorúan monoton $[1, \infty)$-ben határozzuk meg inverzének a deriváltját a $27$ pontban.

**Megoldás.**

Először írjuk át $f(x)$-et az exponenciális definícióval ($x \ge 1 > 0$):
$$f(x) = x^x = e^{x \log x}.$$
Mivel $x \mapsto x \log x$ folytonos és differenciálható $[1, +\infty)$-en ($1$-ben jobbról, $(1, +\infty)$-ben kétoldalúan), $f$ is folytonos és differenciálható. Számoljuk ki a deriváltját a lánc- és szorzatszabállyal:
$$f'(x) = e^{x \log x} \cdot (x \log x)' = x^x\left(1 \cdot \log x + x \cdot \frac{1}{x}\right) = x^x(\log x + 1).$$
*(Zárójelben ellenőrizhetjük is a szigorú monotonitást: $x \ge 1$-re $\log x \ge 0 \implies \log x + 1 \ge 1 > 0$, így $f'(x) \ge 1 > 0$, valóban szigorúan nő és $\lim_{x \to \infty} f(x) = +\infty$, tehát $R(f) = [1, +\infty)$.)*

1. **Az $f^{-1}(27)$ érték (az őskép) meghatározása:**
   Keresünk olyan $x_0 \in [1, +\infty)$ értéket, amelyre $f(x_0) = 27$. Kipróbálva az első néhány egészet:
   $$f(3) = 3^3 = 27.$$
   Mivel $f$ szigorúan monoton a $[1, +\infty)$ intervallumon, ezért injektív, így $x_0 = 3$ az **egyetlen** megoldás ($f^{-1}(27) = 3$).

2. **Az inverz deriváltjának kiszámítása:**
   Mivel $x_0 = 3 \in (1, +\infty)$ belső pont, és ott
   $$f'(3) = 3^3(\log 3 + 1) = 27(1 + \log 3) \neq 0,$$
   az **inverz függvény differenciálási szabálya** szerint $f^{-1}$ differenciálható a $27 = f(3)$ pontban, és:
   $$(f^{-1})'(27) = \frac{1}{f'\!\left(f^{-1}(27)\right)} = \frac{1}{f'(3)} = \mathbf{\frac{1}{27(1 + \log 3)}}.$$

::: elmelet
**Elméleti háttér — miért nem tudjuk képlettel felírni $f^{-1}$-et, mégis tudjuk a deriváltját?**

Az $x^x = y$ egyenlet $x$-re nem oldható meg elemi függvényekkel (a Lambert-féle $W$-függvény segítségével $x = \frac{\log y}{W(\log y)}$). Az inverz függvény deriválási szabályának óriási ereje abban áll, hogy **nincs szükségünk az $f^{-1}(y)$ explicit képletére** ahhoz, hogy $(f^{-1})'(y_0)$-t kiszámoljuk — elég egyetlen pontban ismerni az $x_0 = f^{-1}(y_0)$ értéket és $f'(x_0) \neq 0$-t!
:::

## 155. feladat

Mutassuk meg, hogy az $y = \frac{x^2}{4c}$ egyenletű parabola alakú tükör, az $y$-tengellyel párhuzamos egyeneseket a $(0, c)$ fókuszponton keresztül veri vissza. (ld. bal alsó ábra.)

**Megoldás.**

*(Tegyük fel, hogy $c > 0$; ha $c < 0$, a parabola lefelé nyílik és ugyanez szimmetriából adódik.)* Legyen $P\left(x_0, y_0\right) = \left(x_0, \frac{x_0^2}{4c}\right)$ a parabola tetszőleges pontja!

- **Speciális eset ($x_0 = 0$):** Ekkor $P = (0, 0)$ a parabola tengelypontja. Itt a parabola érintője vízszintes ($y'(0) = 0$), az $y$-tengellyel párhuzamosan lefelé érkező fénysugár pedig az $y$-tengelyen esik be merőlegesen az érintőre, így függőlegesen felfelé verődik vissza, áthaladva a $(0, c)$ fókuszponton.

- **Általános eset ($x_0 \neq 0$):** A parabola $y$-tengelyre való szimmetriája miatt feltehető, hogy $x_0 > 0$. A fizikai visszaverődési törvény szerint a fény beesési szöge megegyezik a visszaverődési szöggel (a beeső egyenes és az érintő által bezárt $\theta_1$ szög egyenlő a visszavert egyenes és az érintő által bezárt $\theta_2$ szöggel). Mutassuk meg, hogy a $P$ pontba függőlegesen érkező sugár és az érintő $\theta_1$ hegyesszöge megegyezik a $PF$ egyenes ($F(0, c)$) és az érintő $\theta_2$ hegyesszögével!

  1. **Az érintő meredeksége és a $\theta_1$ beesési szög:**
     Az $y = \frac{x^2}{4c}$ görbe deriváltja $y'(x) = \frac{2x}{4c} = \frac{x}{2c}$, így a $P$ pontbeli érintő meredeksége:
     $$m = y'(x_0) = \frac{x_0}{2c} > 0.$$
     Ha az érintő pozitív $x$-tengellyel bezárt hegyesszöge $\alpha \in (0, \frac{\pi}{2})$, akkor $\operatorname{tg}\alpha = m = \frac{x_0}{2c}$. Mivel a beeső sugár függőleges (a pozitív $y$-tengellyel párhuzamos), az érintővel bezárt $\theta_1$ szöge $\theta_1 = \frac{\pi}{2} - \alpha \in (0, \frac{\pi}{2})$, tehát:
     $$\operatorname{tg}\theta_1 = \operatorname{ctg}\alpha = \frac{1}{m} = \frac{2c}{x_0}.$$

  2. **A $PF$ egyenes meredeksége:**
     A $P\left(x_0, \frac{x_0^2}{4c}\right)$ és $F(0, c)$ pontokat összekötő egyenes meredeksége ($x_0 \neq 0$):
     $$m_{PF} = \frac{y_0 - c}{x_0 - 0} = \frac{\frac{x_0^2}{4c} - c}{x_0} = \frac{x_0^2 - 4c^2}{4cx_0}.$$

  3. **Az érintő és a $PF$ egyenes $\theta_2$ szöge:**
     Számítsuk ki a két egyenes szögének tangensét (először az előjeles $\frac{m - m_{PF}}{1 + m m_{PF}}$ kifejezést vizsgálva):
     - A számláló:
       $$m - m_{PF} = \frac{x_0}{2c} - \frac{x_0^2 - 4c^2}{4cx_0} = \frac{2x_0^2 - (x_0^2 - 4c^2)}{4cx_0} = \frac{x_0^2 + 4c^2}{4cx_0} > 0.$$
     - A nevező:
       $$1 + m \cdot m_{PF} = 1 + \frac{x_0}{2c} \cdot \frac{x_0^2 - 4c^2}{4cx_0} = 1 + \frac{x_0^2 - 4c^2}{8c^2} = \frac{8c^2 + x_0^2 - 4c^2}{8c^2} = \frac{x_0^2 + 4c^2}{8c^2} > 0.$$
     Mivel mindkettő szigorúan pozitív, a két egyenes nem merőleges, és hegyesszögük tangense:
     $$\operatorname{tg}\theta_2 = \left|\frac{m - m_{PF}}{1 + m m_{PF}}\right| = \frac{\dfrac{x_0^2 + 4c^2}{4cx_0}}{\dfrac{x_0^2 + 4c^2}{8c^2}} = \frac{8c^2}{4cx_0} = \frac{2c}{x_0}.$$

  Összevetve: $\operatorname{tg}\theta_1 = \operatorname{tg}\theta_2 = \frac{2c}{x_0}$ ($\theta_1, \theta_2 \in (0, \frac{\pi}{2})$), tehát $\theta_1 = \theta_2$. A $P$-ben az érintőre nézve a beeső sugárral egyező szöget bezáró két egyenes közül az egyik maga a beeső egyenes (függőleges), a másik pedig a visszavert sugár — azaz a visszavert fénysugár éppen a $PF$ egyenes mentén, tehát a $(0, c)$ fókuszponton keresztül halad! $\blacksquare$

::: elmelet
**Elméleti háttér — az egyenlő szárú háromszögös geometriai bizonyítás.**

A parabola érintője az $x_0$ pontban $y - \frac{x_0^2}{4c} = \frac{x_0}{2c}(x - x_0)$, amely az $y$-tengelyt ($x = 0$) a $Q\left(0, -\frac{x_0^2}{4c}\right)$ pontban metszi. Számoljuk ki a fókusz és $Q$, illetve a fókusz és $P$ távolságát!
- $FQ = c - \left(-\frac{x_0^2}{4c}\right) = c + \frac{x_0^2}{4c}$,
- $FP = \sqrt{x_0^2 + \left(\frac{x_0^2}{4c} - c\right)^2} = \sqrt{x_0^2 + \frac{x_0^4}{16c^2} - \frac{x_0^2}{2} + c^2} = \sqrt{\left(\frac{x_0^2}{4c} + c\right)^2} = c + \frac{x_0^2}{4c}$.
Tehát $FP = FQ$, vagyis $PFQ\triangle$ egyenlő szárú háromszög! Ezért $\sphericalangle(FP, PQ) = \sphericalangle(FQ, PQ)$, és mivel az $y$-tengellyel párhuzamos beeső sugár az $FQ$ egyenessel párhuzamos, váltószögekként azonnal adódik $\theta_1 = \theta_2$!
:::

## 156*. feladat

Tegyük fel, hogy $f$ differenciálható $\mathbb{R}$-en. Mutassuk meg, hogy ekkor létezik $g_n \in C(\mathbb{R})$, hogy $\forall x \in \mathbb{R}$-re $\lim_{n \to \infty} g_n(x) = f'(x)$. (Ezt hívják a derivált Baire 1 tulajdonságának.)

**Megoldás.**

Minden $n \in \mathbb{N}$ pozitív egészhez definiáljuk a $\frac{1}{n}$ lépésközű különbségi hányadost mint egy $x$-től függő függvényt:
$$g_n(x) = \frac{f\!\left(x + \dfrac{1}{n}\right) - f(x)}{\dfrac{1}{n}} = n\left(f\!\left(x + \frac{1}{n}\right) - f(x)\right), \qquad x \in \mathbb{R}.$$

Ellenőrizzük a két kívánt tulajdonságot:
1. **Minden $g_n$ folytonos $\mathbb{R}$-en ($g_n \in C(\mathbb{R})$):**
   Mivel $f$ differenciálható az egész $\mathbb{R}$-en, különösen folytonos is az egész $\mathbb{R}$-en ($f \in C(\mathbb{R})$). Az $x \mapsto x + \frac{1}{n}$ lineáris függvény folytonos, ezért a $x \mapsto f\left(x + \frac{1}{n}\right)$ kompozíció is folytonos $\mathbb{R}$-en. Így két folytonos függvény különbsége ($f(x + \frac{1}{n}) - f(x)$) és ennek $n$-szerese ($g_n$) szintén folytonos $\mathbb{R}$-en.

2. **Minden $x \in \mathbb{R}$-re $\lim_{n \to \infty} g_n(x) = f'(x)$:**
   Rögzítsünk egy tetszőleges $x \in \mathbb{R}$ pontot. Mivel $f$ differenciálható $x$-ben, definíció szerint létezik a véges
   $$\lim_{h \to 0} \frac{f(x + h) - f(x)}{h} = f'(x)$$
   határérték. A $h_n = \frac{1}{n}$ sorozat kielégíti, hogy $h_n \neq 0$ minden $n \in \mathbb{N}$-re és $\lim_{n \to \infty} h_n = 0$. Ezért a függvényhatárérték **Heine-féle átviteli elve** szerint:
   $$\lim_{n \to \infty} g_n(x) = \lim_{n \to \infty} \frac{f(x + h_n) - f(x)}{h_n} = f'(x).$$

Mivel ez minden $x \in \mathbb{R}$-re igaz, a $g_n \in C(\mathbb{R})$ függvénysorozat pontonként konvergál az $f'$ deriváltfüggvényhez. $\blacksquare$

::: elmelet
**Elméleti háttér — Baire-osztályok és a derivált lehetséges szakadásai.**

A függvények Baire-hierarchiájában a $0$-adik osztály a folytonos függvényeké ($\mathcal{B}_0 = C(\mathbb{R})$), az $1$-es osztály (**Baire 1**) pedig a folytonos függvények pontonkénti limeszei. Jóllehet egy deriváltfüggvény *nem feltétlenül folytonos* (pl. $x^2 \sin\frac{1}{x^2}$ a 143*. feladatból), a $156^*$. feladat bizonyítja, hogy minden deriváltfüggvény legalább Baire 1 osztályú. Baire nagy tétele szerint minden Baire 1 függvény folytonossági helyeinek halmaza sűrű (mégpedig maradékos / $G_\delta$) halmaz $\mathbb{R}$-ben — ez ismét megmutatja, hogy sem a Dirichlet-függvény, sem bármely sehol sem folytonos függvény nem lehet deriváltfüggvény!
:::

## 157. feladat

Bizonyítsuk be, hogy $|\operatorname{arctg} x - \operatorname{arctg} y| \le |x - y|$, teljesül $\forall x, y \in \mathbb{R}$-re.

**Megoldás.**

- Ha $x = y$, akkor mindkét oldal $0$, az egyenlőség ($0 \le 0$) nyilvánvalóan teljesül.
- Tegyük fel, hogy $x \neq y$. Az $x$ és $y$ közötti szimmetria miatt feltehető, hogy $x < y$.

Alkalmazzuk a **Lagrange-féle középértéktételt** az $f(t) = \operatorname{arctg} t$ függvényre a $[x, y]$ zárt intervallumon!
- $f \in C[x, y]$ (mindenütt folytonos $\mathbb{R}$-en) és differenciálható $(x, y)$-on (sőt az egész $\mathbb{R}$-en), deriváltja pedig:
  $$f'(t) = \frac{1}{1 + t^2}.$$
- A Lagrange-tétel szerint létezik olyan $c \in (x, y)$, amelyre
  $$\frac{f(y) - f(x)}{y - x} = f'(c), \qquad \text{azaz} \qquad \frac{\operatorname{arctg} y - \operatorname{arctg} x}{y - x} = \frac{1}{1 + c^2}.$$
Mivel $c^2 \ge 0$, ezért $1 + c^2 \ge 1 > 0$, tehát
$$0 < \frac{1}{1 + c^2} \le 1.$$
Szorozzuk meg mindkét oldalt a pozitív $y - x = |y - x| = |x - y|$ számmal (és mivel $\operatorname{arctg} y - \operatorname{arctg} x > 0$, abszolút értéket is vehetünk):
$$|\operatorname{arctg} x - \operatorname{arctg} y| = \frac{1}{1 + c^2} \cdot |x - y| \le 1 \cdot |x - y| = |x - y|.$$
*(Egyenlőség kizárólag $x = y$ esetén áll fenn, mert $c \in (x, y)$ esetén $c = 0$ csak $x < 0 < y$-nál lehetséges, de ha pl. $x = -1, y = 1$, akkor a középérték $\pi/4 < 1$, hiszen szigorúan $\frac{1}{1+c^2}$ közbülső pontban még ha $c=0$ volna is... pontosabban ha $x < y$, $(\operatorname{arctg} t)' = \frac{1}{1+t^2} < 1$ minden $t \neq 0$-ra, és a görbe sehol sem egyenes, így $\operatorname{arctg} y - \operatorname{arctg} x < y - x$ szigorúan igaz! Valóban: ha $x < y$, tekintsük $t - \operatorname{arctg} t$-t, amelynek deriváltja $\frac{t^2}{1+t^2} > 0$ ($t \neq 0$), így $t - \operatorname{arctg} t$ szigorúan nő, tehát $y - \operatorname{arctg} y > x - \operatorname{arctg} x \iff \operatorname{arctg} y - \operatorname{arctg} x < y - x$ szigorúan!)* $\blacksquare$

::: elmelet
**Elméleti háttér — a Lagrange-tétel mint Lipschitz-feltétel.**

Ha egy intervallumon differenciálható $f$ függvény deriváltja korlátos, $|f'(t)| \le L$ minden belső pontban, akkor a Lagrange-tétel szerint bármely két $x, y$ pontra:
$$|f(x) - f(y)| = |f'(c)| \cdot |x - y| \le L|x - y|,$$
vagyis $f$ **$L$-Lipschitz-folytonos** (és így egyenletesen folytonos is!). Speciálisan:
- $(\operatorname{arctg} t)' = \frac{1}{1+t^2} \le 1 \implies \operatorname{arctg}$ $1$-Lipschitz;
- $(\sin t)' = \cos t$, $|\cos t| \le 1 \implies |\sin x - \sin y| \le |x - y|$.
:::

## 158. feladat

Az előadáson a Cauchy-középértéktétel bizonyítása csak vázlatos volt.

A $h(x) = f(x) - (g(x) - g(a))\frac{f(b) - f(a)}{g(b) - g(a)}$ segédfüggvény került megadásra. Fejezzük be a bizonyítást!

**Megoldás.**

**A Cauchy-középértéktétel pontos kimondása:**
Legyen $f, g \in C[a, b]$, mindkét függvény differenciálható a nyílt $(a, b)$ intervallumon, és tegyük fel, hogy $g'(x) \neq 0$ minden $x \in (a, b)$ pontban. Ekkor létezik olyan $c \in (a, b)$, amelyre
$$\frac{f'(c)}{g'(c)} = \frac{f(b) - f(a)}{g(b) - g(a)}.$$
*(Megjegyzés: létezik olyan változat is, ahol $g'(x) \neq 0$ helyett csak annyit kötünk ki, hogy $f'(x)$ és $g'(x)$ ne legyenek egyszerre $0$, és akkor a szorzatos $g'(c)(f(b) - f(a)) = f'(c)(g(b) - g(a))$ alakot írjuk fel a $h(x) = (f(b) - f(a))g(x) - (g(b) - g(a))f(x)$ segédfüggvénnyel! Itt viszont a $g(b) - g(a)$ nevezőben áll a megadott $h$-ban, ezért pontosan a $g'(x) \neq 0$ feltétellel dolgozunk.)*

**Teljes bizonyítás a megadott $h$ segédfüggvénnyel:**

1. **A $g(b) - g(a)$ nevező nem nulla (jól-definiáltság):**
   Tegyük fel indirekt, hogy $g(b) = g(a)$. Mivel $g \in C[a, b]$ és $g$ differenciálható az $(a, b)$ nyílt intervallumon, teljesülnek $g$-re a **Rolle-tétel** feltételei. A Rolle-tétel szerint létezne olyan $\xi \in (a, b)$, amelyre $g'(\xi) = 0$. Ez azonban ellentmond a feltételnek, miszerint $g'(x) \neq 0$ minden $x \in (a, b)$ esetén!
   Tehát $g(b) - g(a) \neq 0$, vagyis az
   $$K = \frac{f(b) - f(a)}{g(b) - g(a)}$$
   konstans és a megadott $h(x) = f(x) - \bigl(g(x) - g(a)\bigr) K$ segédfüggvény jól definiált az $[a, b]$ intervallumon.

2. **A Rolle-tétel feltételeinek ellenőrzése $h$-ra:**
   - *Folytonosság $[a, b]$-n:* mivel $f, g \in C[a, b]$ és $K, g(a)$ konstansok, a folytonos függvények különbsége és konstansszorosa révén $h \in C[a, b]$.
   - *Differenciálhatóság $(a, b)$-n:* mivel $f$ és $g$ differenciálható $(a, b)$-n, $h$ is differenciálható minden $x \in (a, b)$-re, deriváltja pedig:
     $$h'(x) = f'(x) - g'(x) \cdot K = f'(x) - g'(x)\frac{f(b) - f(a)}{g(b) - g(a)}.$$
   - *Végpontbeli értékek egyenlősége ($h(a) = h(b)$):*
     $$h(a) = f(a) - \bigl(g(a) - g(a)\bigr)\frac{f(b) - f(a)}{g(b) - g(a)} = f(a) - 0 = f(a),$$
     $$h(b) = f(b) - \bigl(g(b) - g(a)\bigr)\frac{f(b) - f(a)}{g(b) - g(a)} = f(b) - \bigl(f(b) - f(a)\bigr) = f(a).$$
     Tehát valóban $h(a) = h(b) = f(a)$.

3. **A Rolle-tétel alkalmazása és befejezés:**
   A Rolle-tétel szerint létezik olyan $c \in (a, b)$, amelyre $h'(c) = 0$, azaz:
   $$f'(c) - g'(c)\frac{f(b) - f(a)}{g(b) - g(a)} = 0 \implies f'(c) = g'(c)\frac{f(b) - f(a)}{g(b) - g(a)}.$$
   Mivel a tétel feltétele szerint $g'(c) \neq 0$, mindkét oldalt eloszthatjuk $g'(c)$-vel:
   $$\frac{f'(c)}{g'(c)} = \frac{f(b) - f(a)}{g(b) - g(a)}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — a középértéktételek láncolata és geometriai képe.**

A klasszikus lánc: $\text{Weierstrass} \implies \text{Rolle} \implies \text{Lagrange} \implies \text{Cauchy}$ (valójában a Cauchy-tétel a Lagrange-tétel általánosítása: $g(x) = x$ választással visszaadja a Lagrange-tételt, és bizonyítása ugyanúgy a Rolle-tételen alapul!). Geometriailag a síkbeli $\gamma(t) = (g(t), f(t))$ ($t \in [a, b]$) paraméteres görbe két végpontját összekötő szelő iránytangense $\frac{f(b)-f(a)}{g(b)-g(a)}$, a görbe érintőjének iránytangense a $c$ pontban pedig $\frac{f'(c)}{g'(c)}$ — tehát van pont, ahol az érintő párhuzamos a szelővel.
:::

## 159. feladat

Mutassuk meg, hogy az $x^7 + 8x^2 + 5x - 23 = 0$ egyenletnek legfeljebb három különböző gyöke van.

**Megoldás.**

Jelölje $P(x) = x^7 + 8x^2 + 5x - 23$ ($x \in \mathbb{R}$). Mivel $P$ polinom, tetszőlegesen sokszor differenciálható az egész $\mathbb{R}$-en. Számítsuk ki az első három deriváltját:
$$P'(x) = 7x^6 + 16x + 5,$$
$$P''(x) = 42x^5 + 16,$$
$$P'''(x) = 210x^4.$$

1. **A $P''(x) = 0$ egyenlet valós gyökeinek száma pontosan $1$:**
   - *Közvetlenül algebrailag:* $42x^5 + 16 = 0 \iff x^5 = -\frac{16}{42} = -\frac{8}{21}$. Mivel $t \mapsto t^5$ szigorúan monoton növekvő bijekció $\mathbb{R} \to \mathbb{R}$, pontosan **egyetlen** valós gyöke van: $x_0 = -\sqrt[5]{\frac{8}{21}}$.
   - *(Vagy $P'''$ segítségével: $P'''(x) = 210x^4 \ge 0$, és csak $x = 0$-ban nulla, így $P''$ egyetlen intervallumon sem lehet konstans — tehát szigorúan monoton nő $\mathbb{R}$-en, következésképpen legfeljebb $1$ gyöke lehet.)*

2. **A $P'(x) = 0$ egyenlet valós gyökeinek száma legfeljebb $2$:**
   Tegyük fel indirekt, hogy $P'$-nek van legalább $3$ különböző valós gyöke: $u_1 < u_2 < u_3$. Ekkor a **Rolle-tétel** szerint a $(u_1, u_2)$ és a $(u_2, u_3)$ diszjunkt nyílt intervallumokban van $P''$-nek egy-egy gyöke, ami már legalább $2$ különböző valós gyök volna $P''$-nek — ellentmondás az 1. ponttal!
   Tehát $P'$-nek **legfeljebb $2$** különböző valós gyöke van.

3. **A $P(x) = 0$ egyenlet valós gyökeinek száma legfeljebb $3$:**
   Tegyük fel indirekt, hogy $P$-nek van legalább $4$ különböző valós gyöke: $x_1 < x_2 < x_3 < x_4$. A **Rolle-tételt** alkalmazva a szomszédos gyökök közötti $[x_1, x_2]$, $[x_2, x_3]$ és $[x_3, x_4]$ intervallumokra, a $(x_1, x_2)$, $(x_2, x_3)$, $(x_3, x_4)$ diszjunkt nyílt intervallumok mindegyikében találunk egy-egy gyököt $P'$-nek! Így $P'$-nek legalább $3$ különböző valós gyöke lenne, ami ellentmond a 2. pontnak.

Következésképpen az $x^7 + 8x^2 + 5x - 23 = 0$ egyenletnek **legfeljebb $3$** különböző valós gyöke van. $\blacksquare$

*(Kiegészítés: a pontosabb előjeles vizsgálat és a Descartes-féle előjelszabály — $+, +, +, -$ egyetlen előjelváltással $1$ pozitív gyök, és $P(-x) = -x^7 + 8x^2 - 5x - 23$ két előjelváltással $0$ vagy $2$ negatív gyök — itt valóban legfeljebb $3$ gyököt enged meg; $P(1) = -9 < 0$, $P(2) = 147 > 0$ miatt legalább egy pozitív gyök biztosan van.)*

::: elmelet
**Elméleti háttér — Rolle-tétel és Descartes-szabály gyökszám-becslésre.**

Általános elv: ha $f$ $m$-szer differenciálható egy intervallumon, és $f^{(m)}$-nek legfeljebb $r$ különböző valós gyöke van, akkor $f$-nek **legfeljebb $r + m$** különböző valós gyöke lehet (minden deriválási lépés legfeljebb $1$-gyel csökkentheti a gyökök számát). Így például ha $p(x)$ egy $k$ darab nemnulla együtthatójú „ritka” (hiányos) polinom, az egymást követő deriváltak során a konstans tagok eltűnése miatt sokkal erősebb korlát nyerhető a valós gyökök számára, mint a polinom fokszáma!
:::

## 160. feladat

Határozzuk meg az $f(x) = x^m(1 - x)^n$, ($m, n \in \mathbb{N}$) maximumát és minimumát $[0, 1]$-en!

**Megoldás.**

*(A kurzus jelölése szerint $\mathbb{N} = \{1, 2, 3, \dots\}$, így $m, n \ge 1$ pozitív egészek. Ha valamelyik $0$ volna, pl. $m = 0 \implies (1-x)^n$ monoton csökkenő $[0, 1]$-en, max $1$, min $0$.)*

Mivel $f$ polinom, $f \in C[0, 1]$ és mindenütt differenciálható, tehát a **Weierstrass-tétel** garantálja a globális minimum és maximum létezését $[0, 1]$-en.

1. **Abszolút minimum:**
   Minden $x \in [0, 1]$-re $x \ge 0$ és $1 - x \ge 0$, így $f(x) = x^m(1 - x)^n \ge 0$. A végpontokban pontosan $0$:
   $$f(0) = 0^m \cdot 1^n = 0, \qquad f(1) = 1^m \cdot 0^n = 0,$$
   míg a belső $(0, 1)$ pontokban $x > 0$ és $1 - x > 0$, tehát $f(x) > 0$.
   Így $f$ **abszolút minimuma $0$**, amelyet pontosan az **$x = 0$ és $x = 1$** végpontokban vesz fel.

2. **Abszolút maximum:**
   Mivel $f(0) = f(1) = 0$, a $(0, 1)$ belső pontokban pedig $f(x) > 0$, a maximum kizárólag a nyílt $(0, 1)$ intervallum belsejében vehető fel. Belső szélsőértékhelyen a **Fermat-tétel** szerint $f'(x) = 0$.
   Számoljuk ki a deriváltat a szorzat- és láncszabállyal:
   $$f'(x) = m x^{m-1}(1 - x)^n + x^m \cdot n(1 - x)^{n-1} \cdot (-1) = x^{m-1}(1 - x)^{n-1}\bigl(m(1 - x) - nx\bigr).$$
   Egyszerűsítsük a zárójeles tényezőt: $m(1 - x) - nx = m - (m + n)x$.
   Mivel $x \in (0, 1)$ esetén $x^{m-1} > 0$ és $(1 - x)^{n-1} > 0$, az $f'(x) = 0$ egyenlet a $(0, 1)$ belsejében ekvivalens ezzel:
   $$m - (m + n)x = 0 \iff x_0 = \frac{m}{m + n} \in (0, 1).$$
   *Előjelvizsgálat:*
   - $x \in \left(0, \frac{m}{m+n}\right)$ esetén $m - (m + n)x > 0 \implies f'(x) > 0$ ($f$ szigorúan nő);
   - $x \in \left(\frac{m}{m+n}, 1\right)$ esetén $m - (m + n)x < 0 \implies f'(x) < 0$ ($f$ szigorúan csökken).
   Tehát $x_0 = \frac{m}{m + n}$ az egyetlen, globális **abszolút maximumhely** $[0, 1]$-en!

   A maximális érték:
   $$f\!\left(\frac{m}{m + n}\right) = \left(\frac{m}{m + n}\right)^m \left(1 - \frac{m}{m + n}\right)^n = \left(\frac{m}{m + n}\right)^m \left(\frac{n}{m + n}\right)^n = \frac{m^m n^n}{(m + n)^{m + n}}.$$

**Válasz:**
- **Abszolút minimum:** **$0$** (felvételi helyei: $x = 0$ és $x = 1$).
- **Abszolút maximum:** **$\dfrac{m^m n^n}{(m + n)^{m + n}}$** (felvételi helye: $x = \dfrac{m}{m + n}$).

::: elmelet
**Elméleti háttér — az $\frac{m}{m+n}$ arány és a számtani–mértani egyenlőtlenség.**

Deriválás nélkül is kiolvasható az eredmény a súlyozott számtani–mértani egyenlőtlenségből: az $x$ szám $m$-szeres és az $(1-x)$ szám $n$-szeres szorzatának maximalizálása ekvivalens az $\left(\frac{x}{m}\right)^m \left(\frac{1-x}{n}\right)^n$ maximalizálásával, ahol az $m + n$ darab tényező összege állandó ($m \cdot \frac{x}{m} + n \cdot \frac{1-x}{n} = 1$). A szorzat pontosan akkor maximális, ha minden tényező egyenlő ($\frac{x}{m} = \frac{1-x}{n} = \frac{1}{m+n}$), azaz $x = \frac{m}{m+n}$. (A statisztikában pontosan ez adja a binomiális eloszlás $p$ valószínűségének maximum likelihood becslését: $k$ siker $N$ kísérletből $\implies p = \frac{k}{N}$!)
:::

## 161. feladat

Mutassuk meg, hogy ha $f$ és $g$ differenciálható $[a, b]$-ben. $f(a) \ge g(a)$ és $\forall x \in [a, b]$-re $f'(x) \ge g'(x)$, akkor $\forall x \in [a, b]$-re $f(x) \ge g(x)$.

**Megoldás.**

Tekintsük a különbségfüggvényt az $[a, b]$ intervallumon:
$$h(x) = f(x) - g(x), \qquad x \in [a, b].$$

1. **Feltételek ellenőrzése $h$-ra:**
   Mivel $f$ és $g$ differenciálható $[a, b]$-n, ezért $h \in C[a, b]$ és $h$ differenciálható $[a, b]$-n (különösen az $(a, b)$ nyílt intervallumon).
   Továbbá a feltételek $h$ nyelvére lefordítva:
   - $h(a) = f(a) - g(a) \ge 0$,
   - $h'(t) = f'(t) - g'(t) \ge 0$ minden $t \in [a, b]$-re.

2. **A Lagrange-középértéktétel alkalmazása:**
   - Ha $x = a$: akkor $h(a) \ge 0 \implies f(a) \ge g(a)$ közvetlenül igaz a feltételből.
   - Ha $x \in (a, b]$ tetszőleges: alkalmazzuk a **Lagrange-féle középértéktételt** a $h$ függvényre az $[a, x] \subseteq [a, b]$ részintervallumon ($h \in C[a, x]$ és differenciálható $(a, x)$-en). Létezik tehát olyan $c \in (a, x)$, hogy:
     $$\frac{h(x) - h(a)}{x - a} = h'(c).$$
     Mivel $x - a > 0$ és $h'(c) \ge 0$, mindkét oldalt megszorozva $(x - a)$-val kapjuk:
     $$h(x) - h(a) = h'(c)(x - a) \ge 0 \implies h(x) \ge h(a) \ge 0.$$

Tehát minden $x \in [a, b]$-re $h(x) \ge 0$, vagyis $f(x) \ge g(x)$. $\blacksquare$

::: elmelet
**Elméleti háttér — az egyenlőtlenség-bizonyítás „versenyfutó” elve.**

Szemléletesen: ha két futó közül az $a$ időpontban $f$ van előrébb ($f(a) \ge g(a)$), és a sebessége minden pillanatban legalább akkora, mint $g$ sebessége ($f' \ge g'$), akkor $f$ mindvégig előrébb marad ($f(x) \ge g(x)$). Megfigyelhető, hogy a feltételből elég is volna $f, g \in C[a, b]$ és a deriváltak összehasonlítása csak a nyílt $(a, b)$ belsejében (sőt még az is elég, ha egyenlőség csak elszigetelten áll fenn: ha $f'(x) > g'(x)$ $(a, b)$-n, akkor $x > a$-ra már szigorúan $f(x) > g(x)$!).
:::

## Röpzhra

**Definíciók:** szig. lok. növ., Darboux tul.

**Tételek:** $(\log_a x)'$, $(x^a)'$, lok. növekedés $a$-ban és $f'(a)$; $f'(a)$ és szig. lok. növ., Rolle, Lagrange, Cauchy, Darboux, monotonitás $[a, b]$-n és $f'$.

### Definíciók és tételek kidolgozása

#### Definíciók

- **Szigorúan lokálisan növekvő függvény:** Az $f$ függvény **szigorúan lokálisan növekedő** az $a \in D(f)$ pontban, ha létezik olyan $\delta > 0$, hogy
  $$x \in (a - \delta, a) \cap D(f) \implies f(x) < f(a),$$
  $$x \in (a, a + \delta) \cap D(f) \implies f(a) < f(x).$$
  *(Lokálisan növekedő: ha szigorú $<$ helyett $\le$ áll.)*
- **Darboux-tulajdonság:** A $g : I \to \mathbb{R}$ függvény **Darboux-tulajdonságú** az $I$ intervallumon, ha bármely $a, b \in I$, $a < b$ esetén minden, $g(a)$ és $g(b)$ közötti $d$ értékhez létezik olyan $c \in (a, b)$, amelyre $g(c) = d$. (Más szóval: $g$ bármely részintervallumot intervallumra képez le, azaz „nem ugorhat át" értékeket.)

#### Tételek

- **$(\log_a x)' = \dfrac{1}{x \ln a}$ ($x > 0$, $a > 0, a \ne 1$):**
  *Bizonyítás.* Legyen először $a = e$, azaz $f(x) = \ln x$. Mivel $f$ az invertálható, differenciálható $g(y) = e^y$ függvény inverze, és $g'(y) = e^y \ne 0$, az inverz függvény deriválási szabálya szerint
  $$(\ln x)' = \frac{1}{g'(\ln x)} = \frac{1}{e^{\ln x}} = \frac1x.$$
  Tetszőleges $a > 0, a \ne 1$ alapra az alapáttérési képlet szerint $\log_a x = \frac{\ln x}{\ln a}$, így
  $$(\log_a x)' = \left(\frac{\ln x}{\ln a}\right)' = \frac{1}{\ln a} (\ln x)' = \frac{1}{x \ln a}.$$
- **$(x^a)' = a x^{a-1}$ ($x > 0, a \in \mathbb{R}$):**
  *Bizonyítás.* Az azonosság szerint $x^a = e^{a \ln x}$. Mivel az exponenciális és a logaritmus függvény differenciálható, a láncszabállyal:
  $$(x^a)' = \left(e^{a \ln x}\right)' = e^{a \ln x} \cdot (a \ln x)' = x^a \cdot \frac{a}{x} = a x^{a-1}.$$
- **Lokális növekedés $a$-ban és $f'(a)$:**
  Ha $f$ differenciálható $a$-ban és lokálisan nő $a$-ban, akkor $f'(a) \ge 0$.
  *Bizonyítás.* A lokális növekedés miatt létezik $\delta > 0$, hogy $x \in (a, a + \delta)$-ra $f(x) \ge f(a)$, így a differenciahányados $\frac{f(x) - f(a)}{x - a} \ge 0$. Jobbról tartva $x \to a+0$, a határérték $f'(a) \ge 0$. (Balról ugyanez: mindkét oldal nempozitív, hányadosuk nemnegatív.)
- **$f'(a)$ és szigorú lokális növekedés:**
  Ha $f$ differenciálható $a$-ban és $f'(a) > 0$, akkor $f$ szigorúan lokálisan nő $a$-ban.
  *Bizonyítás.* Mivel $\lim_{x \to a} \frac{f(x) - f(a)}{x - a} = f'(a) > 0$, a határérték jeltartási tulajdonsága miatt létezik olyan $\delta > 0$, amelyre minden $x \in \dot{B}(a, \delta)$-ra $\frac{f(x) - f(a)}{x - a} > 0$. Ekkor $x > a$ esetén $f(x) - f(a) > 0 \implies f(x) > f(a)$, és $x < a$ esetén $f(x) - f(a) < 0 \implies f(x) < f(a)$. Ez pontosan a szigorú lokális növekedés definíciója.
- **Rolle-tétel:** Ha $f \in C[a, b]$, differenciálható $(a, b)$-n és $f(a) = f(b)$, akkor létezik $c \in (a, b)$, hogy $f'(c) = 0$.
  *Bizonyítás.* Ha $f$ konstans $[a, b]$-n, akkor minden $c \in (a, b)$-re $f'(c) = 0$. Ha $f$ nem konstans, akkor a Weierstrass-tétel szerint felveszi a maximumát és minimumát $[a, b]$-n. Mivel nem konstans, a két szélsőérték közül legalább az egyik nem $f(a) = f(b)$, így egy $c \in (a, b)$ belső pontban vétetik fel. Ott lokális szélsőérték van, így a Fermat-tétel szerint $f'(c) = 0$.
- **Lagrange-féle középértéktétel:** Ha $f \in C[a, b]$ és differenciálható $(a, b)$-n, akkor létezik $c \in (a, b)$, hogy $f'(c) = \frac{f(b) - f(a)}{b - a}$.
  *Bizonyítás.* Legyen $g(x) = f(x) - (x - a)\frac{f(b) - f(a)}{b - a}$. Ekkor $g \in C[a, b]$, differenciálható $(a, b)$-n, és $g(a) = g(b) = f(a)$. A Rolle-tétel szerint létezik $c \in (a, b)$, amelyre $g'(c) = 0 \iff f'(c) - \frac{f(b) - f(a)}{b - a} = 0$.
- **Cauchy-féle középértéktétel:** Ha $f, g \in C[a, b]$, differenciálhatók $(a, b)$-n és $g'(x) \ne 0$ mindenütt $(a, b)$-n, akkor létezik $c \in (a, b)$, hogy $\frac{f'(c)}{g'(c)} = \frac{f(b) - f(a)}{g(b) - g(a)}$.
  *(Bizonyítás: lásd a 158. feladat kidolgozását.)*
- **Darboux-tétel:** Ha $f$ differenciálható az $[a, b]$ intervallumon, akkor $f'$ Darboux-tulajdonságú: minden, $f'_+(a)$ és $f'_-(b)$ közötti $d$ értéket felvesz egy $c \in (a, b)$ pontban.
  *Bizonyítás.* Tegyük fel pl., hogy $f'_+(a) < d < f'_-(b)$. Legyen $g(x) = f(x) - dx$. Ekkor $g$ differenciálható $[a, b]$-n, így folytonos is, a Weierstrass-tétel szerint felveszi a minimumát egy $c \in [a, b]$ pontban. Mivel $g'_+(a) = f'_+(a) - d < 0$, $g$ szigorúan lokálisan csökken $a$-ban, így $a$ nem lehet minimumhely. Hasonlóan $g'_-(b) = f'_-(b) - d > 0$, így $g$ szigorúan lokálisan nő $b$-ben, $b$ sem lehet minimumhely. Ezért $c \in (a, b)$ belső pont. Belső szélsőértékhelyen a derivált eltűnik: $0 = g'(c) = f'(c) - d \implies f'(c) = d$.
- **Monotonitás $[a, b]$-n és $f'$:** Legyen $f \in C[a, b]$ és differenciálható $(a, b)$-n.
  1. $f$ monoton növekvő $[a, b]$-n $\iff \forall x \in (a, b): f'(x) \ge 0$.
  2. Ha $\forall x \in (a, b): f'(x) > 0$, akkor $f$ szigorúan monoton növekvő $[a, b]$-n.
  *Bizonyítás.* Legyen $a \le x_1 < x_2 \le b$. A Lagrange-tétel szerint létezik $c \in (x_1, x_2)$, hogy $f(x_2) - f(x_1) = f'(c)(x_2 - x_1)$.
  Ha $f'(c) \ge 0$, akkor $f(x_2) - f(x_1) \ge 0 \implies f(x_1) \le f(x_2)$ (monoton növő).
  Ha $f'(c) > 0$, akkor $f(x_2) - f(x_1) > 0 \implies f(x_1) < f(x_2)$ (szigorúan monoton növő).

*(Ábrák a lap alján: balra a parabola fókuszáló tulajdonsága – függőleges beeső sugár visszaverődése a $(0, c)$ fókuszponton keresztül; jobbra az $x^2\{1/x\}$ függvény grafikonja.)*
