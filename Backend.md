Alkalmazásunk backendje az ASP.Net Core 3.1 felett készült, C# nyelven. A C++ nyelven implementált parsert Docker konténer segítségével kötöttük be az alkalmazásba. A felhasználók bejelentkezését és authentikációját a Firebase felhasználásával oldottuk meg.
 
# Felépítés

A szerver átfogó felépítése az alábbi ábrán látható. 

![A szerver felépítése](https://user-images.githubusercontent.com/32750497/205506440-de7eec71-6572-4739-b03f-9fc7cdef0fba.jpg)

A Controllers, Models és DAL osztályai lejjebb kerülnek részletezésre. Ezek mellett megjelenik még három osztály. A Startup és a Program osztályok felelősek a webalkalmazás felépítéséért és elindításáért. A base64Converter pedig a fájlok megfelelő gif formátumra hozását végzi.

## Controllers

A Controller osztályok felelősek az endpointok létrehozásáért. Ezek az osztályok kezelik a beérkező kéréseket. Négy kontroller osztályunk van, az Authorization, a CaffController, a CommentsController és a UsersController.

![](https://user-images.githubusercontent.com/32750497/205510812-009e7789-0218-4081-92da-6e2cfde787d1.PNG)


### Authorization

Ez az osztály a felhasználók authentikációját kezeli. A felhasználók belépésének biztonságos megvalósítását a Firebase segítségével oldottuk meg. Ez teszi lehetővé a felhasználók jogosultságainak megfelelő kezelését.

### CaffController

A CaffController felelős a CAFF fájlok lekérésének, módosításának és törlésének kezeléséért. Ennek megfelelően implementáltunk HTTP GET, PUT és DELETE műveleteket.

### CommentsController

A CommentsController-ben a kommentek endpointjait implementáltuk, azaz a GET, POST és DELETE HTTP kéréseket.

### UsersController

A UsersController-ben a felhasználókkal kapcsolatos HTTP kérések vannak implementálva. Itt POST, GET, PUT és DELETE műveleteket hoztunk létre, figyelve a megfelelő jogosultságokra. 

## Models

A Model rétegbeli osztályokban vannak az adatok köztes modelljei. Ezt használjuk a kliens és a szerver közti kommunikáció során.

![](https://user-images.githubusercontent.com/32750497/205511883-6d51b8c0-e013-4328-9228-424137532c9a.PNG)

### CaffFile
A CAFF fájlt reprezentáló osztály.

### CaffPreview

Ez az osztály felelős a CAFF fájlok előnézetének megjelenítéséért. Itt történik a parseolás, így a natív parserrel való összeköttetés is.

### Comment

A kommentet reprezentáló osztály.

### CustomToken

A bejelentkezéshez szükséges Token osztály.

### LoginInfo

A bejelentkezési adatokat reprezentáló osztály.

### NewCaff

Az újonnan feltöltött CAFF-ok osztálya 

### NewComment

Az újonnan hozzáadott kommentek osztálya.

### NewUser

Az újonnan regisztrált felhasználók osztálya.

### User

A felhasználókat reprezentáló osztály.

## DAL

A Data Access Layer osztályai reprezentálják az adatbázisból elérhető adatokat.

![](https://user-images.githubusercontent.com/32750497/205512857-0d0d95fb-0b85-4eda-ae9d-276ccc486bcb.PNG)


### Caff

A CAFF fájlt reprezentáló elem az adatbázishoz.

### Comment

A kommenteket reprezentáló elem az adatbázishoz.

### User

A felhasználókat reprezentáló elem az adatbázishoz.

### DataDrivenDbContext

Az adatbázis kontextus.


# Biztonsági funkciók

## Felhasználókezelés - Firebase

## CORS - Proxy

## HTTPS - SSL Certificate-ek

# Backend tesztelése

A kódbázist állandó code review-kkal ellenőriztük, illetve a Postman-t és a sonarqube-ot használtuk a megfelelő működés ellenőrzésére. A [natív parsert](https://github.com/PetoAdam/caffstore/wiki/Nat%C3%ADv-komponens) statikus és dinamikus módszerekkel is teszteltük, ahogy az annak dokumentációjában részletezésre került.

## Postman

A HTTP kérések sikerességét a Postman segítségével teszteltük.

![](https://user-images.githubusercontent.com/32750497/205509061-83aa4ef2-3157-4a74-b835-55e000965485.png)

## Sonarqube

A sonarqube segítségével teszteltük a backend sérülékenységeit. Felhívta a figyelmünket néhány apró bugra, mint lehetséges null értékek adása az adatbázisnak, de ezek nem jelentenek problémát, a buildelés során warningként jelentek meg. Összességében azonban megfelelőnek találta a backend kódját.

![](https://user-images.githubusercontent.com/32750497/205508591-70994e13-885a-4813-83fb-e90976c97cff.PNG)


