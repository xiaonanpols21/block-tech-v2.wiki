# Database Structure

## What data types are you using based on your input fields?

* Get
* Post
* Use
* Set
* Render
* Status
* Listen

## How did you structure your database (datamodel)?

```js

// NPM packages
const express = require("express");

const slug = require("slug");
const arrayify = require("array-back");
const dotenv = require("dotenv").config();
const { MongoClient } = require("mongodb");
const { ObjectId } = require("mongodb");

const { set } = require("lodash");

// Site laten werken
const app = express();
const port = process.env.PORT || 3000;

let db = null;

```

Alle NPM packages worden required aan de server.js

* Express is een flexibele Node.js web applicatie framework. Het heeft veel features
* Slug is voor de naam van user of kdrama in de url te zetten
* Arryify is dat je .toArray kan doen
* Dotenv is voor de .end file
* Mongoclient en objectid is om special fields te pakken van mongo
* App = express is om die package te laten werken
* Port is om localhost:3000 te doen. Hier wordt ook nog gedaan dat hij de localhost pakt van Heroku en anders 3000. 
* Lb is om geen warde te geven aan de variable om later te gebruiken. 

```js

// Dit heb je nodig om data te posten
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// Public, View
app.use(express.static("public"));
app.set("view engine", "ejs");

```

* Als je vanuit een form data moet sturen heb je deze code nodig. Dit is wat body parser ook doet. Maar body parser zit al in express. Eerste 2 code maakt een js bestand van de data die je post. Dit is middleware. Eerste 2 code gebruik je zodat je bijvoorbeeld req.body kan doen. 
* Onderste 2 code is dat de server files kan halen uit public en dat de ejs engine kan worden gebruikt. 

```js

app.get("/", async (req, res) => {
  const users = await db.collection("users").find({},{}).toArray();
  const tmdb = await db.collection("tmdb").find({},{}).toArray();
  res.render("pages/index", {
    users,
    tmdb
  });
});

```

* Op de homepage wordt data opgehaald. Dit moet worden gedaan terwijl er ook andere dingen wordt opgehaald daarom is het async. Await wacht op een promise en dan voert hij de code uit. Op deze pagina wordt er een pagina gerendert. En dat is de index.ejs file. Op die index.ejs wordt data opgeschreven en die wordt dan gerendert. Dat is nu de users en tmdb variables. Als 1 of meerdere variables niet als variable wordt opgeschreven of in de render gedeelte maar wel in de ejs dan doet de applicatie het niet en krijg je error. 
* Users is om het ophalen van al de users vanuit de database zodat je de profielen kan zien. Tmdb is om al de kdrama’s op de halen zodat in de index.ejs nu de eerste kdrama kan tonen. 


```js

app.get("/mylist/:userId/:slug", async (req, res) => {
  const query = {_id: ObjectId(req.params.userId)};
  const user = await db.collection("users").findOne(query);
  const tmdb = await db.collection("tmdb").find({},{}).toArray();
  console.log(user.mylist)
  res.render('pages/mylist', {
    user,
    tmdb
  })
}); 

```

* Als je op een account klikt dan komt hij naar zijn eigen profiel met dezelfde kdramalist. In de url wordt er feedback gegeven van op welke user je hebt geklikt. Daarvoor wordt de id getoond en de slug van de user. 
* Id en slug van user is bij elke anders. Daarom doe je req.params.userid. Op de pagina heb je nu 1 user en niet allemaal daarom doe je findOne. 

```js

app.post("/mylist/:userId/:slug", async (req, res) => {
  const query = {_id: ObjectId(req.params.userId)};
  const kdramaId = {_id: ObjectId(req.body.mylist)};
  const updateQuery = {$push: {mylist: req.body.kdramaId}}
  await db.collection("users").updateOne(query, updateQuery);

  const url = `/mylist/${req.params.userId}/${req.params.slug}`;
  res.redirect("url");
});

```

* Hier wordt er gepost. Als de user een kdrama aan zijn lijstje wilt toevoegen, wordt deze pagina uitgevoerd. 
* Updatequery is om de id te pushen naar de mylist van de user. Je wilt dat de updatequery wordt upgedate. Op dit moment wordt er 1 upgedate. 
* Wanneer de user op het hartje klikt, moet het een redirect doen naar de pagina en wordt het hartje roze. Dat wordt in ejs gedaan. 

```js

app.post("/profile/:userId/:slug", async (req, res) => {
  const query = {_id: ObjectId(req.params.userId)};
  const user = await db.collection("users").findOne(query);
  const filteredList = user.mylist.filter(kdrama => kdrama !== req.body.kdramaId)
  const updateQuery = { $set: { mylist: filteredList } }
  await db.collection('users').updateOne(query, updateQuery)

  const url = `/profile/${req.params.userId}/${req.params.slug}`;
  res.redirect(url);
});

```

* Hier wordt de serie van de user uit zijn lijst gehaald wanner de user op het hartje klikt van de kdrama. 
* Bij de filteredlist wordt er gefilterd op de kdrama’s die je wilt verwijderen zodat de normale gelikte series blijven staan in de lijst. Op die manier wordt alleen de geklikte kdrama verwijdert van de lijst. Er wordt dan gefilterd op de id van de kdrama. 

```js

app.get("/kdrama/:kdramaId/:slug/:userId/:slug", async (req, res) => {
  const query = {_id: ObjectId(req.params.userId)};
  const kdramaId = {_id: ObjectId(req.params.kdramaId)};
  const user = await db.collection("users").findOne(query);
  const tmdb = await db.collection("tmdb").findOne(kdramaId);

  res.render("pages/detail", {
    user,
    tmdb,
  });
});

```

* Als de gebruiker naar een kdrama pagina wilt gaan om meer info te weten over de kdrama dan wordt er 1 kdrama opgehaald. Daarom findOne. 
* De id van user en slug wordt achter de url geplaatst omdat de pagina nog gelinkt is aan de user zijn profiel. Daarom wordt de id van de user en slug ook opgehaald. Zo kan de gebruiker terug navigeren naar de vorige pagina wat zijn eigen account is met alle kdrama’s. 

```js

// 404
app.use( async (req, res) => {
  console.error("Error 404: page nog found");
  const tmdb = await db.collection("tmdb").find({},{}).toArray();

  res.status(404).render("pages/404", {
    tmdb
  });
});

```

* Hier wordt de 404 pagina laten zien waarbij de kdrama’s wordt opgehaald. Nu wil ik alle kdrama’s ophalen en in de ejs zeg ik dat hij nu de eerste moet pakken. Ik doe niet findOne omdat hij niet een specifieke moet pakken. 

```js

// Make connection with Mongo
async function connectDB() {
  const uri = process.env.DB_URI;
  const client = new MongoClient(uri, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
  });
  try {
      await client.connect();
      db = client.db(process.env.DB_NAME);
  } catch (error) {
      throw error;
  }
}

```

* Er wordt connectie gemaakt met Mongo. Uri is om de url op te halen met username en password. 
* Als hij kan connecten kan hij de uri goed lezen en anders komt de error met wat er mis gaat in de terminol. Dit is gedaan met Async await. Kan je zien door de async en daar binnen de try en catch. 

```js

// Console log does site work
app.listen(port, () => {
  console.log(`Example app listening on port ${port}`);
  connectDB()
  .then(console.log("We have a connection to mongo"));
});

```

* Om de applicatie goed te laten werken, wordt er geluisterd naar de port. Als het goed is dan laat hij de port naam zien. In mijn geval is het port 3000 als ik het via localhost doe
* Ook wordt er een consolelog gedaan als mongoo goed is geconnect. Dit is gedaan met Promise. 

## What does the document structure look like in MongoDB?

![mongo](https://github.com/xiaonanpols21/block-tech-v2/blob/main/public/img-wiki/wiki-database-1.jpg)

## Did you use multiple collections?

Ja ik gebruik tmdb en users. In tmdb worden de 20 kdrama’s opgeslagen. In users worden er 3 gebruikers opgeslagen. 
