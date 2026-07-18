# 🎬 System VOD

System VOD to wieloplatformowa aplikacja umożliwiająca przeglądanie katalogu filmów, odtwarzanie zwiastunów oraz pobieranie materiałów wideo do oglądania w trybie offline.

Projekt został zrealizowany jako praca inżynierska i obejmuje trzy wersje aplikacji:

- 🌐 aplikację internetową,
- 💻 aplikację desktopową,
- 📱 aplikację mobilną.

Do implementacji wykorzystano React, React Native oraz Firebase. Informacje o filmach pobierane są z bazy TMDB, natomiast aplikacja mobilna umożliwia pobieranie zakodowanych materiałów i ich odtwarzanie bez połączenia z Internetem. 


## 🖼️ Prezentacja aplikacji


### Logowanie

<img width="1863" height="922" alt="image" src="https://github.com/user-attachments/assets/e91df581-d9c5-4d12-8a8e-3bbbd058c235" />


---

### Strona główna

<img width="1848" height="923" alt="image" src="https://github.com/user-attachments/assets/028850cd-e89d-4eb2-82c6-2e798a257f8e" />


---

### Szczegóły filmu

<img width="1846" height="926" alt="image" src="https://github.com/user-attachments/assets/25361d82-dac7-45da-a27a-a693c8300373" />


---

### Odtwarzanie zwiastuna

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/05e983e8-a438-4735-98bd-2a8b6f0d7fd7" />


---

### Aplikacja desktopowa
Interfejs aplikacji desktopowej jest taki sam jak w wersji webowej. Aplikacja została przygotowana z wykorzystaniem technologii **Tauri**, dzięki czemu działa jako natywny program desktopowy.

<img width="1280" height="799" alt="image" src="https://github.com/user-attachments/assets/aab24360-68a1-4484-9cec-79ceaadaab66" />


---

### Aplikacja mobilna

<img width="49%" height="49%" alt="image" src="https://github.com/user-attachments/assets/c1cd455c-fc9d-4e21-a5d7-65d4db6a8bdc" />
<img width="49%" height="49%" alt="image" src="https://github.com/user-attachments/assets/031957da-5567-45eb-8e80-279cdf01fdb0" />
<img width="49%" height="49%" alt="image" src="https://github.com/user-attachments/assets/129f18c6-fb2e-4ab9-9dec-dc291a85180d" />
<img width="49%" height="49%" alt="image" src="https://github.com/user-attachments/assets/1b3f6d42-b67b-4054-8b3c-6b4c28314cd7" />


---


## ✨ Funkcjonalności

### Zarządzanie użytkownikami

- rejestracja nowych użytkowników,
- logowanie z wykorzystaniem Firebase Authentication,
- walidacja danych logowania,
- obsługa komunikatów błędów podczas autoryzacji. 

### Katalog filmów

- wyświetlanie listy filmów,
- pobieranie danych z TMDB API,
- prezentacja opisów i podstawowych informacji,
- wyświetlanie plakatów filmowych,
- losowe tło aplikacji generowane z plakatów filmów. 

### Odtwarzanie materiałów

- oglądanie zwiastunów,
- odtwarzanie materiałów online,
- prezentacja szczegółów wybranego filmu. :contentReference[oaicite:5]{index=5}

### Funkcje mobilne

- pobieranie zakodowanych plików wideo,
- zapisywanie filmów na urządzeniu,
- przeglądanie pobranych materiałów,
- odtwarzanie filmów w trybie offline. 

### Wersja desktopowa

- aplikacja przygotowana z wykorzystaniem Tauri,
- wspólny kod z aplikacją webową,
- możliwość uruchamiania jako natywna aplikacja systemu Windows. 



## 🛠️ Technologie

### Frontend

- React
- React Native
- TypeScript
- JavaScript
- HTML5
- CSS3

### Biblioteki

- Redux
- Axios
- React Router
- React Player
- React Scroll
- RN Fetch Blob

### Backend i usługi

- Firebase Authentication
- Firebase
- Google Cloud
- TMDB API

### Desktop

- Tauri


## 🏗️ Architektura projektu

Projekt składa się z trzech współpracujących aplikacji:

### 🌐 Aplikacja webowa

Odpowiada za przeglądanie katalogu filmów, logowanie użytkowników, odtwarzanie zwiastunów oraz prezentację informacji pobieranych z TMDB API.

### 💻 Aplikacja desktopowa

Powstała na bazie wersji webowej przy użyciu Tauri i zapewnia identyczną funkcjonalność w formie aplikacji natywnej.

### 📱 Aplikacja mobilna

Oprócz funkcji dostępnych w aplikacji webowej umożliwia pobieranie zakodowanych materiałów wideo oraz ich odtwarzanie bez dostępu do Internetu. 



## 🎯 Cel projektu

Celem projektu było stworzenie kompletnego systemu VOD zapewniającego wygodny dostęp do materiałów wideo z poziomu różnych urządzeń.

Podczas realizacji szczególny nacisk położono na:

- wieloplatformowość,
- bezpieczeństwo autoryzacji użytkowników,
- integrację z zewnętrznym API,
- responsywny interfejs,
- możliwość oglądania materiałów offline. 



## 📈 Możliwości rozwoju

Projekt może zostać rozszerzony o:

- system subskrypcji,
- płatności online,
- rekomendacje filmów,
- listę ulubionych,
- playlisty,
- wyszukiwarkę z dodatkowymi filtrami,
- synchronizację danych pomiędzy urządzeniami,
- bardziej zaawansowany mechanizm szyfrowania pobieranych materiałów. :contentReference[oaicite:10]{index=10}


## ℹ️ Informacje

Kod źródłowy projektu nie został udostępniony publicznie. Repozytorium stanowi prezentację projektu oraz jego najważniejszych funkcjonalności.

