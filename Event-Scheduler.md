Welcome to the Event-Scheduler wiki!
## Welcome to the cs6359-f21-project-private-repo-cs6359-f21-group9 wiki!
# Event Scheduling Platform (ESP) Iteration 3
## CS6359.001 – Object Oriented Analysis Design

### Group 9 

**Demo Video is present <a href="https://drive.google.com/file/d/1XSYxFnIjG64-Cii4jq6TWwxECAq1mr0g/view?usp=sharing"> here </a>**

### Team Name: Object Grind

![Object Grind Logo](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Object%20Grind%20Logo.png)

### Teacher-in-charge: Dr Mehra Borazjany
### Team Members: 
* Abhishek Dua 

* Mayank Kumar 

* Nihal Bhat 

* Sai Praneeha Nissankararao 

* Vivek Agrawal


![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/ESP%20logo.png)
	

***



## Summary:

Events are a crucial part of our day to day lives and a lot of event booking happens via web research and mobile phones. There are a lot of local artists who are looking for a platform and a huge local network of people who can help organizing and planning but both of them lacks the required online presence. 73% of customers nowadays prefer online booking for an event rather than an in-person meeting. To enable local artist and organizations to cater to web customers we are proposing an online Event Scheduling Platform (ESP). 

This platform provides APIs to enable business users, add business relevant data of artists and employees and their availabilities. The platform allows them to integrate custom UIs, by handling all the business data and logics. The customers can login, search and book events of their choice. They have the liberty to modify their booking as per company regulations. They will have the option to make payments directly. 

This platform has a two-model approach, one of them is the API model which will allow business customers to have custom interfaces over the existing API models that will allow them to use the backend through the platform. The other model allows a collaborative platform where users such as artists can post their availability for public viewing and customers can book/schedule the events via the provided web interface built upon the APIs. 





***





## System Type and Architectural Design
![Arcrhitectural Design](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Arch%20updated.jpeg)

We will be using REST API for this project. The acronyms REST and API stand for REpresentational State Transfer and Application Program Interface, respectively. REST is a software architecture style that specifies the principles for developing web services. RESTful web services are online services that follow the REST architectural paradigm. It provides a consistent and specified set of rules for requesting systems to access and alter online resources. The Hypertext Transfer Protocol (HTTP) is used to communicate in REST-based services (HTTP).

RESTful API Architectural Constraints: The following are six architectural restrictions that each web service must adhere to Uniform Interface, Stateless, Cacheable, Client-Server, Layered System, and Code on Demand. Since no architecture and design can be perfect, so is this one. There are a few critical design issues, constraints and limitations. The issue of centralized Data base posses a threat along with the concurrency control problems. It can only manage 10000 requests per second unless its hosted on cloud security. Moreover the custom UI requires development which is not we are focused as of now. Lastly, the platform only allows scheduling and no management.


## Functional and Non-Functional Requirements, Constraints
**Functional Requirements**
| **R#**                               | **Description** | **Priority#** |
|--------------------------------------|-----------------|---------------|
| R1                                   | The system under design, Event Scheduling Platform, shall allow a user to manage an organization. | 1 |
|                                      | R1.1 A user shall be able to create an organization. |  |
|                                      | R1.2 A user shall be able to view organization details. |  |
|                                      | R1.3 A user shall be able to update organization details. |  |
|                                      | R1.4 A user shall be able to delete an organization. |  |
| R2                                   | The system shall allow the administrative user to manage the member of staffs and customers. | 2 |
|                                      | R2.1 The system shall allow to create a user. |  |
|                                      | R2.2 The system shall allow to update user details. |  |
|                                      | R2.3 The system shall allow to delete a user. |  |
| R3                                   | The system shall allow the admin user to define the scope of an event. | 3 |
|                                      | R3.1 The system shall allow the user to create the categories for the event. |  |
|                                      | R3.2 The system shall allow the user to view the categories for the event. |  |
|                                      | R3.3 The system shall allow the user to update the categories for the event. |  |
|                                      | R3.4 The system shall allow the user to delete the categories for the event. |  |
| R4                                   | The system shall allow the admin user to manage the event. | 4 |
|                                      | R4.1 The system shall allow the admin user to create an event. |  |
|                                      | R4.2 The system shall allow the admin user to view an event. |  |
|                                      | R4.3 The system shall allow the admin user to update an event. |  |
|                                      | R4.4 The system shall allow the admin user to delete an event. |  |
| R5                                   | The system shall allow the user/customer to register and login | 5 |
|                                      | R5.1 The system shall allow the customer to register with details like name, email, password, address. |  |
|                                      | R5.2 The system allow the customer to login with email and password. |  |
|                                      | R5.3 The system shall allow the user to update name, address and password. |  |
| R6                                   | The system shall allow the user to search an event based on filters. | 6 |
| R7                                   | The system shall allow the user to manage the schedule of an event. | 7 |
|                                      | R7.1 The system shall allow the user to create a schedule. |  |
|                                      | R7.2 The system shall allow the user to view a schedule. |  |
|                                      | R7.3 The system shall allow the user to update a schedule. |  |
|                                      | R7.4 The system shall allow the user to delete a schedule. |  |
| R8                                   | The system shall allow the user to view the event history. | 8 |
|                                      | R8.1 The system shall allow the user to view the event history of the end-user. |  |
|                                      | R8.2 The system shall allow the user to view the event history of the member-of-staff. |  |
| R9                                   | The system shall allow the user to cancel a scheduled event. | 12 |
| R10                                  | The system shall allow the user to view the member-of-staffs. | 9 |
| R11                                  | The system shall allow the end-user to make a payment. | 10 |
| R12                                  | The system shall allow the end-user to view the payment history. | 11 |
| R13                                  | The system shall allow the user to provide feedback for the event scheduling. | 13 |

**Non-Functional Requirements**
| **NR#**                                  | **Description** | **Priority#** |
|------------------------------------------|-----------------|---------------|
| NR1                                      | The search response should be less than 6 seconds. | 1 |
| NR2                                      | A proper error code should be sent and failure should be handled well in an API failure. | 2 |
| NR3                                      | The system should be able to authenticate a user. | 3 |
| NR4                                      | The system should be able to accommodate different type of scheduling system | 4 |
| NR5                                      | The system should be reusable. | 5 |

**Constraints**
| **C#**                   | **Description** | **Priority#** |
|--------------------------|-----------------|---------------|
| C1                       | Maximum 10000 requests can only be handled at a time. | 1 |
| C2                       | The system cannot be used offline. | 2 |
| C3                       | The system can only run on MacOS, Windows and Linux. | 3 |
| C4                       | The system will require a minimum memory storage of 50 MB. | 4 |

## Requirement Priority Weights

![Priority Weights](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Functional%20Requirement%20Priority%20Weights.jpeg)

## Domain Modeling

**Brainstorming and Classification Results**
|Ideas | Category | Classification |
|------|----------|----------------|
| User | Noun | (C) Class |
| Name of user | “X of Y” | (A) Attribute |
| Email of user | “X of Y” | (A) Attribute |
| Role of user | “X of Y” | (A) Attribute |
| Address of user | “X of Y” | (A) Attribute |
| Manage | Transitive Verb | (AS) Association |
| Administrator | Noun | (C) Class |
| Organization | Noun | (C) Class |
| Member of Staff is a user | “X is a Y” | (I) Inheritance |
| Customer is a User | “X is a Y” | (I) Inheritance |
| Username of Customer | “X of Y” | (A) Attribute |
| Event | Noun | (C) Class |
| Location of event | “X of Y” | (A) Attribute |
| Description of event | “X of Y” | (A) Attribute |
| Capacity of event | “X of Y” | (A) Attribute |
| Availability of staff | Noun phrase | (C) Class |
| Start time of staff | “X of Y” | (A) Attribute |
| Days of staff | “X of Y” | (A) Attribute |
| End time of Staff | “X of Y” | (A) Attribute |
| Create | Transitive Verb | (AS) Association |
| Category of event | “X of Y” | (A) Attribute |
| Organization contains users | Containing expression | (AG) Aggregation |
| Organization contains events | Containing expression | (AG) Aggregation |
| Payment | Noun | (C) Class |
| Type of payment | “X of Y” | (A) Attribute |
| Amount of payment | “X of Y” | (A) Attribute |
| Search an event | Transitive Verb | (AS) Association |
| Contains | Transitive Verb | (AS) Association |
| User has the ability to make payment | Possession expression | (AS) Association |
| Posses | Transitive Verb | (AS) Association |

![Domain Model](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Domain%20Model%20updated%20(1).jpg)


## Abstract, High-level use-cases and Expanded Use-cases
Abstract use case with unique id: UC1. Create an Organization

High level use case
*	Use case: Create an organization
*	TUCBW the administrator passing organization name and organization key
*	TUCEW the administrator getting the confirmation that the organization is created successfully along with organization reference id.

Expanded Use Case: Create an organization
| Precondition: Administrator has an organization key a secret key for creating an organization |   |                                        
| ----------------------------------------------------------------------------------------------  |  ---------------------------------------------------------------------------------------------------------------------------------- |
Actor: Admin                                                                                                                           | System: Event Scheduler  |
| 1. TUCBW the administrator passing organization name and organization key.                                                              | 2. The system authenticates the request and creates the organization as requested by the administrator and returns the organization id and organization name to the administrator for confirmation. |
| 3. TUCEW the administrator getting the confirmation that the organization is created successfully along with organization reference id. |   |
| Postcondition: The administrator can add events and member of staffs to the created organization. |   |        

Abstract use case with unique id: UC2. Creating an event

High level use case
*	Use case: Create an event
*	TUCBW the admin going to the website
*	TUCEW the admin creating an event so people can sign up.

Expanded Use Case : Admin creates an event
| Pre-condition : The admin can see the user interface of the event scheduler system |   |                    
| ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------|
| Actor: Admin                                                                                            | System: Event Scheduler       |
| 1. TUCBW the admin logging into the system.                                                              | 2. The system recognizes that the user is an admin, and displays the option to create an event  |
| 3. The user clicks on the button to create a new event                                                   | 4. The system asks the admin for information about the event, such as name, description,capacity, price, Event Availability which includes start datetime, end datetime etc. |
| 5. The admin enters the name, description,capacity, price, Event Availability for a particular event. | 6. System validates data and adds the event to available events. |
| 7.TUCEW admin getting a confirmation that event is created successfully.                                |         |
| Postcondition: The admin created event is available to the users for booking.             |   |
                                                                                       

Abstract use case with unique id: UC3. Create a customer account

High level use case
*	Use case: Create a customer account
*	TUCBW the customer going to the website and clicking on register button 
*	TUCEW the customer creating an account

Expanded Use Case: Create a user account
Actor: Customer                                                                                                | System: Event Scheduler  |                                                                                            
-------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------|
| 1. TUCBW the customer going to the website and clicking on register button.                                     | 2. The system shows the login page with the option to create a new account so that new customer can create an account. |
| 3. The user clicks on the create a new account link.                                                            | 4. The system asks the customer for name, email id, username, password, billing address to create a new account.  |    
| 5. The user enters the name, email id, username, password, billing address asked by the Event Scheduler System. | 6. System validates input and creates an account for the customer.       |                                             
| 7. TUCEW user getting a confirmation that account is successfully created.     |     |                                 |                                                                                                                      
| Postcondition: The user can now login into the system with email and password.   |   |                             

Abstract use case with unique id: UC4. Login into the system

High level use case
*	Use case: login into system
*	TUCBW the customer going to the website and clicking on login button 
*	TUCEW the customer successfully login into system

Expanded Use Case: login into the system
| Precondition : The customer has an account on event scheduler platform. |    |
| ----------------------------------------------------------------------- | -------------------------------------  |
| Actor: Admin                                                            | System: Event Scheduler  |
| 1. TUCBW the customer clicking on the login button.                      | 2. The system prompts the customer for their account username and password. |
| 3. The customer enters their username and password.                    | 4. The system authenticates the account login credentials on the platform. |
| 5. TUCEW the customer gains access to the dashboard.                         |     |
| Postcondition: The user can search and register for the event.      |   |   

Abstract use case unique id: UC5. Searching for an event

High level use case
*	Use case: Search for an event
*	TUCBW the user navigates to the search box and searches for a type of event
*	TUCEW the user getting information about the events they are interested in.

Expanded Use Case: Searching for Event
| Pre-condition: The customer may or may not logged into the system.    |         |                              
| ---------------------------------------------------------------------------------------------------- | ---------------- |
| Actor: Customer                                                                                      | System: Event Scheduler |
| 1. TUCBW the customer navigates to the search box and searches for name of event                      | 2. The system responds with the list of events available with the specified keywords |
| 3. TUCEW the customer viewing the list of events based on keyword search.             |    |
| Post-condition: Now the customer can decide whether he want to register or book for an event or not. |   |

Abstract use case unique id: UC6. Book an event

High level use case
*	Use case: Book an event
*	TUCBW the customer searches for an event
*	TUCEW customer registers for an event

Expanded Use Case: Booking an Event
| Precondition: customer has logged into the system and has opened the details of required event.  |             |                  
| --------------------------------------------------------------------------------------------------------------------- | ------------- |
| Actor: customer                                                                                                       | System: Event Scheduler  |
| 1. TUCBW customer clicking on the button to book the event                                                           | 2. The system responds with the choice for selecting based on availability of the event like start date time, location for event etc |
| 3. The customer selects the available slot and provides a location for the event                                       | 4. The system validates the slots again continues to book. The system directs customers to the payment page asking for payment details like mode of payment (credit/debit) and card credentials. |
| 5. The customer enters the card credentials, verifies amount, and confirms the payments                              | 6. The system process the payment and confirms the booking sending user the confirmation. |
| 7. TUCEW the customer successfully registers for the event and receives a confirmation and details of the booking. |  |
| Postcondition: The system shows the booked event under customer booked history. |   |       



Abstract use case unique id: UC7. Update a booking

High level use case
*	Use case: Update a booking
*	TUCBW the customer searches for a booked event
*	TUCEW customer registers for the updated event
Expanded Use Case: Update a booking

| Precondition: User has logged into the system and has opened the details of booked event. |            |
| -------------------------------------------------------------------------------------                       |---------------------------------------------------------------|
| Actor: User | System: Event Scheduler |
| 1. TUCBW the user finds the event they would like to update | 2. The system reflects the option to update the booking |
| 3. The user clicks on the button to update the booking | 4. The system responds with the choice for selecting based on availability of the event like start date time, location for event etc |
| 5. The customer selects the available slot and provides location for the event | 6. The system verifies and updates the booking and returns the confirmation |
| 7. TUCEW the user successfully updates the booking and receives the updated details of the booking. |  |
| Postcondition: The system shows the updated event under user booked history in dashboard and same event is not available to others for booking. |          

Abstract use case unique id: UC8. Cancel the Booking

High level use case
*	Use case: Cancel booking
*	Delete booking
*	TUCBW the user navigating to the list of events they are hosting.
*	TUCEW the user cancel the booking for a specific event.


Expanded Use Case: Cancel Booking
| Precondition: The user has already booked an event                         |                                                                                        |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------|
| Actor: Admin User                                                            | System: Event Scheduler |
| 1. TUCBW the customer reviewing the booking details and clicking on cancel        | 2. The system responds by asking the user to confirm the cancellation of the booking. |
| 3. The user confirms the cancellation                                        | 4. The system updates the user booking information by canceling the booked event. |
| 5. TUCEW the user getting confirmation of the cancellation                   |  |
| Postcondition: The event availability of the canceled booking is shown to other customers. |
         




## Use-case Diagram
![Use-case Diagram](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/UseCase-final.jpg)

## Traceability Matrix
![Traceability matrix](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/traceability%20matrix.jpeg)




## Non-Trivial Steps Identification 

Abstract use case with unique id: UC1. Create an Organization

High level use case
*	Use case: Create an organization
*	TUCBW the administrator passing organization name and organization key
*	TUCEW the administrator getting the confirmation that the organization is created successfully along with organization reference id.

Expanded Use Case: Create an organization
| Precondition: Administrator has an organization key a secret key for creating an organization |   |                                        
| ----------------------------------------------------------------------------------------------  |  ---------------------------------------------------------------------------------------------------------------------------------- |
Actor: Admin                                                                                                                           | System: Event Scheduler  |
| 1. TUCBW the administrator passing organization name and organization key.                                                              | * 2. The system authenticates the request and creates the organization as requested by the administrator and returns the organization id and organization name to the administrator for confirmation. |
| 3. TUCEW the administrator getting the confirmation that the organization is created successfully along with organization reference id. |   |
| Postcondition: The administrator can add events and member of staffs to the created organization. |   |      

Abstract use case with unique id: UC2. Creating an event

High level use case
*	Use case: Create an event
*	TUCBW the admin going to the website
*	TUCEW the admin creating an event so people can sign up.

Expanded Use Case : Admin creates an event
| Pre-condition : The admin can see the user interface of the event scheduler system |   |                    
| ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------|
| Actor: Admin                                                                                            | System: Event Scheduler       |
| 1. TUCBW the admin logging into the system.                                                              | 2. The system recognizes that the user is an admin, and displays the option to create an event  |
| 3. The user clicks on the button to create a new event                                                   | 4. The system asks the admin for information about the event, such as name, description,capacity, price, Event Availability which includes start datetime, end datetime etc. |
| 5. The admin enters the name, description,capacity, price, Event Availability for a particular event. | * 6. System validates data and adds the event to available events. |
| 7.TUCEW admin getting a confirmation that event is created successfully.                                |         |
| Postcondition: The admin created event is available to the users for booking.             |   |                                                                                         

Abstract use case with unique id: UC3. Create a customer account

High level use case
*	Use case: Create a customer account
*	TUCBW the customer going to the website and clicking on register button 
*	TUCEW the customer creating an account

Expanded Use Case: Create a user account
Actor: Customer                                                                                                | System: Event Scheduler  |                                                                                            
-------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------|
| 1. TUCBW the customer going to the website and clicking on register button.                                     | 2. The system shows the login page with the option to create a new account so that new customer can create an account. |
| 3. The user clicks on the create a new account link.                                                            | 4. The system asks the customer for name, email id, username, password, billing address to create a new account.  |    
| 5. The user enters the name, email id, username, password, billing address asked by the Event Scheduler System. | * 6. System validates input and creates an account for the customer.       |                                             
| 7. TUCEW user getting a confirmation that account is successfully created.     |     |                                 |                                                                                                                      
| Postcondition: The user can now login into the system with email and password.   |   |                             

Abstract use case with unique id: UC4. Login into the system

High level use case
*	Use case: login into system
*	TUCBW the customer going to the website and clicking on login button 
*	TUCEW the customer successfully login into system

Expanded Use Case: login into the system
| Precondition : The customer has an account on event scheduler platform. |    |
| ----------------------------------------------------------------------- | -------------------------------------  |
| Actor: Admin                                                            | System: Event Scheduler  |
| 1. TUCBW the customer clicking on the login button.                      | 2. The system prompts the customer for their account username and password. |
| 3. The customer enters their username and password.                    | * 4. The system authenticates the account login credentials on the platform. |
| 5. TUCEW the customer gains access to the dashboard.                         |     |
| Postcondition: The user can search and register for the event.      |   |   


Abstract use case unique id: UC5. Searching for an event

High level use case
*	Use case: Search for an event
*	TUCBW the user navigates to the search box and searches for a type of event
*	TUCEW the user getting information about the events they are interested in.

Expanded Use Case: Searching for Event
| Pre-condition: The customer may or may not logged into the system.    |         |                              
| ---------------------------------------------------------------------------------------------------- | ---------------- |
| Actor: Customer                                                                                      | System: Event Scheduler |
| 1. TUCBW the customer navigates to the search box and searches for name of event                      | * 2. The system responds with the list of events available with the specified keywords |
| 3. TUCEW the customer viewing the list of events based on keyword search.             |    |
| Post-condition: Now the customer can decide whether he want to register or book for an event or not. |   |

Abstract use case unique id: UC6. Book an event

High level use case
*	Use case: Book an event
*	TUCBW the customer searches for an event
*	TUCEW customer registers for an event

Expanded Use Case: Booking an Event
| Precondition: customer has logged into the system and has opened the details of required event.  |             |                  
| --------------------------------------------------------------------------------------------------------------------- | ------------- |
| Actor: customer                                                                                                       | System: Event Scheduler  |
| 1. TUCBW customer clicking on the button to book the event                                                           | * 2. The system responds with the choice for selecting based on availability of the event like start date time, location for event etc |
| 3. The customer selects the available slot and provides a location for the event                                       | * 4. The system validates the slots again continues to book. The system directs customers to the payment page asking for payment details like mode of payment (credit/debit) and card credentials. |
| 5. The customer enters the card credentials, verifies amount, and confirms the payments                              | * 6. The system process the payment and confirms the booking sending user the confirmation. |
| 7. TUCEW the customer successfully registers for the event and receives a confirmation and details of the booking. |  |
| Postcondition: The system shows the booked event under customer booked history. |   |       



Abstract use case unique id: UC7. Update a booking

High level use case
*	Use case: Update a booking
*	TUCBW the customer searches for a booked event
*	TUCEW customer registers for the updated event
Expanded Use Case: Update a booking

| Precondition: User has logged into the system and has opened the details of booked event. |            |
| -------------------------------------------------------------------------------------                       |---------------------------------------------------------------|
| Actor: User | System: Event Scheduler |
| 1. TUCBW the user finds the event they would like to update | 2. The system reflects the option to update the booking |
| 3. The user clicks on the button to update the booking | * 4. The system responds with the choice for selecting based on availability of the event like start date time, location for event etc |
| 5. The customer selects the available slot and provides location for the event | * 6. The system verifies and updates the booking and returns the confirmation |
| 7. TUCEW the user successfully updates the booking and receives the updated details of the booking. |  |
| Postcondition: The system shows the updated event under user booked history in dashboard and same event is not available to others for booking. |          

Abstract use case unique id: UC8. Cancel the Booking

High level use case
*	Use case: Cancel booking
*	Delete booking
*	TUCBW the user navigating to the list of events they are hosting.
*	TUCEW the user cancel the booking for a specific event.


Expanded Use Case: Cancel Booking
| Precondition: The user has already booked an event                         |                                                                                        |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------|
| Actor: Admin User                                                            | System: Event Scheduler |
| 1. TUCBW the customer reviewing the booking details and clicking on cancel        | 2. The system responds by asking the user to confirm the cancellation of the booking. |
| 3. The user confirms the cancellation                                        | * 4. The system updates the user booking information by canceling the booked event. |
| 5. TUCEW the user getting confirmation of the cancellation                   |  |
| Postcondition: The event availability of the canceled booking is shown to other customers. |
         





&ast; Non-trivial 


***

## Design Sequence Diagrams

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20create%20an%20organization.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20create%20an%20event.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20create%20customer%20account.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20login.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-Seq:%20search%20event.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20book%20an%20event.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20make%20a%20payment.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20view%20an%20event.jpg)


![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-seq:%20update%20a%20booking.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/Seq%20updated%20(2)-Seq:%20Cancel%20event.jpg)

## Design Class Diagram

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/final%20ooad-package.jpg)

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/final%20ooad-dcd.jpg)


## Explanation of GRASP Patterns

* Creator
  * A class A is assigned the responsibility of creating a new class B if it completely aggregates B, A records B, A closely uses B, or A has the intializing data for B that will be passed to B when created.
  * We used the Creator pattern as the PaymentAPI creates PaymentOrder objects, and the EventScheduleService creates EventBooking object. Since these classes contain the information needed to create the new classes, they are the Creator. This increases modularity and increases cohesion. The Data Source Factories like Event Data Source Factory, Customer Data Source Factory, etc will create instances of adaptors. 
* Controller
  * Creating a class that is responsible for receiving or handling the event and generating the operation. It either represents the overall system or root object, or represents an use case scenaio within which the system event occurs.
  * All service objects, PaymentService, EventsService, and EventScheduleService, are controllers. They decouple the APIs from business logic models and database. Having these service objects help create stupid objects that know how to do only 1 job. This allows low coupling and high cohesion.
* Information Expert
  * Assigning a responsibility to the class that has the information needed to fulfill it.
  * The Database manager is an information expert, as our database contains adapters to get data from multiple sources. Whenever a class needs to get access to data, it can call DBManager to handle database operations. This allows for decreased coupling and high cohesion, as well as avoiding unnecessary availability of information. 
  * The Event object is an information expert of Event Availability and The Event Booking object is an information expert of Payment. 
* Low Coupling
  * Making classes with responsibilities such that there is low dependency, low change impact, and increased reuse between classes. 
  * Our APIs, PaymentAPI, EventsScheduleAPI, EventsAPI, are interfaces to minimize coupling. With interfaces, we can populate the functions in other classes to easily change business logic of APIs without impacting the end user contract. This also increases cohesion. Database adaptors have interfaces created by factories from the APIs. 
* High Cohesion
  * Assigning strongly related responsibilities to an object. If the system has objects that are focused, understandable, and manageable, it has high cohesion.
  * As mentioned above, the API classes are interfaces used to handle/validate data, the Service classes, PaymentService, EventsService, EventScheduleService, sends requests to abstract and encapsulated classes. The Model classes, Organization, EventSchedule, Event, User, Customer, MemberOfStaff, StaffAvilability, Payment, EventAvailability, encapsulates the business logic called by the Service. EventAPI only handles events, EventService only handles event requests, and EventModel only contains information about the Event. The EventSchedule handles only schedule requests, and so on. Each class has individual responsibilities, reducing coupling and increasing cohesion. 
* Polymorphism
  * If the behavior of alternatives differ, then assign responsibilities for the behavior using polymorphic operations. Overall, if the responsibilities for the subclass is different than the superclass, override the function to make it match the desired responsibility.
  * APIs are interfaces which are implemented for a certain Scheduling System using API Implementation classes. The functionality is low coupled and can be easily replaced or extended using polymorphism. Also, the DBManager class is actually an adapter implementation of database allowing us to get data from multiple locations if necessary, using polymorphism. The User class is also polymorphic in nature as it contains Members OF Staff and Customer. 
* Pure Fabrication
  * Class that does not represent a concept in the problem domain. It is made to have low coupling, high cohesion, and reuse of potential derived class. It is also called a service class.
  * Instead of using a single controller class to handle the routing of business logic, we divided into multiple services(controllers). This is to reduce bloating of the controller classes, and the services are based on the use cases and actors to solve the specific problem domain and allow reuse. There are two levels, Use-case based and Role Based to avoid bloating
* Indirection
  * The indirection pattern supports low coupling and reuses potential between two elements by assigning the responsibility of mediation between them to an intermediate object. This ensures that coupling between them remains low.
  * The service classes also supports indirection by assigning responsibilities to models or calling the right database adapter to get the data. To search for an event, you would first go to the EventsAPI. From there, it would call the EventService which then calls the DBManager to ask the database adapter for information of the available events. The database returns the list of available events, which gets sent back to the EventsAPI. All the services like Event Service, Customer Service and factories like, Customer Data Source Fcatory are example of indirection. 
* Protected Variations
  * Indentifying points of predicted variation or instability, and assign responsibilities to create a stable interface. Avoiding talking to infamiliar objects or a chain of method calls is key, as this will send a message to a distant object.
  * Our APIs are interfaces, providing low coupled design and replaceable business logic using polymorphism. Additionally, our database consists of adapters and abstract classes allowing to fetch data from multiple sources. This low coupling provides stable interfaces with flexible business logic. This makes sure that no infamiliar objects are added to the chain of command.

## Explanation of GOF Patterns

* Facade Pattern 
  * Facade is a structural design pattern that provides a simplified interface to a library, a framework, or any other complex set of classes.
  * All the APIs like Events API, Customer API, Member of Staff API, etc., and all the services like Event Service, Customer Service, Organization Service, etc. forms the Facade Pattern.

* Adaptor Pattern 
  * Adapter is a structural design pattern that allows objects with incompatible interfaces to collaborate.
  * DB Manager consists of Data Sources like Event Data Source which is an Adaptor to the underlined database and it consists of Data Source Factory like Customer Data Source Factory to create adaptor Objects. 

* Singleton Pattern
  * Singleton is a creational design pattern that lets you ensure that a class has only one instance while providing a global access point to this instance.
  * All the services like Customer Service, Organization Service, Payment Service, etc., and, all the factories like Event Data Source Factory, etc. are examples of Singleton Design Pattern. 

* Factory Pattern
  * Factory pattern is a creational design pattern that creates an object without exposing the creation logic to the client and refers to the newly created object using a common interface.
  * The individual database also consists of a data source interface, respective SQL implementation and a factory which creates instance of concrete class for implementation of respective data source. The factory class is singleton.

* Template Pattern
  * Template Method is a behavioral design pattern that defines the skeleton of an algorithm in the superclass but lets subclasses override specific steps of the algorithm without changing its structure.
  * The individual database also consists of an MYSQL data source which acts as a Template for all SQL data sources. 



## Unit Test Coverage

![](https://github.com/UTDClassroom/cs6359-f21-project-private-repo-cs6359-f21-group9/blob/main/images/unit%20test%20coverage.jpeg)

The coverage we got is 68%. We have excluded all the getters and setters or we could have achieved a 90% coverage.

  