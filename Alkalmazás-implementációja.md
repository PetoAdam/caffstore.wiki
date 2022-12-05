A felhasználói felületet React-tal, Typescript-ben implementáltuk. Alkalmazásunk backendje az ASP.Net Core felett készült, C# nyelven. A C++ nyelven implementált parsert Docker konténer segítségével kötöttük be az alkalmazásba. Fejlesztés során figyelembe vettünk biztonsági szempontokat is, így a felhasználók bejelentkezését és authentikációját a Firebase felhasználásával oldottuk meg.
 
# Felépítés

A szerver átfogó felépítése az alábbi ábrán látható. 

![A szerver felépítése](https://user-images.githubusercontent.com/32750497/205602615-5136e504-12ea-4add-b863-5427add94fdb.PNG)

A szerver egy DAL, Model és Controller rétegből áll. Az adatréteg egy MySQL adatbázisra épül, amelyben tároljuk a CAFF fájlokat és a kommenteket. A felhasználók kezelését a frontendről, Firebase segítségével oldottuk meg, így a felhasználók nem kerülnek külön tárolásra a szerveren. A Controller réteg kezeli az API hívásokat, és a kettőt a Model réteg osztályai kötik össze, köztes adatmodellekként.
Ezek mellett megjelenik még három fontos osztály. A Startup és a Program felelősek a webszerver felépítéséért és elindításáért. A Base64Converter segítségével pedig a CAFF-ok előnézete megfelelő gif formátumra hozhatók.

## Controllers

A Controller osztályok felelősek az endpointok létrehozásáért, azaz a frontend és a backend közti kommunikációért. Ezek az osztályok kezelik a beérkező kéréseket. Három kontroller osztályunk van, az Authorization, a CaffController és a CommentsController.

![](https://user-images.githubusercontent.com/32750497/205607512-edca451c-044c-45bb-b3a8-476111747c96.PNG)

### Authorization

Ez az osztály a felhasználók authorizációját kezeli. A felhasználók belépésének biztonságos megvalósítását a Firebase segítségével oldottuk meg. Ez teszi lehetővé a felhasználók jogosultságainak megfelelő kezelését. Itt kerül ellenőrzésre, hogy az a felhasználó, akitől a kérések érkeznek, milyen jogokkal rendelkeznek (admin vagy user) a Firebase tokenek segítségével (részletezés ld. később).

### CaffController

A CaffController felelős a CAFF fájlok lekérésének, módosításának és törlésének kezeléséért. Ennek megfelelően implementáltunk HTTP GET, PUT, POST és DELETE műveleteket.

### CommentsController

A CommentsController-ben a kommentek endpointjait implementáltuk, azaz a GET, POST és DELETE HTTP kéréseket.


## Models

A Model rétegbeli osztályokban vannak az adatok köztes modelljei. Ezt használjuk a kliens és a szerver közti kommunikáció során.

![](https://user-images.githubusercontent.com/32750497/205608427-3e1f6e59-7313-403e-86a3-09b03571171b.PNG)

A megvalósított modellek:

* CaffFile - A CAFF fájlt reprezentáló osztály.

* CaffPreview - Felelős a CAFF fájlok előnézetének megjelenítéséért. Itt történik a parseolás, így a natív parserrel való összeköttetés is.

* Comment - A kommentet reprezentáló osztály.

* NewCaff - Az újonnan feltöltött CAFF-ok osztálya 

* NewComment - Az újonnan hozzáadott kommentek osztálya.

## DAL

A Data Access Layer osztályai reprezentálják az adatbázisból elérhető adatokat.

![](https://user-images.githubusercontent.com/32750497/205610255-aa2c28be-e88e-41dc-bfa9-5b86e0ff3dce.PNG)

Itt a CAFF-ok és a kommentek adatbázis-beli elemként jelennek meg, illetve az adatbáziskontextus, amely kezeli az adatok bekötését a rendszerbe.

* Caff - A CAFF fájlt reprezentáló elem.

* Comment - A kommenteket reprezentáló elem.

* DataDrivenDbContext - Az adatbázis kontextus.

# Biztonsági funkciók

Alkalmazásunk biztonságossá tételéhez több funkciót is bevezettünk a rendszerbe. A felhasználókezeléshez Firebase-t használtunk, figyelembe vettük a Cross-origin problémát, és próbálkoztunk HTTPS-en keresztüli kommunikációval is.

## Felhasználókezelés - Firebase

A felhasználók kezelését, auzhorizációját Firebase és Firestore adatbázis segítségével implementáltuk frontend oldalon. A Firebase egy Google által fejlesztett backend szolgáltatás, rendkívül széles eszköztárral. A Firestore az egyik, a Firebase-t kiegészítő szolgáltatás, amely felhő alapú adatbázist biztosít alkalmazásunk számára. Ezekkel az eszközökkel biztonságos bejelentkezést tudtunk implementálni, miközben az adatbázist mind kliens, mind szerver oldalról elérünk. 

A Firebase minden felhasználóhoz generál egy User UID-t, amely elérhető a szerverünk számára, és ezalapján a felhasználók adatai, így a jogosultságaik lekérhetőek. Bejelentkezés után a felhasználók kapnak egy tokent, amelyet a Firebase leküld a szervernek. Ennek ellenőrzésével validálhatjuk a felhasználó kilétét. Ezalapján minden egyes kéréshez generálunk egy custom tokent, amely segítségével az egyes felhasználók jogosultságai minden kérésnél ellenőrizhetők.

## Cross-origin probléma - Proxy

A szerver és a kliens kommunikációja során felmerül a cross-origin probléma. A böngészők általában letiltják a háttérben történő kommunikációt, hogy ne tudjanak bizalmas információkat átküldeni egymás között. Ezért az alkalmazásunkhoz létrehoztunk egy proxy-t, amellyel az API hívásokat biztonságosan át tudjuk irányítani a szerverre.

## HTTPS - SSL Certificate-ek

Alkalmazásunkba be szerettük volna vezetni HTTP helyett a HTTPS-en keresztül történő kommunikációt. Megfelelő erőforrások hiányában self-signed SSL Certificate-et tudtunk generálni, amelyet a REST nem támogat, így letiltotta a HTTPS kommunikációt. Emiatt végül ezt kivettük az alkalmazásunkból, azonban, amennyiben nem saját magunk által aláírt tanúsítványunk lenne, ezzel is kiegészülhetne az alkalmazás.

# Backend tesztelése

A kódbázist állandó code review-kkal ellenőriztük, illetve a Postman-t és a sonarqube-ot használtuk a megfelelő működés ellenőrzésére. A [natív parsert](https://github.com/PetoAdam/caffstore/wiki/Nat%C3%ADv-komponens) statikus és dinamikus módszerekkel is teszteltük, ahogy az annak dokumentációjában részletezésre került.

## Postman

A HTTP kérések sikerességét a fejlesztés során a Postman segítségével teszteltük. Ezzel az összes API hívást tudtuk tesztelni, rájöttünk, ha valahol probléma van.

![](https://user-images.githubusercontent.com/32750497/205509061-83aa4ef2-3157-4a74-b835-55e000965485.png)

## Sonarqube

![](https://user-images.githubusercontent.com/32750497/205628561-ed2688aa-0298-4760-9809-33ee955e7d60.PNG)
![](https://user-images.githubusercontent.com/32750497/205629101-11c04c5e-e4b4-4e0a-9901-e1588186d72a.PNG)

A sonarqube segítségével teszteltük a backend sérülékenységeit. Felhívta a figyelmünket néhány apró bugra. Kiderült, hogy lehetséges null értékek átadása az adatbázisnak, amelyet javítottunk.

![](https://user-images.githubusercontent.com/32750497/205628136-e2a8a39f-a1b3-4fda-90be-107e5050f9de.png)

A Docker konténer indításánál jelzett még egy nagyobb kockázatot, amelyet csak a forráskódhoz való közvetlen hozzáféréssel lehetne kompromittálni.

![](https://user-images.githubusercontent.com/32750497/205629861-b0ef47f7-845a-4174-ad79-44a2c8ca5ac3.png)

Összességében megfelelőnek találta a Sonarqube a backend kódját.





