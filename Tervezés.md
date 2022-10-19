# CAFFSTORE

## Funkcionális Követelmények

A caffstore online webáruházat felhasználók és adminisztrátorok fogják használni. A hozzájuk köthető legfontosabb felhasználási szcenáriókat az alábbi ábra foglalja össze:

| ![A rendszer felhasználási szcenáriói](https://user-images.githubusercontent.com/61233080/196742874-267ce751-42af-44d0-bd52-c605d914219e.png) | 
|:--:| 
| 1.ábra: A rendszer felhasználási szcenáriói |

* A felhasználók számára lehetővé kell tenni a CAFF fájlok feltöltését, letöltését, keresését, illetve megjegyzés hozzáfűzését.
* Az adminisztrátoroknak lehetőségük van az adatokat módosítani, illetve törölni.

## Biztonsági követelmények és célok 

A biztonsági követelmények meghatározásához a rendszer határait kell definiálni. Az online webáruházzal regisztrált felhasználók, illetve adminisztrátorok tudnak interakcióba lépni. Ezeket a kapcsolódási pontokat nem tudjuk kontrollálni, így ezek bizalmi kérdéseket vetnek fel. Emellett a rendszer működtetéséhez szükség lesz a CAFF fájlok és a felhasználói adatok tárolására is. 

| ![A caffstore rendszer és környezete](https://user-images.githubusercontent.com/61233080/196051568-17d264e9-4cda-49b3-9b35-6e8d7edcd70c.png) | 
|:--:|
| 2.ábra: A caffstore rendszer és környezete |

A rendszer tervezése során a környezettel való interfészek biztonsági követelményeit a CIA és AAA módszerek segítségével határoztuk meg.

* Bizalmasság (Confidentiality)
    * A regisztrált felhasználók személyes adait csak ők maguk és az adminok tekinthetik meg, a többi felhasználó csak a nevüket ismerheti meg.
* Integritás (Integrity)
    * Csak az adminisztrátorok módosíthatják és törölhetik az adatokat
* Elérhetőség (Availability)
    * A felhasználók csak sikeres fizetést követően tölthetik le a CAFF fájlokat.
* Autentikáció (Authentication)
    * A felhasználók és az adminok csak bejelentkezés után használhatják az online webáruházat.
    * A felhasználók regisztrációval hozhatnak létre maguknak fiókot.
* Autorizáció (Authorization)
    * Az adatok módosítása és törlése szerepkörhöz kötött tevékenység.
* Auditálás (Auditing)
    * A felhasználók tevékenységét naplózni kell.

A felsorolt követelmények alapján kiegészítettük a felhasználókhoz, illetve az adminisztrátorokhoz köthető use case diagramokat.

| ![A felhasználóhoz köthető use case-ek](https://user-images.githubusercontent.com/61233080/196051869-8c7c6838-fbd4-47f0-9807-5fb90821fa82.png) | 
|:--:| 
| 3.ábra: A felhasználóhoz köthető use case-ek |

## Threat assessment

Az assetek azonosítása és az ezeket fenyegető veszélyek (threat) megállapítása alkotja a fenyegetésértékelés (Threat assesment) két fő összetevőjét. Az assetek feltárásához ismételten elemeznünk kell a rendszer use case-eit a biztonsági követelmények figyelembevétele mellett. A STRIDE keretrendszer nyújt segítséget a veszélyek megállapításához.

### Assetek megállapítása

A funkcionális és biztonsági követelmények tudatában javíthatjuk és pontosíthatjuk a kiindulási, azaz a kezdeti adatfolyam diagramot. Ezen elemzés során határozhatjuk meg sokkal részletesebben a rendszer elemeit, komponenseit. Iteratív módon minden egyes use case-t külön-külön kell elemeznünk ahhoz, hogy pontosan meg tudjuk határozni a rendszer assetjeit. A Threat, Risk és Vulnerability Analysis esetében az asseteket három kategóriába soroljuk be:

* Fizikai assetek (pl. hardver elemek),
* Emberi assetek (pl. felhasználók és operátorok),
* Logikai assetek (pl. adatok és információk tárolása és feldolgozása).

A felhasználók négy use case-ben jelennek meg: CAFF feltöltés, CAFF letöltés, CAFF keresés, Megjegyzés hozzáfűzése. A biztonsági követelmények kielégítése érdekében újabb három use case került felvételre: bejelentkezés, regisztráció és fizetés. Az eddig tárgyalt felhasználókkal kapcsolatos use case-eket a _3.ábra_ foglalja össze. Ahhoz, hogy egy felhasználó CAFF fájlokat tudjon kezelni (feltöltés, letöltés, keresés, megjegyzés hozzáfűzése) kötelező bejelentkeznie, ehhez viszont előlegesen regisztrálnia kell a webshop oldalán. Egy CAFF fájlt csak akkor tud a felhasználó letölteni, ha a bejelentkezésen kívül fizetett is a megvásárolni kívánt termékért. Ezen tevékenységek közötti megkötések is megfigyelhetőek a _3.ábrán_.

A use case-ek alapján megállapíthatóak a megvalósításhoz szükséges assetek. A rendszer működtetéséhez nélkülözhetetlenek a fizikai assetek. A szoftver, tehát az alkalmazásunk futtatásához létfontosságúak a fizikai gépek és a szerverek. Fontos átgondolni, hogy mekkora terhelés fogja érni a szervereinket. Ezen méretezési kérdés esetében a felhasználók számát kell számításba venni. Az alkalmazás megvalósításához továbbá elengedhetetlenek a hálózati eszközök, melyek a távoli elérést és hozzáférést biztosítják. 

Az elkészített use case alapján látható, hogy egyetlen emberi asset létezik, ez pedig a user/felhasználó.

A logikai assetek definiálásához számon kell venni a megvalósításhoz szükséges adatfolyamot. A távoli elérés biztosítása böngésző segítségével fog történni, így a felhasználók egy honlap megnyitásával fognak tudni hozzáférni a webshophoz. A program összes funkciójának elérése bejelentkezéshez kötött, így az Authentikációs komponens megvalósítása elengedhetetlen. Ezen komponensnek el kell érnie a felhasználói adatokat, melyek egy adatbázisból a Felhasználói adatkezelőn keresztül tud elérni. A felhasználóknak biztosítani kell, hogy tudjanak regisztrálni, tehát fiókot létrehozni a webshop használatához, illetve később meg is kell tudniuk tekinteni a saját személyes adataikat. Ezen funkciókat a Felhasználói adatkezelő komponens garantálja. A hozzáférésvédelmi komponens feladata ellenőrizni, hogy van-e jogosultságunk elérni az adott funkcionalitásokat. A CAFF feltöltés, letöltés és módosítás, illetve a megjegyzés hozzáfűzése is megelőzött bejelentkezést igényel. A CAFF letöltése továbbá fizetéshez is kötött, így a hozzáférésvédelmi komponens ezen engedélyt az idő segítségével is ellenőriznie kell, hogy a fizetési tranzakció ideje a jelen idő előtt legyen. A CAFF fájlok kezelésének megvalósításához szükséges két asset. A CAFF fájlok adatainak tárolásáért elengedhetetlen egy adatbázis (CAFF adatok), illetve nélkülözhetetlen, hogy a felhasználók össze legyenek kötve a megvásárolt termékeikkel. Az említett feladatokat a CAFF-kezelő logikai komponens fogja ellátni. Az asseteket összefoglaló adatfolyam diagramot a _4.ábra_ szemlélteti.

| ![A rendszer adatfolyam ábrája a felhasználói interakciók elemzése után](https://user-images.githubusercontent.com/61233080/196728343-96946b19-fc4c-4d5c-8d59-94244f029bd4.png) | 
|:--:| 
| 4.ábra: A rendszer adatfolyam ábrája a felhasználói interakciók elemzése után |

Az adminisztrátor alapvetően háromféleképp tudja felhasználni a rendszert. Közöttük felsorolható a rendszerben levő CAFF fájlok módosítása és törlése, illetve a megjegyzéseket is szükséges szűrni, tehát a trágár vagy nem odaillőket törölni. A biztonsági követelmények elemzését követően további két feladattal kell kiegészíteni a use case diagramot: felhasználók adatmódosítása (szerepkör megváltoztatása) és felhasználók törlése. Az eddig felsorolt összes tevékenységet mindenféleképpen bejelentkezésnek kell megelőznie, így a bejelntkezés funkció is a biztonsági követelményekkel való kiegészítés során kerül hozzáadásra. Az adminisztrátorok kiegészített use case-eit az _5.ábra_ foglalja össze.

| ![Az adminisztrátorhoz köthető use case-ek](https://user-images.githubusercontent.com/61233080/196728456-11d99e0f-c510-4802-a5e3-a70deaaa0b2e.png) | 
|:--:| 
| 5.ábra: Az adminisztrátorhoz köthető use case-ek |

Az adminisztrátorokhoz köthető use case-ek vizsgálatát követően ismételt analízist igényel az adatfolyam diagram is, mely kiegészítésre is kerül új assettel és adatfolyamokkal. Új emberi assetként az adminisztrátor kerül felvételre. Adatfolyamként pedig a CAFF-kezelő komponens kiegészítésre kerül a CAFF törlésével, a CAFF módosításával és a Megjegyzés törlésével is. A Felhasználói adatkezelő komponens esetében pedig a felhasználó adatmódosítása és a felhasználó törlése kerül hozzáadásra.

A kiegészített diagramot a _6.ábra_ szemlélteti, amely mivel nincs több elemzendő use case-ünk, így a végleges adatfolyam diagramot is reprezentálja.

| ![A rendszer adatfolyam ábrája az adminisztrátori interakciók elemzése után](https://user-images.githubusercontent.com/61233080/196728579-30e1b9e5-4d7d-42af-aff0-afc39304b1b3.png) | 
|:--:| 
| 6.ábra: A rendszer adatfolyam ábrája az adminisztrátori interakciók elemzése után |

### Támadó modell kidolgozása

Ahhoz, hogy kialakítsuk a támadó modellt, meg kell vizsgálnunk az egyes assetek gyengeségeit, illetve az azokra esetlegesen hatással lévő veszélyeket. A STRIDE keretrendszer rendelkezésünkre áll a veszélyek megállapításában. Eszerint az alábbi veszélyforrások fordulhatnak elő:
* Spoofing / Megszemélyesítés
* Tampering / Hamisítás
* Repudiation / Tevékenységek letagadása
* Information disclosure / Információ szivárgás
* Denial of service / Szolgáltatás-megtagadás
* Elevation of privilege / Jogosultsági szint emelése

Ezeket a veszélyforrásokat megfeleltethetjük a korábban ábrázolt adatfolyam ábra elemeinek. Ehhez az alábbiakban felsorolunk lehetséges abuse case-eket.

A megszemélyesítés veszélye fennállhat a külső szereplőknél, azaz a felhasználóknál és az adminisztrátoroknál. A támadó ezesetben megpróbálhat valamelyik szereplő helyébe lépni, és jogosulatlanul cselekedni. Ilyen támadás lehet például, ha egy felhasználó megpróbál CAFF fájlokat törölni vagy módosítani, hisz neki erre nincs jogosultsága. Hasonló támadás lehet, ha egy adminisztrátor megpróbál hozzáférni a felhasználók személyes adataihoz, vagy esetleg a nevükben megjegyzést ír CAFF fájlokhoz.
Szintén fennálhat megyszemélyesítéses támadás belső komponensek között. Ha az egyes komponensek közötti kommunikáció nincs eléggé védve, akkor ezt kompromittálhatja a támadó. 

A hamisítás a rendszerünkben a belső adatokra hathat ki. Például, mind a CAFF-kezelő, mind a Felhasználói adatkezelő sérülékenységei kihasználhatóak. Amennyiben a támadó sérüléseket talál a folyamatok között, esetleg hozzáférhet az adatokhoz, módosíthatja azokat. Ekkor fennáll annak a veszélye, hogy módosítják a tárolt hozzászólásokat, a CAFF fájlokat, vagy akár a felhasználók jogosultságait, szerepkörét, ezzel hiteltelenné téve a rendszerünket.

A tevékenységek letagadásának lehetősége szintén fennállhat, ha nem biztosítunk megfelelő naplózást. Amennyiben nem tudjuk nyomon követni, hogy ki, mikor, milyen tevékenységet hajtott végre, akkor esetlegesen felelősségre vonás nélkül módosíthatnak, törölhetnek fájlokat az adminisztrátorok.

Az információ-szivárgás a tárolt adatoknál áll fenn. Nem szeretnénk ugyanis, ha például egy támadó hozzáférne a felhasználók bizalmas adataihoz, vagy a CAFF fájlokhoz. Ez a komponensek, a köztük lévő csatornák, de az adattárolók sérülékenysége is lehet, amennyiben nem megfelelő a titkosítás.

Fennállhat rendszerünkben a szolgáltatás-megtagadás veszélye is. Ha a támadó hozzáfér a belső komponenseinkhez, azok összeköttetéséhez, vagy magukhoz az adatokhoz, megakadályozhatja a felhasználók hozzáférését ezekhez. Ezzel a támadó megpróbálhatja megtagadni a CAFF fájlok elérését, ellehetetlenítheti a bejelentkezést, de akár az egész rendszer működését leállíthatja.

Végül, a jogosultsági szint emelése önmagában is egy veszélyforrás a rendszerünkre nézve. A korábbiakban leírtak alapján, nem szeretnénk, ha az egyes felhasználók, komponensek hamis jogosultsággal hozzáférnének olyan adatokhoz és műveletekhez, amelyekhez nem szabadna hozzáférniük.

## Szükséges biztonsági funkcionalitások

Látható, hogy számos veszélyforrás hathat a rendszerünkre, amelyek ellen megfelelő védelmet kell biztosítani a megbízható rendszer megvalósítása érdekében.

A legtöbb veszélyforrás összefügg a megfelelő authentikáció hiányával, így mindenképpen szükség van az ellenőrzött regisztráció és bejelentkezés megvalósítására. Alkalmazásunkban jelszavas bejelentkezést fogunk használni, hiszen webes felületen fognak a felhasználók hozzáférni a rendszerhez.

Láthatjuk azt is, hogy az adatok és a jelszavak védelme is fokozott figyelmet igényel. Emiatt szükséges az adatátvitel megfelelő titkosítását biztosítani, és a tárolni kívánt jelszavakat biztonságosan eltárolni.

Emellett fontos elkülöníteni a felhaszálók és az adminisztrátorok szerepköreit, hisz más műveletek végrehajtására van jogosultságuk. A kritikus műveletek - pl. CAFF fájlok módosítása, törlése - végrehajtása előtt ellenőrizni kell, hogy az azt végrehajtani kívánó szereplőnek van-e rá jogosultsága. Ehhez  megfelelő autorizációs mechanizmust kell létrehozni.

A megfelelő felelősségrevonás biztosításáért naplózást kell végrehajtani, hogy az adminisztrátorok cselekedeteit is nyomon tudjuk követni.


## Architektúra tervek

A követelmények ismeretében elkezdhetjük megtervezni a tanulmányi rendszert. A webshop struktúráját komponens diagramon, viselkedését pedig szekvencia diagramon keresztül szemléltetjük.

| ![componentDiagram](https://user-images.githubusercontent.com/61232426/196708468-18a0ba9e-785e-423d-92d5-e32ca5498418.png) | 
|:--:| 
| 7.ábra: A CAFF webshop komponens diagramja |

### A rendszer struktúrája

A rendszer több komponensből áll, amiket a feljebb látható ábra szemléltet. A rendszer összesen tizenkét interfészt nyújt a felhasználók számára:
* Regisztráció: Ezen az interfész keresztül tudják a felhasználók létrehozni a felhasználói profiljukat.
* Belépés: A felhasználók ezen az interfészen keresztül tudnak bejelentkezni a rendszerbe.
* Felhasználó adatmódosítása: Az adminisztrátor ennek az interfésznek a használatával tudják a felhasználók adatait módosítani (pl.: szerepkör).
* Felhasználó törlése: Az adminisztrátor ennek az interfésznek a használatával tudnak felhasználókat törölni.
* Fizetés: Ezen az interfészen keresztül tudnak fizetni a felhasználók az egyes CAFF fájlokért.
* CAFF feltöltés: A felhasználók ezen az interfészen keresztül tudnak CAFF fájlokat feltölteni a webshopba.
* CAFF letöltés: A felhasználók ezen az interfészen keresztül tudnak CAFF fájlokat letölteni a webshopból.
* CAFF keresés: A felhasználók ezen az interfészen keresztül tudnak keresni a CAFF fájlokat között a webshopban.
* Megjegyzés hozzáfűzése: Ezen az interfészen keresztül tudnak megjegyzéseket hozzáfűzni az egyes CAFF fájlokhoz a felhasználók.
* Megjegyzés törlése: Az adminisztrátor ennek az interfésznek a használatával tudnak megjegyzéseket törölni.
* CAFF módosítás: Az adminisztrátor ennek az interfésznek a használatával tudnak CAFF fájlokat módosítani.
* CAFF törlés: Az adminisztrátor ennek az interfésznek a használatával tudnak CAFF fájlokat törölni.

A felhasználói és személyes adatokat a felhasználói adatbázisban tároljuk. Az adatok kezeléséhez egy különálló logikai komponenst fogunk megvalósítani. A CAFF fájlok tárolása és kezelése ugyanilyen séma szerint lesz implementálva. Mivel a **CAFF törlés, módosítás, megjegyzés törlése** interfész megvalósításához szükség van a felhasználó szerepkörére (admin, user), illetve a CAFF/megjegyzés tulajdonosának azonosítójára, ennek átadására külön interfészt hozunk létre a két logikai komponens között. A CAFF kezelő komponensnek szerepkörhöz kötötten kell döntenie az egyes tevékenységet engedélyezéséről vagy tiltásáról. A CAFF kezelő a felhasználói adatkezelőn kívül a CAFF parserrel is kommunikál, a CAFF fájlok validálása és az előnézet generálása is egy-egy interfészen keresztül történik. Mindhárom logikai komponens naplózza az elvégzett tevékenységet.

|![componentDiagramSEC](https://user-images.githubusercontent.com/61232426/196708565-bb8696e3-2a71-4b10-afba-6ed77ab014b3.png)|
|:--:| 
| 8.ábra: A CAFF webshop komponens diagramja UMLsec kiterjesztéssel |

A webshop komponens diagramján az UMLsec segítségével jelenítjük meg a biztonsági követelményeket, ami a feljebbi ábrán látható. A rendszer szempontjából kritikus fontosságú erőforrások az adatbázisok és a napló, ezért ezeket a <<critical>> sztereotípiával láttuk el. Az adatbázisok esetében a tagged value-kal jeleztük a kritikus fontosságú aspektusokat. Az adatbázisokat és naplókat felhasználó komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A felhasználók számára elérhető interfészeken integrity value-k mutatják, hogy az azt megvalósító komponenseknek az adatintegritást biztosítania kell.

### A rendszer viselkedése

A rendszer viselkedésének tervezéséhez minden use-case-hez külön-külön szekvencia diagramot hoztunk létre az átláthatóság kedvéért. Az auditálási
követelmények szerint minden tevékenységet naplózni kell, ezt a követelményt az összes tevékenység kielégíti.

**Regisztráció**

Egy új felhasználó regisztrációjakor mutatott viselkedést az alábbi ábrán láthatjuk. Amennyiben már létezik felhasználó a kívánt felhasználónévvel, akkor a rendszer nem fogadja el a regisztrációt, és elutasítja a kérést. Megfelelő felhasználónév esetén fontos még, hogy a jelszó megfelelően 
bonyolult legyen, ennek ellenőrzését kliens oldalon végzi a szoftver, nem elég bonyolult jelszó esetén nem küldi el a kérést a szervernek.
|![regisztracio](https://user-images.githubusercontent.com/61557670/196805547-c8b99a0f-1bf2-4af4-8efb-07dba6c7d212.png)|
|:--:| 
| *A rendszer viselkedése új felhasználó regisztrációjakor* |

**Belépés**

Egy felhasználó belépésekor mutatott viselkedést az alábbi ábrán láthatjuk. Amennyiben megfelelnek a belépési adatok, akkor beléptetjük a felhasználót. Ha helytelenek, a kérést elutasítjuk.
|![belepes](https://user-images.githubusercontent.com/61557670/196805582-a1cd9708-77c5-40a4-8bde-3bf15834da48.png)|
|:--:| 
| *A rendszer viselkedése felhasználó belépésekor* |

**Felhasználó adatmódosítása**

Egy felhasználó adatainak megváltoztatásakor mutatott viselkedést az alábbi ábrán láthatjuk. Ha megfelelő jogosultsággal bíró felhasználó kezdeményezi a felhasználói fiók adatainak módosítását, valamint a megadott fiók valóban létezik, akkor a kérés feldolgozásra kerül. Ha a korábbiak közül valamelyik feltétel nem teljesül, akkor a kérés el lesz utasítva.
|![usermod](https://user-images.githubusercontent.com/61557670/196805745-80c84550-1cb1-41fe-b0aa-4aa0dcdaf154.png)|
|:--:| 
| *A rendszer viselkedése felhasználó adatainak megváltoztatásakor* |

**Felhasználó törlése**

Egy felhasználó törlésekor mutatott viselkedést az alábbi ábrán láthatjuk. Ha megfelelő jogosultsággal bíró felhasználó kezdeményezi a felhasználói fiók törlését, valamint a megadott fiók valóban létezik akkor a kérés feldolgozásra kerül. Ha a korábbiak közül valamelyik feltétel nem teljesül, akkor a kérés el lesz utasítva.
|![usertorol](https://user-images.githubusercontent.com/61557670/196805701-441dfe34-0971-44fa-a081-ac23ab23739f.png)|
|:--:| 
| *A rendszer viselkedése felhasználó törlésekor* |

**CAFF feltöltés**

Egy CAFF fájl feltöltésekor mutatott viselkedést az alábbi ábrán láthatjuk. Először a CAFF parser segítségével validáljuk, hogy a feltöltött fájl megfelelő-e. Amennyiben nem az, a kérést elutasítjuk. Ha igen, akkor a megfelelő adatkezeléshez lekérdezzük a feltöltést kezdeményező felhasználó egyedi azonosítóját, majd ezzel az azonosítóval együtt töltjük fel a fájlt az adatbázisba.
|![caffel](https://user-images.githubusercontent.com/61557670/196805827-db0ab243-a30e-45fb-b77a-c5d0c3fbc112.png)|
|:--:| 
| *A rendszer viselkedése CAFF fájl feltöltésekor* |

**CAFF letöltés**

Egy CAFF fájl letöltésekor mutatott viselkedést az alábbi ábrán láthatjuk. Amennyiben a kezdeményező fél vásárlása sikertelen, a kérést elutasítjuk. Ha a vásárlás sikeres, a CAFF fájlt lekérdezzük az adatbázisból és elküldjük a kezdeményező fél számára.
|![caffle](https://user-images.githubusercontent.com/61557670/196805889-27b4807e-0823-44d9-83ee-4d172aab7dfa.png)|
|:--:| 
| *A rendszer viselkedése CAFF fájl letöltésekor* |

**CAFF megtekintés**

Egy CAFF fájl megtekintésekor mutatott viselkedést az alábbi ábrán láthatjuk. Először lekérdezzük a fájlt az adatbázisból a megjegyzésekkel együtt, előnézetet generálunk belőle a CAFF parser segítségével, majd elküldjük az előnézetet és a megjegyzéseket a kezdeményező fél számára.
|![caffmeg](https://user-images.githubusercontent.com/61557670/196805963-fbc85770-370e-4dc9-800b-2667fc985bd9.png)|
|:--:| 
| *A rendszer viselkedése CAFF fájl megtekintésekor* |

**CAFF keresés**

A CAFF fájlok keresésekor mutatott viselkedést az alábbi ábrán láthatjuk. Lekérdezzük a keresési paramétereknek megfelelő CAFF fájlok azonosítóját, és ezeket adjuk vissza.
|![caffker](https://user-images.githubusercontent.com/61557670/196806021-e24b477b-9eff-4b63-8671-688b4b481361.png)|
|:--:| 
| *A rendszer viselkedése CAFF fájlok keresésekor* |

**Megjegyzés hozzáfűzése**

Egy megjegyzés hozzáfűzésekor mutatott viselkedést az alábbi ábrán láthatjuk. Először lekérdezzük a kezdeményező fél azonostóját az adatbázisból, majd ezzel együtt töltünk fel megjegyzést az adatbázisba.
|![komment](https://user-images.githubusercontent.com/61557670/196806065-4338a114-07ab-4cba-b4b1-632634406289.png)|
|:--:| 
| *A rendszer viselkedése megjegyzés hozzáfűzésekor* |

**Megjegyzés törlése**

Egy megjegyzés törlésekor mutatott viselkedést az alábbi ábrán láthatjuk. Először lekérdezzük a kezdeményező fél szerepkörét az adatbázisból, amenyiben nem adminisztrátor, a kérést elutasítjuk. Ha igen, akkor törörljük a megjegyzést.
|![kommenttorol](https://user-images.githubusercontent.com/61557670/196806109-cdd2194a-426f-471a-844f-b656879111e9.png)|
|:--:| 
| *A rendszer viselkedése megjegyzés törlésekor* |

**CAFF fájl módosítása**

Egy CAFF fájl módosításakor mutatott viselkedést az alábbi ábrán láthatjuk. Először lekérdezzük a kezdeményező fél szerepkörét az adatbázisból, amenyiben nem adminisztrátor, a kérést elutasítjuk. Ha igen, akkor validáljuk a módosított CAFF fájlt. Ha a fájl validálása sikertelen, a kérést elutasítjuk. Ha sikeres, akkor a CAFF fájlt módosítjuk az adatbázisban.
|![caffmod](https://user-images.githubusercontent.com/61557670/196806161-3b458091-9b5b-4ba2-ab7f-b0d0d1b58f8e.png)|
|:--:| 
| *A rendszer viselkedése CAFF fájl módosításakor* |

**CAFF fájl törlése**

Egy CAFF fájlt törlésekor mutatott viselkedést az alábbi ábrán láthatjuk. Először lekérdezzük a kezdeményező fél szerepkörét az adatbázisból, amenyiben nem adminisztrátor, a kérést elutasítjuk. Ha igen, akkor törörljük a CAFF fájlt.
|![cafftorol](https://user-images.githubusercontent.com/61557670/196806248-2e27cb11-966f-49b9-a0e8-53e6c2597fd4.png)|
|:--:| 
| *A rendszer viselkedése CAFF fájl törlésekor* 

## Tesztelési terv

### Funkcionális tesztelés
A funkcionalitást unit tesztekkel fogjuk ellenőrizni. Ezeket főleg a komplex logikákat tartalmazó, sok lefutási lehetőséggel rendelkező kódrészekhez fogjuk megírni. Emellett a központi egységeket szeretnénk unit tesztekkel ellenőrizni, mivel az ilyen elemeket sok más komponens használja, így ezek megfelelő működése a rendszer szempontjából kifejezetten fontos.

### Biztonsági tesztelés

#### Coding Standard
A projekt során a Google Style Guide által meghatározott Conding Standardot fogjuk használni minden nyelv esetén.
* C++: [Google C++ Sytle Guide](https://google.github.io/styleguide/cppguide.html)
* C#: [C# at Google Style Guide](https://google.github.io/styleguide/csharp-style.html)
* TypeScript: [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)

#### Statikus analízis
Statikus analízis módszereket a fejlesztési folyamat elejétől szeretnénk alkalmazni. Mind a backend, mind a frontend részen a csapat több tagja fog párhuzamosan dolgozni, ezért az adott résznél érintettek Code Review alkalmazásával fogják ellenőrizni egymás kódját, melynek során a Coding Standard megfelelő használatára is figyelni fogunk. Ezt a folyamatot automatizált módszerrel is ki fogjuk egészíteni, erre a SpotBugs programot szeretnénk használni. Emellett a komplikáltabb logikát tartalmazó részeket az Abstract Syntax Tree, Control Flow Graph, Data Dependence Graph, illetve Control Dependence Graph segítségével is ellenőrizni fogjuk.

#### Dinamikus analízis
Mivel a statikus analízis technikák nem rendelkeznek futásidejű információkkal, és ennek következtében gyakran false positive eredményt adnak, ezért dinamikus analízis módszereket is szeretnénk alkalmazni. Ezek a technikák hozzáférnek futásidejű információkhoz is, így sokkal pontosabb eredményeket tudnak adni. A felhasználó által feltöltött CAFF fájlok megfelelő feldolgozását a Fuzzing módszerrel fogjuk tesztelni. A random bemenettel való futtatást az AFL (American fuzzy loop) program segítségével szeretnénk megvalósítani. Emellett az alkalmazást Valgrind-dal futtatva is ki szeretnénk próbálni, illetve az AFL-lel megtalált összetettebb hibák okát is a Valgrind program segítségével tervezzük felderíteni.

#### Penetration testing
A Pentest-et külső szakértőkre, a tárgy oktatóira bízzuk.
