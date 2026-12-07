# NBW Drone vluchtcheck

Webtool van Norré-Behaegel Wegenbouw (dienst landmeting) die per adres, punt of getekende zone nagaat of een dronevlucht kan doorgaan.

Gecontroleerd: wind op vlieghoogte, rukwind, wind bij opstijgen/landen, neerslag, weertype, zicht, wolkenbasis, temperatuur, Kp-index, daglicht en zonnehoogte. Limieten per toestel (Phantom 4 RTK, Matrice 4D, eigen profiel) zijn aan te passen in de tool.

## Databronnen

- Weersverwachting: Open-Meteo
- Kp-index: NOAA SWPC
- Adressen: Geolocation Service Digitaal Vlaanderen, terugval OpenStreetMap Nominatim
- Kaartachtergronden: OpenStreetMap, orthofoto en GRB van Digitaal Vlaanderen, Esri World Imagery

De tool vervangt de preflight-check niet. Geozones en toelatingen: https://map.droneguide.be

## Publiceren met GitHub Pages

1. Maak op GitHub een nieuwe repository aan, bv. `drone-vluchtcheck` (Public, zie opmerking).
2. Kies "uploading an existing file" en sleep alle bestanden uit deze map erin. `.nojekyll` is optioneel; Windows verbergt het soms, dat is geen probleem.
3. Commit naar de branch `main`.
4. Ga naar Settings > Pages. Kies bij Source "Deploy from a branch", branch `main`, map `/ (root)`, en klik Save.
5. Na een minuut staat de site op `https://<gebruikersnaam>.github.io/drone-vluchtcheck/`.

Opmerking: met een gratis GitHub-account moet de repository publiek zijn om Pages te gebruiken. De code bevat geen vertrouwelijke gegevens; instellingen en getekende zones worden enkel lokaal in de browser van de gebruiker bewaard.

## Bijwerken

Upload een nieuwe `index.html` in de repository. GitHub Pages zet de nieuwe versie binnen enkele minuten online.

## Op de gsm

Open de link en kies "Toevoegen aan beginscherm" (iPhone: deelknop; Android: menu). De tool opent dan als app met eigen icoon.

