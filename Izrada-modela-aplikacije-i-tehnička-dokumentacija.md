Ovdje će biti izrađen model aplikacije. Na temelju već otprije definiranih korisničkih zahtijeva, izraditi ću model poslovne domene tj. UML dijagrame (slučajeva korištenja, slijeda, aktivnosti), te ERA model, nakon čega ću već imati i osnovu za dizajn prvih skica ekrana. Također, biti će izrađen i ostatak tehničke dokumentacije ovdje.

##Dijagram slučajeva korištenja
U dijagramu slučajeva korištenja, definirani su smo svi slučajevi korištenja. Ovim dijagramom sam pokazao sve zahtjeve korisnika te kako su oni međusobno povezani i kako utječu jedni na druge. 
Kao što sam već prije naveo korisničke zahtjeve, oni su vezani uz obavljanje korisničkih radnji radnji nad podacima o serijama. Evo kako sam to opisao u dijagramu:

![Use case diagram](https://github.com/markamenj/College-development/blob/master/Diagrams/Korisnik.png)

##Dijagrami slijeda
Ovdje sam iz dijagrama slučajeva korištenja definirao prema opisu tijeka događaja tj. opisima koje sam stvorio za slučajeve korištenja dijagrame slijeda za navedene slučajeve korištenja.
U dijagramima sam detaljno opisao koje se poruke i radnje obavljaju između korisnika i sustava prilikom korisničkog zahtjeva za nekom funkcionalnošću danog sustava. U dijagramima koje ću sada navesti, slijedno se može pratiti kako se pojedine poruke izmjenjuju unutar sustava te kako se ispunjava korisnički zahtjev po koracima koji su ovim dijagramima detaljno objašnjeni.

Na prvoj slici je dijagram slijeda za autentifikaciju administratora i moderatora:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Autentifikacija%20Moderatora%20i%20Administratora.png)

Na donjoj slici je opisano dodavanje informacija vezanih uz seriju iz perspektive moderatora ili administratora:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20informacija%20-%20Main2.png)

Zatim iz perspektive običnog korisnika:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20infromacija-Korisnik.png)

Na donjoj slici je opisano dodavanje tv serija u aplikaciju iz perspektive moderatora ili administratora:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20serija%20-%20Main.png)

Zatim iz perspektive običnog korisnika:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20serija%20korisnik.png)

Na donjoj slici je opisano kontroliranje informacija spremljenih u aplikaciju iz perspektive moderatora ili administratora:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Kontrola%20informacija%20-%20Main.png)

Na donjoj slici je opisano ažuriranje korisničkih podataka o pregledanim serijama iz perspektive administratora:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Pregledano%20-%20Main.png)

Zatim iz perspektive korisnika:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Pregledano-korisnik.png)

##Dijagrami aktivnosti
Dijagramima aktivnosti ću prikazati kako će se odvijati aktivnosti vođene unutarnjom logikom procesiranja. Ovim dijagramima se ne prikazuju detaljno sve aktivnosti unutar nekog procesa. Ovaj dijagram služi za prikazivanje stanja i prijelaza između stanja, a ta stanja nazivamo aktivnostima, a svaki od tih prijelaza mora imati početak i završetak u nekom stanju, ne mogu se nalaziti u nekom stanju između.  Ja sam izdvojio dijagrame aktivnosti

Na donjoj slici je opisano dodavanje informacija vezanih uz seriju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20informacija.png)
Na donjoj slici je opisano dodavanje tv serija u aplikaciju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20serije.png)
Na donjoj slici je opisano kontroliranje informacija spremljenih u aplikaciju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Kontrola%20informacija.png)
Na donjoj slici je opisano korisnikovo ažuriranje pregledanih serija:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Pregledano.png)
## Dijagram klasa
Dijagram klasa prikazuje koncept u kojem se nalazi skup objekta slične strukture, ponašanja i veza, dok klasa označava opis skupa objekata koji dijele iste atribute, operacije odn. metode, veze i semantiku.
U dijagramu klasa pokazat ćemo koje sve klase koristimo sa svim pripadnim atributima,
metodama i vezama.
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Class%20Diagram1.png)

##ERA model
ERA model je model podataka koji će se koristi u aplikaciji. Na temelju ERA modela izradit ću bazu podataka koju će koristiti aplikacija. Kako radim sam bilo je samo jedno rješenje ERA modela.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Entity%20Relationship%20Diagram1.png)

##Dijagram komponenti
U dijagramu komponenti prikazujem datoteke izvornog koda i kako su one međusobno povezane, tj. kako jedna drugu poziva.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Component%20Diagram1.png)

###Pojašnjenje važnih metoda u programu

U klasi Adminglumci:
* saveglumac()- sprema podatke iz datagridviewa u Adminglumci.cs u tablicu glumci.
* delglumac()- briše podatke iz datagridviewa u Adminglumci.cs iz tablice glumci.
* updateglumci()- ažurira podatke iz datagridviewa u Adminglumci.cs u tablicu glumci.

U klasi AdminKLSerija 
* saveklserija()- sprema podatke iz datagridviewa u AdminKLSerija.cs u tablicu Klijentserija.
* delklserija()- briše podatke iz datagridviewa u AdminKLSerija.cs iz tablice Klijentserija.
* updateklserija()- ažurira podatke iz datagridviewa u AdminKLSerija.cs u tablicu Klijentserija.

U klasi Adminosoblje
* InsertOsoblje()- sprema podatke iz datagridviewa u Adminosoblje.cs u tablicu osoblje.
* delosoblje()- briše podatke iz datagridviewa u Adminosoblje.cs iz tablice osoblje.
* updateosoblje()- ažurira podatke iz datagridviewa u Adminosoblje.cs u tablicu osoblje.

U klasi AdminSerija
* InsertSerija()- sprema podatke iz datagridviewa u AdminSerija.cs u tablicu serija.
* delSerija()- briše podatke iz datagridviewa u AdminSerija.cs iz tablice serija.
* updateserija()- ažurira podatke iz datagridviewa u AdminSerija.cs u tablicu serija.

U klasi ModSerija:
* InsertSerija()- sprema podatke iz datagridviewa u ModSerija.cs u tablicu serija.
* delSerija()- briše podatke iz datagridviewa u ModSerija.cs iz tablice serija.
* updateserija()- ažurira podatke iz datagridviewa u ModSerija.cs u tablicu serija.

U klasi Modosblje:
* InsertOsoblje()- sprema podatke iz datagridviewa u Modosoblje.cs u tablicu osoblje.
* delosoblje()- briše podatke iz datagridviewa u Modosoblje.cs iz tablice osoblje.
* updateosoblje()- ažurira podatke iz datagridviewa u Modosoblje.cs u tablicu osoblje.

U klasi MOdglumci:
* saveglumac()- sprema podatke iz datagridviewa u MOdglumci.cs u tablicu glumci.
* delglumac()- briše podatke iz datagridviewa u MOdglumci.cs iz tablice glumci.
* updateglumci()- ažurira podatke iz datagridviewa u MOdglumci.cs u tablicu glumci.

U klasi Glumciklijent:
* saveglumac()- sprema podatke iz datagridviewa u Glumciklijent.cs u tablicu glumci.
* InsertOsoblje()- sprema podatke iz datagridviewa u Klijentosoblje.cs u tablicu osoblje.
* InsertSerija()- sprema podatke iz datagridviewa u Klijentserija.cs u tablicu serija.

U klasi Klijentserijaklijent:
* saveklserija()- sprema podatke iz datagridviewa u Klijentserijaklijent.cs u tablicu Klijentserija.
* delklserija()- briše podatke iz datagridviewa u Klijentserijaklijent.cs iz tablice Klijentserija.
* updateklserija()- ažurira podatke iz datagridviewa u Klijentserijaklijent.cs u tablicu Klijentserija.