# Analiza

## Użytkownicy
W aplikacji mają znajdować się konta użytkowników. Każdy nowy użytkownik będzie mógł zarejestrować się na stronie. W trakcie rejestracji user będzie musiał podać nazwę użytkownika po której będzie rozpoznawany w systemie, hasło, oraz rolę jaką chce pełnić w systemie. Rolę do wyboru będą dwie: 
- Łowca głów
- Klient (łowców głów)
Ponadto jeżeli user wybierze rolę Bounty Huntera, dodatkowo będzie musiał wybrać swój obszar działania.

## Obszary działania
W R1 będzie to tylko spójnik pomiędzy zleceniem na ofiarę a obszarem działalności BH. Każde zadanie usunięcia klienta, zlecone przez zleceniodawce będzie posiadać informację podaną przez zleceniodawcę o tym, gdzie się znajduję potencjalna ofiara, a BH będą mogli przyjąć zlecenia tylko z ich obszaru działania.

## Dodawanie zleceń
Zleceniodawcy (Klienci) mają możliwość utworzenia zlecenia. Zlecenie może być w 5 różnych statusach: 
- utworzone - dokument świeżo utworzony lub poprzedni zleceniobiorca nie żyje
- przyjęte - dokument posiada przypisanego łowce
- wykonane - łowca zatwierdza wykonanie zadania
- zatwierdzone/zamknięte - klient potwierdza, że łowca wykonał zadanie
- anulowane - zleceniodawca może anulować zlecenie lub zeleceniodawca padł ofiarą innego zlecenia

### Tworzenie zlecenia
- wybór ofiary
- wybór jej lokalizacji
- wysokość wynagrodzenia (w R2 dodamy walutę)
- termin do jakiego ma zostać zrealizowane zadanie

Zlecenie może posiadać tylko jednego zleceniodawcę i zleceniobiorcę. Utworzony domyślnie jest w statusie utworzony

## Przyjmowanie zleceń
Łowcy powinni dostać widok na którym będą mogli przypisać się do zleceń dostępnych dla ich lokalizacji, którą zdefiniowali w trakcie rejestracji. Zlecenie do którego przypisał się BH przechodzi w stan przyjęte

## Widok przyjętych zleceń
BH ma możliwość podglądu zleceń, których jest zleceniobiorcą. Na tym samym widoku powinien mieć możliwość potwierdzenia wykonania zadania. Potwierdzenie powinno przenieść zlecenie w status wykonane.

## Widok zleconych zleceń
Klient ma możliwość poglądu, edycji swoich zleceń oraz podglądu statusów. Zlecenia które są w statusie wykonane powinny mieć możliwość zatwierdzenia przez klienta, że zostały wykonane.

# Słownik
- Ofiara - Łowca albo Klient