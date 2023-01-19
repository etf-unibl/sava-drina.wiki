![blok dijagram2](https://user-images.githubusercontent.com/116508532/213308169-03a22aca-9798-4794-b598-f81446543e5d.png)


Digitalni audio interfejs služi za razmjenu digitalnih poruka između FPGA čipa i CODECa. Odnosno, preko ovog interfejsa odmjereni signal (u našem slučaju signal sa mikrofona odmjeren na ADC konvertoru) prosljeđujemo od CODECa ka FPGA čipu. 
Sa druge strane moguće je i digitalni audio zapis proslijediti od FPGA ka CODECu. 
Na sljedećoj slici prikazani su pinovi digitalnog interfejsa:

![pinoviii2](https://user-images.githubusercontent.com/116508532/213309240-e4fffeb5-588d-4dcf-9e6f-cc0648cad8aa.png)

**DIGITALNI AUDIO INTERFEJS**

1. **AUD_ADCDAT** - preko ovog pina šaljemo odmjereni audio signal ka FPGA čipu. Podaci su sinhroni sa BCLK taktom.
2. **AUD_DACDAT** - preko ovog pina šaljemo digitalni podatak od FPGA ka CODECu. Podaci su sinhroni sa BCLK taktom.
3. **AUD_BCLK** - takt signal. Može da ga generiše i FPGA a i CODEC (zavisno od konfiguracije master/slave).
4. **AUD_XCK** - eksterni takt signal. Dovodi se sa FPGA na CODEC, podržava frekvenciju do 195.3GHz.
5. **AUD_ADCLRCK** - takt signal može da se dovede i sa FPGA i sa CODECa. "Alignment clock", kontroliše da li je lijevi/desni kanal prisutan na 
                     ADCDAT liniji.
6. **AUD_DACLRCK** - takt signal može da se dovede i sa FPGA i sa CODECa. "Alignment clock", kontroliše da li je lijevi/desni kanal prisutan na 
                     DACDAT liniji.

 **I2C_SCLK** i **I2C_SDAT** pinovi nisu dio digitalnog interfejsa, koriste se za kontrolni interfejs.

Na sljedećoj slici prikazana je veza FPGA i CODEC čipa:

![fpga kodek](https://user-images.githubusercontent.com/116508532/213315191-83ae7ec7-c6e3-4fe2-872a-b3c0efc17013.png)

Digitalni audio interfejs ima 4. moda rada:

1.**I2S**

2.**Left Justified**

3.**Right Justified**

4.**DSP**



Registar za kontrolu audio **digitalnog audio interfejsa**

![digital-audio-format](https://user-images.githubusercontent.com/116508532/213315061-68f47f16-1e42-443a-ad00-07e9176fbe36.png)

U ovom registru podrazumjevano su podešene sljedeće opcije:
* komunikacija **I2S**
* CODEC je podesen kao **slave**

### **Rad sa interfejsom digitalnim audio interfejsom**

Kao slave uređaj, WM8731/L sekvencira prijenos podataka (ADCDAT, DACDAT) preko digitalnog audio interfejsa kao odgovor na eksterne primenjene taktove (BCLK, ADCLRC, DACLRC). Ovo je ilustrovano na narednoj slici.

![Screenshot (19)](https://user-images.githubusercontent.com/116368163/213499657-f7948a41-a8fa-48ee-925f-04e1a66717bb.png)

Potrebno je obratiti pažnju na to da se WM8731/L oslanja na kontrolisane fazne odnose između audio interfejsa BCLK, DACLRC i master MCLK ili CLKOUT.
Razmjena podataka se vrši preko I2S protokola koji je detaljno opisan u zasebnom dokumentu.


WM8731/L omogućava dva načina rada (normalan i USB) za generisanje potrebnog DAC-a i ADC stope uzorkovanja. Normalni i USB modovi su programirani pod kontrolom softvera prema tabeli prikazanoj na sljedećoj slici.
U normalnom načinu rada, korisnik kontroliše brzinu uzorkovanja koristeći odgovarajući MCLK ili kristal. WM8731/L može podržavati brzine uzorkovanja od 8ks/s do 96ks/s.
U USB modu, korisnik mora koristiti fiksnu MLCK ili kristalnu frekvenciju od 12MHz za generisanje uzorka brzine od 8ks/s do 96ks/s. Naziva se USB način rada jer uobičajeni USB (Universal Serial Bus) takt je na 12MHz i WM8731/L se može direktno koristiti u takvim sistemima. 

![Screenshot (21)](https://user-images.githubusercontent.com/116368163/213579637-7e4c2783-83de-413a-9aa8-5043f3af08af.png)



