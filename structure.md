# Application Structure

## How does the client / server flow work in your application?

Wanneer je op index.js bent, wordt user data van de back-end naar de front-end gehaald. Zoals naam en profielfoto. Je kan kiezen uit de 3 gebruikers en wordt geleid naar mylist.ejs. Dan wordt data van de back-end en data van een Api opgehaald. Gebruiker kan kdrama’s liken. Dan kan de gebruiker naar zijn profiel gaan en ziet zij het lijstje met gelikte kdrama’s. 

## What data gets send form the client to the server?

Als de gebruiker een serie liket dan wordt de id van de serie naar de gebruiker zijn lijst gestuurd. Gebruiker zijn lijst is een field: Mylist en is een array. De id komt dan in die array. 

## What do you do with the data on the server? (clean / filter etc.)

Users kan gekozen worden en kdrama’s kan worden toegevoegd aan de gebruiker zijn profile. Dat wordt dan getoond op een profile page. Doe eigenlijk niet zoveel alleen tonen en toevoegen met de like button. 

## How did you structure your routes (did you mvc)?