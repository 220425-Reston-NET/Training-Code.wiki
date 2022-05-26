# Store App 2.0
### Into the Web

## Overview:
Creating a Rest API using ASP.NET framework and deploying it as a web service using DevOps. Every change you make on your remote repo will automatically build, test, and deploy your app into a web service. Certain functionalities are changed so make sure you check everything listed.

## Functionality:
* Add a new customer
* Search for a customer
* Place orders to store locations for customers
* View order history of customer
* View order history of location
* View location inventory
* The manager should be able to replenish inventory

## Additional requirements:
* Exception Handling
* Input validation
* Logging (useful ones)
* At least 20 unit tests w/ 50% or above code coverage (BL must be tested as well)
* Use Moq for testing
* Data should be persisted, (no data should be hard coded)
* You should use PostgreSQL DB
  * This is debatable at the moment, for now do it on SQL Server
* WebApp should be deployed using Azure App Services
* A CI/CD pipeline should be established using Github actions
* DB structure should be 3NF
* Should have an ER Diagram
* Code should have xml documentation

Tech Stack:
* C#
* PostgreSQL DB (maybe)
* ADO.NET
* Xunit
* Moq
* Serilog or Nlog
* Azure 
* Azure DevOps
* ASP.NET webapi
