lab 31

Redux is a predictable state container for javascript

In large systems with a lot of different states, it becomes a huge task managing access and changes very quickly without redux

Redux come with a lot of useful tools like logging, hot reloading, time travel, universal apps, record and replay.

Redux stores states in a place called the store

Since your entire application relies on state, there is a due process to store and retrieve sate using boiler plate redux code.

The store acts as a gatekeeper to the state, and manages interactions through the reducers and actions.

This allows every component to maintain its own state and also have access to a global state.

The store state is read only for all components, and the only way to alter it is through actions which emit events and pass a payload which is then heard by a reducer that alters the global state.
