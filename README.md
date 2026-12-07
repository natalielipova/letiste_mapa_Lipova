# Nejvytíženější letiště světa (2012) – mapová aplikace

KGI/ACART, 10. úkol · autorka: **Natálie Lípová**. Interaktivní mapa 25 letišť s nejvyšším počtem odbavených cestujících v roce 2012.

- **Technologie:** MapLibre GL JS 5.6 (přibaleno v `lib/`, bez CDN), podkladová mapa OpenFreeMap Positron (bez API klíče), čisté HTML/CSS/JS bez build kroku.
- **Spuštění lokálně:** stačí otevřít `index.html` dvojklikem (data jsou načtená jako skripty, takže funguje i z disku).
- **Publikace:** GitHub Pages (Settings → Pages → Deploy from branch → `main` / root) nebo přetažení složky na vercel.com.

## Checklist pravidel a jejich splnění

Vlastní checklist doplněný o pravidla z přednášky 10 (Kartografické aspekty webových map). Hodnocení aplikace: 25/25.

| ID | Aspekt | Pravidlo | Stav | Typ | Jak je splněno |
|---|---|---|---|---|---|
| 1 | kartografický | Obsahuje mapa výstižný a jasný název (co, kde, kdy), aspoň v `<title>`? | ano | statický | Nadpis i <title>: 25 nejvytíženějších letišť · svět · rok 2012 |
| 2 | kartografický | Obsahuje mapa tiráž / metadata (autor, zdroje dat, licence)? | ano | statický | Patička panelu + dialog „O mapě a metodě“ |
| 3 | kartografický | Má mapová aplikace přístupnou legendu? | ano | statický | Legenda je vždy viditelná v panelu |
| 4 | kartografický | Je legenda generovaná z aktivních vrstev? | ano | dynamický | Vypnutá vrstva z legendy zmizí, 3D reliéf se do ní přidá |
| 5 | kartografický | Přizpůsobuje se legenda aktuálnímu výřezu/měřítku? | ano | dynamický | Velikost kruhů v legendě se přepočítává se zoomem |
| 6 | kartografický | Je měřítko grafické a dynamické (nikdy číselné)? | ano | dynamický | ScaleControl, metrické jednotky |
| 7 | kartografický | Odpovídá metoda datům a funguje napříč zoomy? | ano | dynamický | Proporcionální kruhy (plocha ~ počet cestujících), škálované se zoomem |
| 8 | kartografický | Jsou použité barvy intuitivní? | ano | statický | Barva = region (kvalitativní paleta), velikost = počet cestujících; tlumený podklad |
| 9 | kartografický | Je dodržena typografická hierarchie? | ano | statický | Nadpis → podnadpis → nadpisy sekcí → legenda → popisky |
| 10 | kartografický | Jsou popisy opatřeny jemným halo efektem? | ano | statický | Kódy IATA s jemným bílým halo 1,2 px; popisky podkladu česky a tlumeně |
| 11 | kartografický | Nabízí aplikace alternativní barevné schéma pro uživatele s poruchou barvocitu? | ano | dynamický | Přepínač „Pro poruchy barvocitu“ (paleta Okabe–Ito pro všech 5 regionů) |
| 12 | kartografický | Je zohledněno zkreslení Web Mercatoru (plochy, délky)? | ano | dynamický | Symboly v pixelech, přepínač na glóbus, poznámka v dialogu |
| 13 | kartografický | Umožňuje aplikace přepínat mezi 2D a 3D zobrazením terénu / prostorových dat? | ano | dynamický | Tlačítko 3D: reliéf terénu s převýšením 1,5× a náklon 60° |
| 14 | uživatelský | Zaujímá mapové pole dominantní plochu? | ano | statický | Mapa přes celou obrazovku, panel jako překryv |
| 15 | uživatelský | Obsahuje aplikace tlačítko pro návrat na výchozí zobrazení mapy (Home extent)? | ano | dynamický | Domeček: vrátí výřez se všemi daty, 2D a nulový náklon |
| 16 | uživatelský | Umožňuje aplikace uživatelské zapínání a vypínání jednotlivých tematických vrstev? | ano | dynamický | Zaškrtávací pole pro kruhy a pro kódy IATA |
| 17 | uživatelský | Lze u zapnutých tematických vrstev interaktivně regulovat jejich průhlednost (posuvník)? | ano | dynamický | Posuvník průhlednosti 0–90 % |
| 18 | uživatelský | Jsou UI prvky jen nezbytné a konzistentní? | ano | statický | Zoom, kompas, Home, projekce, 2D/3D, vrstvy; jednotný styl |
| 19 | uživatelský | Lze zobrazit detail objektu (atributy) po kliknutí? | ano | dynamický | Bublina s fotkou, počtem cestujících, pořadím a poznámkou; klik i ze seznamu |
| 20 | technický | Načítají se mapové vrstvy a dlaždice plynule při posunu a zoomování bez záseků? | ano | dynamický | Vektorové dlaždice, data 15 kB, knihovna přibalená |
| 21 | technický | Přizpůsobuje se rozhraní mapy velikosti okna prohlížeče (responzivní chování)? | ano | dynamický | Na mobilu sbalitelný spodní panel |
| 22 | technický | Funguje aplikace bez API klíčů a je veřejně publikovaná? | ano | statický | OpenFreeMap + AWS Terrain Tiles; GitHub Pages |
| 23 | datový | Jsou data zkontrolovaná a vyčištěná? | ano | statický | Opraven překlep McCarran, doplněna země Singapur, opraveny prohozené URL fotek, https |
| 24 | datový | Je uveden zdroj dat a jejich časová platnost? | ano | statický | ACI, rok 2012 (ověřeno); OurAirports pro kódy IATA |
| 25 | datový | Jsou data oddělená od kódu v otevřeném formátu? | ano | statický | data/letiste_top25_2012.geojson |

## Zdroje

- Počty cestujících: ACI – Airports Council International, předběžný žebříček za rok 2012 (soubor `locations.csv` z podkladů předmětu).
- Kódy IATA: [OurAirports](https://ourairports.com/data/), public domain.
- Podkladová mapa: © přispěvatelé [OpenStreetMap](https://www.openstreetmap.org/copyright) (ODbL), OpenMapTiles, OpenFreeMap; záložně Natural Earth (public domain).
- Reliéf (3D): Terrain Tiles – Mapzen, AWS Open Data.
- Fotografie: Wikimedia Commons (licence na stránce souboru).
- Vytvořeno s pomocí AI (Claude).
- Licence mapy: CC BY 4.0.
