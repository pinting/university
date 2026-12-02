# Analízis 1 – 6. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

Alapfogalmak és tételek a feladatsorhoz:
- **Megszámlálhatóság és számosság:** $A \sim B$, ha létezik köztük bijekció. Egy $A$ halmaz **megszámlálhatóan végtelen**, ha $A \sim \mathbb{N}$; **legfeljebb megszámlálható**, ha véges vagy megszámlálhatóan végtelen (ekvivalensen: van $A \to \mathbb{N}$ injekció, vagy $A = \emptyset$, vagy van $\mathbb{N} \to A$ szürjekció).
- **Megszámlálható unió tétele:** Megszámlálhatóan sok legfeljebb megszámlálható halmaz uniója legfeljebb megszámlálható.
- **Kontinuum számosság ($\mathfrak{c} = |\mathbb{R}| = 2^{\aleph_0}$):** Cantor tétele szerint $\mathbb{R}$ **nem** megszámlálható, és $|\mathcal{P}(A)| > |A|$ minden $A$ halmazra.
- **Schröder–Bernstein-tétel:** Ha létezik $f : A \to B$ és $g : B \to A$ injekció, akkor létezik $A \to B$ bijekció ($A \sim B$).
- **Algebrai és transzcendens szám:** Egy szám **algebrai**, ha gyöke egy nem azonosan nulla egész együtthatós polinomnak; különben **transzcendens**.

---

## 55. feladat

Bizonyítsuk be, hogy az egész számokból képezhető véges sorozatok száma megszámlálható.

**Megoldás.**

Jelölje $\mathcal{S}$ az egész számokból képezhető összes véges sorozat halmazát:
$$\mathcal{S} = \bigcup_{k=0}^{\infty} \mathbb{Z}^k = \{\,()\,\} \cup \mathbb{Z} \cup \mathbb{Z}^2 \cup \mathbb{Z}^3 \cup \dots$$
*(ahol $\mathbb{Z}^0 = \{()\}$ az üres sorozat).* Két szép, egymástól eltérő bizonyítást adunk arra, hogy $\mathcal{S}$ megszámlálhatóan végtelen.

### 1. módszer: Explicit injekció prímhatványos kódolással (Gödel-számozás)

Először képezzük le injektíven $\mathbb{Z}$-t a természetes számok $\mathbb{N} = \{1, 2, 3, \dots\}$ halmazába (valójában bijekcióval):
$$\varphi : \mathbb{Z} \to \mathbb{N}, \qquad \varphi(z) = \begin{cases} 2z, & \text{ha } z > 0, \\ 1 - 2z, & \text{ha } z \le 0. \end{cases}$$
*(Ellenőrzés: $0 \mapsto 1, 1 \mapsto 2, -1 \mapsto 3, 2 \mapsto 4, -2 \mapsto 5, \dots$ — a pozitív egészek a páros, a nempozitív egészek a páratlan pozitív egészekre képeződnek, így $\varphi$ bijekció $\mathbb{Z} \to \mathbb{N}$, és minden $z \in \mathbb{Z}$-re $\varphi(z) \ge 1$!)*

Jelölje $p_1 = 2, p_2 = 3, p_3 = 5, p_4 = 7, \dots$ a prímszámok növekvő sorozatát. Rendeljük minden $(z_1, z_2, \dots, z_k) \in \mathcal{S}$ véges sorozathoz a
$$\Phi(z_1, z_2, \dots, z_k) = p_1^{\varphi(z_1)} \cdot p_2^{\varphi(z_2)} \cdots p_k^{\varphi(z_k)} \in \mathbb{N}$$
számot (az üres sorozathoz pedig $\Phi(()) = 1$-et).

- **$\Phi$ injektív:** A **számelmélet alaptétele** szerint minden $M \in \mathbb{N}$ pozitív egész egyértelműen bomlik prímhatványok szorzatára. Mivel minden kitevő $\varphi(z_i) \ge 1$ pozitív, az $M = \Phi(z_1, \dots, z_k)$ számból egyértelműen leolvasható:
  1. a sorozat hossza $k$ (az a legnagyobb index, amelyre $p_k \mid M$, illetve $M = 1 \iff k = 0$), és
  2. az $i$-edik prím kitevője $e_i = \varphi(z_i)$, ahonnan $\varphi$ injektivitása miatt egyértelműen visszakapható $z_i = \varphi^{-1}(e_i)$ minden $1 \le i \le k$-ra!
- Mivel van $\Phi : \mathcal{S} \to \mathbb{N}$ injekció, $\mathcal{S}$ **legfeljebb megszámlálható**. Másrészt az $1$-tagú sorozatok $(z)$ halmaza $\mathbb{Z}$-vel azonos számosságú, tehát végtelen — így $\mathcal{S}$ **megszámlálhatóan végtelen**.

### 2. módszer: Megszámlálható unió tételével és indukcióval

1. $\mathbb{Z}$ megszámlálható (a fenti $\varphi$ bijekció miatt).
2. Ha $\mathbb{Z}^k$ megszámlálható, akkor $\mathbb{Z}^{k+1} = \mathbb{Z}^k \times \mathbb{Z}$ is megszámlálható (két megszámlálható halmaz Descartes-szorzata megszámlálható). Teljes indukcióval minden $k \ge 1$-re $\mathbb{Z}^k$ megszámlálható (és $\mathbb{Z}^0$ egyelemű).
3. Végül $\mathcal{S} = \bigcup_{k=0}^\infty \mathbb{Z}^k$ megszámlálhatóan sok megszámlálható halmaz uniója, így megszámlálható. $\blacksquare$

::: elmelet
**Elméleti háttér — miért volt döntő a $\varphi(z_i) \ge 1$ feltétel a prímkódolásban?**

Ha megengedtük volna a $0$ kitevőt (pl. $\varphi(0) = 0$), akkor a $(1, 0)$ és az $(1)$ sorozatok azonos számot kaptak volna ($2^{\varphi(1)} \cdot 3^0 = 2^{\varphi(1)}$), és a kódolás elvesztette volna az injektivitást! A $\varphi(z) \ge 1$ biztosítja, hogy pontosan az első $k$ darab prím jelenjen meg pozitív kitevővel, így még a sorozat végén álló $0$-k sem vesznek el.

Ugyanez az ötlet bizonyítja, hogy bármely megszámlálható ábécé fölötti véges szavak, az egész együtthatós polinomok (61. feladat), vagy akár a számítógépes programok forráskódjainak halmaza is megszámlálható!
:::

---

## 56. feladat

Határozzuk meg az alábbi sorozatok határértékét.

(a) $a_n = \sqrt[n]{2n + \sqrt{n}}$, (b) $b_n = \dfrac{n^7 - 6n^6 + 5n^5 - n - 1}{n^3 + n^2 + n + 1}$, (c) $c_n = \dfrac{n^3 + n^2\sqrt{n} - \sqrt{n} + 1}{2n^3 - 6n + \sqrt{n} - 2}$,

(d) $d_n = \sqrt[n]{\dfrac{1}{n} - \dfrac{2}{n^2}}$, (e) $e_n = \sqrt[n]{2^n + 17n^2 + 3^n}$, (f) $f_n = \dfrac{\sqrt{2n + 1}}{\sqrt{3n + 4}}$,

(g) $g_n = \sqrt{\dfrac{n + 1}{n + 2}}$, (h) $h_n = \dfrac{7^n - 7^{-n}}{7^n + 7^{-n}}$, (i) $i_n = \dfrac{(2n + 3)^5 \cdot (18n + 17)^{15}}{(6n + 5)^{20}}$,

(j) $j_n = \dfrac{\sqrt{4n^2 + 2n + 100}}{\sqrt[3]{6n^3 - 7n^2 + 2}}$, (k) $k_n = \dfrac{\sqrt[4]{n^3 + 6}}{\sqrt[3]{n^2 + 3n - 2}}$, (l) $l_n = n \cdot (\sqrt{n + 1} - \sqrt{n})$,

(m) $m_n = \dfrac{2^n + 5^n}{3^n + 1}$, (q) $q_n = n \cdot (\sqrt{n^2 + n} - \sqrt{n^2 - n})$.

**Megoldás.**

*(Megjegyzés: a feladatlap számozása (m)-ről (q)-ra ugrik; ezt a jelölést tartjuk meg.)*

### (a) $a_n = \sqrt[n]{2n + \sqrt{n}} \longrightarrow \mathbf{1}$
Minden $n \ge 1$-re $1 \le 2n + \sqrt{n} \le 2n + n = 3n$. A $t \mapsto \sqrt[n]{t}$ monotonitása miatt:
$$1 = \sqrt[n]{1} \le \sqrt[n]{2n + \sqrt{n}} \le \sqrt[n]{3n} = \sqrt[n]{3} \cdot \sqrt[n]{n}.$$
Mivel $\sqrt[n]{3} \to 1$ és $\sqrt[n]{n} \to 1$, a jobb oldal $1 \cdot 1 = 1$-hez tart, így a rendőrelv szerint $a_n \to \mathbf{1}$.

### (b) $b_n = \frac{n^7 - 6n^6 + 5n^5 - n - 1}{n^3 + n^2 + n + 1} \longrightarrow \mathbf{+\infty}$
Osszuk a számlálót és a nevezőt $n^3$-nal (vagy emeljük ki $n^7$-et és $n^3$-at):
$$b_n = \frac{n^7\left(1 - \frac{6}{n} + \frac{5}{n^2} - \frac{1}{n^6} - \frac{1}{n^7}\right)}{n^3\left(1 + \frac{1}{n} + \frac{1}{n^2} + \frac{1}{n^3}\right)} = n^4 \cdot \frac{1 - \frac{6}{n} + \frac{5}{n^2} - \frac{1}{n^6} - \frac{1}{n^7}}{1 + \frac{1}{n} + \frac{1}{n^2} + \frac{1}{n^3}}.$$
Itt $n^4 \to +\infty$, míg a tört $\frac{1}{1} = 1 > 0$-hoz tart, tehát $b_n \to \mathbf{+\infty}$.

### (c) $c_n = \frac{n^3 + n^2\sqrt{n} - \sqrt{n} + 1}{2n^3 - 6n + \sqrt{n} - 2} \longrightarrow \mathbf{\frac{1}{2}}$
Figyeljük meg, hogy $n^2\sqrt{n} = n^{5/2}$, vagyis a legnagyobb hatvány mindkét helyen $n^3$! Osszunk $n^3$-nal:
$$c_n = \frac{1 + \frac{1}{\sqrt{n}} - \frac{1}{n^{5/2}} + \frac{1}{n^3}}{2 - \frac{6}{n^2} + \frac{1}{n^{5/2}} - \frac{2}{n^3}} \longrightarrow \frac{1 + 0 - 0 + 0}{2 - 0 + 0 - 0} = \mathbf{\frac{1}{2}}.$$

### (d) $d_n = \sqrt[n]{\frac{1}{n} - \frac{2}{n^2}} \longrightarrow \mathbf{1}$
*(Értelmezett és pozitív $n \ge 3$-tól; $n = 2$-re $d_2 = 0$, $n = 1$-re a kifejezés negatív, így az $n$-edik gyök páros $n$-re nem értelmezhető, de $n = 1$ páratlan — mindenesetre $n \ge 3$-tól pozitív.)*
Ha $n \ge 4$, akkor $\frac{2}{n^2} \le \frac{1}{2n}$, tehát:
$$\frac{1}{2n} = \frac{1}{n} - \frac{1}{2n} \le \frac{1}{n} - \frac{2}{n^2} < \frac{1}{n}.$$
$n$-edik gyököt vonva:
$$\frac{1}{\sqrt[n]{2} \cdot \sqrt[n]{n}} = \sqrt[n]{\frac{1}{2n}} \le d_n \le \sqrt[n]{\frac{1}{n}} = \frac{1}{\sqrt[n]{n}}.$$
Mivel $\sqrt[n]{2} \to 1$ és $\sqrt[n]{n} \to 1$, mindkét korlát $1$-hez tart, így a rendőrelv alapján $d_n \to \mathbf{1}$.

### (e) $e_n = \sqrt[n]{2^n + 17n^2 + 3^n} \longrightarrow \mathbf{3}$
A domináns tag a $3^n$:
$$3 = \sqrt[n]{3^n} < \sqrt[n]{2^n + 17n^2 + 3^n} < \sqrt[n]{3^n + 17n^2 \cdot 3^n + 3^n} = 3 \sqrt[n]{2 + 17n^2} \le 3\sqrt[n]{19}\,\left(\sqrt[n]{n}\right)^2.$$
Mivel $\sqrt[n]{19} \to 1$ és $\sqrt[n]{n} \to 1$, a felső becslés $3$-hoz tart, így a rendőrelv szerint $e_n \to \mathbf{3}$.

### (f) $f_n = \frac{\sqrt{2n + 1}}{\sqrt{3n + 4}} \longrightarrow \mathbf{\sqrt{\frac{2}{3}}}$
Vonjuk össze egy gyök alá, majd osszunk $n$-nel:
$$f_n = \sqrt{\frac{2n + 1}{3n + 4}} = \sqrt{\frac{2 + \frac{1}{n}}{3 + \frac{4}{n}}}.$$
Mivel a gyök alatti tört $\frac{2}{3} > 0$-hoz tart, és a négyzetgyökfüggvény folytonos $\frac{2}{3}$-ban, $f_n \to \mathbf{\sqrt{\frac{2}{3}}}$.

### (g) $g_n = \sqrt{\frac{n + 1}{n + 2}} \longrightarrow \mathbf{1}$
$$g_n = \sqrt{\frac{1 + \frac{1}{n}}{1 + \frac{2}{n}}} \longrightarrow \sqrt{\frac{1 + 0}{1 + 0}} = \mathbf{1}.$$

### (h) $h_n = \frac{7^n - 7^{-n}}{7^n + 7^{-n}} \longrightarrow \mathbf{1}$
Osszuk a számlálót és a nevezőt $7^n$-nel:
$$h_n = \frac{1 - 7^{-2n}}{1 + 7^{-2n}} = \frac{1 - \left(\frac{1}{49}\right)^n}{1 + \left(\frac{1}{49}\right)^n} \longrightarrow \frac{1 - 0}{1 + 0} = \mathbf{1}.$$

### (i) $i_n = \frac{(2n + 3)^5 \cdot (18n + 17)^{15}}{(6n + 5)^{20}} \longrightarrow \mathbf{3^{10} = 59\,049}$
Mind a számláló ($5 + 15 = 20$), mind a nevező ($20$) fokszáma $20$! Osszuk el a számlálót és a nevezőt $n^{20}$-nal, az egyes tényezőkbe bevive az $n$ megfelelő hatványait:
$$i_n = \frac{\left(\frac{2n + 3}{n}\right)^5 \cdot \left(\frac{18n + 17}{n}\right)^{15}}{\left(\frac{6n + 5}{n}\right)^{20}} = \frac{\left(2 + \frac{3}{n}\right)^5 \cdot \left(18 + \frac{17}{n}\right)^{15}}{\left(6 + \frac{5}{n}\right)^{20}} \longrightarrow \frac{2^5 \cdot 18^{15}}{6^{20}}.$$
Egyszerűsítsük a hatványokat ($18 = 3 \cdot 6$, és $6 = 2 \cdot 3$):
$$\frac{2^5 \cdot (3 \cdot 6)^{15}}{6^{20}} = \frac{2^5 \cdot 3^{15} \cdot 6^{15}}{6^{20}} = \frac{2^5 \cdot 3^{15}}{6^5} = \frac{2^5 \cdot 3^{15}}{2^5 \cdot 3^5} = 3^{10} = \mathbf{59\,049}.$$

### (j) $j_n = \frac{\sqrt{4n^2 + 2n + 100}}{\sqrt[3]{6n^3 - 7n^2 + 2}} \longrightarrow \mathbf{\frac{2}{\sqrt[3]{6}}}$
Emeljük ki a számlálóból $\sqrt{n^2} = n$-et, a nevezőből $\sqrt[3]{n^3} = n$-et (a nevező $n \ge 2$-től pozitív):
$$j_n = \frac{n \sqrt{4 + \frac{2}{n} + \frac{100}{n^2}}}{n \sqrt[3]{6 - \frac{7}{n} + \frac{2}{n^3}}} = \frac{\sqrt{4 + \frac{2}{n} + \frac{100}{n^2}}}{\sqrt[3]{6 - \frac{7}{n} + \frac{2}{n^3}}} \longrightarrow \frac{\sqrt{4}}{\sqrt[3]{6}} = \mathbf{\frac{2}{\sqrt[3]{6}}}.$$

### (k) $k_n = \frac{\sqrt[4]{n^3 + 6}}{\sqrt[3]{n^2 + 3n - 2}} \longrightarrow \mathbf{+\infty}$
*(Értelmezett minden $n \ge 1$-re, mert $n^2 + 3n - 2 \ge 2 > 0$.)* Emeljük ki a legnagyobb hatványokat ($\sqrt[4]{n^3} = n^{3/4}$ és $\sqrt[3]{n^2} = n^{2/3}$):
$$k_n = \frac{n^{3/4}\left(1 + \frac{6}{n^3}\right)^{1/4}}{n^{2/3}\left(1 + \frac{3}{n} - \frac{2}{n^2}\right)^{1/3}} = n^{\frac{3}{4} - \frac{2}{3}} \cdot \frac{\left(1 + \frac{6}{n^3}\right)^{1/4}}{\left(1 + \frac{3}{n} - \frac{2}{n^2}\right)^{1/3}} = n^{1/12} \cdot \frac{\left(1 + \frac{6}{n^3}\right)^{1/4}}{\left(1 + \frac{3}{n} - \frac{2}{n^2}\right)^{1/3}}.$$
Itt $n^{1/12} = \sqrt[12]{n} \to +\infty$, a tört pedig $\frac{1}{1} = 1$-hez tart, így $k_n \to \mathbf{+\infty}$.

### (l) $l_n = n(\sqrt{n + 1} - \sqrt{n}) \longrightarrow \mathbf{+\infty}$
Gyöktelenítsük a konjugálttal:
$$l_n = \frac{n\big((n + 1) - n\big)}{\sqrt{n + 1} + \sqrt{n}} = \frac{n}{\sqrt{n + 1} + \sqrt{n}} = \frac{\sqrt{n}}{\sqrt{1 + \frac{1}{n}} + 1}.$$
Mivel $\sqrt{n} \to +\infty$ és a nevező $1 + 1 = 2$-höz tart, azért $l_n \to \mathbf{+\infty}$.

### (m) $m_n = \frac{2^n + 5^n}{3^n + 1} \longrightarrow \mathbf{+\infty}$
Osszuk a számlálót és a nevezőt $3^n$-nel (vagy becsüljük alulról):
$$m_n = \frac{\left(\frac{2}{3}\right)^n + \left(\frac{5}{3}\right)^n}{1 + \left(\frac{1}{3}\right)^n} \ge \frac{\left(\frac{5}{3}\right)^n}{2} \longrightarrow \mathbf{+\infty},$$
hiszen $\frac{5}{3} > 1 \implies \left(\frac{5}{3}\right)^n \to +\infty$ (és $3^n + 1 \le 2 \cdot 3^n$).

### (q) $q_n = n(\sqrt{n^2 + n} - \sqrt{n^2 - n}) \longrightarrow \mathbf{+\infty}$
Gyöktelenítsük a különbséget, majd osszunk $n$-nel:
$$q_n = \frac{n\big((n^2 + n) - (n^2 - n)\big)}{\sqrt{n^2 + n} + \sqrt{n^2 - n}} = \frac{2n^2}{n\left(\sqrt{1 + \frac{1}{n}} + \sqrt{1 - \frac{1}{n}}\right)} = n \cdot \frac{2}{\sqrt{1 + \frac{1}{n}} + \sqrt{1 - \frac{1}{n}}}.$$
Mivel $n \to +\infty$ és a tört $\frac{2}{1 + 1} = 1$-hez tart, azért $q_n \to \mathbf{+\infty}$. $\blacksquare$

::: elmelet
**Elméleti háttér — hatványok és gyökök határértékének megőrzése.**

**Tétel:** *Ha $x_n \to L \ge 0$ és $x_n \ge 0$, akkor bármely rögzített $k \in \mathbb{N}$-re $\sqrt[k]{x_n} \to \sqrt[k]{L}$.*
*Bizonyítás:*
- Ha $L = 0$: adott $\varepsilon > 0$-hoz $\varepsilon^k > 0$, így van $N$, hogy $n \ge N \implies 0 \le x_n < \varepsilon^k \implies 0 \le \sqrt[k]{x_n} < \varepsilon$.
- Ha $L > 0$: az $u^k - v^k = (u - v)(u^{k-1} + u^{k-2}v + \dots + v^{k-1})$ azonossággal ($u = \sqrt[k]{x_n}$, $v = \sqrt[k]{L}$), mivel a többi tag nemnegatív:
  $$\left|\sqrt[k]{x_n} - \sqrt[k]{L}\right| = \frac{|x_n - L|}{u^{k-1} + u^{k-2}v + \dots + v^{k-1}} \le \frac{|x_n - L|}{v^{k-1}} = \frac{|x_n - L|}{L^{(k-1)/k}} \to 0. \quad \blacksquare$$

*Hasznos szabályok áttekintése:*
- A (c), (f), (g), (i), (j), (k) típusoknál a **legnagyobb fokszámú (vagy tört kitevős) tagot emeljük ki** a számlálóból és a nevezőből is; a kitevők különbsége rögtön megmutatja, $0$-ba, véges konstanshoz vagy $\infty$-be tart-e a tört!
- A (l) és (q) típusú $\infty \cdot (\infty - \infty)$ alakokat **mindig gyöktelenítéssel** írjuk át egyetlen hányadossá, csak utána olvassuk le a fokszámokat.
:::

---

## 57. feladat

Adjunk példákat arra, hogy $a_n - b_n \to 0$, de $a_n/b_n$ nem tart 1-hez, illetve $a_n/b_n \to 1$, de $a_n - b_n$ nem tart 0-hoz.

**Megoldás.**

### 1. $a_n - b_n \to 0$, de $\frac{a_n}{b_n} \not\to 1$

Ez akkor fordulhat elő, ha mindkét sorozat $0$-hoz tart (ekkor az abszolút különbségük kicsi, de a hányadosuk $\frac{0}{0}$ kritikus alakú, és bármi lehet!):
- *Példa 1:* $a_n = \frac{2}{n}$ és $b_n = \frac{1}{n}$.
  Ekkor $a_n - b_n = \frac{1}{n} \to 0$, viszont $\frac{a_n}{b_n} = 2 \to 2 \neq 1$.
- *Példa 2:* $a_n = \frac{1}{n^2}$ és $b_n = \frac{1}{n}$.
  Ekkor $a_n - b_n = \frac{1}{n^2} - \frac{1}{n} \to 0$, viszont $\frac{a_n}{b_n} = \frac{1}{n} \to 0 \neq 1$.
- *Példa 3 (nincs is hányados-határérték):* $a_n = \frac{(-1)^n}{n}$ és $b_n = \frac{1}{n}$.
  Ekkor $a_n - b_n \to 0$, viszont $\frac{a_n}{b_n} = (-1)^n$ divergens.

### 2. $\frac{a_n}{b_n} \to 1$, de $a_n - b_n \not\to 0$

Ez akkor fordulhat elő, ha a két sorozat $\pm\infty$-be tart (ekkor a hányadosuk közeli, de a különbségük $\infty - \infty$ kritikus alakú!):
- *Példa 1:* $a_n = n + 1$ és $b_n = n$.
  Ekkor $\frac{a_n}{b_n} = \frac{n + 1}{n} = 1 + \frac{1}{n} \to 1$, viszont $a_n - b_n = 1 \to 1 \neq 0$.
- *Példa 2 (különbség $\to +\infty$):* $a_n = n^2 + n$ és $b_n = n^2$.
  Ekkor $\frac{a_n}{b_n} = 1 + \frac{1}{n} \to 1$, viszont $a_n - b_n = n \to +\infty \neq 0$.
- *Példa 3 (oszcilláló különbség):* $a_n = n + (-1)^n$ és $b_n = n$.
  Ekkor $\frac{a_n}{b_n} = 1 + \frac{(-1)^n}{n} \to 1$, viszont $a_n - b_n = (-1)^n$ divergens. $\blacksquare$

::: elmelet
**Elméleti háttér — az aszimptotikus egyenlőség ($\sim$) és mikor ekvivalens a két tulajdonság?**

**1. Mikor következik egyikből a másik?**
Az összefüggés a $\frac{a_n}{b_n} - 1 = \frac{a_n - b_n}{b_n}$ azonosságból olvasható le:
- Ha $a_n - b_n \to 0$ **és** $(b_n)$ **távol van a $0$-tól** (létezik $c > 0$, hogy $|b_n| \ge c$), akkor $\left|\frac{a_n}{b_n} - 1\right| \le \frac{|a_n - b_n|}{c} \to 0$, tehát $\frac{a_n}{b_n} \to 1$!
- Ha $\frac{a_n}{b_n} \to 1$ **és** $(b_n)$ **korlátos** ($|b_n| \le M$), akkor $|a_n - b_n| = |b_n| \cdot \left|\frac{a_n}{b_n} - 1\right| \le M\left|\frac{a_n}{b_n} - 1\right| \to 0$, tehát $a_n - b_n \to 0$!
Ha tehát $0 < c \le |b_n| \le M$ teljesül, a két feltétel **ekvivalens**; az ellenpéldák pontosan a két szélső korlátot sértik meg ($b_n \to 0$, illetve $b_n \to \infty$).

**2. Gyakori hiba ($\infty - \infty$ alakoknál):**
Ha $a_n \sim b_n$ ($\frac{a_n}{b_n} \to 1$), az nem jelenti azt, hogy kivonhatók egymásból ($a_n - b_n \to 0$ hamis)! Például $\sqrt{n^2 + n} \sim n$ (mert $\frac{\sqrt{n^2+n}}{n} \to 1$), mégis $\sqrt{n^2 + n} - n \to \frac{1}{2} \neq 0$!
:::

---

## 58. feladat

Vizsgáljuk meg monotonitás szempontjából a következő sorozatokat! Konvergálnak-e? Ha igen, akkor hova?

a) $a_1 = 1$, $a_{n+1} = \sqrt{2a_n}$; b) $b_1 = 0$, $b_{n+1} = \dfrac{1}{3 - b_n}$.

**Megoldás.**

### (a) $a_1 = 1$, $a_{n+1} = \sqrt{2a_n}$

1. **Fixpontjelölt:** Ha $a_n \to A$, akkor $A = \sqrt{2A} \implies A^2 = 2A \implies A \in \{0, 2\}$. Mivel $a_1 = 1$ és a sorozat növekedni látszik ($a_2 = \sqrt{2} \approx 1{,}414$), a célpont $2$ lesz.
2. **Jóldefiniáltság és korlátosság ($1 \le a_n < 2$):**
   Bizonyítsuk teljes indukcióval minden $n \in \mathbb{N}$-re, hogy $1 \le a_n < 2$!
   - *Kezdőlépés ($n = 1$):* $1 \le a_1 = 1 < 2$, igaz.
   - *Indukciós lépés:* Tegyük fel, hogy $1 \le a_n < 2$. Ekkor $2 \le 2a_n < 4$, és gyököt vonva (a $\sqrt{\cdot}$ szigorú monotonitása miatt):
     $$1 < \sqrt{2} \le \sqrt{2a_n} = a_{n+1} < \sqrt{4} = 2.$$
     Tehát $1 \le a_{n+1} < 2$ (és $a_n > 0$ miatt minden tag értelmezett).
3. **Monotonitás:**
   - *1. mód (különbség előjelével):*
     $$a_{n+1} - a_n = \sqrt{2a_n} - a_n = \sqrt{a_n}\left(\sqrt{2} - \sqrt{a_n}\right).$$
     Mivel $0 < a_n < 2$, azért $\sqrt{a_n} > 0$ és $\sqrt{2} - \sqrt{a_n} > 0$, tehát $a_{n+1} - a_n > 0 \iff a_n < a_{n+1}$ (**szigorúan monoton növekvő**).
   - *2. mód (indukcióval):* $a_1 = 1 < \sqrt{2} = a_2$, és ha $a_n < a_{n+1}$, akkor $\sqrt{2a_n} < \sqrt{2a_{n+1}}$, azaz $a_{n+1} < a_{n+2}$.
4. **Konvergencia és határérték:**
   Mivel $(a_n)$ szigorúan monoton növekvő és felülről korlátos ($a_n < 2$), a monoton sorozatok tétele szerint konvergens: legyen $A = \lim_{n \to \infty} a_n$. Mivel $1 \le a_n < 2$, határátmenettel $1 \le A \le 2$. A rekurzióban határértéket véve ($a_{n+1} \to A$, $\sqrt{2a_n} \to \sqrt{2A}$):
   $$A = \sqrt{2A} \implies A^2 = 2A \implies A(A - 2) = 0.$$
   Mivel $A \ge 1$, az $A = 0$ kizárt, tehát **$\lim_{n \to \infty} a_n = 2$**.
   *(Érdekesség: zárt alakja is van: $a_1 = 2^0, a_2 = 2^{1/2}, a_3 = 2^{3/4}, \dots$, általában $a_n = 2^{1 - 2^{-(n-1)}} \to 2^1 = 2$!)*

---

### (b) $b_1 = 0$, $b_{n+1} = \frac{1}{3 - b_n}$

1. **Fixpontok keresése:**
   Ha $b_n \to B$ ($B \neq 3$), akkor $B = \frac{1}{3 - B} \iff B^2 - 3B + 1 = 0$. Ennek gyökei:
   $$\alpha = \frac{3 - \sqrt{5}}{2} \approx 0{,}382, \qquad \beta = \frac{3 + \sqrt{5}}{2} \approx 2{,}618.$$
   *(Megjegyzés: mivel $\alpha$ gyöke az egyenletnek, $\alpha = \frac{1}{3 - \alpha}$, és $0 < \alpha < 1 < 3$.)*
2. **Jóldefiniáltság és korlátosság ($0 \le b_n < \alpha$):**
   Bizonyítsuk teljes indukcióval minden $n \in \mathbb{N}$-re, hogy $0 \le b_n < \alpha$!
   - *Kezdőlépés ($n = 1$):* $0 \le b_1 = 0 < \frac{3 - \sqrt{5}}{2} = \alpha$, igaz (mert $\sqrt{5} < 3$).
   - *Indukciós lépés:* Tegyük fel, hogy $0 \le b_n < \alpha$. Ekkor:
     $$3 - \alpha < 3 - b_n \le 3.$$
     Mivel $3 - \alpha > 3 - 1 = 2 > 0$, a nevező szigorúan pozitív, és reciprokot véve:
     $$0 < \frac{1}{3} \le b_{n+1} = \frac{1}{3 - b_n} < \frac{1}{3 - \alpha} = \alpha.$$
     Tehát $0 \le b_{n+1} < \alpha$.
3. **Monotonitás:**
   A $g(x) = \frac{1}{3 - x}$ függvény a $(-\infty, 3)$ intervallumon szigorúan monoton növekvő (ha $x < y < 3$, akkor $3 - x > 3 - y > 0 \implies \frac{1}{3-x} < \frac{1}{3-y}$).
   - *Kezdőlépés ($n = 1$):* $b_1 = 0 < \frac{1}{3} = b_2$.
   - *Indukciós lépés:* Ha $b_n < b_{n+1}$ (és mindkettő $< \alpha < 3$), akkor $g$ szigorú növekedése miatt $b_{n+1} = g(b_n) < g(b_{n+1}) = b_{n+2}$.
   Tehát $(b_n)$ **szigorúan monoton növekvő**.
   *(Alternatív igazolás különbséggel: $b_{n+1} - b_n = \frac{1}{3 - b_n} - b_n = \frac{b_n^2 - 3b_n + 1}{3 - b_n} = \frac{(b_n - \alpha)(b_n - \beta)}{3 - b_n} > 0$, mert $b_n < \alpha < \beta < 3$, így mindkét tényező negatív a számlálóban!)*
4. **Konvergencia és határérték:**
   Mivel $(b_n)$ szigorúan monoton növekvő és felülről korlátos ($b_n < \alpha$), konvergens: legyen $B = \lim_{n \to \infty} b_n$. Ekkor $0 \le B \le \alpha$. Mivel $B < 3$, a rekurzióban határértéket véve $B = \frac{1}{3 - B}$, tehát $B \in \{\alpha, \beta\}$. Mivel $B \le \alpha < \beta$, kizárólag:
   $$\lim_{n \to \infty} b_n = \alpha = \mathbf{\frac{3 - \sqrt{5}}{2}}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — miért a kisebbik $\alpha$ fixponthoz tart $(b_n)$, és mi történne máshonnan indulva?**

A $g(x) = \frac{1}{3 - x}$ leképezés a $(-\infty, 3)$-on növekvő, és grafikonja az $y = x$ egyenest két pontban metszi: $\alpha \approx 0{,}382$ és $\beta \approx 2{,}618$. A $g(x) - x = \frac{(x - \alpha)(x - \beta)}{3 - x}$ előjele a három tartományban:
- $x \in (-\infty, \alpha)$: $g(x) > x$, tehát a sorozat jobbra (felfelé) mozog $\alpha$ felé (innen indult $b_1 = 0$!).
- $x \in (\alpha, \beta)$: $g(x) < x$, tehát a sorozat balra (lefelé) csökken vissza $\alpha$ felé! Ezért $\alpha$ **vonzó fixpont** (mindkét oldalról hozzá tart a sorozat; $|g'(\alpha)| = \frac{1}{(3-\alpha)^2} = \alpha^2 \approx 0{,}146 < 1$).
- $x \in (\beta, 3)$: $g(x) > x$, tehát növekszik a $3$-as pólus felé, és elhagyja $(\beta, 3)$-at (így $\beta$ **taszító fixpont**, $|g'(\beta)| = \beta^2 \approx 6{,}85 > 1$).
:::

---

## 59. feladat

Bizonyítsuk be, hogy $\mathbb{R} \setminus \mathbb{Q}$ nem megszámlálható, pontosabban $(\mathbb{R} \setminus \mathbb{Q}) \sim \mathbb{R}$.

**Megoldás.**

### 1. $\mathbb{R} \setminus \mathbb{Q}$ nem megszámlálható (indirekt bizonyítás)

Tegyük fel indirekt, hogy az irracionális számok $\mathbb{R} \setminus \mathbb{Q}$ halmaza megszámlálható.
Tudjuk, hogy a racionális számok $\mathbb{Q}$ halmaza is megszámlálható. Mivel két megszámlálható halmaz uniója megszámlálható, ezért az
$$\mathbb{R} = \mathbb{Q} \cup (\mathbb{R} \setminus \mathbb{Q})$$
egyesítés is megszámlálható volna. Ez azonban ellentmond Cantor tételének, amely szerint $\mathbb{R}$ **nem** megszámlálható! Tehát $\mathbb{R} \setminus \mathbb{Q}$ nem megszámlálható.

### 2. Explicit bijekció: $(\mathbb{R} \setminus \mathbb{Q}) \sim \mathbb{R}$ („Hilbert-szálloda” módszer)

Bár $\mathbb{R} \setminus \mathbb{Q}$ nem megszámlálható, mutassunk konkrét bijekciót $\mathbb{R}$ és $\mathbb{R} \setminus \mathbb{Q}$ között!
- Soroljuk fel a racionális számokat (mivel $\mathbb{Q}$ megszámlálhatóan végtelen): $\mathbb{Q} = \{q_1, q_2, q_3, \dots\}$ (ismétlés nélkül).
- Válasszunk ki az irracionális számok között egy megszámlálhatóan végtelen részsorozatot, például:
  $$s_n = \sqrt{2} + n \qquad (n \in \mathbb{N} = \{1, 2, 3, \dots\}),$$
  és jelölje $S = \{s_1, s_2, s_3, \dots\} \subset \mathbb{R} \setminus \mathbb{Q}$. (Minden $s_n$ irracionális, és $n \neq m \implies s_n \neq s_m$, tehát $S \cap \mathbb{Q} = \emptyset$.)

Definiáljuk az $f : \mathbb{R} \to \mathbb{R} \setminus \mathbb{Q}$ függvényt a következőképpen:
$$f(x) = \begin{cases} s_{2n}, & \text{ha } x = q_n \in \mathbb{Q} \quad (n \in \mathbb{N}), \\ s_{2n - 1}, & \text{ha } x = s_n \in S \quad (n \in \mathbb{N}), \\ x, & \text{ha } x \in (\mathbb{R} \setminus \mathbb{Q}) \setminus S. \end{cases}$$

**Ellenőrizzük, hogy $f$ bijekció $\mathbb{R}$ és $\mathbb{R} \setminus \mathbb{Q}$ között:**
Osszuk $\mathbb{R}$-et két diszjunkt részre: $A_1 = \mathbb{Q} \cup S$ és $A_2 = (\mathbb{R} \setminus \mathbb{Q}) \setminus S$.
- Az $A_1$ halmazon $f$ a racionálisokat a páros indexű $s_{2n}$ elemekre, az $S$ elemeit pedig a páratlan indexű $s_{2n-1}$ elemekre képezi le. Mivel a páros és páratlan pozitív egészek halmaza diszjunkt és uniójuk $\mathbb{N}$, azért $f$ bijektíven képezi le $A_1$-et az $S$ halmazra: $f(A_1) = S$.
- Az $A_2$ halmazon $f$ az identitás ($f(x) = x$), így bijekció $A_2 \to A_2$.
- Mivel $S \cap A_2 = \emptyset$ és $S \cup A_2 = \mathbb{R} \setminus \mathbb{Q}$, a két diszjunkt részen megadott két bijekció egyesítése bijekció $\mathbb{R} \to \mathbb{R} \setminus \mathbb{Q}$ között! $\blacksquare$

::: elmelet
**Elméleti háttér — az $\mathbb{R}$ nem megszámlálhatósága és a „megszámlálható elnyelés” tétele.**

**1. Miért nem megszámlálható $\mathbb{R}$? (Cantor közösrész-tételes bizonyítása):**
Tegyük fel indirekt, hogy $\mathbb{R} = \{x_1, x_2, x_3, \dots\}$ felsorolható. Konstruáljunk egymásba skatulyázott $I_1 \supseteq I_2 \supseteq \dots$ korlátos, zárt, nemüres intervallumokat rekurzívan úgy, hogy $x_n \notin I_n$ ($I_1$-et úgy választjuk, hogy $x_1 \notin I_1$; $I_n$-et három harmadra osztva legalább az egyik zárt harmad nem tartalmazza $x_{n+1}$-et, ezt választjuk $I_{n+1}$-nek!). A Cantor-féle közösrész-tétel szerint létezik $\xi \in \bigcap_{n=1}^\infty I_n$. Ekkor $\xi \neq x_n$ minden $n$-re (mert $x_n \notin I_n$), ami ellentmond annak, hogy minden valós szám szerepelt a listában! $\blacksquare$

**2. Általános elv (megszámlálható részhalmaz elnyelése):**
*Ha $X$ tetszőleges végtelen halmaz és $C$ megszámlálható halmaz, akkor $X \cup C \sim X$ (és ha $X$ nem megszámlálható, $C \subset X$, akkor $X \setminus C \sim X$).*
*(Látható, hogy ugyanígy a transzcendens számok halmaza is kontinuum számosságú, hiszen az algebrai számok halmaza megszámlálható!)*
:::

---

## 60*. feladat

*(Ábra: a számegyenesre állított, különböző magasságú és szélességű „T" betűk; mindegyik T szára egy-egy pontban áll a számegyenesen, a T-k nem metszik egymást.)*

a) Tudunk-e az ábrának megfelelően diszjunkt T-betűket rakni a racionális számokra? (A T-betűk magasságát és (nem nulla) szélességét szabadon választhatjuk meg.)

b) Tudunk-e az ábrának megfelelően diszjunkt T-betűket rakni az irracionális számokra?

**Megoldás.**

Modellezzük pontosan az $x \in \mathbb{R}$ pontba állított $T(x)$ betűt két szakasz uniójaként a síkban ($\mathbb{R}^2$):
- a **szára**: $\{x\} \times [0, h_x]$ (függőleges szakasz, $h_x > 0$ magassággal),
- a **kalapja**: $[x - w_x,\ x + w_x] \times \{h_x\}$ (vízszintes szakasz, $w_x > 0$ félszélességgel).

### (a) Racionális számokra: **IGEN, tudunk.**

Mivel $\mathbb{Q}$ megszámlálható, soroljuk fel összes elemét: $\mathbb{Q} = \{q_1, q_2, q_3, \dots\}$ (ismétlés nélkül).
Válasszuk a $q_n$ ponthoz ($n \in \mathbb{N}$) állított $T(q_n)$ betű méreteit a következőképpen:
- **magasság:** $h_n = \frac{1}{n} > 0$,
- **félszélesség:** $w_1 = 1$, és minden $n \ge 2$-re:
  $$w_n = \frac{1}{2} \min\big\{|q_n - q_k| : 1 \le k < n\big\} > 0.$$
  *(Mivel csak véges sok $k < n$ index van és a $q_k$ pontok különbözők, a minimum pozitív!)*

**Ellenőrizzük, hogy két különböző $T(q_k)$ és $T(q_n)$ ($k < n$) soha nem metszi egymást:**
1. *Szár és szár:* $q_k \neq q_n$, így két különböző függőleges egyenesen fekszenek, diszjunktak.
2. *Kalap és kalap:* $k < n \implies h_k = \frac{1}{k} > \frac{1}{n} = h_n$, tehát két különböző vízszintes egyenesen fekszenek, diszjunktak.
3. *A magasabb $T(q_k)$ kalapja és az alacsonyabb $T(q_n)$ szára:* Mivel $T(q_n)$ legmagasabb pontja $y = h_n < h_k$, a $T(q_k)$ kalapja ($y = h_k$) teljesen $T(q_n)$ **fölött** halad el, nem érhet hozzá!
4. *Az alacsonyabb $T(q_n)$ kalapja és a magasabb $T(q_k)$ szára:* A $T(q_n)$ kalapjának $x$-koordinátái a $[q_n - w_n,\ q_n + w_n]$ intervallumban vannak. Mivel $w_n \le \frac{1}{2}|q_n - q_k| < |q_n - q_k|$, a $q_k$ pont szigorúan kívül esik ezen az intervallumon, így a két betű nem találkozik!

Tehát minden $T(q_n)$ páronként diszjunkt.

### (b) Irracionális számokra: **NEM, nem tudunk.**

Bizonyítsuk **indirekt** módon! Tegyük fel, hogy minden $x \in \mathbb{R} \setminus \mathbb{Q}$ ponthoz sikerült $(h_x, w_x)$ méretekkel ($h_x, w_x > 0$) páronként diszjunkt $T(x)$ betűket állítani.

1. **A félszélességek felbontása (végtelen skatulyaelv):**
   Mivel minden $x$-re $w_x > 0$, az arkhimédészi tulajdonság miatt létezik $n \in \mathbb{N}$, hogy $w_x \ge \frac{1}{n}$. Így:
   $$\mathbb{R} \setminus \mathbb{Q} = \bigcup_{n=1}^{\infty} H_n, \qquad \text{ahol } H_n = \left\{x \in \mathbb{R} \setminus \mathbb{Q} : w_x \ge \frac{1}{n}\right\}.$$
   Mivel $\mathbb{R} \setminus \mathbb{Q}$ **nem megszámlálható** (59. feladat), és megszámlálhatóan sok megszámlálható halmaz uniója megszámlálható volna, létezik legalább egy olyan $n \in \mathbb{N}$ index, amelyre **$H_n$ nem megszámlálható** (sőt végtelen)!

2. **A számegyenes felosztása $\frac{1}{n}$ hosszú darabokra:**
   Fedjük le a számegyenest megszámlálhatóan sok, $\frac{1}{n}$ hosszúságú intervallummal:
   $$\mathbb{R} = \bigcup_{k \in \mathbb{Z}} \left[\frac{k}{n},\ \frac{k + 1}{n}\right).$$
   Mivel $H_n$ nem megszámlálható (tehát jóval több eleme van, mint a $\mathbb{Z}$ indexhalmaznak), ismét a végtelen skatulyaelv szerint van olyan $k_0 \in \mathbb{Z}$, hogy a $\left[\frac{k_0}{n}, \frac{k_0+1}{n}\right)$ intervallumba a $H_n$ halmaznak legalább két különböző eleme esik (sőt nem megszámlálhatóan sok)!

3. **Ütközés kimutatása:**
   Válasszunk ki ebbe az intervallumba eső két különböző pontot: $x, y \in H_n \cap \left[\frac{k_0}{n}, \frac{k_0+1}{n}\right)$, legyen $x < y$.
   Ekkor:
   - távolságuk $0 < y - x < \frac{1}{n}$,
   - mindkettőjük félszélessége legalább $\frac{1}{n}$: $w_x \ge \frac{1}{n}$ és $w_y \ge \frac{1}{n}$.

   Hasonlítsuk össze a magasságaikat:
   - Ha $h_y \le h_x$: akkor a $T(y)$ kalapja a $y = h_y \in (0, h_x]$ magasságban terül el a $[y - w_y, y + w_y]$ szakaszon. Mivel $y - w_y \le y - \frac{1}{n} < x < y \le y + w_y$, az $(x, h_y)$ pont **egyszerre** rajta van $T(x)$ szárán és $T(y)$ kalapján!
   - Ha $h_x < h_y$: szimmetrikusan $x + w_x \ge x + \frac{1}{n} > y > x \ge x - w_x$, így az $(y, h_x)$ pont rajta van $T(y)$ szárán és $T(x)$ kalapján!

   Mindkét esetben a két T-betű metszi egymást — ellentmondás! Tehát az irracionális számokra nem lehet diszjunkt T-betűket állítani. $\blacksquare$

::: elmelet
**Elméleti háttér — a „végtelen skatulyaelv” és geometriai számossági korlátok.**

Ez a klasszikus feladat gyönyörűen illusztrálja, hogyan válik el a megszámlálható ($\mathbb{Q}$) és a nem megszámlálható ($\mathbb{R} \setminus \mathbb{Q}$) viselkedése a sík geometriájában:
- **Végtelen skatulyaelv:** Ha $A = \bigcup_{n=1}^\infty A_n$ és $A$ nem megszámlálható, akkor legalább egy $A_n$ halmaz nem megszámlálható (különben megszámlálható unióként $A$ is megszámlálható volna).
- *Miért nem elég egyetlen szűk feltétel?* A megoldásban kétszer használtuk a skatulyaelvet: először egy pozitív minimális szélesség ($\frac{1}{n}$) kiszűrésére, másodszor két közeli pont megtalálására. Ugyanez az érvelés bizonyítja, hogy a síkban diszjunkt „Y”, „T” betűkből vagy „nyolcasokból” (**Moore-tétel**) legfeljebb megszámlálhatóan sok helyezhető el!
:::

---

## 61. feladat

Bizonyítsuk be, hogy az algebrai számok halmaza megszámlálható.

**Megoldás.**

A definíció szerint egy $\alpha$ (valós vagy komplex) szám pontosan akkor **algebrai**, ha gyöke egy nem azonosan nulla, egész együtthatós polinomnak:
$$P(x) = a_d x^d + a_{d-1} x^{d-1} + \dots + a_1 x + a_0 = 0, \qquad \text{ahol } d \ge 1,\ a_i \in \mathbb{Z},\ a_d \neq 0.$$
*(A $d = 0$ konstans, nem nulla polinomnak nincs gyöke.)*

1. **Az egész együtthatós polinomok halmaza megszámlálható:**
   Minden $P(x) = a_d x^d + \dots + a_0$ polinom egyértelműen azonosítható az együtthatóinak $(a_0, a_1, \dots, a_d)$ véges egész számsorozatával! Az **55. feladatban** már bebizonyítottuk, hogy az egész számokból képezhető véges sorozatok halmaza megszámlálható. Ezért a nem azonosan nulla, egész együtthatós polinomok halmaza is megszámlálható; soroljuk fel őket:
   $$P_1,\ P_2,\ P_3,\ \dots$$
2. **Minden polinomnak csak véges sok gyöke van:**
   Az algebra alaptétele (vagy a gyöktényezős kiemelés) szerint egy $d_k = \deg P_k$ fokú, nem nulla $P_k$ polinomnak legfeljebb $d_k$ darab különböző gyöke van (valós és komplex gyököket is beleszámítva). Így minden $k \in \mathbb{N}$-re a
   $$G_k = \{x : P_k(x) = 0\}$$
   gyökhalmaz **véges** (így legfeljebb megszámlálható).
3. **Uniójuk megszámlálható:**
   Az algebrai számok $\mathbb{A}$ halmaza pontosan az összes ilyen gyökhalmaz egyesítése:
   $$\mathbb{A} = \bigcup_{k=1}^{\infty} G_k.$$
   Mivel ez megszámlálhatóan sok véges halmaz uniója, a megszámlálható unió tétele szerint $\mathbb{A}$ **legfeljebb megszámlálható**.
4. **Végtelen:**
   Minden $q = \frac{p}{r} \in \mathbb{Q}$ racionális szám gyöke a $rx - p = 0$ egész együtthatós polinomnak ($r \neq 0$), így $\mathbb{Q} \subseteq \mathbb{A}$, tehát $\mathbb{A}$ **megszámlálhatóan végtelen**. $\blacksquare$

::: elmelet
**Elméleti háttér — miért következik ebből Cantor nagy létezési tétele?**

Mivel az algebrai számok $\mathbb{A}$ halmaza megszámlálható, $\mathbb{R}$ viszont **nem** megszámlálható, a különbségüknek ($\mathbb{R} \setminus \mathbb{A}$, azaz a **transzcendens** valós számok halmazának) nem megszámlálhatónak, sőt kontinuum számosságúnak kell lennie!
- Cantor ezzel egyetlen sornyi bonyolult becslés nélkül bebizonyította, hogy **léteznek transzcendens számok** (sőt „majdnem minden” valós szám transzcendens!).
- Ez volt a matematika történetének egyik leghíresebb **nem konstruktív** létezési bizonyítása: az első konkrét transzcendens számot Liouville adta meg 1844-ben ($\sum_{k=1}^\infty 10^{-k!}$), később Hermite igazolta $e$-ről (1873) és Lindemann $\pi$-ről (1882), hogy transzcendensek.
:::

---

## 62. feladat

Bizonyítsuk be, hogy $\mathbb{N}$ összes részhalmazainak halmaza kontinuum számosságú.

**Megoldás.**

Jelölje $\mathcal{P}(\mathbb{N}) = \{A : A \subseteq \mathbb{N}\}$ a természetes számok hatványhalmazát. A **Schröder–Bernstein-tétel** szerint a $\mathcal{P}(\mathbb{N}) \sim \mathbb{R}$ ekvivalencia igazolásához elegendő egy-egy injekciót adni mindkét irányban ($\mathcal{P}(\mathbb{N}) \hookrightarrow \mathbb{R}$ és $\mathbb{R} \hookrightarrow \mathcal{P}(\mathbb{N})$).

### 1. Injekció $\mathcal{P}(\mathbb{N}) \to \mathbb{R}$ (tizedes törtekkel)

Rendeljünk minden $A \subseteq \mathbb{N}$ részhalmazhoz egy olyan végtelen tizedes törtet, amelynek a tizedesvessző utáni $n$-edik számjegye $1$, ha $n \in A$, és $0$, ha $n \notin A$:
$$f(A) = \sum_{n \in A} \frac{1}{10^n} = 0{,}d_1 d_2 d_3 \dots, \qquad \text{ahol } d_n = \begin{cases} 1, & \text{ha } n \in A, \\ 0, & \text{ha } n \notin A. \end{cases}$$
*(A sor abszolút konvergens, hiszen $0 \le \sum_{n \in A} 10^{-n} \le \sum_{n=1}^\infty 10^{-n} = \frac{1}{9}$, tehát $f(A) \in \left[0, \frac{1}{9}\right] \subset \mathbb{R}$ mindig létezik.)*

**Miért injektív $f$?**
Legyen $A \neq B$ két különböző részhalmaz! Ekkor van olyan legkisebb $k \in \mathbb{N}$ elem, amelyik csak az egyikben szerepel; feltehető, hogy $k \in A$ és $k \notin B$ (ekkor $d_k(A) = 1$, $d_k(B) = 0$).
Az $k$ előtti helyiértékeken a két tizedes tört megegyezik, így a különbségük:
$$f(A) - f(B) = \frac{1}{10^k} + \sum_{n = k+1}^{\infty} \frac{d_n(A) - d_n(B)}{10^n}.$$
Mivel $d_n(A) - d_n(B) \ge -1$ minden $n \ge k + 1$-re, a farok összege legfeljebb ennyit vonhat le:
$$f(A) - f(B) \ge \frac{1}{10^k} - \sum_{n = k+1}^{\infty} \frac{1}{10^n} = \frac{1}{10^k} - \frac{1}{9 \cdot 10^k} = \frac{8}{9 \cdot 10^k} > 0!$$
Tehát $f(A) \neq f(B)$, az $f : \mathcal{P}(\mathbb{N}) \to \mathbb{R}$ leképezés **injektív**.
*(Figyelem: ezért választottunk $10$-es számrendszert $2$-es helyett! Kettes számrendszerben $0{,}1000\dots_2 = 0{,}0111\dots_2$ miatt $\{1\}$ és $\{2, 3, 4, \dots\}$ ugyanazt az $\frac{1}{2}$ számot adná!)*

### 2. Injekció $\mathbb{R} \to \mathcal{P}(\mathbb{N})$ (Dedekind-szeletekkel)

Először képezzük le $\mathbb{R}$-et injektíven $\mathcal{P}(\mathbb{Q})$-ba! Rendeljünk minden $x \in \mathbb{R}$ valós számhoz a nála kisebb racionális számok halmazát:
$$g_0(x) = \{q \in \mathbb{Q} : q < x\} \in \mathcal{P}(\mathbb{Q}).$$
**Miért injektív $g_0$?**
Ha $x < y$ két különböző valós szám, akkor a racionális számok $\mathbb{R}$-beli **sűrűsége** miatt létezik olyan $q \in \mathbb{Q}$, amelyre $x < q < y$. Ekkor $q \in g_0(y)$, de $q \notin g_0(x)$, így $g_0(x) \neq g_0(y)$.

Végül mivel $\mathbb{Q}$ megszámlálhatóan végtelen, létezik egy $\psi : \mathbb{Q} \to \mathbb{N}$ bijekció, amely indukál egy $\widetilde{\psi} : \mathcal{P}(\mathbb{Q}) \to \mathcal{P}(\mathbb{N})$ bijekciót ($H \mapsto \psi(H)$). Így a kompozíció:
$$g = \widetilde{\psi} \circ g_0 : \mathbb{R} \to \mathcal{P}(\mathbb{N})$$
két injekció (egy injekció és egy bijekció) kompozíciójaként **injektív**.

### Összegzés

Mivel van $f : \mathcal{P}(\mathbb{N}) \to \mathbb{R}$ injekció és $g : \mathbb{R} \to \mathcal{P}(\mathbb{N})$ injekció, a Schröder–Bernstein-tétel szerint $\mathcal{P}(\mathbb{N}) \sim \mathbb{R}$, vagyis $\mathcal{P}(\mathbb{N})$ **kontinuum számosságú**. $\blacksquare$

::: elmelet
**Elméleti háttér — az átlós eljárás, Cantor tétele és a $2^{\aleph_0} = \mathfrak{c}$ egyenlőség.**

**1. Miért nem elég $2$-es számrendszert használni az 1. injekciónál?**
$10$-es számrendszerben csak a $0$ és $1$ jegyeket használva a $\dots 999\dots$ ismétlődő $9$-esek problémája ki van zárva, ezért $f(A) - f(B) \ge \frac{8}{9 \cdot 10^k} > 0$ szigorú alsó becslést kaptunk! (Természetesen kettes számrendszerben is kijavítható volna például úgy, hogy csak a *véges* kivétellel nem $1$-eseket vagy pl. $3$-as számrendszert használunk $0$ és $2$ jegyekkel, ami pontosan a Cantor-halmaz konstrukciója!)

**2. Cantor tétele (tetszőleges halmazra $|\mathcal{P}(A)| > |A|$):**
Mutassuk meg, hogy semmilyen $A$ halmazra nincs $h : A \to \mathcal{P}(A)$ szürjekció! Tekintsük az $D = \{a \in A : a \notin h(a)\} \in \mathcal{P}(A)$ halmazt. Ha létezne $d \in A$, hogy $h(d) = D$, akkor:
$$d \in D \iff d \notin h(d) \iff d \notin D,$$
ami ellentmondás! Így $|\mathbb{R}| = |\mathcal{P}(\mathbb{N})| = 2^{\aleph_0} > \aleph_0$, és hasonlóan $|\mathcal{P}(\mathbb{R})| = 2^{\mathfrak{c}} > \mathfrak{c}$ — azaz egyre nagyobb végtelen számosságok végtelen láncolata létezik.
:::

---

## Röpzhra

**Definíciók:** halmazok ekvivalenciája, kontinuum számosság, $\limsup\limits_{n\to\infty} a_n$, $\liminf\limits_{n\to\infty} a_n$, sorozatok sűrűsödési értékei.

**Tételek:** $\lim\limits_{n\to\infty} a_n = a \in \mathbb{R}$ karakterizálása $\limsup$-pal és $\liminf$-fel, $\limsup\limits_{n\to\infty} a_n = a \in \mathbb{R}$ és sűrűsödési értékek.
