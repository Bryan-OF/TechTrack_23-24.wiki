## Maandag 6 Nov: Waarom D3
Met de start van week 3 zijn we op het middenpunt van onze project en zijn we begonnen met hoe we te werk gaat met D3.  

D3.js is een JavaScript-bibliotheek voor het manipuleren van op gegevens gebaseerde Data. D3 maakt het mogelijk om gegevens tot leven te brengen met HTML, SVG en CSS.

### D3 Bar Chart + text labels
[![D3 Bar Chart + text labels](https://github.com/Bryan-OF/TechTrack_23-24/assets/112858653/b4bf30c6-b77b-48ce-9526-cdb3e5ab652c)](https://codepen.io/bryan-of/pen/KKJWyYX)

Hierbij de uitgewerkte versie van het D3 staafdiagram met tekstlabels. Eerder lukte het me niet om de grafiek werkend te krijgen, dus heb ik de uitgewerkte versie uit de les gebruikt om verder te oefenen.

### Er zijn twee soorten waarden:
- Continue waarden: Dit is als iets meten met een liniaal. De waarde kan elk getal zijn tussen 0 en 100 zijn.

- Discrete waarden: Dit is hetzelfde als iets sorteren in verschillende bakken of mappen. Een waarde zit in de ene of de andere rij. Je waarden kunnen bijvoorbeeld dagen van de week zijn en geen halve dagen.

Tijdens de les werd ons uitgelegd over 3 verschillende types van scale van D3 en hoe en wanneer ze gebruik kunnen worden.

![Continuous -_ Continuous](https://github.com/Bryan-OF/TechTrack_23-24/assets/112858653/08a2ce9f-4640-4115-86b9-a3f534c4a4f8)
- Continuous -> Continuous
Dit type schaal zet een doorlopende getallenreeks om in een andere doorlopende rij. Deze schaal wordt vaak gebruikt in situaties waarin de gegevens en de visuele weergave vloeiend zijn en geen vaste stappen bevatten.

![Continuous -_ Discrete](https://github.com/Bryan-OF/TechTrack_23-24/assets/112858653/0ad3c2d4-79f7-41d8-bc4b-7d09c027eeda)
- Continuous -> Discrete
Deze schaal neemt een doorlopende rij getallen en verdeelt ze in verschillende, afzonderlijke categorieën. 

![Discrete -_ Discrete](https://github.com/Bryan-OF/TechTrack_23-24/assets/112858653/5395d479-3432-4de9-9325-6f47525c1ffb)
- Discrete -> Discrete
Bij dit type schaal heb je een beperkte rij gegevens die je toewijst aan een andere rij specifieke outputwaarden.

## Woensdag 8 Nov: Scale in D3
Vandaag hebben we geleerd over Axes en Ticks. Met Axes en Ticks kun je de schaal en categorieën van je gegevens in een staafdiagram duidelijk aangeven. Ze helpen bij het lezen en interpreteren van de gegevens door markeringen en waarden langs de assen weer te geven.

![succesful grafiek](https://github.com/Bryan-OF/TechTrack_23-24/assets/112858653/7eda9a7c-b6c4-4803-9cfc-744f31c4e619)

Deze grafiek is heb ik van de pagina [horizontale staafdiagram in d3.js](https://d3-graph-gallery.com/graph/barplot_horizontal.html), die ik nu aan het testen ben. Later zal ik hem aanpassen aan de gegevens die ik wil laten zien.

## Project Voortgang W3

Deze week heb ik me vooral gericht op het toevoegen van grafieken aan mijn componenten. Zoals eerder vermeld in week 3, is het me gelukt om de 'Horizontal Bar Chart' te implementeren in D3.js. Daarnaast heb ik ook een 'Most Basic Line Chart' toegevoegd. Mijn doel is om hier een historische grafiek van te maken zodra ik geschikte API's heb gevonden.

![Concept 2](https://github.com/Bryan-OF/TechTrack_23-24/assets/112858653/ed84e461-f349-4bbf-a28a-426af29b6b9e)

Ik ben van plan om API's te vinden die gebruikt kunnen worden voor Linechart, met als doel het maken van een historische lijngrafiek voor mijn project. Daarnaast wil ik een zoekfunctie maken die deze grafiek per game kan oproepen en zo deze twee grafieken kan weergeven zoals in het voorbeeld is te zien.