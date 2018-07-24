# Welcome to the Oragon.Contexts wiki!

This project was created from original Oragon Architecture, a monolith architectural framework. A small peace of project are adressing on this project and some others on [github.com/Oragon](https://github.com/Oragon).


**Legend**
> :x: Didn't Work

> :exclamation: Working with issues

> :grey_question: Unknow

> :grey_exclamation: Not Implemented

> :heavy_check_mark: Ok, working fine

# Projects


## Oragon.Contexts

Inheritable cascading complex contexts abstraction.

**Features**

:heavy_check_mark: Sync Support

:grey_question: Async Support (Need tests)

## Oragon.Contexts.ExceptionHandling

**Features**

:heavy_check_mark: General Exception Handling 

:heavy_check_mark: Custom Exception Types

:heavy_check_mark: Handle UndefinedException

:heavy_check_mark: [Oragon.Logging](https://github.com/Oragon/Oragon.Logging) Integration

:heavy_check_mark: Handle Strategy - BreakOnException

:heavy_check_mark: Handle Strategy - ContinueRunning

:grey_exclamation: WCF Faults (removed)

## Oragon.Contexts.NHibernate

**Features**

:heavy_check_mark: Read

:heavy_check_mark: Write

:heavy_check_mark: Linq

:heavy_check_mark: QueryOver

:grey_question: Caching

:grey_question: NHibernateContractResolver

:heavy_check_mark: Transactions

:grey_question: Elevate To System Transactions If Required

:grey_question: Isolation Levels

:grey_question: Lazy Loading

:grey_question: Eager Loading

:grey_exclamation: NHConfigFileConnectionStringDiscoverer (to be removed) 

## Oragon.Contexts.FluentNHibernate

:heavy_check_mark: SQL Server - **Windows**

:heavy_check_mark: SQL Server - **Docker**

:grey_question: MySQL / MariaDB - **Windows**

:grey_question: MySQL / MariaDB - **Docker**

:grey_question: DB2 - **Windows**

:grey_question: DB2 - **Docker**

:grey_question: Oracle - **Windows**

:grey_question: Oracle - **Docker**

:heavy_check_mark: 1 x N

:heavy_check_mark: N x 1

:grey_question: 1 x 1

:heavy_check_mark: N x N
