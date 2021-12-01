## Memória analízis
A valgrind eszköz használatával lefuttattuk a natív komponenst invalid és valid inputokkal. 

A következő kimenetet kaptuk minden esetben (helyenként több alloc-kal és free-vel de ezek száma mindig megegyezett):
![valgrind](https://user-images.githubusercontent.com/47641590/143583858-f9d185a4-326b-467a-a12f-1ff6898a0710.PNG)

## Dinamikus tesztelés

### Natív komponens
A /Nativ/caffs/invalid/ mappában található teszt fájlok úgy lettek elkészítve, hogy a bennük található adatok ne feleljenek meg a CAFF formátum leírásának. A fálokat a CAFF feldolgozón átfuttatva azt várjuk, hogy a program futása valamilyen hibával leálljon és ezt a feldolgozó jelezze.

A következő kivételeket kaptuk az egyes esetekben (minden teszteset hibás fájlt jelzett):
![nativ teszt fájlok](https://github.com/kovilevi98/IT_security/raw/main/images/image12.png.png)

### Backend
Integrációs teszteket írtunk, amelyek végigmennek az API hívási folyamaton logintól feltöltésig. A tesztek in-memory adatbázist használnak. Nem mockolunk. Natív komponensnél használt fileokat használtuk itt is.

A tesztek sikeresek lefutottak, nem találtak hibát a működésben.

![teszt eredmények](https://github.com/kovilevi98/IT_security/raw/main/images/integration_test_results.png)

## Static analytic tesztelés
A következőkben az egyes teszteken külön-külön végeztük el a statikus analízist.

### Mobile
A fejlesztés során az adnroid studio beépített SonarLint pluginját használtunk, melyhez a dart nyelvhez talált szabványt adtam meg. A fejlesztés során többször is futattam, így a kész kódon futattam sem talál már problémát.
![sonat lint](https://github.com/kovilevi98/IT_security/raw/main/images/13.PNG)

Végül a SonarQube statikus tesztelőjét is használtam, ahol csak minimális code smell keletkezett, de azok is csak generált fájlban találhatóak meg.
![sonat qube1](https://github.com/kovilevi98/IT_security/raw/main/images/14.PNG)

### Natív komponens
A natív komponens kódját a CppDepend statikus analízis eszközzel teszteltük. A CppDepend egy figyelmeztetést generált, az egyik függvény nem tartalmazta az ajánlott mennyiségű kommentet. Ezt kijavítva az ellenőrzés nem jelzett hibát vagy code smell-t.

![nativ statikus teszt](https://github.com/kovilevi98/IT_security/raw/main/images/image15.png)

### Backend
A Backend alkalmazás statikus elemzésére SonarCloud-ot használtunk, itt egy Github CI pipeline futtatja az analízist és küldi el az eredményeket a SonarCloud számára. Az analízis csak code smell-eket talált, komolyabb hibát nem.

![backend statikus teszt](https://github.com/kovilevi98/IT_security/blob/main/images/backend_sonarcloud.png)