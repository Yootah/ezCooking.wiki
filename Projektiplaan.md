# Tehnoloogiad
Kodeerimistkeeltest otsustasime kasutada: XHTML + CSS + Javascript + XSLT + PHP + MySQL, vajadusel ka Python. Samuti kasutame ülikooli serveriteenust ning Codeigniteri raamistikku.

# Meeskond ja tööjaotus
Esialgselt planeeritud, et Stanislav teeb andmebaasi, Mark teeb HTMl-i ja CSS-i, Juta paneb serveri üles(PHP), aga rollid võib hilisemalt veel täpsustada. Alustame ilma liidrita, ülesanded jaotatakse vabatahtlikkuse alusel. Iga liige saab panustada keskmiselt 5 tundi nädalas; arvestame ka sellega, et semestri keskpaik ja lõpp on teiste ainete lõikes töömahukamad kui muidu. Suhtlusvahendina kasutame Discordi, aga vajadusel toimub nädala lõpus füüsiline miiting.

# Esialgne ajakava

Hetkel on planeeritud võtteid 76 - 3 = 73 punkti mahus. Väljajäetud võte(te) saatus selgub projekti jooksul, aga enne 4. etapi lõppu. 

**1. etapp** - ettevalmistused
* Prototüüp
* Projektiplaan
* Rakenduse koodirepositooriumi üles seadmine

**2. etapp** - paika saab rakenduse skelett ja  lihtsam funktsionaalsus
* Rakenduse ülesseadmine testkeskkonda 
* Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustel
* Leheosade hilisem laadimine
* CDN failide test: kui CDN serverile ligipääs puudub kasutatakse kohalikku faili
* Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
* XML-põhiste keelte kooskasutus (HTML laiendamine teiste keeltega kasutades nimeruume elementide, töötlusjuhiste ja atribuutide eristamiseks)

**3. etapp** - rakenduse rikastamine keerukamate elementidega I
* Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu)
* Meldimise (i.k. log in) järel näidatakse lehte, millele kasutaja soovis minna (st. millele viidati)
* Veebilehel sisu esitamine kaardil
* Interaktiivne ehk rakendusesisene abiinfo
* AJAX viited (bookmarks)

**4. etapp** - rakenduse rikastamine keerukamate elementidega II
* Autentimine (ID-kaart)
* Autentimine (Facebook, Google Account, Live Id, OpenId, LDAP/Kerberos, ...)
* Andmete salvestamine andmebaasi
* Andmebaasi andmete esitamine (sh. JOIN lause)
* Agregeeritud andmete esitamine
* mitmekeelne kasutajaliides
* Võrguühenduseta kasutatav vähemalt osa funktsionaalsust
* Andmete surumine (st. data push)


**5. etapp** - optimeerimine
* Päringute arvu ja mahu piiramine (st. veebirakenduse optimeerimine, sh. cache päiste kasutamine, Google PageSpeed?) 

**6. etapp** - testimine 
* Automaattestid
* Jõudlustestid

**7. etapp** - viimased lihvid  
võtted puuduvad  
  
**Hetkel välja jäetud**:
* Pangalingi kasutamine

**Ühtlasi jälgime kogu aeg, et võtete teostamise tulemusel jääb rakendus vastama jooksvalt hinnatavatele standarditele.**

#Use Cases: 
* 1. Kasutajana soovin olla võimeline sisse logida lehele, et postitada oma retspete ja hinnata teiste omi.
* 2. Kasutajana soovin sisse logides olla võimeline nägema oma profiililehte ning personaalseid postitusi/hinnanguid.
* 3. Kasutajana sooviksin pealehel näha kõiki uuendusi ning valikuliselt("News" nupult rippmenüüna) oma tellimusi ning populaarseid postitusi, et saaksin soovitud ülevaadet lehe aktiivsusest
* 4. Kasutajana tahan olla võimeline jagada retsepte, et jagada kogemusi teistega.
* 5. Kasutajana soovin olla võimeline näha teiste postitusi ja neid hinnata.
* 6. Kasutajana retsepti lisades soovin olla võimeline lisama koostisained koos kogustega, et oleks selgem ülevaade retseptist.
* 7. Kasutajana retsepti lisades, soovin olla võimeline lisama koostisainete tootjat ja poodi, kust nad on ostetud, et lihtsutsada retsepti järgimist.
* 8. Kasutajana soovin olla võimeline lisama oma retseptile pilti roast, et lugejatel oleks parem ülevaade.
* 9. Kasutajana retsepti koostiosi nähes soovin, et need oleksid pandud paremale poole ekraani nimekirja, kergema nähtavuse jaoks.
* 10. Kasutajana soovin, et muretsetud koostisade asukohad oleks nähtavad kaardil, mis teeks ülevaate kergemaks.
* 11. Kasutajana soovin olla võimeline nägema suvalist postitust, vajutades ekraani paremas osas olevat nuppu "Random", et leida midagi huvitavat.
* 12. Kasutajana soovin, et postitused pealehel oleks ajaliselt jagatud märgendiga, et näha selle retsepti vanust.
* 13. Kasutajana soovin, et retsepti lisamisel oleks võimalik lisada ka lühikirjeldus, mida näidataks avalehel.
* 14. Kasutajana soovin, et leheküljel oleks võimalik keelt vahetada parema arusaadavuse huvides.
* 15. Kasutajana soovin, et oleks kiirotsing, mis põhineks ainult sõnadel retsepti pealkirjas ning lühikirjelduses, et leida kiiresti soovitud retsepti.
* 16. Kasutajana soovin, et oleks täpsem otsing, tänu millele saaks täpsustada retsepti loomise aega ning kategooriat, juhuks kui kiirotsing ei anna soovitud vastet.
* 17. Kasutajana soovin, et profiililehele ei oleks võimalik siseneda, kui ei ole saidile sisse logitud, sest see vähendaks segadust.
* 18. Kasutajana soovin, et proofililehel oleks võimalik  
	a) vahetada parooli,   
	b) muuta nime,  
	d) hallata tellimusi  
	c) ning hallata oma postitusi,  
     sest see tooks kasutajaga seotud asjad kokku ühte kohta.
* 19. Kasutajana soovin retsepti luues, olla võimeline kirjeldama seda sammudena, et teha selgemaks retsepti järgimine.
* 20. Lehekülje administraatorina, soovin olla võimeline postitusi eemaldada, et saaks modereerida kvaliteetseid postitusi.
* 21. Lehekülje administraatorina sooviksin olla võimeline eemalda inimesi leheküljelt, et inimesed kelle ei ole kõige paremad tagamõtted ei saaks probleem korraldada.
* 22. Lehekülje kasutajana soovin, et oleks näha kui sisse logimine ei õnnestu, et ei tekiks segadust.
* 23. Lehekülje kasutajana soovin, et oleks võimalik registeeruda leheküljele ning saaks valida nime, parooli, kinnituseks vanust ja soovi korral pilti, et postitada lehele.
* 24. Lehekülje administaatorina soovin, et vajadusel oleks võimalik kasutajatele ligipääs uuesti pakkuda, juhul kui on tehtud ebaaus muudatus.
* 25* Lehekülje kasutajana soovin, et oleks võimalik näha kaarti paremal pool lehel, et oleks näha kus ma olen.