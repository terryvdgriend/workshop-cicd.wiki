Welkom in Jenkins, nu Jenkins eenmaal opgestart is gaan we proberen een build straat op te zetten. Een build straat onzorgt je om steeds zelf een aantal commando's in een bepaalde volgorde uit tevoeren.

Als je software maakt dan kijk je niet alleen naar of dat je software compileert, bouwt en draait, maar ook of dat alle testen geslaagd, en of dat het niet alleen werkt op jouw omgeving.

<img src="https://preview.redd.it/beyik5jstrm31.jpg?width=960&crop=smart&auto=webp&s=bf38fdaffc5427d389304a391733d62d4f718f9e"  width="400" height="400"/>

Om dit soort problemen te voorkomen, richt je een build straat in. Dit is een omgeving waar de minimale software opstaat om de software te kunnen bouwen, testen en deployen.

# De eerste Job
Binnen Jenkins heb je de concepten van een Job en een Build. Een job is serie van stappen waarmee je build straat uitgevoerd wordt. Als je eenmaal een job hebt aangemaakt, dan kan je van die job een build starten.

De build zal dan vervolgens de stappen uit je job uitvoeren en aangeven of dit succesvol is afgerond.

Wat we als eerste gaan doen is een nieuwe job aanmaken van het type pipeline. Je bent vrij om de job zelf een naam te geven. 

Klik op **New Item** om een job aan te kunnen maken.

Als het gelukt is om een job aan te maken dan kom je op een pagina terecht om je job te gaan configureren.
Hiervoor gaan we naar de volgende opdracht: [Github koppelen](Github-koppelen)
