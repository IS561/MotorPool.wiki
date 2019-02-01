# Entities
- **Motor Vehicle Record (MVR) Release and Information Form**
  - **Description**: It is a form submitted by an employee who wants to borrow a UK vehicle and to be used by the University's Risk Management department to get information of the applicant's drving record.
  - **Attributes**: DriverInformation: 1 Text &emsp; DepartmentInformation: 1 Text &emsp; Date: 1 Date
- **the University of Kentucky's Motor Vehicle Insurance**
  - **Description**: It is an insurance that covers the driver who has the university's permission to borrow a UK vehicle. 
  - **Attributes**: InsurancePolicy: 1 Text &emsp; DriverInformation: 1 Text &emsp; VehicleInformation: 1 Text &emsp; Amount: 1 Number
 
# Relationships
- **Fills in a form**
  - Scope note:
  - Domain: Driver
  - Codomain: Motor Vehicle Record (MVR) Release and Information Form
  - Arity: 2
  - Cardinality: 1-many

# Rationales


