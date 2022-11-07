# Natív komponens

## Natív komponens osztálydiagramja
A natív komponenst C++ nyelven, objektum orientált módon valósítottuk meg. A CAFF fájl különböző részeihez külön osztályokat hoztunk létre, és szétosztottuk közöttük a felelősséget. Mindegyik rész csak a hozzá tartozó adatot kapja meg, és azt parzolja. 

| ![1. ábra: Osztálydiagram](https://user-images.githubusercontent.com/61232439/200070844-e148239b-1741-4c94-ac66-65dc4d5045d0.png) | 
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


| ![2. ábra: CAFF fájl mezői](https://user-images.githubusercontent.com/61232439/200071157-9f290cbe-26de-451e-bbff-14734d13b7b0.png) | 
|:--:| 
| 2. ábra: CAFF fájl mezői |

A CaffAnimation blokk CIFF mezőjét a Ciff osztály validálja. Ez a CIFF HEADER-ben található header_size alapján kettéválasztja a CIFF HEADER és a CIFF CONTENT részt, majd ezeket a CiffHeader, illetve CiffContent osztályoknak adja tovább ellenőrzésre.

| ![3. ábra: CIFF fájl mezői](https://user-images.githubusercontent.com/61232439/200071231-f44e25b5-dd7d-4bdc-b272-b16fd067ae03.png) | 
|:--:| 
| 3. ábra: CIFF fájl mezői |

A parzolás során a beolvasott adatot sehol sem másoljuk le. A különböző osztályok között a szükséges adatot mindig átmozgatjuk, így nagy fájl esetén sem fog óriásira nőni a memóriahasználat.

## Előnézet elkészítése

## Tesztelés
### Unit Tests

### Spotbug

### American fuzzy loop

### Valgrind