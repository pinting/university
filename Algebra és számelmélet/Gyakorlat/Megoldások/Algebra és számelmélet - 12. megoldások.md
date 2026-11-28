# Algebra és számelmélet – 12. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Elem rendje:** Ha $(a, m) = 1$, az $a$ szám modulo $m$ vett rendje ($o_m(a)$) a legkisebb olyan $t \ge 1$ egész, amelyre $a^t \equiv 1 \pmod m$. Alaptulajdonságok: $a^u \equiv 1 \pmod m \iff o_m(a) \mid u$, így mindig $o_m(a) \mid \varphi(m)$.
- **Primitív gyök:** $g$ primitív gyök modulo $m$, ha $o_m(g) = \varphi(m)$. Ha $g$ primitív gyök modulo $m$, akkor $g^0, g^1, \dots, g^{\varphi(m)-1}$ redukált maradékrendszert alkot modulo $m$. Primitív gyök pontosan az $m = 2, 4, p^\alpha, 2p^\alpha$ modulusokra létezik ($p$ páratlan prím, $\alpha \ge 1$).
- **Diszkrét logaritmus (index):** Ha $p$ prím, $g$ primitív gyök modulo $p$, és $(a, p) = 1$, akkor $\operatorname{ind}_g a$ az egyetlen olyan $0 \le k \le p - 2$ egész, amelyre $g^k \equiv a \pmod p$. Szabályok modulo $p - 1$: $\operatorname{ind}_g(ab) \equiv \operatorname{ind}_g a + \operatorname{ind}_g b$, $\operatorname{ind}_g(a^k) \equiv k \operatorname{ind}_g a \pmod{p - 1}$.
- **Binom kongruenciák:** Ha $p$ prím és $p \nmid a$, az $x^k \equiv a \pmod p$ kongruencia pontosan akkor oldható meg, ha $a^{\frac{p-1}{e}} \equiv 1 \pmod p$, ahol $e = \operatorname{lnko}(k, p - 1)$. Megoldhatóság esetén a megoldások száma $e$.
- **Legendre-szimbólum és Euler-lemma:** Ha $p > 2$ prím és $p \nmid a$, akkor $\left(\frac{a}{p}\right) = 1$, ha $a$ kvadratikus maradék modulo $p$, és $-1$, ha nemmaradék (ha $p \mid a$, értéke $0$). Teljesül az Euler-lemma: $\left(\frac{a}{p}\right) \equiv a^{\frac{p-1}{2}} \pmod p$.
- **Kvadratikus reciprocitási tétel (Gauss):** Ha $p, q$ különböző páratlan prímek:
  $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}, \qquad \left(\frac{2}{p}\right) = (-1)^{\frac{p^2-1}{8}}, \qquad \left(\frac{p}{q}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{q-1}{2}} \left(\frac{q}{p}\right).$$
- **Jacobi-szimbólum:** Páratlan $P = p_1^{\alpha_1}\cdots p_k^{\alpha_k} > 1$ és $(a, P) = 1$ esetén $\left(\frac{a}{P}\right) = \prod_{i=1}^k \left(\frac{a}{p_i}\right)^{\alpha_i}$. Számolási szabályai (redukció modulo $P$, multiplikativitás, $-1$-re, $2$-re és páratlan relatív prím $P, Q$-ra vonatkozó reciprocitási szabályok) megegyeznek a Legendre-szimbóluméival.

---

## 1. feladat

Határozzuk meg az alábbi elemrendeket: $o_{11}(3)$, $o_{13}(2)$, $o_{19}(3)$, $o_{32}(3)$, $o_{25}(3)$, $o_{100}(7)$.

**Megoldás.**

Minden esetben $o_m(a) \mid \varphi(m)$, így elég $\varphi(m)$ pozitív osztóit vizsgálni (vagy a primitív gyök ellenőrzéséhez a $\varphi(m)/q$ maximális valódi osztókat, ahol $q \mid \varphi(m)$ prím).

1. **$o_{11}(3)$:**
   Mivel $11$ prím, $\varphi(11) = 10$, lehetséges rendek: $1, 2, 5, 10$.
   $$3^1 = 3, \quad 3^2 = 9 \not\equiv 1, \quad 3^5 = 243 = 22 \cdot 11 + 1 \equiv 1 \pmod{11}.$$
   Tehát $\mathbf{o_{11}(3) = 5}$.

2. **$o_{13}(2)$:**
   $\varphi(13) = 12 = 2^2 \cdot 3$. A maximális valódi osztók $12/2 = 6$ és $12/3 = 4$:
   $$2^4 = 16 \equiv 3 \not\equiv 1, \qquad 2^6 = 64 = 5 \cdot 13 - 1 \equiv -1 \not\equiv 1 \pmod{13}.$$
   Mivel $2^4 \not\equiv 1$ és $2^6 \not\equiv 1$, egyetlen valódi osztó sem lehet rend, így $\mathbf{o_{13}(2) = 12}$ (a $2$ primitív gyök modulo $13$).

3. **$o_{19}(3)$:**
   $\varphi(19) = 18 = 2 \cdot 3^2$. A maximális valódi osztók $18/2 = 9$ és $18/3 = 6$:
   $$3^3 = 27 \equiv 8, \qquad 3^6 \equiv 8^2 = 64 = 3 \cdot 19 + 7 \equiv 7 \not\equiv 1 \pmod{19},$$
   $$3^9 = 3^6 \cdot 3^3 \equiv 7 \cdot 8 = 56 = 3 \cdot 19 - 1 \equiv -1 \not\equiv 1 \pmod{19}.$$
   Tehát $\mathbf{o_{19}(3) = 18}$ (a $3$ primitív gyök modulo $19$).

4. **$o_{32}(3)$:**
   $\varphi(32) = 16 = 2^4$, a lehetséges rendek: $1, 2, 4, 8, 16$.
   $$3^1 = 3, \quad 3^2 = 9, \quad 3^4 = 81 \equiv 17 \pmod{32}, \quad 3^8 \equiv 17^2 = 289 = 9 \cdot 32 + 1 \equiv 1 \pmod{32}.$$
   Tehát $\mathbf{o_{32}(3) = 8}$. *(Megjegyzés: $32 = 2^5$, így itt amúgy sincs primitív gyök, minden páratlan szám rendje legfeljebb $8$.)*

5. **$o_{25}(3)$:**
   $\varphi(25) = 25 - 5 = 20 = 2^2 \cdot 5$. A maximális valódi osztók $20/2 = 10$ és $20/5 = 4$:
   $$3^4 = 81 \equiv 6 \not\equiv 1 \pmod{25}, \qquad 3^{10} = (3^4)^2 \cdot 3^2 \equiv 36 \cdot 9 \equiv 11 \cdot 9 = 99 \equiv -1 \not\equiv 1 \pmod{25}.$$
   Tehát $\mathbf{o_{25}(3) = 20}$ (a $3$ primitív gyök modulo $25$).

6. **$o_{100}(7)$:**
   $\varphi(100) = 100 \cdot \left(1 - \frac{1}{2}\right)\left(1 - \frac{1}{5}\right) = 40$. Számoljuk a kis hatványokat:
   $$7^1 = 7, \quad 7^2 = 49, \quad 7^3 = 343 \equiv 43 \pmod{100}, \quad 7^4 = 49^2 = 2401 \equiv 1 \pmod{100}.$$
   Tehát $\mathbf{o_{100}(7) = 4}$.

---

## 2. feladat

Adjunk meg olyan egész számot, ami egyszerre primitív gyök modulo $10$ és modulo $13$ is.

**Megoldás.**

Keressük külön a primitív gyököket modulo $10$, illetve modulo $13$:
- **Modulo $10$:** $\varphi(10) = 4$. A redukált maradékok: $1, 3, 7, 9$.
  - $o_{10}(1) = 1$, $o_{10}(9) = o_{10}(-1) = 2$.
  - $3^2 = 9 \not\equiv 1 \pmod{10}$, így $o_{10}(3) = 4$.
  - $7 \equiv -3 \pmod{10}$, $7^2 = 49 \equiv 9 \not\equiv 1 \pmod{10}$, így $o_{10}(7) = 4$.
  Tehát a primitív gyökök modulo $10$: $3$ és $7$.
- **Modulo $13$:** $\varphi(13) = 12$. Az 1. feladatban már láttuk, hogy $g = 2$ primitív gyök modulo $13$. A többi primitív gyök $2^i \bmod 13$, ahol $\operatorname{lnko}(i, 12) = 1$, azaz $i \in \{1, 5, 7, 11\}$:
  - $2^1 \equiv 2$,
  - $2^5 = 32 \equiv 6$,
  - $2^7 = 128 \equiv 11$,
  - $2^{11} \equiv 7$ (hiszen $2^{12} \equiv 1$ és $2 \cdot 7 = 14 \equiv 1 \pmod{13}$).
  Tehát a primitív gyökök modulo $13$: $2, 6, 7, 11$.

A két halmaznak közös eleme a **$7$**! Ellenőrzés közvetlenül:
- $7^1 \equiv 7,\ 7^2 \equiv 9 \not\equiv 1,\ 7^4 \equiv 1 \pmod{10} \implies o_{10}(7) = 4 = \varphi(10)$.
- $7^4 = (7^2)^2 \equiv (-3)^2 = 9 \not\equiv 1,\ 7^6 = 7^4 \cdot 7^2 \equiv 9 \cdot (-3) = -27 \equiv -1 \not\equiv 1 \pmod{13} \implies o_{13}(7) = 12 = \varphi(13)$.

*(Általánosabban a kínai maradéktétel szerint pontosan azok az $x$ egészek jók, amelyekre $x \equiv 3 \text{ vagy } 7 \pmod{10}$ és $x \equiv 2, 6, 7 \text{ vagy } 11 \pmod{13}$; a legkisebb pozitív ilyen szám éppen $\mathbf{x = 7}$.)*

---

## 3. feladat

Keressünk primitív gyököt $\bmod\ 19$, készítsünk indextáblázatot, majd oldjuk meg a $7x^{11} \equiv 5 \pmod{19}$ és az $5 \cdot 7^x \equiv 11 \pmod{19}$ *(házi feladat, határidő: dec. 8.)* kongruenciákat.

**Megoldás.**

**1. Primitív gyök keresése modulo $19$:**
$\varphi(19) = 18 = 2 \cdot 3^2$, maximális valódi osztói $9$ és $6$. Próbáljuk a $g = 2$-t:
$$2^3 = 8, \qquad 2^6 = 64 = 3 \cdot 19 + 7 \equiv 7 \not\equiv 1 \pmod{19},$$
$$2^9 = 2^6 \cdot 2^3 \equiv 7 \cdot 8 = 56 = 3 \cdot 19 - 1 \equiv -1 \not\equiv 1 \pmod{19}.$$
Tehát $o_{19}(2) = 18$, a **$g = 2$ primitív gyök modulo $19$**.

**2. Hatvány- és indextáblázat ($g = 2$ alapra, $\bmod\ 19$):**
Számoljuk ki sorban a $2^j \bmod 19$ hatványokat ($0 \le j \le 17$):

| $j$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ |
|---|---|---|---|---|---|---|---|---|---|
| $2^j \bmod 19$ | $1$ | $2$ | $4$ | $8$ | $16$ | $13$ | $7$ | $14$ | $9$ |

| $j$ | $9$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ |
|---|---|---|---|---|---|---|---|---|---|
| $2^j \bmod 19$ | $18$ | $17$ | $15$ | $11$ | $3$ | $6$ | $12$ | $5$ | $10$ |

*(Gyorsítás: $2^9 \equiv -1 \pmod{19}$ miatt a második sor minden eleme az első sor megfelelő elemének az ellentettje modulo $19$.)*

A két sor felcserélésével és $a$ szerinti rendezésével adódik az **indextáblázat**:

| $a$ | $1$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ |
|---|---|---|---|---|---|---|---|---|---|
| $\operatorname{ind}_2 a$ | $0$ | $1$ | $13$ | $2$ | $16$ | $14$ | $6$ | $3$ | $8$ |

| $a$ | $10$ | $11$ | $12$ | $13$ | $14$ | $15$ | $16$ | $17$ | $18$ |
|---|---|---|---|---|---|---|---|---|---|
| $\operatorname{ind}_2 a$ | $17$ | $12$ | $15$ | $5$ | $7$ | $11$ | $4$ | $10$ | $9$ |

**3. Az első kongruencia: $7x^{11} \equiv 5 \pmod{19}$**
$x \equiv 0 \pmod{19}$ nem megoldás ($0 \not\equiv 5$). Így $(x, 19) = 1$, vehetjük mindkét oldal $2$-es alapú indexét modulo $\varphi(19) = 18$:
$$\operatorname{ind}_2 7 + 11 \operatorname{ind}_2 x \equiv \operatorname{ind}_2 5 \pmod{18}.$$
Az indextáblázatból $\operatorname{ind}_2 7 = 6$ és $\operatorname{ind}_2 5 = 16$:
$$6 + 11 \operatorname{ind}_2 x \equiv 16 \pmod{18} \implies 11 \operatorname{ind}_2 x \equiv 10 \pmod{18}.$$
Mivel $\operatorname{lnko}(11, 18) = 1$ és $11 \cdot 5 = 55 = 3 \cdot 18 + 1 \equiv 1 \pmod{18}$, szorozzunk $5$-tel:
$$\operatorname{ind}_2 x \equiv 50 \equiv 14 \pmod{18}.$$
A hatványtáblázatból $2^{14} \equiv 6 \pmod{19}$.
*Ellenőrzés:* $6^2 = 36 \equiv -2$, $6^4 \equiv 4$, $6^8 \equiv 16 \equiv -3$, így $7 \cdot 6^{11} = 7 \cdot 6^8 \cdot 6^2 \cdot 6 \equiv 7 \cdot (-3) \cdot (-2) \cdot 6 = 7 \cdot 36 \equiv 7 \cdot (-2) = -14 \equiv 5 \pmod{19}$. ✓
Tehát a megoldás: $\mathbf{x \equiv 6 \pmod{19}}$.

**4. A második kongruencia (házi feladat, dec. 8.): $5 \cdot 7^x \equiv 11 \pmod{19}$**
Vegyük mindkét oldal $2$-es alapú indexét modulo $18$:
$$\operatorname{ind}_2 5 + x \operatorname{ind}_2 7 \equiv \operatorname{ind}_2 11 \pmod{18}.$$
Az indextáblázatból $\operatorname{ind}_2 5 = 16$, $\operatorname{ind}_2 7 = 6$, $\operatorname{ind}_2 11 = 12$:
$$16 + 6x \equiv 12 \pmod{18} \implies 6x \equiv -4 \equiv 14 \pmod{18}.$$
Itt $\operatorname{lnko}(6, 18) = 6$, viszont $6 \nmid 14$!
Ezért ennek a lineáris kongruenciának — és így az eredeti kongruenciának sem — **nincs megoldása**.

*(Közvetlen ellenőrzés: $5^{-1} \equiv 4 \pmod{19}$, így a kongruencia $7^x \equiv 11 \cdot 4 = 44 \equiv 6 \pmod{19}$ alakú. Mivel $7^1 \equiv 7$, $7^2 = 49 \equiv 11$, $7^3 \equiv 7 \cdot 11 = 77 \equiv 1 \pmod{19}$, a $7$ hatványai modulo $19$ kizárólag az $\{1, 7, 11\}$ maradékokat veszik fel, így a $6$ sosem szerepel köztük.)*

---

## 4. feladat

Hány megoldása van az $x^{12} \equiv 25 \pmod{37}$ kongruenciának?

**Megoldás.**

A $p = 37$ prímszám és $37 \nmid 25$. A binom kongruenciák megoldhatósági tétele szerint az $x^k \equiv a \pmod p$ kongruencia pontosan akkor oldható meg, ha
$$a^{\frac{p-1}{e}} \equiv 1 \pmod p, \qquad \text{ahol } e = \operatorname{lnko}(k, p - 1),$$
és megoldhatóság esetén pontosan $e$ darab megoldása van.

Itt $p - 1 = 36$ és $k = 12$, ezért:
$$e = \operatorname{lnko}(12, 36) = 12, \qquad \frac{p - 1}{e} = \frac{36}{12} = 3.$$
Vizsgáljuk tehát a $25^3 \bmod 37$ maradékot:
$$25 \equiv -12 \pmod{37},$$
$$25^2 \equiv (-12)^2 = 144 = 4 \cdot 37 - 4 \equiv -4 \pmod{37},$$
$$25^3 = 25^2 \cdot 25 \equiv (-4)(-12) = 48 \equiv 11 \not\equiv 1 \pmod{37}.$$
Mivel $25^3 \not\equiv 1 \pmod{37}$, a kongruenciának **0 megoldása** van (nem oldható meg).

---

## 5. feladat

Mely $p$ prímszámokra és $k, a$ természetes számokra teljesül, hogy az $x^k \equiv a \pmod{p}$ kongruenciának pontosan $\frac{p-1}{2}$ megoldása van?

**Megoldás.**

1. **A $p$ prímszám paritása:**
   A megoldások száma $\frac{p-1}{2}$ csak akkor lehet egész szám, ha $p - 1$ páros, tehát szükségképpen **$p > 2$ páratlan prím**.

2. **A $k = 0$ eset:**
   Ha $k = 0$ (ha a $0$-t is a természetes számok közé soroljuk), akkor az $x^0 \equiv a \pmod p$ kongruenciának vagy $0$ megoldása van ($a \not\equiv 1$), vagy minden $p \nmid x$ (esetleg $x = 0$ is) megoldás, azaz legalább $p - 1 > \frac{p-1}{2}$ megoldás van. Így $k \ge 1$ szükséges.

3. **Ha $p \mid a$ (azaz $a \equiv 0 \pmod p$):**
   Ekkor $x^k \equiv 0 \pmod p$ ($k \ge 1$) pontosan akkor teljesül, ha $p \mid x$, tehát a kongruenciának pontosan **$1$ megoldása** van modulo $p$ ($x \equiv 0$).
   Ez pontosan akkor egyenlő $\frac{p-1}{2}$-vel, ha $\frac{p-1}{2} = 1$, vagyis **$p = 3$** (ekkor bármely $k \ge 1$ és $3 \mid a$ megfelelő).

4. **Ha $p \nmid a$:**
   A binom kongruenciák tétele szerint az $x^k \equiv a \pmod p$ kongruencia megoldásainak száma $0$ vagy $e = \operatorname{lnko}(k, p - 1)$.
   Mivel $\frac{p-1}{2} \ge 1$, a megoldhatóságnak teljesülnie kell, és a megoldásszám:
   $$\operatorname{lnko}(k, p - 1) = \frac{p - 1}{2}.$$
   Ez pontosan akkor áll fenn, ha $\frac{p-1}{2} \mid k$, de $(p - 1) \nmid k$, vagyis
   $$k = \frac{p - 1}{2} \cdot m \quad \text{valamely páratlan } m \in \mathbb{N}^+ \text{ számra} \qquad \left(\text{ekvivalensen } k \equiv \frac{p-1}{2} \pmod{p-1}\right).$$
   Emellett a megoldhatósági feltétel is szükséges:
   $$a^{\frac{p-1}{e}} = a^2 \equiv 1 \pmod p \iff p \mid (a - 1)(a + 1) \iff a \equiv \pm 1 \pmod p.$$

**Összefoglalva ($k \ge 1$, $p$ prím):**
- Tetszőleges $p > 2$ páratlan prím esetén akkor, ha $k \equiv \frac{p-1}{2} \pmod{p-1}$ és $a \equiv 1$ vagy $a \equiv p - 1 \pmod p$.
- Továbbá $p = 3$ esetén akkor is, ha $3 \mid a$ és $k \ge 1$ tetszőleges (mert ekkor $\frac{3-1}{2} = 1$ megoldás van, az $x \equiv 0 \pmod 3$).

---

## 6. feladat

Számítsuk ki a következő Legendre-szimbólumokat:
$$\left(\frac{85}{103}\right), \qquad \left(\frac{29}{79}\right), \qquad \left(\frac{-42}{61}\right).$$

**Megoldás.**

1. **$\left(\frac{85}{103}\right)$:**
   Bontsuk fel a számlálót: $85 = 5 \cdot 17$. Mivel mindhárom szám prím ($103, 5, 17$ páratlan prímek) és $5 \equiv 1 \pmod 4$, $17 \equiv 1 \pmod 4$:
   $$\left(\frac{85}{103}\right) = \left(\frac{5}{103}\right)\left(\frac{17}{103}\right) = \left(\frac{103}{5}\right)\left(\frac{103}{17}\right) = \left(\frac{3}{5}\right)\left(\frac{1}{17}\right).$$
   Modulo $5$ a nem nulla négyzetek $1$ és $4$, így $\left(\frac{3}{5}\right) = -1$, míg $\left(\frac{1}{17}\right) = 1$.
   $$\left(\frac{85}{103}\right) = (-1) \cdot 1 = \mathbf{-1}.$$

2. **$\left(\frac{29}{79}\right)$:**
   A $29$ prím, és $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 4$, ezért a kvadratikus reciprocitási tétel alapján nincs előjelváltás:
   $$\left(\frac{29}{79}\right) = \left(\frac{79}{29}\right) = \left(\frac{21}{29}\right) = \left(\frac{3}{29}\right)\left(\frac{7}{29}\right).$$
   Mivel $29 \equiv 1 \pmod 4$, itt sem változik előjel a megfordításkor:
   $$\left(\frac{3}{29}\right) = \left(\frac{29}{3}\right) = \left(\frac{2}{3}\right) = -1, \qquad \left(\frac{7}{29}\right) = \left(\frac{29}{7}\right) = \left(\frac{1}{7}\right) = 1.$$
   Így:
   $$\left(\frac{29}{79}\right) = (-1) \cdot 1 = \mathbf{-1}.$$

3. **$\left(\frac{-42}{61}\right)$:**
   Bontsuk prímtényezőkre a $-42 = -1 \cdot 2 \cdot 3 \cdot 7$ számot:
   $$\left(\frac{-42}{61}\right) = \left(\frac{-1}{61}\right)\left(\frac{2}{61}\right)\left(\frac{3}{61}\right)\left(\frac{7}{61}\right).$$
   - $\left(\frac{-1}{61}\right) = 1$, mert $61 = 4 \cdot 15 + 1 \equiv 1 \pmod 4$.
   - $\left(\frac{2}{61}\right) = -1$, mert $61 = 8 \cdot 8 - 3 \equiv 5 \pmod 8$.
   - $\left(\frac{3}{61}\right) = \left(\frac{61}{3}\right) = \left(\frac{1}{3}\right) = 1$ (mert $61 \equiv 1 \pmod 4$).
   - $\left(\frac{7}{61}\right) = \left(\frac{61}{7}\right) = \left(\frac{5}{7}\right) = \left(\frac{7}{5}\right) = \left(\frac{2}{5}\right) = -1$ (mert $61 \equiv 1 \pmod 4$, majd $5 \equiv 1 \pmod 4$).
   Összeszorozva:
   $$\left(\frac{-42}{61}\right) = 1 \cdot (-1) \cdot 1 \cdot (-1) = \mathbf{1}.$$

---

## 7. feladat

Bizonyítsuk be, hogy ha $p > 2$ egy prímszám és $g$ egy primitív gyök modulo $p$, akkor $g$ biztosan nem lehet kvadratikus maradék modulo $p$. Igaz-e az állítás megfordítása?

**Megoldás.**

**1. Az állítás bizonyítása:**
Tegyük fel, hogy $g$ primitív gyök modulo $p$. Ekkor $o_p(g) = \varphi(p) = p - 1$.
A rend definíciója szerint egyetlen $0 < k < p - 1$ pozitív kitevőre sem lehet $g^k \equiv 1 \pmod p$. Mivel $p > 2$ páratlan prím, $0 < \frac{p-1}{2} < p - 1$, tehát:
$$g^{\frac{p-1}{2}} \not\equiv 1 \pmod p.$$
Az Euler-lemma szerint azonban
$$\left(\frac{g}{p}\right) \equiv g^{\frac{p-1}{2}} \pmod p,$$
így szükségképpen $\left(\frac{g}{p}\right) = -1$ (és $g^{\frac{p-1}{2}} \equiv -1 \pmod p$).
Tehát $g$ biztosan **kvadratikus nemmaradék** modulo $p$. $\blacksquare$

**2. A megfordítás vizsgálata:**
Az állítás megfordítása („minden kvadratikus nemmaradék primitív gyök”) **nem igaz**.

*Ellenpélda:* Legyen $p = 7$ és $a = 6 \equiv -1 \pmod 7$.
- Mivel $7 \equiv 3 \pmod 4$, $\left(\frac{-1}{7}\right) = -1$, tehát a $6$ kvadratikus nemmaradék modulo $7$.
- Viszont $6^2 \equiv (-1)^2 = 1 \pmod 7$, így $o_7(6) = 2 < 6 = \varphi(7)$, tehát a $6$ **nem** primitív gyök modulo $7$.

::: elmelet
**Összefüggés a számossággal:** Modulo $p$ mindig $\frac{p-1}{2}$ darab kvadratikus nemmaradék van, míg a primitív gyökök száma $\varphi(p - 1)$. Ha $p > 3$, akkor $p - 1$ páros és nagyobb $2$-nél, így $\varphi(p - 1) \le \frac{p-1}{2}$, és egyenlőség csak $p = 5$ esetén áll fenn (ott $p - 1 = 4$, $\varphi(4) = 2 = \frac{5-1}{2}$). Tehát $p = 3$ és $p = 5$ kivételével *minden* $p \ge 7$ prímszámra létezik olyan kvadratikus nemmaradék, amely nem primitív gyök.
:::

---

## 8. feladat

Határozzuk meg, hogy mely $p > 3$ prímszámokra lesz a $-3$ kvadratikus maradék.

**Megoldás.**

Mivel $p > 3$ prímszám, $p$ páratlan és $p \nmid -3$. A $-3$ pontosan akkor kvadratikus maradék modulo $p$, ha $\left(\frac{-3}{p}\right) = 1$.
Használjuk a Legendre-szimbólum multiplikativitását és a kvadratikus reciprocitási tételt:
$$\left(\frac{-3}{p}\right) = \left(\frac{-1}{p}\right)\left(\frac{3}{p}\right).$$
Itt:
- $\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}$,
- $\left(\frac{3}{p}\right) = (-1)^{\frac{3-1}{2}\cdot\frac{p-1}{2}} \left(\frac{p}{3}\right) = (-1)^{\frac{p-1}{2}} \left(\frac{p}{3}\right)$.

A kettőt összeszorozva a $(-1)^{\frac{p-1}{2}}$ tényező négyzete kiesik:
$$\left(\frac{-3}{p}\right) = (-1)^{\frac{p-1}{2}} \cdot (-1)^{\frac{p-1}{2}} \left(\frac{p}{3}\right) = (-1)^{p-1} \left(\frac{p}{3}\right) = \left(\frac{p}{3}\right),$$
mivel $p - 1$ páros.

A $\left(\frac{p}{3}\right)$ Legendre-szimbólum értéke:
$$\left(\frac{p}{3}\right) = \begin{cases} 1, & \text{ha } p \equiv 1 \pmod 3, \\ -1, & \text{ha } p \equiv 2 \pmod 3. \end{cases}$$

Tehát a $-3$ pontosan azokra a $p > 3$ prímszámokra kvadratikus maradék, amelyekre **$p \equiv 1 \pmod 3$** (vagy másképp, mivel $p > 2$ páratlan, **$p = 6k + 1$ alakú**).
*(Példák: $p = 7, 13, 19, 31, 37, \dots$; valóban pl. $p = 7$-re $2^2 = 4 \equiv -3 \pmod 7$, $p = 13$-ra $6^2 = 36 \equiv 10 \equiv -3 \pmod{13}$.)*

---

## 9. feladat

Jelölje $p$ egy páratlan prímszámot. Mutassuk meg, hogy az $ax^2 + bx + c \equiv 0 \pmod{p}$ másodfokú kongruenciának (ahol $p \nmid a$) a megoldásszáma pontosan
$$1 + \left(\frac{b^2 - 4ac}{p}\right).$$

**Megoldás.**

Mivel $p > 2$ páratlan prím és $p \nmid a$, azért $\operatorname{lnko}(4a, p) = 1$. Így az eredeti kongruencia mindkét oldalát $4a$-val megszorozva ekvivalens kongruenciát kapunk:
$$4a^2 x^2 + 4abx + 4ac \equiv 0 \pmod p.$$
Alakítsuk teljes négyzetté a bal oldalt ($b^2$-et hozzáadva mindkét oldalhoz):
$$(2ax + b)^2 \equiv b^2 - 4ac \pmod p.$$
Jelöljük a diszkriminánst $D = b^2 - 4ac$-vel, és vezessük be az $y = 2ax + b$ változót. Mivel $\operatorname{lnko}(2a, p) = 1$, minden $y$ maradékosztályhoz egyértelműen létezik olyan $x \equiv (y - b)(2a)^{-1} \pmod p$ maradékosztály, amelyre $2ax + b \equiv y \pmod p$ (és különböző $y$-okhoz különböző $x$-ek tartoznak).
Ezért az eredeti kongruencia megoldásainak száma megegyezik az
$$y^2 \equiv D \pmod p$$
kongruencia megoldásainak számával. Vizsgáljuk meg a három lehetséges esetet:

1. **$p \mid D$:**
   Ekkor a Legendre-szimbólum értéke $\left(\frac{D}{p}\right) = 0$. Az $y^2 \equiv 0 \pmod p$ kongruencia egyetlen megoldása az $y \equiv 0 \pmod p$ (mivel $p$ prím). A megoldások száma $1 = 1 + 0 = 1 + \left(\frac{D}{p}\right)$.

2. **$p \nmid D$ és $D$ kvadratikus maradék modulo $p$:**
   Ekkor $\left(\frac{D}{p}\right) = 1$, és létezik olyan $y_0 \not\equiv 0 \pmod p$, amelyre $y_0^2 \equiv D \pmod p$. Ekkor $y^2 \equiv y_0^2 \iff p \mid (y - y_0)(y + y_0) \iff y \equiv \pm y_0 \pmod p$. Mivel $p > 2$ és $p \nmid y_0$, a $y_0$ és $-y_0$ maradékosztályok különbözők ($y_0 \equiv -y_0 \implies 2y_0 \equiv 0 \implies p \mid y_0$, ellentmondás). Így pontosan $2 = 1 + 1 = 1 + \left(\frac{D}{p}\right)$ megoldás van.

3. **$p \nmid D$ és $D$ kvadratikus nemmaradék modulo $p$:**
   Ekkor $\left(\frac{D}{p}\right) = -1$, és az $y^2 \equiv D \pmod p$ kongruenciának nincs megoldása. A megoldások száma $0 = 1 + (-1) = 1 + \left(\frac{D}{p}\right)$.

Mindhárom esetben a megoldásszám pontosan $1 + \left(\frac{b^2 - 4ac}{p}\right)$. $\blacksquare$

---

## 10. feladat

Számítsuk ki az alábbi Jacobi-szimbólumokat:
$$\left(\frac{-35}{101}\right), \qquad \left(\frac{283}{511}\right), \qquad \left(\frac{1001}{991}\right), \qquad \left(\frac{226}{315}\right).$$

**Megoldás.**

1. **$\left(\frac{-35}{101}\right)$:**
   Mivel $101 \equiv 1 \pmod 4$, így $\left(\frac{-1}{101}\right) = 1$:
   $$\left(\frac{-35}{101}\right) = \left(\frac{-1}{101}\right)\left(\frac{35}{101}\right) = \left(\frac{35}{101}\right) = \left(\frac{101}{35}\right) = \left(\frac{31}{35}\right).$$
   Most $31 \equiv 3 \pmod 4$ és $35 \equiv 3 \pmod 4$, így a reciprocitás előjelet vált:
   $$\left(\frac{31}{35}\right) = -\left(\frac{35}{31}\right) = -\left(\frac{4}{31}\right) = -\left(\frac{2^2}{31}\right) = \mathbf{-1}.$$

2. **$\left(\frac{283}{511}\right)$:**
   Mindkét szám $4k + 3$ alakú ($283 = 4 \cdot 70 + 3$, $511 = 4 \cdot 127 + 3$):
   $$\left(\frac{283}{511}\right) = -\left(\frac{511}{283}\right) = -\left(\frac{228}{283}\right) = -\left(\frac{4 \cdot 57}{283}\right) = -\left(\frac{57}{283}\right).$$
   Mivel $57 \equiv 1 \pmod 4$:
   $$-\left(\frac{57}{283}\right) = -\left(\frac{283}{57}\right) = -\left(\frac{55}{57}\right) = -\left(\frac{57}{55}\right) = -\left(\frac{2}{55}\right).$$
   Mivel $55 = 8 \cdot 7 - 1 \equiv -1 \pmod 8$, ezért $\left(\frac{2}{55}\right) = 1$, így:
   $$\left(\frac{283}{511}\right) = \mathbf{-1}.$$

3. **$\left(\frac{1001}{991}\right)$:**
   Először redukáljunk modulo $991$: $1001 \equiv 10 \pmod{991}$:
   $$\left(\frac{1001}{991}\right) = \left(\frac{10}{991}\right) = \left(\frac{2}{991}\right)\left(\frac{5}{991}\right).$$
   Itt $991 = 8 \cdot 124 - 1 \equiv -1 \pmod 8$, ezért $\left(\frac{2}{991}\right) = 1$.
   Másrészt $5 \equiv 1 \pmod 4$:
   $$\left(\frac{5}{991}\right) = \left(\frac{991}{5}\right) = \left(\frac{1}{5}\right) = 1.$$
   Így:
   $$\left(\frac{1001}{991}\right) = 1 \cdot 1 = \mathbf{1}.$$

4. **$\left(\frac{226}{315}\right)$:**
   Ellenőrizzük, hogy $(226, 315) = 1$: $226 = 2 \cdot 113$, és $315 = 9 \cdot 35 = 3^2 \cdot 5 \cdot 7$, valóban relatív prímek.
   $$\left(\frac{226}{315}\right) = \left(\frac{2}{315}\right)\left(\frac{113}{315}\right).$$
   - $315 = 8 \cdot 39 + 3 \equiv 3 \pmod 8$, ezért $\left(\frac{2}{315}\right) = -1$.
   - $113 \equiv 1 \pmod 4$, ezért:
     $$\left(\frac{113}{315}\right) = \left(\frac{315}{113}\right) = \left(\frac{89}{113}\right).$$
     Mivel $89 \equiv 1 \pmod 4$:
     $$\left(\frac{89}{113}\right) = \left(\frac{113}{89}\right) = \left(\frac{24}{89}\right) = \left(\frac{8 \cdot 3}{89}\right) = \left(\frac{2}{89}\right)^3 \left(\frac{3}{89}\right).$$
     Itt $89 \equiv 1 \pmod 8 \implies \left(\frac{2}{89}\right) = 1$, továbbá $89 \equiv 1 \pmod 4 \implies \left(\frac{3}{89}\right) = \left(\frac{89}{3}\right) = \left(\frac{2}{3}\right) = -1$.
   Összeszorozva:
   $$\left(\frac{226}{315}\right) = (-1) \cdot (-1) = \mathbf{1}.$$

---

## 11. feladat

Bizonyítsuk be, hogy ha egy $a$ egész szám rendje $6$ modulo $p$ (ahol $p > 3$ prím), akkor az $a - 1$ szám rendje pontosan $3$ lesz modulo $p$.

**Megoldás.**

Mivel $o_p(a) = 6$, fennáll $a^6 \equiv 1 \pmod p$, valamint $a^k \not\equiv 1 \pmod p$ minden $1 \le k \le 5$ esetén.

1. Bontsuk fel az $a^6 - 1$ kifejezést:
   $$a^6 - 1 = (a^3 - 1)(a^3 + 1) \equiv 0 \pmod p.$$
   Mivel $o_p(a) = 6$, biztosan $a^3 \not\equiv 1 \pmod p$, így $p \nmid (a^3 - 1)$. Mivel $p$ prím, ebből $p \mid (a^3 + 1)$, azaz
   $$a^3 \equiv -1 \pmod p.$$

2. Bontsuk fel az $a^3 + 1$ kifejezést is:
   $$a^3 + 1 = (a + 1)(a^2 - a + 1) \equiv 0 \pmod p.$$
   Ha $a + 1 \equiv 0 \pmod p$ lenne, akkor $a \equiv -1 \pmod p$, ami $a^2 \equiv 1 \pmod p$-re vezetne, ellentmondva annak, hogy $o_p(a) = 6$. Ezért $p \nmid (a + 1)$, tehát:
   $$a^2 - a + 1 \equiv 0 \pmod p.$$

3. Most vizsgáljuk az $a - 1$ számot:
   - Mivel $o_p(a) = 6 \ne 1$, azért $a \not\equiv 1 \pmod p$, így $a - 1 \not\equiv 0 \pmod p$, vagyis $(a - 1, p) = 1$ és $o_p(a - 1)$ létezik.
   - Számítsuk ki $(a - 1)^3$-t modulo $p$:
     $$(a - 1)^3 = a^3 - 3a^2 + 3a - 1 = (a^3 + 1) - 3(a^2 - a + 1) + 1 \equiv 0 - 0 + 1 = 1 \pmod p.$$
   - Ebből következik, hogy $o_p(a - 1) \mid 3$, így $o_p(a - 1) \in \{1, 3\}$.
   - Lehet-e $o_p(a - 1) = 1$? Ha igen, akkor $a - 1 \equiv 1 \pmod p$, vagyis $a \equiv 2 \pmod p$. Ezt behelyettesítve az $a^2 - a + 1 \equiv 0 \pmod p$ kongruenciába:
     $$2^2 - 2 + 1 = 3 \equiv 0 \pmod p,$$
     ami lehetetlen, mert a feltétel szerint $p > 3$ prímszám!

Tehát $o_p(a - 1)$ nem lehet $1$, így szükségképpen **$o_p(a - 1) = 3$**. $\blacksquare$

---

## 12. feladat

Legyen $p > 2$ prím és $(a, p) = 1$. Igazoljuk, hogy $o_p(a)$ pontosan akkor páros, ha létezik olyan $s$, amelyre $a^s \equiv -1 \pmod{p}$.

**Megoldás.**

**$\implies$ irány:**
Tegyük fel, hogy $o_p(a) = 2k$ páros ($k \ge 1$ egész). Legyen $s = k$. Ekkor:
$$(a^k)^2 = a^{2k} \equiv 1 \pmod p \implies p \mid (a^k - 1)(a^k + 1).$$
Mivel $p$ prím, $p \mid (a^k - 1)$ vagy $p \mid (a^k + 1)$. Azonban $0 < k < 2k = o_p(a)$, tehát a rend minimalitása miatt $a^k \not\equiv 1 \pmod p$, vagyis $p \nmid (a^k - 1)$. Ezért szükségképpen $p \mid (a^k + 1)$, azaz:
$$a^k \equiv -1 \pmod p.$$
Így az $s = k$ kitevőre teljesül a kongruencia.

**$\impliedby$ irány:**
Tegyük fel, hogy létezik olyan $s$ egész (a rend periodicitása miatt választható $s \ge 1$ is), amelyre $a^s \equiv -1 \pmod p$.
Emeljük négyzetre a kongruenciát:
$$a^{2s} \equiv (-1)^2 = 1 \pmod p.$$
A rend alaptulajdonsága szerint ebből következik, hogy $o_p(a) \mid 2s$.
Tegyük fel indirekt módon, hogy $o_p(a)$ páratlan! Ekkor $\operatorname{lnko}(o_p(a), 2) = 1$, így $o_p(a) \mid 2s$ miatt $o_p(a) \mid s$-nek is teljesülnie kell. De akkor $a^s \equiv 1 \pmod p$ lenne.
Ezt összevetve a feltétellel:
$$1 \equiv -1 \pmod p \implies p \mid 2,$$
ami ellentmond a $p > 2$ feltételnek.
Tehát $o_p(a)$ nem lehet páratlan, szükségképpen **páros**. $\blacksquare$

---

## 13. feladat

Legyen $p > 2$ prímszám. Igazoljuk, hogy ha $a$ és $b$ is primitív gyök modulo $p$, akkor a szorzatuk $ab$ biztosan nem lehet primitív gyök modulo $p$.

**Megoldás.**

Mivel $a$ és $b$ is primitív gyök modulo $p$, a 7. feladatban (vagy az Euler-lemmából) látott módon egyik sem lehet kvadratikus maradék modulo $p$, vagyis:
$$a^{\frac{p-1}{2}} \equiv -1 \pmod p \qquad \text{és} \qquad b^{\frac{p-1}{2}} \equiv -1 \pmod p.$$
*(Ezt úgy is láthatjuk, hogy $a^{p-1} - 1 = (a^{\frac{p-1}{2}} - 1)(a^{\frac{p-1}{2}} + 1) \equiv 0 \pmod p$, és $o_p(a) = p - 1$ miatt az első tényező nem osztható $p$-vel.)*

Számítsuk ki az $(ab)$ szorzat $\frac{p-1}{2}$-edik hatványát modulo $p$:
$$(ab)^{\frac{p-1}{2}} = a^{\frac{p-1}{2}} \cdot b^{\frac{p-1}{2}} \equiv (-1) \cdot (-1) = 1 \pmod p.$$
Ebből következik, hogy $o_p(ab) \mid \frac{p-1}{2}$, tehát:
$$o_p(ab) \le \frac{p - 1}{2} < p - 1 = \varphi(p).$$
Így az $ab$ szorzat biztosan **nem** lehet primitív gyök modulo $p$. $\blacksquare$

::: elmelet
**Alternatív bizonyítás diszkrét logaritmussal:** Rögzítsünk egy $g$ primitív gyököt modulo $p$. Ekkor $a \equiv g^k$ és $b \equiv g^\ell$ alakú, és mivel mindkettő primitív gyök, $\operatorname{lnko}(k, p - 1) = \operatorname{lnko}(\ell, p - 1) = 1$. Mivel $p > 2$, $p - 1$ páros, így $k$ és $\ell$ is páratlan. Ekkor $ab \equiv g^{k + \ell} \pmod p$, ahol $k + \ell$ már **páros**, így $\operatorname{lnko}(k + \ell, p - 1) \ge 2$, tehát $ab$ nem lehet primitív gyök.
:::

---

## 14. feladat

Adjunk meg egy primitív gyököt modulo $343$ és egy olyan számot is, ami modulo $7$ primitív gyök, de modulo $343$ nem.

**Megoldás.**

Először vegyük észre, hogy $343 = 7^3$, és $\varphi(343) = 7^3 - 7^2 = 294 = 2 \cdot 3 \cdot 7^2$, míg $\varphi(7) = 6$.
Modulo $7$ a primitív gyökök a $3$ és az $5$ ($3^2 = 9 \equiv 2 \not\equiv 1$, $3^3 = 27 \equiv -1 \not\equiv 1 \pmod 7$; $5 \equiv -2$, $5^2 \equiv 4 \not\equiv 1$, $5^3 \equiv -1 \not\equiv 1 \pmod 7$).

**1. Primitív gyök modulo $343$:** Válasszuk a **$g = 3$** számot!
Mivel $o_7(3) = 6$, és $3^{o_{343}(3)} \equiv 1 \pmod{343} \implies 3^{o_{343}(3)} \equiv 1 \pmod 7$, ezért $6 \mid o_{343}(3)$.
Továbbá $o_{343}(3) \mid \varphi(343) = 294 = 6 \cdot 49$, így $o_{343}(3)$ csak a $6$, $42$ vagy $294$ lehet. Ellenőrizzük a $6$-ot és a $42$-t:
- $3^6 = 729 = 2 \cdot 343 + 43 \equiv 43 \not\equiv 1 \pmod{343}$.
- A $3^6 = 1 + 42 = 1 + 6 \cdot 7$ alakot a binomiális tétellel $7$-edik hatványra emelve modulo $343 = 7^3$:
  $$3^{42} = (1 + 6 \cdot 7)^7 \equiv 1 + \binom{7}{1}(6 \cdot 7) + \binom{7}{2}(6 \cdot 7)^2 \equiv 1 + 42 \cdot 7 + 21 \cdot 36 \cdot 49 \equiv 1 + 294 = 295 \not\equiv 1 \pmod{343}$$
  *(hiszen $21 \cdot 49$ már osztható $7^3 = 343$-mal, és minden további tagban $7^3$ osztó szerepel).*
Tehát $o_{343}(3) = 294 = \varphi(343)$, vagyis **$3$ primitív gyök modulo $343$**.

**2. Primitív gyök modulo $7$, de nem primitív gyök modulo $343$:** Válasszuk az **$a = 19$** számot!
- **Modulo $7$:** $19 \equiv 5 \pmod 7$, amiről már láttuk, hogy $o_7(5) = 6 = \varphi(7)$, tehát $19$ primitív gyök modulo $7$.
- **Modulo $343$:** Számítsuk ki a kis hatványait modulo $343$:
  $$19^2 = 361 \equiv 18 \pmod{343}, \qquad 19^3 \equiv 18 \cdot 19 = 342 \equiv -1 \pmod{343}!$$
  Ebből négyzetre emeléssel azonnal adódik:
  $$19^6 = (19^3)^2 \equiv (-1)^2 = 1 \pmod{343}.$$
  Tehát $o_{343}(19) = 6 < 294$, így **$19$ nem primitív gyök modulo $343$**. *(Hasonlóan jó példa a $31 \equiv 3 \pmod 7$ is, mert $31^6 \equiv 1 \pmod{49}$, így $o_{343}(31) = 42 < 294$.)*

::: elmelet
**Általános tétel prímhatványokra:** Ha $p$ páratlan prím és $g$ primitív gyök modulo $p$, akkor $g$ pontosan akkor primitív gyök minden $p^k$ ($k \ge 2$) hatványra is, ha $g^{p-1} \not\equiv 1 \pmod{p^2}$. Ha $g^{p-1} \equiv 1 \pmod{p^2}$, akkor az $o_{p^k}(g)$ rend legfeljebb $(p - 1)p^{k-2} < \varphi(p^k)$. Valóban, $19^6 \equiv 1 \pmod{49}$ (sőt $\bmod\ 343$), míg $3^6 = 729 \equiv 43 \not\equiv 1 \pmod{49}$.
:::

---

## 15. feladat

Oldjuk meg az alábbi kongruenciákat:

(1) $5x^2 + 4x + 6 \equiv 0 \pmod{11}$,

(2) $3x^2 + 7x \equiv 2 \pmod{13}$,

(3) $5x^{31} + 2x^3 + 7x \equiv 0 \pmod{29}$,

(4) $3x^{15} + 4x + 2 \equiv 0 \pmod{17}$.

**Megoldás.**

**(1) $5x^2 + 4x + 6 \equiv 0 \pmod{11}$**
A 9. feladat alapján számoljuk ki a diszkriminánst modulo $11$:
$$D = b^2 - 4ac = 4^2 - 4 \cdot 5 \cdot 6 = 16 - 120 = -104 \equiv 6 \pmod{11}$$
(mert $-104 + 10 \cdot 11 = 6$).
Vizsgáljuk a $\left(\frac{6}{11}\right)$ Legendre-szimbólumot:
- $11 \equiv 3 \pmod 8 \implies \left(\frac{2}{11}\right) = -1$,
- $11 \equiv 3 \pmod 4 \implies \left(\frac{3}{11}\right) = -\left(\frac{11}{3}\right) = -\left(\frac{2}{3}\right) = -(-1) = 1$,
így $\left(\frac{6}{11}\right) = \left(\frac{2}{11}\right)\left(\frac{3}{11}\right) = (-1) \cdot 1 = -1$.
*(Vagy egyszerűen: modulo $11$ a négyzetes maradékok $0, 1, 3, 4, 5, 9$; a $6$ nincs köztük.)*
Tehát a kongruenciának **nincs megoldása**.

**(2) $3x^2 + 7x \equiv 2 \pmod{13}$**
Rendezzük nullára: $3x^2 + 7x - 2 \equiv 0 \pmod{13}$. A diszkrimináns:
$$D = 7^2 - 4 \cdot 3 \cdot (-2) = 49 + 24 = 73 \equiv 8 \pmod{13}$$
(mert $73 = 5 \cdot 13 + 8$).
A Legendre-szimbólum:
$$\left(\frac{8}{13}\right) = \left(\frac{2^2 \cdot 2}{13}\right) = \left(\frac{2}{13}\right) = -1,$$
mivel $13 = 8 \cdot 1 + 5 \equiv 5 \pmod 8$.
Tehát ennek a kongruenciának sincs **megoldása**.

**(3) $5x^{31} + 2x^3 + 7x \equiv 0 \pmod{29}$**
- Az **$x \equiv 0 \pmod{29}$** nyilvánvalóan megoldás.
- Ha $29 \nmid x$, akkor a kis Fermat-tétel szerint $x^{28} \equiv 1 \pmod{29}$, így $x^{31} = x^{28} \cdot x^3 \equiv x^3 \pmod{29}$.
  Behelyettesítve:
  $$5x^3 + 2x^3 + 7x = 7x^3 + 7x = 7x(x^2 + 1) \equiv 0 \pmod{29}.$$
  Mivel $29 \nmid 7$ és $29 \nmid x$, egyszerűsíthetünk $7x$-szel:
  $$x^2 + 1 \equiv 0 \pmod{29} \iff x^2 \equiv -1 \pmod{29}.$$
  Mivel $29 = 4 \cdot 7 + 1 \equiv 1 \pmod 4$, van megoldás. Próbálgatással: $12^2 = 144 = 5 \cdot 29 - 1 \equiv -1 \pmod{29}$, így a másik gyök $-12 \equiv 17 \pmod{29}$.
  *(Ellenőrzés: $17^2 = 289 = 10 \cdot 29 - 1 \equiv -1 \pmod{29}$.)*
Tehát a kongruencia összes megoldása: $\mathbf{x \equiv 0,\ 12,\ 17 \pmod{29}}$.

**(4) $3x^{15} + 4x + 2 \equiv 0 \pmod{17}$**
Először nézzük meg $x \equiv 0 \pmod{17}$-et: $2 \not\equiv 0 \pmod{17}$, tehát nem megoldás.
Így $(x, 17) = 1$, ezért a kongruenciát megszorozhatjuk $x$-szel (ekvivalens átalakítás):
$$3x^{16} + 4x^2 + 2x \equiv 0 \pmod{17}.$$
A kis Fermat-tétel szerint $x^{16} \equiv 1 \pmod{17}$, így a kongruencia másodfokúra egyszerűsödik:
$$4x^2 + 2x + 3 \equiv 0 \pmod{17}.$$
Számítsuk ki a diszkriminánst:
$$D = 2^2 - 4 \cdot 4 \cdot 3 = 4 - 48 = -44 \equiv 7 \pmod{17}$$
(mert $-44 + 3 \cdot 17 = 7$).
Vizsgáljuk a $\left(\frac{7}{17}\right)$ Legendre-szimbólumot ($17 \equiv 1 \pmod 4$):
$$\left(\frac{7}{17}\right) = \left(\frac{17}{7}\right) = \left(\frac{3}{7}\right) = -\left(\frac{7}{3}\right) = -\left(\frac{1}{3}\right) = -1.$$
Mivel $\left(\frac{D}{17}\right) = -1$, a kongruenciának **nincs megoldása**.

---

## 16. feladat

Számítsuk ki az
$$\left(\frac{1}{p}\right), \ \left(\frac{2}{p}\right), \ \dots, \ \left(\frac{p-1}{p}\right)$$
Legendre-szimbólumok összegét és szorzatát.

**Megoldás.**

A Legendre-szimbólum definíciója szerint $p > 2$ páratlan prímszám. Az $1, 2, \dots, p - 1$ redukált maradékok között pontosan $\frac{p-1}{2}$ darab kvadratikus maradék (ezekre a szimbólum értéke $+1$) és pontosan $\frac{p-1}{2}$ darab kvadratikus nemmaradék (ezekre a szimbólum értéke $-1$) található.

1. **Az összeg:**
   Mivel ugyanannyi $+1$ és $-1$ szerepel az összegben, ezek páronként kiejtik egymást:
   $$\sum_{k=1}^{p-1} \left(\frac{k}{p}\right) = \frac{p - 1}{2} \cdot (+1) + \frac{p - 1}{2} \cdot (-1) = \mathbf{0}.$$

2. **A szorzat:**
   A szorzatban $\frac{p-1}{2}$ darab $+1$ és $\frac{p-1}{2}$ darab $-1$ tényező szerepel:
   $$\prod_{k=1}^{p-1} \left(\frac{k}{p}\right) = (+1)^{\frac{p-1}{2}} \cdot (-1)^{\frac{p-1}{2}} = (-1)^{\frac{p-1}{2}} = \begin{cases} 1, & \text{ha } p \equiv 1 \pmod 4, \\ -1, & \text{ha } p \equiv 3 \pmod 4. \end{cases}$$

*(Megjegyzés: A szorzat közvetlenül a multiplikativitás és a Wilson-tétel segítségével is kiszámítható: $\prod_{k=1}^{p-1} \left(\frac{k}{p}\right) = \left(\frac{(p-1)!}{p}\right) = \left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}$.)*
