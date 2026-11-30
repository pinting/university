# Algebra és számelmélet – 12. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Elem rendje:** Ha $\operatorname{lnko}(a, m) = 1$, az $a$ egész szám modulo $m$ vett **rendje** ($o_m(a)$) a legkisebb olyan $t \ge 1$ pozitív egész, amelyre $a^t \equiv 1 \pmod m$. Alaptulajdonságok: $a^u \equiv 1 \pmod m \iff o_m(a) \mid u$, így az Euler–Fermat-tétel ($a^{\varphi(m)} \equiv 1 \pmod m$) miatt mindig $o_m(a) \mid \varphi(m)$.
- **Primitív gyök:** Egy $g$ egész szám **primitív gyök** modulo $m$, ha $\operatorname{lnko}(g, m) = 1$ és $o_m(g) = \varphi(m)$. Ha $g$ primitív gyök modulo $m$, akkor a $g^0, g^1, \dots, g^{\varphi(m)-1}$ hatványok redukált maradékrendszert alkotnak modulo $m$ (azaz $\mathbb{Z}_m^\times$ ciklikus csoport), és összesen $\varphi(\varphi(m))$ darab inkongruens primitív gyök létezik modulo $m$. Primitív gyök pontosan az $m = 1, 2, 4, p^\alpha, 2p^\alpha$ modulusokra létezik ($p > 2$ páratlan prím, $\alpha \ge 1$).
- **Diszkrét logaritmus (index):** Ha $g$ primitív gyök modulo $m$ (speciálisan $m = p$ prím), és $\operatorname{lnko}(a, m) = 1$, akkor az $a$ elem $g$ alapú **indexe** ($\operatorname{ind}_g a$) az egyetlen olyan $0 \le k \le \varphi(m) - 1$ egész, amelyre $g^k \equiv a \pmod m$. Számolási szabályok modulo $\varphi(m)$:
  $$\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g a + \operatorname{ind}_g b \pmod{\varphi(m)}, \qquad \operatorname{ind}_g(a^k) \equiv k \cdot \operatorname{ind}_g a \pmod{\varphi(m)}.$$
- **Binom kongruenciák:** Ha $p$ prím, $k \ge 1$ és $p \nmid a$, akkor az $x^k \equiv a \pmod p$ kongruencia pontosan akkor oldható meg, ha:
  $$a^{\frac{p-1}{e}} \equiv 1 \pmod p, \qquad \text{ahol} \qquad e = \operatorname{lnko}(k, p - 1).$$
  Megoldhatóság esetén a kongruenciának pontosan $e$ darab inkongruens megoldása van modulo $p$.
- **Legendre-szimbólum és Euler-kritérium:** Ha $p > 2$ páratlan prím, akkor
  $$\left(\frac{a}{p}\right) = \begin{cases} +1, & \text{ha } p \nmid a \text{ és } a \text{ kvadratikus maradék modulo } p \text{ ($\exists x : x^2 \equiv a \pmod p$)}, \\ -1, & \text{ha } p \nmid a \text{ és } a \text{ kvadratikus nemmaradék modulo } p, \\ 0, & \text{ha } p \mid a. \end{cases}$$
  Teljesül az **Euler-féle kritérium**: $\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod p$, valamint a teljes multiplikativitás: $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$.
- **Kvadratikus reciprocitási tétel (Gauss):** Ha $p, q$ különböző páratlan prímek:
  $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}, \qquad \left(\frac{2}{p}\right) = (-1)^{\frac{p^2-1}{8}}, \qquad \left(\frac{p}{q}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{q-1}{2}} \left(\frac{q}{p}\right).$$
- **Jacobi-szimbólum:** Páratlan $P = p_1^{\alpha_1}\cdots p_k^{\alpha_k} > 1$ pozitív egész és $a \in \mathbb{Z}$ esetén $\left(\frac{a}{P}\right) = \prod_{i=1}^k \left(\frac{a}{p_i}\right)^{\alpha_i}$. Ha $\operatorname{lnko}(a, P) = 1$, a Jacobi-szimbólumra ugyanazok a redukciós, multiplikativitási, kiegészítési ($\left(\frac{-1}{P}\right)$, $\left(\frac{2}{P}\right)$) és reciprocitási ($\left(\frac{P}{Q}\right)$) képletek érvényesek, mint a Legendre-szimbólumra.

---

## 1. feladat

Határozzuk meg az alábbi elemrendeket: $o_{11}(3)$, $o_{13}(2)$, $o_{19}(3)$, $o_{32}(3)$, $o_{25}(3)$, $o_{100}(7)$.

**Megoldás.**

A rend alaptétele szerint minden $\operatorname{lnko}(a, m) = 1$ esetben $o_m(a) \mid \varphi(m)$, ezért nem kell minden kitevőt végigpróbálni: elegendő $\varphi(m)$ pozitív osztóit vizsgálni! Speciálisan: $o_m(a) = \varphi(m)$ (azaz $a$ primitív gyök) pontosan akkor teljesül, ha $\varphi(m)$ egyetlen $q$ prímosztójára sem áll fenn $a^{\varphi(m)/q} \equiv 1 \pmod m$.

1. **$o_{11}(3)$ meghatározása:**
   - Mivel $11$ prím, $\varphi(11) = 10 = 2 \cdot 5$. A lehetséges rendek ($10$ pozitív osztói): $1, 2, 5, 10$.
   - Számoljuk ki a hatványokat ezekre a kitevőkre modulo $11$:
     $$3^1 = 3 \not\equiv 1 \pmod{11}, \qquad 3^2 = 9 \equiv -2 \not\equiv 1 \pmod{11},$$
     $$3^5 = (3^2)^2 \cdot 3 \equiv (-2)^2 \cdot 3 = 12 \equiv 1 \pmod{11}.$$
   - A legkisebb pozitív kitevő, amelyre $1$-et kapunk, az $5$, tehát:
     $$\mathbf{o_{11}(3) = 5}.$$

2. **$o_{13}(2)$ meghatározása:**
   - Mivel $13$ prím, $\varphi(13) = 12 = 2^2 \cdot 3$. A lehetséges rendek: $1, 2, 3, 4, 6, 12$.
   - A $12$ maximális valódi osztói $12/2 = 6$ és $12/3 = 4$ (minden valódi osztó osztja a $4$-et vagy a $6$-ot!). Számoljuk ki a $2$ hatványait:
     $$2^2 = 4, \qquad 2^3 = 8, \qquad 2^4 = 16 \equiv 3 \not\equiv 1 \pmod{13},$$
     $$2^6 = (2^3)^2 = 64 = 5 \cdot 13 - 1 \equiv -1 \not\equiv 1 \pmod{13}.$$
   - Mivel sem $2^4 \equiv 1$, sem $2^6 \equiv 1$ nem teljesül, a rend nem oszthatja sem a $4$-et, sem a $6$-ot, így egyetlen valódi osztója sem lehet a $12$-nek! Tehát:
     $$\mathbf{o_{13}(2) = 12} \qquad (\text{a } 2 \text{ primitív gyök modulo } 13).$$

3. **$o_{19}(3)$ meghatározása:**
   - Mivel $19$ prím, $\varphi(19) = 18 = 2 \cdot 3^2$. A $18$ maximális valódi osztói $18/2 = 9$ és $18/3 = 6$.
   - Számoljuk ki a $3^3$, $3^6$ és $3^9$ hatványokat modulo $19$:
     $$3^3 = 27 \equiv 8 \pmod{19},$$
     $$3^6 = (3^3)^2 \equiv 8^2 = 64 = 3 \cdot 19 + 7 \equiv 7 \not\equiv 1 \pmod{19},$$
     $$3^9 = 3^6 \cdot 3^3 \equiv 7 \cdot 8 = 56 = 3 \cdot 19 - 1 \equiv -1 \not\equiv 1 \pmod{19}.$$
   - Mivel $3^6 \not\equiv 1$ és $3^9 \not\equiv 1 \pmod{19}$, a rend nem lehet a $18$ valódi osztója, tehát:
     $$\mathbf{o_{19}(3) = 18} \qquad (\text{a } 3 \text{ primitív gyök modulo } 19).$$

4. **$o_{32}(3)$ meghatározása:**
   - $\varphi(32) = \varphi(2^5) = 2^5 - 2^4 = 16 = 2^4$. A $16$ pozitív osztói a $2$ hatványai: $1, 2, 4, 8, 16$.
   - Sorozatos négyzetre emeléssel számoljuk ki a $3^{2^k} \bmod 32$ hatványokat:
     $$3^1 = 3 \not\equiv 1, \qquad 3^2 = 9 \not\equiv 1, \qquad 3^4 = 9^2 = 81 = 2 \cdot 32 + 17 \equiv 17 \not\equiv 1 \pmod{32},$$
     $$3^8 = (3^4)^2 \equiv 17^2 = (16 + 1)^2 = 256 + 32 + 1 = 9 \cdot 32 + 1 \equiv 1 \pmod{32}.$$
   - Tehát:
     $$\mathbf{o_{32}(3) = 8}.$$
   *(Megjegyzés: Modulo $2^\alpha$ ($\alpha \ge 3$) nem létezik primitív gyök, minden páratlan szám rendje legfeljebb $2^{\alpha-2} = \frac{\varphi(2^\alpha)}{2}$; $m = 32$-re a maximális elérhető rend $8$, amit a $3$ el is ér.)*

5. **$o_{25}(3)$ meghatározása:**
   - $\varphi(25) = \varphi(5^2) = 25 - 5 = 20 = 2^2 \cdot 5$. A $20$ maximális valódi osztói $20/2 = 10$ és $20/5 = 4$.
   - Számoljuk ki a $3^4$ és $3^{10}$ hatványokat modulo $25$:
     $$3^2 = 9, \qquad 3^4 = 81 = 3 \cdot 25 + 6 \equiv 6 \not\equiv 1 \pmod{25},$$
     $$3^{10} = (3^4)^2 \cdot 3^2 \equiv 6^2 \cdot 9 = 36 \cdot 9 \equiv 11 \cdot 9 = 99 = 4 \cdot 25 - 1 \equiv -1 \not\equiv 1 \pmod{25}.$$
   - Mivel sem $3^4$, sem $3^{10}$ nem kongruens $1$-gyel modulo $25$, a rend csak a $20$ lehet:
     $$\mathbf{o_{25}(3) = 20} \qquad (\text{a } 3 \text{ primitív gyök modulo } 25).$$

6. **$o_{100}(7)$ meghatározása:**
   - $\varphi(100) = \varphi(2^2 \cdot 5^2) = 2 \cdot 20 = 40$. Számoljuk ki a $7$ első néhány hatványát modulo $100$:
     $$7^1 = 7, \qquad 7^2 = 49, \qquad 7^3 = 343 \equiv 43 \pmod{100},$$
     $$7^4 = (7^2)^2 = 49^2 = (50 - 1)^2 = 2500 - 100 + 1 = 2401 \equiv 1 \pmod{100}.$$
   - Tehát:
     $$\mathbf{o_{100}(7) = 4}.$$

::: elmelet
**Elméleti háttér és bizonyítás — a rend alaptétele, a maximális valódi osztók tesztje és a $2^\alpha$ ($\alpha \ge 3$) modulusok.**

**1. Tétel (A rend alaptulajdonsága):** *Legyen $\operatorname{lnko}(a, m) = 1$, és jelölje $t = o_m(a)$ az $a$ modulo $m$ vett rendjét. Ekkor egy $u \ge 0$ egész számra:*
$$a^u \equiv 1 \pmod m \quad \Longleftrightarrow \quad o_m(a) \mid u.$$
*Speciálisan, mivel az Euler–Fermat-tétel szerint $a^{\varphi(m)} \equiv 1 \pmod m$, mindig teljesül, hogy **$o_m(a) \mid \varphi(m)$**!*

**Bizonyítás:**
- **($\impliedby$):** Ha $t = o_m(a) \mid u$, akkor $u = t \cdot q$ valamely $q \ge 0$ egészre, így $a^u = (a^t)^q \equiv 1^q = 1 \pmod m$.
- **($\implies$):** Tegyük fel, hogy $a^u \equiv 1 \pmod m$. Osszuk el $u$-t maradékosan $t = o_m(a)$-val:
  $$u = t \cdot q + r, \qquad \text{ahol} \qquad 0 \le r < t.$$
  Ekkor:
  $$1 \equiv a^u = a^{tq + r} = (a^t)^q \cdot a^r \equiv 1^q \cdot a^r = a^r \pmod m.$$
  Ha $r > 0$ lenne, akkor $r$ egy olyan pozitív egész lenne, amely szigorúan kisebb $t = o_m(a)$-nál ($1 \le r < t$) és mégis $a^r \equiv 1 \pmod m$, ami **ellentmond** annak, hogy $t$ a *legkisebb* ilyen pozitív kitevő!
  Tehát szükségszerűen $r = 0$, vagyis $t = o_m(a) \mid u$. $\blacksquare$

**2. Tétel (Maximális valódi osztók tesztje primitív gyökhöz):** *Egy $\operatorname{lnko}(g, m) = 1$ elem pontosan akkor primitív gyök modulo $m$ ($o_m(g) = \varphi(m)$), ha $\varphi(m)$ minden $q$ prímosztójára:*
$$g^{\varphi(m)/q} \not\equiv 1 \pmod m.$$
*Bizonyítás:* Ha $o_m(g) = d < \varphi(m)$ valódi osztója lenne $\varphi(m)$-nek, akkor az $\frac{\varphi(m)}{d} > 1$ hányadosnak lenne legalább egy $q$ prímosztója, így $d \mid \frac{\varphi(m)}{q}$ teljesülne, amiből az 1. Tétel szerint $g^{\varphi(m)/q} \equiv 1 \pmod m$ következne. Ha tehát egyik $\frac{\varphi(m)}{q}$ maximális valódi osztóra sem kapunk $1$-et, akkor $o_m(g)$ nem lehet valódi osztó, így $o_m(g) = \varphi(m)$. $\blacksquare$

**3. Tétel (Miért nincs primitív gyök modulo $2^\alpha$, ha $\alpha \ge 3$?):** *Minden $a$ páratlan egész számra és minden $\alpha \ge 3$ egészre:*
$$a^{2^{\alpha-2}} = a^{\frac{\varphi(2^\alpha)}{2}} \equiv 1 \pmod{2^\alpha}, \qquad \text{tehát } o_{2^\alpha}(a) \le 2^{\alpha-2} < 2^{\alpha-1} = \varphi(2^\alpha).$$
*Bizonyítás ($\alpha \ge 3$ szerinti teljes indukcióval):*
- *Alapeset ($\alpha = 3$, azaz $\bmod\ 8$):* Minden $a = 2k + 1$ páratlan szám négyzetére $a^2 = 4k(k+1) + 1 \equiv 1 \pmod 8$, mert $k(k+1)$ páros, tehát $a^{2^{3-2}} = a^2 \equiv 1 \pmod 8$.
- *Indukciós lépés ($\alpha \to \alpha + 1$):* Tegyük fel, hogy $a^{2^{\alpha-2}} \equiv 1 \pmod{2^\alpha}$, vagyis $a^{2^{\alpha-2}} = 1 + c \cdot 2^\alpha$ valamely $c \in \mathbb{Z}$-re. Emeljük mindkét oldalt négyzetre:
  $$a^{2^{\alpha-1}} = \left(a^{2^{\alpha-2}}\right)^2 = \left(1 + c \cdot 2^\alpha\right)^2 = 1 + c \cdot 2^{\alpha+1} + c^2 \cdot 2^{2\alpha} \equiv 1 \pmod{2^{\alpha+1}},$$
  mivel $\alpha \ge 3 \implies 2\alpha \ge \alpha + 3 > \alpha + 1$. $\blacksquare$
:::

---

## 2. feladat

Adjunk meg olyan egész számot, ami egyszerre primitív gyök modulo $10$ és modulo $13$ is.

**Megoldás.**

**Egy megfelelő szám például: $x = 7$** *(általánosan pedig minden olyan $x$ egész szám, amelyre $x \equiv 7, 13, 17, 33, 37, 63, 77 \text{ vagy } 83 \pmod{130}$).*

**Részletes levezetés:**
Határozzuk meg külön-külön az összes primitív gyököt modulo $10$, illetve modulo $13$:

1. **Primitív gyökök modulo $10$:**
   $\varphi(10) = \varphi(2 \cdot 5) = 4$. A $10$-hez relatív prím maradékok: $\{1, 3, 7, 9\}$ (és összesen $\varphi(\varphi(10)) = \varphi(4) = 2$ darab primitív gyök van modulo $10$):
   - $1^1 \equiv 1 \implies o_{10}(1) = 1 \neq 4$.
   - $9 \equiv -1 \pmod{10},\ 9^2 \equiv 1 \implies o_{10}(9) = 2 \neq 4$.
   - $3^2 = 9 \not\equiv 1 \pmod{10} \implies o_{10}(3) = 4$.
   - $7 \equiv -3 \pmod{10},\ 7^2 = 49 \equiv 9 \not\equiv 1 \pmod{10} \implies o_{10}(7) = 4$.
   Tehát a modulo $10$ primitív gyökök: **$3$ és $7 \pmod{10}$**.

2. **Primitív gyökök modulo $13$:**
   $\varphi(13) = 12$, így összesen $\varphi(\varphi(13)) = \varphi(12) = 4$ darab primitív gyök van modulo $13$.
   Az 1. feladatban már beláttuk, hogy **$g = 2$ primitív gyök modulo $13$** ($o_{13}(2) = 12$).
   Az összes primitív gyököt megkapjuk a $g^k = 2^k \bmod 13$ hatványokként, ahol $\operatorname{lnko}(k, 12) = 1$, azaz $k \in \{1, 5, 7, 11\}$:
   - $k = 1$: $2^1 \equiv \mathbf{2} \pmod{13}$,
   - $k = 5$: $2^5 = 32 = 2 \cdot 13 + 6 \equiv \mathbf{6} \pmod{13}$,
   - $k = 7$: $2^7 = 128 = 10 \cdot 13 - 2 \equiv \mathbf{11} \pmod{13}$,
   - $k = 11$: $2^{11} \equiv 2^{-1} \equiv \mathbf{7} \pmod{13}$ (mivel $2 \cdot 7 = 14 \equiv 1 \pmod{13}$).
   Tehát a modulo $13$ primitív gyökök: **$2, 6, 7, 11 \pmod{13}$**.

3. **Közös primitív gyök kiválasztása:**
   Összevetve a modulo $10$ primitív gyökök $\{3, 7\}$ és a modulo $13$ primitív gyökök $\{2, 6, 7, 11\}$ alapmaradékait, azonnal szembetűnik, hogy a **$7$** mindkét halmazban szerepel!
   Tehát **$x = 7$** egyszerre primitív gyök modulo $10$ és modulo $13$.

*(Megjegyzés: Mivel $\operatorname{lnko}(10, 13) = 1$, a kínai maradéktétel szerint a $\begin{cases} x \equiv a \pmod{10} & (a \in \{3, 7\}) \\ x \equiv b \pmod{13} & (b \in \{2, 6, 7, 11\}) \end{cases}$ kongruenciarendszernek mind a $2 \times 4 = 8$ darab $(a, b)$ párra létezik egyértelmű megoldása modulo $130$, és ezek adják az összes közös primitív gyököt.)*

::: elmelet
**Elméleti háttér és bizonyítás — hatvány rendje ($o_m(a^k)$) és a primitív gyökök száma ($\varphi(\varphi(m))$).**

**1. Tétel (Hatvány rendjének képlete):** *Legyen $\operatorname{lnko}(a, m) = 1$, és jelölje $t = o_m(a)$ az $a$ elem rendjét modulo $m$. Ekkor bármely $k \ge 1$ egész kitevőre az $a^k$ hatvány rendje:*
$$o_m(a^k) = \frac{t}{\operatorname{lnko}(t, k)} = \frac{o_m(a)}{\operatorname{lnko}(o_m(a), k)}.$$

**Bizonyítás:**
Jelölje $d = \operatorname{lnko}(t, k)$, és írjuk fel $t = d \cdot t_1$, $k = d \cdot k_1$, ahol $\operatorname{lnko}(t_1, k_1) = 1$. Azt kell belátnunk, hogy $o_m(a^k) = t_1 = \frac{t}{d}$, vagyis a legkisebb olyan $u \ge 1$ pozitív egész, amelyre $(a^k)^u \equiv 1 \pmod m$, éppen $u = t_1$.
Az 1. feladat elméleti hátterében bizonyított alaptétel szerint:
$$(a^k)^u = a^{k u} \equiv 1 \pmod m \iff t \mid k u \iff d \cdot t_1 \mid d \cdot k_1 u \iff t_1 \mid k_1 u.$$
Mivel $\operatorname{lnko}(t_1, k_1) = 1$, az euklideszi lemma szerint:
$$t_1 \mid k_1 u \iff t_1 \mid u.$$
A legkisebb olyan $u \ge 1$ pozitív egész pedig, amely osztható $t_1$-gyel, nyilván maga az $u = t_1 = \frac{t}{\operatorname{lnko}(t, k)}$ szám! $\blacksquare$

**2. Következmény (Az összes primitív gyök előállítása és száma):**
*Ha létezik egy $g$ primitív gyök modulo $m$ ($o_m(g) = \varphi(m)$), akkor:*
1. *A $g^0, g^1, g^2, \dots, g^{\varphi(m)-1}$ hatványok páronként inkongruensek, és kiadják az összes redukált maradékosztályt modulo $m$.*
2. *Egy $a \equiv g^k \pmod m$ ($0 \le k \le \varphi(m) - 1$) elem rendje $o_m(g^k) = \frac{\varphi(m)}{\operatorname{lnko}(\varphi(m), k)}$, így $g^k$ **pontosan akkor** primitív gyök modulo $m$, ha:*
   $$\operatorname{lnko}(k, \varphi(m)) = 1.$$
3. *Következésképpen modulo $m$ **pontosan $\varphi(\varphi(m))$ darab** inkongruens primitív gyök létezik!* $\blacksquare$
:::

---

## 3. feladat

Keressünk primitív gyököt $\bmod\ 19$, készítsünk indextáblázatot, majd oldjuk meg a $7x^{11} \equiv 5 \pmod{19}$ és az $5 \cdot 7^x \equiv 11 \pmod{19}$ *(házi feladat, határidő: dec. 8.)* kongruenciákat.

**Megoldás.**

### 1. Primitív gyök keresése modulo $19$
Mivel $19$ prím, $\varphi(19) = 18 = 2 \cdot 3^2$. A $18$ prímosztói $2$ és $3$, így a maximális valódi osztók $18/2 = 9$ és $18/3 = 6$.
Vizsgáljuk a legkisebb jelöltet, a $g = 2$ számot:
$$2^3 = 8, \qquad 2^6 = (2^3)^2 = 64 = 3 \cdot 19 + 7 \equiv 7 \not\equiv 1 \pmod{19},$$
$$2^9 = 2^6 \cdot 2^3 \equiv 7 \cdot 8 = 56 = 3 \cdot 19 - 1 \equiv -1 \not\equiv 1 \pmod{19}.$$
Mivel $2^6 \not\equiv 1 \pmod{19}$ és $2^9 \not\equiv 1 \pmod{19}$, azért $o_{19}(2) = 18$, tehát **$g = 2$ primitív gyök modulo $19$**. *(Megjegyzés: az 1. feladatban láttuk, hogy a $g = 3$ is primitív gyök modulo $19$; az alábbiakban a szokásos legkisebb $g = 2$ primitív gyökkel készítjük el az indextáblázatot.)*

---

### 2. Hatvány- és indextáblázat ($g = 2$ alapra, $\bmod\ 19$)
Számítsuk ki sorban a $2^j \bmod 19$ hatványokat $j = 0, 1, \dots, 17$-re (minden lépésben $2$-vel szorozva az előző maradékot, és $19$-et levonva, ha $\ge 19$; ráadásul $2^9 \equiv -1 \pmod{19}$ miatt a $j = 9, \dots, 17$ sor elemei egyszerűen az első sor elemeinek $19 - a$ ellentettjei!):

| $j$ (kitevő / index) | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
|---|---|---|---|---|---|---|---|---|---|
| $a \equiv 2^j \bmod 19$ | $1$ | $2$ | $4$ | $8$ | $16$ | $13$ | $7$ | $14$ | $9$ |

| $j$ (kitevő / index) | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ |
|---|---|---|---|---|---|---|---|---|---|
| $a \equiv 2^j \bmod 19$ | $18$ | $17$ | $15$ | $11$ | $3$ | $6$ | $12$ | $5$ | $10$ |

Rendezzük át a táblázatot az $a \in \{1, 2, \dots, 18\}$ maradékok szerinti növekvő sorrendbe, így megkapjuk a **$2$-es alapú indextáblázatot** ($\operatorname{ind}_2 a = j \iff 2^j \equiv a \pmod{19}$):

| $a$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ |
|---|---|---|---|---|---|---|---|---|---|
| $\operatorname{ind}_2 a$ | $0$ | $1$ | $13$ | $2$ | $16$ | $14$ | $6$ | $3$ | $8$ |

| $a$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ |
|---|---|---|---|---|---|---|---|---|---|
| $\operatorname{ind}_2 a$ | $17$ | $12$ | $15$ | $5$ | $7$ | $11$ | $4$ | $10$ | $9$ |

---

### 3. Az első kongruencia megoldása: $7x^{11} \equiv 5 \pmod{19}$
1. Mivel $x \equiv 0 \pmod{19}$ nem megoldás ($0 \not\equiv 5$), biztosan $\operatorname{lnko}(x, 19) = 1$, így vehetjük mindkét oldal $2$-es alapú diszkrét logaritmusát (indexét). **Vigázat:** az indexekre vonatkozó kongruencia modulusa **nem $19$, hanem $\varphi(19) = 18$**!
   $$\operatorname{ind}_2\big(7x^{11}\big) \equiv \operatorname{ind}_2 5 \pmod{18}$$
   $$\Longleftrightarrow \quad \operatorname{ind}_2 7 + 11 \cdot \operatorname{ind}_2 x \equiv \operatorname{ind}_2 5 \pmod{18}.$$
2. Helyettesítsük be az indextáblázatból kiolvasott $\operatorname{ind}_2 7 = 6$ és $\operatorname{ind}_2 5 = 16$ értékeket:
   $$6 + 11 \cdot \operatorname{ind}_2 x \equiv 16 \pmod{18} \implies 11 \cdot \operatorname{ind}_2 x \equiv 10 \pmod{18}.$$
3. Oldjuk meg ezt a lineáris kongruenciát $\operatorname{ind}_2 x$-re! Mivel $\operatorname{lnko}(11, 18) = 1$, pontosan egy megoldás van modulo $18$. A $11$ inverze modulo $18$ az $5$ (mivel $11 \cdot 5 = 55 = 3 \cdot 18 + 1 \equiv 1 \pmod{18}$), így mindkét oldalt $5$-tel megszorozva:
   $$\operatorname{ind}_2 x \equiv 5 \cdot 10 = 50 = 2 \cdot 18 + 14 \equiv 14 \pmod{18}.$$
4. Keressük vissza a hatványtáblázatból (vagy az indextáblázatból), melyik $x$ maradékhoz tartozik a $14$-es index:
   $$\operatorname{ind}_2 x = 14 \iff x \equiv 2^{14} \equiv \mathbf{6 \pmod{19}}.$$

---

### 4. A második kongruencia megoldása (házi feladat): $5 \cdot 7^x \equiv 11 \pmod{19}$
1. Vegyük mindkét oldal $2$-es alapú indexét modulo $\varphi(19) = 18$:
   $$\operatorname{ind}_2\big(5 \cdot 7^x\big) \equiv \operatorname{ind}_2 11 \pmod{18}$$
   $$\Longleftrightarrow \quad \operatorname{ind}_2 5 + x \cdot \operatorname{ind}_2 7 \equiv \operatorname{ind}_2 11 \pmod{18}.$$
2. Olvassuk le az indextáblázatból: $\operatorname{ind}_2 5 = 16$, $\operatorname{ind}_2 7 = 6$ és $\operatorname{ind}_2 11 = 12$:
   $$16 + 6x \equiv 12 \pmod{18} \implies 6x \equiv -4 \equiv 14 \pmod{18}.$$
3. Vizsgáljuk meg a kapott $6x \equiv 14 \pmod{18}$ lineáris kongruencia megoldhatóságát!
   Az $x$ együtthatójának és a $18$-as modulusnak a legnagyobb közös osztója:
   $$d = \operatorname{lnko}(6, 18) = 6.$$
   A jobb oldalon álló $14$ azonban **nem osztható $6$-tal** ($6 \nmid 14$)!
   Ezért a lineáris kongruenciának — és így az eredeti $5 \cdot 7^x \equiv 11 \pmod{19}$ exponenciális kongruenciának is — **nincs megoldása**.

*(Közvetlen magyarázat: A $7$ rendje modulo $19$: $o_{19}(7) = \frac{18}{\operatorname{lnko}(18, \operatorname{ind}_2 7)} = \frac{18}{\operatorname{lnko}(18, 6)} = 3$, tehát a $7^x$ hatványok csak $3$ különböző maradékot, az $\{1, 7, 11\}$ elemeket tudják felvenni modulo $19$, és ezek $5$-szörösei, $\{5, 16, 17\}$ között nem szerepel a $11$!)*

::: elmelet
**Elméleti háttér és bizonyítás — a diszkrét logaritmus azonosságai és a lineáris kongruenciák megoldhatósági tétele.**

**1. Tétel (A diszkrét logaritmus / index tulajdonságai):** *Legyen $g$ primitív gyök modulo $m$. Ekkor bármely $\operatorname{lnko}(a, m) = \operatorname{lnko}(b, m) = 1$ és $k \ge 0$ egészre:*
1. $g^u \equiv g^v \pmod m \iff u \equiv v \pmod{\varphi(m)}$;
2. $\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g a + \operatorname{ind}_g b \pmod{\varphi(m)}$;
3. $\operatorname{ind}_g(a^k) \equiv k \cdot \operatorname{ind}_g a \pmod{\varphi(m)}$.

*Bizonyítás:*
1. Ha $u \ge v$, akkor $\operatorname{lnko}(g^v, m) = 1$-gyel egyszerűsítve $g^u \equiv g^v \pmod m \iff g^{u-v} \equiv 1 \pmod m \iff o_m(g) = \varphi(m) \mid (u - v) \iff u \equiv v \pmod{\varphi(m)}$.
2. A definíció szerint $g^{\operatorname{ind}_g(ab)} \equiv ab \equiv g^{\operatorname{ind}_g a} \cdot g^{\operatorname{ind}_g b} = g^{\operatorname{ind}_g a + \operatorname{ind}_g b} \pmod m$. Az 1. pont szerint a két kitevő kongruens modulo $\varphi(m)$.
3. A 2. pontból $k$-ra vonatkozó teljes indukcióval azonnal adódik. $\blacksquare$
*(Algebrai jelentés: az $\operatorname{ind}_g \colon (\mathbb{Z}_m^\times, \cdot) \to (\mathbb{Z}_{\varphi(m)}, +)$ leképezés csoportizomorfizmus, amely a modulo $m$ szorzást modulo $\varphi(m)$ összeadássá, a hatványozást pedig szorzássá alakítja!)*

**2. Tétel (Lineáris kongruenciák megoldhatósága):** *Az $A x \equiv B \pmod M$ lineáris kongruencia **pontosan akkor** oldható meg, ha $d = \operatorname{lnko}(A, M) \mid B$. Megoldhatóság esetén a kongruencia ekvivalens az $\frac{A}{d} x \equiv \frac{B}{d} \pmod{\frac{M}{d}}$ kongruenciával, amelynek modulo $\frac{M}{d}$ pontosan $1$, az eredeti $M$ modulus szerint pedig **pontosan $d$ darab** inkongruens megoldása van.*
*Bizonyítás:* $Ax \equiv B \pmod M \iff \exists y \in \mathbb{Z} : Ax - My = B$. Mivel $d = \operatorname{lnko}(A, M)$ osztja a bal oldalt ($d \mid A$ és $d \mid M$), szükséges, hogy $d \mid B$ teljesüljön. Ha $d \mid B$, akkor $d$-vel végigosztva $\frac{A}{d} x \equiv \frac{B}{d} \pmod{\frac{M}{d}}$, ahol már $\operatorname{lnko}\left(\frac{A}{d}, \frac{M}{d}\right) = 1$, így $\frac{A}{d}$-nek van multiplikatív inverze modulo $\frac{M}{d}$, tehát $x \equiv x_0 \pmod{\frac{M}{d}}$ egyértelmű. Modulo $M$ ez az egyetlen modulo $\frac{M}{d}$ maradékosztály pontosan $d$ darab modulo $M$ maradékosztályra ($x_0 + j \cdot \frac{M}{d} \pmod M$, $j = 0, 1, \dots, d - 1$) bomlik. $\blacksquare$
:::

---

## 4. feladat

Hány megoldása van az $x^{12} \equiv 25 \pmod{37}$ kongruenciának?

**Megoldás.**

**A kongruenciának $0$ megoldása van (nem oldható meg).**

**Részletes levezetés:**
A modulus $p = 37$ prímszám, és $37 \nmid 25$. Ez egy $x^k \equiv a \pmod p$ alakú **binom kongruencia**, ahol $p = 37$, $k = 12$ és $a = 25$.
1. **A legnagyobb közös osztó ($e$) kiszámítása:**
   $$e = \operatorname{lnko}(k, p - 1) = \operatorname{lnko}(12, 36) = 12, \qquad \frac{p - 1}{e} = \frac{36}{12} = 3.$$
2. **A megoldhatósági feltétel ellenőrzése:**
   A binom kongruenciák megoldhatósági tétele szerint az $x^{12} \equiv 25 \pmod{37}$ kongruenciának pontosan akkor van megoldása (és ekkor $e = 12$ darab megoldása lenne), ha
   $$a^{\frac{p-1}{e}} = 25^3 \equiv 1 \pmod{37}.$$
   Számítsuk ki $25^3$ maradékát modulo $37$ (a számolás megkönnyítésére használjuk a $25 \equiv -12 \pmod{37}$ negatív maradékot):
   $$25^2 \equiv (-12)^2 = 144 = 4 \cdot 37 - 4 \equiv -4 \pmod{37},$$
   $$25^3 = 25^2 \cdot 25 \equiv (-4) \cdot (-12) = 48 = 1 \cdot 37 + 11 \equiv 11 \not\equiv 1 \pmod{37}.$$
3. **Következtetés:**
   Mivel $25^3 \equiv 11 \not\equiv 1 \pmod{37}$, a megoldhatósági feltétel nem teljesül, tehát a kongruenciának **$0$ megoldása van**. *(Ha külön tétel nélkül, közvetlenül érvelünk: bármely $x$ megoldásra $(x^{12})^3 = x^{36} \equiv 1 \pmod{37}$ kellene teljesüljön a kis Fermat-tétel szerint, míg a jobb oldal köbe $25^3 \equiv 11 \not\equiv 1 \pmod{37}$, ami ellentmondás!)*

::: elmelet
**Elméleti háttér és bizonyítás — a binom kongruenciák megoldhatóságának és megoldásszámának tétele.**

**Tétel (Binom kongruenciák tétele):** *Legyen $p$ prímszám, $k \ge 1$ pozitív egész, és $a \in \mathbb{Z}$ olyan, hogy $p \nmid a$. Legyen továbbá $e = \operatorname{lnko}(k, p - 1)$. Ekkor:*
1. *Az $x^k \equiv a \pmod p$ binom kongruencia **pontosan akkor** oldható meg, ha:*
   $$a^{\frac{p-1}{e}} \equiv 1 \pmod p.$$
2. *Ha ez a feltétel teljesül, akkor a kongruenciának **pontosan $e = \operatorname{lnko}(k, p - 1)$ darab** inkongruens megoldása van modulo $p$ (ellenkező esetben $0$ megoldása van).*

**Teljes bizonyítás (diszkrét logaritmus segítségével):**
Mivel $p$ prím, létezik egy $g$ primitív gyök modulo $p$. Mivel $p \nmid a$, bármely megoldásra $p \nmid x$, így vehetjük az $x^k \equiv a \pmod p$ kongruencia mindkét oldalának $g$ alapú indexét modulo $\varphi(p) = p - 1$:
$$x^k \equiv a \pmod p \quad \Longleftrightarrow \quad k \cdot \operatorname{ind}_g x \equiv \operatorname{ind}_g a \pmod{p - 1}.$$
Ez egy $A y \equiv B \pmod M$ alakú **lineáris kongruencia** az $y = \operatorname{ind}_g x \in \{0, 1, \dots, p - 2\}$ ismeretlenre, ahol $A = k$, $B = \operatorname{ind}_g a$ és $M = p - 1$!
A 3. feladat elméleti hátterében bizonyított lineáris kongruencia-tétel szerint:
- Ez a lineáris kongruencia **pontosan akkor** oldható meg, ha $e = \operatorname{lnko}(k, p - 1) \mid \operatorname{ind}_g a$;
- és amikor megoldható, akkor **pontosan $e$ darab** különböző $y = \operatorname{ind}_g x \in \{0, 1, \dots, p - 2\}$ megoldása van modulo $p - 1$. Mivel az $x \bmod p \mapsto \operatorname{ind}_g x \bmod (p - 1)$ hozzárendelés bijekció, ez pontosan $e$ darab inkongruens $x \pmod p$ megoldást jelent!

Már csak azt kell megmutatnunk, hogy az $e \mid \operatorname{ind}_g a$ oszthatósági feltétel ekvivalens az $a^{\frac{p-1}{e}} \equiv 1 \pmod p$ kongruenciával (amelynek az a hatalmas előnye, hogy **nem kell hozzá primitív gyököt és indexet keresni**!):
$$e \mid \operatorname{ind}_g a \iff \frac{\operatorname{ind}_g a}{e} \in \mathbb{Z} \iff \frac{p - 1}{e} \cdot \operatorname{ind}_g a \equiv 0 \pmod{p - 1} \iff \left(g^{\operatorname{ind}_g a}\right)^{\frac{p-1}{e}} \equiv g^0 = 1 \pmod p \iff a^{\frac{p-1}{e}} \equiv 1 \pmod p. \quad \blacksquare$$
:::

---

## 5. feladat

Mely $p$ prímszámokra és $k, a$ természetes számokra teljesül, hogy az $x^k \equiv a \pmod{p}$ kongruenciának pontosan $\frac{p-1}{2}$ megoldása van?

**Megoldás.**

Vizsgáljuk végig szisztematikusan az összes lehetséges esetet!

1. **A $p$ prímszám paritása:**
   A megoldások száma csak egész szám lehet, ezért $\frac{p-1}{2} \in \mathbb{Z}$ miatt $p - 1$ páros kell legyen, vagyis **$p > 2$ páratlan prímszám** (tehát $p = 2$-re sosincs megoldás, mert $\frac{2-1}{2} = \frac{1}{2} \notin \mathbb{Z}$). Ekkor $\frac{p-1}{2} \ge 1$.

2. **A $k = 0$ eset (ha a $0 \in \mathbb{N}$ megengedett):**
   $k = 0$ esetén a kongruencia $x^0 = 1 \equiv a \pmod p$, amelynek $a \not\equiv 1 \pmod p$ esetén $0$, $a \equiv 1 \pmod p$ esetén pedig $p - 1$ (vagy $0^0 = 1$ konvencióval $p$) megoldása van. Mivel $p > 2 \implies p - 1 > \frac{p-1}{2} > 0$, a **$k = 0$ eset soha nem ad $\frac{p-1}{2}$ megoldást**, tehát $k \ge 1$.

3. **Az $a \equiv 0 \pmod p$ ($p \mid a$) eset:**
   Ha $p \mid a$ és $k \ge 1$, akkor az $x^k \equiv 0 \pmod p$ kongruencia (mivel $p$ prím) pontosan akkor teljesül, ha $p \mid x$, azaz $x \equiv 0 \pmod p$. Tehát a kongruenciának **pontosan $1$ megoldása** van modulo $p$.
   Mikor egyenlő ez az $1$ megoldás $\frac{p-1}{2}$-vel?
   $$\frac{p - 1}{2} = 1 \iff p - 1 = 2 \iff \mathbf{p = 3}.$$
   Tehát **$p = 3$, tetszőleges $k \ge 1$ és $a \equiv 0 \pmod 3$** (azaz $3 \mid a$) egy érvényes megoldáscsalád!

4. **Az $a \not\equiv 0 \pmod p$ ($p \nmid a$) eset:**
   Ha $p > 2$ páratlan prím, $k \ge 1$ és $p \nmid a$, akkor a 4. feladat elméleti hátterében bizonyított binom kongruenciák tétele szerint a megoldások száma vagy $0$, vagy $e = \operatorname{lnko}(k, p - 1)$.
   Ahhoz tehát, hogy a megoldások száma pontosan $\frac{p-1}{2} \ge 1$ legyen, szükséges és elégséges, hogy:
   - **(i) A legnagyobb közös osztóra:**
     $$e = \operatorname{lnko}(k, p - 1) = \frac{p - 1}{2}.$$
     Mikor lesz $k$ és $p - 1 = 2 \cdot \frac{p-1}{2}$ legnagyobb közös osztója $\frac{p-1}{2}$? Pontosan akkor, ha $k$ osztható $\frac{p-1}{2}$-vel, de **nem** osztható $(p - 1)$-gyel, vagyis ha $k$ a $\frac{p-1}{2}$ páratlan többszöröse:
     $$k = (2m - 1) \cdot \frac{p - 1}{2} \quad (m \in \mathbb{N}^+) \qquad \Longleftrightarrow \qquad \mathbf{k \equiv \frac{p - 1}{2} \pmod{p - 1}}.$$
   - **(ii) A megoldhatósági feltételre ($a$-ra):**
     Mivel $\frac{p-1}{e} = \frac{p-1}{(p-1)/2} = 2$, a megoldhatóság szükséges és elégséges feltétele:
     $$a^{\frac{p-1}{e}} = a^2 \equiv 1 \pmod p \iff p \mid (a - 1)(a + 1) \iff \mathbf{a \equiv 1 \text{ vagy } a \equiv p - 1 \pmod p}.$$
     *(Megjegyzés: $p = 3$ esetén a $\pm 1 \bmod 3$ az $1$ és $2$ maradékokat adja, míg $k \equiv 1 \pmod 2$ a páratlan $k$-kat.)*

**Végső válasz összefoglalva:**
Az $x^k \equiv a \pmod p$ kongruenciának pontosan akkor van $\frac{p-1}{2}$ megoldása, ha:
1. **$p > 2$ tetszőleges páratlan prím**, **$k \equiv \frac{p-1}{2} \pmod{p - 1}$** (azaz $k$ a $\frac{p-1}{2}$ páratlan többszöröse), és **$a \equiv \pm 1 \pmod p$**;
2. vagy **$p = 3$**, **$k \ge 1$ tetszőleges pozitív egész**, és **$a \equiv 0 \pmod 3$** ($3 \mid a$).

::: elmelet
**Elméleti háttér és bizonyítás — a $k$-adik hatványozás mint csoporthomomorfizmus a $\mathbb{Z}_p^\times$ csoportban.**

Tekintsük a $\phi_k \colon \mathbb{Z}_p^\times \to \mathbb{Z}_p^\times$, $\phi_k(x) = x^k \bmod p$ leképezést!
Mivel $(xy)^k = x^k y^k$, a $\phi_k$ leképezés a $(p - 1)$ elemű $\mathbb{Z}_p^\times$ multiplikatív csoport önmagába vett **csoporthomomorfizmusa**.
1. **A magtér ($\operatorname{Ker}(\phi_k)$):** Azok az $x \in \mathbb{Z}_p^\times$ elemek, amelyekre $x^k \equiv 1 \pmod p$. A binom kongruenciák tétele szerint ($a = 1$-re $1^{(p-1)/e} = 1$ mindig teljesül!) a magtér elemszáma $|\operatorname{Ker}(\phi_k)| = e = \operatorname{lnko}(k, p - 1)$.
2. **A képtér ($\operatorname{Im}(\phi_k)$, a $k$-adik hatványmaradékok részcsoportja):** A homomorfizmustétel (Lagrange-tétel) szerint minden $a \in \operatorname{Im}(\phi_k)$ elemnek pontosan $|\operatorname{Ker}(\phi_k)| = e$ darab ősképe van (a $\operatorname{Ker}(\phi_k)$ mellékosztályai), így a $k$-adik hatványmaradékok száma:
   $$\big|\operatorname{Im}(\phi_k)\big| = \frac{|\mathbb{Z}_p^\times|}{|\operatorname{Ker}(\phi_k)|} = \frac{p - 1}{e}.$$
Az 5. feladatban $|\operatorname{Ker}(\phi_k)| = e = \frac{p-1}{2}$ volt előírva, amiből azonnal látszik, hogy a képtér elemszáma $|\operatorname{Im}(\phi_k)| = \frac{p-1}{(p-1)/2} = \mathbf{2}$, a $\mathbb{Z}_p^\times$ csoport egyetlen $2$ elemű részcsoportja pedig az $\{1, -1\} = \{1, p - 1\}$! $\blacksquare$
:::

---

## 6. feladat

Számítsuk ki a következő Legendre-szimbólumokat:
$$\left(\frac{85}{103}\right), \qquad \left(\frac{29}{79}\right), \qquad \left(\frac{-42}{61}\right).$$

**Megoldás.**

A számolások során a Legendre-szimbólum négy alapszabályát használjuk:
- **Redukció modulo $p$:** ha $a \equiv b \pmod p$, akkor $\left(\frac{a}{p}\right) = \left(\frac{b}{p}\right)$;
- **Multiplikativitás:** $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$ (így különösen $\left(\frac{c^2}{p}\right) = 1$, ha $p \nmid c$);
- **Kiegészítési tételek:**
  $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}} = \begin{cases} +1, & p \equiv 1 \pmod 4, \\ -1, & p \equiv 3 \pmod 4, \end{cases} \qquad \left(\frac{2}{p}\right) = (-1)^{\frac{p^2-1}{8}} = \begin{cases} +1, & p \equiv \pm 1 \pmod 8, \\ -1, & p \equiv \pm 3 \pmod 8; \end{cases}$$
- **Gauss-féle kvadratikus reciprocitási tétel ($p \neq q$ páratlan prímekre):**
  $$\left(\frac{p}{q}\right) = \begin{cases} +\left(\frac{q}{p}\right), & \text{ha } p \equiv 1 \pmod 4 \text{ VAGY } q \equiv 1 \pmod 4, \\ -\left(\frac{q}{p}\right), & \text{ha } p \equiv 3 \pmod 4 \text{ ÉS } q \equiv 3 \pmod 4. \end{cases}$$

---

### 1. $\left(\dfrac{85}{103}\right)$ kiszámítása
1. Bontsuk prímtényezőkre a számlálót: $85 = 5 \cdot 17$. A multiplikativitás szerint:
   $$\left(\frac{85}{103}\right) = \left(\frac{5}{103}\right)\left(\frac{17}{103}\right).$$
2. Mivel $5 \equiv 1 \pmod 4$ és $17 \equiv 1 \pmod 4$ (mindkettő $4k + 1$ alakú prím!), a kvadratikus reciprocitási tétel szerint egyik megfordításnál sincs előjelváltás:
   $$\left(\frac{5}{103}\right) = +\left(\frac{103}{5}\right) = \left(\frac{3}{5}\right), \qquad \left(\frac{17}{103}\right) = +\left(\frac{103}{17}\right) = \left(\frac{1}{17}\right)$$
   (mivel $103 = 20 \cdot 5 + 3 \equiv 3 \pmod 5$ és $103 = 6 \cdot 17 + 1 \equiv 1 \pmod{17}$).
3. Értékeljük ki a két egyszerű szimbólumot:
   - $\left(\frac{3}{5}\right) = -1$ (mert modulo $5$ a nem nulla négyzetek $1^2 = 1$ és $2^2 = 4$, a $3$ nem szerepel köztük; vagy reciprocitással $\left(\frac{3}{5}\right) = \left(\frac{5}{3}\right) = \left(\frac{2}{3}\right) = -1$).
   - $\left(\frac{1}{17}\right) = \left(\frac{1^2}{17}\right) = +1$.
4. Összeszorozva:
   $$\left(\frac{85}{103}\right) = (-1) \cdot (+1) = \mathbf{-1}.$$

---

### 2. $\left(\dfrac{29}{79}\right)$ kiszámítása
1. A $29$ és a $79$ is páratlan prímszám. Mivel $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 4$, a reciprocitási tétellel előjelváltás nélkül megfordíthatjuk, majd redukálhatjuk ($79 = 2 \cdot 29 + 21 \equiv 21 \pmod{29}$):
   $$\left(\frac{29}{79}\right) = +\left(\frac{79}{29}\right) = \left(\frac{21}{29}\right).$$
2. Bontsuk prímtényezőkre a $21 = 3 \cdot 7$ számlálót:
   $$\left(\frac{21}{29}\right) = \left(\frac{3}{29}\right)\left(\frac{7}{29}\right).$$
3. Mivel a nevező továbbra is $29 \equiv 1 \pmod 4$, mindkét szimbólum előjelváltás nélkül megfordítható:
   - $\left(\frac{3}{29}\right) = +\left(\frac{29}{3}\right) = \left(\frac{2}{3}\right) = -1$ (mivel $29 = 9 \cdot 3 + 2 \equiv 2 \pmod 3$, és $3 \equiv 3 \pmod 8$).
   - $\left(\frac{7}{29}\right) = +\left(\frac{29}{7}\right) = \left(\frac{1}{7}\right) = +1$ (mivel $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 7$).
4. Összeszorozva:
   $$\left(\frac{29}{79}\right) = (-1) \cdot (+1) = \mathbf{-1}.$$

---

### 3. $\left(\dfrac{-42}{61}\right)$ kiszámítása
1. Bontsuk prímtényezőkre a számlálót: $-42 = (-1) \cdot 2 \cdot 3 \cdot 7$. A multiplikativitás szerint:
   $$\left(\frac{-42}{61}\right) = \left(\frac{-1}{61}\right)\left(\frac{2}{61}\right)\left(\frac{3}{61}\right)\left(\frac{7}{61}\right).$$
2. Számítsuk ki külön-külön a négy tényezőt (megfigyelve, hogy $61 = 4 \cdot 15 + 1 \equiv 1 \pmod 4$ és $61 = 8 \cdot 7 + 5 \equiv 5 \equiv -3 \pmod 8$):
   - **1. tényező:** $\left(\frac{-1}{61}\right) = +1$, mert $61 \equiv 1 \pmod 4$.
   - **2. tényező:** $\left(\frac{2}{61}\right) = -1$, mert $61 \equiv 5 \pmod 8$.
   - **3. tényező:** Mivel $61 \equiv 1 \pmod 4$, nincs előjelváltás:
     $$\left(\frac{3}{61}\right) = +\left(\frac{61}{3}\right) = \left(\frac{1}{3}\right) = +1 \qquad (61 = 20 \cdot 3 + 1).$$
   - **4. tényező:** Mivel $61 \equiv 1 \pmod 4$, majd a redukció után $5 \equiv 1 \pmod 4$, egyik megfordításnál sincs előjelváltás:
     $$\left(\frac{7}{61}\right) = +\left(\frac{61}{7}\right) = \left(\frac{5}{7}\right) = +\left(\frac{7}{5}\right) = \left(\frac{2}{5}\right) = -1 \qquad (\text{mivel } 5 \equiv 5 \pmod 8).$$
3. A négy tényezőt összeszorozva:
   $$\left(\frac{-42}{61}\right) = (+1) \cdot (-1) \cdot (+1) \cdot (-1) = \mathbf{+1}.$$

::: elmelet
**Elméleti háttér és bizonyítás — az Euler-kritérium és a Gauss-lemma.**

**1. Tétel (Euler-féle kritérium):** *Legyen $p > 2$ páratlan prím, és $a \in \mathbb{Z}$ olyan, hogy $p \nmid a$. Ekkor:*
$$\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod p.$$

**Bizonyítás:**
A kis Fermat-tétel szerint $a^{p-1} \equiv 1 \pmod p$, vagyis $p \mid (a^{p-1} - 1) = \left(a^{\frac{p-1}{2}} - 1\right)\left(a^{\frac{p-1}{2}} + 1\right)$. Mivel $p$ prím, $a^{\frac{p-1}{2}} \equiv +1 \text{ vagy } -1 \pmod p$ (és a két eset kizárja egymást, mert $p > 2 \implies 1 \not\equiv -1 \pmod p$).
- *Ha $a$ kvadratikus maradék ($\left(\frac{a}{p}\right) = +1$):* Ekkor létezik $x_0$ ($p \nmid x_0$), amelyre $x_0^2 \equiv a \pmod p$. Emeljük ezt $\frac{p-1}{2}$-edik hatványra, és használjuk a kis Fermat-tételt $x_0$-ra:
  $$a^{\frac{p-1}{2}} \equiv \left(x_0^2\right)^{\frac{p-1}{2}} = x_0^{p-1} \equiv +1 = \left(\frac{a}{p}\right) \pmod p.$$
- *Ha $a$ kvadratikus nemmaradék ($\left(\frac{a}{p}\right) = -1$):* Az $y^{\frac{p-1}{2}} - 1 \equiv 0 \pmod p$ polinomkongruenciának a $\mathbb{Z}_p$ testben legfeljebb $\frac{p-1}{2}$ darab gyöke lehet. Mivel azonban az összesen $\frac{p-1}{2}$ darab kvadratikus maradék mindegyike gyöke ennek a kongruenciának, az összes gyököt kimerítik! Ezért egyetlen kvadratikus nemmaradékra sem lehet $a^{\frac{p-1}{2}} \equiv +1 \pmod p$, így csak a másik lehetőség, $a^{\frac{p-1}{2}} \equiv -1 = \left(\frac{a}{p}\right) \pmod p$ állhat fenn! $\blacksquare$
*(Második bizonyítás a 4. feladat binom kongruencia-tételéből: az $x^2 \equiv a \pmod p$ kongruenciában $k = 2$, $e = \operatorname{lnko}(2, p - 1) = 2$, így a megoldhatóság szükséges és elégséges feltétele pontosan az $a^{\frac{p-1}{2}} \equiv 1 \pmod p$ kongruencia!)*

**2. Következmények az Euler-kritériumból:**
- *Multiplikativitás:* $\left(\frac{ab}{p}\right) \equiv (ab)^{\frac{p-1}{2}} = a^{\frac{p-1}{2}} b^{\frac{p-1}{2}} \equiv \left(\frac{a}{p}\right)\left(\frac{b}{p}\right) \pmod p$, és mivel mindkét oldal $\pm 1$ értékű és $p > 2$, valódi egyenlőség áll fenn: $\left(\frac{ab}{p}\right) = \left(\frac{a}{p}\right)\left(\frac{b}{p}\right)$.
- *Első kiegészítési tétel:* $a = -1$ választással $\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}$.
:::

---

## 7. feladat

Bizonyítsuk be, hogy ha $p > 2$ egy prímszám és $g$ egy primitív gyök modulo $p$, akkor $g$ biztosan nem lehet kvadratikus maradék modulo $p$. Igaz-e az állítás megfordítása?

**Megoldás.**

### 1. Az állítás bizonyítása ($g$ primitív gyök $\implies g$ kvadratikus nemmaradék)

**1. bizonyítás (az Euler-kritériummal és a rend definíciójával):**
Mivel $g$ primitív gyök modulo $p$, a rendje $o_p(g) = \varphi(p) = p - 1$.
A rend definíciója szerint $p - 1$ a *legkisebb* olyan pozitív kitevő, amelyre $g$-nek a hatványa $1$-gyel kongruens modulo $p$. Mivel $p > 2$ páratlan prím, az $1 \le \frac{p-1}{2} < p - 1$ kitevő szigorúan kisebb $(p - 1)$-nél, ezért:
$$g^{\frac{p-1}{2}} \not\equiv 1 \pmod p.$$
Az Euler-féle kritérium szerint azonban $\left(\frac{g}{p}\right) \equiv g^{\frac{p-1}{2}} \pmod p$, így $\left(\frac{g}{p}\right) \neq +1$, tehát szükségszerűen:
$$\left(\frac{g}{p}\right) = -1 \qquad \left(\text{és } g^{\frac{p-1}{2}} \equiv -1 \pmod p\right),$$
vagyis $g$ **kvadratikus nemmaradék** modulo $p$. $\blacksquare$

**2. bizonyítás (indirekt úton):**
Tegyük fel indirekt, hogy $g$ kvadratikus maradék modulo $p$, azaz létezik olyan $x$ egész ($p \nmid x$), amelyre $g \equiv x^2 \pmod p$. Ekkor a kis Fermat-tétel ($x^{p-1} \equiv 1 \pmod p$) szerint:
$$g^{\frac{p-1}{2}} \equiv \left(x^2\right)^{\frac{p-1}{2}} = x^{p-1} \equiv 1 \pmod p,$$
amiből $o_p(g) \le \frac{p-1}{2} < p - 1$ következne, ellentmondva annak, hogy $g$ primitív gyök! $\blacksquare$

---

### 2. Az állítás megfordítása: Igaz-e, hogy minden kvadratikus nemmaradék primitív gyök?

**Nem igaz** (általános $p > 2$ prímszámra a megfordítás hamis).

**Konkrét ellenpélda ($p = 7$, $a = 6 \equiv -1 \pmod 7$):**
- Mivel $p = 7 \equiv 3 \pmod 4$, az első kiegészítési tétel szerint $\left(\frac{6}{7}\right) = \left(\frac{-1}{7}\right) = (-1)^{\frac{7-1}{2}} = (-1)^3 = -1$, tehát az **$a = 6$ kvadratikus nemmaradék modulo $7$**.
- Ugyanakkor $6^2 \equiv (-1)^2 = 1 \pmod 7$, így a $6$ rendje modulo $7$ csupán **$o_7(6) = 2 < 6 = \varphi(7)$**, tehát a $6$ **nem primitív gyök** modulo $7$!
*(Hasonlóan bármely $p = 4k + 3 > 3$ prímszámra az $a = p - 1 \equiv -1 \pmod p$ elem kvadratikus nemmaradék, de a rendje mindig csak $o_p(-1) = 2 < p - 1$, így soha nem primitív gyök!)*

::: elmelet
**Elméleti háttér és bizonyítás — pontosan mely $p$ prímszámokra igaz mégis a megfordítás (Fermat-prímek)?**

Vizsgáljuk meg egy rögzített $g$ primitív gyök segítségével, mely elemek a kvadratikus maradékok, melyek a nemmaradékok, és melyek a primitív gyökök modulo $p$!
Bármely $a \in \{1, 2, \dots, p - 1\}$ elem egyértelműen írható fel $a \equiv g^k \pmod p$ alakban ($k = \operatorname{ind}_g a \in \{0, 1, \dots, p - 2\}$):
1. **$a \equiv g^k$ pontosan akkor kvadratikus maradék, ha $k$ páros**, és **pontosan akkor kvadratikus nemmaradék, ha $k$ páratlan**!
   *Bizonyítás:* Ha $k = 2m$ páros, akkor $a \equiv (g^m)^2$ négyzetszám; ha pedig $a \equiv x^2 \equiv (g^m)^2 = g^{2m} \pmod p$, akkor $k \equiv 2m \pmod{p - 1}$, és mivel $p - 1$ páros, $k$ is páros. Ezért a $\{0, 1, \dots, p - 2\}$ indexek közül a $\frac{p-1}{2}$ darab páros index adja a kvadratikus maradékokat, a $\frac{p-1}{2}$ darab páratlan index pedig a kvadratikus nemmaradékokat!
2. **$a \equiv g^k$ pontosan akkor primitív gyök, ha $\operatorname{lnko}(k, p - 1) = 1$** (2. feladat elméleti háttere). Mivel $p - 1$ páros, minden $\operatorname{lnko}(k, p - 1) = 1$ index szükségszerűen páratlan (ez egy újabb bizonyítás arra, hogy minden primitív gyök kvadratikus nemmaradék!).

**Tétel:** *Egy $p > 2$ páratlan prím esetén **minden** kvadratikus nemmaradék pontosan akkor primitív gyök modulo $p$, ha $\varphi(p - 1) = \frac{p - 1}{2}$, vagyis ha $p - 1 = 2^m$ kettőhatvány, azaz **$p = 2^m + 1$ Fermat-féle prímszám** (pl. $p = 3, 5, 17, 257, 65537$)!*
*Bizonyítás:* Minden kvadratikus nemmaradék (minden páratlan $k$ index) pontosan akkor ad primitív gyököt ($\operatorname{lnko}(k, p - 1) = 1$), ha $p - 1$-nek nincs páratlan prímosztója, azaz $p - 1 = 2^m$! $\blacksquare$
:::

---

## 8. feladat

Határozzuk meg, hogy mely $p > 3$ prímszámokra lesz a $-3$ kvadratikus maradék.

**Megoldás.**

**A $-3$ pontosan azokra a $p > 3$ prímszámokra kvadratikus maradék modulo $p$, amelyekre $p \equiv 1 \pmod 3$ (azaz $p = 6k + 1$ alakú prím, pl. $p = 7, 13, 19, 31, 37, 43, \dots$).**

**Részletes levezetés a kvadratikus reciprocitási tétellel:**
Mivel $p > 3$ prímszám, $p$ páratlan és $p \nmid -3$, így a $-3$ pontosan akkor kvadratikus maradék modulo $p$, ha a $\left(\frac{-3}{p}\right)$ Legendre-szimbólum értéke $+1$.
1. **Bontsuk szét a számlálót a multiplikativitással:**
   $$\left(\frac{-3}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{3}{p}\right).$$
2. **Alkalmazzuk az első kiegészítési tételt és a kvadratikus reciprocitási tételt:**
   - Az első tényezőre:
     $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}.$$
   - A második tényezőre (mivel $3$ és $p$ különböző páratlan prímek, és $\frac{3-1}{2} = 1$):
     $$\left(\frac{3}{p}\right) = (-1)^{\frac{3-1}{2}\cdot\frac{p-1}{2}} \left(\frac{p}{3}\right) = (-1)^{\frac{p-1}{2}} \left(\frac{p}{3}\right).$$
3. **Szorozzuk össze a két tényezőt:**
   Mivel $\left((-1)^{\frac{p-1}{2}}\right)^2 = (-1)^{p-1} = +1$ (hiszen $p - 1$ páros!), a két előjeltényező pontosan kiejti egymást:
   $$\left(\frac{-3}{p}\right) = (-1)^{\frac{p-1}{2}} \cdot (-1)^{\frac{p-1}{2}} \left(\frac{p}{3}\right) = \left(\frac{p}{3}\right).$$
4. **Értékeljük ki a $\left(\frac{p}{3}\right)$ Legendre-szimbólumot a $p$ szám $3$-mal való osztási maradéka szerint:**
   Mivel $p > 3$ prímszám, $3 \nmid p$, így $p \equiv 1 \text{ vagy } 2 \pmod 3$:
   - Ha **$p \equiv 1 \pmod 3$**: $\left(\frac{p}{3}\right) = \left(\frac{1}{3}\right) = \mathbf{+1}$ (tehát $-3$ kvadratikus maradék).
   - Ha **$p \equiv 2 \pmod 3$**: $\left(\frac{p}{3}\right) = \left(\frac{2}{3}\right) = \mathbf{-1}$ (tehát $-3$ kvadratikus nemmaradék).

*(Mivel minden $p > 3$ prímszám páratlan, a $p \equiv 1 \pmod 3$ feltétel a kínai maradéktétel szerint ekvivalens a **$p \equiv 1 \pmod 6$**, azaz $p = 6k + 1$ alakkal.)* $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — elemi bizonyítás a kvadratikus reciprocitási tétel nélkül (harmadik egységgyökökkel)!**

Miért függ a $-3$ kvadratikus maradék volta kizárólag attól, hogy $3 \mid (p - 1)$ (azaz $p \equiv 1 \pmod 3$)? Ezt a kvadratikus reciprocitási tétel felhasználása nélkül, pusztán a **harmadik egységgyökök (elemrend)** segítségével is gyönyörűen beláthatjuk!

**Elemi bizonyítás:**
Tekintsük az $x^2 \equiv -3 \pmod p$ kongruenciát ($p > 3$ prím).
Végezzük el az $x \equiv 2y + 1 \pmod p$ helyettesítést (mivel $p > 2$, a $2$ invertálható modulo $p$, így $y \equiv (x - 1)\cdot 2^{-1} \pmod p$ bijektív változócsere $x$ és $y$ között!):
$$x^2 \equiv -3 \pmod p \iff (2y + 1)^2 + 3 \equiv 0 \pmod p \iff 4y^2 + 4y + 4 \equiv 0 \pmod p \iff y^2 + y + 1 \equiv 0 \pmod p$$
(ahol az utolsó lépésben egyszerűsítettünk a $p$-hez relatív prím $4$-gyel).
Mikor van megoldása az $y^2 + y + 1 \equiv 0 \pmod p$ kongruenciának?
Mivel $y^3 - 1 = (y - 1)(y^2 + y + 1)$, és $y \equiv 1 \pmod p$ esetén $y^2 + y + 1 = 3 \not\equiv 0 \pmod p$ (hiszen $p > 3$), az $y^2 + y + 1 \equiv 0 \pmod p$ kongruencia megoldásai **pontosan a modulo $p$ vett $3$ rendű elemek** ($o_p(y) = 3$)!
- **Ha $p \equiv 1 \pmod 3$ (azaz $3 \mid p - 1$):** Egy $g$ primitív gyökre az $y \equiv g^{\frac{p-1}{3}} \pmod p$ elem rendje pontosan $o_p(y) = 3$, tehát van megoldás ($x \equiv 2g^{\frac{p-1}{3}} + 1 \pmod p$ négyzetre emelve $-3$-at ad)!
- **Ha $p \equiv 2 \pmod 3$ (azaz $3 \nmid p - 1$):** A rend alaptétele szerint minden elem rendje osztója $\varphi(p) = p - 1$-nek. Mivel $3 \nmid (p - 1)$, nem létezhet $3$ rendű elem modulo $p$, így nincs megoldás! $\blacksquare$
:::

---

## 9. feladat

Jelölje $p$ egy páratlan prímszámot. Mutassuk meg, hogy az $ax^2 + bx + c \equiv 0 \pmod{p}$ másodfokú kongruenciának (ahol $p \nmid a$) a megoldásszáma pontosan
$$1 + \left(\frac{b^2 - 4ac}{p}\right).$$

**Megoldás.**

**Bizonyítás (teljes négyzetté alakítással):**

1. **Ekvivalens átalakítás teljes négyzetté:**
   Mivel $p > 2$ páratlan prím és a feltétel szerint $p \nmid a$, azért $\operatorname{lnko}(4a, p) = 1$ (a $4a$ invertálható modulo $p$).
   Ezért az $ax^2 + bx + c \equiv 0 \pmod p$ kongruencia mindkét oldalát $4a$-val megszorozva vele **ekvivalens** (ugyanazon megoldáshalmazzal rendelkező) kongruenciát kapunk:
   $$4a^2 x^2 + 4ab x + 4ac \equiv 0 \pmod p.$$
   Vegyük észre, hogy $(2ax + b)^2 = 4a^2 x^2 + 4ab x + b^2$. Adjunk hozzá tehát mindkét oldalhoz $b^2 - 4ac$-t:
   $$(2ax + b)^2 \equiv b^2 - 4ac \pmod p.$$

2. **Bijektív változócsere ($y = 2ax + b$):**
   Jelöljük a diszkriminánst $D = b^2 - 4ac$-vel.
   Mivel $\operatorname{lnko}(2a, p) = 1$, az $x \bmod p \mapsto y = (2ax + b) \bmod p$ leképezés **bijekció** a modulo $p$ maradékosztályok $\mathbb{Z}_p$ halmazán (inverze $x \equiv (2a)^{-1}(y - b) \pmod p$).
   Ezért az eredeti $ax^2 + bx + c \equiv 0 \pmod p$ kongruencia modulo $p$ vett megoldásainak száma pontosan megegyezik az
   $$y^2 \equiv D \pmod p$$
   tiszta másodfokú kongruencia modulo $p$ vett megoldásainak számával!

3. **A három eset vizsgálata a $D = b^2 - 4ac$ diszkrimináns szerint:**
   - **1. eset: $p \mid D$ ($D \equiv 0 \pmod p$).**
     Ekkor a Legendre-szimbólum definíciója szerint $\left(\frac{D}{p}\right) = 0$, így a képlet értéke $1 + \left(\frac{D}{p}\right) = 1 + 0 = 1$.
     A kongruencia ekkor $y^2 \equiv 0 \pmod p$, amelynek (mivel $p$ prím) egyetlen megoldása az $y \equiv 0 \pmod p$ (azaz $x \equiv -b(2a)^{-1} \pmod p$). A megoldások száma valóban **$1$**.
   - **2. eset: $p \nmid D$ és $D$ kvadratikus maradék modulo $p$.**
     Ekkor $\left(\frac{D}{p}\right) = +1$, így a képlet értéke $1 + \left(\frac{D}{p}\right) = 1 + 1 = 2$.
     A kvadratikus maradék definíciója szerint létezik olyan $y_0 \not\equiv 0 \pmod p$, amelyre $y_0^2 \equiv D \pmod p$. Ekkor:
     $$y^2 \equiv D \equiv y_0^2 \pmod p \iff p \mid (y^2 - y_0^2) = (y - y_0)(y + y_0) \iff y \equiv y_0 \text{ vagy } y \equiv -y_0 \pmod p.$$
     Mivel $p > 2$ páratlan prím és $p \nmid y_0$, az $y_0$ és $-y_0$ maradékosztályok **különbözők** (hiszen $y_0 \equiv -y_0 \pmod p \implies 2y_0 \equiv 0 \pmod p \implies p \mid y_0$ lenne, ami ellentmondás!).
     Tehát a megoldások száma valóban **$2$**.
   - **3. eset: $p \nmid D$ és $D$ kvadratikus nemmaradék modulo $p$.**
     Ekkor $\left(\frac{D}{p}\right) = -1$, így a képlet értéke $1 + \left(\frac{D}{p}\right) = 1 + (-1) = 0$.
     A kvadratikus nemmaradék definíciója szerint az $y^2 \equiv D \pmod p$ kongruenciának nincs megoldása, tehát a megoldások száma valóban **$0$**.

Mindhárom esetben a megoldások száma pontosan $1 + \left(\frac{b^2 - 4ac}{p}\right)$. $\blacksquare$

::: elmelet
**Elméleti háttér — a moduláris másodfokú megoldóképlet és miért nem működik $p = 2$-re.**

**1. A moduláris megoldóképlet ($p > 2$ prímre):**
A 9. feladat levezetéséből nemcsak a megoldások száma, hanem maga a megoldóképlet is kiolvasható: ha $D = b^2 - 4ac \equiv y_0^2 \pmod p$, akkor $2ax + b \equiv \pm y_0 \pmod p$, ahonnan:
$$x_{1,2} \equiv (-b \pm y_0) \cdot (2a)^{-1} \pmod p,$$
ami a középiskolai $\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ megoldóképlet pontos megfelelője a $\mathbb{Z}_p$ testben!

**2. Miért elengedhetetlen a $p > 2$ feltétel?**
$p = 2$ esetén $2a \equiv 0 \pmod 2$ és $4a \equiv 0 \pmod 2$, így a $2a$-val való osztás (és a $4a$-val való szorzás) tilos! Valóban, $\mathbb{Z}_2$-ben az $x^2 + x + 1 \equiv 0 \pmod 2$ kongruencia „diszkriminánsa” $D = 1^2 - 4 = -3 \equiv 1 \pmod 2$ négyzetszám, a kongruenciának mégsem $2$, hanem **$0$ megoldása** van ($0^2 + 0 + 1 = 1 \not\equiv 0$ és $1^2 + 1 + 1 = 3 \equiv 1 \not\equiv 0 \pmod 2$)!
:::

---

## 10. feladat

Számítsuk ki az alábbi Jacobi-szimbólumokat:
$$\left(\frac{-35}{101}\right), \qquad \left(\frac{283}{511}\right), \qquad \left(\frac{1001}{991}\right), \qquad \left(\frac{226}{315}\right).$$

**Megoldás.**

A Jacobi-szimbólum kiszámításának legnagyobb előnye, hogy **a páratlan számlálót nem kell prímtényezőkre bontani**: elegendő mindig csak a $(-1)$-et és a $2$ hatványait kiemelni a számlálóból, majd a maradék páratlan számlálót és páratlan nevezőt az euklideszi algoritmushoz hasonlóan a kvadratikus reciprocitási szabállyal megfordítani és modulo redukálni!

1. **$\left(\dfrac{-35}{101}\right)$ kiszámítása:**
   - Válasszuk le a $(-1)$-et: mivel $101 = 4 \cdot 25 + 1 \equiv 1 \pmod 4$, azért $\left(\frac{-1}{101}\right) = +1$, és a $35 \leftrightarrow 101$ megfordításnál sincs előjelváltás:
     $$\left(\frac{-35}{101}\right) = \left(\frac{-1}{101}\right)\left(\frac{35}{101}\right) = (+1) \cdot \left(\frac{101}{35}\right) = \left(\frac{31}{35}\right) \qquad (101 = 2 \cdot 35 + 31).$$
   - Most $31 \equiv 3 \pmod 4$ és $35 \equiv 3 \pmod 4$ (mindkettő $4k + 3$ alakú!), ezért a reciprocitásnál **előjelváltás** történik:
     $$\left(\frac{31}{35}\right) = -\left(\frac{35}{31}\right) = -\left(\frac{4}{31}\right) = -\left(\frac{2^2}{31}\right) = -(1) = \mathbf{-1}.$$

2. **$\left(\dfrac{283}{511}\right)$ kiszámítása:**
   - Mindkét szám páratlan, és $283 = 4 \cdot 70 + 3 \equiv 3 \pmod 4$, valamint $511 = 4 \cdot 127 + 3 \equiv 3 \pmod 4$. A reciprocitási tétel szerint előjelváltással fordul meg ($511 = 1 \cdot 283 + 228$):
     $$\left(\frac{283}{511}\right) = -\left(\frac{511}{283}\right) = -\left(\frac{228}{283}\right).$$
   - Emeljük ki a $228 = 4 \cdot 57 = 2^2 \cdot 57$ számlálóból a $2^2 = 4$ négyzetszámot ($\left(\frac{4}{283}\right) = +1$):
     $$-\left(\frac{228}{283}\right) = -\left(\frac{4}{283}\right)\left(\frac{57}{283}\right) = -\left(\frac{57}{283}\right).$$
   - Mivel $57 = 4 \cdot 14 + 1 \equiv 1 \pmod 4$, a megfordításnál nincs előjelváltás ($283 = 4 \cdot 57 + 55$):
     $$-\left(\frac{57}{283}\right) = -\left(\frac{283}{57}\right) = -\left(\frac{55}{57}\right).$$
   - Ismét $57 \equiv 1 \pmod 4$, így nincs előjelváltás ($57 = 1 \cdot 55 + 2$):
     $$-\left(\frac{55}{57}\right) = -\left(\frac{57}{55}\right) = -\left(\frac{2}{55}\right).$$
   - Mivel $55 = 8 \cdot 7 - 1 \equiv -1 \pmod 8$, a második kiegészítési tétel szerint $\left(\frac{2}{55}\right) = +1$, tehát:
     $$\left(\frac{283}{511}\right) = -(+1) = \mathbf{-1}.$$

3. **$\left(\dfrac{1001}{991}\right)$ kiszámítása:**
   - Először redukáljuk a számlálót a nevezővel: $1001 = 1 \cdot 991 + 10 \equiv 10 \pmod{991}$:
     $$\left(\frac{1001}{991}\right) = \left(\frac{10}{991}\right) = \left(\frac{2}{991}\right)\left(\frac{5}{991}\right).$$
   - Mivel $991 = 8 \cdot 124 - 1 \equiv -1 \pmod 8$, azért $\left(\frac{2}{991}\right) = +1$.
   - Mivel $5 \equiv 1 \pmod 4$, a második tényező előjelváltás nélkül megfordítható ($991 = 198 \cdot 5 + 1 \equiv 1 \pmod 5$):
     $$\left(\frac{5}{991}\right) = +\left(\frac{991}{5}\right) = \left(\frac{1}{5}\right) = +1.$$
   - Összeszorozva:
     $$\left(\frac{1001}{991}\right) = (+1) \cdot (+1) = \mathbf{+1}.$$

4. **$\left(\dfrac{226}{315}\right)$ kiszámítása:**
   - Válasszuk le a $2$-t a páros számlálóból: $226 = 2 \cdot 113$ (észrevéve, hogy $\operatorname{lnko}(226, 315) = 1$, mert $2 \nmid 315$ és $315 = 2 \cdot 113 + 89$, $113$ prím):
     $$\left(\frac{226}{315}\right) = \left(\frac{2}{315}\right)\left(\frac{113}{315}\right).$$
   - Az első tényezőre: $315 = 8 \cdot 39 + 3 \equiv 3 \pmod 8$, így $\left(\frac{2}{315}\right) = -1$.
   - A második tényezőre: $113 = 4 \cdot 28 + 1 \equiv 1 \pmod 4$, így előjelváltás nélkül megfordítható ($315 = 2 \cdot 113 + 89$):
     $$\left(\frac{113}{315}\right) = +\left(\frac{315}{113}\right) = \left(\frac{89}{113}\right).$$
   - Mivel $89 = 4 \cdot 22 + 1 \equiv 1 \pmod 4$, ismét előjelváltás nélkül fordul meg ($113 = 1 \cdot 89 + 24$, és $24 = 2^2 \cdot 2 \cdot 3$):
     $$\left(\frac{89}{113}\right) = +\left(\frac{113}{89}\right) = \left(\frac{24}{89}\right) = \left(\frac{4}{89}\right)\left(\frac{2}{89}\right)\left(\frac{3}{89}\right) = 1 \cdot \left(\frac{2}{89}\right)\left(\frac{3}{89}\right).$$
   - Mivel $89 = 8 \cdot 11 + 1 \equiv 1 \pmod 8$, azért $\left(\frac{2}{89}\right) = +1$, továbbá $89 \equiv 1 \pmod 4$ miatt:
     $$\left(\frac{3}{89}\right) = +\left(\frac{89}{3}\right) = \left(\frac{2}{3}\right) = -1.$$
   - Összeszorozva az összes tényezőt:
     $$\left(\frac{226}{315}\right) = \underbrace{\left(\frac{2}{315}\right)}_{-1} \cdot \underbrace{\left(\frac{2}{89}\right)}_{+1} \cdot \underbrace{\left(\frac{3}{89}\right)}_{-1} = (-1) \cdot (+1) \cdot (-1) = \mathbf{+1}.$$

::: elmelet
**Elméleti háttér és bizonyítás — miért érvényesek a reciprocitási szabályok a Jacobi-szimbólumra, és mit jelent (illetve mit NEM jelent) az $\left(\frac{a}{P}\right) = +1$ eredmény?**

**1. Tétel (A Jacobi-szimbólum reciprocitási szabályainak bizonyítása):**
*Legyenek $P, Q > 1$ relatív prím páratlan pozitív egészek. Ekkor:*
$$\left(\frac{-1}{P}\right) = (-1)^{\frac{P-1}{2}}, \qquad \left(\frac{2}{P}\right) = (-1)^{\frac{P^2-1}{8}}, \qquad \left(\frac{P}{Q}\right)\left(\frac{Q}{P}\right) = (-1)^{\frac{P-1}{2}\cdot\frac{Q-1}{2}}.$$
*Bizonyítás:* A kulcs az alábbi elemi kongruencia-lemma páratlan számokra: ha $u_1, u_2$ páratlan egészek, akkor $\frac{u_1 - 1}{2}$ és $\frac{u_2 - 1}{2}$ egészek, szorzatukra pedig:
$$\frac{u_1 - 1}{2} \cdot \frac{u_2 - 1}{2} = \frac{u_1 u_2 - u_1 - u_2 + 1}{4} = \frac{u_1 u_2 - 1}{4} - \frac{u_1 - 1}{4} - \frac{u_2 - 1}{4} \implies \frac{u_1 u_2 - 1}{2} = \frac{u_1 - 1}{2} + \frac{u_2 - 1}{2} + 2\cdot\frac{u_1-1}{2}\frac{u_2-1}{2},$$
vagyis:
$$\frac{u_1 u_2 - 1}{2} \equiv \frac{u_1 - 1}{2} + \frac{u_2 - 1}{2} \pmod 2!$$
Indukcióval bármely $P = p_1 p_2 \cdots p_r$ (nem feltétlenül különböző páratlan prímekből álló) szorzatra:
$$\frac{P - 1}{2} \equiv \sum_{i=1}^r \frac{p_i - 1}{2} \pmod 2 \implies \left(\frac{-1}{P}\right) = \prod_{i=1}^r \left(\frac{-1}{p_i}\right) = \prod_{i=1}^r (-1)^{\frac{p_i - 1}{2}} = (-1)^{\sum \frac{p_i - 1}{2}} = (-1)^{\frac{P-1}{2}}.$$
Pontosan ugyanígy, ha $Q = q_1 \cdots q_s$, a Legendre-szimbólum reciprocitási tételét minden $(p_i, q_j)$ prím-párra alkalmazva:
$$\left(\frac{P}{Q}\right)\left(\frac{Q}{P}\right) = \prod_{i=1}^r \prod_{j=1}^s \left(\frac{p_i}{q_j}\right)\left(\frac{q_j}{p_i}\right) = (-1)^{\sum_{i=1}^r \sum_{j=1}^s \frac{p_i - 1}{2}\frac{q_j - 1}{2}} = (-1)^{\left(\sum_{i=1}^r \frac{p_i-1}{2}\right)\left(\sum_{j=1}^s \frac{q_j-1}{2}\right)} = (-1)^{\frac{P-1}{2}\frac{Q-1}{2}}. \quad \blacksquare$$

**2. Rendkívül fontos figyelmeztetés — a Jacobi-szimbólum és a kvadratikus maradékok kapcsolata:**
Ha $P = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ **összetett** páratlan szám és $\operatorname{lnko}(a, P) = 1$:
- Ha $\left(\frac{a}{P}\right) = -1$, akkor a $\prod_{i=1}^k \left(\frac{a}{p_i}\right)^{\alpha_i} = -1$ szorzatban biztosan van legalább egy olyan $p_i \mid P$ prímosztó, amelyre $\left(\frac{a}{p_i}\right) = -1$, tehát $a$ már modulo $p_i$ sem kvadratikus maradék, így **modulo $P$ sem lehet kvadratikus maradék**!
- Ha viszont **$\left(\frac{a}{P}\right) = +1$**, abból **NEM következik**, hogy $a$ kvadratikus maradék modulo $P$! Ugyanis $+1$ úgy is kijöhet a definíció szerinti szorzatból, hogy *páros sok* $(-1)$-et szorzunk össze (vagy egy $(-1)$ páros $\alpha_i$ kitevőn áll)!
  *Példa:* A 10. feladat 4. részében $\left(\frac{226}{315}\right) = +1$ jött ki, holott $315 = 3^2 \cdot 5 \cdot 7$, és $226 \equiv 2 \pmod 3$, $226 \equiv 2 \pmod 7$, ahol $\left(\frac{2}{3}\right) = -1$ (ez a $3^2$ négyzet miatt $( -1 )^2 = +1$-gyé vált!)! Tehát az $x^2 \equiv 226 \pmod{315}$ kongruenciának **nincs megoldása**, annak ellenére, hogy a Jacobi-szimbólum értéke $+1$! (Az $x^2 \equiv a \pmod P$ kongruencia, ha $\operatorname{lnko}(a, P) = 1$, pontosan akkor oldható meg, ha $P$ **minden egyes** $p_i$ prímosztójára külön-külön $\left(\frac{a}{p_i}\right) = +1$!)
:::

---

## 11. feladat

Bizonyítsuk be, hogy ha egy $a$ egész szám rendje $6$ modulo $p$ (ahol $p > 3$ prím), akkor az $a - 1$ szám rendje pontosan $3$ lesz modulo $p$.

**Megoldás.**

Két egymást kiegészítő, egyaránt nagyon tanulságos bizonyítást is mutatunk!

### 1. bizonyítás (szorzattá bontással és az $a^2 - a + 1 \equiv 0 \pmod p$ összefüggéssel)

1. **Mit tudunk abból, hogy $o_p(a) = 6$?**
   Egyrészt $a^6 \equiv 1 \pmod p$, másrészt minden $1 \le k < 6$ pozitív kitevőre $a^k \not\equiv 1 \pmod p$ (speciálisan $a^1 \not\equiv 1$, $a^2 \not\equiv 1$ és $a^3 \not\equiv 1 \pmod p$).
   Bontsuk szorzattá az $a^6 - 1$ kifejezést:
   $$a^6 - 1 = (a^3 - 1)(a^3 + 1) = (a^3 - 1)(a + 1)(a^2 - a + 1) \equiv 0 \pmod p.$$
   Mivel $p$ prímszám, a három tényező valamelyikét osztania kell:
   - $p \nmid (a^3 - 1)$, mert $a^3 \not\equiv 1 \pmod p$ ($o_p(a) = 6 > 3$).
   - $p \nmid (a + 1)$, mert ha $a \equiv -1 \pmod p$ lenne, akkor $a^2 \equiv (-1)^2 = 1 \pmod p$ teljesülne, ami ellentmond az $o_p(a) = 6 > 2$ feltételnek!
   Így $p$ szükségszerűen a harmadik tényezőt osztja:
   $$a^2 - a + 1 \equiv 0 \pmod p \quad \Longleftrightarrow \quad \mathbf{a^2 \equiv a - 1 \pmod p}.$$

2. **Az $a - 1$ elem rendjének meghatározása (egyetlen sorban!):**
   A fenti $a - 1 \equiv a^2 \pmod p$ kongruencia azt mutatja, hogy az $a - 1$ maradékosztály nem más, mint **magának az $a$ elemnek a négyzete** modulo $p$!
   Így a hatvány rendjére vonatkozó $o_p(a^k) = \frac{o_p(a)}{\operatorname{lnko}(o_p(a), k)}$ képlet (2. feladat elméleti háttere) alapján azonnal kapjuk:
   $$o_p(a - 1) = o_p(a^2) = \frac{o_p(a)}{\operatorname{lnko}(o_p(a), 2)} = \frac{6}{\operatorname{lnko}(6, 2)} = \frac{6}{2} = \mathbf{3}. \quad \blacksquare$$

---

### 2. bizonyítás (közvetlen köbre emeléssel, a hatványrend-képlet nélkül)

Az 1. pontban kapott $a^3 \equiv -1 \pmod p$ és $a^2 - a + 1 \equiv 0 \pmod p$ kongruenciák ismeretében emeljük köbre az $(a - 1)$ számot:
$$(a - 1)^3 = a^3 - 3a^2 + 3a - 1 = (a^3 + 1) - 3(a^2 - a + 1) + 1 \equiv 0 - 3 \cdot 0 + 1 = 1 \pmod p.$$
Mivel $(a - 1)^3 \equiv 1 \pmod p$, a rend alaptulajdonsága szerint $o_p(a - 1) \mid 3$. Mivel a $3$ prímszám, csak $o_p(a - 1) = 1$ vagy $o_p(a - 1) = 3$ lehetséges.
- Ha $o_p(a - 1) = 1$ lenne, akkor $a - 1 \equiv 1 \pmod p \implies a \equiv 2 \pmod p$ lenne. Ezt behelyettesítve az $a^2 - a + 1 \equiv 0 \pmod p$ kongruenciába: $2^2 - 2 + 1 = 3 \equiv 0 \pmod p$, azaz $p \mid 3$ adódna, ami ellentmond a $p > 3$ feltételnek!
Tehát $o_p(a - 1) \neq 1$, vagyis **$o_p(a - 1) = 3$**. $\blacksquare$

::: elmelet
**Elméleti háttér — a $3$. és a $6$. körosztási polinom kapcsolata $\mathbb{Z}_p$-ben.**

Az $x^6 - 1$ polinom felbontása irreducibilis körosztási polinomokra:
$$x^6 - 1 = \Phi_1(x)\Phi_2(x)\Phi_3(x)\Phi_6(x) = (x - 1)(x + 1)(x^2 + x + 1)(x^2 - x + 1).$$
Egy $p > 3$ prímszám esetén (mivel $p \nmid 6$, a gyökök nem esnek egybe modulo $p$):
- Egy elem rendje pontosan akkor $1$, ha gyöke $\Phi_1(x) = x - 1$-nek;
- pontosan akkor $2$, ha gyöke $\Phi_2(x) = x + 1$-nek;
- pontosan akkor $3$, ha gyöke $\Phi_3(x) = x^2 + x + 1$-nek;
- pontosan akkor $6$, ha gyöke $\Phi_6(x) = x^2 - x + 1$-nek!
Mivel $\Phi_3(x - 1) = (x - 1)^2 + (x - 1) + 1 = x^2 - x + 1 = \Phi_6(x)$, egy $a$ elem pontosan akkor gyöke $\Phi_6$-nak ($o_p(a) = 6$), ha $b = a - 1$ gyöke $\Phi_3$-nak ($o_p(a - 1) = 3$)! (Komplex számsíkon: a szabályos hatszög $\zeta_6 = e^{i\pi/3} = \frac{1 + i\sqrt{3}}{2}$ csúcsából $1$-et kivonva a $\zeta_6 - 1 = \frac{-1 + i\sqrt{3}}{2} = e^{2\pi i/3} = \zeta_3$ harmadik egységgyököt kapjuk!)
:::

---

## 12. feladat

Legyen $p > 2$ prím és $(a, p) = 1$. Igazoljuk, hogy $o_p(a)$ pontosan akkor páros, ha létezik olyan $s$, amelyre $a^s \equiv -1 \pmod{p}$.

**Megoldás.**

Az ekvivalencia mindkét irányát külön-külön bizonyítjuk.

### 1. irány ($\implies$): Ha $o_p(a)$ páros, akkor létezik $s$, amelyre $a^s \equiv -1 \pmod p$
Tegyük fel, hogy $o_p(a)$ páros szám, azaz $o_p(a) = 2k$ valamely $k \ge 1$ pozitív egészre.
Válasszuk a keresett kitevőt a rend felének: legyen **$s = k = \frac{o_p(a)}{2}$**!
- Egyrészt $a^{2k} \equiv 1 \pmod p$, tehát:
  $$\left(a^k\right)^2 - 1 = \left(a^k - 1\right)\left(a^k + 1\right) \equiv 0 \pmod p.$$
  Mivel $p$ prímszám, $p \mid (a^k - 1)$ vagy $p \mid (a^k + 1)$.
- Másrészt $1 \le k < 2k = o_p(a)$, így a rend minimalitása miatt $a^k \not\equiv 1 \pmod p$, vagyis $p \nmid (a^k - 1)$.
- Ezért szükségszerűen a második tényező osztható $p$-vel: $p \mid (a^k + 1)$, azaz:
  $$a^k \equiv -1 \pmod p.$$
Tehát az $s = k = \frac{o_p(a)}{2}$ kitevőre valóban teljesül a kongruencia.

---

### 2. irány ($\impliedby$): Ha létezik $s$, amelyre $a^s \equiv -1 \pmod p$, akkor $o_p(a)$ páros
Tegyük fel, hogy valamely $s$ egészre $a^s \equiv -1 \pmod p$, és jelölje $t = o_p(a)$ az $a$ rendjét modulo $p$.
1. Emeljük négyzetre az $a^s \equiv -1 \pmod p$ kongruencia mindkét oldalát:
   $$a^{2s} = (a^s)^2 \equiv (-1)^2 = 1 \pmod p.$$
2. A rend alaptétele szerint (1. feladat elméleti háttere):
   $$a^{2s} \equiv 1 \pmod p \quad \Longrightarrow \quad t \mid 2s, \qquad \text{azaz } o_p(a) \mid 2s.$$
3. Tegyük fel **indirekt módon**, hogy $t = o_p(a)$ **páratlan**!
   - Ha $t$ páratlan, akkor $\operatorname{lnko}(t, 2) = 1$.
   - Mivel $t \mid 2s$ és $\operatorname{lnko}(t, 2) = 1$, az euklideszi lemma szerint $t$-nek osztania kell $s$-et is:
     $$t \mid s.$$
   - Ha azonban $t = o_p(a) \mid s$, akkor a rend alaptétele szerint:
     $$a^s \equiv 1 \pmod p.$$
   - Ezt összevetve a feladat $a^s \equiv -1 \pmod p$ feltételével:
     $$1 \equiv -1 \pmod p \implies p \mid (1 - (-1)) = 2,$$
     ami **ellentmond** annak, hogy $p > 2$ páratlan prímszám!
4. Az indirekt feltevés tehát hamis volt, vagyis $o_p(a)$ szükségszerűen **páros**. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a $-1$ mint egyetlen $2$-odrendű elem $\mathbb{Z}_p^\times$-ben, és következménye az $a^n + 1$ alakú számok prímosztóira.**

**1. Pontosan mely $s$ kitevőkre teljesül $a^s \equiv -1 \pmod p$, ha $o_p(a) = 2k$?**
Mivel $a^k \equiv -1 \pmod p$, bármely $s$ kitevőre:
$$a^s \equiv -1 \equiv a^k \pmod p \iff a^{s - k} \equiv 1 \pmod p \iff 2k = o_p(a) \mid (s - k) \iff s \equiv k \pmod{2k}.$$
Tehát az $a^s \equiv -1 \pmod p$ kongruenciát pontosan a félrend ($k$) **páratlan többszörösei**, $s = (2m + 1)k$ elégítik ki!

**2. Fontos számelméleti alkalmazás ($a^{2^r} + 1$ és a Fermat-számok prímosztói):**
*Tétel:* Ha egy $p > 2$ páratlan prím osztja az $a^{2^r} + 1$ számot ($r \ge 1$), akkor $o_p(a) = 2^{r+1}$, és így $2^{r+1} \mid (p - 1)$, azaz $p = m \cdot 2^{r+1} + 1$ alakú!
*Bizonyítás:* A $p \mid (a^{2^r} + 1)$ feltétel szerint $a^{2^r} \equiv -1 \pmod p$, és négyzetre emelve $a^{2^{r+1}} \equiv 1 \pmod p$. Így $o_p(a) \mid 2^{r+1}$, de $o_p(a) \nmid 2^r$ (hiszen $a^{2^r} \equiv -1 \not\equiv 1 \pmod p$). A $2^{r+1}$ egyetlen olyan osztója, amely nem osztja $2^r$-t, maga a $2^{r+1}$, tehát $o_p(a) = 2^{r+1} \mid \varphi(p) = p - 1$. $\blacksquare$
:::

---

## 13. feladat

Legyen $p > 2$ prímszám. Igazoljuk, hogy ha $a$ és $b$ is primitív gyök modulo $p$, akkor a szorzatuk $ab$ biztosan nem lehet primitív gyök modulo $p$.

**Megoldás.**

Két különböző, egyaránt nagyon világos bizonyítást adunk:

### 1. bizonyítás (a $\frac{p-1}{2}$-edik hatvánnyal / kvadratikus maradékokkal)
1. Mivel $a$ és $b$ is primitív gyök modulo $p$, a 7. feladatban bizonyított tétel (illetve az Euler-kritérium) szerint egyikük sem lehet kvadratikus maradék modulo $p$, ezért mindkettő $\frac{p-1}{2}$-edik hatványa $-1$-gyel kongruens modulo $p$:
   $$a^{\frac{p-1}{2}} \equiv -1 \pmod p \qquad \text{és} \qquad b^{\frac{p-1}{2}} \equiv -1 \pmod p.$$
2. Emeljük az $ab$ szorzatot a $\frac{p-1}{2}$-edik hatványra modulo $p$:
   $$(ab)^{\frac{p-1}{2}} = a^{\frac{p-1}{2}} \cdot b^{\frac{p-1}{2}} \equiv (-1) \cdot (-1) = +1 \pmod p.$$
3. Mivel $(ab)^{\frac{p-1}{2}} \equiv 1 \pmod p$, a rend alaptulajdonsága szerint az $ab$ szorzat rendje osztja $\frac{p-1}{2}$-t, így legfeljebb $\frac{p-1}{2}$:
   $$o_p(ab) \le \frac{p - 1}{2} < p - 1 = \varphi(p).$$
   Tehát $o_p(ab) \neq p - 1$, vagyis az **$ab$ szorzat biztosan nem primitív gyök** modulo $p$ (sőt, az Euler-kritérium szerint $ab$ mindig kvadratikus maradék modulo $p$!). $\blacksquare$

---

### 2. bizonyítás (diszkrét logaritmus / indexek paritása segítségével)
Rögzítsünk egy $g$ primitív gyököt modulo $p$ (pl. magát $g = a$-t), és írjuk fel $a$-t és $b$-t a $g$ hatványaiként:
$$a \equiv g^k \pmod p \qquad \text{és} \qquad b \equiv g^\ell \pmod p.$$
- Mivel $a$ és $b$ primitív gyökök modulo $p$, a 2. feladat elméleti hátterében bizonyított tétel szerint:
  $$\operatorname{lnko}(k, p - 1) = 1 \qquad \text{és} \qquad \operatorname{lnko}(\ell, p - 1) = 1.$$
- Mivel $p > 2$ páratlan prím, a $p - 1$ szám **páros** ($2 \mid p - 1$). Egy szám csak úgy lehet relatív prím a páros $(p - 1)$-hez, ha maga a szám **páratlan**! Tehát $k$ is páratlan és $\ell$ is páratlan.
- Ekkor az $ab \equiv g^{k+\ell} \pmod p$ szorzat kitevője (indexe) két páratlan szám összegeként **páros**: $2 \mid (k + \ell)$.
- Mivel $2 \mid (k + \ell)$ és $2 \mid (p - 1)$, azért $\operatorname{lnko}(k + \ell, p - 1) \ge 2 > 1$, tehát $ab \equiv g^{k+\ell}$ **nem lehet primitív gyök** modulo $p$. $\blacksquare$

::: elmelet
**Elméleti háttér — a kvadratikus maradékok és nemmaradékok előjelszabálya ($\mathbb{Z}_p^\times / Q_p \cong \{+1, -1\}$).**

A Legendre-szimbólum $\chi_p \colon \mathbb{Z}_p^\times \to \{+1, -1\}$, $x \mapsto \left(\frac{x}{p}\right)$ egy szürjektív csoporthomomorfizmus, amelynek magtere a kvadratikus maradékok $Q_p$ részcsoportja ($|Q_p| = \frac{p-1}{2}$), mellékosztálya pedig a kvadratikus nemmaradékok $N_p$ halmaza ($|N_p| = \frac{p-1}{2}$).
A $\left(\frac{xy}{p}\right) = \left(\frac{x}{p}\right)\left(\frac{y}{p}\right)$ multiplikativitás miatt a kvadratikus maradékok (KM, $+1$) és nemmaradékok (KNM, $-1$) szorzása pontosan úgy viselkedik, mint a pozitív és negatív számok szorzása:
- $\text{KM} \cdot \text{KM} = \text{KM}$ ($(+1)\cdot(+1) = +1$),
- $\text{KM} \cdot \text{KNM} = \text{KNM}$ ($(+1)\cdot(-1) = -1$),
- **$\text{KNM} \cdot \text{KNM} = \text{KM}$** ($(-1)\cdot(-1) = +1$).

Mivel minden primitív gyök kvadratikus nemmaradék ($\text{PG} \subseteq \text{KNM}$), bármely két primitív gyök (sőt bármely páros sok primitív gyök!) szorzata kvadratikus maradék ($\text{KNM} \cdot \text{KNM} = \text{KM}$), így a $\frac{p-1}{2}$ elemű $Q_p$ részcsoportba esik, tehát soha nem lehet primitív gyök!
:::

---

## 14. feladat

Adjunk meg egy primitív gyököt modulo $343$ és egy olyan számot is, ami modulo $7$ primitív gyök, de modulo $343$ nem.

**Megoldás.**

Először írjuk fel a modulus prímhatvány alakját és az Euler-függvény értékét:
$$343 = 7^3, \qquad \varphi(343) = \varphi(7^3) = 7^3 - 7^2 = 343 - 49 = 294 = 2 \cdot 3 \cdot 7^2, \qquad \varphi(7) = 6 = 2 \cdot 3.$$
Modulo $7$ két primitív gyök van ($\varphi(\varphi(7)) = \varphi(6) = 2$): a **$3$** és az **$5$** (mert $3^2 \equiv 2,\ 3^3 \equiv 6 \equiv -1 \pmod 7$ és $5 \equiv -2,\ 5^2 \equiv 4,\ 5^3 \equiv -1 \pmod 7$).
Mivel bármely modulo $343$ vett primitív gyöknek modulo $7$ is primitív gyöknek kell lennie, a keresett számoknak $3 \text{ vagy } 5 \pmod 7$ alakúaknak kell lenniük!

---

### 1. Primitív gyök modulo $343$: $g = 3$

**Igazoljuk, hogy $o_{343}(3) = 294 = \varphi(343)$:**
- Mivel $3^{o_{343}(3)} \equiv 1 \pmod{343} \implies 3^{o_{343}(3)} \equiv 1 \pmod 7$, az $o_7(3) = 6$ rendnek osztania kell $o_{343}(3)$-at:
  $$6 \mid o_{343}(3) \qquad \text{és} \qquad o_{343}(3) \mid 294 = 6 \cdot 7^2.$$
  Ezért $o_{343}(3)$ csak $6$, $42 = 6 \cdot 7$ vagy $294 = 6 \cdot 7^2$ lehet! Elég tehát megmutatnunk, hogy $3^{42} \not\equiv 1 \pmod{343}$ (ami automatikusan magában foglalja $3^6 \not\equiv 1 \pmod{343}$-at is).
- Számítsuk ki először $3^6$-t:
  $$3^6 = 729 = 2 \cdot 343 + 43 = 1 + 728 = 1 + 7 \cdot 104 \equiv 1 + 42 = 1 + 6 \cdot 7 \pmod{343}.$$
- Emeljük a $3^6 \equiv 1 + 6 \cdot 7 \pmod{343}$ kongruenciát a $7$-edik hatványra a binomiális tétellel!
  Vegyük észre, hogy $(1 + 6 \cdot 7)^7$ kifejtésében a $j = 2$-edik tag $\binom{7}{2}(6 \cdot 7)^2 = 21 \cdot 36 \cdot 49 = 3 \cdot 36 \cdot 7^3 = 108 \cdot 343 \equiv 0 \pmod{343}$, és minden $j \ge 3$ tagban is szerepel $7^j \ge 7^3 = 343$ szorzótényező!
  Így modulo $343$ csak az első két tag ($j = 0$ és $j = 1$) marad:
  $$3^{42} = \left(3^6\right)^7 \equiv (1 + 6 \cdot 7)^7 \equiv 1 + \binom{7}{1} \cdot (6 \cdot 7) + 0 = 1 + 6 \cdot 49 = 1 + 294 = 295 \not\equiv 1 \pmod{343}.$$
- Mivel $3^{42} \not\equiv 1 \pmod{343}$, a rend csak a $294$ lehet: **$o_{343}(3) = 294$, tehát a $3$ primitív gyök modulo $343$**!

---

### 2. Olyan szám, amely modulo $7$ primitív gyök, de modulo $343$ NEM primitív gyök: $a = 19$ (vagy $a = 31$, illetve $a = 324$)

**1. konstrukció ($a = 19$, amelynek rendje modulo $343$ csupán $6$):**
- **Modulo $7$:** $19 = 2 \cdot 7 + 5 \equiv 5 \pmod 7$. Mivel az $5$ primitív gyök modulo $7$ ($o_7(5) = 6$), ezért **$19$ primitív gyök modulo $7$**.
- **Modulo $343$:** Számítsuk ki a $19$ első három hatványát modulo $343$:
  $$19^2 = 361 = 343 + 18 \equiv 18 \pmod{343},$$
  $$19^3 = 19^2 \cdot 19 \equiv 18 \cdot 19 = 342 = 343 - 1 \equiv -1 \pmod{343}!$$
  Emeljük négyzetre a $19^3 \equiv -1 \pmod{343}$ kongruenciát:
  $$19^6 = (19^3)^2 \equiv (-1)^2 = 1 \pmod{343}.$$
  Tehát $o_{343}(19) = 6 < 294 = \varphi(343)$, vagyis **$19$ nem primitív gyök modulo $343$**!

**2. szisztematikus konstrukció a $g = 3$ primitív gyökből ($a = 3^{49} \bmod 343 = 31$):**
Mivel $g = 3$ primitív gyök modulo $343$, bármely $k$ kitevőre az $a = 3^k$ elem rendje modulo $343$: $o_{343}(3^k) = \frac{294}{\operatorname{lnko}(294, k)}$, modulo $7$ pedig $o_7(3^k) = \frac{6}{\operatorname{lnko}(6, k)}$.
Ha tehát **$k = 7$** (vagy **$k = 49$**)-et választunk, akkor $\operatorname{lnko}(6, k) = 1$, így $a = 3^k$ **modulo $7$ primitív gyök** ($3^7 \equiv 3 \pmod 7$), viszont $\operatorname{lnko}(294, 7) = 7 > 1$, így modulo $343$ a rendje csak $294 / 7 = 42 < 294$ (illetve $k = 49$-re $294/49 = 6 < 294$, és $3^{49} \equiv 3 \cdot (3^6)^8 \equiv 31 \pmod{343}$)!

::: elmelet
**Elméleti háttér és bizonyítás — primitív gyökök felemelése $p$-ről $p^2$-re és $p^k$-ra (Hensel-felemelés).**

**Tétel (Primitív gyökök prímhatvány modulusokra):** *Legyen $p > 2$ páratlan prímszám, és legyen $g$ egy primitív gyök modulo $p$ ($o_p(g) = p - 1$).*
1. *A $g$ szám **pontosan akkor** primitív gyök modulo $p^2$, ha:*
   $$g^{p-1} \not\equiv 1 \pmod{p^2}.$$
   *Ha pedig $g^{p-1} \equiv 1 \pmod{p^2}$ lenne, akkor a $g' = g + p$ szám (amely modulo $p$ kongruens $g$-vel, tehát szintén primitív gyök modulo $p$) már garantáltan primitív gyök modulo $p^2$!*
2. *Ha $g$ primitív gyök modulo $p^2$, akkor $g$ automatikusan **minden $k \ge 2$ kitevőre primitív gyök modulo $p^k$ is**!*

**Teljes bizonyítás:**
1. *Az $m = p^2$ eset:* Mivel $g^{o_{p^2}(g)} \equiv 1 \pmod{p^2} \implies g^{o_{p^2}(g)} \equiv 1 \pmod p$, azért $(p - 1) = o_p(g) \mid o_{p^2}(g)$. Másrészt $o_{p^2}(g) \mid \varphi(p^2) = p(p - 1)$. Mivel $p$ prím, $o_{p^2}(g)$ csak $(p - 1)$ vagy $p(p - 1)$ lehet!
   Tehát $o_{p^2}(g) = p(p - 1) \iff o_{p^2}(g) \neq p - 1 \iff g^{p-1} \not\equiv 1 \pmod{p^2}$.
   Ha $g^{p-1} \equiv 1 \pmod{p^2}$ lenne, akkor a binomiális tétellel modulo $p^2$:
   $$(g + p)^{p-1} \equiv g^{p-1} + (p - 1) g^{p-2} p \equiv 1 - p \cdot g^{p-2} \not\equiv 1 \pmod{p^2} \qquad (\text{mert } p \nmid g^{p-2}),$$
   így $g + p$ már biztosan primitív gyök modulo $p^2$!
2. *Felemelés $p^2$-ről $p^k$-ra ($k \ge 3$):* Tegyük fel, hogy $g$ primitív gyök modulo $p^2$, azaz $g^{p-1} = 1 + c_1 p$, ahol **$p \nmid c_1$**.
   Indukcióval belátjuk minden $m \ge 1$-re, hogy:
   $$g^{(p-1)p^{m-1}} = 1 + c_m p^m, \qquad \text{ahol } p \nmid c_m!$$
   ($m = 1$-re igaz. Ha $m$-re igaz, akkor $p$-edik hatványra emelve a binomiális tétellel:
   $$g^{(p-1)p^m} = (1 + c_m p^m)^p = 1 + \binom{p}{1} c_m p^m + \binom{p}{2} c_m^2 p^{2m} + \dots = 1 + p^{m+1}\underbrace{\left(c_m + \frac{p-1}{2} c_m^2 p^m + \dots\right)}_{c_{m+1} \equiv c_m \not\equiv 0 \pmod p},$$
   mivel $p > 2$ páratlan prím esetén $\binom{p}{2} p^{2m} = \frac{p-1}{2} p^{2m+1}$ és $2m + 1 \ge m + 2$ minden $m \ge 1$-re!)
   Alkalmazzuk ezt $m = k - 1$-re: $g^{(p-1)p^{k-2}} = 1 + c_{k-1} p^{k-1} \not\equiv 1 \pmod{p^k}$ (mivel $p \nmid c_{k-1}$).
   Mivel $(p - 1) \mid o_{p^k}(g) \mid (p - 1)p^{k-1}$, az $o_{p^k}(g)$ rend $(p - 1)p^j$ alakú ($0 \le j \le k - 1$), és mivel $j = k - 2$-re még nem ad $1$-et modulo $p^k$, szükségszerűen $j = k - 1$, azaz $o_{p^k}(g) = (p - 1)p^{k-1} = \varphi(p^k)$! $\blacksquare$
:::

---

## 15. feladat

Oldjuk meg az alábbi kongruenciákat:

(1) $5x^2 + 4x + 6 \equiv 0 \pmod{11}$,

(2) $3x^2 + 7x \equiv 2 \pmod{13}$,

(3) $5x^{31} + 2x^3 + 7x \equiv 0 \pmod{29}$,

(4) $3x^{15} + 4x + 2 \equiv 0 \pmod{17}$.

**Megoldás.**

### (1) $5x^2 + 4x + 6 \equiv 0 \pmod{11}$
- Ez egy másodfokú kongruencia a $p = 11$ prímmodulusra ($11 \nmid 5$).
- Számítsuk ki a diszkriminánst modulo $11$:
  $$D = b^2 - 4ac = 4^2 - 4 \cdot 5 \cdot 6 = 16 - 120 = -104 = -10 \cdot 11 + 6 \equiv 6 \pmod{11}.$$
- Vizsgáljuk meg a 9. feladat alapján, hogy a $D \equiv 6 \pmod{11}$ kvadratikus maradék-e modulo $11$:
  $$\left(\frac{6}{11}\right) = \left(\frac{2}{11}\right)\left(\frac{3}{11}\right) = (-1) \cdot \left(-\left(\frac{11}{3}\right)\right) = (-1) \cdot \left(-\left(\frac{2}{3}\right)\right) = (-1) \cdot \big(-(-1)\big) = -1$$
  (mivel $11 \equiv 3 \pmod 8 \implies \left(\frac{2}{11}\right) = -1$, továbbá $11 \equiv 3 \pmod 4$ és $3 \equiv 3 \pmod 4$).
  *(Közvetlen felsorolással is: modulo $11$ a négyzetszámok $0^2 = 0,\ (\pm 1)^2 = 1,\ (\pm 2)^2 = 4,\ (\pm 3)^2 = 9,\ (\pm 4)^2 \equiv 5,\ (\pm 5)^2 \equiv 3$, a $6$ nem szerepel köztük.)*
- A megoldások száma $1 + \left(\frac{6}{11}\right) = 1 - 1 = 0$, tehát a kongruenciának **nincs megoldása**.

---

### (2) $3x^2 + 7x \equiv 2 \pmod{13}$
- Rendezzük nullára a másodfokú kongruenciát ($p = 13$ prím, $13 \nmid 3$):
  $$3x^2 + 7x - 2 \equiv 0 \pmod{13}.$$
- Számítsuk ki a diszkriminánst modulo $13$:
  $$D = b^2 - 4ac = 7^2 - 4 \cdot 3 \cdot (-2) = 49 + 24 = 73 = 5 \cdot 13 + 8 \equiv 8 \pmod{13}.$$
- Számítsuk ki a $\left(\frac{8}{13}\right)$ Legendre-szimbólumot:
  $$\left(\frac{8}{13}\right) = \left(\frac{4 \cdot 2}{13}\right) = \left(\frac{2^2}{13}\right)\left(\frac{2}{13}\right) = 1 \cdot \left(\frac{2}{13}\right) = -1,$$
  mivel $13 = 8 \cdot 1 + 5 \equiv 5 \pmod 8$.
- A megoldások száma $1 + \left(\frac{8}{13}\right) = 1 - 1 = 0$, tehát a kongruenciának **nincs megoldása**.

---

### (3) $5x^{31} + 2x^3 + 7x \equiv 0 \pmod{29}$
A modulus $p = 29$ prímszám, ezért $\varphi(29) = 28$. Válasszuk szét a vizsgálatot két esetre aszerint, hogy $29 \mid x$ vagy $29 \nmid x$:
1. **1. eset: $x \equiv 0 \pmod{29}$.**
   Behelyettesítve: $5 \cdot 0^{31} + 2 \cdot 0^3 + 7 \cdot 0 = 0 \equiv 0 \pmod{29}$, tehát az **$x \equiv 0 \pmod{29}$ megoldás**!
2. **2. eset: $x \not\equiv 0 \pmod{29}$ ($\operatorname{lnko}(x, 29) = 1$).**
   Ekkor a kis Fermat-tétel szerint $x^{28} \equiv 1 \pmod{29}$, így a $31$-edik hatvány redukálható:
   $$x^{31} = x^{28} \cdot x^3 \equiv 1 \cdot x^3 = x^3 \pmod{29}.$$
   Ezt behelyettesítve a kongruenciába:
   $$5x^3 + 2x^3 + 7x = 7x^3 + 7x = 7x(x^2 + 1) \equiv 0 \pmod{29}.$$
   Mivel $29$ prím, $29 \nmid 7$ és ebben az esetben $29 \nmid x$, leoszthatunk $7x$-szel:
   $$x^2 + 1 \equiv 0 \pmod{29} \quad \Longleftrightarrow \quad x^2 \equiv -1 \pmod{29}.$$
   Mivel $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 4$, azért $\left(\frac{-1}{29}\right) = +1$, tehát van két megoldás!
   Keressük meg azt a számot, amelynek négyzete $-1 \equiv 28 \pmod{29}$ (vagyis $x^2 = 29k - 1$):
   - $k = 1$: $28$ (nem négyzet),
   - $k = 2$: $57$ (nem négyzet),
   - $k = 5$: $5 \cdot 29 - 1 = 144 = 12^2$!
   Tehát $x \equiv \pm 12 \pmod{29}$, azaz $x \equiv 12 \pmod{29}$ és $x \equiv -12 \equiv 17 \pmod{29}$.

Az összes megoldás:
$$\mathbf{x \equiv 0,\ 12,\ 17 \pmod{29}}.$$

---

### (4) $3x^{15} + 4x + 2 \equiv 0 \pmod{17}$
A modulus $p = 17$ prímszám, így a kis Fermat-tétel kitevője $p - 1 = 16$.
1. Ellenőrizzük az $x \equiv 0 \pmod{17}$ esetet: behelyettesítve $0 + 0 + 2 = 2 \not\equiv 0 \pmod{17}$, tehát **$x \equiv 0 \pmod{17}$ nem megoldás**.
2. Mivel minden esetleges megoldásra $\operatorname{lnko}(x, 17) = 1$, a kongruencia mindkét oldalát **$x$-szel megszorozva ekvivalens kongruenciát kapunk** (és ezzel a $15$-ödik hatványból éppen a kis Fermat-tételhez illeszkedő $16$-odik hatványt csinálunk!):
   $$3x^{16} + 4x^2 + 2x \equiv 0 \pmod{17}.$$
3. A kis Fermat-tétel szerint minden $x \not\equiv 0 \pmod{17}$-re $x^{16} \equiv 1 \pmod{17}$, így a kongruencia másodfokúvá egyszerűsödik:
   $$4x^2 + 2x + 3 \equiv 0 \pmod{17}.$$
4. Számítsuk ki a másodfokú kongruencia diszkriminánsát modulo $17$:
   $$D = b^2 - 4ac = 2^2 - 4 \cdot 4 \cdot 3 = 4 - 48 = -44 = -3 \cdot 17 + 7 \equiv 7 \pmod{17}.$$
5. Vizsgáljuk a $\left(\frac{7}{17}\right)$ Legendre-szimbólumot (mivel $17 \equiv 1 \pmod 4$, nincs előjelváltás):
   $$\left(\frac{7}{17}\right) = +\left(\frac{17}{7}\right) = \left(\frac{3}{7}\right) = -\left(\frac{7}{3}\right) = -\left(\frac{1}{3}\right) = -1$$
   (ahol a $3 \leftrightarrow 7$ megfordításnál $3 \equiv 3 \pmod 4$ és $7 \equiv 3 \pmod 4$ miatt előjelváltás történt).
- Mivel $\left(\frac{D}{17}\right) = -1$, a másodfokú kongruenciának — és vele együtt az eredeti 15-ödfokú kongruenciának is — **nincs megoldása**.

::: elmelet
**Elméleti háttér és bizonyítás — polinomkongruenciák fokszámcsökkentése a kis Fermat-tétellel és négyzetgyökvonás modulo $p$.**

**1. A fokszámcsökkentés általános elve ($\bmod\ p$):**
A 10. feladatsor 7. feladatánál bizonyítottuk, hogy a $\mathbb{Z}_p$ test minden elemére $x^p \equiv x \pmod p$ (és minden nem nulla elemére $x^{p-1} \equiv 1 \pmod p$).
- Ezért bármely $f(x) \equiv 0 \pmod p$ polinomkongruenciában minden $x^k$ ($k \ge p$) hatvány helyére beírhatjuk az $x^{k - (p-1)}$ hatványt (vagyis $f(x)$ maradékosan elosztható $(x^p - x)$-szel), így **minden modulo $p$ polinomkongruencia ekvivalens egy legfeljebb $(p - 1)$-edfokú polinomkongruenciával**!
- Ráadásul ha egy tagban a kitevő $(p - 2)$ (mint a (4) feladatban az $x^{15} = x^{17-2}$), vagy $(p - 3)$, akkor az $x \not\equiv 0 \pmod p$ feltevés mellett $x$-szel (illetve $x^2$-tel) **megszorozva** az egész kongruenciát, a magas fokú tag $x^{p-1} \equiv 1 \pmod p$ konstanssá válik!

**2. Tétel (Explicit négyzetgyökvonó képlet $p \equiv 3 \pmod 4$ alakú prímekre):**
*Ha $p = 4k + 3$ alakú prímszám, és $a$ kvadratikus maradék modulo $p$ ($\left(\frac{a}{p}\right) = +1$), akkor az $x^2 \equiv a \pmod p$ kongruencia két megoldása próbálgatás nélkül, közvetlen hatványozással felírható:*
$$x_{1,2} \equiv \pm a^{\frac{p+1}{4}} = \pm a^{k+1} \pmod p.$$
*Bizonyítás:* Mivel $p = 4k + 3$, a $\frac{p+1}{4} = k + 1$ kitevő egész szám. Emeljük négyzetre a megadott $x = \pm a^{\frac{p+1}{4}}$ értéket, és használjuk az Euler-kritériumot ($a^{\frac{p-1}{2}} \equiv \left(\frac{a}{p}\right) = +1 \pmod p$):
$$x^2 \equiv \left(\pm a^{\frac{p+1}{4}}\right)^2 = a^{\frac{p+1}{2}} = a^{\frac{p-1}{2} + 1} = a^{\frac{p-1}{2}} \cdot a \equiv (+1) \cdot a = a \pmod p. \quad \blacksquare$$
:::

---

## 16. feladat

Számítsuk ki az
$$\left(\frac{1}{p}\right), \ \left(\frac{2}{p}\right), \ \dots, \ \left(\frac{p-1}{p}\right)$$
Legendre-szimbólumok összegét és szorzatát.

**Megoldás.**

A Legendre-szimbólum definíciója szerint $p > 2$ páratlan prímszám.
Az $\{1, 2, \dots, p - 1\}$ redukált maradékrendszer $p - 1$ darab eleme közül pontosan a fele, azaz $\frac{p-1}{2}$ darab elem kvadratikus maradék modulo $p$ (ezekre $\left(\frac{k}{p}\right) = +1$), a másik fele, azaz $\frac{p-1}{2}$ darab elem pedig kvadratikus nemmaradék modulo $p$ (ezekre $\left(\frac{k}{p}\right) = -1$).

### 1. Az összeg kiszámítása
Mivel a $(p - 1)$ tagú összegben pontosan $\frac{p-1}{2}$ darab $(+1)$ és pontosan $\frac{p-1}{2}$ darab $(-1)$ szerepel, ezek páronként kiejtik egymást:
$$\sum_{k=1}^{p-1} \left(\frac{k}{p}\right) = \frac{p - 1}{2} \cdot (+1) + \frac{p - 1}{2} \cdot (-1) = \mathbf{0}.$$

### 2. A szorzat kiszámítása
**1. módszer (a $+1$-ek és $-1$-ek darabszámával):**
A szorzatban $\frac{p-1}{2}$ darab $(+1)$ és $\frac{p-1}{2}$ darab $(-1)$ tényezőt szorzunk össze:
$$\prod_{k=1}^{p-1} \left(\frac{k}{p}\right) = (+1)^{\frac{p-1}{2}} \cdot (-1)^{\frac{p-1}{2}} = \mathbf{(-1)^{\frac{p-1}{2}}} = \begin{cases} \mathbf{+1}, & \text{ha } p \equiv 1 \pmod 4, \\ \mathbf{-1}, & \text{ha } p \equiv 3 \pmod 4. \end{cases}$$

**2. módszer (a Legendre-szimbólum multiplikativitásával és a Wilson-tétellel):**
A multiplikativitás ($\prod \left(\frac{k}{p}\right) = \left(\frac{\prod k}{p}\right)$) és a **Wilson-tétel** ($(p - 1)! \equiv -1 \pmod p$) alapján:
$$\prod_{k=1}^{p-1} \left(\frac{k}{p}\right) = \left(\frac{1 \cdot 2 \cdots (p - 1)}{p}\right) = \left(\frac{(p - 1)!}{p}\right) = \left(\frac{-1}{p}\right) = \mathbf{(-1)^{\frac{p-1}{2}}}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér és bizonyítás — miért van pontosan $\frac{p-1}{2}$ kvadratikus maradék és $\frac{p-1}{2}$ nemmaradék modulo $p$, és a karakterortogonalitási bizonyítás.**

**1. Tétel:** *Bármely $p > 2$ páratlan prím esetén az $\{1, 2, \dots, p - 1\}$ redukált maradékok között pontosan $\frac{p-1}{2}$ darab kvadratikus maradék és pontosan $\frac{p-1}{2}$ darab kvadratikus nemmaradék van, mégpedig a kvadratikus maradékokat az*
$$1^2,\ 2^2,\ 3^2,\ \dots,\ \left(\frac{p - 1}{2}\right)^2 \pmod p$$
*számok adják páronként inkongruens maradékokként.*

**Bizonyítás:**
Mivel $p \mid x \iff p \mid x^2$, a nem nulla kvadratikus maradékok pontosan az $x \in \{1, 2, \dots, p - 1\}$ elemek $x^2 \bmod p$ négyzeteiként állnak elő. Vizsgáljuk meg, mikor ad két elem, $x, y \in \{1, 2, \dots, p - 1\}$ azonos négyzetet modulo $p$:
$$x^2 \equiv y^2 \pmod p \iff p \mid (x^2 - y^2) = (x - y)(x + y) \iff p \mid (x - y) \text{ vagy } p \mid (x + y).$$
Mivel $1 \le x, y \le p - 1$, azért $-(p - 2) \le x - y \le p - 2$ és $2 \le x + y \le 2p - 2$, tehát:
- $p \mid (x - y) \iff x = y$;
- $p \mid (x + y) \iff x + y = p \iff y = p - x$.
Továbbá mivel $p$ páratlan, $x = p - x \iff 2x = p$ egyetlen egész $x$-re sem teljesülhet!
Ez azt jelenti, hogy a $p - 1$ darab redukált maradék pontosan $\frac{p-1}{2}$ darab kételemű $\{x, p - x\}$ párra ($x = 1, 2, \dots, \frac{p-1}{2}$) oszlik: egy pár két eleme ugyanazt a négyzetet adja ($x^2 \equiv (p - x)^2 \pmod p$), különböző párok elemei pedig **páronként különböző** négyzeteket adnak!
Így a különböző nem nulla kvadratikus maradékok száma pontosan $\frac{p-1}{2}$, a fennmaradó $(p - 1) - \frac{p-1}{2} = \frac{p-1}{2}$ darab elem pedig kvadratikus nemmaradék. $\blacksquare$

**2. Elegáns algebrai bizonyítás a $\sum_{k=1}^{p-1} \left(\frac{k}{p}\right) = 0$ összegre (leszámlálás nélkül, karakterortogonalitással!):**
Jelölje $S = \sum_{k=1}^{p-1} \left(\frac{k}{p}\right)$, és válasszunk egy tetszőleges $c$ kvadratikus nemmaradékot modulo $p$ (pl. egy primitív gyököt; erre $\left(\frac{c}{p}\right) = -1$ és $\operatorname{lnko}(c, p) = 1$).
Mivel $\operatorname{lnko}(c, p) = 1$, amikor $k$ végigfut az $1, 2, \dots, p - 1$ redukált maradékrendszeren, a $c k \bmod p$ szorzatok is pontosan egyszer futnak végig az $1, 2, \dots, p - 1$ maradékokon (csupán más sorrendben)! Ezért az összeg nem változik, ha $k$ helyére $c k$-t írunk, majd kiemeljük $\left(\frac{c}{p}\right) = -1$-et:
$$S = \sum_{k=1}^{p-1} \left(\frac{c k}{p}\right) = \sum_{k=1}^{p-1} \left(\frac{c}{p}\right)\left(\frac{k}{p}\right) = \left(\frac{c}{p}\right) \sum_{k=1}^{p-1} \left(\frac{k}{p}\right) = (-1) \cdot S = -S.$$
Az $S = -S$ egyenlőségből $2S = 0 \implies \mathbf{S = 0}$! $\blacksquare$
:::
