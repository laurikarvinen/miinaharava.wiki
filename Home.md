# ### Miinaharava
## ### 1. Projektin Yleiskatsaus ja Tavoitteet

Tavoite: Luoda klassinen miinaharava-peli, jossa käyttäjä voi avata ruutuja ja väistää miinoja. Tavoitteena on kehittää peli, joka toimii selaimessa.

## ### 2. Sprinttien tulokset ja edistys

### Sprint 1: Kick-Off ja Suunnittelu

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

JavaScript: Pelilogiikka, kuten miinojen sijoittaminen ja klikkaustoiminnot.

Node.js ja Express: Backend-logiikka, joka käsittelee pelaajan nimen, pisteiden tallennuksen ja pelin tilan hallinnan.

SQlite: Käytetään tallentamaan pelaajan nimi ja siihen liittyvät pistetiedot.

### 4. Ominaisuudet

Toteutetut ominaisuudet:

Peliruudukko: 10x10 ruudukko generoituna ja näkyvissä selaimessa.

Miinat: Satunnainen miinojen sijoittelu toimii.

Klikkaustoiminto: Käyttäjä voi klikata ruutuja avatakseen ne.

Game Over: Jos miina löytyy, peli päättyy

Ruutujen ympäristön miinojen laskenta: Näyttää, kuinka monta miinaa on viereisissä ruuduissa.


### 5. Keskeneräiset ominaisuudet


Voittomekanismi: Peli ei vielä tarkista, onko kaikki turvalliset ruudut avattu.

Käyttöliittymän tyylittely: Ulkoasu vaatii vielä tyylittelyä.

Pisteiden laskenta: Pisteitä kertyy jokaisesta avatuista turvallisesta ruudusta, pisteet näkyvät käyttöliittymässä ruudukon yläpuolella.

Pelaajan nimen syöttäminen: Pelaaja syöttää nimensä ennen pelin alkua. 

Pisteiden laskenta ja tallennus backendissä: Käyttäjä saa pisteitä jokaisesta turvallisesta avauksesta, ja pisteet tallennetaan palvelimelle sille nimelle, jonka käyttäjä syötti.

Pelin päättyessä: Paljastetaan kaikki miinat paljastetaan ja pisteiden lasku pysähtyy.

### 6. Sprint 3: Tulevat Tehtävät

Tavoitteet:

Viimeistellä pelin logiikka ja ominaisuudet.

Voittomekanismin toteutus:

Onko kaikki turvalliset ruudut avattuja.

Ilmoittaa pelaajalle voitosta.

Lisätään käyttöliittymään viesti voitosta.

Pisteiden laskentamekanismin:

Backend-logiikka, joka tallentaa pelaajien nimet ja heidän pisteensä SQLite-tietokantaan pelin päätyttyä.
Mahdollisuus hakea ja näyttää parhaat pisteet.

