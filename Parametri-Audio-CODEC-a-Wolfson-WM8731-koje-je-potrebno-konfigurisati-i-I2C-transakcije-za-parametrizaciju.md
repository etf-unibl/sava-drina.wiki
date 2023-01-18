**Parametri CODEC-a koje je potrebno konfigurisati za potrebe projekta:**

1. _**Sampling Control** - Režim(mode) rada i frekvencija odmjeravanja:_

Audio CODEC WM8731 nudi korisniku mogućnost odmjeravanja ADC-a i DAC-a različitim brzinama pod softverskom kontrolom u **normalnom** i **USB** **režimu**. U normalnom režimu, korisnik kontroliše brzinu odmjeravanja koristeći odgovarajuću MCLK ili _crystal_ frekvenciju i podešavanje registra kontrole brzine uzorkovanja. WM8731 može da podrži brzine uzorkovanja od 8ks/s do 96ks/s.  U USB režimu, korisnik mora da koristi fiksnu MLCK ili _crystal_  frekvenciju od 12MHz da generiše brzinu uzorkovanja od 8ks/s do 96ks/s. Zove se USB režim pošto je uobičajeni takt USB (Universal Serial Bus) na 12MHz i WM8731 se može direktno koristiti u takvim sistemima. 

2. _**Digital Audio Interface Format** - CODEC kao Master/Slave uređaj_, 

WM8731 se može konfigurisati kao **_master_** ili _**slave**_ uređaj. Kao _master_ uređaj, WM8731 kontroliše sekvenciranje podataka i taktova na digitalnom audio interfejsu. Kao _slave_ uređaj, WM8731 odgovara podacima na taktove koje prima preko digitalnog audio interfejsa.

![Image](https://user-images.githubusercontent.com/75122997/213192194-cf67d49f-2ddd-4506-b9bd-cf015a68b318.PNG)

![Image](https://user-images.githubusercontent.com/75122997/213192641-e204ef2a-931f-4f69-925d-6f57fa1e27de.PNG)

 

