## Frontend - Basics

This chapter provides an overview of the Oskari frontend - the browser side of the application - and bundles. If you want to learn more about [`oskari-frontend`](https://github.com/oskariorg/oskari-frontend) and how bundles work, see "[Frontend framework](../3%20Frontend%20framework/00010-ApplicationFunctionality.md)".

The user interface for Oskari-based services is usually a JavaScript-based single-page app. The UI is built by selecting a series of bundles that provide functionalities/capabilities for an application. You can mix and match the bundles or create new ones to customize the application for your needs.

Bundles are used as uniform containers to ship and share new functionality to the application setups. Additions to an existing functionality can be implemented as plugins shipped within the bundles.

A bundle can work "as is" for providing its functionality with its own user interface and/or it can provide a documented API that can be used to interact with the functionality programmatically. One example of a bundle that doesn't have a UI itself would be a bundle called `drawtools` that only provides an API that is used by measurement tools, my places functionality and others that have the user "draw" something on the map. The API also helps in implementing customized drop-in replacements for functionalities when required.

**For further info about bundles, see [Bundles](../3%20Frontend%20framework/00030-Bundles.md).** Applications can and usually do use many of the bundles provided in `oskari-frontend`. **You can find a list of these bundles in the [bundle documentation](/documentation/api/bundles).**

### Frontend source code and folder structure

The frontend for Oskari-based applications can be divided into two (or more) parts:
- the application that can be customized for a specific need
- `oskari-frontend` that provides the frontend framework, built-in UI-component library and bundles that can be used as building blocks when creating applications.
- you can also use bundles created by the community from the `oskari-frontend-contrib` repository like ones from `oskari-frontend` and/or another third-party repository

Next we'll take a look at the source code of [the `sample-application` template repository](https://github.com/oskariorg/sample-application).

The `sample-application` source code has the following folder structure:
```
/applications - References to bundles that will be used in a specific application
/bundles - Implementation for application specific bundles
```
The applications folder has for example `geoportal` and `embedded` as applications because they use different sets of bundles.
For `sample-application`, the `geoportal` is what you expect to see when opening the Oskari application. It lists all the bundles that will be used on different `geoportal` views on the example application (https://demo.oskari.org).
The `embedded` application references the bundles that users can select to be included when publishing maps from the geoportal. Bundles that are rarely used can be loaded only when needed (lazy loading), see [Bundles](../3%20Frontend%20framework/00030-Bundles.md#lazy-loading-bundles).