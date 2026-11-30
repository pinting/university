# Algebra és számelmélet – 9. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Lineáris kombináció és generált altér:** Egy $V$ vektortér $v_1, \dots, v_k \in V$ vektorainak **lineáris kombinációja** bármely $c_1 v_1 + \dots + c_k v_k$ alakú vektor ($c_1, \dots, c_k \in \mathbb{R}$). Az összes ilyen lineáris kombináció halmaza a $v_1, \dots, v_k$ által **generált (kifeszített) altér**, jelölése $\operatorname{span}(v_1, \dots, v_k)$ vagy $\langle v_1, \dots, v_k \rangle$.
- **Lineáris függetlenség és összefüggőség:** A $\{v_1, \dots, v_k\}$ vektorrendszer **lineárisan független**, ha a
  $$c_1 v_1 + c_2 v_2 + \dots + c_k v_k = 0$$
  homogén vektoregyenletnek **csak a triviális** $c_1 = c_2 = \dots = c_k = 0$ megoldása létezik (azaz a nullvektor csakis csupa nulla együtthatóval állítható elő). Ha létezik olyan előállítása a nullvektornak, amelyben legalább egy $c_i \neq 0$ (nemtriviális nullakombináció), akkor a rendszer **lineárisan összefüggő**.
- **Maximális független részrendszer, bázis és rang:** Egy $S$ vektorrendszer egy $S' \subseteq S$ részrendszere **maximális lineárisan független részrendszer** $S$-ben, ha $S'$ lineárisan független, de bármely $v \in S \setminus S'$ elemmel bővítve az $S' \cup \{v\}$ rendszer már lineárisan összefüggő (ekvivalensen: $S'$ bázisa a $\operatorname{span}(S)$ altérnek). Minden ilyen $S'$ részrendszer elemszáma ugyanaz; ezt a közös számot az $S$ rendszer **rangjának** ($\operatorname{rang}(S) = \dim\operatorname{span}(S)$) nevezzük.
- **Mátrix sorrangja és oszloprangja (Rangtétel):** Egy $A \in \mathbb{R}^{m \times n}$ mátrix **sorrangja** ($\operatorname{rang}_{\text{sor}}(A)$) a sorvektorai által alkotott rendszer rangja, **oszloprangja** ($\operatorname{rang}_{\text{oszlop}}(A)$) pedig az oszlopvektorai által alkotott rendszer rangja. A **Frobenius-féle rangtétel** szerint bármely mátrix sorrangja és oszloprangja megegyezik:
  $$\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}_{\text{oszlop}}(A) = \operatorname{rang}(A).$$

---

## 1. feladat

Lineárisan függetlenek-e az alábbi mátrixok oszlop-, illetve sorvektorai? Határozzuk meg a mátrixok sor-, illetve oszloprangját, és mindegyik esetben adjunk meg egy maximális lineárisan független oszloprendszert.
$$\begin{pmatrix} 0 & 2 & 0 \\ 3 & 0 & 0 \\ 0 & 0 & 4 \end{pmatrix} \quad \begin{pmatrix} 1 & 1 & 1 \\ 2 & 2 & 2 \\ -1 & -1 & -1 \end{pmatrix} \quad \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 1 & 1 & 1 \end{pmatrix} \quad \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 0 & 0 & 1 \end{pmatrix}$$

**Megoldás.**

Jelöljük az egyes mátrixok oszlopvektorait $o_1, o_2, o_3 \in \mathbb{R}^3$-mal, sorvektorait pedig $s_1, s_2, s_3 \in \mathbb{R}^{1 \times 3}$-mal. Mivel mind a négy mátrix $3 \times 3$-as, a sorvektorok (illetve az oszlopvektorok) pontosan akkor lineárisan függetlenek, ha a sorrang (illetve az oszloprang) eléri a vektorok számát, azaz a $3$-at.

---

### (a) $A_1 = \begin{pmatrix} 0 & 2 & 0 \\ 3 & 0 & 0 \\ 0 & 0 & 4 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_1) = \operatorname{rang}_{\text{oszlop}}(A_1) = \operatorname{rang}(A_1) = \mathbf{3}$.
- **Függetlenség:** Mind a sorvektorok, mind az oszlopvektorok **lineárisan függetlenek**.
- **Maximális lineárisan független oszloprendszer:** Mindhárom oszlopvektor együttesen:
  $$\{o_1, o_2, o_3\} = \left\{ \begin{pmatrix} 0 \\ 3 \\ 0 \end{pmatrix}, \begin{pmatrix} 2 \\ 0 \\ 0 \end{pmatrix}, \begin{pmatrix} 0 \\ 0 \\ 4 \end{pmatrix} \right\}.$$

*Részletes indoklás:*
1. **Közvetlenül a definícióból:** Ha $c_1 o_1 + c_2 o_2 + c_3 o_3 = (0, 0, 0)^T$, akkor összeadva:
   $$\begin{pmatrix} 2c_2 \\ 3c_1 \\ 4c_3 \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \\ 0 \end{pmatrix} \implies c_2 = 0,\ c_1 = 0,\ c_3 = 0.$$
   (Az oszlopvektorok a standard $e_2, e_1, e_3$ egységvektorok nem nulla skalárszorosai!)
2. **Gauss-eliminációval / determinánssal:** Egyetlen sorcserével ($S_1 \leftrightarrow S_2$) a mátrix a $\operatorname{diag}(3, 2, 4)$ diagonális mátrixba megy át, amely lépcsős alakú és $3$ nem nulla sora (vezéreleme) van, determinánsa pedig $\det(A_1) = -3 \cdot 2 \cdot 4 = -24 \neq 0$. Így a sor- és oszloprang is $3$, és mivel az egész $\{o_1, o_2, o_3\}$ rendszer független, önmaga az egyetlen maximális független részrendszere.

---

### (b) $A_2 = \begin{pmatrix} 1 & 1 & 1 \\ 2 & 2 & 2 \\ -1 & -1 & -1 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_2) = \operatorname{rang}_{\text{oszlop}}(A_2) = \operatorname{rang}(A_2) = \mathbf{1}$.
- **Függetlenség:** Sem a sorvektorok, sem az oszlopvektorok **nem függetlenek** (mindkét rendszer **lineárisan összefüggő**).
- **Maximális lineárisan független oszloprendszer:** Bármelyik egyetlen oszlopvektor önmagában, például:
  $$\{o_1\} = \left\{ \begin{pmatrix} 1 \\ 2 \\ -1 \end{pmatrix} \right\} \qquad (\text{vagy } \{o_2\} \text{ vagy } \{o_3\}).$$

*Részletes indoklás:*
- *Oszlopok vizsgálata:* Mindhárom oszlopvektor szó szerint ugyanaz a nem nulla vektor: $o_1 = o_2 = o_3 = (1, 2, -1)^T \neq \mathbf{0}$. Mivel $1 \cdot o_1 - 1 \cdot o_2 + 0 \cdot o_3 = \mathbf{0}$ nemtriviális nullakombináció, az oszlopok lineárisan összefüggők. Az általuk generált altér $\operatorname{span}(o_1, o_2, o_3) = \operatorname{span}(o_1)$ egyetlen origón átmenő egyenes ($1$-dimenziós altér), így az oszloprang $1$. Egyetlen nem nulla vektor önmagában mindig független, és mivel $o_2 = o_1$, $o_3 = o_1$ kifejezhető belőle, az $\{o_1\}$ egyelemű halmaz maximális független oszloprendszer.
- *Sorok vizsgálata:* $s_1 = (1, 1, 1)$, $s_2 = (2, 2, 2) = 2s_1$ és $s_3 = (-1, -1, -1) = -s_1$. Mindhárom sor az első sor skalárszorosa (pl. $2s_1 - s_2 = 0$), így a sorvektorok is lineárisan összefüggők, és a sorrang is $1$ (Gauss-eliminációval $S_2 \leftarrow S_2 - 2S_1$ és $S_3 \leftarrow S_3 + S_1$ után csak az 1. sor marad nem nulla).

---

### (c) $A_3 = \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 1 & 1 & 1 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_3) = \operatorname{rang}_{\text{oszlop}}(A_3) = \operatorname{rang}(A_3) = \mathbf{2}$.
- **Függetlenség:** Sem a sorvektorok, sem az oszlopvektorok **nem függetlenek** (mindkét rendszer **lineárisan összefüggő**).
- **Maximális lineárisan független oszloprendszer:** Bármely két oszlopvektor (például a lépcsős alak vezérelemeinek megfelelő első két oszlop):
  $$\{o_1, o_2\} = \left\{ \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix}, \begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix} \right\} \qquad (\text{de } \{o_1, o_3\} \text{ és } \{o_2, o_3\} \text{ is megfelelő}).$$

*Részletes indoklás:*
1. **Hozzuk lépcsős alakra a mátrixot Gauss-eliminációval:**
   $$\begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 1 & 1 & 1 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_1} \begin{pmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \\ 0 & 1 & -1 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_2} \begin{pmatrix} \fbox{1} & 0 & 2 \\ 0 & \fbox{1} & -1 \\ 0 & 0 & 0 \end{pmatrix}.$$
2. **A rang leolvasása:**
   A lépcsős alakban pontosan **2 darab nem nulla sor** (és 2 darab bekeretezett vezérelem/pivot) maradt, a 3. sor pedig kinullázódott. Ezért:
   $$\operatorname{rang}_{\text{sor}}(A_3) = \operatorname{rang}_{\text{oszlop}}(A_3) = 2.$$
3. **Miért összefüggők a sorok és az oszlopok?**
   Mivel 3 sorvektorunk és 3 oszlopvektorunk van, de a rangjuk csak $2 < 3$, mindkét háromelemű rendszer lineárisan összefüggő. Konkrétan:
   - *Sorok közötti összefüggés:* az eliminációból látszik, hogy $s_3 - s_1 - s_2 = 0$, azaz $s_3 = s_1 + s_2$ (a 3. sor az első két sor összege: $(1,0,2) + (0,1,-1) = (1,1,1)$).
   - *Oszlopok közötti összefüggés:* a redukált lépcsős alak 3. oszlopa $(2, -1, 0)^T = 2 \cdot (1, 0, 0)^T - 1 \cdot (0, 1, 0)^T$, és pontosan ugyanez a kapcsolat áll fenn az eredeti oszlopok között is:
     $$o_3 = \begin{pmatrix} 2 \\ -1 \\ 1 \end{pmatrix} = 2 \begin{pmatrix} 1 \\ 0 \\ 1 \end{pmatrix} - 1 \begin{pmatrix} 0 \\ 1 \\ 1 \end{pmatrix} = 2o_1 - o_2 \iff 2o_1 - o_2 - o_3 = \mathbf{0}.$$
4. **Maximális független oszloprendszer:**
   A lépcsős alak vezérelemei az **1. és a 2. oszlopban** állnak, így az eredeti mátrix $\{o_1, o_2\}$ oszloppárja garantáltan lineárisan független (nem egymás skalárszorosai), és mivel $o_3 = 2o_1 - o_2 \in \operatorname{span}(o_1, o_2)$, az $\{o_1, o_2\}$ rendszer maximális független részrendszert alkot.

---

### (d) $A_4 = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 4 \\ 0 & 0 & 1 \end{pmatrix}$

- **Sorrang és oszloprang:** $\operatorname{rang}_{\text{sor}}(A_4) = \operatorname{rang}_{\text{oszlop}}(A_4) = \operatorname{rang}(A_4) = \mathbf{3}$.
- **Függetlenség:** Mind a sorvektorok, mind az oszlopvektorok **lineárisan függetlenek**.
- **Maximális lineárisan független oszloprendszer:** Mindhárom oszlopvektor együttesen:
  $$\{o_1, o_2, o_3\} = \left\{ \begin{pmatrix} 1 \\ 0 \\ 0 \end{pmatrix}, \begin{pmatrix} 2 \\ 1 \\ 0 \end{pmatrix}, \begin{pmatrix} 3 \\ 4 \\ 1 \end{pmatrix} \right\}.$$

*Részletes indoklás:*
A mátrix már eleve **felső háromszög alakú** (lépcsős alakú), és mindhárom sorában van nem nulla vezérelem (a főátlóban álló három $1$-es: $\det(A_4) = 1 \cdot 1 \cdot 1 = 1 \neq 0$). Ezért a sorrang és az oszloprang is $3$, mind a három sorvektor, mind a három oszlopvektor lineárisan független, és a teljes $\{o_1, o_2, o_3\}$ oszloprendszer maximális független.

::: elmelet
**Elméleti háttér és bizonyítás — a Frobenius-féle rangtétel ($\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}_{\text{oszlop}}(A)$) és a vezérelemes oszlopok módszere.**

**Tétel (Rangtétel):** *Bármely $A \in \mathbb{R}^{m \times n}$ mátrix sorrangja és oszloprangja egyenlő. Ráadásul ha az $A$ mátrixot elemi sorműveletekkel egy $R$ lépcsős alakra hozzuk, akkor:*
1. *a sorrang megegyezik $R$ nem nulla sorainak számával ($r$);*
2. *az $R$ lépcsős alakban pontosan ugyanazok a lineáris összefüggések állnak fenn az oszlopok között, mint az eredeti $A$ mátrixban, ezért az $R$ **vezérelemeit (pivotjait) tartalmazó $j_1 < j_2 < \dots < j_r$ oszlopindexekhez** tartozó eredeti $\{o_{j_1}, o_{j_2}, \dots, o_{j_r}\}$ oszlopok maximális lineárisan független részrendszert (az oszloptér egy bázisát) alkotják $A$ oszlopai között!*

**Bizonyítás:**
1. *Az elemi sorműveletek nem változtatják a sorteret és a sorrangot:*
   Egy elemi sorművelet során az új sorok a régi sorok lineáris kombinációi, és megfordítva (mivel minden elemi sorművelet megfordítható), a régi sorok is az új sorok lineáris kombinációi. Így a sorok által kifeszített altér (a sortér) változatlan marad: $\operatorname{span}(A \text{ sorai}) = \operatorname{span}(R \text{ sorai})$.
   A lépcsős $R$ mátrix $r$ darab nem nulla sora lineárisan független (mert az $i$-edik sor vezéreleme a $j_i$-edik oszlopban áll, ahol minden alatta lévő sorban $0$ áll, így fentről lefelé haladva egy nullakombinációban minden együttható csak $0$ lehet). Tehát $\operatorname{rang}_{\text{sor}}(A) = r$.
2. *Az elemi sorműveletek megőrzik az oszlopok közötti összes lineáris összefüggést:*
   Jelölje $o_1, \dots, o_n$ az $A$ mátrix oszlopait, $r_1, \dots, r_n$ pedig az $R$ lépcsős mátrix oszlopait.
   Az $A$ oszlopai között fennálló $c_1 o_1 + \dots + c_n o_n = \mathbf{0}$ összefüggés mátrixos alakban: $A\mathbf{c} = \mathbf{0}$.
   Mivel $R$ az $A$-ból megfordítható elemi sorműveletekkel (azaz egy invertálható $P$ mátrixszal való bal oldali szorzással: $R = PA$) keletkezik:
   $$A\mathbf{c} = \mathbf{0} \iff P A\mathbf{c} = \mathbf{0} \iff R\mathbf{c} = \mathbf{0} \iff c_1 r_1 + \dots + c_n r_n = \mathbf{0}.$$
   Tehát az $A$ mátrix oszlopainak egy részhalmaza **pontosan akkor** lineárisan független, ha az $R$ lépcsős mátrix megfelelő indexű oszlopai lineárisan függetlenek!
3. *Az oszloprang meghatározása $R$-ből:*
   Az $R$ lépcsős mátrixban csak az első $r$ sor nem nulla, az alatta lévő $m - r$ sor csupa $0$.
   - A $j_1 < j_2 < \dots < j_r$ vezérelemes oszlopok felső $r$ koordinátája egy nem nulla főátlójú $r \times r$-es felső háromszögmátrixot alkot, így ez az $r$ darab oszlop **lineárisan független**.
   - Bármely további $r_k$ oszlopnak csak az első $r$ koordinátája lehet nem nulla, így kifejezhető az $r$ darab vezérelemes oszlop lineáris kombinációjaként.
   Ezért az $R$ (és a 2. pont miatt az eredeti $A$) oszlopainak maximális független részrendszere pontosan $r$ elemű ($\{o_{j_1}, \dots, o_{j_r}\}$), tehát $\operatorname{rang}_{\text{oszlop}}(A) = r = \operatorname{rang}_{\text{sor}}(A)$. $\blacksquare$
:::

---

## 2. feladat (házi feladat)

Döntsük el, hogy a $v_1 = (1, 2, 3)$, $v_2 = (0, 1, 1)$ és $v_3 = (1, 3, 4)$ vektorok lineárisan függetlenek-e $\mathbb{R}^3$-ben.

**Megoldás.**

A vektorok **nem függetlenek (lineárisan összefüggők)**.

Három különböző, egyaránt tanulságos módszerrel is igazoljuk:

### 1. módszer: Közvetlen észrevétel és a definíció alkalmazása
Vizsgáljuk meg a három vektor koordinátáit! Észrevehetjük, hogy az első két vektor koordinátánkénti összege éppen a harmadik vektort adja:
$$v_1 + v_2 = (1 + 0,\ 2 + 1,\ 3 + 1) = (1, 3, 4) = v_3.$$
Rendezzük át ezt az egyenlőséget úgy, hogy a jobb oldalon a nullvektor álljon:
$$1 \cdot v_1 + 1 \cdot v_2 + (-1) \cdot v_3 = (0, 0, 0).$$
Ezzel előállítottuk a nullvektort a $v_1, v_2, v_3$ vektorok olyan lineáris kombinációjaként, amelyben az együtthatók ($c_1 = 1, c_2 = 1, c_3 = -1$) nem mind nullák. A definíció szerint tehát a $\{v_1, v_2, v_3\}$ vektorrendszer **lineárisan összefüggő**.

### 2. módszer: Homogén lineáris egyenletrendszerrel / Gauss-eliminációval
Keressük meg az összes olyan $(c_1, c_2, c_3) \in \mathbb{R}^3$ együtthatóhármast, amelyre $c_1 v_1 + c_2 v_2 + c_3 v_3 = (0, 0, 0)$:
$$\begin{cases}
1 c_1 + 0 c_2 + 1 c_3 = 0 \\
2 c_1 + 1 c_2 + 3 c_3 = 0 \\
3 c_1 + 1 c_2 + 4 c_3 = 0
\end{cases}$$
Írjuk a vektorokat sorként egy mátrixba, és hozzuk lépcsős alakra:
$$M = \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 1 & 3 & 4 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_1} \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{pmatrix} \xrightarrow{S_3 \leftarrow S_3 - S_2} \begin{pmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{pmatrix}.$$
A lépcsős alakban keletkezett egy csupa nulla sor, így $\operatorname{rang}(v_1, v_2, v_3) = 2 < 3$, tehát a $3$ vektor **lineárisan összefüggő**.

### 3. módszer: Determinánssal
Mivel $\mathbb{R}^3$-ban (3-dimenziós térben) pontosan $3$ vektorunk van, az általuk alkotott $M$ négyzetes mátrix determinánsa eldönti a függetlenséget. Fejtsük ki $\det M$-et az első oszlop szerint:
$$\det M = \begin{vmatrix} 1 & 2 & 3 \\ 0 & 1 & 1 \\ 1 & 3 & 4 \end{vmatrix} = 1 \cdot \begin{vmatrix} 1 & 1 \\ 3 & 4 \end{vmatrix} - 0 + 1 \cdot \begin{vmatrix} 2 & 3 \\ 1 & 1 \end{vmatrix} = 1 \cdot (4 - 3) + 1 \cdot (2 - 3) = 1 - 1 = 0.$$
Mivel $\det M = 0$, a vektorok **lineárisan összefüggők**.

::: elmelet
**Elméleti háttér és bizonyítás — a lineáris függetlenség és a determináns kapcsolata $\mathbb{R}^n$-ben.**

**Tétel:** *Az $\mathbb{R}^n$ vektortér $n$ darab vektora, $v_1, v_2, \dots, v_n \in \mathbb{R}^n$ pontosan akkor lineárisan független, ha az általuk oszlopokként (vagy sorokként) alkotott $M = [v_1 \mid v_2 \mid \dots \mid v_n] \in \mathbb{R}^{n \times n}$ négyzetes mátrix determinánsa nem nulla ($\det M \neq 0$).*

**Bizonyítás:**
Írjuk fel a lineáris függetlenséget definiáló vektoregyenletet:
$$c_1 v_1 + c_2 v_2 + \dots + c_n v_n = \mathbf{0} \iff M \mathbf{c} = \mathbf{0},$$
ahol $\mathbf{c} = (c_1, \dots, c_n)^T \in \mathbb{R}^n$.
1. **Ha $\det M \neq 0$:** Ekkor a 8. feladatsorban bizonyított tétel szerint létezik az $M^{-1} = \frac{1}{\det M}\operatorname{adj} M$ inverz mátrix. Az $M\mathbf{c} = \mathbf{0}$ egyenletet balról $M^{-1}$-gyel megszorozva kapjuk:
   $$\mathbf{c} = M^{-1}\mathbf{0} = \mathbf{0} \implies c_1 = c_2 = \dots = c_n = 0.$$
   Tehát csak a triviális megoldás létezik, vagyis $v_1, \dots, v_n$ lineárisan függetlenek.
2. **Ha $\det M = 0$:** Ekkor a Gauss-elimináció során a mátrix lépcsős alakjában nem lehet mind az $n$ sorban nem nulla vezérelem (hiszen akkor a lépcsős felső háromszögmátrix főátlójának szorzata, és így $\det M$ is nem nulla lenne). Tehát a lépcsős alakban keletkezik legalább egy csupa nulla sor, azaz a vezérelemes ismeretlenek száma $r < n$, így marad legalább $n - r \ge 1$ **szabad paraméter** az $M\mathbf{c} = \mathbf{0}$ homogén egyenletrendszerben! A szabad paraméternek nem nulla értéket (pl. $1$-et) adva kapunk egy $\mathbf{c} \neq \mathbf{0}$ nemtriviális megoldást, tehát $v_1, \dots, v_n$ lineárisan összefüggők. $\blacksquare$
:::

---

## 3. feladat

Legyenek adottak a következő vektorok $\mathbb{R}^3$-ben: $u_1 = (1, -1, 0)$, $u_2 = (2, 0, 1)$, $u_3 = (0, 2, 1)$ és $u_4 = (3, -1, 1)$. Adjunk meg ezen vektorok egy maximális lineárisan független részrendszerét.

**Megoldás.**

**Egy maximális lineárisan független részrendszer például:**
$$\{u_1, u_2\} = \big\{(1, -1, 0),\ (2, 0, 1)\big\}.$$
*(A vektorrendszer rangja $2$, és a négy vektor közül bármelyik kettő választása maximális lineárisan független részrendszert alkot!)*

**Részletes levezetés két módszerrel:**

### 1. módszer: Az oszlopokba írt mátrix lépcsős alakra hozásával (pivot-oszlopok módszere)
Írjuk be az $u_1, u_2, u_3, u_4$ vektorokat egy $3 \times 4$-es $A$ mátrix **oszlopaiba**, és hozzuk a mátrixot redukált lépcsős alakra:
$$A = \begin{pmatrix} 1 & 2 & 0 & 3 \\ -1 & 0 & 2 & -1 \\ 0 & 1 & 1 & 1 \end{pmatrix} \xrightarrow{S_2 \leftarrow S_2 + S_1} \begin{pmatrix} 1 & 2 & 0 & 3 \\ 0 & 2 & 2 & 2 \\ 0 & 1 & 1 & 1 \end{pmatrix} \xrightarrow{\substack{S_2 \leftarrow \frac{1}{2}S_2 \\ S_3 \leftarrow S_3 - S_2}} \begin{pmatrix} \fbox{1} & 2 & 0 & 3 \\ 0 & \fbox{1} & 1 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix} \xrightarrow{S_1 \leftarrow S_1 - 2S_2} \begin{pmatrix} \fbox{1} & 0 & -2 & 1 \\ 0 & \fbox{1} & 1 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix}.$$
Mit olvasunk le a redukált lépcsős alakból?
1. **A rang:** A nem nulla sorok (vezérelemek) száma $2$, tehát $\operatorname{rang}(u_1, u_2, u_3, u_4) = 2$. Minden maximális független részrendszernek pontosan $2$ elemből kell állnia.
2. **A maximális független részrendszer:** A vezéregyesek az **1. és a 2. oszlopban** állnak, ezért az első két oszlopnak megfelelő **$\{u_1, u_2\}$** részrendszer maximális lineárisan független!
3. **A többi vektor kifejezése a bázisból:** A redukált lépcsős alak 3. oszlopa $(-2, 1, 0)^T$, a 4. oszlopa $(1, 1, 0)^T$. Az 1. feladat elméleti háttere szerint az oszlopok között pontosan ugyanezek a lineáris kombinációk állnak fenn az eredeti mátrixban is:
   $$u_3 = -2u_1 + 1u_2, \qquad u_4 = 1u_1 + 1u_2.$$
   *Ellenőrzés:*
   - $-2u_1 + u_2 = -2(1, -1, 0) + (2, 0, 1) = (0, 2, 1) = u_3$ ✓
   - $u_1 + u_2 = (1, -1, 0) + (2, 0, 1) = (3, -1, 1) = u_4$ ✓.

### 2. módszer: A sorokba írt mátrix lépcsős alakra hozásával
Ha a vektorokat sorként írjuk be egy $4 \times 3$-as mátrixba:
$$M = \begin{pmatrix} 1 & -1 & 0 \\ 2 & 0 & 1 \\ 0 & 2 & 1 \\ 3 & -1 & 1 \end{pmatrix} \xrightarrow{\substack{S_2 \leftarrow S_2 - 2S_1 \\ S_4 \leftarrow S_4 - 3S_1}} \begin{pmatrix} 1 & -1 & 0 \\ 0 & 2 & 1 \\ 0 & 2 & 1 \\ 0 & 2 & 1 \end{pmatrix} \xrightarrow{\substack{S_3 \leftarrow S_3 - S_2 \\ S_4 \leftarrow S_4 - S_2}} \begin{pmatrix} 1 & -1 & 0 \\ 0 & 2 & 1 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
Az első két sor nem nulla maradt, míg a 3. és 4. sor az első két sor kombinációjaként kinullázódott ($u_3 = u_2 - 2u_1$ és $u_4 = u_1 + u_2$), így az első két sorhoz tartozó $\{u_1, u_2\}$ maximális független részrendszer.

::: elmelet
**Elméleti háttér és bizonyítás — a maximális független részrendszer jellemzése és a Steinitz-féle kicserélési tétel.**

**1. Tétel (Maximális független részrendszer és bázis):** *Legyen $S$ egy véges vektorrendszer egy $V$ vektortérben, és $S' \subseteq S$ egy lineárisan független részhalmaza. Ekkor az alábbi két állítás ekvivalens:*
1. $S'$ **maximális** lineárisan független részrendszer $S$-ben (azaz bármely $v \in S \setminus S'$ esetén $S' \cup \{v\}$ már összefüggő);
2. $S'$ generálja az egész $S$-et, azaz $S \subseteq \operatorname{span}(S')$ (és így $\operatorname{span}(S') = \operatorname{span}(S)$, tehát $S'$ **bázisa** a $\operatorname{span}(S)$ altérnek).

**Bizonyítás:**
Legyen $S' = \{v_1, \dots, v_r\}$ lineárisan független, és $v \in S \setminus S'$ tetszőleges.
- **$(1) \implies (2)$:** Mivel $S'$ maximális független, az $\{v_1, \dots, v_r, v\}$ rendszer már lineárisan összefüggő, tehát léteznek nem mind nulla $c_1, \dots, c_r, c$ skalárok, hogy:
  $$c_1 v_1 + \dots + c_r v_r + c v = 0.$$
  Itt $c \neq 0$ kell legyen! (Ugyanis ha $c = 0$ lenne, akkor $c_1 v_1 + \dots + c_r v_r = 0$ lenne úgy, hogy valamelyik $c_i \neq 0$, ami ellentmondana annak, hogy $S' = \{v_1, \dots, v_r\}$ lineárisan független!)
  Mivel $c \neq 0$, leoszthatunk $c$-vel:
  $$v = \left(-\frac{c_1}{c}\right) v_1 + \dots + \left(-\frac{c_r}{c}\right) v_r \in \operatorname{span}(S').$$
  Mivel ez minden $v \in S$-re igaz, $S \subseteq \operatorname{span}(S')$.
- **$(2) \implies (1)$:** Ha $S \subseteq \operatorname{span}(S')$, akkor bármely $v \in S \setminus S'$ felírható $v = c_1 v_1 + \dots + c_r v_r$ alakban, ahonnan $c_1 v_1 + \dots + c_r v_r + (-1)v = 0$ egy nemtriviális nullakombináció (hiszen $v$ együtthatója $-1 \neq 0$), így $S' \cup \{v\}$ összefüggő. $\blacksquare$

**2. Tétel (Steinitz-féle kicserélési lemma és a rang jóldefiniáltsága):** *Ha egy $U = \operatorname{span}(w_1, \dots, w_m)$ altér generálható $m$ darab vektorral, akkor $U$-ban bármely lineárisan független $\{v_1, \dots, v_k\}$ rendszer elemszáma legfeljebb $m$ ($k \le m$). Következésképpen egy altér bármely két bázisa (és egy vektorrendszer bármely két maximális független részrendszere) **ugyanannyi elemből áll**!*
*Bizonyítás:* Ha $k > m$ lenne, akkor a $v_j = \sum_{i=1}^m a_{ij} w_i$ kifejtések együtthatóiból alkotott $A = (a_{ij}) \in \mathbb{R}^{m \times k}$ mátrixnak több oszlopa ($k$) lenne, mint sora ($m$). Ekkor az $A\mathbf{c} = \mathbf{0}$ homogén egyenletrendszerben a Gauss-elimináció során legfeljebb $m < k$ vezérelem keletkezhet, így van legalább $k - m \ge 1$ szabad ismeretlen, tehát létezik $\mathbf{c} \neq \mathbf{0}$ nemtriviális megoldás! Ekkor viszont $\sum_{j=1}^k c_j v_j = \sum_{i=1}^m (A\mathbf{c})_i w_i = 0$, ami ellentmond $v_1, \dots, v_k$ függetlenségének!
Ha tehát $B_1$ és $B_2$ két bázis (maximális független részrendszer), akkor $B_1$ független és $B_2$ generátorrendszer $\implies |B_1| \le |B_2|$; szerepüket felcserélve $|B_2| \le |B_1|$, tehát $|B_1| = |B_2|$. $\blacksquare$
:::

---

## 4. feladat

Igazoljuk az alábbi állításokat a lineáris függetlenséggel kapcsolatban.

(1) Ha egy vektorrendszer tartalmaz két azonos vektort, akkor lineárisan összefüggő.

(2) Ha a $\{v_1, v_2, v_3\}$ vektorrendszer lineárisan független, akkor a $\{v_1 + v_2, v_2 + v_3, v_3 + v_1\}$ rendszer is lineárisan független.

(3) Ha a $\{v_1, v_2, \ldots, v_k\}$ rendszer lineárisan összefüggő, akkor bármilyen $u$ vektorra a $\{v_1, v_2, \ldots, v_k, u\}$ rendszer is összefüggő marad.

**Megoldás.**

### (1) Két azonos vektort tartalmazó rendszer összefüggősége
**Bizonyítás.**
Legyen $(v_1, v_2, \dots, v_k)$ egy olyan vektorrendszer, amelyben szerepel két azonos vektor: $v_i = v_j$ valamely $1 \le i < j \le k$ indexpárra.
Válasszuk a $v_i$ együtthatóját $c_i = 1$-nek, a $v_j$ együtthatóját $c_j = -1$-nek, az összes többi $m \notin \{i, j\}$ indexre pedig legyen $c_m = 0$:
$$1 \cdot v_i + (-1) \cdot v_j + \sum_{\substack{m=1 \\ m \neq i, j}}^k 0 \cdot v_m = v_i - v_j = 0 \qquad (\text{mivel } v_i = v_j).$$
Ebben a lineáris kombinációban az eredmény a nullvektor, miközben az együtthatók nem mind nullák ($c_i = 1 \neq 0$ és $c_j = -1 \neq 0$). A definíció szerint a vektorrendszer **lineárisan összefüggő**. $\blacksquare$

---

### (2) A $\{v_1 + v_2,\ v_2 + v_3,\ v_3 + v_1\}$ rendszer függetlensége
**Bizonyítás.**
Jelöljük az új vektorokat $w_1 = v_1 + v_2$, $w_2 = v_2 + v_3$ és $w_3 = v_3 + v_1$-gyel.
A lineáris függetlenség definíciója szerint induljunk ki a $w_1, w_2, w_3$ vektorok egy tetszőleges nullakombinációjából:
$$c_1 w_1 + c_2 w_2 + c_3 w_3 = 0 \qquad (c_1, c_2, c_3 \in \mathbb{R}).$$
Azt kell belátnunk, hogy ebből szükségszerűen $c_1 = c_2 = c_3 = 0$ következik.
1. **Behelyettesítés és átcsoportosítás:**
   Írjuk be a $w_1, w_2, w_3$ kifejezéseit, bontsuk fel a zárójeleket, majd gyűjtsük össze az eredeti $v_1, v_2, v_3$ vektorok együtthatóit:
   $$c_1(v_1 + v_2) + c_2(v_2 + v_3) + c_3(v_3 + v_1) = 0$$
   $$\Longleftrightarrow \quad (c_1 + c_3) v_1 + (c_1 + c_2) v_2 + (c_2 + c_3) v_3 = 0.$$
2. **Az eredeti rendszer függetlenségének felhasználása:**
   A feladat feltevése szerint a $\{v_1, v_2, v_3\}$ rendszer **lineárisan független**! Ezért a belőlük képzett fenti lineáris kombináció csak úgy adhatja a nullvektort, ha $v_1$, $v_2$ és $v_3$ együtthatója külön-külön mind $0$:
   $$\begin{cases}
   c_1 + c_3 = 0 & (1) \\
   c_1 + c_2 = 0 & (2) \\
   c_2 + c_3 = 0 & (3)
   \end{cases}$$
3. **Az egyenletrendszer megoldása:**
   Adjuk össze a három egyenletet (vagy fejezzük ki az első kettőből $c_3 = -c_1$, $c_2 = -c_1$ értékeit):
   $$2(c_1 + c_2 + c_3) = 0 \implies c_1 + c_2 + c_3 = 0.$$
   Ebből egyenként kivonva a $(3)$, $(1)$, $(2)$ egyenleteket:
   $$c_1 = (c_1 + c_2 + c_3) - (c_2 + c_3) = 0 - 0 = 0,$$
   $$c_2 = (c_1 + c_2 + c_3) - (c_1 + c_3) = 0 - 0 = 0,$$
   $$c_3 = (c_1 + c_2 + c_3) - (c_1 + c_2) = 0 - 0 = 0.$$
   Mivel csak a triviális $c_1 = c_2 = c_3 = 0$ megoldás létezik, a $\{v_1 + v_2,\ v_2 + v_3,\ v_3 + v_1\}$ rendszer **lineárisan független**. $\blacksquare$

*(Mátrixos bizonyítás: Az egyenletrendszer együtthatómátrixa $C = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$, amelynek determinánsa Sarrus-szabállyal $\det C = (1 + 0 + 1) - (0 + 0 + 0) = 2 \neq 0$, így a $C\mathbf{c} = \mathbf{0}$ homogén rendszernek csak a $\mathbf{c} = \mathbf{0}$ megoldása van.)*

---

### (3) Összefüggő rendszer bővítése összefüggő marad
**Bizonyítás.**
Mivel a $\{v_1, v_2, \dots, v_k\}$ rendszer a feltétel szerint lineárisan összefüggő, a definíció alapján léteznek olyan $c_1, c_2, \dots, c_k \in \mathbb{R}$ skalárok, amelyek **nem mind nullák** (azaz van olyan $i \in \{1, \dots, k\}$, amelyre $c_i \neq 0$), és amelyekre:
$$c_1 v_1 + c_2 v_2 + \dots + c_k v_k = 0.$$
Vegyük most a kibővített $\{v_1, v_2, \dots, v_k, u\}$ rendszert, és válasszuk az új $u$ vektor együtthatóját $c_{k+1} = 0$-nak! Ekkor:
$$c_1 v_1 + c_2 v_2 + \dots + c_k v_k + 0 \cdot u = 0 + 0 = 0.$$
Ebben a kibővített $(c_1, c_2, \dots, c_k, 0)$ együtthatósorozatban továbbra is szerepel a nem nulla $c_i \neq 0$ együttható, tehát nemtriviális nullakombinációt kaptunk a $\{v_1, \dots, v_k, u\}$ rendszerre. Következésképpen a bővített rendszer is **lineárisan összefüggő**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a lineáris összefüggőség karakterizációs tétele és a koordináták egyértelműsége.**

**1. Tétel (A lineáris függetlenség és összefüggőség alapvető tulajdonságai):**
- *Monotonitás:* Összefüggő rendszer minden bővítése összefüggő (4/3. feladat), és ennek kontrapozíciójaként: **lineárisan független rendszer minden részrendszere is lineárisan független**.
- *Nullvektor:* Bármely rendszer, amely tartalmazza a $0$ nullvektort, lineárisan összefüggő (hiszen $1 \cdot 0 + \sum 0 \cdot v_i = 0$).
- *Kifejezhetőség:* Egy $k \ge 2$ elemű $\{v_1, \dots, v_k\}$ rendszer **pontosan akkor** lineárisan összefüggő, ha valamelyik eleme előáll a többi elem lineáris kombinációjaként.
  *Bizonyítás:*
  - ($\implies$): Ha $\sum_{i=1}^k c_i v_i = 0$ és valamely $c_j \neq 0$, akkor $c_j$-vel leosztva: $v_j = \sum_{i \neq j} \left(-\frac{c_i}{c_j}\right) v_i$.
  - ($\impliedby$): Ha $v_j = \sum_{i \neq j} \alpha_i v_i$, akkor $\sum_{i \neq j} \alpha_i v_i + (-1)v_j = 0$, ahol a $v_j$ együtthatója $-1 \neq 0$. $\blacksquare$

**2. Tétel (A koordináták egyértelműsége):** *Egy $\{v_1, \dots, v_k\}$ rendszer pontosan akkor lineárisan független, ha a $\operatorname{span}(v_1, \dots, v_k)$ altér minden $w$ vektora **egyértelműen** írható fel a $v_1, \dots, v_k$ lineáris kombinációjaként.*
*Bizonyítás:* Tegyük fel, hogy egy $w$ vektornak két előállítása van:
$$w = \alpha_1 v_1 + \dots + \alpha_k v_k = \beta_1 v_1 + \dots + \beta_k v_k.$$
A két oldalt kivonva egymásból:
$$(\alpha_1 - \beta_1) v_1 + \dots + (\alpha_k - \beta_k) v_k = 0.$$
Ha $\{v_1, \dots, v_k\}$ lineárisan független, akkor minden $i$-re $\alpha_i - \beta_i = 0$, azaz $\alpha_i = \beta_i$ (az előállítás egyértelmű). Megfordítva, ha minden vektor (speciálisan a $w = 0$ nullvektor) előállítása egyértelmű, akkor a $0 = 0 v_1 + \dots + 0 v_k$ triviális előállításon kívül nincs más nullakombináció, tehát a rendszer független. $\blacksquare$
:::

---

## 5. feladat

Tegyük fel, hogy az $a, b, c$ vektorok lineárisan függetlenek egy $V$ vektortérben. Igazoljuk, hogy ha egy $x \in V$ vektorra az $\{a+x, b+x, c+x\}$ vektorrendszer lineárisan összefüggő, akkor $x$ felírható az $a, b$ és $c$ vektorok lineáris kombinációjaként.

**Megoldás.**

**Bizonyítás.**

1. **Az összefüggőség felírása:**
   Mivel az $\{a + x,\ b + x,\ c + x\}$ vektorrendszer a feltétel szerint lineárisan összefüggő, a definíció alapján léteznek olyan $\alpha, \beta, \gamma \in \mathbb{R}$ skalárok, amelyek **nem mind nullák** ($(\alpha, \beta, \gamma) \neq (0, 0, 0)$), és amelyekre:
   $$\alpha(a + x) + \beta(b + x) + \gamma(c + x) = 0.$$
   Bontsuk fel a zárójeleket, és különítsük el az $x$-et tartalmazó tagokat:
   $$\alpha a + \beta b + \gamma c + (\alpha + \beta + \gamma)x = 0.$$

2. **Kulcslépés — bizonyítsuk be, hogy $\alpha + \beta + \gamma \neq 0$:**
   Ahhoz, hogy a fenti egyenletből $x$-et ki tudjuk fejezni, el kell tudnunk osztani az $x$ előtti $S = \alpha + \beta + \gamma$ együtthatóval. Lássuk be **indirekt úton**, hogy $S \neq 0$!
   - *Indirekt feltevés:* Tegyük fel, hogy $\alpha + \beta + \gamma = 0$.
   - Ekkor az egyenletben az $(\alpha + \beta + \gamma)x = 0 \cdot x = 0$ tag kiesik, így az egyenlet a következőre egyszerűsödik:
     $$\alpha a + \beta b + \gamma c = 0.$$
   - A feladat feltétele szerint azonban az $\{a, b, c\}$ vektorrendszer **lineárisan független**! Ezért az $\alpha a + \beta b + \gamma c = 0$ egyenlőségből szükségszerűen következik, hogy:
     $$\alpha = 0, \qquad \beta = 0, \qquad \gamma = 0.$$
   - Ez viszont **ellentmond** annak, hogy $\alpha, \beta, \gamma$ nem mind nullák!
   - Az ellentmondás bizonyítja, hogy az indirekt feltevés hamis volt, tehát:
     $$S = \alpha + \beta + \gamma \neq 0.$$

3. **Az $x$ vektor kifejezése:**
   Rendezzük át az $\alpha a + \beta b + \gamma c + S x = 0$ egyenletet, és osszunk a nem nulla $S = \alpha + \beta + \gamma$ skalárral:
   $$(\alpha + \beta + \gamma)x = -\alpha a - \beta b - \gamma c$$
   $$\Longrightarrow \quad x = \left(-\frac{\alpha}{\alpha + \beta + \gamma}\right) a + \left(-\frac{\beta}{\alpha + \beta + \gamma}\right) b + \left(-\frac{\gamma}{\alpha + \beta + \gamma}\right) c.$$
   Ezzel explicit módon felírtuk $x$-et az $a, b, c$ vektorok lineáris kombinációjaként ($x \in \operatorname{span}(a, b, c)$). $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a tétel megfordítása (affin hipersík és eltolt bázisok).**

**Általános Tétel (Szükséges és elégséges feltétel):** *Legyenek $v_1, v_2, \dots, v_n \in V$ lineárisan független vektorok, és legyen $x \in V$. Ekkor az eltolt $\{v_1 + x,\ v_2 + x,\ \dots,\ v_n + x\}$ vektorrendszer **pontosan akkor** lineárisan összefüggő, ha $x$ előáll $v_1, \dots, v_n$ olyan lineáris kombinációjaként, amelyben az együtthatók összege $-1$:*
$$x = \lambda_1 v_1 + \lambda_2 v_2 + \dots + \lambda_n v_n, \qquad \text{ahol} \qquad \sum_{i=1}^n \lambda_i = -1.$$

**Bizonyítás:**
1. **($\implies$):** Pontosan az 5. feladat megoldásában látott módon: ha $\sum_{i=1}^n \alpha_i (v_i + x) = 0$ nem mind nulla $\alpha_i$-kkal, akkor $S = \sum_{i=1}^n \alpha_i \neq 0$ (különben $\sum \alpha_i v_i = 0 \implies \alpha_i = 0$ lenne), és $\lambda_i = -\frac{\alpha_i}{S}$ választással $x = \sum_{i=1}^n \lambda_i v_i$, ahol az együtthatók összege:
   $$\sum_{i=1}^n \lambda_i = \sum_{i=1}^n \left(-\frac{\alpha_i}{S}\right) = -\frac{\sum_{i=1}^n \alpha_i}{S} = -\frac{S}{S} = -1.$$
2. **($\impliedby$):** Megfordítva, ha $x = \sum_{i=1}^n \lambda_i v_i$ úgy, hogy $\sum_{i=1}^n \lambda_i = -1$, akkor (mivel az összegük $-1 \neq 0$, a $\lambda_i$ együtthatók biztosan nem mind nullák!) számítsuk ki a $\sum_{i=1}^n \lambda_i (v_i + x)$ lineáris kombinációt:
   $$\sum_{i=1}^n \lambda_i (v_i + x) = \sum_{i=1}^n \lambda_i v_i + \left(\sum_{i=1}^n \lambda_i\right) x = x + (-1)x = 0.$$
   Tehát az eltolt $\{v_1 + x, \dots, v_n + x\}$ rendszer valóban lineárisan összefüggő! $\blacksquare$

*(Geometriai jelentés: A $v_1, \dots, v_n$ végpontjain átmenő $(n-1)$-dimenziós affin hipersík pontjai éppen a $\sum \mu_i v_i$ ($\sum \mu_i = 1$) affin kombinációk. Ha a pontokat $x$-szel eltoljuk, az eltolt hipersík pontosan akkor megy át az origón — vagyis az eltolt vektorok pontosan akkor esnek egy $(n-1)$-dimenziós altérbe és válnak összefüggővé —, ha $-x$ rajta van az eredeti affin hipersíkon!)*
:::

---

## 6. feladat

Legyenek $v_1, v_2, \ldots, v_n$ lineárisan független vektorok egy vektortérben. Döntsük el, hogy a
$$w_1 = v_1, \quad w_2 = v_1 + v_2, \quad \ldots, \quad w_n = v_1 + v_2 + \cdots + v_n$$
vektorokból álló $\{w_1, w_2, \ldots, w_n\}$ rendszer lineárisan független-e.

**Megoldás.**

**Igen, a $\{w_1, w_2, \ldots, w_n\}$ vektorrendszer lineárisan független.**

Három különböző módon is bebizonyítjuk:

### 1. bizonyítás: Közvetlenül a definícióból (háromszög alakú egyenletrendszerrel)
Tegyük fel, hogy a $w_1, w_2, \dots, w_n$ vektorok valamely lineáris kombinációja a nullvektort adja:
$$c_1 w_1 + c_2 w_2 + c_3 w_3 + \dots + c_n w_n = 0 \qquad (c_1, \dots, c_n \in \mathbb{R}).$$
Helyettesítsük be a $w_k = v_1 + v_2 + \dots + v_k$ kifejezéseket:
$$c_1 v_1 + c_2(v_1 + v_2) + c_3(v_1 + v_2 + v_3) + \dots + c_n(v_1 + v_2 + \dots + v_n) = 0.$$
Csoportosítsuk át a bal oldalt az eredeti $v_1, v_2, \dots, v_n$ vektorok szerint (észrevéve, hogy $v_1$ mind az $n$ zárójelben szerepel, $v_2$ a 2.-tól az $n$.-ig, …, végül $v_n$ csak az utolsó, $c_n$-es tagban szerepel!):
$$(c_1 + c_2 + \dots + c_n) v_1 + (c_2 + \dots + c_n) v_2 + \dots + (c_{n-1} + c_n) v_{n-1} + c_n v_n = 0.$$
Mivel a $\{v_1, v_2, \dots, v_n\}$ rendszer a feltétel szerint **lineárisan független**, ez a kombináció csak akkor adhatja a nullvektort, ha minden egyes $v_j$ együtthatója $0$:
$$\begin{cases}
c_1 + c_2 + \dots + c_{n-1} + c_n = 0 \\
\phantom{c_1 + {}} c_2 + \dots + c_{n-1} + c_n = 0 \\
\phantom{c_1 + c_2 + {}} \ddots \\
\phantom{c_1 + c_2 + \dots + {}} c_{n-1} + c_n = 0 \\
\phantom{c_1 + c_2 + \dots + c_{n-1} + {}} c_n = 0
\end{cases}$$
Oldjuk meg ezt a felső háromszög alakú egyenletrendszert alulról felfelé (vagy vonjuk ki minden egyenletből a közvetlenül alatta állót!):
- Az utolsó ($n$-edik) egyenletből: $c_n = 0$.
- A $k$-adik egyenletből kivonva a $(k+1)$-edik egyenletet ($k = 1, 2, \dots, n-1$):
  $$(c_k + c_{k+1} + \dots + c_n) - (c_{k+1} + \dots + c_n) = 0 - 0 \implies c_k = 0.$$
Tehát $c_1 = c_2 = \dots = c_n = 0$, vagyis a $\{w_1, \dots, w_n\}$ rendszer **lineárisan független**. $\blacksquare$

### 2. bizonyítás: Az inverz előállítással és a generált altér dimenziójával
Vegyük észre, hogy az eredeti $v_1, \dots, v_n$ vektorok azonnal visszakaphatók a szomszédos $w_k$ részletösszegek különbségeként:
$$v_1 = w_1, \qquad v_2 = w_2 - w_1, \qquad v_3 = w_3 - w_2, \qquad \dots, \qquad v_n = w_n - w_{n-1}.$$
Ez azt mutatja, hogy minden $v_k \in \operatorname{span}(w_1, \dots, w_n)$, így $\operatorname{span}(w_1, \dots, w_n) = \operatorname{span}(v_1, \dots, v_n)$.
Mivel $v_1, \dots, v_n$ lineárisan független, az általuk generált $U = \operatorname{span}(v_1, \dots, v_n)$ altér dimenziója $n$. Egy $n$-dimenziós alteret generáló $n$ elemű $\{w_1, \dots, w_n\}$ rendszer pedig szükségszerűen bázis $U$-ban, tehát lineárisan független. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az általános bázistranszformációs tétel.**

**Tétel:** *Legyen $\{v_1, v_2, \dots, v_n\}$ lineárisan független vektorrendszer egy $V$ vektortérben, és képezzünk belőlük $n$ darab új $w_1, \dots, w_n$ vektort a $C = (c_{ij}) \in \mathbb{R}^{n \times n}$ áttérési mátrix segítségével:*
$$w_j = \sum_{i=1}^n c_{ij} v_i \qquad (j = 1, 2, \dots, n).$$
*Ekkor a $\{w_1, w_2, \dots, w_n\}$ vektorrendszer **pontosan akkor** lineárisan független, ha a $C$ áttérési mátrix invertálható, azaz $\det C \neq 0$.*

**Bizonyítás:**
Írjuk fel a $w_1, \dots, w_n$ vektorok egy tetszőleges $\sum_{j=1}^n x_j w_j = 0$ lineáris kombinációját, és helyettesítsük be $w_j$ definícióját:
$$0 = \sum_{j=1}^n x_j w_j = \sum_{j=1}^n x_j \left(\sum_{i=1}^n c_{ij} v_i\right) = \sum_{i=1}^n \left(\sum_{j=1}^n c_{ij} x_j\right) v_i.$$
Mivel $\{v_1, \dots, v_n\}$ lineárisan független, ez a kombináció pontosan akkor adja a nullvektort, ha minden $i = 1, \dots, n$-re a $v_i$ együtthatója $0$:
$$\sum_{j=1}^n c_{ij} x_j = 0 \quad (i = 1, \dots, n) \quad \Longleftrightarrow \quad C\mathbf{x} = \mathbf{0}.$$
Tehát a $\{w_1, \dots, w_n\}$ rendszer pontosan akkor lineárisan független, ha a $C\mathbf{x} = \mathbf{0}$ homogén lineáris egyenletrendszernek csak a triviális $\mathbf{x} = \mathbf{0}$ megoldása van, ami a 2. feladat elméleti hátterében bizonyított tétel szerint pontosan akkor teljesül, ha **$\det C \neq 0$**! $\blacksquare$

*(Alkalmazás a 4/2. és a 6. feladatra:*
- *A 4/2. feladatban $C = \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix}$, amelyre $\det C = 2 \neq 0 \implies$ független.*
- *A 6. feladatban $C = \begin{pmatrix} 1 & 1 & \dots & 1 \\ 0 & 1 & \dots & 1 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & 1 \end{pmatrix}$ felső háromszögmátrix csupa $1$-essel a főátlóban, így $\det C = 1^n = 1 \neq 0 \implies$ független!)*
:::

---

## 7. feladat

Tegyük fel, hogy egy vektortérben az $X$ és $Y$ diszjunkt, véges vektorhalmazok. Igazoljuk, hogy az $X \cup Y$ vektorrendszer pontosan akkor lineárisan független, ha az $X$ és $Y$ is független, és az általuk generált alterek metszete csak a nullvektort tartalmazza.

**Megoldás.**

Legyen $X = \{x_1, x_2, \dots, x_k\}$ és $Y = \{y_1, y_2, \dots, y_m\}$ két diszjunkt ($X \cap Y = \emptyset$) véges vektorhalmaz a $V$ vektortérben, és jelölje az általuk generált altereket
$$V_X = \operatorname{span}(X) = \operatorname{span}(x_1, \dots, x_k) \qquad \text{és} \qquad V_Y = \operatorname{span}(Y) = \operatorname{span}(y_1, \dots, y_m).$$
Mivel az állítás egy ekvivalencia („pontosan akkor, ha”), mindkét irányt külön-külön bizonyítjuk.

---

### 1. irány ($\implies$): Ha $X \cup Y$ lineárisan független, akkor $X$ is, $Y$ is független, és $V_X \cap V_Y = \{0\}$

Tegyük fel, hogy az $X \cup Y = \{x_1, \dots, x_k, y_1, \dots, y_m\}$ rendszer lineárisan független.
1. **$X$ és $Y$ függetlensége:**
   Lineárisan független vektorrendszer bármely részhalmaza is lineárisan független (hiszen ha egy részhalmazban létezne nemtriviális nullakombináció, azt a kimaradó elemek $0$ együtthatójával kiegészítve az egész $X \cup Y$-ban is nemtriviális nullakombinációt kapnánk). Mivel $X \subseteq X \cup Y$ és $Y \subseteq X \cup Y$, ezért **$X$ is és $Y$ is lineárisan független**.
2. **Az alterek metszetének meghatározása ($V_X \cap V_Y = \{0\}$):**
   A $0$ nullvektor minden altérben benne van, így $\{0\} \subseteq V_X \cap V_Y$ mindig teljesül.
   Legyen most $v \in V_X \cap V_Y$ egy tetszőleges közös vektor!
   - Mivel $v \in V_X = \operatorname{span}(x_1, \dots, x_k)$, léteznek olyan $\alpha_1, \dots, \alpha_k \in \mathbb{R}$ skalárok, hogy:
     $$v = \alpha_1 x_1 + \alpha_2 x_2 + \dots + \alpha_k x_k.$$
   - Mivel $v \in V_Y = \operatorname{span}(y_1, \dots, y_m)$, léteznek olyan $\beta_1, \dots, \beta_m \in \mathbb{R}$ skalárok, hogy:
     $$v = \beta_1 y_1 + \beta_2 y_2 + \dots + \beta_m y_m.$$
   Vonjuk ki a két előállítást egymásból ($v - v = 0$):
   $$\alpha_1 x_1 + \dots + \alpha_k x_k - \beta_1 y_1 - \dots - \beta_m y_m = 0$$
   $$\Longleftrightarrow \quad \alpha_1 x_1 + \dots + \alpha_k x_k + (-\beta_1) y_1 + \dots + (-\beta_m) y_m = 0.$$
   Mivel $X \cap Y = \emptyset$, a bal oldalon az $X \cup Y$ rendszer $k + m$ darab különböző elemének egy nullakombinációja áll!
   Mivel $X \cup Y$ a feltevés szerint **lineárisan független**, ebben a nullakombinációban minden egyes együtthatónak nullának kell lennie:
   $$\alpha_1 = \alpha_2 = \dots = \alpha_k = 0 \qquad \text{és} \qquad -\beta_1 = -\beta_2 = \dots = -\beta_m = 0.$$
   Ezt visszahelyettesítve $v$ kifejezésébe:
   $$v = 0 \cdot x_1 + 0 \cdot x_2 + \dots + 0 \cdot x_k = 0.$$
   Tehát a metszetnek a nullvektoron kívül nincs más eleme: **$V_X \cap V_Y = \{0\}$**.

---

### 2. irány ($\impliedby$): Ha $X$ és $Y$ független, és $V_X \cap V_Y = \{0\}$, akkor $X \cup Y$ lineárisan független

Tegyük fel, hogy $X$ lineárisan független, $Y$ lineárisan független, és $V_X \cap V_Y = \{0\}$.
Induljunk ki az $X \cup Y = \{x_1, \dots, x_k, y_1, \dots, y_m\}$ rendszer egy tetszőleges nullakombinációjából:
$$\alpha_1 x_1 + \dots + \alpha_k x_k + \beta_1 y_1 + \dots + \beta_m y_m = 0.$$
1. **Szétválasztás a két altér szerint:**
   Vigyük át az $Y$-beli tagokat a jobb oldalra:
   $$\underbrace{\alpha_1 x_1 + \dots + \alpha_k x_k}_{\in V_X} = \underbrace{-\beta_1 y_1 - \dots - \beta_m y_m}_{\in V_Y}.$$
   Jelöljük ezt a közös vektort $w$-vel:
   $$w = \alpha_1 x_1 + \dots + \alpha_k x_k = (-\beta_1) y_1 + \dots + (-\beta_m) y_m.$$
2. **A metszetfeltétel alkalmazása:**
   - Az első felírás szerint $w$ az $x_1, \dots, x_k$ vektorok lineáris kombinációja, tehát $w \in V_X$.
   - A második felírás szerint $w$ az $y_1, \dots, y_m$ vektorok lineáris kombinációja, tehát $w \in V_Y$.
   Így $w$ mindkét altérnek eleme: $w \in V_X \cap V_Y$.
   A feltétel szerint azonban $V_X \cap V_Y = \{0\}$, tehát szükségszerűen **$w = 0$**, vagyis mindkét oldal külön-külön egyenlő a nullvektorral:
   $$\alpha_1 x_1 + \dots + \alpha_k x_k = 0 \qquad \text{és} \qquad \beta_1 y_1 + \dots + \beta_m y_m = 0.$$
3. **$X$ és $Y$ függetlenségének alkalmazása:**
   - Mivel $X = \{x_1, \dots, x_k\}$ lineárisan független, az első egyenletből $\alpha_1 = \dots = \alpha_k = 0$.
   - Mivel $Y = \{y_1, \dots, y_m\}$ lineárisan független, a második egyenletből $\beta_1 = \dots = \beta_m = 0$.
   Minden együttható nulla, tehát az $X \cup Y$ rendszer **lineárisan független**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — alterek összege, direkt összege és a Grassmann-féle dimenziótétel.**

Legyen $U$ és $W$ egy $V$ vektortér két véges dimenziós altere. Az **összegük** az $U + W = \{u + w \mid u \in U,\ w \in W\}$ altér (az $U \cup W$ által generált legkisebb altér). Az összeget **direkt összegnek** ($U \oplus W$) nevezzük, ha $U \cap W = \{0\}$ (ekkor minden $v \in U + W$ vektor *egyértelműen* bomlik fel $v = u + w$ alakban, hiszen $u_1 + w_1 = u_2 + w_2 \implies u_1 - u_2 = w_2 - w_1 \in U \cap W = \{0\} \implies u_1 = u_2$ és $w_1 = w_2$).

**Tétel (Grassmann-féle dimenziótétel alterekre):** *Bármely $U, W \le V$ véges dimenziós alterekre:*
$$\dim(U + W) = \dim U + \dim W - \dim(U \cap W).$$

**Bizonyítás:**
Legyen $\dim(U \cap W) = r$, $\dim U = k$ és $\dim W = m$.
1. Válasszunk egy $B_0 = \{z_1, \dots, z_r\}$ bázist az $U \cap W$ metszetaltérben.
2. Mivel $B_0 \subseteq U$ lineárisan független $U$-ban, a báziskiegészítési tétel szerint kiegészíthető $U$ egy bázisává:
   $$B_U = \{z_1, \dots, z_r, u_1, \dots, u_{k-r}\}.$$
3. Ugyanígy $B_0 \subseteq W$ kiegészíthető $W$ egy bázisává:
   $$B_W = \{z_1, \dots, z_r, w_1, \dots, w_{m-r}\}.$$
4. **Állítás:** A $B = B_U \cup B_W = \{z_1, \dots, z_r, u_1, \dots, u_{k-r}, w_1, \dots, w_{m-r}\}$ rendszer ($r + (k - r) + (m - r) = k + m - r$ darab vektor) **bázist** alkot az $U + W$ összegaltérben!
   - *Generálás:* Bármely $u + w \in U + W$ vektorban $u \in \operatorname{span}(B_U)$ és $w \in \operatorname{span}(B_W)$, így $u + w \in \operatorname{span}(B)$.
   - *Lineáris függetlenség:* Tegyük fel, hogy
     $$\sum_{i=1}^r \gamma_i z_i + \sum_{j=1}^{k-r} \alpha_j u_j + \sum_{\ell=1}^{m-r} \beta_\ell w_\ell = 0.$$
     Vigyük át a $w_\ell$-es tagokat a jobb oldalra:
     $$v = \underbrace{\sum_{i=1}^r \gamma_i z_i + \sum_{j=1}^{k-r} \alpha_j u_j}_{\in U} = \underbrace{-\sum_{\ell=1}^{m-r} \beta_\ell w_\ell}_{\in W}.$$
     Mivel a bal oldal $U$-beli, a jobb oldal $W$-beli, a közös $v$ vektor benne van az $U \cap W$ metszetben! Ezért $v$ kifejezhető az $U \cap W$ metszet $B_0 = \{z_1, \dots, z_r\}$ bázisából: $v = \sum_{i=1}^r \delta_i z_i$.
     Ezt összevetve a jobb oldallal: $\sum_{i=1}^r \delta_i z_i + \sum_{\ell=1}^{m-r} \beta_\ell w_\ell = 0$. Mivel $B_W = \{z_1, \dots, z_r, w_1, \dots, w_{m-r}\}$ bázis $W$-ben (független!), ezért minden $\beta_\ell = 0$ (és $\delta_i = 0$).
     Így az eredeti egyenletből már csak $\sum_{i=1}^r \gamma_i z_i + \sum_{j=1}^{k-r} \alpha_j u_j = 0$ marad, amiből $B_U$ függetlensége miatt minden $\gamma_i = 0$ és $\alpha_j = 0$!
   Tehát $B$ valóban bázisa $U + W$-nek, így $\dim(U + W) = |B| = k + m - r = \dim U + \dim W - \dim(U \cap W)$. $\blacksquare$
*(A 7. feladat ennek a $\dim(V_X \cap V_Y) = 0$ speciális esete: $\dim(V_X + V_Y) = |X| + |Y| \iff \dim(V_X \cap V_Y) = 0$.)*
:::

---

## 8. feladat

Adott az alábbi $A$ mátrix, amely egy $p \in \mathbb{R}$ valós paramétert tartalmaz:
$$A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & p & 2 \\ 3 & 6 & 3 \end{pmatrix}$$
Határozzuk meg a mátrix rangját a $p$ paraméter függvényében.

**Megoldás.**

**A mátrix rangja a $p \in \mathbb{R}$ paraméter függvényében:**
$$\operatorname{rang}(A) = \begin{cases} \mathbf{1}, & \text{ha } p = 4, \\ \mathbf{2}, & \text{ha } p \neq 4. \end{cases}$$
*(A mátrix rangja egyetlen $p \in \mathbb{R}$ értékre sem lehet $3$.)*

**Részletes levezetés két módszerrel:**

### 1. módszer: Gauss-eliminációval (lépcsős alakra hozással)
Végezzünk elemi sorműveleteket az $A$ mátrixon (az elemi sorműveletek nem változtatják meg a mátrix rangját):
$$A = \begin{pmatrix} 1 & 2 & 1 \\ 2 & p & 2 \\ 3 & 6 & 3 \end{pmatrix} \xrightarrow{\substack{S_2 \leftarrow S_2 - 2S_1 \\ S_3 \leftarrow S_3 - 3S_1}} \begin{pmatrix} 1 & 2 & 1 \\ 0 & p - 4 & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
A kapott mátrix már lépcsős alakú, így a rangja közvetlenül leolvasható a nem nulla sorok számaként:
1. **1. eset: $p - 4 = 0 \iff p = 4$.**
   Ekkor a második sor is csupa nullává válik:
   $$\begin{pmatrix} \fbox{1} & 2 & 1 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
   Csupán **1 darab nem nulla sor** maradt, tehát $\operatorname{rang}(A) = \mathbf{1}$. *(Valóban, $p = 4$ esetén mindhárom sor az $(1, 2, 1)$ vektor többszöröse, és a 2. oszlop is az 1. oszlop kétszerese.)*
2. **2. eset: $p - 4 \neq 0 \iff p \neq 4$.**
   Ekkor a második sorban a $p - 4 \neq 0$ elem egy második vezérelemet (pivotot) ad, a harmadik sor pedig csupa nulla:
   $$\begin{pmatrix} \fbox{1} & 2 & 1 \\ 0 & \fbox{p - 4} & 0 \\ 0 & 0 & 0 \end{pmatrix}.$$
   Pontosan **2 darab nem nulla sor** van a lépcsős alakban, tehát $\operatorname{rang}(A) = \mathbf{2}$.

### 2. módszer: Aldeterminánsokkal (determinánsranggal)
- A mátrix **1. és 3. oszlopa minden $p$-re megegyezik** ($o_1 = o_3 = (1, 2, 3)^T$), és a **3. sora az 1. sor $3$-szorosa** ($s_3 = 3s_1$). Ezért a $3 \times 3$-as determináns minden $p$-re nulla: $\det A = 0$, tehát $\operatorname{rang}(A) \le 2$.
- Vizsgáljuk a $2 \times 2$-es aldeterminánsokat! Mivel a 3. sor az 1. sor $3$-szorosa és a 3. oszlop megegyezik az 1. oszloppal, minden nemtriviális $2 \times 2$-es aldetermináns a bal felső
  $$M_{33} = \begin{vmatrix} 1 & 2 \\ 2 & p \end{vmatrix} = p - 4$$
  aldetermináns számszorosa.
  - Ha $p \neq 4$, akkor $M_{33} = p - 4 \neq 0$, így van nem nulla $2 \times 2$-es aldetermináns $\implies \operatorname{rang}(A) = 2$.
  - Ha $p = 4$, akkor minden $2 \times 2$-es aldetermináns $0$, de van nem nulla $1 \times 1$-es elem ($a_{11} = 1 \neq 0$) $\implies \operatorname{rang}(A) = 1$.

::: elmelet
**Elméleti háttér és bizonyítás — a determinánsrang (aldeterminánsok és rang kapcsolata).**

Egy $A \in \mathbb{R}^{m \times n}$ mátrix egy **$k$-adrendű ($k \times k$-as) aldeterminánsán (minorán)** egy olyan $k \times k$-as részmátrix determinánsát értjük, amelyet $A$-ból $k$ darab kiválasztott sor és $k$ darab kiválasztott oszlop metszeteként kapunk.

**Tétel (Determinánsrang-tétel):** *Egy nem nulla $A \in \mathbb{R}^{m \times n}$ mátrix $\operatorname{rang}(A)$ rangja megegyezik a mátrixban található legnagyobb nem nulla aldetermináns $r$ méretével (azaz létezik nem nulla $r \times r$-es aldeterminánsa, de minden $k > r$ méretű aldeterminánsa $0$).*

**Bizonyítás:**
Legyen $\operatorname{rang}(A) = r$.
1. *Létezik nem nulla $r \times r$-es aldetermináns:*
   Mivel $A$ oszloprangja $r$, kiválasztható $A$-nak $r$ darab lineárisan független oszlopa; jelölje az ezekből alkotott $m \times r$-es részmátrixot $A'$. Mivel $A'$ oszloprangja $r$, a rangtétel szerint $A'$ sorrangja is $r$, tehát $A'$ soraiból kiválasztható $r$ darab lineárisan független sor! Az így kapott $r \times r$-es részmátrix sorai (és oszlopai) lineárisan függetlenek $\mathbb{R}^r$-ben, ezért a 2. feladat elméleti hátterében bizonyított tétel szerint a determinánsa **nem nulla**!
2. *Minden $k > r$ méretű aldetermináns $0$:*
   Bármely $k \times k$-as ($k > r$) részmátrix sorai az eredeti $A$ mátrix $k$ darab sorának leszűkítései. Mivel azonban $A$ összes sora egy $r$-dimenziós altérben fekszik, bármely $k > r$ darab sora már az egész $A$ mátrixban is lineárisan összefüggő! Egy sorokra fennálló lineáris összefüggés természetesen bármely kiválasztott $k$ darab oszlopra (koordinátára) leszűkítve is érvényben marad, így a $k \times k$-as részmátrix sorai is lineárisan összefüggők, tehát a determinánsa **$0$**. $\blacksquare$
:::

---

## 9. feladat

Tegyük fel, hogy az $A \in \mathbb{R}^{n \times k}$ és $B \in \mathbb{R}^{k \times m}$ mátrixok esetén létezik az $AB$ mátrixszorzat. Mely állítások igazak az alábbiak közül minden ilyen mátrixpárra?

(1) Ha a $B$ mátrix oszlopvektorai lineárisan összefüggők, akkor az $AB$ mátrix oszlopvektorai is lineárisan összefüggők.

(2) Ha az $A$ mátrix oszlopvektorai lineárisan összefüggők, akkor az $AB$ mátrix oszlopvektorai is lineárisan összefüggők.

(3) Az $AB$ mátrix rangja nem nagyobb, mint az $A$ mátrix rangja.

(4) Az $AB$ mátrix rangja nem nagyobb, mint a $B$ mátrix rangja.

**Megoldás.**

Az állítások közül minden ilyen mátrixpárra **igazak: az (1), a (3) és a (4)**.
A **(2) állítás hamis** (nem igaz minden mátrixpárra).

Vizsgáljuk meg és bizonyítsuk (illetve cáfoljuk) mind a négy állítást részletesen!
*(Hasznos jelölés: ha egy $M$ mátrix oszlopai $m_1, \dots, m_p$, akkor az oszlopok $\sum_{j=1}^p c_j m_j$ lineáris kombinációja éppen az $M\mathbf{c}$ mátrix-vektor szorzat! Így az $M$ mátrix oszlopai pontosan akkor lineárisan összefüggők, ha létezik $\mathbf{c} \neq \mathbf{0}$ nem nulla oszlopvektor, amelyre $M\mathbf{c} = \mathbf{0}$.)*

---

### (1) IGAZ: Ha $B$ oszlopai összefüggők, akkor $AB$ oszlopai is összefüggők
**Bizonyítás.**
Jelölje $b_1, b_2, \dots, b_m \in \mathbb{R}^k$ a $B$ mátrix oszlopvektorait. A mátrixszorzás szabálya szerint az $AB \in \mathbb{R}^{n \times m}$ szorzatmátrix $j$-edik oszlopvektora éppen az $A b_j \in \mathbb{R}^n$ vektor ($j = 1, \dots, m$).
- Mivel $B$ oszlopvektorai lineárisan összefüggők, léteznek olyan $c_1, c_2, \dots, c_m \in \mathbb{R}$ skalárok, amelyek **nem mind nullák** ($\mathbf{c} = (c_1, \dots, c_m)^T \neq \mathbf{0}$), és amelyekre:
  $$c_1 b_1 + c_2 b_2 + \dots + c_m b_m = \mathbf{0} \quad \Longleftrightarrow \quad B\mathbf{c} = \mathbf{0}.$$
- Képezzük most az $AB$ mátrix oszlopvektorainak ($A b_1, \dots, A b_m$) lineáris kombinációját **pontosan ugyanezekkel** a nem mind nulla $c_1, \dots, c_m$ együtthatókkal, és használjuk a mátrixszorzás disztributivitását és asszociativitását:
  $$c_1 (A b_1) + c_2 (A b_2) + \dots + c_m (A b_m) = A(c_1 b_1 + c_2 b_2 + \dots + c_m b_m) = A(B\mathbf{c}) = A \cdot \mathbf{0} = \mathbf{0}.$$
Mivel $c_1, \dots, c_m$ nem mind nullák, ez egy nemtriviális nullakombináció az $AB$ mátrix oszlopvektorai között, tehát **$AB$ oszlopvektorai is lineárisan összefüggők**. $\blacksquare$

---

### (2) HAMIS: Abból, hogy $A$ oszlopai összefüggők, NEM következik, hogy $AB$ oszlopai is összefüggők
**Indoklás és ellenpéldák.**
Miért lehet hamis a (2) állítás? Azért, mert a $B$ mátrixnak lehet kevesebb oszlopa ($m < k$), mint amennyi oszlopa $A$-nak van, és a $B$-vel való jobbról szorzás „kiválogathatja” az $A$ mátrixnak csak a lineárisan független oszlopait, miközben az összefüggőséget okozó felesleges oszlopokat $0$-val szorozza meg!

- **1. ellenpélda ($1 \times 2$-es és $2 \times 1$-es mátrixokkal):**
  Legyen $n = 1, k = 2, m = 1$, és:
  $$A = \begin{pmatrix} 1 & 0 \end{pmatrix} \in \mathbb{R}^{1 \times 2}, \qquad B = \begin{pmatrix} 1 \\ 0 \end{pmatrix} \in \mathbb{R}^{2 \times 1}.$$
  - Az $A$ mátrix két oszlopa $(1)$ és $(0)$: tartalmazza a nullvektort (és két vektor az $1$-dimenziós $\mathbb{R}^1$-ben), tehát $A$ oszlopai **lineárisan összefüggők**.
  - A szorzat viszont: $AB = \begin{pmatrix} 1 & 0 \end{pmatrix} \begin{pmatrix} 1 \\ 0 \end{pmatrix} = (1) \in \mathbb{R}^{1 \times 1}$, amelynek egyetlen oszlopa az $(1) \neq (0)$ vektor, ami önmagában **lineárisan független**!

- **2. ellenpélda ($2 \times 3$-as és $3 \times 2$-es mátrixokkal):**
  Legyen $n = 2, k = 3, m = 2$, és:
  $$A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} \in \mathbb{R}^{2 \times 3}, \qquad B = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 0 & 0 \end{pmatrix} \in \mathbb{R}^{3 \times 2}.$$
  - $A$-nak $3$ oszlopa van $\mathbb{R}^2$-ben (ráadásul a 3. oszlopa nullvektor), így $A$ oszlopai **lineárisan összefüggők**.
  - A szorzat: $AB = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} = I_2$, amelynek két oszlopa a standard bázis $\mathbb{R}^2$-ben, tehát **lineárisan függetlenek**!

---

### (3) IGAZ: $\operatorname{rang}(AB) \le \operatorname{rang}(A)$
**Bizonyítás.**
Jelölje $a_1, a_2, \dots, a_k \in \mathbb{R}^n$ az $A$ mátrix oszlopvektorait, a $B$ mátrix elemeit pedig $b_{\ell j}$ ($1 \le \ell \le k,\ 1 \le j \le m$).
A mátrixszorzás definíciója szerint az $AB$ szorzatmátrix $j$-edik oszlopvektora:
$$(AB)_j = A b_j = b_{1j} a_1 + b_{2j} a_2 + \dots + b_{kj} a_k = \sum_{\ell=1}^k b_{\ell j} a_\ell \qquad (j = 1, 2, \dots, m).$$
Ez a képlet azt mutatja, hogy **az $AB$ mátrix minden egyes oszlopvektora az $A$ mátrix oszlopvektorainak lineáris kombinációja**!
Következésképpen az $AB$ oszlopai által kifeszített altér (az $AB$ oszloptere) részhalmaza (részaltere) az $A$ oszlopterének:
$$\operatorname{span}\big((AB)_1, \dots, (AB)_m\big) \subseteq \operatorname{span}(a_1, \dots, a_k).$$
Mivel egy altér részalterének dimenziója nem haladhatja meg a tartalmazó altér dimenzióját, és az oszloptér dimenziója a rangtétel szerint a mátrix rangja:
$$\operatorname{rang}(AB) = \dim\operatorname{span}\big((AB)_1, \dots, (AB)_m\big) \le \dim\operatorname{span}(a_1, \dots, a_k) = \operatorname{rang}(A). \quad \blacksquare$$

---

### (4) IGAZ: $\operatorname{rang}(AB) \le \operatorname{rang}(B)$
**1. bizonyítás (a sorterek tartalmazásával):**
Jelölje $s'_1, s'_2, \dots, s'_k \in \mathbb{R}^{1 \times m}$ a $B$ mátrix sorvektorait. A mátrixszorzás definíciója szerint az $AB$ szorzatmátrix $i$-edik sorvektora:
$$(AB)_{i,:} = a_{i1} s'_1 + a_{i2} s'_2 + \dots + a_{ik} s'_k = \sum_{\ell=1}^k a_{i\ell} s'_\ell \qquad (i = 1, 2, \dots, n).$$
Vagyis **az $AB$ mátrix minden egyes sorvektora a $B$ mátrix sorvektorainak lineáris kombinációja**!
Ezért az $AB$ sortere részaltere a $B$ sortérének:
$$\operatorname{span}\big((AB)_{1,:}, \dots, (AB)_{n,:}\big) \subseteq \operatorname{span}(s'_1, \dots, s'_k).$$
A dimenziókra áttérve, a rangtétel ($\operatorname{rang} = \operatorname{rang}_{\text{sor}}$) alapján:
$$\operatorname{rang}(AB) \le \operatorname{rang}(B). \quad \blacksquare$$

**2. bizonyítás (transzponálással a (3) pontra visszavezetve):**
Bármely $M$ mátrixra a sor- és oszloprang egyenlősége miatt $\operatorname{rang}(M^T) = \operatorname{rang}(M)$. Alkalmazzuk a már bizonyított (3) pontot a $(AB)^T = B^T A^T$ szorzatra (ahol $B^T$ játssza az első tényező szerepét!):
$$\operatorname{rang}(AB) = \operatorname{rang}\big((AB)^T\big) = \operatorname{rang}(B^T A^T) \le \operatorname{rang}(B^T) = \operatorname{rang}(B). \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — a rang-nullitás tétel és a Sylvester-féle rangegyenlőtlenség.**

Egy $M \in \mathbb{R}^{n \times m}$ mátrix **magterén (nullterén)** az $\operatorname{Ker}(M) = \{\mathbf{x} \in \mathbb{R}^m \mid M\mathbf{x} = \mathbf{0}\}$ alteret, **képterén (oszlopterén)** pedig az $\operatorname{Im}(M) = \{M\mathbf{x} \mid \mathbf{x} \in \mathbb{R}^m\} = \operatorname{span}(m_1, \dots, m_m)$ alteret értjük.

**1. Tétel (Rang-nullitás tétel / Dimenziótétel mátrixokra):** *Bármely $M \in \mathbb{R}^{n \times m}$ mátrixra:*
$$\operatorname{rang}(M) + \dim\operatorname{Ker}(M) = m \qquad (\text{az oszlopok száma}).$$
*Bizonyítás:* Hozzuk az $M$ mátrixot redukált lépcsős alakra! Ha $\operatorname{rang}(M) = r$, akkor a lépcsős alakban $r$ darab vezérelemes (kötött) ismeretlen és $m - r$ darab **szabad ismeretlen** van. Ha a szabad ismeretleneknek egyenként az $(1, 0, \dots, 0), (0, 1, \dots, 0), \dots, (0, \dots, 0, 1)$ értékeket adjuk, a kötött ismeretlenek egyértelműen meghatározódnak, és $m - r$ darab lineárisan független megoldásvektort kapunk, amelyek bázist alkotnak az $M\mathbf{x} = \mathbf{0}$ megoldásterében ($\operatorname{Ker}(M)$-ben). Így $\dim\operatorname{Ker}(M) = m - r = m - \operatorname{rang}(M)$. $\blacksquare$

**2. Tétel (Sylvester-féle rangegyenlőtlenség):** *Ha $A \in \mathbb{R}^{n \times k}$ és $B \in \mathbb{R}^{k \times m}$, akkor:*
$$\operatorname{rang}(A) + \operatorname{rang}(B) - k \le \operatorname{rang}(AB) \le \min\big(\operatorname{rang}(A), \operatorname{rang}(B)\big).$$
*Bizonyítás az alsó becslésre:* Tekintsük az $A$ mátrix által definiált leképezés leszűkítését a $B$ képterére ($W = \operatorname{Im}(B) \le \mathbb{R}^k$, amelynek dimenziója $\dim W = \operatorname{rang}(B)$). Ennek a leszűkített $A|_W \colon W \to \mathbb{R}^n$ leképezésnek a képtere éppen $A(\operatorname{Im}(B)) = \operatorname{Im}(AB)$ (dimenziója $\operatorname{rang}(AB)$), a magtere pedig $W \cap \operatorname{Ker}(A) = \operatorname{Im}(B) \cap \operatorname{Ker}(A)$. A dimenziótétel szerint:
$$\operatorname{rang}(B) = \dim W = \operatorname{rang}(AB) + \dim\big(\operatorname{Im}(B) \cap \operatorname{Ker}(A)\big) \le \operatorname{rang}(AB) + \dim\operatorname{Ker}(A).$$
Mivel $\dim\operatorname{Ker}(A) = k - \operatorname{rang}(A)$, átrendezve kapjuk: $\operatorname{rang}(AB) \ge \operatorname{rang}(A) + \operatorname{rang}(B) - k$. $\blacksquare$
*(Következmény: ha $A$ vagy $B$ invertálható négyzetes mátrix, akkor vele szorozva a másik mátrix rangja **nem változik**!)*
:::

---

## 10. feladat

Legyen $A \in \mathbb{R}^{n \times n}$ egy négyzetes mátrix. Mely állítások ekvivalensek azzal a feltétellel, hogy az $A$ mátrix oszlopvektorai lineárisan függetlenek?

(1) Az $Ax = 0$ homogén lineáris egyenletrendszernek csak a triviális megoldása létezik.

(2) Bármely $b \in \mathbb{R}^n$ vektor esetén az $Ax = b$ inhomogén lineáris egyenletrendszernek pontosan egy megoldása van.

(3) Az $A$ mátrix sorvektorai lineárisan összefüggők.

(4) $\det(A) = 0$.

**Megoldás.**

Az alapfeltétellel (miszerint az $A \in \mathbb{R}^{n \times n}$ mátrix oszlopvektorai lineárisan függetlenek) az **(1) és a (2) állítások ekvivalensek**.
A **(3) és a (4) állítások NEM ekvivalensek** vele (sőt, mindkettő pontosan az alapfeltétel **tagadásával** ekvivalens!).

### Részletes indoklás pontonként

Jelölje $o_1, o_2, \dots, o_n \in \mathbb{R}^n$ az $A \in \mathbb{R}^{n \times n}$ négyzetes mátrix oszlopvektorait, $x = (x_1, \dots, x_n)^T \in \mathbb{R}^n$ pedig az ismeretlenek oszlopvektorát. Ekkor a mátrix-vektor szorzat:
$$Ax = x_1 o_1 + x_2 o_2 + \dots + x_n o_n.$$

1. **Az (1) állítás EKVIVALENS az alapfeltétellel.**
   - *Bizonyítás:* Írjuk fel az $Ax = 0$ homogén egyenletrendszert az oszlopvektorokkal:
     $$Ax = 0 \iff x_1 o_1 + x_2 o_2 + \dots + x_n o_n = 0.$$
     A lineáris függetlenség definíciója szó szerint az, hogy az $x_1 o_1 + \dots + x_n o_n = 0$ egyenlőség csak az $x_1 = x_2 = \dots = x_n = 0$ (azaz $x = 0$ triviális) esetben teljesül! Tehát az oszlopok lineáris függetlensége és az (1) állítás definíció szerint ugyanazt jelenti.

2. **A (2) állítás EKVIVALENS az alapfeltétellel.**
   - *Bizonyítás ($\text{Alapfeltétel} \implies (2)$):* Ha az $n$ darab $o_1, \dots, o_n \in \mathbb{R}^n$ oszlopvektor lineárisan független az $n$-dimenziós $\mathbb{R}^n$ térben, akkor $\operatorname{rang}(A) = n$, és az oszlopvektorok **bázist** alkotnak $\mathbb{R}^n$-ben. A bázis tulajdonsága szerint bármely $b \in \mathbb{R}^n$ vektor **pontosan egyféleképpen** írható fel az $o_1, \dots, o_n$ bázisvektorok lineáris kombinációjaként:
     $$b = x_1 o_1 + \dots + x_n o_n = Ax,$$
     vagyis az $Ax = b$ egyenletrendszernek minden $b \in \mathbb{R}^n$-re pontosan egy megoldása van.
   - *Bizonyítás ($(2) \implies \text{Alapfeltétel}$):* Ha minden $b \in \mathbb{R}^n$ vektorra pontosan egy megoldása van az $Ax = b$ rendszernek, akkor speciálisan a $b = 0$ nullvektorra is pontosan egy megoldása van az $Ax = 0$ rendszernek. Mivel $x = 0$ mindig megoldása a homogén rendszernek ($A \cdot 0 = 0$), ez az egyetlen megoldás csak a triviális $x = 0$ megoldás lehet, ami az (1) pont szerint ekvivalens az oszlopok lineáris függetlenségével.

3. **A (3) állítás NEM EKVIVALENS (az alapfeltétel tagadása).**
   - *Indoklás:* A Frobenius-féle rangtétel szerint bármely mátrix sorrangja megegyezik az oszloprangjával:
     $$\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}_{\text{oszlop}}(A).$$
     Az $n$ darab oszlopvektor pontosan akkor lineárisan független, ha $\operatorname{rang}_{\text{oszlop}}(A) = n$. Ekkor azonban $\operatorname{rang}_{\text{sor}}(A) = n$ is teljesül, ami azt jelenti, hogy az $A$ mátrix $n$ darab sorvektora is **lineárisan független**!
     A sorvektorok pontosan akkor lineárisan összefüggők, ha $\operatorname{rang}(A) < n$, vagyis amikor az oszlopvektorok is lineárisan **összefüggők**.

4. **A (4) állítás NEM EKVIVALENS (az alapfeltétel tagadása).**
   - *Indoklás:* A 2. feladat elméleti hátterében bizonyított tétel szerint egy $n \times n$-es négyzetes mátrix oszlopvektorai pontosan akkor lineárisan függetlenek, ha **$\det(A) \neq 0$**. A $\det(A) = 0$ egyenlőség pontosan akkor áll fenn, ha az oszlopvektorok lineárisan **összefüggők**.

::: elmelet
**Elméleti háttér és bizonyítás — az invertálható mátrixok főtétele (a lineáris algebra nagy ekvivalenciatétele).**

**Tétel (Az invertálhatóság főtétele):** *Egy $A \in \mathbb{R}^{n \times n}$ négyzetes mátrixra az alábbi állítások mind ekvivalensek egymással:*
1. $A$ oszlopvektorai lineárisan függetlenek;
2. Az $A\mathbf{x} = \mathbf{0}$ homogén egyenletrendszernek csak a triviális $\mathbf{x} = \mathbf{0}$ megoldása van ($\operatorname{Ker}(A) = \{\mathbf{0}\}$);
3. $\operatorname{rang}(A) = n$ (és $A$ redukált lépcsős alakja az $I_n$ egységmátrix);
4. $\det A \neq 0$;
5. $A$ invertálható (létezik olyan $A^{-1} \in \mathbb{R}^{n \times n}$, hogy $A A^{-1} = A^{-1} A = I_n$);
6. Minden $\mathbf{b} \in \mathbb{R}^n$ vektorra az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek pontosan egy megoldása van ($\mathbf{x} = A^{-1}\mathbf{b}$);
7. Minden $\mathbf{b} \in \mathbb{R}^n$ vektorra az $A\mathbf{x} = \mathbf{b}$ egyenletrendszernek van megoldása ($A$ oszlopai kifeszítik $\mathbb{R}^n$-t: $\operatorname{Im}(A) = \mathbb{R}^n$);
8. $A$ oszlopvektorai bázist alkotnak $\mathbb{R}^n$-ben;
9. $A$ sorvektorai lineárisan függetlenek (és bázist alkotnak $\mathbb{R}^{1 \times n}$-ben);
10. $A^T$ invertálható.

**A teljes körimpikáció rövid, zárt bizonyítása:**
- $(1) \iff (2)$: Definíció szerint $\sum x_j o_j = \mathbf{0} \iff A\mathbf{x} = \mathbf{0}$.
- $(2) \implies (3)$: Ha $\operatorname{rang}(A) = r < n$ lenne, a Gauss-eliminációban $n - r \ge 1$ szabad változó maradna, így végtelen sok nemtriviális megoldás lenne. Tehát $r = n$, és az $n$ darab vezéregyes miatt a redukált lépcsős alak csak $I_n$ lehet.
- $(3) \implies (4)$: Mivel $A$ elemi sorműveletekkel $I_n$-be vihető ($E_k \cdots E_1 A = I_n$), és $\det I_n = 1 \neq 0$, azért $\det A = (\det E_1 \cdots \det E_k)^{-1} \neq 0$.
- $(4) \implies (5)$: Ha $\det A \neq 0$, a 8. feladatsorban bizonyított adjungált képlet ($A^{-1} = \frac{1}{\det A}\operatorname{adj} A$) explicit megadja a kétoldali inverzet.
- $(5) \implies (6)$: Ha létezik $A^{-1}$, akkor $A\mathbf{x} = \mathbf{b}$ balról $A^{-1}$-gyel szorozva egyértelművé teszi a megoldást ($\mathbf{x} = A^{-1}\mathbf{b}$), és behelyettesítve $A(A^{-1}\mathbf{b}) = (AA^{-1})\mathbf{b} = \mathbf{b}$ valóban megoldás.
- $(6) \implies (7)$: Triviális (ha pontosan egy megoldás van, akkor létezik megoldás).
- $(7) \implies (2)$: A rang-nullitás tétel szerint $\dim\operatorname{Im}(A) + \dim\operatorname{Ker}(A) = n$. A (7) feltétel szerint $\operatorname{Im}(A) = \mathbb{R}^n$, így $\dim\operatorname{Im}(A) = n$, tehát $\dim\operatorname{Ker}(A) = n - n = 0 \implies \operatorname{Ker}(A) = \{\mathbf{0}\}$.
- $(1) \& (7) \iff (8)$: Bázis definíciója (lineárisan független generátorrendszer).
- $(3) \iff (9)$ és $(4) \iff (10)$: A Frobenius-féle rangtételből ($\operatorname{rang}_{\text{sor}}(A) = \operatorname{rang}(A) = n$) és a $\det(A^T) = \det A \neq 0$ azonosságból következik. $\blacksquare$
:::
