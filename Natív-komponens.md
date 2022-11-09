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

Ha a blokk ID nulla, akkor a fentiektől eltérő forgatókönyv lép érvénybe. Ebben az esetben nem próbálja meg beolvasni a blokk méretét, hanem megnézi, hogy fájl végéig már csak 0 karakterek találhatóak-e. Ha igen, akkor nem keletkezik hiba, mivel a fájl végén előfordulhat tetszőleges számú nulla, viszont más karakter itt már nem szerepelhet. 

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

Az előnézetet gif fájlformátummal jelenítjük meg. Ehhez kívülről beimportált gif létrehozó fájlokat használtunk (gif.h, gif.cpp). A gifWriter függvénnyel végigmegyünk a beolvasott CAFF fájl CIFF-jein, és a fájlokban definiált függvényekkel előállítjuk az adatokból a gifet. 

## Tesztelés
### Unit Tests

### Spotbug

### American fuzzy loop

### Valgrind