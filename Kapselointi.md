# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet **IP**-protokollaan. Usein puhutaan protokollapinoista (protocol stack). Internet-liikenne perustuu TCP/IP- protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavan vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encapsule).


![TCPIPPino](https://github.com/user-attachments/assets/1e96f865-1f60-4acf-a560-8326cb3c9483)


Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http (hyperText Transfer Protocol)** ja **https (Secure Hypertext Transfer Protocol)**. Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimii kaksi protokollaa **TCP Transmission Control Protocol** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet). Kuljetuskerroksen tiedoista tärkein on porttinumero (port number), joka kertoo pakettia lähettävän ja vastaanottavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datansiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestien lähettämiseen.

Internet-kerros huolehtii reitityksestä IP-isoitteiden verkko-osan perusteella. **ICMP (Internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden asetusten muuttamisen tai muutoksista ilmoittamisen. **PING (Packet Internet Grapher)** Käyttää ICMP-protokollaa. **IGMP (Internet Group Management Protocol)** mahdollistaa ryhmäosoitteiden ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation)** mahdollistaa erilaisten VPN-ratkaisujen (Virtual Private Network) toiminnan.

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)**, joka yksilöi asiakkaan ja palvelimen välisen yhteyden.

Liityntäkerroksen Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen avulla varmistetaan, että vastaanotetut datapakerit ovat ehjiä.


![Kapselointi2](https://github.com/user-attachments/assets/ae803407-b830-43e7-9135-0a3c9fd75f48)


Kuvassa näkyy kapseloinnin periaate. Ethernet-kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti, jonka sisällä taas sovelluksen protokolla, esim http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header)** TCP porttinumeron, IP. IP-osoitteen ja verkkokortin MAC-osoitteen. Terminä kapselointi tarkoittaa sitä, että verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen tai aktiivilaitteen reititys tutkii vain IP-osoitteita jne.

## Porttinumerot ja socketit
Soketti (socket) tarkoittaa sananmukaisesti pistotulppaa. Töpselissä on kaksi nastaa. Samoin tietoliikenneyhteys muodostuu kahden tiedon; IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä porttinumero. Esim. Web-sovellusten http:n porttinumero on 80, SQL serverin 1433, asiakasohjelma, kuten selain käyttää dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen IP-osoitteen ja TCP-porttinumeron `80` perusteella. Samalla se ilmoittaa IP-osoitteensa IP-datagramissa ja sen portin numeron, johon haluaa ladatun sivun TCP-segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat`. Se kertoo, mitä soketteja on käytössä. Palvelimen portit, eli ns. kuuntelevat portit voi selvittää komennolla `netstat -a`.


```shell

  TCP    192.168.253.101:55563  93:https               ESTABLISHED
  TCP    192.168.253.101:55672  a23-218-92-72:https    CLOSE_WAIT
  TCP    192.168.253.101:55674  40.101.1.34:https      ESTABLISHED
  TCP    192.168.253.101:55675  40.101.1.34:https      ESTABLISHED
  TCP    192.168.253.101:55676  13.107.226.53:https    CLOSE_WAIT
  TCP    192.168.253.101:55693  52.167.160.43:https    TIME_WAIT
  TCP    192.168.253.101:55694  a2-21-189-128:https    ESTABLISHED
  TCP    192.168.253.101:55701  cdn-185-199-108-154:https  ESTABLISHED
  TCP    192.168.253.101:55703  cdn-185-199-109-154:https  ESTABLISHED
  TCP    192.168.253.101:55704  cdn-185-199-110-133:https  ESTABLISHED
  TCP    192.168.253.101:55705  mad06s09-in-f138:https  TIME_WAIT
  TCP    192.168.253.101:55706  cdn-185-199-109-154:https  ESTABLISHED
  TCP    192.168.253.101:55707  lb-140-82-112-22-iad:https  ESTABLISHED
  TCP    192.168.253.101:55708  lb-140-82-114-26-iad:https  ESTABLISHED
  TCP    192.168.253.101:55713  13.69.109.131:https    ESTABLISHED
  TCP    [::]:135               a253-01:0              LISTENING
  TCP    [::]:445               a253-01:0              LISTENING
  TCP    [::]:623               a253-01:0              LISTENING
  TCP    [::]:2179              a253-01:0              LISTENING
  TCP    [::]:3389              a253-01:0              LISTENING
  TCP    [::]:7680              a253-01:0              LISTENING
  TCP    [::]:8005              a253-01:0              LISTENING
  TCP    [::]:16992             a253-01:0              LISTENING
  TCP    [::]:47001             a253-01:0              LISTENING

```

Jos tilana on `ESTABLISHED` koneesta on aktiivinen yhteys toiseen laitteeseen `TIME_WAIT`-tila kertoo, että yhteyttä ollaan lopettamassa, mutta odotetaan vielä mahdollisesti puuttuvia paketteja. `CLOSE_WAIT`-tilassa yhteyden aloittaja on ilmoittanut katkaisevansa yhteyden, mutta odottaa toisen pään ilmoittavan myös yhteyden katkaisemisesta `LISTENING` kertoo, että koneessa on palvelinsovellus, joka käyttää porttia ja ottaa vastaan yhteyksiä ulkopuolelta.


![socketit drawio](https://github.com/user-attachments/assets/6ee087e2-989c-4766-a7e0-13bf7775c492)


Työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla (TCP tai UDP) ja porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-osoitteeseen työasemalle vastataan (return socket). Työaseman porttinumerot ovat **dynaamisia**, joka tarkoittaa sitä, että portiksi valitaan joku yli 1024 oleva portti, joka ei ole muussa käytössä sillä hetkellä. Käytännössä numerot ovat Windows-koneissa yli 10 000. Soketit esitetään usein muodossa _IP-osoite_ `:` _porttinumero_.


# Osoitteenkääntöpalvelu
Edellisessä kuvassa työasemat käyttävät intranet-osoitteita, joista ei voi todellisuudessa käydä suoraan internet-liikennettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteeksi ennen reititystä internetiin. IPv4-toteutuksissa tämä tehdään yleensä reitittimeen asennetun NAT-palvelimen (Network Address Translator avulla. Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100kpl julkisia IP-osoitteita, jotka annetaan koneille silloin, kun ne liikennöivät internetiin. Nykyisin kuitenkin käytetään NAPT-palvelua (Network Address and Port Translation), jossa kaikki sisäverkon koneet käyttävät internet-liikenteessä reitittimen julkista IP-osoitetta ja muutettua porttinumeroa. Tästä saatetaan käyttää myös lyhennettä PAT (Port Address Translation). Arkikielessä terminä on yleensä pelkkä NAT.


![socketit NAT välissä drawio](https://github.com/user-attachments/assets/75581353-0186-417c-8ec1-24ec85518370)



Kuvassa NAPT-palvelin luo uudet soketit paluupaketteja varten. Niissä vastaanottajana on Reititin-NAPT-palvelimen julkinen IP-osoite ja jokainen yhteys saa uuden porttinumeron, esim 10 000 eteenpäin. Yhteyksien ylläpito perustuu yksinkertaiseen taulukkoon:

|Alkuperäinen lähettäjä | Alkuperäinen vastaanottaja | Muutettu lähettäjä (dynaaminen) | Muutettu vastaanottaja |
|---|---|---|---|
192.168.253.100 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001 | 135.181.140.230 : 447
192.168.253.150 : 12550 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 | 135.181.140.230 : 447

Taulukossa ei todellisuudessa muuteta vastaanottajan sokettia. Protokolla mahdollistaa kuitenkin myös sen muuttamisen, jolloin lähettäjän IP-osoite ja portit voidaan piilottaa käyttäjiltä. Tätä ominaisuutta ei juurikaan nykyaikana enää käytetä. Tämä on esimerkki ns. dynaamisesta osoitteen käännöstä, jolla mahdollistetaan asiakkaiden (työasemien) käyttäminen yksityisistä (intranet) osoitteista. Tarvittaessa voidaan myös tehdä ns. staattinen osoitteenkääntö, jossa palvelin on sisäverkossa ja käyttää intranet-osoitetta. Staattisesta osoitteenkäännöstä käytetään myös termiä port forwarding.

|Alkuperäinen lähettäjä | Alkuperäinen vastaanottaja | Muutettu lähettäjä | Muutettu vastaanottaja (staattinen) |
|---|---|---|---|
0.0.0.0 : 0 | 83.138.183.2 : 80 | 0.0.0.0 : 0 | 192.168.253.10 : 8080
0.0.0.0 : 0 | 83.138.183.2 : 447 | 0.0.0.0 : 0 | 192.168.253.10 : 447

Edellisessä esimerkissä sisäverkon koneeseen `192.168.253.10` on asennettu web-palvelin, joka käyttää http-porttina TCP-porttia `8080`ja https-porttina vakioporttia `447`. Merkintä `0.0.0.0` tarkoittaa mitä tahansa IP-osoitetta. Samoin portti `0` tarkoittaa mitä tahansa porttia. Merkintä `255.255.255.255` taas tarkoittaa kaikkia IP-osoitteita. Lisäksi on hyvä muistaa, että koko A-luokan osoitesarja `127.0.0.0/8` on tarkoitettu tietokoneen sisäiseen käyttöön, vaikka sitä käytetään vain **looback**-osoitetta `127.0.0.1`

> :warning: Sovellukset, jotka eivät käytä porttinumeroita eivä välttämättä toimi NAPT-järjestelmissä oikein. Esim. **PING** (Packet Internet Gropher) käyttää ICMP-protokollaa, jossa ei ole kuljetuskerrroksen protokollaa lainkaan. Ainoastaan IP-osoitetta voidaan käyttää. Jos NAPT-palvelimessa on vain yksi julkinen IP-osoite, vain ensimmäinen pingaaja saa vastaukset (ICMP Echo Reply).