#### Teamleden
* [Kjell Willemstein 0874575](https://github.com/b3zet/issues/wiki/Kjell)
* [Glenn Diependaal 0872428 - Individueel verslag](https://docs.google.com/document/d/1bj3QoKyud2Ha-50XY0oXGN_s2ITYMsrH75_G8ibb_9g/pub)
* [Glenn Diependaal 0872428 - Labjournaal](https://docs.google.com/document/d/1LgKPnt5Tbl3WAMyNqLhage9KNma8lGTg7dAPQ5xMCtk/pub)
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

* Simpele (ongezonde) maaltijd klaarmaken - gezonde maaltijd koken
* Bank zitten - fitnessen
* Bank zitten - schoonmaken
* Bezig op internet - huiswerk maken.
* Thuis dingen doen - naar je ouders gaan
* Niet opruimen - opruimen
* Vuile vaat - schone vaat
* Geen boodschappen - Boodschappen gedaan
* Onbewust eten - bewust eten
* Geld uitgeven - geld sparen
* Vermoeid voelen - Fit voelen
* Stress	- Relaxed
* Als een hermietkreeft leven - Sociaal leven
* Roker	- Geen roker
* Belastingschuld - Geen belastingschuld
* Ranja drinken - Bier drinken
* geen muziek - Muziek luisteren
* Somber leven - Blij leven
* Super Saiyen 1 - Super Saiyen 2
* Date in de bar - Erotieke thuissessie	
* Wakker worden	- 	Naar school gaan
* Onbegrijpelijke les	-	Begrijpen
* Thuis zijn   		-	Iets leuks met vrienden zijn
* Moe			-	Uitgerust
* Gitaar vals		-	Gestemt
* Lege koelkast		-	Volle koelkast
* Honger		-	Voldaan
* Geen conditie		-	Marathon lopen
* Geen geld		-	Miljonair
* Bleke huid		-	Bruine huid
* Batterij leeg		-	Batterij vol
* Wekker niet gezet	-	Op tijd wakker worden
* Gestrest		-	Zen
* Dik			-	Dun
* Kwaad			-	Kalm
* Inspiratieloos		-	Vol Inspiratie
* Opdrachten hebben	-	Opdrachten voltooid
* Koude douche		-	Perfecte temperatuur douche
* Behoefte aan lol	-	Geëntertained
* Gevaar		-	Veilig
* Negeren				- 	Reageren
* Invalide				- 	Lopen
* Sinaasappelsap uit een pak		- 	Verse sinaasappelsap 
* Neerstorten				-	Vliegen
* Aan de medicijnen			-	Gezond
* Nemen					-	Geven
* Dronken				-	Nuchter
* Mis slaan				-	Raak slaan
* Opgeven				-	Doorzetten
* Volle band				-	Lekke band
* Gespannen				-	Ontspannen
* Gele tanden				-	Witte tanden
* Dakloos				-	In een huis wonen
* Lege zalen				-	Volle zalen
* Zinken					-	Drijven
* Doof					-	Horen
* Blind					-	Zien
* Donker					-	Licht
* Glas half leeg				-	Glas half vol
* Afgewezen				-	Aangenomen

###### Gekozen probleemstelling
**Date in de bar - Erotieke thuissessie**

###### Keuze voor dit probleem
1. Wij zijn niet bang voor een uitdaging.
2. We konden ons al visualiseren hoe het prototype er ongeveer uit zou gaan zien.

###### Doelgroep
Vrijgezellen Millenials die frequent op een date gaan.

###### huidige situatie en gewenste situatie
De huidige situatie is dat het lastig is om je date zover te krijgen om mee naar huis te gaan. Wij willen onderzoeken hoe dit komt en hoe we dit kunnen oplossen. Indien we de oplossing hebben gevonden komen we in een situatie waarin we een succesformule hebben om je date zover te krijgen dat ze met je meegaat(gewenste situatie).
 
###### Vragen voor de doelgroep
* Hoe begin je met voorstellen?							M
* Heb je bepaalde gespreksonderwerpen die je probeert te vermijden?		M
* Hoe merk je dat je goed of slecht bezig bent? 					M
* Hoe zorg je ervoor dat je iemand mee naar huis kan nemen?			M
* Hoe selecteer je de juiste locatie voor een date? Speelt dit een rol in de erotieke thuissessie? 										M
* Ben je wel eens met iemand meegegaan naar huis na een date? Hoe kwam dat?	M
* Probeer je je date fysiek aan te raken? zo ja, hoe? 					M
* Wat zou je anders doen op de volgende date? 					M
* Wat is jouw grootste afknapper? 							M
* Hoe vaak ga je op een date?								M
* Hoe komt een date tot stand? 							M
* Is het mogelijk om zonder date een erotieke thuis sessie te garanderen?		M
* Waar loop je tegenaan bij een date?							S
* Probeer je altijd iemand mee naar huis te nemen voor een erotieke thuissessie?	S
* Hoe bereid je je voor?									S
* Geef je complimentjes tijdens een date? Zo ja, kan je voorbeelden noemen?	S
* Hoelang duurt een gemiddelde goede date?						S
* Heb je een bepaald ritueel voordat je naar de date gaat?				C
* Ben je wel eens weggelopen tijdens een date? zo ja, waarom?			C
* Kun je een succesvolle date beschrijven? / Wat maakt een date succesvol? 	C
* Wat zou er moeten gebeuren om jouw date thuis uit te nodigen?			M
* Maakt de locatie veel impact op “de” beslissing?					M
* Hoe gedraag je je tijdens een date?							M
* In hoeverre speelt alcohol hier een rol in?						M
* Wat zijn je behoeftes tijdens een date?						M
* Wat zijn jouw do’s en dont’s tijdens een date?					M
* Wat is voor jou echt TOO Much?							M
* Hoe kan iemand jou imponeren?							M
* Heb je wel eens een one-night-stand gehad?					S
* Wat doe je tijdens een date?								S
* Wat kan “de” gedachte voor je verpesten?						S
* Hoe vaak heb je dates?								S
* Hoe komt jouw date tot stand?							S
* Hoe selecteer je je date?								C
* Speelt deze keuze om “het te doen” een rol tijdens een date?			C
* Hoe fantaseer je over de date voordat deze plaatsvind?				C
* Ben je bereidt om iemand thuis uit te nodigen na een date? (open maken)		W
* Hou je van een drankje?								W
* Is een bar de juiste locatie?								W
* Uiterlijk of Innerlijk?									W
* Met wat voor doel date je?								M
* Hoe leer je iemand het liefst kennen voor je überhaupt gaat daten?		M
* Wat moet voor jou de doorslag geven om met iemand te daten?			M
* Ben je de eerste date wat afstandelijk of zoek je de intimiteit op?			M
* Wat doet voor jou afbreuk aan een ideale date?					M
* Waar date je het liefst?								M
* Heb je ooit iemand een tweede kans gegeven na een slechte deed?		M
* Doe je je vaak anders voor dan je bent tijdens een date, zo ja waarom?		M
* Wat moet er voor jou zijn om een goede klik te hebben?				M
* Vraag jij meestal iemand op date of wacht je tot je gevraagd wordt?		S
* Zou je het er voor over hebben lang te moeten reizen voor een date?		S
* Ben je vaak gespannen tijdens date?						S
* Zijn er een aantal dates nodig voordat je het doet? 					S
* Wat wil je het liefst van die persoon te weten komen tijdens een date?		S
* Date je in de hoop er een serieuze relatie aan over te houden of juist niet,		C
* Hoe lang duurt een ideale date voor jou?						C
* Wat is voor jou belangrijker uiterlijk of innerlijk?					C
* Waar let je op bij iemand zijn uiterlijk?						W
* Waar let je op bij iemand zijn innerlijk?						W
* Zou je met iemand daten die een kind heeft, waarom?				W

###### Must have
* Hoe begin je met voorstellen?							
* Heb je bepaalde gespreksonderwerpen die je probeert te vermijden?		
* Hoe merk je dat je goed of slecht bezig bent? 					
* Hoe zorg je ervoor dat je iemand mee naar huis kan nemen?			
* Hoe selecteer je de juiste locatie voor een date? Speelt dit een rol in de erotieke thuissessie? 										
* Ben je wel eens met iemand meegegaan naar huis na een date? Hoe kwam dat?	
* Probeer je je date fysiek aan te raken? zo ja, hoe? 					
* Wat zou je anders doen op de volgende date? 					
* Wat is jouw grootste afknapper? 							
* Hoe vaak ga je op een date?								
* Hoe komt een date tot stand? 							
* Is het mogelijk om zonder date een erotieke thuis sessie te garanderen?
* Met wat voor doel date je?								M
* Hoe leer je iemand het liefst kennen voor je überhaupt gaat daten?		M
* Wat moet voor jou de doorslag geven om met iemand te daten?			M
* Ben je de eerste date wat afstandelijk of zoek je de intimiteit op?			M
* Wat doet voor jou afbreuk aan een ideale date?					M
* Waar date je het liefst?								M
* Heb je ooit iemand een tweede kans gegeven na een slechte deed?		M
* Doe je je vaak anders voor dan je bent tijdens een date, zo ja waarom?		M
* Wat moet er voor jou zijn om een goede klik te hebben?				M

###### Flows
![flows](http://i.imgur.com/EUa0smW.jpg)

##### Reflectie
We hebben besloten om nog geen conclusie te trekken voor de testcase, omdat we eerst de cases willen voorleggen aan de rest van ons team voordat we er mee verder gaan. Door de MOSCOW methode hebben we bepaald welke vragen het meest relevant en waardevol zijn voor ons om te beantwoorden. Aan de hand van deze vragen hebben we de flows bedacht zoals de afbeelding hierboven aangeeft. Het meest zijn we geïnteresseerd in het gedrag van doelgroep tijdens een date. Onze aanname/hypothese is namelijk dat het gedrag van bepalend is op de besluitvorming van het meisje tijdens de date. Daarnaast willen we onderzoeken in hoeverre het nuttigen van alcohol afhankelijk is met de besluitvorming. Daarom gaat onze voorkeur uit naar flow nummer #1 en #5.

Daarentegen hebben we wel een lastig onderwerp gekozen om een gecontroleerd experiment uit te voeren. Doordat we de test met verschillende mensen moeten doen komen er ook steeds meer variabelen bij, waardoor het lastig wordt om het constant te houden. We zouden dit kunnen oplossen door het onderzoek in grote getallen te doen en daar het gemiddelde van te nemen of mensen zoeken die vergelijkbare interesses/gedachtes/gedragingen hebben om er een 'fair' experiment van te maken.

###### Convergeren
Onze aanpak was om van ieder teamlid 4 items te selecteren (door te markeren) die ons interessant leek om te onderzoeken. Vervolgens hebben we de 12 geselecteerde items besproken, waarna ieder een keuze moest maken uit de lijst van een ander. Hierdoor hadden we nog 3 items over, waarna vervolgens onze keuze is gevallen op: 
** Date in de bar --> Erotieke thuissessie (meisje mee naar huis). **



### Week 2

##### Prototype

Opdracht 1
Laat de LED knipperen op de Q Edison én op de ingebouwde LED op een Arduino.

// Pin 13 has an LED connected on most Arduino boards.
// give it a name:
int led = 13;

// the setup routine runs once when you press reset:
void setup() {
  // initialize the digital pin as an output.
  pinMode(led, OUTPUT);
}

// the loop routine runs over and over again forever:
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second
}

laat bij beiden de LED snel knipperen
// Pin 13 has an LED connected on most Arduino boards.
int led = 13;

void setup() {
   pinMode(led, OUTPUT);
}

void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for a second
}

laat bij beiden de LED een morse-code bericht uitzenden
// Pin 13 has an LED connected on most Arduino boards.
int led = 13;

void setup() {
   pinMode(led, OUTPUT);
}







void loop() {
// DIT IS DE S  
digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for a second

  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for a second

  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for a second

// DIT IS DE O  
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second

  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second

  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);               // wait for a second

// DIT IS DE S  
  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for a second

  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for a second

  digitalWrite(led, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(100);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by making the voltage LOW
  delay(100);               // wait for a second
}

wat zou je nodig hebben om de LEDs op de Q Edison en Arduino synchroon te laten knipperen? Elke student verzint en beschrijft één andere oplossing
De connectie tussen de edison en de arduino duurt even, dus de code van de arduino zal meteen verschijnen en dus moet er een delay gemaakt worden. De edison kan dan een gewone timing aanhouden.

Wat zijn de overeenkomsten en verschillen tussen de Q Edison en de Arduino? Elke student beschrijft één verschil of overeenkomt.
Kjell: De connectie tussen de edison en de arduino duurt even, dus de code van de arduino zal meteen verschijnen en dus moet er een delay gemaakt worden. De edison kan dan een gewone timing aanhouden.

Glenn: Ze hebben allebei inputs om iets in te kunnen laden.

Als team: In welke situatie kies je voor een Q Edison, in welke voor een Arduino-gebaseerde oplossing?
De connectie tussen de edison en de arduino duurt even, dus de code van de arduino zal meteen ````````verschijnen en dus moet er een delay gemaakt worden. De edison kan dan een gewone timing aanhouden.

## Definition of Done
Code voor het knipperen van de LED in de Arduino, met commentaar
Uitleg: De standaard code beschrijft wanneer de leds aan of uit gezet kunnen worden. Door middel van een delay kunnen de leds aan of uit gezet worden. Dan begint de loop weer opnieuw.

individueel: een korte beschouwing van wanneer jij voor een Arduino zou kiezen en waarom
Kjell: Ik zou de arduino gebruiken voor mini prototypes en het aansturen van grotere apparaten.

Glenn: Ik zou de arduino gebruiken voor het vergemakkelijken van kleine handelingen thuis. Het aanzetten van mijn pc, het openen en op slot doen van de voordeur, koffie zetten, verwarming aanzetten.

Opdracht 2
kijk op deze pagina: http://playground.arduino.cc/Main/InterfacingWithHardware
kijk op deze pagina: https://www.sparkfun.com/categories/23?sort_by=popular&per_page=250
kies per persoon vijf concrete sensoren om te verkennen. Beschrijf wat ze kunnen en wat je ermee zou kunnen voor jouw concept.

kies als team een set sensoren om te kopen

## Definition of done

Kjell

1.
MPR121QR2 IC en fabrikant
* $14.95
* touch
* II
* fucked up - best redelijke nauwkeurig, behalve voor dikke vingers
* Pressure plates die weten wanneer je je bed uitstapt
2.
SEN-12642 ROHS en fabrikant

* $10.95
* sound
* III
* nauwkeurigheid is lastig, heeft met frequentie en afstand te maken van de arduino en het geluid
Geluid van de douche zorgt ervoor dat de arduino kan beginnen. Nadat het geluid van de douche is gestopt berekent de arduino de tijd die nog over is tot moment van vertrek. Hier zal hij op inspelen.

3.
DEV-12081 ROHS

* weather
* I
* De nauwkeurigheid van de weather shield module is goed, de verschillende elementen geven een redelijk exacte lijst aan * data. 
* De weather shield module kan in samenwerking met de temperatuur module tijd berekenen die de gebruiker nodig heeft

4.
SEN-13007

* $31.95
* fingerprint - scan
* I
* De nauwkeurigheid van de fingerprint is hoog. Leest alleen persoonlijke afdrukken

5.
SEN-12804

* $54.95
* color camera
* II
* De nauwkeurigheid van de color comera is redelijk.
* Hij kan zien of je boterhammen aan het rotten zijn.

Glenn

1.
PIR Motion Sensor (JST)

* $9.95
* beweging
* |
* Zeer nauwkeurig bij lichte bewegingen, heeft verder met de afstand van de adruino te maken.
* Beweging voor de koelkast waardoor je een reminder krijgt.

2.
Temperature Sensor - TMP36

* $1.50
* Temperatuur
* ||
* Nauwkeurig en eenvoudig in gebruik en hoeft niet gekalibreerd te worden.
* Meet de temperatuur buiten waarbij de adruino advies kan geven over wat je voor drinken mee moet nemen.

3.
Geophone - SM-24

* $59.95
* Meet grondtrillingen/aardbevegingen
* ||
* Nauwkeurig en hoeft niet gekalibreerd te worden.
* Energie kan gebruikt worden om de adruino te laten werken..

4.
SparkFun RGB Light Sensor - ISL29125

* $7.95
* Reageert op licht
* |
* Nauwkeurig en hoeft niet gekalibreerd te worden.
* Kan reageren op wanneer het licht aan gaat in de kamer.

5.
Magnetic Door Switch Set

* $2.95
* Reageert op wanneer een deur open of dicht is.
* ||
* Nauwkeurig en hoeft niet gekalibreerd te worden.
* Kan weergeven wanneer iemand zijn eten uit de koelkast heeft meegenomen (wanneer de koelkast voor het laatst open is geweest).

Annop

1. 
Force sensitive Resistor 0.5”

* variabele weerstand, registreert van 100g-10kg druk
* $6.95
* druksensor
* rating
* nauwkeurigheid
* hoe werkt t samen met je concept?

https://github.com/buimf/ubipsych/issues 
ZX distance and gesture sensor XYZ interactive

https://www.sparkfun.com/products/9088
mini photocell $1.50

https://www.sparkfun.com/products/12650 
heart rate monitor $1,95

https://www.sparkfun.com/products/10289
tilt sensor AT407

##### Test

Verwerkt in onderstaande reflectie

##### Analyse

###### PERCEPTIE versus COGNITIE

Human centered design is gericht op ons als mens en de begrijpbaarheid. Het is zowel gebaseerd op de fysieke en psychische behoefte van de mens/gebruiker, en geeft de gebruiker de gelegenheid om te presteren op het hoogste niveau. Human factors draait om objecten en de omgeving van de mens en hoe zij deze informatie verwerken. Bij neuro ethologie wordt er gekeken naar de hersenen en hoe prikkels van buitenaf worden omgezet naar neurale codes. Semiotiek gaat over het gebruik van tekens en symbolen en de betekenis daarvan die door de mensen gezamenlijk zijn afgesproken, je leert het dus aan als mens.
Affordance gaat om de meerwaarde tussen een object en zijn omgeving en de relatie tussen de mens die gestimuleerd moet worden door het object om tot een bepaalde actie over te gaan. Een goed voorbeeld is een deurklink waarbij er van je gevraagd wordt om het te duwen of draaien.

##### Ontwerpen

Verwerkt in onderstaande reflectie

##### Reflectie

######Prototype
Deze week zijn wij van concept overgestapt. De heren die het nieuwe concept bedacht hadden waren niet aanwezig. Ook was het nieuwe concept niet doorgecommuniceerd. In overleg met de docenten hebben wij besproken een nieuwe conceptrichting te pakken en hiermee verder te gaan. Jordy en Justin hadden het concept: daten - erotische thuissessie bedacht. Justin heeft alles na dit concept niet meer kunnen deelnemen aan onze groep, aangezien hij stage ging lopen. Jordy was deze week in Maastricht als begeleider voor de excursie 1ste jaars. Annop heeft zich deze week ook als nieuw lid bij de groep gevoegd.

Het concept waar wij ons nu op willen richten is het volgende: wakker worden -  geen ontbijt. 

In de tweede les van prototype hebben wij onderzoek gedaan naar welke sensoren we mogelijk kunnen gebruiken voor ons concept. Een aantal voorbeelden van welke ons nuttig lijken voor het concept waren een bewegingssensor, temperatuursensor en een lichtsensor. 

Deze sensoren zouden kansen kunnen creeëren voor ons concept. Zo kan de bewegingssensor kunnen detecteren wanneer iemand wakker is, of opstaat sochtends. De temperatuur sensor kan detecteren of iemand wakker is door dat de douche wordt aangezet bijvoorbeeld, of zelfs reistijd berekenen of uitval van ov bekijken als het gevroren heeft. De lichtsensor kan hierin een vervanging zijn van de rest door te meten of er lichten worden aangezet in huis, je zet het licht aan als hij wakker wordt. 

Vervolgens hebben we na het onderzoek naar verschillende sensoren besproken welke toepasbaar zouden kunnen zijn binnen ons concept. Onze voorkeur voor het eerste prototype ging uit naar de druksensor, omdat het intuïtief is en mensen het gewend zijn hun wekker uit te schakelen. Studenten hebben sochtends vaak geen structuur en zijn heel chaotisch. Elke student zet sochtends zijn wekker en deze moet hij ook uitzetten. Dit is een patroon dat iedere student elke schooldag herhaalt (als hij sochtends vroeg naar school gaat). Hij heeft zichzelf aangeleerd of misschien wel van andere geleerd dat hij een wekker moet zetten, hij maakt hierbij gebruik van zijn cognitieve functies. Wij willen voor ons concept onderzoeken hoe wij de student sochtends structuur kunnen bieden, zodat hij rustiger (zowel mentaal als fysiek) zijn dag kan beginnen. Deze sensoren kunnen hierbij een uitkomst bieden voor het creëren van meer structuur in hun ochtendroutines.

######Testen
Uit het prototype hebben wij gehaald dat we graag willen onderzoeken hoe de ochtend van een student eruit ziet. Dit is een handige test om te kijken op welke manier wij de student structuur kunnen bieden. Hiervoor zijn wij in de testles gezamenlijk bezig geweest met het opstellen van de ideale testruimte. Deze testruimte hebben wij uitgetekend in de meest ideale omgeving met daarbij het mentaal model. Het complete plaatje geeft een overzicht wat de belangen zijn van onze doelgroep (studenten). Bij het maken van de testruimte hebben we gezamenlijk gekeken wat wij 's ochtends zoal doen en deze overeenkomsten verwerkt in onze testruimte. Ook willen wij met deze testruimte testen hoe ons prototype zou communiceren om de student wakker te krijgen en hoe de informatie die wij willen overbrengen het best tot zijn recht komt.

![](http://i.imgur.com/eyqBbVX.jpg )
![](http://i.imgur.com/zl5njxC.jpg)

Ook hebben we een video bekeken over betrouwbaarheid, validiteit en vooroordelen van onderzoeken. Dus wanneer is een experiment consequent of niet? Opzoek naar overeenkomsten in je experiment en verschillende uitkomsten op hetzelfde experiment van verschillende doelgroepen. De test maken we betrouwbaar door per deelnemer op te schrijven wat hun ochtend routine is. Daarna doorlopen zij hetzelfde scenario binnen dezelfde ruimte. De test wordt uiteindelijk gehouden met twee CMD studenten. De factoren die daarin kunnen veranderen zijn: voorbereiding voor in de ochtend, wijzigingen van het schoolrooster, notificaties op hun mobiel (facebook, whatsapp etc) en tijden van het openbaar vervoer.

Aan het einde van de les hebben we de keuze gemaakt voor 3d print workshop. Tijdens deze workshop willen wij een case kunnen ontwerpen voor ons concept en hoe we dit verder kunnen gebruiken voor andere concepten in de toekomst. Verder kijken we naar de mogelijkheden en nadelen, als dit dus niet mogelijk is gaan we opzoek naar een alternatief.

######Analyse
Tijdens analyse hebben we les gehad over gewaarwording en perceptie, en het begrip cognitie. Het was in het begin wat vaag maar na ons verder ingelezen te hebben werd het wel duidelijk. We weten nu dat gewaarwording het waarnemen van aspecten die meetbaar zijn en bij perceptie komt besluitvorming kijken. Perceptie is in de mentale ruimte en gewaarwording in de fysieke ruimte.Cognitie is het lerend vermogen, dus informatie kunnen interpreteren. Binnen onze doelgroep is dit dus het vaste patroon wat de student heeft aangeleerd. 

Het is dus slim om stil te staan bij de aangeleerde patronen als we gaan kijken naar een doelgroep. Helaas hadden we de test al gedaan, voordat we deze les kregen. Toch is het goed om bij experimenten stil te staan bij deze begrippen.

![](http://i.imgur.com/mPIalq8.jpg), uit deze test zou dus komen dat ik ⅔ creatief ben in mijn rechter hersenkwab. Of dit nu een fabel of feit is, is een raadsel. Volgens Rob is het belangrijk een mening van iemand niet meteen aan te nemen. Kijk goed naar de mening en de onderbouwing, hoe kan het anders, valt daar ook iets voor te zeggen? Dat is de enige manier waarop je je bewust kan zijn over bepaalde onderwerpen of factoren.

######Ontwerpen
Tijdens de ontwerples hebben wij geprobeerd om een mentaal model te maken. Dit liep niet heel soepel , want we wisten niet precies wat dit inhield. Wij hebben een eerste versie gemaakt, wat uiteindelijk een stroomdiagram bleek te zijn.

Stroomdiagram:
![](http://i.imgur.com/io9eNQE.jpg)

Met behulp van dit model en in overleg met de docenten hebben wij een beter mentaal model neergezet wat hier te zien is:

Mentaal model:
![](http://i.imgur.com/zl5njxC.jpg)

Door het mentaal model te maken , zijn we ons meer bewust geworden over de achterliggende redenen van de student. Zijn reden waarom hij bepaalde keuzes maakt, dit niet voor iedereen even duidelijk zullen zijn.

Door het begin en doelsituatie uit te schrijven hebben we meer duidelijkheid kunnen krijgen in ons onderwerp en hoe we de doelgroep willen helpen. Door verschillende testopstellingen te formuleren weten we welke sensoren we kunnen gebruiken en uit kunnen testen: bewegingssensor voor in de koelkast, geluidssensor die het geluid van de douche herkent en deurmat pressure plate die weet wanneer de student vertrekt.


### Week 3

#### Prototype

We hebben een timer gebouwd met arduino. Eerst liepen we nog tegen een probleem aan waarbij de timer met ogenschijnlijk willekeurige sprongen omlaag bleef gaan in het negatieve. Het bleek dat we een andere versie van een stukje code moesten gebruiken waardoor dit werd voorkomen. Het probleem lag hem tevens in de rekensnelheid van de arduino waardoor hij veels te snel aftelde.

- Independent
De onafhankelijke variabelen van onze test waren de triggers, waaronder een drukgevoelig plaatje bijvoorbeeld bij het bed en de doucheknop en koelkast en een lichtsensor. We hebben deze voor het experiment vervangen met een druk knopje.

- Dependent
De variabele die we maten was de tijd die een persoon er daadwerkelijk over deed om de ochtendrituelen te voltooien. Het ging hierbij om zaken als douchen, tas inpakken, omkleden en ontbijten.
 
- Controlled
De gecontroleerde variabele was de tijd waarin gemeten werd (seconden) middels een aflopende timer. Dit maten we zowel zonder- als met het gebruik van de timer. De gecontroleerde variabelen waren het totaalpakket aan taken wat in de ochtend werd uitgevoerd, wat de student zou doen als hij dit op zijn eigen tempo kon doen zonder iets te missen.

#### Test

Uitvoering

Stappen Annop:
- wakker liggen en uitrekken
- muziek aanzetten
- tas inpakken
- thee zetten x2
- strijken van een overhemd
- korter douchen
- kleren aan
- laptop meenemen
03:18

Gecontroleerd experiment: verkorten van de tijd
Stappen Annop:
- wakker liggen en uitrekken
- muziek aanzetten
- tas inpakken
- thee zetten x2
- strijken van een overhemd
- korter douchen
- kleren aan
- laptop meenemen

02:00
 
Stappen Kjell:
- wakker liggen &amp; snoozen
- iPad bekijken voor steam
- douchen
- kleren aandoen
- lunch klaarmaken en ontbijten
- eten pakken en drinken vullen
- tandenpoetsen
- laptoptas halen
- schoenen aandoen en de deur uit
 
02:53
 
Gecontroleerd experiment: verkorten van de tijd
Stappen Kjell:
- wakker liggen &amp; snoozen
- iPad bekijken voor steam
- douchen
- kleren aandoen
- lunch klaarmaken en ontbijten
- eten pakken en drinken vullen
- tandenpoetsen
- laptoptas halen
- schoenen aandoen en de deur uit

02:00

#### Ontwerpen

Vragen:
* Bereid je je nog voor op de volgende dag? 
* Woon je nog thuis?
* Wordt social media sochtends al aangeboden?
* automatisering van ochtendrituelen
* Het is heel belangrijk dat er wordt ingespeeld op goede nachtrust en fijn wakker worden. Dit zal de student helpen om rustig en makkelijk wakker te worden.

Het concept: 
Gebaseerd op participatie cultuur; Tandarts plant jouw afspraak in.
Evenementen / afspraken worden via Social Media / gebruikte applicaties inzichtelijk gemaakt via de klok. 

Technologische trends:
* Digital security
* Connected Home
* Hybrid Cloud Computing

Enchanted objects:
Omniscience : the desire to know all.

Reactie van fabrikanten:
Ze zijn blij met de nieuwe doelgroep.

Partners & Concurrenten
* Wunderlist (takenapp)
* Philips (wake up light)
* Arduino 
* Facebook 
* Google Agenda 
* Apple Calender 

Hoe draagt een goede nachtrust bij aan de structuur van de student?

####Analyse & Reflectie
In week 3 probeerden we een testbaar prototype op te leveren. Hiervoor moesten we weten wat we gingen testen en hoe we dit gingen testen. We gingen testen of we met de arduino een serie lampjes konden laten aflopen op het moment dat dit getriggerd werd door een sensor. Dit hebben we in de kas getest met de arduino aan een laptop.

We hadden eerder in de conceptfase al bedacht dat we iets gingen ontwerpen om studenten minder stressvol wakker te laten worden. Aanvankelijk was het idee om een display de informatie van de roosters van studenten en agenda’s tegen informatie van het OV aan te houden. Achteraf bleek dat we geen display moesten gebruiken. Op deze manier kwamen we op het idee van kleuren, dus lampjes met groene, rode en multi-kleur. Ons apparaat  helpt met time-management in de ochtend. We wilden testen wat de beste manier zou zijn om het apparaat te laten communiceren naar de wakker wordende student. Dit om de orientatie van onze oplossing wat gerichter te maken en aangezien we ook geen totaaloplossing wilden bieden, maar tot het inzicht waren gekomen dat fijn wakker worden ook het tijdsmanagement in de ochtend beinvloedt. Ook hebben we stilgestaan bij de eventuele problemen waar de gebruiker tegen aan kon lopen. Triggers zouden genegeerd of niet geactiveerd kunnen worden als we die onstrategisch zouden plaatsen. 

Onze eerste voorspelling was dat een display het beste zou werken. We zouden hier zowel tijd op kunnen weergeven, als een weergave van de taak die op dat moment werd aanbevolen om uit te voeren. Dit was op dat moment nog niet volledig testbaar, gezien we nog niet genoeg kennis hadden om het display in zo’n korte tijd te programmeren.


Na het analyseren van de testgegevens, kwamen we tot de conclusie dat bepaalde zaken mee wogen waar we in eerste instantie geen rekening hadden gehouden. De persoonlijke voorkeuren van de student wogen mee, maar verrassend genoeg ook de gevolgen van het missen van de vertrek-deadline en haalbare alternatieve opties. Zo betekende het voor Annop dat als hij de verbinding miste, hij een half uur tot drie kwartier vertraging zou hebben. Kjell deed meer op zijn gemak en maakte rustig zijn meeste taken af, terwijl hij wist dat als hij zijn verbinding miste, de volgende 10 minuten later zou zijn. Hij zou nog steeds op tijd arriveren. We hebben tijdens het ontwerp van ons prototype niet gedacht dat dergelijke voorkennis van de studenten over vertrektijden, de effectiviteit van ons apparaat zou beïnvloeden op hoe zij nadachten. Omdat dit onze eerste test was, kwamen we dit nu pas te weten.

Een inzicht dat we uit de test kregen was dat studenten dusdanig in  gedrag van elkaar kunnen verschillen dat er een andere aanpak nodig is op maat, en dat voorkennis over alternatieven om op tijd te komen ook invloed heeft op het gedrag sochtends. Tevens hadden we nu een normale stopwatch en timer gebruikt en moest in een enkele oogopslag meer informatie duidelijk worden. Hier gingen we verder over na denken waardoor we het multicolor lampje gingen gebruiken in meerdere kleuren, door die te verbinden aan categorieen.


### Week 4 
> ### VACATIONEN


### Week 5

> ### VOOR WEEK 5 ZIJN ER VEEL INDIVIDUELE OPDRACHTEN, VANDAAR DE ALGEMENE REFLECTIE

In week 4 hebben wij een arduino prototype gemaakt. Zodra de arduino aan is, gaat er een timer lopen. Deze timer houd het aantal seconden en minuten bij. De timer stopt als de druksensor ingedrukt is. Het prototype werkt goed, maar de sensoren zijn niet 100% werkend en ons concept is een stuk uitgebreider (zie concept). Om ons prototype uit te breiden willen we de druksensor gebruiker als input, de timer als effect op de input en een fysieke feedback in bouwen. Voor de gebruiker (student) om te weten waar de timer over gaat, moet hij een legenda of indicatie hebben. Voor ons prototype willen we dit doen, door een rgb led te gebruiken. De rgb-led zal verschillende kleuren krijgen waardoor de gebruiker weet met welke categorie hij te maken heeft.

De categorieeën die wij bedacht hebben voor het prototype zijn:
* School
* Vrije tijd
* Sport
* Werk
* Verjaardagen

Elke categorie krijgt een eigen kleur voor de legenda. In de timer van week4, was de timer zelf  ook alleen te zien in de console, waarbij nu in het nieuwe prototype we groene leds hebben gebruikt ter indicatie. De nieuwe fysieke feedback op de timer, geeft de student structuur en een gevoel van tijd. Ook begint de timer nu pas te lopen als de druksensor (de snooze knop op de wekker) ingedrukt is. De timer begint te lopen en telt af. De groene ledjes gaan één voor één uit. Als de tijd echt om is, dan zal het rode ledje gaan knipperen.

Na enige tijd is de bedoeling dat de arduino dus weet (door verschillende sensoren), wat het ritme is van de student, welke taken hij doet. Als de tijd om is, om zelfs voordat de tijd om is, zal de arduino van taak/ categorie wisselen (wissel van rgb kleur + timer begint opnieuw). Als uitbreiding kan de arduino dus ook leren wat het rooster is en de reistijd van de student. Dmv de api van het OV en van het schoolrooster, kan hij de informatie ophalen en hierop inspelen. Het kan de perfecte structuur gaan creeëren voor de student.

![prototype #1](http://i.imgur.com/Fw8eFF7.jpg)
 
#####Glanceability
The goal here is lighten the cognitive load and support fast decision making. Unnecessary details are eliminated.
 
Het concept bevat een rgb lampje met categorieeën. De kleur komt overeen met een onderwerp. De student kan zelf deze link leggen, maar het is misschien makkelijk om het lampje naast een legenda te plaatsen. Zo hoeft de gebruiker niet meer na te denken en ziet hij meteen
 
#####Gesturability
Enchanted objects are meant to be handled and held. Physical interactions are incorporated into the object’s function.
 
Het prototype moet geactiveerd worden voor de timer om te kunnen starten. Op dit moment begint de timer automatisch, maar zonder input. Hoe weet de arduino dan of de student wakker is? Het is hierbij van belang dat de input dus de student zelf is. Hij moet de arduino timer activeren. Een simpele toepassing hiervan kan dus de snooze knop op een wekker zijn . De arduino weet later ook automatisch als de gebruiker aan een ander taak werkt, want het neemt tijd en bewustzijn van de student om telkens handmatig dit aan te geven. Dat zou ons concept belemmeren.
 
#####Affordability
Because they do not attempt to squeeze multi-functional capabilities into a small space, enchanted objects are affordable. They are mostly single purpose and do not need to be designed for hundreds of use cases.
 
Een concept om de arduino zo goedkoop mogelijk te houden is door gebruik te maken van de data van een mobiel van de gebruiker. De arduino staat thuis als een soort server, de data die hij verkrijgt wordt doorgestuurd via een mobiel. Deze neemt hij toch altijd mee, via gps en informatie overdrachten (download en upload) kan de arduino dingen afleiden.
 
#####Wearability
Enchanted objects allow technology to escape the prison of the “black slab.” We can carry, embed, and wear technology within and around us.
 
Bijna elk elektronisch apparaat houd data bij over het gebruik. Maar ook analoge data via sensoren is een manier om data te vergaren. Het is interessant om de combo te gebruiken. De sensoren houden data bij met temperatuur en het gevoel dat ze daarbij krijgen. Ze leren een gebruiker kennen. De digitale data, leert de gebruiker kennen op level van interesses en niveau van leren.
 
#####Indestructability
Because they are meant for every day use and many are tools, enchanted objects are not as fragile as our screens and delicate multi-function processor devices.
 
Het concept bied structuur, de student kan zijn verantwoordelijkheid verschuiven naar de LedTheWay. Het gevoel van structuur kan niet kapot en de student zal dit idee omarmen.
 
#####Usability
Since they are not screens, the interface can be far simpler. Many objects waiting to be enchanted are already in use in our lives. When enchanted with the right measure of technology, they will not need excessive explanation.
 
De gehele interactie heeft geen uitleg nodig. De snooze knop zorgt dat er een timer start. De student heeft zelf niet meer informatie nodig, alleen dat hij bewust is over zijn taken. Hij wil douchen en weet dus altijd hoe lang hij nog heeft. De arduino is dan ook uit te breiden met temperatuur sensor of luchtvochtigheid. Zelfs met een speaker die laat weten wanneer hij de douch uit moet of wanneer het tijdsvak voor de categorie over is.
 
#####Loveability
As we handle and bring enchanted objects into our lives, they will find a special place in our daily activities and personal narratives. They will be used and worn. The impersonal black slabs will make room for the next generation of super powers that infuse our daily routine.
 
Het is de bedoeling dat ons concept / product aanvaard wordt door onze doelgroep. (In dit geval de student). Kijkend naar de afgelopen jaren en de evolutie van de student, veranderen wij niet zo heel veel. De student heeft geen of weinig gevoel van verantwoordelijkheid en er mist een mate aan structuur. Deze inzichten zijn al jaren waar en we verwachten dat dat de komende jaren nog wel zo zal blijven.  Ons concept speelt in op het structuur en zal de student dus ook bewust laten maken, dat door structuur hij meer tijd heeft en rustiger kan zijn in zijn hoofd.

#####Paper prototype

Voor de expositie van ons concept en prototype is het belangrijk dat ons product er netjes uitziet. De inhoud is goed, maar hoe zit het met het uiterlijk. Kunnen wij het aantrekkelijk maken voor studenten. Hoe komen de lampjes het beste naar voren en hoe is de legenda het duidelijkst?

Om dit te testen leek het ons een slim plan om even snel een paper prototype te maken. Dit paper prototype is een behuizing van het door ons gemaakte prototype. De hierboven al genoemde veranderingen en inzichten zullen de basis zijn. De behuizing moet niet afleidend zijn en dus effen van kleur. Om de categorieën duidelijk weer te geven, is de legenda noodzakelijk. De legenda wordt als geheugensteun gebruikt en is dus geen prioriteit voor de gebruiker! Dit is belangrijk om mee te nemen, want dit betekent, dat deze niet hoeft op te vallen, maar wel aanwezig moet zijn. De timer zelf met de groene ledjes zal bovenaan te vinden zijn, onder elkaar. Het uiteindelijke paper prototype is hieronder te aanschouwen:

![paper prototype #1](http://i.imgur.com/AREEjV3.jpg)
![paper prototype #2](http://i.imgur.com/4Ql0rLn.jpg)

#### Week 6



##### Plan van aanpak.

Om het teamverslag systematisch aan te pakken hebben we de weken onder de teamleden verdeeld. 

* Week 1: Jordi
* Week 2: Glenn
* Week 3: Annop
* Week 5: Kjell
* Week 6: Jordi
* Week 7: Kjell

De opdrachten zijn gezamenlijk besproken en probeerde het (indien nodig) aan te vullen. 
Verder hebben we gekeken hoe we ons verder gingen voorbereiden op de eindexpositie. We hadden besloten om in het stadslab een behuizing te maken voor ons prototype. We hebben gekozen voor een acryl behuizing zodat de lampjes goed zichtbaar blijven. Daarnaast hebben we de LED lampjes opnieuw geprogrammeerd zodat het lijkt alsof er een ‘healthbar’ afloopt. We hopen hiermee de druk op de gebruiker meer uit te oefenen.

#####Wat ging er goed en wat kan beter?
Het verdelen van de taken was soepel verlopen. Er werden afspraken gemaakt om de opdrachten en bijbehorende reflecties af te ronden. Helaas konden we door omstandigheden geen unanieme deadline stellen, waardoor ieder zijn eigen deadline had aangegeven. Echter, werden ook deze deadlines niet door iedereen aangehouden. In het vervolg zou ik een samenwerkingsovereenkomst willen opstellen waarin staat aangegeven wat de gevolgen zijn indien de afspraken niet worden nagekomen. Hiermee creëer je de mogelijkheid om een deel van het probleem af te kaderen. Uiteindelijk heeft dit voor wat onenigheden veroorzaakt binnen het team, waardoor het vertrouwen in elkaar is afgenomen. Om dit project tot een goed einde te brengen hebben we besloten om de onenigheden op stil te zetten. 

#### Week 7

Week 7 is voor het hele team een drukke week geweest. Wij hadden ons ingeschreven voor de workshop 3d printen, omdat dit eventueel konden gebruiken om een case te maken voor ons prototype. Helaas was deze workshop redelijk laat gepland en hebben wij uiteindelijk geen case kunnen maken met 3d printen. 

#####De workshop

De workshop zelf is heel interessant geweest. Er werd duidelijk vertelt hoe het proces tot 3d printen tot stand moet komen. Na een leuk idee te hebben bedacht en deze te hebben nagemaakt in 3d via programmas als tinkercad en cura3D, kan je deze opslaan op een SD kaart. Er werd ook duidelijk verteld welke instellingen met handigste waren en wat elke optie voor resultaat had op het eindproduct. Wij hebben ook zelf snel een 3d object gemaakt, deze gingen wij vervolgens bespreken, met de grote vraag of het mogelijk was om te printen. Dit was een vraag die je normaal niet zou stellen. De draad die wordt omgesmolten in de 3d printer heeft dus limitaties en kan niet elke hoek of elk figuur zomaar printen. Vooraf moet een duidelijk gedetailleerd plan aanwezig zijn, voor een perfect resultaat.

![workshop #1](http://i.imgur.com/ioYydOC.jpg)

![workshop #2](http://i.imgur.com/rkJIQfq.jpg)

#####Aanpassingen prototype

Wij hebben deze week ook wat aanpassingen gedaan aan het prototype. De sensor die wij wilde gebruiken om de timer te starten werkte voorheen helaas niet. Voorheen begon de timer namelijk al te lopen, zodra de arduino het programma had ingeladen. Dit hebben wij kunnen veranderen , zodat de druksensor zorgt dat de timer begint. (Als simulatie dat de student zijn bed uitstapt). De timer stopt weer als het rode lampje begint te knipperen!

Wij hebben evenals week 6, de taken verdeeld om het verslag helemaal af te maken en te zorgen dat wij een mooi eindproduct hebben om te kunnen laten zien op de expo. Helaas, weer door omstandigheden en afspraken die niet worden nagekomen, hebben wij wat met deze planning moet schuiven. Het verdelen van de taken en het vertrouwen kunnen geven dat mensen iets afmaken, is een groot punt. Het is daarom voor het gehele team een leerproces geweest. Een verdrag met gevolgen is hier een goede oplossing voor en wij gaan hard ons best doen om een mooi eindproduct neer te zetten. 

#### Week 8

Wij hebben als team een aantal mensen gevraagd om het prototype te komen testen. Door de case en de legenda werd het meteen duidelijk dat het prototype een klok was. Ze wisten niet precies wat het nut was of hoe het werkte, dit moest dus uitgelegd worden. Dan was de volgende vraag: ‘Hoe gaat hij aan?’. Wij hadden op de arduino de druksensor verstopt aan de zijkant en dit was dus niet helemaal duidelijk. 

Er kwamen een aantal punten naar voren die heel interessant zijn om mee te nemen voor de toekomst stappen: Ze gaven aan dat er meer feedback moest komen. Ze reageren sneller op geluid dan op kleine lichtjes. Heel erge reactie op geluid, niet alleen op visuals. Kijk hoe je geluid kan integreren. 
feedback 2. De huidige categorieen zijn niet duidelijk, als ik geen vrije tijd heb, hoe voeg ik deze dan zelf toe?

Michiel vertelde ons goed na te denken over de eventuele toekomstige stap van ons concept.
Onze toekomststappen zouden het volgende zijn:
* Het mobiel maken van de arduino. 
* Invoegen van sources (gedetailleerde categorieeën & toepassen van api’s) en welke data willen we gebruiken. Concreet maken. 
* Welke sensoren willen we gebruiken voor elke categorie
* hoe gaan we dit invoeren bij de arduino.

