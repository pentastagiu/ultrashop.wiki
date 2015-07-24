- [Introduction](#introduction)
- [Overview](#overview)
- [System Requirements](#system-requirements)
- [Solr Requirements](#solr-requirements)
- [Techonogies](#techonogies)
- [Operating Environment](#operating-environment)
- [Environment usage and dependencies](#environment-usage-and-dependencies)
- [Implementation](#implementation)
  - [Layers](#layers)
    - [DAO implementation](#dao-implementation)
    - [Service implementation](#service-implementation)
    - [Bean implementation - first aproach](#bean-implementation---first-aproach)
    - [Web Services - current aproach](#web-services---current-aproach)
  - [Search engine](#search-engine)
  - [Content delivery network](#content-delivery-network)
    - [Model implementation](#model-implementation)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Introduction #

The purpose of this document is to present the technical specifications of the “ultraShop” module that acts like an e-commerce system. "UltraShop" is an online store that contains products available for purchasing.

# Overview #

"UltraShop" is a web application that will be developped in a Java runtime environment. It will be realized using both back-end and front-end elements.

![technical4.png](https://bitbucket.org/repo/rynr4n/images/2000357776-technical4.png)

# System Requirements #

For the application to work under normal behavior, there are recommended the following requirements:

* Processor: 3.2 gigahertz (GHz) or faster
* RAM: 4 gigabyte (GB) (32-bit) or 8 GB (64-bit)
* Hard disk space: 320 GB (32-bit) or 500 GB (64-bit)

# Solr Requirements #

For the server to work in normal conditions, there are recommended the following requirements:

* RAM : 4 gigabyte(GB) or higher
* Port : 8983 unoccupied
* Hard disk space : 1 GB or higher 

# Techonogies #

The development of the "ultraShop" application is realised by the use of the following stack of technologies:

* Java Enterprise Edition
* Oracle Database 11g
* Spring Framework
* Java Server Faces Framework - first aproach
* Jersey - current aproach
* JPA Framework
* Apache Tomcat
* Sol-r
* nginx
* HTML
* CSS

# Operating Environment #

"UltraShop" will be developped in Java so it will be very cross platform compatible. End-users shouldn't have any problem connecting to it. For it to work properly the developer should have a compatible  version of Java Runtime Environment  installed on their system and an Internet Browser. 

# Environment usage and dependencies #

"UltraShop" wil be developped in Eclipse, as a Maven Web application. The project will be deployed on the Apache Tomcat  server. There will be used dependencies for data base connection, Spring  and Java Server Faces integration.

# Implementation #

## Layers ##
 The data will be stored in an Oracle  database and modeled in a multi-layer architecture.

![functionality5.png](https://bitbucket.org/repo/rynr4n/images/399181697-functionality5.png)

### DAO implementation ###

The Data  Access Object layer contains an interface for each model and extends the Spring JPA Repository interface. The JPA Repository shall be used for CRUD operations (Create, Read, Update and Delete) on the database.

### Service implementation ###

The service layer contains the business logic for the "ultraShop" application. The service is an interface, recognized as a Spring component by adnotating it with @ Service and implemented by a java class. It communicates with the DAO layer by autowiring a DAO instance. The principle is Dependency Injection.

### Bean implementation - first aproach ###

The managed bean layer is responsible for creating the graphic user interface. It comunicates  with the service layer
by creating a ManagedProperty with the name of service used. The view pages are created using JSF elements  from the Primefaces API. This was the first aproach for the business logic behind "ultraShop".

### Web Services - current aproach ###
The current aproach will produce web services that can be consumed by clients only by knowing the uniform resurce locator. It communicates with the service layer by autowiring s service instance. The principle is Dependec Injection.

## Search engine ##

The search feature will use the Sol-r server.

![solr1.png](https://bitbucket.org/repo/rynr4n/images/2134623182-solr1.png)

## Content delivery network ##

The application content will be stored on a cloud-based image management solution.  

![nginx-logo-1.png](http://i.imgur.com/RUrT6rT.png)

The images of each product are stored in the folder with name is the id of product:
![folders](http://i.imgur.com/dZBUrJO.png)



### Model implementation ###
 As mentioned before, the data is stored in an Oracle database. The connection between the database and the application is realized using the Java Persistence Application Programming Interface ( API) and the Java Persistence API Repository. The JPA framework is used to create the model of the application viewed from a database perspective. The following illustration presents the primary models and their links in the database.

![technical2.png](https://bitbucket.org/repo/rynr4n/images/3443296161-technical2.png)