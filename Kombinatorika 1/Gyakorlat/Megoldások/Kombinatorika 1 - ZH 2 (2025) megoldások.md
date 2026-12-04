# Kombinatorika 1 – 2. ZH (2025) – megoldások

### Kombinatorika 1 normál · 2025. december 12.

Alapfogalmak és tételek a feladatsorhoz:

- **Euler-formula és nagy bőségű síkgráfok.** Összefüggő síkgráfra $n - e + t = 2$; ha a gráf tartalmaz kört és minden körének hossza legalább $p \ge 3$, akkor $pt \le 2e$, ahonnan $e \le \frac{p}{p-2}(n - 2)$.
- **Gráfparaméterek és Gallai-tételek.** Minden $n$ csúcsú gráfra $\alpha(G) + \tau(G) = n$, és izolált csúcsok nélkül $\nu(G) + \varrho(G) = n$; felső korlát $\alpha$-ra a klikk-partíció, teljes párosítással $\nu = \varrho = n/2$.
- **Dirac-tétel.** Ha egy $n \ge 3$ csúcsú egyszerű gráfban minden csúcs foka legalább $n/2$, akkor van benne Hamilton-kör.
- **Euler-séták és ceruzafelemelések.** Egy izolált csúcs nélküli összefüggő gráf $2k$ ($k \ge 1$) páratlan fokú csúccsal minimálisan $k$ élidegen vonallal rajzolható le ($k - 1$ ceruzafelemeléssel).
- **Turán-gráf és $k$-kromatikus gráfok élszáma.** Az $n$ csúcsú, $\chi(G) = k$ ($1 \le k \le n$) kromatikus számú egyszerű gráfok közül a kiegyensúlyozott osztályméretű teljes $k$ osztályú $T(n, k)$ Turán-gráfnak van a legtöbb éle.
- **Hall- és Frobenius-tétel.** Az $(A, B)$ osztályú páros gráfban pontosan akkor van teljes párosítás, ha $|A| = |B|$ és minden $X \subseteq A$-ra $|N(X)| \ge |X|$.
- **Petersen $2$-faktor-tétele.** Minden $2k$-reguláris ($k \ge 1$) egyszerű gráfban létezik feszítő $2$-reguláris részgráf ($2$-faktor), amely diszjunkt körök uniójára esik szét.

---

## 1. feladat

Milyen $n$-re létezik olyan $n$ csúcsú egyszerű síkgráf, amelyben minden kör hossza legalább 6, az élek száma legalább $\frac{3}{2}n$?

**Megoldás.**

**Egyetlen $n \ge 1$ értékre sem létezik ilyen gráf.** *(Természetesen nemüres gráfokat tekintünk, tehát $n \ge 1$.)*

Legyen $G$ egy $n \ge 1$ csúcsú, $e$ élű egyszerű síkgráf, amelyben minden kör hossza legalább $6$. Megmutatjuk, hogy ekkor szükségszerűen $e < \frac{3}{2}n$.

**1. eset: $G$ összefüggő.**

- Ha $G$ **körmentes**, akkor fa, így $e = n - 1$. Mivel $n \ge 1$, fennáll az
  $$e = n - 1 < \frac{3}{2}n$$
  egyenlőtlenség (hiszen $\frac{3}{2}n - (n - 1) = \frac{n}{2} + 1 > 0$).
- Ha $G$ **tartalmaz kört**, akkor egy síkbeli lerajzolásában legyen $t$ a tartományok száma. Mivel $G$ összefüggő és tartalmaz kört, minden egyes $T$ tartomány határvonala tartalmaz legalább egy kört. *(Valóban: ha valamely $T$ tartomány határán nem lenne kör, akkor minden határéle csak híd lehetne, így $T$ körbeérne mindegyikük két oldalán; ekkor az összefüggőség miatt $G$ minden éle ehhez a fához tartozna, ami ellentmond annak, hogy $G$-ben van kör.)* Mivel $G$-ben minden kör hossza legalább $6$, minden tartomány határának hossza (azaz a határán végigjárható zárt séta élszáma, a hidakat kétszer számolva) legalább $6$.

  Számoljuk össze kétféleképpen az illeszkedő $(\text{él}, \text{tartomány})$ párokat (minden hidat kétszer számolva annak a tartománynak a határán, amelyikbe benyúlik):
  - Tartományonként legalább $6$ határél van, így a párok száma legalább $6t$.
  - Minden él két oldalán egy-egy (esetleg azonos) tartomány fekszik, így minden él legfeljebb $2$-szer szerepel, vagyis a párok száma legfeljebb $2e$.

  Ebből:
  $$6t \le 2e \implies t \le \frac{e}{3}.$$
  Az összefüggő síkgráfokra érvényes **Euler-formula** szerint $n - e + t = 2$. Behelyettesítve a $t$-re kapott felső becslést:
  $$2 = n - e + t \le n - e + \frac{e}{3} = n - \frac{2}{3}e \implies \frac{2}{3}e \le n - 2 \implies e \le \frac{3}{2}n - 3 < \frac{3}{2}n.$$

**2. eset: $G$ nem összefüggő.**

Legyenek $G$ összefüggő komponensei $G_1, \dots, G_c$ ($c \ge 2$), amelyek csúcsszáma $n_1, \dots, n_c \ge 1$ és élszáma $e_1, \dots, e_c$ ($\sum_{i=1}^c n_i = n$, $\sum_{i=1}^c e_i = e$). Minden egyes $G_i$ komponens maga is összefüggő egyszerű síkgráf, amelyben minden kör hossza legalább $6$, így az 1. eset alapján minden $i = 1, \dots, c$-re $e_i < \frac{3}{2}n_i$. Ezeket összegezve:
$$e = \sum_{i=1}^{c} e_i < \sum_{i=1}^{c} \frac{3}{2}n_i = \frac{3}{2}n.$$
*(Alternatív indoklás: a $c$ komponenst a külső tartományon keresztül $c - 1$ új éllel összeköthetjük egyetlen összefüggő egyszerű síkgráffá $n$ csúccsal és $e' = e + c - 1 \ge e$ éllel úgy, hogy nem keletkezik új kör; így az 1. esetből $e \le e' < \frac{3}{2}n$.)*

Minden $n \ge 1$-re tehát $e < \frac{3}{2}n$, ami ellentmond az $e \ge \frac{3}{2}n$ feltételnek. Így egyetlen $n$-re sem létezik ilyen gráf. $\blacksquare$

::: elmelet
**Elméleti háttér — adott bőségű síkgráfok élszáma és kis fokú csúcs.** Ha egy összefüggő síkgráf tartalmaz kört, és legrövidebb körének hossza (a **bősége**) legalább $p \ge 3$, akkor a $pt \le 2e$ és az $n - e + t = 2$ Euler-formula együttesen adja az
$$e \le \frac{p}{p-2}(n - 2)$$
korlátot ($p = 3$-ra $e \le 3n - 6$, $p = 4$-re $e \le 2n - 4$, $p = 6$-ra $e \le \frac{3}{2}n - 3$). Ebből a kézfogási lemmával azonnal következik, hogy minden legalább $6$ bőségű egyszerű síkgráfban $\sum \deg(v) = 2e < 3n$, vagyis **mindig van legfeljebb $2$-edfokú csúcs** ($\delta(G) \le 2$, így a gráf $3$ színnel is mindig színezhető).
:::

---

## 2. feladat

Legyen a $G$ gráf csúcshalmaza a $8 \times 8$-as sakktábla mezőinek halmaza, és két mező között pontosan akkor legyen él, ha át lehet lépni egyikről a másikra futóval (a futó átlósan tud lépni, ÉNY, ÉK, DNY, DK irányokba, akármekkora távolságra). Mennyi $\alpha(G)$, $\tau(G)$, $\varrho(G)$, $\nu(G)$?

**Megoldás.**

**$\alpha(G) = 14$, $\tau(G) = 50$, $\nu(G) = 32$, $\varrho(G) = 32$.**

Indexeljük a sakktábla mezőit $(r, c)$ párokkal ($1 \le r, c \le 8$), ahol $r$ a sor, $c$ az oszlop sorszáma. A gráf csúcsszáma $|V(G)| = 64$. Két különböző $(r_1, c_1)$ és $(r_2, c_2)$ mező között pontosan akkor van él, ha ugyanazon az átlón fekszenek, azaz $r_1 + c_1 = r_2 + c_2$ (ÉK–DNY átló) vagy $r_1 - c_1 = r_2 - c_2$ (ÉNY–DK átló). Megjegyezzük, hogy $G$-ben nincs izolált csúcs (minden mezőnek legalább $7$ szomszédja van), így $\varrho(G)$ is értelmezett.

\begin{center}
\begin{adjustbox}{max width=\linewidth}
\begin{tikzpicture}[scale=0.45]
  % Bal abra: 14 fuggetlen futo
  \begin{scope}[xshift=0cm]
    \foreach \r in {0,2,4,6} {
      \foreach \c in {0,2,4,6} {
        \fill[black!12] (\c, \r) rectangle (\c+1, \r+1);
        \fill[black!12] (\c+1, \r+1) rectangle (\c+2, \r+2);
      }
    }
    \draw[thick] (0,0) rectangle (8,8);
    \foreach \k in {1,...,7} {
      \draw[black!30, thin] (\k, 0) -- (\k, 8);
      \draw[black!30, thin] (0, \k) -- (8, \k);
    }
    \foreach \c in {1,...,8} {
      \node[circle, draw=red!80!black, fill=red!25, inner sep=1.7pt, thick] at (\c-0.5, 0.5) {};
    }
    \foreach \c in {2,...,7} {
      \node[circle, draw=red!80!black, fill=red!25, inner sep=1.7pt, thick] at (\c-0.5, 7.5) {};
    }
    \node at (4, -0.75) {\footnotesize $\alpha(G) = 14$ független futó};
  \end{scope}

  % Jobb abra: teljes parositas 2x2-es blokkokban
  \begin{scope}[xshift=10.2cm]
    \foreach \r in {0,2,4,6} {
      \foreach \c in {0,2,4,6} {
        \fill[black!12] (\c, \r) rectangle (\c+1, \r+1);
        \fill[black!12] (\c+1, \r+1) rectangle (\c+2, \r+2);
      }
    }
    \draw[thick] (0,0) rectangle (8,8);
    \foreach \k in {1,3,5,7} {
      \draw[black!25, thin] (\k, 0) -- (\k, 8);
      \draw[black!25, thin] (0, \k) -- (8, \k);
    }
    \foreach \k in {2,4,6} {
      \draw[black!65, thick] (\k, 0) -- (\k, 8);
      \draw[black!65, thick] (0, \k) -- (8, \k);
    }
    \foreach \a in {0,1,2,3} {
      \foreach \b in {0,1,2,3} {
        \draw[blue!80!black, thick] (2*\b+0.5, 2*\a+0.5) -- (2*\b+1.5, 2*\a+1.5);
        \draw[red!80!black, thick] (2*\b+0.5, 2*\a+1.5) -- (2*\b+1.5, 2*\a+0.5);
        \fill[blue!80!black] (2*\b+0.5, 2*\a+0.5) circle (2.2pt);
        \fill[blue!80!black] (2*\b+1.5, 2*\a+1.5) circle (2.2pt);
        \fill[red!80!black] (2*\b+0.5, 2*\a+1.5) circle (2.2pt);
        \fill[red!80!black] (2*\b+1.5, 2*\a+0.5) circle (2.2pt);
      }
    }
    \node at (4, -0.75) {\footnotesize $\nu(G) = 32$ élű teljes párosítás};
  \end{scope}
\end{tikzpicture}
\end{adjustbox}
\end{center}

1. **Függetlenségi szám ($\alpha(G) = 14$):**
   - *Felső becslés ($\alpha(G) \le 14$):* Osszuk fel a $64$ mezőt a $15$ darab ÉK–DNY irányú átlóra:
     $$D_k = \{(r, c) : r + c = k\} \qquad (k = 2, 3, \dots, 16).$$
     Mindegyik $D_k$ klikket alkot $G$-ben, tehát egy $I$ független csúcshalmaz mindegyikből legfeljebb $1$ mezőt tartalmazhat. Továbbá a két sarokátló egy-egy mezője, $D_2 = \{(1, 1)\}$ és $D_{16} = \{(8, 8)\}$ ugyanazon az ÉNY–DK főátlón ($r - c = 0$) fekszik, vagyis éllel vannak összekötve. Így $|I \cap (D_2 \cup D_{16})| \le 1$, és a maradék $13$ átlóból ($D_3, \dots, D_{15}$) legfeljebb $1$-$1$ mező választható:
     $$|I| \le 1 + 13 = 14.$$
   - *Konstrukció ($14$ független futó):* Helyezzünk $8$ futót az első sor összes mezőjére: $(1, 1), (1, 2), \dots, (1, 8)$, és $6$ futót a nyolcadik sor belső mezőire: $(8, 2), (8, 3), \dots, (8, 7)$. Ellenőrizzük, hogy semelyik kettő nem üti egymást:
     - az első sor mezőin $r + c \in \{2, 3, \dots, 9\}$ és $r - c \in \{0, -1, \dots, -7\}$;
     - a nyolcadik sor kiválasztott mezőin $r + c \in \{10, 11, \dots, 15\}$ és $r - c \in \{6, 5, \dots, 1\}$.
     Mind a $14$ összeg ($r + c$) és mind a $14$ különbség ($r - c$) páronként különböző, tehát ez a $14$ mező független csúcshalmazt alkot. Így **$\alpha(G) = 14$**.

2. **Lefogó csúcsok minimális száma ($\tau(G) = 50$):**
   Az első **Gallai-tétel** szerint minden $n$ csúcsú gráfra $\alpha(G) + \tau(G) = n$, tehát:
   $$\tau(G) = 64 - 14 = \mathbf{50}.$$
   *(Közvetlenül is: a $D_2 \cup D_{16}, D_3, D_4, \dots, D_{15}$ halmazok $14$ páronként diszjunkt klikkre bontják $V(G)$-t, így egy lefogó csúcshalmaz mindegyikből legfeljebb egyetlen csúcsot hagyhat ki, vagyis $\tau(G) \ge 64 - 14 = 50$; a fenti $14$-elemű $I$ független halmaz komplementere, $V(G) \setminus I$ eléri ezt.)*

3. **Független élek maximális száma ($\nu(G) = 32$):**
   - *Felső becslés:* Mivel $64$ csúcs van, bármely párosítás legfeljebb $\frac{64}{2} = 32$ élt tartalmazhat ($\nu(G) \le 32$).
   - *Teljes párosítás konstrukciója:* Osszuk a $8 \times 8$-as sakktáblát $16$ darab diszjunkt $2 \times 2$-es négyzetre: az $(a, b)$ blokk ($1 \le a, b \le 4$) mezői $(2a-1, 2b-1)$, $(2a-1, 2b)$, $(2a, 2b-1)$, $(2a, 2b)$. Minden $2 \times 2$-es blokkban kössük párba a két-két átlósan szemközti mezőt:
     $$e_{a,b}^{(1)} = \big\{(2a-1, 2b-1),\, (2a, 2b)\big\}, \qquad e_{a,b}^{(2)} = \big\{(2a-1, 2b),\, (2a, 2b-1)\big\}.$$
     Mindkét pár egy-egy szabályos ($1$ hosszúságú átlós) futólépés, tehát valódi él $G$-ben. A $16 \cdot 2 = 32$ él páronként csúcsdiszjunkt és lefedi a sakktábla mind a $64$ mezőjét, azaz **teljes párosítás** $G$-ben. Így **$\nu(G) = 32$**.

4. **Lefedő élek minimális száma ($\varrho(G) = 32$):**
   Mivel $G$-ben nincs izolált csúcs, a második **Gallai-tétel** ($\nu(G) + \varrho(G) = |V(G)|$) szerint:
   $$\varrho(G) = 64 - 32 = \mathbf{32}.$$
   *(Ugyanez közvetlenül is nyilvánvaló: egy él legfeljebb $2$ csúcsot fed le, így $\varrho(G) \ge 64/2 = 32$, és a fenti $32$ élű teljes párosítás minden csúcsot lefed.)* $\blacksquare$

::: elmelet
**Elméleti háttér — sakkgráfok és blokkos párosítások.** Az $N \times N$-es sakktáblán ($N \ge 2$) a futógráf két izomorf komponensre esik (világos és sötét mezők). A fenti gondolatmenettel általánosan $\alpha = 2N - 2$ ($N \ge 2$), $\tau = N^2 - 2N + 2$, és páros $N$ esetén a $2 \times 2$-es blokkos felbontás azonnal $\nu = \varrho = N^2/2$-t ad. (Páratlan $N$-re mindkét színosztály páratlan méretű — $\frac{N^2+1}{2}$ és $\frac{N^2-1}{2}$ —, ezért teljes párosítás nem létezhet, hanem mindkét komponensből $1$-$1$ csúcs kimarad.)
:::

---

## 3. feladat

A boltban színes gyöngyöket vásároltunk, mégpedig úgy, hogy minden színből a vásárolt gyöngyöknek kevesebb, mint a fele készült ugyanabból a színből. Bizonyítsuk be, hogy lehet olyan nyakláncot készíteni az összes gyöngy felhasználásával, amelyben azonos színű gyöngyök nem kerülnek egymás mellé!

**Megoldás.**

Jelölje $n$ a vásárolt gyöngyök összes számát. Először ellenőrizzük, hogy szükségképpen $n \ge 3$ (ha egyáltalán vásároltunk gyöngyöt):
- $n = 1$ esetén az egyetlen gyöngy színéből $1 > \frac{1}{2}$ darab van, ami ellentmond a feltételnek;
- $n = 2$ esetén az előforduló színek mindegyikéből legalább $1 = \frac{2}{2}$ darab van, ami szintén nem szigorúan kevesebb a felénél.

Tehát $n \ge 3$.

Készítsük el a következő $G = (V, E)$ egyszerű gráfot:
- a csúcshalmaz $V$ legyen a $n$ darab megvásárolt gyöngy (minden gyöngy egy-egy megkülönböztetett csúcs);
- két különböző csúcsot (gyöngyöt) pontosan akkor kössünk össze éllel, ha **különböző színűek**.

Egy az összes gyöngyből álló olyan nyaklánc, amelyben semelyik két szomszédos gyöngy nem azonos színű, pontosan a $G$ gráf egy **Hamilton-körének** felel meg (a nyaklánc zárt körében minden gyöngy a két szomszédjával van összekötve).

Becsüljük meg egy tetszőleges $v \in V$ csúcs fokszámát! Ha $v$ színe a $c$ szín, és ebből a színből összesen $k_c$ gyöngy van, akkor $v$ pontosan az összes többi színű gyönggyel szomszédos:
$$\deg(v) = n - k_c.$$
A feladat feltétele szerint minden színre $k_c < \frac{n}{2}$, így minden $v \in V$ csúcsra
$$\deg(v) = n - k_c > n - \frac{n}{2} = \frac{n}{2}.$$

Alkalmazzuk a **Dirac-tételt**, amely kimondja: *ha egy $n \ge 3$ csúcsú egyszerű gráfban minden csúcs foka legalább $\frac{n}{2}$, akkor a gráfban létezik Hamilton-kör.*

Mivel $G$ egyszerű gráf, csúcsszáma $n \ge 3$, és minden csúcsára $\deg(v) > \frac{n}{2}$ (speciálisan $\deg(v) \ge \frac{n}{2}$), a Dirac-tétel feltételei teljesülnek. Tehát $G$-ben létezik Hamilton-kör, vagyis a gyöngyök felfűzhetők egy olyan nyakláncra, amelyben szomszédos gyöngyök különböző színűek. $\blacksquare$

::: elmelet
**Elméleti háttér — Dirac tétele és a feltétel élessége.** A feladat modelljében $G$ valójában egy teljes többrészes gráf ($K_{k_1, k_2, \dots, k_m}$). Érdekesség, hogy a feltétel valójában gyengíthető $k_c \le \lfloor n/2 \rfloor$-re is $n \ge 3$ mellett: páros $n = 2m$ és $k_c = m$ esetén még mindig igaz marad $\deg(v) \ge n/2$, így Dirac tétele továbbra is biztosítja a Hamilton-kört (pl. $m$ piros és $m$ kék gyöngy váltakozva felfűzhető). Páratlan $n = 2m + 1$ esetén viszont $k_c = m + 1$ mellett a skatulyaelv miatt a körön már biztosan lenne két szomszédos azonos színű gyöngy. A szigorú $k_c < n/2$ feltétel automatikusan kizárja az $n = 2$ (1 piros, 1 kék) esetet is, ahol $2$ hosszú kör nem létezik.
:::

---

## 4. feladat

Legalább hányszor kell felemelni a ceruzát a $K_{29,60}$ teljes páros gráf lerajzolása közben? (Egy megrajzolt vonalat keresztezhetünk, de nem haladhatunk rajta.)

**Megoldás.**

**Legalább $29$-szer kell felemelni a ceruzát.**

A $K_{29,60}$ gráf összefüggő (és nincs izolált csúcsa), két csúcsosztályában $29$, illetve $60$ csúcs van:
- a $29$ elemű osztály minden csúcsának foka $60$ (**páros**);
- a $60$ elemű osztály minden csúcsának foka $29$ (**páratlan**).

A gráfban tehát pontosan $60$ darab páratlan fokú csúcs található.

1. **Alsó becslés ($\ge 29$ felemelés):**
   A feladat feltétele szerint egyetlen megrajzolt élen sem haladhatunk végig többször, ezért minden ceruzafelemelés nélküli folytonos szakasz a gráf egy **vonala** (élismétlés nélküli sétája). Ha a ceruzát rajzolás közben $m$-szer emeljük fel, akkor a gráf összes élét $m + 1$ darab élidegen vonallal fedjük le.

   Tekintsünk egy tetszőleges vonalat e fedésből: bármely közbülső csúcson áthaladva a vonal $2$-vel (páros számmal) járul hozzá a csúcs fokszámához, így egy csúcson páratlan számú élt csak a vonal két végpontja (ha a vonal nyílt, azaz a kezdő- és végpont különböző) kaphat belőle. Egy vonal tehát legfeljebb $2$ páratlan fokú csúcs fokparitását teheti páratlanná. Mivel $60$ páratlan fokú csúcs van, és minden él pontosan egy vonalhoz tartozik, legalább $\frac{60}{2} = 30$ vonal szükséges:
   $$m + 1 \ge 30 \implies m \ge 29.$$

2. **Megvalósíthatóság ($29$ felemeléssel):**
   Párosítsuk össze a $60$ páratlan fokú csúcsot $30$ diszjunkt párba, és kössük össze mindegyik párt egy-egy új, „fiktív” éllel. Az így kapott $G'$ gráf továbbra is összefüggő, és minden csúcsának foka páros ($60$, illetve $30$), ezért **Euler tétele** szerint létezik benne **zárt Euler-vonal** (zárt Euler-séta).

   Ha ebből a körbejárásból elhagyjuk a $30$ fiktív élt, a körséta pontosan $30$ darab élidegen vonalra szakad szét, amelyek együttesen lefedik $K_{29,60}$ minden élét (a lerajzolást az egyik fiktív él utáni csúcsnál kezdjük el). Ezt a $30$ vonalat egymás után megrajzolva pontosan $30 - 1 = 29$-szer kell felemelnünk a ceruzát. $\blacksquare$

::: elmelet
**Elméleti háttér — minimális vonalfedés és ceruzafelemelés.** Ha egy izolált csúcsok nélküli összefüggő gráfban $2k$ ($k \ge 1$) páratlan fokú csúcs van, akkor élei minimálisan $k$ élidegen vonalra bonthatók fel, ami $k - 1$ ceruzafelemelésnek felel meg. ($k = 0$ vagy $k = 1$ esetén $1$ zárt, illetve nyílt Euler-vonal elegendő, $0$ felemeléssel.)
:::

---

## 5. feladat

Legfeljebb hány éle lehet egy $n$ csúcsú 2 kromatikus számú gráfnak? És egy $n$ csúcsú $k$ kromatikus számú gráfnak?

**Megoldás.**

Egyszerű gráfokról van szó (ha többszörös élek megengedettek lennének, két különböző színű csúcs között végtelen sok él futhatna a kromatikus szám megváltozása nélkül).

- **2 kromatikus számú $n$ csúcsú gráf ($n \ge 2$):** legfeljebb **$\left\lfloor \dfrac{n^2}{4} \right\rfloor = \left\lfloor \dfrac{n}{2} \right\rfloor \cdot \left\lceil \dfrac{n}{2} \right\rceil$** éle lehet. *(Az $n = 1$ esetben nem létezik $2$ kromatikus számú gráf, mert $\chi(K_1) = 1$.)*
- **$k$ kromatikus számú $n$ csúcsú gráf ($1 \le k \le n$):** legfeljebb
  $$e\big(T(n, k)\big) = \binom{n}{2} - r\binom{q + 1}{2} - (k - r)\binom{q}{2} = \frac{n^2 - r(q+1)^2 - (k - r)q^2}{2}$$
  éle lehet, ahol $n = qk + r$ ($q = \lfloor n/k \rfloor$, $0 \le r < k$), vagyis a $T(n, k)$ **Turán-gráf** élszáma a maximum. *(Ha $k > n$, nincs $n$ csúcsú $k$ kromatikus számú gráf.)*

**Bizonyítás.**

1. **A $\chi(G) = 2$ eset ($n \ge 2$):**
   Mivel $\chi(G) = 2$, a gráf csúcshalmaza felbontható két diszjunkt független színosztályra: $V(G) = A \cup B$, $|A| = a$, $|B| = b$, ahol $a + b = n$ ($a, b \ge 1$). Mivel sem $A$-n, sem $B$-n belül nem fut él, és az egyszerűség miatt két különböző osztálybeli csúcs között legfeljebb egy él lehet,
   $$e(G) \le a \cdot b.$$
   A számtani és mértani közép közötti egyenlőtlenség alapján:
   $$a \cdot b \le \left(\frac{a + b}{2}\right)^2 = \frac{n^2}{4}.$$
   Mivel $e(G)$ egész szám, $e(G) \le \left\lfloor \frac{n^2}{4} \right\rfloor$.

   *Elérhetőség:* Válasszuk a $K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}$ teljes páros gráfot. Ennek élszáma $\lfloor n/2 \rfloor \cdot \lceil n/2 \rceil$: páros $n = 2m$-re $m^2 = \frac{n^2}{4}$, páratlan $n = 2m+1$-re $m(m+1) = \frac{n^2 - 1}{4} = \left\lfloor \frac{n^2}{4} \right\rfloor$. Mivel $n \ge 2$, mindkét osztály nemüres, így van benne él, tehát $\chi(K_{\lfloor n/2 \rfloor, \lceil n/2 \rceil}) = 2$.

2. **Az általános $\chi(G) = k$ eset ($1 \le k \le n$):**
   Ha $k = 1$, a gráfban egyáltalán nincs él, így a maximum $0 = e(T(n, 1))$. Legyen most $2 \le k \le n$.

   Mivel $\chi(G) = k$, a csúcshalmaz felbontható $k$ darab nemüres, diszjunkt, független színosztályra: $V(G) = V_1 \cup \dots \cup V_k$, méreteik legyenek $n_1, \dots, n_k \ge 1$ ($\sum_{i=1}^k n_i = n$). (Ha valamelyik osztály üres lenne, $\chi(G) \le k - 1$ volna.) Az osztályokon belül nincs él, így a $K_n$ összes $\binom{n}{2}$ éléből legalább az osztályokon belüli élek hiányoznak:
   $$e(G) \le \binom{n}{2} - \sum_{i=1}^{k} \binom{n_i}{2}.$$
   Rögzített $(n_1, \dots, n_k)$ mellett az egyenlőséget a teljes $k$ osztályú gráf éri el.

   Belátjuk, hogy a $k$ osztályú $n$ csúcsú gráfok közül a kiegyensúlyozott osztályméretű **Turán-gráfnak**, $T(n, k)$-nak van a legtöbb éle: tegyük fel, hogy egy maximális élszámú $k$ osztályú gráfban van két osztály $a$ és $b$ mérettel, amelyekre $a \ge b + 2$. Ha a nagyobb osztályból átteszünk egy $x$ csúcsot a kisebbikbe (és összekötjük a régi osztálytársaival, míg az új osztálytársaival való éleit töröljük), akkor $x$ elveszít $b$ élt és nyer $a - 1$ élt, a többi él nem változik. Az élszám így $(a - 1) - b \ge 1$-gyel nő, ami ellentmond a maximalitásnak.

   Tehát a maximumot adó osztályméretek legfeljebb $1$-gyel térhetnek el egymástól: $n = qk + r$ ($0 \le r < k$) esetén pontosan $r$ osztály mérete $q + 1 = \lceil n/k \rceil$, és $k - r$ osztály mérete $q = \lfloor n/k \rfloor$. Ez éppen a $T(n, k)$ Turán-gráf, amelynek élszáma:
   $$e\big(T(n, k)\big) = \binom{n}{2} - r\binom{q + 1}{2} - (k - r)\binom{q}{2} = \frac{n^2 - r(q+1)^2 - (k - r)q^2}{2}.$$
   *(Az utolsó alak az $\binom{n}{2} - \sum \binom{n_i}{2} = \frac{n(n-1) - \sum (n_i^2 - n_i)}{2} = \frac{n^2 - \sum n_i^2}{2}$ azonosságból adódik, hiszen $\sum n_i = n$.)*

   *Ellenőrzés, hogy $\chi(T(n, k)) = k$:* Mivel $k \le n$, teljesül, hogy $q = \lfloor n/k \rfloor \ge 1$, tehát mind a $k$ színosztály nemüres. Mivel $T(n, k)$ teljes $k$ osztályú, minden osztályból egy-egy csúcsot választva egy $K_k$ klikket kapunk, így $\chi(T(n, k)) \ge \omega(T(n, k)) = k$, másrészt $k$-színezhető, tehát valóban $\chi(T(n, k)) = k$. $\blacksquare$

::: elmelet
**Elméleti háttér — Turán-gráf és a gyengébb felső korlát.** A Cauchy–Schwarz-egyenlőtlenség szerint $\sum_{i=1}^k n_i^2 \ge \frac{1}{k}\big(\sum_{i=1}^k n_i\big)^2 = \frac{n^2}{k}$, amiből adódik a jól ismert zárt felső becslés:
$$e\big(T(n, k)\big) \le \frac{n^2}{2}\left(1 - \frac{1}{k}\right).$$
Fontos megjegyezni, hogy ez a felső becslés $k \mid n$ esetén pontos, és $k = 2$-re az egészrésze is mindig pontos ($\lfloor n^2/4 \rfloor$), azonban nagyobb $k$-ra az egészrész már eltérhet $e(T(n, k))$-tól! Például $n = 12, k = 8$ esetén a osztályméretek $2,2,2,2,1,1,1,1$, így $e(T(12,8)) = \frac{144 - 20}{2} = 62$, miközben $\lfloor (1 - 1/8)\cdot 72 \rfloor = 63$. Ezért $k$ kromatikus számú gráfra a pontos válasz a $T(n, k)$ élszáma. Turán tétele ennél is erősebb: $e(T(n, k))$ még az összes $K_{k+1}$-mentes gráf között is a maximum.
:::

---

## 6. feladat

A 100 hektáros Margit-sziget 100 db egyenként 1 hektáros parcellából áll. A nyulak pártja 10 db, egyenként 10 parcellából álló nyúl kerületre osztja a szigetet, és hasonlóan jár el a vadkacsák pártja is, mely a nyulak akciójáról mit sem sejtve, 10 db, egyenként 10 parcellából álló vadkacsa kerületet hoz létre. A Bölcs Vezető feladata, hogy a 10 tagú kutyák pártja minden tagjának kiutaljon egy-egy különböző nyúl kerületet, illetve egy-egy különböző vadkacsa kerületet, vadászterületként. Szét tudja-e osztani Bölcs Vezető úgy a kerületeket, hogy minden kutya olyan parcellára tudja állítani az ólját, mely egyszerre tartozik a neki kiosztott nyúl és a neki kiosztott vadkacsa kerülethez?

**Megoldás.**

**Igen, a Bölcs Vezető mindig szét tudja osztani a kerületeket a kívánt módon.**

Jelölje $A = \{R_1, R_2, \dots, R_{10}\}$ a $10$ nyúl kerület, $B = \{D_1, D_2, \dots, D_{10}\}$ pedig a $10$ vadkacsa kerület halmazát. Mind az $A$-beli, mind a $B$-beli kerületek páronként diszjunktak, mindegyik $10$ parcellából áll, és együtt lefedik a sziget mind a $100$ parcelláját.

Tekintsük azt a $G = (A, B, E)$ egyszerű páros gráfot, amelyben egy $R_i \in A$ nyúl kerületet és egy $D_j \in B$ vadkacsa kerületet pontosan akkor kötünk össze éllel, ha van közös parcellájuk, azaz $R_i \cap D_j \ne \emptyset$.

A Bölcs Vezető pontosan akkor tudja a $10$ kutyának kiutalni az $(R_i, D_{\pi(i)})$ kerületpárokat úgy, hogy mindegyik kutya kapjon egy-egy különböző nyúl és egy-egy különböző vadkacsa kerületet, és minden kijelölt párnak legyen közös parcellája, ha $G$-ben létezik **teljes párosítás**.

Ellenőrizzük a **Frobenius-tétel** (a teljes párosításokra vonatkozó **Hall-tétel**) feltételeit:
1. $|A| = |B| = 10$.
2. **Hall-feltétel:** Legyen $X \subseteq A$ tetszőleges részhalmaz, mérete legyen $|X| = m$ ($0 \le m \le 10$), és jelölje $N(X) \subseteq B$ az $X$ szomszédainak halmazát $G$-ben (vagyis azon vadkacsa kerületeket, amelyek metszenek legalább egy $X$-beli nyúl kerületet).
   - Mivel a nyúl kerületek páronként diszjunktak és mindegyik $10$ parcellából áll, az $X$-beli kerületek uniójában, $\bigcup_{R \in X} R$-ben pontosan **$10m$** parcella található.
   - E $10m$ parcella mindegyike tartozik valamelyik vadkacsa kerülethez is; ha egy $p \in R$ ($R \in X$) parcella a $D \in B$ vadkacsa kerületben van, akkor $p \in R \cap D \ne \emptyset$, tehát $D \in N(X)$. Így
     $$\bigcup_{R \in X} R \subseteq \bigcup_{D \in N(X)} D.$$
   - Mivel a vadkacsa kerületek is páronként diszjunktak és egyenként $10$ parcellásak, a jobb oldalon legfeljebb $10|N(X)|$ parcella van. Összevetve:
     $$10m = \left|\bigcup_{R \in X} R\right| \le \left|\bigcup_{D \in N(X)} D\right| = 10|N(X)| \implies |N(X)| \ge m = |X|.$$

A Hall-feltétel tehát minden $X \subseteq A$-ra teljesül, így a **Frobenius-tétel** szerint $G$-ben létezik teljes párosítás. Ha a párosítás $10$ éléhez tartozó $(R_i, D_j)$ kerületpárokat kiosztjuk a $10$ kutya között, minden kutya az $R_i \cap D_j \ne \emptyset$ metszet valamely parcellájára állíthatja az ólját. $\blacksquare$

::: elmelet
**Elméleti háttér — a multigráfos nézőpont és Kőnig tétele.** Ha az $A$ és $B$ osztályok között **minden egyes parcella** helyett egy-egy élt húzunk (az őt tartalmazó nyúl és vadkacsa kerület közé), egy $100$ élű, **$10$-reguláris páros multigráfot** kapunk (mert minden kerület $10$ parcellás). Egy $r$-reguláris ($r \ge 1$) páros multigráfban is mindig teljesül a Hall-feltétel ($r|X| = e(X, N(X)) \le r|N(X)| \implies |N(X)| \ge |X|$), sőt Kőnig élszínezési tétele alapján az élek $10$ darab diszjunkt teljes párosításra oszthatók — vagyis ha $10$ egymást követő napon akarnának új területpárokat kiosztani úgy, hogy minden parcellát pontosan egyszer használjanak, az is lehetséges volna!
:::

---

## 7. feladat

Egy társaságban mindenki 4 másik embert ismer (az ismeretség kölcsönös). Bizonyítsd be, hogy leültethetők néhány körasztal köré úgy, hogy mindenki ismerje mindkét szomszédját (minden asztal körül legalább három ember üljön)!

**Megoldás.**

Tekintsük az ismeretségi gráfot, $G$-t: ez egy véges, egyszerű, **$4$-reguláris** gráf. A feladat feltétele azt jelenti, hogy létezik $G$-ben egy olyan feszítő részgráf $H$, amelynek minden csúcsa $2$-edfokú (egy ún. **$2$-faktor**), hiszen egy véges, egyszerű, $2$-reguláris gráf minden összefüggő komponense egy legalább $3$ hosszú kör — ezek mentén ültetjük le a társaságot az egyes körasztalok köré.

*1. bizonyítás (Petersen $2$-faktor-tétele, csúcsszétvágással).*

1. **Euler-körséta és irányítás.** Mivel $G$ minden csúcsának foka $4$, vagyis **páros**, ezért $G$ minden összefüggő komponensében létezik zárt Euler-séta. Válasszunk minden komponensben egyet, és irányítsuk meg $G$ éleit a séta bejárási irányának megfelelően. Mivel a zárt Euler-séta minden $v$ csúcsba pontosan annyiszor lép be, ahányszor kilép onnan, és $v$ összes $4$ élén egyszer halad át, az irányított gráfban minden $v \in V(G)$ csúcsra
   $$d^+(v) = d^-(v) = 2.$$
2. **Páros gráf készítése.** Készítsünk egy $B$ páros gráfot, amelynek két csúcsosztálya $V^+ = \{v^+ : v \in V(G)\}$ és $V^- = \{v^- : v \in V(G)\}$. Minden irányított $u \to v$ élhez vegyünk fel egy $\{u^+, v^-\}$ élt $B$-ben. Ekkor $B$ egy **$2$-reguláris egyszerű páros gráf** (egyszerű, mert $G$ is egyszerű, így minden $\{u, v\}$ él csak egyetlen irányban szerepelt az irányítás után).
3. **Teljes párosítás és visszaalakítás.** A reguláris páros gráfokra vonatkozó tétel (Frobenius-tétel) szerint minden $r$-reguláris ($r \ge 1$) páros gráfban létezik **teljes párosítás** $M$. Húzzuk össze újra a $v^+$ és $v^-$ csúcsokat $v$-vé, és tartsuk meg $G$-ben az $M$ éleinek megfelelő éleket; jelölje ezt a feszítő részgráfot $H$.
   - Minden $v \in V(G)$ csúcsból pontosan egy $M$-beli él indul ki ($v^+$ párja) és pontosan egy $M$-beli él érkezik bele ($v^-$ párja), tehát $\deg_H(v) = 2$.
   - Nem keletkezhet kétszeres él (vagy $2$-hosszú kör): mivel $G$ egyszerű, az $\{u, v\}$ élnek csak egyetlen iránya létezik az irányítás után, így $\{u^+, v^-\}$ és $\{v^+, u^-\}$ közül legfeljebb az egyik szerepelhet $B$-ben.
4. **Körökre bontás.** Így $H$ egy véges, egyszerű, $2$-reguláris gráf, amely tehát diszjunkt, legalább $3$ csúcsú körök uniója. Minden kört egy-egy körasztal köré ültetve mindenki ismeri mindkét szomszédját, és minden asztalnál legalább $3$-an ülnek. $\blacksquare$

*2. bizonyítás (közvetlenül, a zárt Euler-séta éleinek váltakozó színezésével).*

Mivel $G$ $4$-reguláris, minden $C$ összefüggő komponensében a csúcsszám $n_C$-re a kézfogási lemma alapján
$$2|E(C)| = 4n_C \implies |E(C)| = 2n_C,$$
ami **páros szám**. Mivel $C$ minden foka páros ($4$), létezik benne $e_1, e_2, \dots, e_{2n_C}$ zárt Euler-séta. Színezzük a páratlan indexű éleket ($e_1, e_3, \dots, e_{2n_C-1}$) **pirosra**, a páros indexűeket ($e_2, e_4, \dots, e_{2n_C}$) **kékre**.

Mivel $2n_C$ páros, a séta záródásánál ($e_{2n_C}$ után $e_1$) is különböző színű élek találkoznak: bármely csúcson áthaladva a séta egy bizonyos színű élen érkezik és a másik színű élen távozik. Mivel minden $v \in V(C)$ foka $4$, a séta pontosan kétszer halad át $v$-n, minden áthaladásnál $1$ piros és $1$ kék élt érintve — így összességében minden $v$ csúcsra pontosan **$2$ piros** és **$2$ kék** él illeszkedik. A piros élek tehát minden komponensben (így az egész $G$-ben is) egy egyszerű, $2$-reguláris feszítő részgráfot alkotnak, amely diszjunkt, legalább $3$ hosszú körökre bomlik szét. $\blacksquare$

::: elmelet
**Elméleti háttér — a két bizonyítás hatóköre.** A 2. bizonyítás azért működik ilyen elemi módon $4$-reguláris gráfra, mert minden komponens élszáma $2n_C$ (mindig páros!), és minden csúcs foka kettéosztva éppen $2$-t ad ($4 / 2 = 2$). Ha azonban mindenki $6$ másik embert ismerne, a 2. bizonyítás már nem alkalmazható (az élszám $3n_C$ páratlan is lehet, felezve pedig $3$-reguláris részgráfot adna, nem $2$-regulárist), míg az 1. bizonyítás (Petersen $2$-faktor-tétele) tetszőleges $2k$-reguláris gráfra ($k \ge 1$) változatlanul működik!
:::
