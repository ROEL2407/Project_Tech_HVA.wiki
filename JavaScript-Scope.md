# JavaScript Scope

De JavaScript scope bepaalt de toegankelijkheid (zichtbaarheid) van variabelen. dit wordt gedaan in 2 varianten:

* Locale scope
* Globale scope

## Locale scope

De variabelen die binnen een JavaScript-functie zijn gedeclareerd, noemen we locale scope. Deze variabelen zijn alleen toegankelijk vanuit de functie zelf. Omdat lokale variabelen alleen binnen hun functies worden herkend, kunnen variabelen met dezelfde naam in verschillende functies worden gebruikt. Echter kan dit wel weer voor verwarring zorgen voor jezelf of een collega aangezien je meerdere variabelen krijgt met dezelfde naam, waardoor als er iets fout gaat, de fout in verschillende variabelen kan zitten. Lokale variabelen worden gemaakt wanneer een functie start en worden verwijderd wanneer de functie is voltooid.

**Voorbeeld:**<br />
`function MyFunction() {

var aantal = 10;

}`