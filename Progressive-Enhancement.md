# Progressive Enhancement

Progressive Enhancement is een ontwerpfilosofie die een basislijn van essentiële inhoud en functionaliteit biedt aan zoveel mogelijk gebruikers, 
terwijl het alleen de best mogelijke ervaring biedt aan gebruikers die de modernste browsers gebruiken die alle vereiste code kunnen uitvoeren.

Functiondetection wordt over het algemeen gebruikt om te bepalen of browsers modernere functionaliteit aankunnen, terwijl polyfills vaak worden gebruikt om ontbrekende functies toe te voegen met JavaScript. Polyfills is een service die een verzoek voor een set browserfuncties accepteert en alleen de polyfills retourneert die de aanvragende browser nodig heeft.

Speciale aandacht moet worden besteed aan toegankelijkheid. Waar mogelijk moeten aanvaardbare alternatieven worden geboden.

Progressive Enhancement(PE) is het principe van beginnen met een rotsvaste basis. Deze basis moet kunnen werken zonder de dingen die de website mooi maken. Vervolgens kan je verbeteringen toevoegen als je weet dat bepaalde bezoekende user-agents de verbeterde ervaring aankunnen. Graceful Degradation(GD) is hieraan gerelateerd, maar is niet hetzelfde en wordt vaak gezien als de tegenovergestelde richting van Progressive Enhancement. In werkelijkheid zijn beide benaderingen goed en kunnen ze elkaar vaak aanvullen. PE wordt als een betere methode beschouwd dan GD, omdat PE de neiging heeft om een ​​groter aantal potentiële problemen aangeeft.

## Webfonts
een voorbeeld van Progressive Enhancement is webfonts. Webfonts zijn een goede manier om je website op te fleuren, maar wanneer de gebruiker zich op een traag netwerk met een zware site bevindt, verslechtert de webfont de gebruikerservaring. Zelfs in deze situatie moet het systeemfont worden gebruikt als terugval om inhoud weer te geven en kan het worden gewijzigd in een webfont wanneer deze kan worden ingeladen. Inhoud van een pagina weergeven is beter dan wachten op webfonts of helemaal geen pagina krijgen.

## Mijn feature

Binnen mijn feature is Progressive Enhancement vrij lastig in te brengen. Dit komt omdat een groot deel van mijn feature ook uit mijn backend topic komt waarbij ik socket.io geimplementeerd heb. Socket.io werkt op zowel de server side als de client side. Aangezien Progressive Enhancement alleen de basis toestaat, werkt de client side code van socket.io niet. 

Het andere deel van mijn feature is een set aan icebreaker vragen. Deze vragen worden random uit de database gehaald via de server side. Dit zal dus niet falen als we kijken naar progressive enhancement. Echter om de vraag te kunnen beantwoorden heb ik wel client side Javascript nodig om een vlak te plaatsen en weg te halen (met het veranderen van classes met een eventlistener op een klik van een knop). Dit kan voorkomen worden door alles al af te beelden. Echter ziet dit er dan niet goed uit en kan de gebruiker dus antwoorden op een vraag die niet gekozen is.

Mede als oplossing voor dit probleem het ik een pagina gemaakt waar vragen aan de icebreaker lijst toegevoegd kan worden. Dit werkt qua javascript alleen op de server side waardoor dit geen problemen geeft met de Progressive Enhancement.

## Bronvermelding:

Progressive Enhancement: What It Is, And How To Use It? (2009, 22 april). Smashing Magazine. [https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/](https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/)

Progressive Enhancement - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2020, 15 september). MDN. [https://developer.mozilla.org/en-US/Docs/Glossary/Progressive_Enhancement](https://developer.mozilla.org/en-US/Docs/Glossary/Progressive_Enhancement)

freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/