# Closure


Een closure is de combinatie van een functie die is gebundeld (enclosed) met verwijzingen naar de omringende toestand (de lexical environment). Met andere woorden, een closure geeft u toegang tot een scope van een outer functie vanuit een inner functie. In JavaScript worden closures gemaakt elke keer dat een functie wordt gemaakt, tijdens het maken van een functie.
```JavaScript
function makeFunc() {
  var name = 'Mozilla';
  function displayName() {
    alert(name);
  }
  return displayName;
}

var myFunc = makeFunc();
myFunc();
```

init() maakt een lokale variabel aan met de naam name en een functie met de naam displayName(). De displayName() functie is een innerlijke functie die is gedefinieerd binnen init () en is alleen beschikbaar binnen de body van de init() functie. De displayName() inner functie wordt geretourneerd van de outer functie voordat deze wordt uitgevoerd.

Op het eerste gezicht lijkt het misschien niet intuïtief dat deze code nog steeds werkt. In sommige programmeertalen bestaan ​​de lokale variabelen binnen een functie alleen voor de duur van de uitvoering van die functie. Zodra makeFunc() klaar is met uitvoeren, zou je kunnen verwachten dat de naamvariabele niet langer toegankelijk is. Omdat de code echter nog steeds werkt zoals verwacht, is dit uiteraard niet het geval in JavaScript.


Bronvermelding:

Closures - JavaScript | MDN. (2021, 19 februari). MDN. [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)