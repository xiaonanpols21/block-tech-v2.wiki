# Application Structure

## How does the client / server flow work in your application?

Wanneer je op index.js bent, wordt user data van de back-end naar de front-end gehaald. Zoals naam en profielfoto. Je kan kiezen uit de 3 gebruikers en wordt geleid naar mylist.ejs. Dan wordt data van de back-end en data van een Api opgehaald. Gebruiker kan kdrama’s liken. Dan kan de gebruiker naar zijn profiel gaan en ziet zij het lijstje met gelikte kdrama’s. 

## What data gets send form the client to the server?

Als de gebruiker een serie liket dan wordt de id van de serie naar de gebruiker zijn lijst gestuurd. Gebruiker zijn lijst is een field: Mylist en is een array. De id komt dan in die array. 

## What do you do with the data on the server? (clean / filter etc.)

Users kan gekozen worden en kdrama’s kan worden toegevoegd aan de gebruiker zijn profile. Dat wordt dan getoond op een profile page. Doe eigenlijk niet zoveel alleen tonen en toevoegen met de like button. 

## How did you structure your routes (did you mvc)?

Ik heb mijn routes vanaf regel 31 opgeschreven. In mijn routes heb ik wel zitten strugglen over het linken naar de juiste pagina dmv de :uers en kdrama id’s en slugs. Maar het is gelukt. Bij zowat elke route moet ik ervoor zorgen dat de data van de kdrama’s en users werd opgehaald. Om meerdere users of kdrama’s op te halen doe je find met toArray. Om 1 user of kdrama op de halen doe je findOne. 

![server structure](https://github.com/xiaonanpols21/block-tech-v2/blob/main/public/img-wiki/wiki-structure-1.png)

Met de route van post doe je nog wat extra. Dan doe je met de const van updatequery dat je de kdrama id pusht naar de list van de gebruiker. En dan redirect je naar dezelfde pagina en zorg je ervoor dat de pagina wordt upgedate. Als feedback wordt de hartjes roze in de ejs. 

```js

app.post("/mylist/:userId/:slug", async (req, res) => {
  console.log("POST: /mylist/:userId/:slug");
  const query = {_id: ObjectId(req.params.userId)};
  const kdramaid = {_id: ObjectId(req.body.mylist)};
  const updatequery = {$push: {mylist: req.body.kdramaid}}
  await db.collection("users").updateOne(query, updatequery);
    
  const url = `/mylist/${req.params.userId}/${req.params.slug}`;
  res.redirect("url");
});

```