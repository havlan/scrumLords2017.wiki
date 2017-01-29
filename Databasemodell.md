# Databasemodell

Vi har valgt og sette opp databasen på følgende måte:

"Employee" knyttes gjennom "shift_has_employee" til "shift". Dette er hoved sammenhengen mellom en vakt og en ansatt. Ut ifra denne "mange til mange" sammenhengen har vi da en del hjelpetabeller til å lagre nødvendig tilleggsdata som f.eks. "overtime". 

"LoginInfo" tabellen lagrer nødvendig login data. 

"Availability" tabellen lagrer tilgjengelighet.

"Request_shift" tabellen er en "mage til mange" sammenheng som trengtes for å kunne bytte vakt.

"Type" er typen ansatt (en "Employee") er. Dette har stor innvirkning på hva gitt ansatt kan gjøre i systemet.
 
[[https://raw.githubusercontent.com/hlongdayle/scrumLords2017/frontEnd/public/img/DB-model.png|alt=octocat]]
 