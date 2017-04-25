# Võtted
Viiendaks etapiks saime tehtud: 
* Agregeeritud andmete esitamise (1.3) [funktsiooni väljakutse siin](https://github.com/Yootah/ezCooking/blob/8e788ed797f7037b131906e7db53c89af2dffac9/Codeigniter/application/models/Profile_model.php#L4-L9)
* Interaktiivne abiinfo rohkemates kohtades (1.6) [näiteks siin](https://github.com/Yootah/ezCooking/blob/8e788ed797f7037b131906e7db53c89af2dffac9/Codeigniter/application/views/footer.php#L5-L23), aga ka headeris ja profiililehel.
* Veidi kohmakalt AJAX viited (1.7) Meil saab salvestada ning edasi/tagasi navigeerida nii Simple Search (http://ezcooking.cs.ut.ee/search#/simple) kui kas Advanced Search (http://ezcooking.cs.ut.ee/search#/advanced) režiimis olevale **tühjale** otsingulehele. Režiime saab vahetada vastavast nupust, vaikimisi tuleb ette lihtotsing. See ei toimi küll otsingutulemustega lehega, aga vahest esitamiseks juba piisab. Laiendatud otsing on ka alles arendamisel. 

(Late addition)
* [Pangalingi kasutamine](https://courses.cs.ut.ee/2017/vl/spring/Main/PangalingiKasutamine) (2.2). Üldiselt, on sarnane Võistlusportaali struktuuriga, aga kasutasime Swedbank'i [dokumendi pangalingist](https://www.swedbank.ee/static/pdf/business/d2d/paymentcollection/Pangalingi_paringute_tehniline_spetsifikatsioon_09_10_2014_eng.pdf), et koostada seda vormi. On küll mitu esteetilist asju, mis on võimalik lisata, aga tundub, et üldine vorm on korrektne. (http://ezcooking.cs.ut.ee/donation). Väljaspoolt on see teenus kättesaadav "About Us" leheküljelt.

# Funktsionaalsused
Saime valmis üsna mitu keerulist funktsionaalsust, nende seas
* RETSEPTI LISAMINE!!! Sisselogitud kasutaja näeb nüüd külgribal Uue Postituse nuppu ning saab oma retsepti meie andmebaasi sisestada. Kasutame selleks kordamööda 4 protseduuri, sest meil on andmebaasis retsepti, koostisosade ja juhiste jaoks 4 erinevat tabelit. 
* Retsepti andmete vaatamine. Retseptilehel (nt http://ezcooking.cs.ut.ee/post/21) näeb nüüd ilusti tabelina koostisosi ja kenama kujundusega loendis juhiseid. Selleks on kasutuses andmebaasivaated. 
* Profiilileht. Sisselogitud kasutaja näeb nüüd oma profiililehelt oma postitusi ja nende arvu (seotud võttega 1.3). Profiililehe pealkiri on nüüd personaalne tervitus. Proovi sisse logida kasutajaga admin, parooliga admin - tal on 2 postitust. 
* Peaaegu toimiv annetuste leht (http://ezcooking.cs.ut.ee/donation), mille lingi leiab About Us lehelt, kõige alt.

# Raskused
Tahtsime teha selleks etapiks ära mõlemad testimisega seotud võtted, aga ei saanud aru, kuidas Selenium töötab. Lisaks pole me veel kindlad, kas meie uuest kasutajalugude/funktsionaalsuste komplektist piisab, seega testid jäävad ikkagi järgmiseks korraks.  
AJAXi viiteid ja laiendatud otsingut on väga keeruline kombineerida. Ideaalis tahaks, et need töötaksid ka otsingutulemustega, aga me lõpuks ikkagi ei suutnud lahendada andmete salvestamist.  
Tahtsime teha ka Facebooki autentimist, CDN failide kasutusega seotud võtet ja andmete surumist, aga need jäid lõpuks liiga segaseks ning nende uurimine võttis meilt tohutult aega.  

# Muudatused kavas
Otsustasime jätta oma esialgsetest kasutajalugudest välja punktid, mis seonduvad hindamise, tellimise (subscription) ja administraatori eriõigustega, sest nende implementeerimine ei tundu meie senise tempoga eriti realistlik. Neid oli 6 ning alles on endiselt tervelt 18 punkti (mis on ka 95% ulatuses implementeeritud): 
1. Kasutajana soovin olla võimeline sisse logima lehele, et postitada oma retspete ja vaadata teiste omi.
1. Kasutajana soovin sisse logides olla võimeline nägema oma profiililehte ning personaalseid postitusi.
1. Kasutajana sooviksin pealehel näha kõiki uuendusi, et saaksin soovitud ülevaadet lehe aktiivsusest
1. Kasutajana tahan olla võimeline jagama retsepte, et jagada kogemusi teistega.
1. Kasutajana retsepti lisades soovin olla võimeline lisama koostisained koos kogustega, et oleks selgem ülevaade retseptist.
1. Kasutajana retsepti lisades, soovin olla võimeline lisama koostisainete tootjat, et lihtsutsada retsepti järgimist.
1. Kasutajana soovin olla võimeline lisama oma retseptile pilti roast, et lugejatel oleks parem ülevaade.
1. Kasutajana soovin olla võimeline nägema suvalist postitust, vajutades ekraani paremas osas olevat nuppu "Random", et leida midagi huvitavat.
1. Kasutajana soovin, et postitused pealehel oleks ajaliselt jagatud märgendiga, et näha selle retsepti vanust.
1. Kasutajana soovin, et retsepti lisamisel oleks võimalik lisada ka lühikirjeldus, mida näidataks avalehel.
1. Kasutajana soovin, et leheküljel oleks võimalik keelt vahetada parema arusaadavuse huvides.
1. Kasutajana soovin, et oleks kiirotsing, mis põhineks ainult sõnadel retsepti pealkirjas ning lühikirjelduses, et leida kiiresti soovitud retsepti.
1. Kasutajana soovin, et profiililehele ei oleks võimalik siseneda, kui ei ole saidile sisse logitud, sest see vähendaks segadust.
1. Kasutajana soovin, et proofililehel oleks võimalik näha oma postitusi, sest see tooks kasutajaga seotud asjad kokku ühte kohta.
1. Kasutajana soovin retsepti luues, olla võimeline kirjeldama seda sammudena, et teha selgemaks retsepti järgimine.
1. Lehekülje kasutajana soovin, et oleks näha kui sisse logimine ei õnnestu, et ei tekiks segadust.
1. Lehekülje kasutajana soovin, et oleks võimalik registeeruda leheküljele ning saaks valida nime ja parooli, et postitada lehele.
1. Lehekülje kasutajana soovin, et oleks võimalik näha kaarti "Meist" lehel, et näha kus on projekti tegijate "kokkusaamine".