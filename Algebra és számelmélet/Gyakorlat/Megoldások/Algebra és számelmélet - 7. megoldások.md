# Algebra és számelmélet – 7. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Permutáció és inverzió:** Az $\{1, 2, \dots, n\}$ halmaz önmagára vett bijekcióit **permutációknak** nevezzük, halmazukat (a szimmetrikus csoportot) $S_n$ jelöli ($|S_n| = n!$). Egy $\sigma \in S_n$ permutációban az $(i, j)$ indexpár **inverziót** alkot, ha $1 \le i < j \le n$, de $\sigma(i) > \sigma(j)$. Az inverziók számát $I(\sigma)$ jelöli.
- **Permutáció előjele (paritása):** $\operatorname{sgn}(\sigma) = (-1)^{I(\sigma)}$. Ha $I(\sigma)$ páros, a permutáció **páros** ($\operatorname{sgn}(\sigma) = +1$), ha páratlan, akkor **páratlan** ($\operatorname{sgn}(\sigma) = -1$).
- **Ciklusfelbontás és transzpozíciók:** Minden permutáció (a sorrendtől eltekintve) egyértelműen felírható diszjunkt ciklusok szorzataként. Egy $k$ hosszúságú $(x_1 x_2 \dots x_k)$ ciklus $k - 1$ darab transzpozíció (elemcsere) szorzata, így előjele $(-1)^{k-1}$.
- **A determináns Leibniz-féle (permutációs) definíciója:** Egy $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ négyzetes mátrix determinánsa:
  $$\det A = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)}.$$
- **Kifejtési tétel (Laplace):** Jelölje $M_{ij}$ az $A$ mátrix $i$-edik sorának és $j$-edik oszlopának elhagyásával kapott $(n-1) \times (n-1)$-es **aldeterminánst**, $A^*_{ij} = (-1)^{i+j} M_{ij}$ pedig az **előjeles aldeterminánst**. Ekkor bármely rögzített $i$-edik sor, illetve $j$-edik oszlop szerint:
  $$\det A = \sum_{j=1}^n (-1)^{i+j} a_{ij} M_{ij} = \sum_{i=1}^n (-1)^{i+j} a_{ij} M_{ij}.$$

---

## 1. feladat

Számítsuk ki az alábbi determinánsokat a felső háromszög alakra hozás módszerével, azaz Gauss-eliminációval, az első sor, illetve az utolsó oszlop szerinti kifejtéssel, végül a $3 \times 3$-asokat a Sarrus-szabállyal is.
$$\begin{vmatrix} -1 & 4 \\ 2 & 3 \end{vmatrix} \quad \begin{vmatrix} 0 & 2 & -1 \\ 4 & 1 & 3 \\ 2 & -3 & 2 \end{vmatrix} \quad \begin{vmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix} \quad \begin{vmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{vmatrix} \quad \begin{vmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{vmatrix}$$

**Megoldás.**

### (a) $\begin{vmatrix} -1 & 4 \\ 2 & 3 \end{vmatrix} = -11$

1. **Gauss-eliminációval (felső háromszög alakra hozással):**
   Célunk a főátló alatti $a_{21} = 2$ elem kinullázása. Ehhez a második sorhoz hozzáadjuk az első sor $2$-szeresét ($S_2 \leftarrow S_2 + 2S_1$). Mivel egy sorhoz egy másik sor többszörösét hozzáadva a determináns értéke nem változik:
   $$\begin{vmatrix} -1 & 4 \\ 2 & 3 \end{vmatrix} = \begin{vmatrix} -1 & 4 \\ 2 + 2\cdot(-1) & 3 + 2\cdot 4 \end{vmatrix} = \begin{vmatrix} -1 & 4 \\ 0 & 11 \end{vmatrix}.$$
   Felső háromszögmátrixot kaptunk, amelynek determinánsa a főátlóbeli elemek szorzata:
   $$\det A = (-1) \cdot 11 = \mathbf{-11}.$$

2. **Az első sor szerinti kifejtéssel:**
   Az első sor elemei $a_{11} = -1$ és $a_{12} = 4$. A hozzátartozó $1 \times 1$-es aldeterminánsok $M_{11} = |3| = 3$ és $M_{12} = |2| = 2$, a sakktáblaszerű előjelek pedig $(-1)^{1+1} = +1$ és $(-1)^{1+2} = -1$:
   $$\det A = (-1)^{1+1} \cdot (-1) \cdot 3 + (-1)^{1+2} \cdot 4 \cdot 2 = (-1) \cdot 3 - 4 \cdot 2 = -3 - 8 = \mathbf{-11}.$$

3. **Az utolsó (második) oszlop szerinti kifejtéssel:**
   A második oszlop elemei $a_{12} = 4$ (előjele $(-1)^{1+2} = -1$, aldeterminánsa $M_{12} = 2$) és $a_{22} = 3$ (előjele $(-1)^{2+2} = +1$, aldeterminánsa $M_{22} = -1$):
   $$\det A = (-1)^{1+2} \cdot 4 \cdot 2 + (-1)^{2+2} \cdot 3 \cdot (-1) = -8 - 3 = \mathbf{-11}.$$

---

### (b) $\begin{vmatrix} 0 & 2 & -1 \\ 4 & 1 & 3 \\ 2 & -3 & 2 \end{vmatrix} = 10$

1. **Gauss-eliminációval:**
   - Mivel a bal felső sarokban $a_{11} = 0$ áll, először felcseréljük az 1. és a 2. sort ($S_1 \leftrightarrow S_2$). **Vigázat:** két sor felcserélése a determináns előjelét megváltoztatja!
     $$\begin{vmatrix} 0 & 2 & -1 \\ 4 & 1 & 3 \\ 2 & -3 & 2 \end{vmatrix} = -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 2 & -3 & 2 \end{vmatrix}.$$
   - Kinullázzuk az első oszlop harmadik elemét az $S_3 \leftarrow S_3 - \frac{1}{2} S_1$ művelettel (a determináns nem változik):
     $$= -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 2 - \frac{1}{2}\cdot 4 & -3 - \frac{1}{2}\cdot 1 & 2 - \frac{1}{2}\cdot 3 \end{vmatrix} = -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 0 & -\frac{7}{2} & \frac{1}{2} \end{vmatrix}.$$
   - Végül kinullázzuk a második oszlop harmadik elemét az $S_3 \leftarrow S_3 + \frac{7}{4} S_2$ művelettel (mivel $-\frac{7}{2} + \frac{7}{4} \cdot 2 = 0$):
     $$= -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 0 & 0 & \frac{1}{2} + \frac{7}{4}\cdot(-1) \end{vmatrix} = -\begin{vmatrix} 4 & 1 & 3 \\ 0 & 2 & -1 \\ 0 & 0 & -\frac{5}{4} \end{vmatrix}.$$
   - A kapott felső háromszögmátrix determinánsa a főátló szorzata (az elején kapott mínusz előjellel):
     $$\det A = - \left( 4 \cdot 2 \cdot \left(-\frac{5}{4}\right) \right) = -(-10) = \mathbf{10}.$$

2. **Az első sor szerinti kifejtéssel:**
   Az első sor elemei $0, 2, -1$, a sakktábla-előjelek $+, -, +$:
   $$\begin{aligned}
   \det A &= +0 \cdot \begin{vmatrix} 1 & 3 \\ -3 & 2 \end{vmatrix} - 2 \cdot \begin{vmatrix} 4 & 3 \\ 2 & 2 \end{vmatrix} + (-1) \cdot \begin{vmatrix} 4 & 1 \\ 2 & -3 \end{vmatrix} \\
   &= 0 - 2 \cdot (4 \cdot 2 - 3 \cdot 2) - 1 \cdot (4 \cdot (-3) - 1 \cdot 2) \\
   &= -2 \cdot 2 - (-14) = -4 + 14 = \mathbf{10}.
   \end{aligned}$$

3. **Az utolsó (harmadik) oszlop szerinti kifejtéssel:**
   A harmadik oszlop elemei $-1, 3, 2$, az előjelek $(-1)^{1+3} = +$, $(-1)^{2+3} = -$, $(-1)^{3+3} = +$:
   $$\begin{aligned}
   \det A &= +(-1) \cdot \begin{vmatrix} 4 & 1 \\ 2 & -3 \end{vmatrix} - 3 \cdot \begin{vmatrix} 0 & 2 \\ 2 & -3 \end{vmatrix} + 2 \cdot \begin{vmatrix} 0 & 2 \\ 4 & 1 \end{vmatrix} \\
   &= (-1) \cdot (-12 - 2) - 3 \cdot (0 - 4) + 2 \cdot (0 - 8) \\
   &= 14 + 12 - 16 = \mathbf{10}.
   \end{aligned}$$

4. **A Sarrus-szabállyal:**
   A főátlóval párhuzamos három hármas szorzat összege mínusz a mellékátlóval párhuzamos három hármas szorzat összege:
   $$\begin{aligned}
   \det A &= \big(0 \cdot 1 \cdot 2 + 2 \cdot 3 \cdot 2 + (-1) \cdot 4 \cdot (-3)\big) - \big((-1) \cdot 1 \cdot 2 + 0 \cdot 3 \cdot (-3) + 2 \cdot 4 \cdot 2\big) \\
   &= (0 + 12 + 12) - (-2 + 0 + 16) = 24 - 14 = \mathbf{10}.
   \end{aligned}$$

---

### (c) Az általános $3 \times 3$-as determináns: $\begin{vmatrix} x_1 & y_1 & z_1 \\ x_2 & y_2 & z_2 \\ x_3 & y_3 & z_3 \end{vmatrix}$

1. **A Sarrus-szabállyal:**
   Közvetlenül felírhatjuk a három pozitív (főátló irányú) és három negatív (mellékátló irányú) szorzatot:
   $$\det A = x_1 y_2 z_3 + y_1 z_2 x_3 + z_1 x_2 y_3 - z_1 y_2 x_3 - x_1 z_2 y_3 - y_1 x_2 z_3.$$

2. **Az első sor szerinti kifejtéssel:**
   $$\begin{aligned}
   \det A &= x_1 \begin{vmatrix} y_2 & z_2 \\ y_3 & z_3 \end{vmatrix} - y_1 \begin{vmatrix} x_2 & z_2 \\ x_3 & z_3 \end{vmatrix} + z_1 \begin{vmatrix} x_2 & y_2 \\ x_3 & y_3 \end{vmatrix} \\
   &= x_1(y_2 z_3 - z_2 y_3) - y_1(x_2 z_3 - z_2 x_3) + z_1(x_2 y_3 - y_2 x_3) \\
   &= x_1 y_2 z_3 - x_1 z_2 y_3 - y_1 x_2 z_3 + y_1 z_2 x_3 + z_1 x_2 y_3 - z_1 y_2 x_3.
   \end{aligned}$$

3. **Az utolsó oszlop szerinti kifejtéssel:**
   $$\begin{aligned}
   \det A &= z_1 \begin{vmatrix} x_2 & y_2 \\ x_3 & y_3 \end{vmatrix} - z_2 \begin{vmatrix} x_1 & y_1 \\ x_3 & y_3 \end{vmatrix} + z_3 \begin{vmatrix} x_1 & y_1 \\ x_2 & y_2 \end{vmatrix} \\
   &= z_1(x_2 y_3 - y_2 x_3) - z_2(x_1 y_3 - y_1 x_3) + z_3(x_1 y_2 - y_1 x_2),
   \end{aligned}$$
   ami zárójelfelbontás után pontosan ugyanazt a hat tagot adja.

4. **Gauss-eliminációval:**
   Tegyük fel, hogy $x_1 \neq 0$ (ha $x_1 = 0$, de az első oszlopban van nem nulla elem, egy sorcserével a bal felső sarokba vihetjük; ha pedig az egész első oszlop csupa nulla, a determináns $0$, amit a képlet is megad).
   Hajtsuk végre az $S_2 \leftarrow S_2 - \frac{x_2}{x_1}S_1$ és $S_3 \leftarrow S_3 - \frac{x_3}{x_1}S_1$ sorműveleteket:
   $$\det A = \begin{vmatrix} x_1 & y_1 & z_1 \\ 0 & y_2 - \frac{x_2}{x_1}y_1 & z_2 - \frac{x_2}{x_1}z_1 \\ 0 & y_3 - \frac{x_3}{x_1}y_1 & z_3 - \frac{x_3}{x_1}z_1 \end{vmatrix} = \begin{vmatrix} x_1 & y_1 & z_1 \\ 0 & \frac{x_1 y_2 - x_2 y_1}{x_1} & \frac{x_1 z_2 - x_2 z_1}{x_1} \\ 0 & \frac{x_1 y_3 - x_3 y_1}{x_1} & \frac{x_1 z_3 - x_3 z_1}{x_1} \end{vmatrix}.$$
   Ha tovább eliminálunk (vagy a jobb alsó $2 \times 2$-es blokk determinánsát vesszük $x_1$-gyel szorozva):
   $$\begin{aligned}
   \det A &= x_1 \cdot \frac{(x_1 y_2 - x_2 y_1)(x_1 z_3 - x_3 z_1) - (x_1 z_2 - x_2 z_1)(x_1 y_3 - x_3 y_1)}{x_1^2} \\
   &= \frac{x_1^2 y_2 z_3 - x_1 x_3 y_2 z_1 - x_1 x_2 y_1 z_3 + x_2 x_3 y_1 z_1 - x_1^2 z_2 y_3 + x_1 x_3 z_2 y_1 + x_1 x_2 z_1 y_3 - x_2 x_3 z_1 y_1}{x_1} \\
   &= x_1 y_2 z_3 - x_3 y_2 z_1 - x_2 y_1 z_3 - x_1 z_2 y_3 + x_3 z_2 y_1 + x_2 z_1 y_3,
   \end{aligned}$$
   ami ismét ugyanaz a hattagú kifejezés.

---

### (d) $\begin{vmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{vmatrix} = 24$

1. **Gauss-eliminációval:**
   *1. út (csakis sorcserékkel — a mátrix már „mellékátlós” háromszög alakú!):*
   Cseréljük fel az 1. és a 4. sort ($S_1 \leftrightarrow S_4$), valamint a 2. és a 3. sort ($S_2 \leftrightarrow S_3$). Ez összesen **2 sorcsere**, így az előjel $(-1)^2 = +1$, a mátrix pedig azonnal alsó háromszög alakúvá válik:
   $$\begin{vmatrix} 1 & 2 & 3 & 4 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 0 & 0 & 0 \end{vmatrix} = (-1)^2 \begin{vmatrix} 1 & 0 & 0 & 0 \\ 1 & 2 & 0 & 0 \\ 1 & 2 & 3 & 0 \\ 1 & 2 & 3 & 4 \end{vmatrix} = 1 \cdot 2 \cdot 3 \cdot 4 = \mathbf{24}.$$
   *2. út (szokásos felső háromszög alakra hozás):*
   Vonjuk ki egymás után $S_1 \leftarrow S_1 - S_2$, majd $S_2 \leftarrow S_2 - S_3$, végül $S_3 \leftarrow S_3 - S_4$. Ekkor a sorok: $(0, 0, 0, 4)$, $(0, 0, 3, 0)$, $(0, 2, 0, 0)$, $(1, 0, 0, 0)$. Két sorcserével ($S_1 \leftrightarrow S_4$ és $S_2 \leftrightarrow S_3$) a $\operatorname{diag}(1, 2, 3, 4)$ diagonális mátrixot kapjuk, determinánsa $1 \cdot 2 \cdot 3 \cdot 4 = \mathbf{24}$.

2. **Az első sor szerinti kifejtéssel:**
   $$\det A = 1 \cdot M_{11} - 2 \cdot M_{12} + 3 \cdot M_{13} - 4 \cdot M_{14}.$$
   Vegyük észre, hogy $M_{11}$, $M_{12}$ és $M_{13}$ mindegyikében az utolsó oszlop $(0, 0, 0)^T$ csupa nulla! Így $M_{11} = M_{12} = M_{13} = 0$, és csak az utolsó tag marad:
   $$\det A = -4 \cdot M_{14} = -4 \cdot \begin{vmatrix} 1 & 2 & 3 \\ 1 & 2 & 0 \\ 1 & 0 & 0 \end{vmatrix}.$$
   A $3 \times 3$-as determinánst az utolsó sora (vagy Sarrus-szabály) szerint kifejtve: $1 \cdot (-1)^{3+1} \begin{vmatrix} 2 & 3 \\ 2 & 0 \end{vmatrix} = 1 \cdot (0 - 6) = -6$.
   Így $\det A = -4 \cdot (-6) = \mathbf{24}$.

3. **Az utolsó oszlop szerinti kifejtéssel:**
   A 4. oszlopban egyetlen nem nulla elem van: $a_{14} = 4$, amelynek előjele $(-1)^{1+4} = -1$. Így azonnal egyetlen $3 \times 3$-as determinánsra jutunk:
   $$\det A = (-1)^{1+4} \cdot 4 \cdot \begin{vmatrix} 1 & 2 & 3 \\ 1 & 2 & 0 \\ 1 & 0 & 0 \end{vmatrix} = -4 \cdot (-6) = \mathbf{24}.$$
   *(Tanulság: mindig a legtöbb nullát tartalmazó sor vagy oszlop szerint érdemes kifejteni!)*

---

### (e) $\begin{vmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{vmatrix} = -1$

1. **Gauss-eliminációval (sorcserékkel):**
   Minden sorban és oszlopban pontosan egy darab $1$-es áll (ez egy permutációmátrix). Sorcserékkel hozzuk az $I_4$ egységmátrix alakjára:
   - 1. csere ($S_1 \leftrightarrow S_3$): az $(1, 0, 0, 0)$ sor felkerül az 1. sorba; a 3. sor $(0, 1, 0, 0)$ lesz.
   - 2. csere ($S_2 \leftrightarrow S_3$): a $(0, 1, 0, 0)$ sor bekerül a 2. sorba; a 3. sor $(0, 0, 0, 1)$ lesz.
   - 3. csere ($S_3 \leftrightarrow S_4$): a $(0, 0, 1, 0)$ sor bekerül a 3. sorba; a 4. sor $(0, 0, 0, 1)$ lesz.
   Három sorcserével az $I_4$ egységmátrixot kaptuk, tehát:
   $$\det A = (-1)^3 \det I_4 = -1 \cdot 1 = \mathbf{-1}.$$

2. **Az első sor szerinti kifejtéssel:**
   Az első sorban csak $a_{12} = 1 \neq 0$, előjele $(-1)^{1+2} = -1$:
   $$\det A = -1 \cdot \begin{vmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{vmatrix}.$$
   A kapott $3 \times 3$-as determináns értéke Sarrus-szabállyal $(0 + 0 + 1 \cdot 1 \cdot 1) - (0 + 0 + 0) = 1$, így $\det A = -1 \cdot 1 = \mathbf{-1}$.

3. **Az utolsó oszlop szerinti kifejtéssel:**
   A 4. oszlopban csak $a_{24} = 1 \neq 0$, előjele $(-1)^{2+4} = +1$:
   $$\det A = +1 \cdot \begin{vmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{vmatrix}.$$
   A $3 \times 3$-as determinánsban Sarrus-szabállyal az egyetlen nem nulla szorzat a mellékátlós irányú $a_{12}a_{21}a_{33} = 1 \cdot 1 \cdot 1 = 1$, amely negatív előjelet kap, így $\det A = +1 \cdot (-1) = \mathbf{-1}$.

::: elmelet
**Elméleti háttér és bizonyítások — a determináns kiszámításának módszerei.**

**1. Tétel (Háromszögmátrix determinánsa):** *Egy felső (vagy alsó) háromszögmátrix determinánsa a főátlóbeli elemeinek szorzata:*
$$\det A = a_{11} a_{22} \cdots a_{nn}.$$
*Bizonyítás a Leibniz-definícióból:* A definíció szerint $\det A = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n a_{i\sigma(i)}$. Felső háromszögmátrixban $a_{ij} = 0$ minden $i > j$ esetén. Tehát egy $\sigma \in S_n$ permutációhoz tartozó szorzat csak akkor lehet nem nulla, ha minden $i \in \{1, \dots, n\}$-re $i \le \sigma(i)$. Mivel azonban $\sum_{i=1}^n \sigma(i) = \sum_{i=1}^n i$, az $i \le \sigma(i)$ egyenlőtlenségek mindegyikében egyenlőségnek kell állnia ($\sigma(i) = i$ minden $i$-re).(Vagy hátulról: $\sigma(n) \ge n \implies \sigma(n) = n$, majd $\sigma(n-1) \ge n-1 \implies \sigma(n-1) = n-1$, és így tovább.) Tehát a szummában az egyetlen esetlegesen nem nulla tag az $\sigma = \mathrm{id}$ identikus permutációhoz tartozik, amelyre $I(\mathrm{id}) = 0$, $\operatorname{sgn}(\mathrm{id}) = +1$, így $\det A = a_{11}a_{22}\cdots a_{nn}$. $\blacksquare$

**2. Miért működik a Sarrus-szabály $3 \times 3$-as mátrixra, és miért NEM működik $4 \times 4$-esre?**
$n = 3$ esetén a szimmetrikus csoport elemszáma $3! = 6$. A három páros permutáció ($123$, $231$, $312$) pontosan a főátlóval párhuzamos hármas szorzatokat, a három páratlan permutáció ($321$, $213$, $132$) pedig a mellékátlóval párhuzamos hármas szorzatokat adja.
$n = 4$ esetén viszont a determinánsban $4! = 24$ tag van, míg a Sarrus-féle átlós szabály csak $4 + 4 = 8$ szorzatot adna (16 tag kimaradna!). Ezért $n \ge 4$ esetén csak a Gauss-elimináció vagy a Laplace-féle kifejtési tétel használható.

**3. A Laplace-féle kifejtési tétel bizonyítási alapötlete:**
A Leibniz-összegben minden $a_{1\sigma(1)} \cdots a_{n\sigma(n)}$ szorzat pontosan egy elemet tartalmaz az $i$-edik sorból: az $a_{i\sigma(i)}$ elemet. Csoportosítsuk az $n!$ tagot aszerint, hogy $\sigma(i)$ értéke mennyi ($\sigma(i) = j$, ahol $j = 1, \dots, n$):
$$\det A = \sum_{j=1}^n a_{ij} \left( \sum_{\substack{\sigma \in S_n \\ \sigma(i) = j}} \operatorname{sgn}(\sigma) \prod_{k \ne i} a_{k\sigma(k)} \right).$$
Ha az $i$-edik sort $(i - 1)$ szomszédos sorcserével felvisszük az 1. sorba, a $j$-edik oszlopot pedig $(j - 1)$ szomszédos oszlopcserével az 1. oszlopba, a permutációk előjele $(-1)^{(i-1)+(j-1)} = (-1)^{i+j}$-szeresére változik, a maradék $(n-1)$ elem pedig végigfut az $M_{ij}$ részmátrix összes permutációján. Így a zárójeles összeg éppen $(-1)^{i+j} M_{ij} = A^*_{ij}$. $\blacksquare$
:::

---

## 2. feladat

Számítsuk ki az alábbi determinánsokat.
$$\begin{vmatrix} 1 & 1 & \dots & 1 \\ 1 & 2 & \dots & 2 \\ \vdots & \vdots & \ddots & \vdots \\ 1 & 2 & \dots & n \end{vmatrix} \quad \begin{vmatrix} 1 & 1 & \dots & 1 \\ y_1 & y_2 & \dots & y_n \\ \vdots & \vdots & \ddots & \vdots \\ y_1^{n-1} & y_2^{n-1} & \dots & y_n^{n-1} \end{vmatrix} \quad \begin{vmatrix} a & b & \dots & b \\ b & a & \dots & b \\ \vdots & \vdots & \ddots & \vdots \\ b & b & \dots & a \end{vmatrix} \quad \begin{vmatrix} 3 & 1 & 0 & \dots & 0 \\ 1 & 3 & 1 & \ddots & \vdots \\ 0 & 1 & 3 & \ddots & 0 \\ \vdots & \ddots & \ddots & \ddots & 1 \\ 0 & \dots & 0 & 1 & 3 \end{vmatrix}$$

**Megoldás.**

### (a) A $\min(i, j)$ elemekből álló determináns: $\det A = 1$

A mátrix $i$-edik sorának $j$-edik eleme $a_{ij} = \min(i, j)$, vagyis a $k$-adik sor így néz ki:
$$S_k = (1,\ 2,\ 3,\ \dots,\ k-1,\ k,\ k,\ \dots,\ k).$$
Észrevehetjük, hogy a $(k-1)$-edik és a $k$-adik sor az első $(k-1)$ pozíción teljesen megegyezik ($1, 2, \dots, k-1$), a $k$-adik pozíciótól jobbra pedig a $(k-1)$-edik sorban csupa $(k-1)$, a $k$-adik sorban csupa $k$ áll!
Ezért **alulról felfelé** haladva vonjuk ki minden sorból a közvetlenül felette álló sort:
$$S_n \leftarrow S_n - S_{n-1}, \quad S_{n-1} \leftarrow S_{n-1} - S_{n-2}, \quad \dots, \quad S_2 \leftarrow S_2 - S_1.$$
*(Azért alulról felfelé haladunk, hogy amikor a $k$-adik sorból kivonjuk a $(k-1)$-ediket, a $(k-1)$-edik sor még az eredeti állapotában legyen!)*
A kivonás után a $k$-adik sor ($k \ge 2$):
$$S_k - S_{k-1} = (\underbrace{0, 0, \dots, 0}_{k-1 \text{ db}},\ \underbrace{1, 1, \dots, 1}_{n-k+1 \text{ db}}).$$
A determináns tehát felső háromszög alakúvá válik, csupa $1$-essel a főátlóban:
$$\begin{vmatrix} 1 & 1 & 1 & \dots & 1 \\ 1 & 2 & 2 & \dots & 2 \\ 1 & 2 & 3 & \dots & 3 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & 2 & 3 & \dots & n \end{vmatrix} = \begin{vmatrix} 1 & 1 & 1 & \dots & 1 \\ 0 & 1 & 1 & \dots & 1 \\ 0 & 0 & 1 & \dots & 1 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \dots & 1 \end{vmatrix} = 1 \cdot 1 \cdots 1 = \mathbf{1}.$$

---

### (b) A Vandermonde-determináns: $V(y_1, \dots, y_n) = \prod_{1 \le i < j \le n} (y_j - y_i)$

**Állítás:**
$$V(y_1, y_2, \dots, y_n) = \begin{vmatrix} 1 & 1 & \dots & 1 \\ y_1 & y_2 & \dots & y_n \\ y_1^2 & y_2^2 & \dots & y_n^2 \\ \vdots & \vdots & \ddots & \vdots \\ y_1^{n-1} & y_2^{n-1} & \dots & y_n^{n-1} \end{vmatrix} = \prod_{1 \le i < j \le n} (y_j - y_i).$$

**1. bizonyítás ($n$ szerinti teljes indukcióval és sorműveletekkel):**
- *Alapeset ($n = 1, 2$):* $n = 1$-re $|1| = 1$ (az üres szorzat értéke $1$). $n = 2$-re $\begin{vmatrix} 1 & 1 \\ y_1 & y_2 \end{vmatrix} = y_2 - y_1$, ami megegyezik a képlettel.
- *Indukciós lépés ($n - 1 \to n$):* Tegyük fel, hogy $(n-1) \times (n-1)$-es Vandermonde-determinánsra igaz a képlet.
  Az $n \times n$-es determinánsban **alulról felfelé** haladva vonjuk ki minden sorból az előző sor $y_1$-szeresét:
  $$S_k \leftarrow S_k - y_1 S_{k-1} \qquad (k = n, n-1, \dots, 2).$$
  Ezek a sorműveletek nem változtatják meg a determináns értékét. Nézzük meg, mi kerül a $k$-adik sor ($k \ge 2$) $j$-edik oszlopába:
  $$y_j^{k-1} - y_1 y_j^{k-2} = y_j^{k-2}(y_j - y_1).$$
  Speciálisan az 1. oszlopban ($j = 1$) minden $k \ge 2$-re $y_1^{k-2}(y_1 - y_1) = 0$ keletkezik:
  $$V(y_1, \dots, y_n) = \begin{vmatrix} 1 & 1 & 1 & \dots & 1 \\ 0 & y_2 - y_1 & y_3 - y_1 & \dots & y_n - y_1 \\ 0 & y_2(y_2 - y_1) & y_3(y_3 - y_1) & \dots & y_n(y_n - y_1) \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & y_2^{n-2}(y_2 - y_1) & y_3^{n-2}(y_3 - y_1) & \dots & y_n^{n-2}(y_n - y_1) \end{vmatrix}.$$
  Fejtsük ki a determinánst az első oszlop szerint (csak a bal felső $1$-es ad nem nulla tagot), majd a kapott $(n-1) \times (n-1)$-es determináns mindegyik oszlopából emeljük ki a közös $(y_j - y_1)$ szorzótényezőt ($j = 2, 3, \dots, n$):
  $$V(y_1, \dots, y_n) = (y_2 - y_1)(y_3 - y_1)\cdots(y_n - y_1) \begin{vmatrix} 1 & 1 & \dots & 1 \\ y_2 & y_3 & \dots & y_n \\ \vdots & \vdots & \ddots & \vdots \\ y_2^{n-2} & y_3^{n-2} & \dots & y_n^{n-2} \end{vmatrix} = \left(\prod_{j=2}^n (y_j - y_1)\right) \cdot V(y_2, \dots, y_n).$$
  Az indukciós feltevés szerint $V(y_2, \dots, y_n) = \prod_{2 \le i < j \le n} (y_j - y_i)$, így a két szorzat egyesítésével:
  $$V(y_1, \dots, y_n) = \prod_{1 \le i < j \le n} (y_j - y_i). \quad \blacksquare$$

**2. bizonyítás (polinomok gyöktényezős felbontásával):**
Tekintsük $V(y_1, \dots, y_n)$-et mint az $y_n$ változó $P(y_n)$ polinomját (az utolsó oszlop szerint kifejtve látszik, hogy legfeljebb $(n-1)$-edfokú polinom $y_n$-ben, amelynek $y_n^{n-1}$ melletti főegyütthatója az $M_{nn} = V(y_1, \dots, y_{n-1})$ aldetermináns).
Ha $y_n$ helyére bármelyik $y_i$-t ($1 \le i \le n-1$) behelyettesítjük, akkor a determináns $i$-edik és $n$-edik oszlopa megegyezik, így a determináns $0$ lesz! Tehát $y_1, y_2, \dots, y_{n-1}$ mind gyökei a legfeljebb $(n-1)$-edfokú $P(y_n)$ polinomnak, amiből a gyöktényezős kiemelés miatt:
$$V(y_1, \dots, y_n) = V(y_1, \dots, y_{n-1}) \cdot \prod_{i=1}^{n-1} (y_n - y_i),$$
ahonnan indukcióval azonnal adódik a tétel.

---

### (c) A konstans főátlójú és konstans mellékelemű szimmetrikus determináns

**Eredmény:** $\det A = \big(a + (n - 1)b\big)(a - b)^{n-1}$.

**Részletes levezetés:**
1. *Sorösszegek kiemelése:* Vegyük észre, hogy a mátrix minden sorában (és minden oszlopában) pontosan egy darab $a$ és $(n - 1)$ darab $b$ szerepel, tehát minden sor elemeinek összege ugyanaz: $a + (n - 1)b$.
   Adjuk hozzá az 1. oszlophoz az összes többi oszlopot ($O_1 \leftarrow O_1 + O_2 + \dots + O_n$):
   $$\begin{vmatrix} a & b & \dots & b \\ b & a & \dots & b \\ \vdots & \vdots & \ddots & \vdots \\ b & b & \dots & a \end{vmatrix} = \begin{vmatrix} a + (n-1)b & b & \dots & b \\ a + (n-1)b & a & \dots & b \\ \vdots & \vdots & \ddots & \vdots \\ a + (n-1)b & b & \dots & a \end{vmatrix}.$$
2. *Kiemelés az első oszlopból:* Emeljük ki az 1. oszlopból a közös $a + (n - 1)b$ tényezőt:
   $$= \big(a + (n - 1)b\big) \begin{vmatrix} 1 & b & b & \dots & b \\ 1 & a & b & \dots & b \\ 1 & b & a & \dots & b \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 1 & b & b & \dots & a \end{vmatrix}.$$
3. *Felső háromszög alakra hozás:* Vonjuk ki az 1. sort az összes többi sorból ($S_k \leftarrow S_k - S_1$ minden $k = 2, 3, \dots, n$-re). Ekkor minden $k \ge 2$ sorban a főátlón kívüli $b - b = 0$ elemek kinullázódnak, és csak a főátlóban marad $a - b$:
   $$= \big(a + (n - 1)b\big) \begin{vmatrix} 1 & b & b & \dots & b \\ 0 & a - b & 0 & \dots & 0 \\ 0 & 0 & a - b & \dots & 0 \\ \vdots & \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & 0 & \dots & a - b \end{vmatrix} = \mathbf{\big(a + (n - 1)b\big)(a - b)^{n-1}}.$$

---

### (d) A tridiagonális determináns: $D_n = F_{2n+2}$

Jelölje $D_n$ az $n \times n$-es determinánst.
1. **Kezdőértékek kiszámítása:**
   - $n = 1$: $D_1 = |3| = 3$.
   - $n = 2$: $D_2 = \begin{vmatrix} 3 & 1 \\ 1 & 3 \end{vmatrix} = 3 \cdot 3 - 1 \cdot 1 = 8$.
   - $n = 3$: $D_3 = \begin{vmatrix} 3 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 3 \end{vmatrix} = 3 \cdot 8 - 1 \cdot 3 = 21$.

2. **Rekurzió felállítása ($n \ge 3$):**
   Fejtsük ki $D_n$-et az **első sor** szerint! Az első sorban csak az első két elem nem nulla ($a_{11} = 3$ és $a_{12} = 1$):
   $$D_n = 3 \cdot M_{11} - 1 \cdot M_{12}.$$
   - Az $M_{11}$ aldetermináns (az 1. sor és 1. oszlop elhagyásával) pontosan ugyanilyen szerkezetű $(n-1) \times (n-1)$-es tridiagonális determináns: $M_{11} = D_{n-1}$.
   - Az $M_{12}$ aldeterminánsban (az 1. sor és 2. oszlop elhagyásával) az új első oszlop legfelső eleme $1$, alatta pedig csupa $0$ áll:
     $$M_{12} = \begin{vmatrix} 1 & 1 & 0 & \dots & 0 \\ 0 & 3 & 1 & \dots & 0 \\ 0 & 1 & 3 & \dots & 0 \\ \vdots & \vdots & \vdots & \ddots & 1 \\ 0 & 0 & 0 & 1 & 3 \end{vmatrix}_{(n-1)\times(n-1)}.$$
     Ezt az első oszlopa szerint kifejtve egyetlen tag marad: $M_{12} = 1 \cdot D_{n-2}$.
   Így a keresett másodrendű lineáris rekurzió:
   $$D_n = 3D_{n-1} - D_{n-2} \qquad (n \ge 3), \qquad D_1 = 3,\ D_2 = 8.$$
   *(Ha formálisan definiáljuk $D_0 = 1$-et, a rekurzió már $n = 2$-re is teljesül: $D_2 = 3D_1 - D_0 = 9 - 1 = 8$.)*

3. **Kapcsolat a Fibonacci-számokkal ($F_1 = 1, F_2 = 1, F_3 = 2, F_4 = 3, F_5 = 5, F_6 = 8, F_7 = 13, F_8 = 21, \dots$):**
   Látjuk, hogy $D_1 = 3 = F_4$, $D_2 = 8 = F_6$, $D_3 = 21 = F_8$.
   **Állítás:** $D_n = F_{2n+2}$ minden $n \ge 1$-re.
   *Bizonyítás:* A Fibonacci-sorozat páros indexű tagjaira:
   $$F_{2n+2} = F_{2n+1} + F_{2n} = (F_{2n} + F_{2n-1}) + F_{2n} = 2F_{2n} + F_{2n-1}.$$
   Mivel azonban $F_{2n-1} = F_{2n} - F_{2n-2}$, ezt behelyettesítve:
   $$F_{2n+2} = 2F_{2n} + (F_{2n} - F_{2n-2}) = 3F_{2n} - F_{2n-2}.$$
   Tehát az $F_{2n+2}$ sorozat pontosan ugyanazt a $x_n = 3x_{n-1} - x_{n-2}$ rekurziót és ugyanazokat a kezdőértékeket ($F_4 = 3 = D_1$, $F_6 = 8 = D_2$) elégíti ki, mint $D_n$, így indukcióval minden $n \ge 1$-re **$D_n = F_{2n+2}$**.

4. **Zárt alak (a karakterisztikus egyenlettel):**
   A $D_n - 3D_{n-1} + D_{n-2} = 0$ rekurzió karakterisztikus egyenlete:
   $$\lambda^2 - 3\lambda + 1 = 0 \implies \lambda_{1,2} = \frac{3 \pm \sqrt{9 - 4}}{2} = \frac{3 \pm \sqrt{5}}{2}.$$
   Az általános megoldás $D_n = c_1 \lambda_1^n + c_2 \lambda_2^n$. A $D_0 = 1$ és $D_1 = 3$ feltételekből:
   $$\begin{cases} c_1 + c_2 = 1 \\ c_1 \lambda_1 + c_2 \lambda_2 = 3 \end{cases} \implies c_1 = \frac{\lambda_1}{\sqrt{5}}, \quad c_2 = -\frac{\lambda_2}{\sqrt{5}}.$$
   Így a zárt alak:
   $$D_n = \frac{1}{\sqrt{5}}\left[\left(\frac{3 + \sqrt{5}}{2}\right)^{n+1} - \left(\frac{3 - \sqrt{5}}{2}\right)^{n+1}\right].$$
   *(Mivel az aranymetszés $\varphi = \frac{1+\sqrt{5}}{2}$ négyzetére $\varphi^2 = \frac{6+2\sqrt{5}}{4} = \frac{3+\sqrt{5}}{2} = \lambda_1$ és $\psi^2 = \left(\frac{1-\sqrt{5}}{2}\right)^2 = \frac{3-\sqrt{5}}{2} = \lambda_2$, ez a Binet-képlet szerint valóban $\frac{\varphi^{2n+2} - \psi^{2n+2}}{\sqrt{5}} = F_{2n+2}$.)*

::: elmelet
**Elméleti háttér és bizonyítások — Vandermonde-determináns és másodrendű lineáris rekurziók.**

**1. A Vandermonde-determináns fő alkalmazása: a polinom-interpoláció egyértelműsége.**
*Tétel:* Ha $y_1, y_2, \dots, y_n \in \mathbb{R}$ páronként különböző pontok, akkor bármely $w_1, \dots, w_n \in \mathbb{R}$ értéksorozathoz **pontosan egy** olyan legfeljebb $(n-1)$-edfokú $P(x) = a_0 + a_1 x + \dots + a_{n-1} x^{n-1}$ polinom létezik, amelyre $P(y_j) = w_j$ ($j = 1, \dots, n$).
*Bizonyítás:* A $P(y_j) = w_j$ feltételek az $(a_0, a_1, \dots, a_{n-1})$ együtthatókra nézve egy $n$ egyenletből álló, $n$ ismeretlenes lineáris egyenletrendszert adnak, amelynek együtthatómátrixa éppen a Vandermonde-mátrix transzponáltja! Mivel a pontok páronként különbözők ($y_j \neq y_i$ minden $i \neq j$-re), a Vandermonde-determináns nem nulla:
$$\det V = \prod_{1 \le i < j \le n} (y_j - y_i) \neq 0.$$
Így az együtthatómátrix invertálható, tehát az egyenletrendszernek (a Cramer-szabály szerint) pontosan egy megoldása van. $\blacksquare$

**2. Állandó együtthatós másodrendű homogén lineáris rekurziók megoldása.**
*Tétel:* Ha a $D_n = a D_{n-1} + b D_{n-2}$ rekurzió $\lambda^2 - a\lambda - b = 0$ karakterisztikus egyenletének két különböző gyöke $\lambda_1 \neq \lambda_2$, akkor a rekurzió összes megoldása
$$D_n = c_1 \lambda_1^n + c_2 \lambda_2^n$$
alakú, ahol $c_1, c_2$ a $D_0, D_1$ kezdőértékek által egyértelműen meghatározott konstansok.
*Bizonyítás:*
1. *Megoldás:* Mivel $\lambda_i^2 = a\lambda_i + b$, azért $\lambda_i^n = a\lambda_i^{n-1} + b\lambda_i^{n-2}$, és a linearitás miatt bármely $c_1 \lambda_1^n + c_2 \lambda_2^n$ kombináció is kielégíti a rekurziót.
2. *Minden megoldást megkapunk:* A rekurzió bármely megoldását egyértelműen meghatározza a $(D_0, D_1)$ kezdőpár. A $\begin{cases} c_1 + c_2 = D_0 \\ c_1 \lambda_1 + c_2 \lambda_2 = D_1 \end{cases}$ lineáris egyenletrendszer determinánsa a $2 \times 2$-es Vandermonde-determináns: $\begin{vmatrix} 1 & 1 \\ \lambda_1 & \lambda_2 \end{vmatrix} = \lambda_2 - \lambda_1 \neq 0$. Ezért bármely $(D_0, D_1)$ kezdőpárhoz egyértelműen létezik $(c_1, c_2)$, így a fenti képlet az összes megoldást megadja. $\blacksquare$
:::

---

## 3. feladat

Ha egy $B \in \mathbb{R}^{4 \times 4}$ mátrixra $\det B = 3$, akkor mennyi $\det(B + B + B)$?

**Megoldás.**

A mátrixok összeadásának definíciója szerint $B + B + B = 3B$, ami azt jelenti, hogy a $B$ mátrix **minden egyes elemét** (és így **mind a 4 sorát**) megszorozzuk $3$-mal.
A determináns soronkénti homogenitása miatt egyetlen sor $3$-szorosára változtatása a determinánst $3$-szorosára növeli. Mivel egy $4 \times 4$-es mátrixnak $4$ sora van, mind a $4$ sorból külön-külön kiemelhetünk egy-egy $3$-as szorzótényezőt:
$$\det(B + B + B) = \det(3B) = 3^4 \cdot \det B = 81 \cdot 3 = \mathbf{243}.$$

*(Gyakori hiba: $\det(3B)$ **nem** $3 \det B = 9$, mert a determináns nem lineáris az egész mátrixban, hanem soronként külön-külön lineáris, azaz multilineáris!)*

::: elmelet
**Elméleti háttér és bizonyítás — a determináns multilinearitása és a $\det(cA) = c^n \det A$ azonosság.**

**Tétel:** *Tetszőleges $A \in \mathbb{R}^{n \times n}$ mátrixra és $c \in \mathbb{R}$ skalárra:*
$$\det(cA) = c^n \det A.$$

**1. bizonyítás (a Leibniz-féle definícióból):**
A $cA$ mátrix $(i, j)$-edik eleme $c \cdot a_{ij}$. Írjuk be ezt a Leibniz-képletbe:
$$\det(cA) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, (c a_{1\sigma(1)})(c a_{2\sigma(2)})\cdots(c a_{n\sigma(n)}).$$
Minden egyes tagban $n$ darab tényező szorzata áll, és mindegyik tényezőből kiemelhető egy $c$, vagyis tagonként $c^n$ emelhető ki:
$$\det(cA) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, c^n\, a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)} = c^n \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, a_{1\sigma(1)} \cdots a_{n\sigma(n)} = c^n \det A. \quad \blacksquare$$

**2. bizonyítás (a soronkénti linearitásból):**
Jelölje $s_1, s_2, \dots, s_n$ az $A$ mátrix sorvektorait. A determináns mint a sorvektorok $D(s_1, \dots, s_n)$ függvénye minden argumentumában külön-külön homogén ($D(\dots, c s_i, \dots) = c D(\dots, s_i, \dots)$). Így lépésenként kiemelve $c$-t az 1., 2., …, $n$-edik sorból:
$$\det(cA) = D(cs_1, cs_2, \dots, cs_n) = c D(s_1, cs_2, \dots, cs_n) = c^2 D(s_1, s_2, cs_3, \dots, cs_n) = \dots = c^n D(s_1, \dots, s_n) = c^n \det A. \quad \blacksquare$$
:::

---

## 4. feladat (házi feladat)

Számítsuk ki az alábbi $3 \times 3$-as determináns értékét, ha tudjuk, hogy az elemei a bal felső sarokból jobbrafelé olvasva egy számtani sorozatot alkotnak:
$$\begin{vmatrix} a & a + d & a + 2d \\ a + 3d & a + 4d & a + 5d \\ a + 6d & a + 7d & a + 8d \end{vmatrix}.$$

**Megoldás.**

**A determináns értéke $0$** (tetszőleges $a, d \in \mathbb{R}$ esetén).

*1. módszer (az első sor kivonásával — arányos sorok):*
Vonjuk ki az 1. sort a 2. és a 3. sorból is ($S_2 \leftarrow S_2 - S_1$ és $S_3 \leftarrow S_3 - S_1$). Ezek az elemi sorműveletek nem változtatják a determináns értékét:
$$\begin{vmatrix} a & a + d & a + 2d \\ a + 3d & a + 4d & a + 5d \\ a + 6d & a + 7d & a + 8d \end{vmatrix} = \begin{vmatrix} a & a + d & a + 2d \\ 3d & 3d & 3d \\ 6d & 6d & 6d \end{vmatrix}.$$
Látható, hogy az új 3. sor pontosan a 2. sor kétszerese: $S'_3 = 2 S'_2$. Ha tehát a 3. sorból kivonjuk a 2. sor kétszeresét ($S'_3 \leftarrow S'_3 - 2S'_2$), egy csupa nulla sort kapunk:
$$= \begin{vmatrix} a & a + d & a + 2d \\ 3d & 3d & 3d \\ 0 & 0 & 0 \end{vmatrix} = \mathbf{0}.$$

*2. módszer (szomszédos sorok különbségével):*
A számtani sorozat miatt $S_2 - S_1 = (3d, 3d, 3d)$ és $S_3 - S_2 = (3d, 3d, 3d)$, vagyis $S_3 - S_2 = S_2 - S_1$, átrendezve:
$$S_1 - 2S_2 + S_3 = (0, 0, 0).$$
A három sorvektor lineárisan összefüggő, így a determináns $0$.

::: elmelet
**Elméleti háttér és bizonyítás — miért $0$ a determináns, ha a sorok lineárisan összefüggők?**

**Tétel:** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix sorvektorai (vagy oszlopvektorai) lineárisan összefüggők, akkor $\det A = 0$.*

**Bizonyítás:**
1. *Először lássuk be, hogy ha egy mátrixban van csupa nulla sor, akkor $\det A = 0$:*
   A Leibniz-definícióban ($\sum_{\sigma} \operatorname{sgn}(\sigma) a_{1\sigma(1)}\cdots a_{n\sigma(n)}$) minden egyes szorzat tartalmaz egy elemet a csupa nulla sorból, így minden szorzat $0$, tehát az összeg is $0$.
2. *Másodszor, ha a mátrix két sora megegyezik ($S_p = S_q$, $p \neq q$), akkor $\det A = 0$:*
   Cseréljük fel a $p$-edik és a $q$-adik sort! Egyrészt a két sor egyenlősége miatt ugyanazt az $A$ mátrixot kapjuk vissza, másrészt egy sorcsere $(-1)$-szeresére változtatja a determinánst:
   $$\det A = -\det A \implies 2\det A = 0 \implies \det A = 0.$$
3. *Általános eset (lineárisan összefüggő sorok):*
   Ha az $S_1, \dots, S_n$ sorok lineárisan összefüggők, akkor valamelyik sor (mondjuk $S_k$) kifejezhető a többi sor lineáris kombinációjaként:
   $$S_k = \sum_{i \neq k} c_i S_i.$$
   A determináns $k$-adik sorában való linearitása miatt:
   $$\det A = D\left(S_1, \dots, \sum_{i \neq k} c_i S_i, \dots, S_n\right) = \sum_{i \neq k} c_i\, D(S_1, \dots, \underbrace{S_i}_{k\text{-adik hely}}, \dots, S_n).$$
   A jobb oldali összeg minden egyes determinánsában az $i$-edik és a $k$-adik sor megegyezik (mindkettő $S_i$), ezért a 2. pont szerint mindegyik determináns $0$, így $\det A = \sum_{i \neq k} c_i \cdot 0 = 0$. $\blacksquare$
:::

---

## 5. feladat

Egy $2026 \times 2026$-os determináns minden oszlopa számtani sorozat. Mennyi az értéke?

**Megoldás.**

**A determináns értéke $0$.** (Sőt, ez bármely $n \ge 3$ méretű ilyen determinánsra igaz!)

**Részletes indoklás:**
Jelölje a $j$-edik oszlopban álló számtani sorozat első elemét $c_j$, differenciáját (különbségét) pedig $d_j$ ($j = 1, 2, \dots, 2026$). Ekkor a mátrix $i$-edik sorának $j$-edik eleme:
$$a_{ij} = c_j + (i - 1)d_j \qquad (1 \le i, j \le 2026).$$
Vektoriálisan felírva, ha $\mathbf{c} = (c_1, c_2, \dots, c_{2026})$ és $\mathbf{d} = (d_1, d_2, \dots, d_{2026})$, akkor a mátrix $i$-edik sora:
$$S_i = \mathbf{c} + (i - 1)\mathbf{d}.$$
Speciálisan az első három sorra (mivel $2026 \ge 3$, van legalább három sor):
$$S_1 = \mathbf{c}, \qquad S_2 = \mathbf{c} + \mathbf{d}, \qquad S_3 = \mathbf{c} + 2\mathbf{d}.$$
Vegyük a szomszédos sorok különbségét:
$$S_2 - S_1 = \mathbf{d} \quad \text{és} \quad S_3 - S_2 = \mathbf{d}.$$
A két különbség egyenlő, tehát:
$$S_3 - S_2 = S_2 - S_1 \iff S_1 - 2S_2 + S_3 = \mathbf{0}.$$
Ha tehát a 3. soron elvégezzük az $S_3 \leftarrow S_3 - 2S_2 + S_1$ elemi sorműveletet (a 3. sorhoz hozzáadjuk az 1. sort és a 2. sor $(-2)$-szeresét, ami nem változtatja a determinánst), a 3. sor csupa nullává válik. Csupa nulla sort tartalmazó determináns értéke pedig **$0$**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — altérdimenzió, rang és differenciasorozatok.**

A fenti $S_i = \mathbf{c} + (i - 1)\mathbf{d}$ képlet megmutatja, hogy a mátrix **mind a $2026$ sora** a két vektorból álló $\{\mathbf{c}, \mathbf{d}\}$ rendszer lineáris kombinációja, vagyis a mátrix sortere legfeljebb $2$-dimenziós ($\operatorname{rang}(A) \le 2$).
- Ha egy $n \times n$-es mátrix rangja legfeljebb $r$, akkor minden $n > r$ esetén a sorai szükségszerűen lineárisan összefüggők (hiszen egy legfeljebb $r$-dimenziós altérben bármely $r$-nél több vektor összefüggő), így $\det A = 0$.
- **Általánosítás polinomokra:** Ha egy $n \times n$-es mátrix minden oszlopában egy legfeljebb $k$-adfokú polinom értékei állnak ($a_{ij} = P_j(i)$, ahol $\deg P_j \le k$; a számtani sorozat a $k = 1$ elsőfokú eset), akkor minden sor az $1, i, i^2, \dots, i^k$ hatványokhoz tartozó $k + 1$ darab rögzített sorvektor lineáris kombinációja. Így $\operatorname{rang}(A) \le k + 1$, tehát minden **$n \ge k + 2$ esetén a determináns $0$** (és a $(k+1)$-edik differencia $\sum_{m=0}^{k+1} (-1)^m \binom{k+1}{m} S_{m+1} = \mathbf{0}$).
:::

---

## 6. feladat

Egy egész elemű determinánsban minden sorösszeg osztható 13-mal. Igazoljuk, hogy a determináns értéke is osztható 13-mal.

**Megoldás.**

Legyen $A = (a_{ij}) \in \mathbb{Z}^{n \times n}$ egész elemű mátrix, és jelölje $O_1, O_2, \dots, O_n$ az oszlopvektorait.
A feltétel szerint minden $i \in \{1, 2, \dots, n\}$ sorra a sorösszeg osztható $13$-mal, azaz létezik olyan $k_i \in \mathbb{Z}$ egész szám, hogy:
$$\sum_{j=1}^n a_{ij} = 13 k_i.$$

**1. bizonyítás (oszlopművelettel és kiemeléssel):**
Adjuk hozzá az utolsó ($n$-edik) oszlophoz az összes többi oszlopot:
$$O_n \leftarrow O_1 + O_2 + \dots + O_{n-1} + O_n.$$
Mivel egy oszlophoz más oszlopok többszöröseit hozzáadva a determináns értéke nem változik, az így kapott mátrix determinánsa továbbra is $\det A$. Az új utolsó oszlop $i$-edik eleme éppen az $i$-edik sorösszeg, azaz $13 k_i$:
$$\det A = \begin{vmatrix} a_{11} & \dots & a_{1,n-1} & 13k_1 \\ a_{21} & \dots & a_{2,n-1} & 13k_2 \\ \vdots & \ddots & \vdots & \vdots \\ a_{n1} & \dots & a_{n,n-1} & 13k_n \end{vmatrix}.$$
A determináns oszloponkénti homogenitása miatt az utolsó oszlopból kiemelhetjük a $13$-as szorzótényezőt:
$$\det A = 13 \cdot \begin{vmatrix} a_{11} & \dots & a_{1,n-1} & k_1 \\ a_{21} & \dots & a_{2,n-1} & k_2 \\ \vdots & \ddots & \vdots & \vdots \\ a_{n1} & \dots & a_{n,n-1} & k_n \end{vmatrix} = 13 \cdot \det A'.$$
Mivel az $A'$ mátrix minden egyes eleme egész szám ($a_{ij} \in \mathbb{Z}$ és $k_i \in \mathbb{Z}$), a Leibniz-definíció szerint $\det A'$ egész számok szorzatainak összege és különbsége, tehát **$\det A' \in \mathbb{Z}$ egész szám**.
Ebből azonnal következik, hogy $13 \mid \det A$. $\blacksquare$

**2. bizonyítás (modulo 13, a $\mathbb{Z}_{13}$ test felett):**
Tekintsük a mátrixot modulo $13$, azaz a $\mathbb{Z}_{13}$ prímszám-elemszámú test felett! A feltétel szerint minden sorösszeg $0 \pmod{13}$, ami pontosan azt jelenti, hogy az oszlopok összege a nullvektor $\mathbb{Z}_{13}^n$-ben:
$$1 \cdot O_1 + 1 \cdot O_2 + \dots + 1 \cdot O_n \equiv \mathbf{0} \pmod{13}.$$
Az oszlopvektorok tehát lineárisan összefüggők a $\mathbb{Z}_{13}$ test felett, ezért a $\mathbb{Z}_{13}$-beli determináns nulla: $\det A \equiv 0 \pmod{13}$, azaz $13 \mid \det A$. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — miért egész az egész elemű mátrix determinánsa, és miért működnek az oszlopműveletek?**

**1. Tétel ($\det A^T = \det A$):** *Bármely $n \times n$-es mátrix transzponáltjának determinánsa megegyezik az eredeti mátrix determinánsával.*
*Bizonyítás:* Legyen $B = A^T$, ekkor $b_{ij} = a_{ji}$. A Leibniz-képlet szerint:
$$\det(A^T) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n b_{i\sigma(i)} = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^n a_{\sigma(i), i}.$$
A szorzatban rendezzük át a tényezőket az első index ($j = \sigma(i)$) szerint! Mivel $\sigma$ bijekció, $i = \sigma^{-1}(j)$, így $\prod_{i=1}^n a_{\sigma(i), i} = \prod_{j=1}^n a_{j, \sigma^{-1}(j)}$. Továbbá $\sigma$ és $\sigma^{-1}$ inverziószáma (és így előjele) megegyezik ($\operatorname{sgn}(\sigma) = \operatorname{sgn}(\sigma^{-1})$), és amikor $\sigma$ végigfut $S_n$-en, $\sigma^{-1}$ is pontosan egyszer fut végig $S_n$-en. Így:
$$\det(A^T) = \sum_{\sigma^{-1} \in S_n} \operatorname{sgn}(\sigma^{-1}) \prod_{j=1}^n a_{j, \sigma^{-1}(j)} = \det A. \quad \blacksquare$$
*Következmény:* Minden sorműveleti szabály érvényes oszlopműveletekre is!

**2. Vigyázat a kiemelésnél egész oszthatósági feladatokban:**
Ha egy egész elemű determinánsban oszthatóságot akarunk igazolni (pl. $13 \mid \det A$), **nem szabad** olyan sorműveletet végezni, amelynél tört számmal ($\frac{1}{2}$, $\frac{1}{3}$ stb.) osztunk, mert akkor a kapott $A'$ mátrix már nem lenne egész elemű, és $13 \cdot \det A'$-ből nem következne a $13$-mal való oszthatóság! A fenti megoldásban csak egész együtthatós oszlopösszeadást végeztünk, így $A'$ minden eleme garantáltan egész maradt.
:::

---

## 7. feladat

Egy 3x3-as determináns egyjegyű számokból áll. Minden oszlopban a három számjegyből felülről lefelé összeolvasott háromjegyű szám osztható 11-gyel. Igazoljuk, hogy a determináns is osztható 11-gyel.

**Megoldás.**

Jelölje a determináns három sorát $S_1 = (a_1, a_2, a_3)$, $S_2 = (b_1, b_2, b_3)$ és $S_3 = (c_1, c_2, c_3)$, ahol $a_j, b_j, c_j \in \{0, 1, \dots, 9\}$ számjegyek.
A $j$-edik oszlop számjegyeiből felülről lefelé összeolvasott háromjegyű szám helyiértékes felírása:
$$N_j = \overline{a_j b_j c_j} = 100 a_j + 10 b_j + c_j \qquad (j = 1, 2, 3).$$
A feladat feltétele szerint $11 \mid N_j$ minden $j \in \{1, 2, 3\}$-ra, tehát $N_j = 11 k_j$ valamely $k_j \in \mathbb{Z}$ egész számmal.

**1. megoldás (a tízes számrendszerbeli helyiértékekkel):**
Adjuk hozzá a 3. sorhoz az 1. sor $100$-szorosát és a 2. sor $10$-szeresét:
$$S_3 \leftarrow S_3 + 100 S_1 + 10 S_2.$$
Mivel a 3. sorhoz a többi sor többszöröseit adtuk hozzá, a determináns értéke nem változik! Az új 3. sor elemei pedig éppen az $N_1, N_2, N_3$ háromjegyű számok lesznek:
$$\det A = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ c_1 & c_2 & c_3 \end{vmatrix} = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ 100a_1 + 10b_1 + c_1 & 100a_2 + 10b_2 + c_2 & 100a_3 + 10b_3 + c_3 \end{vmatrix} = \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ 11k_1 & 11k_2 & 11k_3 \end{vmatrix}.$$
Emeljük ki a 3. sorból a $11$-es közös tényezőt:
$$\det A = 11 \cdot \begin{vmatrix} a_1 & a_2 & a_3 \\ b_1 & b_2 & b_3 \\ k_1 & k_2 & k_3 \end{vmatrix}.$$
Mivel $a_j, b_j, k_j$ mind egész számok, a jobb oldali determináns egész szám, tehát **$11 \mid \det A$**. $\blacksquare$

**2. megoldás (a 11-gyel való oszthatósági szabállyal):**
Mivel $10 \equiv -1 \pmod{11}$ és $100 = 10^2 \equiv (-1)^2 = 1 \pmod{11}$, a háromjegyű számra:
$$N_j = 100a_j + 10b_j + c_j \equiv a_j - b_j + c_j \pmod{11}.$$
A $11 \mid N_j$ feltétel tehát ekvivalens azzal, hogy a váltakozó előjelű számjegyösszeg osztható $11$-gyel: $11 \mid (a_j - b_j + c_j)$.
Ezért elég az $S_3 \leftarrow S_3 + S_1 - S_2$ sorműveletet elvégezni: az új harmadik sor $(a_1 - b_1 + c_1,\ a_2 - b_2 + c_2,\ a_3 - b_3 + c_3)$ minden eleme osztható $11$-gyel, amiből a $11$ kiemelhető. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — sorok lineáris kombinációjának hozzáadása és általánosítás.**

**Tétel:** *Ha egy $A$ mátrix $k$-adik sorához hozzáadjuk a többi sor tetszőleges $\sum_{i \neq k} c_i S_i$ lineáris kombinációját, a determináns értéke nem változik.*
*Bizonyítás:* A determináns $k$-adik sorában való linearitása miatt:
$$D\left(S_1, \dots, S_k + \sum_{i \neq k} c_i S_i, \dots, S_n\right) = D(S_1, \dots, S_k, \dots, S_n) + \sum_{i \neq k} c_i D(S_1, \dots, \underbrace{S_i}_{k\text{-adik hely}}, \dots, S_n).$$
A szummában szereplő minden determinánsban az $i$-edik és a $k$-adik sor megegyezik ($S_i$), így értékük $0$. Tehát csak az eredeti $D(S_1, \dots, S_k, \dots, S_n) = \det A$ tag marad. $\blacksquare$

*Általánosítás:* Ugyanez a bizonyítás működik bármely $n \times n$-es determinánsra és tetszőleges $B$ alapú számrendszerre: ha az oszlopok számjegyeiből összeolvasott $n$-jegyű számok mind oszthatók egy $d$ egész számmal, akkor az $S_n \leftarrow \sum_{i=1}^n B^{n-i} S_i$ sorművelet után az utolsó sor minden eleme osztható lesz $d$-vel, így $d \mid \det A$.
:::

---

## 8. feladat

Hány inverzió van az alábbi permutációkban, illetve a 'hátulról előre' permutációban?
$$\begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 3 & 1 & 4 & 2 & 8 & 5 & 7 & 6 \end{pmatrix} \quad \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 8 & 2 & 4 & 6 & 1 & 3 & 5 & 7 \end{pmatrix} \quad \begin{pmatrix} a & b & c & d & e \\ b & e & a & c & d \end{pmatrix}$$

**Megoldás.**

Egy $\sigma$ permutációban az $(i, j)$ helypár inverziót alkot, ha $i < j$, de $\sigma(i) > \sigma(j)$. A szisztematikus számoláshoz az alsó sorban balról jobbra haladva minden elemhez megszámoljuk, **hány nála kisebb elem áll tőle jobbra** (ez az ún. inverzióvektor), majd ezeket összeadjuk.

1. **Első permutáció: $\sigma_1 = (3, 1, 4, 2, 8, 5, 7, 6)$**
   - A $3$-tól jobbra nála kisebbek: $1, 2$ $\longrightarrow$ **$2$ db** (a $(3,1)$ és $(3,2)$ párok)
   - Az $1$-től jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   - A $4$-től jobbra nála kisebb: $2$ $\longrightarrow$ **$1$ db** (a $(4,2)$ pár)
   - A $2$-től jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   - A $8$-tól jobbra nála kisebbek: $5, 7, 6$ $\longrightarrow$ **$3$ db** (a $(8,5), (8,7), (8,6)$ párok)
   - Az $5$-től jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   - A $7$-től jobbra nála kisebb: $6$ $\longrightarrow$ **$1$ db** (a $(7,6)$ pár)
   - A $6$-tól jobbra nála kisebb: nincs $\longrightarrow$ **$0$ db**
   **Összesen:** $I(\sigma_1) = 2 + 0 + 1 + 0 + 3 + 0 + 1 + 0 = \mathbf{7}$ **inverzió** (tehát $\sigma_1$ **páratlan** permutáció, $\operatorname{sgn}(\sigma_1) = (-1)^7 = -1$).

2. **Második permutáció: $\sigma_2 = (8, 2, 4, 6, 1, 3, 5, 7)$**
   - A $8$-tól jobbra nála kisebbek: $2, 4, 6, 1, 3, 5, 7$ $\longrightarrow$ **$7$ db**
   - A $2$-től jobbra nála kisebb: $1$ $\longrightarrow$ **$1$ db**
   - A $4$-től jobbra nála kisebbek: $1, 3$ $\longrightarrow$ **$2$ db**
   - A $6$-tól jobbra nála kisebbek: $1, 3, 5$ $\longrightarrow$ **$3$ db**
   - Az $1, 3, 5, 7$ elemek növekvő sorrendben zárják a sort, utánuk már nincs náluk kisebb $\longrightarrow$ **$0 + 0 + 0 + 0 = 0$ db**
   **Összesen:** $I(\sigma_2) = 7 + 1 + 2 + 3 + 0 + 0 + 0 + 0 = \mathbf{13}$ **inverzió** (tehát $\sigma_2$ **páratlan** permutáció, $\operatorname{sgn}(\sigma_2) = (-1)^{13} = -1$).

3. **Harmadik permutáció: $\sigma_3 = \begin{pmatrix} a & b & c & d & e \\ b & e & a & c & d \end{pmatrix}$**
   A természetes ábécésorrend ($a < b < c < d < e$, vagy számokkal $1 < 2 < 3 < 4 < 5$) szerint az alsó sor $(b, e, a, c, d)$, azaz $(2, 5, 1, 3, 4)$:
   - A $b$-től jobbra nála kisebb: $a$ $\longrightarrow$ **$1$ db** (a $(b,a)$ pár)
   - Az $e$-től jobbra nála kisebbek: $a, c, d$ $\longrightarrow$ **$3$ db** (az $(e,a), (e,c), (e,d)$ párok)
   - Az $a, c, d$ elemek ábécésorrendben állnak, utánuk nincs náluk kisebb $\longrightarrow$ **$0 + 0 + 0 = 0$ db**
   **Összesen:** $I(\sigma_3) = 1 + 3 + 0 + 0 + 0 = \mathbf{4}$ **inverzió** (tehát $\sigma_3$ **páros** permutáció, $\operatorname{sgn}(\sigma_3) = (-1)^4 = +1$).

4. **A „hátulról előre” permutáció: $\rho_n = \begin{pmatrix} 1 & 2 & \dots & n-1 & n \\ n & n-1 & \dots & 2 & 1 \end{pmatrix}$**
   Ebben a permutációban az elemek szigorúan csökkenő sorrendben állnak: bármely $1 \le i < j \le n$ indexpárra $\rho_n(i) = n + 1 - i > n + 1 - j = \rho_n(j)$, vagyis **minden egyes számpár inverzióban áll**!
   - Elemről elemre számolva: az $n$ után $n-1$ kisebb elem áll, az $n-1$ után $n-2$, …, a $2$ után $1$, az $1$ után $0$.
   - Összegük:
     $$I(\rho_n) = (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2} = \mathbf{\binom{n}{2}}.$$
   Speciálisan $n = 8$ elemre $\binom{8}{2} = \mathbf{28}$ inverzió (páros), $n = 5$ elemre pedig $\binom{5}{2} = \mathbf{10}$ inverzió (páros).

::: elmelet
**Elméleti háttér és bizonyítás — az inverzióvektor és az inverz permutáció inverziószáma.**

**1. Tétel (Inverzióvektor és bijekció):**
Jelölje $b_i$ azt, hogy a $\sigma$ permutációban a $\sigma(i)$ elemtől jobbra hány nála kisebb elem áll ($0 \le b_i \le n - i$). Ekkor $I(\sigma) = \sum_{i=1}^n b_i$, és a $\sigma \mapsto (b_1, b_2, \dots, b_n)$ hozzárendelés **bijekció** az $S_n$ permutációk és a $\{0, \dots, n-1\} \times \{0, \dots, n-2\} \times \dots \times \{0\}$ halmaz ($n!$ elemű szorzathalmaz) között.
*Következmény:* Az inverziók száma $0$ (csak az identikus permutációra: $b_i = 0$) és $\sum_{i=1}^n (n-i) = \binom{n}{2}$ (csak a hátulról előre permutációra: $b_i = n - i$) között vehet fel értékeket.

**2. Tétel ($I(\sigma^{-1}) = I(\sigma)$):** *Egy permutációnak és az inverzének pontosan ugyanannyi inverziója van, így előjelük is megegyezik.*
*Bizonyítás:* Egy $(i, j)$ indexpár ($1 \le i, j \le n$) pontosan akkor alkot inverziót $\sigma$-ban, ha az $(i - j)$ és $(\sigma(i) - \sigma(j))$ különbségek ellentétes előjelűek, azaz $\frac{\sigma(i) - \sigma(j)}{i - j} < 0$. Vezessük be az $u = \sigma(i)$, $v = \sigma(j)$ jelölést; ekkor $i = \sigma^{-1}(u)$ és $j = \sigma^{-1}(v)$. Az $(i, j)$ pár tehát pontosan akkor inverzió $\sigma$-ban, ha az $(u, v)$ értékpár inverzió $\sigma^{-1}$-ben! Mivel $\sigma$ bijekció az elemek párjain, az inverzióban álló párok száma megegyezik: $I(\sigma^{-1}) = I(\sigma)$. $\blacksquare$
:::

---

## 9. feladat

Hány inverzió lehet maximum egy 6 elemű halmaz egy páros permutációjában?

**Megoldás.**

**A maximum $14$ inverzió.**

**Részletes indoklás:**
1. Egy $n = 6$ elemű halmaz bármely $\sigma \in S_6$ permutációjában összesen $\binom{6}{2} = \frac{6 \cdot 5}{2} = 15$ darab elem-pár van. Ezért az inverziók száma legfeljebb $15$ lehet:
   $$I(\sigma) \le 15.$$
2. A $15$ viszont **páratlan szám**, így egy $15$ inverziójú permutáció (ilyen egyetlenegy van, a $\rho_6 = (6, 5, 4, 3, 2, 1)$ „hátulról előre” permutáció) **páratlan permutáció**, nem pedig páros!
3. Mivel páros permutációban az inverziók száma definíció szerint páros egész szám, a $15$-nél nem nagyobb legnagyobb páros szám a **$14$**.
4. Meg kell még mutatnunk, hogy létezik is pontosan $14$ inverziójú permutáció $S_6$-ban! Vegyük a $15$ inverziójú $(6, 5, 4, 3, 2, 1)$ permutációt, és cseréljünk fel benne két szomszédos elemet, például az utolsó kettőt:
   $$\sigma = (6, 5, 4, 3, 1, 2).$$
   Ebben a permutációban az $(1, 2)$ pár kivételével minden más pár fordított sorrendben áll, így az inverziók száma pontosan $15 - 1 = \mathbf{14}$ (ami páros, így $\sigma$ páros permutáció). *(Megjegyzés: összesen 5 ilyen permutáció van $S_6$-ban, aszerint, hogy a $\rho_6$-ban melyik szomszédos $(k+1, k)$ párt cseréljük fel.)*

::: elmelet
**Elméleti háttér és bizonyítás — hogyan változtatja egy elemcsere (transzpozíció) az inverziók számát?**

**1. Lemma (Szomszédos elemek cseréje):** *Ha egy $\sigma$ permutációban felcseréljük a szomszédos $k$-adik és $(k+1)$-edik pozíción álló elemeket, akkor az inverziók száma pontosan $1$-gyel nő vagy $1$-gyel csökken.*
*Bizonyítás:* Jelölje az új permutációt $\sigma'$. A csere csak a $\{k, k+1\}$ pozíciópár egymáshoz viszonyított sorrendjét fordítja meg; minden más $\{i, j\}$ pozíciópárban (akár egyik, akár mindkét index kívül esik $\{k, k+1\}$-en) a két elem egymáshoz viszonyított bal-jobb sorrendje változatlan marad!
- Ha $\sigma(k) < \sigma(k+1)$ volt, akkor $\{k, k+1\}$ nem volt inverzió $\sigma$-ban, de inverzió lesz $\sigma'$-ben $\implies I(\sigma') = I(\sigma) + 1$.
- Ha $\sigma(k) > \sigma(k+1)$ volt, akkor $\{k, k+1\}$ inverzió volt $\sigma$-ban, de megszűnik $\sigma'$-ben $\implies I(\sigma') = I(\sigma) - 1$. $\blacksquare$

**2. Tétel (Tetszőleges transzpozíció hatása a paritásra):** *Ha egy permutációban bármely két (nem feltétlenül szomszédos) elemet felcserélünk, az inverziók száma páratlan számmal változik, tehát a permutáció előjele az ellentettjére változik:*
$$\operatorname{sgn}(\tau \circ \sigma) = -\operatorname{sgn}(\sigma).$$
*Bizonyítás:* Tegyük fel, hogy a $p$-edik és a $q$-adik helyen álló elemet cseréljük fel ($p < q$, távolságuk $d = q - p \ge 1$). Ezt a cserét elérhetjük szomszédos cserék sorozatával:
1. A $p$-edik elemet $d$ darab szomszédos jobbra-cserével elmozgatjuk a $q$-adik helyre (eközben az eredeti $q$-adik elem a $(q-1)$-edik helyre csúszik balra).
2. Az eredeti $q$-adik elemet $(d - 1)$ darab szomszédos balra-cserével elmozgatjuk a $p$-edik helyre.
Összesen $d + (d - 1) = 2d - 1$ darab szomszédos cserét hajtottunk végre. Mivel az 1. Lemma szerint minden szomszédos csere $\pm 1$-gyel (tehát megváltozott paritással) módosítja az inverziószámot, páratlan sok ($2d - 1$) szomszédos csere után az inverziószám paritása biztosan megfordul! $\blacksquare$
:::

---

## 10. feladat

Adjuk meg a 9. feladatban szereplő és az alábbi permutációk diszjunkt ciklusfelbontását és előjelét:
$$(135)(24)(531)(14), \qquad (1357246)(357)(1357246)^{-1}, \qquad [(12)(13)(14)]^{2026}.$$

**Megoldás.**

*(Megjegyzés: A feladatlap szövege a „9. feladatban szereplő” permutációkra hivatkozik, de a 9. feladatban nem szerepeltek konkrét permutációk — a feladatsor készítője nyilván a **8. feladatban** megadott három permutációra gondolt, és kiegészítésként a 9. feladatbeli $(6, 5, 4, 3, 1, 2)$ permutációt is megadjuk.)*

Egy $k$ hosszúságú ciklus előjele $(-1)^{k-1}$ (tehát a **páros hosszúságú ciklus páratlan**, a **páratlan hosszúságú ciklus páros**!), egy permutáció előjele pedig a ciklusai előjelének szorzata.

### I. A 8. (és 9.) feladat permutációinak diszjunkt ciklusfelbontása és előjele

1. **$\sigma_1 = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 3 & 1 & 4 & 2 & 8 & 5 & 7 & 6 \end{pmatrix}$:**
   Követjük az elemek útját, amíg vissza nem érünk a kiinduló elemhez:
   - $1 \mapsto 3 \mapsto 4 \mapsto 2 \mapsto 1$ $\longrightarrow$ $(1\,3\,4\,2)$ ($4$-ciklus)
   - A legkisebb még nem szereplő elem az $5$: $5 \mapsto 8 \mapsto 6 \mapsto 5$ $\longrightarrow$ $(5\,8\,6)$ ($3$-ciklus)
   - A $7$ fixpont ($7 \mapsto 7$), az $1$-ciklusokat nem írjuk ki.
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,3\,4\,2)(5\,8\,6)}$.
   - **Előjel:** $\operatorname{sgn}(\sigma_1) = (-1)^{4-1} \cdot (-1)^{3-1} = (-1)^3 \cdot (-1)^2 = (-1) \cdot 1 = \mathbf{-1}$ (**páratlan**, összhangban a 8. feladatban számolt $7$ inverzióval).

2. **$\sigma_2 = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 & 6 & 7 & 8 \\ 8 & 2 & 4 & 6 & 1 & 3 & 5 & 7 \end{pmatrix}$:**
   - $1 \mapsto 8 \mapsto 7 \mapsto 5 \mapsto 1$ $\longrightarrow$ $(1\,8\,7\,5)$ ($4$-ciklus)
   - $2 \mapsto 2$ (fixpont)
   - $3 \mapsto 4 \mapsto 6 \mapsto 3$ $\longrightarrow$ $(3\,4\,6)$ ($3$-ciklus)
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,8\,7\,5)(3\,4\,6)}$.
   - **Előjel:** $\operatorname{sgn}(\sigma_2) = (-1)^{4-1} \cdot (-1)^{3-1} = (-1) \cdot 1 = \mathbf{-1}$ (**páratlan**, összhangban a $13$ inverzióval).

3. **$\sigma_3 = \begin{pmatrix} a & b & c & d & e \\ b & e & a & c & d \end{pmatrix}$:**
   - $a \mapsto b \mapsto e \mapsto d \mapsto c \mapsto a$ $\longrightarrow$ egyetlen $5$ hosszú ciklus.
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(a\,b\,e\,d\,c)}$.
   - **Előjel:** $\operatorname{sgn}(\sigma_3) = (-1)^{5-1} = (-1)^4 = \mathbf{+1}$ (**páros**, összhangban a $4$ inverzióval).

4. *(A 9. feladatbeli $(6, 5, 4, 3, 1, 2)$ permutáció: $1 \mapsto 6 \mapsto 2 \mapsto 5 \mapsto 1$ és $3 \mapsto 4 \mapsto 3$, ciklusfelbontása $\mathbf{(1\,6\,2\,5)(3\,4)}$, előjele $(-1)^{4-1}(-1)^{2-1} = (-1)(-1) = \mathbf{+1}$, páros.)*

---

### II. A megadott ciklusszorzatok felbontása és előjele

A függvénykompozíció szokásos konvenciója szerint **jobbról balra** komponálunk (vagyis $(\alpha\beta)(x) = \alpha(\beta(x))$, a jobb szélső ciklus hat először). *(Zárójelben mindenhol megadjuk a balról jobbra való olvasat eredményét is.)*

1. **$\pi_1 = (135)(24)(531)(14)$:**
   *(Okos észrevétel: $(531) = (135)^{-1}$, és mivel $(24)$ diszjunkt $(135)$-től, felcserélhető vele! Így $(135)(24)(531)(14) = (24)\underbrace{(135)(135)^{-1}}_{\mathrm{id}}(14) = (24)(14) = (124)$!)*
   Ellenőrizzük elemenként is jobbról balra követve:
   - $1 \xrightarrow{(14)} 4 \xrightarrow{(531)} 4 \xrightarrow{(24)} 2 \xrightarrow{(135)} 2$, tehát $1 \mapsto 2$.
   - $2 \xrightarrow{(14)} 2 \xrightarrow{(531)} 2 \xrightarrow{(24)} 4 \xrightarrow{(135)} 4$, tehát $2 \mapsto 4$.
   - $4 \xrightarrow{(14)} 1 \xrightarrow{(531)} 5 \xrightarrow{(24)} 5 \xrightarrow{(135)} 1$, tehát $4 \mapsto 1$.
   - $3 \xrightarrow{(14)} 3 \xrightarrow{(531)} 1 \xrightarrow{(24)} 1 \xrightarrow{(135)} 3$, tehát $3 \mapsto 3$ (fix).
   - $5 \xrightarrow{(14)} 5 \xrightarrow{(531)} 3 \xrightarrow{(24)} 3 \xrightarrow{(135)} 5$, tehát $5 \mapsto 5$ (fix).
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,2\,4)}$ *(balról jobbra komponálva: $(1\,4\,2)$)*.
   - **Előjel:** $3$-ciklus, így $\operatorname{sgn}(\pi_1) = (-1)^{3-1} = \mathbf{+1}$ (**páros**). *(A tényezők előjeléből is: $(+1)\cdot(-1)\cdot(+1)\cdot(-1) = +1$.)*

2. **$\pi_2 = (1357246)(357)(1357246)^{-1}$:**
   Ez a $(357)$ ciklus **konjugáltja** a $\tau = (1357246)$ permutációval. A 12. feladatban bizonyított tétel szerint $\tau (a_1 a_2 a_3) \tau^{-1} = (\tau(a_1)\ \tau(a_2)\ \tau(a_3))$.
   Olvassuk le $\tau = (1357246)$-ból a $3, 5, 7$ elemek képét:
   $$\tau(3) = 5, \qquad \tau(5) = 7, \qquad \tau(7) = 2.$$
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(5\,7\,2)} = \mathbf{(2\,5\,7)}$ *(balról jobbra komponálva $\tau^{-1}$ szerint: $(1\,3\,5)$)*.
   - **Előjel:** $3$-ciklus, így $\operatorname{sgn}(\pi_2) = (-1)^{3-1} = \mathbf{+1}$ (**páros**).

3. **$\pi_3 = [(12)(13)(14)]^{2026}$:**
   Először határozzuk meg a zárójelen belüli $\sigma = (12)(13)(14)$ permutáció diszjunkt ciklusfelbontását (jobbról balra):
   - $1 \xrightarrow{(14)} 4 \xrightarrow{(13)} 4 \xrightarrow{(12)} 4$, tehát $1 \mapsto 4$.
   - $4 \xrightarrow{(14)} 1 \xrightarrow{(13)} 3 \xrightarrow{(12)} 3$, tehát $4 \mapsto 3$.
   - $3 \xrightarrow{(14)} 3 \xrightarrow{(13)} 1 \xrightarrow{(12)} 2$, tehát $3 \mapsto 2$.
   - $2 \xrightarrow{(14)} 2 \xrightarrow{(13)} 2 \xrightarrow{(12)} 1$, tehát $2 \mapsto 1$.
   Így $\sigma = (1\,4\,3\,2)$, ami egy $4$ hosszúságú ciklus!
   Egy $4$-ciklus rendje $4$, vagyis $\sigma^4 = \mathrm{id}$. Osszuk el a $2026$ kitevőt $4$-gyel maradékosan:
   $$2026 = 4 \cdot 506 + 2 \implies \sigma^{2026} = (\sigma^4)^{506} \cdot \sigma^2 = \sigma^2 = (1\,4\,3\,2)^2.$$
   Egy ciklus négyzete minden elemet a ciklusban kettővel arrébb álló elembe visz ($1 \mapsto 3 \mapsto 1$ és $4 \mapsto 2 \mapsto 4$):
   - **Diszjunkt ciklusfelbontás:** $\mathbf{(1\,3)(2\,4)}$ *(balról jobbra komponálva $\sigma = (1\,2\,3\,4)$, amelynek négyzete szintén $(1\,3)(2\,4)$)*.
   - **Előjel:** két diszjunkt transzpozíció szorzata, így $\operatorname{sgn}(\pi_3) = (-1) \cdot (-1) = \mathbf{+1}$ (**páros**). *(Másrészt bármely permutáció páros kitevőjű hatványának előjele $(\operatorname{sgn}\sigma)^{2026} = (\pm 1)^{2026} = +1$.)*

::: elmelet
**Elméleti háttér és bizonyítás — a diszjunkt ciklusfelbontás létezése, egyértelműsége és a permutáció rendje.**

**1. Tétel (Diszjunkt ciklusfelbontás):** *Minden $\sigma \in S_n$ permutáció felírható páronként diszjunkt (közös elemet nem tartalmazó) ciklusok szorzataként, és ez a felbontás a tényezők sorrendjétől (és a cikluson belüli ciklikus eltolástól) eltekintve egyértelmű.*
*Bizonyítás:* Definiáljunk relációt az $X = \{1, 2, \dots, n\}$ halmazon: $x \sim y \iff$ létezik olyan $k \in \mathbb{Z}$, hogy $y = \sigma^k(x)$.
- Ez ekvivalenciareláció: reflexív ($k = 0$: $\sigma^0(x) = x$), szimmetrikus ($\sigma^k(x) = y \implies x = \sigma^{-k}(y)$) és tranzitív ($\sigma^k(x) = y,\ \sigma^m(y) = z \implies \sigma^{k+m}(x) = z$).
- Az ekvivalenciaosztályokat a $\sigma$ **pályáinak** (orbitjainak) nevezzük, amelyek partíciót alkotnak $X$-en.
- Ha egy $x$ elem pályája $m$ elemű, akkor $x, \sigma(x), \sigma^2(x), \dots, \sigma^{m-1}(x)$ páronként különbözők, és $\sigma^m(x) = x$. Tehát $\sigma$ ezen a pályán pontosan az $(x\ \sigma(x)\ \dots\ \sigma^{m-1}(x))$ $m$-ciklus szerint hat.
- Mivel a különböző pályák diszjunktak, a hozzájuk tartozó ciklusok is diszjunktak, felcserélhetők (kommutálnak), és szorzatuk minden elemen ugyanúgy hat, mint $\sigma$. Az egyértelműség abból következik, hogy bármely diszjunkt ciklusfelbontásban az egyes ciklusok tartói szükségszerűen a $\sigma$ pályái. $\blacksquare$

**2. Tétel (Permutáció rendje és hatványozása):** *Ha $\sigma = c_1 c_2 \cdots c_r$ diszjunkt ciklusok szorzata, amelyek hossza $k_1, k_2, \dots, k_r$, akkor:*
1. $\sigma^m = c_1^m c_2^m \cdots c_r^m$ minden $m \in \mathbb{Z}$-re (mert a diszjunkt ciklusok kommutálnak);
2. $\sigma$ rendje (a legkisebb $m \ge 1$, amelyre $\sigma^m = \mathrm{id}$) a ciklushosszak legkisebb közös többszöröse: $o(\sigma) = \operatorname{lkkt}(k_1, k_2, \dots, k_r)$.
:::

---

## 11. feladat

Igazoljuk, hogy $(x_1 \dots x_k) = (x_1 x_2)(x_2 x_3) \dots (x_{k-2} x_{k-1})(x_{k-1} x_k)$.

**Megoldás.**

A kompozíciót a szokásos függvénykompozíciós konvenció szerint **jobbról balra** értelmezzük (először a jobb szélső $(x_{k-1} x_k)$ transzpozíció hat).
Jelölje $\tau_j = (x_j x_{j+1})$ a $j$-edik transzpozíciót ($j = 1, 2, \dots, k-1$). Azt kell belátnunk, hogy a
$$\Pi = \tau_1 \circ \tau_2 \circ \dots \circ \tau_{k-1} = (x_1 x_2)(x_2 x_3)\dots(x_{k-1} x_k)$$
szorzat minden elemen pontosan úgy hat, mint a $\sigma = (x_1 x_2 \dots x_k)$ ciklus.

**1. bizonyítás (az elemek útjának közvetlen nyomon követésével):**
Vizsgáljuk meg, hová képezi a jobb oldali $\Pi$ szorzat a halmaz elemeit:
- **1. eset: $y \notin \{x_1, x_2, \dots, x_k\}$.**
  Mivel $y$ egyik $\tau_j = (x_j x_{j+1})$ transzpozícióban sem szerepel, mindegyik $\tau_j$ fixen hagyja $y$-t, így $\Pi(y) = y = \sigma(y)$.
- **2. eset: $y = x_i$, ahol $1 \le i \le k - 1$.**
  Haladjunk végig a $\tau_{k-1}, \tau_{k-2}, \dots, \tau_1$ transzpozíciókon jobbról balra:
  1. Az elsőként ható $\tau_{k-1}, \tau_{k-2}, \dots, \tau_{i+1}$ transzpozíciók csak az $\{x_{i+1}, x_{i+2}, \dots, x_k\}$ halmaz elemeit cserélgetik, így $x_i$-t érintetlenül (fixen) hagyják.
  2. A soron következő $\tau_i = (x_i x_{i+1})$ transzpozíció az $x_i$ elemet **$x_{i+1}$-be viszi**.
  3. A még hátralévő $\tau_{i-1}, \tau_{i-2}, \dots, \tau_1$ transzpozíciók csak az $\{x_1, x_2, \dots, x_i\}$ halmaz elemeit mozgatják, amelyek között $x_{i+1}$ már nem szerepel! Így ezek $x_{i+1}$-et már fixen hagyják.
  Végeredményben tehát $\Pi(x_i) = x_{i+1} = \sigma(x_i)$ minden $1 \le i \le k - 1$-re.
- **3. eset: $y = x_k$.**
  Az elsőként ható $\tau_{k-1} = (x_{k-1} x_k)$ az $x_k$-t $x_{k-1}$-be viszi. Ezután $\tau_{k-2} = (x_{k-2} x_{k-1})$ ezt továbbviszi $x_{k-2}$-be, majd $\tau_{k-3}$ továbbviszi $x_{k-3}$-ba, és így tovább, egészen $\tau_1 = (x_1 x_2)$-ig, amely az $x_2$-t $x_1$-be viszi:
  $$x_k \xrightarrow{\tau_{k-1}} x_{k-1} \xrightarrow{\tau_{k-2}} x_{k-2} \xrightarrow{\tau_{k-3}} \dots \xrightarrow{\tau_2} x_2 \xrightarrow{\tau_1} x_1.$$
  Tehát $\Pi(x_k) = x_1 = \sigma(x_k)$.

Mivel $\Pi$ és $\sigma$ a halmaz minden elemén ugyanazt az értéket veszi fel, a két permutáció megegyezik. $\blacksquare$

**2. bizonyítás ($k$ szerinti teljes indukcióval):**
- *Alapeset ($k = 2$):* $(x_1 x_2) = (x_1 x_2)$, triviálisan igaz.
- *Indukciós lépés ($k - 1 \to k$):* Tegyük fel, hogy $(x_1 \dots x_{k-1}) = (x_1 x_2)\dots(x_{k-2} x_{k-1})$. Ekkor a jobb oldal:
  $$\big((x_1 x_2)\dots(x_{k-2} x_{k-1})\big)(x_{k-1} x_k) = (x_1 \dots x_{k-1})(x_{k-1} x_k).$$
  Ennek a két ciklusnak a szorzatában:
  - ha $1 \le i \le k - 2$, akkor $x_i \xrightarrow{(x_{k-1} x_k)} x_i \xrightarrow{(x_1 \dots x_{k-1})} x_{i+1}$;
  - $x_{k-1} \xrightarrow{(x_{k-1} x_k)} x_k \xrightarrow{(x_1 \dots x_{k-1})} x_k$ (mert $x_k$ nincs benne az első $(k-1)$-ciklusban);
  - $x_k \xrightarrow{(x_{k-1} x_k)} x_{k-1} \xrightarrow{(x_1 \dots x_{k-1})} x_1$.
  Tehát $(x_1 \dots x_{k-1})(x_{k-1} x_k) = (x_1 \dots x_{k-1} x_k)$, amivel az indukciós lépést igazoltuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a paritástétel (transzpozíciókra bontás és az előjel jóldefiniáltsága).**

**Tétel (Paritástétel):**
1. *Minden $\sigma \in S_n$ permutáció felírható transzpozíciók szorzataként.*
2. *Bár a transzpozíciókra való felbontás nem egyértelmű, egy adott $\sigma$ permutáció bármely két transzpozíciós felbontásában a transzpozíciók számának **paritása mindig ugyanaz** (páros permutációra páros, páratlanra páratlan), és megegyezik az $I(\sigma)$ inverziószám paritásával:*
   $$\sigma = \tau_1 \tau_2 \cdots \tau_m \implies \operatorname{sgn}(\sigma) = (-1)^{I(\sigma)} = (-1)^m.$$

**Bizonyítás:**
1. *Létezés:* A 10. feladat elméleti háttere szerint minden $\sigma$ permutáció felbomlik diszjunkt ciklusok szorzatára: $\sigma = c_1 c_2 \cdots c_r$. A most bizonyított 11. feladat szerint pedig minden $k_i$ hosszú $c_i$ ciklus felbomlik $k_i - 1$ darab transzpozíció szorzatára. Így $\sigma$ felbomlik $\sum_{i=1}^r (k_i - 1)$ darab transzpozíció szorzatára. (Egy másik nevezetes felbontás egyetlen ciklusra: $(x_1 x_2 \dots x_k) = (x_1 x_k)(x_1 x_{k-1})\dots(x_1 x_2)$.)
2. *A paritás invarianciája:* Tegyük fel, hogy $\sigma = \tau_1 \tau_2 \cdots \tau_m$, ahol minden $\tau_j$ egy-egy transzpozíció. Induljunk ki az $\mathrm{id}$ identikus permutációból, amelynek inverziószáma $I(\mathrm{id}) = 0$ (páros), tehát $\operatorname{sgn}(\mathrm{id}) = (-1)^0 = +1$.
   A 9. feladat elméleti hátterében bizonyítottuk, hogy bármely $\pi$ permutációt egy $\tau$ transzpozícióval megszorozva az inverziók száma páratlan számmal változik, azaz $\operatorname{sgn}(\tau \pi) = -\operatorname{sgn}(\pi)$.
   Ezt $m$-szer egymás után alkalmazva:
   $$\operatorname{sgn}(\sigma) = \operatorname{sgn}(\tau_1 \tau_2 \cdots \tau_m \cdot \mathrm{id}) = (-1)^m \operatorname{sgn}(\mathrm{id}) = (-1)^m.$$
   Mivel a bal oldalon álló $\operatorname{sgn}(\sigma) = (-1)^{I(\sigma)}$ érték kizárólag magától a $\sigma$ permutációtól függ (a felbontástól nem!), az $m$ szám paritása minden lehetséges transzpozíciós felbontásban ugyanaz kell legyen: $m \equiv I(\sigma) \pmod 2$. $\blacksquare$

**Fontos következmény (az előjel multiplikativitása):** Ha $\alpha$ felbomlik $m_1$, $\beta$ pedig $m_2$ transzpozícióra, akkor $\alpha \circ \beta$ felbomlik $m_1 + m_2$ transzpozícióra, így:
$$\operatorname{sgn}(\alpha \circ \beta) = (-1)^{m_1 + m_2} = (-1)^{m_1}(-1)^{m_2} = \operatorname{sgn}(\alpha)\operatorname{sgn}(\beta),$$
vagyis a $\operatorname{sgn} \colon S_n \to \{+1, -1\}$ leképezés csoporthomomorfizmus!
:::

---

## 12. feladat

Mutassuk meg, hogy $f \circ (x_1 \dots x_k) \circ f^{-1} = (f(x_1) \dots f(x_k))$ (itt $f \in S_n$ és $(x_1 \dots x_k)$ egy tetszőleges ciklus $S_n$-ben).

**Megoldás.**

Jelölje $\sigma = (x_1 x_2 \dots x_k)$ a vizsgált $k$-ciklust, ahol az indexeket ciklikusan (modulo $k$) értelmezzük, azaz $x_{k+1} = x_1$.
Először vegyük észre, hogy mivel $f \in S_n$ bijekció (injektív), a páronként különböző $x_1, x_2, \dots, x_k$ elemek $f$ szerinti képei, $f(x_1), f(x_2), \dots, f(x_k)$ szintén páronként különböző elemek $\{1, \dots, n\}$-ben, tehát a jobb oldalon álló $\tilde{\sigma} = (f(x_1)\ f(x_2)\ \dots\ f(x_k))$ kifejezés valóban egy jóldefiniált $k$ hosszúságú ciklus.

Ahhoz, hogy belássuk a $f \circ \sigma \circ f^{-1} = \tilde{\sigma}$ egyenlőséget, megmutatjuk, hogy a két permutáció bármely $y \in \{1, 2, \dots, n\}$ elemen ugyanazt az értéket veszi fel. Két esetet különböztetünk meg:

1. **1. eset: $y \in \{f(x_1), f(x_2), \dots, f(x_k)\}$.**
   Ekkor létezik (pontosan egy) olyan $i \in \{1, 2, \dots, k\}$ index, amelyre $y = f(x_i)$.
   - *A bal oldal hatása $y$-ra:*
     Először $f^{-1}$ hat: $f^{-1}(y) = f^{-1}(f(x_i)) = x_i$.
     Másodszor $\sigma = (x_1 \dots x_k)$ hat: $\sigma(x_i) = x_{i+1}$.
     Harmadszor $f$ hat: $f(x_{i+1})$.
     Összefoglalva:
     $$(f \circ \sigma \circ f^{-1})(y) = f\big(\sigma(f^{-1}(f(x_i)))\big) = f(\sigma(x_i)) = f(x_{i+1}).$$
   - *A jobb oldal hatása $y$-ra:*
     A $\tilde{\sigma} = (f(x_1)\ \dots\ f(x_i)\ f(x_{i+1})\ \dots\ f(x_k))$ ciklus definíció szerint az $y = f(x_i)$ elemet a ciklusban utána következő $f(x_{i+1})$ elembe viszi:
     $$\tilde{\sigma}(y) = \tilde{\sigma}(f(x_i)) = f(x_{i+1}).$$
   A két oldal tehát megegyezik.

2. **2. eset: $y \notin \{f(x_1), f(x_2), \dots, f(x_k)\}$.**
   - *A bal oldal hatása $y$-ra:*
     Mivel $y$ nem eleme az $\{x_1, \dots, x_k\}$ halmaz $f$ szerinti képének, az ősképe sem lehet benne $\{x_1, \dots, x_k\}$-ban: $f^{-1}(y) \notin \{x_1, x_2, \dots, x_k\}$ (hiszen ha $f^{-1}(y) = x_i$ lenne, akkor $y = f(x_i)$ lenne).
     Mivel a $\sigma = (x_1 \dots x_k)$ ciklus minden $\{x_1, \dots, x_k\}$-n kívüli elemet fixen hagy, azért $\sigma(f^{-1}(y)) = f^{-1}(y)$.
     Így:
     $$(f \circ \sigma \circ f^{-1})(y) = f\big(\sigma(f^{-1}(y))\big) = f(f^{-1}(y)) = y.$$
   - *A jobb oldal hatása $y$-ra:*
     Mivel $y \notin \{f(x_1), \dots, f(x_k)\}$, az $y$ elem nem szerepel a $\tilde{\sigma} = (f(x_1) \dots f(x_k))$ ciklusban, tehát $\tilde{\sigma}$ is fixen hagyja:
     $$\tilde{\sigma}(y) = y.$$
   A két oldal ebben az esetben is megegyezik.

Mivel minden $y \in \{1, \dots, n\}$-re $(f \circ \sigma \circ f^{-1})(y) = \tilde{\sigma}(y)$, az azonosságot bebizonyítottuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — konjugálás és konjugáltosztályok a szimmetrikus csoportban (Cauchy tétele).**

Egy $G$ csoportban a $g \in G$ elem $f \in G$ elemmel vett **konjugáltján** az $f g f^{-1}$ elemet értjük.

**Tétel (Konjugálás és ciklustípus $S_n$-ben):** *Két permutáció, $\pi, \rho \in S_n$ pontosan akkor konjugált egymással $S_n$-ben (azaz létezik olyan $f \in S_n$, amelyre $\rho = f \pi f^{-1}$), ha a diszjunkt ciklusfelbontásukban ugyanannyi és ugyanolyan hosszúságú ciklusok szerepelnek (azaz **azonos a ciklustípusuk**).*

**Bizonyítás:**
1. *$\implies$ irány (a konjugálás megőrzi a ciklustípust):*
   Legyen $\pi = c_1 c_2 \cdots c_r$ a $\pi$ diszjunkt ciklusfelbontása (az 1 hosszúságú fixpont-ciklusokat is ideértve). Ekkor a szomszédos tényezők közé $f^{-1} f = \mathrm{id}$-t beszúrva:
   $$f \pi f^{-1} = f (c_1 c_2 \cdots c_r) f^{-1} = (f c_1 f^{-1})(f c_2 f^{-1}) \cdots (f c_r f^{-1}).$$
   A 12. feladat szerint ha $c_i = (x_{i,1} \dots x_{i,k_i})$, akkor $f c_i f^{-1} = (f(x_{i,1}) \dots f(x_{i,k_i}))$, ami egy ugyanolyan $k_i$ hosszúságú ciklus. Mivel $f$ bijekció, diszjunkt ciklusok képei is diszjunktak maradnak! Tehát $\rho = f \pi f^{-1}$ diszjunkt ciklusfelbontása pontosan ugyanolyan hosszúságú ciklusokból áll, mint $\pi$-é.
2. *$\impliedby$ irány (azonos ciklustípusú permutációk konjugáltak):*
   Tegyük fel, hogy $\pi$-nek és $\rho$-nak azonos a ciklustípusa. Írjuk fel mindkettő diszjunkt ciklusfelbontását (a fixpontokat is $1$-ciklusként kiírva) úgy, hogy a ciklusok hossz szerint növekvő sorrendben egymás alatt álljanak:
   $$\pi = (a_1 \dots a_{k_1})(a_{k_1+1} \dots a_{k_1+k_2}) \cdots (\dots a_n),$$
   $$\rho = (b_1 \dots b_{k_1})(b_{k_1+1} \dots b_{k_1+k_2}) \cdots (\dots b_n).$$
   Definiáljuk az $f \in S_n$ permutációt úgy, hogy minden pozíción a felső sor elemét az alatta álló elembe vigye: $f(a_j) = b_j$ ($j = 1, \dots, n$). Mivel mindkét sorban $\{1, \dots, n\}$ összes eleme pontosan egyszer szerepel, $f$ bijekció, és a 12. feladat szerint $f \pi f^{-1} = \rho$. $\blacksquare$
:::

---

## 13. feladat

Adott a $\pi = \begin{pmatrix} 1 & 2 & 3 & 4 \\ 2 & 4 & 1 & 3 \end{pmatrix}$ permutáció. Írjuk fel a hozzá tartozó $P_\pi$ permutációs mátrixot (amelynek az $i$-edik sorában a $\pi(i)$-edik oszlopban áll 1-es, máshol 0), majd számítsuk ki a determinánsát. Hogyan kapcsolódik a kapott determináns a permutáció inverziószámához?

**Megoldás.**

### 1. A $P_\pi$ permutációs mátrix felírása

A definíció szerint a $P_\pi$ mátrix $(i, j)$-edik eleme $1$, ha $j = \pi(i)$, és $0$, ha $j \neq \pi(i)$:
- Az 1. sorban a $\pi(1) = 2$. oszlopban áll $1$-es: $(0, 1, 0, 0)$.
- A 2. sorban a $\pi(2) = 4$. oszlopban áll $1$-es: $(0, 0, 0, 1)$.
- A 3. sorban a $\pi(3) = 1$. oszlopban áll $1$-es: $(1, 0, 0, 0)$.
- A 4. sorban a $\pi(4) = 3$. oszlopban áll $1$-es: $(0, 0, 1, 0)$.

Így a permutációs mátrix (amely éppen az 1. feladat (e) részében szereplő mátrix):
$$P_\pi = \begin{pmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 \end{pmatrix}.$$

### 2. A determináns kiszámítása és az inverziószám

- **A $\pi = (2, 4, 1, 3)$ permutáció inverziói:**
  - A $2$ után kisebb: $1$ ($1$ db: $(2,1)$)
  - A $4$ után kisebbek: $1, 3$ ($2$ db: $(4,1)$ és $(4,3)$)
  - Az $1$ és $3$ után nincs kisebb ($0$ db).
  Az inverziók száma tehát **$I(\pi) = 1 + 2 = 3$** (páratlan), így $\operatorname{sgn}(\pi) = (-1)^3 = -1$.
  *(Ciklusfelbontással is: $1 \mapsto 2 \mapsto 4 \mapsto 3 \mapsto 1$, vagyis $\pi = (1\,2\,4\,3)$ egyetlen $4$-ciklus, előjele $(-1)^{4-1} = -1$.)*

- **A $P_\pi$ mátrix determinánsa a Leibniz-definíció alapján:**
  $$\det P_\pi = \sum_{\sigma \in S_4} \operatorname{sgn}(\sigma)\, (P_\pi)_{1\sigma(1)} (P_\pi)_{2\sigma(2)} (P_\pi)_{3\sigma(3)} (P_\pi)_{4\sigma(4)}.$$
  Mivel a $P_\pi$ mátrix $i$-edik sorában kizárólag a $\pi(i)$-edik oszlopban áll $1$-es (minden más helyen $0$), a $(P_\pi)_{1\sigma(1)} \cdots (P_\pi)_{4\sigma(4)}$ szorzat pontosan akkor nem nulla, ha minden $i \in \{1, 2, 3, 4\}$-re $\sigma(i) = \pi(i)$, vagyis ha **$\sigma = \pi$**!
  Ezért a $4! = 24$ tagú összegben $23$ tag értéke $0$, és az egyetlen megmaradó ($\sigma = \pi$) tag értéke:
  $$\det P_\pi = \operatorname{sgn}(\pi) \cdot 1 \cdot 1 \cdot 1 \cdot 1 = \operatorname{sgn}(\pi) = (-1)^{I(\pi)} = (-1)^3 = \mathbf{-1}.$$

### 3. Az általános kapcsolat

Tetszőleges $\pi \in S_n$ permutációhoz tartozó $P_\pi$ permutációs mátrix determinánsa megegyezik a permutáció előjelével, azaz $(-1)$-nek az inverziószámodik hatványával:
$$\mathbf{\det P_\pi = \operatorname{sgn}(\pi) = (-1)^{I(\pi)}} = \begin{cases} +1, & \text{ha } I(\pi) \text{ páros ($\pi$ páros permutáció)}, \\ -1, & \text{ha } I(\pi) \text{ páratlan ($\pi$ páratlan permutáció)}. \end{cases}$$

::: elmelet
**Elméleti háttér és bizonyítás — permutációs mátrixok algebrája (szorzás, inverz, ortogonalitás).**

Legyen $(P_\pi)_{ij} = \delta_{j, \pi(i)}$ (ahol $\delta_{uv}$ a Kronecker-delta: $1$, ha $u = v$, és $0$, ha $u \neq v$).

**Tétel:** *Tetszőleges $\pi, \sigma \in S_n$ permutációkra:*
1. **Szorzás:** $P_\pi P_\sigma = P_{\sigma \circ \pi}$;
2. **Egységmátrix:** $P_{\mathrm{id}} = I_n$;
3. **Inverz és ortogonalitás:** $P_\pi$ ortogonális mátrix, és $P_\pi^{-1} = P_{\pi^{-1}} = P_\pi^T$;
4. **Determináns:** $\det P_\pi = \operatorname{sgn}(\pi) = (-1)^{I(\pi)}$.

**Bizonyítás:**
1. *Szorzás:* A mátrixszorzás definíciója szerint a $P_\pi P_\sigma$ szorzatmátrix $(i, j)$-edik eleme:
   $$(P_\pi P_\sigma)_{ij} = \sum_{k=1}^n (P_\pi)_{ik} (P_\sigma)_{kj} = \sum_{k=1}^n \delta_{k, \pi(i)} \delta_{j, \sigma(k)}.$$
   A szummában az első tényező csak a $k = \pi(i)$ indexre nem nulla (ott $1$), így az összeg egyetlen tagra redukálódik:
   $$(P_\pi P_\sigma)_{ij} = \delta_{j, \sigma(\pi(i))} = \delta_{j, (\sigma \circ \pi)(i)} = (P_{\sigma \circ \pi})_{ij}.$$
2. *Inverz és transzponált:* Az 1. pontból $P_\pi P_{\pi^{-1}} = P_{\pi^{-1} \circ \pi} = P_{\mathrm{id}} = I_n$, tehát $P_\pi^{-1} = P_{\pi^{-1}}$. Másrészt a transzponált $(i, j)$-edik eleme:
   $$(P_\pi^T)_{ij} = (P_\pi)_{ji} = \delta_{i, \pi(j)} = \delta_{\pi^{-1}(i), j} = (P_{\pi^{-1}})_{ij},$$
   hiszen $i = \pi(j) \iff j = \pi^{-1}(i)$. Tehát $P_\pi^T = P_{\pi^{-1}} = P_\pi^{-1}$, vagyis $P_\pi P_\pi^T = I_n$ ($P_\pi$ ortogonális!).
3. *Determináns sorcserékkel:* A $P_\pi$ mátrixot az $I_n$ egységmátrixból úgy kapjuk, hogy a sorait a $\pi$ permutáció szerint rendezzük át. Ha $\pi = \tau_1 \cdots \tau_m$ transzpozíciók szorzata, akkor $P_\pi$ pontosan $m$ darab sorcserével áll elő $I_n$-ből, így $\det P_\pi = (-1)^m \det I_n = (-1)^m = \operatorname{sgn}(\pi) = (-1)^{I(\pi)}$. $\blacksquare$
:::
