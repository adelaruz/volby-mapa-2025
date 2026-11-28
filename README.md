# Interaktivní mapa voleb 2025 podle obcí

Jednostránková aplikace v HTML/CSS/JavaScriptu. Používá Leaflet a geografická data ČSÚ načítaná přímo z ArcGIS REST služby ČSÚ.

## Jak mapu spustit
1. Otevři `index.html` v prohlížeči (při některých nastaveních prohlížeče je lepší spustit ji přes GitHub Pages).
2. Aplikace potřebuje připojení k internetu, protože načítá knihovnu Leaflet, podkladovou mapu OpenStreetMap a data ČSÚ.

## Jak ji zveřejnit přes GitHub Pages
1. Na GitHubu vytvoř nové veřejné repository, například `volby-mapa-2025`.
2. Nahraj do něj soubor `index.html` (a tento README).
3. V repository otevři **Settings → Pages**.
4. V části **Build and deployment** vyber **Deploy from a branch**, větev `main` a složku `/ (root)`, pak ulož.
5. Po chvíli se zobrazí adresa webu ve tvaru `https://TVUJ-UCET.github.io/volby-mapa-2025/`.

## Data a metodika
- Zdroj geografických hranic a volebních ukazatelů: Český statistický úřad, datová sada „Volby do Poslanecké sněmovny 2025 za obce“ v Národním katalogu otevřených dat.
- Aplikace používá sedm ukazatelů podílu hlasů: ANO 2011, SPOLU, STAN, Piráti, SPD, AUTO (Motoristé sobě) a Stačilo!.
- Barva obce označuje subjekt s nejvyšším podílem z těchto sedmi sledovaných subjektů. Nejde tedy o porovnání všech kandidujících subjektů, ale o srovnání sedmi stran/koalic obsažených v této geografické datové sadě.
- Volební účast a platné hlasy jsou zobrazeny podle atributů publikovaných ČSÚ.

## Použité technologie
- Leaflet 1.9.4
- OpenStreetMap
- ArcGIS REST / GeoJSON
- HTML, CSS, JavaScript

## Zdroje
- ČSÚ – otevřená data voleb do Poslanecké sněmovny 2025: https://volby.gov.cz/opendata/ps2025/ps2025_opendata.htm
- NKOD – geografická datová sada za obce: https://data.gov.cz/datová-sada?iri=https://data.gov.cz/zdroj/datové-sady/00025593/2db987d4a5fd948b59cdedd24edc27eb
- ArcGIS REST služba ČSÚ: https://geodata.csu.gov.cz/server/rest/services/Hosted/sldb2021_volbypspdvacetpet/FeatureServer/220043
- OpenStreetMap: https://www.openstreetmap.org/copyright
