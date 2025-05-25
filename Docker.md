In het eerste deel van deze wiki gaan we het hebben over docker. Docker is een programma dat veel terug komt binnen het vak IT Landscapes.
Je kan er namelijk ook veel mee doen. We gaan dit dan ook doorheen deze wiki nog veel gebruiken.
Daarom is het belangrijk dat we deze wiki beginnen met een goeie basis te leggen van Docker.

<p align="center"><img src="https://github.com/user-attachments/assets/37728de2-6725-4178-9a6e-6470d6abdd64" width="400"></p>

## Inleiding tot Docker ##  
<p align="center"><img align="right" src="https://github.com/user-attachments/assets/dd0d40b2-0fa7-4b7f-8e7d-eae7a62d66b1" width="200"></p>
Voor we beginnen over de toepassingen en functies van docker gaan we eerst zien wat docker exact is. Docker is eigenlijk een programma dat gebruikt word bij het development proces. Het helpt ontwikkelaars om applicaties overal te bouwen, te delen, uit te voeren en te verifiëren zonder vervelende configuratie of beheer van de omgeving.  
  
Voor Docker bestond waren er een aantal problemen die regelmatig voor kwamen binnen de omgeving van softwareontwikkeling. Mensen zaten bijvoorbeeld vaak met het probleem dat applicaties waar ze aan bezig waren werkte op hun machine maar niet op de server of andere machines. Om dit op te lossen zijn ze dan gebruik beginnen maken van Virtual Machines maar die waren zwaar en traag. In 2013 is dan Docker gepubliceerd door het bedrijf dotCloud dat zich later dan hernoemt heeft naar Docker Inc. Dit programma maakte gebruik van lightweight containers dat veel problemen binnen het software development oploste.  

De manier waarop docker tewerk gaat is uiteindelijk niet heel ingewikkeld. Docker start bij een dockerfile. Een dockerfile is eigenlijk een bestand dat je in je project aanmaakt waar een heel aantal instructies in staan van en voor Docker. Later gaan we hier een beetje dieper in.   
Daarna gaat Docker aan de hand van jouw instucties/dockerfile een image aanmaken. Dit is een beetje de blauwdruk van je project binnen Docker.  
Als laatste stap word dan aan de hand van die image/blauwdruk zo een lightweight container gemaakt. Dit is dan eigenlijk een running instantie van jouw eigen project.  

## Installatie-instructies ##  
Om Docker te gebruik gaan we het natuurlijk moeten installeren. In dit segment gaan we stap voor stap over het installatie proces gaan aan de hand van wat screenshots om het duidelijk te maken.  
  
Stap 1). Ga naar de volgende link: https://www.docker.com/products/docker-desktop/ en hover over de knop "Download Docker Desktop" waarna je gelang van je systeem een van de zichtbare opties gaat selecteren. Voor windows word de AMD64 versie aangeraden wegens dit een stabiele optie is in vergelijking tot de andere optie.  
Nu gaat er een .exe gedownload worden.  
  
Stap 2) Nu mag je de file die je net gedownload hebt uitvoeren. Windows gaat je hierbij een permissie melding geven. Hier klik je gewoon op "Yes". Hierna zal de install wizard openen. Hier gaan we verder naar stap 3.  

<p align="center"><img src="https://github.com/user-attachments/assets/85888608-e4fd-4240-b16b-4bb2430446f8" width="600"></p>
<p align="center">Docker Wizard</p>
  
Stap 3) Voor de 3de stap is het gewoon de wizard volgende. Hierbij gaat het vooral op "next" klikken zijn. Op het eerste scherm dat je ook hierboven in de screenshot kan zien mag alles laten staan hoe het is. Moest je liever geen icoontje op je desktop krijgen kan je altijd de laatste optie uitvinken. Na je dan op ok geklikt hebt gaat de wizard alles beginnen installeren voor jou.  
Zodra de wizard klaar is met alles te installeren en unpacken is het eigenlijk klaar. Je mag dan gewoon op "Close" drukken en Docker is klaar om te gaan.

<p align="center">
<img src="https://github.com/user-attachments/assets/aa943316-6212-4e3f-a0b2-1f3b43045ca0" width="400">
<img src="https://github.com/user-attachments/assets/9c38b920-c447-4155-a55a-a53db6eadfb3" width="400">
</p>  

Voor we verder gaan met de wiki mag je eerst Docker eens voor het eerst opstarten. Bij het opstarten gaat er eerst een schermpje komen waar je wat dingen moet accepteren. Dit zijn dingen die niet echt iets met de normale gebruiker zijn. Het gaat er hier om dat grote bedrijven een speciale licensie moeten gebruiken in plaats van de standaard Docker. Dit mag je gewoon accepteren.
<p align="center"><img src="https://github.com/user-attachments/assets/19a403d3-e79c-4c72-86b7-c98072134f38" width="600"></p>  

Zodra je dat hebt gedaan mag je gewoon inloggen via de gewenste methode (of eerst een account maken) en dan zijn we klaar om verder te gaan met deze wiki.

## Basiscommando's ##  
Voor het volgende deeltje gaan we een paar basiscommando's zien. Deze commando's gaan de basis leggen van Docker en zijn ook zo goed als de meest gebruikte commando's. Hierdoor gaan we later in de wiki niet meer moeten stoppen om bepaalde simpele commando's uit te leggen.  
Ik ga alle commando's die ik hier ga tonen een kleine uitleg geven met dan ook een screenshot en een voorbeeld van een situatie waarin dit commando gebruikt zou worden.  
Nog voor we verder gaan is het natuurlijk belangrijk dat het duidelijk is hoe we deze commando's moeten uitvoeren. Wel ten eerste moet docker desktop geinstalleerd zijn op je pc. Gelukkige hebben we dat in het vorige stukje al gezien. Als dat in orde is heb je juist nog toegang nodig tot een command prompt of een terminal. Dit is iets dat standaard op elke pc staat. De plaats waar we deze commando's gaan uitvoeren is CMD of Powershell. Welke je gebruikt maakt niet veel uit.  
<br />
<br />
<br />

* `docker --version`  <br />
Dit is het meest basis commando dat er is. Dit commando toont aan op welke versie van docker je bezig bent. Dit kan handig zijn bij problemen met Docker.
<p align="center"><img src="https://github.com/user-attachments/assets/d78f37b9-378f-4d0b-946e-4928bdc020a9" width="600"></p>

* `docker build .`  <br />
Dit is het commando dat de dockerfile uit jouw project gaat omvormen tot een image. Het punt dat je ziet is de directory van je dockerfile. Dit betekend dat als je dockerfile in dezelfde folder zit als waarin je bezig bent dat een punt voldoende is. Anders ga je hier een pad moeten toevoegen naar je dockerfile.<br />
Dit commando komt met een paar opties ofwel flags genoemt die je kan gebruiken. De meest gebruikte zijn:  <br /><br />
**+`docker build -t myproject .`** : de -t staat voor tag of naam. Hiermee geef je de image en naam die anders zonder de tag automatisch gegenereerd zou worden.<br />
<p align="center"><img src="https://github.com/user-attachments/assets/b929214b-abd0-4a52-9717-9f654036fa5a" width="600"></p>

* `docker run _imagename_` <br />
Het commando "docker run" gaat een bestaande image genaamd _imagename_ gebruiken om een container te starten.<br />
Meest gebruikte flags: <br /><br />
**+`docker run --name _imagename_`** : de --name flag heeft het zelfde effect als de -t flag bij het vorige commando. Dit gaat een naam geven aan je container die anders willekeurig gegenereerd zou worden.<br /><br />
**+`docker run -d/--detach _imagename_`** : de -d of --detach flag gaat er voor zorgen dat je container die je wilt starten in de achtergrond gestart word. Dit betekend dat je terminal niet bezet blijft met alle info van de nieuw gestarte container.<br /><br />
**+`docker run -p 8080:80 _imagename_`** : de -p flag geeft jou de optie om een port aan de nieuw gestarte container te binden. Dankzij deze port kan je dan via een browser communiceren met de container om dan zo je applicatie te bezichtigen.<br /><br />
<p align="center"><img src="https://github.com/user-attachments/assets/056fab55-9771-484a-8a9a-1c46f8cfaf80" width="600"></p>

* `docker stop` <br />
Als je een container kan starten moet je deze natuurlijk ook kunnen stoppen. Daarvoor is het commando "docker stop" er. Dit is een zeer simpel en zelfsprekend commando. <br /><br />
<p align="center"><img src="https://github.com/user-attachments/assets/7b1ddf0d-8c11-4733-8218-13c95a35dd7b" width="600"></p>

* `docker ps` <br />
Het commando "docker ps" is ook een zeer simpel commando. Hiermee ga je eigenlijk kijken naar alle actieve containers. Je terminal gaat dan een lijst weergeven van alle containers die actief zijn. <br />
Meest gebruikte flags: <br /><br />
**+`docker ps -a/--all`** : De -a of --all flag zorgt ervoor dat je alle containers te zien krijgt en niet alleen de actieve containers.<br /><br />
**+`docker ps -q/--quiet`** : De -q of --quiet flag zorgt ervoor dat alleen de id's van de containers getoont worden. Dit zou bijvoorbeeld handig zijn voor scripten.<br /><br />
<p align="center"><img src="https://github.com/user-attachments/assets/f80c5362-2f96-4f43-80e1-1b93641e712d" width="600"></p>

* `docker images` <br />
Het commando "docker images" gaat een overzicht geven van alle images die lokaal beschikbaar zijn. Standaard gaat dit informatie weergeven over de images zoals:<br />
+repository (naam)<br />
+image ID<br />
+aanmaakdatum<br />
+grootte<br />
Meest gebruikte flags:<br /><br />
**+`docker images -q/--quiet`** : de -q of --quiet tag in deze context doet exact hetzelfde als bij het "docker ps" commando. Dit gaat er voor zorgen dat alleen de ID van de image getoont word.<br /><br />
**+`docker images -f/--filter`** : de -f of --filter tag is vrij vanzelfsprekend. Dankzij deze tag gaan we kunnen filteren op verschillende parameters zoals naam, datum, etc.
<p align="center"><img src="https://github.com/user-attachments/assets/9e7597e6-c9be-4acb-8b1a-6a555ac62787" width="600"></p>

## Dockerfile ##  
We weten nu hoe we met een container kunnen werken, hoe we een image bouwen uit een Dockerfile, etc. Maar wat is een Dockerfile nu precies. Een Dockerfile is een tekstbestand met een aantal instructies die Docker gebruikt om een Docker image te bouwen. Het definieert stap voor stap hoe een container moet worden opgebouwd.<br />
Voor we bij het voorbeeld komen wil ik even laten weten dat het programma dat gebruikt word om het voorbeeld te tonen Visual Studio Code (VSCode) is. Dit is een CLI ofwel een programma om code te schrijven. Zoals bij het Docker build commando is het hier belangrijk dat de commando worden uitgevoert in de juiste directories. Hiervoor is VSCode ook zeer handig. Door binnen VSCode op een folder rechter muisknop te klikken kan je een terminal openen binnen die geselecteerde folder. Hierdoor word het veel makkelijker om commando's uit te voeren op de juiste locaties.
Aan de hand van een voorbeeld gaan we nu door een dockerfile gaan. Ik ga elke lijn zo goed mogelijk uitleggen zodat je een wat dieper inzicht hebt van Dockerfiles.<br />
Voorbeeld:<br />
<p align="center"><img align="left" src="https://github.com/user-attachments/assets/69db81bd-da86-45b2-84b6-bb1670a846ab" width="450"></p>
*FROM node:18-alpine : <br />
Deze regel specificeert de basis image waarop de container wordt gebouwd. In dit geval gebruiken we node:18-alpine. Dit is een lichte versie van nodejs. Deze basis images kan je online ook terug vinden.<br /><br />
*WORKDIR /app : <br />
Deze regel is vrij vanzelfsprekend. Het stelt de werkdirectory in binnen de container op /app. Alle volgende stappen van de Dockerfile worden ook dan in deze directory gedaan. Moest deze nog niet bestaan maakt Docker deze ook aan. <br /><br />
*COPY . . : <br />
Hier gaan we nu alles binnen de lokale directory waar de dockerfile in staat kopieren naar die werkdirectory /app.<br /><br />

Dit is een heel simpel voorbeeld van een dockerfile maar het is genoeg om een eigen container te kunnen opbouwen. Dockerfile is veel uitgebreider dan dit maar deze wiki gaat niet alleen over Docker dus dat is hier momenteel niet relevant.

## Docker Compose ##  
Docker Compose is een tool die ontworpen is om toepassingen die uit meerdere containers bestaan eenvoudig te definiëren, configureren en op te starten. In plaats van meerdere docker run-commando’s te typen voor elke afzonderlijke container, kun je met Docker Compose een enkel configuratiebestand (docker-compose.yml) gebruiken.<br /><br />

Hoe werkt dat nu exact? Docker Compose maakt gebruik van een bestand genaamd docker-compose.yml, waarin je beschrijft welke containers je applicatie nodig heeft, hoe ze moeten worden opgestart en hoe ze met elkaar communiceren.<br /><br />

Ook hier is het belangrijk dat we in de juiste directory werken. Zoals bij Dockerfile gaan we hier ook gebruik maken van VSCode.  
Aan de hand van een voorbeeld gaan we weer een dieper inzicht tonen op hoe zo een Docker Compose file nu werkt. Ik ga elke lijn dan ook weer zo goed mogelijk uit proberen te leggen.<br />
Voorbeeld:<br />
<p align="center"><img align="left" src="https://github.com/user-attachments/assets/40120a9e-8c6e-45a7-9008-42ad854082f4" width="450"></p>
* services: <br />
Hiermee start je de definitie van alle services/containers die samen je applicatie vormen. In ons geval hebben we dus 2 containers (web en redis).<br /><br />
* build: . : <br />
In het geval van deze container gaan we zeggen dat het geen image moet gebruiken/downloaden maar dat hij er zelf een moet maken. Dit is waar de "build" voor staat. In dit geval zeggen we dan ook dat hij gewoon de dockerfile moet gebruiken uit de directory waar onze Docker Compose in staat.<br /><br /><br /><br />
* ports: : <br />
Hier geef je poortkoppelingen op: welke poort op je host machine moet gekoppeld worden aan welke poort binnen de container. Dit is hetzelfde concept als in de dockerfile. Via deze ports ga je kunnen communiceren met je containers.<br /><br />
* image: "redis:alpine": <br />
Voor de 2de service/container moet Docker Compose een image van Redis downloaden van Docker Hub. <br /><br />
Zodra je Docker Compose file dan klaar is kan je binnen de directory waar dit bestand staat dan het commando `docker compose up` uitvoeren en dan worden alle containers gemaakt en gestart zoals gewenst.
Ook hier hebben we weer gebruik gemaakt van een zeer simpel voorbeeld van Docker Compose. Docker Compose is capable tot veel meer dan hetgene dat hier getoont is. Aan de andere hand hebben we nu een goed verstaan van Docker Compose om het zelf te kunnen gebruiken.
