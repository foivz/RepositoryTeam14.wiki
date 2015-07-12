#1. Uvod

U ovome dokumentu ćemo navesti projektnu dokumentaciju za projekt e- videoteke. Naš tim nema konkretno poduzeće za koje razvija aplikaciju, ali aplikacija može poslužiti bilo kojem poduzeću koje se bavi strujanjem videa.
Pod pojmom projektne dokumentacije mislimo na podatke poput: načina izrade projekta, rada na projektu i vrijeme koje je pojedini član uložio u izradu projekta. 
 
#2. Specifikacija zahtjeva (prema IEEE Std 830-1998)
##2.1. Uvod
###2.1.1.Svrha (Purpose)
Televizija kakvu smo poznavali do jučer sve više izumire. Korisnici više ne žele čekati po par mjeseci kako bi pogledali film na TV-u koji se emitira u specifičnom terminu. Žele imati pristup filmu kad god požele. To je omogućeno razvojem Interneta i računala/smartphonea. Takve usluge se zovu "on-demand" i jedna od najpopularnijih u Americi se zove netflix.  Trenutno na hrvatskom tržištu ne postoji ništa poput netflixa te smo zato spremni ponuditi novu aplikaciju - evideoteka. To je aplikacija koja će biti namijenjena i administratorima i korisnicima. Administratori će moći dodavati i izmijenjivati podatke (poput filmova, članova itd.) , dok će korisnici imati pristup filmovima.

###2.1.2. Opseg (Scope)
Aplikacija je izrađena pomoću .NET tehnologije. To je jednostavna administratorska i korisnička aplikacija za servis koji se bavi strujenjem videa preko koje administratori unose korisnike servisa, distributere, redatelje, glumce, filmove u bazu podataka i vode evidenciju. Dakle, naš tim je izradio funkcionalnu aplikaciju koja omogućava manipulaciju sa filmovima (pod manipulacijom podrazumijevamo radnje poput dodavanja novog filma i administracijom korisničkih računa). Nadalje, aplikacija omogućava unos novih članova, onemogućavanje pristupa članova kojima je prije određenog vremenskog intervala istekla članarina te ažuriranja podataka o članu, primjerice promjena adrese, promjena prezimena i slično.
Tehnologije su korištene za izradu projekta:
* 	.NET(C#)
* 	Visual Studio 2012
* 	MySQL DBMS
* 	MySQL Workbench
* 	Visual Paradigm
* 	MS Project
* 	MS Office (Word) 
* 	Github
* 	DropBox
* 	Team Foundation Server

###2.1.3. Reference (Reference)
Specifikacija Poglavlje 2 ovog dokumenta je izrađeno prema: IEEE Std 830-1998

###2.1.4. Pregled (Overview)
Specifikacija zahtjeva je organizirana u tri dijela: uvod, ukupni opis i specifični zahtjevi, te je rađena prema IEEE specifikaciji. Neke kategorije iz norme (definicija, akronima) nisu sadržane u ovome dokumentu jer smatramo da za time nema potrebe.

##2.2. Ukupni opis
###2.2.1. Perspektiva proizvoda (Product perspective)
Naša aplikacija je orijentirana prema krajnjim korisnicima i administratorima koji održavaju servis za strujanje videa. Pretpostavljavamo da će se aplikacija izvoditi na računalu na kojem se nalazi Microsoft Windows operacijski sustav. Aplikacija nema posebnih zahtjeva od sučelja poput formata ekrana ili posebnih programabilnih tipki.
Što se tiče hardwareskih zahtjeva preporučena minimalna konfiguracija je:
*	32-bitni (x86) ili 64-bitni (x64) procesor radnog takta 1 GHz ili brži
*	1 gigabajt (GB) RAM (32-bit) ili 2 GB RAM (64-bit)
*	5 gb prostora na Hard-Disku.	

Programski zahtjevi aplikacije su:
*	Microsoft Windows operacijski sustav (Win Vista i noviji)
*	Microsoft Windows .NET Framework 4.5
*	VLC verzija 2.0 ili novija
Naravno ovo su minimalni tehnički zahtjevi i bilo bi dobro da računalo bude ipak jače od navedenih zahtjeva.





###2.2.2. Funkcija proizvoda (Product functions)
Funkcionalnosti koje ćemo implementirati u aplikaciji prema zahtjevu naručitelja:

* 1.	Prijava osoblja/korisnika
* a.	Članovi
* 	i.	Dodavanje novih članova
* 	ii.	Ažuriranje članova
* b.	Redatelji
* 	i.	Unos novih redatelja
* 	ii.	Ažuriranje redatelja
* c.	Glumaci
* 	i.	Unos novih glumaca
* 	ii.	Ažuriranje glumaca
* d.	Žanrovi
* 	i.	Kreiranje žanrova
* 	ii.	Ažuriranje žanrova
* e.	Pregled Distributera
* 	i.	Unos distributera
* 	ii.	Ažuriranje distributera
* f.	Filmovi
* 	i.	Unos filmova
* 	ii.	Ažuriranje filmova
* 	iii.    Dodavanje titlova
* g. 	Državljanstvo
* 	i. Dodavanje državljanstva
* 	ii. Ažuriranje državljanstva




###2.2.3. Karakteristike korisnika (User characteristics)
Krajnji korisnik mora imati osnovna znanja iz informatike, ali ne treba znati način na koji je sama aplikacija implementirana jer mu to nije potrebno za svakodnevni rad s aplikacijom.
Smatramo da će svakodnevni rad sa samom aplikacijom biti vrlo jednostavan i da krajnjem korisniku neće trebati puno vremena da se privikne na aplikaciju. 

###2.2.4. Prepreke (Constraints)
Jedna od prepreka je računalo slabije od gore navedenih zahtjeva. Također prepreka korištenju može biti neki alternativni operacijski sustav poput Linux/Unix, BSD, OSX jer je apliacija napisana u .NET arhitekturi koja je trenutno podržana od strane Microsoft Windows operacijskih sustava.

##2.3. Specifični zahtjevi (Speciﬁc requirements)
Od krajnjeg korisnika se očekuje poznavanje rada na računalu.
Što se tiče hardwareskih zahtjeva preporučena minimalna konfiguracija je:
*	32-bitni (x86) ili 64-bitni (x64) procesor radnog takta 1 GHz ili brži
*	1 gigabajt (GB) RAM (32-bit) ili 2 GB RAM (64-bit)
*	5 gb prostora na Hard-Disku.	

Programski zahtjevi aplikacije su:
*	Microsoft Windows operacijski sustav (Win Vista i noviji)
*	Microsoft Windows .NET Framework 4.5
*	VLC verzija 2.0 ili novija


#3. Projektni plan

Model koji smo odabrali za izradu aplikacije je potpuno inkrementalni (evolutivni) model. Smatramo da je to model koji najviše odgovara našem projektu. Prva faza obuhvaća  izradu projektne dokumentacije. Zatim slijedi izrada tehničke dokumentacije (UML Dijagrami) te izrada ERA modela. Nakon toga slijedi izrada same aplikacije. Kada se završi njezina izrada, na kraju se radi korisnička dokumentacija. Grafički prikaz faza se nalazi na sljedećoj slici:

 
Slika 1 Evolutivni model
 

Izrada plana u Microsoft Projectu se odnosi na slijedni prikaz naših aktivnosti i radnji te resursa kojeg smo koristili. Vremenski se prikazuje koji proces je koliko trajao i koji član tima je bio zadužen za neki dio projekta. Prvo ćemo prikazati tablicu zadataka svakog korisnika i u toj tablici može se vidjeti koliko je tko radio koji dio projekta do sada i koliko bi još trebalo raditi da projekt bude u potpunosti ostvaren. 

##3.1. Uloge i satnica članova tima

U sljedećoj tablici možemo vidjeti raspodjelu uloga u timu:

Ime člana :	Uloga
* Filip Sabalić:	Vođa projekta, baza podataka, razvoj i testiranje aplikacije
* Ivan Repušić:	ERA model, UML dijagrami, razvoj i testiranje aplikacije
* Tomislav Vunak:	Specifikacija zahtjeva, razvoj i testiranje aplikacije
* Ante Šiljeg:	Projektna i korisnička dokumenta, razvoj i testiranje aplikacije
* Ivan Prskalo:	Projektna i korisnička dokumenta, razvoj i testiranje aplikacije


Na sljedećim slikama možemo vidjeti satnicu svakog člana te na kojim aktivnostima on sudjeluje.

 
 

 
 

Slika 2 Prikaz satnica članova 
##3.2. Tijek projekta (gantogram)

Na sljedećoj slici možemo vidjeti gantogram, odnosno grafički tijek trajanja projekta te sudjelovanje članova po aktivnosti.


 
Slika 3Gantogram


##3.2. Tijek projekta (popis aktivnosti)
Na sljedećoj slici možemo vidjeti popis svih aktivnosti na projektu, njihovo trajanje te popis svih članova koji rade na tim aktivnostima.
 
Slika 4 Popis aktivnosti 
##3.3. Budžet i ponuda

Na sljedećoj slici možemo vidjeti cijenu projekta. U cijenu su uračunate samo satnice članova, nikakvi dodatni troškovi nisu uključeni. Za satnicu smo uzeli 45 kn/h. Troškovi trenutno odrađenog posla (1. faza) je 10,620.00 kn, a 2. faza (aplikacija) će koštati 26,820.00 kn.

 
Slika 5Trošak projekta