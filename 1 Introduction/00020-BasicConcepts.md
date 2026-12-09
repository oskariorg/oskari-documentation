## Basic concepts

Here are explanations of some of the basic Oskari concepts and Oskari-specific terms. If you didn't find the term you were looking for in this section, please let us know by [creating an issue in GitHub](https://github.com/oskariorg/oskari-documentation/issues).

- Application = Provides a service for the end-user
- Application backend = The server-side part of your own Oskari-based application. Provides the backend functionality that enables the frontend to do its things. Usually built from the `sample-server-extension` template repository.
- Application frontend = The parts of your own Oskari-based application that are run in the browser. Combines pre-existing bundles from `oskari-frontend` and application specific bundles to provide the user interface for the service. Usually built from the `sample-application` template repository.
- Backend = The part of an Oskari-based application that runs on the server. Oskari's backend code (Java libraries as Maven modules) is in the `oskari-server` repository. The template repository for a customized setup is `sample-server-extension`.
- Bundle = A frontend code package that provides a specific functionality for the application. Basically a frontend implementation of some functionality. Usually referred to by its **id**, like `search`.
    - Same functionality can have multiple implementations. If the APIs of the implementations match, they can share the same id. However, the same functionality can be provided by bundles with different ids if their APIs don't match or they have different use cases. For example, the search UI is implemented in the `search` bundle with a window-like UI (see Tile/Flyout), but it's also provided as part of the `mapmodule` bundle as a small on-map text field.
    - Sometimes also referred to as modules.
    - Bundles can provide an API of requests, events and services allowing other functionalities to interact with them.
    - Bundles have a lifecycle API with functions that are called when the functionality is started or stopped etc.

- Class = `oskari-frontend` uses a custom implementation of classes (defined with `Oskari.clazz.define()`). These will eventually disappear from the frontend.
- Component = Oskari provides UI components like buttons, text fields etc. to make the user interface look coherent, with the same kinds of UI elements implemented in the same way.
- Feature = Currently used to refer to vector features (points, lines, polygons on the map in vector format). Generally not used anymore in Oskari documentation, but sometimes a synonym for functionality.
- Frontend = The part of an Oskari-based application that runs in the browser. Oskari's frontend code, a JavaScript-based collection of bundles, is in the `oskari-frontend` repository. The template repository for a customized setup is `sample-application`.
- Module = Can refer to a Maven module or a bundle. The documentation will be updated so that it doesn't refer to a bundle in the future.
- Plugin = Bundles can contain plugins. They can be considered as mini-bundles that enhance the functionality of a bundle. Mostly used with the `mapmodule` bundle to add functionality to the map.
- RPC = Remote procedure call. In Oskari RPC refers to one of the key features of Oskari, embedding a map into another website. RPC functionality allows a developer to control the embedded map and react to events on the map from the embedding website. **The instance that hosts the embedded map and the selections made in the publisher functionality affect what can be done with RPC. Some functionalities can be disabled or not supported depending on the Oskari instance.**
- Template repositories = `sample-application` (frontend) and `sample-server-extension` (backend). They are meant to be used as starting points for creating an Oskari-based service with your own selection of functionalities, data, users, layout, colors and other customizations.