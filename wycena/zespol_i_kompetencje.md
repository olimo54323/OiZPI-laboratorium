# Zespół wykonawczy i rozwój kompetencji – System obsługi pizzerii

Plan opiera się na liście zadań z pliku [wycena_roboczogodzin.md](wycena_roboczogodzin.md): 564 rbh zadań modułów
i prac wspólnych oraz 19 rbh zadań z reakcji na ryzyka (RYZ1–RYZ6). Zespół liczy 5 osób, oznaczonych literami
A–E. Jest to zespół modelowy: każda osoba łączy pokrewne role, dlatego odpowiada za kilka pozycji wyceny.

## 3.1. Termin, okresy i dostępność

- Start prac: **07.12.2026 r.**, termin oddania: **14.03.2027 r.**
- Przerwa świąteczna: 21.12.2026 – 03.01.2027 r. (bez prac).
- Czas realizacji: **12 tygodni roboczych** (T1–T12), zgrupowanych w 6 okresów dwutygodniowych (O1–O6).
- Dostępność osób różni się między okresami (np. osoba A ma więcej godzin na starcie, gdy powstają logowanie
  i role). Średnia tygodniowa w tabeli 1 to suma dostępności podzielona przez 12 tygodni.

| Okres | Tygodnie | Daty |
|---|---|---|
| O1 | T1–T2 | 07.12 – 20.12.2026 |
| O2 | T3–T4 | 04.01 – 17.01.2027 |
| O3 | T5–T6 | 18.01 – 31.01.2027 |
| O4 | T7–T8 | 01.02 – 14.02.2027 |
| O5 | T9–T10 | 15.02 – 28.02.2027 |
| O6 | T11–T12 | 01.03 – 14.03.2027 |

## 3.2. Nakład po rolach

| Rola | Zakres w wycenie | Nakład (h) | Osoby |
|---|---|---|---|
| Kierownik projektu | WSP1 | 20 | A |
| Programista backendu | ZAM3–5, REZ3–4, HR3–5, MAG3–4, DOW3–4, WSP5 | 214 | A (56 h), D (158 h) |
| Analityk biznesowy | ZAM1, REZ1, HR1, MAG1, DOW1, WSP2 | 42 | B |
| Handlowiec | WSP3 | 8 | B |
| Projektant UX/UI | ZAM2, REZ2, HR2, MAG2, DOW2, WSP4 | 52 | C |
| Programista frontendu | ZAM6, REZ5, HR6, MAG5, DOW5, WSP6 | 134 | C |
| Inżynier QA | ZAM7, REZ6, HR7, MAG6, DOW6, WSP8 | 76 | E |
| Inżynier DevOps | WSP7 | 18 | E |
| **Razem zadania modułów** | | **564** | |
| Reakcje na ryzyka | RYZ1–RYZ6 | 19 | A (6 h), B (3 h), D (10 h) |
| **Razem lista zadań** | | **583** | |

## 3.3. Tabela 1 – Role i obsada

| Osoba | Rola | Odpowiada za zadania | Praca (h) | Reakcje (h) | Nauka (h) | h/tydz. | Do terminu (h) | Rezerwa (h) |
|---|---|---|---|---|---|---|---|---|
| A | Kierownik projektu i programista backendu | WSP1; logowanie, role i e-mail (WSP5); backend dowozu (DOW3–4); raport czasu pracy (HR5) | 20 + 56 = 76 | 6 | 0 | 7 | 84 | 2 |
| B | Analityk biznesowy i handlowiec | Reguły pięciu modułów (ZAM1, REZ1, HR1, MAG1, DOW1), WSP2; oferta i prezentacja (WSP3) | 42 + 8 = 50 | 3 | 0 | 5 | 60 | 7 |
| C | Projektant UX/UI i programista frontendu | Makiety i wzorce (ZAM2, REZ2, HR2, MAG2, DOW2, WSP4); ekrany i komponenty (ZAM6, REZ5, HR6, MAG5, DOW5, WSP6) | 52 + 134 = 186 | 0 | 8 | 17 | 204 | 10 |
| D | Programista backendu | Backend zamówień z płatnością, rezerwacji, HR i magazynu (ZAM3–5, REZ3–4, HR3–4, MAG3–4) | 158 | 10 | 12 | 16 | 192 | 12 |
| E | Inżynier QA i wdrożeniowiec | Testy modułów i wydania (ZAM7, REZ6, HR7, MAG6, DOW6, WSP8); środowiska i wdrożenie (WSP7) | 76 + 18 = 94 | 0 | 4 | 9 | 108 | 10 |
| **Razem** | | | **564** | **19** | **24** | **54** | **648** | **41** |

Do terminu zespół ma 648 h. Praca, reakcje na ryzyka i nauka zajmą 607 h (564 + 19 + 24), co zostawia 41 h
rezerwy czasowej. W stosunku do poprzedniej wersji raport czasu pracy (HR5, 10 h) przeszedł od osoby D do osoby A,
a dostępność osoby A wzrosła z 6 do 7 h/tydz., bo D po dopisaniu reakcji na ryzyka nie miałaby rezerwy.

## 3.4. Obciążenie w okresach

Obciążenie / dostępność w godzinach. Żadna osoba nie przekracza dostępności w żadnym okresie.

| Osoba | O1 | O2 | O3 | O4 | O5 | O6 | Razem |
|---|---|---|---|---|---|---|---|
| A | 15,5 / 16 | 14,5 / 15 | 13,5 / 14 | 13,5 / 14 | 12 / 12 | 13 / 13 | 82 / 84 |
| B | 16 / 16 | 14 / 14 | 8 / 10 | 7 / 8 | 1 / 4 | 7 / 8 | 53 / 60 |
| C | 34 / 34 | 32 / 34 | 32 / 34 | 34 / 34 | 34 / 34 | 28 / 34 | 194 / 204 |
| D | 38 / 38 | 36 / 36 | 32 / 32 | 34 / 34 | 40 / 40 | 0 / 12 | 180 / 192 |
| E | 18 / 18 | 11 / 12 | 3 / 6 | 18 / 20 | 17 / 18 | 31 / 34 | 98 / 108 |
| **Razem** | **121,5 / 122** | **107,5 / 111** | **88,5 / 96** | **106,5 / 110** | **104 / 108** | **79 / 101** | **607 / 648** |

Zadania w okresach (ID i godziny; „nauka” – działanie z tabeli 2):

| Osoba | O1 | O2 | O3 | O4 | O5 | O6 |
|---|---|---|---|---|---|---|
| A | WSP1 plan 4 + przegląd 1,5; WSP5 10 | WSP1 przegląd 1,5; WSP5 6; RYZ6 1; DOW3 6 | WSP1 przegląd 1,5; RYZ2 2; DOW3 10 | WSP1 przegląd 1,5; RYZ2 2; DOW4 10 | WSP1 2 przeglądy 3; RYZ4 1; DOW4 4; HR5 4 | WSP1 2 przeglądy 3 + odbiór 4; HR5 6 |
| B | ZAM1 8; REZ1 6; RYZ5 2 | HR1 8; DOW1 6 | MAG1 8 | WSP2 4; WSP3 3 | RYZ4 1 | WSP3 5; WSP2 2 |
| C | WSP4 6; ZAM2 12; REZ2 8; WSP6 8 | WSP6 4; ZAM6 18; HR2 10 | DOW2 6; nauka 4; REZ5 22 | nauka 4; ZAM6 14; MAG2 10; DOW5 6 | DOW5 14; MAG5 20 | MAG5 4; HR6 24 |
| D | ZAM3 20; nauka 8; RYZ3 4; REZ3 6 | RYZ1 6; ZAM4 24; REZ3 6 | ZAM5 16; REZ4 16 | MAG3 18; nauka 4; MAG4 12 | MAG4 8; HR3 16; HR4 16 | rezerwa na poprawki po testach |
| E | WSP7 14; nauka 4 | WSP7 4; ZAM7 7 | ZAM7 3 | REZ6 12; ZAM7 6 | DOW6 12; MAG6 5 | MAG6 9; HR7 14; WSP8 8 |

**Kolejność prac.** W każdym module reguły (B) powstają przed API, API przed podłączeniem ekranów, a testy po
ekranach:

| Moduł | Reguły | API | Ekrany | Testy |
|---|---|---|---|---|
| Zamówienia | O1 | O1–O3 | O2–O4 | O2–O4 |
| Rezerwacje | O1 | O1–O3 | O3 | O4 |
| Dowóz | O2 | O2–O5 | O4–O5 | O5 |
| Magazyn | O3 | O4–O5 | O5–O6 | O5–O6 |
| HR | O2 | O5–O6 | O6 | O6 |
| Prace wspólne | O4–O6 | O1–O2 | O1–O2 | O6 |

**Najbardziej obciążone osoby:**
- **D** – backend czterech modułów (158 h), nauka (12 h) i reakcje (10 h). Zadania są skupione w O1–O5
  (18–20 h/tydz.), żeby API wszystkich modułów było gotowe przed ostatnim okresem. W O6 osoba D ma 12 h
  wyłącznie na poprawki po testach.
- **C** – 194 h z 204 h. Makiety powstają w O1–O2, zanim powstanie API. Ekrany C buduje od O2 na zaślepkach API
  (RYZ3), a po gotowym API je podłącza, więc opóźnienie API nie zatrzymuje pracy C (R3).
- **A** – logowanie i role (WSP5, 16 h) blokują ekrany wszystkich modułów, dlatego A wykonuje je w O1–O2 przy
  wyższej dostępności (8 h/tydz. w O1). Backend dowozu i raport HR przypadają na O2–O6.

**Niepewne założenia planu zespołu** (źródło zdarzeń w rejestrze ryzyk):
- **D** – utrzyma 18–20 h/tydz. w O1–O5, a dłuższa nieobecność nie wystąpi (R2).
- **D** – 8 h nauki i próba RYZ1 wystarczą do samodzielnej integracji płatności (R1).
- **C** – ekrany zbudowane na zaślepkach API (RYZ3) podłączy bez przeróbek, a 10 h rezerwy wystarczy na opóźnienia
  API (R3).
- **A** – wykona logowanie i role (WSP5) w O1–O2 przy 7–8 h/tydz., zanim ruszą ekrany modułów (R4).
- **E** – szkolenie i jedna próba odtworzenia bazy wystarczą przed wdrożeniem (R7).
- **Zespół** – poza przerwą świąteczną nikt nie ma dłuższych nieobecności, a rezerwa 41 h pokrywa drobne opóźnienia
  (R2, R4).
- **Wykonawca zewnętrzny** – po umowie ramowej (RYZ6) będzie dostępny od O5 i wykona HR6 na podstawie makiet (R3).

## 3.5. Analiza luk kompetencyjnych

Każda karta opisuje jedną lukę: zadanie i rolę, wymaganą kompetencję, obecny poziom osoby, czas nauki wobec
czasu zadania, co musi być gotowe przed nauką oraz czy nauka mieści się w dostępności osoby w danym okresie.

Poziomy: **P1** – praca ze wsparciem, **P2** – samodzielna realizacja.

**Karta 1**
- Zadanie i rola: Zamówienia – przyjęcie płatności i rachunek (ZAM4). Programista backendu
- Kompetencja: integracja z zewnętrznym API operatora płatności. Min. P2
- Osoba i poziom dziś: D, P1
- Luka kompetencyjna: 8 h nauki / 24 h zadania
- Gotowość: model zamówienia i pozycji zamówienia (ZAM3)
- Dostępność: O1 – 38 h − 30 h zadań (ZAM3, RYZ3, REZ3) = 8 h
- Nauka: 8 h, tydzień T2; zadanie T3–T4

**Karta 2**
- Zadanie i rola: Stany magazynowe – przyjęcie dostawy (MAG4). Programista backendu
- Kompetencja: transakcje w bazie danych (księgowanie bez duplikatów). Min. P2
- Osoba i poziom dziś: D, P1
- Luka kompetencyjna: 4 h nauki / 20 h zadania
- Gotowość: model składnika i stanu magazynowego (MAG3)
- Dostępność: O4 – 34 h − 30 h zadań (MAG3, MAG4) = 4 h
- Nauka: 4 h, tydzień T8; zadanie T8–T9

**Karta 3**
- Zadanie i rola: Rezerwacje – formularz online (REZ5). Programista frontendu
- Kompetencja: obsługa błędów API (konflikt terminu). Min. P2
- Osoba i poziom dziś: C, P1
- Luka kompetencyjna: 4 h nauki / 22 h zadania
- Gotowość: API dostępności i zapisu rezerwacji (REZ3, REZ4) lub ich zaślepki (RYZ3)
- Dostępność: O3 – 34 h − 28 h zadań (DOW2, REZ5) = 6 h
- Nauka: 4 h, tydzień T5; zadanie T5–T6

**Karta 4**
- Zadanie i rola: Zamówienia – widok kuchni (ZAM6). Programista frontendu
- Kompetencja: odświeżanie widoku na żywo i wznawianie połączenia. Min. P2
- Osoba i poziom dziś: C, P1
- Luka kompetencyjna: 4 h nauki / 8 h zadania
- Gotowość: kolejka kuchni w API zamówień (ZAM5)
- Dostępność: O4 – 34 h − 30 h zadań (ZAM6, MAG2, DOW5) = 4 h
- Nauka: 4 h, tydzień T7; zadanie T7–T8

**Karta 5**
- Zadanie i rola: Wdrożenie – odtworzenie bazy (WSP7). Wdrożeniowiec
- Kompetencja: kopia i odtwarzanie bazy danych. Min. P2
- Osoba i poziom dziś: E, P1
- Luka kompetencyjna: 4 h nauki / 18 h zadania
- Gotowość: środowisko testowe (WSP7, T1)
- Dostępność: O1 – 18 h − 14 h zadań (WSP7) = 4 h
- Nauka: 4 h, tydzień T2; zadanie (próba odtworzenia) T3

## 3.6. Tabela 2 – Kompetencje i rozwój

Koszt rozwoju obejmuje czas osoby uczącej się według stawki 100 PLN/h. Założono bezpłatne materiały
ćwiczeniowe (dokumentacja i środowisko testowe operatora płatności). Szkolenia z kart 1 i 5 są jednocześnie
reakcjami na ryzyka R1 i R7 – w budżecie występują raz, tutaj.

| Zadanie | Kompetencja | Osoba | Dziś | Cel | Działanie | Tydz. nauki | Tydz. zadania | h | PLN |
|---|---|---|---|---|---|---|---|---|---|
| ZAM4 Płatność i rachunek | Integracja z API operatora | D | P1 | P2 | Po przygotowaniu modelu zamówienia przećwiczyć w środowisku testowym operatora odmowę płatności i ponowne potwierdzenie. | T2 | T3–T4 | 8 | 800 |
| MAG4 Przyjęcie dostawy | Transakcje w bazie | D | P1 | P2 | Wysłać tę samą dostawę dwukrotnie i sprawdzić, czy stan wzrósł tylko raz. | T8 | T8–T9 | 4 | 400 |
| REZ5 Rezerwacja stolika | Obsługa błędów API | C | P1 | P2 | W formularzu obsłużyć konflikt terminów i wyświetlić inną propozycję. | T5 | T5–T6 | 4 | 400 |
| ZAM6 Kolejka kuchni | Odświeżanie widoku | C | P1 | P2 | Zerwać i przywrócić połączenie, sprawdzić, czy zamówienie pojawia się tylko raz. | T7 | T7–T8 | 4 | 400 |
| WSP7 Wdrożenie | Odtworzenie bazy | E | P1 | P2 | Odtworzyć kopię w środowisku testowym i porównać liczbę rekordów. | T2 | T3 | 4 | 400 |
| **Razem** | | | | | | | | **24** | **2 400** |

**Poziomy osób bez luk:**
- **Osoba A** – P2 w koordynacji i backendzie usług wspólnych: w poprzednim projekcie samodzielnie prowadziła
  przeglądy i odbiór oraz wykonała logowanie z rolami użytkowników.
- **Osoba B** – P2 w analizie i sprzedaży: samodzielnie opisywała procesy obsługi klienta i przygotowywała oferty
  z prezentacją w poprzednich projektach usługowych.

## 3.7. Wykonawca zewnętrzny

Wykonawca zewnętrzny to plan działań dla ryzyka R3 (rejestr ryzyk, rozdział 4), a nie część planu bazowego.
- **Kiedy:** umowa ramowa zawarta w O2 (RYZ6); wykonawca dostępny od O5 (T9).
- **Sygnał uruchomienia:** na przeglądzie kończącym O4 (14.02.2027) zaległość osoby C przekracza 10 h.
- **Zakres:** ekrany modułu HR (HR6, 24 h × 130 PLN/h = 3 120 PLN) na podstawie gotowych makiet HR2.
- **Wprowadzenie:** osoba C, 3 h w T9 (makiety, wzorce WSP4, zaślepki API). Te godziny pochodzą z czasu, który
  C odzyskuje, oddając HR6.
- **Odbiór:** osoba C – przegląd kodu (2 h, T11), osoba E – testy w ramach HR7 (1 h dodatkowo).
- **Koszt uruchomienia:** 3 120 + 6 h × 100 PLN = 3 720 PLN z rezerwy kierowniczej; decyzję podejmuje osoba A.

## 3.8. Koszt pracy zespołu

| Pozycja | Godziny | Koszt |
|---|---|---|
| Realizacja – zadania modułów i prace wspólne | 564 | 56 400 PLN |
| Reakcje na ryzyka (RYZ1–RYZ6) | 19 | 1 900 PLN |
| Rozwój kompetencji | 24 | 2 400 PLN |
| **Razem budżet bazowy** | **607** | **60 700 PLN** |
| Rezerwa kierownicza (plan działań R3) | – | 3 720 PLN |
| **Razem z rezerwą** | | **64 420 PLN** |

Rezerwa czasowa 41 h nie jest wliczona w koszt – to niewykorzystana dostępność zespołu.
