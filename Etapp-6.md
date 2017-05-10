Kuuendaks etapiks tegime veel kaks 3punkti võtet:
* (võte 2.3) Autentimine (Facebook, Google Account, Live Id, OpenId, LDAP/Kerberos, ...)
* (võte 2.1) Andmete surumine

Facebookiga autentimiseks on nüüd {sisselogimislehel](http://ezcooking.cs.ut.ee/login) sinine f-tähega nupp ning andmete surumine toimub pealehel, kui vahepeal lisandub uus uudis: siis leht uuendab ennast ise, ilma et kasutaja peaks midagi tegema. Selleks saadetakse iga 10 sek tagant serverile päring viimase retsepti id kohta. Ja kui see erineb esimesest uudistelehel olevast retseptist, siis lehte uuendatakse. 

Samuti tegime viimased 6punkti võtted:
* (võte 3.2) Päringute arvu ja mahu piiramine
* (võte 3.3) Automaattestid
* (võte 3.4) Jõudlustestid

Neist kõigist aga lähemalt meie [optimiseerimisraportis](https://github.com/Yootah/ezCooking/wiki/Optimization).
 
