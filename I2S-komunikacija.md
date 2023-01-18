# I2S komunikacijski protokol

I2S komunikacijski protkol predstavlja zapravo standard koji se pomoću serijske magistrale koristi za povezivanje digitalnih audio uređaja. Koristi se za komunikaciju između integrisanih kola u električnom uređaju. Gledajući namjenu, ovaj metod predstavlja posebno razvijen protokol čija je namjena, razmjena audio podataka, što je osnovni razlog zašto je korišten na ovom projektu, te zašto je bitno posvetiti posbnu pažnju za njegovu realizaciju.

I2s magistrala razdvaja signale takta i serijskih podatakam što rezultuje jednostavnijim prijemnicima od onih koji su potrebni za asihrone komunikacione sisteme.

Na sledećoj slici je prikazan vremenski dijagram I2S komunikacije:


![image](https://user-images.githubusercontent.com/73527927/213297818-e3de80e6-d472-415f-8bdd-966d4595ce63.png)


Posmatrajući prethodni grafik, možemo izdvojiti tri bitne linije u ovoj komunikaciji:

> 1. Klok signal
> 2. World clock linija (WS)
> 3. Linija za prenos podataka

### Klok signal

Bitno je napomenuti da je ova frekvencija takta je zapravo rezultat odmjeravanja, broja bita kojim se predstavlja, te broj kanala koji se koristi.

### WS linija

S obzirom na to da se radi o audio vrsti signala, teoretski moguće je koristiti dva kanaa za prenos, pa zato imamo prenos u vidu logičke jedinice ili logičke nule. Obično je sinhronizovan sa opadajućom ivicom serijskog prenosa, pošto se podaci odmjeravaju na rastućoj ivici.
Linija serijskih podataka prenosi dva vremenski multipleksirana kanala podataka - lijevi i desni kanal. Podaci se prvo prenose najvažnijim bitom (MSB) u formatu 2 komplimenta. Linija za odabir riječi označava koji kanal se trenutno emituje (niski = lijevi kanal, visoki = desni kanal). MSB podatkovne riječi tog kanala se prenosi jedan ciklus takta nakon što se linija za odabir riječi prebaci, nakon čega slijedi ostatak riječi podataka. Bitovi podataka se prenose na opadajućim rubovima takta i čitaju na rastućim rubovima takta.

### Linija za prenos podataka

Dakle, u ovoj lini se prenose odjmereni podaci koji se ili obrađuju ili su obrađeni. Kao i do sada zapis podataka je moguć u LSB ili MSB notaciji.
Linija serijskih podataka prenosi dva vremenski multipleksirana kanala podataka - lijevi i desni kanal. Podaci se prvo prenose najvažnijim bitom (MSB) u formatu 2 komplimenta. Linija za odabir riječi označava koji kanal se trenutno emituje (niski = lijevi kanal, visoki = desni kanal). MSB podatkovne riječi tog kanala se prenosi jedan ciklus takta nakon što se linija za odabir riječi prebaci, nakon čega slijedi ostatak riječi podataka. Bitovi podataka se prenose na opadajućim rubovima takta i čitaju na rastućim rubovima takta.

# I2S Transmiter

U prilogu se nalazi blok dijagram transmisione linije I2S protokola, te opisa svih signala koje ovaj blok dijagram treba da posjeduje za pravilno funkcionisanje:

![image](https://user-images.githubusercontent.com/73527927/213308263-5f63f495-f53b-4f64-b947-e2a7f13872ab.png)

U ovoj tabeli prikazan je detaljan broj signala koji su potrebni za komunikacju, međutim nisu svi neophodni. Kada bi se fokusirali samo na signale koju su fundamentalni za ovu komunikaciju, tu bi se nalazili: mclk (clock iz prethodne tabele), sclk i ws (lrclk iz prethodne tabele) linija. Na osnovu toga pojednostavljen prikaz transmisione linije je sledeći, a koji će biti korišten u ovom projektnom zadatku:

![image](https://user-images.githubusercontent.com/73527927/213309441-ef3a4e84-017d-4b3b-99b6-628ff059de36.png)


Frekvencija signala za odabir riječi (ws) je brzina odabiranja. Parametar sclk_ws_ratio definiše broj ciklusa serijskog takta (sclk) po periodu odabira riječi.

![image](https://user-images.githubusercontent.com/73527927/213310096-59f64fc7-988a-4ad6-9fa9-f4009703bc57.png)


Parametar mclk_sclk_ratio definiše broj ciklusa glavnog kloka (mclk) po ciklusu serijskog takta (sclk).

![image](https://user-images.githubusercontent.com/73527927/213310233-697134ff-f95f-473a-9697-8008f3cca053.png)


# Blok dijagram I2S transakcije

U nastavku se nalazi blok dijagram transakcije, gdje je prikazana veza između FPGA ploče, te kako bi trebale da izgledaju sve prateće signalne linije potrebne za komunikaciju između pomenutog modulai transmisione linije, koja se vezuje na tramiter i prijemni modul:

![image](https://user-images.githubusercontent.com/73527927/213310858-58769831-45b3-40f9-b0e2-51964a2cd12c.png)






