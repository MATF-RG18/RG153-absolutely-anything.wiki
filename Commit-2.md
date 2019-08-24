#### Za ovaj commit:
Implementirano crtanje oblaka, kao i randomizacija boja za sve objekte. Oblaci su implementirani veoma slicnom funkcijom kao krosnja drveta. Randomizacija boja je implementirana kao biranje izmedju jedne od N boja, konacan broj boja je potreban da bi, kada se iskljucuju odnosno ukljucuju boje, da se se moze deterministicki odrediti koje boje su pozeljne. Za sada su implementirane samo crvena, plava i zelena boja (implementirano je tako sto se menja odredjena koordinata jedne te iste opse boje u zavisnosti od nasumicnog broja koji ide od 1 do 3).Takodje je implementiran je veoma jednostavan sistem gde se ukljucuju ili ukljucuju odredjeni elementi. Za sada funkcionise tako sto svaki objekat moze da bude nacrtan samo ako su prisutni odnosno aktivni svi njegovi atributi.

![](https://i.imgur.com/rOscxNn.png)


#### Za sledeci commit:
Potrebno je implementirati bolju logiku, potencijalno zapravo trigger-like logiku pri koriscenju atributa, odnosno da neki atribut moze da generise ili degenerise razlicite objekte u zavisnosti od prethodnog stanja. Takodje potencijalno treba poceti drugi nivo.