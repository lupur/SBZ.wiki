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

**2. Zatvaranje ventila na osnovu vlažnosti**
- Senzor na istoj poziciji javlja vlažnost veću od maksimalne
  - Maksimalni nivo zavisi od tipa useva i njegove trenutne faze razvoja
- Ventil ima status OK
- Ventil je otvoren

**3. Otvaranje pumpe**
- Pumpa je zatvorena
- Bar jedan ventil u nizu je otvoren
- Pumpa ima status OK

**4. Zatvaranje svih ventila i pumpe u nizu zbog kiše**
- Sva očitavanja senzora kiše u prethodnih pola sata javljaju da pada kiša

**5. Zatvaranje ventila zbog preopterećenja pumpe**
- Ima više otvorenih ventila nego što pumpa može da podrži
- Uzimaju se svi senzori čiji ventili parnjaci su otvoreni
- Traži se senzor sa najvećom vrednošću vlažnosti
- Senzor sa najvećom vrednošću nije ispod minimalne
- Ukoliko postoji takav senzor, njegov ventil parnjak se zatvara

**6. Zatvaranje pumpe**
- Svi ventili u nizu su zatvoreni
- Pumpa je otvorena
- Pumpa ima status OK


### Pravila prijave greske

ErrorEvent - klasa koja cuva sve greske. Ima cetiri nivoa/tipa:
- Greska uredjaja iz seta (valve/moisture)
- Greska pumpe
- Greska niza
- Greska fielda
Ukoliko ErrorEvent nema fixedAt vrednost (fixedAt == null) - Greska je i dalje aktivna
U suprotnom se smatra da je greska ispravljena i ne uzima se vise u obzir

**NIVO I:**

**11. Device set error reporting**
- Novi reading ulaz koji ima vrednost ERROR
- Uredjaj je ili tipa moisture ili tipa valve
- Za isti uredjaj ne postoji prethodno prijavljenja greska, a da je pri tom i dalje aktivna (fixedAt== null)
* U tom slucaju se pravi novi EventError za dati uredjaj. EventError ima tip DEVICE_SET_ERROR

**12. Pump error reporting**
- Novi reading ulaz koji ima vrednost ERROR
- Uredjaj je tipa pump
- Za isti uredjaj ne postoji prethodno prijavljenja greska, a da je pri tom i dalje aktivna (fixedAt== null)
* U tom slucaju se pravi novi EventError za dati uredjaj. EventError ima tip PUMP_ERROR

**13. Device error fix for both set device and pump**
- Novi reading ulaz koji ima vrednost OK
- Svejedno je koji je uredjaj u pitanju
- Za isti uredjaj postoji prethodno prijavljena greska, a da je pri tom i dalje aktivna (fixedAt == null)
- U prethodnih X sekundi/minuta nije bilo reading ulaza za isti uredjaj sa vrednoscu ERROR
* U tom slucaju se prethodno prijavljenoj gresci (odnosno ErrorEvent objektu) dodaje fixedAt vrednost 

**NIVO II:**

**21. Array error report caused by device sets issues (sensors and valves)**
- Prijavljen je novi ErrorEvent tipa DEVICE_SET_ERROR koji nema definisanu fixedAt vrednost
- Pronalazi se valve ili moisture za koji je prijavljena greska
- Pronalazi se niz kom uredjaj sa greskom pripada i pronalazi se broj uredjaja tipa valve ili sensor za dati niz
- Trenutno 50% ili vise uredjaja tipa valve ili sensor, koji pripadaju datom nizu, ima aktivnu gresku
- Dati niz nema vec prijavljenu gresku, koja je i dalje aktivna
* U tom slucaju se pravi novi EventError za dati niz. EventError ima tip ARRAY_ERROR

**22. Array error report caused by pump issue**
- Prijavljen je novi ErrorEvent tipa PUMP_ERROR koji nema definisanu fixedAt vrednost
- Pronalazi se niz kom pumpa sa greskom pripada
- Dati niz nema vec prijavljenu gresku, koja je i dalje aktivna
* U tom slucaju se pravi novi EventError za dati niz. EventError ima tip ARRAY_ERROR 

**23. Array error fix**
- Promenjen je EventError tipa DEVICE_SET_ERROR ili tipa PUMP_ERROR, pri cemu je postavljena fixedAt vrednost (greska inaktivirana)
- Pronalaze se uredjaj za koji je promenjen event, a zatim i niz kom on pripada
- Trenutno je manje od 50% uredjaja tipa valve ili sensor, koji pripadaju datom nizu, sa aktivnom greskom
- Za pumpu istog niza ne postoji prethodno prijavljena greska, a da je pri tom i dalje aktivna
- Postoji aktivna greska za dati niz
* U tom slucaju greska se inaktivira, odnosno ErrorEventu datog niza se dodeljuje fixedAt vrednost

**Nivo III:**

**31. Field error report**
- Prijavljen je novi EventError tipa ARRAY_ERROR koji nema definisanu fixedAt vrednost
- Pronalazi se field kome dati niz pripada
- Pronalaze se svi nizovi datog field-aktivna
- Trenutno za 50% ili vise nizova datog field-a postoji prijavljena aktivna greska
- Dati field nema vec prijavljenu gresku koja je i dalje aktivna
* U tom slucaju se pravi novi EventError za dati field. EventError ima tip FIELD_ERROR

**32. Field error fix**
- Promenjen je EventError tipa ARRAY_ERROR, pri cemu je postavljena fixedAt vrednost (greska inaktivirana)
- Pronalazi se niz za koji je promenjen event, a zatim i field kome on pripada
- Trenutno je manje od 50% nizova datog field-a koji imaju aktivnu gresku
- Postoji aktinva greska za dati field
* U tom slucaju greska se inaktivira, odnosno ErrorEventu datog niza se dodeljuje fixedAt vrednost

