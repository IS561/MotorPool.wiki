# Entity classes 
## 1. Passenger van drivers
* This entity class contain all employees who at University of Kentucky that drives a 12 or 15 passenger van. Every individual is unique in this attribute.
* This involves the driver’s personal informational to register and login into the class and the learning process of the class.

### Passenger van drivers attributes 
* Account (1 text)
* Password (1 text)
* Name (1 text)
* Progress (1 text)
* Completion (1 text)
* PaymentType (1 text)

## 2. Driver safety awareness training course content
* This course contains essential knowledge for drivers of 12 or 15 passenger vans. It has common problems and solutions for those drivers to study.
* The course contains many problems and solutions for the drivers.
An example of this: Dealing with aggressive drivers: avoid eye contact, allow fellow drivers to merge.  

### Driver safety awareness training course attributes
* CommonProblem (1 truth value)
* Solution (1 truth value)

## 3. Test
* The test is for testing drivers’ knowledge on driving passenger van, which involves the common problems encountered in different situation and they need to figure out how to deal with these. 
* The driver answers the questions and gets the result for each question and final result.

### Test attributes
* Question(1 Text) 
* RightOrNot (Type: yes vs. no)
* CorrectAnswer (1 Text)

## 4.  Training result
* This entity shows the result after completing the course, describing whether the drive has got the license to drive passenger van or not.
* Example: Grade:100, passed the course.

### Training result attributes
* Grade(1 number)
* PassOrNot (Type: yes vs. no)

# Relationships

* Learns 

Scope note: participation of a passenger van driver in a Driver safety awareness training course.
Domain: Passenger van drivers 
Codomain: Driver safety awareness training course
Arity: 2 (binary relationship)
Cardinality: many-to-1

* Has content 

Scope note: The content of learning objects in the training course
Domain: Driver safety awareness training course
Codomain: Driver safety awareness training course content
Arity: 2 (binary relationship)
Cardinality: 1-to-many
Remarks: There are many topics involves in the whole course, and for each scenario under these topics there are many contents in them.

* Takes

Scope note: participation of a passenger van driver in a Driver safety awareness training course test
Domain: Passenger van drivers 
Codomain: Test 
Arity: 2 (binary relationship)
Cardinality: many-to-1
Remarks: After completing the learning materials, the driver takes the course test to receive the license.

* Leads to 

Scope note: After the test is over, there will be a result for the driver
Domain: Test
Codomain: Training result 
Arity: 2 (binary relationship)
Cardinality: 1-to-1

# Rationale
I noticed that for drivers of 12 or 15 passenger vans, they must also complete the online van training program offered by UK Environmental Health and Safety and get a special license before driving these types of vehicles. This is very important for ensuring safety when driving passenger vans because it involves more people than normal. I choose drivers because they are the participants in the course and are the entity that will get result from the course, and I choose some entities related the course itself such as the content, the test and the result. These are all crucial parts of this course for the drivers to obtain knowledge on driving passenger vans, this procedure involves those drivers login into the online course, learn all the objects in the course, and get the grade required for the course to pass the test in the final in order to get the license, so these entities are all important in this procedure.

# Reference:
[Passenger Van Safety Awareness](https://ehs.uky.edu/classes/classes_ohs_0001.php#pass_van)

[15 Passenger Van Training](https://www.kyt2.com/training/15-passenger-van-training)

