Het kunnen gebruiken van gemaakte software is waar het allemaal om gaat. Na een hele build straat opgezet te hebben om te kunnen bouwen, analyzeren en te testen wil je ook zien dat je software ook echt werkt.

Hiervoor gaan we aantal dingen doen. We gaan een aantal aanpassingen doen in de Jenkinsfile, maar ook een eigen docker-compose invullen.

### Build straat aanpassen
We gaan de laatste stages aanpassen van de Jenkinsfile. Er zijn nog twee stages over _Build Deploy_ en _Deploy_. 
#### Productie software
De software die we gebouwd hebben is ingesteld om e2e testen te draaien maar niet om te draaien op  productie omgeving.

We gaan de software dus weer opnieuw bouwen alleen dan nu voor productie. Net als de vorige keer zullen we de gebouwde software ook moeten opslaan.

#### Software Deployen
Nu de software is gebouwd gaan we het moeten terugzetten en deployed door docker-compose te gebruiken. Bij de e2e test moest de omgeving in een bepaalde volgorde opgezet worden hiervoor geld hetzelfde alleen gebruik je nu de docker-compose commands met `-f docker-compose.yml` inzich.

### Docker Compose invullen
Om jullie een beetje te laten spelen met docker-compose is de `docker-compose.yml` gevuld met een aantal
placeholders die jullie moeten gaan vullen. De `docker-compose.yml` kan je vinden in de map `ci\code`.

Met behulp van deze [pagina](docker-compose) zullen jullie zelf de docker-compose.yml in gaan vullen. Als je denk dat gelukt is commit en push je alle aanpassingen en voer een nieuwe bouwpoging uit.

### Is het gelukt?
Als de build succesvol is dan kan je nu gaan kijken of de software goed gedeployed is. Ga naar http://localhost:4200, zie je een lijst met vier gebruikers? Dan heb je een complete build straat gemaakt. 🎉 




