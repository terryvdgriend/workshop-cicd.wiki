Statische code analyze is niet voor iedereen het meest favoriete onderwerp. Maar waarom doen we het?

Met statische code analyze wordt gekeken naar fouten in de code, dit wordt gedaan door serie van regels. Een bekende statische code analyze tool is [SonarQube](https://sonarcloud.io/). Voor de workshop kijken we echter alleen naar een klein stukje van statische code analyze, namelijk coding-guidelines. 

Coding guidelines gebruik je om te zorgen dat alle code hetzelfde eruit ziet volgens een bepaalde richtlijn.  
Dit doen we om het volgende te kunnen voorkomen.
![tab_spaces](https://www.abeautifulsite.net/uploads/2014/11/tabs-vs-spaces.png?width=600&key=29cda4b653fdba8e3d79bd26fdb9bdb84313c2456f361199aee93b53303b96bd)

### Uitvoeren Analyze
In de Jenkinsfile zie je ook een stage staan genaamd Static Analysis. Zorg ervoor dat zowel voor de frontend als de backend een statische code analyze uitgevoerd wordt, door de stage aanpassen met de juiste commands.
Commit en push de aanpassingen en start weer een nieuwe bouw poging. 

### Gefaalde build
Deze keer zal je merken dat de build zal falen, en dit is goed! In backend code zit namelijk een kleine fout, iemand is een `;` vergeten.

Als je de bouwpoging opent in Blue Ocean dan zal je zien dat de statische code analyze van de backend is gefaald. Pas het bestand in de backend code aan die in de build genoemd wordt, commit en push daarna de aanpassingen.

Draai de build opnieuw en je zal zien dat de build dit keer zal slagen. Nu we onze statische code analyze gedaan hebben gaan we de [testen draaien](Testing) van onze software.