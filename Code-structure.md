The API uses:
* [**JavaScript**](#javascript) (ECMAScript 6), as main language (with ESLint checking)
* [**NodeJS**](#nodejs), a JavaScript runtime built
* [**ExpressJS**](#expressjs), a Web application framework for NodeJS
* [**Mongoose**](#mongoose), an ODM to manage the Mongo databse 
* **MongoDB**, as document-oriented database

---

# JavaScript

At the beginning, we have tried to use TypeScript as main language for the Client. But, during the first iteration of development, this language has appeared to be too constraining, especially with React and Redux. After a meeting with our tutor, we have decided to remove the TypeScript and use a more classical approach : JavaScript. However, we use the latest stable version of it, based on ECMAScript 6.

The developers need to respect the rules written in the `.eslintrc` file to keep a consistent style thought the code base.

---

# NodeJS

*Node* is a JavaScript runtime built on Chrome's V8 JavaScript engine, providing an event-driven, non-blocking I/O model that makes it lightweight and efficient. We use also use *NPM*, the largest ecosystem of open source libraries in the world.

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

```jsx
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

