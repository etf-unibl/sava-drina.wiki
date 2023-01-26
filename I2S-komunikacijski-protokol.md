# I2S komunikacijski protokol

I2S komunikacijski protokol predstavlja standardizovan serijski protokol koji se pomoću serijske magistrale koristi za povezivanje digitalnih audio uređaja. Koristi se za komunikaciju između integrisanih kola u električnom uređaju. Gledajući namjenu, ovaj protokol je razvijen da bi se omogućila razmjena audio podataka, što je osnovni razlog zašto je korišten na ovom projektu, te zašto je bitno posvetiti posbnu pažnju za njegovu realizaciju. Ovaj protokol je veoma sličan SPI protokolu, s razlikom što je I2S protokol streaming protokol, što znači da uvijek prenosi podatke. Za svaki audio uzorak postoji vrijednost lijevog i desnog kanala. Vrijednosti mogu biti bilo koji broj bita, iako su najčešće vrijednosti od 16, 20, 24 i 32 bita.

I2S magistrala razdvaja signale takta i serijskih podatakam što rezultuje jednostavnijim prijemnicima od onih koji su potrebni za asihrone komunikacione sisteme.

Na sledećoj slici je prikazan vremenski dijagram I2S komunikacije:


![image](https://user-images.githubusercontent.com/73527927/213297818-e3de80e6-d472-415f-8bdd-966d4595ce63.png)


Posmatrajući prethodnu sliku, možemo vidjeti da postoje tri signala uključena u prenos audio podataka:

> 1. Serial clock (SCK,BCLK)
> 2. Word select (WS,LRCLK)
> 3. Serial data (SD)

### Serial clock

Serial clock signal služi za sinhronizaciju rada različitih komponenti u audio sistemu.
Bitno je napomenuti da je ova frekvencija takta podesiva i zavisi od odmjeravanja, broja bita kojim se predstavlja, te broj kanala koji se koristi.

### WS linija

S obzirom na to da se radi o audio signalima, teoretski moguće je koristiti dva kanala za prenos, pa zato imamo prenos u vidu logičke jedinice (koristi se desni kanal) ili logičke nule (koristi se lijevi kanal). Signal WS je zajedno sa SD sinhronizovan sa opadajućom ivicom serijskog prenosa, pošto se podaci odmjeravaju na rastuću ivicu. Da bi se olakšalo rukovanje podacima i na strani prijemnika i na strani predajnika, WS signal se promijeni jedan clock period prije završetka riječi podatka, kao što se može vidjeti na slici iznad.

### Serial data

U ovoj liniji se prenose odmjereni podaci koji se ili obrađuju ili su obrađeni. Kao i do sada zapis podataka je moguć u LSB ili MSB notaciji.
Linija serijskih podataka prenosi dva vremenski multipleksirana kanala podataka - lijevi i desni kanal. Veoma je značajno da se pri prenosu digitalne vrijednosti prvo prenose najvažniji bit (MSB) u formatu 2 komplementa, jer prijemnik i predajnik mogu uključivati različite dužine riječi. Predajnik šalje ono što ima, a prijemnik uzima ono što može da iskoristi, što dalje znači da predajnik i prijemnik moraju prepoznati koliko bita se prenosi. Ako je dužina riječi prijemnika veća od dužine riječi predajnika, LSB biti se postavljaju na nulu. Ako je dužina riječi prijemnika manja od dužine riječi predajnika, LSB biti se zanemaruju. Linija za odabir riječi označava koji kanal se trenutno emituje (niski = lijevi kanal, visoki = desni kanal). MSB podatkovne riječi tog kanala se prenosi jedan ciklus takta nakon što se linija za odabir riječi prebaci, nakon čega slijedi ostatak riječi podataka. Bitovi podataka se prenose na opadajućim rubovima takta i čitaju na rastućim rubovima takta.

# I2S Transmitter i Receiver

I2S modul podržava i prenos i prijem serijskih audio podataka. U oba slučaja serijski podaci se pomijeraju sinhrono sa signalima SCK I WS.
I Transmitter i Receiver mogu raditi i u Master i u Slave režimu rada. Najbolji primjer za to su sledeći blok dijagrami koji opisuju ovaj vid komunikacije:

![image](https://user-images.githubusercontent.com/73527927/214871354-0c7167cb-7772-49b4-96c6-2e4e5d0cfc92.png)



##  I2S Transmiter

U prilogu se nalazi blok dijagram transmisione linije I2S protokola, te opisa svih signala koje ovaj blok dijagram treba da posjeduje za pravilno funkcionisanje:

![image](https://user-images.githubusercontent.com/73527927/213308263-5f63f495-f53b-4f64-b947-e2a7f13872ab.png)

U ovoj tabeli prikazan je detaljan broj signala koji su potrebni za komunikacju, međutim nisu svi neophodni. Kada bi se fokusirali samo na signale koju su fundamentalni za ovu komunikaciju, tu bi se nalazili: mclk (clock iz prethodne tabele), sclk i ws (lrclk iz prethodne tabele) linija. Na osnovu toga pojednostavljen prikaz transmisione linije je sledeći, a koji će biti korišten u ovom projektnom zadatku:

![image](https://user-images.githubusercontent.com/73527927/213309441-ef3a4e84-017d-4b3b-99b6-628ff059de36.png)


Frekvencija signala za odabir riječi (ws) je brzina odabiranja. Parametar sclk_ws_ratio definiše broj ciklusa serijskog takta (sclk) po periodu odabira riječi.

![image](https://user-images.githubusercontent.com/73527927/213310096-59f64fc7-988a-4ad6-9fa9-f4009703bc57.png)


Parametar mclk_sclk_ratio definiše broj ciklusa glavnog kloka (mclk) po ciklusu serijskog takta (sclk).

![image](https://user-images.githubusercontent.com/73527927/213310233-697134ff-f95f-473a-9697-8008f3cca053.png)

Formule za računanje frekvencije su uopštene, međutim u zavisnosti od odabira realizacije, moguće je da se dođe do njihovih korekcija.

## I2S Receiver

Signal koji su neophodni za ovakav način komunikacije su prikazani na slici ispod:

![Image](https://user-images.githubusercontent.com/58885025/213470043-5822fa48-037f-488f-a113-ef868a96d7de.png)

Podaci se čitaju sa sd_in pina na rastuću ivicu sclk signala. Mclk predstavlja master clock za pokretanje internih kola codeca. Frekvencija mclk je višestruka frekvencija odmjeravanja, npr. 256 * Fs, gdje Fs predstavlja frekvenciju odmjeravanja. Zahtjevi zavise od konkretnog audio codeca.

# Blok dijagram I2S transakcije

Prije svega postoji gledajući specifikacioni dokument jedne ovakve komunikacije, moguće je objasniti osnovni način komunikacije između master i slave uređaja:

![image](https://user-images.githubusercontent.com/73527927/214873179-b5d29138-c433-4dc5-a423-9b7978fcf618.png)

Gledajući ovaj dijagram, dolazimo do zaključka da komunikacija koja će se odvijati mora biti dvosmjerana, tj. master će inicirati komunikaciju, slaće konfiguracione bajtove, međutim slave mora biti u mogućnosti da odgovori sa ACK bitom, koji zapravo određuje kraj komunikacije. Sve ovo da bi funkcionisalo, potrebno je da se između prijemne i predajne strane nalazi kontroler koji će vrštiti obradu. U našem slučaju to će biti FPGA procesor.

U nastavku se nalazi blok dijagram transakcije, gdje je prikazana veza između FPGA ploče, te kako bi trebale da izgledaju sve prateće signalne linije potrebne za komunikaciju između pomenutog modula i transmisione linije, koja se vezuje na predajni i prijemni modul:

![image](https://user-images.githubusercontent.com/73527927/213310858-58769831-45b3-40f9-b0e2-51964a2cd12c.png)

Ovakva struktura za ovaj projekat može biti kompleksna pa se nastoji minimalizovati postojeću blok šemu, kako bi došli do što jednostavnijeg rješenja.

Dalje, na osnovu toga možemo razložiti kompletan dijagram na dva dijela, koji će veoma jasno kompleksnu šemu dovesti kasnije do realziacije. U prilogu se nalaze blok dijagrami prijemne i predajne strane, te način kako bi se u suštini trebalo minimalizovano povezati:

![image](https://user-images.githubusercontent.com/73527927/214883248-4df03bc2-81e6-4c38-9f69-cf68144d2829.png)

S obzirom na to da smo rekli da ovdje riječ o polu-dupleksnoj komunikaciji, na slici iznad je prikazana predajna strana dijagrama, koji će odmjerene signale slati na RX liniju, a koja je dalje povezana na DA konvertor. Ovdje se jasno vidi da je I2S Transmiter zapravo master čvor i da će on inicirati komunikaciju koja će se konfigurisati na FPGA ploči. Postoji još jedan način realizacije, a koji će biti potreban u ovom projektu. Naime, moramo realizovati i prijemnu stranu, koja takođe mora imati svoju TX i RX liniju, a koja će odmjeren signale procesuirati do kontrolne jedinice namijenjene za obradu signala. U tom slučaju I2S Reciever ima ulogu master čvora, a čija blok šema izgleda na sledeći način:

![image](https://user-images.githubusercontent.com/73527927/214884861-40e6e804-92ce-4aab-bbe3-9b9348999a8e.png)

Na osnovu ova dva dijagrama realizovaćemo našu I2S strukturu.  

# Razgradnja blok dijagrama i njihova realizacija

Na poslednje dvije slike iz prethodnog poglavlja definisali smo dva načina komunikacije koji su nama potrebni za realizaciju projektna, te na osnovu koje će se vršiti komunikacija između AD/DA konvertora, preko FPGA, sa vanjskim okruženjem. Potrebno je sada detaljnije ući u realizaciju gore pomenutih blok dijagrama, kako bi iskristalisali konačan hardverski dizajn.

## Wishbone magistrala

Prvi modul koji je potrebno objasniti je "WISHBONE Interface". Bez obzira da li se ovaj dizajn koristi kao I2S master ili I2S slave, ovaj interfejs ima standarndu "Wishbone" magistralu povezanu sa mikroprocesorom, kao što je i prikazana na slikama. Ovaj modul zapravo predstavlja skup adresabilnig registara ili bafera iz kojih se može čitati ili upisivati podaci. Dakle, iz ovih registara procesor može da čita i upisuje podatke, te kontroliše rad I2S protokola. Konfiguracijom bita, određeni specifikacijom, vršimo kompletnu kontrolu magistrale, a to možemo vidjeti u narednoj tabeli:

![image](https://user-images.githubusercontent.com/73527927/214951083-c875a226-11a5-4f41-80bf-3c744d2ea232.png)

Vidimo da postoje biti koji regulišu adresabilan pristup, kojim ćemo dalje vrštiti prenos bita na određenu adresu. Širina adrese i podataka definisani su paramtetrima ADDR_WIDTH_ i DATA_WIDTH. Vrijednost ADDR_WIDTH se kreće od 5 do 9 bita, a vrijednost DATA_WIDTH se kreće od 16 do 32 bita..

## I2S Transmit Master

U pogldavlju gdje smo objašnjavali blok dijagrame I2S protokola, objasnili smo i osnovni princip rada I2S transmitera, dok ćemo u ovom poglavlju prikazati detaljan blok dijagram ovog transivera, na čijoj bazi će biti zasnovana i realizacija koja će dalje biti evaluirana na FPGA ploči. Na slici je prikazan detaljan blok dijagram:

![image](https://user-images.githubusercontent.com/73527927/214952259-bd7173ed-83ae-442e-b1b3-5daf01e256c8.png)

Možemo vidjeti da se koriste dva registra za interakciju sa magistralom kada se ovaj vid prenosa koristi kao I2S Transmit master. Prvi registar će da kontroliče rad I2S prenosa, dok će drugi registar da kontroilše prekide. U nastavku se nalaze tabele u kojima se nalaze svi bitni parametri za konfiguraciju registara:

![image](https://user-images.githubusercontent.com/73527927/214953265-ce286a44-390b-45a2-b2bf-4fdd6d4a2e55.png)
_Dva osnovna registra i njihova namjena_

![image](https://user-images.githubusercontent.com/73527927/214953468-a67665cd-11cf-473c-bf67-2855b8f5c840.png)
_Kofiguracija prvog registra_

![image](https://user-images.githubusercontent.com/73527927/214954007-37786712-cc10-4b83-a1a3-4dae614265ec.png)
_Opis na nivou bita za korišenje prekida_

Dalje, u blok dijagramu je prikazan i blok koji se zove "Transmit Sample Buffer", tj. bafer za prenos uzoraka podataka. Ovaj bafer je podijeljen na dva jednaka dijela. Adrese donjeg dijela su u intervalu od _0 do 2*(ADDR_WIDTH - 2)-1_, a adrese višeg dijela se nalaze u intervalu _od 2*(ADDR_WIDTH-2) do 2*(ADDR_WIDTH -1)-1_. Kada se ovaj dizajn koristi kao I2S master prenosa, blok koji se odnosi na magistralu, a koji smo opisali, može samo da upisuje podatke u bafer. Ovo ukazuje na WISHBONE prisupni konfiguracioni registar ili pristup za registar prekida

I kao poslednji blok za opis ostao je Parallel-to-serial Converter. Ako su konfiguracioni biti postavljeni na unaprijed zadanu vrijednost (TXEN = '1'), paralelno serijski pretvarač generiše singale na osnovu podešavanja konfiguracionog registra (pogledati tabelu vezanu za konfiguraciju registra). U međuvremenu čita podatke iz bafera i prenosi ih na serijsku liniju podataka.

Nakon što smo objasnili značenje blok dijagrama, prije izrade samog VHDL koda i simulacije na FPGA platformi, potrebno je napraviti mašinu sa konačnim brojem stanja, te objasniti korake, kako bi se što jednostavnije realizovao sam kod. U prilogu se nalazi fundamentalna i najosnovniji način realizacije mašine stanja uz adekvatan opis svih koraka:

![image](https://user-images.githubusercontent.com/73527927/214960798-b9d6c813-b696-447f-b359-fd5fa4dbed4c.png)

Redoslijed operacija kada se ovaj dizajn koristi kao I2S master prenosa:

1. Postaviti parametar IS_RECIEVER na nula,
2. Postaviti parametre ADDR_WIDTH i DATA_WIDTH na odgovarajuće vrijednosti koje čitamo iz tabele,
3. Upisati podatke u bafer (najznačajniji bit signala "wb_addr" koji mora biti postavljen na vrijednost 1),
4. Podesiti registar konfiguracije vrijednosti. Omogućiti izlaz prekida
5. Ako je singal tx_init_o aktivan, pročitati registar prekida. Ako je LSBF na logičkoj jedinici, to ukazuje da su podaci u donjem dijelu bafera preneseni i da se mogu popuniti novim podacima. U suprotnom ako je bit HSBF na logičkoj jednici to ukazuje da su podaci u višem dijelu bafera preneseni , te da se mogu unijeti novi podaci.
6. Ako su svi podaci prenešeni, podesiti TXEN na '0', da bi se onemogućila transakcija.


## I2S Reciever Master

Ako je bit IS_RECIEVER postavljen na logičku jedinicu, onda dizajn konfigurišemo tako da radi u I2S Reciever master modu. Funkcionalni blok dijagram je prikazan na sledećoj slici:

![image](https://user-images.githubusercontent.com/73527927/214964140-be244002-c0b6-404a-ab23-23fe769ca3d7.png)

Možemo vidjeti da je dizajn veoma sličan prethodno opisanom dizajnu I2S Transmit Master, te da u veoma velikoj mjeri imaju i slične dijagram blokove, čija je namjena ista kao i u prethodnom slučaju, pa ih nećemo detaljno opisivati. Osnovna razlika je u tabeli registara koju treba konfigurisati, iako isto postoje dvije vrste registara, oni za konfiguraciju, te oni za prekide, pa tabele sa svim registrima i opisima su dati u prilogu:

![image](https://user-images.githubusercontent.com/73527927/214965103-69a93303-6677-4fe8-ba30-dcd9347127d8.png)

![image](https://user-images.githubusercontent.com/73527927/214965146-9ae4ccb0-acc0-4d27-b77b-c98e01272535.png)
_Tabela za konfiguraciju prijemne strane_

![image](https://user-images.githubusercontent.com/73527927/214965216-9c272afe-66e1-49c0-9f72-413c54c66682.png)
_Tabela prekida registra_

S obzirom na to da su moduli slična kao u prethodnom slučaju njihove razlike su najprimjetniji prilikom opisa mašine stanja, pa s obzirom na to opisaćemo FSM I2S Reciever Master modula:

1. Podesiti parametar IS_RECIEVER na logičku 1,
2. Postaviti parametre ADDR_WIDTH i DATA_WIDTH na odgovarajuće vrijednosti (Pogledati tabelu)
3. Podesiti konfiguracione registre na odgovarajuće vrijednosti, te registre prekida,
4. Ako je signal rx_init_o aktivan, pročitati vrijednost iz registra prekida. Ako je LSBF bit na '1', to ukazuje da su podaci u donjem dijelu bafera uzorka puni i da ih se može pročitati. Međutim ako je bit HSBF na '1', to ukazuje da su podaci u višem dijelu bafera puni i da ih se može pročitati.
5. Ako su svi podaci primljeni, postaviti RXEN na '0' da bi onemogućili I2S master prijem.


 






