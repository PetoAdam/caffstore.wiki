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