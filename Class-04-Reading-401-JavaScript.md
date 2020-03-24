# # # # # # # # # Class 04 — Advanced Mongo/Mongoose

## 1. What makes an interface useful?

An interface is a simplified way to enact more complex operations.Interfaces can be very helpful in standardizing how certain operations are called, and allowing for operations to be largely changed without the code having to be changed too much.

## 2. Why is middleware called middleware?

middleware is the software that exist between the application code and mongoose model, or between the mongoose model and MongoDB.

## 3. Fundamentally, what does it mean to have a mock of something? Why is this useful?
mock is a fake database. we might have a test that tries to delete some data. when testing databases, we usually create a fake database to run our tests upon.



## 4. What does it mean to have a mock database?

mock database only exists during the lifetime of the test: it is created and initialized when we start our tests and deleted when tests are complete.