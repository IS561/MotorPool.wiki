# Intro

From D-1-1.pdf


## Entity Classes

### Accident
#### Description
Any vehicle accident involved in official university business.
#### Attributes
- Occurs on campus (truth value)
- Personal responsibility occurs (truth value)

### Vehicle Accident Report (VAR)
#### Description
Report for accident.
#### Attributes
- Format (1 text)
- Provider (1 text)
- Receiver (1 text)

### Insurance Claim
#### Description
Demand for payment in accordance with the Motor Vehicle Insurance policy.
#### Attributes
- Format (1 text)
- Amount of payment (quantity)

### Procedure of Reports and Claims
#### Description
A step-wise procedure for accident reports and liability claims.
#### Attributes
- Number of steps (number)
- Parties involved (text)
- The insurance it belongs to (text)


## Relationships

### Describes
- Description: Vehicle accident report describes accident. 
- Arity: 2
- Cardinality: 1-to-1
- Domain: vehicle accident report (VAR)
- Codomain: vehicle accident

### Covers: 
- Description: Insurance claim covers accident.
- Arity: 2
- Cardinality: 1-to-1
- Domain: insurance claim
- Codomain: vehicle accident

### Processes: 
- Description: Procedure processes claims and reports.
- Arity: 3
- Cardinality: 1-to-many
- Domain: procedure
- Codomain: the set of pairs of claim and its corresponding report (a subset of the Cartesian product of claim and report)


## Rationale
All the entity classes are the elementary component for an insurance. All the relations are the basic connections of these entity classes.
