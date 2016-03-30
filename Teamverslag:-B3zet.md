#### Teamleden
* Kjell
* Glenn
* Annop
* [Jordi Lakerveld 0834527](https://github.com/b3zet/issues/wiki/Jordi-Lakerveld-(Individueel-verslag))


### Week 1


##### Prototype: werken testen met Q Edison

###### Wat kan hij zoal?
De Q-edison is in staat om te reageren op licht en geluid, het volgen van lijnen en het vermijden van obstakels. 

###### Welke zintuigen heeft een Q Edison (afferent, inputs)
horen en zien.

###### Welke actuatoren? (efferent, outputs)
* Infrarood sensor
* Lichtsensor
* Geluidsensor
* Rijden (wielen draaien)
* Anticiperen en reageren

###### Hoe kan ik programmeren?
Er zijn een aantal voorgeprogrammeerde codes beschikbaar in de vorm van een barcode. De Q-edison is in staat om deze barcodes in te lezen waardoor het programma wordt ingeladen. Ook is er software aanwezig waarmee je je eigen code kunt schrijven. Door de Q-edison met een kabel te koppelen aan de computer wordt het programma ingeladen.

###### Lijst van bouwstenen voor flows met parameters.
* loop
* if - else statement
* wait

###### Lijst van voorbeeld cases in volgorde van informativiteit
sumo wrestle (2): Dit is een programma waarbij twee Q-edisons tegen elkaar gaan "worstelen" binnen een cirkel. De cirkel wordt gemarkeerd door een dikke lijn, waardoor de Q-edions met hun linetracking sensor binnen het speelveld blijven. Zodra ze elkaar tegen komen proberen ze elkaar uit de ring te duwen. 

Deze case geeft het anticipatie en reactie vermogen van de Q-edisons weer. Dit zou goed kunnen worden gebruikt om bepaalde situaties te illustreren waarbij fysieke strijd tussen twee of meerdere partijen nodig is. 

line tracker (1): Dit programma zorgt ervoor dat je Q-edison een getrokken (solid) lijn volgt door middel van zijn linetracking sensor. Dit zou goed kunnen worden gebruikt om bijvoorbeeld een race te simuleren. 

clap controlled driving (1): Bij dit programma maakt de de Q-edison gebruik van zijn geluidsensor om een bepaalde actie uit te voeren. In principe is representeert dit het zintuig horen, waarop een reactie volgt. Een mogelijke test zou kunnen zijn om uit te zoeken hoe hard het aantal decibel moet zijn voordat de Q-edison daadwerkelijk reageert. 

follow torch (1): De Q-edison is met dit programma in staat om licht te volgen door middel van zijn lichtsensor. Hiermee wordt het zintuig zien gesimuleerd. Door middel van een experiment zou je kunnen uitzoeken hoeveel licht er voor nodig is om de lichtsensor te activeren. 

avoid obstacles (1): De Q-edison anticipeert door middel van zijn infrarood sensor op obstakels en voert vervolgens een actie uit. In dit programma is ingesteld dat de Q-edison het obstakel gaat vermijden door eerst het obstakel te herkennen en vervolgens om te draaien en verder te rijden.



###### Wat zijn de beperkingen van een Q-edison?

* Emoties aanvoelen, daar is geen sensor voor.
* Gezichtswaarnemingen kan hij niet vastleggen.
* Flexibel gedrag, hij doet wat er verteld wordt maar komt niet met eigen input.
* Risico nemen, hij heeft geen inschattingsvermogen.
* Socialiseren, toont geen initiatief.
* Vliegen, het is geen drone
* Hij kan niet lopen want de Q Edison heeft alleen wielen
* Hij kan niet springen omdat hij geen hydraulics heeft
* Hij kan niet rollen of zich omdraaien (dit zou mogelijk zijn met hydraulics)
* Hij kan niet over ijs rijden (wielen zijn te glad)
* 3d objecten + keuzes maken
* hij kan niet zwemmen
* hij kan niet van grote hoogtes vallen
* hij kan geen schade detecteren, hij heeft geen sensor
* Bewustzijn
* Persoonlijkheid
* Perceptie
* Leven
* Met elkaar communiceren. Er is geen vorm hoe we met elkaar kunnen communiceren.

##### Reflectie
Vandaag hebben wij als team kennis gemaakt met de mogelijkheden van de Q-edison. Door middel van de sensoren en toegankelijkheid van het programmeren kunnen we met de Q-edison verschillende situaties simuleren om onze hypotheses te toetsen. 

Zoals eerder genoemd bevat de Q-edison twee zintuigen: zien en horen. Door middel van deze twee zintuigen kunnen we de Q-edisons tot op een zekere hoogte representatief stellen voor gedragingen/acties van mensen. Ook hier zien wij mogelijkheden om een prototype te maken met behulp van een Q-edison. Helaas is het niet mogelijk (of heel lastig) om aan de Q-edison andere sensoren toe te voegen. Door bijvoorbeeld een druksensor aan het apparaat toe te voegen zouden we ook het zintuig voelen kunnen illusteren. 

##### Test

###### Gecontroleerd experiment.
Een gecontroleerd experiment bestaat uit een:
* independent variable
* dependant variabel
* constant variabel

De independent variabele (IV) is de variabele die de rol van ‘oorzaak’ binnen het experiment neemt. Deze variabele kun je uit je hypothese halen. Voorbeeld hypothese: Hoe meer water een plant krijgt hoe sneller hij groeit. In dit geval is de hoeveelheid water de IV. 

De dependant variabele (DV) is de variabele die de rol van ‘effect’ binnen het experiment neemt. I.a.w. wat gaat er reageren als de IV veranderd. In het geval van het toevoegen van meer water wordt de plant langer. In dit geval is de DV de lengte van de plant want die veranderd door de IV. 

De constant variabele (CV) is de variabele die afhankelijk is van de omgeving e.d. In het geval dat je vier plantjes kiest om mee te experimenteren moet je jezelf afvragen welke omgevingsfactoren er nog meer kunnen afspelen die voor alle vier de planten geldt. bijvoorbeeld: De planten worden in een kas geplaatst met een temperatuur van 21 graden en worden 6 uur per dag onder kunstmatig licht gehouden. 

Door alle variabele in kaart te brengen kun je het experiment afbakenen waardoor je meer controle hebt over het experiment. Deze drie variabelen vormen een ‘fair experiment’. 

###### Facts.
Feiten zijn stukken informatie die meetbaar zijn. Hier komt een stuk eigen kennis bij kijken. 

###### Hypothese.
Een aanname in de vorm van een vraagstelling. 

###### Theory
In de wetenschap is theorie een model die je kunt toetsen aan de werkelijkheid. Over het geheel is een theorie een denkbeeld, ondersteund met argumenten/verklaringen, over bepaalde aspecten. Het staat in onderlinge samenhang met de hypothese. 

##### Reflectie
Vandaag hebben we de basis van een gecontroleerd experiment geleerd. Doordat we nu kennis hebben gemaakt met de structuur van een gecontroleerd experiment kunnen we het gaan toepassen. Tijdens de testfase hebben we een experiment ontworpen met de Q-edison. We hebben uitgezocht hoe het komt dat de ene Q-edison sneller is dan de andere. Allereerst hebben we de Q-edisons gemarkeerd met een letter (A/B). Beide Q-edisons werden gestart vanaf de startlijn (CV). Het startsein: een tik met een pen tussen de twee Q-edisons, zorgde ervoor dat ze tegelijk startte. Hier begonnen we ons meteen al af te vragen of beide sensoren wel even goed zouden werken (IV). De dependent variabele bij dit experiment zijn tijd en de afstand. 

De hypothese die wij bij dit experiment hebben vastgesteld was:
_De snelheid van een Q-edison is afhankelijk van de hoeveelheid energie in de batterijen._ 

Om andere factoren uit te sluiten hebben we getest of de wielen van invloed waren op de snelheid van de Q-edisons. Dit bleek achteraf niet zo te zijn. Nadat we de batterijen hadden verwisseld werd onze hypothese bevestigd. Om het zeker te weten hebben we de batterijen twee keer verwisseld. 

###### Video's
Test 1: http://youtu.be/90uw8GkzN4E 
Test 2: http://youtu.be/ILrO5xNCk_Q

###### Visueel in kaart brengen van de begrippen
![begrippen](http://i.imgur.com/6aOe3jI.jpg)

##### Analyse

###### Beschrijf aspecten waarin menselijke maat niet van toepassing is op drones (zoals de Q Edison)
* Heeft geen mentaal model
* Heeft geen bewustzijn
* Fysieke kracht
* Geen output zonder input
* Geen embodiment: het besef hebben van je lichaam en de mogelijkheden daarvan. 

###### Beschrijf aspecten waarin de menselijke maat wel van toepassing is op drones
* Elke drone heeft een reactie op een actie net zoals een mens (sensorische input - output).
* Gewaarwording, dus het registeren van een waarneming dat kan worden gemeten.
* Motoriek.
* Zintuigelijke sensoren.
* Leervermogen.

###### Welke aspecten ga je als team inzetten in de volgende ontwerpcyclus. Waarom wel of niet?
Human centered design gaat uit vanuit het conceptuele model, waardoor er na uitvoering testen worden gedaan om het concept beter te laten aansluiten bij het gedrag van de gebruikers.
Wat wij in deze les mee hebben gekregen is dat als je begint met het ethologische model te analyseren (bijvoorbeeld met een onderzoekstechniek “Fly on the wall”), je veel problemen kunt voorkomen voordat het concept nog is gerealiseerd.

###### Laat zien met een video dat de menselijke maat van toepassing is op drones
https://www.youtube.com/watch?v=ff8ELzKHxh0

De video toont een autonome drone. Dit houdt in dat de drone op basis van zijn waarnemingen kan bepalen waar hij heen moet en wat hij moet ontwijken. De drone bepaald zijn positie door de omgeving te scannen. Door middel van van lasers en GPS wordt er een 3D map gecreeërd. Op basis van zijn 3D omgeving gaat hij een bepaalde handeling uitvoeren. Het anticiperen (d.m.v. sensoren) op een situatie met een daarop volgende actie uit te voeren komt overeen met het menselijk gedrag. Het verschil tussen een mens en deze autonome drone is dat een mens zijn eigen interpretatie geeft aan zijn waarnemingen waardoor de beslissing gebonden kan zijn aan bijv. context/empathisch vermogen. Een drone is geprogrammeerd om een vaste handeling uit te voeren zoals de mens dat bedoeld heeft. Het inschattingsvermogen van een drone wordt gebaseerd op algoritmes en niet op persoonlijke ingeving, zoals bij mensen.

_Drones and the Question of “The Human” - Roger Berkowitz_


##### Ontwerpen

###### Plan deze ontwerpfase (één of twee keer 90 minuten); timebox de taken.
* 20 Min - divergeren (issues) 
* 10 Min - convergeren (1 issue kiezen
* 30 Min - divergeren (vragen)
* 30 Min - vragen sorteren MOSCOW
* Totaal = 90 Min

###### Elk teamlid stelt ten minste 20 mogelijke en onmogelijke problematische overgangen in het leven van een student voor.

Simpele (ongezonde) maaltijd klaarmaken - gezonde maaltijd koken
Bank zitten - fitnessen
Bank zitten - schoonmaken
Bezig op internet - huiswerk maken.
Thuis dingen doen - naar je ouders gaan
Niet opruimen - opruimen
Vuile vaat - schone vaat
Geen boodschappen - Boodschappen gedaan
Onbewust eten - bewust eten
Geld uitgeven - geld sparen
Vermoeid voelen - Fit voelen
Stress	- Relaxed
Als een hermietkreeft leven - Sociaal leven
Roker	- Geen roker
Belastingschuld - Geen belastingschuld
Ranja drinken - Bier drinken
geen muziek - Muziek luisteren
Somber leven - Blij leven
Super Saiyen 1 - Super Saiyen 2
Date in de bar - Erotieke thuissessie	
Wakker worden	- 	Naar school gaan
Onbegrijpelijke les	-	Begrijpen
Thuis zijn   		-	Iets leuks met vrienden zijn
Moe			-	Uitgerust
Gitaar vals		-	Gestemt
Lege koelkast		-	Volle koelkast
Honger		-	Voldaan
Geen conditie		-	Marathon lopen
Geen geld		-	Miljonair
Bleke huid		-	Bruine huid
Batterij leeg		-	Batterij vol
Wekker niet gezet	-	Op tijd wakker worden
Gestrest		-	Zen
Dik			-	Dun
Kwaad			-	Kalm
Inspiratieloos		-	Vol Inspiratie
Opdrachten hebben	-	Opdrachten voltooid
Koude douche		-	Perfecte temperatuur douche
Behoefte aan lol	-	Geëntertained
Gevaar		-	Veilig
Negeren				- 	Reageren
Invalide				- 	Lopen
Sinaasappelsap uit een pak		- 	Verse sinaasappelsap 
Neerstorten				-	Vliegen
Aan de medicijnen			-	Gezond
Nemen					-	Geven
Dronken				-	Nuchter
Mis slaan				-	Raak slaan
Opgeven				-	Doorzetten
Volle band				-	Lekke band
Gespannen				-	Ontspannen
Gele tanden				-	Witte tanden
Dakloos				-	In een huis wonen
Lege zalen				-	Volle zalen
Zinken					-	Drijven
Doof					-	Horen
Blind					-	Zien
Donker					-	Licht
Glas half leeg				-	Glas half vol
Afgewezen				-	Aangenomen

###### Gekozen probleemstelling
**Date in de bar - Erotieke thuissessie**

###### Keuze voor dit probleem


	


			


### Week 2


##### Prototype

##### Test

##### Analyse

##### Ontwerpen




### Week 3


##### Prototype

##### Test

##### Analyse

##### Ontwerpen

### Week 4 
> ### VACATIONEN


### Week 5


##### Prototype

##### Test

##### Analyse

##### Ontwerpen