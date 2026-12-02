# Kombinatorika 1 – 5. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Fák és erdők élszáma:** Egy $n$ csúcsú fa ($n \ge 1$) éleinek száma $n - 1$. Általánosabban, egy $n$ csúcsú, $k$ összefüggő komponensű körmentes gráf (erdő) éleinek száma $n - k$.
- **Prüfer-kód és Cayley-tétel:**
  - *Kódolás:* Egy $n \ge 2$ csúcsú, $\{1, 2, \dots, n\}$-nel számozott fából $(n - 2)$-szer egymás után letépjük az aktuális **legkisebb sorszámú levelet**, és felírjuk az egyetlen **szomszédját**. Az így kapott $n - 2$ hosszú sorozat a fa Prüfer-kódja.
  - *Tulajdonság:* Az $i \in \{1, \dots, n\}$ csúcs pontosan $\deg(i) - 1$-szer szerepel a kódban. Speciálisan a levelek pontosan azok a csúcsok, amelyek **nem** szerepelnek a kódban.
  - *Dekódolás:* Minden lépésben a még fel nem használt csúcsok közül a legkisebb olyan csúcsot, amely a kód **hátralévő** részében nem szerepel, összekötjük a hátralévő kód első elemével (majd az elemet elhagyjuk). A végén megmaradó két csúcsot összekötjük (ezek egyike mindig $n$).
  - *Cayley-tétel:* A Prüfer-kód bijekció az $\{1, \dots, n\}$ csúcshalmazú számozott fák és az $[n]^{n-2}$ sorozatok között, így a számozott fák száma $n^{n-2}$. (Adott $d_1, \dots, d_n \ge 1$, $\sum d_i = 2n - 2$ fokszámsorozattal $\frac{(n-2)!}{(d_1-1)!\cdots(d_n-1)!}$ számozott fa van.)
- **Minimális súlyú feszítőfa és Kruskal-algoritmus:**
  - *Feszítőfa:* Egy összefüggő $G$ gráf olyan feszítő részgráfja, amely fa.
  - *Kruskal-algoritmus:* Az éleket súly szerint növekvő sorrendbe állítjuk, és sorban bevesszük mindazokat, amelyek a már beválasztottakkal nem zárnak be kört. Az eredmény mindig minimális összsúlyú feszítőfa, és **minden** minimális feszítőfa előállítható így az azonos súlyú élek alkalmas sorrendjével.
  - *Erős ekvivalencia:* Két minimális feszítőfában minden $w$ súlyú él ugyanannyiszor fordul elő.
- **Színezés és szélsőérték-elv:** Helyi optimalitással (a „rossz” élek számának maximalizálásával/minimalizálásával) gyakran igazolhatók globális fok- és élfeltételek.

---

## 75. feladat

Adott egy véges egyszerű gráf. Mutasd meg, hogy a csúcsai két színnel színezhetőek úgy, hogy az élek legalább fele különböző színű csúcsokat kössön össze.

**Megoldás.**

*(Megjegyzés: Ha $|E| = 0$, az állítás triviálisan teljesül. Legyen a két szín piros és kék.)*

Nevezzünk egy élt **jónak**, ha a két végpontja különböző színű, és **rossznak**, ha a két végpontja azonos színű. Minden színezésben $J + R = |E|$, ahol $J$ a jó élek, $R$ a rossz élek száma; azt kell belátnunk, hogy van olyan színezés, amelyre $J \ge \frac{|E|}{2}$ (azaz $J \ge R$).

**1. bizonyítás (szélsőérték-elvvel — maximális jó élszámú színezés):**
1. **Szélsőérték létezése:** Mivel a gráf véges ($n$ csúcs), a csúcsok $2$-színezéseinek száma véges ($2^n$). Ezért létezik köztük egy olyan $c$ színezés, amelyben a jó élek $J$ száma **maximális**. Megmutatjuk, hogy ez a $c$ színezés teljesíti a feltételt.
2. **Helyi optimalitási feltétel:** Tekintsünk egy tetszőleges $v \in V$ csúcsot! Jelölje $j(v)$ a $v$-re illeszkedő jó élek, $r(v)$ pedig a $v$-re illeszkedő rossz élek számát ($j(v) + r(v) = \deg(v)$).
   Állítjuk, hogy minden csúcsra
   $$j(v) \ge r(v).$$
   *Indoklás:* Ha volna olyan $v$ csúcs, amelyre $r(v) > j(v)$, akkor változtassuk meg egyedül $v$ színét az ellenkezőjére (ha piros volt, legyen kék, és fordítva)! Ezzel a változtatással:
   - a $v$-re illeszkedő eddigi rossz élek (amelyek végpontjai azonosak voltak) most jó élekké válnak ($r(v)$ db új jó él),
   - a $v$-re illeszkedő eddigi jó élek most rosszakká válnak ($j(v)$ db elvesztett jó él),
   - a $v$-re nem illeszkedő élek állapota változatlan marad.
   Így a jó élek új száma $J' = J + r(v) - j(v) > J$ lenne — ami ellentmond annak, hogy $c$-ben a jó élek száma maximális volt! Tehát valóban $j(v) \ge r(v)$ minden $v \in V$-re.
3. **Globális összegzés a kézfogási lemmával:**
   Összegezzük a $j(v) \ge r(v)$ egyenlőtlenséget a gráf összes csúcsára!
   Mivel minden jó élnek pontosan $2$ végpontja van (és a gráf egyszerű, nincs hurokél), minden jó él pontosan $2$-szer számít bele a $\sum_{v \in V} j(v)$ összegbe — és ugyanígy minden rossz él $2$-szer a $\sum_{v \in V} r(v)$ összegbe:
   $$2J = \sum_{v \in V} j(v) \ge \sum_{v \in V} r(v) = 2R \implies J \ge R.$$
   Mivel $J + R = |E|$, ebből $2J \ge J + R = |E|$, vagyis **$J \ge \frac{|E|}{2}$**. $\blacksquare$

**2. bizonyítás (valószínűségi módszerrel — rövid alternatíva):**
Színezzük ki minden egyes csúcsot egymástól függetlenül $\frac{1}{2}$-$\frac{1}{2}$ valószínűséggel pirosra vagy kékre! Minden egyes $e = uv$ él pontosan $\frac{1}{2}$ valószínűséggel kap különböző színű végpontokat (a $(P, K)$ és $(K, P)$ párok a $4$ egyforma valószínűségű kimenetel közül). A linearitás miatt a jó élek számának várható értéke pontosan $\frac{|E|}{2}$, így biztosan létezik legalább egy olyan színezés, amelyben a jó élek száma legalább $\frac{|E|}{2}$. $\blacksquare$

::: elmelet
**Elméleti háttér — a Max-Cut lokális keresési algoritmusa.**
A fenti szélsőérték-bizonyítás egyben egy hatékony **mohó algoritmust** is ad egy nagy páros részgráf (Max-Cut) megtalálására: induljunk tetszőleges $2$-színezésből, és amíg van olyan csúcs, amelynél több a rossz él, mint a jó, színezzük át azt a csúcsot! Mivel minden lépés szigorúan növeli (legalább $1$-gyel) az egész értékű $J$-t, és $J \le |E|$, az algoritmus legfeljebb $|E|$ lépés után megáll — a végeredmény pedig garantáltan eléri az élek legalább felét.
*(Érdemes megjegyezni, hogy még ennél több, $J \ge \frac{|E|}{2} + \frac{n - 1}{4}$ is mindig igaz összefüggő gráfban, az Edwards–Erdős-korlát!)*
:::

---

## 76. feladat

a) Hány éle van annak a 100 csúcsú gráfnak, melynek 5 komponense van, melyek mindegyike fa? Általában hány éle van egy $n$ csúcsú, $k$ komponensű körmentes gráfnak?

b) Mutass két olyan számozott fát, melyek nem azonosak, de izomorfak!

c) Egy fa Prüfer-kódja csupa különböző számot tartalmaz. Hogy néz ki a fa?

**Megoldás.**

### (a) Erdők élszáma: $95$, általánosan $n - k$

Legyen a gráf $n$ csúcsú, körmentes, $k$ összefüggő komponenssel!
Mivel a gráf körmentes, minden összefüggő komponense maga is körmentes és összefüggő, azaz **fa**.
Jelölje az egyes komponensek csúcsszámait $n_1, n_2, \dots, n_k$ (ahol $\sum_{i=1}^k n_i = n$).
Minden $n_i$ csúcsú fának $n_i - 1$ éle van, ezért a teljes gráf éleinek száma:
$$|E| = \sum_{i=1}^k (n_i - 1) = (n_1 + n_2 + \dots + n_k) - k = \mathbf{n - k}.$$
A konkrét esetben $n = 100$ és $k = 5$, így a gráfnak $100 - 5 = \mathbf{95}$ éle van.

### (b) Két különböző, de izomorf számozott fa

Két számozott fa **azonos**, ha csúcshalmazuk megegyezik és pontosan ugyanazok a csúcspárok vannak összekötve bennük (ugyanaz az élhalmazuk). Két fa **izomorf**, ha a csúcsok átszámozásával (egy éltartó bijekcióval) egymásba vihetők.

Válasszuk a $\{1, 2, 3\}$ csúcshalmazon az alábbi két $3$-csúcsú utat ($P_3$):
- **$T_1$:** $1 - 2 - 3$, azaz $E(T_1) = \big\{\{1, 2\},\ \{2, 3\}\big\}$.
- **$T_2$:** $2 - 1 - 3$, azaz $E(T_2) = \big\{\{1, 2\},\ \{1, 3\}\big\}$.

Ellenőrzés:
- **Nem azonosak**, mert $\{2, 3\} \in E(T_1)$, de $\{2, 3\} \notin E(T_2)$ (más a $2$-es csúcs foka is: $T_1$-ben $\deg(2) = 2$, míg $T_2$-ben $\deg(2) = 1$).
- **Izomorfak**, mert a $\varphi(1) = 2$, $\varphi(2) = 1$, $\varphi(3) = 3$ átszámozás éltartó bijekció $T_1$ és $T_2$ között (mindkettő egyetlen $3$ csúcsú út).

*(Megjegyzés: Az összes $3$ csúcsú számozott fa száma a Cayley-tétel szerint $3^{3-2} = 3$, és mind a három $P_3$-mal izomorf, csak más csúcs van középen!)*

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[
  scale=1.0,
  pt/.style={circle, draw=black, fill=white, inner sep=2pt, font=\small}
]
  % 1-2-3 ut
  \begin{scope}[xshift=0cm]
    \node[font=\small\bfseries] at (1, 0.8) {$T_1: E = \{\{1,2\}, \{2,3\}\}$};
    \node[pt] (1) at (0, 0) {1};
    \node[pt] (2) at (1, 0) {2};
    \node[pt] (3) at (2, 0) {3};
    \draw[thick] (1) -- (2) -- (3);
  \end{scope}

  % 2-1-3 ut
  \begin{scope}[xshift=6cm]
    \node[font=\small\bfseries] at (1, 0.8) {$T_2: E = \{\{1,2\}, \{1,3\}\}$};
    \node[pt] (2b) at (0, 0) {2};
    \node[pt] (1b) at (1, 0) {1};
    \node[pt] (3b) at (2, 0) {3};
    \draw[thick] (2b) -- (1b) -- (3b);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

### (c) Csupa különböző elemű Prüfer-kódhoz tartozó fa: egy út ($P_n$)

Legyen a fa csúcsszáma $n \ge 2$ (ha $n = 2$, a kód üres, ami vákuumosan csupa különböző elemű, és a fa $K_2 = P_2$).
A Prüfer-kód hossza $n - 2$, és alapvető tulajdonsága, hogy minden $i \in \{1, \dots, n\}$ csúcs pontosan $\deg(i) - 1$-szer szerepel a kódban.
Ha a kód mind a $n - 2$ eleme **páronként különböző**:
1. A kódban pontosan $n - 2$ különböző csúcs szerepel, és mindegyik **pontosan $1$-szer** — tehát e $n - 2$ csúcs mindegyikének foka $1 + 1 = \mathbf{2}$.
2. A maradék $n - (n - 2) = 2$ csúcs **egyszer sem** szerepel a kódban — tehát e $2$ csúcs foka $0 + 1 = \mathbf{1}$ (levelek).

Milyen az az $n$ csúcsú fa, amelynek két $1$-edfokú csúcsa és $n - 2$ darab $2$-odfokú csúcsa van?
Induljunk el az egyik levélből, és menjünk tovább a $2$-odfokú csúcsokon keresztül, amíg a másik levélbe nem érünk! Mivel minden belső csúcs foka $2$ és a fa összefüggő (és körmentes), ez az eljárás az összes csúcsot bejárja — tehát **a fa pontosan egy $n$ csúcsú út ($P_n$)**!
*(Vigyázat: a Prüfer-kódban szereplő számok sorrendje általában **nem** egyezik meg az úton való sorrenddel! Például a $(2, 1)$ kód az $1, 2, 3, 4$ csúcsokon dekódolva a $3 - 2 - 1 - 4$ utat adja, de a $(1, 2)$ kód a $3 - 1 - 2 - 4$ utat!)*

::: elmelet
**Elméleti háttér — az „azonos” és „izomorf” különbsége, és az utak leszámlálása.**
- A **b)** pont tanulsága, hogy a **Cayley-tétel ($n^{n-2}$)** a *címkézett* (számozott) fákat számolja meg, ahol két fát akkor tekintünk különbözőnek, ha az élhalmazuk eltér. Izomorfia erejéig például $n = 3$-ra csak $1$ fa van ($P_3$), $n = 4$-re $2$ fa ($P_4$ és $K_{1,3}$), míg számozott fából $3^1 = 3$, illetve $4^2 = 16$ van.
- A **c)** pontból azonnal leolvasható, hogy hány számozott **út** van $n$ csúcson ($n \ge 2$): annyi, ahány csupa különböző elemű $n - 2$ hosszú sorozat képezhető az $\{1, \dots, n\}$ halmazból, vagyis $n(n - 1)\cdots 3 = \frac{n!}{2}$! (Összhangban a 79. b) feladattal!)
:::

---

## 77. feladat

Határozd meg az alábbi fák Prüfer-kódját!

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \begin{scope}
    \node[pt, label=above:{4}] (4) at (0, 2) {};
    \node[pt, label=above:{8}] (8) at (1, 2) {};
    \node[pt, label=left:{5}] (5) at (0, 1) {};
    \node[pt, label=above right:{1}] (1) at (1, 1) {};
    \node[pt, label=right:{7}] (7) at (2, 1) {};
    \node[pt, label=left:{6}] (6) at (0, 0) {};
    \node[pt, label=above:{2}] (2) at (1, 0) {};
    \node[pt, label=right:{3}] (3) at (2, 0) {};
    \draw (4) -- (1); \draw (8) -- (1); \draw (5) -- (1); \draw (1) -- (7);
    \draw (5) -- (6); \draw (5) -- (2); \draw (2) -- (3);
  \end{scope}
  \begin{scope}[xshift=5.2cm, yshift=0.6cm]
    \node[pt, label=above:{6}] (6) at (-1, 0.6) {};
    \node[pt, label=below:{5}] (5) at (-1, -0.6) {};
    \node[pt, label=below:{4}] (4) at (0, 0) {};
    \node[pt, label=above:{3}] (3) at (1, 0) {};
    \node[pt, label=right:{7}] (7) at (1, -0.8) {};
    \node[pt, label=below right:{2}] (2) at (2, 0) {};
    \node[pt, label=right:{8}] (8) at (2, -0.8) {};
    \node[pt, label=right:{1}] (1) at (3, 0) {};
    \node[pt, label=right:{9}] (9) at (1.5, 0.8) {};
    \node[pt, label=right:{11}] (11) at (1.0, 1.5) {};
    \node[pt, label=right:{10}] (10) at (2.4, 0.8) {};
    \draw (6) -- (4); \draw (5) -- (4); \draw (4) -- (3); \draw (3) -- (7); \draw (3) -- (2);
    \draw (2) -- (8); \draw (2) -- (1); \draw (2) -- (9); \draw (9) -- (11); \draw (2) -- (10);
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

A Prüfer-kód előállítása lépésenként: amíg több mint $2$ csúcs van, minden lépésben megkeressük az aktuális fa **legkisebb sorszámú levelét** (elsőfokú csúcsát), letépjük a hozzá tartozó éllel együtt, és feljegyezzük a **szomszédját** (azt a csúcsot, amelyhez csatlakozott).

### 1. Bal oldali fa ($n = 8$ csúcs $\implies 6$ hosszú kód)

Olvassuk le az éleket: $\{1, 4\}, \{1, 8\}, \{1, 5\}, \{1, 7\}, \{5, 6\}, \{5, 2\}, \{2, 3\}$.
Kezdeti levelek: $\{3, 4, 6, 7, 8\}$.
1. A legkisebb levél a $3$, szomszédja **$2$**. ($3$-at letépjük; a $2$-es fokszáma $2$-ről $1$-re csökken, így új levél lesz! Levelek: $\{2, 4, 6, 7, 8\}$.)
2. A legkisebb levél a $2$, szomszédja **$5$**. ($2$-t letépjük; az $5$ fokszáma $3$-ról $2$-re csökken. Levelek: $\{4, 6, 7, 8\}$.)
3. A legkisebb levél a $4$, szomszédja **$1$**. ($4$-et letépjük; $1$ foka $4$-ről $3$-ra csökken. Levelek: $\{6, 7, 8\}$.)
4. A legkisebb levél a $6$, szomszédja **$5$**. ($6$-ot letépjük; most $5$ foka $2$-ről $1$-re csökken, tehát az $5$ új levél! Levelek: $\{5, 7, 8\}$.)
5. A legkisebb levél az $5$, szomszédja **$1$**. ($5$-öt letépjük; $1$ foka $3$-ról $2$-re csökken. Levelek: $\{7, 8\}$.)
6. A legkisebb levél a $7$, szomszédja **$1$**. ($7$-et letépjük; megmarad az $\{1, 8\}$ él, megállunk!)

| Lépés | Aktuális levelek | Legkisebb levél | Feljegyzett szomszéd |
|:-:|:--|:-:|:-:|
| 1 | $\{3, 4, 6, 7, 8\}$ | $3$ | **$2$** |
| 2 | $\{2, 4, 6, 7, 8\}$ | $2$ | **$5$** |
| 3 | $\{4, 6, 7, 8\}$ | $4$ | **$1$** |
| 4 | $\{6, 7, 8\}$ | $6$ | **$5$** |
| 5 | $\{5, 7, 8\}$ | $5$ | **$1$** |
| 6 | $\{7, 8\}$ | $7$ | **$1$** |
| (marad) | $\{1, 8\}$ | — | — |

**A bal oldali fa Prüfer-kódja: $(2, 5, 1, 5, 1, 1)$.**
*Ellenőrzés a fokszámokkal:* $\deg(1) = 4$ ($3$-szor szerepel), $\deg(5) = 3$ ($2$-szer szerepel), $\deg(2) = 2$ ($1$-szer szerepel); a többi $5$ csúcs levél ($\deg = 1$, $0$-szor szerepel). ✓

---

### 2. Jobb oldali fa ($n = 11$ csúcs $\implies 9$ hosszú kód)

Olvassuk le az éleket: $\{4, 6\}, \{4, 5\}, \{4, 3\}, \{3, 7\}, \{3, 2\}, \{2, 8\}, \{2, 1\}, \{2, 9\}, \{9, 11\}, \{2, 10\}$.
Kezdeti levelek: $\{1, 5, 6, 7, 8, 10, 11\}$.

| Lépés | Aktuális levelek | Legkisebb levél | Feljegyzett szomszéd | Megjegyzés |
|:-:|:--|:-:|:-:|:--|
| 1 | $\{1, 5, 6, 7, 8, 10, 11\}$ | $1$ | **$2$** | $\deg(2): 5 \to 4$ |
| 2 | $\{5, 6, 7, 8, 10, 11\}$ | $5$ | **$4$** | $\deg(4): 3 \to 2$ |
| 3 | $\{6, 7, 8, 10, 11\}$ | $6$ | **$4$** | $\deg(4): 2 \to 1 \implies 4$ új levél! |
| 4 | $\{4, 7, 8, 10, 11\}$ | $4$ | **$3$** | $\deg(3): 3 \to 2$ |
| 5 | $\{7, 8, 10, 11\}$ | $7$ | **$3$** | $\deg(3): 2 \to 1 \implies 3$ új levél! |
| 6 | $\{3, 8, 10, 11\}$ | $3$ | **$2$** | $\deg(2): 4 \to 3$ |
| 7 | $\{8, 10, 11\}$ | $8$ | **$2$** | $\deg(2): 3 \to 2$ |
| 8 | $\{10, 11\}$ | $10$ | **$2$** | $\deg(2): 2 \to 1 \implies 2$ új levél! |
| 9 | $\{2, 11\}$ | $2$ | **$9$** | $\deg(9): 2 \to 1$; marad $\{9, 11\}$ |

**A jobb oldali fa Prüfer-kódja: $(2, 4, 4, 3, 3, 2, 2, 2, 9)$.**
*Ellenőrzés a fokszámokkal:* $\deg(2) = 5$ ($4$-szer), $\deg(3) = 3$ ($2$-szer), $\deg(4) = 3$ ($2$-szer), $\deg(9) = 2$ ($1$-szer); összesen $4 + 2 + 2 + 1 = 9$ elem, a $7$ eredeti levél ($1, 5, 6, 7, 8, 10, 11$) nem szerepel. ✓

::: elmelet
**Elméleti háttér — miért marad meg mindig a legnagyobb csúcs ($n$) a végére?**
Minden lépésben a fában legalább $2$ levél van (61. a) feladat), és ezek közül a *legkisebb* sorszámút tépjük le. Mivel a legnagyobb csúcs ($n$) szigorúan nagyobb bármely másik csúcsnál, ha az $n$ levél is éppen, a másik levél sorszáma biztosan kisebb nála! Így az $n$ csúcs **sosem** tépődik le az első $n - 2$ lépés során, mindig ott lesz az utolsó megmaradó él egyik végén (ahol a bal oldalon $8$, a jobb oldalon $11$ maradt a végére!).
:::

---

## 78. feladat

Rajzoljuk le azt a fát, melynek Prüfer-kódja **a)** $1, 2, 3, 4, 5, 4, 3$; **b)** $2, 5, 10, 1, 9, 3, 8$.

**Megoldás.**

### (a) $(1, 2, 3, 4, 5, 4, 3)$ dekódolása

A kód hossza $L = 7$, ezért a csúcsok száma $n = L + 2 = 9$, a csúcshalmaz $\{1, 2, \dots, 9\}$.
*A dekódolás algoritmusa:* Vezessük az aktuálisan még fel nem használt (még le nem tépett) csúcsok $R$ halmazát (kezdetben $R = \{1, 2, \dots, 9\}$). Minden lépésben:
1. Megkeressük az $R$-ből a **legkisebb** olyan $u$ csúcsot, amely a kód **hátralévő** részében nem fordul elő (ő volt a letépett legkisebb levél!).
2. Behúzzuk az $\{u, x\}$ élt, ahol $x$ a hátralévő kód legelső eleme.
3. Eltávolítjuk $u$-t az $R$ halmazból, és $x$-et a kód elejéről.
4. A végén $R$-ben pontosan $2$ csúcs marad — ezeket összekötjük az utolsó éllel!

| Lépés | Hátralévő kód | Még szabad csúcsok ($R$) | Kódmentesek $R$-ben | Legkisebb ($u$) | Él $\{u, x\}$ |
|:-:|:--|:--|:--|:-:|:-:|
| 1 | $1, 2, 3, 4, 5, 4, 3$ | $\{1, 2, 3, 4, 5, 6, 7, 8, 9\}$ | $\{6, 7, 8, 9\}$ | $6$ | **$\{6, 1\}$** |
| 2 | $2, 3, 4, 5, 4, 3$ | $\{1, 2, 3, 4, 5, 7, 8, 9\}$ | $\{1, 7, 8, 9\}$ | $1$ | **$\{1, 2\}$** |
| 3 | $3, 4, 5, 4, 3$ | $\{2, 3, 4, 5, 7, 8, 9\}$ | $\{2, 7, 8, 9\}$ | $2$ | **$\{2, 3\}$** |
| 4 | $4, 5, 4, 3$ | $\{3, 4, 5, 7, 8, 9\}$ | $\{7, 8, 9\}$ | $7$ | **$\{7, 4\}$** |
| 5 | $5, 4, 3$ | $\{3, 4, 5, 8, 9\}$ | $\{8, 9\}$ | $8$ | **$\{8, 5\}$** |
| 6 | $4, 3$ | $\{3, 4, 5, 9\}$ | $\{5, 9\}$ | $5$ | **$\{5, 4\}$** |
| 7 | $3$ | $\{3, 4, 9\}$ | $\{4, 9\}$ | $4$ | **$\{4, 3\}$** |
| Vége | (üres) | $\{3, 9\}$ | — | — | **$\{3, 9\}$** |

**A fa élei:** $\{6, 1\}, \{1, 2\}, \{2, 3\}, \{7, 4\}, \{8, 5\}, \{5, 4\}, \{4, 3\}, \{3, 9\}$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \node[pt, label=above:{6}] (6) at (0, 0) {};
  \node[pt, label=above:{1}] (1) at (1, 0) {};
  \node[pt, label=above:{2}] (2) at (2, 0) {};
  \node[pt, label=above:{3}] (3) at (3, 0) {};
  \node[pt, label=above:{9}] (9) at (4, 0) {};
  \node[pt, label=left:{4}] (4) at (3, -1) {};
  \node[pt, label=left:{7}] (7) at (2.3, -1.8) {};
  \node[pt, label=right:{5}] (5) at (3.7, -1.8) {};
  \node[pt, label=right:{8}] (8) at (3.7, -2.7) {};
  \draw (6) -- (1) -- (2) -- (3) -- (9); \draw (3) -- (4); \draw (4) -- (7); \draw (4) -- (5); \draw (5) -- (8);
\end{tikzpicture}
\end{adjustbox}
\end{center}

*Ellenőrzés:* A kapott fa fokszámai: $\deg(3) = 3$ ($2$-szer a kódban), $\deg(4) = 3$ ($2$-szer), $\deg(1) = \deg(2) = \deg(5) = 2$ ($1$-$1$-szer), a többi ($6, 7, 8, 9$) mind levél ($0$-szor). Ha visszakódoljuk, pontosan az $(1, 2, 3, 4, 5, 4, 3)$ sorozatot kapjuk! ✓

### (b) $(2, 5, 10, 1, 9, 3, 8)$: ILYEN FA NINCS!

A megadott sorozat $L = 7$ elemből áll.
- Egy $n$ csúcsú fa Prüfer-kódjának hossza mindig $n - 2$, tehát egy $7$ hosszú Prüfer-kód kizárólag egy **$n = 7 + 2 = 9$** csúcsú (azaz az $\{1, 2, \dots, 9\}$ csúcshalmazon lévő) fa kódja lehetne!
- A sorozat 3. eleme azonban a **$10$**, amely nem eleme az $\{1, 2, \dots, 9\}$ halmaznak! (Egy $10$ csúcsú fa Prüfer-kódja $10 - 2 = 8$ hosszú volna.)
Tehát a megadott sorozat **nem** érvényes Prüfer-kód, nem tartozik hozzá fa.

::: elmelet
**Elméleti háttér — miért ad a dekódolás mindig fát és miért inverze a kódolásnak?**
Egy $L = n - 2$ hosszú, $\{1, \dots, n\}$-beli sorozat dekódolásakor minden lépésben $1$ elem van a kód elején, és a maradék kód hossza legfeljebb $|R| - 3$ (hiszen kezdetben $|R| = n$, a maradék kód hossza $n - 2 - t$, míg $|R| = n - t$ — mindig marad legalább $2$ olyan csúcs $R$-ben, amely nincs a maradék kódban!). Tehát a dekódolás sosem akad el, minden lépésben egy új levelet köt egy még $R$-ben lévő (a maradék kódban biztosan szereplő!) csúcshoz, így $n - 1$ éllel körmentes, összefüggő fát épít, amelynek a fokszámai pontosan $1 + (\text{előfordulások száma})$. Ebből következik, hogy a kódolás és dekódolás egymás inverzei, vagyis a leképezés **bijekció** az $n$ csúcsú számozott fák és az $[n]^{n-2}$ halmaz között.
:::

---

## 79. feladat

Hány olyan fa van $n$ számozott csúcson, **a)** ami nem egy csillag; **b)** amelynek minden csúcsa legfeljebb másodfokú; **c)** amelyben az 1 indexű csúcs elsőfokú?

**Megoldás.**

A Cayley-tétel értelmében az $\{1, 2, \dots, n\}$ számozott csúcshalmazon lévő összes fa száma $n^{n-2}$ ($n \ge 2$; $n = 1$-re $1$ fa van).

### (a) Nem csillag fák száma: $n^{n-2} - n$ ($n \ge 3$), illetve $0$ ($n = 1, 2$)

Alkalmazzuk a **komplementer módszert**: számoljuk meg a **csillagokat**!
- Ha $n = 1$ ($K_1$) vagy $n = 2$ ($K_2$): az egyetlen létező fa egyben csillag is ($K_{1,0}$ ill. $K_{1,1}$), így nem csillag fából **$0$** van. *(Vigyázat: $n = 2$-re $2^0 - 2 = -1$ hamis lenne, mert a $K_2$-nek mindkét csúcsa tekinthető középpontnak!)*
- Ha $n \ge 3$: egy $n$ csúcsú csillag ($K_{1, n-1}$) egy olyan fa, amelyben egyetlen kitüntetett középponti csúcs foka $n - 1 \ge 2$, a többi $n - 1$ csúcs pedig levél ($\deg = 1$).
  Mivel a középpont egyértelmű (az egyetlen $>1$ fokú csúcs), egy csillagot pontosan a középpont megválasztása határoz meg (vagy Prüfer-kóddal: a csillagok pontosan a $(c, c, \dots, c)$ konstans kódok, ahol $c \in \{1, \dots, n\}$!). Így $n \ge 3$-re pontosan **$n$** darab csillag van.
  Ezt kivonva az összes fából:
  $$\mathbf{n^{n-2} - n} \qquad (n \ge 3).$$
  *(Ellenőrzés: $n = 3$-ra $3^1 - 3 = 0$ — valóban minden $3$ csúcsú fa $P_3 \cong K_{1,2}$ csillag! $n = 4$-re $4^2 - 4 = 16 - 4 = 12$, pontosan a $12$ út! ✓)*

### (b) Minden csúcs legfeljebb másodfokú: $\dfrac{n!}{2}$ ($n \ge 2$), illetve $1$ ($n = 1$)

*(Ha $n = 1$, az egyetlen $0$-fokú csúcs megfelel: válasz $1$. Legyen $n \ge 2$!)*

Milyen fa az, amelyben minden csúcs foka legfeljebb $2$?
A fokszámok összege $2n - 2$. Ha $n \ge 2$, a fának van legalább $2$ elsőfokú csúcsa (61. a)); mivel a többi $n - 2$ csúcs foka legfeljebb $2$, összegük pedig $(2n - 2) - 2 = 2(n - 2)$, ezért kötelezően pontosan két $1$-edfokú csúcs (a két végpont) és $n - 2$ darab $2$-odfokú csúcs van — azaz a fa **egy út ($P_n$)**!

**1. számolás (permutációk + tehénszabály):**
Egy $n$ csúcsú számozott utat megadhatunk a csúcsok $n!$ sorrendjével: $v_1 - v_2 - \dots - v_n$.
Azonban ugyanazt a számozott utat (ugyanazt az élhalmazt!) pontosan akkor kapjuk meg két sorrendből, ha azok egymás **megfordításai** ($v_1 - v_2 - \dots - v_n$ és $v_n - \dots - v_2 - v_1$), mivel a fának csak két vége van, és $n \ge 2$-re e két irány különbözik!
Tehát a tehénszabály alapján $2$-vel osztunk:
$$\mathbf{\frac{n!}{2}} \qquad (n \ge 2).$$

**2. számolás (Prüfer-kóddal — a 76. c) feladatból):**
A 76. c) feladatban láttuk, hogy az utak pontosan a **csupa különböző elemű** Prüfer-kódokhoz tartoznak! Egy $n - 2$ hosszú, csupa különböző elemű sorozat $\{1, \dots, n\}$-ből ismétlés nélküli variációval $n(n - 1)\cdots 3 = \frac{n!}{2!}$ módon választható ki. ✓

### (c) Az $1$-es csúcs elsőfokú: $(n - 1)^{n-2}$ ($n \ge 2$), illetve $0$ ($n = 1$)

*(Ha $n = 1$, nincs elsőfokú csúcs, válasz $0$. Legyen $n \ge 2$!)*
A Prüfer-kód alapvető tulajdonsága szerint:
$$\deg(1) = 1 \iff \text{az } 1\text{-es szám } (1 - 1) = \mathbf{0\text{-szor}} \text{ szerepel a Prüfer-kódban!}$$
A Prüfer-kód $n - 2$ pozíciójának mindegyikére tehát az $1$-es kivételével bármelyik számot választhatjuk a $\{2, 3, \dots, n\}$ halmazból ($n - 1$ lehetőség pozíciónként, egymástól függetlenül).
A Prüfer-bijekció miatt az ilyen számozott fák száma pontosan:
$$\mathbf{(n - 1)^{n-2}} \qquad (n \ge 2).$$
*(Ellenőrzés kis $n$-re: $n = 2$-re $(2-1)^0 = 1$, a $K_2$-ben az $1$ levél. $n = 3$-ra $(3-1)^1 = 2$, a $3$ útból $2$-ben — $1-2-3$ és $1-3-2$ — levél az $1$, a $2-1-3$-ban nem. ✓)*

::: elmelet
**Elméleti háttér — leszámlálások a Prüfer-kóddal (és az $(n-1)^{n-2}$ közvetlen jelentése).**
A c) rész $(n - 1)^{n-2}$ képletének van egy szép közvetlen kombinatorikus magyarázata is: ha az $1$-es csúcs levél, akkor ő pontosan egy élen lóg valamelyik másik csúcson! A maradék $\{2, \dots, n\}$ csúcsokon lévő $(n - 1)$ csúcsú számozott fák száma Cayley tétele szerint $(n - 1)^{(n-1)-2} = (n - 1)^{n-3}$; és ezek mindegyikén az $1$-es csúcsot $(n - 1)$-féleképpen akaszthatjuk rá valamelyik csúcsra: $(n - 1)^{n-3} \cdot (n - 1) = (n - 1)^{n-2}$! (Figyeljük meg, hogy $n = 2$-re $1^{-1} = 1$ itt is csak $n \ge 3$-tól kényelmes, míg a Prüfer-kód azonnal adja $n = 2$-re is a $1^0 = 1$-et!)
:::

---

## 80. feladat

Legyen $G$ egy élsúlyozott teljes gráf $n$ számozott csúcson, aminek az $(1, 2)$ éle 1 súlyú, a többi pedig 2 súlyú. Hány minimális súlyú feszítőfája van $G$-nek?

**Megoldás.**

**$2n^{n-3}$ minimális súlyú feszítőfája van** ($n \ge 2$ esetén; $n = 2$-re $2 \cdot 2^{-1} = 1$).

1. **Mely feszítőfák minimálisak?**
   Minden feszítőfa pontosan $n - 1$ élből áll ($n \ge 2$).
   - Ha egy $T$ feszítőfa **tartalmazza** az $\{1, 2\}$ élt ($1$ súlyú), akkor a többi $n - 2$ éle $2$ súlyú, így összsúlya $1 + 2(n - 2) = 2n - 3$.
   - Ha egy $T$ feszítőfa **nem tartalmazza** az $\{1, 2\}$ élt, akkor mind a $n - 1$ éle $2$ súlyú, így összsúlya $2(n - 1) = 2n - 2$.
   Mivel létezik $\{1, 2\}$-t tartalmazó feszítőfa (pl. az $1$-esből mindenki másba húzott csillag), a minimális összsúly $2n - 3$, és a minimális súlyú feszítőfák **pontosan az $\{1, 2\}$ élt tartalmazó feszítőfák**!

   Tehát a feladat kérdése: *hány olyan számozott feszítőfa van $K_n$-ben, amely tartalmazza az $\{1, 2\}$ élt?*

2. **1. módszer (kettős leszámlálás szimmetriával — a legegyszerűbb):**
   Számoljuk össze kétféleképpen az összes $(T, e)$ párt, ahol $T$ egy számozott feszítőfa $K_n$-ben, és $e \in E(T)$ a $T$ fa egy éle!
   - **Fák felől:** Cayley tétele szerint $n^{n-2}$ feszítőfa van, és mindegyikben $n - 1$ él szerepel, így a párok száma:
     $$n^{n-2}(n - 1).$$
   - **Élek felől:** A $K_n$ teljes gráfban $\binom{n}{2} = \frac{n(n-1)}{2}$ él van. A csúcsok szimmetriája miatt (bármelyik két él átvihető egymásba a csúcsok átszámozásával, ami fát fába visz!) minden él pontosan ugyanannyi, mondjuk $t$ darab fában szerepel! Így a párok száma:
     $$\binom{n}{2} \cdot t = \frac{n(n - 1)}{2} \cdot t.$$
   A két kifejezést egyenlővé téve ($n \ge 2$):
   $$\frac{n(n - 1)}{2} \cdot t = n^{n-2}(n - 1) \implies t = \frac{2n^{n-2}}{n} = \mathbf{2n^{n-3}}.$$

3. **2. módszer (élösszehúzással és Prüfer-kóddal):**
   Húzzuk össze egy $T$ ($\{1, 2\}$-t tartalmazó) fa $\{1, 2\}$ élét egyetlen $v^*$ csúccsá!
   Ezzel $T$-ből egy $(n - 1)$ csúcsú (a $\{v^*, 3, 4, \dots, n\}$ csúcsokon lévő) számozott $T'$ fa keletkezik. Hány $T$ tartozik egy adott $T'$-hez? A $v^*$-ra illeszkedő $\deg_{T'}(v^*)$ darab él mindegyikéről el kell döntenünk, hogy az eredeti $T$-ben az $1$-hez vagy a $2$-höz csatlakozott — ez $2^{\deg_{T'}(v^*)}$ lehetőség!
   Ha $n = 2$, akkor $T'$ $1$-csúcsú ($\deg = 0$), és $2^0 = 1$. Ha $n \ge 3$, $T'$ Prüfer-kódja $(n - 3)$ hosszú, és $v^*$ előfordulásainak száma benne $\deg_{T'}(v^*) - 1$. Így a keresett szám:
   $$\sum_{T'} 2^{\deg_{T'}(v^*)} = 2 \sum_{T'} 2^{\deg_{T'}(v^*) - 1}.$$
   A belső összegben a $T'$ Prüfer-kódok $(n - 3)$ helyén minden pozícióhoz $2$ súlyt adunk, ha ott $v^*$ áll, és $1$ súlyt, ha a többi $n - 2$ csúcs ($3, \dots, n$) valamelyike áll ott. A disztributivitás miatt:
   $$\sum_{T'} 2^{\deg_{T'}(v^*) - 1} = (2 + \underbrace{1 + \dots + 1}_{n - 2})^{n - 3} = n^{n-3},$$
   tehát a minimális feszítőfák száma $2 \cdot n^{n-3} = \mathbf{2n^{n-3}}$.

   *(Ellenőrzés kis $n$-re: $n = 2 \to 2 \cdot 2^{-1} = 1$; $n = 3 \to 2 \cdot 3^0 = 2$ (valóban $1-2-3$ és $2-1-3$); $n = 4 \to 2 \cdot 4^1 = 8$ (valóban a $16$ fából $\frac{3}{6}$ arányban $16 \cdot \frac{1}{2} = 8$ tartalmazza az $\{1,2\}$ élt!). ✓)*

::: elmelet
**Elméleti háttér — az élek valószínűsége egy véletlen fában és az általános erdőkiegészítés.**
A 1. módszer gyönyörű eredménye, hogy egy véletlenszerűen választott $n$-csúcsú számozott fában bármely adott $\{u, v\}$ él pontosan $\frac{n - 1}{\binom{n}{2}} = \frac{2}{n}$ valószínűséggel fordul elő ($2n^{n-3} / n^{n-2} = 2/n$). A 2. módszer ugyanezt adja a 71. feladat $n^{k-2} a_1 \cdots a_k$ képletéből is: az $\{1, 2\}$ él már adott ($a_1 = 2$, a többi $n - 2$ csúcs egyedül van, $a_i = 1$, komponensek száma $k = n - 1$), így $n^{(n-1)-2} \cdot 2 \cdot 1^{n-2} = 2n^{n-3}$.
:::

---

## 81. feladat

Adjuk meg az ábrán látható gráf egy minimális súlyú feszítőfáját! Hány különböző minimális súlyú feszítőfája van?

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.05,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt},
  w/.style={fill=white, inner sep=1pt, font=\small}
]
  \node[pt] (T) at (4, 3.2) {};
  \node[pt] (L) at (1.3, 2.1) {};
  \node[pt] (R) at (6.7, 2.1) {};
  \node[pt] (M) at (2.9, 1.6) {};
  \node[pt] (N) at (5.1, 1.6) {};
  \node[pt] (BL) at (0.8, 0.3) {};
  \node[pt] (BM) at (4, 0.3) {};
  \node[pt] (BR) at (7.2, 0.3) {};
  \draw (L) -- node[w] {1} (T);
  \draw (M) -- node[w, pos=0.6] {1} (T);
  \draw (L) -- node[w] {1} (M);
  \draw (T) -- node[w, pos=0.45] {4} (N);
  \draw (T) -- node[w] {4} (R);
  \draw (M) -- node[w] {2} (N);
  \draw (N) -- node[w] {4} (R);
  \draw (L) -- node[w] {3} (BL);
  \draw (M) -- node[w] {6} (BL);
  \draw (M) -- node[w] {2} (BM);
  \draw (N) -- node[w] {2} (BM);
  \draw (N) -- node[w] {6} (BR);
  \draw (R) -- node[w] {5} (BR);
  \draw (BL) -- node[w] {6} (BM);
  \draw (BM) -- node[w] {6} (BR);
\end{tikzpicture}
\end{adjustbox}
\end{center}

**Megoldás.**

A gráfnak $n = 8$ csúcsa és $15$ éle van (tehát egy feszítőfának $7$ éle lesz). Címkézzük meg a csúcsokat az átláthatóság kedvéért: $T$ a legfelső, $L$ és $R$ a bal/jobb felső, $M$ és $N$ a két belső, $P, Q, S$ pedig az alsó sor bal, középső, jobb csúcsa.

Rendezzük az éleket súly szerint növekvő sorrendbe:
- $1$ súlyúak ($3$ db): $LT, MT, LM$ (egy háromszög),
- $2$ súlyúak ($3$ db): $MN, MQ, NQ$ (egy háromszög),
- $3$ súlyú ($1$ db): $LP$,
- $4$ súlyúak ($3$ db): $TN, TR, NR$,
- $5$ súlyú ($1$ db): $RS$,
- $6$ súlyúak ($4$ db): $MP, NS, PQ, QS$.

### 1. Egy minimális súlyú feszítőfa megtalálása (Kruskal-algoritmus)

Haladjunk végig az éleken növekvő súly szerint, és vegyük be az élt, ha nem zár be kört:
1. **$1$-es élek:** Vegyük be a $LT$ és $MT$ éleket (a harmadik, $LM$ kört zárna, kimarad). Komponensek: $\{L, T, M\}$ és öt egyedülálló csúcs.
2. **$2$-es élek:** Vegyük be az $MN$ és $MQ$ éleket (a harmadik, $NQ$ kört zárna, kimarad). Komponens: $\{L, T, M, N, Q\}$.
3. **$3$-as él:** Vegyük be az $LP$ élt ($P$ becsatlakozik). Komponens: $\{L, T, M, N, Q, P\}$.
4. **$4$-es élek:** A $TN$ él mindkét végpontja már ugyanabban a komponensben van (kört zárna!), így kimarad. A $TR$ és $NR$ közül az egyiket — például az **$NR$** élt — bevesszük (a másik ekkor már kört zárna). Komponens: $\{L, T, M, N, Q, P, R\}$.
5. **$5$-ös él:** Vegyük be az **$RS$** élt ($S$ is becsatlakozik).
Most $7$ élünk van és mind a $8$ csúcs összefüggő, az algoritmus leáll!

**Egy minimális feszítőfa:** $\{LT, MT, MN, MQ, LP, NR, RS\}$ (vastagítva az ábrán), **összsúlya:** $1 + 1 + 2 + 2 + 3 + 4 + 5 = \mathbf{18}$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=1.05,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt},
  w/.style={fill=white, inner sep=1pt, font=\small},
  t/.style={line width=2.2pt},
  n/.style={draw=black!40}
]
  \node[pt, label=above:{$T$}] (T) at (4, 3.2) {};
  \node[pt, label=left:{$L$}] (L) at (1.3, 2.1) {};
  \node[pt, label=right:{$R$}] (R) at (6.7, 2.1) {};
  \node[pt, label=below left:{$M$}] (M) at (2.9, 1.6) {};
  \node[pt, label=below right:{$N$}] (N) at (5.1, 1.6) {};
  \node[pt, label=below:{$P$}] (BL) at (0.8, 0.3) {};
  \node[pt, label=below:{$Q$}] (BM) at (4, 0.3) {};
  \node[pt, label=below:{$S$}] (BR) at (7.2, 0.3) {};
  \draw[t] (L) -- node[w] {1} (T);
  \draw[t] (M) -- node[w, pos=0.6] {1} (T);
  \draw[n] (L) -- node[w] {1} (M);
  \draw[n] (T) -- node[w, pos=0.45] {4} (N);
  \draw[n] (T) -- node[w] {4} (R);
  \draw[t] (M) -- node[w] {2} (N);
  \draw[t] (N) -- node[w] {4} (R);
  \draw[t] (L) -- node[w] {3} (BL);
  \draw[n] (M) -- node[w] {6} (BL);
  \draw[t] (M) -- node[w] {2} (BM);
  \draw[n] (N) -- node[w] {2} (BM);
  \draw[n] (N) -- node[w] {6} (BR);
  \draw[t] (R) -- node[w] {5} (BR);
  \draw[n] (BL) -- node[w] {6} (BM);
  \draw[n] (BM) -- node[w] {6} (BR);
\end{tikzpicture}
\end{adjustbox}
\end{center}

### 2. Hány különböző minimális súlyú feszítőfa van? ($18$)

Mivel *minden* minimális feszítőfa ugyanannyi $w$ súlyú élt tartalmaz (erős ekvivalencia — a Kruskal-algoritmus során az $G_{\le w}$ részgráf komponensei rögzítettek!), minden minimális feszítőfának pontosan:
- **$2$** darab $1$-es élt,
- **$2$** darab $2$-es élt,
- **$1$** darab $3$-as élt,
- **$1$** darab $4$-es élt,
- **$1$** darab $5$-ös élt (és $0$ darab $6$-os élt) kell tartalmaznia!

Vizsgáljuk meg a választási szabadságot szintenként:
1. **$1$-es szint:** A $\{LT, MT, LM\}$ háromszög bármely $2$ éle választható ($3$ feszítőfa): **$3$ lehetőség**. (Akármelyiket választjuk, az összekötött komponens $\{L, T, M\}$ lesz!)
2. **$2$-es szint:** Az $\{MN, MQ, NQ\}$ háromszög élei közt nincs közös él az előzővel, és a két komponens csak az $M$-ben érintkezik, így innen bármely $2$ él választható ($3$ feszítőfa): **$3$ lehetőség**. (Komponensünk immár $\{L, T, M, N, Q\}$.)
3. **$3$-as szint:** Egyetlen $3$-as él van, az $LP$, amely új csúcsot ($P$) kapcsol be: **$1$ lehetőség** (kötelező).
4. **$4$-es szint:** A három $4$-es él közül $TN$ mindkét vége a már összekötött $\{L, T, M, N, Q, P\}$ komponensben van, ezért $TN$ sosem választható; $TR$ és $NR$ mindkettő az új $R$ csúcsot kapcsolja be ehhez a komponenshez, tehát ezek közül pontosan az egyik választható: **$2$ lehetőség**.
5. **$5$-ös szint:** Egyetlen $5$-ös él van, az $RS$, amely az utolsó $S$ csúcsot kapcsolja be: **$1$ lehetőség** (kötelező).

Mivel az egyes szinteken meghozott választások egymástól teljesen függetlenek, a szorzási szabály szerint a különböző minimális feszítőfák száma:
$$3 \cdot 3 \cdot 1 \cdot 2 \cdot 1 = \mathbf{18}.$$

::: elmelet
**Elméleti háttér — miért számolhatók szintenként a minimális feszítőfák?**
Egy összefüggő élsúlyozott $G$ gráf tetszőleges $T$ minimális feszítőfájára igaz, hogy minden $w$ küszöbsúlyra a $T$-beli legfeljebb $w$ súlyú élek pontosan a $G_{\le w}$ részgráf egy maximális feszítő erdejét alkotják (ugyanazokkal a komponensekkel, mint $G_{\le w}$!). Ezért ha $G_{\le w - 1}$ komponenseit egy-egy ponttá zsugorítjuk össze, a $w$ súlyú élek a zsugorított komponensek között egy $H_w$ multigráfot alkotnak, és a $w$ súlyú élek választása pontosan a $H_w$ gráf (komponensenkénti) feszítőfáinak választását jelenti — függetlenül a többi szint választásától!
:::

---

## 82. feladat

Egy fa Prüfer-kódja $1, 3, x, 3, 2, 2, x, 4, 5$. Mi lehet az $x$ legkisebb értéke, ha a fában minden csúcs foka legfeljebb 3? Rajzold is fel a kapott fát!

**Megoldás.**

**Az $x$ legkisebb lehetséges értéke $6$.**

1. **A csúcsszám és a fokszámfeltétel:**
   A Prüfer-kód hossza $9$, ezért a fa csúcsainak száma $n = 9 + 2 = \mathbf{11}$, és az érvényes címkék halmaza $\{1, 2, \dots, 11\}$, vagyis $x \in \{1, 2, \dots, 11\}$.
   Mivel a Prüfer-kódban az $i$ csúcs pontosan $\deg(i) - 1$-szer fordul elő, a „minden csúcs foka legfeljebb $3$” feltétel pontosan azzal egyenértékű, hogy **egyik szám sem szerepelhet $3 - 1 = 2$-nél többször a kódban**!

2. **Az előfordulások ellenőrzése:**
   A két $x$ helyén kívül a kód többi $7$ eleme: $1, 3, 3, 2, 2, 4, 5$. Az előfordulások száma jelenleg:
   - $2$: **2-szer** (már elérte a max $2$ előfordulást, azaz $\deg = 3$!),
   - $3$: **2-szer** (már elérte a max $2$ előfordulást, azaz $\deg = 3$!),
   - $1, 4, 5$: **1-szer** (ha $x$ e három valamelyike lenne, akkor a két $x$ miatt $1 + 2 = 3$-szor szerepelne, vagyis $\deg = 4 > 3$ lenne!),
   - $6, 7, 8, 9, 10, 11$: **0-szor**.
   Ha tehát $x \in \{1, 2, 3, 4, 5\}$, akkor lesz $4$-es vagy $5$-ös fokú csúcs. A legkisebb szóba jöhető érték tehát $x = \mathbf{6}$, amely mellett a $6$ pontosan $2$-szer szerepel ($\deg(6) = 3 \le 3$).

3. **A $(1, 3, 6, 3, 2, 2, 6, 4, 5)$ kód dekódolása ($n = 11$):**

| Lépés | Hátralévő kód | Még szabad csúcsok | Legkisebb kódmentes levél | Behúzott él |
|:-:|:--|:--|:-:|:-:|
| 1 | $1, 3, 6, 3, 2, 2, 6, 4, 5$ | $\{1, \dots, 11\}$ | $7$ | **$\{7, 1\}$** |
| 2 | $3, 6, 3, 2, 2, 6, 4, 5$ | $\{1, 2, 3, 4, 5, 6, 8, 9, 10, 11\}$ | $1$ | **$\{1, 3\}$** |
| 3 | $6, 3, 2, 2, 6, 4, 5$ | $\{2, 3, 4, 5, 6, 8, 9, 10, 11\}$ | $8$ | **$\{8, 6\}$** |
| 4 | $3, 2, 2, 6, 4, 5$ | $\{2, 3, 4, 5, 6, 9, 10, 11\}$ | $9$ | **$\{9, 3\}$** |
| 5 | $2, 2, 6, 4, 5$ | $\{2, 3, 4, 5, 6, 10, 11\}$ | $3$ | **$\{3, 2\}$** |
| 6 | $2, 6, 4, 5$ | $\{2, 4, 5, 6, 10, 11\}$ | $10$ | **$\{10, 2\}$** |
| 7 | $6, 4, 5$ | $\{2, 4, 5, 6, 11\}$ | $2$ | **$\{2, 6\}$** |
| 8 | $4, 5$ | $\{4, 5, 6, 11\}$ | $6$ | **$\{6, 4\}$** |
| 9 | $5$ | $\{4, 5, 11\}$ | $4$ | **$\{4, 5\}$** |
| Vége | (üres) | $\{5, 11\}$ | — | **$\{5, 11\}$** |

**A fa élei:** $\{7,1\}, \{1,3\}, \{8,6\}, \{9,3\}, \{3,2\}, \{10,2\}, \{2,6\}, \{6,4\}, \{4,5\}, \{5,11\}$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \foreach \v/\x in {7/0, 1/1, 3/2, 2/3, 6/4, 4/5, 5/6, 11/7} { \node[pt, label=above:{\v}] (n\v) at (\x, 0) {}; }
  \node[pt, label=below:{9}] (n9) at (2, -1) {};
  \node[pt, label=below:{10}] (n10) at (3, -1) {};
  \node[pt, label=below:{8}] (n8) at (4, -1) {};
  \draw (n7) -- (n1) -- (n3) -- (n2) -- (n6) -- (n4) -- (n5) -- (n11);
  \draw (n3) -- (n9); \draw (n2) -- (n10); \draw (n6) -- (n8);
\end{tikzpicture}
\end{adjustbox}
\end{center}

*Ellenőrzés:* $\deg(2) = \deg(3) = \deg(6) = 3$, $\deg(1) = \deg(4) = \deg(5) = 2$, $\deg(7) = \deg(8) = \deg(9) = \deg(10) = \deg(11) = 1$. Minden fok $\le 3$! ✓

::: elmelet
**Elméleti háttér — fokszámkorlátok vizsgálata a Prüfer-kódban.**
Mivel $\deg(i) = 1 + c_i$ (ahol $c_i$ az $i$ előfordulásainak száma a kódban), a fák fokszámaira vonatkozó feltételek közvetlenül a kód előfordulási számaira fordíthatók le:
- $\Delta(T) \le D \iff$ minden elem legfeljebb $(D - 1)$-szer szerepel a kódban;
- az $x$ változó $m$ alkalommal való szereplése $m$-mel növeli a választott érték előfordulását (tehát jelen esetben $c_x + 2 \le 2 \implies c_x = 0$!).
:::

---

## 83. feladat

Olyan fát szeretnék készíteni, melyben csak két különböző fokszám fordul elő: az egyik fajta 9-szer, a másik fajta 92-szer. Mi lehet a szóban forgó két fokszám?

**Megoldás.**

**A két fokszám kizárólag $1$ és $12$ lehet** ($92$ darab $1$-edfokú és $9$ darab $12$-edfokú csúcs).

1. **A csúcsszám és a fokszámösszeg meghatározása:**
   A fának összesen $n = 9 + 92 = \mathbf{101}$ csúcsa van, így éleinek száma $101 - 1 = 100$.
   A kézfogási lemma szerint a csúcsok fokszámának összege:
   $$\sum_{v \in V} \deg(v) = 2 \cdot 100 = 200.$$

2. **Az egyik fokszám kötelezően $1$:**
   Mivel $n = 101 \ge 2$, a fában biztosan van legalább $2$ elsőfokú csúcs (61. a) feladat). Mivel összesen csak kétféle fokszám fordul elő, az egyik fokszám **szükségképpen $1$**! A másik fokszám legyen $d \ge 2$ egész szám.

3. **Két lehetséges eset a gyakoriságokra:**
   - **1. eset ($9$ db $1$-edfokú és $92$ db $d$-edfokú csúcs):**
     Ekkor a fokszámösszegből:
     $$9 \cdot 1 + 92 \cdot d = 200 \implies 92d = 191.$$
     Azonban $92 \nmid 191$ (hiszen $92 \cdot 2 = 184 < 191 < 276 = 92 \cdot 3$), tehát nincs egész megoldás $d$-re! *(Sőt, ha $d \ge 2$, már $92 \cdot 2 + 9 = 193$, míg ha $d \ge 3$, sokkal nagyobb $200$-nál; egyetlen számmal nem adható ki $200$.)*
   - **2. eset ($92$ db $1$-edfokú és $9$ db $d$-edfokú csúcs):**
     Ekkor a fokszámösszegből:
     $$92 \cdot 1 + 9 \cdot d = 200 \implies 9d = 108 \implies d = \mathbf{12}.$$

4. **Létezik-e ilyen fa? (Elégségesség ellenőrzése!)**
   Nem elég csak megoldani a diofantoszi egyenletet — igazolni kell azt is, hogy *létezik* olyan fa, amelynek fokszámsorozata $92$ darab $1$-esből és $9$ darab $12$-esből áll!
   - *Prüfer-kóddal:* Írjuk fel az $1, 2, \dots, 9$ csúcsok mindegyikét $12 - 1 = 11$-szer egy sorozatba! Ez $9 \cdot 11 = 99 = 101 - 2$ hosszúságú sorozat az $\{1, \dots, 101\}$ halmazból — tehát egy érvényes Prüfer-kód, amelyhez tartozó fában $1, \dots, 9$ foka $12$, és a kódban nem szereplő $10, \dots, 101$ csúcsok foka $1$!
   - *Közvetlen konstrukcióval:* Vegyünk egy $9$ csúcsú utat ($v_1 - v_2 - \dots - v_9$); a két végpontjára ($v_1, v_9$) akasszunk $11$-$11$ levelet, a $7$ belső csúcsára ($v_2, \dots, v_8$) pedig $10$-$10$ levelet! Így minden $v_i$ foka $12$, a levelek száma $2 \cdot 11 + 7 \cdot 10 = 92$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  hub/.style={circle, draw=blue!80!black, fill=blue!15, inner sep=2pt, font=\scriptsize\bfseries},
  leaf/.style={circle, draw=black, fill=black, inner sep=1.2pt}
]
  \node[hub, label=above:{\scriptsize $v_1 \ (d=12)$}] (v1) at (0, 0) {};
  \node[hub, label=above:{\scriptsize $v_2 \ (d=12)$}] (v2) at (2.2, 0) {};
  \node[font=\small] (dots) at (3.9, 0) {$\dots$};
  \node[hub, label=above:{\scriptsize $v_8 \ (d=12)$}] (v8) at (5.6, 0) {};
  \node[hub, label=above:{\scriptsize $v_9 \ (d=12)$}] (v9) at (7.8, 0) {};
  \draw[very thick, blue!80!black] (v1) -- (v2) -- (dots) -- (v8) -- (v9);
  \foreach \k/\dx in {1/-0.5, 2/-0.15, 3/0.2, 4/0.5} {
    \node[leaf] (l1\k) at (\dx, -1.0) {}; \draw (v1) -- (l1\k);
    \node[leaf] (l2\k) at (2.2+\dx, -1.0) {}; \draw (v2) -- (l2\k);
    \node[leaf] (l8\k) at (5.6+\dx, -1.0) {}; \draw (v8) -- (l8\k);
    \node[leaf] (l9\k) at (7.8+\dx, -1.0) {}; \draw (v9) -- (l9\k);
  }
  \node[font=\tiny] at (0, -1.35) {$11$ levél};
  \node[font=\tiny] at (2.2, -1.35) {$10$ levél};
  \node[font=\tiny] at (5.6, -1.35) {$10$ levél};
  \node[font=\tiny] at (7.8, -1.35) {$11$ levél};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — fák fokszámsorozatai (szükséges és elégséges feltétel).**
*Tétel:* Egy $d_1, d_2, \dots, d_n$ ($n \ge 2$) számsorozat pontosan akkor realizálható egy $n$ csúcsú fa fokszámsorozataként, ha
1. minden $d_i \ge 1$ pozitív egész, és
2. $\sum_{i=1}^n d_i = 2(n - 1)$.
*Bizonyítás:* A szükségesség az összefüggőségből ($\deg \ge 1$) és a $n - 1$ élszámból ($\sum \deg = 2(n-1)$) adódik. Az elégségesség azonnali a Prüfer-kód bijekcióból: mivel $\sum_{i=1}^n (d_i - 1) = (2n - 2) - n = n - 2$ és $d_i - 1 \ge 0$, bármely olyan $n - 2$ hosszú sorozat, amelyben $i$ pontosan $d_i - 1$-szer szerepel, egy olyan számozott fát kódol, amelynek fokszámai pontosan $d_1, \dots, d_n$! $\blacksquare$
:::

---

## 84. feladat

Bergengócia három nagy szigetből áll. Mindhárom szigeten 10-10 város található. A Bergengóciai Közlekedési Minisztérium szeretné elérni, hogy bármely városból bármelyikbe el lehessen jutni tömegközlekedéssel (esetleg átszállásokkal). Ehhez városok között indíthatnak közvetlen járatokat. Bármely két azonos szigeten lévő város között indulhat buszjárat, melynek költsége évi 1 millió buznyák. Bármely két különböző szigeten lévő város között indulhat hajójárat, melynek költsége évi 2 millió buznyák. A Minisztérium célja természetesen, hogy a lehető legolcsóbban lehessen üzemeltetni a hálózatot.

a) Mennyi ez a minimális üzemeltetési költség éves szinten?

b) Hányféleképpen nézhet ki egy minimális üzemeltetési költséggel működő hálózat?

**Megoldás.**

Modellezzük a hálózatot a $30$ város teljes gráfjaként ($K_{30}$):
- Azonos szigeten belüli élek (buszjáratok): súlyuk $1$ millió buznyák.
- Különböző szigetek közötti élek (hajójáratok): súlyuk $2$ millió buznyák.
Egy hálózat akkor megfelelő, ha összefüggő feszítő részgráfja $K_{30}$-nak. Mivel minden járat pozitív költségű, ha egy hálózat tartalmazna kört, a kör egy élét elhagyva továbbra is összefüggő, de olcsóbb hálózatot kapnánk — tehát a legolcsóbb hálózat szükségképpen **minimális súlyú feszítőfa**.

### (a) A minimális üzemeltetési költség: évi $31$ millió buznyák

Legyen egy feszítőfában $b$ darab buszjárat és $h$ darab hajójárat.
- Egy $30$ csúcsú feszítőfának pontosan $29$ éle van: $b + h = 29$.
- Hány buszjárat lehet legfeljebb? Egy $10$ városból álló szigeten belüli buszjáratok körmentesek (erdőt alkotnak $10$ csúcson), így szigetenként legfeljebb $10 - 1 = 9$ buszjárat lehet. A három szigeten együtt:
  $$b \le 9 + 9 + 9 = 27 \implies h = 29 - b \ge 2.$$
  *(Szemléletesen: a három különálló sziget összekötéséhez legalább $3 - 1 = 2$ szigetközi hajójárat kell!)*
- A teljes éves költség:
  $$K = 1 \cdot b + 2 \cdot h = (b + h) + h = 29 + h \ge 29 + 2 = \mathbf{31} \text{ millió buznyák}.$$
- **Egyenlőség feltétele:** $K = 31$ pontosan akkor teljesül, ha $h = 2$ és $b = 27$ — vagyis:
  1. minden egyes szigeten a buszjáratok a sziget $10$ városának egy **feszítőfáját** ($9$-$9$ buszjárat) alkotják, és
  2. a **$2$ hajójárat** a három szigetet köti össze (egy $3$-csúcsú fává, vagyis egy $2$-élű úttá a szigetek között)!
Ilyen hálózat nyilván létezik, tehát a minimális költség **évi $31$ millió buznyák**.

### (b) A minimális költségű hálózatok száma: $3 \cdot 10^{28}$

Számoljuk meg az a) részben jellemzett minimális fák számát független választásokkal:
1. **A három sziget belső buszhálózatai:**
   Mindhárom sziget $10$ megkülönböztetett városán egy-egy feszítőfát kell választanunk. Cayley tétele szerint egy $10$ csúcsú címkézett gráfban $10^{10-2} = 10^8$ feszítőfa van, így a három szigetre egymástól függetlenül:
   $$10^8 \cdot 10^8 \cdot 10^8 = 10^{24} \text{ lehetőség}.$$
2. **A két hajójárat kiválasztása:**
   A $3$ szigetet összekötő két hajójárat csak két különböző sziget között mehet úgy, hogy a három szigetet összekössék (egy $P_3$ utat alkossanak a szigetek között):
   - Válasszuk ki, **melyik sziget legyen a középső** (amelyből mindkét hajójárat indul a másik két sziget felé): **$3$ lehetőség** (a $3$ sziget bármelyike).
   - Ezután a két hajójárat mindkét végpontját külön-külön ki kell választanunk a $10$-$10$ városból (vigyázat: a középső szigeten a két hajójárat indulhat *ugyanabból* a városból és *különböző* városokból is!):
     - az 1. hajójárat két végpontja: $10 \cdot 10 = 100$ lehetőség,
     - a 2. hajójárat két végpontja: $10 \cdot 10 = 100$ lehetőség.
   Összesen a hajójáratokra: $3 \cdot 100 \cdot 100 = 3 \cdot 10^4 = 30\,000$ lehetőség.
   *(Ellenőrzés a 71. feladat $n_1 n_2 n_3 \cdot n^{k-2}$ képletével: $k = 3$ komponens, $n_1 = n_2 = n_3 = 10$, $n = 30 \implies 10 \cdot 10 \cdot 10 \cdot 30^{3-2} = 30\,000$! ✓)*

A szorzási szabály szerint a minimális költségű hálózatok száma:
$$10^{24} \cdot 3 \cdot 10^4 = \mathbf{3 \cdot 10^{28}}.$$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=black, inner sep=1.4pt}
]
  \foreach \i/\x/\lbl in {1/0/1. sziget, 2/3.8/2. sziget (középső), 3/7.6/3. sziget} {
    \draw[rounded corners=10pt, fill=green!8, draw=green!50!black, thick] (\x-1.2, -0.9) rectangle (\x+1.2, 0.9);
    \node[font=\scriptsize\bfseries, green!40!black] at (\x, 1.18) {\lbl};
    \node[font=\tiny] at (\x, -1.2) {$10$ város, $9$ busz ($10^8$ fa)};
    \node[pt] (a\i) at (\x-0.6, 0.3) {};
    \node[pt] (b\i) at (\x-0.1, -0.3) {};
    \node[pt] (c\i) at (\x+0.5, 0.4) {};
    \node[pt] (d\i) at (\x+0.7, -0.2) {};
    \node[pt] (e\i) at (\x-0.7, -0.4) {};
    \draw[thick] (e\i) -- (a\i) -- (b\i) -- (c\i) -- (d\i);
  }
  \draw[very thick, blue!80!black, dashed] (d1) to[bend left=18] node[above, font=\scriptsize] {hajó ($2\text{ M}$)} (a2);
  \draw[very thick, blue!80!black, dashed] (d2) to[bend left=18] node[above, font=\scriptsize] {hajó ($2\text{ M}$)} (a3);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — minimális feszítőfa két súlyértékkel (és a 71. feladat képlete).**
Két különböző élsúllyal ($w_1 < w_2$) ellátott teljes gráfban a Kruskal-algoritmus először a könnyű ($w_1$-es) élek gráfjának feszítő erdőjét választja ki (itt $3$ független $K_{10}$ feszítőfáját), majd a komponenseket minimális számú ($k - 1$) nehéz éllel köti össze. Mivel a komponensek száma $k = 3$ és méreteik $10, 10, 10$, a 71. feladatból kapott $(n_1 n_2 n_3)\cdot n^{3-2}$ formula egyetlen sorban kiadja a hajójárat-választások $3 \cdot 10^4$-es számát, szorozva a belső fák $(10^8)^3$ számával!
:::

---

## 85*. feladat

Legyen $G$ véges, összefüggő, élsúlyozott gráf, $T_1$ és $T_2$ pedig két minimális feszítőfája. Bizonyítsd be, hogy bármely $e \in E(T_1) \setminus E(T_2)$ élhez található olyan $f \in E(T_2) \setminus E(T_1)$ él, amelyre mind $T_1 - e + f$, mind $T_2 - f + e$ minimális feszítőfa.

**Megoldás.**

Jelölje $w$ a súlyfüggvényt, és $W = w(T_1) = w(T_2)$ a minimális feszítőfák közös összsúlyát.

1. **Az $f$ él megkeresése (vágás és alapkör metszete):**
   - Ha a $T_1$ fából elhagyjuk az $e$ élt, akkor a $T_1 - e$ gráf két összefüggő komponensre esik szét; jelölje ezek csúcshalmazait $S$ és $V \setminus S$ (ahol $e$ egyik végpontja $S$-ben, a másik $V \setminus S$-ben van).
   - Mivel $T_1$ fa, az $e$ él az **egyetlen** éle $T_1$-nek, amely $S$ és $V \setminus S$ között fut!
   - Most tekintsük a $T_2$ fát és tegyük hozzá az $e \notin E(T_2)$ élt! Mivel $T_2$ összefüggő, az $e$ két végpontja között már létezik egy egyedi út $T_2$-ben; ez az út az $e$ éllel együtt pontosan egy egyszerű **$C$ kört** (az $e$ élhez tartozó alapkört) alkot $T_2 + e$-ben.
   - Mivel a $C$ kör az $e$ él mentén átlép $S$-ből $V \setminus S$-be, és zárt görbeként vissza is kell térnie $S$-be, a $C \setminus \{e\}$ útnak (amely teljes egészében $T_2$ éleiből áll!) tartalmaznia kell legalább egy olyan $f \in E(T_2)$ élt, amely szintén $S$ és $V \setminus S$ között fut!
   - Mivel $T_1$-nek az $e$-n kívül egyetlen $S$–$(V \setminus S)$ éle sincs és $f \neq e$, biztosan $f \notin E(T_1)$, tehát $f \in E(T_2) \setminus E(T_1)$.

2. **Mindkét kapott gráf feszítőfa:**
   - **$T_1 - e + f$ feszítőfa:** A $T_1 - e$ erdőnek két komponense van ($S$ és $V \setminus S$), összesen $n - 2$ éllel; az $f$ él pontosan e két komponenst köti össze, így az eredmény összefüggő, $n - 1$ élű gráf, tehát feszítőfa!
   - **$T_2 - f + e$ feszítőfa:** A $T_2 + e$ gráfnak $n$ éle és egyetlen köre van (a $C$ kör). Mivel $f \in E(C)$ rajta van ezen az egyetlen körön, $f$ elhagyásával egy $n - 1$ élű, körmentes (és összefüggő) gráfot, tehát feszítőfát kapunk!

3. **Mindkét feszítőfa minimális súlyú:**
   Mivel semelyik feszítőfa súlya nem lehet kisebb a $W$ minimális összsúlynál:
   $$W \le w(T_1 - e + f) = W - w(e) + w(f) \implies w(e) \le w(f),$$
   $$W \le w(T_2 - f + e) = W - w(f) + w(e) \implies w(f) \le w(e).$$
   A két egyenlőtlenségből együtt következik, hogy **$w(e) = w(f)$**!
   Ebből viszont $w(T_1 - e + f) = W - w(e) + w(f) = W$ és $w(T_2 - f + e) = W - w(f) + w(e) = W$, vagyis **mindkét új feszítőfa minimális súlyú**! $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick}
]
  \draw[rounded corners=12pt, fill=black!5, draw=black!50, thick] (-2.4, -1.1) rectangle (-0.5, 1.1);
  \draw[rounded corners=12pt, fill=black!5, draw=black!50, thick] (0.5, -1.1) rectangle (2.4, 1.1);
  \node[font=\small\bfseries] at (-1.45, 1.38) {$S$};
  \node[font=\small\bfseries] at (1.45, 1.38) {$V \setminus S$};
  \node[pt] (u1) at (-0.9, 0.55) {};
  \node[pt] (v1) at (0.9, 0.55) {};
  \node[pt] (u2) at (-0.9, -0.55) {};
  \node[pt] (v2) at (0.9, -0.55) {};
  \node[pt] (s1) at (-1.8, 0.0) {};
  \node[pt] (s2) at (1.8, 0.0) {};
  \draw[very thick, red!80!black] (u1) -- node[above, font=\scriptsize\bfseries] {$e \in T_1 \setminus T_2$} (v1);
  \draw[very thick, blue!80!black] (u2) -- node[below, font=\scriptsize\bfseries] {$f \in T_2 \setminus T_1$} (v2);
  \draw[thick, blue!80!black, dashed] (u1) -- (s1) -- (u2);
  \draw[thick, blue!80!black, dashed] (v1) -- (s2) -- (v2);
  \node[font=\tiny, blue!80!black] at (-1.65, -0.78) {$T_2$-beli út};
  \node[font=\tiny, blue!80!black] at (1.65, -0.78) {$T_2$-beli út};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — fundamentális vágás/kör és a szimmetrikus báziscsere.**
Ez az állítás a gráfelmélet és a matroidelmélet egyik alaptétele:
- Az $e$ és $f$ szerepe valójában duális: $e$ a $T_2$ fában egy alapkört hoz létre, amely metszi a $T_1$-beli $e$ él fundamentális vágását $(S, V \setminus S)$.
- Következménye (lásd a *2026.11.20-i házi feladat* 1. bizonyítását!): $T_1$ és $T_2$ súlymultihalmaza azonos, sőt bármely két minimális feszítőfa átvihető egymásba egyesével végzett, összsúlyt megőrző élcserékkel!
:::

---

## 86. feladat (házi feladat)

Egy gráfban minden csúcs foka legfeljebb 5. Bizonyítsd be, hogy a csúcsok 3 színnel színezhetők úgy, hogy minden csúcsnak legfeljebb 1 vele megegyező színű szomszédja legyen.

**Megoldás.**

*(Véges, egyszerű — vagy legalábbis hurokélmentes — gráfra; ha párhuzamos élek megengedettek, akkor „szomszéd” alatt a szomszédos csúcsokat értjük, de ha minden él szomszédsági incidenciát jelent, ugyanaz a bizonyítás érvényes a rossz élekre, ami erősebb!)*

Nevezzünk egy élt **rossznak** (monokromatikusnak), ha a két végpontja azonos színű. (Egy $v$ csúcsnak pontosan annyi vele megegyező színű szomszédja van egyszerű gráfban, ahány rossz él illeszkedik $v$-re!)

1. **Szélsőérték választása:**
   Mivel a gráf véges, véges sok ($3^n$) olyan színezés létezik, amely a $\{1, 2, 3\}$ színeket használja. Válasszunk ezek közül egy olyan $c$ színezést, amelyben a **rossz élek száma minimális**!
   Megmutatjuk, hogy ekkor *minden* csúcsnak legfeljebb $1$ vele megegyező színű szomszédja van.

2. **Indirekt feltevés és átszínezés (skatulyaelv a szomszédokra):**
   Tegyük fel indirekt, hogy van egy olyan $v$ csúcs, amelyhez **legalább $2$** azonos színű szomszéd (vagyis legalább $2$ rossz él) tartozik!
   - A $v$ csúcs színe legyen például az $1$-es. Ekkor $v$ legfeljebb $5$ szomszédja (rá illeszkedő éle) közül legalább $2$ szintén $1$-es színű.
   - A maradék két színre ($2$-es és $3$-as) így összesen legfeljebb $5 - 2 = \mathbf{3}$ szomszéd jut!
   - A skatulyaelv szerint a $2$-es és $3$-as szín közül **legalább az egyik legfeljebb $\lfloor 3/2 \rfloor = 1$ alkalommal** fordul elő $v$ szomszédai között! (Ha ugyanis mindkettő legalább $2$-szer fordulna elő, akkor legalább $2 + 2 = 4 > 3$ szomszéd lenne e két színből.)
   - Színezzük át $v$-t erre a ritkább színre (amelyikből legfeljebb $1$ van a szomszédok közt)!
     - A $v$-re illeszkedő rossz élek száma legalább $2$-ről legfeljebb $1$-re csökken (tehát legalább $1$-gyel csökken!).
     - A $v$-re nem illeszkedő élek állapota változatlan marad.
   - Következésképpen az egész gráfban a rossz élek száma szigorúan csökkent — ami ellentmond annak, hogy $c$-ben a rossz élek száma minimális volt!

Tehát ebben a minimális rossz élű $3$-színezésben minden csúcsnak legfeljebb $1$ vele megegyező színű szomszédja van. $\blacksquare$

::: elmelet
**Elméleti háttér — Lovász-féle hibás színezési lemma.**
*Általános tétel:* Ha egy véges egyszerű gráf maximális fokszáma $\Delta(G) \le d$, és $k$ színnel színezünk, akkor mindig létezik olyan $k$-színezés, amelyben minden csúcsnak legfeljebb $\left\lfloor \frac{d}{k} \right\rfloor$ azonos színű szomszédja van!
*Bizonyítás:* Minimalizáljuk a rossz élek számát! Ha egy $v$ csúcsnál $> \lfloor d/k \rfloor$ (azaz $\ge \lfloor d/k \rfloor + 1$) azonos színű szomszéd van, akkor a maradék $k - 1$ színre legfeljebb $d - (\lfloor d/k \rfloor + 1)$ szomszéd jut. Mivel $d < k(\lfloor d/k \rfloor + 1)$, ezért $d - (\lfloor d/k \rfloor + 1) < (k - 1)(\lfloor d/k \rfloor + 1)$, vagyis a skatulyaelv alapján a maradék $k - 1$ színből van egy olyan, amelyből legfeljebb $\lfloor d/k \rfloor$ található a szomszédok között — erre átszínezve csökken a rossz élek száma! $\blacksquare$
*(Itt $d = 5, k = 3 \implies \lfloor 5/3 \rfloor = 1$; a 75. feladatnál pedig $k = 2$ esetén minden csúcsnál $\le \lfloor \deg(v)/2 \rfloor$ rossz él van!)*
:::

---

## 87. feladat (házi feladat)

Egy teljes gráf ponthalmaza $x_1, x_2, \dots, x_k, y_1, y_2, \dots, y_l$. Az $(x_i, x_j)$ élek költsége (súlya) 1, az $(y_i, y_j)$ éleké 2, az $(x_i, y_j)$ éleké 3. Hány legolcsóbb feszítőfája van a gráfnak és mennyibe kerülnek ezek?

**Megoldás.**

*(Tegyük fel, hogy $k, l \ge 1$; a $k = 0$ vagy $l = 0$ elfajult eseteket külön is megadjuk a végén.)*

**A legolcsóbb feszítőfák költsége $\mathbf{k + 2l}$, és számuk $\mathbf{k^{k-1}\, l^{l-1}}$.**

### 1. A minimális költség és a minimális fák szerkezete ($k, l \ge 1$)

Jelölje $X = \{x_1, \dots, x_k\}$ és $Y = \{y_1, \dots, y_l\}$. A teljes gráfban $k + l$ csúcs van, tehát minden feszítőfának pontosan $k + l - 1$ éle van.
Egy tetszőleges $T$ feszítőfában jelölje:
- $a$ az $X$-en belüli ($1$ súlyú) élek számát,
- $b$ az $Y$-on belüli ($2$ súlyú) élek számát,
- $c$ az $X$ és $Y$ között futó ($3$ súlyú) élek számát.

Ekkor teljesülnek az alábbi feltételek:
1. $a + b + c = k + l - 1$ (összes élszám).
2. Mivel $T$ körmentes, az $X$-en belüli élek körmentes részgráfot alkotnak $k$ csúcson, így $a \le k - 1$; ugyanígy $b \le l - 1$.
3. Mivel $T$ összefüggő és $X, Y \neq \emptyset$, kell lennie legalább egy $X$ és $Y$ közötti élnek, azaz $c \ge 1$.

Írjuk fel a $T$ feszítőfa összköltségét, és helyettesítsük be a $c = (k + l - 1) - a - b$ összefüggést (vagy becsüljük közvetlenül!):
$$w(T) = a + 2b + 3c = 3(a + b + c) - 2a - b = 3(k + l - 1) - 2a - b.$$
Mivel $a \le k - 1$ és $b \le l - 1$:
$$w(T) \ge 3(k + l - 1) - 2(k - 1) - (l - 1) = (3k - 2k) + (3l - l) + (-3 + 2 + 1) = \mathbf{k + 2l}.$$

**Mikor áll fenn az egyenlőség?**
Pontosabban akkor, ha $a = k - 1$ és $b = l - 1$ (és ekkor $c = (k + l - 1) - (k - 1) - (l - 1) = 1$).
Ez pontosan azt jelenti, hogy egy $T$ feszítőfa **akkor és csak akkor** legolcsóbb ($k + 2l$ súlyú), ha:
- az $a = k - 1$ darab $XX$-él egy feszítőfát alkot az $X$ csúcsokon (hiszen $k$ csúcson $k - 1$ körmentes él = fa!),
- a $b = l - 1$ darab $YY$-él egy feszítőfát alkot az $Y$ csúcsokon, és
- pontosan **$1$ darab $XY$-él** köti össze az $X$-fát és az $Y$-fát!
*(Fordítva: ha e három teljesül, a kapott gráf összefüggő és $k + l - 1$ élű, tehát valóban feszítőfa, amelynek súlya $(k - 1)\cdot 1 + (l - 1)\cdot 2 + 1 \cdot 3 = k + 2l$!)*

### 2. A legolcsóbb feszítőfák száma ($k, l \ge 1$)

A fenti jellemzés szerint a három választás teljesen független egymástól:
- Az $X$ ($k$ címkézett csúcs) feszítőfáját Cayley tétele szerint **$k^{k-2}$**-féleképpen választhatjuk ($k = 1$-re $1^{-1} = 1$).
- Az $Y$ ($l$ címkézett csúcs) feszítőfáját Cayley tétele szerint **$l^{l-2}$**-féleképpen választhatjuk ($l = 1$-re $1^{-1} = 1$).
- A két fát összekötő egyetlen $x_i y_j$ élet **$k \cdot l$**-féleképpen választhatjuk ki ($k$ végpont $X$-ből, $l$ végpont $Y$-ból).

A szorzási szabály szerint a legolcsóbb feszítőfák száma:
$$k^{k-2} \cdot l^{l-2} \cdot (k \cdot l) = \mathbf{k^{k-1}\, l^{l-1}}.$$
*(Ellenőrzés: $k = l = 1$-re egyetlen $x_1 y_1$ él van: súlya $1 + 2 = 3$, száma $1^0 \cdot 1^0 = 1$. $k = 2, l = 2$-re: súlya $2 + 4 = 6$, száma $2^1 \cdot 2^1 = 4$ (az $X$-ben $x_1 x_2$, az $Y$-ban $y_1 y_2$, és a $4$ lehetséges keresztél egyike). ✓)*

*(Elfajult esetek: ha $l = 0$ és $k \ge 1$, a gráf $K_k$, a minimális költség $k - 1$, a fák száma $k^{k-2}$; ha $k = 0$ és $l \ge 1$, a gráf $K_l$, a költség $2(l - 1)$, a fák száma $l^{l-2}$.)*

::: elmelet
**Elméleti háttér — a Kruskal-algoritmus szintre bontása.**
A Kruskal-algoritmus természetesen ugyanezt az eredményt adja: először az $1$ súlyú élekből választ egy feszítőfát $X$-en ($k - 1$ él), majd a $2$ súlyúakból egy feszítőfát $Y$-on ($l - 1$ él), végül egyetlen $3$ súlyú éllel összekapcsolja a két komponenst. Az egyenlőtlenséges bizonyítás külön előnye, hogy közvetlenül igazolja, hogy *egyetlen más szerkezetű* feszítőfa sem érheti el az optimális költséget!
:::

---

## 88. feladat (házi feladat)

a) Mi lehet az $x$ értéke, ha a $2, 10, 4, 6, 10, 1, 3, x$ Prüfer-kódhoz tartozó fában négy levél van? Rajzoljuk fel az $x$ legnagyobb értékéhez tartozó fát!

b) Válasszuk meg $x$ értékét úgy, hogy az alábbi sorozat olyan fát kódoljon, melynek minden foka páratlan: $2, 3, x, 3, 2, 4, 4, 3$. Rajzold is fel a kapott fát!

**Megoldás.**

Mindkét feladatban a Prüfer-kód hossza $8$, ezért a csúcsszám $n = 8 + 2 = \mathbf{10}$, és a csúcsok $\{1, 2, \dots, 10\}$. Tehát $x \in \{1, 2, \dots, 10\}$.

### (a) $2, 10, 4, 6, 10, 1, 3, x$ — pontosan $4$ levél

Egy fa **levelei** pontosan azok a csúcsok, amelyek **nem szerepelnek a Prüfer-kódban**!
Nézzük meg, mely csúcsok szerepelnek az $x$ nélküli $7$ elemű $\{2, 10, 4, 6, 10, 1, 3\}$ kódrészletben:
- *Szereplő csúcsok:* $\{1, 2, 3, 4, 6, 10\}$ ($6$ db különböző csúcs).
- *Még nem szereplő csúcsok:* $\{5, 7, 8, 9\}$ ($4$ db csúcs).

Ahhoz, hogy a fának pontosan $4$ levele legyen, az utolsó $x$ pozíció **nem csökkentheti** a nem szereplő csúcsok számát — vagyis $x$-nek olyan számnak kell lennie, amely **már szerepel** a kódban!
- Ha $x \in \{5, 7, 8, 9\}$, akkor az a csúcs többé nem levél, így csak $3$ levél maradna.
- Ha $x \in \{1, 2, 3, 4, 6, 10\}$, akkor pontosan a $\{5, 7, 8, 9\}$ csúcsok lesznek a levelek ($4$ db).

Tehát **$x \in \{1, 2, 3, 4, 6, 10\}$**, és a legnagyobb lehetséges érték **$x = 10$**.

Dekódoljuk a $(2, 10, 4, 6, 10, 1, 3, 10)$ Prüfer-kódot ($n = 10$):

| Lépés | Hátralévő kód | Még szabad csúcsok | Legkisebb kódmentes levél | Behúzott él |
|:-:|:--|:--|:-:|:-:|
| 1 | $2, 10, 4, 6, 10, 1, 3, 10$ | $\{1, \dots, 10\}$ | $5$ | **$\{5, 2\}$** |
| 2 | $10, 4, 6, 10, 1, 3, 10$ | $\{1, 2, 3, 4, 6, 7, 8, 9, 10\}$ | $2$ | **$\{2, 10\}$** |
| 3 | $4, 6, 10, 1, 3, 10$ | $\{1, 3, 4, 6, 7, 8, 9, 10\}$ | $7$ | **$\{7, 4\}$** |
| 4 | $6, 10, 1, 3, 10$ | $\{1, 3, 4, 6, 8, 9, 10\}$ | $4$ | **$\{4, 6\}$** |
| 5 | $10, 1, 3, 10$ | $\{1, 3, 6, 8, 9, 10\}$ | $6$ | **$\{6, 10\}$** |
| 6 | $1, 3, 10$ | $\{1, 3, 8, 9, 10\}$ | $8$ | **$\{8, 1\}$** |
| 7 | $3, 10$ | $\{1, 3, 9, 10\}$ | $1$ | **$\{1, 3\}$** |
| 8 | $10$ | $\{3, 9, 10\}$ | $3$ | **$\{3, 10\}$** |
| Vége | (üres) | $\{9, 10\}$ | — | **$\{9, 10\}$** |

**A fa élei:** $\{5,2\}, \{2,10\}, \{7,4\}, \{4,6\}, \{6,10\}, \{8,1\}, \{1,3\}, \{3,10\}, \{9,10\}$ (ellenőrzés: a levelek pontosan $\{5, 7, 8, 9\}$, számuk $4$; $\deg(10) = 4$!).

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \node[pt, label=above left:{10}] (10) at (0, 0) {};
  \node[pt, label=above:{2}] (2) at (-1, 0) {};
  \node[pt, label=above:{5}] (5) at (-2, 0) {};
  \node[pt, label=above:{6}] (6) at (1, 0) {};
  \node[pt, label=above:{4}] (4) at (2, 0) {};
  \node[pt, label=above:{7}] (7) at (3, 0) {};
  \node[pt, label=right:{3}] (3) at (0, -0.9) {};
  \node[pt, label=right:{1}] (1) at (0, -1.8) {};
  \node[pt, label=right:{8}] (8) at (0, -2.7) {};
  \node[pt, label=right:{9}] (9) at (0, 0.9) {};
  \draw (5) -- (2) -- (10) -- (6) -- (4) -- (7);
  \draw (10) -- (3) -- (1) -- (8); \draw (10) -- (9);
\end{tikzpicture}
\end{adjustbox}
\end{center}

### (b) $2, 3, x, 3, 2, 4, 4, 3$ — minden fok páratlan

Egy $i$ csúcs foka $\deg(i) = 1 + c_i$, ahol $c_i$ az $i$ előfordulásainak száma a Prüfer-kódban.
Ezért $\deg(i)$ pontosan akkor **páratlan**, ha $c_i = \deg(i) - 1$ **páros** — azaz **minden egyes szám páros sokszor ($0, 2, 4, \dots$) szerepel a kódban**!

Számoljuk meg az előfordulásokat az $x$ nélküli $7$ pozíción ($2, 3, 3, 2, 4, 4, 3$):
- $2$: **2-szer** (páros),
- $4$: **2-szer** (páros),
- $3$: **3-szor** (**páratlan**!),
- minden más szám ($1, 5, 6, 7, 8, 9, 10$): **0-szor** (páros).

Ha $x \neq 3$ lenne, akkor $3$ továbbra is $3$-szor szerepelne ($\deg(3) = 4$, páros!), és $x$ is $1$-szer ($\deg(x) = 2$, páros!). Egyedül **$x = 3$** teszi a $3$ előfordulásait párossá ($3 + 1 = 4$-szer, azaz $\deg(3) = 5$), miközben a többi szám előfordulása páros marad!

Tehát **$x = 3$**. Dekódoljuk a $(2, 3, 3, 3, 2, 4, 4, 3)$ Prüfer-kódot ($n = 10$):

| Lépés | Hátralévő kód | Még szabad csúcsok | Legkisebb kódmentes levél | Behúzott él |
|:-:|:--|:--|:-:|:-:|
| 1 | $2, 3, 3, 3, 2, 4, 4, 3$ | $\{1, \dots, 10\}$ | $1$ | **$\{1, 2\}$** |
| 2 | $3, 3, 3, 2, 4, 4, 3$ | $\{2, 3, 4, 5, 6, 7, 8, 9, 10\}$ | $5$ | **$\{5, 3\}$** |
| 3 | $3, 3, 2, 4, 4, 3$ | $\{2, 3, 4, 6, 7, 8, 9, 10\}$ | $6$ | **$\{6, 3\}$** |
| 4 | $3, 2, 4, 4, 3$ | $\{2, 3, 4, 7, 8, 9, 10\}$ | $7$ | **$\{7, 3\}$** |
| 5 | $2, 4, 4, 3$ | $\{2, 3, 4, 8, 9, 10\}$ | $8$ | **$\{8, 2\}$** |
| 6 | $4, 4, 3$ | $\{2, 3, 4, 9, 10\}$ | $2$ | **$\{2, 4\}$** |
| 7 | $4, 3$ | $\{3, 4, 9, 10\}$ | $9$ | **$\{9, 4\}$** |
| 8 | $3$ | $\{3, 4, 10\}$ | $4$ | **$\{4, 3\}$** |
| Vége | (üres) | $\{3, 10\}$ | — | **$\{3, 10\}$** |

**A fa élei:** $\{1,2\}, \{5,3\}, \{6,3\}, \{7,3\}, \{8,2\}, \{2,4\}, \{9,4\}, \{4,3\}, \{3,10\}$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=black, inner sep=1.5pt}
]
  \node[pt, label=below:{3}] (3) at (0, 0) {};
  \node[pt, label=right:{5}] (5) at (0.9, 0.9) {};
  \node[pt, label=right:{6}] (6) at (1.2, 0) {};
  \node[pt, label=right:{7}] (7) at (0.9, -0.9) {};
  \node[pt, label=above:{10}] (10) at (0, 1.1) {};
  \node[pt, label=above:{4}] (4) at (-1.2, 0) {};
  \node[pt, label=below:{9}] (9) at (-1.2, -1) {};
  \node[pt, label=above:{2}] (2) at (-2.4, 0) {};
  \node[pt, label=left:{1}] (1) at (-3.2, 0.7) {};
  \node[pt, label=left:{8}] (8) at (-3.2, -0.7) {};
  \draw (3) -- (5); \draw (3) -- (6); \draw (3) -- (7); \draw (3) -- (10);
  \draw (3) -- (4) -- (2); \draw (4) -- (9); \draw (2) -- (1); \draw (2) -- (8);
\end{tikzpicture}
\end{adjustbox}
\end{center}

*Ellenőrzés:* $\deg(3) = 5$, $\deg(2) = \deg(4) = 3$, a többi $7$ csúcs ($1, 5, 6, 7, 8, 9, 10$) foka $1$ — valóban minden fokszám páratlan! ✓

::: elmelet
**Elméleti háttér — levelek és fokparitás a Prüfer-kódból.**
A Prüfer-kód két azonnali inverz kapcsolatot ad a fa szerkezetével:
1. A fa leveleinek száma $L = n - (\text{a kódban szereplő különböző számok száma})$ — ezért bármely fa pontosan annyi levelű, ahány szám kimarad a kódból.
2. Minden csúcs foka pontosan akkor páratlan, ha a kódban minden elem páros sokszor szerepel; ebből az is látszik, hogy a kód hossza ($n - 2$) páros, vagyis **csak páros csúcsszámú fában lehet minden csúcs foka páratlan** (ami persze a kézfogási lemmából is azonnal következik!).
:::
