# Kombinatorika 1 – 4. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Egyszerű gráf és multigráf:** Egy $G = (V, E)$ **egyszerű gráf** $V$ csúcsokból és két különböző csúcsot összekötő $E$ élekből áll, ahol nincsenek hurokélek és párhuzamos (többszörös) élek. (Általános gráfban hurokél és párhuzamos él is megengedett.)
- **Fokszám és kézfogási lemma:** Egy $v$ csúcs **fokszáma** ($\deg(v)$ vagy $d(v)$) a rá illeszkedő élvégek száma (hurokél $2$-t számít). Minden véges gráfban:
  $$\sum_{v \in V} \deg(v) = 2|E|.$$
  Következmény: a fokszámösszeg mindig páros, és **a páratlan fokú csúcsok száma páros**.
- **Komplementer gráf ($\overline{G}$) és izomorfia:** Az egyszerű $G = (V, E)$ gráf komplementerében pontosan azok a különböző csúcspárok szomszédosak, amelyek $G$-ben nem azok ($|E(G)| + |E(\overline{G})| = \binom{|V|}{2}$). Két gráf **izomorf** ($G \cong H$), ha van éltartó bijekció a csúcsaik között; az izomorf gráfok **önkomplementerek**, ha $G \cong \overline{G}$.
- **Összefüggőség, út, kör, fa és erdő:**
  - *Összefüggő komponensek:* A „vezet köztük séta” ekvivalenciareláció osztályai.
  - *Fa:* Összefüggő, körmentes gráf. Egy $n$ csúcsú fában pontosan $n - 1$ él van ($n \ge 1$).
  - *Erdő:* Körmentes gráf; ha $n$ csúcsa és $k$ komponense van, akkor éleinek száma $n - k$.
- **Páros gráf:** A csúcshalmaz felbontható $A \sqcup B$ részekre úgy, hogy minden él $A$ és $B$ között fut. Egy gráf pontosan akkor páros, ha **nincs benne páratlan hosszúságú kör**.
- **Fokszámsorozatok:**
  - *Havel–Hakimi-tétel:* A $d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ sorozat pontosan akkor realizálható egyszerű gráfként, ha a $d_1$ elhagyásával és a következő $d_1$ fok $1$-gyel csökkentésével kapott sorozat realizálható.
  - *Erdős–Gallai-tétel:* Csökkenő $d_1 \ge \dots \ge d_n \ge 0$ sorozat pontosan akkor realizálható egyszerű gráfként, ha $\sum_{i=1}^n d_i$ páros, és minden $k \in \{1, \dots, n\}$-re:
    $$\sum_{i=1}^k d_i \le k(k - 1) + \sum_{i=k+1}^n \min(d_i, k).$$
- **Cayley-tétel és Prüfer-kód:** $n$ címkézett csúcson pontosan $n^{n-2}$ darab különböző fa van ($n \ge 2$). Minden fához bijektív módon tartozik egy $n - 2$ hosszú $[n]^{n-2}$-beli Prüfer-kód, amelyben az $i$ csúcs $\deg(i) - 1$-szer szerepel.

---

## 56. feladat

Legyen a $G$ gráf csúcsainak halmaza $\{1, 2, \dots, 100\}$. Határozzuk meg $G$ éleinek és összefüggőségi komponenseinek számát, ha az éleket a következőképpen adjuk meg: $i$ és $j$ pontosan akkor van összekötve, ha

a) $i - j$ páratlan;

b) $i - j$ osztható 3-mal és $i \neq j$;

c) $|i - j| = 3$ vagy $|i - j| = 8$? (A három részben három különböző gráfról van szó.)

**Megoldás.**

Mindhárom gráfban $n = 100$ csúcsunk van.

### (a) $i - j$ páratlan: $2500$ él, $1$ komponens

1. **A gráf szerkezete:**
   Két egész szám különbsége pontosan akkor páratlan, ha **különböző a paritásuk** (egyik páros, a másik páratlan).
   Osszuk a $100$ csúcsot két osztályba:
   - $P_1 = \{1, 3, 5, \dots, 99\}$ (páratlanok, $|P_1| = 50$),
   - $P_2 = \{2, 4, 6, \dots, 100\}$ (párosok, $|P_2| = 50$).
   $P_1$-en belül és $P_2$-n belül egyetlen él sincs, viszont *minden* $P_1$-beli és *minden* $P_2$-beli csúcs össze van kötve! Tehát a gráf pontosan a **$K_{50, 50}$ teljes páros gráf**.
2. **Élek száma:** $50 \cdot 50 = \mathbf{2500}$.
3. **Komponensek száma:** Bármely páratlan szám össze van kötve az $2$-essel, bármely két páratlan szám pedig a $2$-esen keresztül két lépésben elérhető ($p_1 - 2 - p_2$), és ugyanígy bármely páros szám elérhető az $1$-esen át. Így a gráf **összefüggő**, vagyis **$1$ komponense** van.

### (b) $3 \mid (i - j)$ és $i \neq j$: $1617$ él, $3$ komponens

1. **A gráf szerkezete:**
   Két különböző szám különbsége pontosan akkor osztható $3$-mal, ha **ugyanaz a $3$-mal vett osztási maradékuk**. Tehát különböző maradékosztályok között nincs él, egy osztályon belül viszont *minden* két különböző csúcs össze van kötve (teljes gráf!).
   Számoljuk meg a három maradékosztály méretét $\{1, \dots, 100\}$-ban ($100 = 3 \cdot 33 + 1$):
   - $M_1 = \{1, 4, 7, \dots, 100\}$ ($\equiv 1 \pmod 3$): $34$ csúcs $\implies$ egy $K_{34}$ teljes gráf;
   - $M_2 = \{2, 5, 8, \dots, 98\}$ ($\equiv 2 \pmod 3$): $33$ csúcs $\implies$ egy $K_{33}$ teljes gráf;
   - $M_0 = \{3, 6, 9, \dots, 99\}$ ($\equiv 0 \pmod 3$): $33$ csúcs $\implies$ egy $K_{33}$ teljes gráf.
2. **Komponensek száma:** A három teljes gráf egymástól teljesen elszigetelt, de mindegyik önmagában összefüggő, így pontosan **$3$ komponens** van.
3. **Élek száma:**
   $$\binom{34}{2} + \binom{33}{2} + \binom{33}{2} = \frac{34 \cdot 33}{2} + 2 \cdot \frac{33 \cdot 32}{2} = 561 + 2 \cdot 528 = 561 + 1056 = \mathbf{1617}.$$

### (c) $|i - j| = 3$ vagy $|i - j| = 8$: $189$ él, $1$ komponens

1. **Élek száma:**
   A két feltétel ($|i - j| = 3$ és $|i - j| = 8$) kizárja egymást, tehát nincs duplán számolt él:
   - A $|i - j| = 3$ feltételt kielégítő $\{i, i + 3\}$ élek száma ($1 \le i \le 97$): **$97$** db.
   - A $|i - j| = 8$ feltételt kielégítő $\{i, i + 8\}$ élek száma ($1 \le i \le 92$): **$92$** db.
   Összesen: $97 + 92 = \mathbf{189}$ él.
2. **Komponensek száma ($1$ — összefüggő):**
   Mivel $\lnko(3, 8) = 1$, sejtjük, hogy el tudunk lépkedni $+1$-et bármely szomszédos csúcspár között, csak vigyáznunk kell, hogy ne lépjünk ki az $\{1, \dots, 100\}$ halmazból!
   Mutassuk meg, hogy minden $i \in \{1, 2, \dots, 99\}$ esetén van séta $i$ és $i + 1$ között a gráfon belül:
   - *1. eset ($1 \le i \le 91$):* Lépjünk előre hármat $3$-asával, majd egyet vissza $8$-assal ($3 + 3 + 3 - 8 = +1$):
     $$i \to i + 3 \to i + 6 \to i + 9 \to i + 1.$$
     Mivel $i \le 91$, minden érintett csúcs legfeljebb $91 + 9 = 100$ és legalább $1$, tehát végig a gráfban maradunk!
   - *2. eset ($92 \le i \le 99$):* Most előre nem mehetünk $9$-et, ezért először lépjünk hátra $8$-at, majd előre hármat $3$-asával ($-8 + 3 + 3 + 3 = +1$):
     $$i \to i - 8 \to i - 5 \to i - 2 \to i + 1.$$
     Mivel $92 \le i \le 99$, a legkisebb érintett csúcs $i - 8 \ge 84 \ge 1$, a legnagyobb pedig $i + 1 \le 100$, így ez a séta is végig a gráfban marad!
   Mivel minden $i$ össze van kötve $i + 1$-gyel valamilyen sétával, a tranzitivitás miatt $1$-ből eljutunk $2$-be, onnan $3$-ba, ..., $100$-ba, tehát a gráf **összefüggő ($1$ komponens)**.

::: elmelet
**Elméleti háttér — maradékosztály-gráfok és a generált részcsoport elve.**
- Az **a)** és **b)** feladat egy **ekvivalenciareláció** (azonos paritás komplementere, illetve mod $3$ kongruencia) gráfját vizsgálja: ha az élek definíciója egy $m$-es maradékot őriz meg, a komponensek a maradékosztályok belsejében maradnak.
- A **c)** rész azt példázza, hogy a $\mathbb{Z}$-n $\lnko(a, b) = 1$ lépésközökkel bármely két pont összeköthető (Bézout-tétel: $3 \cdot 3 - 8 \cdot 1 = 1$), és a korlátos $\{1, \dots, N\}$ intervallumon az $N \ge a + b - 1$ (itt $100 \ge 10$) feltétel biztosítja, hogy a „+3, +3, +3, -8” vagy a „-8, +3, +3, +3” sorozat sose lépjen ki a határokból!
:::

---

## 57. feladat

Egy körmérkőzéses sakkversenyen 27-en indultak. Lehetett olyan pillanat, amikor mindenki pontosan 9 ellenfélen volt túl?

**Megoldás.**

**Nem lehetett ilyen pillanat.**

Modellezzük a verseny adott pillanatbeli állását egy $G = (V, E)$ **egyszerű gráffal**:
- a csúcsok a versenyzők ($|V| = 27$),
- két játékos között pontosan akkor van él, ha már lejátszották az egymás elleni meccsüket (mivel körmérkőzéses a verseny, legfeljebb egyszer játszhatnak egymással, és senki sem játszik önmagával, tehát a gráf egyszerű).

Egy csúcs fokszáma ($\deg(v)$) pontosan az adott játékos által addig lejátszott meccsek száma.
Ha mindenki pontosan $9$ ellenfélen lett volna túl, akkor mind a $27$ csúcs fokszáma $9$ lenne, így a fokszámok összege:
$$\sum_{v \in V} \deg(v) = 27 \cdot 9 = 243.$$
A **kézfogási lemma** szerint viszont minden véges gráfban a fokszámok összege egyenlő az élek számának kétszeresével:
$$\sum_{v \in V} \deg(v) = 2|E|,$$
ami szükségképpen **páros** egész szám!
Mivel a $243$ páratlan szám, ellentmondásra jutottunk — tehát **nem** alakulhatott ki olyan állás, ahol mindenki $9$ meccsen van túl. $\blacksquare$

::: elmelet
**Elméleti háttér és bizonyítás — a kézfogási lemma.**
*Tétel:* Minden véges $G = (V, E)$ gráfban $\sum_{v \in V} \deg(v) = 2|E|$.
*Bizonyítás (kettős leszámlálás):* Számoljuk meg az $(e, v)$ illeszkedő (él, végpont) párokat (hurokélnél $2$-szeres multiplicítással)! Egyrészt minden $v$ csúcsnál pontosan $\deg(v)$ ilyen pár van, összesen $\sum_{v \in V} \deg(v)$. Másrészt minden $e \in E$ élnek pontosan $2$ vége van, így az élek felől számolva $2|E|$ párt kapunk. $\blacksquare$
*Következmény reguláris gráfokra:* Ha egy $n$ csúcsú gráf $k$-reguláris (minden foka $k$), akkor $nk = 2|E|$ páros kell legyen — tehát **$n$ és $k$ nem lehet egyszerre páratlan**!
:::

---

## 58. feladat

Mutass olyan négy, öt, illetve hat csúcsú egyszerű gráfot, ami izomorf a komplementerével! (Egy egyszerű $G$ gráf komplementere az a gráf, melynek csúcsai $G$ csúcsai, és két (különböző) csúcsot pontosan akkor köt össze él, ha $G$-ben nincs köztük él.)

**Megoldás.**

### 1. $4$ csúcsú önkomplementer gráf: a $P_4$ út

Legyen $G$ a $4$ csúcsú út: $V = \{a, b, c, d\}$, élei $E(G) = \{ab, bc, cd\}$.
Nézzük a $\overline{G}$ komplementer gráf éleit — azok a párok, amelyek $G$-ben *nem* voltak összekötve:
$$E(\overline{G}) = \{ca, ad, db\}.$$
Ez pontosan a $c - a - d - b$ sorrendű $4$ csúcsú út!
Írjuk fel expliciten az izomorfizmust: a $\varphi \colon V(G) \to V(\overline{G})$ bijekció
$$\varphi(a) = c, \quad \varphi(b) = a, \quad \varphi(c) = d, \quad \varphi(d) = b$$
éltartó ($ab \mapsto ca$, $bc \mapsto ad$, $cd \mapsto db$), tehát $G \cong \overline{G}$.

### 2. $5$ csúcsú önkomplementer gráf: a $C_5$ ötszög

Legyen $G$ az $5$ csúcsú kör ($1 - 2 - 3 - 4 - 5 - 1$).
A $\overline{G}$ komplementer gráf élei pontosan az ötszög $5$ átlója: $\{13, 35, 52, 24, 41\}$, amelyek egy „ötágú csillagot”, vagyis a $1 - 3 - 5 - 2 - 4 - 1$ ötszöget alkotják!
Explicit izomorfizmus: $\varphi(1) = 1$, $\varphi(2) = 3$, $\varphi(3) = 5$, $\varphi(4) = 2$, $\varphi(5) = 4$ (általában $i \mapsto (2i - 1) \bmod 5$). Tehát $C_5 \cong \overline{C_5}$.

### 3. $6$ csúcsú önkomplementer gráf: NEM létezik!

Egy $6$ csúcsú teljes gráfnak $\binom{6}{2} = \frac{6 \cdot 5}{2} = 15$ éle van.
Mivel $G$ és $\overline{G}$ élhalmaza diszjunkt, és egyesítésük kiadja a teljes $K_6$ éleit:
$$|E(G)| + |E(\overline{G})| = 15.$$
Ha $G \cong \overline{G}$ lenne, akkor két izomorf gráfnak ugyanannyi éle kell legyen: $|E(G)| = |E(\overline{G})|$, amiből
$$2|E(G)| = 15 \implies |E(G)| = \frac{15}{2} = 7{,}5,$$
ami lehetetlen, hiszen az élek száma egész! *(Lásd a 69. feladat általános bizonyítását is.)*

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % P4 es komplementere
  \begin{scope}[xshift=0cm]
    \node[font=\small\bfseries] at (1.5, 2.3) {$G \cong P_4$};
    \node[v] (a) at (0, 1.2) {$a$};
    \node[v] (b) at (1, 1.2) {$b$};
    \node[v] (c) at (2, 1.2) {$c$};
    \node[v] (d) at (3, 1.2) {$d$};
    \draw[thick] (a) -- (b) -- (c) -- (d);

    \node[font=\small\bfseries] at (1.5, -0.2) {$\overline{G} \cong P_4$};
    \node[v] (ca) at (0, -1.2) {$c$};
    \node[v] (cb) at (1, -1.2) {$a$};
    \node[v] (cc) at (2, -1.2) {$d$};
    \node[v] (cd) at (3, -1.2) {$b$};
    \draw[thick] (ca) -- (cb) -- (cc) -- (cd);
  \end{scope}

  % C5 es komplementere
  \begin{scope}[xshift=6.5cm, yshift=0cm]
    \node[font=\small\bfseries] at (0, 2.3) {$G \cong C_5$};
    \foreach \i in {1,...,5} {
      \node[v] (u\i) at ({90 + (\i-1)*72}:1.3) {};
    }
    \draw[thick] (u1) -- (u2) -- (u3) -- (u4) -- (u5) -- (u1);

    \node[font=\small\bfseries] at (3.5, 2.3) {$\overline{G} \cong C_5$};
    \foreach \i in {1,...,5} {
      \node[v] (w\i) at ({3.5 + 1.3*cos(90 + (\i-1)*72)}, {1.3*sin(90 + (\i-1)*72)}) {};
    }
    \draw[thick] (w1) -- (w3) -- (w5) -- (w2) -- (w4) -- (w1);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — az izomorfia szükséges feltételei és az élszám-paritás.**
Két gráf izomorfiájának igazolásához mindig meg kell adni egy konkrét csúcsbijekciót, amely élt élbe, nem-élt nem-élbe visz. A nemlétezéshez pedig elég egy **gráfinvariánst** találni, amely $G$-ben és $\overline{G}$-ben nem egyezhet meg: itt az élek száma! Mivel $|E(G)| + |E(\overline{G})| = \binom{n}{2}$, önkomplementer gráfhoz $\binom{n}{2}$-nek párosnak kell lennie, vagyis $4 \mid n(n - 1)$, ami $n \equiv 0$ vagy $1 \pmod 4$-et követel meg ($n = 6 \equiv 2 \pmod 4$ kiesik!).
:::

---

## 59. feladat

Egy 6 pontú, egyszerű, összefüggő gráfban van 1, 2, 3, 4 és 5 fokú csúcs is. Adjuk meg az összes olyan értéket, ami a hatodik csúcs foka lehet!

**Megoldás.**

**A hatodik csúcs foka kizárólag $3$ lehet.**

Jelölje $x$ a hatodik csúcs fokszámát!

1. **Elemi korlátok és paritás ($x \in \{1, 3, 5\}$):**
   - A gráf $6$ csúcsú és egyszerű, így minden csúcs foka legfeljebb $6 - 1 = 5$.
   - A gráf összefüggő (és $n = 6 \ge 2$), ezért nem lehet benne $0$-fokú (izolált) csúcs: $x \ge 1$.
   - A kézfogási lemma szerint a fokszámösszeg páros:
     $$1 + 2 + 3 + 4 + 5 + x = 15 + x \text{ páros} \implies x \text{ páratlan}.$$
   Tehát a lehetséges jelöltek halmaza: $x \in \{1, 3, 5\}$.

2. **A jelöltek vizsgálata egyenként:**
   - **$x = 5$ kizárása:**
     Ha két $5$-ödfokú csúcs volna ($6$ csúcsú egyszerű gráfban!), akkor mindkét $5$-ödfokú csúcs *összes* többi csúccsal szomszédos lenne! Így a gráf minden másik csúcsa össze volna kötve mindkettővel, tehát minden csúcs foka legalább $2$ volna — viszont a feltétel szerint van $1$-edfokú csúcs, ellentmondás!
   - **$x = 1$ kizárása:**
     Legyen a csúcsok foka $5, 4, 3, 2, 1, 1$. Az egyetlen $5$-ödfokú csúcs ($v_1$) össze van kötve az összes többi $5$ csúccsal — így a két $1$-edfokú csúcs mindegyikének $v_1$ az egyetlen szomszédja, más él már nem futhat beléjük!
     Nézzük most a $4$-edfokú csúcsot ($v_2$)! Egyszerű gráfban $v_2$ nem szomszédos önmagával, és nem szomszédos a két $1$-edfokú csúccsal sem (mert azoknak csak $v_1$ a szomszédja!). Így $v_2$ legfeljebb a fennmaradó $3$ csúccsal ($v_1$-gyel, a $3$-adfokúval és a $2$-odfokúval) lehet szomszédos, azaz $\deg(v_2) \le 3 < 4$ — ellentmondás!
     *(Erdős–Gallai-ellenőrzéssel $k = 2$-re: $5 + 4 = 9 > 2 \cdot 1 + (2 + 2 + 1 + 1) = 8$.)*
   - **$x = 3$ megvalósíthatósága (konstrukció):**
     A fokszámsorozat: $5, 4, 3, 3, 2, 1$. Könnyen felrajzolható:
     - $v_1$ ($d = 5$) szomszédos mind az öt többivel ($v_2, v_3, v_4, v_5, v_6$);
     - a maradék $5$ csúcson a maradék fokok ($3, 2, 2, 1, 0$): húzzuk be $v_2$-ből $v_3, v_4, v_5$-be az éleket, valamint a $v_3 v_4$ élt!
     Ellenőrzés: $d(v_1) = 5$, $d(v_2) = 4$, $d(v_3) = 3$, $d(v_4) = 3$, $d(v_5) = 2$, $d(v_6) = 1$, egyszerű és összefüggő (mert $v_1$ mindenkivel szomszédos). ✓

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.05,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  \node[v, fill=yellow!20, label=above:{$v_1 \ (d=5)$}] (v1) at (0, 0) {$v_1$};
  \node[v, label=above:{$v_2 \ (d=4)$}] (v2) at (90:2) {$v_2$};
  \node[v, label=right:{$v_3 \ (d=3)$}] (v3) at (18:2) {$v_3$};
  \node[v, label=below right:{$v_4 \ (d=3)$}] (v4) at (-54:2) {$v_4$};
  \node[v, label=below left:{$v_5 \ (d=2)$}] (v5) at (-126:2) {$v_5$};
  \node[v, label=left:{$v_6 \ (d=1)$}] (v6) at (162:2) {$v_6$};

  % v1 osszes ele
  \draw[thick] (v1) -- (v2);
  \draw[thick] (v1) -- (v3);
  \draw[thick] (v1) -- (v4);
  \draw[thick] (v1) -- (v5);
  \draw[thick] (v1) -- (v6);

  % tobbi el
  \draw[thick] (v2) -- (v3);
  \draw[thick] (v2) -- (v4);
  \draw[thick] (v2) -- (v5);
  \draw[thick] (v3) -- (v4);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — az „univerzális csúcs” trükk és a megvalósíthatóság.**
Ha egy $n$ csúcsú egyszerű gráfban van $(n - 1)$-edfokú (univerzális) csúcs, az automatikusan biztosítja az összefüggőséget, és minden más csúcsból „leeszik” $1$ fokot — így az ő törlésével egy $(n - 1)$ csúcsú, $d_i - 1$ fokszámú egyszerű gráfot kapunk (ez pontosan a Havel–Hakimi-lépés)! Itt $v_1$ törlése után a többi fokból $1$-et levonva $x = 3$-nál $(3, 2, 2, 1, 0)$, azaz $4$ csúcson $(3, 2, 2, 1)$ marad, ami nyilván megvalósítható ($K_4$-ből egy él híján).
:::

---

## 60. feladat

Bizonyítsuk be, hogy egy $n$ csúcsú, egyszerű $G$ gráfra az alábbi állítások közül bármely kettő ekvivalens egymással:

a) $G$ fa (azaz összefüggő és körmentes)

b) $G$ összefüggő és $n - 1$ éle van

c) $G$ körmentes és $n - 1$ éle van

d) $G$ minimálisan összefüggő gráf (azaz összefüggő, de bármely élét elhagyva már nem lenne az)

e) $G$ maximálisan körmentes gráf (azaz körmentes, de bármely két csúcsa közé élt húzva már nem lenne az)

f) $G$-ben bármely két csúcs között pontosan egy út vezet.

**Megoldás.**

*(Megjegyzés: $n = 1$-re minden állítás triviálisan igaz az egyetlen csúcsú, $0$ élű gráfra. Legyen a továbbiakban $n \ge 2$.)*

Mivel az ekvivalencia tranzitív, elég bebizonyítani, hogy **a)** ekvivalens mindegyik másik állítással: $\text{a)} \Leftrightarrow \text{f)}$, $\text{a)} \Leftrightarrow \text{d)}$, $\text{a)} \Leftrightarrow \text{e)}$, $\text{a)} \Leftrightarrow \text{b)}$ és $\text{a)} \Leftrightarrow \text{c)}$.

Először két alaplemmát bizonyítunk be a fákról:

- **1. lemma (Levél létezése):** *Minden $n \ge 2$ csúcsú fában van legalább egy elsőfokú csúcs (levél).*
  *Bizonyítás:* Mivel a gráf véges és van benne él, vegyünk egy leghosszabb egyszerű utat: $P = v_0 v_1 \dots v_m$ ($m \ge 1$). Nézzük a $v_0$ végpont szomszédait!
  - $v_0$-nak nem lehet $P$-n *kívüli* $w$ szomszédja, különben a $w v_0 v_1 \dots v_m$ út hosszabb volna $P$-nél.
  - $v_0$-nak nem lehet $v_i$ ($i \ge 2$) sem szomszédja az úton, mert akkor $v_0 v_1 \dots v_i v_0$ egy kör lenne $G$-ben (pedig a fa körmentes!).
  Tehát $v_0$ egyetlen szomszédja $v_1$, azaz $\deg(v_0) = 1$. $\blacksquare$

- **2. lemma (A fa élszáma):** *Minden $n \ge 1$ csúcsú fának $n - 1$ éle van.*
  *Bizonyítás ($n$ szerinti teljes indukcióval):*
  - $n = 1$-re az egycsúcsú, egyszerű, körmentes gráfnak $0 = 1 - 1$ éle van.
  - Ha $n \ge 2$, az 1. lemma szerint van $G$-ben egy $\deg(v) = 1$ levél. Töröljük $v$-t a rá illeszkedő egyetlen éllel együtt! A kapott $G - v$ gráf:
    - *összefüggő marad*, mert egy elsőfokú csúcs nem lehet belső pontja egyetlen két másik csúcs közötti egyszerű útnak sem;
    - *körmentes marad*, mert részgráfja a körmentes $G$-nek.
    Így $G - v$ egy $(n - 1)$ csúcsú fa, amelynek az indukciós feltevés szerint $n - 2$ éle van. A letörölt éllel együtt $G$-nek $(n - 2) + 1 = n - 1$ éle van. $\blacksquare$

Most igazoljuk az öt ekvivalenciát:

### 1. $\text{a)} \Leftrightarrow \text{f)}$ (fa $\iff$ bármely két csúcs között pontosan egy út van)
- **($\text{a)} \Rightarrow \text{f)}$):** Mivel $G$ összefüggő, bármely két csúcs ($u, v$) között van *legalább egy* út. Tegyük fel indirekt, hogy létezik két különböző $u$–$v$ út, $P$ és $Q$! Induljunk el $u$-ból mindkettőn, és jelölje $x$ az utolsó közös csúcsot, ahol szétválnak, majd $y$-t az első későbbi csúcs, ahol újra találkoznak. Ekkor $P$ és $Q$ $x$ és $y$ közötti két szakasza belső csúcsaikban diszjunkt, és együtt egy egyszerű kört alkotnak $G$-ben — ellentmondás a körmentességgel!
- **($\text{f)} \Rightarrow \text{a)}$):** Ha bármely két csúcs között van út, akkor $G$ összefüggő. Ha volna kör $G$-ben, akkor a kör két szomszédos $u, v$ csúcsa között legalább *két* különböző út vezetne: maga az $uv$ él és a kör $u$-tól $v$-ig futó többi része — ellentmondás! Tehát $G$ körmentes is, vagyis fa.

### 2. $\text{a)} \Leftrightarrow \text{d)}$ (fa $\iff$ minimálisan összefüggő)
*Kulcsészrevétel:* Egy összefüggő $G$ gráfból egy $e = uv$ él elhagyása **akkor és csak akkor** hagyja összefüggőnek a gráfot, ha $e$ rajta van egy körön! (Ha $G - e$-ben marad $u$–$v$ út, az $e$-vel együtt kört zár be; ha $e$ körön van, a kör többi része helyettesíti $e$-t bármely $e$-n áthaladó sétában.)
- Következésképpen egy összefüggő gráf pontosan akkor minimálisan összefüggő (egyetlen éle sem hagyható el az összefüggőség elvesztése nélkül), ha egyetlen éle sincs körön, azaz ha körmentes — vagyis ha fa!

### 3. $\text{a)} \Leftrightarrow \text{e)}$ (fa $\iff$ maximálisan körmentes)
*Megjegyzés:* Ha $G$ már teljes gráf ($K_n$, $n \ge 3$), van benne kör; $n = 2$-re pedig a $K_2$ fa, nem húzható be új él, üresen teljesül.
- **($\text{a)} \Rightarrow \text{e)}$):** $G$ körmentes. Ha bármely két nem szomszédos $u, v$ csúcs közé behúzunk egy új $e = uv$ élt, akkor mivel $G$-ben már eleve volt $u$–$v$ út, ez az út az $uv$ éllel egy kört alkot! Így $G + uv$ már nem körmentes.
- **($\text{e)} \Rightarrow \text{a)}$):** $G$ körmentes. Ha nem volna összefüggő, akkor két különböző komponenséből választva egy-egy $u, v$ csúcsot, $G$-ben nincs $u$–$v$ út, ezért a behúzott $uv$ él nem lehet egy körön sem (azaz $G + uv$ is körmentes maradna) — ellentmondás a maximalitással!

### 4. $\text{a)} \Leftrightarrow \text{b)}$ (fa $\iff$ összefüggő és $n - 1$ élű)
- **($\text{a)} \Rightarrow \text{b)}$):** A 2. lemma közvetlenül megadja.
- **($\text{b)} \Rightarrow \text{a)}$):** Legyen $G$ összefüggő, $n - 1$ élű gráf. Amíg $G$-ben van kör, hagyjuk el egy körön lévő élét — a fenti kulcsészrevétel szerint az összefüggőség minden lépésben megmarad! Amikor már nincs kör, egy összefüggő, körmentes gráfot (fát) kaptunk ugyanazon az $n$ csúcson, amelynek a 2. lemma szerint $n - 1$ éle van. Mivel $G$-nek is $n - 1$ éle volt, **egyetlen élet sem hagyhattunk el**, tehát már $G$ maga körmentes (fa) volt!

### 5. $\text{a)} \Leftrightarrow \text{c)}$ (fa $\iff$ körmentes és $n - 1$ élű)
- **($\text{a)} \Rightarrow \text{c)}$):** A 2. lemma közvetlenül megadja.
- **($\text{c)} \Rightarrow \text{a)}$):** Legyen $G$ körmentes, $n - 1$ élű gráf, és jelölje $k \ge 1$ az összefüggő komponenseinek számát, $n_1, n_2, \dots, n_k$ pedig a komponensek csúcsszámait ($\sum_{i=1}^k n_i = n$). Mivel $G$ körmentes, minden komponens összefüggő és körmentes, vagyis fa! A 2. lemma szerint a komponensek éleinek száma rendre $n_1 - 1, \dots, n_k - 1$, így $G$ összes élének száma:
  $$|E(G)| = \sum_{i=1}^k (n_i - 1) = \sum_{i=1}^k n_i - k = n - k.$$
  Mivel a feltétel szerint $|E(G)| = n - 1$, ezért $n - k = n - 1 \implies k = 1$, tehát $G$ **összefüggő**, azaz fa! $\blacksquare$

::: elmelet
**Elméleti háttér — a fák három alapvető tulajdonságának kapcsolata.**
Egy $n$ csúcsú gráf három kulcstulajdonsága az **(1) összefüggőség**, a **(2) körmentesség** és az **(3) $|E| = n - 1$ élszám**. A jellemzési tétel lényege, hogy **bármelyik kettőből következik a harmadik** (és egyben az is, hogy az „összefüggő” minimális, a „körmentes” pedig maximális az élszámra nézve!). Az f) pont pedig azt mondja ki, hogy a fa a lehető legegyszerűbb összefüggő hálózat: minden csúcspár között egyetlen egyedi útvonal létezik.
:::

---

## 61. feladat

a) Bizonyítsuk be, hogy minden fában van legalább 2 elsőfokú csúcs!

b) Igazoljuk, hogy ha egy fában van $k$-adfokú csúcs, akkor legalább $k$ darab elsőfokú csúcs van benne!

c) Hány éle van egy $n$ pontú $k$ komponensű, körmentes egyszerű gráfnak?

**Megoldás.**

### (a) Minden legalább $2$ csúcsú fában van legalább $2$ elsőfokú csúcs

*(Megjegyzés: Az $1$ csúcsú, $0$ élű fában nincs $1$-edfokú csúcs, mert ott $\deg = 0$; az állítás tehát minden $n \ge 2$ csúcsú fára vonatkozik.)*

**1. bizonyítás (fokszámösszeggel):**
Egy $n \ge 2$ csúcsú fa összefüggő, így minden csúcs foka legalább $1$ ($\deg(v) \ge 1$). A 60. feladat szerint a fának $n - 1$ éle van, tehát a kézfogási lemma alapján a fokszámok összege:
$$\sum_{v \in V} \deg(v) = 2(n - 1) = 2n - 2.$$
Tegyük fel indirekt, hogy legfeljebb $1$ darab elsőfokú csúcs van a fában! Ekkor a többi $n - 1$ csúcs foka legalább $2$, így a fokszámösszeg legalább:
$$1 + 2(n - 1) = 2n - 1 > 2n - 2,$$
ami ellentmondás! Tehát legalább $2$ elsőfokú csúcs van. $\blacksquare$

**2. bizonyítás (leghosszabb úttal):**
Legyen $P = v_0 v_1 \dots v_m$ ($m \ge 1$) egy leghosszabb egyszerű út a fában! A 60. feladat 1. lemmájának érvelésével sem $v_0$-nak, sem $v_m$-nek nem lehet az úton kívüli és az úton belüli távolabbi szomszédja sem (különben az út meghosszabbítható lenne, vagy kör jönne létre). Így $\deg(v_0) = 1$ és $\deg(v_m) = 1$, és $m \ge 1$ miatt $v_0 \neq v_m$ két különböző elsőfokú csúcs!

### (b) Ha van $k$-adfokú csúcs, akkor legalább $k$ elsőfokú csúcs van

*(Ha $k = 1$, az állítás triviális; ha $k \ge 2$, akkor $n \ge k + 1 \ge 3$.)*

**1. bizonyítás (algebrai, a fokszámok átlagolásával):**
Jelölje $L$ a fa elsőfokú csúcsainak (leveleinek) számát, és legyen $v$ a $k$-adfokú csúcs ($k \ge 2$). Mivel $\sum_{u \in V} \deg(u) = 2n - 2$, vonjunk ki minden csúcsnál $2$-t:
$$\sum_{u \in V} (\deg(u) - 2) = (2n - 2) - 2n = -2.$$
Elemezzük az összeg tagjait:
- A $L$ darab elsőfokú csúcs mindegyike $(1 - 2) = \mathbf{-1}$-et ad (ez összesen $-L$).
- A $v$ csúcs hozzájárulása $\mathbf{k - 2} \ge 0$ (ő nem elsőfokú!).
- Minden más csúcs foka legalább $2$, így hozzájárulásuk $\deg(u) - 2 \ge 0$.
Ezért:
$$-2 = \sum_{u \in V} (\deg(u) - 2) \ge -L + (k - 2) \implies \mathbf{L \ge k}. \ \blacksquare$$

**2. bizonyítás (szemléletes, áganként):**
A $v$ csúcs törlésével a fa $k$ darab független komponensre (ágra) esik szét — mindegyik ág egy-egy fa, amelyben a $v$-vel összekötött csúcsból kiindulva egy leghosszabb út végpontja (vagy ha az ág $1$ csúcsú, maga az a csúcs) levél lesz az eredeti fában! Így mind a $k$ ágban van legalább $1$ levél, és ezek különbözőek.

### (c) $n$ pontú, $k$ komponensű körmentes egyszerű gráf élszáma: $n - k$

Mivel a gráf körmentes, mindegyik összefüggő komponense maga is körmentes és összefüggő, azaz **fa**!
Jelölje a $k$ darab komponens csúcsszámait $n_1, n_2, \dots, n_k$ ($n_1 + n_2 + \dots + n_k = n$).
A 60. feladat szerint az $i$-edik komponensnek $n_i - 1$ éle van, így az összes él száma:
$$|E| = \sum_{i=1}^k (n_i - 1) = (n_1 + n_2 + \dots + n_k) - k = \mathbf{n - k}.$$

::: elmelet
**Elméleti háttér — az „$\sum (\deg(u) - 2) = -2$” mérleg formula.**
A $\sum_{u \in V} (\deg(u) - 2) = -2$ azonosság a fák fokszámszerkezetének leghasznosabb mérlege: a levelek „$-1$-et nyomnak a mérlegen”, a $2$-es fokú belső csúcsok „$0$-t”, a $d \ge 3$ fokú elágazások pedig „$(d - 2)$-t”. Egyensúlyban ($-2$ összegnél) pontosan így kapható meg a fa leveleinek száma is:
$$L = 2 + \sum_{\deg(u) \ge 3} (\deg(u) - 2).$$
Ebből a b) állításnál erősebb is azonnal látszik: $L \ge 2 + (\Delta - 2) = \Delta$!
:::

---

## 62. feladat

a) Mutasd meg, hogy bármely egyszerű gráfban van két csúcs, melyeknek ugyanannyi a foka! Igaz-e ez nem feltétlenül egyszerű gráfokra is?

b) Bizonyítsd be, hogy egy egyszerű gráfban a páratlan fokú csúcsok száma páros!

c) Melyek azok a gráfok, amelyekben bármely két élnek van közös végpontja?

**Megoldás.**

### (a) Két azonos fokú csúcs egyszerű gráfban (és ellenpélda nem egyszerűre)

*(Megjegyzés: Az állítás természetesen $n \ge 2$ csúcsú gráfokra értendő, hiszen $1$ csúcsú gráfban nincs két különböző csúcs.)*

1. **Egyszerű gráfra mindig igaz ($n \ge 2$):**
   Egy $n$ csúcsú egyszerű gráfban egyetlen csúcs sem lehet szomszédos önmagával, és egyetlen más csúccsal sem lehet egynél több éllel összekötve, ezért minden csúcs foka a következő $n$ érték valamelyike lehet:
   $$\deg(v) \in \{0, 1, 2, \dots, n - 1\}.$$
   Első pillantásra $n$ csúcsra $n$ lehetséges érték jut, tehát a skatulyaelv még nem működik azonnal! Azonban figyeljük meg a két szélső értéket ($0$ és $n - 1$):
   - Ha van a gráfban $0$-fokú (izolált) csúcs, akkor ő senkivel sem szomszédos — ezért *egyetlen* másik csúcs sem lehet szomszédos mind a másik $n - 1$ csúccsal (hiszen ezzel az izolált csúccsal nem szomszédos!), vagyis nem létezhet $(n - 1)$-edfokú csúcs.
   - Megfordítva, ha van $(n - 1)$-edfokú csúcs, az mindenkivel szomszédos, így nem létezhet $0$-fokú csúcs.
   Következésképpen a $0$ és az $n - 1$ fokszám **nem fordulhat elő egyszerre** ugyanabban az egyszerű gráfban! Így a $n$ csúcs fokszámai valójában csak legfeljebb **$n - 1$** különböző értéket vehetnek fel (vagy $\{0, \dots, n - 2\}$-ből, vagy $\{1, \dots, n - 1\}$-ből). A skatulyaelv szerint van két csúcs, amelyek foka megegyezik! $\blacksquare$

2. **Nem egyszerű gráfra NEM igaz:**
   Ha megengedünk hurokéleket vagy párhuzamos éleket, már egy $2$ csúcsú gráfban is lehetnek különbözőek a fokok!
   - *Példa hurokéllel ($n = 2$):* Csúcsok $a, b$; élek: az $ab$ él és egy hurokél $b$-n. Ekkor $\deg(a) = 1$, $\deg(b) = 3$ (vagy csak $1$ hurokél $b$-n: $\deg(a) = 0, \deg(b) = 2$).
   - *Példa hurokél nélkül, csak többszörös élekkel ($n = 3$):* Csúcsok $a, b, c$; élek: $ab$ és két párhuzamos $bc$ él. Ekkor $\deg(a) = 1$, $\deg(b) = 3$, $\deg(c) = 2$ — mind különböző!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  \node[v, label=below:{\scriptsize $\deg(a)=1$}] (a) at (0, 0) {$a$};
  \node[v, label=below:{\scriptsize $\deg(b)=3$}] (b) at (2, 0) {$b$};
  \node[v, label=below:{\scriptsize $\deg(c)=2$}] (c) at (4, 0) {$c$};
  \draw[thick] (a) -- (b);
  \draw[thick] (b) to[bend left=22] (c);
  \draw[thick] (b) to[bend right=22] (c);
\end{tikzpicture}
\end{adjustbox}
\end{center}

### (b) A páratlan fokú csúcsok száma páros

Osszuk a $V$ csúcshalmazt a páros fokú ($V_{\mathrm{ps}}$) és páratlan fokú ($V_{\mathrm{ptl}}$) csúcsok halmazára. A kézfogási lemma szerint:
$$\sum_{v \in V_{\mathrm{ps}}} \deg(v) + \sum_{v \in V_{\mathrm{ptl}}} \deg(v) = \sum_{v \in V} \deg(v) = 2|E|.$$
A jobb oldal ($2|E|$) és az első összeg (csupa páros szám összege) egyaránt páros, ezért a második összegnek, $\sum_{v \in V_{\mathrm{ptl}}} \deg(v)$-nek is **párosnak** kell lennie!
Mivel minden $v \in V_{\mathrm{ptl}}$-re $\deg(v)$ páratlan, páratlan számok összege pedig pontosan akkor páros, ha az összeadandók száma ($|V_{\mathrm{ptl}}|$) **páros**, ezért a páratlan fokú csúcsok száma páros. $\blacksquare$ *(Megjegyzés: ez hurok- és párhuzamos éleket tartalmazó gráfokra is igaz!)*

### (c) Gráfok, amelyekben bármely két élnek van közös végpontja

Vizsgáljuk meg először **egyszerű gráfokra** (és az esetleges izolált csúcsokról ne feledkezzünk meg — azok tetszőleges számban hozzáadhatók, hiszen nem visznek be új élet!).

**Állítás (egyszerű gráfokra):** *Egy egyszerű gráfban akkor és csak akkor van bármely két élnek közös végpontja, ha az izolált csúcsoktól eltekintve a gráf vagy **üres**, vagy **csillag ($K_{1, k}$, $k \ge 1$)**, vagy **háromszög ($K_3$)**.*

*Bizonyítás:*
1. *Elégségesség:* Üres gráfban és $1$ élű ($K_{1,1}$) gráfban üresen igaz. A $K_{1, k}$ csillagban minden él tartalmazza a középpontot; a $K_3$ háromszögben bármely két él a $3$ csúcs közül közösben találkozik (skatulyaelv: $2 + 2 = 4 > 3$).
2. *Szükségesség:* Tegyük fel, hogy a gráfnak van legalább $2$ éle, és bármely két élnek van közös végpontja.
   - Ha létezik olyan $c$ csúcs, amely **minden élnek végpontja**, akkor minden él $c$-ből indul, tehát az izolált csúcsoktól eltekintve a gráf egy **$K_{1, k}$ csillag**!
   - Tegyük fel tehát, hogy *nincs* ilyen közös $c$ csúcs!
     Vegyünk egy tetszőleges $e_1 = ab$ élt.
     - Mivel nem minden él tartalmazza $b$-t, van $b$-t nem tartalmazó él; mivel annak metszenie kell $ab$-t, szükségképpen átmegy $a$-n! Legyen egy ilyen él $e_2 = ac$ ($c \neq b$).
     - Mivel nem minden él tartalmazza $a$-t sem, van $a$-t nem tartalmazó $e_3$ él. Ennek metszenie kell $e_1 = ab$-t (tehát áthalad $b$-n) és $e_2 = ac$-t (tehát áthalad $c$-n) is! Egyszerű gráfban így $e_3 = bc$.
     - Így megjelent a $\{a, b, c\}$ háromszög ($ab, ac, bc$)!
     - Lehet-e ezeken kívül bármilyen negyedik $e_4$ él a gráfban? Az $e_4$ élnek egyszerre metszenie kell $ab$-t, $bc$-t és $ca$-t! Ha $e_4$ két végpontja közül legalább az egyik nem $\{a, b, c\}$-beli lenne, akkor a másik végpontja legfeljebb a háromszög két élét érinthetné, a szemközti harmadikat nem! Tehát $e_4$ *mindkét* végpontjának $\{a, b, c\}$-ben kell lennie — egyszerű gráfban azonban $\{a, b, c\}$ között már mind a három él szerepel!
     Így az izolált csúcsoktól eltekintve a gráf kizárólag a **$K_3$ háromszög** lehet. $\blacksquare$

*(Kiegészítés nem egyszerű gráfokra: ha párhuzamos élek vagy hurokélek megengedettek, akkor az izolált csúcsok mellett bármely csillag többszörös élekkel és a középpontján hurokélekkel, illetve a $K_3$ többszörös élekkel — de hurokélek nélkül, mert egy csúcson lévő hurokél nem metszi a szemközti oldalt! — adja az összes megoldást.)*

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % Haromszog K3
  \begin{scope}[xshift=0cm]
    \node[font=\small\bfseries] at (0, 1.8) {Háromszög ($K_3$)};
    \node[v] (a) at (90:1.1) {$a$};
    \node[v] (b) at (210:1.1) {$b$};
    \node[v] (c) at (330:1.1) {$c$};
    \draw[thick] (a) -- (b) -- (c) -- (a);
  \end{scope}

  % Csillag K_{1,k}
  \begin{scope}[xshift=5.5cm]
    \node[font=\small\bfseries] at (0, 1.8) {Csillag ($K_{1,k}$, pl. $K_{1,5}$)};
    \node[v, fill=blue!15] (c) at (0, 0) {$c$};
    \foreach \i in {1,...,5} {
      \node[v] (l\i) at ({(\i-1)*72}:1.3) {};
      \draw[thick] (c) -- (l\i);
    }
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — a Helly-tulajdonság és az Erdős–Ko–Rado alapötlete.**
A c) feladat gráfnyelvi megfogalmazása egy metsző halmazrendszernek: a gráf élei $2$ elemű részhalmazok, amelyek páronként metszik egymást! Ha minden halmaz átmegy egy rögzített ponton, az a „triviális” (csillag) metsző család; a nemtriviális metsző $2$-halmazcsalád egyetlen lehetséges alakja a $K_3$ háromszög (ez az Erdős–Ko–Rado-tétel $k = 2$-es speciális esete!).
:::

---

## 63. feladat

Bizonyítsd be, hogy egy hattagú társaságban van három ember, akik ismerik egymást, vagy van három olyan ember, akik közül senki sem ismeri a másik kettőt!

**Megoldás.**

Modellezzük a társaságot egy $6$ csúcsú teljes gráffal ($K_6$), amelyben a $6$ ember a csúcs, és az összes $\binom{6}{2} = 15$ csúcspár közötti élet két színnel színezzük:
- **kék él:** a két ember ismeri egymást (ez a $G$ ismeretségi gráf éle);
- **piros szaggatott él:** a két ember nem ismeri egymást (ez a $\overline{G}$ komplementer gráf éle).

A bizonyítandó állítás az, hogy ebben a kétszínű $K_6$-ban van **egyszínű háromszög** (vagy egy kék $K_3$, vagy egy piros $K_3$).

**Bizonyítás:**
1. Válasszunk ki egy tetszőleges $v$ csúcsot! Mivel rajta kívül még $5$ csúcs van, $v$-ből pontosan **$5$ él** indul ki (mindegyik kék vagy piros).
2. A $5$ élet a $2$ szín (kék / piros) skatulyáiba soroljuk. A skatulyaelv általános alakja szerint ($\lceil 5/2 \rceil = 3$) a két színből legalább az egyikből indul **legalább $3$ él** $v$-ből.
3. A szimmetria miatt (a kék és piros szerepének felcserélhetősége okán) feltehetjük, hogy $v$-ből legalább $3$ **kék** él indul; jelölje ezek három másik végpontját $x, y, z$!
4. Vizsgáljuk meg az $\{x, y, z\}$ háromszöget alkotó $\{xy, yz, zx\}$ éleket:
   - **1. eset:** Ha $x, y, z$ közül legalább két csúcs között **kék** él fut (mondjuk $xy$ kék), akkor $v, x, y$ között mind a három él ($vx, vy, xy$) kék — tehát találtunk egy **kék háromszöget** (három kölcsönös ismerőst)!
   - **2. eset:** Ha $x, y, z$ között *egyetlen* kék él sincs, akkor az $\{xy, yz, zx\}$ élek mindegyike **piros** — tehát $\{x, y, z\}$ egy **piros háromszöget** alkot (három embert, akik közül senki sem ismeri a másik kettőt)!

Mindkét esetben találtunk egyszínű háromszöget, amivel az állítást igazoltuk. $\blacksquare$

*(Élesség — miért nem elég $5$ ember? Ha a társaság csak $5$ tagú, a $C_5$ ötszög éleit kékre, a komplementerét — az ötágú csillagot — pirosra festve sem kék, sem piros háromszög nem keletkezik, hiszen $C_5$ is és $\overline{C_5} \cong C_5$ is háromszögmentes!)*

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % Bal: v es 3 ismerose x, y, z
  \begin{scope}[xshift=0cm]
    \node[v, fill=yellow!20] (v) at (0, 0) {$v$};
    \node[v] (x) at (2.2, 1.0) {$x$};
    \node[v] (y) at (2.2, 0.0) {$y$};
    \node[v] (z) at (2.2, -1.0) {$z$};
    \draw[thick, blue!80!black] (v) -- (x);
    \draw[thick, blue!80!black] (v) -- (y);
    \draw[thick, blue!80!black] (v) -- (z);
    \draw[dashed, red!80!black, thick] (x) -- (y) -- (z) -- (x);
    \node at (1.1, -1.65) {\scriptsize $v$-nek $\ge 3$ szomszédja van: köztük vagy van él ($K_3$), vagy nincs ($\overline{K_3}$)};
  \end{scope}

  % Jobb: n=5 ellenpelda (C5)
  \begin{scope}[xshift=6.8cm]
    \foreach \i in {1,...,5} {
      \node[v] (p\i) at ({90 + (\i-1)*72}:1.1) {};
    }
    \draw[thick, blue!80!black] (p1) -- (p2) -- (p3) -- (p4) -- (p5) -- (p1);
    \draw[dashed, red!75!black] (p1) -- (p3) -- (p5) -- (p2) -- (p4) -- (p1);
    \node at (0, -1.65) {\scriptsize $n = 5$ ellenpélda: $C_5$ és $\overline{C_5}$ is $K_3$-mentes};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Ramsey tétele és az $R(3, 3) = 6$ Ramsey-szám.**
Jelölje $R(k, l)$ azt a legkisebb $n$ csúcsszámot, amelyre a $K_n$ teljes gráf bármely piros–kék élszínezésében van vagy egy kék $K_k$, vagy egy piros $K_l$. A 63. feladat pontosan azt bizonyította be (a $C_5$-ös ellenpéldával együtt), hogy **$R(3, 3) = 6$**! Ugyanezzel a „rögzítsünk egy $v$ csúcsot és alkalmazzuk a skatulyaelvet a szomszédaira” ötlettel bizonyítható általában a Ramsey-számok létezése és az $R(k, l) \le R(k - 1, l) + R(k, l - 1)$ becslés is.
:::

---

## 64. feladat

a) Mutassuk meg, hogy ha egy véges gráf minden pontjának foka legalább kettő, akkor a gráfban van kör! Igaz-e, hogy bármely pont benne van egy körben? (És mi a helyzet végtelen gráfok esetén?)

b) Mutassuk meg, hogy ha egy véges egyszerű gráf minden pontjának foka legalább $k$, akkor a gráfban van olyan kör, mely legalább $k + 1$ csúcsot tartalmaz!

**Megoldás.**

### (a) $\delta(G) \ge 2$ véges gráfban van kör

1. **A kör létezése:**
   - Ha a gráf nem egyszerű, és van benne hurokél vagy párhuzamos élpár, akkor ezek máris $1$-, illetve $2$-hosszú kört alkotnak, készen vagyunk!
   - Ha nincs hurok- és párhuzamos él, vegyünk egy **leghosszabb egyszerű utat** a gráfban:
     $$P = v_0 v_1 v_2 \dots v_m$$
     (véges gráfban csak véges sok egyszerű út van, és mivel van legalább egy csúcs, amelynek foka $\ge 2$, az élek száma nem $0$, így $m \ge 1$).
   - Vizsgáljuk meg a $v_0$ kezdőpont szomszédait!
     - Mivel $P$ a *leghosszabb* egyszerű út, $v_0$-nak nem lehet $P$-n *kívüli* $u$ szomszédja (különben az $u v_0 v_1 \dots v_m$ út hosszabb volna $P$-nél!).
     - Tehát $v_0$ összes szomszédja a $\{v_1, v_2, \dots, v_m\}$ csúcsok közül kerül ki.
   - Mivel $\deg(v_0) \ge 2$ és $v_0$ egyszerűen kapcsolódik, $v_1$-en kívül van legalább még egy szomszédja az úton: jelölje ezt $v_i$ ($i \ge 2$).
   - Ekkor a $v_0 v_1 \dots v_i v_0$ csúcssorozat egy $i + 1 \ge 3$ csúcsú **egyszerű kör** a gráfban! $\blacksquare$

2. **Igaz-e, hogy bármely pont benne van egy körben? NEM!**
   *Ellenpélda:* Vegyünk két diszjunkt háromszöget, és kössünk egy-egy csúcsukat egy új közbülső $w$ csúcson áthaladó $2$-hosszú úttal össze! (Lásd a jobb oldali ábrát.)
   Ebben a $7$ csúcsú egyszerű gráfban minden csúcs foka $2$ vagy $3$ (tehát minden fok $\ge 2$), azonban a középső $w$ csúcs **egyetlen körön sincs rajta** (mindkét ráfutó él elvágó él / híd, törlésük kettévágja a gráfot!).

3. **Mi a helyzet végtelen gráfok esetén? HAMIS!**
   *Ellenpélda:* Tekintsük azt a végtelen gráfot, amelynek csúcsai az egész számok ($\mathbb{Z} = \{\dots, -2, -1, 0, 1, 2, \dots\}$), és minden $n \in \mathbb{Z}$-t csak az $n - 1$-gyel és az $n + 1$-gyel kötünk össze (egy kétirányban végtelen út). Minden egyes csúcs foka pontosan $2$, a gráf mégsem tartalmaz kört! *(A fenti bizonyítás ott bukik meg, hogy végtelen gráfban nem biztos, hogy létezik leghosszabb út!)*

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % Bal: leghosszabb ut visszakotese
  \begin{scope}[xshift=0cm]
    \node[v, fill=yellow!20] (v0) at (0, 0) {$v_0$};
    \node[v] (v1) at (1.1, 0) {$v_1$};
    \node[font=\small] (d1) at (2.0, 0) {$\dots$};
    \node[v, fill=blue!15] (vi) at (2.9, 0) {$v_i$};
    \node[font=\small] (d2) at (3.8, 0) {$\dots$};
    \node[v] (vm) at (4.7, 0) {$v_m$};
    \draw[thick] (v0) -- (v1) -- (d1) -- (vi) -- (d2) -- (vm);
    \draw[very thick, blue!80!black] (v0) to[bend left=38] (vi);
    \node at (2.35, -0.8) {\scriptsize Leghosszabb út: $v_0$ szomszédja ($v_i$, $i \ge 2$) kört zár be};
  \end{scope}

  % Jobb: w nincs koron
  \begin{scope}[xshift=8.2cm]
    \node[v] (a1) at (-2.2, 0.7) {};
    \node[v] (a2) at (-2.2, -0.7) {};
    \node[v] (a3) at (-1.2, 0) {};
    \node[v, fill=red!20] (w) at (0, 0) {$w$};
    \node[v] (b3) at (1.2, 0) {};
    \node[v] (b1) at (2.2, 0.7) {};
    \node[v] (b2) at (2.2, -0.7) {};
    \draw[thick] (a1) -- (a2) -- (a3) -- (a1);
    \draw[thick] (b1) -- (b2) -- (b3) -- (b1);
    \draw[very thick, red!80!black] (a3) -- (w) -- (b3);
    \node at (0, -1.05) {\scriptsize Minden fok $\ge 2$, de $w$ egyetlen körön sincs rajta};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

### (b) Ha egy véges egyszerű gráfban minden fok $\ge k$ ($k \ge 2$), akkor van legalább $k + 1$ csúcsú kör

*(Megjegyzés: Ha $k = 1$, a $K_2$ gráfban minden fok $1$, és nincs kör — egy egyszerű körnek legalább $3$ csúcsa van, így a feladat hallgatólagosan $k \ge 2$-t feltételez.)*

1. Vegyünk újra egy **leghosszabb egyszerű utat** a gráfban: $P = v_0 v_1 \dots v_m$ (mivel $\delta(G) \ge k \ge 2$, biztosan van él, és valójában $m \ge k$ is lesz!).
2. A maximalitás miatt $v_0$ minden szomszédja rajta van a $P$ úton: $N(v_0) \subseteq \{v_1, v_2, \dots, v_m\}$.
3. Mivel $G$ **egyszerű**, $v_0$-nak legalább $k$ darab *különböző* szomszédja van $P$-n!
4. Jelölje $v_i$ a $v_0$ **legnagyobb indexű** (a sorban legtávolabbi) szomszédját $P$-n! Mivel a $\{v_1, v_2, \dots, v_i\}$ halmaz tartalmazza $v_0$ mind a legalább $k$ szomszédját, elemszáma legalább $k$:
   $$i \ge k.$$
5. Ekkor a $v_0 v_1 v_2 \dots v_i v_0$ zárt séta egy egyszerű kör, amely $v_0$-tól $v_i$-ig pontosan **$i + 1 \ge k + 1$** csúcsot (és ugyanannyi élt) tartalmaz! $\blacksquare$

::: elmelet
**Elméleti háttér — a leghosszabb út módszere és az élesség.**
A leghosszabb út (extrémális) érvelése alapvető gráfelméleti eszköz: ha egy véges $P$ út maximális, a végpontok *teljes szomszédsága* az út belsejébe kényszerül! Ebből egyszerű gráfban azonnal adódik a $C_{\ge \delta + 1}$ kör (sőt a $K_{k+1}$ teljes gráf megmutatja, hogy a $k + 1$ csúcsszám **éles**: $K_{k+1}$-ben minden fok $k$, és a leghosszabb kör is csak $k + 1$ csúcsú!). Figyeljük meg, hogy az **egyszerűség** döntő volt: ha párhuzamos élek megengedettek lennének, két csúcs között $k$ párhuzamos éllel minden fok $k$ lehetne úgy, hogy csak $2$ hosszú körök vannak!
:::

---

## 65. feladat

Mutasd meg, hogy ha $G$ tetszőleges egyszerű gráf, akkor $G$ és $\overline{G}$ ($G$ komplementere) közül legalább az egyik összefüggő! Lehet-e $G$ és $\overline{G}$ is összefüggő, ha a csúcsok száma legalább kettő?

**Megoldás.**

### 1. $G$ és $\overline{G}$ közül legalább az egyik összefüggő

*(Ha $|V| = 1$, mindkét gráf egyetlen izolált csúcsból áll, tehát mindkettő összefüggő.)*

Tegyük fel, hogy $G$ **nem összefüggő**! Azt fogjuk belátni, hogy ekkor $\overline{G}$ szükségképpen **összefüggő**.
Legyen $u$ és $v$ két tetszőleges különböző csúcsa $V$-nek! Vizsgáljuk meg két eset szerint, hogy van-e út köztük $\overline{G}$-ben:
- **1. eset: $u$ és $v$ a $G$ gráf *különböző* összefüggő komponenseiben vannak.**
  Ekkor $G$-ben biztosan nincs $uv$ él köztük (különben ugyanabban a komponensben lennének). Következésképpen a $\overline{G}$ komplementer gráfban $uv$ **él**! Tehát $u$ és $v$ között $1$ lépésben vezet út $\overline{G}$-ben.
- **2. eset: $u$ és $v$ a $G$ gráf *ugyanazon* összefüggő komponensében vannak.**
  Mivel $G$ nem összefüggő, létezik legalább egy másik komponense $G$-nek — válasszunk abból egy tetszőleges $w$ csúcsot!
  Ekkor $w$ különböző komponensben van mind $u$-tól, mind $v$-től $G$-ben, így $uw \notin E(G)$ és $vw \notin E(G)$. A komplementer definíciója miatt ezért mind $uw$, mind $vw$ éle $\overline{G}$-nek:
  $$u - w - v$$
  egy $2$ hosszú út $u$ és $v$ között $\overline{G}$-ben!

Mivel bármely két különböző $u, v$ csúcs között van út $\overline{G}$-ben (hossza $1$ vagy $2$), a $\overline{G}$ gráf **összefüggő**! $\blacksquare$

### 2. Lehet-e mindkettő összefüggő, ha $n \ge 2$?

**Igen, ha $n \ge 4$! Ha $n = 2$ vagy $n = 3$, akkor NEM.**

Elemezzük $n$ értékei szerint:
- **$n = 2$:** Csak $2$ egyszerű gráf van: vagy van köztük él ($K_2$, összefüggő, komplementere $2K_1$ nem összefüggő), vagy nincs él ($2K_1$, nem összefüggő, komplementere $K_2$). Nem lehet mindkettő összefüggő!
- **$n = 3$:** Egy $3$ csúcsú összefüggő gráfnak legalább $2$ éle van ($P_3$ vagy $K_3$). Ekkor a komplementernek legfeljebb $\binom{3}{2} - 2 = 1$ éle van, márpedig egy $3$ csúcsú gráfnak az összefüggőséghez legalább $2$ él kell! Így nem lehet mindkettő összefüggő.
- **$n \ge 4$:** Mindig van ilyen! Például vegyük az $n$ csúcsú **$P_n$ utat** ($1 - 2 - \dots - n$):
  - $P_n$ nyilván összefüggő.
  - $\overline{P_n}$ is összefüggő minden $n \ge 4$-re! Speciálisan $n = 4$-re $\overline{P_4} \cong P_4$ ($3 - 1 - 4 - 2$ út, ld. 58. feladat); általánosan pedig $n \ge 4$-re a $2 - n - 1 - (n - 1)$ és $(n-1) - 2 - \dots$ éleken át minden csúcs elérhető (mivel $1$ szomszédos $3, \dots, n$-nel, a $2$ pedig $n$-nel és $4, \dots, n$-nel).

::: elmelet
**Elméleti háttér — az élszám-feltétel és a komplementer átmérője.**
A bizonyítás azt is megmutatja, hogy ha $G$ nem összefüggő, akkor $\overline{G}$ nemcsak összefüggő, hanem **átmérője legfeljebb $2$** (minden két csúcs távolsága $1$ vagy $2$)! Az $n = 2, 3$ kizárása általánosabb alapelvből is kijön: $n$ csúcsú gráfnak az összefüggőséghez legalább $n - 1$ él kell, így ha $G$ és $\overline{G}$ is összefüggő, akkor $\binom{n}{2} = |E(G)| + |E(\overline{G})| \ge 2(n - 1)$, ami $n^2 - 5n + 4 = (n - 1)(n - 4) \ge 0 \iff n \ge 4$ ($n \ge 2$-re)!
:::

---

## 66. feladat

Igazold, hogy ha $G$ összefüggő gráf, akkor $G$-ben bármely két leghosszabb útnak van közös csúcsa! Igaz-e az állítás nem összefüggő gráfra is?

**Megoldás.**

### 1. Összefüggő gráfra igaz

Jelölje $L$ a $G$ gráfban található leghosszabb egyszerű utak hosszát (élszámát; ha $n = 1$, $L = 0$ és az egyetlen csúcs közös; tegyük fel $L \ge 1$).
Tegyük fel indirekt, hogy létezik két olyan $L$ hosszúságú egyszerű út, $P$ és $Q$, amelyeknek **nincs közös csúcsa** ($V(P) \cap V(Q) = \emptyset$).

1. Mivel $G$ összefüggő, létezik út $P$ csúcsai és $Q$ csúcsai között. Válasszunk az összes olyan út közül, amely $P$-ből indul és $Q$-ba érkezik, egy **legrövidebb** $R$ utat!
   Legyen $R$ kezdőpontja $p \in V(P)$, végpontja pedig $q \in V(Q)$.
   *Fontos tulajdonság:* Az $R$ minimalitása miatt $R$ egyetlen *belső* csúcsa sem esik sem $P$-be, sem $Q$-ba (ha ugyanis egy belső csúcsa $P$-ben vagy $Q$-ban volna, onnan vagy odáig egy rövidebb összekötő utat kapnánk)! Továbbá $V(P) \cap V(Q) = \emptyset$ miatt $p \neq q$, így $R$ hossza $|E(R)| \ge 1$.
2. A $p$ csúcs a $P$ utat két szakaszra vágja (az egyik lehet $0$ hosszú, ha $p$ végpont), amelyek hosszának összege $L$. Ezért a két szakasz közül a hosszabbik — jelölje ezt $P'$ — legalább fél hosszúságú:
   $$|E(P')| \ge \frac{L}{2}.$$
3. Hasonlóan, a $q$ csúcs a $Q$ utat két szakaszra osztja, és a hosszabbik — jelölje $Q'$ — szintén legalább $\frac{L}{2}$ hosszú:
   $$|E(Q')| \ge \frac{L}{2}.$$
4. Fűzzük össze a $P'$ szakaszt (a végétől $p$-ig), az $R$ összekötő utat ($p$-től $q$-ig) és a $Q'$ szakaszt ($q$-tól a végéig)!
   - Mivel $P' \subseteq P$, $Q' \subseteq Q$, és $R$ belső csúcsai kívül esnek $P \cup Q$-n, az összefűzött $P' + R + Q'$ séta **egyszerű út** (egyetlen csúcsa sem ismétlődik)!
   - Ennek az új útnak a hossza:
     $$|E(P')| + |E(R)| + |E(Q')| \ge \frac{L}{2} + 1 + \frac{L}{2} = L + 1 > L.$$
   Ez ellentmond annak, hogy $L$ volt a leghosszabb egyszerű út hossza $G$-ben!

Tehát bármely két leghosszabb útnak van közös csúcsa. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt}
]
  \draw[draw=black!35, thick] (0, 1.2) -- (1.8, 1.2);
  \draw[very thick, blue!80!black] (1.8, 1.2) -- node[above, font=\scriptsize] {$P'$ ($\ge L/2$)} (4.5, 1.2);
  \draw[draw=black!35, thick] (0, 0) -- (2.2, 0);
  \draw[very thick, blue!80!black] (2.2, 0) -- node[below, font=\scriptsize] {$Q'$ ($\ge L/2$)} (4.5, 0);
  \draw[very thick, red!80!black] (1.8, 1.2) -- node[left, font=\scriptsize] {$R$ ($\ge 1$)} (2.2, 0);
  \node[pt] at (0, 1.2) {}; \node[pt] at (4.5, 1.2) {};
  \node[pt] at (0, 0) {}; \node[pt] at (4.5, 0) {};
  \node[pt, fill=red!25, label=above:{\scriptsize $p$}] at (1.8, 1.2) {};
  \node[pt, fill=red!25, label=below:{\scriptsize $q$}] at (2.2, 0) {};
  \node[left] at (-0.2, 1.2) {\small $P$:};
  \node[left] at (-0.2, 0) {\small $Q$:};
\end{tikzpicture}
\end{adjustbox}
\end{center}

### 2. Nem összefüggő gráfra NEM igaz

*Ellenpélda:* Vegyünk két diszjunkt élt ($G = K_2 \cup K_2$, azaz $4$ csúcs és $2$ független él). Mindkét él egy $1$ hosszú leghosszabb út $G$-ben, és nincs közös csúcsuk!

::: elmelet
**Elméleti háttér — az útfelezős extremális érv.**
A bizonyítás klasszikus mintapéldája az **indirekt szélsőérték-bővítésnek**: feltesszük két diszjunkt maximum létezését, és a félbevágott feleik összekötésével még nagyobbat építünk. Érdekesség, hogy bár *bármely két* leghosszabb útnak van közös csúcsa, az már **nem** igaz, hogy *minden* leghosszabb útnak van egy *egyetlen* közös csúcsa (azaz $3$ leghosszabb út metszete már lehet üres — bár sokáig nyitott Gallai-sejtés volt!).
:::

---

## 67. feladat

Van-e olyan egyszerű gráf, amelyben a csúcsok foka

a) $3, 3, 3, 2, 2, 2, 1, 1, 1$? b) $6, 6, 5, 4, 4, 3, 2, 2, 1$? c) $7, 7, 7, 6, 6, 6, 5, 5, 5$? d) $1, 3, 3, 4, 5, 6, 6$?

e) $5, 2, 2, 2, 1$? f) $5, 5, 2, 2, 1, 1$? g) $6, 6, 6, 6, 3, 3, 2, 2$?

**Megoldás.**

A fokszámsorozatok eldöntéséhez a **kézfogási lemmát** (páros összeg), a **maximális fokszámot** ($d_i \le n - 1$), a **Havel–Hakimi-algoritmust** és az **Erdős–Gallai-egyenlőtlenségeket** használjuk.

### (a) $3, 3, 3, 2, 2, 2, 1, 1, 1$: VAN
Fokszámösszeg: $9 + 6 + 3 = 18$ (páros), $n = 9$.
Alkalmazzuk a **Havel–Hakimi-algoritmust** (elhagyjuk az első $d_1$ csúcsot, a következő $d_1$ csúcs fokából $1$-et levonunk, és csökkenő sorrendbe rendezzük):
$$(\mathbf{3}, 3, 3, 2, 2, 2, 1, 1, 1) \longrightarrow (2, 2, 1, 2, 2, 1, 1, 1) \stackrel{\text{rend.}}{=} (\mathbf{2}, 2, 2, 2, 1, 1, 1, 1)$$
$$\longrightarrow (1, 1, 2, 1, 1, 1, 1) \stackrel{\text{rend.}}{=} (\mathbf{2}, 1, 1, 1, 1, 1, 1) \longrightarrow (0, 0, 1, 1, 1, 1) \stackrel{\text{rend.}}{=} (1, 1, 1, 1, 0, 0).$$
A kapott $(1, 1, 1, 1, 0, 0)$ sorozat nyilván realizálható (két független él + két izolált csúcs), így a Havel–Hakimi-tétel szerint az eredeti sorozat is realizálható!
*Konkrét konstrukció:* Egy $C_6$ kör minden második csúcsára ragasszunk egy-egy függő élt (levelet): ekkor a körön $3$ csúcs foka $3$, $3$ csúcs foka $2$, és a $3$ levél foka $1$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % C6 csucsai
  \foreach \i in {1,...,6} {
    \node[v] (c\i) at ({(\i-1)*60}:1.4) {};
  }
  \draw[thick] (c1) -- (c2) -- (c3) -- (c4) -- (c5) -- (c6) -- (c1);

  % 3 fuggo el (1, 3, 5 csucsokhoz)
  \node[v, label=right:{$1$}] (l1) at (0:2.5) {};
  \node[v, label=above left:{$1$}] (l3) at (120:2.5) {};
  \node[v, label=below left:{$1$}] (l5) at (240:2.5) {};
  \draw[thick] (c1) -- (l1);
  \draw[thick] (c3) -- (l3);
  \draw[thick] (c5) -- (l5);

  % Fokszam feliratok a belso csucsokra
  \node[font=\scriptsize, left=2pt] at (c1) {$3$};
  \node[font=\scriptsize, below left] at (c2) {$2$};
  \node[font=\scriptsize, below right] at (c3) {$3$};
  \node[font=\scriptsize, right=2pt] at (c4) {$2$};
  \node[font=\scriptsize, above right] at (c5) {$3$};
  \node[font=\scriptsize, above left] at (c6) {$2$};
\end{tikzpicture}
\end{adjustbox}
\end{center}

### (b) $6, 6, 5, 4, 4, 3, 2, 2, 1$: NINCS
Számoljuk össze a fokokat:
$$6 + 6 + 5 + 4 + 4 + 3 + 2 + 2 + 1 = 33,$$
ami **páratlan**! A kézfogási lemma szerint ilyen gráf nem létezhet.

### (c) $7, 7, 7, 6, 6, 6, 5, 5, 5$: VAN
Itt $n = 9$ csúcs van, a fokok nagyok! Váltsunk át a **komplementer gráf** ($\overline{G}$) fokszámaira: minden $d_i$ helyett $\overline{d}_i = (n - 1) - d_i = 8 - d_i$ adódik!
Az eredeti $(7, 7, 7, 6, 6, 6, 5, 5, 5)$ sorozat komplementer fokszámai:
$$(1, 1, 1,\ 2, 2, 2,\ 3, 3, 3).$$
Ez pontosan az **a)** részben már igazolt $(3, 3, 3, 2, 2, 2, 1, 1, 1)$ sorozat (csak fordított sorrendben)!
Mivel van ilyen $\overline{G}$ egyszerű gráf (az alábbi ábrán például két diszjunkt háromszög, ahol az egyikhez $3$ függő él csatlakozik), ennek komplementere, $G = \overline{\overline{G}}$, pontosan a keresett egyszerű gráf.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\scriptsize}
]
  % 1. haromszog + 3 fuggo el (fokok: 3,3,3 es 1,1,1)
  \begin{scope}[xshift=0cm]
    \node[v] (t1) at (90:0.9) {$3$};
    \node[v] (t2) at (210:0.9) {$3$};
    \node[v] (t3) at (330:0.9) {$3$};
    \draw[thick] (t1) -- (t2) -- (t3) -- (t1);
    \node[v] (l1) at (90:1.9) {$1$};
    \node[v] (l2) at (210:1.9) {$1$};
    \node[v] (l3) at (330:1.9) {$1$};
    \draw[thick] (t1) -- (l1); \draw[thick] (t2) -- (l2); \draw[thick] (t3) -- (l3);
  \end{scope}
  % 2. haromszog (fokok: 2,2,2)
  \begin{scope}[xshift=4.2cm]
    \node[v] (s1) at (90:0.9) {$2$};
    \node[v] (s2) at (210:0.9) {$2$};
    \node[v] (s3) at (330:0.9) {$2$};
    \draw[thick] (s1) -- (s2) -- (s3) -- (s1);
  \end{scope}
  \node at (2.1, -1.6) {\scriptsize A $\overline{G}$ komplementer gráf realizációja $(3,3,3,2,2,2,1,1,1)$ fokszámokkal};
\end{tikzpicture}
\end{adjustbox}
\end{center}

### (d) $1, 3, 3, 4, 5, 6, 6$: NINCS
Itt $n = 7$ csúcs van, és szerepel benne **két darab $6$-odfokú** csúcs! Egy $7$ csúcsú egyszerű gráfban egy $6$-odfokú csúcs az összes többi csúccsal össze van kötve, tehát ha kettő is van belőle, minden másik csúcs össze van kötve mindkettővel $\implies$ minden csúcs foka legalább $2$ kell legyen! Ezért az $1$-es fokszám lehetetlen.

### (e) $5, 2, 2, 2, 1$: NINCS
A sorozatban $n = 5$ csúcs van; egy $5$ csúcsú egyszerű gráfban bármely csúcs legfeljebb a többi $4$ csúccsal lehet szomszédos ($\deg \le 4$), így $5$-ödfokú csúcs nem létezhet!

### (f) $5, 5, 2, 2, 1, 1$: NINCS
Itt $n = 6$ csúcs van, és két $5$-ödfokú csúcs is szerepel. Pontosan ugyanúgy, mint a d) részben: a két $5$-ödfokú csúcs mindenkivel szomszédos, ezért egyetlen csúcs foka sem lehet $1$ (minden fok $\ge 2$).

### (g) $6, 6, 6, 6, 3, 3, 2, 2$: NINCS
A csúcsszám $n = 8$, a fokszámösszeg $24 + 10 = 34$ (páros), és $d_i \le 7$, így a naiv feltételek teljesülnek. Nézzük azonban a **4 legnagyobb fokú csúcsot** (Erdős–Gallai-feltétel $k = 4$-re):
- E $4$ csúcs fokainak összege: $6 + 6 + 6 + 6 = 24$.
- Egymás között legfeljebb $\binom{4}{2} = 6$ élt húzhatnak be, ami $2 \cdot 6 = 12$ fokot használ el.
- A maradék $4$ csúcs (amelyek foka $3, 3, 2, 2$) felé még legalább $24 - 12 = 12$ élnek kellene mennie — csakhogy a maradék $4$ csúcs összes fokának összege csak $3 + 3 + 2 + 2 = 10 < 12$!
*(Formálisan az Erdős–Gallai-egyenlőtlenség $k = 4$-re: $24 \le 4 \cdot 3 + \min(3,4) + \min(3,4) + \min(2,4) + \min(2,4) = 12 + 10 = 22$, ellentmondás!)*

::: elmelet
**Elméleti háttér — az Erdős–Gallai-feltétel szemléletes jelentése.**
Miért szól az Erdős–Gallai-feltétel úgy, hogy $\sum_{i=1}^k d_i \le k(k-1) + \sum_{i=k+1}^n \min(d_i, k)$?
Tekintsük a csökkenőbe rendezett csúcsok közül az első $k$-t ($A$ halmaz) és a többi $n - k$-t ($B$ halmaz)! A bal oldalon az $A$-beli csúcsok fokainak összege áll. Hova futhatnak az $A$-ból induló élvégek?
1. Az $A$-n belüli élek mindegyike $2$ élvéget ad $A$-ban, és egy $k$ csúcsú egyszerű gráfban legfeljebb $\binom{k}{2}$ él van, tehát legfeljebb $2\binom{k}{2} = k(k - 1)$ fok fogyhat el $A$-n belül.
2. Minden $B$-beli $v_i$ ($i > k$) csúcsba $A$-ból legfeljebb $d_i$ él mehet (mert ennyi a foka), és legfeljebb $k$ él mehet (mert $A$-ban csak $k$ csúcs van és a gráf egyszerű!), tehát legfeljebb $\min(d_i, k)$ él érkezhet bele $A$-ból!
Ez igazolja az Erdős–Gallai-feltétel **szükségességét**; a mély tétel az, hogy ez (a páros összeggel együtt) **elégséges** is!
:::

---

## 68. feladat

Melyik az a legnagyobb $X$ szám, melyre a $8, 8, 7, 5, 4, 4, 3, 2, 1, X$ számsorozat realizálható egy egyszerű gráf fokszámsorozataként?

**Megoldás.**

**A legnagyobb lehetséges érték $X = 6$.**

1. **Elemi felső becslés és paritás ($X \le 8$, $X$ páros):**
   - A sorozatban $n = 10$ csúcs van, így egyszerű gráfban $X \le 10 - 1 = 9$.
   - A megadott $9$ fok összege: $8 + 8 + 7 + 5 + 4 + 4 + 3 + 2 + 1 = 42$ (páros). A kézfogási lemma miatt a teljes összegnek ($42 + X$-nek) párosnak kell lennie, tehát **$X$ páros**.
   Így $X \le 8$ (jelöltjeink felülről: $8, 6, 4, \dots$).

2. **Az $X = 8$ eset kizárása:**
   Ha $X = 8$, a csökkenő fokszámsorozat:
   $$8, 8, 8, 7, 5, 4, 4, 3, 2, 1.$$
   Vizsgáljuk meg az első $k = 4$ csúcsot (Erdős–Gallai-feltétel $k = 4$-re):
   - A négy legnagyobb fokú csúcs fokösszege: $8 + 8 + 8 + 7 = 31$.
   - Egymás között legfeljebb $\binom{4}{2} = 6$ élt köthetnek be, ami $4 \cdot 3 = 12$ fokot köt le.
   - A többi $6$ csúcs ($5, 4, 4, 3, 2, 1$) mindegyike legfeljebb $\min(d_i, 4)$ élt fogadhat ettől a $4$ csúcstól — tehát az $5$-ödfokú is legfeljebb $4$-et! Az ő befogadóképességük összesen:
     $$\min(5, 4) + \min(4, 4) + \min(4, 4) + \min(3, 4) + \min(2, 4) + \min(1, 4) = 4 + 4 + 4 + 3 + 2 + 1 = 18.$$
   - Összesen tehát a négy csúcs legfeljebb $12 + 18 = 30$ fokot érhet el, de nekik $31$ fok kellene ($31 > 30$)!
   *(Figyeljük meg, hogy a $k = 3$ feltétel éppen teljesült volna: $8+8+8 = 24 \le 3\cdot 2 + (3+3+3+3+3+2+1) = 24$, tehát a $k = 4$-ig kellett elmenni!)*
   Ezért $X = 8$ **nem** realizálható.

3. **Az $X = 6$ eset igazolása (Havel–Hakimi-algoritmussal):**
   Ha $X = 6$, a csökkenő fokszámsorozat: $8, 8, 7, 6, 5, 4, 4, 3, 2, 1$. Futtassuk le a Havel–Hakimi-lépéseket:
   - $(\mathbf{8}, 8, 7, 6, 5, 4, 4, 3, 2, 1) \longrightarrow (7, 6, 5, 4, 3, 3, 2, 1, 1)$
   - $(\mathbf{7}, 6, 5, 4, 3, 3, 2, 1, 1) \longrightarrow (5, 4, 3, 2, 2, 1, 1, 1)$ *(rendezve)* — pontosan: $6-1=5, 5-1=4, 4-1=3, 3-1=2, 3-1=2, 2-1=1, 1-1=0$, és marad az utolsó $1$: $(5, 4, 3, 2, 2, 1, 1, 0)$!
   - $(\mathbf{5}, 4, 3, 2, 2, 1, 1, 0) \longrightarrow (3, 2, 1, 1, 1, 1, 0)$? Nézzük pontosan: $4-1=3, 3-1=2, 2-1=1, 2-1=1, 1-1=0$, és marad $1, 0$, tehát $(3, 2, 1, 1, 1, 0, 0)$!
   - $(\mathbf{3}, 2, 1, 1, 1, 0, 0) \longrightarrow (1, 0, 0, 1, 0, 0) = (1, 1, 0, 0, 0, 0)$.
   Az $(1, 1, 0, 0, 0, 0)$ sorozat egyetlen élből és $4$ izolált csúcsból áll, tehát realizálható! A Havel–Hakimi-tétel értelmében $X = 6$-ra **létezik** a keresett egyszerű gráf.

::: elmelet
**Elméleti háttér — a Havel–Hakimi-tétel bizonyítási alapötlete.**
Miért ekvivalens egy sorozat realizálhatósága a Havel–Hakimi-redukcióéval?
1. *($\Leftarrow$):* Ha a redukált sorozatnak van realizációja $n - 1$ csúcson, hozzáveszünk egy új csúcsot, és összekötjük a megjelölt $d_1$ csúccsal — az új csúcs foka $d_1$, az összekötötteké $1$-gyel nő, így megkapjuk az eredeti sorozatot!
2. *($\Rightarrow$):* Ha az eredeti sorozat realizálható, választható olyan realizációja, amelyben a $d_1$ fokú $v_1$ csúcs éppen a $d_1$ legnagyobb fokú másik csúccsal szomszédos! Ha ugyanis $v_1$ egy kisebb fokú $u$-val szomszédos, de egy nagyobb fokú $w$-vel ($d(w) > d(u)$) nem, akkor $w$-nek van olyan $z$ szomszédja, amely $u$-nak nem szomszédja; a $\{v_1 u, w z\}$ éleket kicserélve $\{v_1 w, u z\}$-re a fokszámok változatlanok maradnak, de $v_1$ szomszédsága feljebb tolódik! Végül $v_1$ törlésével megkapjuk a redukált sorozat realizációját. $\blacksquare$
:::

---

## 69. feladat

Igazold, hogy minden önkomplementer gráf összefüggő és csúcsszáma 4-gyel osztva 0 vagy 1 maradékot ad! *Önkomplementer:* olyan egyszerű gráf, amely izomorf a komplementerével.

**Megoldás.**

Legyen $G$ egy $n$ csúcsú önkomplementer egyszerű gráf, tehát $G \cong \overline{G}$.

### 1. $G$ összefüggő

A **65. feladat** szerint bármely $G$ egyszerű gráfra igaz, hogy $G$ és $\overline{G}$ közül legalább az egyik összefüggő.
Mivel $G$ és $\overline{G}$ izomorfak, az összefüggőség pedig izomorfia-invariáns tulajdonság (vagy egyikük sem összefüggő, vagy mindkettő összefüggő!), ezért **mind $G$, mind $\overline{G}$ összefüggő**. $\blacksquare$

### 2. $n \equiv 0$ vagy $n \equiv 1 \pmod 4$

Egy $n$ csúcsú $K_n$ teljes gráfnak $\binom{n}{2} = \frac{n(n-1)}{2}$ éle van. Mivel $G$ és $\overline{G}$ élhalmaza diszjunkt és uniójuk $E(K_n)$, fennáll:
$$|E(G)| + |E(\overline{G})| = \frac{n(n - 1)}{2}.$$
Mivel $G \cong \overline{G}$, az izomorfia miatt élszámuk egyenlő ($|E(G)| = |E(\overline{G})|$), tehát:
$$2|E(G)| = \frac{n(n - 1)}{2} \implies |E(G)| = \frac{n(n - 1)}{4}.$$
Mivel $|E(G)|$ egész szám, a $4$-nek osztania kell az $n(n - 1)$ szorzatot:
$$4 \mid n(n - 1).$$
Két egymást követő egész szám ($n$ és $n - 1$) közül pontosan az egyik páros, a másik páratlan (így relatív prímek!). Ezért a $2$-es prímtényező mindkét példányának ugyanabba a tényezőbe kell esnie, vagyis:
- vagy $4 \mid n \implies n \equiv 0 \pmod 4$,
- vagy $4 \mid (n - 1) \implies n \equiv 1 \pmod 4$. $\blacksquare$

::: elmelet
**Elméleti háttér — az állítás megfordítása is igaz!**
Meglepő, de igaz, hogy a feltétel megfordítása is fennáll: **minden** $n \equiv 0$ vagy $1 \pmod 4$ pozitív egészhez *létezik* $n$ csúcsú önkomplementer gráf!
- Ha $n = 4k$: osszuk a csúcsokat négy $k$-as csoportra ($A, B, C, D$), ahol $A$ és $D$ klikk, $B$ és $C$ független halmaz, az élek pedig az $A - B$, $B - C$, $C - D$ teljes páros gráfok (ez a $P_4$ felfújt változata: a $P_4$ komplementere önmaga!).
- Ha $n = 4k + 1$: az előbbi konstrukcióhoz vegyünk hozzá egy $v$ csúcsot, és kössük össze $B \cup C$ minden csúcsával ($2k$ él).
:::

---

## 70. feladat

a) Legyen $G$ egy $n$ csúcsú egyszerű gráf, melyben minden pont foka legalább $(n - 1)/2$. Mutassuk meg, hogy $G$ összefüggő! Mutassunk ellenpéldát nem egyszerű $G$ esetén!

b) Legyen $G$ egy $n$ csúcsú egyszerű gráf, melyben bármely két nem szomszédos pont fokszámának összege legalább $n - 1$. Mutassuk meg, hogy $G$ összefüggő. És ha $G$ nem egyszerű?

**Megoldás.**

*(Megjegyzés: Az a) rész pontosan a b) rész speciális esete — hiszen ha minden $v$-re $\deg(v) \ge \frac{n-1}{2}$, akkor bármely két $u, v$-re $\deg(u) + \deg(v) \ge n - 1$! Mindenesetre mindkettő ugyanolyan átlátható közös szomszédos érveléssel bizonyítható.)*

### 1. Az összefüggőség bizonyítása egyszerű gráfra (a) és b) rész)

*(Ha $n = 1$, a gráf egyetlen csúcsból áll, triviálisan összefüggő. Legyen $n \ge 2$.)*
Legyen $u$ és $v$ a $G$ gráf két tetszőleges különböző csúcsa! Azt fogjuk megmutatni, hogy a köztük lévő távolság legfeljebb $2$ (tehát vagy szomszédosak, vagy van közös szomszédjuk)!
- **1. eset:** Ha $u$ és $v$ szomszédosak, akkor az $uv$ él egy $1$ hosszú út köztük.
- **2. eset:** Ha $u$ és $v$ **nem szomszédosak**, akkor:
  - az **a)** rész feltételéből $\deg(u) + \deg(v) \ge \frac{n - 1}{2} + \frac{n - 1}{2} = n - 1$,
  - a **b)** rész feltételéből közvetlenül $\deg(u) + \deg(v) \ge n - 1$.
  Mivel $G$ **egyszerű** gráf, és $uv \notin E(G)$, mind $u$ szomszédai ($N(u)$), mind $v$ szomszédai ($N(v)$) a fennmaradó $V \setminus \{u, v\}$ csúcshalmazba esnek, továbbá $|N(u)| = \deg(u)$ és $|N(v)| = \deg(v)$.
  Mivel azonban $|V \setminus \{u, v\}| = n - 2$, de a két részhalmaz méretének összege
  $$|N(u)| + |N(v)| = \deg(u) + \deg(v) \ge n - 1 > n - 2,$$
  a skatulyaelv (vagy a szitaformula: $|N(u) \cap N(v)| = |N(u)| + |N(v)| - |N(u) \cup N(v)| \ge (n - 1) - (n - 2) = 1$) szerint létezik legalább egy közös szomszédjuk: $w \in N(u) \cap N(v)$!
  Ekkor az $u - w - v$ út összeköti $u$-t és $v$-t.

Mivel bármely két csúcs között vezet út (sőt legfeljebb $2$ hosszú út!), $G$ **összefüggő**. $\blacksquare$

### 2. Ellenpélda nem egyszerű gráfra (mind a)-hoz, mind b)-hez)

Ha a gráf **nem egyszerű** (megengedett a hurokél vagy a párhuzamos él), egyik állítás sem igaz!
- *Legkisebb ellenpélda hurokéllel ($n = 2$):* Legyen $V = \{u, v\}$, az élek pedig egy-egy hurokél $u$-n és $v$-n (és nincs $uv$ él)! Ekkor $\deg(u) = \deg(v) = 2 \ge \frac{2-1}{2} = \frac{1}{2}$, valamint az egyetlen nem szomszédos párra $\deg(u) + \deg(v) = 4 \ge 1 = n - 1$ — mégis $2$ komponensű (nem összefüggő)!
- *Ellenpélda hurokél nélkül, csak többszörös élekkel ($n = 4$):* Két diszjunkt élpár, amelyben mindkét él meg van duplázva ($2$ párhuzamos él $u_1, u_2$ között és $2$ párhuzamos él $v_1, v_2$ között). Ekkor minden csúcs foka $2 \ge \frac{4-1}{2} = 1{,}5$ és bármely két nem szomszédos fokösszege $4 \ge 3$, mégsem összefüggő!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.0,
  v/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  \node[v, label=below:{\scriptsize $\deg(u)=2$}] (u) at (0, 0) {$u$};
  \node[v, label=below:{\scriptsize $\deg(v)=2$}] (v) at (2.6, 0) {$v$};
  \draw[thick] (u) to[out=135, in=45, looseness=10] (u);
  \draw[thick] (v) to[out=135, in=45, looseness=10] (v);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — miért bukik meg a bizonyítás nem egyszerű gráfokra, és éles-e a korlát?**
1. Egyszerű gráfban $|N(u)| = \deg(u)$, míg hurok- és párhuzamos élekkel $|N(u)|$ jóval kisebb lehet $\deg(u)$-nál — ezért a $|N(u)| + |N(v)| \ge n - 1$ becslés már nem következik a fokszámokból!
2. Az $n - 1$ korlát **teljesen éles**: páros $n = 2m$ esetén a két diszjunkt $K_m$ klikkből álló gráfban minden csúcs foka $m - 1 = \frac{n}{2} - 1$ (és két nem szomszédos csúcs fokösszege $n - 2$), a gráf mégsem összefüggő! (Figyeljük meg a kapcsolatot az **Ore-tétellel** is: $\deg(u) + \deg(v) \ge n - 1 \implies$ összefüggő, míg $\ge n \implies$ Hamilton-kör!)
:::

---

## 71. feladat

Adott négy darab egyenként ötcsúcsú fa, négy páronként diszjunkt csúcshalmazon. A négy fában szereplő összesen 20 csúcs közül néhány összekötésével hány különböző módon egészíthető ki ez a négy fa egyetlen nagy fává, ha a csúcsokat címkézettnek tekintjük?

**Megoldás.**

**$5^4 \cdot 20^2 = 250\,000$ féleképpen.**

1. **Szerkezeti elemzés:**
   A kiinduló gráf $4$ darab $5$ csúcsú komponensből álló erdő, amelynek $n = 20$ csúcsa és $4 \cdot 4 = 16$ éle van.
   Egy $20$ csúcsú fának $19$ éle van, ezért pontosan $19 - 16 = \mathbf{3}$ új élt kell behúznunk!
   Ha a $4$ komponensét ($T_1, T_2, T_3, T_4$) egy-egy „szupercsúccsá” húzzuk össze (zsugorítjuk), akkor a behúzott $3$ él pontosan akkor alkot az egész gráfból egyetlen fát, ha ezek az új élek a $\{T_1, T_2, T_3, T_4\}$ négy szupercsúcson egy **fát** ($S$) alkotnak! (Ha az összehúzott gráfban kör vagy izolált szupercsúcs lenne, a $20$ csúcsú gráfban is volna kör, illetve nem volna összefüggő.)

2. **1. módszer — a Prüfer-kód és a multinomiális tétel segítségével (általános képlet):**
   Igazoljuk általánosan is: ha $k$ darab diszjunkt komponensünk van rendre $n_1, n_2, \dots, n_k$ címkézett csúccsal (összesen $n = \sum_{i=1}^k n_i$ csúcs), akkor a komponenseket egyetlen fává kiegészítő $(k - 1)$ élű halmazok száma:
   $$n_1 n_2 \cdots n_k \cdot n^{k - 2}.$$
   *Bizonyítás:*
   - Rögzítsük először a szupercsúcsok közötti $S$ fát! Ha $S$-ben a $T_i$ szupercsúcs fokszáma $d_i$ ($d_i \ge 1$, $\sum_{i=1}^k d_i = 2k - 2$), akkor az adott $(d_1, \dots, d_k)$ fokszámsorozatú $S$ fák száma a Prüfer-kódból **$\frac{(k - 2)!}{(d_1 - 1)!\cdots(d_k - 1)!}$** (mivel a $k - 2$ hosszú kódban az $i$ címke pontosan $d_i - 1$-szer szerepel!).
   - Egy rögzített $S$ fa esetén minden $S$-beli $\{T_i, T_j\}$ élhez meg kell választanunk a valódi végpontokat $T_i$-ben és $T_j$-ben ($n_i$-féleképpen $T_i$-ből, $n_j$-féleképpen $T_j$-ből). Mivel $T_i$-ből pontosan $d_i$ darab új él indul, $T_i$-ben a végpontokat $n_i^{d_i}$-féleképpen választhatjuk ki (egy csúcsra több új él is illeszkedhet!).
   - Összegezve az összes lehetséges $(d_1, \dots, d_k)$ fokszámsorozatra — vezessük be az $e_i := d_i - 1 \ge 0$ jelölést, ekkor $\sum_{i=1}^k e_i = (2k - 2) - k = k - 2$:
     $$\sum_{\substack{d_1 + \dots + d_k = 2k - 2 \\ d_i \ge 1}} \frac{(k - 2)!}{\prod_{i=1}^k (d_i - 1)!} \prod_{i=1}^k n_i^{d_i} = \left(\prod_{i=1}^k n_i\right) \sum_{e_1 + \dots + e_k = k - 2} \frac{(k - 2)!}{e_1! \cdots e_k!} n_1^{e_1} \cdots n_k^{e_k}.$$
   - A **multinomiális tétel** szerint a jobb oldali összeg pontosan $(n_1 + n_2 + \dots + n_k)^{k-2} = n^{k-2}$! Így a kiegészítések száma:
     $$n_1 n_2 \cdots n_k \cdot n^{k - 2}. \ \blacksquare$$

   Behelyettesítve $k = 4$, $n_1 = n_2 = n_3 = n_4 = 5$ és $n = 20$ értékeket:
   $$5^4 \cdot 20^{4-2} = 625 \cdot 400 = \mathbf{250\,000}.$$

3. **2. módszer — közvetlen esetszétválasztással $k = 4$-re (ellenőrzés):**
   A $4$ szupercsúcson Cayley tétele szerint $4^2 = 16$ fa van, két alakban:
   - **Csillag ($K_{1,3}$):** $4$ lehetőség (melyik komponens a középpont). A középpontból induló $3$ él végpontja $5^3$-féle, a $3$ levélkomponensben $5^3$-féle: $4 \cdot 5^6 = 4 \cdot 15\,625 = 62\,500$.
   - **Út ($P_4$):** $\frac{4!}{2} = 12$ lehetőség (irányítatlan utak száma $4$ csúcson). A két belső komponensben $5^2 \cdot 5^2$, a két szélsőben $5 \cdot 5$ végpontválasztás: $12 \cdot 5^6 = 12 \cdot 15\,625 = 187\,500$.
   Összesen: $62\,500 + 187\,500 = 16 \cdot 5^6 = \mathbf{250\,000}$. ✓

::: elmelet
**Elméleti háttér — az általánosított Cayley-formula.**
Ha $k = n$ és minden komponens $1$ csúcsú ($n_1 = \dots = n_n = 1$), a fenti formula visszaadja a klasszikus Cayley-tételt ($1 \cdot n^{n-2} = n^{n-2}$). A bizonyításból az is leolvasható, hogy egy $n$ csúcsú címkézett fában egy adott $k$ komponensű erdőt pontosan $n_1 \cdots n_k \cdot n^{k-2}$ feszítőfa tartalmaz részgráfként! (Összevetésként lásd a *Gyakorló (2. ZH előtt)* 1. feladatát, ahol további feltételként kikötöttük, hogy minden csúcsra legfeljebb egy új él illeszkedhet.)
:::

---

## 72. feladat (házi feladat)

Elhelyezhető-e 15 ló egy $100 \times 100$-as sakktáblára úgy, hogy mindegyik

a) pontosan három másik lovat üssön?

b) pontosan kettő másik lovat üssön?

**Megoldás.**

Tekintsük az adott elhelyezéshez tartozó $G$ **ütési gráfot**: a csúcsok a $15$ ló (huszár), és két ló között akkor van él, ha egy huszárlépésnyire állnak egymástól (ütik egymást). Ez egy $15$ csúcsú **egyszerű** gráf.

### (a) Mindegyik pontosan $3$ másikat üt: NEM helyezhető el

Ha minden ló pontosan $3$ másikat ütne, akkor $G$ minden csúcsának foka $3$ volna ($3$-reguláris gráf $15$ csúcson).
A csúcsok fokszámának összege ebben az esetben:
$$\sum_{v \in V} \deg(v) = 15 \cdot 3 = 45,$$
ami **páratlan**, ellentmondásban a kézfogási lemmával ($\sum \deg(v) = 2|E|$ mindig páros)! Tehát **nem** helyezhető el így $15$ ló.

### (b) Mindegyik pontosan $2$ másikat üt: NEM helyezhető el

Ha minden ló pontosan $2$ másikat ütne, akkor $G$ minden csúcsának foka $2$ volna ($2$-reguláris egyszerű gráf $15$ csúcson).
1. **A $2$-reguláris gráfok szerkezete:** Egy véges, egyszerű, $2$-reguláris gráf minden összefüggő komponense egy **egyszerű kör** ($C_{m_1}, C_{m_2}, \dots, C_{m_r}$)! (Valóban: induljunk el bármely csúcsból és kövessük az éleket — mivel minden fok $2$, nem akadunk el, és amint először visszatérünk egy már érintett csúcsba, az csak a kiinduló csúcs lehet, bezárva egy kört.)
2. **A huszárgráf párossága:** Színezzük a $100 \times 100$-as táblát sakktáblaszerűen feketére és fehérre! Mivel a lóugrás koordináta-összege $(\pm 1 \pm 2)$ mindig páratlan, a ló minden lépése egy fekete és egy fehér mező között fut — vagyis a $G$ gráf **páros gráf**!
3. **Körök hossza páros gráfban:** Egy páros gráfban bármely kör csúcsainak színe felváltva fekete–fehér–fekete–..., ezért **minden kör hossza (csúcsszáma) páros**!
4. **Ellentmondás a csúcsszámmal:** Mivel $G$ diszjunkt páros körök uniója ($m_1, \dots, m_r$ mind párosak), az összes csúcs száma:
   $$15 = m_1 + m_2 + \dots + m_r$$
   csupa páros szám összege, ami páros kellene legyen — csakhogy $15$ **páratlan**! Ellentmondás!

Tehát sem $3$-as, sem $2$-es ütésszámmal **nem** helyezhető el $15$ ló a sakktáblán. $\blacksquare$

::: elmelet
**Elméleti háttér — a páros gráfok jellemzési tétele (Kőnig-tétel előzménye).**
Egy gráf akkor és csak akkor páros ($2$-színezhető), ha **nem tartalmaz páratlan hosszúságú kört**.
- ($\Rightarrow$): Ha $G$ $2$-színezhető, bármely körön haladva a két szín váltakozik, így a kezdőszínbe való visszatéréshez páros sok lépés kell.
- ($\Leftarrow$): Ha nincs páratlan kör, komponensenként rögzítünk egy $r$ gyökércsúcsot, és az $r$-től mért legrövidebb távolság paritása szerint színezzük a csúcsokat: ha két azonos színű (azonos távolság-paritású) csúcs között lenne él, akkor az $r$-ből hozzájuk vezető két legrövidebb út az éllel együtt páratlan zárt sétát, így páratlan kört tartalmazna!
Ezért egy páros gráf $2$-reguláris részgráfjaiban (diszjunkt köreiben) az össz-csúcsszám mindig páros.
:::

---

## 73. feladat (házi feladat)

Legyen $k \ge 2$. Az $n$ csúcsú $G$ egyszerű gráfnak legalább $(k - 1)n$ éle van. Bizonyítsd be, hogy ekkor van $G$-ben legalább $k + 1$ hosszú kör.

**Megoldás.**

*(Megjegyzés: Mivel $G$ egyszerű, $k \ge 2$-re $e \le \binom{n}{2}$ és $e \ge (k-1)n \implies \frac{n(n-1)}{2} \ge (k-1)n \implies n \ge 2k - 1 \ge 3$ automatikusan teljesül!)*

A 64. b) feladatban már bebizonyítottuk: ha egy véges egyszerű gráfban *minden* csúcs foka legalább $k$ ($\delta \ge k$), akkor van benne legalább $k + 1$ hosszú kör. Itt azonban nem minden csúcs foka nagy, csak az *átlagos fok* nagy ($\frac{2e}{n} \ge 2k - 2$)! A trükk az, hogy **megtisztítjuk** a gráfot a kis fokú csúcsoktól!

**1. lépés: A kis fokú csúcsok ismételt elhagyása („lefejtés”).**
Alkalmazzuk a következő eljárást:
- Induljunk a $G_0 = G$ gráfból.
- Amíg az aktuális $G_i$ gráfban **van olyan csúcs, amelynek foka az aktuális $G_i$ gráfban legfeljebb $k - 1$** ($\deg_{G_i}(v) \le k - 1$), töröljük ezt a $v$ csúcsot és az összes rá illeszkedő élt, és nevezzük a kapott gráfot $G_{i+1}$-nek!

**2. lépés: Nem fogyhat el a gráf ($H$ nem üres)!**
Tegyük fel indirekt, hogy az eljárás az összes csúcsot elhagyja (tehát $n$ lépés után az üres gráfhoz jutunk)!
Számoljuk össze, legfeljebb hány élet törölhettünk az $n$ lépés során:
- Az első $n - 1$ lépés mindegyikében legfeljebb $k - 1$ élt töröltünk.
- Az utolsó ($n$-edik) lépésben az egyetlen megmaradt csúcsnak már $0$ éle van (hiszen egyszerű gráf!), tehát ekkor $0$ élt törlünk!
*(Sőt: valójában már az utolsó $k$ csúcs törlésekor legfeljebb $(k-1)+(k-2)+\dots+0 = \binom{k}{2}$ él törölhető, de nekünk elég az utolsó $0$ is!)*
Így az összes törölt él száma legfeljebb:
$$(n - 1)(k - 1) + 0 = (k - 1)n - (k - 1) < (k - 1)n \le |E(G)|$$
(hiszen $k \ge 2 \implies k - 1 \ge 1$)!
Ez ellentmondás: nem tudtuk eltüntetni az összes élt, tehát **az eljárásnak meg kell állnia egy nem üres $H$ részgráfnál**!

**3. lépés: A 64. b) feladat alkalmazása $H$-ra.**
Mivel az eljárás leállt $H$-nál, $H$-ban már nincs legfeljebb $(k - 1)$-edfokú csúcs — azaz a $H$ egyszerű, véges (és nem üres) gráfban **minden csúcs foka legalább $k$**!
A **64. b)** feladat szerint ekkor $H$-ban — és így a $G$ gráfban is — létezik legalább $k + 1$ csúcsú (vagyis legalább $k + 1$ hosszú) egyszerű kör! $\blacksquare$

::: elmelet
**Elméleti háttér — degeneráltság (magas minimális fokú mag / $k$-core).**
Egy gráf **$k$-magja ($k$-core)** az a maximális feszített részgráf, amelyben minden csúcs foka legalább $k$; pontosan ezt kapjuk meg a $< k$ fokú csúcsok ismételt lefejtésével! A bizonyítás pontosan azt mutatja, hogy ha egy $n$ csúcsú egyszerű gráfban nincs $k$-mag (vagyis $(k-1)$-degenerált a gráf), akkor éleinek száma legfeljebb $(k - 1)n - \binom{k}{2} < (k - 1)n$. Ez a lefejtési módszer az egyik leggyakoribb technika az extremális gráfelméletben!
:::

---

## 74. feladat (házi feladat)

Egy összefüggő gráfban minden fokszám páros. Bizonyítsd be, hogy ha kitöröljük egy élét, továbbra is összefüggő marad.

**Megoldás.**

*(Vagyis egy összefüggő, csupa páros fokú gráfban nincs híd / elvágó él.)*

Legyen $G = (V, E)$ összefüggő gráf, amelyben minden csúcs foka páros, és töröljünk ki belőle egy tetszőleges $e = \{u, v\}$ élt!
- Ha $e$ **hurokél** ($u = v$), akkor törlése nyilván nem szüntet meg semmilyen két különböző csúcs közötti utat, így $G - e$ összefüggő marad.
- Legyen most $u \neq v$. Tegyük fel indirekt, hogy $G - e$ **nem összefüggő**!

**1. bizonyítás (komponensenkénti paritással — a kézfogási lemma alkalmazása):**
Mivel $G$ összefüggő volt, és csak egyetlen $e = uv$ élt töröltünk, a $G - e$ gráfnak pontosan két összefüggő komponense keletkezik: az egyikben $u$ van (jelölje $C_u$), a másikban $v$ van (jelölje $C_v$, ahol $C_u \cap C_v = \emptyset$).
Vizsgáljuk meg a csúcsok fokszámát a $C_u$ komponensben (mint önálló véges gráfban):
- Az $u$ csúcsról pontosan egyetlen élt (az $e$ élt) töröltük, így $C_u$-ban a foka:
  $$\deg_{C_u}(u) = \deg_G(u) - 1,$$
  ami **páratlan** (mivel $\deg_G(u)$ páros volt).
- A $C_u$ komponens összes többi $w \neq u$ csúcsáról egyetlen él sem törlődött, így fokszámuk változatlanul **páros**: $\deg_{C_u}(w) = \deg_G(w)$.

Következésképpen a $C_u$ gráfban **pontosan egyetlen ($1$ db)** páratlan fokú csúcs található (maga $u$). Ez azonban ellentmond a kézfogási lemma paritáskövetkezményének (62. b) feladat), amely szerint *minden* véges gráfban **páros sok** páratlan fokú csúcsnak kell lennie!
Tehát $G - e$ szükségképpen **összefüggő**. $\blacksquare$

**2. bizonyítás (Euler-vonal segítségével):**
Mivel $G$ összefüggő és minden csúcsának foka páros, Euler tétele szerint van benne zárt Euler-vonal (amely a gráf minden élét pontosan egyszer járja be, és így érint minden csúcsot, hiszen összefüggő). Ha ebből a zárt vonalból elhagyjuk az $e = uv$ élt, a visszamaradó szakasz egy nyílt Euler-vonal $u$ és $v$ között $G - e$-ben, amely továbbra is tartalmazza a gráf összes csúcsát — tehát $G - e$ összefüggő! $\blacksquare$

::: elmelet
**Elméleti háttér — miért nincs híd Euler-gráfban?**
Általánosan, ha egy él elvág egy gráfot két ($A$ és $B$) oldalra úgy, hogy az az egyetlen $A$ és $B$ közötti él, akkor az $A$ részgráf fokszámösszegében $e$ egyszeres ($1$) hozzájárulást ad, míg a többi $A$-beli él kétszerest ($2$):
$$\sum_{w \in A} \deg_G(w) = 2|E(G[A])| + 1 \equiv 1 \pmod 2!$$
Tehát egy vágóél (híd) két oldalán fekvő csúcshalmazokban az eredeti fokszámok összege **mindig páratlan**, így mindkét oldalon kell lennie páratlan fokú csúcsnak! Ha minden csúcs foka páros, akkor egyetlen él törlésével sosem szakadhat szét a gráf — általánosabban, minden vágáson páros sok élnek kell átmennie.
:::
