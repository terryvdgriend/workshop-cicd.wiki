Een `docker-compose.yml` bestaat voor ons uit twee hoofd onderdelen. 

* version
* services

De `version` heeft te maken met welke features er allemaal beschikbaar als de `docker-compose.yml` gebruikt wordt.

### Services
Het onderdeel `services` is waar we gaan aangeven wat docker-compose moet gaan opstarten en hoe het opgestart moet worden.

Onder `services` gaan we nu twee services maken, _backend_ en _frontend_, dat ziet er alsvolgt uit.
```
services:
    backend:
    frontend:
```
De services moeten we nu beide invulling gaan geven. De invullen die onze services nodig gaan hebben zijn:
* build
* ports

### Build
In een build geef je aan waar je een service vandaan gaat bouwen. Dit doe je doormiddel van een `context` aan te geven. De context is het pad waarin de code en de Dockerfile staat die nodig is om een docker container te maken.

Voor de services komt dat er zo uit te zien:
```
backend:
    context: ../../code/backend
frontend:
    context: ../../code/frontend
```
### Ports
Een service draait in een geïsoleerde omgeving, dit betekend dat je normaal niet bij de applicatie kan komen tenzij je specifiek aangeeft hoe je de applicatie kan bereiken. Dit doe je door poorten te mappen van de docker omgeving naar de service. 

Voor de services komt dat er zo uit te zien:
```
backend:
    ports:
            - "3000:3000"
frontend:
    ports:
            - "4200:80"
```
De backend applicatie draait in de service op poort 3000 en die willen ook benaderbaar hebben op poort 3000, vandaar "3000:3000". 

De frontend applicatie willen we benaderbaar hebben op poort 4200 en die draait in de service op poort 80, vandaar "4200:80". De poort waarop je benaderbaar wilt hebben komt als eerste, daarna de poort waarop de applicatie draait in de service.

Als je al het bovenstaande bij elkaar samenvoegt dan krijg je de `docker-compose.yml` waarmee beide services gedraait kunnen worden.