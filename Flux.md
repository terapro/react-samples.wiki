# Flux

**Flux** is a design pattern developed at Facebook
## Features
* keeps data flowing in one direction
* alternative to MVC
* complements the functional approach

## Architecture
![Flux architecture](https://github.com/terapro/react-samples/blob/master/wiki/fig/flux-architecture.gif)

### Views
a React stateless component. It can have the state, but **the application state is not managed in**
**your view components.**

### Stores
Stores hold and change the data. Stores are similar to models in the MVC pattern. Once a store receives an action, it will use it as instructions to modify state and update the view.

Once data is changed, the store will emit an
event and notify any views that have subscribed to the store that their data has
changed.

### Actions
An action provides the instructions and data required to make a change.

### Dispatcher
The dispatcher is designed to queue up our actions and dispatch them to the appropriate store.

## Samples
* [flux-timer.html](https://github.com/terapro/react-samples/blob/master/flux/flux-timer.html) - Simple example of the flux