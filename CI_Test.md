# CI og testing
Testingen ble gjennomført med mocha, should, chai og supertest som rammeverk. De hadde sine styrker og svakheter, men fungerte alt-i-alt godt. En stor del av testingen foregikk i postman, et verktøy for å sende forespørsler til serveren. Testingen begynte lett med  å teste GET forespørsler om de eksisterte og om rutingen og oppsettet fungerte som det skulle. 
I første sprint var ikke testingen et verktøy, det ble mer et ork på grunn av at vi brukte postman. Men testingen ble mer og mer et verktøy, vi hadde litt problem med å teste for datatype i svar på både post og get forespørsler.  
I den andre sprinten ble testingen et mye større verktøy, vi fortsatte stadig med enhetstester av backend kode. Frontend testet vi ved brukertester og user-stories. 
Testingen var et verktøy, men enkle post/put forespørsler til serveren med postman var minst like viktig for testing "on the go", men i etterkant for å være sikker på at funksjonaliteten er rett testet vi mye med mocha, chai, should og supertest. 
 
Kontinuerlig integrasjonsystem brukte vi Travis-CI, et veldig lett og velfungerende system som gjør akkurat det vi trenger, teste deployering og alltid sørge for at systemet gjør akkurat som ment.

**TestRapporter**  
* [Testrapport ruting](testGet)  
* [Testrapport](testAll) 
* [StressTest](stressTest)
 