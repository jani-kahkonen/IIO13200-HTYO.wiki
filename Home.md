# IIO13200-HTYO

## 1. Käyttötarkoitus
Sovellukseen voidaan tuoda karttoja grayscale kuvista, jonka jälkeen tuotua karttaa voidaan katsella 3D-tilassa käyttäen hiirtä sekä näppäimistöä. Katselutilassa käyttäjä voi lisätä karttaan muita objekteja, kuten esimerkiksi puita ja kiviä. Lopuksi käyttäjän lisäämät tiedot voidaan tallentaa XML-tiedostoon.

Toiminnot sovelluksen käyttäjän näkökulmasta:
* Karttojen tuominen.
* Objektien lisääminen.
* Objektien tallentaminen.
* Objektien avaaminen.

## 2. Arkkitehtuuri
Sovellus tulee käyttämään 3-kerros arkkitehtuuria, jossa esitys, logiikka ja tiedonkäsittely kerrokset.

![Arkkitehtuuri](http://student.labranet.jamk.fi/~H9575/IIO13200/Architecture.png)

[Kuva](http://student.labranet.jamk.fi/~H9575/IIO13200/Architecture.png)

## 3. Tietovarastot
Sovellus tulee käyttämään tietovarastonaan XML-tiedostoa, jonne kaikki tiedot tallennetaan.

* XML (read/write)
* BMP (read)

## 4. Käyttöliittymä
Sovelluksen käyttöliittymä on hyvin yksinkertainen. Käyttöliittymä koostuu kahdesta kontrollista, jotka ovat ylhäällä sijaitseva Menu ja alhaalla sijaitseva viewport3D.

![Käyttöliittymä](http://student.labranet.jamk.fi/~H9575/IIO13200/Kuva01.PNG)

[Kuva](http://student.labranet.jamk.fi/~H9575/IIO13200/Kuva01.PNG)

## 5. Kirjastot
Windows Presentation Foundation API:
* Data
* Media
* Media3D

## 6. Aikataulu
| VKO | Aika | Tehtävä | Tila
|:----:|:----:|:----:|:----:|
| 43 | 5 h | 3D scene | 1 |
| 44 | 15 h | 3D camera | 1 |
| 45 | 10 h | BMP file loader | 1 |
| 46 | 25 h | Ray picking | 1 |
| 47 | 10 h | XML file loader | 1 |
| 48 | 10 h | Test | 1 |
| 49 | 5 h | Test | 1 |
Arvio käytettävästä ajasta 80 h.