# Deployment

## What deployment services did you look at how did you decide what deployment service to use?

### Themes

Als je naar volgende gaat: File > Preferences > Color Theme, krijg je een lijstje van standaard thema’s die je kan kiezen. 

![theme](https://github.com/xiaonanpols21/block-tech-v2/blob/main/public/img-wiki/themes.png)

Er is een [lijst](https://dev.to/softwaredotcom/50-vs-code-themes-for-2020-45cc) met meerdere themes 

Ik heb [LaserWase](https://marketplace.visualstudio.com/items?itemName=jaredkent.laserwave) gedownload. Ik heb deze geïnstalleerd om m’n VSC persoonlijker te maken. Het is roze omdat ik houd van roze. Het is nu eventjes wennen aan de kleuren.

### Settings

Om VSC (de code editor die ik gebruik) nog efficiënt te maken voor jezelf, kan je instellingen aanpassen bij File > Preferences > Settings. 

Ik had ooit een keer ingesteld dat ik niet verwezen wilde worden naar MDN wanneer ik over een functie hoverde. Want ik werd er gek van.

Ook kan je instellingen aanpassen in de settings.json file. Ik doe dit liever niet omdat ik dan bang ben dat ik het alleen maar verkloot i.p.v verbeter. 

### Extensions

Hier is een [lijst](https://www.tabnine.com/blog/top-vscode-extensions/?utm_term=&utm_source=google.com&utm_medium=cpc&utm_campaign=14293437790&utm_content=&gclid=CjwKCAjw9-KTBhBcEiwAr19igywtUawTvfr1lu9piTt_BmhIwhby4HlbNy8EoB3r6JCTtXufzehyhRoCTRAQAvD_BwE) van plugins

- Tabnine
    - Om sneller te typen
- CSS Peek
    - Je kan naar een css class gaan als je in je html bestand zit
- Material icon theme
    - Iconen toevoegen aan je bestanden
- Git history
    - Je kan je commits zien
- Prettier
    - Voor linting en formatting
- Todo highlight
    - Het hightlight je tekst met een velle kleur

Ik heb prettier geïnstalleerd om mijn code netjes te maken. Wanneer ik de shortcode intypte zag ik weinig verschil komen in m’n ejs en css files. Ik ben zelf al van netjes. 

### Configurations

**Sass**

Door mijn korte stage heb ik leren werken met Sass. Ik vind het een hele handige tool om te gebruiken. Ik wist niet of we dit mochten gebruiken voor project, waardoor ik standaard CSS gebruikte. Wat ik handig vind van sass is mixin en include funties. Ik zal met mijn volgende projecten Sass gaan gebruiken.

**SVGO**

Met svg optimalization worden de bestanden verkleint zonder dat het plaatje wordt aangepast. 

**Gulp**

- Automatisering - gulp is een toolkit waarmee u pijnlijke of tijdrovende taken in uw ontwikkelingsworkflow kunt automatiseren.
- Platformonafhankelijk - Integraties zijn ingebouwd in alle belangrijke IDE's en mensen gebruiken gulp met PHP, .NET, Node.js, Java en andere platforms.
- Sterk ecosysteem - Gebruik npm-modules om alles te doen wat u maar wilt + meer dan 2000 beheerde plug-ins voor streaming bestandstransformaties
- Eenvoudig - Door slechts een minimaal API-oppervlak te bieden, is slikken gemakkelijk te leren en eenvoudig te gebruiken

## What did you need to set-up or configurate to get your web app up and running?

- Theme: Download theme on Google, open hem en hij wordt automatisch geopend in VSC en dan kan je hem aanklikken om toe te passen. 
- Prettier: Extention downloaden in VSC en dan bij elke file Comand Shift P in typen en dan Format Document selecteren. Dan gaat hij laden en wordt je file netjes gemaakt. 
- Todo highlight: Download plugin en schrijf bij een comment: TODO of MIXME. Allen bij deze worden krijg je een highlight.
- Sass: Om sass te kunnen gebruiken moet je sass compiler plugin downloaden, dan van je .css en sass file maken en dan in je main.sass file alles importeren van andere files. 
- EJS lint: npm install ejslinst en dan kan je ejslint met naam van file erachter typen om te checken voor errrors in je terminol. 

## What errors / problems did you encouter when deploying?

Het was eventjes kijken hoe ik EJs lint moest gebruiken maar het is gelukt. Robbert had ook geholpen. Voor de rest had ik geen errors. 