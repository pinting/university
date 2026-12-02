# Algebra és számelmélet – 6. feladatsor – megoldások

Alapfogalmak és tételek a feladatsorhoz:
- **Kongruencia és műveletek:** $a \equiv b \pmod m \iff m \mid (a - b)$. A kongruencia ekvivalenciareláció, és kompatibilis az összeadással, kivonással, szorzással és hatványozással.
- **Teljes és redukált maradékrendszer:** Egy $m$-elemű $\{r_1, \dots, r_m\}$ halmaz **teljes maradékrendszer** modulo $m$, ha elemei páronként inkongruensek modulo $m$. Egy $\varphi(m)$-elemű halmaz **redukált maradékrendszer** modulo $m$, ha minden eleme relatív prím $m$-hez, és elemei páronként inkongruensek modulo $m$.
- **Kis Fermat-tétel és Euler–Fermat-tétel:** Ha $\operatorname{lnko}(a, m) = 1$, akkor $a^{\varphi(m)} \equiv 1 \pmod m$. Prím $m = p$ és $p \nmid a$ esetén $a^{p-1} \equiv 1 \pmod p$, illetve minden $a \in \mathbb{Z}$-re $a^p \equiv a \pmod p$.
- **Lineáris kongruenciák és diofantoszi egyenletek:** Az $ax \equiv b \pmod m$ kongruencia (illetve az $ax + my = b$ egyenlet) pontosan akkor oldható meg, ha $d = (a, m) \mid b$; ekkor modulo $m$ pontosan $d$ darab inkongruens megoldás létezik (egy modulo $\frac{m}{d}$ osztály).
- **Kínai maradéktétel (CRT):** Ha az $m_1, \dots, m_k$ modulusok páronként relatív prímek, akkor az $x \equiv c_i \pmod{m_i}$ ($i = 1, \dots, k$) szimultán kongruenciarendszernek létezik megoldása, és az egyértelmű modulo $M = m_1 m_2 \cdots m_k$.
- **Primitív pitagoraszi számhármasok:** Az $a^2 + b^2 = c^2$ egyenlet $(a, b, c) = 1$ pozitív egész megoldásai (amelyekben $b$ páros) pontosan $a = u^2 - v^2$, $b = 2uv$, $c = u^2 + v^2$ alakúak, ahol $u > v > 0$, $(u, v) = 1$ és $u \not\equiv v \pmod 2$.

---

## 1. feladat

Igazoljuk a kongruencia alábbi elemi tulajdonságait:

(1) $a \equiv b \pmod m$, akkor $b \equiv a \pmod m$

(2) $a \equiv b \pmod m$ és $b \equiv c \pmod m$, akkor $a \equiv c \pmod m$

(3) $a \equiv a' \pmod m$ és $b \equiv b' \pmod m$, akkor $a + a' \equiv b + b' \pmod m$, $ab \equiv a'b' \pmod m$

(4) $x, y \in \mathbb{Z}$, $a \equiv a' \pmod m$ és $b \equiv b' \pmod m$, akkor $xa + yb \equiv xa' + yb' \pmod m$.

**Megoldás.**

Induljunk ki a kongruencia definíciójából: $u \equiv v \pmod m \iff m \mid (u - v)$, vagyis létezik olyan $k \in \mathbb{Z}$ egész szám, hogy $u - v = km$.

**(1) Szimmetria:**
Ha $a \equiv b \pmod m$, akkor $m \mid a - b$, azaz $a - b = km$ valamely $k \in \mathbb{Z}$-re. Szorozzuk meg mindkét oldalt $(-1)$-gyel:
$$b - a = -(a - b) = (-k)m.$$
Mivel $-k \in \mathbb{Z}$, azért $m \mid b - a$, vagyis **$b \equiv a \pmod m$**.

**(2) Tranzitivitás:**
Ha $a \equiv b \pmod m$ és $b \equiv c \pmod m$, akkor léteznek $k_1, k_2 \in \mathbb{Z}$ úgy, hogy $a - b = k_1 m$ és $b - c = k_2 m$. Adjuk össze a két egyenlőséget (a $b$ kiesik!):
$$a - c = (a - b) + (b - c) = k_1 m + k_2 m = (k_1 + k_2)m.$$
Mivel $k_1 + k_2 \in \mathbb{Z}$, ezért $m \mid a - c$, vagyis **$a \equiv c \pmod m$**.

**(3) Összeadás és szorzás kongruenciával:**
*(Megjegyzés: a feladatlapban szereplő $a + a' \equiv b + b' \pmod m$ sajtóhiba; a helyes állítás **$a + b \equiv a' + b' \pmod m$**! Az elírt alak ellenpéldája: $a = a' = 0$, $b = b' = 1$, $m = 3$ esetén $0 \equiv 0$, $1 \equiv 1$, mégis $0 + 0 = 0 \not\equiv 2 = 1 + 1 \pmod 3$.)*

A feltételek szerint $a - a' = k_1 m$ és $b - b' = k_2 m$ ($k_1, k_2 \in \mathbb{Z}$).
- **Összeg ($a + b \equiv a' + b' \pmod m$):**
  $$(a + b) - (a' + b') = (a - a') + (b - b') = k_1 m + k_2 m = (k_1 + k_2)m.$$
  Mivel $k_1 + k_2 \in \mathbb{Z}$, $m \mid (a + b) - (a' + b')$, vagyis $a + b \equiv a' + b' \pmod m$.
- **Szorzat ($ab \equiv a'b' \pmod m$):**
  Alkalmazzuk a „hozzáadunk és kivonunk egy vegyes tagot” ($a b'$) trükköt:
  $$ab - a'b' = ab - ab' + ab' - a'b' = a(b - b') + b'(a - a') = a(k_2 m) + b'(k_1 m) = (a k_2 + b' k_1)m.$$
  Mivel $a k_2 + b' k_1 \in \mathbb{Z}$, $m \mid ab - a'b'$, tehát **$ab \equiv a'b' \pmod m$**.

**(4) Lineáris kombináció kongruenciával:**
Számítsuk ki $(xa + yb) - (xa' + yb')$ különbségét, és csoportosítsuk $x$ és $y$ szerint:
$$(xa + yb) - (xa' + yb') = x(a - a') + y(b - b') = x(k_1 m) + y(k_2 m) = (x k_1 + y k_2)m.$$
Mivel $x, y, k_1, k_2 \in \mathbb{Z}$, ezért $x k_1 + y k_2 \in \mathbb{Z}$, tehát $m \mid (xa + yb) - (xa' + yb')$, azaz **$xa + yb \equiv xa' + yb' \pmod m$**. $\blacksquare$

::: elmelet
**Elméleti háttér — a maradékosztályok $\mathbb{Z}_m$ gyűrűjének jóldefiniáltsága.**

1. Mivel a modulo $m$ kongruencia reflexív ($a \equiv a$), szimmetrikus (1) és tranzitív (2), ez egy **ekvivalenciareláció** $\mathbb{Z}$-n, amely az egész számokat $m$ darab páronként diszjunkt **maradékosztályra** ($\overline{0}, \overline{1}, \dots, \overline{m-1}$) bontja.
2. A (3) tulajdonság pontosan azt bizonyítja, hogy az osztályokon értelmezett $\overline{a} + \overline{b} := \overline{a + b}$ összeadás és $\overline{a} \cdot \overline{b} := \overline{ab}$ szorzás **jóldefiniált** (nem függ attól, hogy melyik $a, b$ reprezentánst választjuk a maradékosztályból!). Így születik meg a $\mathbb{Z}_m$ maradékosztály-gyűrű.
:::

---

## 2. feladat

Adjunk meg egy-egy teljes maradékrendszert mod 7, amely (1) csupa páratlan számból, (2) csupa negatív számból áll, illetve (3) csupa prímszámból áll.

**Megoldás.**

Egy $7$ elemű $\{r_0, r_1, \dots, r_6\}$ számhalmaz pontosan akkor **teljes maradékrendszer modulo $7$**, ha elemei $7$-tel osztva a $0, 1, 2, 3, 4, 5, 6$ maradékok mindegyikét pontosan egyszer veszik fel (azaz páronként inkongruensek mod $7$). Mivel minden osztályból szabadon választhatunk bármilyen $r + 7k$ alakú reprezentánst, könnyen teljesíthetjük a kikötéseket:

1. **Csupa páratlan számokból álló teljes maradékrendszer mod $7$:**
   Vegyük az első $7$ pozitív páratlan számot:
   $$\{1,\; 3,\; 5,\; 7,\; 9,\; 11,\; 13\}.$$
   *Ellenőrzés (maradékok mod $7$):*
   $1 \equiv 1$, $\;3 \equiv 3$, $\;5 \equiv 5$, $\;7 \equiv 0$, $\;9 \equiv 2$, $\;11 \equiv 4$, $\;13 \equiv 6 \pmod 7$.
   Mind a hét maradék ($0, 1, 2, 3, 4, 5, 6$) pontosan egyszer fordul elő, és minden elem páratlan! ✓

2. **Csupa negatív számokból álló teljes maradékrendszer mod $7$:**
   Vegyük az első $7$ negatív egész számot:
   $$\{-1,\; -2,\; -3,\; -4,\; -5,\; -6,\; -7\}.$$
   *Ellenőrzés (maradékok mod $7$):*
   $-1 \equiv 6$, $\;-2 \equiv 5$, $\;-3 \equiv 4$, $\;-4 \equiv 3$, $\;-5 \equiv 2$, $\;-6 \equiv 1$, $\;-7 \equiv 0 \pmod 7$.
   Mind a hét maradék egyszer szerepel, és mind negatív! ✓

3. **Csupa prímszámból álló teljes maradékrendszer mod $7$:**
   Keressünk minden $r \in \{0, 1, 2, 3, 4, 5, 6\}$ maradékosztályba egy-egy prímszámot ($7k + r$ alakban):
   - $r = 0$: **$7$** (az egyetlen $7$-tel osztható prím!)
   - $r = 1$: $7 + 1 = 8$ nem, $14 + 1 = 15$ nem, $21 + 1 = 22$ nem, $28 + 1 =$ **$29$** (prím!)
   - $r = 2$: **$2$** (prím!)
   - $r = 3$: **$3$** (prím!)
   - $r = 4$: $4$ nem, $7 + 4 =$ **$11$** (prím!)
   - $r = 5$: **$5$** (prím!)
   - $r = 6$: $6$ nem, $7 + 6 =$ **$13$** (prím!)
   Tehát egy megfelelő halmaz:
   $$\{7,\; 29,\; 2,\; 3,\; 11,\; 5,\; 13\}.$$
   Mind a hét szám prímszám, maradékaik mod $7$ rendre $0, 1, 2, 3, 4, 5, 6$. ✓

::: elmelet
**Elméleti háttér — mikor létezik adott tulajdonságú teljes maradékrendszer?**

1. **Számtani sorozatok mint teljes maradékrendszerek:** Ha $a, a + d, a + 2d, \dots, a + (m-1)d$ egy $m$ tagú számtani sorozat, az pontosan akkor alkot teljes maradékrendszert modulo $m$, ha **$\operatorname{lnko}(d, m) = 1$**! Ezért adott az (1) feladatban a $d = 2$ különbségű $1, 3, \dots, 13$ sorozat automatikusan teljes maradékrendszert mod $7$ (hiszen $(2, 7) = 1$)! (Páros $m$-re viszont nem létezhet csupa páratlan teljes maradékrendszer, mert akkor egyik elem sem osztható $2$-vel, így $0 \pmod m$ hiányozna!)
2. **Prímszámok (Dirichlet tétele):** Mivel a $\equiv 0 \pmod m$ osztályba csak akkor eshet prím, ha maga $m$ prím (egyébként $mk$ nem prím $k \ge 1$-re), csupa pozitív prímszámból álló teljes maradékrendszer modulo $m$ **pontosan akkor létezik, ha $m$ prímszám** (Dirichlet tétele pedig garantálja, hogy az összes többi osztályban végtelen sok prím található).
:::

---

## 3. feladat

Redukált maradékrendszert alkot-e a $\{7, 19, 31, 43, 55, 67, 79, 91\}$ halmaz mod 30?

**Megoldás.**

**Nem alkot redukált maradékrendszert modulo $30$.**

*Indoklás (a redukált maradékrendszer mindkét feltétele megvizsgálva):*
Egy $H$ halmaz pontosan akkor alkot redukált maradékrendszert modulo $m = 30$, ha:
1. elemszáma pontosan $\varphi(30) = \varphi(2 \cdot 3 \cdot 5) = 1 \cdot 2 \cdot 4 = 8$ (ez teljesül, $|H| = 8$);
2. **minden eleme relatív prím $30$-hoz**;
3. **elemei páronként inkongruensek modulo $30$**.

A megadott halmaz a 2. és a 3. feltételt is megsérti (már egyetlen hiba is elég a cáfolathoz!):
- **A relatív prímség sérül ($55$):**
  $55 = 5 \cdot 11$, és $30 = 2 \cdot 3 \cdot 5$, így $\operatorname{lnko}(55, 30) = 5 \neq 1$! (Tehát $55$ nem eleme a redukált maradékosztályoknak.)
- **Az inkongruencia is sérül (a maradékok ismétlődnek mod $30$):**
  Számítsuk ki a halmaz elemeinek maradékát modulo $30$:
  $$7 \equiv 7, \quad 19 \equiv 19, \quad 31 \equiv 1, \quad 43 \equiv 13, \quad 55 \equiv 25, \quad 67 \equiv \mathbf{7}, \quad 79 \equiv \mathbf{19}, \quad 91 \equiv \mathbf{1} \pmod{30}.$$
  Látható, hogy $7 \equiv 67 \pmod{30}$, $19 \equiv 79 \pmod{30}$ és $31 \equiv 91 \pmod{30}$, tehát $8$ különböző maradék helyett csak $5$ különböző maradék jelenik meg!
  *(Ennek oka, hogy a halmaz egy $d = 12$ különbségű számtani sorozat, és $\operatorname{lnko}(12, 30) = 6$, így a maradékok $\frac{30}{6} = 5$-ös periódussal ismétlődnek!)*

::: elmelet
**Elméleti háttér — az Euler-féle $\varphi$-függvény és a redukált maradékrendszer próbája.**

Ha egy $m = p_1^{\alpha_1} \cdots p_k^{\alpha_k}$ modulusra redukált maradékrendszert vizsgálunk:
- Elemeinek száma $\varphi(m) = m \prod_{i=1}^k \left(1 - \frac{1}{p_i}\right)$ (itt $\varphi(30) = 30 \cdot \frac{1}{2} \cdot \frac{2}{3} \cdot \frac{4}{5} = 8$).
- Egy elem pontosan akkor relatív prím $m$-hez, ha egyik $p_i$ prímosztóval sem osztható ($30$-nál $2$-vel, $3$-mal és $5$-tel).
- Észrevehetjük, hogy $91 = 7 \cdot 13$ relatív prím $30$-hoz, de mivel $91 = 3 \cdot 30 + 1 \equiv 31 \pmod{30}$, már $31$-gyel azonos maradékosztályban van!
:::

---

## 4. feladat

Határozzuk meg a $7^{2026}$ szám utolsó két számjegyét.

**Megoldás.**

Egy szám tízes számrendszerbeli **utolsó két számjegyét** a **$100$-zal való osztási maradéka** adja meg! Számoljunk tehát modulo $100$.

1. **A $7$ kis hatványai modulo $100$:**
   $$7^1 = 7, \qquad 7^2 = 49, \qquad 7^3 = 343 \equiv 43 \pmod{100}, \qquad 7^4 = 49^2 = (50 - 1)^2 = 2500 - 100 + 1 = 2401 \equiv \mathbf{1} \pmod{100}.$$
   Mivel $7^4 \equiv 1 \pmod{100}$, a $7$ modulo $100$ vett rendje $o_{100}(7) = 4$, tehát a hatványok utolsó két jegye $4$-es periódussal ismétlődik ($07, 49, 43, 01, 07, \dots$).

2. **A $2026$ kitevő redukálása modulo $4$:**
   Osszuk el $2026$-ot $4$-gyel maradékosan:
   $$2026 = 4 \cdot 506 + 2.$$
   Helyettesítsük be:
   $$7^{2026} = 7^{4 \cdot 506 + 2} = \left(7^4\right)^{506} \cdot 7^2 \equiv 1^{506} \cdot 49 = 49 \pmod{100}.$$

**A $7^{2026}$ szám utolsó két számjegye: $49$.**

::: elmelet
**Elméleti háttér — utolsó két jegy, Euler–Fermat és Carmichael-függvény.**

1. Ha $\operatorname{lnko}(a, 100) = 1$, akkor az Euler–Fermat-tétel garantálja, hogy $a^{\varphi(100)} = a^{40} \equiv 1 \pmod{100}$ (mivel $\varphi(100) = \varphi(4)\varphi(25) = 2 \cdot 20 = 40$).
2. Sőt, mivel $\mathbb{Z}_{100}^\times \cong \mathbb{Z}_2 \times \mathbb{Z}_{20}$, minden relatív prím $a$-ra már $a^{20} \equiv 1 \pmod{100}$ is igaz (a Carmichael-függvény $\lambda(100) = \operatorname{lkkt}(\varphi(4), \varphi(25)) = \operatorname{lkkt}(2, 20) = 20$)! A konkrét $a = 7$-nek ennél is kisebb, $4$-es a rendje, mert $7^2 = 49 \equiv -1 \pmod{25}$ és $7^2 \equiv 1 \pmod 4$, így $7^4 \equiv 1$ mind mod $4$, mind mod $25$!
:::

---

## 5. feladat (házi feladat)

Igazoljuk, hogy ha $m$ prím, akkor a kongruenciákból négyzetgyököt vonhatunk: ha $a^2 \equiv b^2 \pmod m$, akkor $a \equiv b$ vagy $a \equiv -b \pmod m$. Igaz-e ez minden összetett $m$ modulusra?

**Megoldás.**

### 1. Az állítás igazolása prímszám $m$ esetén

Legyen $m = p$ prímszám, és tegyük fel, hogy $a^2 \equiv b^2 \pmod p$.
A kongruencia definíciója szerint ez pontosan azt jelenti, hogy:
$$p \mid a^2 - b^2.$$
Bontsuk szorzattá a különbséget a $(a - b)(a + b)$ azonossággal:
$$p \mid (a - b)(a + b).$$
Mivel $p$ **prímszám**, az Euklideszi lemma szerint ha $p$ oszt egy szorzatot, akkor osztania kell legalább az egyik tényezőt:
$$p \mid a - b \qquad \text{vagy} \qquad p \mid a + b.$$
Ez kongruencia alakban pontosan azt jelenti, hogy:
$$a \equiv b \pmod p \qquad \text{vagy} \qquad a \equiv -b \pmod p. \qquad \blacksquare$$

---

### 2. Igaz-e összetett $m$ modulusra?

**Nem igaz minden összetett modulusra!**

- **Egyszerű ellenpéldák:**
  - **$m = 4$:** $0^2 = 0 \equiv 4 = 2^2 \pmod 4$, mégis $0 \not\equiv 2 \pmod 4$ és $0 \not\equiv -2 \pmod 4$!
  - **$m = 8$:** $1^2 \equiv 3^2 = 9 \pmod 8$, mégis $1 \not\equiv \pm 3 \pmod 8$.
  - **$m = 15$:** $1^2 \equiv 4^2 = 16 \pmod{15}$, mégis $1 \not\equiv \pm 4 \pmod{15}$.

- **Teljes jellemzés: mely $m > 1$ modulusokra igaz mégis a tulajdonság?**
  Érdekes módon **vannak** olyan összetett számok, amelyekre az állítás igaz — például $m = 6$ ($2 \cdot 3$)! Vizsgáljuk meg szisztematikusan az összes esetet:
  1. *Ha $m$ osztható valamely prím négyzetével ($p^2 \mid m$):*
     Legyen $a = 0$ és $b = \frac{m}{p}$. Ekkor $b^2 = \frac{m^2}{p^2} = m \cdot \frac{m}{p^2}$ osztható $m$-mel (mivel $p^2 \mid m$), tehát $a^2 \equiv b^2 \pmod m$, de $m \nmid \pm b$, mert $0 < b < m$. Tehát **nem igaz**.
  2. *Ha $m$ négyzetmentes, és legalább két különböző **páratlan** prímosztója van ($m = p \cdot q \cdot r$, ahol $p, q$ különböző páratlan prímek, $(q, m/q) = 1$):*
     A kínai maradéktétel szerint létezik olyan $b \in \mathbb{Z}$, amelyre:
     $$b \equiv 1 \pmod{\frac{m}{q}} \qquad \text{és} \qquad b \equiv -1 \pmod q.$$
     Ekkor $b^2 \equiv 1 \pmod{m/q}$ és $b^2 \equiv 1 \pmod q$ is teljesül, így $b^2 \equiv 1^2 \pmod m$. Azonban $b \not\equiv 1 \pmod m$ (mert mod $q$ $-1 \not\equiv 1$, hiszen $q > 2$), és $b \not\equiv -1 \pmod m$ (mert mod $p$ $1 \not\equiv -1$, hiszen $p > 2$)! Tehát $a = 1$ és $b$ ellenpélda: **nem igaz**.
  3. *Ha $m = 2p$, ahol $p$ páratlan prím (pl. $m = 6, 10, 14, \dots$):*
     Ha $a^2 \equiv b^2 \pmod{2p}$, akkor mod $2$ és mod $p$ is teljesül:
     - mod $p$: mivel $p$ prím, $a \equiv b \pmod p$ vagy $a \equiv -b \pmod p$;
     - mod $2$: $a^2 \equiv b^2 \pmod 2 \implies a$ és $b$ azonos paritású, tehát $a \equiv b \pmod 2$ **és egyben** $a \equiv -b \pmod 2$ is igaz (mivel mod $2$ minden szám megegyezik az ellentettjével)!
     Ezért ha $a \equiv b \pmod p$, akkor $a \equiv b \pmod{2p}$; ha pedig $a \equiv -b \pmod p$, akkor $a \equiv -b \pmod{2p}$. Tehát **$m = 2p$-re IGAZ**!

  *Összefoglalva:* A tulajdonság pontosan az $m \in \{1, 2\} \cup \{p,\; 2p \mid p \text{ prím}\}$ modulusokra teljesül (és minden más összetett $m$-re hamis).

::: elmelet
**Elméleti háttér — az $x^2 \equiv 1 \pmod m$ gyökeinek száma.**

Minden $\mathbb{Z}_p$ ($p$ prím) gyűrű **test** (nincsenek nullosztói), ezért egy másodfokú $x^2 - b^2 \equiv 0 \pmod p$ polinomnak legfeljebb $2$ gyöke lehet, ezek pontosan $\pm b \pmod p$.
Összetett $m = \prod p_i^{\alpha_i}$ esetén a kínai maradéktétel miatt a gyökök száma a prímhatványokon vett gyökszámok **szorzata**! Így például $15 = 3 \cdot 5$-re az $x^2 \equiv 1 \pmod{15}$ kongruenciának $2 \cdot 2 = 4$ gyöke van ($\{1, 4, 11, 14\}$), $105 = 3 \cdot 5 \cdot 7$-re pedig már $8$ gyöke van — ez az RSA- és a Rabin-titkosítási rendszer alapja!
:::

---

## 6. feladat

Számítsuk ki az alábbi hatványok maradékait a megadott modulusokra nézve: $12^{1003} \pmod{17}$ és $5^{123} \pmod{18}$.

**Megoldás.**

### 1. $12^{1003} \pmod{17}$ kiszámítása

1. **A kitevő redukálása a kis Fermat-tétellel:**
   Mivel $17$ prímszám és $17 \nmid 12$, a kis Fermat-tétel szerint:
   $$12^{16} \equiv 1 \pmod{17}.$$
   Osszuk el az $1003$ kitevőt $16$-tal maradékosan ($16 \cdot 60 = 960$, $1003 - 960 = 43 = 16 \cdot 2 + 11$):
   $$1003 = 16 \cdot 62 + 11.$$
   Így:
   $$12^{1003} = \left(12^{16}\right)^{62} \cdot 12^{11} \equiv 1^{62} \cdot 12^{11} = 12^{11} \pmod{17}.$$

2. **A $12^{11} \pmod{17}$ kiszámítása ismételt négyzetre emeléssel:**
   Célszerű a kisebb abszolút értékű negatív reprezentánssal számolni: $12 \equiv -5 \pmod{17}$.
   Számoljuk ki $(-5)$ kettőhatvány-kitevőit modulo $17$:
   - $(-5)^1 = -5$,
   - $(-5)^2 = 25 = 17 + 8 \equiv 8 \pmod{17}$,
   - $(-5)^4 \equiv 8^2 = 64 = 4 \cdot 17 - 4 \equiv -4 \pmod{17}$,
   - $(-5)^8 \equiv (-4)^2 = 16 \equiv -1 \pmod{17}$.
   Mivel $11 = 8 + 2 + 1$, írjuk fel $12^{11}$-t e három hatvány szorzataként:
   $$12^{11} \equiv (-5)^{11} = (-5)^8 \cdot (-5)^2 \cdot (-5)^1 \equiv (-1) \cdot 8 \cdot (-5) = 40 = 2 \cdot 17 + 6 \equiv \mathbf{6} \pmod{17}.$$

   *(Gyors ellenőrzés inverzzel: mivel $(-5)^8 \equiv -1 \pmod{17}$ és $11 = 16 - 5$, $12^{11} \equiv (-5)^{-5} = \big((-5)^5\big)^{-1} \equiv \big((-4)\cdot (-5)\big)^{-1} = 20^{-1} \equiv 3^{-1} \equiv 6 \pmod{17}$, mert $3 \cdot 6 = 18 \equiv 1$! ✓)*

**Az első maradék:** **$12^{1003} \equiv 6 \pmod{17}$**.

---

### 2. $5^{123} \pmod{18}$ kiszámítása

1. **Az Euler–Fermat-tétel alkalmazása:**
   Ellenőrizzük a feltételt: $\operatorname{lnko}(5, 18) = 1$, tehát alkalmazható az Euler–Fermat-tétel!
   Számoljuk ki $\varphi(18)$-at ($18 = 2 \cdot 3^2$):
   $$\varphi(18) = 18 \left(1 - \frac{1}{2}\right)\left(1 - \frac{1}{3}\right) = 18 \cdot \frac{1}{2} \cdot \frac{2}{3} = 6.$$
   Így $5^6 \equiv 1 \pmod{18}$.
   *(Ellenőrzés kézzel is: $5^2 = 25 \equiv 7$, $5^3 \equiv 35 \equiv -1 \pmod{18}$, tehát $5^6 = (5^3)^2 \equiv (-1)^2 = 1 \pmod{18}$!)*

2. **A $123$ kitevő redukálása modulo $6$:**
   $$123 = 6 \cdot 20 + 3.$$
   Tehát:
   $$5^{123} = (5^6)^{20} \cdot 5^3 \equiv 1^{20} \cdot 5^3 = 125 = 6 \cdot 18 + 17 \equiv \mathbf{17} \pmod{18}.$$
   *(Vagy még rövidebben: $5^3 = 125 = 7 \cdot 18 - 1 \equiv -1 \pmod{18}$, tehát $5^{123} = (5^3)^{41} \equiv (-1)^{41} = -1 \equiv 17 \pmod{18}$!)*

**A második maradék:** **$5^{123} \equiv 17 \pmod{18}$**.

::: elmelet
**Elméleti háttér — gyors hatványozás (bináris hatványozás) és kitevőredukció.**

Nagy $a^N \bmod m$ hatványok számolásának kétlépéses univerzális módszere:
1. **Kitevőredukció:** Ha $\operatorname{lnko}(a, m) = 1$, akkor $a^{\varphi(m)} \equiv 1 \pmod m$, így $N$ helyettesíthető $N \bmod \varphi(m)$-mel (azaz legfeljebb $\varphi(m) - 1$-re csökkentjük a kitevőt).
2. **Bináris hatványozás (ismételt négyzetre emelés):** A maradék kitevőt felírjuk $2$-es számrendszerben ($11 = 8 + 2 + 1$), kiszámoljuk az $a^{2^j} \bmod m$ értékeket sorozatos négyzetre emeléssel és modulo $m$ maradékképzéssel, majd összeszorozzuk a megfelelőket. Ez csak $O(\log N)$ szorzást igényel!
:::

---

## 7. feladat

Bizonyítsuk be, hogy az $n^7 - n$ kifejezés minden $n$ egész szám esetén osztható 42-vel.

**Megoldás.**

Bontsuk $42$-t páronként relatív prím prímtényezőkre:
$$42 = 2 \cdot 3 \cdot 7.$$
Mivel $2, 3, 7$ páronként relatív prímek, elég igazolnunk, hogy minden $n \in \mathbb{Z}$-re $2 \mid n^7 - n$, $3 \mid n^7 - n$ és $7 \mid n^7 - n$.

**1. bizonyítás (szorzattá bontással és a kis Fermat-tétellel):**
- **Oszthatóság $7$-tel:**
  Mivel $7$ prímszám, a **kis Fermat-tétel** ($n^p \equiv n \pmod p$ alakja) **minden** $n \in \mathbb{Z}$ egész számra teljesül (akkor is, ha $7 \mid n$, hiszen akkor $0 \equiv 0$, és akkor is, ha $7 \nmid n$, mert akkor $n^6 \equiv 1 \implies n^7 \equiv n$):
  $$n^7 \equiv n \pmod 7 \iff 7 \mid n^7 - n.$$
- **Oszthatóság $2$-vel és $3$-mal:**
  Alakítsuk szorzattá az $n^7 - n$ kifejezést:
  $$n^7 - n = n(n^6 - 1) = n(n^3 - 1)(n^3 + 1) = n(n - 1)(n^2 + n + 1)(n + 1)(n^2 - n + 1).$$
  Rendezzük át az első tényezőket:
  $$n^7 - n = (n - 1)n(n + 1)(n^2 + n + 1)(n^2 - n + 1).$$
  Itt szerepel a három egymást követő egész szám, $(n - 1)n(n + 1)$ szorzata!
  - Két szomszédos egész közül az egyik páros, így $2 \mid (n - 1)n(n + 1) \mid n^7 - n$.
  - Három szomszédos egész közül az egyik osztható $3$-mal, így $3 \mid (n - 1)n(n + 1) \mid n^7 - n$.

Mivel $2, 3, 7$ mind osztják $n^7 - n$-t és páronként relatív prímek, szorzatuk is osztja: **$42 \mid n^7 - n$**. $\blacksquare$

**2. bizonyítás (kizárólag a kis Fermat-tétellel mindhárom prímre!):**
Ha $p \in \{2, 3, 7\}$, akkor vizsgáljuk $n^7 - n = n(n^6 - 1)$-et:
- Ha $p \mid n$, akkor $p \mid n(n^6 - 1)$ azonnal igaz.
- Ha $p \nmid n$, akkor a kis Fermat-tétel szerint $n^{p-1} \equiv 1 \pmod p$:
  - $p = 2$: $p - 1 = 1 \mid 6 \implies n^6 = (n^1)^6 \equiv 1 \pmod 2$.
  - $p = 3$: $p - 1 = 2 \mid 6 \implies n^6 = (n^2)^3 \equiv 1 \pmod 3$.
  - $p = 7$: $p - 1 = 6 \mid 6 \implies n^6 \equiv 1 \pmod 7$.
Mindhárom prímre $p \mid n^7 - n$, tehát $42 \mid n^7 - n$. $\blacksquare$

::: elmelet
**Elméleti háttér — az $n^k - n$ kifejezés állandó osztói.**

Mely $p$ prímszámok osztják az $n^k - n$ kifejezést *minden* $n \in \mathbb{Z}$-re (rögzített $k \ge 2$ mellett)?
- Ha $k = 7$ (mint itt), a $k - 1 = 6$ számnak a pozitív osztói: $1, 2, 3, 6$.
- A hozzájuk tartozó $d + 1$ számok: $1 + 1 = 2$ (prím), $2 + 1 = 3$ (prím), $3 + 1 = 4$ (nem prím!), $6 + 1 = 7$ (prím).
- Így **pontosan** a $2, 3$ és $7$ prímekre teljesül $(p - 1) \mid 6$, ezért a legnagyobb olyan szám, amely minden $n$-re osztja $n^7 - n$-et, pontosan $2 \cdot 3 \cdot 7 = 42$! (Hasonlóan: $n^5 - n$-nél $k - 1 = 4$ osztói $1, 2, 4 \implies p \in \{2, 3, 5\}$, szorzatuk $30$ — lásd a 2. feladatsor 16. feladatát! $n^{13} - n$-nél $k - 1 = 12$ osztói $1, 2, 3, 4, 6, 12 \implies p \in \{2, 3, 5, 7, 13\}$, szorzatuk $2730$!)
:::

---

## 8. feladat

Legyen $m$ páros, és $a_1, a_2, \dots, a_m$ illetve $b_1, b_2, \dots, b_m$ egy-egy teljes maradékrendszer mod $m$. Igazoljuk, hogy $a_1 + b_1, a_2 + b_2, \dots, a_m + b_m$ nem teljes maradékrendszer mod $m$.

**Megoldás.**

Használjunk **indirekt bizonyítást** és egy klasszikus **invariánst**: a teljes maradékrendszer elemeinek összegét modulo $m$!

1. **Számítsuk ki egy tetszőleges teljes maradékrendszer elemeinek összegét modulo $m$:**
   Mivel $a_1, a_2, \dots, a_m$ teljes maradékrendszer modulo $m$, a $\{a_1, \dots, a_m\}$ elemek modulo $m$ valamilyen sorrendben pontosan a $\{0, 1, 2, \dots, m - 1\}$ maradékokkal kongruensek. Ugyanez igaz a $b_1, \dots, b_m$ rendszerre is.
   Ezért a kongruenciák összeadhatósága miatt:
   $$\sum_{i=1}^m a_i \equiv 0 + 1 + 2 + \dots + (m - 1) = \frac{m(m - 1)}{2} \pmod m,$$
   és ugyanúgy:
   $$\sum_{i=1}^m b_i \equiv \frac{m(m - 1)}{2} \pmod m.$$

2. **Mennyi ez az összeg páros $m$ esetén?**
   Mivel $m$ **páros**, írjuk $m = 2k$ alakban ($k = \frac{m}{2} \in \mathbb{Z}^+$). Ekkor:
   $$\frac{m(m - 1)}{2} = k(2k - 1) = 2k^2 - k = k \cdot (2k) - k = k m - \frac{m}{2} \equiv -\frac{m}{2} \equiv \frac{m}{2} \pmod m.$$
   *(Például $m = 4$-re $0 + 1 + 2 + 3 = 6 \equiv 2 = \frac{4}{2} \pmod 4$; $m = 6$-ra $0 + 1 + 2 + 3 + 4 + 5 = 15 \equiv 3 = \frac{6}{2} \pmod 6$.)*
   Fontos: mivel $0 < \frac{m}{2} < m$, azért **$\frac{m}{2} \not\equiv 0 \pmod m$**!

3. **Ellentmondás felállítása:**
   Tegyük fel indirekt módon, hogy az $s_i = a_i + b_i$ ($i = 1, \dots, m$) összegek teljes maradékrendszert alkotnak modulo $m$.
   Ekkor az ő összegüknek is kongruensnek kell lennie $\frac{m}{2}$-vel modulo $m$:
   $$\sum_{i=1}^m (a_i + b_i) \equiv \frac{m}{2} \pmod m.$$
   Másrészt viszont az összeg szétbontható:
   $$\sum_{i=1}^m (a_i + b_i) = \sum_{i=1}^m a_i + \sum_{i=1}^m b_i \equiv \frac{m}{2} + \frac{m}{2} = m \equiv 0 \pmod m.$$
   A két eredményből az következne, hogy $\frac{m}{2} \equiv 0 \pmod m$, azaz $m \mid \frac{m}{2}$, ami lehetetlen!

Ez az ellentmondás igazolja, hogy $a_1 + b_1, \dots, a_m + b_m$ **nem** lehet teljes maradékrendszer modulo $m$. $\blacksquare$

::: elmelet
**Elméleti háttér — miért kellett, hogy $m$ PÁROS legyen? (És mi történik páratlan $m$-re?)**

1. **Páratlan $m = 2k + 1$ esetén az állítás HAMIS!**
   Páratlan $m$-re $\frac{m - 1}{2} = k$ egész szám, ezért a maradékok összege $\frac{m(m - 1)}{2} = k \cdot m \equiv \mathbf{0} \pmod m$! Így az összeg $0 + 0 \equiv 0 \pmod m$ már nem ad ellentmondást!
   És valóban: ha páratlan $m$-re vesszük a $(0, 1, \dots, m - 1)$ és $(0, 1, \dots, m - 1)$ rendszereket, összegük $(0, 2, 4, \dots, 2m - 2)$, amely modulo $m$ **teljes maradékrendszer** (mivel $\operatorname{lnko}(2, m) = 1$)!
2. **Páros $m$-re egy mélyebb általánosítás (Hall házassági tétele / párosítási probléma):** Bármely két páros rendű teljes maradékrendszer páronkénti összegében legalább két elem azonos maradékot ad — sőt, ezt felhasználták bizonyos latin négyzetek (ortogonális latin négyzetek, pl. Euler $6 \times 6$-os tisztjei!) létezésének vizsgálatánál is!
:::

---

## 9. feladat

Legyen $p$ egy $4k + 3$ alakú prímszám. Igazoljuk, hogy az $x^2 \equiv -1 \pmod p$ kongruenciának nincs megoldása az egész számok körében. (*Segítség.* Kis Fermat-tétel)

**Megoldás.**

Tegyük fel indirekt módon, hogy létezik olyan $x \in \mathbb{Z}$ egész szám, amely megoldása a kongruenciának:
$$x^2 \equiv -1 \pmod p.$$

1. **Ellenőrizzük, hogy $p \nmid x$:**
   Ha $p \mid x$ volna, akkor $x \equiv 0 \pmod p \implies x^2 \equiv 0 \pmod p$, amiből $0 \equiv -1 \pmod p$, vagyis $p \mid 1$ következne, ami lehetetlen ($p \ge 3$).
   Tehát **$p \nmid x$**.

2. **Alkalmazzuk a kis Fermat-tételt:**
   Mivel $p$ prím és $p \nmid x$, a kis Fermat-tétel szerint:
   $$x^{p - 1} \equiv 1 \pmod p.$$

3. **Használjuk fel a $p = 4k + 3$ alakot:**
   Ekkor $p - 1 = (4k + 3) - 1 = 4k + 2 = 2(2k + 1)$. Írjuk fel $x^{p - 1}$-et $(x^2)$-en keresztül:
   $$x^{p - 1} = x^{2(2k + 1)} = \left(x^2\right)^{2k + 1}.$$
   Helyettesítsük be az $x^2 \equiv -1 \pmod p$ feltételt! Mivel a $2k + 1$ kitevő **páratlan**, $(-1)^{2k + 1} = -1$:
   $$x^{p - 1} \equiv (-1)^{2k + 1} = -1 \pmod p.$$

4. **Ellentmondás:**
   A 2. és 3. lépésből együtt az adódik, hogy:
   $$1 \equiv -1 \pmod p \iff p \mid 1 - (-1) = 2.$$
   Mivel $p = 4k + 3 \ge 3$ (hiszen a legkisebb ilyen prím $k = 0$-ra a $3$), a $p \mid 2$ állítás lehetetlen!

Ez az ellentmondás bizonyítja, hogy $p = 4k + 3$ alakú prímszámra az $x^2 \equiv -1 \pmod p$ kongruenciának **nincs megoldása**. $\blacksquare$

::: elmelet
**Elméleti háttér — az első kiegészítő tétel: mikor kvadratikus maradék a $-1$?**

1. **Teljes jellemzés ($p$ páratlan prím esetén):**
   $$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}} = \begin{cases} +1 & (\text{van megoldása } x^2 \equiv -1 \pmod p\text{-nek}), \text{ ha } p \equiv 1 \pmod 4, \\ -1 & (\text{nincs megoldása}), \text{ ha } p \equiv 3 \pmod 4. \end{cases}$$
   *Miért van mindig megoldás $p = 4k + 1$-re?* A Wilson-tétel szerint $(p - 1)! \equiv -1 \pmod p$. Párosítva a tényezőket $j$ és $p - j \equiv -j \pmod p$ ($j = 1, \dots, 2k$):
   $$-1 \equiv (p - 1)! = \prod_{j=1}^{2k} j(p - j) \equiv \prod_{j=1}^{2k} (-j^2) = (-1)^{2k} \big((2k)!\big)^2 = \big((2k)!\big)^2 \pmod p,$$
   tehát $x = (2k)!$ konkrét megoldás!
2. **Alkalmazás (Fermat kétnégyzet-tétele és a $4k + 1$ prímek végtelensége):**
   - Ebből következik, hogy egy $4k + 3$ típusú prím **soha nem oszthat** $x^2 + y^2$ alakú összeget anélkül, hogy külön-külön $p \mid x$-et és $p \mid y$-t is osztaná! (Így $p = 4k+3$ nem írható fel $x^2+y^2$-ként.)
   - Továbbá az $N = (2 p_1 \cdots p_r)^2 + 1$ szám minden prímosztója $4k + 1$ alakú, amivel igazolható, hogy végtelen sok $4k + 1$ prím létezik!
:::

---

## 10. feladat

Oldjuk meg az alábbi kongruenciákat: $5x \equiv 8 \pmod{23}$, $17^{41}x \equiv 3 \pmod{100}$, $15x \equiv 7 \pmod{55}$.

**Megoldás.**

Az $ax \equiv b \pmod m$ lineáris kongruencia pontosan akkor oldható meg, ha $d = \operatorname{lnko}(a, m) \mid b$. Ha $d = 1$, akkor $a$-nak létezik multiplikatív inverze modulo $m$, és a megoldás $x \equiv a^{-1}b \pmod m$ egyetlen maradékosztály modulo $m$.

### 1. $5x \equiv 8 \pmod{23}$

- *Megoldhatóság:* $\operatorname{lnko}(5, 23) = 1 \mid 8$, így pontosan egy maradékosztály a megoldás mod $23$.
- *Megoldás $23$ többszöröseinek hozzáadásával (gyors út):*
  Keressünk olyan $8 + 23k$ számot, amely osztható $5$-tel ($8 \equiv 3 \pmod 5$, $23 \equiv 3 \pmod 5 \implies 3 + 3k \equiv 0 \pmod 5 \implies k = 4$):
  $$5x \equiv 8 + 4 \cdot 23 = 8 + 92 = 100 \pmod{23}.$$
  Mivel $\operatorname{lnko}(5, 23) = 1$, egyszerűsíthetünk $5$-tel:
  $$x \equiv \frac{100}{5} = \mathbf{20} \pmod{23}.$$
- *(Ugyanez az $5^{-1}$ inverzzel, kibővített euklideszi algoritmussal: $23 = 4\cdot 5 + 3$, $5 = 1\cdot 3 + 2$, $3 = 1\cdot 2 + 1 \implies 1 = 2(23 - 4\cdot 5) - 5 = 2\cdot 23 - 9\cdot 5$, így $5^{-1} \equiv -9 \equiv 14 \pmod{23}$, ahonnan $x \equiv 8 \cdot 14 = 112 = 4\cdot 23 + 20 \equiv 20 \pmod{23}$.)*
- *Ellenőrzés:* $5 \cdot 20 = 100 = 4 \cdot 23 + 8 \equiv 8 \pmod{23}$. ✓

**Megoldás:** **$x \equiv 20 \pmod{23}$** (vagyis $x = 20 + 23t$, $t \in \mathbb{Z}$).

---

### 2. $17^{41}x \equiv 3 \pmod{100}$

1. **Az együttható ($17^{41}$) redukálása modulo $100$:**
   Mivel $\operatorname{lnko}(17, 100) = 1$, az Euler–Fermat-tétel szerint $17^{\varphi(100)} \equiv 1 \pmod{100}$, ahol $\varphi(100) = 40$.
   Így $17^{41} = 17^{40} \cdot 17 \equiv 1 \cdot 17 = 17 \pmod{100}$.
   A kongruencia tehát egyszerűsödik:
   $$17x \equiv 3 \pmod{100}.$$
2. **A $17$ inverzének meghatározása modulo $100$ (kibővített euklideszi algoritmussal):**
   $$\begin{aligned}
   100 &= 5 \cdot 17 + 15 \\
   17 &= 1 \cdot 15 + 2 \\
   15 &= 7 \cdot 2 + 1.
   \end{aligned}$$
   Visszafelé helyettesítve:
   $$1 = 15 - 7 \cdot 2 = 15 - 7(17 - 15) = 8 \cdot 15 - 7 \cdot 17 = 8(100 - 5\cdot 17) - 7\cdot 17 = 8\cdot 100 - 47\cdot 17.$$
   Tehát $17 \cdot (-47) \equiv 1 \pmod{100}$, vagyis $17^{-1} \equiv -47 \equiv \mathbf{53} \pmod{100}$.
3. **Szorzás az inverzzel:**
   $$x \equiv 53 \cdot 3 = 159 \equiv \mathbf{59} \pmod{100}.$$
   *(Ellenőrzés: $17 \cdot 59 = 1003 = 10 \cdot 100 + 3 \equiv 3 \pmod{100}$. ✓)*

**Megoldás:** **$x \equiv 59 \pmod{100}$** (vagyis $x = 59 + 100t$, $t \in \mathbb{Z}$).

---

### 3. $15x \equiv 7 \pmod{55}$

Számoljuk ki az együttható és a modulus legnagyobb közös osztóját:
$$\operatorname{lnko}(15, 55) = 5.$$
Ha létezne olyan $x \in \mathbb{Z}$, amelyre $15x \equiv 7 \pmod{55}$, akkor definíció szerint $55 \mid 15x - 7$, vagyis $15x - 7 = 55y \iff 15x - 55y = 7$ teljesülne valamely $y \in \mathbb{Z}$-re.
A bal oldal azonban minden egész $x, y$-ra osztható $5$-tel ($5 \mid 5(3x - 11y)$), míg a jobb oldal, a $7$ nem osztható $5$-tel ($5 \nmid 7$)!

**A kongruenciának nincs megoldása.**

::: elmelet
**Elméleti háttér — az $ax \equiv b \pmod m$ lineáris kongruencia teljes megoldási elmélete.**

**Tétel:** *Legyen $d = \operatorname{lnko}(a, m)$. Az $ax \equiv b \pmod m$ kongruenciának:*
1. *ha $d \nmid b$, akkor **$0$ megoldása** van;*
2. *ha $d \mid b$, akkor **pontosan $d$ darab inkongruens megoldása** van modulo $m$! Ha mindhárom számot elosztjuk $d$-vel, az eredeti kongruencia ekvivalens az*
   $$\frac{a}{d}x \equiv \frac{b}{d} \pmod{\frac{m}{d}}$$
   *kongruenciával, amelyben már $\operatorname{lnko}\left(\frac{a}{d}, \frac{m}{d}\right) = 1$, így annak egyetlen $x_0 \pmod{\frac{m}{d}}$ megoldásából a modulo $m$ megoldások pontosan az $x_0, x_0 + \frac{m}{d}, \dots, x_0 + (d - 1)\frac{m}{d}$ osztályok!*
:::

---

## 11. feladat

Egy egyetemi rendezvényre 300 forintos és 500 forintos szendvicseket rendeltek, összesen pontosan 7300 forint értékben. Hány darabot vehettek az egyes szendvicsekből, ha mindkét fajtából rendeltek legalább egyet?

**Megoldás.**

Jelölje $x \in \mathbb{Z}^+$ a $300$ forintos, $y \in \mathbb{Z}^+$ pedig az $500$ forintos szendvicsek darabszámát ($x \ge 1,\; y \ge 1$).
A teljes költség egyenlete:
$$300x + 500y = 7300.$$
Osszuk el mindkét oldalt $100$-zal:
$$3x + 5y = 73.$$

**1. módszer (kongruenciával):**
Tekintsük az egyenletet modulo $3$ (a kisebbik együttható szerint, vagy mod $5$-tel még kevesebb maradékot nézve — nézzük mindkettőt!):
- *Modulo $3$:* $3x \equiv 0$, $5 \equiv 2$, $73 = 24 \cdot 3 + 1 \equiv 1 \pmod 3$, tehát:
  $$2y \equiv 1 \equiv 4 \pmod 3 \implies y \equiv 2 \pmod 3.$$
- *Korlát $y$-ra ($x \ge 1$ miatt):*
  $$5y = 73 - 3x \le 73 - 3 \cdot 1 = 70 \implies y \le 14.$$
- Mivel $y \ge 1$, $y \le 14$ és $y \equiv 2 \pmod 3$, $y$ lehetséges értékei: **$2, 5, 8, 11, 14$**.
- Számítsuk ki minden ilyen $y$-hoz a $x = \frac{73 - 5y}{3}$ értékét:

| $y$ ($500$ Ft-os) | $73 - 5y$ | $x = \frac{73 - 5y}{3}$ ($300$ Ft-os) | Ellenőrzés ($300x + 500y$) |
|:---:|:---:|:---:|:---:|
| $2$ | $63$ | **$21$** | $6300 + 1000 = 7300$ ✓ |
| $5$ | $48$ | **$16$** | $4800 + 2500 = 7300$ ✓ |
| $8$ | $33$ | **$11$** | $3300 + 4000 = 7300$ ✓ |
| $11$ | $18$ | **$6$** | $1800 + 5500 = 7300$ ✓ |
| $14$ | $3$ | **$1$** | $300 + 7000 = 7300$ ✓ |

**2. módszer (általános diofantoszi megoldással):**
Egy partikuláris megoldás (pl. próbával): $x_0 = 1, y_0 = 14$ ($3 \cdot 1 + 5 \cdot 14 = 73$). Mivel $\operatorname{lnko}(3, 5) = 1$, az összes egész megoldás:
$$x = 1 + 5t, \qquad y = 14 - 3t \qquad (t \in \mathbb{Z}).$$
Az $x \ge 1$ és $y \ge 1$ feltételekből:
$$1 + 5t \ge 1 \implies t \ge 0, \qquad 14 - 3t \ge 1 \implies 3t \le 13 \implies t \le 4.$$
Tehát $t \in \{0, 1, 2, 3, 4\}$, ami pontosan az $(1, 14), (6, 11), (11, 8), (16, 5), (21, 2)$ párokat adja!

**Összesen $5$ lehetőség van:**
- $21$ db $300$ Ft-os és $2$ db $500$ Ft-os,
- $16$ db $300$ Ft-os és $5$ db $500$ Ft-os,
- $11$ db $300$ Ft-os és $8$ db $500$ Ft-os,
- $6$ db $300$ Ft-os és $11$ db $500$ Ft-os,
- $1$ db $300$ Ft-os és $14$ db $500$ Ft-os szendvics.

::: elmelet
**Elméleti háttér — az érmeprobléma (Frobenius-szám) és pozitív megoldások száma.**

Ha $a, b \in \mathbb{N}^+$ és $(a, b) = 1$, akkor az $ax + by = c$ egyenletnek nagy $c$ esetén (pontosabban minden $c > ab$-re!) biztosan van pozitív egész megoldása, és minden $ab$-vel való növelés pontosan $1$-gyel növeli a megoldások számát. A legnagyobb olyan $c$ egész, amelyre $ax + by = c$-nek **nincs nemnegatív** ($x, y \ge 0$) megoldása, az ún. **Frobenius-szám**: $g(a, b) = ab - a - b$ (Sylvester tétele)! Itt $a = 3, b = 5$-re $3 \cdot 5 - 3 - 5 = 7$ (tehát $700$ Ft felett *minden* százas összeg kifizethető nemnegatív számú $300$-as és $500$-as szendviccsel!).
:::

---

## 12. feladat

Oldjuk meg az egész számok halmazán a következő lineáris diofantoszi egyenleteket:

(1) $14x + 35y = 91$

(2) $15x + 21y = 38$.

**Megoldás.**

Egy $ax + by = c$ lineáris diofantoszi egyenlet pontosan akkor oldható meg az egész számok körében, ha $d = \operatorname{lnko}(a, b) \mid c$.

### (1) $14x + 35y = 91$

1. **Megoldhatóság ellenőrzése és egyszerűsítés:**
   Számoljuk ki az együtthatók legnagyobb közös osztóját: $\operatorname{lnko}(14, 35) = 7$.
   Mivel $91 = 7 \cdot 13$, azért $7 \mid 91$, tehát **van egész megoldás**!
   Osszuk el az egyenlet mindkét oldalát $7$-tel, így relatív prím együtthatókhoz jutunk:
   $$2x + 5y = 13.$$
2. **Partikuláris megoldás keresése:**
   Bézout szerint $2 \cdot (-2) + 5 \cdot 1 = 1$, szorozva $13$-mal: $(-26, 13)$, vagy egyszerű próbálgatással $y = 1$-re $2x = 13 - 5 = 8 \implies x_0 = 4, y_0 = 1$.
3. **Az összes egész megoldás felírása:**
   Tegyük fel, hogy $(x, y) \in \mathbb{Z}^2$ tetszőleges megoldása a $2x + 5y = 13$ egyenletnek. Vonjuk ki belőle a $2x_0 + 5y_0 = 13$ ($x_0 = 4, y_0 = 1$) egyenletet:
   $$2(x - 4) + 5(y - 1) = 0 \iff 2(x - 4) = 5(1 - y).$$
   Mivel $\operatorname{lnko}(2, 5) = 1$, az Euklideszi lemma szerint $5 \mid (x - 4)$, vagyis létezik $t \in \mathbb{Z}$ úgy, hogy $x - 4 = 5t \implies x = 4 + 5t$.
   Visszahelyettesítve: $2(5t) = 5(1 - y) \implies 1 - y = 2t \implies y = 1 - 2t$.
   *Ellenőrzés:* $14(4 + 5t) + 35(1 - 2t) = 56 + 70t + 35 - 70t = 91$ minden $t \in \mathbb{Z}$-re! ✓

**A megoldáshalmaz:**
$$x = 4 + 5t, \qquad y = 1 - 2t \qquad (t \in \mathbb{Z}).$$

---

### (2) $15x + 21y = 38$

Számoljuk ki az együtthatók legnagyobb közös osztóját:
$$\operatorname{lnko}(15, 21) = 3.$$
Bármely $x, y \in \mathbb{Z}$ egész számokra a bal oldal osztható $3$-mal: $15x + 21y = 3(5x + 7y)$.
A jobb oldal, a $38 = 3 \cdot 12 + 2$ viszont **nem osztható $3$-mal** ($3 \nmid 38$).

**Az egyenletnek nincs egész megoldása** (megoldáshalmaz: $\emptyset$).

::: elmelet
**Elméleti háttér és bizonyítás — a lineáris diofantoszi egyenlet szerkezete.**

**Tétel:** *Ha $d = (a, b) \mid c$ és $(x_0, y_0)$ az $ax + by = c$ egyenlet egy rögzített egész megoldása, akkor az egyenlet összes egész megoldása:*
$$x = x_0 + \frac{b}{d} t, \qquad y = y_0 - \frac{a}{d} t \qquad (t \in \mathbb{Z}).$$
**Miért a lineáris algebra analógja ez?** Pontosan ugyanaz az elv, mint az 1. feladatsorban az $A\mathbf{x} = \mathbf{b}$ rendszernél: az általános megoldás egy **partikuláris megoldás** $(x_0, y_0)$ plusz a **homogén egyenlet** ($a'u + b'v = 0$, $(a', b') = 1$) összes egész megoldása, $\left(b't, -a't\right)$!
:::

---

## 13. feladat

Igazoljuk, hogy ha $N$ nem $m$-edik hatvány, akkor $\sqrt[m]{N}$ irracionális.

**Megoldás.**

Legyen $N$ természetes (vagy egész) szám, $m \ge 2$ egész, és tegyük fel, hogy $N$ nem $m$-edik hatványa egyetlen egész számnak sem (tehát $\sqrt[m]{N} \notin \mathbb{Z}$; ha $N = 0$, akkor $0 = 0^m$ $m$-edik hatvány; páros $m$-re nyilván $N > 0$, páratlan $m$-re negatív $N$ esetén $\sqrt[m]{-|N|} = -\sqrt[m]{|N|}$, így feltehető, hogy $N > 0$).

Tegyük fel indirekt módon, hogy $\sqrt[m]{N}$ **racionális** szám!

**1. bizonyítás (az Euklideszi lemmával):**
Ha $\sqrt[m]{N} \in \mathbb{Q}$, akkor felírható egyszerűsített tört alakban:
$$\sqrt[m]{N} = \frac{p}{q}, \qquad \text{ahol } p, q \in \mathbb{Z}^+ \text{ és } \operatorname{lnko}(p, q) = 1.$$
Emeljük az egyenlet mindkét oldalát az $m$-edik hatványra, majd szorozzunk át $q^m$-nel:
$$N = \frac{p^m}{q^m} \implies N \cdot q^m = p^m.$$
Vizsgáljuk meg $q$ értékét!
- Ha $q > 1$ volna, akkor $q$-nak lenne legalább egy $r$ prímtényezője ($r \mid q$).
- Ekkor $r \mid q^m \implies r \mid N q^m = p^m$.
- Mivel $r$ prím és $r \mid p^m$, az Euklideszi lemma miatt **$r \mid p$** is teljesül!
- Így $r$ közös prímosztója lenne $p$-nek és $q$-nak, ami **ellentmond** az $\operatorname{lnko}(p, q) = 1$ feltevésnek!
Következésképpen $q$ nem lehet $1$-nél nagyobb, vagyis **$q = 1$**!
Ekkor viszont $N = \frac{p^m}{1^m} = p^m$, vagyis $N$ az egész $p$ szám $m$-edik hatványa — ami **ellentmond** a feladat feltevésének! $\blacksquare$

*(Megjegyzés: ugyanez egy mondattal a 3. feladatsor 20. feladatából, a racionális gyöktesztből is következik! Hiszen $\sqrt[m]{N}$ gyöke az $x^m - N = 0$ normált egész együtthatós polinomnak ($a_m = 1$), ezért minden racionális gyöke csak egész szám lehet!)*

**2. bizonyítás (a számelmélet alaptételével):**
Az $N q^m = p^m$ egyenlőségben nézzük meg bármely $r$ prímszám kitevőjét ($v_r$):
$$v_r(N) + m \cdot v_r(q) = m \cdot v_r(p) \implies v_r(N) = m \big(v_r(p) - v_r(q)\big).$$
Tehát az $N$ kanonikus prímfelbontásában **minden egyes prím kitevője osztható $m$-mel** ($v_r(N) = m \cdot \gamma_r$), amiből $N = \left(\prod r^{\gamma_r}\right)^m$ — vagyis $N$ teljes $m$-edik hatvány, ellentmondás! $\blacksquare$

::: elmelet
**Elméleti háttér — az „egész lezártság” (normált polinomok racionális gyökei).**

A fenti két bizonyítás ugyanazt a mély algebrai tulajdonságot mutatja: az egész számok $\mathbb{Z}$ gyűrűje **egészre zárt** a $\mathbb{Q}$ hányadostestében — vagyis ha egy racionális szám gyöke egy *normált* (főegyüttható $= 1$) egész együtthatós polinomnak (mint $x^m - N$), akkor az a szám **szükségszerűen egész szám**!
Ezért egy gyök ($N^{1/m}$) vagy egész szám, vagy rögtön irracionális — soha nem lehet nem-egész racionális tört!
:::

---

## 14. feladat

Határozzuk meg az összes olyan primitív pitagoraszi számhármast, amelyben az egyik szám 15.

**Megoldás.**

Egy $(a, b, c) \in (\mathbb{Z}^+)^3$ számhármas **primitív pitagoraszi számhármas**, ha $a^2 + b^2 = c^2$ és $\operatorname{lnko}(a, b, c) = 1$. A pitagoraszi számhármasok alaptétele szerint (a $b$ páros befogó választásával) minden ilyen hármas egyértelműen felírható:
$$a = u^2 - v^2, \qquad b = 2uv, \qquad c = u^2 + v^2,$$
ahol $u > v > 0$ egész számok, **$\operatorname{lnko}(u, v) = 1$**, és **$u$ és $v$ ellentétes paritásúak** (az egyik páros, a másik páratlan).

Vizsgáljuk meg, melyik pozícióban ($a, b$ vagy $c$) állhat a $15$:

1. **Lehet-e $b = 15$ (a páros befogó)?**
   **Nem**, mert $b = 2uv$ mindig páros, a $15$ viszont páratlan!

2. **Lehet-e $c = 15$ (az átfogó)?**
   Vizsgáljuk az $u^2 + v^2 = 15$ egyenletet!
   - *Modulo $4$ indoklás:* $15 \equiv 3 \pmod 4$. Mivel egy négyzetszám $4$-gyel osztva csak $0$-t vagy $1$-et adhat maradékul, két négyzet összege mod $4$ csak $0, 1$ vagy $2$ lehet — **$3$ soha**!
   - *(Vagy próbával: $u > v \ge 1$ és $u^2 < 15 \implies u \in \{2, 3\}$, és $15 - 4 = 11$, $15 - 9 = 6$, egyik sem négyzetszám.)*
   Tehát **$c = 15$ lehetetlen**.

3. **Lehet-e $a = 15$ (a páratlan befogó)?**
   Oldjuk meg az $u^2 - v^2 = 15$ egyenletet szorzattá bontással:
   $$(u - v)(u + v) = 15.$$
   Mivel $u > v > 0$, mindkét tényező pozitív egész, és $0 < u - v < u + v$. A $15$ két ilyen pozitív szorzatfelbontása van:
   - **1. eset:** $u - v = 1$ és $u + v = 15$.
     Összeadva: $2u = 16 \implies u = 8$, innen $v = 7$.
     *Feltételek ellenőrzése:* $(8, 7) = 1$ ✓, és $8$ páros, $7$ páratlan (ellentétes paritás) ✓.
     A kapott számhármas:
     $$a = 8^2 - 7^2 = 15, \qquad b = 2 \cdot 8 \cdot 7 = 112, \qquad c = 8^2 + 7^2 = 113.$$
     *Ellenőrzés:* $15^2 + 112^2 = 225 + 12544 = 12769 = 113^2$, és $(15, 112, 113) = 1$. ✓

   - **2. eset:** $u - v = 3$ és $u + v = 5$.
     Összeadva: $2u = 8 \implies u = 4$, innen $v = 1$.
     *Feltételek ellenőrzése:* $(4, 1) = 1$ ✓, és $4$ páros, $1$ páratlan ✓.
     A kapott számhármas:
     $$a = 4^2 - 1^2 = 15, \qquad b = 2 \cdot 4 \cdot 1 = 8, \qquad c = 4^2 + 1^2 = 17.$$
     *Ellenőrzés:* $15^2 + 8^2 = 225 + 64 = 289 = 17^2$, és $(8, 15, 17) = 1$. ✓

**A keresett primitív pitagoraszi számhármasok:** **$(8, 15, 17)$** és **$(15, 112, 113)$**.
*(Megjegyzés: a $(9, 12, 15)$, $(15, 20, 25)$ és $(15, 36, 39)$ hármasokban is szerepel a $15$, de ezek nem primitívek, mert közös osztójuk van: $3$, $5$, illetve $3$.)*

::: elmelet
**Elméleti háttér — miért $u^2 - v^2,\; 2uv,\; u^2 + v^2$ a primitív pitagoraszi számhármasok paraméterezése?**

1. Egy primitív hármasban $a$ és $b$ nem lehet egyszerre páros (különben $2 \mid c$ is), és nem lehet egyszerre páratlan sem (különben $c^2 = a^2 + b^2 \equiv 1 + 1 = 2 \pmod 4$, ami lehetetlen!). Így az egyik páratlan ($a$), a másik páros ($b$).
2. Az $b^2 = c^2 - a^2 = (c - a)(c + a)$ egyenletet $4$-gyel osztva: $\left(\frac{b}{2}\right)^2 = \frac{c - a}{2} \cdot \frac{c + a}{2}$. Mivel $(a, c) = 1$ és mindkettő páratlan, a jobb oldal két tényezője **relatív prím**! Ha két relatív prím szám szorzata négyzetszám, akkor mindkettő önmagában is négyzetszám: $\frac{c + a}{2} = u^2$ és $\frac{c - a}{2} = v^2$, ahonnan pontosan $c = u^2 + v^2$, $a = u^2 - v^2$, $b = 2uv$ adódik!
3. Érdekesség a 2. esetből: ha $n \ge 3$ páratlan, az $u - v = 1$, $u + v = n$ választás mindig megadja az $(n,\; \frac{n^2-1}{2},\; \frac{n^2+1}{2})$ primitív hármast!
:::

---

## 15. feladat

Keressük meg az összes olyan derékszögű háromszöget, amelynek oldalhosszai egész számok, és a területének mérőszáma pontosan megegyezik a kerületének mérőszámával.

**Megoldás.**

Jelölje a derékszögű háromszög két befogóját $a$ és $b$, átfogóját pedig $c$ ($a, b, c \in \mathbb{Z}^+$). A szimmetria miatt feltehetjük, hogy $a \le b$.

A feladat feltétele ($T = K$) és a Pitagorasz-tétel alapján két egyenletünk van:
$$T = \frac{ab}{2} = a + b + c = K, \qquad \text{és} \qquad a^2 + b^2 = c^2.$$

### 1. A $c$ kiküszöbölése és az egyenlet szorzattá alakítása

Az első egyenletből szorozzunk be $2$-vel, és fejezzük ki $2c$-t:
$$ab = 2a + 2b + 2c \iff ab - 2(a + b) = 2c.$$
Emeljük négyzetre mindkét oldalt, és használjuk a $c^2 = a^2 + b^2$ Pitagorasz-tételt:
$$\big(ab - 2(a + b)\big)^2 = 4c^2 = 4(a^2 + b^2).$$
Fejtsük ki a bal oldalt:
$$a^2 b^2 - 4ab(a + b) + 4(a + b)^2 = 4a^2 + 4b^2,$$
$$a^2 b^2 - 4ab(a + b) + 4a^2 + 8ab + 4b^2 = 4a^2 + 4b^2.$$
Vonjuk ki mindkét oldalból $4a^2 + 4b^2$-et:
$$a^2 b^2 - 4ab(a + b) + 8ab = 0.$$
Mivel $a, b > 0$, biztosan $ab \neq 0$, így **oszthatunk $ab$-vel**:
$$ab - 4a - 4b + 8 = 0.$$
*(Geometriai gyorsút ugyanehez: a beírt kör sugara $r = \frac{T}{s} = \frac{2T}{K} = 2$, derékszögű háromszögben pedig $r = \frac{a + b - c}{2}$, amiből $c = a + b - 4$; ezt $a^2 + b^2 = (a + b - 4)^2$-be írva $2ab - 8a - 8b + 16 = 0 \implies ab - 4a - 4b + 8 = 0$!)*

Bontsuk szorzattá a bilineáris egyenletet ($ab - 4a - 4b + 16 = (a - 4)(b - 4)$):
$$(a - 4)(b - 4) = 16 - 8 = 8.$$

### 2. Az osztópárok vizsgálata

Mivel $a, b \ge 1$ egész számok és $a \le b$, ezért $a - 4$ és $b - 4$ olyan egész számok, amelyek szorzata $8$, továbbá:
$$-3 \le a - 4 \le b - 4.$$
- Ha mindkét tényező negatív volna, akkor $a - 4 \le -4$ vagy $b - 4 \le -4$? Nem: két negatív egész szorzata $8$ csak a $(-4)(-2)$ vagy $(-8)(-1)$ lehet, ezekben pedig a kisebbik tényező $-4$ vagy $-8$, ami ellentmond az $a - 4 \ge -3$ korlátnak! (Tehát nincs negatív osztópár.)
- A $8$ pozitív osztópárjai ($A \le B$, $AB = 8$):
  1. **$a - 4 = 1,\; b - 4 = 8 \implies a = 5,\; b = 12$:**
     Ekkor $c = \sqrt{5^2 + 12^2} = \sqrt{169} = 13$.
     *Ellenőrzés:* $T = \frac{5 \cdot 12}{2} = 30$, $K = 5 + 12 + 13 = 30$. ✓
  2. **$a - 4 = 2,\; b - 4 = 4 \implies a = 6,\; b = 8$:**
     Ekkor $c = \sqrt{6^2 + 8^2} = \sqrt{100} = 10$.
     *Ellenőrzés:* $T = \frac{6 \cdot 8}{2} = 24$, $K = 6 + 8 + 10 = 24$. ✓

**Pontosan két ilyen derékszögű háromszög létezik:** a **$(5, 12, 13)$** és a **$(6, 8, 10)$** oldalhosszúságú háromszögek.

::: elmelet
**Elméleti háttér — az $ab - ma - nb + c = 0$ diofantoszi egyenletek és a beírt kör.**

1. **A bilineáris trükk:** Az $ab - ma - nb + c = 0$ egyenlet mindig átírható $(a - n)(b - m) = mn - c$ alakra, amivel az egész megoldások megkeresése véges sok osztópár felsorolására redukálódik (Simon's Favorite Factoring Trick).
2. **Minden derékszögű háromszög beírt körének sugara egész:** Ha $a, b, c \in \mathbb{Z}^+$ pitagoraszi számhármas, akkor $(a + b - c)$ mindig páros (mert $a^2 + b^2 = c^2 \implies a + b - c \equiv a^2 + b^2 - c^2 = 0 \pmod 2$), tehát a beírt kör sugara, $r = \frac{a + b - c}{2}$ **mindig pozitív egész szám**! Ezzel a $T = K$ feltétel ekvivalens azzal, hogy $r = 2$ (az általános $T = k \cdot K \iff r = 2k$ feladatban ugyanígy $(a - 4k)(b - 4k) = 8k^2$ adódik!).
:::

---

## 16. feladat

Igazoljuk, hogy a Nagy Fermat-tétel bizonyításához elegendő belátni, hogy az $x^n + y^n = z^n$ egyenletnek nincs pozitív egész megoldása $n = 4$, valamint $n = p$ esetekben.

**Megoldás.**

*(Megjegyzés: a Nagy Fermat-tétel az $n \ge 3$ egész kitevőkre szól, a $p$ pedig tetszőleges **páratlan prímszámot** jelöl, hiszen $p = 2$-re a pitagoraszi számhármasok — pl. $3^2 + 4^2 = 5^2$ — végtelen sok pozitív egész megoldást adnak!)*

Tegyük fel, hogy már bebizonyítottuk:
- (A) az $X^4 + Y^4 = Z^4$ egyenletnek nincs pozitív egész megoldása, és
- (B) minden $p \ge 3$ páratlan prímszámra az $X^p + Y^p = Z^p$ egyenletnek sincs pozitív egész megoldása.

Mutassuk meg, hogy ebből következik a Nagy Fermat-tétel **minden** $n \ge 3$ egész számra!
Legyen $n \ge 3$ egy tetszőleges egész szám. Vizsgáljuk meg $n$ prímtényezős felbontását! Két eset lehetséges:

1. **1. eset: $n$-nek van legalább egy páratlan prímosztója.**
   Jelölje $p \ge 3$ az $n$ egy páratlan prímosztóját. Ekkor $n = p \cdot k$ valamely $k \in \mathbb{Z}^+$ pozitív egészre.
   Tegyük fel indirekt módon, hogy az $x^n + y^n = z^n$ egyenletnek létezik $(x, y, z) \in (\mathbb{Z}^+)^3$ pozitív egész megoldása. Ekkor a hatványozás $(a^{km}) = (a^k)^m$ szabályával írjuk át az egyenletet:
   $$(x^k)^p + (y^k)^p = (z^k)^p.$$
   Legyen $X = x^k$, $Y = y^k$, $Z = z^k$. Mivel $x, y, z \ge 1$ és $k \ge 1$, az $X, Y, Z$ számok szintén pozitív egészek, és kielégítik az $X^p + Y^p = Z^p$ egyenletet — ami **ellentmond** a (B) feltevésnek!

2. **2. eset: $n$-nek nincs páratlan prímosztója.**
   Mivel $n \ge 3 > 1$, a számelmélet alaptétele szerint $n$ egyetlen prímosztója a $2$ lehet, vagyis $n = 2^m$ kettőhatvány. Mivel $n \ge 3$, azért $m \ge 2$, tehát $4 \mid n$, azaz $n = 4 \cdot k$ valamely $k \in \mathbb{Z}^+$ pozitív egészre!
   Ha létezne $(x, y, z) \in (\mathbb{Z}^+)^3$ megoldás $x^n + y^n = z^n$-re, akkor:
   $$(x^k)^4 + (y^k)^4 = (z^k)^4,$$
   vagyis $(X, Y, Z) = (x^k, y^k, z^k) \in (\mathbb{Z}^+)^3$ pozitív egész megoldása lenne az $X^4 + Y^4 = Z^4$ egyenletnek — ami **ellentmond** az (A) feltevésnek!

Mivel minden $n \ge 3$ egész számra az 1. és a 2. eset valamelyike biztosan fennáll, egyik esetben sem létezhet pozitív egész megoldás. Tehát valóban elég az $n = 4$ és a $p \ge 3$ prím eseteket igazolni. $\blacksquare$

::: elmelet
**Elméleti háttér — a Fermat-tétel redukciójának története.**

1. **Miért kellett külön az $n = 4$ eset, miért nem elég csak $n = p$ (beleértve a $p = 2$-t)?**
   Mert $p = 2$-re $x^2 + y^2 = z^2$ **megoldható** ($3^2 + 4^2 = 5^2$), így az $n = 4 = 2 \cdot 2$ és általában a $2^m$ kitevők nem redukálhatók $n = 2$-re — ezért a „legkisebb rossz” páros kitevő a $4$!
2. **Történelmi megjegyzés:**
   - Az $n = 4$ esetet maga **Pierre de Fermat** bizonyította be az ún. **végtelen leszállás** módszerével (sőt, azt is igazolta, hogy $x^4 + y^4 = z^2$-nek sincs pozitív egész megoldása!).
   - Az $n = 3$-at Euler, az $n = 5$-öt Dirichlet és Legendre, az $n = 7$-et Lamé igazolta. A teljes tételt (az összes páratlan prímre) végül **Andrew Wiles** bizonyította be 1994–1995-ben az elliptikus görbék és moduláris formák elméletének segítségével!
:::

---

## 17. feladat

Oldjuk meg a következő szimultán kongruenciarendszert a kínai maradéktétel segítségével:
$$\begin{aligned}
x &\equiv 1 \pmod 4 \\
x &\equiv 2 \pmod 5 \\
x &\equiv 3 \pmod 7
\end{aligned}$$

**Megoldás.**

1. **A feltételek ellenőrzése:**
   A modulusok $m_1 = 4$, $m_2 = 5$, $m_3 = 7$ páronként relatív prímek: $(4, 5) = (4, 7) = (5, 7) = 1$. A kínai maradéktétel szerint tehát van megoldás, és az egyértelmű modulo:
   $$M = m_1 m_2 m_3 = 4 \cdot 5 \cdot 7 = 140.$$

2. **A segédmodulusok ($M_i = M / m_i$) és inverzeik ($M_i y_i \equiv 1 \pmod{m_i}$) kiszámítása:**
   - $M_1 = \frac{140}{4} = 35$:
     $$35 y_1 \equiv 1 \pmod 4 \iff 3 y_1 \equiv 1 \pmod 4 \iff -y_1 \equiv 1 \pmod 4 \implies \mathbf{y_1 = 3}$$
     *(ellenőrzés: $35 \cdot 3 = 105 = 26 \cdot 4 + 1 \equiv 1 \pmod 4$ ✓)*.
   - $M_2 = \frac{140}{5} = 28$:
     $$28 y_2 \equiv 1 \pmod 5 \iff 3 y_2 \equiv 1 \equiv 6 \pmod 5 \implies \mathbf{y_2 = 2}$$
     *(ellenőrzés: $28 \cdot 2 = 56 = 11 \cdot 5 + 1 \equiv 1 \pmod 5$ ✓)*.
   - $M_3 = \frac{140}{7} = 20$:
     $$20 y_3 \equiv 1 \pmod 7 \iff 6 y_3 \equiv 1 \pmod 7 \iff -y_3 \equiv 1 \pmod 7 \implies \mathbf{y_3 = 6}$$
     *(ellenőrzés: $20 \cdot 6 = 120 = 17 \cdot 7 + 1 \equiv 1 \pmod 7$ ✓)*.

3. **A megoldás összeállítása a CRT-formulával ($x_0 = \sum_{i=1}^3 c_i M_i y_i$):**
   Itt $c_1 = 1$, $c_2 = 2$, $c_3 = 3$:
   $$x_0 = 1 \cdot 35 \cdot 3 + 2 \cdot 28 \cdot 2 + 3 \cdot 20 \cdot 6 = 105 + 112 + 360 = 577.$$
   Redukáljuk $577$-et modulo $M = 140$:
   $$577 = 4 \cdot 140 + 17 \implies x \equiv \mathbf{17} \pmod{140}.$$

*Ellenőrzés:* $17 = 4\cdot 4 + 1 \equiv 1 \pmod 4$, $\;17 = 3\cdot 5 + 2 \equiv 2 \pmod 5$, $\;17 = 2\cdot 7 + 3 \equiv 3 \pmod 7$. ✓

**A rendszer megoldása:** **$x \equiv 17 \pmod{140}$** (azaz $x = 17 + 140t$, $t \in \mathbb{Z}$).

::: elmelet
**Elméleti háttér és bizonyítás — a kínai maradéktétel (CRT) konstrukciója.**

**Tétel:** *Ha $m_1, \dots, m_k \in \mathbb{N}^+$ páronként relatív prímek és $M = \prod_{i=1}^k m_i$, akkor az $x \equiv c_i \pmod{m_i}$ ($1 \le i \le k$) rendszer megoldása egyértelmű modulo $M$, és:*
$$x \equiv \sum_{i=1}^k c_i M_i y_i \pmod M, \qquad \text{ahol } M_i = \frac{M}{m_i} \text{ és } M_i y_i \equiv 1 \pmod{m_i}.$$
**Bizonyítás:**
1. *Létezés:* Mivel $m_i$ relatív prím minden más $m_j$-hez ($j \neq i$), relatív prím a szorzatukhoz, $M_i$-hez is, így létezik $y_i$ inverz mod $m_i$. Legyen $e_i = M_i y_i$. Ekkor egyrészt $e_i \equiv 1 \pmod{m_i}$, másrészt minden $j \neq i$-re $m_j \mid M_i \implies e_i \equiv 0 \pmod{m_j}$! Tehát $x_0 = \sum_{i=1}^k c_i e_i$ modulo $m_r$-ben $x_0 \equiv c_r \cdot 1 + \sum_{i \neq r} c_i \cdot 0 = c_r \pmod{m_r}$.
2. *Egyértelműség:* Ha $x$ és $x'$ is megoldás, akkor minden $i$-re $m_i \mid (x - x')$. Mivel az $m_i$-k páronként relatív prímek, szorzatuk is osztja: $M \mid (x - x')$, azaz $x \equiv x' \pmod M$. $\blacksquare$
:::

---

## 18. feladat

Keresd meg azt a legkisebb pozitív egész számot, amely 3-mal osztva 2-t, 5-tel osztva 3-at, 7-tel osztva pedig 2-t ad maradékul.

**Megoldás.**

Írjuk fel a feltételeket szimultán kongruenciarendszerként:
$$\begin{aligned}
x &\equiv 2 \pmod 3 \\
x &\equiv 3 \pmod 5 \\
x &\equiv 2 \pmod 7
\end{aligned}$$
A $3, 5, 7$ modulusok különböző prímek, így páronként relatív prímek; szorzatuk $M = 3 \cdot 5 \cdot 7 = 105$.

**1. módszer (a közös maradék összevonásával + behelyettesítéssel — a leggyorsabb!):**
Vegyük észre, hogy az első és a harmadik kongruencia jobb oldala **ugyanaz a $2$**!
Mivel $3 \mid (x - 2)$, $7 \mid (x - 2)$ és $(3, 7) = 1$, a két feltétel pontosan ekvivalens azzal, hogy $21 \mid (x - 2)$, azaz:
$$x \equiv 2 \pmod{21}.$$
Írjuk fel $x$-et ennek megfelelően: $x = 21k + 2$ ($k \in \mathbb{Z}$), és helyettesítsük be a maradék kongruenciába, $x \equiv 3 \pmod 5$-be:
$$21k + 2 \equiv 3 \pmod 5.$$
Mivel $21 \equiv 1 \pmod 5$:
$$k + 2 \equiv 3 \pmod 5 \implies k \equiv 1 \pmod 5.$$
Tehát $k = 5t + 1$ ($t \in \mathbb{Z}$), amiből:
$$x = 21(5t + 1) + 2 = 105t + 23 \iff x \equiv 23 \pmod{105}.$$

**2. módszer (standard CRT-formulával):**
- $M_1 = 35 \equiv 2 \pmod 3 \implies 2y_1 \equiv 1 \pmod 3 \implies y_1 = 2$.
- $M_2 = 21 \equiv 1 \pmod 5 \implies y_2 = 1$.
- $M_3 = 15 \equiv 1 \pmod 7 \implies y_3 = 1$.
$$x_0 = 2 \cdot 35 \cdot 2 + 3 \cdot 21 \cdot 1 + 2 \cdot 15 \cdot 1 = 140 + 63 + 30 = 233 = 2 \cdot 105 + 23 \equiv 23 \pmod{105}.$$

Mivel $23 \pmod{105}$ legkisebb pozitív reprezentánsa maga a **$23$** ($t = 0$), a keresett szám $23$.

*Ellenőrzés:* $23 = 7 \cdot 3 + 2$, $\;23 = 4 \cdot 5 + 3$, $\;23 = 3 \cdot 7 + 2$. ✓

**A legkisebb pozitív egész szám: $23$.**

::: elmelet
**Elméleti háttér — azonos maradékok és általános szimultán kongruenciák.**

1. **Azonos maradék összevonása:** Ha $x \equiv c \pmod{m_1}$ és $x \equiv c \pmod{m_2}$, akkor $(m_1, m_2) = 1$ nélkül is igaz, hogy ez pontosan ekvivalens az $x \equiv c \pmod{\operatorname{lkkt}(m_1, m_2)}$ egyetlen kongruenciával!
2. **Szun-ce történelmi feladata:** Ez pontosan az ókori kínai matematikus, Szun-ce (Kr. u. 3–5. század) híres *Szuan-csing* kézikönyvéből származó legelső, klasszikus feladata („vannak ismeretlen számú tárgyak; hármasával számolva 2 marad, ötösével 3 marad, hetesével 2 marad…”), amelyről a kínai maradéktétel a nevét kapta!
:::

---

## 19. feladat

Egy kalózhajón a legénység aranypénzeket zsákmányolt. Ha 11 egyenlő részre osztják a kincset, akkor 6 érme marad ki. Ha 13 egyenlő részre osztják, akkor 4 érme marad, ha pedig 17-re, akkor 12. Legalább hány aranypénzt zsákmányoltak?

**Megoldás.**

Jelölje $N \in \mathbb{Z}^+$ a zsákmányolt aranypénzek számát. A szöveg alapján az alábbi kongruenciarendszer áll fel:
$$\begin{aligned}
N &\equiv 6 \pmod{11} \\
N &\equiv 4 \pmod{13} \\
N &\equiv 12 \pmod{17}
\end{aligned}$$

1. **A közös modulus kiszámítása:**
   Mivel $11, 13, 17$ különböző prímszámok, páronként relatív prímek, szorzatuk:
   $$M = 11 \cdot 13 \cdot 17 = 143 \cdot 17 = 2431.$$

2. **Az $M_i = M/m_i$ értékek és inverzeik meghatározása:**
   - **$M_1 = 13 \cdot 17 = 221$:**
     Mivel $221 = 20 \cdot 11 + 1 \equiv 1 \pmod{11}$, az inverz azonnal:
     $$1 \cdot y_1 \equiv 1 \pmod{11} \implies \mathbf{y_1 = 1}.$$
   - **$M_2 = 11 \cdot 17 = 187$:**
     Mivel $187 = 14 \cdot 13 + 5 \equiv 5 \pmod{13}$, keressük az $5 y_2 \equiv 1 \pmod{13}$ megoldását ($5 \cdot 8 = 40 = 3 \cdot 13 + 1$):
     $$\mathbf{y_2 = 8}.$$
   - **$M_3 = 11 \cdot 13 = 143$:**
     Mivel $143 = 8 \cdot 17 + 7 \equiv 7 \pmod{17}$, keressük a $7 y_3 \equiv 1 \pmod{17}$ megoldását ($7 \cdot 5 = 35 = 2 \cdot 17 + 1$):
     $$\mathbf{y_3 = 5}.$$

3. **A megoldás összeállítása:**
   $$N_0 = 6 \cdot 221 \cdot 1 + 4 \cdot 187 \cdot 8 + 12 \cdot 143 \cdot 5 = 1326 + 5984 + 8580 = 15890.$$
   Osszuk el $15890$-et maradékosan $2431$-gyel ($6 \cdot 2431 = 14586$, és $15890 - 14586 = 1304$):
   $$N \equiv 1304 \pmod{2431}.$$
   *(Alternatív behelyettesítéses út ellenőrzésként: vegyük észre, hogy $N \equiv 6 \equiv -5 \pmod{11}$ és $N \equiv 12 \equiv -5 \pmod{17}$! Így a közös maradék miatt $N \equiv -5 \pmod{187}$, azaz $N = 187k - 5$! Ezt a másodikba helyettesítve: $5k - 5 \equiv 4 \pmod{13} \iff 5k \equiv 9 \equiv 35 \pmod{13} \implies k \equiv 7 \pmod{13}$! Tehát $N = 187 \cdot 7 - 5 = 1309 - 5 = 1304$!)*

*Ellenőrzés:*
- $1304 = 118 \cdot 11 + 6 \equiv 6 \pmod{11}$, ✓
- $1304 = 100 \cdot 13 + 4 \equiv 4 \pmod{13}$, ✓
- $1304 = 76 \cdot 17 + 12 \equiv 12 \pmod{17}$. ✓

Mivel $1 \le 1304 < 2431$, a legkisebb pozitív megoldás $1304$.

**Legalább $1304$ aranypénzt zsákmányoltak.**

::: elmelet
**Elméleti háttér — a negatív közös maradék észrevétele CRT-feladatoknál.**

Sok szöveges CRT-feladatban a maradékok látszólag különböznek ($6 \pmod{11}$ és $12 \pmod{17}$), ám ha **negatív maradékokra** váltunk ($6 - 11 = -5$ és $12 - 17 = -5$), kiderül, hogy a hiányzó érmék száma ($5$) megegyezik! Ilyenkor az $N + 5$ szám osztható $11$-gyel és $17$-tel is (tehát $187$-tel), amivel a három egyenletből álló rendszer **egyetlen lépésben** kétegyenletessé egyszerűsödik és fejben is ellenőrizhetővé válik.
:::

---

## 20. feladat

Oldjuk meg az $x^3 + x + 57 \equiv 0 \pmod{27}$ kongruenciát.

**Megoldás.**

A modulus prímhatvány: $27 = 3^3$. Az ilyen magasabb fokú prímhatvány-kongruenciákat lépésről lépésre, a prím növekvő hatványaira emelve ($\bmod\ 3 \to \bmod\ 9 \to \bmod\ 27$) oldjuk meg (**Hensel-felemelés**). Jelölje $f(x) = x^3 + x + 57$.

### 1. lépés: Megoldás modulo $3$
Ha $27 \mid f(x)$, akkor szükségszerűen $3 \mid f(x)$, tehát először az $f(x) \equiv 0 \pmod 3$ kongruenciát oldjuk meg.
Mivel $57 = 3 \cdot 19 \equiv 0 \pmod 3$, a kongruencia:
$$x^3 + x \equiv 0 \pmod 3.$$
Teszteljük a három maradékosztályt ($0, 1, 2$):
- $x = 0$: $0^3 + 0 = 0 \equiv 0 \pmod 3$ ✓
- $x = 1$: $1^3 + 1 = 2 \not\equiv 0 \pmod 3$ ✗
- $x = 2$: $2^3 + 2 = 10 \equiv 1 \not\equiv 0 \pmod 3$ ✗
*(Vagy kis Fermat-tétellel: $x^3 \equiv x \pmod 3 \implies 2x \equiv 0 \pmod 3 \implies x \equiv 0 \pmod 3$.)*

Tehát modulo $3$ egyetlen megoldás van: **$x \equiv 0 \pmod 3$**.

---

### 2. lépés: Felemelés modulo $3^2 = 9$-re
Mivel $x \equiv 0 \pmod 3$, a megoldás $x = 3t$ alakú ($t \in \mathbb{Z}$, és elég $t \in \{0, 1, 2\}$-t vizsgálni). Helyettesítsük be $x = 3t$-t az $f(x) \equiv 0 \pmod 9$ kongruenciába:
$$f(3t) = (3t)^3 + 3t + 57 = 27t^3 + 3t + 57.$$
Mivel $27t^3 \equiv 0 \pmod 9$ és $57 = 6 \cdot 9 + 3 \equiv 3 \pmod 9$:
$$3t + 3 \equiv 0 \pmod 9.$$
Osszuk el a kongruenciát **és a modulust is** $3$-mal ($\operatorname{lnko}(3, 9) = 3$):
$$t + 1 \equiv 0 \pmod 3 \implies t \equiv 2 \pmod 3.$$
Visszaírva $x = 3t$-be ($t = 2 + 3u$):
$$x = 3(2 + 3u) = 6 + 9u \implies \mathbf{x \equiv 6 \pmod 9}.$$
*(Ellenőrzés: $f(6) = 216 + 6 + 57 = 279 = 31 \cdot 9 \equiv 0 \pmod 9$. ✓)*

---

### 3. lépés: Felemelés modulo $3^3 = 27$-re
Mivel $x \equiv 6 \pmod 9$, írjuk fel $x = 6 + 9u$ alakban ($u \in \mathbb{Z}$), és helyettesítsük be az $f(x) \equiv 0 \pmod{27}$ kongruenciába:
$$f(6 + 9u) = (6 + 9u)^3 + (6 + 9u) + 57.$$
Fejtsük ki $(6 + 9u)^3$-at a binomiális tétellel modulo $27$:
$$(6 + 9u)^3 = 6^3 + 3 \cdot 6^2 \cdot (9u) + 3 \cdot 6 \cdot (9u)^2 + (9u)^3.$$
Figyeljük meg, hogy az utolsó három tag mind osztható $27$-tel (mert $3 \cdot 9 = 27$, illetve $9^2 = 81 = 3 \cdot 27$), és $6^3 = 216 = 8 \cdot 27 \equiv 0 \pmod{27}$!
Ezért $(6 + 9u)^3 \equiv 0 \pmod{27}$!
Így a teljes egyenlet modulo $27$:
$$0 + (6 + 9u) + 57 \equiv 0 \pmod{27} \iff 9u + 63 \equiv 0 \pmod{27}.$$
Mivel $63 = 2 \cdot 27 + 9 \equiv 9 \pmod{27}$:
$$9u + 9 \equiv 0 \pmod{27}.$$
Osszuk el a kongruenciát és a modulust is $9$-cel:
$$u + 1 \equiv 0 \pmod 3 \implies u \equiv 2 \pmod 3.$$
Visszaírva $x = 6 + 9u$-ba ($u = 2 + 3v$):
$$x = 6 + 9(2 + 3v) = 24 + 27v \implies \mathbf{x \equiv 24 \pmod{27}}.$$

*Ellenőrzés:* Mivel $24 \equiv -3 \pmod{27}$, számoljuk ki $f(-3)$-at:
$$f(-3) = (-3)^3 + (-3) + 57 = -27 - 3 + 57 = 27 \equiv 0 \pmod{27}. \quad \checkmark$$

**A kongruencia egyetlen megoldása modulo $27$:** **$x \equiv 24 \pmod{27}$** (vagyis $x \equiv -3 \pmod{27}$).

::: elmelet
**Elméleti háttér és bizonyítás — a Hensel-lemma (Newton-módszer a számelméletben).**

**Tétel (Hensel-lemma):** *Legyen $f \in \mathbb{Z}[x]$ egész együtthatós polinom, $p$ prím, $k \ge 1$, és tegyük fel, hogy $f(x_k) \equiv 0 \pmod{p^k}$.*
*Ha $x = x_k + t \cdot p^k$ alakban keresünk megoldást modulo $p^{k+1}$, akkor a Taylor-kifejtés szerint a $(t p^k)^2$ és magasabb hatványú tagok mind oszthatók $p^{2k}$-nal, és mivel $k \ge 1 \implies 2k \ge k + 1$, ezek **eltűnnek modulo $p^{k+1}$**! Így:*
$$f(x_k + t p^k) \equiv f(x_k) + t p^k f'(x_k) \pmod{p^{k+1}}.$$
Mivel $p^k \mid f(x_k)$, oszthatunk $p^k$-nal:
$$t \cdot f'(x_k) \equiv -\frac{f(x_k)}{p^k} \pmod p.$$
1. **Ha $f'(x_k) \not\equiv 0 \pmod p$** (mint itt: $f'(x) = 3x^2 + 1$, tehát $f'(x_k) \equiv 1 \not\equiv 0 \pmod 3$!), akkor $f'(x_k)$ invertálható modulo $p$, így $t \bmod p$ **egyértelműen** meghatározott: $x_k$ pontosan egy módon emelhető fel modulo $p^{k+1}$-re, majd $p^{k+2}$-re, és így tovább!
2. **Ha $f'(x_k) \equiv 0 \pmod p$:** ekkor ha $p^{k+1} \mid f(x_k)$, akkor mind a $p$ darab $t \in \{0, \dots, p-1\}$ megoldás (elágazás), ha pedig $p^{k+1} \nmid f(x_k)$, akkor $0$ megoldás (az ág elhal).
:::
