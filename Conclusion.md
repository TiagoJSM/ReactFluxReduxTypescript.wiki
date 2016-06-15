React has a clean and easy way to create components that allow developers to organise their code base and simplify operations in the application without creating a pile of unmaintainable code.

Even though it’s a small library to assimilate the “React way to work” can be a daunting task in the beginning because it’s a fast constantly evolving ecosystem.  

There’s lots of similarities between FB’s Flux and Redux, the main differences lie in how the application data is updated, while FB’s approach is more object oriented and notifying the components is a manual task Redux approach becomes more automated, but always require the developers to take the care of returning a new object every time there’s a state change, this task can be simplified with libraries like [Immutable.js](https://facebook.github.io/immutable-js/) that guarantee that every change creates a new object, but Redux immutability approach is also valid in FB’s Flux, it’s up to the developers to decide what to use.
