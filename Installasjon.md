# Installasjon

##Lokal testing  
Sørg for å ha installert `npm` og `node.js` [last ned node.js](https://nodejs.org/en/download/)  
`git clone https://github.com/hlongdayle/scrumLords2017.git`  
`cd to/the/right/directory`  
`npm install`  
`npm test`  
`node/nodemon app.js` (nodemon kjører automatisk på endring i filstrukturen, mens node gjør ikke det)  
det skal nå komme log om at serveren kjører på en gitt port, mest sannsynlig 3000  

###Analyse av lokal kjøring
* Fullfør stegene ovenfor, ikke kjør `node app.js` men kjør `slc start`, for flere kommandoer og nyttige verktøy les [Strongloop pm] (https://docs.strongloop.com/display/SLC/Running+apps+with+slc).  

##Deployering på server  

### Viktig angående produksjonsmodus, set NODE_ENV=production for å sette produksjonsmodus (sette miljøvariablen til production)
  
**Installasjon på Heroku**
* Hvis prosjektet og koden er basert på Heroku fra starten av er det bare å pushe til heroku master (eksempel)    
git push heroku master  

* Hvis ikke koden er basert på Heroku, kan vi konfigurere prosjektet slik at det er kompatibelt med Heroku.  
    `heroku create`    
Også deployere applikasjonen på samme måte som ovenfor.  
  
**Installasjon på Linux server** 
* Bruk av strongloop prosess utforsker fra serverens side  
    `git clone https://github.com/hlongdayle/scrumLords2017.git`  
    `cd til/app.js`
    `npm install`    
    `export NODE_ENV=production`   
    `slc start`    

**StrongLoop alene**
* slc arc  
`git clone https://github.com/hlongdayle/scrumLords2017.git`  
`cd til/app.js`  
`npm install`  
`slc arc`  
styr handlingene derifra  
* Uten arc   
**Serverside dependencies**  
`sudo sl-pm-install`  
`sudo /sbin/inictl start strong-pm`  
**Fra din side**  
`slc build`
`slc deploy http://deployment_url_here.no ` 
(slc deploy er avhengig av en strongloop prosjektutforsker)
