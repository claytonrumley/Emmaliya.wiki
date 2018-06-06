The `Emmaliya.Web` namespace contains all web application-specific classes and interfaces in the Emmaliya framework.

## Classes

Class | Description
:-----|:-----------|
[AddScriptAttribute](Emmaliya.Web.AddScriptAttribute) | Allows developers to easily have cache-busting references to script files included with their pages.
[Application](Emmaliya.Web.Application) | The base class (inheriting from IHttpApplication) that Emmaliya framework web applications inherit from.
[AsyncHelper](Emmaliya.Web.AsyncHelper) | An internal class for generating client-side script to invoke asynchronous methods and for execute methods when a request comes in.
[AsyncMethodAttribute](Emmaliya.Web.AsyncMethodAttribute) | Used to identify which methods are to be exposed as invokable from client-side script.
[ClientResource](Emmaliya.Web.ClientResource) | An internal class for collecting and ordering script and style external and inline references.
[EmmaliyaScriptHandler](Emmaliya.Web.EmmaliyaScriptHandler) | An internal class for producing the emmaliya.js script used to drive the client-side engine.
[HttpHandlerRouteHandler](Emmaliya.Web.HttpHandlerRouteHandler) | A class and extensions to allow for mapping of routes to objects that implement the IHttpHandler interface (such as [RouteHandler](Emmaliya.Web.RouteHandler)).
[IdentityUser](Emmaliya.Web.IdentityUser) | A simple implementation of [IUser](Emmaliya.IUser) that wraps the `System.Web.HttpContext.Current.User` object.
[MasterPage](Emmaliya.Web.MasterPage) | A base class for all MasterPage objects in your web application.
[Page](Emmaliya.Web.Page) | A base class for all Page objects in your web application.
[RouteAttribute](Emmaliya.Web.RouteAttribute) | Used to map routes to the specific endpoints.
[RouteHandler](Emmaliya.Web.RouteHandler) | An implementer of `IHttpHandler` that extends it with Emmaliya framework object support.

## Interfaces

Interface | Description
:---------|:-----------|
[IUser](Emmaliya.Web.IUser) | An interface to define the basic methods and properties of a user in an Emmaliya framework application.