# Entity Class:
## 1. University of Kentucky Department Administrator
### Description
The University of Kentucky Department Administrator is known to look over four major procedures, approving the expenditure of departmental funds, approving employee drivers, approving non-employee drivers with express permission, and approving some emergency drivers to use Text Messaging while driving.

###  Properties
* Name: 1 Text
* WorkPhone: 1..2 Text
* Address: 1 Text
* City: 1 Text
* ST: 1 Text
* Zip: 1 Text
* Sex: 1 Text
* DateOfBirth: 1 Time
* NumberOfFundsApproved: 1 Integer
* NumberOfApprovedEmployeeDrivers: 1 Integer
* NumberOfApprovedNonEmployeeDrivers: 1 Integer
* NumberOfApprovedTMEmployees: 1 Integer

# Relationship
## 1. Approves
* Domain: University of Kentucky Department Administrator
* Codomain: Funds, Emergency Text Message Operators, Employee Drivers, Non-employee drivers
* Arity: 5 (ternary relationship)
* Cardinality: 1-to-N,N

## 2. Provides Protection To
* Domain: Fleet Insurance Policy
* Codomain: University of Kentucky
* Arity: 2 (binary relationship)
* Cardinality: 1-to-1

## 3. 


# Rationale