# JÕUDLUSTESTID
(Tehtud: Etapp 6)
Selles etapis me jooksutasime jõudlusteste selleks, et kontrollida, kui kiiresti meie veebirakendus jookseb. Selleks kasutasime Apache JMeter'it. "Thread Group"-i seaded olid sellised, panime 25 kasutajat, ja kokku +-60 loop'i. Lisaks oli tehtud mitu testi väikse Thread'i arvuga, osa nendest ei oli lisatud lõpp tulemusele. Kogu töötamise aeg: 10 minutit

![JMeter test Results](http://i.imgur.com/jhDPtnC.png)

Kõik leheküljed laadisid keskmiselt kiiremini kui 0,5 sekundit. See annab võimalust võrrelda lehtede suurust nende jooksutavusega.

## Brauseri laadimise analüüs

Lisaks uurisime, kuidas toimub lehtede laadimine arvutisse. Siin on näidatud, kuidas laaditakse elemendid [Log In lehe](http://ezcooking.cs.ut.ee/login#/simple) jaoks:

_'Full page reload' (Ctrl + F5) kaudu_
![Full page reload](http://imgur.com/l5Z7q1G.png)

_Ja tavalise 'reload' (F5) kaudu_
![Browser Full Reload](http://imgur.com/TWZk3zB.png)

On näha, et osa andmetest laaditakse cache'ist tavalise lehe uuendamisel.


# Pärast Optimeeringut:

Jooksutasime samad testid pärast optimeerimise faasi, samade seadetega. Jooksutamse aeg: 7,5 minutit. 
![JMeter test Results](http://imgur.com/EOPg8Y4.png)
Paranenud on ka keskmine.

_'Full page reload' (Ctrl + F5) kaudu_
![Full page reload](http://imgur.com/x8KW36Y.png)

_Ja tavalise 'reload' (F5) kaudu_
![Browser Full Reload](http://imgur.com/lb4QBzs.png)