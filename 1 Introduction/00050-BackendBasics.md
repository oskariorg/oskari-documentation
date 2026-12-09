## Backend - Basics

This chapter provides an overview of the Oskari backend - the server side of the application. If you want to learn more, see "[Server application](../4%20Server%20application/00010-ServerApplication.md)".

The backend functionality of the platform is implemented with controllers from the Spring Framework and can be easily extended to handle new functionality. The Spring layer on top is also very light and could be replaced with another framework if needed.

The server-side codebase can be divided into two parts:
- your own application that can be customized for a specific need, for example built from `sample-server-extension`
- `oskari-server` as a library of Maven modules

### Backend structure

The Java webapp archive (war-file) for the Oskari backend is packaged as `oskari-map.war` in [`sample-server-extension`](https://github.com/oskariorg/sample-server-extension) (the `webapp-map` Maven module).

The webapp handles most of the server-side functionality, but needs little code of its own because it uses the Maven modules from `oskari-server`. The layered architecture of these modules is described in [Maven modules](../4%20Server%20application/00020-MavenModules.md).

The webapp is extensible and you can add more Maven modules from `oskari-server` or remove ones you don't need to adjust the functionalities your app requires. It is also very easy to add more handlers/controllers for any application-specific needs when creating your own geoportal/web mapping application.

The `sample-server-extension` template repository has Maven modules for an example setup with:

- `app-resources` (has initial database data and migrations for the application)
- `app-specific-code` (has a "Hello World" request/action handler as an example of app-specific code)
- `webapp-map` (uses the other two modules and packages everything up in a Java war-file)

### Server-side libraries and technologies

The Oskari backend uses the following libraries and technologies:

* Tomcat/Jetty or similar as the Java servlet container
* PostgreSQL (database, see [Setup database](../2%20Setup%20instructions/00020-SetupDatabase.md) for supported versions)
* PostGIS (spatial data extension for PostgreSQL)
* Redis (for caching and communication in a clustered server environment)

Based on your needs, you can extend your setup by adding components like these in front of the Oskari backend:

* HAProxy (proxy, load balancer)
* Apache HTTPD (proxy, load balancer)
* nginx (proxy, load balancer)
* F5 load balancer

Using Apache HTTPD or nginx to serve the static frontend application and pass other requests to Tomcat/Jetty is a popular choice.

### Server-side source code

You can find the Oskari backend source code in the [`oskari-server`](https://github.com/oskariorg/oskari-server) repository.

Note that `oskari-server` doesn't include a runnable webapp. This reduces forking, as webapps are usually (heavily) customized to each application's requirements.

You can start your server customization with the [`sample-server-extension`](https://github.com/oskariorg/sample-server-extension) template repository.
