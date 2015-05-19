# 1.0 Uvod

U sklopu izrade projekta iz kolegija Programsko inženjerstvo,ovaj projekt ima za cilj izradu aplikacije za pregled sadržaja tv serija.U ovome projektu se pokušava zadovoljiti želja korisnika za brz pristup informacijama o sadržaju unutar tv serija,kao i lagano dodavanje i moderiranje istih informacija.

Kako je u timu samo jedna osoba,radi jednostavnosti održavanja aplikacija će se pridržavati pravila modularnosti.Aplikacija će biti razdijeljena na nekoliko cjelina.Administratorska cjelina,moderatorska cjelina i korisnička cjelina.U izradi određene tv serije surađuju glumci i producenti.Također tv serije imaju određen broj epizoda,kao što i svaka epizoda ima svoje trajanje.A svaka tv serija se može i svrstati u svoj žanr.Te sve informacije će biti temelj koji će se koristiti za izfradnju ukupne aplikacije.

Ovaj projekt će biti odraditi kroz pojedine faze razvoja. Na početku je potrebno odrediti plan projekta te  definirati sve potrebne aktivnosti,  odabrati  tehnologiju  i  metodiku razvoja,odrediti ključne vremenske  trenutke razvoja našeg modula projekta,te za sve to definirati proračun koji će nam pobliže dati  vrijednost  našeg  projekta.  Nakon  toga  ćemo krenuti s izradom modela gdje ćemo korisničke zahtjeve preko UML dijagrama pretvoriti u modele koji će nam biti temelj izradu aplikacije. Na temelju ERA modela i izgenerirane baze tj. SQL skripte, dizajna aplikacije krenuti ćemo na izradu aplikacije, koja će biti u određenim dijelovima izrade testirana te detaljno dokumentirana u projektnoj dokumentaciji

# 2.0 Upoznavanje sa zahtjevima aplikacije

Ovdje ćemo ukratko objasniti što se zahtijeva izradom aplikacije pod nazivom Tv serije. Kao što smo već u uvodnom dijelu naveli, aplikacija će sluţiti za dobavljanje informacija o tv emisijama. Ovaj proces se temelji na nekoliko informacija koje bi korisniku trebale biti dostupne te na učesnicima:
- korisnik
- administrator
- moderator

Svaka tv serija ima neke svoje informacije koje su javnosti dostupne.Naša aplikacija će podržavati evidenciju i prikaz tih informacija.
Nakon izvršenih ovih zadataka koji će omogućiti izradu same aplikacije i izrade ponude za klijenta,nadam se da ću uspješno obraniti projekt.KOrisniku se mora omogućiti unošenje informacija o pogledanim epizodama,Međutim bitno je da korisnik to može učiniti samo sa serijama koje već jesu u bazi podataka.

Ovaj projekt će se odijeliti na nekoliko modula:
-korisnički modul
-moderatorski modul
-administratorski modul
Svaki modul će biti razvijan zasebno.Ali će se oni svi spajati na bazu podataka.Unutar baze podataka će presudnu ulogu imati ERA model jer će omogućiti spajanje modula u jednu  veću aplikaciju.

## 2.1 korisnički zahtjevi
Definiranjem korisničkih zahtjeva stvoriti ćemo temelj za izradu aplikacije. Ovaj projekt će korisničke zahtjeve koji dolaze iz poslovne domene najprije pokušati razumjeti u potpunosti da bi ih zatim mogao specificirati primjenom alata za modeliranje, u našem slučaju UML alata VisualParadigm koji će omogućiti osnovu za aplikaciju. Svaki modul aplikacije ima posebne zahtjeve.Ti zahtjevi su:
-pregled serija i informacija o njima
-dodavanje informacija o pregledanim serijama
Nakon definiranih i priopćenih korisničkih zahtjeva kreće se dalje u razradu projekta.

# 3.0 Izrada plana projekta

Plan projekta moram napraviti kako bi definirao tehnologiju pomoću koje ćemo ostvariti konačno rješenje te
metodike koje ćemo koristiti kod rješavanja problema. Također moram definirati i ključne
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