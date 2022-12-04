Alkalmazásunk backendje az ASP.Net Core 3.1 felett készült, C# nyelven. A C++ nyelven implementált parsert Docker konténer segítségével kötöttük be az alkalmazásba. 
 
# Felépítés

A szerver átfogó felépítése az alábbi ábrán látható.

![A szerver felépítése](https://user-images.githubusercontent.com/32750497/205506440-de7eec71-6572-4739-b03f-9fc7cdef0fba.jpg)

A Controller osztályok felelősek az endpointok létrehozásáért. Ezek az osztályok kezelik a beérkező kéréseket.

A Model rétegbeli osztályokban vannak az adatok köztes modelljei. Ezt használjuk a kliens és a szerver közti kommunikáció során.

A Data Access Layer osztályai reprezentálják az adatbázisból elérhető adatokat.

Ezek mellett megjelenik még három osztály. A Startup és a Program osztályok felelősek a webalkalmazás felépítéséért és elindításáért. A base64Converter pedig a fájlok megfelelő gif formátumra hozását végzi.

## Controllers

## Models

## DAL


# Backend tesztelése

A kódbázist állandó code review-kkal ellenőriztük, illetve a Postman-t és a sonarqube-ot használtuk a megfelelő működés ellenőrzésére. A [natív parsert](https://github.com/PetoAdam/caffstore/wiki/Nat%C3%ADv-komponens) statikus és dinamikus módszerekkel is teszteltük, ahogy az annak dokumentációjában részletezésre került.

## Postman

A HTTP kérések sikerességét a Postman segítségével teszteltük.

![](https://user-images.githubusercontent.com/32750497/205509061-83aa4ef2-3157-4a74-b835-55e000965485.png)

## Sonarqube

A sonarqube segítségével teszteltük a backend sérülékenységeit. Felhívta a figyelmünket néhány apró bugra, mint lehetséges null értékek adása az adatbázisnak, de ezek nem jelentenek problémát, a buildelés során warningként jelentek meg. Összességében azonban megfelelőnek találta a backend kódját.

![](https://user-images.githubusercontent.com/32750497/205508591-70994e13-885a-4813-83fb-e90976c97cff.PNG)


