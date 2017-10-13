The API uses:
* [**JavaScript**](#javascript) (ECMAScript 6), as main language (with ESLint checking)
* [**NodeJS**](#nodejs), a JavaScript runtime built
* [**ExpressJS**](#expressjs), a Web application framework for NodeJS
* [**Mongoose**](#mongoose), an ODM to manage the Mongo database 
* **MongoDB**, as document-oriented database

---

# JavaScript

At the beginning, we have tried to use TypeScript as main language for the Client. But, during the first iteration of development, this language has appeared to be too constraining, especially with React and Redux. After a meeting with our tutor, we have decided to remove the TypeScript and use a more classical approach : JavaScript. However, we use the latest stable version of it, based on ECMAScript 6.

The developers need to respect the rules written in the `.eslintrc` file to keep a consistent style thought the code base.

---

# NodeJS

*Node* is a JavaScript runtime built on Chrome's V8 JavaScript engine, providing an event-driven, non-blocking I/O model that makes it lightweight and efficient. We use also use *NPM*, the largest ecosystem of open source libraries in the world. See the [official website](https://nodejs.org/en/) for more informations.

## Usage

The api structure (as example):
```
| api
  | models
    |- Card.js
    |- List.js
  | routes
    |- cards.js
    |- index.js
    |- lists.js
  |- server.js
|- package.json
|- [...]
```

Regarding to Node, there are two main files (the others will be explained in the others chapters):
* **package.json**, to describe the application, list dependencies et run scripts (start, build, etc)
* **api/server.js**, to describe the behaviour of the server providing the API

### The package.json

_It's an example and not the actual state of the API._

```json
{
  "name": "prello-api",
  "version": "0.1.0",
  "scripts": {
    "dev": "babel-watch api/server.js",
    "start": "npm run clean && npm run build && npm run serve",
    "clean": "rm -rf build && mkdir build",
    "build": "babel -d ./build ./api -s",
    "serve": "node ./build/server.js",
    "lint": "eslint **/*.js --ignore-pattern node_modules/"
  },
  "dependencies": {
    ...
  },
  "devDependencies": {
    ...
  }
}
```

In the `package.json` you have the basic informations about the app.

Currently, we have as dependencies:
* **babel**: To translate our es6 code to es5
* **body-parser**: To extract the form params from an HTTP request
* **express**: A Web application framework for NodeJS
* **mongoose**: An ODM to manage the Mongo database
* **babel-watch**: To watch the code changements and rebuild automatically the app
* **eslint**: To check the code syntax

You can add a new dependency for the production using:
`npm install --save {dependency_name}`

You can add a new dependency for the local/development using:
`npm install --save-dev {dependency_name}`

The scrips can be run using `npm run {script_name}` and are useful to:
* **dev**: Start the app for a **development** usage (with hot-reloading and without the `build` folder generation)
* **start**: Start the app for a **production** usage (no hot-reloading and generates a `build` folder)
* **clean**: Clean the `build` folder
* **build**: Translate the app into **es5** and generate the `build` folder (you don't need to run it)
* **serve**: Start a node server using the `build` files (you don't need to run it)
* **lint**: Check the code syntax according to specific rules (run it to check your code before commit)

### The server.js

_It's an example and not the actual state of the API._

```javascript
// The imports needed to run the server
import express from 'express'
import bodyParser from 'body-parser'
import mongoose from 'mongoose'
import router from './routes/index'

// We create the express app
const app = express()

// We define several constantes. The `process.env.{}` constants are provided by a production server (like Keroku). But if you are on your computer (in local), it uses the default values.
const port = process.env.PORT || 8000
const db = process.env.MONGODB_URI || 'mongodb://localhost/prello'

// We set the promise system of mongoose and we connect mongoose to the actual MongoDB.
// It creates the database if she doesn't already exist.
mongoose.Promise = global.Promise
mongoose.connect(db, { useMongoClient: true })

// We enable the CORS to be accessible by everyone
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', '*')
  res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept')
  res.header('Access-Control-Allow-Methods', 'POST, GET, PUT, DELETE, PATCH, OPTIONS') // The authorized verbs, you can add others if you want.
  next()
})

// We use body-parser to extract the form data in a request
app.use(bodyParser.urlencoded({ extended: true }))
app.use(bodyParser.json())

// We mount the router on `/`
app.use('/', router)

// We listen the HTTP calls to respond to them
app.listen(port, () => {
  console.log(`API listening on port ${port}`)
})
```

---

# ExpressJS

It's a fast, unopinionated, minimalist web framework for Node. It has a myriad of HTTP utility methods and middleware at your disposal, creating a robust API is quick and easy. See the [official website](https://expressjs.com/) for more informations.

With **Express**, we design the routes usable by client. All of them are located inside the `/api/routes` folder. An example:

```
| routes
  |- cards.js
  |- index.js
  |- lists.js
```

**index.js**

The router is a combination of sub-routers and all of them describe a specific ressources (`card`, `list`). The main router is located in the `index.js` file.

```javascript
[...]

// We mount the `lists` sub-router to the `/lists` endpoint.
router.use('/lists', lists)

// We create the root endpoint as a simple message.
router.get('/', (req, res) => {
  res.send('You are on the Prello API !')
})

[...]
```

**lists.js**

We put all route related to a **list** ressource inside the `lists.js` file. You can see several routes, as `get`, `post`, etc... Pay attention the last line: because the **card** ressource is related (contained) in a **list** ressource, then we mount the `cards` sub-router into the `lists` sub-router (it's a kind of imbrication).

```javascript
[...]

router.delete('/:listId', (req, res) => {
  [...]
})

router.get('/', (req, res) => {
  [...]
})

router.patch('/:listId', (req, res) => {
  [...]
})

router.post('/', (req, res) => {
  [...]
})

// When the `/:listId/cards/[...]`, we automatically use the `cards` sub-router. `:listId` is an URL param.
router.use('/:listId/cards', cards)

[...]
```

---

# Mongoose

Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box. See the [official website](http://mongoosejs.com/) for more informations.

With **Mongoose**, we design the models usable by routes and stored in the database. All of them are located inside the `/api/models` folder. An example:

```
| models
  |- Card.js
  |- List.js
```

## Define models

Inside of each model file, we define the shape of the ressource and potentially some behaviour specifications. We link also the ressources between them (parents / children).

**List.js**

We define the schema of a list, containing a `title`, a `rank` (position in the board) and several cards. Pay attention to the fact that it's the cards' identifiers which are stored in the `cardsIds`: Mongoose will provide useful functions to include the actual objects when you request that. Here, it's an array of identifiers because of `[{...}]`.

```javascript
const listSchema = new Schema({
  title: {
    type: String,
  },
  rank: {
    type: Number,
  },
  cards: [{
    type: Schema.Types.ObjectId,
    ref: 'Card',
  }],
})
```

We also need to declare that the native `toJSON` function must includes virtual fields to return the field `id` to the client (instead of `_id`, which is internal to Mongo).

```javascript
listSchema.set('toJSON', {
  virtuals: true,
})
```

**Card.js**

As the previous explanations, we describe a card schema, using this time just one field `listId` to make the relation with a list (its parent). For that we just use `{...}` and not `[{...}}`.

```javascript
const cardSchema = new Schema({
  title: {
    type: String,
  },
  listId: {
    type: Schema.Types.ObjectId,
    ref: 'List',
  },
})
```

And the virtual `id` field:

```javascript
cardSchema.set('toJSON', {
  virtuals: true,
})
```

## Use models

We use models in our routes with many function like `find`, `save`, `delete`, etc... Pay attention to the fact that you must use specific functions on an instance of schema (like `save`) and others on the model definition (like `find`). Check the [official documentation](http://mongoosejs.com/docs/guide.html) of Mongoose.

```javascript
// It's the get all lists endpoint
router.get('/', (req, res) => {
  List.find({}, (err, lists) => {
    if (err) {
      res.send(err)
    } else {
      res.json(lists)
    }
  })
})
```