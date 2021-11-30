## Backend

## Frontend

A frontend alkalmazás egy flutter projekt, legegyszerűbben egy androidos készülékkel lehet tesztelni, ehez a [flutter](https://docs.flutter.dev/get-started/install) telepítése szükséges. Szükséges hogy egy hálózaton legyünk azzal a számítógéppel, ami a backend-et futtatja, majd az IT_security/mobile/lib/generated/api.dart fájlban szükséges átírni a basePath-t a backend számítógép IP címére, és portjára. Ezután a 'flutter pub get' parancs letölti a megfelelő dependenciákat, a 'flutter run' telepíti az alkalmazást a csatlakoztatott készülékre. Helyi hálózaton developer módban, sajnos csak a http kérések működnek, de amint a backend egy rendes szerverre felkerül már https a https kommunikáció is elérhető.