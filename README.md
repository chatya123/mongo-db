1 Creating database employee Create collections emp_personal_details with emp_id, emp_name, emp_address, emp_DOB, emp_age, emp_mobilenumber
-------
2 Create another collection emp_professional_details with emp_id, emp_name, designation , salary , incentive, working hours
--------
3 Insert 10 records in collection emp_personal_details and emp_professional_details
Show all the employees having designation manager , Show all the employees having salary 6000
--------
4 Update the collection emp_personal_details , add field status and set it to retired where age is greater than 60. Update collection emp_professional_details, give incentive 5000 to employees whose working hours is greater than 45 per week , Add 1000 to the salary employee whose designation is accountant
--------
5 Create index on emp_id in collection emp_professional_details
Create multiple index on emp_id,emp_name in collection emp_professonal details
--------

6 Find sum of salaries of employees having designation clerk. Filter the employees having the designation software engineer and find the minimum salary.
--------

7 Use unwind command and show the employees whose mobile number is stored in array , Use skip command to skip first 3 records and display rest of records , Use limit command to show only first four records of collection
--------

8 Create replica set of employee database and insert records in primary node and display the same records in secondary nodes
--------

9 Create a MongoDB collection named restaurants to store the following information about restaurants:
Building number
Street name
Zip code
Coordinates (longitude and latitude)
Borough
Cuisine type
Grades (each grade includes: date, grade (A/B/C), and score)
--------

10
1.Write a MongoDB query to display all the documents in the collection restaurants
2. Write a MongoDB query to display the fields,restaurant_id, name, borough and cuisine for all the documents in the collection restaurant
--------

11
1.Write a MongoDB query to display the fields restaurant_id, name, borough and cuisine, but exclude the field _id for all the documents in the collection restaurant
2. Write a MongoDB query to display all the restaurant which is in the borough Bronx
--------

12  Write a MongoDB query to display the first 5 restaurants which are in the borough Bronx.
Write a MongoDB query to display the next 5 restaurants after skipping first 5 which are in the borough Bronx
--------

13
1.Write a MongoDB query to find the restaurants who achieved a score more than 90
2.Write a MongoDB query to find the restaurantsthat achieved a score, more than 80 but less than 100
--------

14 Write a MongoDB query to find the restaurants which do not prepare any cuisine of 'American ' and achieved a grade point 'A' not belonging to the boroughBrooklyn. The document must be displayed according to the cuisine in descending order
--------

15 Write a MongoDB query to find the restaurant Id,name, borough and cuisine for those restaurants which contain 'Wil' as first three letters for its name
--------

16 Write a MongoDB query to find the restaurant Id,name, borough and cuisine for those restaurants which contain 'ces' as the last three letters for its name.
--------

17 Write a MongoDB query to find the restaurant Id,name, borough and cuisine for those restaurants which contain 'Reg' as three letters somewhere in its name
--------

18 Write a MongoDB query to find the restaurants which belong to the borough Bronx and prepared either American or Chinese dish
--------

19 Write a MongoDB query to find the restaurant Id,name, borough and cuisine for those restaurants which belong to the borough Staten Island or Queens or Bronx or Brooklyn.
--------

20 Write a MongoDB query to find the restaurant Id,name, borough and cuisine for those restaurants which are not belonging to the borough Staten Island Or Queens or Bronxor Brooklyn.
--------

21 Write a MongoDB query to find the restaurant Id,name, borough and cuisine for those restaurants which achieved a score which is not more than 10
--------

22 Write a MongoDB query to find the restaurant Id,name, borough and cuisine for those restaurants which prepared dish except 'American' and 'Chinese' or restaurant's name begins with letter 'Wil'
--------

23 Write a MongoDB query to arrange the name of the restaurants in descending along with all the columns
--------

24 Write a MongoDB query to arranged the name of the cuisine in ascending order and for that same cuisine borough should be in descending order.
--------

25 Write a MongoDB query to know whether all the addresses contains the street or no
--------

26 Write a MongoDBquery which will select all documents in the restaurants collection where the coord field value is Double
--------

27 Write a MongoDBquery which will select the restaurant Id, name and grades for those restaurants which returns 0 as a remainder after dividing thescore by 7.
--------

28 Write a MongoDB query to find the restaurant name, borough, longitude and attitude and cuisine for those restaurants which contains 'mon' as three letters somewhere in its name
--------

29 Write a MongoDB query to use sum, avg,min max expression
--------

30
1.create backup of collections emp_personal_details and emp_professional_Details
2.Delete some record and then restore it from backup
3.Export the collection in csv and json format
create a read file for that
--------------------------------------------------------------------------------------------------------