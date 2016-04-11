
## 1.Introduction

### 1.1		Purpose

Point of this document is to give a new user / coder right aspects about the software and how it is planned and built.
Therefore new coder will easily get inside the code and modify it. 
Document is pointed to contractor's coders.

### 1.2		Product and environment
This Scarabeus -product is pointed towards Health care students who need some testing about their knowledge on common drug agents and drug identification and also drug calculation. Software can be used on Windows, Linux and OS X with newest version of the browser (In example: Google Chrome/Mozilla Firefox). Mobile support is also available.


### 1.3 	Overview to document

**Chapter 2:** 

Describes how the software works, how it has been tested, what is the basic user's environment and what
languages has been used. 

**Chapter 3:**

**Chapter 4:**

**Chapter 5:**

**Chapter 6:**

**Chapter 7:**

**Chapter 8:**


## 2.		Software's outline

User's environment in this software is based on login and registration screens and then main screen. User can do some exercises and finally an exam to test their knowledge on the current subject. User can check some old exercises and system will draw some graphical diagram about how the user managed on those exercises.

### 2.1		Software area description

This software is included in Health care students teaching methods.

### 2.2		Hardware environment

This software runs on Heroku appserver and pulls the code files from Github repository. Therefore this app will run basically on any computer with newest browser version. There is not any special libraries used that needs to be installed or anything else.

### 2.3		Software environment

Software has been tested on Windows 10 -system with Google Chrome -browser (Version 49.0.2623.110) and with Mozilla Firefox -browser (Version 45.0.1). All the code files has been written with PHP, SQL, HTML and CSS. 


### 2.4		Boundary conditions

- All the code files are written in english

- Function and variable names have to be descriptive

- Product has to work on computer, tablet and mobile

- User's password must be crypted with some algorithm

- Programming language is not restricted

## 3.		Architecture

(JAMK = Jamk University of Applied Sciences)

This product was produced with PHP -language using Heroku -server and its PostgreSQL database interface. We had to choose this PostgreSQL relation database because we could not use example MySQL -database from JAMK network. 

### 3.1		Design basics
Used Database and Server to run this software can be changed on modification. Our architecture restriction was that we don't have own server and we used free Heroku server which does not allow connection from JAMK network with MySQL -database. 

### 3.2	 	Software architecture, sequence diagram

![](http://student.labranet.jamk.fi/~H9073/ohjelmistoprojekti/sequence_diagram.png)

### 3.3		Tietokanta-arkkitehtuuri



Tässä kohdassa kuvataan tiedostot ja tietokannat, mm. jako tiedostoi-hin ja/tai tietokantoihin, tiedostojen ja tietokantojen väliset liittymät, tiedostojen ja tietokantojen organisointi, käytettävät tietokantaohjel-mistot (jos on), suojaukset, toipuminen, varmistukset, huolto, ylläpito. 
Tiedostoista ja tietokannoista esitetään rakenne (esim. taulut eli relaa-tiokuvaukset, mikäli toteutus tehdään relaatiotietokannalla). Suunnitte-ludokumentissa määrittelydokumentin tietosisältökuvaukset muunne-taan fyysisen tietokannan kuvauksiksi. Esimerkiksi relaatio¬tieto¬kantaa käytettäessä määrittelydokumentin tietosisältökuvauksessa mahdolli-sesti olevat periytymissuhteet ja monta-moneen –yhteydet puretaan. Lisäksi määritellään navigointia varten tarvittavat indeksit. Kuvauksen perusteella pitäisi pystyä kirjoittamaan tietokantaa luotaessa tarvittavat SQL-kielen create table- ja create index -lauseet. 
Tietokantaratkaisusta ja tiedostoista kuvataan:
  * ratkaisun yleiskuva, tietokannat, tiedostot ja niiden väliset liittymät
  * tietokantaa käyttävät muut ohjelmistot tai järjestelmät
  * tietokannan tukiohjelmisto (esim. varmistukset, toipuminen, testaus)
  * tietokannoista ja tiedostoista
  * tietokannan rakenne (luokkakaavio selityksineen)
  * tiedoston tietueiden kenttien ja tietokannan taulujen sarakkeiden kuvaukset:
  * kentän nimi tai tunniste
  * kentän merkitys
  * kentän pituus ja muoto
  * sallitut arvot tyyppi
  * käsittely- tai laskentasäännöt
  * suhteet muihin tietoihin
  * päivityskriteerit ja -tavat
  * tilavaatimukset
  * ylläpitonäkökohdat
  * varmistusnäkökohdat
  * suojausnäkökohdat.
	
### 3.4	Error and exception procedures

Errors encountered during registration and log in are handled by showing the user and error message. These errors are caused by faulty username, password or email during registration or faulty username and password combination when logging in, and for each error a descriptive error message is given to the user.

For other parts of the product, error and exception procedures are relatively simple. For example, if the user tries to go to a page that he/she isn't allowed to: eg. an user not logged in trying to access statistics will be redirected to the log in screen instead.
 
## 4.		MODUULI /LUOKKA/PROSESSI-KUVAUKSET

Tämän luvun lukurakenne suunnitellaan ohjelman arkkitehtuurin mukaiseksi: Jos yksitasoinen jaottelu riittää, käytetään tässä esitettyä tapaa (4.1 Moduuli X, 4.2 Moduuli Y…). Jos ohjelma jakaantuu esi-merkiksi pakkauksiin, joiden sisällä on useita luokkia, kannattaa kulle-kin pakkaukselle tehdä oma kohtansa, jonka alakohdissa kukin luokka kuvataan. Pakkauksen kaikille luokille yhteiset asiat kuvataan luvun alussa, ja jos pakkauksella on rajapinta, myös se kuvataan tässä. Laa-joissa hankkeissa kunkin pakkauksen tai osajärjestelmän sisäisestä ra-kenteesta kirjoitetaan erillinen suunnitteludokumentti.
Jokaisesta moduulista kuvataan sen tehtävä, liittymät muihin osiin, ra-japinta sekä toteutusnäkökohdat. Tekniset yksityiskohdat täytyy selit-tää niin tarkasti, että kuvauksen perusteella pystytään suorittamaan moduulin testaus mustalaatikkotestauksena.

### 4.1 Question class

### 4.1.1 Overview
Module name: Question class
Module type: Class
Description: Generates all the questions in the software using defined templates and data fetched from database. Has seven different question types, and one exam, which consists of questions from all question types.

### 4.1.2 Functions

* Function: makeQuestion
* Parameters and return: Uses database connection. Executes the printQuestion function.
* Functionality: Depending on the question type either fetches data from database and assigns fetched data to variables or generates random, but sensible, variables and calculates the correct answer. Variable generating is used with drug calculations and unit conversions, while data fetching is used with drug identification. Data is assigned to variables defined in a randomly chosen template.
* Precondition: The user must have started doing any of the exercises available in the software.
* Postcondition: Executes the printQuestion function.
* Errors: Unless the database is empty or doesn't exist, no error should be given when executing this function.

* Function: printQuestion
* Parameters and return: Uses generated question. Prints the question and an answer form to the user.
* Functionality: Prints the question using the chosen template and data fetched from database. Iterates through answer choices and generates a radio button for each. Does this for each question.
* Precondition: The user must have started doing any of the exercises available in the software.
* Postcondition: -
* Errors: Unless the database is empty or doesn't exist, no error should be given when executing this function.

* Function: translateSubstance
* Parameters and return: Uses a given substance string as a parameter. Returns substance translated to English.
* Functionality: Defines an array consisting of Finnish substance names (key) and English substance names (value). Uses given parameter as an array key and returns the value found.
* Precondition: The user must have started doing any of the exercises available in the software.
* Postcondition: -
* Errors: No errors should be given. The defined translation array consists only of substance names that can be fetched from the database.

Tässä kuvataan erikseen omassa alakohdassaan jokainen rajapintafunk-tio:
  * Funktion nimi
  * Funktion parametrit ja paluuarvo
  * Toiminta: mitä funktio tekee
  * Esiehdot: kuvataan, mikä ohjelman tilan pitää olla ennen funk-tion kutsua.
  * Jälkiehdot: kuvataan, mikä ohjelman tila on funktion kutsun jäl-keen (mm. sivuvaikutukset).
  * Virhetilanteet: poikkeukset ja muut virhetilanteet, toiminta kun esiehdot eivät kutsuttaessa pidä paikkaansa

### 4.1.4	 	Moduulin toteutus

Tarvittaessa voidaan antaa ohjeita toteutusta varten, esimerkiksi:
  * Ajatuksia moduulin sisäisten tietorakenteiden toteutuksesta.
  * Ajatuksia käytettävistä algoritmeista. 
  * Tiedossa olevat mahdollisesti uudelleenkäytettävät komponen-tit.
  * Mikäli moduuli on monimutkainen, voidaan käyttää pseudokoodia, ak-tiviteettikaavioita yms. Tarvittaessa voidaan tehdä erillinen moduuli-suunnitteludokumentti.

### 4.1.5	 	Virhekäsittely

Kuvataan virheiden ja poikkeusten käsittely moduulitasolla.

## 5.		External components

### 5.1 Bootstrap framework

The only external that the product uses is Bootstrap framework. Bootstrap framework makes it possible to build clean and responsive user interface easier than by doing it ourselves. Bootstrap framework can be downloaded from [getbootstrap.com](http://getbootstrap.com/), the downloaded style files are then placed to whichever directory the rest of the style files are in and the style files are then referenced on in the software code. The user can then simply edit, add or remove any style specifications to make the software look like they want.
	
## 6.	Abandoned decisions

MySQL relation database was firstly thinked as software's own database but restriction with JAMK network was in way.

## 7.	About future

Kerätään matkan varrella mieleen tulleita hyödyllisiä ajatuksia, joita ei tämän projektin puitteissa kuitenkaan suunnitella tarkemmin tai toteu-teta; esimerkiksi ajan puutteen, rahan puutteen, resurssien puutteen tai taitojen ja osaamisen takia.
Jatkokehitysajatukset kannattaa esimerkiksi numeroida, jotta niihin viittaaminen olisi helpompaa myöhemmin. Päiväys ja ehdottajan ni-mi(kirjaimet) auttavat jälkitarkastelussa, varsinkin jos lähde on projek-tin ulkopuolinen, jos vuoden kuluttua projekti saa yllättäen rahoitusta jatkokehitystä varten.
Projektin lopussa tämä luku kerätään projektisuunnitelman loppuun. Jatkokehitysajatukset voi esittää myös omana liitteenään, joka voi tar-vittaessa kulkea muidenkin projektin dokumenttien liitteenä. 