# Analiza

## Użytkownicy
W aplikacji mają znajdować się konta użytkowników. Każdy nowy użytkownik będzie mógł zarejestrować się na stronie. W trakcie rejestracji user będzie musiał podać:
- nazwę użytkownika => po której będzie rozpoznawany w systemie
- hasło
- rolę => jaką chce pełnić w systemie.
- obszar działania (dla BH)

### Role:
- Łowca głów
- Klient (łowców głów)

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

### 30.10 Wstępna wersja backendu:
## Model:
# Base
Identifiable Entity -> wszystkie encje dziedziczą po tym obiekcie. Zawiera informacje o ID, Czasie utworzenia/modyfikacji, wersji.
# Świat:
Galaxy, Planet, District, PlaneType.
Galaktyka ma wiele planet, planeta wiele dystryktów, do dystrytków przypisane są kontrakty.
PlanetType to ENUM zawierający informacje o typie planety.
# Osoby:
Person, UserAccount, Victim, UserRole
Person jest klasą abstrakcyjną z własną tabelą, zawiera podstawowe informacje o danej osobie. UserAccount i Victim to odpowiednio Łowca/Klient i Ofiara. UserAccount zawiera informacje o loginie/haśle, aktywności konta oraz jego roli. Victim zawiera informacje o wieku (?) ofiary, tym czy jest wrażliwa na moc oraz o poziomie zagrożenia jakie stanowi.
Rozdzielamy na dwie klasy ponieważ Ofiara nie będzie miała konta (założenie). UserRole to ENUM z rolami użytkowników
# Recenzje:
Review
Każdy kontrakt ma przypisaną do siebie (jeden do jeden) recenzje. Wystawia ją klient, zadowolony (lub nie) z wykonanej usługi.
# Kontrakt:
Contract, ContractStatus, Priority.
Contract to kontrakt, encja trzyma wiele informacji. Kontrakt tworzy klient, łowca może go zaakceptować. Kontrakt ma informacje o ofierze, łowcy, kliencie, dystrykcie, recenzji. ContractStatus to ENUM z statusami kontraktu. Priority to ENUM z priorytetem kontraktu.
# Dict
Dict, DictType
Dict to po prostu słownik, żeby móc sobie po definicje strzelać do bazy. DictType to ENUM z typem słownika.

## DTO
Warstwa DTO bliźniacza do modelu tylko operuje na DTO. Nie działamy w kontrolerach (resoursach) na encjach bo to anti-pattern. Zawsze zwracamy DTO. Docelowo powstanie pewnie więcej, do różnych wyszukiwartek czy formularzy.

## Mapper
Mapery pomiędzy encjami a DTO oparte na MapStruct.

## Repository
Utworzono bazowe repozytorium generyczne po którym dziedziczą wszystkie inne repozytoria. Repozytoria utworzone dla wszystkich encji

## Service
Utworzono bazowy serwis generyczny po którym dziedziczą wszystkie inne serwisy. Definiuje on podstawowe metody potrzebne w wszystkich serwisach (np. findAll). Serwisy utworzone dla wszystkich encji.

## Resources (kontrollery)
Utworzono kontrolery dla wszystkich encji. Opierają się zawsze na tym samym schemacie REST. Każdy posiada injectowany mapper i odpowiedni serwis. Utworzono bazowe metody Get, Post, Put, Delete dla wszystkich resources. Do rozbudowy o wszystkie potrzebne metody.
