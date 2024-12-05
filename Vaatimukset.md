### Vaatimukset-sivu

# Käyttäjätarpeet:

Käyttäjät tarvitsevat pelin, jossa voi viettää vapaa-aikaa
Käyttäjä tarvitsee tavan asettaa pelin vaikeustaso.

# Oletukset ja Riippuvuudet

Oletukset:

Peli toimii kunnolla kaikilla moderneilla selaimilla.

Riippuvuudet:

Node.js ja Express -palvelin on tarvittava backendin käsittelemiseksi.
SQLite-tietokanta tallentaa pisteet.

Tekniset Vaatimukset:

Frontend:
HTML, CSS, JavaScript
React (Reactin käyttöliittymäkomponentteihin)

Backend:
Node.js ja Express

Tietokanta:
SQLite3

# Toiminnalliset Vaatimukset:

Ominaisuus 1: Peliruudukon luominen
Kuvaus: Pelissä on ruudukko, joka luodaan HTML:n ja CSS:n avulla.
Hyväksymistestaus: Ruudukon täytyy näkyä oikein pelissä ja olla klikattavissa.

Ominaisuus 2: Pistetaulukko
Kuvaus: Pistetaulukko sivu
Hyväksymistestaus: Pisteiden tulee tallentua tietokantaan ja näkyä pistetaulukko sivulla

Ominaisuus 3: Miinat ja liput
Kuvaus: Pelissä on miinoja, johon painamalla häviää pelin ja lippu, jolla voi merkata miinat
Hyväksymistestaus: Miinaan osuminen lopettaa pelin ja lipun voi asettaa
