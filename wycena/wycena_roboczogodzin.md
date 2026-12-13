# Wycena czasowa realizacji projektu – System obsługi pizzerii

Wycena dla każdego modułu (diagramu przepływu danych poziomu 1), prac wspólnych oraz zadań wynikających z reakcji
na ryzyka. Tabele są w podziale na role, nie na osoby – przypisanie osób do ról i okresów opisuje plik
[zespol_i_kompetencje.md](zespol_i_kompetencje.md), a ryzyka plik [rejestr_ryzyk.md](rejestr_ryzyk.md).

## 2.0. Założenia projektu

- **Stawka:** 100 PLN/h dla wszystkich ról zespołu (jawne uproszczenie). Obejmuje czas pracy i nauki osób
  zespołu. Nie obejmuje licencji, hostingu ani usług zewnętrznych – te pozycje wycenia się osobno.
- **Wykonawca zewnętrzny:** 130 PLN/h – wyjątek od jednej stawki, bo stawka rynkowa freelancera zawiera narzut.
  Dotyczy wyłącznie planu działań dla ryzyka R3.
- **Zakres:** sieć lokali. Stoliki i rezerwacje, stany magazynowe, grafik i czas pracy oraz kurierzy są prowadzone
  osobno dla każdego lokalu; wspólne dla sieci są menu, konta użytkowników i raporty menedżera. Przypisanie danych
  do lokalu mieści się w zadaniach modelu danych (ZAM3, REZ3, HR3, MAG3, DOW3) i usług wspólnych (WSP5), bez
  dodatkowych godzin.
- **Odbiór:** w jednym lokalu pilotażowym wskazanym przez klienta. Wdrożenie systemu w kolejnych lokalach sieci to
  osobna usługa wyceniana według cennika (ryzyko R5).
- **Moduły:** można wdrażać osobno; obsługa dowozu wymaga modułu zamówień.
- **Identyfikatory zadań:** ZAM – zamówienia, REZ – rezerwacje, HR – obsługa HR, MAG – stany magazynowe,
  DOW – dowóz, WSP – prace wspólne, RYZ – reakcje na ryzyka.

## 2.1. Obsługa zamówień

| ID | Rola | Zadanie | Rezultat | Podstawa estymacji | rbh |
|---|---|---|---|---|---|
| ZAM1 | Analityk biznesowy | Opisać przebieg zamówienia | Reguły obsługi | 5 statusów (4 h) + reguły płatności i odbioru (4 h) | 8 |
| ZAM2 | Projektant UX/UI | Zaprojektować 4 widoki | Makiety w Figmie | 4 widoki × 2 h + komunikaty i poprawki (4 h) | 12 |
| ZAM3 | Programista backendu | Zapisać zamówienie i sprawdzić składniki | API zamówień | Model i migracja (8 h) + wyliczenie kwoty (6 h) + dostępność i testy (6 h) | 20 |
| ZAM4 | Programista backendu | Rozliczyć płatność | Status płatności i rachunek | 1 operator (8 h) + odmowa i ponowienie (10 h) + rachunek i próby (6 h) | 24 |
| ZAM5 | Programista backendu | Obsłużyć kuchnię i wydanie | Kolejka i status gotowości | Kolejka kuchni (8 h) + powiadomienie kelnera (4 h) + wydanie lub dowóz (4 h) | 16 |
| ZAM6 | Programista frontendu | Wdrożyć widoki i podłączyć API | 4 działające ekrany | Zamówienie (10 h), płatność (8 h), kuchnia (8 h), wydanie (6 h) | 32 |
| ZAM7 | Inżynier QA | Sprawdzić przebieg zamówienia | Wyniki testów | Pełne zamówienie z płatnością (3 h) + odmowa płatności i ponowienie (3 h) + brak składnika (2 h) + wydanie na sali i z dowozem (2 × 2 h) + dane testowe i ponowny test (4 h) | 16 |
| **Suma** | | | | | **128** |

**Niepewne założenia:**
- ZAM4 – jeden operator płatności z publicznym środowiskiem testowym i opisaną obsługą błędów (R1).
- ZAM3 – lista składników i receptur jest ustalona przed startem i nie zmienia się w trakcie prac.
- ZAM5 – kuchnia korzysta z jednego ekranu z kolejką, bez drukarki bonów.

## 2.2. Rezerwacje stolików

| ID | Rola | Zadanie | Rezultat | Podstawa estymacji | rbh |
|---|---|---|---|---|---|
| REZ1 | Analityk biznesowy | Ustalić zasady rezerwacji | Reguły dostępności | Czas i pojemność stolika (3 h) + kolizje i zmiana terminu (3 h) | 6 |
| REZ2 | Projektant UX/UI | Zaprojektować oba kanały | Makiety w Figmie | Kalendarz (4 h) + formularz (2 h) + brak wolnego stolika (2 h) | 8 |
| REZ3 | Programista backendu | Wyszukać wolny stolik | API dostępności | Model stolików i rezerwacji (6 h) + wyszukiwanie i inny termin (6 h) | 12 |
| REZ4 | Programista backendu | Zapisać lub anulować rezerwację | Rezerwacja i potwierdzenie | Zapis i anulowanie (6 h) + blokada podwójnego zapisu (6 h) + e-mail i testy (4 h) | 16 |
| REZ5 | Programista frontendu | Wdrożyć kalendarz i formularz z API | 2 działające ekrany | Kalendarz kelnera (10 h) + formularz online (8 h) + obsługa konfliktu (4 h) | 22 |
| REZ6 | Inżynier QA | Sprawdzić oba kanały rezerwacji | Wyniki testów | Rezerwacja przez kelnera (2 h) + rezerwacja online (2 h) + równoczesny zapis na jeden stolik (3 h) + anulowanie i inny termin (2 h) + ponowny test (3 h) | 12 |
| **Suma** | | | | | **76** |

**Niepewne założenia:**
- REZ4 – równoczesne rezerwacje kelnera i klienta online obsłuży blokada w bazie, bez zewnętrznego systemu (R6).
- REZ3 – stoliki i rezerwacje są prowadzone osobno dla każdego lokalu; klient online wybiera lokal przed rezerwacją,
  a liczba stolików w lokalu jest stała.
- REZ4 – potwierdzenie e-mail korzysta z usługi przygotowanej w WSP5.

## 2.3. Obsługa HR

| ID | Rola | Zadanie | Rezultat | Podstawa estymacji | rbh |
|---|---|---|---|---|---|
| HR1 | Analityk biznesowy | Ustalić dostęp i zasady ewidencji | Reguły grafiku i uprawnień | Praca poza grafikiem (4 h) + zakres danych dla 2 ról (4 h) | 8 |
| HR2 | Projektant UX/UI | Zaprojektować 3 widoki | Makiety w Figmie | Kartoteka (2 h), grafik (4 h), czas pracy (2 h), poprawki (2 h) | 10 |
| HR3 | Programista backendu | Zapisać dane kadrowe i grafik | API kartotek i zmian | Model i migracja (6 h) + zapis (6 h) + uprawnienia i testy (4 h) | 16 |
| HR4 | Programista backendu | Rejestrować wejścia i wyjścia | Ewidencja czasu pracy | Otwieranie i zamykanie zmiany (6 h) + kontrola grafiku (6 h) + decyzja menedżera (4 h) | 16 |
| HR5 | Programista backendu | Przygotować raport czasu pracy | Eksport PDF i CSV | Sumowanie zmian (4 h) + 2 formaty × 3 h | 10 |
| HR6 | Programista frontendu | Wdrożyć widoki kadrowe z API | 3 działające ekrany | Kartoteka z raportem (6 h), grafik z zatwierdzaniem (12 h), czas pracy (6 h) | 24 |
| HR7 | Inżynier QA | Sprawdzić ewidencję i dostęp | Wyniki testów | Zmiana zgodna z grafikiem (2 h) + wejście poza grafikiem i decyzja menedżera (3 h) + uprawnienia 2 ról (3 h) + eksport PDF i CSV (2 h) + dane i ponowny test (4 h) | 14 |
| **Suma** | | | | | **98** |

**Niepewne założenia:**
- HR4 – wejścia i wyjścia rejestruje ekran w lokalu, bez czytnika kart.
- HR5 – raport w dwóch formatach (PDF, CSV), bez integracji z systemem płacowym; PDF można odciąć (R4).
- HR3 – dane wrażliwe są dostępne tylko dla 2 ról (menedżer, pracownik – własne dane).
- HR3 – pracownik jest przypisany do jednego lokalu; grafik i czas pracy są prowadzone osobno dla każdego lokalu.

## 2.4. Stany magazynowe

| ID | Rola | Zadanie | Rezultat | Podstawa estymacji | rbh |
|---|---|---|---|---|---|
| MAG1 | Analityk biznesowy | Ustalić zasady gospodarki zapasami | Reguły magazynu | Jednostki i progi (4 h) + akceptacja zamówienia i przyjęcie dostawy (4 h) | 8 |
| MAG2 | Projektant UX/UI | Zaprojektować 3 widoki | Makiety w Figmie | Zużycie i lista stanów (2 × 2 h) + panel zamówień (4 h) + poprawki (2 h) | 10 |
| MAG3 | Programista backendu | Rejestrować zużycie składników | Aktualne stany i progi | Model i migracja (8 h) + zapis zużycia (6 h) + kontrola minimum i testy (4 h) | 18 |
| MAG4 | Programista backendu | Obsłużyć zakup i dostawę | Zamówienie i zapis przyjęcia | Akceptacja (8 h) + e-mail do dostawcy (4 h) + księgowanie bez duplikatów (8 h) | 20 |
| MAG5 | Programista frontendu | Wdrożyć widoki magazynu z API | 3 działające ekrany | Zużycie (6 h), stany z progami (8 h), akceptacja i przyjęcie (10 h) | 24 |
| MAG6 | Inżynier QA | Sprawdzić zapasy po operacjach | Wyniki testów | Zużycie i spadek poniżej progu (3 h) + odmowa zamówienia przez menedżera (2 h) + dostawa i podwójne księgowanie (4 h) + zgodność stanów po serii operacji (3 h) + ponowny test (2 h) | 14 |
| **Suma** | | | | | **94** |

**Niepewne założenia:**
- MAG4 – dostawca przyjmuje zamówienia e-mailem, bez integracji z jego systemem; e-mail można odciąć (R4).
- MAG3 – jednostki składników są stałe (kg, l, szt.), bez przeliczeń.
- MAG3 – każdy lokal ma własny magazyn, bez przesunięć towaru między lokalami.

## 2.5. Obsługa dowozu

| ID | Rola | Zadanie | Rezultat | Podstawa estymacji | rbh |
|---|---|---|---|---|---|
| DOW1 | Analityk biznesowy | Ustalić reguły dowozu | Zasady przydziału i doręczeń | Strefa i przydział (3 h) + brak kuriera i nieudany kurs (3 h) | 6 |
| DOW2 | Projektant UX/UI | Zaprojektować widoki kuriera | Makiety w Figmie | 2 widoki × 2 h + oczekiwanie i zgłoszenie problemu (2 h) | 6 |
| DOW3 | Programista backendu | Przydzielić dostępnego kuriera | API zleceń dostawy | Model kursu (6 h) + odczyt zamówień (4 h) + przydział i ponowienie (6 h) | 16 |
| DOW4 | Programista backendu | Zapisać wynik kursu | Status dostawy i zamówienia | Doręczenie (6 h) + zgłoszenie problemu (4 h) + test integracji (4 h) | 14 |
| DOW5 | Programista frontendu | Wdrożyć widoki kuriera z API | 2 ekrany na telefon | Lista kursów (8 h) + szczegóły i potwierdzenie (8 h) + ponowienie zapisu (4 h) | 20 |
| DOW6 | Inżynier QA | Sprawdzić dowóz z zamówieniem | Wyniki testów | Przydział kuriera (2 h) + brak kuriera i ponowienie (3 h) + doręczenie i status zamówienia (2 h) + zgłoszenie problemu (2 h) + ponowny test (3 h) | 12 |
| **Suma** | | | | | **74** |

**Niepewne założenia:**
- DOW3 – kurierzy są pracownikami lokalu, bez zewnętrznych platform dostaw.
- DOW3 – każdy lokal ma własnych kurierów i jedną strefę dostaw, bez wyznaczania tras.
- DOW5 – kurier używa telefonu z przeglądarką, bez osobnej aplikacji mobilnej.

## 2.6. Prace wspólne, wdrożenie i prezentacja

| ID | Rola | Zadanie | Rezultat | Podstawa estymacji | rbh |
|---|---|---|---|---|---|
| WSP1 | Kierownik projektu | Koordynować prace i odbiór | Harmonogram i odbiór | Plan (4 h) + 8 przeglądów × 1,5 h + odbiór (4 h) | 20 |
| WSP2 | Analityk biznesowy | Uzgodnić przepływ między modułami | Wspólne statusy i kryteria odbioru | Zamówienia i dowóz (4 h) + odbiór z lokalem (2 h) | 6 |
| WSP3 | Handlowiec | Przygotować ofertę i prezentację systemu | Oferta modułowa i pokaz dla klienta | Cennik modułów i warianty pakietów (3 h) + prezentacja i scenariusz pokazu (4 h) + spotkanie z klientem (1 h) | 8 |
| WSP4 | Projektant UX/UI | Ujednolicić elementy ekranów | Wzorce w Figmie | Formularze, listy i komunikaty (4 h) + wersja mobilna (2 h) | 6 |
| WSP5 | Programista backendu | Przygotować usługi wspólne | Logowanie, role i e-mail | Logowanie i role (8 h) + konfiguracja (4 h) + błędy i e-mail (4 h) | 16 |
| WSP6 | Programista frontendu | Wdrożyć wspólne elementy UI | Nawigacja i komponenty | Logowanie i nawigacja (6 h) + formularze, tabele i komunikaty (6 h) | 12 |
| WSP7 | Inżynier DevOps | Przygotować wydanie systemu | Środowiska i wdrożenie | 2 środowiska (8 h) + automatyzacja wdrożenia (6 h) + próba odtworzenia bazy (4 h) | 18 |
| WSP8 | Inżynier QA | Sprawdzić wersję do odbioru | Raport z testów wydania | 2 przeglądarki × 1,5 h + telefon kuriera (1 h) + próba po wdrożeniu (2 h) + raport (2 h) | 8 |
| **Suma** | | | | | **94** |

**Niepewne założenia:**
- WSP2 – odbiór odbywa się w jednym lokalu pilotażowym; wdrożenie w kolejnych lokalach jest poza zakresem (R5).
- WSP7 – środowiska i narzędzia w wersjach bezpłatnych, bez kosztu licencji i hostingu w okresie realizacji.
- WSP1 – klient jest dostępny na odbiór w ostatnim tygodniu (T12).

## 2.7. Zadania wynikające z reakcji na ryzyka

| ID | Rola | Zadanie | Rezultat | Podstawa estymacji | rbh |
|---|---|---|---|---|---|
| RYZ1 | Programista backendu | Wykonać próbę połączenia z operatorem płatności (R1) | Notatka: odpowiedzi operatora na błędy i ponowienia | Połączenie ze środowiskiem testowym (2 h) + odmowa i przekroczenie czasu (3 h) + notatka (1 h) | 6 |
| RYZ2 | Kierownik projektu | Przeglądać kod backendu osoby D (R2) | Notatki z przeglądów, zastępca zna API | 2 przeglądy × 2 h | 4 |
| RYZ3 | Programista backendu | Przygotować zaślepki API (R3) | Kontrakt API z przykładowymi odpowiedziami | 4 moduły × 1 h | 4 |
| RYZ4 | Kierownik projektu, analityk biznesowy | Ocenić rezerwę i zdecydować o krojeniu zakresu (R4) | Decyzja w protokole przeglądu | Kontrola rezerwy (1 h) + uzgodnienie z klientem (1 h) | 2 |
| RYZ5 | Analityk biznesowy | Uzgodnić z klientem zasady odbioru (R5) | Zapis o odbiorze w lokalu pilotażowym i cenniku wdrożeń kolejnych lokali | Spotkanie (1 h) + zapis w umowie (1 h) | 2 |
| RYZ6 | Kierownik projektu | Zawrzeć umowę ramową z wykonawcą zewnętrznym (R3) | Umowa ramowa, wykonawca dostępny od O5 | Wybór i uzgodnienie warunków (1 h) | 1 |
| **Suma** | | | | | **19** |

Reakcje R6 i R7 nie dodają godzin: test równoczesnego zapisu mieści się w REZ6, a szkolenie z odtwarzania bazy jest
już w planie rozwoju kompetencji (3.5).

## 2.8. Podsumowanie

| Zakres | Roboczogodziny | Koszt przy 100 PLN/h |
|---|---|---|
| Obsługa zamówień | 128 | 12 800 PLN |
| Rezerwacje stolików | 76 | 7 600 PLN |
| Obsługa HR | 98 | 9 800 PLN |
| Stany magazynowe | 94 | 9 400 PLN |
| Obsługa dowozu | 74 | 7 400 PLN |
| Prace wspólne, wdrożenie i prezentacja | 94 | 9 400 PLN |
| **Razem moduły i prace wspólne** | **564** | **56 400 PLN** |
| Zadania z reakcji na ryzyka | 19 | 1 900 PLN |
| **Razem lista zadań** | **583** | **58 300 PLN** |

## Poprawione opisy diagramów (rozdział 1 dokumentu)

- **1.3. DFD – obsługa zamówień:** Przedstawia przyjęcie zamówienia i płatności, wystawienie rachunku, zlecenie
  przygotowania kuchni oraz rejestrację gotowości z powiadomieniem kelnera.
- **1.4. DFD – rezerwacje stolików:** Pokazuje sprawdzanie wolnych stolików oraz zapis i anulowanie rezerwacji
  przyjmowanej przez kelnera (telefon, sala) lub przez klienta przez internet.
- **1.7. DFD – obsługa dowozu:** Pokazuje przydzielenie kuriera na podstawie jego gotowości, wysłanie zlecenia
  dostawy oraz rejestrację doręczenia ze zmianą statusu zamówienia.
- **1.8. Przepływ sterowania – obsługa zamówień:** Przedstawia przebieg zamówienia z decyzjami o dostępności
  składników, przyjęciu płatności i sposobie odbioru.
