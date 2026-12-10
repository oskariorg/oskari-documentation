## Application environment

An Oskari-based web application consists of frontend code for a browser-based user interface and backend functionalities that are run on the server. The user interface is implemented in JavaScript and the server functionality in Java. Both the frontend and the backend are built with extensibility in mind.

An example for building your own service is provided in the template repositories, `sample-application` and `sample-server-extension`. They can be run as is and provide an easy starting point for customizing the service.

The diagrams below show the general idea of Oskari.

### Software overview

`oskari-frontend` and `oskari-server` offer a solid base framework and ready-to-use building blocks for running an Oskari-based service. Services can be customized and configured in many ways.

```mermaid
mindmap
  root((Oskari-based service))
    appServer(Application backend)
      (Configuration)
      (Custom functionality)
      (User management integration)
      (Adapters for search and statistical data)
      oskari-server
        OGC API integrations
        Handling user generated data
        Role-based<br>authorization
        Backend for UI functionalities
    appFrontend(Application frontend)
      (Application theme)
      (Localization overrides)
      (Application specific functionality)
      oskari-frontend
        Map
        Map layer listing
        Search UI
        Publisher
        Management tools
```

### Data source overview

Data is usually fetched into Oskari from other services so you can fully utilize an existing spatial data infrastructure. It's more about separation of concerns regarding the software. Nothing stops you from hosting separate data services just for Oskari if needed.

```mermaid
mindmap
  root((Oskari-based service))
    extStats[Statistical APIs]
      (PxWeb)
      (SotkaNet)
      (UNSD)
      (Custom API)
    extSDI[Spatial APIs]
      (WMS)
      (WFS)
      (OGC API features)
      (WMTS)
      (ArcGIS)
      (3D Tiles)
      (Vector tiles)
      (Bing)
```
