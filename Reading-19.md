# Component Composition
he component lifecycle is exactly what it sounds like: it details the life of a component. A component can only be in one stage at a time. It starts with mounting and moves onto updating. It stays updating perpetually until it gets removed from the virtual DOM. Then it goes into the unmounting phase and gets removed from the DOM.

## Mounting
The componentDidMount method runs. Here is where you would do any asynchronous calls to databases or directly manipulate the DOM if you need. Just like that, our component is born.

## Updating
The componentDidUpdate, like componentDidMount, you can use it to make any async calls or manipulate the DOM.

## Unmounting
The unmounting phase is that last stage of the component lifecycle. When you remove a component from the DOM, React runs componentWillUnmount right before it gets removed.