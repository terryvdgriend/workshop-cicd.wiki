Het kunnen gebruiken van gemaakte software is waar het allemaal om gaat. Na een hele build straat opgezet te hebben om te kunnen bouwen, analyzeren en te testen wil je ook zien dat je software ook echt werkt.

Hiervoor gaan we aantal dingen doen. We gaan een aantal aanpassingen doen in de Jenkinsfile, maar ook een eigen docker-compose invullen.

### Build straat aanpassen
We gaan de laatste stage aanpassen van de Jenkinsfile, de **Deploy** stage.

#### Software Deployen
Onze software is gebouwd en test het enige wat we nu nog moeten doen is een productie omgeving starten. Net als bij de e2e test moet de omgeving in een bepaalde volgorde opgezet worden. Voor het deployen geld hetzelfde, alleen gebruik je nu de docker-compose commands met `-f docker-compose.yml`.

### Docker Compose invullen
Om je een beetje te laten spelen met docker-compose is de `docker-compose.yml` gevuld met een minimale opzet die je moet gaan vullen. De `docker-compose.yml` kan je vinden in de map `ci\code`.

Met behulp van deze [pagina](docker-compose) kan je de docker-compose.yml gaan invullen. Als je denk dat gelukt is commit en push je alle aanpassingen en voer een nieuwe bouwpoging uit.

### Is het gelukt?
Als de build succesvol is dan kan je nu gaan kijken of de software goed gedeployed is. Ga naar http://localhost:4200, zie je een lijst met vier gebruikers? Dan heb je een complete build straat gemaakt. 🎉 

# Wat nu
Mocht je na deze workshop meer willen weten over Docker en Jenkins. Dan staan hier een aantal cursussen die je kan volgen. Ze zijn niet gratis maar leggen goed uit wat je allemaal kan met Docker en Jenkins. 

Docker: https://www.udemy.com/course/docker-mastery/  
Jenkins: https://www.udemy.com/course/learn-devops-ci-cd-with-jenkins-using-pipelines-and-docker/

Het is tegenwoordig zelfs mogenlijk om gelijk via Github acties uit te voeren. Kijk als je klaar bent bij de Actions stap, hier krijg je 2000 minuten gratis van per maand!


