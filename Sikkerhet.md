# Sikkerhet
 
Sikkerheten rundt er generelt oppegående, vi bruker preventive metoder for å forhindre MySQL injeksjon, da ved at det meget gode MySQL-biblioteket forhindrer flere spørringer i samme spørring. MySQL biblioteket forhindrer masse enkle feil, ved å bruke forberedte spørringer (preparedstatements som standard). Vi bruker også et bibliotek som heter "helmet", den har mange funksjonaliteter og fungerer som mellomvare for serveren.  
 
**Helmet**  
* dnsPrefetchControl  
* kontrollorerer klient DNS forhåndshenting  
* frameguard forhindrer clickjacking 
* hidePoweredBy for å fjærne X-Powered-By overskrift 
* hsts for HTTP Strict Transport Security 
* IeNoOpen setter X-Download-Options for IE8+ 
* noSniff forhindrer klienter fra sniffing av MIME typen 
* xssFilter legger til et lite cross site scripting filter 
* Content Security Policy for å forhindre at ukjent data kan gjøre endringer i systemet 