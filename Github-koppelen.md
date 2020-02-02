Als het goed is dan heb je nu een job aangemaakt in Jenkins en staat het scherm open om de job in te gaan stellen. 

In dit scherm staan vrij veel opties je allemaal kan aanvinken en kan instellen, voor nu hebben we er eigenlijk maar één nodig. Dat is de sectie **Pipeline**, hierin gaan we een koppeling leggen naar de geforkte Git repository.

### SCM selecteren

Bij de sectie pipeline staat een **Definition**, zorg dat deze op `Pipeline script from SCM` staat. Als dit eenmaal gedaan is dan krijg je nieuwe opties om in te stellen. 

SCM staat voor Source Control Management en laat Git de SCM zijn die we nodig hebben om met Github te kunnen koppelen. Als je bij SCM **Git** selecteert dan krijg je de mogelijkheid om een Repository URL op te geven.

Dit is dezelfde URL die je gebruikt hebt om lokaal op jouw omgeving de repository te kunnen clonen. Mocht je niet meer weten hoe dit ging dan staat hier een voorbeeld: https://github.com/<username\>/workshop_cicd.git

Als koppelen van Github gelukt dat verdwijnt ook de melden _Please enter Git repository_ en kan je de job opslaan.

### Build starten
Om te kijken of de koppeling met Github goed gelukt is gaan we een eerste bouwpoging starten. Na het opslaan van de job ben je terecht gekomen in de pagina van de job.

Hier staat alle informatie die beschikbaar is over de status van de bouwpogingen van de job. In het begin is die nogal leeg, maar daar gaan we nu verandering in brengen.

Voer een bouwpoging uit als deze geslaagd is ga dan naar [Software bouwen](Software-bouwen)
  