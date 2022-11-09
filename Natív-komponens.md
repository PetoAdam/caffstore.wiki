# Natív komponens

## Natív komponens osztálydiagramja
A natív komponenst C++ nyelven, objektum orientált módon valósítottuk meg. A CAFF fájl különböző részeihez külön osztályokat hoztunk létre, és szétosztottuk közöttük a felelősséget. Mindegyik rész csak a hozzá tartozó adatot kapja meg, és azt parzolja. 

| ![1. ábra: Osztálydiagram](https://user-images.githubusercontent.com/61232439/200903871-a11e64c8-a1fb-46fe-8cf2-d3b5502b8767.jpg) | 
|:--:| 
| 1. ábra: Osztálydiagram |

## CAFF fájl feldolgozása
A CAFF fájl feldolgozása során rengeteg dolgot kell ellenőrizni. Bármilyen nem várt viselkedés, hibás adat, vagy nem teljesülő kényszer esetén *std::runtime_error* kivétel keletkezik, amit a *main* függvény egy try-catch blokkban elkap, és a hibaüzenet kiírását követően -1-es hibakóddal leáll.

A Parser program a futtatáskor két argumentumot vár: 
* a bemeneti CAFF fájl nevét (aminek kiterjesztését ellenőrzi) + elérési útvonalát
* az elkészítendő előnézet nevét
```
$ ./parser 1.caff 1_out
```

Megfelelő számú argumentum esetén a Converter először megpróbálja megnyitni, és egy std::vector<char> típusú változóba beolvasni a fájlt. 

Sikeres beolvasást követően elkezdődik a validálás. A CAFF fájl feldolgozása blokkonként történik. A Converter kiolvassa és törli az első bitet az adatból, és ebből meghatározza a blokk ID-ját. Majd a következő 8 bit alapján kideríti a blokk méretét, és ezeket a biteket is törli az adatból. Ezt követően kivágja az előző lépésben meghatározott méretnek megfelelő részt az adatból, és ezt az ID-val együtt átadja a *Caff* osztály *ParseCaffBlock* függvényének. Ezt addig ismétli, amíg marad adat a beolvasott fájlban. Mivel a specifikáció nem köti ki, a blokkok sorrendjét a Converter nem ellenőrzi a konvertálás során, viszont arra figyel, hogy a Header és Credits blokkokból pontosan egy érkezzen, az Animation blokkból pedig a Header-ben megadott számú legyen a parzolás végére. Emellett minden Animation blokk érkezésénél megvizsgálja, hogy ha már korábban érkezett Header blokk, ami specifikálta az animációs blokkok számát, akkor a beérkezett Animation blokkok mennyisége ezt nem lépi-e túl.

Ha a blokk ID nulla, akkor a fentiektől eltérő forgatókönyv lép érvénybe. Ebben az esetben nem próbálja meg beolvasni a blokk méretét, hanem megnézi, hogy a fájl végéig már csak 0 karakterek találhatóak-e. Ha igen, akkor nem keletkezik hiba, mivel a fájl végén előfordulhat tetszőleges számú nulla, viszont más karakter itt már nem szerepelhet. 

A beolvasott blokkok adatát a Caff osztály az ID alapján a megfelelő osztálynak továbbítja, így a mezők validálásáért a CaffHeader, CaffCredits, illetve CaffAnimation osztályok felelősek. A blokkok mezőit, és az ezekhez tartozó kényszereket az alábbi ábra foglalja össze.

| ![2. ábra: CAFF fájl mezői](https://user-images.githubusercontent.com/61232439/200901289-afc35743-8fa6-4fa1-88d4-7806f75a9b3d.jpg) | 
|:--:| 
| 2. ábra: CAFF fájl mezői |

A CaffAnimation blokk CIFF mezőjét a Ciff osztály validálja. Ez a CIFF HEADER-ben található header_size alapján kettéválasztja a CIFF HEADER és a CIFF CONTENT részt, majd ezeket a CiffHeader, illetve CiffContent osztályoknak adja tovább ellenőrzésre.

| ![3. ábra: CIFF fájl mezői](https://user-images.githubusercontent.com/61232439/200901362-4ce6b1e0-cdd1-4a46-9c08-50552439516b.jpg) | 
|:--:| 
| 3. ábra: CIFF fájl mezői |

A parzolás során a beolvasott adatot sehol sem másoljuk le. A különböző osztályok között a szükséges adatot mindig átmozgatjuk, így nagy fájl esetén sem fog óriásira nőni a memóriahasználat.

## Előnézet elkészítése

Az előnézetet gif fájlformátummal jelenítjük meg. Ehhez kívülről beimportált gif létrehozó fájlokat használtunk (gif.h, gif.cpp). A _gifWriter_ függvénnyel végigmegyünk a beolvasott CAFF fájl CIFF-jein, és a fájlokban definiált függvényekkel előállítjuk az adatokból a gifet. 

## Tesztelés

A tesztelést 4 különböző módszerrel végeztük:
 - Unit tesztelés
 - Statikus kódelemzés
 - Fuzzing
 - Valgrind

### Unit tesztelés

A parser ugyan csak egy része a teljes projektnek, ennek ellenére elég nagy ahhoz, hogy indokolt legyen kisebb egységein unit teszteket végezni. 

A unit teszteket az Acutest lightweight könyvtár segítségével készítettük, mely mindössze egy header fájlt használ függőségként. Használata egyszerű, mivel külön fordítani nem kell, ugyanis a teszt környezetet is lefordítja a Makefile a parserrel együtt, futtatni pedig a build_test mappából a
```
$ ./parser
$ ./parser -v
```
parancsokkal lehetséges. A -v segítségével bővebb képet kapunk a tesztek lefolyásával kapcsolatban, míg nélküle egy egyszerűbb összefoglaló jelentést látunk futás után.

A unit tesztek eredménye az alábbi képen látható.

|![4. ábra: Unit Test eredmény](https://user-images.githubusercontent.com/61557670/200931520-8368d7d6-154d-4f98-8aa8-674127b9034f.png)| 
|:--:| 
| 4. ábra: Unit Test eredmény |

### Statikus kódelemzés

Fejlesztéskor elkerülhetetlen, hogy apró hibák keletkezzenek, melyeket emberi szemmel nagyon nehéz észrevenni. Ezek feltárásában segítenek a statikus kódelemzők.

A statikus kódelemzést a Cppcheck segítségével végeztük el, mely körülbelül 20 gyakori hibatípus detektálására képes.

| ![5. ábra: Cppcheck eredmény](https://user-images.githubusercontent.com/61557670/200931194-7204b000-42c8-4121-aabc-3d1ee2e41be3.png) | 
|:--:| 
| 5. ábra: Cppcheck eredmény |

### Fuzzing

A fuzzing vagy fuzz testing egy olyan automatizált szoftvertesztelési technika, amely érvénytelen, váratlan vagy véletlenszerű adatok megadását jelenti számítógépes program bemeneteként, így vizsgálva a szoftver működését. Mi az AFL (American Fuzzy Lop) mellett döntöttünk, amely egy a Google által készített biztonságorientált fuzzer. A fuzzing nem tudott olyan bemenetet előállítani, mely után a parser összeomlott volna.

| ![6. ábra: Fuzzing eredmény](https://user-images.githubusercontent.com/61557670/200931648-680f030c-00a9-49b0-9731-d169920c4cd2.png) | 
|:--:| 
| 6. ábra: Fuzzing eredmény |

### Valgrind

A Valgrind beépülő modulok használatával ellenőrzi a futtatás során történő memóriahasználatot. Monitorozza, hogy hol, mikor, mennyi memóriát foglalunk dinamikusan és hogy ezeket felszabadítjuk-e. A megadott CAFF fájlok parse-olása minden esetben hibátlan eredményt adott.

| ![7. ábra: Valgrind eredmény](https://user-images.githubusercontent.com/61557670/200931746-3db3f3dc-84db-4be7-88d1-4b49a072f006.png) | 
|:--:| 
| 7. ábra: Valgrind eredmény |