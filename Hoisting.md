# Hoisting

Hoisting is het standaardgedrag van JavaScript om declaraties naar boven te verplaatsen binnen de file.
In JavaScript kan een var worden aangemaakt nadat deze is gebruikt. Met andere woorden; een variabele kan worden gebruikt voordat deze is aangemaakt.

```JavaScript
prijs = 5.00; 
console.log(prijs); // uitkomst van deze console.log is 5.00
var prijs;
```

Variabelen gedefinieerd met let en const worden naar de bovenkant van het blok gezet, maar worden niet geïnitialiseerd. Wat ik hiermee bedoel is dat een stuk code wel weet dat er een variabel met een bepaalde value is, maar deze pas mag gebruiken als deze gedeclareerd is.

Als een let variabel gebruikt wordt voordat deze wordt gedeclareerd, heeft als uitkomst een error, ReferenceError. De variabel bevindt zich dan in een "tijdelijke dode zone" vanaf het begin van de file totdat deze wordt gedeclareerd:

**Let:**
```JavaScript
prijs = 5.00; 
console.log(prijs); // uitkomst van deze console.log is een referenceError
let prijs;
```
Als je een const gebruikt voordat je deze gedeclareerd wordt, geeft deze een syntaxError. Waardoor de code en de gehele pagina niet uitgevoerd zal worden.

**Const:**
```JavaScript
prijs = 5.00; 
console.log(prijs); // uitkomst van deze console.log is een syntaxError
const prijs;
```