Zoals je gelezen hebt gaan we in deze workshop met Jenkins werken. Jenkins is een opensource CI/CD platform waarmee jezelf helemaal in de regie bent om alles wat je maar kan bedenken te automatiseren, bouwen, testen en deployen wat je wil.

Maar zoals een wel bekende gezegde luid _'with great power comes great responsibility'_ geld dat ook voor Jenkins.   
Om de opdrachten zo soepel mogelijk te laten verlopen heb ik voor jullie een jenkins omgeving in Docker klaargezet.

## Git repository clonen
Om zelf Jenkins te draaien op jullie laptop zullen je de geforkte repository op jullie laptop ergens moeten clonen, hierin staan nog meer bestanden die jullie moeten gaan tijdens de opdrachten. Dus het is makkelijk een het op een beetje bereikbare plek neer te zetten.

## Jenkins opstarten
Sommige van jullie hebben vast al even door de repository heen zitten klikken om te kijken wat er zoal in de repository zit.

In de map `ci/jenkins` zie je als het goed is één bestand staan `docker-compose.yml`. Door gebruik te maken van docker-compose kunnen we met dit bestand lokaal op jullie laptops Jenkins opstarten.

Nu komt het eerste gedeelte waar jullie zelf iets moeten gedaan doen. Hieronder staat een lijstje van de docker-compose commands, een van de commands zorgt ervoor dat Jenkins opgestart wordt.

* docker-compose start
* docker-compose exec
* docker-compose up
* docker-compose run
 
Mocht je niet zeker zijn welke command je moet gebruiken dan kan je op de [docker-compose pagina](https://docs.docker.com/compose/reference/overview/) de commands opzoeken en zien wat ze doen. 

```
Creating network "jenkins_default" with the default driver
Creating jenkins_jenkins_1 ... done
Attaching to jenkins_jenkins_1
```
Als je het bovenstaande ziet dan zal Jenkins opstarten, nadat je commandprompt klaar is met het printen van een stuk tekst en je ziet `Jenkins is fully up and running` dan op Jenkins opgestart.

Probeer in te loggen in Jenkins, met de username:`admin` en password:`admin`. Jenkins zou beschikbaar moeten zijn op http://localhost:\<port\>.

Kijken in de docker-compose.yml of dat je kan zien op welke poort Jenkins beschikbaar is. Als je eenmaal ingelogd bent in Jenkins dan kan je beginnen met het opzetten van een [Jenkins build straat](Jenkins build straat)
