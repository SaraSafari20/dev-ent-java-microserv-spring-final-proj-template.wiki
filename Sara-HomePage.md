# Academy registration:
Registration microservice that register students.

### URL

https://github.com/SaraSafari20/dev-ent-java-microserv-spring-final-proj-template

REST API Get:
http://ec2-52-13-87-137.us-west-2.compute.amazonaws.com:8080/spring-proj-template/printAllUsers
Curl in localhost:
curl http://localhost:8080/printAllUsers

 
REST API Post:
 http://ec2-52-13-87-137.us-west-2.compute.amazonaws.com:8080/spring-proj-template/addStudent
Curl command: 
curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"first_Name\": \"Sani\", \"last_Name\": \"Safari\", \" address\": \"1799 Landcaster St.\", \" email\": \"sani.sa@gmail.com\", \"CourseId\": \"\", \"ClassType\": \"Online\", \"StudentId\": \"667098\"}" http://localhost:8080/addStudent

 
WIKI:
https://github.com/SaraSafari20/dev-ent-java-microserv-spring-final-proj-template/wiki/Sara-HomePage
ReadMe:
https://github.com/SaraSafari20/dev-ent-java-microserv-spring-final-proj-template/blob/master/README.md


### Method:

<The request type>

**GET | POST 

GET:
http://ec2-52-13-87-137.us-west-2.compute.amazonaws.com:8080/spring-proj-template/printAllUsers


POST:
 http://ec2-52-13-87-137.us-west-2.compute.amazonaws.com:8080/spring-proj-template/addStudent

     curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"first_Name\": \"Sani\", \"last_Name\": \"Safari\", \" address\": \"1799 Landcaster St.\", \" email\": \"sani.sa@gmail.com\", \"CourseId\": \"\", \"ClassType\": \"Online\", \"StudentId\": \"667098\"}" http://localhost:8080/addStudent


# Data Params:

CREATE DATABASE academysara;
USE academysara;
CREATE TABLE IF NOT EXISTS academy_registration (
first_name VARCHAR(255) NOT NULL,
last_name VARCHAR(255) NOT NULL,
Address VARCHAR(255),
Email VARCHAR(50) NOT NULL, 
CourseId INT AUTO_INCREMENT PRIMARY KEY,
ClassType VARCHAR(15),
StudentId INT NOT NULL,
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO academy_registration (first_name, last_name, Address, Email, ClassType, StudentId) VALUES ('Sara','Safari','1799 Lancaster St.','sara.sa@gmail.com', 'Online' , '98527');

INSERT INTO academy_registration (first_name, last_name, Address, Email, ClassType, StudentId) VALUES ('Martin','Vallery','1099 Main St.','martin.va@gmail.com', 'Campus' , '90583');

INSERT INTO academy_registration (first_name, last_name, Address, Email, ClassType, StudentId) VALUES ('Maria','Hun','599 Ross St.','maria.h@gmail.com', 'Online' , '91401');

