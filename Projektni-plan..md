# Uvod

U sklopu izrade projekta iz kolegija Programsko inženjerstvo,ovaj projekt ima za cilj izradu aplikacije za pregled sadržaja tv serija. U ovome projektu se pokušava zadovoljiti želja korisnika za brz pristup informacijama o sadržaju unutar tv serija, kao i lagano dodavanje i moderiranje istih informacija.

Kako je u timu samo jedna osoba,radi jednostavnosti održavanja aplikacija će se pridržavati pravila modularnosti. Aplikacija će biti razdijeljena na nekoliko cjelina. Administratorska cjelina,moderatorska cjelina i korisnička cjelina.U izradi određene tv serije surađuju glumci i producenti.Također tv serije imaju određen broj epizoda,kao što i svaka epizoda ima svoje trajanje.A svaka tv serija se može i svrstati u svoj žanr. Te sve informacije će biti temelj koji će se koristiti za izfradnju ukupne aplikacije.

Ovaj projekt će biti odrađen kroz pojedine faze razvoja. Na početku je potrebno odrediti plan projekta te  definirati sve potrebne aktivnosti,  odabrati  tehnologiju  i  metodiku razvoja,odrediti ključne vremenske  trenutke razvoja našeg modula projekta,te za sve to definirati proračun koji će nam pobliže dati  vrijednost  našeg  projekta.  Nakon  toga  ćemo krenuti s izradom modela gdje ćemo korisničke zahtjeve preko UML dijagrama pretvoriti u modele koji će nam biti temelj izradu aplikacije. Na temelju ERA modela i izgenerirane baze, dizajna aplikacije krenuti ćemo na izradu aplikacije, koja će biti u određenim dijelovima izrade testirana te detaljno dokumentirana u projektnoj dokumentaciji

[Upoznavanje sa zahtjevima](https://github.com/markamenj/College-development/wiki/Upoznavanje-sa-zahtjevima)
# 2.0 Upoznavanje sa zahtjevima aplikacije

Ovdje ćemo ukratko objasniti što se zahtijeva izradom aplikacije pod nazivom Tv serije. Kao što smo već u uvodnom dijelu naveli, aplikacija će služiti za dobavljanje informacija o tv emisijama. Ovaj proces se temelji na nekoliko informacija koje bi korisniku trebale biti dostupne te na učesnicima:
- korisnik
- administrator
- moderator

Svaka tv serija ima neke svoje informacije koje su javnosti dostupne.Naša aplikacija će podržavati evidenciju i prikaz tih informacija.
Nakon izvršenih ovih zadataka koji će omogućiti izradu same aplikacije i izrade ponude za klijenta,nadam se da ću uspješno obraniti projekt.KOrisniku se mora omogućiti unošenje informacija o pogledanim epizodama,Međutim bitno je da korisnik to može učiniti samo sa serijama koje već jesu u bazi podataka.

Ovaj projekt će se odijeliti na nekoliko modula:
-korisnički modul
-moderatorski modul
-administratorski modul
Svaki modul će biti razvijan kao dio cjelovite aplikacije. Ali će se oni svi spajati na bazu podataka. Unutar baze podataka će presudnu ulogu imati ERA model jer će opisati sadržaj baze podataka.

## 2.1 korisnički zahtjevi
Definiranjem korisničkih zahtjeva stvoriti ćemo temelj za izradu aplikacije. Ovaj projekt će korisničke zahtjeve koji dolaze iz poslovne domene najprije pokušati razumjeti u potpunosti da bi ih zatim mogao specificirati primjenom alata za modeliranje, u našem slučaju UML alata VisualParadigm koji će omogućiti osnovu za aplikaciju. Svaki modul aplikacije ima posebne zahtjeve.Ti zahtjevi su:
-pregled serija i informacija o njima
-dodavanje informacija o pregledanim serijama
Nakon definiranih i priopćenih korisničkih zahtjeva kreće se dalje u razradu projekta.

[Izrada plana projekta](https://github.com/markamenj/College-development/wiki/Izrada-plana-projekta)
# 3.0 Izrada plana projekta

Plan projekta moram napraviti kako bi definirao tehnologiju pomoću koje ćemo ostvariti konačno rješenje te metodike koje ćemo koristiti kod rješavanja problema. Također moram definirati i ključne
točke projekta te podijeliti aktivnosti po fazama razvoja naše aplikacije, a to ću sve
prikazati gantogramom kako bi mogli vidjeti slijed događaja kako će se odvijati u projektu.
Na kraju, moram definirati proračun projekta kako bi utvrdio koliko će okvirno biti potrebno
novčanih sredstava za ostvarenje projekta.

## 3.1 Članovi tima

Ovaj projekt će biti ostvaren solo radom. Sve uloge će preuzeti Mario Kamenjak

## 3.2 Podjela po aktivnostima i vremenski plan

Ovdje ću prikazati kako će teći aktivnosti projekta i prikazati ću vremenski plan.Prije nego što krenemo sa rješavanjem problema same problemske domene projekta,tj. izradom aplikacije, moramo vremenski odrediti kako će se odvijati faze te aktivnosti unutar tih faza.
Projekt će se odvijati u tri faze:
-Faza 1. – izrada plana projekta, ponude naručitelju te izrada početnih dijagrama u
UML-u.
-Faza 2. – izrada modela projekta u UML-u, izrada ERA projekta i SQL skripte,
dizajn ekrana.
-Faza 3. – realizacija modela projekta tj. izrada aplikacije te testiranje aplikacije. Na
kraju dopuna finalne dokumentacije, koja se kontinuirano izraĎivala razvojem
projekta.
Radno vrijeme neću definirati budući da sam nezaposleni student.

##3.4.Resursi
Resursi koje ću koristiti za izradu programskog rješenja su jedno računalo. To računalo posjedujem od prije. 

##3.5 Metodika razvoja i odabir tehnologije
Metodiku za razvoj aplikacije ću temeljiti na RUP 3 metodi, a sastoji se od dvije dimenzije. To su vremenska dimenzija u kojoj se prikazuje kako se proces odvija kroz vrijeme, te sadržajna dimenzija koja prikazuje podjelu zadataka prema vrsti zahtjeva koji se moraju ispuniti. U ovoj fazi izrade projekta u sklopu ovog kolegija u kojoj se trenutno nalazim je prva faza koja se odnosi na logičko oblikovanje. U ovom dijelu radim plan izrade projekta, dodjeljujemo uloge i aktivnosti u projektu. Drugi dio metodike razvoja je
fizičko oblikovanje. Taj dio se odnosi na izvedbu programske potpore.
Kod odabira tehnologije koju ćemo koristiti kako bi izradili projekt vodio sam se idejom da maksimalno iskoristimo ono što jesmo i što ćemo naučiti na vježbama, pa smo uglavnom odabrali ono što i učimo, a to je slijedeće:
-MS Visual Studio  – primarni razlog za odabir ovog alata je isti kao i kod prethodnog. Fakultet je partner s Microsoftom i dostupan nam je besplatno. Koristit ćemo ga za razvoj programskog proizvoda.
-MS SQL Server  – ovaj sustav za upravljanje bazama podataka će nam koristitiza kreiranje potrebnih baza podataka.
Sama baza podataka je napravljena po model first principu pomoću Linq to SQL tehnologije.

##3.6. Ključne točke projekta
Prva faza je planiranje projekta. Ovdje sedefinira metodika razvoja i odabire tehnologija te se rasporeĎuje posao na projektu među članovima projektnog tima. Nakon toga slijedi modeliranje. Modeliranje uključuje pregled i analizu poslovne domene te nakon toga modeliranje poslovne domene i baze podataka. Nakon modeliranja slijedi izrada aplikacije. Nakon što je aplikacija izrađena i testirana slijedi zadnja faza, obrana projekta. Ovdje prikazujemo svoj programski proizvod i nadam se da zadovoljava potrebne uvjete.

##3.7Projektni plan izrađen u MS Project-u
Nakon što smo projektni plan za naš projekt definirali i objasnili te dogovorili sve važne detalje, termine i ključne točke našeg projekta, te se dogovorili kojim ćemo metodološkim pristupom rješavati naš programski zadatak, plan smo detaljno razradili u programu MS Project. Kako ovaj program omogućava kvalitetnu izradu i praćenje odvijanja samog projekta te u obliku raznih izvještaja omogućuje izradu proračuna i praćenje troškova, svoj smo plan izradili upravo u ovom alatu (kao što nam je preporučeno u sklopu izvođenja projekta na ovom kolegiju).
Prvo sam odredio koje su ključne točke projekta (prema rokovima za predaju faza u sklopu kolegija) te odredio koje aktivnosti u tim vremenskim rokovima mogu odraditi,pazeći pritom na krajnji rok isporuke našeg programskog rješenja. Popis aktivnosti i ključnih termina odredio sam ovako:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Project1.PNG)

Gantogramom ću prikazati kako će se odvijati sve aktivnosti životnog ciklusa projekta. Kao i u svakom projektu neke će aktivnosti slijediti iz prethodnih dok će se neke moći paralelno odvijati, a takav prikaz nam najbolje može prikazati gantogram koji smo izradili na temelju popisa aktivnosti i rokova definiranih u našem planu projekta te on izgleda ovako:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Gant.png)

###3.7.1. Proračun i budžet projekta
Nakon određivanja svih rokova te podijele aktivnosti. Kada sam uspio vremenski odrediti trajanje projekta prema fazama imao sam temelj za izračun proračuna projekta. Budući da ću projekt izvršavati u fazama koje sam podijelio prema aktivnostima, svakoj aktivnosti sam odredio njezin trošak koji mi se činio najrealnijim. Kako radim cijeli projekt, od izrade samog plana, preko modeliranja, izrade aplikacije, njezinog testiranja ifinalnog dovršavanja te izrade potpune dokumentacije došli smo do troška izrade.
Nakon zaprimljenih korisničkih zahtjeva, te našeg pristanka na izradu programskog rješenja, u dogovoru s naručiteljem odlučeno je da konačan budžet projekta neće biti unaprijed definiran, nego smo dobili okvirni iznos oko kojeg smo se trebali složiti. Kao što znamo da se i inače događa s razvojem programskih rješenja, i nama je dana mala novčana sloboda do konačnog iznosa koji je naručitelj spreman platiti. Vođeni s tom spoznajom i tržišnim cijenama, te mojim znanjem i mogućnostima (tek sada učim razvijati programska rješenja) procijenio sam proračun projekta.
Pod pretpostavkom satnice od 20kn, ukupnog trajanja razvoja, ukupnih troškova rada računala i troškova softvera koji se koristio u razvoju, kao i troška veze na internet za vrijeme rada došli smo do budžeta od 15000 kn.

[Izrada modela aplikacije i tehnička dokumentacija](https://github.com/markamenj/College-development/wiki/Izrada-modela-aplikacije-i-tehni%C4%8Dka-dokumentacija)
#4.0 Izrada modela aplikacije
Ovdje će biti izrađen model aplikacije. Na temelju već otprije definiranih korisničkih zahtijeva, izraditi ću model poslovne domene tj. UML dijagrame (slučajeva korištenja, slijeda, aktivnosti), te ERA model, nakon čega ću već imati i osnovu za dizajn prvih skica ekrana.

##4.1.Dijagram slučajeva korištenja
U dijagramu slučajeva korištenja, definirani sz smo svi slučajevi korištenja. Ovim dijagramom smo pokazali sve zahtjeve korisnika te kako su oni međusobno povezani i kako utječu jedni na druge. 
Kao što smo već prije naveli korisničke zahtjeve, oni su vezani uz obavljanje korisničkih radnji radnji nad podacima o serijama. Funkcionalnosti koje slučajevi korištenja moraju imati su: pregled informacija i evidencija istih za opogledane serije.Evo kako sam to opisao u dijagramu:
![Use case diagram](https://github.com/markamenj/College-development/blob/master/Diagrams/Korisnik.png)

##4.2.Dijagrami slijeda
Ovdje sam iz dijagrama slučajeva korištenja definirao prema opisu tijeka događaja tj. opisima koje sam stvorio za slučajeve korištenja dijagrame slijeda za navedene slučajeve korištenja.
U dijagramima sam detaljno opisao koje se poruke i radnje obavljaju između korisnika i sustava prilikom korisničkog zahtjeva za nekom funkcionalnošću danog sustava. U dijagramima koje ću sada navesti, slijedno se može pratiti kako se pojedine poruke izmjenjuju unutar sustava te kako se ispunjava korisnički zahtjev po koracima koji su ovim dijagramima detaljno objašnjeni.
Na donjoj slici je opisano dodavanje informacija vezanih uz seriju:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20informacija%20-%20Main2.png)

Na donjoj slici je opisano dodavanje tv serija u aplikaciju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20serija%20-%20Main.png)

Na donjoj slici je opisano kontroliranje informacija spremljenih u aplikaciju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Kontrola%20informacija%20-%20Main.png)

Na donjoj slici je opisano korisnikovo ažuriranje pregledanih serija:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Pregledano%20-%20Main.png)

##4.3 Dijagrami aktivnosti
Dijagramima aktivnosti ću prikazati kako će se odvijati aktivnosti vođene unutarnjomlogikom procesiranja. Ovim dijagramima se ne prikazuju detaljno sve aktivnosti unutar nekog procesa. Ovaj dijagram služi za prikazivanje stanja i prijelaza izmeĎu stanja, a ta stanja nazivamo aktivnostima, a svaki od tih prijelaza mora imati početak i završetak u nekom stanju, ne mogu se nalaziti u nekom stanju između.Mi ćemo prikazati dijagrame aktivnosti za slučajeve korištenja koje smo naveli u glavnom slučaju korištenja.U našem modelu imamo dijagrame aktivnosti za slučajeve korištenja koji su važni za našu aplikaciju. Mi smo izdvojili dijagrame aktivnosti

Na donjoj slici je opisano dodavanje informacija vezanih uz seriju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20informacija.png)
Na donjoj slici je opisano dodavanje tv serija u aplikaciju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Dodavanje%20serije.png)
Na donjoj slici je opisano kontroliranje informacija spremljenih u aplikaciju:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Kontrola%20informacija.png)
Na donjoj slici je opisano korisnikovo ažuriranje pregledanih serija:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Pregledano.png)
##4.4 Dijagram klasa
Dijagram klasa prikazuje koncept u kojem se nalazi skup objekta slične strukture, ponašanja i veza, dok klasa označava opis skupa objekata koji dijele iste atribute, operacije odn. metode, veze i semantiku.
U dijagramu klasa pokazat ćemo koje sve klase koristimo sa svim pripadnim atributima,
metodama i vezama.
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Class%20Diagram1.png)

##4.5.ERA model
ERA model je model podataka koji će se koristi u aplikaciji. Na temelju ERA modela izradit ću bazu podataka koju će koristiti aplikacija. Kako radim sam bilo je samo jedno rješenje ERA modela.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Entity%20Relationship%20Diagram1.png)

#5.0 Tehnička dokumentacija
Ovdje ću opisati kako aplikacija radi te kako se ona koristi. Ovo su upute za korisnika i objašnjeni dijelovi aplikacije , kako radi i što sve sadrži, te funkcionalnosti koje podržava.

###5.0.1 Pojašnjenje važnih metoda u programu
saveglumac()- sprema podatke iz datagridviewa u Adminglumci.cs u tablicu glumci.

delglumac()- briše podatke iz datagridviewa u Adminglumci.cs iz tablice glumci.

updateglumci()- ažurira podatke iz datagridviewa u Adminglumci.cs u tablicu glumci.

saveklserija()- sprema podatke iz datagridviewa u AdminKLSerija.cs u tablicu Klijentserija.

delklserija()- briše podatke iz datagridviewa u AdminKLSerija.cs iz tablice Klijentserija.

updateklserija()- ažurira podatke iz datagridviewa u AdminKLSerija.cs u tablicu Klijentserija.

InsertOsoblje()- sprema podatke iz datagridviewa u Adminosoblje.cs u tablicu osoblje.

delosoblje()- briše podatke iz datagridviewa u Adminosoblje.cs iz tablice osoblje.

updateosoblje()- ažurira podatke iz datagridviewa u Adminosoblje.cs u tablicu osoblje.

InsertSerija()- sprema podatke iz datagridviewa u AdminSerija.cs u tablicu serija.

delSerija()- briše podatke iz datagridviewa u AdminSerija.cs iz tablice serija.

updateserija()- ažurira podatke iz datagridviewa u AdminSerija.cs u tablicu serija.

InsertSerija()- sprema podatke iz datagridviewa u ModSerija.cs u tablicu serija.

delSerija()- briše podatke iz datagridviewa u ModSerija.cs iz tablice serija.

updateserija()- ažurira podatke iz datagridviewa u ModSerija.cs u tablicu serija.

InsertOsoblje()- sprema podatke iz datagridviewa u Modosoblje.cs u tablicu osoblje.

delosoblje()- briše podatke iz datagridviewa u Modosoblje.cs iz tablice osoblje.

updateosoblje()- ažurira podatke iz datagridviewa u Modosoblje.cs u tablicu osoblje.

saveglumac()- sprema podatke iz datagridviewa u MOdglumci.cs u tablicu glumci.

delglumac()- briše podatke iz datagridviewa u MOdglumci.cs iz tablice glumci.

updateglumci()- ažurira podatke iz datagridviewa u MOdglumci.cs u tablicu glumci.

saveglumac()- sprema podatke iz datagridviewa u Glumciklijent.cs u tablicu glumci.

InsertOsoblje()- sprema podatke iz datagridviewa u Klijentosoblje.cs u tablicu osoblje.

InsertSerija()- sprema podatke iz datagridviewa u Klijentserija.cs u tablicu serija.

saveklserija()- sprema podatke iz datagridviewa u Klijentserijaklijent.cs u tablicu Klijentserija.

delklserija()- briše podatke iz datagridviewa u Klijentserijaklijent.cs iz tablice Klijentserija.

updateklserija()- ažurira podatke iz datagridviewa u Klijentserijaklijent.cs u tablicu Klijentserija.

[Korisnička dokumentacija](https://github.com/markamenj/College-development/wiki/Korisni%C4%8Dka-dokumentacija)
##5.1 Korisnička dokumentacija
Ovo su upute za korisnika te opisane forme aplikacije TV serije
Za ulazak u samu aplikaciju potrebno je pokrenuti aplikaciju pomoću njene ikone na desktopu.
Kada se aplikacij pokrene, pojavljuje se početna forma na kojoj korisnik može birati hoće li biti administrator, moderator ili običan korisnik.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Form1.PNG)

###5.1.1 Administrator
Ako je korisnik odabrao da bude administrator pojaviti će mu se ova forma za unos lozinke. Administrator mora unijeti lozinku.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminpass.PNG)

Nakon uspješno unesene lozinke administratoru se pojavljuje slijedeća forma u kojoj mora odabrati koje će podatke vidjeti:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminstart.PNG)

Ovako izgledaju forme za seriju, klijentseriju i osoblje. Na njima se trebaju unijeti svi podaci osim ID-a i onda odabrati neka od radnji tako da se stisne na odgovarajući gumb. Ovisno o odabiru pojaviti će vam se poruka za potvrdu i nakon toga potvrda da je akcija učinjena.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/AdminKLserija.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/AdminSerija.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminosoblje.PNG)

Forma za glumca je identična drugim formama ali se mora unijeti i ID glumca ili će se pojaviti greška:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Adminglumci.PNG)

###5.1.2 Moderator
Ako je korisnik odabrao da bude moderator pojaviti će mu se ova forma za unos lozinke. Moderator mora unijeti lozinku.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/ModLogin.PNG)

Nakon uspješno unesene lozinke moderatoru se pojavljuje slijedeća forma u kojoj mora odabrati koje će podatke vidjeti:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/ModStart.PNG)

Ovako izgledaju forme za seriju i osoblje. Na njima se trebaju unijeti svi podaci osim ID-a i onda odabrati neka od radnji tako da se stisne na odgovarajući gumb. Ovisno o odabiru pojaviti će vam se poruka za potvrdu i nakon toga potvrda da je akcija učinjena.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/ModSerija.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Modosoblje.PNG)

Forma za glumca je identična drugim formama ali se mora unijeti i ID glumca ili će se pojaviti greška:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/MOdglumci.PNG)

###5.1.2 Moderator
Ako je korisnik odabrao da bude običan korisnik njemu se pojavljuje slijedeća forma u kojoj mora odabrati koje će podatke vidjeti:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentstart.PNG)

Ovako izgledaju forme za seriju i osoblje. Na njima je korisniku omogućeno da samo izvršava radnju umetanja. Nakon toga pojaviti će vam se poruka za potvrdu i nakon toga potvrda da je akcija učinjena.

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentosoblje.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentserija.PNG)

Forma za glumca je identična prijašnjim dvjema formama ali se mora unijeti i ID glumca ili će se pojaviti greška:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentglumci.PNG)

Klijent također ima dostupnu formu klijentserija gdje umeće vlastite informacije o nekoj seriji koju je pogledao, tu mu je omogućeno i mijenjanje i brisanje podataka. Mora unijeti sve osim ID-a:
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Klijentserijaklijent.PNG)

###5.1.4 Update, Delete i Insert potvrde
Ovako izgledaju update,delete i insert(koja u ovom slučaju ima naslov save) potvrde, korisnik može odabrati yes ili no:

![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Deletescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Savescreen.PNG)
![](https://github.com/markamenj/College-development/blob/master/Diagrams/Uipics/Updatescreen.PNG)

###5.1.5 Lozinke moderatora i admina.
Za sada je lozinka za admina "admin" a za moderatora "mod"

#6.0 Literatura

R.B. | Opis | Link
----|------|----
1 | Vježbe i skripte sa predmeta Programsko inženjerstvo  | http://elf.foi.hr/course/view.php?id=156
2 | Microsoft developer network  | https://msdn.microsoft.com/en-us/default.aspx
3 | Cjenik plaća studentskog centra  | http://www.sczg.unizg.hr/student-servis/cjenik/

1. Vježbe i skripte sa predmeta Programsko inženjerstvo

http://elf.foi.hr/course/view.php?id=156
2. Microsoft developer network

https://msdn.microsoft.com/en-us/default.aspx