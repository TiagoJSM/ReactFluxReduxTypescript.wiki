[React](https://facebook.github.io/react/) is a library that helps to build user interfaces (UI) by creating components, individual pieces of your UI that can be reused across your application.

The philosophy behind React components is that they should be as “dumb” as possible, in order to make them reusable, the way to do this is by passing events and data as properties when creating them, think of an HTML button, depending on its onClick handler the button will perform a different action when clicked, but the button behaviour should always be the same for any onClick handlers used.

React encourages one-way data flow, this allows the behaviour of an application to be more predictable, when any change occurs, the main idea is that data and events should be passed from parent components to its children and events should be propagated in the inverse order, this way an application flow is always consistent making debugging an easier task.

For many newcomers to React the term Flux has a double meaning, so to start let’s make this clear [Flux is an architecture](https://facebook.github.io/flux/docs/overview.html), When people say “I’m using Flux library on my React app” what they actually want to mean is “I’m using [Facebook's Flux implementation](https://github.com/facebook/flux) on my app”, therefore I’m going to refer to Flux as the architecture and FB’s Flux as Facebook’s Flux implementation in the rest of this post, to avoid any confusion.

[[https://github.com/TiagoJSM/ReactFluxReduxTypescript/blob/master/Flux%20scheme.png|alt=octocat]]

**The image above illustrates the flow of a Flux architecture.**

The Store keeps track of the application data and listens to the dispatcher for actions to modify data that’s used on the views.

The data contained in the Store is passed to the views to render it.

When a user performs an action in the UI that requires changes to be done in the application’s data an Action should be dispatched by the views to update the Store, Actions usually contain data and the type of the Action to be performed over the Store.
Actions can also be dispatched as a result of external activity, like information pushed from a Web API and it’s not uncommon to see actions perform web requests and dispatch after the request finishes.

The Dispatcher orchestrates the data flow in a Flux application, it dispatches the actions into the Stores, who register themselves to the dispatcher waiting to receive notifications for changes. In cases when the application has multiple Stores that require others to be updated first it’s the Dispatcher’s job to synchronize the action dispatch to keep an order between the Stores’ updates.

Redux is another well used Flux library that deviates from some of the original concepts of Flux, and [it’s sometimes debatable if it can really be considered a Flux implementation](http://redux.js.org/docs/introduction/PriorArt.html), but I won’t go into that discussion, instead I prefer to clarify it’s differences and let you decide which implementation would you prefer to use to solve your problems.

It’s not uncommon to have multiple Stores when using Flux, but in Redux that’s another story, the common practice is to have one Store and all the changes applied to the Store are made through Reducers.

Reducers are pure functions that are designed to update each of the store state fields by returning data over the form of new state, or when no updates need to be performed return the current state, previously I mentioned that when using Redux the common practice is to have only one store, for some people that come from other Flux libraries this may seem like a limitation, but the way to overcome this is through Reducer composition.

Reducer composition relies on “divide to conquer”, where bigger Reducers are composed by smaller Reducers, in other words there’s a function that calls other functions to generate the Store updates, so we can think of higher level Reducer as a handler for a specific field and still have a single Store for the whole application, it’s simply a matter of ignoring certain actions on the remaining Reducers.

[[https://github.com/TiagoJSM/ReactFluxReduxTypescript/blob/master/Reducer%20tree.png|alt=octocat]]

**The image above represents a Reducer tree from one of the demos that will be explained later in this post.**

In Redux the way to create our Store if through the [createStore](http://redux.js.org/docs/api/createStore.html) function, that receives two parameters, the root Reducer that defines the Reducer tree and the initial state stored in the application, this is another twist from the typical Flux library, where the Store has to be implemented instead of relying on an existing one provided by the libraries.

In FB’s Flux implementation the Store had to be implemented by us and all the state change operations had to be defined and then the events had to be emitted so the React listeners could update the UI, Redux uses other principles that I described previously, the Reducers update the Store’s data by returning the new state, so the way to fire an event change by the Store is to return data in the form of a new object by the Reducers.

If you want to know the reasons behind the single Store design you should check [this](http://stackoverflow.com/questions/33619775/redux-multiple-stores-why-not) link, Dan Abramov, the Redux author, explains well the decision.