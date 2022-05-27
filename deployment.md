# Deployment

## What deployment services did you look at how did you decide what deployment service to use?

**Heroku**

Heroku is a container-based cloud Platform as a Service (PaaS). Developers use Heroku to deploy, manage, and scale modern apps. The platform is elegant, flexible, and easy to use, offering developers the simplest path to getting their apps to market.
	
Voordelen van Heroku

•	Allows the developer to focus on code instead of infrastructure
•	Enhance the productivity of cloud app development team
•	Offers single billing for all projects broken down by team

**Digital ocean**

DigitalOcean is a cloud computing vendor that offers an Infrastructure as a Service (IaaS) platform for software developers. DigitalOcean is very popular with open source developers and competes with Amazon Web Services (AWS) and Google Compute Engine.

Voordelen van Digital ocean

•	llows you to create multiple server instances using the same account
•	Offers great performing servers
•	Easy to set up and provides support of various operating systems

**Vercel**

Vercel is a platform for frontend frameworks and static sites, built to integrate with your headless content, commerce, or database.

Voordelen van Vercel

They provide a frictionless developer experience to take care of the hard things: deploying instantly, scaling automatically, and serving personalized content around the globe.

**Mijn keuze**

Ik kies voor Heroku omdat Robbert een tutorial gaf over hoe je Heroku gebruikt. Hij raadde het ook aan. De huisstijl is paars. Dat is een leuke kleur. Want paars is kleur van BTS Army. 

[Start application](https://chingu-21.herokuapp.com/)

## What did you need to set-up or configurate to get your web app up and running?

Voor Heroku moet je eerst als gebruikelijk een account aanmaken, daarna moet je een app toevoegen om te beginnen. Dan moet je Authenticator downloaden om inloggen te versterken. Heroku CLI moet ook nog geïnstalleerd worden. Dan als je een app heb toegevoegd, kan je hem koppelen met Github. Dat kan niet meer met de visuele knop. Het moet via de [terminol.](https://stackoverflow.com/questions/71892543/heroku-and-github-items-could-not-be-retrieved-internal-server-error/71895325#71895325)

![heroku](https://github.com/xiaonanpols21/block-tech-v2/blob/main/public/img-wiki/wiki-dev-1.png)

Dan kan je je Github bestand via de terminol pushen naar heroku. Dat doe je met: git push heroku main. Dan kan je de app starten. Dan opent hij een nieuw tablad en krijg je hetzelfde als wat je ziet in de browser toen je het nog met localhost deed. 

## What errors / problems did you encouter when deploying?

Ik kreeg 2 keer error. De eerste keer toen kreeg ik error omdat de port niet goed meer was. Het was geen 3000 meer. Dus daarvoor moest er iets aangepast worden in de code. 2e error was dat de wachtwoorden van de .env file er niet meer waren dus die moest ik zelf nog toevoegen. 

![error heroku](https://github.com/xiaonanpols21/block-tech-v2/blob/main/public/img-wiki/wiki-dev-2.png)
