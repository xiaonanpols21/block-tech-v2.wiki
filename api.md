# API's

## What web API's did you find that could be implemented in your project?

Ik heb de volgende web API’s onderzocht:

- [Geolocation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_APIhttps://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API/Using_the_Geolocation_API#examples)
- [Page visibility](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
- [Coockie](https://developer.mozilla.org/en-US/docs/Glossary/Cookie)
- [Storage](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API)
- [Screen wake lock](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API)
- [CSS paint](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Painting_API)
- [File system access](https://developer.mozilla.org/en-US/docs/Web/API/File_System_Access_API)
- [Drag en drop](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API)
- [Performance timeline](https://developer.mozilla.org/en-US/docs/Web/API/Performance_Timeline)
- [Permission](https://developer.mozilla.org/en-US/docs/Web/API/Permissions_API)
- [Picture in picture](https://developer.mozilla.org/en-US/docs/Web/API/Picture-in-Picture_API)
- [Screen capture](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Capture_API)
- [Screen orientation](https://developer.mozilla.org/en-US/docs/Web/API/ScreenOrientation)
- [Web animation](https://developer.mozilla.org/en-US/docs/Web/API/Web_Animations_API)
- [Web midi](https://developer.mozilla.org/en-US/docs/Web/API/Web_MIDI_API)
- [Window control overlay](https://developer.mozilla.org/en-US/docs/Web/API/Window_Controls_Overlay_API)
- [Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

Ik ging het hele lijstje af van MDN en heb deze toegevoegd omdat ik ze interessant vond om nog in de toekomst wellicht te gebruiken. 

- [Geolocation](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_APIhttps://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API/Using_the_Geolocation_API#examples)
- [Page visibility](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
- [Coockie](https://developer.mozilla.org/en-US/docs/Glossary/Cookie)

Ik kies voor de bovenstaande API’s.

Geolocatie voor de user zijn locatie om te gebruiken in de form.

Page visibility om slider niet automatisch te laten sliden als user op andere pagina is en om user terug te lokken naar de pagina. 

Coockies zodat gebruikers keuze gebruikt kunnen worden voor dergelijke maar ik weet nog niet zeker.

## What third party API's did you find that could be implemented in your project? Why did you choose your specific API? Based on documentation? Based on ease of use?

Ik heb de volgende third party API’s onderzocht:

- [Open movie database](http://www.omdbapi.com/)
- [IMDB](https://imdb-api.com)
- [TV maze](https://www.tvmaze.com/api)
- [TMDB](https://www.themoviedb.org/documentation/api)

Ik heb een API nodig voor het tonen van de K-dramas. 

## Did the API hav exactly the data you were looking for or did you need to combine multiple API calls?

De API had gelukkig de perfecte data waar ik naar op zoek was. Ik was bang om het niet te kunnen vinden door de andere API’s omdat mijn onderwerp weer zo specifiek moest zijn. Maar gelukkig heb ik het kunnen vinden. 

## How does the web API work?

Web API’s zitten tussen applicatie en de server. De client start een API aanroep. Dan weet de applicatie dat hij iets moet doen. Dat doet hij met een API. Het aanroepen van een API is een request. 

Geolocation: De gebruiker komt op de site en er komt een pop-up of de API de locatie mag weten van de gebruiker. Gebruikt hoeft alleen maar ja of nee te klikken. 

Page visibility: De API weet wanneer de gebruiker op de pagina is of niet. Als de gebruiker dat niet is, zal de titel van de pagina veranderen. 

## If you are using a third-party API how does it work? Do you need extensive authentication to interact with it?

Voor de API heb je een API Key nodig. Die is makkelijk en goed te gebruiken. 

Om de URL op te vragen kan je gebruik maken van de volgende code: 

```js

const API_KEY = 'api_key=1234';
const BASE_URL = 'https://api.themoviedb.org/3';
const API_URL = BASE_URL + '/discover/tv?'+API_KEY + '&language=en-US&sort_by=popularity.desc&page=1&primary_release_year=2020&with_original_language=hi|ko|';
const IMG_URL = 'https://image.tmdb.org/t/p/w500';
const searchURL = BASE_URL + '/search/tv?'+API_KEY;

```

Door het begrijpen hoe TMDB werkt heb ik 2 You-Tube video’s gekeken. [Steve Griffith](https://www.youtube.com/watch?v=bpHtxx_wmqw&list=PLXyo-7ps7RUG9an-ko_ktfMDWSaTwlYQD&index=5&t=5s&ab_channel=SteveGriffith-Prof3ssorSt3v3) en [Asish George Tech](https://www.youtube.com/watch?v=9Bvt6BFf6_U&list=PLXyo-7ps7RUG9an-ko_ktfMDWSaTwlYQD&index=6&t=234s&ab_channel=AsishGeorgeTech). Door Asiash George zijn video heb ik kunnen zien dat wat ik wil kan met TMDB waardoor ik het volgende heb kunnen maken: 

![TMDB tutorial](https://github.com/xiaonanpols21/block-tech-v2/blob/main/public/img-wiki/tmdb-api.png)

# Bronnen

1. https://developer.mozilla.org/en-US/docs/Web/API

