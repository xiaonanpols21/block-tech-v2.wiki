# Process

## Week 1

Met Project ben ik gaan nadenken over wat voor applicatie ik wil gaan maken en heb onderzoek gedaan en scenario’s uitgeschreven voor mijn applicatie.

Back-end vak was nieuw voor mij. Heb geleerd wat je allemaal kan doen met de Terminol. Met de getting started slides had ik al Git en npm gedownload. Ook had ik al een MongoDB account gemaakt. 

Ik heb geleerd bij front-end wat een progressive enhancement is en ben gaan denken over een progressive enhancement voor mijn applicatie. Ik dacht aan een slider door de designs die ik had gemaakt voor project. 

## Week 2

De les van project viel uit waardoor ik in week 1 al begonnen was aan mijn designs. Ik heb voor project de artikelen gelezen over hoe je netjes een Markdown maakt en heb een cheatsheet van VSC. Ik was begonnen aan het maken van de HTML en CSS. 

Met back-end heb ik geleerd over routing en templating. Deze week lesstof vond ik heel interessant om ook later te gebruiken. Dan hoef je niet steeds een header en footer opnieuw te schrijven en steeds bij te werken voor elke pagina. Dat lijkt mij super chill. 

In deze week kreeg ik feedback van Danny op mijn design. Ik had termen geleerd als scope. Het uitvoeren van een functie kan je ook voor het declareren. Voor de server.js zou ik dat voor sommige doen maar in het meest geval niet voor de front-end omdat ik dat lelijk vind staan. Het geleerd wat API’s zijn. Had altijd dat woord gehoord maar nooit begrepen wat het nou was. 

## Week 3

Met project heb ik geleerd om je codering style te verbeteren met plugins. Zo heb ik nu een thema voor VSC gedownload. Van standaardkleuren is het nu roze en paars. Maar wanneer er iets een kleurtje zou moeten worden is bij mij soms dat het woord wit blijft. Dan denk ik soms: Heb ik het wel goed gedaan? Linting voor JS heb ik gedownload. Lijkt me heel handig. Maar die guy in die video vond ik echt irritant. 

Met back-end gaf Danny een demo van hoe je data kan posten op de server. Ik wil deze techniek gebruiken voor het toevoegen van je kdrama in je lijst. Ik liet mijn Mongo connecten door een student assistente. Hij checkte of ik het goed had gedaan. Maar hij zei dat ik Mongoos moest gebruiken. Dus ik deed dan en dacht dat ik het had gefixt. 

Met front-end ging ik TMDB Api gebruiken om data te halen van de kdrama’s. Zat eerst te strugglen van welke Api ik daarvoor zou moeten gebruiken. Maar het is toch gelukt met TMDB. Maar het was op de front-end gedaan en via student assistente deed ik het via de back-end maar toen moest het weer terug gezet worden naar de front-end. Ook kwam ik te horen dat ik mijn concept kleiner moest maken voor het project. Verder leerde ik over async await, promise en fetch. 

## Week 4

Deze week gingen we bij project ervoor zorgen dat de applicatie live werd gezet. Dat deed ik via Heroku. Het connecten van Heroku met Github was nog een ding maar uiteindelijk was het gefixt. 

Sonja liet een tutorial zien van hoe je connect met MongoDB. Mongoos werd er af geraden. Ik had dus toen nog een discussie met student assistente. Maar doe de manier zoals de tutorial van Sonja. Denk je dat je ver op weg bent, wordt er voorstellen gedaan en dan heb je het gevoel dat je weer bij 0% bent. 

Ik ging met Danny praten over de Api en progressive enhancement en moet dingen anders doen dan die ik al deed. Ik zal de punten meenemen en verbeteren. Wel grappig dat bij de afgelopen paar front-end lessen gepraat wordt over het leven. Vond het wel interessante info allemaal. 

## Week 5

Bij project werd er gekeken naar het beoordelingsformulier voor de A1 en kregen we feedback op ons project.

Sonja hielp mij met het toevoegen van kdrama’s aan je lijstje. Dat was gelukt. Toen was het volgende om het hartje roze te maken als je erop had geklikt. Dat lukte niet. 

Ik ging met het hartjes probleem naar Danny. Die kwam er niet uit. Maar het probleem was opgelost toen ik het vroeg aan mijn stagebegeleider. Hij had vroeger ook CMD gedaan. 

IPV

``` js

 <% if(user.mylist.includes((kdrama._id))) {%>

```

Dit

``` js

 <% if(user.mylist.includes(String(kdrama._id))) {%>

```