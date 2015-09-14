
Ovo su upute za korisnika te opisane forme aplikacije TV serije. Za ulazak u samu aplikaciju potrebno je pokrenuti aplikaciju pomoću njene ikone na desktopu.

Sadržaj:

Red. br. | Naslov
----|------|----
1 | Korisnik
2 | Moderator
3 | Administrator
4 | Lozinke moderatora i administratora

Kada se aplikacija pokrene, pojavljuje se početna forma na kojoj korisnik može birati hoće li biti administrator, moderator ili običan korisnik.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Form1.PNG)

# 1 Korisnik
Ako je korisnik odabrao da bude običan korisnik njemu se pojavljuje slijedeća forma u kojoj mora odabrati koje će podatke vidjeti:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentstart.PNG)

Ovako izgledaju forme za seriju i osoblje. Na njima je korisniku omogućeno da samo izvršava radnju umetanja. Nakon toga pojaviti će vam se poruka za potvrdu i nakon toga potvrda da je akcija učinjena.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentosoblje.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentserija.PNG)

Forma za glumca je identična prijašnjim dvjema formama ali se mora unijeti i ID glumca ili će se pojaviti greška:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentglumci.PNG)

Klijent također ima dostupnu formu klijentserija gdje umeće vlastite informacije o nekoj seriji koju je pogledao, tu mu je omogućeno i mijenjanje i brisanje podataka. Mora unijeti sve osim ID-a:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentserijaklijent.PNG)

Ovako izgledaju update,delete i insert(koja u ovom slučaju ima naslov save) potvrde, korisnik može odabrati yes ili no. One se pojavljuju na pritisak za izvršenje radnji povezanih sa bazom podataka:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Deletescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Savescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Updatescreen.PNG)


# 2 Moderator
Ako je korisnik odabrao da bude moderator pojaviti će mu se ova forma za unos lozinke. Moderator mora unijeti lozinku. Alternativno za prekid radnje može pritisnuti gumb cancel.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/ModLogin.PNG)

Ako je upisana kriva lozinka pojaviti će se ova poruka:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/badpassword.PNG)

Nakon uspješno unesene lozinke moderatoru se pojavljuje slijedeća forma u kojoj mora odabrati koje će podatke vidjeti:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/ModStart.PNG)

Ovako izgledaju forme za seriju i osoblje. Na njima se trebaju unijeti svi podaci osim ID-a i onda odabrati neka od radnji tako da se stisne na odgovarajući gumb. Ovisno o odabiru pojaviti će vam se poruka za potvrdu i nakon toga potvrda da je akcija učinjena.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/ModSerija.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Modosoblje.PNG)

Forma za glumca je identična drugim formama ali se mora unijeti i ID glumca ili će se pojaviti greška:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/MOdglumci.PNG)

Ovako izgledaju update,delete i insert(koja u ovom slučaju ima naslov save) potvrde, korisnik može odabrati yes ili no. One se pojavljuju na pritisak za izvršenje radnji povezanih sa bazom podataka:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Deletescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Savescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Updatescreen.PNG)


# 3 Administrator
Ako je korisnik odabrao da bude administrator pojaviti će mu se ova forma za unos lozinke. Administrator mora unijeti lozinku. Alternativno za prekid radnje može pritisnuti gumb cancel.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminpass.PNG)

Ako je upisana kriva lozinka pojaviti će se ova poruka:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/badpassword.PNG)

Nakon uspješno unesene lozinke administratoru se pojavljuje slijedeća forma u kojoj mora odabrati koje će podatke vidjeti:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminstart.PNG)

Ovako izgledaju forme za seriju, klijentseriju i osoblje. Na njima se trebaju unijeti svi podaci osim ID-a i onda odabrati neka od radnji tako da se stisne na odgovarajući gumb. Ovisno o odabiru pojaviti će vam se poruka za potvrdu i nakon toga potvrda da je akcija učinjena.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/AdminKLserija.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/AdminSerija.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminosoblje.PNG)

Forma za glumca je identična drugim formama ali se mora unijeti i ID glumca ili će se pojaviti greška:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminglumci.PNG)

Ovako izgledaju update,delete i insert(koja u ovom slučaju ima naslov save) potvrde, korisnik može odabrati yes ili no. One se pojavljuju na pritisak za izvršenje radnji povezanih sa bazom podataka::

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Deletescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Savescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Updatescreen.PNG)


# 4 Lozinke moderatora i administratora
Za sada je lozinka za admina "admin" a za moderatora "mod"