# Analízis 1 – 9. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> **Évfolyamzh:** november 3-a kedd, 10:00–12:00, helyszín: Északi Tömb 0.83 Eötvös terem (keddi előadás helyszíne).

Alapfogalmak és tételek a feladatsorhoz:

- **Függvényhatárérték véges pontban és a végtelenben:** $\alpha \in \overline{\mathbb{R}}$ torlódási pontja (vagy $\pm\infty$ esetén nem korlátos része) $D(f)$-nek; $\lim_{x \to \alpha} f(x) = \beta$ egyértelműsége, az átviteli elv (Heine-definíció) és a kvantoros állítások szabályos tagadása.
- **Folytonosság egy pontban:** $a \in D(f)$-ben $\lim_{x \to a} f(x) = f(a)$ (torlódási pontnál), illetve $\varepsilon$–$\delta$ jellemzés, féloldali folytonosság, műveletek folytonos függvényekkel.
- **Nevezetes tételek:** Bolzano–Weierstrass-tétel halmazokra, Bolzano-féle közbülsőérték-tétel, szigorúan monoton folytonos függvény értékkészlete és inverze.

## 88. feladat

Definiáljuk $\lim\limits_{x \to a-0} f(x) = -\infty$-t, $\lim\limits_{x \to -\infty} f(x) = b$-t és $\lim\limits_{x \to -\infty} f(x) = +\infty$-t.

**Megoldás.**

Legyen $f : D(f) \to \mathbb{R}$ valós függvény, $a, b \in \mathbb{R}$. A határértékek egyértelműségéhez mindig elő kell írni, hogy $x$ ténylegesen tudjon az adott helyhez közelíteni $D(f)$-en belül (a megfelelő torlódási ponti / nem korlátossági feltételt).

1. **$\lim\limits_{x \to a - 0} f(x) = -\infty$ (bal oldali mínusz végtelen határérték):**
   - *Előfeltétel:* $a$ bal oldali torlódási pontja $D(f)$-nek, azaz minden $\delta > 0$-ra $(a - \delta, a) \cap D(f) \neq \emptyset$.
   - *Definíció:*
     $$\forall P \in \mathbb{R}\ \exists \delta > 0\ \forall x \in D(f):\ a - \delta < x < a \implies f(x) < P.$$
     *(Szemléletesen: bármilyen kis $P$ korlátot is adunk meg, található az $a$-nak olyan bal oldali nyílt félkörnyezete, amelyben az összes értelmezési tartománybeli helyhez $P$-nél kisebb függvényérték tartozik.)*

2. **$\lim\limits_{x \to -\infty} f(x) = b$ (mínusz végtelenben véges határérték, $b \in \mathbb{R}$):**
   - *Előfeltétel:* $D(f)$ alulról nem korlátos, azaz $\forall K \in \mathbb{R}\ \exists x \in D(f) : x < K$ (másképpen: $-\infty$ torlódási pontja $D(f)$-nek $\overline{\mathbb{R}}$-ben).
   - *Definíció:*
     $$\forall \varepsilon > 0\ \exists K \in \mathbb{R}\ \forall x \in D(f):\ x < K \implies |f(x) - b| < \varepsilon.$$

3. **$\lim\limits_{x \to -\infty} f(x) = +\infty$ (mínusz végtelenben plusz végtelen határérték):**
   - *Előfeltétel:* $D(f)$ alulról nem korlátos ($\forall K \in \mathbb{R}\ \exists x \in D(f) : x < K$).
   - *Definíció:*
     $$\forall P \in \mathbb{R}\ \exists K \in \mathbb{R}\ \forall x \in D(f):\ x < K \implies f(x) > P.$$

**Egységes (környezetes) megfogalmazás:**
A kibővített valós számegyenesen ($\overline{\mathbb{R}} = \mathbb{R} \cup \{-\infty, +\infty\}$) az $a \in \mathbb{R}$ pont környezetei az $(a - \delta, a + \delta)$ ($\delta > 0$) nyílt intervallumok, bal oldali félkörnyezetei az $(a - \delta, a)$ intervallumok, $+\infty$ környezetei a $(K, +\infty)$, $-\infty$ környezetei pedig a $(-\infty, K)$ ($K \in \mathbb{R}$) félegyenesek. Ekkor minden fenti eset egyszerre így szól:
$$\lim_{x \to \alpha} f(x) = \beta \iff \forall V \text{ környezete } \beta\text{-nak}\ \exists \dot{U} \text{ pontozott (fél)környezete } \alpha\text{-nak}: \ f\bigl(\dot{U} \cap D(f)\bigr) \subseteq V.$$

::: elmelet
**Elméleti háttér — a határérték egységes definíciója és a tizenöt eset.**

*A $5 \times 3 = 15$ határérték-típus.* A független változó $\alpha$ tartási helye ötféle lehet: $a$, $a - 0$, $a + 0$, $+\infty$, $-\infty$; a függvényérték $\beta$ határértéke pedig háromféle lehet: $b \in \mathbb{R}$, $+\infty$, $-\infty$. Ez összesen $15$ konkrét $\varepsilon$–$\delta$ / $P$–$K$ típusú definíciót jelent, amelyek közül bármelyiket mechanikusan felírhatjuk két szabály alapján:
- ha $\alpha = a$ (vagy $a \pm 0$), a „közelítés” $\exists \delta > 0\ \forall x \in D(f)$ alakú, $0 < |x - a| < \delta$ (illetve $a < x < a + \delta$, $a - \delta < x < a$) feltétellel; ha $\alpha = \pm\infty$, akkor $\exists K \in \mathbb{R}\ \forall x \in D(f)$ alakú, $x > K$ (illetve $x < K$) feltétellel;
- ha $\beta = b \in \mathbb{R}$, a cél $\forall \varepsilon > 0 : |f(x) - b| < \varepsilon$; ha $\beta = +\infty$, akkor $\forall P \in \mathbb{R} : f(x) > P$; ha $\beta = -\infty$, akkor $\forall P \in \mathbb{R} : f(x) < P$.

*Miért kötelező a torlódási ponti (nem korlátossági) előfeltétel?* Tegyük fel, hogy $\alpha$ *nem* torlódási pontja $D(f)$-nek: ekkor létezik olyan $\dot{U}$ pontozott környezet, hogy $\dot{U} \cap D(f) = \emptyset$. Ekkor az „$\forall x \in \dot{U} \cap D(f) \implies \dots$” implikáció előtagja hamis, így az állítás *üresen* teljesülne **minden** $\beta$-ra egyszerre! A torlódási ponti előfeltétel szavatolja tehát, hogy a határérték — ha létezik — **egyértelmű** legyen.

*Visszavezetési szabályok.* A gyakorlatban és a bizonyításokban sokszor kényelmes a következő redukció:
$$\lim_{x \to -\infty} f(x) = \lim_{t \to +\infty} f(-t), \qquad \lim_{x \to a - 0} f(x) = \lim_{t \to 0 + 0} f(a - t), \qquad \lim_{x \to +\infty} f(x) = \lim_{t \to 0 + 0} f\!\left(\frac{1}{t}\right).$$
:::

## 89. feladat

Mondjuk ki $\lim\limits_{x \to a} f(x) = +\infty$ tagadását!

**Megoldás.**

Ha $a$ torlódási pontja $D(f)$-nek, akkor az eredeti állítás pontosan a következő:
$$\forall P \in \mathbb{R}\ \exists \delta > 0\ \forall x \in D(f):\ \bigl(0 < |x - a| < \delta \implies f(x) > P\bigr).$$

Ennek logikai **tagadása** a kvantorok felcserélésével és az implikáció tagadásával ($\neg(A \implies B) \equiv A \land \neg B$) adódik:
$$\exists P \in \mathbb{R}\ \forall \delta > 0\ \exists x \in D(f):\ \bigl(0 < |x - a| < \delta \ \text{és}\ f(x) \le P\bigr).$$

*Szavakban:* létezik olyan $P \in \mathbb{R}$ korlát, amelyre az $a$ pont minden egyes $\dot{B}(a, \delta)$ pontozott környezetében található legalább egy olyan $x \in D(f)$ pont, ahol $f(x) \le P$.

*(Megjegyzés a teljes definícióra nézve: ha $a$ nem feltétlenül torlódási pontja $D(f)$-nek, akkor a „$\lim_{x \to a} f(x) = +\infty$” állítás tagadása teljes szigorúsággal az, hogy **vagy** $a$ nem torlódási pontja $D(f)$-nek, **vagy** teljesül a fenti $\exists P\ \forall \delta\ \exists x$-es feltétel.)*

*Vigyázat (gyakori tévesztések):*
- Nem elég egy rögzített $P$-re belátni az állítást (például ha $P = 100$-at választunk, akkor is van-e pont, ahol $f(x) \le 100$); éppen ellenkezőleg: a tagadáshoz **elég egyetlen alkalmas $P$-t találni**, viszont ahhoz a választott $P$-hez **minden** $\delta > 0$-ban találni kell rossz $x$-et (amely függhet $\delta$-tól!).
- A sorozatos (Heine-féle) átviteli elvvel a tagadás így szól (feltéve, hogy $a$ torlódási pont): létezik olyan $x_n \in D(f) \setminus \{a\}$, $x_n \to a$ sorozat és olyan $P \in \mathbb{R}$, hogy $f(x_n) \le P$ minden $n$-re (vagy egyszerűbben: van olyan $x_n \to a$, $x_n \ne a$ sorozat, amelyre $f(x_n) \not\to +\infty$).

::: elmelet
**Elméleti háttér — kvantorok tagadása és a Heine-féle átviteli elv.**

*Az átviteli elv (Heine).* Legyen $\alpha \in \overline{\mathbb{R}}$ torlódási pontja $D(f)$-nek, és $\beta \in \overline{\mathbb{R}}$. Ekkor:
$$\lim_{x \to \alpha} f(x) = \beta \iff \forall (x_n)_{n=1}^\infty,\ x_n \in D(f) \setminus \{\alpha\},\ \lim_{n \to \infty} x_n = \alpha \implies \lim_{n \to \infty} f(x_n) = \beta.$$

*Bizonyítás ($\beta = +\infty$, $\alpha = a \in \mathbb{R}$ esetre).*
- *($\Rightarrow$)* Ha $\lim_{x \to a} f(x) = +\infty$, akkor tetszőleges $P \in \mathbb{R}$-hez van $\delta > 0$, hogy $0 < |x - a| < \delta \implies f(x) > P$. Ha $x_n \in D(f) \setminus \{a\}$ és $x_n \to a$, akkor van $n_0$, hogy $n > n_0 \implies 0 < |x_n - a| < \delta$, így $f(x_n) > P$, tehát $f(x_n) \to +\infty$.
- *($\Leftarrow$, kontrapozícióval)* Tegyük fel, hogy $\lim_{x \to a} f(x) = +\infty$ **nem** teljesül. Ekkor a 89. feladatban kapott tagadás szerint létezik $P \in \mathbb{R}$, hogy minden $\delta > 0$-ra van $x \in D(f)$ pont $0 < |x - a| < \delta$ és $f(x) \le P$ tulajdonsággal. Választva egymás után $\delta = \frac{1}{n}$ ($n = 1, 2, \dots$)-et, minden $n$-hez kapunk egy $x_n \in D(f)$ pontot úgy, hogy $0 < |x_n - a| < \frac{1}{n}$ és $f(x_n) \le P$. Ekkor $x_n \in D(f) \setminus \{a\}$, a rendőrelv szerint $x_n \to a$, viszont $f(x_n) \le P$ minden $n$-re, így $f(x_n)$ biztosan nem tarthat $+\infty$-hez! $\blacksquare$

*(A bizonyítás pontosan ugyanilyen szerkezetű minden véges és végtelen $\alpha, \beta$-ra: a Cauchy-definíció tagadása és a $\delta = \frac{1}{n}$, illetve $K = \pm n$ sorozatválasztás közvetlenül generálja az átviteli elvet megcáfoló sorozatot.)*
:::

## 90. feladat

Adjuk meg a következő határértékeket:

a) $\lim\limits_{x \to 0} \dfrac{(1 + x)^5 - (1 + 5x)}{x^2 + x^5}$, b) $\lim\limits_{x \to \infty} \dfrac{x^7 + 6x^8 + 7}{x^{10} + 8}$, c) $\lim\limits_{x \to \infty} \dfrac{x}{\sqrt{1 + x^2}}$.

**Megoldás.**

*(Megjegyzés: Analízis 1-ben valós függvényeknél a $\lim_{x \to \infty}$ jelölés alapértelmezés szerint a $\lim_{x \to +\infty}$-t jelenti; c)-nél tanulságképpen a $-\infty$-beli viselkedést is ellenőrizzük.)*

**a)** A számláló és a nevező is $0$-hoz tart $x \to 0$-kor („$\frac{0}{0}$” határozatlan alak). Alkalmazzuk a binomiális tételt $(1 + x)^5$-re:
$$(1 + x)^5 = 1 + 5x + \binom{5}{2}x^2 + \binom{5}{3}x^3 + \binom{5}{4}x^4 + x^5 = 1 + 5x + 10x^2 + 10x^3 + 5x^4 + x^5.$$
Kivonva $(1 + 5x)$-et a konstans és az elsőfokú tag kiesik:
$$(1 + x)^5 - (1 + 5x) = x^2(10 + 10x + 5x^2 + x^3).$$
A nevező $x^2 + x^5 = x^2(1 + x^3)$ ($0$ egy pontozott környezetében, pl. $0 < |x| < 1$ esetén $x \neq 0$ és $x \neq -1$, tehát $x^2(1 + x^3) \neq 0$). Egyszerűsítve $x^2 \neq 0$-val:
$$\frac{(1 + x)^5 - (1 + 5x)}{x^2 + x^5} = \frac{10 + 10x + 5x^2 + x^3}{1 + x^3}.$$
Mivel a számláló és a nevező is polinom, $x \to 0$ esetén folytonosságból behelyettesíthetünk (a nevező határértéke $1 \neq 0$):
$$\lim_{x \to 0} \frac{10 + 10x + 5x^2 + x^3}{1 + x^3} = \frac{10 + 0 + 0 + 0}{1 + 0} = \mathbf{10}.$$

**b)** „$\frac{\infty}{\infty}$” határozatlan alak. A nevező legnagyobb kitevőjű tagja $x^{10}$, emeljük ki mindkét oldalon $x^{10}$-t (vagy osszuk el a számlálót és a nevezőt $x^{10} \neq 0$-nal, hiszen $x \to +\infty$ miatt feltehető $x > 0$):
$$\frac{x^7 + 6x^8 + 7}{x^{10} + 8} = \frac{x^{10}\left(\dfrac{1}{x^3} + \dfrac{6}{x^2} + \dfrac{7}{x^{10}}\right)}{x^{10}\left(1 + \dfrac{8}{x^{10}}\right)} = \frac{\dfrac{1}{x^3} + \dfrac{6}{x^2} + \dfrac{7}{x^{10}}}{1 + \dfrac{8}{x^{10}}}.$$
Mivel $k > 0$ esetén $\lim_{x \to +\infty} \frac{1}{x^k} = 0$, a határérték műveleti szabályai szerint a számláló $0$-hoz, a nevező $1 \neq 0$-hoz tart:
$$\lim_{x \to +\infty} \frac{x^7 + 6x^8 + 7}{x^{10} + 8} = \frac{0 + 0 + 0}{1 + 0} = \mathbf{0}.$$

**c)** Legyen $x > 0$ (mivel $x \to +\infty$). A négyzetgyök alól $x^2$-et kiemelve használjuk, hogy $\sqrt{x^2} = |x| = x$ ($x > 0$-ra):
$$\sqrt{1 + x^2} = \sqrt{x^2\left(\frac{1}{x^2} + 1\right)} = |x|\sqrt{1 + \frac{1}{x^2}} = x\sqrt{1 + \frac{1}{x^2}}.$$
Behelyettesítve és $x > 0$-val egyszerűsítve:
$$\frac{x}{\sqrt{1 + x^2}} = \frac{x}{x\sqrt{1 + \dfrac{1}{x^2}}} = \frac{1}{\sqrt{1 + \dfrac{1}{x^2}}}.$$
Mivel $1 + \frac{1}{x^2} \to 1 > 0$ ($x \to +\infty$), és a $\sqrt{\cdot}$ függvény folytonos $1$-ben ($\sqrt{1} = 1 \neq 0$):
$$\lim_{x \to +\infty} \frac{x}{\sqrt{1 + x^2}} = \frac{1}{\sqrt{1 + 0}} = \mathbf{1}.$$

*(Vigyázat — $x \to -\infty$ esetén!* Ha $x < 0$, akkor $\sqrt{x^2} = |x| = -x$, így $\frac{x}{\sqrt{1 + x^2}} = \frac{x}{-x\sqrt{1 + 1/x^2}} = \frac{-1}{\sqrt{1 + 1/x^2}} \xrightarrow{x \to -\infty} -1$. Tehát $\pm\infty$-ben két különböző vízszintes aszimptotája van a görbének: $y = +1$ és $y = -1$.)*

::: elmelet
**Elméleti háttér — racionális és algebrai függvények határértéke.**

*Racionális törtfüggvények határértéke véges $a$ pontban.* Ha $R(x) = \frac{p(x)}{q(x)}$ ($p, q$ polinomok) és $q(a) \neq 0$, akkor $R$ folytonos $a$-ban, tehát $\lim_{x \to a} R(x) = \frac{p(a)}{q(a)}$. Ha $p(a) = q(a) = 0$ („$\frac{0}{0}$”), akkor $(x - a)$ mindkét polinomnak gyöktényezője: $p(x) = (x - a)^k p_1(x)$, $q(x) = (x - a)^l q_1(x)$, ahol $p_1(a) \neq 0$, $q_1(a) \neq 0$. Egyszerűsítés után a kisebbik multiplicitás eltűnik:
- ha $k > l$, a határérték $0$;
- ha $k = l$, a határérték $\frac{p_1(a)}{q_1(a)}$;
- ha $k < l$, a kétoldali vagy féloldali határértékek $\pm\infty$-k (ha léteznek).

*Racionális törtfüggvények határértéke $\pm\infty$-ben.* Ha $p(x) = a_n x^n + \dots + a_0$ ($a_n \neq 0$) és $q(x) = b_m x^m + \dots + b_0$ ($b_m \neq 0$), akkor $x^m$-mel osztva (illetve a főtagok arányát figyelve):
$$\lim_{x \to +\infty} \frac{p(x)}{q(x)} = \begin{cases} 0, & \text{ha } n < m, \\ \dfrac{a_n}{b_m}, & \text{ha } n = m, \\ \operatorname{sgn}\!\left(\dfrac{a_n}{b_m}\right) \cdot (+\infty), & \text{ha } n > m. \end{cases}$$

*Gyökös kifejezések fő buktatója.* Soha ne feledjük, hogy minden valós számra $\sqrt{x^2} = |x|$, ami $x > 0$-ra $+x$, míg $x < 0$-ra $-x$. Ha páros gyök alól emelünk ki páratlan kitevőjű vagy elsőfokú tényezőt, a $-\infty$-beli előjel mindig ellenkező!
:::

## 91. feladat

Bizonyítsuk be, hogy ha egy korlátos $H$ halmaznak csak egyetlen torlódási pontja van, akkor $H$ megszámlálható, és van olyan $(x_n)$ sorozatba rendezése, amelyre a $\lim\limits_{n \to \infty} x_n$ határérték létezik és egyenlő $H$ torlódási pontjával.

**Megoldás.**

Jelölje $h \in \mathbb{R}$ a $H$ halmaz egyetlen torlódási pontját.

1. **Rétegezés $h$ körül.** Minden $n \in \mathbb{N}$-re definiáljuk a $h$-tól legalább $\frac{1}{n}$ távolságra eső $H$-beli elemek halmazát:
   $$A_n = H \setminus \left(h - \frac{1}{n},\ h + \frac{1}{n}\right) = \left\{x \in H : |x - h| \ge \frac{1}{n}\right\}.$$
   Nyilván $A_1 \subseteq A_2 \subseteq A_3 \subseteq \dots$, és
   $$H \setminus \{h\} = \bigcup_{n=1}^\infty A_n,$$
   mert minden $x \neq h$ esetén $|x - h| > 0$, így az arkhimédészi axióma szerint van $n \in \mathbb{N}$, hogy $\frac{1}{n} \le |x - h|$, azaz $x \in A_n$.

2. **Minden $A_n$ véges halmaz.** Tegyük fel indirekt, hogy valamely $n$-re $A_n$ végtelen. Mivel $A_n \subseteq H$ és $H$ korlátos, $A_n$ is korlátos és végtelen részhalmaza $\mathbb{R}$-nek. A **Bolzano–Weierstrass-tétel** (halmazokra) szerint $A_n$-nek létezik egy $c \in \mathbb{R}$ torlódási pontja.
   - Mivel $A_n \subseteq H$, a $c$ pont $H$-nak is torlódási pontja (minden környezete tartalmaz végtelen sok $A_n$-beli, tehát $H$-beli pontot). Mivel $H$-nak *egyetlen* torlódási pontja $h$, kényszerűen $c = h$.
   - Másrészt $A_n \cap (h - \frac{1}{n}, h + \frac{1}{n}) = \emptyset$, vagyis a $h$-nak van olyan környezete, amely egyetlen $A_n$-beli pontot sem tartalmaz, így $h$ **nem** lehet torlódási pontja $A_n$-nek. Ellentmondás!
   Tehát minden $n \in \mathbb{N}$-re $A_n$ véges.

3. **$H$ megszámlálhatóan végtelen.**
   - Mivel $H$-nak van torlódási pontja ($h$), $H$ végtelen halmaz (véges halmaznak nincs torlódási pontja).
   - Mivel $H = (H \cap \{h\}) \cup \bigcup_{n=1}^\infty A_n$, így $H$ megszámlálhatóan sok véges halmaz uniója, vagyis megszámlálható. Összesítve: $H$ megszámlálhatóan végtelen.

4. **Konvergens sorozatba rendezés.** Bontsuk fel $H \setminus \{h\}$-t páronként diszjunkt véges halmazokra: legyen $B_1 = A_1$, és minden $k \ge 2$-re $B_k = A_k \setminus A_{k-1}$. Ekkor minden $B_k$ véges, páronként diszjunktak, és $\bigcup_{k=1}^\infty B_k = H \setminus \{h\}$ (amely végtelen, tehát végtelen sok $B_k$ nemüres).
   Rendezzük sorozatba $H$-t a következő módon:
   - ha $h \in H$, legyen $x_1 = h$;
   - ezt követően soroljuk fel sorban a $B_1, B_2, B_3, \dots$ nemüres rétegek elemeit (mindegyikben tetszőleges sorrendben; az üres rétegeket átugorjuk).
   Így $H$ minden eleme pontosan egyszer szerepel az $(x_n)_{n=1}^\infty$ sorozatban (tehát $n \mapsto x_n$ bijekció $\mathbb{N}$ és $H$ között).

5. **Bizonyítás arra, hogy $\lim_{n \to \infty} x_n = h$.** Legyen $\varepsilon > 0$ tetszőleges. Válasszunk az arkhimédészi axióma szerint $N \in \mathbb{N}$-et úgy, hogy $\frac{1}{N} < \varepsilon$. A konstrukció szerint $x_1$ (ha $x_1 = h$) után az első véges sok helyre kerül a véges sok elemet tartalmazó $A_N = \bigcup_{k=1}^N B_k$ halmaz összes eleme. Legyen $n_0$ az az index, amely után már csak $\bigcup_{k > N} B_k = (H \setminus \{h\}) \setminus A_N$-beli elemek következnek (tehát $n_0 = 1 + |A_N|$, ha $h \in H$, illetve $n_0 = |A_N|$, ha $h \notin H$). Ekkor minden $n > n_0$-ra $x_n \notin A_N$ és $x_n \neq h$, tehát
   $$|x_n - h| < \frac{1}{N} < \varepsilon.$$
   Ez pontosan azt jelenti, hogy $\lim_{n \to \infty} x_n = h$. $\blacksquare$

::: elmelet
**Elméleti háttér — Bolzano–Weierstrass-tétel, rétegezés és tetszőleges felsorolás.**

*Bolzano–Weierstrass-tétel (halmazokra).* Minden korlátos, végtelen $S \subseteq \mathbb{R}$ halmaznak létezik legalább egy torlódási pontja. (Ha a korlátosságot elhagyjuk, hamis: $\mathbb{N}$-nek nincs torlódási pontja.)

*Kettős megjegyzés a sorozatba rendezésről.* Vajon egy ilyen $H$ halmaz **bármely** bijektív $(y_n)$ felsorolása konvergál $h$-hoz? **Igen!** Valóban: adott $\varepsilon > 0$-ra továbbra is véges a $H \setminus (h - \varepsilon, h + \varepsilon)$ halmaz, és mivel egy bijektív felsorolásban minden elem csak **egyszer** fordul elő, ez a véges sok „távoli” elem csak véges sok indexen jelenhet meg! Egy $n_0$ küszöb után már csak a $(h - \varepsilon, h + \varepsilon)$ környezet elemei maradhatnak hátra. (Itt a feladatban a rétegenkénti felsorolás előnye, hogy kifejezetten megmutatja a véges kezdőszeletek szerkezetét.)

*Mi történik két vagy több torlódási pont esetén?* Ha $H$-nak két torlódási pontja van (pl. $H = \{1/n : n \in \mathbb{N}\} \cup \{1 + 1/n : n \in \mathbb{N}\}$), akkor $H$ továbbra is megszámlálható, de **egyetlen** bijektív sorozatba rendezése sem konvergálhat (mivel két sűrűsödési pontja is lenne). Az általános **Cantor–Bendixson-féle** gondolat alapján: minden olyan korlátos halmaz is megszámlálható, amelynek csak megszámlálhatóan sok torlódási pontja van.
:::

## 92. feladat

Bizonyítsuk be, hogy ha $f : \mathbb{R} \to \mathbb{R}$ periodikus és $\lim\limits_{x \to \infty} f(x) = 0$, akkor $f$ azonosan $0$.

**Megoldás.**

Mivel $f$ periodikus, létezik olyan $p \neq 0$ periódus, hogy $f(x + p) = f(x)$ minden $x \in \mathbb{R}$-re. Ha $p < 0$, akkor $f(x - p) = f\bigl((x - p) + p\bigr) = f(x)$ miatt $-p > 0$ is periódus, így feltehető, hogy $p > 0$.

Teljes indukcióval minden $n \in \mathbb{N}$-re igaz, hogy $f(x + np) = f(x)$ minden $x \in \mathbb{R}$-re ($n = 1$-re a definíció, és $f(x + (n + 1)p) = f((x + np) + p) = f(x + np) = f(x)$).

Rögzítsünk egy tetszőleges $x \in \mathbb{R}$ valós számot. Igazoljuk, hogy $f(x) = 0$ — kétféleképpen is bemutatjuk:

*1. módszer (Heine-féle átviteli elvvel):*
Tekintsük az $x_n = x + np$ ($n \in \mathbb{N}$) sorozatot. Mivel $p > 0$, teljesül, hogy $\lim_{n \to \infty} x_n = +\infty$. Mivel $\lim_{t \to +\infty} f(t) = 0$, az átviteli elv szerint
$$\lim_{n \to \infty} f(x_n) = 0.$$
Másrészt $f(x_n) = f(x + np) = f(x)$ minden $n \in \mathbb{N}$-re, tehát az $(f(x_n))$ sorozat konstans $f(x)$, így határértéke egyben $f(x)$ is. A határérték egyértelműsége miatt $f(x) = 0$.

*2. módszer (közvetlenül $\varepsilon$–$K$ definícióval):*
Legyen $\varepsilon > 0$ tetszőleges. Mivel $\lim_{t \to +\infty} f(t) = 0$, van olyan $K \in \mathbb{R}$, hogy minden $t > K$-ra $|f(t)| < \varepsilon$. Az arkhimédészi axióma szerint létezik olyan $n \in \mathbb{N}$, hogy $n > \frac{K - x}{p}$, azaz $x + np > K$. Ekkor
$$|f(x)| = |f(x + np)| < \varepsilon.$$
Mivel $|f(x)| < \varepsilon$ minden $\varepsilon > 0$-ra fennáll, szükségképpen $|f(x)| = 0$, tehát $f(x) = 0$.

Mivel $x \in \mathbb{R}$ tetszőleges volt, $f(x) = 0$ minden $x \in \mathbb{R}$-re, vagyis $f \equiv 0$. $\blacksquare$

::: elmelet
**Elméleti háttér — periodikus függvények viselkedése a végtelenben.**

*Általános tétel.* Ha $f : \mathbb{R} \to \mathbb{R}$ periodikus és létezik $\lim_{x \to +\infty} f(x) = L \in \overline{\mathbb{R}}$ (akár véges, akár $\pm\infty$), akkor $L$ kényszerűen véges és $f$ **konstans**: $f(x) \equiv L$. *Indoklás:* minden rögzített $x$-re az $x_n = x + np \to +\infty$ sorozat mentén $f(x_n) = f(x)$ állandó, így $f(x) = L \in \mathbb{R}$ (konstans sorozat nem tarthat $\pm\infty$-hez).

*Összefüggés a sűrűn periodikus és skálainvariáns függvényekkel.* Az „egy jól választott sorozaton $f$ konstans, és a sorozat egy olyan pontba tart, ahol a határérték ismert” elv gyakori bizonyítási sablon:
- Ha $f$ folytonos a $0$-ban és $f(x) = f(x/2)$ minden $x$-re, akkor $f(x) = f(x/2^n) \to f(0)$, tehát $f \equiv f(0)$ konstans.
- Ha $f$ folytonos $\mathbb{R}$-en és minden $\alpha > 0$ (esetleg csak két, egymáshoz képest irracionális arányú $p_1, p_2$ szám) periódusa $f$-nek, akkor $f$ konstans (mivel $\{k p_1 + m p_2 : k, m \in \mathbb{Z}\}$ sűrű $\mathbb{R}$-ben).
:::

## 93. feladat

$$\lim_{x \to 1} \frac{\sqrt[359]{x} - 1}{\sqrt[5]{x} - 1} = ?$$

**Megoldás.**

Az $x \to 1$ határérték vizsgálatakor elég az $x > 0$ pontokat tekinteni (mert $1$ egy $\delta = \frac{1}{2}$ sugarú környezete $(1/2, 3/2) \subset (0, +\infty)$, ráadásul a nevező miatt $x \neq 1$).

Vezessünk be új változót a két gyökkitevő közös többszörösével! Mivel $359$ és $5$ relatív prímek (sőt mindkettő prím), $\operatorname{lkkt}(359, 5) = 5 \cdot 359 = 1795$. Legyen
$$t = \sqrt[1795]{x} = x^{1/1795} \qquad (x > 0).$$
Ekkor:
$$\sqrt[359]{x} = x^{1/359} = \bigl(x^{1/1795}\bigr)^5 = t^5, \qquad \sqrt[5]{x} = x^{1/5} = \bigl(x^{1/1795}\bigr)^{359} = t^{359}.$$
Ellenőrizzük az összetett függvény határértékére vonatkozó tétel feltételeit:
- Az $x \mapsto \sqrt[1795]{x}$ függvény folytonos $1$-ben, így $\lim_{x \to 1} t = \sqrt[1795]{1} = 1$.
- Továbbá szigorúan monoton növekvő (tehát injektív), így $x \neq 1 \implies t \neq 1$! (Ezért megengedett a helyettesítés anélkül, hogy a külső függvény $1$-beli értékét vizsgálni kellene.)

Ezek alapján a kérdéses határérték visszavezethető $t \to 1$-re:
$$\lim_{x \to 1} \frac{\sqrt[359]{x} - 1}{\sqrt[5]{x} - 1} = \lim_{t \to 1} \frac{t^5 - 1}{t^{359} - 1}.$$
Használjuk az $a^k - b^k$ azonosságot ($t \neq 1$ mellett):
$$t^5 - 1 = (t - 1)\bigl(t^4 + t^3 + t^2 + t + 1\bigr),$$
$$t^{359} - 1 = (t - 1)\bigl(t^{358} + t^{357} + \dots + t + 1\bigr).$$
Egyszerűsítve $(t - 1) \neq 0$-val ($t \neq 1$):
$$\frac{t^5 - 1}{t^{359} - 1} = \frac{1 + t + t^2 + t^3 + t^4}{1 + t + t^2 + \dots + t^{358}}.$$
Most már mind a számláló, mind a nevező polinom, így folytonosak $t = 1$-ben, és a nevező határértéke $359 \neq 0$:
$$\lim_{t \to 1} \frac{1 + t + t^2 + t^3 + t^4}{1 + t + \dots + t^{358}} = \frac{\underbrace{1 + 1 + \dots + 1}_{5\text{ db}}}{\underbrace{1 + 1 + \dots + 1}_{359\text{ db}}} = \mathbf{\frac{5}{359}}.$$

::: elmelet
**Elméleti háttér — az összetett függvény határértéke és az „egyes pontozott környezet” feltétele.**

*Összetett függvény határértéke.* Legyen $\lim_{x \to \alpha} \varphi(x) = b$ ($b \in \mathbb{R}$) és $\lim_{t \to b} g(t) = c$. Ekkor $\lim_{x \to \alpha} g(\varphi(x)) = c$, ha teljesül az alábbi két elégséges feltétel valamelyike:
1. $\alpha$-nak létezik olyan $\dot{U}$ pontozott környezete, hogy $\varphi(x) \neq b$ minden $x \in \dot{U} \cap D(\varphi)$-re (tipikusan: ha $\varphi$ injektív, mint itt a $x \mapsto \sqrt[1795]{x}$); **vagy**
2. $g$ folytonos a $b$ pontban (ekkor $c = g(b)$).

*Miért romolhat el a helyettesítés e feltételek nélkül?* Ha a belső függvény felveszi a $b$ értéket $\alpha$ közelében (pl. $\varphi(x) = x \sin \frac{1}{x} \to 0$ vagy a Riemann-függvény $R(x) \to 0$) és $g$ szakad $b$-ben (pl. $g(t) = \operatorname{sgn}^2 t$, ahol $g(0) = 0$, de $\lim_{t\to 0} g(t) = 1$), akkor $g(\varphi(x))$-nek nem biztos, hogy $c$ a határértéke (ld. 87. feladat).

*Általános képlet és kapcsolat a deriválttal.* Bármely $m, n \in \mathbb{N}$-re $t = x^{1/(mn)}$ helyettesítéssel
$$\lim_{x \to 1} \frac{\sqrt[m]{x} - 1}{\sqrt[n]{x} - 1} = \lim_{t \to 1} \frac{t^n - 1}{t^m - 1} = \frac{n}{m} = \frac{1/m}{1/n}.$$
A differenciálszámításban látni fogjuk, hogy $\lim_{x \to 1} \frac{x^\alpha - 1}{x - 1} = (x^\alpha)'|_{x=1} = \alpha$, amiből tetszőleges $\alpha, \beta \in \mathbb{R} \setminus \{0\}$-ra $\lim_{x \to 1} \frac{x^\alpha - 1}{x^\beta - 1} = \frac{\alpha}{\beta}$.
:::

## 94. feladat

Hol folytonosak? a) $R(x)$, a Riemann fv. (ld. 87-es feladat),

b) $f(x) = \begin{cases} 3x + 7 & \text{ha } x \in \mathbb{Q} \\ 4x & \text{ha } x \notin \mathbb{Q}, \end{cases}$ c) $g(x) = \begin{cases} x^2[1/x] & \text{ha } x \neq 0 \\ 0 & \text{ha } x = 0. \end{cases}$

**Megoldás.**

**a) A Riemann-függvény $R(x)$:**
Emlékeztető a definícióra: $R(x) = \frac{1}{q}$, ha $x = \frac{p}{q} \in \mathbb{Q}$ egyszerűsíthetetlen tört ($q \in \mathbb{N}, \gcd(|p|, q) = 1$; speciálisan $R(0) = 1$), és $R(x) = 0$, ha $x \in \mathbb{R} \setminus \mathbb{Q}$.

A 87. feladatban igazoltuk, hogy **minden** $a \in \mathbb{R}$ pontban létezik a határérték, és $\lim_{x \to a} R(x) = 0$.
Mivel $a$ minden $a \in \mathbb{R}$-re torlódási pontja $D(R) = \mathbb{R}$-nek, $R$ pontosan ott folytonos, ahol a határérték egyenlő a helyettesítési értékkel:
$$\lim_{x \to a} R(x) = R(a) \iff 0 = R(a) \iff a \in \mathbb{R} \setminus \mathbb{Q}.$$
Tehát **$R(x)$ pontosan az irracionális pontokban folytonos** (a racionális pontokban megszüntethető szakadása van).

**b) Szétválasztott racionális/irracionális lineáris függvény:**
Először vizsgáljuk az $a \in \mathbb{R}$ helyeken a két ág egyezését: $3a + 7 = 4a \iff a = 7$.

- **Ha $a \neq 7$:** akkor $3a + 7 \neq 4a$. Mivel mind $\mathbb{Q}$, mind $\mathbb{R} \setminus \mathbb{Q}$ sűrű $\mathbb{R}$-ben, választhatunk olyan $r_n \in \mathbb{Q} \setminus \{a\}$ és $s_n \in (\mathbb{R} \setminus \mathbb{Q}) \setminus \{a\}$ sorozatokat, amelyekre $r_n \to a$ és $s_n \to a$ (például $r_n = \frac{[na]}{n}$ vagy kicsit eltolva hogy $\neq a$, és $s_n$ az irracionális eltolással; még konkrétabban: ha $a \in \mathbb{Q}$, legyen $r_n = a + \frac{1}{n} \in \mathbb{Q}$, $s_n = a + \frac{\sqrt{2}}{n} \notin \mathbb{Q}$; ha $a \notin \mathbb{Q}$, legyen $r_n = \frac{[na]}{n} \in \mathbb{Q}$, $s_n = a + \frac{1}{n} \notin \mathbb{Q}$). Ekkor:
  $$f(r_n) = 3r_n + 7 \xrightarrow{n \to \infty} 3a + 7, \qquad f(s_n) = 4s_n \xrightarrow{n \to \infty} 4a.$$
  Mivel $3a + 7 \neq 4a$, az átviteli elv szerint $\lim_{x \to a} f(x)$ **nem is létezik**, így $f$ nem folytonos $a$-ban (másodfajú szakadása van).

- **Ha $a = 7$:** ekkor $f(7) = 3 \cdot 7 + 7 = 28$ (és $4 \cdot 7 = 28$ is). Tetszőleges $x \in \mathbb{R}$-re:
  - ha $x \in \mathbb{Q}$, akkor $|f(x) - 28| = |3x + 7 - 28| = 3|x - 7| \le 4|x - 7|$;
  - ha $x \notin \mathbb{Q}$, akkor $|f(x) - 28| = |4x - 28| = 4|x - 7|$.
  Tehát minden $x \in \mathbb{R}$-re teljesül: $|f(x) - 28| \le 4|x - 7|$. Adott $\varepsilon > 0$-hoz $\delta = \frac{\varepsilon}{4}$ választással $|x - 7| < \delta \implies |f(x) - f(7)| < 4 \cdot \frac{\varepsilon}{4} = \varepsilon$.

Tehát **$f$ pontosan az $x = 7$ pontban folytonos**.

**c) $g(x) = x^2[1/x]$ ($x \neq 0$), $g(0) = 0$:**
Először vizsgáljuk meg a két esetet külön: $x = 0$, illetve $x \neq 0$.

1. **Az $x_0 = 0$ pontban:** minden $x \neq 0$-ra az egészrész definíciója szerint $\frac{1}{x} - 1 < \left[\frac{1}{x}\right] \le \frac{1}{x}$. Mivel $x^2 > 0$, szorozhatunk vele az egyenlőtlenség irányának megtartásával:
   $$x - x^2 < x^2\left[\frac{1}{x}\right] \le x \implies -|x| - x^2 \le x - x^2 < g(x) \le x \le |x| + x^2,$$
   azaz $|g(x)| \le |x| + x^2$. Mivel $\lim_{x \to 0} (|x| + x^2) = 0 = g(0)$, a rendőrelv szerint $\lim_{x \to 0} g(x) = 0 = g(0)$. Tehát **$g$ folytonos a $0$-ban**.

2. **Ha $x_0 \neq 0$ és $\frac{1}{x_0} \notin \mathbb{Z}$:** ekkor $m < \frac{1}{x_0} < m + 1$ valamely $m = \left[\frac{1}{x_0}\right] \in \mathbb{Z}$-re. A $x \mapsto \frac{1}{x}$ függvény $x_0 \neq 0$-ban folytonos, ezért van $x_0$-nak olyan $\delta > 0$ környezete (amely nem tartalmazza a $0$-t), hogy minden $x \in (x_0 - \delta, x_0 + \delta)$-ra továbbra is $m < \frac{1}{x} < m + 1$. Ezen a környezeten tehát $\left[\frac{1}{x}\right] = m$ konstans, és így $g(x) = m x^2$ polinom, ami folytonos $x_0$-ban.

3. **Ha $x_0 = \frac{1}{k}$ ($k \in \mathbb{Z} \setminus \{0\}$):** ekkor $\frac{1}{x_0} = k \in \mathbb{Z}$, és $g(1/k) = k \cdot \frac{1}{k^2} = \frac{1}{k}$.
   - Ha $k \ge 1$:
     - Balról ($\frac{1}{k+1} < x < \frac{1}{k}$): $k < \frac{1}{x} < k + 1 \implies [1/x] = k$, tehát $g(x) = k x^2 \xrightarrow{x \to 1/k - 0} \frac{1}{k}$.
     - Jobbról ($\frac{1}{k} < x < \frac{1}{k-1}$, illetve $k = 1$-re $x > 1$): $k - 1 < \frac{1}{x} < k \implies [1/x] = k - 1$, tehát $g(x) = (k - 1)x^2 \xrightarrow{x \to 1/k + 0} \frac{k - 1}{k^2}$.
     Mivel $\frac{1}{k} - \frac{k - 1}{k^2} = \frac{1}{k^2} \neq 0$, a két féloldali határérték különbözik: **nem folytonos**.
   - Ha $k \le -1$ (írjuk $k = -m$, $m \in \mathbb{N}$, tehát $x_0 = -\frac{1}{m} < 0$):
     - Balról ($-\frac{1}{m-1} < x < -\frac{1}{m}$, illetve $m = 1$-re $x < -1$): $-m < \frac{1}{x} < -m + 1 \implies [1/x] = -m = k$, tehát $g(x) = kx^2 \xrightarrow{x \to 1/k - 0} \frac{1}{k}$.
     - Jobbról ($-\frac{1}{m} < x < -\frac{1}{m+1}$): $-(m + 1) < \frac{1}{x} < -m \implies [1/x] = -(m + 1) = k - 1$, tehát $g(x) = (k - 1)x^2 \xrightarrow{x \to 1/k + 0} \frac{k - 1}{k^2}$.
     Itt is $\frac{1}{k} \neq \frac{k - 1}{k^2}$, tehát **nem folytonos** (balról folytonos, jobbról ugrik).

Összességében **$g$ folytonos $\mathbb{R} \setminus \left\{\frac{1}{k} : k \in \mathbb{Z} \setminus \{0\}\right\}$-n** (beleértve a $0$-t is!), és az $x = \frac{1}{k}$ ($k \in \mathbb{Z} \setminus \{0\}$) pontokban elsőfajú szakadása (ugrása) van.

::: elmelet
**Elméleti háttér — folytonosság szakaszonkénti / sűrű halmazos definícióknál.**

*Általános elv a b) típushoz.* Ha $h_1, h_2 : \mathbb{R} \to \mathbb{R}$ folytonosak, és
$$f(x) = \begin{cases} h_1(x), & x \in \mathbb{Q}, \\ h_2(x), & x \in \mathbb{R} \setminus \mathbb{Q}, \end{cases}$$
akkor $f$ pontosan azokban az $a \in \mathbb{R}$ pontokban folytonos, ahol $h_1(a) = h_2(a)$ (azaz a két függvény grafikonjának metszéspontjainál). *Bizonyítás:* a $\mathbb{Q}$ és $\mathbb{R} \setminus \mathbb{Q}$ halmazok sűrűsége miatt az átviteli elv csak akkor teljesülhet, ha $h_1(a) = h_2(a)$; ha pedig ez fennáll, akkor $|f(x) - f(a)| \le \max\bigl(|h_1(x) - h_1(a)|,\ |h_2(x) - h_2(a)|\bigr)$, és elég a $\min(\delta_1, \delta_2)$ választás. (Speciálisan $h_1 \equiv 1, h_2 \equiv 0$ adja a sehol sem folytonos Dirichlet-függvényt; $h_1(x) = x^2, h_2(x) = x$ csak $0$-ban és $1$-ben folytonos.)

*Miért folytonos $x^2[1/x]$ a $0$-ban, míg $x[1/x]$ nem?*
- Az $x[1/x]$ kifejezésben $x$ csak első hatványon van, így a $\frac{1}{x} - 1 < [1/x] \le \frac{1}{x}$ egyenlőtlenség megszorzása $1 - x < x[1/x] \le 1$-et ad, tehát $\lim_{x\to 0} x[1/x] = 1$. Mivel a $0$-ban a határozatlanságot $x \cdot \frac{1}{x} \to 1$ okozza, egy plusz $x$ szorzó ($x^2[1/x]$) ezt nullává teszi, és így folytonossá kiegészíthető a $0$-ban — annak ellenére, hogy a $0$ minden környezetében végtelen sok ugrási hely ($\frac{1}{k}$) van!

*Topológiai érdekesség (a folytonossági helyek halmaza).* Igazolható (Baire-féle kategóriaelmélet), hogy **nem létezik** olyan $\mathbb{R} \to \mathbb{R}$ függvény, amely pontosan $\mathbb{Q}$-ban folytonos és $\mathbb{R} \setminus \mathbb{Q}$-ban szakad; a Riemann-függvény azonban megmutatja, hogy a fordítottja ($\mathbb{R} \setminus \mathbb{Q}$-ban folytonos, $\mathbb{Q}$-ban szakad) lehetséges!
:::

## 95. feladat

Bizonyítsuk be, hogy ha $R(x)$ a Riemann függvény, akkor a $\lim\limits_{x \to 0} \dfrac{R(x)}{x}$ határérték nem létezik.

**Megoldás.**

Alkalmazzuk a **Heine-féle átviteli elvet**: ha a határérték létezne és egyenlő volna valamilyen $L \in \overline{\mathbb{R}}$-rel, akkor minden $x_n \to 0$ ($x_n \neq 0$) sorozatra $\frac{R(x_n)}{x_n} \to L$ teljesülne. Mutassunk két $0$-hoz tartó (nullát nem tartalmazó) sorozatot, amelyek mentén a hányados különböző határértékekhez tart!

1. **Racionális sorozat:** legyen $x_n = \frac{1}{n}$ ($n \in \mathbb{N}$). Ekkor $x_n \neq 0$, $x_n \to 0$, és mivel $\frac{1}{n}$ már egyszerűsíthetetlen tört ($n$ nevezővel), $R(x_n) = \frac{1}{n}$. Így minden $n \in \mathbb{N}$-re:
   $$\frac{R(x_n)}{x_n} = \frac{1/n}{1/n} = 1 \xrightarrow{n \to \infty} 1.$$

2. **Irracionális sorozat:** legyen $y_n = \frac{\sqrt{2}}{n}$ ($n \in \mathbb{N}$). Mivel $\sqrt{2} \notin \mathbb{Q}$, minden $y_n$ is irracionális, tehát $R(y_n) = 0$. Ekkor $y_n \neq 0$, $y_n \to 0$, és minden $n \in \mathbb{N}$-re:
   $$\frac{R(y_n)}{y_n} = \frac{0}{\sqrt{2}/n} = 0 \xrightarrow{n \to \infty} 0.$$

Mivel két $0$-hoz tartó sorozat mentén a hányados különböző határértékekhez ($1$-hez, illetve $0$-hoz) tart, a határérték egyértelműsége és az átviteli elv miatt $\lim_{x \to 0} \frac{R(x)}{x}$ **nem létezik** (sem véges, sem végtelen értelemben). $\blacksquare$

*(Kiegészítés: mivel $x_n = -\frac{1}{n} \to 0^-$ mentén $\frac{R(x_n)}{x_n} = \frac{1/n}{-1/n} = -1$, míg $y_n = -\frac{\sqrt{2}}{n} \to 0^-$ mentén $0$, még egyik egyoldali határérték sem létezik.)*

::: elmelet
**Elméleti háttér — határérték nemlétezése és $R(x)$ differenciálhatatlansága.**

*A nemlétezés igazolásának szabványos receptje.* Ha $\lim_{x \to \alpha} f(x)$ nemlétezését akarjuk bizonyítani az átviteli elvvel, két lehetőségünk van:
1. találunk két $\alpha$-hoz tartó ($\alpha$-tól különböző elemekből álló) sorozatot eltérő határértékekkel (ahogy itt az $1$ és $0$);
2. találunk egyetlen $\alpha$-hoz tartó sorozatot, amelyre $(f(x_n))$ eleve nem konvergál (pl. $\frac{R(x)}{x}$ esetén $z_{2k} = \frac{1}{2k}$, $z_{2k-1} = \frac{\sqrt{2}}{2k-1}$ egyetlen sorozatban váltogatva $1, 0, 1, 0, \dots$-t ad).

*Miért érdekes a $\frac{R(x)}{x}$ viszony?* Azt méri, hogy $R(x)$ milyen gyorsan csökken $0$-hoz képest: $\lim_{x\to 0} R(x) = 0$, de nem elég gyorsan ahhoz, hogy $\frac{R(x)}{x} \to 0$ legyen (az $1/n$ pontokban $R(x) = x$, így a hányados $1$ marad!). Még érdekességképpen: bár $R(x)$ minden irracionális pontban folytonos, mégis **egyetlen pontban sem differenciálható**. A racionálisokban a szakadás miatt nyilván nem; egy irracionális $a$-ban pedig a differenciahányados $\frac{R(x) - R(a)}{x - a} = \frac{R(x)}{x - a}$, amely irracionális $x$-ek mentén $0$, míg Dirichlet diofantoszi approximációs tétele szerint végtelen sok $\frac{p}{q}$ racionálisra $|a - \frac{p}{q}| < \frac{1}{q^2}$, így azokon $\left|\frac{R(p/q)}{p/q - a}\right| > \frac{1/q}{1/q^2} = q \to \infty$!
:::

## 96. feladat

A folytonosság definíciója alapján adjunk meg $\varepsilon > 0$-hoz alkalmas $\delta_\varepsilon$-t

a) $\dfrac{x + 1}{x - 1}$, $a = 2$; b) $\dfrac{1}{\sqrt{x} + 1}$, $a = 1$.

**Megoldás.**

A cél: adott $\varepsilon > 0$-hoz olyan $\delta_\varepsilon > 0$-t találni, hogy minden $x \in D(f)$, $|x - a| < \delta_\varepsilon$ esetén teljesüljön $|f(x) - f(a)| < \varepsilon$.

**a) $f(x) = \dfrac{x + 1}{x - 1}$, $a = 2$:**
Értelmezési tartomány: $D(f) = \mathbb{R} \setminus \{1\}$, és $f(2) = \frac{2 + 1}{2 - 1} = 3$. Alakítsuk át a különbséget ($x \neq 1$):
$$|f(x) - f(2)| = \left|\frac{x + 1}{x - 1} - 3\right| = \left|\frac{(x + 1) - 3(x - 1)}{x - 1}\right| = \left|\frac{-2x + 4}{x - 1}\right| = \frac{2|x - 2|}{|x - 1|}.$$
Ahhoz, hogy a nevezőt alulról pozitív konstanssal becsüljük (távol tartsuk $x$-et az $1$-től), írjuk elő először, hogy $|x - 2| < \frac{1}{2}$ (azaz $x \in (\frac{3}{2}, \frac{5}{2}) \subset D(f)$). Ekkor a háromszög-egyenlőtlenségből (vagy közvetlenül: $x > \frac{3}{2} \implies x - 1 > \frac{1}{2}$):
$$|x - 1| = |1 + (x - 2)| \ge 1 - |x - 2| > 1 - \frac{1}{2} = \frac{1}{2}.$$
Tehát $|x - 2| < \frac{1}{2}$ esetén:
$$|f(x) - f(2)| = \frac{2|x - 2|}{|x - 1|} < \frac{2|x - 2|}{1/2} = 4|x - 2|.$$
Azt akarjuk, hogy $4|x - 2| < \varepsilon$ (sőt elég $\le \varepsilon$ is, de a szigorúhoz $|x - 2| < \frac{\varepsilon}{4}$), ami teljesül, ha mindkét feltétel fennáll:
$$\delta_\varepsilon = \min\left\{\frac{1}{2},\ \frac{\varepsilon}{4}\right\}.$$
*Ellenőrzés:* ha $|x - 2| < \delta_\varepsilon$, akkor egyrészt $|x - 2| < \frac{1}{2}$ (így $x \neq 1$, tehát $x \in D(f)$ és $|x - 1| > \frac{1}{2}$), másrészt $|x - 2| < \frac{\varepsilon}{4}$, így $|f(x) - 3| < 4|x - 2| < 4 \cdot \frac{\varepsilon}{4} = \varepsilon$.

**b) $f(x) = \dfrac{1}{\sqrt{x} + 1}$, $a = 1$:**
Értelmezési tartomány: $D(f) = [0, +\infty)$, és $f(1) = \frac{1}{\sqrt{1} + 1} = \frac{1}{2}$. Tetszőleges $x \ge 0$-ra közös nevezőre hozva és gyöktelenítve (használva, hogy $(\sqrt{x} - 1)(\sqrt{x} + 1) = x - 1$):
$$|f(x) - f(1)| = \left|\frac{1}{\sqrt{x} + 1} - \frac{1}{2}\right| = \left|\frac{2 - (\sqrt{x} + 1)}{2(\sqrt{x} + 1)}\right| = \frac{|\sqrt{x} - 1|}{2(\sqrt{x} + 1)} = \frac{|x - 1|}{2(\sqrt{x} + 1)^2}.$$
Mivel minden $x \ge 0$-ra $\sqrt{x} \ge 0$, így $\sqrt{x} + 1 \ge 1$, tehát $(\sqrt{x} + 1)^2 \ge 1$, a nevező alulról $2 \cdot 1 = 2$-vel becsülhető **minden** $x \in D(f)$-re:
$$|f(x) - f(1)| \le \frac{|x - 1|}{2}.$$
Így itt előzetes korlátozásra sincs szükség, megfelelő választás a
$$\delta_\varepsilon = 2\varepsilon.$$
*Ellenőrzés:* ha $x \in [0, +\infty)$ és $|x - 1| < 2\varepsilon$, akkor $|f(x) - \frac{1}{2}| \le \frac{|x - 1|}{2} < \frac{2\varepsilon}{2} = \varepsilon$.

::: elmelet
**Elméleti háttér — az $\varepsilon$–$\delta$ becslés módszertana és az egyenletes folytonosság.**

*Általános becslési recept:*
1. Kiemeljük $|f(x) - f(a)|$-ból az $|x - a|$ tényezőt: $|f(x) - f(a)| = |x - a| \cdot |g(x)|$ (közös nevezővel, szorzattá bontással vagy gyöktelenítéssel).
2. A $|g(x)|$ tényezőt **felülről** becsüljük egy $C > 0$ konstanssal az $a$ egy rögzített $r > 0$ sugarú környezetében. Törtnél ehhez a nevezőt kell **alulról** becsülni pozitív számmal!
3. Választjuk a $\delta_\varepsilon = \min\bigl\{r,\ \frac{\varepsilon}{C}\bigr\}$ küszöböt.

*Összehasonlítás: egyenletes folytonosság.* A b) feladat függvénye az egész $[0, +\infty)$ értelmezési tartományon kielégíti a $|f(x) - f(y)| \le \frac{1}{2}|x - y|$ **Lipschitz-feltételt** ($\forall x, y \ge 0$, hiszen $\frac{|x - y|}{(\sqrt{x}+\sqrt{y})(\sqrt{x}+1)(\sqrt{y}+1)}$? — pontosabban a deriváltja korlátos: $|f'(x)| = \frac{1}{2\sqrt{x}(\sqrt{x}+1)^2}$ a $0$-ban még $\infty$-hez tart! Vigyázat: a b)-ben csak $a = 1$-nél volt $\frac{1}{2}$ a szorzó, a $0$ közelében $|f(x) - f(0)| = \frac{\sqrt{x}}{\sqrt{x}+1}$ már nem Lipschitz $0$-ban, bár Heine tétele szerint minden $[0, K]$-n — sőt $\lim_{\infty} f = 0$ miatt az egész $[0, \infty)$-en — *egyenletesen* folytonos!). Az a) függvénye viszont az $x = 1$ pólus közelében meredekedik, ezért a $(1, 3)$-on nem egyenletesen folytonos: ott a $\delta_\varepsilon$ szükségszerűen zsugorodik, ahogy $a \to 1^+$.
:::

## 97. feladat

a) Tegyük föl, hogy $f$ folytonos és $g$ nem folytonos $a$-ban. Mi mondható $f + g$-ről és $f \cdot g$-ről?

b) Tegyük föl, hogy $f$ és $g$ közül egyik sem folytonos $a$-ban. Mi mondható $f + g$-ről és $f \cdot g$-ről?

c) Tegyük föl, hogy $f + g$ és $f - g$ folytonos $a$-ban. Mit állíthatunk $f$ és $g$ folytonosságáról?

**Megoldás.**

*(Feltesszük, hogy $f$ és $g$ az $a$ pont egy közös környezetében értelmezve vannak, hogy $f + g$, $f - g$, $f \cdot g$ értelmesek legyenek $a$-ban és közelében.)*

**a) $f$ folytonos, $g$ nem folytonos $a$-ban:**
- **$f + g$ biztosan nem folytonos $a$-ban.**
  *Indoklás (indirekt):* ha $h = f + g$ folytonos volna $a$-ban, akkor mivel két folytonos függvény különbsége is folytonos $a$-ban, a $g = (f + g) - f = h - f$ függvény is folytonos lenne $a$-ban — ellentmondás!
- **$f \cdot g$ folytonossága függ $f(a)$ értékétől:**
  - *Ha $f(a) \neq 0$, akkor $f \cdot g$ biztosan nem folytonos $a$-ban.* Valóban, mivel $f$ folytonos $a$-ban és $f(a) \neq 0$, az előjeltartó tulajdonság miatt van $a$-nak egy $U$ környezete, amelyen $f(x) \neq 0$. Ha $p = f \cdot g$ folytonos volna $a$-ban, akkor ezen a környezeten $g = \frac{f \cdot g}{f} = \frac{p}{f}$ két folytonos függvény hányadosaként (nem nulla nevezővel) folytonos lenne $a$-ban — ellentmondás!
  - *Ha $f(a) = 0$, akkor $f \cdot g$ lehet folytonos is, és nem folytonos is!*
    - *Lehet folytonos:* $f(x) = x$, $g(x) = \operatorname{sgn} x$, $a = 0$. Ekkor $f$ folytonos, $g$ nem folytonos $0$-ban, és $(f \cdot g)(x) = x\operatorname{sgn} x = |x|$ folytonos $0$-ban. (Ugyanígy pl. $f(x) = x$, $g = D$ a Dirichlet-függvény: $x D(x)$ folytonos a $0$-ban.)
    - *Lehet nem folytonos:* $f(x) = x$, $g(x) = \begin{cases} \frac{1}{x}, & x \neq 0, \\ 0, & x = 0, \end{cases}$ és $a = 0$. Ekkor $f$ folytonos $0$-ban, $g$ nem, és $(f \cdot g)(x) = \begin{cases} 1, & x \neq 0, \\ 0, & x = 0, \end{cases}$ ami nem folytonos a $0$-ban (megszüntethető szakadás).

**b) Sem $f$, sem $g$ nem folytonos $a$-ban:**
Sem $f + g$-ről, sem $f \cdot g$-ről **nem állíthatunk semmi biztosat**: mindkettő lehet folytonos is, és nem folytonos is (minden négy kombináció előállítható).
- *Mindkettő folytonos:* legyen $f(x) = D(x)$ (Dirichlet-függvény) és $g(x) = 1 - D(x)$, $a = 0$ (vagy bármely $a$). Egyikük sem folytonos, de $f + g \equiv 1$ és $f \cdot g \equiv 0$ mindenütt folytonos! *(Ha egyetlen pontbeli szakadást akarunk: $f(x) = \operatorname{sgn} x$, $g(x) = -\operatorname{sgn} x$ esetén $f + g \equiv 0$ folytonos; $f(x) = g(x) = 2D(x) - 1$ esetén $f \cdot g \equiv 1$ folytonos, míg $f + g = 4D - 2$ nem folytonos.)*
- *Mindkettő nem folytonos:* legyen $f(x) = g(x) = \operatorname{sgn} x$, $a = 0$. Ekkor $(f + g)(x) = 2\operatorname{sgn} x$ és $(f \cdot g)(x) = \operatorname{sgn}^2 x = \begin{cases} 1, & x \neq 0, \\ 0, & x = 0 \end{cases}$ szintén szakad a $0$-ban.

**c) $f + g$ és $f - g$ is folytonos $a$-ban:**
Ekkor **$f$ és $g$ is biztosan folytonos $a$-ban**, mert mindkettő kifejezhető az összeg és a különbség lineáris kombinációjaként:
$$f(x) = \frac{(f + g)(x) + (f - g)(x)}{2}, \qquad g(x) = \frac{(f + g)(x) - (f - g)(x)}{2}.$$
Mivel két folytonos függvény összege, különbsége és $\frac{1}{2}$-szerese folytonos $a$-ban, $f$ és $g$ is folytonos $a$-ban. $\blacksquare$

::: elmelet
**Elméleti háttér — folytonosság megőrzése és visszavezetése algebrai műveletekkel.**

*Folytonos függvények algebrája.* Ha $f$ és $g$ folytonos az $a$ pontban, akkor $f \pm g$, $c \cdot f$, $f \cdot g$, valamint $g(a) \neq 0$ esetén $\frac{f}{g}$ is folytonos $a$-ban. (Az a) és c) részekben használt „inverz következtetések” pontosan ezeket a tételeket használják visszafelé: $g = (f+g) - f$, illetve $g = (fg)/f$.)

*Mikor „gyógyíthatja meg” a szorzás a szakadást? („Nullába tartó $\times$ korlátos” elv).* Ha $f$ folytonos $a$-ban és $f(a) = 0$, $g$ pedig nem folytonos $a$-ban, de **korlátos** $a$ egy környezetében ($\exists M, r > 0 : |x - a| < r \implies |g(x)| \le M$), akkor $|(f \cdot g)(x) - 0| = |f(x)|\,|g(x)| \le M|f(x)| \to 0$, tehát $f \cdot g$ **biztosan folytonos** lesz $a$-ban! Ha viszont $g$ nem korlátos $a$ közelében (pl. $g(x) = 1/x$), akkor attól függ, milyen gyorsan tart $f(x)$ a $0$-hoz ($x \cdot \frac{1}{x}$ nem tart $0$-hoz, de $x^2 \cdot \frac{1}{x} \to 0$).
:::

## 98. feladat

Bizonyítsuk be, hogy ha $f : [a, b] \to \mathbb{R}$ szigorúan monoton növekvő függvény, akkor $R(f) = [f(a), f(b)]$ és $f^{-1}$ létezik és szigorúan monoton növekedő $R(f) = D(f^{-1})$-en.

**Megoldás.**

Először két pontosítást teszünk a feladat szövegével kapcsolatban:
1. $f^{-1}$ létezése és szigorú monotonitása $R(f)$-en **folytonosság nélkül is** igaz.
2. Az $R(f) = [f(a), f(b)]$ egyenlőség azonban **pusztán szigorú monotonitásból NEM következik** (a feladat szövegéből kimaradt az $f \in C[a, b]$ **folytonossági** feltevés!). Mindkettőt külön tisztázzuk.

**1. $f^{-1}$ létezése és szigorú monotonitása (folytonosság nélkül is):**
- *Injektivitás ($f^{-1}$ létezése):* Legyen $x_1, x_2 \in [a, b]$, $x_1 \neq x_2$. Feltehető $x_1 < x_2$. Mivel $f$ szigorúan monoton nő, $f(x_1) < f(x_2)$, tehát $f(x_1) \neq f(x_2)$. Így $f$ injektív $[a, b]$-n, vagyis $f : [a, b] \to R(f)$ bijekció, tehát létezik az $f^{-1} : R(f) \to [a, b]$ inverz függvény, értelmezési tartománya $D(f^{-1}) = R(f)$.
- *$f^{-1}$ szigorúan monoton nő $R(f)$-en:* Legyen $y_1, y_2 \in R(f)$ és $y_1 < y_2$. Jelölje $x_1 = f^{-1}(y_1) \in [a, b]$ és $x_2 = f^{-1}(y_2) \in [a, b]$, azaz $f(x_1) = y_1$ és $f(x_2) = y_2$. Ha $x_1 \ge x_2$ volna, akkor $f$ szigorú (vagy akár gyenge) monoton növekedése miatt $y_1 = f(x_1) \ge f(x_2) = y_2$ következne, ami ellentmond $y_1 < y_2$-nek. Tehát $x_1 < x_2$, azaz $f^{-1}(y_1) < f^{-1}(y_2)$.

**2. Ellenpélda arra, hogy folytonosság nélkül $R(f) = [f(a), f(b)]$ hamis:**
Legyen $[a, b] = [0, 1]$ és
$$f(x) = \begin{cases} x, & 0 \le x < 1, \\ 2, & x = 1. \end{cases}$$
Ez szigorúan monoton nő $[0, 1]$-en, hiszen $0 \le x_1 < x_2 < 1 \implies f(x_1) = x_1 < x_2 = f(x_2)$ és $x_1 < 1 \implies f(x_1) < 1 < 2 = f(1)$. Ennek ellenére értékkészlete
$$R(f) = [0, 1) \cup \{2\} \neq [0, 2] = [f(0), f(1)].$$

**3. Ha feltesszük, hogy $f \in C[a, b]$ is teljesül, akkor $R(f) = [f(a), f(b)]$:**
- *($R(f) \subseteq [f(a), f(b)]$):* Minden $x \in [a, b]$-re $a \le x \le b$, így a monotonitás miatt $f(a) \le f(x) \le f(b)$, tehát $f(x) \in [f(a), f(b)]$.
- *($[f(a), f(b)] \subseteq R(f)$):* Legyen $y \in [f(a), f(b)]$. Ha $y = f(a)$ vagy $y = f(b)$, akkor nyilván $y \in R(f)$. Ha $f(a) < y < f(b)$, akkor mivel $f \in C[a, b]$, a **Bolzano-féle közbülsőérték-tétel** szerint létezik olyan $c \in (a, b)$, amelyre $f(c) = y$, tehát $y \in R(f)$.

Így $f \in C[a, b]$ és szigorú monotonitás mellett valóban $R(f) = [f(a), f(b)] = D(f^{-1})$, és $f^{-1} : [f(a), f(b)] \to [a, b]$ szigorúan monoton nő (ráadásul a 102. feladat alapján maga $f^{-1}$ is folytonos!). $\blacksquare$

::: elmelet
**Elméleti háttér — a Bolzano-tétel és az inverz függvény folytonossága.**

*Bolzano-tétel (közbülsőérték-tétel).* Ha $f \in C[a, b]$ és $f(a) < c < f(b)$ (vagy $f(a) > c > f(b)$), akkor létezik $\xi \in (a, b)$, amelyre $f(\xi) = c$.
*Bizonyítás intervallumfelezéssel:* tekintsük a $g(x) = f(x) - c \in C[a, b]$ függvényt, ekkor $g(a) < 0 < g(b)$. Definiáljunk egymásba skatulyázott $[a_n, b_n]$ intervallumokat úgy, hogy $[a_0, b_0] = [a, b]$, és minden lépésben $m_n = \frac{a_n + b_n}{2}$ felezőpontnál:
- ha $g(m_n) = 0$, készen vagyunk ($\xi = m_n$);
- ha $g(m_n) < 0$, legyen $[a_{n+1}, b_{n+1}] = [m_n, b_n]$;
- ha $g(m_n) > 0$, legyen $[a_{n+1}, b_{n+1}] = [a_n, m_n]$.
Így minden lépésben $g(a_n) < 0 < g(b_n)$ és $b_n - a_n = \frac{b - a}{2^n} \to 0$. A Cantor-féle intervallum-tulajdonság szerint van közös $\xi \in \bigcap_{n=0}^\infty [a_n, b_n]$ pont, amelyre $a_n \to \xi$ és $b_n \to \xi$. A folytonosság miatt $g(a_n) \to g(\xi)$ és $g(b_n) \to g(\xi)$. Az egyenlőtlenségek megőrzéséből $g(\xi) \le 0$ és $g(\xi) \ge 0$, tehát $g(\xi) = 0$, azaz $f(\xi) = c$. $\blacksquare$

*Az inverz függvény folytonossága.* Ha $f : [a, b] \to [f(a), f(b)]$ folytonos és szigorúan monoton növő, akkor $f^{-1} : [f(a), f(b)] \to [a, b]$ szigorúan monoton növő és értékkészlete $[a, b]$ intervallum (minden közbülső értéket felvesz). A 102. feladat tétele szerint minden olyan monoton függvény folytonos, amely felveszi a végpontjai közötti összes értéket — tehát $f^{-1} \in C[f(a), f(b)]$.
:::

## Röpzhra

**Definíciók:** $\dot{B}(a, \varepsilon)$, függvények határértéke, $\lim_{a+0} f(x) = a$, $\lim_{x \to a} f(x) = +\infty$, $\lim_{x \to +\infty} f(x) = b$, $\lim_{x \to \alpha} f(x) = \beta$, torlódási pont, $\lim_{x \to \alpha,\, x \in A} f(x) = \beta$.

**Tételek:** átviteli elv függvényhatárértékre.

*(Ábra a lap alján: három függvénygrafikon, amelyek a $0$ körül egyre sűrűbben oszcillálnak – $|\sin(1/x)|$ vagy $\sin^2(1/x)$, $\sin(1/x)$ és $x\sin(1/x)$ jellegű görbék.)*
