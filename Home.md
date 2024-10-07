# ### Miinaharava
## ### 1. Projektin Yleiskatsaus ja Tavoitteet
Tavoite: Luoda klassinen miinaharava-peli, jossa käyttäjä voi avata ruutuja ja väistää miinoja. Tavoitteena on kehittää peli, joka toimii selaimessa.
## ### 2. Sprinttien tulokset ja edistys
### Sprint 1: Kick-Off ja Suunnittelu
### Tavoitteet saavutettu:
Teknisen pinon valinta: HTML, CSS, ja JavaScript.
Git-repositorion luonti ja versionhallinnan käyttöönotto.
Määritetty Definition of Done: Ominaisuus katsotaan valmiiksi, kun se toimii paikallisessa ympäristössä, on testattu ja koodi on dokumentoitu Gitissä.
Sprint 2: Suunnittelu ja Implementointi
Saavutetut toiminnallisuudet:
Peliruudukko luotu: Generoitu 10x10 ruudukko käyttäen HTML:ää ja CSS:ää.
Klikkaustoiminnot toteutettu: Käyttäjä voi klikata ruutuja, ja ne paljastuvat.
Miinojen satunnainen sijoittelu: Miinat sijoitetaan satunnaisiin ruutuihin, ja pelin logiikka huomioi miinat pelin aikana.
Game Over -toiminto: Jos käyttäjä osuu miinaan, peli päättyy ja kaikki miinat paljastetaan.
### 3. Käytetty Tekninen Pino
Ohjelmointikielet ja työkalut:
HTML ja CSS: Käytetään peliruudukon ja käyttöliittymän rakentamiseen.
JavaScript: Pelilogiikka, kuten miinojen sijoittaminen, klikkaustoiminnot, pisteiden laskenta ja pelin tilan hallinta.
Git: Versionhallinta.
DevOps-käytännöt:
GitHub repository: Kaikki koodi on tallennettu ja versionhallittu GitHubissa.
### 4. Ominaisuudet
Toteutetut ominaisuudet:
Peliruudukko: 10x10 ruudukko generoituna ja näkyvissä selaimessa.
Miinat: Satunnainen miinojen sijoittelu toimii.
Klikkaustoiminto: Käyttäjä voi klikata ruutuja avatakseen ne.
Game Over: Jos miina löytyy, peli päättyy, kaikki miinat paljastetaan ja pisteiden lasku pysähtyy.
Keskeneräiset ominaisuudet:
Ruutujen ympäristön miinojen laskenta: Näyttää, kuinka monta miinaa on viereisissä ruuduissa.
Voittomekanismi: Peli ei vielä tarkista, onko kaikki turvalliset ruudut avattu.
Käyttöliittymän tyylittely: Ulkoasu vaatii vielä tyylittelyä.
Pisteiden laskenta: Pisteitä kertyy jokaisesta avatuista turvallisesta ruudusta, pisteet näkyvät käyttöliittymässä ruudukon yläpuolella.
### 5. Haasteet ja Ratkaisut
Haasteet:
Miinojen ympäristön laskenta: Olemme kohdanneet haasteita miinojen ympärillä olevien ruutujen laskemisessa ja näyttämisessä.
Voittomekanismi: Ratkaisu voittomekanismin toteuttamiseen on vielä työn alla.
Pisteiden laskenta ja seuranta: Tarvitaan selkeä logiikka pisteiden laskemiseksi ja niiden näyttämiseksi reaaliajassa käyttöliittymässä.
Ratkaisut:
Miinojen laskenta: Jatkamme laskennan toteuttamista käyttämällä silmukoita, jotka tarkistavat jokaisen ruudun ympäristön.
Pisteiden laskenta: Pisteiden seuranta on toteutettu JavaScript-logiikalla, ja ne näytetään reaaliaikaisesti selaimessa DOM-manipulaatiolla. Pelitilanteen päättyessä pisteiden lasku loppuu, ja pistetilanne jää näkyviin.
### 6. Seuraavat Askeleet
Voittomekanismi: Toteutetaan logiikka, joka tarkistaa, onko kaikki turvalliset ruudut avattu ja määrittää voittotilanteen.
Pisteiden laskenta: Viimeistellään pisteiden laskentamekanismi ja lisätään käyttöliittymässä näkyvä pistelaskuri.
Käyttöliittymän viimeistely: Parannetaan visuaalinen ulkoasu ja pelin selkeyttä.
### 7. Tiimityö ja Organisointi
Tiimityö: Olemme käyttäneet Scrum-työskentelymallia:
Jokaisella sprintillä on selkeät tavoitteet.
GitHubin issue-taulu auttaa hallitsemaan tehtäviä ja priorisoimaan sprintin tehtävät.
Viestintä ja dokumentaatio: Tiimipalaverit Teamsissa ja dokumentaatio Teamsissa.