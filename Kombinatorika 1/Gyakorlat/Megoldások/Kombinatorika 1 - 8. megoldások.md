# Kombinatorika 1 – 8. feladatsor – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:
- **Gráfparaméterek ($G = (V, E)$, $n = |V(G)|$):**
  - $\chi(G)$ (**kromatikus szám**): a csúcsok jó színezéséhez szükséges színek minimális száma.
  - $\chi'(G)$ (**élkromatikus szám**): az élek jó színezéséhez szükséges színek minimális száma.
  - $\omega(G)$ (**klikkszám**): a legnagyobb teljes részgráf ($K_k$) csúcsainak száma.
  - $\alpha(G)$ (**függetlenségi szám**): a páronként nem szomszédos (független) csúcsok maximális száma.
  - $\tau(G)$ (**lefogó csúcsok minimális száma**): a legkisebb olyan $T \subseteq V$ halmaz mérete, amely a gráf minden éléből tartalmaz legalább egy végpontot.
  - $\nu(G)$ (**párosítási szám / független élek maximális száma**): a páronként közös végpont nélküli élek (párosítás) maximális mérete.
  - $\varrho(G)$ (**lefogó élek minimális száma**): a legkisebb olyan $F \subseteq E$ élhalmaz mérete, amely a gráf minden csúcsát lefedi (csak izolált csúcs nélküli gráfra értelmezett).
- **Gallai-tételek:** Minden $n$ csúcsú gráfra $\alpha(G) + \tau(G) = n$, és ha $G$-ben nincs izolált csúcs, akkor $\nu(G) + \varrho(G) = n$.
- **Kőnig-tétel:** Minden páros gráfban $\nu(G) = \tau(G)$ (és ha nincs izolált csúcs, $\alpha(G) = \varrho(G)$), továbbá $\chi'(G) = \Delta(G)$.
- **Hall- és Frobenius-tétel:** Az $(A, B)$ osztályú páros gráfban pontosan akkor van $A$-t fedő párosítás, ha minden $X \subseteq A$-ra $|N(X)| \ge |X|$ (**Hall-feltétel**); teljes párosítás pedig pontosan akkor van, ha $|A| = |B|$ és teljesül a Hall-feltétel.
- **Tutte-tétel:** Egy $G$ gráfban pontosan akkor van teljes párosítás, ha minden $X \subseteq V(G)$ csúcshalmazra a $G - X$ gráf páratlan csúcsszámú komponenseinek száma legfeljebb $|X|$, azaz $c_{\mathrm{ptl}}(X) \le |X|$.

---

## 127. feladat

Legyen a $G$ gráf csúcshalmaza $\{1, 2, \dots, 88\}$. Az $i$ és $j$ csúcsok pontosan akkor szomszédosak, ha $0 < |i - j| \le 2$. Határozd meg a $\chi(G)$, $\chi'(G)$, $\omega(G)$, $\nu(G)$, $\tau(G)$, $\varrho(G)$ és $\alpha(G)$ gráfparaméterek értékét. Indokolj!

**Megoldás.**

A gráf csúcsainak száma $n = |V(G)| = 88$, és nincs benne izolált csúcs.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  c1/.style={circle, draw=red!80!black, fill=red!20, inner sep=1.8pt, font=\scriptsize\bfseries},
  c2/.style={circle, draw=blue!80!black, fill=blue!18, inner sep=1.8pt, font=\scriptsize},
  c3/.style={circle, draw=green!55!black, fill=green!18, inner sep=1.8pt, font=\scriptsize}
]
  \node[c1] (v1) at (0, 0) {1};
  \node[c2] (v2) at (1.2, 0) {2};
  \node[c3] (v3) at (2.4, 0) {3};
  \node[c1] (v4) at (3.6, 0) {4};
  \node[c2] (v5) at (4.8, 0) {5};
  \node[c3] (v6) at (6.0, 0) {6};
  \node[font=\small] (dots) at (7.1, 0) {$\dots$};
  \node[c3] (v87) at (8.2, 0) {87};
  \node[c1] (v88) at (9.4, 0) {88};

  \draw[very thick, red!80!black] (v1) -- (v2);
  \draw[thick, black!60] (v2) -- (v3);
  \draw[very thick, red!80!black] (v3) -- (v4);
  \draw[thick, black!60] (v4) -- (v5);
  \draw[very thick, red!80!black] (v5) -- (v6);
  \draw[very thick, red!80!black] (v87) -- (v88);

  \draw[thick, black!55] (v1) to[bend left=35] (v3);
  \draw[thick, black!55] (v3) to[bend left=35] (v5);
  \draw[thick, black!55] (v2) to[bend right=35] (v4);
  \draw[thick, black!55] (v4) to[bend right=35] (v6);

  \draw[rounded corners=5pt, dashed, blue!70!black] (-0.4, -0.55) rectangle (2.8, 0.65);
  \draw[rounded corners=5pt, dashed, blue!70!black] (3.2, -0.55) rectangle (6.4, 0.65);
  \node[font=\tiny, blue!75!black] at (1.2, -0.82) {$K_3$ blokk};
  \node[font=\tiny, blue!75!black] at (4.8, -0.82) {$K_3$ blokk};
\end{tikzpicture}
\end{adjustbox}
\end{center}

1. **Klikkszám ($\omega(G) = \mathbf{3}$):**
   - Bármely három egymást követő szám (pl. $\{1, 2, 3\}$) páronként legfeljebb $2$ különbségű, így háromszöget ($K_3$) alkot $\implies \omega(G) \ge 3$.
   - Ha kiválasztunk $4$ különböző csúcsot, $i_1 < i_2 < i_3 < i_4$, akkor $i_4 - i_1 \ge 3 > 2$, tehát $i_1$ és $i_4$ nem szomszédosak $\implies$ nincs $K_4$, vagyis $\omega(G) = \mathbf{3}$.

2. **Kromatikus szám ($\chi(G) = \mathbf{3}$):**
   - Mivel $\omega(G) = 3$, szükséges legalább $3$ szín: $\chi(G) \ge \omega(G) = 3$.
   - A $c(i) = (i \bmod 3) \in \{0, 1, 2\}$ színezés szabályos $3$-színezés, mert ha $0 < |i - j| \le 2$, akkor $i - j$ nem osztható $3$-mal, így $c(i) \neq c(j)$. Tehát $\chi(G) = \mathbf{3}$.

3. **Élkromatikus szám ($\chi'(G) = \mathbf{4}$):**
   - Minden $3 \le i \le 86$ belső csúcsnak $4$ szomszédja van ($i-2, i-1, i+1, i+2$), így a maximális fokszám $\Delta(G) = 4 \implies \chi'(G) \ge \Delta(G) = 4$.
   - Az élek $4$ színnel kiszínezhetők $3$ él-diszjunkt útra bontva:
     - az $\{i, i+1\}$ ($i = 1, \dots, 87$) út éleit felváltva az $1$-es és $2$-es színnel,
     - a páratlan csúcsok $\{1, 3\}, \{3, 5\}, \dots, \{85, 87\}$ útjának éleit felváltva a $3$-as és $4$-es színnel,
     - a páros csúcsok $\{2, 4\}, \{4, 6\}, \dots, \{86, 88\}$ útjának éleit szintén felváltva a $3$-as és $4$-es színnel színezzük.
     Így $\chi'(G) = \mathbf{4}$.

4. **Párosítási szám ($\nu(G) = \mathbf{44}$):**
   - Mivel $n = 88$, bármely párosítás legfeljebb $\lfloor 88/2 \rfloor = 44$ élt tartalmazhat ($\nu(G) \le 44$).
   - Az $M = \{\{1, 2\}, \{3, 4\}, \dots, \{87, 88\}\}$ élhalmaz $44$ darab páronként csúcsdiszjunkt élből áll (teljes párosítás), így $\nu(G) = \mathbf{44}$.

5. **Lefogó élek minimális száma ($\varrho(G) = \mathbf{44}$):**
   - A második Gallai-tétel szerint $\nu(G) + \varrho(G) = n = 88$, ahonnan $\varrho(G) = 88 - 44 = \mathbf{44}$. (Ugyanaz a $44$ élű teljes párosítás minden csúcsot lefed, és egy él legfeljebb $2$ csúcsot fedhet, így $\varrho(G) \ge 88/2 = 44$.)

6. **Függetlenségi szám ($\alpha(G) = \mathbf{30}$):**
   - Osszuk a $\{1, 2, \dots, 88\}$ csúcshalmazt $29$ darab hármas blokkra és egyetlen maradék csúcsra ($88 = 29 \cdot 3 + 1$):
     $$B_k = \{3k - 2, 3k - 1, 3k\} \quad (k = 1, \dots, 29), \qquad B_{30} = \{88\}.$$
     Mivel minden $B_k$ ($1 \le k \le 29$) egy $K_3$ klikk, bármely független csúcshalmaz minden $B_k$-ból legfeljebb $1$ csúcsot tartalmazhat, és $B_{30}$-ból is legfeljebb $1$-et, így $\alpha(G) \le 29 + 1 = 30$.
   - Másrészt az $I = \{1, 4, 7, \dots, 85, 88\} = \{3k + 1 : 0 \le k \le 29\}$ halmaz pontosan $30$ elemű, és bármely két elemének különbsége legalább $3 > 2$, tehát független! Így $\alpha(G) = \mathbf{30}$.

7. **Lefogó csúcsok minimális száma ($\tau(G) = \mathbf{58}$):**
   - Az első Gallai-tétel szerint $\alpha(G) + \tau(G) = n = 88$, ahonnan $\tau(G) = 88 - 30 = \mathbf{58}$. (Közvetlenül: a $29$ darab diszjunkt $B_k$ háromszög mindegyikének éleit csak legalább $2$-$2$ csúccsal lehet lefogni, így $\tau(G) \ge 29 \cdot 2 = 58$, és a $V(G) \setminus I$ halmaz $58$ csúcsa minden élt lefog.)

**Összefoglalva:** $\chi(G) = 3$, $\chi'(G) = 4$, $\omega(G) = 3$, $\nu(G) = 44$, $\tau(G) = 58$, $\varrho(G) = 44$, $\alpha(G) = 30$.

::: elmelet
**Elméleti háttér — a hét gráfparaméter meghatározásának sémája.** Egy konkrét gráfnál minden paraméterhez érdemes **alsó és felső becslést** adni: $\omega$ és $\chi$ egymást szorítja ($\omega \le \chi$, és egy $k$-színezés $\chi \le k$-t ad); $\chi'$-t a $\Delta \le \chi'$ korlát és egy konkrét élszínezés; $\nu$-t és $\alpha$-t egy konkrét párosítás, illetve klikk-felbontás ($V = \bigsqcup B_k \implies \alpha \le \sum \alpha(G[B_k])$); végül $\tau = n - \alpha$ és $\varrho = n - \nu$ a két Gallai-tételből azonnal adódik.
:::

---

## 128. feladat

Határozd meg az $\alpha(\overline{C_n})$, $\nu(\overline{C_n})$, $\tau(\overline{C_n})$, $\varrho(\overline{C_n})$ értékeket. Itt $\overline{C_n}$ az $n$ hosszúságú kör komplementerét jelöli.

**Megoldás.**

Jelölje a $C_n$ kör csúcsait sorban $1, 2, \dots, n$ ($n \ge 3$).

**Speciális eset ($n = 3$):** A $C_3 = K_3$ komplementere a $\overline{C_3} = \overline{K_3}$ üres gráf ($3$ izolált csúcs, $0$ él). Erre:
$$\alpha(\overline{C_3}) = \mathbf{3}, \qquad \nu(\overline{C_3}) = \mathbf{0}, \qquad \tau(\overline{C_3}) = \mathbf{0}, \qquad \varrho(\overline{C_3}) \text{ \textbf{nem értelmezett} (izolált csúcsok miatt)}.$$

**Általános eset ($n \ge 4$):** Ekkor $\overline{C_n}$ minden csúcsának foka $n - 3 \ge 1$, tehát nincs izolált csúcs.

1. **$\alpha(\overline{C_n}) = \mathbf{2}$ ($n \ge 4$):**
   Egy csúcshalmaz pontosan akkor független $\overline{C_n}$-ben, ha teljes részgráfot (klikket) feszít $C_n$-ben, vagyis $\alpha(\overline{C_n}) = \omega(C_n)$. Mivel $n \ge 4$ esetén a $C_n$ körben van él, de nincs háromszög ($K_3$), ezért $\omega(C_n) = 2$, így **$\alpha(\overline{C_n}) = 2$**.

2. **$\tau(\overline{C_n}) = \mathbf{n - 2}$ ($n \ge 4$):**
   Az első Gallai-tétel ($\alpha + \tau = n$) alapján:
   $$\tau(\overline{C_n}) = n - \alpha(\overline{C_n}) = \mathbf{n - 2}.$$

3. **$\nu(\overline{C_n}) = \mathbf{\lfloor n/2 \rfloor}$ ($n \ge 4$):**
   - Bármely $n$ csúcsú gráfban $\nu \le \lfloor n/2 \rfloor$.
   - Megmutatjuk, hogy $k = \lfloor n/2 \rfloor \ge 2$ darab független él (főátló) mindig kiválasztható $\overline{C_n}$-ben:
     $$M = \big\{\{1, k+1\},\ \{2, k+2\},\ \dots,\ \{k, 2k\}\big\}.$$
     Ez a $k = \lfloor n/2 \rfloor$ darab él páronként diszjunkt (az $1, 2, \dots, 2k$ csúcsokat fedi le), és mindegyikük valóban éle $\overline{C_n}$-nek, mert a két végpont távolsága a $C_n$ körön $\min(k, n - k) \ge 2$ (hiszen $n \ge 4 \implies k = \lfloor n/2 \rfloor \ge 2$ és $n - k = \lceil n/2 \rceil \ge 2$, tehát nem szomszédosak $C_n$-ben).
     Ezért **$\nu(\overline{C_n}) = \lfloor n/2 \rfloor$**.

4. **$\varrho(\overline{C_n}) = \mathbf{\lceil n/2 \rceil}$ ($n \ge 4$):**
   Mivel $n \ge 4$-re nincs izolált csúcs, a második Gallai-tétel ($\nu + \varrho = n$) szerint:
   $$\varrho(\overline{C_n}) = n - \nu(\overline{C_n}) = n - \lfloor n/2 \rfloor = \mathbf{\lceil n/2 \rceil}.$$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick}
]
  % C4 komplementere (n=4)
  \begin{scope}[xshift=0cm]
    \foreach \i/\ang in {1/135, 2/45, 3/-45, 4/-135} {
      \node[pt, label=\ang:{\scriptsize \i}] (a\i) at (\ang:1.05) {};
    }
    \draw[dashed, black!30] (a1)--(a2)--(a3)--(a4)--(a1);
    \draw[very thick, red!80!black] (a1)--(a3);
    \draw[very thick, red!80!black] (a2)--(a4);
    \node at (0, -1.55) {\scriptsize $\overline{C_4} \cong 2K_2$: $\nu=2, \varrho=2$};
  \end{scope}

  % C5 komplementere (n=5)
  \begin{scope}[xshift=4.3cm]
    \foreach \i in {1,...,5} {
      \pgfmathsetmacro{\ang}{90 - (\i-1)*72}
      \node[pt, label=\ang:{\scriptsize \i}] (b\i) at (\ang:1.05) {};
    }
    \draw[thick, black!45] (b1)--(b3)--(b5)--(b2)--(b4)--(b1);
    \draw[very thick, red!80!black] (b1)--(b3);
    \draw[very thick, red!80!black] (b2)--(b4);
    \node at (0, -1.55) {\scriptsize $\overline{C_5} \cong C_5$: $\nu=2, \varrho=3$};
  \end{scope}

  % C6 komplementere (n=6)
  \begin{scope}[xshift=8.6cm]
    \foreach \i in {1,...,6} {
      \pgfmathsetmacro{\ang}{90 - (\i-1)*60}
      \node[pt, label=\ang:{\scriptsize \i}] (c\i) at (\ang:1.05) {};
    }
    \draw[thick, black!35] (c1)--(c3)--(c5)--(c1);
    \draw[thick, black!35] (c2)--(c4)--(c6)--(c2);
    \draw[very thick, red!80!black] (c1)--(c4);
    \draw[very thick, red!80!black] (c2)--(c5);
    \draw[very thick, red!80!black] (c3)--(c6);
    \node at (0, -1.55) {\scriptsize $\overline{C_6}$: $3$ főátló, $\nu=3, \varrho=3$};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — komplementer gráf paraméterei.** Komplementer gráfra mindig igaz, hogy $\alpha(\overline{G}) = \omega(G)$ (és $\omega(\overline{G}) = \alpha(G)$), így $\tau(\overline{G}) = n - \omega(G)$ azonnal számolható az eredeti gráfból. A párosítási számra ($\nu$) nincs egyszerű képlet a komplementerből, de $\overline{C_n}$-ben ($n \ge 4$) a szemközti ($\lfloor n/2 \rfloor$ lépésnyi távolságú) csúcspárok mindig független átlókat adnak.
:::

---

## 129. feladat

Döntsd el minden állításról, hogy az izolált csúcs nélküli egyszerű gráfok mindegyikére (M), csak némelyikére (N), vagy egyikére sem (S) igaz. Bizonyíts, vagy adj példát és ellenpéldát.

| Állítás | Válasz | Állítás | Válasz |
| :--- | :---: | :--- | :---: |
| 1. $|V(G)| = 20, \ \nu(G) = 12$ | **S** | 5. $\alpha(G) \ge \nu(G)$ | **N** |
| 2. $G \text{ páros} \Rightarrow \alpha(G) \ge \Delta(G)$ | **M** | 6. $\varrho(G) \ge \alpha(G)$ | **M** |
| 3. $\alpha(G) \ge 2$ | **N** | 7. $\nu(G) = \tau(G)$ | **N** |
| 4. $\varrho(G) \ge \tau(G)$ | **N** | 8. $G \text{ fa} \Rightarrow \nu(G) = 1$ | **N** |

**Megoldás és indoklás.** *(Alapsokaság: izolált csúcs nélküli egyszerű gráfok, tehát $\delta(G) \ge 1$ és $n = |V(G)| \ge 2$.)*

1. **$|V(G)| = 20, \ \nu(G) = 12$ — S (egyikére sem igaz):**
   Egy $\nu(G)$ élből álló párosítás élei páronként csúcsdiszjunktak, így összesen $2\nu(G)$ különböző csúcsot fednek le. Ezért minden gráfban $2\nu(G) \le |V(G)|$, azaz $|V(G)| = 20$ esetén $\nu(G) \le 10 < 12$.

2. **$G \text{ páros} \Rightarrow \alpha(G) \ge \Delta(G)$ — M (mindegyikére igaz):**
   Ha $G$ nem páros, az implikáció előtagja hamis, így az állítás igaz. Ha $G = (A, B, E)$ páros gráf, legyen $v \in V(G)$ egy maximális fokú csúcs ($d(v) = \Delta(G)$). Mivel $G$ egyszerű és páros, $v$ összes szomszédja ($N(v)$, amelynek mérete $\Delta(G)$) a másik színosztályban helyezkedik el, így $N(v)$ független csúcshalmaz! Következésképpen $\alpha(G) \ge |N(v)| = \Delta(G)$. $\blacksquare$

3. **$\alpha(G) \ge 2$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* $G = P_3$ ($3$ csúcsú út): két végpontja nem szomszédos, így $\alpha(P_3) = 2 \ge 2$.
   - *Ellenpélda (hamis):* $G = K_2$ (vagy bármely $K_n$, $n \ge 2$): nincs izolált csúcsa, és bármely két csúcs szomszédos, így $\alpha(K_n) = 1 < 2$.

4. **$\varrho(G) \ge \tau(G)$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* $G = K_{1,3}$ csillaggráf: $\varrho(K_{1,3}) = 3 \ge 1 = \tau(K_{1,3})$ (vagy $G = K_2$: $\varrho = 1 \ge 1 = \tau$).
   - *Ellenpélda (hamis):* $G = K_4$ teljes gráf ($n = 4$): egyetlen csúcs sem szomszédos önmagával, de minden pár között van él, így $\alpha(K_4) = 1 \implies \tau(K_4) = 4 - 1 = 3$; ugyanakkor két diszjunkt él lefedi mind a $4$ csúcsot, így $\nu(K_4) = 2 \implies \varrho(K_4) = 4 - 2 = 2 < 3 = \tau(K_4)$.

5. **$\alpha(G) \ge \nu(G)$ — N (csak némelyikére igaz):**
   *(Megjegyzés: a két Gallai-tételből $\alpha + \tau = n = \nu + \varrho \implies \alpha - \nu = \varrho - \tau$, tehát ez az állítás minden izolált csúcs nélküli gráfra pontosan akkor igaz, amikor az előző 4. állítás!)*
   - *Példa (igaz):* $G = K_{1,3}$ csillaggráf: $\alpha(K_{1,3}) = 3 \ge 1 = \nu(K_{1,3})$.
   - *Ellenpélda (hamis):* $G = K_4$: $\alpha(K_4) = 1 < 2 = \nu(K_4)$.

6. **$\varrho(G) \ge \alpha(G)$ — M (mindegyikére igaz):**
   Legyen $U$ egy maximális független csúcshalmaz ($|U| = \alpha(G)$) és $F$ egy minimális lefogó élhalmaz ($|F| = \varrho(G)$). Az $F$ élhalmaz minden $u \in U$ csúcsot lefed, de mivel $U$-n belül egyetlen él sem fut, $F$ minden éle legfeljebb egyetlen $U$-beli csúcsra illeszkedhet. Így $U$ lefedéséhez legalább $|U|$ külön él kell: $|F| \ge |U|$, azaz $\varrho(G) \ge \alpha(G)$. $\blacksquare$

7. **$\nu(G) = \tau(G)$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* Bármely páros gráf (Kőnig tétele), pl. $G = K_2$ ($\nu = \tau = 1$) vagy $G = C_4$ ($\nu = \tau = 2$).
   - *Ellenpélda (hamis):* $G = K_3$ háromszög: $\nu(K_3) = 1$, de egyetlen csúcs csak $2$ élt fog le, a szemközti élt nem, így $\tau(K_3) = 2 \neq 1$.

8. **$G \text{ fa} \Rightarrow \nu(G) = 1$ — N (csak némelyikére igaz):**
   - *Példa (igaz):* $G = K_{1,3}$ csillagfa: fa, és minden éle a középpontban találkozik, így $\nu(K_{1,3}) = 1$.
   - *Ellenpélda (hamis):* $G = P_4$ ($4$ csúcsú út: $1 - 2 - 3 - 4$): fa, nincs izolált csúcsa, de a $\{1, 2\}$ és $\{3, 4\}$ élek függetlenek, így $\nu(P_4) = 2 \neq 1$.

::: elmelet
**Elméleti háttér — paraméter-egyenlőtlenségek és a Gallai-kapcsolat.** Az általánosan mindig igaz alapegyenlőtlenségek: $\nu \le \tau$, $\alpha \le \varrho$, $2\nu \le n \le 2\varrho$. A Gallai-tételek ($\alpha + \tau = n = \nu + \varrho$) miatt bármely két paraméter összehasonlítása átírható a párjukra: például $\alpha \ge \nu \iff \varrho \ge \tau$. Ez az egyenlőtlenség a „ritka, csillagszerű” gráfokra teljesül, a „sűrű, klikkszerű” gráfokra ($K_n$, $n \ge 4$) viszont megfordul!
:::

---

## 130. feladat

Bizonyítsuk be, hogy tetszőleges egyszerű gráfra fennáll a $|V(G)| \le \chi(G) \cdot \alpha(G)$ egyenlőtlenség!

**Megoldás.**

Legyen $k = \chi(G)$, és tekintsük a $G$ gráf csúcsainak egy szabályos $k$-színezését. Ez a színezés a $V(G)$ csúcshalmazt $k$ darab páronként diszjunkt színosztályra bontja:
$$V(G) = V_1 \sqcup V_2 \sqcup \dots \sqcup V_k.$$
Mivel a színezés szabályos, azonos színű csúcsok között nem futhat él, vagyis minden egyes $V_i$ ($i = 1, \dots, k$) színosztály **független csúcshalmaz** $G$-ben.
A függetlenségi szám definíciója szerint egyetlen független csúcshalmaz mérete sem haladhatja meg $\alpha(G)$-t, azaz minden $i = 1, \dots, k$-ra:
$$|V_i| \le \alpha(G).$$
Összeadva ezt a $k = \chi(G)$ darab színosztályra:
$$|V(G)| = \sum_{i=1}^{\chi(G)} |V_i| \le \sum_{i=1}^{\chi(G)} \alpha(G) = \chi(G) \cdot \alpha(G). \ \blacksquare$$

::: elmelet
**Elméleti háttér — színosztályok mint független halmazok.** Egy gráf jó $k$-színezése nem más, mint a csúcshalmaz particionálása $k$ darab független részhalmazra. Ebből azonnal következik a $\chi(G) \ge \left\lceil \frac{|V(G)|}{\alpha(G)} \right\rceil$ alsó korlát a kromatikus számra, amely akkor a legerősebb, amikor a gráfban kicsi a maximális független halmaz (pl. páratlan köröknél $\alpha(C_{2m+1}) = m \implies \chi \ge \lceil \frac{2m+1}{m} \rceil = 3$).
:::

---

## 131. feladat

Bizonyítsuk be, hogy ha $G$-ben nincs izolált csúcs, akkor $|V(G)| \le (\Delta(G) + 1)\tau(G)$.

**Megoldás.**

*(Az állítás egyszerű gráfokra vonatkozik, ahol egy csúcs szomszédainak száma megegyezik a fokszámával.)*

Legyen $T \subseteq V(G)$ egy minimális méretű lefogó csúcshalmaz, azaz $|T| = \tau(G)$.
Vizsgáljuk a $T$-n kívüli csúcsok halmazát, $V(G) \setminus T$-t:
- Mivel $G$-ben nincs izolált csúcs, minden $u \in V(G) \setminus T$ csúcsra illeszkedik legalább egy $uv \in E(G)$ él.
- Mivel $T$ lefogja a gráf összes élét és $u \notin T$, az $uv$ él másik végpontjának szükségképpen $T$-ben kell lennie: $v \in T$.
- Ez azt jelenti, hogy $V(G) \setminus T$ minden egyes csúcsa szomszédos **legalább egy** $T$-beli csúccsal, vagyis:
  $$V(G) \setminus T \subseteq \bigcup_{v \in T} N(v).$$

Mivel bármely $v \in T$ csúcsnak legfeljebb $d(v) \le \Delta(G)$ szomszédja van, a $T$-beli csúcsok összesen legfeljebb $|T| \cdot \Delta(G)$ szomszéddal rendelkezhetnek:
$$|V(G) \setminus T| \le \sum_{v \in T} |N(v)| \le |T| \cdot \Delta(G) = \Delta(G)\tau(G).$$
Hozzáadva a $T$-beli csúcsok $|T| = \tau(G)$ számát:
$$|V(G)| = |T| + |V(G) \setminus T| \le \tau(G) + \Delta(G)\tau(G) = (\Delta(G) + 1)\tau(G). \ \blacksquare$$

*(Másik, nagyon rövid bizonyítás az élszámon keresztül: a $T$-beli $\tau(G)$ csúcs mindegyike legfeljebb $\Delta(G)$ élt fog le, így $|E(G)| \le \Delta(G)\tau(G)$. Másrészt nincs izolált csúcs, tehát minden $u \notin T$ csúcsból indul legalább egy él, amelynek másik vége $T$-ben van, így $|V(G) \setminus T| \le |E(G)| \le \Delta(G)\tau(G)$, amiből $|V(G)| = |T| + |V(G) \setminus T| \le (\Delta(G)+1)\tau(G)$.)*

::: elmelet
**Elméleti háttér — lefogó halmazok kapacitáskorlátja.** Egyetlen csúcs legfeljebb $\Delta(G)$ élt és rajtuk keresztül önmagával együtt legfeljebb $\Delta(G) + 1$ nem-izolált csúcsot tud „elintézni”. Az egyenlőség ($\tau$ darab diszjunkt $\Delta$-ágú csillag, $G = \tau \cdot K_{1,\Delta}$) pontosan akkor áll fenn, ha a lefogó csúcsok hatáskörei nem fedik át egymást.
:::

---

## 132. feladat

A független élhalmazt *párosításnak* is nevezzük. Egy $P$ párosítás *fed* egy $X$ csúcshalmazt, ha minden $X$-beli csúcsra illeszkedik $P$-beli él. A párosítás *teljes*, ha az egész csúcshalmazt fedi. Van-e teljes párosítás az alábbi gráfokban?

a) $K_n$, \qquad b) $C_n$, \qquad c) $K_{m,n}$, \qquad d) Petersen-gráf.

Itt $K_{m,n}$ az $m$ és $n$ osztályméretű teljes páros gráfot jelöli.

**Megoldás.**

- **a) $K_n$ teljes gráf:**
  - **Ha $n$ páros:** **Van** teljes párosítás (a csúcsokat tetszőlegesen $\frac{n}{2}$ diszjunkt párba osztva mindegyik pár között van él).
  - **Ha $n$ páratlan:** **Nincs** teljes párosítás (minden párosítás páros sok, $2|P|$ csúcsot fed le, így páratlan sok csúcsú gráfban sosem létezik teljes párosítás).

- **b) $C_n$ kör ($n \ge 3$):**
  - **Ha $n$ páros:** **Van** teljes párosítás (a kör mentén felváltva minden második élt kiválasztva $\frac{n}{2}$ független élt kapunk, amelyek minden csúcsot lefednek).
  - **Ha $n$ páratlan:** **Nincs** teljes párosítás (páratlan csúcsszám miatt).

- **c) $K_{m,n}$ teljes páros gráf ($m, n \ge 1$):**
  - **Ha $m = n$:** **Van** teljes párosítás (az $A = \{a_1, \dots, a_n\}$ és $B = \{b_1, \dots, b_n\}$ osztályok között az $\{\{a_1, b_1\}, \dots, \{a_n, b_n\}\}$ élhalmaz teljes párosítás).
  - **Ha $m \neq n$:** **Nincs** teljes párosítás (minden él egy $A$-beli és egy $B$-beli csúcsot köt össze, ezért bármely $P$ párosítás ugyanannyi csúcsot fed le $A$-ban, mint $B$-ben; ha $|A| \neq |B|$, a nagyobb osztályból legalább $|m - n| > 0$ csúcs fedetlen marad).

- **d) Petersen-gráf ($10$ csúcs):**
  - **Van** teljes párosítás! A külső ötszög ($o_1, \dots, o_5$) és a belső ötágú csillag ($i_1, \dots, i_5$) megfelelő csúcsait összekötő **$5$ darab küllő** ($\{o_1, i_1\}, \{o_2, i_2\}, \{o_3, i_3\}, \{o_4, i_4\}, \{o_5, i_5\}$) páronként csúcsdiszjunkt, és mind a $10$ csúcsot lefedi.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.88,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  % a) K4
  \begin{scope}[xshift=0cm]
    \node[pt] (k1) at (-0.8, 0.8) {}; \node[pt] (k2) at (0.8, 0.8) {};
    \node[pt] (k3) at (0.8, -0.8) {}; \node[pt] (k4) at (-0.8, -0.8) {};
    \draw[black!30] (k1)--(k2)--(k3)--(k4)--(k1); \draw[black!30] (k1)--(k3); \draw[black!30] (k2)--(k4);
    \draw[very thick, red!80!black] (k1)--(k2);
    \draw[very thick, red!80!black] (k4)--(k3);
    \node at (0, -1.45) {\scriptsize \textbf{a)} $K_4$ ($n$ páros)};
  \end{scope}

  % b) C6
  \begin{scope}[xshift=3.4cm]
    \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
      \node[pt] (c\i) at (\ang:0.95) {};
    }
    \draw[black!30] (c1)--(c2)--(c3)--(c4)--(c5)--(c6)--(c1);
    \draw[very thick, red!80!black] (c1)--(c2);
    \draw[very thick, red!80!black] (c3)--(c4);
    \draw[very thick, red!80!black] (c5)--(c6);
    \node at (0, -1.45) {\scriptsize \textbf{b)} $C_6$ ($n$ páros)};
  \end{scope}

  % c) K3,3
  \begin{scope}[xshift=6.8cm]
    \foreach \i in {1,2,3} {
      \node[pt] (a\i) at (\i*0.8-1.6, 0.8) {};
      \node[pt] (b\i) at (\i*0.8-1.6, -0.8) {};
    }
    \foreach \i in {1,2,3} { \foreach \j in {1,2,3} { \draw[black!25] (a\i)--(b\j); } }
    \foreach \i in {1,2,3} { \draw[very thick, red!80!black] (a\i)--(b\i); }
    \node at (0, -1.45) {\scriptsize \textbf{c)} $K_{3,3}$ ($m=n$)};
  \end{scope}

  % d) Petersen
  \begin{scope}[xshift=10.4cm]
    \foreach \i/\ang in {1/90, 2/18, 3/-54, 4/-126, 5/162} {
      \node[pt] (po\i) at (\ang:1.0) {};
      \node[pt] (pi\i) at (\ang:0.45) {};
    }
    \draw[black!30] (po1)--(po2)--(po3)--(po4)--(po5)--(po1);
    \draw[black!30] (pi1)--(pi3)--(pi5)--(pi2)--(pi4)--(pi1);
    \foreach \i in {1,...,5} { \draw[very thick, red!80!black] (po\i)--(pi\i); }
    \node at (0, -1.45) {\scriptsize \textbf{d)} Petersen ($5$ küllő)};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — a teljes párosítás legelemibb szükséges feltételei.** Teljes párosítás csak **páros csúcsszámú** gráfban létezhet ($\nu = n/2$), páros gráfban pedig az is szükséges, hogy a két színosztály **azonos méretű** legyen ($|A| = |B|$). Érdekesség, hogy a Petersen-gráfban nincs Hamilton-kör és nem $3$-élszínezhető, mégis van benne teljes párosítás (sőt, Petersen tétele szerint minden hídmentes $3$-reguláris gráfban van teljes párosítás!).
:::

---

## 133. feladat

Egy munkahelyen 8 állásra hatan jelentkeztek. A táblázat mutatja, melyik jelentkező mely állásokra jöhet szóba. Ha minden állásra legfeljebb egy ember kell, maximum hányat tudnak hatuk közül foglalkoztatni?

| Jelentkező | A | B | C | D | E | F |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Állások sorszáma | $1, 2, 3, 4, 5, 6$ | $2, 5, 8$ | $2, 5$ | $2, 8$ | $2, 8$ | $1, 2, 3, 4, 7$ |

**Megoldás.**

Ábrázoljuk a feladatot egy $G = (\mathcal{A}, \mathcal{B}, E)$ páros gráffal, ahol $\mathcal{A} = \{A, B, C, D, E, F\}$ a $6$ jelentkező halmaza, $\mathcal{B} = \{1, 2, \dots, 8\}$ a $8$ állás halmaza, és az élek a megpályázható állásokat jelzik. A kérdés a maximális párosítás mérete: $\nu(G)$.

1. **Felső becslés ($6$ ember nem foglalkoztatható, $\nu(G) \le 5$):**
   Tekintsük a $B, C, D, E$ jelentkezőkből álló $4$ fős részhalmazt:
   $$X = \{B, C, D, E\} \subseteq \mathcal{A}, \qquad |X| = 4.$$
   Ők négyen együttesen kizárólag a $2$-es, $5$-ös és $8$-as állásokra jöhetnek szóba:
   $$N(X) = \{2, 5, 8\} \cup \{2, 5\} \cup \{2, 8\} \cup \{2, 8\} = \{2, 5, 8\}, \qquad |N(X)| = 3.$$
   Mivel $|N(X)| = 3 < 4 = |X|$, a **Hall-feltétel megsérül** (az $X$ halmaz hiánya $d(X) = |X| - |N(X)| = 4 - 3 = 1$). A $4$ embernek összesen csak $3$ állás felel meg, így közülük legfeljebb $3$-at tudnak alkalmazni. Következésképpen a $6$ jelentkezőből legfeljebb **$6 - 1 = 5$ főt** lehet foglalkoztatni.

2. **Konstrukció ($5$ fő foglalkoztatható, $\nu(G) = 5$):**
   Megadunk egy $5$ élű párosítást (pl. $E$-t szabadon hagyva):
   $$A \to 1, \qquad B \to 5, \qquad C \to 2, \qquad D \to 8, \qquad F \to 7.$$
   Mind az $5$ kijelölt állás különböző és szerepel az adott jelentkező listáján.

**Válasz:** Maximum **$5$ jelentkezőt** tudnak foglalkoztatni.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.92,
  app/.style={circle, draw=black, fill=white, inner sep=1.8pt, font=\scriptsize\bfseries},
  appX/.style={circle, draw=red!80!black, fill=red!15, inner sep=1.8pt, font=\scriptsize\bfseries},
  job/.style={circle, draw=black, fill=white, inner sep=1.8pt, font=\scriptsize},
  jobN/.style={circle, draw=blue!80!black, fill=blue!15, inner sep=1.8pt, font=\scriptsize\bfseries}
]
  \node[app] (A) at (0, 1.8) {A};
  \node[appX] (B) at (1.4, 1.8) {B};
  \node[appX] (C) at (2.8, 1.8) {C};
  \node[appX] (D) at (4.2, 1.8) {D};
  \node[appX] (E) at (5.6, 1.8) {E};
  \node[app] (F) at (7.0, 1.8) {F};

  \node[job] (j1) at (0, 0) {1};
  \node[jobN] (j2) at (1, 0) {2};
  \node[job] (j3) at (2, 0) {3};
  \node[job] (j4) at (3, 0) {4};
  \node[jobN] (j5) at (4, 0) {5};
  \node[job] (j6) at (5, 0) {6};
  \node[job] (j7) at (6, 0) {7};
  \node[jobN] (j8) at (7, 0) {8};

  \foreach \j in {2,3,4,5,6} { \draw[black!22] (A)--(j\j); }
  \draw[black!22] (B)--(j2); \draw[black!22] (B)--(j8);
  \draw[black!22] (C)--(j5);
  \draw[black!22] (D)--(j2);
  \draw[black!22] (E)--(j2); \draw[black!22] (E)--(j8);
  \foreach \j in {1,2,3,4} { \draw[black!22] (F)--(j\j); }

  % 5 elu parositas
  \draw[very thick, green!55!black] (A)--(j1);
  \draw[very thick, green!55!black] (B)--(j5);
  \draw[very thick, green!55!black] (C)--(j2);
  \draw[very thick, green!55!black] (D)--(j8);
  \draw[very thick, green!55!black] (F)--(j7);

  \draw[rounded corners=5pt, dashed, red!75!black] (1.0, 1.42) rectangle (6.0, 2.22);
  \node[red!75!black, font=\scriptsize] at (3.5, 2.48) {$X = \{B, C, D, E\}$ ($|X|=4$, de $|N(X)| = |\{2,5,8\}| = 3$)};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — deficites Hall-tétel munkahelyi hozzárendelésre.** A deficites Hall-tétel szerint $\nu(G) = |\mathcal{A}| - \max_{X \subseteq \mathcal{A}}(|X| - |N(X)|)$. Ezért annak igazolására, hogy legfeljebb $|\mathcal{A}| - d$ jelentkező vehető fel, nem kell az összes lehetséges esetet végigpróbálni: elég **egyetlen** olyan $X$ szűk keresztmetszetet (tanúsítványt) felmutatni, amelyre $|X| - |N(X)| = d$, majd megadni egy $|\mathcal{A}| - d$ méretű konkrét beosztást!
:::

---

## 134. feladat

Mutasd meg, hogy egy izolált csúcsot nem tartalmazó, $\mathcal{A}, \mathcal{B}$ osztályú páros gráfban van $\mathcal{A}$-t fedő párosítás, ha az alábbi feltételek egyike teljesül.

a) $G$ egyszerű, és az $\mathcal{A}$-beli csúcsok fokai mind különbözők.

b) $d(a) = r$ minden $a \in \mathcal{A}$ és $d(b) = s$ minden $b \in \mathcal{B}$ esetén, továbbá $r \ge s$.

c) $d(a) \ge d(b)$ minden $a \in \mathcal{A}$ és $b \in \mathcal{B}$ esetén.

Milyen tulajdonság adódik a fentiekből egy reguláris páros gráfra?

**Megoldás.**

Mindhárom részben azt igazoljuk, hogy tetszőleges nemüres $X \subseteq \mathcal{A}$ részhalmazra teljesül a **Hall-feltétel**: $|N(X)| \ge |X|$ (az $X = \emptyset$ esetre $0 \ge 0$ triviális). Mivel nincs izolált csúcs, minden csúcs foka legalább $1$.

**a)** Legyen $X \subseteq \mathcal{A}$ egy tetszőleges $k = |X| \ge 1$ elemű részhalmaz.
- Mivel $X$ mind a $k$ csúcsának foka pozitív egész szám ($\ge 1$), és a feltétel szerint az $\mathcal{A}$-beli csúcsok fokszámai **páronként különbözők**, az $X$-beli $k$ darab különböző pozitív egész fokszám közül a legnagyobb értékűnek legalább $k$-nak kell lennie! (Hiszen $k$ különböző pozitív egész szám közül a legnagyobb legalább $1, 2, \dots, k$ maximuma, ami $k$.)
- Legyen $a^* \in X$ az a csúcs, amelyre $d(a^*) = \max_{a \in X} d(a) \ge k$.
- Mivel $G$ **egyszerű** gráf, az $a^*$ csúcsnak pontosan $d(a^*)$ darab különböző szomszédja van $\mathcal{B}$-ben, és ezek mindegyike benne van $N(X)$-ben:
  $$|N(X)| \ge |N(a^*)| = d(a^*) \ge k = |X|.$$
Tehát a Hall-feltétel teljesül, így a Hall-tétel szerint van $\mathcal{A}$-t fedő párosítás. $\blacksquare$

**b)** *(Ez a **c)** rész speciális esete is, de közvetlenül egyetlen fokszámlálással adódik.)*
Legyen $X \subseteq \mathcal{A}$, és számoljuk össze az $X$ és $N(X)$ között futó élek $e(X, N(X))$ számát:
- $X$ minden csúcsából pontosan $r$ él indul, és ezek mind $N(X)$-be érkeznek, így $e(X, N(X)) = r|X|$.
- Másrészt ez az $e(X, N(X))$ él mind $N(X)$ valamely csúcsára illeszkedik, és $N(X)$ minden csúcsára összesen $s$ él illeszkedik az egész gráfban (amelyek egy része esetleg $\mathcal{A} \setminus X$-ből érkezik), így $e(X, N(X)) \le s|N(X)|$.
A kettőt összevetve ($r \ge s \ge 1$ miatt):
$$r|X| = e(X, N(X)) \le s|N(X)| \implies |N(X)| \ge \frac{r}{s}|X| \ge |X|.$$
A Hall-tétel szerint tehát van $\mathcal{A}$-t fedő párosítás. $\blacksquare$

**c)** Legyen $X \subseteq \mathcal{A}$ nemüres. Jelölje $r_0 = \min_{a \in X} d(a)$ az $X$-beli csúcsok legkisebb fokszámát, $s_0 = \max_{b \in N(X)} d(b)$ pedig az $N(X)$-beli csúcsok legnagyobb fokszámát.
A feladat feltétele szerint minden $a \in \mathcal{A}$ és $b \in \mathcal{B}$ párra $d(a) \ge d(b)$, így speciálisan a szélsőértékekre is fennáll:
$$r_0 \ge s_0 \ge 1.$$
Becsüljük meg alulról és felülről az $X$ és $N(X)$ között futó élek $e(X, N(X))$ számát:
$$r_0 |X| \le \sum_{a \in X} d(a) = e(X, N(X)) \le \sum_{b \in N(X)} d(b) \le s_0 |N(X)| \le r_0 |N(X)|.$$
Mivel $r_0 \ge 1$, átosztva $r_0$-lal kapjuk, hogy $|N(X)| \ge |X|$. A Hall-tétel szerint tehát van $\mathcal{A}$-t fedő párosítás. $\blacksquare$

**Következmény reguláris páros gráfra:**
Ha $G$ egy $r$-reguláris ($r \ge 1$) páros gráf, akkor minden csúcs foka $r$, így a **b)** (és a **c)**) feltétel $r = s$ választással teljesül, továbbá $r|\mathcal{A}| = |E| = r|\mathcal{B}| \implies |\mathcal{A}| = |\mathcal{B}|$. Egy $|\mathcal{A}| = |\mathcal{B}|$ osztályméretű páros gráfban minden $\mathcal{A}$-t fedő párosítás $\mathcal{B}$-t is fedi, tehát **minden $r$-reguláris ($r \ge 1$) páros gráfban van teljes párosítás**!

::: elmelet
**Elméleti háttér — a Hall-feltétel igazolása kettős élszámlálással.** Amikor egy páros gráfban a fokszámokra van feltételünk, a Hall-feltételt ($|N(X)| \ge |X|$) szinte mindig az $X$ és $N(X)$ közötti $e(X, N(X))$ élek kétoldali becslésével igazoljuk: $\min_{X} d(a) \cdot |X| \le e(X, N(X)) \le \max_{N(X)} d(b) \cdot |N(X)|$. Figyeljük meg, hogy a **b)** és **c)** bizonyítás többszörös élek esetén is változtatás nélkül érvényes, míg az **a)** részben lényeges volt az egyszerűség ($|N(a^*)| = d(a^*)$).
:::

---

## 135. feladat

a) Legyen $G$ tetszőleges páros gráf. Mutasd meg, hogy $G$-hez hozzáadhatunk csúcsokat és éleket úgy, hogy a kapott gráf páros maradjon, és minden csúcs foka $\Delta(G)$ legyen!

b) Egy páros gráfban minden csúcs foka legfeljebb $\Delta$. Bizonyítsd be, hogy az élek $\Delta$ színnel színezhetők. (Többszörös élek is lehetnek.)

**Megoldás.**

**a)** Legyen $G = (A, B, E)$ páros gráf, és jelölje $\Delta = \Delta(G)$ a maximális fokszámát.

- **1. konstrukció (ha többszörös élek megengedettek — ez a b) részhez már elegendő):**
  1. Ha $|A| \neq |B|$, egészítsük ki a kisebb elemszámú osztályt $\big||A| - |B|\big|$ darab új, izolált csúccsal, hogy a két osztály mérete megegyezzen: $|A'| = |B'| = m$.
  2. Minden $v \in A' \cup B'$ csúcshoz tekintsük a $\Delta - d(v) \ge 0$ „hiányzó fokszámot”. Mivel a két osztályban a jelenlegi fokszámok összege egyaránt $|E|$, a hiányzó fokszámok összege is megegyezik a két oldalon:
     $$\sum_{a \in A'} (\Delta - d(a)) = m\Delta - |E| = \sum_{b \in B'} (\Delta - d(b)).$$
  3. Amíg ez a közös hiányösszeg pozitív, biztosan van egy $a \in A'$ és egy $b \in B'$ csúcs, amelyek foka $< \Delta$. Húzzunk be egy új $ab$ élet közéjük! Ezzel a gráf páros marad, mindkét oldalon $1$-gyel csökken a hiányösszeg, és egyetlen fokszám sem lépi túl $\Delta$-t. Véges sok ($m\Delta - |E|$) él behúzása után minden csúcs foka pontosan $\Delta$ lesz!

- **2. konstrukció (ha $G$ egyszerű, és a bővített gráfnak is egyszerűnek kell maradnia):**
  Ha $G$ még nem $\Delta$-reguláris, készítsünk $G$-ből egy vele izomorf, diszjunkt $G' = (A', B', E')$ másolatot, és helyezzük el fordított állásban $G$ mellé úgy, hogy az új páros gráf két osztálya $\mathcal{A} = A \cup B'$ és $\mathcal{B} = B \cup A'$ legyen.
  Minden olyan $v \in V(G)$ csúcsra, amelynek foka $d_G(v) < \Delta$, kössük össze egyetlen új éllel a $v$ csúcsot a saját $v'$ másolatával! (Mivel $v \in A \implies v' \in A' \subseteq \mathcal{B}$, illetve $v \in B \implies v' \in B' \subseteq \mathcal{A}$, minden új él $\mathcal{A}$ és $\mathcal{B}$ között fut, és korábban nem volt él $G$ és $G'$ között, így a gráf **egyszerű és páros** marad!)
  Ebben az új gráfban a maximális fokszám változatlanul $\Delta$, de a minimális fokszám $1$-gyel nőtt! Az eljárást $\Delta - \delta(G)$ alkalommal megismételve egyszerű, $\Delta$-reguláris páros gráfot kapunk. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.9,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick}
]
  \draw[rounded corners=6pt, draw=black!50, fill=blue!5] (-0.5, 1.3) rectangle (1.7, 2.1);
  \draw[rounded corners=6pt, draw=black!50, fill=red!5] (-0.5, -0.3) rectangle (1.7, 0.5);
  \node[font=\scriptsize\bfseries] at (-0.9, 1.7) {$A$};
  \node[font=\scriptsize\bfseries] at (-0.9, 0.1) {$B$};
  \node[pt] (a1) at (0.1, 1.7) {}; \node[pt] (a2) at (1.1, 1.7) {};
  \node[pt] (b1) at (0.1, 0.1) {}; \node[pt] (b2) at (1.1, 0.1) {};
  \draw[thick] (a1)--(b1); \draw[thick] (a1)--(b2);

  \draw[rounded corners=6pt, draw=black!50, fill=red!5] (3.3, 1.3) rectangle (5.5, 2.1);
  \draw[rounded corners=6pt, draw=black!50, fill=blue!5] (3.3, -0.3) rectangle (5.5, 0.5);
  \node[font=\scriptsize\bfseries] at (5.9, 1.7) {$B'$};
  \node[font=\scriptsize\bfseries] at (5.9, 0.1) {$A'$};
  \node[pt] (bp1) at (3.9, 1.7) {}; \node[pt] (bp2) at (4.9, 1.7) {};
  \node[pt] (ap1) at (3.9, 0.1) {}; \node[pt] (ap2) at (4.9, 0.1) {};
  \draw[thick] (ap1)--(bp1); \draw[thick] (ap1)--(bp2);

  % Hianyzo fokszamu csucsok osszekotese a masolatukkal
  \draw[very thick, blue!80!black, dashed] (a2) -- (ap2);
  \draw[very thick, red!80!black, dashed] (b1) -- (bp1);
  \draw[very thick, red!80!black, dashed] (b2) -- (bp2);
  \node at (2.5, -0.8) {\scriptsize Tükrözött duplázás: a $<\Delta$ fokú csúcsokat összekötjük a másolatukkal ($\delta$ nő $1$-gyel)};
\end{tikzpicture}
\end{adjustbox}
\end{center}

**b)** *(Kőnig élszínezési tétele: $\chi'(G) \le \Delta$ páros gráfokra.)*
1. Az **a)** rész (1. konstrukciója) szerint a $G$ páros (multi)gráfhoz hozzávehetünk új csúcsokat és éleket úgy, hogy egy $\Delta$-reguláris $H$ páros (multi)gráfot kapjunk, amelynek $G$ részgráfja ($E(G) \subseteq E(H)$).
2. Teljes indukcióval $\Delta$ szerint belátjuk, hogy a $\Delta$-reguláris $H$ páros multigráf élei kiszínezhetők $\Delta$ színnel ($\Delta = 0$-ra nincs él, igaz):
   - Ha $\Delta \ge 1$, akkor a **134. b)** feladat szerint (amely többszörös élekre is érvényes!) a $\Delta$-reguláris $H$ páros gráfban létezik egy $M_1$ **teljes párosítás**.
   - Színezzük $M_1$ összes élét az $1$-es színnel, majd hagyjuk el $M_1$ éleit $H$-ból!
   - Mivel $M_1$ minden csúcsra pontosan egy élt illeszt, a visszamaradó $H - M_1$ gráf egy $(\Delta - 1)$-reguláris páros multigráf, amelynek élei az indukciós feltevés szerint kiszínezhetők a maradék $\Delta - 1$ színnel ($2, 3, \dots, \Delta$).
3. A $H$ gráf így kapott jó $\Delta$-élszínezését az $E(G) \subseteq E(H)$ élhalmazra megszorítva a $G$ gráf egy szabályos $\Delta$-élszínezését kapjuk! $\blacksquare$

::: elmelet
**Elméleti háttér — regularizálás és Kőnig élszínezési tétele.** Egy páros gráfban azért nem tudunk közvetlenül teljes párosításokat leválasztani az élszínezéshez, mert a kisebb fokú csúcsok miatt nem feltétlenül van teljes párosítás. A **regularizálási trükk** (a gráf kiegészítése $\Delta$-reguláris páros gráffá) azonban egy csapásra alkalmazhatóvá teszi a Frobenius-tételt: a bővített gráf élhalmaza $\Delta$ darab diszjunkt teljes párosításra bomlik, és a felesleges segédéleket a színezés végén egyszerűen elhagyjuk.
:::

---

## 136. feladat

Egy $G = (S, T, E)$ páros gráfban az $X \subseteq S$ és az $Y \subseteq T$ halmaz külön-külön fedhető egy párosítással. Bizonyítsuk be, hogy ekkor $X \cup Y$ is fedhető egy párosítással. (A párosítás tetszőleges méretű lehet.)

**Megoldás.**

*(Mendelsohn–Dulmage-tétel.)* Legyen $M_1$ egy olyan párosítás $G$-ben, amely lefedi $X$-et, és $M_2$ egy olyan párosítás $G$-ben, amely lefedi $Y$-t.
Tekintsük a két párosítás uniója által alkotott $H = (S \cup T, M_1 \cup M_2)$ részgráfot (ahol a közös $M_1 \cap M_2$-beli éleket egyszeresen, vagy akár kétszeres élként tekintjük).
Mivel minden csúcsra legfeljebb egy $M_1$-beli és legfeljebb egy $M_2$-beli él illeszkedik, $H$-ban minden csúcs foka legfeljebb $2$:
$$d_H(v) \le 2 \qquad (\forall v \in S \cup T).$$
Ezért $H$ összefüggő komponensei kizárólag az alábbi típusúak lehetnek; megmutatjuk, hogy **minden egyes $K$ komponensben** választható olyan $M_K \subseteq E(K)$ párosítás (vagy $M_1 \cap E(K)$, vagy $M_2 \cap E(K)$), amely a komponensbe eső összes $(X \cup Y) \cap V(K)$ csúcsot lefedi:

1. **Izolált csúcs ($d_H(v) = 0$):** Sem $M_1$, sem $M_2$ nem fedi, így $v \notin X \cup Y$.
2. **Közös él ($e \in M_1 \cap M_2$):** Mindkét végpontját lefedi; válasszuk $e$-t!
3. **Alternáló kör (felváltva $M_1$- és $M_2$-beli élekből álló páros hosszú kör):** A kör minden csúcsát mind $M_1$, mind $M_2$ lefedi; válasszuk például a kör $M_1$-beli éleit!
4. **Alternáló út ($P$, amelynek élei felváltva $M_1 \setminus M_2$- és $M_2 \setminus M_1$-beliek):**
   - **a) Ha $P$ páratlan hosszúságú (páros sok csúcsú):** Ekkor $P$ első és utolsó éle ugyanabból a párosításból (mondjuk $M_i$-ből, $i \in \{1, 2\}$) származik, és $M_i \cap E(P)$ az út **összes** csúcsát (a két végpontot és az összes belső csúcsot is!) lefedi. Válasszuk $M_i \cap E(P)$-t!
   - **b) Ha $P$ páros hosszúságú (páratlan sok csúcsú):** Mivel $G$ **páros gráf**, egy páros lépésszámú út kezdő- és végpontja **ugyanabban a színosztályban** van (vagy mindkettő $S$-ben, vagy mindkettő $T$-ben)!
     - *Ha $P$ mindkét végpontja $S$-ben van:* Ekkor $P$ minden $T$-beli csúcsa **belső csúcsa** az útnak, így őket $M_1 \cap E(P)$ és $M_2 \cap E(P)$ is lefedi! Speciálisan $M_1 \cap E(P)$ lefedi $P \cap T$ minden csúcsát (köztük $Y \cap V(P)$-t), és mivel $M_1$ eredetileg lefedte $X$-et, $M_1 \cap E(P)$ lefedi $X \cap V(P)$-t is! Válasszuk tehát **$M_1 \cap E(P)$**-t!
     - *Ha $P$ mindkét végpontja $T$-ben van:* Szimmetrikusan, ekkor $P$ minden $S$-beli csúcsa belső csúcs, így **$M_2 \cap E(P)$** lefedi $P \cap S$ összes csúcsát (köztük $X \cap V(P)$-t), és $M_2$ miatt lefedi $Y \cap V(P)$-t is! Válasszuk tehát **$M_2 \cap E(P)$**-t!

A komponensenként kiválasztott párosítások uniója, $M = \bigcup_K M_K$, párosítás $G$-ben, és lefedi $X \cup Y$-t. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  snode/.style={circle, draw=blue!80!black, fill=blue!15, inner sep=1.8pt, font=\scriptsize\bfseries},
  tnode/.style={circle, draw=red!80!black, fill=red!15, inner sep=1.8pt, font=\scriptsize\bfseries}
]
  % Paros hosszusagu alternalo ut: mindket vegpont S-ben
  \begin{scope}[xshift=0cm]
    \node[snode, label=above:{\scriptsize $s_1 \in X$}] (s1) at (0, 1.4) {};
    \node[tnode, label=below:{\scriptsize $t_1$}] (t1) at (1.0, 0) {};
    \node[snode, label=above:{\scriptsize $s_2$}] (s2) at (2.0, 1.4) {};
    \node[tnode, label=below:{\scriptsize $t_2$}] (t2) at (3.0, 0) {};
    \node[snode, label=above:{\scriptsize $s_3 \notin X$}] (s3) at (4.0, 1.4) {};
    \draw[very thick, blue!80!black] (s1)-- node[left, font=\tiny] {$M_1$} (t1);
    \draw[thick, red!80!black, dashed] (t1)-- node[right, font=\tiny] {$M_2$} (s2);
    \draw[very thick, blue!80!black] (s2)-- node[left, font=\tiny] {$M_1$} (t2);
    \draw[thick, red!80!black, dashed] (t2)-- node[right, font=\tiny] {$M_2$} (s3);
    \node at (2.0, -0.75) {\scriptsize Mindkét végpont $S$-ben: $M_1$ (folytonos) minden $T$-beli csúcsot és $X$-et is fedi};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — két párosítás uniójának komponensbontása.** Két párosítás ($M_1$ és $M_2$) együttes vizsgálatánál mindig az $M_1 \cup M_2$ (vagy $M_1 \triangle M_2$) gráfot tekintjük: mivel $\Delta \le 2$, ez diszjunkt alternáló utakra és páros körökre esik szét. A tétel kulcsa, hogy páros gráfban egy páros hosszú út két végpontja azonos osztályba esik, így az egyik végpont biztosan nem tartozik a másik osztály fedendő halmazába!
:::

---

## 137. feladat

Lehet-e teljes párosítás a $G$ gráfban, ha van benne

a) olyan csúcs, amelyet törölve három, egyenként háromcsúcsú komponenst kapunk?

b) olyan csúcs, amelyet törölve három, egyenként 42 csúcsú komponenst kapunk?

c) olyan csúcs, amelyet törölve egy két-, egy három- és egy négycsúcsú komponens keletkezik?

d) két csúcs, amelyek törlése után a komponensek mérete 3, 5, 8 és 11?

Milyen általános megfigyelést tudsz ezek alapján tenni?

**Megoldás.**

Jelölje $X$ a törölt csúcsok halmazát, és alkalmazzuk a teljes párosítás létezésének szükséges feltételeit (a csúcsszám párosságát és a Tutte-feltételt: $c_{\mathrm{ptl}}(X) \le |X|$):

- **a) Nem lehet!**
  Itt $|X| = 1$, és a törlés után $3$ darab páratlan ($3$ csúcsú) komponens keletkezik:
  $$c_{\mathrm{ptl}}(X) = 3 > 1 = |X|.$$
  (Szemléletesen: mindhárom $3$ csúcsú komponensből legalább $1$-$1$ csúcsot kívülre, azaz $X$-be kellene párosítani, de $X$-ben csak $1$ csúcs van.)

- **b) Nem lehet!**
  A gráf összes csúcsainak száma:
  $$|V(G)| = 1 + 3 \cdot 42 = 127,$$
  ami **páratlan** szám! Páratlan csúcsszámú gráfban nem létezhet teljes párosítás. (A Tutte-tételben ez az $X = \emptyset$ esetnek felel meg: $c_{\mathrm{ptl}}(\emptyset) \ge 1 > 0 = |\emptyset|$.)

- **c) Igen, lehet!**
  Itt $|X| = 1$, az összes csúcsszám $|V(G)| = 1 + 2 + 3 + 4 = 10$ (páros), és a komponensek ($2, 3, 4$) közül csak egyetlenegy páratlan ($3$ csúcsú), így $c_{\mathrm{ptl}}(X) = 1 \le 1 = |X|$.
  *Konkrét példa:* Legyen a $2$ csúcsú komponens egy $\{a_1, a_2\}$ él, a $4$ csúcsú komponens két élből álló $b_1 - b_2 - b_3 - b_4$ út, a $3$ csúcsú komponens egy $c_1 - c_2 - c_3$ út, és a törölt $x$ csúcs legyen összekötve $a_1$-gyel, $b_1$-gyel és $c_1$-gyel. Ekkor $x$ törlése után valóban $2, 3, 4$ méretű komponensek maradnak, és az $\{\{a_1, a_2\}, \{b_1, b_2\}, \{b_3, b_4\}, \{c_2, c_3\}, \{c_1, x\}\}$ élhalmaz teljes párosítás!

- **d) Nem lehet!**
  Itt $|X| = 2$, és a keletkező komponensek ($3, 5, 8, 11$) közül háromnak ($3, 5, 11$) is páratlan a mérete, így:
  $$c_{\mathrm{ptl}}(X) = 3 > 2 = |X|$$
  (ráadásul az összes csúcsszám $2 + 3 + 5 + 8 + 11 = 29$ is páratlan!).

**Általános megfigyelés:**
Ahhoz, hogy egy $X$ csúcshalmaz törlése után kapott $m_1, m_2, \dots, m_k$ komponensméretek mellett létezhessen teljes párosítás $G$-ben, szükséges (és megfelelő komponens- és összekötő élek választásával elégséges is), hogy egyszerre teljesüljön:
1. **A páratlan komponensek száma legfeljebb $|X|$ legyen** ($c_{\mathrm{ptl}}(X) \le |X|$, Tutte-feltétel);
2. **A gráf teljes csúcsszáma, $|X| + \sum_{i=1}^k m_i$ páros legyen** (azaz a páratlan komponensek száma ugyanolyan paritású legyen, mint $|X|$: $c_{\mathrm{ptl}}(X) \equiv |X| \pmod 2$).

::: elmelet
**Elméleti háttér — a Tutte-feltétel és a paritási kongruencia.** Mivel $|V(G)| = |X| + \sum |C_i| \equiv |X| + c_{\mathrm{ptl}}(X) \pmod 2$, egy páros csúcsszámú gráfban bármely $X$ halmazra $|X|$ és $c_{\mathrm{ptl}}(X)$ **azonos paritású**. Ezért a b) részben az $|X| = 1$ (páratlan) és $c_{\mathrm{ptl}}(X) = 0$ (páros) ellentmondása azonnal jelzi, hogy az egész gráf csúcsszáma páratlan!
:::

---

## 138. feladat

Mutasd meg, hogy egy 3-reguláris, Hamilton-kört tartalmazó egyszerű gráf élhalmaza előáll három diszjunkt teljes párosítás uniójaként!

**Megoldás.**

Legyen $G = (V, E)$ egy $n$ csúcsú, $3$-reguláris egyszerű gráf, és legyen $C$ egy Hamilton-kör $G$-ben.
1. **A csúcsszám ($n$) páros:**
   A kézfogási lemma szerint $3n = \sum_{v \in V} d(v) = 2|E|$, ami csak úgy lehetséges, ha $n$ páros szám ($n = 2k$).
2. **A Hamilton-kör felbontása két teljes párosításra:**
   Mivel a $C = (v_1, e_1, v_2, e_2, \dots, v_{2k}, e_{2k}, v_1)$ Hamilton-kör páros hosszúságú ($2k$ élből áll), az élei felváltva két diszjunkt teljes párosításra bomlanak:
   $$M_1 = \{e_1, e_3, \dots, e_{2k-1}\}, \qquad M_2 = \{e_2, e_4, \dots, e_{2k}\}.$$
   Mind $M_1$, mind $M_2$ pontosan $k = n/2$ darab páronként diszjunkt élből áll, tehát mindkettő teljes párosítás.
3. **A maradék élek ($M_3$) vizsgálata:**
   Hagyjuk el $G$-ből a $C$ Hamilton-kör éleit: legyen $M_3 = E(G) \setminus E(C)$.
   Mivel $G$-ben minden csúcs foka $3$, a $C$ körben pedig minden csúcs foka $2$, a visszamaradó $(V, M_3)$ feszítő részgráfban **minden csúcs foka pontosan $3 - 2 = 1$**!
   Egy olyan feszítő részgráf, amelyben minden csúcs foka $1$, pontosan $n/2$ darab páronként csúcsdiszjunkt élből áll, vagyis **$M_3$ is teljes párosítás**.

Tehát $E(G) = M_1 \sqcup M_2 \sqcup M_3$ három diszjunkt teljes párosítás uniója. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick}
]
  \foreach \i/\ang in {1/90, 2/30, 3/-30, 4/-90, 5/-150, 6/150} {
    \node[pt] (v\i) at (\ang:1.15) {};
  }
  \draw[very thick, red!80!black] (v1)--(v2);
  \draw[very thick, red!80!black] (v3)--(v4);
  \draw[very thick, red!80!black] (v5)--(v6);
  \draw[very thick, blue!80!black] (v2)--(v3);
  \draw[very thick, blue!80!black] (v4)--(v5);
  \draw[very thick, blue!80!black] (v6)--(v1);
  \draw[very thick, green!55!black, dashed] (v1)--(v4);
  \draw[very thick, green!55!black, dashed] (v2)--(v6);
  \draw[very thick, green!55!black, dashed] (v3)--(v5);
  \node at (0, -1.65) {\scriptsize A Hamilton-kör két teljes párosításra (piros $M_1$, kék $M_2$), a húrok a harmadikra (zöld $M_3$) bomlanak};
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — $1$-faktorizáció és $\chi'(G) = 3$ Hamilton-gráfokban.** Egy $3$-reguláris gráf élhalmazának felbontása $3$ diszjunkt teljes párosításra ($1$-faktorra) pontosan azt jelenti, hogy $\chi'(G) = 3$ (minden színosztály egy teljes párosítás). A tétel megfordítása miatt ha egy $3$-reguláris gráfnak $\chi'(G) = 4$ (mint a Petersen-gráfnak), akkor biztosan **nincs benne Hamilton-kör**!
:::

---

## 139. feladat

Legyen $G = (V, E)$ tetszőleges gráf, $P$ pedig egy párosítás $G$-ben. Mutasd meg, hogy ha van $P$-nél nagyobb párosítás, akkor van javító út $P$-re nézve.

**Megoldás.**

*(Berge-tétel.)* Legyen $Q$ egy olyan párosítás $G$-ben, amelyre $|Q| > |P|$.
Tekintsük a két párosítás szimmetrikus differenciájából álló $H = (V, P \triangle Q)$ részgráfot, ahol
$$P \triangle Q = (P \setminus Q) \cup (Q \setminus P).$$
Mivel minden csúcsra legfeljebb egy $P$-beli és legfeljebb egy $Q$-beli él illeszkedik, $H$-ban minden csúcs foka legfeljebb $2$ ($d_H(v) \le 2$). Ezért $H$ összefüggő komponensei csak az alábbiak lehetnek:
1. **Izolált csúcsok** ($0$ él);
2. **Alternáló körök:** olyan páros hosszúságú körök, amelyekben a $P \setminus Q$-beli és a $Q \setminus P$-beli élek váltakoznak — minden ilyen körben **ugyanannyi** $Q \setminus P$-beli él van, mint $P \setminus Q$-beli;
3. **Alternáló utak:** olyan egyszerű utak, amelyekben a $P \setminus Q$-beli és a $Q \setminus P$-beli élek váltakoznak.

Mivel $|Q| > |P|$, a közös $|P \cap Q|$ éleket mindkettőből elhagyva $|Q \setminus P| > |P \setminus Q|$ adódik, vagyis $H$-ban szigorúan több a $Q \setminus P$-beli él, mint a $P \setminus Q$-beli.
Mivel a körkomponensekben a kétféle él száma egyenlő, szükségképpen létezik $H$-nak **legalább egy olyan $W$ útkomponense**, amelyben több a $Q \setminus P$-beli él, mint a $P \setminus Q$-beli!

Egy alternáló úton a kétféle él váltakozik, így $Q \setminus P$-beli élből pontosan akkor van több, ha az út **mindkét szélső éle $Q \setminus P$-beli**.
Vizsgáljuk meg ennek a $W$ útnak a két végpontját ($u$-t és $v$-t):
- Mivel $W$ egy teljes összefüggő komponense $H$-nak, és a végpontjaiba $Q \setminus P$-beli él fut be, $u$-ra és $v$-re nem illeszkedhet $P \setminus Q$-beli él (különben az út tovább folytatódna $H$-ban).
- $u$-ra és $v$-re $P \cap Q$-beli él sem illeszkedhet (mert már illeszkedik rájuk egy $Q \setminus P$-beli él, és $Q$ párosítás lévén egy csúcsra csak egy $Q$-beli él illeszkedhet).
- Tehát **$u$ és $v$ egyaránt fedetlenek a $P$ párosításban**, a köztük vezető $W$ egyszerű út élei pedig felváltva $P$-n kívüliek és $P$-beliek.

Ez a $W$ út tehát definíció szerint egy **javító út $P$-re nézve**. $\blacksquare$

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.95,
  pt/.style={circle, draw=black, fill=white, inner sep=1.8pt, thick},
  endpt/.style={circle, draw=red!80!black, fill=red!20, inner sep=2.2pt, thick}
]
  \node[endpt, label=below:{\scriptsize $u$ ($P$-fedetlen)}] (v0) at (0, 0) {};
  \node[pt] (v1) at (1.5, 0) {};
  \node[pt] (v2) at (3.0, 0) {};
  \node[pt] (v3) at (4.5, 0) {};
  \node[pt] (v4) at (6.0, 0) {};
  \node[endpt, label=below:{\scriptsize $v$ ($P$-fedetlen)}] (v5) at (7.5, 0) {};
  \draw[very thick, blue!80!black] (v0) -- node[above, font=\scriptsize] {$Q \setminus P$} (v1);
  \draw[very thick, red!80!black, dashed] (v1) -- node[above, font=\scriptsize] {$P \setminus Q$} (v2);
  \draw[very thick, blue!80!black] (v2) -- node[above, font=\scriptsize] {$Q \setminus P$} (v3);
  \draw[very thick, red!80!black, dashed] (v3) -- node[above, font=\scriptsize] {$P \setminus Q$} (v4);
  \draw[very thick, blue!80!black] (v4) -- node[above, font=\scriptsize] {$Q \setminus P$} (v5);
\end{tikzpicture}
\end{adjustbox}
\end{center}

::: elmelet
**Elméleti háttér — Berge tétele és a szimmetrikus differencia.** Berge tétele kimondja, hogy egy $P$ párosítás tetszőleges (nem feltétlenül páros!) gráfban pontosan akkor maximális ($|P| = \nu(G)$), ha nincs hozzá javító út. A bizonyítás a $P \triangle Q$ szimmetrikus differencia komponensbontására épül: mivel $|Q| - |P|$ a komponensenkénti különbségek összege, és egy komponensben a különbség legfeljebb $+1$ lehet (éppen a javító utakon), $|Q| > |P|$ esetén legalább $|Q| - |P|$ darab csúcsdiszjunkt javító út található $P$-hez!
:::

---

## 140. feladat

Vegyük $K_3$-at. Bármely csúcsát elhagyva két szomszédos csúcs marad, így nem keletkezik páratlan komponens. Bármely két csúcsát elhagyva csak egy csúcs marad. Így Tutte tétele szerint van $K_3$-ban teljes párosítás. Hol a hiba ebben az okoskodásban?

**Megoldás.**

A hiba az, hogy a Tutte-tétel feltételét ($c_{\mathrm{ptl}}(X) \le |X|$) **minden** $X \subseteq V(G)$ részhalmazra ellenőrizni kell — **beleértve az $X = \emptyset$ üres halmazt is**!

Az okoskodás csak az $|X| = 1$ és $|X| = 2$ eseteket vizsgálta (és $|X| = 3$-ra is $0 \le 3$ teljesül), de kifelejtette az **$X = \emptyset$** ($|X| = 0$) esetet:
Ha egyetlen csúcsot sem hagyunk el a $K_3$-ból, akkor a megmaradó $K_3 - \emptyset = K_3$ gráf egyetlen, $3$ csúcsú (tehát **páratlan** csúcsszámú!) összefüggő komponensből áll, így:
$$c_{\mathrm{ptl}}(\emptyset) = 1 > 0 = |\emptyset|.$$
A Tutte-feltétel tehát $X = \emptyset$-ra megsérül, összhangban azzal, hogy a $3$ csúcsú $K_3$-ban nincs teljes párosítás.

::: elmelet
**Elméleti háttér — az $X = \emptyset$ eset szerepe a Tutte-tételben.** A Tutte-tétel szövegében azért nem kell külön kikötni, hogy a gráf csúcsszáma (és minden komponensének csúcsszáma) páros legyen, mert ezt az **$X = \emptyset$** választás automatikusan tartalmazza: $c_{\mathrm{ptl}}(\emptyset) \le |\emptyset| = 0$ pontosan azt jelenti, hogy magának a $G$ gráfnak egyetlen páratlan csúcsszámú komponense sincs!
:::

---

## 141. feladat

*(Deficites Tutte-tétel.)* Tegyük föl, hogy a $G = (V, E)$ gráfból tetszőleges $X$ csúcshalmazt törölve legfeljebb $|X| + d$ páratlan csúcsszámú komponens keletkezik. Igazold, hogy ekkor van $G$-ben olyan párosítás, amely legfeljebb $d$ csúcsot nem fed.

**Megoldás.**

*(Berge–Tutte-tétel.)* Legyen $n = |V(G)|$.
Először vegyük észre, hogy tetszőleges $X \subseteq V$ esetén a páratlan komponensek száma és $|X|$ különbsége mindig $n$-nel azonos paritású:
$$n = |X| + \sum_{C \text{ komp.}} |V(C)| \equiv |X| + c_{\mathrm{ptl}}(X) \pmod 2 \implies c_{\mathrm{ptl}}(X) - |X| \equiv n \pmod 2.$$
- Ha $d$ és $n$ különböző paritású ($d \not\equiv n \pmod 2$), akkor mivel minden $X$-re $c_{\mathrm{ptl}}(X) - |X| \le d$ és a két oldal paritása eltér, valójában minden $X$-re $c_{\mathrm{ptl}}(X) - |X| \le d - 1$ is teljesül! (Továbbá $X = \emptyset$-ra $0 \le c_{\mathrm{ptl}}(\emptyset) \le d$ miatt $d \ge 1$.) Így $d$ helyett $d - 1$-gyel számolva feltehetjük, hogy **$n + d$ páros szám** ($d \equiv n \pmod 2$).

**Segédgráf konstrukciója:**
Bővítsük ki a $G$ gráfot egy $d$ elemű új $W = \{w_1, \dots, w_d\}$ csúcshalmazzal ($V \cap W = \emptyset$), és kössük össze $W$ minden egyes csúcsát $V \cup W$ összes többi csúcsával! Jelölje a kapott $n + d$ csúcsú gráfot $G'$.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.92,
  pt/.style={circle, draw=black, fill=white, inner sep=1.7pt, thick},
  wpt/.style={circle, draw=blue!80!black, fill=blue!20, inner sep=1.9pt, thick}
]
  \draw[rounded corners=10pt, draw=blue!75!black, fill=blue!6, thick] (0, 1.5) rectangle (4.0, 2.3);
  \node[blue!80!black, font=\small\bfseries] at (-1.1, 1.9) {$W$ ($d$ csúcs)};
  \node[wpt] (w1) at (0.8, 1.9) {};
  \node[wpt] (w2) at (2.0, 1.9) {};
  \node[wpt] (w3) at (3.2, 1.9) {};
  \draw[blue!70!black] (w1)--(w2)--(w3);

  \draw[rounded corners=10pt, draw=black!60, fill=black!4, thick] (-0.5, -0.5) rectangle (4.5, 0.7);
  \node[font=\small\bfseries] at (-1.1, 0.1) {$G$ ($n$ csúcs)};
  \node[pt] (v1) at (0.3, 0.1) {};
  \node[pt] (v2) at (1.4, 0.1) {};
  \node[pt] (v3) at (2.6, 0.1) {};
  \node[pt] (v4) at (3.7, 0.1) {};
  \draw[very thick, red!80!black] (v1)--(v2);
  \draw[very thick, red!80!black] (v3)--(w2);
  \draw[very thick, red!80!black] (v4)--(w3);
  \foreach \w in {1,2,3} {
    \foreach \v in {1,2,3,4} {
      \draw[black!18] (w\w)--(v\v);
    }
  }
\end{tikzpicture}
\end{adjustbox}
\end{center}

Ellenőrizzük, hogy $G'$ teljesíti a **Tutte-feltételt**, azaz minden $Y \subseteq V(G')$ csúcshalmazra $c_{\mathrm{ptl}}^{G'}(Y) \le |Y|$:
1. **Ha $Y = \emptyset$:**
   - Ha $d = 0$, akkor a feladat feltétele szerint $c_{\mathrm{ptl}}^G(\emptyset) \le 0$.
   - Ha $d \ge 1$, akkor $W$ minden csúcsa össze van kötve $G'$ összes csúcsával, így $G'$ összefüggő, és csúcsszáma $n + d$ **páros**, tehát $c_{\mathrm{ptl}}^{G'}(\emptyset) = 0 = |\emptyset|$.
2. **Ha $Y \neq \emptyset$ és $W \not\subseteq Y$:**
   Ekkor van legalább egy olyan $w \in W \setminus Y$ segédcsúcs, amely megmarad $G' - Y$-ban. Mivel $w$ a $G' - Y$ gráf minden más csúcsával szomszédos, $G' - Y$ **összefüggő** (egyetlen komponensből áll), így:
   $$c_{\mathrm{ptl}}^{G'}(Y) \le 1 \le |Y|.$$
3. **Ha $W \subseteq Y$:**
   Ekkor $Y = X \cup W$, ahol $X = Y \cap V \subseteq V$ és $|Y| = |X| + d$. Mivel $W$ összes csúcsát töröltük, a megmaradó gráf pontosan $G' - Y = G - X$, így a feladat feltétele szerint:
   $$c_{\mathrm{ptl}}^{G'}(Y) = c_{\mathrm{ptl}}^G(X) \le |X| + d = |Y|.$$

A **Tutte-tétel** értelmében tehát $G'$-ben létezik egy $M'$ **teljes párosítás**, amely $G'$ minden csúcsát — így $V(G)$ mind az $n$ csúcsát is — lefedi!
Hagyjuk el $M'$-ből a $W$ csúcsaira illeszkedő éleket, és legyen $M = M' \cap E(G)$ a $G$-ben maradó párosítás. Mivel $|W| = d$, az $M'$ párosításnak **legfeljebb $d$ éle** köthetett össze egy $V$-beli csúcsot egy $W$-beli csúccsal, így $V(G)$ csúcsai közül **legfeljebb $d$ csúcs marad fedetlen** az $M$ párosításban! $\blacksquare$

::: elmelet
**Elméleti háttér — a deficites tételek visszavezetése univerzális segédcsúcsokkal.** Pontosan ugyanúgy, ahogy a deficites Hall-tételt a rendes Hall-tételre vezettük vissza $d$ darab, minden $A$-beli csúccsal összekötött új $B$-beli segédcsúcs felvételével, a deficites Tutte-tétel (a Berge–Tutte-képlet: $n - 2\nu(G) = \max_{X \subseteq V}(c_{\mathrm{ptl}}(X) - |X|)$) is egyetlen lépésben adódik a Tutte-tételből $d$ darab mindenkivel összekötött univerzális segédcsúcs hozzáadásával!
:::

---

## 142. feladat

Egy $15 \times 15$-ös mátrix minden sorában és oszlopában nyolc 1-es és hét 0 szerepel.

a) Bizonyítsuk be, hogy van a determinánsának nemnulla kifejtési tagja.

b) Mutasd meg, hogy a mátrix felbontható permutációmátrixok összegére. (A permutációmátrix minden sorában és oszlopában pontosan egy 1-es van, a többi elem 0.)

**Megoldás.**

Rendeljünk az $A = (a_{ij})_{15 \times 15}$ mátrixhoz egy $G = (S, O, E)$ páros gráfot:
- az egyik osztály a $15$ sor: $S = \{s_1, s_2, \dots, s_{15}\}$,
- a másik osztály a $15$ oszlop: $O = \{o_1, o_2, \dots, o_{15}\}$,
- és $s_i o_j \in E(G) \iff a_{ij} = 1$.

Mivel minden sorban és minden oszlopban pontosan nyolc $1$-es áll, $G$ egy **$8$-reguláris egyszerű páros gráf**.

**a)** A determináns kifejtési tagjai $\pm \prod_{i=1}^{15} a_{i, \sigma(i)}$ alakúak, ahol $\sigma$ az $\{1, \dots, 15\}$ egy permutációja. Egy kifejtési tag pontosan akkor nemnulla (értéke $\pm 1$), ha minden $i$-re $a_{i, \sigma(i)} = 1$, vagyis ha az
$$M = \big\{\{s_1, o_{\sigma(1)}\},\ \{s_2, o_{\sigma(2)}\},\ \dots,\ \{s_{15}, o_{\sigma(15)}\}\big\}$$
élhalmaz egy **teljes párosítás** $G$-ben!
A **134. feladat** szerint minden $r$-reguláris ($r \ge 1$) páros gráfban — így a $8$-reguláris $G$ gráfban is — létezik teljes párosítás. Ez a teljes párosítás kijelöl egy $\sigma$ permutációt, amelyhez tartozó kifejtési tag $\pm 1 \neq 0$. $\blacksquare$

**b)** Egy $P$ permutációmátrixhoz tartozó páros gráf éppen egy $15$ élből álló teljes párosítás $S$ és $O$ között.
A **135. b)** feladatban látott eljárással (Kőnig élszínezési tétele) a $8$-reguláris $G$ páros gráf élhalmaza egymás után leválasztott teljes párosításokkal felbontható **$8$ darab páronként éldiszjunkt teljes párosításra**:
$$E(G) = M_1 \sqcup M_2 \sqcup \dots \sqcup M_8.$$
(Minden $M_k$ teljes párosítás elhagyása után a fokszámok minden csúcsban $1$-gyel csökkennek, így egy $(8-k)$-reguláris páros gráf marad, amelyben a 134. feladat szerint újra van teljes párosítás.)
Ha $P_k$ jelöli az $M_k$ teljes párosításnak megfelelő permutációmátrixot ($k = 1, \dots, 8$), akkor:
$$A = P_1 + P_2 + \dots + P_8,$$
tehát a mátrix felbontható $8$ darab permutációmátrix összegére. $\blacksquare$

::: elmelet
**Elméleti háttér — párosítási mátrixok és a Birkhoff–von Neumann-tétel.** Egy $N \times N$-es $0$–$1$ mátrix és egy $(N, N)$ osztályméretű egyszerű páros gráf ugyanannak az objektumnak két nyelve: a sor- és oszlopösszegek a fokszámok, a permutációmátrixok pedig a teljes párosítások. Az, hogy minden $r$-reguláris $0$–$1$ mátrix felbomlik $r$ darab permutációmátrix összegére, a híres Birkhoff–von Neumann-tétel (minden kétszeresen sztochasztikus mátrix permutációmátrixok konvex kombinációja) diszkrét alapesete.
:::

---

## 143. feladat

Bizonyítsd be, hogy tetszőleges $n$ csúcsú $G$ egyszerű gráfra

a) $\chi(G) \cdot \chi(\overline{G}) \ge n$, \qquad b) $\chi(G) + \chi(\overline{G}) \le n + 1$.

**Megoldás.**

*(Nordhaus–Gaddum-egyenlőtlenségek.)*

**a) $\chi(G) \cdot \chi(\overline{G}) \ge n$:**
- A **130. feladat** szerint minden egyszerű gráfra:
  $$n = |V(G)| \le \chi(G) \cdot \alpha(G).$$
- Másrészt egy $G$-beli független csúcshalmaz a $\overline{G}$ komplementer gráfban teljes részgráfot (klikket) alkot, így $\alpha(G) = \omega(\overline{G})$ (lásd 145. a)).
- Egy klikk csúcsai páronként szomszédosak, ezért $\overline{G}$ bármely jó színezésében különböző színeket kell kapniuk, tehát $\omega(\overline{G}) \le \chi(\overline{G})$ (lásd 145. d)).
A három egyenlőtlenséget összekapcsolva:
$$n \le \chi(G) \cdot \alpha(G) = \chi(G) \cdot \omega(\overline{G}) \le \chi(G) \cdot \chi(\overline{G}). \ \blacksquare$$

*(Alternatív, közvetlen bizonyítás szorzat-színezéssel: legyen $c_1 \colon V \to \{1, \dots, \chi(G)\}$ a $G$ egy jó színezése, $c_2 \colon V \to \{1, \dots, \chi(\overline{G})\}$ pedig $\overline{G}$ egy jó színezése. Ekkor a $v \mapsto (c_1(v), c_2(v))$ leképezés injektív — hiszen bármely két különböző $u, v$ csúcs vagy $G$-ben, vagy $\overline{G}$-ben szomszédos, így vagy $c_1(u) \neq c_1(v)$, vagy $c_2(u) \neq c_2(v)$ —, ezért a csúcsok $n$ száma legfeljebb a színpárok $\chi(G)\chi(\overline{G})$ száma!)*

**b) $\chi(G) + \chi(\overline{G}) \le n + 1$:**
Teljes indukcióval bizonyítjuk a csúcsok $n$ számára.
- *Alapeset ($n = 1$):* $\chi(K_1) + \chi(\overline{K_1}) = 1 + 1 = 2 \le 1 + 1$, igaz.
- *Indukciós lépés ($n - 1 \to n$, ahol $n \ge 2$):*
  Válasszunk ki egy tetszőleges $v \in V(G)$ csúcsot, és hagyjuk el a gráfból! Mivel $\overline{G - v} = \overline{G} - v$, az $(n - 1)$ csúcsú $G - v$ gráfra az indukciós feltevés szerint:
  $$\chi(G - v) + \chi(\overline{G} - v) \le (n - 1) + 1 = n.$$
  A $v$ csúcs visszavételekor mind $G - v$, mind $\overline{G} - v$ kromatikus száma legfeljebb $1$-gyel nőhet (hiszen $v$-nek adhatunk egyetlen új színt):
  $$\chi(G) \le \chi(G - v) + 1 \qquad \text{és} \qquad \chi(\overline{G}) \le \chi(\overline{G} - v) + 1.$$
  - **1. eset:** Ha $\chi(G - v) + \chi(\overline{G} - v) \le n - 1$, akkor még ha mindkét kromatikus szám $1$-gyel nő is:
    $$\chi(G) + \chi(\overline{G}) \le \chi(G - v) + \chi(\overline{G} - v) + 2 \le (n - 1) + 2 = n + 1.$$
  - **2. eset:** Ha $\chi(G - v) + \chi(\overline{G} - v) = n$, megmutatjuk, hogy **nem nőhet meg mindkét kromatikus szám $1$-gyel**!
    - Ahhoz, hogy $\chi(G) = \chi(G - v) + 1$ legyen, a $v$ csúcsnak $G$-ben szomszédosnak kell lennie a $G - v$ egy optimális színezésének *minden* színosztályával, amihez $d_G(v) \ge \chi(G - v)$ szükséges (különben valamelyik meglévő szín kimaradna $v$ szomszédai közül, és azzal $v$ beszínezhető volna új szín nélkül!).
    - Ugyanígy ahhoz, hogy $\chi(\overline{G}) = \chi(\overline{G} - v) + 1$ legyen, $d_{\overline{G}}(v) \ge \chi(\overline{G} - v)$ szükséges.
    - Csakhogy egy $n$ csúcsú egyszerű gráfban $v$ fokszámainak összege $G$-ben és $\overline{G}$-ben pontosan $n - 1$:
      $$d_G(v) + d_{\overline{G}}(v) = n - 1 < n = \chi(G - v) + \chi(\overline{G} - v),$$
      így a $d_G(v) \ge \chi(G - v)$ és $d_{\overline{G}}(v) \ge \chi(\overline{G} - v)$ egyenlőtlenségek **nem teljesülhetnek egyszerre**!
    - Tehát a két kromatikus szám közül legalább az egyik nem nő meg $v$ visszavételekor, amiből:
      $$\chi(G) + \chi(\overline{G}) \le \chi(G - v) + \chi(\overline{G} - v) + 1 = n + 1. \ \blacksquare$$

::: elmelet
**Elméleti háttér — Nordhaus–Gaddum-tételek.** Egy gráf és komplementere között az élek megoszlanak ($e(G) + e(\overline{G}) = \binom{n}{2}$, $d_G(v) + d_{\overline{G}}(v) = n - 1$), ezért nem lehet mindkettőnek egyszerre túl nagy vagy túl kicsi a kromatikus száma. Mindkét korlát éles: $G = K_n$ és $\overline{G} = \overline{K_n}$ esetén $\chi(G) = n$ és $\chi(\overline{G}) = 1$, így $\chi(G)\cdot\chi(\overline{G}) = n$ és $\chi(G) + \chi(\overline{G}) = n + 1$ is egyenlőséggel teljesül!
:::

---

## 144. feladat (házi feladat)

Egy $G$ gráfból töröltünk 5 csúcsot. A kapott gráf két $K_5$, három $C_4$, egy $K_{2,3}$ és három $C_7$ diszjunkt uniója. Igaz-e, hogy a gráfban van teljes párosítás?

**Megoldás.**

**Nem igaz (nincs benne teljes párosítás).**

Jelölje $X$ a törölt $5$ csúcsból álló halmazt ($|X| = 5$). Vizsgáljuk meg a $G - X$ gráf összefüggő komponenseit és azok csúcsszámainak paritását:
- $2$ darab $K_5$: egyenként $5$ csúcsú (**páratlan**), ez **$2$** páratlan komponens;
- $3$ darab $C_4$: egyenként $4$ csúcsú (páros), ez $0$ páratlan komponens;
- $1$ darab $K_{2,3}$: összesen $2 + 3 = 5$ csúcsú (**páratlan**), ez **$1$** páratlan komponens;
- $3$ darab $C_7$: egyenként $7$ csúcsú (**páratlan**), ez **$3$** páratlan komponens.

A $G - X$ gráf páratlan csúcsszámú komponenseinek száma tehát:
$$c_{\mathrm{ptl}}(X) = 2 + 1 + 3 = \mathbf{6}.$$
Mivel
$$c_{\mathrm{ptl}}(X) = 6 > 5 = |X|,$$
a **Tutte-tétel** szükséges feltétele megsérül (sőt, a gráf összes csúcsainak száma $|V(G)| = 5 + 2\cdot 5 + 3\cdot 4 + 5 + 3\cdot 7 = 53$, ami páratlan!), így a gráfban **nem létezhet teljes párosítás**. $\blacksquare$

::: elmelet
**Elméleti háttér — összefüggő komponensek csúcsszáma.** Vigyázzunk a $K_{2,3}$ jelölésre: a teljes páros gráf csúcsainak száma a két osztály méretének összege ($2 + 3 = 5$), tehát páratlan csúcsszámú komponens!
:::

---

## 145. feladat (házi feladat)

Bizonyítsd be, hogy bármely egyszerű $G$ gráfra teljesülnek az alábbi állítások. A c) részben tegyük fel, hogy $G$-ben nincs izolált csúcs.

a) $\omega(G) = \alpha(\overline{G})$, \qquad b) $\nu(G) \le \tau(G)$, \qquad c) $\alpha(G) \le \varrho(G)$, \qquad d) $\omega(G) \le \chi(G)$.

**Megoldás.**

- **a) $\omega(G) = \alpha(\overline{G})$:**
  A komplementer gráf definíciója szerint két különböző csúcs pontosan akkor van összekötve $G$-ben, ha nincs összekötve $\overline{G}$-ben. Ezért egy $U \subseteq V(G)$ csúcshalmaz pontosan akkor alkot **teljes részgráfot (klikket) $G$-ben**, ha semelyik két eleme között nincs él $\overline{G}$-ben, vagyis ha $U$ **független csúcshalmaz $\overline{G}$-ben**. Mivel $G$ klikkjei és $\overline{G}$ független csúcshalmazai pontosan ugyanazok a részhalmazok, a maximális méretük is megegyezik: $\omega(G) = \alpha(\overline{G})$. $\blacksquare$

- **b) $\nu(G) \le \tau(G)$:**
  Legyen $M \subseteq E(G)$ egy maximális méretű párosítás ($|M| = \nu(G)$), és legyen $T \subseteq V(G)$ egy minimális méretű lefogó csúcshalmaz ($|T| = \tau(G)$).
  Mivel $T$ a gráf minden élét lefogja, $M$ minden egyes élének legalább az egyik végpontja $T$-ben van. Mivel $M$ élei páronként csúcsdiszjunktak (függetlenek), egyetlen $T$-beli csúcs is **legfeljebb egy** $M$-beli élre illeszkedhet. Ezért az $|M|$ darab független él lefogásához $T$-nek legalább $|M|$ különböző csúcsot kell tartalmaznia:
  $$\nu(G) = |M| \le |T| = \tau(G). \ \blacksquare$$

- **c) $\alpha(G) \le \varrho(G)$ (ha nincs izolált csúcs):**
  Legyen $U \subseteq V(G)$ egy maximális méretű független csúcshalmaz ($|U| = \alpha(G)$), és legyen $F \subseteq E(G)$ egy minimális méretű lefogó élhalmaz ($|F| = \varrho(G)$).
  Mivel $F$ a gráf minden csúcsát lefedi, $U$ minden egyes csúcsára illeszkedik legalább egy $F$-beli él. Mivel $U$ független csúcshalmaz, semelyik két $U$-beli csúcs között nem fut él, így egyetlen $F$-beli él is **legfeljebb egy** $U$-beli csúcsot fedhet le. Ezért az $|U|$ darab független csúcs lefedéséhez $F$-nek legalább $|U|$ különböző élt kell tartalmaznia:
  $$\alpha(G) = |U| \le |F| = \varrho(G). \ \blacksquare$$

- **d) $\omega(G) \le \chi(G)$:**
  Legyen $K \subseteq V(G)$ egy maximális méretű klikk ($|K| = \omega(G)$), és tekintsük $G$ egy optimális, $\chi(G)$ színt használó jó csúcsszínezését.
  Mivel $K$ bármely két különböző csúcsa szomszédos $G$-ben, a jó színezésben $K$ összes csúcsának **páronként különböző színt** kell kapnia. Ehhez tehát legalább $|K|$ különböző szín szükséges:
  $$\omega(G) = |K| \le \chi(G). \ \blacksquare$$

::: elmelet
**Elméleti háttér — gyenge dualitás (független vs. lefogó struktúrák).** A **b)**, **c)** és **d)** egyenlőtlenségek mind ugyanannak a skatulyaelves dualitásnak a megnyilvánulásai: ha van $k$ darab egymástól „független” objektum (diszjunkt élek, nem szomszédos csúcsok, páronként szomszédos klikkcsúcsok), és olyan halmazt keresünk, amely mindegyiket lefedi/kiszínezi, akkor a függetlenség miatt egyetlen lefogó elem (csúcs, él, színosztály) legfeljebb egyetlen független elemet képes kiszolgálni, így mindig $\text{max független} \le \text{min lefogó}$.
:::

---

## 146. feladat (házi feladat)

Mutasd meg, hogy egy $n$ csúcsú $G$ páros gráfban akkor és csak akkor van teljes párosítás, ha $\alpha(G) = n/2$.

**Megoldás.**

Kapcsoljuk össze az **első Gallai-tételt** és a **Kőnig-tételt**:
1. Az első Gallai-tétel szerint bármely $n$ csúcsú gráfban:
   $$\alpha(G) + \tau(G) = n.$$
2. Mivel $G$ **páros gráf**, Kőnig tétele szerint a maximális párosítás mérete megegyezik a lefogó csúcsok minimális számával:
   $$\nu(G) = \tau(G).$$
3. A két összefüggésből minden $n$ csúcsú páros gráfra:
   $$\alpha(G) + \nu(G) = n \iff \nu(G) = n - \alpha(G).$$

Egy $n$ csúcsú gráfban definíció szerint pontosan akkor van teljes párosítás (amely mind az $n$ csúcsot lefedi), ha $\nu(G) = \frac{n}{2}$. A fenti azonosság alapján:
$$\text{van teljes párosítás } \iff \nu(G) = \frac{n}{2} \iff n - \alpha(G) = \frac{n}{2} \iff \alpha(G) = \frac{n}{2}. \ \blacksquare$$

::: elmelet
**Elméleti háttér — az $\alpha(G) + \nu(G) = n$ azonosság páros gráfokban.** Tetszőleges gráfban $\nu \le \tau = n - \alpha$, így általában csak $\alpha(G) + \nu(G) \le n$ igaz (például $K_3$-ban $\alpha = 1, \nu = 1$, összegük $2 < 3$). Páros gráfokban viszont Kőnig $\nu = \tau$ tétele miatt mindig $\alpha(G) + \nu(G) = n$ teljesül, így a teljes párosítás ($\nu = n/2$) létezése egyenértékű azzal, hogy nincs $n/2$-nél nagyobb független csúcshalmaz ($\alpha = n/2$).
:::
