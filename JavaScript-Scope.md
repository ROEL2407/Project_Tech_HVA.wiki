# JavaScript Scope

De JavaScript scope bepaalt de toegankelijkheid (zichtbaarheid) van variabelen. dit wordt gedaan in 2 varianten:

* Lokale scope
* Globale scope

## Lokale scope

De variabelen die binnen een JavaScript-functie zijn gedeclareerd, noemen we lokale scope. Deze variabelen zijn alleen toegankelijk vanuit de functie zelf. Omdat lokale variabelen alleen binnen hun functies worden herkend, kunnen variabelen met dezelfde naam in verschillende functies worden gebruikt. Echter kan dit wel weer voor verwarring zorgen voor jezelf of een collega aangezien je meerdere variabelen krijgt met dezelfde naam, waardoor als er iets fout gaat, de fout in verschillende variabelen kan zitten. Lokale variabelen worden gemaakt wanneer een functie start en worden verwijderd wanneer de functie is voltooid.

**Voorbeeld:**

```JavaScript  
function myFunction() {  
var aantal = 10;  
}
```

Var aantal is dus in de functie myFunction een lokale variabel.

## Globale scope

Een variabel die buiten een functie wordt gedeclareerd, noemen we globale scope. Het bereik van een globale variabel is, zoals de naam al zegt, globaal. Dit betekent dat alle scripts en functies van de webpagina toegang hebben tot deze variabel als deze aangeroepen wordt.

**Voorbeeld:**

```JavaScript 
var naam = "Sjaakie";
function MyFunction() {  
var aantal = 10;  
}
```

Var naam is dus hier een globale variabel omdat deze niet in de fuctie myFunction staat.

**Bronvermelding:**<br />
JavaScript Scope. (z.d.). https://www.w3schools.com/js/js_scope.asp. Geraadpleegd op 3 maart 2021, van [https://www.w3schools.com/js/js_scope.asp](https://www.w3schools.com/js/js_scope.asp)