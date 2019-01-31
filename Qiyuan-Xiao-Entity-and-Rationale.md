# Entity Class:
1. University of Kentucky employee drivers: 
this entity class contain all employees who works and drives at University of Kentucky. Every individual who works at the university is an individual belong to this class. It has properties like: Name:1 TEXT,Work phone:1..2 TEXT, Address:1 TEXT, City:1 TEXT, ST:1 TEXT, Zip:1 TEXT, Sex:1 BOOLEAN, DateOfBirth: 1 TIME, State:1 TEXT, YearsDrivingExperience: 1 TEXT, DateOfHire: 1 TIME

2. University of Kentucky departments:
this entity class contains all departments in the university of Kentucky. Each individual is one department in the university. It has properties like: UKDepartment:0..1 TEXT, DepartmentNumber:1 TEXT, Supervisor/Contact:1 TEXT, Supervisor/ContactPhone: 1 TEXT

3. Motor Vehicle
this entity class contains all vehicle that operated or owned by employees or the university. Each individual in this entity class is one motor vehicle. It has properties like: Driver:1 TEXT, IsUKVehicle: 1 BOOLEAN, Department: 1 TEXT, LicensePlate: 1 TEXT

4. UK Risk Management
UK Risk Management is the company that has the car insurance contract with the university. Thus, the UK Risk Management represent as a whole to be the individual in this entity class. It has properties like: Address: 1 TEXT, PhoneNumber: 1 TEXT

# Relationship(????not really understand what the professor asks us to write)
1. employees drivers drives cars. 
2. employee drivers work for the university
3. the university signs the car insurance contract with UK Risk Management
4. employee drivers work for certain department in the University of Kentucky

# Rationale
1. As for the drivers, we are in the scenario that is about university motor pool therefore university employee drivers are the subject of the driving motion itself which makes them one of the subject in this scenario.
2. As for departments, the employees work at certain departments and specific departments like business departments might have specific instructions on motor vehicle. Also, in document D-1-1.PDF and mvrrelease.doc it mentioned specifically about cars department and the departments that signs the MVR information and release form with UK Risk Management.
3. As for motor vehicle, it is definitely very important in this scenario because this scenario is about entities and relationship around different especially bad motor vehicle situation.
4. As for UK Risk Management, this is the entity that signs the contract with the university and different departments. And it also provide cars for employees at the university. It plays a very important part in this relationship because without it, this scenario won't exit and major party involved in this scenario will change.

 
