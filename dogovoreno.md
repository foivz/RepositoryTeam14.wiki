__TOC__

==Opcenito==
Projekt u stilu NetFlix-a.
Radimo samo na podrucju RH.

==Clanarina==
*Dnevna
*Mjesecna
*Polugodisnja
*Godisnja



==EER==
*Tablica(clanovi-FK.adresa) se spaja sa tablica(adresa-PK.adresa_id)
 Time ne krsimo 2NF i 3NF

===Tablica(model)
*id_model  //PK
*naziv
*opis
*cijena
*trajanje

===Tablica(clanarina)===
*korisnik //FK@id_korisnik(korisnik)
*model //FK@id_model(model)
*datum_aktivacije
*datum_deaktivacije
*aktivacija(auto inc.)  //INDEX

===Tablica(korisnik)===
*id_korisnik //PK
*ime
*prezime
*telefon
*email
*adresa  //FK@id_adresa(adresa)
*status //vecim brojem korisnika biti ce potrebno raditi 5* veci broj upita(querry-a)

===Tablica(adresa)===
*id_adresa //PK
*postanski_broj
*mjesto //manja mjesta unutar postanskog broja Otrovanec-Pitomaca
*ulica
*kucni_broj

==