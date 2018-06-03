<link rel="stylesheet" href="https://use.fontawesome.com/releases/v5.0.13/css/all.css" integrity="sha384-DNOHZ68U8hZfKXOrtjWvjxusGo9WQnrNx2sqG0tfsghAvtVlRW3tvkXWZh58N9jp" crossorigin="anonymous">

The `Emmaliya.Web` namespace is the namespace for all web application-specific classes and interfaces in the Emmaliya framework.

## Classes

Class | Description
:-----|:-----------|
[AddScriptAttribute](Emmaliya_Web_AddScriptAttribute) | Allows developers to easily have cache-busting references to script files included with their pages.
[Application](Emmaliya_Web_Application) | The base class (inheriting from IHttpApplication) that Emmaliya framework web applications inherit from.



* AddScriptAttribute class - Allows developers to easily have cache-busting references to script files included with their pages.
* Application class - The base class (inheriting from IHttpApplication) that Emmaliya framework web applications inherit from.
* AsyncHelper class - An internal class for generating client-side script to invoke asynchronous methods and for execute methods when a request comes in.
* AsyncMethodAttribute class - Used to identify which methods are to be exposed as invokable from client-side script.
* ClientResource class - An internal class for collecting and ordering script and style external and inline references.
* EmmaliyaScriptHandler class - An internal class for producing the emmaliya.js script used to drive the client-side engine.
* HttpHandlerRouteHandler class - A class and extensions to allow for mapping of routes to objects that implement the IHttpHandler interface (such as `RouteHandler`).
* IdentityUser class - A simple implementation of `IUser` that wraps the `System.Web.HttpContext.Current.User` object.
* MasterPage class - A base class for all MasterPage objects in your web application.
* Page class - A base class for all Page objects in your web application.
* RouteAttribute class - Used to map routes to the specific endpoints.
* RouteHandler class - An implementer of `IHttpHandler` that extends it with Emmaliya framework object support.

## Interfaces
* IUser interface - An interface to define the basic methods and properties of a user in an Emmaliya framework application.