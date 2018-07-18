# Flux

**Flux** is a design pattern developed at Facebook that was designed to keep data flowing
in one direction. 

## Architecture
![Flux architecture](https://github.com/terapro/react-samples/blob/master/wiki/fig/flux-architecture.gif)

### Stores
Stores hold and change the data. Once a store receives an action, it will use it as instructions to modify state and update the view.

### Actions
An action provides the instructions and data required to make a change.

### Dispatcher
The dispatcher is designed to queue up our actions and dispatch them to the appropriate store.

## Samples
* [flux-timer.html](https://github.com/terapro/react-samples/blob/master/flux/flux-timer.html) - Simple example of the flux