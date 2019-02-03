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

## 2. University of Kentucky Employee
This is a person employed at the University of Kentucky who may or may not be responsible for driving University or non-University vehicles. Even though the employee may not be a driver, it is necessary that we have their driving credentials as they may come in handy when required to give them a driving responsibility.

### Properties 
* Name: 1 Text
* Work phone: 1..2 Text
* Address: 1 Text
* City: 1 Text
* ST: 1 Text
* Zip: 1 Text
* Sex: 1 Text
* DateOfBirth: 1 Time
* NumberOfTimesUKCarsDriven: 1 Integer

## 3. Person Driving UK Vehicle
Now, this is a person who is certainly responsible for driving a University of Kentucky vehicle, but may or may not be a University of Kentucky employee. I any case, knowing the driving credentials of this person is necessary as he/she is driving a University vehicle.

### Properties
* Name: 1 Text
* Address: 1 Text
* City: 1 Text
* ST: 1 Text
* Zip: 1 Text
* Sex: 1 Text
* DateOfBirth: 1 Time
* NumberOfTimesUKCarsDriven: 1 Integer
* LicenseIssueState:1 Text
* YearsDrivingExperience: 1 Text
* DateOfHire: 1 Time
* DriverLicense: 1 Text

## 4. Person
### Properties
* Name: 1 Text
* Address: 1 Text
* City: 1 Text
* ST: 1 Text
* Zip: 1 Text
* Sex: 1 Text
* DateOfBirth: 1 Time

# Relationship
## 1. Approves
* Domain: University of Kentucky Department Administrator
* Codomain: Funds, Emergency Operators
* Arity: 3 (ternary relationship)
* Cardinality: 1-to-N,N

## 2. Provides Protection To
* Domain: Fleet Insurance Policy
* Codomain: University of Kentucky
* Arity: 2 (binary relationship)
* Cardinality: 1-to-1

## 3. 


# Rationale