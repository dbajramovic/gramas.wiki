# Tema

***
Gramas d.o.o. Sarajevo je građevinska firma koja se bavi maloprodajom i veleprodajom građevinskih materijala.
Cilj projekta je dizajn i implementacija stranice za ovu kompaniju koriteći MEAN stek tehnologija, sa mogućnostima tj. modulima koji su navedeni ispod.

# Stek tehnologije

***
**MEAN**:
*       MongoDB
* 	Express.js
* 	Angular.js
* 	Node.js

_Svi moduli su besplatni i open-source._

**MongoDB** je dokument orijentirana cross-platform baza podataka. Ne koristi SQL (NoSQL tip baze podataka) i izbjegava tabelarnu strukturu i relacioni oblik baze podataka. Umjesto toga koristi dokumente sliène JSON-u. MongoDB ovaj format naziva BSON (Binary JSON).

**Angular.js** (ili samo Angular) je web aplikacijski framework namjenjen za rješavanje problema koji se susreću pri razvoju single-page aplikacija. Njegov cilj je pojednostavljenje razvoja i testiranja takvih aplikacija koristeæi model-view-controller (MVC) arhitekturu. Održavan je od strane Google-a.

**Node.js** je cross-platform runtime okruženje na serverskoj strani web aplikacija. Node.js aplikacije se pišu u JavaScriptu i pokreæu se pomoću Node.js runtime-a na raznim operativnim sistemima kao što su OS X, Microsoft Windows; Linux, FreeBSD, IBM i sl.

**Express.js** je Node.js web aplikacijski framework. Dizajniran je za kreiranje kako single-page tako i multi-page i hibridne web aplikacije.

# Moduli
***
## 1. Sistemski modul
Vrste korisnika u sistemu su: 
* a. Neregistrovani 
* b. Registrovani Privilegije registriranih korisnika u sistemu su: 
  * a. Standardni korisnik (Majstori) 
  * b. Administrator (Prodavači) 
  * c.SuperAdmin (postavljanje admina) 
_(Napomena: Baza podataka dolazi sa ubačenim osnovnim admin podacima,tako da je login moguć odmah. SuperAdmin će registrovati inače admine po potrebi.)_

## 2. Modul registracije
Posjetioc stranice(neregistrovani korisnik) može se registrovati ili prijaviti se na sistem. Prilikom  registracije, posjetioc stranice unosi sljedeće podatke:
* korisničko ime/email adresa,
* ime
* prezime
* o sebi(potrebno je radi lažnih profila)
* kontakt telefon
* password E-mail će se koristiti kao korisnička imena kako bi korisnik bio stalno u dodiru sa e-mailom i jer su  jedinstveni. Korisničke šifre su duge minimalno 6 znakova (maksimalno 16) i čuvaju se hashirane (Način TBD). Po uspješno obavljenoj registraciji sistem će novoregistriranom korisniku poslati email. Email će sadržavati dva linka:
* Prvi link je za potvrdu i aktivaciju registracije.(korisnički nalog se aktivira i korisnik se može prijaviti na sistem.)
* Drugi link je za pogrešnu prijavu registracije.(pri čemu se aktivira brisanje kreiranog naloga posjećivanjem ovog linka.) _(NAPOMENA: Moguće su još modifikacije po ovom pitanju jer je registracija jako osjetljiva za ovu kompaniju)_

## 3. Modul učlanjivanja (login)
Ako je korisnik registrovan, onda ima mogućnost da se prijavi na sistem uz pomoć svog korisničkog imena i passworda. U suprotnom moze samo pregledavati sadržaj na stranicama bez cijena. U slučaju da zaboravi šifru, korisnik može resetovati password. (na zahtjev za resetovanjem, šalje se e-mail koji sadrži link za potvrdu resetovanja passworda pri cemu unosi novu sifru kao prilikom registracije) Password se resetuje na način da se na zahtjev šalje email na korisnikovu email adresu. Banovani korisnik ne može se prijaviti na sistem. Korisnik koji nije potvrdio svoju registraciju ne može se prijaviti na sistem, a aktivacijski link istiće za 7 dana.

## 4. Modul korisnika
Registrovani korisnik(majstor) može koristiti funkcije uređivanja vlastitog profila(dodavanje novih informacija o djelatnosti kojom se bavi) kao i odjave sa sistema.
Profil registriranog korisnika sadrži:
* email/korisničko ime (neizmjenjiv),
* korisničku šifru (neizmjenjiva),
* korisnički opisni tekst (izmjenjiv),
* vrsta zanata(izmjenjiv),
* materijali od posebnog interesa(izmjenjiv),
* radna iskustva u kompanijama(izmjenjiv),
* slika(izmjenjiva)
* opcija: primanje news feed-a za svaku promo akciju
* opcija: primanje e-mail odgovora za svaki zahtjev Također ce imati historiju korisničke aktivnosti kao listu (pitanja i odgovori, zahtjevi za specijalnu cijenu). 
Automatski podaci:
* vrijeme posljednje prijave na sistem
* dodijeljeni bodovi za kupovinu
* broj postavljenih zahtjeva za cijenu(odražava aktivnost korisnika) Korisnički opisni tekstovi su dugi minimalno 2 a maksimalno 50 znaka. Automatski podaci su cjelobrojna vrijednost koja je određena na osnovu doprinosa korisnika zajednici. Izmjene na profilu se ne prihvataju dok korisnik ne odabere akciju "Spasi". Admin tip korisnika u sistemu moze jedino pregledavati profil svakog registriranog korisnika, dok oni međusobno ne mogu.

## 5. Modul administratora
Administrator(Prodavac) ima pravo pristupa administratorskom panelu sistema, sa dodijeljenom i username-om sifrom za pristup. Administratorski dio sistema omogućava:
* pregled korisničkih profila te njihovo pretraživanje, kao i pregled svih.
* unos, brisanje, editovanje, pretragu proizvoda za katalog
* unos, brisanje, editovanje, pretragu odgovora za zahtjeve za cijene
* dodavanje akcija prodaje na naslovnu stranu
* banovanje i skidanje bana za korisnika,
* dodjele bodova aktivnosti za korisnika, Standardni korisnici mogu biti banovani tj. može im biti uskraćen pristup korištenju funkcija za registrirane korisnike. Administrator ne može banovati administratora. SuperAdmin može obrisati administratora.

## 6. Feed modul
Svi korisnici koji imaju odabrano primanje feed-a vijesti, prilikom kreiranja svake promo akcije od strane admina primaju na e-mail obavijest o tome.

## 7. Modul za zahtjeve
Registrovani korisnik(majstor) može odabrati odredjene artikle, i poslati upit za cijenom adminu. Pri tome ima mogucnost citanja starih zahtjeva i odgovora. Takodjer ima mogucnost postavljanja pitanja adminu i pregled svih svojih postavljenih pitanja i odgovora. Pitanje se sastoji od naslova, sadržaja pitanja i liste ključnih riječi(nije obavezno),te osnovni podaci o korisniku(Ime, prezime, email). Zahtjev se sastoji od odabranih artikala(korpa), datum i vrijeme, dodatni tekst(nije obavezno), te osnovni podaci o korisniku(Ime, prezime, email). Administrator može odgovoriti, obrisati pitanje ili zahtjev, obrisati odgovor. Naslov pitanja ima minimalnu dužinu od 10 a maksimalnu od 50 znakova. Sadržaji koje korisnici unose u sistem su tekstualni i maksimalna dužina im je 200 znakova. Odgovor se sastoji od sadržaja odgovora, i automatskim naslovom sa dodatkom: "ODG:".

## 8. Modul pretrage
Svi korisnici mogu koristiti funkciju pretraživanja kataloga proizvoda. Klikom na proizvod otvaraju se detalji o njemu. Pretraga se može obavljati po ključnim riječima imena proizvoda, vrstom djelatnosti ili putem datuma objave. Sistem prikazuje rezultate pretrage od najrelevantnijih prema manje relevantnim.

## 9. Modul proizvoda
Admin ima mogućnost da unosi proizvode u bazu, pri cemu bi se spasavanjem istih, odma osvježilo stanje svih kataloga na naslovnoj strani. 
Unos novog artikla sadrži polja:
* naziv
* količina
* dimenzije
* šifra artikla
* boja
* opis artikla(za sta se najcesce koristi i sl.)
* slika naslovna(300x300)
* aktivan? Brisanje artikla automatski briše sve podatke o artiklu iz baze, dok "aktivan" trenutno zaledi prikaz istog artikla tako da se ostalim korisnicima ne vidi na naslovnoj stranici. Pretraga artikala je moguca na isti način kao i na naslovnoj strani. Uredjivanje artikla omogucuje izmjenu svih unesenih polja.

## 10. Modul akcije 
Admin ima mogucnost kreiranja, brisanja, i pregled akcija. Unos nove akcije sadrzi polja:
* slika
* naslov
* opis
* od datuma
* do datuma
* poslati news feed
* postaviti na naslovnu stranicu Nakon spasavanja akcije, admin ima mogucnost slanja iste putem news feed-a i na naslovnu stranicu. Na pregledu akcija moze izabrati koje zeli vidjeti na naslovnoj stranici.

# Entity-Relationship dijagram
 