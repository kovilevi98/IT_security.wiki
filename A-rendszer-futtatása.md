## Backend

A Backend alkalmazás futtatható Visual Studio segítségével. A fájlok között a Backend/IT_security_backend.sln fájlt kell megnyitnunk ahhoz, hogy betöltsük a projektet. Ezután válasszuk ki a képen látható `It_security_api` konfigurációt és futtathatjuk is az alkalmazást

![visual studio config](https://github.com/kovilevi98/IT_security/blob/main/images/visual_studio_config_selection.png)

Ezután az alkalmazásnak el kell indulnia a `https://localhost:5001/` címen és alapértelmezetten egy böngészőben megnyílik az elkészült API Swagger dokumentuma.
![visual studio config](https://github.com/kovilevi98/IT_security/blob/main/images/swagger.PNG)

## Frontend

A frontend alkalmazás egy flutter projekt, legegyszerűbben egy androidos készülékkel lehet tesztelni, ehez a [flutter](https://docs.flutter.dev/get-started/install) telepítése szükséges. Szükséges hogy egy hálózaton legyünk azzal a számítógéppel, ami a backend-et futtatja, majd az IT_security/mobile/lib/generated/api.dart fájlban szükséges átírni a basePath-t a backend számítógép IP címére, és portjára. Ezután a 'flutter pub get' parancs letölti a megfelelő dependenciákat, a 'flutter run' telepíti az alkalmazást a csatlakoztatott készülékre. Helyi hálózaton developer módban, sajnos csak a http kérések működnek, de amint a backend egy rendes szerverre felkerül már https a https kommunikáció is elérhető.