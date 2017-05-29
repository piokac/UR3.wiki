Welcome to the UR3 wiki!

# funkcjonalność dla UR3CPP
Tutaj proszę wpisywać funkcjonalność rozpoczynając każdą linię od znaku *, proszę podawać jaki moduł jej wymaga
* pobieranie przez moduł aktualnego położenia końcówki manipulatora [kalibracja]
* odczytuje dane z manipulatora [wszystkie moduły]
* możliwość poruszania końcówką manipulatora podając wektor prędkości [gamepad i myo]
* sygnał dla zmiany parametrów [wizualizacja i ustawienia]
* udostępnienie komend movej, movep, movel


# funkcjonalność dla modułu Kalibracji
Tutaj proszę wpisywać funkcjonalność rozpoczynając każdą linię od znaku *, proszę podawać jaki moduł jej wymaga
* tutaj wpisać wymaganą funkcjonalność

# funkcjonalnośc dla modułu Gamepad
* funkjconalność 1
* funkcjonalność 2

# funkcjonalnośc dla modułu Myo
* funkjconalność 1
* funkcjonalność 2

# funkcjonalnośc dla modułu Polyline2UR
* aplikacja umożliwiająca rysowanie linii
* pobieranie współrzędnych linii narysowanej w aplikacji i przedstawienie ich jako wektory

# funkcjonalnośc dla modułu Text2Keyboard
* funkjconalność 1
* funkcjonalność 2

# funkcjonalnośc dla modułu ControlPanel
* funkjconalność 1
* funkcjonalność 2

# funkcjonalnośc dla modułu Wizualizacja
* Rysowanie (pobieranie danych o kątach) [wszystkie moduły]
* Dodawanie obiektów do sceny [Polyline2UR, Text2Keyboard]
* Rysowanie za pomocą narzędzia [Polyline2UR]

# funkcjonalność modułu Ustawień
* zapis ustawień do pliku (parametry - plik .bin, właściwości - plik .ini)
* zmiana parametrów pozostałych modułów (modalne okno dialogowe z ustawieniami odpowiednimi dla danego modułu - wykrywanie klasy żądającej zmiany ustawień dzięki makrze Q_PROPERTY i metadanym)
* przechowywanie ustawień (parametry - struktura, właściwości - QSettings)