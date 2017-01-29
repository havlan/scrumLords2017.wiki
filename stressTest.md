# Stresstest, enkle forespørsler
Bibliotek: [http-perf](https://github.com/zanchin/node-http-perf)  
**Testene er utført fra egen laptop, derfor vil resultatene ikke være nøyaktige.**
* GET('/') 2000 forespørsler, 100 forespørsler sendes samtidig.  
Statuser: 302(pga redirect)
Responstid(ms):  
min: 76  
maks: 234  
snitt: 128.38900000000032  
antall: 2000  
rate: 756.7158531971245  
  
* GET('/getAbsenceNum')En rest ressurs som er en MySQL-spørring 2000 forespørsler, 100 samtidige.  
Statuser: 200  
Responstid(ms):  
min: 83  
maks: 308  
snitt: 149.85849999999988  
antall: 2000  
rate: 650.1950585175553  