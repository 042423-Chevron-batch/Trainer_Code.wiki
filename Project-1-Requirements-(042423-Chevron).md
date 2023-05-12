# Project 1: Store Application
DUE: May 22th, 2023  
Instructors: Mark Moore, Juniper Song, Jonathan de la Cruz

***

You will be creating a console "Store Application" for a chain store of your choosing (i.e. a chain of grocery stores, a chain of jewelry stores, clothing, skateboards, etc).  
You will have a console user interface (UI) that allows the user to:   
1. log in,  
2. choose a store from a list of locations,  
3. view all the available products of that store,  
4. fill a cart with a user-chosen product,  
5. choose the number of products,    
6. check out.

NOTE:  
* The user will be able to view details of only their own past orders.  
* The user will be able to view a history of ALL orders of any ONE specific location at a time.  
* You do not need to include an admin access.  
* Any user can do/view the above.  
* Upon log-out, the program will not quit but allow another user to log in.  
* Only on the log-in page there will be the option to quit the program.
* You will use SOLID, DRY, and OOP principles.  
* We will be looking for logical modularization of methods and classes. 

## Functionality
* Place orders to store locations for customers.
* Add a new customer.
* Search customers by name.
* Display details of an order.
* Display all order history of a store location.
* Display all order history of a customer.
* Input validation.
* Exception handling.
* "Persist" data to a DB. This means you cannot hard-code data or save it in the app while it's running.
* (+5 pts): Order history can be sorted by earliest, latest, cheapest, most expensive.
* (+5 pts): Get a suggested order for a customer based on his order history.
* (+5 pts): Display some statistics based on order history.

## Design
* Use ADO.NET for communication with the DB.
* Use a DB in third normal form.
* Use the minimum accessibility for classes and their fields and properties.
* Implement input validation.
* Define and use interfaces for all classes.
* Implement the Repository Design Pattern.

### Business Logic
* The Business Layer consists of two library projects.  
** One that contains all business code.
** One that contains Database access (ADO.NET) code.
* I preferOne library project that contains domain classes (customer, order, store, product, etc.)
* Separate library project for Db Access (more details below)
* Documentation with `<summary>` XML comments on all public types and members (including: `<params>` and `<return>`)

#### customer
* has ID number, first name, last name, etc.
* (optional: has a default store location to order from)

#### order
* has a store location
* has a customer
* has an order time for when the order was placed
* can contain multiple different products in the same order
* rejects orders with unreasonably high product quantities
* (optional: some additional business rules, like special deals)

#### location
* has an inventory
* inventory decreases when orders are accepted
* rejects orders that cannot be fulfilled with remaining inventory
* (+5 pts): for at least one product, more than one inventory item decrements when ordering that product

#### product
* has a name
* has price
* has a description

### user interface (THIS IS A LOW-PRIORITY COMPONENT. It will be replaced when we move to project 2)
* interactive console application
* has only display and input related code

### data access (recommended)
* class library
* contains data access logic (ADO.NET) but no business logic

### testing
* at least 10 unit tests
* focus on unit testing the business logic
* testing the console app is low priority because it will be replaced with a graphical UI later.