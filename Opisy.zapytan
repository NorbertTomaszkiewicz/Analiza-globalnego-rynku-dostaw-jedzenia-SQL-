# Opisy zapytań SQL: Analiza globalnego rynku dostaw jedzenia

Dokument opisuje 15 zapytań z projektu. Każde ma ten sam układ:

- **Pytanie biznesowe**: przykładowe pytanie, które ktoś mógł zadać *przed* napisaniem zapytania,
- **Zapytanie**: gotowy kod SQL (SQLite, tabela `jedzenie`),
- **Użyte funkcje i frazy**: co robi każdy element,
- **Wartość biznesowa**: jaką decyzję lub wiedzę daje wynik,
- **Wynik na danych**: konkretne liczby z analizowanego zbioru (8 000 zamówień, 12 miast, 7 kuchni, 3 kanały).

> Zbiór wygląda na syntetyczny, a część różnic między miastami jest niewielka. Wnioski traktuj jako ilustrację metody analizy, a nie jako rzeczywiste dane rynkowe.

Spis bloków: **A** Rynek i popyt (1-4) · **B** KPI (5-7) · **C** Rentowność (8-9) · **D** Logistyka (10-13) · **E** Satysfakcja i ryzyko odejścia (14-15) · **Słowniczek** na końcu.

---

## Blok A. Rynek i popyt

### 1. Udział miast w liczbie zamówień

**Pytanie biznesowe:** „W których miastach koncentruje się nasz rynek i gdzie inwestować w pierwszej kolejności?”

```sql
SELECT
  metro_city AS miasto,
  COUNT(*) AS liczba_zamowien,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (), 2) AS udzial_proc
FROM jedzenie
GROUP BY miasto
ORDER BY udzial_proc DESC;
```

**Użyte funkcje i frazy:** `COUNT(*)`, `GROUP BY`, `SUM(COUNT(*)) OVER ()` (funkcja okienna: suma po wszystkich miastach), `ROUND`, `100.0 *`, alias `AS`, `ORDER BY ... DESC`.

**Wartość biznesowa:** ranking miast według udziału w wolumenie. Pomaga ustalić priorytety inwestycji, budżet marketingowy i liczbę kurierów.

**Wynik na danych:** New York 12,63%, Tokyo 11,43%, Jakarta 10,30% i London 10,09% dają razem ok. 44,5% zamówień. Najmniejszy udział ma Toronto (5,80%).

### 2. Liczba typów kuchni w każdym mieście

**Pytanie biznesowe:** „Czy w każdym mieście mamy pełną ofertę kulinarną, czy są luki?”

```sql
SELECT metro_city AS miasto,
       COUNT(DISTINCT cuisine_category) AS liczba_typow_kuchni
FROM jedzenie
GROUP BY miasto;
```

**Użyte funkcje i frazy:** `COUNT(DISTINCT ...)` (liczy unikalne wartości), `GROUP BY`.

**Wartość biznesowa:** szybka kontrola kompletności oferty w każdym mieście.

**Wynik na danych:** każde z 12 miast ma wszystkie 7 kategorii kuchni. Luk w samej obecności kuchni nie ma, więc różnic trzeba szukać w udziałach (zapytanie 4).

### 3. Zamówienia według miasta i kuchni

**Pytanie biznesowe:** „Jaki jest popyt na poszczególne kuchnie w każdym mieście?”

```sql
SELECT
  metro_city,
  cuisine_category,
  COUNT(*) AS liczba_zamowien
FROM jedzenie
GROUP BY metro_city, cuisine_category
ORDER BY metro_city, liczba_zamowien DESC;
```

**Użyte funkcje i frazy:** `COUNT(*)`, `GROUP BY` po dwóch kolumnach, `ORDER BY` z dwoma kluczami (miasto rosnąco, liczba zamówień malejąco).

**Wartość biznesowa:** mapa popytu na kuchnie w miastach. Może wspierać decyzje o otwieraniu nowych restauracji lub o doborze menu.

**Wynik na danych:** 84 kombinacje (12 miast × 7 kuchni). W każdym mieście najczęściej zamawiane są burgery i fast food (np. New York 243, Tokyo 205, Jakarta 183 zamówienia).

### 4. Udział kuchni w zamówieniach miasta

**Pytanie biznesowe:** „Jak duży kawałek rynku lokalnego zajmuje dana kuchnia i czy miasta różnią się preferencjami?”

```sql
SELECT
  metro_city,
  cuisine_category,
  COUNT(*) AS liczba_zamowien,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER (PARTITION BY metro_city), 2) AS udzial_w_miescie_proc
FROM jedzenie
GROUP BY metro_city, cuisine_category
ORDER BY metro_city, udzial_w_miescie_proc DESC;
```

**Użyte funkcje i frazy:** `SUM(COUNT(*)) OVER (PARTITION BY metro_city)` (suma osobno w każdym mieście, więc udziały w mieście sumują się do 100%), `ROUND`, `100.0 *`.

**Wartość biznesowa:** pozwala porównać profil popytu między miastami niezależnie od ich wielkości. Dzięki temu nie mylimy „dużego miasta” z „popularną kuchnią”.

**Wynik na danych:** profil popytu jest bardzo podobny w całym zbiorze. Udział burgerów mieści się w przedziale 20,3-24,1%, sushi 15,7-19,5%, pizzy 13,0-18,3%, kuchni indonezyjskiej 13,1-17,7%, healthy 9,2-12,4%, indyjskiej 7,8-11,7% i meksykańskiej 6,6-11,6%. Wniosek: oferta może być w dużej mierze ujednolicona między miastami, a lokalne dopasowania dotyczą głównie kuchni niszowych.

---

## Blok B. KPI

### 5. KPI w każdym mieście

**Pytanie biznesowe:** „Jak wyglądają podstawowe wskaźniki w każdym mieście?”

```sql
SELECT metro_city AS miasto,
       COUNT(*)                                           AS liczba_zamowien,
       ROUND(SUM(order_value_usd), 0)                     AS sprzedaz_laczna,
       ROUND(AVG(order_value_usd), 2)                     AS srednia_wartosc_zamowienia,
       ROUND(AVG(customer_rating), 2)                     AS srednia_ocena,
       ROUND(AVG(estimated_restaurant_net_margin_usd), 2) AS srednia_marza
FROM jedzenie
GROUP BY metro_city
ORDER BY sprzedaz_laczna DESC;
```

**Użyte funkcje i frazy:** `COUNT`, `SUM`, `AVG`, `ROUND`, `GROUP BY`, aliasy (`sprzedaz_laczna` = GMV, `srednia_wartosc_zamowienia` = AOV), sortowanie po aliasie.

**Wartość biznesowa:** „deska rozdzielcza” miast w jednym zapytaniu: skala (liczba zamówień, GMV), jakość (ocena) i rentowność (marża). Dobre źródło danych do dashboardu.

**Wynik na danych:** New York ma największą sprzedaż (30 292 USD), Toronto najmniejszą (14 301 USD). Średni koszyk waha się od 28,63 USD (Berlin) do 31,61 USD (London), ocena od 4,25 do 4,33 (najwyższa: Tokyo), a marża od 10,03 USD (Berlin) do 11,27 USD (London). Miasta różnią się głównie skalą, a nie jakością i rentownością.

### 6. KPI według kuchni (cały rynek)

**Pytanie biznesowe:** „Które kuchnie sprzedają się najlepiej i które są najbardziej rentowne?”

```sql
SELECT cuisine_category AS typ_kuchni,
       COUNT(*)                                           AS liczba_zamowien,
       ROUND(SUM(order_value_usd), 0)                     AS sprzedaz_laczna,
       ROUND(AVG(order_value_usd), 2)                     AS srednia_wartosc_zamowienia,
       ROUND(AVG(customer_rating), 2)                     AS srednia_ocena,
       ROUND(AVG(estimated_restaurant_net_margin_usd), 2) AS srednia_marza
FROM jedzenie
GROUP BY cuisine_category
ORDER BY sprzedaz_laczna DESC;
```

**Użyte funkcje i frazy:** te same co w zapytaniu 5, ale grupowanie po `cuisine_category`.

**Wartość biznesowa:** rozróżnia kuchnie „wolumenowe” od „marżowych”, co pomaga w planowaniu promocji i doborze partnerów restauracyjnych.

**Wynik na danych:** burgery mają największą sprzedaż (52 657 USD, ok. 22% całości), ale sushi ma wyższy średni koszyk (32,04 USD) i najwyższą marżę (11,54 USD). Najsłabsza sprzedaż to kuchnia meksykańska (19 476 USD).

### 7. KPI według miasta i kuchni

**Pytanie biznesowe:** „Gdzie dokładnie (miasto + kuchnia) sprzedaż i marża są najwyższe, a gdzie najniższe?”

```sql
SELECT metro_city       AS miasto,
       cuisine_category AS typ_kuchni,
       COUNT(*)                                           AS liczba_zamowien,
       ROUND(SUM(order_value_usd), 0)                     AS sprzedaz_laczna,
       ROUND(AVG(order_value_usd), 2)                     AS srednia_wartosc_zamowienia,
       ROUND(AVG(customer_rating), 2)                     AS srednia_ocena,
       ROUND(AVG(estimated_restaurant_net_margin_usd), 2) AS srednia_marza
FROM jedzenie
GROUP BY metro_city, cuisine_category
ORDER BY metro_city, sprzedaz_laczna DESC;
```

**Użyte funkcje i frazy:** jak wyżej, z grupowaniem po dwóch wymiarach.

**Wartość biznesowa:** najbardziej szczegółowy widok rynku, idealny jako macierz (miasto × kuchnia) w Power BI lub Excelu.

**Wynik na danych:** 84 wiersze, średnio ok. 95 zamówień na wiersz. Przy tak małych próbach pojedyncze średnie (zwłaszcza ocena i marża) łatwo wahają się z przypadku, więc zawsze czytaj je razem z kolumną `liczba_zamowien`.

---

## Blok C. Rentowność

### 8. Zamówienia ze stratą

**Pytanie biznesowe:** „Jaki odsetek zamówień jest dla restauracji deficytowy?”

```sql
SELECT COUNT(*) AS na_minusie,
       ROUND(100.0 * COUNT(*) / (SELECT COUNT(*) FROM jedzenie), 2) AS pct
FROM jedzenie
WHERE estimated_restaurant_net_margin_usd < 0;
```

**Użyte funkcje i frazy:** `WHERE` (filtr wierszy z ujemną marżą), **podzapytanie** `(SELECT COUNT(*) FROM jedzenie)` jako mianownik, `100.0 *`, `ROUND`.

**Wartość biznesowa:** szybki sygnał ostrzegawczy o jakości modelu rentowności. Jeśli odsetek rośnie, trzeba przejrzeć rabaty i opłaty.

**Wynik na danych:** 91 zamówień na minusie, czyli 1,14% wszystkich. Problem jest marginalny.

### 9. Wpływ rabatów na koszyk, marżę i ocenę

**Pytanie biznesowe:** „Czy zniżki zwiększają koszyk, ile kosztują nas w marży i czy poprawiają oceny klientów?”

```sql
SELECT CASE
         WHEN discount_percentage = 0  THEN '1) 0%'
         WHEN discount_percentage < 10 THEN '2) 0-10%'
         WHEN discount_percentage < 20 THEN '3) 10-20%'
         WHEN discount_percentage < 30 THEN '4) 20-30%'
         ELSE '5) 30%+'
       END AS przedzial_rabatu,
       COUNT(*) AS liczba_zamowien,
       ROUND(AVG(order_value_usd), 2) AS srednia_wartosc_zamowienia,
       ROUND(AVG(estimated_restaurant_net_margin_usd), 2) AS srednia_marza,
       ROUND(AVG(customer_rating), 2) AS srednia_ocena
FROM jedzenie
GROUP BY 1
ORDER BY 1;
```

**Użyte funkcje i frazy:** `CASE WHEN ... END` (przedziały rabatu, tzw. bucketing), `GROUP BY 1` (grupowanie po pierwszej kolumnie), `ORDER BY 1`, prefiksy `1)`, `2)` w etykietach, żeby przedziały sortowały się po kolei.

**Wartość biznesowa:** pokazuje opłacalność polityki rabatowej: czy głębszy rabat „kupuje” większy koszyk lub lepszą ocenę.

**Wynik na danych:** ocena prawie się nie zmienia (4,24-4,29), więc rabaty nie poprawiają satysfakcji. Przy rabacie 30%+ średni koszyk spada do 23,10 USD, a marża do 7,82 USD (przy braku rabatu: 30,21 i 10,81 USD). Wyższe rabaty trafiają więc głównie do mniejszych zamówień. Wynik przedziału 0-10% (koszyk 41,95 USD) wyróżnia się i warto go osobno sprawdzić.

---

## Blok D. Logistyka (kanał: Online Delivery App)

W blokach D i E filtrujemy `WHERE order_channel = 'Online Delivery App'`, bo w kanałach odbioru własnego i na miejscu dystans i czas dostawy wynoszą 0.

### 10. Wpływ pogody na czas dostawy

**Pytanie biznesowe:** „O ile pogoda wydłuża dostawę i jak duże jest obciążenie logistyczne?”

```sql
SELECT weather_condition AS pogoda,
       COUNT(*) AS liczba_zamowien,
       ROUND(AVG(total_fulfillment_time_min), 1) AS sredni_czas_calkowity_min,
       ROUND(AVG(actual_delivery_time_min), 1)   AS sredni_czas_dostawy_min,
       ROUND(AVG(logistics_friction_index), 2)   AS srednie_tarcie
FROM jedzenie
WHERE order_channel = 'Online Delivery App'
GROUP BY weather_condition
ORDER BY sredni_czas_calkowity_min DESC;
```

**Użyte funkcje i frazy:** `WHERE` (filtr kanału), `AVG`, `ROUND`, `GROUP BY`. `logistics_friction_index` to wskaźnik z samego zbioru (im wyższy, tym trudniejsze warunki realizacji); jego wzór nie jest w danych opisany.

**Wartość biznesowa:** podstawa do planowania floty i komunikacji z klientem (np. dłuższy szacowany czas w czasie burzy).

**Wynik na danych:** w czasie ulewy całkowity czas wynosi 43,3 min wobec 35,0 min przy bezchmurnej pogodzie (+8,3 min), a wskaźnik tarcia 5,40 wobec 1,64.

### 11. Pogoda i godziny szczytu

**Pytanie biznesowe:** „Czy połączenie złej pogody i godzin szczytu jest szczególnie groźne dla czasu dostawy i ocen?”

```sql
SELECT CASE WHEN LOWER(is_peak_hour) = 'true' THEN 'szczyt' ELSE 'poza szczytem' END AS pora,
       weather_condition AS pogoda,
       ROUND(AVG(estimated_prep_time_min), 1)  AS czas_przygotowania_min,
       ROUND(AVG(actual_delivery_time_min), 1) AS czas_dostawy_min,
       ROUND(AVG(customer_rating), 2)          AS srednia_ocena
FROM jedzenie
WHERE order_channel = 'Online Delivery App'
GROUP BY is_peak_hour, weather_condition
ORDER BY is_peak_hour, weather_condition;
```

**Użyte funkcje i frazy:** `CASE WHEN`, `LOWER(...)` (ujednolica wielkość liter, bo kolumna `is_peak_hour` jest w bazie zapisana jako tekst `True`/`False`), `GROUP BY` po dwóch kolumnach, `ORDER BY`.

**Wartość biznesowa:** wskazuje najgorszy scenariusz operacyjny, który wymaga dodatkowych kurierów lub zmian w zasadach przyjmowania zamówień.

**Wynik na danych:** najgorsza kombinacja to ulewa w szczycie: czas dostawy 31,0 min i ocena 3,59. Najlepsza to bezchmurna pogoda poza szczytem: 14,1 min i 4,33.

### 12. Dystans a opłata za dostawę i ocena

**Pytanie biznesowe:** „Od jakiego dystansu opłata za dostawę staje się dla klienta problemem?”

```sql
SELECT CASE
         WHEN delivery_distance_km < 2  THEN '1) <2 km'
         WHEN delivery_distance_km < 5  THEN '2) 2-5 km'
         WHEN delivery_distance_km < 10 THEN '3) 5-10 km'
         ELSE '4) 10+ km'
       END AS przedzial_dystansu,
       COUNT(*) AS liczba_zamowien,
       ROUND(AVG(delivery_fee_usd), 2) AS srednia_oplata,
       ROUND(AVG(delivery_fee_ratio) * 100, 1) AS oplata_proc_wartosci,
       ROUND(AVG(customer_rating), 2) AS srednia_ocena
FROM jedzenie
WHERE order_channel = 'Online Delivery App'
GROUP BY 1
ORDER BY 1;
```

**Użyte funkcje i frazy:** `CASE WHEN` (przedziały dystansu), `GROUP BY 1`, `AVG(...) * 100` (zamiana ułamka na procent).

**Wartość biznesowa:** pomaga ustalić zasięg dostaw i strukturę opłat (np. strefy cenowe lub ograniczenie dostaw na największe odległości).

**Wynik na danych:** przy dystansie 10+ km opłata sięga średnio 8,55 USD (54,3% wartości koszyka), a ocena spada do 3,61 (poniżej 5 km: 4,35). Takich zamówień jest 539 (ok. 10% dostaw z aplikacji).

### 13. Pięć zamówień z najwyższym tarciem logistycznym w każdym mieście

**Pytanie biznesowe:** „Które konkretne zamówienia były logistycznie najtrudniejsze i czy powtarzają się wzorce?”

```sql
SELECT *
FROM (
  SELECT order_id, metro_city AS miasto, logistics_friction_index AS tarcie_logistyczne,
         total_fulfillment_time_min AS czas_calkowity_min,
         ROW_NUMBER() OVER (PARTITION BY metro_city ORDER BY logistics_friction_index DESC) AS pozycja
  FROM jedzenie
) t
WHERE pozycja <= 5;
```

**Użyte funkcje i frazy:** `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ... DESC)` (numeruje wiersze osobno w każdym mieście), **podzapytanie w `FROM`** (alias `t`), filtr `WHERE pozycja <= 5` (top 5 w grupie).

**Wartość biznesowa:** lista przypadków do ręcznego przeglądu: czy ekstremalne zamówienia łączą złą pogodę, szczyt i duży dystans. Wzorzec „top N w grupie” przydaje się w wielu analizach.

**Wynik na danych:** 60 wierszy (5 × 12 miast). Najwyższe wskaźniki tarcia w miastach mieszczą się w przedziale od 6,99 (Seoul) do 8,92 (Mumbai).

---

## Blok E. Satysfakcja i ryzyko odejścia klienta

W tym projekcie „ryzyko odejścia” to uproszczenie: zamówienia z oceną ≤ 2,5. Zbiór nie zawiera identyfikatorów klientów, więc nie da się zmierzyć faktycznego odejścia.

### 14. Próg czasu realizacji, po którym spada ocena

**Pytanie biznesowe:** „Po ilu minutach klienci przestają być zadowoleni i jaki czas dostawy powinniśmy traktować jako granicę?”

```sql
SELECT CAST(total_fulfillment_time_min / 10 AS INTEGER) * 10 AS przedzial_czasu_od_min,
       COUNT(*) AS liczba_zamowien,
       ROUND(AVG(customer_rating), 2) AS srednia_ocena,
       ROUND(100.0 * AVG(customer_rating <= 2.5), 1) AS ryzyko_odejscia_proc
FROM jedzenie
WHERE order_channel = 'Online Delivery App'
GROUP BY 1
ORDER BY 1;
```

**Użyte funkcje i frazy:** `CAST(... AS INTEGER)` (obcina część ułamkową: 47,3 min → 4,73 → 4 → przedział 40), `AVG(customer_rating <= 2.5)` (warunek daje 1 lub 0, więc średnia to udział niskich ocen), `100.0 *`, `GROUP BY 1`.

**Wartość biznesowa:** wyznacza próg SLA (cel czasowy dostawy) i pokazuje, ile kosztuje każde kolejne 10 minut opóźnienia.

**Wynik na danych:** do 49 minut ocena jest stabilna (ok. 4,35-4,37, ryzyko poniżej 1%). Od 50 minut spada do 3,78 (ryzyko 6,3%), od 60 minut do 3,48 (13,3%), a od 70 minut ryzyko przekracza 40%. Rozsądny cel operacyjny to utrzymanie dostaw poniżej 50 minut.

### 15. Udział opłaty za dostawę w wartości zamówienia a ocena

**Pytanie biznesowe:** „Przy jakiej wysokości opłaty (jako procent koszyka) klienci oceniają nas gorzej?”

```sql
SELECT CASE
         WHEN delivery_fee_ratio < 0.1 THEN '1) <10%'
         WHEN delivery_fee_ratio < 0.2 THEN '2) 10-20%'
         WHEN delivery_fee_ratio < 0.4 THEN '3) 20-40%'
         ELSE '4) 40%+'
       END AS przedzial_oplaty,
       COUNT(*) AS liczba_zamowien,
       ROUND(AVG(customer_rating), 2) AS srednia_ocena
FROM jedzenie
WHERE order_channel = 'Online Delivery App'
GROUP BY 1
ORDER BY 1;
```

**Użyte funkcje i frazy:** `CASE WHEN` (przedziały udziału opłaty), `GROUP BY 1`, `ORDER BY 1`. `delivery_fee_ratio` to opłata podzielona przez wartość koszyka (0,4 = 40%).

**Wartość biznesowa:** wspiera decyzje o minimalnej wartości zamówienia, progu darmowej dostawy i opłatach za małe koszyki.

**Wynik na danych:** ocena spada wraz z udziałem opłaty: 4,33 (poniżej 10%), 4,30 (10-20%), 4,20 (20-40%) i 4,05 (40%+). W najwyższym przedziale jest 1 069 zamówień, czyli ok. 20% dostaw z aplikacji.

---

# Słowniczek

## Frazy i funkcje SQL

| Fraza | Znaczenie |
|---|---|
| `SELECT` | wybiera kolumny lub obliczenia do wyświetlenia |
| `FROM jedzenie` | wskazuje tabelę źródłową |
| `WHERE` | filtruje wiersze *przed* grupowaniem (np. tylko aplikacja) |
| `GROUP BY` | łączy wiersze w grupy (np. miasto) i pozwala liczyć agregaty |
| `GROUP BY 1` | grupuje po pierwszej kolumnie z `SELECT` (skrót) |
| `ORDER BY` | sortuje wynik; `DESC` malejąco, bez niego rosnąco |
| `AS` | alias, czyli nazwa kolumny w wyniku |
| `COUNT(*)` | liczba wierszy w grupie |
| `COUNT(DISTINCT x)` | liczba unikalnych wartości kolumny x |
| `SUM(x)` / `AVG(x)` | suma / średnia wartości kolumny x |
| `ROUND(x, n)` | zaokrągla x do n miejsc po przecinku |
| `CASE WHEN ... THEN ... ELSE ... END` | warunek (jak „jeśli”), służy do tworzenia kategorii i przedziałów |
| `CAST(x AS INTEGER)` | zamienia liczbę na całkowitą (obcina część ułamkową) |
| `LOWER(x)` | zamienia tekst na małe litery |
| `100.0 *` | wymusza dzielenie dziesiętne (bez `.0` SQLite dzieli liczby całkowite i obcina wynik) |
| `OVER ()` | funkcja okienna liczona po całym wyniku, bez zwijania wierszy |
| `PARTITION BY x` | dzieli „okno” na osobne grupy (np. osobno każde miasto) |
| `SUM(COUNT(*)) OVER ()` | suma liczników po wszystkich grupach, używana do obliczania udziałów |
| `ROW_NUMBER() OVER (...)` | numeruje wiersze w grupie według zadanej kolejności |
| podzapytanie | zapytanie wewnątrz zapytania, np. `(SELECT COUNT(*) FROM jedzenie)` albo `FROM (...) t` |
| `AVG(warunek)` | w SQLite warunek daje 1 lub 0, więc średnia to udział spełniających go wierszy |

## Pojęcia biznesowe i kolumny

| Pojęcie | Znaczenie |
|---|---|
| **GMV** (`sprzedaz_laczna`) | Gross Merchandise Value, łączna wartość złożonych zamówień |
| **AOV** (`srednia_wartosc_zamowienia`) | Average Order Value, średnia wartość jednego koszyka |
| **Marża** (`estimated_restaurant_net_margin_usd`) | szacowany zysk netto restauracji na zamówieniu |
| **Ocena** (`customer_rating`) | ocena klienta w skali do 5 |
| **Ryzyko odejścia** | w projekcie: udział zamówień z oceną ≤ 2,5 (uproszczenie, bez identyfikatorów klientów) |
| **Czas całkowity** (`total_fulfillment_time_min`) | czas przygotowania + czas dostawy |
| **Tarcie logistyczne** (`logistics_friction_index`) | wskaźnik trudności realizacji zamówienia, pochodzi ze zbioru danych |
| **Udział opłaty** (`delivery_fee_ratio`) | opłata za dostawę podzielona przez wartość koszyka |
| **Godziny szczytu** (`is_peak_hour`) | zamówienia w porach największego ruchu |
| **SLA** | uzgodniony cel czasowy realizacji (tu: próg ok. 50 minut) |
| **Bucketing** | grupowanie wartości ciągłych w przedziały (rabat, dystans, czas, opłata) |
