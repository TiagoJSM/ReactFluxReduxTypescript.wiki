[React](https://facebook.github.io/react/) is a library that helps to build user interfaces (UI) by creating components, individual pieces of your UI that can be reused across your application.

The philosophy behind React components is that they should be as “dumb” as possible, in order to make them reusable, the way to do this is by passing events and data as properties when creating them, think of an HTML button, depending on its onClick handler the button will perform a different action when clicked, but the button behaviour should always be the same for any onClick handlers used.

React encourages one-way data flow, this allows the behaviour of an application to be more predictable, when any change occurs, the main idea is that data and events should be passed from parent components to its children and events should be propagated in the inverse order, this way an application flow is always consistent making debugging an easier task.

For many newcomers to React the term Flux has a double meaning, so to start let’s make this clear [Flux is an architecture](https://facebook.github.io/flux/docs/overview.html), When people say “I’m using Flux library on my React app” what they actually want to mean is “I’m using [Facebook's Flux implementation](https://github.com/facebook/flux) on my app”, therefore I’m going to refer to Flux as the architecture and FB’s Flux as Facebook’s Flux implementation in the rest of this post, to avoid any confusion.

[[https://github.com/TiagoJSM/ReactFluxReduxTypescript/blob/master/Flux%20scheme.png|alt=octocat]]