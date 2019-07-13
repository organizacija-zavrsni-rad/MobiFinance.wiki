# MobiFinance aplikacija

### Sadržaj

* [1. Uvod](#1-uvod)
  * [1.1 Svrha](#11-zahtjevi-aplikacije)
  * [1.2 Opseg](#12-opseg-autor)
  * [1.3 Definicija](#13-definicija)
  * [1.4 Alati](#14-alati)
  * [1.5 Reference](#15-reference)
  * [1.6 Opis aplikacije](#161-perspektiva-proizvoda)
     * [1.6.1 Perspektiva proizvoda](#171-perspektiva-proizvoda)
     * [1.6.2 Funkcionalnosti Aplikacije](#162-funkcije-proizvoda)
  * [1.7 Specifični zahtjevi](#17-specifični-zahtjevi)
     * [1.7.1 Zaposlenik](#171-zaposlenik)
     * [1.7.2 Administrator](#172-administrator)
  * [1.8 Nefunkcionalni zahtjevi](#18-nefunkcionalni-zahtjevi)
     * [1.8.1 Korisničko sučelje](#181-korisničko-sučelje)
     * [1.8.2 Upotrebljivost](#182-upotrebljivost)
  * [1.9 Zahtjevi aplikacije](#19-zahtjevi-aplikacije)
* [2. Opis Dizajna Sustava](#2-opis-dizajna-sustava)
  * [2.1 Arhitektura aplikacije](#21-arhitektura-aplikacije)
  * [2.2 Dijagram slučajeva korištenja](#22-dijagram-slučajeva-korištenja)
  * [2.3 Dijagram aktivnosti](#23-dijagram-aktivnosti)
     * [2.3.1 Sustav za otvaranje zahtjeva, otvaranja računa i usluga](#231-sustav-za-otvaranje-zahtjeva-otvaranja-računa-i-usluga)
     * [2.3.2 Sustav za izradu otplatne tablice kredita](#232-sustav-za-izradu-otplatne-tablice-kredita)
     * [2.3.3 Sustav za izradu uplatnice rate kredita](#233-sustav-za-izradu-uplatnice-rate-kredita)
     * [2.3.4 Sustav za pregled računa i usluga klijenata](#234-sustav-za-pregled-računa-i-usluga-klijenata)
  * [2.4 Dijagram slijeda](#24-dijagram-slijeda)
     * [2.4.1 Sustav za otvaranje zahtjeva otvaranja računa i usluga](#241-sustav-za-otvaranje-zahtjeva-otvaranja-računa-i-usluga)
     * [2.4.2 Sustav za izradu otplatne tablice kredita](#242-sustav-za-izradu-otplatne-tablice-kredita)
     * [2.4.3 Sustav za generiranje uplatnice rate kredita](#243-sustav-za-generiranje-uplatnice-rate-kredita)
     * [2.4.4 Sustav za pregled računa i usluga klijenata](#244-sustav-za-pregled-računa-i-usluga-klijenata)
  * [2.5 Dijagram klasa](#25-dijagram-klasa)
  * [2.6 ERA model](26-era-model)
* [3. Ostali Artefakti](#3-ostali-artefakti)
  * [3.1 Sposobnost Dorade](#31-sposobnost-dorade)
  * [3.2 Sigurnost](#33-sigurnost)
  * [3.3 Prenosivost](#33-prenosivost)

## 1. Uvod
Tehnička dokumentacija se sastoji od sljedećih komponenata:
Specifikacija zahtjeva

-Dijagram slučajeva korištenja (Use Case)

-Dijagram aktivnosti (Activity)

-Dijagram slijeda (Sequence)

-Dijagram klasa (Class)

-ERA model baze podataka


### 1.1 Svrha

Svrha ovog dokumenta je dati detaljan opis zahtjeva za MobiFinance aplikaciju. Prikazati ćemo svrhu i prikazati kako bi sustav trebao funkcionirati. Objasniti ćemo neka ograničenja, korisničko sučelje i interakciju s bazom podataka.

### 1.2 Opseg
-	Aplikacija MobiFinance namijenjena je jednoj bankarskoj instituciji. To je programsko rješenje koje bi pomoglo zaposlenicima bankarske institucije u pregledu i kreiranju računa i usluga klijenata, ali i kao pomoć u odobravanju kredita za poslovne i privatne korisnike. Prije početka korištenja aplikacije korisnik bi se morao prijaviti. Nakon uspješne prijave korisnik bi na raspolaganju imao opcije kao što su:
o	Sustav za odobravanje usluga – koji bi prvenstveno prikazivao zahtjeve za kreditima i na temelju bilančanih podataka bi računao sposobnost klijenta za redovnim vraćanjem rata kredita
o 	Sustav za preegled računa i statusa klijenta – koji bi prikazivao račune traženih klijenata, stanje na računu, transakcije...
o	Tečajnu listu – koja bi u realnom vremenu sadržavala informacije o valutnim tečajevima
o	Iizračun otplatne tablice – koja bi se generirala na temelju postojećih informacija o klijentu
o	Generiranje uplatnica za kunske kredite

### 1.3 Definicija

-	Administrator – ima mogućnost dodavanja novih zaposlenika i usluga, kao i svih ostalih mogućnosti koje ima zaposlenik

-	Zaposlenik – Sve mogućnosti navedene u opsegu aplikacije

      


### 1.4 Alati

Alati
Visual Paradigm Community Edition 15.0 
Visual Studio 2017 
SQL Server 2017 
Microsoft SQL Server Management Studio 2017 
Microsoft Word 
Microsoft Project 2016 
GitHub

### 1.5 Reference

IEEE Software Engineering Standards Committee, "IEEE Std 830-1998", IEEE Recommended Practice for Software Requirements Specifications” October 20, 1998
"Procjena kreditnog rizika poduzeća u hrvatskoj" , Ivičić, Cerovac

### 1.6 Opis aplikacije

#### 1.6.1 Perspektiva proizvoda

Rješenje smo zamislili kao desktop aplikaciju koja će pomagati zaposlenicima bankarske institucije. Aplikacija je orijentirana prema bazi podataka, koja će se nalaziti na udaljenom serveru i bit će nam potrebna internet konekcija. Baza će omogućavati dohvat podataka, koje će naša aplikacija transformirati i prikazivati korisniku aplikacije. Također, bit će moguće upisivati nove podatke u bazu.
#### 1.6.2 Funkcije proizvoda


 • 1. Prijava djelatnika

 o Prilikom ulaska u aplikaciju za početak rada od djelatnika se traži da unese login podatke i sigurnosnu šifru koja mu je dana od administratora. 

• 2. Sustav za odobrenje zahtjeva otvaranja računa i usluga

o Sustav radi izračun procjene rizika kako bi predložio i pobližio djelatniku rizik odobravanja za pojedinog klijenta te donio konačnu odluku. 

• 3. Sustav za pregled računa i statusa za određenog klijenta

o Djelatnik može pregledavati koje usluge i račune imaju trenutno otvorene pojedni klijenti. 

• 4. Prikaz tečajne liste

o Prikazuje se trenutno stanje tečajne liste stranih valuta po HNB-u. 

• 5. Izračun otplatne tablice i export

o Generira otplatnu tablicu za kredit i exporta je u neki format (npr. pdf) 

• 6. Generiranje uplatnica za kunske kredite

o Ukoliko je kredit kunski, generira se uplatnica za sljedeću ratu otplate.



### 1.7 Specifični zahtjevi


#### 1.7.1 Zaposlenik

o	Sustav za odobravanje usluga – koji bi prvenstveno prikazivao zahtjeve za kreditima i na temelju bilančanih podataka bi računao sposobnost klijenta za redovnim vraćanjem rata kredita

o	Sustav za pregled računa i statusa klijenta – koji bi prikazivao račune traženih klijenata, stanje na računu, transakcije...

o	Tečajnu listu – koja bi u realnom vremenu sadržavala informacije o valutnim tečajevima

o	Iizračun otplatne tablice – koja bi se generirala na temelju postojećih informacija o klijentu

o	Generiranje uplatnica za kunske kredite

#### 1.7.2 Administrator
o	Mogućnost dodavanja novih zaposlenika u bazu podataka i brisanja postojećih iz baze podataka
o	Mogućnost dodavanja novih usluga i brisanja postojećih
o	Odobravanje kredita na temelju izvještaja procjene zaposlenika

### 1.8 Nefunkcionalni zahtjevi
#### 1.8.1 Korisničko sučelje 
za razvoj korisničkog sučelja korišteno je razvojno okruženje Microsoft Visual Studio 2017 Community Edition. 
#### 1.8.2 Upotrebljivost 
Pomoć korisnicima je implementirana pomoću F1 tipke, koja omogućava da se brzo i efikasno pronađu sve relevantne informacije kornisniku kako bi mu se olakšala upotreba aplikacije.

### 1.9 Zahtjevi aplikacije
Računalo: Windows 7, Windows 8, Windows 10
CPU: Intel Pentium ili više
RAM: 1GB
Internet konekcija.


### 2. Opis dizajna sustava
Ovdje ćemo obraditi opis dizajna sustava. Pokazati ćemo arhitekturu sustava, dizajn dijagrama slučajeva korištenja, dijagrama aktivnosti, dijagrama slijeda, Klasa i Era model.


### 2.1 Arhitektura aplikacije

![Arhitektura aplikacije](https://github.com/foivz/r18061/blob/master/Slike/ArhitekturaAplikacije.png)

Za aplikaciju MobiFinance odlučili smo se za troslojnu arhitekturu. Troslojna arhitektura se sastoji od tri sloja: Prezentacijski sloj, Sloj poslovne logike, Sloj podataka. Prezentacijski sloj (eng. Presentation Layer) je sloj s kojim korisnik ima vizualnu interakciju. Služi da bi korisniku na intuitivan i efikasan način prikazali ono što mu je potrebno za izvršavanje zadatka. Sastoji se uglavnom od formi na koje su postavljeni elementi koji služe za prikaz podataka poput Datagridviewa, i unos podataka poput ComboBox, TextBox i Button. Pomoću tih akcija komunicira sa slojem poslovne logike (Business layer) kojem prosljeđujemo parametre. Business layer sadrži svu logiku potrebnu za obradu podataka koje prima iz prezentacijskog a i iz sloja podataka. Ovaj sloj također sadrži i logiku za spajanje sloja podataka sa prezentacijskim slojem. Sloj podataka (eng. Data layer) je sloj koji nam omogućuje spajanje sa bazom podataka. Omogućuje nam da šaljemo upite bazi, te upisujemo i ažuriramo nove podatke. U našem slučaju riječ je o MySQL bazi. Neke od prednosti ovakve arhitekture je visoka skalabilnost,  niska međuzavisnost slojeva, efikasnost za razvoj i održavanje. Skalabilno je jer se na primjer, uz veću potrebu za kapacitetom korisnika se sloj podataka može povećati bez da se mijenjaju drugi slojevi. Pošto su slojevi odvojeni, efikasnija je i za razvoj jer se različiti timovi mogu baviti drugim slojem. Kad je potrebno napraviti promjenu na aplikaciji, kod je manje zamršen pa je i održavanje lakše.

## 2.2 Dijagram slučajeva korištenja

U dijagramu slučajeva korištenja, definirali smo sve slučajeve korištenja, tj sve korisničke zahtjeve koje smo dobili od naručitelja aplikacije. Ovim dijagramom smo pokazali sve zahtjeve korisnika te kako su oni međusobno povezani i kako utječu jedni na druge. Kao što smo već prije naveli korisničke zahtjeve, oni su vezani za olakšavanje u radu djelatnicima u banci. Funkcionalnosti koje slučajevi korištenja moraju imati su:

* Prijava, dodavanje, brisanje i ažuriranje zaposlenika
* CRUD operacije nad novim uslugama
* CRUD operacije nad klijentima
* Mjenjačnica i prikaz aktualne tečajne liste
* Izrada otplatne tablice i uplatnice kredita
* Otvaranje računa i usluga
* Pregled računa i statusa klijenta

Evo kako smo te izradili u dijagramu slučajeva korištenja:

![Dijagram slučajeva korištenja](https://github.com/foivz/r18061/blob/master/Slike/UseCase.jpg)



## 2.3 Dijagram aktivnosti
Pomoću diagrama aktivnosti ćemo prikazati kako će se odvijati aktivnosti vođene unutarnjom logikom procesiranja. Ovim dijagramima se ne prikazuju detaljno sve aktivnosti unutar nekog procesa. Ovaj dijagram služi za prikazivanje stanja i prijelaza između stanja, a ta stanja nazivamo aktivnostima, a svaki od tih prijelaza mora imati početak i završetak u nekom stanju, ne mogu se nalaziti u nekom stanju između.

### 2.3.1 Sustav za otvaranje zahtjeva otvaranja računa i usluga

Zaposlenik aktivira prikaz forme za dodavanje novih usluga za određenog klijenta , te mu se ista prikazuje na ekranu te se prilikom učitavanja istoimene forme iz baze podataka preko upita dohvaća popis svih klijenata čiji se rezultat nakon izvršenja upita sprema u listu podataka te se popis ispisuje na DataGrid kontroli. Zatim djelatnik iz DataGrida odabire jednog klijenta i vrstu usluge sa padajućeg izbornika( engl. Combobox), te pritisne na gumb dalje. Nakon odabira podataka klijentu se otvara nova forma za unos podataka za odabranu uslugu. Izbor za odabrane usluge je sljedeći:
1.	Račun
2.	Štednja
3.	Kredit

Ako je opcija usluge Račun unosimo IBAN računa te odabiremo vrstu računa koja može biti žiro ili tekući. Kod vrste računa unosimo godišnju kamatu za održavanje računa, te dozvoljeni minus. U slučaju ako je vrsta računa Žiro tada moramo paziti da ne smije biti dozvoljenog minusa. Nakon što se unesu uspješni podaci otvara se MessageBox sa porukom o uspješnom unosu te nakon što je zaposlenik  potvrdi podaci se spremaju u bazu te se forma zatvara.
 
![sad](https://github.com/foivz/r18061/blob/master/Slike/prvia.png)
Slika 1. Dijagram slučaja ako je odabrana opcija "Račun"

U slučaju odabira usluge štednja otvara se forma sa prikazom unosa podataka za štednju. Tu imamo opcije unosa preko textboxova podataka kao što su  kamatna stopa, valuta štednje, datum početka, rok oročenja i kratak opis. Prilikom upisa moramo provjeriti da kamatna stopa, iznos uplate i rok oročenja nesmiju biti manji od nule. Nakon uspješnog unosa podaci se spremaju u bazu podataka te se javlja poruka o uspješnom unosa, te se forma zatvara.

![Opcija 2](https://github.com/foivz/r18061/blob/master/Slike/Otvaranje%20nove%20%C5%A1tednje.png)

U slučaju odabira usluge kredit, otvara se forma sa podacima sa unosom kredita. Iz baze podataka dohvaćamo podatke potrebne za izračun algoritma za procjenu kreditne sposobnosti korisnika čiji je rezultat prikazan na progressbaru. Zaposlenik ima odluku za status zahtjeva za kredit.  Na formi se nalaze polja za unos u obliku Textboxova  za unos vrijednosti kredita, datuma početka otplate i kamatne stope. Nakon pritiska na gumb za potvrdu u slučaju ako su podaci neispravne vrijednosti javlja se poruka o krivom unosu. Ako su podaci ispravni forma se zatvara i podaci se spremaju u bazu podataka.


### 2.3.2 Sustav za izradu otplatne tablice kredita

Na samome početku zaposlenik aktivira prikaz forme za prikaz otplatne tablice, te mu se ista prikazuje na ekranu. Prilikom samog učitavanja forme upit iz baze dohvaća popis svih kredita i pohranjuje im nazive u padajući izbornik. Nakon toga korisnik odabire kedit te krećemo sa izračunavanjem otplatne tablice odabranog kredita.Prov se izračuna rekurzivna kamatna stopa te prema njoj i anuitet te se pomoću njih izračunavamo vrijednosti kamate razdoblja, ostatka duga, otplatne kvote, te otplaćenog dijela duga onoliko puta kolika je vrijednost roka otplate. Dok je brojač manji od broja otplate izračunavamo navedene vrijednosti te ih pohranjujemo u listu otplatne tablice. Nakon toga pohranjujemo izračunate vrijednosti pohranjujemo u listu koju prikazujemo na datagridViewu. Zatim korisnik ima mogućnost odabrati ispis otplatne tablice. Ako se odluči za odabir navedene naredbe odabire vrstu radnje te se ona izvrši(u slučaju izvoza u .pdf datoteku generira se na računalu).Ako se ne odluči za ispis podataka može zatvoriti formu te se dealociraju svi objekti i završava se rad sa funkcionalnošću.

![aktivnost](https://github.com/foivz/r18061/blob/master/Slike/Aktivnost%20pravi.jpg)

### 2.3.3 Sustav za izradu uplatnice rate kredita

Kod samog učitavanja forme FrmKreditiKorisnika u modulu baze podataka se šalju prema bazi podataka popis svih korisnika u bazi podataka.Baza podataka izvršava upit te vraća modulu rezultat upita. Modul vraća rezultat upita aplikaciji, te ga sama aplikacija sprema u listu te se rezutat prikazuje zaposleniku u datagrid-u. Zatim zaposlenik ima mogućnost odabrati korisnika, te se zatim modul pošalje bazi podataka upit za dohvaćanje svih aktivnih kredita odabranog klijenta/korisnika naše banke. Zatim slijedi odabir kredita ako postoje za prethodno odabranog klijenta, a ako klijent nema aktivnih kredita pristiskom na dugme za generiranje uplatnice će se javiti Messagebox sa porukom neuspjeha. Ako klijent posjeduje aktivne kredite onda se otvara forma FrmGotovaUplatnica. Novoj formi preko konstruktora proslijedimo odabrani kredit i klijenta, te se zatim računaju rekurzivna kamatna stopa, anuitet, anuitetu se decimalna točka zamjenjuje sa praznim stringom te se pomoću ovih parametara i još dodatnih generira PDF417 QR kod koji se zajedno sa prethodnim podacima prikazuje na uplatnici.

![AktivnostGeneriranjaUplatnice](https://github.com/foivz/r18061/blob/master/MobiFinanceGeneriranjeUplatniceActivity.jpg)

### 2.3.4 Sustav za pregled računa i usluga klijenata

Zaposlenik pokreće prikaz forme frmPregledKlijenata. Nakon što se forma inicijalizira šalje se upit bazi za vraćanje svih klijenata. Baza vraća rezultat upita te se informacije pojedinog klijenta premaju u objekt tipa Klijent, koji se dodaju u listu tipa Klijent. Zatim se pokreće rutina za prikaz svih klijenata, koja će sve klijente iz liste klijenata staviti u dgvKlijenti (datagridview). Korisnik ima mogućnost filtriranja tj pretraživanja pojedinog klijenta. Ulazni podatci su naziv, kojeg unosi u txtNazivKorisnika tipa TextBox, te tip korisnika, kojeg odabire sa padajućeg izbornika cbTipKorisnika tipa ComboBox. Nakon toga pritiskom na btnFiltriraj tipa button prikazat će se svi klijenti koji zadovoljavaju ovaj uvijet. Korisnik može i osvježiti  prikaz pritiskom na btnOsvježi tipa button, u kojem slučaju se ponovno pokreće upit bazi za vraćanje svih klijenata iz baze, spremanje u listu klijenata i ponovni prikaz. Pritiskom na gumb za zatvaranje forme, ona se zatvara te se dealociraju svi objekti koje je stvorila.

![Dijagram aktivnosti pregled](https://github.com/foivz/r18061/blob/master/Slike/Pregled%20racuna%20i%20usluga%20aktivnosti.jpg)

## 2.4 Dijagram slijeda

U dijagramima smo detaljno opisali koje se poruke i radnje obavljaju između zaposlenika i sustava prilikom korisničkog zahtjeva za nekom funkcionalnošću danog sustava, tj. Naše aplikacije MobiFinance. U dijagramima koje ćemo sada navesti, slijedno se može pratiti kako se pojedine poruke izmjenjuju unutar sustava te kako se ispunjava korisnički zahtjev po koracima koji su ovim dijagramima detaljno objašnjeni.


### 2.4.1 Sustav za otvaranje zahtjeva otvaranja računa i usluga

Poruke se u ovome dijagramu slijeda izmjenjuju između zaposlenika, aplikacije, modula za bazu podataka i same baze podataka. Na samome početku korisnik pošalje zahtjev da pokrene frmOtvaranjeUsluga. Aplikacija inicijalizira formu te je zatim i prikaže. Zatim modul za bazu podataka šalje bazi podataka upit za dohvaćanje popisa svih korisnika. Baza podataka izvršava upit te vraća modulu rezultat upita. Modul vraća rezultat upita aplikaciji, te ga sama aplikacija sprema u listu te se rezutat prikazuje korisniku u DataGridu. Zatim zaposlenik odabere opciju za novu uslugu, u ovome primjeru će to biti novi račun te aplikacija prikazuje formu frmRacun. Zatim korisnik unosi zadane unose te aplikacija provjerava unos. Ako je unos neispravan javja se poruka greške. Ako su podaci dobro unešeni aplikacija započinje pohranjivanje novog računa prema modulu. Zatim modul šalje upit za otvaranje novog računa te nakon što ga baza primi i izvrši vraća rezultat upita prema modulu. Modul dohvaća rezultat upita te ga vraća prema modulu. Aplikacija vraća poruku uspjeha te se forma frmRacun zatvara i dealociraju se objekti.

![sada](https://github.com/foivz/r18061/blob/master/Slike/Otvaranje%20novog%20ra%C4%8Duna222.png)



### 2.4.2 Sustav za izradu otplatne tablice kredita

Poruke se u ovome dijagramu slijeda izmjenjuju između zaposlenika, aplikacije, modula za bazu podataka i same baze podataka. Na samome početku zaposlenik pošalje zahtjev da pokrene FrmOtplatnaTablica. Aplikacija inicijalizira formu te je zatim i prikaže. Zatim modul za bazu podataka šalje bazi podataka upit za dohvaćanje popisa svih kredita. Baza podataka izvršava upit te vraća modulu rezultat upita. Modul vraća rezultat upita aplikaciji, te ga sama aplikacija sprema u listu te se rezutat prikazuje zaposleniku u padajućem izborniku. Odabirom kredita pokreće se izračun parametara otplatne tablice. Parametri rekurzivna kamatna stopa i anuitet se izračunavanju prije na početku, dok se ostatak duga,kamata razdoblja otplatna kvota kredita, objekt otplatne tablice i dodavanje objekta u listu vrši u petlji.Zatim se podaci pohranjeni u listi prikazuju u datagridViewu. Zaposlenik može odabrati ispis datagridviewa u obliku u kojem mu se ponudi. Nakon odabira operacija se izvrši te se ispisuje poruka o uspjehu. Zaposlenik zatvara formu te se pritom dealociraju svi objekti. 

![SlijedOtplate](https://github.com/foivz/r18061/blob/master/Slike/dijagramSlijedaOtplatna.jpg)


### 2.4.3 Sustav za generiranje uplatnice rate kredita

Poruke se u ovome dijagramu slijeda izmjenjuju između zaposlenika, aplikacije, modula za bazu podataka i same baze podataka.Na samome početku zaposlenik pošalje zahtjev da pokrene FrmOtplatnaTablica. Aplikacija inicijalizira formu te je zatim i prikaže. Zatim modul za bazu podataka šalje bazi podataka upit za dohvaćanje popisa svih klijenata iz baze podataka. Baza podataka izvršava upit te vraća modulu rezultat upita. Modul vraća rezultat upita aplikaciji, te ga sama aplikacija sprema u listu te se rezutat prikazuje zaposleniku u datagridView-u. Zaposlenik odabirom klijenta pokreće slanje zahtjeva za dohvat svih kredita izabranog korisnika prema modulu baze podataka. Modul zatim prema bazi podataka pošalje upit koji se u bazi i obradi. Baza vraća modulu rezultat upita, te taj rezultat biva vraćen prema aplikaciji, te se rezultat pohranjuje u listu, te biva zaposleniku prikazan u dataGridView-u. Zatim zaposlenik ima mogućnost odabrati kredit, te pritiskom na gumb otvara formu sa ispunjenom uplatnicom. Zatim se izračuna rekurzivna kamatna stopa, te zatim i anuitet, uredi se zapis anuiteta pogodan za potrebe barcoda PDF417 , te se zatim generira barcode tipa PDF417. Zatim se zapisi prikazuju zaposleniku. Zatim zaposlenik zatvara formu FrmGotovaUplatnica, te zatim pokreće zatvaranje FrmKreditiKorisnika i time završava sa radom.

![DijagramSlijedaUplatnicu](https://github.com/foivz/r18061/blob/master/DijagramSlijedaGeneriranjeUplatnice.jpg)

### 2.4.4 Sustav za pregled računa i usluga klijenata

U dijagramu slijeda se poruke šalju između zaposlenika, aplikacije, koda za pristup bazi i bazi podataka. Prvo Zaposlenik otvara formu, što šalje poruku da se inicijalizira forma za pregled korisnika. Nakon tog se ta forma i prikazuje, nakon čega aplikacija šalje poruku za dohvat svih klijenata. Nakon što kod za pristup bazi podataka dobije tu poruku, šalje samoj bazi upit, te kad se on izvrši se rezultat vraća istim putem nazad u kod za pristup bazi, te u posljetku u aplikaciju gdje se on sprema u listu klijenata. Nakon tog lista se ispisuje na ekran uz pomoć dataGridView-a. Zaposlenik može pretraživati klijente po imenu i po tipu, te nakon što to popuni i klikne button Filtriraj, šalje se signal aplikaciji koja će filtrirati taj dataGridView na bazi tog unosa. Ukoliko zaposlenik pritisne button Osvježi, ponovno se šalje upit bazi koji traži sve klijente, te se na jednak način vraća nazad, sprema i upisuje u dataGridView. Kad je korisnik gotov i zatvori formu, aplikacija dealocira objekte forme.

![Dijagram slijeda pregled računa](https://github.com/foivz/r18061/blob/master/Slike/Pregled%20racuna%20i%20usluga%20sequence2.jpg)

## 2.5 Dijagram klasa
Dijagram klasa prikazuje koncept u kojem se nalazi skup objekta slične strukture, ponašanja i veza, dok klasa označava opis skupa objekata koji dijele iste atribute, operacije odn. metode, veze i semantiku. U dijagramu klasa pokazat ćemo koje sve klase koristimo sa svim pripadnim atributima, metodama i vezama u aplikaciji PharmaCure. Veze koje smo napravili smo koristili, ili zaključili preko osnovnih zahtjeva funkcionalnosti. Očekuje promjene u budućnosti koje ćemo vidjeti kroz programiranje aplikacije.

![Dijagram klasa](https://github.com/foivz/r18061/blob/master/Slike/DijagramKlasa.jpg)

## 2.6 ERA model

Ovdje prikazujemo ERA model. To je model podataka koji ćemo koristiti u našoj aplikaciji.

![ERA_model](https://github.com/foivz/r18061/blob/master/eraFinalna.jpg)

### 3. Ostali Artefakti
 
#### 3.1 Sposobnost Dorade
Svi blokovi koda unutar klasa su komentirani. To znači da je mogućnost dorade i snalaženja u kodu pojednostavljena.

#### 3.2 Sigurnost
Baza se nalazi na odvojenom serveru. Osim te baze postoji backup baza podataka na računalu developera.

#### 3.3 Prenosivost
Uz aplikaciju napravljen je i setup, što bi značilo da je korisniku aplikacije omogućena instalacija softwarea na bilo kojem računalu koje podržava ovu aplikaciju. Sistemske zahtjeve možete pronaći iznad.