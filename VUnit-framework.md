## 1. Šta je VUnit?
**VUnit** je _open source framework_ za jedinično testiranje namijenjen za za VHDL/SistemVerilog dizajne. Poseduje funkcionalnost potrebnu za realizaciju kontinuiranog i automatizovanog testiranja VHDL koda. VUnit ne zamjenjuje, već dopunjuje tradicionalne metodologije testiranja tako što podržava pristup tzv. „ranog i čestog" testiranja kroz automatizaciju. Koristi se u proizvodnim okruženjima gdje se hiljade testova pokreću kroz nekoliko sati na moćnim višejezgarnim mašinama, kao i u malim _open source_ projektima  gdje je za testiranje manjih paketa potrebno svega nekoliko sekundi.

## 2. Instaliranje i podešavanje putanja
### 1. Instaliranje
Za uspješno instaliranje VUnit _framework_-a potrebno je posjedovati instalirane sljedeće softvere:

* Intel ModelSim

Potrebno je podesiti sistemsku putanju (PATH) do _ModelSim_-a.
* Python 3.6 ili više

Link za preuzimanje: [Python](https://www.python.org/downloads/)

Takođe je potrebno podesiti sistemsku putanju do _Python_-a.

* Git (opciono)

* Windows Terminal (opciono)

_**Preuzimanje**_ VUnit-a moguće je na 2 načina:

1. Kloniranjem sa odgovarajućeg Git repozitorijuma komandom (iz _Git Bash_):
`
git clone --recurse-submodules https://github.com/VUnit/vunit.git
`
i smiještanjem na C drive.

2. Preuzimanjem zip arhive sa linka [VUnit](https://vhdlwhiz.com/getting-started-with-vunit/?fbclid=IwAR0pktCmey-wVSSt7F44ca4Nv34atXy50lEYmTNLc_wKb0aeNbvhG38l4KM) (U sekciji _Installing_ link označen sa _Download VUnit_). Arhiva se zatim može eksthovati na C drive čime se dobija direktorijum _vunit-master_.

_**Instaliranje**_ se vrši na sljedeći način:

1. Otvaranjem terminala i navigiranjem do _vunit-master_ direktorijuma komandom `cd` ili direktnim otvaranjem terminala u tom direktorijumu

2. Pokretanjem komande `setup.py install` čime se izvršava _python_ skripta _setup.py_

### 2. Podešavanje putanja

Za ispravan rad VUnit framework-a potrebno je dodati 2 sistemske varijable:

* `VUNIT_MODELSIM_PATH` : putanja do ModelSim-a na vašem računaru

* `VUNIT_SIMULATOR` : ModelSim

Primjer podešavanja sistemskih varijabli prikazan je na sljedećoj slici:



_Napomena:_ Prilikom podešavanja putanja, za





