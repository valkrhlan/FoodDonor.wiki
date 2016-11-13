#1. Baza podataka

Tablica korisnik je tablica koja sadrži zajednička obilježja za sve tipove korisnika. Kao primarni ključ koristit će se atribut id. Atribut email predstavlja oznaku korisničkog imena .
Tablica tip sadrži moguće tipove korisnika koji nam kasnije služe za definiranje akcija kojima korisnik ima pristup. Trenutno su moguće vrijednosti : „volonter“,“ donor“ i „potrebiti“.
Tablica fizicka i pravna su dvije potkategorije korisnika. Tablica fizicka predstavlja dodatne informacije o tipu korisnika „volonter“. Tablica pravna predstavlja dodatne atribute koje mora imati potrebiti korisnik ili donor ako pretpostavimo da takvi korisnici moraju biti poduzeća ili urduge, a ne pojedinci.
Tablica paket ima prema tablici stavka vezu n-n te se za prikaz svih stavki hrane u paketu koristi pomoćna tablica _stavka_paketa_.

![ERA model](http://imgur.com/a/h8oXo)
Slika 1. ERA model baze podataka