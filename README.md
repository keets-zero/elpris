# Elpriset just nu

En statisk sida (`index.html`) som visar spotpriset per kvart i SE1–SE4 och uppdaterar sig själv.
Ingen server, databas, byggsteg eller API-nyckel.

## Data

Priserna kommer från [Elpriset just nu.se](https://www.elprisetjustnu.se/elpris-api). Källänken på sidan ska finnas kvar.

## Kör lokalt

Öppna `index.html` i en webbläsare.

## Publicera med GitHub Pages

1. Lägg upp mappen i ett GitHub-förråd, grenen `main`.
2. Settings → Pages → Deploy from a branch → `main`, mappen `/ (root)`.
3. Mät hastigheten på den publicerade adressen:
   `python D:\Projekt\Webbverktyg\pagespeed.py --spara pagespeed-historik.json <adressen>`

## Årligt underhåll

Energiskatten är förifylld i `index.html` (36 öre/kWh, 2026). Kontrollera nivån vid varje årsskifte.
Besökare som redan har öppnat sidan får det nya förvalet, om de inte själva har ändrat fältet.
