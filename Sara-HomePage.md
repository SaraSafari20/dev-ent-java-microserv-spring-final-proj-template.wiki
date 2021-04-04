# Title
<Additional information about your API call. Try to use verbs that match both request type (fetching vs modifying) and plurality (one vs multiple).>

### URL

<The URL Structure (path only, no root url)>

### Method:

<The request type>

**GET | POST | DELETE | PUT**

GET:
curl http://localhost:8080/spring-proj-template/printAllUsers


POST:
     curl -i -H "Accept: application/json" -H "Content-Type:application/json" -X POST --data "{\"first_Name\": \"Sani\", \"last_Name\": \"Safari\", \" address\": \"1799 Landcaster St.\", \" email\": \"sani.sa@gmail.com\", \"CourseId\": \"\", \"ClassType\": \"Online\", \"StudentId\": \"667098\"}" http://localhost:8080/addStudent


## URL Params

<If URL params exist, specify them in accordance with name mentioned in URL section. Separate into optional and required. Document data constraints.>

### Required:

id=[integer]

Optional:

photo_id=[alphanumeric]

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


## Success Response:

<What should the status code be on success and is there any returned data? This is useful when people need to to know what their callbacks should expect!>

Code: 200
Content: { id : 12 }
Error Response:

<Most endpoints will have many ways they can fail. From unauthorized access, to wrongful parameters etc. All of those should be liste d here. It might seem repetitive, but it helps prevent assumptions from being made where they should be.>

Code: 401 UNAUTHORIZED
Content: { error : "Log in" }
OR

Code: 422 UNPROCESSABLE ENTRY
Content: { error : "Email Invalid" }
Sample Call:

<Just a sample call to your endpoint in a runnable format ($.ajax call or a curl request) - this makes life easier and more predictable.>

### Notes:

<This is where all uncertainties, commentary, discussion etc. can go. I recommend timestamping and identifying oneself when leaving comments here.>

EXAMPLE.md
Show User
Returns json data about a single user.

## URL

/users/:id

## Method:

GET

URL Params

## Required:

id=[integer]

Data Params

None

## Success Response:

Code: 200
Content: { id : 12, name : "Michael Bloom" }
Error Response:

Code: 404 NOT FOUND
Content: { error : "User doesn't exist" }
OR

Code: 401 UNAUTHORIZED
Content: { error : "You are unauthorized to make this request." }
Sample Call:

  $.ajax({
    url: "/users/1",
    dataType: "json",
    type : "GET",
    success : function(r) {
      console.log(r);
    }
  });
