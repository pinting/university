# Kombinatorika 1 – 8. feladatsor

### Kombinatorika 1 normál · 2026.

## 127. feladat

Legyen a $G$ gráf csúcshalmaza $\{1, 2, \dots, 88\}$. Az $i$ és $j$ csúcsok pontosan akkor szomszédosak, ha $0 < |i - j| \le 2$. Határozd meg a $\chi(G)$, $\chi'(G)$, $\omega(G)$, $\nu(G)$, $\tau(G)$, $\varrho(G)$ és $\alpha(G)$ gráfparaméterek értékét. Indokolj!

## 128. feladat

Határozd meg az $\alpha(\overline{C_n})$, $\nu(\overline{C_n})$, $\tau(\overline{C_n})$, $\varrho(\overline{C_n})$ értékeket. Itt $\overline{C_n}$ az $n$ hosszúságú kör komplementerét jelöli.

## 129. feladat

Döntsd el minden állításról, hogy az izolált csúcs nélküli egyszerű gráfok mindegyikére (M), csak némelyikére (N), vagy egyikére sem (S) igaz. Bizonyíts, vagy adj példát és ellenpéldát.

| Állítás | | Állítás | |
| :--- | :---: | :--- | :---: |
| $|V(G)| = 20, \ \nu(G) = 12$ | M \quad N \quad S | $\alpha(G) \ge \nu(G)$ | M \quad N \quad S |
| $G \text{ páros} \Rightarrow \alpha(G) \ge \Delta(G)$ | M \quad N \quad S | $\varrho(G) \ge \alpha(G)$ | M \quad N \quad S |
| $\alpha(G) \ge 2$ | M \quad N \quad S | $\nu(G) = \tau(G)$ | M \quad N \quad S |
| $\varrho(G) \ge \tau(G)$ | M \quad N \quad S | $G \text{ fa} \Rightarrow \nu(G) = 1$ | M \quad N \quad S |

## 130. feladat

Bizonyítsuk be, hogy tetszőleges egyszerű gráfra fennáll a $|V(G)| \le \chi(G) \cdot \alpha(G)$ egyenlőtlenség!

## 131. feladat

Bizonyítsuk be, hogy ha $G$-ben nincs izolált csúcs, akkor $|V(G)| \le (\Delta(G) + 1)\tau(G)$.

## 132. feladat

A független élhalmazt *párosításnak* is nevezzük. Egy $P$ párosítás *fed* egy $X$ csúcshalmazt, ha minden $X$-beli csúcsra illeszkedik $P$-beli él. A párosítás *teljes*, ha az egész csúcshalmazt fedi. Van-e teljes párosítás az alábbi gráfokban?

a) $K_n$, \qquad b) $C_n$, \qquad c) $K_{m,n}$, \qquad d) Petersen-gráf.

Itt $K_{m,n}$ az $m$ és $n$ osztályméretű teljes páros gráfot jelöli.

## 133. feladat

Egy munkahelyen 8 állásra hatan jelentkeztek. A táblázat mutatja, melyik jelentkező mely állásokra jöhet szóba. Ha minden állásra legfeljebb egy ember kell, maximum hányat tudnak hatuk közül foglalkoztatni?

| Jelentkező | A | B | C | D | E | F |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Állások sorszáma | $1, 2, 3, 4, 5, 6$ | $2, 5, 8$ | $2, 5$ | $2, 8$ | $2, 8$ | $1, 2, 3, 4, 7$ |

## 134. feladat

Mutasd meg, hogy egy izolált csúcsot nem tartalmazó, $\mathcal{A}, \mathcal{B}$ osztályú páros gráfban van $\mathcal{A}$-t fedő párosítás, ha az alábbi feltételek egyike teljesül.

a) $G$ egyszerű, és az $\mathcal{A}$-beli csúcsok fokai mind különbözők.

b) $d(a) = r$ minden $a \in \mathcal{A}$ és $d(b) = s$ minden $b \in \mathcal{B}$ esetén, továbbá $r \ge s$.

c) $d(a) \ge d(b)$ minden $a \in \mathcal{A}$ és $b \in \mathcal{B}$ esetén.

Milyen tulajdonság adódik a fentiekből egy reguláris páros gráfra?

## 135. feladat

a) Legyen $G$ tetszőleges páros gráf. Mutasd meg, hogy $G$-hez hozzáadhatunk csúcsokat és éleket úgy, hogy a kapott gráf páros maradjon, és minden csúcs foka $\Delta(G)$ legyen!

b) Egy páros gráfban minden csúcs foka legfeljebb $\Delta$. Bizonyítsd be, hogy az élek $\Delta$ színnel színezhetők. (Többszörös élek is lehetnek.)

## 136. feladat

Egy $G = (S, T, E)$ páros gráfban az $X \subseteq S$ és az $Y \subseteq T$ halmaz külön-külön fedhető egy párosítással. Bizonyítsuk be, hogy ekkor $X \cup Y$ is fedhető egy párosítással. (A párosítás tetszőleges méretű lehet.)

## 137. feladat

Lehet-e teljes párosítás a $G$ gráfban, ha van benne

a) olyan csúcs, amelyet törölve három, egyenként háromcsúcsú komponenst kapunk?

b) olyan csúcs, amelyet törölve három, egyenként 42 csúcsú komponenst kapunk?

c) olyan csúcs, amelyet törölve egy két-, egy három- és egy négycsúcsú komponens keletkezik?

d) két csúcs, amelyek törlése után a komponensek mérete 3, 5, 8 és 11?

Milyen általános megfigyelést tudsz ezek alapján tenni?

## 138. feladat

Mutasd meg, hogy egy 3-reguláris, Hamilton-kört tartalmazó egyszerű gráf élhalmaza előáll három diszjunkt teljes párosítás uniójaként!

## 139. feladat

Legyen $G = (V, E)$ tetszőleges gráf, $P$ pedig egy párosítás $G$-ben. Mutasd meg, hogy ha van $P$-nél nagyobb párosítás, akkor van javító út $P$-re nézve.

## 140. feladat

Vegyük $K_3$-at. Bármely csúcsát elhagyva két szomszédos csúcs marad, így nem keletkezik páratlan komponens. Bármely két csúcsát elhagyva csak egy csúcs marad. Így Tutte tétele szerint van $K_3$-ban teljes párosítás. Hol a hiba ebben az okoskodásban?

## 141. feladat

*(Deficites Tutte-tétel.)* Tegyük föl, hogy a $G = (V, E)$ gráfból tetszőleges $X$ csúcshalmazt törölve legfeljebb $|X| + d$ páratlan csúcsszámú komponens keletkezik. Igazold, hogy ekkor van $G$-ben olyan párosítás, amely legfeljebb $d$ csúcsot nem fed.

## 142. feladat

Egy $15 \times 15$-ös mátrix minden sorában és oszlopában nyolc 1-es és hét 0 szerepel.

a) Bizonyítsuk be, hogy van a determinánsának nemnulla kifejtési tagja.

b) Mutasd meg, hogy a mátrix felbontható permutációmátrixok összegére. (A permutációmátrix minden sorában és oszlopában pontosan egy 1-es van, a többi elem 0.)

## 143. feladat

Bizonyítsd be, hogy tetszőleges $n$ csúcsú $G$ egyszerű gráfra

a) $\chi(G) \cdot \chi(\overline{G}) \ge n$, \qquad b) $\chi(G) + \chi(\overline{G}) \le n + 1$.

## 144. feladat (házi feladat)

Egy $G$ gráfból töröltünk 5 csúcsot. A kapott gráf két $K_5$, három $C_4$, egy $K_{2,3}$ és három $C_7$ diszjunkt uniója. Igaz-e, hogy a gráfban van teljes párosítás?

## 145. feladat (házi feladat)

Bizonyítsd be, hogy bármely egyszerű $G$ gráfra teljesülnek az alábbi állítások. A c) részben tegyük fel, hogy $G$-ben nincs izolált csúcs.

a) $\omega(G) = \alpha(\overline{G})$, \qquad b) $\nu(G) \le \tau(G)$, \qquad c) $\alpha(G) \le \varrho(G)$, \qquad d) $\omega(G) \le \chi(G)$.

## 146. feladat (házi feladat)

Mutasd meg, hogy egy $n$ csúcsú $G$ páros gráfban akkor és csak akkor van teljes párosítás, ha $\alpha(G) = n/2$.
