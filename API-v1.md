#API v1
The api will provide a easy way to use _Elle_, throught HTTP(s) protocol.

##How to use it?
Using the GET method to interrogate the application and POST method to submit an action.
Data is in _json_ format.
### Examples
###Authenticate
>web.org/Elle/api/v1/APPLICATION-TOKEN/Auth

Post data:
`{email:"albert.einstein@unipv.it",password:"password"}`

Result:
`{Token:"SESSION-TOKEN",ttl:12241}`

###Getting all avviable exams  
> web.org/Elle/api/v1/SESSION-TOKEN/Exams

Result:
`{"1234","3243","1432"}`

##Methods
###Public
* Auth 

###Student's 
* Exams
* Courses
* Grades

###Professor's 
* Exams
* Courses
* Grades