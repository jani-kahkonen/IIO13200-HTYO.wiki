# IIO13200-HTYO

## 1. Käyttötarkoitus
Sovellukseen voidaan tuoda karttoja bitmap (BMP) formaatista, jonka jälkeen ladattua mallia voidaan katsella 3D-tilassa käyttäen hiirtä sekä näppäimistöä. Katselutilassa käyttäjä voi lisätä karttaan muita malleja, kuten puita ja kiviä. Lopuksi käyttäjän lisäämä tieto tallennetaan XML-tiedostoon.

Toiminnot sovelluksen käyttäjän näkökulmasta:
* Karttojen lataaminen.
* Mallien lisääminen.
* Mallien poistaminen.
* Tallennus

## 2. Arkkitehtuuri
Sovellus tulee käyttämään 3-kerros arkkitehtuuria, jossa esitys, logiikka ja tiedonkäsittely kerrokset.

## 3. Tietovarastot
Sovellus tulee käyttämään tietovarastonaan XML-tiedostoa, jonne kaikki tiedot tallennetaan.

* XML (read/write)
* BMP (read)

## 4. Käyttöliittymä
Sovelluksen käyttöliittymä on hyvin yksinkertainen. Käyttöliittymä koostuu kahdesta kontrollista, jotka ovat ylhäällä sijaitseva Menu ja alhaalla sijaitseva viewport3D.

## 5. Kirjastot
Windows Presentation Foundation API:
* Media3D
* Data

## 6. Aikataulu
| VKO | Aika | Tehtävä |
|:----:|:----:|:----:|
| 43 | 5 h | 3D scene |
| 44 | 15 h | 3D camera |
| 45 | 10 h | BMP file loader |
| 46 | 20 h | Ray picking |
| 47 | 10 h | XML file loader |
| 48 | 15 h | Varaus |
| 49 | 5 h | Viimeistely |
Arvio käytettävästä ajasta 80 h.