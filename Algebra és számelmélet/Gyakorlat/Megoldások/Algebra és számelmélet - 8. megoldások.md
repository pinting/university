# Algebra és számelmélet – 8. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Jelölések:** Az $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ mátrix $a_{ij}$ eleméhez tartozó **aldetermináns** $M_{ij}$ (az $i$-edik sor és a $j$-edik oszlop elhagyásával kapott $(n-1) \times (n-1)$-es determináns), az **előjeles aldetermináns (kofaktor)** pedig $A^*_{ij} = (-1)^{i+j}M_{ij}$. Az $n \times n$-es egységmátrixot $I$ (vagy $I_n$, a jegyzetben néhol $E$) jelöli.
- **Elemi sorműveletek és a determináns:**
  1. Két sor (vagy két oszlop) felcserélése a determináns előjelét megváltoztatja ($\det \mapsto -\det$).
  2. Egy sor (vagy oszlop) $c$-vel való megszorzása a determinánst $c$-szeresére változtatja ($\det \mapsto c \cdot \det$).
  3. Egy sorhoz (vagy oszlophoz) egy másik sor (oszlop) többszörösét hozzáadva a determináns nem változik.
- **Determinánsok szorzástétele (Cauchy–Binet):** $\det(AB) = \det A \cdot \det B$. Következmények: $\det(A^k) = (\det A)^k$, invertálható $A$ esetén $\det(A^{-1}) = \frac{1}{\det A}$, továbbá $\det(A^T) = \det A$.
- **Kifejtési és ferde kifejtési tétel (Laplace):** Tetszőleges $i, k \in \{1, \dots, n\}$ sorindexekre:
  $$\sum_{j=1}^n a_{ij} A^*_{kj} = \delta_{ik} \det A = \begin{cases} \det A, & \text{ha } i = k \text{ (kifejtési tétel)}, \\ 0, & \text{ha } i \neq k \text{ (ferde kifejtési tétel)}. \end{cases}$$
- **Adjungált mátrix és az inverz képlete:** Az **adjungált mátrix** az előjeles aldeterminánsok mátrixának **transzponáltja**, azaz $(\operatorname{adj} A)_{ij} = A^*_{ji} = (-1)^{i+j} M_{ji}$. Ha $\det A \neq 0$, akkor $A$ invertálható, és:
  $$A^{-1} = \frac{1}{\det A} \operatorname{adj} A, \qquad \text{azaz} \qquad (A^{-1})_{ij} = \frac{A^*_{ji}}{\det A} = \frac{(-1)^{i+j} M_{ji}}{\det A}.$$
- **Cramer-szabály:** Ha az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszerben $A \in \mathbb{R}^{n \times n}$ és $\det A \neq 0$, akkor a rendszernek pontosan egy megoldása van, és az $i$-edik ismeretlen:
  $$x_i = \frac{\det A_i}{\det A} \qquad (i = 1, 2, \dots, n),$$
  ahol $A_i$ az $A$ mátrixból az $i$-edik oszlopnak a jobb oldali $\mathbf{b}$ vektorra történő kicserélésével kapott mátrix.

---

## 1. feladat

Az $((a_{ij}))$ négyszer négyes mátrix determinánsának kiszámításakor mi lesz az alábbi tagok előjele: $a_{14}a_{23}a_{32}a_{41}$, $a_{12}a_{21}a_{34}a_{43}$, $a_{23}a_{41}a_{12}a_{34}$?

**Megoldás.**

A determináns Leibniz-féle definíciója szerint egy $4 \times 4$-es mátrix determinánsa $4! = 24$ tag előjeles összege:
$$\det A = \sum_{\pi \in S_4} \operatorname{sgn}(\pi)\, a_{1\pi(1)} a_{2\pi(2)} a_{3\pi(3)} a_{4\pi(4)}.$$
Egy szorzat előjelének meghatározásához a tényezőket először a **sorindexek (első indexek) szerint növekvő ($1, 2, 3, 4$) sorrendbe** rendezzük. Ekkor az **oszlopindexek (második indexek)** kijelölnek egy $\pi = (\pi(1), \pi(2), \pi(3), \pi(4)) \in S_4$ permutációt, és a tag előjele $\operatorname{sgn}(\pi) = (-1)^{I(\pi)}$, ahol $I(\pi)$ az inverziók száma.

1. **Első tag: $a_{14}a_{23}a_{32}a_{41}$**
   - A sorindexek ($1, 2, 3, 4$) már növekvő sorrendben állnak.
   - Az oszlopindexek permutációja: $\pi_1 = (4, 3, 2, 1)$.
   - *Inverziók számolása:* Ez a $4$ elemű „hátulról előre” permutáció, amelyben minden számpár inverziót alkot: $(4,3), (4,2), (4,1), (3,2), (3,1), (2,1)$, így $I(\pi_1) = 3 + 2 + 1 + 0 = \binom{4}{2} = 6$.
   - *Ciklusfelbontással:* $\pi_1 = (1\,4)(2\,3)$, két diszjunkt transzpozíció szorzata.
   - **Előjel:** $\operatorname{sgn}(\pi_1) = (-1)^6 = \mathbf{+}$ (pozitív).

2. **Második tag: $a_{12}a_{21}a_{34}a_{43}$**
   - A sorindexek ($1, 2, 3, 4$) már növekvő sorrendben állnak.
   - Az oszlopindexek permutációja: $\pi_2 = (2, 1, 4, 3)$.
   - *Inverziók számolása:* A $2$ után kisebb az $1$ ($1$ db), az $1$ után nincs kisebb ($0$ db), a $4$ után kisebb a $3$ ($1$ db), a $3$ után nincs kisebb ($0$ db). Az inverziók: $(2,1)$ és $(4,3)$, tehát $I(\pi_2) = 1 + 0 + 1 + 0 = 2$.
   - *Ciklusfelbontással:* $\pi_2 = (1\,2)(3\,4)$, két diszjunkt transzpozíció szorzata.
   - **Előjel:** $\operatorname{sgn}(\pi_2) = (-1)^2 = \mathbf{+}$ (pozitív).

3. **Harmadik tag: $a_{23}a_{41}a_{12}a_{34}$**
   - *1. lépés (rendezés sorindex szerint):* Mivel a valós (vagy komplex) számok szorzása kommutatív, a tényezők sorrendje a szorzat értékét nem befolyásolja. Rendezzük a tényezőket a sorindexek szerint növekvő sorrendbe:
     $$a_{23}a_{41}a_{12}a_{34} = a_{12}a_{23}a_{34}a_{41}.$$
   - *2. lépés (oszlopindexek permutációja):* $\pi_3 = (2, 3, 4, 1)$.
   - *Inverziók számolása:* A $2$, a $3$ és a $4$ is megelőzi a végén álló $1$-est, így az inverziók: $(2,1)$, $(3,1)$ és $(4,1)$, összesen $I(\pi_3) = 1 + 1 + 1 + 0 = 3$.
   - *Ciklusfelbontással:* $1 \mapsto 2 \mapsto 3 \mapsto 4 \mapsto 1$, azaz $\pi_3 = (1\,2\,3\,4)$ egyetlen $4$-ciklus, amely $4 - 1 = 3$ transzpozícióra bomlik.
   - **Előjel:** $\operatorname{sgn}(\pi_3) = (-1)^3 = \mathbf{-}$ (negatív).

::: elmelet
**Elméleti háttér és bizonyítás — a Leibniz-definíció szimmetrikus alakja.**

**Tétel:** *Ha a determináns egy tagjának tényezőit tetszőleges sorrendben, $a_{\sigma(1)\tau(1)} a_{\sigma(2)\tau(2)} \cdots a_{\sigma(n)\tau(n)}$ alakban írjuk fel (ahol $\sigma \in S_n$ a sorindexek, $\tau \in S_n$ az oszlopindexek permutációja), akkor ennek a tagnak az előjele a determinánsban:*
$$\operatorname{sgn}(\sigma) \cdot \operatorname{sgn}(\tau) = (-1)^{I(\sigma) + I(\tau)}.$$

**Bizonyítás:**
Rendezzük át a szorzat tényezőit úgy, hogy a sorindexek az $1, 2, \dots, n$ természetes sorrendben álljanak! Ha egy tényezőben a sorindex $i = \sigma(k)$, akkor $k = \sigma^{-1}(i)$, tehát ugyanezen tényező oszlopindexe $\tau(k) = \tau(\sigma^{-1}(i)) = (\tau \circ \sigma^{-1})(i)$.
Így a sorindexek szerint rendezett alak:
$$a_{\sigma(1)\tau(1)} \cdots a_{\sigma(n)\tau(n)} = a_{1, (\tau\circ\sigma^{-1})(1)} a_{2, (\tau\circ\sigma^{-1})(2)} \cdots a_{n, (\tau\circ\sigma^{-1})(n)}.$$
A Leibniz-definíció szerint ennek a tagnak az előjele:
$$\operatorname{sgn}(\tau \circ \sigma^{-1}) = \operatorname{sgn}(\tau) \cdot \operatorname{sgn}(\sigma^{-1}) = \operatorname{sgn}(\sigma) \cdot \operatorname{sgn}(\tau),$$
ahol felhasználtuk az előjel multiplikativitását és a $\operatorname{sgn}(\sigma^{-1}) = \operatorname{sgn}(\sigma)$ azonosságot. $\blacksquare$

*(Ellenőrzés a 3. tagra, $a_{23}a_{41}a_{12}a_{34}$-re átrendezés nélkül: itt a sorindexek permutációja $\sigma = (2, 4, 1, 3)$, amelynek $I(\sigma) = 3$ inverziója van; az oszlopindexek permutációja $\tau = (3, 1, 2, 4)$, amelynek $I(\tau) = 2$ inverziója van. Az előjel $(-1)^{3+2} = (-1)^5 = -1$, pontosan ugyanaz!)*
:::

---

## 2. feladat

Az $5 \times 5$-ös $((a_{ij}))$ determináns harmadik és ötödik oszlopa egyenlő. Az $a_{15}a_{21}a_{33}a_{44}a_{52}$ tagot melyik tag ejti ki biztosan?

**Megoldás.**

**A keresett tag az $a_{13}a_{21}a_{35}a_{44}a_{52}$** (amely a determinánsban negatív előjellel szerepel, míg az eredeti tag pozitív előjelű).

**Részletes levezetés és indoklás:**

1. **Hogyan találjuk meg a kiejtő párt?**
   A megadott $T = a_{15}a_{21}a_{33}a_{44}a_{52}$ szorzatban a sorindexek már növekvő ($1, 2, 3, 4, 5$) sorrendben állnak, az oszlopindexek pedig a
   $$\pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 5 & 1 & 3 & 4 & 2 \end{pmatrix}$$
   permutációt alkotják.
   Mivel a mátrix **3. és 5. oszlopa egyenlő**, minden $i \in \{1, 2, 3, 4, 5\}$ sorindexre igaz, hogy $a_{i3} = a_{i5}$.
   A $T$ szorzatban az $5$-ös oszlopindex az 1. sorban ($a_{15}$), a $3$-as oszlopindex pedig a 3. sorban ($a_{33}$) szerepel. Cseréljük fel ezt a két oszlopindexet ($3 \leftrightarrow 5$), a többi sorban pedig hagyjuk változatlanul az oszlopindexeket! Így a
   $$\pi' = (3\,5) \circ \pi = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 3 & 1 & 5 & 4 & 2 \end{pmatrix}$$
   permutációhoz tartozó
   $$T' = a_{13}a_{21}a_{35}a_{44}a_{52}$$
   szorzatot kapjuk.

2. **Miért egyenlő a két szorzat értéke?**
   A 3. és 5. oszlop egyenlősége miatt az 1. sorban $a_{13} = a_{15}$, a 3. sorban pedig $a_{35} = a_{33}$. A másik három tényező ($a_{21}, a_{44}, a_{52}$) mindkét szorzatban szó szerint ugyanaz. Ezért:
   $$T' = a_{13}a_{21}a_{35}a_{44}a_{52} = a_{15}a_{21}a_{33}a_{44}a_{52} = T.$$

3. **Miért ellentétes a két tag előjele a determinánsban?**
   Mivel $\pi'$ a $\pi$ permutációból egyetlen elemcserével (a $(3\,5)$ transzpozícióval) keletkezik, a paritástétel szerint előjelük biztosan ellentétes: $\operatorname{sgn}(\pi') = -\operatorname{sgn}(\pi)$.
   Számoljuk ki konkrétan is az inverziókat:
   - $\pi = (5, 1, 3, 4, 2)$ inverziói: $(5,1), (5,3), (5,4), (5,2), (3,2), (4,2)$ $\longrightarrow$ $I(\pi) = 4 + 0 + 1 + 1 + 0 = 6$ (páros, előjele **$+1$**).
   - $\pi' = (3, 1, 5, 4, 2)$ inverziói: $(3,1), (3,2), (5,4), (5,2), (4,2)$ $\longrightarrow$ $I(\pi') = 2 + 0 + 2 + 1 + 0 = 5$ (páratlan, előjele **$-1$**).

   A determináns Leibniz-összegében ez a két tag tehát $+a_{15}a_{21}a_{33}a_{44}a_{52} - a_{13}a_{21}a_{35}a_{44}a_{52} = 0$ alakban szerepel, és biztosan kiejti egymást.

::: elmelet
**Elméleti háttér és bizonyítás — a determináns alternáló tulajdonsága a Leibniz-definícióból.**

**Tétel:** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix két oszlopa (vagy két sora) megegyezik, akkor $\det A = 0$.*

**Bizonyítás (involúciós párba állítással):**
Tegyük fel, hogy az $A$ mátrix $p$-edik és $q$-adik oszlopa egyenlő ($1 \le p < q \le n$), azaz minden $i \in \{1, \dots, n\}$-re $a_{ip} = a_{iq}$.
Legyen $\tau = (p\,q) \in S_n$ a $p$-t és $q$-t felcserélő transzpozíció.
Tekintsük a $\Phi \colon S_n \to S_n$, $\Phi(\pi) = \tau \circ \pi$ leképezést:
1. $\Phi$ önmagának inverze (involúció), mert $\Phi(\Phi(\pi)) = \tau \circ (\tau \circ \pi) = \tau^2 \circ \pi = \pi$.
2. $\Phi$-nek nincs fixpontja ($\tau \circ \pi \neq \pi$ minden $\pi$-re).
3. Mivel $\tau$ transzpozíció, $\operatorname{sgn}(\tau \circ \pi) = -\operatorname{sgn}(\pi)$.

Ezért az $S_n$ csoport $n!$ eleme $\frac{n!}{2}$ darab kételemű $\{\pi, \tau \circ \pi\}$ párra bomlik, ahol minden párban az egyik permutáció páros ($A_n$-beli), a másik páratlan!
Bármely $\{\pi, \pi'\}$ párra (ahol $\pi' = \tau \circ \pi$), ha $r = \pi^{-1}(p)$ és $s = \pi^{-1}(q)$, akkor $\pi'(r) = q$, $\pi'(s) = p$, minden más $i \neq r, s$ indexre pedig $\pi'(i) = \pi(i)$.
Mivel $a_{rp} = a_{rq}$ és $a_{sq} = a_{sp}$, a két permutációhoz tartozó szorzat egyenlő, az előjelük viszont ellentétes:
$$\operatorname{sgn}(\pi) \prod_{i=1}^n a_{i\pi(i)} + \operatorname{sgn}(\pi') \prod_{i=1}^n a_{i\pi'(i)} = \operatorname{sgn}(\pi) \left( \prod_{i=1}^n a_{i\pi(i)} - \prod_{i=1}^n a_{i\pi(i)} \right) = 0.$$
Mivel az $n!$ tag páronként $0$-t ad összegül, a teljes összeg is $\det A = 0$. $\blacksquare$
:::

---

## 3. feladat

Egy $n \times n$-es $A$ mátrix determinánsa 5. Mennyi lesz annak a mátrixnak a determinánsa, amelyet úgy kapunk, hogy az $A$ mátrix első két sorát felcseréljük, majd egy harmadik sorát megszorozzuk 3-mal?

**Megoldás.**

**Az új mátrix determinánsa $-15$.**

**Részletes levezetés:**
Követjük a két elemi sorművelet hatását lépésről lépésre (a feladat megfogalmazása $n \ge 3$-at feltételez):
1. **1. lépés (az első két sor felcserélése, $S_1 \leftrightarrow S_2$):**
   Jelölje a kapott mátrixot $A_1$. Két sor felcserélése a determináns előjelét az ellentettjére változtatja:
   $$\det A_1 = -\det A = -5.$$
2. **2. lépés (egy harmadik sor megszorzása $3$-mal, $S_k \leftarrow 3S_k$):**
   Jelölje a kapott mátrixot $A_2$. A determináns soronkénti homogenitása miatt egyetlen sor $3$-mal való megszorzása a determináns értékét $3$-szorosára változtatja (teljesen mindegy, hogy melyik sort szorozzuk meg $3$-mal!):
   $$\det A_2 = 3 \cdot \det A_1 = 3 \cdot (-5) = \mathbf{-15}.$$

::: elmelet
**Elméleti háttér és bizonyítás — elemi sorműveletek és elemi mátrixok.**

Minden elemi sorművelet felírható úgy, hogy az $A$ mátrixot **balról megszorozzuk egy megfelelő $E$ elemi mátrixszal** (amelyet az $I_n$ egységmátrixból kapunk ugyanazzal az elemi sorművelettel):

| Elemi sorművelet | Elemi mátrix ($E$) | $\det E$ | Hatás: $\det(EA) = \det E \cdot \det A$ |
|:--|:--|:--:|:--|
| $i$-edik és $j$-edik sor cseréje ($S_i \leftrightarrow S_j$) | $P_{ij}$ (transzpozíciós permutációmátrix) | $-1$ | $\det(P_{ij} A) = -\det A$ |
| $i$-edik sor szorzása $c$-vel ($S_i \leftarrow cS_i$) | $D_i(c) = \operatorname{diag}(1,\dots,c,\dots,1)$ | $c$ | $\det(D_i(c) A) = c \cdot \det A$ |
| $j$-edik sor $c$-szeresének hozzáadása az $i$-edikhez ($S_i \leftarrow S_i + cS_j$, $i \neq j$) | $T_{ij}(c) = I_n + c E_{ij}$ (háromszögmátrix, főátlóján $1$-esek) | $1$ | $\det(T_{ij}(c) A) = \det A$ |

**Bizonyítás a Leibniz-definícióból arra, hogy $\det(EA) = \det E \cdot \det A$ bármely elemi mátrixra:**
1. *Sorcsere ($E = P_{ij}$):* Ha az $A$ mátrixban az $i$-edik és $j$-edik sort felcseréljük ($A'$), akkor a Leibniz-összeg minden $a'_{1\sigma(1)}\cdots a'_{n\sigma(n)}$ tagja megegyezik az $a_{1\tilde{\sigma}(1)}\cdots a_{n\tilde{\sigma}(n)}$ taggal, ahol $\tilde{\sigma} = \sigma \circ (i\,j)$. Mivel a $(i\,j)$ transzpozícióval való szorzás minden permutáció előjelét megfordítja ($\operatorname{sgn}(\tilde{\sigma}) = -\operatorname{sgn}(\sigma)$), az összeg minden tagja előjelet vált, így $\det(P_{ij}A) = -\det A = \det P_{ij} \cdot \det A$.
2. *Sor szorzása $c$-vel ($E = D_i(c)$):* Minden Leibniz-tagban pontosan egy elem szerepel az $i$-edik sorból ($c \cdot a_{i\sigma(i)}$), így $c$ minden tagból kiemelhető: $\det(D_i(c)A) = c \det A = \det D_i(c) \cdot \det A$.
3. *Másik sor $c$-szeresének hozzáadása ($E = T_{ij}(c)$):* Az $i$-edik sorban való additivitás és homogenitás miatt a determináns felbomlik az eredeti $\det A$-ra és egy olyan mátrix determinánsának $c$-szeresére, amelyben az $i$-edik és a $j$-edik sor egyaránt $S_j$; ez utóbbi a 2. feladat elméleti háttere szerint $0$. $\blacksquare$
:::

---

## 4. feladat

Legyenek $A$ és $B$ olyan $4 \times 4$-es mátrixok, amelyekre $\det A = 2$ és $\det B = 3$. Számítsuk ki az $A^T B^{-1} A^2$ mátrix determinánsát.

**Megoldás.**

**A determináns értéke $\dfrac{8}{3}$.**

**Részletes levezetés:**
Először is, mivel $\det B = 3 \neq 0$, a $B$ mátrix invertálható, tehát $B^{-1}$ létezik.
Alkalmazzuk a determinánsok szorzástételét ($\det(XY) = \det X \cdot \det Y$), amely tetszőleges számú négyzetes mátrix szorzatára kiterjeszthető:
$$\det\big(A^T B^{-1} A^2\big) = \det(A^T) \cdot \det(B^{-1}) \cdot \det(A^2).$$
Használjuk fel az egyes tényezők determinánsára vonatkozó azonosságokat:
1. **Transzponált determinánsa:** $\det(A^T) = \det A = 2$.
2. **Inverz mátrix determinánsa:** $\det(B^{-1}) = \frac{1}{\det B} = \frac{1}{3}$.
3. **Hatványmátrix determinánsa:** $\det(A^2) = \det(A \cdot A) = (\det A)^2 = 2^2 = 4$.

Ezeket összegezve:
$$\det\big(A^T B^{-1} A^2\big) = 2 \cdot \frac{1}{3} \cdot 4 = \mathbf{\frac{8}{3}}.$$
*(Érdemes megfigyelni, hogy a mátrixok $4 \times 4$-es méretére nincs szükség a számolásnál, mert a szorzástételben nincs méretfüggő kitevő — ellentétben a skalárral való $\det(cA) = c^4 \det A$ szorzással!)*

::: elmelet
**Elméleti háttér és bizonyítás — a determinánsok szorzástétele ($\det(AB) = \det A \cdot \det B$) és következményei.**

**Tétel (Determinánsok szorzástétele):** *Tetszőleges $A, B \in \mathbb{R}^{n \times n}$ mátrixokra:*
$$\det(AB) = \det A \cdot \det B.$$

**Bizonyítás (elemi mátrixok segítségével):**
A 3. feladat elméleti hátterében már beláttuk, hogy bármely $E$ elemi mátrixra és tetszőleges $M$ mátrixra $\det(EM) = \det E \cdot \det M$. Indukcióval bármely véges sok $E_1, \dots, E_k$ elemi mátrixra:
$$\det(E_1 E_2 \cdots E_k M) = \det E_1 \cdot \det E_2 \cdots \det E_k \cdot \det M.$$
Két esetet vizsgálunk az $A$ mátrix rangja szerint:
1. **1. eset: $A$ nem invertálható ($\operatorname{rang}(A) < n$).**
   Ekkor $\det A = 0$. Mivel a szorzatmátrix rangjára $\operatorname{rang}(AB) \le \operatorname{rang}(A) < n$, az $AB$ mátrix sem invertálható (sorai lineárisan összefüggők), tehát $\det(AB) = 0$. Így $\det(AB) = 0 = 0 \cdot \det B = \det A \cdot \det B$.
2. **2. eset: $A$ invertálható ($\operatorname{rang}(A) = n$).**
   Ekkor a Gauss–Jordan-elimináció az $A$ mátrixot az $I_n$ egységmátrixba viszi, ami azt jelenti, hogy $A$ előáll elemi mátrixok szorzataként:
   $$A = E_1 E_2 \cdots E_k.$$
   Ekkor egyrészt ($M = I_n$ választással):
   $$\det A = \det(E_1 \cdots E_k I_n) = \det E_1 \cdots \det E_k.$$
   Másrészt ($M = B$ választással):
   $$\det(AB) = \det(E_1 \cdots E_k B) = (\det E_1 \cdots \det E_k) \cdot \det B = \det A \cdot \det B. \quad \blacksquare$$

**Következmény (Az inverz mátrix determinánsa):**
Ha $A$ invertálható, akkor $A \cdot A^{-1} = I_n$. Mindkét oldal determinánsát véve a szorzástétel szerint:
$$\det A \cdot \det(A^{-1}) = \det(A A^{-1}) = \det I_n = 1.$$
Ebből azonnal következik, hogy $\det A \neq 0$, és $\det(A^{-1}) = \frac{1}{\det A}$. $\blacksquare$
:::

---

## 5. feladat

Legyenek $A, B, C$ olyan $n \times n$-es mátrixok, melyekre $\det A = 5$, $\det B = 2$, $\det C = 4$. Mennyi lesz az $A^2 B^3 C^{-1} A^{-2}$ mátrix determinánsa?

**Megoldás.**

**A determináns értéke $2$.**

**Részletes levezetés:**
Mivel $\det A = 5 \neq 0$ és $\det C = 4 \neq 0$, az $A^{-1}$ (és így $A^{-2} = (A^{-1})^2$) valamint $C^{-1}$ mátrixok léteznek.
A determinánsok szorzástétele és hatványozási szabálya ($\det(M^k) = (\det M)^k$ minden $k \in \mathbb{Z}$-re) alapján:
$$\begin{aligned}
\det\big(A^2 B^3 C^{-1} A^{-2}\big) &= \det(A^2) \cdot \det(B^3) \cdot \det(C^{-1}) \cdot \det(A^{-2}) \\
&= (\det A)^2 \cdot (\det B)^3 \cdot (\det C)^{-1} \cdot (\det A)^{-2} \\
&= 5^2 \cdot 2^3 \cdot \frac{1}{4} \cdot \frac{1}{5^2}.
\end{aligned}$$
Mivel a determinánsok már **valós számok**, és a valós számok szorzása **kommutatív**, a $5^2 = 25$ és $\frac{1}{5^2} = \frac{1}{25}$ tényezők kiejtik egymást:
$$\det\big(A^2 B^3 C^{-1} A^{-2}\big) = 25 \cdot 8 \cdot \frac{1}{4} \cdot \frac{1}{25} = \frac{8}{4} = \mathbf{2}.$$

::: elmelet
**Elméleti háttér és bizonyítás — nemkommutativitás vs. hasonló mátrixok determinánsa.**

**1. Miért NEM szabad a mátrixszorzatban közvetlenül egyszerűsíteni $A^2$-tel és $A^{-2}$-vel?**
A mátrixszorzás $n \ge 2$ esetén **nem kommutatív**: általában $A^2 (B^3 C^{-1}) A^{-2} \neq B^3 C^{-1}$, mert $A^2$-et nem vihetjük át a $B^3 C^{-1}$ tényező túloldalára!
*Konkrét ellenpélda:* Ha $X = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ és $Y = \begin{pmatrix} 1 & 0 \\ 1 & 1 \end{pmatrix}$, akkor $X Y X^{-1} = \begin{pmatrix} 2 & 1 \\ -1 & 0 \end{pmatrix} \neq Y$.
A determináns viszont a mátrixok gyűrűjéből a valós számok $\mathbb{R}$ testébe képező multiplikatív függvény, és $\mathbb{R}$-ben a szorzás már kommutatív!

**2. Tétel (Hasonló mátrixok determinánsa):** *Ha $M, P \in \mathbb{R}^{n \times n}$ és $P$ invertálható, akkor a $P M P^{-1}$ mátrixot az $M$-hez **hasonló** mátrixnak nevezzük, és determinánsa megegyezik $M$ determinánsával:*
$$\det(P M P^{-1}) = \det M.$$
*Bizonyítás:* A szorzástétel és $\det(P^{-1}) = (\det P)^{-1}$ alapján:
$$\det(P M P^{-1}) = \det P \cdot \det M \cdot \det(P^{-1}) = \det P \cdot \det M \cdot \frac{1}{\det P} = \det M.$$
A feladatban szereplő $A^2 (B^3 C^{-1}) A^{-2} = P (B^3 C^{-1}) P^{-1}$ mátrix éppen a $B^3 C^{-1}$ mátrix konjugáltja (hasonló mátrixa) a $P = A^2$ mátrixszal, ezért a determinánsa megegyezik $\det(B^3 C^{-1}) = \frac{2^3}{4} = 2$-vel. $\blacksquare$
:::

---

## 6. feladat

Számítsuk ki az alábbi determináns értékét úgy, hogy a legalkalmasabb sor vagy oszlop szerint fejtjük ki.
$$\begin{vmatrix} 2 & 0 & -1 & 3 \\ 0 & 0 & 4 & 0 \\ 1 & 5 & -2 & 1 \\ 3 & 0 & 0 & -2 \end{vmatrix}$$

**Megoldás.**

**A determináns értéke $260$.**

**Részletes levezetés:**
A Laplace-féle kifejtési tétel alkalmazásakor mindig azt a sort vagy oszlopot érdemes választani, amelyikben a **legtöbb nulla** található. Vizsgáljuk meg a mátrixot:
- A **2. sorban** három nulla áll: $(0, 0, 4, 0)$, az egyetlen nem nulla elem $a_{23} = 4$.
- A **2. oszlopban** szintén három nulla áll: $(0, 0, 5, 0)^T$, az egyetlen nem nulla elem $a_{32} = 5$.

Mindkét választás egyetlen lépésben egyetlen $3 \times 3$-as determinánsra csökkenti a feladatot! Vezessük le mindkét úton:

### 1. út: Először a 2. oszlop, majd az új 2. sor szerint kifejtve
1. Fejtsük ki a $4 \times 4$-es determinánst a **2. oszlop** szerint! Az egyetlen nem nulla elem a 3. sor 2. oszlopában álló $a_{32} = 5$. Ennek előjele $(-1)^{3+2} = (-1)^5 = -1$, aldeterminánsa pedig a 3. sor és a 2. oszlop elhagyásával kapott $M_{32}$:
   $$\det A = (-1)^{3+2} \cdot 5 \cdot M_{32} = -5 \cdot \begin{vmatrix} 2 & -1 & 3 \\ 0 & 4 & 0 \\ 3 & 0 & -2 \end{vmatrix}.$$
2. A kapott $3 \times 3$-as determináns **2. sorában** $(0, 4, 0)$ áll, vagyis ismét csak egyetlen elem nem nulla: a középső ($2$. sor, $2$. oszlopbeli) $4$-es! Ennek előjele a $3 \times 3$-as mátrixban $(-1)^{2+2} = +1$:
   $$\begin{vmatrix} 2 & -1 & 3 \\ 0 & 4 & 0 \\ 3 & 0 & -2 \end{vmatrix} = (-1)^{2+2} \cdot 4 \cdot \begin{vmatrix} 2 & 3 \\ 3 & -2 \end{vmatrix} = 4 \cdot \big(2 \cdot (-2) - 3 \cdot 3\big) = 4 \cdot (-4 - 9) = 4 \cdot (-13) = -52.$$
3. Behelyettesítve:
   $$\det A = -5 \cdot (-52) = \mathbf{260}.$$

### 2. út (ellenőrzés): Először a 2. sor, majd az új 2. oszlop szerint kifejtve
1. A **2. sorban** az egyetlen nem nulla elem $a_{23} = 4$, előjele $(-1)^{2+3} = -1$:
   $$\det A = (-1)^{2+3} \cdot 4 \cdot M_{23} = -4 \cdot \begin{vmatrix} 2 & 0 & 3 \\ 1 & 5 & 1 \\ 3 & 0 & -2 \end{vmatrix}.$$
2. A $3 \times 3$-as determinánst a **2. oszlopa** szerint kifejtve (egyedül a középső $5$-ös nem nulla, előjele $(-1)^{2+2} = +1$):
   $$\det A = -4 \cdot \left( (+1) \cdot 5 \cdot \begin{vmatrix} 2 & 3 \\ 3 & -2 \end{vmatrix} \right) = -20 \cdot (-4 - 9) = -20 \cdot (-13) = \mathbf{260}. \quad \checkmark$$

::: elmelet
**Elméleti háttér és bizonyítás — a Laplace-féle kifejtési tétel és számítási bonyolultsága.**

**Tétel (Laplace-féle kifejtési tétel):** *Bármely $A = (a_{ij}) \in \mathbb{R}^{n \times n}$ mátrixra és bármely rögzített $i \in \{1, \dots, n\}$ sorra (illetve $j \in \{1, \dots, n\}$ oszlopra):*
$$\det A = \sum_{j=1}^n (-1)^{i+j} a_{ij} M_{ij} = \sum_{i=1}^n (-1)^{i+j} a_{ij} M_{ij}.$$

**Bizonyítás (kifejtés az $i$-edik sor szerint):**
1. *Először az $i = 1$, $j = 1$ alapeset:* Ha az 1. sorban csak $a_{11} \neq 0$, azaz az 1. sor $(a_{11}, 0, \dots, 0)$, akkor a Leibniz-összegben ($\sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) a_{1\sigma(1)} \cdots a_{n\sigma(n)}$) csak azok a permutációk adnak nem nulla tagot, amelyekre $\sigma(1) = 1$. Az ilyen permutációk bijektív módon megfelelnek a $\{2, 3, \dots, n\}$ halmaz $\tilde{\sigma} \in S_{n-1}$ permutációinak, és mivel az $1$ az első helyen áll, nem vesz részt egyetlen inverzióban sem: $I(\sigma) = I(\tilde{\sigma})$, így $\operatorname{sgn}(\sigma) = \operatorname{sgn}(\tilde{\sigma})$. Ezért:
   $$\sum_{\sigma(1) = 1} \operatorname{sgn}(\sigma) a_{11} a_{2\sigma(2)}\cdots a_{n\sigma(n)} = a_{11} \sum_{\tilde{\sigma} \in S_{n-1}} \operatorname{sgn}(\tilde{\sigma}) a_{2\tilde{\sigma}(2)}\cdots a_{n\tilde{\sigma}(n)} = a_{11} M_{11}.$$
2. *Általános $(i, j)$ pozíció:* Írjuk fel az $i$-edik sort $n$ darab olyan vektor összegeként, amelyekben csak a $j$-edik koordináta $a_{ij}$, a többi $0$: $S_i = \sum_{j=1}^n (0, \dots, a_{ij}, \dots, 0)$. A determináns $i$-edik sorbeli additivitása miatt $\det A$ felbomlik ezen $n$ darab mátrix determinánsának összegére.
   A $j$-edik mátrixban vigyük fel az $i$-edik sort az 1. sorba $(i - 1)$ darab szomszédos sorcserével, majd a $j$-edik oszlopot az 1. oszlopba $(j - 1)$ darab szomszédos oszlopcserével (a többi sor és oszlop egymáshoz viszonyított sorrendje így megmarad, tehát a jobb alsó $(n-1) \times (n-1)$-es blokk pontosan az $M_{ij}$ aldetermináns mátrixa lesz!).
   Az összesen $(i - 1) + (j - 1) = i + j - 2$ darab csere a determinánst $(-1)^{i+j-2} = (-1)^{i+j}$-szeresére változtatja, az 1. pont szerint pedig az új mátrix determinánsa $a_{ij} M_{ij}$. Így a $j$-edik tag hozzájárulása $(-1)^{i+j} a_{ij} M_{ij}$. $\blacksquare$
:::

---

## 7. feladat

Írjuk fel a
$$A = \begin{pmatrix} 2 & 1 & 4 \\ 0 & 3 & 5 \\ 0 & 0 & 6 \end{pmatrix}$$
mátrix inverzében a második sor harmadik elemét a ferde kifejtési tétel alapján.

**Megoldás.**

**A keresett elem: $(A^{-1})_{23} = -\dfrac{5}{18}$.**

**Részletes levezetés:**

1. **Az inverz mátrix elemének képlete:**
   A ferde kifejtési tételből levezetett inverzképlet szerint ha $\det A \neq 0$, akkor
   $$A^{-1} = \frac{1}{\det A} \operatorname{adj} A,$$
   ahol az adjungált mátrix az előjeles aldeterminánsok mátrixának **transzponáltja**, vagyis az $(i, j)$-edik helyen a **$(j, i)$-edik** elemhez tartozó $A^*_{ji}$ előjeles aldetermináns áll:
   $$(A^{-1})_{ij} = \frac{A^*_{ji}}{\det A} = \frac{(-1)^{i+j} M_{ji}}{\det A}.$$
   A mi esetünkben a **2. sor 3. elemét** ($i = 2, j = 3$) keressük, ezért az indexek felcserélésével a **3. sor 2. eleméhez** ($a_{32}$) tartozó $A^*_{32}$ előjeles aldeterminánsra van szükségünk:
   $$(A^{-1})_{23} = \frac{A^*_{32}}{\det A}.$$

2. **A determináns ($\det A$) kiszámítása:**
   Az $A$ mátrix felső háromszögmátrix, így determinánsa a főátlóbeli elemek szorzata:
   $$\det A = 2 \cdot 3 \cdot 6 = 36 \neq 0.$$

3. **Az $A^*_{32}$ előjeles aldetermináns kiszámítása:**
   Hagyjuk el az $A$ mátrixból a **3. sort** és a **2. oszlopot**:
   $$M_{32} = \begin{vmatrix} 2 & 4 \\ 0 & 5 \end{vmatrix} = 2 \cdot 5 - 4 \cdot 0 = 10.$$
   A hozzátartozó sakktábla-előjel $(-1)^{3+2} = (-1)^5 = -1$, tehát:
   $$A^*_{32} = (-1)^{3+2} M_{32} = -10.$$

4. **A keresett elem:**
   $$(A^{-1})_{23} = \frac{A^*_{32}}{\det A} = \frac{-10}{36} = \mathbf{-\frac{5}{18}}.$$

*Ellenőrzés a teljes inverz mátrix felírásával:*
Számítsuk ki az összes előjeles aldeterminánst:
- $A^*_{11} = +\begin{vmatrix} 3 & 5 \\ 0 & 6 \end{vmatrix} = 18$, $\quad A^*_{12} = -\begin{vmatrix} 0 & 5 \\ 0 & 6 \end{vmatrix} = 0$, $\quad A^*_{13} = +\begin{vmatrix} 0 & 3 \\ 0 & 0 \end{vmatrix} = 0$,
- $A^*_{21} = -\begin{vmatrix} 1 & 4 \\ 0 & 6 \end{vmatrix} = -6$, $\quad A^*_{22} = +\begin{vmatrix} 2 & 4 \\ 0 & 6 \end{vmatrix} = 12$, $\quad A^*_{23} = -\begin{vmatrix} 2 & 1 \\ 0 & 0 \end{vmatrix} = 0$,
- $A^*_{31} = +\begin{vmatrix} 1 & 4 \\ 3 & 5 \end{vmatrix} = -7$, $\quad A^*_{32} = -\begin{vmatrix} 2 & 4 \\ 0 & 5 \end{vmatrix} = -10$, $\quad A^*_{33} = +\begin{vmatrix} 2 & 1 \\ 0 & 3 \end{vmatrix} = 6$.

Transzponálva és $36$-tal elosztva:
$$A^{-1} = \frac{1}{36} \begin{pmatrix} 18 & -6 & -7 \\ 0 & 12 & -10 \\ 0 & 0 & 6 \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{6} & -\frac{7}{36} \\ 0 & \frac{1}{3} & -\frac{5}{18} \\ 0 & 0 & \frac{1}{6} \end{pmatrix}.$$
A 2. sor 3. eleme valóban $-\frac{5}{18}$, és $A \cdot A^{-1} = I_3$. ✓

::: elmelet
**Elméleti háttér és bizonyítás — a ferde kifejtési tétel és az inverz mátrix adjungált képlete.**

**1. Tétel (Ferde kifejtési tétel):** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix $i$-edik sorának elemeit egy másik, $k$-adik ($k \neq i$) sor előjeles aldeterminánsaival szorozzuk össze és összeadjuk, az eredmény mindig $0$:*
$$\sum_{j=1}^n a_{ij} A^*_{kj} = 0 \qquad (\text{minden } i \neq k \text{ esetén}).$$
*(Ugyanez igaz oszlopokra is: $\sum_{i=1}^n a_{ij} A^*_{i\ell} = 0$ minden $j \neq \ell$ esetén.)*

**Bizonyítás:**
Készítsünk egy új $B \in \mathbb{R}^{n \times n}$ segédmátrixot úgy, hogy az $A$ mátrix $k$-adik sorát kicseréljük az $i$-edik sor másolatára (minden más sor marad ugyanaz, mint $A$-ban).
1. Mivel a $B$ mátrixban az $i$-edik és a $k$-adik sor megegyezik (mindkettő $A$ $i$-edik sora), a $B$ mátrixnak két egyenlő sora van, tehát **$\det B = 0$**.
2. Másrészt fejtsük ki $\det B$-t a **$k$-adik sora** szerint a rendes Laplace-féle kifejtési tétellel!
   - A $B$ mátrix $k$-adik sorában az $a_{i1}, a_{i2}, \dots, a_{in}$ elemek állnak.
   - Amikor a $B$ mátrixból elhagyjuk a $k$-adik sort és a $j$-edik oszlopot, pontosan ugyanazt az $(n-1) \times (n-1)$-es részmátrixot kapjuk, mint amikor az $A$ mátrixból hagyjuk el a $k$-adik sort és a $j$-edik oszlopot (hiszen $A$ és $B$ csak a $k$-adik sorban különbözött, amit most elhagytunk!). Ezért $B^*_{kj} = A^*_{kj}$ minden $j = 1, \dots, n$-re.
   Így $B$ kifejtése a $k$-adik sora szerint:
   $$0 = \det B = \sum_{j=1}^n b_{kj} B^*_{kj} = \sum_{j=1}^n a_{ij} A^*_{kj}. \quad \blacksquare$$

**2. Tétel (Az inverz mátrix képlete):** *Definiáljuk az $\operatorname{adj} A$ adjungált mátrixot az $(\operatorname{adj} A)_{jm} = A^*_{mj}$ szabállyal. Ekkor:*
$$A \cdot (\operatorname{adj} A) = (\operatorname{adj} A) \cdot A = (\det A) \cdot I_n.$$
*Következésképpen, ha $\det A \neq 0$, akkor $A^{-1} = \frac{1}{\det A} \operatorname{adj} A$.*

**Bizonyítás:**
Számítsuk ki az $A \cdot (\operatorname{adj} A)$ szorzatmátrix $(i, k)$-adik elemét a mátrixszorzás definíciója szerint:
$$\big(A \cdot (\operatorname{adj} A)\big)_{ik} = \sum_{j=1}^n a_{ij} (\operatorname{adj} A)_{jk} = \sum_{j=1}^n a_{ij} A^*_{kj}.$$
- Ha $i = k$ (főátlóbeli elem), akkor a rendes kifejtési tétel szerint ez az összeg $\det A$.
- Ha $i \neq k$ (főátlón kívüli elem), akkor a ferde kifejtési tétel szerint ez az összeg $0$.
Tehát $\big(A \cdot (\operatorname{adj} A)\big)_{ik} = \delta_{ik} \det A$, vagyis $A \cdot (\operatorname{adj} A) = (\det A) I_n$. (Az $(\operatorname{adj} A) \cdot A = (\det A) I_n$ egyenlőség pontosan ugyanígy adódik az oszlopokra vonatkozó kifejtési és ferde kifejtési tételből.) Ha $\det A \neq 0$, mindkét oldalt $\det A$-val elosztva kapjuk: $A^{-1} = \frac{1}{\det A} \operatorname{adj} A$. $\blacksquare$
:::

---

## 8. feladat

Oldjuk meg a Cramer-szabállyal a $2x + y = 3$, $x - y = 0$ egyenletrendszert.

**Megoldás.**

**Az egyenletrendszer egyetlen megoldása: $x = 1$, $y = 1$.**

**Részletes levezetés:**
Írjuk fel az egyenletrendszert mátrixos $A\mathbf{x} = \mathbf{b}$ alakban:
$$\begin{pmatrix} 2 & 1 \\ 1 & -1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 3 \\ 0 \end{pmatrix}.$$

1. **Az alapdetermináns ($D = \det A$) kiszámítása:**
   $$D = \begin{vmatrix} 2 & 1 \\ 1 & -1 \end{vmatrix} = 2 \cdot (-1) - 1 \cdot 1 = -2 - 1 = -3.$$
   Mivel $D = -3 \neq 0$, a Cramer-szabály alkalmazható, és az egyenletrendszernek pontosan egy megoldása van.

2. **A $D_x$ és $D_y$ segéddeterminánsok kiszámítása:**
   - $D_x$-et úgy kapjuk, hogy az $A$ mátrix **1. oszlopát** (az $x$ együtthatóit) kicseréljük a jobb oldali $\mathbf{b} = \begin{pmatrix} 3 \\ 0 \end{pmatrix}$ oszlopvektorra:
     $$D_x = \begin{vmatrix} 3 & 1 \\ 0 & -1 \end{vmatrix} = 3 \cdot (-1) - 1 \cdot 0 = -3.$$
   - $D_y$-t úgy kapjuk, hogy az $A$ mátrix **2. oszlopát** (az $y$ együtthatóit) kicseréljük a jobb oldali $\mathbf{b} = \begin{pmatrix} 3 \\ 0 \end{pmatrix}$ oszlopvektorra:
     $$D_y = \begin{vmatrix} 2 & 3 \\ 1 & 0 \end{vmatrix} = 2 \cdot 0 - 3 \cdot 1 = -3.$$

3. **Az ismeretlenek meghatározása:**
   $$x = \frac{D_x}{D} = \frac{-3}{-3} = \mathbf{1}, \qquad y = \frac{D_y}{D} = \frac{-3}{-3} = \mathbf{1}.$$

*Ellenőrzés:* $2 \cdot 1 + 1 = 3$ ✓ és $1 - 1 = 0$ ✓.

::: elmelet
**Elméleti háttér és bizonyítás — a Cramer-szabály.**

**Tétel (Cramer-szabály):** *Legyen $A \in \mathbb{R}^{n \times n}$ olyan négyzetes mátrix, amelyre $\det A \neq 0$, és legyen $\mathbf{b} = (b_1, \dots, b_n)^T \in \mathbb{R}^n$ tetszőleges jobb oldali vektor. Ekkor az $A\mathbf{x} = \mathbf{b}$ lineáris egyenletrendszernek pontosan egy megoldása van, és annak $j$-edik koordinátája:*
$$x_j = \frac{\det A_j}{\det A} \qquad (j = 1, 2, \dots, n),$$
*ahol $A_j$ az $A$ mátrixból a $j$-edik oszlopnak a $\mathbf{b}$ vektorra történő kicserélésével kapott mátrix.*

**1. bizonyítás (az adjungált mátrixos inverzképlettel):**
Mivel $\det A \neq 0$, a 7. feladat elméleti hátterében bizonyított tétel szerint $A$ invertálható, és $A^{-1} = \frac{1}{\det A} \operatorname{adj} A$.
Az $A\mathbf{x} = \mathbf{b}$ egyenletet balról $A^{-1}$-gyel megszorozva az egyetlen megoldás:
$$\mathbf{x} = A^{-1} \mathbf{b} = \frac{1}{\det A} (\operatorname{adj} A) \mathbf{b}.$$
Írjuk fel ennek a vektornak a $j$-edik koordinátáját a mátrix-vektor szorzás és az $(\operatorname{adj} A)_{ji} = A^*_{ij}$ definíció alapján:
$$x_j = \frac{1}{\det A} \sum_{i=1}^n (\operatorname{adj} A)_{ji} b_i = \frac{1}{\det A} \sum_{i=1}^n b_i A^*_{ij}.$$
Nézzük meg a számlálóban álló $\sum_{i=1}^n b_i A^*_{ij}$ összeget! Az $A_j$ mátrix csak a $j$-edik oszlopában tér el $A$-tól (ott az $a_{ij}$ elemek helyén a $b_i$ elemek állnak), ezért a $j$-edik oszlop elhagyásával kapott $A^*_{ij}$ előjeles aldeterminánsok $A_j$-ben pontosan ugyanazok, mint $A$-ban!
Így a $\sum_{i=1}^n b_i A^*_{ij}$ összeg nem más, mint **$\det A_j$ kifejtése a $j$-edik oszlopa szerint**. Tehát $\sum_{i=1}^n b_i A^*_{ij} = \det A_j$, amiből $x_j = \frac{\det A_j}{\det A}$. $\blacksquare$

**2. bizonyítás (az oszlopok lineáris kombinációjával — inverz nélkül):**
Jelölje $O_1, \dots, O_n$ az $A$ mátrix oszlopait. Ekkor $A\mathbf{x} = \mathbf{b} \iff \mathbf{b} = \sum_{k=1}^n x_k O_k$.
Írjuk be ezt a $\mathbf{b}$ kifejezést az $A_j$ mátrix $j$-edik oszlopába, és használjuk a determináns $j$-edik oszlopbeli linearitását:
$$\det A_j = D\left(O_1, \dots, \sum_{k=1}^n x_k O_k, \dots, O_n\right) = \sum_{k=1}^n x_k\, D(O_1, \dots, \underbrace{O_k}_{j\text{-edik hely}}, \dots, O_n).$$
Minden $k \neq j$ indexre a jobb oldali determinánsban a $k$-adik és a $j$-edik oszlop megegyezik ($O_k$), így értékük $0$. Csak a $k = j$ tag marad, amelyben $D(O_1, \dots, O_j, \dots, O_n) = \det A$. Tehát $\det A_j = x_j \det A \implies x_j = \frac{\det A_j}{\det A}$. $\blacksquare$
:::

---

## 9. feladat

Legyen $Q$ egy $n \times n$-es ortogonális mátrix (azaz $Q^T Q = I$, ahol $I$ az egységmátrix). Bizonyítsuk be, hogy a $Q$ determinánsa csak $1$ vagy $-1$ lehet.

**Megoldás.**

**Bizonyítás:**
Induljunk ki az ortogonalitást definiáló $Q^T Q = I$ mátrixegyenletből, és vegyük mindkét oldal determinánsát:
$$\det(Q^T Q) = \det I.$$
Alkalmazzuk a bal oldalra a determinánsok szorzástételét ($\det(AB) = \det A \cdot \det B$) és a transzponált determinánsára vonatkozó $\det(Q^T) = \det Q$ azonosságot, a jobb oldalra pedig azt, hogy az egységmátrix determinánsa $\det I = 1$:
$$\det(Q^T) \cdot \det Q = 1 \implies (\det Q) \cdot (\det Q) = 1 \implies (\det Q)^2 = 1.$$
Mivel $\det Q$ valós szám, és az $x^2 = 1$ egyenlet megoldásai $\mathbb{R}$-ben $x = 1$ és $x = -1$, ezért:
$$\mathbf{\det Q = 1 \quad \text{vagy} \quad \det Q = -1}. \quad \blacksquare$$

*Megjegyzés (mindkét érték előfordul):*
- Az $I_n$ egységmátrix vagy a síkbeli $\alpha$ szögű forgatás $R_\alpha = \begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix}$ ortogonális, és $\det R_\alpha = \cos^2\alpha + \sin^2\alpha = \mathbf{+1}$.
- A tengelyes tükrözés $S = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ szintén ortogonális ($S^T S = S^2 = I_2$), és $\det S = \mathbf{-1}$.
- *Vigyázat:* Az állítás megfordítása **nem igaz**: attól, hogy $\det A = \pm 1$, a mátrix még nem feltétlenül ortogonális (pl. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ determinánsa $1$, de $A^T A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix} \neq I_2$).

::: elmelet
**Elméleti háttér és bizonyítás — az ortogonális mátrixok jellemzése és geometriai jelentése.**

**Tétel (Az ortogonalitás ekvivalens jellemzései):** *Egy $Q \in \mathbb{R}^{n \times n}$ valós mátrixra az alábbi állítások ekvivalensek:*
1. $Q^T Q = I_n$ ($Q$ ortogonális);
2. $Q$ invertálható, és $Q^{-1} = Q^T$ (tehát $Q Q^T = I_n$ is teljesül);
3. $Q$ oszlopvektorai ($q_1, \dots, q_n$) **ortonormált bázist** alkotnak $\mathbb{R}^n$-ben, azaz $\langle q_i, q_j \rangle = q_i^T q_j = \delta_{ij}$ (egységhosszúak: $\|q_i\| = 1$, és páronként merőlegesek: $q_i \perp q_j$ minden $i \neq j$-re);
4. $Q$ sorvektorai ortonormált bázist alkotnak $\mathbb{R}^n$-ben;
5. $Q$ megtartja a skaláris szorzatot és a vektorok euklideszi hosszát (izometria): $\langle Q\mathbf{x}, Q\mathbf{y} \rangle = \langle \mathbf{x}, \mathbf{y} \rangle$ és $\|Q\mathbf{x}\| = \|\mathbf{x}\|$ minden $\mathbf{x}, \mathbf{y} \in \mathbb{R}^n$-re.

**Bizonyítás:**
- $(1) \iff (3)$: A $Q^T Q$ szorzatmátrix $(i, j)$-edik eleme a $Q^T$ $i$-edik sorának (ami a $q_i^T$ oszlopvektor transzponáltja) és a $Q$ $j$-edik oszlopának ($q_j$) a szorzata: $(Q^T Q)_{ij} = q_i^T q_j = \langle q_i, q_j \rangle$. Ez pontosan akkor egyenlő az egységmátrix $(I_n)_{ij} = \delta_{ij}$ elemével minden $(i, j)$-re, ha $\langle q_i, q_j \rangle = \delta_{ij}$.
- $(1) \iff (2) \iff (4)$: Négyzetes mátrixokra a bal oldali inverz egyben jobb oldali inverz is ($Q^T Q = I_n \iff Q^{-1} = Q^T \iff Q Q^T = I_n$), a $Q Q^T = I_n$ egyenlőség pedig az (1) $\iff$ (3) szerint éppen a $Q$ sorvektorainak ortonormáltságát jelenti.
- $(1) \implies (5)$: $\langle Q\mathbf{x}, Q\mathbf{y} \rangle = (Q\mathbf{x})^T (Q\mathbf{y}) = \mathbf{x}^T Q^T Q \mathbf{y} = \mathbf{x}^T I_n \mathbf{y} = \mathbf{x}^T \mathbf{y} = \langle \mathbf{x}, \mathbf{y} \rangle$, és $\mathbf{y} = \mathbf{x}$-re $\|Q\mathbf{x}\|^2 = \|\mathbf{x}\|^2$. $\blacksquare$
:::

---

## 10. feladat

Bizonyítsuk be, hogy ha egy $A$ $n \times n$-es, csupa egész számból álló mátrixnak az inverze is kizárólag egész számokat tartalmaz, akkor $\det A = 1$ vagy $\det A = -1$.

**Megoldás.**

**Bizonyítás:**
1. **A determinánsok egészsége:**
   A Leibniz-definíció szerint egy $M = (m_{ij}) \in \mathbb{Z}^{n \times n}$ mátrix determinánsa:
   $$\det M = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, m_{1\sigma(1)} m_{2\sigma(2)} \cdots m_{n\sigma(n)}.$$
   Mivel az egész számok $\mathbb{Z}$ halmaza zárt a szorzásra, az összeadásra és a kivonásra (gyűrűt alkot), egész számok szorzatainak $\pm 1$ előjeles összege is egész szám!
   A feladat feltétele szerint $A \in \mathbb{Z}^{n \times n}$ és $A^{-1} \in \mathbb{Z}^{n \times n}$, következésképpen mindkét mátrix determinánsa **egész szám**:
   $$\det A \in \mathbb{Z} \qquad \text{és} \qquad \det(A^{-1}) \in \mathbb{Z}.$$

2. **A szorzástétel alkalmazása:**
   Mivel $A \cdot A^{-1} = I_n$, a determinánsok szorzástétele alapján:
   $$\det A \cdot \det(A^{-1}) = \det(A \cdot A^{-1}) = \det I_n = 1.$$

3. **Oszthatóság $\mathbb{Z}$-ben:**
   A $\det A$ és $\det(A^{-1})$ tehát két olyan **egész szám**, amelyek szorzata $1$. Az egész számok körében az $1$-nek csak két osztója van: $+1$ és $-1$ ($u, v \in \mathbb{Z},\ uv = 1 \implies u = v = 1 \text{ vagy } u = v = -1$).
   Tehát szükségszerűen:
   $$\mathbf{\det A = 1 \quad \text{vagy} \quad \det A = -1}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — az állítás megfordítása és unimoduláris mátrixok tetszőleges kommutatív gyűrű felett.**

Azokat az egész elemű négyzetes mátrixokat, amelyek determinánsa $\pm 1$, **unimoduláris mátrixoknak** nevezzük (halmazukat $GL_n(\mathbb{Z})$ jelöli).

**Tétel (Az állítás megfordítása is igaz!):** *Egy $A \in \mathbb{Z}^{n \times n}$ egész elemű mátrixnak **pontosan akkor** létezik egész elemű inverze ($A^{-1} \in \mathbb{Z}^{n \times n}$), ha $\det A = \pm 1$.*

**Bizonyítás a megfordításra ($\det A = \pm 1 \implies A^{-1} \in \mathbb{Z}^{n \times n}$):**
Tegyük fel, hogy $A \in \mathbb{Z}^{n \times n}$ és $\det A = \pm 1 \neq 0$. Ekkor $A$ invertálható $\mathbb{R}^{n \times n}$-ben, és a 7. feladatban bizonyított adjungált képlet szerint:
$$A^{-1} = \frac{1}{\det A} \operatorname{adj} A = \pm \operatorname{adj} A.$$
Az $\operatorname{adj} A$ mátrix minden egyes eleme egy $(-1)^{i+j} M_{ji}$ előjeles aldetermináns, ahol $M_{ji}$ az egész elemű $A$ mátrix egy $(n-1) \times (n-1)$-es részmátrixának determinánsa. Mivel egész elemű mátrix determinánsa egész szám, $\operatorname{adj} A$ minden eleme egész szám, és $\pm 1$-gyel osztva (szorozva) is egész szám marad! Tehát $A^{-1} \in \mathbb{Z}^{n \times n}$. $\blacksquare$

**Általánosítás tetszőleges $R$ kommutatív, egységelemes gyűrűre:**
Pontos ugyanezzel a bizonyítással: egy $A \in R^{n \times n}$ mátrixnak pontosan akkor van $R^{n \times n}$-beli inverze, ha $\det A \in R^\times$ (azaz $\det A$ invertálható elem, **egység** az $R$ gyűrűben).
- $R = \mathbb{Z}$ esetén az egységek $\mathbb{Z}^\times = \{1, -1\}$, így $\det A = \pm 1$.
- $R = \mathbb{Z}_m$ (modulo $m$ maradékosztályok) esetén az egységek a $m$-hez relatív prím maradékosztályok, így $A \in \mathbb{Z}_m^{n \times n}$ pontosan akkor invertálható modulo $m$, ha $\operatorname{lnko}(\det A, m) = 1$!
:::

---

## 11. feladat

Legyen $A$ egy $n \times n$-es komplex elemű mátrix, amelyre igaz, hogy $A = -\overline{A}^T$. Mutassuk meg, hogy páratlan $n$ esetén a determináns értéke tisztán képzetes szám vagy nulla.

**Megoldás.**

**Bizonyítás:**
Vegyük az $A = -\overline{A}^T$ mátrixegyenlet mindkét oldalának determinánsát:
$$\det A = \det\big(-\overline{A}^T\big).$$
Alakítsuk át a jobb oldalt három alapvető determináns-tulajdonság lépésenkénti alkalmazásával:

1. **A $(-1)$-gyel való szorzás kiemelése ($\det(-M) = (-1)^n \det M$):**
   Mivel a $-\overline{A}^T = (-1) \cdot \overline{A}^T$ mátrix $n \times n$-es, mind az $n$ sorából külön-külön kiemelünk egy $(-1)$-es szorzótényezőt:
   $$\det\big(-\overline{A}^T\big) = (-1)^n \det\big(\overline{A}^T\big).$$

2. **A transzponálás elhagyása ($\det(M^T) = \det M$):**
   Egy mátrix transzponáltjának determinánsa megegyezik a mátrix determinánsával ($M = \overline{A}$ választással):
   $$(-1)^n \det\big(\overline{A}^T\big) = (-1)^n \det(\overline{A}).$$

3. **A komplex konjugálás kivitele a determináns elé ($\det(\overline{A}) = \overline{\det A}$):**
   A komplex konjugálás tisztán algebrai tulajdonsága, hogy összeg konjugáltja a konjugáltak összege ($\overline{z_1 + z_2} = \overline{z_1} + \overline{z_2}$), szorzat konjugáltja a konjugáltak szorzata ($\overline{z_1 z_2} = \overline{z_1}\cdot\overline{z_2}$), valós szám ($\operatorname{sgn}(\sigma) = \pm 1 \in \mathbb{R}$) konjugáltja pedig önmaga. Így a Leibniz-képletből:
   $$\det(\overline{A}) = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, \overline{a_{1\sigma(1)}} \cdots \overline{a_{n\sigma(n)}} = \overline{\sum_{\sigma \in S_n} \operatorname{sgn}(\sigma)\, a_{1\sigma(1)} \cdots a_{n\sigma(n)}} = \overline{\det A}.$$

A három lépést egyesítve:
$$\det A = (-1)^n\, \overline{\det A}.$$
Mivel a feladat feltétele szerint **$n$ páratlan**, azért $(-1)^n = -1$, tehát:
$$\det A = -\overline{\det A}.$$
Írjuk fel a $\det A \in \mathbb{C}$ komplex számot algebrai alakban: legyen $\det A = u + v i$, ahol $u = \operatorname{Re}(\det A) \in \mathbb{R}$ a valós rész, $v = \operatorname{Im}(\det A) \in \mathbb{R}$ pedig a képzetes rész. Ekkor $\overline{\det A} = u - v i$, így az egyenlet:
$$u + v i = -(u - v i) = -u + v i.$$
Mindkét oldalból $v i$-t kivonva:
$$u = -u \implies 2u = 0 \implies u = 0.$$
Tehát $\det A = v i$ ($v \in \mathbb{R}$), ami pontosan azt jelenti, hogy **a determináns tisztán képzetes szám ($v \neq 0$) vagy nulla ($v = 0$)**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — Hermite-féle, ferdén Hermite-féle és valós ferdén szimmetrikus mátrixok (Jacobi tétele).**

Egy $A \in \mathbb{C}^{n \times n}$ komplex mátrix transzponált konjugáltját $A^* = \overline{A}^T$-vel jelöljük (és $A$ **adjungáltjának** vagy Hermite-féle konjugáltjának nevezzük; nem összekeverendő a klasszikus $\operatorname{adj} A$ kofaktor-adjungálttal!).
1. Ha $A^* = A$ (azaz $a_{ij} = \overline{a_{ji}}$), a mátrix **Hermite-féle (önadjungált)**.
   - *Tétel:* Hermite-féle mátrix determinánsa mindig **valós szám** (tetszőleges $n$-re).
   - *Bizonyítás:* $\det A = \det(A^*) = \det(\overline{A}^T) = \overline{\det A} \implies \operatorname{Im}(\det A) = 0 \implies \det A \in \mathbb{R}$. $\blacksquare$
2. Ha $A^* = -A$ (mint a 11. feladatban), a mátrix **ferdén Hermite-féle**.
   - Páros $n$-re $\det A = (-1)^n \overline{\det A} = \overline{\det A}$, tehát determinánsa **valós**.
   - Páratlan $n$-re $\det A = -\overline{\det A}$, tehát determinánsa **tisztán képzetes vagy nulla**.
3. **Jacobi tétele valós ferdén szimmetrikus mátrixokra:**
   Ha $A \in \mathbb{R}^{n \times n}$ **valós** elemű mátrix és $A^T = -A$ (**ferdén szimmetrikus** vagy antiszimmetrikus mátrix, azaz $a_{ij} = -a_{ji}$, speciálisan a főátlóban $a_{ii} = 0$), akkor **páratlan $n$ esetén $\det A = 0$**!
   - *Bizonyítás:* Mivel $A$ valós, $\overline{A} = A$, így egyben ferdén Hermite-féle is, vagyis $\det A = \det(-A^T) = (-1)^n \det(A^T) = -\det A$ (páratlan $n$-re). Ebből $2\det A = 0 \implies \det A = 0$! (Másképp: valós mátrix determinánsa valós, a 11. feladat szerint viszont tisztán képzetes vagy nulla; a valós és a tisztán képzetes számok egyetlen közös eleme a $0$.) $\blacksquare$
:::

---

## 12. feladat

Egy $n \times n$-es determináns kiszámításakor a mátrix minden sorát megfordítjuk. Hogyan változik meg a determináns értéke?

**Megoldás.**

**A determináns $(-1)^{\binom{n}{2}} = (-1)^{\frac{n(n-1)}{2}}$-szeresére változik:**
- ha $n \equiv 0 \text{ vagy } 1 \pmod 4$, akkor a determináns **nem változik** ($+1$-szeresére változik);
- ha $n \equiv 2 \text{ vagy } 3 \pmod 4$, akkor a determináns **előjelet vált** ($-1$-szeresére változik).

**Részletes levezetés:**
Mit jelent az, hogy a mátrix *minden sorát* megfordítjuk (balról jobbra tükrözzük a mátrixot)?
Azt, hogy minden sorban az 1. elem átkerül az $n$-edik helyre, a 2. elem az $(n-1)$-edik helyre, …, általában a $j$-edik elem az $(n + 1 - j)$-edik helyre. Ez pontosan ugyanaz, mintha a mátrix **oszlopait rendeznénk át fordított sorrendbe**:
$$(O_1, O_2, \dots, O_{n-1}, O_n) \longrightarrow (O_n, O_{n-1}, \dots, O_2, O_1).$$

Számoljuk meg, hány oszlopcserével (transzpozícióval) valósítható meg ez a megfordítás!
- **1. módszer (páronkénti szimmetrikus oszlopcserékkel):**
  Cseréljük fel az 1. és az $n$-edik oszlopot ($O_1 \leftrightarrow O_n$), a 2. és az $(n-1)$-edik oszlopot ($O_2 \leftrightarrow O_{n-1}$), és így tovább, egészen középre érve!
  - Ha $n = 2k$ páros, akkor pontosan $k = \frac{n}{2}$ darab diszjunkt oszloppárt cserélünk fel.
  - Ha $n = 2k + 1$ páratlan, akkor a középső, $(k+1)$-edik oszlop helyben marad, és mellette $k = \frac{n-1}{2}$ darab oszloppárt cserélünk fel.
  Mindkét esetben a szükséges oszlopcserék száma $\lfloor n/2 \rfloor$. Mivel minden oszlopcsere $(-1)$-szeresére változtatja a determinánst, az előjeltényező $(-1)^{\lfloor n/2 \rfloor}$.
- **2. módszer (inverziószámmal / szomszédos cserékkel):**
  Az oszlopok a $\rho_n = \begin{pmatrix} 1 & 2 & \dots & n \\ n & n-1 & \dots & 1 \end{pmatrix}$ „hátulról előre” permutáció szerint rendeződnek át. A 7. feladatsor 8. feladatában láttuk, hogy ennek inverziószáma (és a szükséges szomszédos cserék száma):
  $$I(\rho_n) = (n - 1) + (n - 2) + \dots + 1 + 0 = \frac{n(n - 1)}{2} = \binom{n}{2}.$$
  Így a determináns $\operatorname{sgn}(\rho_n) = (-1)^{n(n-1)/2}$-szeresére változik.

*(A két képlet természetesen minden $n$-re azonos: $\frac{n(n-1)}{2}$ pontosan akkor páratlan, ha $\lfloor n/2 \rfloor$ páratlan, azaz ha $n = 4m + 2$ vagy $n = 4m + 3$.)*

| $n \bmod 4$ | $n = 4m$ (pl. $4, 8$) | $n = 4m + 1$ (pl. $1, 5$) | $n = 4m + 2$ (pl. $2, 6$) | $n = 4m + 3$ (pl. $3, 7$) |
|:--:|:--:|:--:|:--:|:--:|
| $\binom{n}{2}$ | $2m(4m-1)$ (páros) | $2m(4m+1)$ (páros) | $(2m+1)(4m+1)$ (páratlan) | $(2m+1)(4m+3)$ (páratlan) |
| $\det A'$ | $+\det A$ (marad) | $+\det A$ (marad) | $-\det A$ (előjelváltás) | $-\det A$ (előjelváltás) |

::: elmelet
**Elméleti háttér és bizonyítás — sor- és oszloppermutációk mátrixszorzással, valamint a $180^\circ$-os elforgatás.**

**1. Tétel:** *Ha egy $A \in \mathbb{R}^{n \times n}$ mátrix oszlopait (vagy sorait) egy $\sigma \in S_n$ permutáció szerint rendezzük át, a determináns $\operatorname{sgn}(\sigma)$-szorosára változik.*
*Bizonyítás:* Jelölje $J_\sigma = P_\sigma$ a $\sigma$-hoz tartozó permutációmátrixot (amelynek determinánsa a 7. feladatsor 13. feladata szerint $\det P_\sigma = \operatorname{sgn}(\sigma)$).
- A sorok $\sigma$ szerinti átrendezése a balról való $P_\sigma A$ szorzásnak, az oszlopok átrendezése pedig a jobbról való $A P_\sigma^T$ szorzásnak felel meg.
- A determinánsok szorzástétele szerint:
  $$\det(P_\sigma A) = \det P_\sigma \cdot \det A = \operatorname{sgn}(\sigma) \det A, \qquad \det(A P_\sigma^T) = \det A \cdot \det(P_\sigma^T) = \operatorname{sgn}(\sigma) \det A. \quad \blacksquare$$

**2. Érdekes kiegészítés: Mi történik, ha egy mátrixot $180^\circ$-kal elforgatunk (azaz a sorokat ÉS az oszlopokat is megfordítjuk)?**
Ekkor először az oszlopok megfordítása megszorozza a determinánst $(-1)^{\binom{n}{2}}$-nel, majd a sorok megfordítása *még egyszer* megszorozza $(-1)^{\binom{n}{2}}$-nel! Mivel $\left((-1)^{\binom{n}{2}}\right)^2 = (+1)$, **egy mátrix $180^\circ$-os elforgatása (középpontos tükrözése) SOHA nem változtatja meg a determináns értékét** ($\det(J_n A J_n) = (\det J_n)^2 \det A = \det A$)!
:::

---

## 13. feladat (házi feladat)

Bizonyítsuk be a kifejtési tétel segítségével, hogy az alábbi $n \times n$-es úgynevezett tridiagonális determináns értéke éppen $F_{n+1}$, az $(n+1)$-edik Fibonacci-szám.
$$D_n = \begin{vmatrix} 1 & 1 & 0 & \dots & 0 \\ -1 & 1 & 1 & \dots & 0 \\ 0 & -1 & 1 & \dots & 0 \\ \vdots & \vdots & \vdots & \ddots & 1 \\ 0 & 0 & 0 & -1 & 1 \end{vmatrix}$$

**Megoldás.**

A Fibonacci-számok definíciója: $F_1 = 1$, $F_2 = 1$, és minden $k \ge 3$-ra $F_k = F_{k-1} + F_{k-2}$ (így a sorozat első elemei: $F_1 = 1,\ F_2 = 1,\ F_3 = 2,\ F_4 = 3,\ F_5 = 5,\ F_6 = 8,\ F_7 = 13, \dots$).
A $D_n$ mátrix főátlójában ($a_{ii} = 1$) és a főátló feletti mellékátlóban ($a_{i,i+1} = 1$) csupa $1$-es, a főátló alatti mellékátlóban ($a_{i+1,i} = -1$) csupa $-1$-es, minden más helyen $0$ áll.

### 1. lépés: Kis $n$ értékek (kezdőértékek) ellenőrzése
- **$n = 1$:**
  $$D_1 = \begin{vmatrix} 1 \end{vmatrix} = 1 = F_2 = F_{1+1}.$$
- **$n = 2$:**
  $$D_2 = \begin{vmatrix} 1 & 1 \\ -1 & 1 \end{vmatrix} = 1 \cdot 1 - 1 \cdot (-1) = 1 + 1 = 2 = F_3 = F_{2+1}.$$
- *(Opcionálisan $n = 3$:*
  $$D_3 = \begin{vmatrix} 1 & 1 & 0 \\ -1 & 1 & 1 \\ 0 & -1 & 1 \end{vmatrix} = 1 \cdot \begin{vmatrix} 1 & 1 \\ -1 & 1 \end{vmatrix} - 1 \cdot \begin{vmatrix} -1 & 1 \\ 0 & 1 \end{vmatrix} = 2 - (-1) = 3 = F_4 = F_{3+1}.\text{)}$$

### 2. lépés: Rekurzió levezetése a kifejtési tétellel ($n \ge 3$)
Fejtsük ki az $n \times n$-es $D_n$ determinánst az **1. sora** szerint!
Az 1. sorban csak az első két elem nem nulla: $a_{11} = 1$ és $a_{12} = 1$. A Laplace-féle kifejtési tétel szerint:
$$D_n = (-1)^{1+1} a_{11} M_{11} + (-1)^{1+2} a_{12} M_{12} = M_{11} - M_{12}.$$
Vizsgáljuk meg külön-külön a két $(n-1) \times (n-1)$-es aldeterminánst:

1. **Az $M_{11}$ aldetermináns:**
   Ha elhagyjuk a $D_n$ mátrix 1. sorát és 1. oszlopát, a megmaradó jobb alsó $(n-1) \times (n-1)$-es blokk pontosan ugyanilyen szerkezetű tridiagonális mátrix (főátlóján $1$, felette $1$, alatta $-1$), tehát:
   $$M_{11} = D_{n-1}.$$

2. **Az $M_{12}$ aldetermináns:**
   Ha elhagyjuk a $D_n$ mátrix 1. sorát és **2. oszlopát**, a következő $(n-1) \times (n-1)$-es determinánst kapjuk:
   $$M_{12} = \begin{vmatrix} -1 & 1 & 0 & 0 & \dots & 0 \\ 0 & 1 & 1 & 0 & \dots & 0 \\ 0 & -1 & 1 & 1 & \dots & 0 \\ \vdots & \vdots & \ddots & \ddots & \ddots & \vdots \\ 0 & 0 & \dots & -1 & 1 & 1 \\ 0 & 0 & \dots & 0 & -1 & 1 \end{vmatrix}_{(n-1)\times(n-1)}.$$
   Vegyük észre, hogy ennek a determinánsnak az **1. oszlopában** (ami az eredeti mátrix 1. oszlopának 2. sortól kezdődő része) egyetlen nem nulla elem áll, a bal felső sarokban lévő $-1$!
   Fejtsük ki tehát $M_{12}$-t az **1. oszlopa** szerint: az egyetlen tag a $(-1) \cdot (-1)^{1+1}$, megszorozva a jobb alsó $(n-2) \times (n-2)$-es blokk determinánsával, amely pedig pontosan a $D_{n-2}$ tridiagonális determináns! Így:
   $$M_{12} = (-1) \cdot D_{n-2} = -D_{n-2}.$$

Helyettesítsük vissza $M_{11}$ és $M_{12}$ értékét a $D_n = M_{11} - M_{12}$ képletbe:
$$D_n = D_{n-1} - (-D_{n-2}) = D_{n-1} + D_{n-2} \qquad (\text{minden } n \ge 3 \text{ esetén}).$$

### 3. lépés: Befejezés teljes indukcióval
Erős teljes indukcióval igazoljuk, hogy $D_n = F_{n+1}$ minden $n \ge 1$-re:
- **Indukciós bázis ($n = 1, 2$):** Az 1. lépésben láttuk, hogy $D_1 = 1 = F_2$ és $D_2 = 2 = F_3$, tehát $n = 1$-re és $n = 2$-re igaz az állítás.
- **Indukciós lépés ($n \ge 3$):** Tegyük fel, hogy $n - 2$-re és $n - 1$-re már igaz az állítás, vagyis $D_{n-2} = F_{n-1}$ és $D_{n-1} = F_n$. Ekkor a 2. lépésben bizonyított rekurzió és a Fibonacci-számok definíciója alapján:
  $$D_n = D_{n-1} + D_{n-2} = F_n + F_{n-1} = F_{n+1}.$$
Ezzel az állítást minden $n \ge 1$ pozitív egészre bebizonyítottuk. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — általános tridiagonális determinánsok (kontinuánsok) és kombinatorikus jelentésük.**

**1. Tétel (Általános tridiagonális determináns rekurziója):**
*Legyen $T_n$ egy tetszőleges $n \times n$-es tridiagonális mátrix, amelynek főátlójában $a_1, \dots, a_n$, a főátló felett $b_1, \dots, b_{n-1}$, a főátló alatt pedig $c_1, \dots, c_{n-1}$ áll (máshol $0$). Ekkor a bal felső $k \times k$-as főminorok $D_k$ determinánsai ($D_0 = 1$, $D_1 = a_1$) kielégítik az alábbi rekurziót:*
$$D_n = a_n D_{n-1} - b_{n-1} c_{n-1} D_{n-2} \qquad (n \ge 2).$$
*Bizonyítás (az utolsó, $n$-edik sor szerinti kifejtéssel):*
A $T_n$ mátrix utolsó sorában csak az utolsó két elem nem nulla: az $(n, n)$-edik helyen $a_n$, az $(n, n-1)$-edik helyen pedig $c_{n-1}$.
- Az $a_n$-hez tartozó előjeles aldetermináns $(-1)^{n+n} D_{n-1} = +D_{n-1}$.
- A $c_{n-1}$-hez tartozó előjeles aldeterminánsban $(-1)^{n+(n-1)} = -1$, és a kapott $(n-1) \times (n-1)$-es mátrix utolsó oszlopában már csak a legalsó helyen álló $b_{n-1}$ nem nulla! Azt az utolsó oszlopa szerint kifejtve (előjele $(-1)^{(n-1)+(n-1)} = +1$) a $b_{n-1} D_{n-2}$ értéket kapjuk.
Összesítve: $D_n = a_n D_{n-1} - c_{n-1} b_{n-1} D_{n-2}$. $\blacksquare$

**2. Kombinatorikus bizonyítás a Leibniz-definícióval (dominófedések!):**
Miért jön ki a 13. feladatban a Leibniz-képletből ($\sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) a_{1\sigma(1)} \cdots a_{n\sigma(n)}$) éppen $F_{n+1}$?
Mivel $a_{ij} \neq 0$ csak $|i - j| \le 1$ esetén teljesül, egy $\sigma \in S_n$ permutáció csak akkor ad nem nulla szorzatot, ha minden $i$-re $|\sigma(i) - i| \le 1$.
Ilyen permutációban minden elem vagy fixpont ($\sigma(i) = i$, ekkor $a_{ii} = 1$), vagy egy szomszédos elemével helyet cserél ($\sigma(i) = i+1$ és $\sigma(i+1) = i$, azaz egy $(i\ \ i+1)$ szomszédos transzpozíció!).
Minden $(i\ \ i+1)$ transzpozíció hozzájárulása a szorzathoz $a_{i,i+1} a_{i+1,i} = 1 \cdot (-1) = -1$, miközben a permutáció $\operatorname{sgn}(\sigma)$ előjelébe is behoz egy $(-1)$-es szorzót, így a teljes előjeles hozzájárulása $(-1) \cdot (-1) = \mathbf{+1}$!
Tehát a Leibniz-összegben **minden megengedett permutáció $+1$-et ad**, a megengedett permutációk pedig bijektív módon megfelelnek az $1 \times n$-es tábla $1 \times 1$-es négyzetekkel (fixpontok) és $1 \times 2$-es dominókkal (szomszédos transzpozíciók) történő lefedéseinek, amelyek száma közismerten $F_{n+1}$!
:::

---

## Házi feladat és gyakorlaton kijelölt feladatok: az 1. feladatsor 13. feladatának 4. és 5. mátrixa

### I. Az 1. feladatsor 13. feladatának 4. mátrixa (házi feladat)

Legyen
$$A = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix}.$$

**1. A determináns kiszámítása a Leibniz-definíció (Sarrus-szabály) szerint:**
Egy $3 \times 3$-as mátrix determinánsának Leibniz-képletében $3! = 6$ tag szerepel: a három páros permutáció ($123, 231, 312$) pozitív, a három páratlan permutáció ($132, 213, 321$) negatív előjellel:
$$\begin{aligned}
\det A &= a_{11}a_{22}a_{33} + a_{12}a_{23}a_{31} + a_{13}a_{21}a_{32} - a_{11}a_{23}a_{32} - a_{12}a_{21}a_{33} - a_{13}a_{22}a_{31} \\
&= 1 \cdot 2 \cdot 0 + (-1) \cdot (-1) \cdot 2 + 1 \cdot 0 \cdot 1 - 1 \cdot (-1) \cdot 1 - (-1) \cdot 0 \cdot 0 - 1 \cdot 2 \cdot 2 \\
&= 0 + 2 + 0 - (-1) - 0 - 4 = 2 + 1 - 4 = \mathbf{-1}.
\end{aligned}$$

**2. A determináns kiszámítása a kifejtési tétellel (az 1. oszlop szerint):**
Az 1. oszlop elemei $1, 0, 2$, előjeleik $+, -, +$:
$$\det A = +1 \cdot \begin{vmatrix} 2 & -1 \\ 1 & 0 \end{vmatrix} - 0 \cdot \begin{vmatrix} -1 & 1 \\ 1 & 0 \end{vmatrix} + 2 \cdot \begin{vmatrix} -1 & 1 \\ 2 & -1 \end{vmatrix} = 1 \cdot (0 - (-1)) - 0 + 2 \cdot (1 - 2) = 1 - 2 = \mathbf{-1}.$$

**3. Az inverz mátrix kiszámítása a ferde kifejtési tételből kapott képlettel ($A^{-1} = \frac{1}{\det A}\operatorname{adj} A$):**
Számítsuk ki mind a $9$ darab $A^*_{ij} = (-1)^{i+j} M_{ij}$ előjeles aldeterminánst:
- *1. sor kofaktorai:*
  $$A^*_{11} = +\begin{vmatrix} 2 & -1 \\ 1 & 0 \end{vmatrix} = 0 - (-1) = 1, \quad A^*_{12} = -\begin{vmatrix} 0 & -1 \\ 2 & 0 \end{vmatrix} = -(0 - (-2)) = -2, \quad A^*_{13} = +\begin{vmatrix} 0 & 2 \\ 2 & 1 \end{vmatrix} = 0 - 4 = -4.$$
- *2. sor kofaktorai:*
  $$A^*_{21} = -\begin{vmatrix} -1 & 1 \\ 1 & 0 \end{vmatrix} = -(0 - 1) = 1, \quad A^*_{22} = +\begin{vmatrix} 1 & 1 \\ 2 & 0 \end{vmatrix} = 0 - 2 = -2, \quad A^*_{23} = -\begin{vmatrix} 1 & -1 \\ 2 & 1 \end{vmatrix} = -(1 - (-2)) = -3.$$
- *3. sor kofaktorai:*
  $$A^*_{31} = +\begin{vmatrix} -1 & 1 \\ 2 & -1 \end{vmatrix} = 1 - 2 = -1, \quad A^*_{32} = -\begin{vmatrix} 1 & 1 \\ 0 & -1 \end{vmatrix} = -(-1 - 0) = 1, \quad A^*_{33} = +\begin{vmatrix} 1 & -1 \\ 0 & 2 \end{vmatrix} = 2 - 0 = 2.$$

Az $\operatorname{adj} A$ adjungált mátrix a kofaktormátrix **transzponáltja** (a sorokból oszlopok lesznek!):
$$\operatorname{adj} A = \begin{pmatrix} A^*_{11} & A^*_{21} & A^*_{31} \\ A^*_{12} & A^*_{22} & A^*_{32} \\ A^*_{13} & A^*_{23} & A^*_{33} \end{pmatrix} = \begin{pmatrix} 1 & 1 & -1 \\ -2 & -2 & 1 \\ -4 & -3 & 2 \end{pmatrix}.$$
Elosztva $\det A = -1$-gyel:
$$A^{-1} = \frac{1}{-1} \operatorname{adj} A = \mathbf{\begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix}}.$$

*Ellenőrzés szorzással:*
$$A \cdot A^{-1} = \begin{pmatrix} 1 & -1 & 1 \\ 0 & 2 & -1 \\ 2 & 1 & 0 \end{pmatrix} \begin{pmatrix} -1 & -1 & 1 \\ 2 & 2 & -1 \\ 4 & 3 & -2 \end{pmatrix} = \begin{pmatrix} -1-2+4 & -1-2+3 & 1+1-2 \\ 0+4-4 & 0+4-3 & 0-2+2 \\ -2+2+0 & -2+2+0 & 2-1+0 \end{pmatrix} = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix} = I_3. \quad \checkmark$$

---

### II. Az 1. feladatsor 13. feladatának 5. mátrixa (gyakorlaton kijelölt feladat)

Legyen
$$B = \begin{pmatrix} 1 & -1 & 2 \\ 0 & 1 & -3 \\ 0 & 0 & 1 \end{pmatrix}.$$

**1. Inverz számítása Gauss–Jordan-eliminációval:**
$$\left(\begin{array}{ccc|ccc} 1 & -1 & 2 & 1 & 0 & 0 \\ 0 & 1 & -3 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right) \xrightarrow{\substack{S_2 \leftarrow S_2 + 3S_3 \\ S_1 \leftarrow S_1 - 2S_3}} \left(\begin{array}{ccc|ccc} 1 & -1 & 0 & 1 & 0 & -2 \\ 0 & 1 & 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right) \xrightarrow{S_1 \leftarrow S_1 + S_2} \left(\begin{array}{ccc|ccc} 1 & 0 & 0 & 1 & 1 & 1 \\ 0 & 1 & 0 & 0 & 1 & 3 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{array}\right).$$
Tehát:
$$B^{-1} = \mathbf{\begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix}}.$$

**2. Ugyanez az adjungált képlettel:**
Felső háromszögmátrixként $\det B = 1 \cdot 1 \cdot 1 = 1$. Az előjeles aldeterminánsok:
- $B^*_{11} = 1$, $B^*_{12} = 0$, $B^*_{13} = 0$,
- $B^*_{21} = -\begin{vmatrix} -1 & 2 \\ 0 & 1 \end{vmatrix} = 1$, $B^*_{22} = 1$, $B^*_{23} = 0$,
- $B^*_{31} = +\begin{vmatrix} -1 & 2 \\ 1 & -3 \end{vmatrix} = 3 - 2 = 1$, $B^*_{32} = -\begin{vmatrix} 1 & 2 \\ 0 & -3 \end{vmatrix} = 3$, $B^*_{33} = 1$.
Transzponálva: $B^{-1} = \frac{1}{1}\operatorname{adj} B = \begin{pmatrix} 1 & 1 & 1 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix}$. ✓

::: elmelet
**Elméleti háttér — az inverz mátrix kiszámításának két módszere (összehasonlítás).**

1. **Gauss–Jordan-elimináció ($[A \mid I_n] \to [I_n \mid A^{-1}]$):**
   - *Miért működik?* Ha az $E_k \cdots E_1$ elemi sorművelet-sorozat az $A$ mátrixot az $I_n$ egységmátrixba viszi, akkor $(E_k \cdots E_1) A = I_n \implies E_k \cdots E_1 = A^{-1}$. Ugyanezeket a sorműveleteket a jobb oldali $I_n$ blokkon elvégezve $(E_k \cdots E_1) I_n = A^{-1}$ keletkezik.
   - *Műveletigény:* $\approx n^3$ alapművelet, ezért $n \ge 4$ esetén (és numerikus számításoknál) ez a messze leghatékonyabb eljárás.
2. **Adjungált mátrixos képlet ($A^{-1} = \frac{1}{\det A} \operatorname{adj} A$):**
   - *Előnye:* Explicit algebrai képletet ad az inverz minden egyes elemére ($(A^{-1})_{ij} = \frac{A^*_{ji}}{\det A}$). Kiválóan alkalmas:
     - $2 \times 2$-es és $3 \times 3$-as mátrixokra;
     - ha az inverznek **csak egyetlen elemét** kérdezik (mint a 7. feladatban);
     - paraméteres vagy szimbolikus mátrixok vizsgálatára;
     - elméleti bizonyításokra (mint a Cramer-szabály vagy a 10. feladatbeli unimoduláris egész mátrixok tétele).
:::
