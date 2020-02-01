Als het goed is dan hebben jullie nu een job aangemaakt in Jenkins en staat het scherm open om de job te kunnen configureren. 

In dit scherm staan vrij veel opties je allemaal kan aanvinken en kan instellen, voor nu hebben wij er eigenlijk maar één nodig. Dat is het de sectie **Pipeline**, hierin gaan we een koppeling leggen naar de geforkte Git repository.

### SCM selecteren

Bij de sectie Pipeline staat een _Definition_, zorg dat deze op `Pipeline script from SCM` staat. Als dit eenmaal gedaan is dan krijg je nieuwe opties om in te stellen. 

SCM staat voor Source Control Management en laat Git de SCM zijn die we nodig hebben om met Github te kunnen koppelen. Als je bij SCM `Git` selecteerd dan krijg je de mogelijkheid om een Repository URL op te geven.

Dit is dezelfde URL die je gebruikt hebt om lokaal op jou omgeving de repository te kunnen clonen. Mocht je niet meer weten hoe dit ging dan staat hier een voorbeeld: https://github.com/<username\>/workshop_cicd.git

Als koppelen van Github gelukt dat verdwijnt ook de melden **Please enter Git repository** en kan je job configuratie opslaan.

### Build Starten
Om te kijken of als de koppeling met Github goed gelukt is gaan we een eerste bouwpoging starten. Na het opslaan van je job ben je terecht gekomen in de pagina van jouw job.

Hier staat alle informatie die beschikbaar is over de status van de bouwpogingen van jou job. In het begin is die nogal leeg en daar gaan we nu verandering in brengen.

Voer een bouwpoging uit als deze geslaagd is ga dan naar [Software bouwen](Software-bouwen)
  