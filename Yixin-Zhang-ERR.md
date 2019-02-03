# Intro

From D-1-1.pdf


## Entity Classes

### 1. Accident
#### Description
Any vehicle accident involved in official university business.
#### Attributes
- Occurs on campus (truth value)
- Personal responsibility occurs (truth value)

### 2. Vehicle Accident Report (VAR)
#### Description
Report for accident.
#### Attributes
- Format (1 text)
- Provider (1 text)
- Receiver (1 text)

### 3. Insurance Claim
#### Description
Demand for payment in accordance with the Motor Vehicle Insurance policy.
#### Attributes
- Format (1 text)
- Amount of payment (quantity)

### 4. Procedure of Reports and Claims
#### Description
A step-wise procedure for accident reports and liability claims.
#### Attributes
- Number of steps (number)
- Parties involved (text)
- The insurance it belongs to (text)


## Relationships

### 1. Describes
- Description: Vehicle accident report describes accident. 
- Arity: 2
- Cardinality: 1-to-1
- Domain: vehicle accident report (VAR)
- Codomain: vehicle accident

### 2. Covers: 
- Description: Insurance claim covers accident.
- Arity: 2
- Cardinality: 1-to-1
- Domain: insurance claim
- Codomain: vehicle accident

### 3. Processes: 
- Description: Procedure processes claims and reports.
- Arity: 3
- Cardinality: 1-to-many
- Domain: procedure
- Codomain: the set of pairs of claim and its corresponding report (a subset of the Cartesian product of claim and report)


## Rationale
### Why is Insurance an Important Part of the Information System
As long as there exists use of vehicles, there is use of vehicles, accidents might occur and lead to damage of vehicles and injury of people. In this case, insurance is brought to front as a means of protection from financial loss. Therefore, Insurance has become necessary for use of vehicles, which brings the part related to insurance essential to the vehicle information system. 

### Entity Classes
All the entity classes are the elementary component for an insurance. 

Accidents are the cause of the needs for an insurance. Anything of the insurance starts from an accident. And to realize the goal of insurance, i.e. protection from financial loss, procedures are sure to be designed. To implement the procedure, claims to demand payment and report to decide the amount etc. are necessary.

### Relationships
All the relations are the basic connections of these entity classes. 
