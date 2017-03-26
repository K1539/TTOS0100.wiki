# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakasprofiilit]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelun MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdanto

Tässä wikissä esitellään Jyväskylän ammattikorkeakoulun käyttöön suunniteltu opinnäytetyön arviointisovellus. Vielä tähän päivään asti opinnäytetyöt on arvioitu käsin ja tilaaja, Karo, halusi tämän asian muuttuvan. 

### Palvelukuvaus

Opinnäytetyön arvioinnin sähköistäminen. Haluttiin sovellus, joka korvaisi nykyisen opinnäytetyön arviointiprosessin. Sovelluksen käyttö tulisi olemaan helppoa ja sitä pystyisi käyttämään niin tietokoneella kuin mobiililaitteellakin.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Jere Liikka K1539.

## Asiakastarina opiskelijan näkökulmasta

Ossi Opiskelija työstää opinnäytetyötään ja saa sen valmiiksi. Saatuaan opinnäytetyön Ossi lataa työnsä uuteen opinnäytetyön arviointisovellukseen saadakseen arvion työstään, sekä mahdolliset korjauskehotukset. Sovellus lähettää ilmoituksen onnistuneesta opinnäytetyön lataamisesta arvioijille. Ensimmäinen arvioija arvioi Ossin työn ja antaa muutaman korjauskehotuksen. Ossi saa ilmoituksen opinnäytetyön arvioinnista sähköpostiinsa ja käy lukemassa arviointinsa. Ossi korjaa työtään kehotuksien mukaan ja lataa korjatun työn sovellukseen. Opinnäytetyö käy läpi seuraavan arviointiprosessin jossa ensimmäinen, toinen, sekä vertaisarvioija arvioivat työn, jonka jälkeen sovellus laskee arvosanojen keskiarvon. Keskiarvosta lasketaan opinnäytetyön saama arvosana, joka on Ossin työn lopullinen arvosana.


## Asiakasprofiilit

 * [Opiskelija](profiili-1)
 * [Osaava hakkeriopiskelija](Hakkeriopiskelija)
 * [Ohjaaja 1](Ohjaaja-1)
 * [Ohjaaja 2](Ohjaaja-2)
 * [Valvoja](Valvoja)
 * [Vertaisarvioija](Vertaisarvioija)


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)



## Sidosryhmäkuva (Stakeholder map)



![](https://i.imgur.com/1uzp0Xw.png)

## Touchpoint
![](https://github.com/K1539/TTOS0100/blob/master/Touchpoint-opiskelija.png)
## Asiakaspolku (Customer Journey)

Opiskelija saa opinnäytetyön valmiiksi. Valmis työ ladataan opinnäytetyön arviointityökaluun arvioitavaksi. Arvioija kirjautuu sisään palveluun ja huomaa, että jälleen yksi uusi opinnäytetyö on palautettu. Arvoioija avaa, tutkii ja tämän jälkeen arvioi opinnäytetyön. Oppilas saa tiedon arvioidusta opinnäytetyöstä. Oppilas avaa arvioinnin ja näkee, missä on petrattaavaa. Oppilas palauttaa opinnäytetyön uudelleen, jonka jälkeen se arvioidaan uudelleen. Opinnäytetyö on arvioidaan jonka jälkeen prosessi on valmis.

![]()


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ001 | Toimii mobiili- / käyttölaitteesta riippumatta, myös yleisimmillä selaimilla. |
| REQ002 | Kielivaihtoehtoina vähintään suomi/englanti/ruotsi. |
| REQ003 | Ylläpito/ päivitystoimenpiteet eivät katkaise palvelun toimintaa. |
| REQ004 | Ylläpito/ päivitystoimenpiteet eivät katkaise palvelun toimintaa. |

## Yleiset käyttötapaukset (General Use Cases)



![]()


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ005 | Järjestelmään tulee voida kirjautua optiman/ asion tunnuksilla | 
| REQ006 | Opinnäytetyön onnistuneesta latauksesta tulee kuittaus näytölle | 
| REQ007 | Onnistuneesta arvioinnista tulee näytölle kuittaus | 
| REQ008 | Arvioinnista tulee arvioitavan opiskelijan sähköpostiin ilmoitus | 
| REQ009 | Väärän tunnuksen/ salasanan antajalle 3 tunnin kielto (ip ban) | 
| REQ010 | 15 minuuttia epäaktiivisena oleva käyttäjä kirjataan automaattisesti ulos. | 
| REQ011 | Työn lataaminen on oltava helppoa | 
| REQ012 | Yleinen käyttökokemus on oltava sujuva | 
| REQ013 | Virheen ilmaantuessa näytölle on tultava virheilmoitus (esim. jos OPN lataus epäonnistuu)|
| REQ014 | Opinnäytetön lataamisesta ilmoitus arvioijalle |


### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ015 | Kaikki opinnäytetyön ladanneet opiskelijat löydyttävä 4 sekunnissa. | 
| REQ016 | Opinnäytetyön palvelimelle lataaminen saa viedä enintään 10 sekuntia. | 

### Luotettavuus?


| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ017 | HTTPS sertifikaatti on oltava | | 
| REQ018 | IP-seuranta käytössä | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ019 | Vain sertifioidut arvioijat voivat nähdä ja arvioida opinnäytetyöt | 
| REQ020 | Jos käyttäjä on 10 minuuttia tekemättä mitään, hänet kirjataan ulos (8 minuutin kohdalla varoitus) | 
| REQ021 | Yhteys tulee olla salattu | 

### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|
| REQ022 | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ023 | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ024 | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ025 | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ026 | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi

Linkki mock-uppiin:
https://www.fluidui.com/editor/live/livePreview/cF8xSHNINFB0YTF2Tm51eUo2cG55Mk5TTlQxZkdHNVFBZA==


![]()


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Opinnäytetyön lataamisesta ilmoitus arvioijalle](Ilmoitus-arvioijalle) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

!tähän kuva!
![]()


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet




*Lähteet*

TODO 

