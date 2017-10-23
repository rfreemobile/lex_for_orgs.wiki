Informacje dla osób zbierających datki w Polsce.

(Disclaimer: nie jesteśmy prawnikami, podane tu informacje to szkic i mogą być całkowicie błędne!)

--- 

## Autor

auto

Open-Source tzn:

* dany projekt może również otrzymywać część pracy komercyjnie.  
* jeden Autor może na raz otrzymywać datki tak jak tu opisano (bo np działa społecznie odnośnie projektu) jak i działać komercyjnie (np na umowę tworzyć jego część).  
* projekt jest ogólnie open-source, chociaż może on wyróżnić podmiot komercyjny który ma więcej praw, np może zmieniać licencję na przyszłość (ale nie może nikt anulować starych).
* dany podmiot komercyjny może zarabiać komercyjnie też na wsparciu płatnym, lub też np wydając wersję gdzie domyślnie ten podmiot dostaje część funduszy lub sprzedaje reklamy; natomiast nie może zakazać innym podmiotom wydać swojej własnej wersji.    

Autor rejestrują się na portalu www DONATEME, podaje **pseudonim** oraz podaje na zapas **kilka** adresów Bitcoin konkretnych, oraz 1 ogólny dla wpłat anonimowych.

## Darczyńcy

1) btc-anon: wpłacają anonimowo BTC na konto ogólne danego autora.
2) usd-bank: Wpłacają na konto bankowe (PLN, USD, EUR), tam widać ich dane.  
3) btc-register: 

Rejestrują się jako darczyńcy, równocześnie oświadczają iż nigdy nie wpłacili i nie wpłacą oni metodą (1) ani metodą (2) (a w innym wypadku policzy się to indywidualnie wyjątkowo tak aby datki od nich rejestrowane połączyć z bankowymi i btc-anonimowymi).

2) Lub wpłacają podając kim są (np nr paszportu). Numer ten nie jest sprawdzany. Zakłada się działanie w dobrej wierze.

Aby działać w trybie 2, najpierw podają te swoje dane, wówczas dostają adres Bitcoin który jest unikalny jeden dla tupli danych: {darczyńca, programista-odbiorca}.

Jeden darczyńca może mieć tylko 1 konto w portalu DONATEME, np. nie ma prawa założyć jednego konta jako PESEL-123456789 a drugiego jako PrawoJazdy-ABCD1234567 co by nas zmyliło i nie zauważylibyśmy iż to ta sama osoba.

Wszelkie wpływy na ten adres są liczone jako datki od tego darczyńcy.
(Mimo iż ktoś inny może znaleźć adres i tam wysyłać, ale po co, idiotyzm).

Datki anonimowe są liczone tak jakby były w najgorszym razie od darczyńcy który wpłacił najwięcej.

Przykładowo `Bob` dostał (w ostatnich 5 latach)
* 5000$ anonimowo
* 5000$ anonimowo
* 5000$ anonimowo
* 2000$ od darczyńcy X
* 2000$ od darczyńcy X
* 3000$ od darczyńcy Y
* 9000$ od darczyńcy Z
* 12000$ przelewem bankowym od darczyńcy Q



--- 

Hi, I am `Bob`, a developer working on project `projectname`
you can donate to me:

1) Bitcoin address `...` (then I get around 20% less money due to taxes)

2) Bitcoin to same address but use this website: https://DONATEME.XYZ/`projectname`/`bob`
and I will receive entire donation (or pay lower tax, 0% 7% 12%)



Site DONATEME

Hi,
here you can declare your donation for user `Bob` (regarding project `projectname`).

If you just provide country and some unique-number,  
then `Bob` will receive more money (pay less tax),  
and you can optionally go into wall of fame.  

Select:
1. [ login - I already registered here as donor (log in as donor) ]  
2. [ register - I did not register here as donor yet ]


1. Hello, please log in as the donor:
email: ......  
password: ......
Reset Password ->  Please give your email .... ; Password reset link was sent.



2. Register as frist-time (for `bob`) donor:
Country: ......  
E-mail: ..... (all domains allowed)
ID-document: [Passport Serial Number] / NIP (only for Poland) / Government ID card SN / Address of residency  
ID-details: [...........]  (in case of address this is the full posting address)  
[ ] I want to receive at most monthly notifications to this e-mail about `bob`, `project` or DONATEME.    

We store this data only for purpose of accounting donations.  
We need to story copy of some of data for tax purposes sadly, but otherwise you can delete or modify the account.

[ OK ]



Logged in as donor.

Donate to `bobfoo` (regarding `project1`).

So far you donated to `bobfoo` total of at most {......} USD (estimated by our accounting, looking
at dates of arriving Bitcoin donations).

If you donate up to 1000 USD then this is money is fully given to `bobfoo`. 
If you donate up to 2500 USD then 12% is lost to taxation, rest is for `bobfoo`.  
If you donate up to 5000 USD then 16% is lost to taxation, rest is for `bobfoo`.  
Anything above - 20% if lost to taxation.  

If you're going to donate a lot, you can consider donating also to separate
people in this project `project1`, e.g. to: `alice` (0$ so far), `charlie` (500$ so far)
or `dave` (300$ so far).

You can also convince your friends to help this project as well, ew hope this project can be useful for you all.


---




W Polsce dana osoba prywatna może otrzymać datki i nie płaci od nich żadnego podatku ani ona, ani darczyńca (przynajmniej Polski darczyńca, a inni to zależnie od ew dodatkowych przepisów ich kraju), pod takimi warunkami:

* otrzymane datki są do kwoty **4902 PLN na jednego darczyńcę**
* * Limit ten zeruje się co 5 lat (TODO: jak liczone 5 lat?)
* * w razie przekroczenia kwoty łącznej, opodatkowaniu podlego część przekraczająca limit, np dla jeden darowizny na 8000 podatek będzie więc od 8000-4902 złotych
* osoba obdarowana
* * może podać z jakiego powodu zbiera datki, chociaż NIE musi być to cel pożytku publicznego
* * NIE musi się identyfikować danymi osobowymi, może podwać np. pseudonim twórczy
* * jest rezydentem podatkowym Polski
* darczyńca
* * może być z dowolnego kraju i rezydentem dowolnego kraju
* * nie musi się identyfikować
* prawnie żadne ewidencjonowanie datków nie jest wymagane, jednakże warto to zbierać aby móc łatwiej wskazać źródło wzbogacenia się

Zalecany sposób działania:

* programista ma pseudonim np "Bob"
* Bob tworzy program OpenSource
* Bob podaje publicznie adres portfela Bitcoin, jako adres na datki: `Hi, I Bob am developer on ProjectFoobar, my Bitcoin donations address is: 3...... ; If you are donating to me second (or further) time per 5 years, then please use this form LINK to declare that.`




