# Analízis 1 – 3. feladatlap – megoldások

### I. Mat. BSc Analízis 1 · 2026/27 első félév

> *Kézírásos megjegyzések a feladatlapon:*
> - **HF:** Teljes indukció: 23., 24., 25. feladat
> - *Lábjegyzet:* „3. héttől véget érnek a mézes hetek – szep 22 —”

Alapfogalmak és tételek a feladatsorhoz:
- **Függvény, injektivitás, szürjektivitás, bijekció:** Egy $f : A \to B$ leképezés **injektív**, ha $f(x_1) = f(x_2) \implies x_1 = x_2$; **szürjektív**, ha $f(A) = B$; **bijektív**, ha mindkettő. Ekkor létezik az $f^{-1} : B \to A$ inverz, amelyre $f^{-1} \circ f = \mathrm{id}_A$ és $f \circ f^{-1} = \mathrm{id}_B$.
- **Számosság és megszámlálhatóság:** Két halmaz azonos számosságú ($A \sim B$), ha van köztük bijekció. Egy halmaz **megszámlálhatóan végtelen**, ha $\sim \mathbb{N}$ (számossága $\aleph_0$). Véges sok, sőt megszámlálhatóan sok megszámlálható halmaz uniója is megszámlálható.
- **Teljes indukció és binomiális tétel:** $(a + b)^n = \sum_{k=0}^n \binom{n}{k} a^{n-k} b^k$. Exponenciális növekedés legyőzi a hatványt ($a^n \gg n^k$), míg $n!$ minden exponenciálisnál gyorsabban nő.
- **Az $e$ szám két sorozata:** $e_n = \left(1 + \frac{1}{n}\right)^n$ szigorúan nő, $d_n = \left(1 + \frac{1}{n}\right)^{n+1}$ szigorúan csökken, és $e_n < e < d_n$ minden $n \in \mathbb{N}$-re.

---

## 23. feladat

Bizonyítsuk be, hogy $1 + 2 + \dots + n = \frac{n(n+1)}{2}$, és $1^2 + 2^2 + \dots + n^2 = \frac{n(n+1)(2n+1)}{6}$.

**Megoldás.**

Mindkét összefüggést a természetes számok halmazán ($\mathbb{N} = \{1, 2, 3, \dots\}$) teljes indukcióval bizonyítjuk.

### 1. Az első formula: $S_1(n) = \sum_{k=1}^n k = \frac{n(n+1)}{2}$

- **Kezdőlépés ($n = 1$):**
  $$S_1(1) = 1, \qquad \frac{1 \cdot (1 + 1)}{2} = \frac{2}{2} = 1.$$
  Az állítás $n = 1$-re igaz.
- **Indukciós feltevés:**
  Tegyük fel, hogy az állítás igaz valamely $n \ge 1$ egészre:
  $$\sum_{k=1}^n k = \frac{n(n+1)}{2}.$$
- **Indukciós lépés ($n \to n + 1$):**
  Számítsuk ki az összeget $n + 1$-ig az utolsó tag leválasztásával és az indukciós feltevés behelyettesítésével:
  $$\sum_{k=1}^{n+1} k = \left(\sum_{k=1}^n k\right) + (n + 1) = \frac{n(n + 1)}{2} + (n + 1).$$
  Emeljük ki a közös $(n + 1)$ tényezőt:
  $$\sum_{k=1}^{n+1} k = (n + 1)\left(\frac{n}{2} + 1\right) = (n + 1)\cdot \frac{n + 2}{2} = \frac{(n + 1)\big((n + 1) + 1\big)}{2}.$$
  Ez pontosan a formula $n + 1$-re. A teljes indukció elve szerint az egyenlőség minden $n \in \mathbb{N}$-re fennáll.

---

### 2. A második formula: $S_2(n) = \sum_{k=1}^n k^2 = \frac{n(n+1)(2n+1)}{6}$

- **Kezdőlépés ($n = 1$):**
  $$S_2(1) = 1^2 = 1, \qquad \frac{1 \cdot (1 + 1) \cdot (2 \cdot 1 + 1)}{6} = \frac{1 \cdot 2 \cdot 3}{6} = 1.$$
  Az állítás $n = 1$-re igaz.
- **Indukciós feltevés:**
  Tegyük fel, hogy valamely $n \ge 1$-re
  $$\sum_{k=1}^n k^2 = \frac{n(n+1)(2n+1)}{6}.$$
- **Indukciós lépés ($n \to n + 1$):**
  Válasszuk le az $(n + 1)^2$ tagot, majd emeljük ki a közös $\frac{n + 1}{6}$ tényezőt:
  $$\begin{aligned}
  \sum_{k=1}^{n+1} k^2 &= \left(\sum_{k=1}^n k^2\right) + (n + 1)^2 = \frac{n(n + 1)(2n + 1)}{6} + (n + 1)^2 \\
  &= \frac{n + 1}{6} \big(n(2n + 1) + 6(n + 1)\big) = \frac{n + 1}{6} \left(2n^2 + 7n + 6\right).
  \end{aligned}$$
  Bontsuk szorzattá a zárójelben lévő másodfokú polinomot ($2n^2 + 7n + 6 = 2n^2 + 4n + 3n + 6 = 2n(n + 2) + 3(n + 2)$):
  $$2n^2 + 7n + 6 = (n + 2)(2n + 3) = \big((n + 1) + 1\big)\big(2(n + 1) + 1\big).$$
  Ezt visszahelyettesítve:
  $$\sum_{k=1}^{n+1} k^2 = \frac{(n + 1)\big((n + 1) + 1\big)\big(2(n + 1) + 1\big)}{6}.$$
  Ez pontosan a kívánt képlet $n + 1$-re. A teljes indukció elve alapján az állítás minden $n \in \mathbb{N}$-re igaz. $\blacksquare$

::: elmelet
**Elméleti háttér — honnan származnak a hatványösszeg-képletek?**

A teljes indukció igazolja a képleteket, de nem árulja el, hogyan találjuk meg őket. A levezetés két klasszikus módja:

**1. Teleszkopikus összegezés (bármely $p$-edik hatványösszegre működik):**
- Az $S_1(n)$-hez használjuk az $(k + 1)^2 - k^2 = 2k + 1$ azonosságot, és összegezzük $k = 1$-től $n$-ig:
  $$(n + 1)^2 - 1^2 = \sum_{k=1}^n \big((k + 1)^2 - k^2\big) = 2\sum_{k=1}^n k + \sum_{k=1}^n 1 = 2 S_1(n) + n \implies S_1(n) = \frac{n^2 + n}{2}.$$
- Az $S_2(n)$-hez a $(k + 1)^3 - k^3 = 3k^2 + 3k + 1$ azonosságot összegezzük:
  $$(n + 1)^3 - 1 = 3 S_2(n) + 3 S_1(n) + n \implies 3 S_2(n) = (n + 1)^3 - (n + 1) - \frac{3n(n+1)}{2} = \frac{n(n+1)(2n+1)}{2}.$$

**2. Gauss párosítási trükkje $S_1$-re:**
$2 S_1(n) = (1 + n) + (2 + (n - 1)) + \dots + (n + 1) = n(n + 1)$.
*(Érdekesség: a harmadik hatványok összege $S_3(n) = 1^3 + \dots + n^3 = \left(\frac{n(n+1)}{2}\right)^2 = S_1(n)^2$.)*
:::

---

## 24. feladat

Mutassuk meg, hogy $1{,}1^n > n^3$ ha $n$ elég nagy.

**Megoldás.**

**Explicit küszöb:** Minden $n > 1\,920\,000$ (azaz $n \ge 1\,920\,001$) egészre teljesül, hogy $1{,}1^n > n^3$.

### Részletes levezetés a binomiális tétellel

Írjuk fel az alapot $1{,}1 = 1 + 0{,}1 = 1 + \frac{1}{10}$ alakban! Bármely $n \ge 4$ egészre a binomiális tétel szerint:
$$1{,}1^n = (1 + 0{,}1)^n = \sum_{k=0}^n \binom{n}{k} (0{,}1)^k.$$
Mivel az összeg minden tagja pozitív, az egész összeg szigorúan nagyobb egyetlen belső tagjánál — válasszuk a $k = 4$-es tagot (azért a $4$-eset, mert az $n$-ben **negyedfokú**, így egy hatványfokkal gyorsabban nő a jobb oldali $n^3$-nál!):
$$1{,}1^n > \binom{n}{4} (0{,}1)^4 = \frac{n(n - 1)(n - 2)(n - 3)}{4!} \cdot \frac{1}{10^4} = \frac{n(n - 1)(n - 2)(n - 3)}{240\,000}.$$

Most becsüljük alulról a számláló tényezőit, feltéve, hogy $n \ge 6$:
- $n - 1 > \frac{n}{2}$ (mert $n > 2$),
- $n - 2 > \frac{n}{2}$ (mert $n > 4$),
- $n - 3 \ge \frac{n}{2}$ (mert $2n - 6 \ge n \iff n \ge 6$).

Összeszorozva ezen pozitív alsó becsléseket, minden $n \ge 6$-ra:
$$n(n - 1)(n - 2)(n - 3) > n \cdot \frac{n}{2} \cdot \frac{n}{2} \cdot \frac{n}{2} = \frac{n^4}{8}.$$
Behelyettesítve:
$$1{,}1^n > \frac{n^4}{8 \cdot 240\,000} = \frac{n^4}{1\,920\,000}.$$
Ebből látszik, hogy ha $n \ge 1\,920\,000$ (hiszen ekkor $n \ge 6$ is automatikusan teljesül, sőt szigorúan $\frac{n}{1\,920\,000} \ge 1$):
$$1{,}1^n > \frac{n}{1\,920\,000} \cdot n^3 \ge 1 \cdot n^3 = n^3.$$
Tehát $N_0 = 1\,920\,000$ (már $n \ge 1\,920\,000$-re is) biztosan jó küszöb. $\blacksquare$

*(Megjegyzés a legkisebb küszöbről: az $1{,}1^n > n^3 \iff n \ln(1{,}1) > 3 \ln n$ egyenlőtlenség valójában pontosan $n \ge 160$-tól teljesül véglegesen: $1{,}1^{159} \approx 3{,}814 \cdot 10^6 < 4\,019\,679 = 159^3$, míg $1{,}1^{160} \approx 4{,}196 \cdot 10^6 > 4\,096\,000 = 160^3$. Az analízisben a bizonyításhoz azonban bármely érvényes, könnyen igazolható küszöb elég.)*

::: elmelet
**Elméleti háttér és bizonyítás — az $\frac{n^k}{a^n} \to 0$ határérték általános tétele.**

**Tétel:** *Minden $a > 1$ valós számra és $k \in \mathbb{N}$ kitevőre $\lim_{n \to \infty} \frac{n^k}{a^n} = 0$.*

**Bizonyítás:** Írjuk fel $a = 1 + h$ alakban, ahol $h = a - 1 > 0$. Minden $n \ge 2(k + 1)$ egészre tartsuk meg a $(1 + h)^n$ binomiális kifejtéséből a $(k + 1)$-edik tagot:
$$a^n = (1 + h)^n > \binom{n}{k+1} h^{k+1} = \frac{n(n - 1)\cdots(n - k)}{(k + 1)!} h^{k+1}.$$
Mivel $n \ge 2k$, minden $j \in \{0, 1, \dots, k\}$ esetén $n - j \ge n - k \ge \frac{n}{2}$, így
$$a^n > \frac{(n/2)^{k+1}}{(k + 1)!} h^{k+1} = c_{a,k} \cdot n^{k+1}, \qquad \text{ahol } c_{a,k} = \frac{h^{k+1}}{2^{k+1}(k+1)!} > 0.$$
Ebből osztással minden $n \ge 2(k + 1)$-re:
$$0 < \frac{n^k}{a^n} < \frac{n^k}{c_{a,k}\, n^{k+1}} = \frac{1}{c_{a,k} \cdot n} \to 0.$$
A rendőrelv szerint $\lim_{n \to \infty} \frac{n^k}{a^n} = 0$. $\blacksquare$
:::

---

## 25. feladat

a) $\binom{n}{0} + \binom{n}{1} + \dots + \binom{n}{n} = ?$

b) $\binom{n}{0} - \binom{n}{1} + - \dots \pm \binom{n}{n} = ?$

**Megoldás.**

Mindkét összeget a **binomiális tételből** ($4.$ feladat) kapjuk meg alkalmas $a, b$ értékek behelyettesítésével:
$$(a + b)^n = \sum_{k=0}^n \binom{n}{k} a^{n-k} b^k.$$

### (a) $\sum_{k=0}^n \binom{n}{k} = 2^n$

Helyettesítsük be $a = 1$ és $b = 1$ értékeket:
$$(1 + 1)^n = \sum_{k=0}^n \binom{n}{k} 1^{n-k} 1^k = \sum_{k=0}^n \binom{n}{k}.$$
Mivel $1 + 1 = 2$, minden $n \ge 0$ egészre:
$$\binom{n}{0} + \binom{n}{1} + \dots + \binom{n}{n} = \mathbf{2^n}.$$
*(Kombinatorikus jelentés: Egy $n$-elemű halmaz $k$-elemű részhalmazainak száma $\binom{n}{k}$, így az összeg a halmaz összes részhalmazának számát, a hatványhalmaz $2^n$ elemszámát adja meg.)*

### (b) $\sum_{k=0}^n (-1)^k \binom{n}{k} = 0$ ($n \ge 1$)

Helyettesítsük be $a = 1$ és $b = -1$ értékeket ($n \ge 1$ esetén):
$$(1 + (-1))^n = \sum_{k=0}^n \binom{n}{k} 1^{n-k} (-1)^k = \binom{n}{0} - \binom{n}{1} + \binom{n}{2} - \dots + (-1)^n \binom{n}{n}.$$
Mivel $1 + (-1) = 0$ és $n \ge 1$-re $0^n = 0$:
$$\binom{n}{0} - \binom{n}{1} + \dots + (-1)^n \binom{n}{n} = \mathbf{0} \qquad (n \ge 1).$$
*(Vigyázat: $n = 0$ esetén az összeg egyetlen tagból áll: $\binom{0}{0} = 1 \neq 0$!)*

*Kombinatorikus jelentés:* A pozitív és negatív tagokat két oldalra rendezve $\sum_{k \text{ páros}} \binom{n}{k} = \sum_{k \text{ páratlan}} \binom{n}{k} = 2^{n-1}$, vagyis egy nemüres véges halmaznak pontosan ugyanannyi páros és páratlan elemszámú részhalmaza van. (Közvetlen bijekció: rögzítsünk egy $x_0$ elemet; a $S \mapsto S \triangle \{x_0\}$ szimmetrikus differencia párosítja a páros és a páratlan részhalmazokat!) $\blacksquare$

::: elmelet
**Elméleti háttér — a generátorpolinom módszere.**

Tekintsük a $P(x) = (1 + x)^n = \sum_{k=0}^n \binom{n}{k} x^k$ polinomot! Az $x$ változóba különböző értékeket helyettesítve (vagy $P$-t deriválva/integrálva) egész sorozat binomiális összegképletet nyerünk egyszerre:
- $x = 1 \implies \sum_{k=0}^n \binom{n}{k} = 2^n$;
- $x = -1 \implies \sum_{k=0}^n (-1)^k \binom{n}{k} = 0$ ($n \ge 1$);
- $x = 2 \implies \sum_{k=0}^n 2^k \binom{n}{k} = 3^n$;
- Deriválva ($P'(x) = n(1 + x)^{n-1} = \sum_{k=1}^n k \binom{n}{k} x^{k-1}$), majd $x = 1$-et írva: $\sum_{k=1}^n k \binom{n}{k} = n \cdot 2^{n-1}$.
:::

---

## 26. feladat

Legyenek $f : A \to B$, $g : B \to A$. Mutassuk meg, hogy $g = f^{-1}$ akkor és csak akkor, ha

I. $g \circ f = \mathrm{id}_A$, és II. $f \circ g = \mathrm{id}_B$.

Előadáson szerepelt, hogy I. $\not\Rightarrow$ II. Adjunk példát arra, hogy II. $\not\Rightarrow$ I.

**Megoldás.**

*(Emlékeztető: Az $f : A \to B$ leképezés akkor invertálható, ha bijektív [injektív és szürjektív]; ekkor $f^{-1} : B \to A$ az a függvény, amelyre $f^{-1}(b) = a \iff f(a) = b$.)*

### 1. Az ekvivalencia bizonyítása: $g = f^{-1} \iff \text{(I. } g \circ f = \mathrm{id}_A \text{ és II. } f \circ g = \mathrm{id}_B\text{)}$

- **($\implies$) Tegyük fel, hogy $f$ bijektív és $g = f^{-1}$:**
  - *I. igazolása:* Legyen $a \in A$ tetszőleges, és jelölje $b = f(a) \in B$. Az inverz definíciója szerint $f^{-1}(b) = a$, vagyis
    $$(g \circ f)(a) = g(f(a)) = f^{-1}(b) = a = \mathrm{id}_A(a).$$
    Mivel ez minden $a \in A$-ra igaz, $g \circ f = \mathrm{id}_A$.
  - *II. igazolása:* Legyen $b \in B$ tetszőleges, és jelölje $a = g(b) = f^{-1}(b) \in A$. Az inverz definíciója szerint ekkor $f(a) = b$, vagyis
    $$(f \circ g)(b) = f(g(b)) = f(a) = b = \mathrm{id}_B(b).$$
    Mivel ez minden $b \in B$-re igaz, $f \circ g = \mathrm{id}_B$.

- **($\impliedby$) Tegyük fel, hogy egyszerre teljesül I. ($g \circ f = \mathrm{id}_A$) és II. ($f \circ g = \mathrm{id}_B$):**
  1. *$f$ injektív:* Legyenek $a_1, a_2 \in A$ olyanok, hogy $f(a_1) = f(a_2)$. Alkalmazzuk mindkét oldalra $g$-t, és használjuk az I. feltételt:
     $$f(a_1) = f(a_2) \implies g(f(a_1)) = g(f(a_2)) \implies \mathrm{id}_A(a_1) = \mathrm{id}_A(a_2) \implies a_1 = a_2.$$
     Tehát $f$ injektív.
  2. *$f$ szürjektív:* Legyen $b \in B$ tetszőleges. Válasszuk az $a = g(b) \in A$ elemet! A II. feltétel szerint:
     $$f(a) = f(g(b)) = (f \circ g)(b) = \mathrm{id}_B(b) = b.$$
     Tehát minden $b \in B$-nek van ősképe $A$-ban, vagyis $f$ szürjektív.
  3. *$g = f^{-1}$:* Mivel $f$ injektív és szürjektív, $f$ **bijektív**, így létezik $f^{-1} : B \to A$. Tetszőleges $b \in B$-re az $f(a) = b$ egyenletet (a 2. pont szerint) az $a = g(b)$ elem elégíti ki, azaz $g(b) = f^{-1}(b)$ minden $b \in B$-re, tehát $g = f^{-1}$.

### 2. Példa arra, hogy II. $\not\Rightarrow$ I.

Olyan $f : A \to B$ és $g : B \to A$ függvényeket keresünk, amelyekre $f \circ g = \mathrm{id}_B$, de $g \circ f \neq \mathrm{id}_A$. (Mint az előző bizonyításból látszik, a II. feltételből $f$ szürjektivitása és $g$ injektivitása már következik; ahhoz, hogy I. ne teljesüljön, $f$ nem lehet injektív — ez csak végtelen halmazon lehetséges!)

Legyen $A = B = \mathbb{N} = \{1, 2, 3, \dots\}$, és definiáljuk:
$$g(n) = n + 1 \quad (\forall n \in \mathbb{N}), \qquad f(n) = \begin{cases} n - 1, & \text{ha } n \ge 2, \\ 1, & \text{ha } n = 1. \end{cases}$$

- **A II. feltétel ($f \circ g = \mathrm{id}_{\mathbb{N}}$) teljesül:** Minden $n \in \mathbb{N}$-re $g(n) = n + 1 \ge 2$, ezért
  $$(f \circ g)(n) = f(n + 1) = (n + 1) - 1 = n = \mathrm{id}_{\mathbb{N}}(n).$$
- **Az I. feltétel ($g \circ f = \mathrm{id}_{\mathbb{N}}$) NEM teljesül:** Vegyük $n = 1$-et (ahol $f(1) = f(2) = 1$, tehát $f$ nem injektív):
  $$(g \circ f)(1) = g(f(1)) = g(1) = 1 + 1 = 2 \neq 1 = \mathrm{id}_{\mathbb{N}}(1).$$

*(Megjegyzés: ugyanez a pár szerepcserével — azaz $f' = g$ és $g' = f$ választással — pontosan az előadáson látott I. $\not\Rightarrow$ II. ellenpéldát adja!)* $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — balinverz, jobbinverz és a véges halmazok különlegessége.**

**1. Bal- és jobbinverz jellemzése ($A \neq \emptyset$ esetén):**
- $g : B \to A$ **balinverze** $f$-nek, ha $g \circ f = \mathrm{id}_A$. Létezése $\iff f$ **injektív**. (*Bizonyítás:* Ha $f$ injektív, minden $b \in f(A)$-hoz egyértelmű az őskép, minden $b \in B \setminus f(A)$-t pedig küldjük egy rögzített $a_0 \in A$-ba.)
- $g : B \to A$ **jobbinverze** $f$-nek, ha $f \circ g = \mathrm{id}_B$. Létezése $\iff f$ **szürjektív**. (*Bizonyítás:* A kiválasztási axiómával minden $b \in B$-hez választunk egy $a_b \in A$ ősképet, és $g(b) = a_b$.)

**2. Miért elég csak az egyik egyenlőség véges halmazoknál?**
Ha $A$ és $B$ véges halmazok és $|A| = |B|$ (például $A = B$), akkor a skatulya-elv miatt egy $f : A \to A$ leképezésre az injektivitás és a szürjektivitás ekvivalens! Ezért ekkor már egyetlen egyenlet ($g \circ f = \mathrm{id}_A$, például a mátrixoknál $BA = I_n \implies AB = I_n$) is garantálja a kétoldali invertálhatóságot. Végtelen halmazokon ez az ekvivalencia megszűnik (Dedekind-féle végtelen jellemzés).
:::

---

## 27. feladat

Mutassuk meg, hogy $n! > n^{\frac{n}{2}}$ ha $n$ elegendően nagy.

**Megoldás.**

**Explicit küszöb:** Minden $n \ge 3$ egész számra teljesül, hogy $n! > n^{n/2}$ (tehát $n > N_0$ alakban $N_0 = 2$ választható).

### Részletes levezetés

Mivel mindkét oldal pozitív, az $n! > n^{n/2}$ egyenlőtlenség pontosan akkor teljesül, ha a négyzetükre is fennáll:
$$(n!)^2 > \left(n^{n/2}\right)^2 = n^n.$$

Írjuk fel $(n!)^2$-et úgy, hogy az első szorzatban növekvő, a másodikban csökkenő sorrendben szerepelnek az $1, 2, \dots, n$ tényezők, majd párosítsuk a megfelelő pozíciókon álló tényezőket:
$$(n!)^2 = (1 \cdot 2 \cdot 3 \cdots n) \cdot \big(n \cdot (n - 1) \cdot (n - 2) \cdots 1\big) = \prod_{k=1}^{n} k(n + 1 - k).$$

Vizsgáljuk meg a $k$-adik tényezőt ($1 \le k \le n$), és hasonlítsuk össze $n$-nel! Számítsuk ki a különbségüket és alakítsuk szorzattá:
$$k(n + 1 - k) - n = kn + k - k^2 - n = n(k - 1) - k(k - 1) = (k - 1)(n - k).$$
Mivel $1 \le k \le n$, azért $k - 1 \ge 0$ és $n - k \ge 0$, így:
- minden $k \in \{1, 2, \dots, n\}$-re $(k - 1)(n - k) \ge 0 \implies k(n + 1 - k) \ge n$;
- a szélső indexekre ($k = 1$ és $k = n$) egyenlőség áll: $1 \cdot n = n$ és $n \cdot 1 = n$;
- minden **belső** indexre ($1 < k < n$) azonban mindkét zárójel szigorúan pozitív ($k - 1 \ge 1$ és $n - k \ge 1$), így szigorú egyenlőtlenség áll fenn:
  $$k(n + 1 - k) > n \qquad (\forall\, 2 \le k \le n - 1).$$

Ha $n \ge 3$, akkor létezik legalább egy belső tényező ($k = 2$), tehát a szorzatban legalább egy tényező szigorúan nagyobb $n$-nél, a többi pedig $\ge n$:
$$(n!)^2 = \underbrace{1 \cdot n}_{= n} \cdot \left(\prod_{k=2}^{n-1} k(n + 1 - k)\right) \cdot \underbrace{n \cdot 1}_{= n} > n \cdot \left(\prod_{k=2}^{n-1} n\right) \cdot n = n^n.$$
Mindkét oldalból pozitív négyzetgyököt vonva:
$$n! > \sqrt{n^n} = n^{n/2} \qquad (\forall n \ge 3).$$

*Kis értékek ellenőrzése:*
- $n = 1$: $1! = 1 = 1^{1/2}$ (egyenlőség).
- $n = 2$: $2! = 2 = 2^{2/2}$ (egyenlőség).
- $n = 3$: $3! = 6 > 3\sqrt{3} \approx 5{,}196$ (szigorúan teljesül!). $\blacksquare$

::: elmelet
**Elméleti háttér — az $n!$ nagyságrendje logaritmikus skálán és kapcsolat a számtani–mértani egyenlőtlenséggel.**

**1. Miért működött a $k(n + 1 - k) \ge n$ becslés?**
A $k \mapsto k(n + 1 - k)$ függvény egy lefelé nyíló parabola, amely $k$-ban szimmetrikus az $\frac{n+1}{2}$-re: a minimumát egy zárt intervallum két végpontján ($k = 1$ és $k = n$, értéke $n$) veszi fel, a közepén pedig $\left(\frac{n+1}{2}\right)^2$-ig emelkedik! Érdekes összevetni a 16. b) feladattal: pontosan ugyanaz a $k(n + 1 - k)$ szorzat adott *felső* becslést ($\le \left(\frac{n+1}{2}\right)^2$, a parabola tetejével) és *alsó* becslést ($\ge n$, a parabola aljával), így minden $n \ge 3$-ra:
$$n^{n/2} < n! < \left(\frac{n + 1}{2}\right)^n.$$

**2. Logaritmikus skála ($\Theta(n \ln n)$):**
A két egyenlőtlenség logaritmusát véve ($n \ge 3$):
$$\frac{1}{2} n \ln n < \ln(n!) < n \ln\left(\frac{n + 1}{2}\right) < n \ln n.$$
Ez a számítástechnikában is alapvető tény (például összehasonlításos rendezések alsó korlátjánál): $\log_2(n!) = \Theta(n \log_2 n)$. (A pontos Stirling-aszimptotika szerint $n! \sim \sqrt{2\pi n}\left(\frac{n}{e}\right)^n$, tehát valójában $n!$ közel áll $n^n$-hez egy $e^{-n}$ exponenciális faktor erejéig.)
:::

---

## 28. feladat

Egy végtelen szállodában a szobák a természetes számokkal, $1, 2, 3, \dots, n, \dots$ vannak számozva.

a) Telt ház van, de érkezik egy új vendég. El tudja-e őt a portás helyezni?

b) Telt ház van és leég a szomszéd szintén vendégekkel tele levő végtelen szálloda. Elhelyezhetők-e annak a vendégei is a mi végtelen szállodánkban?

c) Telt ház van és leég a szomszédos szintén vendégekkel tele levő végtelen emeletes emeletenként végtelen szálloda. Elhelyezhetők-e annak a vendégei is a mi végtelen szállodánkban?

**Megoldás.**

A feladat David Hilbert híres „Végtelen Szálloda” (*Hilbert's Grand Hotel*) gondolatkísérlete. Mindhárom esetben **igen** a válasz: minden vendég elhelyezhető úgy, hogy egy szobában pontosan egy vendég lakik.

### (a) Egy új vendég elhelyezése ($\aleph_0 + 1 = \aleph_0$)

**Igen, el tudja helyezni.**
- *Utasítás:* Minden jelenlegi vendég az $n$-edik szobából költözzön át az $(n + 1)$-edik szobába ($n \mapsto n + 1$, minden $n \in \mathbb{N}$-re).
- *Miért működik?*
  1. Két különböző vendég ($n_1 \neq n_2$) különböző új szobába kerül ($n_1 + 1 \neq n_2 + 1$), tehát a hozzárendelés injektív.
  2. Minden régi vendég új szobája $\ge 2$, ezért az **$1$-es számú szoba üresen marad**.
- Az újonnan érkezett vendéget elhelyezzük az $1$-es szobába. *(Matematikailag: az $f : \{0\} \cup \mathbb{N} \to \mathbb{N}$, $f(n) = n + 1$ leképezés bijekció.)*

### (b) Egy másik végtelen szálloda vendégeinek elhelyezése ($\aleph_0 + \aleph_0 = \aleph_0$)

**Igen, elhelyezhetők.**
- *Utasítás:*
  1. A mi szállodánk $n$-edik szobájában lakó vendége költözzön át a **$2n$-edik** (páros) szobába ($1 \to 2,\ 2 \to 4,\ 3 \to 6,\ \dots$).
  2. Ezzel az összes páratlan sorszámú szoba ($1, 3, 5, \dots, 2k - 1, \dots$) felszabadul.
  3. A leégett szomszédos szálloda $k$-adik szobájából érkező vendéget helyezzük el a **$(2k - 1)$-edik** szobába ($1 \to 1,\ 2 \to 3,\ 3 \to 5,\ \dots$).
- *Miért működik?* A két képhalmaz (a páros, illetve a páratlan pozitív egészek halmaza) **diszjunkt**, egyesítésük pontosan $\mathbb{N}$, és mindkét hozzárendelés szigorúan növekvő (így injektív). Tehát pontosan egy-egy vendég kerül minden szobába.

### (c) Végtelen emeletes, emeletenként végtelen szálloda vendégeinek elhelyezése ($\aleph_0 \cdot \aleph_0 = \aleph_0$)

**Igen, elhelyezhetők.**
Jelölje a mi szállodánk eredeti vendégeit a „$0$-adik emelet” lakói: $v_{0, k}$ ($k \in \mathbb{N}$), a leégett szálloda $m$-edik emeletének ($m \in \mathbb{N}$) $k$-adik szobájából érkező vendégét pedig $v_{m, k}$ ($k \in \mathbb{N}$). Az összes vendéget tehát az $(m, k) \in \mathbb{N}_0 \times \mathbb{N}$ párok indexelik.

- **1. módszer (Prímhatványokkal — könnyen ellenőrizhető injekció):**
  Költöztessük a mi vendégeinket ($m = 0$) a $2^k$-adik szobákba, a szomszéd szálloda $m$-edik emeletének $k$-adik vendégét pedig a $p_{m+1}^k$-adik szobába, ahol $p_1 = 2, p_2 = 3, p_3 = 5, p_4 = 7, \dots$ a prímszámok sorozata:
  $$v_{m, k} \longmapsto p_{m+1}^k \qquad (m \ge 0,\ k \ge 1).$$
  A számelmélet alaptétele szerint ha $p_i^k = p_j^l$ ($k, l \ge 1$), akkor $p_i = p_j$ (tehát $i = j$) és $k = l$. Így soha két vendég nem kerül azonos szobába! *(Maradnak ugyan üres szobák, pl. a $6$-os vagy a $10$-es, ami nem baj — a feladat csak elhelyezést kér; ha minden szobát ki akarnánk tölteni, a Cantor–Bernstein-tétel vagy a 2. módszer pontos bijekciót ad.)*

- **2. módszer (Pontos bijekció, nincs üres szoba):**
  Minden pozitív egész egyértelműen felírható egy $2$-hatvány és egy páratlan pozitív egész szorzataként, ezért az
  $$v_{m, k} \longmapsto 2^m (2k - 1) \qquad (m \ge 0,\ k \ge 1)$$
  hozzárendelés **bijekció** az összes vendég és $\mathbb{N}$ között! *(Ugyanígy Cantor átlós felsorolásával is megadható: $(m, k) \mapsto \frac{(m + k - 1)(m + k)}{2} + k$.)* $\blacksquare$

::: elmelet
**Elméleti háttér — végtelen halmazok számossága és a megszámlálhatóság tulajdonságai.**

**1. A véges és a végtelen alapvető különbsége (Dedekind-definíció):**
Egy véges halmaz sohasem lehet azonos számosságú egy valódi részhalmazával (skatulya-elv). Ezzel szemben az (a) rész pontosan azt mutatja, hogy egy végtelen halmaznál lehetséges $\mathbb{N} \sim \mathbb{N} \setminus \{1\}$: *egy halmaz pontosan akkor végtelen, ha létezik bijekció közte és egy valódi részhalmaza között.*

**2. Megszámlálható unió tétele:**
A (c) rész legfontosabb analízisbeli következménye: *megszámlálhatóan sok megszámlálható halmaz uniója is megszámlálható.*
Ennek segítségével látjuk be, hogy:
- $\mathbb{Q}$ megszámlálható ($\mathbb{Q} = \bigcup_{q \in \mathbb{N}} \{p/q : p \in \mathbb{Z}\}$),
- minden racionális együtthatós polinom gyökeinek halmaza (az algebrai számok halmaza) megszámlálható.
*(Ezzel szemben a hotelben nem lehetne elhelyezni pl. $\mathbb{R}$ összes pontját: Cantor tétele szerint $\mathbb{R}$ számossága $\mathfrak{c} = 2^{\aleph_0} > \aleph_0$, tehát nem megszámlálható.)*
:::

---

## 29. feladat

Legfeljebb mekkora lehet $xy$, ha $x, y \ge 0$ és a) $x + y = 10$; b) $2x + 3y = 10$?

**Megoldás.**

### (a) $x, y \ge 0$ és $x + y = 10$

Alkalmazzuk a kétváltozós számtani–mértani közép közötti egyenlőtlenséget a nemnegatív $x, y$ számokra:
$$\sqrt{xy} \le \frac{x + y}{2} = \frac{10}{2} = 5.$$
Mivel mindkét oldal nemnegatív, négyzetre emelve:
$$xy \le 5^2 = 25.$$
Egyenlőség pontosan akkor áll fenn, ha $x = y$. A $x + y = 10$ feltétellel ez az $x = y = 5$ pontban teljesül, ekkor valóban $xy = 5 \cdot 5 = 25$.
**A maximális érték $25$** ($x = 5, y = 5$-nél).

### (b) $x, y \ge 0$ és $2x + 3y = 10$

Itt az $x + y$ helyett a **súlyozott** $2x + 3y = 10$ összeg állandó! Alakítsuk át az $xy$ szorzatot úgy, hogy a $2x$ és $3y$ tényezők szorzataként jelenjen meg:
$$xy = \frac{1}{2 \cdot 3} (2x) \cdot (3y) = \frac{1}{6} (2x)(3y).$$
Mivel $x, y \ge 0$, ezért $2x \ge 0$ és $3y \ge 0$. Alkalmazzuk rájuk a számtani–mértani közép egyenlőtlenségét:
$$\sqrt{(2x)(3y)} \le \frac{2x + 3y}{2} = \frac{10}{2} = 5.$$
Négyzetre emelve mindkét oldalt:
$$(2x)(3y) \le 25 \implies xy = \frac{(2x)(3y)}{6} \le \frac{25}{6}.$$
Egyenlőség pontosan akkor áll fenn, ha a két közepelt mennyiség egyenlő:
$$2x = 3y.$$
Mivel összegük $2x + 3y = 10$, mindkét tag az összeg fele: $2x = 5$ és $3y = 5$, vagyis
$$x = \frac{5}{2}, \qquad y = \frac{5}{3}.$$
*Ellenőrzés:* $x, y \ge 0$, $2\cdot\frac{5}{2} + 3\cdot\frac{5}{3} = 5 + 5 = 10$, és $xy = \frac{5}{2} \cdot \frac{5}{3} = \frac{25}{6}$.
**A maximális érték $\frac{25}{6}$** ($x = \frac{5}{2}, y = \frac{5}{3}$-nél). $\blacksquare$

::: elmelet
**Elméleti háttér — miért hibás a naiv szimmetria a súlyozott esetben?**

**1. Súlyozott optimalizálás:**
Gyakori hiba a (b) részben, hogy $x = y$-t feltételezve $5x = 10 \implies x = y = 2$, ami csak $xy = 4 = \frac{24}{6} < \frac{25}{6}$ értéket ad! A szimmetria nem az eredeti $x, y$ változókra, hanem az összeadandó **$ax$ és $by$ tagokra** vonatkozik: ha $ax + by = C$ ($a, b, C > 0$, $x, y \ge 0$), akkor
$$xy = \frac{1}{ab}(ax)(by) \le \frac{1}{ab}\left(\frac{ax + by}{2}\right)^2 = \frac{C^2}{4ab},$$
és a maximum ott van, ahol $ax = by = \frac{C}{2}$.

**2. Ellenőrzés teljes négyzetté alakítással (egyváltozóssá redukálva):**
A (b) feltételből $y = \frac{10 - 2x}{3}$, tehát $xy = x \cdot \frac{10 - 2x}{3} = -\frac{2}{3}\left(x^2 - 5x\right) = -\frac{2}{3}\left(x - \frac{5}{2}\right)^2 + \frac{25}{6} \le \frac{25}{6}$. A lefelé nyíló parabola csúcsa pontosan $x = \frac{5}{2}$-nél van!
:::

---

## 30. feladat

A következő függvényekről bizonyítsuk be, hogy a megadott $H$-halmazon injektívek:

a) $f(x) = 3x - 7$, $H = \mathbb{R}$;

b) $f(x) = x^2 + 3x - 6$, $H = [-3/2, \infty)$;

c) $f(x) = \frac{x}{x+1}$, $H = (-1, 1)$.

Határozzuk meg, a fenti esetekben az $F : H \to f(H)$ bijekció inverzét!

**Megoldás.**

Egy $f$ függvény akkor **injektív** a $H$ halmazon, ha minden $x_1, x_2 \in H$-ra $f(x_1) = f(x_2) \implies x_1 = x_2$ (vagy ha $f$ szigorúan monoton $H$-n). Az $F : H \to f(H)$ megszorítás definíció szerint szürjektív az $f(H)$ képhalmazra, így injektivitás esetén **bijektív**, tehát létezik az $F^{-1} : f(H) \to H$ inverz függvény.

### (a) $f(x) = 3x - 7$, $H = \mathbb{R}$

1. **Injektivitás:** Legyenek $x_1, x_2 \in \mathbb{R}$, és tegyük fel, hogy $f(x_1) = f(x_2)$:
   $$3x_1 - 7 = 3x_2 - 7 \implies 3x_1 = 3x_2 \implies x_1 = x_2.$$
   (Másrészt $x_1 < x_2 \implies 3x_1 - 7 < 3x_2 - 7$, azaz szigorúan monoton nő.) Tehát $f$ injektív $\mathbb{R}$-en.
2. **Értékkészlet ($f(H)$):** Tetszőleges $y \in \mathbb{R}$-hez az $y = 3x - 7$ egyenletnek van valós megoldása ($x = \frac{y + 7}{3} \in \mathbb{R}$), így $f(\mathbb{R}) = \mathbb{R}$.
3. **Inverz:**
   $$F^{-1} : \mathbb{R} \to \mathbb{R}, \qquad F^{-1}(y) = \frac{y + 7}{3}.$$

### (b) $f(x) = x^2 + 3x - 6$, $H = \left[-\frac{3}{2}, +\infty\right)$

1. **Teljes négyzetté alakítás:**
   $$f(x) = \left(x + \frac{3}{2}\right)^2 - \frac{9}{4} - 6 = \left(x + \frac{3}{2}\right)^2 - \frac{33}{4}.$$
2. **Injektivitás:** Legyenek $x_1, x_2 \in \left[-\frac{3}{2}, +\infty\right)$ olyanok, hogy $f(x_1) = f(x_2)$:
   $$\left(x_1 + \frac{3}{2}\right)^2 - \frac{33}{4} = \left(x_2 + \frac{3}{2}\right)^2 - \frac{33}{4} \iff \left(x_1 + \frac{3}{2}\right)^2 = \left(x_2 + \frac{3}{2}\right)^2.$$
   Mivel $x_1, x_2 \ge -\frac{3}{2}$, azért $x_1 + \frac{3}{2} \ge 0$ és $x_2 + \frac{3}{2} \ge 0$. Két nemnegatív szám négyzete pontosan akkor egyenlő, ha maguk a számok egyenlők ($u^2 = v^2 \iff (u - v)(u + v) = 0$; ha $u, v \ge 0$ és $u + v = 0$, akkor $u = v = 0$), tehát:
   $$x_1 + \frac{3}{2} = x_2 + \frac{3}{2} \implies x_1 = x_2.$$
   Így $f$ injektív a $H$ halmazon. *(Sőt $u \mapsto u^2$ szigorúan nő $[0, +\infty)$-en, így $f$ szigorúan nő $H$-n.)*
3. **Értékkészlet ($f(H)$):** Ahogy $x$ befutja a $\left[-\frac{3}{2}, +\infty\right)$ intervallumot, az $x + \frac{3}{2}$ mennyiség a $[0, +\infty)$ halmazt futja be, négyzete szintén $[0, +\infty)$-et, tehát:
   $$f(H) = \left[-\frac{33}{4}, +\infty\right).$$
4. **Inverz:** Legyen $y \in \left[-\frac{33}{4}, +\infty\right)$. Oldjuk meg az $y = \left(x + \frac{3}{2}\right)^2 - \frac{33}{4}$ egyenletet $x \in H$-ra:
   $$\left(x + \frac{3}{2}\right)^2 = y + \frac{33}{4} \ge 0.$$
   Mivel $x + \frac{3}{2} \ge 0$, négyzetgyökvonáskor kizárólag a nemnegatív előjel jöhet szóba:
   $$x + \frac{3}{2} = \sqrt{y + \frac{33}{4}} \iff x = -\frac{3}{2} + \sqrt{y + \frac{33}{4}}.$$
   Tehát:
   $$F^{-1} : \left[-\frac{33}{4}, +\infty\right) \to \left[-\frac{3}{2}, +\infty\right), \qquad F^{-1}(y) = -\frac{3}{2} + \sqrt{y + \frac{33}{4}}.$$

### (c) $f(x) = \frac{x}{x + 1}$, $H = (-1, 1)$

*(Először ellenőrizzük, hogy értelmezve van: $x \in (-1, 1) \implies x + 1 \in (0, 2)$, tehát a nevező sehol sem $0$.)*

1. **Injektivitás:** Válasszuk le az egészet:
   $$f(x) = \frac{(x + 1) - 1}{x + 1} = 1 - \frac{1}{x + 1}.$$
   Ha $x_1, x_2 \in (-1, 1)$ és $f(x_1) = f(x_2)$, akkor:
   $$1 - \frac{1}{x_1 + 1} = 1 - \frac{1}{x_2 + 1} \iff \frac{1}{x_1 + 1} = \frac{1}{x_2 + 1} \iff x_1 + 1 = x_2 + 1 \iff x_1 = x_2.$$
   *(Monotonitással is: $-1 < x_1 < x_2 < 1 \implies 0 < x_1 + 1 < x_2 + 1 \implies \frac{1}{x_1 + 1} > \frac{1}{x_2 + 1} \implies 1 - \frac{1}{x_1 + 1} < 1 - \frac{1}{x_2 + 1}$, tehát szigorúan monoton nő $(-1, 1)$-en.)*
2. **Értékkészlet ($f(H)$):** Ha $-1 < x < 1$, akkor $0 < x + 1 < 2$, így a pozitív számok reciprokának szigorú csökkenése miatt $\frac{1}{x + 1} \in \left(\frac{1}{2}, +\infty\right)$, és ezt $1$-ből kivonva:
   $$f(H) = \left(-\infty, \frac{1}{2}\right).$$
   *(Ellenőrzés: bármely $y < \frac{1}{2}$-re az alább kifejezett $x$ beleesik $(-1, 1)$-be.)*
3. **Inverz:** Legyen $y \in \left(-\infty, \frac{1}{2}\right)$. Oldjuk meg az $y = \frac{x}{x + 1}$ egyenletet $x$-re:
   $$y(x + 1) = x \iff yx + y = x \iff y = x(1 - y).$$
   Mivel $y < \frac{1}{2}$, ezért $1 - y > \frac{1}{2} > 0$, így szabadon oszthatunk $(1 - y)$-nal:
   $$x = \frac{y}{1 - y}.$$
   Ellenőrizzük, hogy ez valóban $(-1, 1)$-be esik: $x = \frac{-(1 - y) + 1}{1 - y} = -1 + \frac{1}{1 - y}$, és $1 - y \in \left(\frac{1}{2}, +\infty\right) \implies \frac{1}{1 - y} \in (0, 2) \implies x \in (-1, 1)$.
   Tehát:
   $$F^{-1} : \left(-\infty, \frac{1}{2}\right) \to (-1, 1), \qquad F^{-1}(y) = \frac{y}{1 - y}. \quad \blacksquare$$

::: elmelet
**Elméleti háttér — az inverz függvény meghatározásának három lépése.**

Egy $F : H \to f(H)$ leképezés inverzének pontos megadásához az alábbi három dolog mindegyike kell:
1. **Injektivitás igazolása $H$-n:** Ha nem injektív, nincs inverz. (A (b) részben az $x^2 + 3x - 6$ parabola egész $\mathbb{R}$-en nem injektív, csak a tengelypontjától, $-\frac{3}{2}$-től jobbra vagy balra!)
2. **Az $f(H)$ értékkészlet pontos meghatározása:** Ez lesz az $F^{-1}$ **értelmezési tartománya**. (A (c) részben a képlet, $\frac{y}{1 - y}$, önmagában minden $y \neq 1$-re értelmes lenne, de az $F^{-1}$ értelmezési tartománya szigorúan csak $f((-1, 1)) = \left(-\infty, \frac{1}{2}\right)$!)
3. **Az $y = f(x)$ egyenlet megoldása $x \in H$-ra:** Ha több megoldás adódik (mint a négyzetgyökvonásnál $\pm$), a $H$ tartomány dönti el, melyiket kell választani.

*Geometriai kép:* Az $F^{-1}$ grafikonja az $F$ grafikonjának az $y = x$ egyenesre vett tükörképe. Ha $F$ szigorúan monoton nő $H$-n, akkor $F^{-1}$ is szigorúan monoton nő $f(H)$-n.
:::

---

## 31. feladat

Bizonyítsuk be, hogy $\left(1 + \frac{1}{n}\right)^{n+1} > \left(1 + \frac{1}{n+1}\right)^{n+2}$.

**Megoldás.**

Jelölje $d_n = \left(1 + \frac{1}{n}\right)^{n+1} = \left(\frac{n + 1}{n}\right)^{n+1}$ ($n \in \mathbb{N}$). Azt kell igazolnunk, hogy $d_n > d_{n+1}$ minden $n \in \mathbb{N}$-re, vagyis a $(d_n)$ sorozat szigorúan monoton csökkenő.

### 1. módszer: A számtani–mértani közép egyenlőtlenségével (a reciprokra)

Mivel $d_n, d_{n+1} > 0$, a $d_n > d_{n+1}$ egyenlőtlenség ekvivalens a reciprokok közötti fordított egyenlőtlenséggel:
$$\frac{1}{d_n} < \frac{1}{d_{n+1}} \iff \left(\frac{n}{n + 1}\right)^{n+1} < \left(\frac{n + 1}{n + 2}\right)^{n+2},$$
azaz:
$$\left(1 - \frac{1}{n + 1}\right)^{n+1} < \left(1 - \frac{1}{n + 2}\right)^{n+2}.$$

Alkalmazzuk a számtani–mértani közép egyenlőtlenségét $(n + 2)$ darab pozitív számra:
- vegyünk $(n + 1)$ darab $\left(1 - \frac{1}{n + 1}\right) = \frac{n}{n + 1}$ számot, és
- $1$ darab $1$-est!

Mivel $\frac{n}{n + 1} \neq 1$, a számok nem mind egyenlők, ezért a mértani közép **szigorúan kisebb** a számtani középnél:
$$\sqrt[n+2]{\left(1 - \frac{1}{n + 1}\right)^{n+1} \cdot 1} < \frac{(n + 1)\left(1 - \frac{1}{n + 1}\right) + 1}{n + 2}.$$
Egyszerűsítsük a jobb oldalt:
$$\frac{(n + 1) - 1 + 1}{n + 2} = \frac{n + 1}{n + 2} = 1 - \frac{1}{n + 2}.$$
Tehát:
$$\sqrt[n+2]{\left(1 - \frac{1}{n + 1}\right)^{n+1}} < 1 - \frac{1}{n + 2}.$$
Mindkét oldal pozitív, ezért az $(n + 2)$-edik hatványra emelve:
$$\left(1 - \frac{1}{n + 1}\right)^{n+1} < \left(1 - \frac{1}{n + 2}\right)^{n+2}, \qquad \text{azaz} \qquad \frac{1}{d_n} < \frac{1}{d_{n+1}}.$$
Reciprokra áttérve az egyenlőtlenség megfordul:
$$d_n > d_{n+1} \iff \left(1 + \frac{1}{n}\right)^{n+1} > \left(1 + \frac{1}{n + 1}\right)^{n+2}.$$

### 2. módszer: A hányadossal és a Bernoulli-egyenlőtlenséggel

Tekintsük a két egymást követő tag hányadosát, és alakítsuk egy $(1 + h)^{n+1}$ alakú hatványra:
$$\frac{d_n}{d_{n+1}} = \frac{\left(\frac{n + 1}{n}\right)^{n+1}}{\left(\frac{n + 2}{n + 1}\right)^{n+2}} = \frac{n + 1}{n + 2} \cdot \left(\frac{(n + 1)^2}{n(n + 2)}\right)^{n+1} = \frac{n + 1}{n + 2} \cdot \left(\frac{n^2 + 2n + 1}{n^2 + 2n}\right)^{n+1} = \frac{n + 1}{n + 2} \cdot \left(1 + \frac{1}{n(n + 2)}\right)^{n+1}.$$
Mivel $h = \frac{1}{n(n + 2)} > 0$ és a kitevő $n + 1 \ge 2$, a szigorú Bernoulli-egyenlőtlenség szerint:
$$\left(1 + \frac{1}{n(n + 2)}\right)^{n+1} > 1 + \frac{n + 1}{n(n + 2)} = \frac{n^2 + 2n + n + 1}{n(n + 2)} = \frac{n^2 + 3n + 1}{n(n + 2)}.$$
Visszahelyettesítve a hányadosba:
$$\frac{d_n}{d_{n+1}} > \frac{n + 1}{n + 2} \cdot \frac{n^2 + 3n + 1}{n(n + 2)} = \frac{(n + 1)(n^2 + 3n + 1)}{n(n + 2)^2} = \frac{n^3 + 4n^2 + 4n + 1}{n^3 + 4n^2 + 4n} > 1,$$
hiszen a számláló $1$-gyel nagyobb a pozitív nevezőnél. Mivel $d_{n+1} > 0$, ebből $d_n > d_{n+1}$ következik. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — az $e$ szám bevezetése egymásba skatulyázott intervallumokkal.**

Tekintsük a két sorozatot:
$$e_n = \left(1 + \frac{1}{n}\right)^n \qquad \text{és} \qquad d_n = \left(1 + \frac{1}{n}\right)^{n+1} = e_n \left(1 + \frac{1}{n}\right).$$

**1. $e_n$ szigorúan monoton növekszik:**
Alkalmazzuk a számtani–mértani egyenlőtlenséget $n$ darab $1 + \frac{1}{n}$ és egy darab $1$ számra:
$$\sqrt[n+1]{\left(1 + \frac{1}{n}\right)^n \cdot 1} < \frac{n\left(1 + \frac{1}{n}\right) + 1}{n + 1} = \frac{n + 2}{n + 1} = 1 + \frac{1}{n + 1} \implies e_n < e_{n+1}.$$

**2. Az $[e_n, d_n]$ intervallumok egymásba skatulyázottak és hosszuk $0$-hoz tart:**
Mivel $e_n < e_{n+1} < d_{n+1} < d_n$ (a 31. feladat igazolta $d_{n+1} < d_n$-et), fennáll:
$$[e_1, d_1] \supset [e_2, d_2] \supset [e_3, d_3] \supset \dots$$
Továbbá $d_n - e_n = \frac{e_n}{n} < \frac{d_1}{n} = \frac{4}{n} \to 0$. A Cantor-féle közösrész-tétel szerint létezik pontosan egy közös valós szám:
$$\bigcap_{n=1}^\infty [e_n, d_n] = \{e\} \qquad (e = 2{,}718281828\dots),$$
tehát $\lim_{n \to \infty} e_n = \lim_{n \to \infty} d_n = e$. $\blacksquare$
:::

---

## 32*. feladat

$n! > \left(\frac{n}{4}\right)^n$.

**Megoldás.**

Teljes indukcióval bizonyítunk minden $n \in \mathbb{N} = \{1, 2, 3, \dots\}$ természetes számra.

- **Kezdőlépés ($n = 1$):**
  $$1! = 1 > \frac{1}{4} = \left(\frac{1}{4}\right)^1.$$
  Az állítás $n = 1$-re igaz.

- **Indukciós feltevés:**
  Tegyük fel, hogy egy adott $n \ge 1$ egészre igaz, hogy $n! > \left(\frac{n}{4}\right)^n$.

- **Indukciós lépés ($n \to n + 1$):**
  Az indukciós feltevés felhasználásával:
  $$(n + 1)! = (n + 1) \cdot n! > (n + 1)\left(\frac{n}{4}\right)^n.$$
  Azt szeretnénk belátni, hogy a jobb oldal legalább $\left(\frac{n + 1}{4}\right)^{n+1}$. Alakítsuk át a kívánt egyenlőtlenséget ekvivalens lépésekkel:
  $$\begin{aligned}
  (n + 1)\left(\frac{n}{4}\right)^n \ge \left(\frac{n + 1}{4}\right)^{n+1}
  &\iff (n + 1) \frac{n^n}{4^n} \ge \frac{n + 1}{4} \cdot \frac{(n + 1)^n}{4^n} \\
  &\iff 4 n^n \ge (n + 1)^n \qquad \left(\text{szorozva } \frac{4^{n+1}}{n + 1} > 0\text{-val}\right) \\
  &\iff \left(\frac{n + 1}{n}\right)^n = \left(1 + \frac{1}{n}\right)^n \le 4.
  \end{aligned}$$
  Tehát ha megmutatjuk, hogy minden $n \ge 1$-re $\left(1 + \frac{1}{n}\right)^n < 4$, akkor a lánc minden lépése visszafelé is érvényes, és kész vagyunk!

  *A $\left(1 + \frac{1}{n}\right)^n < 4$ állítás elemi igazolása (binomiális tétellel):*
  $n = 1$-re $\left(1 + 1\right)^1 = 2 < 4$.
  Ha $n \ge 2$, akkor a binomiális tétel szerint:
  $$\left(1 + \frac{1}{n}\right)^n = \sum_{k=0}^n \binom{n}{k} \frac{1}{n^k} = 1 + 1 + \sum_{k=2}^n \frac{n(n - 1)\cdots(n - k + 1)}{k!\, n^k}.$$
  Minden $k \ge 2$ tagban $k$ tényező van a számlálóban (mindegyik $\le n$) és $n^k$ a nevezőben, tehát $\frac{n(n - 1)\cdots(n - k + 1)}{n^k} = 1 \cdot \left(1 - \frac{1}{n}\right) \cdots \left(1 - \frac{k - 1}{n}\right) < 1$. Továbbá $k! = 1 \cdot 2 \cdot 3 \cdots k \ge 2^{k-1}$ minden $k \ge 2$-re ($2! = 2^1$, és a többi $k - 2$ tényező $\ge 2$). Így egy véges mértani összeget kapunk:
  $$\left(1 + \frac{1}{n}\right)^n < 2 + \sum_{k=2}^n \frac{1}{k!} \le 2 + \sum_{k=2}^n \frac{1}{2^{k-1}} = 2 + \left(1 - \frac{1}{2^{n-1}}\right) = 3 - \frac{1}{2^{n-1}} < 3 < 4.$$
  *(Vagy ha az $e$ számot már ismerjük: a 31. feladatból $e_n < d_1 = (1 + 1)^2 = 4$, sőt $e_n < e < 3 < 4$.)*

  Ebből következik, hogy $(n + 1)\left(\frac{n}{4}\right)^n > \left(\frac{n + 1}{4}\right)^{n+1}$, tehát:
  $$(n + 1)! > (n + 1)\left(\frac{n}{4}\right)^n > \left(\frac{n + 1}{4}\right)^{n+1}.$$
  A teljes indukció elve alapján $n! > \left(\frac{n}{4}\right)^n$ minden $n \in \mathbb{N}$-re igaz. $\blacksquare$

::: elmelet
**Elméleti háttér — az $\left(1 + \frac{1}{n}\right)^n < 3$ korlát és a Stirling-aszimptotika.**

**1. Miért volt $4$ (és nem $e$) a nevezőben?**
Az indukciós lépés pontosan a $\left(1 + \frac{1}{n}\right)^n \le C$ egyenlőtlenséget használta a $C = 4$ nevezőhöz! Mivel $\left(1 + \frac{1}{n}\right)^n$ szigorúan növekszik és $\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2{,}71828$, minden $C \ge e$ konstansra működik ugyanilyen indukció: például $n! > \left(\frac{n}{e}\right)^n$ is igaz minden $n \ge 1$-re! (Ugyanis $e_n < e \implies (n + 1)(n/e)^n > ((n + 1)/e)^{n+1}$.)
Ezzel szemben $C < e$-re (például $n! > (n/2)^n$) az egyenlőtlenség hamis nagy $n$-re, mert a Stirling-formula szerint:
$$n! \sim \sqrt{2\pi n}\left(\frac{n}{e}\right)^n, \qquad \text{így} \qquad \frac{n!}{(n/C)^n} \sim \sqrt{2\pi n}\left(\frac{C}{e}\right)^n \to \begin{cases} +\infty, & \text{ha } C \ge e, \\ 0, & \text{ha } C < e. \end{cases}$$

**2. Gyors ellenőrzés hatványsorokkal:**
Ha ismerjük az $e^x = \sum_{k=0}^\infty \frac{x^k}{k!}$ sort $x = n$-re, akkor mivel minden tag pozitív, egyetlen taggal becsülve $e^n > \frac{n^n}{n!} \iff n! > \left(\frac{n}{e}\right)^n > \left(\frac{n}{4}\right)^n$ — mindössze egyetlen sorból kijön!
:::

---

## 33*. feladat

Létezik-e $(0, 1]$ és $[0, 1]$ között bijekció?

**Megoldás.**

**Igen, létezik.**

### A konstrukció ötlete (a Hilbert-szálloda trükkje)

A $[0, 1]$ és a $(0, 1]$ intervallumok mindössze egyetlen pontban, a $0$-ban különböznek. Egy véges halmazból egyetlen elemet elvéve megváltozik az elemszáma; egy végtelen halmazban azonban elrejthetünk egy megszámlálhatóan végtelen sorozatot, amelyen egy „helycsináló eltolást” hajtunk végre.

Válasszuk ki az
$$S = \left\{1,\ \frac{1}{2},\ \frac{1}{3},\ \frac{1}{4},\ \dots\right\} = \left\{\frac{1}{n} : n \in \mathbb{N}\right\} \subset (0, 1]$$
megszámlálható részhalmazt!

Definiáljuk először a $g : [0, 1] \to (0, 1]$ leképezést a következőképpen:
$$g(x) = \begin{cases} 1, & \text{ha } x = 0, \\ \dfrac{1}{n + 1}, & \text{ha } x = \dfrac{1}{n} \quad (n \in \mathbb{N}), \\ x, & \text{ha } x \in [0, 1] \setminus \big(\{0\} \cup S\big). \end{cases}$$
(Vagyis $0 \mapsto 1 \mapsto \frac{1}{2} \mapsto \frac{1}{3} \mapsto \dots$, míg minden más pont mozdulatlan marad!)

### Annak ellenőrzése, hogy $g$ bijekció

1. **Jóldefiniáltság és értékkészlet ($g([0, 1]) \subseteq (0, 1]$):**
   - $g(0) = 1 \in (0, 1]$;
   - $x = \frac{1}{n} \in S \implies g(x) = \frac{1}{n+1} \in (0, 1]$;
   - $x \notin \{0\} \cup S \implies x \in (0, 1] \setminus S$, így $g(x) = x \in (0, 1]$.

2. **Injektivitás:**
   Osszuk $[0, 1]$-et két diszjunkt részre: $A_1 = \{0\} \cup S$ és $A_2 = [0, 1] \setminus A_1 = (0, 1] \setminus S$.
   - $A_1$-en $g$ képei $1, \frac{1}{2}, \frac{1}{3}, \dots \in S$, amelyek páronként különbözők, és különböző $A_1$-beli pontokhoz különböző érték tartozik.
   - $A_2$-n $g$ az identitás ($g(x) = x$), tehát ott nyilván injektív.
   - Mivel $g(A_1) = S$ és $g(A_2) = (0, 1] \setminus S$ diszjunktak ($S \cap ((0, 1] \setminus S) = \emptyset$), egy $A_1$-beli és egy $A_2$-beli pont képe sem egyezhet meg!
   Tehát $g$ injektív.

3. **Szürjektivitás:**
   $$g([0, 1]) = g(A_1) \cup g(A_2) = S \cup \big((0, 1] \setminus S\big) = (0, 1].$$
   Minden $y \in (0, 1]$-nek van ősképe.

Mivel $g : [0, 1] \to (0, 1]$ bijekció, az inverze $f = g^{-1} : (0, 1] \to [0, 1]$ is bijekció:
$$f(x) = \begin{cases} 0, & \text{ha } x = 1, \\ \dfrac{1}{n - 1}, & \text{ha } x = \dfrac{1}{n} \quad (n \ge 2,\ n \in \mathbb{N}), \\ x, & \text{ha } x \in (0, 1] \setminus S. \end{cases}$$
Tehát létezik bijekció $(0, 1]$ és $[0, 1]$ között. $\blacksquare$

::: elmelet
**Elméleti háttér — azonos számosságú intervallumok és miért nem lehet a bijekció folytonos.**

**1. Minden nem elfajuló intervallum kontinuum számosságú:**
Ugyanezzel a „megszámlálható elnyelő sorozat” módszerrel könnyen látható, hogy $(0, 1) \sim [0, 1) \sim (0, 1] \sim [0, 1]$ (például a $(0, 1)$ és $[0, 1]$ közötti bijekcióhoz két külön sorozatot, mondjuk $\frac{1}{2n}$ és $\frac{1}{2n+1}$-et használunk a $0$ és az $1$ elnyelésére). Továbbá az $x \mapsto \operatorname{tg}\big(\pi(x - \frac{1}{2})\big)$ függvény folytonos bijekció $(0, 1)$ és $\mathbb{R}$ között! Így minden nem egyetlen pontból álló intervallum számossága $\mathfrak{c} = |\mathbb{R}|$.

**2. Miért NEM létezik *folytonos* bijekció $[0, 1]$ és $(0, 1]$ között?**
A folytonos függvényekről később tanuljuk Weierstrass szélsőértéktételét: ha $f : [0, 1] \to \mathbb{R}$ folytonos egy **zárt, korlátos** intervallumon, akkor felveszi a minimumát és a maximumát, sőt egyetlen intervallum folytonos képe intervallum (Darboux-tulajdonság). Tehát $[0, 1]$ folytonos képe szükségszerűen egy **zárt, korlátos** $[m, M]$ intervallum! Ezért *semmilyen* folytonos függvény képhalmaza $[0, 1]$-en nem lehet a félig nyílt $(0, 1]$ intervallum — bijekció tehát csak szakadó (nem folytonos) leképezéssel adható!
:::

---

## Röpzhra

Függvények, injektív/szürjektív/bijektív fv., $f^{-1}$, $g \circ f$, $\mathrm{id}_A$, $n$-tagú sorozat, rendezett pár, $A \times A$, $A \times B$, végtelen sorozat, reláció. Monoton növ., korl. sorozat.
