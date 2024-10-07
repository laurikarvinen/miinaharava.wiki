# ### Miinaharava
## ### 1. Projektin Yleiskatsaus ja Tavoitteet

Tavoite: Luoda klassinen miinaharava-peli, jossa käyttäjä voi avata ruutuja ja väistää miinoja. Tavoitteena on kehittää peli, joka toimii selaimessa.

## ### 2. Sprinttien tulokset ja edistys

### Sprint 1: Kick-Off ja Suunnittelu

Tavoitteet saavutettu:

Teknisen pinon valinta: Frontend: HTML, CSS, JavaScript. Backend: Node.js ja Express.

Git-repositorion luonti ja versionhallinnan käyttöönotto.

Määritetty Definition of Done: Ominaisuus katsotaan valmiiksi, kun se toimii paikallisessa ympäristössä, on testattu ja koodi on dokumentoitu Gitissä.

### Sprint 2: Suunnittelu ja Implementointi

Saavutetut toiminnallisuudet:

Peliruudukko luotu: Generoitu 10x10 ruudukko käyttäen HTML:ää ja CSS:ää.

Klikkaustoiminnot toteutettu: Käyttäjä voi klikata ruutuja ja ne paljastuvat.

Miinojen satunnainen sijoittelu: Miinat sijoitetaan satunnaisiin ruutuihin ja pelin logiikka huomioi miinat pelin aikana.

Game Over -toiminto: Jos käyttäjä osuu miinaan, peli päättyy ja kaikki miinat paljastetaan.

### 3. Käytetty Tekninen Pino

Ohjelmointikielet ja työkalut:

HTML ja CSS: Käytetään peliruudukon ja käyttöliittymän rakentamiseen.

JavaScript: Pelilogiikka, kuten miinojen sijoittaminen, klikkaustoiminnot, pisteiden laskenta ja pelin tilan hallinta.

Node.js ja Express: Backend-logiikka, joka käsittelee pelaajan nimen, pisteiden tallennuksen ja pelin tilan hallinnan.

MongoDB: Käytetään tallentamaan pelaajan nimi ja siihen liittyvät pistetiedot.

### 4. Ominaisuudet

Toteutetut ominaisuudet:

Peliruudukko: 10x10 ruudukko generoituna ja näkyvissä selaimessa.

Miinat: Satunnainen miinojen sijoittelu toimii.

Klikkaustoiminto: Käyttäjä voi klikata ruutuja avatakseen ne.

Game Over: Jos miina löytyy, peli päättyy

Ruutujen ympäristön miinojen laskenta: Näyttää, kuinka monta miinaa on viereisissä ruuduissa.

Keskeneräiset ominaisuudet:

Voittomekanismi: Peli ei vielä tarkista, onko kaikki turvalliset ruudut avattu.

Käyttöliittymän tyylittely: Ulkoasu vaatii vielä tyylittelyä.

Pisteiden laskenta: Pisteitä kertyy jokaisesta avatuista turvallisesta ruudusta, pisteet näkyvät käyttöliittymässä ruudukon yläpuolella.

Pelaajan nimen syöttäminen: Pelaaja syöttää nimensä ennen pelin alkua. Nimi tallennetaan backendissä ja pisteet sidotaan tähän nimeen.

Pisteiden laskenta ja tallennus backendissä: Käyttäjä saa pisteitä jokaisesta turvallisesta avauksesta, ja pisteet tallennetaan palvelimelle sille nimelle, jonka käyttäjä syötti.

Pelin päättyessä: Paljastetaan kaikki miinat paljastetaan ja pisteiden lasku pysähtyy.

### 5. Seuraavat Askeleet

Voittomekanismi: Toteutetaan logiikka, joka tarkistaa, onko kaikki turvalliset ruudut avattu ja määrittää voittotilanteen.

Pelaajan nimen syöttäminen: Lisätään ominaisuus, että pelaaja voi syöttää nimensä

Pisteiden laskenta: Viimeistellään pisteiden laskentamekanismi ja lisätään käyttöliittymässä näkyvä pistelaskuri.

Käyttöliittymän viimeistely: Parannetaan visuaalinen ulkoasu ja pelin selkeyttä.


### 7. Tiimityö ja Organisointi

Tiimityö: Olemme käyttäneet Scrum-työskentelymallia:

Jokaisella sprintillä on selkeät tavoitteet.

Viestintä ja dokumentaatio: Tiimipalaverit Teamsissa ja dokumentaatio Teamsissa.