# # # # # #  Express

## 1. What code does the server actually run?

the server run nodemon or npm run start-dev, if you define start-dev inside a script of your package.

## 2. What Express/HTTP operations map to CRUD operations?

Get, Post, Put, Delete => Read, Create, Update, Delete

## 3. What does res.send() do?

Sends the response data back to the client.

## 4. What is the order of operations for the three categories of middleware (handler, application, route)?

Application, Route, Handler.

## 5. What is the parameter next used for?

 next is used to call the next middleware in the app.
