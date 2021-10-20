# Specifikáció

# KÖVETELMÉNYEK

## Use-case-ek felsorolása
o User management: regisztráció, login, admin felhasználó törléssel és adatmódosítással
![usecase1](https://github.com/kovilevi98/IT_security/blob/72bb920f148b7a30c75637570cacf58671a09e10/images/image5.png)

![usecase1_table](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image11.PNG)

o CAFF funkcionalitás: feltöltés, letöltés, keresés, kommentek hozzáfűzése
![usecase2](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image3.png)

![usecase2_table](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image10.PNG)


# THREAT, RISK, VULNERABILITY ANALYSIS
## ADATFOLYAM DIAGRAM
![adatfolyam](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image9.png)

## THREAT-EK
![threat](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image1.png)

## ABUSE CASE-EK
Spoofing:
  - access token
  - megjelenített név
  - felhasználói fiók

Tampering:
  - ellenőrizetlen adatok elfogadása
  - nem szabályos CAFF feltöltése
  - hálózati forgalom eltérítése
  - SQL injection

Repudiation:
  - log spammelés
  - automatizált tömeges regisztráció

Information disclosure:
  - access token ellopása a mobil eszközről
  - SQL injection
  - szószátyár hibaüzenetek
  - ismeretlen szoftverhibák kihasználása
  - feltöltött CAFF fájlok eredeti fájlneve
  - hálózati forgalom lehallgatása

Denial of Service:
  - egyszerre megjelenített sok képtől lefagy az app
  - api hálózati túlterhelése (hálózat)
  - CAFF feldolgozó túlterhelése (CPU, memória)
  - adatbázis megtöltése adattal (tárhely)

Elevation of Privilege:
  - CAFF feldolgozó kihasználása
  - végpontok authorizációja

## BIZTONSÁGI MECHANIZMUSOK
Spoofing:
  - JWT tokenek használata
  - jelszó házirend
  - brute force védelem

Tampering:
  - trust boundary-n kívülről jövő adatok validációja
  - CAFF ellenőrzése
  - HTTPS
  - EF Core keretrendszer használata (SQL injection védelem)

Repudiation:
  - CAPTCHA

Information disclosure:
  - access token titkosítása tároláskor
  - EF Core keretrendszer használata (SQL injection védelem)
  - fejlesztői hibaüzenetek kikapcsolása
  - tesztelés
  - generált fájlnevek használata feltöltés után
  - HTTPS

Denial of Service:
  - virtualizált lista a képek megjelenítéséhez
  - végpont rate limit
  - CAFF feldolgozó optimalizálása / CAFF feldolgozó várakozási sorral kiegészítése
  - felhasználónkénti kvóta

Elevation of Privilege:
  - CAFF feldolgozó tesztelése
  - authorizáció tesztelése

# DESIGN

## Komponens diagram
![uml1](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image2.png)

## Sikeres feltöltés
![uml2](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image6.png)

## Sikertelen feltöltés
![uml3](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image4.png)

## Sikeres felhasználói adat módosítás
![uml4](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image7.png)

## Sikertelen felhasználói adat módosítás
![uml5](https://github.com/kovilevi98/IT_security/blob/e7ec8483a2c1d01289c99c9b124bbd134009c141/images/image8.png)

# TESZTELÉSI TERVEK
## Funkcionális tesztelés 
## Biztonsági tesztelés
o Coding standard kiválasztva 

A tárgyhonlapon talált ajánlott coding standard-ok alapján a SEI CERT coding standards-ot választottuk. Azokhoz a fejlesztő környezetekhet, nyelvekhez amihet nem található meg ez a standard(pl: Flutter) ott az aktuális nyelv ajánlásait fogjuk követni.

o Coding standard betartásához statikus elemző 

Az adott fejlesztő környezethet megtalálható Linter plugint fogjuk használni, aminek a kiválasztott coding standad-ot meg lehet adni.

A csapat repository-hoz a SonarCloud rendszerét kötjük be, így mindegy egyes commit-nál illetve pull requestnél lefut egy plusz statikus teszt.

o Natív CAFF parser dinamikus tesztelése 

A parser teszteléséhez egyrész unit teszteket készítünk melyek a kapott teszt fájlokkal próbálják ki a parsert. Másrészt integrációs tesztként az API végpontokon keresztül töltjük fel a fájlokat és úgy hívjuk meg a parser modult.

