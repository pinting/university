# Kombinatorika 1 – Gyakorló feladatok (2. ZH előtt) – megoldások

### Kombinatorika 1 normál · 2026.

Alapfogalmak és tételek a feladatsorhoz:

- **Cayley tétele és komponensek összekötése fává.** Egy $k$ csúcsú címkézett teljes gráf feszítőfáinak száma $k^{k-2}$. Ha $k$ diszjunkt komponenst ($m$-csúcsú fákat) kötünk össze egyetlen fává úgy, hogy a csúcsokon fokszámkorlát van (pl. minden csúcsra legfeljebb egy új él illeszkedhet), akkor a „szuperfa” $d_1, \dots, d_k$ fokszámaiból minden komponensben $d_i$ különböző végpontot kell kijelölnünk.
- **Euler-féle poliédertétel és konvex poliéderek.** Egy konvex poliéder csúcs-él gráfa $3$-szorosan összefüggő egyszerű síkgráf, így teljesül rá az $n - e + t = 2$ egyenlet, valamint a kézfogási lemma a lapokra ($2e = \sum f_i$) és a csúcsokra ($2e = \sum \deg(v)$).
- **Duális gráf és síkgráfok színezése.** Egy felosztás tartományainak duális gráfjában akkor szerepel él, ha két tartománynak közös határéle van; külső tartomány nélkül a konvex sokszög nem metsző átlói által adott felosztás belső duálisa fa, tehát $2$-színezhető.
- **Petersen $2$-faktor-tétele és Euler-séták.** Minden páros fokszámú reguláris gráf felbontható élidegen $2$-reguláris feszítő részgráfokra ($2$-faktorokra, azaz körök diszjunkt uniójára). Általában egy $2k$ ($k \ge 1$) páratlan fokú csúccsal rendelkező összefüggő gráf minimálisan $k$ élidegen nyílt vonallal rajzolható le ($k - 1$ ceruzafelemeléssel).
- **Szorzatszínezés és erdőbontás.** Ha egy egyszerű gráf élhalmaza két erdőre bontható, akkor kromatikus száma legfeljebb $2 \cdot 2 = 4$.

---

## 1. feladat

Adott négy, páronként diszjunkt csúcshalmazú fa, egyenként öt címkézett csúccsal. Hányféleképpen egészíthető ki az egyesítésük egyetlen fává úgy, hogy minden csúcsra legfeljebb egy új él illeszkedjen?

**Megoldás.**

**$150\,000$ féleképpen.**

A négy fa egyesítése egy $20$ csúcsú, $4$ komponensű erdő ($4 \cdot 4 = 16$ éllel). Ahhoz, hogy ebből egyetlen ($20$ csúcsú, $19$ élű) fát kapjunk, pontosan $3$ új élt kell behúznunk úgy, hogy ha a négy komponensét ($T_1, T_2, T_3, T_4$) egy-egy „szupercsúccsá” húzzuk össze, a kapott $4$ csúcsú gráf feszítőfa legyen (ellenkező esetben a feszített gráf vagy nem lenne összefüggő, vagy kört tartalmazna).

Egy $4$ címkézett csúcson ($T_1, T_2, T_3, T_4$) értelmezett fa kétféle típusú lehet (Cayley tétele szerint összesen $4^2 = 16$ darab van belőlük):

1. **Csillag ($K_{1,3}$):** A középponti komponenst $4$-féleképpen választhatjuk ki (a csúcsok fokszámai $3, 1, 1, 1$).
   - A középponti komponensben $3$ új él fut ki a másik $3$ komponensbe. Mivel minden csúcsra legfeljebb egy új él illeszkedhet, e három élnek a középponti fa $3$ **különböző** csúcsából kell indulnia; ezt az $5$ csúcsból (rendre az adott három levélkomponenshez rendelve) $5 \cdot 4 \cdot 3 = 60$-féleképpen választhatjuk meg.
   - A három levélkomponens mindegyikében egy-egy csúcsot kell választanunk az új él végpontjául, erre $5 \cdot 5 \cdot 5 = 5^3 = 125$ lehetőség van.
   - Így a csillag típusú kiegészítések száma: $4 \cdot 60 \cdot 125 = 30\,000$.

2. **Út ($P_4$):** Négy címkézett csúcson $\frac{4!}{2} = 12$-féle irányítatlan út létezik (a fokszámok $1, 2, 2, 1$). Rögzítsünk egy ilyen $T_a - T_b - T_c - T_d$ utat.
   - A két szélső ($1$-es fokú) komponensben egy-egy csúcsot kell választani ($5 \cdot 5 = 25$ lehetőség).
   - A két belső ($2$-es fokú) komponens mindegyikében $2$ **különböző** csúcsra van szükség: egyik a bal, másik a jobb szomszédos komponens felé futó új él végpontja, ez komponensenként $5 \cdot 4 = 20$ választás.
   - Így az út típusú kiegészítések száma: $12 \cdot 5^2 \cdot 20^2 = 12 \cdot 25 \cdot 400 = 120\,000$.

A két eset diszjunkt, és minden jó élhármas pontosan egyszer szerepel bennük, tehát az összes lehetőség száma:
$$30\,000 + 120\,000 = \mathbf{150\,000}. \qquad \blacksquare$$

::: elmelet
**Elméleti háttér — komponensek összekötése fává fokszámkorláttal.** Ha $k$ darab $m$-csúcsú címkézett fát szeretnénk $k - 1$ új éllel egyetlen fává kiegészíteni, az új élek komponensek közötti szerkezete egy $S$ címkézett fa a $\{1, \dots, k\}$ halmazon. Ha az $S$-beli fokszámok $d_1, \dots, d_k$, akkor korlátozás nélkül az összekötések száma $\prod_{i=1}^k m^{d_i}$ (ez adja a 4. feladatsor 71. feladatában a $16 \cdot 5^6 = 250\,000$ eredményt). Ha azonban minden eredeti csúcs legfeljebb egy új élben vehet részt, akkor minden komponensben $d_i$ **különböző** csúcsot kell választani a $d_i$ kifutó élhez, ami $\prod_{i=1}^k \frac{m!}{(m - d_i)!}$ választást jelent. Speciálisan $k = 4$-re a $4^2 = 16$ fa a Prüfer-kódja szerint oszlik két osztályra: a $4$ egyforma elemű kód ($11, 22, 33, 44$) a $4$ csillag, a $12$ különböző elemű kód a $12$ út.
:::

---

## 2. feladat

Milyen $n$-re létezik olyan $n$ csúcsú konvex poliéder, amelyben minden lapnak legalább $6$ éle van, és a poliéder éleinek száma legalább $\frac{3}{2}n$?

**Megoldás.**

**Egyetlen $n$-re sem létezik ilyen konvex poliéder.**

Legyen a konvex poliéder csúcsainak száma $n$, éleinek száma $e$, lapjainak száma $t$. Egy konvex poliéder csúcshálója összefüggő (sőt $3$-szorosan összefüggő egyszerű) síkgráf, így teljesül rá az Euler-féle poliédertétel:
$$n - e + t = 2.$$

Mivel minden él pontosan két lap határán fekszik, és minden lap határán legalább $6$ él van, a $( \text{lap}, \text{él} )$ illeszkedések kettős leszámlálásával:
$$6t \le 2e \implies t \le \frac{e}{3}.$$
Ezt az Euler-formulába helyettesítve:
$$2 = n - e + t \le n - e + \frac{e}{3} = n - \frac{2}{3}e \implies \frac{2}{3}e \le n - 2 \implies e \le \frac{3}{2}n - 3.$$

Ez azonban ellentmond a feladat $e \ge \frac{3}{2}n$ feltételének (hiszen $\frac{3}{2}n - 3 < \frac{3}{2}n$). Tehát egyetlen $n$ értékre sem létezik a feltételeknek megfelelő konvex poliéder. $\blacksquare$

::: elmelet
**Elméleti háttér — az Euler-formula és a lapok/csúcsok élszáma.** Egy konvex poliéderben minden csúcs foka legalább $3$, ezért a kézfogási lemma alapján $2e \ge 3n \implies e \ge \frac{3}{2}n$ **mindig** automatikusan teljesül! A feladat tehát valójában azt bizonyítja, hogy *egyetlen konvex poliéderben sem lehet minden lapnak legalább $6$ éle* — mindig kell lennie háromszög-, négyszög- vagy ötszöglapnak (ahogy a futball-labdán, azaz a csonkolt ikozaéderen is kellenek az ötszögek a hatszögek mellé).
:::

---

## 3. feladat

Egy konvex sokszöget egymást a belsejükben nem metsző átlókkal részekre osztottunk. Ki tudod-e színezni a részeket két színnel úgy, hogy a közös oldalú részek különböző színűek legyenek?

**Megoldás.**

**Igen, mindig kiszínezhető.**

*1. bizonyítás (a duális gráffal).* Tekintsük a felosztás belső tartományainak (részeinek) **duális gráfját** $G^*$-ot: minden részhez rendeljünk egy csúcsot, és két csúcsot pontosan akkor kössünk össze éllel, ha a két megfelelő résznek közös oldala (közös átlója) van.

Belátjuk, hogy $G^*$ **fa** (speciálisan páros gráf, tehát $2$-színezhető). Indukcióval az átlók $m$ számára:
- Ha $m = 0$, akkor $1$ rész van és $0$ él, ami fa.
- Ha $m \ge 1$, válasszunk ki egy $d$ átlót. Mivel az átlók a belsejükben nem metszik egymást, $d$ a konvex sokszöget két kisebb konvex sokszögre ($P_1$-re és $P_2$-re) vágja szét úgy, hogy minden további átló teljes egészében vagy $P_1$-ben, vagy $P_2$-ben halad. Az indukciós feltevés szerint $P_1$ és $P_2$ duális gráfja egy-egy fa, a $d$ átló pedig pontosan egy új éllel (a $d$ két oldalán fekvő két részt összekötő éllel) köti össze ezt a két fát — így az egyesített $G^*$ gráf is fa.

Mivel minden fa páros gráf, $\chi(G^*) \le 2$, tehát a részek mindig kiszínezhetők két színnel úgy, hogy a közös oldalúak különböző színűek legyenek. $\blacksquare$

*2. bizonyítás (közvetlenül indukcióval).* A fenti gondolatmenettel egyetlen $d$ átló mentén kettévágjuk a sokszöget $P_1$-re és $P_2$-re. Indukcióval mindkettő jó $2$-színezhető (például pirosra és kékre). Ha a $d$ átló két oldalán lévő két rész azonos színű lett, akkor $P_2$ minden részén cseréljük fel a két színt; mivel $P_1$ és $P_2$ között csak a $d$ átlón át van szomszédság, ez érvényes $2$-színezést ad az egész sokszögre. $\blacksquare$

::: elmelet
**Elméleti háttér — belső átlók és külsíkgráfok duálisa.** Egy konvex sokszög egymást nem metsző átlóival kapott felosztása egy ún. **külsíkgráf** (outerplanar graph), amelynek minden csúcsa a külső tartomány határán fekszik. Az ilyen felosztások belső tartományainak duális gráfja (a külső tartomány elhagyásával) mindig **fa**, mert minden belső átló elvágja a sokszöget, így a duális megfelelője híd. Általános síkbarajzolásnál a belső duális tartalmazhat kört is (ha egy csúcs a felosztás belsejébe esik); itt azért nem fordul elő ilyen, mert az átlók nem metszik egymást a belsejükben, így nincs belső metszéspont.
:::

---

## 4. feladat

Egy társaságban mindenki $4$ másik embert ismer (az ismeretség kölcsönös). Bizonyítsd be, hogy leültethetők néhány körasztal köré úgy, hogy mindenki ismerje mindkét szomszédját (minden asztal körül legalább három ember üljön)! Igaz-e ugyanez az állítás, ha mindenki $6$ másik embert ismer?

**Megoldás.**

**Mindkét esetben igaz ($4$ és $6$ ismerős esetén is).**

Tekintsük az ismeretségi gráfot, $G$-t: ez egy véges, egyszerű, $2k$-reguláris gráf (az első kérdésben $k = 2$, a másodikban $k = 3$). Azt kell belátnunk, hogy $G$-ben létezik olyan feszítő részgráf, amelynek minden csúcsa $2$-edfokú (egy ún. **$2$-faktor**), hiszen egy véges, egyszerű, $2$-reguláris gráf minden összefüggő komponense egy legalább három hosszú kör — ezek mentén ültetjük le a társaságot az egyes körasztalok köré.

A bizonyítás mindkét esetre egységesen ($k \ge 1$, speciálisan $k = 2$-re és $k = 3$-ra is) működik (Petersen $2$-faktor-tétele):

1. **Euler-körséta és irányítás.** Mivel $G$ minden csúcsának foka $2k$, vagyis **páros**, ezért $G$ minden összefüggő komponensében létezik zárt Euler-séta. Válasszunk minden komponensben egyet, és irányítsuk meg $G$ éleit a séta bejárási irányának megfelelően. Mivel a zárt Euler-séta minden $v$ csúcsba pontosan annyiszor lép be, ahányszor kilép onnan, és $v$ összes $2k$ élén egyszer halad át, az irányított gráfban minden $v \in V(G)$ csúcsra
   $$d^+(v) = d^-(v) = k.$$
2. **Páros gráf készítése csúcsszétvágással.** Készítsünk egy $B$ páros gráfot, amelynek két csúcsosztálya $V^+ = \{v^+ : v \in V(G)\}$ és $V^- = \{v^- : v \in V(G)\}$. Minden irányított $u \to v$ élhez vegyünk fel egy $\{u^+, v^-\}$ élt $B$-ben. Ekkor $B$ egy **$k$-reguláris egyszerű páros gráf** (egyszerű, mert $G$ egyszerű volt, így az $uv$ él csak egyetlen irányban szerepelt az Euler-sétában).
3. **Teljes párosítás és visszaalakítás.** A reguláris páros gráfokról tanult tétel szerint minden $k$-reguláris ($k \ge 1$) páros gráfban létezik **teljes párosítás** $M$. Húzzuk össze újra a $v^+$ és $v^-$ csúcsokat $v$-vé, és tartsuk meg $G$-ben az $M$ éleinek megfelelő éleket; jelölje ezt a feszítő részgráfot $H$.
   - Minden $v \in V(G)$ csúcsból pontosan egy $M$-beli él indul ki ($v^+$ párja) és pontosan egy $M$-beli él érkezik bele ($v^-$ párja), tehát $\deg_H(v) = 2$.
   - Nem keletkezhet $2$-hosszú kör ($u \to v$ és $v \to u$ egyszerre): mivel $G$ egyszerű, az $\{u, v\}$ élnek csak egyetlen iránya létezik az irányítás után, így $\{u^+, v^-\}$ és $\{v^+, u^-\}$ közül legfeljebb az egyik szerepelhet $B$-ben (és hurokél sincs, mert $G$ hurokélmentes).
4. **Körökre bontás.** Így $H$ egy véges, egyszerű, $2$-reguláris gráf, amely tehát diszjunkt, legalább $3$ csúcsú körök uniója. Minden kört egy-egy körasztal köré ültetve mindenki mindkét szomszédját ismeri, és minden asztalnál legalább $3$-an ülnek. $\blacksquare$

::: elmelet
**Elméleti háttér — Petersen $2$-faktor-tétele.** Julius Petersen (1891) híres tétele szerint minden páros fokszámú ($2k$-reguláris, $k \ge 1$) gráf felbontható élidegen $2$-faktorokra (vagyis $k$ darab feszítő, $2$-reguláris részgráf uniójára). Valóban: a fenti bizonyításban a $k$-reguláris $B$ páros gráf élei Kőnig tétele ($\chi'(B) = \Delta(B) = k$) alapján $k$ darab diszjunkt teljes párosításra oszthatók ($M_1, \dots, M_k$), amelyek visszavetítve $k$ darab éldiszjunkt körasztal-rendszert adnak! Páratlan regularitás esetén (pl. $3$-reguláris gráfokban) már nem garantált $2$-faktor létezése, ha a gráfban van híd (bár hídmentes $3$-reguláris gráfokban Petersen tétele szintén garantálja).
:::

---

## 5. feladat

Legalább hányszor kell felemelni a ceruzát a $K_{29,60}$ teljes páros gráf lerajzolása közben? (Egy megrajzolt vonalat keresztezhetünk, de nem haladhatunk rajta.)

**Megoldás.**

**Legalább $29$-szer kell felemelni a ceruzát.**

A $K_{29,60}$ gráf két csúcsosztályában $29$, illetve $60$ csúcs van:
- A $29$-es osztály csúcsainak foka $60$ (**páros**).
- A $60$-as osztály csúcsainak foka $29$ (**páratlan**).

Összesen tehát pontosan $60$ darab páratlan fokú csúcs van a gráfban (és nincs izolált csúcs, a gráf összefüggő).

1. **Alsó becslés ($\ge 29$ felemelés):** A feltétel szerint egyetlen élen sem haladhatunk át kétszer, így minden ceruzafelemelés nélküli szakasz a gráf egy **vonala** (élismétlés nélküli sétája). Ha a ceruzát $m$-szer emeljük fel rajzolás közben, akkor $m + 1$ darab élidegen vonallal fedjük le $K_{29,60}$ összes élét. Egyetlen vonalon belül bármely belső áthaladáskor két különböző él csatlakozik az adott csúcshoz, így egy csúcs fokszámához egy vonal csak akkor járul hozzá páratlan számmal, ha a csúcs a vonal kezdő- vagy végpontja (és nem zárt a vonal). Egy vonal tehát legfeljebb $2$ páratlan fokú csúcs fokparitását teheti páratlanná. Mivel $60$ páratlan fokú csúcs van, legalább $\frac{60}{2} = 30$ vonalra van szükség, vagyis $m + 1 \ge 30 \implies m \ge 29$.
2. **Megvalósíthatóság ($29$ felemeléssel):** Párosítsuk össze a $60$ páratlan fokú csúcsot $30$ diszjunkt párba, és képzeletben kössük össze mindegyik párt egy-egy új, „fiktív” éllel. Az így kapott gráf összefüggő, és minden csúcsának foka páros ($60$, illetve $30$), ezért Euler tétele szerint van benne **zárt Euler-séta**. Ebből a körsétából elhagyva a $30$ fiktív élt, a megmaradó $30$ élidegen vonal pontosan lefedi $K_{29,60}$ összes élét. Ezeket egymás után lerajzolva pontosan $30 - 1 = 29$-szer kell felemelnünk a ceruzát. $\blacksquare$

::: elmelet
**Elméleti háttér — élek lefedése minimális számú vonallal.** Egy izolált csúcsok nélküli összefüggő gráf, amelyben $2k$ ($k \ge 1$) páratlan fokú csúcs van, minimálisan $k$ darab élidegen nyílt vonallal fedhető le — ehhez a rajzolás közben minimálisan **$k - 1$** ceruzafelemelés szükséges. (Ha $k = 0$, azaz minden fokszám páros, $1$ zárt Euler-vonal elég, $0$ felemeléssel; $k = 1$, azaz $2$ páratlan fokú csúcs esetén $1$ nyílt Euler-vonal elég, szintén $0$ felemeléssel.)
:::

---

## 6. feladat

Egy egyszerű gráf minden élét pirosra vagy kékre színeztük úgy, hogy nincs egyszínű kör. Bizonyítsuk be, hogy a gráf csúcsai négy színnel jól színezhetők (vagyis úgy, hogy azonos színű csúcsok között nem fut él).

**Megoldás.**

Jelölje $G = (V, E)$ a gráfot, $E_P$ a piros, $E_K$ a kék élek halmazát ($E = E_P \cup E_K$). Tekintsük külön a csak piros élekből álló $G_P = (V, E_P)$ és a csak kék élekből álló $G_K = (V, E_K)$ feszítő részgráfokat.

Mivel $G$-ben nincs egyszínű kör, sem $G_P$, sem $G_K$ nem tartalmaz kört — vagyis **mindkettő erdő** (körmentes gráf). Minden erdő páros gráf (nincs benne páratlan kör; vagy közvetlenül: minden fa komponensében egy gyökértől mért távolság paritása jó $2$-színezést ad), tehát mind $G_P$, mind $G_K$ jól színezhető $2$ színnel:
- Legyen $c_P : V \to \{0, 1\}$ egy jó csúcsszínezése $G_P$-nek.
- Legyen $c_K : V \to \{0, 1\}$ egy jó csúcsszínezése $G_K$-nak.

Definiáljuk $G$ csúcsain a $c : V \to \{0, 1\} \times \{0, 1\}$ színezést a két szín párba állításával:
$$c(v) = \big(c_P(v),\, c_K(v)\big).$$
Ennek a színezésnek legfeljebb $2 \cdot 2 = 4$ különböző színe van: $(0,0)$, $(0,1)$, $(1,0)$ és $(1,1)$.

Ellenőrizzük, hogy $c$ jó színezése $G$-nek: legyen $uv \in E(G)$ tetszőleges él.
- Ha $uv$ piros ($uv \in E_P$), akkor $c_P(u) \neq c_P(v)$, így $c(u) \neq c(v)$.
- Ha $uv$ kék ($uv \in E_K$), akkor $c_K(u) \neq c_K(v)$, így $c(u) \neq c(v)$.

Tehát $G$ egyetlen élének két végpontja sem kapja ugyanazt a színt, vagyis $G$ jól színezhető négy színnel ($\chi(G) \le 4$). $\blacksquare$

::: elmelet
**Elméleti háttér — szorzatszínezés és degeneráltság.** A bizonyítás a színezések szorzatának módszerét használja: ha egy gráf élhalmaza felbontható $G_1$ és $G_2$ részgráfokra, akkor $\chi(G) \le \chi(G_1)\cdot\chi(G_2)$. Egy másik, szintén elegáns bizonyítás a **degeneráltságon** alapul: $G$ minden nemüres $H$ feszített részgráfjában a piros és a kék részgráf is erdő, így $|E(H)| \le (|V(H)| - 1) + (|V(H)| - 1) = 2|V(H)| - 2$. A kézfogási lemma szerint $H$-ban a fokszámok átlaga $\frac{2|E(H)|}{|V(H)|} \le 4 - \frac{4}{|V(H)|} < 4$, tehát van legfeljebb $3$-adfokú csúcsa. Indukcióval (a legfeljebb $3$-adfokú csúcs levágásával, majd mohó visszaszínezéssel) azonnal adódik $\chi(G) \le 4$. (Érdemes megjegyezni, hogy $K_4$ színezhető két színnel egyszínű kör nélkül — pl. egy $P_4$ piros, a komplementere $P_4$ kék —, $K_5$-ben viszont $10$ él van, míg két erdőnek legfeljebb $4 + 4 = 8$ éle lehet, így $K_5$ nem bontható fel két erdőre.)
:::
