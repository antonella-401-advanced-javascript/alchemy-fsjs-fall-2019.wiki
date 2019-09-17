# 3 Different Kinds of Prototypal Inheritance Summary

## Delegate Prototype
An object that serves as a base for another object, the new object gets a reference to the prototype. Method delegation can preserve memory resources because you only need one copy of each method to be shared by all instances.

## Cloning/Concatenation
The process of copying the properties from one object to another, without retaining a reference between the two objects. Great for default state.

## Functional Inheritance
Makes use of a factory function, and then tacks on new properties using concatenative inheritance. The primary advantage of using functions for extension is that it allows you to use the function closure to encapsulate private data. In other words, you can enforce private state.

## Specify Which Prototypes to Use
* .methods() for delegation
* .state() for cloning/concatenation 
* .enclose() for functional/data privacy