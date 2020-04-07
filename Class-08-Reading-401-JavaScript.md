
# # # # # # Express Routing & Connected API

## 1. What is a benefit to using express.Router()?

express.Router() allows us to modularize our routes. so we can easily see them to fix any bug.

## 2. When I say that top-down order matters in Express, what does that mean?

Top-down means the express routes are called from the top of the file to the bottom of the file.

## 3. Why do we use a model class (with create(), read(), etc.) instead of directly calling MongoDB operations (such as save(), find(), etc.) within our Express route handlers?

 A model class and schema are built in a /models folder. The handler then awaits this data operation to complete.





