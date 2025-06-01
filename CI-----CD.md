## Inleiding tot CI / CD ##  
<p align="center"><img align="right" src="https://github.com/user-attachments/assets/3a63046a-6437-4ae9-afcf-81e590a9f48f" width="200"></p>
In dit stuk gaan we het nog hebben over CI / CD, maar wat is dat nu precies? CI / CD staat voor Continuous Integration en Continuous Deployment (of Delivery). Het zijn moderne softwareontwikkelpraktijken waarmee je sneller en consistenter code kan schrijven, testen en uitrollen.<br />
Bij Continuous Integration wordt code van meerdere developers regelmatig samengevoegd. Elke keer dat er nieuwe code wordt gepusht, wordt automatisch een build gestart en worden tests uitgevoerd. Zo weet je meteen of je code goed werkt en blijft de main branch altijd stabiel.<br />
Bij Continuous Deployment (of Delivery) wordt de geteste code automatisch uitgerold naar een test of productieomgeving zoals bij ons docker bijvoorbeeld. Bij Delivery gebeurt dit handmatig na goedkeuring, terwijl bij Deployment alles volledig automatisch verloopt.<br /><br />

Het gebruiken van CI / CD heeft meerdere voordelen. Een aantal van deze voordelen zijn:<br />
* **Snellere feedback:** Je weet meteen of je code breekt na een commit.
* **Minder bugs in productie:** Fouten worden vroeg gevonden door automatische tests.
* **Snellere releases:** Nieuwe features of fixes kunnen sneller live.
* **Meer vertrouwen in code:** Door automatische checks hoef je je minder zorgen te maken dat er iets fout gaat.  

## Opzetten CI / CD Pipeline ##  
Hoe kunnen wij nu in onze context gebruik gaan maken van CI / CD. Wij gaan dit aan de hand van github doen. Github heeft namelijk een functie genaamd Github Actions. Hiermee gaan wij wat automatisatie kunnen toepassen op onze projecten.<br />
Aangezien dit een redelijk proces is gaan we dit opdelen in een aantal stukjes zodat alles overzichtelijk kan blijven.

### Github Repository ### 
Voor dit hoofdstuk gaan we er van uit dat jullie een beetje bekend staan met Github, maar om toch zeker te zijn dat iedereen op de zelfde pagina staat ga ik nog snel over het proces gaan om tot een eigen Github repository te komen.<br />
Hiervoor heb je natuurlijk wel een project nodig. Als voorbeeld kan je wel een kleine html pagina gebruiken of gelijkaardig.<br />

Om te beginnen is het belangrijk dat je een Github account hebt. Als je deze hebt is het zo simpel als een nieuwe repository aan te maken op jouw account.<br />
Navigeer nu naar je nieuw gemaakt repository. Hier ga je onder de "code" tab rechts een groene knop zien dat ook "code" zegt. Hier mag je op klikken waarna je de url gaat copieren onder de https sectie. Deze link ga je nodig hebben om je project op de repository te krijgen.<br />

Nu mag je met de link in je clipboard naar de locatie gaan waar je je project wilt bijhouden. In deze map gaan we github een nieuwe folder laten aanmaken die verbonden is met je github repo online. Zodra je een folder gevonden hebt mag je het commando `git clone --repository link--` uitvoeren binnen deze folder (hier raad ik persoon Git Bash voor aan) met dan de link die je eerder gekopierd hebt. Zodra het commando klaar is met uitvoeren ga je hier een nieuwe folder te zien krijgen met dezelfde naam als je Github repository.<br />

Om nu je project in de repo te krijgen moet je gewoon alle bestanden van je project kopieren naar de nieuwe github folder. Binnen die folder open je dan weer je command prompt en ga je 3 commando's uitvoeren:

* `git add .`
* `git commit -m "project init"`
* `git push`

Zodra dat allemaal klaar is zou je nu online naar je repository moeten kunnen gaan en daar al je bestanden van je project kunnen zien.

### docker-compose aanmaken ###  
Nu dat je project op Github staat kunnen we beginnen met het maken van de pipeline aan de hand van Docker en Github Actions.