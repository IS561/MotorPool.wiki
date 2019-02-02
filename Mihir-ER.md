# Entity Class:
## 1. University of Kentucky Department Administrator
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
* NumberOfEmergencyApprovedEmployees

## 2. University of Kentucky Employee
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