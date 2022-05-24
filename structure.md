# Application Structure

## How does the client / server flow work in your application?

Wanneer je op index.js bent, wordt user data van de back-end naar de front-end gehaald. Zoals naam en profielfoto. Je kan kiezen uit de 3 gebruikers en wordt geleid naar mylist.ejs. Dan wordt data van de back-end en data van een Api opgehaald. Gebruiker kan kdrama’s liken. Dan kan de gebruiker naar zijn profiel gaan en ziet zij het lijstje met gelikte kdrama’s. 

## What data gets send form the client to the server? 

20 kdrama’s worden opgehaald. 

## What do you do with the data on the server? (clean / filter etc.)

Users kan gekozen worden en kdrama’s kan worden toegevoegd aan de gebruiker zijn profile. Dat wordt gedaan in een Array bij de users. Id van de kdrama wordt in de Array My list gedaan van de user. 

## How did you structure your routes (did you mvc)?