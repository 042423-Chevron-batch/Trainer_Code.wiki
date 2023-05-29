# Project 1: Store Application
DUE: June 9th, 2023  
Instructors: Mark Moore, Juniper Song, Jonathan de la Cruz

***

You will be creating a ASP.NET Core API to support a front-end store website. This website will provide all the same functionality that was required for your P1 project.  
You will create a Front-End Angular user interface (UI) and an API back-end that allows the user to:  
1. register and log in,  
2. choose a store from a list of locations,  
3. view all the available products of that store,  
4. fill a cart with user-chosen products,  
5. choose the quantity of each product,    
6. check out.
7. view all orders from a store.
8. View all the logged in users' previous orders from any one store.
9. Log out.

NOTE:  
* The user will be able to view details of only their own past orders.  
* The user will be able to view a history of ALL orders of any ONE specific location at a time.  
* Upon log-out, the program will allow another user to log in.  
* You will use SOLID, DRY, and OOP principles.  
* We will be looking for logical modularization of methods and classes in the API and in the Angular FE. 


## Design
* You will refactor your console P1 project to use a .NET WebAPI for all communication from the Angular Front-End.
* For specifics about the design of the API, see P1 requirements.

## testing
* at least 10 Xunit unit tests
* at least 10 Jasmine (Angular testing) unit tests

## user interface
* interactive Single-Page Application written in Angualar
* allows the user to fulfill all requirements of the API