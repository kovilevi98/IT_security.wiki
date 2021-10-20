vihima06@crysys.hu 

Specifikáció

# KÖVETELMÉNYEK

## Use-case-ek felsorolása
o User management: regisztráció, login, admin felhasználó törléssel és adatmódosítással
![usecase1](https://github.com/kovilevi98/IT_security/blob/72bb920f148b7a30c75637570cacf58671a09e10/images/image5.png)


Cím
User managment
Leírás
A felhasználó managment interakciói
Actor
User, Admin user
Forgatókönyv
1.A felhasználó regisztrál
1.A A felhasználó helyes adatokat ad meg, megtörténik a regisztráció
1.B A felhasználó hibás adatokat ad meg, sikertelen a regisztráció
Forgatókönyv
1.A felhasználó bejelentkezik
1.A A felhasználó helyes adatokat ad meg, megtörténik a belépés
1.B A felhasználó hibás adatokat ad meg, sikertelen a belépés
Forgatókönyv
1.A felhasználó töröl egy elemet
1.A A felhasználó töröl egy elemet
1.B A felhasználó nem admin user, ezért sikertelen a törlés
Forgatókönyv
1.A felhasználó módosít egy elemet
1.A A felhasználó helyes adatokat ad meg,sikeres az adatmódosítás
1.B A felhasználó nem admin user, ezért sikertelen a törlés



o CAFF funkcionalitás: feltöltés, letöltés, keresés, kommentek hozzáfűzése (1 pont)


Cím
CAFF műveletek
Leírás
A felhasználó CAFF műveletei
Actor
User
Forgatókönyv
1.A felhasználó feltölt egy fájlt 
1.A A felhasználó helyes adatokat ad meg, megtörténik a feltöltés
1.B A felhasználó hibás adatokat ad meg, sikertelen a feltöltés
Forgatókönyv
1.A felhasználó letölt egy fájlt
1.A Sikeres a letöltés
1.B Sikertelen a letöltés
Forgatókönyv
1.A felhasználó keres egy elemet
1.A Sikeres a keresés
1.B Sikertelen a keresés
Forgatókönyv
1.A felhasználó keres egy elemet
1.A Sikeres a keresés
1.B Sikertelen a keresés



THREAT, RISK, VULNERABILITY ANALYSIS
ADATFOLYAM DIAGRAM

THREAT-EK

ABUSE CASE-EK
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
BIZTONSÁGI MECHANIZMUSOK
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

DESIGN


Komponens diagram

Sikeres feltöltés

Sikertelen feltöltés

Sikeres felhasználói adat módosítás

Sikertelen felhasználói adat módosítás

TESZTELÉSI TERVEK
Funkcionális tesztelés (1 pont)
Biztonsági tesztelés
o Coding standard kiválasztva (1 pont)

A tárgyhonlapon talált ajánlott coding standard-ok alapján a SEI CERT coding standards-ot választottuk. Azokhoz a fejlesztő környezetekhet, nyelvekhez amihet nem található meg ez a standard(pl: Flutter) ott az aktuális nyelv ajánlásait fogjuk követni.

o Coding standard betartásához statikus elemző (1 pont)

Az adott fejlesztő környezethet megtalálható Linter plugint fogjuk használni, aminek a kiválasztott coding standad-ot meg lehet adni.

A csapat repository-hoz a SonarCloud rendszerét kötjük be, így mindegy egyes commit-nál illetve pull requestnél lefut egy plusz statikus teszt.

o Natív CAFF parser dinamikus tesztelése (1 pont)

A parser teszteléséhez egyrész unit teszteket készítünk melyek a kapott teszt fájlokkal próbálják ki a parsert. Másrészt integrációs tesztként az API végpontokon keresztül töltjük fel a fájlokat és úgy hívjuk meg a parser modult.

