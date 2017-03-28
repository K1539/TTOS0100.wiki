## Testitapaus ID : TCID-1

* Testitapauksen suunnittelija: Jere Liikka
* Luontipvm : 29.3.2017

## Päivityshistoria

versio 0.1 - 29.3.2017 - Jere Liikka - testitapaus luotu

## Testitapauksen kuvaus

TCID-1 testissä pyritään testaamaan sitä, miten käyttäjä pääsee kirjautumaan sisälle, ja mitä siinä tapahtuu. Sekä sisäänkirjautumien Labranetin-ulkopuolella.

## Alkutilanne (Pre-state):

Alkutilanne on, että omistat järjestelmään tarvittavat 'oikeat' käyttäjätiedot, ja jotkut väärät tiedot.

## Testiaskeleet (Test Steps)

Askeleet ja odotettuna tuloksena sisäänkirjautuminen.

Kun olet järjestelmän nettisivulla, jos et niin mene
Kirjoita väärät sisäänkirjautumistiedot
Pääsitkö sisään? (Odotus: 'Väärät tiedot syötetty, yritä uudelleen')
Kirjaudu sisään oikeilla tunnuksilla
Pääsitkö sisään? (Odotus: 'Kirjauduttu sisään')
Yritä kirjautua uudestaan sisään, labranetin ulkopuolella (Odotus: 'Kirjauduttu sisään', sekä Odotus: 'Et ole labranetin verkossa sisällä, kaikki ominaisuudet eivät ole käytössäsi)
Kirjaudu ulos
Huomioitava testin aikana

Jos Labranetin ulkopuolella et pääse sisään, ilmoita järjestelmän tekijöille.
Testin lopputilanne (End-State)

Pääsit kirjautumaan sisään labranetin verkossa, sekä labranetin ulkopuolella onnistuneesti.
Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: 7 FAIL: 0