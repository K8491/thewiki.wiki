# Vaatimusmäärittely

## Sisällysluettelo

* [Asiakastarina](https://github.com/K8491/thewiki/wiki/Asiakas-tarina)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/K8491/thewiki/wiki/Kayttotapaus)
* [Yleiset toiminnalliset vaatimukset](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-toiminnalliset-vaatimukset-functional-requirements)
* [Yleiset ei-toiminnalliset vaatimukset](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#palveluun-liittyv%C3%A4t-ei-toiminnalliset-vaatimukset-non-functional-requirements)
* [viestiyhteys](https://github.com/K8491/thewiki/wiki/Viesti-yhteys)
* [Palvelu MockUp](https://www.fluidui.com/editor/live/preview/p_fmguTlgkdZhTLoOC5aRrfKttzmVT5Z6M.1487321467588)
* [Tärkeimmät ominaisuudet](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Julkaisun suunnitelma](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#julkaisun-suunnitelma)
* [Palvelun/ohjelmiston arkkitehtuuri](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#palvelunohjelmiston-arkkitehtuuri)
* [Testaus ja laadunvarmistus](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#tunnistetut-riskit-ja-testikohteet)
* [Lähteet](https://github.com/K8491/thewiki/wiki/vaatimusm%C3%A4%C3%A4rittely#dokumentit-standardit-ja-l%C3%A4hteet)

## Johdatus
Opinäytetyön arviointi tyokalun vaatimus määrittely.

### Palvelukuvaus
Opiskelijat valmistuvat, mutta ennen sitä pitää heidän suorittaa vaadittava opinnäytetyö.
tämä työ pitää tarkistaa ja arcioida, sitä varten tarvitaan järjestelmä suunnitella.

### Vaatimusmäärittelytyön tilaaja
Narsu/Karo/paavo??

### Vaatimusmäärittelyn toimittaja
K8491
## Asiakastarina

[Asiakas tarina](https://github.com/K8491/thewiki/wiki/Asiakas-tarina)

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
Opiskelija, tilaaja, ohjaaja1, ohjaaja2, kielikeskus, kela, paha hakkeri.  (alla lisää)

![Sidosryhmat](https://github.com/K8491/thewiki/blob/master/3.PNG)
[1 opiskelija](https://github.com/K8491/thewiki/wiki/Opiskelija1-(profiili))
[2 opiskelija](https://github.com/K8491/thewiki/wiki/Opiskelija2-(profiili))
[3 Opiskelija](https://github.com/K8491/thewiki/wiki/Profiili-3)
[4 (paha)](https://github.com/K8491/thewiki/wiki/Paha-Profiili-(4))
[5 (tilaaja)](https://github.com/K8491/thewiki/wiki/Tilaaja-(profiili-5))
[6 (ohjaaja)](https://github.com/K8491/thewiki/wiki/Profiili-ohjaaja-(6))
[7 (vertainen)](https://github.com/K8491/thewiki/wiki/Profiili-7)
## Sidosryhmäkuva (Stakeholder map)
![qwrertdtfyg](https://github.com/K8491/thewiki/blob/master/1.PNG)
1. Arvioitava(Opiskelija) on insinnöri joten tekninen puoli ei niinkään ole ongelma työkalunkäytössä, opiskelija suhtautuu työkaluun lähinnä neutraalisti
2. Tarkastaja joutuu käyttämään työkalua paljon, jolloin pienemmätkin virheet tai viivästykset alkavat ottaa päähän.
Tarkastaja suhtautuu järjestelmään varauksella ja pienellä agresiolla
3. Tilaajaa ei kiinnosta järjestelmä, hän haluaa vain itse työn / opinnäytetyöstä saatavan hyödyn itselleen
4. Vertainen ei tarvitse tiedostoja järjestelmästä, vaan lähinnä lukee opinnäyteyötä/töitä ja antaa arvioinnin
5. 2 Tarkastaja haluaa että kaikki on OK, (arvioinnit suoritettu ja hyväksytty) ennen kuin hän kuluttaa aikaansa itse työn arviointin, se 2 tarkastajan mielestä tärkeintä järjestelmässä
6. Paha Paha haluaa rikkoa kaiken, syytä ei tarvitse tietää, se tekee sen koska voi. Jos järjestelmässä on mahdollista tehdä ylimääräistä se todennäköisesti koituu ongelmaksi. (Tiedostojen lataus, käyttäjien yhtäaikainen kirjautuminen yms.)
## Asiakaspolku (Customer Journey)

![polku](https://github.com/K8491/thewiki/blob/master/2.PNG)

***

![as](https://github.com/K8491/thewiki/blob/master/4.PNG)
***
![asd](https://github.com/K8491/thewiki/blob/master/huono_seikkailu.png)

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Pohjautuen yleisymmärykseen tietotekniikassa ja käytettävyydessä.
JA JAMK:in ONT prosessin kuvaukseen [JAMK ohjeet](https://intra.jamk.fi/opiskelijat/opinnayte/Sivut/teknologiayksikko_opinnayteohjeet.aspx)
+ [Jamk yleisiä vaatimuksia](http://netisto.fi/jamk-opinnaytetyo/)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Ohjaaja on hyväksynyt raporttisi viimeisen version | Viimeistely | Ohjaaja | 
| GENREQ002 | Saatuasi luvan ohjaajaltasi olet lähettänyt työsi myös kielen tarkistukseen Hämäläisen Raijalle (suomi) tai Kotikosken Tuulalle (englanti). Olet tehnyt kielen tarkistajan  vaatimat korjaukset. Tiivistelmän englanninkielisen version lähetät Kotikosken Tuulalle (työn ollessa suomenkielinen) | Kielen tarkistus | Hämäläinen Raija| 
| GENREQ003 | Toimeksiantaja/työelämän ohjaaja on kirjoittanut ja allekirjoittanut arvion (lomake) työstäsi. Olet toimittanut sen ohjaajallesi. Paperikopiot postilaatikkooni Dynamo 5. krs tai riittävän selvät digitaaliset kopiot meilitse kelpaavat. (esim.älypuhelimen kameralla otetut) | Toimeksiannan arvio | Ohjaaja | 
| GENREQ004 | Olet kirjoittanut ja allekirjoittanut itsearvion (lomake) työstäsi. Olet toimittanut sen ohjaajallesi. Paperikopiot postilaatikkooni Dynamo 5. krs tai riittävän selvät digitaaliset kopiot meilitse kelpaavat. (esim.älypuhelimen kameralla otetut)| Itsearvio | ONT tekijä | 
| GENREQ005 | Tutustu etukäteen kypsyysnäytteen kirjoittamisohjeisiin | Kypsyys näyte | ONT tekijä | 


## Yleiset käyttötapaukset (General Use Cases)
ONT siirtäminen, tarkasteleminen ja arvionti.
![usecase](https://github.com/K8491/thewiki/blob/master/usecase.PNG)

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | ONT linkittäminen järjestelmään | Tekijän oman työn päivittäminen | ONT tekijä | 
| REQ002 | ONT avaaminen linkistä | Työkalun UI | ONT tekijä 
| REQ003 | ONT statuksen päivitys | Tekijän oman työn päivittäminen |ohjaaja
| REQ004 | ONT tulostaminen PDF 10 sekunissa |  |  
| REQ005 | ONT Vertais arviointi netissä | arvionti | Vertainen opiskelija |
| REQ006 | Ohjaajan arviointi työstä nähtävissä arvionnit ikunassa | arvionti | ohjaaja |
| REQ007 | Palvelu prosessien sähköistäminen ei saa olla rajoite arvioinnin toteutuksessa. | Työkalun toimivuus | Suunnittelija |
| REQ008 | Piilotettu version hallinta ONT, asiakas tiedoista | Järjestelmä | Admin |
| REQ009 | Piilotettu version hallinta ONT (backup) | Järjestelmä | Admin |
| REQ010 | ONT voi tarkistaa kevyemmällä plaginointi/virheen tarkistus työkalulla, opiskelijan toimesta ennen todellisia arviointeja. | Järjestelmä | Suunnittelija |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

* Järjestelmän päivitys/kehitystoiminta pitää pystyä nakittamaan tuleville opiskelijoille

* Vertaisarvioinnin mahdollistaminen esimerkiksi slack kanavalla, jossa omaa/toisten ONT voi vertailla ja arvioida, siis jos joku oikeasti jaksaa tehdä niin.

* Palvelu prosessien sähköistäminen ei saa olla rajoite arvioinnin toteutuksessa.

* Hinta pitää olla alle 10000000000b€

* Kieli pitää olla Suomeksi ja Englaniksi.

* Järjesttelmä ei saa kaatua, niin että tiedot tai työt häviää

*  Ylläpito 24 /7


### Suorituskyky? (Performance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Järjestelmä tukee ainakin 1000 yhtäaikaista käyttäjää. | Suorituskyky | Kehitys ja ylläpito | 
| REQ00x |Vaste aika ei saa ylittää 10 sek tietokanna toiminoissa| Suorituskyky |  Kehitys ja ylläpito | 


### Luotettavuus?

Järjesttelmän tiedot (arvioinnit) pitää kuitata raksittamalla.

### Tietoturva?

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Asiakkaan tietoja ei saa levitellä ilman lupaa julkisesti.| Tietoturva | admin | 
| REQ00x | 
Back upit pitää pysyä piilossa. | Tietoturva | admin  | 


### Käytettävyys

Järjestelmän pitää pystyä toimimaan tietokoneella, tabletilla ja älypuhelimella.


## Palvelu MockUp-prototyyppi
[ Mock](https://www.fluidui.com/editor/live/preview/p_fmguTlgkdZhTLoOC5aRrfKttzmVT5Z6M.1487321467588)

## Tärkeimmät tunnistetut ominaisuudet (Features)
Tiedoston avaaminen selaimeen.
ONT:n linkittäminen järjestelmään.
ONT Arviointi.
Prosessin etenemisen tarkkailu.

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/K8491/thewiki/wiki/Ominaisuus) | | |
| [Ominaisuus 2](https://github.com/K8491/thewiki/wiki/ominaisuus-2) | | |
| [Ominaisuus 3](https://github.com/K8491/thewiki/wiki/Ominaisuus-3) | | |


## Julkaisun suunnitelma
Joskus hamasssa tuleivaisuudessa.

# Palvelun/ohjelmiston arkkitehtuuri 
JAMK - IT hightect servers
# Arkkitehtuuriin/teknologiaan liityvät vaatimukset
-
### Ylläpito (Maintenance)
Me ensi vuonna? (ei kait...)

# Testauksen vaatimukset (Testing requirements)
### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| [Testitapaus 1](https://github.com/K8491/thewiki/wiki/Ominaisuus-testitapaus)  | Ominaisuus | Suunnittelu ja toteutus|
| [Testitapaus 2](https://github.com/K8491/thewiki/wiki/Ominaisuus-testitapaus-2)  |  Ominaisuus |   Suunnittelu ja toteutus |
| [Testitapaus 3](https://github.com/K8491/thewiki/wiki/ominaisuus-testitapaus-3)  |  Ominaisuus | Suunnittelu ja toteutus|
| [Testitapaus 4](https://github.com/K8491/thewiki/wiki/Ominaisuus-testitapaus-4)  |  Ominaisuus |   Suunnittelu ja toteutus |
| [Testitapaus 5](https://github.com/K8491/thewiki/wiki/Ominaisuus-testitapahtuma-5)  |   Ominaisuus |  Suunnittelu ja toteutus|


# Tunnistetut riskit ja testikohteet
JAMK on tunnettu oppilaitos ja JAMKilaisissaon paljon opiskelijoita, heistä osa saattaa taipua plaginointiin.
Paha paha saattaa myös DDOS:illa hyökätä palvelun kimppuun jolloin kurmitus saattaa kaataa järjestelmän.


### Dokumentit, standardit ja lähteet


| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
|Id1 | JAMK ELMO  |https://intra.jamk.fi/opiskelijat/opinnayte/Sivut/teknologiayksikko_opinnayteohjeet.aspx| 
|Id2 | Netisto  | http://netisto.fi/jamk-opinnaytetyo/ | 

