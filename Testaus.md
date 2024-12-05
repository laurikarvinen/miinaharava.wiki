### # Testaus-sivu

# Testausstrategia:
Automaattinen Testaus: Käytetään Jest-testejä React-komponenttien testaamiseen.

Manuaalinen Testaus: Pelin pelaaminen ja sen toiminnallisuuden tarkistaminen manuaalisesti.

# Työkalut:

Testauskirjastot: Jest

# Manuaaliset Testitapaukset:

Testitapaus 1: Peliruudukon luominen
Vaihe: Avaa peli ja tarkista, että peliruudukko on näkyvissä.
Odotettu tulos: ruudukko tulee näkyviin.

Testitapaus 2: Miinan klikkaaminen
Vaihe: Klikkaa miinalla varustettua ruutua.
Odotettu tulos: Peli päättyy ja näyttöön tulee "Game Over!" -ilmoitus.

Testitapaus 3: Lipun asettaminen
Vaihe: Klikkaa oikealla asettaaksesi lipun
Odotettu tulos: Lippu tulee klikattuun kohtaan

# Testitulokset:

Testitulos 1: Peliruudukon renderöinti testattu onnistuneesti.
Testitulos 2: Miinan klikkaaminen aiheutti pelin päättymisen.
Testitulos 3: Lippu asettui onnistuneesti