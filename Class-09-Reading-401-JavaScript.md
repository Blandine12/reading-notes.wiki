
# # # # # # # # API Server

## 1. Describe a use-case where param middleware would come in handy.

Param middleware is used whenever param exists in the request. we use it to validate the key-value pair before proceeding to the route.

## 2. What are the two ways to add middleware in-between Mongoose and MongoDB interactions?

Adding a join by reference and a virtual join.

## 3. What is the difference between a join by reference and a virtual join?

Virtual join help up to use the collection value which match with the unique Id.

## 4. What do localField and foreignField mean?

Localfield describe local collection for the running query,
Foreignfield is the field that helps to join  the foreign collection.