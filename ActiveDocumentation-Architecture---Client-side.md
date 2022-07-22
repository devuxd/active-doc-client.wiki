* The codebase is built on **React** framework.
* The packages reflect the packages in the source code.
* The arrow shows calls/dependencies between components.
* Constants are not shown in the diagram.
* The data is transferred through websocket. The data is received in `src/core/webSocketManager.js` ([See here](https://github.com/devuxd/active-doc-client/wiki/WebSocketManager)) and sent by Utility methods in `src/core/utilities.js`.
* The system uses **React Redux** as the central state storage ([See here](https://github.com/devuxd/active-doc-client/wiki/Redux-Store)).
* Some components can read data from the redux store (marked by red dots).
* Some components can change the data in the redux store by calling **actions** (marked by blue dots).
* Mining Rules packages are still under construction.
* `filterComponent.js` is unused right now.

![ActiveDocumentation_Architecture](https://user-images.githubusercontent.com/21271498/180369556-8e6c2588-b34c-4d24-b86d-6f35e74b0e2d.png)

