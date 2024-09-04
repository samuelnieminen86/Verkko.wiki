# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan, osoitteet IP-protokollaan. USein puhutaan protokollapinoista (protocol stack). Internet-liikenne perustuu TCP/IP- protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavan vain niille kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien toimintaa on kuvata niitä sisäkkäisinä kapseleina (encapsule).


![TCPIPPino](https://github.com/user-attachments/assets/1e96f865-1f60-4acf-a560-8326cb3c9483)


Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerros on ns. sovelluskerros, jossa toimivat palvelinohjelmistojen protokollat, kuten web:n **http (hyperText Transfer Protocol)** ja **https (Secure Hypertext Transfer Protocol)**. Tukihenkilö ei joudu ottamaan kantaa näiden protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä. Kuljetuskerroksella toimii kaksi protokollaa **TCP Transmission Control Protocol** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä on pilkkoa asiakkaa ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet).

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datansiirto-operaatioiden suorittamiseen. UDP taas on suunniteltu lyhyiden viestien lähettämiseen.