# Client-side Component

## What client-side JavaScript are you using? Explain your code.

### Detail.js

```js

// Code komt ook bij mylist.js en profile.js
// Data aanvragen
const api_key = 'api_key=c9c582007e770d9564a6499f6e364a2a';
const base_url = 'https://api.themoviedb.org/3';
const api_url = base_url + '/discover/tv?'+ api_key + '&language=en-US&sort_by=popularity.desc&page=1&primary_release_year=2020&with_original_language=hi|ko|';
const api_url2 = base_url + '/discover/tv?'+ api_key + '&language=en-US&sort_by=popularity.desc&page=2&primary_release_year=2020&with_original_language=hi|ko|';
const img_url = 'https://image.tmdb.org/t/p/w500';

```

Ik gebruik een Api om kdrama covers op te halen. Api key wordt hier nu bloot getoond in de js file. Eerst dacht ik het om het in een .env file te doen omdat een Api key een soort wachtwoord is. Toen ging ik het met een student assistente regelen en had zij Robbert gevraagd. Maar van Danny moest ik het op de front-end houden. 

Om de URL van de Api te halen heb je verschillende dingen nodig. Base_url is het begin van de url. Api_url zal de url omschrijven die wordt opgehaald. Daarin staat discover/tv omdat het series zijn en geen films. Het laatste stuk is om te filteren op populariteit, haalt de eerste pagina af van de series. 20 series worden getoond op 1 pagina. Je kan niet de limit rate veranderen. Als laatste wordt nog de taal van de series geselecteerd. Ko staat voor Korea. 

Voor img_url heb je als eerste een basic url nodig en dan een poster_path van de individuele posters. Dat komt later. 

```js

// Code komt ook bij mylist.js
// API fetchen met Promise
function getKdrama(url) {
  fetch(url)
    .then((response) => response.json())
    .then((data) => {
      console.log(data.results);
      showImg(data.results);
    });
}
getKdrama(api_url);
getKdrama(api_url2);

```

Om de url op te halen van de kdramas wordt er een function aangemaakt. Het wordt gedaan met Fetch en Promise. De url wordt opgehaald en verandert in een json file. Dan console log ik dat om te kijken of ik het goed heb gedaan. Dit doe ik voor page1 en page2. Dit is omdat de kdrama’s steeds worden upgedate van de Api. Maar de kdrama’s in mijn database niet. Happiness kdrama staat bijvoorbeeld op plek 20 van page 1. Dan kan die kdrama een dag later op plek 1 komen te staan van page 2. Als dat zo is en ik haal alleen page 1 op, krijg ik niet de cover van de kdrama. Dus hopen dat hij ook nog op page 2 blijft staan met de beoordeling. Anders is er een Progressive enhancement. 

```js

function showImg(data, selector) {
  data.forEach(poster => {
    const { poster_path, name } = poster
    const imgEl = document.querySelectorAll(selector)
    imgEl.forEach(img => {
      if(img.alt === name) {}
        img.src = img_url + poster_path
    })
  })
}
showImg(getKdrama, '.detail-img')

```

### Mylist.js

```js

// Deze code komt ook voor bij profile.js
// Covers showen in de HTML
function showImg(data) {
  data.forEach((poster, index) => {
    const { poster_path, name } = poster;
    const imgEl = document.querySelectorAll("article img");

    imgEl.forEach(img => {
      if(img.alt === name) {
        //console.log(img.alt);
        img.src = img_url + poster_path
      };
    });
  });
};

```

Om de images te showen is er een functie. Data is van de Api en dat gaat in een foreach. In de imgEl worden alle img tags geselecteerd. Dan gaan de imgEl in een foreach voor alle kdramas die er zijn in de database. In de if wordt gedaan: Als de alt van de img gelijk is aan de naam van de kdrama van de database, laat dan de cover zien. Op deze manier worden de covers goed gelinkt met de juiste kdrama’s vanuit de database. 

```js

const cards = document.querySelectorAll(".card");
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      entry.target.classList.toggle("show", entry.isIntersecting);
      //if (entry.isIntersecting) observer.unobserve(entry.target)
    });
  },
  {
    threshold: 0.3,
  }
);

cards.forEach((card) => {
  observer.observe(card);
  card.classList.add("card-opacity");
});

```

Const cards selecteert alle elementen die de class .card heeft. 

Bij const observer maak je een nieuwe intersection observer. Intersection observer neemt een callback en het heft wat opties voor hoe je het wilt configureren. Belangrijk is callback want het werkt wanneer je iets observed en het verandert zijn intersection. 

De entry zijn de dingen die in het scherm zijn of niet. In de foreach doe je dat elke .card element de class show krijgt als het op het scherm is. De line die eruit is gecomment doe je dat als het element al op scherm is dat Treshold is om te spelen met de animatie. Als je 1 doet dan heb je een soort lange animatie. Dan is de afstand van de rije groter dan wanneer je 0.3 doet. Ik vond 1 te groot en ook nog 0.5 waardoor ik 0.3 deed. 

In de cards.foreach doe je dat hij naar alle cards moet luisteren voor de animatie. En dan doe ik ook nog dat alle kaarten card-opacity moet hebben zodat de kaarten wanneer er geen JS is zichtbaar zijn voor de gebruiker. 


### Visibility.js

``` js

let boolean = document.hidden;
let link = document.querySelector("link[rel~='icon']");

document.addEventListener("visibilitychange", function () {
  if (document.visibilityState === "hidden") {
    document.title = "We miss you!";
    link.href = "/img/logo-missyou.svg";
  } else {
    document.title = "Chingu: Find your K-drama Seoulmate";
    link.href = "/img/logo.svg";
  }
});

```

document is een true of false. Bijvoorbeeld: als true, dan gaat de visibility beginnen. Met false niet. let link moet worden gelinkt aan de link rel icon, anders kan de href niet weten wat hij moet veranderen. 

In de addeventListener wordt er een anonieme functie gemaakt. Als de status van de document hidden is (dus als de gebruiker een andere pagina open heeft staan) verandert de titel en verandert het plaatje naar zieligheid en anders wordt de gewone titel getoond en het logo laten zien. 

### Profile.js

Zie stukje van detail.js en mylist.js

## What features of ES6 are you using? 

Var is let en als ik variables heb die niet worden veranderd dan gebruik ik const. Ik gebruik arrow functions. Maar met if en else gebruik ik nog wel de es5 manier. Dat vind ik beter lezen. 

## What did you enhance with CSS?

Het design is een donker thema. Zo kom je beter in de sfeer van series kijken. De applicatie is responsive waardoor je het op mobile en desktop kan zien. Voor goede feedback met knoppen is er rekening gehouden met button states. Focus states kan op sommige plekken nog niet goed zijn. 

## What is the fallback when JavaScript is not being used?

De progressive enhancement die ik gebruik in mijn applicatie voor de Third party Api is dat de Api covers ophaalt van de kdrama’s. Api haal je op met JS. Als de JS uit is, dan worden basic plaatjes getoond. Het plaatje wat wordt getoond is een sad cartoon cat. 

Voor de Web Api heb ik dat er een mooi effect komt door de Intersection operator wanneer je de lijst van kdrama’s wilt zien. En als de JS uit staat zie je in 1 keer alle kdrama’s. 

## How is browser support? Does the feature work in all browsers?

Ik heb de fallbacks getest in Chrome, Safari en Firefox. Bij al de 3 browsers doen zij het. Alleen bij Safari laat hij niet de favicons zien. Bij Firefox, als je op knop klikt: Doe JS uit, laat hij meteen de resultaten zien. Bij Safari en Chrome moet je nog de pagine opnieuw opstarten. 