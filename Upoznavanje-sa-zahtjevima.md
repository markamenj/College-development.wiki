
Ovdje ćemo ukratko objasniti što se zahtijeva izradom aplikacije pod nazivom Tv serije. Kao što smo već u uvodnom dijelu naveli, aplikacija će služiti za dobavljanje informacija o tv emisijama. Ovaj proces se temelji na nekoliko informacija koje bi korisniku trebale biti dostupne te na učesnicima:
- korisnik
- administrator
- moderator

Svaka tv serija ima neke svoje informacije koje su javnosti dostupne.Naša aplikacija će podržavati evidenciju i prikaz tih informacija.
Nakon izvršenih ovih zadataka koji će omogućiti izradu same aplikacije i izrade ponude za klijenta,nadam se da ću uspješno obraniti projekt.KOrisniku se mora omogućiti unošenje informacija o pogledanim epizodama,Međutim bitno je da korisnik to može učiniti samo sa serijama koje već jesu u bazi podataka.

Ovaj projekt će se odijeliti na nekoliko modula:
* korisnički modul
* moderatorski modul
* administratorski modul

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