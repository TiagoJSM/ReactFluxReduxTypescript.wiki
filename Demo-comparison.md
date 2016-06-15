The following images illustrate the project structure there’s similarities and differences that will be explained further. 

The remaining files were taken from a boilerplate and slightly modified.

![FB Flux demo structure](https://github.com/TiagoJSM/ReactFluxReduxTypescript/blob/master/FB%20Flux%20demo.jpg)

**FB’s Flux demo project structure**

![Redux demo structure](https://github.com/TiagoJSM/ReactFluxReduxTypescript/blob/master/redux%20project.jpg)

**Redux demo project structure**

**Actions** folder contains the actions that are called by the components to dispatch updates to the Stores.    
**Components** contains all the components used in the application to render the UI, in these are presentational components, because they don’t perform any logic.   
**Containers** contains all container components that provide the props to the visual components and perform logic over the data in the store before providing them.   
**Constants** folder has the files that help to make the mapping between the Action type and the Store, avoiding replicated strings across the application.   
**Stores** folder contains the stores used by the application that receive updates through actions, in this demo there’s only one Store.

In FB’s Flux implementation **App.tsx** is the main container, the root of the Read DOM for the application and **Index.tsx** is the entry point of the application, whose only purpose is to render the App container.
In Redux implementation **main.tsx** serves the same purposes as **App.tsx** and **Index.tsx** and it initializes the state of the application as well.

The most interesting differences between both applications is that the FB’s Flux implementation contains an implementation of a Store while Redux uses a reducer tree structure to update its single Store.

This is completely natural after the previous explanation about how the application’s state is updated with each libraries, Redux takes a more functional approach by letting functions process Actions and returning new state while FB’s Flux contains an object that registers itself in the Dispatcher and handles both data changes and emits events to notify React components that they need to be updated.
