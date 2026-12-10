# gis-data-portfolio
Projekty z zakresu GIS, analizy sieciowej i kartografii (QGIS, ArcGIS).
Portfolio GIS i analizy danych
==============================

Moje projekty z zakresu GIS (QGIS, ArcGIS), pracy z danymi satelitarnymi, analiz sieciowych oraz kartografii.

**Używane narzędzia i dane:** QGIS, ArcGIS Pro, Python (ArcPy), SQL (PostGIS), dane Sentinel-2, OpenStreetMap, BDL GUS, PRG.

---

**1. Analiza terenu pod inwestycję i badanie widoczności (Gmina Niepołomice)**

Porównanie dwóch propozycji lokalizacji strefy inwestycyjnej w okolicach Woli Batorskiej i Zabierzowa Bocheńskiego. Sprawdziłem pokrycie terenu na podstawie danych satelitarnych (Sentinel-2 / SPOT) oraz wykonałem analizę widoczności (*Viewshed*) na Numerycznym Modelu Pokrycia Terenu (NMPT 3 m), żeby ocenić, w którym wariancie inwestycja będzie mniej widoczna z okolicznej zabudowy. Układ współrzędnych: EPSG:2180.

![Analiza terenu inwestycyjnego Niepołomice](niepolomice-investment.png)

---

**2. Wyznaczanie najszybszej trasy dojazdu do SOR (Kraków)**

Analiza sieciowa na danych drogowych OpenStreetMap dla Krakowa (układ EPSG:2180). Celem było znalezienie najszybszej trasy przejazdu karetki z miejsca wypadku na Borku Fałęckim do najbliższego Szpitalnego Oddziału Ratunkowego z uwzględnieniem prędkości i oporu na poszczególnych klasach dróg (narzędzia `r.cost` i `r.drain` w GRASS GIS).

![Optymalizacja trasy do SOR w Krakowie](sor-routing-krakow.png)

---

**3. Kartogram gęstości zaludnienia Polski – porównanie metod klasyfikacji (BDL GUS / PRG)**

Połączenie danych demograficznych z Banku Danych Lokalnych (GUS) z granicami administracyjnymi z Państwowego Rejestru Granic (PRG). Na planszy zestawiłem podział Polski na województwa, powiaty i gminy, a następnie na przykładzie woj. mazowieckiego przetestowałem 5 metod podziału klasowego (kwantyle, równe przedziały, interwał geometryczny, podział naturalny, odchylenie standardowe) oraz różną liczbę przedziałów, wybierając najbardziej czytelny wariant (5 klas, metoda kwantyli).

![Kartogram gęstości zaludnienia](kartogram-gestosc-zaludnienia.png)

---

**Wybrane kursy i certyfikaty**
* **Esri:** Python Scripting for Geoprocessing Workflows (Esri, 2026), Python for Everyone (Esri, 2026), Introduction to Coordinate Systems (Esri, 2026)
* **Google:** Google Analytics 4 (GA4), Google Ads (Search / Display)
* **Język angielski:** poziom B2
