## XXXXXX-software requirements specification

Document version 0.1.

### Material classification

Secret/public(?)

### Permissions

Document owners, individuals given permission to use the document

## Table of contents

* [1 Preface](requirements-specification#1-preface)

 * [1.1 Description](requirements-specification#11-description)

 * [1.2 Client](requirements-specification#12-client)

 * [1.3 Deliverer](requirements-specification#13-deliverer)

 * [1.4 Schedule](requirements-specification#14-schedule)

* [2 Service and customers](requirements-specification#2-service-and-customers)

 * [2.1 Stakeholders](requirements-specification#21-stakeholders)

 * [2.2 Stakeholder map](requirements-specification#22-stakeholder-map)

 * [2.3 General Customer Journey](requirements-specification#23-general-customer-journey)

 * [2.4 Customer Profiles](requirements-specification#24-customer-profiles)

 * [2.5 Customer Journey Maps](requirements-specification#25-customer-journey-maps)

 * [2.6 Service Domain areas](requirements-specification#26-service-domain-areas)

* [3 Features](requirements-specification#3-features)

 * [3.1 Feature 1](requirements-specification#31-feature-1)

 * [3.2 Feature 2](requirements-specification#32-feature-2)

 * [3.3 Feature 3](requirements-specification#33-feature-3)

 * [3.4 Feature 4](requirements-specification#34-feature-4)

 * [3.5 Feature 5](requirements-specification#35-feature-5)

 * [3.6 Feature 6](requirements-specification#36-feature-6)

* [4 Use cases](requirements-specification#4-use-cases)

 * [4.1 Most important use cases as image](requirements-specification#41-most-important-use-cases-as-image)

 * [4.2 Use case 1](requirements-specification#42-use-case-1)

 * [4.3 Use case 2](requirements-specification#43-use-case-2)

 * [4.4 Use case 3](requirements-specification#44-use-case-3)

 * [4.5 Use case 4](requirements-specification#45-use-case-4)

* [5 Risks & requirements](requirements-specification#5-risks--requirements)

 * [5.1 Risk management plan](requirements-specification#51-risk-management-plan)

 * [5.2 Functional Requirements](requirements-specification#52-functional-requirements)

 * [5.3 Identified Functional Requirements](requirements-specification#53-identified-functional-requirements)

 * [5.4 Identified Non-Functional Requirements](requirements-specification#54-identified-non-functional-requirements)

 * [5.5 Usability](requirements-specification#55-usability)

* [6 User interface prototype](requirements-specification#6-user-interface-prototype)

 * [6.1 Prototype introduction](requirements-specification#61-prototype-introduction)

 * [6.2 Service/software architecture](requirements-specification#62-servicesoftware-architecture)

 * [6.3 Class proposal](requirements-specification#63-class-proposal)

 * [6.4 Class Diagram](requirements-specification#64-class-diagram)

 * [6.5 Sequence Diagram](requirements-specification#65-sequence-diagram)

 * [6.6 Deployment diagram](requirements-specification#66-deployment-diagram)

* [7 Pre-testing plan based on risks](requirements-specification#7-pre-testing-plan-based-on-risks)

 * [7.1 Identified risks and test targets](requirements-specification#71-identified-risks-and-test-targets)

* [8 Publication plan and prioritization](requirements-specification#8-publication-plan-and-prioritization)

 * [8.1 Prioritization](requirements-specification#81-prioritization)

## 1 Preface

  * Mikä on tämän dokumentin tehtävä? 
  * Mihin se liittyy ? 
  * Tärkeätä tietää
  * Oleellista lukijalle ?

### 1.1 Description

Asiakas haluaa että pelissä olisi sekä lääkkeiden tunnistus että lääkelaskut. Peliä pitäisi pystyä käyttämään niin yleiseen opiskeluun kuin esimerkiksi tenttiin lukemiseen. Pelissä voisi siis olla esim vaikka harjoitustentti mahdollisuus. Asiakkaat myös toivoivat että sovelluksessa olisi tiettyjä oppimistavoitteita esim pistemäärien hankkimis muodossa.
Lisäksi asiakas haluaa että ohjelmassa on mukana mm. vaikuttavan aineen etsiminen etiketistä. Kun pelaaja löytää vaikuttavan aineen sovellus ehdottaa hänelle saman vaikuttavan aineen muita lääkkeitä. Pelaaja myös pystyisi tarkastelemaan muiden samaa vaikuttavaa ainetta sisältävien lääkkeiden vaikuttavia aineita.  Etiketistä pelaajan pitäisi löytää vain vaikuttavan aineen nimi ja vahvuus plus lisänä voisi olla vaikuttavan aineen vaikutus.
Muita ideoita toiminnallisuuteen olisi esim. jokaiselle omat tilit joille voisi kerryttää pisteitä tms.

### 1.2 Client

  * Tilaajat: Niilo Kuokkanen, Eila Joku
  * Jos tiedot on projektisuunnitelmassa, niin linkit tänne!

### 1.3 Deliverer

  * Kuka on toimittaja, yhteistiedot ?
  * Jos tiedot on projektisuunnitelmassa, niin linkit tänne!

### 1.4 Schedule

  * Mitä alustavasti tullaan tekemään ja milloin ?
  * Kannattaa viedä osaksi projektisuunnitelmaa ?

| Etappi | Alkaa | Loppuu | | | 
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Profiiliasiakastapaamiset | 1.2.2017 | 12.2.2017 |  | P3 |
| Sidosryhmä tapaaminen | 13.2.2017 | |  | P4 |
| Esi-katselmointi | 25.2.2017 | |  | P1 |
| Vaatimusmäärittely luovutetaan | 28.2.2017 | 12.2.2017 |  | P1 |

## 2 Service and customers

### 2.1 Stakeholders

https://en.wikipedia.org/wiki/Stakeholder_analysis

Kuka on kiinnostunut tuotteesta tai kenellä on sanansa sanottavana liittyen tuotteen kehittämiseen ?

  * Mungo consulting Oy, Palvelun tarjoaja
  * RahoittajaA, yrityksen osakas, Bankoman Oy, osakkeen omistaja 55 %
  * RahoittajaB, Yrityksen osakas, Mauri Bosse, omistaa 5 %
  * TuotantotiimiA, em. yrityksen työntekijät, Kalle, Kille, Pelle ja Pöppö
  * SuurAsiakasA, NordMan Oy, yritysasiakas
  * SuurAsiakasB, Bill Cates Ikkunatehdas, yritysasiakas
  * AsiakasRyhmäX, eläkeläiset
  * AsiakasRyhmäZ, maastamuuttajat
  * Bad Man, kiusantekijä
  * Snake Consulting Oy, kilpailija
 
### 2.2 Stakeholder map

![](https://www.lucidchart.com/publicSegments/view/afbaa205-0924-40f8-a0a1-96e281aafcf5/image.png)

  * [Mikä ihmeen sidosryhmä?](https://fi.wikipedia.org/wiki/Sidosryhm%C3%A4)


### 2.3 General Customer Journey

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

Käydään läpi asiakaspolku, jossa käytetään nimettyjä sidosryhmien edustajia


  *  [Mikä ihmeen palvelupolku](https://www.google.fi/search?q=palvelupolku&espv=2&biw=1626&bih=843&site=webhp&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjU3Kn22pnKAhWDWywKHWrDB-wQsAQIHA)

### 2.4 Customer Profiles

  * Asiakas 1, Mauno Mainio, 67, eläkeläinen, Vierumäki, kotosin Pohjois-Savosta (Matematiikan opettaja)
  * Asiakas 2, Riku Rikas, 30, IT Yrittäjä, asuinpaikka tuntematon, kotoisin nomands land 
  * Asiakas 3, Siiri Koikkalainen 99, suurmummo, Hankasalmi, (Sokea)
  * Asiakas 4, John Rambu, 55, tuntematon, Helsinki, (Bad Man)
  * Asiakas 5, 
  * Asiakas 6

### 2.5 Customer Journey Maps

  * Tarkennetaan kuvausta  ?

### 2.6 Service Domain areas

**Millaisiin osa-alueiseiin voidaan ohjelmisto/palvelu voidaan jakaa ja onko olemassa erilaisia tuoteversioita eri ympäristöihin, mitä?**


Asiakas haluaa että peli toimisi mahdollisimman monessa ympäristössä, mutta mieluiten vähimmillään selaimella. Myös mobiili liittymä olisi tärkeä.  Asiakas myös antoi melko vapaat kädet projektiryhmälle toteuttaa työ parhaaksi näkemilleen selaimille.

ohjelmiston osa-alueita/lohkoja?

  * Hallintapaneeli ?
  * Tietokanta-palvelut ?
  * Käyttöliittymät ?
  * Autentikointi ?
  * Laskutus ?

## 3 Features

  * Kirjataan tärkeimmät ominaisuudet
  * Mitä ovat oleelliset ominaiduudet ?
  * [Tsekkaa MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

### 3.1 Feature 1

  * Pystytään tarkastelemaan lääkkeiden tietoja tietokannasta
  * Tietokanta ja siihen helposti käsiksi pääsy
  * UI-Näkymä ?
  * Testauksessa huomioitavaa

### 3.2 Feature 2

  * Lääkkeen tunnistus
  * Pelkkä muoto ei riitä -> muoto voi muuttua ja olla samankaltainen eri lääkkeillä. Antotapa osana tunnistusta, lääkeainekohtainen annostelutapa ei muutu
  * UI-Näkymä ?
  * Testauksessa huomioitavaa

### 3.3 Feature 3

  * Tietokanta
  * Suomalaisessa tietokannassa kaikki Suomen markkinoille sallitut lääkkee. 
Kanadalaisessa laajempi tieto -> ei takeita kaikista tiedoista.
Harvinaisimmat lääkkeet pois
  * UI-Näkymä ?
  * Prototyyppi näkymä?
  * Testauksessa huomioitavaa

### 3.4 Feature 4

  * Lääkkeiden luokittelua
  * Särkylääkkeet, antibiootit, reumalääkkeet, sydänsairauslääkkeet jne. Yleisimmin käytetyt lääkkeet.
Infuusiolääkkeet pois -> ehkä myöhemmin nämä. Suomen lääkekulutuksen mukaan
  * UI-Näkymä ?
  * Prototyyppi näkymä?
  * Testauksessa huomioitavaa

### 3.5 Feature 5

  * Opiskelutapa
  * Tenttiin valmistautuminen, yleinen opiskelu (harjoitustentti?), lääkelaskut, sovelluksessa oppimistavoitteita. Oppimisen näkökulmasta lääkeaineen tunnistaminen ja lääkelaskut yhtä tärkeitä, mutta Tunnistaminen kuitenkin ensin (Lääkeaine, vahvuus, annoskoko, kuinka usein annoksia, sivuoireita).
  * UI-Näkymä ?
  * Prototyyppi näkymä?
  * Testauksessa huomioitavaa

### 3.6 Feature 6

  * Rajaus opintojakson aiheen mukaan
  * Mahdollisuus laajentaa aihealuetta käyttäjän kokemuksen mukaan.
Opettajalle managerointioikeus?
  * UI-Näkymä ?
  * Prototyyppi näkymä?
  * Testauksessa huomioitavaa

### 3.7 Feature 7

  * Sovellukseen rekisteröinti (käyttäjätilit).
  * Opettajille mahdollisuus tarkastella opiskelijoiden käyttäjätilejä
Opettajalle managerointioikeus?
  * UI-Näkymä ?
  * Prototyyppi näkymä?
  * Testauksessa huomioitavaa

## 4 Use cases

### 4.1 Most important use cases as image

![](https://www.lucidchart.com/publicSegments/view/6994e113-aa9d-4eeb-ab5d-edc605b604ef/image.png)

### 4.2 Use case 1

   * [Rekisteröityminen](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### 4.3 Use case 2

   * [Salasanan vaihto](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### 4.4 Use case 3

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### 4.5 Use case 4

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## 5 Risks & requirements

### 5.1 Risk management plan

   * [Risk management plan](https://github.com/jannehakala/catastrophic_games/wiki/risk-management-plan)

### 5.2 Functional Requirements

  * Tässä osiossa voidaan nostaa esiin huomioitavia tärkeitä vaatimuksia, jotka on hyvä pitää mielessä!

| Requirement ID | Description | Type | Responsibility | Severity | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|FR001| The service must work on as many browsers as possible | Technical | Everyone | P1 |
|FR002| Mobile support | Technical | Everyone | P1 |
|FR003| | | | |

* P1 = The most severe, P3 = Essential, P5 = Trivial, implement if enough time and is really needed

### 5.3 Identified Functional Requirements

| Requirement ID | Description | Type | Responsibility | Severity | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|IFR001| The user can register to the service | Functional | Everyone | P1 |
|IFR002| The user can change their account password if needed | Functional |  Everyone | P3 |
|IFR003| | | | |

* P1 = The most severe, P3 = Essential, P5 = Trivial, implement if enough time and is really needed

### 5.4 Identified Non-Functional Requirements

  * [Esimerkkejä tietoturvavaatimuksista](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Palvelun pitää skaalatua hetkellisesti 1000 käyttäjälle | Skaalautuvuus | "ASAP"-tuotantotiimi | P1 |
|VAL0202| Palvelun saatavuus on oltava 99.1 % | Stabiilisuus |  "ASAP"-tuotantotiimi | P5 |
|VAL0203| Käyttäjän tiedot on salattavat | Tietoturva |  "ASAP"-tuotantotiimi | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

### 5.5 Usability

  * Mitä on otettava huomioon ?
  * Asiakkaan toiveet ?
  * Teknologiset osa-alueet/asiat, jotka vaikuttavat käytettävyyteen?

## 6 User interface prototype


### 6.1 Prototype introduction

   * Linkit prototyyppi ympäristöön
   * Tarvittavat tiedot prototyypin tarkasteluun


### 6.2 Service/software architecture

  * Tämä osio voidaan sisällyttää osaksi teknistä suunnittelua. 
  * Vaatimusmäärittelyssä voi kuitenkin olla  hyvä tarvittaessa kuvata yleistä totetutusta ja siihen liittyviä ongelmakohtia
  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Esimerkki elävästä elämästä](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### 6.3 Class proposal

  * Yleensä osa tarkempaa suunnittelua
  * Voidaan viitata linkeillä...

  * Tunnistetut luokkaehdokkaat

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### 6.4 Class Diagram

  * Ainoastaan karkea kuvaus tarpeen ?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### 6.5 Sequence Diagram

  * Sekvenssikuvalla on aika kätevä esittää muutakin

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### 6.6 Deployment diagram

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## 7 Pre-testing plan based on risks

### 7.1 Identified risks and test targets

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve


## 8 Publication plan and prioritization

Julkaisujärjestys ei aina ole lineaarinen. [Ks. Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Joskus se saattaa tuntua siltä: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)

Toiminnallisuudet ja toteuttamisjärjestys

  * Ominaisuus 1 - Maaliskuu 2019
  * Ominaisuus 3 - Huhtikuu 2019
  * Ominaisuus 5 - Toukokuu 2019
  * Ominaisuus 2 - Syyskuu 2019

### 8.1 Prioritization

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali