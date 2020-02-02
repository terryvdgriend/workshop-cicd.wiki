# Jenkinsfile structuur
Een Jenkinsfile is opgebouwd volgens een volgens een bepaald soort structuur, wat een beetje weg heeft van JSON. Een pipeline begint altijd met een een `pipeline` blok.

```
pipeline {
  ...
}
``` 
Hierin ga je Jenkins vertellen wat Jenkins moet gaan doen tijdens het uitvoeren van je pipeline. 

## Agent
Als eerste in een pipeline blok komt een `agent` blok, hiermee geef je aan waar de pipeline uitgevoerd wordt.
```
agent {
  label 'master'
}
``` 
In ons geval is vullen we het met `label 'master'`, dit betekent dat de pipeline zelf op Jenkins uitgevoerd wordt. 

## Stages
Naast een `agent` bevat een pipeline blok ook een `stages` blok met daarin een `stage`. In de stages blok worden de verschillende fases van een pipeline vastgelegd doormiddel van een `stage`. 
```
stages {
  stage('Build') {
    ...
  }
}
``` 
## Stage
Een stage kan aantal verschillende blokken bevatten, in deze workshop gaan we er drie gebruiken.
* agent
* steps
* post

### Stage agent
Een stage bevat net als een pipeline blok ook een agent. In deze workshop zal je zien dat sommige stages een agent blok in zich hebben.
```
agent {
  docker { image 'node:alpine' }
}
``` 
Als je stage tegenkomt die de bovenstaande agent gebruikt, dan wil dat zeggen dat de stage uitgevoegd wordt doormiddel van **Docker**. De stage geeft dan aan het gebruik wil maken van een docker omgeving waar NodeJs op staat.

### Steps
Door een `steps` blok toe te voegen aan stage kan je aangeven wat de stage moet gaan doen. 
```
stage('Build') {
  steps {
     echo 'Hello'
     echo 'world'
  }
}
``` 
In steps blok kan je serie van commando's opgeven wat in een stage uitgevoerd zal worden, hiermee kan je dus onderscheid maken in welke volgorde dingen moeten gaan gebeuren. Het bovenstaande voorbeeld zal eerst `Hello` en daarna `world` printen.

### Post
Als laatste van een stage blok is de `post`. Hierin geef je aan wat een stage moet doen als de steps blok is afgerond. Het wordt vaak gebruik om dingen op te ruimen, archiveren of mails te sturen. 

Net als een stage blok kan een post blok een aantal blokken bevatten, maar wij zullen er maar één van gebruiken de 'always' blok.
```
post {
  always { 
    echo 'cleanup'
  }
}
``` 
Zoals je misschien kan raden wordt het always blok altijd aangeroepen na de steps. Dit gebeurt zelfs als er een fout optreedt in een stage. 

### Stage voorbeeld
Een volledige stage kan er als volgt uitzien
```
stage('Build') { 
  agent {
    docker { image 'node:alpine' }
  }
  steps {
    echo 'Build'
  }
  post {
    always {
      echo 'gebeurt altijd'
    }
  }
}
```
Wil je meer weten over de Jenkins pipeline syntax bekijk dan deze [Jenkins documentatie](https://jenkins.io/doc/book/pipeline/syntax/)