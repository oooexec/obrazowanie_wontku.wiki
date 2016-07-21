# INSTRUKCJA OBSŁUGI DODATKU

***

## Spis Treści
1. Instalacja
2. Opis jak korzystać z dodatku oraz opis interfejsu użytkownika
3. Opis jak działa i jak używać panelu konfiguracji dodatku

***
## 1. Instalacja
Obecnie dodatek jeset w wersji alfa i jest niepodpisany przez Mozillę. Aby zainstalowaś:
- pobierz najnowszy plik xpi dodatku z tego folderu: [folder z najnowszym plikiem xpi dodatku](https://github.com/oooexec/obrazowanie_wontku/tree/master/najnowszy_gotowy_plik_dodatku)
- **about:config** i ustaw opcję **xpinstall.signatures.required** na **false**
- przeciągnij plik **xpi** dodatku na okno przeglądarki, po chwili powinien pokazać się komunikat z prośbą o potwierdzenie instalacji
- nacisnij **Instaluj**
- jeżeli instalacja przebiegnie pomyślnie obok pasku adresu lub w menu powinien pokazać się przycisk z ikoną oka

## 2. Opis jak korzystać z dodatku oraz opis interfejsu użytkownika
- obsługa opiera sie o jeden, główny przycisk, który ma ikonę oka
- oko może być otwarte albo zamknięte
- kliknięcie albo otwiera albo zamyka oko (włączając lub wyłączając działanie dodatku)
- kiedy oko jest otwarte, na przy każdym wpisie mikroblogu (na znikającym pasku) pojawią się dwa przyciski z aparatem: **"Zrób zdjęcie wątku"** i **"Zrób zdjęcie wpisowi"**
- naciskając **"Zrób zdjęcie wątku"** zosanie pobrany zrzut ekranu wszystkich załadowanych wpisów na wątku
- naciskając **"Zrób zjęcie wpisowi"** zosanie pobrany zrzut ekranu wpisu, w którym naciśnięto przycisk
- podczas zamykania oka (wyłączania dodatku), usuwane są wszystkie dodane "przyciski"
- podczas włączania dodatku, przyciski dodawane są na wszystkich kartach, na których jest otwarty mikroblog

## 3. Opis jak działa i jak używać panelu konfiguracji dodatku
Panel konfiguracji dodatku, umożliwia włączenie lub wyłączenie działania dodatku. Wykonuje się to  samo co po naciśnięciu na przycisk dodatku (ikona oka).
* Jeżeli opcja jest zaznaczona, to znaczy, że dodatek jest włączony, i doda przyciski we wpisach na stronach mikroblogu.
* Jeżeli opcja jest odznaczona, to znaczy, że dodatek pominie dodawanie przycisków we wpisach na stronach mikroblogu.