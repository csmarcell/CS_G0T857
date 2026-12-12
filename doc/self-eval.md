[pontozolap_G0T857.md](https://github.com/user-attachments/files/36261524/pontozolap_G0T857.md)
# Pontozólap

Név: Csécsényi Marcell

Neptun: G0T857

## Projekt rövid leírása:

Egy egyszerű ASP.NET Core Web API + statikus weboldal Európa országainak és városainak megjelenítésére. Az `index.html` betöltésekor futó javascript lekéri az országokat az API-ról: egy táblázatot és zászlós kártyákat (ország neve, népessége, zászló) épít belőlük, a városokkal pedig feltölti a legördülő listákat. 

Az oldalon három funkció érhető el:

- **Hőmérséklet**: kiválasztott város aktuális levegőhőmérséklete.
- **Ünnepnapok**: kiválasztott ország ünnepnapjainak száma és az első ünnepnap.
- **Távolság két város között**: a kiválasztott két város távolsága egymástól.

## Hozott anyagok:
##### Saját Adatbázis

![image](./azure.png)
![image](./query.png)
Az adatbázis szerkezete:
```mermaid
erDiagram
    Country {
        int CountryId PK
        nvarchar50 Name UK
        char2 Code
        int Population
    }
    City {
        int CityId PK
        nvarchar50 Name
        int Population
        float Lat
        float Lon
        int CountryId FK
    }
    Country ||--o{ City : "tartalmaz"
```

- `2x1p` Az alkalmazásban használt táblánként pont (Country, City)
- `1p` Az adatbázis tartalmaz Constraint-eket (min 2)
- `2p` Az adatbázis saját Azure SQL szerveren van 
- `1p` Az adatbázis adatainak forrásmegjelölése értsd: miből készült és hogyan:

  > Forrás: Mintaadatok, (országok, városok lakossága, koordináták) kerekített, közelítő értékek, nem hivatalos statisztikából, AI (Claude) által összeállítva. Az adatbázis létrehozó parancsokat AI segítségével állítottam össze.

Részösszeg: `6p`  
Eddig:`6p`
##### Weboldal

![image](./weboldal.gif)

- `1p` A weboldalnak van egy értelmezhető struktúrája (`header`, `main`, `section`-ök, táblázat, kártyák, funkciók; `index.html`)
- `1p` A weboldal dinamikus tartalommal tölthető fel adatbázison keresztül (az országtábla, a kártyák és a legördülők)
- `1p` A weboldal használ legalább 20 sor értelmes css-t (`style.css`)
- `1p` A weboldal javascriptet használ API végpont által szolgáltatott adatok betöltésére, hozott anyagként (`hozott.js`: kártyák és legördülők feltöltése)
- `1p` A weboldal javascriptje más funkciót is ellát, mint az adatok betöltése (`vizsga.js`: gombok eseménykezelői, külső API hívások, távolságszámítás indítása)

Részösszeg: `5p`  
Eddig: `11p`

### Egyéb, extra

![image](./regex.png)
![image](./scaffold.png)


- `2p` Regex alkalmazása validáláson túl (ezres tagolású népesség-megjelenítés `hozott.js` 7. sor)

- `2x1p` `Scaffold-DbContext` használata (`Models` mappa: `Country.cs`, `City.cs`, `EuropaContext.cs`)

Részösszeg: `4p`  
Eddig: `15p`

#### Bonyolultabb algoritmus használata értelmes feladatra

Két város távolsága a földrajzi koordinátáik alapján, **Haversine-képlettel** (`Geo.cs`, `Geo.Haversine`).

![image](./tavolsag.png)

- `1p` Az algoritmus egy önállóan értelmezhető egységet képez, az alkalmazástól függetlenül (négy számot kap és egy távolságot ad vissza, bárhol újrahasználható)
- `1p` Az algoritmus értelmes szerepet kap az alkalmazásban és nem lehet beépített megoldásokra kicserélni, nincs túlbonyolítva
- `1p` Az algoritmus az adatbázis adataira épít (a `City` tábla `Lat` és `Lon` oszlopait használja)
- `1p` Az algoritmus (8. osztályig nem tanított) matematikai képletet is alkalmaz ([Haversine-képlet](https://en.wikipedia.org/wiki/Haversine_formula))

```csharp
public static double Haversine(double lat1, double lon1, double lat2, double lon2)
{
    int R = 6378; //A Föld egyenlítői sugara
    double dLat = Rad(lat2 - lat1);
    double dLon = Rad(lon2 - lon1);
    double a = Math.Pow(Math.Sin(dLat / 2), 2) + Math.Cos(Rad(lat1)) * Math.Cos(Rad(lat2))
        * Math.Pow(Math.Sin(dLon / 2), 2);

    double c = 2 * Math.Atan2(Math.Sqrt(a), Math.Sqrt(1 - a));
    return (R * c);
}
```

Részösszeg: `4p`  
Eddig: `19p`

### ASP .NET

![image](./program.png)

- `2p` `program.cs` beállítása `wwwroot` mappában tárolt statikus tartalmak megosztására (`Program.cs` 23-24. sor)


Részösszeg: `2p`  
Eddig: `21p`

##### API végpontok

![image](./swagger.png)

- `3p` Teljes SQL tábla adatainak szolgáltatása API végponton keresztül (countries, cities; `CitiesController.cs` 13.sor, `CountriesController.cs` 13.sor)


- `2x2p` SQL tábla egy választható rekordjának szolgáltatása API végponton keresztül (`GET api/countries/{id}`, `GET api/cities/{id}`; `CitiesController.cs` 24.sor, `CountriesController.cs` 24.sor)

- `3p` SQL tábla egy választható rekordjának törlése (`DELETE api/cities/{id}`, `DELETE api/countries/{id}`; `CitiesController.cs` 71.sor, `CountriesController.cs` 75.sor)

- `5p` Új rekord felvétele `HttpPost` metóduson keresztül SQL táblába (`POST api/cities`, `POST api/countries`; `CitiesController.cs` 38.sor, `CountriesController.cs` 39.sor)

- `2x3p` Rekord módosítása `HttpPost` metóduson keresztül SQL táblában (`POST api/countries/update`, `POST api/cities/update`; `CitiesController.cs` 50.sor, `CountriesController.cs` 53.sor)

- `2x5p` Külső API végpont használata JS kódban:
  - Open-Meteo, aktuális időjárás a város koordinátáival (`wwwroot/vizsga.js` 24-32. sor): <https://api.open-meteo.com/v1/forecast>
  - Nager.Date, ország ünnepnapjai (`wwwroot/vizsga.js` 34-40. sor): <https://date.nager.at/api/v3/PublicHolidays/2026/{országkód}>

![image](./kulso_api.png)

Részösszeg: `31p`  
Eddig: `52p`

##### Javascript

![image](./dom_tablazat.png)

- `1x5p` DOM feltöltése javascripttel a `vizsga.js`-ben (a ZH alatt írva, nem hozott):
  -  Az országok táblázatának sorait a script hozza létre és tölti fel az `api/countries` adataival (azonosító, név, kód, népesség), `wwwroot/vizsga.js` 3-18. sor.


Részösszeg: `5p`
Eddig: `57p`
## Ismert hibák, korlátok

- Olyan országot, amelyhez még tartoznak városok, az idegen kulcs miatt nem lehet törölni (`DELETE api/countries/{id}`); a törlést városra, illetve város nélküli országra mutatom be.
- Az ünnepnap funkció a Nager.Date szolgáltatásra épít: ha az API egy országkódhoz nem ad adatot, a weboldalon nem jelenik meg eredmény.

## Összesen: `57p`
