Testen is een belangrijk onderdeel software ontwikkeling, zonder testen kan je niet zeker weten of dat het gene wat je hebt gemaakt wel werkt! Voor testen bestaat er ook een piramide, hoe lager op de primade hoe meer testen er zijn. 
<img src="https://www.agileconnection.com/sites/default/files/shared/2019-02-20%20WolfgangPlatz%20The%20Eroding%20Agile%20Test%20Pyramid%20image1.png" width="250" height="250"/> 

## Gebruikte testen
In deze workshop worden er twee soorten uitgevoerd, Unit Testen en End to End(e2e) Testen. Unit testen zijn vaak testen op een isoleert stukje functionaliteit vandaar ook de term **unit**. 

Daarentegen zijn e2e testen, testen die gaan over alle lagen van de software. Je test hierbij de input die binnenkomt bij een frontend en stuurt dit door alle lagen van de software om daarna de uitkomst te verifiëren.

### Unit Testen
Voor de backend applicatie zijn een aantal unit testen geschreven en deze willen we ook graag zien in onze pipeline. Zoals je gezien hebt staat er nu nog een `echo` command bij de stage Unit test, vervang deze door een command die de testen gaat uitvoeren voor de backend applicatie.

Commit en push de aangepaste Jenkinfile en voer een nieuwe build uit. Als het goed is moet de build nog steeds slagen.

### E2E Testen
Voor de frontend applicatie zijn geen unit testen geschreven maar wel e2e testen. Hierbij komt iets nieuws kijken de frontend applicatie maakt gebruik van de backend applicatie om te kunnen draaien. 

De e2e testen zijn daarom ook zo geschreven dat ze beide applicaties nodig hebben om te kunnen slagen. Nu is het aan jullie om te zorgen dat beide applicaties draaien voordat de e2e testen uitgevoerd worden.

#### Terug zetten gebouwde frontend
Voordat we de e2e testen kunnen draaien moeten we eerst zorgen dat de gebouwde frontend applicatie terug gezet wordt in de frontend map. Dit kan je doen door tegen hanger te gebruiken van het `stash` command.

#### Docker
Om de applicaties te draaien gaan jullie gebruik maken van Docker Compose. Docker is een techniek op applicaties in een geïsoleerde omgevingen te draaien en met Docker Compose kan je die geïsoleerde omgevingen samenbrengen. 

Op de [commands pagina](steps-command) staan docker-compose command die een bepaalde volgorde uitvoerd moeten worden in de map `ci`, gebruikt de docker-compose commands die `-f docker-compose-e2e.yml` in zich hebben.

#### Opruimen e2e omgeving
Nadat de testen gedraaid zijn moet de e2e omgeving wel opgeruimd worden. Vervang de `echo` in de *post* blok door een docker-compose command. 

Commit en push de aangepaste Jenkinfile en voer een nieuwe build uit. Als het goed is moet de build nog steeds slagen. Als er testen falen dan is er iets mis met de e2e omgeving en zijn er verkeerde commands gebruikt.

Na het uitvoeren van de testen komt het belangrijkste [Deployen](Deployen).
