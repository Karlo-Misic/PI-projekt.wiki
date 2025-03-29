<a name="Opis_slucajeva_koristenja"></a>
# 2.1. Opis slučajeva korištenja

Na slici 1 prikazan je dijagram slučajeva korištenja sa svim funkcionalnim zahtjevima koji se nalaze u specifikaciji korisničkih zahtjeva. Lista funkcionalnih zahtjeva:


1. Sustav će omogućiti zaposlenicima definiranje vozne linije (FZ-1).
2. Sustav će omogućiti praćenje lokacije autobusa na razini stanica (FZ-2).
3. Sustav će omogućiti strukturirani ispis informacija (FZ-3).
4. Sustav će omogućiti prikaz autobusnih linija i voznog reda na autobusnim stanicama (FZ-4).
5. Sustav će omogućiti putnicima kupovinu karata preko kioska na autobusnim stanicama (FZ-5).
6. Sustav će omogućiti zaposlenicima definiranje autobusnih stanica (FZ-6).
7. Sustav će omogućiti zaposlenicima definiranje vozila u voznom parku poduzeća (FZ-7).
8. Sustav će omogućiti putnicima dobivanje informacija o putovanju do željene odredišne stanice (FZ-8).
9. Sustav će omogućiti analizu korisničkog iskustva putem anketa (FZ-9).
10. Sustav će omogućiti zaposlenicima definiranje voznog reda (FZ-10).
11. Sustav će omogućiti pristup samo autentificiranim korisnicima (FZ-11).

Definiranje vozne linije (FZ-1): Zaposlenici mogu definirati specifične rute ili linije koje autobusi prate. To uključuje određivanje stajališta, vremena polaska i dolaska.

Praćenje lokacije autobusa (FZ-2): Sustav omogućuje praćenje lokacije svakog autobusa u stvarnom vremenu na razini stanica. To omogućuje putnicima da znaju kada autobus dolazi na njihovu stanicu. 

Strukturirani ispis informacija (FZ-3): Sustav pruža mogućnost ispisivanja informacija u strukturiranom formatu, što olakšava pregled i razumijevanje podataka, poput voznih redova, voznih linija ili informacije o voznom parku. 

Prikaz autobusnih linija i voznog reda (FZ-4): Na autobusnim stanicama prikazuju se informacije o dostupnim linijama i voznom redu kako bi putnici mogli planirati svoje putovanje. 

Kupovina karata preko kioska (FZ-5): Putnici mogu kupiti karte putem kioska na autobusnim stanicama, što omogućuje jednostavniji pristup prijevozu.

Definiranje autobusnih stanica (FZ-6): Zaposlenici mogu definirati lokacije i karakteristike autobusnih stanica, uključujući informacije o stajalištima i infrastrukturi.

Definiranje vozila u voznom parku (FZ-7): Zaposlenici mogu uređivati ili dodavati nova vozila, vozila koja su dio voznog parka poduzeća, uključujući informacije o modelima, kapacitetima i održavanju. 

Informacije o putovanju do odredišne stanice (FZ-8): Putnici mogu dobiti informacije o najboljem načinu putovanja do željene stanice, uključujući preporučene rute i vrijeme putovanja. 

Analiza korisničkog iskustva putem anketa (FZ-9): Sustav omogućuje prikupljanje povratnih informacija od korisnika putem anketa kako bi se analiziralo korisničko iskustvo i identificirali potencijalni problemi ili poboljšanja. 

Definiranje voznog reda (FZ-10): Zaposlenici mogu definirati vožnje i raspored voznog reda za autobuse, što omogućuje organizaciju i planiranje ruta.

Autentifikacija korisnika (FZ-11): Korisnici moraju proći autentifikaciju (kao što je unos korisničkog imena i lozinke) kako bi pristupili sustavu. Ovo osigurava siguran pristup samo ovlaštenim korisnicima.

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/UC1.jpg" alt="Slika 1. Use Case dijagram" width="800">
</p>
<p align="center">Slika 1. Use Case dijagram</p>

Većina slučajeva korištenja zahtjeva prijavu u sustav od strane zaposlenika (FZ-11), kada se zaposlenici prijave u sustav mogu koristiti veliku količinu slučajeva korištenja kao što su: definiranje vozne linije (FZ-1), definiranje voznog reda (FZ-10), definiranje vozne stanice (FZ-6), ispis strukturiranog izvještaja (FZ-3), definiranje voznog parka poduzeća (FZ-7), pružanje putnicima informacije o putovanju (FZ-8) i praćenje lokacije vozila (FZ-2). Dok kod kupnje karata na kiosku korisnik ne treba prijavu u sustav (FZ-5), prikaz linija voznog reda na stanicama isto ne treba prijavu u sustav pošto je zaposlenik već ispisao strukturirani izvještaj voznog reda i sada ga ima u fizičkom „papirnatom“ obliku.

<a name="Specifikacija_slucaja_koristenja_definiranje_voznog_reda"></a>
# 2.2. Specifikacija slučaja korištenja definiranje voznog reda

## 2.2.1. Detaljna specifikacija UC1

Naziv | Definiranje voznog reda |
--- | --- |
Kartki opis | Zaposlenici moraju imati mogućnost digitalno definirati i ažurirati vozni red za autobusne linije kako bi putnici imali točne informacije o rasporedu dolaska autobusa. |
Sudionici | Zaposlenici |
Okidači | Zaposlenik pristupa funkciji za definiranje voznog reda. |
Preduvjet | Zaposlenik je prijavljen u sustav. |
Stanje sustava nakon uspješnog izvršenja | Zaposlenik je uspješno definirao vozni red za određenu autobusnu liniju. Dodan je novi vozni red među ostale vozne redove. Zaposlenik je uspješno ažurirao postojeći vozni red. |
Iznimke | Radnik je krivo definirao vozni red. |
Stanje sustava nakon pojave iznimke | Sustav prikazuje poruku da se dogodila greška prilikom definiranja voznog reda. Prikazuje radniku kod kojeg polja za unos je problem. |
Standardni procesi | (1) Zaposlenik odabire funkciju za definiranje voznog reda. (2) Sustav prikazuje opcije za odabir autobusne linije i unos ili ažuriranje voznog reda. (3) Zaposlenik unosi ili ažurira vozni red za odabranu autobusnu liniju. (4) Zaposlenik potvrđuje definiranje ili ažuriranje voznog reda. (5) Sustav potvrđuje uspješno definiranje ili ažuriranje voznog reda. |
Alternativni procesi | (A) Brisanje voznog reda: (1 – 2) Kao i standardni proces, (3') Zaposlenik briše vozni red, (4') zaposlenik potvrđuje brisanje, (5´) Sustav potvrđuje uspješno brisanje voznog reda. | 
. | (B) Odustajanje od definiranja voznog reda: (1 – 2) Kao i standardni proces, (3') Zaposlenik odustaje od definiranja voznog reda, (4' - 5') Sustav zatvara formu bez spremanja promjena. |
. | (C) Postojeći vozni red: (1 – 2) Kao i standardni proces, (3') Zaposlenik je definirao već postojeći vozni red, (4') Sustav pokazuje poruku greške. |

## 2.2.2. Skice ekrana uključenih u UC1

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/vozni%20red.PNG" alt="Slika 2. Skica 1 definiranje voznog reda" width="800">
</p>
<p align="center">Slika 2. Skica 1 definiranje voznog reda</p>

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/vozni%20red%20%2B.PNG" alt="Slika 3. Skica 2 definiranje voznog reda" width="800">
</p>
<p align="center">Slika 3. Skica 2 definiranje voznog reda</p>

Prikaz skica za definiranje voznog reda. Zaposlenik može u bilo kojem trenutku odustati od akcije. Zaposlenik ima listu linija koje se mogu urediti ili obrisati. Ako zaposlenik želi definirati novi vozni red postoji gumb za dodavanje novog voznog reda. Kada zaposlenik pritisne gumb za dodavanje otvara se novi prozor za unos voznog reda određene linije. Zaposlenik može unositi naziv linije, prva i završnu stanicu, vrijeme početka i završetka.

## 2.2.3. Dijagram slijeda UC1

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Sequence%20Diagram1.jpg" alt="Slika 4. Definiranje voznog reda (dijagram slijeda)" width="800">
</p>
<p align="center">Slika 4. Definiranje voznog reda (dijagram slijeda)</p>

Zaposlenik se prijavljuje u sustav unosom korisničkog imena i lozinke. Sustav provjerava korisničke podatke i šalje povratnu informaciju o uspješnosti prijave. Sustav prikazuje opcije za odabir definiranja. Zaposlenik odabire željenu opciju. Sustav dohvaća već postojeće vozne redove iz baze i prikazuje ih zaposleniku. Zaposlenik može urediti postojeći vozni red, definirati novi vozni red ili obrisati postojeći vozni red. Nakon unosa nove voznog reda sustav provjerava da li u bazi postoji isti vozni red. Ako ne postoji upisuje se u bazu voznih redova, a ako postoji zaposlenik dobiva poruku koja ga obavještava o tome. Zaposlenik se na kraju odjavljuje iz sustava.

## 2.2.4. Dijagram aktivnosti UC1

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Activity%20Diagram1.jpg" alt="Slika 5. Definiranje voznog reda (dijagram aktivnosti)" width="800">
</p>
<p align="center">Slika 5. Definiranje voznog reda (dijagram aktivnosti)</p>

Zaposlenik pokreće proces prijave u sustav. Nakon prijave, odabire definiranje voznog reda, nakon odabira sustav dohvaća sve vozne redove iz tražene domene. Zaposlenik ima mogućnost odabira definiranja novog voznog reda ažuriranja postojećih voznih redova ili brisanja voznog reda. Ako zaposlenik odabere definiranje ili ažuriranje voznog reda, sustav mu prikazuje formu za unos ili izmjenu podataka. Prije nego što se promjene spremaju, zaposleniku se postavlja pitanje je li siguran u promjene koje želi napraviti. Ako zaposlenik potvrdi promjene, sustav ih sprema u bazu podataka. Nakon spremanja, sustav prikazuje novi vozni red s dodanim/ažuriranim podacima. Sustav prikazuje novi vozni red. Zaposlenik pregledava vozni red i uvjerava se da je definiran prema njegovim uputama.


## 2.2.5. Dijagram klasa UC1

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Class%20Diagram1.jpg" alt="Slika 6. Definiranje voznog reda (dijagram klasa)" width="800">
</p>
<p align="center">Slika 6. Definiranje voznog reda (dijagram klasa)</p>

Zaposlenik ispunjava formu za prijavu u sustav. Sustav dohvaća i uspoređuje podatak u bazi registriranih zaposlenika. Ako su korisnički podaci ispravni zaposlenik ima pristup definiranju voznog reda kao i ostalim vrstama definiranja (vozna linija, vozni park). Greška sadrži kod greške, opis greške i vrijeme kada se greška pojavila. Greška pomaže zaposleniku da ispravi nepravilnosti u definiranju voznog reda. Baza_podataka (vozni_red) sadrži sve glavne podatke o postojećim voznim redovima.

<a name="Specifikacija_slucaja_koristenja_strukturirani_ispis_informacija"></a>
# 2.3. Specifikacija slučaja korištenja strukturirani ispis informacija

## 2.3.1. Detaljna specifikacija UC2

Naziv | Strukturirani ispis informacija|
--- | --- |
Kartki opis | Omogućuje generiranje strukturiranih izvještaja o voznom parku, stanicama, linijama i voznom redu. |
Sudionici | Zaposlenici |
Okidači | Zaposlenik odabire opciju za generiranje izvještaja. |
Preduvjet | Zaposlenik je prijavljen u sustav. |
Stanje sustava nakon uspješnog izvršenja | Generiran je strukturirani izvještaj prema definiranim kriterijima. |
Iznimke | Nedostatak podataka za generiranje izvještaja. |
Stanje sustava nakon pojave iznimke | Sustav prikazuje poruku o nedostatku podataka i upućuje korisnika na potrebne akcije. |
Standardni procesi | (1) Zaposlenik odabire opciju za generiranje izvještaja, (2) Definira kriterije izvještaja (vozni park, stanice, linije, vozni red), (3) Generira izvještaj, (4) Pregleda izvještaj, (5) Sprema ili ispisuje izvještaj. |
Alternativni procesi | (A) Nedostatak podataka: (1) Kao standardni proces, (2') Sustav prikazuje poruku o nedostatku podataka, (3') Korisnik ažurira kriterije izvještaja, (4') Generira izvještaj, (5') Pregleda i sprema ili ispisuje izvještaj. | 
. | (B) Odustajanje od izrade izvještaja: (1) Kao standardni proces, (2') Zaposlenik odustaje od definiranja kriterija izvještaja i izlazi iz sustava. |
. | (C) Promjena definiranih kriterija izvještaja: (1) Kao standardni proces, (2') Zaposlenik mijenja definirane kriterije izvještaja, (3') Generira izvještaj prema novim kriterijima, (4') Pregleda i sprema ili ispisuje izvještaj. |

## 2.3.2. Skice ekrana uključenih u UC2

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/strukturni_ispis.png" alt="Slika 7. Strukturirani ispis izvještaja" width="800">
</p>
<p align="center">Slika 7. Strukturirani ispis izvještaja</p>

Skica ekrana za strukturirani ispis odabranog izvještaja. Na skici se vidi da zaposlenik može odabrati vrstu izvještaja koju želi ispisati. Kada zaposlenik odabere koji izvještaj želi tablica poprima nove vrijednosti. Zaposlenik može odustati od ispisa u svakom trenutku.

## 2.3.3. Dijagram slijeda UC2

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Strukturirarni%20izvjestaj%20(dijagram%20slijeda).jpg" alt="Slika 8. Strukturirani ispis izvještaja (dijagram slijeda)" width="800">
</p>
<p align="center">Slika 8. Strukturirani ispis izvještaja (dijagram slijeda)</p>

Zaposlenik se prijavljuje u sustav tako što unosi korisničko ime i lozinku u TextBox, nakon unosa pritišće gumb za prijavu, sustav provjerava korisničke podatke. Sustav prikazuje rezultate prijave, postoje dva ishoda prijava je uspješna i prijava je neuspješna. Sustav prikazuje izvješća. Zaposlenik odabire vrstu izvješća, na temelju odabira sustav dohvaća podatke iz baze podataka. Zaposlenik može u svakome trenutku odustati od ispisa. Ako se zaposlenik odluči da želi ispisati izvještaj. Sustav ponovno dobavlja samo taj traženi izvještaj i priprema ga za ispis. Sustav javlja porukom da se izvještaj ispisuje. Zaposlenik dobiva izvještaj o odjavljuje se sa sustava.


## 2.3.4. Dijagram aktivnosti UC2

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Strukturirani%20izvje%C5%A1taj%20(dijagram%20aktivnosti).jpg" alt="Slika 9. Strukturirani ispis izvještaja (dijagram aktivnosti)" width="800">
</p>
<p align="center">Slika 9. Strukturirani ispis izvještaja (dijagram aktivnosti)</p>

Zaposlenik pokreće proces prijave u sustav. Nakon prijave, odabire vrstu izvješća. Sustav dohvaća izvješća iz tražene domene. Zaposlenik odabire željeno izvješće za ispis. Pojavljuje se poruka potvrde koja pita zaposlenika da potvrdi da li stvarno želi ispis. U svakom trenutku zaposlenik može odustati i ispis se zatvara. Ako odabere da želi ispis, izvješće se dohvaća iz baze, pojavljuje se obavijest o ispisu, prikazuje se ispis. Na kraju, zaposlenik pregledava ispisani izvještaj.

## 2.3.5. Dijagram klasa UC2

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Dijagram%20klasa%20izvjestaj.jpg" alt="Slika 10. Strukturirani ispis izvještaja (dijagram klasa)" width="800">
</p>
<p align="center">Slika 10. Strukturirani ispis izvještaja (dijagram klasa)</p>

Izvještaj: Klasa koja omogućuje generiranje, pregledavanje, spremanje i ispisivanje strukturiranih izvještaja o voznom parku, stanicama, linijama i voznom redu. Atributi su: Vrsta_izvještaja: string[] - lista kriterija izvještaja (vozni park, stanice, linije, vozni red). 
Metode: postavi_kriterije(kriteriji: string[]): void: postavlja kriterije izvještaja. Generiraj_izvjestaj(): void: generira izvještaj prema definiranim kriterijima. Pregledaj_izvjestaj(): void: omogućuje pregled izvještaja. Spremi_izvjestaj(): void: sprema izvještaj. Ispisi_ivjestaj(): void: ispisuje izvještaj.

Greška: Klasa koja predstavlja iznimku koja se javlja kada nema dovoljno podataka za generiranje izvještaja. Atributi: poruka: string - poruka koja opisuje nedostatak podataka.
Metode: postavi_poruku(poruka: string): void: postavlja poruku o nedostatku podataka. Prikazi_poruku(): void: prikazuje poruku o nedostatku podataka.

Zaposlenik: predstavlja zaposlenika u sustavu. Atributi: Korisnicko_ime: string - korisničko ime zaposlenika za prijavu u sustav. Lozinka: string - lozinka zaposlenika za prijavu u sustav.
Metode: prijava(korisnicko_ime: string, lozinka: string): boolean: provjerava korisničko ime i lozinku te vraća true ako su ispravni, inače false. Ova klasa sadrži metodu za provjeru pravilnosti prijave u sustav.

Forma_za_prijavu sadrži: txtKorisnicko_ime koje se upisuje u TextBox, txtLozinku koja se isto upisuje u TextBox i gumb_za_prijavu koji služi za pokretanje metode load() : void i akcije login.

Klasa osoba: sadrži id tipa int, ime i prezime tipa string. Svi atributi i sve metode su javne (znak +).

<a name="Kompletan_dijagram_klasa"></a>
# 2.4. Kompletan dijagram klasa

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Kompletan%20dijagram%20klasa.jpg" alt="Slika 11. Kompletan dijagram klasa" width="800">
</p>
<p align="center">Slika 11. Kompletan dijagram klasa</p>

<a name="Kompletan_model_podataka_(ERA_dijagram)"></a>
# 2.5. Kompletan model podataka (ERA dijagram)

<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Entity%20Relationship%20Diagram1.jpg" alt="Slika 12. Kompletan model podataka (ERA dijagram)" width="800">
</p>
<p align="center">Slika 12. Kompletan model podataka (ERA dijagram)</p>

Korisnik: Tablica koja sadrži osnovne informacije o korisnicima sustava. Atributi: Id_korisnik (primarni ključ), ostali atributi kao što su ime, prezime, uloga. Veze: Povezan je s tablicama Putnik i Zaposlenik preko stranih ključeva Id_korisnik.
Putnik: Tablica koja sadrži informacije o putnicima. Atributi: Id_putnik (primarni ključ), Korisnik_id (strani ključ), Id_karta (strani ključ koji prikazuje kupnju karte na autobusnoj stanici). Veze: Povezan je s tablicom Korisnik preko stranog ključa Id_korisnik i tablicom Autobusna_stanica preko stranog ključa Id_putnik.
Zaposlenik: Tablica koja sadrži informacije o zaposlenicima. Atributi: Id_zaposlenik (primarni ključ), Id_korisnik (strani ključ), Radno_mjesto, Korisničko_ime i lozinka s kojim se zaposlenik prijavljuje u sustav. Veze: Povezan je s tablicom Korisnik preko stranog ključa korisnik_id.

Autobusna_stanica: Tablica koja sadrži informacije o autobusnim stanicama. Atributi: Id_stanica (primarni ključ), lokacija, broj_stanice, Id_karta. Veze: povezuje se s tablicom stanica_linija koja je slabi entitet između autobusna_stanica i vozna_linija.
Autobus: Tablica koja sadrži informacije o autobusima. Atributi: Id_autobus (primarni ključ), registracija, kapacitet i status. Veze: povezuje se s voznom linijom.
Vozna_linija: Tablica koja sadrži informacije o voznoj liniji autobusa. Atributi: Id_linja (primarni ključ), naziv, početna završna stanica, vrijeme početka i vrijeme završetka. Veze: povezna s tablicom Autobus i Vozni_red.
Vozni_red: Tablica koja sadrži informacije o voznim redovima za određenu voznu liniju. Atributi: Id_vozni_red (primarni ključ), Linija_id (strani ključ koji ukazuje na voznu liniju), Broj_autobusa. Veze: Povezana je s tablicom Vozna_linija preko stranog ključa Linija_id. Svaka vožnja u voznom redu pripada određenoj voznoj liniji.



