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
