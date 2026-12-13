# Rejestr ryzyk – System obsługi pizzerii

Rejestr powiązany z listą zadań ([wycena_roboczogodzin.md](wycena_roboczogodzin.md)) i planem zespołu
([zespol_i_kompetencje.md](zespol_i_kompetencje.md)). Identyfikatory zdarzeń (R1–R7) są te same we wszystkich
tabelach.

## 4.1. Źródła zdarzeń i macierz oceny

Zdarzenia wynikają z niepewnych założeń zapisanych przy zadaniach (2.1–2.6) oraz z niepewnych założeń planu zespołu (3.4). Kompletność
sprawdzono z kategoriami standardowej listy ryzyk projektów informatycznych (Simplicable, 130 project risks):
zależność od zewnętrznego API, brak kompetencji, niedostępność osoby, zależności między zadaniami, zbyt
optymistyczny harmonogram, niejasny zakres, konflikt danych, środowisko.

Kwoty liczone według stawki 100 PLN/h (wykonawca zewnętrzny 130 PLN/h). Przyjmujemy macierz i progi z instrukcji
bez zmian: budżet projektu to około 60 000 PLN, a skutki pojedynczych zdarzeń mieszczą się w przedziale
1 000–6 000 PLN, więc progi 2 000 i 6 000 PLN rozróżniają zdarzenia. Ta sama macierz obowiązuje przed reakcją i po
niej.

| Prawdopodobieństwo P | Skutek do 2 000 PLN | Ponad 2 000 do 6 000 PLN | Ponad 6 000 PLN |
|---|---|---|---|
| P do 10% | niskie | niskie | średnie |
| Ponad 10% do 30% | niskie | średnie | wysokie |
| Ponad 30% | średnie | wysokie | wysokie |

## 4.2. Lista zdarzeń i ocena przed reakcją

| ID | Zdarzenie | Powiązanie | P przed i podstawa | Skutek przed i rachunek | Pole |
|---|---|---|---|---|---|
| R1 | Ponieważ osoba D (P1) po raz pierwszy integruje API operatora płatności, a opis operatora pomija obsługę błędów, płatność może wymagać przebudowy po testach, co spowoduje dodatkową pracę backendu, frontendu i testów. | ZAM4; programista backendu (D) | 40% – pierwsza samodzielna integracja, brak próby z operatorem | 24 h D (ponowne ZAM4) + 4 h C (ekran płatności) + 6 h E (ponowne testy) = 34 h × 100 = 3 400 PLN | wysokie |
| R2 | Ponieważ osoba D jako jedyna wykonuje backend czterech modułów, jej tygodniowa niedostępność może zatrzymać API, co spowoduje przestój ekranów i testów oraz wdrażanie zastępcy w nieznany kod. | ZAM3–5, REZ3–4, HR3–4, MAG3–4; rola D | 25% – 12 tygodni pracy bez zastępstwa, najwyższe obciążenie (do 20 h/tydz.) | 18 h zadań D wykonanych przez zastępcę + 8 h wdrożenia w kod + 8 h przestoju C + 4 h przestoju E = 38 h × 100 = 3 800 PLN | średnie |
| R3 | Ponieważ osoba C ma 194 h z 204 h dostępności, a ekrany zależą od API, opóźnienie API może sprawić, że ekrany nie zmieszczą się przed testami, co spowoduje konieczność naboru wykonawcy zewnętrznego. | ZAM6, REZ5, HR6, MAG5, DOW5; rola C | 30% – 95% obciążenia i zależność od czterech modułów API | HR6 przez wykonawcę 24 h × 130 = 3 120 PLN + wprowadzenie i odbiór (C 5 h, E 1 h) 6 h × 100 = 600 PLN; razem 3 720 PLN | średnie |
| R4 | Ponieważ rezerwa czasowa to 41 h (7% planu), a przerwa świąteczna dzieli O1 i O2, drobne opóźnienia w kilku modułach mogą przekroczyć rezerwę w O6, co spowoduje pracę ponad plan przed terminem 14.03.2027. | termin; WSP1; kierownik projektu (A) | 25% – pięć modułów wykonywanych równolegle, testy HR i magazynu w ostatnim okresie | 40 h pracy ponad rezerwę (ok. tydzień pracy C, D i E) × 100 = 4 000 PLN | średnie |
| R5 | Ponieważ umowa nie określa, w ilu lokalach sieci odbywa się odbiór, klient może zażądać wdrożenia i testów odbiorczych w każdym lokalu, co spowoduje dodatkowe wdrożenia, testy i szkolenia personelu. | WSP1, WSP2, WSP7, WSP8; analityk biznesowy (B) | 25% – sieć lokali jest w zakresie, a umowa nie wskazuje miejsca odbioru | Scenariusz: 3 dodatkowe lokale × (E 4 h wdrożenia i próby + B 3 h szkolenia personelu + A 1 h protokołu) = 24 h × 100 = 2 400 PLN + dojazdy 3 × 100 PLN; razem 2 700 PLN | średnie |
| R6 | Ponieważ rezerwacje przyjmuje równocześnie kelner i klient przez internet, blokada podwójnego zapisu może zawieść po wdrożeniu, co spowoduje podwójne rezerwacje, poprawki i rekompensaty dla gości. | REZ4, REZ6; programista backendu (D) | 15% – dwa kanały zapisu, blokada niesprawdzona pod obciążeniem | 12 h D + 4 h E = 1 600 PLN + rekompensaty (bony) 500 PLN = 2 100 PLN | średnie |
| R7 | Ponieważ osoba E (P1) nie odtwarzała dotąd bazy samodzielnie, odtworzenie kopii przy wdrożeniu może się nie udać, co spowoduje ręczne odtwarzanie danych testowych. | WSP7; inżynier DevOps (E) | 10% – jedna zaplanowana próba, szkolenie przed nią | 8 h E + 4 h D = 12 h × 100 = 1 200 PLN | niskie |

## 4.3. Plan reakcji

| ID | Metoda i działanie | Właściciel | Termin lub sygnał, kontrola | Czas i koszt |
|---|---|---|---|---|
| R1 | Zmniejszenie. Próba połączenia ze środowiskiem testowym operatora: odpowiedzi na odmowę, przekroczenie czasu i ponowienie (RYZ1), po szkoleniu z karty 1 (8 h, ujęte w 3.6). | Programista backendu (D) | T3, przed ZAM4. Sygnał: próba nie obsługuje odmowy lub ponowienia – przegląd z osobą A i zmiana podejścia przed ZAM4. Kontrola: przegląd 17.01.2027. | RYZ1: 6 h × 100 = 600 PLN |
| R2 | Zmniejszenie. Osoba A przegląda kod backendu D (RYZ2) i zna kontrakt API (RYZ3), więc może przejąć bieżące zadanie D bez długiego wdrażania. | Kierownik projektu (A) | T5–T8. Sygnał: D zgłasza niedostępność dłuższą niż 3 dni – A przejmuje bieżące zadanie. Kontrola: każdy przegląd WSP1. | RYZ2: 4 h × 100 = 400 PLN |
| R3 | Zmniejszenie i plan działań. D przygotowuje zaślepki API (RYZ3), więc C buduje ekrany przed gotowym API. A zawiera umowę ramową z wykonawcą (RYZ6). Po sygnale wykonawca wykonuje HR6 (3.7). | Kierownik projektu (A) | RYZ3: T1–T2; RYZ6: T3–T4. Sygnał: zaległość C ponad 10 h na przeglądzie 14.02.2027. Kontrola: przeglądy kończące O3 i O4. | RYZ3 4 h + RYZ6 1 h = 500 PLN; uruchomienie planu 3 720 PLN z rezerwy kierowniczej |
| R4 | Plan działań. Kontrola rezerwy na przeglądzie T10 (RYZ4). Gdy pozostała rezerwa spadnie poniżej 16 h: eksport PDF (HR5, 3 h) i e-mail do dostawcy (MAG4, 4 h) przechodzą do kolejnej wersji po uzgodnieniu z klientem. | Kierownik projektu (A) | Przegląd 28.02.2027. Sygnał: rezerwa poniżej 16 h. Kontrola: przegląd 07.03.2027. | RYZ4: 2 h × 100 = 200 PLN |
| R5 | Zmniejszenie i przeniesienie skutków. Zapis w umowie: odbiór w jednym lokalu pilotażowym wskazanym przez klienta, a wdrożenie w kolejnych lokalach to osobna usługa według cennika – jej koszt pokrywa klient (RYZ5). | Analityk biznesowy i handlowiec (B) | T1, do 13.12.2026. Kontrola: przegląd 20.12.2026. | RYZ5: 2 h × 100 = 200 PLN |
| R6 | Zmniejszenie. Test równoczesnego zapisu na jeden stolik przed wdrożeniem. Mieści się w REZ6 (3 h), blokada jest wyceniona w REZ4 – bez nowych godzin. | Inżynier QA (E) | T7–T8 (REZ6). Sygnał: test wykrywa podwójną rezerwację – D poprawia blokadę w O5 z rezerwy. Kontrola: przegląd 14.02.2027. | 0 PLN (w REZ6) |
| R7 | Przyjęcie ryzyka. Skutek niski, a szkolenie z odtwarzania bazy jest już w planie (karta 5). | Inżynier DevOps (E) | Sygnał: nieudana próba odtworzenia w T3 – powrót do decyzji i wsparcie osoby D. Kontrola: przegląd 17.01.2027. | 0 PLN |

## 4.4. Ocena po reakcjach

| ID | P po | Skutek po | Pole | Uzasadnienie zmiany |
|---|---|---|---|---|
| R1 | 10% | 10 h D + 4 h E = 1 400 PLN | niskie | Zachowanie operatora przy błędach jest znane przed budową ZAM4, a osoba D przećwiczyła obsługę odmowy. Ewentualna poprawka dotyczy szczegółów, nie przebudowy. |
| R2 | 25% | 18 h przejętych zadań + 2 h przekazania = 2 000 PLN | niskie | Reakcja nie wpływa na nieobecność, więc P bez zmian. Zastępca zna kod i API, więc odpada wdrażanie (8 h) i przestój C i E (12 h). |
| R3 | 15% | 3 720 PLN | średnie | Zaślepki API pozwalają C budować ekrany bez czekania, więc opóźnienie API rzadziej przenosi się na C. Skutek bez zmian, bo nabór kosztuje tyle samo. Zespół przyjmuje pozostałe ryzyko i ma na nie rezerwę kierowniczą. |
| R4 | 15% | 33 h × 100 = 3 300 PLN | średnie | Wczesna kontrola w T10 daje czas na decyzję, a odcięcie PDF i e-maila zmniejsza pracę o 7 h. Zespół przyjmuje pozostałe ryzyko. |
| R5 | 5% | B 2 h + A 1 h (uzgodnienie dodatkowych wdrożeń) = 300 PLN | niskie | Miejsce odbioru jest zapisane w umowie, a wdrożenia w kolejnych lokalach klient zamawia i opłaca osobno. Zespołowi zostaje tylko koszt uzgodnienia. |
| R6 | 5% | 2 100 PLN | niskie | Konflikt wykryty w teście trafia do poprawki przed wdrożeniem. Skutek bez zmian, gdy błąd ujawni się dopiero po wdrożeniu. |
| R7 | 10% | 1 200 PLN | niskie | Przyjęcie ryzyka – ocena bez zmian. |

## 4.5. Rachunek pomocniczy

Wartość oczekiwana (WO) = P × skutek. Wynik = WO przed − (koszt reakcji + WO po).

| ID | WO przed | Koszt reakcji | WO po | Wynik |
|---|---|---|---|---|
| R1 | 0,40 × 3 400 = 1 360 | 600 | 0,10 × 1 400 = 140 | 620 |
| R2 | 0,25 × 3 800 = 950 | 400 | 0,25 × 2 000 = 500 | 50 |
| R3 | 0,30 × 3 720 = 1 116 | 500 | 0,15 × 3 720 = 558 | 58 |
| R4 | 0,25 × 4 000 = 1 000 | 200 | 0,15 × 3 300 = 495 | 305 |
| R5 | 0,25 × 2 700 = 675 | 200 | 0,05 × 300 = 15 | 460 |
| R6 | 0,15 × 2 100 = 315 | 0 | 0,05 × 2 100 = 105 | 210 |
| R7 | 0,10 × 1 200 = 120 | 0 | 0,10 × 1 200 = 120 | 0 |

Wszystkie wyniki są nieujemne, więc reakcje są uzasadnione. R2 i R3 mają niski wynik – ich główną korzyścią jest
to, że nieobecność D lub opóźnienie API nie zatrzymuje pozostałych osób. Suma wartości oczekiwanych nie jest
rezerwą: zdarzenia mogą zajść razem.

## 4.6. Przeniesienie do planu

- **Lista zadań:** reakcje wymagające pracy dopisano jako RYZ1–RYZ6 (19 h) w punkcie 2.7. Reakcja R6 mieści się
  w REZ6, a szkolenia z R1 i R7 są w planie kompetencji (3.6) – bez nowych godzin.
- **Obciążenie:** RYZ1–RYZ6 są w tabeli obciążenia w okresach (3.4). Żadna osoba nie przekracza dostępności;
  żeby zmieścić reakcje osoby D, raport HR5 przeszedł do osoby A, a jej dostępność wzrosła do 7 h/tydz.
- **Budżet – pozycje kosztów z reakcji:**

| Pozycja | Zadanie | Osoba | h | Koszt |
|---|---|---|---|---|
| Próba integracji z operatorem płatności (R1) | RYZ1 | D | 6 | 600 PLN |
| Przeglądy kodu backendu (R2) | RYZ2 | A | 4 | 400 PLN |
| Zaślepki API (R3) | RYZ3 | D | 4 | 400 PLN |
| Kontrola rezerwy i decyzja o zakresie (R4) | RYZ4 | A, B | 2 | 200 PLN |
| Uzgodnienie zasad odbioru i zapis w umowie (R5) | RYZ5 | B | 2 | 200 PLN |
| Umowa ramowa z wykonawcą (R3) | RYZ6 | A | 1 | 100 PLN |
| **Razem reakcje** | | | **19** | **1 900 PLN** |

Szkolenia z kart 1 i 5 (R1, R7) są w pozycji „Rozwój kompetencji” (2 400 PLN) i nie są liczone drugi raz.

## 4.7. Rezerwa kierownicza

- **Przeznaczenie:** wyłącznie uruchomienie planu działań R3 – wykonawca zewnętrzny dla ekranów HR (HR6).
- **Wysokość:** 3 720 PLN = 24 h × 130 PLN/h + 6 h wprowadzenia i odbioru × 100 PLN/h (rachunek skutku R3).
- **Decyzja:** kierownik projektu (A), po sygnale z przeglądu 14.02.2027.
- **Bez podwójnego liczenia:** pozostałe ryzyka po reakcjach (R2, R4, R6, R7) pokrywa rezerwa czasowa 41 h
  (3.3) – nie mają osobnej rezerwy pieniężnej.

| Budżet | Koszt |
|---|---|
| Realizacja (564 h) | 56 400 PLN |
| Reakcje na ryzyka (19 h) | 1 900 PLN |
| Rozwój kompetencji (24 h) | 2 400 PLN |
| **Budżet bazowy** | **60 700 PLN** |
| Rezerwa kierownicza (R3) | 3 720 PLN |
| **Razem z rezerwą** | **64 420 PLN** |
