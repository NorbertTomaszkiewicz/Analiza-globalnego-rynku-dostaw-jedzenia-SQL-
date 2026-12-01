# Analiza globalnego rynku dostaw jedzenia (SQL)

Projekt analityczny oparty na zbiorze 8 000 zamówień z dostaw jedzenia w 12 miastach świata. Za pomocą SQL (SQLite) badam, gdzie koncentruje się popyt, jak kształtują się kluczowe wskaźniki (KPI), jak rabaty i opłaty wpływają na rentowność oraz jakie czynniki logistyczne obniżają satysfakcję klientów.

## Opis projektu

**Projekt analizy danych: Analiza globalnego rynku dostaw jedzenia**

Zaimportowałem i przygotowałem zbiór danych o dostawach jedzenia (8 000 zamówień, 12 miast, 7 kategorii kuchni, 3 kanały sprzedaży) w bazie SQLite, w tym ujednoliciłem obsługę kolumny godzin szczytu zapisanej jako tekst oraz sprawdziłem zamówienia ze stratą (91 zamówień, 1,14% całości).

Wykonałem agregację danych w SQL (GROUP BY, COUNT, SUM, AVG, CASE WHEN, funkcje okienne SUM() OVER z PARTITION BY i ROW_NUMBER, podzapytania), aby obliczyć wskaźniki KPI, takie jak sprzedaż łączna (GMV), średnia wartość zamówienia (AOV), średnia marża restauracji, średnia ocena klienta oraz udział miast i kuchni w zamówieniach.

Przeanalizowałem wpływ rabatów, opłat za dostawę, dystansu, pogody i godzin szczytu na czas dostawy, marżę i satysfakcję klientów oraz wyznaczyłem progi, po których rośnie ryzyko niskich ocen.

Przygotowałem 15 zapytań analitycznych w 5 blokach tematycznych (rynek i popyt, KPI, rentowność, logistyka, satysfakcja), z opisem pytania biznesowego i wartości dla każdego z nich.

Sformułowałem wnioski biznesowe, m.in.: dostawy powyżej 50 minut istotnie obniżają oceny, opłata przekraczająca 40% wartości koszyka wiąże się z gorszymi ocenami, a rabaty nie poprawiają satysfakcji klientów.

**Technologie:** SQL (SQLite), DB Browser for SQLite

## Zbiór danych

- Plik: `global_food_delivery_enriched_market_2026.csv`, 8 000 wierszy i 26 kolumn, import do tabeli `jedzenie`.
- Wymiary: miasto (`metro_city`), kuchnia (`cuisine_category`), kanał (`order_channel`: aplikacja, odbiór własny, na miejscu), pogoda, godziny szczytu, poziom cen restauracji, segment klienta.
- Miary: wartość zamówienia, rabat, opłata za dostawę, dystans, czasy przygotowania i dostawy, ocena klienta, szacowana marża restauracji, wskaźnik tarcia logistycznego.

## Zawartość repozytorium

| Plik | Opis |
| `README.md` | ten plik |
| `Opisy_zapytan.md` | szczegółowe opisy 15 zapytań: pytanie biznesowe, funkcje, wartość, wyniki, słowniczek |
| `Jedzenie.sqbpro` | projekt DB Browser for SQLite z zapytaniami |
| `global_food_delivery_enriched_market_2026.csv` | dane źródłowe |

## Jak uruchomić

1. Zainstaluj [DB Browser for SQLite](https://sqlitebrowser.org/).
2. Utwórz bazę `Jedzenie.db` i zaimportuj CSV: *Plik → Importuj → Tabela z pliku CSV*, nazwij tabelę `jedzenie`, zaznacz „Nazwy kolumn w pierwszym wierszu”.
3. Kolumna `is_peak_hour` zaimportuje się jako tekst (`True`/`False`), dlatego zapytania używają `LOWER(is_peak_hour) = 'true'`. Alternatywnie zamień ją na 0/1:
   ```sql
   UPDATE jedzenie
   SET is_peak_hour = CASE WHEN LOWER(is_peak_hour) = 'true' THEN 1 ELSE 0 END;
   ```
   (po tej zmianie zapytania z `CASE WHEN LOWER(...)` trzeba dostosować do wartości 0/1).
4. Otwórz `Jedzenie.sqbpro` lub wklej zapytania z `Opisy_zapytan.md` w zakładce *Wykonaj SQL*.

## Zakres analiz

| Blok | Zapytania | Pytanie, na które odpowiadają |
|---|---|---|
| **A. Rynek i popyt** | 1-4 | Gdzie jest popyt i jakie kuchnie dominują w miastach? |
| **B. KPI** | 5-7 | Jakie są sprzedaż, koszyk, ocena i marża według miasta i kuchni? |
| **C. Rentowność** | 8-9 | Ile zamówień przynosi stratę i czy rabaty się opłacają? |
| **D. Logistyka** | 10-13 | Jak pogoda, szczyt i dystans wpływają na czas i opłaty dostawy? |
| **E. Satysfakcja** | 14-15 | Po jakim czasie i przy jakiej opłacie spadają oceny? |

Pełny opis każdego zapytania znajduje się w [`Opisy_zapytan.md`](Opisy_zapytan.md).

## Najważniejsze wnioski

- **Rynek jest skoncentrowany:** cztery największe miasta (New York, Tokyo, Jakarta, London) dają ok. 44,5% zamówień.
- **Profil popytu jest podobny wszędzie:** burgery i fast food są najczęściej zamawiane w każdym z 12 miast (20-24% zamówień), więc różnice między miastami dotyczą głównie skali.
- **Próg 50 minut:** do 49 minut ocena wynosi ok. 4,35, od 50 minut spada do 3,78, a od 70 minut ponad 40% zamówień ma ocenę ≤ 2,5.
- **Opłata za dostawę:** przy opłacie powyżej 40% wartości koszyka średnia ocena wynosi 4,05 wobec 4,33 przy opłacie poniżej 10%. Dotyczy to ok. 20% dostaw z aplikacji.
- **Dystans:** powyżej 10 km ocena spada do 3,61, a opłata sięga średnio 54% wartości koszyka.
- **Pogoda i szczyt:** ulewa w godzinach szczytu daje najdłuższe dostawy (31,0 min) i najniższą ocenę (3,59).
- **Rabaty:** nie poprawiają ocen (4,24-4,29 we wszystkich przedziałach), a przy rabacie 30%+ spada średni koszyk i marża.

## Ograniczenia danych

- Zbiór wygląda na **syntetyczny**: różnice między miastami są niewielkie, a część zależności wygląda na wynikającą z reguł generowania danych. Wnioski dobrze ilustrują metodę, ale nie powinny być traktowane jako dane rynkowe.
- **Brak daty i identyfikatora klienta:** nie da się analizować trendów w czasie, retencji ani prawdziwego odejścia klientów. „Ryzyko odejścia” to zamówienia z oceną ≤ 2,5.
- **Wskaźnik tarcia logistycznego** pochodzi ze zbioru, a jego wzór nie jest opisany.
- W kanałach odbioru własnego i na miejscu dystans i czas dostawy wynoszą 0, dlatego analizy logistyczne dotyczą wyłącznie aplikacji.
- W podziale miasto × kuchnia przypada średnio ok. 95 zamówień na grupę, więc średnie mogą się wahać z przypadku.

## Możliwe rozszerzenia

- Dashboard w Power BI korzystający z widoków SQL (macierz miasto × kuchnia, progi czasu i opłat).
- Tabela wymiarów miast (kraj, region, populacja) i analiza z użyciem `JOIN`.
- Wymiar daty (nawet wygenerowany) i analiza trendów (`LAG`, sumy narastające).

## Autor

Norbert Tomaszkiewicz, analityk danych.
