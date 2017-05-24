Viimaseks etapiks tegime põhiliselt kosmeetilisi muudatusi ja bugfixe... aga ka lisasime ühe funktsionaalsuse ja palju toredaid retsepte!
## Täpsem otsing
Meil oli eelnevalt [Advanced search](http://ezcooking.cs.ut.ee/search#/advanced) leht, mis tegelikult ei töötanud. Nüüd aga on võimalik teostada täpsem otsing retsepti autori järgi! Otsing töötab nii, et kuvatakse retseptid autoritelt, kelle kasutajanimi sisaldab otsinguväärtust. Pealkirja seejuures võib, aga ei pea sisestama. Kui pealkiri on ka olemas, siis tehakse "and"-otsing ehk näidatakse ainult neid retsepte, mis rahuldavad mõlemat kriteeriumit. Otsustasime teha nii, sest vastasel juhul (või-otsinguga) näidataks mõnel juhul liiga palju tulemusi.  
## Otsingu sorteerimine
Varem sai meil otsingutulemused kätte ainult ajalises järjekorras. Nüüd saab valida, as need sorteeritakse aja, autori nime või pealkirja järgi. Kusjuures rakendasime sellise turvameetme, et kui html-päring vahele võtta ja raadionupu väärtust muuta, siis asi ei lähe katki, [vaid näidatakse tulemusi vaikimisi aja järgi](https://github.com/Yootah/ezCooking/blob/2dc536c587aca223819243c6f953925aaf70aa12/Codeigniter/application/models/Search_model.php#L30-L31).
## Kenam profiilileht
Profiiliehele tegime järgmised muudatused:
* Tervitus on nüüd kenas fondis
* Leht ei ole enam "küsimärkidega" (intervaktiivne abiinfo) üle puistatud, viisime need miinimumini ja paigutasime viisakamalt
* Retseptide arv tuleb paremini esile (ja on samuti paremas fondis)
* Retseptide tabel on ilusamini joondatud ning eristub paremini ülejäänud lehest
* Retsepti kustutamise nupp ei ole enam hall ja _generic_, vaid väike punane ristike tabeli ääres - piisavalt kaugel, et mitte kogemata vajutada
* Uue postituse nupp on nüüd siin lehel!

## Muud parandused
* Tõime tagasi [google mapi](http://ezcooking.cs.ut.ee/aboutus), mis kadus vahepeal ära, sest olime kogemata API skriptiviited välja jätnud ja meie API võti vist ka aegus. 
* Täiendasime tõlkeid: nüüd on ära eksimise leht (nt http://ezcooking.cs.ut.ee/nothing) ning [väljalogimise leht](http://ezcooking.cs.ut.ee/logout) saadaval ka eesti keeles. 
* Leheüleselt on lisatud ka muid pisemaid tõlkeid, mida pole ehk tarvis loetleda...
* SQL ohutus: eelnevalt oli meil mõnes kohas SQL päring koostatud _string concatenation_'i teel. Muutsime need kohad ära kasutamaks codeigniteri eeldefineeritud päringuid, et kasutajasisendit saniteeritaks. Vt näiteks Search_Model muudatusi [siin commitis](https://github.com/Yootah/ezCooking/commit/2dc536c587aca223819243c6f953925aaf70aa12).
* Parandasime seda, kuidas andmeid andmebaasis hoitakse. Nüüd ei "kärbita" väärtuseid(varem olid String length piirangud liiga väikesed, võis olla nt 'tablesp' 'tablespoon' asemel)

## Väiksemad kosmeetilised muudatused
* Navigatsiooniriba on paremini joondatud (keeled paremal ääres) ning nupud olulisuse järjekorras
* Meil on uus isetehtud logo!
* Saime lahti inetust külgribast! Selle nupud on nüüd rakenduse eri lehtede (pealehel ja profiilil)
* Kõik lehe nupud on nüüd ühte värvi (tumesinised), välja arvatud uue retsepti loomisel koostisosade/sammude lisamine - sest muidu tekiks prioriteedikonflikt retsepti postitamise nupuga.
* [Pealehe](http://ezcooking.cs.ut.ee) nuppudel (uudiste all) on nüüd pisipildid
* Uudiste, Otsingu ning Meist lehel on pealkirja ees samuti isetehtud pisipildid. Need teevad veebilehe natuke elavamaks!
* Sisukaardi link on footeris
* Sisukaart ise on korrastatud - sisselogitud/külalise lingid eraldi ning konkreetseid postitusi ei näidata (aga saab minna juhusliku postituse lehele) 
* ja kõige lõpuks...

## ...meie maskott!
Meie pealehe allosas on nüüd isetehtud illustratsioon. See on kiisukokk Spattie, kes armastab lihtsaid retsepte ^_^   
![Spattie the kitty cook](http://ezcooking.cs.ut.ee/images/kitty_cook.png)  

Meil on veel mõned kosmeetilised ideed, mille võime viimasel hetkel ellu viia... aga detailid on hetkel salastatud!