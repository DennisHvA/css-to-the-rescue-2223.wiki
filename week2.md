# Voortgang
<img width="348" alt="Scherm­afbeelding 2023-02-16 om 20 43 29" src="https://user-images.githubusercontent.com/94405795/219470568-1f4c43dd-ae25-4b31-acc1-46e5f601b541.png"></br>
## Laat je voortgang zien ('praatje met plaatjes').
Deze week ben ik begonnen met het coderen van mijn concept. Ik heb referentie materiaal gezocht en ik heb een schets gemaakt. Ik ben begonnen in de HTML door alvast wat elementen en comments neer te zetten zodat ik niet later al mijn selectoren hoef je veranderen. Mijn plan was om de controller in 3 delen op te delen, links, rechts en midden. Ik dacht dat als ik eerst met de linkerkant zou beginnen, dan kan ik deze later kopiëren voor de rechterkant en dan spiegelen. 

## Wat ging er soepel en wat was lastig.
In het begin moest ik nog erg wennen hoe je ook al weer in CSS iets kan maken en hoe je alle selectoren moest gebruiken. Vooral de eerste dag moest ik weer even wennen, de tweede dag ging daar in tegen wel erg goed. Wat ik vooral lastig vond waren de arrow buttons. Ik ben erg veel bezig geweest met hoe ik schaduwen kan gebruiken en wat wel/niet kan. Dit was erg lastig, maar nu snap ik redelijk wat kan. Het handvat, trigger, joystick en het in elkaar zetten van alle componenten gingen erg makkelijk.

## Welke experimenten heb je gedaan die die 'mislukt' zijn.
<img width="86" alt="Scherm­afbeelding 2023-02-16 om 21 01 14" src="https://user-images.githubusercontent.com/94405795/219476396-5712ebbc-a47d-4c7f-8a55-c99f1e4b2989.png"></br>
Met de schaduwen maken is erg veel mislukt. Zoals op de bovenstaande afbeelding te zien wilde ik een schaduw hebben op een vrij lastige vorm, en ook nog als de button :active is. Op de bovenstaande afbeelding is te zien dat ik bezig was met een box shadow op de knop. Het element is een vierkante div met after gebruik als driehoek die ik er tegenaan plak. 

Op de een of andere manier was het onmogelijk om een box shadow op een driehoek te zetten. Na veel prutsen met door bijvoorbeeld de after door een nieuwe div te vervangen werkte dit ook niet. Ik heb dit uiteindelijk opgelost door naast een after ook een before te maken, die zwart de maken en een drop shadow op te zetten. Een drop shadow op de after zetten kon wel, maar dit was veels te ligt. 

Waar ik ook mee bezig was met inset. Naast een schaduw wilde ik ook highlights om het wat meer 3d te maken. Hier was het ongeveer hetzelfde verhaal. Op de div lukte het, maar op de after niet. Ik heb al een tijd moeten zoeken hoe je dit moest doen, want dit had ik nog nooit gedaan. Toen kwam ik erachter dat je dit kan doen door inset te gebruiken op een box shadow. Maar weer zoals net, een box-shadow kan niet op een driehoek. Ik heb niets anders gevonden dan een drop shadow gebruiken en deze naar beneden te laten gaan.

## Heb je nieuwe inzichten hoe je de kracht CSS kunt benutten (of juist niet).
<img width="359" alt="Scherm­afbeelding 2023-02-16 om 20 56 41" src="https://user-images.githubusercontent.com/94405795/219476480-f1939816-3f79-43c8-8954-1fe0087f7fec.png">
Gebruik maken van een clip-path voor vormen. De handvaten van de controller zijn erg lastig om te maken dus heb ik in Illustrator een vorm gemaakt en deze als clip path ingeladen om te stylen. Ook ben ik erachter gekomen dat je in Chrome in de inspector met de rechtermuisknop de selector van een HTML element kan kopiëren. Dit is heel handig als je zoals mij erg diep met selectoren gaat beginnen en de weg kwijt bent.

## Neem wijzigingen aan je 1e plan op.
Voor de joystick mag ik geen JavaScript gebruiken, dus ik ga deze waarschijnlijk zoals hij nu is laten en geen gebruik maken van een slider. Ook denk ik dat ik de triggers en dingen aan de bovenkant niet interactief ga maken. Naar al deze dingen kijk ik als ik eventueel tijd over heb

## Waar liggen je (nieuwe) uitdagingen voor komende week.
Aankomende ga ik beginnen met de andere kant van de controller. Ik ga beginnen met de knoppen voor het driehoekje, rondje, kruisje en vierkantje. Daarna hoop ik de kant die ik gemaakt heb ook voor rechterkant te gebruiken en hoop ik een eind te komen aan het middenstuk of zelfs de controller af te krijgen. 

