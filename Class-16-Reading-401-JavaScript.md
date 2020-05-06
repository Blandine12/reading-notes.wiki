# # # # # # # Event Driven Applications


1. Given the examples of front-end events such as button click, window resize, form submit, etc, what are some examples of back-end events?

user's sign in

2. Why are events sometimes better than asynchronous actions with callbacks?

Because with events you can have multiple listeners on a single event
but you can not have multiple callbacks, it get confused.


3. What does an EventEmitter instance do?

Allows to raise new events and to listen to events that have been raised.

4. When is a program’s call stack, event queue, and event loop active?
 Call stack: If the call stack is empty it will dequeue an event from the event queue and add it to the call stack.
