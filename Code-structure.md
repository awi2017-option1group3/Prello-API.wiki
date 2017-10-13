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
    | app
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
* **package.json**, to 
* **api/server.js**