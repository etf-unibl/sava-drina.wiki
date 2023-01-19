 Opis pinova Audio CODEC-a Wolfson WM8731 (biće pominjani u nastavku teksta):

![Image](https://user-images.githubusercontent.com/75122997/213214401-9fab7294-ef30-4c50-a8c4-139399136497.PNG)

## **Parametri CODEC-a koje je potrebno konfigurisati za potrebe projekta**

_**1. Sampling Control** - Režim(mode) rada i frekvencija odmjeravanja:_

Audio CODEC WM8731 nudi korisniku mogućnost odmjeravanja ADC-a i DAC-a različitim brzinama pod softverskom kontrolom u **normalnom** i **USB** **režimu**. U normalnom režimu, korisnik kontroliše brzinu odmjeravanja koristeći odgovarajuću MCLK ili _crystal_ frekvenciju i podešavanje registra kontrole brzine uzorkovanja. WM8731 može da podrži brzine uzorkovanja od 8ks/s do 96ks/s.  U USB režimu, korisnik mora da koristi fiksnu MLCK ili _crystal_  frekvenciju od 12MHz da generiše brzinu uzorkovanja od 8ks/s do 96ks/s. Zove se USB režim pošto je uobičajeni takt USB (Universal Serial Bus) na 12MHz i WM8731 se može direktno koristiti u takvim sistemima. 

_**2. Digital Audio Interface Format** - Master/Slave uređaj, Digital Audio Interface Mode, broj bita ulaznih audio podataka_ 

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

_**Broj bita ulaznih audio podataka**_ je takođe konfigurabilan i može biti: **16**, **20**, **24** ili **32** bita.

**_3. Power Down Modes_**

WM8731 sadrži režime očuvanja energije u kojima se različiti blokovi kola mogu bezbjedno isključiti kako bi se sačuvala energija. Ovo se softverski programira kao što je prikazano u tabeli ispod:

![Image](https://user-images.githubusercontent.com/75122997/213222028-84ae0c6a-fea7-4b08-a831-52f280284447.PNG)

_**4. Audio Signal Path Control** - Digital Audio Path Control i Analogue Audio Path Control_

Podrazumijeva podešavanje ulaznih (Line In, Mic In) i izlaznih linija(Line Out) CODEC-a, kao što su omogućenje/onemogućenje DAC na Line Out - LINEOUT ili omogućenje/onemogućenje ADC na Mic In - MICIN ili na Line In - LLINEIN i RLINEIN itd.

_**5. Headphone amplifier** - podešavanje jačine zvuka slušalica_
 
WM8731 ima stereo izlaz za slušalice dostupan na LHPOUT i RHPOUT. Izlaz je dizajniran posebno za slušalice od 16 ili 32 oma sa maksimalnom efikasnošću i malom potrošnjom energije. Izlaz za slušalice uključuje visokokvalitetno podešavanje nivoa jačine zvuka i   funkciju isključivanja zvuka.

**_6. Aktiviranje DSP and Digital Audio Interface-a_**

Da bi se spriječili problemi u komunikaciji preko digitalnog audio interfejsa, audio interfejs je onemogućen (_tristate_ sa slabim 100k _pulldown_ otpornikom). Jednom kada se isprogramiraju audio interfejs i kontrola odabiranja, on se aktivira postavljanjem bita _ACTIVE_ upisom u odgovarajući registar.

## **I2C transakcije za parametrizaciju CODEC-a**

Da bi se izvršila parametrizacija CODEC-a potrebno je upisati odgovarajuće vrijednosti (željene vrijednosti parametara) u registre koji predstavljaju odgovarajući parametar ili više njih.

Softverska implementacija ovog upisa se može izvesti korišćenjem 3-žičnog (SPI-kompatibilnog) ili 2-žičnog MPU interfejsa. Izbor formata interfejsa se postiže podešavanjem stanja odgovarajućeg pina.  U 3-žičnom režimu, SDIN se koristi za prenos podataka, SCLK se koristi za takt signal, a CSB se koristi za zaključavanje programskih podataka. U 2-žičnom režimu, SDIN se koristi za serijske podatke, a SCLK se koristi za serijski takt. U 2-žičnom režimu, stanje CSB pina omogućava korisniku da izabere jednu od dvije adrese. 

Mi ćemo koristiti 2-žični režim i time izvršiti upis odgovarajućih vrijednosti u registre COCEC-a preko I2C protokola - I**2C transakcije**. 

U slučaju 2-žičnog MPU serijskog interfejsa, WM8731 može da radi samo kao _slave_ uređaj. WM8731 ima jednu od dvije _slave_ adrese koje se biraju podešavanjem stanja pina 15(CSB) kao što je prikazano na slici ispod.

![Image](https://user-images.githubusercontent.com/75122997/213214537-9ecf80b4-f136-4d5c-9b20-bb8e8c5e86a6.PNG)

Da bi kontrolisao WM8731 na 2-žičnoj magistrali, glavni (_master_) kontrolni uređaj(u našem slučaju _FPGA_) mora da započne prenos podataka uspostavljanjem _start condition_-a, definisanog tranzicijom sa visokog na niski logički nivo na SDIN-u, dok SCLK ostaje visok. Ovo ukazuje da će uslijediti prenos adrese, a zatim i podataka. Svi periferni uređaji na 2-žičnoj magistrali reaguju na _start condition_ i pomijeraju se u sledećih osam bita (7-bitna adresa + R/W bit). Šalje se prvo MSB. 7-bitna adresa se sastoji od 6-bitne osnovne adrese + jednog programabilnog bita za izbor jedne od dvije dostupne adrese za ovaj uređaj (kao što je prikazano u tabeli na prethodnoj slici). Ako je primljena tačna adresa i R/W bit je '0', što ukazuje na upis, onda će WM8731 odgovoriti tako što će povući SDIN na nizak nivo na sledećem taktu impulsu(ACK). WM8731 je uređaj samo za pisanje i reagovaće samo na R/w bit koji ukazuje na   upisivanje. Ako adresa nije prepoznata, uređaj će se vratiti u stanje mirovanja i sačekati novi startni uslov i važeću adresu.

Jednom kada WM8731 potvrdi tačnu adresu, kontroler će poslati osam bita podataka (biti B15-B8). WM8731 će tada potvrditi poslate podatke tako što će povući SDIN na nizak nivo za jedan takt impuls. Kontroler će zatim poslati preostalih osam bita podataka (biti B7-B0) i WM8731 će zatim ponovo potvrditi postavljanjem SDIN na nizak nivo. _Stop condition_ je definisan kada postoji tranzicija sa niskog na visok nivo na SDIN-u dok je SCLK visok. Ako se u bilo kojem trenutku prenosa podataka detektuje _start condition_ ili _stop condition_ koji nije u nizu, tada će uređaj preći u stanje mirovanja (_idle_). Nakon što primi kompletnu adresu i niz podataka, WM8731 se vraća u stanje mirovanja i čeka drugi uslov za početak. Svako upisivanje u registar zahtijeva kompletan niz: _start condition_, adresa uređaja i R/W bit nakon čega sledi 16 bita - adresa registra i biti podataka.

Prije nego što pređemo na same I2C transakcije, pogledaćemo adrese i kratak opis registara Audio CODEC-a WM8731 date na sljedećim slikama.

![Image](https://user-images.githubusercontent.com/75122997/213199751-b64224c2-38ac-48cd-b273-856c72f3f23a.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199799-319a82dd-c625-472d-8bf8-07f1c299078b.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199899-fd0b1cee-d582-48d4-b239-c503520352ee.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199932-968bb964-2cb4-42ee-9fff-0add574d80a8.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199967-1841a892-1df8-44ab-b1cd-43cc48ab6df5.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213199999-44a3c2d6-364c-45b2-bef6-e9be3d685fd2.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213200038-af8ef9f7-5c86-4eb9-b10f-cf538cd10927.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213200070-71e5f5d2-e3ca-41c9-a23b-220f0d0e3f73.PNG)


![Image](https://user-images.githubusercontent.com/75122997/213200110-c7cc093e-6373-4e75-9d37-a8ac392bec34.PNG)


U nastavku slijedi niz I2C transakcija kojima smo izvršili konfigurisanje nekih osnovnih parametara CODEC-a u VHDL jeziku, pri čemu je ulogu _master_ uređaja imala FPGA komponenta, a _slave_ uređaj je, naravno, Audio CODEC WM8731.

Neke od I2C transakcija (izdvojen kod upisa odgovarajućih vrijednosti parametara u registre sa odgovarajućom adresom) za parametrizaciju CODEC-a su:

`WM_i2c_data(15 downto 9) <= "0001000";
        WM_i2c_data(8 downto 0) <= "000001101";`

Prethodna transakcija definiše upis vrijednosti "000001101" u registar Audio Codec-a čija je adresa "0001000" (_Sampling Control_ registar). Na ovaj način smo definisali da je režim rada _USB mode_(bit USB/NORMAL = '1'), frekvencija odmjeravanja (i za ADC i za DAC) je 8kHz - frekvencija govornog signala (biti SR[3:0] = "0011"), bit BOSR = '0' => _Base Over-Sampling Rate_ = 250fs.

`WM_i2c_data(15 downto 9) <= "0000111";
        WM_i2c_data(8 downto 0) <= "000001010";` 

Prethodna transakcija definiše upis vrijednosti "000001010" u registar Audio Codec-a čija je adresa "0000111" (_Digital Audio Interface Format_ registar). Na ovaj način smo definisali da je _Audio Data Format_ I2S (biti FORMAT[1:0] = "10" i to je ujedno i podrazumijevana vrijednost ovih bita => podrazumijevani format audio podataka je I2S), da je broj bita ulaznih audio podataka 24 bita (biti IWL[1:0] = "10" i to je ujedno i podrazumijevana vrijednost ovih bita => podrazumijevani broj bita ulaznog audio signala je 24 bita).

`WM_i2c_data(15 downto 9) <= "0000110";
        WM_i2c_data(8 downto 0) <= "000001111";`

Prethodna transakcija definiše upis vrijednosti "000001111" u registar Audio Codec-a čija je adresa "0000110" (_Power Down Control_ registar). Na ovaj način smo omogućili _Line Input Power Down_ (bit LINEINPD = '1'), _Microphone Input an Bias Power Down_ (bit MICPD = '1'), _ADC Power Down_ (bit ADCPD = '1') i _DAC Power Down_ (bit DACPD = '1').

`WM_i2c_data(15 downto 9)<="0000010";
		  WM_i2c_data(8 downto 0)<="101111001";`

Prethodna transakcija definiše upis vrijednosti "101111001" u registar Audio Codec-a čija je adresa "0000010" (_Left Headphone Out_ registar) i na taj način smo definisali jačinu lijevog kanala slušalica.

`WM_i2c_data(15 downto 9) <= "0000100";
        WM_i2c_data(8 downto 0) <= "000010000";`

Prethodna transakcija definiše upis vrijednosti "000010000" u registar Audio Codec-a čija je adresa "0000100" (_Analogue Audio Path Control_ registar) i na taj način smo onemogućili _Mic Input Mute to ADC_ (bit MUTEMIC = '0') i omogućili DAC na LINOUT (bit DACSEL = '1').

`WM_i2c_data(15 downto 9) <= "0000101";
        WM_i2c_data(8 downto 0) <= "000000000";`

Prethodna transakcija definiše upis vrijednosti "000000000" u registar Audio Codec-a čija je adresa "0000101" (_Digital Audio Path Control_ registar) i na taj način smo omogućili _DAC Soft Mute Control_ (bit DACMU  = '1').

`WM_i2c_data(15 downto 9) <= "0001001";
        WM_i2c_data(8 downto 0) <= "111111111";`

Prethodna transakcija definiše upis vrijednosti "111111111" u registar Audio Codec-a čija je adresa "0001001" (_Active Control_ registar) i na taj način smo aktivirali interfejs (bit ACTIVE  = '1').

I2C transakcija 
`WM_i2c_data(15 downto 9) <= "0001111";
        WM_i2c_data(8 downto 0) <= "000000000";`

resetuje uređaj. To se postiže upisom vrijednosti "000000000" u registar Audio Codec-a čija je adresa "0001111" (_Reset Register_ registar).

_Napomena_: Prethodno navedene I2C transakcije predstavljaju ilustraciju podešavanja najvažnijih parametara Audio CODEC-a i u budućnosti će biti prilagođavane konkretnim potrebama projekta.

## **Povezivanje RPI za konfiguraciju CODEC-a**

Kao što je prethodno rečeno, za konfiguraciju CODEC-a se koristi I2C protokol te je potrebno na ispravan način povezati linije za prenos podataka (SDA) i takt signal (SCL) sa RPI platformom. WM8731 se kontroliše preko serijske I2C magistrale, tj povezan je na HPS ili Cyclone V SoC FPGA preko I2C multipleksora. Veza od audio kola za FPGA prikazana je na slici, a pridružena dodjela pinova na FPGA je naveden u tabeli ispod.

![Screenshot (15)](https://user-images.githubusercontent.com/116368163/213483281-00f8e796-f453-4d3b-9766-20a59be20000.png)

![Screenshot (19)](https://user-images.githubusercontent.com/116368163/213483357-62c4c87a-b21c-49c5-b676-c023b43eeeac.png)

DE1-SoC ploča implementira I2C multiplekser za HPS za pristup I2C magistrali. Slika prikazuje vezu I2C multipleksora sa FPGA i HPS. HPS
može pristupiti audio CODEC-u i TV dekoderu ako i samo ako je signal HPS_I2C_CONTROL postavljen na stanje 1. Dodjela pinova I2C magistrale je navedena u tabeli. 

![Screenshot (16)](https://user-images.githubusercontent.com/116368163/213485476-051bb221-e709-4635-816f-e238f5a42b0c.png)

![Screenshot (17)](https://user-images.githubusercontent.com/116368163/213485550-9dc7586f-e437-4824-aa62-109ca9877183.png)

Iz tabele vidimo da je potrebno spojiti SCL liniju RPI na pin J12, a SDA na K12.

