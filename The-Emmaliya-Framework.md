# Framework overview

Emmaliya is a framework for ASP.NET web applications designed around streamlining the development process for small-to-enterprise-level systems. Full-stack developers are considered the target audience, as they will likely get the most value out of this. This has evolved over the past 15 years of ASP.NET development building frameworks for enterprises with multiple web applications.

The philosophy of Emmaliya is simple: take the stuff that makes sense from the best of the available frameworks, and package it in a logical way to allow for rapid application development without having to wrap your head around a million different confusing layers. The following are the fundamental philosophies driving Emmaliya's development:

## Endpoints are the logical unit of development
Endpoints in Emmaliya are defined as resources accessible by a single URL (typically pages, or [RouteHandlers](Emmaliya.Web.RouteHandler)).

## Obvious over opaque
Under construction.

## SQL is good
As a single developer on most projects, one of the most annoying philosophies I've come across is that SQL can only exist in stored procedures. Not only is this a whole extra step in terms of development, it heavily limits your ability to construct dynamic SQL (and _yes_, there are times when you _need_ to dynamically construct it).

The DatabaseQuery object is designed to provide quick and easy access to the database and manipulate the results a variety of ways.

## Database objects only when you need them
Since most of your queries will be written using straight SQL, the only value in having classes for database objects is when you have objects you want the user to edit. The [Table](Emmaliya.Database.Sql.Table) class provides a quick wrapper for CRUD operations and data validation.

## AJAX out-of-the-box
Nobody uses PostBack any more, and having to roll your own method of wiring up AJAX calls is time consuming. Emmaliya comes with AJAX support for any element that has the `data-emma-source` attribute set.

## Security everywhere
The [AccessAttribute](Emmaliya.AccessAttribute) class can be applied to any endpoint (pages or route handlers), AsyncMethod, Table, or Column, and the framework ensures that only users with the right permissions will even be aware they exist, let alone be allowed to invoke them.
