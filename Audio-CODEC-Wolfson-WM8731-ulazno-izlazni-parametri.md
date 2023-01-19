![blok1](https://user-images.githubusercontent.com/116508532/213516430-9985a7b4-9f05-4880-bc2f-67f9d4f1e542.png)

Cip je dostupan u pin konfiguraciji - 28 PIN SSOP

![cipcodec](https://user-images.githubusercontent.com/116508532/213514335-ff34373d-1c00-4b79-baea-ad3716286a69.png)

Cip je dostupan u pin konfiguraciji - 28 PIN QFN

![pakovanj](https://user-images.githubusercontent.com/116508532/213514565-5f1326f9-58d2-459f-a2d4-b460cbb297b8.png)


Interfejsi CODECa:
1. **Kontrolni interfejs**
2. **Digitalni interfejs**

Kontrolni interfejs koristimo kako bismo izvršili konfiguraciju CODECa.
Digitalni interfejs koristimo kako bismo ostvarili komunikaciju između FPGA cipa i CODECa (razmjena digitalnih podataka, slanje frejmova odmjerenog signala...).

Tabela pinova:

![tabelapinova](https://user-images.githubusercontent.com/116508532/213513433-735b1c63-6bc7-4d3d-a9a6-3ee44a6703fb.png)

## POWER MENAGMENT

Pinovi koji se koriste za napajanje i uzemljenje su:

1. **AVDD**
2. **AGND**
3. **DCVDD**
4. **DGND**
5. **DBVDD**

AVDD i AGND predstavljaju analogno napajanje i analogno uzemljenje.
DCVDD I DGND predstavljaju digitalno napajanje i digitalno uzemljenje.
DBVDD predstavlja prestavlja napajanje za digitalni bafer.
Ove pinove nije moguće konfigurisati, tako da se uključivanje/isključivanje CODECa svodi na uključivanje/isključivanje pojedinih segmenata CODECa ili pak čitavog čipa. Ovo je moguće konfigurisati u power down registru adrese (00000110). Čip je do difoltu isključen (tako što je na 7 poziciji vrijednost bita postavljena na POWER OFF=1)


## CLOCK

Moguće je koristiti interni ili eksterni clock. Eksterni clock dovodi se na pin XTI/MCLK. Nije završeno....