 Opis pinova Audio CODEC-a Wolfson WM8731 (biće pominjani u nastavku teksta):

![Image](https://user-images.githubusercontent.com/75122997/213214401-9fab7294-ef30-4c50-a8c4-139399136497.PNG)

## **Parametri CODEC-a koje je potrebno konfigurisati za potrebe projekta:**

1. _**Sampling Control** - Režim(mode) rada i frekvencija odmjeravanja:_

Audio CODEC WM8731 nudi korisniku mogućnost odmjeravanja ADC-a i DAC-a različitim brzinama pod softverskom kontrolom u **normalnom** i **USB** **režimu**. U normalnom režimu, korisnik kontroliše brzinu odmjeravanja koristeći odgovarajuću MCLK ili _crystal_ frekvenciju i podešavanje registra kontrole brzine uzorkovanja. WM8731 može da podrži brzine uzorkovanja od 8ks/s do 96ks/s.  U USB režimu, korisnik mora da koristi fiksnu MLCK ili _crystal_  frekvenciju od 12MHz da generiše brzinu uzorkovanja od 8ks/s do 96ks/s. Zove se USB režim pošto je uobičajeni takt USB (Universal Serial Bus) na 12MHz i WM8731 se može direktno koristiti u takvim sistemima. 

2. _**Digital Audio Interface Format** - Master/Slave uređaj, Digital Audio Interface Mode, broj bita ulaznih audio podataka_ 

WM8731 se može konfigurisati kao **_master_** ili _**slave**_ uređaj. Kao _master_ uređaj, WM8731 kontroliše sekvenciranje podataka i taktova na digitalnom audio interfejsu. Kao _slave_ uređaj, WM8731 odgovara podacima na taktove koje prima preko digitalnog audio interfejsa.

![Image](https://user-images.githubusercontent.com/75122997/213192194-cf67d49f-2ddd-4506-b9bd-cf015a68b318.PNG)

![Image](https://user-images.githubusercontent.com/75122997/213192641-e204ef2a-931f-4f69-925d-6f57fa1e27de.PNG)

WM8731 može da radi u jednom od 4 ponuđena režima audio interfejsa (Digital Audio Interface Mode). To su:  
• **_Right justified_** - režim u kojem je LSB dostupan na rastućoj ivici BCLK-a koji prethodi DACLRC ili ADCLRC tranziciji, ali se MSB i dalje prenosi prvi.

![Image](https://user-images.githubusercontent.com/75122997/213215287-b18439be-8a56-4c0d-94d9-07ad1ca8ac93.PNG)

• **_Left justified_** - režim u kojem je MSB dostupan na prvoj rastućoj ivici BCLK-a nakon ADCLR ili DACLRC tranzicije.

![Image](https://user-images.githubusercontent.com/75122997/213215223-394bcbfc-391b-401a-83da-3c5069b9260b.PNG)
 
• **_I2S_** - režim u kojem je MSB dostupan na 2. rastućoj ivici BCLK-a nakon DACLRC ili ADCLRC tranzicije.

![Image](https://user-images.githubusercontent.com/75122997/213215256-82096768-cf13-4faf-a6f2-854e0cf7a0ab.PNG)

• **_DSP_** - u ovom režimu MSB lijevog kanala je dostupan na 1. ili 2. rastućoj ivici BCLK-a (koja se može izabrati pomoću LRP-a) nakon rastuće ivice LRC-a. Podaci desnog kanala odmah slijede podatke lijevog kanala. U zavisnosti od dužine riječi, BCLK frekvencije i brzine uzorkovanja, može biti neiskorišćenih BCLK ciklusa između LSB podataka desnog kanala i sledećeg uzorka.

![Image](https://user-images.githubusercontent.com/75122997/213215324-183e1e0e-72a4-4389-9482-d6893865a166.PNG)

Sva četiri ova režima su _MSB first_ i rade sa podacima od 16 do 32 bita.

**_Napomena_**: Imati na umu da 32-bitni podaci nisu podržani u pravom poravnatom režimu.

_**Broj bita ulaznih audio podataka**_ je takođe konfigurabilan i može biti: 16, 20, 24 ili 32 bita.

3. **_Power Down Modes_**

WM8731 sadrži režime očuvanja energije u kojima se različiti blokovi kola mogu bezbjedno isključiti kako bi se sačuvala energija. Ovo se softverski programira kao što je prikazano u tabeli ispod:


 

