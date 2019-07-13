# Korisnička dokumentacija

## MobiFinance aplikacija

### Sadržaj

* [1. Uvod](#1-uvod)
  * [1.1 Korisnički podaci](#11-korisnički-podaci)
  * [1.2 Prijava](#12-prijava)
  * [1.3 Početni prikaz](#13-početni-prikaz)
* [2. Funkcionalnosti aplikacije](#2-funkcionalnosti-aplikacije)
  * [2.1 Izračun otplatne tablice kredita](#21-izračun-otplatne-tablice-kredita)
  * [2.2 Ispis otplatne tablice](#22-ispis-otplatne-tablice)
  * [2.3 Kreiranje uplatnice za otplatu kredita](#23-kreiranje-uplatnice-za-otplatu-kredita)
  * [2.4 Ispis generirane uplatnice](#24-ispis-generirane-uplatnice)


### 1. Uvod

Projekt je započet u sklopu kolegija Programsko inženjerstvo. Cilj aplikacije je olakšanje zaposlenicima rad u banci

#### 1.1 Korisnički podaci


**Korisničko ime : admin123**

**Lozinka: nozuledja123**

--------------------------------------------
#### 1.2 Prijava

Prilikom pokretanja aplikacije pokreće se početna forma koja zahtijeva unos korisničkog imena i lozinke. Ukoliko se upiše pogrešno korisničko ime ili lozinka, pojavi se poruka o grešci.

![Prijava](https://github.com/foivz/r18061/blob/master/Slike/PrijavaSlika.png)

#### 1.3 Početni prikaz

Ukoliko je unos dobar, otvara se izbornik forma dok se prethodna forma za prijavu zatvara. Pritiskom na gumb odjava vraćamo se na početnu formu "prijava". Osim gumba za odjavu na formi "izbornik" imamo ostale gumbe preko kojih pristupamo funkcionalnostima aplikacije.

![Početni zaslon](https://github.com/foivz/r18061/blob/master/Slike/IzbornikPo%C4%8Detna.png)

## 2. Funkcionalnosti aplikacije

#### 2.1 Izračun otplatne tablice kredita

Pritiskom zaposlenika na gumb koji sadržava opciju "Otplatna Tablica" otvara se forma koja u padajućem izborniku sadrži nazive svih kredita, te nakon odabira kredita se u datagridViewu prikazuje izračunata otplatna tablica. Pritiskom na gumb "Printanje" tablicu je moguće ispisati/prebaciti u drugi format, ali o tome ćemo više u nastavku,a odabirom na dugme u gornjem lijevom kutu se vraćamo na glavnu formu.

![Otplatna](https://github.com/foivz/r18061/blob/master/Slike/OtplatnaTablicaFormaPrikaz.png)

#### 2.2 Ispis otplatne tablice

Kao što smo već u prethodnom poglavlju napomenuli pritiskom na gumb(kontrolu) "Printanje" dobivamo sljedeći zaslon: 

![Ispis](https://github.com/foivz/r18061/blob/master/Slike/PrintanjeSlika.png), te ako se odlučimo za opciju "Microsoft to PDF", što znači da smo se odlučili za ispis u .pdf format zapisa, pojavljuje nam se mogućnost odabira lokacije spremanja i davanjem imena zapisu.

![Odabir](https://github.com/foivz/r18061/blob/master/Slike/OdabirSLika1.png)

---------------------------------------------------------------------------------------------------

#### 2.3 Kreiranje uplatnice za otplatu kredita

Odabirom gumba/kontrole "Uplatnica" na glavnome izborniku, otvara nam se forma sa prikazom popisa svih klijenata i kredita odabranog klijenta. Zaposlenik promjenom odabira klijenta dobiva popis njegovih aktivnih kredita, što je vidljivo na sljedećoj slici:

![KreiditiKorisnika](https://github.com/foivz/r18061/blob/master/Slike/KreditiKorisnikaSlika.png)

Pritiskom na gumb/kontrolu sa desne strane dobivamo u novoj formi kreiranu uplatnicu sa ispunjenim podacima odabranog korisnika i kredita što je vidljivo na idućoj slici:

![Uplatnica](https://github.com/foivz/r18061/blob/master/Slike/UplatnicaSlika.png)

#### 2.4 Ispis generirane uplatnice

Odabirom gumba/komande "Izvoz" dobivamo na ekran "printviewDialog" u kojem imamo prikaz uplatnice. Pritiskom na sličicu pisača (printera) otvara nam se opcija za lokaciju spremanja i dodjelu naziva zapisa. Situacije su prikazane na sljedećim slikama:

![Uplatnica](https://github.com/foivz/r18061/blob/master/Slike/IspisUplatniceSlika123.png)

Te zatim kao što smo već i spomenuli odaberemo lokaciju i naziv fajla:

![Dialog](https://github.com/foivz/r18061/blob/master/Slike/PrintanjeUplatniceSlika.png)