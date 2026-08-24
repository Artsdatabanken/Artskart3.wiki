##Presisjon i Artskart

Presijon er viktig metadata for funnet. Sånn som det er i dag er presisjon koblet til lokalitet 1 til 1. Men som også må følge funnet. Og er like viktig som om det er artsbestemt riktig i en arealsak. Arter av nasjonal forvaltningsinteresse filtrere hardt på presijon, og må ofte vurderes manuelt for hver arealsak, spesielt for å vurdere potensielt leveområde/funksjonsområde for arten som er registert/observert. Så i tillegg til hver regeistrering så er presisjon like viktig om ikke viktigere enn navnet på lokaliteten.

- Ikke alle lokaliteter har presisjon.
- Noen dataleverandører/registratorer regner en buffer rundt en tpunkt som reellt område arten er registrert på og ikke som usikkerhet på nøyaktighet på registrering.
- Lokaliteter som har flate, har i dag en ullen presisjon. Vi som kommer fra GIS/kartverden vil presisjon her gi meters nøyaktighet på grensene på flaten og at den kan gå begge veier. Mens her ha flere tenkt at de skisserer en unøyaktighet. Her trenger vi en felles tolkning om mulig. Artsobservasjoner har operert tidvis med største mulige diagonal som presijson for flata. 
- Vi beholder lokalitet i visningen og må skille mpå flater og punkt. Men hvis vi begynner å å samle flere lokaliteter på en lokalitet fordi de omtrent legger på samme plass, må vi håndtere presisjon pr. funn.
- De fleste flater med data Miljødirektoratet kommer men nøyaktighet eller stedkvalitet jfr. SOSI-standarden (standarden for kartdata i Norge).
- Vi har mye data som ikke har oppgitt presijon. Kan vi tolke noe ut av dataene.
- Vi har senterpunkt for polygon (kommune/fylke) Disse bør gjennkjennes om vi har koblet det til punktet. Kan vi fange opp når dataleverandør allerede har gjort koblingen?
- UTMkoordinater er meterskoordinater, antall null her kan si noe om presisjon, i tillegg har kartbladreferanser i UTM (PV 562 235) som ofte har maks 100 meters nøyaktighet.
- Om det er mange nuller i koordinat som f.eks. x 7 532 000 y 856 000 så henviser dette til ei rute på 1000m*1000m.
- Det samme gjelder for lat lon 1 desimal tilsvarer ei rute på 11,1km, 2 desimaler 1,1km, helt ned til 5 desimaler, som tilsvarer 1,1m koordinat.
- Det er flere tester vi kan gjøre i importscript, er fisk registert i vann og nærmere bestemt i ferskvann eller saltvann. Men vi må tilrettelegge datasett og teste mot. Da kan vi havne i en situasjon at presisjon får en saltvannsart er oppgitt til 50 meter, mens punktet ligger minst en 1 km fra havet. På litt øvre rekker og ordner og noen familier så bør vi være obs på at fossiler kan lure oss. Jfr. Poppelregistereringer på Svalbard.
- Vi har data som er presentert med ruter a 11,1 km * 11,1 km som vi dag ikke viser i kartet fordi det ikke tilfører ny kunnskap til kartet og fordi det dekker over eksisterende funn, her hadde det til nød hvert best om vi håndterte dette via presisjon.
- Hvordan skal ukjent presisjon vises i kartet?