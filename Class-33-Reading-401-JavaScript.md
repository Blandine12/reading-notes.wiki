# # # # # Additional Topics

Benefits of using Redux

Redux makes the state predictable.
In Redux, the state is always predictable. If the same state and action are passed to a reducer, the same result is always produced because reducers are pure functions. The state is also immutable and is never changed. This makes it possible to implement arduous tasks like infinite undo and redo. It is also possible to implement time travel — that is, the ability to move back and forth among the previous states and view the results in real time.
Maintainability.
Redux is strict about how code should be organized, which makes it easier for someone with knowledge of Redux to understand the structure of any Redux application. This generally makes it easier to maintain.
Debuggable for days.
Redux makes it easy to debug an application. By logging actions and state, it is easy to understand coding errors, network errors, and other forms of bugs that might come up during production.
Ease of testing.
It is easy to test Redux apps since functions used to change the state of pure functions.
State persistence.
You can persist some of the app’s state to local storage and restore it after a refresh. This can be really nifty.
Server-side rendering.
Redux can also be used for server-side rendering. With it, you can handle the initial render of the app by sending the state of an app to the server along with its response to the server request. The required components are then rendered in HTML and sent to the clients.

## reference: https://blog.logrocket.com/why-use-redux-reasons-with-clear-examples-d21bffd5835/#:~:text=When%20using%20Redux%20with%20React,Everything%20is%20handled%20by%20Redux.

