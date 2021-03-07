                                                    ## **CREST-HR DOCUMENTATION**

**Project Setup:**
Deployment Tool: WildFly 10 JavaEE Container
Database: PostgreSQL
Browser requests are forwarded to the backend API using a reverse-proxy managed by traefik (https://github.com/containous/traefik).
The application is developed in MacOS System.
Installed Docker in MacOS and started Docker service.

After making necessary changes:
✓ Ran docker-compose up to spin up the services.
✓ Ran Maven install (mvn clean install) which created .war file and uploaded to deployments in wildfly.
✓ Accessed application and tested in http://localhost.

**Changes implemented:**

**Department Service:**
Annotated the class with TransactionManagementType.CONTAINER since we are running inside a wildfly container

1.	Create():
	* Annotated Method with TransactionAttribute.REQUIRES_NEW so that every operation will be executed a separate transaction and does not interfere with existing transaction to avoid corruption between threads.
        * Used enityManager persist() method to save the new Department and return the created Department.
•	Request: Accepts Department entity.
•	Response:
o	If successful, returns created Department entity with statusText OK and code 200 and displays the newly created Department in the list of Departments.
o	Else, returns response with status text INTERNAL SERVER ERROR and code 500 with response text specifying department not created. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot.

2.	Update():
	Annotated method with TransactionAttribute.REQUIRES_NEW type.
	Used entitymanager find() method to get the existingDepartment with given input id and perform merge operation only if existingDepartment is not null. 
•	Request: Accepts Department entity, and Long id.
•	Response: 
o	If successful, returns updated Department entity with statusText OK and code 200.
o	Else, returns response with status text INTERNAL SERVER ERROR and code 500 with response text specifying department not updated with id. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot. 

3.	FindById():
	Used entityManager find() method to get department by given id and throw NoResultException if the entity with given id does not exist which will be handled in the front-end to display error message. 
•	Request: Accepts Long id.
•	Response: 
o	If successful, returns Department entity with statusText OK and code 200.
o	Else, returns response with status text NOT FOUND and code 404 with response text specifying department not found. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot.

4.	ListAll():
	Created a TypedQuery to get the result list. 
	If the starting position and maxresult parameters are provided, then we will be setting FirstResult of TypedQuery to given startingPosition and maxResults of TypedQuery to given maxPosition to retrieve list of employees from given index and limit by maxResult.
	Inorder to avoid lazy loading Iterated through every Department ID, retrieved employees and printed before return.
•	Request: Accepts Integer startingPostion and Integer maxResults.
•	Response: 
o	If successful, returns List of Department entities with statusText OK and code 200.
o	Else, returns response with status text NOT FOUND and code 404 with response text specifying departments not found. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot.


Service layer exception handling:
Handled exceptions thrown while performing associated operations by propagating to resource which calls appropriate service method.

DepartmentResource:
All the resource methods call their associated service calls and handle exceptions by building response with error status code and customized exception message which will be used to display in front end.


Employee Service:
Annotated the class with TransactionManagementType.CONTAINER since we are running inside a wildfly container.
1.	Create():
	Annotated Method with TransactionAttribute.REQUIRES_NEW so that every operation will be executed a separate transaction and does not interfere with existing transaction to avoid corruption between threads.
	Used enityManager persist() method to save the new employee and return the created employee. Handled exceptions thrown while creation and propagating to resource which calls this method.
•	Request: Accepts Employee entity.
•	Response:
o	If successful, returns created Employee entity with statusText OK and code 200 and displays the newly created Employee in the list of Employees.
o	Else, returns response with status text INTERNAL SERVER ERROR and code 500 with response text specifying employee not created. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot.


2.	Update():
	Annotated method with TransactionAttribute.REQUIRES_NEW type.
	Used entitymanager find() method to get the existingEmployee with given input id 
and perform merge operation only if existingEmployee is not null. 
	Handling exceptions thrown while update and building the response with error status and message so the client would use to display the corresponding error message to the user.
•	Request: Accepts Employee entity, and Long id.
•	Response: 
o	If successful, returns updated Employee entity with statusText OK and code 200.
o	Else, returns response with status text INTERNAL SERVER ERROR and code 500 with response text specifying employee not updated with id. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot.
           
3.	FindById():
	Used entityManager find() method to get employee by given id and throw NoResultException if the entity with given id does not exist which will be handled in the front-end to display error message. 
•	Request: Accepts Long id.
•	Response: 
o	If successful, returns Employee entity with statusText OK and code 200.
o	Else, returns response with status text NOT FOUND and code 404 with response text specifying employee not found. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot.


4.	ListAll():
	Created a TypedQuery to get the result list. 
	If the starting position and maxresult parameters are provided then we will be setting FirstResult of TypedQuery to given startingPosition and maxResults of TypedQuery to given maxPosition to retrieve list of employees from given index and limit by maxResult.
•	Request: Accepts Integer startingPostion and Integer maxResults.
•	Response: 
o	If successful, returns List of Employee entities with statusText OK and code 200.
o	Else, returns response with status text NOT FOUND and code 404 with response text specifying employees not found. Also prints the stack trace for logging to troubleshoot.
•	Error: Displays error message returned from server in alert and in console. 
           Also prints the stack trace in logs to troubleshoot.


EmployeeResource:
All the resource methods call their associated service calls and handle exceptions by building response with error status code and customized exception message which will be used to display in front end.



Front-End Changes:

Updates to Api.js to handle error and display error message thrown by server.

Updated checkStatus() function to display the response text that was returned due to exception.
Catch error thrown from checkStatus() to handle rejection.

For Example:  
If update of a department has failed, it will show the error message as in below screenshot.

 

If a department cannot be found, it will show the below error message.

 

Similarly, for creation, get list of departments/empoyees.

Improvements that can be done:
Creation of custom exception class and handler to throw more specific exceptions.
Build client error pages to display for different error statuses with messages accordingly.





