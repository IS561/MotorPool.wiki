# Entities
- **Motor Vehicle Record (MVR) Release and Information Form**
  - **Description**: It is a form submitted by an employee who wants to borrow a UK vehicle and to be used by the University's Risk Management department to get information of the applicant's driving record.
  - **Attributes**: DriverInformation: 1 Text &emsp; DepartmentInformation: 1 Text &emsp; Date: 1 Date
- **the University of Kentucky's Motor Vehicle Insurance**
  - **Description**: It is an insurance that covers the driver who has the university's permission to borrow a UK vehicle. 
  - **Attributes**: InsurancePolicy: 1 Text &emsp; DriverInformation: 1 Text &emsp; VehicleInformation: 1 Text &emsp; Amount: 1 Number
 
# Relationships
- **Fills in a form**
  - Domain: Driver
  - Codomain: Motor Vehicle Record (MVR) Release and Information Form
  - Arity: 2
  - Cardinality: 1-many

- **Receives a form from**
  - Domain: Risk Management
  - Codomain: Driver
  - Arity: 2
  - Cardinality: 1-many

# Rationales
I choose the **MVR form** is because it is one of the most important documents that need to be filled in for a driver to borrow a UK vehicle from the university. Moreover, I think it should be carefully archived and made easily accessible in the system so that risk management is able to obtain drivers' information to make decisions on whether lend vehicles or not.  
As for **the university's motor insurance**, it also acts as an important part of the system, since it not only provides general guidelines on the insurance policy but also includes detailed insurance information of different drivers and vehicles. If it is available in the system, users will be able to search for information of vehicle accidents and their corresponding drivers as well as vehicles so that they will know whether policies are well respected.