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

## Johdatus

Tässä wikissä esitellään Jyväskylän ammattikorkeakoulun käyttöön suunniteltu opinnäytetyön arviointisovellus. Vielä tähän päivään asti opinnäytetyöt on arvioitu käsin ja tilaaja, Karo, halusi tämän asian muuttuvan. 

### Palvelukuvaus

Opinnäytetyön arvioinnin sähköistäminen. Haluttiin sovellus, joka korvaisi nykyisen opinnäytetyön arviointiprosessin. Sovelluksen käyttö tulisi olemaan helppoa ja sitä pystyisi käyttämään niin tietokoneella kuin mobiililaitteellakin.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen.

### Vaatimusmäärittelyn toimittaja

Jere Liikka K1539.

## Asiakastarina
  * [Opiskelija](Opiskelija)
  * [Opettaja](Opettaja)

## Asiakasprofiilit

 * [Opiskelija](profiili-1)
 * [Osaava hakkeriopiskelija](Hakkeriopiskelija)
 * [Ohjaaja 1](Ohjaaja-1)
 * [Ohjaaja 2](Ohjaaja-2)
 * [Valvoja](Valvoja)



### Ryhmä/segmentti:

Opiskelija


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)



## Sidosryhmäkuva (Stakeholder map)



![](https://i.imgur.com/1uzp0Xw.png)

## Asiakaspolku (Customer Journey)

Opiskelija saa opinnäytetyön valmiiksi. Valmis työ ladataan opinnäytetyön arviointityökaluun arvioitavaksi. Arvioija kirjautuu sisään palveluun ja huomaa, että jälleen yksi uusi opinnäytetyö on palautettu. Arvoioija avaa, tutkii ja tämän jälkeen arvioi opinnäytetyön. Oppilas saa tiedon arvioidusta opinnäytetyöstä. Oppilas avaa arvioinnin ja näkee, missä on petrattaavaa. Oppilas palauttaa opinnäytetyön uudelleen, jonka jälkeen se arvioidaan uudelleen. Opinnäytetyö on arvioidaan jonka jälkeen prosessi on valmis.

![]()


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Toimii mobiili- / käyttölaitteesta riippumatta, myös yleisimmillä selaimilla. |
| REQ002 | Kielivaihtoehtoina vähintään suomi/englanti/ruotsi. |
| REQ003 | Ylläpito/ päivitystoimenpiteet eivät katkaise palvelun toimintaa. |
| REQ004 | Ylläpito/ päivitystoimenpiteet eivät katkaise palvelun toimintaa. |

## Yleiset käyttötapaukset (General Use Cases)



![]()


## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | 
|:-:|:-:|
| REQ001 | Järjestelmään tulee voida kirjautua optiman/ asion tunnuksilla | 
| REQ002 | Opinnäytetyön onnistuneesta latauksesta tulee kuittaus näytölle | 
| REQ003 | Onnistuneesta arvioinnista tulee näytölle kuittaus | 
| REQ004 | Arvioinnista tulee arvioitavan opiskelijan sähköpostiin ilmoitus | 
| REQ005 | Väärän tunnuksen/ salasanan antajalle 3 tunnin kielto (ip ban) | 
| REQ006 | 15 minuuttia epäaktiivisena oleva käyttäjä kirjataan automaattisesti ulos. | 
| REQ007 | Työn lataaminen on oltava helppoa | 
| REQ008 | Yleinen käyttökokemus on oltava sujuva | 


### Suorituskyky? (Performance)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Kaikki opinnäytetyön ladanneet opiskelijat löydyttävä 4 sekunnissa. | 
| REQ002 | Opinnäytetyön palvelimelle lataaminen saa viedä enintään 10 sekuntia. | 

### Luotettavuus?


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | HTTPS sertifikaatti on oltava | Luotettavuus | Web-koodari | 
| REQ00x | IP-seuranta käytössä | Luotettavuus | Web-koodari | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vain sertifioidut arvioijat voivat nähdä ja arvioida opinnäytetyöt | Tietoturva | Kuka vastaa | 
| REQ002 | Jos käyttäjä on 10 minuuttia tekemättä mitään, hänet kirjataan ulos (8 minuutin kohdalla varoitus) | Tietoturva | Kuka vastaa | 
| REQ003 | Yhteys tulee olla salattu | Tietoturva | Kuka vastaa | 
### Käytettävyys



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi

Linkki mock-uppiin:
https://www.fluidui.com/editor/live/livePreview/cF8xSHNINFB0YTF2Tm51eUo2cG55Mk5TTlQxZkdHNVFBZA==


![]()


## Tärkeimmät tunnistetut ominaisuudet (Features)



| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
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


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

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

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

