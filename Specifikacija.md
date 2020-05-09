### Opis sistema
Sistem automatskog navodnjavanje je zamišljen tako da svaka parcela ima svoj sistem uređaja koji su grupisani u redove. Svaki red sadrži jednu pumpu i parove ventil-senzor. Navodnjavanje se vrši tako što senzori prate procenat vlage u zemljištu i na osnovu tih podataka mogu da otvore/zatvore ventil sa kojim su povezani.

### Vrste uređaja
- Pumpa
- Senzor za vlažnost zemljišta i kišu
- Ventil


### Proces navodnjavanja
Određivanje kritičnih vrednosti vlažnosti se obavlja uz pomoć drools pravila. Prvo se određuje faza razvoja useva na osnovu vrste useva i vremena proteklog od sejanja. Nakon toga se određuju kritični rasponi vlažnosti trenutne faze razvoja useva.

Parametri od kojih zavisi da li će navodnjavanje biti aktivno su sledeći:
- Procenat vlage zemljišta
- Vrsta useva
- Faza razvoja useva
- Da li trenutno pada kiša na parceli

Proces navodnjavanja se odvija sledećim koracima:
- Senzori šalju podatke na server
- Ukoliko su  je u prethodnom X periodu vlažnost ispod minimalne dozvoljene vrednosti i trenutno ne pada kiša, server treba da otvori odgovarajući ventil
- Prvo se proverava da li je ventil već otvoren i da li možemo da dobijemo odziv ventila.
- Ukoliko je uslov ispunjen, ventilu se šalje komanda da se otvori
- Proverava se da li je potrebno pokretanje pumpe
- Ukoliko jeste, proverava se odziv pumpe i šalje se odgovarajuća komanda

Pumpa se otvara u slučaju da nije otvorena i postoji bar jedan otvoren ventil u istom redu. Pumpa se zatvara kada je otvorena i nema nijedan otvoren ventil u redu.

Svaka pumpa može da navodnjava ograničeni broj ventila istovremeno. U trenutku otvaranja novog ventila, ukoliko je taj broj već postignut, sistem proverava koji od otvorenih ventila ima najveću vlažnost i njemu šalje komandu za zatvaranje.

### Monitoring
Ukoliko dođe do kvara jednog ili više uređaja, sistem obaveštava korisnika o problemu.
Kvarovi se grupišu po nivoima u zavisnosti od ozbiljnosti i dužine trajanja kvara.

Prvi nivo (Kvar uređaja):
- Senzor ili ventil prijavljuje grešku duže od N minuta

Drugi nivo (Kvar reda):
- Više od X senzora ili ventila u istom redu prijavljuju grešku sistemu N minuta
- Pumpa prijavljuje grešku

Treći nivo (Kritično stanje):
- Kritično stanje nizova – Vise od X redova parcele imaju problem

### Spisak pravila
#### Pravila navodnjavanja
**1. Otvaranje ventila na osnovu vlažnosti**
- Primljeno je očitavanje senzora vlažnosti
- Nije padala kiša prethodnih sat vremena
- Vlažnost je ispod minimalnog nivoa
  - Minimalni nivo zavisi od tipa useva i njegove trenutne faze razvoja
- Ventil senzora koji je poslao očitavanje ima status OK
- Ventil je trenutno zatvoren
- Pumpa ima kapacitet za još jedan otvoren ventil

**2. Zatvaranje ventila na osnovu vlažnosti**
- Senzor na istoj poziciji javlja vlažnost veću od maksimalne
  - Maksimalni nivo zavisi od tipa useva i njegove trenutne faze razvoja
- Ventil ima status OK
- Ventil je otvoren

**3. Otvaranje pumpe**
- Pumpa je zatvorena
- Bar jedan ventil u nizu je otvoren
- Pumpa ima status OK
- Pumpa je zatvorena

**4. Zatvaranje svih ventila i pumpe u nizu zbog kiše**
- Sva očitavanja senzora kiše u prethodnih pola sata javljaju da pada kiša

**5. Zatvaranje ventila zbog preopterećenja pumpe**
- Pumpa prijavljuje da je preopterećena
  - Ima više otvorenih ventila nego što može da podrži
- Uzimaju se svi senzori čiji ventili parnjaci su otvoreni
- Traži se senzor sa najvećom vrednošću vlažnosti
- Senzor sa najvećom vrednošću nije ispod minimalne
- Ukoliko postoji takav senzor, njegov ventil parnjak se zatvara

**6. Zatvaranje pumpe**
- Svi ventili u nizu su zatvoreni
- Pumpa je otvorena
- Pumpa ima status OK

