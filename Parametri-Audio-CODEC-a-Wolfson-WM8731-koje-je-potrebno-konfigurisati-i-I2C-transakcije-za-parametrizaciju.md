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

![Image](https://user-images.githubusercontent.com/75122997/213222028-84ae0c6a-fea7-4b08-a831-52f280284447.PNG)

4. _**Audio Signal Path Control** - Digital Audio Path Control i Analogue Audio Path Control_

Podrazumijeva podešavanje ulaznih (Line In, Mic In) i izlaznih linija(Line Out) CODEC-a, kao što su omogućenje/onemogućenje DAC na Line Out - LINEOUT ili omogućenje/onemogućenje ADC na Mic In - MICIN ili na Line In - LLINEIN i RLINEIN itd.

5. _**Headphone amplifier** - podešavanje jačine zvuka slušalica_
 
WM8731 ima stereo izlaz za slušalice dostupan na LHPOUT i RHPOUT. Izlaz je dizajniran posebno za slušalice od 16 ili 32 oma sa maksimalnom efikasnošću i malom potrošnjom energije. Izlaz za slušalice uključuje visokokvalitetno podešavanje nivoa jačine zvuka i   funkciju isključivanja zvuka.

6. **_Aktiviranje DSP and Digital Audio Interface-a_**

Da bi se spriječili problemi u komunikaciji preko digitalnog audio interfejsa, audio interfejs je onemogućen (_tristate_ sa slabim 100k _pulldown_ otpornikom). Jednom kada se isprogramiraju audio interfejs i kontrola odabiranja, on se aktivira postavljanjem bita _ACTIVE_ upisom u odgovarajući registar.

## **I2C transakcije za parametrizaciju CODEC-a**

Da bi se izvršila parametrizacija CODEC-a potrebno je upisati odgovarajuće vrijednosti (željene vrijednosti parametara) u registre koji predstavljaju odgovarajući parametar ili više njih.

Softverska implementacija ovog upisa se može izvesti korišćenjem 3-žičnog (SPI-kompatibilnog) ili 2-žičnog MPU interfejsa. Izbor formata interfejsa se postiže podešavanjem stanja odgovarajućeg pina.  U 3-žičnom režimu, SDIN se koristi za prenos podataka, SCLK se koristi za takt signal, a CSB se koristi za zaključavanje programskih podataka. U 2-žičnom režimu, SDIN se koristi za serijske podatke, a SCLK se koristi za serijski takt. U 2-žičnom režimu, stanje CSB pina omogućava korisniku da izabere jednu od dvije adrese. 

Mi ćemo koristiti 2-žični režim i time izvršiti upis odgovarajućih vrijednosti u registre COCEC-a preko I2C protokola - I**2C transakcije**. 

U slučaju 2-žičnog MPU serijskog interfejsa, WM8731 može da radi samo kao _slave_ uređaj. WM8731 ima jednu od dvije _slave_ adrese koje se biraju podešavanjem stanja pina 15(CSB) kao što je prikazano na slici ispod.

![Image](https://user-images.githubusercontent.com/75122997/213214537-9ecf80b4-f136-4d5c-9b20-bb8e8c5e86a6.PNG)

Prije nego što pređemo na same I2C transakcije, pogledaćemo adrese i kratak opis registara Audio CODEC-a WM8731.

![Image](https://user-images.githubusercontent.com/75122997/213199751-b64224c2-38ac-48cd-b273-856c72f3f23a.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199799-319a82dd-c625-472d-8bf8-07f1c299078b.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199899-fd0b1cee-d582-48d4-b239-c503520352ee.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199932-968bb964-2cb4-42ee-9fff-0add574d80a8.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199967-1841a892-1df8-44ab-b1cd-43cc48ab6df5.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199999-44a3c2d6-364c-45b2-bef6-e9be3d685fd2.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213200038-af8ef9f7-5c86-4eb9-b10f-cf538cd10927.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213200070-71e5f5d2-e3ca-41c9-a23b-220f0d0e3f73.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213200110-c7cc093e-6373-4e75-9d37-a8ac392bec34.PNG)

