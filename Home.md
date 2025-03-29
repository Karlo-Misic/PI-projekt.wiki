<a name="Uvod"></a>
# 1. UVOD
## 1.1.Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za sustav namijenjen upravljanju gradskim prijevozom putnika. Specifikacija zahtjeva je izrađena na temelju zadanih korisničkih zahtjeva. Dokument je namijenjen svim članovima uprave, projektnim menadžerima, dizajnerima i razvojnom timu. Osim kao podloga za daljnji razvoj softverskog rješenja, ovaj dokument ima i svrhu ugovora između naručitelja (gradski autobusi Varaždin) i izvođača (odabranog poduzeća), pa ciljana skupina čitatelja uključuje i naručitelje.<br><br>
Sama struktura dokumenta se temelji na predlošku definiranom u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.<sup>1</sup>
## 1.2.Opseg
Softversko rješenje nazvano Digitalizirani sustav za upravljanje gradskim prijevozom je nadogradnja postojećeg sustava upravljanja autobusnim prijevozom. Gradski autobusi Varaždin jedan su od glavnih načina prijevoza gradom ili okolicom grada Varaždina. Veliki broj putnika upotrebljava gradski prijevoz. Zbog toga je izuzetno važno održavati kvalitetu usluge prijevoza na visokoj razini. Prvi problem koji se javlja je taj što zaposlenici gradskog prijevoza Varaždin koriste isključivo papir. Rješenje ovog problema bi bilo da se digitalizira poslovanje. Zaposlenici bi bili zaduženi da kroz sustav vozne linije i vozni red za svaku od njih. Zbog sigurnosnih razloga, u svakom trenutku je potrebno znati gdje se pojedini autobus nalazi. Mora se znati posljednja lokacija stanice na kojoj je autobus bio. Na sastancima se često raspravlja o linijama i voznom redu, u tu svrhu potrebno je imati mogućnost strukturiranog papirnatog ispisa, koji će sadržavati informacije o voznom parku, stanicama, linijama, voznom redu.
<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/Linija_2.PNG" alt="Slika 1 primjer strukturiranog ispisa linije 2 i njezinog voznog reda" width="800">
</p>
<p align="center">Slika 1 primjer strukturiranog ispisa linije 2 i njezinog voznog reda</p>
Stvari na koju se putnici najčešće žale je da na autobusnim stanicama ne vide jasno autobusne linije i prikaz voznog reda za linije koje prolaze tom stanicom. Varaždin nije tako veliki grad, putnik često treba donijeti odluku hoće li pričekati autobus ili krenuti pješice. Najčešći korisnici autobusnog prijevoza su umirovljenici. Tim korisnicima bi bilo izuzetno korisno moći na autobusnoj stanici dobiti informaciju kako doći do željene odredišne stanice. Ključnu karakteristiku koji putnici očekuju od prijevoza je točnost. DSUGP će omogućiti putnicima da putem kioska  na autobusnoj stanici kupe karte dok čekaju  na autobus, time će se ubrzati process ukrcavanja. Putnici će sami očitavati karte na čitaču postavljenom na ulazu u autobus. DSUGP-u će biti omogućeno praćenje broja putnika u autobusu. Jedan od izazova DSUGP-u je evidentiranje kada putnik izađe iz autobusa.

## 1.3.Definicije,akronimi i skraćenice
<ul>
<li><b>DSUGP</b> - digitalni sustav za upravljanje gradskim prijevozom.<br></li>
<li><b>Vozna linija</b> - unaprijed utvrđena ruta kojom autobus vozi, povezujući različite autobusne stanice .<br></li>
<li><b>Vozni red</b> - opisuje broj autobusa i vrijeme polazaka i dolazaka autobusa na stanicu.<br></li>
<li><b>Vozni park</b> - ukupan broja autobusa koji se koriste u gradskom prijevozu.<br></li>
<li><b>Čitač karata</b> - uređaj koji se nalazi na ulazu u autobus koji putnicima omogućuje da sami očitaju karte.<br></li>
<li><b>TCP/IP protokol</b> - skup komunikacijskih protokola koji omogućuju povezivanje mrežnih uređaja na internetu.<br></li>
<li><b>NFC</b> - tehnologija kratkog dometa koja omogućuje beskontaktno kartično plaćanje.<br></li>
<li><b>GPS</b> - mreža satelita i prijemnih uređaja koja omogućuje precizno određivanje lokacije na Zemlji.<br></li>
<li><b>API</b> - skup pravila ili protokola koji omogućuju softverskim aplikacijama međusobnu komunikaciju radi razmjene podataka i funkcionalnosti.<br></li>
<li><b>Web servis</b> - skup otvorenih protokola i standarda koji se koriste za razmjenu podataka između aplikacija ili sustava.<br></li>
<li><b>GDPR</b> - Opća uredba o zaštiti podataka (GDPR) najstroži je zakon o privatnosti i sigurnosti na svijetu. </li>
</ul>

## 1.4.Reference
1.	Kompletan popis autobusnih linija, dostupan na [kopija_finalno_linije_za_print_od_1-12-2021_64ed87414114d.pdf (varazdin.hr)](https://varazdin.hr/upload/2023/08/kopija_finalno_linije_za_print_od_1-12-2021_64ed87414114d.pdf)
2.	Bus-route Definition [Online]. Available: [Bus-route Definition & Meaning | YourDictionary](https://www.yourdictionary.com/bus-route)
3.	What does bus timetable mean? [Online]. Available: [What does bus timetable mean? (definitions.net)](https://www.definitions.net/definition/bus+timetable)
4.	Bus fleet definition [Online]. Available: [bus fleet definition | English definition dictionary | Reverso](https://dictionary.reverso.net/english-definition/bus+fleet)
5.	What is TCP/IP and How Does it Work? [Online]. Available: [TCP/IP: What is TCP/IP and How Does it Work? (techtarget.com)](https://www.techtarget.com/searchnetworking/definition/TCP-IP)
6.	NFC Guide: All You Need to Know About Near Field [NFC Guide: All You Need to Know About Near Field Communication (squareup.com)] [Online]. Available: https://squareup.com/gb/en/townsquare/nfc
7.	GPS [Online]. Available: [GPS (nationalgeographic.org)](https://education.nationalgeographic.org/resource/gps/)
8.	What Is an API (Application Programming Interface)? [Online]. Available: [What Is an API (Application Programming Interface)? | IBM](https://www.ibm.com/topics/api)
9.	What are Web Services? [Online]. Available: [What are Web Services? (tutorialspoint.com)](https://www.tutorialspoint.com/webservices/what_are_web_services.htm)
10.	What is GDPR, the EU's new data protection law? [Online]. Available: (https://gdpr.eu/what-is-gdpr/) [Online]. Available: (https://gdpr.eu/what-is-gdpr/)
11.	"830-1998 - IEEE Recommended Practice for Software Requirements Specifications." IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
12.	Dokument opisa problemske domene

## 1.5.Struktura dokumenta
U <b>poglavlju 2</b> DSUGP stavljamo u kontekst i opisujemo interakciju s korisnicima ali i drugim sustavima, softverskim rješenjima, hardverom, i komunikacijskim tehnologijama. Opisuju se glavne funkcije koje će softversko rješenje obavljati. Identificiraju se različite grupe korisnika. Navode se ograničenja koja utječu ili mogu utjecati na rast i razvoj softverskog rješenja. Zatim na kraju navode se pretpostavke i ovisnosti koje bi mogle utjecati na zahtjeve definirane u tekstu.<br><br>
U <b>poglavlju 3</b> definiramo funkcionalne zahtjeve za DSUGP koje opisuju funkcionalnosti softverskog rješenja, dovoljno detaljno da dizajnerima i razvojnom timu da započnu s osmišljavanjem i implementacijom rješenja, te testerima da osmisle testne slučajeve za softversko rješenje.<br><br>
U <b>poglavlju 4</b> definiramo nefunkcionalne zahtjeve za DSUGP pružajući smjernice koje dizajneri i razvojni tim trebaju uzeti u obzir prilikom osmišljavanja arhitekture, odabira implementacijskih tehnologija i pristupa.<br><br>
U <b>poglavlju 5</b> vizualno predočujemo interakcije korisnika s DSUGP-om tako da skiciramo grafičko korisničko sučelje.<br>

<a name="Opceniti_opisi"></a>
# 2. OPĆENITI OPISI
## 2.1.Perspektiva proizvoda
DSUGP nije potpuno neovisno i samostalno rješenje, već je integrirano u veći sustav gradskog prijevoza koji obuhvaća upravljanje vozilima, definiranje ruta i voznih redova, informacijski sustav za putnike. DSUGP može koristiti različite vanjske sustave i softvere kako bi pružio potrebne funkcionalnosti. To uključuje:
<ul>
<li>Bazu podataka za pohranu informacija o autobusima, linijama, stanicama i putnicima.<br></li>
<li>Operacijski sustav na kojem će se izvršavati softver.<br></li>
<li>Web servise i API-je za komunikaciju s vanjskim sustavima, poput sustava za prodaju karata ili informacijskog sustava za putnike.<br></li>
<li>Hardverske komponente kao što su čitači karte, senzori za praćenje lokacije autobusa te kiosci za prodaju karata.<br></li>
</ul>
DSUGP će koristiti određene komunikacijske tehnologije poput TCP/IP protokola za razmjenu podataka između komponenti sustava te NFC za očitavanje karata putnika i GPS tehnologije za praćenje lokacije vozila. Sučelja s vanjskim sustavima bit će definirana kako bi se osigurala kompatibilnost s drugim sustavima, dok će tehnološke značajke i protokoli biti odabrani u skladu s potrebama sustava te dostupnim tehnologijama.

## 2.2.Funkcije proizvoda
Budući korisnici softverskog rješenja DSUGP očekuju od softvera sljedeće mogućnosti:<br>
<ul>
<li>Praćenje lokacije svakog autobusa.<br></li>
<li>Ispis strukturiranih izvještaja o voznom parku, stanicama, linijama i voznom redu.<br></li>
<li>Jasan prikaz voznog reda i autobusnih linija na autobusnim stanicama.<br></li>
<li>Dostupnost informacija o dolasku autobusa i vremenu čekanja na stanicama.<br></li>
<li>Ubrzan procesa ukrcavanja putnika u autobus pomoću samostalnog očitavanja karti.<br></li>
<li>Praćenja broja putnika u autobusu.<br></li>
<li>Kupnje karata preko kioska na autobusnim stanicama.<br></li>
<li>Definiranje autobusnih stanica i vozila u voznom parku poduzeća.<br></li>
</ul>

## 2.3.Karakteristike korisnika
Korisnici koji će koristiti softversko rješenje DSUGP su zaposlenici gradskog prijevoza Varaždin. S obzirom na to da će svi zaposlenici koristiti softver na isti način i imati istu razinu prava. Od svakog zaposlenika prije upotrebe same aplikacije će biti zatraženo da se prijavi s vlastitim korisničkim podacima. Od korisnika se očekuje osnovno poznavanje rada na računalu. Softver je osmišljen na način koji olakšava njegovo korištenje i omogućuje jednostavan pristup funkcijama potrebnim za obavljanje poslova u gradskom prijevozu. Osim zaposlenika ovo softversko rješenje će koristiti i krajnji korisnici a to su putnici.
## 2.4.Ograničenja
S obzirom na obradu osobnih podataka putnika, softver mora biti u skladu s odredbama GDPR-a (Opća uredba o zaštiti podataka). Samo ovlaštene osobe imaju pristup privatnim informacijama putnika. Softversko rješenje mora biti prilagođena različitim uređajima koji se koriste u gradskom prijevozu, uključujući mobilne uređaje. Softversko rješenje mora biti optimizirano kako ne bi trošilo previše resursa korisnikovog uređaja. Softversko rješenje mora biti pouzdano, brzo i točno kako bi pružio informacije putnicima. Od izvođača se očekuje da razvoj softverskog rješenja DSUGP bude u skladu s dobrim praksama struke, međutim, naručitelj ne postavlja specifična ograničenja u vezi s pristupom, alatima i tehnologijom izrade.
## 2.5.Pretpostavke i ovisnosti
Izlazak nove verzije operativnog sustava i prestanak podržavanja starije verzije sustava od strane treće kompanije, novih tehnologija korištenih u gradskom prijevozu. U to može spadati novi autobus koji sadrži uređaje koji podržavaju novu tehnologiju očitavanja karti putnika. Svi potrebni podaci o vozilima, stanicama, linijama, voznim redovima i putnicima biti dostupni u digitalnom formatu. Podaci o lokacijama vozila trebaju biti točni i pravovremeno ažurirani  kako bi se osigurala preciznost u praćenju autobusa. Mogući su tehnički problemi s hardverom ili softverom koji podržavaju sustav, poput kvarova na serverima, mrežnim problemima ili nedostatkom resursa za pohranu podataka. Izmjene u zakonskoj regulativi, novi propisi o zaštiti podataka ili promjene u propisima o javnom prijevozu.
## 2.6.Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

<a name="Funkcionalni_zahtjevi"></a>
# 3. FUNKCIONALNI ZAHTJEVI

Identifikator | FZ-1 |
--- | --- |
Zahtjev | Sustav će omogućiti zaposlenicima definiranje vozne linije. |
Obrazloženje | Zaposlenici trebaju moći digitalno definirati i ažurirati vozne linije. |
Način provjere | Provjerava se mogućnost definiranja vozne linije i povezivanje s odgovarajućim autobusnim stanicama. Zaposlenici će definirati vozne linije. Nakon toga će se provjeriti jesu li uneseni podaci ispravno povezani s odgovarajućim autobusnim stanicama. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-2 |
--- | --- |
Zahtjev | Sustav će omogućiti praćenje lokacije autobusa na razini stanica. |
Obrazloženje | Potrebno je osigurati da zaposlenici mogu pratiti lokaciju autobusa, radi informiranja putnika. |
Način provjere | Provjerava se točnost prikaza lokacije autobusa u aplikaciji sustava. Zaposlenici će pratiti poziciju autobusa putem sustava te usporediti prikazanu lokaciju sa stvarnom lokacijom autobusa kako bi se potvrdila točnost sustava. |
Prioritet [1-5] | 2 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-3 |
--- | --- |
Zahtjev | Sustav će omogućiti strukturirani ispis informacija. |
Obrazloženje | Potrebno je omogućiti zaposlenicima ispis izvještaja koji će sadržavati informacije o voznom parku, stanicama, linijama i voznom redu radi lakše analize i praćenja. |
Način provjere | Provjerava se mogućnost ispis strukturiranog izvještaja prema definiranim kriterijima. Zaposlenici će generirati izvještaj putem sustava, definirajući kriterije za prikaz informacija o voznom parku, stanicama, linijama i voznom redu. Nakon toga će se provjeriti je li generirani izvještaj strukturiran i da li sadrži sve potrebne informacije. |
Prioritet [1-5] | 2 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-4 |
--- | --- |
Zahtjev | Sustav će omogućiti prikaz autobusnih linija i voznog reda na autobusnim stanicama. |
Obrazloženje | Putnici trebaju moći vidjeti jasne informacije o autobusnim linijama i voznim redovima na autobusnim stanicama radi lakšeg planiranja putovanja. |
Način provjere | Provjerava se ispravnost prikaza informacija u sustavu autobusnih stanica. Usporedit će se informacije prikazane na autobusnim stanicama s informacijama koje su u sustavu. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-5 |
--- | --- |
Zahtjev | Sustav će omogućiti putnicima kupovinu karata preko kioska na autobusnim stanicama. |
Obrazloženje | Potrebno je omogućiti putnicima kupnju karata na kioscima postavljenim na autobusnim stanicama radi ubrzanja procesa ukrcavanja. |
Način provjere | Provjerava se funkcionalnost kupnje karata na kiosku u sustavu, provjerava se da li je karta ispravno izdana i valjana. |
Prioritet [1-5] | 3 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-6 |
--- | --- |
Zahtjev | Sustav će omogućiti zaposlenicima definiranje autobusnih stanica. |
Obrazloženje | Zaposlenici trebaju moći digitalno definirati i ažurirati autobusne stanice na kojima se zaustavljaju autobusi. |
Način provjere | Provjerava se mogućnost unosa, ažuriranja i brisanja autobusnih stanica u sustavu. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-7 |
--- | --- |
Zahtjev | Sustav će omogućiti zaposlenicima definiranje vozila u voznom parku poduzeća. |
Obrazloženje | Zaposlenici trebaju moći digitalno definirati i ažurirati vozila koja su uključena u gradski prijevoz. |
Način provjere | Provjerava se mogućnost unosa, ažuriranja i brisanja vozila u sustavu. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-8 |
--- | --- |
Zahtjev | Sustav će omogućiti putnicima dobivanje informacija o putovanju do željene odredišne stanice. |
Obrazloženje | Putnici trebaju moći dobiti informacije o putovanju, uključujući preporučenu autobusnu liniju, presjedanja i procijenjeno vrijeme dolaska do odredišta. |
Način provjere | Provjerava se točnost prikaza informacija putnicima. |
Prioritet [1-5] | 2 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-9 |
--- | --- |
Zahtjev | Sustav će omogućiti analizu korisničkog iskustva putem anketa. |
Obrazloženje | Analiza korisničkog iskustva je ključna za razumijevanje potreba korisnika i identificiranje područja koje treba poboljšati. |
Način provjere | Provjera funkcionalnosti analize korisničkog iskustva u sustavu, tako da se provede anketa među korisnicima sustava kako bi se prikupile povratne informacije o njihovom iskustvu. |
Prioritet [1-5] | 4 |
Izvor/Porijeklo [1-5] | Putnici gradskog prijevoza Varaždin. |

Identifikator | FZ-10 |
--- | --- |
Zahtjev | Sustav će omogućiti zaposlenicima definiranje voznog reda. |
Obrazloženje | Zaposlenici trebaju moći digitalno definirati i ažurirati vozni red. |
Način provjere | Provjerava se mogućnost definiranja voznog reda. Zaposlenici će definirati vozni red. Nakon toga će se provjeriti jesu li uneseni podaci ispravno povezani s odgovarajućim autobusnim stanicama. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

Identifikator | FZ-11 |
--- | --- |
Zahtjev | Sustav će omogućiti pristup samo autentificiranim korisnicima. |
Obrazloženje | Ograničavanje pristupa na autentificirane korisnike osigurava sigurnost sustava i zaštitu osjetljivih podataka. |
Način provjere | Provjerava se mogućnost autentifikacije korisnika pri svakom pristupu sustavu. Korisnici će biti usmjereni na proces autentifikacije putem korisničkog imena i lozinke. |
Prioritet [1-5] | 1 |
Izvor/Porijeklo [1-5] | Dokument opisa problemske domene. |

## 3.1.Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
S obzirom na važnost funkcionalnosti za upravljanje gradskim prijevozom putnika, većina ključnih zahtjeva će biti realizirana u inicijalnoj verziji softvera kako bi se osigurala osnovna funkcionalnost. To uključuje:<br>
<ul>
<li><b>FZ-1</b> - Sustav će omogućiti zaposlenicima definiranje vozne linije.<br></li>
<li><b>FZ-4</b> - Sustav će omogućiti prikaz autobusnih linija i voznog reda na autobusnim stanicama.<br></li>
<li><b>FZ-6</b> - Sustav će omogućiti zaposlenicima definiranje autobusnih stanica.<br></li>
<li><b>FZ-7</b> - Sustav će omogućiti zaposlenicima definiranje vozila u voznom parku poduzeća.<br></li>
<li><b>FZ-8</b> - Sustav će omogućiti putnicima dobivanje informacija o putovanju do željene odredišne stanice.<br></li>
<li><b>FZ-10</b> - Sustav će omogućiti zaposlenicima definiranje voznog reda.<br></li>
<li><b>FZ-11</b> - Sustav će omogućiti pristup samo autentificiranim korisnicima.<br></li>
</ul>
Međutim, neki manje bitni zahtjevi mogu biti ostavljeni za buduće verzije softvera. U narednim verzijama planirana je realizacija ostalih zahtjeva:<br>
<ul>
<li><b>FZ-2</b> - Sustav će omogućiti praćenje lokacije autobusa minimalno na razini stanice.<br></li>
<li><b>FZ-3</b> - Sustav će omogućiti strukturirani ispis informacija.<br></li>
<li><b>FZ-5</b> - Sustav će omogućiti putnicima plaćanje karte na kioscima na autobusnim stanicama.<br></li>
<li><b>FZ-9</b> - Sustav će omogućiti analizu korisničkog iskustva putem anketa.<br></li>
</ul>

<a name="Nefunkcionalni_zahtjevi"></a>
# 4. NEFUNKCIONALNI ZAHTJEVI
## 4.1.Izgled softvera
<ul>
<li><b>NZF-1</b> - Sustav će omogućiti korisnicima interakciju preko grafičkog sučelja.<br></li>
<li><b>NZF-2</b> - Sustav će omogućavati prilagodbu sučelja.<br></li>
<li><b>NFZ-3</b> - Sustav će koristiti logo i boje koje podsjećaju korisnike na gradski prijevoz.<br></li>
<li><b>NFZ-4</b> - Sustav će sadržavati navigacijske elemente.<br></li>
</ul>

## 4.2.Upotrebljivost softvera
<ul>
<li><b>NFZ-5</b> - Sustav će podržavati prilagodbu sučelja za osobe s poteškoćama.<br></li>
<li><b>NFZ-6</b> - Sustav će podržavati promjenu jezika aplikacije.<br></li>
</ul>

## 4.3.Performanse softvera
<ul>
<li><b>NFZ-7</b> - Sustav će podržavati prikaz informacija o lokaciji autobusa.<br></li>
<li><b>NFZ-8</b> - Sustav će podržavati optimiziranu upotrebu resursa.<br></li>
<li><b>NFZ-9</b> - Sustav će biti dostupan 24 sata na dan 365 dana u godini.<br></li>
<li><b>NFZ-10</b> - Sustav će osigurati mogućnost korištenja od strane više korisnika u isto vrijeme.<br></li>
</ul>

## 4.4.Izvođenje softvera i okruženje
<ul>
<li><b>NFZ-11</b> - Sustav će biti kompatibilan s različitim operacijskim sustavima (Android i iOS).<br></li>
</ul>

## 4.5.Sigurnost i privatnost
<ul>
<li><b>NFZ-12</b> - Sustav će osigurati sigurnu kupnju karata.<br></li>
<li><b>NFZ-13</b> - Sustav će sadržavati mehanizme zaštite od neovlaštenog pristupa korisničkim računima zaposlenika i podacima o trenutnom voznom redu.<br></li>
<li><b>NFZ-14</b> - Sustav će omogućiti sigurno pohranjivanje lozinki korisnika s pomoću enkripcije podataka.<br></li>
</ul>

## 4.6.Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

<a name="Skice_zaslona"></a>
# 5. SKICE ZASLONA
## 5.1. Skica zaslona za Prijavu u sustav
<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/prijava_u_sustav.PNG" alt="Prijava u sustav" width="500" height="400">
</p>

## 5.2. Skica zaslona za Ispis strukturiranog izvještaja (informacija)
<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/strukturni_ispis.png" alt="Strukturni ispis" width="725" height="500">
</p>

## 5.3. Skica zaslona za Definiranje autobusnih stanica, vozne linije i voznog reda
<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/definiranje.png" alt="Definiranje" width="725" height="500">
</p>

## 5.4. Skica zaslona za Praćenje lokacije autobusa
<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/lokacija.png" alt="Lokacija" width="725" height="500">
</p>

## 5.5.	Skica zaslona za Definiranje vozila u voznom parku poduzeća
<p align="center">
  <img src="https://github.com/foivz/pi2024-zadace-Karlo-Misic/blob/Karlo-Misic-patch-1/Documentation/definiranje_vozila.png" alt="Definiranje vozila u voznom parku poduzeća" width="725" height="500">
</p>