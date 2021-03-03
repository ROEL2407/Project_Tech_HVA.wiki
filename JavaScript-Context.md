# JavaScript Context

Context is gerelateerd aan objecten en verwijst naar het object waartoe een functie behoort. Als je het keyword “this” gebruikt, verwijst het naar het object waartoe de functie behoort.

```JavaScript
// voorbeeld van MDN
const test = {
  prop: 42,
  func: function() {
    return this.prop;
  },
};

console.log(test.func());
// expected output: 42
```
In de functie wordt this.prop afgebeeld in de console door de return statement en de console.log. prop (de variabel in de constant test) kan worden aangeroepen door this.prop omdat prop in test staat. this vervangt als keyword, de variabel/constant.


Als je binnen een functie zegt: "this.naam", verwijst je naar de eigenschap "naam", die hoort bij het object waartoe die functie behoort. Als het object "foo" een methode heeft die "bar" wordt genoemd, verwijst het JavaScript-trefwoord "this" in "bar" naar "foo". Het is belangrijk om in gedachten te houden dat u door gebruik te maken van de JavaScript-methode call () of apply () de context kan wijzigen waarin een functie wordt uitgevoerd. Dit verandert op zijn beurt de betekenis van "dit" binnen die functie wanneer deze wordt uitgevoerd.


**Bronvermelding:**<br />
*  What is the difference between scope and context in JavaScript. (2021, 10 februari). Kevin Chisholm - Blog. [https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/](https://blog.kevinchisholm.com/javascript/difference-between-scope-and-context/)
*  this - JavaScript | MDN. (2021, 19 februari). MDN. [https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)