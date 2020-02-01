Het starten van je eerste build poging is gelukt, maar we zijn er nog lang niet. Je vraagt je misschien af wat er nu allemaal is gebeurt en wat je build precies heeft gedaan. Klik op de eerste build poging (het blauwen bolletje met #1) en klik op `Open Blue Ocean`.

![blue_ocean_pipeline](https://user-images.githubusercontent.com/5868069/73593898-f4f56800-4508-11ea-9c46-2fc4003f557c.PNG)

Dit is de build straat die we gaan uitbreiden en aan het eind van deze workshop is het de bedoeling dat jullie allemaal de voorbeeld applicatie gebouwd, getest en gedeployed hebben. Deze build straat wordt ook een _Pipeline_ genoemd en die komt niet zomaar ergens vandaan. 

Als je een beetje heb zitten rondkijken bij het koppelen van de Github repository zag je onderin de Pipeline sectie een **Script Path** staan. Deze vervees naar een bestand in de Git repository genaamd Jenkinsfile.

## Jenkinsfile
Wat is een Jenkinsfile precies. In de een Jenkinsfile leg je vast wat er precies gedaan moet worden in een build. In de root van jullie geforkte Git repository staat zo'n Jenkinfile. Open deze en kijk of je begrijpt wat er in staat.

### Jenkinsfile syntax
Een Jenkinsfile is opgebouwd doormiddel van een script taal, maar het is niet te vergelijken met iets wat lijkt op een programmeertaal. Door declaratief aan te geven wat je wilt gaan doen zal jenkins de stappen uit gaan voeren.

Op deze [pagina](Jenkinsfile-cheatsheet) staat alles wat jullie nodig hebben om te begrijpen wat er nu in de Jenkinsfile staat. 

## Aanpassen Jenkinsfile
Het enige wat de job nu doet is tekst printen, opzich wel leuk maar daarmee wordt natuurlijk geen software gebouwd. We gaan de Jenkinsfile zo aanpassen we onze software kunnen gaan bouwen.

In de Git repository in de map `code` staan twee applicaties, een frontend en een backend.  
Zoek op de [commands](steps-commands) pagina de commands op om in de stages _Prepare_ en _Build_ de `echo` commands te vervangen door de werkelijke commands.

De commands moeten ervoor zorgen dat zowel de frontend als backend voorbereid en gebouwt wordt. In de _Build_ stage staat ook een **post** blok, zorg dat hierin de gebouwde frontend applicatie opgeslagen worden.

Als jullie de Jenkinsfile aangepast hebben, dan commit en push je de aanpassingen. Als je daarna opnieuw op `Build Now` drukt, dan zal je zien dat er een tweede build poging bijkomt. 

Als deze nog steeds succesvol dan gaan we de Jenkinsfile uitbreiden met [Statische code analyze](Statische-code-analyze).


