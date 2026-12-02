# Algebra és számelmélet – 5. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Komplex számok és algebrai alak:** A $\mathbb{C}$ komplex számok halmazának elemei $z = a + bi$ alakban írhatók ($a = \operatorname{Re} z$ a valós rész, $b = \operatorname{Im} z$ a képzetes rész, $i^2 = -1$). Műveletek: $(a + bi) \pm (c + di) = (a \pm c) + (b \pm d)i$ és $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$.
- **Konjugált és abszolút érték:** A $z = a + bi$ **komplex konjugáltja** $\overline{z} = a - bi$, **abszolút értéke (modulusa)** $|z| = \sqrt{a^2 + b^2}$. Alapazonosságok:
  $$z + \overline{z} = 2\operatorname{Re} z, \quad z - \overline{z} = 2i\operatorname{Im} z, \quad z\overline{z} = |z|^2, \quad \frac{1}{z} = \frac{\overline{z}}{|z|^2} \;\; (z \neq 0),$$
  $$\overline{z \pm w} = \overline{z} \pm \overline{w}, \quad \overline{zw} = \overline{z}\,\overline{w}, \quad |zw| = |z||w|, \quad |\overline{z}| = |z|.$$
- **Trigonometrikus alak:** Minden $z \neq 0$ komplex szám egyértelműen (a $\varphi$ szög $2\pi$ többszöröséig) felírható $z = r(\cos\varphi + i\sin\varphi)$ alakban, ahol $r = |z| > 0$, $\cos\varphi = \frac{\operatorname{Re} z}{r}$ és $\sin\varphi = \frac{\operatorname{Im} z}{r}$ ($\varphi = \arg z$ az argumentum).
- **Szorzás, osztás, Moivre-formula és $n$-edik gyökök:** Ha $z_k = r_k(\cos\varphi_k + i\sin\varphi_k)$, akkor:
  $$z_1 z_2 = r_1 r_2 \big(\cos(\varphi_1 + \varphi_2) + i\sin(\varphi_1 + \varphi_2)\big), \qquad \frac{z_1}{z_2} = \frac{r_1}{r_2}\big(\cos(\varphi_1 - \varphi_2) + i\sin(\varphi_1 - \varphi_2)\big),$$
  $$z^n = r^n(\cos n\varphi + i\sin n\varphi) \quad (n \in \mathbb{Z}), \qquad \sqrt[n]{z} = \left\{\sqrt[n]{r}\left(\cos\frac{\varphi + 2k\pi}{n} + i\sin\frac{\varphi + 2k\pi}{n}\right) \;\middle|\; k = 0, \dots, n-1\right\}.$$

---

## 1. feladat

Bizonyítsuk be, hogy a komplex számok szorzása asszociatív és disztributív, vagyis $\forall x, y, z \in \mathbb{C}$-re $(xy)z = x(yz)$, $x(y + z) = xy + xz$, $(x + y)z = xz + yz$.

**Megoldás.**

Írjuk fel a három tetszőleges komplex számot algebrai alakban:
$$x = a + bi, \qquad y = c + di, \qquad z = e + fi \qquad (a, b, c, d, e, f \in \mathbb{R}).$$
Használjuk a komplex szorzás definícióját: $(u_1 + u_2 i)(v_1 + v_2 i) = (u_1 v_1 - u_2 v_2) + (u_1 v_2 + u_2 v_1)i$.

### 1. Az asszociativitás bizonyítása ($(xy)z = x(yz)$)

- **Számítsuk ki a bal oldalt, $(xy)z$-t:**
  Először $xy = (ac - bd) + (ad + bc)i$. Ezt szorozzuk jobbról $z = e + fi$-vel:
  $$\begin{aligned}
  (xy)z &= \big[(ac - bd) + (ad + bc)i\big](e + fi) \\
  &= \big[(ac - bd)e - (ad + bc)f\big] + \big[(ac - bd)f + (ad + bc)e\big]i \\
  &= (ace - bde - adf - bcf) + (acf - bdf + ade + bce)i.
  \end{aligned}$$
- **Számítsuk ki a jobb oldalt, $x(yz)$-t:**
  Először $yz = (ce - df) + (cf + de)i$. Ezt szorozzuk balról $x = a + bi$-vel:
  $$\begin{aligned}
  x(yz) &= (a + bi)\big[(ce - df) + (cf + de)i\big] \\
  &= \big[a(ce - df) - b(cf + de)\big] + \big[a(cf + de) + b(ce - df)\big]i \\
  &= (ace - adf - bcf - bde) + (acf + ade + bce - bdf)i.
  \end{aligned}$$
Mivel a valós számok összeadása kommutatív és asszociatív, a bal és a jobb oldal valós részei is ($ace - bde - adf - bcf$) és képzetes részei is ($acf - bdf + ade + bce$) tagról tagra megegyeznek! Tehát **$(xy)z = x(yz)$**.

### 2. A disztributivitás bizonyítása ($x(y + z) = xy + xz$ és $(x + y)z = xz + yz$)

- **Bal oldali disztributivitás ($x(y + z) = xy + xz$):**
  Mivel $y + z = (c + e) + (d + f)i$:
  $$\begin{aligned}
  x(y + z) &= (a + bi)\big((c + e) + (d + f)i\big) \\
  &= \big[a(c + e) - b(d + f)\big] + \big[a(d + f) + b(c + e)\big]i \\
  &= \big[(ac - bd) + (ae - bf)\big] + \big[(ad + bc) + (af + be)\big]i \\
  &= \big[(ac - bd) + (ad + bc)i\big] + \big[(ae - bf) + (af + be)i\big] \\
  &= xy + xz.
  \end{aligned}$$
- **Jobb oldali disztributivitás ($(x + y)z = xz + yz$):**
  Vegyük észre, hogy a komplex szorzás kommutatív ($uv = (u_1 v_1 - u_2 v_2) + (u_1 v_2 + u_2 v_1)i = vu$ minden $u, v \in \mathbb{C}$-re). Ezért a bal oldali disztributivitást használva:
  $$(x + y)z = z(x + y) = zx + zy = xz + yz. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — $\mathbb{C}$ konstrukciói (rendezett párok, mátrixok, faktorgyűrű).**

Miért teljesülnek ilyen „magától értetődően” a testaxiómák $\mathbb{C}$-ben? Három ekvivalens felépítés is létezik:
1. **Rendezett számpárokként ($\mathbb{R}^2$):** Hamilton definíciója $(a, b) \cdot (c, d) = (ac - bd, ad + bc)$, ahol minden azonosság komponensenkénti ellenőrzéssel adódik (mint fent).
2. **Valós $2 \times 2$-es mátrixokként:** Az $a + bi \longleftrightarrow \begin{pmatrix} a & -b \\ b & a \end{pmatrix}$ leképezés bijekció, amely megőrzi az összeadást és a szorzást! Mivel a mátrixszorzás eleve asszociatív és disztributív, $\mathbb{C}$ azonnal örökli ezeket (és a mátrix determinánsa $a^2 + b^2 = |z|^2$!).
3. **Faktorgyűrűként ($\mathbb{R}[t]/(t^2 + 1)$):** A $\mathbb{C}$ gyűrű izomorf a valós polinomgyűrű $t^2 + 1$ irreducibilis polinommal vett faktorgyűrűjével ($i \leftrightarrow \overline{t}$), amelyről az általános algebrai tételek alapján tudjuk, hogy test.
:::

---

## 2. feladat

Végezzük el az alábbi műveleteket: $(2 - 3i)(1 + 4i)$, $-2/i$, $(2 + 5i)/(1 - 2i)$, $|\overline{(3 - 2i)}/(3 - 2i)|$, $|(5 - 2026i)^{50}/(5 + 2026i)^{50}|$, $(1 - i)^2$, $(1 - i)^{1024}$, $(1 - i\sqrt{3})^3$.

**Megoldás.**

1. **$(2 - 3i)(1 + 4i)$:**
   Alkalmazzuk a zárójelfelbontást és az $i^2 = -1$ azonosságot:
   $$(2 - 3i)(1 + 4i) = 2\cdot 1 + 2\cdot 4i - 3i\cdot 1 - 12i^2 = 2 + 8i - 3i + 12 = \mathbf{14 + 5i}.$$

2. **$-\dfrac{2}{i}$:**
   Bővítsük a törtet a nevező konjugáltjával ($-i$-vel), vagy használjuk a $\frac{1}{i} = -i$ azonosságot (hiszen $i \cdot (-i) = -i^2 = 1$):
   $$-\frac{2}{i} = -\frac{2 \cdot (-i)}{i \cdot (-i)} = \frac{2i}{1} = \mathbf{2i}.$$

3. **$\dfrac{2 + 5i}{1 - 2i}$:**
   Bővítsük a törtet a nevező konjugáltjával, $(1 + 2i)$-vel, hogy a nevezőben a valós $|1 - 2i|^2 = 1^2 + 2^2 = 5$ szám álljon:
   $$\frac{2 + 5i}{1 - 2i} = \frac{(2 + 5i)(1 + 2i)}{(1 - 2i)(1 + 2i)} = \frac{2 + 4i + 5i + 10i^2}{1^2 + 2^2} = \frac{(2 - 10) + 9i}{5} = \mathbf{-\frac{8}{5} + \frac{9}{5}i}.$$

4. **$\left|\dfrac{\overline{3 - 2i}}{3 - 2i}\right|$:**
   Használjuk az abszolút érték hányadosra vonatkozó szabályát ($\left|\frac{w}{z}\right| = \frac{|w|}{|z|}$) és azt, hogy $|\overline{z}| = |z|$:
   $$\left|\frac{\overline{3 - 2i}}{3 - 2i}\right| = \frac{|\overline{3 - 2i}|}{|3 - 2i|} = \frac{|3 + 2i|}{|3 - 2i|} = \frac{\sqrt{3^2 + 2^2}}{\sqrt{3^2 + (-2)^2}} = \frac{\sqrt{13}}{\sqrt{13}} = \mathbf{1}.$$

5. **$\left|\dfrac{(5 - 2026i)^{50}}{(5 + 2026i)^{50}}\right|$:**
   Ugyanezzel az elvvel (és $|z^n| = |z|^n$-nel), észrevéve, hogy $5 - 2026i = \overline{5 + 2026i}$:
   $$\left|\frac{(5 - 2026i)^{50}}{(5 + 2026i)^{50}}\right| = \frac{|5 - 2026i|^{50}}{|5 + 2026i|^{50}} = \left(\frac{\sqrt{5^2 + 2026^2}}{\sqrt{5^2 + 2026^2}}\right)^{50} = 1^{50} = \mathbf{1}.$$

6. **$(1 - i)^2$:**
   $$(1 - i)^2 = 1^2 - 2\cdot 1\cdot i + i^2 = 1 - 2i - 1 = \mathbf{-2i}.$$

7. **$(1 - i)^{1024}$:**
   Használjuk fel az előző eredményt! Mivel $1024 = 2 \cdot 512$ és $512 = 4 \cdot 128$ (tehát $4 \mid 512$, így $i^{512} = (i^4)^{128} = 1$):
   $$(1 - i)^{1024} = \big((1 - i)^2\big)^{512} = (-2i)^{512} = (-2)^{512} \cdot i^{512} = 2^{512} \cdot 1 = \mathbf{2^{512}}.$$
   *(Trigonometrikus alakkal is: $1 - i = \sqrt{2}(\cos(-45^\circ) + i\sin(-45^\circ))$, $1024$. hatványa $(\sqrt{2})^{1024}(\cos(-46080^\circ) + i\sin(-46080^\circ)) = 2^{512}(1 + 0i) = 2^{512}$.)*

8. **$(1 - i\sqrt{3})^3$:**
   - *1. út (algebrai kifejtés az $(a - b)^3 = a^3 - 3a^2b + 3ab^2 - b^3$ képlettel):*
     $$(1 - i\sqrt{3})^3 = 1^3 - 3\cdot 1^2 \cdot (i\sqrt{3}) + 3\cdot 1 \cdot (i\sqrt{3})^2 - (i\sqrt{3})^3 = 1 - 3\sqrt{3}\,i + 3(-3) - (-3\sqrt{3}\,i) = 1 - 9 = \mathbf{-8}.$$
   - *2. út (trigonometrikusan):* $1 - i\sqrt{3} = 2\big(\cos(-60^\circ) + i\sin(-60^\circ)\big)$, így a köbe $2^3\big(\cos(-180^\circ) + i\sin(-180^\circ)\big) = 8(-1 + 0i) = \mathbf{-8}$.

::: elmelet
**Elméleti háttér — az abszolút érték multiplikativitása és a nevező valósítása.**

1. Minden $z, w \in \mathbb{C}$-re $|zw| = |z||w|$ (és $w \neq 0$-ra $|z/w| = |z|/|w|$). Bizonyítása a $|u|^2 = u\overline{u}$ azonosságból azonnal adódik:
   $$|zw|^2 = (zw)\overline{(zw)} = (z\overline{z})(w\overline{w}) = |z|^2 |w|^2.$$
   Ebből következik, hogy bármely $z \neq 0$ komplex számra $\left|\frac{\overline{z}}{z}\right| = \frac{|\overline{z}|}{|z|} = 1$ (hiszen a konjugált az $x$-tengelyre vett tükörkép, így origótól mért távolsága változatlan).
2. A $(1 - i)^2 = -2i$ és $(1 + i)^2 = 2i$ szorzatok gyakori trükkök nagy hatványok gyors kiszámítására trigonometrikus alak nélkül is!
:::

---

## 3. feladat

Igazoljuk, hogy $z \in \mathbb{C}$ abszolút értéke akkor és csak akkor 1, ha reciproka megegyezik a konjugáltjával.

**Megoldás.**

Ahhoz, hogy $z$ reciprokáról ($\frac{1}{z}$) beszélhessünk, szükséges, hogy $z \neq 0$ legyen (márpedig ha $|z| = 1$, akkor $z \neq 0$ automatikusan teljesül, és ha $\frac{1}{z}$ létezik, akkor szintén $z \neq 0$).

Használjuk a konjugált és az abszolút érték alapvető összefüggését: ha $z = a + bi$ ($a, b \in \mathbb{R}$), akkor
$$z \cdot \overline{z} = (a + bi)(a - bi) = a^2 - (bi)^2 = a^2 + b^2 = |z|^2.$$

Írjuk fel az ekvivalens átalakítások láncát ($z \neq 0$ mellett):
$$\frac{1}{z} = \overline{z} \quad \Longleftrightarrow \quad 1 = z \cdot \overline{z} \quad \Longleftrightarrow \quad |z|^2 = 1 \quad \Longleftrightarrow \quad |z| = 1,$$
ahol az utolsó lépésben felhasználtuk, hogy az abszolút érték definíció szerint nemnegatív valós szám ($|z| \ge 0$), ezért $|z|^2 = 1 \iff |z| = 1$.

Mindkét irány igazolt: $|z| = 1 \iff \frac{1}{z} = \overline{z}$. $\blacksquare$

::: elmelet
**Elméleti háttér — az egységkör ($S^1$) csoportstruktúrája és geometriai értelmezése.**

1. A $|z| = 1$ egyenletű komplex számok a komplex számsík **egységkörét** alkotják ($S^1 = \{e^{i\varphi} \mid \varphi \in \mathbb{R}\}$).
2. Az egységkör a komplex szorzásra nézve **kommutatív csoportot** alkot ($U(1)$):
   - ha $|z| = |w| = 1$, akkor $|zw| = |z||w| = 1$;
   - egységeleme az $1$;
   - minden $z = \cos\varphi + i\sin\varphi \in S^1$ elem inverze a $\overline{z} = \cos(-\varphi) + i\sin(-\varphi)$ konjugáltja (ami geometriailag a $-\varphi$ szögű visszafordítás)!
:::

---

## 4. feladat

Határozzuk meg a következő összeg algebrai alakját: $i^{123} + i^{124} + i^{125} + i^{126}$.

**Megoldás.**

Mivel $i^4 = (i^2)^2 = (-1)^2 = 1$, az $i$ hatványai $4$-es periódussal ismétlődnek: $i^0 = 1$, $i^1 = i$, $i^2 = -1$, $i^3 = -i$.

**1. módszer (külön-külön kiszámítva a kitevők $4$-es maradékával):**
- $123 = 4 \cdot 30 + 3 \implies i^{123} = (i^4)^{30} \cdot i^3 = 1 \cdot (-i) = -i$.
- $124 = 4 \cdot 31 + 0 \implies i^{124} = (i^4)^{31} = 1$.
- $125 = 4 \cdot 31 + 1 \implies i^{125} = (i^4)^{31} \cdot i = i$.
- $126 = 4 \cdot 31 + 2 \implies i^{126} = (i^4)^{31} \cdot i^2 = -1$.

Összeadva:
$$i^{123} + i^{124} + i^{125} + i^{126} = -i + 1 + i - 1 = \mathbf{0} \qquad (= 0 + 0i).$$

**2. módszer (a közös tényező kiemelésével — sokkal gyorsabb!):**
Emeljük ki a legkisebb kitevőjű hatványt, az $i^{123}$-t:
$$i^{123} + i^{124} + i^{125} + i^{126} = i^{123}(1 + i + i^2 + i^3) = i^{123}(1 + i - 1 - i) = i^{123} \cdot 0 = \mathbf{0}.$$

::: elmelet
**Elméleti háttér — az $i$ négy egymást követő hatványának összege.**

Minden $n \in \mathbb{Z}$ egész számra négy egymást követő $i$-hatvány összege $0$:
$$i^n + i^{n+1} + i^{n+2} + i^{n+3} = i^n(1 + i + i^2 + i^3) = i^n \cdot 0 = 0.$$
Geometriailag a négy tag a komplex számsíkon egy origó középpontú négyzet négy csúcsa (a $4$-edik egységgyökök elforgatottjai), amelyek vektoriális összege (súlypontja) az origó, vagyis $0$!
:::

---

## 5. feladat

Oldjuk meg a komplex számok halmazán az alábbi egyenletet: $3z + 2\overline{z} = 10 - 4i$.

**Megoldás.**

**1. módszer (valós és képzetes részre bontással):**
Írjuk fel az ismeretlen komplex számot algebrai alakban: $z = a + bi$, ahol $a, b \in \mathbb{R}$. Ekkor konjugáltja $\overline{z} = a - bi$. Helyettesítsük be az egyenletbe:
$$3(a + bi) + 2(a - bi) = 10 - 4i.$$
Rendezzük a bal oldalt valós és képzetes részre:
$$(3a + 2a) + (3b - 2b)i = 10 - 4i \iff 5a + bi = 10 - 4i.$$
Két komplex szám pontosan akkor egyenlő, ha valós részük és képzetes részük is megegyezik:
- valós rész: $5a = 10 \implies \mathbf{a = 2}$,
- képzetes rész: $\mathbf{b = -4}$.

Tehát a megoldás: **$z = 2 - 4i$**.

**2. módszer (a konjugált egyenlet segítségével — algebrai úton):**
Vegyük az eredeti egyenlet mindkét oldalának komplex konjugáltját (felhasználva $\overline{\overline{z}} = z$-t):
$$\overline{3z + 2\overline{z}} = \overline{10 - 4i} \implies 3\overline{z} + 2z = 10 + 4i.$$
Így egy kétismeretlenes lineáris rendszert kapunk $z$-re és $\overline{z}$-re:
$$\begin{cases} 3z + 2\overline{z} = 10 - 4i \\ 2z + 3\overline{z} = 10 + 4i \end{cases}$$
Vonjuk ki a második egyenlet $2$-szeresét az első $3$-szorosából, hogy $\overline{z}$ kiessen:
$$3(3z + 2\overline{z}) - 2(2z + 3\overline{z}) = 3(10 - 4i) - 2(10 + 4i) \iff 5z = 10 - 20i \iff \mathbf{z = 2 - 4i}.$$

*Ellenőrzés:* $3(2 - 4i) + 2(2 + 4i) = (6 - 12i) + (4 + 8i) = 10 - 4i$. ✓

::: elmelet
**Elméleti háttér — a $z$ és $\overline{z}$ függetlensége mint $\mathbb{R}$-lineáris bázis.**

A $\mathbb{C}$ test kétdimenziós valós vektortér ($\mathbb{R}^2$), amelyben a $z \mapsto \operatorname{Re} z$ és $z \mapsto \operatorname{Im} z$ leképezések $\mathbb{R}$-lineárisak (de **nem** $\mathbb{C}$-lineárisak!). Ezért egy $Az + B\overline{z} = C$ alakú egyenlet az $a = \operatorname{Re} z$, $b = \operatorname{Im} z$ valós változókra egy kétismeretlenes valós lineáris rendszer.
Egyenértékűen: a $\{z, \overline{z}\}$ és az eredeti-konjugált egyenletpár mátrixa $\begin{pmatrix} A & B \\ \overline{B} & \overline{A} \end{pmatrix}$, amelynek determinánsa $|A|^2 - |B|^2$: tehát az $Az + B\overline{z} = C$ egyenlet pontosan akkor egyértelműen megoldható minden $C$-re, ha $|A| \neq |B|$ (itt $3 \neq 2$)!
:::

---

## 6. feladat

Oldjuk meg $\mathbb{C}$-ben: $x = (4 - 3i)\overline{x}$; $x = 2i\operatorname{Im}(x)$; $\operatorname{Im}(x) = x - \overline{x}$.

**Megoldás.**

### 1. $x = (4 - 3i)\overline{x}$

- **1. út (abszolút értékkel — egy sorban!):**
  Vegyük az egyenlet mindkét oldalának abszolút értékét, használva a $|zw| = |z||w|$ és $|\overline{x}| = |x|$ szabályokat:
  $$|x| = |4 - 3i| \cdot |\overline{x}| = \sqrt{4^2 + (-3)^2} \cdot |x| = \sqrt{16 + 9} \cdot |x| = 5|x|.$$
  Átrendezve: $4|x| = 0 \implies |x| = 0$, ami kizárólag az **$x = 0$** számra teljesül!
- **2. út (algebrai alakkal):**
  Ha $x = a + bi$ ($a, b \in \mathbb{R}$), akkor $a + bi = (4 - 3i)(a - bi) = (4a - 3b) + (-3a - 4b)i$, ahonnan $3a - 3b = 0 \implies a = b$, és a képzetes részből $b = -3a - 4b = -7b \implies 8b = 0 \implies a = b = 0$.
- *Ellenőrzés:* $x = 0$-ra $0 = (4 - 3i)\cdot 0 = 0$. ✓
**Egyetlen megoldás:** **$x = 0$**.

---

### 2. $x = 2i\operatorname{Im}(x)$

Írjuk $x$-et $a + bi$ alakban ($a, b \in \mathbb{R}$, ekkor $\operatorname{Im}(x) = b$):
$$a + bi = 2i \cdot b = 0 + 2bi.$$
A valós és képzetes részeket összevetve:
$$a = 0 \qquad \text{és} \qquad b = 2b \implies b = 0.$$
Tehát $x = 0 + 0i = \mathbf{0}$.
*(Megjegyzés: ha abszolút értékkel is megnézzük, $|x| = 2|\operatorname{Im}(x)|$, amiből $a^2 + b^2 = 4b^2 \implies a^2 = 3b^2$, de önmagában $2i\operatorname{Im}(x)$ tisztán képzetes, így $a = 0 \implies b = 0$.)*

**Egyetlen megoldás:** **$x = 0$**.

---

### 3. $\operatorname{Im}(x) = x - \overline{x}$

Legyen $x = a + bi$ ($a, b \in \mathbb{R}$). Ekkor $\operatorname{Im}(x) = b$, míg $x - \overline{x} = (a + bi) - (a - bi) = 2bi$.
Helyettesítsük be az egyenletbe:
$$b = 2bi \iff b(1 - 2i) = 0 \qquad (\text{vagy valós/képzetes részekre bontva: } b = 0 \text{ és } 0 = 2b).$$
Mivel $1 - 2i \neq 0$, szükségszerűen $b = 0$, míg $a \in \mathbb{R}$-re **semmilyen megkötés nincs**!
Tehát pontosan a $b = 0$ képzetes részű komplex számok, vagyis az összes **valós szám** megoldás!
- *Ellenőrzés:* bármely $x \in \mathbb{R}$ esetén $\operatorname{Im}(x) = 0$ és $x - \overline{x} = x - x = 0$. ✓

**A megoldáshalmaz:** **$x \in \mathbb{R}$** (minden valós szám).

::: elmelet
**Elméleti háttér — vigyázat a valós és komplex egyenletek összekeverésével!**

A 3. egyenlet ($b = 2bi$) klasszikus „becsapós” tanulsága: egy valós ($b$) és egy tisztán képzetes ($2bi$) szám **kizárólag akkor lehet egyenlő, ha mindkettő nulla** ($b = 0$)! Az $x - \overline{x}$ kifejezés értéke minden $x \in \mathbb{C}$-re tisztán képzetes (hiszen $x - \overline{x} = 2i\operatorname{Im}(x)$), míg $\operatorname{Im}(x)$ definíció szerint **valós** szám (a képzetes rész *nem* tartalmazza az $i$-t!). Tehát a valós és tisztán képzetes számok halmazának metszete pontosan $\{0\}$.
:::

---

## 7. feladat

Tegyük föl, hogy $(x + iy)^k = 12 - 5i$ (itt $x, y \in \mathbb{R}$). Mennyi lesz ekkor $(x^2 + y^2)^k$?

**Megoldás.**

*(Megjegyzés: $k \in \mathbb{Z}$ tetszőleges egész kitevő, bár nyilván $k \neq 0$, hiszen $12 - 5i \neq 1$.)*

Vegyük észre, hogy $x^2 + y^2$ éppen az $x + iy$ komplex szám abszolút értékének a **négyzete**:
$$|x + iy|^2 = x^2 + y^2.$$
Így a keresett kifejezés:
$$(x^2 + y^2)^k = \big(|x + iy|^2\big)^k = |x + iy|^{2k} = \left(|x + iy|^k\right)^2.$$
Mivel az abszolút érték **multiplikatív** ($|z^k| = |z|^k$ minden $k \in \mathbb{Z}$-re, ha $z \neq 0$):
$$|x + iy|^k = \left|(x + iy)^k\right|.$$
Helyettesítsük be a feladat feltételét, $(x + iy)^k = 12 - 5i$:
$$(x^2 + y^2)^k = \left|(x + iy)^k\right|^2 = |12 - 5i|^2 = 12^2 + (-5)^2 = 144 + 25 = \mathbf{169}.$$

*(Észrevehetjük, hogy $(5, 12, 13)$ egy pitagoraszi számhármas, így $|12 - 5i| = 13$, és $13^2 = 169$ — anélkül, hogy magát $k$-t, $x$-et vagy $y$-t ismernünk kellene!)*

::: elmelet
**Elméleti háttér — miért hasznos az abszolút érték és a norma a hatványozásnál?**

Az $N(z) = |z|^2 = z\overline{z} = x^2 + y^2$ mennyiséget a komplex szám **normájának** is nevezzük. Mivel $N(z_1 z_2) = N(z_1) N(z_2)$, a hatványozásra nézve $N(z^k) = N(z)^k$!
- Ezért **soha nem kell** egy $z^k = w$ egyenletből $k$-adik gyököt vonnunk, ha csak $z$ abszolút értéke vagy $x^2 + y^2$ hatványa a kérdés!
- Ugyanezt a trükköt használjuk a számelméletben (Gauss-egészek normája, ld. a 9. feladatot), illetve komplex egyenletek megoldhatóságánál (ld. 6. feladat 1. része).
:::

---

## 8. feladat

Oldjuk meg a következő egyenletrendszert a komplex számok halmazán, ahol $z$ és $w$ is komplex számok:
$$\begin{aligned} (1 + i)z - w &= -1 + 5i \\ 2z + (1 - i)w &= 6 + 2i \end{aligned}$$

**Megoldás.**

A komplex számok $\mathbb{C}$ halmaza test, ezért a lineáris egyenletrendszerek megoldására pontosan ugyanúgy működik a behelyettesítés, a Gauss-elimináció vagy a Cramer-szabály, mint $\mathbb{R}$ felett!

**1. módszer (behelyettesítéssel / eliminációval):**
1. Fejezzük ki $w$-t az első egyenletből:
   $$w = (1 + i)z + 1 - 5i.$$
2. Helyettesítsük be ezt a második egyenletbe:
   $$2z + (1 - i)\big((1 + i)z + 1 - 5i\big) = 6 + 2i.$$
3. Számoljuk ki a két szorzatot:
   - $(1 - i)(1 + i) = 1^2 - i^2 = 1 + 1 = 2$,
   - $(1 - i)(1 - 5i) = 1 - 5i - i + 5i^2 = (1 - 5) - 6i = -4 - 6i$.
   Beírva:
   $$2z + 2z + (-4 - 6i) = 6 + 2i \iff 4z = 10 + 8i \iff \mathbf{z = \frac{5}{2} + 2i}.$$
4. Helyettesítsük vissza $z$-t a $w$ kifejezésébe:
   $$w = (1 + i)\left(\frac{5}{2} + 2i\right) + 1 - 5i = \left(\frac{5}{2} + 2i + \frac{5}{2}i - 2\right) + 1 - 5i = \left(\frac{1}{2} + \frac{9}{2}i\right) + 1 - 5i = \mathbf{\frac{3}{2} - \frac{1}{2}i}.$$

**2. módszer (Cramer-szabállyal — ellenőrzésképp):**
Az együtthatómátrix determinánsa:
$$\Delta = \begin{vmatrix} 1 + i & -1 \\ 2 & 1 - i \end{vmatrix} = (1 + i)(1 - i) - (-1)\cdot 2 = 2 + 2 = 4 \neq 0.$$
$$\Delta_z = \begin{vmatrix} -1 + 5i & -1 \\ 6 + 2i & 1 - i \end{vmatrix} = (-1 + 5i)(1 - i) + (6 + 2i) = (-1 + i + 5i + 5) + 6 + 2i = 10 + 8i,$$
$$\Delta_w = \begin{vmatrix} 1 + i & -1 + 5i \\ 2 & 6 + 2i \end{vmatrix} = (1 + i)(6 + 2i) - 2(-1 + 5i) = (4 + 8i) + (2 - 10i) = 6 - 2i.$$
Innen $z = \frac{\Delta_z}{\Delta} = \frac{10 + 8i}{4} = \frac{5}{2} + 2i$ és $w = \frac{\Delta_w}{\Delta} = \frac{6 - 2i}{4} = \frac{3}{2} - \frac{1}{2}i$.

*Ellenőrzés az eredeti rendszerben:*
- $(1+i)(\frac{5}{2}+2i) - (\frac{3}{2}-\frac{1}{2}i) = (\frac{1}{2} + \frac{9}{2}i) - (\frac{3}{2} - \frac{1}{2}i) = -1 + 5i$. ✓
- $2(\frac{5}{2}+2i) + (1-i)(\frac{3}{2}-\frac{1}{2}i) = (5+4i) + (\frac{3}{2} - \frac{1}{2}i - \frac{3}{2}i - \frac{1}{2}) = (5+4i) + (1 - 2i) = 6 + 2i$. ✓

**A megoldás:** **$z = \dfrac{5}{2} + 2i$, $\;w = \dfrac{3}{2} - \dfrac{1}{2}i$**.

::: elmelet
**Elméleti háttér — lineáris algebra tetszőleges test felett.**

A lineáris egyenletrendszerek elmélete (Gauss-elimináció, determináns, Cramer-szabály, invertálhatóság) **nem függ** attól, hogy az együtthatók valós számok-e: bármely $K$ test (így $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$ vagy akár $\mathbb{Z}_p$) felett pontosan ugyanúgy érvényes.
Itt egy $2 \times 2$-es komplex rendszer valójában egy $4 \times 4$-es valós rendszernek felel meg ($\operatorname{Re} z, \operatorname{Im} z, \operatorname{Re} w, \operatorname{Im} w$ ismeretlenekkel) — komplex számokkal dolgozva azonban a dimenzió feleződik, és a számolás sokkal tömörebb!
:::

---

## 9. feladat

Mutassuk meg, hogy ha az $m$ és $n$ egész számok előállnak két négyzetszám összegeként, akkor $mn$ is előáll így.

**Megoldás.**

Tegyük fel, hogy az $m$ és $n$ egész számok felírhatók két egész szám négyzetének összegeként:
$$m = a^2 + b^2, \qquad n = c^2 + d^2 \qquad (a, b, c, d \in \mathbb{Z}).$$

Használjuk a komplex számok abszolút értékének multiplikativitását! Tekintsük a $z = a + bi$ és $w = c + di$ komplex számokat (úgynevezett **Gauss-egészeket**, mivel valós és képzetes részük is egész szám).
Ezek abszolút értékének négyzete pontosan $m$ és $n$:
$$|z|^2 = |a + bi|^2 = a^2 + b^2 = m, \qquad |w|^2 = |c + di|^2 = c^2 + d^2 = n.$$

Szorozzuk össze a két komplex számot:
$$z \cdot w = (a + bi)(c + di) = (ac - bd) + (ad + bc)i.$$
Mivel $a, b, c, d \in \mathbb{Z}$, a szorzat valós része ($X = ac - bd$) és képzetes része ($Y = ad + bc$) is **egész szám**!
Most használjuk a $|zw| = |z||w|$ azonosság négyzetét:
$$mn = |z|^2 \cdot |w|^2 = |z \cdot w|^2 = \big|(ac - bd) + (ad + bc)i\big|^2 = (ac - bd)^2 + (ad + bc)^2.$$
Így $mn$-t két egész szám négyzetének összegeként állítottuk elő! $\blacksquare$

*(Megjegyzés: ha $w$ helyett a $\overline{w} = c - di$ konjugáltat szorozzuk $z$-vel, akkor egy **második** előállítást is kapunk: $mn = |z\overline{w}|^2 = (ac + bd)^2 + (ad - bc)^2$! Például $5 = 1^2 + 2^2$ és $13 = 2^2 + 3^2$ esetén $65 = (2 - 6)^2 + (3 + 4)^2 = 4^2 + 7^2$ és $(2 + 6)^2 + (3 - 4)^2 = 8^2 + 1^2$!)*

::: elmelet
**Elméleti háttér — a Brahmagupta–Fibonacci-azonosság és Fermat kétnégyzet-tétele.**

1. **Brahmagupta–Fibonacci-azonosság (7. század):**
   $$(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2 = (ac + bd)^2 + (ad - bc)^2.$$
   Ez tisztán algebrai azonosság (kibontva a vegyes tagok $\pm 2abcd$ kiejtik egymást), de a komplex számok $|zw|^2 = |z|^2 |w|^2$ tulajdonsága rögtön megmagyarázza, *miért* létezik és *honnan* jönnek a $(ac \mp bd)$ és $(ad \pm bc)$ formulák!
2. **Kapcsolat Fermat kétnégyzet-tételével:** Mivel a két négyzetösszeg alakú számok halmaza **zárt a szorzásra**, egy pozitív egész szám akkor írható fel $x^2 + y^2$-ként, ha a prímosztói felírhatók (vagy a $4k + 3$ típusú prímosztói páros kitevőn szerepelnek, hiszen $p = 4k + 1$ mindig két négyzet összege).
:::

---

## 10. feladat

Oldjuk meg az alábbi egyenleteket: $x^2 + 9 = 0$, $x^2 = -8$, $x^2 - 4x + 13 = 0$, $x^2 - 4ix - 5 = 0$. Írjuk is föl a megfelelő polinomokat gyöktényezős alakban $\mathbb{C}$ fölött.

**Megoldás.**

1. **$x^2 + 9 = 0$:**
   $$x^2 = -9 = 9i^2 \implies x = \pm \sqrt{-9} = \mathbf{\pm 3i}.$$
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 + 9 = \mathbf{(x - 3i)(x + 3i)}.$$

2. **$x^2 = -8$ (azaz $x^2 + 8 = 0$):**
   $$x^2 = -8 = 8i^2 \implies x = \pm \sqrt{8}\,i = \mathbf{\pm 2\sqrt{2}\,i}.$$
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 + 8 = \mathbf{(x - 2\sqrt{2}\,i)(x + 2\sqrt{2}\,i)}.$$

3. **$x^2 - 4x + 13 = 0$:**
   Teljes négyzetté alakítva (vagy megoldóképlettel):
   $$x^2 - 4x + 13 = (x - 2)^2 + 9 = 0 \iff (x - 2)^2 = -9 \iff x - 2 = \pm 3i \implies \mathbf{x_{1,2} = 2 \pm 3i}.$$
   *(Megoldóképlettel: $D = (-4)^2 - 4\cdot 1\cdot 13 = 16 - 52 = -36 = (6i)^2$, $x_{1,2} = \frac{4 \pm 6i}{2} = 2 \pm 3i$.)*
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 - 4x + 13 = \mathbf{\big(x - (2 + 3i)\big)\big(x - (2 - 3i)\big) = (x - 2 - 3i)(x - 2 + 3i)}.$$

4. **$x^2 - 4ix - 5 = 0$:**
   *1. út (teljes négyzetté alakítással):* Mivel $(x - 2i)^2 = x^2 - 4ix + (2i)^2 = x^2 - 4ix - 4$, írjuk át az egyenletet:
   $$(x - 2i)^2 - 1 = 0 \iff (x - 2i)^2 = 1 \iff x - 2i = \pm 1 \implies x_1 = \mathbf{1 + 2i},\quad x_2 = \mathbf{-1 + 2i}.$$
   *2. út (megoldóképlettel):*
   $$D = (-4i)^2 - 4 \cdot 1 \cdot (-5) = -16 + 20 = 4 \implies x_{1,2} = \frac{4i \pm \sqrt{4}}{2} = \frac{4i \pm 2}{2} = \pm 1 + 2i.$$
   Gyöktényezős alak $\mathbb{C}[x]$-ben:
   $$x^2 - 4ix - 5 = \mathbf{\big(x - (1 + 2i)\big)\big(x - (-1 + 2i)\big) = (x - 1 - 2i)(x + 1 - 2i)}.$$

::: elmelet
**Elméleti háttér — valós vs. komplex együtthatós másodfokú egyenletek.**

1. **Valós együtthatós polinomok** (mint az első három): ha egy $x_1 = u + vi$ nem valós szám gyök, akkor konjugáltja, $\overline{x_1} = u - vi$ **szintén gyök** ($\overline{f(x_1)} = f(\overline{x_1}) = 0$). Így $\mathbb{C}$ felett konjugált gyökpárokba rendeződnek.
2. **Komplex együtthatós polinomok** (mint a 4., $x^2 - 4ix - 5$): itt a konjugáltak már **nem** kellenek, hogy gyökök legyenek! Az $1 + 2i$ és $-1 + 2i$ gyökök *nem* egymás konjugáltjai (hanem a $2i$-re nézve szimmetrikusak, mivel $x_1 + x_2 = 4i$)!
3. A megoldóképlet ($x = \frac{-b \pm \sqrt{D}}{2a}$) mindkét esetben maradéktalanul működik, mert teljes négyzetté alakítással vezettük le, amely bármely testben érvényes, ahol $2 \neq 0$ és létezik $D$ négyzetgyöke (és $\mathbb{C}$-ben minden számnak van négyzetgyöke!).
:::

---

## 11. feladat

Határozzuk meg azokat a $c + di$ számokat, melyek négyzete $5 + 12i$. Oldjuk meg az $x^2 + (2i - 3)x + (5 - i) = 0$ egyenletet.

**Megoldás.**

### 1. Az $5 + 12i$ komplex négyzetgyökeinek meghatározása

Keressük azokat a $z = c + di$ ($c, d \in \mathbb{R}$) számokat, amelyekre $(c + di)^2 = 5 + 12i$.
Fejtsük ki a bal oldalt:
$$(c^2 - d^2) + 2cd\,i = 5 + 12i.$$
Vessük össze a valós részeket, a képzetes részeket, **és vegyük mindkét oldal abszolút értékét** (ez adja meg a legegyszerűbben a harmadik egyenletet!):
1. $c^2 - d^2 = 5$,
2. $2cd = 12 \implies cd = 6$,
3. $|z|^2 = c^2 + d^2 = |5 + 12i| = \sqrt{5^2 + 12^2} = \sqrt{25 + 144} = \sqrt{169} = 13$.

Adjuk össze és vonjuk ki az (1) és (3) egyenleteket:
- Összeadva: $2c^2 = 5 + 13 = 18 \implies c^2 = 9 \implies c = \pm 3$.
- Kivonva: $2d^2 = 13 - 5 = 8 \implies d^2 = 4 \implies d = \pm 2$.

A $4$ előjel-kombináció közül a (2) feltétel ($cd = 6 > 0$) választja ki a helyeseket: $c$-nek és $d$-nek **azonos előjelűnek** kell lennie!
- $c = 3, d = 2 \implies 3 + 2i$,
- $c = -3, d = -2 \implies -3 - 2i$.

*Ellenőrzés:* $(3 + 2i)^2 = 9 + 12i - 4 = 5 + 12i$. ✓

**A keresett $c + di$ számok:** **$\pm(3 + 2i)$**, azaz **$3 + 2i$** és **$-3 - 2i$**.

---

### 2. Az $x^2 + (2i - 3)x + (5 - i) = 0$ egyenlet megoldása

Alkalmazzuk a másodfokú megoldóképletet ($a = 1$, $b = 2i - 3$, $c = 5 - i$):
1. **A diszkrimináns kiszámítása:**
   $$D = b^2 - 4ac = (2i - 3)^2 - 4\cdot 1\cdot (5 - i) = (4i^2 - 12i + 9) - 20 + 4i = (5 - 12i) - 20 + 4i = -15 - 8i.$$
2. **A $D = -15 - 8i$ négyzetgyökeinek meghatározása:**
   Legyen $(u + vi)^2 = -15 - 8i$ ($u, v \in \mathbb{R}$). Ugyanazzal a módszerrel:
   - $u^2 - v^2 = -15$,
   - $2uv = -8 \implies uv = -4 < 0$ ($u$ és $v$ **ellentétes** előjelű!),
   - $u^2 + v^2 = |-15 - 8i| = \sqrt{(-15)^2 + (-8)^2} = \sqrt{225 + 64} = \sqrt{289} = 17$.
   Összeadva és kivonva az 1. és 3. egyenletet:
   $$2u^2 = 2 \implies u = \pm 1, \qquad 2v^2 = 32 \implies v = \pm 4.$$
   Mivel $uv = -4 < 0$, az ellentétes előjelű párok: **$u + vi = \pm(1 - 4i)$**.
   *(Ellenőrzés: $(1 - 4i)^2 = 1 - 8i - 16 = -15 - 8i$. ✓)*
3. **A gyökök kiszámítása:**
   $$x_{1,2} = \frac{-b \pm \sqrt{D}}{2a} = \frac{(3 - 2i) \pm (1 - 4i)}{2}:$$
   - $x_1 = \dfrac{(3 - 2i) + (1 - 4i)}{2} = \dfrac{4 - 6i}{2} = \mathbf{2 - 3i}$,
   - $x_2 = \dfrac{(3 - 2i) - (1 - 4i)}{2} = \dfrac{2 + 2i}{2} = \mathbf{1 + i}$.

*Ellenőrzés Viète-formulákkal:*
- Összegük: $x_1 + x_2 = (2 - 3i) + (1 + i) = 3 - 2i = -(2i - 3) = -\frac{b}{a}$. ✓
- Szorzatuk: $x_1 x_2 = (2 - 3i)(1 + i) = 2 + 2i - 3i - 3i^2 = 5 - i = \frac{c}{a}$. ✓

**Az egyenlet megoldásai:** **$x_1 = 2 - 3i$** és **$x_2 = 1 + i$**.

::: elmelet
**Elméleti háttér — a komplex négyzetgyök algebrai képlete és az abszolút értékes trükk.**

Miért jobb az $u^2 + v^2 = \sqrt{A^2 + B^2}$ egyenletet behozni az $u^2 - v^2 = A$, $2uv = B$ rendszerhez ahelyett, hogy behelyettesítenénk $v = \frac{B}{2u}$-t?
- Ha behelyettesítenénk, egy $4u^4 - 4Au^2 - B^2 = 0$ másodfokú egyenletet kellene megoldani $u^2$-re (ami épp $u^2 = \frac{A + \sqrt{A^2+B^2}}{2}$-t adná).
- Az abszolút érték $|(u+vi)^2| = |u+vi|^2 \implies u^2 + v^2 = |A+Bi|$ egyenlet ezt **egy lépésben** lineáris rendszerré alakítja $u^2$-re és $v^2$-re, így azonnal leolvasható:
  $$\sqrt{A + Bi} = \pm\left(\sqrt{\frac{|A + Bi| + A}{2}} + \operatorname{sgn}(B)\, i \sqrt{\frac{|A + Bi| - A}{2}}\right) \qquad (B \neq 0)!$$
:::

---

## 12. feladat

Hozzuk trigonometrikus alakra a következő komplex számokat: $\sqrt{3} + i$, $-2 + 2i$, $-1 - \sqrt{3}i$, $-5i$, $-1 + i$, $\sqrt{3} - 3i$, $-\sin(20^\circ) + i\cos(20^\circ)$, $-\cos\beta + i\sin\beta$, $1 + \cos\alpha + i\sin\alpha$ és $\dfrac{1 - i\operatorname{tg}\beta}{1 + i\operatorname{tg}\beta}$.

**Megoldás.**

Emlékeztető: a $z = a + bi \neq 0$ komplex szám trigonometrikus alakja $z = r(\cos\varphi + i\sin\varphi)$, ahol **$r = |z| = \sqrt{a^2 + b^2} > 0$**, a $\varphi$ szöget pedig a $\cos\varphi = \frac{a}{r}$ és $\sin\varphi = \frac{b}{r}$ egyenletek együtt határozzák meg (figyelembe véve, melyik síknegyedben van $(a, b)$!).

1. **$z_1 = \sqrt{3} + i$:**
   $r = \sqrt{3 + 1} = 2$. $\cos\varphi = \frac{\sqrt{3}}{2}$, $\sin\varphi = \frac{1}{2}$ (I. síknegyed) $\implies \varphi = 30^\circ = \frac{\pi}{6}$:
   $$z_1 = \mathbf{2(\cos 30^\circ + i\sin 30^\circ)} = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right).$$

2. **$z_2 = -2 + 2i$:**
   $r = \sqrt{(-2)^2 + 2^2} = \sqrt{8} = 2\sqrt{2}$. $\cos\varphi = -\frac{\sqrt{2}}{2}$, $\sin\varphi = \frac{\sqrt{2}}{2}$ (II. síknegyed) $\implies \varphi = 135^\circ = \frac{3\pi}{4}$:
   $$z_2 = \mathbf{2\sqrt{2}(\cos 135^\circ + i\sin 135^\circ)} = 2\sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right).$$

3. **$z_3 = -1 - \sqrt{3}i$:**
   $r = \sqrt{(-1)^2 + (-\sqrt{3})^2} = \sqrt{4} = 2$. $\cos\varphi = -\frac{1}{2}$, $\sin\varphi = -\frac{\sqrt{3}}{2}$ (III. síknegyed) $\implies \varphi = 240^\circ = \frac{4\pi}{3}$:
   $$z_3 = \mathbf{2(\cos 240^\circ + i\sin 240^\circ)} = 2\left(\cos\frac{4\pi}{3} + i\sin\frac{4\pi}{3}\right).$$

4. **$z_4 = -5i$:**
   $r = 5$. A negatív képzetes tengelyen fekszik ($\cos\varphi = 0$, $\sin\varphi = -1$), így $\varphi = 270^\circ = \frac{3\pi}{2}$:
   $$z_4 = \mathbf{5(\cos 270^\circ + i\sin 270^\circ)} = 5\left(\cos\frac{3\pi}{2} + i\sin\frac{3\pi}{2}\right).$$

5. **$z_5 = -1 + i$:**
   $r = \sqrt{1 + 1} = \sqrt{2}$. $\cos\varphi = -\frac{\sqrt{2}}{2}$, $\sin\varphi = \frac{\sqrt{2}}{2}$ (II. síknegyed) $\implies \varphi = 135^\circ = \frac{3\pi}{4}$:
   $$z_5 = \mathbf{\sqrt{2}(\cos 135^\circ + i\sin 135^\circ)} = \sqrt{2}\left(\cos\frac{3\pi}{4} + i\sin\frac{3\pi}{4}\right).$$

6. **$z_6 = \sqrt{3} - 3i$:**
   $r = \sqrt{(\sqrt{3})^2 + (-3)^2} = \sqrt{3 + 9} = \sqrt{12} = 2\sqrt{3}$.
   $\cos\varphi = \frac{\sqrt{3}}{2\sqrt{3}} = \frac{1}{2}$, $\sin\varphi = -\frac{3}{2\sqrt{3}} = -\frac{\sqrt{3}}{2}$ (IV. síknegyed) $\implies \varphi = 300^\circ = \frac{5\pi}{3}$ (vagy $-60^\circ$):
   $$z_6 = \mathbf{2\sqrt{3}(\cos 300^\circ + i\sin 300^\circ)} = 2\sqrt{3}\left(\cos\frac{5\pi}{3} + i\sin\frac{5\pi}{3}\right).$$

7. **$z_7 = -\sin 20^\circ + i\cos 20^\circ$:**
   Használjuk a $90^\circ$-kal való eltolás azonosságait: $\cos(90^\circ + \vartheta) = -\sin\vartheta$ és $\sin(90^\circ + \vartheta) = \cos\vartheta$! Így $\vartheta = 20^\circ$-ra $90^\circ + 20^\circ = 110^\circ$:
   $$z_7 = \mathbf{\cos 110^\circ + i\sin 110^\circ} \qquad (r = 1,\; \varphi = 110^\circ).$$

8. **$z_8 = -\cos\beta + i\sin\beta$:**
   Használjuk a $\cos(180^\circ - \beta) = -\cos\beta$ és $\sin(180^\circ - \beta) = \sin\beta$ azonosságokat (amelyek minden $\beta \in \mathbb{R}$-re igazak!):
   $$z_8 = \mathbf{\cos(180^\circ - \beta) + i\sin(180^\circ - \beta)} = \cos(\pi - \beta) + i\sin(\pi - \beta) \qquad (r = 1).$$

9. **$z_9 = 1 + \cos\alpha + i\sin\alpha$:**
   Alkalmazzuk a félszög-azonosságokat: $1 + \cos\alpha = 2\cos^2\frac{\alpha}{2}$ és $\sin\alpha = 2\sin\frac{\alpha}{2}\cos\frac{\alpha}{2}$. Emeljük ki a $2\cos\frac{\alpha}{2}$ tényezőt:
   $$z_9 = 2\cos^2\frac{\alpha}{2} + 2i\sin\frac{\alpha}{2}\cos\frac{\alpha}{2} = 2\cos\frac{\alpha}{2}\left(\cos\frac{\alpha}{2} + i\sin\frac{\alpha}{2}\right).$$
   **Vigyázat!** A trigonometrikus alakban a sugár nemnegatív ($r \ge 0$), ezért szét kell választani $\cos\frac{\alpha}{2}$ előjele szerint:
   - Ha $\cos\frac{\alpha}{2} > 0$: már trigonometrikus alak, $\mathbf{2\cos\frac{\alpha}{2}\left(\cos\frac{\alpha}{2} + i\sin\frac{\alpha}{2}\right)}$.
   - Ha $\cos\frac{\alpha}{2} < 0$: tegyük pozitívvá a sugarat egy $-1 = \cos 180^\circ + i\sin 180^\circ$ szorzóval ($180^\circ$-os eltolással):
     $$z_9 = \mathbf{-2\cos\frac{\alpha}{2}\left(\cos\left(\frac{\alpha}{2} + 180^\circ\right) + i\sin\left(\frac{\alpha}{2} + 180^\circ\right)\right)}.$$
   - Ha $\cos\frac{\alpha}{2} = 0$ (azaz $\alpha = (2k+1)180^\circ$): $z_9 = \mathbf{0}$ (a nullának nincs egyértelmű argumentuma, $r = 0$).

10. **$z_{10} = \dfrac{1 - i\operatorname{tg}\beta}{1 + i\operatorname{tg}\beta}$** (értelmezve, ha $\cos\beta \neq 0$, vagyis $\beta \neq \frac{\pi}{2} + k\pi$):
    Írjuk át $\operatorname{tg}\beta = \frac{\sin\beta}{\cos\beta}$ alakba, majd bővítsük a törtet $\cos\beta$-val:
    $$z_{10} = \frac{\cos\beta - i\sin\beta}{\cos\beta + i\sin\beta} = \frac{\cos(-\beta) + i\sin(-\beta)}{\cos\beta + i\sin\beta}.$$
    Két $1$ abszolút értékű szám hányadosának abszolút értéke $1$, szöge pedig a szögek különbsége ($-\beta - \beta = -2\beta$):
    $$z_{10} = \mathbf{\cos(-2\beta) + i\sin(-2\beta)}$$
    *(vagy $-2\beta \bmod 360^\circ$ szerint; ellenőrzés algebrailag: $(\cos\beta - i\sin\beta)^2 = \cos^2\beta - \sin^2\beta - 2i\sin\beta\cos\beta = \cos(2\beta) - i\sin(2\beta) = \cos(-2\beta) + i\sin(-2\beta)$!)*.

::: elmelet
**Elméleti háttér — a trigonometrikus alak csapdái ($\varphi$ szög és $r > 0$ előjel).**

1. **Miért NEM elég az $\operatorname{arctg}\frac{b}{a}$ képlet a szöghez?** Mert a tangens $\pi$ ($180^\circ$) periódusú, így $(a, b)$ és $(-a, -b)$ tangense ugyanaz, holott argumentumuk $180^\circ$-kal eltér! Mindig ellenőrizzük mind a $\cos\varphi = \frac{a}{r}$, mind a $\sin\varphi = \frac{b}{r}$ előjelét (vagy rajzoljuk le fejben, melyik síknegyedbe esik a pont).
2. **A „$+1$ eltüntetése” ($1 + \cos\alpha + i\sin\alpha$):** Geometria szemlélettel: az origóból húzzunk $1$ és $e^{i\alpha}$ vektorokat; ezek összege a két $1$ oldalú rombusz átlója, amely pontosan a szögfelező $\frac{\alpha}{2}$ irányába mutat, hossza pedig $\left|2\cos\frac{\alpha}{2}\right|$!
:::

---

## 13. feladat

Legyen $u = 2\left(\cos\frac{\pi}{6} + i\sin\frac{\pi}{6}\right)$ és $v = 3\left(\cos\frac{\pi}{4} + i\sin\frac{\pi}{4}\right)$. Számítsuk ki az $u \cdot v$ és az $\frac{u}{v}$ kifejezések értékét! A végeredményt trigonometrikus alakban adjuk meg.

**Megoldás.**

A trigonometrikus alakú komplex számok szorzási és osztási szabálya szerint:
- **Szorzáskor** az abszolút értékek összeszorzódnak ($r_1 r_2$), a szögek pedig **összeadódnak** ($\varphi_1 + \varphi_2$).
- **Osztáskor** az abszolút értékek elosztódnak ($\frac{r_1}{r_2}$), a szögek pedig **kivonódnak** ($\varphi_1 - \varphi_2$).

1. **Az $u \cdot v$ szorzat:**
   - Abszolút érték: $r = 2 \cdot 3 = 6$.
   - Szög: $\frac{\pi}{6} + \frac{\pi}{4} = \frac{2\pi + 3\pi}{12} = \frac{5\pi}{12}$.
   Tehát:
   $$u \cdot v = \mathbf{6\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)}.$$

2. **Az $\frac{u}{v}$ hányados:**
   - Abszolút érték: $r = \frac{2}{3}$.
   - Szög: $\frac{\pi}{6} - \frac{\pi}{4} = \frac{2\pi - 3\pi}{12} = -\frac{\pi}{12}$. (Ha a $[0, 2\pi)$ alaptartományban akarjuk megadni: $-\frac{\pi}{12} + 2\pi = \frac{23\pi}{12}$.)
   Tehát:
   $$\frac{u}{v} = \mathbf{\frac{2}{3}\left(\cos\left(-\frac{\pi}{12}\right) + i\sin\left(-\frac{\pi}{12}\right)\right)} = \mathbf{\frac{2}{3}\left(\cos\frac{23\pi}{12} + i\sin\frac{23\pi}{12}\right)}.$$

::: elmelet
**Elméleti háttér és bizonyítás — miért adódnak össze a szögek szorzáskor?**

Szorozzuk össze algebrailag a $z_1 = r_1(\cos\varphi_1 + i\sin\varphi_1)$ és $z_2 = r_2(\cos\varphi_2 + i\sin\varphi_2)$ számokat:
$$\begin{aligned}
z_1 z_2 &= r_1 r_2 \big[(\cos\varphi_1 \cos\varphi_2 - \sin\varphi_1 \sin\varphi_2) + i(\sin\varphi_1 \cos\varphi_2 + \cos\varphi_1 \sin\varphi_2)\big] \\
&= r_1 r_2 \big(\cos(\varphi_1 + \varphi_2) + i\sin(\varphi_1 + \varphi_2)\big),
\end{aligned}$$
a szinusz és koszinusz addíciós tételei miatt! Az osztáshoz elég észrevenni, hogy $z_2^{-1} = \frac{1}{r_2}(\cos(-\varphi_2) + i\sin(-\varphi_2))$ (hiszen szorzatuk $1 \cdot (\cos 0 + i\sin 0) = 1$), majd szorozni $z_1$-gyel. $\blacksquare$
:::

---

## 14. feladat

Mennyi $-\cos(50^\circ) - i\sin(50^\circ)$ szöge? Ha $z$ szöge $75^\circ$, akkor mennyi $2026/\overline{z}^4$ szöge? Ha $w$ abszolút értéke 1, szöge pedig $45^\circ$, akkor mennyi $w^3/\overline{w}$?

**Megoldás.**

*(Az argumentumokat a $[0^\circ, 360^\circ)$ intervallumban adjuk meg, megjegyezve az azzal kongruens negatív szöget is.)*

1. **A $-\cos 50^\circ - i\sin 50^\circ$ szöge:**
   A $-1 = \cos 180^\circ + i\sin 180^\circ$ tényezővel való szorzás (vagy a $\cos(\varphi + 180^\circ) = -\cos\varphi$, $\sin(\varphi + 180^\circ) = -\sin\varphi$ azonosság) miatt a szög $180^\circ$-kal nő (az origóra való tükrözés):
   $$-\cos 50^\circ - i\sin 50^\circ = \cos(50^\circ + 180^\circ) + i\sin(50^\circ + 180^\circ) = \cos 230^\circ + i\sin 230^\circ.$$
   **A szög: $230^\circ$** (vagy $-130^\circ$).

2. **A $2026 / \overline{z}^4$ szöge, ha $\arg z = 75^\circ$:**
   Használjuk az argumentum műveleti szabályait ($360^\circ$ többszöröséig):
   - $\arg(\overline{z}) = -\arg z = -75^\circ$ (a konjugált a valós tengelyre vett tükörkép).
   - $\arg(\overline{z}^4) = 4 \cdot \arg(\overline{z}) = 4 \cdot (-75^\circ) = -300^\circ$.
   - A $2026$ pozitív valós szám, így $\arg(2026) = 0^\circ$.
   - Osztáskor a szögek kivonódnak:
     $$\arg\left(\frac{2026}{\overline{z}^4}\right) = \arg(2026) - \arg(\overline{z}^4) = 0^\circ - (-300^\circ) = \mathbf{300^\circ} \qquad (\text{vagy } -60^\circ).$$

3. **A $w^3 / \overline{w}$ értéke, ha $|w| = 1$ és $\arg w = 45^\circ$:**
   Mivel $|w| = 1$, a 3. feladat szerint $\overline{w} = \frac{1}{w}$, vagyis $\frac{1}{\overline{w}} = w$!
   Ezért a tört egyszerűsíthető egyetlen hatvánnyá:
   $$\frac{w^3}{\overline{w}} = w^3 \cdot w = w^4.$$
   A Moivre-formula szerint ($|w| = 1$, $\arg w = 45^\circ$):
   $$w^4 = 1^4\big(\cos(4 \cdot 45^\circ) + i\sin(4 \cdot 45^\circ)\big) = \cos 180^\circ + i\sin 180^\circ = \mathbf{-1}.$$
   *(Ellenőrzés algebrailag: $w = \frac{1+i}{\sqrt{2}}$, $w^2 = i$, $w^4 = i^2 = -1$. ✓)*

::: elmelet
**Elméleti háttér — az argumentum „logaritmus-szerű” szabályai.**

A nem nulla komplex számoknál az argumentum (modulo $2\pi$, illetve $360^\circ$) pontosan úgy viselkedik, mint a logaritmus:
$$\arg(zw) \equiv \arg z + \arg w, \qquad \arg\left(\frac{z}{w}\right) \equiv \arg z - \arg w, \qquad \arg(z^n) \equiv n\arg z, \qquad \arg(\overline{z}) \equiv -\arg z.$$
Az Euler-formula ($z = r e^{i\varphi}$) révén ez teljesen érthető, hiszen a szorzás az $e^{i\varphi}$ kitevőinek összeadását jelenti! (Vigyázat: ha egy **negatív** valós számmal, pl. $-2026$-tal osztunk vagy szorzunk, annak argumentuma $180^\circ$, nem $0^\circ$!)
:::

---

## 15. feladat

Mondjuk ki, és bizonyítsuk be a Moivre-formulát természetes kitevőkre. A formula, valamint a binomiális tétel felhasználásával fejezzük ki a $\cos(3x)$ és a $\sin(3x)$ függvényeket kizárólag $\cos x$ és $\sin x$ hatványainak segítségével.

**Megoldás.**

### 1. A Moivre-formula kimondása és bizonyítása

**Tétel (Moivre-formula):** *Minden $x \in \mathbb{R}$ valós számra és minden $n \in \mathbb{N}$ természetes számra fennáll:*
$$(\cos x + i\sin x)^n = \cos(nx) + i\sin(nx).$$
*(Általánosabban $z = r(\cos x + i\sin x)$-re: $z^n = r^n(\cos(nx) + i\sin(nx))$.)*

**Bizonyítás ($n \in \mathbb{N}$ szerinti teljes indukcióval):**
- **Alapeset ($n = 0$ és $n = 1$):**
  - $n = 0$-ra: bal oldal $(\cos x + i\sin x)^0 = 1$, jobb oldal $\cos 0 + i\sin 0 = 1 + 0i = 1$. Igaz.
  - $n = 1$-re: $(\cos x + i\sin x)^1 = \cos x + i\sin x$. Igaz.
- **Indukciós lépés ($n \to n + 1$):**
  Tegyük fel, hogy egy rögzített $n \ge 0$-ra $(\cos x + i\sin x)^n = \cos(nx) + i\sin(nx)$.
  Szorozzuk meg mindkét oldalt $(\cos x + i\sin x)$-szel, majd alkalmazzuk a trigonometrikus addíciós tételeket:
  $$\begin{aligned}
  (\cos x + i\sin x)^{n+1} &= (\cos x + i\sin x)^n (\cos x + i\sin x) \\
  &= \big(\cos(nx) + i\sin(nx)\big)(\cos x + i\sin x) \\
  &= \big(\cos(nx)\cos x - \sin(nx)\sin x\big) + i\big(\sin(nx)\cos x + \cos(nx)\sin x\big) \\
  &= \cos\big((n + 1)x\big) + i\sin\big((n + 1)x\big).
  \end{aligned}$$
  Ez pontosan az állítás $(n + 1)$-re. A teljes indukció elve alapján a formula minden $n \in \mathbb{N}$-re igaz. $\blacksquare$

---

### 2. A $\cos(3x)$ és $\sin(3x)$ kifejezése a binomiális tétellel

Alkalmazzuk a Moivre-formulát $n = 3$-ra:
$$\cos(3x) + i\sin(3x) = (\cos x + i\sin x)^3.$$
Jelölje röviden $c = \cos x$ és $s = \sin x$, és fejtsük ki a jobb oldalt az $(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3$ binomiális tétellel:
$$\begin{aligned}
(\cos x + i\sin x)^3 &= c^3 + 3c^2 (is) + 3c (is)^2 + (is)^3 \\
&= c^3 + 3c^2 s\,i - 3cs^2 - s^3\,i \\
&= (c^3 - 3cs^2) + i(3c^2 s - s^3).
\end{aligned}$$
Mivel $\cos(3x), \sin(3x), c, s$ mind **valós** számok, két komplex szám egyenlőségéből a valós és képzetes részek külön-külön egyenlők:
$$\mathbf{\cos(3x) = \cos^3 x - 3\cos x \sin^2 x}, \qquad \mathbf{\sin(3x) = 3\cos^2 x \sin x - \sin^3 x}.$$

*(Ha egyetlen függvénnyel szeretnénk felírni a $\sin^2 x + \cos^2 x = 1$ felhasználásával:*
- $\cos(3x) = \cos^3 x - 3\cos x(1 - \cos^2 x) = 4\cos^3 x - 3\cos x$,
- $\sin(3x) = 3(1 - \sin^2 x)\sin x - \sin^3 x = 3\sin x - 4\sin^3 x$.)

::: elmelet
**Elméleti háttér — a Moivre-formula negatív kitevőkre és a Csebisev-polinomok.**

1. **Kiterjesztés negatív egészekre:** Ha $m = -n < 0$, akkor $(\cos x + i\sin x)^{-n} = \frac{1}{\cos(nx) + i\sin(nx)} = \cos(nx) - i\sin(nx) = \cos(-nx) + i\sin(-nx)$, tehát a Moivre-formula **minden $n \in \mathbb{Z}$ egész kitevőre** érvényes!
2. **Csebisev-polinomok ($T_n$):** A fenti eljárással tetszőleges $n \ge 1$-re kifejezhető $\cos(nx)$ kizárólag $\cos x$ hatványaival (mert a valós részben csak $\sin^{2k} x = (1 - \cos^2 x)^k$ páros hatványok szerepelnek!): például $T_2(c) = 2c^2 - 1$, $T_3(c) = 4c^3 - 3c$, $T_4(c) = 8c^4 - 8c^2 + 1$. Ezek az ún. elsőfajú Csebisev-polinomok, amelyek a közelítéselméletben kiemelt szerepet játszanak.
:::

---

## 16. feladat

Mennyi az értéke a $(\sin(\pi/12) + i\cos(\pi/12))^{12}$ és a $(1 + \cos(\pi/5) + i\sin(\pi/5))^5$ kifejezéseknek?

**Megoldás.**

Mindkét hatványozás előtt az alapot szabályos $r(\cos\varphi + i\sin\varphi)$ trigonometrikus alakra hozzuk, majd alkalmazzuk a Moivre-formulát!

### 1. $\left(\sin\frac{\pi}{12} + i\cos\frac{\pi}{12}\right)^{12}$

**Figyelem!** A zárójel belseje még **nem** szabályos trigonometrikus alak, mert a valós részben $\sin$ áll, a képzetesben pedig $\cos$!
Használjuk a pótszög-azonosságokat ($\sin\alpha = \cos(\frac{\pi}{2} - \alpha)$ és $\cos\alpha = \sin(\frac{\pi}{2} - \alpha)$):
$$\frac{\pi}{2} - \frac{\pi}{12} = \frac{6\pi - \pi}{12} = \frac{5\pi}{12}.$$
Tehát:
$$\sin\frac{\pi}{12} + i\cos\frac{\pi}{12} = \cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}.$$
Most már alkalmazható a Moivre-formula ($n = 12$-re):
$$\left(\cos\frac{5\pi}{12} + i\sin\frac{5\pi}{12}\right)^{12} = \cos\left(12 \cdot \frac{5\pi}{12}\right) + i\sin\left(12 \cdot \frac{5\pi}{12}\right) = \cos(5\pi) + i\sin(5\pi) = -1 + 0i = \mathbf{-1}.$$

---

### 2. $\left(1 + \cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)^5$

1. **Az alap trigonometrikus alakra hozása:**
   A 12. feladat 9. részében levezetett félszög-átalakítással ($\alpha = \frac{\pi}{5}$, így $\frac{\alpha}{2} = \frac{\pi}{10}$, és $\cos\frac{\pi}{10} > 0$, mert $0 < \frac{\pi}{10} = 18^\circ < 90^\circ$):
   $$1 + \cos\frac{\pi}{5} + i\sin\frac{\pi}{5} = 2\cos^2\frac{\pi}{10} + 2i\sin\frac{\pi}{10}\cos\frac{\pi}{10} = 2\cos\frac{\pi}{10}\left(\cos\frac{\pi}{10} + i\sin\frac{\pi}{10}\right).$$
2. **Hatványozás a Moivre-formulával:**
   $$\begin{aligned}
   \left(1 + \cos\frac{\pi}{5} + i\sin\frac{\pi}{5}\right)^5 &= \left(2\cos\frac{\pi}{10}\right)^5 \left(\cos\frac{\pi}{10} + i\sin\frac{\pi}{10}\right)^5 \\
   &= 32\cos^5\frac{\pi}{10} \left(\cos\frac{5\pi}{10} + i\sin\frac{5\pi}{10}\right) \\
   &= 32\cos^5\frac{\pi}{10} \left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right) \\
   &= \mathbf{32\cos^5\frac{\pi}{10} \cdot i}.
   \end{aligned}$$
3. **Pontos gyökös érték meghatározása (ráadás):**
   A szabályos ötszög (és tízszög) szögfüggvényeiből $\cos\frac{\pi}{5} = \cos 36^\circ = \frac{1 + \sqrt{5}}{4}$ (mert $x = 36^\circ$ esetén $\sin 2x = \sin 3x \implies 2\sin x\cos x = (4\cos^2 x - 1)\sin x \implies 4\cos^2 x - 2\cos x - 1 = 0$).
   Innen a félszög-képlettel:
   $$\cos^2\frac{\pi}{10} = \frac{1 + \cos\frac{\pi}{5}}{2} = \frac{1 + \frac{1 + \sqrt{5}}{4}}{2} = \frac{5 + \sqrt{5}}{8}.$$
   Tehát:
   $$32\cos^5\frac{\pi}{10}\, i = 32 \left(\frac{5 + \sqrt{5}}{8}\right)^2 \sqrt{\frac{5 + \sqrt{5}}{8}}\; i = \frac{32}{64}(30 + 10\sqrt{5})\sqrt{\frac{5 + \sqrt{5}}{8}}\; i = \mathbf{(15 + 5\sqrt{5})\sqrt{\frac{5 + \sqrt{5}}{8}}\; i} \approx 24{,}90\, i.$$

::: elmelet
**Elméleti háttér — az „ál-trigonometrikus” alak felismerése.**

Gyakori ZH-feladat a $(\sin\varphi + i\cos\varphi)^n$ vagy $(\cos\varphi - i\sin\varphi)^n$ alak: ha közvetlenül alkalmaznánk a Moivre-képletet $(\sin n\varphi + i\cos n\varphi)$-ként, az **teljesen hibás** lenne!
- $\cos\varphi - i\sin\varphi = \cos(-\varphi) + i\sin(-\varphi)$ (konjugált),
- $\sin\varphi + i\cos\varphi = \cos(\frac{\pi}{2} - \varphi) + i\sin(\frac{\pi}{2} - \varphi) = i(\cos\varphi - i\sin\varphi)$!
*(Ellenőrzés az 1. részre az utóbbival: $(\sin\alpha + i\cos\alpha)^{12} = i^{12}(\cos\alpha - i\sin\alpha)^{12} = 1 \cdot (\cos(-12\alpha) + i\sin(-12\alpha)) = \cos(-\pi) + i\sin(-\pi) = -1$!)*
:::

---

## 17. feladat

A Moivre-képlet felhasználásával számítsuk ki az $(1 - i)^{12}$ kifejezés értékét! A számolást trigonometrikus alakban végezzük el, de a végeredményt algebrai alakban adjuk meg.

**Megoldás.**

1. **Az $1 - i$ alap trigonometrikus alakra hozása:**
   - Abszolút értéke: $r = |1 - i| = \sqrt{1^2 + (-1)^2} = \sqrt{2}$.
   - Szöge: $\cos\varphi = \frac{1}{\sqrt{2}}$, $\sin\varphi = -\frac{1}{\sqrt{2}}$ (IV. síknegyed) $\implies \varphi = -\frac{\pi}{4}$ (vagy $\frac{7\pi}{4}$).
   Így:
   $$1 - i = \sqrt{2}\left(\cos\left(-\frac{\pi}{4}\right) + i\sin\left(-\frac{\pi}{4}\right)\right).$$

2. **Hatványozás a Moivre-formulával:**
   $$\begin{aligned}
   (1 - i)^{12} &= (\sqrt{2})^{12} \left(\cos\left(12 \cdot \left(-\frac{\pi}{4}\right)\right) + i\sin\left(12 \cdot \left(-\frac{\pi}{4}\right)\right)\right) \\
   &= 2^{12/2} \big(\cos(-3\pi) + i\sin(-3\pi)\big) \\
   &= 2^6 (\cos\pi - i\sin\pi).
   \end{aligned}$$

3. **Visszaírás algebrai alakra:**
   Mivel $2^6 = 64$, $\cos(-3\pi) = \cos\pi = -1$ és $\sin(-3\pi) = 0$:
   $$(1 - i)^{12} = 64 \cdot (-1 + 0i) = \mathbf{-64}.$$

*Ellenőrzés algebrai úton:* $(1 - i)^2 = -2i$, így $(1 - i)^{12} = (-2i)^6 = (-2)^6 i^6 = 64 \cdot (-1) = -64$. ✓

::: elmelet
**Elméleti háttér — mikor ad valós vagy tisztán képzetes eredményt $(a + bi)^n$?**

A Moivre-formula azonnal megmutatja: $z^n = r^n(\cos(n\varphi) + i\sin(n\varphi))$ pontosan akkor:
- **valós**, ha $\sin(n\varphi) = 0 \iff n\varphi = k\pi$ ($k \in \mathbb{Z}$); itt $12 \cdot (-\frac{\pi}{4}) = -3\pi$ páratlan többszöröse $\pi$-nek, ezért negatív valós szám lett!
- **tisztán képzetes**, ha $\cos(n\varphi) = 0 \iff n\varphi = \frac{\pi}{2} + k\pi$ (pl. $(1 - i)^6 = -8i$ vagy $(1 - i)^2 = -2i$).
:::

---

## 18. feladat

Oldjuk meg az $x^4 = 5$ és az $x^3 = -27$ egyenleteket a komplex számok között. Adjuk meg az $x^6 = -1 + i\sqrt{3}$ és az $x^n = i$ egyenletek összes megoldását is.

**Megoldás.**

A $z = r(\cos\varphi + i\sin\varphi)$ ($r > 0$) komplex szám $n$-edik gyökei ($n \ge 1$) az alábbi képlettel adódnak:
$$x_k = \sqrt[n]{r}\left(\cos\frac{\varphi + 2k\pi}{n} + i\sin\frac{\varphi + 2k\pi}{n}\right), \qquad k = 0, 1, \dots, n - 1.$$

### 1. $x^4 = 5$
A jobb oldal $5 = 5(\cos 0 + i\sin 0)$ ($r = 5$, $\varphi = 0$). A negyedik gyökök ($n = 4$):
$$x_k = \sqrt[4]{5}\left(\cos\frac{2k\pi}{4} + i\sin\frac{2k\pi}{4}\right) = \sqrt[4]{5}\left(\cos\frac{k\pi}{2} + i\sin\frac{k\pi}{2}\right), \qquad k = 0, 1, 2, 3.$$
Kiszámítva mind a négy értéket:
- $k = 0$: $\sqrt[4]{5}(\cos 0 + i\sin 0) = \sqrt[4]{5}$,
- $k = 1$: $\sqrt[4]{5}(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}) = \sqrt[4]{5}\,i$,
- $k = 2$: $\sqrt[4]{5}(\cos\pi + i\sin\pi) = -\sqrt[4]{5}$,
- $k = 3$: $\sqrt[4]{5}(\cos\frac{3\pi}{2} + i\sin\frac{3\pi}{2}) = -\sqrt[4]{5}\,i$.

**Megoldáshalmaz:** $\mathbf{\big\{\sqrt[4]{5},\; \sqrt[4]{5}\,i,\; -\sqrt[4]{5},\; -\sqrt[4]{5}\,i\big\}}$.
*(Alternatíva algebrai szorzatbontással: $x^4 - 5 = (x^2 - \sqrt{5})(x^2 + \sqrt{5}) = 0 \implies x = \pm\sqrt[4]{5}$ vagy $\pm i\sqrt[4]{5}$.)*

---

### 2. $x^3 = -27$
A jobb oldal $-27 = 27(\cos 180^\circ + i\sin 180^\circ)$ ($r = 27$, $\varphi = 180^\circ$). Mivel $\sqrt[3]{27} = 3$:
$$x_k = 3\left(\cos\frac{180^\circ + k\cdot 360^\circ}{3} + i\sin\frac{180^\circ + k\cdot 360^\circ}{3}\right) = 3\big(\cos(60^\circ + k\cdot 120^\circ) + i\sin(60^\circ + k\cdot 120^\circ)\big)$$
($k = 0, 1, 2$):
- $k = 0$ ($60^\circ$): $x_0 = 3(\cos 60^\circ + i\sin 60^\circ) = 3\left(\frac{1}{2} + i\frac{\sqrt{3}}{2}\right) = \mathbf{\frac{3}{2} + \frac{3\sqrt{3}}{2}i}$,
- $k = 1$ ($180^\circ$): $x_1 = 3(\cos 180^\circ + i\sin 180^\circ) = \mathbf{-3}$,
- $k = 2$ ($300^\circ$): $x_2 = 3(\cos 300^\circ + i\sin 300^\circ) = 3\left(\frac{1}{2} - i\frac{\sqrt{3}}{2}\right) = \mathbf{\frac{3}{2} - \frac{3\sqrt{3}}{2}i}$.

---

### 3. $x^6 = -1 + i\sqrt{3}$
Hozzuk a jobb oldalt trigonometrikus alakra:
$$r = \sqrt{(-1)^2 + (\sqrt{3})^2} = 2, \qquad \cos\varphi = -\frac{1}{2},\; \sin\varphi = \frac{\sqrt{3}}{2} \implies \varphi = 120^\circ = \frac{2\pi}{3}.$$
Így $-1 + i\sqrt{3} = 2(\cos 120^\circ + i\sin 120^\circ)$. A $6$-odik gyökök ($k = 0, 1, 2, 3, 4, 5$):
$$x_k = \mathbf{\sqrt[6]{2}\big(\cos(20^\circ + k \cdot 60^\circ) + i\sin(20^\circ + k \cdot 60^\circ)\big)} = \sqrt[6]{2}\left(\cos\frac{(3k + 1)\pi}{9} + i\sin\frac{(3k + 1)\pi}{9}\right).$$
*(Fokban a hat gyök szögei rendre: $20^\circ,\; 80^\circ,\; 140^\circ,\; 200^\circ,\; 260^\circ,\; 320^\circ$.)*

---

### 4. $x^n = i$ ($n \ge 1$)
Hozzuk $i$-t trigonometrikus alakra: $i = 1 \cdot \left(\cos\frac{\pi}{2} + i\sin\frac{\pi}{2}\right)$ ($r = 1$, $\varphi = \frac{\pi}{2}$).
Az $n$-edik gyökök ($k = 0, 1, \dots, n - 1$):
$$x_k = \sqrt[n]{1}\left(\cos\frac{\frac{\pi}{2} + 2k\pi}{n} + i\sin\frac{\frac{\pi}{2} + 2k\pi}{n}\right) = \mathbf{\cos\frac{(4k + 1)\pi}{2n} + i\sin\frac{(4k + 1)\pi}{2n}} \qquad (k = 0, 1, \dots, n - 1).$$

::: elmelet
**Elméleti háttér és bizonyítás — miért pontosan $n$ gyöke van a $x^n = z$ egyenletnek?**

1. **Közvetlen bizonyítás:** Ha $w = \rho(\cos\psi + i\sin\psi)$ megoldása a $w^n = r(\cos\varphi + i\sin\varphi)$ ($r > 0$) egyenletnek, akkor a Moivre-formula szerint:
   $$\rho^n(\cos(n\psi) + i\sin(n\psi)) = r(\cos\varphi + i\sin\varphi).$$
   Mivel $\rho, r > 0$, az abszolút értékek egyenlőségéből $\rho^n = r \implies \rho = \sqrt[n]{r}$ egyértelmű! A szögek pedig pontosan akkor adják ugyanazt a $\cos$ és $\sin$ értéket, ha $2\pi$ egész számú többszörösében térnek el:
   $$n\psi = \varphi + 2k\pi \iff \psi = \frac{\varphi + 2k\pi}{n} \qquad (k \in \mathbb{Z}).$$
   Két különböző $k_1, k_2 \in \mathbb{Z}$ pontosan akkor adja ugyanazt a pontot a körön, ha $\frac{2(k_1 - k_2)\pi}{n}$ a $2\pi$ egész többszöröse, azaz ha $n \mid (k_1 - k_2)$, vagyis $k_1 \equiv k_2 \pmod n$! Így a $k = 0, 1, \dots, n - 1$ értékek **pontosan $n$ darab** különböző gyököt adnak. $\blacksquare$
2. **Geometriai kép:** A gyökök egy origó középpontú, $\sqrt[n]{r}$ sugarú körbe írt **szabályos $n$-szög** csúcsai; egy gyök ismeretében a többit a $\frac{2\pi}{n}$ ($\frac{360^\circ}{n}$) szöggel való sorozatos elforgatással kapjuk meg!
:::

---

## 19. feladat

Határozzuk meg a $z = -8 + 8\sqrt{3}i$ komplex szám összes harmadik gyökét! A gyököket trigonometrikus alakban adjuk meg.

**Megoldás.**

1. **Hozzuk $z = -8 + 8\sqrt{3}i$-t trigonometrikus alakra:**
   - Abszolút értéke:
     $$r = |z| = \sqrt{(-8)^2 + (8\sqrt{3})^2} = \sqrt{64 + 64 \cdot 3} = \sqrt{64 \cdot 4} = 8 \cdot 2 = 16.$$
   - Argumentuma ($\varphi$):
     $$\cos\varphi = \frac{-8}{16} = -\frac{1}{2}, \qquad \sin\varphi = \frac{8\sqrt{3}}{16} = \frac{\sqrt{3}}{2}.$$
     Mivel $\cos\varphi < 0$ és $\sin\varphi > 0$, a pont a II. síknegyedben van, így $\varphi = 120^\circ = \frac{2\pi}{3}$.
   Tehát:
   $$z = 16(\cos 120^\circ + i\sin 120^\circ) = 16\left(\cos\frac{2\pi}{3} + i\sin\frac{2\pi}{3}\right).$$

2. **A harmadik gyökök meghatározása ($n = 3$):**
   - A gyökök közös abszolút értéke: $\sqrt[3]{16} = \sqrt[3]{8 \cdot 2} = 2\sqrt[3]{2}$.
   - A szögek: $\varphi_k = \frac{120^\circ + k \cdot 360^\circ}{3} = 40^\circ + k \cdot 120^\circ$ ($k = 0, 1, 2$), radiánban $\frac{2\pi}{9} + k \frac{2\pi}{3}$.

   Így a három gyök trigonometrikus alakban:
   - $w_0 = \mathbf{2\sqrt[3]{2}(\cos 40^\circ + i\sin 40^\circ)} = 2\sqrt[3]{2}\left(\cos\frac{2\pi}{9} + i\sin\frac{2\pi}{9}\right)$,
   - $w_1 = \mathbf{2\sqrt[3]{2}(\cos 160^\circ + i\sin 160^\circ)} = 2\sqrt[3]{2}\left(\cos\frac{8\pi}{9} + i\sin\frac{8\pi}{9}\right)$,
   - $w_2 = \mathbf{2\sqrt[3]{2}(\cos 280^\circ + i\sin 280^\circ)} = 2\sqrt[3]{2}\left(\cos\frac{14\pi}{9} + i\sin\frac{14\pi}{9}\right)$.

::: elmelet
**Elméleti háttér — az $x^3 = z$ egyenlet és a casus irreducibilis.**

Érdekesség: ha egy valós együtthatós harmadfokú egyenletet (Cardano-képlettel) oldunk meg és mindhárom gyöke valós, akkor a képletben pontosan egy ilyen nem valós komplex szám harmadik gyöke jelenik meg (mint a $\sqrt[3]{-8 + 8\sqrt{3}i}$), amelynek szöge ($40^\circ$, azaz $\frac{2\pi}{9}$) nem fejezhető ki racionális négyzetgyökökkel — ez a híres *casus irreducibilis*, amely először kényszerítette ki a komplex számok használatát a valós algebrai problémákban!
:::

---

## 20. feladat

Legyen $k$ egy pozitív egész szám, és $\varepsilon = \cos(\frac{2\pi i}{k}) + \sin(\frac{2\pi i}{k})$. Mutassuk meg, hogy egy tetszőleges $n$ egész szám esetén az $S = \sum_{j=0}^{k-1} \varepsilon^{jn}$ összeg értéke $k$, ha $k \mid n$, és $0$, ha $k \nmid n$.

**Megoldás.**

*(Megjegyzés: a feladat szövegében nyomdahiba szerepel: a helyes definíció a szokásos primitív $k$-adik egységgyök, azaz $\varepsilon = \cos\frac{2\pi}{k} + i\sin\frac{2\pi}{k}$, ahol az $i$ képzetes egység a $\sin$ előtt áll, nem a szögben.)*

Először számoljuk ki $\varepsilon^n$-t a Moivre-formula segítségével:
$$\varepsilon^n = \cos\frac{2\pi n}{k} + i\sin\frac{2\pi n}{k}.$$
Mikor egyenlő $\varepsilon^n$ az $1$-gyel? A szög pontosan akkor egész számú többszöröse $2\pi$-nek, ha $\frac{n}{k} \in \mathbb{Z}$, vagyis:
$$\varepsilon^n = 1 \iff k \mid n.$$
*(Továbbá minden $n \in \mathbb{Z}$-re $(\varepsilon^n)^k = \varepsilon^{nk} = \cos(2\pi n) + i\sin(2\pi n) = 1$.)*

Írjuk át az összeget a $q = \varepsilon^n$ jelöléssel:
$$S = \sum_{j=0}^{k-1} \varepsilon^{jn} = \sum_{j=0}^{k-1} (\varepsilon^n)^j = \sum_{j=0}^{k-1} q^j = 1 + q + q^2 + \dots + q^{k-1}.$$

Vizsgáljuk meg a két esetet:
1. **Ha $k \mid n$:**
   Ekkor $q = \varepsilon^n = 1$, így az összeg minden egyes tagja $1^j = 1$:
   $$S = \underbrace{1 + 1 + \dots + 1}_{k\text{ db}} = \mathbf{k}.$$

2. **Ha $k \nmid n$:**
   Ekkor $q = \varepsilon^n \neq 1$, viszont $q^k = 1$. Mivel $q \neq 1$, a mértani sorozat részletösszegének képlete ($q - 1 \neq 0$!) alkalmazható:
   $$S = \sum_{j=0}^{k-1} q^j = \frac{q^k - 1}{q - 1} = \frac{1 - 1}{q - 1} = \mathbf{0}. \qquad \blacksquare$$

*(Alternatíva a 2. esethez eltolással: mivel $qS = q + q^2 + \dots + q^k = S - 1 + q^k = S$, ezért $(q - 1)S = 0$, és mivel $q \neq 1$, csak $S = 0$ lehet!)*

::: elmelet
**Elméleti háttér — az egységgyökök ortogonalitása és a gyökszűrő (multiszekció).**

Ez az egyszerű összegképlet a kombinatorika, a számelmélet és a jelfeldolgozás egyik legfontosabb alapköve:
1. **Karakter-ortogonalitás ($\mathbb{Z}_k$-n):** Ha $k \mid (a - b)$, akkor $\sum_{j=0}^{k-1} \varepsilon^{j(a-b)} = k$, különben $0$ — ez a **diszkrét Fourier-transzformáció (DFT)** invertálási alapja!
2. **Gyökszűrő (egy polinom vagy sorozat minden $k$-adik együtthatójának kiemelése):**
   Ha $P(x) = \sum_{n=0}^N c_n x^n$ polinom, akkor:
   $$\frac{1}{k}\sum_{j=0}^{k-1} P(\varepsilon^j x) = \sum_{n=0}^N c_n x^n \left(\frac{1}{k}\sum_{j=0}^{k-1} \varepsilon^{jn}\right) = \sum_{k \mid n} c_n x^n!$$
   Például $P(x) = (1 + x)^n$-re alkalmazva $x = 1$-ben pontosan megkapjuk a $\sum_{k \mid m} \binom{n}{m}$ összeget (a 3. feladatsor 1. feladatának 16. példája pontosan ennek a $k = 2$, $\varepsilon = -1$ esete volt!).
:::

---

## 21. feladat

A komplex számok trigonometrikus alakja és a binomiális tétel felhasználásával hozzuk zárt alakra (vagyis szumma nélküli kifejezésre) az alábbi két összeget:
$$S_n = \sum_{k=0}^{n} \binom{n}{k} \cos(kx), \quad \text{illetve} \quad T_n = \sum_{k=0}^{n} \binom{n}{k} \sin(kx).$$

**Megoldás.**

1. **A két valós összeg egyesítése egyetlen komplex összegbe:**
   Képezzük a $S_n + i T_n$ komplex összeget! Mivel a binomiális együtthatók valósak:
   $$S_n + i T_n = \sum_{k=0}^n \binom{n}{k} \cos(kx) + i \sum_{k=0}^n \binom{n}{k} \sin(kx) = \sum_{k=0}^n \binom{n}{k} \big(\cos(kx) + i\sin(kx)\big).$$
   Legyen $w = \cos x + i\sin x$. A Moivre-formula szerint minden $k \ge 0$-ra $w^k = \cos(kx) + i\sin(kx)$. Helyettesítsük be és alkalmazzuk a binomiális tételt:
   $$S_n + i T_n = \sum_{k=0}^n \binom{n}{k} w^k \cdot 1^{n-k} = (1 + w)^n.$$

2. **Az $1 + w$ alap átírása félszög-képletekkel:**
   Használjuk az $1 + \cos x = 2\cos^2\frac{x}{2}$ és $\sin x = 2\sin\frac{x}{2}\cos\frac{x}{2}$ azonosságokat:
   $$1 + w = (1 + \cos x) + i\sin x = 2\cos^2\frac{x}{2} + 2i\sin\frac{x}{2}\cos\frac{x}{2} = 2\cos\frac{x}{2}\left(\cos\frac{x}{2} + i\sin\frac{x}{2}\right).$$

3. **Hatványozás a Moivre-formulával:**
   Emeljük $n$-edik hatványra! Figyeljük meg, hogy a kiemelt $2\cos\frac{x}{2}$ valós szám (akkor is igaz rá a $(r z)^n = r^n z^n$ azonosság, ha $\cos\frac{x}{2} < 0$, és $n = 0$-ra vagy $\cos\frac{x}{2} = 0$-ra is, ha $n \ge 1$!):
   $$S_n + i T_n = (1 + w)^n = \left(2\cos\frac{x}{2}\right)^n \left(\cos\frac{x}{2} + i\sin\frac{x}{2}\right)^n = 2^n \cos^n\frac{x}{2} \left(\cos\frac{nx}{2} + i\sin\frac{nx}{2}\right).$$

4. **A valós és képzetes részek szétválasztása:**
   Mivel $S_n, T_n, 2^n \cos^n\frac{x}{2}, \cos\frac{nx}{2}, \sin\frac{nx}{2}$ mind valós számok, a valós és képzetes részek összevetésével azonnal megkapjuk mindkét zárt alakot:
   $$\mathbf{S_n = 2^n \cos^n\frac{x}{2}\, \cos\frac{nx}{2}}, \qquad \mathbf{T_n = 2^n \cos^n\frac{x}{2}\, \sin\frac{nx}{2}}.$$

*Ellenőrzés speciális esetekre:*
- $x = 0$-ra: $S_n = \sum \binom{n}{k} = 2^n \cdot 1^n \cdot 1 = 2^n$, $T_n = 0$. ✓
- $x = \pi$-re: $S_n = \sum (-1)^k \binom{n}{k} = 0$ ($n \ge 1$), képletünk: $2^n \cos^n\frac{\pi}{2} \cdots = 0$. ✓
- $n = 1$-re: $S_1 = 1 + \cos x = 2\cos^2\frac{x}{2}$, $T_1 = \sin x = 2\cos\frac{x}{2}\sin\frac{x}{2}$. ✓

::: elmelet
**Elméleti háttér — az „emeljük fel a valós összeget $\mathbb{C}$-be” technika.**

A $\sum c_k \cos(kx)$ és $\sum c_k \sin(kx)$ típusú trigonometrikus összegek valós számolással (addíciós tételekkel) gyakran rendkívül bonyolultak. Ha azonban $\cos(kx) + i\sin(kx) = e^{ikx} = w^k$-ként a komplex síkba emeljük őket, **mértani sorozatokká, binomiális összegekké vagy hatványsorokká** válnak!
- Például ugyanezzel a módszerrel egy lépésben kijön a $\sum_{k=0}^n \cos(kx)$ és $\sum_{k=0}^n \sin(kx)$ (Dirichlet-mag) zárt alakja is: $\sum_{k=0}^n w^k = \frac{w^{n+1} - 1}{w - 1}$!
:::

---

## 22. feladat

Rajzoljuk le a komplex síkon a következő halmazokat: $\{z : \operatorname{Im}(z - 2 + i) \ge 1\}$, $\{z : \operatorname{Re}(z - 2i) \le \operatorname{Im}(z + 1)\}$, $\{z : |z + 2 - 3i| < 2\}$, $\{z : |z - 1 - i| = |z + 3 + i|\}$, $\{z : z - \overline{z} = 4i\}$, $\{z : z\overline{z} - 2\operatorname{Re}(z) = 0\}$, $\{z : 1/z = 2\overline{z}\}$, $\{z \in \mathbb{C} : \operatorname{Im}((z - i)/(z + i)) = 0\}$.

**Megoldás.**

Írjuk minden $z \in \mathbb{C}$ pontot a derékszögű $(x, y)$ koordinátákkal: $z = x + yi$ ($x, y \in \mathbb{R}$, tehát $x = \operatorname{Re} z$ a vízszintes tengely, $y = \operatorname{Im} z$ a függőleges tengely).

1. **$\{z : \operatorname{Im}(z - 2 + i) \ge 1\}$:**
   $z - 2 + i = (x - 2) + (y + 1)i$, így $\operatorname{Im}(z - 2 + i) = y + 1$.
   A feltétel: $y + 1 \ge 1 \iff \mathbf{y \ge 0}$.
   - **Geometriai alakzat (rajz leírása):** A **zárt felső félsík** — vagyis a valós ($x$) tengely (folytonos vonallal, mert megengedett az egyenlőség) és a felette lévő teljes tartomány.

2. **$\{z : \operatorname{Re}(z - 2i) \le \operatorname{Im}(z + 1)\}$:**
   $z - 2i = x + (y - 2)i \implies \operatorname{Re}(z - 2i) = x$, és $z + 1 = (x + 1) + yi \implies \operatorname{Im}(z + 1) = y$.
   A feltétel: $x \le y \iff \mathbf{y \ge x}$.
   - **Geometriai alakzat:** Az **$y = x$ egyenes** (a $45^\circ$-os első-harmadik negyedes szögfelező, folytonos határvonallal) és a **felette (tőle balra felfelé) elhelyezkedő zárt félsík**.

3. **$\{z : |z + 2 - 3i| < 2\}$:**
   Írjuk át távolság alakba: $|z - (-2 + 3i)| < 2$. Mivel $|z - z_0|$ a $z$ és $z_0$ pontok euklideszi távolsága a komplex síkon, a feltétel pontosan azokból a pontokból áll, amelyek távolsága a $(-2, 3)$ ponttól szigorúan kisebb $2$-nél:
   $$(x + 2)^2 + (y - 3)^2 < 4.$$
   - **Geometriai alakzat:** **Nyílt körlap**, középpontja a $-2 + 3i$, azaz **$(-2, 3)$** pont, sugara **$R = 2$** (a határkörvonalat **szaggatott vonallal** rajzoljuk, mert a $< 2$ miatt a körvonal pontjai nem tartoznak bele).

4. **$\{z : |z - 1 - i| = |z + 3 + i|\}$:**
   Írjuk át két ponttól mért távolság egyenlőségének alakjára:
   $$|z - (1 + i)| = |z - (-3 - i)|.$$
   Azon pontok mértani helye a síkon, amelyek egyenlő távolságra vannak az $A(1, 1)$ és a $B(-3, -1)$ pontoktól, pontosan az **$AB$ szakasz felezőmerőlegese**!
   Számoljuk ki az egyenletét koordinátákkal is:
   $$(x - 1)^2 + (y - 1)^2 = (x + 3)^2 + (y + 1)^2$$
   $$x^2 - 2x + 1 + y^2 - 2y + 1 = x^2 + 6x + 9 + y^2 + 2y + 1 \iff 8x + 4y + 8 = 0 \iff \mathbf{y = -2x - 2}.$$
   - **Geometriai alakzat:** Az **$y = -2x - 2$ egyenes**, amely átmegy az $AB$ szakasz $F(-1, 0)$ felezőpontján és a $(0, -2)$ ponton, meredeksége $-2$ (merőleges az $AB$ szakaszra, amelynek meredeksége $\frac{1 - (-1)}{1 - (-3)} = \frac{1}{2}$).

5. **$\{z : z - \overline{z} = 4i\}$:**
   Mivel $z - \overline{z} = (x + yi) - (x - yi) = 2yi$, az egyenlet:
   $$2yi = 4i \iff \mathbf{y = 2}$$
   ($x \in \mathbb{R}$ tetszőleges).
   - **Geometriai alakzat:** A valós tengellyel párhuzamos **vízszintes egyenes** az $y = 2$ magasságban (átmegy a $(0, 2)$, azaz $2i$ ponton).

6. **$\{z : z\overline{z} - 2\operatorname{Re}(z) = 0\}$:**
   Helyettesítsük be $z\overline{z} = x^2 + y^2$ és $\operatorname{Re}(z) = x$-et:
   $$x^2 + y^2 - 2x = 0.$$
   Alakítsuk teljes négyzetté $x$-re:
   $$(x^2 - 2x + 1) + y^2 = 1 \iff \mathbf{(x - 1)^2 + y^2 = 1}.$$
   - **Geometriai alakzat:** **Körvonal** (csak a határ!), középpontja a **$1 + 0i = (1, 0)$** pont, sugara **$R = 1$** (átmegy az origón, $(2, 0)$-n, $(1, 1)$-en és $(1, -1)$-en).

7. **$\{z : 1/z = 2\overline{z}\}$:**
   Először figyeljünk az értelmezési tartományra: a nevező miatt $z \neq 0$! Szorozzuk meg az egyenletet $z$-vel:
   $$1 = 2 z \overline{z} = 2 |z|^2 \iff |z|^2 = \frac{1}{2} \iff \mathbf{|z| = \frac{1}{\sqrt{2}} = \frac{\sqrt{2}}{2}}.$$
   *(Mivel $|z| > 0$, a $z \neq 0$ feltétel automatikusan teljesül.)*
   - **Geometriai alakzat:** **Origó középpontú körvonal**, sugara **$R = \frac{1}{\sqrt{2}} \approx 0{,}707$** (egyenlete $x^2 + y^2 = \frac{1}{2}$).

8. **$\{z \in \mathbb{C} : \operatorname{Im}((z - i)/(z + i)) = 0\}$:**
   Itt a nevező miatt kikötjük, hogy $z \neq -i$ (azaz $(x, y) \neq (0, -1)$).
   Bővítsük a törtet a nevező konjugáltjával, $\overline{z + i} = \overline{z} - i$-vel:
   $$\frac{z - i}{z + i} = \frac{(z - i)(\overline{z} - i)}{|z + i|^2} = \frac{z\overline{z} - i(z + \overline{z}) + i^2}{|z + i|^2} = \frac{(x^2 + y^2 - 1) - 2x\,i}{x^2 + (y + 1)^2}.$$
   Ennek a komplex számnak a képzetes része:
   $$\operatorname{Im}\left(\frac{z - i}{z + i}\right) = \frac{-2x}{x^2 + (y + 1)^2}.$$
   Egy tört akkor nulla, ha a számlálója $0$ (és a nevező nem $0$): $-2x = 0 \iff \mathbf{x = 0}$ (és $z \neq -i$).
   - **Geometriai alakzat:** A teljes **képzetes (függőleges) tengely, kivéve a $-i = (0, -1)$ pontot** (a $-i$ helyén kis üres karikát rajzolunk!).
   *(Geometriai ellenőrzés: $\operatorname{Im} w = 0$ azt jelenti, hogy $w = \frac{z - i}{z + i} \in \mathbb{R}$, vagyis a $z$-től $i$-be és $-i$-be mutató vektorok iránya megegyezik vagy ellentétes — ez pontosan akkor történik meg, ha $z$ rajta van az $i$ és $-i$ pontokon átmenő egyenesen, azaz a képzetes tengelyen, és $z \neq -i$!)*

::: elmelet
**Elméleti háttér — a komplex síkbeli mértani helyek szótára.**

| Komplex feltétel | Geometriai jelentés |
|:---|:---|
| $|z - z_0| = R$ ($< R$, $\le R$) | $z_0$ középpontú, $R$ sugarú kör (nyílt / zárt körlap) |
| $|z - z_1| = |z - z_2|$ | A $z_1$ és $z_2$ pontokat összekötő szakasz felezőmerőlegese |
| $z\overline{z} + \overline{a}z + a\overline{z} + c = 0$ ($c \in \mathbb{R}$) | Kör (ha $|a|^2 > c$): $|z + a|^2 = |a|^2 - c$ |
| $\operatorname{Im}\left(\frac{z - a}{z - b}\right) = 0$ ($a \neq b$) | Az $a$-n és $b$-n átmenő egyenes, $b$ kivételével |
| $\operatorname{Re}\left(\frac{z - a}{z - b}\right) = 0$ ($a \neq b$) | Az $ab$ átmérőjű Thalesz-kör, $b$ kivételével |
:::

---

## 23. feladat

A sík mely geometriai transzformációinak felelnek meg a komplex számok halmazának alábbi leképezései: $z \mapsto -2z + 1 - i$, $z \mapsto (1 - i\sqrt{3})z$, $z \mapsto 1/\overline{z}$.

**Megoldás.**

### 1. $f_1(z) = -2z + 1 - i$

Keressük meg a leképezés **fixpontját** ($z_0 = f_1(z_0)$):
$$z_0 = -2z_0 + 1 - i \iff 3z_0 = 1 - i \iff z_0 = \frac{1 - i}{3} = \frac{1}{3} - \frac{1}{3}i.$$
Vonjuk ki a $z_0 = -2z_0 + 1 - i$ egyenletet az $f_1(z) = -2z + 1 - i$ formulából:
$$f_1(z) - z_0 = -2(z - z_0).$$
Mivel a szorzó $-2 = 2(\cos 180^\circ + i\sin 180^\circ)$:
- **Egyetlen transzformációként:** **Középpontos hasonlóság** a **$z_0 = \frac{1 - i}{3}$** (azaz $\left(\frac{1}{3}, -\frac{1}{3}\right)$) középpontra, **$\lambda = -2$ aránnyal** (ami $z_0$ körüli $180^\circ$-os forgatás — középpontos tükrözés — és $2$-szeres nagyítás).
- **Kompozícióként (ha az origóból indulunk):** Origó körüli $180^\circ$-os forgatás ($z \mapsto -z$), majd $2$-szeres nagyítás az origóból ($z \mapsto 2z$), végül eltolás az $1 - i = (1, -1)$ vektorral.

---

### 2. $f_2(z) = (1 - i\sqrt{3})z$

Írjuk fel az $a = 1 - i\sqrt{3}$ szorzót trigonometrikus alakban!
- Abszolút értéke: $|a| = \sqrt{1^2 + (-\sqrt{3})^2} = \sqrt{1 + 3} = 2$.
- Argumentuma: $\cos\varphi = \frac{1}{2}$, $\sin\varphi = -\frac{\sqrt{3}}{2}$ (IV. síknegyed) $\implies \varphi = -60^\circ$ (vagy $300^\circ$).

Mivel a komplex szorzásnál a sugarak szorzódnak és a szögek összeadódnak:
- minden $z$ pont távolsága az origótól **$2$-szeresére** nő,
- minden $z$ helyvektora az origó körül **$-60^\circ$-kal** (azaz az óramutató járásával megegyezően $60^\circ$-kal, vagy pozitív irányban $300^\circ$-kal) elfordul.

Tehát a leképezés: **origó középpontú forgatva nyújtás**, **$-60^\circ$-os forgatási szöggel** és **$2$-szeres nagyítási aránnyal**.

---

### 3. $f_3(z) = \dfrac{1}{\overline{z}}$ ($z \neq 0$)

Bővítsük a törtet $z$-vel:
$$f_3(z) = \frac{1}{\overline{z}} = \frac{z}{z \overline{z}} = \frac{z}{|z|^2} = \frac{1}{|z|} \cdot \frac{z}{|z|}.$$
Elemezzük a képvektor irányát és hosszát ($z = r(\cos\varphi + i\sin\varphi)$ esetén):
- **Iránya:** A $\frac{1}{|z|^2}$ szorzó pozitív valós szám, így $f_3(z)$ pontosan **ugyanazon az origóból induló félegyenesen** fekszik, mint $z$ ($\arg f_3(z) = -\arg\overline{z} = \arg z$)!
- **Távolsága az origótól:** $|f_3(z)| = \frac{1}{|z|}$, tehát az origótól mért távolságok szorzata $1$: $|z| \cdot |f_3(z)| = 1$.

Tehát a leképezés a **geometriai inverzió az egységkörre** (az origó középpontú, $1$ sugarú körre vonatkozó körinverzió)!
*(Megjegyzés: ha egy ábra szimmetriáját vizsgáljuk, $z \mapsto 1/z$ az egységkörre való inverzió **és** a valós tengelyre való tükrözés kompozíciója lenne; itt a konjugált még egy valós tengelyre tükrözést hozzátesz, így a kettő kiejti egymást, és a tiszta körinverziót kapjuk!)*

::: elmelet
**Elméleti háttér — az affin hasonlóságok és a Möbius-transzformációk alapjai.**

1. **Irányítástartó hasonlóságok:** A sík *minden* irányítástartó hasonlósági transzformációja pontosan $z \mapsto az + b$ ($a, b \in \mathbb{C}$, $a \neq 0$) alakú!
   - Ha $a = 1$: eltolás a $b$ vektorral.
   - Ha $a \neq 1$: mindig van egyetlen fixpontja ($z_0 = \frac{b}{1 - a}$), amely körül $|a|$ arányú nyújtás és $\arg a$ szögű forgatás történik.
2. **Irányításváltó hasonlóságok:** Minden irányításváltó hasonlóság $z \mapsto a\overline{z} + b$ ($a \neq 0$) alakú (tükrözés + forgatva nyújtás / csúszva tükrözés).
3. **Möbius-transzformációk és inverzió:** A $z \mapsto \frac{az + b}{cz + d}$ ($ad - bc \neq 0$) törtracionális leképezések (és a $\overline{z}$-s körinverziók) kör- és egyenestartók (az egyeneseket végtelen sugarú köröknek tekintve), valamint szögtartók!
:::

---

## 24. feladat

Igazoljuk, hogy egy paralelogramma oldalai hosszának négyzetösszege ugyanaz, mint az átlói hosszának négyzetösszege, és fogalmazzuk meg a megfelelő komplex azonosságot.

**Megoldás.**

### 1. Geometriai felállítás a komplex síkon

Toljuk el a paralelogrammát úgy, hogy egyik csúcsa az origóba ($0$) essen (az eltolás nem változtatja az oldalak és átlók hosszát). Jelölje a $0$-ból induló két szomszédos oldalát alkotó vektorokhoz tartozó komplex számokat $u \in \mathbb{C}$ és $v \in \mathbb{C}$.
Ekkor a paralelogramma négy csúcsa a komplex síkon:
$$0, \qquad u, \qquad v, \qquad u + v.$$
- A négy oldal hossza: $|u|$, $|v|$, $|u|$, $|v|$, így az **oldalak hosszának négyzetösszege**:
  $$|u|^2 + |v|^2 + |u|^2 + |v|^2 = 2|u|^2 + 2|v|^2.$$
- A két átló a $0$-t az $(u + v)$-vel, illetve a $v$-t az $u$-val összekötő szakasz; ezek hossza $|u + v|$, illetve $|u - v|$. Így az **átlók hosszának négyzetösszege**:
  $$|u + v|^2 + |u - v|^2.$$

### 2. A komplex azonosság megfogalmazása és bizonyítása

**A megfelelő komplex azonosság (paralelogramma-szabály):** *Tetszőleges $u, v \in \mathbb{C}$ komplex számokra:*
$$|u + v|^2 + |u - v|^2 = 2\big(|u|^2 + |v|^2\big).$$

**Bizonyítás:**
Használjuk a $|w|^2 = w \overline{w}$ alapazonosságot és a konjugálás additivitását ($\overline{u \pm v} = \overline{u} \pm \overline{v}$):
$$\begin{aligned}
|u + v|^2 &= (u + v)\overline{(u + v)} = (u + v)(\overline{u} + \overline{v}) = u\overline{u} + u\overline{v} + v\overline{u} + v\overline{v} = |u|^2 + |v|^2 + (u\overline{v} + \overline{u}v), \\
|u - v|^2 &= (u - v)\overline{(u - v)} = (u - v)(\overline{u} - \overline{v}) = u\overline{u} - u\overline{v} - v\overline{u} + v\overline{v} = |u|^2 + |v|^2 - (u\overline{v} + \overline{u}v).
\end{aligned}$$
Adjuk össze a két egyenletet! A vegyes $(u\overline{v} + \overline{u}v)$ (azaz $2\operatorname{Re}(u\overline{v})$) tagok ellentétes előjelűek, így **kiejtik egymást**:
$$|u + v|^2 + |u - v|^2 = \big(|u|^2 + |v|^2\big) + \big(|u|^2 + |v|^2\big) = 2|u|^2 + 2|v|^2. \qquad \blacksquare$$

*(Geometriai értelmezés a koszinusztétellel: az egyik átló négyzetére $|u+v|^2 = |u|^2 + |v|^2 + 2|u||v|\cos\gamma$, a másikra $|u-v|^2 = |u|^2 + |v|^2 - 2|u||v|\cos\gamma$ teljesül — pontosan ezt láttuk komplex alakban, ahol $\operatorname{Re}(u\overline{v}) = |u||v|\cos\gamma$!)*

::: elmelet
**Elméleti háttér — a paralelogramma-azonosság mint a skaláris szorzat kritériuma (Jordan–Neumann-tétel).**

1. A paralelogramma-szabály nemcsak a komplex számokra, hanem **minden belső szorzatos (skaláris szorzatos) vektortérre** (Hilbert-térre) igaz, hiszen $\|u \pm v\|^2 = \|u\|^2 + \|v\|^2 \pm 2\langle u, v \rangle$.
2. **Neumann János és Pascual Jordan híres tétele (1935):** Ha egy normált vektortérben a norma teljesíti a $\|u + v\|^2 + \|u - v\|^2 = 2(\|u\|^2 + \|v\|^2)$ paralelogramma-azonosságot, akkor a norma **biztosan származtatható egy skaláris szorzatból** (a polarizációs azonosság segítségével: $\langle u, v \rangle = \frac{1}{4}(\|u+v\|^2 - \|u-v\|^2)$)!
3. A komplex síkon ennek egy másik szép alkalmazása a háromszög súlyvonalának hossza ($m_c = \frac{1}{2}|u + v|$): $m_c^2 = \frac{2a^2 + 2b^2 - c^2}{4}$ azonnal következik a fenti képletből!
:::
