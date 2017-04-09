Neljanda etapi lõpuks saavutasime:
* Leheosade hilisem laadimine (võte 1.5)
* interaktiivne ehk rakendusesisene abiinfo (võte 1.6)
* AJAX kasutamine (võte 2.4)
* Veebilehel sisu esitamine kaardil (2.5)
* (parandatud) XML põhiste keelte kooskasutus (võte 2.7)
* mitmekeelne kasutajaliides (võte 2.8)
* Autoriseerimine (st. ainult meldinutele kättesaadav funktsionaalsus ja sisu) (võte 2.9)

## Ülevaade tegevustest

Stanislav ehitas meile keerulise autoriseerimissüsteemi, kasutades selleks Codeigniteri vormi valideerimise vahendeid.  Selle juurde käib ka võimalus registreerimata kasutaja eest sisu ära peita ja/või sisselogitud kasutajale seda rohkem näidata. Registreerimisel teostatav andmete salvestamine toimub nüüd läbi protseduuri. Samuti pani ta kirja kogu lang-failide põhisisu ning pani paika enamiku nende kasutuskohtadest. Lisaselt oli [uuendatud 404 lehe](http://ezcooking.cs.ut.ee/404) sisu. Varem oli see nähtav "Subs" lingi kaudu.

Mark lõpetas kakskeelse kasutajaliisese implementeerimise, tõlkides eestikeelsed variandid ja luues selleks vajalikud nupud-funktsioonid. Meie lehel on nüüd olemas lihtne sisukord, kust saab lehtedele ka skriptivabalt ligi. Plaanis on hiljem kuvada rohkem postituste linke. Hakkama saadi ka otsingulehega, mis kasutab andmete kuvamisel AJAXit. Kõige lõpuks sai meie infolehele ka Google Map, mis näitab meie tiimi koosolekupaika (Kvartali Hesburger).

Juta tegi pealehe korda, et sinna laaditaks retsepte uudistena (selleks kasutatakse parandatud XML-i). Neid saab ka juurde kuvada ja uudiste pealt otse retsepti leheküljele minna. Viimased on ka kohandatud andmebaasist andmete võtmiseks; kõik retsepti andmed veel nähtaval pole, täpsemalt keerulised andmekomplektid nagu sammud ja koostisosad. Veel lisati mitmele veebilehe elemendile interaktiivne abiinfo (märgiikoonid) ja tehti minimalistlik kasutaja profiilileht (nähtav sisselogitult).