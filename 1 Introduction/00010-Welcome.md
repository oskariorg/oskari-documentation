# Welcome

## Introduction to Oskari

Welcome to Oskari's documentation!

Oskari is an open source Web Map Framework. The aim of Oskari is to help organizations create better map applications to be used on web browsers and mobile devices. Oskari supports the EU's INSPIRE directive and OGC standards.

Oskari enables you to create a map service that is either a full-blown geoportal, a highly customized embedded map or something in between. See [use cases](https://oskari.org/discover/use-cases).

Oskari's appearance, UI and [functionalities](https://oskari.org/discover/functionalities) are customizable. Oskari is easily extendable and allows adding application specific functionalities.

As an open source project, Oskari is developed together. The development is coordinated by the National Land Survey of Finland. Oskari is dual-licensed [MIT](https://github.com/oskariorg/oskari-frontend/blob/master/LICENSE.MIT) / [EUPL 1.1](https://github.com/oskariorg/oskari-frontend/blob/master/LICENSE.EUPL-11.pdf).

Oskari's GitHub repositories can be found under https://github.com/oskariorg with the main ones being:

- [sample-application](https://github.com/oskariorg/sample-application)
- [sample-server-extension](https://github.com/oskariorg/sample-server-extension)
- [oskari-frontend](https://github.com/oskariorg/oskari-frontend)
- [oskari-server](https://github.com/oskariorg/oskari-server)
- [oskari-documentation](https://github.com/oskariorg/oskari-documentation)

The template repositories, `sample-application` (Oskari's frontend) and `sample-server-extension` (Oskari's backend), can be used for generating your own customized Oskari-based applications. If you are not developing Oskari itself but creating an Oskari-based application, these repositories are for you. 

If you want to see how Oskari works, how the framework/library/common functionalities are implemented or contribute code to Oskari, take a look at the `oskari-frontend` and `oskari-server` repositories. 

The `oskari-documentation` repository contains the documentation content that is shown on oskari.org (like this page). We recommend viewing the content on oskari.org, as some links won't work when viewed on GitHub. **The GitHub issue tracking for the application and the documentation is centralized under oskari-documentation.**

Note that the documentation is a work in progress and is being updated. If you find outdated information, notice that something is missing or that some sections could be improved, let us know by creating an issue on GitHub or a pull request to the aforementioned [Oskari documentation repository](https://github.com/oskariorg/oskari-documentation).

If you have further questions or need help with your Oskari instance, see:
* [Contribute page](https://oskari.org/contribute/)
* [FAQ page](https://oskari.org/faq/)
* [Gitter chat](https://gitter.im/oskariorg/chat)
* [The Oskari-user mailing list](https://lists.osgeo.org/mailman/listinfo/oskari-user)

### Technical overview

Here is a brief technical overview of Oskari. More information about the browser-based frontend and the server-side backend can be found in sections [3 Frontend framework](../3%20Frontend%20framework/00010-ApplicationFunctionality.md) and [4 Server application](../4%20Server%20application/00010-ServerApplication.md).

Oskari has a separate frontend and backend that combine into an Oskari-based service.

**Oskari's frontend** is a JavaScript-based collection of "bundles". A bundle in Oskari is a technical term used to describe a frontend code package that implements a specific functionality. Developers can easily use the bundles to mix and match different functionalities and used as building blocks for their own Oskari-based application. The frontend's GitHub repository can be found [here](https://github.com/oskariorg/oskari-frontend).

**The Oskari backend** is a Java web application built with Maven that can be deployed to a Java Servlet container like Tomcat or Jetty. It is implemented [in the `oskari-server` repository](https://github.com/oskariorg/oskari-server) and consists of Maven modules that can be used as building blocks for Oskari-based webapps. Oskari.org provides a Maven repository as an easy way to use these in Oskari-based applications.

**`sample-server-extension`** is a template repository that can be used to quickly start working on **a customized backend** for an Oskari-based service. It can be found [here](https://github.com/oskariorg/sample-server-extension).

**`sample-application`** is a Single Page Application (SPA) that uses the bundles from `oskari-frontend` for creating an Oskari-based application. It is a template repository that can be used to quickly start working on **a customized application frontend** and can be found [here](https://github.com/oskariorg/sample-application).

The template repositories are meant to be used as starting points for creating an Oskari-based service with your own selection of functionalities, data, users, layout, colors and other customizations. These can also be used to add new service specific functionalities without forking the Oskari codebase.

Besides the frontend and backend, Oskari requires a [PostgreSQL/PostGIS database](../2%20Setup%20instructions/00020-SetupDatabase.md). For caching and for messaging in clustered environments, Oskari uses Redis. Oskari is built to take advantage of a spatial data infrastructure and uses data from standard OGC services.

The data displayed on the Oskari map service is fetched from APIs. Previous versions of Oskari required a GeoServer installation for handling user-generated data, and even though many organizations that use Oskari have a GeoServer instance, too, Oskari does not require it anymore.

There are also **unofficial Oskari bundles created by the Oskari community** [here](https://github.com/oskariorg/oskari-frontend-contrib). These add further functionalities to the Oskari application.

### Requirements for developing Oskari (frontend and backend)

Next we'll go through three themes: 
* what kind of development experience helps when developing Oskari
* where the changes should be made (frontend or backend) and 
* what the basic requirements for developing Oskari are (what skills / technologies one should have)

**What kind of development experience is beneficial with Oskari?** Oskari consists of a Java web application running on the server with an SPA JavaScript frontend for the browser, so working with web applications or similar projects helps in understanding how Oskari works. 

Enabling and disabling functionalities for an Oskari-based service requires less knowledge about coding, but still requires compiling code. It's possible to both develop new functionalities for an Oskari-based application for custom requirements and/or improve existing functionalities in Oskari. Pull requests on GitHub to the Oskari core repositories are welcome.

**I want to do X, do I need to make changes to the frontend or the backend?** As a rule of thumb:
- If you want to add new user-interface elements to your application, you need to develop **the frontend**.
- If those user-interface elements need to access something on the server, you might need to make changes to **the backend**.
- If you want to enable or disable functionalities that are provided in Oskari, you should make changes to both **the backend** (configuration of functionalities to use) and **the frontend** (to package in or remove code that is sent to the browser), but this is usually fairly simple copy/pasting of existing code samples.
- If you want to customize the way Oskari looks, Oskari supports theming that is represented as JSON on **the backend**. However, you might want to tweak some settings on **the frontend** as well, depending on the requirements.

**Basic requirements for developing Oskari:**
- Version management: Git
- Frontend: JavaScript, HTML, CSS, SCSS, React, OpenLayers
- Backend: Java, PostgreSQL (with PostGIS for user-generated data), Redis, Tomcat(/Jetty or similar)
- Build infrastructure & tests: Maven/JUnit for the backend, Webpack/Jest for the frontend
- Basic understanding of the following software: PostGIS, Tomcat(/Jetty or similar), Redis, nginx(/Apache HTTPD or similar)
- Understanding of OGC standards: WMS, WMTS, WFS, WCS

If you are planning to develop Oskari, don't hesitate to [contact NLS FI](https://oskari.org/contribute) right at the start. The coordinators from NLS are willing to guide your work and give general guidelines for development work. Remember **to always document your work** and please use the official Oskari documentation as a reference for your own documentation. 

As an open source project, Oskari requires the contribution of the community that uses it, so if you fix something or develop something new, please make pull requests to the main Oskari repositories, too.