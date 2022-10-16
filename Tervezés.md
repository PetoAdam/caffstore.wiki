# CAFFSTORE

## Funkcionális Követelmények

A caffstore online webáruházat felhasználók és adminisztrátorok fogják használni. A hozzájuk köthető legfontosabb felhasználási szcenáriókat az alábbi ábra foglalja össze:

![A rendszer felhasználási szcenáriói]()

* A felhasználók számára lehetővé kell tenni a CAFF fájlok feltöltését, letöltését, keresését, illetve megjegyzés hozzáfűzését.
* Az adminisztrátoroknak lehetőségük van az adatokat módosítani, illetve törölni.

## Biztonsági követelmények és célok 

A biztonsági követelmények meghatározásához a rendszer határait kell definiálni. Az online webáruházzal regisztrált felhasználók, illetve adminisztrátorok tudnak interakcióba lépni. Ezeket a kapcsolódási pontokat nem tudjuk kontrollálni, így ezek bizalmi kérdéseket vetnek fel. Emellett a rendszer működtetéséhez szükség lesz a CAFF fájlok és a felhasználói adatok tárolására is. 

![A caffstore rendszer és környezete]()

A rendszer tervezése során a környezettel való interfészek biztonsági követelményeit a CIA és AAA módszerek segítségével határoztuk meg.

* Bizalmasság (Confidentiality)
    * A regisztrált felhasználók személyes adait csak ők maguk tekinthetik meg, a többi felhasználó csak a nevüket ismerheti meg.
* Integritás (Integrity)
    * Csak az adminisztrátorok módosíthatják az adatokat
* Elérhetőség (Availability)
    * A felhasználók csak sikeres fizetést követően tölthetik le a CAFF fájlokat.
* Autentikáció (Authentication)
    * A felhasználók csak bejelentkezés után használhatják az online webáruházat.
    * A felhasználók regisztrációval hozhatnak létre maguknak fiókot.
* Autorizáció (Authorization)
    * Az adatok módosítása és törlése szerepkörhöz kötött tevékenység.
* Auditálás (Auditing)
    * A felhasználók tevékenységét naplózni kell.

A felsorolt követelmények alapján kiegészítettük a felhasználókhoz, illetve az adminisztrátorokhoz köthető use case diagramokat.

![A felhasználóhoz köthető use case-ek]()
![Az adminisztrátorhoz köthető use case-ek]()

## Architektúra tervek

A követelmények ismeretében elkezdhetjük megtervezni a tanulmányi rendszert. A webshop struktúráját komponens diagramon, viselkedését pedig szekvencia diagramon keresztül szemléltetjük.

| ![componentDiagram](https://user-images.githubusercontent.com/61232426/196050511-8c9ddd39-90d1-49c1-ae71-c1daf4879c6a.png) | 
|:--:| 
| *A CAFF webshop komponens diagramja* |

### A rendszer struktúrája

A rendszer több komponensből áll, amiket a feljebb látható ábra szemléltet. A rendszer összesen tíz interfészt nyújt a felhasználók számára:
* regisztráció: Ezen az interfész keresztül tudják a felhasználók létrehozni a felhasználói profiljukat.
* belépés: A felhasználók ezen az interfészen keresztül tudnak bejelentkezni a rendszerbe.
* fizetés: Ezen az interfészen keresztül tudnak fizetni a felhasználók az egyes CAFF fájlokért.
* CAFF feltöltés: A felhasználók ezen az interfészen keresztül tudnak CAFF fájlokat feltölteni a webshopba.
* CAFF letöltés: A felhasználók ezen az interfészen keresztül tudnak CAFF fájlokat letölteni a webshopból.
* CAFF keresés: A felhasználók ezen az interfészen keresztül tudnak keresni a CAFF fájlokat között a webshopban.
* megjegyzés hozzáfűzése: Ezen az interfészen keresztül tudnak megjegyzéseket hozzáfűzni az egyes CAFF fájlokhoz a felhasználók.
* megjegyzés törlése: Az adminisztrátor ennek az interfésznek. a használatával tudnak megjegyzéseket törölni.
* CAFF módosítás: Az adminisztrátor ennek az interfésznek. a használatával tudnak CAFF fájlokat módosítani.
* CAFF törlés: Az adminisztrátor ennek az interfésznek. a használatával tudnak CAFF fájlokat törölni.

A felhasználói és személyes adatokat a felhasználói adatbázisban tároljuk. Az adatok kezeléséhez egy különálló logikai komponenst fogunk megvalósítani. A CAFF fájlok tárolása és kezelése ugyanilyen séma szerint lesz implementálva. Mivel a **CAFF törlés, módosítás, megjegyzés törlése** interfész megvalósításához szükség van a felhasználó szerepkörére (admin, user), illetve a CAFF/megjegyzés tulajdonosának azonosítójára, ennek átadására külön interfészt hozunk létre a két logikai komponens között. A CAFF kezelő komponensnek szerepkörhöz kötötten kell döntenie az egyes tevékenységet engedélyezéséről vagy tiltásáról. Mindkét logikai komponens naplózza az elvégzett tevékenységet.

|![componentDiagram UMLsec kiterjesztéssel](https://user-images.githubusercontent.com/61232426/196051217-a0ff782c-0aff-4671-9b41-92c22a764fb8.png)|
|:--:| 
| *A CAFF webshop komponens diagramja UMLsec kiterjesztéssel* |

A webshop komponens diagramján az UMLsec segítségével jelenítjük meg a biztonsági követelményeket, ami a feljebbi ábrán látható. A rendszer szempontjából kritikus fontosságú erőforrások az adatbázisok és a napló, ezért ezeket a <<critical>> sztereotípiával láttuk el. A **CAFF adatbázis** esetében a tagged value-kal (jelenesetben csak integrity value van) jeleztük a kritikus fontosságú aspektusokat. Az adatbázisokat és naplókat felhasználó komponensek dependenciákon keresztül mutatják függésüket az erőforrásoktól. A felhasználók számára elérhető interfészeken integrity value-k mutatják, hogy az azt megvalósító komponenseknek az adatintegritást biztosítania kell.

