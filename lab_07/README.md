# Lab 07 – Galeria zdjęć, kamera, geolokalizacja i REST API

## Co zostało zrealizowane

W ramach laboratorium została utworzona aplikacja Ionic React z wykorzystaniem technologii Capacitor, umożliwiająca robienie zdjęć, zapisywanie ich w pamięci urządzenia oraz pobieranie informacji o lokalizacji i temperaturze.

Zrealizowane zostały:

- utworzenie zakładki „Galeria”,
- obsługa aparatu za pomocą Capacitor Camera,
- wyświetlanie zdjęć w siatce po dwa w rzędzie,
- utworzenie własnego hooka `usePhotoGallery`,
- zapisywanie zdjęć za pomocą Filesystem,
- przechowywanie listy zdjęć za pomocą Preferences,
- odczytywanie zapisanych zdjęć po ponownym uruchomieniu aplikacji,
- pobieranie współrzędnych za pomocą Geolocation,
- wyświetlanie współrzędnych z dokładnością do czterech miejsc po przecinku,
- pobieranie aktualnej temperatury z REST API Open-Meteo,
- dodanie platformy Android,
- konfiguracja uprawnień dostępu do lokalizacji,
- uruchomienie i przetestowanie aplikacji w emulatorze Androida.

## Uruchomienie

Po pobraniu projektu należy zainstalować zależności:

```bash
npm install
```

Następnie uruchomić aplikację:

```bash
ionic serve
```

Aplikacja uruchamia się pod adresem:

```text
http://localhost:8100
```

### Uruchomienie na Androidzie

W celu uruchomienia aplikacji na Androidzie należy zbudować projekt:

```bash
ionic build
```

Następnie zsynchronizować projekt z platformą Android:

```bash
ionic cap sync
```

Otworzyć projekt w Android Studio:

```bash
ionic cap open android
```

W Android Studio należy wybrać emulator lub podłączone urządzenie i uruchomić aplikację za pomocą przycisku Run.

## Aplikacja Ionic React

Projekt został utworzony na podstawie szablonu Ionic React z trzema zakładkami.

![Początkowa aplikacja](screeny/screen1.jpg)

## Galeria zdjęć

Druga zakładka została zmieniona na „Galeria”. Na dole ekranu znajduje się przycisk aparatu wykonany za pomocą `IonFab` i `IonFabButton`.

![Zakładka Galeria](screeny/screen2.jpg)

## Robienie i zapisywanie zdjęć

Zdjęcia można wykonywać za pomocą aparatu lub wybierać z dysku komputera podczas korzystania z przeglądarki.

Zdjęcia są wyświetlane po dwa w rzędzie z wykorzystaniem komponentów `IonGrid`, `IonRow` oraz `IonCol`.

Dzięki Filesystem i Preferences zdjęcia pozostają w galerii po odświeżeniu strony oraz ponownym uruchomieniu aplikacji.

![Galeria zapisanych zdjęć](screeny/screen3.jpg)

## Geolokalizacja

Do każdego nowego zdjęcia przypisywana jest szerokość i długość geograficzna pobrana za pomocą Geolocation.

Podczas testowania aplikacji w przeglądarce lokalizacja była ustawiana za pomocą panelu Sensors w Chrome DevTools.

Przykładowe współrzędne:

- Gdańsk: 54.3520, 18.6466,
- Katowice: 50.2649, 19.0238.

![Zdjęcia ze współrzędnymi](screeny/screen4.jpg)

## Pobieranie temperatury z REST API

Na podstawie współrzędnych geograficznych aplikacja pobiera aktualną temperaturę z serwisu Open-Meteo za pomocą `fetch`.

Temperatura jest wyświetlana pod zdjęciem obok współrzędnych geograficznych i zapisywana razem z pozostałymi danymi zdjęcia.

Podczas testowania aplikacji otrzymano następujące wartości:

- Gdańsk: 0.8 °C,
- Katowice: -4.2 °C.

![Galeria ze współrzędnymi i temperaturą](screeny/screen5.jpg)

## Odpowiedź REST API

Poprawność pobierania danych została sprawdzona w zakładce Network w narzędziach deweloperskich przeglądarki.

Zapytania do Open-Meteo zwracały status HTTP 200, a temperatura była odczytywana z pola `current.temperature_2m` odpowiedzi JSON.

Na zrzucie odpowiedzi API dla Gdańska widoczna jest temperatura 0.7 °C. Jest to wynik osobnego pomiaru.

![Odpowiedź API Open-Meteo – Network Response](screeny/screen7.jpg)

## Aplikacja na Androidzie

Aplikacja została uruchomiona w Android Studio na emulatorze Medium Phone API 37.0.

Sprawdzono działanie aparatu, pobieranie lokalizacji GPS, pobieranie temperatury oraz zapisywanie zdjęć w pamięci urządzenia.

Lokalizacja emulatora została ustawiona na Katowice.

Otrzymane dane:

- szerokość geograficzna: 50.2649,
- długość geograficzna: 19.0238,
- temperatura: -4.2 °C.

Po zamknięciu i ponownym uruchomieniu aplikacji zdjęcie wraz ze współrzędnymi i temperaturą pozostało w galerii.

![Aplikacja uruchomiona na Androidzie](screeny/screen6.jpg)

## Trudności / refleksja

Najwięcej uwagi wymagało poprawne skonfigurowanie geolokalizacji w przeglądarce i emulatorze Androida.

Początkowym problemem było również zablokowanie wykonywania skryptów npm przez PowerShell.

Istotne było ustawianie właściwych współrzędnych przed dodaniem każdego zdjęcia oraz sprawdzenie odpowiedzi REST API w narzędziach deweloperskich.

Przydatne było poznanie sposobu zapisywania danych w pamięci urządzenia oraz wykorzystania tego samego kodu aplikacji w przeglądarce i na Androidzie.
