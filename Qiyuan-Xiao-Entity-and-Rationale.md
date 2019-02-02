# Entity Class:
1. University of Kentucky employee driver: 
this entity class contain all employees who works and drives at University of Kentucky. Every individual who works at the university is an individual belong to this class. It has properties like: Name:1 TEXT,Work phone:1..2 TEXT, Address:1 TEXT, City:1 TEXT, ST:1 TEXT, Zip:1 TEXT, Sex:1 TEXT, DateOfBirth: 1 TIME, LisenceIssueState:1 TEXT, YearsDrivingExperience: 1 TEXT, DateOfHire: 1 TIME, DriverLisence: 1 TEXT

2. University of Kentucky departments:
this entity class contains all administration departments in the university of Kentucky. Each individual is one department. It has properties like: UKDepartment:0..1 TEXT, DepartmentNumber:1 TEXT, Supervisor/Contact:1 TEXT, Supervisor/ContactPhone: 1 TEXT

3. Motor Vehicle
this entity class contains all vehicle that operated or owned by employees or the university. Each individual in this entity class is one motor vehicle. It has properties like: Driver:1 TEXT, IsUKVehicle: 1 BOOLEAN, Department: 1 TEXT, LicensePlate: 1 TEXT

4. UK Risk Management
UK Risk Management is the company that has the car insurance contract with the university. Thus, the UK Risk Management represent as a whole to be the individual in this entity class. It has properties like: Address: 1 TEXT, PhoneNumber: 1 TEXT

# Relationship
1. Drive  
Domain: employee driver
Codomain: car
Arity: 2 (binary relationship)
Cardinality: 1-to-1

2. work for
Domain: university
Codomain: employee driver
Arity: 2 (binary relationship)
Cardinality: 1-to-many

3.  signs the car insurance contract 
Domain: the university
Codomain: UK Risk Management
Arity: 2 (binary relationship)
Cardinality: 1-to-1


# Rationale
1. As for the drivers, we are in the scenario that is about university motor pool therefore university employee drivers are the subject of the driving motion itself which makes them one of the subject in this scenario.
2. As for departments, the employees work at certain departments and specific departments like business departments might have specific instructions on motor vehicle. Also, in document D-1-1.PDF and mvrrelease.doc it mentioned specifically about cars department and the departments that signs the MVR information and release form with UK Risk Management.
3. As for motor vehicle, it is definitely very important in this scenario because this scenario is about entities and relationship around different especially bad motor vehicle situation.
4. As for UK Risk Management, this is the entity that signs the contract with the university and different departments. And it also provide cars for employees at the university. It plays a very important part in this relationship because without it, this scenario won't exit and major party involved in this scenario will change.

 
