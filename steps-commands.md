```
dir('code/frontend'){
   echo 'hello world'
}
```
Met de bovenstaande steps command wordt `echo 'hello wold'` uitgevoerd vanuit de map `code/frontend`. `echo hello world` kan met elk van deze onderstaande commands vervangen worden

`sh 'npm install'`: Installeert alle benodigdigdheden om de software te kunnen bouwen

`sh 'npm run build'`: Bouwt de software

`sh 'npm run lint'`: Voert statische code analyze uit

`sh 'npm run test'`: Voert unit testen uit

`sh 'docker-compose -f docker-compose.yml build'`: Laat docker-compose docker images bouwen voor productie.

`sh 'docker-compose -f docker-compose-e2e.yml build'` Laat docker-compose docker images bouwen voor e2e testen.

`sh 'docker-compose -f docker-compose.yml up -d'`: Laat docker-compose docker containers opstarten voor productie

`sh 'docker-compose -f docker-compose-e2e.yml up -d frontend backend'`: Laat docker-compose de frontend en backend container opstarten voor e2e testen

`sh 'docker-compose -f docker-compose-e2e.yml down --rmi=all -v'`: Laat docker docker-compose alle containers opruimen van de e2e testen

```
 script {
   sh 'docker-compose -f docker-compose-e2e.yml up e2e'
   status_code = sh ( script: "docker inspect code_e2e_1 --format='{{.State.ExitCode}}'", returnStdout: true).trim();
   if (status_code == '1'){
      error('e2e test failed.')
   }
 }
```
Dit zorgt ervoor dat de e2e testen gedraaid worden en laat de build falen als ze niet geslaagd zijn.