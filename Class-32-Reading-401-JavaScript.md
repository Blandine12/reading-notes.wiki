# # # # # # # Redux - Asynchronous


Every Redux app at a glance?
Redux is a beautiful concept. State, Action, Reducer — voilà, you’ve got the new State. Pure and simple. Whenever an action is triggered, a new state is produced immediately thanks to the synchronous reducer function.
However, saying that this pattern is enough to build every UI application, is a bit too much. The reason is simple:
The front-end world is not synchronous.
As soon as you have to debounce user input, wait for an API response, or cancel an ongoing action, suddenly your application can’t be composed anymore of just the synchronous functions. Synchronous Redux reducer ends up not being enough, because many effects of UI actions are asynchronous, i.e.:
Actions such as “filtering search results” and “retrieving API response” take time and can’t be dispatched immediately,
Actions such as “cancel the ongoing request when the new one is done” need to rely on other actions (not the reducer’s state).
Image for post
Actions marked as red are asynchronous
Unfortunately, if we go to the core Redux documentation, it seems like we are left with this problem on our own:
It is up to you to try a few options, choose a convention you like, and follow it, whether with, or without the middleware.
— ”Async Actions”, Redux official documentation
Solutions
Since Redux doesn’t provide us with a solution out of the box, people have built their own libraries to go around it. Let’s take a look at some of the most popular approaches.
1. Async Action Creator
The first approach is to use a middleware that allows us to have special action creators (functions that return an action object which is passed to the action dispatcher) - which instead of returning an action, return a function that dispatches actions asynchronously over time.
Image for post
Async Action Creator (i.e. redux-thunk)
Libraries that follow this practice: redux-thunk, redux-promise.

## ## reference: https://medium.com/better-programming/handling-asynchronous-actions-in-redux-86724ed87c6c
