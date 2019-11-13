# Reducers
They specify how the application's state changes in response to actions sent to the store. The reducer is a pure function that takes the previous state and an action, and returns the next state.It's very important that the reducer stays pure. Things you should never do inside a reducer:
* Mutate its arguments
* Perform side effects like API calls and routing transitions
* Call non-pure functions, e.g. Date.now() or Math.random().

combineReducers() generates a function that calls your reducers with the slices of state selected according to their keys, and combines their results into a single object again. Like other reducers, combineReducers() does not create a new object if all of the reducers provided to it do not change state.