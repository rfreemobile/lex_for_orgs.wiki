Informacje dla osób zbierających datki w Polsce.

(Disclaimer: nie jesteśmy prawnikami, podane tu informacje to szkic i mogą być całkowicie błędne!)

---

III-grupa podatkowa (osoby obce dają),

* 0% podatku do datków do 4902
* 12% podatku do datków do 10278 zl
* 16% podatku od datków do 20556 zl
* 20% powyżej

Art 4a pkt 1 ust 2 ustawy o spadkach i darowiznach - trzeba dokumentować wpłaty?

--- 

## Autor

Autor to rezydent Polski tworzący projekt OpenSource.

OpenSource lecz:

* Jeden Autor może na raz otrzymywać datki tak jak i działać komercyjnie nad projektem (np na umowę o dzieło, zlecenie, etat, tworzyć jego część, komercyjnie oferować różne usługi odnośnie projektu).
* Projekt jest OpenSource, chociaż może on wyróżnić podmiot (w tym) komercyjny który ma więcej praw, np może zmieniać licencję w przyszłość (ale nie może nikt anulować starych) lub ma prawa do oficjalnej nazwy, marki

Autorzy rejestrują się na portalu www DONATEME, każdy z nich podaje **pseudonim** oraz podaje na zapas **kilka** adresów BTC unikalnych + 1 ogólny.

## Darczyńcy

Ludzie mogą dotować pracę danego Autora na parę sposobów:

1) ANON: wpłacają anonimowo BTC na konto ogólne danego autora - domyślnie anonimowo  
2) BANK: wpłacają na konto bankowe (PLN, USD, EUR) - tam widać ich dane  
3) REGISTER: rejestrują się i dostają wówczas unikalne adresy BTC  

### Rejestrowani

Jeden darczyńca może mieć tylko 1 konto w portalu DONATEME.

Darczyńca oświadcza iż nigdy nie wpłacał innymi metodami, lub też wskazuje które wpłaty były od niego lub przynajmniej jaka była ich łączna wartość.
* to ustala jego Bilans, na 0 lub na wskazaną kwotę.  
* wpłaty anonimowe (metoda 1) które poda jako swoje są usuwane z puli ANON i liczone jako REGISTER

Pozostałe kwoty ANON są liczone tak jakby były wpłacone przez największego darczyńcę.

Największy darczyńca to największa z kwot BANK i REGISTER.

* zakładamy iż darczyńcy podają prawdziwe dane
* zakładamy iż darczyńcy mówią prawdę podając iż nie wpłacali innymi meteodami

# Przykład

Przykładowo `Bob` dostał (w ostatnich 5 latach)

* 5000$ ANON
* 5000$ ANON
* 2000$ REGISTER od darczyńcy X
* 2000$ REGISTER od darczyńcy X
* 3000$ REGISTER od darczyńcy Y
* 9000$ REGISTER od darczyńcy Z
* 12000$ BANK przelewem bankowym od darczyńcy Q

Największy darczyńca to 12000$.

Anonimowe wpłaty razem 10000$ są podatkowane tak jakby wpłacił je też Q czyli od razu od największego progu w tym wypadku (20%).

Darczyńca X jest rozliczany od 0, przez kolejne progi, razem 4000$ wpłacił

Analogicznie Y od 0, przez kolejne swoje progi.

Analogicznie Z przez swoje progi.


# Ogłoszenie

--- 

Hi, I am `Bob`, a developer working on project `projectname`
you can donate to me:

1) Bitcoin address `...` (then I get around 20% less money due to taxes)

2) Bitcoin to same address but use this website: https://DONATEME.XYZ/`projectname`/`bob`
and I will receive entire donation (or pay lower tax, 0% 7% 12%)

3) Bank account ....... IBAN/SWIFT ........ Recipient name: ....

### Email REGISTER

Aby się rejestrować jako darczyńca, w razie braku strony WWW, zamiast tego Darczyńca wyśle email według wzoru:

```
Chcę wpłacić dla Ciebie datek.
Jestem osobą posiadającą polski nr NIP ........

Wcześniej wpłacałem dla Ciebie na nie więcej niż 500 USD (na dzień wysłania) łącznie;
Nie posiadam konta na DONATEME.

Podaj adres Bitcoin do wpłaty.
```

## Strona DONATEME

Hi,
here you can declare your donation for user `Bob` (regarding project `project1`).  
Select:
1. [ login - I already registered here as donor (log in as donor) ]  
2. [ register - I did not register here as donor yet ]

1. Hello, please log in as the donor:
email: ......  
password: ......
Reset Password ->  Please give your email .... ; Password reset link was sent.

2. Register as frist-time (for `bob`) donor:
Country: ......  
E-mail: ..... 
ID-document: [Passport Serial Number] / NIP (Poland) / Government ID  
ID-details: [...........]  
[x] I want to receive e-mail notifications  
(*) I have NEVER before donated to `bob` either to general Bitcoin address nor Bank account
( ) I have before donated to `bob`, not more then amount [     ] USD
( ) I am not sure, maybe have donated before, you can contact me to discuss this later

We store this data only for purpose of accounting donations.  
We need to story copy of some of data for tax purposes sadly, but otherwise you can delete or modify the account.

[ OK ]

### Logged in as donor.

Donate to `bob` (regarding `project1`).

So far you donated to `bob` total of at most {......} USD
(estimated by our accounting, looking at dates of arriving Bitcoin donations).

If you donate up to ~1000 USD then this is money is fully given to `bobfoo`. 
If you donate up to ~2500 USD then 12% is lost to taxation, rest is for `bobfoo`.  
If you donate up to ~5000 USD then 16% is lost to taxation, rest is for `bobfoo`.  
Anything above - 20% if lost to taxation.  

If you're going to donate a lot, you can consider donating also to separate
people in this project `project1`, e.g. to: `alice` (0$ so far), `charlie` (500$ so far)
or `dave` (300$ so far).

You can also convince your friends to help this project as well, ew hope this project can be useful for you all.


---

