# Deployment

Voor de deployment van mijn feature ga ik gebruik maken van ... .

Ik heb gekeken naar Vercel, zover ik begrepen had kon deze ook backend code draaien maar later kwam ik erachter dat dit niet zo was waardoor het gebruik van Vercel niet mogelijk meer was.

Daarna ben ik gaan kijken naar Heroku, op het eerste gezicht zag dit er makkelijk uit. Je maakt een account aan waarna je een app aan kan maken. In deze app kan je een connectie naar Github maken. Ik dacht vervolgens dat dit het was maar schijn bedriegt. Toen ik de app opende, liet die het volgende zien:

![Melding op de pagina van mijn heroku app](https://github.com/ROEL2407/Project_Tech_HVA/blob/master/images/heroku1.PNG)

Vervolgens ben ik gaan kijken hoe de connectie met de CLI werkt. Een medestudent vertelde mij dat ze het zo had gedaan maar ik kwam, met de hulp van haar, hier alsnog niet echt uit. Ik liep vast op het feit dat in de Ubuntu en de VS Code Shells ik niet kon inloggen, vervolgens heb ik de Windows powerShell erbij gepakt waar ik wel kon inloggen. Hier zou een map aangemaakt moeten worden waar ik mijn feature in kon klonen. Deze map bestond daar helemaal niet. Wat mij uiteindelijk duidelijk werd was dat deze map zelf aangemaakt moest worden. De student waar ik hierover overleg mee had, heeft een mac dus het ging net allemaal wat anders bij mijn windows pc. 

Uiteindelijk werd het duidelijk voor mij dat via de terminal niet ging werken. Ik kon via de opdrachtprompt niet gemakkelijk bij mijn files komen:

![een error die ik te zien kreeg binnen mijn opdrachtenprompt](https://github.com/ROEL2407/Project_Tech_HVA/blob/master/images/tempsnip.png)

Hierna heb ik online naar een artikel gezocht die mij kon helpen Heroku te runnen via Github. Ik kwam op [dit artikel](https://www.freecodecamp.org/news/how-to-deploy-a-nodejs-app-to-heroku-from-github-without-installing-heroku-on-your-machine-433bec770efe/#:~:text=Open%20Deploy%20tab%20and%20scroll,to%20access%20your%20GitHub%20account.) uit.

Met behulp van dit artikel heb ik een paar kleine aanpassingen binnen mijn feature moeten doen zodat deze op Heroku kon draaien. Zo heb ik bijvoorbeeld de database gegevens meegegeven via een optie in de settings.

Uiteindelijk draait mijn applicatie online op de volgende link: [https://projecttechfeature.herokuapp.com/](https://projecttechfeature.herokuapp.com/)