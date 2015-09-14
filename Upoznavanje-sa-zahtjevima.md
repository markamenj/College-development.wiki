# 1 Uvod
U sklopu izrade projekta iz kolegija Programsko inženjerstvo,ovaj projekt ima za cilj izradu aplikacije za pregled sadržaja tv serija. U ovome projektu se pokušava zadovoljiti želja korisnika za brz pristup informacijama o sadržaju unutar tv serija, kao i lagano dodavanje i moderiranje istih informacija. Aplikacija će biti razdijeljena na nekoliko cjelina. Administratorska cjelina,moderatorska cjelina i korisnička cjelina.

Ovaj projekt će biti odrađen kroz pojedine faze razvoja. Na početku je potrebno odrediti plan projekta te definirati sve potrebne aktivnosti, odabrati tehnologiju i metodiku razvoja,odrediti ključne vremenske trenutke razvoja našeg modula projekta,te za sve to definirati proračun koji će nam pobliže dati vrijednost našeg projekta. Nakon toga ćemo krenuti s izradom modela gdje ćemo korisničke zahtjeve preko UML dijagrama pretvoriti u modele koji će nam biti temelj izradu aplikacije. Na temelju ERA modela i izgenerirane baze, dizajna aplikacije krenuti ćemo na izradu aplikacije, koja će biti u određenim dijelovima izrade testirana te detaljno dokumentirana u projektnoj dokumentaciji

# Specifikacija zahtjeva
Ovdje ćemo ukratko objasniti što se zahtijeva izradom aplikacije pod nazivom Tv serije. Aplikacija će služiti za dobavljanje informacija o tv emisijama. Ovaj proces se temelji na nekoliko informacija koje bi korisniku trebale biti dostupne te na učesnicima:
- korisnik
- administrator
- moderator

Svaka tv serija ima neke svoje informacije koje su javnosti dostupne. Naša aplikacija će podržavati evidenciju i prikaz tih informacija. Nakon izvršenih ovih zadataka specificiranja i modeliranja koji će omogućiti izradu same aplikacije i izrade ponude za klijenta, nadam se da ću uspješno obraniti projekt. Korisniku se mora omogućiti unošenje informacija o pogledanim epizodama.
Unutar baze podataka će presudnu ulogu imati ERA model jer će opisati sadržaj baze podataka.

## Korisnički zahtjevi
Definiranjem korisničkih zahtjeva stvoriti ćemo temelj za izradu aplikacije. Ovaj projekt će korisničke zahtjeve koji dolaze iz poslovne domene najprije pokušati razumjeti u potpunosti da bi ih zatim mogao specificirati primjenom alata za modeliranje, u našem slučaju UML alata VisualParadigm koji će omogućiti osnovu za aplikaciju.

Req. no. | Zahtjev
----|------|----
1 | Aplikacija mora omogućiti dodavanje serija u aplikaciju.
2 | Aplikacija mora omogućiti dodavanje informacija o glumcima i osoblju u aplikaciju.
3 | Aplikacija mora omogućiti ažuriranje korisničkih informacija o seriji.
4 | Aplikacija mora omogućiti autentifikaciju moderatora i administratora.
5 | Aplikacija mora omogućiti kontrolu informacija unutar aplikacije.