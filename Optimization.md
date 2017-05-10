# AUTOMAATTESTID
Koostasime vastavalt oma [kasutusjuhtudele](https://github.com/Yootah/ezCooking/wiki/Optimization) seitse automaattesti. Saime teada, et on mõistlik panna teatud sammud ootama, aga ka üldine kiirus lükata läiesti Slow peale, seste muidu küsitakse veebilehelt andmeid enne kui nad on laetud. Pärast seda viimast täiendust läksid kõik testid läbi. 
![Tests passed](http://i.imgur.com/S7CTS5f.png)
  
[Testid saab alla laadida siit](https://www.file-upload.com/f07enoud0xjw) (Free download -> ooteaeg 30s -> Create Download Link -> Click Here to Download)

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

# OPTIMEERING

Google Pagespeed andis meile esialgu järmised tulemused:
![Desktop before](http://i.imgur.com/39Zfxo7.png)
![Mobile before](http://i.imgur.com/nfM0Vnm.png)

Tulemuste parandamiseks tegime järgmist:
* minimeerisime Javascript ja CSS failid
* tõstsime lühemad CSS failid üheks suuremaks
* lisasime [.htacessi faili](https://github.com/Yootah/ezCooking/blob/3954a375e0ef95c34be24ec814a140e395bb363c/Codeigniter/application/.htaccess#L7-L66) koodi cache-kontrolli ja faili kompresseerimise jaoks
* märkisime config failis [gzipi kasutamise parameetri](https://github.com/Yootah/ezCooking/blob/master/Codeigniter/application/config/config.php#L478) TRUE'ks
* katsetasime asünkroonsete skriptidega, aga lõpuks jätsime need välja
  
Optimeerimise käigus juhtus meil suuremat sorti avarii, mille tõttu pidime koodi tunduvalt hiljem esitama. Millegipärast hakkas veebirakendus kuvama ainult pealehe inglisekeelset ja sisselogitud versiooni, kus ükski nupp ei tööta jne. Olime päris pikalt paanikas, proovisime ilma cache'ita, muutsime skriptide asukohta, siis võtsime hunniku muudatusi tagasi, et need hiljem uuesti tagasi panna... Pidime ka mitmed testitulemused maha arvama ning kõike uuesti tegema.  

Lõpuks me ei saanudki teada, mis avarii põhjuseks oli, sest ühel hetkel tegime kõik "hard refreshi" pealehele ja kõik hakkas maagiliselt tööle. Ülalnimetatud optimeeringud ikkagi säilisid, aga neile lisaks pidime ajutiselt kinni keerama Google Mapi API, sest sellega suhtlemine läks järsku katki ja keegi siiamaani ei tea, miks. Vahest toimus uuendus ja meil on ikka veel vana versioon. Selle katsume viimaseks etapiks uuesti tagasi tuua. 

# Pärast Optimeeringut:

Jooksutasime jõudlustestid pärast optimeerimise faasi, samade seadetega. Jooksutamse aeg: 7,5 minutit. 
![JMeter test Results](http://imgur.com/EOPg8Y4.png)
Paranenud on ka keskmine.

_'Full page reload' (Ctrl + F5) kaudu_
![Full page reload](http://imgur.com/x8KW36Y.png)

_Ja tavalise 'reload' (F5) kaudu_
![Browser Full Reload](http://imgur.com/lb4QBzs.png)

Google Pagespeedi hinnang paranes veidi:
![Desktop after](http://i.imgur.com/GEdBUCm.png)
![Mobile after](http://i.imgur.com/JDhh2v8.png)

Kuid paistab, et see tööriist ikkagi ei arvesta asjaoluga, et meil on nüüd küll lubatud gzip ja cache expiry time. Gzipi tõestuseks: 
![Gzip proof](http://i.imgur.com/9Mdn2tJ.png)
Ning YSlow annab meile ka parema hinnangu: 84 punkti  
![YSlow Grade](http://i.imgur.com/GrUxTHo.png)  
((varasemast pilti kahjuks pole, aga see oli enne samuti 70-midagi))
  
Kokkuvõttes võib öelda, et need mõõdikud töötavad kõik erinevalt ning see tekitas palju segadust. Kuid meie kiirus on tunduvalt paranenud ning optimeerimisvõtted on samuti tehtud. 