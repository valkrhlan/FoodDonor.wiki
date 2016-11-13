#1. Baza podataka

Tablica korisnik je tablica koja sadrži zajednička obilježja za sve tipove korisnika. Kao primarni ključ koristit će se atribut id. Atribut email predstavlja oznaku korisničkog imena .
Tablica tip sadrži moguće tipove korisnika koji nam kasnije služe za definiranje akcija kojima korisnik ima pristup. Trenutno su moguće vrijednosti : „volonter“,“ donor“ i „potrebiti“.
Tablica fizicka i pravna su dvije potkategorije korisnika. Tablica fizicka predstavlja dodatne informacije o tipu kor__isnika „volonter“. Tablica pravna predstavlja dodatne atribute koje mora imati potrebiti korisnik ili donor ako pretpostavimo da takvi korisnici moraju biti poduzeća ili urduge, a ne pojedinci.
Tablica paket ima prema tablici stavka vezu n-n te se za prikaz svih stavki hrane u paketu koristi pomoćna tablica _stavka_paketa_.

![ERA model](http://i.imgur.com/VM8kQIN.png)
Slika 1. ERA model baze podataka

#2. Web servis
     Kako našu aplikaciju istovremeno može koristiti više korisnika koji trebaju podatke iz zajedničke baze napravljen je PHP web servis. Pripadni web servis je RESTfull tipa te se za dohvaćanje ili manipulaciju podataka treba organizirati određena struktura URL-a. Link na github repozitorij web servisa je: https://github.com/valkrhlan/FoodDonorWebservice
    Kao nepromjenjivi dio tj. baseUrl u aplikaciji korišten je url: https://air-web-service.000webhostapp.com/webservice/ . Za prvu fazu su implementirane četiri metode, a njihov naziv, HTTP metodu i url možete vidjeti u tablici 1. Metode web _servisa_. Pristupni url se kreira tako da _baseUrl_-u dodamo url metode.

WS METODA | HTTP METODA | URL
---|---|---
Dohvati sve gradove | GET | gradovi/all
Prijava | GET | prijava/{email}/{lozinka}/
Registracija volontera | GET | registracija/{metoda}/{email}/{lozinka}/{oib}/{grad}/{adresa}/{kontakt}/{ime}/{prezime}/
Registracija volontera | GET | registracijaOstali/{metoda}/{email}/{lozinka}/{oib}/{grad}/{adresa}/{kontakt}/{naziv}/{tip}/



