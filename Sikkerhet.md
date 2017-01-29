### Sikkerhet generelt
 
Sikkerheten rundt er generelt oppegående, vi bruker preventive metoder for å forhindre MySQL injeksjon, da ved at det meget gode MySQL-biblioteket forhindrer flere spørringer i samme spørring. MySQL biblioteket forhindrer masse enkle feil, ved å bruke forberedte spørringer (preparedstatements som standard). Vi bruker også et bibliotek som heter "helmet", den har mange gode metoder og fungerer som mellomvare for serveren.  
Enkelte funksjoner har blitt begrenset av innføringen av content security policy, blant annet noen sorteringsmetoder. 
 
####Helmet
* dnsPrefetchControl  
* kontrollorerer klient DNS forhåndshenting  
* frameguard forhindrer clickjacking 
* hidePoweredBy for å fjærne X-Powered-By overskrift 
* hsts for HTTP Strict Transport Security 
* IeNoOpen setter X-Download-Options for IE8+ 
* noSniff forhindrer klienter fra sniffing av MIME typen 
* xssFilter legger til et lite cross site scripting filter 
* Content Security Policy for å forhindre at ukjent data kan gjøre endringer i systemet  
  
###Session  
* Holder bruker logget inn, inneholder id  
* Samarbeider med passport.js sin pakke med serialisering og deserialisering av objekter/brukere  
* Holder en bruker logget inn og gjør sjekkingen av autorisasjon til en enkel ting  
* Lagrer data som brukes for MySQL-spørringer og godkjenning av begrensede metoder

###Passport
* Samarbeider med session
* Serialisering og deserialisering av en bruker inn og ut av metoder og sesjoner  
* Enkel, lettvint og problemfri når vi først fikk det til å fungere med MySQL

###Express-Validator
* Brukes for å "trimme" html tagger fra inn-data til databasen, flere lager for å få til dette.
* Brukes også for å sjekke enkelte datatyper ved hjelp av regulære uttrykk.

###Generate-Password
* Genererer et tilfeldig passord
* Støtte for å konfigurere hvordan det skal se ut

###Passport-local
* Sammenheng med passport og session
* Local strategy er her MySQL koblingen